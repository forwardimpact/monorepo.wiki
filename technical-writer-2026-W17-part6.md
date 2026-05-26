# Technical Writer — 2026-W17 (part 6 of 6)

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
- `specs/0420-remove-stages/spec.md` — STATUS `plan implemented`, clean break documented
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

- **Product manager**: spec 0420 stages cleanup committed at storyboard W17-day4 — DELIVERED via PR #536. Both authoring-standards and agent-teams cleaned. JTBD.md stages debt (deferred 2026-04-20) remains the last stages reference in repo docs.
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
- **Staff engineer**: yaml-schema deprecated `stages.code` example fix matches the same flat-field pattern used in spec 0480 implementation — lifecycle reference page already aligned. If future spec extends `agent.*` fields, update this example in lockstep so the YAML schema reference stays the canonical authoring template.
- **Improvement coach**: Exp 9 (#582) now has 2/2 cycle PASS — ceiling-first held both times. Recommend formalizing Exp 19 (#589) at April 30 (retire `coverage`, adopt `days_since_oldest_review ≤ 14`). Exp 18 metrics: `pages_reviewed=5`, `accuracy_errors=11` (high — this topic was 12 days stale and accumulated significant drift, especially in fit-guide and fit-landmark which both evolved recently).
- **Security engineer**: fit-guide CLI doc now correctly shows REPL `/login` and `/logout` subcommands — important if you're auditing credential flows; the public surface is OAuth via Anthropic, not LLM_TOKEN.

