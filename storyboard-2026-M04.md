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
> current within 1 week. Designs exist for specs 260 and 480.

| # | Dimension                | Threshold                               | Owner(s)           | Status          |
| - | ------------------------ | --------------------------------------- | ------------------ | --------------- |
| 1 | Metrics coverage         | All 6 agents recording ≥1 metric/run    | All agents         | ✅ 5/5          |
| 2 | XmR baselines            | ≥3 metrics with sufficient data         | All agents         | 🔴 0            |
| 3 | Open issues              | ≤7                                      | Product-manager    | 🔴 8            |
| 4 | Fix PRs landed           | #325, #330, #393, #399 merged           | All                | ✅ All 4        |
| 5 | Wiki freshness           | Every summary current within 1 week     | All agents         | ✅ 6/6          |
| 6 | Design throughput        | Designs for specs 260 and 480           | Staff-engineer     | 🔴 0/2          |
| 7 | Audit coverage           | Security ≥3/8 topics (cumulative)       | Security-engineer  | 🔴 1/8          |
| 8 | Review coverage          | Docs ≥5/8 topics                        | Technical-writer   | 🔶 3/8          |
| 9 | Open vulnerabilities     | 0 on main                               | Security-engineer  | ✅ 0            |
| 10 | Release freshness       | No package >7 days stale                | Release-engineer   | ✅ max 1 day    |

**Due:** 2026-04-30

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent             | Domain        | Metric                     | Value | Spark      |
| ----------------- | ------------- | -------------------------- | ----- | ---------- |
| product-manager   | backlog       | open_issues                | 8     | █▁▃▃▃▃▃▃▃ |
| product-manager   | backlog       | issues_needing_specs       | 8     | —          |
| product-manager   | backlog       | trivial_fixes_without_pr   | 0     | —          |
| product-manager   | backlog       | open_prs                   | 1     | —          |
| staff-engineer    | specs         | backlog_awaiting_design    | 2     | —          |
| staff-engineer    | specs         | designs_in_progress        | 1     | —          |
| staff-engineer    | specs         | designs_completed_dim6     | 0/2   | —          |
| staff-engineer    | specs         | stale_wiki_entries         | 0     | ▇█▁        |
| staff-engineer    | specs         | missing_wiki_entries       | 0     | —          |
| security-engineer | audit         | open_vulnerabilities       | 0     | █▁▁        |
| security-engineer | audit         | audit_topics_covered_ever  | 1     | —          |
| security-engineer | audit         | audit_topics_covered_month | 0     | —          |
| security-engineer | audit         | days_since_topic_audit     | 18    | —          |
| security-engineer | audit         | compatibility_blockers     | 3     | —          |
| technical-writer  | documentation | pages_reviewed             | 0     | —          |
| technical-writer  | documentation | accuracy_errors            | 0     | —          |
| technical-writer  | documentation | days_since_review          | 4     | ▁▅█        |
| technical-writer  | documentation | wiki_summaries_fresh       | 6/6   | —          |
| release-engineer  | release       | formatting_regressions_fixed | 0   | —          |
| release-engineer  | release       | packages_with_unreleased_changes | 1 | —        |
| release-engineer  | release       | ci_status_green            | 1     | —          |
| release-engineer  | release       | max_package_staleness_days | 1     | —          |

Spark: most metrics still insufficient\_data (need ≥8 unique-date data points for stable
XmR process limits). Sparklines shown where ≥3 data points exist. All 5 domain agents
recorded on 2026-04-18 (release-engineer data committed at 07:25 UTC, commit ccf16ec).

**Last updated:** 2026-04-18

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront._

- **Current obstacle →** Reactive and coordination work displaces planned
  improvement work every run. Three independent confirmations: (1) security-
  engineer: April 17 implementation run filled with CVE/Dependabot triage;
  npm-dependencies audit queued 18 days without starting. (2) technical-writer:
  3 consecutive storyboard days since last review = 3 missed coverage
  opportunities. (3) product-manager: spec authorship has no protected slot;
  triage always runs first; spec 530 claimed but not authored.
- Sequencing discipline: triage work runs first in every session by default.
  No agent has a protected "improvement work first" sequencing rule. Fix is
  behavioral (allocate first N% of run to improvement), not tooling.
- wiki-sync.sh structural risk: `git reset --hard origin/master` at line 37
  causes data loss between local commit and push. Fix branch exists but not
  merged. Confirmed live: facilitator storyboard write wiped repeatedly during
  W16 day-2 session. PM identified second mechanism: working-directory drift
  (`cd wiki/` causes sync to target `wiki/wiki/`).
- Staff-engineer assess-gate (Experiment 2): `fix/staff-engineer-assess-gate`
  branch does not exist on origin. Behavioral gate preventing phantom artifacts
  not yet structural — relies on manual STATUS read at session start.
