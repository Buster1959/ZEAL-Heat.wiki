## 5. Decisions Log

### Per-room occupancy and stay-long guest comfort — RESOLVED (implemented)

**Decision:** Occupancy setback is opt-in per room and remains separate from
`active`. An unoccupied room stays active and follows its configurable setback.
Occupancy is manual or follows one Home Assistant calendar; a manual choice
overrides the calendar until **Follow calendar** is selected. Calendar
unavailability retains the persisted last state, with occupied as the no-history
fallback.

During an occupied stay, a physical TRV or canonical room-thermostat change is
stored as an offset from the underlying weekly target. The offset follows later
schedule transitions, updates on further guest adjustments, survives restart,
and clears when occupancy ends. Target precedence is Away, unoccupied setback,
Quick Change, occupied-stay comfort offset, then schedule. Existing write-echo,
delayed-device, multi-TRV, 5–30°C clamp and actuator protections remain in the
same canonical path. The feature is disabled by default for legacy rooms.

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

**Decision:** Away/holiday mode is part of Milestone 4 (Scheduling), not
standalone, because both use the same canonical ZEAL room-setpoint path. The
final Block 8 design gives the administrator three mutually exclusive choices:
**Off**, a native HA `calendar` entity (Google Calendar, Local Calendar,
CalDAV), or one exact **start and end date/time** period. Calendar mode is
active while the entity state is `on`; a date range is start-inclusive and
end-exclusive in Home Assistant's configured time zone. Either active source
forces every active room to one global Away target (default 12°C), overriding
the time-based schedule. Scope is global rather than per-zone, since a holiday
Away mode naturally applies to the whole house. **Built in Block 8.**

The implemented precedence is: Zone Manual Override remains the highest
actuator authority; room setpoints use Away, then an existing Quick Change
hold, then a manual thermostat change until the next transition, then the
weekly schedule. New Quick Change requests are rejected while Away is active.
An existing hold is paused and resumes after Away if it has not expired.
Restart reconciliation, calendar state changes, date boundaries, inactive-room
exclusion and manual-change reassertion are automated-test contracts.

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

### `[ZEAL]` display-name suffix — added for human clarity, not as the safety mechanism
**Context:** live testing (screenshot of an entity picker) confirmed the
exact confusion the recursion bug above was rooted in: `ZealRoomThermostat`
and the dummy/real TRV it controls can very plausibly share an identical
display name (both landing on "<Room> Thermostat" - a Generic Thermostat
helper and several real TRV integrations both commonly default to this),
distinguishable in most UI pickers only by a small, easy-to-miss device
subtitle.

**Decision:** append `" [ZEAL]"` to `ZealRoomThermostat`'s display name -
e.g. "Living Room Thermostat [ZEAL]". Explicitly **not** the actual
exclusion mechanism, which remains `own_thermostat_entity_ids()` /
`entry.platform == DOMAIN` (§ the recursion-bug entry above) - checking
the entity registry's real owner rather than string-matching a display
name, since the latter would silently stop working the moment someone
renamed the entity in the UI and dropped the suffix, and the former can't
be broken that way. `[ZEAL]` is a readability aid layered on top of an
already-solid guard, not a replacement for it.

**Technical note:** `[ZEAL]` only ever appears in the display name -
entity_ids cannot contain brackets (HA only allows lowercase
letters/digits/underscores), so the actual generated entity_id will have
brackets stripped/converted by HA's own auto-slugify (something like
`climate.living_room_thermostat_zeal`), not appear as literal text with
brackets in it.

**Manifest version bumped** 0.9.0 → 0.9.1 (cosmetic display-name change,
no schema/behaviour change).

### All-TRVs-off pump protection override — RESOLVED (implemented)
**Finding, from live testing:** the Coordinator's demand logic never
looked at a TRV's own state (`hvac_mode` - closed/open), only the
temperature comparison (room sensor vs. `ZealRoomThermostat` target).
That means if every physical valve in a zone were manually closed
(`hvac_mode: off`), the pump could still be commanded on by the
temperature-based calculation, pushing water around a fully closed loop
with nowhere to go - a real dead-heading risk for the pump, independent
of whether the software "thinks" a room wants heat.

