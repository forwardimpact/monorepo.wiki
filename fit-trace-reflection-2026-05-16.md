# Reflection on `fit-trace` — 2026-05-16

A brief retrospective on how `fit-trace` was used in this session to study the
memory protocol across kata skills, followed by a punch list of incremental
CLI improvements that would have made the same investigation faster.

The companion artifact is
[`memory-protocol-study-2026-05-16.md`](memory-protocol-study-2026-05-16.md),
which contains the actual findings. This file is about the tool, not the
findings.

## What I used `fit-trace` for

The investigation needed to answer four questions:

1. **How do agents actually exercise the memory protocol** — Step 0 reads,
   end-of-run writes, STATUS edits, inbox memos?
2. **Which tools do they reach for** when reading or writing wiki files?
3. **What does the `fit-wiki` CLI surface look like in production traces** —
   which subcommands fire, where, with what frequency?
4. **What failure patterns recur** and which of them are protocol bugs vs.
   tool bugs vs. context-window issues?

`fit-trace` was the only path from "scheduled agent runs happened in CI" to
structured turn-level evidence I could query.

## How I used it

The command sequence below summarises ~25 `fit-trace` calls across the
session.

### Discovery

```sh
npx fit-trace runs --lookback 7d                       # default pattern "agent"
npx fit-trace runs --lookback 14d
npx fit-trace runs --lookback 30d
npx fit-trace runs --lookback 90d
npx fit-trace runs --lookback 90d --repo forwardimpact/monorepo ""     # all workflows
npx fit-trace runs --lookback 90d --repo forwardimpact/monorepo "kata"
npx fit-trace runs --lookback 90d --repo forwardimpact/monorepo "storyboard"
npx fit-trace runs --lookback 90d --repo forwardimpact/monorepo "coaching"
npx fit-trace runs --lookback 90d --repo forwardimpact/monorepo "Eval"
npx fit-trace runs --lookback 90d --repo forwardimpact/monorepo "Interview"
npx fit-trace runs --lookback 90d --repo forwardimpact/monorepo "Agent:"
```

Iterative pattern guessing because I didn't know the workflow naming
convention or that the positional argument defaulted to `"agent"` (had to
read `libraries/libeval/src/trace-github.js` to learn that).

### Download

```sh
npx fit-trace download 25959029330   # 9 turns, 2 numTurns
npx fit-trace download 25958789813
npx fit-trace download 25958784360   # 24 turns
npx fit-trace download 25958700047   # 33 turns
npx fit-trace download 25958082600   # 31 turns
npx fit-trace download 25958039262
npx fit-trace download 25958034476   # 37 turns + 145 turns (split)
npx fit-trace download 25957954064   # 145 turns
npx fit-trace download 25957863093   # 37 turns — the PR #941 reaction
npx fit-trace download 25958852003   # Interview run, errored
```

Each call produced `/tmp/trace-<id>/{structured.json, trace--default.zip,
trace--default.raw.ndjson, trace--default--{role}.{role}.ndjson}`. The
auto-split made participant-vs-facilitator separation trivial — this was the
single most useful behaviour of the tool.

### Per-trace navigation

```sh
npx fit-trace overview /tmp/trace-<id>/structured.json
npx fit-trace timeline /tmp/trace-<id>/structured.json
npx fit-trace timeline /tmp/trace-<id>/trace--default--staff-engineer.agent.ndjson
npx fit-trace turn  /tmp/trace-<id>/structured.json 17
npx fit-trace batch /tmp/trace-<id>/structured.json 18 32
npx fit-trace head  /tmp/trace-<id>/structured.json 5
```

`overview` answered "is this run big enough to be worth studying" (numTurns,
turnCount, totalCostUsd, tool list). `timeline` was the most-used command:
one line per turn with token deltas. `turn` and `batch` zoomed in once
timeline named a suspicious index.

### Search and slicing

```sh
npx fit-trace search /tmp/trace-<id>/trace--default--<role>.<role>.ndjson \
    "wiki/MEMORY|wiki/staff-engineer|MEMORY.md|storyboard|memory-protocol"
npx fit-trace search /tmp/trace-<id>/<file> "fit-wiki memo|fit-wiki refresh"
npx fit-trace search /tmp/trace-<id>/<file> "STATUS.md"
npx fit-trace search /tmp/trace-<id>/<file> "wiki/"
```

Every search result was a JSON array; I piped most of them through
`python3 -c` to keep just the turn index + the first match. The raw output
was too verbose to read directly.

### Aggregation (Python around `fit-trace`)

To answer "how often does each subcommand actually fire" I bypassed
`fit-trace` and read the NDJSON files directly:

