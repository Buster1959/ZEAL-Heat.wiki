# Getting Started

## What ZEAL needs

- A Home Assistant Area for every room you want to control.
- Physical climate thermostat/TRV and temperature-sensor entities assigned to
  their room Areas.
- One Home Assistant `switch` entity for each zone's heating actuator.
- No other scheduler, automation or blueprint changing the same thermostat
  setpoints.

ZEAL includes its own visual scheduler and does not require Visual Climate
Scheduler. If both integrations are installed, keep their controlled thermostat
entities completely separate.

## Install with HACS

ZEAL is distributed through HACS as a custom repository. It does not appear in
the default HACS search results, but HACS still installs it and manages updates.

[![Open ZEAL in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Buster1959&repository=ZEAL&category=integration)

If the button is unavailable:

1. Install HACS if it is not already installed, then open HACS.
2. Select ⋮ (top right) → **Custom repositories**.
3. Enter `https://github.com/Buster1959/ZEAL`.
4. Select **Integration**, then select **Add**.
5. Open **ZEAL HVAC System** in HACS and select **Download**.
6. Restart Home Assistant.

For a manual installation, copy the repository's `custom_components/zeal`
folder to `config/custom_components/zeal` and restart Home Assistant.

## Add the integration

1. After installing and restarting, open **Settings → Devices & Services → Add
   Integration**.
2. Search for **ZEAL HVAC System**.
3. Give the instance a name and finish.
4. Open **ZEAL** from the Home Assistant sidebar. Overview is available to every
   signed-in user; Setup remains administrator-only.
5. If you do not want a permanent sidebar link, open **Setup**, clear **Show
   ZEAL in the Home Assistant sidebar**, then select **Save setup**. ZEAL keeps
   running. To restore the link, use the integration's **Configure** action,
   enable the recovery checkbox and submit. The full panel also remains
   available directly at `/zeal`.

ZEAL appears under **Settings → Devices & Services → Integrations**, not
Helpers. One ZEAL entry coordinates multiple zone devices, room thermostats,
sensors and actuators, so Home Assistant classifies it as a hub integration.

You can add separate named ZEAL instances for separate heating systems, such as
a boiler and an ASHP, provided their physical entities do not overlap. The ZEAL
header shows an instance selector when needed. To delete only the selected one,
open **Setup → ZEAL instance management**, select **Delete this ZEAL instance**
and confirm. Deleting it leaves every other ZEAL instance intact. Use **Open
integration settings** for Home Assistant's per-instance disable controls.

The sidebar choice is saved per instance. The single shared ZEAL link remains
visible while any loaded instance has it enabled.

## First setup

1. Open **Setup** and add a Zone/Floor.
2. Select its single heating actuator and heat source.
3. Review the suggested re-enable delay.
4. Add Home Assistant Areas as rooms.
5. Select the non-ZEAL physical thermostats/TRVs and temperature sensors for
   each room.
6. Mark unused rooms inactive and save.
7. Return to **Overview** and confirm the hierarchy and equipment counts.

![ZEAL Setup page showing a Zone or Floor, its actuator, canonical scheduling targets and physical room equipment](https://raw.githubusercontent.com/Buster1959/ZEAL/main/docs/images/zeal-zone-and-room-setup-desktop.png)

Before connecting real heating equipment, follow the repository's
[live test plan](https://github.com/Buster1959/ZEAL/blob/main/TEST_PLAN.md) with
dummy or spare entities.
