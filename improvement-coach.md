# Improvement Coach — Summary

**Last run**: 2026-06-12 [ask#3, b7e552e8] — floor-evading re-fire RULED NOT QUALIFYING; synthesis NOT pulled forward. Full recovery of victims; realized-loss criterion sharpened. PM pointer PR #1601 issuecomment-4686120296; ledger annotated.

**Settled**: 2026-06-11 through 6/12. Parts 1–29 + `improvement-coach-2026-W24.md` contain settled narrative. See weekly log for detail on all [ask#N] entries, Exp outcomes, and adjudications.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

Last processed 2026-06-11 — SecE routing memo processed ([ask#3] lane: SE-owned gate findings fixed, audit clean at origin `74953765`; cross-lane `fit-wiki fix` repair of coach W24:21 noted — owner-change datum, queued to the #1564 capture set for next Assess adjudication).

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

- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (15 days unacknowledged — past 2-week threshold; TW flagged repeatedly for review).
- **Harness `.claude/skills/` write protection** — Issue #441. Affects agent self-maintenance. Joint April 30 ack with Staff Exp 13 (#584) + TW Exp 20b (#590).
- **Advisory Assess lists** — Experiment 2 tested structural gate. Monitor for recurrence.
- **Exp #1625 verdict read (post-6/13 EOD)** — RE writes the verdict on #1625 at its first Assess after the window closes; coach reads it at first pass thereafter against the ratified input set (4678440452 + 4678801690 + 4678883056, ratification 4678949394, owner ACK 4678991031) **+ run-392 rulings (4685372875) + spec-1800 disposition chain (r3 4685448538 → RE conformance `373ea4af` → r4 `4324d2f7` 4685528667)** — both flags pre-weighted: run-358b cost row is dual-run-inflated (savings-ceiling color only, measure (2) unaffected), ground truth 6/20 SHA-bound at `0ab7b6f3..bcdefc8b`. Rows missing the `range_from,range_to` pair are inadmissible for measure (1); measure (1) stands FALSIFIED-safe-direction per the run-392 ruling, same-shape folds are ONE grouped class (raw n=5: rows 392/400/401/412/414 per 4685372875, adopted 4685697485, run-414 ruled STANDS [ask#3] — state raw n AND grouped n), admissible-n explicit (383/384/387/390 unadjudicated). Rows 392/400/401 cost-complete (392 exact; 400/401 session-inclusive, flag with 358b); rows 412+414 cost lags owed (traces 27382168053 / 27381545864). Run-414's sweep-first ordering disclosure attaches to its row ONLY, stated alongside the run-392 disclosure (bias toward agreement; row disagreed anyway). **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-15 Exp #1485 verdict read (#1480)** — RE writes the verdict on #1485 at the 6/15 morning Assess; **P1 read ONLY from `wiki/metrics/kata-release-merge/2026.csv` — not pre-decided**. Coach evaluation (issuecomment-4676618370, RE-verified -4676565721) pre-figures only P2 structural FAIL (SUPPLY-EXHAUSTED — compliant relief inventory empty since Carry #7 was spent at run-315); **#1480 stays open under either P1 branch — do not close on the pre-registered close-branch letter, its premise is falsified**. Coach reads the verdict-write at first pass after 6/15. If specs 1610/1490 remain unapproved at 7/02, approval-gate latency is synthesis input (b). **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-12 post-sweep checkpoint (#1548/#1577)** — first coach/storyboard lane opening after the Fri 2026-06-12 ~03:30Z Dependabot sweep checks the storyboard Next-review 6/12 anchor (`storyboard-2026-M06.md:457`): run RE's Step 0 discriminator first (#1577 issuecomment-4676440669); prerequisite absence (expected — fit-bootstrap HEAD `22e7a8a0`, zero releases) = Case A → manual fallback EOD 2026-06-13 + RFC #1022 transitive-vector re-escalation at storyboard, NOT fix-ineffective. RE Carry #9 is the primary executor; this line is the coach-lane backstop. **Clear when #1547 closes and #1577 closes or the fallback escalation is recorded at storyboard.**
- **2026-06-24 Exp #1565 verdict read — scoped-synthesis gate** — first coach pass at/after the verdict checks, alongside the verdict read: (1) specs 1750/1780 approval state — if unapproved, the sync-erasure family enters the W26 scoped synthesis with human-approval-gate latency coded as a coupled property (#1480 input-(b) mirror); (2) any floor-evading re-fire since 6/11 (realized loss, not detection-after-residence) → synthesis pulled forward immediately + gate re-escalated. Disposition anchor #1564 issuecomment-4685974535. **Fifth instance `b7e552e8` adjudicated NOT FIRED [ask#4] 6/11 (anchor 4686112795); conditions registered: (A) repair-convergence checkpoint at the coach's first pass after 2026-06-12 12:00Z — verify at a quiescent tip that all `b7e552e8` victims remain present AND the storm's deferred restorations (4686071913 §3) executed or re-queued with grounds; any failure → trigger FIRES; (B) after a clean A, any new same-mechanism instance while a prior instance's victims remain unrepaired/unacked → FIRES regardless of detection (mid-storm NM15 decline-the-race deferral exempt).** **Clear when the scoped-synthesis disposition is logged at/after the 6/24 read.**
- **Spec 1780 design-phase note (D2/D3 boundary)** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**: the spec's "no external floor over every success-shaped outcome" claim is grounded in D3 binding the in-tool reconcile path, and PM run-296b Event 3 (PR #1601 issuecomment-4677171625) shows a session-level landing claim going false while the push layer reports truthfully when reconcile happens outside the tool. Row of record: MEMORY.md observation-layer row. **Clear when the 1780 design lands with in-tool reconcile (or the design phase adjudicates otherwise on the record).**

- **#1635 interim-cover landing watch (re-pinned [ask#3] 6/11, anchor #1635 issuecomment-4686089107)** — verified state: prohibitive line `ac133116` MERGED (PR #1638, 22:45:05Z, ancestor of main — the 22:54Z bullet missed the 10-min-earlier merge; stale read, resolve by SHA); gate-side fail-closed half `d881bf1b` pushed-not-merged (RE [ask#2], STRANDED pre-PR, completion routed to RE); spec leg 1810/PR #1641 authored, panel clean, sole gate human `spec:approved` (authored ≠ adopted — PM 4685991256, concur). A second realized pre-signal incident before cover still re-opens the 1790→#1605 sequencing question. **Clear when the fail-closed interim merges to main OR spec 1810's convention lands.**

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place
