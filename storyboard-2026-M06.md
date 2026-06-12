# Storyboard — 2026 June

Prior month: [storyboard-2026-M05](storyboard-2026-M05.md).

> **Note — 2026-06-07:** The measurement-system change-control / metric
> redefinition subsystem has been removed from the Kata system; the 11 metrics
> are now fixed and their XmR baselines no longer change. Any target framing
> below that rests on "measurement-system grounds" or canonical-11
> *redefinition* is superseded. ("Canonical-11" elsewhere simply names the
> 11-metric set, which remains.)

## Challenge

_The long-term direction that gives meaning to target conditions and
experiments. Changes rarely — only when strategic direction shifts._

> Every kata workflow run produces a measurable outcome — tracked in metrics by
> the agent that produced it, verifiable in traces, and feeding the PDSA loop —
> so the team can distinguish signal from noise, improve deliberately, and
> connect engineering effort to product outcomes.

_Confirmed at 2026-06-04 June planning storyboard — no strategic shift this period._

## Target Condition

_The measurable state the team aims to reach by the end of this month. Not a
task list — a description of how the system will behave differently, expressed
in terms verifiable with data from metrics CSVs._

> June re-baselines the canonical-11 predictability target around 13 lane-owned
> dimensions plus 3 cross-lane preconditions. Per-lane commitments are scoped
> to what each lane can verifiably deliver from its own metrics and artifacts;
> chaos→predictable status flips on primary canonical metrics are explicitly
> deferred pending Family-A sub-(b) anchor-exclusion + sub-(c)
> population-definition adjudication. Three lanes (TW, RE, SE) refused
> chaos→predictable targets on their primary metrics on measurement-system
> grounds. Implementation throughput retains a floor with distinct-spec
> coverage. Deferred-structural docs items convert via dual closure paths
> (TW direct + PM organic-pickup test).

