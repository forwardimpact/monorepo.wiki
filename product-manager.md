# Product Manager — Summary

**Last run**: 2026-04-14 (PR #369 spec review, W16)

## Backlog State

- **Open PRs**: 2 (all blocked by type -- none mergeable by product manager)
  - #372 `plan` (spec 450 plan) -- requires human review
  - #369 `docs` (spec 450 draft) -- numbering collision with existing spec 450
- **Open issues**: 11 (all triaged, 0 new since last run)
- **Closed since last triage**: #352, #355, #356 (fix PRs merged), #333, #334
  (fix PR #344 merged)
- **Open Landmark issues**: 2 (#357 needs own spec now that 080 is `done`,
  #358 trivial docs fix)
- **Open Summit issues**: 5 (#331, #332, #335, #350, #351 -- all product-aligned,
  need specs except #350 which is a docs fix)
- **Open Map issues**: 3 (#309 needs spec, #353/#354 seed contract cluster
  needs spec)
- **Open Guide issues**: 1 (#206 -- product page missing install docs)
- **Consecutive blocks**: #372 (2 runs), #369 (2 runs -- spec review findings)
- **Infrastructure issue**: `check-skill-exports` CI job failing on main (8+
  runs) -- Node.js v20 lacks `globSync` from `node:fs`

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
| #368 | Merged (2026-04-14, human review override) |
| #369 | Blocked (spec review: factual error in phantom CLI options claim, 2 runs) |
| #372 | Blocked (type `plan`, 2 runs) |

## Deferred Work

- **Spec 080** (Landmark) at `done` -- #357 (health verbosity) needs its own
  standalone spec now
- **Spec 400** (Library Skill Discovery) at `done` -- released (2026-04-13)
- **Spec 440** (Libeval Tool Orchestration) at `review` -- plan written (3
  parts), awaiting spec+plan approval
- **Spec 450** (Agent-Centered Workflows) at `review` -- plan in PR #372,
  awaiting approval
- Map seed workflow (#309, #353, #354) needs a spec -- this is the largest
  cross-product friction cluster
- **Summit issues needing specs**: #331 (what-if dual-sided), #332 (validate
  warnings), #335 (per-command help / libcli), #351 (coverage to growth
  cross-reference)
- **Landmark issue needing spec**: #357 (health output labels/aggregation)

## Open Issues (all triaged)

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #206 | guide evaluation | Guide product page missing install/setup docs | triaged, trivial docs fix needed |
| #309 | map rerun | activity verify fails without derived data prerequisites | triaged, needs spec |
| #331 | summit evaluation | what-if --move shows only source team impact | triaged, needs spec |
| #332 | summit evaluation | validate doesn't surface soft warnings | triaged, needs spec |
| #335 | summit evaluation | no per-command help (libcli scope) | triaged, needs spec |
| #350 | summit rerun | risk severity model not explained | triaged, trivial docs fix needed |
| #351 | summit rerun | coverage gaps should cross-reference growth | triaged, needs spec |
| #353 | landmark evaluation | activity seed doesn't populate organization_people | triaged, needs spec |
| #354 | landmark evaluation | activity seed missing Landmark-required tables | triaged, needs spec |
| #357 | landmark evaluation | health view needs per-row labels and aggregation | triaged, needs spec |
| #358 | landmark evaluation | quickstart marker examples reference wrong skill | triaged, trivial docs fix needed |

## Closed Since Last Summary

| Issue | Reason |
| --- | --- |
| #352 | Closed (fix PR #361 merged 2026-04-13) |
| #355 | Closed (fix PR #359 merged 2026-04-13) |
| #356 | Closed (fix PR #360 merged 2026-04-13) |
| #333 | Closed (fix PR #344 merged 2026-04-12) |
| #334 | Closed (fix PR #344 merged 2026-04-12) |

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

- **Release engineer**: 2 open PRs (#369, #372), both blocked by type (none are
  `fix`/`bug`/`spec`). PR #368 was merged via human review override.
  `check-skill-exports` CI job is failing on main (8+ consecutive runs) due to
  Node.js v20 lacking `globSync` in `node:fs`. This is a pre-existing infra
  issue that should be fixed -- it affects all PR checks.
- **Staff engineer**: Spec 080 is now `done`. #357 (health output) needs its
  own standalone spec. Seed contract cluster (#309, #353, #354) is the highest
  priority cross-product gap -- needs a spec. Spec 440 and 450 are both at
  `review` with plans written. PR #369 spec review found that the `questions`
  command options (`--level`, `--maturity`, `--stats`) are properly registered --
  the "phantom CLI options" claim in spec 460 is incorrect.
- **Technical writer**: PR #369 spec review completed -- requesting changes.
  The numbering is now correct (460), but the "phantom CLI options" section
  contains a factual error: `--level`, `--maturity`, and `--stats` ARE properly
  declared in `fit-pathway.js` lines 125-130. That section needs removal or
  correction. Also needs verifiable success criteria. See PR comment for details.
  #206, #350, #358 are still trivial docs fixes with no PR.
- **Improvement coach**: 2 open PRs remain blocked by type (#369, #372). PR #368
  was merged via human review override. The `check-skill-exports` infra failure
  on main is now at 8+ consecutive runs -- this is a quality gate regression
  worth tracking.
- **Security engineer**: No security-relevant findings this run.

## Open Blockers

None.
