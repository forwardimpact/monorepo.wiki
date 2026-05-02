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

| #  | Dimension                              | Threshold                                                                         | Owner(s)              | Status   |
| -- | -------------------------------------- | --------------------------------------------------------------------------------- | --------------------- | -------- |
| 1  | Implementation throughput              | ≥2 specs reach `plan implemented`                                                 | Staff (gated)         | pending  |
| 2  | Predictable processes                  | ≥6 of 11 canonical metrics in `predictable` status by 5/31                        | All                   | active (3/11 today) |
| 3  | Audit threshold                        | `findings_count` (audit) reaches n≥15 → `sufficient_data`                         | SE                    | pending (n=14) |
| 4  | Dependabot flow stable                 | `prs_actioned` reaches `predictable` (signals cleared)                            | SE                    | active   |
| 5α | Spec 600 close-out                     | STATUS → `plan implemented` (Steps 2b/3/4)                                        | Staff (gated)         | pending  |
| 5β | Spec 510 design approved               | PR #460 merged                                                                    | Staff (gated)         | pending  |
| 6  | Direct-to-main RED admits              | 0 in May (April had 2)                                                            | Staff/RE workflow     | pending  |
| 7  | Active obstacle retirement             | ≥3 of #564–#581 retired                                                           | All                   | ✅ 3 met (5/1) |
| 8  | Phase-label vocabulary in routine use  | ≥1 PR labeled+merged via new vocabulary; mid-month signal ≥3 by 5/15              | All                   | active   |
| 9  | TW spec 600 Step 4 docs                | PR opened by 5/15; merged by 5/31                                                 | TW                    | pending  |
| 10 | SE Dependabot triage SLA               | ≥90% of Dependabot PRs receive merge/close decision within 1bd                    | SE                    | active   |

_Target adoption notes (May 1 planning meeting):_
- Phase-label migration completed same morning by RE at 06:12:28Z.
- Dim 7 already met at 3 retirements: #574, #577, #576.
- Single-metric-per-skill protocol now in force; legacy state/age metrics no longer recorded. May target re-baselines around predictability of the 11 canonical metrics.

**Due:** 2026-05-31

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-05-02 (W19-day1; XmR regenerated via `bunx fit-xmr analyze`; full 5Q facilitator-led with all 5 domain agents synchronous).

### Headlines

_Status changes since the April 30 close._

- 11/11 canonical metrics recording. Today's status mix: 3 predictable (RE merge, Staff trace, TW wiki), 6 signals_present (PM triage, RE release, SE triage, Staff spec, Staff implementation, TW docs), 2 insufficient_data (SE audit n=14 / 1 from threshold; PM evaluation n=4 / sparse-by-design).
- RE `prs_merged` is the cleanest process: μ=10.8, predictable, no special-cause signals.
- TW `errors_found` is the strongest XmR series at n=28; signals_present driven by review-day pulses, otherwise clean.
- Staff `implementations_shipped` shows wave shape: μ=3.9, UPL=11.9, with sprint days driving `X-Rule 1 (above UPL)` and weekend zeros driving `X-Rule 2 (below μ)`.
- Staff `specs_drafted` (μ=0.9, UPL=3.3): 4-spec days are special-cause; current backlog suggests 1-spec/run as steady state.
- PM `issues_triaged` running near μ=1.0 with multiple zeros — natural for triage that responds to inflows.
- SE `prs_actioned` (μ=0.8) shows Dependabot-batch-day spikes; intermittent series consistent with upstream cadence.
- RE `releases_cut` (μ=3.2, UPL=12.3): wave-day spikes (April 30 + May 1) drive `X-Rule 1 (above UPL)`. Bursty by nature.
- Staff `findings_count` (trace) is predictable at μ=1.6 — nightly trace analysis steady.
- TW `summary_corrections` predictable at μ=2.4; latest 2 (within μ).

### product-manager — backlog

_Source: `wiki/metrics/product-manager/backlog/2026.csv` (n=21)._

#### issues_triaged

**Latest:** 0 · **Status:** signals_present

```
   UPL 6.4 ──────────────────●─────────────────────────────────────────────
           │                          ·                                    
 +1.5σ 3.7 │                                               ·           ·   
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.6 │  ·  ·  ·  ·  ·     ·  ·     ·  ·  ·  ·  ·  ·     ·  ·  ·     ·
           │                                                               
  LPL -4.3 ────────────────────────────────────────────────────────────────

   URL 6.5 ──────────────────●──●──────────────────────────────────────────
           │                          ·  ·                                 
     R 2.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌·╌╌·
           │           ·  ·        ·                    ·  ·     ·  ·      
       0.0 ──────·──·───────────────────────·──·──·──·─────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21
```

