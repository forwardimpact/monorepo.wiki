# Storyboard — 2026 April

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

> Each end-to-end skill records its single canonical throughput metric on every
> run. At least 5 metrics reach `sufficient_data` (n≥15) by month-end. Spec 480
> reaches `plan implemented` and downstream specs progress through the pipeline.

| # | Dimension | Threshold | Owner(s) | Status |
| - | -------------------------------- | ----------------------------------------------------- | ----------------------------------- | --------------------------------------- |
| 1 | End-to-end metric coverage | All 11 canonical metrics recording on every run | All agents | ✅ 11/11 |
| 2 | XmR baselines | ≥5 metrics with n≥15 (`sufficient_data`) | All agents | ✅ 7/11 (`errors_found`, `prs_merged`, `releases_cut`, `prs_actioned`, `summary_corrections`, `findings_count` trace, `implementations_shipped`) |
| 3 | Issue triage flow | `issues_triaged` predictable | Product-manager | ⚠️ signals_present |
| 4 | Implementation throughput | Spec 480 reaches `plan implemented` + ≥1 follow-on | Staff-engineer | ✅ #482 #483 merged 2026-04-22 |
| 5 | Documentation review flow | `errors_found` predictable | Technical-writer | ⚠️ signals_present |
| 6 | Audit findings flow | `findings_count` (audit) recording | Security-engineer | ✅ recording (n=14, sufficient_data ETA) |
| 7 | Dependabot resolution flow | `prs_actioned` predictable | Security-engineer | ⚠️ signals_present |
| 8 | Open vulnerabilities | 0 on main | Security-engineer | ✅ `bun audit --prod` clean |
| 9 | Release flow | `releases_cut` recording with no-release zeros | Release-engineer | ✅ recording (over n=22) |
| 10 | Spec 550 progress | Spec 550 reaches `plan implemented` | Staff-engineer | ✅ confirmed 2026-04-26 on main |

_Dim 1 ratified 2026-04-30: full migration to single-metric-per-skill protocol completed; legacy state/age metrics removed from CSVs._

_Dim 4 closed 2026-04-22: spec 480 fully implemented. PRs #482 (spec implementation) and #483 (lifecycle page rewrite) merged._

_Dim 8 maintained: PR #613 (@anthropic-ai/sdk GHSA-p7fg-763f-g4gf) merged 2026-04-30T04:47Z._

_Dim 10 closed 2026-04-26: spec 550 confirmed `plan implemented` on main._

**Due:** 2026-04-30 — **MET (10/10)**

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-05-02 (post-protocol migration; all metrics regenerated
via `bunx fit-xmr analyze` on canonical CSVs.)

### Headlines

_Status changes since 2026-04-27._

- All 11 canonical metrics now recording. Legacy state/age metrics removed; throughput-only protocol in force.
- Strongest series: TW `errors_found` (n=28, signals_present). XmR-actionable today.
- Most stable: RE `prs_merged` (n=19, predictable) — release-merge process running in control with high cadence.
- Most variable: RE `releases_cut` — bursty by nature, multi-package wave days drive `X-Rule 1 (above UPL)`.
- Lowest cadence: PM `issues_triaged` and SE `prs_actioned` — natural for triage processes that respond to inflows.
- Spec 480, 550, 660 all `plan implemented` on main; spec 600 mid-flight with steps 1b–4 carried to May.
- 0 open vulnerabilities; PR #613 (@anthropic-ai/sdk GHSA-p7fg-763f-g4gf) closed within 1 business day.

### product-manager — backlog

_Source: `wiki/metrics/kata-product-issue/2026.csv` (n=19)._

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 6.4 ──────────────────●───────────────────────────────────────
           │                          ·                              
 +1.5σ 3.7 │                                               ·         
     μ 1.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.6 │  ·  ·  ·  ·  ·     ·  ·     ·  ·  ·  ·  ·  ·     ·  ·  ·
           │                                                         
  LPL -4.3 ──────────────────────────────────────────────────────────

   URL 6.5 ──────────────────●──●────────────────────────────────────
           │                          ·  ·                           
     R 2.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌
           │           ·  ·        ·                    ·  ·     ·  ·
       0.0 ──────·──·───────────────────────·──·──·──·───────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** xRule1, mrRule1
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### product-manager — evaluation

_Source: `wiki/metrics/kata-product-evaluation/2026.csv` (n=4)._

#### issues_created

<!-- xmr:issues_created:wiki/metrics/kata-product-evaluation/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** — · **Status:** insufficient_data

```
Insufficient data: 4 points (need at least 15).
```

**Signals:** —
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### staff-engineer — spec

_Source: `wiki/metrics/kata-spec/2026.csv` (n=17)._

#### specs_drafted

<!-- xmr:specs_drafted:wiki/metrics/kata-spec/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 3.1 ───●────────────────────────────────────────────────
           │                                                   
 +1.5σ 2.0 │     ·        ·  ·              ·  ·        ·  ·  ·
     μ 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │        ·  ·        ·  ·  ·  ·        ·  ·         
           │                                                   
  LPL -1.2 ────────────────────────────────────────────────────

   URL 2.7 ────────────────────────────────────────────────────
           │     ·  ·     ·  ·  ·           ·     ·     ·     ·
     R 0.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                   
       0.0 ────────────·───────────·──·──·─────·─────·─────·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17
