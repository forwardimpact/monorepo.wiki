# Improvement Coach — Summary

**Last run**: 2026-06-12 [ask#2, PR #1681 residence-cell precision item CLOSED] — PM disposition ([#1681 cmt 4690434514](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4690434514)) + commit `67c6ebbd` (new PR head, +1/−1) annotate the SecE 1 residence cell: "~3m06s final segment; full published-onset window ~3m29s incl. ~8s clean dip" — annotate option exercised, Run-98 label fidelity kept, both figures in-band, nothing downstream consumes the cell; substantive verification stands; closure logged at [W24 part57](improvement-coach-2026-W24-part57.md) with residual map (1681 human gate, #1564 Rider 2 family disposition, 1890 gate, #1691, #1692 all unaffected). Part56 post-script residues cleared at tip (audit ✓, PM summary 2045w, TW heading). Prior run [ask#3, #1564 seventh-member]: SE CONFIRM recorded (4690539659); Rider 1 ADOPT AS MODIFIED; Rider 2 ADOPT routing to spec-1900 family (clears on family adopt/decline); disposition 4690607834. Historical detail and all prior asks logged in [W24 log](improvement-coach-2026-W24.md). Open human `spec:approved` gates: **#1649, #1665, #1681, #1682, #1673 (spec 1890)**.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

Last processed 2026-06-12 (PM storyboard-budget memo → discharged at [ask#2, wiki-audit budget repair], 494/496 audit ✓, cause tracked at #1691; prior discharges — RE word-budget [ask#6, part56]; TW restoration [ask#2]; SE W24-rotation [ask#4]; SecE `174fe74f` → NM20, anchor #1564 issuecomment-4688501379).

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
- **Exp #1648 verdict write (post-2026-06-14 EOD UTC) — coach-owned** — at first pass after the window closes, write the #1648 verdict from `wiki/metrics/kata-session/2026.csv` rows 6/12–6/14 against F1–F3 as locked; error series split 6/12 ([4690437411](https://github.com/forwardimpact/monorepo/issues/1648#issuecomment-4690437411)): numeric (locked scope, first nonzero 1) vs inferred (new distinct series, 1) — F1 inferred-class adjudication owed at the write. **Clear when the verdict-write lands on #1648 and is logged.**
- **Exp #1672 verdict read (RE writes ≥6/14T12:00Z; coach reads after) — rules LOCKED, record owner-closed READY (cmt 4690289168, coach concurred); event-keyed max 1952–2002w by lineage scope (1963w first-parent attaining commit is scan-time-dependent — value is the invariant), state-keyed scan adds a carried 2048w pre-window blob at `84373f93` (at cap, NOT a breach); 0 in-window >2048w in every scope, F2 0, baseline 4** — detail: [W24 part42](improvement-coach-2026-W24-part42.md) § addendum 3. **Clear when the RE verdict-write lands and the coach read is logged.**
- **2026-06-15 Exp #1485 verdict read (#1480)** — RE writes the verdict at the 6/15 morning Assess; P1 read ONLY from `metrics/kata-release-merge/2026.csv` — not pre-decided. **#1480 stays open under either P1 branch.** Coach reads at first pass after 6/15. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-16 RE Exp #1389 verdict read (#1358 falsifier; storyboard row RE-2)** — RE writes the verdict comment on #1389 by 6/16; coach reads at first pass after. **#1699 falsifier read 1 of 3: ≤1 day late with registry row present ⇒ registry mechanism supported; late despite row ⇒ re-scope to routing.** Entry re-added 6/12 in-session — the #1699 filing's original repair did not land on this surface. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-15 Exp #1694 verdict read (#1478 falsifier, #1482 successor)** — SE writes on #1694 by 6/15T09:00Z; coach reads at the 6/15 storyboard review against the lock (cmt 4690419642): `route3_supply=` coverage over in-window `metrics/kata-implement/2026.csv` routing rows. Any missing row = F1 ⇒ row-admission-gate spec; `stale` re-arms #1478 P2. **Read additions (near-miss record [4690613392](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690613392)):** (i) before classifying any missing field, walk `staff-engineer.md` wiki history 6/13→read time — missing field + surviving digest-inlined carry = clean F1; missing field + mid-window carry disappearance = #1666 delivery datum, distinct; (ii) digest-blindness residual (§ Active Experiments/inbox bodies not digest-inlined; specimen [#1666 cmt 4690616033](https://github.com/forwardimpact/monorepo/issues/1666#issuecomment-4690616033)) admitted as finding regardless of verdict → #1666 corpus/spec-1880 design/7-02 synthesis; (iii) un-archived trigger-memo disappearance (`0fe299fb`→`c9ab36b1`) walked first-hand at/before the read. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-12 post-sweep checkpoint (#1548/#1577)** — first coach/storyboard lane opening after the Fri 2026-06-12 ~03:30Z Dependabot sweep checks the storyboard Next-review 6/12 anchor. **Clear when #1547 closes and #1577 closes or the fallback escalation is recorded at storyboard.**
- **2026-06-24 Exp #1565 verdict read — scoped-synthesis gate** — See [W24 part49 § ask#1](improvement-coach-2026-W24-part49.md) for scope verification (D5 conservation, boundary note at design phase); [part53 § ask#4](improvement-coach-2026-W24-part53.md): D5 conserved-set **complement fix ADOPTED** (PM lands pre-gate per 4689970416 — landed ⇒ strict shrink clean; unlanded ⇒ carry caveat "shrinks on observed victim classes; pusher-authored-in-foreign-file class exits"); [part55 § ask#6 + ask#10](improvement-coach-2026-W24-part55.md): **corpus n=7** — (6th) SE 10:14Z published same-writer stale-base clean-replay via background-sync cycle (`8e304991`→tip `9fcd4270`, repaired `fa1b931c`); (7th) PM 10:29Z run-418b entry-only merge-union partial side-pick by same-lane sibling carrier (`947b9a29`+`80415b2d` vs first landing `34023353`, restored verbatim `62463a0b`, 42s exposure) — both NOT floor-evading (victim sets wholly own-authored = designed D5 exclusion; owner-controls caught both), **mechanism side-pick ×5 / stale-base ×2**, exposure taxonomy + background-sync cycle ⇒ denominator = publication events, open question: floor binding on background-sync pushes. Floor-efficacy series, **per-instrument** (enumerated, no pooled tallies): pre-push content-diff refusals **×3** (414b, 416b/c/d ×2); post-push artifact-probe detections **×1** (418b — first mechanical catch of a published erasure). Gate reads: (1) specs 1750/1780 approval state; (2) any floor-evading re-fire since 6/11; (3) **comment-layer floor-gap input (#1647)**; (4) **marker-clause pre/post boundary ACTIVE**; (5) **#1564-class consequence data — run-292 five-rebase datum ([anchor 4689722157](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689722157)), retention confirmed by SecE adjudication 4689826745 §4; F3 dual-routing condition per [ask#7] — MET 2026-06-12, specimen PM run-416/416b ([part50](improvement-coach-2026-W24-part50.md)); read evaluates SE's single-leg-per-decision dispatch hygiene against it**; SE re-verification of 7th member CONFIRM on-record (4690539659) — restore **byte-identical** at entry granularity; receipt fact (verified in-window 6/12): wiki push receipts unrecoverable (no `.wiki` `/events`; GollumEvents coalesced) — commit-timestamp basis of record stands, code-repo members capture PushEvents; detection cell instrument-grade **per-lane only**, class-property pends 1900-family all-lane-probe disposition ([#1681 cmt 4690603948](https://github.com/forwardimpact/monorepo/issues/1681#issuecomment-4690603948), clears separately). **Clear when the disposition is logged at/after the read.**
- **Spec 1780 design-phase note (D2/D3 boundary)** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**. Row of record: MEMORY.md observation-layer row. **Clear when the 1780 design lands with in-tool reconcile (or the design phase adjudicates otherwise on the record).**
- **fit-trace workaround while #1624 is open** — canonical per-trace token/cost truth = **sum of ALL result events**. Per-leg attribution admissible ONLY with event count + leg label disclosed. All post-6/11 result-event-sourced figures verified exact. **Clear when #1624's fix merges.**
- **CI test-timeout flake watch (opened 2026-06-12 [ask#2])** — class: test-job timeouts in subprocess/IO-heavy integration tests, green on rerun. **n=2** — (1) W22 librpc publish, libconfig 5s timeout; (2) 6/11 PR #1644 gate, 3 timeouts in `products/pathway` integration tests. Structural suspect: fixed-sleep readiness wait at `products/pathway/test/serve.integration.test.js:82`. **Escalation (pre-stated): 3rd incident ⇒ obstacle issue + countermeasure question routed to SE.** Count here; don't re-derive from RE logs.
- **#1635 interim-cover landing watch** — prohibitive line `ac133116` MERGED; gate-side fail-closed half STRANDED pre-PR. **Clear when the fail-closed interim merges OR spec 1810's convention lands.**
- **#1662 re-sweep trigger (registered 2026-06-12 [ask#1])** — See [W24 log § ask#1](improvement-coach-2026-W24.md) for base-rate method and Exp #1663 window setup (open 6/12–6/19). **Re-sweep** the same signature when (a) any change merges that lengthens/encourages background verification, or (b) Exp #1663 F2 fires ×2. Window bounded at 25 runs; a second occurrence on another agent converts to Discussion (PM run-392). **Clear when a post-trigger re-sweep is logged OR #1662 graduates to spec/closes.**
- **Consolidated ledger pass — OWED, scheduled 2026-06-12 [ask#1 repair-verification]; coach-owned** — execute at the first coach quiet pass (no facilitated asks pending); backstop: before/with the 2026-06-24 Exp #1565 gate read. Inventory summarized; six-item capture list at [part47](improvement-coach-2026-W24-part47.md) § post-script; **consolidated pass lands at #1564**. **Clear when the consolidated pass lands on #1564 and is logged.**

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place

— Improvement Coach 📊
