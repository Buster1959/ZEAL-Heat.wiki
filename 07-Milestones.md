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
   planned there). **Built, tested against a real dev environment
   (18 Aug 2026)** — demand evaluation, switch control, re-enable delay,
   all-TRVs-off pump protection, self-write loop guard, and orphaned
   device/entity cleanup all confirmed working via live testing and a
   21-test automated suite (`tests/`), not just `py_compile`. Two gaps
   remain, not yet exercised: multi-TRV/multi-sensor *rooms* specifically
   (only one-of-each has actually been tested), and Store-persisted
   `_last_off_time` surviving a real restart (written, never observed
   being restored).
3. ~~Options Flow for zone/room/TRV/sensor management.~~ **Done** — built
   ahead of Milestone 2, more capable than originally scoped.
4. Scheduling: data model + `async_track_time_change` firing + bundled card
   for the schedule grid, including the calendar-driven away-mode override
   (§5). The multi-TRV boost/propagation mechanic originally planned for
   this milestone was superseded by `ZealRoomThermostat`, built early as
   part of Milestone 2 instead (§3.1, §5). Design agreed 19 Aug 2026:
   per-room `schedule: []` (not zone-level), one `async_track_time_change`
   callback per unique time-of-day rather than a per-minute poll, firing
   reuses the existing `async_propagate_room_setpoint` path unchanged.
   **Not started.**
4.5. **Sensor/TRV offline handling** (design agreed 19 Aug 2026, deferred
   until after Milestone 4 - hardening for the existing Coordinator, not
   new scheduling functionality, but sequenced after it by choice). Many
   battery TRVs/sensors will fail in the field; a room with others still
   available already degrades gracefully today (`_room_temperature`
   already skips unavailable sensors, setpoint comes from the Thermostat
   not any one TRV) - what's missing is **visibility** when it happens,
   and explicit handling of the *last* sensor/TRV in a room going dark.
   **Decisions made:**
   - **Transient/self-healing, not persistent.** A room degraded by an
     offline entity is not written to `room.active = False` in stored
     config - it already stops contributing to demand via existing
     `None`-propagation logic, and resumes automatically the instant the
     entity returns, no dangling state to remember to clear. Rejected the
     persistent alternative (flipping the actual `active` flag) since
     nothing currently re-evaluates that flag automatically, meaning a
     room could get stuck permanently "off" after the hardware issue is
     long fixed, unless separate auto-recovery logic were also built -
     not worth the complexity for a self-healing problem.
   - **`persistent_notification.create` with a stable, entity-derived
     `notification_id`** (e.g. `zeal_offline_{entity_id}`) - critical, so
     a fault persisting across many 60s cycles doesn't spam a fresh
     notification every cycle.
   - **A matching "back online" notification/auto-dismiss on recovery** -
     otherwise a stale "offline" notice lingers forever after the actual
     fix (e.g. a battery swap), and the notifications stop being trusted.
   - **A short debounce before firing at all** - "confirmed unavailable
     for N consecutive cycles," not the first missed read, since brief
     unavailability during normal mesh chatter is common on
     battery/Zigbee/Z-Wave devices and isn't a real fault.
   - **Companion idea, not yet designed:** `battery_level` monitoring as
     an *early* warning before full unavailability - Warn under 20%,
     Critical under 10%. Same principle already logged in §10.4 for the
     dew-point interlock's low-battery caution, now generalised to every
     battery entity ZEAL depends on. Format: `"ZEAL: Zone X, Room Y,
     Sensor/TRV Z is off-line - Room put to inactive mode"`-style message,
     exact wording/thresholds not finalised.
5. Polish: diagnostics sensor, entity naming/icons, translations
   scaffolding for HACS/community readiness. Diagnostics sensor and brand
   icon **done** ahead of schedule.
6. HACS submission prep: `hacs.json`, README, brands submission if desired
   (brand images no longer need a separate submission — see §3.2). Repeat
   the ZEAL naming clash-check (§1.1) immediately before this milestone.
   **The full ZEAL rename (domain, files, class names, repo) is now
   complete** (17 Aug 2026, see §1.1/§5) - this milestone no longer
   depends on it, just needs the remaining HACS-specific packaging work.
7. **Adaptive schedule suggestions** (post-v1, revisit after ≥8 weeks of
   production boost history exists to learn from): boost-history logging
   with capped retention, pattern detection (≥3 occurrences, same
   room/day-of-week/time-window), actionable notification via
   `notify.mobile_app_*`, Accept → Store write, Dismiss → cooldown
   suppression. See §9.1.



---
*Part of the [ZEAL project wiki](Home) — see [Home](Home) for the full page index.*
