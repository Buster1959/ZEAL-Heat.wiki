## 5. Decisions Log

### Hysteresis — RESOLVED
**Finding:** `ashp_rooms.json` still has a `hysteresis: 0.5` field per
floor, but it's dead. `ashp_controller.py`'s own changelog: *"20th Sept
2025: Removed hysteresis, added 5-min re-enable delay via `last_off_time`
dict."* The shipped code never reads `hysteresis`.

**Decision:** Port the re-enable delay instead. **Built** — after a zone
switch turns OFF, it won't turn back ON until `reenable_delay` (default
300s) has elapsed, tracked independently per zone and persisted across
restarts via `Store` (the old code used an `input_number` helper).

### `open_threshold_delta` — RESOLVED
**Finding:** Present per-floor in `ashp_rooms.json` but never referenced
in either script.

**Decision:** Dropped from the schema entirely. Nothing was lost.

### `away_mode.temperature` — RESOLVED (redesigned)
**Finding:** A top-level `{"away_mode": {"temperature": 12}}` block in
`ashp_rooms.json`, never read by either script. Also: neither script writes
TRV setpoints at all — `ashp_controller.py` only *reads* each TRV's current
setpoint to compare against the room sensor.

**Decision:** Away/holiday mode is built as part of Milestone 4
(Scheduling), not standalone, because both need the same new capability:
writing a setpoint to a TRV (`climate.set_temperature`). Design: bind to a
native HA `calendar` entity (Google Calendar, Local Calendar, CalDAV —
whatever the user already has) rather than a custom holiday date-range
picker. When the calendar entity's state is `on`, the scheduler forces
every active room's setpoint to a single **global** away-setpoint (default
12°C), overriding the time-based schedule. Scope is global rather than
per-zone, since a holiday away-mode naturally applies to the whole house.

### Room-level active/inactive toggle — RESOLVED (implemented)
**Finding:** Every room in `ashp_rooms.json` has `"active": true/false`,
and `evaluate_floor()` skips any room where it's `false`. Manual toggle,
not tied to occupancy.

**Decision:** Added `active` (bool, default `true`) to the room schema and
the Options Flow's per-room entity-picker step. **Built.**

### Zone-level manual override — RESOLVED (implemented)
**Finding:** The old code checks `input_boolean.<floor>_heating_override`
before acting — if `on`, that floor's automatic control is skipped
entirely.

**Decision:** The Coordinator creates its own override `switch` entity per
zone rather than requiring a hand-created `input_boolean`. **Built** —
`AshpZoneOverrideSwitch` registers itself into
`coordinator.override_switches[zone_id]` on `async_added_to_hass()`, and
the Coordinator checks the live entity object's `.is_on` directly rather
than a `hass.states.get()` lookup against a guessed entity_id, avoiding
string-matching fragility between the switch platform and the coordinator.

### Zone → single switch, never multiple — RESOLVED (implemented)
**Finding:** The schema and Coordinator originally allowed a list of
switches per zone (`switches: []`), built as a defensive generalisation
without a confirmed real-world case for it.

**Decision:** Confirmed against real installs there is never more than one
switch per zone: a shared single-pump house split into ground/first-floor
zones, a dual-pump house with one switch per zone, a hotel with one switch
per level. Changed `switches: [...]` to `switch: <entity_id> | null`
throughout — `const.py`, the Options Flow's switch selector (now
single-select), and the Coordinator's switch-driving logic (one lookup, one
on/off call, no per-switch loop). Removes a foot-gun (accidentally
selecting two switches for one zone) and matches reality exactly rather
than modelling a case that can't occur. **Built** — see the migration note
in §3.3 for the config_entry.options key change this implies for any
already-configured zone.

### Landing/Bathroom duplicate entity assignment — RESOLVED (moot)
**Finding:** In `ashp_rooms.json`, "Bathroom" and "Landing" pointed at the
exact same TRV and sensor — Landing had no entities of its own. Both were
`active: false`, so dormant but wrong.

**Decision:** No code fix needed. Since Rooms are now HA Areas rather than
freeform JSON entries, assigning Landing to a zone in the Options Flow
prompts for Landing's *own* discovered TRV/sensor — the copy-paste bug
can't recur in the new model.

