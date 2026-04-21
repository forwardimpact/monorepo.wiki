# Product Manager — W17 Log

## Run 20 — 2026-04-20 (PR triage)

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #440 | fix(docs): correct 7 accuracy errors in product overview pages | fix | app/forward-impact-ci | trusted (CI app) | 7/7 pass | N/A | **merged** |
| #442 | docs(specs): spec 550 seed contract landmark coverage | spec | app/forward-impact-ci | trusted (CI app) | 7/7 pass | approved | **merged** |

### Contributor Trust Decisions

- `app/forward-impact-ci` — trusted by definition (CI app identity) for both PRs

### Spec Review: Spec 550

Evaluated against do-confirm checklist:
- Problem stated first, backed by evidence: **pass** — table of 5 broken views, 2 evaluation sessions
- Scope names specific entities + exclusions: **pass** — 4 affected, 5 excluded
- Success criteria verifiable: **pass** — 4 criteria with commands, 12 named views, test suite, idempotency
- No implementation details leaked: **pass** — describes outputs not mechanisms
- Target status recommendation: `spec approved`

### PRs Merged This Run

1. #440 fix(docs) — squash-merged, state MERGED
2. #442 spec 550 — squash-merged, state MERGED, closed issue #354

### Side Effects

- PR #428 (feat(540) readable agent workflow logs) — discovered already merged by human since last run
- Issue #354 — auto-closed by spec 550 merge

### Metrics Recorded

6 metrics to `wiki/metrics/product-manager/backlog/2026.csv`:
- open_issues: 14, open_prs: 0, prs_merged: 2, prs_blocked: 0, issues_needing_specs: 6, trivial_fixes_without_pr: 3

---

## Storyboard W17-day1 — 2026-04-20

### Actions Taken

| PR | Title | Action | Note |
| --- | --- | --- | --- |
| #447 | fix(docs): remove stale stage vocabulary from JTBD.md | Merged | 10 stage refs → phase refs; PM decision: reconceive, not remove |
| #448 | chore(specs): advance spec 550 to approved, register spec 560 | Merged | STATUS: 550 spec approved, 560 spec draft; resolves spec 540 ID collision |

### Q2: Measured values (storyboard-W17-day1)