- Phantom artifact risk: PM disclosed spec 530 claimed in wiki but not on disk.
  ID 530 reserved; spec not yet written. Both phantom incidents (staff-engineer
  April 16, PM April 18) caught within same session — self-correction working.
- PR #414 (`feat(summit)`) blocked for 5+ consecutive PM runs. CI green, code
  correct. Escalation posted at block 3; no human action yet.
- Orchestration visibility gap: release-engineer Share messages returned success
  but arrived in delayed batches; real-time compilation unreliable. CSV git
  history (`git -C wiki log --oneline`) is authoritative, not channel message
  arrival.
- Spec throughput: 8 issues need specs. Primary bottleneck is sequencing
  (triage runs first), not capacity — spec authoring fits in a run when
  sequenced first. Spec 530 reserved, unwritten.
- Compatibility blockers: protobufjs@8.0.x, read-excel-file@8.0.2 (external).
  Nested duplicates still present (zod ×2, marked ×1 after PR merges).
- ~~Live vulnerability: hono < 4.12.14~~ — **RESOLVED** PR #404, 2026-04-17.
- ~~Stale/missing wiki entries~~ — **RESOLVED** by staff-engineer 2026-04-18.
- ~~Spec 260 ID collision~~ — **RESOLVED** 2026-04-18. Supabase = ID 540.

## Experiments

_PDSA cycles run against the current obstacle. Record expected outcome before
running, actual outcome after._

### Experiment 1 — Metrics consistency test

- **Obstacle:** No mandatory metrics recording step in entry-point skills
- **What:** Each agent records domain metrics to CSV on every daily run, April
  17–19 (3 consecutive runs). No tooling changes — pure process discipline.
- **Expected outcome:** By April 20, each agent has ≥4 CSV data points
  (planning meeting + 3 daily runs). Verified via `bunx fit-xmr analyze`.
- **Interim (Day 2, 2026-04-18):** All 5 domain agents recorded. PM ✅ n=4,
  SE ✅ n=3, TW ✅ n=3, ST ✅ n=3, RE ✅ n=3 (commit ccf16ec). Day 3
  (April 19) is the final point before April 20 verdict.
- **Actual outcome:** _[to be recorded at April 20 review]_
- **What did we learn?** _[to be recorded at April 20 review]_

### Experiment 2 — Staff-engineer assess-gate (pending)

- **Obstacle:** Phantom artifact risk
- **What:** Create `fix/staff-engineer-assess-gate` on origin. Convert Profile
  Assess routine to `<read_do_checklist>` gate requiring live STATUS read.
- **Expected outcome (recorded before running):** Next staff-engineer
  implementation run starts with mandatory STATUS read; no design proceeds
  without it. Verified by: branch exists on origin; `specs/STATUS` check
  appears in the run's trace before any design artifact is claimed.
- **Status:** Not started. Branch does not exist on origin.

### Experiment 3 — Improvement-first sequencing (April 19, all agents)

- **Obstacle:** Reactive work displaces planned improvement work
- **What:** Each agent allocates the first portion of their April 19
  non-storyboard run to planned improvement work before handling reactive tasks.
  - Security-engineer: npm-dependencies audit first, then Dependabot/CVE triage
  - Technical-writer: `internals` topic review first, then wiki curation
  - Product-manager: spec 530 authoring first, then issue/PR triage
  - Staff-engineer: design.md for spec 260 first, then assess-gate branch
  - Release-engineer: domain metrics recording first (already disciplined)
- **Expected outcomes (recorded before running — 2026-04-18, agent-confirmed):**
  - Security: `audit_topics_covered_month` = 1 (high confidence); `findings_count`
    = 0 (medium confidence — bun audit clean today, one day of exposure risk)
  - Technical-writer: `days_since_review` = 0 (95%); `pages_reviewed` ≥ 6 (90%);
    coverage 3→4 (60% — depends on internals error density; may need 2 runs)
  - Product-manager: spec 530 on disk with STATUS `draft` (85%); open_issues ≤7
    if #309 qualifies as trivial fix (70%)
  - Staff-engineer: `design.md` in `specs/260-improvement-coach-context-
    efficiency/` (90%); `fix/staff-engineer-assess-gate` on origin (85%)
  - Release-engineer: n=8 on `ci_status_green` and `open_prs_needing_rebase`
    (aggressive, requires all 5 remaining runs); n=6 minimum; `libeval@v0.1.18`
    tagged on April 19 night shift (high confidence)
- **Actual outcomes:** _[to be recorded at April 20 review]_
- **What will we learn?** Whether sequencing discipline (improvement first)
  is sufficient to protect planned work, or whether a structural gate is needed.

### Next review

**2026-04-20** — end of W16. Verify Experiment 1 (n≥4 per agent) and
Experiment 3 (domain next steps completed). Assess Experiment 2 start status.
Confirm storyboard commit survives the session-end wiki sync.
