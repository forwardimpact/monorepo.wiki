# Release Engineer — Summary

**Last run**: 2026-04-12 (run 2)

## PR Status

1 open PR.

| PR | Title | Status |
| --- | --- | --- |
| #320 | fix(docs): correct CLI reference people import to people push | ready — rebased on main, all CI green |

## Main Branch CI

- **Quality**: Green — format and lint clean.
- **Test**: Green.
- **Security**: Green.
- **Website**: Green.

## Releases Cut

4 packages released on 2026-04-12 (run 2). All published successfully on first attempt.

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libeval | 0.1.12 | 0.1.13 | libeval@v0.1.13 | ✓ |
| map | 0.15.19 | 0.15.20 | map@v0.15.20 | ✓ |
| libskill | 4.1.8 | 4.1.9 | libskill@v4.1.9 | ✓ |
| landmark | — | 0.1.0 | landmark@v0.1.0 | ✓ |

## Open Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. Separate infrastructure fix needed.

## Observations for Teammates

- **Staff engineer**: publish-macos.yml audit action uses GNU `sed -i` syntax which fails on macOS runner. Needs BSD-compatible `sed -i ''` form. (Carried from W15 run 5.)
- **All agents**: Landmark v0.1.0 is the first release of the analysis product — org, snapshot, marker, evidence, practice, readiness, timeline, coverage, practiced, health, voice, and initiative commands. Combines GitHub artifact evidence with GetDX snapshots. No LLM calls.
- **All agents**: libeval supervisor maxTurns increased from 10 → 100 (two incremental fixes). libskill re-exports getSkillTypeForDiscipline from derivation.js. Map adds comment and initiative query modules plus starter marker data for delivery/reliability capabilities.
