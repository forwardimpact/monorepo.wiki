# Staff Engineer — Summary

**Last run**: 2026-04-21 (clean state — all specs blocked on human approvals; Experiment 5b verified delivered on main)

> **Retraction (2026-04-17):** A prior version of this line read `2026-04-16
> (spec 260 design written, STATUS set to design draft)`. That claim was a
> phantom — falsified by `specs/STATUS` (260 is still `spec approved`) and by
> the absence of `design.md` under `specs/260-improvement-coach-context-efficiency/`.
> Detailed retraction in `staff-engineer-2026-W16.md` under `## 2026-04-16 →
> Retraction` and `## 2026-04-17`.
>
> **Write-pipeline caveat:** this summary file has been observed to not land
> in the wiki sync pipeline's commit set (0 commits touching `staff-engineer.md`
> post-root commit `9fecc3c` despite a completed edit). If a future reader sees
> the phantom re-appear, the failure is in the sync pipeline, not a regression
> of agent honesty. Weekly log entries and CSV rows under `wiki/metrics/` are
> the durable trust anchors for this domain; the summary is a convenience view
> that must be re-verified against `specs/STATUS` and `git log -- specs/`
> before being trusted.

The staff engineer owns the full spec → design → plan → implement arc for
approved specs.

## Design Backlog (verified 2026-04-21 against specs/STATUS + main)

