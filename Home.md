# ZEAL Wiki

ZEAL is a self-contained Home Assistant integration for zone-based heating
control, canonical room thermostats and visual weekly scheduling. It does not
require Visual Climate Scheduler. The integrations can be used independently,
but ZEAL or any other thermostat setpoint scheduler must not control the same
thermostat entities at the same time.

[![Open ZEAL in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Buster1959&repository=ZEAL&category=integration)

ZEAL is distributed through HACS as a custom repository. It does not appear in
the default HACS search results; the button opens the repository directly.

ZEAL is a V1 release candidate on `main`. Live regression testing is in
progress; it is not yet the production `1.0.0` release. Test with dummy or spare
equipment and complete the live acceptance plan before unattended heating use.

## User guides

- [Getting Started](Getting-Started) — prerequisites, installation and first
  setup
- [Instructions for Use](Instructions-for-Use) — Overview, Setup, Schedule,
  Quick Change, Away, downloads and mobile use
- [Troubleshooting](Troubleshooting) — common discovery, cache, precedence and
  actuator checks
- [V1 Release and Testing](V1-Release-and-Testing) — current release status and
  validation gates

The main repository also contains the maintained
[README](https://github.com/Buster1959/ZEAL#readme),
[interface screenshots](https://github.com/Buster1959/ZEAL/tree/main/docs/images),
[step-by-step live test plan](https://github.com/Buster1959/ZEAL/blob/main/TEST_PLAN.md)
and technical documentation.

## Architecture and project record

- [Architecture and Data Model](Architecture-and-Data-Model) — current V1
  boundaries, persistence and precedence
- [Purpose and Naming](01-Purpose-and-Naming)
- [Architecture Decision](02-Architecture-Decision)
- [Components](03-Components)
- [Migration Path](04-Migration-Path)
- [Decisions Log](05-Decisions-Log)
- [Testing Plan](06-Testing-Plan)
- [Milestones](07-Milestones)
- [Out of Scope](08-Out-of-Scope)
- [Future Learning](09-Future-Learning)
- [ASHP Cooling v2](10-ASHP-Cooling-v2)
- [V2 Future Enhancements](11-V2-Future-Enhancements)

## Pre-V1 policy

Assume schema and behavior can still change until V1 is tagged. Each release or
decision entry should identify migration needs. This policy ends when the V1
release is complete.

## Repository and Wiki

The main repository is the source of truth for code, installation instructions,
the current data model and tests. The Wiki adds the project history and more
readable navigation. It is a separate Git repository:

```bash
git clone https://github.com/Buster1959/ZEAL.git
git clone https://github.com/Buster1959/ZEAL.wiki.git
```
