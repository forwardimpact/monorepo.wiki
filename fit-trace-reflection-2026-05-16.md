# Reflection on `fit-trace` — cumulative (2026-05-16, extended 2026-05-17)

This file accumulates reflections on `fit-trace` across multiple analysis
sessions. The 2026-05-16 reflection (below) covers the memory protocol
study; § Second pass (2026-05-17) adds recurrence notes and new pain
points from the kata-interview QoL analysis.

**Sessions covered:**

- 2026-05-16 — memory protocol study across kata skills; companion
  findings in
  [`memory-protocol-study-2026-05-16.md`](memory-protocol-study-2026-05-16.md).
- 2026-05-17 — kata-interview QoL analysis (2 runs × 2 participants);
  companion findings in GitHub issue #993.

**Cumulative synthesis.** Two analysis sessions, four traces, ~45
fit-trace calls. The CLI optimises for "I know what I'm looking for"
extraction (JSON output, fine-grained turn queries, regex search). The
SKILL.md method recommends "browse to form a theory" exploration. The
two halves don't reinforce each other — both sessions wrote Python
wrappers to bridge the gap. Three workflow blockers recurred in both
sessions; see top of § Priority ranking.

---

A brief retrospective on how `fit-trace` was used in the 2026-05-16
session to study the memory protocol across kata skills, followed by a
punch list of incremental CLI improvements that would have made the
same investigation faster. § Second pass (2026-05-17) appends to that
punch list.

The companion artifact is
[`memory-protocol-study-2026-05-16.md`](memory-protocol-study-2026-05-16.md),
which contains the actual 5/16 findings. This file is about the tool,
not the findings.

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
- **`reasoning` extraction (added 5/17).** Clean indexed list of agent
  thinking-before-action. Used in the 5/17 pass to surface the central
  theory ("supervisor reassembles persona data the substrate already has")
  cheaply. The standout positive of that session.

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

For "how does spec 0980 PR run differ from spec 0970 PR run" I had to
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

## Second pass (2026-05-17)

Re-ran the same toolchain over two kata-interview runs (25999252444 and
25999790849) to identify QoL improvements to the substrate/roster
tooling; companion findings in GitHub issue #993. ~20 fit-trace calls
across 4 trace files (two participants × two runs).

### Recurring pain points from the 5/16 list (still hit)

- **#3 — search results are JSON arrays.** Wrote the same Python
  one-liner ~15 times during the session.
- **#4 — no tool_use/tool_result pairing.** Hand-walked the same
  index-adjacency trick to pair Bash commands with their stdout.
- **#5 / #6 — no `paths` / `commands` aggregators.** Wrote Python to
  extract Bash invocations and Read targets per participant.
- **#9 — no cross-trace queries.** Wanted to diff run-1 vs run-2 timelines
  directly; ended up running each command twice and visually diffing.
- **#11 — no compare/diff.** Same need, more acute when the two runs are
  specifically meant to be compared (same workflow, different outcomes).
- **#12 — `stats` doesn't break down by tool.** Wanted cost-per-tool to
  weight which surfaces dominate spend.

