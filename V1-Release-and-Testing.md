# V1 Release and Testing

## Current status

ZEAL-Heat is a V1 release candidate on `main`, not yet the production `1.0.0`
release. Blocks 0–8 implement the architecture boundary, truthful baseline,
scheduler, runtime, validated API, HTML Setup/Overview, visual scheduling,
Quick Change, downloads/audit and Away precedence.
Version 0.16.0 also adds opt-in per-room occupancy setback, manual/calendar
occupancy and restart-safe stay-long guest comfort offsets.

Block 9 provides HACS metadata and validation workflows, ten setup-flow
language files, and aligned repository/Wiki documentation. Privacy-reviewed
desktop screenshots from the generic test installation are now included; the
mobile captures remain to be added. Block 10 is the final automated and live
validation, regression-fix pass, V1 version, release notes, tag and GitHub
release.

The project remains under PolyForm Shield. Hassfest passes, while HACS
validation reports the expected policy failure because default-store entries
must use an OSI-approved licence. ZEAL-Heat is intentionally distributed through
HACS as a custom repository instead; the licence result is not an application
code or V1 release failure.

## Automated gates

- Complete Python test suite
- Python compile check
- HACS repository validation workflow
- Home Assistant Hassfest workflow
- Translation files match the complete English schema

The current `main` release candidate passes 192/192 Python tests plus
compilation and frontend JavaScript syntax checks. Affected live checks must be
repeated after every feedback fix.

## Live gates

- Desktop and mobile UI acceptance
- Restart and persistence reconciliation
- Unavailable and stale equipment behavior
- Multiple zones, rooms, TRVs and sensors
- Physical target propagation and actuator behavior
- 24-hour schedule and audit comparison
- Configuration/audit export privacy review

Passing repository workflows does not replace live heating-system validation.
Use dummy or spare entities before real actuators and follow the repository
[test plan](https://github.com/Buster1959/ZEAL-Heat/blob/main/TEST_PLAN.md).
Record the results in the repository's
[V1 acceptance record](https://github.com/Buster1959/ZEAL-Heat/blob/main/docs/V1_ACCEPTANCE_RECORD.md).

## HACS distribution

The V1 release requires a public GitHub release, final manifest version,
technical validation and a successful installation/update test through ZEAL-Heat's
custom HACS repository. ZEAL-Heat is not intended for default-store submission while
PolyForm Shield remains its licence.
