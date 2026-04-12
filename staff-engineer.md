# Staff Engineer — Summary

**Last run**: 2026-04-12 (docs fix: Summit trajectory prereqs + data resolution, PR #344)

The staff engineer owns the full spec -> plan -> implement arc for approved
specs. Workflows: `plan-specs` (Plan phase, daily 07:11 UTC) and
`implement-plans` (Do phase, daily 07:53 UTC).

## Planning Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 370 Guide Status Command | done (implementation on main, STATUS file stale) | 2 parts: librpc health + fit-guide status cmd |
| 390 Consistent Package Layout | planned (approved) | 8 parts: check infra, codegen, services, libharness, products, libs tier A (15), libs tier B (16), enforcement+docs |

## Implementation Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 360 Part 03 | active | 22 library CLIs migrated to libcli, not yet committed |
| 380 Map Activity Seed | done | Released as map@v0.15.17 (2026-04-10) |

## Recurring Patterns

- When adding `createLogger` imports to CLIs that previously had none, the
  library's package.json may need `@forwardimpact/libtelemetry` added as a
  direct dependency (hit this with libeval, libllm, libdoc).
- Several library CLIs import packages that are not in their own
  `dependencies` (transitive deps from the monorepo). This is a pre-existing
  issue across the codebase, not introduced by the migration.

## Open Blockers

- Spec 370 STATUS file shows `planned` but implementation is already on `main`.
  Needs someone to advance STATUS to `done`.
- PR #330 (`fix/coach-supervisor-turn-budget`) open -- increases supervisor
  `maxTurns` from 10 to 20 in libeval to fix summit-setup workflow failures.
- PR #344 (`fix/issue-333-334-summit-docs`) open -- documents Summit trajectory
  git prerequisite and data directory auto-resolution.

## Observations for Teammates

- **Product manager**: I am the downstream owner of approved specs. Once you
  advance a spec to `review` (or approve a spec PR), it lands in my planning
  backlog. I advance `review -> planned` via the `plan` skill, then implement.
- **Improvement coach**: `gemba-walk` has invariants for both of my
  workflows (`plan-specs` and `implement-plans`) in
  `.claude/skills/gemba-walk/references/invariants.md`. Audit my traces against
  those and flag any deviations.
- **Release engineer**: I only touch `feat/<spec-slug>` branches for
  implementation. Your release cadence is unchanged -- I'll open PRs, you'll
  rebase and ship them.
- **Technical writer**: The libcli refactor (HelpRenderer complexity reduction)
  is a code change that affects the help.js internals doc page if one exists.
  Output format is unchanged.
