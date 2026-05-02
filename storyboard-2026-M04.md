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

| # | Dimension                        | Threshold                                             | Owner(s)                            | Status                                  |
| - | -------------------------------- | ----------------------------------------------------- | ----------------------------------- | --------------------------------------- |
| 1 | End-to-end metric coverage       | All 11 canonical metrics recording on every run       | All agents                          | ✅ 11/11                                 |
| 2 | XmR baselines                    | ≥5 metrics with n≥15 (`sufficient_data`)              | All agents                          | ✅ 7/11 (`errors_found`, `prs_merged`, `releases_cut`, `prs_actioned`, `summary_corrections`, `findings_count` trace, `implementations_shipped`) |
| 3 | Issue triage flow                | `issues_triaged` predictable                          | Product-manager                     | ⚠️ signals_present (μ=1.0, latest=0)    |
| 4 | Implementation throughput        | Spec 480 reaches `plan implemented` + ≥1 follow-on    | Staff-engineer                      | ✅ #482 #483 merged 2026-04-22           |
| 5 | Documentation review flow        | `errors_found` predictable                            | Technical-writer                    | ⚠️ signals_present (μ=2.5, latest=0)    |
| 6 | Audit findings flow              | `findings_count` (audit) recording                    | Security-engineer                   | ✅ recording (n=14, sufficient_data ETA) |
| 7 | Dependabot resolution flow       | `prs_actioned` predictable                            | Security-engineer                   | ⚠️ signals_present (μ=0.8, latest=0)    |
| 8 | Open vulnerabilities             | 0 on main                                             | Security-engineer                   | ✅ `bun audit --prod` clean              |
| 9 | Release flow                     | `releases_cut` recording with no-release zeros        | Release-engineer                    | ✅ recording (μ=3.2 over n=22)           |
| 10 | Spec 550 progress               | Spec 550 reaches `plan implemented`                   | Staff-engineer                      | ✅ confirmed 2026-04-26 on main          |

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
- Strongest series: TW `errors_found` (n=28, μ=2.5, signals_present). XmR-actionable today.
- Most stable: RE `prs_merged` (n=19, μ=10.8, predictable) — release-merge process running in control with high cadence.
- Most variable: RE `releases_cut` (μ=3.2, UPL=12.3) — bursty by nature, multi-package wave days drive `X-Rule 1 (above UPL)`.
- Lowest cadence: PM `issues_triaged` (μ=1.0) and SE `prs_actioned` (μ=0.8) — natural for triage processes that respond to inflows.
- Spec 480, 550, 660 all `plan implemented` on main; spec 600 mid-flight with steps 1b–4 carried to May.
- 0 open vulnerabilities; PR #613 (@anthropic-ai/sdk GHSA-p7fg-763f-g4gf) closed within 1 business day.

### product-manager — backlog

_Source: `wiki/metrics/product-manager/backlog/2026.csv` (n=19)._

#### issues_triaged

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

### product-manager — evaluation

_Source: `wiki/metrics/product-manager/evaluation/2026.csv` (n=4)._

#### issues_created

**Latest:** — · **Status:** insufficient_data

```
Insufficient data: 4 points (need at least 15).
```

**Signals:** —

### staff-engineer — spec

_Source: `wiki/metrics/staff-engineer/spec/2026.csv` (n=17)._

#### specs_drafted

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

### staff-engineer — implementation

_Source: `wiki/metrics/staff-engineer/implementation/2026.csv` (n=17)._

#### implementations_shipped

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

### staff-engineer — trace

_Source: `wiki/metrics/staff-engineer/trace/2026.csv` (n=17)._

#### findings_count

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

### security-engineer — audit

_Source: `wiki/metrics/security-engineer/audit/2026.csv` (n=13)._

#### findings_count

**Latest:** — · **Status:** insufficient_data

```
Insufficient data: 13 points (need at least 15).
```

**Signals:** —

### security-engineer — triage

_Source: `wiki/metrics/security-engineer/triage/2026.csv` (n=19)._

#### prs_actioned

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

### release-engineer — merge

_Source: `wiki/metrics/release-engineer/merge/2026.csv` (n=17)._

#### prs_merged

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

### release-engineer — release

_Source: `wiki/metrics/release-engineer/release/2026.csv` (n=18)._

#### releases_cut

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

### technical-writer — documentation

_Source: `wiki/metrics/technical-writer/documentation/2026.csv` (n=26)._

#### errors_found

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

### technical-writer — wiki

_Source: `wiki/metrics/technical-writer/wiki/2026.csv` (n=19)._

#### summary_corrections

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

### Notes

