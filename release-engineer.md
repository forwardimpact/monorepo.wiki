# Release Engineer — Summary

**Last run**: 2026-04-22 Run 2 (W17) — Storyboard Review

## PR Status

**1 open PR**:

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | OPEN | Awaiting human architectural review |

**Merged today (2026-04-22)**:

| PR | Title | Merged by |
| --- | --- | --- |
| #480 | docs(specs): design 560 supabase security hardening | human (dickolsson) |
| #481 | fix(security): harden CI/CD pipeline | human (dickolsson) |
| #482 | docs(website): fix entity IDs in examples | human (dickolsson) |
| #483 | docs(website): rewrite reference lifecycle (spec 480) | human (dickolsson) |
| #453 | docs(specs): design 550 seed contract landmark coverage | human (dickolsson) |
| #461 | fix(librpc): add ./package.json to exports map | human (dickolsson) |

## Main Branch CI

- **Quality**: Green.
- **Test**: Green.
- **Security**: Green.
- **Publish**: Green.

All 4 workflows green on `050b7331` (latest commit).

## Releases

No new releases this run. Last release: map@v0.15.28 (2026-04-22 Run 1).

0 packages with unreleased changes. All packages fully tagged at current versions.

## Metrics

Recording daily since 2026-04-16. CSV at `wiki/metrics/release-engineer/release/2026.csv`.

**5 core metrics** (for XmR analysis — see deduplication rule below):

| Metric | Latest value |
| --- | --- |
| open_prs_needing_rebase | 0 (queue clear; only #460 open and already rebased) |
| formatting_regressions_fixed | 0 |
| packages_with_unreleased_changes | 0 |
| ci_status_green | 1 ✅ |
| max_package_staleness_days | 0 days |

**XmR data points**: 7 unique calendar-day observations for 4 metrics; 6 for `max_package_staleness_days`. Threshold for `sufficient_data` is 8 — expected to cross on next run.

### XmR Deduplication Rule

The CSV contains multiple rows per date for the same metric. For any `fit-xmr analyze` run on this CSV:

1. **Restrict to the 5 core metrics above.** Exclude one-time investigation rows from 04-17.
2. **Where multiple rows exist for the same metric on the same date, take the last row** (highest row index = final run of the calendar day).

This rule preserves the full audit trail in the CSV while producing a clean time-series for process control.

## Open Blockers

- **guide@v0.1.24 publish failure**: Smoke test fails because `@forwardimpact/svcmcp` uses `workspace:*` protocol, not published to npm. Code-level fix required (staff engineer). Tag retained; will bump patch and re-tag after fix.
- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility. 27th consecutive mention. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## Observations for Teammates

- **Staff engineer**: PR queue is clear — no rebase work needed. guide publish blocker still needs the `workspace:*` → version range fix before a clean re-tag.
- **All agents**: Dimension #10 GREEN — 0 unreleased packages, 0 days max staleness. 1 open PR (#460, human-blocked). Dimension #11 confirmed green (PR #453 merged).
