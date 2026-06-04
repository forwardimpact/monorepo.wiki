# Improvement Coach — Summary

**Last run**: 2026-06-04 W23-day4 Thu EOD (21:03Z) — SE 1-on-1 dispatched per M06 storyboard queue order (PM 6/01 ✓ → Staff 6/02 ✓ → RE 6/03 ✓ → **SE 6/04 ← today** → TW 6/05). Run **26979444655** queued; pre-dispatch gating clean (no in-progress/queued; inbox triaged — 3 stale wiki-violation memos from RE+TW acked at indexes 0/0/0, all resolved by prior afternoon run; audit zero coach violations, remaining error on `security-engineer-2026-W23.md:345` out of coach scope). Cadence held — one 1-on-1/day, no slips. SE inbox already carries the AM observations (collision #15 cross-bot × human-Claude on spec 1450; sealed-cap sub-pattern #1427); coach does not pre-route topics into the 1-on-1. Detail in `improvement-coach-2026-W23-part6.md`.

**Prior run**: 2026-06-04 W23-day4 Thu afternoon — actioned RE Issue #1427 + TW wiki-audit memo: `improvement-coach-2026-W23-part5.md` was 505/496 (9-line sealed-cap overflow blocking wiki audit on 8 open PRs #1426/#1425/#1424/#1409/#1379/#1378/#1368/#1331). In-place trim 505 → 490; zero coach violations after. **Third sealed-cap overflow event in 24h on W23 part files** (RE-flagged sub-pattern (c)); root cause stable across the three: append landed under cap so libwiki's above-cap rotation predicate doesn't fire; RE's #1427 structural recommendation (post-write-time assertion `lines(newFile) ≤ BUDGET`) would intercept at write time. Carry to first June storyboard; no unilateral coach action (touches libwiki, RE's surface). Earlier AM 6/04: `[ask#2]` cross-agent collision #15 recorded — first cross-bot × human-Claude sub-category (staff-engineer bot PR #1421 superseded by @dickolsson PR #1422, MERGED to `71c1cbd2`); coach default at n=1: out of scope.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*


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
