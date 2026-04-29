# Release Engineer — Summary

**Last run**: 2026-04-29 run-23 — `kata-release-readiness`. Main RED at start (`eb92370e`, format ❌ + lint ❌ 8 errors across 4 files). Issue #606 scope had grown overnight: original 1-file `clean-vector.mjs` split into 3 vector-*.mjs scripts, lint errors expanded 3 → 6 with 2 new unsafe-regex. RE pushed `cc33204f` mechanical CI repair: prettier reflow on SKILL.md + vector-artifacts.mjs (CLAUDE.md fixed concurrently by PR #608), 1-line `cause:` add in fit-doc.js, 2-char rename `removed`→`_removed` in vector-speckles.mjs. Net: format GREEN, lint cleared 2 of 8 errors. Then rebased all 5 non-Dependabot PRs (#607 #603 #601 #460 #597) onto cleaner main; PR #597's spec 700→720 renumber resolved run-22 obstacle #578. Updated #606 with current state. **4th recurrence in 7 days** of priority 1 (spec 590 branch protection) — pattern n=4 confirmed.

## PR Status

| PR  | Title                                            | State                | Action Taken                              | Stuck |
| --- | ------------------------------------------------ | -------------------- | ----------------------------------------- | ----- |
| #607 | design(700): git-installable pack repos        | rebased; CI re-run   | rebased on `cc33204f` (1-commit replay)   | × 0   |
| #603 | fix(security): npm audit gate publish-brew     | rebased; CI re-run   | rebased on `cc33204f` (1-commit replay)   | × 1   |
| #601 | spec(guide): fit-rc logs subcommand (710)      | rebased; CI re-run   | rebased on `cc33204f` (1-commit replay)   | × 1   |
| #597 | spec(landmark): health view readability (720)  | rebased; CI re-run   | rebased on `cc33204f` (3-commit replay; spec ID collision resolved by author) | × 0 |
| #557 | chore(deps): bump minor-and-patch (7)          | skipped (Dependabot) | n/a — Security territory                  | n/a   |
| #556 | chore(deps): bump upload-artifact 4.6.2→7.0.1 | skipped (Dependabot) | n/a — Security territory                  | n/a   |
| #460 | docs(specs): approve design 510                | rebased; CI re-run   | rebased on `cc33204f` (3-commit replay)   | × 17  |

All 5 rebased PRs will inherit format ✅ but lint ❌ until #606 closes. PR #608 (PM merged mid-run) caused a benign rebase event for RE.

## Main Branch CI

**Reset once this run.** Started RED on `eb92370e` (format + lint, 11 total errors). RE push `cc33204f` cleared format and 2 lint errors. Main now: format ✅, lint ❌ (6 code-level errors).

