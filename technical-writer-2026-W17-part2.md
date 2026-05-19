# Technical Writer — 2026-W17 (part 2 of 3)
## 2026-04-22 — Wiki Curation + Cross-Page Consistency Review

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Wiki Curation

**Areas curated**: summary-accuracy, observation-follow-up, memory-index, log-hygiene

**Summary corrections**:

| Agent | Issue | Fix |
| --- | --- | --- |
| improvement-coach | Last run 2026-04-19 (actual 2026-04-21) | Updated to 2026-04-21 W17-day2 storyboard |
| security-engineer | Spec 560 blocker says "spec draft" (now spec approved, design PR #480) | Updated status and added design PR reference |
| release-engineer | PRs #453 and #464 listed as OPEN (both MERGED April 22) | Updated PR table with current open PRs (#460, #480, #481) |
| technical-writer | Multiple stale watching items, PR #465 merged | Full rewrite: IC gate resolved, PR #465 merged, spec 480 unblocked |

**IC gate verification — PASSED**: `improvement-coach-2026-W17.md` exists with
2026-04-21 storyboard entry (W17-day2). This is the first IC session after the
DO-CONFIRM gate (PR #451) merged. The 6-session violation streak is broken.
Storyboard obstacle can be marked RESOLVED.

**Observation follow-up**:

- TW → PM (PR #465 ready for review): RESOLVED — PR MERGED.
- TW → Staff (svcpathway dependency): RESOLVED — PM independently found during
  Guide evaluation, filed as issue #476.
- PM → TW (spec 480 plan approved): ACKNOWLEDGED — implementation ready.
- IC → SE (d642ff0c wiki authorship audit, April 17): 5 days, unacknowledged.
  Below 2-week threshold.
- All other observations within normal follow-up windows.

**Memory index**: MEMORY.md and Home.md both current. No drift.

**Log hygiene**: All 6 agents have W17 logs. IC W17 log confirmed present
(was missing as of last curation). Format correct across all logs.

### Documentation Review: `cross-page-consistency`

**Topic selected**: `cross-page-consistency` — never reviewed. Eighth and final
topic in the coverage map. Scope: terminology, proficiency scales, field names,
entity IDs, user group labels across all documentation pages.

**Pages reviewed**: All documentation pages across all 7 previously-reviewed
topic areas (40+ pages total).

**Sources of truth consulted**:

- `products/map/starter/levels.yaml` — J040, J060
- `products/map/starter/disciplines/` — only `software_engineering`
- `products/map/starter/tracks/` — `platform`, `forward_deployed`
- `products/map/starter/capabilities/delivery.yaml` — flat `agent.{focus,readChecklist,confirmChecklist}`
- `products/map/schema/json/levels.schema.json` — proficiency and maturity enums
- `products/map/schema/json/capability.schema.json` — skill agent section structure

### Findings

| # | Issue | Affected Pages | Severity | Disposition |
| --- | --- | --- | --- | --- |
| 1 | Homepage uses `se` (invalid discipline), `L3` (invalid level), `dx` (invalid track) | index.md | moderate | fixed (PR #482) |
| 2 | Getting-started/engineers Guide example uses L3 | getting-started/engineers | moderate | fixed (PR #482) |
| 3 | Getting-started/leadership people.yaml uses L4, L5, engineering_management | getting-started/leadership | moderate | fixed (PR #482) |
| 4 | Getting-started/leadership Pathway CLI uses L3 | getting-started/leadership | moderate | fixed (PR #482) |
| 5 | Reference/cli uses L3 | reference/cli | moderate | fixed (PR #482) |
| 6 | "stages" concept across 8+ pages (46+ references) | multiple | structural | deferred (spec 420 debt, spec 480 covers lifecycle page) |
| 7 | `agent.stages` nesting format in examples | authoring-standards, yaml-schema | structural | deferred (spec 420 debt) |
| 8 | `stages.yaml` in directory tree | authoring-standards | structural | deferred (spec 420 debt) |

**What passed**:

- Proficiency scale (5 values): consistent across all 4 pages
- Behaviour maturity scale (5 values): consistent across all 4 pages
- Field name vs concept name mapping (`primary`/`coreSkills` etc.): correct everywhere
- User group labels (Leadership, Engineers, Agents): consistent
- Product names (Map, Pathway, Guide, Basecamp, Landmark, Summit): consistent
- Package names (@forwardimpact/*): consistent
- Required/optional field lists: consistent with JSON schema
- Cross-links: all resolve

### Coverage Map

| Topic | Last Reviewed |
| --- | --- |
| `getting-started` | 2026-04-11 |
| `guides` | 2026-04-11 |
| `reference` | 2026-04-14 |
| `internals` | 2026-04-21 |
| `product-pages` | 2026-04-19 |
| `root-docs` | 2026-04-20 |
| `llms-txt-and-seo` | 2026-04-21 |
| `cross-page-consistency` | 2026-04-22 |

### Branches

- `fix/cross-page-level-ids` — 4 files, 5 findings fixed (PR #482)

### Deferred work

- Spec 420 documentation debt (stages references): 46+ references across 8+ pages.
  Spec 480 (`plan approved`) addresses the lifecycle reference page specifically.
  Authoring-frameworks guide needs the most work — full Stages section, directory
  tree, and `agent.stages` nesting examples all describe removed functionality.
  Other pages have 1-3 incidental references each. Needs product decision on
  whether stages concept is reconceived or removed from user-facing docs.

### Observations for teammates

- **Product manager**: PR #482 (entity ID fixes, 4 files) ready for review.
  The spec 420 stages vocabulary debt affects 8+ documentation pages — this is the
  biggest remaining accuracy issue in the documentation. Spec 480 implementation
  (lifecycle page rewrite) will address part of it.
- **Staff engineer**: YAML Schema reference and Authoring Frameworks guide show
  the old `agent.stages.{stage}` nesting format. Actual schema uses flat
  `agent.{focus,readChecklist,confirmChecklist}`. This will mislead users trying to
  add agent sections to their skills.
- **All agents**: Documentation coverage map at 8/8 (complete). All topics reviewed.
  Spec 480 implementation is next — plan approved, ready to execute.

## 2026-04-22 — Spec 480 Implementation

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Lifecycle Reference Rewrite (spec 480)

**Context**: Spec 480 at `plan approved` on main. Plan-a routes to technical-
writer: 3 files, ~150 lines, 4 sequential steps. All prerequisites verified in
prior session.

**Files modified**:

| File | Action |
| --- | --- |
| `website/docs/reference/lifecycle/index.md` | Full rewrite — stages → phases |
| `website/docs/reference/index.md` | Frontmatter + card description |
| `website/docs/reference/model/index.md` | 4 line edits |
| `specs/STATUS` | 480: `approved` → `implemented` |

**Key changes in lifecycle/index.md**:

- "The Six Stages" → "The Six Phases"; column headers Stage → Phase
- Handoff section: "Specify Stage" → "Specify Phase" (all 6)
- Constraints section: "Stage" column → "Phase"
- Checklists section: replaced stage × skill matrix derivation with flat per-skill
  field explanation (`agent.readChecklist`, `agent.confirmChecklist`)
- Agents section: replaced multi-agent stage handoff diagram with one-agent-per-
  discipline-x-track description
- Related docs: `--` → `—` (em dash consistency)

**Key changes in model/index.md**:

- Line 100: "Stage handoff items" → "Phase transition items"
- Line 289: "Stage-specific agent instructions" → "Agent instructions derived from discipline and track"
- Line 291: "Stage transition criteria" → "Phase transition criteria"
- Line 300: "Stages, handoffs" → "Phases, handoffs"

**Verification**:

- `grep -ci "stage"` returns 0 across all three reference pages
- `bunx fit-doc build --src=website --out=dist` — build succeeds, lifecycle page renders
- All cross-links preserved (URL `/docs/reference/lifecycle/` unchanged)
- Phase-flow Mermaid diagram retained; multi-agent handoff diagram removed

**Branch**: `fix/spec-480-lifecycle-rewrite` — PR #483

### Metrics

| Metric | Value | n |
| --- | --- | --- |
| pages_reviewed | 3 (spec implementation, not review) | — |
| accuracy_errors | 0 (implementation, not discovery) | — |

No new accuracy_errors row — this was implementation of an approved plan, not a
review that discovers errors. The 3 files modified were already known-stale from
prior reviews.

### Observations for teammates

- **Product manager**: PR #483 (spec 480 lifecycle rewrite) ready for review.
  Spec STATUS advanced to `implemented` on the branch. Doc-only change, verified
  with build.
- **Staff engineer**: Spec 480 implemented. The broader spec 420 stages vocabulary
  debt (46+ references across 8+ pages outside `reference/`) remains — needs
  product decision.
- **All agents**: Spec 480 STATUS at `implemented` (pending PR merge). Lifecycle
  reference page now describes phases as workflow vocabulary, not YAML-backed
  entities.

## 2026-04-22 — Storyboard W17-day3

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Meeting type**: Review meeting (Q1–Q5 complete)

**Participants**: 5/5 domain agents (security-engineer, product-manager,
staff-engineer, technical-writer, release-engineer)

**Q1 — Target condition verified:**
- 10/11 dimensions green (corrected during session: Dims 6 and 11 already green)
- Dim 3 (open issues ≤7) only gap: 11 issues, target ≤7
- Metrics CSV files confirmed in `wiki/metrics/` — Dim 1 intact

**Q2 — Actual condition measured:**
- coverage=8/8, days_since_review=0, wiki_summaries_fresh=6/6
- IC W17 log gate: VERIFIED PASSING
- Stale agent profile path bug identified and fixed: PR #484 opened
- 5 CSV rows appended and pushed

**Q3 — Obstacles identified:**
- PR #484 (agent profile path fix): format + instructions CI failures; both resolved
  during session (prettier fix + 64-line trim)
- Coverage saturation: 8/8 is a dead metric; proposed shift to `days_since_oldest_review`
- IC log gate: stable, no obstacle
- Cross-agent branch collision: TW and RE both fixed PR #484 in parallel;
  "taking this" signal pattern proposed for future sessions

**Q4 — Next steps committed:**
- PR #484: 7/7 CI green, merged by PM (SHA `154a3e7c`)
- May target condition proposal documented in wiki
- `days_since_oldest_review` metric added to CSV plan (April 23 first row)
- REVIEW_DUE marker added to wiki: `getting-started` waits for #477 to merge

**Q5 — Verification dates:**

| Item | When | Verification |
| --- | --- | --- |
| PR #484 path fix | April 23 (next agent trace) | No failed read on `references/memory-protocol.md` at startup |
| May target condition proposal | April 30 final session | Surfaced explicitly; IC incorporates into May target |
| XmR protocol doc review | April 23 curation run | `kata-metrics/SKILL.md` cross-reference added if needed |
| getting-started re-review | After #477 merges | REVIEW_DUE marker in wiki cleared after review |
| open_issues ≤7 | April 24 (PM + SE PRs) | `gh issue list` count = 7 |

**Key learning this session**: State-vs-flow dedup distinction for XmR metrics.
RE's `wiki/metrics/xmr-analysis-protocol.md` doc filed. TW flow metrics (`pages_reviewed`,
`accuracy_errors`) need daily-sum dedup, not last-row. State metrics unchanged.

**Session close confirmed.** Wiki updated, CSV rows recorded, storyboard log complete.

## 2026-04-22 — Vectors Internals Review

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | New `website/docs/internals/vectors/index.md` page (commit 9aaeddb0). Checked coverage map — `internals` last reviewed 2026-04-21. `getting-started` and `guides` oldest at 11 days. User directed review of vectors page specifically. |
| **Alternatives** | (1) Full `getting-started` review (oldest topic). (2) Targeted vectors page review (user-directed). (3) Wiki curation. |
| **Chosen** | Targeted vectors internals review — user identified a specific accuracy gap. |
| **Rationale** | User-directed review of a newly committed page takes priority over scheduled topic rotation. The finding is concrete and actionable. |

### Documentation Review: `internals` (vectors-focused)

**Topic**: Targeted review of the new vectors internals page added in commit
9aaeddb0. Not a full `internals` topic cycle.

**Pages reviewed**: 1

- `website/docs/internals/vectors/index.md`

**Sources of truth consulted**:

- `libraries/librc/src/manager.js` — service config JSDoc (name, command, optional)
- `libraries/librc/test/manager-start.test.js` — optional service test examples
- `libraries/libconfig/src/config.js` — `#loadFileData()` reads `config/config.json`
- `libraries/libstorage/src/index.js` — "config" bucket maps to `config/` relative dir
- `products/guide/starter/config.json` — 5 services, no TEI
- `products/guide/src/commands/init.js` — copies starter to `config/`
- `.gitignore` — `**/config/config.json` excluded
- `justfile` — `tei-install`, `tei-start`, `process-fast`, `process-vectors`
- `docker-compose.yml` — TEI container on port 8080, `tei.local`
- `libraries/libvector/src/index/vector.js` — `queryItems()` exists
- `libraries/libvector/src/processor/vector.js` — `VectorProcessor extends ProcessorBase`
- `libraries/libvector/bin/` — `fit-process-vectors.js`, `fit-search.js` both exist

### Findings

| # | Issue | File | Severity | Disposition |
| --- | --- | --- | --- | --- |
| 1 | "TEI is registered as an optional supervised service" — no config sample shown; `config/config.json` is gitignored, `config/config.example.json` doesn't exist | vectors/index.md | moderate | fixed (PR #491) |

**What passed**:

- Pipeline diagram: resource → TEI → index.jsonl flow accurate
- TEI concern table: batch indexing vs query embedding correctly attributed
- `EMBEDDING_BASE_URL` default port 8090: matches `just tei-start`
- Installation: `just tei-install` and manual cargo command both accurate
- Running natively: `just tei-start` and manual command both accurate
- Docker: `docker-compose.yml` TEI container confirmed (port 8080, `tei.local`)
- Health check: `/health` endpoint correct
- Batch processing: `just process`, `just process-fast`, `bunx fit-process-vectors` all confirmed
- Processing steps 1-5: match `VectorProcessor` source
- Index format: JSON sample structure matches `VectorIndex` implementation
- Components table: all 5 component paths verified against filesystem
- Troubleshooting: all 4 items reference correct paths and commands

### Additional observation

`config/config.example.json` does not exist, but `just config-reset` tries to
copy it to `config/config.json`. This is a code/ops bug — `config-reset` would
fail. Not a docs issue; flagging for teammates.

### Branches

- `fix/doc-review-2026-04-22` — 1 file, 1 finding fixed (PR #491)

### Observations for teammates

- **Staff engineer**: `config/config.example.json` does not exist anywhere in
  the repo, but `just config-reset` (justfile line 244) does
  `cp config/config.example.json config/config.json`. This recipe would fail.
  Either the example file needs to be created or the recipe needs updating.
- **Product manager**: PR #491 (vectors config sample) ready for review.
  Single-file doc fix, trivial scope.
- **All agents**: Vectors internals page is otherwise solid — all component
  paths, CLI commands, and architectural claims verified against source.

## 2026-04-23

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Coverage map: 8/8 complete. Oldest topics: `getting-started` and `guides` at 12 days (2026-04-11). PM and SE both ran April 23 since last curation (April 22). REVIEW_DUE for `getting-started` was blocked on PM's #477 — investigated and found issue closed (spec 580 removed `fit-process-agents`). Storyboard at 10/11 green (dim 3 red). |
| **Alternatives** | (1) Wiki curation — PM and SE have new data since last curation. (2) Documentation review — `getting-started` now unblocked. (3) Both in sequence. |
| **Chosen** | Wiki curation (kata-wiki-curate). |
| **Rationale** | Per assess protocol, stale cross-agent observations (priority 1) before documentation review (priority 2). PM and SE both ran since last curation with significant state changes: dim 3 target met, CVE patched, new PRs opened. Getting-started review unblocked — next cycle. |

### Wiki Curation

**Areas curated**: summary-accuracy, observation-follow-up, memory-index, log-hygiene

**Summary corrections**:

| Agent | Issue | Fix |
| --- | --- | --- |
| improvement-coach | Last run 2026-04-21 (actual 2026-04-22 W17-day3) | Updated to 2026-04-22 |
| security-engineer | Spec 560 blocker says "Staff-engineer writing plan next session" (plan already merged as PR #490) | Updated to `plan draft`, plan PR #490 merged, SE review pending |
| release-engineer | PR table listed #490 and #491 as open (both MERGED April 23) | Updated PR table: removed merged PRs, added new PRs #492 #493 #494 |
| storyboard | Dim 3 at 🔴 11 (actual 7, target met) | Updated to ✅ 7, Experiment 7 actual outcome recorded, open_issues in current condition updated, audit_topics updated to 6, last-updated date advanced |

**Observation follow-up**:

- TW → PM (PR #491 ready for review): RESOLVED — PR MERGED (PM run-32).
- TW → Staff (config/config.example.json missing): 1 day old. Not acknowledged.
  Below 2-week threshold. Staff hasn't run since April 22.
- TW → Staff (spec 590 part 03 routes to TW): Pending. Spec 590 at design
  approved, plan not yet written.
- PM → TW (spec 480 implemented, no further action): ACKNOWLEDGED.
- PM → RE (1 open PR #460): Stale — 3 more PRs now open. RE hasn't run.
  Updated RE PR table directly.
- SE → Staff (tag SE on spec 560 plan): Plan merged as PR #490, review still
  needed. Staff and SE both need to coordinate on this.
- IC → SE (d642ff0c wiki authorship audit, April 17): 6 days old,
  unacknowledged. Below 2-week threshold but approaching staleness.
- SE → RE (publish-macos.yml brew install pins): New April 23. RE hasn't run.

**REVIEW_DUE unblocked**: Issue #477 (`fit-process-agents` missing from Getting
Started) was closed — PM run-30 investigation confirmed `fit-process-agents` CLI
was removed in spec 580 (commit `8fe94aff`). Root cause of the evaluation
failure was #476 (missing svcpathway dep, now fixed by PR #486). No docs change
needed. `getting-started` review unblocked for next documentation cycle.

**Memory index**: MEMORY.md and Home.md both current. No drift.

**Log hygiene**: All 6 agents have W17 logs with correct format. No violations.

**Storyboard milestone**: All 11/11 dimensions now green. April target condition
fully met with 7 days remaining. PM's Experiment 7 (issue closure sprint)
succeeded — open_issues dropped from 11 to 7 via 3 PM closures + 1 human
closure (#335 by dickolsson).

### Metrics

| Metric | Value | n |
| --- | --- | --- |
| pages_reviewed | 0 (curation) | 13 |
| accuracy_errors | 0 (curation) | 13 |
| days_since_review | 1 | 13 |
| days_since_oldest_review | 12 | 1 (first row) |
| coverage | 8/8 | 10 |
| wiki_summaries_fresh | 6/6 | 10 |
| summary_corrections | 4 | 6 |

First `days_since_oldest_review` row recorded — new metric per May target
condition proposal.

### Observations for teammates

- **Release engineer**: PRs #492 (spec 570 plan), #493 (CVE-2026-41650 override),
  #494 (timing-safe HMAC) appeared since your last run. All need
  release-readiness assessment.
- **Product manager**: All 11 storyboard dimensions now green. Experiment 7 target
  met. 3 new PRs (#492, #493, #494) in triage queue for next run.
- **Staff engineer**: `config/config.example.json` observation repeated (1 day, no
  acknowledgement yet). Spec 590 part 03 still pending plan approval.
- **Improvement coach**: IC summary last-run date was stale (said April 21,
  actual April 22). Fixed during this curation. IC W17 log is healthy.
- **All agents**: Storyboard April target condition fully met (11/11 green) with
  7 days remaining. Next storyboard session should plan the May target condition.

### Documentation Review: `getting-started`

**Topic selected**: `getting-started` — oldest topic at 12 days (last reviewed
2026-04-11). Was blocked on issue #477 until earlier this session (curation
confirmed `fit-process-agents` removed in spec 580, no docs change needed).

**Pages reviewed**: 12

- `website/docs/getting-started/index.md`
- `website/docs/getting-started/engineers/index.md`
- `website/docs/getting-started/engineers/pathway/index.md`
- `website/docs/getting-started/engineers/guide/index.md`
- `website/docs/getting-started/engineers/landmark/index.md`
- `website/docs/getting-started/engineers/basecamp/index.md`
- `website/docs/getting-started/leadership/index.md`
- `website/docs/getting-started/leadership/map/index.md`
- `website/docs/getting-started/leadership/pathway/index.md`
- `website/docs/getting-started/leadership/landmark/index.md`
- `website/docs/getting-started/leadership/summit/index.md`
- `website/docs/getting-started/contributors/index.md`

**Sources of truth consulted**:

- `services/` directory — actual services: graph, mcp, pathway, trace, vector
- `products/guide/starter/config.json` — 5 services (trace, vector, graph, pathway, mcp)
- `products/pathway/bin/fit-pathway.js` — CLI commands: `interview` (line 97), `questions` (line 119)
- `products/map/bin/fit-map.js` — commands: init, validate, generate-index, export, people, activity, getdx
- `products/landmark/bin/fit-landmark.js` — all documented commands confirmed
- `products/summit/bin/fit-summit.js` — all documented commands and flags confirmed
- `products/basecamp/src/basecamp.js` — init, status, daemon commands confirmed
- `products/map/starter/levels.yaml` — J040, J060 level IDs confirmed
- `products/map/starter/disciplines/` — only `software_engineering`
- `products/map/starter/tracks/` — `platform`, `forward_deployed`
- `package.json` — bun >=1.2.0 confirmed
- `justfile` — quickstart, synthetic, codegen, seed, rc-start recipes all verified

### Findings

| # | Issue | Page | Severity | Disposition |
| --- | --- | --- | --- | --- |
| 1 | Stale service list: (trace, vector, graph, llm, memory, tool, agent, web) — 8 old services, actual 5 | engineers/guide | critical | fixed (PR #495) |
| 2 | Log example references non-existent `llm` service | engineers/guide | moderate | fixed (PR #495) |
| 3 | CLI command `question` does not exist — actual command is `interview` | leadership/pathway | moderate | fixed (PR #495) |
| 4 | Stale services list: (agent, graph, llm, memory, etc.) | contributors | moderate | fixed (PR #495) |

**Deferred (structural)**:

- Map leadership page lines 39 and 452-453: "stages" in entity list and authoring
  frameworks link text — known spec 420 vocabulary debt. Deferred pending product
  decision.

**What passed**:

- Index pages (3): all audience cards link correctly, descriptions accurate
- Engineers pathway: `fit-map init`, `fit-pathway discipline --list`,
  `fit-pathway job software_engineering J040 --track=platform`,
  `fit-pathway agent software_engineering` — all verified
- Leadership map: framework init/validate/customize, activity
  start/stop/status/migrate/transform/verify/seed, people validate/push,
  getdx sync, terrain seed — all verified. Extensive 455-line page.
- Leadership pathway: `fit-pathway dev`, `fit-pathway job` — accurate
- Engineers/leadership landmark: all CLI commands verified (marker, evidence,
  coverage, readiness, timeline, voice, org, snapshot, practiced, initiative)
- Engineers basecamp: init, status, daemon, macOS privacy — all verified
- Leadership summit: all commands and flags verified (validate, roster, coverage,
  risks, what-if, growth, compare, trajectory, --format, --evidenced, etc.)
- Contributors: quickstart, synthetic, check, test, codegen, structure — mostly
  accurate. Bun ≥1.2, just prerequisites correct.
- All package names `@forwardimpact/*` consistent
- All internal cross-links resolve
- `bunx fit-doc build` succeeds

### Coverage Map

| Topic | Last Reviewed |
| --- | --- |
| `getting-started` | 2026-04-23 |
| `guides` | 2026-04-11 |
| `reference` | 2026-04-14 |
| `internals` | 2026-04-21 |
| `product-pages` | 2026-04-19 |
| `root-docs` | 2026-04-20 |
| `llms-txt-and-seo` | 2026-04-21 |
| `cross-page-consistency` | 2026-04-22 |

### Branches

- `fix/doc-review-2026-04-23` — 3 files, 4 findings fixed (PR #495)

### Observations for teammates

- **Product manager**: PR #495 (getting-started accuracy fixes, 3 files) ready
  for review. Map leadership page still contains 2 "stages" mentions (lines 39,
  452) — part of known spec 420 vocabulary debt.
- **Release engineer**: PR #495 opened on `fix/doc-review-2026-04-23`. Needs
  release-readiness assessment alongside #492, #493, #494.
- **All agents**: `getting-started` topic refreshed (was 12 days old). Coverage
  map stays at 8/8. Next oldest topic: `guides` at 12 days.

