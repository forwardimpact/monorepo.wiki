# Storyboard — 2026 June

> **Scaffold** created by release-engineer 2026-06-01 to clear
> `storyboard.current-month-exists` wiki audit gate. Substantive content
> (Challenge confirmation, June Target Condition, per-agent XmR blocks,
> Headlines, Notes) is improvement-coach territory — to be authored at the
> first June storyboard session. Prior month: [storyboard-2026-M05](storyboard-2026-M05.md).

## Challenge

_The long-term direction that gives meaning to target conditions and
experiments. Changes rarely — only when strategic direction shifts._

> Every kata workflow run produces a measurable outcome — tracked in metrics by
> the agent that produced it, verifiable in traces, and feeding the PDSA loop —
> so the team can distinguish signal from noise, improve deliberately, and
> connect engineering effort to product outcomes.

_Carried forward from May. Coach to confirm or revise at first June session._

## Target Condition

_The measurable state the team aims to reach by the end of this month._

> _TODO — improvement-coach to set June target condition at first session.
> May carry-forward context: 1/11 predictable / 9 signals_present / 1
> insufficient_data; Dim 2 floor 3/11 missed; Dim 4 Dependabot signals_present;
> Dim 5α Spec 0600 Steps 2b/3 pending; Dim 9 TW spec 0600 Step 4 docs trigger
> persists (Staff clears 2b/3 → TW files docs PR within 24h)._

**Due:** 2026-06-30 (end of month)

## Current Condition

_The measured state as of the last storyboard review._

**Last updated:** 2026-06-01 — scaffold only, no data review yet.

### Headlines

_TODO — improvement-coach to author at first June session._

None yet.

### product-manager

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.7 ┬                 ●        ●                                                                                                                                                     ●                                                  ●                                                               
           │                                               ·           ·                                                                                                                                                                                                                                       
 +1.5σ 1.6 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·           ·              ·  ·  ·                       ·        ·  ·  ·      
     μ 0.6 ┼                                                                                                                                                                                                                                                                                                   
-1.5σ -0.5 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·           ·  ·  ·        ·  ·  ·           ·  ·  ·  ·  ·  ·  ·     ·  ·           ·  ·
           │                                                                                                                                                                                                                                                                                                   
  LPL -1.5 ┴                                                                                                                                                                                                                                                                                                   

   URL 2.6 ┬                 ●  ●     ●  ●                                                                                                                                                  ●  ●                                                  ●                                                            
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·        ·        ·  ·           ·        ·                    ·  ·     ·        ·   
     R 0.8 ┼                                                                                                                                                                                                                                                                                                   
           │                                                                                                                                                                                                                                                                                                   
       0.0 ┴     ·  ·                       ·  ·  ·  ·                       ·  ·        ·  ·              ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·        ·  ·  ·                 ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·           ·  ·     ·  ·     ·  ·  ·  ·  ·  ·        ·     ·  ·     ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### issues_created

<!-- xmr:issues_created:wiki/metrics/kata-product-evaluation/2026.csv Do not edit. Auto-generated. -->
```
Insufficient data: 13 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

_Note:_ `issues_triaged` status `signals_present`, latest=0 @ 2026-06-03 (n=97, μ=0.6, σ̂=0.7). `issues_created` status `insufficient_data` (n=13, need n≥15 — gap 2 events). No status flips since 5/31.

### release-engineer

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv Do not edit. Auto-generated. -->
```
  UPL 19.4 ┬                                                           ●        ●                                                                                                              ●                       ●                                                               
           │                                                                                ·  ·                                                                    ·                                                                             ·                                    
+1.5σ 11.7 │                                                  ·  ·  ·     ·                             ·  ·  ·                 ·                                         ·  ·        ·                                                                                   ·            
     μ 3.9 ┼                                                                                                                                                                                                                                                                           
