# Improvement Coach — 2026-W17

ISO week 2026-W17 (Mon 2026-04-20 -> Sun 2026-04-26).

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