### Options Flow architecture — implemented, changed from original plan
The original plan had the Options Flow simply toggle HA Areas on/off to
directly become Zones (1:1). In practice this didn't match how a house is
actually organised (a "Ground Floor" zone spanning several rooms/Areas), so
it was redesigned mid-build to the zone-first, area-scoped-rooms model in
§3.1/§3.3. Also fixed along the way: the original per-Area `BooleanSelector`
fields (`zone_<area_id>`) had no static translation key (different per HA
install), so HA fell back to raw field names instead of Area friendly
names — replaced with a single `AreaSelector(multiple=True)` field.

### Dev note: translation/cache staleness during iteration
Editing `strings.json`/`translations/en.json` is **not** picked up by
reloading the config entry alone — HA and the browser cache a custom
integration's translations. Symptoms: `formatjs` `MISSING_VALUE` errors, or
raw `"Options"` titles with no context. Fix: bump `manifest.json`'s
`version` on every strings change, do a full HA Core restart (not just
"Reload"), and hard-refresh the browser tab afterwards — this is also HA's
own documented advice for testing translation changes.

### Heat source pulled forward from §9.2 into the core schema — RESOLVED (implemented)
**Finding:** `DEFAULT_REENABLE_DELAY` (5 minutes) was a single global
constant, copied straight from `ashp_controller.py` — which was tuned
specifically for an ASHP's compressor-protection needs. `heat_source` had
only been designed as a future field for §9.2's thermal-learning
regression, not something the core control loop used.

**Decision:** Different heat sources genuinely warrant different re-enable
delays *today*, not just for the future preheat model — an ASHP benefits
from long, steady runs (compressor wear, defrost-cycle efficiency); a
modulating/condensing boiler has no compressor to protect but still favours
steadier running for condensing efficiency; an older non-condensing boiler
is designed to cycle on/off and isn't meaningfully harmed by a short delay.
Added `heat_source` (enum: `ashp` / `modulating_boiler` /
`non_condensing_boiler` / `other`) and `reenable_delay` (int, seconds) as
per-zone fields, with a suggested-default lookup table
(`HEAT_SOURCE_DEFAULT_REENABLE_DELAY`) that pre-fills the delay field based
on the heat source picked, but the delay remains a plain user-editable
number from then on — a suggestion, not a locked consequence of the
heat_source choice. Two new Options Flow steps
(`zone_heat_source`, `zone_reenable_delay`) inserted between "name & switch"
and the per-room entity picker. **Built** and compile-clean.

Deliberately **not** built now: any actual selector for
"multi-fuel"/heat-source at the *level of what the Coordinator's control
logic does* beyond the re-enable delay — the demand evaluation itself
(TRV setpoint vs. sensor reading) remains completely heat-source-agnostic,
as it should. `flow_temp_source` and the thermal-learning regression that
would actually use `heat_source` for more than a delay lookup are still
squarely §9.2/Milestone 7, unbuilt. This addition is scoped tightly to what
directly improves Milestone 2's anti-short-cycling behaviour today, not a
backdoor implementation of §9.2.

Backward compatible, unlike the switch-field rename above: both new fields
are read with `.get(..., default)` throughout, so a zone saved before this
change simply behaves as if it were `heat_source: ashp` with the default
300s delay — no forced reconfiguration.

### Coordinator `off_time_changed` Store-write bug — RESOLVED (fixed)
**Finding:** `_async_update_data` checked `if zone_id in
self._last_off_time` to decide whether to persist runtime state to
`Store` — this is dict *membership*, not *change*. Once any zone had ever
turned off, this was `True` on every single poll forever, writing to
`Store` every scan interval (default 60s) indefinitely rather than only
when a zone's off-time actually changed on that pass.

**Decision:** `_async_apply_zone_switches` now returns `(available,
off_time_changed)`, where `off_time_changed` is only `True` if this
specific call newly recorded an OFF transition. `_async_update_data` only
persists to `Store` when at least one zone's off-time changed on this
pass. **Fixed** and verified compile-clean.

### Coordinator built (Milestone 2) — multi-TRV/sensor aggregation
**Finding/Decision:** Documented above in §3.1. Room temperature = average
of active sensors; room setpoint = highest TRV setpoint. Flagged as
needing sign-off — **now signed off**.

**Not yet tested against real or dummy TRVs** — built and `py_compile`-
clean, but the sandbox this was built in can't run Home Assistant itself.
First real test is on the Proxmox rig.



---
*Part of the [ZEAL project wiki](Home) — see [Home](Home) for the full page index.*