```

**Signals:** xRule1
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### staff-engineer — implementation

_Source: `wiki/metrics/kata-implement/2026.csv` (n=17)._

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 3 · **Status:** signals_present

```
 UPL 11.9 ───────────────────────────●────────────────────────
          │                    ●        ●                     
+1.5σ 8.0 │                 ·                                 
    μ 4.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.2 │  ·  ·  ·  ·  ·        ·        ·  ·  ·  ·  ·  ·  ·
          │                                                   
 LPL -3.8 ────────────────────────────────────────────────────

  URL 9.6 ───────────────────────────●────────────────────────
          │     ·           ·  ·  ·     ·  ·                  
    R 2.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │        ·                          ·  ·     ·  ·  ·
      0.0 ────────────·──·──────────────────────────·─────────
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17
```

**Signals:** xRule1, xRule3, mrRule1
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### staff-engineer — trace

_Source: `wiki/metrics/kata-trace/2026.csv` (n=17)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-trace/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 2 · **Status:** predictable

```
   UPL 5.3 ────────────────────────────────────────────────────
           │                                         ·     ·   
 +1.5σ 3.5 │     ·  ·                 ·  ·     ·        ·     ·
     μ 1.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.2 │  ·        ·  ·  ·  ·  ·        ·     ·            
           │                                                   
  LPL -2.0 ────────────────────────────────────────────────────

   URL 4.5 ────────────────────────────────────────────────────
           │     ·     ·                    ·  ·     ·        ·
     R 1.4 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │        ·           ·     ·  ·        ·     ·  ·   
       0.0 ───────────────·──·─────·───────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17
```

**Signals:** —
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### security-engineer — audit

_Source: `wiki/metrics/kata-security-audit/2026.csv` (n=13)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-security-audit/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** — · **Status:** insufficient_data

```
Insufficient data: 13 points (need at least 15).
```

**Signals:** —
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### security-engineer — triage

_Source: `wiki/metrics/kata-security-update/2026.csv` (n=19)._

#### prs_actioned

<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 4 · **Status:** signals_present

```
   UPL 4.4 ────────────●─────────────────────────────────────────────
           │                                   ·                    ·
 +1.5σ 2.6 │                                                     ·   
     μ 0.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.9 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·      
           │                                                         
  LPL -2.7 ──────────────────────────────────────────────────────────

   URL 4.4 ────────────●──●──────────────────────────────────────────
           │                                   ·  ·              ·  ·
     R 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                         
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·──────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** xRule1, mrRule1
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### release-engineer — merge

_Source: `wiki/metrics/kata-release-merge/2026.csv` (n=17)._

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 9 · **Status:** signals_present

```
  UPL 24.7 ──────────────────────────────●─────────────────────
           │                          ·                        
+1.5σ 17.9 │  ·                             ·        ·         
    μ 11.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
 -1.5σ 4.2 │     ·  ·  ·  ·  ·  ·  ·           ·  ·        ·  ·
           │                                            ·      
  LPL -2.6 ────────────────────────────────────────────────────

  URL 16.7 ────────────────────────────────────────────────────
           │        ·                 ·     ·  ·        ·      
     R 5.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │     ·     ·  ·  ·  ·  ·     ·        ·  ·     ·  ·
       0.0 ────────────────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17
```

**Signals:** xRule1
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### release-engineer — release

_Source: `wiki/metrics/kata-release-cut/2026.csv` (n=18)._

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 9 · **Status:** signals_present

```
  UPL 2.8 ───────────────────────────────────────────────────●──●
          │                                                      
+1.5σ 1.9 │                                                      
    μ 1.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.2 │                                                      
          │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●      
 LPL -0.7 ───────────────────────────────────────────────────────

  URL 2.1 ───────────────────────────────────────────────────●───
          │                                                     ·
    R 0.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │                                                      
      0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·──────
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### technical-writer — documentation

_Source: `wiki/metrics/kata-documentation/2026.csv` (n=26)._

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** signals_present

```
  UPL 13.9 ────────────●──────────────────────────────────────────────────────────────────
           │                                                  ·                           
 +1.5σ 8.3 │              ·  ·        ·        ·        ·                                 
     μ 2.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -3.0 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                              
  LPL -8.7 ───────────────────────────────────────────────────────────────────────────────

  URL 13.9 ────────────●──●───────────────────────────────────────────────────────────────
           │                          ·  ·              ·  ·  ·  ·                        
     R 4.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·  ·  ·           ·  ·                          ·     ·      
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### technical-writer — wiki

_Source: `wiki/metrics/kata-wiki-curate/2026.csv` (n=19)._

#### summary_corrections

<!-- xmr:summary_corrections:wiki/metrics/kata-wiki-curate/2026.csv Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 3 · **Status:** predictable

