## 7. Milestones

1. ~~Skeleton integration: manifest, Config Flow, Store-backed data model,
   no control logic yet.~~ **Done.** (The one-time `ashp_rooms.json` import
   originally planned here was dropped as out of scope — see §3.1/§4; it
   would only ever help the one existing install, not a public one.)
2. Port Coordinator control loop from `ashp_controller.py` — using the
   re-enable delay, not hysteresis (§5); create the per-zone override
   switch (§5); single-switch-per-zone schema (§5); `ZealRoomThermostat`
   as each room's setpoint authority (§3.1, §5 — built 17 Aug 2026,
   ahead of Milestone 4, superseding the boost mechanic originally
   planned there). **Built, `py_compile`-clean, Store-write bug fixed,
   not yet tested against live/dummy TRVs.**
3. ~~Options Flow for zone/room/TRV/sensor management.~~ **Done** — built
   ahead of Milestone 2, more capable than originally scoped.
4. Scheduling: data model + `async_track_time_change` firing + bundled card
   for the schedule grid, including the calendar-driven away-mode override
   (§5). The multi-TRV boost/propagation mechanic originally planned for
   this milestone was superseded by `ZealRoomThermostat`, built early as
   part of Milestone 2 instead (§3.1, §5). **Not started.**
5. Polish: diagnostics sensor, entity naming/icons, translations
   scaffolding for HACS/community readiness. Diagnostics sensor and brand
   icon **done** ahead of schedule.
6. HACS submission prep: `hacs.json`, README, brands submission if desired
   (brand images no longer need a separate submission — see §3.2). Repeat
   the ZEAL naming clash-check (§1.1) immediately before this milestone.
   **Includes the remaining ZEAL rename** (domain, files, class names — repo
   already renamed to `Buster1959/ZEAL`) as one deliberate pass with a
   config-entry migration path for any existing install — see §1.1.
7. **Adaptive schedule suggestions** (post-v1, revisit after ≥8 weeks of
   production boost history exists to learn from): boost-history logging
   with capped retention, pattern detection (≥3 occurrences, same
   room/day-of-week/time-window), actionable notification via
   `notify.mobile_app_*`, Accept → Store write, Dismiss → cooldown
   suppression. See §9.1.



---
*Part of the [ZEAL project wiki](Home) — see [Home](Home) for the full page index.*
