# Heating Demand History

ZEAL-Heat `0.15.2` and later can open Home Assistant's native History page directly
from the **Overview**. These views bring the signals needed to explain a heating
decision onto one timeline: scheduled target, measured temperature, effective
room demand and the real zone actuator state.

ZEAL-Heat does not draw, store or interpret a second copy of this history. Home
Assistant Recorder owns the data, retention and graph presentation.

## Where the History icons appear

Open **ZEAL-Heat → Overview** and look inside a Zone/Floor's live heating-demand
pane. The timeline icon is a small graph symbol.

### Zone demand History

Select the icon beside **Heat demand** at the top right of the pane. ZEAL-Heat opens
History with:

- the zone's configured heating actuator; and
- the effective demand entity for every actionable room in that zone.

Use this view to answer: **Which room asked for heat when the actuator came
on?** Binary entities appear as horizontal On/Off bars, making room calls easy
to compare with the actuator.

![Anonymised Home Assistant History view showing the Study room demand switching on at the same time as the Example Zone heating actuator](https://raw.githubusercontent.com/Buster1959/ZEAL-Heat/main/docs/images/zeal-history-zone-demand-anonymised.png)

In this real test capture, the other rooms remain Off while **Study Heat
Demand** changes to On. The zone actuator changes to On at the same point, so
the initiating room is immediately identifiable.

### Room History

Select the icon at the right of an individual room-demand card. ZEAL-Heat opens
History with:

- that room's canonical ZEAL-Heat thermostat;
- that room's effective heat-demand entity;
- the zone heating actuator;
- every configured room-temperature sensor; and
- every configured window/door contact sensor.

Use this view to answer: **Why did this room ask—or not ask—for heat?**

![Anonymised Home Assistant History view showing Study heat demand and its zone actuator above the ZEAL-Heat thermostat target and two room-temperature traces](https://raw.githubusercontent.com/Buster1959/ZEAL-Heat/main/docs/images/zeal-history-room-anonymised.png)

This real test capture shows the same demand/actuator transition above the
temperature graph. The orange thermostat target rises just above ZEAL-Heat's
resolved average of the two configured sensor readings, the effective room
demand becomes On, and the actuator follows. One raw sensor is above the target
and the other below it; the traces remain separate because Home Assistant shows
the physical entities while ZEAL-Heat uses their usable average for its room decision.

ZEAL-Heat uses the entity IDs currently registered by Home Assistant. Renaming a
room-demand entity does not break the shortcut.

## What each line means

| History target | What it represents |
|---|---|
| ZEAL-Heat room thermostat | The effective room target used by ZEAL-Heat. Its target can come from the weekly schedule, a manual thermostat/TRV adjustment, Quick Change or Away mode. |
| Room Heat Demand | **On** only when the room currently contributes to its zone's demand after room-level checks. **Off** means the room is satisfied, inactive, switched off, suppressed by an open contact, or lacks usable information. |
| Zone actuator | The actual state of the configured Home Assistant switch—not an inferred ZEAL-Heat command. |
| Temperature sensor | The physical room-temperature reading. If several sensors are configured, ZEAL-Heat uses the average of the usable readings while History shows each sensor separately. |
| Window/door contact | **On** normally means open. While any configured contact is open, that room's demand is suppressed without changing its thermostat target. |

The room-demand entity also has diagnostic attributes available under
**Developer Tools → States**:

- `reason`: for example `demanding`, `satisfied`, `opening_open`, `inactive`,
  `thermostat_off` or `unavailable`;
- `setpoint`: the target used for that evaluation;
- `temperature`: ZEAL-Heat's resolved room temperature; and
- `open_entities`: configured contacts that were open.

## Reading common patterns

### Room demand On; actuator On

This is the normal heating pattern. At least one room is below its effective
target and the zone actuator is running.

### Room demand On; actuator Off

This is not automatically a fault. Room demand is deliberately shown before
zone-level controls are applied. Check Overview for:

- a re-enable-delay countdown after the actuator recently switched off;
- **Zone Manual Override**, which pauses automatic actuator control;
- the all-TRVs-closed pump-safety hold;
- an unavailable actuator; or
- a short state-reporting delay between ZEAL-Heat, the physical device and Recorder.

This separation is valuable: hiding the demand merely because the actuator is
held off would conceal the room that is waiting for heat.

### Room demand Off; actuator On

First check whether another room-demand bar in the same zone is On. If none is
On, possible explanations include Zone Manual Override leaving an already-on
actuator untouched, another Home Assistant automation controlling the switch,
or a brief difference between entity update timestamps. Compare the exact
transition times before reporting a fault.

### The room is cold but demand remains Off

Check, in order:

1. whether the room is marked Active;
2. whether the ZEAL-Heat thermostat is on and its target is above ZEAL-Heat's resolved
   room temperature;
3. whether a configured window or door contact is On;
4. whether the temperature sensors are available and reporting recent values;
5. whether the room Heat Demand entity's `reason` attribute explains the
   exclusion; and
6. whether you are comparing the target with one physical sensor while ZEAL-Heat is
   averaging several usable sensors.

### A target changes but demand changes later

Home Assistant records independent state changes with their own timestamps.
The thermostat, a battery-powered sensor, ZEAL-Heat's evaluation and an actuator can
therefore appear a few seconds apart. Zoom into the period before concluding
that the wrong event caused the transition. A configured actuator re-enable
delay is longer and is shown explicitly on Overview.

### An open window appears but the thermostat target stays high

This is expected. ZEAL-Heat's window/door feature suppresses the room's contribution
to demand; it does not write a setback temperature to the TRVs. When all
configured contacts close, the room can request heat again under its existing
target.

## Change the displayed period

The shortcut opens Home Assistant History with the useful targets already
selected. Use Home Assistant's date control to inspect a day, week or other
available period, and use **Add target** or remove a target when you want a
simpler comparison.

The available range depends on Home Assistant Recorder's retention and purge
settings. ZEAL-Heat cannot recover data that Recorder did not retain.

## If an icon or history target is missing

1. Confirm ZEAL-Heat `0.15.2` or later is installed.
2. Restart Home Assistant after updating the integration.
3. Hard-refresh the browser, or fully close and reopen the Companion app, so
   panel asset version 29 or later is loaded.
4. Confirm the zone has an actuator and the room has configured TRVs and
   temperature sensors.
5. Open **Settings → Devices & Services → Entities** and search for the room's
   **Heat Demand** binary sensor. Confirm it is enabled.
6. Check Recorder configuration if an entity opens in History but has no data.
   An entity excluded from Recorder will not acquire a graph merely because
   ZEAL-Heat links to it.

Room-demand recording begins when the entity is first created after installing
the supporting ZEAL-Heat version. It is not reconstructed retrospectively from old
thermostat and sensor history.

## Before opening a GitHub issue

Work through this checklist first:

- identify the exact room, zone and local time of the unexpected behaviour;
- state the ZEAL-Heat and Home Assistant versions;
- inspect both the room History and zone demand History for that period;
- record the room Heat Demand entity's `reason`, `setpoint`, `temperature` and
  `open_entities` attributes;
- check Overview for re-enable delay, Manual Override or pump-safety text;
- confirm whether any other automation, blueprint, schedule or integration can
  control the same thermostat or actuator;
- reproduce once with debug logging enabled, if safe to do so; and
- redact household names and entity IDs from screenshots or diagnostics if
  they reveal personal information.

Then open a [ZEAL-Heat GitHub issue](https://github.com/Buster1959/ZEAL-Heat/issues) with
the expected result, actual result and smallest repeatable sequence. A History
screenshot should include the target labels and time scale. Attach diagnostics
only when helpful and never publish Home Assistant credentials, access tokens
or a private Nabu Casa URL.

For other problems, return to [Troubleshooting](Troubleshooting).
