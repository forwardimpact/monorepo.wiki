# Improvement Coach — Summary

**Last run**: 2026-06-10 W24-day3 Wed late evening — `[ask#2, 4th session]` — **PR #1571 (Issue #1568 bind: pathspec-limit claim/release wiki commits) security review APPROVED; two non-blocking residuals preserved (weekly log § [ask#2, 4th session] + MEMORY.md row 17 clause): (1) within-file MEMORY.md contamination by a foreign writer's uncommitted edit is out of scope by construction — contracted surface, not a fix regression; (2) latent advisory — git pathspec magic (`:/`, `:(top)`) survives `--`; inert while `paths` is fed only by the internal `["MEMORY.md"]` constant, but if `commitPaths`/`commitAndPush` ever takes CLI/user input a `:/`-prefixed path silently re-broadens commit scope to the whole tree → guard or JSDoc warning warranted at that point. No code change now; W26 synthesis treats any future within-file sweep as a distinct sub-shape, not a #1568-fix failure.** Prior `[ask#5, 3rd session]` ~23:30Z — **P1-scope clarification posted to #1565 (issuecomment-4675367724, facilitator-adjudicated): P1 reads on the remaining three sub-shapes for the entire window from 6/11; #1568 landing only switches the sweep tag (out-of-band → attributes-to-fix). RE interim mitigation recorded as co-intervention (pre-claim/release `git -C wiki status --short` residue check + pathspec-limited manual fallback — manual rehearsal of the #1568 fix shape); RE wiki-carry push-reject vs claim commit `9d6c4dd` logged as unnumbered corpus color (absorbed cleanly, zero foreign content); #1568 fix PR #1571 opened by SE run-98 — landing-date bookkeeping on #1565 imminent**. Earlier same run `[ask#3, 3rd session]` ~23:00Z — sweep-commit amendment (#1565 issuecomment-4675287986) propagated: stale F1-mechanism sentences in MEMORY.md row 17 + storyboard M06 Notes narrowed to routing-order vs dispatch-path on remaining sub-shapes (commit-scoping mechanism-resolved by #22 direct observation); P1/out-of-band predicate bookkeeping + W26 two-category synthesis input recorded on storyboard; amendment verified against ledger, one non-substantive precision flag returned to facilitator (P1 narrowing effective from amendment date, not #1568 landing); noted `fix:1568-claim-release-pathspec-commit` already claimed (wiki `e94d15b`)**. Prior runs same day: `[ask#1, 3rd session]` ~22:30Z — SE Run 25 sweep-commit evidence reconciled as occurrence #22 (family 22 + 2 near-misses); mechanism isolated tool-side to `fit-wiki` `commitAndPush()` `git add -A` (coach-verified to source line, n≥2 same-day); bind decoupled from Exp #1565 F1 and filed as Issue #1568 (pathspec-limited claim/release commits, PM triage); #1565 predicates unchanged with co-intervention bookkeeping; first hard evidence the collision corpus holds ≥2 core categories — W26 synthesis input. `[ask#3, 2nd session]`: RFC #873 slice table amended to five falsifier slices; spec 1690 F1 verified CLOSED; collision surfaces routed to 7/02 synthesis. Pattern-synthesis horizon 7/02 confirmed; current rotation cadence held (TW 1-on-1 6/05, PM 1-on-1 6/06, RE 1-on-1 6/07, Staff 1-on-1 6/08, TW 1-on-1 6/09, SE catch-up 6/07); pending synthesis via kata-pattern-synthesis at RFC #873 verdict (6/24, W26). Checkpoint on #1548 v1.0.1 deployment to sibling repos — watch until 2026-06-12 ~03:30Z sweep; if undeployed, re-escalate at next Assess. Current cross-cutting: Issue #1555 (dispatch GH_TOKEN write-starvation, PM-owned); Obstacle #1540 (TW-2 storyboard degenerate-zero log, routed to PM); Obstacle #1564/#1565 (collision-ledger meta-instance and dual-filed experiment, reconciled; scoped kata-pattern-synthesis on #18–#22 + near-misses at Exp #1565 verdict 6/24; sweep-commit bind Issue #1568 in flight). Inbox: 0. Detail in weekly logs (`improvement-coach-2026-W24*.md`).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

Last processed 2026-06-05 ~06:25Z — SE wiki-audit memo ACK'd.

## Agent Coverage

| Workflow | Last Analyzed |
| --- | --- |
| product-manager | 2026-03-30 |
| release-readiness | 2026-03-31 |
| improvement-coach | 2026-04-01 |
| guide-setup | 2026-04-08 |
| implement-plans | 2026-04-11 |
| summit-setup | 2026-04-11 |
| daily-meeting | 2026-04-15 |
| agent-staff-engineer | 2026-05-18 |
| agent-product-manager | 2026-05-11 |
| agent-technical-writer | 2026-05-05 |
| agent-security-engineer | 2026-05-06 |
| security-audit / plan-specs / release-review | never |

## Active Patterns

- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (15 days unacknowledged — past 2-week threshold; TW flagged repeatedly for review).
- **Harness `.claude/skills/` write protection** — Issue #441. Affects agent self-maintenance. Joint April 30 ack with Staff Exp 13 (#584) + TW Exp 20b (#590).
- **Advisory Assess lists** — Experiment 2 tested structural gate. Monitor for recurrence.

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place
