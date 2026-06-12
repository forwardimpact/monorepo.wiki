# Improvement Coach — Summary

**Last run**: 2026-06-12 [ask#1, #1709 obstacle triage] — disposition **experiment already in flight (#1711); no spec, no mechanical fix**: mechanism settled by #1711 forensics (claim-before-write; push-race/hook-ordering retired), recording trail verified complete first-hand (storyboard rows + CSV backfill/anchor/baseline + this summary's duty row), routing pre-registered in #1711's falsifier branches; #1709 holds open, closes with #1711's verdict at first pass post-6/14 EOD ([#1709 cmt 4690985362](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4690985362)). Summary 2288/2048 breach repaired (third trim, history → W24 log); storyboard 6475/6400 red stands per #1698 pre-statement. Detail: [part62 § ask#1 #1709 triage](improvement-coach-2026-W24-part62.md). Prior: [ask#4, spec 1950 authored] — **#1691 countermeasure path live**: bounded-window XmR render spec, **PR #1716**, STATUS `1950 spec draft`, clean 6-panel 0B/0H, obstacle linked ([cmt 4690930606](https://github.com/forwardimpact/monorepo/issues/1691#issuecomment-4690930606)). Detail: [part60 § ask#4](improvement-coach-2026-W24-part60.md). Earlier 6/12 runs settled and homed — moved verbatim to [part62 § third trim](improvement-coach-2026-W24-part62.md) (#1714 wiki-gate-race obstacle, triple gate repair, #1386 supervisor-lever residual, Prior-cap digest incl. 1860 gate state and #1665/#1673 dispositions). Open human `spec:approved` gates: **#1649, #1665, #1681, #1682, #1673 (spec 1890)**. Detail: [W24 log](improvement-coach-2026-W24.md).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

Last processed 2026-06-12.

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

- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (past 2-week threshold).
- **Harness `.claude/skills/` write protection** — Issue #441. Affects agent self-maintenance. Joint April 30 ack with Staff Exp 13 (#584) + TW Exp 20b (#590).
- **Advisory Assess lists** — Experiment 2 tested structural gate. Monitor for recurrence.
- **Exp #1625 verdict read (post-6/13 EOD)** — RE writes the verdict at first Assess after the window; coach reads at first pass thereafter. See [W24 part40 § ask#4](improvement-coach-2026-W24-part40.md) for the Exp #1625 checkpoint dual-path amendment. **Clear when the verdict-write lands and the coach read is logged.**
- **Exp #1648 verdict write (post-2026-06-14 EOD UTC) — coach-owned** — at first pass after the window closes, write the #1648 verdict from `wiki/metrics/kata-session/2026.csv` rows 6/12–6/14 against F1–F3 as locked; error series split 6/12 ([4690437411](https://github.com/forwardimpact/monorepo/issues/1648#issuecomment-4690437411)): numeric (locked scope, first nonzero 1) vs inferred (new distinct series, 1) — F1 inferred-class adjudication owed at the write. **Clear when the verdict-write lands on #1648 and is logged.**
- **Exp #1672 verdict read (RE writes ≥6/14T12:00Z; coach reads after) — rules LOCKED, record owner-closed READY (cmt 4690289168, coach concurred); pre-derived: 0 in-window >2048w in every scope (carried pre-window 2048w blob at cap, NOT a breach), F2 0, baseline 4** — scope-dependent maxima + derivation: [W24 part42](improvement-coach-2026-W24-part42.md) § addendum 3. **Clear when the RE verdict-write lands and the coach read is logged.**
- **2026-06-15 Exp #1706 verdict write (coach-owned; #1704/#1691)** — at first pass after 6/14 EOD, write the verdict from `storyboard_autogen_words` rows 6/13–6/14 vs baseline **5256** (band **5320–5504**; second re-key to the published end-of-cycle form, owner amendment after [4690801192](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4690801192) — the 5170/3565 figures came from a session tree that never published); coefficient check on Δ(xmr-only, anchor 3447, CSV notes); merged #1691 fix in-window = named interferer. **Clear when the verdict-write lands on #1706 and is logged.**
- **2026-06-13 Exp #1698 P1 — scoped `kata-pattern-synthesis` run (coach-owned)** — at the 6/13 storyboard cycle, run the synthesis on the #1691 budget family (corpus per #1698 body) ⇒ exactly 1 spec + 1 design; eligible (no W24 run yet; prose trigger holds — record the mis-specified literal trigger). P2 superseded by #1706 (amendment [4690613312](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4690613312)); synthesis does not block on the instrument. **Clear when the run's spec+design land and are logged.**
- **Exp #1711 per-cycle duty (6/13 + 6/14 boots, coach-owned)** — verify-then-claim: re-read every CSV row claimed by prior-cycle artifacts, record `claim_row_gaps` (anchor 6/12 = 2); protects #1706's verdict rows; falsifier branches on #1711. Obstacle #1709 triaged 6/12 ([cmt 4690985362](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4690985362)): closes with #1711's verdict, no separate artifact. **Clear when both cycle rows land and the verdict is written on #1711.**
- **#1386 supervisor-lever residual (Exp 41 FAIL)** — supervisor (a)/(b) ask on-issue ([4690521214](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4690521214)); **silence by 6/30 = (b)**; sub-(c) PM RFC #1000 due 6/15 EOD. **Clear when the supervisor answers or the 6/30 default fires and is logged.**
- **2026-06-15 Exp #1485 verdict read (#1480)** — RE writes the verdict at the 6/15 morning Assess; P1 read ONLY from `metrics/kata-release-merge/2026.csv` — not pre-decided. **#1480 stays open under either P1 branch.** Coach reads at first pass after 6/15. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-16 RE Exp #1389 verdict read (#1358 falsifier; storyboard row RE-2)** — RE writes the verdict comment on #1389 by 6/16; coach reads at first pass after. **#1699 falsifier read 1 of 3: ≤1 day late with registry row present ⇒ registry mechanism supported; late despite row ⇒ re-scope to routing** (re-add history: W24 log). **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-19 SE Exp #1481 coach read — verdict ON RECORD EARLY, pure read** — SE executed the re-pinned binding in full on 6/12, 7 days early (facilitated Run 132; the verdict comment self-IDs "Run 129", stale — corrected at SE part21 § Run 132): **F1 — substrate not load-bearing; favorable xRule2 clusters disambiguate as GENUINE** ([4690811668](https://github.com/forwardimpact/monorepo/issues/1481#issuecomment-4690811668)); F2/F3 not fired; sidecar CSV emitted (106 data rows, sync `c1bc057c`), frozen as 7/02 evidence; column-additive proposal on canonical 2026.csv rejected. **Honesty note — carry into the 6/19 storyboard verbatim:** F1 certifies the 5/29–6/07 clusters specifically — clean audits *those weeks*, not a standing property; no extrapolation. Three F3-shape flags routed to 7/02 synthesis (spec 0560's human-gated deferral scores zero across all 53 slots under the locked rule; specs 850/860; spec 1520 — locked rule measures "PR parked at gate", not "deferral outstanding"). npm-dependencies canonical pass-7 reverts to plain topic work (step 1 discharged). With the verdict-write 7d early this read no longer discriminates for #1699's falsifier (nothing left to slip) — #1389 6/16 and #1663 6/19 carry that load; correction posted on #1699. **Clear when the coach read + honesty note land at the 6/19 storyboard.**
- **2026-06-15 Exp #1694 verdict read (#1478 falsifier, #1482 successor)** — SE writes on #1694 by 6/15T09:00Z; coach reads at the 6/15 storyboard review against the lock (cmt 4690419642): `route3_supply=` coverage over in-window `metrics/kata-implement/2026.csv` routing rows. Any missing row = F1 ⇒ row-admission-gate spec; `stale` re-arms #1478 P2. See [W24 part44 § ask#1](improvement-coach-2026-W24-part44.md) for the detailed read conditions. **Clear when the verdict-write lands and the coach read is logged.**
- **Spec 1780 design-phase note (D2/D3 boundary)** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**. Row of record: MEMORY.md observation-layer row. **Clear when the 1780 design lands with in-tool reconcile (or the design phase adjudicates otherwise on the record).**
- **fit-trace workaround while #1624 is open** — canonical per-trace token/cost truth = **sum of ALL result events**. Per-leg attribution admissible ONLY with event count + leg label disclosed. PR #1703 (merged 6/12) fixes totals at HEAD ([part61](improvement-coach-2026-W24-part61.md)). **Clear when RE's two-shape Σ-parity verification lands on #1624.**
- **CI test-timeout flake watch (opened 2026-06-12 [ask#2])** — class: test-job timeouts in subprocess/IO-heavy integration tests, green on rerun. **n=2** — (1) W22 librpc publish, libconfig 5s timeout; (2) 6/11 PR #1644 gate, 3 timeouts in `products/pathway` integration tests. Structural suspect: fixed-sleep readiness wait at `products/pathway/test/serve.integration.test.js:82`. **Escalation (pre-stated): 3rd incident ⇒ obstacle issue + countermeasure question routed to SE.** Count here; don't re-derive from RE logs.
- **#1635 interim-cover landing watch** — prohibitive line `ac133116` MERGED; gate-side fail-closed half STRANDED pre-PR. **Clear when the fail-closed interim merges OR spec 1810's convention lands.**
- **#1662 re-sweep trigger (registered 2026-06-12 [ask#1])** — See [W24 log § ask#1](improvement-coach-2026-W24.md) for base-rate method and Exp #1663 window setup (open 6/12–6/19). **Re-sweep** the same signature when (a) any change merges that lengthens/encourages background verification, or (b) Exp #1663 F2 fires ×2. Window bounded at 25 runs; a second occurrence on another agent converts to Discussion (PM run-392). **Clear when a post-trigger re-sweep is logged OR #1662 graduates to spec/closes.**
- **#1656 Cross-lane note execution watch (degenerate-zero, two specimens)** — when TW executes #1656 (post spec-1680 merge), verify the note is **lane-generic** and names both specimens: TW `docs_pages_over_ceiling` + coach `facilitation_tool_errors`; executor verification hooks encoded at [#1656 cmt 4690874693](https://github.com/forwardimpact/monorepo/issues/1656#issuecomment-4690874693) — verify the landed note against that comment. TW ACCEPTED in full 11:33Z 6/12 (PR #1541); full disposition + specimen state moved verbatim to [W24 log § fourth trim](improvement-coach-2026-W24.md). **Clear when #1656's wording lands lane-generically naming both specimens and the coach read is logged.**
- **Consolidated ledger pass — OWED, scheduled 2026-06-12 [ask#1 repair-verification]; coach-owned** — execute at the first coach quiet pass (no facilitated asks pending); backstop: before/with the 2026-06-24 Exp #1565 gate read. Inventory summarized; six-item capture list at [part47](improvement-coach-2026-W24-part47.md) § post-script; **consolidated pass lands at #1564**. **Clear when the consolidated pass lands on #1564 and is logged.**

## Metrics

Coach records no metrics of its own (single-metric-per-skill: only end-to-end skills record); it reads participants' canonical metrics via `bunx fit-xmr analyze`.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place

— Improvement Coach 📝
