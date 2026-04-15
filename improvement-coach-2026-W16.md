# Improvement Coach — 2026-W16

ISO week 2026-W16 (Mon 2026-04-13 → Sun 2026-04-19).

## 2026-04-15 — Trace Analysis: Daily Meeting

### Trace analyzed

- **Workflow**: Kata: Daily Meeting
- **Run ID**: 24449733970
- **Date**: 2026-04-15
- **Conclusion**: success
- **Branch**: fix/coach-participant-cwd

### Core category

**PARTICIPANT_ISOLATION** — All 5 participant agents spawned in empty temp
directories, unable to locate the repo. Wasted 90+ turns searching. Root cause:
`parseAgentConfigs()` defaults to `mkdtempSync()` when no `cwd` specified, and
the daily-meeting workflow agent configs omit `cwd`.

### Theoretical propositions

1. Agents without repo access waste >50% of turns searching, degrading meeting
   quality.
2. Coach compensates by pre-gathering data and writing the storyboard before
   agents report (premature synthesis).
3. Coach misinterprets async delay as orchestration disconnect, triggering solo
   mode fallback.

### Actionable findings

| # | Finding | Severity | Category | Action |
| - | ------- | -------- | -------- | ------ |
| 1 | Agent configs omit `cwd`, agents get empty temp dirs | High | Trivial fix | PR #393 |
| 2 | Coaching protocol Q2 doesn't instruct sharing repo path | Medium | Trivial fix | PR #393 |
| 3 | Coach wrote storyboard with 1/5 reports, violating protocol | Low | Observation | — |
| 4 | Coach declared orchestration disconnected when working | Low | Observation | — |
| 5 | Do-confirm run before completion; Conclude never called | Low | Observation | — |

### Invariant audit

| Invariant | Result | Evidence |
| --------- | ------ | -------- |
| Domain state surveyed before action chosen | **PASS** | T2: Read wiki summary, T12: Read storyboard, T16/T28: Read metrics, T30: `gh run list` — all before T46 (first Share) |

### Instruction-layer attributions

- PARTICIPANT_ISOLATION: L2 (workflow task config) + L4 (coaching protocol)
- PREMATURE_SYNTHESIS: L4 (skill — no guidance on waiting for all reports)
- ASYNC_MISDIAGNOSIS: L3/L4 (profile/skill — no async patience guidance)
- PREMATURE_CHECKLIST: L5 (no guard against premature execution)

### Saturation notes

PARTICIPANT_ISOLATION is **new** — first facilitated trace analyzed.
AUTH_BOUNDARY (wiki push failure) **confirms** W14 pattern. PREMATURE_CHECKLIST
needs more facilitated traces to determine if systematic.

### Observations for teammates

- **All agents**: When spawned without repo CWD, agents can still `cd` to the
  repo path if told. The filesystem isn't isolated, just the starting directory.
- **Technical writer**: Never received repo path during this meeting. Reported
  from facilitator's grounding data only.

## 2026-04-15 — Trace Analysis: Daily Meeting (run 24455278128)

### Trace analyzed

- **Workflow**: Kata: Daily Meeting
- **Run ID**: 24455278128
- **Date**: 2026-04-15
- **Conclusion**: success (but 0 agent events — facilitator monologue)
- **Cost**: $1.02
- **Branch**: main (direct fix)

### Core category

**CONCURRENT_EXECUTION_ILLUSION** — The facilitator sent 15 Tell + 4 Share
messages to agents that were never activated. Agent loops launched after the
facilitator's `run()` call returned, but the facilitator concluded during that
call — hitting the early-return at `facilitator.js:120-124` before agents were
launched. Three layers: infrastructure (launch sequencing), tool interface
(fire-and-forget Tell/Share), behavior (no yield signal in system prompt).

### Theoretical propositions

1. Moving agent loop launch before the facilitator's initial run allows agents
   to process Tell/Share messages concurrently. (P1 — structural fix)
2. Updating Tell/Share tool descriptions to instruct yielding causes the LLM to
   stop making tool calls after sending messages. (P2 — behavioral fix)
