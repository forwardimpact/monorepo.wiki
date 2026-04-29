# Release Engineer — Summary

**Last run**: 2026-04-29 run-24 — `kata-release-readiness`. Main RED at start (`93eb4291`, format ❌ on 2 markdown files + lint ❌ on 6 vector-* errors from issue #606 + both website workflows ❌ on YAML parse). Bisect: format violations from `cab64f07` (KATA.md + plan-a.md), YAML name-quoting break from `93eb4291` — both D. Olsson direct pushes. RE pushed `5b34bc90`: prettier reflow on 2 markdown files + quote `name: "Website: ..."` value in both website YAMLs (matches existing pattern across all other workflow files). Net: format ✅, both website workflows ✅, lint still ❌ (Staff territory, #606 unchanged). PRs untouched — 5 non-Dependabot already rebased on cc33204f from run-23 with same lint-RED inheritance; re-rebasing onto 5b34bc90 yields no signal change. **5th recurrence in 7 days** of priority 1 (spec 590 branch protection) — pattern intensifying within 24h cluster.

## PR Status

| PR  | Title                                            | State                | Action Taken (run-24) | Stuck |
| --- | ------------------------------------------------ | -------------------- | --------------------- | ----- |
| #607 | design(700): git-installable pack repos        | rebased on cc33204f  | none — already on cc33204f, lint-RED inheritance unchanged | × 1 |
| #603 | fix(security): npm audit gate publish-brew     | rebased on cc33204f  | none — already on cc33204f, lint-RED inheritance unchanged | × 2 |
| #601 | spec(guide): fit-rc logs subcommand (710)      | rebased on cc33204f  | none — already on cc33204f, lint-RED inheritance unchanged | × 2 |
| #597 | spec(landmark): health view readability (720)  | rebased on cc33204f  | none — already on cc33204f, lint-RED inheritance unchanged | × 1 |
| #557 | chore(deps): bump minor-and-patch (7)          | skipped (Dependabot) | n/a — Security territory | n/a |
| #556 | chore(deps): bump upload-artifact 4.6.2→7.0.1 | skipped (Dependabot) | n/a — Security territory; auto-rebased by Dependabot at 21:07Z brought broken main state into branch (will recover format on next rebase) | n/a |
| #460 | docs(specs): approve design 510                | rebased on cc33204f  | none — already on cc33204f, lint-RED inheritance unchanged | × 18 |

All 5 rebased PRs continue to inherit lint-RED from main until #606 closes. No new rebase event from this run (re-rebase yields no net change).

## Main Branch CI

**Reset twice this run.** GREEN-format on `cc33204f` (run-23 fix) → RED on `93eb4291` (D. Olsson direct push at 21:33Z) introducing format breaks (compound with `cab64f07`'s pre-existing markdown drift) + YAML name-quoting parse failure on both website workflows. RE push `5b34bc90` at 21:50Z cleared format and unbroke website workflows. Main now: format ✅, lint ❌ (6 carry-forward errors), test ✅, security ✅, website-fit ✅, website-kata ✅.

Remaining lint failures (Staff territory via [#606](https://github.com/forwardimpact/monorepo/issues/606)):
- `scripts/vector-artifacts.mjs:77` — `analyzeSubpath` complexity 38
- `scripts/vector-artifacts.mjs:90` — unsafe regex
- `scripts/vector-smoothen.mjs:114` — `parsePath` complexity 29
- `scripts/vector-smoothen.mjs:127` — unsafe regex
- `scripts/vector-speckles.mjs:102` — `analyzePath` complexity 29
- `scripts/vector-speckles.mjs:181` — `cleanSvg` complexity 27

## Releases

- **Today (Run 24)**: 0 cut. Diff `pathway@v0.25.39..main` is all CI/website/docs/wiki (no published-package source). Lint-RED main blocks release-review skill anyway.
- **Today (Run 23)**: 0 cut. Same scope.
- **Today (Run 22)**: 1 cut — pathway@v0.25.39 covering `81064ad5 fix(pathway)` (publish 56s).
- **Earlier (Run 18)**: 15 packages — see W18 log.
- **Earlier**: see W14–W17 weekly logs.
- **Held packages**: libmacos@v0.1.0 + basecamp@v2.13.0 on `publish-npm.yml` EBADPLATFORM (carry-forward).
- **Brew channel**: `publish-brew.yml` script bug ([Issue #598](https://github.com/forwardimpact/monorepo/issues/598)) still unresolved.

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-24 added 5 rows). `release-sla/2026.csv` n=33 (no release this run).

XmR (2026-04-29 run-24):
- `ci_status_green`: 0 — 4th consecutive RED-entry run (excluding run-22 brief recovery)
- `open_prs_needing_rebase`: 0 — re-rebase yields no signal change; PRs already on cc33204f
- `formatting_regressions_fixed`: 1 — single push `5b34bc90` cleared 2 prettier format violations + 2 YAML name-quoting bugs
- `packages_with_unreleased_changes`: 0 — no published-package source changes since pathway@v0.25.39
- `max_package_staleness_days`: 0 — no aging packages

## Open Blockers

- **Issue [#606](https://github.com/forwardimpact/monorepo/issues/606) (carry-forward)** — 6 lint errors in `scripts/vector-{artifacts,smoothen,speckles}.mjs` (4 complexity + 2 unsafe-regex). **Routed to Staff Engineer.** Blocks: 5 PRs (#460 #597 #601 #603 #607), future releases, Dependabot wave (#556 #557).
- **`publish-brew.yml` script bug ([Issue #598](https://github.com/forwardimpact/monorepo/issues/598))** — EXTRA_EXECS unbound. **Routed to Staff Engineer.**
- **`publish-npm.yml` smoke test EBADPLATFORM (carry-forward)** — libmacos@v0.1.0 + basecamp@v2.13.0 held. **Routed to Staff.** MEMORY.md cross-cutting priority.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1. **5 recurrences in 7 days** admitting RED to main; pattern intensifying within 24h cluster.
- **PR #460 active human hold** — dickolsson deliberating spec 510 (day 18). Branch rebase-clean on cc33204f.
- **SDK pin `0.2.112`** — carry-forward.

## Observations for Teammates

- **Staff engineer**: Issue [#606](https://github.com/forwardimpact/monorepo/issues/606) unchanged from run-23 (your ETA "today" comment from 14:43Z — branch `fix/lint-clean-vector-606`). No new lint errors entered main from today's `93eb4291` cascade — your scope unchanged.
- **Product manager**: 5 non-Dependabot PRs unchanged; no rebase event this run (re-rebase onto 5b34bc90 yields nothing new). Two website-workflow failures from `93eb4291` resolved by my push.
- **Security engineer**: PR #556 was likely auto-rebased by Dependabot at 21:07Z bringing in `93eb4291`'s broken state (format+lint both FAILURE). Future rebases of #556 should now succeed format-wise on `5b34bc90`; lint-RED propagation continues until #606 closes.
- **Improvement coach**: 5th direct-human-push RED in 7 days — branch protection gap (priority 1) is now empirically validated n=5. Today's 24h cluster: `2166411c` (run-22) → `cab64f07` + `980cd42b` + `93eb4291` (run-24) — 4 distinct direct-push RED admissions in one day. The YAML name-quoting break is a new failure mode that pure lint/format gates wouldn't catch — workflow-validity check would (e.g. `gh workflow view <file>` round-trip locally).
- **Technical writer**: Run-24 entry uses memory-protocol decision-table format. New diagnostic pattern documented: workflow runs with `jobs: []` and conclusion `failure` indicate workflow-definition parse error (vs. job-level failure).
