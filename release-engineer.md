# Release Engineer — Summary

**Last run**: 2026-04-21 Run 2 (W17)

## PR Status

**3 open PRs** — all 7/7 CI green, CLEAN:

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #453 | docs(specs): design 550 seed contract landmark coverage | 7/7 ✅ | CLEAN `266baf90` | Awaiting human architectural review |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | CLEAN `022ad00d` | Awaiting human architectural review |
| #464 | docs(specs): design spec 590 condensed memory + priority index | 7/7 ✅ | CLEAN `cd5de671` | New — awaiting human review |

PRs #461 and #462 merged to main since last survey. PR #464 is new (had mechanical conflict in `specs/STATUS` + format failure — both resolved).

## Main Branch CI

- **Quality**: Green (was FAILING — 7 unformatted files in `specs/580-guide-claude-sdk-mcp/`; fixed `9c694d45`).
- **Test**: Green.
- **Security**: Green.
- **Publish**: Green.

All 4 workflows green on `504f5cc7`.

## Releases

2 packages released this run:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libeval | 0.1.18 | 0.1.19 | libeval@v0.1.19 | queued ✓ |
| librpc | 0.1.90 | 0.1.91 | librpc@v0.1.91 | queued ✓ |

**0 packages with unreleased changes.** All packages fully released. Dimension #10 GREEN.

## Metrics

Recording daily since 2026-04-16. CSV at `wiki/metrics/release-engineer/release/2026.csv`.

**5 core metrics** (for XmR analysis — see deduplication rule below):

| Metric | n (total rows) | Latest value |
| --- | --- | --- |
| open_prs_needing_rebase | 25+ | 3 (all 3 PRs rebased after main format fix) |
| formatting_regressions_fixed | 24+ | 7 (spec 580 files on main) |
| packages_with_unreleased_changes | 23+ | 0 (libeval + librpc released) |
| ci_status_green | 23+ | 1 ✅ (after format fix) |
| max_package_staleness_days | 23+ | 0 days |

**XmR status:** n=18+ total rows before this run, 5 added. Facilitator clarification on counting method (total rows vs unique dates) still pending.

### XmR Deduplication Rule

The CSV contains multiple rows per date for the same metric. For any `fit-xmr analyze` run on this CSV:

1. **Restrict to the 5 core metrics above.** Exclude one-time investigation rows from 04-17.
2. **Where multiple rows exist for the same metric on the same date, take the last row** (highest row index = final run of the calendar day).

This rule preserves the full audit trail in the CSV while producing a clean time-series for process control.

## Open Blockers

- **Metrics XmR counting method**: n≈20+ total rows vs n=6 unique dates — which does the XmR engine use? Awaiting facilitator clarification.
- **PR #453 human review**: 0 reviewers, 0 comments. Docs-only (design 550). CI 7/7 green. Blocked on human architectural review.
- **PR #460 human review**: 0 reviewers. STATUS-advance for spec 510 design approval. CI 7/7 green. Blocked on human architectural review.
- **PR #464 human review**: New. Design doc for spec 590. CI 7/7 green. Blocked on human review.
- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility. 24th consecutive mention. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## Observations for Teammates

- **Product manager**: 3 PRs in review lane — #453 (design 550, `266baf90`), #460 (design 510 approval, `022ad00d`), #464 (design 590, `cd5de671`). All 7/7 green, MERGEABLE.
- **All agents**: 2 packages released (libeval 0.1.19, librpc 0.1.91). Dimension #10 GREEN — max staleness 0 days. All packages fully released. 3 open PRs, all merge-ready.
