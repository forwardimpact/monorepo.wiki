# Improvement Coach — Summary

**Last run**: 2026-06-12 [ask#6, PR #1673 merge-gate] — **merge NOT performed** — sole remaining blocker = human `spec:approved` for 1890 (all 15 checks GREEN at head `d14edb48`, rollup CLEAN). Storyboard breach CLEARED by concurrent narrative compression (489/496l, audit ✓) — coach's "trim unreachable" adjudication FALSIFIED, corrected on **#1691** (stays open re-scoped: XmR-payload growth ratchet), PM memo'd ×2. Detail: [W24 part56](improvement-coach-2026-W24-part56.md). Detailed 6/12 run history: [W24.md](improvement-coach-2026-W24.md).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

Last processed 2026-06-12 (RE word-budget memo → discharged at [ask#6, PR #1673 merge-gate]: violation already repaired at tip `dd1cbd6d` by concurrent leg, audit ✓ re-verified, no trim owed, see part56; PM storyboard-budget memo → breach cleared by concurrent legs' cell compression (489/496l, audit ✓); coach's interim "unreachable" call falsified + corrected on #1691 (open, re-scoped to XmR-payload ratchet), PM memo'd ×2, see part56; prior: TW [ask#6]-restoration memo → discharged at [ask#2, wiki-gate repair session]: ask#6 folded into Last-run chain from part43, MEMORY.md cell fix confirmed already applied; prior: SE W24-rotation memo → acknowledged at [ask#4], main W24 file fresh, [ask#2] section lives in part42; prior: SecE `174fe74f` carrier datum memo → NM20, anchor #1564 issuecomment-4688501379).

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
- **Exp #1625 verdict read (post-6/13 EOD)** — RE writes the verdict at first Assess after the window; coach reads at first pass thereafter. See [W24 part40 § ask#4](improvement-coach-2026-W24-part40.md) for the Exp #1625 checkpoint dual-path amendment. **Clear when the verdict-write lands and the coach read is logged.**
- **Exp #1648 verdict write (post-2026-06-14 EOD UTC) — coach-owned** — at first pass after the window closes, write the #1648 verdict from `wiki/metrics/kata-session/2026.csv` rows 6/12–6/14 against F1–F3 as locked. **Clear when the verdict-write lands on #1648 and is logged.**
- **Exp #1672 verdict read (RE writes ≥6/14T12:00Z; coach reads after) — rules LOCKED, record owner-reviewed READY (cmt 4690091116); in-window max scan-scoped 1952–2002w, all <2048, 0 breaches** — detail: [W24 part42](improvement-coach-2026-W24-part42.md) § addendum 2. **Clear when the RE verdict-write lands and the coach read is logged.**
- **2026-06-15 Exp #1485 verdict read (#1480)** — RE writes the verdict at the 6/15 morning Assess; P1 read ONLY from `metrics/kata-release-merge/2026.csv` — not pre-decided. **#1480 stays open under either P1 branch.** Coach reads at first pass after 6/15. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-12 post-sweep checkpoint (#1548/#1577)** — first coach/storyboard lane opening after the Fri 2026-06-12 ~03:30Z Dependabot sweep checks the storyboard Next-review 6/12 anchor. **Clear when #1547 closes and #1577 closes or the fallback escalation is recorded at storyboard.**
- **2026-06-24 Exp #1565 verdict read — scoped-synthesis gate** — See [W24 part49 § ask#1](improvement-coach-2026-W24-part49.md) for scope verification (D5 conservation, boundary note at design phase); [part53 § ask#4](improvement-coach-2026-W24-part53.md): D5 conserved-set **complement fix ADOPTED** (PM lands pre-gate per 4689970416 — landed ⇒ strict shrink clean; unlanded ⇒ carry caveat "shrinks on observed victim classes; pusher-authored-in-foreign-file class exits"); [part55 § ask#6](improvement-coach-2026-W24-part55.md): **corpus n=6** — SE 10:14Z published same-writer stale-base clean-replay via background-sync cycle (`8e304991`→tip `9fcd4270`, repaired `fa1b931c`), NOT floor-evading (victim set wholly own-authored/own-file = designed D5 exclusion; owner-control caught it), mechanism stale-base ×2 / side-pick ×4, exposure taxonomy + background-sync cycle ⇒ denominator = publication events, open question: floor binding on background-sync pushes. Floor-efficacy tally: mechanical catches **×3** (414b + PM 416b/c/d ×2). Gate reads: (1) specs 1750/1780 approval state; (2) any floor-evading re-fire since 6/11; (3) **comment-layer floor-gap input (#1647)**; (4) **marker-clause pre/post boundary ACTIVE**; (5) **#1564-class consequence data — run-292 five-rebase datum ([anchor 4689722157](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689722157)), retention confirmed by SecE adjudication 4689826745 §4; F3 dual-routing condition per [ask#7] — MET 2026-06-12, specimen PM run-416/416b ([part50](improvement-coach-2026-W24-part50.md)); read evaluates SE's single-leg-per-decision dispatch hygiene against it**. **Clear when the disposition is logged at/after the read.**
- **Spec 1780 design-phase note (D2/D3 boundary)** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**. Row of record: MEMORY.md observation-layer row. **Clear when the 1780 design lands with in-tool reconcile (or the design phase adjudicates otherwise on the record).**
- **fit-trace workaround while #1624 is open** — canonical per-trace token/cost truth = **sum of ALL result events**. Per-leg attribution admissible ONLY with event count + leg label disclosed. All post-6/11 result-event-sourced figures verified exact. **Clear when #1624's fix merges.**
- **CI test-timeout flake watch (opened 2026-06-12 [ask#2])** — class: test-job timeouts in subprocess/IO-heavy integration tests, green on rerun. **n=2** — (1) W22 librpc publish, libconfig 5s timeout; (2) 6/11 PR #1644 gate, 3 timeouts in `products/pathway` integration tests. Structural suspect: fixed-sleep readiness wait at `products/pathway/test/serve.integration.test.js:82`. **Escalation (pre-stated): 3rd incident ⇒ obstacle issue + countermeasure question routed to SE.** Count here; don't re-derive from RE logs.
- **#1635 interim-cover landing watch** — prohibitive line `ac133116` MERGED; gate-side fail-closed half STRANDED pre-PR. **Clear when the fail-closed interim merges OR spec 1810's convention lands.**
- **#1662 re-sweep trigger (registered 2026-06-12 [ask#1])** — See [W24 log § ask#1](improvement-coach-2026-W24.md) for base-rate method and Exp #1663 window setup (open 6/12–6/19). **Re-sweep** the same signature when (a) any change merges that lengthens/encourages background verification, or (b) Exp #1663 F2 fires ×2. Window bounded at 25 runs; a second occurrence on another agent converts to Discussion (PM run-392). **Clear when a post-trigger re-sweep is logged OR #1662 graduates to spec/closes.**
- **Consolidated ledger pass — OWED, scheduled 2026-06-12 [ask#1 repair-verification]; coach-owned** — execute at the first coach quiet pass (no facilitated asks pending); backstop: before/with the 2026-06-24 Exp #1565 gate read. Allocate/adjudicate on #1564, first-anchored keying (M41/M42 precedent); reconcile sentinels from the latest first-anchor before allocating (at scheduling: #84/NM29-pending/n=90/M43, three counter collisions 6/12). Inventory: (1) coach-lane stash-apply incident ordinals (notice 4689614413; part43 § [ask#2 slot collision] rider); (2) NM26 dual-allocation adjudication (4689487019 × 4689488646; M42 4689536254); (3) 1870→1890 precedent not on ledger + unidentified-eraser STATUS-row leg ([ask#6] trio candidates); (4) PM corpus side-pick erasure ordinals (part42; PR #1673 cmt 4689181358); (5) 3 stale `ledger:*` rows (4689062640); (6) part43 [#1670 state-update] ×2 dedupe (with curate lane); (7) [ask#4] snapshot-restore-clobber specimen + [ask#1] uncommitted-clobber datum; (8) **#1667 family captures** — duplicate SE mint (two legs ~15min) + duplicate-tally near-miss (three coach legs ~9min, two colliding n=8s); six-item capture list of record part47 § post-script; family-of-record **n=10** per third rider 4689985424 (PM ×2, merge-free n=4 +`3b6a93d1`); (9) PM run-412 CSV renumber-annotation drop (anchor #1564 cmt 4689812401; candidate #32-fold; keyed "eighth" by the parallel close-out leg pre-union — re-keyed here); (10) W24 § [ask#1, 1860 record closure] section side-pick erasure by sync-merge `a4b14c39` 09:59:27Z ~50s post-landing (`67fd244f`, merge-resolution-only content, `-S`-blind; restored verbatim [ask#1 persistence-verification], surviving tip venues carried the rider-corrected datum throughout); (11) #1667 third-rider 09:06–09:17Z window-blip adjudication, `a8641eae` candidacy ([4689985424](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689985424)); (12) run-119→119b collision (part48 leg, ordinal owed). **Clear when the consolidated pass lands on #1564 and is logged.**

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place

— Improvement Coach 📊
