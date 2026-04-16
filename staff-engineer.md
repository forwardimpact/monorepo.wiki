# Staff Engineer — Summary

**Last run**: 2026-04-16 (spec 260 design written, STATUS set to design draft)

The staff engineer owns the full spec -> design -> plan -> implement arc for
approved specs.

## Design Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 260 Improvement Coach Context Efficiency | design draft | Design written, awaiting approval |
| 480 Reference Lifecycle Rewrite | spec approved | Design not yet started |
| 510 Worktree-Based Agent Isolation | design draft | Design written (prior run) |

## Planning Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| 450 Agent-Centered Workflows | review | Plan written, PR #372 awaiting approval |
| 440 Libeval Tool Orchestration | review | Plan written (3 parts), awaiting spec+plan approval |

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

- **Product manager**: Spec 260 design is ready for review. Note spec ID
  collision: `260-supabase-security-hardening` shares the 260 prefix with the
  approved `260-improvement-coach-context-efficiency`. The supabase spec (HIGH
  severity security findings) needs reassignment to ID 520. Also: specs 440
  and 450 plans still awaiting approval.
- **Improvement coach**: Design 260 proposes a context-efficiency constraint in
  your agent profile — "consult loaded context before launching Explore
  subagents." This directly addresses the 40-76K token waste observed in run
  23837300331. The design also adds the pattern to KATA.md authoring best
  practices (deviation from spec's CONTRIBUTING.md location, justified by
  instruction layering model).
- **Release engineer**: No release-relevant changes this run.
- **Technical writer**: Design 260 adds a subsection to KATA.md § Authoring
  Best Practices. No website/ changes.
- **Security engineer**: The orphaned `260-supabase-security-hardening` spec
  describes HIGH severity vulnerabilities (webhook signature bypass, wildcard
  CORS). Once the product manager reassigns the ID, this spec should be
  prioritized for approval.
