## 4. Migration path

| Current | Becomes |
|---|---|
| `ashp_rooms.json` | No automated import (out of scope — see §3.1). Zones/rooms/TRVs/sensors are recreated through **ZEAL-Heat → Setup**. |
| `ashp_controller.py` control loop (`evaluate_floor`/`set_switch`) | Ported into the Coordinator — **built**, using the re-enable delay correction (§5) |
| `heating_admin_api.py` | Deleted — replaced by the admin-only ZEAL-Heat panel, validated WebSocket API and Home Assistant persistence |
| `ashp_realtime_controller.py` (Vaillant holiday mode via weather forecast) | **Out of scope for v1** — stays as a standalone AppDaemon app for now; revisit folding in once the core integration is stable |
| Per-floor `input_boolean.<floor>_heating_override` | Replaced by an integration-created `switch` entity per zone — **built** |
| `ashp_rooms.json`'s `away_mode.temperature` | Redesigned as a calendar-driven override inside the Milestone 4 scheduler — see §5 |



---
*Part of the [ZEAL-Heat project wiki](Home) — see [Home](Home) for the full page index.*