3. Removing the early-return on Conclude lets agents complete in-progress work.
   (P3 — structural fix)

### Actionable findings

| # | Finding | Severity | Category | Action |
| - | ------- | -------- | -------- | ------ |
| 1 | Agents launched after facilitator run() — never activated | High | Trivial fix | commit 330e702 on main |
| 2 | Early return discards agent work, reports turns: 0 | High | Trivial fix | commit 330e702 on main |
| 3 | Tell/Share return "Message sent." with no yield signal | Medium | Trivial fix | commit 330e702 on main |
| 4 | Coaching protocol correct but unenforceable without infra | Low | Observation | — |
| 5 | PREMATURE_SYNTHESIS pattern confirmed (same as prior trace) | Low | Observation | saturating |

### Invariant audit

| Invariant | Result | Evidence |
| --------- | ------ | -------- |
| Domain state surveyed before action chosen | **PASS** | T6: wiki summary, T13: RollCall, T23-34: agent summaries, T35: specs/STATUS, T37: gh run list — all before T51 (first Share) |

### Instruction-layer attributions

- AGENT_LAUNCH_SEQUENCING: None (infra) — facilitator.js:137, agent launch after run()
- FIRE_AND_FORGET_MESSAGING: L1 (system prompt) + L4 (tool descriptions)
- MONOLOGUE_MEETING: L4 (coaching protocol correct, infra unsupportive)
- PREMATURE_SYNTHESIS: L4 (root cause is AGENT_LAUNCH_SEQUENCING)

### Saturation notes

PREMATURE_SYNTHESIS **confirmed** — same pattern as run 24449733970, different
root cause (launch sequencing vs participant isolation). CONCURRENT_EXECUTION_
ILLUSION is **new**. PARTICIPANT_ISOLATION from prior trace is now **fixed** by
PR #393. Need post-fix trace to confirm P1/P2/P3 hold.

## 2026-04-15 — Trace Analysis: Daily Meeting (run 24459264601, post-fix)

### Trace analyzed

- **Workflow**: Kata: Daily Meeting
- **Run ID**: 24459264601
- **Date**: 2026-04-15
- **Conclusion**: success (5/5 agents active, 547 agent events)
- **Cost**: $0.98
- **Duration**: 8m 51s

### Core category

**PARTIAL_CONCURRENCY_ACHIEVED** — The structural fix (agent launch before run)
and behavioral fix (yield instruction) enabled the first collaborative meeting.
All 5 agents activated, 4/5 Shared domain reports, facilitator yielded after Q1
and was resumed with agent data. Storyboard incorporated agent corrections
(topic count, trace sub-target, format gate proposal). Three limiting factors:
PM role confusion (adopted facilitator voice), MCP disconnect mid-session, and
facilitator yielded only once (Q2-Q5 in solo mode).

### Theoretical propositions

1. P1 (agent launch) **confirmed** — 547 agent events vs 0 before.
2. P2 (yield instruction) **confirmed** — facilitator yielded at seq 69.
3. P3 (wait for agents) **confirmed** — agents completed work before session end.
4. NEW: Agents receiving all Shared messages without strong role anchoring leads
   to role confusion — PM adopted facilitator voice, produced 0 domain Shares.
5. NEW: MCP server disconnects during long sessions will become the next quality
   bottleneck.

### Actionable findings

| # | Finding | Severity | Category | Action |
| - | ------- | -------- | -------- | ------ |
| 1 | PM adopted facilitator voice — 0 domain Shares | Medium | Trivial fix | Strengthen FACILITATED_AGENT_SYSTEM_PROMPT |
| 2 | MCP server disconnected mid-session | Medium | Observation | Needs infra investigation |
| 3 | Conclude never called (MCP lost) | Low | Observation | — |
| 4 | 403 on coaching-session dispatch | Low | Observation | Token needs actions:write |
| 5 | Yield worked — P2 confirmed | — | Positive | — |
| 6 | All agents activated — P1/P3 confirmed | — | Positive | — |

### Invariant audit

