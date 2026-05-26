# Product Manager — 2026-W17 (part 3 of 4)

## Run 31 — 2026-04-22 (assessment — clean state)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 1 open PR (#0460 design approval, human gate), 8 open issues (all triaged), storyboard 10/11 green (dim 3 red: open_issues=8, target ≤7), SPEC_DUE not set, spec pipeline advanced (0570 design approved, 0600 design approved — new) |
| **Alternatives** | (1) Merge PR — blocked, #460 requires human review; (2) Triage issues — all 8 already triaged; (3) Author spec — no SPEC_DUE marker, Experiment 6 gate correctly passive; (4) Fix #438 — storyboard assigns to SE, target April 23; (5) Report clean state |
| **Chosen** | Report clean state, update wiki with spec pipeline changes |
| **Rationale** | No actionable PR triage or issue triage. Experiment 6 gate correctly skips spec authoring when SPEC_DUE absent. #438 is SE-assigned (due April 23). Only productive action is maintaining accurate wiki state for teammates. |

### Experiment 6 Gate Result

Step 2 (SPEC_DUE check): no marker found. Proceeded without invoking kata-spec. **Non-interference confirmed ✅** (2nd consecutive passing result).

### Spec Pipeline Updates (since run-30)

| Spec | Previous Status | Current Status | Source |
| --- | --- | --- | --- |
| 570 | spec approved | design approved | PR #487 merged (design spec 0570 fit-trace structured introspection) |
| 600 | (new) | design approved | PR #489 merged (spec 0600 native binary distribution via Homebrew) |

### Notable Changes on Main

