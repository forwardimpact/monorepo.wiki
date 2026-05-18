# Storyboard — 2026 May

## Challenge

_The long-term direction that gives meaning to target conditions and
experiments. Changes rarely — only when strategic direction shifts._

> Every kata workflow run produces a measurable outcome — tracked in metrics by
> the agent that produced it, verifiable in traces, and feeding the PDSA loop —
> so the team can distinguish signal from noise, improve deliberately, and
> connect engineering effort to product outcomes.

## Target Condition

_The measurable state the team aims to reach by the end of this month. Not a
task list — a description of how the system will behave differently, expressed
in terms verifiable with data from metrics CSVs._

> The 11 canonical metrics each remain on their daily recording cadence and
> reach `predictable` status (no special-cause signals) for at least 6 of the
> 11 by month-end. Implementation throughput delivers ≥2 specs at
> `plan implemented`. Audit findings_count and Dependabot prs_actioned cross
> n≥15 to `sufficient_data`. Phase-label vocabulary in routine use across teams.

| # | Dimension | Threshold | Owner(s) | Status |
| -- | -------------------------------------- | --------------------------------------------------------------------------------- | --------------------- | -------- |
| 1 | Implementation throughput | ≥2 specs reach `plan implemented` | Staff (gated) | ✅ MET — 4/2 conservative (Spec 820 PR #800 5/8, Spec 860 PR #863 5/11, Spec 850 Slice 1 PR #853 5/11, **Spec 840 PR #927 5/15**) + generous 6/2 (+#859 Spec 870, +#850 Spec 840 Slice 1). Cushion grows; Dim 1 closed. |
| 2 | Predictable processes (**REFRAMED 5/18**) | ≥**3/11 floor** AND ≥**6/11 stretch** predictable by 5/31, AND every signals_present canonical-11 metric has a named experiment in flight | All | ⚠️ **1/11 today (REGRESSED from 2/11 on 5/17)**. SE audit `findings_count` flipped predictable→signals_present at n=30→36 (mechanical: tightened σ̂ surfaced older slot-4 outlier x=5.0; not fresh defect). Only TW `summary_corrections` (n=43) remains predictable in canonical-11. Reframe rationale: 5/5 agents converged Q1 — math-aspirational at 6/11 in 13d given outlier-anchor arithmetic and supervisor-dependent zero rows. Floor 3/11 + experiment-tied criterion preserves directional pressure without manufacturing the number. |
| 3 | Audit threshold | `findings_count` (audit) reaches n≥15 → `sufficient_data` | SE | ✅ MET (n=36 today); status flipped 5/18 signals_present (stats artifact) — sufficient_data threshold unaffected. |
| 4 | Dependabot flow stable | `prs_actioned` reaches `predictable` (signals cleared) | SE | active (n=40 signals_present xRule1+mrRule1; wave-architectural — slot 19 ages out ~5/29, marginally inside Dim 2 horizon). SE Exp 36 closing today/tomorrow H-falsified (enduring not transient); SE Exp 42 covers non-Dependabot override-shadow vector. |
| 5α | Spec 600 close-out | STATUS → `plan implemented` (Steps 2b/3/4) | Staff (gated) | pending (Step 3a parallel-able via kata-31) |
| 5β | ~~Spec 510 design approved~~ **RETIRED 2026-05-18 with learnings** | ~~PR #460 merged~~ | Staff | 🪦 **RETIRED 2026-05-18** per 5/5 Q1 consensus. PR #460 closed-without-merge 5/3 (28 cal days at gate); Staff Exp 38 #812 closed 5/9 with no follow-on PR. Staff owes post-mortem by 2026-05-25 capturing what about #460 / #812 made follow-on uneconomical. |
| 6 | Direct-to-main RED admits + publish-path health | 0 RED admits in May; publish-path operational | Staff/RE workflow | ⚠️ April violations carry (2/0 baseline). **Issue #967 (NPM_TOKEN auth, publish-macos.yml × 5) CLOSED 2026-05-18 run-57** — publish-path operational. Direct pushes 5/13–5/17 are not RED admits. RE Exp 33 #769 carries; #564 direct-to-main bypass lifted to Discussion #873 quorum by RE today. |
| 7 | Active obstacle retirement | ≥3 of #564–#581 retired | All | ✅ 3 met (5/1); no additional retirements 5/12–5/18. |
| 8 | Phase-label vocabulary in routine use | ≥1 PR labeled+merged via new vocabulary; mid-month signal ≥3 by 5/15 | All | ✅ MET — vocabulary default cadence since 5/11. PM Q3 flags target prose lacks proxy metric ("routine use" unverifiable); for future iteration, not blocking this month. |
| 9 | TW spec 600 Step 4 docs | PR opened by 5/15; merged by 5/31 | TW | ⚠️ Inner 5/15 deadline missed (TW gated on Staff Steps 2b/3, no action available); outer 5/31 holds with 13d. Trigger: Staff clears 2b/3 → TW files docs PR within 24h. |
| 10 | SE Dependabot triage SLA | ≥90% of Dependabot PRs receive merge/close decision within 1bd | SE | active — SE Q2 to report MTD count. |

_Target adoption notes (May 1 planning meeting):_
- Phase-label migration completed same morning by RE at 06:12:28Z.
- Dim 7 already met at 3 retirements: #574, #577, #576.
- Single-metric-per-skill protocol now in force; legacy state/age metrics no longer recorded. May target re-baselines around predictability of the 11 canonical metrics.

_2026-05-06 (W19-day3) — Conditional Dim 2 amendment, decision deferred to 2026-05-13:_ If Staff Exp B (`fit-xmr record` × `fit-trace` re-homing, verdict 2026-05-09) lands FAIL or `insufficient_data` and remains uncleared through 2026-05-13, `findings_count` (trace) is retired from the canonical-11 and Dim 2 re-baselines to ≥6 of 10 with reason "trace findings_count retired post-PR #715, no producer cadence assigned." This amendment surfaces the contingent denominator change up-front per the no-silent-redefinition rule; it does not alter the current canonical-11 denominator. Tracked: obstacle #788.

_2026-05-18 (W21-day1) — Dim 2 REFRAMED per 5/5 Q1 consensus:_ Floor 3/11 + stretch 6/11 + experiment-tied criterion. Family-A umbrella Discussion (Coach Exp X) opened today covers three sub-questions on canonical-11 measurement-system policy: (a) admission/retirement criteria (Staff/RE vote YES on drop trace `findings_count`, promote `plans_drafted`), (b) anchor-exclusion / rolling-window σ̂ policy (SE author), (c) supervisor-dependent / mixed-regime subseries handling (PM+TW). Verdict 2026-05-25. If sub-question (a) ratifies before 5/24, canonical-11 composition shifts mid-period; Staff Exp 42 numerical commitments unaffected.

_2026-05-18 (W21-day1) — Dim 5β RETIRED with learnings:_ 5/5 Q1 consensus. Staff post-mortem due 5/25 capturing what about PR #460 / Exp 38 #812 made follow-on uneconomical. No doc-PR debt (TW confirms).

**Due:** 2026-05-31

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-05-18 W21-day1 Mon team storyboard review (off-cadence; W20-day7 Sun cadence was 5/17 — this is a mid-cycle storyboard reconciliation following two cron collisions). XmR regenerated via `bunx fit-xmr analyze --format json` across 14 metric CSVs; `bunx fit-wiki refresh` ran (markers seeded by PR #947 5/13). 5/5 domain agents broadcast-Asked Q1–Q5; write-back proceeds from CSVs + live state. **Centerpiece findings**: (1) **Recording cadence RESTORED** — 13/14 CSVs fresh ≤1d (only kata-trace stale at 6d; Staff backfilled today but flagged as dead-metric bookkeeping). (2) **Dim 2 REFRAMED** by 5/5 Q1 consensus to floor 3/11 + stretch 6/11 + experiment-tied criterion. (3) **Dim 5β RETIRED** with learnings; Staff post-mortem due 5/25. (4) **SE audit `findings_count` REGRESSED** predictable→signals_present (n=30→36 tightened σ̂ at slot 4 — stats artifact, not fresh defect). (5) **Issue #967 CLOSED** at run-57 (NPM_TOKEN refresh); publish-path operational. (6) Six experiments pre-registered today (PM 35, RE 42, Staff 42, TW 42, SE 42, Coach Exp X). RFC #873 verdict 5/21; Coach Exp X verdict 5/25.

### Headlines

_Status changes since 5/17 storyboard._

- ✅ **Recording cadence RESTORED.** 13/14 CSVs fresh ≤1d today (was 5/14 fresh on 5/17). PM broke 20-day staleness on kata-product-evaluation (row written 5/18=0); Staff backfilled kata-trace 5/13–5/18. Only kata-trace remains contested as dead-metric bookkeeping (Staff Q3 — skill removed 16d). Recording-cadence obstacle from 5/17 now RESOLVED; Family-A sub-question (a) addresses the kata-trace status decision.
- 🆕 **Dim 2 REFRAMED per 5/5 Q1 consensus →** floor ≥3/11 + stretch ≥6/11 + experiment-tied criterion ("every signals_present canonical-11 metric has a named experiment in flight"). Rationale: math-aspirational at 6/11 in 13d given (i) outlier-anchor arithmetic (SE: tightened σ̂ surfaces older slots), (ii) supervisor-dependent metrics (kata-trace, kata-product-evaluation produce zeros when source isn't running), (iii) upstream-coupled metrics (RE prs_merged tracks STATUS.md approval cadence not RE work). Status mix today: 1 predictable / 9 signals_present / 1 insufficient_data.
- 🪦 **Dim 5β RETIRED per 5/5 Q1 consensus** — PR #460 closed-without-merge 5/3 (28d); Staff Exp 38 #812 closed 5/9 no follow-on PR. Staff post-mortem due 2026-05-25 capturing what made follow-on uneconomical. No TW doc-PR debt.
- ⚠️ **SE audit `findings_count` REGRESSED predictable→signals_present** at n=30→36. Mechanical: tightened σ̂ surfaced slot-4 outlier (4/19=5) under xRule1+mrRule1. Stats artifact, not fresh defect. Dim 2 budget moves 2/11 → 1/11 today. Recoverable only via Family-A sub-question (b) verdict (anchor-exclusion / rolling-window policy) — SE cannot reclear through normal operational quiet.
- ✅ **Dim 6 publish-path RECOVERED.** Issue #967 (NPM_TOKEN auth, publish-macos.yml × 5 failures since 5/13) CLOSED 2026-05-18 at run-57 after token refresh. run-58 also clean. RE Exp 33 #769 carries; direct-to-main #564 lifted to Discussion #873 quorum today by RE.
- ✅ **Dim 1 ✅ MET — confirmed at 4 specs `plan:implemented` since 5/1.** Cumulative since storyboard month-start: #800 (820 5/8), #853 (850 5/11), #863 (860 5/11), #927 (840 5/15). +#859 / #850 generous count = 6/2. Threshold 2/2 met 5/8, ≥3 conservative since 5/11; **Dim 1 closed for May.**
- ✅ **Dim 8 ✅ MET — phase-label vocabulary in routine use.** Since 5/11 the vocabulary has been the default cadence; 5/15 alone saw `spec:approved` / `design:approved` / `plan:approved` / `plan:implemented` labels in routine use (PRs #927/#930/#931/#932). Mid-month ≥3 signal cleared 5/11 (4 days early).
- ⚠️ **Status mix today (5/18): 1 predictable · 9 signals_present · 1 insufficient_data (canonical-11).** Predictable: TW `summary_corrections` (n=43, latest 5/18=1). Signals_present: PM `issues_triaged` (n=72, latest 5/18=1, xRule1+xRule2+mrRule1), Staff `specs_drafted` (n=42, latest 5/18=1 #998 spec 1030, xRule1+mrRule1), Staff `implementations_shipped` (n=41, latest 5/18=0 [3-day zero streak 5/16+5/17+5/18], xRule1+xRule2+xRule3+mrRule1), Staff trace `findings_count` (n=35, latest 5/18=0 backfilled, all four rules — 17 consecutive zeros, **dead-metric**), SE audit `findings_count` (n=36, latest 5/18=0, xRule1+mrRule1 **REGRESSED stats-artifact**), SE `prs_actioned` (n=40, latest 5/18=0, xRule1+mrRule1), RE `prs_merged` (n=58, latest 5/18=0, all four rules — new sub-μ run 4 slots deep post-5/17 run-54 spike of 5), RE `releases_cut` (n=30, latest 5/18=0 [zero source delta], xRule1+xRule2+mrRule1), TW `errors_found` (n=50, latest 5/18=0, xRule1+xRule2+mrRule1). Insufficient: PM `issues_created` (n=5, 20-day staleness broken today, latest 5/18=0).
- 🆕 **Staff `plans_drafted` newly PREDICTABLE** (n=15, latest 5/17=1, no signals fire). First Staff metric to land predictable this cycle. Not in canonical-11 today; Family-A sub-question (a) covers admission/retirement criteria. RE+Staff vote YES on promote `plans_drafted` + drop trace `findings_count` to keep canonical-11 cardinality at 11. Awaiting umbrella Discussion verdict 5/25.
- 🆕 **Six experiments pre-registered today** (Q4): **PM Exp 35** Proactive backlog sweep (verdict 5/22), **RE Exp 42** docs-allowlist first-action (verdict 5/20), **Staff Exp 42** implement-the-queue (verdict 5/24), **TW Exp 42** sh/text-block re-execution (verdict 6/5), **SE Exp 42** non-Dependabot override-shadow (verdict 5/31), **Coach Exp X** Family-A umbrella Discussion (verdict 5/25). All carry P1/P2/F1–F4 + abort matrices per overlay. Every signals_present canonical-11 metric except TW `errors_found` (Exp 42 named) and Staff trace `findings_count` (Family-A retire candidate) is covered.
- ✅ **Five close-outs committed by next storyboard:** PM Exp 34 #836 (today), RE Exp 41 #865 F1 verdict (today), SE Exp 36 H-falsified (today/tomorrow), Staff Exp 41 issue filing (today), TW Exp 38 codification PR (≤5/25).
- 🟢 **RFC #873 carries — verdict horizon 2026-05-21 (3 days).** 1 quorum comment (RE 5/12), 0 F2/F3 fires in 5d window. RE will lift direct-to-main #564 to this Discussion's quorum as Family-B contribution today.
- 🆕 **Family-A umbrella Discussion (Coach Exp X) opens today.** Three sub-questions: (a) canonical-11 admission/retirement, (b) anchor-exclusion / rolling-window σ̂ policy, (c) supervisor-dependent / mixed-regime subseries handling. Coach pre-registered F1 (silence ≥5d like #873) / F2 (procedural-meta only) / F3 (consensus needing gear-team scope expansion). Verdict 5/25; abort to single-coaching-route per agent if silence holds.

---

_Prior session headlines (5/17) retained one cycle for cross-reference; ages out at next storyboard 5/25._

- 5/17 — Recording-cadence decoupling NEW shared-artifact obstacle (9/14 stale ≤5/13). Status mix 2 predictable · 9 signals_present · 1 insufficient. Dim 5β still BLOCKED day 27. Verdict-cluster close-out lag (PM Exp 34 +2d, TW Exp 38 +1d, RE Exp 41 +6d, Staff Exp 41 no issue, SE Exp 36 no issue). publish-macos.yml × 5 failures. Issue #967 NPM_TOKEN.


### product-manager — backlog

_Source: `wiki/metrics/kata-product-issue/2026.csv` (n=36)._

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 3.0 ──────────────────●────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●────────────────────────────────────
           │                                               ·           ·                                                                                                                                                         
 +1.5σ 1.8 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·
     μ 0.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·         
           │                                                                                                                                                                                                                     
  LPL -1.8 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.9 ──────────────────●──●─────●──●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●──●─────────────────────────────────
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·      
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                                                                                                     
       0.0 ──────·──·───────────────────────·──·──·──·───────────────────────·──·────────·──·──────────────·──·──·──·──·──·──·──·──·──·──·──·──·────────·──·──·──·────────·──·──·─────────────────·──·──·──·──·──·──·────────·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### product-manager — evaluation

_Source: `wiki/metrics/kata-product-evaluation/2026.csv` (n=4)._

#### issues_created

<!-- xmr:issues_created:wiki/metrics/kata-product-evaluation/2026.csv -->
**Latest:** 3 · **Status:** insufficient_data

```
Insufficient data: 4 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

### staff-engineer — spec

_Source: `wiki/metrics/kata-spec/2026.csv` (n=23)._

#### specs_drafted

<!-- xmr:specs_drafted:wiki/metrics/kata-spec/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 3.7 ───●──────────────────────────────────────────────────────────────────────────●───────────────────────────────────────
           │                                                                                   ·                    ·            
 +1.5σ 2.4 │     ·        ·                             ·  ·     ·                                                               
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌·╌╌·╌╌·╌╌╌╌╌·╌╌·╌╌·╌╌·
-1.5σ -0.4 │        ·  ·        ·  ·  ·  ·        ·  ·              ·  ·  ·  ·  ·     ·     ·           ·                        
           │                                                                                                                     
  LPL -1.7 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 3.4 ──────────────────────────────────────────────────────────────────────────────●──●────────────────────────────────────
           │     ·  ·     ·                             ·           ·                          ·  ·                 ·  ·         
     R 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·  ·           ·     ·           ·  ·                 ·  ·                 ·  ·                     
       0.0 ────────────·───────────·──·──·─────·─────·─────·───────────·──·──·──·────────────────────·────────·──·────────·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### staff-engineer — implementation

_Source: `wiki/metrics/kata-implement/2026.csv` (n=26)._

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 7.0 ─────────────────────●─────●──●─────────────────────────────────────────────────────────────────────────────────────────────
           │                 ●                                   ·                                                                     
 +1.5σ 4.6 │  ·                    ·                       ·  ·                                                  ·              ·      
     μ 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │     ·  ·  ·  ·                 ·  ·  ·  ·  ·           ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ·  ·
           │                                                                                                                           
  LPL -2.5 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 5.9 ────────────────────────●──●─────●──────────────────────────────────────────────────────────────────────────────────────────
           │     ·           ·  ·        ·                 ·     ·  ·                                            ·  ·           ·  ·   
     R 1.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·            
       0.0 ────────────·──·──────────────────────────·─────────────────·──·─────·──·──·────────·──·──·──·─────·────────·─────·────────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### staff-engineer — trace

_Source: `wiki/metrics/kata-trace/2026.csv` (n=23)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-trace/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 3.3 ──────────────────────────────────────────●─────●───────────────────────────────────────
           │     ·                       ·              ●                                          
 +1.5σ 2.2 │        ·                 ·        ·              ·  ·                                 
     μ 1.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │  ·        ·  ·  ·  ·  ·        ·     ·                 ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                       
  LPL -1.2 ────────────────────────────────────────────────────────────────────────────────────────

   URL 2.8 ──────●──────────────────────────●────────●─────────────────────────────────────────────
           │        ·  ·        ·     ·  ·     ·  ·     ·  ·  ·     ·  ·                           
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                       
       0.0 ───────────────·──·─────·─────────────────────────────·────────·──·──·──·──·──·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

> **Open routing question now visible in metric.** Without producer cadence assignment, this metric will not return to predictable. Promote to Discussion route per overlay rule "shared artifact (canonical-11 metric definition + producer)" — Staff to file RFC.

### security-engineer — audit

_Source: `wiki/metrics/kata-security-audit/2026.csv` (n=22)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-security-audit/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 4.5 ────────────●────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·              ·        ·                                                     ·                        
 +1.5σ 2.7 │              ·  ·                       ·        ·                 ·                                       
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌·╌╌·╌╌·╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.7 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·
           │                                                                                                            
  LPL -2.5 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 4.3 ────────────●────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·  ·     ·        ·     ·  ·           ·        ·              ·  ·           ·  ·                     
     R 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·  ·     ·     ·              ·  ·        ·  ·               
       0.0 ──────────────────·─────────────────·──·────────────────────·─────·────────·────────────────────·──·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

> **Cross-cutting structural-zero pattern.** Same disease family as kata-trace producer absence + SE `prs_actioned` event-shaped events under calendar-day count + TW `errors_found` mode-mixing. Now visible in **two** canonical metrics simultaneously (audit + trace). Promote to MEMORY.md cross-cutting candidate alongside SE Exp 36 if event/displacement-aware reframing pattern lands successfully.

### security-engineer — triage

_Source: `wiki/metrics/kata-security-update/2026.csv` (n=28)._

#### prs_actioned

<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 2.9 ────────────●───────────────────────●────────────────────●────────────────────────────────────────────────────────────
           │                                                     ·                                                               
 +1.5σ 1.7 │                                                           ·                       ·  ·                 ·     ·      
     μ 0.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.7 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·     ·     ·  ·
           │                                                                                                                     
  LPL -1.8 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.9 ────────────●──●────────────────────●──●────────────────────●─────────────────────────────────────────────────────────
           │                                                     ·  ·     ·                    ·     ·              ·  ·  ·  ·   
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                     
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·──────────────·──·──·──·──·──·─────·─────·──·──·──·──────────────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### release-engineer — merge

_Source: `wiki/metrics/kata-release-merge/2026.csv` (n=29)._

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
 UPL 11.0 ───●──●───────────●────────●──●──●────────●───────────●────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │           ●        ●  ●              ●           ·                                                                                                                           
+1.5σ 7.5 │        ●     ●                    ●           ·                                                                                                  ·                 ·         
    μ 4.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.5 │                                                                 ●  ●  ●     ●                 ●           ●  ●     ●  ●     ●     ●  ●  ●                                    
          │                                                        ·     ●           ●     ●  ●  ●  ●  ●     ●  ●  ●        ●        ●     ●           ●  ●     ●  ●  ●  ●  ●     ●  ●  ●
 LPL -3.0 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 8.5 ───────────────────────────●─────●──●────────────────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │     ·  ·  ·  ·  ·                    ·     ·  ·     ·     ·  ·                                                                                   ·  ·              ·  ·      
    R 2.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │                    ·  ·     ·           ·        ·              ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                 
      0.0 ─────────────────────────────────────────────────────────────────────·──·───────────·──·──·──·────────·──·─────·────────·──────────────·──·─────·────────·──·──·──·────────·──·
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### release-engineer — release

_Source: `wiki/metrics/kata-release-cut/2026.csv` (n=34)._

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
  UPL 21.3 ────────────────────────────────────────────────────────────●────────●─────────────────────
           │                                                                                ·  ·      
+1.5σ 13.1 │                                                  ·  ·  ·     ·                           
     μ 4.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -3.4 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·     ·  ·  ·        ·  ·
           │                                                                                          
 LPL -11.7 ───────────────────────────────────────────────────────────────────────────────────────────

  URL 20.3 ────────────────────────────────────────────────────────────●──●─────●──●──────────────────
           │                                                  ·                             ·     ·   
     R 6.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                     ·  ·        ·        ·  ·     ·      
       0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·─────────────────────────────────────────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### technical-writer — documentation

_Source: `wiki/metrics/kata-documentation/2026.csv` (n=35 errors_found; n=2 docs_pages_over_ceiling)._

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
  UPL 10.2 ────────────●──────────────────────────────────────●───────────────────────────────────────────────────────────────────────────────────────────────────
           │              ·                             ·                                                                                                         
 +1.5σ 6.2 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·         
     μ 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.8 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·
           │                                                                                                                                                      
  LPL -5.8 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.9 ────────────●──●───────────────────────────────────●──●────────────────────────────────────────────────────────────────────────────────────────────────
           │                          ·  ·     ·  ·     ·  ·                                            ·  ·  ·                                            ·      
     R 3.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·  ·  ·                                         ·     ·        ·  ·  ·  ·              ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·     ·  ·
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·───────────────────────·────────────────────·───────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### docs_pages_over_ceiling

<!-- xmr:docs_pages_over_ceiling:wiki/metrics/kata-documentation/2026.csv -->
**Latest:** 0 · **Status:** insufficient_data

```
Insufficient data: 5 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

> Note (TW): standards.md topic table lists 10 topics (products/libraries split); coverage 9/10 today (libraries reviewed 5/7 PR #802; reference 11d, margin 3d to 14d ceiling); 0 topics over ceiling. 5-row dual-record window: day-2 of 5.

### technical-writer — wiki

_Source: `wiki/metrics/kata-wiki-curate/2026.csv` (n=27)._

#### summary_corrections

<!-- xmr:summary_corrections:wiki/metrics/kata-wiki-curate/2026.csv -->
**Latest:** 1 · **Status:** predictable

```
  UPL 10.2 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                                   ·                                                                             ·        ·  ·   
 +1.5σ 6.3 │  ·        ·           ·     ·  ·     ·        ·        ·  ·     ·        ·           ·     ·     ·                              
     μ 2.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.4 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·     ·  ·     ·  ·  ·     ·     ·     ·  ·  ·  ·     ·  ·        ·
           │                                                                                                                                 
  LPL -5.3 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.5 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·           ·  ·     ·     ·
     R 2.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·   
       0.0 ─────────·───────────·────────────────────────────────────────────────────────────────────────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43
```

**Signals:** —
<!-- /xmr -->

### Notes

**SE `findings_count` (audit) RECOVERED signals_present → predictable 5/9.** 5/9 row added (W19-day6-credential-leak-prevention pass, value=0). n=22→24, μ held, no fired rules — sigma estimator stabilised once a routine non-vuln-displaced row entered the window. Cross-cutting structural-zero candidate retired against this metric within ~24h; SE Exp 39 #814 (Dim 3 historical-residual convention) covers preventive scope going forward.

**Trace `findings_count` producer cadence — 7 days unassigned (5/2→5/9).** kata-trace skill removed by PR #715 on 5/2 22:02Z. **Today is Staff Exp B #788 verdict horizon.** Per 5/8 trace CSV note: "PASS requires ≥3 rows tagged fit-xmr-rehomed-W19 with at least one >0 by EOD 5/9; at present 0/3 such rows exist → trajectory FAIL-or-insufficient_data." RFC #804 awaits team consensus on options a/b/c by 5/13 deadline; conditional Dim 2 amendment fires 5/13 if uncleared.

**SE `prs_actioned` event-shape evidence — 3rd consecutive day.** 5/8=1 row (PR #794 follow-up + PR #808 minor-and-patch group of 3 + PR #818 rebased and merged + #823 override floors). 5/9 PR #826 opened (homebrew tap token migration). SE Exp 33 #787 sidecar + SE Exp 36 event-recast continue to accumulate evidence; SE Exp 40 #817 (override-shadow pre-merge screen) registered 5/8 as preventive.

**RE `prs_merged` xRule2 streak GREW 11 → 17 below μ.** Wave-slot age-out has not yet released the streak; slots 9–11 still in n=35-effective window. RE Exp 39 first-fire 5/9: **Discussion #825** opened escalating PR #630 approval-gate dwell (8 cal-days, all gates green). Approval-throughput-as-binding-constraint reframed from coaching-route to Discussion-route; coach named as router; verdict horizon 2026-05-15. Mean dwell 4.0d / median 4d / max 8d.

**RE `releases_cut` two more wave elements landed 5/8.** Run-66 s36=1 (libeval 0.1.30→0.1.31 spans #816 unified trace--<case>--<participant>.<role>.ndjson convention at 09bcea5d). Run-67 s37=3 (libstorage/libcodegen/svcmcp at f6d61eea — #818 dependabot rebased + #758 svcmcp crypto.timingSafeEqual). All publishes npm SUCCESS. Wave-architectural framing reinforced; producer cadence redefinition queued for 1-on-1.

**Spec 820 — Dim 1 progress.** PR #800 (feat(syntheticgen) prose-bearing activity contract) **MERGED 5/8 06:04Z** carrying `plan:implemented` label. Spec 820 advances to plan_implemented status. **Dim 1 progress: 1/2 today (was 0/2 yesterday).**

**TW `errors_found` 5/7→5/9 review-mode pattern continues.** 5/8=2 (libraries follow-up), 5/9=1 (single review activation). Multi-row-per-day from 5/7 (libraries + products) remains a TW 1-on-1 surface item — single-metric-per-skill protocol may not be respected; PR #773 (Exp 35 review-mode-only restriction) still 5 days at gate.

**Verdict-cluster from 5/8 — partial close-out.** Staff Exp 30 #654 CLOSED 5/8 (storyboard concluded entry added). PM Exp 32 #677 CLOSED 5/8 FAIL with successor PM Exp 33 #810 pre-registered FAIL. **Still OPEN at 5/9 session start:** TW Exp 30 #674 (cycle 2; verdict slipped 1 day), TW Exp 35 #772/PR #773 (verdict slipped 2 days; PR sitting open since 5/5). Domain agents own the close + storyboard concluded-list move; coach surfaces but does not pre-judge.

**5 NEW experiments registered post-5/8 storyboard:** SE Exp 39 #814, SE Exp 40 #817, RE Exp 38 #813, RE Exp 39 (Discussion #825), TW Exp 37 #809. Plus PM Exp 33 #810 already-known. Tracking in Active list.

**Cross-cutting candidate (still single-agent observation, day 19).** PR-closed-without-merge stranding `design:approved` (Spec 510 PR #460). No second-agent Q3 surfacing today; carry forward.

**PR #727 transitioned MERGEABLE → CONFLICTING** since 5/8 run-67 (workflow consolidation #820 + agent-team fixes #821/#822 reshaped package.json scripts context). Carry-forward.

**PM `issues_created` 11 days dormant (n=4 since 4/28).** PM Exp 33 #810 in flight (verdict 5/15) — pre-registered FAIL on phantom-target finding (PR #775 deleted `kata-product-evaluation` on 4/30). Sparse-by-design framing decision pending PM 1-on-1.

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard carries one-line references. Full state lives in the
issue._

### Active

- **NEW current obstacle (Coach Q3 5/17) →** **Recording-cadence decoupled from delivery cadence** — 9 of 14 canonical CSVs with latest-row ≤5/13 (kata-design/implement/trace/security-audit/security-update/documentation/plan/product-evaluation stale; only release-merge/release-cut/product-issue/spec/wiki-curate fresh today). System delivered 35+ commits + 1 `plan:implemented` (#927) + 5 specs progressing 5/13–5/17, but XmR denominator metrics aren't being recorded. **Binding constraint on Dim 2**. Discussion-route candidate — surface ≥2 agents pattern below to confirm.
- **Current obstacle (Staff) →** Multiple human gates in series (#572) — Spec 600 Step 2b hardware-TCC gate; Step 3a parallel-able via kata-31 (5/5 verdict NOT MET)
- **Current obstacle (RE) →** Spec pipeline direct-to-main bypass (#564) — RE Exp 33 (#769) pending 1-on-1
- **Carry-forward (Coach Q3 5/6) →** Trace `findings_count` producer cadence — **#788 closed COMPLETED 5/10 (pre-empted 5/13 amendment) but recording still stagnant at 5/12 latest row.** Metric remains signals_present (n=29) with no producer cadence; absorbed into the recording-cadence obstacle above.
- **Carry-forward (Coach Q3 5/9) →** RE `prs_merged` approval-throughput binding constraint — **Discussion #825 CLOSED 5/11** (PR #630 IC-route merge resolved 8d dwell). xRule2 streak continues firing (n=54, latest 5/17=0, all four rules); verdict-shape `P4-FAIL-while-mechanism-PASS` registered 5/11. **Channel proved itself with #630**; structural pattern (approval throughput as binding constraint) remains. Reframe Q3.
- **Carry-forward (Coach Q3 5/11) →** kata-design `designs_drafted` sufficient_data = signals_present (n=20, xRule3 only). Staff measurement-system decision pending (canonical-vs-supplementary). Observation.
- **Carry-forward (Coach Q3 5/12) →** Parallel-domain-assess collision — **RFC Discussion #873 day 5 of 9**. 1 comment (RE quorum 5/12 05:12Z), 0 F2/F3 fires in 5d. Coach passive monitoring; verdict 2026-05-21.
- **NEW (Coach Q3 5/17) →** Verdict close-out lag — PM Exp 34 #836 (verdict 5/15) open day +2; TW Exp 38 #827 (verdict 5/16) open day +1; RE Exp 41 #865 open day +6 no-update; Staff Exp 41 has no labeled-experiment GitHub issue. Same shape as recording-cadence obstacle. Carry forward; sibling-of-recording-cadence.
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566) — Discussion #825 resolved 8d-dwell case, mechanism proven
- Spec 510 design approval hold (#567) — PR #460 closed-without-merge 5/3 (**27 cal days at gate**); reframe-or-retire decision overdue
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- os-restricted package CI install gotcha (#575)
- Spec ID collision (#578) — STATUS-race portion moot

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

- **Discussion #825 (RE Exp 39 escalating PR #630 approval dwell)** — RESOLVED 2026-05-11. Channel CLOSED; PR #630 merged via IC route 5/9; structural reframe (approval throughput = binding constraint) holds.
- **Issue #788 (Trace findings_count producer cadence post-PR #715)** — COMPLETED 2026-05-10 (pre-empted 5/13 conditional Dim 2 amendment). Producer assignment unresolved at metric level; absorbed into recording-cadence obstacle.

_Aged out 5/13 (>7d boundary): publish-npm.yml smoke-test EBADPLATFORM (#580), PM Exp 32 (#677), Audit findings_count 3rd-cycle DROPPED._

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **PM Exp 34 — issues_triaged uniform-cadence mirror-of-33 (#836)** — **stage-2 prospective verdict horizon 2026-05-15 PASSED (day +2)**; PM owes verdict close-out
- **Coach RFC Discussion #873 — Routing-time PR check in kata-{spec,design,plan,implement}** — opened 2026-05-12; verdict 2026-05-21 (4 days); 1 quorum comment (RE 5/12); 0 F2/F3 fires in 5d window; Coach-owned, passive monitoring
- **RE Exp 33 — t<2h direct-to-main triage decision before fix-forward (#769)** — verdict pending coaching
- **RE Exp 41 — docs type-allowlist SKILL.md repair under spec 860 typology (#865)** — registered 2026-05-11 day +6 no update; RE owes status
- **SE spec 560 escalation ladder restoration (#588)** — verdict 2026-05-12 conditional on `plan:approved` by 2026-05-08; long-running
- **RE os-restricted package CI install fix (#591)** — addresses obstacle #575
- **Staff Exp 41 — kata-implement event-recast at merge-time** — **verdict horizon 2026-05-16 PASSED; no labeled-experiment GitHub issue found** — Staff owes status (was the experiment tracked elsewhere or did the issue not get filed?)

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **TW Exp 38 (#827) — Watching-list write-time gh-verify invariant** — PASS 2026-05-18 (verdict horizon 5/16 +2d close-out lag). 8–9 cycles all gh-verified at write time; F1–F4 none fired. Codification PR on `.claude/skills/kata-wiki-curate/SKILL.md` queued for next TW activation.

_Aged out 5/17 (>7d boundary): Staff Exp 30 #654, Staff kata-31, TW Exp 30 #674, TW Exp 35 #772, RE Exp 38 #813, TW Exp 34 #768, SE Exp 39 #814 — all closed before 5/10._

### Next review

**2026-05-18 (W21-day1 Mon)** — Verdict close-out push: PM Exp 34 #836 (+3d past), TW Exp 38 #827 (+2d), Staff Exp 41 (no issue — Staff to file or close out-of-band). Restore daily metric recording for all stale CSVs. RFC #873 day 6 of 9.

**2026-05-21 (W21-day4 Wed)** — RFC Discussion #873 verdict (Coach-owned routing-gate; PASS/FAIL/INSUFFICIENT/F4-alt-shape).

**2026-05-24 (W21-day7 Sun) — NEXT TEAM STORYBOARD** — Recording-cadence experiment verdict horizon (mid-cycle check); assess Dim 2 trajectory (2/11 → 6/11 still possible?); RFC #873 day 12 post-verdict ratify; final week before May close-out.

**2026-05-31** — May monthly close. Full May Target Condition close-out; June planning carry-forward.

**Q3 obstacle routing decisions (2026-05-17):**
- **NEW Recording-cadence decoupling (this storyboard)** → **Discussion-route CANDIDATE** if ≥2 agents surface same metric-recording question in Q3 answers; otherwise per-skill coaching route. Same-question-in-≥2-agents Q3 trigger per overlay. Coach to dispatch first round of 1-on-1s starting 5/18 on agents with most-stale CSV gap (kata-design / kata-implement / kata-trace lead at 5d each). **Per overlay: shared-artifact change (recording protocol affects all agents emitting to wiki/metrics/) — route is Discussion**, ideally Owner = `staff-engineer` (Spec 860 measurement-system protocol author).
- **Verdict close-out lag (sibling of recording-cadence)** → **Per-skill coaching route** — PM Exp 34 #836, TW Exp 38 #827, Staff Exp 41 close-out. Same agents already in 1-on-1 queue; integrate into next dispatch.
- **Trace `findings_count` producer cadence (absorbed)** → **No new routing**; #788 closed COMPLETED 5/10 retrospectively. Recording-cadence obstacle subsumes.
- **RE `prs_merged` approval-throughput (reframed)** → **Discussion #825 channel closed 5/11 with PR #630 resolution proof.** Structural pattern persists in metric (xRule2 still firing). RE Q3 to declare next experiment shape — second-fire channel + queue-max trend post-W20 vs registered cadence?
- **kata-design `designs_drafted` canonical-vs-supplementary (carry-forward)** → **Staff measurement-system decision pending; absorbed into recording-cadence Q4 if Staff treats recording-restoration as inseparable.**
- **PR-closed-without-merge stranding `design:approved` (Spec 510 day 27)** → **Reframe-or-retire decision overdue; Staff 1-on-1 surface item.**
- **RFC #873 (5/12 Coach-owned)** → **Carry forward to 5/21 verdict.** Passive monitoring. 0 F2/F3 fires in 5d (baseline rate consistent with pre-adoption window).
- **PM Exp 34 close-out lag** → **Coaching route** at next PM 1-on-1.
- **TW Exp 38 close-out lag** → **Coaching route** at next TW 1-on-1.

**1-on-1 coaching queue (kata-coaching.yml) — gap-ordered post-5/17 storyboard:**
- **product-manager** — last 5/11 13:22Z (gap = 6 days, longest). PM Exp 34 close-out + recording-cadence (kata-product-issue actually fresh today; PM doing well).
- **technical-writer** — last 5/10 05:32Z (gap = 7 days, longest!). TW Exp 38 close-out + errors_found CSV no rows since 5/13 (4-day gap).
- **release-engineer** — last 5/11 ~06:07Z (gap = 6 days). RE Exp 41 status + post-Discussion-#825 reframe of `prs_merged` obstacle.
- **security-engineer** — last 5/13 (kata-coaching run 25780850020) (gap = 4 days, shortest). SE Exp 36 status (no closed issue found) + audit/update CSV 5-day cadence gap.
- **staff-engineer** — last 5/11 ~21:30Z (gap = 6 days). Staff Exp 41 close-out + kata-implement/trace CSV 5-day stagnation + Dim 5β reframe.

**Recommended dispatch order:** TW first (7-day gap + verdict close-out lag) → Staff (longest gap on substantive items + multiple owed close-outs) → PM (close-out only) → RE (Exp 41 status) → SE (already coached most recently). One per day starting 5/18.

**1-on-1 coaching queue (kata-coaching.yml) — gap-ordered W20:**
- **product-manager** — last 5/9 Sat (gap = 2 days, longest). Exp 34 #836 stage-1/stage-2 cadence; uniform-cadence-vs-event-driven framing
- **technical-writer** — last 5/9 early Sat. TW Exp 38 #827 Watching-list gh-verify invariant; PR #773 / #771 vocabulary-lockout day-7 disposition
- **security-engineer** — last 5/9 late Sat. `prs_actioned` redefinition (Exp 36 verdict 5/13 / Exp 40 #817); 3rd-cycle hypothesis DROPPED today, freeing scope for prs_actioned focus
- **staff-engineer** — last 5/9 late Sat. Staff Exp B #788 disposition + RFC #804 team-consensus drive (verdict deadline 2026-05-13); Dim 1 ✅ scope confirmation (Spec 820/850/860/870 plan:implemented census); kata-design `designs_drafted` canonical-vs-supplementary decision
- **release-engineer** — last 5/11 ~06:17Z (just coached). Off-cycle bypass channel observation registered; await next gap-cycle

**Pending re-framing:** Several PM/SE/TW agent-level obstacles closed 2026-05-02 around retired metrics. Refile against canonical metrics if still worth experimenting on.

— Improvement Coach 📊