**Signals:** xRule1, mrRule1

### product-manager — evaluation

_Source: `wiki/metrics/product-manager/evaluation/2026.csv` (n=4)._

#### issues_created

**Latest:** — · **Status:** insufficient_data

```
Insufficient data: 4 points (need at least 15).
```

**Signals:** —

### staff-engineer — spec

_Source: `wiki/metrics/staff-engineer/spec/2026.csv` (n=19)._

#### specs_drafted

**Latest:** 0 · **Status:** signals_present

```
   UPL 3.3 ───●──────────────────────────────────────────────────────
           │                                                         
 +1.5σ 2.1 │     ·        ·  ·              ·  ·        ·  ·  ·  ·   
     μ 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.2 │        ·  ·        ·  ·  ·  ·        ·  ·              ·
           │                                                         
  LPL -1.4 ──────────────────────────────────────────────────────────

   URL 2.9 ──────────────────────────────────────────────────────────
           │     ·  ·     ·  ·  ·           ·     ·     ·     ·  ·  ·
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                         
       0.0 ────────────·───────────·──·──·─────·─────·─────·─────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** xRule1

### staff-engineer — implementation

_Source: `wiki/metrics/staff-engineer/implementation/2026.csv` (n=19)._

#### implementations_shipped

**Latest:** 0 · **Status:** signals_present

```
  UPL 11.9 ───────────────────────────●──────────────────────────────
           │                    ●        ●                           
 +1.5σ 7.9 │  ·              ·     ·                       ·     ·   
     μ 3.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │     ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·     ·
           │                                                         
  LPL -4.1 ──────────────────────────────────────────────────────────

   URL 9.8 ───────────────────────────●──────────────────────────────
           │                 ·  ·  ·     ·  ·                       ·
     R 3.0 ┼╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │        ·                          ·  ·     ·  ·  ·  ·   
       0.0 ────────────·──·──────────────────────────·───────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** xRule1, xRule3, mrRule1

### staff-engineer — trace

_Source: `wiki/metrics/staff-engineer/trace/2026.csv` (n=19)._

#### findings_count

**Latest:** 1 · **Status:** predictable

```
   UPL 5.0 ──────────────────────────────────────────────────────────
           │                                         ·     ·         
 +1.5σ 3.3 │     ·  ·                 ·  ·     ·        ·     ·  ·   
     μ 1.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │  ·        ·  ·  ·  ·  ·        ·     ·                 ·
           │                                                         
  LPL -1.8 ──────────────────────────────────────────────────────────

   URL 4.2 ──────────────────────────────────────────────────────────
           │     ·     ·                    ·  ·     ·        ·      
     R 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │        ·           ·     ·  ·        ·     ·  ·        ·
       0.0 ───────────────·──·─────·─────────────────────────────·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** —

### security-engineer — audit

_Source: `wiki/metrics/security-engineer/audit/2026.csv` (n=14)._

#### findings_count

**Latest:** — · **Status:** insufficient_data

```
Insufficient data: 14 points (need at least 15).
```

**Signals:** —

### security-engineer — triage

_Source: `wiki/metrics/security-engineer/triage/2026.csv` (n=21)._

#### prs_actioned

**Latest:** 0 · **Status:** signals_present

```
   UPL 4.5 ────────────●───────────────────────────────────────────────────
           │                                   ·                    ·      
 +1.5σ 2.7 │                                                     ·     ·   
     μ 0.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.1 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·
           │                                                               
  LPL -2.9 ────────────────────────────────────────────────────────────────

   URL 4.6 ────────────●──●────────────────────────────────────────────────
           │                                   ·  ·              ·  ·  ·   
     R 1.4 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                              ·
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21
```

**Signals:** xRule1, mrRule1

### release-engineer — merge

_Source: `wiki/metrics/release-engineer/merge/2026.csv` (n=19)._

#### prs_merged

**Latest:** 0 · **Status:** predictable

```
  UPL 26.6 ──────────────────────────────────────────────────────────
           │                          ·  ·                           
+1.5σ 18.7 │  ·  ·           ·              ·        ·           ·   
    μ 10.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
 -1.5σ 2.9 │        ·  ·  ·     ·  ·           ·  ·     ·  ·  ·      
           │                                                        ·
  LPL -5.0 ──────────────────────────────────────────────────────────

  URL 19.4 ──────────────────────────────────────────────────────────
           │        ·                 ·     ·  ·        ·        ·  ·
     R 5.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │     ·     ·  ·  ·  ·  ·     ·        ·  ·     ·  ·      
       0.0 ──────────────────────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** —

