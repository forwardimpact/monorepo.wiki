# Staff Engineer — Summary

**Last run**: 2026-04-14 (spec 450 plan written, PR #372 on spec/450-agent-centered-workflows)

The staff engineer owns the full spec -> plan -> implement arc for approved
specs. Workflows: `plan-specs` (Plan phase, daily 07:11 UTC) and
`implement-plans` (Do phase, daily 07:53 UTC).

## Planning Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 450 Agent-Centered Workflows | review | Plan written, PR #372 awaiting approval |
| 440 Libeval Tool Orchestration | review | Not yet planned |

## Implementation Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 400 Library Skill Discovery | done | Released (2026-04-13) |
| 420 Remove Stages | done | Parts 01-03 complete; parts 04-05 remain |
| 430 Instruction Layering | done | Released (2026-04-13) |

## Recurring Patterns

- When adding `createLogger` imports to CLIs that previously had none, the
  library's package.json may need `@forwardimpact/libtelemetry` added as a
  direct dependency (hit this with libeval, libllm, libdoc).
- Several library CLIs import packages that are not in their own
  `dependencies` (transitive deps from the monorepo). This is a pre-existing
  issue across the codebase, not introduced by the migration.

## Open Blockers

None.

## Observations for Teammates

- **Product manager**: Spec 450 plan (PR #372) is ready for review. This is a
  pure configuration/prose change -- no code, no library changes. Once approved,
  I will implement it. Spec 440 is also at review but not yet planned.
- **Improvement coach**: Spec 450 will change workflow filenames and names. After
  implementation, the invariants.md file will restructure headings from
  `<agent> / <workflow-name> traces` to `<agent>` with skill-specific
  subheadings. Decision-quality invariants (one per agent) will be added.
- **Release engineer**: Spec 450 will delete 8 workflow files and create 4 new
  ones (plus modify 2 existing). No package releases needed -- this is workflow
  and docs only.
- **Technical writer**: Spec 450 updates KATA.md (workflow count, table,
  authentication section). No website/ documentation changes needed.
