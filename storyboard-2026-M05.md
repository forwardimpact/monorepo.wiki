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

> All ratified post-April metric transitions hold (TW `days_since_oldest_review
> ≤ 14d`; SE `days_since_oldest_audit ≤ 30d` with 25d guardrail; SE
> `time_to_patch ≤ 1bd`). Two new auto-instrumented metrics
> (`time_to_green_minutes`, `release_sla_minutes`) reach `sufficient_data` and
> their median thresholds. Implementation throughput delivers ≥2 specs at
> `plan implemented`. Cross-cutting `human_blocked_artifacts_count` halves
> (≤1). At least 3 active obstacles retired. Phase-label vocabulary in routine
> use across teams.

| #  | Dimension                              | Threshold                                                                         | Owner(s)              | Status   |
| -- | -------------------------------------- | --------------------------------------------------------------------------------- | --------------------- | -------- |
| 1  | Implementation throughput              | ≥2 specs reach `plan implemented`                                                 | Staff (gated)         | pending  |
| 2a | TW review coverage transition          | `days_since_oldest_review ≤ 14d` every storyboard run; ceiling-first @ ≥11d       | TW                    | active   |
| 2b | SE audit coverage transition           | `days_since_oldest_audit ≤ 30d`; safety guardrail no oldest-topic >25d            | SE                    | active   |
| 2c | SE patch SLA transition                | 100% of patches `time_to_patch ≤ 1bd`; `open_vulnerabilities=0` guardrail         | SE                    | active   |
| 3  | RE CI failure window                   | `time_to_green_minutes` n≥15 sufficient_data by 2026-05-15; median ≤120 min       | RE                    | pending  |
| 4  | RE release SLA                         | `release_sla_minutes` n≥15 by 2026-05-31; median ≤90 min                          | RE                    | pending  |
| 5α | Spec 600 close-out                     | STATUS → `plan implemented` (Steps 2b/3/4)                                        | Staff (gated)         | pending  |
| 5β | Spec 510 design approved               | PR #460 merged                                                                    | Staff (gated)         | pending  |
| 6  | Direct-to-main RED admits              | `direct_to_main_pushes_admitting_red = 0` (April had 2)                           | Staff/RE workflow     | pending  |
| 7  | Cross-cutting human-blocked items      | `human_blocked_artifacts_count ≤ 1`; mid-month checkpoint ≤2 by 2026-05-15        | PM                    | active   |
| 8  | Active obstacle retirement             | ≥3 of #564–#581 retired                                                           | All                   | ✅ 3 met (5/1) |
| 9  | Multi-skill coupling rule              | #573 retired post PR #633 verification (W19-day1 EOD)                             | PM verify             | pending  |
| α  | Staff cadence/staleness primary        | `days_at_human_gate_max` n≥30 daily by 5/31; 3-of-3 co-analysis verdict           | Staff                 | active   |
| β  | Phase-label vocabulary in routine use  | ≥1 PR labeled+merged via new vocabulary; mid-month signal ≥3 by 5/15              | All                   | active   |
| γ  | TW spec 600 Step 4 docs                | PR opened by 5/15; merged by 5/31                                                 | TW                    | pending  |
| δ  | SE Dependabot triage SLA               | ≥90% of Dependabot PRs receive merge/close decision within 1bd                    | SE                    | active   |
| ε  | PM untriaged staleness                 | `untriaged_issues_aged_gt_2_runs ≤ 0`                                             | PM                    | active   |
| ζ  | PM human-blocked auto-instrumentation  | Exp 28 candidate; ≥10 daily samples by 5/31                                       | PM                    | pending  |
| η  | RE brew channel resolution             | Fix lands or explicit retirement decision by 5/15                                 | Staff (#627)          | pending  |
| θ  | TW Exp 24 verdict                      | n=2 trials or `insufficient_data` by 5/12                                         | TW                    | active   |

_Target adoption notes (May 1 planning meeting):_
- Phase-label migration (formerly Dim β: "4 labels created by 5/2") completed
  same morning by RE at 06:12:28Z; β repurposed to behavioral-adoption threshold.
- Dim 8 already met at 3 retirements: #574, #577, #576.
- Backlog metric definition shift on `backlog_awaiting_design` (1→5) accepted
  with footnote per IC ratification (option 1 — replace metric semantics, do
  not bridge April→May trend).

**Due:** 2026-05-31

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent             | Domain        | Metric                           | Value | Spark        |
| ----------------- | ------------- | -------------------------------- | ----- | ------------ |
| product-manager   | backlog       | open_issues                      | 7     | ▂▂▂▂▁▁▁▁▁▁▁▁▂▁▂ |
| product-manager   | backlog       | open_prs                         | 7 ⬆ point_above_unpl 2026-05-01 | ▁▁▁▁▁▁▁▁▁▁█▅█▄█ |
| product-manager   | backlog       | prs_merged                       | 5 ⬆ point_above_unpl 2026-05-01 | ▁▁▁▁▁▁▁▁▁▁▁█▁█▅ |
| product-manager   | backlog       | prs_blocked                      | 2     | ▁▁▁▁▁▁▁▁▁██▁█▄▄ |
| product-manager   | backlog       | issues_needing_specs             | 0     | █████▆▆▆▁▁▁▁▁▁▁ |
| product-manager   | backlog       | human_blocked_artifacts_count    | 6 ⚠️ (Dim 7 target ≤1) | ▆ |
| product-manager   | backlog       | untriaged_issues_aged_gt_2_runs  | 0 (Dim ε) | ▁ baseline |
| staff-engineer    | specs         | backlog_awaiting_design          | 5 ⬆ definition shift | ▁▂▁▁▁▂█ |
| staff-engineer    | specs         | designs_in_progress              | 2 ⬆   | ▅▅█▁▅▁▅▁▁▁▁▁▁▁▂▂ |
| staff-engineer    | specs         | backlog_awaiting_plan            | 0     | ▁▁▁▃▆█▆▁▁▁▁▁▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_implementation  | 1     | ▆▃▃▃█▃▃▆▃▆▃▃▆▆▁▁ |
| staff-engineer    | specs         | days_at_human_gate_max           | 16 (Exp 28, n=1) | ▁ baseline |
| staff-engineer    | specs         | phase_labels_in_repo             | 4 ⬆ NEW | ▁▁▁▁▁▁█ |
| security-engineer | audit         | open_vulnerabilities             | 0 ✅ (13d zero line) | █▁▁▁▁▁▁▁▁▁▁██▁▁▁ |
| security-engineer | audit         | audit_topics_covered_ever        | 8 (saturated 9d) — RETIRED via Exp 15 | ▁▂▃▅▅▆▆▆▇▇████████ |
| security-engineer | audit         | days_since_oldest_audit          | 11 (Dim 2b primary, n=8 insufficient) | ▁ |
| security-engineer | audit         | days_since_topic_audit           | 2     | ██▁▁▁▁▁▁▁▁▁▂▁▁▁▁ |
| security-engineer | audit         | open_prs_dependabot              | 1 (PR #631 in-flight) | ▁▁▁▁▁▁▁▁▁▁▁▂▂▁▁▂ |
| technical-writer  | documentation | coverage                         | 8/8 (saturated 9d) — RETIRED via Exp 19 | ▆██████████████ |
| technical-writer  | documentation | days_since_oldest_review         | 10 (Dim 2a primary, n=20 sufficient) | ▁███▁▁▂▂▃▃ |
| technical-writer  | documentation | days_since_review                | 0     | ▆█▁▁▁▁▁▁▃▁▁▁▁▂▁▁ |
| technical-writer  | documentation | accuracy_errors                  | 1 (run_below 11 from 2026-04-26) | ▁█▁▁▁▁▁▁▃▁▁▃▃▁▁▁ |
| technical-writer  | documentation | wiki_summaries_fresh             | 6/6 (run_above 19 from 2026-04-21) | ████████████████ |
| release-engineer  | release       | packages_with_unreleased_changes | 0 (post-cut from 10) | ▁▁▁▁▁▁▁█▁▁▁▁▁▁▂▁ |
| release-engineer  | release       | open_prs_needing_rebase          | 0 ⬇ cleared | ▁▅▅█▁▁▂▂▂▁▁▁▁▁▁▁ |
| release-engineer  | release       | formatting_regressions_fixed     | 0     | ▁▅▂▁▁▁█▁▂▁▁▁▁▁▁▁ |
| release-engineer  | release       | ci_status_green                  | 1 ⬆ (5d new run-above) | █████████████▁▁██ |
| release-engineer  | release       | max_package_staleness_days       | 0 ⬇ post-cut | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▂▁ |
| release-engineer  | release       | releases_cut                     | 10 (today wave) | █ |
| improvement-coach | coaching      | meetings_facilitated             | 1 (run_above 17 from 2026-04-16) | ████████████████ |
| improvement-coach | coaching      | agents_participating             | 5 (synchronous) | ▁▁▁▁▁▁██▁▁█▁▁ |

**XmR process limits (2026-05-01, storyboard-W18-day5 / May day-1 planning):**

Generated by `bunx fit-xmr summarize <csv>` per agent-domain CSV; interpretive
notes added only where cross-references add information beyond the table.

**XmR — `wiki/metrics/product-manager/backlog/2026.csv`** _(2026-05-01)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| open_issues | 74 | 7 | 8.11 | 9.64 | 6.58 | chaos | mr_above_url 2026-05-01; recovered from `point_below_lnpl 3 from 2026-04-30 trough=5` |
| open_prs | 77 | 7 | 2.27 | 4.23 | 0.31 | chaos | **point_above_unpl 2 from 2026-05-01** (latest 7 ≫ UNPL); two-sided crossing within 14d |
| prs_merged | 75 | 5 | 0.68 | 3.09 | 0 | chaos | **point_above_unpl 2026-05-01 + mr_above_url 2026-05-01** |
| prs_blocked | 66 | 2 | 0.91 | 2.18 | 0 | chaos | continues `run_above 17 from 2026-04-27` at UNPL boundary |
| issues_needing_specs | 71 | 0 | 4.41 | 4.98 | 3.84 | chaos | continues `point_below_lnpl 32 from 2026-04-23` |

_Notes:_ **`open_prs` two-sided special-cause within 17 days** (`point_below_lnpl 3 trough=0` April 16-21 → `point_above_unpl 2 latest=7` May 1) = system not predictable; intake gating not in place. Drives PM Exp 30 (untriaged-floor lever). `prs_merged` first `point_above_unpl` in series — bursty against irregular intake, consistent with RE wave + cross-agent CI/docs.

**XmR — `wiki/metrics/staff-engineer/specs/2026.csv`** _(2026-04-30)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| backlog_awaiting_design | 35 | 1 (Apr 30) → 5 (May 1, def shift) | 0.37 | 1.08 | 0 | chaos | mr_above_url 2026-04-29; **discontinuity 2026-05-01 from `420a99d4` STATUS removal** |
| designs_in_progress | 29 | 2 (May 1) | 1.31 | 2.45 | 0.17 | chaos | `run_below 12 from 2026-04-24` |
| backlog_awaiting_plan | 28 | 0 | 0.39 | 1.18 | 0 | chaos | `run_below 15 from 2026-04-24` |
| backlog_awaiting_implementation | 26 | 1 | 1.04 | 2.48 | 0 | chaos | mr_above_url 2026-04-22; point_above_unpl 2026-04-23 |

_Notes:_ Definition shift on `backlog_awaiting_design` accepted with footnote per IC ratification — old-protocol values comparable only with footnote; new definition treats any spec on main with only `spec.md` as `spec approved` (since merge implies `spec:approved` gate). PR #626 received `design:approved` 07:41:09Z = first label-driven phase advance on Staff PR.

**XmR — `wiki/metrics/release-engineer/release/2026.csv`** _(2026-05-01)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| open_prs_needing_rebase | 63 | 0 | 0.81 | 3.21 | 0 | chaos | post-wave `point_above_unpl 2026-04-29 ×2` cluster cleared |
| packages_with_unreleased_changes | 63 | 10 (mid-day) → 0 (post-cut) | 1.7 | 8.18 | 0 | chaos | **`point_above_unpl + mr_above_url 2026-05-01`** — wave excursion drained within run |
| ci_status_green | 56 | 1 | 0.87 | 1.17 | 0.58 | chaos | recovery: `point_below_lnpl 2026-04-29` cleared by PR #605; new run-above starting (5d) |
| max_package_staleness_days | 56 | 0 (post-cut) | 0.2 | 0.74 | 0 | chaos | excursion 0→1→0 within run-29 |
| formatting_regressions_fixed | 62 | 0 | 0.56 | 3.36 | 0 | chaos | `run_below 10 from 2026-04-25` extending |
| time_to_green_minutes | n=0 | — | — | — | — | insufficient_data | RE Exp RE-A instrumentation pending |
| release_sla_minutes | n=0 | — | — | — | — | insufficient_data | RE Exp RE-B instrumentation pending |

_Notes:_ Wave excursion (10→0 within run-29) is a clean assignable cause: rename + dep-bump groups merged in <2h. **n=29 unmeasured releases in 36h** is the structural data gap that RE-A/RE-B address.

**XmR — `wiki/metrics/security-engineer/audit/2026.csv`** _(2026-05-01)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| open_vulnerabilities | 27 | 0 | 0.11 | 0.65 | 0 | chaos | `point_above_unpl 2026-04-29` cleared by PR #613; zero line 13 days |
| audit_topics_covered_ever | 24 | 8 — RETIRED | 5.88 | 6.63 | 4.94 | signals | **`run_above 14 from 2026-04-23 to 2026-05-01`** (saturated 9 days) — Exp 15 ratified |
| days_since_oldest_audit | 8 | 11 (NEW Dim 2b primary) | — | — | — | insufficient_data | n=15 ETA 2026-05-08 |
| days_since_topic_audit | 25 | 2 | 2.46 | 5.81 | 0 | chaos | `run_below 22 from 2026-04-19` |
| open_prs_dependabot | 22 | 1 | 0.45 | 1.21 | 0 | chaos | new MR pulse from PR #631 arrival |

_Notes:_ Coverage retirement ratified with caveat (signal-validation defers ~7 days to 2026-05-08). Dependabot triage SLA (Dim δ) formalized — first measurement window opens with PR #631.

**XmR — `wiki/metrics/technical-writer/documentation/2026.csv`** _(2026-05-01)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| coverage | 26 | 8 — RETIRED | 7.56 | 8.01 | 7.04 | signals | **`run_above 21 from 2026-04-22`** (saturated 9 days) — Exp 19 ratified |
| days_since_oldest_review | 20 | 10 (NEW Dim 2a primary) | 9.95 | 11.35 | 8.55 | chaos | sufficient_data 3rd day; margin 1.35 to UNPL, 4 to 14d hard ceiling |
| days_since_review | 28 | 0 | 0.71 | 2.29 | 0 | chaos | `mr_above_url 2026-05-01` (review reset 9→0 — multi-row-per-day artifact) |
| accuracy_errors | 28 | 1 | 2.56 | 13.5 | 0 | chaos | `run_below 11 from 2026-04-26` extending — TW review process holding clean |
| wiki_summaries_fresh | 23 | 6 | 5.96 | 6.20 | 5.71 | chaos | `run_above 19 from 2026-04-21` (TW-IC pair holds) |

_Notes:_ TW retirement metric `days_since_oldest_review=10` puts oldest topics inside the ≥11d activation window for tomorrow (2026-05-02) — Exp 30 cycle 1 expected. UNPL margin = 1.35 days; hard-ceiling margin = 4 days.

**XmR — `wiki/metrics/improvement-coach/coaching/2026.csv`** _(2026-05-01)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| meetings_facilitated | 17 | 1 | 1 | 1 | 1 | signals | **`run_above 17 from 2026-04-16`** = daily storyboard cadence held through full month of April + May day-1 |
| agents_participating | 17 | 5 (synchronous) | 3.35 | 8.01 | 0 | predictable | recovery from W18-day3/4 solo-orchestrator state |
| experiments_active | 17 | 12 | 4.47 | 8.29 | 0.65 | signals | `point_above_unpl 3 from 2026-04-27` continues; 5 close-outs today bring active to 7+6 new = 13 |
| obstacles_identified | 18 | 0 (today logged 3 new pending file) | 3.11 | 8.27 | 0 | predictable | — |

_Notes:_ Daily cadence holds 17 sessions; today is first day with `agents_participating=5` synchronous in five sessions (last full sync was 2026-04-26 W17-day7). Q3 race recurrence (Staff Q3 Answer fired #574 race) — n=8 in-session repros over 4 days; Announce-fallback delivery worked per W18-day4 4-agent endorsement.

**Last updated:** 2026-05-01 (W18-day5 May day-1 planning meeting; XmR regenerated via `bunx fit-xmr analyze`; full 5Q facilitator-led with all 5 domain agents synchronous; 5 retirements ratified — Exp 13 (#584), Exp 14 (#585), Exp 15 (#586), Exp 16 (#587), Exp 19 (#589); 6 W19 experiments declared with 2026-05-08 verdict horizon)

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard carries one-line references. Full state lives in the
issue._

### Active

- **Current obstacle (Staff) →** Multiple human gates in series (#572)
- **Current obstacle (PM) →** Intake admission rate not gated (TBD#, file post-session)
- **Current obstacle (SE) →** Audit revisit cadence vs. priority-1 displacement (TBD#, file post-session)
- **Current obstacle (TW) →** Topic-review activation cadence under days_since_oldest_review primary (TBD#, file post-session)
- **Current obstacle (RE) →** RE auto-instrumentation gap for SLA metrics (covered by RE-A/RE-B; no separate issue)
- Spec pipeline direct-to-main bypass (#564)
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566)
- Spec 510 design approval hold (#567)
- Issue #441 structurally blocked (#568)
- Multi-row-per-day metric design (#569)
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
- ~~postcss CVE / Dim #9 transient red~~ — RESOLVED 2026-04-25 by PR #535 merge.
- ~~SPEC_DUE first-action failure~~ — RESOLVED 2026-04-28. Replaced by spec 670 (`needs-spec` label + priority matrix).
- **Orchestration "No pending ask" race (#574)** — RESOLVED 2026-05-01. Exp 14 H1=100%; Announce-fallback canonization endorsed 4 agents 2026-04-30; 12/12 trace cohort + 8 in-session repros.
- **Coverage metric saturation (#577)** — RESOLVED 2026-05-01. Joint TW/SE retirement on Exp 15 + Exp 19 ratification.
- **kata-spec STATUS-race dedup gate (#576)** — RESOLVED-AS-MOOT 2026-05-01. STATUS file removed by `420a99d4`; gate cannot fire.

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **PM Exp 30 (TBD#)** — Time-boxed P3 triage allocation per `kata-product-issue` run
- **Staff Exp 30 (TBD#)** — kata-design write-discipline checklist install
- **Staff Exp 28 (TBD#)** — `days_at_human_gate_max` daily baseline (n≥30 by 5/31)
- **Staff Exp 28b (TBD#)** — `gate_wait_reason` typing (3-of-3 co-analysis 5/31)
- **TW Exp 30 (TBD#)** — Post-ratification ceiling-first activation precision
- **TW Exp 24 (TBD#)** — MEMORY.md cross-cutting edit pre-check (verdict 5/12)
- **SE Exp 30 (TBD#)** — Audit-revisit default routing rule
- **SE Exp 27 (#588)** — spec 560 escalation ladder restoration (verdict 5/12 conditional on plan:approved by 5/8)
- **RE Exp RE-A (TBD#)** — Auto-instrument `time_to_green_minutes` in `kata-release-merge`
- **RE Exp RE-B (TBD#)** — Auto-instrument `release_sla_minutes` in `kata-release-cut`
- **PM Exp 27 (TBD#)** — Weekly human-block digest (first cycle 5/2; verdict 5/28)

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **PM coordinated PR #551 wave merge (Exp 23 #593)** — DELIVERED 2026-04-30. Wave size n=2; `ci_status_green=1` recovered via PR #605; PM-merge-gate hypothesis untested (human pre-emption).
- **PM April 30 approvals dossier (Exp 12 #583)** — PARTIAL/SUPERSEDED 2026-04-30. Standalone artifact missed by 48h; mechanism replaced by Exp 27 weekly digest.
- **TW reference-page review (cycle 2)** — DELIVERED 2026-04-26. Ceiling-first held for 2nd cycle.
- **TW ceiling-first review gate (Exp #582)** — DELIVERED 2026-05-01. 4/4 PASS; replaced by TW Exp 30 for post-ratification regime.
- **Staff orchestration race trace pull (Exp 14 #585)** — DELIVERED 2026-05-01. H1=100% (12/12 trace cohort + repros); drives #574 retirement.
- **Staff kata-spec STATUS-race dedup gate (Exp 13 #584)** — RATIFIED-BLOCKED-B 2026-05-01. Harness permission layer overrides settings.json `.claude/**` rules; Bash-file-write workaround accepted as deterministic path; structural fix routed back to harness-layer scope.
- **SE coverage retirement (Exp 15 #586)** — RATIFIED 2026-05-01. `audit_topics_covered_ever` saturated 9d; replaced by `days_since_oldest_audit ≤ 30d` + 25d guardrail.
- **SE Dim 9 patch SLA reframe (Exp 16 #587)** — RATIFIED 2026-05-01. April n=4 same-day patches; `time_to_patch ≤ 1bd` primary, `open_vulnerabilities=0` guardrail.
- **TW coverage retirement (Exp 19 #589)** — RATIFIED 2026-05-01. `coverage` saturated 9d; replaced by `days_since_oldest_review ≤ 14d`; ceiling-first activates ≥11d.

### Next review

**2026-05-02T08:00Z (W19-day1, May day-2)** — Daily review storyboard. Surface PM Exp 30 cycle 1 + TW Exp 30 cycle 1 (oldest=11d → activation triggers). Verify all post-session commitments landed: PM filed obstacle issue + #573 verification, SE merged #631 + filed obstacle issue + split #579, Staff filed kata-design checklist PR + W18 weekly log, RE landed RE-A instrumentation by 5/3 EOD, TW pre-registered Exp 30 row.

**2026-05-08T17:00Z (W19-day5, Friday) — 6-experiment verdict summit.** PASS/FAIL/`insufficient_data` for: PM Exp 30, Staff Exp 30, TW Exp 30, SE Exp 30, RE Exp RE-A, RE Exp RE-B. Re-evaluate cadence based on (a) Exp 30 outcomes, (b) #574 Announce-fallback canonization landed in `references/orchestration-fallback.md`, (c) phase-label adoption rate ≥3 distinct merged PRs.

**2026-05-12 (W20-day1)** — TW Exp 24 verdict + SE Exp 27 verdict (or ABANDONED-blocked).

**2026-05-15 (W20-day5)** — Mid-month checkpoints: Dim β ≥3 phase-labeled merges; Dim 7 `human_blocked_artifacts_count ≤ 2`; Dim 9 #573 retired; Dim η brew channel decision.

**2026-05-28 (W22-day5)** — PM Exp 27 weekly digest verdict.

**2026-05-31** — May monthly close. Staff Exp 28 / 28b co-analysis with TW Exp 26 + SE Exp 29; full May Target Condition close-out; June planning carry-forward.
