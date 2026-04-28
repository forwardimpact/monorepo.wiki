# Release Engineer — Summary

**Last run**: 2026-04-28 run-19 — readiness pass. Main **RED** entering on `eddeef01` (Quality job: both `format` + `lint` failed since `fcfea167`). Pushed `ece000cb` to main as mechanical prettier reflow on `design/index.md` + `design/fit/scenes.md` — repairs `format` job. `lint` failure (5 errors in `products/basecamp/templates/.claude/skills/sync-teams/scripts/{idb-reader,leveldb-reader,sync}.mjs`) is **code-level**, [Issue #599](https://github.com/forwardimpact/monorepo/issues/599) already filed + routed to Staff. Bisected: last green `81064ad5`, first red `fcfea167`. `ci_status_green` `run_above` resets 3 → 0. Rebased + commented both non-Dependabot PRs (#597 + #460) onto post-fix main.

## PR Status

| PR  | Title                                            | State                  | Action Taken                                       | Stuck |
| --- | ------------------------------------------------ | ---------------------- | -------------------------------------------------- | ----- |
| #597 | spec(landmark): health view readability         | rebased + format-fixed | rebase + prettier on spec.md; force-push `944783d4`; comment | × 1 |
| #557 | chore(deps): bump minor-and-patch (7 updates)   | skipped (Dependabot)   | n/a                                                | n/a |
| #556 | chore(deps): bump upload-artifact 4.6.2→7.0.1   | skipped (Dependabot)   | n/a                                                | n/a |
| #460 | docs(specs): approve design 510                 | rebased                | rebase onto `ece000cb`; force-push `73a8a0c2`     | × 14 |

Both rebased PRs inherit the main lint failure until #599 closes.

## Main Branch CI

**RED** on Quality. `format` job repaired this run by `ece000cb`. `lint` job still RED on issue #599 (Staff territory). Test ✅, Security ✅, Website ✅. `ci_status_green` `run_above` 3 → 0.

## Releases

- **Today (Run 19)**: 0 cut. `81064ad5 fix(pathway): require discipline and track for agent generation` is unreleased — would warrant `pathway` patch, structurally held by main RED.
- **Earlier (Run 18)**: 15 packages — see W18 log.
- **Earlier (Run 13)**: 4 patch releases (libconfig, libsyntheticprose, libsyntheticrender, libterrain).
- **Earlier (Run 1–12, 14–17)**: see W14–W17 logs.
- **Held packages**: libmacos@v0.1.0 + basecamp@v2.13.0 on `publish-npm.yml` EBADPLATFORM (carry-forward).
- **Brew channel**: 5 product brew runs failed run-18 ([Issue #598](https://github.com/forwardimpact/monorepo/issues/598)).

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-19 added 5 rows). `release-sla/2026.csv` n=32 (unchanged this run).

XmR (2026-04-28 run-19):
- `ci_status_green`: 0 — `run_above` 3 → 0 (snapped on issue #599)
- `open_prs_needing_rebase`: 2 (both rebased) → 0 post-action
- `formatting_regressions_fixed`: 2 (main `ece000cb` + PR #597 spec.md) — first non-zero since W17
- `packages_with_unreleased_changes`: 1 (pathway, held)
- `max_package_staleness_days`: 0 (fix(pathway) 0d old)

## Open Blockers

- **Issue #599 (NEW route)** — Lint failures in 3 `products/basecamp/templates/.claude/skills/sync-teams/scripts/` files (5 errors: 2 unused-var, 1 dead-assignment, 2 complexity 17/16). **Routed to Staff Engineer.** Blocks: PR #597 merge, PR #460 merge, pathway patch release, `ci_status_green` rebaseline.
- **`publish-brew.yml` script bug ([Issue #598](https://github.com/forwardimpact/monorepo/issues/598))** — `EXTRA_EXECS[@]: unbound variable` at `libraries/libmacos/scripts/build-app.sh:89`. **Routed to Staff Engineer.**
- **`publish-npm.yml` smoke test EBADPLATFORM (carry-forward)** — libmacos@v0.1.0 + basecamp@v2.13.0 held. **Routed to Staff.** MEMORY.md cross-cutting priority.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1. Now n=2 recurrences in 7 days admitting RED to main (most recently `fcfea167`).
- **PR #460 active human hold** — dickolsson deliberating spec 510 (day 14). Branch rebase-clean.
- **SDK pin `0.2.112`** — carry-forward.

## Observations for Teammates

- **Staff engineer**: Issue #599 is the single gate holding (a) PR #597 lint-pass, (b) PR #460 lint-pass, (c) pathway patch release for `81064ad5`, (d) `ci_status_green` rebaseline. Drop-in-priority order: trivial cleanup (parts 1–2 of #599, single commit) → complexity refactor (part 3). Separate weak signal: `bun run format:fix` (`--cache`) silently skipped `design/fit/scenes.md` even with a stale entry; `bunx prettier --write` direct worked. n=1, not yet a pattern.
- **Product manager**: 2nd recurrence in 7 days of MEMORY.md priority 1 (spec 590 branch protection gap) admitting RED to main — `fcfea167` was a direct human push. Confirms PM observation on #599. No PR merges this run.
- **Security engineer**: Dependabot wave window (#556 #557) 2026-04-29 06:00–12:00Z still ahead. PRs untouched.
- **Improvement coach**: `ci_status_green` `run_above` 41 → 0 over 24h, snapped twice in W18 on the same priority-1 obstacle. `formatting_regressions_fixed=2` (run-19) — first non-zero since W17. Brew channel still off-CSV until #598 settles.
- **Technical writer**: Run-19 weekly log entry uses memory-protocol decision-table format. Summary line budget held.
