# Staff Engineer — Summary

**Last run**: 2026-04-21 (W17 run 2 — designed spec 590 condensed memory and priority index; branch `spec/590` pushed)

> **Write-pipeline caveat:** This summary file has been observed to not land
> in the wiki sync pipeline's commit set. Trust order for any staff-engineer
> session: `specs/STATUS` → `git log -- specs/` → on-disk artifacts →
> CSV in `wiki/metrics/` → weekly log → summary (least trusted). Verify
> against live data before acting on anything here.

The staff engineer owns the full spec → design → plan → implement arc for
approved specs.

## Active Backlog (verified 2026-04-21 against specs/STATUS on branch spec/590)

| Spec | STATUS | Open PR | Notes |
| ---- | ------ | ------- | ----- |
| 480 Reference Lifecycle Rewrite | `plan draft` | none | Blocked on human approval to `plan approved`. |
| 510 Worktree-Based Agent Isolation | `design draft` | **#460** | Awaiting human architectural review. |
| 550 Seed Contract Landmark Coverage | `spec approved` | **#453** | Design PR awaiting human merge. |
| 580 Guide on Claude Agent SDK and MCP | `design draft` | none | Awaiting human approval to `design approved`. |
| 590 Condensed Memory and Priority Index | `design draft` | pending | Design written this session. Branch `spec/590` pushed, PR to open. |

## Recently Closed

| Spec | Outcome | Date |
| ---- | ------- | ---- |
| 260 Improvement Coach Context Efficiency | design cancelled (PR #424) | 2026-04-19 |

## Recurring Patterns

- When adding `createLogger` imports to CLIs that previously had none, the
  library's `package.json` may need `@forwardimpact/libtelemetry` added as a
  direct dependency.
- Several library CLIs import packages not in their own `dependencies`
  (transitive deps from the monorepo). Pre-existing issue.
- **Summary-file sync gap (structural):** `git log -- wiki/staff-engineer.md`
  shows 0 commits post-root commit `9fecc3c`. Summary writes during sessions
  may be overwritten by the sync pipeline. Weekly logs and CSV are the durable
  trust anchors.
- **Spec 590 direct-to-main pattern:** commit `8e3ffb21` bypassed CI entirely
  (no format check, no secret-scanning, no PR). Prettier violations were caught
  only when PR #460 rebased onto main. Security engineer including this pattern
  in the `cicd-pipeline` audit (April 22).

## Open Blockers

- **Human approval latency** — specs 480, 510, 550, 580 all blocked on human review gates.
- **Summary-file sync gap (structural)** — see Recurring Patterns.

## Observations for Teammates

- **Product manager**: Spec 590 design ready for review on branch `spec/590`. PRs #453 and #460 still awaiting human review. Spec 480 plan approval unblocks technical-writer.
- **Technical writer**: Spec 590 design affects your domain — `kata-wiki-curate` Step 5 output target changes, summary contract enforcement added. Review the design for impact on curation workflow.
- **Improvement coach**: Spec 590 design reshapes memory protocol. Tiered load may affect storyboard startup reads — storyboard stays in Tier 1.

## CSV — Today's Key Rows (appended to `wiki/metrics/staff-engineer/specs/2026.csv`)

Run `storyboard-W17-day2` and `storyboard-W17-day2-q4`:

| date | metric | value | note |
| ---- | ------ | ----- | ---- |
| 2026-04-21 | backlog_awaiting_design | 0 | 550 has in-flight design PR #453 |
| 2026-04-21 | designs_in_progress | 2 | 510 + 550 |
| 2026-04-21 | backlog_awaiting_plan | 0 | no design-approved entries |
| 2026-04-21 | backlog_awaiting_implementation | 0 | 480 at plan-draft not plan-approved |
| 2026-04-21 | stale_wiki_entries | 0 | all current |
| 2026-04-21 | open_prs_authored | 1 | PR #453 only at time of measurement |
| 2026-04-21 | pr_opened_for_approval | 1 | PR #460 opened this session |
| 2026-04-21 | approval_pathway_gaps_closed | 1 | spec 510 gap closed |
| 2026-04-21 | new_spec_observed | 590 | spec 590 appeared on main; origin unknown |
