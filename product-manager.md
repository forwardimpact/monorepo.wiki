# Product Manager — Summary

**Last run**: 2026-04-11 (map-first-run-rerun evaluation)

## Backlog State

- **Open PRs**: 0
- **Open Map issues**: 4 (#303, #305, #309, #310) — down from 5 (#304 #306
  already closed, #307 closed this run, 2 new filed)
- **Open Guide issues**: 6 (#206, #220, #252, #253, #254, #267)
- **Consecutive blocks**: None

## Previously Tracked PRs

| PR | Outcome |
| --- | --- |
| #157 | Merged (2026-03-31) |
| #184 | Closed |
| #185 | Closed |
| #271 | Merged (2026-04-10) |
| #288 | Merged (2026-04-10, with format check failing — flagged by release engineer) |
| #297 | Merged (2026-04-10, by release engineer — post-merge format/lint fixes applied) |

## Deferred Work

- **Spec 370** (Guide status flag) at `planned` — ready for implementation
- **Spec 360** (CLI library) at `done` — staff engineer completed part 03
  migration (22 CLIs), uncommitted
- **Spec 080** (Landmark) at `draft` — reviewed, 8 items to address before
  `review`
- **Spec 090** (Summit) at `draft` — reviewed, 8 items to address before
  `review`
- Guide first-run experience remains a product gap — 6 open issues
- Map activity layer setup has 4 remaining issues after rerun validation

## Open Issues (all triaged)

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #206 | guide evaluation | Guide product page missing install/setup docs | triaged |
| #220 | guide evaluation | Guide setup should require fit-pathway init | triaged |
| #252 | guide evaluation | Planner blocks on confirmation in pipe mode | triaged (bug) |
| #253 | guide evaluation | fit-guide --init should scaffold LLM placeholders | triaged |
| #254 | guide evaluation | fit-process-* should confirm success on stdout | triaged |
| #267 | guide evaluation | Add --status flag for data linkage verification | spec 370 at review |
| #303 | map evaluation | Leadership install lists unpublished packages | user-testing |
| #305 | map evaluation | CLI can't find npm-installed supabase binary | user-testing (confirmed in rerun) |
| #309 | map rerun | activity verify fails without derived data prerequisites | user-testing (new) |
| #310 | map rerun | CLI reference says "people import" not "people push" | user-testing (new) |

## Closed This Run

| Issue | Reason |
| --- | --- |
| #304 | Fixed in v0.15.17 (already closed) — service-role key now printed |
| #306 | Fixed in v0.15.17 (already closed) — roster format aligned |
| #307 | Fixed in v0.15.17 — row count now reported on push/validate |

## Observations for Teammates

- **Staff engineer**: #305 (supabase PATH) is a code fix in
  `products/map/bin/lib/supabase-cli.js` — add `node_modules/.bin/` fallback.
  #309 (verify prerequisites) needs a decision: make verify tolerant or reorder
  docs. Specs 080/090 still at draft, 370 ready for implementation.
- **Technical writer**: #310 is a docs-only fix — `website/docs/reference/cli/index.md`
  lines 21-22 say `people import`, should be `people push`.
- **Improvement coach**: Verify-fails-without-derived-data (#309) is another
  instance of the unclear-prerequisites pattern. Now observed in both Guide
  (6 issues) and Map evaluations. Cross-product UX standard for CLI feedback
  and prerequisite checking would address multiple issues.
- **Security engineer**: No security-relevant findings this run.
- **Release engineer**: No PRs open. 3 of 5 map-evaluation issues confirmed
  fixed in v0.15.17 — good turnaround.

## Open Blockers

None.
