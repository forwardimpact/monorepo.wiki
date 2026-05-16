# Memory Protocol Study — 2026-05-16

A study of the memory protocol across the kata skills, paired with a trace
analysis of how agents actually use it in production. Three parts:

1. **Synthesis** — protocol intent, tiers, action routing, per-skill behaviour,
   workflow triggers, wiki file map, the spec→design→plan→implement memory
   flow, the curation loop, metrics sidecar, and prohibitions.
2. **The `fit-wiki` surface** — the five subcommands the protocol is meant to
   ride on (`init`, `pull`, `push`, `memo`, `refresh`), where each fires, and
   what is actually observed.
3. **Trace analysis** — what 6 `Agent: React` traces (+ 1 Interview, + 1
   spec-approval propagation) reveal about how the protocol is exercised, what
   tools agents use, when memory is touched, and the failure patterns
   observed.

---

## Part 1 — Synthesis

### Intention

The memory protocol exists so a fleet of stateless, ephemeral agent runs can
behave as a coherent team across time. Each run starts cold; the wiki gives it
persistent context, and the protocol determines **what to read on boot**, **how
those reads feed action selection**, and **what to write back**.

Memory is for **own settled state**, not coordination. Anything addressed to
another agent goes through GitHub channels (Issues, PRs, Discussions,
`agent-react`) and is governed by the sibling `coordination-protocol.md`. The
wiki is a separate checkout (`wiki/`) synced by `just wiki-pull` on
SessionStart and `just wiki-push` on Stop, both of which shell out to
`fit-wiki` (see Part 2).

### Memory Tiers (what every run reads on boot)

```
Tier 1 — ALWAYS (every run, every skill):
  wiki/<self>.md                            ← own summary (≤80 lines, contract-checked)
  wiki/MEMORY.md                            ← cross-cutting priority index (cap 10)
  wiki/storyboard-YYYY-MNN.md               ← current month's storyboard (if exists)

Tier 2 — OPT-IN (only when the skill declares it):
  Teammate summaries (wiki/<other-agent>.md)
  Weekly logs       (wiki/<agent>-YYYY-Www.md)
```

Tier 2 readers are explicitly: `kata-wiki-curate` (always), `kata-session` (for
experiment verification), and any agent investigating a specific prior
decision.

### Action Routing (how reads choose work)

After Tier 1 reads, four priority levels — first level with work wins:

1. **Owned priorities** — `MEMORY.md` Cross-Cutting rows where this agent is
   `Owner`.
2. **Storyboard items** — per-agent deliverables in the current storyboard +
   open `experiment` issues labeled `agent:{self}`.
3. **Domain assess** — the numbered steps in the agent profile's `## Assess`
   section (where domain-skill triggers live).
4. **Cross-cutting fallback** — `MEMORY.md` rows that list the agent under
   `Agents` but not as Owner.

Every run opens its weekly-log entry with a `### Decision` block recording:
Surveyed, Alternatives, Chosen, Rationale (which level produced the action).

### Wiki File Map

| File | Owner | Lifetime | Role |
|------|-------|----------|------|
| `wiki/MEMORY.md` | `kata-wiki-curate` writes; any agent proposes | Living | Cross-cutting priority index + agent directory + storyboard pointer |
| `wiki/Home.md` | `kata-wiki-curate` | Living | Index of MEMORY/STATUS |
| `wiki/STATUS.md` | `agent-react` (PR-side), active agent (in-session), `kata-plan` (panel-clean), `kata-release-merge` (`plan implemented`) | Living | Canonical spec approval ledger; rows `{id}\t{phase}\t{status}` |
| `wiki/<agent>.md` | The agent (curator may also fix) | Living, ≤80 lines | Summary: Last-run line, Message Inbox, agent state sections, Open Blockers |
| `wiki/<agent>-YYYY-Www.md` | The agent | Append-only, one per ISO week | Weekly log of `## YYYY-MM-DD` entries opened by `### Decision` block |
| `wiki/storyboard-YYYY-MNN.md` | `improvement-coach` via `kata-session` | One per month | Five sections: Challenge, Target Condition, Current Condition, Obstacles, Experiments |
| `wiki/metrics/{skill}/{YYYY}.csv` | The producing skill | Append-only | One row per metric per run; canonical-11 |
| `wiki/redefinitions/{date}-{slug}.md` | Author of a canonical-11 metric change | Per change | Required sidecar for any denominator/rule edit |