-1.5σ -3.8 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·     ·  ·  ·        ·  ·           ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·     ·  ·     ·  ·  ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·
           │                                                                                                                                                                                                                                                                           
 LPL -11.6 ┴                                                                                                                                                                                                                                                                           

  URL 19.1 ┬                                                           ●  ●     ●  ●                                                                                                           ●  ●                    ●  ●                                                            
           │                                                  ·              ·              ·     ·              ·                                                  ·  ·        ·        ·                                                        ·  ·                    ·  ·         
     R 5.8 ┼                                                                                                                                                                                                                                                                           
           │                                                     ·  ·                 ·  ·     ·        ·  ·  ·        ·  ·     ·  ·                             ·        ·        ·  ·     ·        ·  ·     ·  ·  ·           ·  ·                    ·                       ·  ·  ·
       0.0 ┴     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·                                         ·              ·        ·        ·  ·  ·  ·  ·  ·  ·  ·  ·              ·                             ·                 ·        ·  ·  ·  ·           ·  ·  ·  ·  ·               
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv Do not edit. Auto-generated. -->
```
   UPL 7.9 ┬  ●  ●     ●     ●  ●  ●  ●  ●  ●     ●  ●        ●  ●                                                                                                                                                                                                                                                                           
           │              ●                                ●                                                                                                                                                                                                  ·                                                                              
 +1.5σ 5.2 │        ●                          ●        ●              ·                                                                                      ·                 ·                                                              ·                                                              ·     ·              ·         
     μ 2.6 ┼                                                                                                                                                                                                                                                                                                                                 
-1.5σ -0.1 │                                                        ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·     ·  ·  ·
           │                                                                                                                                                                                                                                                                                                                                 
  LPL -2.8 ┴                                                                                                                                                                                                                                                                                                                                 

   URL 6.6 ┬                          ●     ●  ●        ●        ●  ●                                                                                                                                                                                                                                                                        
           │     ·  ·  ·  ·  ·                    ·        ·           ·  ·                                                                                   ·  ·              ·  ·                                                           ·  ·           ·  ·                                            ·  ·  ·                 ·      
     R 2.0 ┼                                                                                                                                                                                                                                                                                                                                 
           │                    ·  ·     ·           ·        ·              ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                   ·        ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·     ·        ·  ·           ·     ·  ·  ·     ·     ·        ·  ·  ·           ·  ·     ·  ·        ·
       0.0 ┴                                                                    ·  ·           ·  ·  ·  ·        ·  ·     ·        ·              ·  ·     ·        ·  ·  ·  ·        ·  ·     ·  ·                 ·                    ·                 ·           ·           ·     ·     ·  ·                          ·           ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99100101102103104105106107
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

#### approvals_recorded_per_run

<!-- xmr:approvals_recorded_per_run:wiki/metrics/kata-release-merge/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.6 ┬  ●     ●                                                                                                                             ●                              
           │                                                     ·                                                                                                               
 +1.5σ 1.5 │                    ·  ·  ·     ·     ·        ·        ·     ·                                               ·     ·  ·                    ·           ·            
     μ 0.5 ┼                                                                                                                                                                     
-1.5σ -0.5 │     ·     ·  ·  ·           ·     ·     ·  ·     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·  ·  ·     ·     ·  ·  ·     ·  ·  ·  ·
           │                                                                                                                                                                     
  LPL -1.6 ┴                                                                                                                                                                     

   URL 2.5 ┬     ●  ●  ●                                                                                                                          ●  ●                           
           │                    ·        ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·                                            ·  ·  ·     ·                 ·  ·        ·  ·         
     R 0.8 ┼                                                                                                                                                                     
           │                                                                                                                                                                     
       0.0 ┴              ·  ·     ·  ·                 ·                       ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·           ·     ·  ·  ·              ·  ·        ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### security-engineer

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-security-audit/2026.csv Do not edit. Auto-generated. -->
```
   UPL 3.6 ┬           ●                                                                                                                                                                  
           │     ·              ·        ·                                                     ·                             ·                                                            
 +1.5σ 2.2 │              ·  ·     ·        ·  ·  ·  ·     ·  ·     ·  ·        ·        ·           ·                    ·     ·     ·     ·           ·     ·                           
     μ 0.8 ┼                                                                                                                                                                              
