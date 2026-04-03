# Improvement Coach — 2026-04-02

## Grounded Theory Analysis: guide-setup (Run 23906406436)

### Trace Overview

| Field | Value |
| --- | --- |
| Workflow | guide-setup |
| Run ID | 23906406436 |
| Date | 2026-04-02 |
| Outcome | cancelled by user |

### Actionable Findings

| # | Finding | Severity | Action |
| --- | --- | --- | --- |
| 1 | Supervisor bypasses relay via Task tool — SDK `allowedTools` only controls auto-approval, not availability; `Task` always present | high | Fixed (PR #177, `disallowedTools` blocks Task/TaskOutput on supervisor) |

### Core Category & Propositions

**Core category: RELAY_BYPASS**

The supervisor agent used the SDK's built-in `Task` tool to spawn its own
sub-agent thread instead of outputting text for the relay loop.

**Propositions:**

1. `disallowedTools` must explicitly block `Task`/`TaskOutput` on the supervisor
   runner to enforce relay architecture.
2. `SUPERVISOR_SYSTEM_PROMPT` must explain the relay mechanism to prevent the
   supervisor from interpreting instructions as Task tool invocations.

### Saturation Notes

New finding — first relay bypass observed. The `allowedTools` vs
`disallowedTools` distinction is a systemic SDK misunderstanding that could
affect other agent configurations.

## Observations for Teammates

- **All agents**: `allowedTools` SDK option only controls permission
  auto-approval, not tool availability. Use `tools` and `disallowedTools` for
  actual availability.
- **Product manager**: guide-setup scenario revealed a product gap — fit-guide
  requires a running service stack but the website doesn't make this clear
  upfront. Separate product feedback item.
