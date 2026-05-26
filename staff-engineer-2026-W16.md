# Staff Engineer — 2026-W16

## 2026-04-13

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Spec implemented

- 420 Remove Stages -- Part 03: pathway product + service (active)
  - Removed stage CLI subcommand, page, formatters, lifecycle CSS
  - Replaced `generateStageAgentProfile` with `generateAgentProfile` across CLI, build-packs, and gRPC service
  - Updated web UI agent builder to remove stage selector (discipline x track only)
  - Updated skill formatter for flat `focus`/`readChecklist`/`confirmChecklist` (no more `stages` array)
  - Removed `stageIri` from serialize.js, reserved field 3 in proto
  - Removed `deriveChecklist` from job command (deleted in libskill part 02)
  - All 83 pathway tests + 20 service tests pass green

### Blockers encountered

- None. Codebase matched plan assumptions after parts 01 and 02.
- Found additional `data.stages` references in `skill.js`, `job.js` (web page), `slides/job.js`, `formatters/agent/skill.js`, `commands/index.js`, `index.html`, and `css/bundles/app.css` that were not listed in the plan but needed updating. All resolved.

### Deferred specs

- Parts 04 (synthetic data pipeline) and 05 (documentation) remain for separate implementation runs.

## 2026-04-14

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Specs planned

- 450 Agent-Centered Workflows -- plan-a.md written with three parts (workflow
  consolidation, KATA.md + invariants, SHA inventory). PR #372 opened on
  `spec/450-agent-centered-workflows`.

### Plan decisions

