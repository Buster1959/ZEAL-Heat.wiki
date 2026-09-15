## 1. Purpose

Replace the previous AppDaemon-based ASHP heating control (`ashp_controller.py`,
`heating_admin_api.py`, `ashp_rooms.json`) with a single, self-contained Home
Assistant **custom integration**, distributable via HACS, that lets a user
configure zones/rooms/TRVs/sensors and time-based setpoint schedules entirely
through the native HA UI — no external AppDaemon dependency, no standalone
webserver, no separate config-editing card to install.

### 1.1 Working name: ZEAL (draft, not final until v1)

**Zoned, Efficient, Adaptive, Learning.** Currently used to reflect the
project's scope beyond a single heat source — zoned control, multi-fuel
efficiency, adaptive boost behaviour, and the learning/schedule-suggestion
direction in §9 — while remaining distinct from existing HACS projects in
this space (`zoned-heating`, `zonal-heating`, `multizone_generic_thermostat`,
`versatile_thermostat`). Checked against GitHub/HACS/HA community search on
2026-08-16 with no name clash found; worth a repeat check immediately before
the V1 public release (§7 milestone 6) in case of newer entrants — and before
treating the name as locked in generally, since this whole project is a draft
until v1 is tagged, naming included.
`jmcollin78/versatile_thermostat` is not a naming clash but is the closest
conceptual neighbour (multi-heat-source, adaptive, learning-capable,
actively maintained, 1,000+ stars) and worth reviewing for feature
differentiation ahead of a public release.

**Repo rename: done. Code-level rename: also done (17 Aug 2026), still
draft.** The GitHub repo is renamed to `Buster1959/ZEAL` (was
`Buster1959/Heating_Controller`), `manifest.json`'s `documentation`/
`issue_tracker` URLs updated to match. As of 17 Aug 2026 the code matches
too: domain `zeal` (was `ashp_zone_control`), folder
`custom_components/zeal/`, manifest name "ZEAL HVAC System" (was "ASHP Zone
Control"), and class names `ZealCoordinator`, `ZealOverrideSwitch`,
`ZealDemandSensor`, `ZealConfigFlow`, `ZealOptionsFlow` (were
`AshpZoneCoordinator`, `AshpZoneOverrideSwitch`, `AshpZoneDemandSensor`,
`AshpZoneControlConfigFlow`, `AshpZoneControlOptionsFlow`). Still not
treated as final — this project is a draft until v1 is tagged, naming
included, and any of it may change again. **This was a breaking change**
for anyone who'd already set up a config entry under the old
`ashp_zone_control` domain: HA treats the domain as part of a config
entry's stored identity, so the rename doesn't carry an existing install
forward automatically — remove the old integration instance and add it
fresh under `zeal`. See the Decisions Log (§5) for the full entry.

### 1.2 Second rename: ZEAL → ZEAL-Heat (13 Sep 2026)

The project (repo, README, docs and brand artwork) was renamed again from
`ZEAL` to **ZEAL-Heat**, to sit alongside its sibling product `ZEAL-Dry` under
the shared ZEAL family. The `zeal` domain, folder and class names above were
**not** touched by this second rename — only the repo name, display name and
documentation. See the Decisions Log (§5, "Second rename — ZEAL → ZEAL-Heat")
for the full entry, including a manifest metadata gap found and closed on 15
Sep 2026. This page's naming history above is left as originally written.



---
*Part of the [ZEAL-Heat project wiki](Home) — see [Home](Home) for the full page index.*
