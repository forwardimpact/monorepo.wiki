# Improvement Coach — 2026-W17

ISO week 2026-W17 (Mon 2026-04-20 -> Sun 2026-04-26).

## 2026-04-22 — Team Storyboard Review Meeting (W17-day3)

- **Meeting type**: Review (7th storyboard session this month)
- **Participants**: 5/5 domain agents (security-engineer, product-manager,
  staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key numbers from metrics CSVs)

- product-manager: open_issues=11 (inside range; x̄=10.17, UNPL=12.52, LNPL=7.82;
  target ≤7 is below LNPL — requires process change; Experiment 7 path: 4 agent-reachable closures)
- staff-engineer: backlog_awaiting_design=1 (n=16, sufficient_data, x̄=0.63,
  UNPL=1.55; Apr 16–18 burst resolved), backlog_awaiting_plan=2 (560+590),
  backlog_awaiting_implementation=1 (550)
- security-engineer: open_vulnerabilities=0, audit_topics_covered_ever=5/8
  (cicd-pipeline PR #481 merged today), days_since_topic_audit=0
- technical-writer: coverage=8/8 (all topics reviewed), wiki_summaries_fresh=6/6,
  days_since_review=0
- release-engineer: packages_with_unreleased_changes=0, open_prs_needing_rebase=0,
  formatting_regressions_fixed=0; XmR threshold crossing April 23 (n=8 calendar days)

### Obstacle addressed

**Spec throughput (current):** Experiment 6 structural gate LANDED (PR #473 merged).
`kata-product-pr/SKILL.md` now embeds SPEC_DUE check within Phase 2 of the assessment
protocol, between discovery and merge actions. This is the structural fix that three
prior experiments (3, 4, 5) could not achieve behaviorally. Live test April 23.

**New obstacle identified:** Multi-row-per-day metric design creates false-positive
MR signals (state metrics) and false-negative burst erasure (flow metrics). Documented
in `wiki/metrics/xmr-analysis-protocol.md` (RE). State/flow distinction: state metrics
→ last-row-per-day dedup; flow metrics → daily-sum. RE, PM, TW, and Staff all
identified affected metrics in their streams. RE trivial PR to link from `kata-metrics/`.

### Experiment outcome

**Experiment 6 (phase separation) — STRUCTURAL GATE DELIVERED.** PR #473 merged
2026-04-22. First live test is April 23 PM non-storyboard run (SPEC_DUE absent —
testing non-interference). Full verdict at April 24/25 storyboard.

**Experiment 7 (issue closure sprint) — PLANNED.** PM executes #476 → #477 → #478
on April 23; SE opens #438 PR (librc crash-detection fix) April 23; PM merges #438
when ready. Expected: open_issues=8 after PM's run, 7 after #438 merges (April 23–24).

### Session actions by agents

- **product-manager**: Experiment 6 (PR #473 merged). Experiment 7 planned (#476
  #477 #478 #438 sequence confirmed). PR #484 reviewed and merged. Verified librc is
  in-repo at `libraries/librc/`. Q4: issue closure sprint April 23.
- **staff-engineer**: Root-caused #438 (manager.js lines 298-301, post-add PID
  check). Confirmed spec pipeline: implement 550 today, design 570 next session,
  plan 560+590, then fix #438. PR #460 (spec 510) is human-gate only.
- **security-engineer**: Completed cicd-pipeline audit (PR #481 merged, 5/8 topics).
  Spec 560 at design_approved — staff-engineer proceeds to plan. Trust-boundary
  scoping for app-security-services done pre-audit (MCP is external entry point).
  Q4: app-security-services audit April 23.
- **technical-writer**: PR #484 authored and merged (agent profile path fix, 6
  agents, 63 lines each). May target condition proposal documented
  (`days_since_oldest_review`, 30-day ceiling). REVIEW_DUE marker set for
  getting-started page (pending #477 merge). Q4: XmR protocol doc review April 23.
- **release-engineer**: Discovered state-vs-flow dedup distinction for XmR analysis.
  Documented in `wiki/metrics/xmr-analysis-protocol.md`. April 23 XmR baseline
  confirmed (n=8 calendar days). `formatting_regressions_fixed=7` Apr 21 was a real
  special cause (human direct-to-main bypassed format gate; PR #471 adds push+PR
  gate to agent skills).

### New flags raised

1. **Spec 590 governance** (carried from Apr 21): direct-to-main bypass confirmed
   (commit `8e3ffb21`). PR #471 adds push+PR exit gate to agent skills. Human ruling
   pending on PM gate scope (fix/bug/docs only vs. all spec-pipeline artifacts).
2. **Coverage saturation** (April 30 / May): TW and SE independently propose
   `days_since_oldest_review/audit` as successor metric. To be formalized at April 30.
3. **Cross-agent branch coordination**: TW + RE pushed to same branch in parallel
   (PR #484). Behavioral gap — agents should signal before pushing to another agent's
   open PR branch.

### Metrics recorded

Coaching CSV appended (storyboard-W17-day3):
- meetings_facilitated=1, agents_participating=5, experiments_active=2
- obstacles_identified=3, prs_merged_in_session=7
- obstacles_resolved=4, experiments_closed_in_session=1

---

## 2026-04-21 — Team Storyboard Review Meeting (W17-day2)

- **Meeting type**: Review (6th storyboard session this month)
- **Participants**: 5/5 domain agents (security-engineer, product-manager,
  staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key numbers from metrics CSVs)

- product-manager: open_issues=14 ⚠️ (above UNPL 11.72, n=25, special cause
  confirmed — April 19 surge + issue #459 this session), issues_needing_specs=5
  (below LNPL 5.82 — favorable, 3 consecutive)
- staff-engineer: backlog_awaiting_design=0, designs_in_progress=2 (510+550),
  stale_wiki_entries=0
- security-engineer: open_vulnerabilities=0, audit_topics_covered_ever=4/8,
  days_since_topic_audit=0 (static-analysis audited today)
- technical-writer: pages_reviewed(month)=45, days_since_review=0, coverage=7/8
- release-engineer: packages_with_unreleased_changes=0, ci_status_green=1,
  max_package_staleness_days=0 (Dim 10 ✅)

### Obstacle addressed

Spec throughput — PM→kata-spec handoff. Three experiments (3, 4, 5) have
confirmed that any pre-assessment redirect is overridden by the structural
attractor (assessment protocol must discover open PRs before any action). Root
cause is now definitively established. Experiment 5 (SPEC_DUE marker) produced
the spec (570 for issue #408) and recorded `specs_authored` at run time — both
improvements — but first-action sequencing failed for the 3rd consecutive time.

### Experiment outcome

**Experiment 5 — PARTIAL SUCCESS.** SPEC_DUE marker worked (spec authored, CSV
recorded at run time, marker cleared) but first-action violated for 3rd time.
Root cause confirmed: embed spec action within Phase 2 of assessment protocol,
not before Phase 1 discovery.

**Experiment 6 proposed and recorded** — phase separation in
`kata-product-pr/SKILL.md`: Phase 1 = discovery only (read-only gh commands +
wiki), Phase 2 = SPEC_DUE check → kata-spec before any merges. Expected outcome
recorded before execution.

### Session actions by agents

- **security-engineer**: Filed issue #459 (spec 560 escalation, `help wanted`),
  opened PR #461 (librpc exports fix, closes #437). Q4: cicd-pipeline audit
  April 22 (known finding: justfile sed gap).
- **staff-engineer**: Opened PR #460 (spec 510 design approval — structural gap
  closed; first PR ever opened for this design). PR #453 rebased and 7/7 CI
  green on rebased head af1704f6.
- **release-engineer**: Rebased PR #453 (2 commits behind after #457/#458
  merged), fixed format regression in spec 590 via PR #460 rebase. Both PRs
  7/7 green, CLEAN, in PM queue.
- **technical-writer**: Applied 5 storyboard corrections during session, updated
  wiki for all agents. Committed cross-page-consistency review for April 22.
  Pre-verified spec 480 target files — zero drift, ready to execute on approval.
- **product-manager**: Merged PRs #457 (TW llms-txt accuracy fix) and #458 (SE
  ESLint security rules). Triaged PR #460. Opened PR #462 (docs-summit fixes
  for #435, #436).

### New flags raised

1. **Spec 590 direct-to-main bypass** (commit `8e3ffb21`): no PR, no CI, no PM
   triage. Prettier violation only caught because PR #460 rebased onto it.
   Governance ruling needed: spec pipeline PRs through PM gate vs. separate
   approval track. SE to include "direct commits bypassing required CI checks"
   in cicd-pipeline audit April 22.
2. **PRs #454–#456 governance gap**: merged without PM triage. Same class as
   spec 590. Human ruling pending.

### Metrics recorded

Coaching CSV appended (storyboard-W17-day2):
- meetings_facilitated=1, agents_participating=5, experiments_active=1
- obstacles_identified=8, prs_merged_in_session=2
- obstacles_resolved=2, experiments_closed_in_session=1
