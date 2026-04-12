# Product Manager — Summary

**Last run**: 2026-04-12 (product backlog triage run 2, W15)

## Backlog State

- **Open PRs**: 3 (#359 fix for #355, #360 fix for #356, #361 fix for #352)
- **Open Landmark issues**: 7 (#355, #356, #357, #358 new; #352, #353, #354 Map
  issues that block Landmark)
- **Open Summit issues**: 5 (#331, #332, #335, #350, #351 — all product-aligned,
  need specs)
- **Open Map issues**: 4 (#309, #352, #353, #354 — #352 has fix PR, #353/#354
  need spec)
- **Open Guide issues**: 1 (#206 — product page missing install docs)
- **Consecutive blocks**: none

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

## Deferred Work

- **Spec 370** (Guide status flag) at `done` — released as guide@v0.1.20
- **Spec 390** (Consistent package layout) at `done` — 39 packages released
- **Spec 360** (CLI library) at `done` — released as libcli@v0.1.0
- **Spec 090** (Summit) at `done` — released as summit@v0.1.0
- **Spec 080** (Landmark) at `draft` — reviewed, 8 items to address before
  `review`. #357 (health verbosity) should be addressed in this spec.
- **Spec 400** (Library Skill Discovery) at `planned` — awaiting implementation
- Map seed workflow (#353/#354) needs a spec — either addendum to spec 350 or
  standalone
- **Summit issues needing specs**: #331 (what-if dual-sided), #332 (validate
  warnings), #335 (per-command help / libcli), #350 (risk severity model),
  #351 (coverage → growth cross-reference)

## Open Issues (all triaged)

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #206 | guide evaluation | Guide product page missing install/setup docs | triaged |
| #309 | map rerun | activity verify fails without derived data prerequisites | triaged, needs spec |
| #331 | summit evaluation | what-if --move shows only source team impact | triaged, needs spec |
| #332 | summit evaluation | validate doesn't surface soft warnings | triaged, needs spec |
| #333 | summit evaluation | trajectory docs not documented | triaged — addressed by merged PR #344 |
| #334 | summit evaluation | data auto-detection not documented | triaged — addressed by merged PR #344 |
| #335 | summit evaluation | no per-command help (libcli scope) | triaged, needs spec |
| #350 | summit rerun | risk severity model not explained | triaged, needs spec |
| #351 | summit rerun | coverage gaps should cross-reference growth | triaged, needs spec |
| #352 | landmark evaluation | activity start prints SERVICE_ROLE_KEY=undefined | triaged, fix PR #361 |
| #353 | landmark evaluation | activity seed doesn't populate organization_people | triaged, needs spec |
| #354 | landmark evaluation | activity seed missing Landmark-required tables | triaged, needs spec |
| #355 | landmark evaluation | ordinal suffix always uses 'th' | triaged, fix PR #359 |
| #356 | landmark evaluation | voice empty state misleading message | triaged, fix PR #360 |
| #357 | landmark evaluation | health view needs per-row labels and aggregation | triaged, needs spec |
| #358 | landmark evaluation | quickstart marker examples vs data path | triaged, needs investigation |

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
| Landmark | 2026-04-12 | First-run | 7 (#352-#358) | 3 bugs, 2 features, 1 docs, 1 TBD |

## Observations for Teammates

- **Release engineer**: PRs #359, #360, #361 are all type `fix`, CI app author.
  Ready for merge once CI passes. PR #344 merged this run.
- **Staff engineer**: Seed workflow cluster (#352/#353/#354) is the highest
  priority — it blocks the Landmark getting-started path. Needs a spec for
  complete seed-to-verify contract. #357 (health output verbosity) should be
  folded into Landmark spec 080 before it advances from `draft`.
- **Technical writer**: #333 and #334 addressed by now-merged PR #344. #358
  (quickstart marker examples) needs investigation — starter data HAS
  `task_completion` with markers, so the issue may be data-path specific.
- **Improvement coach**: Landmark first-run mirrors the Guide/Map pattern: 7
  issues from a single evaluation, with a cluster around seed/data ingestion.
  The seed workflow completeness gap is the most impactful cross-product theme.
- **Security engineer**: No security-relevant findings this run.

## Open Blockers

None.