Three of these (#3, #4, #9/#11) are workflow blockers, not friction —
both sessions wrote Python around them.

### New pain points the 5/16 list missed

#### 15. `overview` numTurns lies on per-participant ndjson

`npx fit-trace overview /tmp/trace-<id>/trace--default--supervisor.supervisor.ndjson`
reports `numTurns: 1`. The file contains 147 actual events. The "1"
comes from the metadata block at the top of the ndjson, which records
the session's claimed turn count — not a count of events in the stream.

I almost concluded the supervisor barely did anything. Caught only by
running `timeline`, which scrolled past 50+ entries.

**Proposal.** Reconcile metadata-numTurns with actual event count.
Report both ("session-claimed 1 / counted 147") or synthesise the field
from events.

#### 16. `structured.json` vs participant-split ndjson — which is canonical?

Both can be passed to any fit-trace command. They return different
numbers for the same `overview` and `stats`. The relationship isn't
documented in the skill or in CLI help. I tried `structured.json` first,
got confused by the numbers, switched to per-participant ndjson because
the ownership was clearer.

**Proposal.** Document the layout in SKILL.md § When to Use. Or default
to the ndjson view when both exist and warn if a query is better
answered on one or the other.

#### 17. `search` matches are stringified previews, not structured

When `search` hits a tool_use block, the returned `matches` array gives
a truncated string like `tool_input(Bash): ...command:"..."`. To get
the full Bash command, I had to refetch the turn by index and walk
`content[].tool_use.input.command` myself.

**Proposal.** Include the matched block as structured JSON in the
search result, or add `--show-input` / `--show-content` flags.

#### 18. Output envelope inconsistency across commands

- `errors` returns a flat array: `[{index, role, content, ...}]`
- `search` returns `[{turn: {...}, matches: [...]}]`
- `tool <name>` returns turn objects: `[{index, role, content, ...}]`

Each requires its own Python shape to extract values; pipelines don't
reuse across queries.

**Proposal.** Pick one envelope and apply consistently — either always
`[{turn: {...}, ...}]` or always `[{index, ...}]`.

#### 19. `stats` per-turn breakdown crowds out totals

The headline question — "what did this cost?" — is answered in the top
three lines of `stats`. Then 40+ per-turn entries follow that crowd
them off-screen. Useful when debugging a specific turn; noise when
triaging.

**Proposal.** `--summary` flag for totals only, or move per-turn detail
behind `--detail`.

### Synthesis observation

5/16's 14 pain points are dominated by **aggregation primitives**
(commands, paths, tool-calls, hooks). 5/17's 5 new pain points are
about **visibility** (numTurns sanity, envelope shape, match structure,
summary view). Both point at the same root: the tool optimises for the
analyst who already knows what they're extracting, not the analyst
who's browsing to form a theory. The SKILL.md method explicitly
recommends the latter mode. The CLI defaults push you out of it.

## Priority ranking (cumulative across 2026-05-16 and 2026-05-17)

The 5/16 top three hold — both sessions hit them, neither got around
them:

1. **`tool-calls` with paired result.** (5/16 #4, 5/17 reconfirmed.)
   Half the Python wrappers in both sessions were reconstructing this.
2. **`commands` / `paths` aggregators.** (5/16 #5, #6, 5/17 reconfirmed.)
   Answer "what did the agent do with Bash and Read/Edit/Write" without
   parsing JSON.
3. **Variadic file arguments + filename-prefixed output.** (5/16 #9,
   5/17 reconfirmed via cross-run compare need.) Turn cross-trace
   queries from "write a Python loop" into a one-liner.

Promoted to next tier by 5/17 reinforcement:

4. **`compare` primitive between two runs.** (5/16 #11, 5/17 explicit
   need.) Same-workflow different-outcome diffing is the headline use
   case for a tool pitched at "see whether a change improved outcomes".
5. **`--format table` / pretty defaults across analysis commands.**
   (5/16 #3, 5/17 #17, #18.) JSON becomes opt-in via `--format json`.
   Eliminates the Python-wrapper tax both sessions paid.
6. **`stats --by-tool` and `--summary`.** (5/16 #12, 5/17 #19.)
   Tool-share of cost is the first question for any expensive run;
   totals are the second.

The rest are quality-of-life polish; these six are the workflow that
two independent sessions arrived at.

## What I would not change

- The `structured.json` + `*.raw.ndjson` + auto-split layout. The split
  was the single highest-leverage piece of UX in the tool.
- The grounded-theory analysis method in `SKILL.md`. Reading every turn
  is the right default; the proposals above are about making that
  cheaper, not skipping it.
- The decision to default to `bypassPermissions: false` plus signed
  artifacts. None of the failure patterns in the study were caused by
  the tool itself.