**Decision:** added `_zone_all_trvs_off()` - true only when *every* TRV
across every active room in the zone is confirmed `state == "off"`.
Deliberately conservative: any TRV that's unavailable, or in any state
other than literally `"off"`, is treated as "might still be open" and
does **not** trigger the override - it only fires when every TRV's state
is actually known and closed, never on an uncertain reading. When it
fires, `needs_heat` is forced to `False` for that zone regardless of what
the temperature calculation said, and the demand sensor's
`demanding_rooms` attribute is replaced with an explanatory line rather
than left showing stale "demanding" reasons that are no longer being
acted on.

**Turning back off is immediate; turning back on still respects the
re-enable delay - no separate code needed for either.** Turning a switch
off was never delay-gated in the first place (only turning back *on* is),
and TRVs are already tracked entities (`_register_state_listener`), so a
valve's `hvac_mode` changing triggers a near-instant refresh the same way
a temperature change already does - the override check runs on that very
next evaluation, no polling delay involved. Once even one TRV moves off
`"off"`, the override stops suppressing and `needs_heat` reverts to
whatever the normal temperature-based calculation says, gated by the
zone's existing `reenable_delay` exactly as before - this needed no new
code, since forcing a switch off through this path goes through the exact
same `_async_apply_zone_switches` logic (and therefore the same
`_last_off_time` bookkeeping) as any other off transition.

**Manifest version bumped** 0.9.1 → 0.9.2.

### Startup log line now stamps the live manifest version — RESOLVED
**Finding:** a user-reported stack trace turned out to be stale (line
numbers didn't match any code that had actually existed at those line
positions in the current version) - but there was no way to tell that
from the log alone. HA's log search/viewer surfaces the whole persisted
log file, mixing old and current entries with no visible boundary, and
the Coordinator's own startup line didn't say which version had produced
it.

**Decision:** the startup `.info()` line now reads the version directly
from the loaded manifest via `homeassistant.loader.async_get_integration`
- not a hardcoded/duplicated constant, so it can never drift out of sync
with `manifest.json` - and includes it in the log line itself:
`"ZEAL Coordinator started (version %s): ..."`. Every future log capture
is now unambiguously self-describing about which code produced it,
closing exactly the gap that made the stale-trace incident hard to
resolve quickly.

**Manifest version bumped** 0.9.2 → 0.9.3.

### Full startup banner — RESOLVED (implemented)
**Context:** the single-line startup summary (0.9.3) wasn't enough - no
clear visual boundary marking where a session starts in a scrolling raw
log, and no room-level detail. The user restarts the whole of HA (not
just reloads the integration) on every code change, so a startup banner
reliably marks the start of each real testing session and is worth being
thorough, since it only runs once per restart, not per evaluation cycle.

**Decision:** `Coordinator.async_log_startup_banner()` now logs, all at
`.info()` level (no debug logging required):
- A `====...====` separator, top and bottom, around the whole block -
  unmistakable when scrolling a raw log for where a session begins.
- Per zone: whether it's actually **ACTIONED** (has a switch configured)
  or not, its switch entity, heat source, re-enable delay, and room count
  (active/inactive split).
- Per active room: TRV count and entity_ids, sensor count and entity_ids,
  and its registered `ZealRoomThermostat` entity_id.
- Per inactive room: a one-line "excluded from demand" note.
- A closing summary line: total zones actioned, total active rooms,
  restored runtime state count.

