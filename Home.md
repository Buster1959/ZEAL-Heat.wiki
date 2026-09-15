<p align="center">
  <img src="https://raw.githubusercontent.com/Buster1959/ZEAL-Heat/main/assets/zeal-heat-logo-approved.png" width="240" alt="ZEAL-Heat approved logo">
</p>

# ZEAL-Heat Wiki

ZEAL-Heat is a self-contained Home Assistant integration for zone-based heating
control, canonical room thermostats and visual weekly scheduling. It does not
require Visual Climate Scheduler. The integrations can be used independently,
but ZEAL-Heat or any other thermostat setpoint scheduler must not control the same
thermostat entities at the same time.

[![Open ZEAL-Heat in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Buster1959&repository=ZEAL-Heat&category=integration)

ZEAL-Heat is distributed through HACS as a custom repository. It does not appear in
the default HACS search results; the button opens the repository directly.

ZEAL-Heat is a V1 release candidate on `main`. Live regression testing is in
progress; it is not yet the production `1.0.0` release. Test with dummy or spare
equipment and complete the live acceptance plan before unattended heating use.

## User guides

- [Getting Started](Getting-Started) — prerequisites, installation and first
  setup
- [Instructions for Use](Instructions-for-Use) — Overview, Setup, Schedule,
  Overrides, Learning, downloads and mobile use
- [Troubleshooting](Troubleshooting) — common discovery, cache, precedence and
  actuator checks
- [Heating Demand History](Heating-Demand-History) — understand room demand,
  actuator timelines and the checks to make before reporting a fault
- [V1 Release and Testing](V1-Release-and-Testing) — current release status and
  validation gates

The wiki is the maintained source for user instructions and troubleshooting.
The repository retains the concise installation/safety README, interface assets,
technical contracts, test plans and release evidence. See
[Documentation Ownership](Documentation-Ownership) before adding or moving a
document.

## Architecture and project record

- [Architecture and Data Model](Architecture-and-Data-Model) — current V1
  boundaries, persistence and precedence
- [Documentation Ownership](Documentation-Ownership) — which location owns each
  subject and how duplicate guidance is prevented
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

The wiki owns current user guidance and readable project history. The main
repository owns code-adjacent technical truth, packaging and verifiable release
evidence. The two are separate Git repositories:

```bash
git clone https://github.com/Buster1959/ZEAL-Heat.git
git clone https://github.com/Buster1959/ZEAL-Heat.wiki.git
```