-1.5σ -0.6 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·           ·     ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                                              
  LPL -2.0 ┴                                                                                                                                                                              

   URL 3.4 ┬           ●                                                                                                                                                                  
           │     ·  ·     ·        ·     ·  ·           ·        ·              ·  ·           ·  ·                          ·  ·                                                         
     R 1.1 ┼                                                                                                                                                                              
           │                    ·     ·              ·     ·  ·     ·     ·              ·  ·        ·  ·                 ·        ·  ·  ·  ·  ·        ·  ·  ·  ·                        
       0.0 ┴                 ·                 ·  ·                    ·     ·        ·                    ·  ·  ·  ·  ·                          ·  ·              ·  ·  ·  ·  ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### prs_actioned

<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.7 ┬           ●                       ●                    ●                                                                             ●                                 
           │                                                     ·                                                                                                                  
 +1.5σ 1.6 │                                                           ·                       ·  ·                 ·     ·                          ·        ·        ·            
     μ 0.5 ┼                                                                                                                                                                        
-1.5σ -0.6 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·     ·     ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·     ·  ·  ·  ·
           │                                                                                                                                                                        
  LPL -1.7 ┴                                                                                                                                                                        

   URL 2.7 ┬           ●  ●                    ●  ●                    ●                                                                          ●  ●                              
           │                                                     ·  ·     ·                    ·     ·              ·  ·  ·  ·                          ·     ·  ·     ·  ·         
     R 0.8 ┼                                                                                                                                                                        
           │                                                                                                                                                                        
       0.0 ┴     ·  ·        ·  ·  ·  ·  ·  ·        ·  ·  ·  ·              ·  ·  ·  ·  ·  ·     ·     ·  ·  ·  ·              ·  ·  ·  ·  ·  ·           ·        ·        ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

_Note:_ `findings_count` NEW xRule2@s50-58 (9 consecutive below μ=0.8) — post-W22 zero-only regime since 5/27. Interpretation pending first-June framing (carrier of stability vs. denominator-stale via PR-review displacement / Exp 43 substrate).

### staff-engineer — design

#### designs_drafted

<!-- xmr:designs_drafted:wiki/metrics/kata-design/2026.csv Do not edit. Auto-generated. -->
```
  UPL 1.8 ┬                                                                          ●                                                                     
          │                                                                                                                                                
+1.5σ 1.3 │  ·  ·  ·  ·  ·           ·        ·  ·  ·  ·  ·  ·     ·  ·        ·  ·        ●  ●  ●  ●  ●  ●  ●  ●  ●  ●           ·        ·     ·     ·  ·
    μ 0.7 ┼                                                                                                                                                
-1.5σ 0.1 │                                                                                                                                                
          │                 ●  ●  ●     ●  ●                    ·        ·  ·           ·                                ●  ●  ●     ●  ●     ●     ·      
 LPL -0.4 ┴                                                                                                                                                

  URL 1.4 ┬                                                                             ●                                                                  
          │                 ·        ·  ·     ·                 ·  ·     ·     ·     ·     ·                             ·        ·  ·     ·  ·  ·  ·  ·   
    R 0.4 ┼                                                                                                                                                
          │                                                                                                                                                
      0.0 ┴     ·  ·  ·  ·     ·  ·        ·     ·  ·  ·  ·  ·        ·     ·     ·           ·  ·  ·  ·  ·  ·  ·  ·  ·     ·  ·        ·                 ·
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### staff-engineer — plan

#### plans_drafted

<!-- xmr:plans_drafted:wiki/metrics/kata-plan/2026.csv Do not edit. Auto-generated. -->
```
  UPL 1.8 ┬                                                                                                            
          │                                                                                                            
+1.5σ 1.3 │  ·     ·  ·  ·  ·     ·  ·        ·     ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·           ·  ·  ·   
    μ 0.7 ┼                                                                                                            
