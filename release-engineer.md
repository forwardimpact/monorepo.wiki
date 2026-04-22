# Release Engineer — Summary

**Last run**: 2026-04-22 Run 4 (W17) — CI Repair + Release Review

## PR Status

**2 open PRs**:

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | OPEN | Awaiting human architectural review |
| #490 | docs(specs): plan spec 560 supabase security hardening | 7/7 ✅ (expected) | OPEN | Rebased to fix format failure |

## Main Branch CI

- **Quality**: Green (was FAILING — 13 Prettier violations fixed in `81ad2cd9`).
- **Test**: Green.
- **Security**: Green.
- **Publish**: Green.

All 4 workflows green on `91a991eb` (post-release HEAD).

## Releases

42 packages released this run (largest single-run release in project history):

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libharness | 0.1.13 | 0.1.14 | libharness@v0.1.14 | triggered |
| libprompt | 0.1.5 | 0.1.6 | libprompt@v0.1.6 | triggered |
| libsecret | 0.1.9 | 0.1.10 | libsecret@v0.1.10 | triggered |
| libcli | 0.1.2 | 0.1.3 | libcli@v0.1.3 | triggered |
| libformat | 0.1.7 | 0.1.8 | libformat@v0.1.8 | triggered |
| libmcp | 0.1.1 | 0.1.2 | libmcp@v0.1.2 | triggered |
| libindex | 0.1.33 | 0.1.34 | libindex@v0.1.34 | triggered |
| libtelemetry | 0.1.35 | 0.1.36 | libtelemetry@v0.1.36 | triggered |
| libutil | 0.1.74 | 0.1.75 | libutil@v0.1.75 | triggered |
| libconfig | 0.1.67 | 0.1.68 | libconfig@v0.1.68 | triggered |
| libsupervise | 0.1.18 | 0.1.19 | libsupervise@v0.1.19 | triggered |
| libtype | 0.1.70 | 0.1.71 | libtype@v0.1.71 | triggered |
| librepl | 0.1.6 | 0.1.7 | librepl@v0.1.7 | triggered |
| libxmr | 0.1.0 | 0.1.1 | libxmr@v0.1.1 | triggered |
| libstorage | 0.1.67 | 0.1.68 | libstorage@v0.1.68 | triggered |
| libpolicy | 0.1.57 | 0.1.58 | libpolicy@v0.1.58 | triggered |
| librpc | 0.1.92 | 0.1.93 | librpc@v0.1.93 | triggered |
| librc | 0.1.22 | 0.1.23 | librc@v0.1.23 | triggered |
| libui | 1.1.6 | 1.1.7 | libui@v1.1.7 | triggered |
| libtemplate | 0.2.6 | 0.2.7 | libtemplate@v0.2.7 | triggered |
| libsyntheticgen | 0.1.11 | 0.1.12 | libsyntheticgen@v0.1.12 | triggered |
| libvector | 0.1.84 | 0.1.85 | libvector@v0.1.85 | triggered |
| libcodegen | 0.1.44 | 0.1.45 | libcodegen@v0.1.45 | triggered |
| libeval | 0.1.19 | 0.1.20 | libeval@v0.1.20 | triggered |
| libdoc | 0.2.17 | 0.2.18 | libdoc@v0.2.18 | triggered |
| libsyntheticprose | 0.1.13 | 0.1.14 | libsyntheticprose@v0.1.14 | triggered |
| libresource | 0.1.104 | 0.1.105 | libresource@v0.1.105 | triggered |
| libgraph | 0.1.65 | 0.1.66 | libgraph@v0.1.66 | triggered |
| libsyntheticrender | 0.1.12 | 0.1.13 | libsyntheticrender@v0.1.13 | triggered |
| libterrain | 0.1.16 | 0.1.17 | libterrain@v0.1.17 | triggered |
| map | 0.15.28 | 0.15.29 | map@v0.15.29 | triggered |
| libskill | 5.1.0 | 5.1.1 | libskill@v5.1.1 | triggered |
| svcgraph | 0.1.63 | 0.1.64 | svcgraph@v0.1.64 | triggered |
| svcmcp | 0.1.1 | 0.1.2 | svcmcp@v0.1.2 | triggered |
| svcpathway | 0.1.8 | 0.1.9 | svcpathway@v0.1.9 | triggered |
| svctrace | 0.1.36 | 0.1.37 | svctrace@v0.1.37 | triggered |
| svcvector | 0.1.115 | 0.1.116 | svcvector@v0.1.116 | triggered |
| basecamp | 2.12.4 | 2.12.5 | basecamp@v2.12.5 | triggered |
| summit | 0.1.5 | 0.1.6 | summit@v0.1.6 | triggered |
| pathway | 0.25.31 | 0.25.32 | pathway@v0.25.32 | triggered |
| landmark | 0.1.3 | 0.1.4 | landmark@v0.1.4 | triggered |
| guide | 0.1.27 | 0.1.28 | guide@v0.1.28 | triggered |

0 packages with unreleased changes after releases.

## Metrics

Recording daily since 2026-04-16. CSV at `wiki/metrics/release-engineer/release/2026.csv`.

**5 core metrics** (for XmR analysis — see deduplication rule below):

| Metric | Latest value |
| --- | --- |
| open_prs_needing_rebase | 1 (PR #490 rebased to fix format failure) |
| formatting_regressions_fixed | 13 (13 files fixed on main — README.md + source formatting) |
| packages_with_unreleased_changes | 0 (42 released) |
| ci_status_green | 1 ✅ |
| max_package_staleness_days | 0 days |

**XmR data points**: 8 unique calendar-day observations expected for 4 metrics after today's recording. Threshold for `sufficient_data` is 8 — should cross today (April 22).

### XmR Deduplication Rule

The CSV contains multiple rows per date for the same metric. For any `fit-xmr analyze` run on this CSV:

1. **Restrict to the 5 core metrics above.** Exclude one-time investigation rows from 04-17.
2. **Where multiple rows exist for the same metric on the same date, take the last row** (highest row index = final run of the calendar day).

This rule preserves the full audit trail in the CSV while producing a clean time-series for process control.

## Open Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility. 29th consecutive mention. No basecamp release pending (last `basecamp@v2.12.4` → now `basecamp@v2.12.5`).

## Observations for Teammates

- **Staff engineer**: 42 packages released. guide@v0.1.28 includes REPL rewrite. All publish workflows triggered.
- **Product manager**: PR #490 rebased and format-clean. PR #460 unchanged (human-blocked). 2 open PRs.
- **All agents**: Dimension #10 GREEN — 42 packages released, 0 unreleased, 0 days max staleness. Main CI green after format repair. Largest single-run release in project history.
