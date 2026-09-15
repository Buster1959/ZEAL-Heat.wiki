## 9. Future direction: adaptive schedule/temperature learning

Idea: similar to Nest's Auto-Schedule and Time-to-Temperature, use the
control history the Coordinator is already generating to reduce manual
intervention over time. Two genuinely different sub-features, kept
separate deliberately:

### 9.1 Auto-schedule suggestion, notification-driven (tracked — milestone 7)

Mechanism: HA's built-in `persistent_notification` / mobile app
notification (`notify.mobile_app_*`) rather than anything bespoke — free
UI, works in both the web frontend and companion app, no new permissions
model.

- Coordinator logs each boost event (room, day-of-week, time, resulting
  setpoint) to a rolling history — capped window (e.g. last 8 weeks)
  rather than unbounded, since `Store` isn't a time-series store.
- When the same room shows a manual boost within a similar time window on
  the same day-of-week on ≥3 occasions, fire a notification: *"Living Room
  is often boosted to 21°C around 6pm on weekdays — add this to the
  schedule?"* with actionable Accept/Dismiss buttons.
- Accept writes the entry into that room's `schedule: []` via the same
  Store write path Options Flow uses.
- Dismiss suppresses that specific suggestion for a cooldown period rather
  than re-prompting every time the pattern repeats.

Firmly suggest-then-confirm — nothing is written to the schedule without
the explicit Accept tap.

### 9.2 Thermal-lag preheat (not tracked — revisit only after 9.1 ships and proves out)

Learn each room's heating rate so the Coordinator starts heating *before*
a scheduled setpoint time and hits target *at* that time, rather than
starting cold at the scheduled moment. More novel and more valuable than
9.1, and also more complex — no discrete accept/reject UX fits this the
way it does 9.1, since it's a continuous background adjustment.

**Outdoor temp must be a first-class input, not an afterthought.** ASHPs
run much lower flow temperatures than a gas combi, so a room's achievable
heat-up rate is heavily gated by outdoor temp — on a cold day the system
can push less delta-T, so preheat needs to start earlier.

**Flow temperature, where available, is a better input than outdoor temp
alone.** Outdoor temp only matters as a proxy for how much delta-T the
heat source can push on its weather-compensation curve — actual flow
temperature is the more proximate driver. Where a Modbus connection or a
flow-temp sensor is available (e.g. Vaillant Arotherm via Modbus), the
regression should prefer flow temp over outdoor temp. Outdoor temp remains
the fallback for installs without that telemetry.

**Multi-fuel: heat source and available telemetry must be
per-installation config, not assumed.** Since this ships as open source,
not every install is an ASHP, and not every ASHP install has Modbus/flow-
temp access.

**Reconciliation needed before this milestone starts:** a per-zone
`heat_source` field already exists and is built (§3.3, §5's "Heat source
pulled forward" entry) — but it categorises by *heating profile*
(`ashp` / `modulating_boiler` / `non_condensing_boiler` / `other`, chosen
because that's what the re-enable delay actually depends on), not by
*fuel type* as originally sketched here (`ashp, gas, oil, pellet, other`).
The two aren't the same axis — a modern condensing oil boiler and a
condensing gas boiler behave alike (both `modulating_boiler`) despite
different fuel, while an old and a new gas boiler behave very differently
despite identical fuel. Before building the regression, decide whether
§9.2 reuses the existing profile-based enum as-is (likely the right call —
it's closer to what actually predicts thermal behaviour) or needs its own
separate fuel-type field alongside it. Whichever is chosen, the two
independent settings needed are:

```
heat_source: <the existing per-zone enum, reused> — or a new fuel-type field, TBD above
flow_temp_source: enum [none, entity_sensor, modbus] (+ associated entity/connection config)
```

The regression uses whichever inputs are actually available: flow temp if
`flow_temp_source` is configured (regardless of heat source); otherwise
outdoor temp where the heat source has a meaningful outdoor correlation
(ASHP, weather-compensated boilers); otherwise a plain time-to-target model
with no external variable (e.g. a pellet boiler with neither telemetry).

**Candidate approach: feedforward regression, not a live PID loop.** A
general PID loop is a poor fit: room heating with an ASHP is slow (hours,
not minutes), and the heat pump's own controller typically already runs an
internal outdoor-temp weather-compensation curve on flow temperature.
Layering a second, independently-tuned PID on top risks oscillation and
windup that's hard to diagnose from HA. Preferred approach: a learned
regression, refit periodically from rolling history:

```
time_to_target ≈ f(current_temp, target_temp, flow_temp | outdoor_temp | none)
```
— the third input selected per-install based on `heat_source` and
`flow_temp_source` above. Closer to how Nest's actual thermal model works
(a learned regression, not a PID loop against outdoor temp), and fails
more gracefully — worst case is preheat starting a bit early or late,
rather than oscillating. If a true PID is pursued later instead, outdoor
temp would need to enter as a feedforward/scheduling term added to the PID
output, not as a raw input into the loop itself.



---
*Part of the [ZEAL-Heat project wiki](Home) — see [Home](Home) for the full page index.*
