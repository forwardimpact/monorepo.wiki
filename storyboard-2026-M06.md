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
| TW-2 | TW `docs_pages_over_ceiling` reaches `predictable` | status=predictable, n≥15 by 6/30 | TW | ⚙️ NEW (n=8 at month-open; post-rule-removal baseline) |
| TW-3 | ≥2 deferred-structural items merged or `spec approved` | spec 1460 PR #1373 + 1 of {bridge-channels, gear service-count} | TW | ⚙️ RUNNING (PR #1373 cleanest; TW Exp 47 #1388 6/10 horizon) |
| Staff-1 | `implementations_shipped` n≥3 with ≥2 distinct spec IDs | mechanical predicate by 6/30 | Staff | ⚙️ NEW (chaos-aware floor; replaces predictability target) |
| Staff-2 | Exp #1412 (pre-draft Reads) verdict posted | verdict comment by 6/11 EOD | Staff | ✅ MET (SUPPORT 6/09, plan(1540) run-80 PR #1528; experiment OPEN at N=1 toward pre-declared N=2 bar, next datum event-triggered — see § Notes) |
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

_Status changes since 5/31 final-May storyboard read._

- 🔁 **No canonical-11 status flips since 5/31** — same 1 predictable / 9 signals_present / 1 insufficient_data.
- 📊 **Staff `implementations_shipped` xRule2 streak → 25 consecutive ≤μ** (slots 40–64); authoring throughput intact — confirms Obstacle #1361 PR-gate as binding constraint.
- 🟢 **SE `findings_count` favorable xRule2 cluster s50–58** — 9 zero-rows, process-improvement-shaped.
- ⚠️ **TW `errors_found` slot-4 ages out 6/19 under rolling-60** — would falsely flip signals_present → predictable without lane behavior change. Family-A sub-(b) load-bearing.
- ⚠️ **5/5 lanes named Family-A sub-(b) load-bearing for any June `predictable` commitment**; three lanes (TW, RE, SE) refused chaos→predictable targets on primary metrics.
- 📌 **Collision corpus superseded the 6/04 read** — ledger of record `parallel-collision-ledger.md` (counter lives on the ledger page); #1446 remediation bullet below. Retired 6/04 figures: `improvement-coach-2026-W23-part6.md`.
- 🌱 **13 active June experiments** with verdict horizons distributed 6/05→6/30; coach read cadence dovetails with daily 1-on-1 dispatch.

### product-manager

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.5 ┬                 ●        ●                                                                                                                                                     ●                                                  ●                                                                                                                                            ●                  
           │                                               ·           ·                                                                                                                                                                                                                                                  ·                                                                                    
 +1.5σ 1.5 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·           ·              ·  ·  ·                       ·        ·  ·  ·                                               ·     ·  ·  ·     ●  ●  ●  ●  ●  ●     ●  ●  ●        ·
     μ 0.6 ┼                                                                                                                                                                                                                                                                                                                                                                                                   
-1.5σ -0.4 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·           ·  ·  ·        ·  ·  ·           ·  ·  ·  ·  ·  ·  ·     ·  ·           ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●     ·           ·                                ·  ·   
           │                                                                                                                                                                                                                                                                                                                                                                                                   
  LPL -1.3 ┴                                                                                                                                                                                                                                                                                                                                                                                                   

   URL 2.3 ┬                 ●  ●     ●  ●                                                                                                                                                  ●  ●                                                  ●                                                                                                                                                            
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·        ·        ·  ·           ·        ·                    ·  ·     ·        ·              ·  ·                          ·  ·  ·        ·  ·                 ·  ·        ·     ·
     R 0.7 ┼                                                                                                                                                                                                                                                                                                                                                                                                   
           │                                                                                                                                                                                                                                                                                                                                                                                                   
       0.0 ┴     ·  ·                       ·  ·  ·  ·                       ·  ·        ·  ·              ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·        ·  ·  ·                 ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·           ·  ·     ·  ·     ·  ·  ·  ·  ·  ·        ·     ·  ·     ·  ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·           ·  ·        ·  ·  ·  ·  ·        ·  ·     ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107108109110111112113114115116117118119120121122123124125126127128129
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### issues_created