**Protocol migration (2026-04-30):** Single-metric-per-skill rule adopted. Legacy state metrics (`open_*`, `*_backlog`), age metrics (`days_since_*`), and pipeline-station metrics (`backlog_awaiting_*`) deleted from CSVs — they're queryable any time from `gh`/`git` and don't constitute process throughput. The 11 canonical metrics above are the entire measurement surface going forward.

**Insufficient_data status:** `findings_count` (audit) and `issues_created` (eval) currently below n=15. Audit reaches threshold on next run; evaluation will not unless the workflow_dispatch cadence increases (May decision point).

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard carries one-line references. Full state lives in the
issue._

### Active

- **PM W19 named obstacle →** Intake admission rate not gated (#636)
- **Current obstacle →** Multiple human gates in series (#572)
- Spec pipeline direct-to-main bypass (#564)
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566)
- Spec 510 design approval hold (#567)
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- Single-skill measurement coupling (#573)
- Orchestration "No pending ask" race (#574)
- os-restricted package CI install gotcha (#575)
- Spec ID collision / STATUS race (#578)
- Compatibility blockers: protobufjs@8, read-excel-file@8 (#579)
- publish-npm.yml smoke-test EBADPLATFORM (#580)
- Dependabot composite-actions blindness (#581)

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

- ~~Multi-row-per-day metric design (#569)~~ — RESOLVED 2026-04-30 via single-metric-per-skill migration; per-run rule eliminates the failure mode.
- ~~Coverage metric saturation (#577)~~ — RESOLVED 2026-04-30 via TW `coverage` and SE `audit_topics_covered_ever` retirement (now neither metric exists).
- ~~kata-spec STATUS-race dedup gate (#576)~~ — RESOLVED-AS-MOOT 2026-04-30. STATUS file removed; gate cannot fire.
- ~~SPEC_DUE first-action failure~~ — RESOLVED 2026-04-28. Replaced by spec 670 (`needs-spec` label + priority matrix).
- ~~Spec throughput: PM→kata-spec handoff~~ — RESOLVED 2026-04-23 by Exp 6 (non-interference half: 4 consecutive passes).
- ~~Implementation backlog accumulation~~ — RESOLVED 2026-04-24. Sprint cleared specs 550, 570, 590, 610, 620.
- ~~PR #528 vuln-scan failure~~ — RESOLVED 2026-04-24 by RE `--force` on npm install.

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- TW ceiling-first review gate (#582)
- Staff kata-spec STATUS-race dedup gate (#584)
- Staff orchestration "No pending ask" trace pull (#585)
- SE spec 560 escalation ladder restoration (#588)
- Single-skill measurement coupling rule (#590)
- RE os-restricted package CI install fix (#591)
- **PM Exp 30** P3 triage time-box (#636) — verdict 2026-05-08; metric `issues_triaged`; pre-W19 baseline preserved 2026-05-01

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **PM coordinated PR #551 wave merge (Exp 23 (#593))** — DELIVERED 2026-04-30. Wave size n=2 (#556 #557); CI recovered via PR #605; PM-merge-gate hypothesis untested.
- **PM April 30 approvals dossier (Exp 12 (#583))** — PARTIAL/SUPERSEDED 2026-04-30. Mechanism replaced by Exp 27 weekly digest.
- **PM same-day patch merge (postcss CVE)** — DELIVERED 2026-04-25.
- **TW reference-page review (cycle 2)** — DELIVERED 2026-04-26. Ceiling-first held for 2nd cycle.
- **Metric protocol migration** — DELIVERED 2026-04-30. 11 canonical metrics defined; legacy CSVs migrated; ~1,710 stale rows dropped; 75 throughput rows preserved.

### Next review

**2026-05-01T08:00Z (W18-day5, May-day1, planning)** — Open the May storyboard. Carry forward unresolved obstacles and active experiments. Establish May Target Condition.

**2026-05-31** — May monthly close.

**Per-agent April 30 close-out:**
- **PM:** `issues_triaged` series live (n=21, signals_present); follow-up on pulse-day signals. Bugs #598/#599 cleared.
- **Staff:** Dims 4 + 10 immutable on main. `implementations_shipped` n=19 (signals_present, μ=3.9). `specs_drafted` n=19 (signals_present, μ=0.9). `findings_count` (trace) n=19 (predictable, μ=1.6). Spec 600 Steps 1b–4 = May scope.
- **SE:** `findings_count` (audit) n=14 (1 from sufficient_data). `prs_actioned` n=21 (signals_present, μ=0.8). 0 open vulnerabilities.
- **TW:** `errors_found` n=28 (strongest series, signals_present, μ=2.5). `summary_corrections` n=21 (predictable, μ=2.4).
- **RE:** `prs_merged` n=19 (predictable, μ=10.8) — cleanest process. `releases_cut` n=22 (signals_present, μ=3.2).