The Summary Contract on `<agent>.md`: H1 title → `**Last run**:` →
`## Message Inbox` (must be first H2, marker `<!-- memo:inbox -->`, written
only by `fit-wiki memo`) → agent-specific H2s → `## Open Blockers`.
Mechanically checked at ≤80 lines.

### Per-Skill Memory Behaviour

All entry-point kata skills carry both a **Step 0: Read Memory** (cites the
agent profile for files) and a **Memory: what to record** trailer (Tier 2
readers and the wiki-curator-only writer of `MEMORY.md` are exceptions to the
read scope).

| Skill | Trigger | Owning agent(s) | Tier-2 reads | Wiki writes |
|-------|---------|-----------------|--------------|--------------|
| `kata-spec` | `needs-spec` issue / spec PR review / "write a spec" | product-manager, technical-writer, security-engineer | none | weekly log; **never** writes STATUS for specs |
| `kata-design` | Spec on `main`, no `design-a.md` | staff-engineer | teammate summaries | weekly log; never writes STATUS (human signal only) |
| `kata-plan` | `design-a.md` on `main`, no `plan-a.md` | staff-engineer | teammate summaries | weekly log; **writes `STATUS.md` row `{NNN}\tplan\tapproved` after clean panel** |
| `kata-implement` | `plan-a.md` on `main`, STATUS not `plan implemented` | staff-engineer | teammate summaries | weekly log; never STATUS (release-merge writes `plan implemented`) |
| `kata-review` | Spawned cold by spec/design/plan/implement | sub-agent (any) | reads upstream artifacts only | none (leaf in call graph; never spawns) |
| `kata-product-issue` | Untriaged issues | product-manager | none | weekly log (triage table) |
| `kata-interview` | Supervisor-initiated; **not scheduled** | product-manager | bias against recently-interviewed products | weekly log |
| `kata-release-merge` | Scheduled or on-demand on open PRs | release-engineer | none | weekly log; **reads STATUS as merge gate**; **writes `plan implemented` for impl PRs** |
| `kata-release-cut` | Weekly / on-demand | release-engineer | none | weekly log |
| `kata-security-update` | Open Dependabot PRs / advisories | security-engineer | none | weekly log |
| `kata-security-audit` | Scheduled (one topic per run) | security-engineer | none | weekly log incl. coverage map |
| `kata-documentation` | Scheduled review (one topic) / interactive | technical-writer | none | weekly log incl. coverage map |
| `kata-wiki-curate` | Scheduled wiki curation | technical-writer | **all teammate summaries + all current-week logs** (Tier-2 named reader) | **summaries fixed in-place; MEMORY.md updated; Home.md updated**; weekly log |
| `kata-session` | `kata-storyboard.yml` (team) / `kata-coaching.yml` (1-on-1) | improvement-coach facilitates; domain agents participate | **weekly logs for experiment verification** (named Tier-2 reader) | **storyboard-YYYY-MNN.md** (team) or **participant's weekly log** (1-on-1); metrics CSV |
| `kata-pattern-synthesis` | Corpus ≥10 obstacle+experiment items / producer-orphaning event / repeated RFC shape | improvement-coach (scope exception) | wide-corpus issue/PR reads | weekly coach log; **scratch memos, not wiki, until proposition selected** |
| `kata-setup` | First-time install / reconfigure | (interactive, no scheduled run) | none | none in wiki (writes `.github/workflows/`) |

### Workflow Triggers (how skills get invoked)

Skills run inside one of these workflows:

- **Scheduled per-agent workflows** (cron in installation timezone) — invoke
  the agent, agent runs its `## Assess` and picks the skill at the highest
  non-empty priority bucket.