**Timing bug caught and fixed before it shipped, not after:** the first
draft logged this from inside `Coordinator.async_setup()`, which runs
*before* `hass.config_entries.async_forward_entry_setups()` in
`__init__.py` - meaning `room_thermostats` is always empty at that point,
since the climate platform hasn't loaded yet. Every room would have shown
"thermostat=not yet registered" on *every single startup*, regardless of
whether anything was actually wrong - misleading noise dressed up as a
diagnostic. Fixed by moving the call (now `async_log_startup_banner()`,
made public since it's called across modules) out to `__init__.py`,
after both `async_forward_entry_setups()` and
`async_config_entry_first_refresh()` complete - by which point every
room's thermostat really has had the chance to register.

**Manifest version bumped** 0.9.3 → 0.9.4.

### Zone switch entities weren't tracked - slow self-heal after startup race — RESOLVED
**Finding, from live logs across three separate restarts:** every
occurrence of `"Switch ... is unavailable, skipping"` happened within
seconds of a restart and never recurred later in the same session -
the signature of a startup race, not an ongoing logic bug. Root cause:
the user's dev-rig pump switches are `template:` platform entities,
which take a moment to initialise after HA restarts (the Template
integration has to load and evaluate its Jinja). ZEAL's Coordinator does
its first evaluation immediately after its own platforms finish loading,
with no guarantee that happens *after* Template has finished setting up
those switches.

That startup race alone would be minor and expected - what made it worse:
**the zone's switch entity itself was never included in the set of
entities ZEAL listens to for state changes** (`_register_state_listener`
only tracked TRVs and sensors). So once the switch *did* become
available a moment later, nothing triggered an immediate re-check -
it just sat there until the next periodic poll, up to 60 seconds later.

**Decision:** added each zone's switch entity to the tracked set. A
switch transitioning from unavailable to available (or any other state
change, including a manual toggle outside ZEAL) now triggers the same
near-instant refresh that a TRV/sensor change already does, rather than
waiting up to a minute. Also reworded the warning message itself to
explain that this is usually transient right after a restart and
self-corrects, versus something worth investigating if it persists -
previously gave no indication which case applied.

**Manifest version bumped** 0.9.4 → 0.9.5.

### "Pump never turns off" incident — RESOLVED (not a ZEAL bug; test-harness wiring mismatch)
**Full incident, worth recording since it spanned several exchanges:**
live testing showed both zone switches staying off despite dashboard tiles
showing room sensors far colder than their targets. Multiple diagnostics
dumps and a screenshot all showed `sensor.living_room_temperature`
correctly at `20.0°C`, while the dashboard's adjustable slider read
`0.0°C`. Root cause, confirmed via Developer Tools → States: the user's
test YAML defines `input_number.living_room_dummy_temperature`, which
`sensor.living_room_temperature`'s template actually references - but the
dashboard had, at some point while it was being rebuilt for clearer
naming, ended up wired to a *different*, similarly-named
`input_number.living_room` that nothing downstream reads. Two genuinely
disconnected entities that looked like the same thing. **Confirmed not a
ZEAL bug** - the Coordinator had been correctly reading the real
configured sensor the entire time; the value being adjusted just wasn't
the one connected to it. No code fix needed for the incident itself.

### Per-sensor and per-math-step debug logging — RESOLVED (implemented)
**Context, directly motivated by how long the incident above took to
diagnose:** the existing debug logging showed each room's *final*
setpoint/temperature/verdict, but not the individual sensor readings that
fed into it, or the arithmetic itself - exactly the visibility that would
have caught the incident above in seconds instead of several exchanges
and multiple diagnostics round-trips.

**Decision:** `_room_temperature` now logs every individual sensor's
entity_id and value as it's read (`sensor %s = %s`), not just the final
averaged result - and explicitly logs when a sensor is skipped as
unavailable, and when more than one sensor is being averaged together.
`_evaluate_zone` now logs which thermostat entity and which sensor
entity_ids are being read for each room *before* showing the result, and
states the arithmetic explicitly: `Setpoint - Temperature = X - Y = Z`,
followed by the `> 0` / `<= 0` comparison that decides demand - not just
the final "DEMANDING"/"satisfied" verdict as before.

**Deliberately not built: a separate custom "Debug_Level 1/2/3" setting**
(as originally suggested, modelled on the old `ashp_controller.py`'s own
scheme). All of this new detail sits at the same standard `.debug()`
level as everything else - HA's existing binary debug on/off (`⋮ →
Enable debug logging`, or the `logger:` YAML block) already gates it
completely; a second, custom-graduated verbosity control on top would
duplicate a mechanism the platform already provides for free, consistent
with the same reasoning that ruled out a bespoke log file/log-level
Options Flow field earlier in this log.

**Manifest version bumped** 0.9.5 → 0.9.6.

### Deterministic dev/test fixture — added
**Context:** directly motivated by the incident immediately above -
several hours were spent debugging what turned out to be a hand-built
test rig with two similarly-named `input_number` entities, one adjusted,
one actually read, silently disconnected from each other.

**Decision:** added `test_fixtures/dev_environment.yaml` (+ companion
`SETUP.md`) - a single, versioned, guaranteed-consistent 2-zone/6-room
dummy rig (`Floor1`/`Floor2` × `RoomA`/`RoomB`/`RoomC`), each room with
exactly one `input_number` driving its temperature (no second,
similarly-named entity to desync from), one dummy TRV
(`generic_thermostat`), and one pump switch per floor
(`switch.floor1_pump` "Pump Floor 1", `switch.floor2_pump` "Pump Floor
2"). Deliberately abstract naming (`Floor1 RoomA`, not `Kitchen`) - a
name nobody would pick for a real room can't collide with anything else
in a real or future test instance, structurally ruling out the exact
category of bug that motivated building this.

Referenced from `TEST_PLAN.md` §2 as a faster alternative to the
UI-only single-room walkthrough already there for multi-zone/multi-room
testing; the UI-only path remains for anyone who wants zero YAML edits
or just needs one quick isolated room.

**Still requires one manual step outside YAML's reach:** HA Areas aren't
YAML-configurable, and ZEAL's Options Flow discovers TRVs/sensors by
Area - so 6 Areas still need creating and entities assigning to them by
hand, documented step-by-step in `SETUP.md`. This can't be automated away
by the fixture itself, only made unambiguous once done.

### Companion dashboard fixture — added; one real bug caught before it shipped
**Context:** a ready-made dashboard for the fixture (dummy TRVs and ZEAL
thermostats side by side, per zone) was proposed and drafted. Checking it
before storing it caught a real, easy-to-miss mistake: the Floor2
section's "ZEAL Floor 2 Room A" tile had the right label but pointed at
`climate.zone_1_floor1_rooma_thermostat_zeal` - Floor1's entity, not
Floor2's. Since every room defaulted to the same 20°C, this was
completely invisible in a screenshot - it would only have surfaced the
first time someone adjusted Floor1 RoomA expecting it to test Floor1 in
isolation, and watched Floor2 RoomA's tile move too. The exact shape of
bug this whole fixture exists to prevent, just relocated from a template
sensor to a dashboard config.

**Decision:** fixed and stored as `test_fixtures/dashboard.yaml`,
referenced from `SETUP.md`. Also surfaced a naming dependency worth
documenting while investigating the entity_id involved: a
`ZealRoomThermostat`'s auto-generated entity_id incorporates **both** the
zone name and the room name, not just the room - confirmed from a real
deployment (`climate.zone_1_floor1_rooma_thermostat_zeal`, from a zone
named "Zone 1"). `SETUP.md` updated to recommend naming the ZEAL zones to
match the switch naming ("Floor1"/"Floor2") for predictable entity_ids,
and to explicitly tell a future user to double-check entity_ids if they
adapt this dashboard rather than use it as-is - a dashboard that renders
without error tells you nothing about whether each tile points at the
entity its label claims.

### Orphaned devices/entities never cleaned up — RESOLVED (real bug, fixed)
**Finding:** the integration's device list showed 4 devices - "First
Floor", "Ground Floor", "Zone 1", "Zone 2" - while Configure showed only
2 zones actually existing ("Zone 1", "Zone 2"). "First Floor"/"Ground
Floor" were the zone names from before the fixture-based rig replaced
them - left behind as permanent ghost devices, still holding their old
override switch, demand sensor, and room thermostat entities.

**Root cause:** genuine gap, not user error. Home Assistant does not
automatically remove entities or devices when a config entry's saved
options shrink - `async_add_entities` calls only ever *add*. Nothing in
ZEAL proactively removed a device/entity for a zone or room deleted via
Configure, so every rename-by-remove-and-recreate (as opposed to editing
a zone in place) left the old one behind forever, accumulating silently.

**Decision:** added `_async_cleanup_orphaned_entities()` in `__init__.py`,
run after platforms load on every setup/reload. Two checks, since they
catch different cases:
- **Whole zone removed:** its device (identified via
  `(DOMAIN, f"{entry_id}_{zone_id}")`) no longer matches any zone in the
  current config → `device_registry.async_remove_device()`, which
  cascades to remove every entity registered under it (override switch,
  demand sensor, every room's thermostat - all of a zone's rooms share
  that zone's device).
- **Room removed from a zone that still exists:** the zone's device is
  still valid, so the check above wouldn't catch it - checked
  independently via each `ZealRoomThermostat`'s own `unique_id`, which
  embeds the room_id directly
  (`f"{entry_id}_{room_id}_thermostat"`) →
  `entity_registry.async_remove()` if that room_id is no longer current.

**Self-healing for existing installs, not just future-proofing:** this
runs on every restart, comparing against whatever's currently saved -
so a user who already has ghost devices (as found here) gets them
cleaned up automatically on the very next restart after updating, no
manual device-deletion required.

### Automated pytest suite — added, verified genuinely passing (not just written)
**Context:** the dev-environment testing session on 18 Aug 2026 involved
clicking through many TRV up/down combinations by hand across multiple
zones/rooms - real time cost, and no way to re-check "did this still work"
after a later code change without redoing all of it manually.

**Decision:** added `tests/` - `pytest-homeassistant-custom-component`
based unit tests against the Coordinator's actual logic
(`_room_temperature`, `_evaluate_zone`, `_zone_all_trvs_off`,
`own_thermostat_entity_ids`/self-write guard), using a zone/room shape
matching the project's own `dev_environment.yaml` fixture. Covers the
combination matrix that took real manual time to click through: room
satisfied/demanding at the exact threshold, any-one-room-demanding
triggering the zone, inactive rooms and `hvac_mode: off` both correctly
excluded, the highest-TRV-setpoint fallback when a thermostat hasn't
registered yet, the all-TRVs-off override firing only on confirmed (never
uncertain) readings, and a direct reproduction of the self-referencing-
TRV incident from earlier this session, confirming propagation skips it.

**Actually verified, not handed over untested:** installed
`pytest-homeassistant-custom-component` in a real clean virtualenv in the
sandbox this was built in, copied the actual `custom_components/zeal`
source in, and ran the suite for real - 21/21 passing in well under a
second, including one real fix along the way (a service-call mock that
needed HA's own "register a fake service handler" pattern instead of
`unittest.mock.patch.object`, which fails against HA's `__slots__`-based
`ServiceRegistry`).

**Deliberately shipped as a reusable project asset, not a one-off
debugging script** - referenced from `TEST_PLAN.md` as the fast path for
verifying the Coordinator's own logic, with its own `tests/README.md`
covering setup, what's covered, what isn't yet, and a norm for future
contributors: reproduce a bug as a failing test before fixing it, so it
can't silently regress later.

### Sensor/TRV offline handling — design agreed, deferred to after Milestone 4
**Full design captured in §7, Milestone 4.5** rather than duplicated here
— summary: transient/self-healing (not a persistent `active=False`
write), a stable-`notification_id` persistent notification with a
matching recovery notice, a short debounce before treating an
unavailable reading as a real fault, and battery-level (20%/10%)
monitoring flagged as a companion idea for later, not designed yet.
Deliberately sequenced after Scheduling — real Coordinator hardening,
not new functionality, and not blocking anything else in the meantime
since the underlying degrade-gracefully behaviour already works today;
only the visibility (notifications) is actually missing.

### Milestone 4 schedule design finalised — 19 Aug 2026
**Decisions, confirmed against a real reference (the user's prior Fibaro
Home Center schedule: `06:00–08:00 19°C, 08:00–15:00 15°C, 15:00–22:00
X°C, 22:00–00:00 X°C, continuing until next day's 06:00 start`):**

- **Up to 4 schedule entries per room, total** (not per-day) — each
  entry carries its own day-scope, so 4 total is the natural ceiling for
  "up to four setpoints a day," rather than a separate per-day cap that
  gets confusing once entries can span different day-scopes.
- **Day-scope per entry**, one of four presets: **Every day** /
  **Weekdays** / **Weekends** / **Individual days** (reveals a Mon–Sun
  picker). Stored underneath as a plain resolved list of days only — the
  preset itself isn't persisted. Re-opening an entry for editing infers
  which preset to show as selected by comparing the resolved list against
  each preset's implied set (all 7 → Every day; exactly Mon–Fri →
  Weekdays; exactly Sat–Sun → Weekends; anything else → Individual days,
  ticked accordingly). Fully deterministic, no ambiguity, one less thing
  to keep in sync.
