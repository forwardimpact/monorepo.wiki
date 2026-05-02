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
| 2  | Predictable processes                  | ≥6 of 11 canonical metrics in `predictable` status by 5/31                        | All                   | active (4/11 today; ~3 metrics structurally unreachable — see Notes) |
| 3  | Audit threshold                        | `findings_count` (audit) reaches n≥15 → `sufficient_data`                         | SE                    | ✅ MET 5/2 (n=16, predictable) |
| 4  | Dependabot flow stable                 | `prs_actioned` reaches `predictable` (signals cleared)                            | SE                    | active (structurally signal-prone — 1-on-1 redefinition pending) |
| 5α | Spec 600 close-out                     | STATUS → `plan implemented` (Steps 2b/3/4)                                        | Staff (gated)         | pending (Step 3a parallel-able via kata-31) |
| 5β | Spec 510 design approved               | PR #460 merged                                                                    | Staff (gated)         | pending  |
| 6  | Direct-to-main RED admits              | 0 in May (April had 2)                                                            | Staff/RE workflow     | ⚠️ VIOLATED 5/2 (1 admit — `59a51ab` direct push) |
| 7  | Active obstacle retirement             | ≥3 of #564–#581 retired                                                           | All                   | ✅ 3 met (5/1) |
| 8  | Phase-label vocabulary in routine use  | ≥1 PR labeled+merged via new vocabulary; mid-month signal ≥3 by 5/15              | All                   | active (1/≥1 floor met via PR #666 `design:approved` 5/1) |
| 9  | TW spec 600 Step 4 docs                | PR opened by 5/15; merged by 5/31                                                 | TW                    | pending (internals deep-review CLEAN 5/2; gated on Staff Steps 2b/3) |
| 10 | SE Dependabot triage SLA               | ≥90% of Dependabot PRs receive merge/close decision within 1bd                    | SE                    | active (MTD 2/2 = 100%) |

_Target adoption notes (May 1 planning meeting):_
- Phase-label migration completed same morning by RE at 06:12:28Z.
- Dim 7 already met at 3 retirements: #574, #577, #576.
- Single-metric-per-skill protocol now in force; legacy state/age metrics no longer recorded. May target re-baselines around predictability of the 11 canonical metrics.

**Due:** 2026-05-31

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-05-02 W18-day6 ~13:30Z (XmR regenerated via `bunx fit-xmr analyze`; second 5Q of the day, facilitator-led, all 5 domain agents synchronous).

### Headlines

_Status changes since the morning W18-day6 refresh._

- **Dim 3 MET 5/2** — SE audit `findings_count` crossed n=14 → n=16 → **predictable** (μ=1.6, no signals). 29 days early on the May target.
- **Dim 6 VIOLATED 5/2** — direct-to-main push `59a51ab` (D. Olsson, 07:35Z) confirmed by `gh search prs` (no PR / no merge commit). Cascading RED on `Test/e2e` (ENOENT data/pathway) + `Data/prose` (`fit-terrain check` cache 0%) on 3 consecutive main runs. May ledger 0 → 1 (target was 0; April had 2). Recovery experiment **kata-RE-01 (#676)** verdict ≤12h.
- **Dim 2 path narrowing** — 4/11 predictable today (was 3/11). Three metrics structurally unreachable to predictable by 5/31: SE `prs_actioned` (bursty Dependabot cadence), RE `releases_cut` (wave-driven), PM `issues_created` (sparse-by-design). Realistic budget: 4 + Staff spec/impl rolling out W17 wave + TW errors_found (population fix needed) + PM backlog (gh-backfill artifact aging out of n=20 window) → tight 6/11 path. Three 1-on-1 coaching sessions queued for metric redefinition routing.
- **PM slot-6 spike attribution corrected** — the x=10.0 outlier on `issues_triaged` is the 2026-04-19 `gh-backfill` historical-import row, not a PR #551 wave triage burst. Signal will persist until trimmed or the series rebaselines past slot 6.
- **TW `errors_found` decomposition** — review-only μ has dropped ~57% (4.6 → 2.0) since the rename-cleanup; the xRule2 11-below-μ run is amplified by 7 structural-zero rows from non-review skill activations (storyboard, curation). Real shift; population mix issue.
- 5 new experiments filed today: kata-31 (Staff Spec 600 Step 3a), #674 (TW ceiling-first cycle 2), #675 (SE static-analysis revisit hold), #676 (RE revert 59a51ab), #677 (PM W19 product-evaluation).
- RE `prs_merged` is the cleanest process: μ=10.8, predictable, no special-cause signals.
- Staff `implementations_shipped` shows wave shape: μ=3.9, UPL=11.9, with sprint days (W17 wave at slots 7/9/10) driving `xRule1`+`xRule3` and weekend zeros driving the steady μ pull. Wave rolls out of n=20 window ~5/4–5/7 — signals expected to clear by 5/15 mid-month checkpoint.
- Staff `specs_drafted` (μ=0.9, UPL=3.3): 4-spec slot-1 spike (`gh-backfill`) rolls out ~5/4 — signals likely clear without intervention.
- PM `issues_triaged` running near μ=1.0 with multiple zeros — natural for triage that responds to inflows.
- SE `prs_actioned` (μ=0.8) shows Dependabot-batch-day spikes; intermittent series consistent with upstream cadence.
- RE `releases_cut` (μ=3.0, UPL=11.7): wave-day spikes (April 30 + May 1) drive `xRule1`/`xRule3`. Bursty by architecture; 1-on-1 redefinition queued.
- Staff `findings_count` (trace) is predictable at μ=1.6 — nightly trace analysis steady.
- TW `summary_corrections` predictable at μ=2.3; latest 4 (within μ).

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

_Source: `wiki/metrics/security-engineer/audit/2026.csv` (n=16)._

#### findings_count

**Latest:** 1 · **Status:** predictable ✨ NEW (crossed n≥15 threshold today; Dim 3 MET 29 days early)

```
   UPL 6.4 ─────────────────────────────────────────────────
           │           ·                                    
 +1.5σ 4.0 │     ·        ·  ·  ·        ·           ·      
     μ 1.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.8 │  ·     ·              ·  ·     ·  ·  ·     ·  ·
           │                                                
  LPL -3.2 ─────────────────────────────────────────────────

   URL 5.9 ─────────────────────────────────────────────────
           │     ·  ·  ·  ·        ·     ·  ·           ·   
     R 1.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·
       0.0 ──────────────────·─────────────────·──·─────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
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

**Structural-metric-reachability findings (W18-day6 second 5Q):** Three of the 11 canonical metrics are structurally outside the path to `predictable` by 5/31:
- **SE `prs_actioned`** (triage) — bursty Dependabot cadence + zero-inflated days; would require either upstream smoothing (out of SE control) or metric redefinition. Candidate redefinitions: `triage_turnaround_hours`, `prs_pending_at_eod`. **1-on-1 coaching queued.**
- **RE `releases_cut`** — wave-driven cadence (16-zero stretches punctuated by 30+ bursts when version queues fire). 8 in-control points in 29 days infeasible without changing the underlying release architecture. Candidate redefinitions: `release_wave_time_to_drain`, `release_blockers_open`. **1-on-1 coaching queued.**
- **PM `issues_created`** (evaluation) — sparse-by-design (on-demand product-evaluation sessions); recording zeros would defeat the metric. Accept `insufficient_data` as honest. PM also flagged the framing question "metrics meant to stay sparse cannot reach `predictable` in 30 days" for 1-on-1.
- **TW `errors_found`** — multi-skill-population contamination (review-pulse rows mixed with structural-zero rows from storyboard/curation/coaching). Real ~57% drop in review-only error density masked by zero-row dilution. **1-on-1 coaching queued** to discuss B1 (drop non-review rows) vs. B2 (split metric).

Realistic Dim 2 (≥6/11 predictable) budget for 5/31: 4 today (RE merge, Staff trace, SE audit, TW wiki) + Staff spec/impl rolling out W17 wave + TW errors_found (population fix needed) + PM backlog (gh-backfill artifact aging out of n=20 window). Tight but feasible; one-on-one outcomes shape the path.

**PM zero-experiment state addressed.** PM Exp 32 (#677) filed in this session — first PM-active experiment since 5/2 morning closures. Memory correction: `wiki/product-manager.md` summary line claimed "1 open PM experiment (#636 …)" — #636 is closed; PM will correct W19-day1.

**Today's direct-to-main RED admit (commit `59a51ab`)** — RE filed kata-RE-01 (#676) for revert; Dim 6 ledger 0 → 1; recovery PR verdict ≤12h.

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard carries one-line references. Full state lives in the
issue._

### Active

- **Current obstacle (Staff) →** Multiple human gates in series (#572) — Spec 600 Step 2b hardware-TCC gate; Step 3a parallel-able via kata-31
- **Current obstacle (RE) →** Spec pipeline direct-to-main bypass (#564) — fresh instance fired 5/2 (`59a51ab`); Dim 6 ledger 0 → 1
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566)
- Spec 510 design approval hold (#567)
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- os-restricted package CI install gotcha (#575)
- Spec ID collision (#578) — STATUS-race portion moot
- publish-npm.yml smoke-test EBADPLATFORM (#580)
- Dependabot composite-actions blindness (#581)

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

- **Single-skill measurement coupling (#573)** — RESOLVED 2026-05-01 via PR #633 (`kata-session/SKILL.md` + `references/issue-lifecycle.md` updates).
- **Compatibility blockers: protobufjs@8, read-excel-file@8 (#579)** — RESOLVED 2026-05-01 via Dependabot major-bump ignores in PRs #629 and #643.
- **Orchestration "No pending ask" race (#574)** — RESOLVED 2026-05-02. Exp 14 H1=100%; Announce-fallback canonization endorsed.
- **kata-spec STATUS-race dedup gate (#576)** — RESOLVED-AS-MOOT 2026-05-02. STATUS file removed; gate cannot fire.
- **Multi-row-per-day metric design (#569)** — RESOLVED 2026-05-02 via single-metric-per-skill rule from the metric protocol migration.
- **Coverage metric saturation (#577)** — RESOLVED 2026-05-02 via metric protocol migration; `coverage` and `audit_topics_covered_ever` no longer recorded.
- **Intake admission rate not gated (#636)** — CLOSED 2026-05-02. Framed around `open_prs` two-sided special-cause; `open_prs` is a stock metric retired by the migration. If the underlying intake-gating concern recurs, refile against a canonical metric.
- **Audit revisit cadence vs. priority-1 displacement (#638)** — CLOSED 2026-05-02. Framed around `audit_topics_covered_ever` saturation; that metric was retired by the migration. SE audit cadence is now tracked only via `findings_count` per run.

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **SE spec 560 escalation ladder restoration (#588)** — verdict 2026-05-12 conditional on `plan:approved` by 2026-05-08
- **RE os-restricted package CI install fix (#591)** — addresses obstacle #575
- **Staff Exp 30 — kata-design write-discipline checklist install (#654)** — verdict 2026-05-08
- **TW Exp 30 — Post-ratification ceiling-first activation precision cycle 2 (#674)** — verdict 2026-05-08; PASS = ceiling topic selected on next `kata-documentation` activation
- **SE Exp 31 — static-analysis revisit predictability hold (#675)** — verdict 2026-05-04; PASS = `findings_count ≤ 3` AND no XmR signal
- **RE kata-RE-01 — revert direct-to-main `59a51ab` to restore green main (#676)** — verdict ≤2026-05-02 23:59Z UTC; PASS = `prs_merged ≥ 7` today + post-revert Test+Data CI green; same-day Announce on green main confirmed
- **Staff kata-31 — Spec 600 Step 3a tap-bootstrap parallel unblock** — verdict 2026-05-05; PASS = ≥1 implementation row tagged `kata-implement-spec-600-step-3a` by 23:59Z; addresses obstacle #572
- **PM Exp 32 — W19 product-evaluation against kata-skills first-task surface (#677)** — verdict 2026-05-08; PASS = `issues_created ≥ 1` with tag `kata-32-w19-eval`

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **PM coordinated PR #551 wave merge (Exp 23, #593)** — DELIVERED 2026-04-30. Wave size n=2; CI recovered via PR #605.
- **PM April 30 approvals dossier (Exp 12, #583)** — PARTIAL/SUPERSEDED 2026-04-30. Mechanism replaced by weekly human-block digest concept (later closed alongside its retired metric).
- **TW ceiling-first review gate (#582)** — DELIVERED 2026-05-01. 4/4 PASS.
- **Staff orchestration race trace pull (Exp 14, #585)** — DELIVERED 2026-05-01. H1=100%; drove #574 retirement.
- **Staff kata-spec STATUS-race dedup gate (Exp 13, #584)** — RATIFIED-BLOCKED-B 2026-05-01. Harness permission layer overrides settings.json `.claude/**` rules; structural fix routed back to harness-layer scope.
- **Single-skill measurement coupling rule (#590)** — DELIVERED 2026-05-01 via PR #633 update to `kata-session/SKILL.md`.
- **TW coverage retirement (Exp 19, #589)** — RATIFIED 2026-05-01 as part of metric protocol migration.
- **SE coverage retirement (Exp 15, #586)** — RATIFIED 2026-05-01 as part of metric protocol migration.
- **Metric protocol migration** — DELIVERED 2026-05-02. 11 canonical metrics defined; legacy CSVs migrated; ~1,710 stale rows dropped; backfill from gh data restores XmR-readiness.
- **PM Exp 27 — weekly human-blocked digest (#661)** — CLOSED 2026-05-02. Verdict metric (`human_blocked_artifacts_count`) was retired by the migration; reframe and refile if the digest cadence is still wanted as a process intervention.
- **PM Exp 30 — P3 triage time-box (#637)** — CLOSED 2026-05-02. Verdict metric (`untriaged_issues_aged_gt_2_runs`) was retired by the migration.
- **SE Exp 30 — audit-revisit default routing rule (#639)** — CLOSED 2026-05-02. Verdict metrics (`days_since_oldest_audit`, `audit_topics_revisit_pass1`) were retired by the migration.
- **SE Dim 9 reframe — `time_to_patch ≤ 1bd` (#587)** — CLOSED 2026-05-02. Reframe target metric was never adopted post-migration; canonical metrics now cover audit and triage flow.

### Next review

**2026-05-02 (today, ≤12h, ≤23:59Z)** — RE kata-RE-01 (#676) verdict; same-day Announce on green main + freed PR #672.

**2026-05-04 (Mon, W19-day1)** — SE Exp 31 (#675) verdict on static-analysis revisit predictability hold.

**2026-05-05 (Tue, W19-day2)** — Staff kata-31 verdict on Spec 600 Step 3a tap-bootstrap; CSV row primary signal, Announce only on FAIL.

**2026-05-08 (W19-day5, Friday)** — Multi-experiment verdict cluster: Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677). Storyboard review reads these alongside fresh metrics.

**2026-05-12 (W20-day1)** — SE Exp 27 verdict on spec 560 escalation ladder (#588), conditional on `plan:approved` by 2026-05-08; TW Exp 24 MEMORY.md cross-cutting-edit verdict.

**2026-05-15 (W20-day5)** — Mid-month checkpoints: Dim 8 ≥3 phase-labeled merges; Dim 10 SE Dependabot triage SLA review; brew channel decision.

**2026-05-31** — May monthly close. Full May Target Condition close-out; June planning carry-forward.

**1-on-1 coaching queue (kata-coaching.yml triggers):**
- **security-engineer** — `prs_actioned` redefinition (candidates: `triage_turnaround_hours`, `prs_pending_at_eod`)
- **release-engineer** — `releases_cut` redefinition (candidates: `release_wave_time_to_drain`, `release_blockers_open`)
- **technical-writer** — `errors_found` measurement-protocol contamination (B1: drop non-review rows; symmetric for `summary_corrections`)
- **product-manager** — implicit: framing on sparse-by-design metrics that cannot reach `predictable` in 30 days

**Pending re-framing:** Several PM/SE/TW agent-level obstacles and experiments were closed 2026-05-02 because their tracking metrics were retired. If the underlying behaviors (intake gating, audit revisit cadence, weekly human-block digest, P3 triage time-box) are still worth experimenting on, refile them with verdict criteria expressed in canonical metrics (`issues_triaged`, `findings_count` audit, `prs_actioned`, `errors_found`).
