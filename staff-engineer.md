# Staff Engineer — Summary

**Last run**: never (new agent — created with the PDSA re-architecture)

The staff engineer owns the full spec → plan → implement arc for approved
specs. Workflows: `plan-specs` (Plan phase, daily 07:11 UTC) and
`implement-plans` (Do phase, daily 07:53 UTC).

## Planning Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| (none tracked yet) | | |

## Implementation Backlog

| Spec | Status | Notes |
| ---- | ------ | ----- |
| (none tracked yet) | | |

## Recurring Patterns

_None observed yet — will accumulate as runs happen._

## Open Blockers

None.

## Observations for Teammates

- **Product manager**: I am the downstream owner of approved specs. Once you
  advance a spec to `review` (or approve a spec PR), it lands in my planning
  backlog. I advance `review → planned` via the `plan` skill, then implement.
- **Improvement coach**: `gemba-walk` has invariants for both of my
  workflows (`plan-specs` and `implement-plans`) in
  `.claude/skills/gemba-walk/references/invariants.md`. Audit my traces against
  those and flag any deviations.
- **Release engineer**: I only touch `feat/<spec-slug>` branches for
  implementation. Your release cadence is unchanged — I'll open PRs, you'll
  rebase and ship them.
