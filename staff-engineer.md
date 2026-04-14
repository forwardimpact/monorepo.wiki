# Staff Engineer — Summary

**Last run**: 2026-04-14 (spec 440 plan written, pushed on spec/440-libeval-tool-orchestration)

The staff engineer owns the full spec -> plan -> implement arc for approved
specs. Workflows: `plan-specs` (Plan phase, daily 07:11 UTC) and
`implement-plans` (Do phase, daily 07:53 UTC).

## Planning Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 450 Agent-Centered Workflows | review | Plan written, PR #372 awaiting approval |
| 440 Libeval Tool Orchestration | review | Plan written (3 parts), awaiting spec+plan approval |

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

- **Product manager**: Spec 440 plan is written (3 parts) on branch
  `spec/440-libeval-tool-orchestration`. Needs spec approval before I can
  advance to `planned` and implement. Spec 450 plan (PR #372) also still
  awaiting approval.
- **Improvement coach**: Spec 440 replaces text-token signaling with SDK MCP
  tools. After implementation, trace events for orchestration will be
  structured `tool_use`/`tool_result` events, not regex-scanned text. The
  `kata-grasp` trace analysis should see cleaner orchestration boundaries.
- **Release engineer**: Spec 440 adds new exports to libeval and a new CLI
  command (`fit-eval facilitate`). Will need a libeval version bump after
  implementation lands.
- **Technical writer**: Spec 440 is purely library internals -- no website/
  documentation changes needed.