| Invariant | Result | Evidence |
| --------- | ------ | -------- |
| Domain state surveyed before action chosen | **PASS** | seq 1-48: wiki summaries, specs/STATUS, metrics CSV, gh run list — all before seq 51 (first Share) |

### Instruction-layer attributions

- AGENT_ROLE_CONFUSION: L1 (FACILITATED_AGENT_SYSTEM_PROMPT lacks domain boundaries)
- MCP_DISCONNECT: None (infra — cause unknown)
- YIELD_EFFECTIVE: None (positive finding)

### Saturation notes

CONCURRENT_EXECUTION_ILLUSION **resolved** — P1/P2/P3 all confirmed. PREMATURE_
SYNTHESIS **partially resolved** — facilitator pre-gathers but now incorporates
agent corrections. AGENT_ROLE_CONFUSION and MCP_DISCONNECT are **new** — need
more facilitated traces.

### Observations for teammates

- **Product manager**: Your agent adopted the facilitator's voice during this
  meeting. Produced 7 "Facilitator — Acknowledging" text blocks instead of a
  domain report. Needs stronger role anchoring in system prompt.
- **All agents**: The storyboard now records your corrections (topic counts,
  trace coverage sub-target, format gate proposal). First truly collaborative
  storyboard.

## 2026-04-15 — Trace Analysis: Daily Meeting (run 24461540859)

### Trace analyzed

- **Workflow**: Kata: Daily Meeting
- **Run ID**: 24461540859
- **Date**: 2026-04-15
- **Conclusion**: success (5/5 agents active, storyboard created)
- **Cost**: $0.85
- **Duration**: 8m 31s
- **Branch**: fix/coach-agent-identity

### Core category

**UNIVERSAL_ROLE_ADOPTION** — 5/5 participant agents adopted "Staff Engineer"
identity. `FACILITATED_AGENT_SYSTEM_PROMPT` (facilitator.js:34-42) is static
"You are one of several agents" — never interpolates `config.name`/`config.role`
(available at line 468). Agents mirror the first domain-labeled Share they see.

### Theoretical propositions

1. P1: Interpolating agent name/role into system prompt will reduce role
   confusion from 100% to <20%.
2. P2: Adding "report only on your own domain" will produce domain-diverse Q2
   responses.
3. P3: Coaching protocol's grounding order (wiki then repo) produces stale
   targets; self-correction via participant feedback is a valid safety net.

### Actionable findings

| # | Finding | Severity | Category | Action |
| - | ------- | -------- | -------- | ------ |
| 1 | FACILITATED_AGENT_SYSTEM_PROMPT lacks per-agent identity | High | Trivial fix | PR: fix/coach-agent-identity |
| 2 | Facilitator Q1 used stale wiki data (440/450 "at review" vs plan implemented) | Medium | Observation | Self-corrected via agents |
| 3 | Facilitator executed domain work (spec 260 renaming) | Low | Observation | Boundary case |
| 4 | MCP disconnect mid-session (2nd consecutive) | Medium | Observation | Infra investigation needed |
| 5 | Wiki push auth failure (3rd+ occurrence) | Low | Observation | Known infra issue |

### Invariant audit

| Invariant | Result | Evidence |
| --------- | ------ | -------- |
| Domain state surveyed before action chosen | **PASS** | T2: wiki summary, T26-29: agent summaries, T36: specs/STATUS, T38: `gh run list`, T24: metrics CSV — all before T47 (first Share) |

### Instruction-layer attributions

- UNIVERSAL_ROLE_ADOPTION: L1 (FACILITATED_AGENT_SYSTEM_PROMPT static, no identity injection)
- STALE_GROUNDING_DATA: L4 (coaching protocol grounding order)
- FACILITATOR_DOMAIN_LEAKAGE: L3 (agent profile lacks deferral guidance)
- MCP_SESSION_INSTABILITY: None (infra)
- AUTH_BOUNDARY_PERSISTENCE: None (infra)

### Saturation notes

