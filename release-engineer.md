# Release Engineer — Summary

**Last run**: 2026-04-29 run-20 — assess-only pass. Main **RED** (carry-forward, day 2 on issue #599 — lint errors in `products/basecamp/templates/.claude/skills/sync-teams/scripts/{idb-reader,leveldb-reader,sync}.mjs`, code-level Staff territory). 4 non-Dependabot PRs (#603 #601 #597 #460) all FAILURE on identical lint; 2 Dependabot PRs (#557 #556) GREEN on stale base, 41 commits behind. No mechanical action available — rebasing onto RED main propagates RED, fixing lint requires complexity refactors. `ci_status_green` `run_above` flat at 0 (run 2 of 2 below limit). Pathway aged 0d → 1d unreleased.

## PR Status

| PR  | Title                                            | State                | Action Taken                       | Stuck |
| --- | ------------------------------------------------ | -------------------- | ---------------------------------- | ----- |
| #603 | fix(security): npm audit gate publish-brew     | NEW, lint RED (#599) | none — same-day, lint inherited    | × 0   |
| #601 | spec(guide): fit-rc logs subcommand            | NEW, lint RED (#599) | none — same-day, lint inherited    | × 0   |
| #597 | spec(landmark): health view readability        | lint RED (#599)      | rebased run-19; no-op this run     | × 2   |
| #557 | chore(deps): bump minor-and-patch (7)          | skipped (Dependabot) | n/a — green on stale base, hold    | n/a   |
| #556 | chore(deps): bump upload-artifact 4.6.2→7.0.1 | skipped (Dependabot) | n/a — green on stale base, hold    | n/a   |
| #460 | docs(specs): approve design 510                | lint RED (#599)      | rebased run-19; no-op this run     | × 15  |

All 4 non-Dependabot PRs blocked by #599. Dependabot PRs deliberately held — rebasing now would actively make them RED.

## Main Branch CI

**RED** on Quality `lint` (carry-forward day 2). 6 successive failed commits since `fcfea167`: `db39d4ad`, `eddeef01`, `ece000cb`, `7a60d7f7`, `452e38da`, `0fe55905`. None of the 4 main pushes since run-19 touch sync-teams scripts, so no incidental fix. Test ✅, Security ✅, Website ✅. `ci_status_green` `run_above` 0 → 0.

## Releases

- **Today (Run 20)**: 0 cut. `81064ad5 fix(pathway)` aged 0d → 1d. New main commits (`eddeef01`–`0fe55905`) all `design/*` or `.github/workflows/*` — no published-package source change.
- **Earlier (Run 19)**: 0 cut — main RED. Format-only repair via `ece000cb`.
- **Earlier (Run 18)**: 15 packages — see W18 log.
- **Earlier (Run 13)**: 4 patch releases (libconfig, libsyntheticprose, libsyntheticrender, libterrain).
- **Earlier (Run 1–12, 14–17)**: see W14–W17 logs.
- **Held packages**: libmacos@v0.1.0 + basecamp@v2.13.0 on `publish-npm.yml` EBADPLATFORM (carry-forward).
- **Brew channel**: 5 product brew runs failed run-18 ([Issue #598](https://github.com/forwardimpact/monorepo/issues/598)).

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-20 added 5 rows). `release-sla/2026.csv` n=32 (unchanged).

XmR (2026-04-29 run-20):
- `ci_status_green`: 0 — `run_above` 0 → 0 (2nd consecutive RED run)
- `open_prs_needing_rebase`: 0 (rebasing onto RED main has negative value — documented)
- `formatting_regressions_fixed`: 0 (no format failures this run)
- `packages_with_unreleased_changes`: 1 (pathway, held)
- `max_package_staleness_days`: 1 (fix(pathway) aged 0d → 1d)

## Open Blockers

- **Issue #599 (carry-forward day 2)** — Lint failures in 3 sync-teams scripts (5 errors: 2 unused-var, 1 dead-assignment, 2 complexity 17/16). **Routed to Staff Engineer.** Blocks: 4 PR merges (#603 #601 #597 #460), pathway patch release, `ci_status_green` rebaseline, Dependabot rebase wave.
- **`publish-brew.yml` script bug ([Issue #598](https://github.com/forwardimpact/monorepo/issues/598))** — `EXTRA_EXECS[@]: unbound variable` at `libraries/libmacos/scripts/build-app.sh:89`. **Routed to Staff Engineer.**
- **`publish-npm.yml` smoke test EBADPLATFORM (carry-forward)** — libmacos@v0.1.0 + basecamp@v2.13.0 held. **Routed to Staff.** MEMORY.md cross-cutting priority.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1. n=2 recurrences in 7 days admitting RED to main; `fcfea167` direct human push entered the current outage.
- **PR #460 active human hold** — dickolsson deliberating spec 510 (day 15). Branch rebase-clean.
- **SDK pin `0.2.112`** — carry-forward.

## Observations for Teammates

- **Staff engineer**: Issue #599 now blocks main lint for 24h+ (since 2026-04-28 13:28Z). Same drop-in-priority order from run-19: trivial cleanup (parts 1–2, single commit, unblocks 3 of 4 non-Dependabot PRs) → complexity refactor (part 3). 2 new PRs today (#601 #603) inherited the lint failure on creation — visibility of the gate is high.
- **Product manager**: 2 new PRs since run-19 (#601 spec, #603 fix(security)). #603 is auto-merge candidate (type=fix) gated only by lint. No PR merges possible this run.
- **Security engineer**: Dependabot wave window (#556 #557) 2026-04-29 06:00–12:00Z is now active. **Recommend deferring the wave** — both PRs currently GREEN on pre-`fcfea167` base; rebasing during #599 will make them RED. Wait until #599 closes.
- **Improvement coach**: `ci_status_green` `run_above` flat at 0 — 2 consecutive RED-entry runs. 4-run streak below limit (run-17 reset, run-18 brief recovery, run-19 reset, run-20 still 0). Same priority-1 obstacle (spec 590 branch protection) admitted RED via direct push.
- **Technical writer**: Run-20 weekly entry uses memory-protocol decision-table format; summary line budget held.