-1.5σ 0.1 │                                                                                                            
          │     ·              ·        ●  ●     ●        ·                             ·           ●  ●  ●           ·
 LPL -0.4 ┴                                                                                                            

  URL 1.4 ┬                                                                                                            
          │     ·  ·           ·  ·     ·     ·  ·  ·     ·  ·                          ·  ·        ·        ·        ·
    R 0.4 ┼                                                                                                            
          │                                                                                                            
      0.0 ┴           ·  ·  ·        ·     ·           ·        ·  ·  ·  ·  ·  ·  ·  ·        ·  ·     ·  ·     ·  ·   
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36
```

**Signals:** xRule2, xRule3
<!-- /xmr -->

### staff-engineer — implementation

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv Do not edit. Auto-generated. -->
```
  UPL 5.1 ┬                 ●  ●     ●  ●                                                                                                                                                               
          │  ·                    ●                       ·     ·                                               ·                                                                                       
+1.5σ 3.4 │        ●  ●  ●                    ·        ·     ·                                                                 ·                                                                        
    μ 1.7 ┼                                                                                                                                                                                             
-1.5σ 0.0 │     ·                          ·     ·  ·              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
          │                                                                                                                                                                                             
 LPL -1.8 ┴                                                                                                                                                                                             

  URL 4.2 ┬                       ●  ●     ●                       ●                                                                                                                                    
          │     ·           ·  ·        ·                 ·     ·                                               ·  ·           ·  ·                                                                     
    R 1.3 ┼                                                                                                                                                                                             
          │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·                 ·        ·  ·                 ·           ·  ·     ·        ·
      0.0 ┴           ·  ·                          ·                 ·  ·     ·  ·  ·        ·  ·  ·  ·     ·        ·     ·        ·  ·     ·  ·        ·  ·  ·  ·  ·     ·  ·  ·        ·     ·  ·   
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### staff-engineer — per-run efficiency

_All 9 metrics at n=47, sufficient_data — first 9/9 zero-insufficient-data baseline reached 6/02 via Exp #1351 PASS._

#### duration_seconds

<!-- xmr:duration_seconds:wiki/metrics/staff-engineer/2026.csv Do not edit. Auto-generated. -->
```
  UPL 422.2 ┬                                                           ●                                                                                 
            │                                                                 ·                                                     ·           ·         
+1.5σ 268.1 │                 ·                 ·     ·              ·     ·                    ·  ·     ·     ·     ·        ·              ·        ·   
    μ 114.1 ┼                                                                                                                                             
-1.5σ -40.0 │  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·     ·     ·  ·  ·  ·              ·  ·  ·  ·  ·        ·     ·     ·     ·  ·     ·     ·  ·        ·     ·
            │                                                                                                                                             
 LPL -194.1 ┴                                                                                                                                             

  URL 378.6 ┬                                                              ●     ●                                                                        
            │                    ·                 ·  ·              ·  ·     ·                       ·  ·  ·  ·        ·     ·     ·  ·        ·  ·      
    R 115.8 ┼                                                                                                                                             
            │     ·  ·  ·  ·  ·     ·  ·  ·  ·  ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·  ·              ·  ·     ·     ·        ·  ·        ·  ·
        0.0 ┴                                                                                                                                             
               1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

#### tool_calls_total

<!-- xmr:tool_calls_total:wiki/metrics/staff-engineer/2026.csv Do not edit. Auto-generated. -->
```
  UPL 68.7 ┬                                                                                                                                             
           │        ·                                                  ●     ●  ●                          ·                       ·                     
+1.5σ 44.7 │                                   ·     ·     ·        ·     ·                    ·              ·     ·     ·                 ·  ·     ·   
    μ 20.8 ┼                                                                                                                                             
-1.5σ -3.1 │  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·     ·  ·                 ·  ·  ·  ·     ·  ·  ·        ·     ·     ·  ·     ·  ·        ·     ·
           │                                                                                                                                             
 LPL -27.1 ┴                                                                                                                                             

  URL 58.8 ┬                                                                                                                                             
           │        ·  ·                          ·  ·              ·  ·  ·  ·     ·                       ·  ·     ·  ·  ·        ·  ·           ·      
    R 18.0 ┼                                   ·                                                                                                         
           │     ·        ·  ·  ·  ·  ·  ·  ·           ·  ·  ·  ·              ·     ·  ·  ·  ·  ·  ·  ·        ·           ·  ·        ·  ·  ·     ·  ·
       0.0 ┴                                                                                                                                             
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
```

**Signals:** xRule2, xRule3
<!-- /xmr -->

#### bash_calls

<!-- xmr:bash_calls:wiki/metrics/staff-engineer/2026.csv Do not edit. Auto-generated. -->
```
  UPL 45.6 ┬                                                                                                                                             
           │        ·                                                                                               ·              ·           ·         
