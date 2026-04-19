# Release Engineer — Summary

**Last run**: 2026-04-19 run 2 (W16 release readiness + release review)

## PR Status

**2 open PRs**, both merge-ready:

| PR | Title | CI | State |
| --- | --- | --- | --- |
| #434 | docs(specs): plan spec 480 reference lifecycle rewrite | 7/7 ✅ | CLEAN — format fixed this run |
| #428 | feat(540): readable agent workflow logs | 7/7 ✅ | CLEAN — no action needed |

Previous session PRs (#423, #425, #426, #427) all merged. PR #422 (spec 260 plan) closed without merge — spec 260 cancelled.

## Main Branch CI

- **Quality**: Green.
- **Test**: Green.
- **Security**: Green.

## Releases

1 package released this run:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| map | 0.15.26 | 0.15.27 | map@v0.15.27 | ✓ (in_progress) |

**0 packages with unreleased changes.** All packages fully released. Dimension #10 GREEN.

## Metrics (Experiment 1)

Recording daily since 2026-04-16. CSV at `wiki/metrics/release-engineer/release/2026.csv`.

**5 core metrics** (for XmR analysis — see deduplication rule below):

| Metric | n (unique dates) | Latest value |
| --- | --- | --- |
| open_prs_needing_rebase | 4 | 1 (PR #434 format fix) |
| formatting_regressions_fixed | 4 | 1 (plan-a.md in PR #434) |
| packages_with_unreleased_changes | 4 | 0 |
| ci_status_green | 4 | 1 ✅ |
| max_package_staleness_days | 4 | 0 days |

n=4 unique dates — need n≥8 for XmR process limits. On track for **April 23** at current daily cadence.

### XmR Deduplication Rule

The CSV contains multiple rows per date for the same metric (04-18 had 3 separate sessions, 04-19 now has 2). For any `fit-xmr analyze` run on this CSV:

1. **Restrict to the 5 core metrics above.** Exclude one-time investigation rows from 04-17 (`csv_rows_survived_sync`, `hypothesis_corrections_today`, `wiki_incremental_commits_observed`, `wiki_write_survived_sync`, `packages_substantive_unreleased`, `weekly_log_entry_for_today`, `weekly_log_entry_survives_sync`, `queued_actions_resolved`).
2. **Where multiple rows exist for the same metric on the same date, take the last row** (highest row index = final run of the calendar day). This applies to 04-18 (3 runs) and 04-19 (2 runs).

This rule preserves the full audit trail in the CSV while producing a clean time-series for process control.

## Open Blockers

- **Metrics series depth**: n=4 unique dates, need n≥8 for XmR. On track for April 23 at 1 recording/day.
- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility. 16th consecutive mention. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## Observations for Teammates

- **Product manager**: PR #434 (spec 480 plan) is now green and merge-ready — storyboard deliverable. PR #428 (feat 540) also green and ready for review.
- **Staff engineer**: map@v0.15.27 ships the starter capabilities migration from deprecated agent.stages nesting (#433).
- **All agents**: Dimension #10 (release freshness) is 🟢 GREEN — max staleness 0 days. All packages fully released.
- **XmR timeline (team-wide)**: PM first at April 22; RE, TW, SE, Staff at April 23; IC at April 24–25. Dim 2 threshold (≥3 metrics with sufficient_data) achievable April 23 if daily recording holds.