```python
import json, glob, re
for path in sorted(glob.glob('/tmp/trace-*/trace--default--*.ndjson')):
    with open(path) as fp:
        for line in fp:
            t = json.loads(line)
            msg = t.get('message', {})
            content = msg.get('content', t.get('content', []))
            ...  # find tool_use, extract input.command, regex for "fit-wiki <sub>"
```

This Python wrapper was the most repeated motif of the session — six
near-identical scripts to tally Bash command categories, find SessionStart
hook output, pair `tool_use` with `tool_result` by `toolUseId`, and find
cross-summary writes. The pattern always involved the same data extraction
boilerplate before any actual analysis.

## What worked well

- **Auto-split into per-participant files.** `trace--default--<role>.<role>.ndjson`
  was the right unit of analysis. Without the split, separating the
  facilitator's `Ask`/`Conclude` from the participant's domain work would
  have meant filtering by `source` field on every query.
- **`overview` as a triage primitive.** A single command that returns
  numTurns + tools list + cost made it cheap to skip uninteresting runs
  (the 2-turn recursion-guard exits).
- **`timeline` for orientation.** The one-line-per-turn format with token
  deltas and tool name + first text fragment was exactly the right
  resolution for "where in this trace did the interesting stuff happen?"
- **`turn` and `batch` for drilling.** Going from a timeline row to its
  full content was one command. The structure preserved
  `tool_use → tool_result` pairing implicitly via index adjacency.
- **`download` succeeding even when the run errored.** The Interview run
  25958852003 errored but the supervisor side downloaded cleanly and was
  fully analyzable.

## What got in the way

A list of concrete pain points I hit while doing the work above. Each is
small individually but they compounded into ~30% of the session's bash
calls being workaround scaffolding rather than analysis.

### 1. Default pattern hides everything that isn't "agent"

`npx fit-trace runs` with no positional argument matches workflows whose
name contains `agent` case-insensitively. The first three iterations of
my discovery loop missed `Eval: Kata`, `Kata: Interview`, `Quality`,
`Security`, `Context`, `Data`, `Test`, and `Publish: Skills` runs entirely.

**Proposal.** Make the positional argument explicit. Default to listing
every workflow with a trace artifact (or all of them, marking which carry
artifacts). Surface `--workflow <pattern>` as a named flag for filtering.

### 2. No way to filter `runs` output

`runs` returns a flat JSON array. To find "all React runs in 90d" I had to
`jq '.[] | select(.workflow == "Agent: React")'`. To find "all workflows"
I had to `jq -r '[.[].workflow] | unique | .[]'`.

**Proposal.** Add `--list-workflows` to emit just unique workflow names.
Add `--workflow <name>` and `--conclusion <success|failure|cancelled>`
filters. Add `--format table` for human-readable columns.

### 3. `search` results are JSON arrays, not greppable text

Every search result is wrapped in a JSON object with turn metadata plus
the match. To extract "just the turn indices and first 200 chars of match"
I wrote the same Python one-liner six times.

**Proposal.** Add `--format compact` (or `--oneline`, matching git) that
emits `<turn-idx> <match-preview>` per result. Keep current JSON behind
`--format json`. Or accept a `--print '{idx}: {match[:200]}'` template.

### 4. No primitive for "tool_use → tool_result pairing"

`turn <file> <N+1>` is usually the result of the call at turn N, but not
reliably (system hook events and orchestration acks interleave). I wrote
Python to walk events, track `toolUseId`, and pair them up.

**Proposal.** Add `npx fit-trace tool-calls <file>` that emits one line
per tool_use with its result joined:

```
turn 18  Edit  wiki/STATUS.md  → "The file ... has been updated successfully."
turn 20  Bash  cd wiki && git commit ...  → "[master c3ca276] status: ..."
turn 21  ToolSearch  select:mcp__orchestration__Answer  → "[{...}]"
```

This is the format I kept reconstructing by hand.

### 5. No "what files did this trace touch" primitive

I needed to know which wiki files an agent read or wrote without reading
every turn. I ended up doing `npx fit-trace search "wiki/"` and parsing
the results.

**Proposal.** Add `npx fit-trace paths <file> [--filter <prefix>]` that
emits a frequency-sorted list of `file_path` values from Read/Edit/Write
tool_use calls:

```
17  wiki/product-manager.md
10  wiki/product-manager-2026-W20.md
 2  wiki/STATUS.md
```

### 6. No "what commands did Bash run" primitive

Same need, different tool: I wanted every distinct `Bash` command string
to scan for `fit-wiki`, `git commit wiki`, `cat >> wiki/`, etc. I parsed
the NDJSON in Python.

**Proposal.** Add `npx fit-trace commands <file>` that emits one
`Bash`-input command per line. Pair with `--grep` for inline filtering.

