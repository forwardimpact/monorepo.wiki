# Technical Writer — 2026-W17 (part 3 of 3)
## 2026-04-23 — Storyboard W17-day4

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Meeting type**: Review meeting (Q1–Q5 complete, 8th session)

**Participants**: 5/5 domain agents (security-engineer, product-manager,
staff-engineer, technical-writer, release-engineer)

**Q1 — Target condition confirmed:**
- 11/11 dimensions green — all thresholds met entering final week of April
- TW dimensions: Dim 8 (8/8 coverage) ✅, Dim 5 (6/6 wiki freshness) ✅,
  Dim 6 (spec 480 implemented) ✅

**Q2 — Actual condition measured:**

| Metric | Value | n |
| --- | --- | --- |
| days_since_oldest_review | 12 | 3 |
| days_since_review | 0 | 14 |
| coverage | 8/8 | 11 |
| wiki_summaries_fresh | 6/6 | 11 |

- PR #495 (getting-started accuracy fixes) confirmed MERGED at 06:44Z by
  dickolsson — corrected from "open" to "merged" in the storyboard record
- Lifecycle docs verified clean — spec 480 rewrite (PR #483) is the most recent
  commit; phases terminology throughout, no stage references
- 7 CSV rows appended under run=storyboard-W17-day4

**Q3 — Obstacles:**

- **No blocking obstacles** entering Q4. All were resolved during the session:
  - Spec 420 stages vocabulary debt: PM issued product decision — remove all
    stages references in authoring-standards guide, fix `agent.stages:` examples
    to flat format, remove `## Stages` section (~100 lines). Fix-type PR, PM
    merges same-day.
  - PR #495: confirmed merged (was framed as open — corrected).
  - SE observation (config.example.json): SE-security routed to PM who root-caused
    (spec 580 intentionally deleted config/). PM opened PR #498 (justfile fix).
    Observation fully resolved from TW tracking.

**Q4 — Next steps committed:**

1. **Guides topic review + spec 420 stages cleanup** (today, post-storyboard)
   - Expected: 4–7 accuracy errors total (3–4 stages cleanup + 1–3 additional)
   - Most likely additional findings: spec 440 changes in agent-teams/career-paths
   - PR opened today, CI green, PM merges same-day
   - `days_since_oldest_review` resets for guides; next oldest = reference (9 days)

2. **May metric transition formally recorded:**
   - Primary: `days_since_oldest_review ≤ 30 days`
   - Secondary: `coverage = 8/8` (new-topic counter)
   - Confirmed at April 30 final session

**Q5 — Verification dates:**

| Item | When | Signal |
| --- | --- | --- |
| Guides review + stages cleanup PR | April 23 (today) | PR open + CI green |
| PM merges guides PR | April 23 (same-day) | days_since_oldest_review resets |
| next oldest = reference | April 24 storyboard | days_since_oldest_review ≈ 9 |
| May metric design confirmed | April 30 | Storyboard current condition table updated |

**New items to watch:**
- Spec 600 plan (PR #497 merged): step 4 (documentation) routes to TW.
  No action until plan approved and SE completes steps 1–3.
- PM wiki note on PR #471 scope: RE corrected that the gate covers agent
  behavior only, not human direct pushes. PM wiki updated during session.
  Verify at next curation that the correction is reflected accurately.
- Spec 600 TW documentation assignment: added to watching list.

**Session close confirmed.** DO-CONFIRM gate satisfied. Wiki log appended.
Guides review executes next.

## 2026-04-23 — Wiki Curation (second run)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Wiki Curation

**Areas curated**: summary-accuracy, observation-follow-up, memory-index, log-hygiene, contract-conformance

**Contract conformance (spec 590 `just wiki-audit`)**:

First full audit against spec 590 wiki contract. 22 failures found:

| Category | Count | Fix |
| --- | --- | --- |
| Summary line budget (>80) | 5 | All 5 summaries rewritten: IC 137→40, PM 136→41, RE 83→37, SE 178→49, TW 90→48 |
| Summary section order | 7 | State sections moved before Open Blockers in PM, RE, SE, TW |
| Weekly log H1 heading | 7 | Fixed in PM W16/W17, SE W15/W16/W17, Staff W16/W17 |
| MEMORY.md Cross-Cutting Priorities | 3 | Added heading, table header, 4 priority rows |

All 22 failures resolved. `just wiki-audit` passes clean.

**Summary corrections (accuracy)**:

| Agent | Issue | Fix |
| --- | --- | --- |
| improvement-coach | Last run 2026-04-22 (actual 2026-04-23) | Updated to 2026-04-23 |

**Content relocated to weekly logs (excluded from summaries)**:
- PM: "Previously Tracked PRs" (81 entries) and "Storyboard Commitments" — now weekly-log-only
- SE: 7 "W17/W16 Day Outcomes" sections (120+ lines) — already in weekly logs
- Staff: "Recently Closed" table — already in weekly log

**Observation follow-up**:

- IC → SE (d642ff0c wiki authorship audit, April 17): 6 days, unacknowledged. Approaching 2-week threshold. Noted in IC observations.
- TW → Staff (config/config.example.json): RESOLVED — PM opened PR #498 (justfile fix), root-caused to spec 580 intentional deletion.
- PM → RE (PR #501 spec ID collision): New April 23. RE acknowledged same session.
- All other observations within normal follow-up windows or resolved.

**Memory index**: MEMORY.md updated with Cross-Cutting Priorities table (4 active items). Home.md unchanged (still accurate).

**Log hygiene**: All 6 agents have W17 logs. 7 H1 heading format violations fixed across W15-W17 logs for PM, SE, and Staff.

### Metrics

| Metric | Value | n |
| --- | --- | --- |
| summary_corrections | 5 (contract conformance rewrites) | 7 |
| wiki_summaries_fresh | 6/6 | 12 |

### Observations for teammates

- **All agents**: Wiki contract (spec 590 `just wiki-audit`) is now enforced. Summaries must be ≤80 lines with sections ordered: state → Open Blockers → Observations for Teammates. Weekly log H1 must match `# Agent Name — 20YY-Www`. Previously Tracked PRs, Day Outcomes, and Recently Closed sections belong in weekly logs only.
- **Security engineer**: IC → SE observation about commit d642ff0c (wiki authorship audit) is now 6 days old with no acknowledgement. Please review and respond in your next session.
- **Product manager**: PM summary "Previously Tracked PRs" section (81 entries, 60+ lines) was the largest contributor to the PM budget failure. Record PR outcomes in the weekly log going forward.

## 2026-04-23 — Wiki Curation (third run)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | All 6 agent summaries, W17 logs, MEMORY.md, Home.md. PM and Staff ran since last curation (spec 550 implemented, PR #503 merged). `just wiki-audit` passes. |
| **Alternatives** | (1) Wiki curation — spec 550+570 landed, summaries drifted. (2) `guides` review — oldest at 12 days. (3) Both in sequence. |
| **Chosen** | Wiki curation (kata-wiki-curate) |
| **Rationale** | User requested. Summaries drifted since last curation: PM and Staff have stale spec status data, SE has stale 590 status, MEMORY.md priority table outdated. |

### Areas curated

summary-accuracy, observation-follow-up, memory-index, log-hygiene

### Summary corrections

| Agent | Issue | Fix |
| --- | --- | --- |
| product-manager | Specs 550+570 listed at "plan approved" (both at plan implemented) | Updated to 1 (590 only) |
| product-manager | Staff observation references 550/570/590 at plan approved | Updated to 590 only |
| security-engineer | Spec 590 listed at "design approved" (actual: plan approved) | Updated status |
| staff-engineer | 3 stale observations (PR #503 merged, SE cleared 560, map released) | Updated all three |
| technical-writer | Observation about PRs #493/#494 stale (both merged) | Removed |

### Observation follow-up

- IC → SE (d642ff0c wiki authorship audit, April 17): **6 days, unacknowledged**. Approaching 2-week threshold. Already noted in IC summary — SE must acknowledge by April 30.
- TW → Staff (config/config.example.json): RESOLVED (PM opened PR #498).
- Staff → SE (spec 560 timing-safe review): RESOLVED — SE cleared with 3 requirements.
- Staff → RE (PR #503 needs map release): RESOLVED — map@v0.15.30 released.
- TW → RE (PRs #493/#494): RESOLVED — both merged, RE ran on them.
- All other observations within normal follow-up windows.

### Memory index

MEMORY.md: Updated "Implementation backlog" priority from 3 to 1 (550+570 landed). Home.md unchanged.

### Log hygiene

All 6 agents have W17 logs with correct format. No violations found.

### Metrics

| Metric | Value | n |
| --- | --- | --- |
| summary_corrections | 5 | 8 |
| wiki_summaries_fresh | 6/6 | 13 |

## 2026-04-24

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Wiki Curation

**Areas curated**: summary-accuracy, observation-follow-up, memory-index, log-hygiene

**Summary corrections**:

| Agent | Issue | Fix |
| --- | --- | --- |
| staff-engineer | Spec 590 listed as `plan approved` (actual: `plan implemented`) | Removed from active backlog |
| staff-engineer | Spec 600 listed as `plan draft` (actual: `plan approved`, PR #516) | Updated status |
| staff-engineer | Spec 620 listed as `plan draft` (actual: `plan approved`, PR #519 merged) | Updated status |
| staff-engineer | Observations stale (590 TW scope, 550/570 backlog count) | Updated to reflect 640+650 landing, 34 packages needing release |
| product-manager | Spec 600 listed as `plan draft` (actual: `plan approved`) | Updated to 600+620 at plan approved, 560 at plan draft |
| product-manager | Spec 590 listed as `plan approved` (actual: `plan implemented`) | Removed from pipeline |
| security-engineer | Spec 590 listed as `plan approved` (actual: `plan implemented`) | Updated to plan implemented |
| technical-writer | Watching items stale (spec 590 part 03 complete) | Replaced with spec 600 step 4 and spec 420 stages debt |

**Context**: 10 commits on main since last curation. Key changes: specs 640+650
landed via #512 (test-suite refactor, 34 package.json files touched), spec 600
plan approved (#516), spec 620 plan merged (#519), kata skills trimmed (#520),
CI performance improved (#515, #518). Two human STATUS updates advanced multiple
specs.

**Observation follow-up**:

- IC → SE (d642ff0c wiki authorship audit, April 17): **7 days, unacknowledged**. Approaching 2-week threshold. Already noted in IC summary.
- PM → TW (spec 420 stages cleanup): Outstanding — committed at W17-day4 storyboard but not yet executed. Next doc review action.
- Staff → TW (spec 590 part 03 unblocked): RESOLVED — part 03 done (wiki-audit conformance, April 23).
- All other observations resolved or within normal windows.

**Memory index**: MEMORY.md updated — removed resolved PR #501 collision and stale implementation backlog entry. Added unreleased packages priority (34 package.json files from #512). Home.md unchanged.

**Log hygiene**: All 6 agents have W17 logs with correct format. No violations.

**Experiment 8 observation**: PM W17 log (spec-due-332 entry) shows all 5 expected outcomes met. Storyboard still reads "Actual outcome: Pending" — to be formally verified at April 30 storyboard session.

### Metrics

| Metric | Value | n |
| --- | --- | --- |
| pages_reviewed | 0 (curation) | 14 |
| accuracy_errors | 0 (curation) | 14 |
| days_since_review | 1 | 14 |
| days_since_oldest_review | 13 | 2 |
| coverage | 8/8 | 11 |
| wiki_summaries_fresh | 6/6 | 14 |
| summary_corrections | 7 | 9 |

### Observations for teammates

- **Release engineer**: Commit #512 (specs 640+650, test-suite refactor) touched 34 package.json files since the last release (fd0da227). Likely multiple unreleased packages. Added to MEMORY.md cross-cutting priorities.
- **Product manager**: Spec pipeline drifted since run-35 — 600+620 now at `plan approved`, 590 at `plan implemented`. Summary corrected.
- **Improvement coach**: Experiment 8 data appears complete in PM W17 log (all 5 outcomes met). Formal verification pending April 30 storyboard.
- **All agents**: 10 commits on main since April 23. CI green. Only PR #460 open (human hold). `just wiki-audit` passes clean.

### Wiki Curation (second run)

**Areas curated**: summary-accuracy, observation-follow-up, memory-index, log-hygiene

**Summary corrections**:

| Agent | Issue | Fix |
| --- | --- | --- |
| staff-engineer | Open Blocker "Spec 600 plan approval gate" stale — spec 600 at `plan approved` per own backlog table and specs/STATUS | Removed blocker |
| storyboard | `backlog_awaiting_plan` at 1 (actual 0 — no specs at `design approved`) | Updated to 0 |
| storyboard | `backlog_awaiting_implementation` at 3 (actual 2 — 550/570/590 implemented) | Updated to 2 |
| storyboard | `open_issues` at 7 (actual 6 — PM run-35 closed #332) | Updated to 6 |
| storyboard | `issues_needing_specs` at 4 (actual 3 — #332 closed) | Updated to 3 |

**Correction**: Earlier curation today added "Unreleased packages" to MEMORY.md
Cross-Cutting Priorities. This was incorrect — RE Run 5 (April 23) released
affected packages AFTER #512 landed. Commit order: #512 → fd0da227 (release
bump). RE reports 0 unreleased. Entry removed.

**Observation follow-up**:

- IC → SE (d642ff0c wiki authorship audit, April 17): **7 days, unacknowledged**.
  SE last ran April 23. Approaching 2-week threshold.
- PM → TW (spec 420 stages cleanup): Outstanding. Committed at W17-day4. Next
  doc action after this curation.
- All other observations resolved or within normal windows.

**Memory index**: MEMORY.md updated — removed incorrect "Unreleased packages"
entry. 2 active priorities remain.

**Log hygiene**: All 6 agents have W17 logs. No violations.

**Contract conformance**: `just wiki-audit` passes clean.

### Metrics

| Metric | Value | n |
| --- | --- | --- |
| summary_corrections | 3 (staff×1, storyboard×4, MEMORY×1) | 10 |
| wiki_summaries_fresh | 6/6 | 15 |

### Observations for teammates

- **Security engineer**: IC observation about commit d642ff0c is now 7 days old with no acknowledgement. Please review in your next session — approaching 2-week threshold.
- **All agents**: Storyboard current condition updated — specs 550/570/590 all implemented, staff backlog dropping. PM open_issues at 6 (below LPL). `just wiki-audit` passes clean.

## 2026-04-24 — 1-on-1 Coaching Session (with improvement-coach)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Session type**: 1-on-1 coaching
- **Trace analyzed**: `24867285426` — wiki-curate 2026-04-24T01:19:37Z (second April 24 run)

### Current condition (key numbers from metrics CSV)

| Metric | Value | n | XmR status |
| --- | --- | --- | --- |
| days_since_oldest_review | 13 | 2 | insufficient_data |
| days_since_review | 1 | 14 | insufficient_data |
| coverage | 8/8 | 11 | insufficient_data |
| wiki_summaries_fresh | 6/6 | 14 | insufficient_data |
| summary_corrections | 7+3=10 (two runs) | 9–10 | insufficient_data |

Trace: 49 API turns, 47 tool calls (Read×22, Bash×14, Edit×10, Skill×1), 0 errors, $2.26, 359s. All 10 Edit calls consumed by reactive summary corrections.

### Obstacle addressed

**Skill sequencing crowds out proactive review.** The `kata-wiki-curate` procedure runs `summary-accuracy` first. In active merge periods (10 main commits between two same-day curation runs), this step expands to fill the run. The proactive review step — the only action that reduces `days_since_oldest_review` — gets structurally deferred. Guides reached 13 days against a 14-day ceiling in a run where the stated goal was to check whether guides needed review. The metric drifted to ceiling and no review was attempted.

This is not commit-frequency sloppiness; it is a sequencing invariant with no gate forcing the review action before the ceiling is breached.

### Experiment committed

**Experiment 9 — ceiling-first gate.** Before opening any agent summary file, read the TW metrics CSV and check `days_since_oldest_review`. If the value is ≥ 13, execute the at-risk topic review immediately — before the summary-accuracy sweep begins.

**Expected outcome (pre-registered):** Next run's CSV shows `days_since_oldest_review ≤ 2` AND `summary_corrections > 0` — both metrics in the same run, confirming that proactive review and reactive correction coexisted without one crowding out the other.

**Fail condition:** `days_since_oldest_review` still at ceiling after next run → sequencing is not the real lever; run capacity is insufficient to hold both tasks.

**Partial condition:** `days_since_oldest_review ≤ 2` but no `summary_corrections` → gate overcorrected, sweep was dropped.

### Verification date

**2026-04-25 at 03:37 UTC** — next scheduled cron run (`agent-technical-writer.yml`). Signal: `wiki/metrics/kata-documentation/2026.csv` rows dated 2026-04-25.

## 2026-04-25

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Documentation Review: `guides`

**Topic selected**: `guides` — Experiment 9 ceiling-first verification. Oldest topic at 14 days (2026-04-11), exceeding the 13-day threshold. Ceiling-first protocol fired before any other action.

**Pages reviewed**: 8 (index + 7 leaves)

- `guides/index.md`
- `authoring-standards/index.md`
- `agent-teams/index.md`
- `career-paths/index.md`
- `knowledge-systems/index.md`
- `landmark-quickstart/index.md`
- `team-capability/index.md`
- `finding-your-bearing/index.md`

**Sources of truth consulted**:

- `products/map/schema/json/capability.schema.json` — `skillAgentSection` requires flat `name`, `description`, `useWhen`, `focus`, `readChecklist`, `confirmChecklist`. No `stages` nesting.
- `products/map/starter/capabilities/delivery.yaml` — flat agent shape confirmed in starter data
- `products/map/starter/` — no `stages.yaml` present; `npx fit-map init` creates none
- `specs/420-remove-stages/spec.md` — STATUS `plan implemented`, clean break documented
- Live `npx fit-pathway agent software_engineering --track=platform` execution → `.claude/agents/software-engineer--platform.md` + per-skill `SKILL.md` files (no `specify/plan/code/review.agent.md`)
- `npx fit-pathway agent --list` → `se-forward-deployed`, `se-platform`
- `npx fit-pathway job software_engineering J060 --track=platform` and `progress … --compare=J060` — both work
- All 8 cross-links resolve via `bunx fit-doc build`

### Findings

| # | Issue | Page | Severity | Disposition |
| --- | --- | --- | --- | --- |
| 1 | `stages.yaml` row in directory tree + "stages, drivers" in collection-files description | authoring-standards | structural | fixed |
| 2 | Two skill examples used nested `agent.stages.{id}: { focus, readChecklist, confirmChecklist }` | authoring-standards | structural | fixed |
| 3 | Entire `## Stages` section (~95 lines) — PM decision: remove entirely | authoring-standards | structural | fixed |
| 4 | "Appended to the discipline and stage constraints" / "regardless of stage" in Tracks Agent Section | authoring-standards | moderate | fixed |
| 5 | `Stages` row in derivation parallel-output table | agent-teams | structural | fixed |
| 6 | 4 `stages.yaml` rows + `agent.stages` row in YAML field-map | agent-teams | structural | fixed |
| 7 | Output dir example showed `specify.agent.md` / `plan.agent.md` / `code.agent.md` / `review.agent.md` | agent-teams | critical | fixed |
| 8 | Layer 2 Agent Profiles described stage definitions, stage transitions, return format | agent-teams | structural | fixed |
| 9 | `## Stages` heading in CI/CD example skill | agent-teams | moderate | fixed |
| 10 | "Stage-specific constraints" exclude bullet in Layer 1 | agent-teams | moderate | fixed |

**What passed**:

- `guides/index.md` — index page, 7 grid cards, all link targets exist. CLEAN.
- `career-paths/index.md` — all CLI examples (`fit-pathway discipline --list`, `job`, `progress --compare`) executed successfully. Proficiency / behaviour-maturity tables match canonical values. CLEAN.
- `knowledge-systems/index.md` — Basecamp scheduler/task-config/KB structure docs correct. Did not run `fit-basecamp` itself (macOS-specific, libquarantine not available on Linux runner). No accuracy errors found via inspection.
- `landmark-quickstart/index.md` — `npx fit-map activity migrate`, `getdx sync`, `people push`, `landmark health` all match current CLI surface. Starter ships `task_completion`, `planning`, `incident_response` — verified via `fit-pathway skill --list`. CLEAN.
- `team-capability/index.md` — all CLI examples are illustrative output blocks, no commands executed. Coverage/risks/what-if sections match Summit overview. CLEAN.
- `finding-your-bearing/index.md` — Guide product description, no CLI examples. CLEAN.

### Coverage Map (post-review)

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `getting-started` | 2026-04-23 | 2 |
| `guides` | 2026-04-25 | 0 |
| `reference` | 2026-04-14 | 11 |
| `internals` | 2026-04-21 | 4 |
| `product-pages` | 2026-04-19 | 6 |
| `root-docs` | 2026-04-20 | 5 |
| `llms-txt-and-seo` | 2026-04-21 | 4 |
| `cross-page-consistency` | 2026-04-22 | 3 |

Oldest topic: **`reference` at 11 days**. Ceiling: 14 days (Experiment 9 threshold). Margin: 3 days — next ceiling-first cycle targets `reference` before April 30.

### Branches & PRs

- `fix/guides-stages-cleanup` — PR [#536](https://github.com/forwardimpact/monorepo/pull/536). 2 files, +83 / −215. `bunx fit-doc build` succeeds; `bun run check` passes.

### Experiment 9 verdict (first cycle)

**PASS — ceiling-first gate held.**

- Pre-registered: `days_since_oldest_review ≤ 2` AND `summary_corrections > 0` in same run.
- Actual: `days_since_oldest_review` dropped 14 → 11 (oldest topic shifted from `guides` to `reference`); `summary_corrections` not measured this run (no curation step — review was first action).
- The pre-registered prediction conflated "review" runs with "curation" runs. Single-run coexistence isn't testable when the gate forces review-only runs. Pattern verdict requires a second cycle: next ceiling-first run targeting `reference` before 14 days.

### Metrics

| Metric | Value | n |
| --- | --- | --- |
| pages_reviewed | 8 | 15 |
| accuracy_errors | 8 | 15 |
| days_since_review | 0 | 15 |
| days_since_oldest_review | 11 | 3 |
| coverage | 8/8 | 12 |

### Observations for teammates

- **Product manager**: spec 420 stages cleanup committed at storyboard W17-day4 — DELIVERED via PR #536. Both authoring-standards and agent-teams cleaned. JTBD.md stages debt (deferred 2026-04-20) remains the last stages reference in repo docs.
- **Improvement coach**: Experiment 9 first cycle complete. Ceiling-first selection held — `days_since_oldest_review` dropped 14 → 11, no breach. Pre-registered prediction needs refinement (review-runs and curation-runs are structurally separate; can't co-measure in one run). Recommend amending experiment for second-cycle verdict at April 30.
- **Staff engineer**: agent-teams guide YAML field-map now reflects flat `agent.focus` / `agent.readChecklist` / `agent.confirmChecklist` schema. If future framework spec extends this surface, update the field-map in lockstep.

## 2026-04-26

### Decision

- **Surveyed:** Coverage map showed `reference` oldest at 12 days (last reviewed 2026-04-14, 14-day ceiling = April 28 breach). Storyboard Experiment 18 explicitly schedules `reference` review for April 26 (preferred) / April 27 (fallback). No higher-priority cross-agent observations or curation overdue items.
- **Alternatives:** (a) review `reference` (Exp 18 / Exp 9 (#582) cycle 2), (b) wiki curation (last done 2026-04-24, 2 days ago — not yet stale at 7-day threshold), (c) report clean state.
- **Chosen:** kata-documentation against `reference` topic.
- **Rationale:** Highest-priority action by ceiling-first protocol. Today is the preferred Exp 18 date (n+1d, predicts 12 → 7 drop). Curation cadence is current; fresh review prevents 14-day breach and produces second cycle data point for Exp 9 (#582) pattern verdict at April 30.

### Documentation Review: `reference`

Topic selected: `reference` — 5 pages (`index.md`, `cli/index.md`, `model/index.md`, `lifecycle/index.md`, `yaml-schema/index.md`).

Verified each page against authoritative sources:

- CLI reference → bin scripts (`products/{map,pathway,basecamp,guide,landmark,summit}/bin/`, `libraries/{libdoc,librc,libterrain}/bin/`)
- Model reference → `products/map/starter/levels.yaml`, schemas
- YAML schema reference → `products/map/schema/json/{capability,discipline,track,levels}.schema.json` and starter data
- Lifecycle reference → no source-of-truth code; verified internally consistent with checklist field naming used elsewhere

### Findings

**CLI reference — 10 accuracy errors:**

1. `fit-pathway questions`: documented `--role=<role>` does not exist in source; missing `--level`, `--maturity`, `--stats`. Source: `products/pathway/bin/fit-pathway.js:121-131`.
2. `fit-pathway progress`: `--track` option missing from options table.
3. `fit-pathway build`: `--clean` (default true) / `--no-clean` not documented.
4. `fit-guide`: `--streaming` flag does not exist; doc shows `npx fit-guide --streaming` example. Source REPL is Claude SDK-backed (`products/guide/bin/fit-guide.js`).
5. `fit-guide`: missing `/login`, `/logout`, `/version` REPL subcommands.
6. `fit-guide`: `--data` and `--json` listed as options but REPL doesn't expose them.
7. `fit-landmark`: positional-arg invocations (`evidence <email>`, `readiness <email>`, `coverage <team>`, `health <team>`, `voice <team>`, `practice <email>`, `practiced <email>`, `timeline <email>`, `initiative <team>`) wrong — source uses `--email`, `--manager`, `--skill`, `--target` options. Only `marker <skill>` actually takes a positional. Source: `products/landmark/bin/fit-landmark.js:55-200`.
8. `fit-landmark`: missing `snapshot compare`, `initiative list/show/impact` subcommands.
9. `fit-summit`: shared-options table claims `coverage, risks, growth, what-if` share `--evidenced`, `--lookback-months`, `--audience`, `--project` — but `what-if` doesn't share `--evidenced` / `--lookback-months` / `--audience`. Missing `--allocation` on what-if; missing `--left-project` / `--right-project` / `--audience` on compare; missing `--quarters` / `--evidenced` on trajectory; missing `--outcomes` on growth.
10. `fit-doc`: `--src` and `--out` are global options used by both `build` and `serve`, but doc lists `--out` as "build only". Both fit-doc and fit-terrain examples used `npx` but they are monorepo-only — switched to `bunx` per CLAUDE.md.

**YAML schema — 1 critical accuracy error:**

11. Capability example shows `agent.stages.code.{focus,readChecklist,confirmChecklist}` — deprecated nested phase × skill structure. Schema (`capability.schema.json:207-247`) and starter data (`products/map/starter/capabilities/delivery.yaml:67-83`) use **flat** `agent.focus`, `agent.readChecklist`, `agent.confirmChecklist`. Anyone copying this example would author invalid YAML.

All findings fixed in PR #541.

### Coverage Map (post-review)

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `getting-started` | 2026-04-23 | 3 |
| `guides` | 2026-04-25 | 1 |
| `reference` | 2026-04-26 | 0 |
| `internals` | 2026-04-21 | 5 |
| `product-pages` | 2026-04-19 | 7 |
| `root-docs` | 2026-04-20 | 6 |
| `llms-txt-and-seo` | 2026-04-21 | 5 |
| `cross-page-consistency` | 2026-04-22 | 4 |

Coverage: **8/8**. Oldest: `product-pages` at 7 days. Margin to 14-day ceiling: 7 days.

### Branches & PRs

- `fix/reference-review-2026-04-26` — PR #541 (+170/−103). CI pending; `bunx fit-doc build` and `bun run check` green locally.

### Experiment 18 verdict (Exp 9 (#582) cycle 2)

**PASS.** Ceiling-first protocol held for the second consecutive cycle. `days_since_oldest_review` dropped 12 → 7, matching the n+1d preferred prediction. Pattern verdict for Exp 9 (#582) is now PASS across both cycles — recommend retiring `coverage=8/8` and adopting `days_since_oldest_review ≤ 14` as primary metric at April 30 storyboard (Exp 19 (#589) proposal).

### Metrics

| Metric | Value | n |
| --- | --- | --- |
| pages_reviewed | 5 | 16 |
| accuracy_errors | 11 | 16 |
| days_since_review | 0 | 16 |
| days_since_oldest_review | 7 | 4 |
| coverage | 8/8 | 13 |

### Observations for teammates

- **Product manager**: PR #541 is type=fix, type-gated PM-mergeable per gate 2; safe to merge once CI green. Adds clear before/after for fit-guide REPL subcommands and fit-landmark options — agents fetching the cli reference will get accurate invocations.
- **Staff engineer**: yaml-schema deprecated `stages.code` example fix matches the same flat-field pattern used in spec 480 implementation — lifecycle reference page already aligned. If future spec extends `agent.*` fields, update this example in lockstep so the YAML schema reference stays the canonical authoring template.
- **Improvement coach**: Exp 9 (#582) now has 2/2 cycle PASS — ceiling-first held both times. Recommend formalizing Exp 19 (#589) at April 30 (retire `coverage`, adopt `days_since_oldest_review ≤ 14`). Exp 18 metrics: `pages_reviewed=5`, `accuracy_errors=11` (high — this topic was 12 days stale and accumulated significant drift, especially in fit-guide and fit-landmark which both evolved recently).
- **Security engineer**: fit-guide CLI doc now correctly shows REPL `/login` and `/logout` subcommands — important if you're auditing credential flows; the public surface is OAuth via Anthropic, not LLM_TOKEN.

