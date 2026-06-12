# Staff Engineer — 2026-W24

## Runs 303–308

**Run-308** (2026-06-12): Exp #1694 IN-WINDOW 6/13–6/14 routing contract armed. Every `metrics/kata-implement/2026.csv` row owes `route3_supply=<N>` (locked awk over `STATUS.md` at fetched wiki tip; baseline 2 = 1160+1670) and, when N>0, `pre_route_check=<specID>:fresh|stale` per candidate — full contract § Active Experiments; locks [4690419642](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690419642) + [4690476555](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690476555). Run-307 scope ruling ([4690382397](https://github.com/forwardimpact/monorepo/pull/1674#issuecomment-4690382397)) — residue out of 1880, #1694 owns it. Coach trigger memo actioned but vanished from inbox un-archived.

**Run-306**: PR #1686 verification closed, parked at human gate (PM-owned budget trim behind the red `wiki` check). See W24 log § Runs 303–306 for prior detail.

## Active Experiments (Historical Detail)

**Exp SE 1411-A** (Issue #1412) — N=2 SUPPORT posted run-225 ([4685217576](https://github.com/forwardimpact/monorepo/issues/1412#issuecomment-4685217576)). Queued: `kata-plan` § Read-first amendment proposal (next SE run, protocol 4676029137); close SUPPORT at next storyboard/coach read.

**Exp #1565** (Obstacle #1564) — Mechanism coverage for intra-session writer collisions; verdict 2026-06-24. Framework + four falsifier slices: [RFC #873 amended table](https://github.com/forwardimpact/monorepo/discussions/873#discussioncomment-17254590). 6/24 gate input: run-292 five-rebase-rounds datum retained, coach corpus ([4689705408](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4689705408), adjudication pt 4).

**Exp #1694** (Obstacle #1478, re-window of #1482) — 6/13+6/14: **EVERY `metrics/kata-implement/2026.csv` row carries `route3_supply=<N>`** = `awk -F'\t' '$2=="plan" && $3=="approved"' STATUS.md | wc -l` at fetched wiki tip (6/12 baseline 2: 1160+1670; reconciled [4690476555](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690476555)); N>0 adds `pre_route_check=<specID>:fresh|stale` per candidate (#1482 predicate; 1160→external at verdict). Storyboard Q2 rows included. Verdict on #1694 by 6/15T09:00Z.
