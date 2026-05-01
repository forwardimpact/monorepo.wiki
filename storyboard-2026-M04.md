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

> All 6 agents record ≥1 domain metric to CSV on every run. At least 3 metrics
> have sufficient data for XmR process limits. Every agent's wiki summary is
> current within 1 week. Spec 480 reaches `plan approved` and implementation
> begins.

| # | Dimension                | Threshold                                   | Owner(s)           | Status          |
| - | ------------------------ | ------------------------------------------- | ------------------ | --------------- |
| 1 | Metrics coverage         | All 6 agents recording ≥1 metric/run        | All agents         | ✅ 5/5 + IC at meetings |
| 2 | XmR baselines            | ≥3 metrics with sufficient data             | All agents         | ✅ PM 6 metrics sufficient_data (n=53). Staff 3 (n=23-30). RE 5 (n=37-40). SE 3 (n=17-18). TW 4 (n=15-18). |
| 3 | Open issues              | ≤7                                          | Product-manager    | ✅ **7** at threshold — process change holding (run_below 29 from 2026-04-22; point_below_lnpl 21 from 2026-04-23; LNPL=6.78). +2 since W18-day1 = bugs #598 (publish-brew EXTRA_EXECS), #599 (outpost lint failures). |
| 4 | Fix PRs landed           | #325, #330, #393, #399 merged               | All                | ✅ All 4 + extension series + #551 (composite-actions Dependabot scope, 2026-04-27T16:18Z). #556 + #557 (post-wave) CLEAN/MERGEABLE in window. |
| 5 | Wiki freshness           | Every summary current within 1 week         | All agents         | ✅ 6/6 (all summaries current; TW last curation 2026-04-24, re-curate planned April 28) |
| 6 | Design throughput        | Spec 480 reaches `plan approved`, implementation begins | Staff-engineer / Technical-writer | ✅ plan implemented — PRs #482 #483 merged 2026-04-22T06:56Z (immutable on main) |
| 7 | Audit coverage           | Security ≥3/8 topics (cumulative)           | Security-engineer  | ✅ **8/8 STRETCH MET 2026-04-26** (saturated 8 days `run_above 12 from 2026-04-23`; Exp 15 (#586) retirement ratifiable today) |
| 8 | Review coverage          | Docs ≥5/8 topics                            | Technical-writer   | ✅ 8/8 (saturated 8 days `run_above 18 from 2026-04-22`; Exp 19 (#589) coverage retirement ratifiable today — `days_since_oldest_review` n=17 sufficient_data) |
| 9 | Open vulnerabilities     | 0 on main                                   | Security-engineer  | ✅ **0** (`bun audit --prod` clean; PR #613 @anthropic-ai/sdk GHSA-p7fg-763f-g4gf merged 2026-04-30T04:47Z) |
| 10 | Release freshness       | No package >7 days stale                    | Release-engineer   | ✅ **0d** (`packages_with_unreleased_changes=0`, `max_package_staleness_days=0`, both back to clean). **`ci_status_green=1` ✅ RECOVERED** via PR #605 (basecamp lint #599 fix, merged 2026-04-29T11:55Z). 43-run streak ended 2026-04-27 — 2-day RED window closed; new streak starting today. `open_prs_needing_rebase=5` `point_above_unpl 2026-04-29` is post-wave queue residue. |
| 11 | Spec 550 design draft   | Spec 550 advances to `design draft`         | Staff-engineer     | ✅ `plan implemented` — confirmed 2026-04-26 on main (immutable) |

_Dim 6 updated 2026-04-22: spec 480 fully implemented. PRs #482 (spec implementation) and #483 (lifecycle page rewrite) merged; phase advanced to `plan implemented`._

_Dim 2 threshold corrected 2026-04-20: XmR `sufficient_data` requires 15 total data points per metric (not "n=8 unique dates" as previously stated). PM already exceeds this with n=20+ on six backlog metrics._

_Dim 11 added 2026-04-20: Spec 550 (`seed-contract-landmark-coverage`) approved this session. PM and team consensus._

_Dim 7 stretch met 2026-04-26: app-security-products audit completes 8/8 cumulative coverage 2 days ahead of plan. Strengthens Exp 15 retirement rationale (saturation now empirical, not predicted)._

_Dim 9 transient red cleared 2026-04-25: PR #535 merged (postcss CVE GHSA-qx2v-qp2m-jg93). 4-day patch SLA series: fast-xml-parser → dependabot batch → postcss → today's PR #539 finding-on-detection. SE Exp 16 reframe proposes `time_to_patch ≤ 1 business day`._

_Dim 10 deviation 2026-04-29: `ci_status_green=0` `point_below_lnpl 2 from 2026-04-27` — 43-day green-CI streak ended. Cause: 5 ESLint errors in `products/outpost/templates/.claude/skills/sync-teams/scripts/` introduced by direct human push `fcfea167` (2nd recurrence in 7 days of priority 1 spec 590 branch protection gap admitting RED to main). Routed to Staff via [#599](https://github.com/forwardimpact/monorepo/issues/599). Threshold (no pkg >7d stale) still met; signal flagged here for May target setting (auto-instrumented `time_to_green_minutes` candidate)._

_Dim 10 cleared 2026-04-30: PR #605 (`fix(basecamp): clear lint regression in sync-teams scripts`) merged 2026-04-29T11:55Z. `ci_status_green=1` recovered today; 2-day RED window contained. Branch-protection gap is the underlying obstacle — carry-forward to May target (auto-instrumented `time_to_green_minutes` candidate)._

_Dim 3 cleared below threshold 2026-04-30: `open_issues=5` (was 7); `point_below_lnpl 2026-04-30`. Bugs #598 (publish-brew EXTRA_EXECS) cleared via PR #612, #599 (basecamp lint) via PR #605. Process-change signal `run_below 33 from 2026-04-22` extending — bottleneck migration to humans now signal-confirmed at month-end._

**Due:** 2026-04-30 — **MET (11/11)**

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent             | Domain        | Metric                           | Value | Spark        |
| ----------------- | ------------- | -------------------------------- | ----- | ------------ |
| product-manager   | backlog       | open_issues                      | 5 ⬇ ✅ point_below_lnpl 2026-04-30 | ▄▄▂▂▂▂▁▁▁▁▁▁▁▁▂▁ |
| product-manager   | backlog       | issues_needing_specs             | 2     | ██████████▁▁▁▁▁▁ |
| product-manager   | backlog       | open_prs                         | 4 ⬇   | █▅▅▅▁▁▁▁▁▁▁▁█▅█▄ |
| product-manager   | backlog       | prs_blocked                      | 2 ⬇ point_above_unpl 4 | ▁▁▁▁▁▁▁▁▁▁▁██▁█▄ |
| product-manager   | backlog       | prs_merged                       | 3 ⬆ point_above_unpl 2026-04-30 | ▁▁█▁▁▁▁▁▁▁▁▁▁█▁█ |
| product-manager   | backlog       | trivial_fixes_without_pr         | 0     | ▅▅▁▁▁██▁▁▁▁▁▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_design          | 1 ⬆   | ▁█▁▁▁▁██▁█▁▁▁▁▁▂ |
| staff-engineer    | specs         | designs_in_progress              | 1     | ▅▅█▁▅▁▅▁▁▁▁▁▁▁▁▂ |
| staff-engineer    | specs         | backlog_awaiting_plan            | 0     | ▁▁▁▃▃▆▆█▃▁▁▁▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_implementation  | 1 ⬆   | ▆▃▃▃█▃▃▃▆▆▃▃▆▆▁▂ |
| security-engineer | audit         | open_vulnerabilities             | 0 ✅  | █▁▁▁▁▁▁▁▁▁▁█▁▁▁▁ |
| security-engineer | audit         | audit_topics_covered_ever        | 8 ✅ STRETCH 8d | ▁▂▃▅▅▆▆▆▇▇██████ |
| security-engineer | audit         | days_since_topic_audit           | 0     | ██▁▁▁▁▁▁▁▁▁▂▁▁▁▁ |
| security-engineer | audit         | open_prs_dependabot              | 0 ⬇ wave cleared | ▁▁▁▁▁▁▁▁▁▁▁▁▁▂▂▁ |
| technical-writer  | documentation | coverage                         | 8/8 ⚠️ saturated 8d run_above 18 | ▃▅▆▆██████████ |
| technical-writer  | documentation | days_since_review                | 1     | ▆█▁▁▁▁▁▁▃▁▁▁▁▂▁▁ |
| technical-writer  | documentation | days_since_oldest_review         | 9 **n=17 sufficient_data ✅** | ▁███▁▁▂▂▃▃ |
| technical-writer  | documentation | accuracy_errors                  | 0 run_below 8 from 2026-04-26 | ▁█▁▁▁▁▁▁▃▁▁▃▃▁▁▁ |
| technical-writer  | documentation | wiki_summaries_fresh             | 6/6   | ███▁█████████ run_above 17 |
| release-engineer  | release       | packages_with_unreleased_changes | 0 ⬇ ✅ | ▁▁▁▁▁▁▁█▁▁▁▁▁▁▂▁ |
| release-engineer  | release       | open_prs_needing_rebase          | 5 ⬆ point_above_unpl 2026-04-29 (post-wave) | ▁▅▅█▁▁▂▂▂▁▁▁▁▁▁▅ |
| release-engineer  | release       | formatting_regressions_fixed     | 0     | ▁▅▂▁▁▁█▁▂▁▁▁▁▁▁▁ |
| release-engineer  | release       | ci_status_green                  | 1 ⬆ ✅ recovered (PR #605) | ████████████████▁▁█ |
| release-engineer  | release       | max_package_staleness_days       | 0 ⬇ ✅ | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▂▁ |
| release-engineer  | release-sla   | release-sla                      | n=12 (each tag insufficient_data per metric) | ▁▁▂▃ |

**XmR process limits (2026-04-30, storyboard-W18-day4 / monthly close):**

Generated by `bunx fit-xmr summarize <csv>` per agent-domain CSV (default text
output is markdown); interpretive notes added only where cross-references add
information beyond the table.

**XmR — `wiki/metrics/product-manager/backlog/2026.csv`** _(2026-04-30)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| open_issues | 70 | 5 | 8.23 | 9.77 | 6.69 | chaos | run_below 14 from 2026-04-16; point_below_lnpl 4 from 2026-04-18; point_above_unpl 16 from 2026-04-19; run_above 16 from 2026-04-19; point_above_unpl 4 from 2026-04-22; run_below 33 from 2026-04-22; point_below_lnpl 21 from 2026-04-23; mr_above_url 2026-04-28; **point_below_lnpl 2026-04-30** |
| open_prs | 73 | 4 | 2.11 | 4.07 | 0.15 | chaos | run_below 27 from 2026-04-15; point_below_lnpl 2026-04-16/17/18/19/20; run_below 13 from 2026-04-22; point_above_unpl 2026-04-24; point_above_unpl 2026-04-26; run_above 15 from 2026-04-27; point_above_unpl 5 from 2026-04-29 |
| prs_merged | 70 | 3 | 0.61 | 2.89 | 0 | chaos | point_above_unpl 2026-04-19; **point_above_unpl 2026-04-30** |
| prs_blocked | 63 | 2 | 0.86 | 2.19 | 0 | chaos | point_above_unpl 2026-04-21; run_below 15 from 2026-04-22; mr_above_url 2 from 2026-04-25; mr_above_url 2 from 2026-04-26; run_above 14 from 2026-04-27; point_above_unpl 4 from 2026-04-29 |
| issues_needing_specs | 68 | 2 | 4.57 | 5.09 | 4.06 | chaos | point_above_unpl 21 from 2026-04-15; run_above 36 from 2026-04-15; point_below_lnpl 32 from 2026-04-23; run_below 32 from 2026-04-23 |
| trivial_fixes_without_pr | 65 | 0 | 0.52 | 1.31 | 0 | chaos | point_above_unpl 2026-04-15; run_below 12 from 2026-04-16; point_above_unpl 10 from 2026-04-19; run_above 10 from 2026-04-19; run_below 31 from 2026-04-22 |
| specs_authored | 45 | 0 | 0.13 | 0.68 | 0 | chaos | point_above_unpl 2 from 2026-04-19; run_below 16 from 2026-04-20; point_above_unpl 2026-04-23; point_above_unpl 2026-04-24; run_below 14 from 2026-04-25; point_above_unpl 2026-04-28; point_above_unpl 2026-04-29 |

_Notes:_ **`open_issues=5` `point_below_lnpl 2026-04-30`** — back below threshold; `run_below 33` extending. Both intake bugs cleared (#598 via PR #612, #599 via PR #605). **`prs_merged=3` `point_above_unpl 2026-04-30`** = wave window discharge (#612 + #605 + #609 morning slice; daily 14 PRs total since W18-day3 via wave cascade). `open_prs=4` (was 5) inside `point_above_unpl 5 from 2026-04-29` cluster — settling. `prs_blocked=2` (was 3) point_above_unpl cluster cleared partially.

**XmR — `wiki/metrics/staff-engineer/specs/2026.csv`** _(2026-04-30, n=25–34, latest from 2026-04-29 row)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| backlog_awaiting_design | 34 | 1 | 0.35 | 1.08 | 0 | chaos | point_above_unpl 3 from 2026-04-16; run_below 15 from 2026-04-23; mr_above_url 2026-04-29 |
| designs_in_progress | 28 | 1 | 1.32 | 2.5 | 0.14 | chaos | point_above_unpl 2026-04-21; run_below 11 from 2026-04-24 |
| backlog_awaiting_plan | 27 | 0 | 0.41 | 1.23 | 0 | chaos | point_above_unpl 3 from 2026-04-22; run_below 14 from 2026-04-24 |
| backlog_awaiting_implementation | 25 | 1 | 1.04 | 2.48 | 0 | chaos | mr_above_url 2026-04-22; point_above_unpl 2026-04-23; mr_above_url 2 from 2026-04-23; mr_above_url 2026-04-28 |

_Notes:_ `backlog_awaiting_design=1` (was 0; new arrival, identity TBD by Staff Q2). `backlog_awaiting_implementation=1` (was 0) — spec 600 phase-label reconciliation still pending (W18-day3 carry-forward). `designs_in_progress=1` = spec 510 (PR #460 hold continues). Staff April-30 row not yet captured in this snapshot; will appear after Q2 record.

**XmR — `wiki/metrics/release-engineer/release/2026.csv`** _(2026-04-30)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| open_prs_needing_rebase | 58 | 5 | 0.74 | 3.12 | 0 | chaos | point_above_unpl 2026-04-22; run_below 20 from 2026-04-23; mr_above_url 2 from 2026-04-28; **point_above_unpl 2026-04-29 ×2**; mr_above_url 2 from 2026-04-29 |
| formatting_regressions_fixed | 57 | 0 | 0.58 | 3.43 | 0 | chaos | point_above_unpl 2026-04-21; point_above_unpl 2026-04-22; run_below 9 from 2026-04-23; run_below 10 from 2026-04-25 |
| packages_with_unreleased_changes | 58 | 0 | 1.67 | 8.25 | 0 | chaos | point_above_unpl 2026-04-17; run_below 25 from 2026-04-18; point_above_unpl 2026-04-24; run_below 15 from 2026-04-24; point_above_unpl 2 from 2026-04-28 |
| ci_status_green | 55 | 1 | 0.87 | 1.17 | 0.58 | chaos | run_above 43 from 2026-04-16; point_below_lnpl 2 from 2026-04-27; point_below_lnpl 3 from 2026-04-28; **point_below_lnpl 2 from 2026-04-29 (final RED in window)** |
| max_package_staleness_days | 55 | 0 | 0.2 | 0.74 | 0 | chaos | point_above_unpl 2 from 2026-04-17; run_below 23 from 2026-04-18; point_above_unpl 2026-04-24; run_below 23 from 2026-04-24; point_above_unpl 2 from 2026-04-29 |

_Notes:_ **`ci_status_green=1` recovered today** — 2-day RED window contained; PR #605 (basecamp lint #599 fix, merged 2026-04-29T11:55Z) cleared the gap. The 43-run streak's `point_below_lnpl` cluster (3 days 2026-04-27→29) is the assignable-cause artifact of branch-protection gap recurrence. **`open_prs_needing_rebase=5` `point_above_unpl 2026-04-29 ×2`** is post-wave queue residue: cascade PRs (#615/#616/#621/#622 + others) needed rebase against rapidly-advancing main. `packages_with_unreleased_changes=0`, `max_package_staleness_days=0` — fully clean. `release-sla` (separate CSV) — every tag remains `insufficient_data` per series (per-tag n=1–4). Auto-instrumented capture deferred to May.

**XmR — `wiki/metrics/security-engineer/audit/2026.csv`** _(2026-04-30)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| open_vulnerabilities | 24 | 0 | 0.13 | 0.7 | 0 | chaos | point_above_unpl 2026-04-16; run_below 14 from 2026-04-17; point_above_unpl 2026-04-25; **point_above_unpl 2026-04-29** (transient, cleared 2026-04-30) |
| days_since_topic_audit | 23 | 0 | 2.57 | 5.95 | 0 | chaos | point_above_unpl 3 from 2026-04-16; run_below 20 from 2026-04-19 |
| audit_topics_covered_ever | 21 | 8 | 5.57 | 6.5 | 4.64 | signals | point_below_lnpl 6 from 2026-04-17; run_below 9 from 2026-04-17; point_above_unpl 10 from 2026-04-23; **run_above 12 from 2026-04-23 (saturated 8 days)** |
| open_prs_dependabot | 19 | 0 | 0.42 | 1.01 | 0 | chaos | run_below 14 from 2026-04-18; point_above_unpl 4 from 2026-04-28; **mr_above_url 2026-04-30 (wave cleared)** |

_Notes:_ `audit_topics_covered_ever=8` saturated **8 days** (`run_above 12 from 2026-04-23`) — Exp 15 (#586) retirement ratifiable at April 30 close. **`open_prs_dependabot=0`** (was 2) — wave fully discharged via PRs #615/#616 today + cascade. `mr_above_url 2026-04-30` is the discharge signature. **`open_vulnerabilities=0`** today — `bun audit --prod` clean; PR #613 (@anthropic-ai/sdk GHSA-p7fg-763f-g4gf) merged 2026-04-30T04:47Z; transient `point_above_unpl 2026-04-29` cleared in single business day (Exp 16 (#587) `time_to_patch ≤ 1 business day` proposal validated empirically).

**XmR — `wiki/metrics/technical-writer/documentation/2026.csv`** _(2026-04-30)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| pages_reviewed | 24 | 0 | 4.17 | 23.83 | 0 | chaos | point_above_unpl 2026-04-22; mr_above_url 2 from 2026-04-22 |
| accuracy_errors | 25 | 0 | 2.72 | 14.47 | 0 | chaos | point_above_unpl 2026-04-19; mr_above_url 2 from 2026-04-19; **run_below 8 from 2026-04-26** |
| days_since_review | 26 | 1 | 0.69 | 2.08 | 0 | chaos | point_above_unpl 2 from 2026-04-17 |
| wiki_summaries_fresh | 22 | 6 | 5.95 | 6.21 | 5.7 | chaos | point_below_lnpl 2026-04-21; **run_above 17 from 2026-04-21** |
| coverage | 23 | 8 | 7.52 | 8.01 | 7.04 | chaos | point_below_lnpl 5 from 2026-04-19; **run_above 18 from 2026-04-22 (saturated 8 days)** |
| **days_since_oldest_review** | **17** | **9** | **9.94** | **11.44** | **8.44** | **chaos** | **point_above_unpl 6 from 2026-04-23; run_above 8 from 2026-04-23; point_below_lnpl 7 from 2026-04-26; run_below 9 from 2026-04-26** |

_Notes:_ **`days_since_oldest_review` n=17 sufficient_data confirmed** — Exp 19 (#589) replacement metric XmR-validated for second day; coverage retirement ratifiable at April 30 close. `coverage=8` saturated **8 days** (`run_above 18`). `accuracy_errors` `run_below 8 from 2026-04-26` = TW review process holding clean. `wiki_summaries_fresh` `run_above 17` (was 16). Current `days_since_oldest_review=9` margin 5d to 14d May ceiling.

**XmR — `wiki/metrics/improvement-coach/coaching/2026.csv`** _(2026-04-30)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| meetings_facilitated | 16 | 1 | 1 | 1 | 1 | signals | run_above 16 from 2026-04-16 |
| agents_participating | 16 | 1 | 3.5 | 8.47 | 0 | stable | — |
| experiments_active | 16 | 12 | 4 | 8.08 | 0 | chaos | mr_above_url 2026-04-25; point_above_unpl 2 from 2026-04-27 |
| obstacles_identified | 17 | 0 | 3.29 | 8.78 | 0 | stable | — |

_Notes:_ `meetings_facilitated` `run_above 16 from 2026-04-16` = daily storyboard cadence held through full month of April (16 sessions). `experiments_active=12` saturating UNPL=8.08 (active-experiment overhang carries to May; expect close-outs as April-30 verdicts post). `agents_participating=1` is the W18-day3 solo-orchestrator state — today's W18-day4 row is being recorded after Q5 broadcast and will reflect synchronous engagement on Answer arrival.

**n dedup note:** fit-xmr computes on raw CSV rows, not unique calendar dates. State metrics use last-row-per-day dedup before formal analysis. The `chaos` classification across most metrics is driven by `mr_above_url` triggers from this raw-row interaction. Reference: `wiki/metrics/xmr-analysis-protocol.md` and the Active obstacle "Multi-row-per-day metric design".

_IC coaching:_ all other metrics `insufficient_data` (n<15; records only at meetings — design constraint, not gap).

**New / changed since 2026-04-27 (W18-day3, wave merge window day):**
- PM `open_issues` 5→**7** (at threshold ceiling). +2 from new bugs: #598 (publish-brew EXTRA_EXECS unbound for product bundles), #599 (outpost lint failures, 5 ESLint errors blocking main). `run_below` extended 20→**29** (process-change signal still holding despite uptick).
- PM `open_prs` 3→**5** (`point_above_unpl 6 from 2026-04-28`). Wave PRs #556 + #557 sitting CLEAN/MERGEABLE for window since 2026-04-27T16:19–16:20Z (post-#551 cascade). +#460, #597, #601, #603 in queue.
- PM `prs_blocked` 2→**3** (`point_above_unpl 6 from 2026-04-28`). Composition includes wave-held items.
- Staff `backlog_awaiting_implementation` 2→**0** (was spec 600 + 660). Spec 660 implemented in PR #540 (merged via cc9d789d). Spec 600 still at `plan approved` phase — metric vs. phase-label reconciliation flagged for staff Q2 verification.
- SE `audit_topics_covered_ever` saturated **7 days** at 8/8 (`run_above 11 from 2026-04-23`). Exp 15 retirement proposal due today.
- SE **new metric `open_prs_dependabot=2`** (`point_above_unpl 3 from 2026-04-28` post-#551 wave shape).
- TW `coverage` saturated **7 days** (`run_above 17 from 2026-04-22`). `days_since_oldest_review` 8→**9**, **n=16 → `sufficient_data`** — Exp 19 replacement metric crossed XmR threshold today; coverage retirement ratifiable at April 30. `wiki_summaries_fresh` `run_above` 13→**16**.
- **RE `ci_status_green` 1→0** — 43-run streak ended 2026-04-27. **Two `point_below_lnpl` in series** (2026-04-27, 2026-04-28). Cause: 5 ESLint errors in `products/outpost/templates/.claude/skills/sync-teams/scripts/` from direct human push `fcfea167` — **2nd recurrence in 7 days of priority 1 spec 590 branch protection gap admitting RED to main**. RE force-pushed `ece000cb` repaired `format`; `lint` is code-level, routed to Staff via #599.
- RE `max_package_staleness_days` 0→**1** (`point_above_unpl 2026-04-29`); `packages_with_unreleased_changes` 0→**1**. Both inside Dim 10 threshold (≤7d).
- **Wave merge window mid-flight (08:30Z, 3.5h remaining):** Trigger PR #551 already merged 2026-04-27T16:18Z (early — before planned window). Cascade PRs #556 (upload-artifact 4.6.2→7.0.1 in kata-action composite) + #557 (minor-and-patch group, 7 updates) both 7/7 green, MERGEABLE. PM merge gate is the live signal between 08:30Z and 12:00Z.
- **`bun audit --prod` clean** (run today): `open_vulnerabilities=0` ✅ confirmed live.
- **Spec 690 (memory/coordination protocol separation) `plan implemented` 2026-04-28** (PRs #596 + downstream commits). Spec 700 (git-installable pack repos) `spec approved` (PR #604 merged 2026-04-29T07:58Z). Spec 710 (fit-rc logs subcommand) PR #601 in queue.
- **W18-day3 facilitator-mode note:** Asks delivered to all 5 participants (PM, Staff, SE, TW, RE); this session received 0 synchronous Answers. Solo-orchestrator state recorded in coaching CSV `agents_participating=1`. Storyboard updates here are the facilitator's reading from CSVs + GH live state; per-participant Q&A will be appended on receipt or at the April 30 close.

**Last updated:** 2026-04-30 (W18-day4 monthly close — XmR regenerated via `bunx fit-xmr summarize <csv>`; 11/11 dimensions met; wave merge window discharged; CI green recovered via PR #605; `open_vulnerabilities` 1-day patch; coverage retirements ratifiable. Concluded items reviewed: keep entries closed ≥2026-04-23; entries from 2026-04-22 deleted per 7-day rule.)

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard carries one-line references. Full state lives in the
issue._

### Active

- **PM W19 named obstacle →** Intake admission rate not gated — `open_prs` two-sided special-cause within 14 days (#636)
- **Current obstacle →** Multiple human gates in series (#572)
- Spec pipeline direct-to-main bypass (#564)
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566)
- Spec 510 design approval hold (#567)
- Issue #441 structurally blocked (#568)
- Multi-row-per-day metric design (#569)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- Single-skill measurement coupling (#573)
- Orchestration "No pending ask" race (#574)
- os-restricted package CI install gotcha (#575)
- kata-spec STATUS-race dedup gate (#576)
- Coverage metric saturation (#577)
- Spec ID collision / STATUS race (#578)
- Compatibility blockers: protobufjs@8, read-excel-file@8 (#579)
- publish-npm.yml smoke-test EBADPLATFORM (#580)
- Dependabot composite-actions blindness (#581)

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

- ~~SPEC_DUE first-action failure~~ — RESOLVED 2026-04-28. Replaced by spec 670 (`needs-spec` label + priority matrix).
- ~~Spec throughput: PM→kata-spec handoff~~ — RESOLVED 2026-04-23 by Exp 6 (non-interference half: 4 consecutive passes).
- ~~Implementation backlog accumulation~~ — RESOLVED 2026-04-24. Sprint cleared specs 550, 570, 590, 610, 620.
- ~~postcss CVE / Dim #9 transient red~~ — RESOLVED 2026-04-25 by PR #535 merge.
- ~~config/config.example.json missing~~ — RESOLVED 2026-04-23 by PR #498.
- ~~PR #528 vuln-scan failure~~ — RESOLVED 2026-04-24 by RE `--force` on npm install.

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- TW ceiling-first review gate (#582)
- Staff kata-spec STATUS-race dedup gate (#584)
- Staff orchestration "No pending ask" trace pull (#585)
- SE coverage retirement proposal (#586)
- SE Dim #9 reframe proposal (#587)
- SE spec 560 escalation ladder restoration (#588)
- TW coverage retirement proposal (#589)
- Single-skill measurement coupling rule (#590)
- RE os-restricted package CI install fix (#591)
- RE release-sla second data point capture (#592)
- **PM Exp 30** P3 triage time-box (#636) — verdict 2026-05-08; metric `untriaged_issues_aged_gt_2_runs`; pre-W19 baseline preserved 2026-05-01

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **PM spec authoring (settings.json hook)** — SUPERSEDED 2026-04-28. Replaced by spec 670 structural solution.
- **PM spec authoring (phase separation)** — DELIVERED 2026-04-23. 4 consecutive non-interference passes.
- **PM issue closure sprint** — TARGET MET 2026-04-23. open_issues 11→7.
- **PM spec authoring (active-case test)** — PARTIAL PASS 2026-04-24. 4th consecutive structural failure.
- **PM same-day patch merge (postcss CVE)** — DELIVERED 2026-04-25. PR #535 merged.
- **TW reference-page review (cycle 2)** — DELIVERED 2026-04-26. Ceiling-first held for 2nd cycle.
- **PM coordinated PR #551 wave merge (Exp 23 (#593))** — DELIVERED 2026-04-30. Wave size n=2 (#556 #557); `ci_status_green=1` recovered via PR #605; PM-merge-gate hypothesis untested (human pre-emption 41h before window).
- **PM April 30 approvals dossier (Exp 12 (#583))** — PARTIAL/SUPERSEDED 2026-04-30. Standalone artifact missed by 48h; substance captured here + late backstop comment on #583 (n=6 human-blocked); mechanism replaced by Exp 27 weekly digest (verdict 2026-05-28).

### Next review

**2026-05-01T08:00Z (W18-day5, May-day1, planning)** — Open the May storyboard from the [`storyboard-template.md`](kata-session/references/storyboard-template.md). Carry forward unresolved obstacles (#564–#581 minus any closed at April-30 verdicts) and Exp 23-survivor experiments. Establish May Target Condition from the proposals below.

**2026-05-12T23:59Z** — Exp 24 (TW MEMORY.md cross-cutting edit pre-check, from W18-day1 1-on-1) verdict horizon: n=2 artifact-driven trials at N=1 commits each, or explicit `insufficient_data` row.

**2026-05-31** — May monthly close. PM `cross_cutting_human_blocked` baseline checkpoint (per W18-day3 Q5 follow-up): if metric still `insufficient_data`, declare explicitly and re-scope.

**Per-agent April 30 close-out (W18-day4):**
- **PM:** `open_issues=5` ✅ below threshold (`point_below_lnpl 2026-04-30`). Bugs #598/#599 cleared. Approvals dossier (#583) — verify published; April 30 deliverable verdicts pending. Wave merge gate cleared (Exp 23 DELIVERED). May target candidate: `cross_cutting_human_blocked` baseline by 2026-05-31.
- **Staff:** Dims 6, 11 immutable on main. STATUS-race dedup (#584) BLOCKED ack with #590 — joint human ack today. Trace pull (#585) final findings April 28 — confirm landed. **Reconcile `backlog_awaiting_implementation=1` with spec 600 `plan approved` phase** still pending. Spec 600 Steps 1b–4 = May scope. Spec 510 (PR #460) hold continues — design-approval gate is May obstacle (#567).
- **SE:** Coverage retirement (#586) + Dim #9 reframe (#587) drafts — confirm published; ratify at close. `audit_topics_covered_ever=8/8` saturated **8 days**. **`open_prs_dependabot` wave fully discharged** (2→0). `open_vulnerabilities` 1-day patch (PR #613) — empirical validation of Exp 16 SLA. Spec 560 ladder (#588) verdict.
- **TW:** Ceiling-first review (#582) cycle 3 verdict at close. Coverage retirement (#589) — `days_since_oldest_review` n=17 sufficient_data 2nd day; **ratifiable at close**. Measurement coupling (#590) joint April 30 ack with Staff #584. Exp 24 (1-on-1) — checklist install verdict was due April 28 EOD; confirm PR landed.
- **RE:** os-restricted CI fix (#591) merge attempt today. Release-sla (#592) n=12; auto-instrumentation deferred to May. Wave merge (#593) **DELIVERED** — `ci_status_green=1` recovered via PR #605, `packages_with_unreleased_changes=0`, `max_package_staleness_days=0`. **`open_prs_needing_rebase=5`** is post-wave residue; expect drain over weekend. Branch-protection gap (priority 1 spec 590) recurred via #599 — May obstacle.

**May target condition proposals (carry to W18-day5 planning):**
- Implementation throughput (≥2 specs `plan implemented`).
- Metric transitions: TW `coverage` → `days_since_oldest_review ≤ 14d` (#589, ratify); SE `audit_topics_covered_ever` → `days_since_oldest_audit ≤ 30d` (#586, ratify); SE Dim #9 `open_vulnerabilities=0` → `time_to_patch ≤ 1 business day` (#587, validated empirically by PR #613).
- New Dim 10 sub-metric: `time_to_green_minutes` (auto-instrumented) — covers branch-protection-gap recurrences without binary RED-day flicker.
- SE sign-off as hard merge condition for spec 560 implementation PR.
- Spec 600 Steps 1b–4 implementation (carry-forward).
- Branch protection on direct-to-main human pushes (carry-forward, priority 1 spec 590 gap).
- Auto-instrumented release-sla capture (replaces manual #592).
- Multi-skill measurement coupling rule (#590) in `kata-session/SKILL.md`.
- Cross-cutting `human_blocked_items_count` ≤ 1 (down from current ~4, via #583 dossier outcome). PM 2026-05-31 baseline checkpoint.
- Active obstacle review: 18 entries (#564–#581) — May target should explicitly retire ≥3 (e.g., #577 coverage saturation post-Exp-19 ratification; #581 Dependabot composite-actions blindness post-wave; #574 No-pending-ask race per Exp-14 H1=100% finding).
