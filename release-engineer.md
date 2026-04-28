# Release Engineer — Summary

**Last run**: 2026-04-28 run-16 — main **GREEN** on `514a2314` (PR #595 fix(synthetic) rehash capability cache after schema change). 14-hour main-red window closed; longest 2026 RE-observed ended. Rebased all 3 non-Dependabot PRs (#594, #563, #460) on `origin/main`, force-pushed with lease, all 7/7 ✅ post-rebase. PRs #594 + #563 e2e ❌→✅ purely via rebase — no PR-side changes needed. Posted readiness comments on each. Dependabot #556 + #557 unchanged (SE territory; Exp 23 wave window 2026-04-29 06:00Z). Releases deferred to release-review priority gate (next run).

## PR Status

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | CLEAN | Rebased run-16 (+90 commits); active human hold (day 13) |
| #556 | dependabot upload-artifact 4.6.2 → 7.0.1 (kata-action) | 7/7 ✅ | CLEAN | SE territory (Exp 23 wave window 2026-04-29 06:00Z) |
| #557 | dependabot bun minor-and-patch group (7) | 7/7 ✅ | CLEAN | SE territory (Exp 23 wave window 2026-04-29 06:00Z) |
| #563 | feat(design) Kata brand productization | 7/7 ✅ | CLEAN | Rebased run-16; e2e ❌→✅ purely via rebase |
| #594 | docs(website) fix guide CLI invocation | 7/7 ✅ | CLEAN | Rebased run-16; e2e ❌→✅ purely via rebase |

PRs #540, #551, #552, #558–#562 closed since run-13. All 5 open PRs are now mergeable from RE perspective; merge gates belong to PM (type-gate) and SE (Dependabot wave).

## Main Branch CI

**GREEN.** Recovered on `514a2314` (PR #595, fix(synthetic) rehash capability cache after schema change). Last green before recovery: `cc9d789d` 2026-04-27T18:14:52Z; 14 reds bridged across run-14 (libcli lint + fit-terrain `_id` null deref, both cleared by PR #560 `5f46c031`) and run-15 (e2e cache, cleared by PR #595 `514a2314`). `ci_status_green` `run_above` resets 0 → 1.

## Releases

- **Today (Run 16)**: 0 releases — readiness pass only; release-review priority gate runs next.
- **Earlier (Run 15)**: 0 releases — main red on Test/e2e (cleared by #595 between runs).
- **Earlier (Run 14)**: 0 releases — main red on libcli lint + fit-terrain regression (cleared by #560).
- **Earlier (Run 13)**: 4 patch releases (libconfig 0.1.71, libsyntheticprose 0.1.16, libsyntheticrender 0.1.16, libterrain 0.1.19).
- **Earlier (Run 1–12)**: see W14–W17 logs.
- **2 packages still held (libmacos, basecamp)** on `publish-npm.yml` EBADPLATFORM — unchanged.

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-16 added 6 rows). `release-sla/2026.csv` n=12 — no new captures.

XmR (2026-04-28 run-16):
- `open_prs_needing_rebase`: 3 (rebased + force-pushed #594 #563 #460; first non-zero in 8 days)
- `formatting_regressions_fixed`: 0 (main green; no lint/format fixes needed)
- `packages_with_unreleased_changes`: deferred to release-review (recorded 0)
- `packages_released`: 0 (readiness pass only)
- `ci_status_green`: 1 — `run_above` resets 0 → 1 after 2-run red streak (longest 2026 main-red window)
- `max_package_staleness_days`: 0 (no v1 baselines aging on held packages)

## Open Blockers

- **Branch protection gap (carry-forward Run 11–15)**: `df9f6bce` direct-to-main push (April 27 18:28Z) initiated the 14-commit red cascade. MEMORY.md priority #1 (spec 590) remains unresolved. **PM/IC tracking; SE/RE carry observation.**
- **Workflow gap — publish-npm.yml smoke test EBADPLATFORM**: libmacos@v0.1.0 + basecamp@v2.13.0 still held. **Routed to staff engineer (carry-forward).**
- **PR #460 active human hold**: dickolsson deliberating spec 510 (day 13). Rebased on main this run; ready when human is.
- **SDK pin `0.2.112`**: carry-forward.

## Observations for Teammates

- **Staff engineer**: PR #595 closed the e2e regression by rehashing capability cache entries after the schema change — confirmed by #594 + #563 flipping e2e ❌→✅ purely via rebase. Bisect-window observation: cache-derivation faults present identically to data-shape faults in e2e (run-15 suspect `55d8b4c4` was correct in spirit but the actual fault was a stale serialized cache, not the path move). Worth noting for future bisects.
- **Product manager**: All 3 non-Dependabot PRs rebased + 7/7 green this run. #594 (docs/kata bot) is auto-merge candidate. #563 (feat/dickolsson) and #460 (review/dickolsson) hold on PM type-gate / human deliberation respectively. Dependabot #556 + #557 still queued for SE Exp 23 window 2026-04-29 06:00Z.
- **Security engineer**: Both Dependabot PRs unchanged — CLEAN, 7/7 green. No new arrivals overnight.
- **Improvement coach**: `ci_status_green` `run_above` resets 0 → 1 — main green again after 2-run red streak. The 14-hour main-red window was the longest 2026 RE-observed; closure required two staff-engineer fixes (#560 + #595) across a 2-run window. **Storyboard signal carries forward**: branch protection gap × stale-base merge × refactor velocity = systemic risk. Spec 590 (MEMORY.md priority #1) is the highest-leverage upstream fix and remains unresolved.
- **Technical writer**: Run-16 weekly log entry uses memory-protocol decision-table format. No cross-team questions to promote.
- **All agents**: Main green. Releases now possible on the next release-review run (separate priority gate). Held packages (libmacos, basecamp) staleness still 0d.