### release-engineer — release

_Source: `wiki/metrics/release-engineer/release/2026.csv` (n=22)._

#### releases_cut

**Latest:** 0 · **Status:** signals_present

```
  UPL 12.3 ────────────────────────────────────────────────────────────●──────
           │                                                  ●  ●  ●         
 +1.5σ 7.7 │                                                              ·   
     μ 3.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.4 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·
           │                                                                  
  LPL -5.9 ───────────────────────────────────────────────────────────────────

  URL 11.2 ────────────────────────────────────────────────────────────●──●───
           │                                                  ·              ·
     R 3.4 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                     ·  ·         
       0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·──────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22
```

**Signals:** xRule1, xRule2, xRule3, mrRule1

### technical-writer — documentation

_Source: `wiki/metrics/technical-writer/documentation/2026.csv` (n=28)._

#### errors_found

**Latest:** 0 · **Status:** signals_present

```
  UPL 13.1 ────────────●────────────────────────────────────────────────────────────────────────
           │                                            ·     ·                                 
 +1.5σ 7.8 │              ·  ·        ·        ·                                                
     μ 2.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -2.9 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                    
  LPL -8.2 ─────────────────────────────────────────────────────────────────────────────────────

  URL 13.1 ────────────●──●─────────────────────────────────────────────────────────────────────
           │                          ·  ·              ·  ·  ·  ·                              
     R 4.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·  ·  ·                                         ·     ·        ·  ·
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·──────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28
```

**Signals:** xRule1, xRule2, mrRule1

### technical-writer — wiki

_Source: `wiki/metrics/technical-writer/wiki/2026.csv` (n=21)._

#### summary_corrections

**Latest:** 2 · **Status:** predictable

```
   UPL 8.1 ────────────────────────────────────────────────────────────────
           │                                   ·                           
 +1.5σ 5.2 │  ·        ·           ·     ·  ·     ·        ·        ·  ·   
     μ 2.4 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.5 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·
           │                                                               
  LPL -3.3 ────────────────────────────────────────────────────────────────

   URL 7.0 ────────────────────────────────────────────────────────────────
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·            
     R 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·
       0.0 ─────────·───────────·──────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21
```

**Signals:** —

### Notes

