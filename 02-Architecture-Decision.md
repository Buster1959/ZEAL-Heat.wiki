## 2. Architecture decision

**One HACS entry: a native `custom_component` integration.**

Rejected alternatives and why:

| Option | Why not |
|---|---|
| AppDaemon app + custom Lovelace card + REST admin API | Three separate HACS artefacts to package/version; the admin API has no auth story of its own and needs one built from scratch |
| AppDaemon app alone, config via YAML | No way to safely edit config from a UI without either a bespoke webserver or hand-editing files on the host |
| Custom Lovelace card + generic backend | Still needs a backend of some kind; doesn't gain anything over a proper integration |

Building it as an integration means:

- **Auth is free.** Every write goes through HA's own service-call/websocket
  auth — no bearer tokens to invent, no `register_endpoint` exposed
  unauthenticated on the AppDaemon HTTP port.
- **Config storage is free.** Use `homeassistant.helpers.storage.Store`
  instead of hand-rolled JSON file I/O — HA handles atomic writes, versioning,
  and backup restore for you.
- **UI is (mostly) free.** Config Flow / Options Flow give native forms with
  `entity_selector`, `area_selector`, `device_selector` — exactly what's
  needed for "pick TRVs and sensors per room" without writing a custom card
  from scratch for that part.
- **One repo, one HACS category** (Integration) — simplest possible thing
  for a first-time contributor to install and for you to maintain.



---
*Part of the [ZEAL-Heat project wiki](Home) — see [Home](Home) for the full page index.*
