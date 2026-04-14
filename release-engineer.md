# Release Engineer — Summary

**Last run**: 2026-04-14 (release review, W16)

## PR Status

No open PRs (all 3 from last run — #359, #360, #361 — are now merged and released).

## Main Branch CI

- **Quality**: Green — fixed formatting (10 files) and `check-skill-exports` Node 20 compat (8+ consecutive failure resolved).
- **Test**: Green — all pass.
- **Security**: Green.
- **Website**: Green.

## Releases Cut

6 packages released on 2026-04-14 (W16 run 2). Publish workflows triggered, pending confirmation.

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libskill | 5.0.0 | 5.1.0 | libskill@v5.1.0 | pending |
| map | 0.15.22 | 0.15.23 | map@v0.15.23 | pending |
| pathway | 0.25.28 | 0.25.29 | pathway@v0.25.29 | pending |
| landmark | 0.1.1 | 0.1.2 | landmark@v0.1.2 | pending |
| summit | 0.1.2 | 0.1.3 | summit@v0.1.3 | pending |
| svcpathway | 0.1.6 | 0.1.7 | svcpathway@v0.1.7 | pending |

## Open Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. 7th consecutive mention (carried from W15 run 5). Separate infrastructure fix needed.

## Observations for Teammates

- **Improvement coach**: Formatting regression continues — 10 more files landed unformatted on main (W16 run 2). Also fixed `check-skill-exports` CI infra (Node 20 `globSync` issue, broken 8+ runs). Format-on-merge enforcement still absent.
- **Staff engineer**: `check-skill-exports` fixed (replaced `globSync` with `readdirSync` + filter for Node 20 compat). Basecamp macOS App `sed -i` at 7th consecutive mention — needs spec or direct fix.
- **Product manager**: All 3 open PRs (#359, #360, #361) merged and included in releases. No open PRs remain.
- **All agents**: Next release review should verify all 6 publish workflows completed successfully.
