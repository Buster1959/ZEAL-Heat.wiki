## 3. Components

### 3.1 Backend (`custom_components/zeal/`)

- **Config Flow — built and done.** Names the integration instance only.
  A one-time `ashp_rooms.json` import step was originally planned but is
  now **explicitly out of scope, not deferred** — it would only ever be
  useful to the one existing install migrating off the old AppDaemon
  setup, not to anyone installing this from HACS. That migration is done
  by hand through the (already-built, already-tested) Options Flow
  instead — see §4.
- **Options Flow — built and working**, and more capable than originally
  scoped. A **Zone** is a user-named group of **Rooms** (e.g. "Ground
  Floor") with its own single heating actuator switch; a **Room** *is* an
  HA Area assigned to exactly one Zone (an Area can only belong to one Zone
  at a time — assigning it to a new Zone removes it from wherever it was
  before). The flow:
  1. **Zone menu** — add / edit / remove a zone, or finish and save.
  2. **Pick rooms** — an `AreaSelector(multiple=True)` to choose which
     Areas belong to this zone.
  3. **Name & switch** — name the zone and pick its single heating actuator
     switch.
  4. **Heat source** — pick ASHP / modulating (condensing) boiler /
     non-condensing boiler / other. Affects only the suggested value in
     the next step, not anything the demand-evaluation logic does — see
     Decisions Log (§5).
  5. **Re-enable delay** — pre-filled with the suggested delay for the
     heat source just picked, but a plain editable number from then on.
  6. **Per-room entities** — TRVs (`climate`) and temperature sensors
     (`sensor`, device_class `temperature`) are **auto-discovered** from
     the entity/device registry for that Area, pre-ticked, with a manual
     **active/inactive toggle per room** (see §5).
  - The success dialog renders a full Markdown summary of everything saved
    (Zone → switch → heat source → re-enable delay → Room → active
    TRVs/sensors), using HA's built-in `create_entry` description
    mechanism.
- **Coordinator** (`DataUpdateCoordinator`) — **built**, `py_compile`-clean,
  **not yet tested against live/dummy TRVs** (first real test is on the
  Proxmox rig). Ports the control loop from `ashp_controller.py`: reads TRV
  setpoints vs sensor temps per active room, decides per-zone demand,
  drives the zone's single switch entity, subject to a re-enable delay and
  the zone's manual override switch.
- **Zone → single switch, always.** Confirmed against real installs: a
  shared single-pump house split into ground-floor/first-floor zones, a
  dual-pump house with one switch per zone, a hotel with one switch per
  level. A zone never has more than one switch — the schema and Coordinator
  logic reflect this directly (`ZONE_SWITCH` holds one entity_id, not a
  list), rather than modelling a multi-switch-per-zone case that doesn't
  occur in practice.
- **Entities created per zone — built:** a diagnostic `sensor`
  (`ZealDemandSensor`) exposing current demand summary, replacing the
  old `input_text.<floor>_demanding_rooms` helper; and a manual override
  `switch` (`ZealOverrideSwitch`), replacing the old hand-created
  `input_boolean.<floor>_heating_override` helper — the integration creates
  it itself per zone, no manual HA helper setup required for new installs.
- **`ZealRoomThermostat` — built (17 Aug 2026), replaces two earlier
  designs.** One `climate` entity per active room (`climate.py`), the
  room's actual setpoint authority — not any individual physical TRV.
  Physical TRVs are slaved to it: the Coordinator propagates this
  entity's `target_temperature` to every TRV in the room whenever it
  changes, and detects an unexpected change on any physical TRV (a human
  adjusted it directly) by both updating this entity to match and
  re-propagating to the room's other TRVs — so a manual change on any one
  TRV becomes the room's setpoint everywhere, not just on the TRV someone
  touched. This **replaces**:
  - The earlier "room setpoint = highest setpoint among the room's TRVs"
    default (signed off, then superseded once a real per-room entity
    existed to be the actual authority instead).
  - A separate planned-but-never-built 2-hour "boost" mechanic (see the
    old design below, kept for history) — the thermostat entity is a
    cleaner solution to the same underlying problem (what happens when
    someone manually changes a TRV) and was built *before* Milestone 4's
    scheduler exists specifically to avoid retrofitting boost logic onto
    N TRVs per room after the fact.
  - `hvac_mode` (`HEAT`/`OFF` only for now) additionally lets a room opt
    out of demand entirely via the thermostat itself, not just the
    existing per-room `active` toggle.
  Multi-TRV/multi-sensor rooms otherwise unchanged: room **temperature**
  is still the **average** of active sensors (reduces single-sensor
  noise); it's just the **setpoint** side that moved from "highest TRV
  value" to "read from the room's thermostat entity."
- **Self-write loop guard — built** (not deferred to Milestone 4 as
  originally planned, once the thermostat entity made it necessary now).
  Every setpoint the Coordinator writes to a TRV via
  `async_propagate_room_setpoint()` is recorded in an in-memory
  `entity_id -> last written value` map. The state-change listener that
  detects "unexpected" TRV changes checks incoming state against this map
  first; a change matching the last value the Coordinator itself wrote is
  not treated as a new manual change. Per-TRV, not per-room or global,
  since it needs to catch any Coordinator-initiated write to that
  specific entity regardless of which room/trigger caused it.

<details>
<summary>Superseded design: the originally-planned 2-hour boost mechanic (kept for history, not built)</summary>

Where a room has more than one TRV, an unexpected setpoint change on any
one TRV (increase or decrease, treated symmetrically) would have been
interpreted as new demand for the whole room:
  - The new setpoint propagates to all other TRVs in the room.
  - The room enters a boost state for 2 hours from the time of the
    triggering change.
  - A further unexpected setpoint change on *any* TRV in the room while a
    boost is active resets the 2-hour window from that point, and updates
    which TRV is recorded as the trigger.
  - At boost expiry, the Coordinator would recompute the room's setpoint
    from the active schedule as it stands at expiry time, rather than
    reverting to a pre-boost snapshot.

Never built — superseded by `ZealRoomThermostat` above, which makes the
whole "temporary boost that expires" framing unnecessary: the thermostat
*is* the ongoing setpoint, indefinitely, until something else (eventually,
Milestone 4's scheduler) changes it — not a 2-hour deviation from some
other authority.
</details>

- **Anti-hunting: re-enable delay, not hysteresis — built.**
  `ashp_controller.py`'s own changelog: hysteresis was removed in favour of
  a 5-minute re-enable delay via a `last_off_time` dict, well before this
  rewrite started. The Coordinator ports the re-enable delay (a zone switch
  that just turned OFF won't turn back ON for `DEFAULT_REENABLE_DELAY`,
  default 300s), tracked per zone and persisted across restarts via
  `Store`. `hysteresis` and `open_threshold_delta` were both dead fields in
  the old `ashp_rooms.json` and are dropped from the schema entirely.
- **Scheduling — not yet built (Milestone 4).** Built in-house rather than
  depending on the HACS Scheduler Component, to honour the "single
  integration" goal: a stored list of `{zone_id, room_id|null, days, time,
  setpoint}` entries per config entry, applied via
  `homeassistant.helpers.event.async_track_time_change`. Away/holiday mode
  folds into this milestone rather than being built standalone, since both
  need the same new capability (writing a setpoint to a TRV via
  `climate.set_temperature`) — see §5.

### 3.2 Frontend

- A **bundled custom Lovelace card** (not yet built) for the parts Options
  Flow forms handle awkwardly — mainly the schedule grid (day × time ×
  setpoint) and an at-a-glance zone/room overview. Registered as a frontend
  resource by the integration itself, same pattern as Scheduler
  Component's own card.
- Everything else (picking entities, naming zones/rooms) uses native HA
  selectors inside Options Flow — **built**, and turned out to cover more
  than originally expected (area pickers, entity pickers scoped to a
  room's discovered entities, boolean toggles).
- **Brand icon — built and installed**, ahead of schedule. HA 2026.3+ lets
  custom integrations ship their own icon locally at
  `custom_components/zeal/brand/icon.png` (+ `icon@2x.png`),
  served through HA's own `/api/brands/integration/` proxy — no submission
  to the external `home-assistant/brands` repo needed. Spec: square PNG,
  transparent, 256×256 (+512×512 hDPI), trimmed to the subject.

### 3.3 Data model (current, as implemented)

```text
zones: [
  {
    zone_id:         <uuid>,
    name:            <str>,              # e.g. "Ground Floor" — user-set, not tied to an Area name
    switch:          <entity_id> | null, # exactly ONE heating actuator switch for this zone — never more
    heat_source:     <enum>,             # "ashp" | "modulating_boiler" | "non_condensing_boiler" | "other"
    reenable_delay:  <int>,              # seconds; user-editable, pre-filled from heat_source's suggested default
    rooms: [
      {
        room_id:  <HA Area id>,      # a Room IS an Area; no separate id needed
        name:     <str>,             # kept in sync with the Area's name
        trvs:     [<entity_id>, ...],
        sensors:  [<entity_id>, ...],
        active:   <bool>,            # default true — see §5, ported from ashp_rooms.json
      },
      ...
    ],
  },
  ...
]
```

Stored via `config_entry.options` (the Options Flow's source of truth,
auto-persisted by HA, triggers an automatic reload on every save) **and**
mirrored into a `Store` on every `async_setup_entry` call. The split is
deliberate: `entry.options` stays "what the user configured"; `Store` is
where the Coordinator keeps its own runtime state (last-off timestamps for
the re-enable delay) without writing back into config options, which would
trigger the update listener and reload in a loop.

**Migration note (switch field, breaking):** the switch field changed from
`switches: [<entity_id>, ...]` to `switch: <entity_id> | null` on
2026-08-16 to match the confirmed single-switch-per-zone reality. Any zone
already configured through the Options Flow before this change was saved
under the old key and will need its switch reassigned once the new code is
dropped in — the old list key is not read by the new code.

**Migration note (heat_source/reenable_delay, non-breaking):** both fields
added 2026-08-16, pulled forward from the future §9.2 design rather than
left theoretical, once it became clear `reenable_delay` genuinely needs to
differ by heat source *today*, not just for the later thermal-learning
feature (the 5-minute default was tuned for an ASHP specifically — see
Decisions Log). Any zone saved before this change simply falls back to
`HEAT_SOURCE_ASHP`'s suggested delay via `.get()` defaults in the
Coordinator and Options Flow — no reassignment required, unlike the switch
field above.

Dropped from the original `ashp_rooms.json` schema: `hysteresis` (dead
code — see §5), `open_threshold_delta` (dead code, dropped). `area_id` at
the zone level is gone too — a zone can now span multiple Areas, so it no
longer maps 1:1 to one.

**No longer planned** — the boost-mechanic schema fields below (`boost_active`,
`boost_started_at`, `boost_source_trv`) are obsolete, superseded by
`ZealRoomThermostat` (§3.1). A room's setpoint now lives on that entity's
own state, restored across restarts via HA's standard `RestoreEntity`
mechanism — **not** a new field in the `zones` config schema at all, so
this doesn't need a config-entry migration the way the switch field
rename did. The Coordinator's `_last_written_setpoint` map is real and
built, but it's in-memory only (per-TRV, not persisted to `Store` — it
only needs to survive between one write and the next state-change event,
not across restarts):

```
# Coordinator in-memory only, not persisted to Store, not part of the
# zones schema
_last_written_setpoint: { entity_id: float }
```



---
*Part of the [ZEAL project wiki](Home) — see [Home](Home) for the full page index.*
