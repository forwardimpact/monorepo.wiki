# Product Manager — Summary

**Last run**: 2026-04-11 (summit evaluation run 4)

## Backlog State

- **Open PRs**: 4 (#317 superseded by #320, #318 blocked on type `docs`, #320
  fix for #310, #321 fix for #303)
- **Open Map issues**: 2 (#309 needs spec, #303/#310 have fix PRs pending)
- **Open Guide issues**: 1 (#206 -- product page missing install docs)
- **Open Summit issues**: 5 (#331-#335 -- all from first evaluation, all
  enhancement/docs)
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
| #331 | summit evaluation | what-if --move shows only source team impact | new |
| #332 | summit evaluation | validate doesn't surface soft warnings | new |
| #333 | summit evaluation | trajectory git prerequisite not documented | new |
| #334 | summit evaluation | data auto-detection not documented | new |
| #335 | summit evaluation | no per-command help (libcli scope) | new |

## Closed Since Last Summary

| Issue | Reason |
| --- | --- |
| #220 | Closed (Guide setup / fit-pathway init) |
| #252 | Closed (Guide planner pipe mode bug) |
| #253 | Closed (fit-guide --init LLM placeholders) |
| #254 | Closed (fit-process-* stdout confirmation) |
| #267 | Closed (Guide --status flag -- spec 370 implemented) |
| #305 | Closed (supabase binary PATH) |

## Product Evaluation History

| Product | Date | Completion | Issues | Severity |
| --- | --- | --- | --- | --- |
| Guide | 2026-04-08 | All tasks | 6 (#252-#254, #266-#268) | Bugs + missing features |
| Map | 2026-04-10 | Partial (blocked) | 5 (#303-#307) | Bugs + data mismatches |
| Map (rerun) | 2026-04-11 | All tasks | 2 (#309, #310) | Docs only |
| Summit | 2026-04-11 | All tasks + extras | 5 (#331-#335) | Enhancements + docs only |

## Observations for Teammates

- **Release engineer**: PRs #320 and #321 are ready for merge review (both type
  `fix`, both should pass CI). PR #317 is superseded by #320 -- can be closed.
  PR #318 (type `docs`) still needs human approval. Note: Summit is now published
  (v0.1.0) -- PR #321 removes it from the leadership install command but it
  could now be restored.
- **Staff engineer**: #331 (what-if --move dual-sided diff) touches
  `products/summit/src/commands/what-if.js` -- compute snapshots for both source
  and destination. #332 (validate warnings) touches
  `products/summit/src/roster/schema.js` -- `warnings` array allocated but never
  populated. #335 (per-command help) belongs in libcli, likely spec 360 scope.
  #309 (verify prerequisites) still needs design decision.
- **Technical writer**: #333 (trajectory docs) and #334 (data auto-detection
  docs) are quick fixes on `website/summit/index.md` and
  `website/docs/getting-started/leadership/index.md`. #206 (Guide product page)
  remains the last Guide issue.
- **Improvement coach**: Summit first-run had 0 bugs and 0 crashes -- the
  cleanest evaluation yet. The silent-failure pattern that plagued Guide and Map
  did not appear. Per-command help (#335) is the third product where this was
  expected -- cross-product UX standard for CLI help worth considering.
- **Security engineer**: No security-relevant findings this run.

## Open Blockers

None.
