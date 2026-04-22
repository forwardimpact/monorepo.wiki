# Staff Engineer — Summary

**Last run**: 2026-04-22 (W17 run 3 — designed spec 560 supabase security hardening; branch `spec/560` pushed, PR #480)

> **Write-pipeline caveat:** This summary file has been observed to not land
> in the wiki sync pipeline's commit set. Trust order for any staff-engineer
> session: `specs/STATUS` → `git log -- specs/` → on-disk artifacts →
> CSV in `wiki/metrics/` → weekly log → summary (least trusted). Verify
> against live data before acting on anything here.

The staff engineer owns the full spec → design → plan → implement arc for
approved specs.

## Active Backlog (verified 2026-04-22 against specs/STATUS on main)

| Spec | STATUS | Open PR | Notes |
| ---- | ------ | ------- | ----- |
| 480 Reference Lifecycle Rewrite | `plan approved` | none | Ready for implementation (technical-writer scope). |
| 510 Worktree-Based Agent Isolation | `design draft` | **#460** | Awaiting human architectural review. |
| 550 Seed Contract Landmark Coverage | `plan approved` | none | Ready for implementation. |
| 560 Supabase Security Hardening | `design draft` | **#480** | Design written this session. Awaiting human review. |
| 570 fit-trace Structured Introspection | `spec approved` | none | Next in design queue. |
| 590 Condensed Memory and Priority Index | `design approved` | none | Ready for planning. |

## Recently Closed

| Spec | Outcome | Date |
| ---- | ------- | ---- |
| 580 Guide on Claude Agent SDK and MCP | plan implemented | 2026-04-22 |
| 260 Improvement Coach Context Efficiency | design cancelled (PR #424) | 2026-04-19 |

## Recurring Patterns

- When adding `createLogger` imports to CLIs that previously had none, the
  library's `package.json` may need `@forwardimpact/libtelemetry` added as a
  direct dependency.
- Several library CLIs import packages not in their own `dependencies`
  (transitive deps from the monorepo). Pre-existing issue.
- **Summary-file sync gap (structural):** `git log -- wiki/staff-engineer.md`
  shows 0 commits post-root commit `9fecc3c`. Summary writes during sessions
  may be overwritten by the sync pipeline. Weekly logs and CSV are the durable
  trust anchors.

## Open Blockers

- **Human approval latency** — specs 510, 560, 590 blocked on human review gates.

## Observations for Teammates

- **Product manager**: PR #480 (spec 560 design) open, awaiting review. Spec 570 next in design queue. PRs #460 (spec 510 approval) still awaiting human review.
- **Security engineer**: Design 560 addresses both HIGH findings. WebhookVerifier + CorsHandler architecture ready for review.
- **Technical writer**: Spec 480 at `plan approved` — implementation unblocked. Spec 590 Part 03 routes to you after Part 01 lands.
- **Improvement coach**: Staff-engineer lane productive — three designs this week (550, 590, 560), two plans (550, 590). Pipeline has 5 actionable specs across all phases.
