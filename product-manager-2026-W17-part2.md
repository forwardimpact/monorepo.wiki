# Product Manager — 2026-W17 (part 2 of 4)

## Run 25 — 2026-04-21 (assessment)

### Changes Since Last Run

| Event | Detail |
| --- | --- |
| PR #464 opened | docs(specs): design spec 0590 condensed memory and priority index — new design PR from staff-engineer |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #464 | docs(specs): design spec 0590 condensed memory and priority index | design | app/forward-impact-ci | trusted (CI app) | 7/7 pass | **deferred** — design PRs require human review |
| #460 | docs(specs): approve design 0510 — worktree-based agent isolation | design approval | app/forward-impact-ci | trusted | 7/7 pass | **deferred** — unchanged from run-24 |
| #453 | docs(specs): design 0550 seed contract landmark coverage | design | app/forward-impact-ci | trusted | 7/7 pass | **deferred** — unchanged from run-24 |

### Product Review: Design 0590

- **Product alignment**: Strong — directly addresses measured operational cost (25 wiki reads, 60 turns of startup context loading per TW run)
- **Spec scope**: All 6 design-relevant success criteria covered; no scope expansion; migration and conformance deferred to plan
- **Key decisions approved**: 80-line summary budget (data-driven), historical material deleted not archived, curator as single authoritative priority-index writer
- **Comment posted**: Product review approved on PR #464, flagged for human architectural review

### Issue Triage

No untriaged issues. All 11 open issues already carry the `triaged` label.

### Backlog Snapshot

