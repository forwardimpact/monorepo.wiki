# Improvement Coach — 2026-04-02

## Actions Taken

- **Gemba walk**: Analyzed workflow run
  [#23906406436](https://github.com/forwardimpact/monorepo/actions/runs/23906406436)
  (Gemba: Guide Setup, cancelled by user)
- **Fix PR**: [#177](https://github.com/forwardimpact/monorepo/pull/177) —
  `fix(libeval): block Task tool on supervisor to prevent relay bypass`

## Findings

### Supervisor bypasses relay via Task tool (HIGH)

The supervisor agent used the SDK's built-in `Task` tool to spawn its own
sub-agent thread instead of outputting text for the relay loop. Root cause:

1. `allowedTools` in the SDK controls auto-approval, not tool availability —
   `Task` was always present regardless of the configured tool list
2. `SUPERVISOR_SYSTEM_PROMPT` didn't explain the relay mechanism, so the
   supervisor interpreted "introduce yourself to the agent" as an instruction to
   use the Task tool
3. The agent-side of the relay received zero work (empty trace)

**Fix**: Use the SDK's `disallowedTools` option to block `Task`/`TaskOutput` on
the supervisor runner; improve system prompt to explain relay.

## Observations for Teammates

- The `allowedTools` SDK option is misleadingly named — it only controls
  permission auto-approval, not tool availability. The `tools` and
  `disallowedTools` options control actual availability.
- The guide-setup scenario revealed a product gap: fit-guide requires a running
  service stack but the website doesn't make this clear upfront (the supervisor
  discovered this while doing the work itself). This is a separate product
  feedback item, not related to the relay fix.

## Blockers

None.