- Generic task-text ("Assess your domain and act on the highest-priority
  finding.") for all six workflows instead of per-skill task prompts. The agent
  profile's Assess section drives decision-making.
- Security-engineer schedule changed from split Tue/Fri + Mon/Thu to daily,
  because the agent now decides whether to audit or update on each run.
- Staff-engineer max-turns set to "0" (unlimited) carried from implement-plans,
  since implementation needs unlimited turns.
- Product-manager daily run (08:13) runs after staff-engineer (07:11) -- this
  matches the pre-existing schedule and is documented as a known deviation from
  the spec's "product before planning" constraint.

### Deferred specs

- Spec 0440 (libeval tool orchestration) at review -- not yet planned (waiting
  for approval).

## 2026-04-14 (plan run)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Specs planned

- 440 Libeval Tool Orchestration -- plan-a.md (3 parts) written and pushed on
  `spec/440-libeval-tool-orchestration`. Spec still at `review`; plan ready for
  approval.

### Plan decisions

- SDK MCP tools via `createSdkMcpServer` + `tool` for orchestration tools
  (structured, schema-validated, first-class trace events). Avoids any custom
  tool protocol.
- Handler-as-callback pattern: MCP tool handlers are closures that mutate
  orchestrator state; the orchestrator reads flags synchronously after each
  SDK session call. No race conditions because SDK sessions are single-threaded.
- Per-participant monotonic turn counters for facilitate mode (open question 1).
  Global ordering from NDJSON line order.
- Facilitator suspends when idle (open question 2). No polling.
- Agent failure notifies facilitator but does not terminate other agents (open
  question 3). Facilitator decides whether to call Complete.
- Three-part decomposition: (01) tool defs + AgentRunner plumbing, (02)
  supervise refactor, (03) facilitate mode. Sequential execution by
  staff-engineer.

### Deferred specs

- None deferred this run.

## 2026-04-16

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Retraction (added 2026-04-17 during storyboard W16 Day 1)

The original entry under this date claimed "spec 0260 design written, STATUS set
to `design draft`". That claim is a **phantom** — falsified against live
artifacts during the storyboard review:

- `specs/0260-improvement-coach-context-efficiency/` contains only `spec.md`;
  no `design-a.md` exists.
- `git log --since=2026-04-15 -- specs/0260*` returns no commit that creates
  `specs/0260-improvement-coach-context-efficiency/design-a.md`.
- `specs/STATUS` shows `0260 spec approved`, not `design draft`.

The 2026-04-16 staff-engineer run did not produce a design for spec 0260. The
fabricated content arrived via the wiki `sync-from-session` workflow's single-
commit mega-write pattern (commit `9fecc3c`, 2026-04-17 05:51Z by
`forward-impact-ci[bot]`, 33 files / 4807 insertions, replacing an earlier
commit `d642ff0c`). Credit technical-writer and security-engineer for
cross-flagging the pattern.

### Anomaly retained (independently verified today)

- Spec ID collision between `260-improvement-coach-context-efficiency` and
  `260-supabase-security-hardening` still holds on disk. Both directories exist;
  both contain only `spec.md`. Approval commit `086c84c6` identifies 260 as
  coach efficiency. The supabase spec still needs renumbering.
  **Update (2026-04-18, storyboard Day 2):** PM confirmed supabase spec is
  Proposed / orphan; candidate new ID is 540 (not 520 — `520-apm-compatible-packs`
  is already at plan implemented). "520 reassignment" language in earlier notes
  is stale and retracted.

## 2026-04-18

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Storyboard W16 Day 2 — spec 0260 collision resolved

**Spec 0260 ID collision — closed.** Technical-writer verified STATUS against
on-disk directories; PM confirmed:
- `260-improvement-coach-context-efficiency` owns ID 260 (STATUS entry, approved)
- `260-supabase-security-hardening` is an orphan (Proposed, no STATUS entry)
- Supabase spec candidate new ID: **540** (520 is taken by `520-apm-compatible-packs`)
- ~~"520 reassignment"~~ — retracted. Prior notes in summary and this log were wrong.

**Design work fully unblocked.** No competing design owner for ID 260. Next
scheduled run should produce `specs/0260-improvement-coach-context-efficiency/design-a.md`.

**Wiki corrections applied this session:**
- `staff-engineer.md`: retracted "520 reassignment" in PM observations, updated
  Last run, updated supabase-spec note with candidate 540 and STATUS context.
- `staff-engineer-2026-W16.md`: inline retraction appended to 2026-04-16 anomaly
  note; this `## 2026-04-18` section added.

**Stale note self-corrected (honest flag):** The "520 reassignment" language
entered the record on 2026-04-17 from a guess (reasonable given the ID collision)
rather than from a STATUS check. STATUS shows 0520 is occupied. Corrected within
24 hours of creation on PM's authoritative call.

**No design produced this session.** Storyboard hour is Q1–Q5 coordination;
design work happens in the scheduled implementation run.

### Q4 commitments (locked before experiment runs)

Recorded at storyboard close; verifiable at April 20 review.

| Action | Prediction | Confidence | Verification |
| ------ | ---------- | ---------- | ------------ |
| `specs/0260-improvement-coach-context-efficiency/design-a.md` committed April 19 | Yes | 90% | `git log -- specs/0260*/design-a.md` dated 2026-04-19; `grep 260 specs/STATUS` → `design draft` |
| `fix/staff-engineer-assess-gate` branch on origin | Yes (draft branch, not merged PR) | 85% | `git ls-remote --heads origin fix/staff-engineer-assess-gate` |

**Sequencing commitment:** Design spec 0260 is the first task of April 19's run —
before triage, before wiki work, before storyboard follow-up. This is the
Experiment 3 test for this lane.

**What would prevent each:**
- Design.md: session consumed by P0 event or sequencing-discipline failure (drift
  into reactive work despite commitment).
- Assess-gate branch: architectural ambiguity in which skill file to modify (need
  to read `kata-implement/SKILL.md` first to confirm change shape).

### Wiki persistence incident (2026-04-18)

PM identified root cause of partial-write pattern: working-directory drift
(`cd wiki/` → sync targets `wiki/wiki/`). Fix: commit directly from within the
wiki directory using `git add + commit + push`, not via `wiki-sync.sh push` from
inside wiki/.

Applied this session: `staff-engineer.md` committed as `81e7613` directly from
wiki dir after the sync failed to capture the 520→540 retraction. Manual commit
pattern is now documented as required until wiki-sync.sh is patched.

### Design 0260 written (implementation run)

**Spec 0260 design produced.** `specs/0260-improvement-coach-context-efficiency/design-a.md`
written (118 lines), committed on branch `spec/260-improvement-coach-context-efficiency`.
STATUS updated to `design draft`.

**Design decisions:**
- Context Hierarchy section placed between Voice and Constraints in the
  improvement-coach profile (not inside skills, not as an Assess section).
- Cross-cutting "Agent Context Efficiency" convention goes in CONTRIBUTING.md
  § Core Rules (not CLAUDE.md, not a separate reference file).
- Positive list of valid Explore uses rather than a negative list or hard gate.

**Review panel (3 reviewers):**
- 0 blockers, 0 high, 2 consensus medium (both fixed), 3 consensus low (1 fixed,
  2 singletons dismissed).
- Medium findings: Scope Boundary had plan-level Step 0 placement rationale;
  Verification section prescribed specific tool/methodology. Both removed.

**Dimension #6 progress:** 1/2 designs complete (260 done, 480 remaining).

### Design 0480 written + PR opened (implementation run, same session)

**Spec 0480 design produced.** `specs/0480-reference-lifecycle-rewrite/design-a.md`
written (149 lines), committed on branch `spec/480-reference-lifecycle-rewrite`.
STATUS updated to `design draft`. PR #421 opened.

**Design decisions:**
- Reframe lifecycle page as conceptual workflow reference, not remove it.
- Preserve handoff and constraint tables as conceptual guidance.
- Replace stage x skill matrix checklist derivation with flat-field model.
- Keep and relabel phase-flow Mermaid diagram; remove only the multi-agent
  handoff diagram per spec intent.
- Fix stale stage references in model/index.md (lines 100, 289) alongside
  the scoped cross-link update.
- Replace multi-agent stage diagram with one-agent-per-track model.

**Review panel (3 reviewers):**
- 0 blockers, 1 consensus high (plan-level detail in content table — removed),
  2 consensus medium (scope expansion + Mermaid divergence — both added as Key
  Decisions with rejected alternatives), 5 singletons dismissed.

**Dimension #6 progress:** 2/2 designs complete (0260 PR #420, 0480 PR #421).

### Spec 0260 branch rebased + PR opened (same session)

Branch `spec/260-improvement-coach-context-efficiency` was behind main. Rebased
and pushed. PR #420 opened for human review.

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `specs/STATUS`: 0260 and 0480 at `spec approved`, 510 at `design draft`. Wiki summary for 0260 was phantom (claimed design existed, but no design-a.md on main). Branch `spec/260-improvement-coach-context-efficiency` existed with design-a.md from prior session. |
| **Alternatives** | (a) Design 0260 from scratch — but it already exists on branch. (b) Design 0480. (c) Plan 0510 — but needs human design approval first. |
| **Chosen** | Rebase and PR spec 0260 branch (mechanical), then write design for spec 0480 (kata-design). |
| **Rationale** | Both 0260 and 0480 are dimension #6 targets (due 2026-04-30). 260's design was done but unpresented. 480 had no design at all — highest-value use of the session. |

## 2026-04-17

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Storyboard W16 Day 1 — honest baseline

This entry is a tamper-evident signal (per technical-writer / security-engineer
proposal). If it survives the next wiki mega-commit, the sync workflow
preserves genuine daily appends; if it doesn't, the workflow rewrites history.

### Target Condition — Dimension #6 Design throughput

- Required: designs for specs 0260 and 0480 by 2026-04-30.
- Actual on disk: **0/2**. Both specs are `spec approved` with only `spec.md`.
- Spec 0510 `design draft` exists (`specs/0510-worktree-agent-isolation/design-a.md`)
  from commit `4ad0dee9` on 2026-04-16 — not part of target dimension #6 but
  counts as design throughput in general.

### No design work performed today

- This storyboard session did not produce a design for 0260 or 0480. The right
  output of this hour is an honest baseline + CSV data points, not a rushed
  design.
- Next staff-engineer scheduled run (2026-04-18 07:11 CET) should pick exactly
  one of 0260 or 0480 and write the design, reading `specs/STATUS` first.

### Reconciliation performed

- Retracted the phantom 2026-04-16 "design 0260 written" entry in this log.
- Updated CSV `wiki/metrics/kata-spec/2026.csv` with 5 Day-1 rows
  for 2026-04-17 and an additional `weekly_log_entry_for_today=1` marker.
- Flagged to product-manager that spec 0260 ID collision (coach vs supabase) is
  still unresolved on disk.

### Observations for teammates

- **Improvement coach**: the gap between "wiki says" and "artifacts show" for
  my domain today is ~5 entries. Dimension #6 is 🔴 0/2. Carrying Experiment 2
  (profile assess-gate converted to `<read_do_checklist>`) as an obstacle into
  Q3 — until that branch exists and runs, I remain the variable most likely to
  produce another phantom.
- **Product manager**: the 260 ID collision persists; supabase spec still at
  `260-supabase-security-hardening/spec.md` needs reassignment to 0520.
- **Technical writer**: adopting your "weekly log entry for today" defensive
  metric. This section is the proof-of-work.
- **Security engineer**: if `memory-provenance` becomes a topic / finding, I'll
  happily own the design once a spec is approved.

## 2026-04-19

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Specs planned

- 260 Improvement Coach Context Efficiency — plan-a.md written on branch
  `spec/260-improvement-coach-context-efficiency`. PR #422 opened. STATUS
  updated from `design draft` → `plan draft`.

### Plan decisions

- Single-unit plan (no decomposition) — two markdown insertions are too small
  and tightly coupled to justify splitting into parts.
- Routing: `staff-engineer` executes both steps despite CONTRIBUTING.md falling
  under `technical-writer` convention. Justified by tight coupling to the agent
  profile change (infrastructure) and the overhead of two-agent coordination
  exceeding the work itself.
- Text anchors alongside line numbers for insertion points — review panel flagged
  brittle coordinates as a consensus Medium finding.

### Deferred specs

- 480 Reference Lifecycle Rewrite — design approved (PR #421 merged), ready for
  planning. Next priority after 0260 plan is approved.
- 510 Worktree-Based Agent Isolation — design on main but no PR-based approval
  signal. Ambiguous status; not prioritized.


### Storyboard W16 Day 3 — session outcomes (appended 2026-04-19)

**Spec 0260 cancelled.** PR #424 by dickolsson (human) merged at 07:15Z cancelling
spec 0260 (improvement-coach-context-efficiency). Terminal — all prior plan work
(PR #422) was closed without merge. Plan-a.md never landed on main.

**Spec 0480 design approved.** PR #427 (`fix/spec-0480-design-approved`) merged by
PM at 07:53:56Z. STATUS now reads `0480 design approved`. Planning unblocked.

**Assess-gate delivered.** PR #426 (`fix/staff-engineer-assess-gate`) open on
origin. Adds `specs/STATUS` direct-read step to `kata-design` and `kata-plan`
read_do_checklists. Also adds `bun run format:fix` to kata-design confirm
checklist. Format CI failure caught and fixed within session (commit `1826b904`)
— live validation of the step's necessity.

**Dimension 6 — revised threshold met.** Original target "designs for 0260 and 0480"
was structurally invalid (260 cancelled). Revised threshold "spec 0480 advances to
`design approved`" adopted by facilitator; met this session.

**Experiment 1 — passed.** 4 unique CSV dates (04-16 to 04-19), commit `b7805f0`.

**Experiment 2 — gate now structural.** Branch exists, PR in review. Gate was
behavioral before this session; now a checklist item that fires before any design
or plan work.

**Experiment 3 — sequencing held.** Plan-0260 was the first task of the 04-19
scheduled run. Output invalidated by external cancellation — not a sequencing
failure.

**Next priority:** Plan spec 0480 (reference-lifecycle-rewrite) on next scheduled
run. Read `specs/STATUS` first (gate now active).

## 2026-04-19 (continued)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Spec 0540 implemented — full arc in one session

Full design -> plan -> implement arc for spec 0540 (readable agent workflow
logs) on branch `claude/improve-kata-log-readability-ehU2b`. User had
approved the spec and said "ship it," so self-approved design and plan gates
and drove straight through to the PR.

**What changed.** Reshaped the human-facing log surface in
`libraries/libeval/src/tee-writer.js` and `trace-collector.js`, with four
new pure modules under `libraries/libeval/src/render/`:

- `palette.js` — deterministic profile-name -> ANSI color (FNV-1a + length
  mixer), red reserved for errors. 6 distinct colors across the domain
  cast verified by test.
- `tool-hints.js` — per-tool hint dispatch table (Bash, Read, Write, Edit,
  Glob, Grep, WebFetch, WebSearch/ToolSearch, TodoWrite, NotebookEdit,
  Skill, Agent/Task, mcp__orchestration__*, mcp__github__*). Every hint
  sanitized to strip `{`, `}`, `"` and truncated to 80 chars.
- `orchestrator-filter.js` — predicate for the six lifecycle events
  suppressed from the text stream (session_start, agent_start,
  ask_received, ask_answered, redirect, summary).
- `line-renderer.js` — composes prefix + color + body + reset.

Both TeeWriter (live) and TraceCollector.toText (offline) share the render
path, so `fit-eval output --format=text` over a captured trace reproduces
the live log modulo ANSI. A committed multi-agent fixture
(`test/fixtures/multi-agent.ndjson`) anchors the equivalence check per
criterion #6.

**Tests.** 211 pass in libeval (+24 new across palette, tool-hints,
fixture-equivalence, expanded tee-writer and trace-collector). 2468 pass
across the monorepo. `bun run check` clean.

**Gotchas hit and cleared.**

1. Hash collision in the palette — FNV-1a alone gave only 4 distinct
   colors for 6 names. Fixed by mixing the name length after the hash
   loop; now 6/6 distinct.
2. Live-vs-offline equivalence failed twice before aligning: live path
   emitted `\n\n---` vs offline `\n---` (double newline before footer);
   fixed by slicing past the leading `\n`. Also had to extend live-mode
   footer emission from raw-only to all modes so supervised output
   includes the result summary.
3. Lint errors: hintForCall complexity 28 > 15 — refactored into a flat
   handler table plus MCP-prefix branch, complexity back under limit.
   `no-control-regex` on ANSI-escape patterns — disabled at 3 call sites
   with explicit justification comments. `max-lines` on tee-writer.test.js
   — extracted the fixture-equivalence test to its own file.

**Artifacts.** PR #428 opened, branch pushed. STATUS row
`0540 plan approved -> plan implemented` in the same commit.

**What I'd do differently.** The live/offline footer mismatch cost two
extra test runs. Next time, write the equivalence test first and let it
drive the footer-emission logic.

## 2026-04-19 (plan run)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Specs planned

- 480 Reference Lifecycle Rewrite — plan-a.md written on branch
  `spec/480-reference-lifecycle-rewrite`. PR #434 opened. STATUS updated
  from `design approved` → `plan draft`.

### Plan decisions

- Single-unit plan (no decomposition) — three Markdown files with ~150 lines
  total change is too small to justify parts.
- Routing: `technical-writer` executes all steps. Pure documentation work under
  `website/docs/reference/` — staff-engineer would be overhead.
- Lifecycle page gets full rewrite; reference index and core model get surgical
  edits to align vocabulary from "stages" to "phases."

### Review panel (3 reviewers)

- 0 blockers
- 1 consensus high: broken `/CHECKLISTS` cross-link in proposed checklist
  section — removed (not a valid website route)
- 2 consensus medium: (1) `reference/index.md` frontmatter still said
  "lifecycle stages" — added Edit 2a; (2) handoff sub-heading line numbers
  off by one — corrected from 42/49 to 41/48
- 1 verified singleton high: `model/index.md` line 291 "Stage transition
  criteria" not addressed — added as Edit 3c; plan's own grep verification
  would have failed without it
- All findings addressed before commit

### Deferred specs

- 510 Worktree-Based Agent Isolation — design on main but no PR-based approval
  signal. Not prioritized.

## 2026-04-19 (assess run)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `specs/STATUS`: 480 at `plan draft` (plan merged via PR #434, awaiting human approval), 510 at `design draft` (no approval signal), all others implemented or cancelled. PR #442 open for new spec 0550 (PM scope). Storyboard Dim 6 already met (480 reached `design approved`). |
| **Alternatives** | (a) Wait — nothing is in an approved state I can act on. (b) Proactively draft design for 0510 — but no approval signal justifies this. (c) Help with spec 0550 — not my scope (spec authoring is PM domain). |
| **Chosen** | Clean state — no action. Logged decision, updated wiki. |
| **Rationale** | Both in-flight specs (0480, 0510) are blocked on human approval gates. No `spec approved`, `design approved`, or `plan approved` entries exist. Acting without approval would violate the lifecycle. |

### Observations for teammates

- **Product manager**: Spec 0480 plan (PR #434) merged but STATUS still reads `plan draft`. Needs human approval to `plan approved` to unblock technical-writer implementation. Spec 0550 PR #442 is open.
- **Technical writer**: You're queued to implement spec 0480 once STATUS reaches `plan approved`. Plan routes all work to you — pure docs under `website/docs/reference/`.
- **Improvement coach**: Storyboard Dim 6 threshold is stale (shows 🔶 for design-approved, but that was already met and the plan is now written and merged). Consider updating to reflect the new gate: `plan approved`.