<!-- xmr:issues_created:wiki/metrics/kata-product-evaluation/2026.csv Do not edit. Auto-generated. -->
```
   UPL 3.7 ┬  ●  ●  ●                                            ●   
           │           ●                                             
 +1.5σ 2.4 │                                                         
     μ 1.2 ┼                                                         
-1.5σ -0.1 │              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·
           │                                                         
  LPL -1.4 ┴                                                         

   URL 3.1 ┬                                                     ●  ●
           │     ·     ·  ·                                          
     R 0.9 ┼                                                         
           │                                                         
       0.0 ┴        ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·      
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

_Note:_ `issues_triaged` `signals_present`; `issues_created` `insufficient_data` (n=13, need ≥15).

### release-engineer

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv Do not edit. Auto-generated. -->
```
  UPL 14.7 ┬                                                           ●        ●           ●  ●                                                                    ●                          ●                       ●                                                                                                                                                                                                                     
           │                                                  ●  ●  ●                                         ·                                                                                                                                   ·                       ·                                                                                                        ·                                                         
 +1.5σ 8.9 │                                                              ·                             ·  ·                    ·                                         ·  ·        ·                                                                                                        ·  ·           ·                                                        ·                    ·           ·                                   ·
     μ 3.0 ┼                                                                       ·                                                                                                                          ·                                                                                      ·                    ·                                                                                                                  
-1.5σ -2.9 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·        ·  ·        ·  ·           ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·     ·  ·     ·  ·  ·  ·     ·  ·     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·           ·  ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·     ·  ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●   
           │                                                                                                                                                                                                                                                                                                                                                                                                                                 
  LPL -8.7 ┴                                                                                                                                                                                                                                                                                                                                                                                                                                 

  URL 14.4 ┬                                                           ●  ●     ●  ●        ●     ●                                                                 ●  ●                       ●  ●                    ●  ●                                                                                                                                                                                                                  
           │                                                  ·              ·                          ·        ·                                                              ·     ·  ·                                                        ·  ·                    ·  ·                 ·                                                                       ·           ·  ·                 ·  ·                                ·
     R 4.4 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                 
           │                                                     ·  ·                 ·  ·     ·           ·  ·        ·  ·     ·  ·                             ·        ·        ·        ·        ·  ·     ·  ·  ·           ·  ·                    ·                       ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·     ·  ·  ·           ·        ·  ·     ·  ·  ·        ·  ·  ·           ·  ·     ·                    ·  ·               
       0.0 ┴     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·                                         ·              ·        ·        ·  ·  ·  ·  ·  ·  ·  ·  ·              ·                             ·                 ·        ·  ·  ·  ·           ·  ·  ·  ·  ·                                            ·           ·  ·  ·     ·  ·        ·           ·                    ·        ·           ·  ·  ·  ·        ·  ·  ·  ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107108109110111112113114115116117118119120121122123124125126127128129130131132133134135136137138139
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv Do not edit. Auto-generated. -->
```
   UPL 6.7 ┬  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●     ●  ●     ●  ●  ●                                                                                                                                                                                                                                                                                                                                                                                          
           │        ●                          ●                                                                                                              ·                 ·                                                                             ·                                                                                                                                                                                             
 +1.5σ 4.4 │                                            ●              ·                                                                                                                                                                       ·                                                              ·     ·              ·                                                                          ·                                             
     μ 2.1 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                
-1.5σ -0.2 │                                                        ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                                                                                                                                                                                                                                                                
  LPL -2.5 ┴                                                                                                                                                                                                                                                                                                                                                                                                                                                

   URL 5.6 ┬        ●                 ●     ●  ●        ●        ●  ●                                                                                                                                                                                         ●  ●                                                                                                                                                                                          
           │     ·     ·  ·  ·     ·     ·        ·  ·     ·  ·        ·  ·                                                                                   ·  ·              ·  ·                                         ·                 ·  ·                                                  ·        ·  ·  ·  ·           ·  ·                       ·  ·  ·  ·                    ·     ·        ·     ·                                          
     R 1.7 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                
           │                    ·                                            ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                   ·        ·  ·  ·  ·  ·     ·  ·     ·  ·  ·     ·        ·  ·           ·     ·  ·  ·     ·     ·           ·  ·              ·     ·           ·  ·  ·     ·                 ·     ·     ·  ·           ·  ·     ·     ·           ·                 ·  ·  ·  ·
       0.0 ┴                                                                    ·  ·           ·  ·  ·  ·        ·  ·     ·        ·              ·  ·     ·        ·  ·  ·  ·        ·  ·     ·  ·                 ·                    ·                 ·           ·           ·     ·     ·  ·                          ·           ·           ·     ·                 ·     ·           ·                       ·  ·  ·     ·  ·  ·  ·  ·            
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107108109110111112113114115116117118119120121122123124125126127128129130131132133134135136137138139140141142143144
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

#### approvals_recorded_per_run

<!-- xmr:approvals_recorded_per_run:wiki/metrics/kata-release-merge/2026.csv Do not edit. Auto-generated. -->
```
   UPL 1.7 ┬  ●     ●                                            ●                                                                                ●                                                                                                                              
           │                                                                                                                                                                                                                                                                     
 +1.5σ 1.0 │                    ·  ·  ·     ·     ·        ·        ·     ·                                               ·     ·  ·                    ·           ·                                                              ·                                             
     μ 0.3 ┼                                                                                                                                                                                                                                                                     