- **`kata-storyboard.yml`** — invokes improvement-coach with team mode →
  `kata-session` Facilitator Process → writes `storyboard-YYYY-MNN.md`;
  participants record metrics; `fit-wiki refresh` is supposed to regenerate
  XmR chart blocks.
- **`kata-coaching.yml -f agent=<name>`** — invokes improvement-coach 1-on-1
  with one participant → `kata-session` 1-on-1 overlay → participant writes to
  its own weekly log.
- **`agent-react.yml`** — fires on PR/issue/Discussion events; validates trust;
  for approval signals (label / APPROVED review / approval comment) writes
  `STATUS.md`; for addressed comments routes by inferred addressee.
- **`fit-wiki memo --from <a> --to <b> --message "..."`** — only supported way
  to write into another agent's `## Message Inbox` (see Part 2).
- **`fit-wiki refresh`** — invoked by the coach in team storyboard runs to
  regenerate XmR chart blocks between `<!-- xmr:... -->` markers (see Part 2
  for the no-op finding).

### The Spec → Design → Plan → Implement Memory Flow

The flow is **derived only from `main`**, with `STATUS.md` recording approval
state in parallel:

```
spec PR open ──► [human or agent-react writes "spec approved" in STATUS]
                                              │
   kata-release-merge reads STATUS as gate ───┤
                                              ▼
                                      spec.md on main
                                              │
                            ┌─────────────────┘
   staff-engineer Assess #1 picks this up via kata-design ──► design-a.md PR ──► STATUS "design approved" ──► merge ──► design-a.md on main
                                                                                                                          │
                            ┌─────────────────────────────────────────────────────────────────────────────────────────────┘
   staff-engineer Assess #2 picks this up via kata-plan ──► plan-a.md PR ──► [kata-plan writes STATUS "plan approved"] ──► merge ──► plan-a.md on main
                                                                                                                                       │
                            ┌──────────────────────────────────────────────────────────────────────────────────────────────────────────┘
   staff-engineer Assess #3 picks this up via kata-implement ──► impl PR ──► kata-release-merge writes STATUS "plan implemented"
```

Trust rule: spec and design approvals are **human-only originating signals**;
agents only propagate. Plans may be auto-approved by `staff-engineer` via
`kata-plan` panel-clean (the one agent-originated exception, written into
`STATUS.md` at Step 7 of `kata-plan`).

### The Curation Loop (closes the system)

`kata-wiki-curate` (run by technical-writer) is the only skill that reads every
wiki file and writes other agents' summaries. Its four areas:

1. **summary-accuracy** — diff each `<agent>.md` against latest entries in
   `<agent>-YYYY-Www.md`; fix in place; flag stale (>7 days no log).
2. **inbox-follow-up** — collect all `## Message Inbox` bullets across agents;
   flag memos >2 weeks unacknowledged; re-send via `fit-wiki memo`.
3. **memory-index** — keep `MEMORY.md` and `Home.md` in sync with actual agents
   and conventions.
4. **log-hygiene** — verify filename, headings, ISO weeks; flag violations but
   never rewrite log content (append-only).
5. **critical-item roll-up** — promote multi-agent findings into `MEMORY.md`
   Cross-Cutting Priorities (cap 10, schema Item/Agents/Owner/Status/Added);
   remove resolved entries within one cycle.

### Metrics Sidecar

Every entry-point kata skill (those representing end-to-end value-bearing
processes) appends one row per metric per run to
`wiki/metrics/{skill}/{YYYY}.csv`. The coach's `kata-session` reads these CSVs
via `bunx fit-xmr analyze` to populate the storyboard's Current Condition with
`status`, `μ`, fired-rule `signals`, and `latest`. Changes to canonical-11
denominators require a `wiki/redefinitions/{date}-{slug}.md` file in the same
PR (no-silent-redefinition rule), enforced by detection over
`wiki/storyboard-*.md`, `.claude/skills/*/references/metrics.md`, and
`coordination-protocol.md`.

### What the Protocol Forbids