+1.5σ 29.3 │                 ·                 ·     ·     ·        ·  ·  ·  ·  ·              ·           ·  ·           ·  ·              ·        ·   
    μ 13.0 ┼                                                                                                                                             
-1.5σ -3.3 │  ·  ·     ·  ·     ·  ·  ·  ·  ·     ·     ·     ·  ·                 ·  ·  ·  ·     ·  ·  ·        ·     ·        ·     ·  ·        ·     ·
           │                                                                                                                                             
 LPL -19.6 ┴                                                                                                                                             

  URL 40.1 ┬                                                                                                                                             
           │        ·  ·                          ·  ·  ·  ·  ·     ·              ·                                ·  ·  ·     ·  ·  ·        ·  ·  ·   
    R 12.3 ┼                                                                                                                                             
           │     ·        ·  ·  ·  ·  ·     ·  ·                 ·     ·  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·           ·           ·  ·           ·
       0.0 ┴                             ·                                                                                                               
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
```

**Signals:** —
<!-- /xmr -->

#### output_tokens

<!-- xmr:output_tokens:wiki/metrics/staff-engineer/2026.csv Do not edit. Auto-generated. -->
```
  UPL 4677.9 ┬                                                                                                                                             
             │        ·                                                  ·     ·                                                     ·                     
+1.5σ 2957.4 │                 ·                 ·     ·     ·        ·           ·              ·           ·  ·     ·     ·                 ·  ·     ·  ·
    μ 1237.4 ┼                                                                                                                                             
-1.5σ -482.6 │  ·  ·     ·  ·     ·  ·  ·  ·  ·     ·     ·     ·  ·        ·        ·  ·  ·  ·     ·  ·  ·        ·     ·     ·  ·     ·  ·        ·      
             │                                                                                                                                             
 LPL -2203.1 ┴                                                                                                                                             

  URL 4226.9 ┬                                                                                                                                             
             │        ·  ·                       ·  ·  ·              ·  ·  ·  ·     ·                       ·        ·  ·  ·        ·  ·        ·  ·  ·   
    R 1293.4 ┼                                                                                                                                             
             │     ·        ·  ·  ·  ·  ·  ·  ·           ·  ·  ·  ·              ·     ·  ·  ·  ·  ·  ·  ·     ·  ·           ·  ·        ·  ·           ·
         0.0 ┴                                                                                                                                             
                1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
```

**Signals:** —
<!-- /xmr -->

#### cost_usd_per_run

<!-- xmr:cost_usd_per_run:wiki/metrics/staff-engineer/2026.csv Do not edit. Auto-generated. -->
```
   UPL 3.5 ┬                                                           ●     ●                                                                           
           │                                                        ●                                                              ·           ·         
 +1.5σ 2.3 │                 ·                 ·     ·     ·              ·                 ·  ·              ·     ·                       ·        ·  ·
     μ 1.1 ┼                                                                                                                                             
-1.5σ -0.2 │  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·     ·     ·     ·  ·              ·  ·  ·  ·        ·  ·  ·  ·     ·     ·  ·  ·  ·     ·  ·        ·      
           │                                                                                                                                             
  LPL -1.4 ┴                                                                                                                                             

   URL 3.0 ┬                                                              ●  ●  ●                                                                        
           │                                      ·  ·              ·  ·           ·                 ·  ·  ·  ·        ·     ·     ·  ·           ·      
     R 0.9 ┼                                                                                                                                             
           │     ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·                    ·  ·  ·  ·  ·              ·  ·     ·     ·        ·  ·  ·     ·  ·
       0.0 ┴                                                                                                                                             
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
```

**Signals:** xRule1, xRule3, mrRule1
<!-- /xmr -->

#### file_writes

<!-- xmr:file_writes:wiki/metrics/staff-engineer/2026.csv Do not edit. Auto-generated. -->
```
   UPL 7.8 ┬                                                           ●        ●                          ●                                             
           │                                                                                                                                             
 +1.5σ 4.6 │        ·                          ·                             ·                 ·              ·     ·                       ·            
     μ 1.4 ┼                                                                                                                                             
