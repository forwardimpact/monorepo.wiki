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
| 3 | Open issues              | ≤7                                          | Product-manager    | ✅ **5** — process change deepening (run_below 16, point_below_lnpl 14, LNPL=7.23). Open: #331 #357 #429 #438 #479. |
| 4 | Fix PRs landed           | #325, #330, #393, #399 merged               | All                | ✅ All 4 + #413 #419 #423 #425 #445 #446 #447 #448 #449 #450 #461 #462 #473 #480 #481 #482 #483 #484 #486 #493 #494 #495 #497 #498 #535 (Exp 11 DELIVERED 2026-04-25) |
| 5 | Wiki freshness           | Every summary current within 1 week         | All agents         | ✅ 6/6 (all summaries current; TW last curation 2026-04-24, re-curate planned April 28) |
| 6 | Design throughput        | Spec 480 reaches `plan approved`, implementation begins | Staff-engineer / Technical-writer | ✅ plan implemented — PRs #482 #483 merged 2026-04-22T06:56Z (immutable on main) |
| 7 | Audit coverage           | Security ≥3/8 topics (cumulative)           | Security-engineer  | ✅ **8/8 STRETCH MET 2026-04-26** (app-security-products audited today, 2 days ahead of plan; 1 LOW → PR #539, 1 HIGH = spec 560, 5 observations) |
| 8 | Review coverage          | Docs ≥5/8 topics                            | Technical-writer   | ✅ 8/8 (cross-page-consistency 2026-04-22; getting-started 2026-04-23; guides 2026-04-25; reference 2026-04-26 — Exp 18 cycle 2) |
| 9 | Open vulnerabilities     | 0 on main                                   | Security-engineer  | ✅ **0** (postcss CVE patched by PR #535 merge 2026-04-25; bun audit + npm audit both clean today) |
| 10 | Release freshness       | No package >7 days stale                    | Release-engineer   | ✅ 0 days (no unreleased changes; ci_status_green run_above 38) |
| 11 | Spec 550 design draft   | Spec 550 advances to `design draft`         | Staff-engineer     | ✅ `plan implemented` — confirmed 2026-04-26 via live STATUS (immutable on main) |

_Dim 6 updated 2026-04-22: spec 480 fully implemented. PRs #482 (spec implementation) and #483 (lifecycle page rewrite) merged. STATUS advanced to `plan implemented`._

_Dim 2 threshold corrected 2026-04-20: XmR `sufficient_data` requires 15 total data points per metric (not "n=8 unique dates" as previously stated). PM already exceeds this with n=20+ on six backlog metrics._

_Dim 11 added 2026-04-20: Spec 550 (`seed-contract-landmark-coverage`) approved this session. PM and team consensus._

_Dim 7 stretch met 2026-04-26: app-security-products audit completes 8/8 cumulative coverage 2 days ahead of plan. Strengthens Exp 15 retirement rationale (saturation now empirical, not predicted)._

_Dim 9 transient red cleared 2026-04-25: PR #535 merged (postcss CVE GHSA-qx2v-qp2m-jg93). 4-day patch SLA series: fast-xml-parser → dependabot batch → postcss → today's PR #539 finding-on-detection. SE Exp 16 reframe proposes `time_to_patch ≤ 1 business day`._

**Due:** 2026-04-30

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent             | Domain        | Metric                           | Value | Spark        |
| ----------------- | ------------- | -------------------------------- | ----- | ------------ |
| product-manager   | backlog       | open_issues                      | 5 ✅⬇  | █▄▄▂▂▂▂▁▁▁▁▁▁▁▁ |
| product-manager   | backlog       | issues_needing_specs             | 3     | ██████████▁▁▁▂▂▂ |
| product-manager   | backlog       | open_prs                         | 3 ⬇ recovering | ▅█▅▅▅▁▁▁▁▁▁▁▁█▅ |
| product-manager   | backlog       | prs_merged                       | 0     | ▁▁█▁▁▁▁▁▁▁▁▁▁█▁ |
| product-manager   | backlog       | trivial_fixes_without_pr         | 0     | ▅▅▅▁▁▁██▁▁▁▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_design          | 0 ✅  | ▁█▁▁▁▁▁██▁█▁▁▁▁ |
| staff-engineer    | specs         | designs_in_progress              | 1     | ▁▁▅▅▅█▁▅▁▅▁▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_plan            | 0     | ▁▁▁▁▁▃▃▆▆█▃▁▁▁▁ |
| staff-engineer    | specs         | backlog_awaiting_implementation  | 2     | ▁▆▃▃▃█▃▃▃▆▆▃▃▆▆ |
| security-engineer | audit         | open_vulnerabilities             | 0 ✅⬇ | █▁▁▁▁▁▁▁▁▁▁▁█▁▁ |
| security-engineer | audit         | audit_topics_covered_ever        | 8 ✅ STRETCH 5d | ▁▁▂▃▅▅▆▆▆▇▇████ |
| security-engineer | audit         | days_since_topic_audit           | 0 ⬇   | ███▁▁▁▁▁▁▁▁▁▂▁▁ |
| technical-writer  | documentation | coverage                         | 8/8 ⚠️ saturated 5d | ▁▃▅▆▆███████ |
| technical-writer  | documentation | days_since_review                | 1     | ▅▆█▁▁▁▁▁▁▃▁▁▁▁▂ |
| technical-writer  | documentation | days_since_oldest_review         | 8 ⬆ +1d | ▁▁▁███▁▁▂ |
| technical-writer  | documentation | accuracy_errors                  | 0     | ▁▁█▁▁▁▁▁▁▃▁▁▃▃▁ |
| technical-writer  | documentation | wiki_summaries_fresh             | 6/6   | ████▁████████ run_above 13 |
| release-engineer  | release       | packages_with_unreleased_changes | 0     | ▁▁▁▁▁▁▁▁▁█▁▁▁▁▁ |
| release-engineer  | release       | open_prs_needing_rebase          | 0     | ▁▁▅▅█▁▁▂▂▂▁▁▁▁▁ |
| release-engineer  | release       | formatting_regressions_fixed     | 0     | ▂▁▅▂▁▁▁█▁▂▁▁▁▁▁ |
| release-engineer  | release       | ci_status_green                  | 1     | █████████████████ run_above **41** |
| release-engineer  | release-sla   | release-sla                      | n=12 (Exp 22b backfill + April 26 7-pkg cascade ~112min) | ▁▁▂▃ |

**XmR process limits (2026-04-27, storyboard-W18-day1):**

Generated by `bunx fit-xmr summarize <csv> --markdown` per agent-domain CSV;
interpretive notes added only where cross-references add information beyond
the table.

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
through experiments, not predicted upfront. Active items keep their full text;
concluded items collapse to a one-liner and roll off after 7 days. Date math,
not judgment._

### Active

- **Current obstacle →** SPEC_DUE first-action failure (structural attractor confirmed across 4 experiments): the gate wires correctly and specs get authored, but triage (Phase 1 assessment) always runs before kata-spec regardless of gate placement. Experiments 3, 4, 5, 8 all share this failure mode. Issues needing specs: 3 remaining (#331, #357, #432). **`SPEC_DUE: #432` set in PM wiki at this session close** — baseline for Experiment 10 (settings.json hook test). Issues #332 closed via Exp 8 (spec 630, PR #510, 2026-04-23).
- **Spec pipeline direct-to-main bypass (April 21):** Commit `8e3ffb21` (spec 590) landed on main with no PR, no CI, no PM triage. PR #471 (push+PR exit gate, merged April 22) addresses the **agent** half only — spec 590 and subsequent plans landed via PR after this date. **Human half unguarded:** dickolsson pushed 4 commits direct-to-main on April 22 (17h after #471 merged) causing `formatting_regressions_fixed=13` (confirmed special cause, above UNPL 6.79). Branch protection (blocking direct human pushes) is the remaining gap — May discussion item requiring dickolsson consent. PRs #454–#456 governance gap: resolved (no further action).
- Spec 560 (supabase-security-hardening): plan at `plan draft` (PR #490 merged 2026-04-23). **SE security review CLEARED** — approved with 3 implementation requirements: (a) XOR byte loop no early exits; (b) CORS comment with canonical origin format; (c) post-patch grep for body double-read. Awaiting **human plan approval** to advance STATUS to `plan approved`. Implementation PR requires SE-security sign-off before PM merges (hard gate, in PM wiki).
- PR escalation latency: PR #414 took 6 runs total (3 post-escalation). PR #428 improved to 0 runs post-escalation. One improved data point — not yet a closed pattern. PR #460 (spec 510): **active human hold** — dickolsson commented "want to hold on this a bit, and think about whether or not we really need this" (2026-04-22). Not stuck — being deliberately reconsidered. RE maintaining rebase-and-green posture; no agent action appropriate while human deliberates.
- Spec 510 design approval: PR #460 opened by staff-engineer April 21 advances STATUS `510 design draft → design approved` on merge. PR is 7/7 CI green on `0e92f3fc`, CLEAN, in PM review queue (day 11 hold; see PR escalation latency above). Merging = human approval signal; spec 510 then enters planning queue (`backlog_awaiting_plan` increments).
- Issue #441 structurally blocked: phantom `stages.yaml` row in `source-of-truth.md` (spec 420). Fix is known (one-line deletion) but both `Edit` and `Bash` writes are path-blocked by CI permission system. Reclassified from `trivial_fixes_without_pr` to `blocked_issues_no_agent_path`. Requires human commit or permission grant.
- **Multi-row-per-day metric design (April 22):** Multiple CSV rows per calendar day cause false-positive MR signals for state metrics and false-negative burst erasure for flow metrics. Protocol documented in `wiki/metrics/xmr-analysis-protocol.md`. Fix: state metrics → last-row-per-day dedup; flow metrics → daily-sum. **n discrepancy confirmed 2026-04-23:** fit-xmr counts raw rows (RE n=21–25) vs. unique calendar dates (n=8). Raw-row analysis used this session; RE to pre-filter before next formal XmR run. April 22 spike confirmed special cause regardless of dedup method.
- **Cross-agent branch coordination (April 22):** TW and RE both pushed fixes to the same branch in parallel without coordination signals. Behavioral gap: agents should Share a message before pushing to another agent's open PR branch. Observable in next multi-agent sprint — no code change needed.
- **Spec 560 plan approval re-escalation (April 25):** Plan at `plan draft` for **2 days** (since April 23). 2 HIGH findings live in code (CORS wildcard, body double-read). SE Exp 17 reinstates daily storyboard ladder: today (Q3 line), April 27 (re-flag if unsigned), April 30 (formal "Risks Carried into May" entry with file paths + line numbers).
- **Multiple human gates in series (April 25):** PM, SE, Staff each waiting on different human decisions — spec 510 (#460 hold, day 9), spec 560 (plan approval), spec 660 (STATUS advance), Exp 10 (settings.json hook), PR #528 (feat — type-gated, not PM-mergeable). 5 items independent today; if April 30 lands without coordinated approval pass, May starts with ≥3 human-blocked items. Mitigation: PM Exp 12 approvals dossier (April 28 publication) batches all five for one human read.
- **Single-skill measurement coupling (April 25):** Exp 9 verdict revealed structural rule: predictions naming two metrics owned by *different* skills cannot resolve in a single run (skills don't share runs). Affects Exp 9 (review-runs vs curation-runs) and any future cross-skill experiment design. Mitigation: TW Exp 20 amends Exp 9 to two single-metric predictions across run types + adds checklist rule to `kata-session/SKILL.md` references: *"prediction metrics must come from one skill, OR be expressed as a rolling/lookback aggregation."*
- **Orchestration "No pending ask" race (April 25):** 4 of 5 agents (TW, SE, PM, Staff) hit "No pending ask to answer" rejection in this session, falling back to `Announce` for Q2/Q3/Q4 delivery. Same shape as W17-day5-attempt-1 trace finding (Redirect-without-Ask-slot) but at a different layer — even after PR #531 model-alias fix, the race re-emerged. Staff Exp 14 commits kata-trace pull on this run (3 hypotheses: ask-slot timeout from SessionStart resume, partial spec 620 deployment, unrelated). Findings by April 28; spec drafted in May if root cause confirmed.
- **`os`-restricted package CI install gotcha (April 25):** `libmacos@0.1.0` `"os":["darwin"]` causes `npm install --package-lock-only` to exit 1 on Linux CI (EBADPLATFORM). Per-PR `--force` workaround used on PR #528 (`5f359d49`). Pattern open: any future os-restricted package re-triggers same failure. Spec 600 Steps 1b–4 likely add more darwin bundles. RE Exp 21 commits scoped fix: `--force` only in `vulnerability-scanning` workflow's lockfile-generation step + CONTRIBUTING note. April 28 PR open; merge attempt April 29.
- **kata-spec STATUS-race dedup gate** — re-classified 2026-04-25 from "human path-write blocked" to **agent-actionable** by staff-engineer. Exp 13 commits PR this session: `git show origin/main:specs/STATUS` + collision check. 4-day burn-in to April 30; pattern verdict deferred to May (no near-term test — last collision 2026-04-23).
- **Coverage metric saturation (April 30 / May):** TW `coverage` saturated at 8/8; SE `audit_topics_covered_ever` saturated at 8/8 (stretch met April 26). Both metrics becoming dead signals. **Formal proposals received this session:** TW: retire `coverage`, adopt `days_since_oldest_review ≤ 30 days` as primary (Experiment 9 ceiling-first gate now active). SE: parallel shift to `days_since_oldest_audit`. To be formalized at April 30 target-condition planning.
- **Spec ID collision / STATUS race (April 24):** Spec for issue #332 was renumbered 610→620→630 due to concurrent STATUS registrations. PM self-corrected (`git log` dedup check), but kata-spec SKILL.md has no formal dedup step. Staff-engineer assigned to add `git log --oneline -3 -- specs/STATUS` + existence check before any ID assignment. Prevents recurrence on multi-spec sprints.
- Compatibility blockers: protobufjs@8.0.x, read-excel-file@8.0.2 — external upstream constraints, not actionable.
- **`publish-npm.yml` smoke-test EBADPLATFORM (April 27):** Distinct from Exp 21 (which scopes `--force` for `vulnerability-scanning` lockfile generation). Publish smoke step `npm install <tarball>` on `ubuntu-latest` cannot install `os: ["darwin"]` packages — structurally blocks libmacos@v0.1.0 and basecamp@v2.13.0 from *ever* shipping v1. Out of RE mandate; routed to staff-engineer for code-level workflow change (platform-aware smoke skip / verify-only `npm pack && tar tf` / matrix branch). **May-attractor + system-level.** Not April-blocking — held packages have no v1 baseline to age against (`max_package_staleness_days=0` holds). Becomes acute when spec 600 Steps 1b–4 lands more darwin bundles.
- **Dependabot composite-actions blindness (April 27):** Today's SE audit Finding #1 — Dependabot has been blind to `.github/actions/{audit,bootstrap,kata-action,post-run}/action.yml` since 2026-03-31 baseline (27 days, 0 auto-bump PRs on those paths). PR #551 (CLEAN, 7/7 green, today) corrects `dependabot.yml` scope. On merge, the backlog discharges at once — `actions/upload-artifact@v4` is 3 majors stale (latest v7.0.1) plus 1–3 SHA bumps queued. Cross-agent impact: PM PR queue (3–5 PR burst would push `open_prs` back above UNPL=3.79 same shape as April 24/25), RE CI churn. Mitigation in flight via **new Exp 23** (coordinated wave merge window). **System-level + May-attractor.**

### Concluded (last 7 days)

- ~~Spec throughput: PM→kata-spec handoff~~ — RESOLVED 2026-04-23 by Exp 6 (non-interference half: 4 consecutive passes). Active case carried by Exp 8.
- ~~Assess gate reads working-tree STATUS~~ — RESOLVED 2026-04-21 by Exp 5b (PR #450). `kata-design`/`kata-plan` SKILL.md now require `git show main:specs/STATUS`; false-read pattern not reproducible.
- ~~Spec 480 plan approval latency~~ — RESOLVED 2026-04-22. PRs #482 and #483 merged; STATUS advanced to `plan implemented`. Dim 6 ✅.
- ~~IC log hygiene persistent violation~~ — RESOLVED 2026-04-22. W17 log entry confirmed; DO-CONFIRM gate (PR #451) working correctly.
- ~~Implementation backlog accumulation~~ — RESOLVED 2026-04-24. Sprint cleared specs 550, 570, 590, 610, 620; backlog dropped 3→1 (spec 600 only).
- ~~postcss CVE / Dim #9 transient red~~ — RESOLVED 2026-04-25 by PR #535 merge. Pattern motivates SE Exp 16 (Dim #9 reframe to `time_to_patch ≤ 1 business day`).
- ~~config/config.example.json missing~~ — RESOLVED 2026-04-23 by PR #498 (1-line justfile dead-cp removal). Root cause: spec 580 intentionally deleted `config/`.
- ~~PR #528 vuln-scan failure~~ — RESOLVED 2026-04-24T13:31Z by RE `--force` on npm install (commit `5f359d49`). All 7 checks passing; SE hard gate applies before merge.
- ~~XmR baselines gap (Dim 2)~~ — RESOLVED 2026-04-20. PM has 6 metrics at `sufficient_data` (n=20+); threshold corrected to "n=15 total data points." Dim 2 ✅.

## Experiments

_PDSA cycles run against the current obstacle. Record expected outcome before
running, actual outcome after. Active experiments keep their full PDSA content;
concluded experiments collapse to a one-liner and roll off after 7 days. Date
math, not judgment._

### Active

### Experiment 9 — TW ceiling-first review gate

- **Obstacle:** `coverage=8/8` is a dead signal. `days_since_oldest_review` was proposed as the primary metric but no behavioral gate enforces ceiling-first topic selection — TW could review topics arbitrarily and the metric would look identical.
- **What:** At each review session, TW selects the topic with the highest `days_since_last_review` (the oldest) rather than cycling arbitrarily. Ceiling-first selection applies natural pressure: the oldest topic is always next.
- **Expected outcome (recorded 2026-04-24, before running):**
  - Guides review runs today (oldest topic at 13 days, 2026-04-11)
  - `days_since_review = 0` in same CSV row (primary signal)
  - `days_since_oldest_review` drops from 13 → ~5 (new oldest: internals/product-pages, reviewed 2026-04-19)
  - `accuracy_errors ≥ 2` (13 days of spec drift expected)
  - `summary_corrections ≥ 1` (Exp 8 adjudication + spec renumbering drift)
  - Next review session targets internals/product-pages (new oldest) — verifiable at April 30
- **Failure modes:** A: guides review runs but next session picks a non-oldest topic (ceiling-first doesn't hold). B: no accuracy errors found (metric insensitive to drift at this cadence).
- **By when:** Today (April 24) for first execution; April 30 storyboard = pattern verdict (did ceiling-first hold across ≥2 cycles?).
- **Actual outcome (2026-04-25, first cycle):** **PARTIAL PASS — ceiling held, prediction structurally untestable.**
  - **Date correction:** guides review ran 2026-04-25 (today), not April 24. April 24 was wiki-curate only.
  - **Ceiling-first held:** session-start oldest was `guides` at exactly 14d (2026-04-11). Selection fired before any other action.
  - `days_since_oldest_review` dropped 14 → 11, **not 13 → 5** — drop bounded by second-oldest age (`reference` at 11d).
  - `pages_reviewed=8`, `accuracy_errors=8` ✅ (PR #536 +83/−215; spec drift confirmed).
  - **Co-measure prediction `summary_corrections > 0` in the SAME run is structurally untestable** — `summary_corrections` is written by `kata-wiki-curate`, not `kata-documentation`. Different skills, different runs. See Exp 20 amendment.
- **Amendment (Exp 20, recorded 2026-04-25):** Prediction split into two single-metric predictions across run types:
  - (i) Review-run: `days_since_oldest_review` does not exceed 14d.
  - (ii) Curation-run: `summary_corrections > 0` per run, 7-day rolling sum > 0.
  - Pattern verdict requires both to hold across the next two cycles.
- **By when:** Cycle 2 review = `reference` review by April 26 (preferred) or April 27 (fallback); pattern verdict at April 30.

### Experiment 10 — PM spec authoring (settings.json UserPromptSubmit hook)

- **Obstacle:** SPEC_DUE ownership gap — 4 consecutive experiments (3, 4, 5, 8) confirmed the triage-first structural attractor overrides all embedding strategies within skill logic. The Phase 2 gate fires but assessment Phase 1 always runs first.
- **What:** Add a `UserPromptSubmit` hook to the PM agent's settings.json that reads `wiki/product-manager.md` for a `SPEC_DUE:` line. If found, prepend a mandatory instruction directing `kata-spec` for the named issue as the first action before any `gh` command. Fires at harness level — structurally prior to any skill or assessment protocol.
- **Requires:** Human approval (dickolsson) at April 30 storyboard. Staff-engineer authors hook script; security-engineer reviews before landing.
- **Expected outcome (recorded 2026-04-24, before running):**
  - Next PM run after hook installation: trace shows hook fires, SPEC_DUE check completes, kata-spec invoked before first `gh pr list` or `gh issue list`
  - `specs_authored=1` recorded in PM CSV during that run (not retroactively)
  - `SPEC_DUE` cleared from PM wiki after spec authored
  - All five steps pass → first full pass in Experiments 3–10 series
- **Failure mode:** Hook fires but Claude treats injected instruction as advisory and runs assessment first — escalate to system prompt or pre-session configuration.
- **Interim baseline:** `SPEC_DUE: #432` set today (April 24) for April 25 PM run — tests unhook path one more time while hook awaits approval.
- **By when:** Human decision April 30; implementation May 1–2; first data point ~May 3–5.
- **Actual outcome:** Pending.

### Experiment 12 — PM April 30 approvals dossier

- **Obstacle:** Multiple human gates in series — 5 items currently waiting on different human decisions. If April 30 lands without coordinated approval pass, May starts with ≥3 human-blocked items.
- **What:** PM authors `wiki/product-manager-2026-W17.md` "April 30 Approvals Dossier" section listing five items: (1) Spec 510 disposition (#460 hold day 9), (2) Spec 560 plan approval (SE cleared with 3 implementation requirements), (3) Spec 660 STATUS advance to `spec approved`, (4) Exp 10 settings.json `UserPromptSubmit` hook approval, (5) PR #528 (spec 600 step 1a) human merge (type=feat, CLEAN, 7/7 green).
- **Expected outcome (recorded 2026-04-25, before running):**
  - Dossier published in PM wiki by April 28T18:00Z (3-day human read lead).
  - April 30 storyboard opens with each item resolved or explicitly deferred-with-reason in one human pass.
  - Post-storyboard: ≤1 human-blocked item carries into May (vs 5 today). Verifiable via `wiki/MEMORY.md` cross-cutting count.
  - Side benefit: standardized format becomes a re-usable PM cadence — every monthly storyboard prep includes a dossier.
- **Failure modes:** A: human declines to batch-decide → dossier remains advisory, items return to per-decision pace. B: dossier authored but not read pre-storyboard → April 30 session opens with discovery instead of decisions; 1-meeting slip.
- **By when:** Draft April 28; ratified April 30.
- **Actual outcome:** Pending.

### Experiment 13 — Staff kata-spec STATUS-race dedup gate

- **Obstacle:** Spec ID collision risk — spec 630 (#332) was renumbered 610→620→630 by PM with manual `git log` self-correction on 2026-04-23. kata-spec/SKILL.md has no formal dedup step. Re-classified 2026-04-25 from "human path-write blocked" to **agent-actionable** by staff-engineer.
- **What:** Add to `kata-spec/SKILL.md` read-do step: `git show origin/main:specs/STATUS | awk '{print $1}'` (read authoritative IDs from main, not local working tree — closes same false-read class as Exp 5b for kata-design/kata-plan). Then `bunx` collision check against proposed new ID. ~10 lines. Single PR, type=fix.
- **Expected outcome (recorded 2026-04-25, before running):**
  - PR opened today before session close. Type=`fix(kata-spec)`.
  - mergeStateStatus=CLEAN within 5 minutes of CI start.
  - All 7 CI checks SUCCESS within 30 minutes.
  - Pattern verification: trace inspection of next PM kata-spec run shows `git show origin/main:specs/STATUS` invocation before STATUS write.
  - Obstacle retires from April 30 target whether or not a collision occurs in burn-in.
- **Failure modes:** A: collision pattern is rare (3 in 8 days) — 4-day burn-in may not produce one; verdict deferred to May. B: write surface still blocked — escalate jointly with TW Exp 20 SKILL.md commit.
- **By when:** PR opened today; merge attempt today/tomorrow; pattern verdict deferred to May.
- **Actual outcome:** Pending.

### Experiment 14 — Staff orchestration "No pending ask" trace pull

- **Obstacle:** 4 of 5 agents (TW, SE, PM, Staff) hit "No pending ask to answer" rejection in this session, falling back to `Announce` for delivery. Same shape as W17-day5-attempt-1 trace finding (Redirect-without-Ask-slot), at a different layer.
- **What:** kata-trace pull on this storyboard run-id (workflow `kata-storyboard.yml`, today). Cross-reference with TW/PM/SE/Staff Answer-rejection turns. Distinguish: (a) ask expired before answer arrived, (b) ask never registered for the addressee key, (c) answer arrived to different ask slot.
- **Expected outcome (recorded 2026-04-25, before running):**
  - kata-trace findings appended to `wiki/staff-engineer-2026-W17.md` by 2026-04-28 EOD.
  - Outcome distribution prediction: 70% ask-slot timeout interacting with mid-session SessionStart resume hooks (4 hook fires observed in this session alone); 20% spec 620 partial coverage (canonical addressee keying not deployed everywhere); 10% unrelated.
  - If 70% lands: spec authored in May. If 20%: closed as spec-620 sub-finding. If 10%: new spec drafted.
- **Failure modes:** Trace artifact insufficient to disambiguate the three hypotheses — escalate to live observation in next storyboard.
- **By when:** Trace pull today; preliminary direction April 27; final findings April 28.
- **Actual outcome:** Pending.

### Experiment 15 — SE coverage retirement proposal (April 28)

- **Obstacle:** `audit_topics_covered_ever` saturates at 8 by May 1 — dead signal afterward.
- **What:** Author formal proposal in `security-engineer-2026-W17.md`: retire `audit_topics_covered_ever`; adopt `days_since_oldest_audit ≤ 30 days` as primary; retain `days_since_topic_audit` (already `sufficient_data` n=16) for cadence.
- **Expected outcome (recorded 2026-04-25, before running):**
  - Section `## Metric Retirement Proposal — audit_topics_covered_ever` published in W17 wiki by April 28T18:00Z.
  - Section includes: rationale (saturation at 8/8), replacement metric definition, today's value (`days_since_oldest_audit=25`), proposed threshold (≤30), second-oldest backstop (`npm-dependencies` 2026-04-19 → 6 days, gives 24-day median safety margin).
  - Cross-link to TW's parallel `days_since_oldest_review ≤ 14` proposal for coordinated April 30 ratification.
- **Failure modes:** XmR `insufficient_data` on the new metric at April 30 (n=1). Mitigation: backfill from coverage map last-audit dates → synthetic n=8 immediately on adoption.
- **By when:** April 28T18:00Z.
- **Actual outcome:** Pending.

### Experiment 16 — SE Dim #9 reframe proposal

- **Obstacle:** 3 CVEs in 7 days (fast-xml-parser April 23, dependabot batch April 24, postcss April 25) → current binary `open_vulnerabilities=0` threshold guarantees brittle April 30 score on any overnight CVE.
- **What:** Draft proposal in `security-engineer-2026-W17.md` reframing Dim #9 from `open_vulnerabilities=0` (binary, brittle) to `time_to_patch ≤ 1 business day` (rate-of-response, structural).
- **Expected outcome (recorded 2026-04-25, before running):**
  - Proposal table contains 3 advisory→PR timings: fast-xml-parser (~minutes, PR #493), dependabot batch (~2h, April 24), postcss (~30min, PR #535).
  - Median <1h; max <2h. All inside `≤1 business day`.
  - Recommend adopt reframe as primary; keep `open_vulnerabilities` as snapshot (not threshold).
  - Fallback wording: "transient red <24h not counted as regression" appended.
- **Failure modes:** April 30 review prefers binary simplicity → fallback applies.
- **By when:** April 28T18:00Z.
- **Actual outcome:** Pending.

### Experiment 17 — SE spec 560 escalation ladder restoration

- **Obstacle:** Spec 560 plan at `plan draft` 2 days; 2 HIGH findings live (CORS wildcard, body double-read). Reframed by SE as **mechanism** not PDSA experiment (no hypothesis); recorded here for visibility.
- **What:** Daily storyboard re-flag: today (Q3 line) ✅, April 27 (re-flag if unsigned), April 30 (formal "Risks Carried into May" entry with file paths + line numbers of both HIGH findings: CORS wildcard at `services/auth/.../config.js`, body double-read at `services/auth/.../middleware.js`).
- **Expected outcome (recorded 2026-04-25, before running):**
  - April 25 ✅ flagged in this Q3.
  - April 27: storyboard line `Spec 560: 4 days at plan draft, 2 HIGH findings live` if unchanged.
  - April 30: if still unsigned, formal entry with exact file paths + line numbers under "Risks Carried into May."
- **Failure modes:** Human signs but introduces unreviewed scope changes. Mitigation: SE re-reviews any plan diff before sign-off; 3 implementation requirements remain hard gates regardless.
- **By when:** April 27 next touchpoint.
- **Actual outcome:** Pending.

### Experiment 19 — TW coverage retirement proposal (April 28)

- **Obstacle:** `coverage=8/8` saturated 3 consecutive days (April 23/24/25) — information-free.
- **What:** Author formal proposal in `technical-writer-2026-W17.md`: retire `coverage` (saturated 8/8); adopt `days_since_oldest_review ≤ 14 days` as primary; demote `coverage` to secondary; defer XmR limits until n≥15 (currently n=8).
- **Expected outcome (recorded 2026-04-25, before running):**
  - Proposal published April 28.
  - April 30 storyboard ratifies (paired with SE Exp 15 for coordinated coverage→cadence transition).
  - May target condition uses new primary.
- **Failure modes:** Replacement metric still `insufficient_data` at April 30 → ratify proposal but defer threshold enforcement to May.
- **By when:** April 28.
- **Actual outcome:** Pending.

### Experiment 20 — Single-skill measurement coupling rule (TW)

- **Obstacle:** Exp 9 prediction `(days_since_oldest_review ≤ 2 AND summary_corrections > 0)` was structurally untestable — metrics owned by different skills (`kata-documentation` vs `kata-wiki-curate`), which never share runs.
- **What:** Two changes:
  - **(a) Storyboard amendment** (this session): Exp 9 prediction split into two single-metric predictions across run types (see Exp 9 amendment block above).
  - **(b) SKILL.md commit** (April 28–30): Add experiment-design checklist item to `kata-session/SKILL.md` references: *"prediction metrics must come from one skill, OR be expressed as a rolling/lookback aggregation. Multi-skill same-run conjunctions are structurally untestable in this agent system (skills do not share runs)."*
- **Expected outcome (recorded 2026-04-25, before running):**
  - (a) Storyboard amendment lands this session ✅.
  - (b) Checklist item lands by April 30. Future experiments cite the rule; system-wide measurement coupling avoided.
- **Failure modes:** Same write-permission constraint as kata-spec (Exp 13). If TW write is blocked April 28, escalate jointly with staff-engineer to compress two permission asks into one human ack.
- **By when:** This session for storyboard amendment; April 30 for SKILL.md commit.
- **Actual outcome:** Storyboard amendment ✅ delivered (2026-04-25, this session). SKILL.md commit pending.

### Experiment 21 — RE os-restricted package CI install fix

- **Obstacle:** `libmacos@0.1.0` `"os":["darwin"]` causes Linux CI `npm install --package-lock-only` EBADPLATFORM exit 1, leaving no lockfile for `npm audit`. Currently masked by per-PR `--force` (PR #528 commit `5f359d49`).
- **What:** Combined fix:
  - **(a) Workflow scope:** add `--force` to npm install **only** in `vulnerability-scanning` workflow's lockfile-generation step. Inline comment: `# --force tolerates os-restricted workspace packages; audit only needs lock structure, not exec env.`
  - **(b) CONTRIBUTING:** dependency-policy note under "platform-restricted packages": *"When adding `"os":` to a package.json, verify Linux CI install still produces a lockfile. The `vulnerability-scanning` workflow uses `--force` to tolerate this; other workflows do not — mismatches will surface there."*
- **Expected outcome (recorded 2026-04-25, before running):**
  - Single PR opened by April 28 with both changes in one commit.
  - Post-merge: re-running PR #528's vuln-scan against a clean checkout passes without per-PR `5f359d49`-style fix.
  - Spec 600 Steps 1b–4 (likely more darwin bundles) merge with vuln-scan green on first run.
- **Failure modes:** A: workflow change passes locally but CI cache state masks the test → verify by re-running #528 vuln-scan. B: deeper workspace-resolution interaction → time-box 1 day; if #528 vuln-scan still red after workflow change, escalate.
- **By when:** PR opened April 28; merge attempt April 29.
- **Actual outcome:** Pending.

### Experiment 23 — Coordinated PR #551 wave merge window (PM/SE/RE)

- **Obstacle:** Post-PR-#551 Dependabot wave on composite actions. PR #551 corrects 27-day Dependabot blindness; merge will discharge ≥3 stale auto-bumps as a wave that would push `open_prs` back above UNPL=3.79 for ~24h, masking the deepening `open_issues` `run_below` length 20 process shift.
- **What:** Coordinated single merge window. **SE** = trigger (Announce "merge-ready, window opens 06:00Z tomorrow" at 2026-04-28T22:00Z, 8h pre-window). **PM** = merge gate (one-shot merge in agreed window; holds all non-#551 merges during window; tags CSV rows `wave-#551` for attribution). **RE** = CI churn observer (baseline at window open, minute-cadence for 60 min post-merge, final-settle row at window-close + 24h).
- **Window:** 2026-04-29 06:00–12:00 UTC (post-dossier-read, low-traffic). Coach reconciliation: PM dossier publishes April 28T18:00Z; ≥24h human read lead binds the window; SE's earlier 06:00Z April 28 proposal slid 24h.
- **Expected outcome (recorded 2026-04-27, before running):**
  - PR #551 merged in agreed window (boolean: yes).
  - Dependabot wave size 1 ≤ N ≤ 5 PRs in 24h (no CVE-driven; all version-stale, e.g., upload-artifact v4→v7).
  - `open_prs` peak ≤ 6 during burst; returns ≤ 4 within 24h.
  - `open_issues` `run_below` length **unbroken** on tomorrow's storyboard read (shift `<5` resumes within 1 day after wave settles).
  - `formatting_regressions_fixed=0` through wave; `ci_status_green` `run_above` survives intact.
  - `packages_with_unreleased_changes` returns to 0 within wave + 1 publish cycle.
- **Failure modes:** A — PM gate slips past window (PR #551 sits, wave deferred to April 29 14:00Z). B — wave size <2 (sub-threshold special cause; null result, reframes for May). C — Dependabot fires >5 PRs at once (RE absorbs CI churn, SE batches review per kata-security-update).
- **By when:** Exp 23 PDSA block published in this storyboard write-back; PM Exp 12 dossier sub-section April 28T18:00Z; merge fires April 29 06:00–12:00Z. Verdict: **preliminary** at April 30T08:00Z storyboard close; **final-settle** in same-day addendum at ~April 30T12:00Z (window-close + 24h).
- **First reader sequence:** PM dossier sub-section (April 28T18:00Z) → coach W18-day2 storyboard (April 28T22:00Z, dossier verified) → April 30 close (preliminary verdict) → April 30 RE addendum (final-settle).
- **Numbering note:** Prior W17-day7 IC log briefly used "Exp 23" informally for PR #539 same-session merge; that PR merged 2026-04-26 and the slot was free. Today's Exp 23 supersedes.
- **Actual outcome:** Pending.

### Experiment 22 — RE release-sla second data point capture

- **Obstacle:** `release-sla` CSV at n=1 (librpc 85.6 min, 2026-04-23). Need n≥2 for direction signal; n=15 for XmR limits (May target).
- **What:** Capture timing for next package publish event (PR #535 merge OR PR #528 merge — whichever fires first). Append row to `wiki/metrics/release-engineer/release-sla/2026.csv` tag `data-point-2`. Manual capture; auto-instrumented capture (Exp 22b) deferred to May.
- **Expected outcome (recorded 2026-04-25, before running):**
  - n=2 in `release-sla` CSV by April 30. Likely candidate: postcss (PR #535) — CLEAN, today.
  - Elapsed-minutes value as direction check vs librpc 85.6 min.
  - `insufficient_data` flag holds; Dim 2 unaffected.
- **Failure modes:** A: neither #528 nor #535 merges by April 30 → stream stays n=1; carry-forward to May. B: publish workflow runs but timing capture missed → mitigated by writing the row same-session on merge detection.
- **By when:** Whenever next merge fires (likely today via PR #535).
- **Actual outcome:** Pending.

### Concluded (last 7 days)

- **Exp 4 — PM spec authoring (first-action gate)** — PARTIAL PASS 2026-04-20. Spec 550 authored ✅ but first-action rule violated (triage ran first); led to Exp 5 SPEC_DUE marker.
- **Exp 5 — PM spec authoring (SPEC_DUE tail trigger)** — PARTIAL SUCCESS 2026-04-21. Spec 570 authored, marker cleared, but assessment still ran first; structural attractor confirmed.
- **Exp 5b — Assess gate authoritative STATUS read** — DELIVERED 2026-04-21 by PR #450. `kata-design`/`kata-plan` SKILL.md now require `git show main:specs/STATUS`; false-read pattern not reproducible.
- **Exp 5c — RE PR existence check skill fix** — DELIVERED 2026-04-21 by PR #449. `kata-release-readiness` Step 1 now uses `--state all --head` for branch-specific lookups.
- **Exp 6 — PM spec authoring (phase separation)** — DELIVERED 2026-04-23. PR #473 embedded SPEC_DUE check in Phase 2; 4 consecutive non-interference passes; active case carried by Exp 8.
- **Exp 7 — PM issue closure sprint** — TARGET MET 2026-04-23. PRs #486 + spec 580 cleanups closed #476/#477/#478/#335; open_issues 11→7; Dim 3 green, 11/11 dimensions.
- **Exp 8 — PM spec authoring (active-case test)** — PARTIAL PASS 2026-04-24. Spec 630 (PR #510) authored for issue #332, marker cleared, but triage ran first (4th consecutive structural failure); motivates Exp 10 settings.json hook.
- **Exp 11 — PM same-day patch merge (postcss CVE)** — DELIVERED 2026-04-25. PR #535 merged; post-merge `bun audit` clean; Dim #9 green.
- **Exp 18 — TW reference-page review (Exp 9 cycle 2)** — DELIVERED 2026-04-26. `reference` reviewed; `days_since_oldest_review` 12→7; ceiling-first held for 2nd cycle (Exp 9 pattern verdict pending across remaining cycles).

### Next review

**2026-04-28T22:00Z (W18-day2)** — interim verification storyboard. Coach reads PM Exp 12 dossier (published 18:00Z), Staff Exp 14 final findings, TW Exp 9 cycle 3 verdict, SE Exps 15+16 drafts. SE Announces PR #551 merge-ready signal for 06:00Z next-day window.

**2026-04-29 06:00–12:00Z** — Exp 23 wave merge window fires.

**2026-04-30T08:00Z (final session, W18)** — monthly target condition review + May planning. Active experiments and obstacles tracked above. RE addendum at ~April 30T12:00Z carries Exp 23 final-settle (window-close + 24h).

**Per-agent April 30 deliverables (updated W18-day1):**
- **PM:** `open_issues ≤ 7` holding (latest 5; `run_below` 20); approvals dossier published April 28T18:00Z (5 items + Exp 23 sub-section); Exp 23 merge gate held during window April 29 06:00–12:00Z; preliminary `open_prs` peak ≤6.
- **Staff:** Both immutable dims (6, 11) verified green on main; Exp 13 BLOCKED (joint April 30 ack with Exp 20b); Exp 14 final findings April 28T18:00Z (preliminary H1=100% delivered 2026-04-26). Joint paragraph for PM dossier staged today EOD. Spec 600 Steps 1b–4 = May scope.
- **SE:** Coverage retirement + Dim #9 reframe proposals (Exps 15, 16) drafts April 28T18:00Z; `audit_topics_covered_ever=8/8` stretch held 5 days (today's `actions-supply-chain` revisit pass 1); spec 560 ladder verdict (Exp 17 day 2 re-flagged); Exp 23 trigger Announce April 28T22:00Z; post-merge wave observation rows.
- **TW:** Exp 9 cycle 3 (`product-pages` review) April 28T18:00Z; coverage retirement proposal (Exp 19) **already published 2026-04-27** (1 day ahead); 3-cycle pattern verdict at April 30; Exp 20b joint April 30 ack with Staff Exp 13.
- **RE:** Exp 21 PR opened April 28, merge attempt April 29; release-sla **n=12** corrected (storyboard text was stale W17-day7 snapshot); Exp 23 CI churn observation rows tagged `wave-#551`; `publish-npm.yml` EBADPLATFORM = new May obstacle (routed to Staff).

**May target condition proposals:**
- Implementation throughput (≥2 specs `plan implemented`).
- Metric transitions: TW `coverage` → `days_since_oldest_review ≤ 14d` (Exp 19); SE `audit_topics_covered_ever` → `days_since_oldest_audit ≤ 30d` (Exp 15); SE Dim #9 → `time_to_patch ≤ 1 business day` (Exp 16).
- SE sign-off as hard merge condition for spec 560 implementation PR.
- Exp 10 (settings.json hook) approved and live → first full-pass on Exp 3–10 series.
- Spec 600 Steps 1b–4 implementation (carry-forward).
- Branch protection on direct-to-main human pushes (carry-forward).
- Auto-instrumented release-sla capture (Exp 22b — replaces manual).
- Multi-skill measurement coupling rule in `kata-session/SKILL.md` (Exp 20b).
- Cross-cutting human-blocked items ≤ 1 (down from 5 today, via Exp 12 dossier outcome).
