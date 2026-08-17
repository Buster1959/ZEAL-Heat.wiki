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

### Dev note: `strings.json` alone is not enough — `translations/en.json` is what HA actually loads
Confirmed via HA's official developer docs (checked 17 Aug 2026, not
assumed from memory — this is a real, current gotcha, not general
folklore): **custom integrations do not go through Core's translation
build step.** `strings.json` is the editable source a developer works
from, but `translations/en.json` — a full, flat, literal-English copy,
no `[%key:...%]` placeholder syntax (that syntax is Core-only and silently
breaks for custom integrations) — is what Home Assistant actually loads
at runtime. **Both files must be kept in sync by hand, on every edit** —
there is no build step doing this automatically for a HACS-style
integration. This was found missing entirely during the 17 Aug 2026
ZEAL rename (see below) — `translations/en.json` had never been created
in this project's history, only `strings.json` was ever edited across
every Options Flow change made in this conversation, meaning the actual
running integration would very likely have shown raw untranslated keys
instead of the intended UI text. **Fixed** — `translations/en.json`
created as a synced copy of `strings.json`.

Separately: editing either file is **not** picked up by reloading the
config entry alone — HA and the browser cache a custom integration's
translations. Symptoms: `formatjs` `MISSING_VALUE` errors, or raw
`"Options"` titles with no context. Fix: bump `manifest.json`'s `version`
on every strings change, do a full HA Core restart (not just "Reload"),
and hard-refresh the browser tab afterwards — this is also HA's own
documented advice for testing translation changes.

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

### Code-level rename to ZEAL — RESOLVED (implemented, breaking)
**Finding:** The GitHub repo, README, and wiki all used "ZEAL" as the
project's display name, but the actual Home Assistant integration code
(domain string, folder name, `manifest.json`'s `name` field, every class
name) still used `ashp_zone_control`/`AshpZone*` throughout — the earlier
decision to defer this (see the original "Rename status" entry, now
superseded) was to avoid doing it piecemeal.

**Decision:** Did the full code-level rename as one pass, on the
already-current/fixed source tree rather than the live repo (which, on
inspection, turned out to be significantly behind — missing
`coordinator.py`/`sensor.py`/`switch.py` entirely, `manifest.json` still
carrying the original unfixed `yourusername` placeholder, and the old
multi-switch `ZONE_SWITCHES` schema). Domain → `zeal`; folder →
`custom_components/zeal/`; manifest `name` → "ZEAL HVAC System" (a
descriptive display name, distinct from the plain technical domain slug);
classes → `ZealCoordinator`, `ZealOverrideSwitch`, `ZealDemandSensor`,
`ZealConfigFlow`, `ZealOptionsFlow`. Manifest version bumped 0.6.0 → 0.7.0
to signal the break. **Built**, compile-clean, JSON-valid.

**This is a breaking change**, consistent with the standing pre-v1 policy
(Home page) — a config entry's domain is part of its stored identity in
HA, so any existing install under the old `ashp_zone_control` domain does
not carry forward automatically. The old integration instance must be
removed and re-added fresh under `zeal`. Given this is still pre-v1 and
only the one dev instance exists, no formal migration path (e.g. a
`config_flow` version bump with a migration handler) was built — not
worth the engineering cost for a single known install at this stage;
would be reconsidered if there were real installs to protect.