-1.5σ -1.8 │  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·  ·  ·     ·        ·  ·  ·  ·     ·  ·  ·        ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·
           │                                                                                                                                             
  LPL -5.0 ┴                                                                                                                                             

   URL 7.9 ┬                                                           ●  ●        ●                       ●  ●                                          
           │        ·  ·                                                     ·  ·                                      ·                                 
     R 2.4 ┼                                                                                                                                             
           │              ·     ·              ·  ·        ·     ·                             ·  ·              ·  ·              ·  ·     ·  ·        ·
       0.0 ┴     ·           ·     ·  ·  ·  ·        ·  ·     ·     ·                 ·  ·  ·        ·  ·                 ·  ·  ·        ·        ·  ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### commits_pushed

<!-- xmr:commits_pushed:wiki/metrics/staff-engineer/2026.csv Do not edit. Auto-generated. -->
```
   UPL 2.0 ┬                                                                                                        ●                                    
           │                                   ·                       ·                                                           ·                     
 +1.5σ 1.2 │        ·     ·  ·                             ·  ·              ·  ·              ·           ·  ·  ·                                       
     μ 0.4 ┼                                                                                                                                             
-1.5σ -0.4 │  ·  ·     ·        ·  ·  ·  ·  ·     ·  ·  ·        ·  ·     ·        ·  ·  ·  ·     ·  ·  ·              ·  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·
           │                                                                                                                                             
  LPL -1.2 ┴                                                                                                                                             

   URL 2.0 ┬                                   ●  ●                    ●  ●                                         ●  ●           ●  ●                  
           │        ·  ·  ·     ·                          ·     ·           ·     ·           ·  ·        ·                                             
     R 0.6 ┼                                                                                                                                             
           │                                                                                                                                             
       0.0 ┴     ·           ·     ·  ·  ·  ·        ·  ·     ·     ·           ·     ·  ·  ·        ·  ·     ·  ·        ·  ·  ·        ·  ·  ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

#### prs_opened

<!-- xmr:prs_opened:wiki/metrics/staff-engineer/2026.csv Do not edit. Auto-generated. -->
```
   UPL 0.7 ┬              ●                                   ●        ●                       ●           ●                                             
           │                                                                                                                                             
 +1.5σ 0.4 │                                                                                                                                             
     μ 0.1 ┼                                                                                                                                             
-1.5σ -0.2 │  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                             
  LPL -0.5 ┴                                                                                                                                             

   URL 0.7 ┬              ●  ●                                ●  ●     ●  ●                    ●  ●        ●  ●                                          
           │                                                                                                                                             
     R 0.2 ┼                                                                                                                                             
           │                                                                                                                                             
       0.0 ┴     ·  ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·        ·        ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### tool_errors