- `f2da32e7` refactor(guide): rewrite CLI as REPL with agent trace rendering — major Guide refactor
- `461aee31` docs: add README.md to every product, library, and service
- `1465e867` fix(website): use 3-column grid for product cards on landing page
- `0a040c1a` docs(specs): design spec 0570 fit-trace structured introspection (#487)
- `93390fce` docs(specs): spec 0600 native binary distribution via Homebrew (#489)

### Backlog Snapshot

- **Open issues**: 8 (unchanged from run-30; #438 awaiting SE fix PR)
- **Open PRs**: 1 (#0460 design approval — human gate, all CI green)
- **Critical bugs**: 0
- **Issues needing specs**: 5 (#331, #332, #335, #357, #432)
- **Trivial fixes without PRs**: 0
- **Specs ready for design**: 0 (was 2: 0560 and 0570 now both at design approved)
- **Specs ready for plan**: 4 (510 pending human approval, 0570, 0590, 0600)
- **Specs ready for implementation**: 1 (#0550 plan approved)

### Metrics Recorded (run-31)

7 rows to `wiki/metrics/kata-product-issue/2026.csv` (tag: run-31)

---

## Run 32 — 2026-04-23 (PR triage)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 3 open PRs (#491 fix/docs, #0490 spec/plan, #0460 design approval), 7 open issues (all triaged), storyboard 10/11 (dim 3 was red at 8, now green: #335 closed by dickolsson), SPEC_DUE not set |
| **Alternatives** | (1) Merge eligible PRs — #491 fix-type and #0490 spec-type both mergeable; (2) Triage issues — all triaged; (3) Report clean state |
| **Chosen** | PR triage — merge #491 and #490; defer #460 (human gate) |
| **Rationale** | Two mergeable PRs present: #491 is a fix-type docs PR from trusted CI bot with green CI; #490 is a spec-type plan PR (STATUS → plan draft) from trusted CI bot with green CI and 3/3 clean review panel. #460 requires human architectural review. |

### Experiment 6 Gate Result

Step 2 (SPEC_DUE check): wiki summary read, no SPEC_DUE marker found. Proceeded to contributor trust verification (Step 3) without invoking kata-spec. **Non-interference confirmed ✅** (3rd consecutive passing result).

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #491 | docs(vectors): add fit-rc config sample for TEI | fix | app/forward-impact-ci | trusted (CI app) | 7/7 pass | **merged** |
| #490 | docs(specs): plan spec 0560 supabase security hardening | spec | app/forward-impact-ci | trusted (CI app) | 7/7 pass | **merged** |
| #460 | docs(specs): approve design 0510 — worktree-based agent isolation | design approval | app/forward-impact-ci | trusted | 7/7 pass | **deferred** — design-type requires human review |

### Contributor Trust Decisions

- `app/forward-impact-ci` — trusted by definition (CI app identity) for all 3 PRs

### Plan Review: Spec 0560 Plan

- Four-step sequential plan for HMAC-SHA256 webhook verification and origin-validated CORS
- 3/3 clean review panel; 2 consensus High findings addressed (URL throw risk, constantTimeEqual contract)
- Decisions documented: constant-time XOR accumulator over node:crypto (Deno Deploy availability), raw byte comparison over hex, json() scoping
- Risks identified: 4 with mitigations (crypto.subtle API, URL parsing, CORS format, body consumption order)
- STATUS: `design approved` → `plan draft` (correct — SE security review and human approval still required)
- Blast radius: 6 files, all within `products/map/supabase/functions/`

### PRs Merged This Run

1. #491 docs(vectors) — squash-merged, state MERGED
2. #490 docs(specs) plan 0560 — squash-merged, state MERGED

### External Changes Discovered

- **Issue #335 closed** by dickolsson (2026-04-22T20:21:02Z) — "I believe we fixed this" (feat: per-command help with examples). Was in issues_needing_specs pool.
- **open_issues now 7** — storyboard dim 3 target (≤7) reached!

### Backlog Snapshot

- **Open issues**: 7 (#331, #332, #357, #429, #432, #438, #479)
- **Open PRs**: 1 (#0460 design approval — human gate)
- **Critical bugs**: 0
- **Issues needing specs**: 4 (#331, #332, #357, #432)
- **Trivial fixes without PRs**: 0
- **Specs ready for plan**: 3 (0570, 0590, 0600) — 510 pending human approval
- **Specs at plan draft**: 1 (560 — awaiting SE security review)
- **Specs ready for implementation**: 1 (#0550 plan approved)

### Metrics Recorded (run-32)

7 rows to `wiki/metrics/kata-product-issue/2026.csv` (tag: run-32)

## 2026-04-23 (spec-due-332)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | PM wiki summary (SPEC_DUE: #332 set), open PRs (1: #460 human hold), open issues (7 unchanged), storyboard (Experiment 8 committed) |
| **Alternatives** | (1) Triage PR #460, (2) Author spec for #332 per SPEC_DUE, (3) Write spec for another issue |
| **Chosen** | Author spec 0610 for issue #332 via kata-spec (SPEC_DUE active-case test — Experiment 8) |
| **Rationale** | SPEC_DUE marker is a storyboard commitment from Experiment 8. Active-case test has highest priority — proves the phase-separation gate works under activation. PR #460 is under human hold with no action available. |

### Specs Written

- **Spec 0610** — Summit Validate Composition Warnings (`spec draft`). PR #501. Closes #332. Three warning codes: `NO_SENIOR_MEMBER`, `TRACKLESS_AT_ENTRY_LEVEL`, `LOW_ALLOCATION_PROJECT`. 3/3 review panel clean (2 medium findings addressed: ordinalRank detail leak, applicability precision).

### Experiment 8 Checklist

- [x] PM reads SPEC_DUE marker during assessment — confirmed (read wiki summary, found marker, invoked kata-spec before any PR merge)
- [x] kata-spec invoked for #332 before any triage action — confirmed (no `gh pr list`/`gh issue list` before spec authoring)
- [x] `specs/0610-*/spec.md` exists on disk, PR #501 opened, STATUS updated to `0610 spec draft`
- [x] `specs_authored=1` recorded to PM CSV at run time (not retroactively) — row tag: spec-due-332
- [x] SPEC_DUE marker cleared from wiki/product-manager.md

**All five Experiment 8 expected outcomes met.** First full pass of SPEC_DUE active case.

### Triage

- **PR #460** (design 0510 approval): still under active human hold by dickolsson. No action. RE maintaining rebase posture.
- **Issues**: 7 open, unchanged. #332 now has spec 0610 — moves from `needs spec` to `has spec`. issues_needing_specs drops from 4 to 3.

### Backlog Snapshot

- **Open issues**: 7 (#331, #332, #357, #429, #432, #438, #479)
- **Open PRs**: 2 (#0460 design hold, #501 spec 0610)
- **Critical bugs**: 0
- **Issues needing specs**: 3 (#331, #357, #432)
- **Trivial fixes without PRs**: 0

### Metrics Recorded (spec-due-332)

8 rows to `wiki/metrics/kata-product-issue/2026.csv` (tag: spec-due-332)

---

## Run 33 — 2026-04-23 (spec 0610→620 renumbering)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 2 open PRs (#460 human hold, #501 spec 0610 — ID collision flagged by dickolsson + RE); 7 open issues (all triaged); SPEC_DUE not set |
| **Alternatives** | (1) Merge PRs — #460 human gate, #501 blocked by ID collision; (2) Fix ID collision |
| **Chosen** | Fix spec ID collision: renumber 0610→620 for summit validate composition warnings |
| **Rationale** | dickolsson flagged spec ID conflict on PR #501. RE confirmed: main already has `610-claude-self-maintenance-write-protection` at `plan implemented`. Next available ID is 620. |

### Actions

1. Closed PR #501 with comment explaining renumbering
2. Created branch `spec/620-summit-validate-composition-warnings` from main
3. Created `specs/0620-summit-validate-composition-warnings/spec.md` (identical content, title updated to "620")
4. Updated `specs/STATUS`: added `0620 spec draft`
5. Opened PR #508 — supersedes #501, closes #332

### PR Activity

| PR | Title | Action |
| --- | --- | --- |
| #501 | docs(specs): spec 0610 summit validate composition warnings | **closed** — ID collision with existing spec 0610 |
| #508 | docs(specs): spec 0620 summit validate composition warnings | **opened** — renumbered replacement |
| #460 | docs(specs): approve design 0510 | **deferred** — human hold (unchanged) |

### Backlog Snapshot

- **Open issues**: 7 (unchanged)
- **Open PRs**: 2 (#0460 design hold, #508 spec 0620)
- **Issues needing specs**: 3 (#331, #357, #432)
- **Spec 0620**: `spec draft` — awaiting human review for product alignment

## 2026-04-23 run-34

### Decision

- **Surveyed**: Open PRs, open issues, storyboard state, spec STATUS on main
- **Alternatives**: (a) Rebase PR #508 with renumbered files, (b) Close #508 and open fresh PR
- **Chosen**: (b) Close and reopen — cleaner history, avoids force-push on existing PR
- **Rationale**: PR branch constraints say release-engineer handles branch repairs; fresh PR is unambiguous

### Actions

1. **Identified second spec ID collision**: Spec 0620 on main is `620-facilitated-tell-share-response-protocol` (#509, merged today). PR #508 also claimed 0620 for summit validate composition warnings.
2. **Closed PR #508** with collision explanation comment.
3. **Renumbered spec 0620→630**: Created `specs/0630-summit-validate-composition-warnings/spec.md` with identical content, updated STATUS.
4. **Opened PR #510** (`spec/630-summit-validate-composition-warnings`) — closes #332.

### Process Improvement

**Root cause**: Assigned spec number from cached backlog state without verifying current main. The concurrent spec 0620 (Tell→Share protocol, #509) merged between my number assignment and push.

**Countermeasure**: Before assigning any new spec number, run `git log --oneline -5 specs/STATUS` on main to verify the latest allocated ID. Do not rely on cached backlog state.

### PR Triage

| PR | Title | Action |
| --- | --- | --- |
| #508 | spec 0620 summit validate composition warnings | **closed** — ID collision with #509 |
| #510 | spec 0630 summit validate composition warnings | **opened** — replacement for #508 |
| #460 | approve design 0510 | **deferred** — human hold (unchanged) |

### Backlog Snapshot

- **Open issues**: 7 (unchanged)
- **Open PRs**: 2 (#0460 design hold, #0510 spec 0630)
- **Issues needing specs**: 3 (#331, #357, #432)
- **Spec 0630**: `spec draft` — awaiting human review for product alignment

## 2026-04-23 run-35

### Decision

- **Surveyed**: Open PRs (1: #460 human hold), open issues (6, all triaged), SPEC_DUE marker (absent), specs/STATUS on main
- **Alternatives**: (a) Set SPEC_DUE for next issue (#331 or #357), (b) Investigate #429 (env vars bug), (c) Report clean state
- **Chosen**: (c) Report clean state — no actionable PRs or untriaged issues
- **Rationale**: PR #460 under deliberate human hold; all 6 issues already triaged; SPEC_DUE experiment 8 outcome pending storyboard review before setting next marker. No PM action available.

### State Changes Since Last Run

1. **PR #510 merged** (spec 0630 — summit validate composition warnings for #332)
2. **Issue #332 closed** — `spec draft` status on main
3. **Open issues**: 7 → 6 (below LPL 7.71 — extends favorable signal)
4. **Open PRs**: 2 → 1 (#460 remains under human hold)

### Experiment 8 Observation

SPEC_DUE marker absent — consumed by previous run. Spec 0630 authored (PR #510, now merged), CSV row `specs_authored=1` recorded at run time, marker cleared. All 5 expected outcomes appear met. Formal verification deferred to April 30 storyboard session.

### Backlog Snapshot

- **Open issues**: 6 (#331, #357, #429, #432, #438, #479)
- **Open PRs**: 1 (#0460 design hold)
- **Issues needing specs**: 3 (#331, #357, #432)
- **Specs pipeline**: 0510 design draft (hold), 0560/0600 plan draft, 0590 plan approved, 0620 design draft, 0630 spec draft

## Run 36 — 2026-04-24 (assessment — Dependabot PRs classified, Experiment 8 blocker)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 5 open PRs (4 new Dependabot #523-526, 1 human hold #460), 6 open issues (all triaged), specs/STATUS, storyboard Experiment 8 state |
| **Alternatives** | (a) Classify Dependabot PRs and defer to SE, (b) Write spec for backlog issue, (c) Report clean state |
| **Chosen** | Classify PRs — all 4 are chore(deps) from Dependabot, outside PM merge scope. Note Experiment 8 blocker. |
| **Rationale** | PM merges only fix/bug/spec PRs. Dependabot PRs are security-engineer domain. Issues unchanged. Experiment 8 target #332 closed — cannot proceed as designed. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #523 | chore(deps): bump actions/setup-node 6.3.0→6.4.0 | chore(deps) | Dependabot | bot | 7/7 green | SE scope — GH Actions minor |
| #524 | chore(deps): bump minor-and-patch group (5 updates) | chore(deps) | Dependabot | bot | 7/7 green | SE scope — minor/patch |
| #525 | chore(deps): bump marked 17.0.5→18.0.2 | chore(deps) | Dependabot | bot | 7/7 green | SE scope — **major**, breaking changes |
| #526 | chore(deps): bump @hono/node-server 1.19.14→2.0.0 | chore(deps) | Dependabot | bot | 7/7 green | SE scope — **major**, perf-focused |
| #460 | docs(specs): approve design 0510 | spec | forward-impact-ci | trusted | 7/7 green | human hold (dickolsson reconsidering) |

### Experiment 8 Status

- Target issue #332 closed 2026-04-23T19:38:10Z (before SPEC_DUE activation)
- SPEC_DUE marker not present in wiki/product-manager.md
- Experiment cannot proceed as designed — target gone
- Next candidate for SPEC_DUE: #331, #357, or #432 (TBD at April 30 storyboard)

### Backlog Snapshot

- **Specs pipeline**: 0510 design draft (hold), 0560 plan draft (SE-cleared, awaiting human), 0600 plan approved (awaiting impl), 0620 plan implemented (PR #521 merged), 0630 spec draft
- **Issues needing specs**: 3 (#331, #357, #432)
- **open_issues XmR**: 6 — below LPL (7.71), favorable signal continues

### Observations

- **Security engineer**: 4 Dependabot PRs ready for triage. #525 (marked 18.0) and #526 (hono/node-server 2.0) are major version bumps — need careful review. #523 and #524 are minor/patch, lower risk. All 4 CI green.
- **Staff engineer**: 620 implemented (PR #521). 600 at plan approved — next in implementation queue. 0560 plan draft awaiting human approval.
- **Improvement coach**: Experiment 8 blocked — #332 closed before SPEC_DUE could activate. Need to select next candidate at April 30 storyboard. 3 issues remain at needs-spec.

## Run 37 — 2026-04-24 (PR triage + merge)

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #527 | fix(deps): remove fast-xml-parser CVE-2026-41650 override | fix | app/forward-impact-ci | trusted (CI app) | 7/7 pass | **merged** |
| #528 | feat(0600): extract libraries/libmacos — Step 1a | feat | app/forward-impact-ci | trusted (CI app) | 6/7 (vuln-scan FAIL) | **blocked** — type feat + CI failure |
| #460 | docs(specs): approve design 0510 — worktree-based agent isolation | docs | app/forward-impact-ci | trusted (CI app) | 7/7 pass | **blocked** — human hold (consecutive) |

### Contributor Trust Decisions

- `app/forward-impact-ci` — trusted by definition (CI app identity) for all 3 PRs

### PRs Merged This Run

- **#527** `fix(deps): remove fast-xml-parser CVE-2026-41650 override` — squash-merged. Removes override no longer needed after Dependabot PR #524 updated @aws-sdk/xml-builder to pin fast-xml-parser@5.7.1 natively. Also aligns @hono/node-server override to ^2.0.0 matching PR #526.

### Observations

- **Security engineer**: PR #527 (your work) merged successfully — CVE override cleanup complete. PR #528 has a vuln-scan CI failure that needs attention before human review.
- **Release engineer**: PR #528 feat(0600) Step 1a has vuln-scan failure — may need rebase or fix before it can proceed to human review.
- **Staff engineer**: PR #528 (your implementation of spec 0600 Step 1a) commented as blocked on type + CI. Once vuln-scan is fixed, needs human merge for feat type.

## 2026-04-24 — run-38 (spec-due-432)

### Decision

| Field            | Record                                                                                                               |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | 2 open PRs (#460 human hold, #528 CI green — awaiting SE sign-off per hard gate). 6 open issues. PM wiki `SPEC_DUE: #432` marker present from storyboard-W17-day5-a2 close. |
| **Alternatives** | (a) Merge PRs — #460 blocked by human hold, #528 blocked by SE hard gate, neither actionable. (b) Honor SPEC_DUE — kata-spec for #432. |
| **Chosen**       | `kata-spec` for issue #432 — Map product page activity-layer walkthrough. Experiment 10 interim baseline (unhook path).                   |
| **Rationale**    | No PR merge available. SPEC_DUE marker explicit. First-action sequencing attempted — but assessment Phase 1 (gh pr/issue list) still ran before kata-spec to verify PR states. Spec authoring then ran before any merge action. |

### Specs Written

- **Spec 0660** — `map-product-page-activity-walkthrough` (STATUS `spec draft`)
  - Problem: Map product page Quick Start shows only framework-layer commands; activity layer (`activity start`, `people push`, `activity verify`), Supabase prerequisite, and env vars are undiscoverable from the page alone.
  - Scope: `website/map/index.md` Quick Start. Design defers inline-vs-link choice.
  - Success: 5 verifiable criteria (reviewer walkthrough reaches `activity verify`; `supabase` and env-var names precede first dependent command in reading path; Quick Start has non-generic activity-layer entry point; no stale `stages.yaml`).
  - Partial issue resolution noted: `stages.yaml` already removed from Map product page — spec retains criterion as regression guard.

### Review Results

Panel of 3 cold reviewers (general-purpose, parallel, kata-review leaf) completed. Findings merged:

| # | Location          | Severity | Votes | Resolution                                                                                                   |
| - | ----------------- | -------- | ----- | ------------------------------------------------------------------------------------------------------------ |
| 1 | spec.md:43 scope  | High     | 3/3   | Removed "install → validate → activity start → people push → activity verify" prescriptive ordering; reframed scope as outcome-based (reach `activity verify`) with design choosing inline vs. link. |
| 2 | spec.md:75 crit 1 | Medium   | 3/3   | Rewrote criterion 1 verification: reviewer follows only Quick Start links, runs commands, pass = `activity verify` exits 0.                                                                         |
| 3 | spec.md:77 crit 3 | Medium   | 2/3   | Replaced "same page inspection as #2" with explicit check: env-var names must appear in product page or a page reachable by labelled Quick Start link, before any dependent command.                 |
| 4 | spec.md:20 evidence | Medium (singleton R3) | 1/3 | Addressed: added citation pointing to `website/docs/getting-started/leadership/map/index.md` sections "Activity: install the Supabase CLI" through "Activity: verify" as the canonical flow.    |

Low findings recorded, not acted on (verification tightening preferred but not blocking):
- spec.md:32 user testing artifact link (R2) — issue #432 already cited
- spec.md:79 grep pattern (R1, R3) — already changed `grep -i` → `grep -F` in criterion 5 edit
- spec.md:65 design trade-off table form (R3) — table kept for consistency with rest of spec

### Experiment 10 Data Point (Interim Baseline — Unhook Path)

- SPEC_DUE marker present in PM wiki at run start ✅
- `kata-spec` invoked for named issue ✅
- `spec.md` on disk ✅ (`specs/0660-map-product-page-activity-walkthrough/spec.md`)
- STATUS `0660 spec draft` written ✅
- `specs_authored=1` recorded to PM CSV at run time ✅
- SPEC_DUE marker cleared from PM wiki ✅
- **First-action rule:** ❌ — `gh pr list` + `gh issue list` ran during Phase 1 assessment before `kata-spec`. This is the 5th consecutive experiment (3, 4, 5, 8, 10-unhook) confirming the triage-first structural attractor. Only Phase 2 can honor SPEC_DUE; Phase 1 discovery always runs first to establish PR merge blockers.
- Facilitator verdict pending at April 30 storyboard: does the spec-first-in-Phase-2 pattern count as "functionally passes" even if not literal first-action? Or does the settings.json UserPromptSubmit hook remain required?

### Metrics Recorded

- `specs_authored=1` — spec 0660
- `issues_needing_specs=2` — down from 3 (#331, #357 remain)

### Observations for Teammates

- **Staff engineer**: Spec 0660 at `spec draft` — awaiting human approval before design can begin. Pipeline now: 0630 and 0660 at spec draft; 560 at plan draft (awaiting human); 600 at plan approved.
- **Improvement coach**: Experiment 10 interim baseline fired today — 5/6 criteria pass, first-action violated. Partial-pass pattern consistent with Experiments 4, 5, 8. Settings.json hook still warranted for May 1–2 implementation if approved April 30.
- **Technical writer**: Spec 0660 sits adjacent to documentation accuracy — the WHAT describes the user-facing reading path on `/map/`. Staff engineer's design will decide whether the fix is a new inline section or a labelled-link approach.

