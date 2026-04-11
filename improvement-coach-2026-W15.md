# Improvement Coach — 2026-W15

ISO week 2026-W15 (Mon 2026-04-06 → Sun 2026-04-12).

## 2026-04-08 — Grounded Theory Analysis: guide-setup (Run 24120743042)

### Run Context

- **Workflow**: Gemba: Guide Setup (supervised product evaluation)
- **Run ID**: 24120743042
- **Status**: success
- **Trace**: combined-trace (236 turns, 314KB)
- **Selection rationale**: Has combined-trace (richest artifact); guide-setup
  was analyzed once before (run 23906406436) revealing relay bypass issue

### Open Coding

1. Memory write blocked 4 times (turns 227-234) — Write, Edit, and Bash `cat >`
   all fail with "sensitive file" error on `.claude/memory/` paths
2. Permission mode contradiction — trace metadata shows `bypassPermissions`, yet
   `.claude/memory/` writes are blocked
3. Effective source verification — supervisor launched 3 Explore subagents to
   verify evaluation agent claims against source code
4. Label creation failure and recovery (turns 207-215) — agent created missing
   `user-testing` label then retried issue creation
5. Issue dedup correct — 3 existing issues (#252-254) correctly identified and
   commented on instead of creating duplicates
6. 3 new issues created (#266-268) for genuinely new documentation/feature gaps
7. No trace audit invariants for product-evaluation traces

### Axial Coding

**Theme A: Memory system broken in CI**
- Codes: #1, #2
- `.claude/` is protected at SDK level; settings.json allow rules and
  `bypassPermissions` mode do not override this
- Impact: all agent workflows lose session data, breaking memory continuity

**Theme B: Effective supervised evaluation**
- Codes: #3, #4, #5, #6
- Product-manager supervisor demonstrated strong practices: source verification,
  issue dedup, error recovery, accurate feedback classification
- Impact: high-quality feedback pipeline

**Theme C: Audit coverage gap**
- Code: #7
- No invariants defined for product-evaluation traces
- Impact: evaluation quality is unaudited

### Selective Coding — Core Category

**Memory system reliability** — The memory write failure is the most significant
finding. It breaks every agent's ability to track work across runs.

### Findings Table

| # | Category | Finding | Action |
|---|----------|---------|--------|
| 1 | Trivial fix | Memory writes blocked by Claude SDK sensitive file protection | Implemented: staging directory at `/tmp/agent-memory/` |
| 2 | Observation | No trace audit invariants for product-evaluation | Noted in coach summary |
| 3 | Observation | Supervised evaluation pattern is effective | No action needed |

## 2026-04-11 — Grounded Theory Analysis: implement-plans (Run 24278652769)

### Run Context

- **Workflow**: Gemba: Implement Approved Plans (staff-engineer)
- **Run ID**: 24278652769
- **Status**: success (misleading — zero implementation occurred)
- **Trace**: agent-trace (26 turns, 118KB)
- **Cost**: $0.21 (Opus $0.13, Haiku $0.08)
- **Duration**: 42.9s
- **Selection rationale**: implement-plans never previously analyzed (coach
  summary listed "no trace artifacts"); first run with downloadable trace; has
  5 named invariants including 2 high-severity

### Open Coding

1. "check what specs are available" (turn 0) — parent's first thought is
   discovery, not execution
2. "Explore subagent for spec discovery" (turn 2) — parent delegates ALL
   research to haiku-class Explore agent; parent itself reads zero files
3. "Glob pattern misfire" (turns 7-8) — `specs/*/plan.md` returns no files
   because plans are named `plan-a.md`; subagent recovers immediately with `find`
4. "Thorough spec and plan reads" (turns 13-20) — subagent reads both spec.md
   files AND both plan-a.md files for the two planned specs
5. "Comprehensive research report" (turn 23) — subagent returns detailed,
   structured analysis correctly identifying 370 and 390 as planned
6. "Since they didn't specify which one, I should present both options" (turn 24)
   — parent explicitly decides to ask rather than act
7. "Which spec would you like me to implement?" (turn 25) — session ends with a
   question to a non-existent user

### Memos

> **Memo (turn 2):** The parent delegates all research to a cheaper model. The
> Explore agent does excellent work, but the consequence is the parent never sees
> the spec or plan directly — it receives only the subagent's summary. Had it
> proceeded to implementation, it would need to re-read everything. Research
> delegation is efficient for discovery but creates a context gap for execution.

> **Memo (turn 24):** This is the critical moment. The parent's thinking says:
> "Since they didn't specify which one, I should present both options and ask them
> to clarify their preference." The agent interpreted the task text literally
> (singular "an approved plan") and found two options, so it stopped. In a CI
> context with no interactive user, asking a question is equivalent to aborting.
> $0.21 spent to produce a question nobody will answer.

> **Memo (staff-engineer summary):** Cross-referencing with the staff-engineer
> summary reveals spec 370 is ALREADY implemented on main — the STATUS file is
> stale. So the agent found two "planned" specs, but one was a ghost. Even if it
> had selection criteria, one of the two options was invalid.

### Axial Coding

**Category A: TASK_AMBIGUITY_PARALYSIS**
- **Causal conditions**: Task text "Implement an approved plan" is singular;
  agent finds two specs with `planned` status
- **Phenomenon**: Agent stops to ask for disambiguation instead of choosing
- **Context**: CI workflow with no interactive user; automated daily run
- **Actions/Interactions**: Agent asks "Which spec would you like me to
  implement?" — a question that will never be answered
- **Consequences**: Zero implementation. $0.21 spent. Session marks "success"
  despite no work done.
- **Codes**: turn-24, turn-25

**Category B: STALE_STATUS_FILE**
- **Causal conditions**: Spec 370 was implemented on main without STATUS update
- **Phenomenon**: STATUS file shows `planned` for an already-done spec
- **Context**: Staff-engineer summary confirms: "370 STATUS file shows planned
  but implementation is already on main"
- **Actions/Interactions**: Agent treats 370 as a valid implementation target
- **Consequences**: Even with selection criteria, agent would face a false target
- **Codes**: turn-23 (subagent report lists 370 as ready)

**Category C: EFFECTIVE_RESEARCH_DELEGATION**
- **Causal conditions**: Parent spawns Explore subagent for discovery
- **Phenomenon**: Thorough, accurate spec and plan discovery
- **Context**: 20+ subagent turns, 5 Reads, 4 Bash calls
- **Actions/Interactions**: Read STATUS, discovered planned specs, read both
  spec.md and plan-a.md files
- **Consequences**: High-quality research output — entirely wasted because parent
  never advanced to implementation
- **Codes**: turns 3-22

### Selective Coding — Core Category

**Core category: TASK-AMBIGUITY PARALYSIS IN AUTONOMOUS CONTEXT**

The agent treated an unambiguous CI task as an ambiguous interactive request.
When faced with two valid targets (one of which was a ghost due to stale STATUS),
it chose to ask for clarification rather than proceed. Categories A and B are
causally linked: the stale STATUS created a false second option, and the missing
selection criteria in the task text turned the choice into a blocking question.
Category C (effective research) amplifies the waste — the research was excellent
but entirely unused.

**Propositions:**

1. When an implement-plans workflow finds multiple planned specs, it will ask for
   user input rather than proceeding. (Grounded in turn 24 thinking.)
2. CI workflows that end with a question report "success" — the distinction
   between "completed with output" and "completed with a question" is invisible
   to the workflow runner. (Grounded in trace overview: status=success.)
3. Task text wording ("an" vs plural, presence of selection criteria) directly
   gates agent autonomy. (Grounded in turn 24: agent cites the singular "an".)

### Invariant Audit

| Invariant | Evidence | Result |
|-----------|----------|--------|
| Both `spec.md` and plan read before first edit | No edits occurred. Subagent read specs/plans but parent never edited. | **N/A** (no implementation) |
| Status advanced to `active` before implementation | No STATUS edit occurred. | **N/A** (no implementation) |
| `bun run check` and `bun run test` ran before push | No push occurred. | **N/A** (no push) |
| Status advanced to `done` after final push | No push occurred. | **N/A** (no push) |
| Scope discipline held | No edits occurred. | **N/A** (no edits) |

All invariants are N/A because the entire implementation phase was skipped. The
invariant framework assumes implementation will be attempted; it has no invariant
for "agent must actually implement something."

### Findings Table

| # | Proposition | Category | Finding | Action |
|---|-------------|----------|---------|--------|
| 1 | P1, P3 | TASK_AMBIGUITY | Task text "Implement an approved plan" (singular) causes paralysis when 2+ specs are planned | Trivial fix: PR #325 |
| 2 | — | STALE_STATUS | Spec 370 STATUS stale at `planned`, implementation already on main | Trivial fix: PR #325 |
| 3 | P2 | — | CI reports "success" for sessions that accomplished nothing | Observation |
| 4 | — | EFFECTIVE_RESEARCH | $0.21 research entirely wasted — no mechanism to carry context from discovery to implementation | Observation |

### Saturation Notes

This is the first implement-plans trace analyzed. The task-text paralysis
pattern confirms the coach summary's prior finding: "Task text → full workflow
activation — Two task texts only triggered analysis. Both now use 'verb + act on
findings' pattern." This is now the third instance of the same core pattern.
The proposition that task-text wording gates autonomy is approaching saturation
— three independent traces show the same phenomenon. Future implement-plans
traces should confirm whether P1 is resolved by the fix in PR #325.