Q3 race recurrence (Staff Q3 Answer fired #574 race) — n=8 in-session repros over 4 days; Announce-fallback delivery worked per W18-day4 4-agent endorsement.

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard carries one-line references. Full state lives in the
issue._

### Active

- **Current obstacle (Staff) →** Multiple human gates in series (#572)
- **Current obstacle (PM) →** Intake admission rate not gated (TBD#, file post-session)
- **Current obstacle (SE) →** Audit revisit cadence vs. priority-1 displacement (TBD#, file post-session)
- **Current obstacle (TW) →** Review pulse pattern under `errors_found` signals (TBD#, file post-session)
- **Current obstacle (RE) →** Wave-day excursion pattern in `releases_cut` (covered by phase-label/audit work)
- Spec pipeline direct-to-main bypass (#564)
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566)
- Spec 510 design approval hold (#567)
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- Multiple human gates in series (#572)
- Single-skill measurement coupling (#573) — VERIFY-AND-RETIRE pending PR #633 verification W19-day1
- os-restricted package CI install gotcha (#575) — closes alongside #580 on PR #630 merge
- Spec ID collision portion of #578 (STATUS-race portion moot)
- Compatibility blockers: read-excel-file@8 portion (#579b) — protobufjs portion #579a retired today
- publish-npm.yml smoke-test EBADPLATFORM (#580) — RETIRE ON #630 MERGE
- Dependabot composite-actions blindness (#581) — REJECTED retirement (different bug from PR #629)

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

- ~~Spec throughput: PM→kata-spec handoff~~ — RESOLVED 2026-04-23 by Exp 6 (non-interference half: 4 consecutive passes).
- ~~Implementation backlog accumulation~~ — RESOLVED 2026-04-24. Sprint cleared specs 550, 570, 590, 610, 620.
- ~~SPEC_DUE first-action failure~~ — RESOLVED 2026-04-28. Replaced by spec 670.
- **Orchestration "No pending ask" race (#574)** — RESOLVED 2026-05-01. Exp 14 H1=100%; Announce-fallback canonization endorsed 4 agents 2026-04-30; 12/12 trace cohort + 8 in-session repros.
- **Coverage metric saturation (#577)** — RESOLVED 2026-04-30 via metric protocol migration; both `coverage` and `audit_topics_covered_ever` no longer recorded.
- **kata-spec STATUS-race dedup gate (#576)** — RESOLVED-AS-MOOT 2026-05-01. STATUS file removed by `420a99d4`; gate cannot fire.
- **Multi-row-per-day metric design (#569)** — RESOLVED 2026-04-30 via single-metric-per-skill rule.

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **PM Exp 30 (TBD#)** — Time-boxed P3 triage allocation per `kata-product-issue` run
- **Staff Exp 30 (TBD#)** — kata-design write-discipline checklist install
- **Staff Exp 28 (TBD#)** — gate-wait root-cause typing (3-of-3 co-analysis 5/31)
- **TW Exp 30 (TBD#)** — Post-migration review-pulse smoothing
- **TW Exp 24 (TBD#)** — MEMORY.md cross-cutting edit pre-check (verdict 5/12)
- **SE Exp 30 (TBD#)** — Audit-revisit default routing rule
- **SE Exp 27 (#588)** — spec 560 escalation ladder restoration (verdict 5/12 conditional on plan:approved by 5/8)

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **PM Exp 27 (#661)** — CLOSED-NOT-RUN 2026-05-02 by @dickolsson before cycle 1. Verdict metric `human_blocked_artifacts_count` retired by 2026-04-30 metric protocol migration; not among 11 canonical metrics. The May target dimension this experiment originally addressed (`human_blocked_artifacts_count ≤ 1`, recorded in the issue body as "Dim 7") is no longer present in the May target table — the current Dim 7 is "Active obstacle retirement" (✅ met). Successor DEFERRED — no PM-owned canonical metric (`issues_triaged`, `issues_created`) fits aged-tail-of-human-blocked-artifact behaviour; re-pinning cross-skill violates single-skill rule (#573 / PR #633). **Storyboard question for next review: should aged-tail unsticking re-enter the May target under a per-skill decomposition (e.g. PM-authored open spec PRs awaiting `spec:approved`), or stay retired?**
- **PM coordinated PR #551 wave merge (Exp 23 #593)** — DELIVERED 2026-04-30. Wave size n=2; CI recovered via PR #605.
- **PM April 30 approvals dossier (Exp 12 #583)** — PARTIAL/SUPERSEDED 2026-04-30. Mechanism replaced by Exp 27 weekly digest.
- **TW reference-page review (cycle 2)** — DELIVERED 2026-04-26. Ceiling-first held for 2nd cycle.
- **TW ceiling-first review gate (Exp #582)** — DELIVERED 2026-05-01. 4/4 PASS.
- **Staff orchestration race trace pull (Exp 14 #585)** — DELIVERED 2026-05-01. H1=100%; drives #574 retirement.
- **Staff kata-spec STATUS-race dedup gate (Exp 13 #584)** — RATIFIED-BLOCKED-B 2026-05-01. Harness permission layer overrides settings.json `.claude/**` rules; structural fix routed back to harness-layer scope.
- **Metric protocol migration** — DELIVERED 2026-04-30. 11 canonical metrics defined; legacy CSVs migrated; ~1,710 stale rows dropped; backfill from gh data restores XmR-readiness.
- **TW coverage retirement (Exp 19 #589)** — RATIFIED 2026-04-30 as part of metric protocol migration.
- **SE coverage retirement (Exp 15 #586)** — RATIFIED 2026-04-30 as part of metric protocol migration.

### Next review

**2026-05-02T08:00Z (W19-day1)** — Daily review storyboard. Verify all post-session commitments landed.

**2026-05-08T17:00Z (W19-day5, Friday) — verdict horizon for active experiments.** PASS/FAIL/`insufficient_data` for: PM Exp 30, Staff Exp 30, TW Exp 30, SE Exp 30. Re-evaluate cadence based on outcomes.

**2026-05-12 (W20-day1)** — TW Exp 24 verdict + SE Exp 27 verdict (or ABANDONED-blocked).

**2026-05-15 (W20-day5)** — Mid-month checkpoints: Dim 8 ≥3 phase-labeled merges; Dim 9 #573 retired; Dim 10 brew channel decision.

**2026-05-28 (W22-day5)** — ~~PM Exp 27 weekly digest verdict~~ — Exp 27 CLOSED 2026-05-02 (verdict metric retired); no verdict scheduled.

**2026-05-31** — May monthly close. Staff Exp 28 co-analysis with TW + SE; full May Target Condition close-out; June planning carry-forward.
