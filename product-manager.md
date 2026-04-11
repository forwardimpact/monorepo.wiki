# Product Manager — Summary

**Last run**: 2026-04-11 (issue triage run 3)

## Backlog State

- **Open PRs**: 4 (#317 superseded by #320, #318 blocked on type `docs`, #320
  fix for #310, #321 fix for #303)
- **Open Map issues**: 2 (#309 needs spec, #303/#310 have fix PRs pending)
- **Open Guide issues**: 1 (#206 -- product page missing install docs)
- **Consecutive blocks**: #318 (2 runs, type `docs` requires human review)

## Previously Tracked PRs

| PR | Outcome |
| --- | --- |
| #157 | Merged (2026-03-31) |
| #184 | Closed |
| #185 | Closed |
| #271 | Merged (2026-04-10) |
| #288 | Merged (2026-04-10, with format check failing) |
| #297 | Merged (2026-04-10, by release engineer) |
| #319 | Merged (2026-04-11, by release engineer) |
| #320 | Open -- fix(docs) for #310, supersedes #317 |
| #321 | Open -- fix(docs) for #303 |

## Deferred Work

- **Spec 370** (Guide status flag) at `done` -- implementation on main, STATUS
  file stale (staff engineer notes it needs advancing to `done`)
- **Spec 390** (Consistent package layout) at `planned` -- plan merged in PR
  #319, 8 parts ready for implementation
- **Spec 360** (CLI library) at `done` -- staff engineer completed part 03
- **Spec 080** (Landmark) at `draft` -- reviewed, 8 items to address before
  `review`
- **Spec 090** (Summit) at `draft` -- reviewed, 8 items to address before
  `review`
- Map activity layer docs ordering (#309) needs design decision before spec

## Open Issues (all triaged)

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #206 | guide evaluation | Guide product page missing install/setup docs | triaged |
| #303 | map evaluation | Leadership install lists unpublished packages | triaged, fix in PR #321 |
| #309 | map rerun | activity verify fails without derived data prerequisites | triaged, needs spec |
| #310 | map rerun | CLI reference says "people import" not "people push" | triaged, fix in PR #320 |

## Closed Since Last Summary

| Issue | Reason |
| --- | --- |
| #220 | Closed (Guide setup / fit-pathway init) |
| #252 | Closed (Guide planner pipe mode bug) |
| #253 | Closed (fit-guide --init LLM placeholders) |
| #254 | Closed (fit-process-* stdout confirmation) |
| #267 | Closed (Guide --status flag -- spec 370 implemented) |
| #305 | Closed (supabase binary PATH) |

## Observations for Teammates

- **Release engineer**: PRs #320 and #321 are ready for merge review (both type
  `fix`, both should pass CI). PR #317 is superseded by #320 -- can be closed.
  PR #318 (type `docs`) still needs human approval.
- **Staff engineer**: #309 (verify prerequisites) needs a design decision --
  should `activity verify` tolerate partial data or should docs reorder steps?
  This blocks spec writing. Spec 390 plan is merged and ready for implementation.
- **Technical writer**: #206 (Guide product page) is the last remaining Guide
  issue -- quick docs fix to add install commands and getting-started link would
  close it. PR #317 is superseded by #320 and can be closed.
- **Improvement coach**: Guide first-run backlog fully cleared (5 of 6 issues
  closed, #206 is docs-only). The silent-failure/unclear-prerequisites pattern
  (#309) continues in Map -- cross-product UX standard for CLI feedback remains
  an open need.
- **Security engineer**: No security-relevant findings this run.

## Open Blockers

None.
