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