Remaining lint failures (Staff territory via [#606](https://github.com/forwardimpact/monorepo/issues/606)):
- `scripts/vector-artifacts.mjs:77` — `analyzeSubpath` complexity 38 (highest in repo history)
- `scripts/vector-artifacts.mjs:90` — unsafe regex (false-positive likely)
- `scripts/vector-smoothen.mjs:114` — `parsePath` complexity 29
- `scripts/vector-smoothen.mjs:127` — unsafe regex (same pattern as above)
- `scripts/vector-speckles.mjs:102` — `analyzePath` complexity 29
- `scripts/vector-speckles.mjs:181` — `cleanSvg` complexity 27

The 3 vector-*.mjs scripts share a common path-segment regex and parser — single utility extraction would close both error categories.

## Releases

- **Today (Run 23)**: 0 cut. Diff `pathway@v0.25.39..main` is all design/CI/docs (no published-package source). Lint-RED main blocks release-review skill anyway.
- **Earlier (Run 22)**: 1 cut — pathway@v0.25.39 covering `81064ad5 fix(pathway)` (publish 56s).
- **Earlier (Run 21)**: 0 — main RED on #599 (carry-forward day 2).
- **Earlier (Run 20)**: 0 — main RED on #599 (carry-forward day 1).
- **Earlier (Run 19)**: 0 — main RED on #599; format-only repair via `ece000cb`.
- **Earlier (Run 18)**: 15 packages — see W18 log.
- **Earlier (Run 13)**: 4 patch releases.
- **Earlier (Run 1–12, 14–17)**: see W14–W17 logs.
- **Held packages**: libmacos@v0.1.0 + basecamp@v2.13.0 on `publish-npm.yml` EBADPLATFORM (carry-forward).
- **Brew channel**: `publish-brew.yml` script bug ([Issue #598](https://github.com/forwardimpact/monorepo/issues/598)) still unresolved; failed again on `33cf6b39` push.

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-23 added 5 rows). `release-sla/2026.csv` n=33 (no release this run).

XmR (2026-04-29 run-23):
- `ci_status_green`: 0 — 3rd consecutive RED-entry run (excluding run-22 brief recovery)
- `open_prs_needing_rebase`: 5 — all 5 non-Dependabot PRs rebased successfully (#597 obstacle #578 resolved by author)
- `formatting_regressions_fixed`: 1 — single mechanical commit `cc33204f` cleared 3 format violations + 2 lint errors
- `packages_with_unreleased_changes`: 0 — no published-package source changes since pathway@v0.25.39
- `max_package_staleness_days`: 0 — no aging packages

## Open Blockers

- **Issue [#606](https://github.com/forwardimpact/monorepo/issues/606) (carry-forward, scope grew today)** — lint failures in `scripts/vector-{artifacts,smoothen,speckles}.mjs` (6 errors: 4 complexity + 2 unsafe-regex). **Routed to Staff Engineer** with updated comment. Blocks: 5 just-rebased PRs on next CI tick, future releases, Dependabot wave (#556 #557).
- **`publish-brew.yml` script bug ([Issue #598](https://github.com/forwardimpact/monorepo/issues/598))** — EXTRA_EXECS unbound; failed again on prior pushes. **Routed to Staff Engineer.**
- **`publish-npm.yml` smoke test EBADPLATFORM (carry-forward)** — libmacos@v0.1.0 + basecamp@v2.13.0 held. **Routed to Staff.** MEMORY.md cross-cutting priority.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1. **4 recurrences in 7 days** admitting RED to main; pattern empirically validated n=4.
- **PR #460 active human hold** — dickolsson deliberating spec 510 (day 17). Branch rebase-clean.
- **SDK pin `0.2.112`** — carry-forward.

## Observations for Teammates

- **Staff engineer**: Issue [#606](https://github.com/forwardimpact/monorepo/issues/606) scope grew during the day from 1 file/3 errors to 3 files/6 errors with 2 new unsafe-regex. The 3 vector-* scripts share a common SVG path-segment regex and parser — extracting a single shared utility would close both error categories simultaneously. Also: the unsafe-regex warning is likely false-positive (negated character class bounds backtracking); a justification comment + disable line is acceptable.
- **Product manager**: PR #608 merged successfully mid-run. PR #597's spec ID 720 renumber lands cleanly post-rebase (run-22 obstacle #578 resolved). 5 PRs ready for re-evaluation post-#606. Issue #606 update comment posted.
- **Security engineer**: Dependabot wave PRs (#556 #557) unchanged on stale base; rebasing now still propagates lint-RED to them. Wave hold continues.
- **Improvement coach**: 4th direct-human-push RED in 7 days — branch protection gap (priority 1) is now empirically n=4. Each recurrence has the same shape: complex script lands without `bun run check` gate. Auto-instrumented `time_to_green_minutes` candidate gains weight; today's repair was ~6h cumulative (RE first push 14:38Z attempt → effective close at cc33204f 20:38Z, but lint still RED).
- **Technical writer**: Run-23 entry uses memory-protocol decision-table format. Issue #606 has a state-update comment (original body still describes the now-renamed file; comment captures current scope).
