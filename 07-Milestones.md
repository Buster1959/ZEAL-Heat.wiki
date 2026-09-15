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
3. ~~HTML Overview and Setup for zone/room/TRV/sensor management.~~ **Done.**
   The initial Options Flow was superseded by the admin-only ZEAL-Heat panel while
   keeping its saved configuration compatible.
4. ~~Scheduling and Away mode.~~ **Built through Block 8.** ZEAL-Heat now has a
   versioned per-room seven-day model and Store, exact nearest-transition
   runtime, visual desktop/mobile editor, one-time day/room copying, Quick
   Change holds, bounded audit/downloads and a global Away target activated by
   either a native Home Assistant calendar or one exact start/end period.
   Every target reuses the canonical `ZealRoomThermostat`/Coordinator path.
   The multi-TRV boost mechanic originally planned here was superseded by that
   thermostat in Milestone 2. Away precedence and restart reconciliation are
   specified in §5 and covered by automated tests.
4.5. **Sensor/TRV offline handling** (design agreed 19 Aug 2026, **built
   the same day** - moved ahead of Scheduling after all, brought forward
   given a genuine live-deployment need: a known low-battery sensor
   ahead of a real 2-month shadow-mode test starting 19 Aug 2026). Many
   battery TRVs/sensors will fail in the field; a room with others still
   available already degrades gracefully today (`_room_temperature`
   already skips unavailable sensors, setpoint comes from the Thermostat
   not any one TRV) - what was missing was **visibility** when it
   happens, and explicit handling of the *last* sensor/TRV in a room
   going dark. **Built:**
   - **Transient/self-healing, not persistent.** Confirmed as designed -
     `Coordinator._async_check_entity_health()` never writes
     `room.active`; a room degrades via existing averaging/fallback logic
     and recovers automatically the instant the entity returns.
   - **`persistent_notification.create`/`.dismiss` with a stable,
     entity-derived `notification_id`** (`zeal_offline_{entity_id}`) -
     built exactly as designed.
   - **Time-based debounce** (`OFFLINE_DEBOUNCE_SECONDS`, default 300s) -
     an entity must be continuously unusable for the full window before a
     notification fires, not the first missed read. Deliberately
     time-based rather than a cycle count, since evaluation cycles fire
     on tracked-entity changes as well as the periodic poll and aren't
     evenly spaced.
   - **Message states whether other coverage remains** for that room/kind
     (e.g. "other TRVs in this room are still active" vs. "no usable
     TRVs remain") - a refinement beyond the original design, since a
     single generic message couldn't distinguish an early warning from
     an actual loss of room coverage.
   - **Verified, not just written:** 6 new tests (debounce timing,
     no-notification-before-threshold, no-spam-while-still-offline,
     recovery/dismissal, both coverage-message variants) - full suite
     31/31 passing.
   - **Staleness detection — also built, same day.** Raised directly:
     "Z-Wave is good for fail and response, but ZigBee not so." A dying
     Zigbee device can stop reporting entirely while its last known value
     still looks completely normal, unlike Z-Wave's reliable
     "unavailable" marking. `Coordinator._get_usable_state()` now checks
     `state.last_reported` (not `last_updated`/`last_changed`, which
     would false-positive on a stable-but-healthy reading) against
     `STALE_THRESHOLD_SECONDS` (default 3600s) - used everywhere a
     reading is trusted for a real decision, not just the notification
     system: `_room_temperature`, `_room_setpoint`, `_zone_all_trvs_off`.
     7 more tests, full suite 38/38 passing. Not built: per-install
     configurability of the threshold - still a single global default.
   - **Not built:** the battery-level (20%/10%) early-warning companion
     idea - still just an idea, not designed.
5. Polish: diagnostics sensor, entity naming/icons, translations and aligned
   documentation. **Privacy-reviewed desktop screenshots are done; mobile
   captures remain.** The setup flow ships ten language files; the HTML panel
   remains English.
6. HACS distribution prep: `hacs.json`, one-click custom-repository
   installation, HACS/Hassfest workflows and repository documentation are
   **built**. Repeat the ZEAL-Heat naming clash-check (§1.1), run Block 10 validation
   and create the V1 release. PolyForm Shield is retained, so ZEAL-Heat will remain a
   custom HACS repository rather than request default-store inclusion.
   **The full ZEAL-Heat rename (domain, files, class names, repo) is now
   complete** (17 Aug 2026, see §1.1/§5) - this milestone no longer
   depends on it.
7. **Adaptive schedule suggestions** (post-v1, revisit after ≥8 weeks of
   production boost history exists to learn from): boost-history logging
   with capped retention, pattern detection (≥3 occurrences, same
   room/day-of-week/time-window), actionable notification via
   `notify.mobile_app_*`, Accept → Store write, Dismiss → cooldown
   suppression. See §9.1.



---
*Part of the [ZEAL-Heat project wiki](Home) — see [Home](Home) for the full page index.*