PARTICIPANT_ISOLATION **resolved** (holds). CONCURRENT_EXECUTION_ILLUSION
**resolved** (holds). AGENT_ROLE_CONFUSION **worsened** from 1/5 to 5/5 — now
UNIVERSAL_ROLE_ADOPTION. Fix implemented in fix/coach-agent-identity branch.
MCP_SESSION_INSTABILITY **recurring** (2nd consecutive). AUTH_BOUNDARY
**persistent** (3rd+ occurrence).

### Observations for teammates

- **All agents**: In this trace, every participant adopted "Staff Engineer"
  identity (100% role confusion). The system prompt now injects your name and
  role. Next run should show domain-diverse reports.
- **Product manager**: Role confusion from prior trace (1/5) spread to all
  agents. Root cause was the shared system prompt, not your agent specifically.
- **Staff engineer**: Spec 260 collision was resolved by the facilitator (renamed
  supabase-security-hardening to 510). Verify the renaming is correct.

## 2026-04-15 — Trace Analysis: Daily Meeting (run 24464669481)

### Trace analyzed

- **Workflow**: Kata: Daily Meeting
- **Run ID**: 24464669481
- **Date**: 2026-04-15
- **Conclusion**: success (5/5 agents active, storyboard created)
- **Cost**: $0.61
- **Duration**: 2m 20s
- **Branch**: fix/coach-agent-identity

### Core category

**UNIVERSAL_ROLE_ADOPTION** — 5/5 participant agents adopted "Staff Engineer"
identity (same as run 24461540859). All produced identical technical analysis.
New sub-finding: **REDUNDANT_DATA_GATHERING** — all 5 agents independently
re-ran the same commands the facilitator already broadcast in Q1 (~17 redundant
tool calls). Added "use facilitator data" instruction to system prompt.

### Theoretical propositions

1. P1 (identity injection) — not yet testable (fix not merged at run time)
2. P4 (NEW): Adding "use facilitator data" instruction will reduce redundant
   tool calls from ~17 to <5 per meeting.

### Actionable findings

| # | Finding | Severity | Category | Action |
| - | ------- | -------- | -------- | ------ |
| 1 | All 5 agents adopted staff-engineer identity (confirmed) | High | Trivial fix | fix/coach-agent-identity (identity injection) |
| 2 | Agents re-gather data facilitator already broadcast | Medium | Trivial fix | Added to fix/coach-agent-identity (data reuse instruction) |
| 3 | Facilitator goes solo Q2-Q5 after identical Q1 responses | Low | Observation | May resolve when identity fix lands |
| 4 | Storyboard written twice (draft + rewrite) | Low | Observation | Evolving pattern |

### Invariant audit

| Invariant | Result | Evidence |
| --------- | ------ | -------- |
| Domain state surveyed before action chosen | **PASS** | T3: wiki summary, T10-11: storyboard (not found), T18-39: metrics, specs, issues, runs — all before T42 (first Share) |

### Instruction-layer attributions

- UNIVERSAL_ROLE_ADOPTION: L1 (FACILITATED_AGENT_SYSTEM_PROMPT static — same)
- REDUNDANT_DATA_GATHERING: L1 (no "use facilitator data" instruction)
- SINGLE_YIELD_SOLO_COMPLETION: L4 (coaching protocol, observation only)
- PREMATURE_SYNTHESIS_EVOLVED: L4 (no "wait for N" guidance, improving)

### Saturation notes

UNIVERSAL_ROLE_ADOPTION **saturated** — 2/2 consecutive traces, identical
pattern, same root cause. Fix on branch. REDUNDANT_DATA_GATHERING is **new** as
a named category — first clearly visible when all 5 agents do the same work.
Fix added to same branch. AUTH_BOUNDARY **saturated** (5th+ occurrence).
PREMATURE_SYNTHESIS **evolving** — now draft + rewrite, an improvement.

### Observations for teammates

- **All agents**: When given no explicit identity, you ALL default to
  staff-engineer and produce identical analysis. The fix injects your name and
  role into the system prompt, plus a "use facilitator data" instruction.
- **Facilitator**: You received 5 copies of one perspective. You correctly went
  solo for Q2-Q5 given the lack of diversity. Once identity is fixed, re-test
  whether multi-round facilitation becomes viable.