**Naming split, not fully literal:** "ZEAL HVAC System" as requested was
split into a technical domain (`zeal` — short, matches existing HA
convention of terse domain slugs) and a separate human-readable display
name ("ZEAL HVAC System" — used in `manifest.json`'s `name` field and
anywhere the UI shows the integration's name). This was a judgment call,
not something explicitly confirmed — flagged here in case the intent was
for `zeal_hvac_system` (or similar) to be the actual domain slug too.



### `ZealRoomThermostat` built — replaces highest-TRV-setpoint default and the never-built boost mechanic
**Context:** planning for v2 cooling (dew-point interlock, physical TRVs
that can only do heat) surfaced the idea of a per-room "master" virtual
thermostat that TRVs slave to, rather than TRVs being the source of
truth. Recognised this would also cleanly replace two existing heating-
side designs at once: the "room setpoint = highest TRV setpoint" default,
and the boost/propagation mechanic that had only ever been *planned*
(Milestone 4) and never built.

**Decision:** build it now, before Milestone 4's scheduler exists and
this becomes expensive to retrofit onto code that writes directly to N
TRVs per room. `ZealRoomThermostat` (`climate.py`) — one per active room
with at least one TRV — is now the room's actual setpoint authority:

- Coordinator's `_evaluate_zone` reads the room's thermostat
  `target_temperature` (falling back to the old highest-TRV logic only
  if the entity hasn't finished loading yet, e.g. right after a restart)
  and respects `hvac_mode == off` as excluding the room from demand,
  same as the existing per-room `active` toggle.
- `Coordinator.async_propagate_room_setpoint()` pushes the thermostat's
  setpoint out to every TRV in the room via `climate.set_temperature`,
  recording each write in a per-TRV `_last_written_setpoint` map.
- The tracked-entity state listener now inspects *which* attribute
  changed on a TRV (not just "something changed, refresh") — if a TRV's
  `temperature` attribute changed to a value that doesn't match what the
  Coordinator itself just wrote (the self-write loop guard), it's treated
  as a genuine manual change: the room's thermostat is updated to match
  and re-propagated to the room's other TRVs, so a change on any one TRV
  becomes the room's setpoint everywhere.
- Setpoint persistence uses HA's standard `RestoreEntity` (already the
  established pattern for `ZealOverrideSwitch`) rather than a new schema
  field — no config-entry migration needed for this change, unlike the
  earlier switch-field rename.
- `hvac_modes` fixed to `[HEAT, OFF]` for now — `COOL` is deliberately
  not added yet, since no cooling logic or hardware exists; adding an
  inert mode to the UI would be confusing at best, unsafe-looking at
  worst. See the new **V2 Future Enhancements** wiki page for the cooling
  design this entity will need to grow into.

**Bug caught and fixed during build, not after:** the first draft set
`_attr_name = "Thermostat"` as a fixed class-level string, paired with
`_attr_has_entity_name = True` and zone-level device grouping (shared
with the override switch/demand sensor). Since the *device* name is the
zone, not the room, every room's thermostat within the same zone would
have displayed with **identical** friendly names (e.g. two different
rooms both showing "Ground Floor Thermostat"), indistinguishable in the
UI except by digging into `unique_id`. Fixed by setting `_attr_name`
per-instance to include the room name (`"{room_name} Thermostat"`)
instead of a shared class-level constant. A related `_attr_
translation_placeholders` line in the same first draft was also dead
code — that attribute only does anything paired with a `translation_key`
using `{placeholder}` syntax in `strings.json`, which this entity doesn't
use (it sets `_attr_name` directly) — removed rather than left as
non-functional clutter.

**Manifest version bumped** 0.7.1 → 0.8.0 (minor, not patch — this is a
real feature addition, a new entity platform, not a bugfix).

**Not yet tested against real or dummy TRVs**, same caveat as the rest of
the Coordinator — built and `py_compile`-clean, but this sandbox can't
run Home Assistant itself.

### Logging visibility — RESOLVED (declined a bespoke log file, expanded debug coverage instead)
**Finding:** Testing against the dummy rig (§6/TEST_PLAN, built via Generic
Thermostat + template sensors/switches per the confirmed HA-native
approach), zero log output was visible — expected to see AppDaemon-style
"loaded, then shows values as they change" visibility and didn't.

**Root cause, not a bug:** almost every `_LOGGER` call in the codebase was
`.debug()` level, and Home Assistant doesn't surface `debug` messages by
default. With no actual errors occurring against a working dev rig, there
was nothing at `.warning()`-or-above to show — hence zero output, which
was correct behaviour for the code as it stood, not broken.

**Decision: declined to build a bespoke log file/log-level system.** HA
already has this solved natively — a per-integration "Enable debug
logging" toggle (`Settings → Devices & Services → ⋮`) that's session-based,
and a persistent `logger:` block in `configuration.yaml` for anything
longer-lived. Building our own would duplicate HA's own log
viewer/rotation/download UI, fight platform convention (no well-built HA
integration hand-rolls its own log file), and add genuine maintenance
surface for no real gain over what's already there for free.

**What was actually built instead: substantially denser `.debug()`
coverage**, so that once either native mechanism is switched on, it
produces the AppDaemon-style trace that was actually being asked for:
- Every evaluation cycle logs its start, and completion.
- Every room logs its outcome every cycle (inactive / thermostat off / no
  usable reading / satisfied / demanding), not just the demanding case as
  before.
- Every propagated TRV write is logged individually, not silent.
- The self-write loop guard now logs both when it fires (ignoring a
  matched echo) and when it doesn't (a genuine manual change detected).
- Every switch turn-on/turn-off is logged explicitly, including the
  "already in the right state, nothing to do" case.
- One `.info()`-level line was added on Coordinator startup (zone/room
  counts, restored runtime state) — this one shows at the **default** log
  level with no toggle needed, directly answering "I used to see it load."

**Not built:** a custom Options Flow "log level" selector. Considered and
declined for the same reason as the log file — `Settings → System → Logs`
plus the `logger:` YAML block already give full control over exactly this
per-integration, and a second, non-standard way to do the same thing
would just be surface area to maintain without a corresponding benefit.

### Infinite recursion: a `ZealRoomThermostat` selected as its own room's TRV — RESOLVED (fixed, two layers)
**Finding:** first real dev-rig testing (Generic Thermostat + template
sensors as dummy TRVs, per the confirmed test-plan approach) produced a
runaway stack trace alternating `climate.py:async_set_temperature` and
`coordinator.py:async_propagate_room_setpoint`, logged repeatedly with no
end.

**Root cause:** the Options Flow's TRV picker (`_discover_area_entities`,
filtered only by `domain == "climate"`) didn't distinguish a genuine
physical TRV from a `ZealRoomThermostat` entity the integration itself had
created — both are `climate` domain entities. If a `ZealRoomThermostat`
ever ends up assigned to the same HA Area as the room it belongs to (an
entirely reasonable thing for a user to do while tidying up Areas/organizing
a dashboard — a "Living Room Thermostat" entity genuinely feels like it
belongs in the Living Room Area), it gets discovered and offered/pre-ticked
as if it were a TRV for that room. Once saved, calling
`async_set_temperature` on the thermostat triggers
`async_propagate_room_setpoint`, which calls the `climate.set_temperature`
service on every "TRV" in the room — including, now, itself. That service
call re-invokes the same entity's `async_set_temperature` synchronously,
which propagates again, unboundedly. The self-write loop guard doesn't
catch this because it only intercepts *state-change events*; this
recursion happens through direct method calls within the same call stack,
before any event fires.

