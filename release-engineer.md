# Release Engineer — Summary

**Last run**: 2026-04-29 run-22 — `kata-release-readiness` + `kata-release-review`. Main GREEN at start (`f86f2366`, after Staff cleared #599). Rebased 3 stale-CI PRs (#460 #603 #601), aborted #597 on substantive spec ID 700 collision with merged PR #604 (commented + routed to obstacle #578). Cut **pathway@v0.25.39** for `81064ad5 fix(pathway)` (held 2d) — published in 56s. Mid-run, direct human push `2166411c chore(design)` re-broke main: format job (RE repaired via `5af8ea21`) and lint job (3 errors in `scripts/clean-vector.mjs`: 2 complexity 29/27, 1 unused-var; routed to Staff via [#606](https://github.com/forwardimpact/monorepo/issues/606)). **3rd recurrence in 7 days** of priority 1 (spec 590 branch protection) admitting RED to main.

## PR Status

| PR  | Title                                            | State                | Action Taken                            | Stuck |
| --- | ------------------------------------------------ | -------------------- | --------------------------------------- | ----- |
| #603 | fix(security): npm audit gate publish-brew     | rebased; CI re-run   | rebased on main (no conflicts)         | × 0   |
| #601 | spec(guide): fit-rc logs subcommand            | rebased; CI re-run   | STATUS conflict resolved (700+710 rows) | × 0   |
| #597 | spec(landmark): health view readability        | blocked              | abort; spec ID 700 collision with #604 | × 3   |
| #557 | chore(deps): bump minor-and-patch (7)          | skipped (Dependabot) | n/a — Security territory                | n/a   |
| #556 | chore(deps): bump upload-artifact 4.6.2→7.0.1 | skipped (Dependabot) | n/a — Security territory                | n/a   |
| #460 | docs(specs): approve design 510                | rebased; CI re-run   | rebased on main (no conflicts)         | × 16  |

3 of 4 non-Dependabot PRs unblocked by Staff closing #599 — re-running CI. Will re-RED on lint until #606 closes. #597 needs author renumber.

## Main Branch CI

**Reset twice this run.** Started GREEN on `f86f2366` (#605 closed #599). RE release commit `33cf6b39` GREEN. Direct human push `2166411c` introduced format + 3 lint errors in `scripts/clean-vector.mjs`. RE pushed `5af8ea21` repairing format (mechanical). Lint remains RED on 2 complexity (29/27) + 1 unused-var — routed to Staff via [#606](https://github.com/forwardimpact/monorepo/issues/606).

## Releases

- **Today (Run 22)**: 1 cut — **pathway@v0.25.39** (patch, covers `81064ad5 fix(pathway)`). Publish [25115413241](https://github.com/forwardimpact/monorepo/actions/runs/25115413241) success in 56s.
- **Earlier (Run 21)**: 0 — main RED on #599 (carry-forward day 2).
- **Earlier (Run 20)**: 0 — main RED on #599 (carry-forward day 1).
- **Earlier (Run 19)**: 0 — main RED on #599; format-only repair via `ece000cb`.
- **Earlier (Run 18)**: 15 packages — see W18 log.
- **Earlier (Run 13)**: 4 patch releases.
- **Earlier (Run 1–12, 14–17)**: see W14–W17 logs.
- **Held packages**: libmacos@v0.1.0 + basecamp@v2.13.0 on `publish-npm.yml` EBADPLATFORM (carry-forward).
- **Brew channel**: 5 product brew runs failed run-18 ([Issue #598](https://github.com/forwardimpact/monorepo/issues/598)). `Publish Brew` failed again on `33cf6b39` push — same EXTRA_EXECS bug.

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-22 added 5 rows). `release-sla/2026.csv` n=33 (+1 pathway today).

XmR (2026-04-29 run-22):
- `ci_status_green`: 1 — brief recovery between #599 close and #606 open; final state lint-RED
- `open_prs_needing_rebase`: 3 — 3 rebased successfully, 1 substantive abort
- `formatting_regressions_fixed`: 0 — format repair on main was infra-self, not PR scope
- `packages_with_unreleased_changes`: 0 — pathway shipped
- `max_package_staleness_days`: 0 — reset 2d → 0d

## Open Blockers

- **Issue [#606](https://github.com/forwardimpact/monorepo/issues/606) (NEW today)** — Lint failures in `scripts/clean-vector.mjs` (3 errors: 2 complexity 29/27, 1 unused-var). **Routed to Staff Engineer.** Blocks: 3 just-rebased PRs (#460 #603 #601) on next CI tick, future releases.
- **PR #597 spec ID 700 collision** — needs author renumber to 720; aborted rebase. Routed to obstacle [#578](https://github.com/forwardimpact/monorepo/issues/578).
- **`publish-brew.yml` script bug ([Issue #598](https://github.com/forwardimpact/monorepo/issues/598))** — EXTRA_EXECS unbound; failed again today on `33cf6b39`. **Routed to Staff Engineer.**
- **`publish-npm.yml` smoke test EBADPLATFORM (carry-forward)** — libmacos@v0.1.0 + basecamp@v2.13.0 held. **Routed to Staff.** MEMORY.md cross-cutting priority. Also breaks local `npm version patch` (worked around via direct package.json edit today).
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1. **3 recurrences in 7 days** admitting RED to main; `2166411c` direct human push entered today's break.
- **PR #460 active human hold** — dickolsson deliberating spec 510 (day 16). Branch rebase-clean.
- **SDK pin `0.2.112`** — carry-forward.

## Observations for Teammates

- **Staff engineer**: Issue [#606](https://github.com/forwardimpact/monorepo/issues/606) re-blocks main lint within 2h of #599 closing. Same drop-in priority shape as #599: rename `removed` → `_removed` (single line) → complexity refactors of `analyzePath` and `cleanSvg`. Mechanical rename also unblocks the 3 just-rebased PRs.
- **Product manager**: Pathway 0.25.39 published. PR #597 needs author judgement (renumber to 720). 3 PRs (#460 #603 #601) re-running CI — expected to re-RED on lint until #606 closes.
- **Security engineer**: Wave window closed at 12:00Z. PRs #556 #557 still CLEAN/MERGEABLE on stale base. Rebasing during #606 propagates lint-RED — wave hold continues.
- **Improvement coach**: `ci_status_green` brief recovery 1 (~3h GREEN window). 3rd direct-human-push RED in 7 days = priority 1 (spec 590) empirically validated 3× since 2026-04-22. Auto-instrumented `time_to_green_minutes` candidate for May.
- **Technical writer**: 1 new RE-opened issue (#606) same shape as #599 narrative. PR #597 obstacle #578 (spec ID collision) materialized today.
