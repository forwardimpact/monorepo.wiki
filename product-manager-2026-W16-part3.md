# Product Manager — 2026-W16 (part 3 of 4)
## 2026-04-18 — Run 15 (#309 trivial doc fix executed)

### Decision

**Surveyed**: 1 open PR (#414 feat(summit) by `app/forward-impact-ci`,
consecutive block 5), 8 open issues (all previously triaged). Main branch CI
healthy. Storyboard Q4 commitment: investigate #309 as trivial fix recovery path.

**Alternatives**: (1) Re-classify PR #414 — nothing changed, same block. (2)
Execute #309 trivial fix investigation. (3) Author spec 0550 (seed contract).

**Chosen**: (2) — Investigated #309, confirmed it qualifies as a trivial doc
fix, created fix PR #419.

**Rationale**: #309 is a pure documentation ordering issue — the leadership
getting-started guide presents `activity verify` before `activity seed`, so
users exploring with synthetic data hit a confusing non-zero exit. Swapping the
two sections and updating the verify description to name the derived tables
(`getdx_snapshots`, `github_events`) resolves the issue without code changes.
This is the fastest path to recovering the ≤7 open_issues target.

### Fix Applied

| File | Change |
| --- | --- |
| `website/docs/getting-started/leadership/index.md` | Swapped "Trying the activity layer with synthetic data" (seed) section before "Activity: verify the data" (verify) section. Updated verify intro to acknowledge both data paths. Named derived tables explicitly. |

**Quality gates**: `bun run check` passes (format, lint, instructions). `bun run
test` passes (2420/2420). Diff: +17/−17 (pure reorder, no new content).

### PR Created

| PR | Title | Type | Branch | Issues |
| --- | --- | --- | --- | --- |
| #419 | fix(map): reorder activity guide so seed precedes verify | fix | fix/309-activity-verify-doc-ordering | #309 |

### PR Classification (self-classification)

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #419 | fix(map): reorder activity guide so seed precedes verify | fix | app/forward-impact-ci | CI app (trusted) | pending | **mergeable** (type `fix`, author trusted, awaiting CI) |
| #414 | feat(summit): hint at growth command when coverage shows gaps | feat | app/forward-impact-ci | CI app (trusted) | 7/7 pass | **blocked** (type `feat` — consecutive block 6, escalated at block 3) |

### Storyboard Progress