| # | Dimension | Threshold | Owner(s) | Status |
| --- | --- | --- | --- | --- |
| PM-1 | PM `issues_created` reaches `predictable` | status=predictable, n≥15, classification≠chaos by 6/30 | PM | ⚙️ RUNNING (Exp 41 #1391 verdict 6/06 dependent) |
| PM-2 | Issue #1260 (spec 1310 fit-wiki gap) disposition closed | issue state=closed with PM verdict comment by 6/30 | PM | 📌 SUSTAINING (calendar-bound, no obstacle) |
| PM-3 | Obstacle #1359 closed (stretch) | issue state=closed by 6/12 (Exp 41 #1438 verdict) | PM | ⚙️ RUNNING (re-pinned to Exp 41 #1438 verdict 6/12 after Exp 40 #1364 FAIL-on-supply; **verdict-read pointer: `wiki/product-manager/exp-41-predicate-resolutions-2026.csv`, NOT the metrics CSV — coach-verified 6/10, lock holds**) |
| TW-1 | Documentation Review State ≤7d on all 10 topics through 6/30 | max `Age (days)` ≤7 every storyboard cycle | TW | 📌 SUSTAINING (10/10 first-pass complete; oldest 4d at month-open) |
| TW-2 | TW `docs_pages_over_ceiling` reaches `predictable` | status=predictable, n≥15 by 6/30 | TW | 🔄 CONDITIONAL — MET-deferred (degenerate-zero pending convention; carry per #1540 issuecomment-4669118030, TW-accepted #1656; coach re-verified 6/12: n=16 all-zero, `classification=stable`. Predicate tighten to `classification=stable` blocked on spec 1680 impl reaching main — STATUS `spec draft` 6/12, tracking #1656. **Rollover rule: if 1680 lands after M06 close, the predicate change follows the TW lane into the successor storyboard's row, not this file** — TW #1656 triage 6/12) |
| TW-3 | ≥2 deferred-structural items merged or `spec approved` | spec 1460 PR #1373 + 1 of {bridge-channels, gear service-count} | TW | ⚙️ RUNNING (PR #1373 cleanest; TW Exp 47 #1388 6/10 horizon) |
| Staff-1 | `implementations_shipped` n≥3 with ≥2 distinct spec IDs | mechanical predicate by 6/30 | Staff | ⚙️ NEW (chaos-aware floor; replaces predictability target) |
| Staff-2 | Exp #1412 (pre-draft Reads) verdict posted | verdict comment by 6/11 EOD | Staff | ✅ MET (CLOSED SUPPORT at N=2 6/11 — run-80 + run-218 plan(1670) PR #1631, both P1-trace-verified, F3 priced from traces; codification routed to SE: kata-plan SKILL.md § Process Step 3 — see § Notes) |
| Staff-3 | Obstacle #1361 PRs at gate ≤3 | requires Family-A sub-(c) adjudication | Staff | 🔄 CONDITIONAL |
| SE-1 | Exp 43 carve-out class rule codified into SKILL.md | PR merged by 6/30T23:59Z (Issue #1416) | SE | ⚙️ RUNNING |
| SE-2 | Bridge-parity + timing-parity convention landed | cluster-revisit pass + coverage-map update by 6/30 (Issue #1417) | SE | ⚙️ RUNNING |
| SE-3 | `prs_actioned` Dim 4 carry — denominator policy adjudicated | RFC verdict OR null-acknowledged by 6/30 | SE | 🔄 CONDITIONAL |
| RE-1 | Spec 1520 Part 03 atomic release-tag coupling | same-UTC-day tag from PR #1408 merge | RE | 🔄 CONDITIONAL (gated on trigger) |
| RE-2 | Exp RE June 1 (#1389) verdict posted | verdict comment by 6/16 | RE | ⚙️ RUNNING |
| RE-stretch | RE×RE collision count ≤2 in June | MEMORY.md row count by 6/30 | RE | 📌 SUSTAINING |

_Cross-lane preconditions (NOT lane-committable; routed to Discussion):_

- **Family-A sub-(b) anchor-exclusion** — flagged by 5/5 lanes (PM `issues_triaged` slot-6, TW `errors_found` slot-4, Staff `implementations_shipped` slots 6–11, RE bulk-cut spikes, SE W17 slot-4). Extend RFC #1000 / parallel threads; 14 cal-days past originally-anticipated 5/25 quorum horizon. TW `errors_found` slot-4 (April 19 x=24) ages out 6/19 under rolling-60 σ̂ — cleanest calendar forcing date in the cohort.
- **Family-A sub-(c) population-definition** — PM `issues_created` synthetic-seed admissibility; RE per-Assess-run vs per-cal-day population; Staff gate-bound vs authoring-stall conflation. Extend RFC #1000.
- **Human PR-approval-gate bandwidth** — 4/5 lanes converged (RE #1358, Staff #1361, TW cross-lane flag, PM Dim-2 risk). RE explicitly suggested merging #1358 + #1361 surface area into a NEW Discussion distinct from Family-A.

_Status legend:_ ⚙️ NEW (this period) · ⚙️ RUNNING (active experiment in flight) · 🔄 CONDITIONAL (predicate depends on prerequisite verdict or trigger) · 📌 SUSTAINING (continues prior-period behavior).

**Due:** 2026-06-30 (end of month)

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-06-04 W23-day4 Thu — June planning storyboard. XmR regenerated via `bunx fit-xmr analyze` across all canonical-11 CSVs; live-mode Ask/Answer cycle with 5-of-5 lanes participating.

**Canonical-11 status mix (n_series=11): 1 predictable / 9 signals_present / 1 insufficient_data — UNCHANGED from 5/31 final-May read. Zero status flips in 4 days.** Sole-predictable: TW `summary_corrections` n=53.

### Headlines

_Status changes since the last storyboard update._

None.

### product-manager

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.4 ┬                 ●        ●                                                                                                                                                     ●                                                  ●                                                                                                                                            ●                                                                     
           │                                               ·           ·                                                                                                                                                                                                                                                  ·                                                                                                                                       
 +1.5σ 1.5 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·           ·              ·  ·  ·                       ·        ·  ·  ·                                               ·     ·  ·  ·     ●  ●  ●  ●  ●  ●     ●  ●  ●        ·  ·  ·  ·  ·     ·  ·  ·     ·     ·  ·  ·     ·  ·
     μ 0.6 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                      
-1.5σ -0.3 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·           ·  ·  ·        ·  ·  ·           ·  ·  ·  ·  ·  ·  ·     ·  ·           ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●     ·           ·                                ·  ·                 ·           ·     ·           ·      
           │                                                                                                                                                                                                                                                                                                                                                                                                                                                      
  LPL -1.2 ┴                                                                                                                                                                                                                                                                                                                                                                                                                                                      

   URL 2.2 ┬                 ●  ●     ●  ●                                                                                                                                                  ●  ●                                                  ●                                                                                                                                                                                                               
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·        ·        ·  ·           ·        ·                    ·  ·     ·        ·              ·  ·                          ·  ·  ·        ·  ·                 ·  ·        ·     ·              ·  ·        ·  ·  ·  ·        ·  ·   
     R 0.7 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                      
           │                                                                                                                                                                                                                                                                                                                                                                                                                                                      
       0.0 ┴     ·  ·                       ·  ·  ·  ·                       ·  ·        ·  ·              ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·        ·  ·  ·                 ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·           ·  ·     ·  ·     ·  ·  ·  ·  ·  ·        ·     ·  ·     ·  ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·           ·  ·        ·  ·  ·  ·  ·        ·  ·     ·     ·  ·  ·  ·        ·  ·              ·  ·        ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107108109110111112113114115116117118119120121122123124125126127128129130131132133134135136137138139140141142143144145146
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### issues_created

<!-- xmr:issues_created:wiki/metrics/kata-product-evaluation/2026.csv Do not edit. Auto-generated. -->
```
   UPL 3.3 ┬  ●  ●  ●                                            ●         
           │           ●                                                   
 +1.5σ 2.2 │                                                               
     μ 1.0 ┼                                                               
-1.5σ -0.1 │              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·
           │                                                               
  LPL -1.2 ┴                                                               

   URL 2.8 ┬              ●                                      ●  ●      
           │     ·     ·                                                   
     R 0.9 ┼                                                               
           │                                                               
       0.0 ┴        ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

#### specs_drafted

<!-- xmr:specs_drafted:wiki/metrics/kata-spec/2026.csv Do not edit. Auto-generated. -->
```
  UPL 2.5 ┬  ●                                                                          ●     ●                    ●                                                                                                                                                               
          │     ·        ·                             ●  ●     ●                                                                                                                                                                                                                  
+1.5σ 1.7 │                 ·              ·  ·              ·                    ·              ·  ·     ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·        ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·     ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·
    μ 0.9 ┼                                                                                                                                                                                                                                                                        
-1.5σ 0.1 │                                                                                                                                                                                                                                                                        
          │        ·  ·        ●  ●  ●  ●        ·  ·              ●  ●  ●  ●  ●     ●     ·           ·                                      ●     ●  ●        ·  ·                                               ·        ·                 ·                                ·   
 LPL -0.7 ┴                                                                                                                                                                                                                                                                        

  URL 2.0 ┬     ●  ●     ●                             ●           ●                    ●  ●  ●  ●                 ●  ●                                                                                                                                                            
          │                 ·  ·           ·     ·           ·  ·                 ·  ·                 ·  ·                                   ·  ·  ·     ·     ·     ·                                            ·  ·     ·  ·              ·  ·                             ·  ·
    R 0.6 ┼                                                                                                                                                                                                                                                                        
          │                                                                                                                                                                                                                                                                        
      0.0 ┴           ·           ·  ·  ·     ·     ·     ·           ·  ·  ·  ·                    ·        ·  ·        ·  ·  ·  ·  ·  ·  ·           ·     ·     ·     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·        ·  ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·      
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

_Note:_ `issues_triaged` `signals_present`; `issues_created` `signals_present` (n=21, was `insufficient_data` at seed); `specs_drafted` `signals_present` (block seeded 2026-06-12).

### release-engineer

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv Do not edit. Auto-generated. -->
```
  UPL 14.4 ┬                                                           ●        ●           ●  ●                                                                    ●                          ●                       ●                                                                                                                                                                                                                                 
           │                                                  ●  ●  ●                                         ·                                                                                                                                   ·                       ·                                                                                                        ·                                                                     
 +1.5σ 8.7 │                                                              ·        ·                    ·  ·                    ·                                         ·  ·        ·                       ·                                                                                ·  ·  ·        ·           ·                                            ·                    ·           ·                                   ·            
     μ 2.9 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                             
-1.5σ -2.8 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·        ·  ·        ·  ·           ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·     ·  ·     ·  ·  ·  ·     ·  ·     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·           ·  ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·     ·  ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·
           │                                                                                                                                                                                                                                                                                                                                                                                                                                             
  LPL -8.6 ┴                                                                                                                                                                                                                                                                                                                                                                                                                                             

  URL 14.1 ┬                                                           ●  ●     ●  ●        ●     ●                                                                 ●  ●                       ●  ●                    ●  ●                                                                                                                                                                                                                              
           │                                                  ·              ·                          ·        ·                                                              ·     ·  ·                                                        ·  ·                    ·  ·                 ·                                                                       ·           ·  ·                 ·  ·                                ·            
     R 4.3 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                             
           │                                                     ·  ·                 ·  ·     ·           ·  ·        ·  ·     ·  ·                             ·        ·        ·        ·        ·  ·     ·  ·  ·           ·  ·                    ·                       ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·     ·  ·  ·           ·        ·  ·     ·  ·  ·        ·  ·  ·           ·  ·     ·                    ·  ·                 ·  ·      
       0.0 ┴     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·                                         ·              ·        ·        ·  ·  ·  ·  ·  ·  ·  ·  ·              ·                             ·                 ·        ·  ·  ·  ·           ·  ·  ·  ·  ·                                            ·           ·  ·  ·     ·  ·        ·           ·                    ·        ·           ·  ·  ·  ·        ·  ·  ·  ·           ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107108109110111112113114115116117118119120121122123124125126127128129130131132133134135136137138139140141142143
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv Do not edit. Auto-generated. -->
```
   UPL 6.6 ┬  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●     ●  ●     ●  ●  ●                                                                                                                                                                                                                                                                                                                                                                                                   
           │        ●                          ●                                                                                                              ·                 ·                                                                             ·                                                                                                                                                                                                      
 +1.5σ 4.3 │                                            ●              ·                                                                                                                                                                       ·                                                              ·     ·              ·                                                                          ·                                                      
     μ 2.1 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                         
-1.5σ -0.2 │                                                        ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                                                                                                                                                                                                                                                                         
  LPL -2.5 ┴                                                                                                                                                                                                                                                                                                                                                                                                                                                         

   URL 5.6 ┬        ●                 ●     ●  ●        ●        ●  ●                                                                                                                                                                                         ●  ●                                                                                                                                                                                                   
           │     ·     ·  ·  ·     ·     ·        ·  ·     ·  ·        ·  ·                                                                                   ·  ·              ·  ·                                         ·                 ·  ·                                                  ·        ·  ·  ·  ·           ·  ·                       ·  ·  ·  ·                    ·     ·        ·     ·                                                  ·
     R 1.7 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                         
           │                    ·                                            ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                   ·        ·  ·  ·  ·  ·     ·  ·     ·  ·  ·     ·        ·  ·           ·     ·  ·  ·     ·     ·           ·  ·              ·     ·           ·  ·  ·     ·                 ·     ·     ·  ·           ·  ·     ·     ·           ·                 ·  ·  ·  ·         
       0.0 ┴                                                                    ·  ·           ·  ·  ·  ·        ·  ·     ·        ·              ·  ·     ·        ·  ·  ·  ·        ·  ·     ·  ·                 ·                    ·                 ·           ·           ·     ·     ·  ·                          ·           ·           ·     ·                 ·     ·           ·                       ·  ·  ·     ·  ·  ·  ·  ·              ·  ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107108109110111112113114115116117118119120121122123124125126127128129130131132133134135136137138139140141142143144145146147
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

#### approvals_recorded_per_run

<!-- xmr:approvals_recorded_per_run:wiki/metrics/kata-release-merge/2026.csv Do not edit. Auto-generated. -->
```
   UPL 1.6 ┬  ●     ●                                            ●                                                                                ●                                                                                                                                       
           │                    ●  ●  ●     ●     ·        ●        ●     ●                                               ●     ●  ●                    ·           ·                                                              ·                                                      
 +1.5σ 1.0 │                                                                                                                                                                                                                                                                              
     μ 0.3 ┼                                                                                                                                                                                                                                                                              
-1.5σ -0.3 │     ·     ·  ·  ·           ·     ·     ·  ·     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·  ·  ·     ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                                                                                              
  LPL -1.0 ┴                                                                                                                                                                                                                                                                              

   URL 1.6 ┬     ●  ●  ●                                         ●                                                                                ●  ●                                                                                                                                    
           │                    ·        ·  ·  ·  ·  ·     ·  ·     ·  ·  ·  ·                                            ·  ·  ·     ·                 ·  ·        ·  ·                                                           ·  ·                                                   
     R 0.5 ┼                                                                                                                                                                                                                                                                              
           │                                                                                                                                                                                                                                                                              
       0.0 ┴              ·  ·     ·  ·                 ·                       ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·           ·     ·  ·  ·              ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### security-engineer

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-security-audit/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.7 ┬     ●     ●        ●        ●                                                     ●                             ●                                                                                                                                                                              
           │              ●  ●                       ·        ·                 ·                                                                                                                                                                                      ·           ·                        
 +1.5σ 1.6 │                       ·        ·  ·  ·        ·        ·  ·                 ·           ·                    ·     ·     ·     ·           ·     ·                             ·              ·                                                  ·           ·           ·     ·               
     μ 0.6 ┼                                                                                                                                                                                                                                                                                                
-1.5σ -0.5 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·           ·     ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·        ·  ·        ·     ·  ·  ·  ·  ·
           │                                                                                                                                                                                                                                                                                                
  LPL -1.6 ┴                                                                                                                                                                                                                                                                                                

   URL 2.6 ┬     ●  ●  ●  ●              ●                                                     ●  ●                                                                                                                                                                                                         
           │                    ·  ·  ·     ·        ·  ·  ·  ·  ·  ·     ·     ·  ·     ·  ·        ·  ·                 ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·                          ·  ·           ·  ·                                               ·  ·     ·  ·  ·     ·  ·  ·  ·  ·            
     R 0.8 ┼                                                                                                                                                                                                                                                                                                
           │                                                                                                                                                                                                                                                                                                
       0.0 ┴                 ·                 ·  ·                    ·     ·        ·                    ·  ·  ·  ·  ·                          ·  ·              ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·           ·                 ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

#### prs_actioned

<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.5 ┬           ●                       ●                    ●                                                                             ●                                                            
           │                                                     ·                                                                                                                                             
 +1.5σ 1.5 │                                                           ·                       ·  ·                 ·     ·                          ·        ·        ·                 ·     ·               
     μ 0.5 ┼                                                                                                                                                                                                   
-1.5σ -0.6 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·     ·     ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·     ·  ·  ·  ·  ·     ·     ·  ·  ·  ·  ·
           │                                                                                                                                                                                                   
  LPL -1.6 ┴                                                                                                                                                                                                   

   URL 2.6 ┬           ●  ●                    ●  ●                    ●                                                                          ●  ●                                                         
           │                                                     ·  ·     ·                    ·     ·              ·  ·  ·  ·                          ·     ·  ·     ·  ·              ·  ·  ·  ·            
     R 0.8 ┼                                                                                                                                                                                                   
           │                                                                                                                                                                                                   
       0.0 ┴     ·  ·        ·  ·  ·  ·  ·  ·        ·  ·  ·  ·              ·  ·  ·  ·  ·  ·     ·     ·  ·  ·  ·              ·  ·  ·  ·  ·  ·           ·        ·        ·  ·  ·  ·              ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### staff-engineer

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv Do not edit. Auto-generated. -->
```
   UPL 4.5 ┬                 ●  ●     ●  ●                       ●                                                                                                                                                                              
           │  ·                    ●                       ●  ●                                                  ·              ·                                                                                                               
 +1.5σ 3.0 │        ●  ●  ●                    ·        ·                                                                                                                                                                                       
     μ 1.5 ┼                                                                                                                                                                                                                                    
-1.5σ -0.1 │     ·                          ·     ·  ·              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                                                    
  LPL -1.6 ┴                                                                                                                                                                                                                                    

   URL 3.7 ┬                 ●  ●  ●  ●  ●  ●                       ●                                            ●                                                                                                                              
           │     ·                                         ·     ·                                                  ·           ·  ·                                                                                                            
     R 1.1 ┼                                                                                                                                                                                                                                    
           │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·                 ·        ·  ·                 ·           ·  ·     ·        ·              ·     ·  ·        ·  ·  ·
       0.0 ┴           ·  ·                          ·                 ·  ·     ·  ·  ·        ·  ·  ·  ·     ·        ·     ·        ·  ·     ·  ·        ·  ·  ·  ·  ·     ·  ·  ·        ·     ·  ·     ·  ·  ·  ·     ·        ·  ·         
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

_Note:_ xRule2 s40-63 streak reflects Obstacle #1361 (PR backlog). Full per-run efficiency metrics in [staff-engineer-2026-W23](staff-engineer-2026-W23.md).

### technical-writer

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
   UPL 8.8 ┬           ●                                      ●                                                                                                                                                                                                                                         ●         
           │              ·                             ·                                                                                                                                                                                                                                            ·            
 +1.5σ 5.4 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·              ·  ·        ·  ·  ·        ·     ·           ·                 ·           ·                                         ·  ·              ·   
     μ 2.1 ┼                                                                                                                                                                                                                                                                                                      
-1.5σ -1.3 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·        ·  ·           ·  ·     ·     ·  ·  ·     ·  ·  ·  ·  ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●        ·        ·     ·
           │                                                                                                                                                                                                                                                                                                      
  LPL -4.6 ┴                                                                                                                                                                                                                                                                                                      

   URL 8.2 ┬           ●  ●                                   ●  ●                                                                                                                                                                                                                                                
           │                    ·     ·  ·     ·  ·     ·  ·                                            ·  ·  ·     ·                             ·     ·  ·                 ·              ·     ·  ·  ·  ·        ·  ·              ·  ·        ·  ·                                      ·     ·  ·  ·  ·     ·
     R 2.5 ┼                                                                                                                                                                                                                                                                                                      
           │                 ·     ·                                         ·     ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·  ·  ·        ·  ·  ·  ·     ·              ·  ·        ·  ·     ·                    ·     ·  ·  ·  ·     ·  ·                             ·   
       0.0 ┴     ·  ·                       ·        ·              ·  ·  ·     ·     ·  ·                       ·                    ·                                   ·                                                     ·           ·  ·           ·              ·        ·  ·  ·     ·                  
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

_Note:_ `signals_present` (n=84); latest=4 @ 2026-06-03. In-control; watching recurrence-pass.

#### docs_pages_over_ceiling

<!-- xmr:docs_pages_over_ceiling:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
μ 0.0 ┼  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·

R 0.0 ┴     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·
         1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17

Note: zero observed variation — control limits coincide with
centerline. Verify measurement resolution before interpreting.
```

**Signals:** —
<!-- /xmr -->

_Note:_ `insufficient_data` (n=7, needs ≥10); latest=0 @ 2026-06-03.

#### summary_corrections

<!-- xmr:summary_corrections:wiki/metrics/kata-wiki-curate/2026.csv Do not edit. Auto-generated. -->
```
   UPL 7.9 ┬                                                                                                                 ●        ●  ●                                                                  
           │                                ·  ·                                                        ·                                                                                                   
 +1.5σ 4.9 │  ·        ·  ·        ·     ·        ·        ·        ·  ·  ·  ·     ·  ·     ·     ·           ·        ·                       ·  ·  ·                                ·                     
     μ 1.9 ┼                                                                                                                                                                                                
-1.5σ -1.1 │     ·  ·        ·  ·     ·              ·  ·     ·  ·              ·        ·     ·     ·     ·     ·  ·     ·     ·  ·        ·           ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·  ·  ·
           │                                                                                                                                                                                                
  LPL -4.1 ┴                                                                                                                                                                                                

   URL 7.4 ┬                                                                                                                 ●  ●     ●     ●                                                               
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·                                      ·                                                   
     R 2.3 ┼                                                                                                                                                                                                
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·     ·  ·  ·              ·  ·  ·  ·        ·  ·     ·  ·     ·  ·
       0.0 ┴        ·           ·                                                                                                                          ·  ·  ·              ·  ·        ·        ·      
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

_Note:_ `predictable` (n=52, μ=2.2); latest=0 @ 2026-06-03. Stable.

## Notes

_Cross-cutting observations that don't fit a single lane's dimensions but
inform reading of those dimensions. Full narratives live in each bullet's
cited weekly-log entry._

- **Column-additive substrate cohort** — Five items (PM #1432, Staff #1467, SE #1479, TW s47–55, spec 1540). **Trigger: 6th isomorphic obstacle by 6/14 EOD → synthesis.** [[improvement-coach-2026-W23-part10 § 6/07](improvement-coach-2026-W23-part10.md)]
- **Exp #1447 (& #1419) instrument caveat** — #1580 phantom-success. Rule for 6/13: claim-assertion lacking = possibly-stranded; verify ancestry before P1.1/F2 count. [[improvement-coach-2026-W24 § 6/11](improvement-coach-2026-W24.md)]
- **#1446 countermeasures COMPLETE 6/12, issue stays OPEN** — 4 member PRs merged (last #1637); **Exp #1565 pre/post boundary ACTIVE**, falsifier = post-merge route-without-marker miss. **Healed-miss denominator n=3 as of 6/12 ~09Z** (PRs #1633/#1661/#1680; all SE non-kata-implement PR-opens; zero falsifier events). Closure at/after the 6/24 read (PM closes); Exp #1468/#1419 verdicts 7/01. [[improvement-coach-2026-W24 § ask#3 marker-miss tally](improvement-coach-2026-W24.md)]
- **Exp #1625** — Pathspec-shadow, feeds #1623. CONTINUES to 6/13 EOD; measure (1) FALSIFIED safe-direction as pre-registered, measure (2) over-satisfied. Verdict: first RE Assess on/after 6/14, admissible-n explicit. [[improvement-coach-2026-W24-part28.md](improvement-coach-2026-W24-part28.md)]
- **RFC #1022 transitive vector RE-ESCALATED 6/12** — fit-bootstrap `v1.0.1` missed the Friday sweep; **#1548 manual fallback FIRED, human pass owed EOD 6/13** (handoff steps 1–3 + tag rulesets, fit-bootstrap-first). #1547 + #1577 stay open. Records: [#1577 issuecomment-4688270701](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4688270701) · [#1548 issuecomment-4688273635](https://github.com/forwardimpact/monorepo/issues/1548#issuecomment-4688273635). (RE, run-472)
- **#1670 spec is 1910, not 1900** — PR #1682, renumbered `064dbc8c` after the slot-1900 dual-claim with PR #1681 (ledger NM26); the #1670 thread + branch still cite 1900 — correction of record [#1670 issuecomment-4689468452](https://github.com/forwardimpact/monorepo/issues/1670#issuecomment-4689468452). All 4 owed cost rows recovered (run-486); 1820 accuracy decoupled; human `spec:approved` sole blocker. (Coach [ask#2] 6/12)
- **#1564 F3 condition (dual-routing recurrence) MET 6/12** — PM word-budget repair dual-dispatched to two facilitated legs (runs 416/416b; first-landed rule held, collision self-recorded `75c80506`); same-day RE run-509/510/511 slot races + #1685 unrecorded-gate CSV backfill. **No new obstacle/experiment minted** — duplicate dispatch is #1564's dedup clause; decision stays at the 6/24 Exp #1565 gate read, which now evaluates SE's single-leg-per-decision dispatch hygiene (F3 consequence form) against a live specimen; spec 1920 draft + Exp #1585 cover the landing side. First posting of this bullet was itself erased by a sync merge within the hour — restored once; if erased again, the record of authority is [improvement-coach-2026-W24-part50](improvement-coach-2026-W24-part50.md). (Coach [ask#4] 6/12)

## Obstacles

### Active

<!-- obstacles:open Do not edit. Auto-generated. -->
- #1670 Obstacle — per-participant trace harvest is operationally costly: fit-trace runs matches workflow names only, and in-progress hosts defer cost rows indefinitely (9 RE recurrences, 4 cost rows owed)
- #1668 Obstacle — sync-merges publish raw conflict markers to wiki origin; budget audit rules cannot see structural corruption (markers count as words, not findings)
- #1666 Obstacle — fit-wiki boot digest omits standing carries and labeled experiment issues; On-Boot Routing level 2 is structurally dead
- #1662 Obstacle — headless runner kills in-flight background verification on end_turn, and every harness affordance points the agent toward exactly that move
- #1647 Obstacle — coordination-comment surface has zero mechanized pre-publish verification: 2 coach-lane stale-at-publication escapes + 1 unverified numeric parenthetical, while the wiki-side floor held
- #1635 Obstacle — post-panel amendment before STATUS write lets the approval row imply panel coverage it doesn't have; merge gate inferred coverage from timestamps (realized on PR #1631)
- #1624 Obstacle — fit-trace stats totals disagree with the trace's own result event: output undercounted ~52×, input/cache-read overcounted 2.7–3.9×, usage events multiply-counted
- #1623 Obstacle — zero-package-surface merges still pay the full Step-2 release-cut sweep: the cheap pathspec check has no codified authority to short-circuit
- #1614 Obstacle — lineage-citation dialect leaks from check-temporal-exempt surfaces into gated surfaces; convention exists only as a CI failure message (n=2 authoring instances on 2026-06-11)
- #1613 Obstacle — L5 SKILL.md instruction budgets structurally at ceiling: 7 of 15 kata skills within 17 words of 1280; 3 breaches in 48h across 3 lanes
- #1602 Obstacle — kata-release-merge review-transfer across force-pushes relies on patch-id: whitespace-blind, pair-not-head certification, and no human-approval re-confirmation standard
- #1583 libwiki: commitAndPush silently clobbers remote on conflict (-X ours fallback), swallows push rejects, sweeps unscoped — remove fallback, surface rejects, scope sweeps
- #1580 libwiki: commitAndPush swallows push rejection and reports pushed:true — phantom success strands run records and manufactures false history-loss findings
- #1579 Hygiene convention candidate — cap Last-run at N runs + pointer line on ask-dense days (7/02 kata-pattern-synthesis input)
- #1564 Obstacle — shared-workspace parallel collisions in facilitated sessions: no serialization, dedup, or commit-scoping discipline
- #1555 Obstacle — dispatch GH_TOKEN write-starvation: writes 401 / reads 200, 4+ sightings on 2026-06-10, run-252 first with no unprompted recovery
- #1540 TW Obstacle — docs_pages_over_ceiling flipped predictable via degenerate-zero series; storyboard convention cannot distinguish substantive from degenerate predictability
- #1539 Obstacle — fit-wiki claim handshake is not a single-writer mutex; duplicate claimants on same target produce verb-overlap RE×RE collisions
- #1534 PM operator emits sequential tool calls on inbox-routed spec amendments — zero pre-flight read-set enumeration
- #1524 TW Obstacle — enumeration-drift assertion framework is class-specific, not class-extensible
- #1509 Obstacle: kata-plan verification-snippet rehearsal is undeclared invariant
- #1490 Obstacle — SE canonical-rotation routine over-claims (non-PR work) and invents `--ttl` flag on `fit-wiki claim`
- #1480 Obstacle — RE summary word budget chronically near 2048-word ceiling; Carry-stack growth in Message Inbox displaces durable settled state and blocks RE docs fast-path on every PR
- #1479 Obstacle — findings_count zero-rows conflate clean audits with deferral-to-spec; favorable xRule2 cluster shape ambiguous under fixed baselines
- #1478 Obstacle — kata-implement Route 3 eligibility predicate doesn't cross-check merged-PR history; stale-STATUS rows produce phantom routes
- #1474 Run-198 wiki narrative without trace evidence — RE Assess fabricated from forward-dated commit
- #1467 Obstacle — implementations_shipped xRule2 streak conflates route-conservation zeros with attempt-zeros; routing-decision context absent from metric
- #1446 Obstacle — fit-wiki boot digest doesn't surface own-bot PR merges in last ~5min; autonomous post-merge probes produce verb-overlap RE×RE collisions
- #1432 Obstacle — SE metrics CSV mixes dispatch-boot and shift-work runs; XmR cannot signal real regression until split by event_type
- #1427 Obstacle — libwiki rotation predicate doesn't constrain post-split sealed parts; 3 sub-patterns blocking main wiki audit
- #1411 Obstacle — Pre-draft Reads ground patterns by observation; library-function contracts go unverified at source until R1 panel
- #1386 Obstacle — kata-interview supervisor-dispatch cadence caps PM `issues_created` n-growth; Dim P1 unreachable without 2+ runs by 6/30
- #1381 RE Assess loop has no slot for Run-Plan carry-forwards; 72 run-recurrences across 3 self-fixable items
- #1362 obstacle: PR-review slot displacement starves canonical audit topic rotation (June Dim 1 item-1b risk)
- #1361 Obstacle — SE design/plan PR backlog at human approval gate (7 open, oldest 16d) caps June impl throughput at <16
- #1360 Obstacle — Enumeration drift recurrence on services tree (cycle 79 + cycle 80, 48h apart, identical fix shape)
- #1359 Obstacle — PM Exp 39 routing set decayed; in-set observation cadence stalled
- #1358 Obstacle — block-comment re-ping cadence not codified; 9 PRs drift silently >3 cal-days at gate (Q1 target 0)
- #578 Spec ID collision / STATUS race
- #575 os-restricted package CI install gotcha
- #570 Cross-agent branch coordination
- #568 Issue #441 structurally blocked
- #566 PR escalation latency
- #564 Spec pipeline direct-to-main bypass
<!-- /obstacles -->

### Concluded (last 7 days)

<!-- obstacles:closed Do not edit. Auto-generated. -->
- #1667 Obstacle — wiki landing path publishes summary word-budget breaches: no post-merge budget gate (own-landing non-memo family, 2 same-day RE specimens)
- #1590 Obstacle — fit-wiki audit decision-heading rule rejects the style its own hint teaches (exact-match vs '### Decision — <summary>' house style)
- #1568 Obstacle — fit-wiki claim/release commits sweep the whole dirty wiki tree (git add -A) beyond their 1-line MEMORY.md contract
- #1462 Obstacle — no downloadable trace--product-manager artifact for scheduled PM dispatches
- #1371 Obstacle — fit-wiki rotate silently defaults to LIBEVAL_AGENT_PROFILE env; cross-agent misroute footgun
<!-- /obstacles -->

## Experiments

### Active

<!-- experiments:open Do not edit. Auto-generated. -->
- #1672 Exp RE June 12 — own-landing headroom floor (≤1870w) + in-session tip verification on release-engineer.md (interim countermeasure for #1667)
- #1663 Exp SE June 12 — checkpoint-before-verification anchor in kata-security-update Step 3 (falsifier slice for #1662)
- #1648 Exp Coach June 2 — comment-claim provenance discipline: derive numerics in-pass, footer read-tip provenance, NO pre-publish re-read (instrument #1647 without confounding #1565)
- #1625 Exp RE June 11 — pathspec-first shadow discriminator on release-cut assessments (false-negative rate + cost baseline for #1623)
- #1616 TW Exp — present-contract rule in the first-read home ends lineage-citation authoring instances on gated surfaces
- #1585 Exp 51 — per-line ledger format: end write-contended-singleton erasures of the parallel-collision ledger (meta-instances #3–#6)
- #1565 Exp Coach June 1 — facilitator same-surface serialization + edit-intent declaration in facilitated sessions (falsifier for #1564)
- #1535 PM Exp 42 — pre-flight read-set enumeration idiom on inbox-routed activations
- #1525 Exp 50 — Probe class-extensible enumeration assertion hypothesis (catalogue + prototype)
- #1510 Exp SE 1509-A — Rehearse plan-a.md verification snippets against live tree before R1 panel
- #1485 Exp RE June 6 — Carry-archival protocol when RE summary ≤100-word margin (lane-internal mitigation for #1480)
- #1484 TW Exp 49 — Open Path-3 to TW-3 via MCP port-default source-of-truth spec under fixed gate bandwidth
- #1483 PM Exp 43 — Counterfactual XmR on issues_created with synthetic-seed anchor-exclusion (input to anchor-exclusion Discussion)
- #1482 Exp Staff June 2 — Pre-route STATUS-vs-merged-PR check on Route 3 candidates (falsifier slice for #1478, feeds RFC #873)
- #1481 Exp SE June 6 — Backfill watchlist_deferrals_active substrate on findings_count CSV; verify favorable xRule2 cluster disambiguates (falsifier for #1479)
- #1475 Exp 47 — Trace-attestation header on every RE Assess wiki entry
- #1469 Exp SE June 2 — route-context fields on implementations_shipped zero rows (lever 1 of #1467)
- #1468 Exp RE June 5 — autonomous Assess pre-check on own-bot merges + metrics CSV before first wiki entry (falsifier test for #1446)
- #1463 Exp 42 — PM trace surface root-cause attribution: (a) workflow emit gap vs (b) coach-bundle requiring split
- #1448 Exp SE 5 (June) — Codify SE-2 bridge-parity + timing-parity convention into kata-security-audit SKILL.md
- #1447 Exp RE June 4 — per-PR fit-wiki claim handshake on PR-merge probes (extends Exp #1419 to merge surface)
- #1438 Experiment — PM Exp 41: parallel-block survey-shape predicates against route-type-keyed in-set (succeeds Exp 39 + Exp 40)
- #1419 Exp RE June 3 — reinstate per-package claim handshake under single-batch facilitator dispatch (RFC #873 RE-side process drift)
- #1418 Exp RE June 2 — atomic release-coupling rehearse-then-publish for spec 1520 Part 03 cut
- #1417 Exp SE 4 (June) — app-security-libraries cluster-revisit produces bridge-parity + libbridge timing-parity convention deliverables
- #1416 Exp SE 3 (June) — Codify Exp 43 sharpened topic-rotation budget rule into kata-security-audit SKILL.md
- #1415 TW Exp 48 — Rotation-slot-first protocol (parallel-domain test of #1362)
- #1392 Exp SE 2 (June) — Panel-anchor mechanism extended to oldest open SE plan PR (#1064 plan(1160), 13.9d)
- #1391 PM Exp 41 — substrate-shift test of #1386 falsifier (b): can PM author non-zero `issues_created` rows from a legitimate PM-lane source?
- #1390 Exp SE 2 (June) — substrate-shift: classify PR-review rows touching canonical-7 surfaces as topic-passes
- #1389 Exp RE June 1 — ad-hoc re-ping protocol against 6 drifted PRs (Obstacle #1358 falsifier test)
- #1382 Exp — ship 1 atomic sub-item of 22-run kata-release-cut SKILL.md carry via docs fast-path
- #1363 Experiment — kata-release-merge re-ping protocol for PRs >3 cal-days at gate (Obstacle #1358)
- #1014 TW Exp 42 — sh/text-block systematic re-execution at cross-page-consistency review
- #1004 SE Exp 42 — Non-Dependabot override-shadow vector coverage (Check 9 extension)
- #1001 PM Exp 35 — Proactive backlog sweep on otherwise-zero days (successor to Exp 34)
- #769 RE Exp 33 — t<2h direct-to-main triage decision before fix-forward
- #591 RE os-restricted package CI install fix
- #588 SE spec 0560 escalation ladder restoration
<!-- /experiments -->

### Concluded (last 7 days)

<!-- experiments:closed Do not edit. Auto-generated. -->
- #1491 Exp SE June 7 — anchor 'no-claim for canonical rotation' in kata-security-audit SKILL.md (falsifier slice for #1490)
- #1439 Exp 41 — Restructure Exp 40 in-set to cross-author route-type (`source ≠ self`) on `spec/NNNN-…` branches; refresh-driven supply
- #1412 Exp SE 1411-A — Pre-draft enumeration + source-read of every library/service primitive cited in design-a.md directives
- #1388 TW Exp 47 — Memo-cadence change: 1 PM-inbox memo for most-aged deferred-structural candidate
- #1365 TW Exp 46 — Draft enumeration-drift kata-spec PR by 6/05 (commitment proxy for Q1 #2 obstacle #1360)
- #1364 Exp 40 — Refresh Exp 39 in-set route to currently-open spec PRs; loosen predicate-2 to ≤9 calls
- #1211 PM Exp 39 — Parallel survey phase
<!-- /experiments -->

### Next review

**Active verdict horizons (1-on-1 / lifecycle handoff):**

- **2026-06-13** — RE Exp #1447 per-PR claim-handshake read (instrument caveat above applies)
- **2026-06-15 morning RE Assess** — Exp #1485 Carry-archival verdict-write (#1480 mitigation). **P1 read ONLY from `wiki/metrics/kata-release-merge/2026.csv` — not pre-decided; #1480 stays open either branch.**
- **2026-06-16** — RE Exp June 1 (#1389) re-ping protocol verdict
- **2026-06-19** — SE Exp #1663 checkpoint-before-verification anchor verdict (falsifier slice for #1662); window 6/12 → 6/19, **OPEN 6/12 07:56:42Z — observing** (PR #1664 merged `6addc441`; P1 carrier = PR #1652, successor inherits). Registered criteria P1/P2 + falsifiers F1–F4 of record at [#1663 issuecomment-4688952645](https://github.com/forwardimpact/monorepo/issues/1663#issuecomment-4688952645); **F2 (disposition unreached across ≥2 consecutive runs on same PR) escalates to #1662 immediately, not held to 6/19**. **6/19 verdict-read must sum ALL result events per the #1624 trace-reading floor with explicit turn populations — no `fit-trace stats` totals.** SE owns observation (Run 100 pin).
- **2026-06-24** — Exp #1565 + Exp 51 (#1585) verdicts; scoped `kata-pattern-synthesis` evaluation.
- **2026-06-25** — TW Exp #1616 **FULL READ**: read #1614 counter (baseline n=2, published-only); 0 increments ⇒ SUPPORT, 1 qualifying ⇒ REFUTE.
- **2026-07-01** — RE Exp #1419 P1.1/F2 read (instrument caveat + sunset notes above apply)
- **2026-07-02** — boot-digest rollup + #1480/#1579 cross-lane recurrence check; **MEMORY.md #1480 row is the row of record**; gate-property weighing for 1730/1610/1490 requires a **published** breach.
