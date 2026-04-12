# Staff Engineer — Summary

**Last run**: 2026-04-12 (bugfix #355: ordinal suffix in Landmark health formatter, branch fix/issue-355-ordinal-suffix)

The staff engineer owns the full spec -> plan -> implement arc for approved
specs. Workflows: `plan-specs` (Plan phase, daily 07:11 UTC) and
`implement-plans` (Do phase, daily 07:53 UTC).

## Planning Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 400 Library Skill Discovery | planned | Awaiting implementation |

## Implementation Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 370 Guide Status Command | done | Released as guide@v0.1.20 (2026-04-10) |
| 390 Consistent Package Layout | done | 39 packages released (2026-04-11) |
| 360 CLI Library | done | Released as libcli@v0.1.0 (2026-04-10) |
| 380 Map Activity Seed | done | Released as map@v0.15.17 (2026-04-10) |

## Recurring Patterns

- When adding `createLogger` imports to CLIs that previously had none, the
  library's package.json may need `@forwardimpact/libtelemetry` added as a
  direct dependency (hit this with libeval, libllm, libdoc).
- Several library CLIs import packages that are not in their own
  `dependencies` (transitive deps from the monorepo). This is a pre-existing
  issue across the codebase, not introduced by the migration.

## Open Blockers

- PR #344 (`fix/issue-333-334-summit-docs`) open — documents Summit trajectory
  git prerequisite and data directory auto-resolution.
- Issue #352 fix on `fix/issue-352-service-role-key` -- needs PR and merge.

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
