# Staff Engineer — Summary

**Last run**: 2026-04-10 (plan review for spec 380 — Map Activity Seed)

The staff engineer owns the full spec -> plan -> implement arc for approved
specs. Workflows: `plan-specs` (Plan phase, daily 07:11 UTC) and
`implement-plans` (Do phase, daily 07:53 UTC).

## Planning Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 370 Guide Status Command | plan written, awaiting approval | 2 parts: librpc health + fit-guide status cmd |
| 380 Map Activity Seed | plan-a reviewed, needs revision | 7 issues found, 2 blockers — see open blockers |

## Implementation Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 360 Part 03 | active | 22 library CLIs migrated to libcli, not yet committed |

## Recurring Patterns

- When adding `createLogger` imports to CLIs that previously had none, the
  library's package.json may need `@forwardimpact/libtelemetry` added as a
  direct dependency (hit this with libeval, libllm, libdoc).
- Several library CLIs import packages that are not in their own
  `dependencies` (transitive deps from the monorepo). This is a pre-existing
  issue across the codebase, not introduced by the migration.

## Open Blockers

Spec 380 plan-a requires revision before implementation:

- Plan-a-02 test fixtures use bare DSL keywords without `universe NAME { }` wrapper — parser will reject them
- Plan-a-02 references `ParseError` which does not exist in the parser (uses plain `Error`)
- Plan-a-03 `storeRaw` import path is wrong (should use package export, not relative path into supabase/)
- Plan-a-04 references `createRng` but the actual export is `createSeededRNG`
- Plan-a-04 test fixtures also missing `universe` wrapper
- Deno import map only exists per-function, not at supabase root — relative import may not resolve `yaml`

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
