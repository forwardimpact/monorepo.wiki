# Improvement Coach — 2026-W16

ISO week 2026-W16 (Mon 2026-04-13 → Sun 2026-04-19).

## 2026-04-15 — Team Storyboard Planning Meeting

### Decision

**Surveyed:** All five domain agent summaries and W16 weekly logs. No storyboard
file exists for April 2026 — this is a planning meeting. Checked workflow run
history (27 Kata runs visible, 16 success / 10 failure / 1 in-progress). Read
specs/STATUS for pipeline state. Confirmed 2340 tests passing, 0 failing.
Main branch CI green.

**Alternatives:** (1) Facilitate team storyboard planning meeting — create the
April storyboard. (2) Run 1-on-1 coaching session — several agents due. (3)
Act on prior findings — open blockers in coach summary.

**Chosen:** Team storyboard planning meeting via `kata-storyboard`. Created
`wiki/storyboard-2026-M04.md`.

**Rationale:** No storyboard exists for the current month. The planning meeting
establishes the shared Challenge, Target Condition, and Current Condition that
all subsequent coaching sessions and experiments reference. This must happen
before any 1-on-1 sessions this month.

### Meeting type

Planning (first storyboard of April 2026).

### Five Coaching Kata Questions

**Q1: What is the target condition?**

Established in this planning meeting. By 2026-04-30: workflow success rate ≥ 85%
(from 59%), open issues ≤ 8 (from 11), security audit ≥ 3/8 topics (from 1/8),
doc review ≥ 5/8 topics (from 3/8), zero formatting regressions per week (from
2+), stale draft specs ≤ 1 (from 2).

**Q2: What is the actual condition now?**

Measured from workflow runs, wiki summaries, and repo state:

- Workflow success rate: 59% (16/27 runs). 2026-04-13 cluster: 7/7 failures.
- Open issues: 11 (7 need specs, 3 are trivial doc fixes with no PR).
- Security audit: 1/8 topics (stuck 14+ days). 6 CVEs patched via overrides.
- Doc review: 3/8 topics. Reference had 22 errors (most stale topic).
- Formatting: 22 files fixed on main in W16 across 2 release-engineer runs.
- Specs: 2 at draft (260, 480), 2 awaiting approval (440, 450).
- Tests: 2340 pass, 0 fail. Main CI green.
- Basecamp macOS `sed -i`: 8th consecutive mention, no progress.

**Q3: What obstacles prevent reaching the target condition?**

Current obstacle → **Formatting regressions on main.** The release engineer has
reported this for multiple consecutive weeks. PRs merge without passing format
checks. Root cause: no enforced pre-merge format gate.

Other known obstacles:
- Security audit coverage stalled at 1/8
- 2026-04-13 failure cluster (7/7, root cause unknown)
- 3 trivial fixes untouched for days
- Basecamp macOS blocker at 8 mentions
- 2 specs (440, 450) blocking implementation pipeline

**Q4: What is the next step? What do you expect?**

Experiment 1: Investigate the branch protection / CI configuration gap that
allows unformatted code to land on main. Expected outcome: we identify the
specific misconfiguration and propose a fix (required status check, pre-merge
hook, or CI gate).

**Q5: When can we see what we learned?**

Next coaching session (next scheduled improvement coach run). The investigation
is a one-time analysis — results will be available immediately.

### Current condition — key numbers

| Metric | Value |
| --- | --- |
| Kata runs (total visible) | 27 |
| Kata success rate | 59% (16/27) |
| Open issues | 11 |
| Open PRs | 0 |
| Tests passing | 2340 |
| Tests failing | 0 |
| Packages released W16 | 35 |
| Security audit topics | 1/8 |
| Doc review topics | 3/8 |
| Format regressions (files, W16) | 22 |
| Specs implemented W15-W16 | 3 (400, 420, 430) |
| Specs awaiting approval | 2 (440, 450) |
| Stale draft specs | 2 (260, 480) |

### Obstacle addressed

Formatting regressions on main (selected as current obstacle for Experiment 1).

### Experiment status

- **Prior experiments:** None (first storyboard).
- **Next experiment:** Investigate format enforcement gap in branch protection /
  CI configuration. Expected: identify specific misconfiguration.

## 2026-04-15 — Trace Analysis: Daily Meeting (1-on-1 coaching)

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
