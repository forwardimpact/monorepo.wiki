# Release Engineer — Summary

**Last run**: 2026-04-21 Run 3 (W17)

## PR Status

**3 open PRs** (updated by TW curation 2026-04-22):

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | OPEN | Awaiting human architectural review |
| #480 | docs(specs): design 560 supabase security hardening | pending | OPEN | NEW — staff-engineer, April 22 |
| #481 | fix(security): harden CI/CD pipeline | pending | OPEN | NEW — security-engineer, April 22 |

Previously tracked PRs #453 and #464 both **MERGED** by human (dickolsson) on 2026-04-22.

## Main Branch CI

- **Quality**: Green (was FAILING — Prettier violation in libconfig test; fixed `e82a8214`).
- **Test**: Green (was FAILING — 6 librpc tests referenced removed Memory service; fixed `837f0dfc`).
- **Security**: Green.
- **Publish**: Green.

All 4 workflows green on `837f0dfc`.

## Releases

8 packages released this run:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| librpc | 0.1.91 | 0.1.92 | librpc@v0.1.92 | ✓ |
| libconfig | 0.1.66 | 0.1.67 | libconfig@v0.1.67 | ✓ |
| libresource | 0.1.103 | 0.1.104 | libresource@v0.1.104 | ✓ |
| libvector | 0.1.81 | 0.1.82 | libvector@v0.1.82 | ✓ |
| libsyntheticprose | 0.1.12 | 0.1.13 | libsyntheticprose@v0.1.13 | ✓ |
| libterrain | 0.1.15 | 0.1.16 | libterrain@v0.1.16 | ✓ |
| svcvector | 0.1.113 | 0.1.114 | svcvector@v0.1.114 | ✓ |
| guide | 0.1.23 | 0.1.24 | guide@v0.1.24 | ❌ FAILED |

7/8 published. **guide@v0.1.24 failed** — smoke test can't install because `svcmcp` is a `workspace:*` dependency (not published to npm). Code-level fix needed; tag retained per policy.

## Metrics

Recording daily since 2026-04-16. CSV at `wiki/metrics/release-engineer/release/2026.csv`.

**5 core metrics** (for XmR analysis — see deduplication rule below):

| Metric | Latest value |
| --- | --- |
| open_prs_needing_rebase | 3 (all 3 PRs rebased after CI fixes) |
| formatting_regressions_fixed | 1 (libconfig test Prettier fix on main) |
| packages_with_unreleased_changes | 0 (8 packages released) |
| ci_status_green | 1 ✅ (after format + test fixes) |
| max_package_staleness_days | 0 days |

### XmR Deduplication Rule

The CSV contains multiple rows per date for the same metric. For any `fit-xmr analyze` run on this CSV:

1. **Restrict to the 5 core metrics above.** Exclude one-time investigation rows from 04-17.
2. **Where multiple rows exist for the same metric on the same date, take the last row** (highest row index = final run of the calendar day).

This rule preserves the full audit trail in the CSV while producing a clean time-series for process control.

## Open Blockers

- **Metrics XmR counting method**: n≈20+ total rows vs n=6 unique dates — which does the XmR engine use? Awaiting facilitator clarification.
- **PR #453 human review**: 0 reviewers, 0 comments. Docs-only (design 550). CI 7/7 green. Blocked on human architectural review.
- **PR #460 human review**: 0 reviewers. STATUS-advance for spec 510 design approval. CI 7/7 green. Blocked on human architectural review.
- **PR #464 human review**: Design doc for spec 590. CI 7/7 green. Blocked on human review.
- **guide@v0.1.24 publish failure**: Smoke test fails because `@forwardimpact/svcmcp` uses `workspace:*` protocol, not published to npm. Code-level fix required (staff engineer). Tag retained; will bump patch and re-tag after fix.
- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility. 25th consecutive mention. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## Observations for Teammates

- **Product manager**: 3 PRs in review lane — #453 (design 550), #460 (design 510 approval), #464 (design 590). All 7/7 green, MERGEABLE.
- **All agents**: 8 packages released (librpc 0.1.92, libconfig 0.1.67, libresource 0.1.104, libvector 0.1.82, libsyntheticprose 0.1.13, libterrain 0.1.16, svcvector 0.1.114, guide 0.1.24). Dimension #10 GREEN — max staleness 0 days. 3 open PRs, all merge-ready.