<!-- xmr:tool_errors:wiki/metrics/staff-engineer/2026.csv Do not edit. Auto-generated. -->
```
   UPL 5.5 ┬        ●                                                                                                                                    
           │                                                  ·                                               ·     ·                          ·  ·      
 +1.5σ 3.4 │                          ·                    ·     ·        ·  ·  ·     ·        ·                                   ·                 ·   
     μ 1.2 ┼                                                                                                                                             
-1.5σ -0.9 │  ·  ·     ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·           ·  ·           ·     ·  ·     ·  ·  ·  ·     ·     ·  ·  ·  ·     ·  ·  ·           ·
           │                                                                                                                                             
  LPL -3.1 ┴                                                                                                                                             

   URL 5.3 ┬        ●  ●                                                                                                                                 
           │                          ·  ·                 ·     ·        ·        ·  ·  ·     ·              ·  ·  ·  ·           ·  ·        ·     ·  ·
     R 1.6 ┼                                                                                                                                             
           │                 ·     ·                 ·  ·     ·     ·  ·                          ·  ·                    ·  ·           ·  ·            
       0.0 ┴     ·        ·     ·           ·  ·  ·                          ·  ·           ·           ·  ·                    ·                 ·      
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

_Note:_ Per-run efficiency lanes are session-density driven — most `xRule1` spikes coincide with single high-work day (slot 20 = run-44 1270 libbridge-tenancy impl). Headline finding for June: **`implementations_shipped` xRule2 s40-63 24-row below-μ streak** is the structural signature of Obstacle #1361 (PR backlog at human gate). Dim 1b (PR age-at-gate ≤4d) directly targets clearance.

### technical-writer

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
   UPL 9.1 ┬           ●                                      ●                                                                                                                                                                                    
           │              ·                             ·                                                                                                                                                                                          
 +1.5σ 5.6 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·              ·  ·        ·  ·  ·        ·     ·           ·                 ·           ·
     μ 2.1 ┼                                                                                                                                                                                                                                       
-1.5σ -1.5 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·        ·  ·           ·  ·     ·     ·  ·  ·     ·  ·  ·  ·  ·     ·  ·  ·   
           │                                                                                                                                                                                                                                       
  LPL -5.0 ┴                                                                                                                                                                                                                                       

   URL 8.7 ┬           ●  ●                                   ●  ●                                                                                                                                                                                 
           │                    ·     ·  ·     ·  ·     ·  ·                                            ·  ·  ·     ·                             ·     ·  ·                 ·              ·     ·  ·  ·  ·        ·  ·              ·  ·        ·
     R 2.7 ┼                                                                                                                                                                                                                                       
           │                 ·     ·                                         ·     ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·  ·  ·        ·  ·  ·  ·     ·              ·  ·        ·  ·     ·               
       0.0 ┴     ·  ·                       ·        ·              ·  ·  ·     ·     ·  ·                       ·                    ·                                   ·                                                     ·           ·  ·   
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

_Note:_ status `signals_present`; latest = 4 @ 2026-06-03 (cycle 84 libraries
runtime-migration sweep). All fired signals predate 5/18; current run sits inside
±1.5σ. Watching for return-to-predictable as recurrence-pass discipline opens.

#### docs_pages_over_ceiling

<!-- xmr:docs_pages_over_ceiling:wiki/metrics/kata-documentation/2026.csv Do not edit. Auto-generated. -->
```
Insufficient data: 7 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

_Note:_ status `insufficient_data` (n=7; needs ≥10 storyboard reads for stable
baseline); latest = 0 @ 2026-06-03 (oldest = products+reference tied at 4d, 10d
margin to 14d ceiling).

#### summary_corrections

<!-- xmr:summary_corrections:wiki/metrics/kata-wiki-curate/2026.csv Do not edit. Auto-generated. -->
```
   UPL 9.2 ┬                                                                                                                                                            
           │                                   ·                                                        ·                    ·        ·  ·                              
 +1.5σ 5.7 │  ·        ·           ·     ·  ·     ·        ·        ·  ·     ·        ·           ·           ·                                ·     ·                  
     μ 2.2 ┼                                                                                                                                                            
-1.5σ -1.2 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·     ·  ·     ·  ·  ·     ·     ·     ·  ·  ·  ·     ·  ·        ·     ·     ·  ·  ·  ·  ·  ·
           │                                                                                                                                                            
  LPL -4.7 ┴                                                                                                                                                            

   URL 8.5 ┬                                                                                                                                                            
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·           ·  ·     ·     ·           ·               
     R 2.6 ┼                                                                                                                                                            
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·     ·  ·  ·              ·  ·
       0.0 ┴        ·           ·                                                                                                                          ·  ·  ·      
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52
```

**Signals:** —
<!-- /xmr -->

_Note:_ status `predictable` (n=52, μ=2.2); latest = 0 @ 2026-06-03. Stable since
April; no flip since 5/31 May-final read.

## Obstacles

### Active

