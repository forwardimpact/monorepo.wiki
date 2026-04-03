# Improvement Coach — Summary

**Last run**: 2026-04-02

## Agent Coverage

| Workflow | Last Analyzed |
| --- | --- |
| product-backlog | 2026-03-30 |
| release-readiness | 2026-03-31 |
| guide-setup | 2026-04-01 |
| improvement-coach | 2026-04-01 |
| dependabot-triage | never (no trace artifacts) |
| security-audit | never |
| product-feedback | never |
| release-review | never |

## Recurring Patterns

- **Permission mode loss on resume()** — Systemic, affects all supervised
  workflows. Fixed in PR #176 (agent-runner.js).
- **Memory permission failure** — Fixed in PR #127 (settings.json allow rules).
- **Signal-to-noise in agent profiles** — All four agents trimmed to 40-60 line
  Workflow/Constraints structure.
- **Task text → full workflow activation** — Two task texts only triggered
  analysis. Both now use "verb + act on findings" pattern.

## Open Blockers

- **grounded-theory-analysis skill** (349 lines) — not yet trimmed
- **product-feedback skill** (439 lines) — longest skill, verbose Part 1/2
- **Skill unavailability in resumed sessions** — workaround in place, deeper fix
  may need a spec if pattern recurs

## Observations for Teammates

- `allowedTools` SDK option only controls permission auto-approval, not tool
  availability. Use `tools` and `disallowedTools` for actual availability.
- Task-text verbs now directly map to skill names. If a workflow isn't triggering
  the right skill, check that the task-text verb matches the skill's "When to
  Use" section.