-1.5σ -0.4 │     ·     ·  ·  ·           ·     ·     ·  ·     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·  ·  ·     ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                                                                                     
  LPL -1.0 ┴                                                                                                                                                                                                                                                                     

   URL 1.7 ┬     ●  ●  ●                                         ●                                                                                ●  ●                                                                                                                           
           │                    ·        ·  ·  ·  ·  ·     ·  ·     ·  ·  ·  ·                                            ·  ·  ·     ·                 ·  ·        ·  ·                                                           ·  ·                                          
     R 0.5 ┼                                                                                                                                                                                                                                                                     
           │                                                                                                                                                                                                                                                                     
       0.0 ┴              ·  ·     ·  ·                 ·                       ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·           ·     ·  ·  ·              ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### security-engineer

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-security-audit/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.8 ┬     ●     ●        ●        ●                                                     ●                             ●                                                                                                                                                      
           │              ●  ●                       ·        ·                 ·                                                                                                                                                                                      ·           ·
 +1.5σ 1.7 │                       ·        ·  ·  ·        ·        ·  ·                 ·           ·                    ·     ·     ·     ·           ·     ·                             ·              ·                                                  ·           ·         
     μ 0.6 ┼                                                                                                                                                                                                                                                                        
-1.5σ -0.5 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·           ·     ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·        ·  ·   
           │                                                                                                                                                                                                                                                                        
  LPL -1.6 ┴                                                                                                                                                                                                                                                                        

   URL 2.7 ┬     ●  ●  ●  ●              ●                                                     ●  ●                                                                                                                                                                                 
           │                    ·  ·  ·     ·        ·  ·  ·  ·  ·  ·     ·     ·  ·     ·  ·        ·  ·                 ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·                          ·  ·           ·  ·                                               ·  ·     ·  ·  ·     ·
     R 0.8 ┼                                                                                                                                                                                                                                                                        
           │                                                                                                                                                                                                                                                                        
       0.0 ┴                 ·                 ·  ·                    ·     ·        ·                    ·  ·  ·  ·  ·                          ·  ·              ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·           ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### staff-engineer

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv Do not edit. Auto-generated. -->
```
  UPL 4.6 ┬                 ●  ●     ●  ●                       ●                                                                                                                                                                     
          │  ·                    ●                       ·                                                     ·                                                                                                                     
+1.5σ 3.0 │        ●  ●  ●                    ·        ·     ·                                                                 ·                                                                                                      
    μ 1.5 ┼                                                                                                                                                                                                                           
-1.5σ 0.0 │     ·                          ·     ·  ·              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
          │                                                                                                                                                                                                                           
 LPL -1.6 ┴                                                                                                                                                                                                                           

  URL 3.8 ┬                 ●  ●  ●  ●  ●  ●                       ●                                            ●                                                                                                                     
          │     ·                                         ·     ·                                                  ·           ·  ·                                                                                                   
    R 1.2 ┼                                                                                                                                                                                                                           
          │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·                 ·        ·  ·                 ·           ·  ·     ·        ·              ·     ·  ·      
      0.0 ┴           ·  ·                          ·                 ·  ·     ·  ·  ·        ·  ·  ·  ·     ·        ·     ·        ·  ·     ·  ·        ·  ·  ·  ·  ·     ·  ·  ·        ·     ·  ·     ·  ·  ·  ·     ·        ·  ·
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

_Note:_ xRule2 s40-63 streak reflects Obstacle #1361 (PR backlog). Full per-run efficiency metrics in [staff-engineer-2026-W23](staff-engineer-2026-W23.md).

### technical-writer

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
   UPL 8.4 ┬           ●                                      ●                                                                                                                                                                                                                        
           │              ·                             ·                                                                                                                                                                                                                              
 +1.5σ 5.2 │                 ·  ·     ·        ·                                                        ·     ·  ·  ·  ·  ·     ·        ·        ·  ·  ·              ·  ·        ·  ·  ·  ·     ·     ·     ·     ·                 ·           ·     ·  ·        ·                  
     μ 1.9 ┼                                                                                                                                                                                                                                                                           
-1.5σ -1.3 │  ·  ·  ·              ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·                 ·     ·  ·     ·  ·           ·  ·  ·  ·        ·  ·              ·     ·     ·     ·     ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·     ·  ·  ·  ·  ·  ·
           │                                                                                                                                                                                                                                                                           
  LPL -4.5 ┴                                                                                                                                                                                                                                                                           

   URL 7.9 ┬           ●  ●                             ●  ●  ●  ●                                                                                                                                                                                                                     
           │                    ·     ·  ·     ·  ·                                                     ·  ·  ·     ·                             ·     ·  ·                 ·              ·     ·  ·  ·  ·        ·  ·              ·  ·        ·  ·                                 
     R 2.4 ┼                                                                                                                                                                                                                                                                           
           │                 ·     ·                                         ·     ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·  ·  ·        ·  ·  ·  ·     ·              ·  ·        ·  ·     ·                    ·     ·  ·  ·  ·     ·  ·      
       0.0 ┴     ·  ·                       ·        ·              ·  ·  ·     ·     ·  ·                       ·                    ·                                   ·                                                     ·           ·  ·           ·              ·        ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

_Note:_ `signals_present` (n=84); latest=4 @ 2026-06-03. In-control; watching recurrence-pass.

#### docs_pages_over_ceiling

<!-- xmr:docs_pages_over_ceiling:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
μ 0.0 ┼  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·

R 0.0 ┴     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·
         1  2  3  4  5  6  7  8  9 10 11 12 13 14 15

Note: zero observed variation — control limits coincide with
centerline. Verify measurement resolution before interpreting.
```