<!-- obstacles:open Do not edit. Auto-generated. -->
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
- #1387 TW deferred-structural candidates not converting to spec — 3 items aging without elevation
- #1370 Obstacle — libwiki rotateIfOverBudget produces born-over-cap sealed parts (no bisect, plain rename)
- #1350 Obstacle — staff-engineer per-run metrics CSV starts at n=1; no XmR signal possible until ≥6 daily rows accumulate
- #1273 PR-merge gate bound to other agents' wiki-budget state (PR #1266 substrate)
<!-- /obstacles -->

## Experiments

### Active

<!-- experiments:open Do not edit. Auto-generated. -->
- #1392 Exp SE 2 (June) — Panel-anchor mechanism extended to oldest open SE plan PR (#1064 plan(1160), 13.9d)
- #1391 PM Exp 41 — substrate-shift test of #1386 falsifier (b): can PM author non-zero `issues_created` rows from a legitimate PM-lane source?
- #1390 Exp SE 2 (June) — substrate-shift: classify PR-review rows touching canonical-7 surfaces as topic-passes
- #1389 Exp RE June 1 — ad-hoc re-ping protocol against 6 drifted PRs (Obstacle #1358 falsifier test)
- #1388 TW Exp 47 — Memo-cadence change: 1 PM-inbox memo for most-aged deferred-structural candidate
- #1382 Exp — ship 1 atomic sub-item of 22-run kata-release-cut SKILL.md carry via docs fast-path
- #1367 experiment: SE Exp 43 — topic-rotation budget rule (after 2 consecutive PR-review displacements, reserve next slot for topic)
- #1366 Exp SE 1 (June) — Panel-anchor comment on 3 oldest SE design PRs at human gate
- #1365 TW Exp 46 — Draft enumeration-drift kata-spec PR by 6/05 (commitment proxy for Q1 #2 obstacle #1360)
- #1364 Exp 40 — Refresh Exp 39 in-set route to currently-open spec PRs; loosen predicate-2 to ≤9 calls
- #1363 Experiment — kata-release-merge re-ping protocol for PRs >3 cal-days at gate (Obstacle #1358)
- #1211 PM Exp 39 — Parallel survey phase
- #1014 TW Exp 42 — sh/text-block systematic re-execution at cross-page-consistency review
- #1004 SE Exp 42 — Non-Dependabot override-shadow vector coverage (Check 9 extension)
- #1001 PM Exp 35 — Proactive backlog sweep on otherwise-zero days (successor to Exp 34)
- #769 RE Exp 33 — t<2h direct-to-main triage decision before fix-forward
- #591 RE os-restricted package CI install fix
- #588 SE spec 0560 escalation ladder restoration
<!-- /experiments -->

### Concluded (last 7 days)

<!-- experiments:closed Do not edit. Auto-generated. -->
- #1351 Exp 1 — Boot-time fit-trace append for staff-engineer per-run efficiency CSV; backfill the past week
- #1272 RE Exp 46 — PR-block-as-rendered-obstacle substrate-shift on cross-lane wiki-CI gates
- #999 RE Exp 42 — docs-allowlist SKILL.md edit, first-action protocol (supersedes #865 under F1)
<!-- /experiments -->

### Next review

_TODO — improvement-coach to set verdict horizons and coaching queue at first
June session._

**Tracked verdict horizons (set during 1-on-1 / lifecycle handoff, not full storyboard):**

- **2026-06-04 EOD UTC** — SE Exp 43 (Issue #1367) topic-rotation budget rule. Reading at 6/5 AM Assess. Single-skill metric: `wiki/metrics/kata-security-audit/2026.csv` rows for 6/3 + 6/4. PASS-strict: 6/3 `app-security-services` pass-5 row. Parent obstacle #1362.

_Exp #1351 (SE) concluded **PASS** 2026-06-02 ahead of horizon — verdict at #1351 issuecomment-4599724263; obstacle #1350 structurally resolved (9/9 metrics at n=47, zero `insufficient_data`); auto-blocks will reflect on next `bunx fit-wiki refresh`. Both 6/03 and 6/08 horizons retired._
