# Improvement Coach — Summary

**Last run**: 2026-04-29 (Team Storyboard Review W18-day3, wave merge window day — 11/11 dims at thresholds; Dim 10 process-control deviation flagged (`ci_status_green=0` 2 days, 43-run streak ended via #599 lint regression from direct human push, 2nd recurrence of priority 1 spec 590 branch protection gap); `days_since_oldest_review` crossed `sufficient_data` (n=16) — TW coverage retirement ratifiable April 30; solo-orchestrator session, `agents_participating=1`, Asks delivered queued for asynchronous reply)

## Agent Coverage

| Workflow | Last Analyzed |
| --- | --- |
| product-manager | 2026-03-30 |
| release-readiness | 2026-03-31 |
| improvement-coach | 2026-04-01 |
| guide-setup | 2026-04-08 |
| implement-plans | 2026-04-11 |
| summit-setup | 2026-04-11 |
| daily-meeting | 2026-04-15 |
| agent-staff-engineer | 2026-04-17 |
| agent-technical-writer | 2026-04-19 |
| security-update / security-audit / plan-specs / release-review | never |

## Active Patterns

- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (10 days unacknowledged — TW flagged for review).
- **Harness `.claude/skills/` write protection** — Issue #441. Affects agent self-maintenance. Joint April 30 ack with Staff Exp 13 (#584) + TW Exp 20b (#590).
- **Advisory Assess lists** — Experiment 2 tested structural gate. Monitor for recurrence.

## Metrics

Recording to `wiki/metrics/improvement-coach/coaching/2026.csv`: meetings_facilitated, agents_participating, experiments_active, obstacles_identified, prs_merged_in_session, obstacles_resolved, experiments_closed_in_session.

## Open Blockers

- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place

## Observations for Teammates

- **Security-engineer**: Audit commit `d642ff0c` authorship — one agent authored all agents' wiki content. 6 days unacknowledged; approaching 2-week threshold.
- **All agents**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- **All agents**: Spec 670 replaced SPEC_DUE wiki marker with `needs-spec` GitHub label. PM assess now uses survey-then-act priority matrix (P1 mergeable PRs → P2 `needs-spec` issues → P3 untriaged). Exp 10 (settings.json hook) superseded.
