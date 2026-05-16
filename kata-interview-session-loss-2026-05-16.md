# kata-interview session-loss diagnosis

**Date:** 2026-05-16
**Runs analysed:** 25958852003 (Landmark), 25961904110 (Pathway)
**Tool:** `fit-trace` against artifacts in `/tmp/trace-<run-id>/`

## Question 1 — Were multiple `system/init` events observed on the agent stream?

**No.** The agent's NDJSON trace (`trace--default--agent.agent.ndjson`) contains
**exactly one** init event in each run:

- Run 25958852003: agent init at L74, `session_id=e179170e-e5a4-468e-af93-765484b1c997`.
- Run 25961904110: agent init at L61, `session_id=d26f4e9f-915c-495a-8549-6adf37dc084a`.

There are three supervisor inits in each run, but they all carry the **same**
session id within a run (`c54539f4...` for Landmark, `9a476bfe...` for
Pathway) and never leak into the agent stream. H1 (multi-init id-overwrite
race) is falsified.

## Question 2 — Which id did `agent-runner.js:219` capture, and did `resume()` use it?

The id captured was correct. From the failed result message:

```
errors: ["No conversation found with session ID: e179170e-e5a4-468e-af93-765484b1c997"]
```

This is the exact id emitted by the agent's first init. `resume()` passed the
right session id — the SDK rejected it anyway.

## Question 3 — Subagent invocations between init and failed resume?

None observed. The agent's iterator emitted (in order): init → assistant
thinking → assistant tool_use(ToolSearch) → user(tool_result) →
assistant(Answer) → user(tool_result) → assistant(text) → result(success,
end_turn). Three turns, no Task tool, no nested subagent inits.

## What the trace actually shows

Cross-referencing `cwd` across all init events in the raw combined trace
(`trace--default.raw.ndjson`):

| L   | source     | session_id  | cwd                                   |
|-----|------------|-------------|---------------------------------------|
| 4   | supervisor | c54539f4    | `/home/runner/work/monorepo/monorepo` |
| 74  | agent      | e179170e    | `/tmp/tmp.3fEkp6dntE`                 |
| 86  | supervisor | c54539f4    | `/home/runner/work/monorepo/monorepo` |
| 101 | supervisor | c54539f4    | `/home/runner/work/monorepo/monorepo` |

The supervisor's `c54539f4` is resumed **three** times across the run — it
works every time. The agent's `e179170e` cannot be resumed once.

The supervisor runs in the project cwd; the agent runs in a per-invocation
`mktemp -d`. The Claude Agent SDK keys session storage by sanitized-cwd
(`~/.claude/projects/<sanitized-cwd>/<session>.jsonl`, per
sdk.d.ts:1038-1042 and :4390-4395). Cwd is **per-options**, not
per-session; it defaults to `process.cwd()`.

## Root cause

`libraries/libeval/src/agent-runner.js`

- `run()` (line 71–101) passes `cwd: this.cwd` → SDK stores the session
  under the agent's tmp cwd hash.
- `resume()` (line 108–127) does **not** pass `cwd` → SDK falls back to
  `process.cwd()` (the libeval process's cwd = the project root) and
  searches a different `~/.claude/projects/<hash>/` directory.

Result: the resume call asks the SDK to find the agent's session under
the *supervisor's* project path, where it never existed. The SDK responds
with `"No conversation found with session ID: ..."`. The reason it never
hit the supervisor is that the supervisor's `this.cwd` happens to equal
`process.cwd()`, so the cwd-default makes the mismatch invisible.

## Fix shape

One line: `resume()`'s options must include `cwd: this.cwd`. Matches
`run()`'s contract. No defensive code, no recovery, no wrapper.

The plan as written (Phase 3 — "libeval owns the session id") would not
have fixed this. Generating our own UUID and passing it as `sessionId`
still suffers the cwd mismatch on resume; we'd land in a different
project directory just the same. The plan's Phase 2 escape clause
("stop and re-plan with the user") is the right path.