**Decision: fixed at both layers, not just one.**
1. **Prevention** — `_discover_area_entities` now excludes any entity
   whose `entry.platform == DOMAIN` (i.e. anything ZEAL itself created)
   from ever being discovered/offered as a TRV or sensor candidate,
   regardless of what Area it ends up assigned to.
2. **Defense in depth** — `Coordinator.own_thermostat_entity_ids()` (new,
   public — also used by `diagnostics.py` below) returns the entity_id of
   every currently-loaded `ZealRoomThermostat`.
   `async_propagate_room_setpoint` now filters these out of the TRV list
   on every single call before writing anything, and logs an `.error()`
   (not just `.debug()`, since this indicates a config problem worth
   surfacing loudly) if it finds and skips one. This is deliberately
   **not** just a config-flow fix, since it also protects any zone that
   was already saved with the bad config *before* this fix existed — the
   user doesn't have to notice and manually correct their config first for
   the crash to stop; it stops on the very next propagation regardless.

**Not touched:** `_register_state_listener`. It runs during
`Coordinator.async_setup()`, which happens *before* the climate platform
is forwarded/loaded (see `__init__.py`'s setup order) — `room_thermostats`
is always empty at that point, so filtering by it there would be
ineffective, not just redundant. The real fix belongs in
`async_propagate_room_setpoint`, since that's the method that actually
makes the recursive service call, checked fresh on every call regardless
of timing.

### `diagnostics.py` added — direct answer to "let me see what's configured"
**Context:** raised during the same debugging session — the lack of any
single place to see the full current zones/rooms/TRVs/sensors
configuration made the recursion bug above harder to spot than it should
have been; reopening Configure and clicking through every zone/room, or
reading debug logs, were the only options.

**Decision:** built `diagnostics.py`, implementing HA's standard
`async_get_config_entry_diagnostics` — gives a **Download diagnostics**
button directly on the integration card (`Settings → Devices & Services →
ZEAL HVAC System → ⋮`), producing a structured JSON dump of every zone,
every room, every TRV/sensor with live state, each room's thermostat
target/mode, and whether any configured TRV is (still) one of ZEAL's own
entities (directly surfacing the bug above, if it recurs in some other
form). This is HA's idiomatic mechanism for exactly this need — not a
custom dashboard tab, which Home Assistant's Settings UI has no
per-integration extension point for anyway. The bundled Lovelace card
originally planned for Milestone 4 remains the fuller, always-visible
answer to the same underlying "what's configured" question; this is the
one-click structured-data version available immediately, without waiting
for that milestone.

No fields currently need redaction (`TO_REDACT` is an explicit empty set,
not omitted — ZEAL's config has no credentials or location data) but the
check is left in place deliberately so a future schema addition doesn't
silently need it and get missed.

**Manifest version bumped** 0.8.1 → 0.9.0 (both a real bug fix and a new
capability in one release).

---
*Part of the [ZEAL project wiki](Home) — see [Home](Home) for the full page index.*
