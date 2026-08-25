# Troubleshooting

## Equipment is missing from Setup

Confirm the entity is enabled and assigned to the selected Home Assistant Area.
ZEAL-owned thermostats are intentionally excluded from physical-equipment
pickers. Reload ZEAL after changing registry assignments.

## A save is rejected as stale

Another browser or process saved newer data. Reload, review the current state
and repeat the edit. ZEAL refuses to overwrite a newer revision.

## The weekly schedule is not controlling a room

Check active Away mode first, then Quick Change and manual room-thermostat
changes. Those sources have deliberate priority over the week. Confirm the room
is active and has a ZEAL room thermostat.

## Quick Change is disabled

Quick Change is blocked while Away is active. Use **End Away now** or wait for
the selected calendar/date source to end.

## The panel looks stale after an update

Restart Home Assistant and hard-refresh the browser, or fully close and reopen
the Companion app.

## The zone actuator is not changing

Check the zone Manual override, re-enable delay, usable temperature readings,
room active state and whether all physical valves are confirmed closed. Manual
override deliberately prevents ZEAL from touching the actuator.

## Collect useful diagnostics

Enable debug logging temporarily from the ZEAL integration card, reproduce the
problem, then disable it and download diagnostics. Configuration and audit JSON
are available separately under **ZEAL → Setup → Downloads**.

Review room/zone names and entity IDs before sharing any file. Never publish
Home Assistant credentials or access tokens. Report reproducible issues at
<https://github.com/Buster1959/ZEAL/issues>.
