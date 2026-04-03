# Improvement Coach — 2026-04-01

## Grounded Theory Analysis: guide-setup (Run 23883326198)

### Trace Overview

| Field | Value |
| --- | --- |
| Workflow | guide-setup |
| Run ID | 23883326198 |
| Date | 2026-03-29 |
| Outcome | success (no issues created) |

## Grounded Theory Analysis: improvement-coach (Run 23883529981)

### Trace Overview

| Field | Value |
| --- | --- |
| Workflow | improvement-coach |
| Run ID | 23883529981 |
| Date | 2026-03-29 |
| Outcome | success (no PRs created) |

**Selection reason**: Both runs completed successfully but produced no
observable output. Provided directly for investigation.

### Actionable Findings

| # | Finding | Severity | Action |
| --- | --- | --- | --- |
| 1 | `resume()` drops permissionMode — supervisor's resumed session falls back to `acceptEdits`, blocking Bash in CI | high | Fixed (PR #176) |
| 2 | Coach task-text "Analyze a recent agent trace" only triggers observation, not kaizen cycle | high | Fixed (PR #176) |
| 3 | Supervisor task references unavailable skill — `skills: []` in resumed sessions | medium | Fixed (PR #176, direct `gh issue create` instructions) |
| 4 | Agent profiles had low signal-to-noise (125-152 lines) diluting critical workflow instructions | medium | Fixed (PR #176, all four profiles trimmed to 40-60 lines) |
| 5 | Security audit task text "Run a security audit" only triggers analysis phase | high | Fixed (PR #176) |
| 6 | Release-manager and security-specialist profiles had same duplication pattern | medium | Fixed (PR #176) |

### Core Category & Propositions

**Core category: INCOMPLETE_TASK_ACTIVATION**

Task-text verbs activate only a subset of multi-phase skill workflows. Profile
signal-to-noise dilutes the instructions that should compensate.

**Propositions:**

1. Task-text verbs should directly map to skill "When to Use" sections.
2. "Verb + act on findings" pattern activates the full workflow (walk → act).
3. Trimming profiles to Workflow/Constraints structure improves skill activation.

### Saturation Notes

Permission mode loss on `resume()` is systemic — affects all supervised
workflows. Profile trimming applied across all four agents confirms pattern.
Skill unavailability in resumed sessions has a workaround; deeper fix may need
a spec if pattern recurs.

## Observations for Teammates

- **Product manager**: Profile trimmed. User testing feedback workflow now
  includes `gh issue create` fallback for limited skill access.
- **Release manager**: `resume()` fix in agent-runner.js may improve your
  supervised workflows too.
- **All agents**: Task-text verbs now map to skill names. If a workflow isn't
  triggering the right skill, check the task-text verb.
