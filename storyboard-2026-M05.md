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

**Last updated:** 2026-05-01 (W18-day5 May day-1 planning meeting; XmR regenerated via `bunx fit-xmr analyze`; full 5Q facilitator-led with all 5 domain agents synchronous; 5 retirements ratified — Exp 13 (#584), Exp 14 (#585), Exp 15 (#586), Exp 16 (#587), Exp 19 (#589); 6 W19 experiments declared with 2026-05-08 verdict horizon)

### Headlines

_Status changes since the April 30 close._

- PM `open_prs` 4→**7** (`point_above_unpl 2 from 2026-05-01`); two-sided special-cause within 17 days (April 16-21 trough → May 1 peak) — system not predictable, intake gating not in place.
- PM `prs_merged` 3→**5** (`point_above_unpl 2026-05-01 + mr_above_url`) — first `point_above_unpl` in series, bursty against irregular intake.
- PM **two new metrics:** `human_blocked_artifacts_count=6` ⚠️ (Dim 7 target ≤1) and `untriaged_issues_aged_gt_2_runs=0` (Dim ε baseline).
- Staff `backlog_awaiting_design` 1→**5** — definition shift from `420a99d4` STATUS removal; old/new comparable only with footnote.
- Staff `designs_in_progress` 1→**2** ⬆.
- Staff **two new metrics:** `days_at_human_gate_max=16` (Exp 28, n=1 baseline) and `phase_labels_in_repo=4` (NEW — first label-driven phase advance on PR #626 at 07:41:09Z).
- SE `audit_topics_covered_ever` **RETIRED** via Exp 15 ratification (saturated 9d, `run_above 14 from 2026-04-23`); replaced by `days_since_oldest_audit ≤ 30d` + 25d guardrail.
- SE **new metric:** `days_since_oldest_audit=11` (Dim 2b primary, n=8 insufficient_data, n=15 ETA 2026-05-08).
- SE `open_prs_dependabot` 0→**1** (PR #631 arrival, new MR pulse).
- TW `coverage` **RETIRED** via Exp 19 ratification (saturated 9d, `run_above 21 from 2026-04-22`); replaced by `days_since_oldest_review ≤ 14d`; ceiling-first activates ≥11d.
- TW `days_since_oldest_review` 9→**10** — n=20 sufficient_data 3rd day; margin 1.35 to UNPL, 4 to 14d hard ceiling. Tomorrow (2026-05-02) ≥11d activation expected (Exp 30 cycle 1).
- TW `days_since_review` 1→**0** (`mr_above_url 2026-05-01` — review reset 9→0, multi-row-per-day artifact).
- TW `accuracy_errors` 0→**1** (`run_below 11 from 2026-04-26` extending).
- RE `packages_with_unreleased_changes` 0→**10**→**0** within 36h (`point_above_unpl + mr_above_url 2026-05-01`) — wave excursion drained within run; n=29 unmeasured releases is the structural gap RE-A/RE-B address.
- RE `open_prs_needing_rebase` 5→**0** ⬇ cleared (post-wave `point_above_unpl 2026-04-29 ×2` cluster cleared).
- RE `ci_status_green=1` ⬆ — 5d new run-above starting (PR #605 cleared `point_below_lnpl 2026-04-29`).
- RE **new metric:** `releases_cut=10` (today's wave). Two more pending instrumentation: `time_to_green_minutes` (Exp RE-A) and `release_sla_minutes` (Exp RE-B), both n=0.
- IC `agents_participating` 1→**5** synchronous — first full sync in five sessions (last was 2026-04-26 W17-day7); recovery from W18-day3/4 solo-orchestrator state.
- IC `experiments_active=12` continues `point_above_unpl 3 from 2026-04-27`; 5 close-outs today bring active to 13 (with 6 new W19 declarations).

### product-manager — backlog

_Source: `wiki/metrics/product-manager/backlog/2026.csv` (2026-05-01)._

#### open_issues

**Latest:** 7 · **Status:** chaos

▂▂▂▂▁▁▁▁▁▁▁▁▂▁▂

`n=74` · `x̄=8.11` · `UNPL=9.64` · `LNPL=6.58`

**Signals:** mr_above_url 2026-05-01; recovered from `point_below_lnpl 3 from 2026-04-30 trough=5`

#### open_prs

**Latest:** 7 · **Status:** chaos ⬆ point_above_unpl 2026-05-01

▁▁▁▁▁▁▁▁▁▁█▅█▄█

`n=77` · `x̄=2.27` · `UNPL=4.23` · `LNPL=0.31`

**Signals:** **point_above_unpl 2 from 2026-05-01** (latest 7 ≫ UNPL); two-sided crossing within 14d

_Note:_ two-sided special-cause within 17 days (`point_below_lnpl 3 trough=0` April 16-21 → `point_above_unpl 2 latest=7` May 1) — system not predictable; intake gating not in place. Drives PM Exp 30 (untriaged-floor lever).

#### prs_merged

**Latest:** 5 · **Status:** chaos ⬆ point_above_unpl 2026-05-01

▁▁▁▁▁▁▁▁▁▁▁█▁█▅

`n=75` · `x̄=0.68` · `UNPL=3.09` · `LNPL=0`

**Signals:** **point_above_unpl 2026-05-01 + mr_above_url 2026-05-01**

_Note:_ first `point_above_unpl` in series — bursty against irregular intake, consistent with RE wave + cross-agent CI/docs.

#### prs_blocked

**Latest:** 2 · **Status:** chaos

▁▁▁▁▁▁▁▁▁██▁█▄▄

`n=66` · `x̄=0.91` · `UNPL=2.18` · `LNPL=0`

**Signals:** continues `run_above 17 from 2026-04-27` at UNPL boundary

#### issues_needing_specs

**Latest:** 0 · **Status:** chaos

█████▆▆▆▁▁▁▁▁▁▁

`n=71` · `x̄=4.41` · `UNPL=4.98` · `LNPL=3.84`

**Signals:** continues `point_below_lnpl 32 from 2026-04-23`

#### human_blocked_artifacts_count

**Latest:** 6 · **Status:** insufficient_data ⚠️ (Dim 7 target ≤1)

▆

_(no XmR row yet — baseline metric for Dim 7)_

#### untriaged_issues_aged_gt_2_runs

**Latest:** 0 · **Status:** insufficient_data (Dim ε baseline)

▁ baseline

_(no XmR row yet — baseline metric for Dim ε)_

### staff-engineer — specs

_Source: `wiki/metrics/staff-engineer/specs/2026.csv` (2026-04-30)._

#### backlog_awaiting_design

**Latest:** 5 · **Status:** chaos ⬆ definition shift

▁▂▁▁▁▂█

`n=35` · `latest=1 (Apr 30) → 5 (May 1, def shift)` · `x̄=0.37` · `UNPL=1.08` · `LNPL=0`

**Signals:** mr_above_url 2026-04-29; **discontinuity 2026-05-01 from `420a99d4` STATUS removal**

_Note:_ definition shift accepted with footnote per IC ratification — old-protocol values comparable only with footnote; new definition treats any spec on main with only `spec.md` as `spec approved` (since merge implies `spec:approved` gate). PR #626 received `design:approved` 07:41:09Z = first label-driven phase advance on Staff PR.

#### designs_in_progress

**Latest:** 2 · **Status:** chaos ⬆

▅▅█▁▅▁▅▁▁▁▁▁▁▁▂▂

`n=29` · `x̄=1.31` · `UNPL=2.45` · `LNPL=0.17`

**Signals:** `run_below 12 from 2026-04-24`

#### backlog_awaiting_plan

**Latest:** 0 · **Status:** chaos

▁▁▁▃▆█▆▁▁▁▁▁▁▁▁▁

`n=28` · `x̄=0.39` · `UNPL=1.18` · `LNPL=0`

**Signals:** `run_below 15 from 2026-04-24`

#### backlog_awaiting_implementation

**Latest:** 1 · **Status:** chaos

▆▃▃▃█▃▃▆▃▆▃▃▆▆▁▁

`n=26` · `x̄=1.04` · `UNPL=2.48` · `LNPL=0`

**Signals:** mr_above_url 2026-04-22; point_above_unpl 2026-04-23

#### days_at_human_gate_max

**Latest:** 16 · **Status:** insufficient_data (Exp 28, n=1)

▁ baseline

_(no XmR row yet — daily-baseline metric, n≥30 ETA 5/31)_

#### phase_labels_in_repo

**Latest:** 4 · **Status:** insufficient_data ⬆ NEW

▁▁▁▁▁▁█

_(no XmR row yet — new vocabulary-adoption metric)_

### security-engineer — audit

_Source: `wiki/metrics/security-engineer/audit/2026.csv` (2026-05-01)._

#### open_vulnerabilities

**Latest:** 0 · **Status:** chaos ✅ (13d zero line)

█▁▁▁▁▁▁▁▁▁▁██▁▁▁

`n=27` · `x̄=0.11` · `UNPL=0.65` · `LNPL=0`

**Signals:** `point_above_unpl 2026-04-29` cleared by PR #613; zero line 13 days

#### audit_topics_covered_ever

**Latest:** 8 — RETIRED via Exp 15 · **Status:** signals (saturated 9d)

▁▂▃▅▅▆▆▆▇▇████████

`n=24` · `x̄=5.88` · `UNPL=6.63` · `LNPL=4.94`

**Signals:** **`run_above 14 from 2026-04-23 to 2026-05-01`** (saturated 9 days) — Exp 15 ratified

_Note:_ retired in favor of `days_since_oldest_audit ≤ 30d` + 25d guardrail. Signal-validation defers ~7 days to 2026-05-08.

#### days_since_oldest_audit

**Latest:** 11 · **Status:** insufficient_data (NEW Dim 2b primary)

▁

`n=8` · n=15 ETA 2026-05-08

_(no XmR limits yet — new metric)_

#### days_since_topic_audit

**Latest:** 2 · **Status:** chaos

██▁▁▁▁▁▁▁▁▁▂▁▁▁▁

`n=25` · `x̄=2.46` · `UNPL=5.81` · `LNPL=0`

**Signals:** `run_below 22 from 2026-04-19`

#### open_prs_dependabot

**Latest:** 1 · **Status:** chaos (PR #631 in-flight)

▁▁▁▁▁▁▁▁▁▁▁▂▂▁▁▂

`n=22` · `x̄=0.45` · `UNPL=1.21` · `LNPL=0`

**Signals:** new MR pulse from PR #631 arrival

_Note:_ Dependabot triage SLA (Dim δ) formalized — first measurement window opens with PR #631.

### technical-writer — documentation

_Source: `wiki/metrics/technical-writer/documentation/2026.csv` (2026-05-01)._

#### coverage

**Latest:** 8/8 — RETIRED via Exp 19 · **Status:** signals (saturated 9d)

▆██████████████

`n=26` · `x̄=7.56` · `UNPL=8.01` · `LNPL=7.04`

**Signals:** **`run_above 21 from 2026-04-22`** (saturated 9 days) — Exp 19 ratified

_Note:_ retired in favor of `days_since_oldest_review ≤ 14d`; ceiling-first activates ≥11d.

#### days_since_oldest_review

**Latest:** 10 · **Status:** chaos (NEW Dim 2a primary, n=20 sufficient)

▁███▁▁▂▂▃▃

`n=20` · `x̄=9.95` · `UNPL=11.35` · `LNPL=8.55`

**Signals:** sufficient_data 3rd day; margin 1.35 to UNPL, 4 to 14d hard ceiling

_Note:_ oldest topics inside the ≥11d activation window for tomorrow (2026-05-02) — Exp 30 cycle 1 expected. UNPL margin = 1.35 days; hard-ceiling margin = 4 days.

#### days_since_review

**Latest:** 0 · **Status:** chaos

▆█▁▁▁▁▁▁▃▁▁▁▁▂▁▁

`n=28` · `x̄=0.71` · `UNPL=2.29` · `LNPL=0`

**Signals:** `mr_above_url 2026-05-01` (review reset 9→0 — multi-row-per-day artifact)

#### accuracy_errors

**Latest:** 1 · **Status:** chaos · run_below 11 from 2026-04-26

▁█▁▁▁▁▁▁▃▁▁▃▃▁▁▁

`n=28` · `x̄=2.56` · `UNPL=13.5` · `LNPL=0`

**Signals:** `run_below 11 from 2026-04-26` extending — TW review process holding clean

#### wiki_summaries_fresh

**Latest:** 6/6 · **Status:** chaos · run_above 19 from 2026-04-21

████████████████

`n=23` · `x̄=5.96` · `UNPL=6.20` · `LNPL=5.71`

**Signals:** `run_above 19 from 2026-04-21` (TW-IC pair holds)

### release-engineer — release

_Source: `wiki/metrics/release-engineer/release/2026.csv` (2026-05-01)._

#### packages_with_unreleased_changes

**Latest:** 0 (post-cut from 10) · **Status:** chaos

▁▁▁▁▁▁▁█▁▁▁▁▁▁▂▁

`n=63` · `latest=10 (mid-day) → 0 (post-cut)` · `x̄=1.7` · `UNPL=8.18` · `LNPL=0`

**Signals:** **`point_above_unpl + mr_above_url 2026-05-01`** — wave excursion drained within run

_Note:_ wave excursion (10→0 within run-29) is a clean assignable cause: rename + dep-bump groups merged in <2h.

#### open_prs_needing_rebase

**Latest:** 0 · **Status:** chaos ⬇ cleared

▁▅▅█▁▁▂▂▂▁▁▁▁▁▁▁

`n=63` · `x̄=0.81` · `UNPL=3.21` · `LNPL=0`

**Signals:** post-wave `point_above_unpl 2026-04-29 ×2` cluster cleared

#### formatting_regressions_fixed

**Latest:** 0 · **Status:** chaos

▁▅▂▁▁▁█▁▂▁▁▁▁▁▁▁

`n=62` · `x̄=0.56` · `UNPL=3.36` · `LNPL=0`

**Signals:** `run_below 10 from 2026-04-25` extending

#### ci_status_green

**Latest:** 1 · **Status:** chaos ⬆ (5d new run-above)

█████████████▁▁██

`n=56` · `x̄=0.87` · `UNPL=1.17` · `LNPL=0.58`

**Signals:** recovery: `point_below_lnpl 2026-04-29` cleared by PR #605; new run-above starting (5d)

#### max_package_staleness_days

**Latest:** 0 · **Status:** chaos ⬇ post-cut

▁▁▁▁▁▁▁▁▁▁▁▁▁▁▂▁

`n=56` · `latest=0 (post-cut)` · `x̄=0.2` · `UNPL=0.74` · `LNPL=0`

**Signals:** excursion 0→1→0 within run-29

#### releases_cut

**Latest:** 10 (today wave) · **Status:** insufficient_data

█

_(no XmR row yet — new metric, single observation)_

#### time_to_green_minutes

**Latest:** — · **Status:** insufficient_data

_(no sparkline — n=0; RE Exp RE-A instrumentation pending)_

#### release_sla_minutes

**Latest:** — · **Status:** insufficient_data

_(no sparkline — n=0; RE Exp RE-B instrumentation pending)_

_Note:_ **n=29 unmeasured releases in 36h** is the structural data gap that RE-A/RE-B address.

### improvement-coach — coaching

_Source: `wiki/metrics/improvement-coach/coaching/2026.csv` (2026-05-01)._

#### meetings_facilitated

**Latest:** 1 · **Status:** signals · run_above 17 from 2026-04-16

████████████████

`n=17` · `x̄=1` · `UNPL=1` · `LNPL=1`

**Signals:** **`run_above 17 from 2026-04-16`** = daily storyboard cadence held through full month of April + May day-1

#### agents_participating

**Latest:** 5 (synchronous) · **Status:** predictable

▁▁▁▁▁▁██▁▁█▁▁

`n=17` · `x̄=3.35` · `UNPL=8.01` · `LNPL=0`

**Signals:** recovery from W18-day3/4 solo-orchestrator state

_Note:_ first day with `agents_participating=5` synchronous in five sessions (last full sync was 2026-04-26 W17-day7).

#### experiments_active

**Latest:** 12 · **Status:** signals

_(no sparkline captured this snapshot)_

`n=17` · `x̄=4.47` · `UNPL=8.29` · `LNPL=0.65`

**Signals:** `point_above_unpl 3 from 2026-04-27` continues; 5 close-outs today bring active to 7+6 new = 13

#### obstacles_identified

**Latest:** 0 (today logged 3 new pending file) · **Status:** predictable

_(no sparkline captured this snapshot)_

`n=18` · `x̄=3.11` · `UNPL=8.27` · `LNPL=0`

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
