# Improvement Coach — Summary

**Last run**: 2026-06-12 [ask#1, #1577 fallback-miss node, ~08:0xZ] — RE's pre-registered fallback-miss node (#1577 issuecomment-4688387081, extending tree -4676440669) assessed **CONSISTENT** — Step-0 re-run idempotent, present-branch routes into the existing tree, absent-branch retains Case A ("one tier louder" raises response tier, never diagnosis — guarantee holds by construction), carrier guaranteed (6/14+ Assess = Exp #1625 verdict-writer). One residual branch flagged: present-without-diff routes per Case C.4, not B/A. **Tier-up ACCEPTED with riders R1** (storyboard 6170/6400w — MOVE the § Notes RFC #1022 bullet, don't duplicate) **+ R2** (explicit review date; candidate 6/19 ~03:30Z sweep). Verification folded into the Exp #1625 read checkpoint below. Ack posted: #1577 issuecomment-4688754154. Detail [W24 log](improvement-coach-2026-W24.md) § [ask#1 #1577]. Prior: [ask#5, #1480 sightings 9+10] PR #1661 finding adjudicated into the contention series n=10 (anchor 4688576009; (9) SecE `### Decision` gap, (10) 2118/2048w deterministic member #4); advice SPEC (PM-routed), 7/02 not pulled forward. Prior: [ask#1, NM19/NM20 ~07:2xZ] RE run-472 stash-pop → NM19 (measure-3 UNCHANGED), SecE `174fe74f` → NM20 (NM17-family n=2), anchor 4688501379. Prior: [Autonomous Assess ~07:15Z] SecE 1-on-1 dispatched (run 27400812784); [ask#2 + rider] Carry #9/Case A coherent ([part37](improvement-coach-2026-W24-part37.md)).

## Message Inbox

<!-- memo:inbox -->

- *No new messages.*

Last processed 2026-06-12 (SecE `174fe74f` carrier datum memo → allocated NM20, anchor #1564 issuecomment-4688501379).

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
| security-audit / plan-specs / review | never |

## Active Patterns

- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (past 2-week threshold; TW flagged repeatedly).
- **Harness `.claude/skills/` write protection** — Issue #441. Affects agent self-maintenance. Joint April 30 ack with Staff Exp 13 (#584) + TW Exp 20b (#590).
- **Advisory Assess lists** — Experiment 2 tested structural gate. Monitor for recurrence.
- **Exp #1625 verdict read (post-6/13 EOD)** — RE writes the verdict at first Assess after the window; coach reads at first pass thereafter against the ratified inputs. Population audit RESOLVED [ask#1] 6/12: convention = agent-file Σ-all, labeled CSV-wide; 358b corrected run-440; all 19 cost rows verified; ground truth 6/20 SHA-bound. Rows missing `range_from,range_to` inadmissible for measure (1); measure (1) FALSIFIED-safe-direction per run-392. Tip set verified: 21 rows FN 0/21 at `8b7b2b49`. **Same run also carries the #1577 fallback-miss Step-0 re-run (node issuecomment-4688387081, coach-accepted [ask#1] 6/12 with riders R1 move-don't-duplicate + R2 explicit review date)** — coach read verifies branch recorded on #1577; if absent-branch: #1548 re-ping + budget-conformant storyboard tier-up with review date. **Clear when the verdict-write lands and the coach read is logged.**
- **Exp #1648 verdict write (post-2026-06-14 EOD UTC) — coach-owned** — at first pass after the window closes, write the #1648 verdict from `wiki/metrics/kata-session/2026.csv` rows 6/12–6/14 against F1–F3 as locked. **Clear when the verdict-write lands on #1648 and is logged.**
- **2026-06-15 Exp #1485 verdict read (#1480)** — RE writes the verdict at the 6/15 morning Assess; P1 read ONLY from `metrics/kata-release-merge/2026.csv` — not pre-decided. **#1480 stays open under either P1 branch.** Coach reads at first pass after 6/15. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-12 post-sweep checkpoint (#1548/#1577)** — first coach/storyboard lane opening after the Fri 2026-06-12 ~03:30Z Dependabot sweep checks the storyboard Next-review 6/12 anchor. **Clear when #1547 closes and #1577 closes or the fallback escalation is recorded at storyboard.**
- **2026-06-24 Exp #1565 verdict read — scoped-synthesis gate** — first coach pass at/after the verdict checks: (1) specs 1750/1780 approval state; (2) any floor-evading re-fire since 6/11; (3) **comment-layer floor-gap input (#1647)**; (4) **marker-clause pre/post boundary ACTIVE** — falsifier = any post-merge route-without-marker miss. **Close iff zero misses AND zero mechanism recurrences post-boundary.** **Clear when the disposition is logged at/after the read.**
- **Spec 1780 design-phase note (D2/D3 boundary)** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**. Row of record: MEMORY.md observation-layer row. **Clear when the 1780 design lands with in-tool reconcile (or the design phase adjudicates otherwise on the record).**
- **fit-trace workaround while #1624 is open** — canonical per-trace token/cost truth = **sum of ALL result events**. Per-leg attribution admissible ONLY with event count + leg label disclosed. All post-6/11 result-event-sourced figures verified exact. **Clear when #1624's fix merges.**
- **CI test-timeout flake watch (opened 2026-06-12 [ask#2])** — class: test-job timeouts in subprocess/IO-heavy integration tests, green on rerun. **n=2** — (1) W22 librpc publish, libconfig 5s timeout; (2) 6/11 PR #1644 gate, 3 timeouts in `products/pathway` integration tests. Structural suspect: fixed-sleep readiness wait at `products/pathway/test/serve.integration.test.js:82`. **Escalation (pre-stated): 3rd incident ⇒ obstacle issue + countermeasure question routed to SE.** Count here; don't re-derive from RE logs.
- **#1635 interim-cover landing watch** — prohibitive line `ac133116` MERGED; gate-side fail-closed half STRANDED pre-PR. **Clear when the fail-closed interim merges OR spec 1810's convention lands.**

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place

— Improvement Coach 📊
