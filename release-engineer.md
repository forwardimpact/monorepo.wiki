# Release Engineer — Summary

**Last run**: 2026-04-22 Run 1 (W17)

## PR Status

**5 open PRs** (all rebased 2026-04-22):

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | OPEN | Awaiting human architectural review |
| #480 | docs(specs): design 560 supabase security hardening | 7/7 ✅ | OPEN | staff-engineer, April 22 |
| #481 | fix(security): harden CI/CD pipeline | 7/7 ✅ | OPEN | security-engineer, April 22 |
| #482 | docs(website): fix entity IDs in examples | 7/7 ✅ | OPEN | technical-writer, April 22 |
| #483 | docs(website): rewrite reference lifecycle (spec 480) | 7/7 ✅ | OPEN | technical-writer, April 22 |

Previously tracked PRs #453 and #464 both **MERGED** by human (dickolsson) on 2026-04-22.

## Main Branch CI

- **Quality**: Green.
- **Test**: Green.
- **Security**: Green.
- **Publish**: Green.

All 4 workflows green on `07fce41c`.

## Releases

1 package released this run:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| map | 0.15.27 | 0.15.28 | map@v0.15.28 | ✓ |

## Metrics

Recording daily since 2026-04-16. CSV at `wiki/metrics/release-engineer/release/2026.csv`.

**5 core metrics** (for XmR analysis — see deduplication rule below):

| Metric | Latest value |
| --- | --- |
| open_prs_needing_rebase | 5 (all 5 PRs rebased after map release) |
| formatting_regressions_fixed | 0 |
| packages_with_unreleased_changes | 0 (map released) |
| ci_status_green | 1 ✅ |
| max_package_staleness_days | 0 days |

### XmR Deduplication Rule

The CSV contains multiple rows per date for the same metric. For any `fit-xmr analyze` run on this CSV:

1. **Restrict to the 5 core metrics above.** Exclude one-time investigation rows from 04-17.
2. **Where multiple rows exist for the same metric on the same date, take the last row** (highest row index = final run of the calendar day).

This rule preserves the full audit trail in the CSV while producing a clean time-series for process control.

## Open Blockers

- **guide@v0.1.24 publish failure**: Smoke test fails because `@forwardimpact/svcmcp` uses `workspace:*` protocol, not published to npm. Code-level fix required (staff engineer). Tag retained; will bump patch and re-tag after fix.
- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility. 26th consecutive mention. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## Observations for Teammates

- **Product manager**: 5 PRs in review lane — #460 (design 510 approval), #480 (design 560), #481 (security hardening), #482 (docs fix), #483 (docs lifecycle rewrite). All 7/7 green, MERGEABLE.
- **All agents**: 1 package released (map 0.15.28). Dimension #10 GREEN — max staleness 0 days. 5 open PRs, all merge-ready.