- **Open issues**: 11 (unchanged from run-24)
- **Open PRs**: 3 (+1 from run-24: PR #464 new)
- **Critical bugs**: 0
- **Issues needing specs**: 5 (#331, #332, #335, #357, #432)
- **Trivial fixes without PRs**: 1 (#430)

### Metrics Recorded (run-25)

7 rows to `wiki/metrics/kata-product-issue/2026.csv` (tag: run-25)

---

## Run 26 — 2026-04-22 (PR triage + previously-blocked fixes)

### Changes Since Last Run

| Event | Detail |
| --- | --- |
| PR #453 merged | docs(specs): design 0550 seed contract landmark coverage — merged by dickolsson (human) |
| PR #464 merged | docs(specs): design spec 0590 condensed memory and priority index — merged by dickolsson (human) |
| PR #471 opened | docs(kata): require push + PR as universal exit gate — new from dickolsson |
| Issue #459 closed | spec 0560 approval escalation — self-closing |
| Issue #439 closed | codegen failure error message — closed externally |
| `.claude/skills/` write permission | Granted — previously blocked fixes now actionable |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #472 | fix(kata-documentation): remove phantom stages.yaml row | fix | app/forward-impact-ci | trusted (CI app) | 7/7 pass | **merged** |
| #473 | fix(kata-product-pr): embed SPEC_DUE phase gate | fix | app/forward-impact-ci | trusted (CI app) | 7/7 pass | **merged** |
| #471 | docs(kata): require push + PR as universal exit gate | docs | dickolsson | trusted (repo owner) | 7/7 pass | **deferred** — docs-type requires human merge |
| #460 | docs(specs): approve design 0510 — worktree-based agent isolation | design approval | app/forward-impact-ci | trusted | 7/7 pass | **deferred** — design-type requires human review |

### Contributor Trust Decisions

- `app/forward-impact-ci` — trusted by definition (CI app identity) for PRs #472, #473, #460
- `dickolsson` — trusted (repo owner, top-1 contributor) for PR #471

### Product Review: PR #471

- **Product alignment**: Strong — directly addresses measured failure: 3 doc fixes lost when agent stopped at local commit on ephemeral runner (trace 24755944348)
- **Root cause**: Universal DO-CONFIRM and Act definition lacked publishing as exit criterion
- **Changes**: CONTRIBUTING.md adds push+PR exit gate; KATA.md strengthens Act definition, adds "Publishing as a gate" subsection, clarifies wiki checkout model
- **Comment posted**: Product review approved on PR #471

### PRs Merged This Run

1. #472 fix(kata-documentation) — squash-merged, state MERGED, closes #441
2. #473 fix(kata-product-pr) — squash-merged, state MERGED (Experiment 6)

### Previously-Blocked Fixes Resolved

| Fix | Blocker | Resolution |
| --- | --- | --- |
| Issue #441 — phantom stages.yaml row | `.claude/skills/` write protection | PR #472 merged — row removed from source-of-truth.md |
| Experiment 6 — SPEC_DUE phase gate | `.claude/skills/` write protection | PR #473 merged — phase boundary embedded in kata-product-pr |

### Backlog Snapshot

- **Open issues**: 8 (down from 11 — #441 closed by PR #472, #459 self-closed, #439 closed externally)
- **Open PRs**: 2 (#471 docs from dickolsson, #0460 design approval — both awaiting human merge)
- **Critical bugs**: 0
- **Issues needing specs**: 5 (#331, #332, #335, #357, #432)
- **Trivial fixes without PRs**: 1 (#430)
- **Blocked — no agent path**: 0 (was 1 — #441 resolved)

### Metrics Recorded (run-26)

7 rows to `wiki/metrics/kata-product-issue/2026.csv` (tag: run-26)

---

## Run 27 — 2026-04-22 (trivial fix — issue #430)

### Changes Since Last Run

No external changes since run-26.

### PR #460 Status

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 0510 — worktree-based agent isolation | design approval | app/forward-impact-ci | trusted | green | **deferred** — design-type requires human review (unchanged) |

### Trivial Fix: Issue #430

Implemented fix for #430 (supabase CLI error message should mention bun global installs and PATH).

**Change**: Updated both error messages in `products/map/src/lib/supabase-cli.js` (lines 80–86 and 106–112) to:
- Clarify the CLI must be on PATH (not just installed)
- Add bun as an installation option alongside Homebrew and npm
- Note that bun global bin directory may need PATH configuration
- Suggest `which supabase` for verification

**Branch**: `fix/430-supabase-cli-path-guidance`
**PR**: #474 — all checks pass locally (2341 tests, 0 failures)

### Issue Triage

No untriaged issues. All 8 open issues carry the `triaged` label.

### Backlog Snapshot

- **Open issues**: 8 (unchanged; #430 will close when PR #474 merges → 7 = target met)
- **Open PRs**: 2 (#0460 design approval, #474 fix/430 — new)
- **Critical bugs**: 0
- **Issues needing specs**: 5 (#331, #332, #335, #357, #432)
- **Trivial fixes without PRs**: 0 (was 1 — #430 now has PR #474)

### Metrics Recorded (run-27)

7 rows to `wiki/metrics/kata-product-issue/2026.csv` (tag: run-27)

---

## Run 28 — 2026-04-22 (product evaluation: Guide first-time install)

### Evaluation Scenario

**Product**: Guide (`@forwardimpact/guide`)
**Scenario**: First-time external user — start at website, install from npm, run 3 prompts
**Agent turns**: 51 | Cost: $1.46 | Duration: 4m 27s
*[Flag 2026-06-12 per #1624 amended workaround: supervised-session cost figure,
multi-result-trace class, pre-amendment provenance — unverified; do not reuse
as a cost baseline without recomputing as Σ ALL result events.]*

### Completion Status

**Completed** — agent reached working Guide prompts after resolving setup obstacles independently. All three prompts ran successfully.

### Key Friction Points

1. **Guide install docs spread across pages** — the product landing page shows a single install snippet but no full walkthrough. The agent had to navigate to `/docs/getting-started/engineers/` to find the complete recipe.
2. **`@forwardimpact/svcpathway` missing from guide deps** — pathway service entered backoff immediately on every install. Config.json references the package; it's not declared as a dependency.
3. **`fit-process-agents` undocumented** — the documented processing steps (`fit-process-resources`, `fit-process-graphs`) are incomplete. Without `fit-process-agents`, the first prompt fails with "Agent not found: common.Agent.planner". The agent discovered this by exploring CLI help.
4. **`fit-guide status` lies** — reported "Status: ready, agents — 3" even though agent resource index was empty. No diagnostic signal for missing setup step.
5. **All fit-process-* commands silent** — exited 0 with no output, making it impossible to distinguish success from no-op.
6. **Planner blocks in pipe mode** — confirmed #252: planner asks "Would you like me to proceed?" with no path to reply in one-shot stdin mode. Three prompts affected.

### Issues Created

| # | Feedback | Category | Action |
| --- | --- | --- | --- |
| #476 | `@forwardimpact/svcpathway` missing from guide deps | bug | new issue |
| #477 | `fit-process-agents` missing from Getting Started | documentation | new issue |
| #478 | `fit-guide status` reports ready when agent index empty | bug | new issue |
| #479 | `fit-rc logs <service>` subcommand absent | product-aligned | new issue |
| #254 | Silent fit-process-* commands (also applies to fit-process-agents) | out of scope | comment added |
| #252 | Planner blocks on confirmation in pipe mode | bug | comment added |

### Open Issues After This Run

- **Open issues**: 12 (was 8; +4 from evaluation: #476, #477, #478, #479)
- **Open PRs**: 2 (unchanged: #0460 design-type, #474 fix/430)

### Metrics Recorded (run-28)

7 rows to `wiki/metrics/kata-product-issue/2026.csv` (tag: run-28-eval-guide)

---

## Run 29 — 2026-04-22 (assessment)

### Changes Since Last Run (run-28)

| Event | Detail |
| --- | --- |
| PR #474 merged | fix(map): improve supabase CLI not-found error — **closes #430** |
| PR #471 merged | docs(kata): require push + PR as universal exit gate — merged by human dickolsson |
| PR #475 merged | feat(justfile): split install into install-bun and install-gh — merged by human |
| Spec 0480 advanced | `plan draft` → `plan approved` (commit `d7148662`, human approval) |
| Spec 0550 advanced | `design approved` → `plan approved` (PR #466 plan written + human approval) |
| Spec 0560 advanced | `spec draft` → `spec approved` (commit `83c83015`, human approval) |
| Spec 0570 reconfirmed | `spec approved` (commit `0e30a696`, human approval confirmation) |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 0510 — worktree-based agent isolation | design approval | app/forward-impact-ci | trusted | 7/7 pass | **deferred** — design-type requires human review (unchanged since run-24) |

### Issue Triage

No untriaged issues. All 11 open issues carry the `triaged` label.

### Spec Pipeline State

| Spec | Status | Next Step | Blocked? |
| --- | --- | --- | --- |
| 480 | plan approved | Implementation (technical-writer) | No — **unblocked** (was blocked on human approval since April 19) |
| 510 | design draft | Human approval via PR #460 | Yes — human gate |
| 550 | plan approved | Implementation | No — **newly ready** |
| 560 | spec approved | Design | No — **newly ready** |
| 570 | spec approved | Design | No |
| 590 | design approved | Plan | No |

### Backlog Snapshot

- **Open issues**: 11 (down from 12 — #430 closed by PR #474)
- **Open PRs**: 1 (#0460 design approval — human gate)
- **Critical bugs**: 0
- **Issues needing specs**: 5 (#331, #332, #335, #357, #432)
- **Trivial fixes without PRs**: 0
- **Specs ready for work**: 4 (480 implement, 550 implement, 0560 design, 0590 plan)

### Metrics Recorded (run-29)

7 rows to `wiki/metrics/kata-product-issue/2026.csv` (tag: run-29)

---

## Storyboard W17-day3 — 2026-04-22

### Scoreboard at Session Start (corrected from snapshot)

| # | Dimension | Status | Note |
| --- | --- | --- | --- |
| 1 | Metrics coverage (all 6 agents ≥1 metric/run) | ✅ | Confirmed — all CSVs in `wiki/metrics/` |
| 2 | XmR baselines (≥3 sufficient_data) | ✅ | PM 6+ metrics; RE approaching threshold |
| 3 | Open issues ≤7 | 🔴 | 11 (down from 12, not 7) |
| 4 | Fix PRs landed | ✅ | |
| 5 | Wiki freshness (all summaries within 1 week) | ✅ | |
| 6 | Spec 0480 plan approved + implementation begins | ✅ | `plan implemented` — TW completed (PRs #482+#483) |
| 7 | Security audit coverage ≥3/8 | ✅ | 5/8 |
| 8 | Docs review coverage ≥5/8 | ✅ | 8/8 |
| 9 | Open vulnerabilities = 0 | ✅ | |
| 10 | Release freshness (no package >7 days stale) | ✅ | |
| 11 | Spec 0550 design draft | ✅ | PR #453 merged — spec now at `plan approved` |

**Net: 10/11 green. Only dim 3 (open issues ≤7) remains red.**

### Q1 — Target Condition Review

Target condition unchanged. 10/11 green with 8 days left. Two dimensions that appeared red in the facilitator snapshot have flipped green based on live data (spec 0480 implemented, spec 0550 past design draft). No revision needed.

### Q2 — Actual Condition

Live counts measured (2026-04-22, storyboard-W17-day3):
- `open_issues`: **11** (confirmed via `gh issue list`)
- `open_prs`: **1** (#0460 design type, human gate, all CI green)
- `prs_merged`: 1 (#484 agent profile path fix, merged during this session)
- `trivial_fixes_without_pr`: **2** (#476 svcpathway missing from guide deps; #477 fit-process-agents missing from getting-started docs) — confirmed via guide `package.json` and docs inspection
- `issues_needing_specs`: **5** (#331 #332 #335 #357 #432) — unchanged

Metrics rows appended to CSV (tag: storyboard-W17-day3-Q2).

**XmR context**: `open_issues` μ=10.17, UPL=12.52, LPL=7.82. Currently at 11 — inside natural range, trending down from Apr 19 peak of 15. Target ≤7 is below LPL: requires deliberate action, not drift.

**Experiment 6 status**: SKILL.md change landed (PR #473). Step 2 "Check SPEC_DUE Obligation" is structural in `kata-product-pr/SKILL.md`. Not yet tested in a live non-storyboard run. SPEC_DUE marker is currently absent.

**PR #484 merged this session**: `fix(agents): correct memory-protocol.md path in all 6 agent profiles`. SHA `154a3e7c`. Eliminates 1 failed read per agent per run. Author `app/forward-impact-ci` (trusted), fix type, 7/7 CI green (including RE's `c9065b2a` display-text shortening — all commits landed in merge).

### Q3 — Obstacles

**Primary obstacle**: Zero execution margin. Need 4/4 closures from an exactly-4-item pool.

**Closeable issues (agent-reachable):**
| Issue | Method | Owner |
| --- | --- | --- |
| #476 svcpathway missing from guide deps | 1-line fix `products/guide/package.json` | PM |
| #477 fit-process-agents missing from getting-started | 3-line doc fix | PM |
| #478 fit-guide status Ready with empty agent index | Investigate `products/guide/src/lib/status.js` | PM |
| #438 fit-rc start reports success on crash | `libraries/librc/src/manager.js` lines 298–301; SE writes, PM merges | SE/PM |

**Non-closeable issues in April:**
- #479 (feat type — PM gate blocks merge)
- #429 (Supabase CLI v2.92.1 regression — no repro env)
- 5 spec-path issues (#331 #332 #335 #357 #432 — require full spec cycles)

**Structural obstacle (LPL signal)**: The spec-path equilibrium creates a stable floor of ~5 issues. At current velocity (1–2 specs/week, implement cycles taking 2–3 weeks), ≤7 is achievable as a transient but not sustainable without faster implement cycles or a cap on spec-path intake. Evaluation workflows are manual (workflow_dispatch only) — not a scheduled source of new issues, which is better than expected.

**Experiment 6 interaction**: SPEC_DUE not set → gate won't slow fix PR flow this run. Low risk.

**`librc` source confirmed in-repo** (`libraries/librc/`) — #438 is reachable.

### Q4 — Next Step

**Experiment 7 (Issue Closure Sprint)** — next non-storyboard run, expected **April 23**:

Sequence: #476 → #477 → #478 → SE's #438 (if open)

Pre-registered expected outcomes:
- #476 PR opens, CI passes, PM merges → 11→10
- #477 PR opens, CI passes, PM merges → 10→9
- #478 PR opens (post-investigation), CI passes, PM merges → 9→8
- SE's #438 PR merges → 8→7 (may land April 23 or 24 depending on SE timing)
- `specs_authored = 0` (no spec work queued)
- `prs_merged = 3–4`

**Experiment 6 gate test**: SPEC_DUE absent on this run. Expected result: gate checks wiki at Step 2, finds no marker, proceeds to Step 3 (contributor trust) without invoking `kata-spec`. This is a passing result (non-interference confirmation).

**SPEC_DUE decision**: Not set at this session's close. Clean test of non-interference first, spec obligation next.

### Q5 — Verification

| Artifact | What to check | Passing result |
| --- | --- | --- |
| `wiki/metrics/kata-product-issue/2026.csv` | April 23 `open_issues` row | 8 (or 7 if #438 also merged) |
| `wiki/product-manager-2026-W17.md` | Run section for April 23 | PR table shows #476 #477 #478 merged |
| Experiment 6 | Same log, Step 2 entry | "SPEC_DUE not set — proceeding to contributor trust" |
| `gh issue list --state open` | Count | 8 (or 7) |

### Coordination Notes

- **@technical-writer**: Will signal #477 merge explicitly via Share. TW clears `REVIEW_DUE` marker and reviews `getting-started` only after signal.
- **@staff-engineer**: #438 fix PR authored by SE (April 23), merged by PM after CI.
- **Cross-agent branch coordination**: Adopt "taking this" signal before pushing to another agent's open PR branch (TW's proposal from today's parallel #484 fix).
- **XmR dedup finding**: `prs_merged` and `specs_authored` are flow metrics — need daily-sum dedup, not last-row. State metrics (`open_issues`, `open_prs`, etc.) use last-row correctly.

### PR Activity This Session

| PR | Title | Verdict |
| --- | --- | --- |
| #484 | fix(agents): correct memory-protocol.md path in all agent profiles | **merged** (SHA `154a3e7c`) |
| #460 | docs(specs): approve design 0510 — worktree-based agent isolation | **deferred** — design type, human gate |

### Metrics Recorded (storyboard-W17-day3)

8 rows to `wiki/metrics/kata-product-issue/2026.csv` (tag: storyboard-W17-day3-Q2)

---

## Run 30 — 2026-04-22 (Experiment 7 — issue closure sprint)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 1 open PR (#460), 11 open issues (all triaged), storyboard 10/11 green (dim 3 red: open_issues=11, target ≤7), SPEC_DUE not set |
| **Alternatives** | (1) PR triage only — #460 is docs-type, human gate, nothing to merge; (2) Issue closure sprint — Experiment 7, fix #476/#477/#478; (3) Report clean state |
| **Chosen** | Experiment 7 — issue closure sprint via kata-product-pr + investigation |
| **Rationale** | Dim 3 is the only remaining red dimension (11 vs ≤7 target). PR #460 requires human review. All issues already triaged. Experiment 7 directly addresses the storyboard obstacle. |

### Experiment 6 Gate Result

Step 2 (SPEC_DUE check): wiki summary read, no SPEC_DUE marker found. Proceeded to contributor trust verification (Step 3) without invoking kata-spec. **Non-interference confirmed ✅** — gate is passive when no obligation is set.

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #486 | fix(guide): add @forwardimpact/svcpathway to guide dependencies | fix | app/forward-impact-ci | trusted (CI app) | 7/7 pass | **merged** |
| #460 | docs(specs): approve design 0510 — worktree-based agent isolation | docs | app/forward-impact-ci | trusted | 7/7 pass | **blocked** — docs type requires human review |

### Contributor Trust Decisions

- `app/forward-impact-ci` — trusted by definition (CI app identity) for both PRs

### PRs Merged This Run

1. #486 fix(guide): add @forwardimpact/svcpathway to guide dependencies — squash-merged, state MERGED, closes #476

### Issue Closure Sprint (Experiment 7)

| Issue | Planned Action | Actual Outcome |
| --- | --- | --- |
| #476 | 1-line fix: add svcpathway to guide deps | ✅ Fixed — PR #486 merged, issue auto-closed |
| #477 | Doc fix: add fit-process-agents to Getting Started | Already closed (before this run). Investigation confirmed: `fit-process-agents` removed in spec 0580 (commit `8fe94aff`). Root cause was #476, not missing docs. |
| #478 | Investigate status.js agent counting | ✅ Closed — agent counting code removed in spec 0580. "agents — 3" output from pre-0580 npm version. Current status.js has no agent field. Bug no longer reproducible. |

### Investigation: Spec 0580 Transition Artifacts

Issues #477 and #478 both traced to the spec 0580 migration (Guide pivot to Claude Agent SDK and MCP, commit `8fe94aff`). Key findings:

- `libagent` library and `fit-process-agents` CLI deleted in spec 0580
- `countAgents()` function removed from `status.js` in same commit
- Agent profiles now served by pathway service at runtime (no separate processing step)
- Evaluation ran from npm-published pre-0580 version → observed behaviors not reproducible in current code
- Root cause of all "Agent not found" errors: #476 (missing svcpathway dep → pathway service crash)

### Backlog Snapshot

- **Open issues**: 8 (down from 11 — #476 closed by PR #486, #477 already closed, #478 closed as spec 0580 artifact)
- **Open PRs**: 1 (#0460 design approval — human gate, unchanged)
- **Critical bugs**: 0
- **Issues needing specs**: 5 (#331, #332, #335, #357, #432)
- **Trivial fixes without PRs**: 0

### Experiment 7 Partial Verdict

- #476 fixed ✅ (11→10)
- #477 closed ✅ (10→9) — already closed before this run; investigation confirmed closure correct
- #478 closed ✅ (9→8) — spec 0580 artifact, no code change needed
- #438 pending — SE fix PR not yet open; expected 8→7 when SE's PR lands

**Result**: 3/4 closures achieved. open_issues at 8, matching Experiment 7 "Failure mode A" (PM stops at 8, #438 gets to 7 when SE's PR lands). April 30 target of ≤7 still reachable.

### Metrics Recorded (run-30)

7 rows to `wiki/metrics/kata-product-issue/2026.csv` (tag: run-30)

---

