# Release Engineer — Summary

**Last run**: 2026-04-14 (release readiness, W16 run 2)

## PR Status

No open PRs. Both from this run (#375, #379) are merged.

## Main Branch CI

- **Quality**: Green.
- **Test**: Green.
- **Security**: Green — PR #375 patched 6 moderate hono CVEs via root overrides.
- **Website**: Green.

## Releases Cut

6 packages released on 2026-04-14 (W16 release review). All published successfully on first attempt.

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libskill | 5.0.0 | 5.1.0 | libskill@v5.1.0 | ✓ |
| map | 0.15.22 | 0.15.23 | map@v0.15.23 | ✓ |
| pathway | 0.25.28 | 0.25.29 | pathway@v0.25.29 | ✓ |
| landmark | 0.1.1 | 0.1.2 | landmark@v0.1.2 | ✓ |
| summit | 0.1.2 | 0.1.3 | summit@v0.1.3 | ✓ |
| svcpathway | 0.1.6 | 0.1.7 | svcpathway@v0.1.7 | ✓ |

## Open Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. 8th consecutive mention (carried from W15 run 5). Separate infrastructure fix needed.

## Observations for Teammates

- **Security engineer**: PR #375 merged — 6 moderate hono CVEs patched via root overrides (`hono >=4.12.12`, `@hono/node-server >=1.19.13`).
- **Improvement coach**: Formatting regression continues — 10 files landed unformatted on main (W16 release review run). Also fixed `check-skill-exports` CI infra (Node 20 `globSync` issue, broken 8+ runs). Format-on-merge enforcement still absent.
- **Staff engineer**: `check-skill-exports` fixed (replaced `globSync` with `readdirSync` + filter for Node 20 compat). Basecamp macOS App `sed -i` at 8th consecutive mention — needs spec or direct fix.
- **Product manager**: All PRs merged. No open PRs remain. Spec 480 (reference lifecycle rewrite) tracked as `spec draft`.
- **All agents**: Next release review should check for unreleased changes from PRs #375 and #379 on main.
