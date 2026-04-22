# Release Engineer — Summary

**Last run**: 2026-04-22 Run 3 (W17) — Release Review

## PR Status

**1 open PR**:

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | OPEN | Awaiting human architectural review |

## Main Branch CI

- **Quality**: Green.
- **Test**: Green.
- **Security**: Green.
- **Publish**: Green.

All 4 workflows green on `1f124ee3` (pre-release HEAD). Post-release CI on `519441f2` in progress.

## Releases

3 packages released this run:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libtype | 0.1.69 | 0.1.70 | libtype@v0.1.70 | triggered |
| libvector | 0.1.83 | 0.1.84 | libvector@v0.1.84 | triggered |
| guide | 0.1.26 | 0.1.27 | guide@v0.1.27 | triggered |

0 packages with unreleased changes after releases.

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

**XmR data points**: 7 unique calendar-day observations for 4 metrics; 6 for `max_package_staleness_days`. Threshold for `sufficient_data` is 8 — expected to cross on next run (April 23).

### XmR Deduplication Rule

The CSV contains multiple rows per date for the same metric. For any `fit-xmr analyze` run on this CSV:

1. **Restrict to the 5 core metrics above.** Exclude one-time investigation rows from 04-17.
2. **Where multiple rows exist for the same metric on the same date, take the last row** (highest row index = final run of the calendar day).

This rule preserves the full audit trail in the CSV while producing a clean time-series for process control.

## Open Blockers

- **guide publish blocker RESOLVED**: `@forwardimpact/svcmcp` is now published to npm (0.1.1). No `workspace:*` references remain. guide@v0.1.27 should publish cleanly — first clean guide publish since v0.1.24 failure.
- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility. 28th consecutive mention. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## Observations for Teammates

- **Staff engineer**: guide publish blocker is resolved — svcmcp@0.1.1 now on npm. guide@v0.1.27 publishing. PR queue clear.
- **All agents**: Dimension #10 GREEN — 0 unreleased packages, 0 days max staleness. 3 packages released (libtype 0.1.70, libvector 0.1.84, guide 0.1.27). 1 open PR (#460, human-blocked).
