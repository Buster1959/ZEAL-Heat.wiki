# Instructions for Use — V1 Draft

## Overview and Setup

**Overview** displays the saved Zone/Floor hierarchy, rooms, actuator, heat
source, re-enable delay and equipment counts. **Setup** edits that hierarchy.
One Home Assistant Area can belong to only one ZEAL zone. Each room also shows
its latest successful ZEAL target-change time and setpoint.

Setup intentionally separates ZEAL's canonical room thermostats from physical
equipment. The room thermostat/TRV picker contains only enabled, non-ZEAL
climate entities in the selected Area. Save changes before leaving the page.

To remove ZEAL from the sidebar without disabling it, clear **Show ZEAL in the
Home Assistant sidebar** in Setup and select **Save setup**. Reopen the panel
directly at `/zeal`. To restore the link, open **Settings → Devices & Services
→ ZEAL HVAC System → Configure**, enable the recovery checkbox and submit. With
multiple loaded instances, the shared link remains visible while any instance
has the option enabled.

The **ZEAL instance management** card at the bottom of Setup names the selected
instance. **Delete this ZEAL instance** permanently removes only its setup,
schedules and audit trail after confirmation. Use **Open integration settings**
to reach Home Assistant's native per-instance disable controls.

![ZEAL Setup page showing a Zone or Floor, its actuator, canonical scheduling targets and physical room equipment](https://raw.githubusercontent.com/Buster1959/ZEAL/main/docs/images/zeal-zone-and-room-setup-desktop.png)

The lower part of Setup groups Away mode, safe downloads, the sidebar
preference and selected-instance controls:

![ZEAL Setup page showing Away mode, downloads, sidebar preference and selected-instance controls](https://raw.githubusercontent.com/Buster1959/ZEAL/main/docs/images/zeal-away-downloads-and-instance-controls-desktop.png)

## Schedule

Choose a Zone/Floor and room. Each weekday supports up to four named changes.
Drag points for quick 15-minute/0.5°C edits or use the exact fields. The last
target carries across midnight and empty days.

Use one **Source** day and selected **Apply here** days to copy a daily pattern;
**Select all days** and **Clear all days** manage every destination except the
Source.
Use the room-copy section to copy the full week. Room identity, Area and
physical equipment remain unchanged. Schedule changes take effect when **Save
schedule** is selected.

![ZEAL seven-day visual Schedule page for a selected Zone or Floor and room](https://raw.githubusercontent.com/Buster1959/ZEAL/main/docs/images/zeal-seven-day-schedule-desktop.png)

The expanded room-copy controls keep destination rooms grouped by Zone/Floor:

![ZEAL expanded room-copy controls](https://raw.githubusercontent.com/Buster1959/ZEAL/main/docs/images/zeal-copy-schedule-to-rooms-desktop.png)

## Quick Change

Select one room, a complete Zone/Floor, several rooms or the whole house. Apply
−1°C, +1°C or an exact 5–30°C target for two hours, four hours or until the next
schedule transition. Cancel a room's hold to return to its eligible weekly
target. Quick Change never edits the saved week.

![ZEAL Quick Change page with room, Zone or Floor and whole-house selection](https://raw.githubusercontent.com/Buster1959/ZEAL/main/docs/images/zeal-quick-change-desktop.png)

## Away mode

Open **Setup → Away mode** and choose Off, one Home Assistant Calendar or one
exact start/end period. The sources are mutually exclusive. Choose the global
Away target and save. Date/time choices use five-minute intervals. Away applies
to every active room in all zones; no separate zone selection is needed.

If you return early, select **End Away now**. Normal control resumes immediately
without waiting for the event or saved end. While Away is active, new Quick
Changes are blocked; a pre-existing hold pauses and resumes only if still valid.

Target priority is **Away → Quick Change → manual room target until the next
transition → weekly schedule**. The zone Manual override remains the highest
authority over the physical actuator.

## Downloads

Open **Setup → Downloads** to download configuration or the audit trail. The
configuration includes the saved hierarchy, equipment, schedules and Away
settings. The audit includes up to 500 recent canonical target attempts and
outcomes.

Exports do not contain credentials or access tokens, but they do contain room
and zone names and entity IDs. Review them before sharing.

## Mobile use

Open ZEAL from the Home Assistant Companion app sidebar, or from the
integration's **Configure** action if the sidebar link is hidden. Pages stack
into one column. Use exact time and temperature fields when graph dragging is
awkward, save before navigating away, and use Quick Change for routine
temporary adjustments. Confirm the success message or updated state after each
action.

## Safe use

Do not allow ZEAL and another thermostat setpoint scheduler to write to the same
thermostats. Use the [Troubleshooting](Troubleshooting) page and the repository
[test plan](https://github.com/Buster1959/ZEAL/blob/main/TEST_PLAN.md) before
unattended use.