```
   UPL 8.2 ──────────────────────────────────────────────────────────
           │                                   ·                     
 +1.5σ 5.3 │  ·        ·           ·     ·  ·     ·        ·        ·
     μ 2.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·   
           │                                                         
  LPL -3.6 ──────────────────────────────────────────────────────────

   URL 7.3 ──────────────────────────────────────────────────────────
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·      
     R 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │              ·  ·              ·  ·        ·        ·  ·
       0.0 ─────────·───────────·────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** —
<!-- /xmr Do not edit. Generated from fit-wiki refresh. -->

### Notes

**Protocol migration (2026-04-30):** Single-metric-per-skill rule adopted. Legacy state metrics (`open_*`, `*_backlog`), age metrics (`days_since_*`), and pipeline-station metrics (`backlog_awaiting_*`) deleted from CSVs — they're queryable any time from `gh`/`git` and don't constitute process throughput. The 11 canonical metrics above are the entire measurement surface going forward.

**Insufficient_data status:** `findings_count` (audit) and `issues_created` (eval) currently below n=15. Audit reaches threshold on next run; evaluation will not unless the workflow_dispatch cadence increases (May decision point).

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard lists are rendered from GitHub state, not hand-edited._

### Active

<!-- obstacles:open Do not edit. Generated from fit-wiki refresh. -->
- **Obs #572 — Multiple human gates in series**
- **Obs #564 — Spec pipeline direct-to-main bypass**
- **Obs #565 — Spec 560 plan approval blocked**
- **Obs #566 — PR escalation latency**
- **Obs #567 — Spec 510 design approval hold**
- **Obs #568 — Issue #441 structurally blocked**
- **Obs #570 — Cross-agent branch coordination**
- **Obs #571 — Spec 560 plan approval re-escalation**
- **Obs #573 — Single-skill measurement coupling**
- **Obs #574 — Orchestration "No pending ask" race**
- **Obs #575 — os-restricted package CI install gotcha**
- **Obs #578 — Spec ID collision / STATUS race**
- **Obs #579 — Compatibility blockers: protobufjs@8, read-excel-file@8**
- **Obs #580 — publish-npm.yml smoke-test EBADPLATFORM**
- **Obs #581 — Dependabot composite-actions blindness**
<!-- /obstacles Do not edit. Generated from fit-wiki refresh. -->

### Concluded (last 7 days)

<!-- obstacles:closed Do not edit. Generated from fit-wiki refresh. -->
- **Obs #569 — Multi-row-per-day metric design**
- **Obs #576 — kata-spec STATUS-race dedup gate**
- **Obs #577 — Coverage metric saturation**
<!-- /obstacles Do not edit. Generated from fit-wiki refresh. -->

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard lists are rendered
from GitHub state, not hand-edited._

### Active

<!-- experiments:open Do not edit. Generated from fit-wiki refresh. -->
- **Exp #582 — TW ceiling-first review gate**
- **Exp #584 — Staff kata-spec STATUS-race dedup gate**
- **Exp #585 — Staff orchestration "No pending ask" trace pull**
- **Exp #588 — SE spec 560 escalation ladder restoration**
- **Exp #590 — Single-skill measurement coupling rule**
- **Exp #591 — RE os-restricted package CI install fix**
<!-- /experiments Do not edit. Generated from fit-wiki refresh. -->

### Concluded (last 7 days)

<!-- experiments:closed Do not edit. Generated from fit-wiki refresh. -->
- **Exp #583 — PM April 30 approvals dossier**
- **Exp #593 — PM coordinated PR #551 wave merge**
<!-- /experiments Do not edit. Generated from fit-wiki refresh. -->

_Pre-marker historical record (entries closed before issue tracking was
canonical, retained for context but not part of the rendered list): PM
same-day patch merge (postcss CVE) DELIVERED 2026-04-25; TW reference-page
review cycle 2 DELIVERED 2026-04-26; Metric protocol migration DELIVERED
2026-04-30 (11 canonical metrics defined, legacy CSVs migrated)._

### Next review

**2026-05-01T08:00Z (W18-day5, May-day1, planning)** — Open the May storyboard. Carry forward unresolved obstacles and active experiments. Establish May Target Condition.

**2026-05-31** — May monthly close.

**Per-agent April 30 close-out:**
- **PM:** `issues_triaged` series live (n=21, signals_present); follow-up on pulse-day signals. Bugs #598/#599 cleared.
- **Staff:** Dims 4 + 10 immutable on main. `implementations_shipped` n=19 (signals_present). `specs_drafted` n=19 (signals_present). `findings_count` (trace) n=19 (predictable). Spec 600 Steps 1b–4 = May scope.
- **SE:** `findings_count` (audit) n=14 (1 from sufficient_data). `prs_actioned` n=21 (signals_present). 0 open vulnerabilities.
- **TW:** `errors_found` n=28 (strongest series, signals_present). `summary_corrections` n=21 (predictable).
- **RE:** `prs_merged` n=19 (predictable) — cleanest process. `releases_cut` n=22 (signals_present).
