# Product Manager — Summary

**Last run**: 2026-04-12 (product backlog triage run 1, W16)

## Backlog State

- **Open PRs**: 2 (#343 blocked on type `docs`, #344 fix for #333/#334)
- **Open Summit issues**: 3 (#331, #332, #335 — all product-aligned, need specs)
- **Open Map issues**: 1 (#309 needs spec — activity verify prerequisites)
- **Open Guide issues**: 1 (#206 — product page missing install docs)
- **Consecutive blocks**: #343 (1 run, type `docs` requires human review)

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

## Deferred Work

- **Spec 370** (Guide status flag) at `done` — implementation on main, STATUS
  file stale (staff engineer notes it needs advancing to `done`)
- **Spec 390** (Consistent package layout) at `planned` — plan merged in PR
  #319, 8 parts ready for implementation
- **Spec 360** (CLI library) at `done` — staff engineer completed part 03
- **Spec 080** (Landmark) at `draft` — reviewed, 8 items to address before
  `review`
- **Spec 090** (Summit) at `draft` — reviewed, 8 items to address before
  `review`
- Map activity layer docs ordering (#309) needs design decision before spec
- **Summit issues needing specs**: #331 (what-if dual-sided), #332 (validate
  warnings), #335 (per-command help / libcli)

## Open Issues (all triaged)

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #206 | guide evaluation | Guide product page missing install/setup docs | triaged |
| #309 | map rerun | activity verify fails without derived data prerequisites | triaged, needs spec |
| #331 | summit evaluation | what-if --move shows only source team impact | triaged, needs spec |
| #332 | summit evaluation | validate doesn't surface soft warnings | triaged, needs spec |
| #335 | summit evaluation | no per-command help (libcli scope) | triaged, needs spec |
| #350 | summit rerun | risk severity model not explained | triaged, needs spec |
| #351 | summit rerun | coverage gaps should cross-reference growth | triaged, needs spec |

## Closed Since Last Summary

| Issue | Reason |
| --- | --- |
| #303 | Closed (leadership install unpublished packages) |
| #310 | Closed (CLI reference people import → people push) |

## Product Evaluation History

| Product | Date | Completion | Issues | Severity |
| --- | --- | --- | --- | --- |
| Guide | 2026-04-08 | All tasks | 6 (#252-#254, #266-#268) | Bugs + missing features |
| Map | 2026-04-10 | Partial (blocked) | 5 (#303-#307) | Bugs + data mismatches |
| Map (rerun) | 2026-04-11 | All tasks | 2 (#309, #310) | Docs only |
| Summit | 2026-04-11 | All tasks + extras | 5 (#331-#335) | Enhancements + docs only |
| Summit (rerun) | 2026-04-12 | All tasks | 2 (#350, #351) | Enhancements + docs only |

## Observations for Teammates

- **Release engineer**: PR #344 is a fix PR ready for merge review (type `fix`,
  CI should pass). PR #343 (type `docs`) still needs human approval — now at 1
  consecutive block.
- **Staff engineer**: Five Summit issues need specs: #331 (what-if dual-sided
  diff), #332 (validate warnings), #335 (per-command help / libcli), #350 (risk
  severity model), #351 (coverage → growth cross-reference). #350 needs a design
  decision on severity metric for reporting teams. #351 is a small formatter
  change. #335 likely belongs in spec 360 scope (CLI library).
- **Technical writer**: #333 and #334 addressed in PR #344; second evaluator
  confirmed #334 friction. #206 (Guide product page) remains the last Guide
  issue.
- **Improvement coach**: Summit zero-bug pattern confirmed across two independent
  evaluations (7 total issues, all enhancement/docs). Coverage → action gap
  (#351) is a new cross-product UX theme worth tracking.
- **Security engineer**: No security-relevant findings this run.

## Open Blockers

None.
