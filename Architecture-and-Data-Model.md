# Architecture and Data Model

ZEAL-Heat is one independent Home Assistant custom integration. It owns its panel,
validated API, canonical room thermostat entities, schedule runtime, heating
Coordinator, persistence and audit trail. It has no runtime dependency on
Visual Climate Scheduler.

## Control path

The authenticated-user panel sends validated, conflict-protected WebSocket
commands. Overview is available to every signed-in user; Setup remains
administrator-only. Administrators can explicitly grant standard users Schedule
and Learning access and/or Quick Change access.
Schedules resolve to a stable ZEAL-Heat room ID and canonical room thermostat. The
Coordinator clamps the target to 5–30°C, propagates it to that room's configured
physical TRVs, evaluates usable room sensors and controls the zone actuator.

Physical TRVs never become independent schedule targets. Entity-registry
ownership keeps ZEAL-Heat room thermostats out of physical equipment choices.

## Persistence

ZEAL-Heat keeps four separate versioned data boundaries:

- zone/Area/room/equipment hierarchy in config-entry options;
- seven-day schedules and Away settings in the scheduler store;
- the newest 500 canonical target outcomes in the audit store.
- bounded Schedule Adaptation evidence and proposals in the Learning store.

Quick Change holds are transient and never alter the weekly schedule. Runtime
actuator timing is stored separately from user configuration.

## Schedule semantics

Every room contains Monday through Sunday. A period has a stable ID, display
name, exact 24-hour time and finite 5–30°C target. Periods are ordered and times
cannot be duplicated within a day. The most recent target carries across
midnight and empty days.

## Precedence and safety

Room targets resolve as **Away → Quick Change → manual room target until the
next transition → weekly schedule**. Zone Manual override is a separate,
higher actuator authority. Unavailable/stale readings are excluded, a confirmed
all-valves-closed state forces the actuator off, and re-enabling respects the
configured delay.

The repository documents the exact current
[architecture](https://github.com/Buster1959/ZEAL-Heat/blob/main/docs/ARCHITECTURE.md),
[data model](https://github.com/Buster1959/ZEAL-Heat/blob/main/docs/DATA_MODEL.md) and
[decision summary](https://github.com/Buster1959/ZEAL-Heat/blob/main/docs/DECISIONS.md).
Those repository files are the technical contracts; this wiki page is their
readable overview.
