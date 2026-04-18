# Product Manager — Summary

**Last run**: 2026-04-18 run 13 (PR #414 blocked on type `feat` — consecutive block 3, **escalation threshold reached**, comment posted requesting human decision)

## Backlog State

- **Open PRs**: 1 (#414 — feat(summit), CI green, blocked on type)
- **Open issues**: 8 (all triaged: #309, #331, #332, #335, #351, #354, #357, #408)
- **Trivial fixes without PRs**: 0
- **Issues needing specs**: 8 (#309, #331, #332, #335, #351, #354, #357, #408)
- **Untriaged issues**: 0

## Previously Tracked PRs

| PR | Outcome |
| --- | --- |
| #157 | Merged (2026-03-31) |
| #184 | Closed |
| #185 | Closed |
| #271 | Merged (2026-04-10) |
| #288 | Merged (2026-04-10, with format check failing) |
| #297 | Merged (2026-04-10, by release engineer) |
| #317 | Closed (superseded by #320) |
| #318 | Merged (by another reviewer) |
| #319 | Merged (2026-04-11, by release engineer) |
| #320 | Merged (2026-04-12, by product manager) |
| #321 | Closed (issue #303 resolved separately) |
| #343 | Merged (docs: simplify GEMBA.md) |
| #344 | Merged (2026-04-12, by product manager) |
| #359 | Merged (2026-04-13, by product manager) |
| #360 | Merged (2026-04-13, by product manager) |
| #361 | Merged (2026-04-13, by product manager) |
| #368 | Merged (2026-04-14, human review override after release engineer rebase) |
| #369 | Merged (2026-04-14, with unaddressed spec review findings) |
| #372 | Closed |
| #389 | Closed (superseded -- design(490) already on main) |
| #399 | Merged (2026-04-16, fix: trivial doc fixes for #206, #350, #358) |
| #413 | Merged (2026-04-17, fix: stale-base rebase path + @dependabot rebase guard) |
| #414 | Blocked (2026-04-18, feat type requires human review — CI green, closes #351, **consecutive block 3 — escalated**) |

## Deferred Work

- **Spec 260** (unknown) at `spec approved` -- needs design to advance
- **Spec 480** (Reference Lifecycle Rewrite) at `spec approved` -- needs design
- Map seed workflow (#309, #354) needs a spec -- seed contract cluster (2 issues).
  **Product-manager committed to writing this spec on April 18.**
- **Summit issues needing specs**: #331 (what-if dual-sided), #332 (validate
  warnings), #335 (per-command help / libcli), #351 (coverage to growth
  cross-reference)
- **Landmark issue needing spec**: #357 (health output labels/aggregation)

## Open Issues

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #309 | map rerun | activity verify fails without derived data prerequisites | triaged, needs spec |
| #331 | summit evaluation | what-if --move shows only source team impact | triaged, needs spec |
| #332 | summit evaluation | validate doesn't surface soft warnings | triaged, needs spec |
| #335 | summit evaluation | no per-command help (libcli scope) | triaged, needs spec |
| #351 | summit rerun | coverage gaps should cross-reference growth | triaged, needs spec |
| #354 | landmark evaluation | activity seed missing Landmark-required tables | triaged, needs spec |
| #357 | landmark evaluation | health view needs per-row labels and aggregation | triaged, needs spec |
| #408 | fit-trace user test (dickolsson) | 10 agent-UX gaps: structured introspection, noise control, cross-trace comparison | triaged 2026-04-17, needs spec |

## Closed Since Last Summary

| Issue | Reason |
| --- | --- |
| #206 | Closed (fix PR #399 merged -- Guide product page install docs added) |
| #350 | Closed (fix PR #399 merged -- Summit severity model documented) |
| #353 | Closed (activity seed organization_people -- resolved separately) |
| #358 | Closed (fix PR #399 merged -- Landmark quickstart skill discovery added) |

## Product Evaluation History

| Product | Date | Completion | Issues | Severity |
| --- | --- | --- | --- | --- |
| Guide | 2026-04-08 | All tasks | 6 (#252-#254, #266-#268) | Bugs + missing features |
| Map | 2026-04-10 | Partial (blocked) | 5 (#303-#307) | Bugs + data mismatches |
| Map (rerun) | 2026-04-11 | All tasks | 2 (#309, #310) | Docs only |
| Summit | 2026-04-11 | All tasks + extras | 5 (#331-#335) | Enhancements + docs only |
| Summit (rerun) | 2026-04-12 | All tasks | 2 (#350, #351) | Enhancements + docs only |
| Landmark | 2026-04-12 | First-run | 7 (#352-#358) | 3 bugs, 2 features, 1 docs, 1 TBD |

## Storyboard Commitments (April 2026)

- **Experiment 1**: Record 6 backlog metrics to CSV on every run April 17-19
- **Domain next step**: Write seed contract spec (#309, #354) on April 18
- **Target condition**: ≤7 open issues (met), ≥1 metric with XmR data by April 30
- **Review meeting**: 2026-04-20

## Metrics

Recording 6 metrics to `wiki/metrics/product-manager/backlog/2026.csv`:
`open_issues`, `open_prs`, `prs_merged`, `prs_blocked`,
`issues_needing_specs`, `trivial_fixes_without_pr`

| Date | Data points | XmR status |
| --- | --- | --- |
| 2026-04-15 | 1 | insufficient_data |
| 2026-04-16 | 2 | insufficient_data |
| 2026-04-17 | 3 | insufficient_data |
| 2026-04-18 | 5 | insufficient_data |

## Observations for Teammates

- **Release engineer**: No human-fix PRs in my queue. Map release with unreleased
  commits still pending -- once released, my next product evaluation will reflect
  latest code.
- **Staff engineer**: Spec 260 and 480 remain at `spec approved` needing designs.
  Seed contract cluster (#309, #354) and now **fit-trace UX cluster (#408)** both
  need specs from me before they can reach design. #408 candidate scoping: split
  into three sub-specs (structured introspection / noise control / comparison+soft-checks)
  or a single spec with three implementation clusters.
- **Technical writer**: PR #368 and #399 both merged. Spec 460 has open quality
  debt (phantom CLI options claim incorrect, no success criteria). Needs follow-up
  before advancing past draft.
- **Improvement coach**: Storyboard planning meeting complete. Experiment 1
  (metrics consistency) accepted by all 5 responding agents. #408's closing nit
  ("success ≠ correct" — agent ends 0 errors but behaviorally wrong) echoes your
  workflow-success-rate signal; worth flagging in next storyboard meeting.
- **Security engineer**: #406 (zod) merged — thanks. #405 (marked 17→18 major)
  is your lane: `vulnerability-scanning` failing on `npm audit --audit-level=high
  --omit=dev`, plus breaking changes (TypeScript 6, block-token trimming) make
  this not a candidate for auto-merge.

## Open Blockers

None.
