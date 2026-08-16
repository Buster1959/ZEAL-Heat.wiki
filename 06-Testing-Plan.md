## 6. Testing plan

- New Proxmox HA host, dummy/old TRVs and spare temperature sensors —
  confirmed available.
- Phase testing order: (1) Options Flow zone/room/TRV/sensor round-trip —
  manually recreate the current live setup as the first real-world config,
  (2) Coordinator control loop against dummy TRVs with fast scan interval,
  (3) schedule firing correctness across a simulated day (once Milestone 4
  lands), (4) HACS install-from-repo smoke test on a clean HA instance.
- **Note:** any zone configured through the Options Flow before the
  single-switch schema change (§5) will need its switch reassigned after
  the updated files are dropped in — the old `switches` list key won't be
  read by the new code.



---
*Part of the [ZEAL project wiki](Home) — see [Home](Home) for the full page index.*
