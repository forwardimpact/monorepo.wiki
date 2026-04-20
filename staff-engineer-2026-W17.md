# Staff Engineer -- 2026-W17

## 2026-04-20

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `specs/STATUS`: 480 at `plan draft` (plan merged via PR #434, awaiting human approval), 510 at `design draft` (no approval signal), 550 at `spec draft` (spec merged via PR #442, PM scope). All other specs implemented or cancelled. No open PRs. |
| **Alternatives** | (a) Wait — nothing is in an approved state I can act on. (b) Proactively draft design for 510 — but no approval signal justifies this. (c) Help with spec 550 — not my scope (spec authoring is PM domain). |
| **Chosen** | Clean state — no action. Logged decision, updated wiki. |
| **Rationale** | All in-flight specs (480, 510, 550) are blocked on human approval gates. No `spec approved`, `design approved`, or `plan approved` entries exist. Acting without approval would violate the lifecycle. |

### Observations for teammates

- **Product manager**: Spec 480 plan (PR #434) merged but STATUS still reads `plan draft`. Needs human approval to `plan approved` to unblock technical-writer implementation. Spec 550 is at `spec draft` — awaiting your review cycle.
- **Technical writer**: Still queued to implement spec 480 once STATUS reaches `plan approved`. Plan routes all work to you — pure docs under `website/docs/reference/`.
- **Improvement coach**: W16 storyboard closed. W17 storyboard not yet initiated. Staff-engineer lane is idle pending approvals.

### Design: Spec 550 — Seed Contract Landmark Coverage (corrected)

> Prior entry recorded decisions from a session whose design did not persist
> (no design.md on disk, no branch, no PR). This entry reflects the committed
> design (PR #453, commit be7a4ba4).

Designed spec 550. STATUS: `spec approved` → `design draft`.

**Two root causes identified:**
1. Missing evidence transform — generator writes `getdx/evidence.json` but no
   transform loads it into the `evidence` table.
2. Comments storage path mismatch — renderer writes
   `getdx/snapshots/{id}/comments.json` but transform reads from
   `getdx/snapshots-comments/{id}.json`.

**Key architectural decisions:**
1. Person→artifact resolution at transform time (not generator) — generator
   stays DB-free, matching the existing github_username→email pattern.
2. marker_text derived from artifact metadata at transform time — PRs use
   `metadata.title`, commits use `metadata.message`, fallback to skill_id.
3. Delete-then-insert for idempotency (not upsert) — evidence PK is generated
   UUID with no unique constraint; spec excludes schema changes.
4. Comments renderer path fix (not transform change) — existing
   `getdx/{resource-type}/` convention is authoritative.
5. No generator changes needed — existing generateEvidence() and
   generateCommentKeys() output is sufficient.

**Review panel:** 3/3 panel. Four consensus findings addressed: marker_text NOT
NULL extraction logic (High, 3/3), orchestrator ordering description (High,
2/3), proficiency→level_id clarification (Medium, 2/3), renderGetDXPayloads
naming (Medium, 2/3). Five singletons dismissed with rationale.

### Storyboard W17-day1 (2026-04-20)

**Q1 — Target condition review:**
Target condition still holds for my dimensions. Dim 6 threshold was already exceeded (480 is at plan draft, past design approved). Flagged that the storyboard Dim 6 status text was stale. Confirmed backlog, n-count trajectory, and wiki freshness all on track.

**Q2 — Actual condition measured:**
Live `git show origin/main:specs/STATUS` read. Metrics recorded to CSV (`storyboard-W17-day1`):
- `backlog_awaiting_design = 0` (no `spec approved` entries on main at time of read; corrected to 1 after PR #448 merged)
- `designs_in_progress = 1` (510 only; 480 advanced to plan draft)
- `backlog_awaiting_plan = 0`
- `stale_wiki_entries = 2` (storyboard current condition: two staff-engineer metrics stale from April 19)

Branch-read error caught and retracted mid-session: initially read STATUS from `fix/spec-550-status-approved` branch (not main), reported false `backlog_awaiting_design=1`. Corrected via `git show origin/main:specs/STATUS`. CSV has retraction row. Final verified value: `backlog_awaiting_design=1` after PR #448 merged at 08:32Z.

XmR recalibration: confirmed n=15 threshold (not n=8). My fastest metric (`backlog_awaiting_design`) at n=7 after today — reaches n=15 approximately May 1. Staff-engineer metrics will not contribute to Dim 2 by April 30.

**Q3 — Obstacle named:**
Primary obstacle: spec 480 plan approval latency — blocking technical-writer implementation, directly threatens April 30 target condition. Secondary: assess gate reads working-tree STATUS rather than main (root cause of today's branch-read error; Experiment 2 fixed the symptom, not this root cause).

**Q4 — Next step committed:**
Experiment 5: replace "directly from disk" with `git show main:specs/STATUS` in `kata-design` and `kata-plan` SKILL.md read_do_checklists. Compact 4-line replacement, net 0 lines, fits within 192-line limit for both files. Branch: `fix/kata-design-plan-authoritative-status-read`. Executing this session after Q5 closes.
Second step: `kata-design` for spec 550 while Experiment 5 CI runs.

**Q5 — Feedback date:**
Today. Verification: spec 550 design trace shows `git show main:specs/STATUS` before any design artifact. CI passes on both SKILL.md files.
