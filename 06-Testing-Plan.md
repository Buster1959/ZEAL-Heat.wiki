## 6. Testing plan

The current V1 gate combines automated tests, GitHub repository validation and
live Home Assistant acceptance:

1. Run the full Python suite and compile check.
2. Require HACS and Hassfest workflows to pass.
3. Complete Setup, scheduling, Quick Change, Away, downloads and responsive UI
   checks using dummy equipment.
4. Verify multiple rooms/zones, unavailable equipment, restarts and persistence.
5. Compare at least 24 hours of intended schedules with the downloaded audit.
6. Repeat the HACS installation smoke test on a clean Home Assistant instance.

The repository's
[TEST_PLAN.md](https://github.com/Buster1959/ZEAL-Heat/blob/main/TEST_PLAN.md) is the
step-by-step live procedure. [V1 Release and Testing](V1-Release-and-Testing)
tracks the release gates.



---
*Part of the [ZEAL-Heat project wiki](Home) — see [Home](Home) for the full page index.*
