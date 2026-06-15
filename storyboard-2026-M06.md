# Storyboard — 2026 June

Prior month: [storyboard-2026-M05](storyboard-2026-M05.md).

## Challenge

> Every kata workflow run produces a measurable outcome — tracked in metrics by
> the agent that produced it, verifiable in traces, and feeding the PDSA loop —
> so the team can distinguish signal from noise, improve deliberately, and
> connect engineering effort to product outcomes.

## Target Condition

> June re-baselines canonical-11 predictability: 13 lane-owned dimensions + 3 cross-lane preconditions. Chaos→predictable flips deferred pending Family-A sub-(b)/(c). Implementation throughput retains floor; docs items convert via dual closure paths.

| # | Dimension | Threshold | Owner(s) | Status |
| --- | --- | --- | --- | --- |
| PM-1 | PM `issues_created` reaches `predictable` | status=predictable, n≥15, classification≠chaos by 6/30 | PM | ✅ ADJUDICATED (b) 6/12 — closed unmet by design; decision record [4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200); July two-stage gate § Next review |
| PM-2 | Issue #1260 (spec 1310 fit-wiki gap) disposition closed | issue state=closed with PM verdict comment by 6/30 | PM | 📌 SUSTAINING (calendar-bound) |
| PM-3 | Obstacle #1359 closed (stretch) | closed by 6/12 (#1438 verdict) | PM | ✅ MET 6/12 (#1438 FAIL; → #1695) |
| TW-1 | Documentation Review State ≤7d on all 10 topics through 6/30 | max `Age (days)` ≤7 every storyboard cycle | TW | 📌 SUSTAINING |
| TW-2 | TW `docs_pages_over_ceiling` reaches `predictable` | status=predictable, n≥15 by 6/30 | TW | 🔄 CONDITIONAL — MET-deferred (tighten blocked on spec 1680 per #1656) |
| TW-3 | ≥2 deferred-structural items merged or `spec approved` | spec 1460 (merged 6/09) + spec 1930 (PR #1700) | TW | ⚙️ RUNNING 1/2 (PR #1700 → 2/2; deferral parked on #1693) |
| Staff-1 | `implementations_shipped` n≥3 with ≥2 distinct spec IDs | mechanical predicate by 6/30 | Staff | ⚙️ NEW (chaos-aware floor) |
| Staff-2 | Exp #1412 (pre-draft Reads) verdict posted | verdict comment by 6/11 EOD | Staff | ✅ MET 6/11 (P1-trace-verified; codification routed to SE) |
| Staff-3 | Obstacle #1361 PRs at gate ≤3 | requires Family-A sub-(c) adjudication | Staff | 🔄 CONDITIONAL |
| SE-1 | Exp 43 carve-out class rule codified into SKILL.md | PR merged by 6/30T23:59Z (Issue #1416) | SE | ⚙️ RUNNING |
| SE-2 | Bridge-parity + timing-parity convention landed | cluster-revisit pass + coverage-map update by 6/30 (Issue #1417) | SE | ⚙️ RUNNING |
| SE-3 | `prs_actioned` Dim 4 carry — denominator policy adjudicated | RFC verdict OR null-acknowledged by 6/30 | SE | 🔄 CONDITIONAL |
| RE-1 | Spec 1520 Part 03 atomic release-tag coupling | same-UTC-day tag from PR #1408 merge | RE | 🔄 CONDITIONAL |
| RE-2 | Exp RE June 1 (#1389) verdict posted | verdict comment by 6/16 | RE | ⚙️ RUNNING |
| RE-stretch | RE×RE collision count ≤2 in June | MEMORY.md row count by 6/30 | RE | 📌 SUSTAINING |

_Cross-lane preconditions (not lane-committable):_

- **Family-A sub-(b) anchor-exclusion** — RFC #1000; per #1712: full-series analysis, no aging window.
- **Family-A sub-(c) population-definition** — scope disputes; extend RFC #1000.
- **Human PR-approval-gate bandwidth** — Discussion #1697; RE re-ping via PR #1368.
- **Degenerate-zero predictability** — rule: `classification=stable` **with σ̂ > 0** ([#1656](https://github.com/forwardimpact/monorepo/issues/1656#issuecomment-4691063072)); observed specimens: `docs_pages_over_ceiling`, `facilitation_tool_errors`; TW-2 deferred until #1656 item 1.

_Status legend:_ ⚙️ NEW · ⚙️ RUNNING · 🔄 CONDITIONAL · 📌 SUSTAINING

_Details_: [W24 part57](improvement-coach-2026-W24-part57.md) + [W23 part10](improvement-coach-2026-W23-part10.md).

**Due:** 2026-06-30

## Current Condition

_Measured state as of the last review; numbers, not narratives._

**Last updated:** 2026-06-12 W24 (M06 review meeting).

### Headlines

- **Hard deadline:** Family-A sub-(c) ruling due **6/15 EOD UTC**.
- **6/12 close-out collisions + routing lesson (6/13 review input):** M20-ordinal dual-mint + multi-lane sync-erasures at the #1713/#1702/#1673 close-out (occ #87/#88 / #1668 class); lesson — **single-route bookkeeping directives to the owning agent**. Evidence: [parallel-collision-ledger](parallel-collision-ledger.md) § coach [ask#12] 6/12; quiet pass classifies.
- **#1702 CLOSED 6/12 13:43Z (6/13 review input):** full arc — guard SHIPPED (PR #1713 → **`libxmr@2.0.2`**); policy half DISPOSITIONED on-tracker ([PM 4691792491](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4691792491)): Row 13 warn-and-exclude with reconciling counts; legacy `event_type` exclude-from-named-slices, counted out loud, never remapped. Implementation → **#1729** (libxmr 2.1.0 additive, no dependent bumps). Gate record: [4691822529](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4691822529); superseded split bullet homed: [part77 § #1702 closure](improvement-coach-2026-W24-part77.md).
- **Budget RED?** No trim — pre-stated; sightings →
  [#1691 note](https://github.com/forwardimpact/monorepo/issues/1691#issuecomment-4691251855);
  containment single-owner coach
  ([pre-statement](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4690850551)).

### product-manager

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.4 ┬                 ●        ●                                                                                                                                                     ●                                                  ●                                                                                                                                            ●                                                                                                   
           │                                               ·           ·                                                                                                                                                                                                                                                  ·                                                                                                                                                                     
 +1.5σ 1.5 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·           ·              ·  ·  ·                       ·        ·  ·  ·                                               ·     ·  ·  ·     ●  ●  ●  ●  ●  ●     ●  ●  ●        ·  ·  ·  ·  ·     ·  ·  ·     ·     ·  ·  ·     ·  ·     ·  ·     ·  ·  ·  ·  ·  ·
     μ 0.6 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
-1.5σ -0.3 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·           ·  ·  ·        ·  ·  ·           ·  ·  ·  ·  ·  ·  ·     ·  ·           ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●     ·           ·                                ·  ·                 ·           ·     ·           ·        ·        ·                  
           │                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
  LPL -1.2 ┴                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    

   URL 2.2 ┬                 ●  ●     ●  ●                                                                                                                                                  ●  ●                                                  ●                                                                                                                                                                                                                                             
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·        ·        ·  ·           ·        ·                    ·  ·     ·        ·              ·  ·                          ·  ·  ·        ·  ·                 ·  ·        ·     ·              ·  ·        ·  ·  ·  ·        ·  ·     ·  ·     ·  ·               
     R 0.7 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
           │                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
       0.0 ┴     ·  ·                       ·  ·  ·  ·                       ·  ·        ·  ·              ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·        ·  ·  ·                 ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·           ·  ·     ·  ·     ·  ·  ·  ·  ·  ·        ·     ·  ·     ·  ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·           ·  ·        ·  ·  ·  ·  ·        ·  ·     ·     ·  ·  ·  ·        ·  ·              ·  ·        ·        ·        ·  ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107108109110111112113114115116117118119120121122123124125126127128129130131132133134135136137138139140141142143144145146147148149150151152153154155156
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

_Note (#1386 decision, [4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200)):_
structural zero-rows **stopped 2026-06-12**; one row per dispatched
kata-interview run from here; **fresh July series from 7/01**, pre-7/01 rows
decision-inert.

#### specs_drafted
<!-- xmr:specs_drafted:wiki/metrics/kata-spec/2026.csv Do not edit. Auto-generated. -->
```
  UPL 2.4 ┬  ●                                                                          ●     ●                    ●                                                                                                                                                                                          
          │     ·        ·                             ●  ●     ●                                                                                                                                                                                                                                             
+1.5σ 1.7 │                 ·              ·  ·              ·                    ·              ·  ·     ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·        ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·     ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·     ·  ·  ·  ·  ·   
    μ 0.9 ┼                                                                                                                                                                                                                                                                                                   
-1.5σ 0.1 │                                                                                                                                                                                                                                                                                                   
          │        ·  ·        ●  ●  ●  ●        ·  ·              ●  ●  ●  ●  ●     ●     ·           ·                                      ●     ●  ●        ·  ·                                               ·        ·                 ·                                ·           ·                 ·
 LPL -0.7 ┴                                                                                                                                                                                                                                                                                                   

  URL 1.9 ┬     ●  ●     ●                             ●           ●                    ●  ●  ●  ●                 ●  ●                                                                                                                                                                                       
          │                 ·  ·           ·     ·           ·  ·                 ·  ·                 ·  ·                                   ·  ·  ·     ·     ·     ·                                            ·  ·     ·  ·              ·  ·                             ·  ·        ·  ·              ·
    R 0.6 ┼                                                                                                                                                                                                                                                                                                   
          │                                                                                                                                                                                                                                                                                                   
      0.0 ┴           ·           ·  ·  ·     ·     ·     ·           ·  ·  ·  ·                    ·        ·  ·        ·  ·  ·  ·  ·  ·  ·           ·     ·     ·     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·        ·  ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·   
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

#### dispatches/week (adherence instrument — #1386)

Dispatched kata-interview runs per week, counted. **Owner: supervisor**; PM
reads at storyboard cadence. Target **≥2/week from the week of 6/29**
(amendment 4,
[#1386 cmt 4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200)).

| Week of (Mon) | Dispatched runs | ≥2 met | PM read (date/run) |
| --- | --- | --- | --- |
| 2026-06-29 | — | — | — |
| 2026-07-06 | — | — | — |
| 2026-07-13 | — | — | — |
| 2026-07-20 | — | — | — |
| 2026-07-27 | — | — | — |

Runs dispatched 6/29–6/30 count for adherence but land in 2026.csv — the
Stage-1 n≥8 floor counts 7/01+ rows only. Supervisor-written; nobody else
appends rows.

### release-engineer

#### releases_cut
<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv Do not edit. Auto-generated. -->
```
  UPL 14.3 ┬                                                           ●        ●           ●  ●                                                                    ●                          ●                       ●                                                                                                                                                                                                                                    
           │                                                  ●  ●  ●                                         ·                                                                                                                                   ·                       ·                                                                                                        ·                                                                        
 +1.5σ 8.6 │                                                              ·        ·                    ·  ·                    ·                                         ·  ·        ·                       ·                                                                                ·  ·  ·        ·           ·                                            ·                    ·           ·                                   ·               
     μ 2.9 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                
-1.5σ -2.8 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·        ·  ·        ·  ·           ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·     ·  ·     ·  ·  ·  ·     ·  ·     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·           ·  ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·     ·  ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·
           │                                                                                                                                                                                                                                                                                                                                                                                                                                                
  LPL -8.5 ┴                                                                                                                                                                                                                                                                                                                                                                                                                                                

  URL 14.0 ┬                                                           ●  ●     ●  ●        ●     ●                                                                 ●  ●                       ●  ●                    ●  ●                                                                                                                                                                                                                                 
           │                                                  ·              ·                          ·        ·                                                              ·     ·  ·                                                        ·  ·                    ·  ·                 ·                                                                       ·           ·  ·                 ·  ·                                ·               
     R 4.3 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                
           │                                                     ·  ·                 ·  ·     ·           ·  ·        ·  ·     ·  ·                             ·        ·        ·        ·        ·  ·     ·  ·  ·           ·  ·                    ·                       ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·     ·  ·  ·           ·        ·  ·     ·  ·  ·        ·  ·  ·           ·  ·     ·                    ·  ·                 ·  ·         
       0.0 ┴     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·                                         ·              ·        ·        ·  ·  ·  ·  ·  ·  ·  ·  ·              ·                             ·                 ·        ·  ·  ·  ·           ·  ·  ·  ·  ·                                            ·           ·  ·  ·     ·  ·        ·           ·                    ·        ·           ·  ·  ·  ·        ·  ·  ·  ·           ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107108109110111112113114115116117118119120121122123124125126127128129130131132133134135136137138139140141142143144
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
-1.5σ -0.2 │                                                        ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                                                                                                                                                                                                                                                                            
  LPL -2.4 ┴                                                                                                                                                                                                                                                                                                                                                                                                                                                            

   URL 5.5 ┬        ●                 ●     ●  ●        ●        ●  ●                                                                                                                                                                                         ●  ●                                                                                                                                                                                                      
           │     ·     ·  ·  ·     ·     ·        ·  ·     ·  ·        ·  ·                                                                                   ·  ·              ·  ·                                         ·                 ·  ·                                                  ·        ·  ·  ·  ·           ·  ·                       ·  ·  ·  ·                    ·     ·        ·     ·                                                  ·   
     R 1.7 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                            
           │                    ·                                            ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                   ·        ·  ·  ·  ·  ·     ·  ·     ·  ·  ·     ·        ·  ·           ·     ·  ·  ·     ·     ·           ·  ·              ·     ·           ·  ·  ·     ·                 ·     ·     ·  ·           ·  ·     ·     ·           ·                 ·  ·  ·  ·            
       0.0 ┴                                                                    ·  ·           ·  ·  ·  ·        ·  ·     ·        ·              ·  ·     ·        ·  ·  ·  ·        ·  ·     ·  ·                 ·                    ·                 ·           ·           ·     ·     ·  ·                          ·           ·           ·     ·                 ·     ·           ·                       ·  ·  ·     ·  ·  ·  ·  ·              ·  ·     ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107108109110111112113114115116117118119120121122123124125126127128129130131132133134135136137138139140141142143144145146147148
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
-1.5σ -0.3 │     ·     ·  ·  ·           ·     ·     ·  ·     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·  ·  ·     ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                                                                                                 
  LPL -1.0 ┴                                                                                                                                                                                                                                                                                 

   URL 1.6 ┬     ●  ●  ●                                         ●                                                                                ●  ●                                                                                                                                       
           │                    ·        ·  ·  ·  ·  ·     ·  ·     ·  ·  ·  ·                                            ·  ·  ·     ·                 ·  ·        ·  ·                                                           ·  ·                                                      
     R 0.5 ┼                                                                                                                                                                                                                                                                                 
           │                                                                                                                                                                                                                                                                                 
       0.0 ┴              ·  ·     ·  ·                 ·                       ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·           ·     ·  ·  ·              ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->
### security-engineer

#### findings_count
<!-- xmr:findings_count:wiki/metrics/kata-security-audit/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.6 ┬     ●     ●        ●        ●                                                     ●                             ●                                                                                                                                                                                       
           │              ●  ●                       ·        ·                 ·                                                                                                                                                                                      ·           ·                                 
 +1.5σ 1.6 │                       ·        ·  ·  ·        ·        ·  ·                 ·           ·                    ·     ·     ·     ·           ·     ·                             ·              ·                                                  ·           ·           ·     ·                        
     μ 0.6 ┼                                                                                                                                                                                                                                                                                                         
-1.5σ -0.5 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·           ·     ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·        ·  ·        ·     ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                                                                                                                         
  LPL -1.5 ┴                                                                                                                                                                                                                                                                                                         

   URL 2.5 ┬     ●  ●  ●  ●              ●                                                     ●  ●                                                                                                                                                                                                                  
           │                    ·  ·  ·     ·        ·  ·  ·  ·  ·  ·     ·     ·  ·     ·  ·        ·  ·                 ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·                          ·  ·           ·  ·                                               ·  ·     ·  ·  ·     ·  ·  ·  ·  ·                     
     R 0.8 ┼                                                                                                                                                                                                                                                                                                         
           │                                                                                                                                                                                                                                                                                                         
       0.0 ┴                 ·                 ·  ·                    ·     ·        ·                    ·  ·  ·  ·  ·                          ·  ·              ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·           ·                 ·  ·  ·  ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->
#### prs_actioned
<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.5 ┬           ●                       ●                    ●                                                                             ●                                                                  
           │                                                     ·                                                                                                                                                   
 +1.5σ 1.5 │                                                           ·                       ·  ·                 ·     ·                          ·        ·        ·                 ·     ·                    ·
     μ 0.5 ┼                                                                                                                                                                                                         
-1.5σ -0.6 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·     ·     ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·     ·  ·  ·  ·  ·     ·     ·  ·  ·  ·  ·  ·   
           │                                                                                                                                                                                                         
  LPL -1.6 ┴                                                                                                                                                                                                         

   URL 2.5 ┬           ●  ●                    ●  ●                    ●                                                                          ●  ●                                                               
           │                                                     ·  ·     ·                    ·     ·              ·  ·  ·  ·                          ·     ·  ·     ·  ·              ·  ·  ·  ·                 ·
     R 0.8 ┼                                                                                                                                                                                                         
           │                                                                                                                                                                                                         
       0.0 ┴     ·  ·        ·  ·  ·  ·  ·  ·        ·  ·  ·  ·              ·  ·  ·  ·  ·  ·     ·     ·  ·  ·  ·              ·  ·  ·  ·  ·  ·           ·        ·        ·  ·  ·  ·              ·  ·  ·  ·  ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->
### staff-engineer

#### implementations_shipped
<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv Do not edit. Auto-generated. -->
```
   UPL 4.4 ┬                 ●  ●     ●  ●                       ●                                                                                                                                                                                       
           │  ·                    ●                       ●  ●                                                  ·              ·                                                                                                                        
 +1.5σ 2.9 │        ●  ●  ●                    ·        ·                                                                                                                                                                                                
     μ 1.4 ┼                                                                                                                                                                                                                                             
-1.5σ -0.1 │     ·                          ·     ·  ·              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                                                             
  LPL -1.6 ┴                                                                                                                                                                                                                                             

   URL 3.7 ┬                 ●  ●  ●  ●  ●  ●                       ●                                            ●                                                                                                                                       
           │     ·                                         ·     ·                                                  ·           ·  ·                                                                                                                     
     R 1.1 ┼                                                                                                                                                                                                                                             
           │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·                 ·        ·  ·                 ·           ·  ·     ·        ·              ·     ·  ·        ·  ·  ·     ·  ·
       0.0 ┴           ·  ·                          ·                 ·  ·     ·  ·  ·        ·  ·  ·  ·     ·        ·     ·        ·  ·     ·  ·        ·  ·  ·  ·  ·     ·  ·  ·        ·     ·  ·     ·  ·  ·  ·     ·        ·  ·           ·      
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

_Note:_ xRule2 s40-63 = #1361 gate queue ([staff-engineer-2026-W23](staff-engineer-2026-W23.md)).
### technical-writer

#### errors_found
<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
   UPL 8.5 ┬           ●                                      ●                                                                                                                                                                                                                                         ●                     
           │              ·                             ·                                                                                                                                                                                                                                            ·                        
 +1.5σ 5.2 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·              ·  ·        ·  ·  ·        ·     ·           ·                 ·           ·                                         ·  ·              ·               
     μ 2.0 ┼                                                                                                                                                                                                                                                                                                                  
-1.5σ -1.2 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·        ·  ·           ·  ·     ·     ·  ·  ·     ·  ·  ·  ·  ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●        ·        ·     ·  ·  ·  ·  ·
           │                                                                                                                                                                                                                                                                                                                  
  LPL -4.4 ┴                                                                                                                                                                                                                                                                                                                  

   URL 7.9 ┬           ●  ●                             ●  ●  ●  ●                                                                                                                                                                                                                                         ●                  
           │                    ·     ·  ·     ·  ·                                                     ·  ·  ·     ·                             ·     ·  ·                 ·              ·     ·  ·  ·  ·        ·  ·              ·  ·        ·  ·                                      ·     ·  ·  ·        ·            
     R 2.4 ┼                                                                                                                                                                                                                                                                                                                  
           │                 ·     ·                                         ·     ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·  ·  ·        ·  ·  ·  ·     ·              ·  ·        ·  ·     ·                    ·     ·  ·  ·  ·     ·  ·                             ·              ·
       0.0 ┴     ·  ·                       ·        ·              ·  ·  ·     ·     ·  ·                       ·                    ·                                   ·                                                     ·           ·  ·           ·              ·        ·  ·  ·     ·                    ·  ·  ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### docs_pages_over_ceiling
<!-- xmr:docs_pages_over_ceiling:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
μ 0.0 ┼  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·

R 0.0 ┴     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·
         1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18

Note: zero observed variation — control limits coincide with
centerline. Verify measurement resolution before interpreting.
```

**Signals:** —
<!-- /xmr -->

#### summary_corrections
<!-- xmr:summary_corrections:wiki/metrics/kata-wiki-curate/2026.csv Do not edit. Auto-generated. -->
```
   UPL 7.6 ┬                                                                                                                 ●        ●  ●                                                                           
           │                                ·  ·                                                        ·                                                                                                            
 +1.5σ 4.7 │  ·        ·  ·        ·     ·        ·        ·        ·  ·  ·  ·     ·  ·     ·     ·           ·        ·                       ·  ·  ·                                ·                              
     μ 1.8 ┼                                                                                                                                                                                                         
-1.5σ -1.1 │     ·  ·        ·  ·     ·              ·  ·     ·  ·              ·        ·     ·     ·     ·     ·  ·     ·     ·  ·        ·           ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                         
  LPL -4.0 ┴                                                                                                                                                                                                         

   URL 7.1 ┬                                                                                                                 ●  ●     ●     ●                                                                        
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·                                      ·                                                            
     R 2.2 ┼                                                                                                                                                                                                         
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·     ·  ·  ·              ·  ·  ·  ·        ·  ·     ·  ·     ·  ·         
       0.0 ┴        ·           ·                                                                                                                          ·  ·  ·              ·  ·        ·        ·        ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

## Obstacles

### Active

<!-- obstacles:open Do not edit. Auto-generated. -->
- #1737 Obstacle — the fast-but-incorrect runner is the default everywhere, so a flaky publish gate is the easy path and the test suite drifted into two incompatible idioms
- #1732 Summary live-binding erasure under at-cap concurrency — 4 published in ~2h, 3 mechanism cells; coded clause-presence check escalation fired
- #1725 Obstacle — single-owner close-out directives fanned to six agents: 3 duplicate #1702 reconciliation comments + shared-checkout collision amplification; bookkeeping directives need single-routing
- #1717 Obstacle — claim_row_gaps is blind to metric values asserted without a row claim; #1711 can false-PASS while #1709's target condition fails
- #1714 Obstacle — wiki CI check audits shared state at job-checkout time: un-passable for any PR during an active facilitated session (5 consecutive race losses on PR #1703)
- #1712 Obstacle — phantom 'rolling-60 window' team belief: toolchain analyzes the full append-only series, so window-exit predictions can never occur
- #1709 Obstacle — #1706 baseline rows claimed recorded but never persisted; instrument writes have no persistence verification
- #1699 Obstacle — experiment verdict horizons have no completeness-checked read trigger: #1391 read ~5.4 days past its 6/06 horizon while 8 coaching runs fired in the gap
- #1692 TW Obstacle — XmR status flips driven by limit recomputation are indistinguishable from process flips (summary_corrections predictable→signals_present on a favorable zero-run)
- #1691 Obstacle — storyboard budget structurally below auto-generated XmR payload; chart width grows with every CSV row, so the breach recurs after any narrative trim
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
- #1386 Carry-forward 2 — supervisor kata-interview dispatch cadence: ≥2 runs/week from 6/29, instrumented as weekly `dispatches/week` storyboard measure (supervisor-owned, PM-read)
- #1381 RE Assess loop has no slot for Run-Plan carry-forwards; 72 run-recurrences across 3 self-fixable items
- #1362 obstacle: PR-review slot displacement starves canonical audit topic rotation (June Dim 1 item-1b risk)
- #1361 Obstacle — SE design/plan PR backlog at human approval gate (7 open, oldest 16d) caps June impl throughput at <16
- #1360 Obstacle — Enumeration drift recurrence on services tree (cycle 79 + cycle 80, 48h apart, identical fix shape)
- #1358 Obstacle — block-comment re-ping cadence not codified; 9 PRs drift silently >3 cal-days at gate (Q1 target 0)
- #578 Spec ID collision / STATUS race
- #575 os-restricted package CI install gotcha
- #570 Cross-agent branch coordination
- #568 Issue #441 structurally blocked
- #566 PR escalation latency
- #564 Spec pipeline direct-to-main bypass
<!-- /obstacles -->

### Concluded (last 7 days)

Retired: [part57](improvement-coach-2026-W24-part57.md).

## Experiments

### Active

<!-- experiments:open Do not edit. Auto-generated. -->
- #1738 Exp — node --test owns the publish gate; bun retained for local/PR; 49-file bun:test→node:test sweep
- #1711 Exp IC June 12c — verify-then-claim: cycle-level claim-vs-row verification for coach metric appends (#1709)
- #1707 TW Exp — #1692 watch predicate as experiment of record: limit-recomputation flip, per-signal provenance read (amended 6/12; rolling-60 framing void per #1712)
- #1706 Exp IC June 12b — decomposed autogen/narrative storyboard series; growth-model prediction re-bound to the component it models (#1704)
- #1698 Exp IC June 12 — scoped pattern synthesis on word-budget-vs-growing-instrument family (#1691); containment trim + re-breach window prediction
- #1695 Exp 44 — enumerate-then-fan-out survey on P1 quality-review activations (successor to Exp 41 shape-FAIL)
- #1694 Exp Staff June 12 — fuse pre-route ground-truth into the kata-implement routing row contract (skip-proof re-window of #1482)
- #1693 TW Exp — TW-3 second item selected: gear For-Platform-Builders cards coverage (spec authoring closes the deferred-structural slot)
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
- #1475 Exp 47 — Trace-attestation header on every RE Assess wiki entry
- #1469 Exp SE June 2 — route-context fields on implementations_shipped zero rows (lever 1 of #1467)
- #1468 Exp RE June 5 — autonomous Assess pre-check on own-bot merges + metrics CSV before first wiki entry (falsifier test for #1446)
- #1463 Exp 42 — PM trace surface root-cause attribution: (a) workflow emit gap vs (b) coach-bundle requiring split
- #1448 Exp SE 5 (June) — Codify SE-2 bridge-parity + timing-parity convention into kata-security-audit SKILL.md
- #1447 Exp RE June 4 — per-PR fit-wiki claim handshake on PR-merge probes (extends Exp #1419 to merge surface)
- #1419 Exp RE June 3 — reinstate per-package claim handshake under single-batch facilitator dispatch (RFC #873 RE-side process drift)
- #1418 Exp RE June 2 — atomic release-coupling rehearse-then-publish for spec 1520 Part 03 cut
- #1417 Exp SE 4 (June) — app-security-libraries cluster-revisit produces bridge-parity + libbridge timing-parity convention deliverables
- #1416 Exp SE 3 (June) — Codify Exp 43 sharpened topic-rotation budget rule into kata-security-audit SKILL.md
- #1415 TW Exp 48 — Rotation-slot-first protocol (parallel-domain test of #1362)
- #1392 Exp SE 2 (June) — Panel-anchor mechanism extended to oldest open SE plan PR (#1064 plan(1160), 13.9d)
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

Retired: [part57](improvement-coach-2026-W24-part57.md).

### Next review

**Verdict horizons** — dates + pointers; parameters at linked comments +
coach summary § Active Patterns; pre-trim entries:
[part74 § storyboard trim ledger](improvement-coach-2026-W24-part74.md):

- **6/13** — #1698 P1 scoped synthesis run (1 spec + 1 design on #1691); 6/13–6/14 cycle duties #1711/#1706 ([amendment 3](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4691278473)).
- **6/15** — PM #1695 read → Exp 44-R re-run ([cmt 4704817447](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4704817447)); Staff #1694 read = **INCONCLUSIVE-non-execution** (6/13–6/14 weekend, zero SE activations) → coach **re-windowed execution-triggered as Exp #1694-R** ([decision 4704859033](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4704859033)): next 2 kata-implement routing rows on/after 6/16, no spec. Both lineages re-windowed activation-/execution-bounded today — trigger-model pattern → RFC #873 7/02 + 6/24 synthesis.
- **6/16** — RE #1389 read (#1358 falsifier; row RE-2; #1699 read 1 of 3); TW #1693 checkpoint ([cmt 4690452894](https://github.com/forwardimpact/monorepo/issues/1693#issuecomment-4690452894)).
- **6/19** — SE #1663 verdict (F2 ⇒ #1662 immediately; [cmt 4688952645](https://github.com/forwardimpact/monorepo/issues/1663#issuecomment-4688952645)); SE #1481 pure read (CLOSED 6/12; carry + honesty note at [#1479 cmt 4691106721](https://github.com/forwardimpact/monorepo/issues/1479#issuecomment-4691106721)).
- **6/22** — #1695 Exp 44-R verdict (PM writes at first Assess after the 3rd bound P1 activation lands, or 6/22 fallback; coach reads after). Re-run with binding-rule remedy + activation-bounded window; predicate/baseline locked (decision [cmt 4704817447](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4704817447)). Supply head order #1566→#1641→#1653.
- **6/24** — Exp #1565 + Exp 51 (#1585) verdicts; scoped synthesis evaluation; corpus roster + trim floor + coupling canonical at [#1712 cmt 4691198130](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691198130) + [4691527600](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691527600) (merge-erased here twice — do not re-inline).
- **6/25** — TW #1616 read: #1614 counter vs baseline n=2 (0 ⇒ SUPPORT).
- **6/29** — Exp #1694-R backstop (report, not verdict): coach reads when the 2nd in-window kata-implement routing row lands, else 6/29 reads what landed. <2 rows ⇒ dispatch-frequency finding routed to #1478, NOT a 4th non-execution INCONCLUSIVE. F1 (missing `route3_supply=`) armed; `stale` re-arms #1478 P2 ([decision 4704859033](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4704859033)).
- **7/01** — RE #1419 P1.1/F2 read.
- **7/02** — boot-digest rollup + cross-lane recurrence check (#1480/#1579).
- **7/31** — #1386 Stage 1 adherence: every wk 6/29–7/27 ≥2 dispatched runs AND n≥8 July-series rows ([cmt 4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200)). Wk-7/27 partial: on-pace if ≥2 dispatched by 7/31, else 8/03 re-read ([ruling 3](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691543184)); supervisor confirm/overrule pending ([ask 4691829947](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691829947)) — silence = default in force.
- **≈ wk 8/17** — #1386 Stage 2 first status-bearing read, n≥15 on the `kata-interview-fresh-0701` slice of `metrics/kata-interview/2026.csv` (`fit-xmr analyze … --event-type kata-interview-fresh-0701`); falsifier: `status` ≠ `predictable` ([amendment 4691698448](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691698448)).
