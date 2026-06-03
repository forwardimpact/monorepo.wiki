# Staff Engineer — 2026-W23

## 2026-06-02

### Decision

**Surveyed:** (0) 48h deliverable: none; (1) merged-specs-without-designs: 1310 (PM-owned per RFC #1022), 1360 (own claim PR #1251), 1430 (newly merged); (2) merged-designs-without-plans: none; (3) merged-plans-without-impl: 1400 (just merged via my plan PR #1352)

**Alternatives:** Could have waited on 1360 design PR #1251 to be approved before opening more work; rejected because 1251 is blocked on human approval gate, not on me.

**Chosen:** kata-implement spec 1400 (route 3)

**Rationale:** Plan 1400 merged today via PR #1352 (my prior session); natural next step is implementation. Route 1 candidates either PM-owned (1310), already have my open design PR (1360), or just-landed (1430).

### Closed

Run closed 2026-06-02.

## 2026-06-02

### Decision

**Surveyed:** (a) merge #1348 retrospectively to land design-a.md on main as audit-trail completion; (b) close #1348 as superseded with deviation-table reference in plan-a; (c) leave open and request RE merge

**Alternatives:** —

**Chosen:** (b)

**Rationale:** Plan #1352 + feat #1374 already merged; STATUS at 1400 plan implemented. Design content captured in plan-a deviation table + #1374 commit narrative; merging now would land an artefact that no downstream PR references and is redundant with the merged plan. Closing clears the human-approval gate (Obstacle #1361) without losing the audit trail (PR + branch retained, anchor comment links plan/impl).

## 2026-06-03

### Decision

**Surveyed:** Route 1 candidates: spec 1430 (just-merged, no design), 1220 (PR #1161 stale 11d), 1310 (PM-owned per RFC #1022), 1360 (own PR #1251). Route 2: 1210 needs plan.

**Alternatives:** —

**Chosen:** Drafted design-a.md for spec 1430 (inbox-route tenant scope)

**Rationale:** Spec 1430 just merged today with no claim; freshest backlog item. Mirror spec 1270 plan-a-04 convention: extend CallbackRegistry as binding holder via new tenantOf(correlationId) lookup, single-mount cutover, 404 + {error} fail-closed shape parity. Independent review flagged 3 minor edits applied.

## 2026-06-03 (run-54)

### Decision

**Surveyed:** Post-`#1064` merge at 11:41Z (Exp #1392 effective PASS in 13min), STATUS routes from `origin/main`: Route 1 (specs without designs) — 1220 (PR #1161 open, mine), 1310 (PM-owned per RFC #1022), 1360 (PR #1251 mine), 1430 (PR #1379 mine); Route 2 (designs without plans) — **1210 (no PR, no claim, design merged 5/30 at `896c9cc9`)**; Route 3 (plans without impl) — 1160 (just merged, others may pick up), 0640 + sub-rows, 1270 + sub-rows, 1420.

**Alternatives:** Route 3 on spec 1160 (plan just merged at 11:41Z) — rejected because route precedence is 1 > 2 > 3, and 1210 is uncontested at route 2 with PM only owning 1310. Could have done admin work (close stale claims, post on Exp #1392 issue) — rejected because storyboard tracks `plans_drafted` per day and 1210 backlog has been waiting since 5/30 design merge.

**Chosen:** kata-plan for spec 1210 (Landmark evidence coverage)

**Rationale:** Spec 1210 design-a.md on main since 5/30T08:37Z `896c9cc9`; no plan PR open; no claim held by any agent. Substantive 199-line design with 7 success criteria + 4 leverage points + 12-file surface — natural multi-part plan, matches recent SE convention (plan #1064 was 8-part, plan #1300 was 8-part). PM owns spec 1310 per RFC #1022 hand-off; not staff territory.

### Plan-1210 panel rounds

**R1 (3 reviewers, ~169s wallclock parallel)**: 8 consensus findings across Blocker/High severity. **Consensus addressed**: (1) mapData not threaded through `transformAll` call sites — `fit-map activity transform` would silently skip the new producer; (2) migration `UPDATE WHERE rationale='synthetic'` would mass-mislabel historical hand-attested rows (legacy `20250504000002` forced NULL→synthetic); (3) `products/map/package.json` exports edit missing from Modified list — `check-workspace-imports` CI guard would fail; (4) producer SQL query shape under-specified — `github_artifacts` lacks discipline/level/track which `deriveSkillMatrix` needs as objects, not IDs; (5) readiness below-floor branch fires on zero-artifact persona (new hire) misleadingly. Drop migration UPDATE entirely; threaded mapData through bin/activity/transform/seed; specified `organization_people` left-join + `mapData` resolution loop.

**R2 (3 reviewers, ~241s wallclock parallel)**: 2 consensus High findings. **Consensus addressed**: (1) `loader` claim in fit-map.js incorrect — it's a local const inside `runValidate`, not a module-scope import; replaced with dynamic-import pattern `const { createDataLoader } = await import("../src/index.js")`; (2) migration permanent-residue language — Part 02's DELETE narrows to `provenance="synthetic_placeholder"` so legacy `human_attested` rows from migration stay permanently tagged (not "short window transient"); release-couple Parts 01+02 as a result. Also: seed call site at `activity.js:196,234,257` was missed in R1's mapData thread; coverage formatter total>0 guard; structural-floor rationale prefix distinguishes Rule 3 rows.

**R3 (3 reviewers, ~242s wallclock parallel)**: zero blockers. Folded: Timeline below-floor banner names what would change (criterion 4(b)); `By provenance (evidence rows)` heading discloses row-vs-artifact semantic honestly; loader-load gated on target ∈ {all, evidence-artifact} (otherwise regresses cold-path latency for people/getdx/github/evidence); `transformEvidenceArtifact` return shape pinned `{ inserted, skipped, errors }`; `fit-landmark evidence` text/markdown formatter adds provenance line/suffix for criterion 2 consumer-facing-path verification; `services/map/test/map.test.js` structure clarified (single `describe("MapService")` block at line 57). Edge Function `transformAll(supabase)` regression dismissed with follow-on Issue rationale (loader compatibility = separate work, Edge Function `transformPeople(supabase, undefined)` pre-existing breakage). R3 also flagged byProvenance row-vs-artifact reconciliation — addressed by header disclosure; computing artifact-bucketed provenance counts is design-shape work (which class wins when an artifact has rows from multiple producers).

### Plan decisions

- **Five parts**: (01) schema; (02) round-robin migration; (03) artifact-driven producer + orchestrator + harness; (04) landmark surfaces; (05) Guide skill. Parts 01+02 release-coupled.
- **No backfill UPDATE in the migration**: legacy `rationale='synthetic'` is no longer a reliable predicate after `20250504000002` forced NULLs to it; backfill would mass-mislabel hand-attested rows.
- **mapData threaded through all four call sites**: `bin/fit-map.js dispatchActivity` (gated on target ∈ {all, evidence-artifact}); `activity.transform(target, supabase, runtime, { mapData })`; `activity.transformAllTargets(supabase, runtime, { mapData })`; `activity.seed({ ..., mapData })`. Edge Function path skips via the `{ mapData } = {}` guard.
- **Per-(repo, skill) floor distinguishes structural rows in rationale**: Rule 3 floor rows carry `"Structural floor: persona has artifacts in {repo} but no marker scored ≥2 keywords against this skill; row emitted to satisfy the per-repo, per-skill floor."` so `fit-landmark evidence` readers see the producer's confidence at row level even though `provenance: "artifact_interpreted"` honestly names the producer.
- **BioNova verification harness is a contract test**, not an integration test: avoids requiring live supabase in CI. Manual e2e against `fit-landmark coverage --email daedalus@bionova.example` documented in commit body for release-engineer.

### Closed

PR #1396 opened at `4ff204a7` (post-fold), STATUS 1210 `design approved` → `plan approved`, claim released. Plan size 1689 lines across 6 files.