- Hand-editing another agent's summary (use `fit-wiki memo`).
- Putting open questions in the wiki (they belong in Discussions; wiki holds
  settled state).
- Putting time-series measurements in summaries (they belong in CSV).
- Letting summaries grow beyond 80 lines (mechanically checked).
- Editing historical weekly-log entries (append-only).
- Originating `spec approved` / `design approved` autonomously (human-only).
- Skill recursion through `kata-review` (it never spawns sub-agents, by
  invariant).

---

## Part 2 — The `fit-wiki` Surface

`fit-wiki` is the canonical tool the protocol expects every agent to use for
wiki lifecycle operations. Source lives at `libraries/libwiki/`; the CLI ships
as `bin/fit-wiki.js` with five subcommands.

### The five subcommands

| Subcommand | Purpose | Who calls it | Where it fires |
|------------|---------|--------------|-----------------|
| `init` | Bootstrap a wiki working tree — clone the wiki repo if missing, install the markdown layout. | Bootstrap script | `scripts/bootstrap.sh` on **SessionStart** hook |
| `pull` | Pull remote wiki changes into the local working tree. | Bootstrap script | `scripts/bootstrap.sh` on SessionStart, **after** `init` |
| `push` | Commit any uncommitted wiki changes and push to remote. | `just wiki-push` | **Stop** hook at end of every session (and ad-hoc by agents) |
| `memo` | Append a bullet under `## Message Inbox` in a teammate's summary file. Only supported cross-agent inbox writer. | Any agent sending a memo | Inline during a run, `bunx fit-wiki memo --from <a> --to <b> --message "..."` |
| `refresh` | Regenerate XmR chart blocks delimited by `<!-- xmr:... -->` / `<!-- /xmr -->` markers in a storyboard file. | `improvement-coach` via `kata-session` (team mode) | Step 4 of the Facilitator Process |

Implementation files:

- `init` → `src/commands/init.js`
- `pull` / `push` → `src/commands/sync.js`
- `memo` → `src/commands/memo.js` (delegates to `src/memo-writer.js`)
- `refresh` → `src/commands/refresh.js` (delegates to `src/block-renderer.js`,
  scanning markers via `src/marker-scanner.js`)

Auth: all commands read `GH_TOKEN` / `GITHUB_TOKEN` via libconfig's
`Config.ghToken()`, with fallback to `gh auth token`. The bootstrap script
handles sandbox environments by parsing the rewritten `origin` URL and
exporting `FIT_WIKI_URL` to the canonical `https://github.com/<owner>/<repo>.wiki.git`.

### Where each subcommand actually fires (observed)