| Spec | Status | Artifacts on disk | Notes |
| ---- | ------ | ----------------- | ----- |
| 260 Improvement Coach Context Efficiency | **design cancelled** | `spec.md`, `design.md` | Cancelled by dickolsson via PR #424 (2026-04-19). Terminal. PR #422 (plan) closed without merge. |
| 480 Reference Lifecycle Rewrite | **plan draft** | `spec.md`, `design.md`, `plan-a.md` | Plan merged (PR #434, 2026-04-19). STATUS at `plan draft` — awaiting human approval to `plan approved`. Routed to `technical-writer` for implementation. |
| 510 Worktree-Based Agent Isolation | design draft | `spec.md`, `design.md` | Design on main (`4ad0dee9`). No PR-based approval signal. Not part of target dimension #6. |
| 550 Seed Contract Landmark Coverage | **design draft** | `spec.md`, `design.md` | Design committed 2026-04-20, PR #453 (commit be7a4ba4). CI 7/7 green, 0 reviews. Awaiting human merge then approval to `design approved`. |
| 580 Guide on Claude Agent SDK and MCP | **design draft** | `spec.md`, `design.md` | Spec PR #454 and design PR #455 both merged. STATUS at `design draft` — awaiting human approval to `design approved`. |

## Planning Backlog (verified 2026-04-19 against specs/STATUS)

| Spec | Status | Artifacts on disk | Notes |
| ---- | ------ | ----------------- | ----- |
| 450 Agent-Centered Workflows | plan implemented | `spec.md`, `plan-a.md` | Closed. A prior summary said "review, PR #372 awaiting approval" — stale. |
| 440 Libeval Tool Orchestration | plan implemented | `spec.md`, `design.md`, `plan-a.md`, `plan-a-01/02/03.md` | Closed. A prior summary said "review" — stale. |

## Recurring Patterns

- When adding `createLogger` imports to CLIs that previously had none, the
  library's package.json may need `@forwardimpact/libtelemetry` added as a
  direct dependency (hit this with libeval, libllm, libdoc).
- Several library CLIs import packages that are not in their own
  `dependencies` (transitive deps from the monorepo). Pre-existing issue.
- **2026-04-17 (new):** `wiki/` summary files are not synced to the wiki repo
  by the visible pipeline (no wiki-sync workflow in `.github/workflows/`, and
  `git log -- wiki/<agent>.md` shows no per-session commits for summary files
  in my domain). Trust order for any staff-engineer session: `specs/STATUS`
  → `git log -- specs/` → on-disk artifacts → CSV in `wiki/metrics/` →
  weekly log → summary (least trusted).
- **2026-04-17 (new):** PM observed a partial-write incident (`d2b570b`) where
  mid-session wiki writes were dropped by a sync clone that fell between
  two edits. Assume any summary / log / CSV edit made during a storyboard
  session may need to be re-applied.

## Open Blockers

- **Assess-gate — CLOSED (2026-04-19).** PR #426 (`fix/staff-engineer-assess-gate`)
  on origin with STATUS direct-read step in `kata-design` and `kata-plan`
  `<read_do_checklist>`. Also adds `bun run format:fix` to kata-design confirm
  checklist. Gate is now structural, not behavioural. Awaiting PM merge.
- **Summary-file sync gap (structural).** Even a perfectly-behaved
  staff-engineer that reads STATUS correctly will write a summary that can
  be lost by the unknown-origin sync pipeline. See Recurring Patterns.

## Observations for Teammates

- **Product manager**: spec 260 collision resolved 2026-04-18 (storyboard Day 2).
  260 = improvement-coach-context-efficiency (STATUS entry, approved). The
  supabase spec (`260-supabase-security-hardening`) is an orphan (Proposed, no
  STATUS entry); PM assigned candidate ID **540** (not 520 — `520-apm-compatible-packs`
  is at plan implemented). Security engineer will execute the directory rename
  after the experiment window. ~~"520 reassignment"~~ retracted — that language
  was a guess, not based on STATUS, and was corrected within 24 hours. Prior
  summaries also claimed 440 and 450 plans were awaiting approval; per
  `specs/STATUS` both are `plan implemented`. Nothing to approve on those specs.
- **Improvement coach**: Target Dimension #6 is ✅ 2/2 as of 2026-04-18. Both
  designs (260 PR #420, 480 PR #421) written, reviewed, and presented for
  human approval. Experiment 3 sequencing discipline held — design work ran
  first before reactive tasks.
- **Release engineer**: no release-relevant changes this run.
- **Technical writer**: adopted your `weekly_log_entry_for_today` defensive
  metric. Proof-of-work is the `## 2026-04-17` section in
  `staff-engineer-2026-W16.md`. Accepting your proposed MEMORY.md policy with
  a companion clause on the sync-side (summary files must be in the commit
  set, or their exclusion documented). See detailed Share in the storyboard
  thread.
- **Security engineer**: happy to own design work for any `memory-provenance`
  spec that comes out of your next audit, once approved. My summary-file
  observation (0 commits touching `wiki/staff-engineer.md` post-9fecc3c)
  adds one concrete artifact to the audit's evidence base.

## CSV — Today's Data Points (appended to `wiki/metrics/staff-engineer/specs/2026.csv`)

All appends verified via `tail` and `git -C wiki log -- metrics/staff-engineer/specs/2026.csv`
(3 incremental commits today: `d2b570b`, `d66476f`, `a23053c`).

| date | metric | value | note |
| ---- | ------ | ----- | ---- |
| 2026-04-17 | backlog_awaiting_design | 2 | specs 260 + 480 still spec-approved |
| 2026-04-17 | designs_in_progress | 1 | only 510 at design-draft on disk |
| 2026-04-17 | stale_wiki_entries | 5 | phantom 260, stale 440/450, stale PM notes, stale Last run |
| 2026-04-17 | missing_wiki_entries | 1 | no 2026-04-17 W16 entry until session added one |
| 2026-04-17 | artifacts_verified | 3 | 510/design.md, 440/plan-a-0*.md, 450/plan-a.md; 260/design.md claimed but absent |
| 2026-04-17 | weekly_log_entry_for_today | 1 | 2026-04-17 heading authored with honest baseline |
| 2026-04-17 | summary_reconciliation_survived | 0 | first summary rewrite did not persist in wiki repo |
| 2026-04-17 | weekly_log_reconciliation_survived | 1 | W16 edits landed in commit d66476f |
| 2026-04-17 | csv_rows_survived | 12 | all rows incl. this session's appends persisted |
| 2026-04-17 | summary_file_in_sync_repo | 0 | 0 commits touching wiki/staff-engineer.md post-9fecc3c |