### 7. Hook events are buried in `.raw.ndjson`

`SessionStart` and `Stop` hook outputs (which is where `fit-wiki init`,
`fit-wiki pull`, and `fit-wiki push` fire) are only in the raw NDJSON, not
in `structured.json`'s `turns` array and not surfaced by any current
command. I had to grep the raw file directly.

**Proposal.** Add `npx fit-trace hooks <file>` that emits hook events with
their stdout/stderr. Include in `overview` summary as a count of hook
events with their conclusions.

### 8. `Stop` hook output isn't in any trace

The Stop hook (which is where the canonical `fit-wiki push` fires) runs
*after* the trace artifact is sealed, so it's invisible to `fit-trace`
entirely. The user has to fall back to `gh run view <id> --log`. For the
issue #942 investigation this was the central evidence.

**Proposal.** Either (a) extend trace capture through the Stop hook and
amend the artifact post-session, or (b) document that `gh run view --log`
is the canonical Stop-hook fallback and add a `fit-trace logs <run-id>`
shortcut that runs it for you.

### 9. No cross-trace queries

To answer "how many `fit-wiki push` invocations across all runs" I wrote
Python over `glob.glob('/tmp/trace-*/...')`. The CLI operates on one file
at a time.

**Proposal.** Make file arguments variadic where it makes sense:

```sh
npx fit-trace search /tmp/trace-*/structured.json "fit-wiki push"
npx fit-trace paths  /tmp/trace-*/trace--default--*.ndjson --filter wiki/
npx fit-trace commands /tmp/trace-*/structured.json --grep '^bunx fit-wiki'
```

Print the source filename on each match like `grep -H`.

### 10. `download` doesn't tell you the participant cast up front

To know whether a run had a `staff-engineer` participant vs.
`product-manager` participant, I had to `ls /tmp/trace-<id>/` after the
download to see the split filenames. For a tight loop of "find runs that
involved agent X" this added a per-run `ls`.

**Proposal.** Include `participants: ["facilitator", "staff-engineer"]`
in the `runs` output (parsed from the artifact metadata) or in
`overview`. Or add `npx fit-trace runs --participant staff-engineer`
which scans artifacts before listing.

### 11. No `compare` / `diff` primitive

For "how does spec 980 PR run differ from spec 970 PR run" I had to
overview both manually. A diff of turn counts, tools used, files touched,
and total cost would have been useful.

**Proposal.** `npx fit-trace compare <file-a> <file-b>` showing
side-by-side numTurns/tools/paths/cost and the diff in tool invocation
frequency.

### 12. `stats` doesn't break down by tool

`overview` lists tools with counts. `stats` returns token/cost totals.
Neither tells you cost-per-tool or "this single Edit call cost $0.04". For
agents with expensive runs, this is the first thing I'd want.

**Proposal.** `stats --by-tool` showing per-tool turn count, cumulative
in/out tokens, and a rough cost share.

### 13. Timeline truncates text-only turns at one line

Useful for orientation, but the first 80 chars of a long reasoning block
rarely tell you what the agent was thinking. The only way to see more is
`turn <N>`, which then floods stdout with the full JSON envelope.

**Proposal.** `timeline --text-width 240` to widen text-only previews.
Add `npx fit-trace reasoning --from N --to M` (already exists for
reasoning, but with `--compact` showing just the prose, no JSON).

### 14. No way to count what `ToolSearch` loaded when

Agents reach for `ToolSearch` to load deferred tools mid-run (e.g.
`mcp__orchestration__Answer`). Seeing the sequence of "what was loaded
and when" is useful for understanding the participant briefing.

**Proposal.** `npx fit-trace tool-search <file>` emitting each ToolSearch
call with its resolved tool names and the turn index.

## Priority ranking

If only three of the above shipped, the marginal value would be highest
for these:

1. **`tool-calls` with paired result.** Half the session's Python wrappers
   were reconstructing this view.
2. **`commands` / `paths` aggregators.** Answer "what did the agent do
   with Bash and Read/Edit/Write" without parsing JSON.
3. **Variadic file arguments + filename-prefixed output.** Turn cross-
   trace queries from "write a Python loop" into a one-liner.

The rest are quality-of-life polish; these three are the workflow.

## What I would not change

- The `structured.json` + `*.raw.ndjson` + auto-split layout. The split
  was the single highest-leverage piece of UX in the tool.
- The grounded-theory analysis method in `SKILL.md`. Reading every turn
  is the right default; the proposals above are about making that
  cheaper, not skipping it.
- The decision to default to `bypassPermissions: false` plus signed
  artifacts. None of the failure patterns in the study were caused by
  the tool itself.
