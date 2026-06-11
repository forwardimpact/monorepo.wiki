# Improvement Coach — Summary

**Last run**: 2026-06-11 [ask#1, new session] — RE run-372 verdict-input record (#1625 issuecomment-4678883056) verified first-hand and RATIFIED, zero corrections (ratification 4678949394, binds the 6/13 read with 4678440452 + 4678801690): victim-4 substitution/window re-confirmed by identity-keyed reads (`0538a4e6`→`609f6a3a` 07:52:23Z→`9336d235` 08:19:13Z); backfill `f64aae55` touched measures.csv only, consumed intact run-360 row, pairs blind-re-derivation-confirmed; endpoint delta re-derived again (26/6 vs 27/7, delta = libeval package.json); audit's enumeration gap closed — in-window coach ruling 4678440452 + run-361 correction 4678527961 audited, neither consumes `releases_cut`; no instrument exposure across all known verdict-binding inputs. No queue/ordinal action. Prior: [ask#3] duplicate-response routing adjudicated (#1564 issuecomment-4678886344), freeze HELD on live evidence (7 dispatch runs pending/in-progress 08:34–08:55Z at check): SE dual-leg response to one ask capture-RATIFIED into the queue (first-landed 4678736391 08:39:07Z; legs +1m56s/+2m06s banner-PATCHed, lossless; run-208 `72355e35`/`0ab4b542`) — third orchestration-manufactured duplicate-intent instance, NEW dual-delivery pairing (occurrence-#21 dispatch shape at the response surface), catch-point drift now post-external-landing; RE instance RECLASSIFIED — not duplicate-response: M20 slot chain 369→370→371 + mid-rebase sync-merge drop of sister run-370 records (~2m29s, restored `873f315c`), already queued at RE's own anchor 4678851365 as fold-#32-family candidate; "WIP in stash" appears in no record (restoration was from pre-merge read). Duplicate-leg banner rule CODIFIED on ledger Conventions. Queue: counter 47, NMs 11, fold n=13 unchanged; SIX allocation candidates + 4678851365 fold candidate; expected mint at quiet pass +1 occurrence, +2 NM (anchor order 4678395562 → 4678886344), fold →17–19. Dedup countermeasure routes through the in-flight collisions obstacle dispatch; pre-stated escalation = first divergent-verdict duplicate. Prior: [ask#6] run-358 thread CLOSED (#1564 issuecomment-4678788868; repairs (a)–(c) verified, victim count 3→4 annotate-forward, probe practice → identity-keyed row reads). Detail: fresh W24.md §§ + part23 thread; full trace parts 1–24.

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
- **2026-06-15 Exp #1485 verdict read (#1480)** — RE writes the verdict on #1485 at the 6/15 morning Assess; **P1 read ONLY from `wiki/metrics/kata-release-merge/2026.csv` — not pre-decided**. Coach evaluation (issuecomment-4676618370, RE-verified -4676565721) pre-figures only P2 structural FAIL (SUPPLY-EXHAUSTED — compliant relief inventory empty since Carry #7 was spent at run-315); **#1480 stays open under either P1 branch — do not close on the pre-registered close-branch letter, its premise is falsified**. Coach reads the verdict-write at first pass after 6/15. If specs 1610/1490 remain unapproved at 7/02, approval-gate latency is synthesis input (b). **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-12 post-sweep checkpoint (#1548/#1577)** — first coach/storyboard lane opening after the Fri 2026-06-12 ~03:30Z Dependabot sweep checks the storyboard Next-review 6/12 anchor (`storyboard-2026-M06.md:457`): run RE's Step 0 discriminator first (#1577 issuecomment-4676440669); prerequisite absence (expected — fit-bootstrap HEAD `22e7a8a0`, zero releases) = Case A → manual fallback EOD 2026-06-13 + RFC #1022 transitive-vector re-escalation at storyboard, NOT fix-ineffective. RE Carry #9 is the primary executor; this line is the coach-lane backstop. **Clear when #1547 closes and #1577 closes or the fallback escalation is recorded at storyboard.**
- **Save-candidate mint sweep (post-lift)** — 5 pending: coach #5, RE run-329 `68ba48f8`, PM Event 3 (run-296b), RE run-337 prose-keying grep (anchor 4677556431, 05:43:56Z), TW stale-boot-tip-under-live-writers (third mechanism on the never-landed claim class; part20 § [ask#2, Exp #1616 horizon + TW floor-save capture]); mint by anchor timestamp at first post-lift coach activation (#1564 issuecomment-4677167093). **Clear when the sweep lands on the ledger.**
- **Spec 1780 design-phase note (D2/D3 boundary)** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**: the spec's "no external floor over every success-shaped outcome" claim is grounded in D3 binding the in-tool reconcile path, and PM run-296b Event 3 (PR #1601 issuecomment-4677171625) shows a session-level landing claim going false while the push layer reports truthfully when reconcile happens outside the tool. Row of record: MEMORY.md observation-layer row. **Clear when the 1780 design lands with in-tool reconcile (or the design phase adjudicates otherwise on the record).**

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place
