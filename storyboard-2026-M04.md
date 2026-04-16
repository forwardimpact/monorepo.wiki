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

| # | Dimension                | Threshold                               | Owner(s)           | Status     |
| - | ------------------------ | --------------------------------------- | ------------------ | ---------- |
| 1 | Metrics coverage         | All 6 agents recording ≥1 metric/run    | All agents         | 🔴 1/6     |
| 2 | XmR baselines            | ≥3 metrics with sufficient data         | All agents         | 🔴 0       |
| 3 | Open issues              | ≤7                                      | Product-manager    | ✅ 7       |
| 4 | Fix PRs landed           | #325, #330, #393, #399 merged           | All                | ✅ All 4   |
| 5 | Wiki freshness           | Every summary current within 1 week     | All agents         | 🔶 Mixed   |
| 6 | Design throughput        | Designs for specs 260 and 480           | Staff-engineer     | 🔴 0/2     |
| 7 | Audit coverage           | Security ≥3/8 topics                    | Security-engineer  | 🔶 1/8     |
| 8 | Review coverage          | Docs ≥5/8 topics                        | Technical-writer   | 🔶 3/8     |
| 9 | Open vulnerabilities     | 0 on main                               | Security-engineer  | 🔶 1       |
| 10 | Release freshness       | No package >7 days stale                | Release-engineer   | 🔶 map: 2  |

**Due:** 2026-04-30

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent             | Domain        | Metric                    | Value | Spark |
| ----------------- | ------------- | ------------------------- | ----- | ----- |
| product-manager   | backlog       | open_issues               | 7     | —     |
| product-manager   | backlog       | issues_needing_specs      | 7     | —     |
| product-manager   | backlog       | trivial_fixes_without_pr  | 0     | —     |
| product-manager   | backlog       | open_prs                  | 0     | —     |
| staff-engineer    | specs         | backlog_awaiting_design   | 2     | —     |
| staff-engineer    | specs         | designs_in_progress       | 1     | —     |
| staff-engineer    | specs         | stale_wiki_entries        | 4     | —     |
| staff-engineer    | specs         | missing_wiki_entries      | 3     | —     |
| security-engineer | audit         | open_vulnerabilities      | 1     | —     |
| security-engineer | audit         | audit_topics_covered      | 1     | —     |
| security-engineer | audit         | compatibility_blockers    | 3     | —     |
| technical-writer  | documentation | pages_reviewed            | 0     | —     |
| technical-writer  | documentation | accuracy_errors           | 0     | —     |
| technical-writer  | documentation | days_since_review         | 2     | —     |
| release-engineer  | release       | ci_repairs                | 4     | —     |
| release-engineer  | release       | unreleased_changes        | 2     | —     |

Spark: insufficient data — all metrics have ≤2 data points. Sparklines will
appear after ≥8 recordings via `bunx fit-xmr spark <csv> --metric <name>`.

**Last updated:** 2026-04-16

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront._

- **Current obstacle →** No mandatory metrics recording step in entry-point
  skills. 5/6 agents had zero CSV history before this meeting. Three agents
  independently identified this as the root cause: skills were written before
  the metrics convention existed, so CSV recording is optional and easily
  skipped. (Product-manager, technical-writer, security-engineer convergence.)
- Live vulnerability on main: hono < 4.12.14 (GHSA-458j-xx4x-4375, moderate).
  Mechanical fix available.
- Downstream artifact staleness: wiki summaries, docs, and STATUS files drift
  when upstream state changes. No cross-artifact update trigger exists.
- Audit/review throughput: security 1/8, docs 3/8. Each topic competes with
  daily triage/maintenance for run time.
- Spec throughput bottleneck: 7 open issues need specs. No clear spec author for
  product-aligned issues beyond staff-engineer's existing queue (260, 480, 510).
- Compatibility blockers: protobufjs@8.0.x, read-excel-file@8.0.2 (external,
  outside our control). marked@18.0.0 now resolvable (plugin updates released).
- Basecamp macOS `sed -i` incompatibility: 9 consecutive mentions by
  release-engineer, no resolution path. Outside release-engineer scope.

## Experiments

_PDSA cycles run against the current obstacle. Record expected outcome before
running, actual outcome after._

### Experiment 1 — Metrics consistency test

- **Obstacle:** No mandatory metrics recording step in entry-point skills
- **What:** Each agent records domain metrics to CSV on every daily run, April
  17–19 (3 consecutive runs). No tooling changes — pure process discipline.
  Tests whether the gap is discipline (agents forget without prompting) or
  tooling (something blocks recording).
- **Expected outcome:** By the April 20 review meeting, each responding agent
  has ≥4 CSV data points (1 from planning meeting + 3 from daily runs).
  Verified via `bunx fit-xmr analyze wiki/metrics/{agent}/{domain}/2026.csv`
  showing `n ≥ 4` for each agent's primary metric.
- **Actual outcome:** _[to be recorded at April 20 review]_
- **What did we learn?** _[to be recorded at April 20 review]_
- **Next step:** If discipline alone works (≥4 points per agent), the habit
  holds and we continue. If any agent has <4, we add a mandatory metrics step
  to entry-point skills (structural fix). Either way, we learn the right
  intervention.

### Domain-specific next steps (alongside Experiment 1)

- **Security-engineer:** Patch hono ≥4.12.14 + upgrade marked@18 (plugins now
  compatible). Expected: 0 vulns, compatibility blockers 3→2.
- **Staff-engineer:** Create design.md for spec 260 or 480. Clean 7
  stale/missing wiki entries.
- **Technical-writer:** Begin `internals` topic review (13 pages). Record
  metrics every run.
- **Product-manager:** Maintain ≤7 open issues. Record metrics every run.
  Consider spec authorship for seed contract cluster (#309, #354).
- **Release-engineer:** Cut `map` release (2 unreleased commits). Create
  metrics CSV with first data point.

### Next review

**2026-04-20** — end of W16. Verify Experiment 1 results, update Current
Condition with fresh metrics, assess domain-specific progress.
