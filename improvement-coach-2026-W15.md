# Improvement Coach — 2026-W15

ISO week 2026-W15 (Mon 2026-04-06 → Sun 2026-04-12).

## 2026-04-08 — Grounded Theory Analysis: guide-setup (Run 24120743042)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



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

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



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
   structured analysis correctly identifying 0370 and 0390 as planned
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
> summary reveals spec 0370 is ALREADY implemented on main — the STATUS file is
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
- **Causal conditions**: Spec 0370 was implemented on main without STATUS update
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
| 2 | — | STALE_STATUS | Spec 0370 STATUS stale at `planned`, implementation already on main | Trivial fix: PR #325 |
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

## 2026-04-11 — Grounded Theory Analysis: summit-setup (Run 24290929444)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Run Context

- **Workflow**: Gemba: Summit Setup (supervised product evaluation)
- **Run ID**: 24290929444
- **Status**: failure (error_max_turns — supervisor budget exhausted)
- **Trace**: combined-trace (58 entries, 11 supervisor turns)
- **Cost**: $0.52 (all Opus)
- **Duration**: 1m 21s
- **Selection rationale**: User-directed focus on summit-setup; failed run
  preferred over cancelled run (24290438738, no trace); first summit-setup trace

### Open Coding

1. "read the relevant wiki files" (turn 0) — supervisor plans multi-step
   research before briefing
2. "Read product-manager.md" (turns 2-3) — standard memory read
3. "Skill gemba-product-evaluation" (turns 4-5) — skill activation succeeds
4. "Step 0 — reading memory and context" (turns 6-9) — wiki, MEMORY.md reads
5. "npm view @forwardimpact/summit version" → "0.1.0" (turns 20-25) — npm
   verification and package.json reads
6. "Read bin/fit-summit.js", "Read src/index.js" (turns 26-29) — unnecessary
   implementation file reads (supervisor doesn't need CLI source code)
7. "ls summit.yaml" → "No such file or directory" (turn 34-35) — supervisor
   checks monorepo root, but summit.yaml was prepared in agent workspace
8. "Cancelled: parallel tool call errored" (turn 37) — cascading cancellation
   wastes a Read
9. "Glob **/summit.yaml" → "data/activity/raw/activity/summit.yaml" (turns
   42-43) — recovery search finds the generated file elsewhere
10. "File content exceeds maximum allowed tokens" (turn 50) — 10817 > 10000
    token limit on generated summit.yaml
11. "Read levels.yaml", "ls disciplines/" (turns 54-57) — still verifying data
    consistency when max_turns hit

### Memos

> **Memo (turn 0):** The supervisor correctly follows the product-evaluation
> flow by gathering context before briefing. But it doesn't know its 10-turn
> budget. The research plan is appropriate for a 20-turn budget — reading wiki,
> invoking the skill, checking the product, verifying the workspace. At 10 turns,
> there's no room for actual briefing.

> **Memo (turn 34-35):** The supervisor checks summit.yaml at the monorepo root
> (its CWD), but the workflow copied it to `$agent_dir/summit.yaml`. The
> supervisor can't know the agent's workspace path — it should trust the task
> description that says "the workspace is already prepared" and not verify
> manually. This wrong-directory check triggers 2-3 recovery turns.

> **Memo (end):** The relay loop at supervisor.js line 123 sees
> `supervisorResult.error` (error_max_turns) and returns
> `{ success: false, turns: 0 }`. The agent process was never launched. $0.52
> for zero agent work. The distinction between "supervisor failed to brief" and
> "evaluation failed" is invisible in the run conclusion.

### Axial Coding

**Category A: SUPERVISOR_TURN_BUDGET_EXHAUSTION**
- Causal conditions: Hardcoded `maxTurns: 10` at supervisor.js line 508
- Phenomenon: Supervisor uses 100% of turn budget on research
- Context: First-ever Summit evaluation; supervisor needs to learn the product
- Actions/Interactions: 22 tool calls (all Reads/Globs/Bash), zero text messages
- Consequences: Agent never started; $0.52 wasted; run reports failure
- Codes: all turns 0-57

**Category B: WRONG_DIRECTORY_CONFUSION**
- Causal conditions: summit.yaml at `$agent_dir/`, supervisor CWD is monorepo
- Phenomenon: "No such file or directory" on summit.yaml at monorepo root
- Actions/Interactions: Glob recovery, additional reads to locate file
- Consequences: 2-3 turns consumed on recovery, exceeding budget
- Codes: turns 34-43

**Category C: UNNECESSARY_IMPLEMENTATION_READING**
- Causal conditions: Supervisor reads bin/fit-summit.js and src/index.js
- Phenomenon: 2 turns spent on CLI source code irrelevant to briefing
- Consequences: 10-20% of budget spent on low-value reads
- Codes: turns 26-29

### Selective Coding — Core Category

**Core category: SUPERVISOR TURN BUDGET EXHAUSTION IN NEW PRODUCT EVALUATIONS**

The supervisor's hardcoded 10-turn limit is structurally insufficient for
first-time product evaluations. The guide-setup evaluation succeeded because the
supervisor had prior context; Summit was new and required more research turns.
Categories B and C amplified the problem but are not root causes — even with
perfect efficiency, the legitimate research requirements (wiki + skill +
product page + npm + workspace + briefing) demand 10-12 turns.

**Propositions:**
1. A supervisor with maxTurns 10 will fail to brief the agent in any first-time
   product evaluation. (Grounded in all turns.)
2. Increasing supervisor maxTurns to 20 will resolve the immediate failure
   while relay loop maxTurns (200) still caps total cost.
3. The supervisor checking monorepo root for agent workspace files will fail
   for any supervised workflow with an isolated agent workspace.

### Invariant Audit

No product-evaluation invariants exist (same gap as W15 guide-setup finding).

### Findings Table

| # | Category | Finding | Action |
|---|----------|---------|--------|
| 1 | Trivial fix | Supervisor maxTurns: 10 too low; increase to 20 | PR #330 |
| 2 | Observation | Supervisor checks wrong directory for agent workspace files | Noted |
| 3 | Observation | No product-evaluation invariants to audit | Noted (repeat) |

### Saturation Notes

First summit-setup trace. The BUDGET_EXHAUSTION pattern is new — not seen in
prior product evaluations where the supervisor had context from earlier runs.
The TASK-AMBIGUITY PARALYSIS pattern from implement-plans is absent — different
root cause (structural limit vs ambiguity). P1 predicts the next summit-setup
run will succeed after the fix. Future runs should confirm.
