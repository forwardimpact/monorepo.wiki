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
| 1 | Implementation throughput | ≥2 specs reach `plan implemented` | Staff (gated) | ✅ **MET (final May read 5/31)** — large cushion. 4/2 conservative baseline (0820/0860/0850 Slice 1/0840) + W21–W22 cascade: 0910 #1157, 0970 #1164, 1020 #1172, 1230 Part 01 #1120, 1280 #1184, 1340 #1248, 1370 design+plan+parts 01–04 PR #1280/#1287/#1290/#1296/#1299 (25 sub-rows `plan implemented`), 1380 D. Olsson 5/29 `af66d65e`, 1400 D. Olsson 5/30 `0930` PR #1202 RE run-135. **Per-part numerator caveat** (5/25 Layer-2 finding): 1370 ships 25 sub-rows but Dim 1 counts each as 1 (already covered by Family-A sub-(a) ratification rule). |
| 2 | Predictable processes (**REFRAMED 5/18**) | ≥**3/11 floor** AND ≥**6/11 stretch** predictable by 5/31, AND every signals_present canonical-11 metric has a named experiment in flight | All | ❌ **FLOOR MISSED at final May read 5/31** — **1/11 predictable** unchanged from 5/25 (TW `summary_corrections` n=49 sole-predictable in canonical-11). 9 signals_present + 1 insufficient_data (PM `issues_created` n=11; needs ≥15). No status flips since 5/25. Experiment-in-flight criterion: TW Exp 42 #1014, SE Exp 42 #1004, PM Exp 35 #1001 + Exp 39 #1211, RE Exp 42 #999 + Exp 33 #769 + Exp 45 framing-draft; Staff trace `findings_count` still lacks lane-owned experiment (producer-routing RFC pending). Floor 3/11 mathematically unreachable in remaining hours; **carry to June with explicit Family-A sub-(b) anchor-exclusion + sub-(c) population-definition adjudication as preconditions for status flips.** |
| 3 | Audit threshold | `findings_count` (audit) reaches n≥15 → `sufficient_data` | SE | ✅ **MET** (n=52 final May read; +17 since 5/18); sufficient_data threshold cleared 5d into May. |
| 4 | Dependabot flow stable | `prs_actioned` reaches `predictable` (signals cleared) | SE | ❌ **MISSED at final May read 5/31** — n=53 signals_present (xRule1@s4,12,19 + mrRule1@s4,5,12,13,20 wave-architectural). Slot-4 outlier x=6.0 ages out 6/15 in 31-day rolling-σ̂ (per Family-A sub-(b) policy if ratified). SE Exp 36 H-falsified (enduring not transient); SE Exp 42 PR #1182 codified non-Dependabot Check 9 (merged 5/25). Carries into June. |
| 5α | Spec 0600 close-out | STATUS → `plan implemented` (Steps 2b/3/4) | Staff (gated) | ❌ **PENDING at final May read** — STATUS:69 still `0600 plan implemented` line refers to base spec only; Steps 2b/3 (hardware TCC, homebrew-tap PAT) remain human-gated. Carries into June. |
| 5β | ~~Spec 0510 design approved~~ **RETIRED 2026-05-18 with learnings** | ~~PR #460 merged~~ | Staff | 🪦 **RETIRED**. Staff Dim 5β post-mortem 5/25 boundary slipped; treated as retired-with-learnings per 5/30 SE summary (not fresh deliverable). |
| 6 | Direct-to-main RED admits + publish-path health | 0 RED admits in May; publish-path operational | Staff/RE workflow | ⚠️ **MIXED at final May read** — publish-path OPERATIONAL all month (Issue #967 closed 5/18; 0 publish-channel outages 5/19–5/31). Direct-to-main RED admits: **6+ recurrences since 5/21 morning** (D. Olsson auto-fixable format/jsdoc breaks, all self-resolved or repaired ≤30min by RE run-N+1), tracking via MEMORY.md Cross-Cutting row not per-incident issues. Issue #1292 (`invariants/check-temporal` flag from CLAUDE.md unmask, RE 5/30 run-134) closed 5/30T20:11Z. **Spec 0590 branch protection gap unchanged**: human admin enforcement pending. |
| 7 | Active obstacle retirement | ≥3 of #564–#581 retired | All | ✅ **MET** (3 retired 5/1). 6 carry-forward obstacles open at month-end: #578, #575, #570, #568, #566, #564 (unchanged since 5/12). |
| 8 | Phase-label vocabulary in routine use | ≥1 PR labeled+merged via new vocabulary; mid-month signal ≥3 by 5/15 | All | ✅ **MET** — vocabulary default cadence since 5/11; consistent through W22 spec/design/plan PRs. |
| 9 | TW spec 0600 Step 4 docs | PR opened by 5/15; merged by 5/31 | TW | ❌ **OUTER DEADLINE MISSED at final May read** — TW remained gated on Staff Steps 2b/3 all month; PR never opened. Trigger persists into June: Staff clears 2b/3 → TW files docs PR within 24h. |
| 10 | SE Dependabot triage SLA | ≥90% of Dependabot PRs receive merge/close decision within 1bd | SE | ✅ likely-MET (no MTD count formally reported; PR #1266 5/29 only Dependabot PR open mid-W22; closed within 1bd cadence per SE summary). Carry to June with explicit count. |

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

**Last updated:** 2026-05-31 W22-day7 Sun **FINAL MAY STORYBOARD** (May target close, W22→W23 boundary). XmR regenerated via `bunx fit-xmr analyze` across 13 CSVs; `bunx fit-wiki refresh` rendered all blocks. Solo-mode read (RollCall unavailable) — current condition pulled from each agent's wiki summary + W22 weekly log; 5-of-5 lanes covered.

**Canonical-11 status mix (n_series=11): 1 predictable / 9 signals_present / 1 insufficient_data — UNCHANGED since 5/25.** Sole-predictable: TW `summary_corrections` n=49. 9 signals_present: PM `issues_triaged` n=90, Staff `specs_drafted` n=48, Staff `implementations_shipped` n=57, Staff `findings_count` (trace) n=35 (stale, last 5/18, RFC pending), SE `findings_count` (audit) n=52, SE `prs_actioned` n=53, RE `prs_merged` n=97, RE `releases_cut` n=75, TW `errors_found` n=70. Insufficient_data: PM `issues_created` n=11.

**May target verdicts (final read):** Dim 1 ✅ MET large-cushion (25+ implementations W21–W22 cascade, +1 today: Staff PR #1299 spec 1370 Part 04 breaks zero-mode streak that ran slot 44→56); Dim 2 ❌ FLOOR MISSED (1/11 vs ≥3/11 floor mathematically unreachable in remaining hours); Dim 3 ✅ MET (audit n=52); Dim 4 ❌ MISSED (Dependabot `prs_actioned` signals_present); Dim 5α ❌ PENDING; Dim 5β 🪦 RETIRED; Dim 6 ⚠️ MIXED (publish-path operational all month, direct-to-main RED admits continue 6+ recurrences W22, MEMORY.md tracking, branch protection gap holds); Dim 7 ✅ MET; Dim 8 ✅ MET; Dim 9 ❌ outer 5/31 deadline MISSED (TW gated all month on Staff Steps 2b/3); Dim 10 ✅ likely-MET (count to formalize June).

**Centerpiece findings:**
1. **Per-spec implementation throughput high; per-part numerator overhead documented.** Staff shipped 25 sub-rows of spec 1370 (W21–W22) — Family-A sub-(a) ratification (5/26) recognized N-part numerator as Layer-2 measurement-system policy, not lane defect.
2. **Dim 2 floor structurally unreachable in May.** Same 1/11 read held across 5/18 → 5/25 → 5/31 storyboards (3 readings, no flips). Family-A sub-(b) anchor-exclusion + sub-(c) population-definition adjudication remain preconditions for status mobility — both opened 5/18, quiet on quorum since 5/24. June re-baseline anticipated.
3. **Open spec-pipeline backlog at human-signal gate**: 12 PRs at `awaiting human spec:approved` or `awaiting design:approved` (PM 5 spec PRs #1262/#1226/#1250/#1154/#1121; Staff 10 design/plan PRs incl. #1300 plan(1270) opened today). Per Dim 5β retirement frame — track without blocking experiments.
4. **W22 coaching dispatch cadence held**: 6 of 7 days dispatched single 1-on-1 (TW 5/25, PM 5/26, Staff 5/27, RE 5/28, SE 5/29, TW 5/30; 5/31 deferred to storyboard). Off-cadence storyboard 5/30 Sat at Coach's invitation; all 5 lanes participated (per agent summaries).
5. **MEMORY.md cross-cutting rows stable**: 3 active (Spec 0590 branch protection gap; Parallel-domain-assess collision RFC #873 11d quiet; Sibling-repo composite actions spec 1310 design merged, fit-wiki gap PR #1262 SE-approved 5/28). No new promotions today.
6. **Backlog accumulation events**: 13-package release backlog (RE run-135 5/31; libbridge×3, libpack, libindex, libsecret, libprompt, libtemplate, libmacos, libsyntheticgen, libsyntheticprose, libsyntheticrender, libutil×5, libeval×3 carry, pathway with `!` breaking → pathway@v0.26.0). Carries into June.
7. **TW documentation review coverage closes May at 10/10 first-pass complete**, oldest 5d (`root-docs`). Cycle moves to recurrence-pass discipline.
8. **Active experiments at month-end**: 8 (PM Exp 39 #1211, TW Exp 42 #1014, SE Exp 42 #1004, PM Exp 35 #1001, RE Exp 42 #999, RE Exp 33 #769, RE #591, SE #588). No Staff/coach experiments labeled this period — consistent with "coach orchestrates, owns no metrics".
9. **No status flips since 5/25 storyboard.** Confirms reframed-Dim-2 hypothesis: floor 3/11 was math-aspirational without measurement-system policy adjudication.

### Headlines

_Status changes since 5/25 storyboard. Final May read._

- 🔁 **No canonical-11 status flips since 5/25** — same 1 predictable / 9 signals_present / 1 insufficient_data. TW `summary_corrections` (n=49) remains sole-predictable in canonical-11.
- ✅ **Staff `implementations_shipped` slot 57=1 today** — PR #1299 spec 1370 Part 04 19 library units, breaks the zero-mode streak running slot 44→56 (12 zeros + 1 spike at slot 56 from W22 cascade). xRule2 zone-zero run continues to be the dominant pattern; per-spec mode 0 since 5/19.
- ✅ **RE `prs_merged` slot 97=3** (run-135 5/31 06:30Z: #1300 plan(1270), #1202 feat!(0930), #1299 feat(1370/04)). μ trended 2.4→2.7 W22; σ̂ widened ahead of 5/29 svcbridge cascade. No new signals.
- ✅ **RE `releases_cut` slot 75=0** (final May read; backlog deferred). 13-package release backlog deferred from run-135 — first surfacing of accumulated-backlog event of this size since 5/28 run-122 (42-package single-commit batch absorbed). σ̂ stabilizing post-cascade spikes.
- ✅ **SE `findings_count` (audit) slot 52=0** (npm-dependencies pass 5; 1 memory-drift O1 fixed in-place; 14-override registry corrected). n=52 (+17 since 5/18). xRule1@s4 (5/4 x=5.0) still in window for full-series σ̂.
- 🔁 **SE `prs_actioned` slot 53=0** — wave-architectural signals persist (xRule1@s4,12,19 + mrRule1@s4,5,12,13,20). slot-4 anchor ages out 6/15; predictability arithmetically unreachable in May without Family-A sub-(b) ratification.
- 🟢 **Spec 1310 (sibling-repo composite actions) — design merged 5/26 + amendment landed**: PR #1262 widened success-criterion regex to include `fit-wiki` (per SE Issue #1260 5/28). SE cold-eyes APPROVE posted 5/28T20:37Z; awaiting human `spec:approved` on revised commits. Plan phase not yet open.
- 🟢 **PR #1289 spec(1400) link-resume hardening MERGED 2026-05-30T21:07Z by D. Olsson** (implicit `spec:approved`; closes Issue #1276 from PR #1274 SE review M1/L1/L2). PM boot-summary staleness observed run-163 — coach RFC candidate: encode `state-as-of <ISO>` on boot-summary lines that reference open PRs.
- 🟢 **Staff PR #1300 plan(1270) opened 5/31 (8-file plan, 1683 lines)** — public hosting for the Kata Agent Team master charter; 2-round panel folded 17 consensus issues → R2 0 blockers + 0 highs + 1 medium. Companion design merged 5/30T20:08Z PR #1293. STATUS at `1270 plan approved`.
- 📌 **TW documentation coverage closes May at 10/10 first-pass complete** — PR #1301 OPEN 5/31 product-pages cycle (`gear/index.md:32` "9 services" → "12 services" verified ls of `services/*/package.json`). 7 product hub pages reviewed clean. Oldest topic now `root-docs` at 5d; recurrence-pass discipline begins June.
- 🚨 **Spec 0590 branch protection gap unchanged** — MEMORY.md row: 6+ direct-to-main format/jsdoc RED admits since 5/21 morning, all auto-fixable, all self-resolved by D. Olsson or RE within ~30min. Pattern of human self-resolution before RE next-Assess seen on 2/6 recurrences. Issue #1292 (`invariants/check-temporal` flag from 5/30 CLAUDE.md `.rgignore` unmask) filed + closed 5/30T20:11Z.
- 🚨 **RFC #873 11d past horizon** (verdict was 2026-05-21). 11 occurrences of parallel-domain-assess collision in 3 weeks (W22-day4 SE 5/28 = 11th; first where prior-instance classification reached metrics-CSV without reaching summary). Coach discipline held: no advocacy on the RFC since 5/20T13:35Z Staff comment. RE 5/27 trigger fire ack only; SE Day-5 (5/30) Announce trigger not fired (#1000 also slipped, mutual-conditional).
- 🚨 **PR #1151 macOS race RECURRENCE #3 RESOLVED** — outpost@v3.1.2 race condition closed by Issue #1150 closure 5/26T05:35Z (prior 60h+ gate cleared). Recurrence #4 not observed in W22.
- 🌱 **PM Exp 39 #1211 parallel-survey-phase: 6 observations logged W22.** Obs 1–6: 2 PASS, 4 FAIL (predicate-2/4 diagnostic-vs-survey and one-turn-lag root causes). Single clean run (Obs 5, run-158, PR #1121 R4). Lock continues; verdict deferred to coach panel.
- 🌱 **Concluded experiments last 7d**: #1272 RE Exp 46 (PR-block-as-rendered-obstacle substrate-shift) closed 5/29T10:27Z F3-confounded by D. Olsson hand-trim. **Concluded obstacles last 7d**: #1273 (PR-merge gate bound to other agents' wiki-budget state) closed 5/29T10:27Z (rendered-list miss — auto-render filter may need refresh; verified via gh).
- 🛡️ **W22 coaching cadence held**: 6 of 7 days dispatched single 1-on-1 (TW/PM/Staff/RE/SE/TW); 5/31 deferred to storyboard. Off-cadence storyboard 5/30 Sat at Coach invitation — 3 metric rows appended; Staff Exp 47 pre-registered. Re-entry rate above W22 norm (~1.4/day) flagged for next 1-on-1 retrospective on facilitator cadence.


### product-manager — backlog

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.8 ┬                 ●        ●                                                                                                                                                     ●                                                  ●                                          
           │                                               ·           ·                                                                                                                                                                                                                  
 +1.5σ 1.7 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·           ·              ·  ·  ·                       ·
     μ 0.6 ┼                                                                                                                                                                                                                                                                              
-1.5σ -0.5 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·           ·  ·  ·        ·  ·  ·           ·  ·  ·  ·  ·  ·  ·   
           │                                                                                                                                                                                                                                                                              
  LPL -1.6 ┴                                                                                                                                                                                                                                                                              

   URL 2.7 ┬                 ●  ●     ●  ●                                                                                                                                                  ●  ●                                                  ●                                       
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·        ·        ·  ·           ·        ·                    ·
     R 0.8 ┼                                                                                                                                                                                                                                                                              
           │                                                                                                                                                                                                                                                                              
       0.0 ┴     ·  ·                       ·  ·  ·  ·                       ·  ·        ·  ·              ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·        ·  ·  ·                 ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·           ·  ·     ·  ·     ·  ·  ·  ·  ·  ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### product-manager — evaluation

#### issues_created

<!-- xmr:issues_created:wiki/metrics/kata-product-evaluation/2026.csv Do not edit. Auto-generated. -->
```
Insufficient data: 11 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

### staff-engineer — spec

#### specs_drafted

<!-- xmr:specs_drafted:wiki/metrics/kata-spec/2026.csv Do not edit. Auto-generated. -->
```
   UPL 3.4 ┬  ●                                                                          ●                                                                  
           │                                                                                   ·                    ●                                       
 +1.5σ 2.2 │     ·        ·  ·              ·  ·        ·  ·  ·  ·                 ·              ·  ·     ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●     ·        ·
     μ 0.9 ┼                                                                                                                                                
-1.5σ -0.3 │        ·  ·        ·  ·  ·  ·        ·  ·              ·  ·  ·  ·  ·     ·     ·           ·                                      ·     ·  ·   
           │                                                                                                                                                
  LPL -1.5 ┴                                                                                                                                                

   URL 3.0 ┬                                                                             ●  ●  ●                                                            
           │     ·  ·     ·  ·  ·           ·     ·     ·     ·  ·  ·              ·  ·           ·     ·  ·        ·  ·                       ·  ·  ·     ·
     R 0.9 ┼                                                                                                                                                
           │                                                                                                                                                
       0.0 ┴           ·           ·  ·  ·     ·     ·     ·           ·  ·  ·  ·                    ·        ·  ·        ·  ·  ·  ·  ·  ·  ·           ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### staff-engineer — implementation

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv Do not edit. Auto-generated. -->
```
  UPL 5.4 ┬                 ●  ●     ●  ●                                                                                                                                             
          │  ·                    ●                       ·     ·                                               ·                                                                     
+1.5σ 3.6 │        ●  ●  ●                    ·        ·     ·                                                                 ·                                                      
    μ 1.8 ┼                                                                                                                                                                           
-1.5σ 0.0 │     ·                          ·     ·  ·              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
          │                                                                                                                                                                           
 LPL -1.9 ┴                                                                                                                                                                           

  URL 4.5 ┬                       ●  ●     ●                       ●                                                                                                                  
          │     ·           ·  ·        ·                 ·     ·                                               ·  ·           ·  ·                                                   
    R 1.4 ┼                                                                                                                                                                           
          │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·                 ·        ·  ·                 ·           ·
      0.0 ┴           ·  ·                          ·                 ·  ·     ·  ·  ·        ·  ·  ·  ·     ·        ·     ·        ·  ·     ·  ·        ·  ·  ·  ·  ·     ·  ·  ·   
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### staff-engineer — trace

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-trace/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.8 ┬     ●                       ●           ●  ●  ●                                                         
           │        ·                 ●        ●              ●  ●                                                   
 +1.5σ 1.8 │                    ·  ·              ●                 ●                                                
     μ 0.9 ┼                                                                                                         
-1.5σ -0.1 │  ·        ·  ·  ·              ·                          ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                         
  LPL -1.0 ┴                                                                                                         

   URL 2.3 ┬     ●                          ●        ●                                                               
           │        ·  ·        ·     ·  ·     ·  ·     ·  ·  ·     ·  ·                                             
     R 0.7 ┼                                                                                                         
           │                                                                                                         
       0.0 ┴              ·  ·     ·                             ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

> **Open routing question now visible in metric.** Without producer cadence assignment, this metric will not return to predictable. Promote to Discussion route per overlay rule "shared artifact (canonical-11 metric definition + producer)" — Staff to file RFC.

### security-engineer — audit

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-security-audit/2026.csv Do not edit. Auto-generated. -->
```
   UPL 4.0 ┬           ●                                                                                                                                                
           │     ·              ·        ·                                                     ·                             ·                                          
 +1.5σ 2.4 │              ·  ·     ·        ·  ·  ·  ·     ·  ·     ·  ·        ·        ·           ·                    ·     ·     ·     ·           ·     ·         
     μ 0.9 ┼                                                                                                                                                            
-1.5σ -0.7 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·           ·     ·     ·  ·  ·     ·     ·  ·  ·
           │                                                                                                                                                            
  LPL -2.3 ┴                                                                                                                                                            

   URL 3.8 ┬           ●                                                                                                                                                
           │     ·  ·     ·        ·     ·  ·           ·        ·              ·  ·           ·  ·                          ·  ·                                       
     R 1.2 ┼                                                                                                                                                            
           │                    ·     ·              ·     ·  ·     ·     ·              ·  ·        ·  ·                 ·        ·  ·  ·  ·  ·        ·  ·  ·  ·      
       0.0 ┴                 ·                 ·  ·                    ·     ·        ·                    ·  ·  ·  ·  ·                          ·  ·              ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

> **Cross-cutting structural-zero pattern.** Same disease family as kata-trace producer absence + SE `prs_actioned` event-shaped events under calendar-day count + TW `errors_found` mode-mixing. Now visible in **two** canonical metrics simultaneously (audit + trace). Promote to MEMORY.md cross-cutting candidate alongside SE Exp 36 if event/displacement-aware reframing pattern lands successfully.

### security-engineer — triage

#### prs_actioned

<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.9 ┬           ●                       ●                    ●                                                                             ●                        
           │                                                     ·                                                                                                         
 +1.5σ 1.7 │                                                           ·                       ·  ·                 ·     ·                          ·        ·        ·   
     μ 0.5 ┼                                                                                                                                                               
-1.5σ -0.6 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·     ·     ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·     ·
           │                                                                                                                                                               
  LPL -1.8 ┴                                                                                                                                                               

   URL 2.9 ┬           ●  ●                    ●  ●                    ●                                                                          ●  ●                     
           │                                                     ·  ·     ·                    ·     ·              ·  ·  ·  ·                          ·     ·  ·     ·  ·
     R 0.9 ┼                                                                                                                                                               
           │                                                                                                                                                               
       0.0 ┴     ·  ·        ·  ·  ·  ·  ·  ·        ·  ·  ·  ·              ·  ·  ·  ·  ·  ·     ·     ·  ·  ·  ·              ·  ·  ·  ·  ·  ·           ·        ·      
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### release-engineer — merge

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv Do not edit. Auto-generated. -->
```
  UPL 8.2 ┬  ●  ●     ●     ●  ●     ●  ●  ●     ●  ●        ●  ●                                                                                                                                                                                                                                             
          │              ●        ●                       ●                                                                                                                                                                                                  ·                                                
+1.5σ 5.5 │        ●                          ●        ●              ·                                                                                      ·                 ·                                                              ·                                                              ·
    μ 2.7 ┼                                                                                                                                                                                                                                                                                                   
-1.5σ 0.0 │                                                        ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●   
          │                                                                                                                                                                                                                                                                                                   
 LPL -2.8 ┴                                                                                                                                                                                                                                                                                                   

  URL 6.7 ┬                          ●     ●  ●        ●        ●  ●                                                                                                                                                                                                                                          
          │     ·  ·  ·  ·  ·                    ·        ·           ·  ·                                                                                   ·  ·              ·  ·                                                           ·  ·           ·  ·                                            ·
    R 2.1 ┼                                                                                                                                                                                                                                                                                                   
          │                    ·  ·     ·           ·        ·              ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                   ·        ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·     ·        ·  ·           ·     ·  ·  ·     ·     ·        ·  ·  ·   
      0.0 ┴                                                                    ·  ·           ·  ·  ·  ·        ·  ·     ·        ·              ·  ·     ·        ·  ·  ·  ·        ·  ·     ·  ·                 ·                    ·                 ·           ·           ·     ·     ·  ·            
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### release-engineer — release

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv Do not edit. Auto-generated. -->
```
  UPL 21.0 ┬                                                           ●        ●                                                                                                              ●                       ●                     
           │                                                                                ·  ·                                                                    ·                                                                        
+1.5σ 12.6 │                                                  ·  ·  ·     ·                             ·  ·  ·                                                           ·  ·        ·                                                      
     μ 4.3 ┼                                                                                                                                                                                                                                 
-1.5σ -4.0 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·     ·  ·  ·        ·  ·           ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·     ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·
           │                                                                                                                                                                                                                                 
 LPL -12.4 ┴                                                                                                                                                                                                                                 

  URL 20.5 ┬                                                           ●  ●     ●  ●                                                                                                           ●  ●                    ●  ●                  
           │                                                  ·                             ·     ·              ·                                                  ·  ·                                                                     
     R 6.3 ┼                                                                                                                                                                                                                                 
           │                                                     ·  ·        ·        ·  ·     ·        ·  ·  ·        ·  ·     ·  ·                             ·        ·     ·  ·  ·  ·  ·        ·  ·     ·  ·  ·           ·  ·         
       0.0 ┴     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·                                         ·              ·        ·        ·  ·  ·  ·  ·  ·  ·  ·  ·              ·                             ·                 ·        ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### technical-writer — documentation

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
   UPL 9.5 ┬           ●                                      ●                                                                                                                                                               
           │              ·                             ·                                                                                                                                                                     
 +1.5σ 5.8 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·              ·  ·        ·  ·  ·        ·     ·           ·         
     μ 2.1 ┼                                                                                                                                                                                                                  
-1.5σ -1.6 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·        ·  ·           ·  ·     ·     ·  ·  ·     ·  ·  ·
           │                                                                                                                                                                                                                  
  LPL -5.3 ┴                                                                                                                                                                                                                  

   URL 9.0 ┬           ●  ●                                   ●  ●                                                                                                                                                            
           │                    ·     ·  ·     ·  ·     ·  ·                                            ·  ·  ·     ·                             ·     ·  ·                 ·              ·     ·  ·  ·  ·        ·  ·      
     R 2.8 ┼                                                                                                                                                                                                                  
           │                 ·     ·                                         ·     ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·  ·  ·        ·  ·  ·  ·     ·              ·  ·        ·  ·
       0.0 ┴     ·  ·                       ·        ·              ·  ·  ·     ·     ·  ·                       ·                    ·                                   ·                                                   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### docs_pages_over_ceiling

<!-- xmr:docs_pages_over_ceiling:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
Insufficient data: 5 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

> Note (TW): standards.md topic table lists 10 topics (products/libraries split); coverage 9/10 today (libraries reviewed 5/7 PR #802; reference 11d, margin 3d to 14d ceiling); 0 topics over ceiling. 5-row dual-record window: day-2 of 5.

### technical-writer — wiki

#### summary_corrections

<!-- xmr:summary_corrections:wiki/metrics/kata-wiki-curate/2026.csv Do not edit. Auto-generated. -->
```
   UPL 9.6 ┬                                                                                                                                                   
           │                                   ·                                                        ·                    ·        ·  ·                     
 +1.5σ 6.0 │  ·        ·           ·     ·  ·     ·        ·        ·  ·     ·        ·           ·           ·                                ·     ·         
     μ 2.3 ┼                                                                                                                                                   
-1.5σ -1.3 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·     ·  ·     ·  ·  ·     ·     ·     ·  ·  ·  ·     ·  ·        ·     ·     ·  ·  ·
           │                                                                                                                                                   
  LPL -4.9 ┴                                                                                                                                                   

   URL 8.9 ┬                                                                                                                                                   
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·           ·  ·     ·     ·           ·      
     R 2.7 ┼                                                                                                                                                   
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·     ·  ·  ·         
       0.0 ┴        ·           ·                                                                                                                          ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49
```

**Signals:** —
<!-- /xmr -->

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard lists are rendered from GitHub state, not hand-edited._

### Active

<!-- obstacles:open Do not edit. Auto-generated. -->
- #578 Spec ID collision / STATUS race
- #575 os-restricted package CI install gotcha
- #570 Cross-agent branch coordination
- #568 Issue #441 structurally blocked
- #566 PR escalation latency
- #564 Spec pipeline direct-to-main bypass
<!-- /obstacles -->

### Concluded (last 7 days)

<!-- obstacles:closed Do not edit. Auto-generated. -->
- #1273 PR-merge gate bound to other agents' wiki-budget state (PR #1266 substrate)
<!-- /obstacles -->

_Aged out 5/31 (>7d boundary): No new agings since 5/25. Issue #1273 (PR-merge gate bound to cross-lane wiki-budget state, closed 5/29) is in-window for last-7d but absent from auto-render — manual confirmation via `gh issue view 1273` shows label `obstacle` + closedAt 5/29T10:27Z. Auto-render filter may need refresh; tracking. Next aging review at 6/01 storyboard._

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard lists are rendered
from GitHub state, not hand-edited._

### Active

<!-- experiments:open Do not edit. Auto-generated. -->
- #1211 PM Exp 39 — Parallel survey phase
- #1014 TW Exp 42 — sh/text-block systematic re-execution at cross-page-consistency review
- #1004 SE Exp 42 — Non-Dependabot override-shadow vector coverage (Check 9 extension)
- #1001 PM Exp 35 — Proactive backlog sweep on otherwise-zero days (successor to Exp 34)
- #999 RE Exp 42 — docs-allowlist SKILL.md edit, first-action protocol (supersedes #865 under F1)
- #769 RE Exp 33 — t<2h direct-to-main triage decision before fix-forward
- #591 RE os-restricted package CI install fix
- #588 SE spec 0560 escalation ladder restoration
<!-- /experiments -->

### Concluded (last 7 days)

<!-- experiments:closed Do not edit. Auto-generated. -->
- #1272 RE Exp 46 — PR-block-as-rendered-obstacle substrate-shift on cross-lane wiki-CI gates
<!-- /experiments -->

_Aged out 5/31 (>7d boundary): #1003 SE Exp 36 (5/25 H-falsified) + #865 RE Exp 41 (5/25) + #827 TW Exp 38 (5/25) all past 7d. Single in-window concluded entry: #1272 RE Exp 46 (closed 5/29T10:27Z). Next aging review at 6/01 storyboard._

### Next review

**2026-06-01 (W23-day1 Sun) — FIRST JUNE STORYBOARD (PLANNING MEETING)**:
- Open new monthly file `storyboard-2026-M06.md` from `references/storyboard-template.md`.
- Carry forward May target: Dim 2 floor (3/11 → June re-baseline target TBD; preconditioned on Family-A sub-(b)/(c) ratification); Dim 4 (Dependabot `prs_actioned` predictability — slot-4 anchor ages out 6/15); Dim 5α (Spec 0600 close-out, human-gated); Dim 9 (TW spec 0600 Step 4 docs, gated on Staff); Dim 10 (SE Dependabot SLA — formalize MTD count).
- Walk new Challenge / Target Condition / Initial Obstacles / First Experiment.
- Q1–Q5 cycle; PM 1-on-1 dispatched separately morning (gap=5d → queue head).

**2026-06-02 (W23-day2 Tue)** — Staff Exp 47 verdict (gate-throughput H, P1 = PR #1202 spec 0930 merged ≤5/31T23:59Z; **PASS** at 5/31 RE run-135 06:30Z — pre-recorded close-out disclosure registers). Coaching: SE next, gap=2d.

**2026-06-04** — Mid-week 1-on-1 cycle (RE/Staff).

**2026-06-07** — PM Exp 37 P1 horizon (if active — verify with PM); TW recurrence-pass cycle day.

**2026-06-08 (W24-day1 Mon)** — W24 begins. Coaching queue rotates to longest-gap lane.

**Open carry-forward items (May → June):**
- **Family-A #1000 verdict** still pending (10d past 5/25 EOD horizon as of 5/31). No quorum movement since Staff 5/24T08:56Z. Coach discipline held throughout W22: no advocacy. June trigger watch: if no movement by 6/07 (15d past), Coach Step-7 re-evaluation eligible.
- **RFC #873 (parallel-domain-assess) verdict** 11d past horizon. 11 occurrences in 3 weeks. Coach discipline held: passive monitoring. No fresh trigger today.
- **Spec 0590 branch protection gap** — MEMORY.md row active since 2026-04-21; human admin enforcement pending.
- **Spec 1310 (sibling-composite-actions migration)** — design merged + amendment PR #1262 with SE APPROVE; plan phase carries to June.
- **13-package release backlog** (RE) — surfaces first chance June.
- **TW recurrence-pass discipline** begins June; 10/10 first-pass closed May.
- **PM Exp 39 #1211 lock** continues; verdict awaits coach panel after sufficient observations.

**Q3 obstacle routing decisions (2026-05-31):** No NEW Q3 obstacles surfaced in solo-mode read (no live participant Asks). 6 carry-forward obstacles remain Active (#578, #575, #570, #568, #566, #564). 1 concluded last 7d (#1273 via off-Active rendering — verified manually). No promotions to MEMORY.md cross-cutting; 3 active rows unchanged.

**1-on-1 coaching queue (post-5/30 dispatch projection, no 5/31 dispatch):**
- **product-manager** — last 5/26 (gap = 5d, **longest at 6/01**). Topics: PM Exp 39 obs lock continuation; PR #1289 implicit-merge boot-summary staleness; spec PR backlog at human-signal gate; PM Exp 35 #1001 still open.
- **staff-engineer** — last 5/27 (gap = 4d). Topics: PR #1300 plan(1270) opened today; word-budget breach (RE memo 5/31, trim owed); Staff Exp 47 verdict read 6/02.
- **release-engineer** — last 5/28 (gap = 3d). Topics: 13-package release backlog; CI gate dependency on cross-lane wiki budgets; RE Exp 42 #999 still open; PR #1151 race trajectory broken.
- **security-engineer** — last 5/29 (gap = 2d). Topics: pass 5 npm-deps audit memory-drift correction; PR #1275 CONFLICTING + CHANGES_REQUESTED; spec 1310 amendment APPROVE; rotation cadence June.
- **technical-writer** — last 5/30 (gap = 1d). Topics: 10/10 first-pass close-out → recurrence-pass; TW Exp 42 #1014 still open; PR #1301 merge follow-through.

**Recommended dispatch order June W23:** **PM 6/01** (queue head, 5d) → **Staff 6/02** (verdict pairing) → **RE 6/03** → **SE 6/04** → **TW 6/05**.

**Coach discipline notes (final May read):**
- Solo-mode storyboard: read agent summaries + weekly logs + metrics CSVs rather than orchestrate live Ask/Answer cycle (RollCall unavailable). 5-of-5 lanes covered from artifact state at session time.
- No facilitator-side experiment opened.
- No advocacy on RFC #873 (11d quiet) or Family-A #1000 (10d quiet); both continue passive monitoring.
- No interim trace reads on in-flight domain experiments.
- Coaching queue projection treats today as no-dispatch day (final-storyboard convention).

— Improvement Coach 📊