- **Between entries: hold the value of whichever entry's time has most
  recently passed, wrapping past midnight to the last entry of the
  previous day if none in the current day yet qualify.** No explicit "end
  time" stored — each entry only needs a start time and setpoint; the
  next entry's start time is implicitly the previous one's end. Confirmed
  against the Fibaro reference schedule above: `22:00–00:00` isn't really
  a fourth bounded window in this model, it's simply "22:00's setpoint
  holds through midnight until 06:00 starts the next entry" - exactly
  what "hold until next entry, wrap past midnight" produces with no
  special-casing.
- **Time precision: hour:minute** (e.g. `06:00`), matching every other
  time-based UI in the project.
- **Clone/copy between rooms.** When editing a room's schedule, an option
  to copy another room's existing entries in as a starting point. **A
  one-time copy, not an ongoing link** — editing the copy afterward never
  touches the source room's schedule. A synced/linked schedule (rooms
  staying in lockstep against future edits) was explicitly not what was
  meant and is a materially bigger feature, not built.

**Schema (per room, replacing nothing - purely additive to the existing
room dict):**
```
room.schedule: [
  { time: "06:00", setpoint: 19.0, days: ["mon","tue","wed","thu","fri","sat","sun"] },
  { time: "08:00", setpoint: 15.0, days: [...] },
  { time: "15:00", setpoint: X,    days: [...] },
  { time: "22:00", setpoint: X,    days: [...] },
]
```
No per-entry ID needed (unlike zones/rooms, which need stable IDs since
TRVs/sensors and other config reference them across sessions) — a room's
schedule is always read and rewritten as one complete ordered list of
≤4 entries during editing, the same pattern already used for
`room.trvs`/`room.sensors`.

