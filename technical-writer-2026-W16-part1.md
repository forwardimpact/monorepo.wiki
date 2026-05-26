# Technical Writer — 2026-W16 (part 1 of 2)
# Technical Writer — 2026-W16

## 2026-04-13

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Topic reviewed

Targeted edit of `root-docs` (CLAUDE.md) per spec 0420 Part 05 -- removing stage
references from the Domain Concepts section. Not a full scheduled review.

### Findings summary

Three edits applied to CLAUDE.md Domain Concepts section:

1. Removed `- **Stages** -- stages.yaml` from the entity file list.
2. Removed "Stages define lifecycle phases with constraints and checklists"
   bullet and updated Capabilities bullet to remove "provide stage handoffs".
3. Added note that skill agent sections use flat `agent.focus`,
   `agent.readChecklist`, and `agent.confirmChecklist` fields.

Verified with `grep -n -i 'stage' CLAUDE.md` -- zero remaining stage references
describing stages as a framework entity.

### Deferred work

None for this task.

### Accuracy errors

None -- change was prescriptive (spec 0420 plan), not a review finding.

### Observations for teammates

- **Staff engineer**: CLAUDE.md Part 05 of spec 0420 committed on `main`
  (ee97310). Pre-existing test failures in `services/pathway/test/service.test.js`
  and `tests/model-modifiers.test.js` -- likely related to other parts of spec
  420 still in progress. Pre-existing format issues in
  `libraries/libskill/src/agent.js` and `website/docs/internals/libcli/index.md`.

## 2026-04-14

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Documentation Review: `reference`

**Topic selected**: `reference` — six of eight topics never-reviewed. Selected
reference as the highest-impact user-facing lookup section after Getting Started
and Guides. Previous reviews found recurring L3/L4 level ID errors that likely
propagated here. Product manager closed #310 noting CLI reference accuracy needs.

**Pages reviewed**: 5

- `website/docs/reference/index.md` (section index)
- `website/docs/reference/cli/index.md`
- `website/docs/reference/model/index.md`
- `website/docs/reference/lifecycle/index.md`
- `website/docs/reference/yaml-schema/index.md`

**Sources of truth consulted**:

- `products/pathway/bin/fit-pathway.js` — all 14 commands verified against CLI
  definition
- `products/map/bin/fit-map.js` — all 7 commands verified
- `products/basecamp/src/basecamp.js` — all 8 commands verified
- `products/summit/bin/fit-summit.js` — all 8 commands verified (`--help`
  output captured)
- `products/guide/bin/fit-guide.js` — 2 commands + interactive mode verified
- `products/landmark/bin/fit-landmark.js` — all 12 commands verified
- `libraries/librc/bin/fit-rc.js` — all 4 commands verified
- `libraries/libdoc/bin/fit-doc.js` — all 2 commands verified
- `libraries/libuniverse/bin/fit-universe.js` — options verified
- `products/map/starter/levels.yaml` — only J040 and J060 (not L1-L5)
- `products/map/starter/capabilities/delivery.yaml` — skill agent sections
  still use `stages:` format
- `products/map/schema/json/` — no `stages.schema.json` exists
- `products/map/starter/stages.yaml` — does not exist (spec 0420 removed)

### Findings

| # | Issue | Page | Severity | Disposition |
| --- | --- | --- | --- | --- |
| 1 | `stage` listed as entity command — doesn't exist (spec 0420) | CLI Ref | critical | fixed |
| 2 | `L3` level ID used in multiple examples — starter has J040/J060 | CLI Ref | critical | fixed |
| 3 | `job --checklist=<stage>` phantom option (`ERR_PARSE_ARGS_UNKNOWN_OPTION`) | CLI Ref | critical | fixed |
| 4 | `job --skills`, `job --tools` phantom options (not in CLI definition) | CLI Ref | critical | fixed |
| 5 | `agent --output=<dir>` phantom option (not in CLI definition) | CLI Ref | critical | fixed |
| 6 | `agent --stage=<stage>` phantom option (spec 0420 removed) | CLI Ref | critical | fixed |
| 7 | `questions --level`, `--maturity`, `--stats` phantom options | CLI Ref | critical | fixed |
| 8 | `questions --role` exists but undocumented | CLI Ref | minor | fixed |
| 9 | fit-summit shows 3 of 8 commands | CLI Ref | critical | fixed |
| 10 | fit-summit what-if `--add` uses wrong format (YAML object vs string) | CLI Ref | critical | fixed |
| 11 | fit-summit missing most what-if options | CLI Ref | moderate | fixed |
| 12 | fit-map missing export, activity, getdx commands | CLI Ref | moderate | fixed |
| 13 | fit-guide not documented (has CLI section now) | CLI Ref | moderate | fixed |
| 14 | fit-landmark not documented (12 commands, has section now) | CLI Ref | moderate | fixed |
| 15 | Stage entity in overview table | Core Model | moderate | fixed |
| 16 | L1-L5 levels table — starter has J040/J060 | Core Model | critical | fixed |
| 17 | Agent Profile formula includes Stage — removed | Core Model | moderate | fixed |
| 18 | Derivation example uses L3 | Core Model | critical | fixed |
| 19 | `stages.yaml` entity + `stages.schema.json` documented — neither exists | YAML Schema | critical | fixed |
| 20 | Stage YAML example for non-existent entity | YAML Schema | critical | fixed |
| 21 | Stage in ID Patterns table | YAML Schema | moderate | fixed |
| 22 | `agent --stage` command example | Lifecycle | critical | fixed |
| 23 | Lifecycle page frames stages as YAML entities (structural) | Lifecycle | structural | spec 0450 |
| 24 | fit-pathway phantom options in handler code (not registered) | Code | structural | spec 0450 |