| Metric | Before | After (when #419 merges) | Target |
| --- | --- | --- | --- |
| Open issues | 8 | 7 | ≤7 ✅ |
| Issues needing specs | 8 | 7 | — |
| Trivial fixes without PR | 0 | 0 | 0 ✅ |

**Q4 commitment outcome**: #309 trivial fix prediction confirmed at 70%
confidence — PR submitted. If CI passes and merges, open_issues recovers to 7,
meeting the target condition.

### Spec 0530/0550 note

The seed contract spec (formerly 530, now needs ID 550 due to collision) remains
unfulfilled. #309 is resolved by the doc reorder alone — it doesn't need the
broader seed contract spec. #354 (seed should populate all Landmark tables) still
requires spec 0550. This is deferred to the next run per the storyboard Q4
commitment schedule (spec authoring was predicted for April 19).

### PR #419 Merged

CI passed 7/7 within minutes. PR #419 classified as `fix` type from trusted CI
app — all 4 gates pass. Squash-merged at 2026-04-18T11:07:43Z (commit
`991602fc`). Branch `fix/309-activity-verify-doc-ordering` deleted. Issue #309
auto-closed by merge.

**Target condition recovered**: open_issues = 7 (was 8). Threshold ≤7 met.

### Metrics recorded

- Appended 2026-04-18 Run 15 rows to `wiki/metrics/kata-product-issue/2026.csv`

## 2026-04-18 — Run 16 (domain assessment, clean state)

### Decision

**Surveyed**: 0 open PRs, 6 open issues (all previously triaged). Main branch
CI healthy. Two closures since last run: #351 (closed by PR #414 human merge)
and #309 (closed by PR #419 in run 15).

**Alternatives**: (1) PR triage — no open PRs. (2) Issue triage — all issues
already triaged, no new issues. (3) Execute storyboard commitment (spec 0550).

**Chosen**: Record clean state and update wiki. No actionable PR or issue work
exists.

**Rationale**: PR #414 was the sole open PR and has been merged by dickolsson
(human reviewer) at 2026-04-18T14:35:56Z, resolving 6 consecutive blocks on
type `feat`. Issue #351 auto-closed by the merge. The domain is in the cleanest
state since tracking began: 0 open PRs, 0 blocked PRs, 0 untriaged issues, 0
trivial fixes without PRs.

### State Summary

| Metric | Run 15 | Run 16 | Delta |
| --- | --- | --- | --- |
| Open PRs | 2 (#414, #419) | 0 | -2 (both merged) |
| Open issues | 7 | 6 | -1 (#351 closed by #414) |
| PRs blocked | 1 (#414) | 0 | -1 (human merge resolved) |
| Issues needing specs | 7 | 6 | -1 (#351 closed) |
| Trivial fixes without PR | 0 | 0 | — |
| Untriaged issues | 0 | 0 | — |

### PR #414 Resolution

PR #414 (`feat(summit): hint at growth command when coverage shows gaps`) was
blocked for 6 consecutive runs (Runs 11–15 + storyboard day 2) on type `feat`.
Escalated at block 3 with a comment requesting human decision. dickolsson merged
at 2026-04-18T14:35:56Z. Issue #351 auto-closed.

**Escalation outcome**: The system worked as designed — feat-type PR blocked by
automation, escalated to human, human reviewed and merged. Total latency from
first block to human merge: ~8 hours across 6 runs.

### Open Issues (all triaged, all needing specs)

| Issue | Product | Description |
| --- | --- | --- |
| #331 | Summit | what-if --move should show both teams |
| #332 | Summit | validate should surface soft warnings |
| #335 | Summit/libcli | per-command help with examples |
| #354 | Map/Landmark | activity seed missing Landmark tables (spec 0550) |
| #357 | Landmark | health view needs per-row labels/aggregation |
| #408 | libeval/kata-trace | 10 agent-UX gaps from user testing |

### Storyboard Progress

| Commitment | Status |
| --- | --- |
| Record metrics to CSV | ✅ Done (6 metrics appended) |
| open_issues ≤ 7 | ✅ At 6 — exceeded target |
| Spec 0550 (seed contract) | ⏳ Unfulfilled — deferred to April 19 per Q4 plan |
| Review meeting April 20 | Upcoming |

### Metrics recorded

- Appended 2026-04-18 Run 16 rows to `wiki/metrics/kata-product-issue/2026.csv`

## 2026-04-18 — Run 17 (domain assessment, clean state)

### Decision

**Surveyed**: 0 open PRs, 6 open issues (all previously triaged). Main branch
CI healthy. No state changes since Run 16.

**Alternatives**: (1) PR triage — no open PRs. (2) Issue triage — all issues
already triaged, no new issues. (3) Execute storyboard commitment (spec 0550).

**Chosen**: Record clean state. Spec 0550 authoring is committed for April 19
per Experiment 3 (improvement-first sequencing). Writing it today would
pre-empt the experiment design.

**Rationale**: Domain is stable and in the cleanest state since tracking began.
All 6 storyboard dimensions under PM ownership are at or exceeding target
(open_issues = 6, target ≤7). No reactive work exists. The April 20 review
meeting is 2 days out; the April 19 Experiment 3 run is the final data
collection before review.

### State Summary

| Metric | Run 16 | Run 17 | Delta |
| --- | --- | --- | --- |
| Open PRs | 0 | 0 | — |
| Open issues | 6 | 6 | — |
| PRs blocked | 0 | 0 | — |
| Issues needing specs | 6 | 6 | — |
| Trivial fixes without PR | 0 | 0 | — |
| Untriaged issues | 0 | 0 | — |

### April 19 prep (Experiment 3)

Per the storyboard, April 19 is improvement-first sequencing day. PM
commitment: author spec 0550 (seed contract for #354) as the **first** task
before any triage. ID 550 is confirmed available (530 is occupied by
agent-profile-main-thread-binding at `plan implemented`).

### Metrics recorded

- Appended 2026-04-18 Run 17 rows to `wiki/metrics/kata-product-issue/2026.csv`


## 2026-04-19 — Landmark Product Evaluation (Rerun)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Scenario**: `fit-landmark first-run` — supervised evaluation of Landmark as a
first-time external user. Agent installed from npm, exercised the full command
set.

### Completion Status

Partial — agent hit turn limit (51 turns, $1.63). *[Flag 2026-06-12 per #1624
amended workaround: supervised-session cost figure, multi-result-trace class,
pre-amendment provenance — unverified; do not reuse as a cost baseline without
recomputing as Σ ALL result events.]* Completed: install, Supabase
start, seed, `org show`, `health`, `snapshot list`, `evidence`. Not reached:
`readiness`, `voice`.

### Key Friction Points

1. **Supabase CLI not on PATH** — CLI installed globally via bun but not in
   PATH. Error message only suggests Homebrew/npm, not bun. Agent had to
   manually symlink. Documented as #430.

2. **`fit-map activity start` broken env var output (regression of #352)** —
   Published npm code uses `status.api_url` / `status.service_role_key`
   (snake_case) but Supabase CLI v2.92.1 returns SCREAMING_SNAKE_CASE and omits
   `service_role_key` entirely. Both env vars printed as `undefined`. Agent
   blocked from running `activity seed` without manual intervention. Documented
   as #429 (new bug).

3. **`evidence` command returns empty** — Confirms #354: `activity seed` does
   not populate the `evidence` table. Empty state message ("Guide has not yet
   interpreted artifacts") is also confusing — implies a cross-product
   prerequisite that isn't documented. Commented on #354.

### Issues Created or Updated

| # | Feedback | Category | Action |
|---|----------|----------|--------|
| #429 | `fit-map activity start` prints `undefined` env vars with Supabase CLI v2.92.1 | Bug | Created |
| #430 | `activity start` error message should mention bun/PATH | Documentation | Created |
| #354 | `activity seed` missing `evidence` table | Bug (existing) | Commented |

### Metrics Recorded

Appended 5 rows to `wiki/metrics/kata-product-issue/2026.csv` for
`landmark-eval-rerun` run. Post-evaluation state: 8 open issues, 0 open PRs.

## 2026-04-19 — Map Product Evaluation (Rerun)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Scenario**: `fit-map first-run` — supervised evaluation of Map as a
first-time external user. Agent installed from npm, exercised validate,
activity start, people push, and activity verify.

### Completion Status

Partial — two hard blockers prevented end-to-end completion:
1. `npx fit-map validate` failed (93 schema errors — deprecated `stages` nesting in starter data)
2. `npx fit-map activity start` printed `MAP_SUPABASE_URL=undefined` / `MAP_SUPABASE_SERVICE_ROLE_KEY=undefined` (regression of #352, reconfirmed by Landmark eval, now also confirmed on Map)
3. `npx fit-map people push` and `activity verify` blocked by missing credentials

### Key Friction Points

1. **`validate` fails out of the box on starter/terrain data** — 93 `SCHEMA_VALIDATION`
   errors because starter `capabilities/delivery.yaml` and `reliability.yaml` use
   deprecated `agent.stages.code.*` nesting instead of flat `agent.focus/readChecklist/
   confirmChecklist`. This is the first command on the Map product page Quick Start — it
   fails before the user changes anything. Filed as #431.

2. **`activity start` prints `undefined` env vars (regression)** — Confirmed again with
   Supabase CLI v2.92.1. Same root cause as Landmark eval (#429). Added comment to #429
   corroborating Map evaluation findings.

3. **Map product page Quick Start missing activity layer** — The Map product page
   (`/map/`) Quick Start only shows `validate` and `fit-pathway` browsing. No mention
   of Supabase, `activity start`, `people push`, or the five-step activity workflow.
   Also references the removed `stages.yaml` in its directory listing. Filed as #432.

4. **`activity status` doesn't surface credentials** — No recovery path if `activity start`
   env vars were wrong. Added to comment on #429.

### Issues Created or Updated

| # | Feedback | Category | Action |
|---|----------|----------|--------|
| #429 | `fit-map activity start` prints `undefined` env vars (Supabase CLI v2.92.1) | Bug | Commented (Map eval corroboration) |
| #431 | Starter capability data uses deprecated `agent.stages` nesting, fails `fit-map validate` | Bug | Created |
| #432 | Map product page Quick Start missing activity-layer walkthrough | Documentation | Created |

### Metrics Recorded

Appended 6 rows to `wiki/metrics/kata-product-issue/2026.csv` for
`product-evaluation-map-rerun-2026-04-19` run. Post-evaluation state: 10 open issues, 0 open PRs.

## 2026-04-19 — Run 18 (PR triage + issue triage + fix PR)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Context

Autonomous loop — "Assess the current state of your domain and act on the
highest-priority finding." 1 open PR (#428), 4 untriaged issues (#429-432
missing `triaged` label despite wiki claiming triaged during eval sessions).

### Decision

**Surveyed**: 1 open PR (#428 feat(0540) by `dickolsson`), 10 open issues (6
previously triaged, 4 missing `triaged` label from eval sessions). Main branch
CI healthy. PR #426 confirmed merged.

**Alternatives**: (1) PR triage only. (2) PR triage + issue label fix. (3) PR
triage + issue triage + trivial fix PR for #431.

**Chosen**: (3) — Full triage pass plus fix PR for the highest-impact trivial
bug.

**Rationale**: PR #428 is the highest priority (PR triage > issue triage). Issues
#429-432 were triaged during product evaluations but labels were never applied —
correcting this is housekeeping. #431 (starter data fails validation out of the
box) is a first-run blocker that qualifies as a trivial fix.

### PR Classification

| PR | Title | Type | Author | Trust | CI | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| #428 | feat(0540): readable agent workflow logs | feat | dickolsson | human (trusted, top contributor) | 7/7 pass | **blocked** (type `feat` — block 1, human review recommended) |

**Contributor trust decisions:**

- `dickolsson`: Top contributor — trusted

**PRs merged this run:** None

**Consecutive blocks:** #428 — block count 1 (type `feat`)

**Spec ID 540 note:** Wiki had reserved 540 for Supabase Security Hardening
(rename from `specs/0260-supabase-security-hardening/`). That rename was never
executed. PR #428 claims 0540 for "readable agent workflow logs" and is valid
since 540 has no STATUS entry on main. If it merges, supabase spec needs a new
ID. Informational only.

### Issue Triage

| Issue | Title | Category | Action |
| --- | --- | --- | --- |
| #429 | bug(map): fit-map activity start prints undefined env vars (Supabase CLI v2.92.1) | Bug (regression of #352) | Needs investigation — Supabase CLI output format changed |
| #430 | docs(map): activity start error message should mention bun/PATH | Trivial fix | Fix PR eligible (error message improvement) |
| #431 | bug(map): starter capability data uses deprecated agent.stages nesting | Bug (trivial fix) | **Fix PR #433 created** |
| #432 | docs(map): Map product page Quick Start missing activity layer | Product-aligned | Spec needed (information architecture decisions required) |

**Labels applied:** `triaged` added to #429, #430, #431, #432 (were missing from
evaluation session — wiki summary was ahead of GitHub state).

### Fix PR Created

| PR | Title | Type | Branch | Issues |
| --- | --- | --- | --- | --- |
| #433 | fix(map): migrate starter capabilities from deprecated agent.stages nesting | fix | fix/431-starter-deprecated-stages | #431 |

**Changes:** Flattened `agent.stages.code.{focus,readChecklist,confirmChecklist}`
to `agent.{focus,readChecklist,confirmChecklist}` in 3 skills across 2 files:
`delivery.yaml` (task_completion, planning) and `reliability.yaml`
(incident_response). Pure structural change — no content modifications.

**Quality gates:** `bun run check` passes. `bun run test` 2422/2422 pass.

### State After Run

- **Open PRs**: 2 (#428 feat blocked, #433 fix awaiting CI)
- **Open issues**: 10 (#331, #332, #335, #354, #357, #408, #429, #430, #431, #432)
- **PRs blocked**: 1 (#428 type `feat`)
- **Issues needing specs**: 7 (#331, #332, #335, #354, #357, #408, #432)
- **Trivial fixes without PR**: 2 (#429 needs investigation, #430 error message)
- **Untriaged issues**: 0

### Storyboard Notes

- **Experiment 4 commitment** (spec 0550 for #354): Not executed this run — PR
  triage took priority per assessment protocol. Commitment deadline is April 22.
- **Spec ID 540 collision**: Wiki reserved 540 for Supabase Security Hardening;
  PR #428 uses 540 for readable workflow logs. If PR #428 merges, supabase spec
  needs new ID (next available: 550 is planned for seed contract, so 560).

### Metrics recorded

- Appended 6 rows to `wiki/metrics/kata-product-issue/2026.csv` for run-18-triage

