## 1. Purpose

Replace the previous AppDaemon-based ASHP heating control (`ashp_controller.py`,
`heating_admin_api.py`, `ashp_rooms.json`) with a single, self-contained Home
Assistant **custom integration**, distributable via HACS, that lets a user
configure zones/rooms/TRVs/sensors and time-based setpoint schedules entirely
through the native HA UI — no external AppDaemon dependency, no standalone
webserver, no separate config-editing card to install.

### 1.1 Project name: ZEAL

**Zoned, Efficient, Adaptive, Learning.** Chosen to reflect the project's
scope beyond a single heat source — zoned control, multi-fuel efficiency,
adaptive boost behaviour, and the learning/schedule-suggestion direction in
§9 — while remaining distinct from existing HACS projects in this space
(`zoned-heating`, `zonal-heating`, `multizone_generic_thermostat`,
`versatile_thermostat`). Checked against GitHub/HACS/HA community search on
2026-08-16 with no name clash found; worth a repeat check immediately before
HACS submission (§7 milestone 6) in case of newer entrants.
`jmcollin78/versatile_thermostat` is not a naming clash but is the closest
conceptual neighbour (multi-heat-source, adaptive, learning-capable,
actively maintained, 1,000+ stars) and worth reviewing for feature
differentiation ahead of a public release.

**Rename status: repo done, domain/files/classes still pending.** The
GitHub repo is renamed to `Buster1959/ZEAL` (was
`Buster1959/Heating_Controller`) — `manifest.json`'s `documentation`/
`issue_tracker` URLs updated to match. Domain (`ashp_zone_control`),
manifest name ("ASHP Zone Control"), and class names
(`AshpZoneCoordinator`, `AshpZoneOverrideSwitch`, `AshpZoneDemandSensor`)
still reflect the old name — deliberately not yet touched. Agreed
approach: keep working against the current filenames/domain/class names as
they stand in GitHub for now; the remaining rename (files, domain string,
config entry migration for anyone who's already set up an instance)
happens as one deliberate pass, not gradually — a config entry's domain is
part of its stored identity in HA, so renaming the domain string requires a
migration path for existing installs, not just a find-and-replace.



---
*Part of the [ZEAL project wiki](Home) — see [Home](Home) for the full page index.*