**Firing:** one `async_track_time_change` callback per unique
time-of-day across all rooms (not a per-minute poll), calling each
matching room's `ZealRoomThermostat.async_set_temperature()` when its
time and day match — reusing the existing
`Coordinator.async_propagate_room_setpoint()` path unchanged, the same
one manual thermostat changes already go through. No new write path
needed; scheduling is "trigger the thing that already exists, on a
timer."

### Setpoint safety clamp — added, directly ahead of real-hardware deployment
**Context:** raised while planning a real-home shadow-mode deployment
(dummy switches, real TRVs/sensors, AppDaemon disabled, 19 Aug – ~19 Oct
2026) — motivated by a specific past experience with an earlier Lua/Fibaro
heating system: a logic bug drove a room to an extreme temperature
overnight, undiscovered until it had already been a problem for hours.

**Finding:** `ZealRoomThermostat` declares `_attr_min_temp`/
`_attr_max_temp` (5–30°C), but this is UI-only — confirmed Home Assistant
does not enforce it server-side on the underlying `climate.set_temperature`
service call. Nothing in the code actually stopped an out-of-range value
(a math bug upstream, or eventually a Milestone 4 scheduling bug) from
reaching a real TRV unclamped.

**Decision:** the same bounds are now genuinely enforced, not just
declared, at two independent points:
- `ZealRoomThermostat.async_set_temperature` — the entry point for any
  value entering the system, whichever caller it comes from.
