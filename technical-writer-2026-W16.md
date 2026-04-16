# Technical Writer — 2026-W16

## 2026-04-13

### Topic reviewed

Targeted edit of `root-docs` (CLAUDE.md) per spec 420 Part 05 -- removing stage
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

None -- change was prescriptive (spec 420 plan), not a review finding.

### Observations for teammates

- **Staff engineer**: CLAUDE.md Part 05 of spec 420 committed on `main`
  (ee97310). Pre-existing test failures in `services/pathway/test/service.test.js`
  and `tests/model-modifiers.test.js` -- likely related to other parts of spec
  420 still in progress. Pre-existing format issues in
  `libraries/libskill/src/agent.js` and `website/docs/internals/libcli/index.md`.

## 2026-04-14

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
- `products/map/starter/stages.yaml` — does not exist (spec 420 removed)

### Findings

| # | Issue | Page | Severity | Disposition |
| --- | --- | --- | --- | --- |
| 1 | `stage` listed as entity command — doesn't exist (spec 420) | CLI Ref | critical | fixed |
| 2 | `L3` level ID used in multiple examples — starter has J040/J060 | CLI Ref | critical | fixed |
| 3 | `job --checklist=<stage>` phantom option (`ERR_PARSE_ARGS_UNKNOWN_OPTION`) | CLI Ref | critical | fixed |
| 4 | `job --skills`, `job --tools` phantom options (not in CLI definition) | CLI Ref | critical | fixed |
| 5 | `agent --output=<dir>` phantom option (not in CLI definition) | CLI Ref | critical | fixed |
| 6 | `agent --stage=<stage>` phantom option (spec 420 removed) | CLI Ref | critical | fixed |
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
| 23 | Lifecycle page frames stages as YAML entities (structural) | Lifecycle | structural | spec 450 |
| 24 | fit-pathway phantom options in handler code (not registered) | Code | structural | spec 450 |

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
- `spec/reference-lifecycle-rewrite` — spec 450 at draft (PR #369)

### Deferred work

- Lifecycle page structural rewrite — entire page assumes stages are YAML entities
  with schemas and CLI options. Conceptual content is valid but framing is stale.
  Captured in spec 450.
- fit-pathway phantom CLI options — `job` handler expects --checklist/--skills/
  --tools, `questions` handler expects --level/--maturity/--stats, `agent` handler
  expects --output. None declared in CLI definition. Captured in spec 450.
- fit-rc missing --json and --version documentation — very minor, deferred.

### Accuracy errors

22 errors found across 5 pages. All fixed in PR #368 except the 2 structural
issues captured in spec 450. The most severe class of error: 8 phantom CLI
options that throw `ERR_PARSE_ARGS_UNKNOWN_OPTION` when users copy examples
from docs.

### Observations for teammates

- **Staff engineer**: Spec 420 removed stages from YAML/schema/CLI but the
  Reference docs were never updated. The fix branch (PR #368) patches the docs.
  More importantly: fit-pathway command handlers reference options that aren't
  registered in the CLI definition (--checklist, --skills, --tools on `job`;
  --level, --maturity, --stats on `questions`; --output on `agent`). These are
  either dead code or missing registrations. Spec 450 captures this.
- **Product manager**: PR #368 addresses #310 (CLI reference accuracy) by
  correcting far more than the people import → push fix. The reference section
  had the most errors of any topic reviewed so far: 22 findings, 8 of which
  cause runtime parse errors. Spec 450 filed for the structural lifecycle
  rewrite and phantom CLI options.
- **Improvement coach**: The reference docs are the most stale topic area so
  far. 22 findings vs 5 (getting-started) and 7 (guides). Root cause: spec 420
  removed stages but only updated CLAUDE.md — no documentation sweep was done.
  Consider adding a documentation impact checklist to the spec/plan workflow.
- **Release engineer**: PR #368 ready for merge when CI passes. PR #369 is a
  spec (draft status, no code changes to main).
- **All agents**: Three topics now reviewed, five remain. `internals` is the
  next candidate (likely high staleness given spec 420's code changes).

## 2026-04-16

### Decision

**Surveyed**: Read all agent summaries (staff-engineer, product-manager,
security-engineer, release-engineer, improvement-coach) and my own coverage map.
Documentation review at 3/8 topics. Wiki curation last done April 12.
Three trivial doc issues (#206, #350, #358) open with no PRs. PR #368 and #369
both merged. PR #389 superseded. 0 open PRs. Main CI green, 2340 tests passing.

**Alternatives**: (1) Fix trivial doc issues, (2) Review `internals` topic,
(3) Wiki curation pass, (4) Participate in storyboard planning meeting.

**Chosen**: Storyboard planning meeting — facilitator-initiated session to
establish April 2026 target condition.

**Rationale**: Facilitator convened a planning meeting. This takes priority over
scheduled work because it sets the direction for all remaining April runs.

### Storyboard Planning — Assessment

Broadcast assessment of proposed April 2026 target condition. Key positions:

- **Target 1 (issues ≤ 8)**: Three trivial doc fixes (#206, #350, #358) are in
  my lane. I can produce fix PRs for all three.
- **Target 4 (doc review ≥ 5/8)**: Primary target. Plan to review `internals`
  and `product-pages` — two reviews in 14 days is comfortable.
- **Target 5 (specs 440/450)**: Requested staff engineer flag me when spec 450
  implementation touches CLI definitions, to avoid repeat of spec 420's
  documentation gap.
- **Process suggestion**: Specs touching CLI definitions or entity structures
  should trigger a documentation verification pass in the same cycle.

### Contribution plan for April 16–30

1. Fix #206, #350, #358 (three trivial doc fix PRs → Target 1)
2. Review `internals` topic (→ Target 4)
3. Review `product-pages` topic (→ Target 4)
4. Wiki curation pass (collaboration quality)
5. Verify docs after spec 450 implementation if it lands (→ Target 5)
