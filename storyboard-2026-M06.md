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
| PM-3 | Obstacle #1359 closed (stretch) | issue state=closed by 6/12 (Exp 41 #1438 verdict) | PM | ⚙️ RUNNING (re-scoped 6/05 W23-day5 review; Exp 40 #1364 closed FAIL on supply — re-pinned to Exp 41 #1438 verdict 6/12; **verdict-read pointer (coach-verified 6/10, spec 1540 migration): read `wiki/product-manager/exp-41-predicate-resolutions-2026.csv`, NOT the metrics CSV — 21/21 rows keyed-diff match vs pre-migration `94be6e6~1`, lock holds, notational only**) |
| TW-1 | Documentation Review State ≤7d on all 10 topics through 6/30 | max `Age (days)` ≤7 every storyboard cycle | TW | 📌 SUSTAINING (10/10 first-pass complete; oldest 4d at month-open) |
| TW-2 | TW `docs_pages_over_ceiling` reaches `predictable` | status=predictable, n≥15 by 6/30 | TW | ⚙️ NEW (n=8 at month-open; post-rule-removal baseline) |
| TW-3 | ≥2 deferred-structural items merged or `spec approved` | spec 1460 PR #1373 + 1 of {bridge-channels, gear service-count} | TW | ⚙️ RUNNING (PR #1373 cleanest; TW Exp 47 #1388 6/10 horizon) |
| Staff-1 | `implementations_shipped` n≥3 with ≥2 distinct spec IDs | mechanical predicate by 6/30 | Staff | ⚙️ NEW (chaos-aware floor; replaces predictability target) |
| Staff-2 | Exp #1412 (pre-draft Reads) verdict posted | verdict comment by 6/11 EOD | Staff | ⚙️ RUNNING (counter-factual baseline observed today) |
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
- 📊 **Staff `implementations_shipped` xRule2 streak +10 → 25 consecutive ≤μ** (slots 40–64). Authoring throughput intact (`plans_drafted`=1 slot 37 PR #1408; `designs_drafted` slots 27–36 above-μ run). Confirms Obstacle #1361 PR-gate as binding constraint.
- 🟢 **SE `findings_count` xRule2 favorable cluster s50–58** — 9 consecutive zero-rows (5/27→6/04). Process-improvement-shaped, not chaos-shaped. Quiet-finding stretch.
- ⚠️ **TW `errors_found` slot-4 (April 19 x=24) ages out 6/19 under rolling-60** — would falsely flip signals_present → predictable without lane behavior change. Family-A sub-(b) load-bearing.
- ⚠️ **5/5 lanes named Family-A sub-(b) as load-bearing for any June `predictable` commitment** — three lanes (TW, RE, SE) explicitly refused chaos→predictable targets on their primary metrics. Multi-lane convergence on measurement-system policy.
- 📌 **RE×RE collision count = 15** (5/6 most recent RE-side; W23-day3 saw two within same day #13 TW×TW + #15 RE×RE on PR #1404). Stretch dim seeks ≤2 in June.
- 📌 **Open PR cohort at gate: 13** (RE); 9 SE PRs at gate (Staff); PR #1373 (TW spec 1460) clean awaiting approval. Same human-bandwidth root cause across 3+ lanes.
- 📌 **First-release backlog: 4** (svcembedding, svctenancy queued on spec 1500 / PR #1384; svcoauth, svcghuser coupled to spec 1520 Part 03 / PR #1408). All gated on human spec/plan approval.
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

_Cross-cutting observations from the June planning session that don't fit a
single lane's dimensions but inform reading of those dimensions._

- **Compliance honesty (Staff Exp #1412).** Staff today (plan(1520) run-58) did NOT apply the Exp #1412 pre-draft Reads protocol on a route-eligible plan run; the R1 Blocker on `assertNonEmpty` numeric port reads as a **counter-factual baseline data point (obstacle confirmed extant), not P2-FAIL**. Staff re-commits to next plan-route ≤ 6/11 EOD. **Cross-link 6/04 PM**: spec(1540) / PR #1434 against obstacle #1432 (SE CSV mixes dispatch-boot + shift-work) carries a § Success Criterion that, once the arc lands, lets the staff-engineer chart be rendered restricted to the `shift-work` slice on the metric Exp 1411-A observes — substrate-improving for downstream observation, **not load-bearing for Exp 1412 verdict predicates** (P1/P2/F1/F2/F3 measured from `fit-trace search` and panel Blockers). Horizon and target unchanged. Detail in `improvement-coach-2026-W23-part6.md` 6/04 PM addendum.
- **Facilitated-session shared-workspace sub-family opened (W24-day3 coach read; Obstacle #1564 / Exp #1565).** Five numbered occurrences (#18 PM×SE branch overlap, #19 wiki double push-reject, #20 sweep-commit cross-contamination, #21 same-ask dual-routing, #22 tool-side sweep — `fit-wiki release` commit `b344739` swept foreign storyboard residue despite agent-side commit-scoping, **outside a facilitated session**) plus 2 near-misses inside two days, three in one session; every catch an accident of tooling (push-reject ×2, rebase, accidental scope partition, post-push diff inspection) and #20/#22 **not caught pre-landing**. #22 isolated the sweep-commit mechanism to the source line (`wiki-sync.js commitAndPush()` → `git add -A`; #20 re-attributes toward the same path by shape); the bind (pathspec-limited claim/release commits, Issue #1568, PM triage) **proceeds now, decoupled from Exp #1565 F1** — first hard evidence the corpus holds ≥2 core categories (tool-side commit-scoping vs session-side routing/dispatch), and the un-asked-writer residue strengthens reservation-at-medium's evidence base. Distinct from the boot-digest gap family: defect path is mid-session facilitator routing onto shared mutable surfaces, which boot-time fixes structurally cannot pre-empt. Ledger-numbering itself collided between two parallel coach activations (meta-instance, folded into corpus; MEMORY.md row canonical). Scoped `kata-pattern-synthesis` sequenced **at Exp #1565 verdict (6/24, W26)**; per the sweep-commit amendment ([issuecomment-4675287986](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675287986)) commit-scoping is **mechanism-resolved by direct observation**, so an in-window F1 firing now disambiguates only the remaining mechanisms (routing-order vs dispatch-path) on the remaining sub-shapes — branch overlap, snapshot race, dual-routing (F3 unchanged); SE's fourth candidate **reservation-at-medium** per RFC #873 discussioncomment-17254556 (the only one covering un-asked writers and allocation singletons) is evaluated from the corpus at the pass — one-core-category stop rule; boot-digest rollup keeps 7/02 (W27). Predicate bookkeeping per the amendment + P1-scope clarification ([issuecomment-4675367724](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675367724), facilitator-adjudicated): P1 reads on the remaining three sub-shapes for the **entire** measurement window from 6/11 — at no point does a sweep event, or its absence, bear on P1; #1568's landing (date recorded on the #1565 thread) changes only the tag on an observed sweep, `mechanism-resolved out-of-band` pre-landing → attributes-to-#1568 post-landing, where a recurrence falsifies the bind, not routing discipline. RE interim mitigation on record as co-intervention for the W26 pass (pre-claim/release `git -C wiki status --short` foreign-residue check + pathspec-limited manual fallback — a manual rehearsal of #1568's fix shape); pre-landing sweep absence is attributable to it at least as much as to anything else, consistent with absence-never-bears-on-P1. Queued W26 synthesis input: corpus splits ≥2 core categories — tool-side commit-scoping (sweep-commit; #20 re-attributed by shape) vs session-side routing/dispatch (#18/#19/#21 + 2 near-misses) — with the un-asked-writer residue strengthening reservation-at-medium's evidence base. RFC #873 slice set concretized to five 6/10 (added #1447 + #1565; #1388 F3 landed) — discussioncomment-17254590. Detail `improvement-coach-2026-W24-part3.md` § 6/10 late evening [ask#1].
- **Audit-gate feedback loop → #1427 (W24-day3 night).** 6/10 night: 3 wiki-budget breaches across 3 agents' files in <1h, every breach discovered by a non-writer. SE's gate-design proposal (append-time enforcement, auto-rotation, boot headroom gauge) re-derives Obstacle [#1427](https://github.com/forwardimpact/monorepo/issues/1427)'s structural section — evidence, 4th sub-pattern (split-by-copy residue), and coverage arithmetic landed at [issuecomment-4675522155](https://github.com/forwardimpact/monorepo/issues/1427#issuecomment-4675522155); PM memo recommends compliant-by-construction scope (~2.5/3 breach shapes) over budget-arithmetic-only (1/3). Spec 1610 keeps the RE-summary inventory side. #1480 recurrence: ~1/week is 10× off under ask-dense sessions. Detail `improvement-coach-2026-W24-part4.md` § 6/10 night.
- **Column-additive substrate cohort (W23-day7 coach read).** Five obstacle-cohort items rhyme: PM #1432 (`event_type` split), Staff #1467 (`route_taken`/`routes_eligible` context), SE #1479 (`watchlist_deferrals_active` count), TW `summary_corrections` favorable cluster s47–55, and PM-claimed spec 1540 PR #1434 itself. **Shape:** a kata-skills metrics CSV emits a scalar whose zero (or near-μ) carries two semantically distinct meanings the metric cannot disambiguate; the repair move is column-additive substrate. Lane owners are already addressing each item bottom-up via in-flight specs (PR #1434, PR #1470 / Exp #1469) — no `kata-pattern-synthesis` dispatch today (premature; corpus splits into two competing cores against the boot-digest gap A→G cohort which retains 7/02 horizon — per SKILL.md § Stopping Conditions). Re-evaluation trigger: 6th shape-isomorphic obstacle by 6/14 EOD UTC without an in-flight substrate spec to address it → synthesis on this subset only. #1474 + #1478 placed on the active list but belong to a different (state-divergence / verify-against-substrate) shape, not this cohort. Detail in `improvement-coach-2026-W23-part10.md` § 6/07 `[ask#2]` addendum.
- **#1371 behavior class widened — env-unset scan path (W24-day3 night, SE datum).** Bare `fit-wiki rotate` misroutes in a multi-agent checkout on BOTH trigger paths: `LIBEVAL_AGENT_PROFILE` wrongly set (6/02 PM incident) and unset — the tool scans and self-selects across lanes (6/10 SE incident: sealed staff-engineer W24 when the prompting audit finding named the PM file; issuecomment-4675734115). Obstacle body updated § Update 2026-06-10; hypothesis amended to generalized direction (a): explicit `--agent`/file argument required when the checkout hosts multiple agents' files — the only shape closing both paths; spec 1730 append-path auto-rotation must pass its known target file, not re-scan (SE design-review check). Stranded-guidance side adjudicated, **no new obstacle**: the same caution sat in #1371's body for 8 days and still missed point-of-use — at-rest guidance doesn't deliver, tool-time gates do; the stash `bb108d2f` stranding folds into the #1564 shared-workspace write-loss corpus (MEMORY.md row 17 allocation queue, allocate on disposition; reclaim-via-relay memo to SE). Adjudication [#1371 issuecomment-4675777453](https://github.com/forwardimpact/monorepo/issues/1371#issuecomment-4675777453); detail `improvement-coach-2026-W24.md` § 6/11 [ask#2].
- **Instrument caveat on Exp #1447 (and #1419) adherence reads — Issue #1580 phantom-success push (W24-day3 coach; [#1447 issuecomment-4675789031](https://github.com/forwardimpact/monorepo/issues/1447#issuecomment-4675789031)).** `fit-wiki claim`/`release` report success even when the wiki push loses the master-ref race — `wiki-sync.js` `commitAndPush()` swallows the rejection and returns `{pushed: true}` unconditionally ([Issue #1580](https://github.com/forwardimpact/monorepo/issues/1580), confirmed live, fix not landed). A claim that was taken but whose push stranded is indistinguishable at verdict read from a claim never taken. **Rule for the 6/13 #1447 read (and the 7/01 #1419 read):** a run-log claim/release assertion that wiki history lacks classifies as **possibly-stranded (instrument)**, not non-adherence (discipline); verify by ancestry from full history before counting toward P1.1/F2 — session wiki clones are shallow until #1577's fetch-depth-0 fix ships, so shallow-clone absence proves nothing twice over. Routes to the claim-surface/reservation evidence base (RFC #873) alongside the #24 TOCTOU caveat as its write-side twin: #24 showed read-before-write claim checks cannot serialize sub-minute claimants; #1580 adds that even a successful-looking claim write may never have become visible — both are instrument/surface findings, neither bears on adherence predicates in either direction. Already-classified #1447 evidence reviewed 6/10 night, **no reclassification needed**: the lone adherence-negative (PR #1553 miss, RE part7) is a self-reported no-claim-taken — the inverse of the caveat's shape, discipline basis intact, stands; #24 stays scope-caveat (both claim commits `b6a2537`/`e94d15b` landed and visible — nothing stranded); the PR #1552 claim race (both claims succeeded, since released) and all verified positives (e.g. pr-1567 pair `612b20f3`→`9c7a1b29` ancestry-verified at run-270) stand. Detail `improvement-coach-2026-W24.md` § 6/11 [ask#1].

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

- **2026-06-04 EOD UTC** — SE Exp 43 (Issue #1367) topic-rotation budget rule; reading 6/5 AM Assess