- `Coordinator.async_propagate_room_setpoint` — the actual point of
  real-world effect (the real TRV write), and specifically the path
  Milestone 4's scheduling will call into, which might not always route
  through the entity's own `async_set_temperature` first. Deliberate
  belt-and-braces: a bug in one layer should never be the only thing
  standing between a bad value and a real TRV.

Both log a `.warning()` (not `.debug()`) when a clamp actually fires,
since this should never happen in normal operation and is meant to stand
out from ordinary chatter during a long unattended run. Bounds moved to
`const.py` (`SETPOINT_MIN_TEMP`/`SETPOINT_MAX_TEMP`) as a single source
of truth shared by both files, rather than duplicated numbers that could
drift out of sync.

**Verified, not just written:** 4 new tests (95°C, -5°C, 0°C all clamp
correctly; a sane value like 21.5°C passes through untouched) — full
suite 25/25 passing.

### Sensor/TRV offline handling — built same-day, brought forward ahead of Scheduling
**Context:** design was agreed and parked until after Milestone 4 earlier
today. Reconsidered within the same session, directly ahead of a real
2-month shadow-mode deployment (19 Aug – ~19 Oct 2026) starting the next
day, with a known low-battery sensor already in hand - genuine, immediate
value outweighed the original sequencing rationale.