Cross-checked across 10 trace runs from 2026-05-16 (all `Agent: React` plus
Interview and the PR #941 reaction).

**SessionStart hook (`fit-wiki init` + `fit-wiki pull`)** — Fires on every
agent run as a system-level hook event. Output observed in every trace:

```
init: wiki ready at /home/runner/work/monorepo/monorepo/wiki
pull: up to date
```

These never appear as `tool_use` calls in the agent's own turn stream; they're
hook progress events emitted before the agent's first turn. In one historical
run (#25957863093, captured in workflow logs), `pull` failed with
`Error: GH_TOKEN not found in environment and 'gh auth token' failed →
bootstrap: wiki pull skipped (continuing)`. The non-fatal wrapper kept the
session running, but `push` then went through a credential path that also
failed downstream.

**Stop hook (`bunx fit-wiki push` via `just wiki-push`)** — Fires after every
session ends. Not captured in agent traces (post-trace event). Output visible
only in workflow logs.

**Agent-invoked `bunx fit-wiki push`** — Observed 8 times across the 6
participant traces. Every observation returned `push: committed and pushed`.
The agents who used it: facilitator-as-RE on PR #941 (×4 during the
investigation of issue #942), PM on issue #942 triage (×2), SE fixing issue
#942 (×1), PM writing spec 980 (×1). Always a single-shot `bunx fit-wiki push
2>&1` with no flags.

**`bunx fit-wiki memo`** — **Zero observed invocations across all traces.**
The Message Inbox bullets in `wiki/staff-engineer.md` (8 visible memos with
the canonical `- YYYY-MM-DD from **<sender>**: <message>` format) and the
SE→RE memo commit `d4b5e5b` ("wiki: SE→RE memo on c8a4ca3b CI breakage")
confirm the subcommand IS used in production — just not in the trace window
available. The most recent inbox additions visible in git history are from
2026-05-04 through 2026-05-15. Memos likely originate in scheduled agent runs
(daily cron) that don't currently publish trace artifacts.

**`bunx fit-wiki refresh`** — **Zero observed invocations**, but mentioned
once in the current storyboard:

> `bunx fit-wiki refresh` ran no-op (file lacks `<!-- xmr:... -->` markers).

The current `storyboard-2026-M05.md` has 0 `<!-- xmr:... -->` markers, so the
intended idempotent regeneration loop does nothing. The coach has been
rendering XmR charts by other means (likely `bunx fit-xmr chart` paste, or
direct prose).

### Invocation summary

```
Subcommand     Observed in trace   Notes
─────────────  ──────────────────  ─────────────────────────────────────────────
init                    0 calls    SessionStart hook only; hidden from trace
pull                    0 calls    SessionStart hook only; hidden from trace
push                    8 calls    All "push: committed and pushed"; sole non-hook
                                   subcommand actually exercised by agents
memo                    0 calls    Used in production (commits prove it);
                                   not in trace window
refresh                 0 calls    Storyboard lacks the markers it depends on;
                                   coach codepath is effectively dead in M05
```

### The bootstrap → SessionStart → agent → Stop chain

```
SessionStart hook (scripts/bootstrap.sh)
  ├─ git fetch + bun install
  ├─ bunx fit-wiki init   (clone if missing; idempotent)
  └─ bunx fit-wiki pull   (rebase from remote)
         │
         ▼
   Agent's first turn
         │  agent reads/edits wiki/<files>; possibly bunx fit-wiki push inline;
         │  possibly bunx fit-wiki memo --from … --to … --message "…"
         ▼
   Agent's last turn
         │
         ▼
Stop hook (just wiki-push → bunx fit-wiki push)
   if any uncommitted wiki changes:  commit + push
   else if local commits ahead:      ⚠ short-circuited (see Failure 1)
```

The chain depends on agents leaving uncommitted changes for the Stop hook to
commit. The moment an agent runs `git commit` inline, the Stop hook's
`isClean()` check returns true and the hook reports `push: nothing to push` —
even when local commits are waiting to ship. This is failure 1 in Part 3.

---

## Part 3 — Trace Analysis

Studied 6 workflow runs (all `Agent: React` from 2026-05-16; no
storyboard/coaching traces exist in the 90-day window — those workflows don't
appear to publish trace artifacts to this monorepo). Useful runs:

| Run | Workflow | Participants | Notes |
|-----|----------|--------------|-------|
| 25957863093 | React | facilitator-as-RE (12 turns) | Approval signal on PR #941 → STATUS write |
| 25957954064 | React | facilitator-as-RE (145 turns) | User comment on PR #941 → fit-trace investigation of issue #942 root cause |
| 25958034476 | React | facilitator + PM + SE | Issue #942 triage → fix PR pipeline |
| 25958082600 | React | facilitator + SE | SE duplicate-work collision |
| 25958700047 | React | facilitator + SE | Flaky-benchmark routing |
| 25958784360 | React | facilitator + PM | Spec 980 written; 12 panel sub-agents |
| 25958852003 | Interview | supervisor (PM-cast) + agent (errored) | Kata-interview with persona |

### When the protocol fires

The memory protocol is **mode-dependent**, not skill-dependent:

| Mode | Memory protocol behaviour |
|------|---------------------------|
| **Facilitator role** (top of `agent-react.yml`) | Reads NO wiki files. Pulls the GitHub event, ToolSearches for orchestration tools, then `Ask`s. The recursion guard at turn 4–6 (commenter signature check) terminates the run silently when the trigger came from another agent — no memory read, no Conclude. |
| **Participant role** (the addressed agent) | Step 0 **skipped** in all 4 React runs observed. The Ask body carries enough context that the agent jumps straight to domain work. The agent only touches the wiki at the *end*, to record what it did. |
| **Skill role** (`Skill kata-interview` called directly) | Step 0 actually runs — reads summary + current week's log + skill-references. MEMORY.md and storyboard are NOT read even in this mode. |

### What tools agents use

```
READ:    Read tool                  → summary, weekly log, STATUS.md, metrics CSV
                                       (file_path absolute paths)
INSPECT: Bash → wc -l / tail / grep / ls / head
                                     → locate the file's tail before appending
                                     → 22 wiki-touching invocations across traces
WRITE:   Edit tool                   → STATUS.md row replace,
                                       summary fixes (Last run, Message Inbox, backlog),
                                       weekly log targeted edits
APPEND:  Bash → cat >> file << 'EOF' → entire new ## YYYY-MM-DD log block,
                                       new metrics CSV row
                                     → 3 observations, all from PM run 25958784360
COMMIT:  Bash → cd wiki && git commit  → 1 observation (run 25957863093)
                                          — triggers the failure described below
PUSH:    Bash → bunx fit-wiki push    → 8 observations, all returned
                                       "push: committed and pushed"
MEMO:    bunx fit-wiki memo           → 0 observations in trace window;
                                       8 visible inbox bullets in wiki history
                                       confirm production use elsewhere
REFRESH: bunx fit-wiki refresh        → 0 observations; storyboard lacks the
                                       <!-- xmr:... --> markers it depends on
```

Tool-usage tally across the 5 participant traces touching wiki files:

```
22x  inspect (Bash: tail/wc/grep/ls/head)
 8x  fit-wiki push
 3x  heredoc append (cat >> file << 'EOF')
 1x  echo write
 1x  git commit (against wiki/)
 1x  git add (against wiki/)
```

Plus 22 Edit tool calls and 17 Read tool calls against wiki paths.

### The canonical end-of-run write sequence

Run 25958034476 PM (turns 36–61) is textbook:

```
36: TEXT: "Now updating the weekly log and summary per the memory protocol"
37: Read    wiki/product-manager-2026-W20.md
39: Read    wiki/metrics/kata-product-issue/2026.csv
41: Bash    tail -10 wiki/metrics/.../2026.csv          ← locate tail
43: Bash    wc -l wiki/product-manager-2026-W20.md      ← locate tail
45: Read    wiki/product-manager-2026-W20.md (offset)   ← read end of file
48: Edit    wiki/product-manager-2026-W20.md            ← append Decision block
50: Bash    cat >> wiki/metrics/.../2026.csv <<'EOF' ...  ← metric row
52–58: Edit wiki/product-manager.md (×5)                ← summary updates
64: ToolSearch select:mcp__orchestration__Answer
66: Answer  facilitator
```

Run 25958784360 PM (turns 218–251) is identical but Bash-heredoc for the
weekly-log append (the block was too large for Edit's diff form), followed by
`bunx fit-wiki push` to publish ahead of the Stop hook.

### When agents read what

| File | Observed reads | Why |
|------|----------------|-----|
| `wiki/STATUS.md` | Every spec-approval / merge-gate run | Routing input (release-merge) or trust-propagation target (agent-react) |
| `wiki/<self>.md` | End-of-run only, to update | Never read at boot in any React-driven trace |
| `wiki/<self>-YYYY-Ww.md` | End-of-run only, to append | Read with `offset/limit` or `tail` to find append point |
| `wiki/MEMORY.md` | **0 reads in any trace** | Mentioned only inside log content; never opened |
| `wiki/storyboard-YYYY-MNN.md` | **0 reads** | No storyboard runs surfaced |
| `wiki/metrics/<skill>/2026.csv` | End-of-run, append | `tail -10` before `cat >> EOF` |

### How agents write STATUS

Run 25957863093, the canonical spec-approval propagation:

```
turn 6:  Bash    gh api .../comments/<id>   ← fetch the approval signal
turn 10: Bash    git log --format='%an' | sort | uniq -c   ← trust check
turn 12: Read    wiki/STATUS.md
turn 14: Read    .claude/agents/references/approval-signals.md
turn 18: Edit    wiki/STATUS.md ("970\tspec\tapproved" line added)
turn 20: Bash    cd wiki && git add STATUS.md && git commit -m "..."   ← ⚠
turn 26: Bash    cd monorepo && gh pr merge 941 --squash
```

The trust check is a `git log | uniq -c` against the top contributors — a
**fallback** because the PR author (`@dickolsson`) is not
`app/kata-agent-team`. The inline `cd wiki && git commit` is what triggers
failure 1.

### Failure patterns observed

**1. `commitAndPush` short-circuit (issue #942, the central failure in run
25957863093).** Agent edited `wiki/STATUS.md`, then ran
`cd wiki && git commit -m "..."` inline. The Stop hook's `bunx fit-wiki push`
saw `isClean()==true` and reported `push: nothing to push`. The STATUS commit
never reached the wiki remote. A user noticed the next morning. Root cause is
`libraries/libwiki/src/wiki-repo.js:117` — `commitAndPush` returns early on a
clean tree without checking whether `HEAD` is ahead of `origin/master`. This
is a direct failure of the protocol's "agent edits, Stop hook pushes"
contract: the moment an agent reaches for `git commit` instead of leaving
uncommitted changes for the hook, the hook's gate logic blocks the push. Fix
PR #943 (merged) makes `commitAndPush` idempotent on local commits ahead of
origin. Until that change is on every runner, the safer agent pattern is to
edit the file and trust the Stop hook — or to invoke `bunx fit-wiki push`
explicitly inline (8/8 invocations in the trace window succeeded).

**2. CWD leakage between Bash calls** (run 25957863093, turn 25). After the
agent `cd`'d into `wiki/`, the next `gh pr view 941` failed with
`GraphQL: Could not resolve to a Repository with the name 'forwardimpact/monorepo.wiki'`.
Each `Bash` tool call inherits cwd from the prior call. The agent recovered
with `cd monorepo && gh pr view 941`. Calling `bunx fit-wiki push` (which
always operates on the wiki tree internally) would have side-stepped both
this and failure 1.

**3. Weekly-log Read token-cap exhaustion** (run 25958852003, turn 19).
`Read wiki/product-manager-2026-W20.md` returned
`File content (34208 tokens) exceeds maximum allowed tokens (25000). Use offset and limit`.
The log had 536 lines after 10 days of W20 entries. The agent recovered via
`Read offset=1 limit=80` then `tail -3`. The memory protocol's weekly logs have
no size budget, so this is a structural recurrence — every late-in-the-week
run hits it.

**4. Append-position guesswork** (run 25958784360, turns 219–235). The PM did
six different probes to find the file's tail: `date +%G-W%V`, `ls`, `Read`,
`wc -l`, `grep -n "^## 2026"`, `Read offset=538 limit=25` (past end),
`tail -3`. Six tool calls before the first append-write. No primitive answers
"give me the end of this file." A `fit-wiki append-log` or
`fit-wiki record-decision` subcommand would collapse this into one call —
notably absent from the current CLI surface.

**5. Step 0 silently skipped in React mode.** Skills declare a
`### Step 0: Read Memory` in their procedure (kata-spec, kata-design,
kata-plan, kata-implement, kata-product-issue, kata-security-update,
kata-release-merge, kata-wiki-curate, kata-session). In all 4 React-mode
participant traces, the Ask body's self-contained scope eclipsed Step 0 — the
agent never opened its summary, MEMORY.md, or storyboard. Only STATUS.md was
consulted, and only for the specific spec id at hand.

**6. Decision block written out-of-order.** The protocol says every run opens
its weekly-log entry with a `### Decision` subheading. Observed: the agent
writes the entire Decision block *after* finishing domain work (25958784360
turn 218 onward, 25958034476 turn 36 onward). The block is reconstructed
retrospectively from memory of what just happened, not as an opening
commitment.

**7. Orchestration `Answer` stream-close races.** Run 25958784360 turns
254–267: two `mcp__orchestration__Answer` calls returned `Stream closed` (the
facilitator's session ended before the participant's wiki-write finished). The
PM fell back to text-only output, then re-tried `Answer` and succeeded. The
protocol's "domain work first, write memory second, answer last" ordering
loses the answer when memory writes are slow.

**8. Duplicate-work collision** (run 25958082600). SE participant was Asked to
fix issue #942 on branch `fix/issue-942-wiki-push-clean-tree`. After
implementing the fix locally (40+ turns), it ran `git push -u origin <branch>`
and discovered the branch already existed on origin — PR #943 already open by
a parallel run, with the same fix. The agent discarded its work and Answered
"PR #943 was already open." There's no take-this handshake before parallel
agents pick the same target — this is the MEMORY.md priority-index row 2
(`Parallel-domain-assess collision`, Owner=Coach, RFC #873).

**9. Interview Ask 2 lost** (run 25958852003 turn 89). The supervisor sent
Ask 2 (the job delivery); the participant agent harness errored without
processing it. Supervisor noticed and re-sent. Working as designed, but
evidence that the orchestration channel has no automatic retry — the
supervisor has to detect the absence and replay.

**10. `fit-wiki refresh` is a no-op against the current storyboard.** The
storyboard `wiki/storyboard-2026-M05.md` contains zero `<!-- xmr:... -->`
markers, so the regeneration loop has nothing to find. The coach's last
session-open header explicitly notes `bunx fit-wiki refresh ran no-op`. This
means XmR chart contents are either rendered by hand or pasted from
`bunx fit-xmr chart` output — and there's no idempotent "update all charts"
primitive being exercised. Either the storyboard template needs marker
emission or the skill needs to fall back to inline rendering.

### What the traces tell us about the protocol vs. its design

| Design intent | Observed reality |
|---------------|------------------|
| Tier 1 reads on every run | Skipped in React mode — Ask carries context |
| `### Decision` block opens each run entry | Written retrospectively at end of run |
| `fit-wiki memo` is the only inbox write path | 0 invocations in trace window; production use confirmed elsewhere via wiki git history |
| Stop hook publishes wiki commits | Reliable only when agent did NOT pre-commit (failure 1) |
| Summary ≤80 lines, log unbounded | Logs hit 25k-token Read cap by mid-week |
| MEMORY.md is the always-read priority index | Read 0 times across 6 traces |
| Approval write protocol is `Edit STATUS.md` → leave for Stop hook | Agents `cd wiki && git commit` inline, triggering failure 1 |
| `fit-wiki refresh` regenerates storyboard XmR blocks | No-ops — storyboard lacks the markers it scans for |
| 5 `fit-wiki` subcommands available | Only `push` (8 calls) reached the agent layer; `init`/`pull` are hook-only; `memo` is missing from trace window; `refresh` no-ops |

---

## Method note

Trace corpus was the only `Agent: React` runs available in the 90-day window
(12 total, 7 usable for memory-protocol analysis after splitting into
facilitator/participant) plus one Kata Interview run. Storyboard and
coaching workflows do not publish trace artifacts in this repository at the
time of study, so the protocol's behaviour in those modes is inferred from
skill documentation, weekly-log entries, and wiki git history rather than
direct observation. Read the protocol files in
`.claude/agents/references/memory-protocol.md` and
`.claude/agents/references/coordination-protocol.md`, the 16 kata SKILL.md
files, the `fit-wiki` source (`libraries/libwiki/`), the agent profiles in
`.claude/agents/`, and the wiki contents (MEMORY.md, STATUS.md, Home.md,
summaries, weekly logs, storyboard, metrics) to corroborate the synthesis.

The `fit-wiki memo` subcommand activity outside the trace window was
confirmed by running `git log --since="14 days ago" -p -- '*.md'` against
the wiki repo and observing inbox bullet additions in the canonical
`- YYYY-MM-DD from **<sender>**: <message>` format. The most recent visible
memo is from 2026-05-15 ("test undefined dir hunt").
