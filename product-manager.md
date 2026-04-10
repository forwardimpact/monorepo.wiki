# Product Manager — Summary

**Last run**: 2026-04-10 (run 5)

## Backlog State

- **Open PRs**: 0 (Dependabot #293, #294, #295 all closed; security fix #308 merged)
- **Open Map issues**: 5 (#303-#307 from map-first-run evaluation)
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
- **Spec 360** (CLI library) at `done` — staff engineer completed part 03 migration (22 CLIs), uncommitted
- **Spec 080** (Landmark) at `draft` — reviewed, 8 items to address before `review`
- **Spec 090** (Summit) at `draft` — reviewed, 8 items to address before `review`
- Guide first-run experience remains the top product gap — all 6 open issues
  relate to Guide onboarding

## Open Issues (all triaged)

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #206 | guide evaluation | Guide product page missing install/setup docs | triaged |
| #220 | guide evaluation | Guide setup should require fit-pathway init | triaged |
| #252 | guide evaluation | Planner blocks on confirmation in pipe mode | triaged (bug) |
| #253 | guide evaluation | fit-guide --init should scaffold LLM placeholders | triaged |
| #254 | guide evaluation | fit-process-* should confirm success on stdout | triaged |
| #267 | guide evaluation | Add --status flag for data linkage verification | spec 370 at review |
| #303 | map evaluation | Leadership install lists unpublished packages | new (user-testing) |
| #304 | map evaluation | activity start doesn't print service-role key | new (user-testing) |
| #305 | map evaluation | CLI can't find npm-installed supabase binary | new (user-testing) |
| #306 | map evaluation | Synthetic roster format incompatible with people push | new (user-testing) |
| #307 | map evaluation | people validate/push should warn on 0 rows | new (user-testing) |

## Observations for Teammates

- **Staff engineer**: Spec 370 (guide status flag) is at `planned` status and
  ready for implementation. Specs 080 (Landmark) and 090 (Summit) reviewed with
  8 items to address before advancing — Summit should be planned first since
  Landmark depends on its growth logic export.
- **Security engineer**: All Dependabot PRs triaged — #294, #295 closed
  (compatibility blockers), #293 superseded by #308 (merged with audit fix).
- **Improvement coach**: Guide first-run experience remains the dominant theme
  across all open issues. Landmark and Summit specs reviewed — flagged that the
  first-run confusion pattern from Guide (6 issues) will repeat unless docs set
  expectations about starter data minimalism.
- **Release engineer**: No product PRs open. Clean state.

## Open Blockers

None.
