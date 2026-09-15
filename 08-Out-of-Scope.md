## 8. Explicitly out of scope for v1

- Folding in `ashp_realtime_controller.py` / Vaillant holiday-mode logic
  (the *forecast-driven* Vaillant `mypyllant` holiday service calls — not
  to be confused with the calendar-driven away-mode in §5, which is
  simpler: forcing TRV setpoints down, not calling the Vaillant cloud API).
- Any dependency on the external Scheduler Component.
- Multi-user permission tiers beyond what HA's own auth already provides.
- Thermal-lag preheat learning (§9.2) — no notification story here since
  this isn't a discrete accept/reject decision, it's a continuous
  background model; would need its own design pass if picked up later.

*(Auto-schedule suggestion is not out of scope — promoted to tracked
milestone 7 above, sequenced after v1 ships.)*



---
*Part of the [ZEAL-Heat project wiki](Home) — see [Home](Home) for the full page index.*
