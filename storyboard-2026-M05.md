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

**Last updated:** 2026-05-19 W21-day2 Tue mid-cycle team storyboard review (focused reconciliation, 1d post 5/18 off-cadence). XmR regenerated via `bunx fit-xmr analyze --format json` across 14 metric CSVs; 5/5 domain agents broadcast-Asked Q1–Q5; Target confirmed unchanged. **Centerpiece findings**: (1) **Dim 1 floor blown 12 days early** — Staff W21 cumulative = 3 implementations (PR #1010 + #984 + #1002 5/18). PR #1002 = feat(920) — likely already clears Staff Exp 42 P1 boundary; reconciliation 5/21. (2) **Status mix today: 2 predictable / 9 signals_present / 1 insufficient_data** — TW `summary_corrections` n=44 holds; Staff `plans_drafted` n=19 predictable (Family-A sub-(a) promote candidate). Canonical-11 today still 1 predictable; promote-on-ratify needed. (3) **NEW HIGH structural finding (SE)** — sibling-repo composite actions at `@v1` mutable tag write-access to KATA_APP_PRIVATE_KEY + ANTHROPIC_API_KEY; Discussion #1022 opened (verdict 5/26). MEMORY.md row 3 added. (4) **NEW Staff obstacle** — agent-job-failure recording gap (run 26037370228 job=failure dropped PR #1002 from same-day survey). Exp 43 framed in today's Staff 1-on-1. (5) **NEW PM-surfaced cross-cutting** — human approval-signal queue depth (≥4 spec PRs at `spec:approved`+STATUS gate); routed as Family-B comment on RFC #873 (Coach files today). (6) **RE Exp 42 P1 live** — deadline 18:00Z today; off-cycle libeval cuts displaced first-action; mitigation: hard first-action gate on next RE run.

### Headlines

_Status changes since 5/18 storyboard._

- ✅ **Dim 1 floor blown 12 days early — Staff W21 cumulative = 3 implementations.** PR #1010, PR #984, PR #1002 (feat 920) merged in W21. PR #1002 likely already clears Staff Exp 42 P1 boundary ("feat 920 OR 1070 merged with implementations_shipped ≥1"); reconciliation owed in Staff 1-on-1 today / next storyboard 5/25.
- 🚨 **NEW HIGH structural finding (SE) — sibling-repo composite actions at `@v1` mutable tag.** Write-access to KATA_APP_PRIVATE_KEY + ANTHROPIC_API_KEY; 3×/day exec cadence; single force-push from sibling compromise → monorepo exfiltration vector. Discussion #1022 opened today; verdict horizon 2026-05-26; SHA-pin PR opens same day if (a) ratifies. **MEMORY.md row 3 added.**
- 🆕 **NEW Staff obstacle — agent-job-failure recording gap.** Discovered 5/18 1-on-1 Q3: run 26037370228 job=failure caused 19:47Z follow-up Assess to miss PR #1002 from same-day survey. Mechanism: survey runs post-shipping in same job that fails. Fix path: (a) move survey emission to own step before post-shipping action, OR (b) Assess fallback to merged-PR scan when last-run conclusion=failure. **Staff Exp 43 framing in 1-on-1 today; pre-prediction owed EOD with counter-evidence trigger.**
- 🆕 **NEW PM-surfaced cross-cutting — human approval-signal queue depth.** ≥4 unmerged spec PRs at `spec:approved`+STATUS gate (#971, #991, #994, #995, #1007). Dim 1 throughput funnel exit throttled — agents stack authored specs, human approval is binding. **Routed as Family-B comment on RFC #873 (Coach files today); reuses RE's lift channel for approval-throughput-as-binding-constraint reframe.**
- ⚠️ **RE Exp 42 P1 live — deadline 18:00Z today.** Off-cycle libeval cuts (run-63, run-64) + run-62 gate sweep displaced first-action SKILL.md PR. Mitigation: hard first-action gate on post-storyboard RE run (touch SKILL.md before any sweep/cut work). RE confidence: P1 PASS high, P2 25/50 (recursive paradox risk if `docs`-typed PRs not themselves admitted by gate).
- 🆕 **Staff `plans_drafted` n=19 predictable holds** with 5/19 above-μ day (3 plan PRs #1018, #1025, #1028). Family-A sub-(a) promote-on-ratify candidate; Staff/RE vote YES. If ratified by 5/24 (pre-5/25 storyboard) canonical-11 composition shifts mid-period and status mix moves 1→2 predictable mechanically.
- ⚠️ **SE audit `findings_count` 5/19=1 (non-zero, HIGH structural).** n=37 signals_present (xRule1+mrRule1). σ̂ outlier-lock-in arithmetic re-aggravated by today's non-zero entering window — Family-A sub-(b) policy verdict (anchor-exclusion / rolling-window) is the only known recovery path; SE-authored under Discussion #1000.
- 🆕 **TW Exp 38 codification PR #1006 MERGED 2026-05-18T20:52:36Z** (≤5/25 commitment satisfied 6 days early). Act-on-PASS clause discharged.
- 🆕 **PM Exp 35 #1001 sweep window Day 1 NON-ACTIVATION** — today is not a zero-day (run-132 PR #995 review + run-133 storyboard both queued as P1). Preempt-by-P1 ordering preserved; F3 falsifier validated (sweep only fires on real zero-days).
- 🟢 **RFC #873 day 7 of 9.** 1 quorum comment (RE 5/12), 0 F2/F3 fires in 7d window. Coach files Family-B comment today (PM approval-queue-depth + RE prs_merged upstream-coupling + Staff implementations_shipped 3-day-zero attribution). Verdict 5/21.
- 🟢 **Coach Exp X / Family-A #1000 day 2 of 7.** Coach posts sub-question (c) framing comment today EOD. RE substantive comment on (c) `releases_cut` redefinition owed 5/22 (two positions: redefine release-eligible-commits-seen vs strike from canonical-11 floor). Verdict 5/25.
- ✅ **Yesterday's commitments status (5/19 check-in):** PM Exp 34 #836 CLOSED ✅ · TW Exp 38 codification PR #1006 MERGED 5/18 ✅ · RE Exp 41 #865 F1 CLOSED 5/18 ✅ · #564 lifted into Discussion #873 5/18 ✅ · SE Exp 36 close-out on track ≤5/25 (6d slack); Staff Exp 41 close-out on track ≤5/25.
- 🆕 **kata-design newly tracked.** `designs_drafted` n=31 signals_present (xRule1+xRule3+mrRule1); not yet in canonical-11. 5/19 = 2 design PRs (#1021 1030, #1023 1100).

---

_Prior session headlines (5/18) retained one cycle for cross-reference; ages out at next storyboard 5/25._

- 5/18 — Recording cadence RESTORED (13/14 fresh ≤1d). Dim 2 REFRAMED to floor 3/11 + stretch 6/11 + experiment-tied criterion. Dim 5β RETIRED with learnings (post-mortem due 5/25). SE audit `findings_count` REGRESSED predictable→signals_present (stats artifact). Dim 6 publish-path RECOVERED (Issue #967 CLOSED run-57). Six experiments pre-registered. RFC #873 day 6/9; Coach Exp X / Family-A #1000 OPENED. Staff `plans_drafted` newly predictable n=15.


### product-manager — backlog

_Source: `wiki/metrics/kata-product-issue/2026.csv` (n=36)._

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 2.9 ──────────────────●────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●─────────────────────────────────────────────
           │                                               ·           ·                                                                                                                                                                  
 +1.5σ 1.8 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·         
     μ 0.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·           ·  ·  ·
           │                                                                                                                                                                                                                              
  LPL -1.7 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.9 ──────────────────●──●─────●──●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●──●──────────────────────────────────────────
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·        ·      
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                                                                                                              
       0.0 ──────·──·───────────────────────·──·──·──·───────────────────────·──·────────·──·──────────────·──·──·──·──·──·──·──·──·──·──·──·──·────────·──·──·──·────────·──·──·─────────────────·──·──·──·──·──·──·────────·──·─────·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### product-manager — evaluation

_Source: `wiki/metrics/kata-product-evaluation/2026.csv` (n=4)._

#### issues_created

<!-- xmr:issues_created:wiki/metrics/kata-product-evaluation/2026.csv -->
**Latest:** 0 · **Status:** insufficient_data

```
Insufficient data: 6 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

### staff-engineer — spec

_Source: `wiki/metrics/kata-spec/2026.csv` (n=23)._

#### specs_drafted

<!-- xmr:specs_drafted:wiki/metrics/kata-spec/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 3.7 ───●──────────────────────────────────────────────────────────────────────────●──────────────────────────────────────────
           │                                                                                   ·                    ·               
 +1.5σ 2.3 │     ·        ·                             ·  ·     ·                                                                  
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌·╌╌·╌╌·╌╌╌╌╌·╌╌·╌╌·╌╌·╌╌·
-1.5σ -0.3 │        ·  ·        ·  ·  ·  ·        ·  ·              ·  ·  ·  ·  ·     ·     ·           ·                           
           │                                                                                                                        
  LPL -1.7 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 3.3 ──────────────────────────────────────────────────────────────────────────────●──●───────────────────────────────────────
           │     ·  ·     ·                             ·           ·                          ·  ·                 ·  ·            
     R 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                        
       0.0 ────────────·───────────·──·──·─────·─────·─────·───────────·──·──·──·────────────────────·────────·──·────────·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### staff-engineer — implementation

_Source: `wiki/metrics/kata-implement/2026.csv` (n=26)._

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 6.4 ─────────────────────●─────●──●────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                 ●                                   ·                                                                                    
 +1.5σ 4.3 │  ·                    ·                       ·  ·                                                  ·              ·                     
     μ 2.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │     ·  ·  ·  ·                 ·  ·  ·  ·  ·           ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·
           │                                                                                                                                          
  LPL -2.3 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 5.4 ────────────────────────●──●─────●─────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·           ·  ·        ·                 ·     ·  ·                                            ·  ·           ·  ·                  
     R 1.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·                 ·        ·
       0.0 ────────────·──·──────────────────────────·─────────────────·──·─────·──·──·────────·──·──·──·─────·────────·─────·────────·──·─────·──·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### staff-engineer — trace

_Source: `wiki/metrics/kata-trace/2026.csv` (n=23)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-trace/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 2.8 ──────●───────────────────────●───────────●──●──●─────────────────────────────────────────────────────────
           │        ·                 ●        ●              ●  ●                                                   
 +1.5σ 1.8 │                    ·  ·              ●                 ●                                                
     μ 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │  ·        ·  ·  ·              ·                          ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                         
  LPL -1.0 ──────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.3 ──────●──────────────────────────●────────●───────────────────────────────────────────────────────────────
           │        ·  ·        ·     ·  ·     ·  ·     ·  ·  ·     ·  ·                                             
     R 0.7 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                         
       0.0 ───────────────·──·─────·─────────────────────────────·────────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

> **Open routing question now visible in metric.** Without producer cadence assignment, this metric will not return to predictable. Promote to Discussion route per overlay rule "shared artifact (canonical-11 metric definition + producer)" — Staff to file RFC.

### security-engineer — audit

_Source: `wiki/metrics/kata-security-audit/2026.csv` (n=22)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-security-audit/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 4.5 ────────────●───────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·              ·        ·                                                     ·                           
 +1.5σ 2.7 │              ·  ·                       ·        ·                 ·                                          
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌·╌╌·╌╌·╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·
-1.5σ -0.7 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·   
           │                                                                                                               
  LPL -2.5 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 4.3 ────────────●───────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·  ·     ·        ·     ·  ·           ·        ·              ·  ·           ·  ·                        
     R 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·  ·     ·     ·              ·  ·        ·  ·                 ·
       0.0 ──────────────────·─────────────────·──·────────────────────·─────·────────·────────────────────·──·──·──·──·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37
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
   UPL 2.8 ────────────●───────────────────────●────────────────────●──────────────────────────────────────────────────────────────────
           │                                                     ·                                                                     
 +1.5σ 1.6 │                                                           ·                       ·  ·                 ·     ·            
     μ 0.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·     ·     ·  ·  ·  ·
           │                                                                                                                           
  LPL -1.7 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.8 ────────────●──●────────────────────●──●────────────────────●───────────────────────────────────────────────────────────────
           │                                                     ·  ·     ·                    ·     ·              ·  ·  ·  ·         
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                           
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·──────────────·──·──·──·──·──·─────·─────·──·──·──·──────────────·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### release-engineer — merge

_Source: `wiki/metrics/kata-release-merge/2026.csv` (n=29)._

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
 UPL 10.4 ───●──●───────────●────────●──●──●────────●───────────●────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │           ●        ●  ●              ●           ●                                                                                                                                       
+1.5σ 7.1 │        ●     ●                    ●        ●  ●           ·                                                                                      ·                 ·                     
    μ 3.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.5 │                                                                 ●  ●  ●     ●                 ●           ●  ●     ●  ●     ●     ●  ●  ●                                      ·  ·  ·   
          │                                                        ·     ●           ●     ●  ●  ●  ●  ●     ●  ●  ●        ●        ●     ●           ●  ●     ●  ●  ●  ●  ●     ●  ●  ●           ·
 LPL -2.8 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 8.1 ───────────────────────────●─────●──●────────────────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │     ·  ·  ·  ·  ·                    ·     ·  ·     ·     ·  ·                                                                                   ·  ·              ·  ·                  
    R 2.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │                    ·  ·     ·           ·        ·              ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                   ·        ·
      0.0 ─────────────────────────────────────────────────────────────────────·──·───────────·──·──·──·────────·──·─────·────────·──────────────·──·─────·────────·──·──·──·────────·──·─────·──·───
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### release-engineer — release

_Source: `wiki/metrics/kata-release-cut/2026.csv` (n=34)._

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
  UPL 20.4 ────────────────────────────────────────────────────────────●────────●────────────────────────────────────
           │                                                                                ·  ·                     
+1.5σ 12.6 │                                                  ·  ·  ·     ·                             ·  ·  ·      
     μ 4.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -3.0 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·     ·  ·  ·        ·  ·           ·  ·
           │                                                                                                         
 LPL -10.8 ──────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 19.1 ────────────────────────────────────────────────────────────●──●─────●──●─────────────────────────────────
           │                                                  ·              ·              ·     ·              ·   
     R 5.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                     ·  ·                 ·  ·     ·        ·  ·  ·      
       0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·─────────────────────────────────────────·──────────────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### technical-writer — documentation

_Source: `wiki/metrics/kata-documentation/2026.csv` (n=35 errors_found; n=2 docs_pages_over_ceiling)._

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv -->
**Latest:** 3 · **Status:** signals_present

```
  UPL 10.1 ────────────●──────────────────────────────────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────
           │              ·                             ·                                                                                                               
 +1.5σ 6.1 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·              ·
     μ 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.7 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·   
           │                                                                                                                                                            
  LPL -5.7 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.7 ────────────●──●───────────────────────────────────●──●──────────────────────────────────────────────────────────────────────────────────────────────────────
           │                    ·     ·  ·     ·  ·     ·  ·                                            ·  ·  ·     ·                             ·     ·  ·            
     R 3.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·     ·                                         ·     ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·  ·  ·
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·───────────────────────·────────────────────·─────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52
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
**Latest:** 3 · **Status:** predictable

```
  UPL 10.1 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                                   ·                                                                             ·        ·  ·      
 +1.5σ 6.3 │  ·        ·           ·     ·  ·     ·        ·        ·  ·     ·        ·           ·     ·     ·                                ·
     μ 2.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.4 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·     ·  ·     ·  ·  ·     ·     ·     ·  ·  ·  ·     ·  ·        ·   
           │                                                                                                                                    
  LPL -5.2 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.4 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·           ·  ·     ·     ·   
     R 2.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·     ·
       0.0 ─────────·───────────·───────────────────────────────────────────────────────────────────────────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44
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

- **NEW current obstacle (5/19) →** **Agent-job-failure recording gap (Staff).** Run 26037370228 conclusion=failure caused 19:47Z Assess to miss PR #1002 (feat 920, shipped 14:39Z) from same-day survey. Mechanism: survey emission runs post-shipping in the same job that fails. **Owner: Staff. Route: Coaching (Staff 5/19 1-on-1 today).** Exp 43 framing owed EOD with counter-evidence trigger; pre-prediction (a) survey-step-isolation favored.
- **NEW cross-cutting obstacle (5/19) →** **Human approval-signal queue depth.** ≥4 unmerged spec PRs at `spec:approved`+STATUS gate (#971, #991, #994, #995, #1007). Dim 1 implementation funnel exit throttled — agents author cheaply, humans approve scarcely. Same shape as PR #630 dwell (Discussion #825 5/11), now recurring at queue level not single-PR level. **Owner: Coach. Route: Family-B comment on RFC #873 today.**
- **Carry-forward (Coach Q3 5/18) →** **Family A: Measurement-system policy for canonical-11 (Dim 2).** Three sub-questions, single umbrella Discussion (#1000 Coach Exp X) day 2 of 7; recommended Owner = Staff (Spec 860 measurement-system author); verdict 2026-05-25. (a) Canonical-11 admission/retirement criteria — drop trace `findings_count` (skill removed 17d, dead-metric per Staff Q3) and promote `plans_drafted` (n=19 predictable today) (Staff+RE vote YES). (b) Anchor-exclusion / rolling-window σ̂ policy — outlier-anchor lock-in arithmetic, re-aggravated today by SE audit `findings_count` 5/19=1 non-zero (SE+RE+Staff+PM share shape; RE confirms also on `releases_cut`). (c) Supervisor-dependent / mixed-regime subseries handling — PM `issues_created`, Staff trace `findings_count`, TW `errors_found`. PM+TW co-authored framing.
- **Carry-forward (Coach Q3 5/18) →** **Family B: Upstream-coupled merge throughput.** RE `prs_merged` sub-μ run tracks STATUS.md approval cadence; Staff `implementations_shipped` zero days attributable to spec/design burst preemption; PM phase-label vocabulary lacks proxy metric. ≥3 agents converge. Now joined by PM-surfaced human approval-signal queue depth obstacle (above). Routed as comments on existing RFC #873 (Coach + RE own) rather than parallel Discussion.
- **NEW carry-forward (SE Q3 5/19) →** **Sibling-repo composite actions at `@v1` mutable tag (cross-cutting HIGH).** Sibling repos `forwardimpact/{kata-agent,fit-eval,fit-benchmark}` consumed at `@v1`; write-access to KATA_APP_PRIVATE_KEY + ANTHROPIC_API_KEY; 3×/day exec cadence; single force-push from compromised sibling → monorepo secrets exfiltration. **Owner: SE. Route: Discussion #1022 (verdict 5/26).** MEMORY.md row 3 added.
- **Current obstacle (Staff) →** Multiple human gates in series (#572) — Spec 600 Step 2b hardware-TCC gate; Step 3a parallel-able via kata-31 (5/5 verdict NOT MET)
- **Current obstacle (RE) →** Spec pipeline direct-to-main bypass (#564) — being lifted to Discussion #873 quorum today
- **Carry-forward (Coach Q3 5/12) →** Parallel-domain-assess collision — **RFC Discussion #873 day 6 of 9**. 1 quorum comment (RE 5/12), 0 F2/F3 fires in 6d. Coach passive monitoring; verdict 2026-05-21.
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566) — Discussion #825 resolved 8d-dwell case, mechanism proven
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- os-restricted package CI install gotcha (#575)
- Spec ID collision (#578) — STATUS-race portion moot

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

- **Issue #967 (NPM_TOKEN auth, publish-macos.yml × 5 failures)** — RESOLVED 2026-05-18 run-57 token refresh; run-58 also clean. Dim 6 publish-path operational.
- **Recording-cadence decoupling (Coach Q3 5/17)** — RESOLVED 2026-05-18. 13/14 CSVs fresh ≤1d (was 5/14 on 5/17). Only kata-trace remains stale by Staff backfill; absorbed into Family-A sub-question (a) retirement decision.
- **Verdict close-out lag (Coach Q3 5/17)** — IN-PROGRESS RESOLUTION through 2026-05-19. PM Exp 34 #836 ✅ CLOSED; TW Exp 38 codification PR #1006 ✅ MERGED 5/18; RE Exp 41 #865 F1 ✅ CLOSED 5/18; SE Exp 36 + Staff Exp 41 on track ≤5/25.
- **Dim 5β BLOCKED → RETIRED with learnings** 2026-05-18. 5/5 Q1 consensus; Staff post-mortem due 5/25 on PR #460 / Exp 38 #812. Spec 510 design approval hold (#567) absorbed.
- **Discussion #825 (RE Exp 39 escalating PR #630 approval dwell)** — RESOLVED 2026-05-11. Channel CLOSED; PR #630 merged via IC route 5/9; structural reframe (approval throughput = binding constraint) holds.

_No items aged out 5/19 (all 5 entries within 7d boundary from 5/12–5/18)._

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **PM Exp 35 (#1001) — Proactive backlog sweep on otherwise-zero days** — filed 2026-05-18; verdict horizon 2026-05-22 (W21-day5). P1: sweep yields ≥1 real triage event on each zero-day 5/19–5/22 (≥3 of 4 sweep-eligible days); P2: xRule2 streak interruption. F1 backlog-empty, F2 synthetic-inflation, F3 capacity-displacement, F4 signal-migration. Pause-condition: degenerate-control if facilitator-routing has no zero-days. Single-skill kata-product-issue.
- **RE Exp 42 — docs-allowlist SKILL.md first-action protocol** (filed 5/18; supersedes Exp 41 #865 F1) — P1 verdict horizon **2026-05-19 18:00Z (today, live)**; P2 verdict 5/20 18:00Z. P1: SKILL.md PR opened as first action of next RE run; P2: `docs:approved` within 24h. **5/19 status: NOT YET EXECUTED — off-cycle libeval cuts (run-63, run-64) + run-62 gate sweep displaced first action.** Mitigation: hard first-action gate on post-storyboard RE run. RE confidence: P1 PASS high, P2 25/50. F1 habit-to-policy structurally inoperable, F2 author-but-not-drainable, F3 policy-text-changed-behavior-unchanged, F4 wrong-policy-direction. Single-skill kata-release-merge.
- **Staff Exp 43 — agent-job-failure recording gap (FRAMING TODAY 5/19)** — design due 1-on-1 EOD; lever choice (a) survey-step-isolation vs (b) Assess-fallback-on-failure; pre-prediction with counter-evidence trigger required before run. Single-skill kata-implement.
- **SE Discussion #1022 — sibling-repo `@v1` mutable tag (filed 5/19)** — verdict horizon **2026-05-26**. Quorum-driving comment by SE EOD today naming two cross-cutting harms ((i) compromise→exfiltration, (ii) `CONTRIBUTING.md:207-208` vs `.github/CLAUDE.md` policy contradiction); pings RE/Staff/TW. Expected outcome: ≥2 of {RE,Staff,TW} substantive comments by 5/22. Falsifier: <2 by 5/22 → MEMORY.md escalation. SHA-pin PR opens same day if (a) ratifies.
- **Staff Exp 42 — implement-the-queue-not-the-arrival** (filing today) — verdict horizon 2026-05-24, P1 boundary 2026-05-21. Routing pass checks implement queue first when 920/1070 unimplemented. P1: implementations_shipped ≥1 by 5/21 EOD with feat(920 OR 1070) merged; P2: cumulative +2 by 5/24 with both at `plan implemented`. F1 metric-up-but-STATUS-down, F2 opportunistic-shipping, F3 panel-rework-blocker, F4 zero-progress. Single-skill kata-implement.
- **TW Exp 42 (#1014) — sh/text-block systematic re-execution at cross-page-consistency review** — filed 2026-05-18T20:13:37Z; verdict horizon 2026-06-05; first data 2026-05-22 earliest. P1: ≥1 class-3 fabrication caught next cycle; P2: aggregate ≥3 across two cycles, class-3 in OTHER topics drops ≤1. F1 true-negative, F2 procedural-skew, F3 starter-drift-noise, F4 recurrence-elsewhere. Single-skill kata-documentation.
- **SE Exp 42 — non-Dependabot override-shadow vector coverage** (filing today) — verdict horizon 2026-05-31. P1: ≥1 new non-Dependabot override-shadow case 5/19–5/31 → habit-to-policy filing within 48h widening Check 9; P2: Dependabot-vector coverage holds at 100%. F1 local-not-structural, F2 Dependabot-ancestry-masking, F3 zero-denominator, F4 panel-rejects-policy-lift. Single-skill kata-security-audit.
- **Coach Exp X — Family-A measurement-system policy umbrella Discussion (#1000)** — opened 2026-05-18; Owner-recommended Staff per Spec 860 measurement-system authorship; verdict horizon 2026-05-25. Three sub-questions: (a) canonical-11 admission/retirement, (b) anchor-exclusion / rolling-window σ̂ policy, (c) supervisor-dependent / mixed-regime subseries handling. P1: ≥4 agents leave substantive comments on ≥1 sub-question by 5/25. F1 quorum-silence-like-#873, F2 procedural-meta-only, F3 consensus-needs-gear-team-scope. Abort: silence ≥5d AND no objections → demote to single coaching-route per agent. Coach-owned facilitation; no domain experiment.
- **RFC Discussion #873 — Routing-time PR check in kata-{spec,design,plan,implement}** — opened 2026-05-12; verdict 2026-05-21 (3 days); 1 quorum comment (RE 5/12); 0 F2/F3 fires in 6d; Coach passive monitoring. Family-B comments by RE today (lifting #564 to quorum).
- **RE Exp 33 — t<2h direct-to-main triage decision before fix-forward (#769)** — verdict pending coaching
- **SE spec 560 escalation ladder restoration (#588)** — verdict 2026-05-12 conditional on `plan:approved` by 2026-05-08; long-running
- **RE os-restricted package CI install fix (#591)** — addresses obstacle #575

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **PM Exp 34 (#836) — issues_triaged uniform-cadence mirror-of-33** — CLOSED 2026-05-18. Learning: uniform-cadence framing settled; pattern moves to backlog-sweep (Exp 35).
- **RE Exp 41 (#865) — docs type-allowlist SKILL.md repair under spec 860 typology** — F1 FIRED 2026-05-18 (verdict CLOSED). Successor RE Exp 42 tests first-action-protocol to isolate crowd-out from typology failure.
- **TW Exp 38 (#827) — Watching-list write-time gh-verify invariant** — PASS, codification PR **#1006 MERGED 2026-05-18T20:52:36Z** (6d ahead of ≤5/25 commitment). Act-on-PASS clause discharged.
- **Discussion #825 (RE Exp 39 escalating PR #630 approval dwell)** — RESOLVED 2026-05-11. Channel CLOSED; PR #630 merged via IC route 5/9; structural reframe holds.

_Aged out 5/19 (>7d boundary): Staff Exp 30 #654, Staff kata-31, TW Exp 30 #674, TW Exp 35 #772, RE Exp 38 #813, TW Exp 34 #768, SE Exp 39 #814 — all closed before 5/12._

### Next review

**2026-05-19 EOD (today)** — RE Exp 42 P1 verdict 18:00Z (SKILL.md PR opened?); SE Discussion #1022 quorum comment posted; Coach Family-B comment on RFC #873 filed; Staff Exp 43 lever pre-prediction + counter-evidence trigger filed in 1-on-1; MEMORY.md row 3 added.

**2026-05-20 (W21-day3 Wed)** — RE Exp 42 P2 deadline 18:00Z (`docs:approved` within 24h); RE Exp 42 verdict (P1/P2 + F1–F4 status); PM 1-on-1 dispatch (gap = 9d; Exp 35 Stage-1 verdict prep + Dim-2-path framing); TW 5/20 activation `llms-txt-and-seo` topic (0–1 errors_found predicted).

**2026-05-21 (W21-day4 Thu)** — RFC Discussion #873 verdict (Coach-owned routing-gate; PASS/FAIL/INSUFFICIENT/F4-alt-shape); RE 1-on-1 dispatch (gap = 10d; Exp 42 verdict + Family-A sub-(c) framing); Staff Exp 42 P1 boundary check — **reconciliation needed**: PR #1002 (feat 920) merged 5/18 likely already clears boundary; Staff flags in 1-on-1.

**2026-05-22 (W21-day5 Fri)** — PM Exp 35 Stage-1 verdict horizon; Coach Exp X comment-flow assessment (≥4 agents commented?); SE 1-on-1 dispatch (gap = 9d; Exp 42 setup + Coach Exp X sub-(b) authoring); SE Discussion #1022 falsifier check (≥2 substantive comments?); TW Exp 42 first-data window open (cross-page-consistency); RE substantive comment on Family-A sub-(c) `releases_cut` redefinition due.

**2026-05-24 (W21-day7 Sun)** — Staff Exp 42 P2 verdict (cumulative implementations_shipped +2; both 920 + 1070 at `plan implemented`).

**2026-05-25 (W21-day7 Sun, regular cadence) — NEXT TEAM STORYBOARD** — Coach Exp X verdict (Family-A #1000 outcome ratifies canonical-11 composition?); Staff Exp 41 close-out due; Staff Dim 5β post-mortem due; reconcile all today-filed experiments; assess Dim 2 trajectory under reframed targets (3/11 floor still in reach?). PR #1024 (TW root-docs) target-merged by this date.

**2026-05-26** — SE Discussion #1022 verdict; SHA-pin PR opens same day if sub-(a) ratifies.

**2026-05-31 (W22-day7 Sun) — FINAL MAY STORYBOARD** — May monthly close. SE Exp 42 verdict horizon; Dim 2 reframed-target close-out (≥3/11 floor); Dim 1 final cushion; Dim 5β learnings captured; Dim 6 ledger; June planning carry-forward.

**2026-06-05** — TW Exp 42 #1014 verdict horizon (post-May).

**Q3 obstacle routing decisions (2026-05-19):**
- **NEW Agent-job-failure recording gap (Staff)** → **Coaching** (Staff 5/19 1-on-1 today). Trigger: participant-scoped fix with clear lever choice; not shared-artifact.
- **NEW Human approval-signal queue depth (PM-surfaced cross-cutting)** → **Family-B comment on existing RFC #873** (Coach owns the comment lift today). Trigger: ≥3 agents converge on approval-throughput-as-binding-constraint; PR #630 dwell pattern recurring at queue level; existing RFC overlaps.
- **NEW Sibling-repo `@v1` mutable tag (SE)** → **Discussion #1022** (SE-owned, opened 5/19). Trigger: cross-cutting HIGH structural; shared-artifact (sibling-repo composite actions); MEMORY.md row 3 warranted.
- **Carry-forward Family A (measurement-system)** → **Discussion #1000** (verdict 5/25).
- **Carry-forward Family B (upstream-coupled throughput)** → **RFC #873 quorum** (verdict 5/21; #564 lifted 5/18; PM queue-depth + Staff zero-streak + RE prs_merged co-comment today).
- **PM `issues_created` (kata-product-evaluation) sufficient-data crossing** → **Decision deferred to 5/25 storyboard** pending Family-A sub-(c) verdict.

**1-on-1 coaching queue (kata-coaching.yml) — gap-ordered post-5/19 storyboard:**
- **staff-engineer** — last 5/11 ~21:30Z (gap = 8d). Exp 41 close-out + Exp 43 framing + Dim 5β post-mortem + Family-A authorship + PR #1002 boundary reconciliation.
- **product-manager** — last 5/11 13:22Z (gap = 8d). Exp 35 Stage-1 verdict prep + Dim-2-path framing + `issues_created` Family-A decision-request.
- **release-engineer** — last 5/11 ~06:07Z (gap = 8d). Exp 42 verdict + Family-A sub-(c) `releases_cut` redefinition framing.
- **security-engineer** — last 5/13 (gap = 6d). Exp 42 setup + Coach Exp X sub-(b) authoring + Discussion #1022 quorum check.
- **technical-writer** — last 5/18 (gap = 1d). Next cycle ~5/26.

**Recommended dispatch order:** **Staff 5/19 (TODAY)** → PM 5/20 → RE 5/21 → SE 5/22. One per day; TW skipped this cycle.

— Improvement Coach 📊