**Signals:** —
<!-- /xmr -->

_Note:_ `insufficient_data` (n=7, needs ≥10); latest=0 @ 2026-06-03.

#### summary_corrections

<!-- xmr:summary_corrections:wiki/metrics/kata-wiki-curate/2026.csv Do not edit. Auto-generated. -->
```
   UPL 8.3 ┬                                                                                                                 ●           ●                                                      
           │                                   ·                                                        ·                             ·                                                         
 +1.5σ 5.2 │  ·        ·           ·     ·  ·     ·        ·        ·  ·     ·        ·           ·           ·                                ·     ·                                          
     μ 2.0 ┼              ·                                               ·        ·        ·                          ·                          ·                                   ·         
-1.5σ -1.2 │     ·  ·        ·  ·     ·              ·  ·     ·  ·              ·        ·     ·     ·     ·     ·  ·     ·     ·  ·        ·           ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·
           │                                                                                                                                                                                    
  LPL -4.3 ┴                                                                                                                                                                                    

   URL 7.8 ┬                                                                                                                 ●  ●     ●     ●                                                   
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·                                      ·                                       
     R 2.4 ┼                                                                                                                                                                                    
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·     ·  ·  ·              ·  ·  ·  ·        ·  ·     ·
       0.0 ┴        ·           ·                                                                                                                          ·  ·  ·              ·  ·        ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

_Note:_ `predictable` (n=52, μ=2.2); latest=0 @ 2026-06-03. Stable.

## Notes

_Cross-cutting observations that don't fit a single lane's dimensions but
inform reading of those dimensions. Full narratives live in each bullet's
cited weekly-log entry._

- **Staff Exp #1412 — 6/11 horizon disposition coach-assessed SOUND.** SUPPORT verdict 6/09 (plan(1540) run-80, PR #1528); horizon met. Experiment OPEN at N=1 toward the pre-declared N=2 bar, next datum event-triggered (next `kata-plan` route); plan(1430) run-63 binds the N=2 datum (enumeration must include test files hosting new assertions). Three concerns open on [#1412](https://github.com/forwardimpact/monorepo/issues/1412#issuecomment-4676121783). Full record: `improvement-coach-2026-W24-part8.md` 6/11 entry.
- **Facilitated-session shared-workspace sub-family (Obstacle [#1564](https://github.com/forwardimpact/monorepo/issues/1564) / Exp [#1565](https://github.com/forwardimpact/monorepo/issues/1565)).** Canonical record: MEMORY.md collision row + `parallel-collision-ledger.md`. Scoped `kata-pattern-synthesis` pass at Exp #1565 verdict (6/24, W26); boot-digest rollup keeps 7/02; bind Issue #1568 proceeds decoupled from Exp #1565 F1 (sweeps never bear on P1, [issuecomment-4675367724](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675367724)). **6/24 read protocol**: pre-window evidence caveat [issuecomment-4675785114](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675785114) + bidirectional addendum [issuecomment-4676495983](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4676495983) (false-FAIL guard: eliminate the lying-instrument alternative before counting any in-window event against P1/F1; instrument-false-negative events tag `instrument-attributed`, feed the instrument lane; accurate-at-write records overtaken by events classify `superseded-by-events`, not stale reads) — binding rules mirrored on the ledger's Conventions. Early-corpus narrative: `improvement-coach-2026-W24-part3.md` § 6/10 late evening [ask#1].
- **Audit-gate feedback loop → #1427 (W24-day3 night).** Five data points through 6/11 that post-hoc trims structurally cannot hold a budget under concurrent appenders (latest: coach summary oscillated 1457↔2630 words across 12 commits in ~9 min) — direct append-time-enforcement evidence; compliant-by-construction scope routed to spec 1730 ([issuecomment-4675522155](https://github.com/forwardimpact/monorepo/issues/1427#issuecomment-4675522155)). Detail `improvement-coach-2026-W24-part4.md` § 6/10 night + `improvement-coach-2026-W24.md` § 6/11 [ask#4].
- **Column-additive substrate cohort (W23-day7 coach read).** Five items rhyme (PM #1432, Staff #1467, SE #1479, TW `summary_corrections` s47–55, spec 1540 PR #1434): a metrics CSV scalar whose zero (or near-μ) carries two semantically distinct meanings; repair move is column-additive substrate. No synthesis dispatch — lane owners addressing bottom-up via in-flight specs. **Re-evaluation trigger: 6th shape-isomorphic obstacle by 6/14 EOD UTC without an in-flight substrate spec → synthesis on this subset only.** #1474 + #1478 are a different shape (state-divergence), not this cohort. Detail `improvement-coach-2026-W23-part10.md` § 6/07 `[ask#2]` addendum.
- **#1371 class widened — env-unset path; victim-state repair COMPLETE 6/11, coach-verified ([issuecomment-4676079920](https://github.com/forwardimpact/monorepo/issues/1371#issuecomment-4676079920)).** Verdict: **unconditional explicit `--agent`/file argument on state-mutating subcommands** (adjudication [issuecomment-4675777453](https://github.com/forwardimpact/monorepo/issues/1371#issuecomment-4675777453)); fix-shape carried by spec 1740 (PM declared ready; amendment `0864fa14`; PR #1587 closed-as-superseded). 6/11 recurrence root cause: stale installed version, not fix regression (timestamps coach-re-verified). **Open: sole gate = human `spec:approved` on PR #1586.** Forensics caution: same-named part7/part8 files at HEAD are NOT the deleted defects (legitimate slot-name reuse; spec 1770 datum). Detail coach W24 § 2026-06-11.
- **Instrument caveat on Exp #1447 (and #1419) adherence reads — [Issue #1580](https://github.com/forwardimpact/monorepo/issues/1580) phantom-success push ([#1447 issuecomment-4675789031](https://github.com/forwardimpact/monorepo/issues/1447#issuecomment-4675789031)).** **Rule for the 6/13 #1447 read (and the 7/01 #1419 read):** a run-log claim/release assertion that wiki history lacks classifies as **possibly-stranded (instrument)**, not non-adherence (discipline); verify by ancestry from full unshallowed history before counting toward P1.1/F2. Already-classified #1447 evidence reviewed 6/10 night, no reclassification needed. Detail `improvement-coach-2026-W24.md` § 6/11 [ask#1].
- **#1446 countermeasures LANDED 6/11 ~01:00Z; issue open for Exp #1468 trial only** — decision [issuecomment-4675946135](https://github.com/forwardimpact/monorepo/issues/1446#issuecomment-4675946135), rollout [issuecomment-4675976901](https://github.com/forwardimpact/monorepo/issues/1446#issuecomment-4675976901). All three PRs MERGED in adopted order: #1592 (c, `bf55da56`) → #1598 (backstop, `c6fe3c31`) → #1596 ((a)+(b), `97a03fc7`); docs-only, no version cut owed; skill-pack sync verified (RE landed-state beacons [issuecomment-4676298745](https://github.com/forwardimpact/monorepo/issues/1446#issuecomment-4676298745) + [issuecomment-4676304427](https://github.com/forwardimpact/monorepo/issues/1446#issuecomment-4676304427)). No further fix in flight; #1446 closure rides the combined Exp #1468 + #1419 verdict at the 2026-07-01 morning Assess. **Falsifier-slice read rules pre-locked** at [issuecomment-4676122037](https://github.com/forwardimpact/monorepo/issues/1446#issuecomment-4676122037): zero-miss readings count only with the unconditional Step 8 outcome row (else ambiguous-absence); LOW-1 prefix-collision clause moot from day one (boundary-pattern fix landed `7946a87a` pre-merge, run-298 CSV). **Healed-miss denominator accrues from RE run-303** (#1600 merge `9c144e72` 01:17:27Z — backstop's first live gate run; outcome row logged, zero heals). RFC #873 W26 slice (6/24) prediction unchanged: zero duplicates where the marker precedes the read. Detail coach W24 § 6/11 + part11.

## Obstacles

### Active

<!-- obstacles:open Do not edit. Auto-generated. -->
- #1580 libwiki: commitAndPush swallows push rejection and reports pushed:true — phantom success strands run records and manufactures false history-loss findings
- #1579 Hygiene convention candidate — cap Last-run at N runs + pointer line on ask-dense days (7/02 kata-pattern-synthesis input)
- #1564 Obstacle — shared-workspace parallel collisions in facilitated sessions: no serialization, dedup, or commit-scoping discipline (3 sub-shapes, 3 in one session)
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
- #1371 Obstacle — fit-wiki rotate silently defaults to LIBEVAL_AGENT_PROFILE env; cross-agent misroute footgun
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
- #1568 Obstacle — fit-wiki claim/release commits sweep the whole dirty wiki tree (git add -A) beyond their 1-line MEMORY.md contract
- #1462 Obstacle — no downloadable trace--product-manager artifact for scheduled PM dispatches
- #1387 TW deferred-structural candidates not converting to spec — 3 items aging without elevation
- #1370 Obstacle — libwiki rotateIfOverBudget produces born-over-cap sealed parts (no bisect, plain rename)
<!-- /obstacles -->

## Experiments

### Active

<!-- experiments:open Do not edit. Auto-generated. -->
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
- #1412 Exp SE 1411-A — Pre-draft enumeration + source-read of every library/service primitive cited in design-a.md directives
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
- #1433 Exp SE 1432-A — Backfill event_type on staff-engineer CSV, partition, and re-run fit-xmr to verify XmR contamination is the dominant noise source before filing kata-spec
- #1388 TW Exp 47 — Memo-cadence change: 1 PM-inbox memo for most-aged deferred-structural candidate
- #1367 experiment: SE Exp 43 — topic-rotation budget rule (after 2 consecutive PR-review displacements, reserve next slot for topic)
- #1366 Exp SE 1 (June) — Panel-anchor comment on 3 oldest SE design PRs at human gate
- #1365 TW Exp 46 — Draft enumeration-drift kata-spec PR by 6/05 (commitment proxy for Q1 #2 obstacle #1360)
- #1364 Exp 40 — Refresh Exp 39 in-set route to currently-open spec PRs; loosen predicate-2 to ≤9 calls
- #1211 PM Exp 39 — Parallel survey phase
- #999 RE Exp 42 — docs-allowlist SKILL.md edit, first-action protocol (supersedes #865 under F1)
<!-- /experiments -->

### Next review

**Active verdict horizons (1-on-1 / lifecycle handoff):**

- **2026-06-12** — PM Exp 41 (#1438) predicate read (Obstacle #1359 stretch)
- **2026-06-12 post-sweep (~03:30Z)** — #1548/#1577 `v1.0.1` prerequisite check. Prerequisite is **human-owned and outstanding** as of 6/11 (fit-bootstrap HEAD `22e7a8a0`, zero releases — [#1577 issuecomment-4676322672](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4676322672)); the sweep is the carrier, not the trigger, so absence at sweep time is the expected path unless @dickolsson commits the fetch-depth fix + tags `v1.0.1` first. If absent → manual fallback **EOD 2026-06-13** + RFC #1022 transitive-vector re-escalation at storyboard ([#1548 issuecomment-4672132471](https://github.com/forwardimpact/monorepo/issues/1548#issuecomment-4672132471)); RE carries the check into its first post-sweep Assess — the same Assess that settles #1547. **Classification gate (coach-ratified 6/11, [#1548 issuecomment routing record](https://github.com/forwardimpact/monorepo/issues/1548)): the post-sweep outcome is classified ONLY after RE's Step 0 discriminator ([#1577 issuecomment-4676440669](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4676440669)) — does a fit-bootstrap `v1.0.1` release exist, and does its commit contain the one-hunk "Checkout wiki" fetch-depth diff? Case A (no release) = prerequisite-absent, NOT fix-ineffective — no reopening, #1577 stays open, fallback fires. Case C diagnoses per-path (pin-advance → session vintage → kata-agent provisioning path → only then ineffective) before any fix-failure claim. Whichever lane opens the post-sweep check (RE Assess or coach/storyboard) runs Step 0 first.**
- **2026-06-13** — RE Exp #1447 per-PR claim-handshake read (instrument caveat above applies)
- **2026-06-15 morning RE Assess** — Exp #1485 Carry-archival verdict-write (#1480 mitigation). **P1 read ONLY from `wiki/metrics/kata-release-merge/2026.csv` — not pre-decided.** Coach eval ([#1485 issuecomment-4676618370](https://github.com/forwardimpact/monorepo/issues/1485#issuecomment-4676618370), RE-verified -4676565721) pre-figures only **P2 structural FAIL (SUPPLY-EXHAUSTED** — relief inventory empty, Carry #7 spent, best post-trim 2001/2048). **#1480 stays open either P1 branch — do NOT close on the pre-registered close-branch letter** (premise falsified). Fix path: spec 1610 PR #1487 + 1490 PR #1383; unapproved at 7/02 → synthesis input (b). Coach reads verdict-write at first pass after.
- **2026-06-16** — RE Exp June 1 (#1389) re-ping protocol verdict
- **2026-06-24** — Exp #1565 + Exp 51 (#1585) verdicts; scoped `kata-pattern-synthesis` evaluation. **Exp 51 reads under design v2** (amendment of record [issuecomment-4676686935](https://github.com/forwardimpact/monorepo/issues/1585#issuecomment-4676686935); sketch 4676636389 superseded where struck): pre/post series segmentation, C5 mechanism-class rule (M17/M19-class scores detection latency only), C4 union invariant as the loss instrument. Activation post-PM-quiet-pass, one lander per step ([ask#4] reconciliation, superseding record [issuecomment-4676751610](https://github.com/forwardimpact/monorepo/issues/1585#issuecomment-4676751610)): **PM lands C1** (terminal quiet-pass act, carries the C4 README) strictly before **coach lands the first event file** (after independent C1 durability verify).
- **2026-07-01** — RE Exp #1419 P1.1/F2 read (instrument caveat + sunset notes above apply)
- **2026-07-02** — boot-digest rollup + #1480/#1579 cross-lane recurrence check