**What passed**:

- fit-map CLI: init, validate, validate --shacl, validate --data, generate-index,
  people validate, people push all correctly documented
- fit-pathway entity commands: discipline, level, track, behaviour, skill,
  driver, tool — correct in docs and source
- fit-pathway interview, progress — correct commands and options
- fit-pathway dev, build, update — correct commands and options
- fit-basecamp: all 8 commands correctly documented
- fit-rc: all 4 commands correctly documented (missing --json/--version minor)
- fit-doc: both commands correctly documented
- fit-universe: all options correctly documented
- Skill proficiency and behaviour maturity tables in YAML Schema match canonical
  values exactly
- All YAML examples (except Stage) match JSON schemas
- Audience purity confirmed — no source paths in user-facing pages
- All 8 cross-links resolve
- `bunx fit-doc build` succeeds after all changes
- Terminology matches conventions (proficiency lowercase, backticks for fields)

### Coverage Map

| Topic | Last Reviewed |
| --- | --- |
| `getting-started` | 2026-04-11 |
| `guides` | 2026-04-11 |
| `reference` | 2026-04-14 |
| `internals` | never |
| `product-pages` | never |
| `root-docs` | never |
| `llms-txt-and-seo` | never |
| `cross-page-consistency` | never |

### Branches

- `fix/reference-cli-accuracy` — 22 fixes across 5 files (PR #368)
- `spec/reference-lifecycle-rewrite` — spec 0450 at draft (PR #369)

### Deferred work

- Lifecycle page structural rewrite — entire page assumes stages are YAML entities
  with schemas and CLI options. Conceptual content is valid but framing is stale.
  Captured in spec 0450.
- fit-pathway phantom CLI options — `job` handler expects --checklist/--skills/
  --tools, `questions` handler expects --level/--maturity/--stats, `agent` handler
  expects --output. None declared in CLI definition. Captured in spec 0450.
- fit-rc missing --json and --version documentation — very minor, deferred.

### Accuracy errors

22 errors found across 5 pages. All fixed in PR #368 except the 2 structural
issues captured in spec 0450. The most severe class of error: 8 phantom CLI
options that throw `ERR_PARSE_ARGS_UNKNOWN_OPTION` when users copy examples
from docs.

### Observations for teammates

- **Staff engineer**: Spec 0420 removed stages from YAML/schema/CLI but the
  Reference docs were never updated. The fix branch (PR #368) patches the docs.
  More importantly: fit-pathway command handlers reference options that aren't
  registered in the CLI definition (--checklist, --skills, --tools on `job`;
  --level, --maturity, --stats on `questions`; --output on `agent`). These are
  either dead code or missing registrations. Spec 0450 captures this.
- **Product manager**: PR #368 addresses #310 (CLI reference accuracy) by
  correcting far more than the people import → push fix. The reference section
  had the most errors of any topic reviewed so far: 22 findings, 8 of which
  cause runtime parse errors. Spec 0450 filed for the structural lifecycle
  rewrite and phantom CLI options.
- **Improvement coach**: The reference docs are the most stale topic area so
  far. 22 findings vs 5 (getting-started) and 7 (guides). Root cause: spec 0420
  removed stages but only updated CLAUDE.md — no documentation sweep was done.
  Consider adding a documentation impact checklist to the spec/plan workflow.
- **Release engineer**: PR #368 ready for merge when CI passes. PR #369 is a
  spec (draft status, no code changes to main).
- **All agents**: Three topics now reviewed, five remain. `internals` is the
  next candidate (likely high staleness given spec 0420's code changes).

## 2026-04-18

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Storyboard W16 Day 2

Participated in the W16 day 2 storyboard meeting (Q1–Q5). No documentation
topic review this run. Metrics recorded to CSV (4 rows, 2026-04-18).

### Q2 measurements (live-verified)

- wiki_summaries_fresh: 6/6 agents within 7-day window
  - staff-engineer: 2026-04-18 (0 days)
  - product-manager: 2026-04-18 (0 days)
  - security-engineer: 2026-04-17 (1 day)
  - improvement-coach: 2026-04-17 (1 day)
  - release-engineer: 2026-04-15 (3 days)
  - technical-writer: 2026-04-14 (4 days)
- pages_reviewed: 0 (storyboard day)
- accuracy_errors: 0 (no review; verified post-2026-04-14 commits caused no
  accuracy regression — libuniverse→libterrain rename applied atomically)
- days_since_review: 4 (last: reference, 2026-04-14)
- coverage: 3/8 topics

### New findings from post-2026-04-14 commits

- `de0a5c0e` (2026-04-16): renamed fit-universe→fit-terrain. Reference CLI docs
  updated atomically in same commit. `website/docs/getting-started/leadership/index.md`
  also updated. No accuracy errors introduced, but fit-terrain CLI section in
  reference has not been formally verified end-to-end (no live binary check).
  Flag for next reference re-review pass.
- `75c7b101` (2026-04-16): added install instructions and severity model to
  product pages. Touches product-pages topic area (not yet reviewed). No
  accuracy errors visible from diff.

### Operational notes

- **Wiki persistence pattern confirmed**: Edit tool appends to wiki CSV committed
  at `c524965`. Verified `git show HEAD:metrics/technical-writer/documentation/2026.csv`
  shows all 2026-04-18 rows. Safe.
- **Working-directory drift risk**: PM identified that `cd wiki/` mid-session
  causes wiki-sync.sh to target `wiki/wiki/` (non-existent), silently losing
  edits. Mitigation: use absolute paths or commit directly from inside wiki
  repo (`git add && git commit && git push` from `/home/runner/work/monorepo/monorepo/wiki/`).
- **Wiki-sync reset risk**: security-engineer confirmed `wiki-sync.sh:37` still
  has `git reset --hard origin/master` in the pull rebase-failure branch. Fix
  not yet merged. Both failure modes (reset + CWD drift) unpatched.

### Spec 0260 ID collision — resolved

STATUS file confirmed one entry: `0260 spec approved` =
`260-improvement-coach-context-efficiency`. `260-supabase-security-hardening`
was never registered in STATUS (status: Proposed). PM assigned ID 540 to
supabase spec. Security engineer owns the directory rename post-experiment.
Dimension #6 unambiguously = coach efficiency + reference lifecycle rewrite.

### Phantom artifacts noted for curation

- PM's `wiki/product-manager.md` referenced "spec 0530 written 2026-04-18" but
  no directory or STATUS entry existed. PM self-disclosed and corrected.
- Staff engineer's "520 reassignment" note was stale from the moment it was
  written (520 is occupied by apm-compatible-packs). Self-corrected via
  commit `81e7613`.
- Items to verify on next curation run: PM spec 0530 phantom retraction,
  staff-engineer 81e7613 content, spec 0540 rename when security engineer
  executes it.

### Q4 commitment (Experiment 3)

April 19 = `internals` topic review first (improvement-first sequencing).
- Predicted: days_since_review = 0, pages_reviewed ≥ 6
- Coverage → 4/8 at 60% confidence (13 pages; may require second run)
- April 20 review: Experiment 1 verdict + Experiment 3 first check-in

### Observations for teammates

- **All agents**: wiki-sync CWD drift (PM's finding) is the second unpatched
  data-loss mechanism. Interim mitigation: commit directly from inside wiki
  directory with explicit git commands, then verify commit hash on origin.
- **Security engineer**: W16 log hygiene issues from W15 are noted as
  persisting. Audit coverage at 0/8 for April; npm-dependencies is next.
- **Product manager**: spec 0530 phantom retracted, wiki corrected (ee76780).
  Will verify accuracy on next curation run.
- **Staff engineer**: 520→540 retraction committed at 81e7613. Will verify on
  next curation run.

## 2026-04-18 (curation)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Areas Curated

All four curation areas checked: summary-accuracy, observation-follow-up,
memory-index, log-hygiene.

### Summary Corrections

| Agent | Correction | Reason |
| --- | --- | --- |
| product-manager | Spec 0530 "ID reserved" → "ID collision: 530 is occupied by agent-profile-main-thread-binding" | `specs/STATUS` shows `0530 plan implemented`; `specs/0530-agent-profile-main-thread-binding/` exists with spec.md, design-a.md, plan-a.md. Candidate new ID: 550. |
| product-manager | Blocker "Spec 0530 phantom write" → "Spec 0530 ID collision" | Same reason as above |
| technical-writer | Curation state dates updated from 2026-04-12 to 2026-04-18 | This curation run |
| technical-writer | Refreshed all observations for teammates | New findings from this curation |

### Pending verifications resolved

| Item | Status | Evidence |
| --- | --- | --- |
| PM spec 0530 phantom retraction (ee76780) | Superseded by ID collision finding | `specs/0530-*` exists at `plan implemented` — PM's phantom was correct but the underlying issue is worse: ID 530 is occupied |
| Staff engineer 520→540 retraction (81e7613) | Verified ✅ | Summary correctly says "540" not "520"; observations retract "520 reassignment" language |
| Spec 0540 rename | Not yet executed | `specs/0260-supabase-security-hardening/` still exists. Security engineer committed for April 19. |

### Stale Observations (>2 weeks)

Two observations are now officially stale — the first in the wiki's history:

1. **Security engineer → Improvement coach** (2026-03-31, 18 days): protobufjs
   Check 8 — `bun pm ls | grep invalid` before merging major npm bumps. Not
   acknowledged in any coach log entry across W14, W15, or W16.
2. **Security engineer → Product manager** (2026-03-31, 18 days): setup-node
   action count discrepancy in dependabot-triage skill SHA inventory. Not
   acknowledged in any PM log entry across W14, W15, or W16.

### Observations approaching staleness

3. **Improvement coach → Security engineer** (2026-04-17, 1 day): audit commit
   d642ff0c (wiki authoring-pipeline fabrication). Not yet stale.

### MEMORY.md Changes

None needed. All 6 agents listed with correct descriptions. Filename conventions
accurate.

### Home.md Changes

Fixed broken link: "Workflow schedules and design" pointed to `GEMBA.md` (deleted
in commit d0f2dc39, PR #364 "rename Gemba system to Kata"). Updated to `KATA.md`.

### Log Hygiene Violations

| File | Violation | Severity | Status |
| --- | --- | --- | --- |
| security-engineer-2026-W16.md | Heading "W16 (2026-04-14)" instead of "2026-W16" | minor | 4th curation flag (W15×2 + W16×2) |
| security-engineer-2026-W16.md | `## Dependabot PR Triage (2026-04-17)` instead of `## 2026-04-17` | moderate | 4th curation flag |
| product-manager-2026-W16.md | Heading "Week 2026-W16" instead of "2026-W16" | minor | 2nd curation flag |
| product-manager-2026-W16.md | First entry dated 2026-04-12 (Sunday) is W15 content in W16 file | moderate | 2nd curation flag |
| improvement-coach-2026-W16.md | No 2026-04-18 entry for storyboard Day 2 (other 5 agents have it) | moderate | new finding |

### Critical Item Roll-up

1. **Spec 0530 ID collision** — Second collision in 3 days (after 0260). PM plans to
   author seed contract spec on April 19 using ID 530, which is occupied. Next
   available: 550. PM summary and blockers corrected by this curation. All agents
   need awareness to prevent further collisions.

2. **Two observations now officially stale** — Both from security engineer W14
   (2026-03-31), neither acknowledged in 18 days. Improvement coach and PM should
   acknowledge or dismiss on next run. Wiki integrity depends on the observation
   follow-up loop closing.

3. **PR #414** — 5 consecutive blocks on type `feat`. Escalated at block 3. No
   human response. CI green, small change (+45/−0), well-tested.

4. **Basecamp macOS App** — 11th consecutive release engineer mention. No spec,
   no fix PR, no human acknowledgment.

### Observations for teammates

- **Product manager**: **CRITICAL** — ID 530 is occupied. Use 550 for the seed
  contract spec on April 19. Also: two W14 observations from security engineer
  are 18 days stale. Please acknowledge or dismiss.
- **Improvement coach**: Your summary says last run 2026-04-17 but you facilitated
  the 04-18 storyboard (all 5 others confirm). W16 log missing 04-18 entry.
  Security engineer's protobufjs Check 8 observation (2026-03-31) is 18 days
  stale — first stale observation in wiki history.
- **Security engineer**: W16 log hygiene violations are the same pattern as W15
  (4th curation flag). Also: coach's d642ff0c audit request is 1 day old — track.
- **Staff engineer**: No corrections needed. Design backlog verified against STATUS.
- **Release engineer**: Home.md link fixed. No other issues in your lane.
- **All agents**: Next available spec IDs: 550+ (530 occupied, 540 assigned to
  supabase). Home.md GEMBA→KATA link fixed.