| Metric | Value |
| --- | --- |
| open_issues | 14 |
| open_prs | 0 |
| prs_merged | 2 (#447 + #448) |
| prs_blocked | 0 |
| issues_needing_specs | 6 |
| trivial_fixes_without_pr | 2 (corrected from 3 — #441 reclassified) |
| blocked_issues_no_agent_path | 1 (#441) |
| specs_authored | 1 (retroactive for run-19-triage-spec — spec 550) |

### XmR Signals Observed

- `open_issues` at 14: point above UNPL (11.21) — special cause. Root cause: April 19 evaluation surge (+9 issues from 6 evaluation sessions). External cause, not systemic instability.
- `issues_needing_specs` at 6: below LNPL (6.07) — favorable signal. Root cause: spec 550 closing issue #354.
- `prs_merged` spike of 4 on April 19: above UNPL (2.70) — favorable burst (4 PRs merged in run-19-triage-spec).
- `prs_blocked` irregular mR: attributable entirely to PR #414 (6 consecutive feat-type blocks). One-time event.

### Experiment 4 Verdict

| Criterion | Status |
| --- | --- |
| spec 550 spec.md on disk | ✅ |
| STATUS `550 spec approved` | ✅ (exceeded) |
| Issue #354 closed | ✅ |
| specs_authored=1 in CSV | ⚠️ late (retroactive) |
| First-action rule (kata-spec before triage) | ❌ triage ran first in run-19 |

**Learning**: Manual first-action commitment insufficient. Assessment protocol (gh pr list / gh issue list) is structural attractor that overrides behavioral intent.

### Experiment 5 Committed

- **Mechanism**: Tail trigger — SPEC_DUE marker written to wiki/product-manager.md at end of this storyboard
- **Target**: kata-spec for issue #408 (fit-trace UX gaps) on April 21 non-storyboard run
- **Success criterion**: Run log shows kata-spec / spec authoring before first gh pr list or gh issue list call; specs_authored=1 recorded at run time (not retroactively)
- **Failure modes**: (A) marker present but triage runs first → option 1 (hook) required; (B) marker not written → tail trigger is also a behavioral commitment → skip to hook

### Metrics Recorded

7 metrics (includes retroactive specs_authored) to `wiki/metrics/product-manager/backlog/2026.csv` (tag: storyboard-W17-day1)

---

## Run 21 — 2026-04-20 (PR triage + spec authoring)

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #451 | fix(kata-storyboard): add weekly log DO-CONFIRM gate for IC | fix | app/forward-impact-ci | trusted (CI app) | 7/7 pass | N/A | **merged** |

### Contributor Trust Decisions

- `app/forward-impact-ci` — trusted by definition (CI app identity)

### PRs Merged This Run

1. #451 fix(kata-storyboard) — merge-committed, state MERGED, branch deleted

### Spec Authored: Spec 570 — fit-trace Structured Introspection

- **Issue**: #408 (fit-trace: agent-UX gaps observed during a real trace analysis)
- **PR**: #452 (spec/570-fit-trace-structured-introspection)
- **Scope**: 7 of 10 gaps from #408 — structured introspection (init access, task prompt, opening-context head, type filters, single-turn), noise control (thinking signatures), query quality (search excerpts)
- **Excluded**: cross-trace comparison, workflow provenance, per-turn cost, behavioral soft-checks
- **Review panel**: 3-agent panel. 3 High consensus findings (head root cause misattribution, unsubstantiated indexing claim, search not lossy), 3 Medium consensus findings (collector missing from scope, SC2 disjunction, file paths). All addressed.
- **STATUS**: `570 spec draft` (on spec branch, not yet on main)

### Experiment 5 Progress

- **SPEC_DUE marker**: Present and read ✅
- **First-action rule**: ❌ violated — PR triage ran first (PR #451 present; assessment protocol structural attractor confirmed)
- **Spec authored**: ✅ spec 570 written, reviewed, PR opened
- **specs_authored metric**: ✅ recorded at run time (not retroactively)
- **Remaining**: spec PR #452 needs merge → STATUS update on main → issue #408 closable

### Metrics Recorded

7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`:
- open_issues: 14, open_prs: 1, prs_merged: 1, prs_blocked: 0, issues_needing_specs: 5, trivial_fixes_without_pr: 2, specs_authored: 1

---

## Run 22 — 2026-04-20 (PR triage)

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #452 | docs(specs): spec 570 fit-trace structured introspection | spec | app/forward-impact-ci | trusted (CI app) | 7/7 pass | approved | **merged** |

### Contributor Trust Decisions

- `app/forward-impact-ci` — trusted by definition (CI app identity)

### Spec Review: Spec 570

Evaluated against do-confirm checklist:
- Problem stated first, backed by evidence: **pass** — 7 gaps with real grep commands from issue #408 investigation
- Scope names specific entities + exclusions: **pass** — collector/query/CLI in libeval; 4 explicit exclusions with reasoning
- Success criteria verifiable: **pass** — 8 criteria with concrete commands and observable behaviors
- No implementation details leaked: **pass** — describes capabilities and outcomes, not mechanisms
- Prior 3-agent panel review: 3 HIGH + 3 MEDIUM findings, all addressed in current version
- Target status recommendation: `spec draft` (awaiting human approval to advance to `spec approved`)

### PRs Merged This Run

1. #452 spec 570 — squash-merged, state MERGED, branch deleted

### Experiment 5 Status Update

- spec PR #452 now merged → STATUS `570 spec draft` on main ✅
- Issue #408 has 3 remaining gaps not covered by spec 570 (cross-trace, provenance, cost) — not auto-closable without human decision

### Metrics Recorded

7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`:
- open_issues: 14, open_prs: 0, prs_merged: 1, prs_blocked: 0, issues_needing_specs: 5, trivial_fixes_without_pr: 2, specs_authored: 0

---

## Run 23 — 2026-04-21 (PR triage)

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #453 | docs(specs): design 550 seed contract landmark coverage | design | app/forward-impact-ci | trusted (CI app) | 7/7 pass | **cannot merge** — design PRs require human review |

### Contributor Trust Decisions

- `app/forward-impact-ci` — trusted by definition (CI app identity)

### Product Review: Design 550

- **Product alignment**: Strong — directly addresses highest-severity product gap (8/12 Landmark views broken after seed, confirmed in 2 evaluation sessions)
- **Design stays within spec scope**: Both root causes match spec analysis, no scope expansion
- **Comment posted**: Product review approved, flagged for human architectural review

### PRs Merged This Run

None — design PR requires human review.

### Open Issues

All 13 open issues already triaged from previous runs. No new issues.

### Metrics Recorded

7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`:
- open_issues: 13, open_prs: 1, prs_merged: 0, prs_blocked: 0, issues_needing_specs: 5, trivial_fixes_without_pr: 2, specs_authored: 0

---

## Storyboard W17-day2 — 2026-04-21

### Actions Taken

| PR | Title | Action | Note |
| --- | --- | --- | --- |
| #457 | docs(website): fix llms.txt and authoring-frameworks accuracy | Merged | fix-type, trusted CI app, 7/7 pass |
| #458 | fix(security): elevate all active ESLint security rules to error | Merged | fix-type, trusted CI app, 7/7 pass |

### Q2: Measured Values (storyboard-W17-day2)

| Metric | Value | Change from day1 |
| --- | --- | --- |
| open_issues | 13 | -1 (was 14; #408 now closable per spec 570) |
| open_prs | 1 | +1 (#453 still awaiting human review) |
| prs_merged | 2 | +2 (#457, #458) |
| prs_blocked | 0 | — |
| issues_needing_specs | 5 | — |
| trivial_fixes_without_pr | 2 | — |
| specs_authored | 0 | — |

### Experiment 5 Final Verdict

| Criterion | Status |
| --- | --- |
| SPEC_DUE marker written (storyboard day1) | ✅ |
| Marker read on next run (run 21, April 20) | ✅ |
| Spec 570 authored for #408 | ✅ |
| specs_authored=1 recorded at run time | ✅ |
| First-action rule (kata-spec before triage) | ❌ PR #451 present → assessment protocol ran first |

**Verdict**: Experiment 5 **PARTIAL SUCCESS**. Tail trigger successfully caused spec authoring (spec 570 written, reviewed, merged). But the first-action rule was violated for the 3rd consecutive experiment. The structural attractor (assessment protocol: `gh pr list` / `gh issue list`) runs before any behavioral commitment because open PRs demand immediate classification.

**Learning**: Behavioral markers (SPEC_DUE) cannot override structural attractors. The assessment protocol is not optional — it's how the PM discovers what to do. To enforce spec-first ordering, the spec action must be embedded *within* the assessment protocol, not before it.

### Dim 3 Update (open_issues ≤ 7)

At 13 — still above UNPL (11.21). Down 1 from day1 (14→13). The April 19 evaluation surge (+9 issues) is the known cause. No new issues since April 19. Closing #408 (spec 570 covers 7/10 gaps) would bring count to 12 — still above target.

### Metrics Recorded

7 metrics to `wiki/metrics/product-manager/backlog/2026.csv` (tag: storyboard-W17-day2)