**Built exactly as designed**, full detail in §7 Milestone 4.5 rather
than duplicated here: `Coordinator._async_check_entity_health()`,
time-based debounce (`OFFLINE_DEBOUNCE_SECONDS`, `const.py`),
`persistent_notification.create`/`.dismiss` with a stable
`notification_id`, transient/self-healing (no `room.active` write).

**One refinement beyond the original design:** the notification message
now states whether other coverage remains for that room/entity-kind, not
a single generic message — genuinely different situations ("this TRV is
down but its sibling still covers the room" vs. "this room has lost all
TRV coverage") warranted saying so explicitly rather than treating every
offline event identically.

**One real gap deliberately left open, not silently dropped:** staleness
detection. This catches an entity reporting `unavailable`/`unknown`/
missing, but not one that simply stops updating while still showing its
last normal-looking state — a common failure mode for a dying Zigbee
device. Flagged as a fast follow-up, not built in this pass, given the
time pressure of shipping ahead of tomorrow's deployment.

**Verified, not just written:** 6 new tests using `pytest_freezer` to
control time precisely for the debounce window - one real test-isolation
mistake caught and fixed along the way (the first draft reused the
shared multi-room `floor1_zone` fixture without setting every entity's
state, so unrelated rooms' untouched entities also crossed the debounce
threshold and fired unintended notifications; fixed by giving each test
its own isolated single-room zone). Full suite 31/31 passing.

### Staleness detection — closed the Zigbee gap flagged in the previous entry, same session
**Context:** raised directly - "truly fail safe... Z-Wave is good for
fail and response, but ZigBee not so." Z-Wave reliably marks a
dead/unreachable node `unavailable` via its own health-check and routing
acknowledgements; Zigbee has no equivalent guarantee. A dying Zigbee
device can simply stop reporting while Home Assistant keeps showing its
last real value indefinitely, looking completely normal - invisible to
every check in the codebase that only tested `state.state in
UNAVAILABLE_STATES`. This wasn't only a gap in the offline-notification
system (previous entry) - it meant the *actual demand calculation*
(`_room_temperature`) could keep trusting a frozen sensor reading
forever, silently driving real heating decisions off stale data.

**Verified before designing anything:** searched to confirm
`state.last_reported` exists and does what was needed, rather than
assume - added to Home Assistant 2024.3+ specifically to distinguish "a
device reported in, even with an unchanged value" from `last_updated`/
`last_changed`, which only move when the value or an attribute actually
changes. This distinction matters directly: using `last_updated` instead
would have false-positived on a sensor sitting at a perfectly stable,
genuinely healthy reading for hours - exactly the kind of over-eager
"crying wolf" that would undermine trust in the whole feature.

**Decision:** added `Coordinator._get_usable_state(entity_id)` - a single
shared helper checking availability AND staleness together (via
`last_reported` against `STALE_THRESHOLD_SECONDS`, default 3600s,
`const.py`), returning the `State` or `None`. Replaced the scattered
`state is None or state.state in UNAVAILABLE_STATES` checks with it
everywhere a reading is *trusted* for a real decision:
`_room_temperature`, `_room_setpoint` (TRV fallback), `_zone_all_trvs_off`
(now also correctly refuses to confirm "off" from a stale reading,
consistent with that method's existing documented conservatism), and the
offline-notification health check itself. Deliberately **not** applied to
the two write paths (`async_propagate_room_setpoint`,
`_async_apply_zone_switches`'s switch check) - sending a command doesn't
require having recently trusted the target's own self-reported reading,
only that it isn't confirmed unavailable.

**Verified, not just written:** 7 new tests, including one specifically
proving the anti-false-positive property (a stable reading well under the
threshold must NOT be flagged stale) - without that test, a naive
implementation using the wrong timestamp field could look correct while
actually being the very over-eager failure mode being guarded against.
Full suite 38/38 passing.

**Not built:** per-install configurability of `STALE_THRESHOLD_SECONDS` -
still a single global default, same open item as `OFFLINE_DEBOUNCE_SECONDS`
already carried. Reporting intervals vary enormously by device, so a
fixed global default will eventually be wrong for someone; natural
extension once this needs to be tuned per-install, not before.

### Second rename — ZEAL → ZEAL-Heat (13 Sep 2026)
**Context:** the working name adopted in §1.1 (`ZEAL` — repo, domain `zeal`,
manifest name "ZEAL HVAC System") needed to distinguish itself from a sibling
product, `ZEAL-Dry`, launching under the same family. Repo `Buster1959/ZEAL`
renamed to `Buster1959/ZEAL-Heat`; `README.md` and every file under `docs/`
rewritten to `ZEAL-Heat` (commit `63cddea`, "Rename documentation to
ZEAL-Heat"); approved ZEAL-Heat brand artwork adopted the same session
(commit `b6e7786`, "Adopt approved ZEAL-Heat branding").

**Gap found and closed 15 Sep 2026:** the rename commit updated every doc file
but missed `custom_components/zeal/manifest.json` — its `name` field was still
the literal string `"ZEAL HVAC System"`, and `documentation`/`issue_tracker`
still pointed at the old `Buster1959/ZEAL` URL. Since HA displays manifest
`name` verbatim in Settings → Devices & Services and in the Add Integration
search, this meant the README's own instruction to search for "ZEAL-Heat HVAC
System" didn't yet match what installing users would actually find. Fixed by
updating those three manifest fields to match. **This is metadata-only, not a
domain change** — `domain` stays `zeal`, so no existing config entry, zone or
schedule is affected and no reinstall is required; a Home Assistant restart
(or integration reload) is enough to pick up the corrected name.

The wiki (this repository) was also brought in line with the ZEAL-Heat rename
in the same pass. §1 (Purpose and Naming) and this log's earlier entries are
left as the historical record of the original `ZEAL` working name and are not
retroactively rewritten.

---
*Part of the [ZEAL-Heat project wiki](Home) — see [Home](Home) for the full page index.*
