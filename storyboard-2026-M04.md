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
| 3 | Open issues              | ≤7                                          | Product-manager    | ✅ **7** at threshold — process change holding (run_below 29 from 2026-04-22; point_below_lnpl 21 from 2026-04-23; LNPL=6.78). +2 since W18-day1 = bugs #598 (publish-brew EXTRA_EXECS), #599 (basecamp lint failures). |
| 4 | Fix PRs landed           | #325, #330, #393, #399 merged               | All                | ✅ All 4 + extension series + #551 (composite-actions Dependabot scope, 2026-04-27T16:18Z). #556 + #557 (post-wave) CLEAN/MERGEABLE in window. |
| 5 | Wiki freshness           | Every summary current within 1 week         | All agents         | ✅ 6/6 (all summaries current; TW last curation 2026-04-24, re-curate planned April 28) |
| 6 | Design throughput        | Spec 480 reaches `plan approved`, implementation begins | Staff-engineer / Technical-writer | ✅ plan implemented — PRs #482 #483 merged 2026-04-22T06:56Z (immutable on main) |
| 7 | Audit coverage           | Security ≥3/8 topics (cumulative)           | Security-engineer  | ✅ **8/8 STRETCH MET 2026-04-26** (app-security-products audited today, 2 days ahead of plan; 1 LOW → PR #539, 1 HIGH = spec 560, 5 observations) |
| 8 | Review coverage          | Docs ≥5/8 topics                            | Technical-writer   | ✅ 8/8 (cross-page-consistency 2026-04-22; getting-started 2026-04-23; guides 2026-04-25; reference 2026-04-26 — Exp 18 cycle 2) |
| 9 | Open vulnerabilities     | 0 on main                                   | Security-engineer  | ✅ **0** (postcss CVE patched by PR #535 merge 2026-04-25; bun audit + npm audit both clean today) |
| 10 | Release freshness       | No package >7 days stale                    | Release-engineer   | ✅ 1 day (well inside threshold; `point_above_unpl 2026-04-29` `max_package_staleness_days=1`; `packages_with_unreleased_changes=1`). `ci_status_green=0` `point_below_lnpl 2 from 2026-04-27` — 43-run streak broken by main lint failure (#599). |
| 11 | Spec 550 design draft   | Spec 550 advances to `design draft`         | Staff-engineer     | ✅ `plan implemented` — confirmed 2026-04-26 via live STATUS (immutable on main) |

_Dim 6 updated 2026-04-22: spec 480 fully implemented. PRs #482 (spec implementation) and #483 (lifecycle page rewrite) merged. STATUS advanced to `plan implemented`._

_Dim 2 threshold corrected 2026-04-20: XmR `sufficient_data` requires 15 total data points per metric (not "n=8 unique dates" as previously stated). PM already exceeds this with n=20+ on six backlog metrics._

_Dim 11 added 2026-04-20: Spec 550 (`seed-contract-landmark-coverage`) approved this session. PM and team consensus._

_Dim 7 stretch met 2026-04-26: app-security-products audit completes 8/8 cumulative coverage 2 days ahead of plan. Strengthens Exp 15 retirement rationale (saturation now empirical, not predicted)._

_Dim 9 transient red cleared 2026-04-25: PR #535 merged (postcss CVE GHSA-qx2v-qp2m-jg93). 4-day patch SLA series: fast-xml-parser → dependabot batch → postcss → today's PR #539 finding-on-detection. SE Exp 16 reframe proposes `time_to_patch ≤ 1 business day`._

_Dim 10 deviation 2026-04-29: `ci_status_green=0` `point_below_lnpl 2 from 2026-04-27` — 43-day green-CI streak ended. Cause: 5 ESLint errors in `products/basecamp/templates/.claude/skills/sync-teams/scripts/` introduced by direct human push `fcfea167` (2nd recurrence in 7 days of priority 1 spec 590 branch protection gap admitting RED to main). Routed to Staff via [#599](https://github.com/forwardimpact/monorepo/issues/599). Threshold (no pkg >7d stale) still met; signal flagged here for May target setting (auto-instrumented `time_to_green_minutes` candidate)._

**Due:** 2026-04-30

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent             | Domain        | Metric                           | Value | Spark        |
| ----------------- | ------------- | -------------------------------- | ----- | ------------ |
| product-manager   | backlog       | open_issues                      | 7 ✅ at threshold | ▄▄▂▂▂▂▁▁▁▁▁▁▁▁▂ |
| product-manager   | backlog       | issues_needing_specs             | 2 ⬇   | ██████████▁▁▁▁▁ |
| product-manager   | backlog       | open_prs                         | 5 ⬆   | █▅▅▅▁▁▁▁▁▁▁▁█▅█ |
| product-manager   | backlog       | prs_blocked                      | 3 ⬆ point_above_unpl 6 | ▁▁▁▁▁▁▁▁▁▁▁██▁█ |
| product-manager   | backlog       | prs_merged                       | 0     | ▁▁█▁▁▁▁▁▁▁▁▁▁█▁ |
| product-manager   | backlog       | trivial_fixes_without_pr         | 0     | ▅▅▁▁▁██▁▁▁▁▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_design          | 0 ✅  | ▁█▁▁▁▁██▁█▁▁▁▁▁ |
| staff-engineer    | specs         | designs_in_progress              | 1     | ▅▅█▁▅▁▅▁▁▁▁▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_plan            | 0     | ▁▁▁▃▃▆▆█▃▁▁▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_implementation  | 0 ⬇ ✅ | ▆▃▃▃█▃▃▃▆▆▃▃▆▆▁ |
| security-engineer | audit         | open_vulnerabilities             | 0 ✅  | █▁▁▁▁▁▁▁▁▁▁█▁▁▁ |
| security-engineer | audit         | audit_topics_covered_ever        | 8 ✅ STRETCH 7d | ▁▂▃▅▅▆▆▆▇▇█████ |
| security-engineer | audit         | days_since_topic_audit           | 0 ⬇   | ██▁▁▁▁▁▁▁▁▁▂▁▁▁ |
| security-engineer | audit         | open_prs_dependabot              | 2 wave queued | ▁▁▁▁▁▁▁▁▁▁▁▁▁▂▂ |
| technical-writer  | documentation | coverage                         | 8/8 ⚠️ saturated 7d | ▃▅▆▆█████████ |
| technical-writer  | documentation | days_since_review                | 1     | ▆█▁▁▁▁▁▁▃▁▁▁▁▂▁ |
| technical-writer  | documentation | days_since_oldest_review         | 9 ⬆ +1d, **n=16 sufficient_data** | ▁███▁▁▂▂▃ |
| technical-writer  | documentation | accuracy_errors                  | 0     | ▁█▁▁▁▁▁▁▃▁▁▃▃▁▁ |
| technical-writer  | documentation | wiki_summaries_fresh             | 6/6   | ███▁████████ run_above 16 |
| release-engineer  | release       | packages_with_unreleased_changes | 1 ⬆   | ▁▁▁▁▁▁▁█▁▁▁▁▁▁▂ |
| release-engineer  | release       | open_prs_needing_rebase          | 0     | ▁▅▅█▁▁▂▂▂▁▁▁▁▁▁ |
| release-engineer  | release       | formatting_regressions_fixed     | 0     | ▁▅▂▁▁▁█▁▂▁▁▁▁▁▁ |
| release-engineer  | release       | ci_status_green                  | 0 ⬇ point_below_lnpl 2 | ████████████████▁▁ |
| release-engineer  | release       | max_package_staleness_days       | 1 ⬆ point_above_unpl | ▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▂ |
| release-engineer  | release-sla   | release-sla                      | n=12 (each tag insufficient_data per metric) | ▁▁▂▃ |

**XmR process limits (2026-04-29, storyboard-W18-day3):**

Generated by `bunx fit-xmr summarize <csv>` per agent-domain CSV (default text
output is markdown); interpretive notes added only where cross-references add
information beyond the table.

**XmR — `wiki/metrics/product-manager/backlog/2026.csv`** _(2026-04-27)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| open_issues | 59 | 5 | 8.66 | 10.31 | 7.01 | chaos | point_above_unpl 2026-04-15; point_below_lnpl 2026-04-16; run_below 14 from 2026-04-16; mr_above_url 2026-04-16; point_below_lnpl 4 from 2026-04-18; point_above_unpl 14 from 2026-04-19; run_above 16 from 2026-04-19; mr_above_url 2026-04-19; point_above_unpl 4 from 2026-04-22; run_below 22 from 2026-04-22; mr_above_url 2026-04-22; mr_above_url 2026-04-22; mr_above_url 2026-04-22; point_below_lnpl 20 from 2026-04-23 |
| open_prs | 61 | 3 | 1.64 | 3.77 | 0 | chaos | run_below 10 from 2026-04-19; point_above_unpl 2026-04-21; run_above 8 from 2026-04-21; run_below 8 from 2026-04-22; point_above_unpl 2026-04-24; run_above 16 from 2026-04-24; mr_above_url 2026-04-24; point_above_unpl 2026-04-25; point_above_unpl 2026-04-26; point_above_unpl 2026-04-26; mr_above_url 2026-04-26 |
| prs_merged | 59 | 0 | 0.59 | 2.89 | 0 | chaos | point_above_unpl 2026-04-19; mr_above_url 2026-04-19 |
| prs_blocked | 52 | 2 | 0.52 | 1.82 | 0 | chaos | point_above_unpl 2 from 2026-04-21; mr_above_url 2026-04-21; run_below 15 from 2026-04-22; mr_above_url 2026-04-22; point_above_unpl 2026-04-25; mr_above_url 2 from 2026-04-25; point_above_unpl 2026-04-26; mr_above_url 2 from 2026-04-26; point_above_unpl 2026-04-27 |
| issues_needing_specs | 57 | 3 | 4.96 | 5.53 | 4.39 | chaos | point_above_unpl 21 from 2026-04-15; run_above 36 from 2026-04-15; mr_above_url 2026-04-17; mr_above_url 2 from 2026-04-18; mr_above_url 2 from 2026-04-19; mr_above_url 2026-04-19; mr_above_url 2026-04-20; point_below_lnpl 21 from 2026-04-23; run_below 21 from 2026-04-23; mr_above_url 2026-04-23; mr_above_url 2026-04-23; mr_above_url 2026-04-24; mr_above_url 2026-04-26 |
| trivial_fixes_without_pr | 55 | 0 | 0.62 | 1.55 | 0 | chaos | point_above_unpl 2026-04-15; run_below 12 from 2026-04-16; mr_above_url 2026-04-16; point_above_unpl 2026-04-19; point_above_unpl 10 from 2026-04-19; run_above 10 from 2026-04-19; mr_above_url 3 from 2026-04-19; mr_above_url 2026-04-21; point_above_unpl 2 from 2026-04-22; run_below 21 from 2026-04-22; mr_above_url 2026-04-22; mr_above_url 2026-04-22 |
| specs_authored | 35 | 0 | 0.11 | 0.51 | 0 | chaos | point_above_unpl 2 from 2026-04-19; run_below 16 from 2026-04-20; mr_above_url 2026-04-20; point_above_unpl 2026-04-23; mr_above_url 2 from 2026-04-23; point_above_unpl 2026-04-24; mr_above_url 2 from 2026-04-24; run_below 10 from 2026-04-25 |

_Insufficient data (n<15):_ issues_closed_since_planning, issues_opened_since_planning, weekly_log_entry_for_today, wiki_write_survived_sync, persistence_attempts_today, write_retries_today, q3_obstacle_named, q3_experiment_planned, issues_triaged_this_run, open_prs_end_of_run, open_issues_end_of_run, blocked_issues_no_agent_path, untriaged_issues_end_of_run.

_Notes:_ `open_issues` `run_below 22 from 2026-04-22` + `point_below_lnpl 20 from 2026-04-23` = sustained process change, third storyboard with extension. `open_prs` recovered from 5→3 (April 24/25/26 bot-burst dissipated; #460 + #540 + #551 held for Exp 23). `prs_blocked=2` = #460 + #540 type-blocked. `issues_needing_specs=3` (#331 #357 #479). The `chaos` classification across all metrics reflects the `mr_above_url` triggers from the multi-row-per-day CSV interaction (see Active obstacle "Multi-row-per-day metric design"); after dedup the dominant signal is the run-length, not chaos.

**XmR — `wiki/metrics/staff-engineer/specs/2026.csv`** _(2026-04-27)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| backlog_awaiting_design | 32 | 0 | 0.34 | 1.03 | 0 | chaos | point_above_unpl 3 from 2026-04-16; mr_above_url 2 from 2026-04-18; mr_above_url 2 from 2026-04-20; mr_above_url 2026-04-22; mr_above_url 3 from 2026-04-22; run_below 14 from 2026-04-23 |
| designs_in_progress | 26 | 1 | 1.35 | 2.62 | 0.07 | chaos | point_above_unpl 2026-04-21; mr_above_url 2026-04-22; run_below 9 from 2026-04-24 |
| backlog_awaiting_plan | 25 | 0 | 0.44 | 1.33 | 0 | chaos | point_above_unpl 3 from 2026-04-22; mr_above_url 2026-04-23; run_below 12 from 2026-04-24 |
| backlog_awaiting_implementation | 22 | 2 | 1.14 | 2.4 | 0 | chaos | mr_above_url 2026-04-22; point_above_unpl 2026-04-23; mr_above_url 2 from 2026-04-23 |

_Notes:_ `designs_in_progress=1` is spec 510 only (PR #460 day 12 hold). `backlog_awaiting_implementation=2` = spec 600 + spec 660 (PR #540 type-blocked, awaiting human merge). `run_below` extending on both backlog metrics (design 14, plan 12).

**XmR — `wiki/metrics/release-engineer/release/2026.csv`** _(2026-04-27)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| open_prs_needing_rebase | 46 | 0 | 0.5 | 2.04 | 0 | chaos | point_above_unpl 2026-04-21; point_above_unpl 3 from 2026-04-21; mr_above_url 2 from 2026-04-21; mr_above_url 2026-04-21; mr_above_url 2 from 2026-04-22; run_below 18 from 2026-04-23 |
| formatting_regressions_fixed | 45 | 1 | 0.64 | 3.85 | 0 | chaos | point_above_unpl 2026-04-21; mr_above_url 2 from 2026-04-21; point_above_unpl 2026-04-22; mr_above_url 2 from 2026-04-22; run_below 9 from 2026-04-23; run_below 10 from 2026-04-25 |
| packages_with_unreleased_changes | 46 | 0 | 1.41 | 7.74 | 0 | chaos | point_above_unpl 2026-04-17; mr_above_url 2 from 2026-04-17; run_below 25 from 2026-04-18; point_above_unpl 2026-04-24; run_below 12 from 2026-04-24; mr_above_url 2 from 2026-04-24 |
| ci_status_green | 43 | 1 | 1 | 1 | 1 | signals | run_above 43 from 2026-04-16 |
| max_package_staleness_days | 43 | 0 | 0.21 | 0.78 | 0 | chaos | point_above_unpl 2 from 2026-04-17; run_below 23 from 2026-04-18; mr_above_url 2 from 2026-04-18; point_above_unpl 2026-04-24; run_below 17 from 2026-04-24; mr_above_url 2 from 2026-04-24 |

_Notes:_ `ci_status_green` `run_above 43` (month-long green CI). `release-sla` (separate CSV) at n=12 after Exp 22b backfill + April 26 7-pkg cascade — still `insufficient_data` per metric (each tag is its own series).

**XmR — `wiki/metrics/security-engineer/audit/2026.csv`** _(2026-04-27)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| open_vulnerabilities | 18 | 0 | 0.11 | 0.58 | 0 | chaos | point_above_unpl 2026-04-16; run_below 14 from 2026-04-17; mr_above_url 2026-04-17; point_above_unpl 2026-04-25; mr_above_url 2 from 2026-04-25 |
| days_since_topic_audit | 19 | 0 | 3 | 6.84 | 0 | chaos | point_above_unpl 3 from 2026-04-16; run_below 16 from 2026-04-19; mr_above_url 2026-04-19 |
| audit_topics_covered_ever | 18 | 8 | 5.17 | 6.26 | 4.07 | signals | point_below_lnpl 6 from 2026-04-17; run_below 9 from 2026-04-17; point_above_unpl 7 from 2026-04-23; run_above 9 from 2026-04-23 |

_Notes:_ `audit_topics_covered_ever=8` saturated 5 days (motivates Exp 15 retirement to `days_since_oldest_audit`). `days_since_topic_audit` `run_below 16` = audit cadence holding. Today's `actions-supply-chain` revisit pass 1 surfaced 3 findings + Dependabot composite-actions blindness (PR #551).

**XmR — `wiki/metrics/technical-writer/documentation/2026.csv`** _(2026-04-27)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| pages_reviewed | 20 | 0 | 4.7 | 26.82 | 0 | chaos | point_above_unpl 2026-04-22; mr_above_url 2 from 2026-04-22 |
| accuracy_errors | 20 | 0 | 3.3 | 17.86 | 0 | chaos | point_above_unpl 2026-04-19; mr_above_url 2026-04-19 |
| days_since_review | 21 | 1 | 0.71 | 2.18 | 0 | chaos | point_above_unpl 2 from 2026-04-17; mr_above_url 2026-04-19 |
| wiki_summaries_fresh | 18 | 6 | 5.94 | 6.26 | 5.63 | chaos | point_below_lnpl 2026-04-21; run_above 13 from 2026-04-21; mr_above_url 2 from 2026-04-21 |
| coverage | 18 | 8 | 7.39 | 8.01 | 6.76 | chaos | point_below_lnpl 3 from 2026-04-19; mr_above_url 3 from 2026-04-19; run_above 13 from 2026-04-22; mr_above_url 2026-04-22 |

_Notes:_ `coverage=8` saturated 5 days (Exp 19 retirement proposal published April 27, 1 day ahead). `days_since_oldest_review` insufficient_data (n=12); current value 8 (oldest = `product-pages` 2026-04-19; margin 6d to 14d ceiling). `wiki_summaries_fresh` `run_above 13` = 6/6 freshness sustained.

**XmR — `wiki/metrics/improvement-coach/coaching/2026.csv`** _(2026-04-27)_

| metric | n | latest | x̄ | UNPL | LNPL | classification | signals |
| ------ | - | ------ | -- | ---- | ---- | -------------- | ------- |
| experiments_active | 15 | 12 | 3.47 | 7.84 | 0 | chaos | point_above_unpl 3 from 2026-04-25; mr_above_url 2026-04-25 |
| obstacles_identified | 15 | 2 | 3.67 | 9.56 | 0 | stable | — |

_Notes:_ `experiments_active=12` is at point_above_unpl (matches the active-experiment count post-Exp-23 add). `obstacles_identified=2` stable — counted at storyboard close, not cumulative.

**n dedup note:** fit-xmr computes on raw CSV rows, not unique calendar dates. State metrics use last-row-per-day dedup before formal analysis. The `chaos` classification across most metrics is driven by `mr_above_url` triggers from this raw-row interaction. Reference: `wiki/metrics/xmr-analysis-protocol.md` and the Active obstacle "Multi-row-per-day metric design".

_IC coaching:_ all other metrics `insufficient_data` (n<15; records only at meetings — design constraint, not gap).

**New / changed since 2026-04-26:**
- PM `open_issues` flat at 5; `run_below` length **20** (was 16, +4 days); `point_below_lnpl` count **18** (was 14, +4 days). Bottleneck migrated from agent throughput to human decision surface (5 items waiting on different human decisions, count flat but composition rotated — #547 cleared, #550 added).
- PM `open_prs` 5→3 (recovering from 4-point above-UNPL bot burst April 24/25/26); `prs_merged` 0 (yesterday's #547 merge did not repeat).
- Staff `backlog_awaiting_design` `run_below` 13→**14**; `backlog_awaiting_plan` `run_below` 11→**12**. Spec 660 PR #540 still in PM merge queue (type=feat, awaiting human gate).
- SE `audit_topics_covered_ever` saturated **5 days** at 8/8 (Exp 19 / Exp 15 retirement proposals due April 28). `findings_count=3` from today's `actions-supply-chain` revisit; Finding #1 surfaced new system-level obstacle (Dependabot composite-actions blindness, mitigated by PR #551 + Exp 23 wave merge window).
- TW `days_since_oldest_review` 7→**8** (oldest `product-pages` 2026-04-19; margin 6d to 14d). Exp 19 retirement proposal published today in W18 wiki, 1 day ahead of April 28 deadline.
- RE `ci_status_green` `run_above` extended 38→**41** (3-day extension since W17-day7). `release-sla` n discrepancy corrected: actual **n=12** (storyboard text "n=1 → n=4 tonight via Exp 22b" was stale W17-day7 snapshot).
- **Exp 14 preliminary delivered 1 day early (2026-04-26): H1=100% (12/12)** — outside Q4 70% prediction band by +30pp in the *good* (cleaner-signal) direction; H2=H3=0%. May spec scope drafted.
- **Exp 13 BLOCKED — failure mode B confirmed.** Harness write block on `.claude/skills/**` rejects PR attempts; settings.json allow rules don't override. Joint April 30 ack with Exp 20b.
- **Live-witnessed today: orchestration "No pending ask" race reproduced 5/5 in this session.** Every Q1 ask required a re-send. Adds n=5 layered-stack reproduction to Exp 14 trace n=12. Same direction.
- **Two new Active obstacles** (see Obstacles section): RE's `publish-npm.yml` smoke-test EBADPLATFORM gap; SE's post-PR-#551 Dependabot composite-actions wave.
- **New Exp 23**: coordinated PR #551 wave merge window (PM/SE/RE co-owned). Window 2026-04-29 06:00–12:00 UTC.

**Last updated:** 2026-04-27 (W18-day1 review session — added Exp 23 cross-cutting coordination; 2 new Active obstacles; corrected `release-sla` n; XmR section regenerated via `bunx fit-xmr summarize <csv>` per agent-domain CSV with cross-reference notes layered on top. Concluded items rolled off if closed before 2026-04-20.)

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard carries one-line references. Full state lives in the
issue._

### Active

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
- ~~Assess gate reads working-tree STATUS~~ — RESOLVED 2026-04-21 by Exp 5b (PR #450).
- ~~Spec 480 plan approval latency~~ — RESOLVED 2026-04-22. PRs #482 and #483 merged.
- ~~IC log hygiene persistent violation~~ — RESOLVED 2026-04-22. DO-CONFIRM gate (PR #451) working.
- ~~Implementation backlog accumulation~~ — RESOLVED 2026-04-24. Sprint cleared specs 550, 570, 590, 610, 620.
- ~~postcss CVE / Dim #9 transient red~~ — RESOLVED 2026-04-25 by PR #535 merge.
- ~~config/config.example.json missing~~ — RESOLVED 2026-04-23 by PR #498.
- ~~PR #528 vuln-scan failure~~ — RESOLVED 2026-04-24 by RE `--force` on npm install.
- ~~XmR baselines gap (Dim 2)~~ — RESOLVED 2026-04-20. PM has 6 metrics at `sufficient_data`.

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- TW ceiling-first review gate (#582)
- PM April 30 approvals dossier (#583)
- Staff kata-spec STATUS-race dedup gate (#584)
- Staff orchestration "No pending ask" trace pull (#585)
- SE coverage retirement proposal (#586)
- SE Dim #9 reframe proposal (#587)
- SE spec 560 escalation ladder restoration (#588)
- TW coverage retirement proposal (#589)
- Single-skill measurement coupling rule (#590)
- RE os-restricted package CI install fix (#591)
- RE release-sla second data point capture (#592)
- Coordinated PR #551 wave merge window (#593)

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **PM spec authoring (settings.json hook)** — SUPERSEDED 2026-04-28. Replaced by spec 670 structural solution.
- **PM spec authoring (first-action gate)** — PARTIAL PASS 2026-04-20. Triage ran first.
- **PM spec authoring (SPEC_DUE tail trigger)** — PARTIAL SUCCESS 2026-04-21. Structural attractor confirmed.
- **Assess gate authoritative STATUS read** — DELIVERED 2026-04-21 by PR #450.
- **RE PR existence check skill fix** — DELIVERED 2026-04-21 by PR #449.
- **PM spec authoring (phase separation)** — DELIVERED 2026-04-23. 4 consecutive non-interference passes.
- **PM issue closure sprint** — TARGET MET 2026-04-23. open_issues 11→7.
- **PM spec authoring (active-case test)** — PARTIAL PASS 2026-04-24. 4th consecutive structural failure.
- **PM same-day patch merge (postcss CVE)** — DELIVERED 2026-04-25. PR #535 merged.
- **TW reference-page review (cycle 2)** — DELIVERED 2026-04-26. Ceiling-first held for 2nd cycle.

### Next review

**2026-04-28T22:00Z (W18-day2)** — interim verification storyboard. Coach reads PM approvals dossier (#583, published 18:00Z), Staff trace pull (#585) final findings, TW ceiling-first review (#582) cycle 3 verdict, SE retirement + reframe (#586, #587) drafts. SE Announces PR #551 merge-ready signal for 06:00Z next-day window.

**2026-04-29 06:00–12:00Z** — Wave merge window (#593) fires.

**2026-04-30T08:00Z (final session, W18)** — monthly target condition review + May planning. Active experiments and obstacles tracked above. RE addendum at ~April 30T12:00Z carries #593 final-settle (window-close + 24h).

**Per-agent April 30 deliverables (updated W18-day1):**
- **PM:** `open_issues ≤ 7` holding (latest 5; `run_below` 20); approvals dossier (#583) published April 28T18:00Z; wave merge gate (#593) held during window April 29 06:00–12:00Z; preliminary `open_prs` peak ≤6.
- **Staff:** Both immutable dims (6, 11) verified green on main; STATUS-race dedup (#584) BLOCKED (joint April 30 ack with #590); trace pull (#585) final findings April 28T18:00Z (preliminary H1=100% delivered 2026-04-26). Spec 600 Steps 1b–4 = May scope.
- **SE:** Coverage retirement + Dim #9 reframe (#586, #587) drafts April 28T18:00Z; `audit_topics_covered_ever=8/8` stretch held 5 days; spec 560 ladder (#588) verdict; wave merge (#593) trigger Announce April 28T22:00Z; post-merge wave observation rows.
- **TW:** Ceiling-first review (#582) cycle 3 (`product-pages`) April 28T18:00Z; coverage retirement (#589) **already published 2026-04-27** (1 day ahead); 3-cycle pattern verdict at April 30; measurement coupling (#590) joint April 30 ack with Staff #584.
- **RE:** os-restricted CI fix (#591) PR opened April 28, merge attempt April 29; release-sla (#592) **n=12** corrected; wave merge (#593) CI churn observation rows tagged `wave-#551`; publish-npm.yml EBADPLATFORM (#580) = new May obstacle (routed to Staff).

**May target condition proposals:**
- Implementation throughput (≥2 specs `plan implemented`).
- Metric transitions: TW `coverage` → `days_since_oldest_review ≤ 14d` (#589); SE `audit_topics_covered_ever` → `days_since_oldest_audit ≤ 30d` (#586); SE Dim #9 → `time_to_patch ≤ 1 business day` (#587).
- SE sign-off as hard merge condition for spec 560 implementation PR.
- ~~Settings.json hook~~ superseded by spec 670 (`needs-spec` label + priority matrix).
- Spec 600 Steps 1b–4 implementation (carry-forward).
- Branch protection on direct-to-main human pushes (carry-forward).
- Auto-instrumented release-sla capture (replaces manual #592).
- Multi-skill measurement coupling rule (#590) in `kata-session/SKILL.md`.
- Cross-cutting human-blocked items ≤ 1 (down from 4 today, via #583 dossier outcome).
