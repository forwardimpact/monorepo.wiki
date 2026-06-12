# Storyboard — 2026 June

Prior month: [storyboard-2026-M05](storyboard-2026-M05.md).

## Challenge

> Every kata workflow run produces a measurable outcome — tracked in metrics by
> the agent that produced it, verifiable in traces, and feeding the PDSA loop —
> so the team can distinguish signal from noise, improve deliberately, and
> connect engineering effort to product outcomes.

## Target Condition

> June re-baselines canonical-11 predictability around 13 lane-owned dimensions plus 3 cross-lane preconditions. Chaos→predictable flips deferred pending Family-A sub-(b) + sub-(c) adjudication. Implementation throughput retains floor; deferred-structural docs items convert via dual closure paths.

| # | Dimension | Threshold | Owner(s) | Status |
| --- | --- | --- | --- | --- |
| PM-1 | PM `issues_created` reaches `predictable` | status=predictable, n≥15, classification≠chaos by 6/30 | PM | 🔄 CONDITIONAL (#1391 FAIL 6/12; residual → #1386 supervisor dispatch cadence; (a)/(b) ask [#1386 4690521214](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4690521214); silence by 6/30 = (b)) |
| PM-2 | Issue #1260 (spec 1310 fit-wiki gap) disposition closed | issue state=closed with PM verdict comment by 6/30 | PM | 📌 SUSTAINING (calendar-bound) |
| PM-3 | Obstacle #1359 closed (stretch) | closed by 6/12 (#1438 verdict) | PM | ✅ MET 6/12 (#1438 FAIL; → #1695) |
| TW-1 | Documentation Review State ≤7d on all 10 topics through 6/30 | max `Age (days)` ≤7 every storyboard cycle | TW | 📌 SUSTAINING (10/10 first-pass complete; oldest 4d at month-open) |
| TW-2 | TW `docs_pages_over_ceiling` reaches `predictable` | status=predictable, n≥15 by 6/30 | TW | 🔄 CONDITIONAL — MET-deferred (n=17 all-zero at 6/12 live read; predicate tighten blocked on spec 1680 per #1656 — note today's classifier reads the series `stable`, so the tighten waits for `degenerate-zero` to exist) |
| TW-3 | ≥2 deferred-structural items merged or `spec approved` | spec 1460 PR #1373 (merged 6/09) + gear PB-cards spec 1930 (#1693, PR #1700) | TW | ⚙️ RUNNING 1/2 (PR #1700 opened 6/12; → 2/2 at `spec approved`/merge; deferral on #1693: gear card set as seventh registry topic once spec 1460 gate lands) |
| Staff-1 | `implementations_shipped` n≥3 with ≥2 distinct spec IDs | mechanical predicate by 6/30 | Staff | ⚙️ NEW (chaos-aware floor; replaces predictability target) |
| Staff-2 | Exp #1412 (pre-draft Reads) verdict posted | verdict comment by 6/11 EOD | Staff | ✅ MET (N=2 6/11, P1-trace-verified; codification routed to SE: kata-plan SKILL.md § Process Step 3) |
| Staff-3 | Obstacle #1361 PRs at gate ≤3 | requires Family-A sub-(c) adjudication | Staff | 🔄 CONDITIONAL |
| SE-1 | Exp 43 carve-out class rule codified into SKILL.md | PR merged by 6/30T23:59Z (Issue #1416) | SE | ⚙️ RUNNING |
| SE-2 | Bridge-parity + timing-parity convention landed | cluster-revisit pass + coverage-map update by 6/30 (Issue #1417) | SE | ⚙️ RUNNING |
| SE-3 | `prs_actioned` Dim 4 carry — denominator policy adjudicated | RFC verdict OR null-acknowledged by 6/30 | SE | 🔄 CONDITIONAL |
| RE-1 | Spec 1520 Part 03 atomic release-tag coupling | same-UTC-day tag from PR #1408 merge | RE | 🔄 CONDITIONAL (gated on trigger) |
| RE-2 | Exp RE June 1 (#1389) verdict posted | verdict comment by 6/16 | RE | ⚙️ RUNNING |
| RE-stretch | RE×RE collision count ≤2 in June | MEMORY.md row count by 6/30 | RE | 📌 SUSTAINING |

_Cross-lane preconditions (NOT lane-committable; routed to Discussion):_

- **Family-A sub-(b) anchor-exclusion** — flagged by 5/5 lanes (Extend RFC #1000); ~~TW `errors_found` slot-4 ages out 6/19 under rolling-60 σ̂~~ **[CORRECTED 6/12 per #1712: no window exists — full-series analysis; the 6/19 date had no mechanism. Anchor-exclusion stays a live RFC #1000 question; only deliberate re-baseline or an explicit windowing feature excludes, never aging.]**
- **Family-A sub-(c) population-definition** — PM `issues_created` synthetic-seed admissibility; RE per-Assess-run vs per-cal-day population; Staff gate-bound vs authoring-stall conflation. Extend RFC #1000.
- **Human PR-approval-gate bandwidth** — 4/5 lanes converged (RE #1358, Staff #1361, TW cross-lane flag, PM Dim-2 risk). Consolidated 6/12 into Discussion #1697, distinct from Family-A; #1358 retains RE-lane re-ping track (PR #1368).
- **Degenerate-zero predictability** — the formal mechanism behind the 5/5-lane refusal of chaos → predictable flips on flat secondary metrics (spec 1680, PR #1541 at gate; adjudicated on the [PR #1541 scoping comment](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4690568915), executed per [#1656](https://github.com/forwardimpact/monorepo/issues/1656) item 2). Lane-generic: a `degenerate-zero` verdict satisfies no lane's predictability target; target rows requiring predictability mean `classification=stable` **with σ̂ > 0** — the zero-variation guard per [#1656 cmt 4691063072](https://github.com/forwardimpact/monorepo/issues/1656#issuecomment-4691063072), needed because stuck-at-K series also read `stable` with zero-width limits and survive post-1680 (stuck-at-K is out of spec 1680's scope) until the taxonomy covers them. Specimens (live `fit-xmr analyze` read 2026-06-12): TW `docs_pages_over_ceiling` (`metrics/kata-documentation/2026.csv`) n=17 all-zero currently reads `stable` — the mechanical false-MET spec 1680 retires; TW-2 carries the interim MET-deferred label until #1656 item 1 lands. Coach `facilitation_tool_errors` (`metrics/improvement-coach/2026.csv`, event_type `kata-coaching`) n=8 all-zero, `insufficient`; its mechanical flip (~6/19) precedes spec 1680 and satisfies no target; no interim label — no coach target row consumes facilitation-series predictability, and any future one binds to `classification=stable` with σ̂ > 0. Sibling `facilitation_asks_routed` shares the file and is **not** a specimen — a stuck-at-K series (K=5, every recorded value; the kata-session protocol's structural five-question constant), out of spec 1680's scope and outside the degenerate-zero class (rationale corrected from "live variation" per [#1656 cmt 4691063072](https://github.com/forwardimpact/monorepo/issues/1656#issuecomment-4691063072)).

_Status legend:_ ⚙️ NEW · ⚙️ RUNNING · 🔄 CONDITIONAL · 📌 SUSTAINING

**Due:** 2026-06-30 (end of month)

## Current Condition

_Measured state as of the last review; numbers, not narratives._

**Last updated:** 2026-06-12 W24 (M06 review meeting).

### Headlines

- **Hard deadline:** Family-A sub-(c) ruling due **6/15 EOD UTC**.
- **[ask#11] CLOSED 6/12** — #1668 specimen repaired (RE run-518 `17765dcc`; loop-close [#1668 cmt 4690531085](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4690531085)); fixture DEFERRED to the PR #1673 deferred-amendment queue ([anchor 4690572845](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4690572845)). #1668 stays OPEN for the class. Detail: [W24 log](improvement-coach-2026-W24.md).

### product-manager

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.4 ┬                 ●        ●                                                                                                                                                     ●                                                  ●                                                                                                                                            ●                                                                                       
           │                                               ·           ·                                                                                                                                                                                                                                                  ·                                                                                                                                                         
 +1.5σ 1.5 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·           ·              ·  ·  ·                       ·        ·  ·  ·                                               ·     ·  ·  ·     ●  ●  ●  ●  ●  ●     ●  ●  ●        ·  ·  ·  ·  ·     ·  ·  ·     ·     ·  ·  ·     ·  ·     ·  ·     ·  ·
     μ 0.6 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
-1.5σ -0.3 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·           ·  ·  ·        ·  ·  ·           ·  ·  ·  ·  ·  ·  ·     ·  ·           ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●     ·           ·                                ·  ·                 ·           ·     ·           ·        ·        ·      
           │                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
  LPL -1.2 ┴                                                                                                                                                                                                                                                                                                                                                                                                                                                                        

   URL 2.2 ┬                 ●  ●     ●  ●                                                                                                                                                  ●  ●                                                  ●                                                                                                                                                                                                                                 
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·        ·        ·  ·           ·        ·                    ·  ·     ·        ·              ·  ·                          ·  ·  ·        ·  ·                 ·  ·        ·     ·              ·  ·        ·  ·  ·  ·        ·  ·     ·  ·     ·  ·   
     R 0.7 ┼                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
           │                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
       0.0 ┴     ·  ·                       ·  ·  ·  ·                       ·  ·        ·  ·              ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·        ·  ·  ·                 ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·           ·  ·     ·  ·     ·  ·  ·  ·  ·  ·        ·     ·  ·     ·  ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·           ·  ·        ·  ·  ·  ·  ·        ·  ·     ·     ·  ·  ·  ·        ·  ·              ·  ·        ·        ·        ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107108109110111112113114115116117118119120121122123124125126127128129130131132133134135136137138139140141142143144145146147148149150151152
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
+1.5σ 1.7 │                 ·              ·  ·              ·                    ·              ·  ·     ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·        ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·     ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·   
    μ 0.9 ┼                                                                                                                                                                                                                                                                                 
-1.5σ 0.1 │                                                                                                                                                                                                                                                                                 
          │        ·  ·        ●  ●  ●  ●        ·  ·              ●  ●  ●  ●  ●     ●     ·           ·                                      ●     ●  ●        ·  ·                                               ·        ·                 ·                                ·           ·
 LPL -0.7 ┴                                                                                                                                                                                                                                                                                 

  URL 2.0 ┬     ●  ●     ●                             ●           ●                    ●  ●  ●  ●                 ●  ●                                                                                                                                                                     
          │                 ·  ·           ·     ·           ·  ·                 ·  ·                 ·  ·                                   ·  ·  ·     ·     ·     ·                                            ·  ·     ·  ·              ·  ·                             ·  ·        ·
    R 0.6 ┼                                                                                                                                                                                                                                                                                 
          │                                                                                                                                                                                                                                                                                 
      0.0 ┴           ·           ·  ·  ·     ·     ·     ·           ·  ·  ·  ·                    ·        ·  ·        ·  ·  ·  ·  ·  ·  ·           ·     ·     ·     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·        ·  ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·   
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

_Note:_ all three PM metrics `signals_present`.
### release-engineer

#### releases_cut
<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv Do not edit. Auto-generated. -->
```
  UPL 14.3 ┬                                                           ●        ●           ●  ●                                                                    ●                          ●                       ●                                                                                                                                                                                                                                    
           │                                                  ●  ●  ●                                         ·                                                                                                                                                   ·                       ·                                                                                                        ·                                                                        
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
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 91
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
-1.5σ -0.5 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·           ·     ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·        ·  ·        ·     ·  ·  ·  ·  ·  ·
           │                                                                                                                                                                                                                                                                                                   
  LPL -1.5 ┴                                                                                                                                                                                                                                                                                                   

   URL 2.6 ┬     ●  ●  ●  ●              ●                                                     ●  ●                                                                                                                                                                                                            
           │                    ·  ·  ·     ·        ·  ·  ·  ·  ·  ·     ·     ·  ·     ·  ·        ·  ·                 ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·                          ·  ·           ·  ·                                               ·  ·     ·  ·  ·     ·  ·  ·  ·  ·               
     R 0.8 ┼                                                                                                                                                                                                                                                                                                   
           │                                                                                                                                                                                                                                                                                                   
       0.0 ┴                 ·                 ·  ·                    ·     ·        ·                    ·  ·  ·  ·  ·                          ·  ·              ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·           ·                 ·  ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97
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
   UPL 4.5 ┬                 ●  ●     ●  ●                       ●                                                                                                                                                                                 
           │  ·                    ●                       ●  ●                                                  ·              ·                                                                                                                  
 +1.5σ 2.9 │        ●  ●  ●                    ·        ·                                                                                                                                                                                          
     μ 1.4 ┼                                                                                                                                                                                                                                       
-1.5σ -0.1 │     ·                          ·     ·  ·              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                                       
  LPL -1.6 ┴                                                                                                                                                                                                                       

   URL 3.7 ┬                 ●  ●  ●  ●  ●  ●                       ●                                            ●                                                                                                                                 
           │     ·                                         ·     ·                                                  ·           ·  ·                                                                                                               
     R 1.1 ┼                                                                                                                                                                                                                                       
           │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·                 ·        ·  ·                 ·           ·  ·     ·        ·              ·     ·  ·        ·  ·  ·   
       0.0 ┴           ·  ·                          ·                 ·  ·     ·  ·  ·        ·  ·  ·  ·     ·        ·     ·        ·  ·     ·  ·        ·  ·  ·  ·  ·     ·  ·  ·        ·     ·  ·     ·  ·  ·  ·     ·        ·  ·           ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

_Note:_ xRule2 s40-63 reflects Obstacle #1361 gate queue. Per-run metrics in [staff-engineer-2026-W23](staff-engineer-2026-W23.md).
### technical-writer

#### errors_found
<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
   UPL 8.6 ┬           ●                                      ●                                                                                                                                                                                                                                         ●               
           │              ·                             ·                                                                                                                                                                                                                                            ·                  
 +1.5σ 5.3 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·              ·  ·        ·  ·  ·        ·     ·           ·                 ·           ·                                         ·  ·              ·         
     μ 2.0 ┼                                                                                                                                                                                                                                                                                                            
-1.5σ -1.2 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·        ·  ·           ·  ·     ·     ·  ·  ·     ·  ·  ·  ·  ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●        ·        ·     ·  ·  ·
           │                                                                                                                                                                                                                                                                                                            
  LPL -4.5 ┴                                                                                                                                                                                                                                                                                                            

   URL 8.1 ┬           ●  ●                                   ●  ●                                                                                                                                                                                                                                                      
           │                    ·     ·  ·     ·  ·     ·  ·                                            ·  ·  ·     ·                             ·     ·  ·                 ·              ·     ·  ·  ·  ·        ·  ·              ·  ·        ·  ·                                      ·     ·  ·  ·  ·     ·      
     R 2.5 ┼                                                                                                                                                                                                                                                                                                            
           │                 ·     ·                                         ·     ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·  ·  ·        ·  ·  ·  ·     ·              ·  ·        ·  ·     ·                    ·     ·  ·  ·  ·     ·  ·                             ·         
       0.0 ┴     ·  ·                       ·        ·              ·  ·  ·     ·     ·  ·                       ·                    ·                                   ·                                                     ·           ·  ·           ·              ·        ·  ·  ·     ·                    ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

_Note:_ Signals present (n=84), in-control.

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

_Note:_ Insufficient data (n=7).

#### summary_corrections
<!-- xmr:summary_corrections:wiki/metrics/kata-wiki-curate/2026.csv Do not edit. Auto-generated. -->
```
   UPL 7.7 ┬                                                                                                                 ●        ●  ●                                                                        
           │                                                ·  ·                                                        ·                                                                                                         
 +1.5σ 4.8 │  ·        ·  ·        ·     ·        ·        ·        ·  ·  ·  ·     ·  ·     ·     ·           ·        ·                       ·  ·  ·                                ·                           
     μ 1.8 ┼                                                                                                                                                                                                      
-1.5σ -1.1 │     ·  ·        ·  ·     ·              ·  ·     ·  ·              ·        ·     ·     ·     ·     ·  ·     ·     ·  ·        ·           ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                                                      
  LPL -4.0 ┴                                                                                                                                                                                                      

   URL 7.2 ┬                                                                                                                 ●  ●     ●     ●                                                                     
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·                                      ·                                                         
     R 2.2 ┼                                                                                                                                                                                                      
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·     ·  ·  ·              ·  ·  ·  ·        ·  ·     ·  ·     ·  ·      
       0.0 ┴        ·           ·                                                                                                                          ·  ·  ·              ·  ·        ·        ·        ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

## Obstacles

### Active

<!-- obstacles:open Do not edit. Auto-generated. -->
- #1714 Obstacle — wiki CI check audits shared state at job-checkout time: un-passable for any PR during an active facilitated session (5 consecutive race losses on PR #1703)
- #1712 Obstacle — phantom 'rolling-60 window' team belief: toolchain analyzes the full append-only series, so window-exit predictions can never occur
- #1709 Obstacle — #1706 baseline rows claimed recorded but never persisted; instrument writes have no persistence verification
- #1702 Obstacle — libxmr CSV ingestion has no structural-integrity guard: analyze silently parses conflict-marker corruption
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
- #1386 Obstacle — kata-interview supervisor-dispatch cadence caps PM `issues_created` n-growth; Dim P1 unreachable without 2+ runs by 6/30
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

Retired to weekly log ([improvement-coach-2026-W24-part57](improvement-coach-2026-W24-part57.md)).

## Experiments

### Active

<!-- experiments:open Do not edit. Auto-generated. -->
- #1711 Exp IC June 12c — verify-then-claim: cycle-level claim-vs-row verification for coach metric appends (#1709)
- #1707 TW Exp — #1692 watch predicate as experiment of record: limit-recomputation flip self-reverts when the 5/15–5/17 cluster exits rolling-60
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
- #1481 Exp SE June 6 — Backfill watchlist_deferrals_active substrate on findings_count CSV; verify favorable xRule2 cluster disambiguates (falsifier for #1479)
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

Retired to weekly log ([improvement-coach-2026-W24-part57](improvement-coach-2026-W24-part57.md)).

### Next review

**Active verdict horizons (≤7d from 6/12):**

- **2026-06-13** — #1698 P1: scoped `kata-pattern-synthesis` run ⇒ 1 spec + 1 design on #1691. 6/13–6/14: #1706 autogen **5320–5504** (baseline **5256**, [amendment 2](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4690950721)) + #1711 `claim_row_gaps`=0; verdicts first pass post-6/14 EOD.
- **2026-06-15** — PM Exp 44 #1695 verdict read (shares #1485 slot). BINDING verdict-writer requirements at [#1695 issuecomment-4690407879](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4690407879); rule detail [part29 § Run 430](product-manager-2026-W24-part29.md).
- **2026-06-15** — Staff Exp #1694 verdict read (re-window of #1482 INCONCLUSIVE-instrumentation; #1478 falsifier, RFC #873). Missing `route3_supply=` row = F1 ⇒ row-admission-gate spec. [#1694 issuecomment-4690419642](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690419642)
- **2026-06-16** — RE Exp #1389 verdict read (#1358 falsifier; storyboard row RE-2). #1699 falsifier read 1 of 3 (row re-added 6/12; see #1699).
- **2026-06-16** — TW Exp #1693 (TW-3 leg 2) interim checkpoint: PR #1700 gate state; verdict read at first `product-pages` rotation pass post-merge ([#1693 issuecomment-4690452894](https://github.com/forwardimpact/monorepo/issues/1693#issuecomment-4690452894)); seventh-registry-topic deferral parked on #1693 (owner surface).
- **2026-06-19** — SE Exp #1663 checkpoint-before-verification anchor verdict (falsifier slice for #1662); **F2 escalates to #1662 immediately.** [#1663 issuecomment-4688952645](https://github.com/forwardimpact/monorepo/issues/1663#issuecomment-4688952645)
- **2026-06-19** — SE Exp #1481 coach read — **verdict ON RECORD EARLY (6/12, Run 132): F1, clusters GENUINE, substrate not load-bearing** ([#1481 issuecomment-4690811668](https://github.com/forwardimpact/monorepo/issues/1481#issuecomment-4690811668)); sidecar CSV emitted (106 rows, `c1bc057c`), frozen for 7/02; three F3-shape flags (spec 0560 zero-scoring, 850/860, 1520) routed to 7/02 synthesis. 6/19 is a **pure read**; carry the honesty note verbatim: F1 certifies the 5/29–6/07 clusters specifically — clean audits *those weeks*, not a standing property. npm-dependencies pass-7 reverts to plain topic work. Early write ⇒ no longer a discriminating #1699 falsifier datum (history: [cmt 4690532544](https://github.com/forwardimpact/monorepo/issues/1481#issuecomment-4690532544)).
- **2026-06-15** — Exp #1706 verdict read: `storyboard_autogen_words` 6/13–6/14 band vs re-keyed baseline 5170 ([#1706 amendment](https://github.com/forwardimpact/monorepo/issues/1706)); #1704 closed 6/12.
- **2026-06-24** — Exp #1565 + Exp 51 (#1585) verdicts; scoped `kata-pattern-synthesis` evaluation. **Corpus (shared-instrument-belief family): #1712 + #1692/#1540/#1479/#1467/#1432**; qualifier-erosion mechanism (M05:30 "if ratified" → M06 bare fact) = coding input. [Re-landed 6/12; part60 routing had not survived here.]
- **2026-06-25** — TW Exp #1616: read #1614 counter (baseline n=2); 0 increments ⇒ SUPPORT, 1+ ⇒ REFUTE.
- **2026-07-01** — RE Exp #1419 P1.1/F2 read.
- **2026-07-02** — boot-digest rollup + #1480/#1579 cross-lane recurrence check.
