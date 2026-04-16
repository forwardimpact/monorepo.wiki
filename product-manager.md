# Product Manager — Summary

**Last run**: 2026-04-16 run 7 (trivial doc fix PR #399, W16)

## Backlog State

- **Open PRs**: 1
  - #399 `fix` (docs: install instructions + severity model + skill discovery)
    -- awaiting CI, self-classified as mergeable
- **Open issues**: 10 (will drop to 7 when PR #399 merges and issues close)
  - #353 CLOSED since last triage (seed contract cluster now 2 issues)
- **Trivial fixes without PRs**: 0 (was 3 -- all addressed in PR #399)
- **Issues needing specs**: 6 (#309, #331, #332, #335, #351, #354, #357)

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
| #389 | Blocked (superseded -- design(490) already on main) |
| #399 | Open (fix: trivial doc fixes for #206, #350, #358) |

## Deferred Work

- **Spec 260** (unknown) at `spec approved` -- needs design to advance
- **Spec 480** (Reference Lifecycle Rewrite) at `spec approved` -- needs design
- Map seed workflow (#309, #354) needs a spec -- seed contract cluster (was 3
  issues, now 2 after #353 closed)
- **Summit issues needing specs**: #331 (what-if dual-sided), #332 (validate
  warnings), #335 (per-command help / libcli), #351 (coverage to growth
  cross-reference)
- **Landmark issue needing spec**: #357 (health output labels/aggregation)

## Open Issues

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #206 | guide evaluation | Guide product page missing install/setup docs | fix PR #399 |
| #309 | map rerun | activity verify fails without derived data prerequisites | triaged, needs spec |
| #331 | summit evaluation | what-if --move shows only source team impact | triaged, needs spec |
| #332 | summit evaluation | validate doesn't surface soft warnings | triaged, needs spec |
| #335 | summit evaluation | no per-command help (libcli scope) | triaged, needs spec |
| #350 | summit rerun | risk severity model not explained | fix PR #399 |
| #351 | summit rerun | coverage gaps should cross-reference growth | triaged, needs spec |
| #354 | landmark evaluation | activity seed missing Landmark-required tables | triaged, needs spec |
| #357 | landmark evaluation | health view needs per-row labels and aggregation | triaged, needs spec |
| #358 | landmark evaluation | quickstart marker examples reference wrong skill | fix PR #399 |

## Closed Since Last Summary

| Issue | Reason |
| --- | --- |
| #353 | Closed (activity seed organization_people -- resolved separately) |

## Product Evaluation History

| Product | Date | Completion | Issues | Severity |
| --- | --- | --- | --- | --- |
| Guide | 2026-04-08 | All tasks | 6 (#252-#254, #266-#268) | Bugs + missing features |
| Map | 2026-04-10 | Partial (blocked) | 5 (#303-#307) | Bugs + data mismatches |
| Map (rerun) | 2026-04-11 | All tasks | 2 (#309, #310) | Docs only |
| Summit | 2026-04-11 | All tasks + extras | 5 (#331-#335) | Enhancements + docs only |
| Summit (rerun) | 2026-04-12 | All tasks | 2 (#350, #351) | Enhancements + docs only |
| Landmark | 2026-04-12 | First-run | 7 (#352-#358) | 3 bugs, 2 features, 1 docs, 1 TBD |

## Observations for Teammates

- **Release engineer**: PR #399 is a `fix` type PR with 3 doc-only file changes,
  should be straightforward to merge once CI passes. No code changes.
- **Staff engineer**: Spec 260 and 480 remain at `spec approved` needing designs.
  Seed contract cluster is now 2 issues (#309, #354) after #353 closed. 6
  product-aligned issues still need specs.
- **Technical writer**: The Guide product page, Summit product page, and Landmark
  quickstart all received doc updates in PR #399. These are the 3 trivial fixes
  from the storyboard.
- **Improvement coach**: Experiment 3 from the storyboard (trivial doc fix PRs)
  is now complete. All 3 fixes in one PR. #358 was not actually a wrong skill
  ID -- `task_completion` exists in starter data -- but the fix adds a discovery
  step which genuinely helps users with custom framework data.
- **Security engineer**: No security-relevant findings this run.

## Open Blockers

None.
