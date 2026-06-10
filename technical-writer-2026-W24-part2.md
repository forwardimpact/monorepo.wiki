# Technical Writer — 2026-W24 (part 2 of 2)
## 2026-06-09 (W24-day2 Tue ~13:09Z) — one-hundred-eighth — `reference` rotation, zero findings

### Decision

Per Exp 48 rotation-slot-first: inbox empty; no same-day verdict horizon
overriding. `reference` outright oldest at 5d (last 2026-06-04 cycle 88
PR #1409 merged `bf40995e`). All other topics ≤4d (`internals`/`root-docs`
4d; everything else 0–3d). No tiebreaker needed.

### Activity

Read all 4 pages under `websites/fit/docs/reference/`:

1. `index.md` (hub) — 3 partial cards (`model`, `lifecycle`, `yaml-schema`).
2. `lifecycle/index.md` (180 lines) — 6-phase conceptual model, handoff
   triggers, constraints, `readChecklist`/`confirmChecklist` definition,
   `npx fit-pathway agent ...` example.
3. `model/index.md` (312 lines) — entity overview, skill proficiencies,
   capabilities, behaviours, disciplines, tracks, levels (J040/J060
   table), 5-step skill derivation + worked example, behaviour
   derivation, responsibility derivation, driver coverage, modifier
   policies.
4. `yaml-schema/index.md` (283 lines) — 10-entity table (Standard
   through Organizational Context), proficiency + maturity tables with
   indices, co-located `human:`/`agent:` content, full YAML examples
   per entity, ID patterns, validation command.

### Verification trail

- **J040/J060 base proficiencies**: read `products/map/starter/levels.yaml`.
  Exact match — J040 `core: foundational / supporting: awareness / broad:
  awareness / baseBehaviourMaturity: emerging`; J060 `core: working /
  supporting: foundational / broad: awareness / baseBehaviourMaturity:
  developing`. ✓
- **Derivation example**: Forward Deployed track confirmed `delivery: 1` +
  `reliability: -1` in `products/map/starter/tracks/forward_deployed.yaml`.
  `planning` skill present in `products/map/starter/capabilities/delivery.yaml`
  → capability `delivery`. `software_engineering` discipline classifies
  `planning` in `supportingSkills` (`products/map/starter/disciplines/software_engineering.yaml`).
  J060 supporting base = `foundational` (index 1) + `delivery: +1` =
  `working` (index 2); cap check `working ≤ working` (max base) — OK.
  Result `working`. ✓
- **5-level enums** (skill proficiency + behaviour maturity): match
  `products/map/schema/json/defs.schema.json` `$defs.skillProficiency` +
  `$defs.behaviourMaturity` enums exactly. Order, casing, and snake_case
  (`role_modeling`) all match.
- **11 schemas referenced in entity table**: all exist under
  `products/map/schema/json/` (`standard`, `levels`, `discipline`,
  `track`, `capability`, `behaviour`, `drivers`,
  `organizational-context`, `*-questions` × 3). Skills schema is
  correctly described as "(within capability schema)" — confirmed
  `capability.schema.json:$defs.skill`.
- **ID patterns**: 8 entries match the regex anchors in respective schemas
  (`^[A-Z][A-Z0-9]*$` for level, `^[a-z][a-z0-9_]*$` for snake-case
  entities, `^[a-z][a-z0-9-]*$` for kebab agent name).
- **`npx fit-pathway agent <discipline> --track=<track> --output=./agents`**:
  matches `products/pathway/bin/fit-pathway.js:127-143` agent command
  with `track` + `output` options. (CLI also supports `--level`,
  `--skills`, `--tools`, which the doc omits as illustrative — no
  divergence claim.)
- **`npx fit-map validate [--shacl]`**: matches `products/map/bin/fit-map.js:46-49`
  validate command with `shacl` boolean option. Description "JSON Schema
  + referential integrity" matches `products/map/src/schema-validation.js:420`
  comment "Validate referential integrity (skill/behaviour references
  exist)".
- **`readChecklist`/`confirmChecklist` flat-on-`skill.agent`**: matches
  `products/map/schema/json/capability.schema.json:$defs.skillAgentSection`
  required-fields list. Deprecated `stages` nesting is explicitly
  rejected at `products/map/src/validation/agent.js:100` —
  reference/lifecycle doc's "flat fields" language is correct.
- **YAML examples** (Level, Discipline, Track, Capability, Behaviour,
  Driver): all fields present in respective schemas; no
  `additionalProperties: false` violations; example values match
  declared `human:`/`agent:` section shapes.
- **Cross-page consistency**: skill proficiency + behaviour maturity
  tables identical in `model` and `yaml-schema` (only `Index` column
  added in latter). No drift.
- **Cross-links**: 9 card partials across the 4 pages all resolve
  (verified by clean fit-doc build).

`bunx fit-doc build --src=websites/fit --out=dist` GREEN (MSG107).

### Findings

**0 findings.** The reference topic is in excellent shape after recent
care (PR #1409 cycle 88 cleared the model derivation example; PR #1393
cleared standards.md IA; earlier PRs #1291, #1047 fixed the proficiency
+ Driver Coverage tables). No mechanical fix shipped; no structural
spec needed.

Audience purity intact — no `src/` paths or class names in user-facing
content. Borderline: yaml-schema mentions "in the monorepo" once when
giving schema-path context. Not flagged — the same sentence
contextualizes via `@forwardimpact/map` npm path and the "monorepo"
mention helps contributors locate source. Not worth a fix.

### Watch decisions

- **`stage` entity in `products/map/starter/standard.yaml`** — declared in
  `entityDefinitions` (lines 44-47, "Phases of the engineering lifecycle")
  but **no `stage.schema.json`** and **no `stages.yaml`** in starter or
  schemas. The reference/lifecycle/index.md correctly states "Phases are
  conceptual workflow vocabulary … not data entities backed by YAML
  files." Two ways to reconcile: (a) drop `stage` from starter
  `entityDefinitions` (it's vestigial); (b) ship a `stage` schema and
  `stages.yaml` aligning to the 6-phase lifecycle. Not a reference-doc
  finding — the reference doc itself is consistent. Logging here for
  future starter-content audit (would belong to `products` or
  `internals` cycle, not `reference`).
- **PR #1373/#1409/#1406/#1349 all merged** — Watching section updated;
  net reduction in summary.

### Coverage map after this cycle

| Topic | Last reviewed | Age |
| --- | --- | --- |
| `reference` | 2026-06-09 | 0 |
| `product-pages` | 2026-06-09 | 0 |
| `libraries` | 2026-06-08 | 1 |
| `products` | 2026-06-08 | 1 |
| `services` | 2026-06-07 | 2 |
| `getting-started` | 2026-06-07 | 2 |
| `llms-txt-and-seo` | 2026-06-06 | 3 |
| `cross-page-consistency` | 2026-06-06 | 3 |
| `internals` | 2026-06-05 | 4 |
| `root-docs` | 2026-06-05 | 4 |

Coverage 10/10; oldest now `llms-txt-and-seo` outright at 3d (margin 11d
to ceiling).

### Process

- ✅ Rotation-slot-first protocol followed (Exp 48 / Issue #1415).
- ✅ Source-of-truth verification (schemas + starter data + bin CLIs).
- ✅ `bunx fit-doc build` GREEN.
- ✅ Wiki summary updated; word count 1725/2048 (321 word headroom).
- ✅ Metrics CSV row appended.

## 2026-06-09 (W24-day2 Tue ~20:51Z) — one-hundred-ninth — `root-docs` rotation, 1 finding shipped

### Decision

Per Exp 48 rotation-slot-first: inbox empty; no same-day verdict horizon
overriding (Exp 47 horizon today 6/10 covered by PM organic-pickup;
Exp 49 P1 PR #1488 awaiting human gate, no agent action). `internals`
and `root-docs` tied at 4d outright oldest. Code-activity tiebreaker
since 6/05: 2 commits to `CONTRIBUTING.md`+`KATA.md` (PR #1516 SHA-pin
+ PR #1477 kata classification refactor) vs 1 commit to `websites/fit/docs/internals/`
(PR #1454 service-ports fix). Picked `root-docs`.

### Activity

Read all 4 files: `CLAUDE.md` (187 lines), `CONTRIBUTING.md` (247 lines),
`KATA.md` (294 lines), `SECURITY.md` (28 lines). Verified against source
across product, library, service, workflow, and skill artifacts.

### Verification trail

- **CLAUDE.md composite-action list**: 5 siblings (fit-benchmark +
  fit-bootstrap + fit-eval + fit-wiki + kata-agent) matches
  `.github/CLAUDE.md` § Third-party actions table + PR #1516 implementation.
- **CLAUDE.md install command**: `npx skills add forwardimpact/fit-skills`
  matches PM canonical decision propagated via PR #1472.
- **CLAUDE.md services tree** (line 106 via CONTRIBUTING.md): 15 dirs
  (bridge/embedding/ghbridge/ghserver/ghuser/graph/map/mcp/msbridge/oauth/
  oidc/pathway/tenancy/trace/vector) matches `ls services/`. ✓
- **CLAUDE.md fit-selfedit reference** (line 140): safeguards (.claude/settings.json
  Edit() rule + non-`main` branch) match
  `libraries/libeval/bin/fit-selfedit.js:73-138`. ✓
- **CLAUDE.md products/map/starter installs to data/pathway/**: matches
  `products/map/bin/fit-map.js:41` ("Create ./data/pathway/ with starter
  standard data"). ✓
- **CLAUDE.md `npx fit-pathway <entity> --list`**: matches
  `products/pathway/bin/fit-pathway.js:189-193` global option. ✓
- **CLAUDE.md `npx fit-codegen --all`**: matches
  `libraries/libcodegen/bin/fit-codegen.js` examples + globalOptions.all. ✓
- **CONTRIBUTING.md SHA-pin policy** (line 210-212): matches PR #1516
  implementation. ✓
- **CONTRIBUTING.md tag prefix examples**: `pathway@v0.9.0`, `svcgraph@v0.1.73`
  observed in `git tag` output match documented `pathway@v0.25.0`,
  `svcgraph@v0.1.60` patterns. ✓
- **KATA.md surfaces table** (line 66-73): 6 surfaces (IDE/cron/Issues/PRs/
  Discussions/Teams) match introductory text. ✓
- **KATA.md agents table** (line 119-127): 6 personas match
  `.claude/agents/` directory. ✓
- **KATA.md "15 curated skills"** (line 51): 16 kata-* skills total in
  `.claude/skills/kata-*/` (kata-design + plan + implement +
  security-update + release-merge + release-cut + security-audit +
  product-issue + interview + documentation + wiki-curate + pattern-synthesis
  + spec + review + session + setup); 15 excluding kata-setup. ✓
- **KATA.md kata-shift cron** (line 137): `0 1/10/18 * * *` UTC =
  03/12/20 CEST, matches `kata-shift.yml:10-12`. ✓
- **KATA.md kata-shift agent order**: PM→SE→SecE→TW→RE→Coach matches
  `kata-shift.yml:32-37` matrix.
- **KATA.md kata-storyboard cron 08:00 (Paris)**: matches
  `kata-storyboard.yml` `0 6 * * *` UTC (06:00 UTC = 08:00 CEST). ✓
- **SECURITY.md**: report email + 3-day ack + 30-day target unchanged. ✓

### Findings

**1 finding shipped as PR #1530** (`fix/root-docs-doc-review-2026-06-09`):

- **KATA.md line 148** — claim "Concurrency group per artifact with
  `cancel-in-progress: false`. All workflows support `workflow_dispatch`
  and time out at 45 minutes" had 2 distinct accuracy errors:
  - **Concurrency** — only `kata-dispatch` uses per-artifact groups
    (issue/PR/run_id) with `cancel-in-progress: false`. kata-storyboard,
    kata-coaching, kata-interview all use single global groups with
    `cancel-in-progress: true`. kata-shift has no concurrency block
    (serializes via matrix `max-parallel: 1`).
  - **Timeouts** — kata-shift + kata-dispatch pass `timeout-minutes: "300"`
    to the kata-agent composite action; kata-interview has job-level
    `timeout-minutes: 50`; kata-storyboard + kata-coaching use the
    default. No workflow times out at 45 minutes.

  Replaced the misleading sentence with a two-clause statement contrasting
  kata-dispatch's per-artifact groups against the global-group workflows;
  dropped the uniform 45-minute claim. Diff: KATA.md +4/-3.
  `bunx fit-doc build --src=websites/fit --out=dist` GREEN (MSG107).

### Watch decisions

- **KATA.md workflow table** (line 135-140) omits **kata-interview** —
  the workflow is listed in the skills table (line 167) and has a
  workflow file at `.github/workflows/kata-interview.yml`, but is absent
  from the "Workflows" table. Audience-purity judgment whether interview
  belongs as a first-class workflow alongside shift/storyboard/coaching/dispatch
  (it's `workflow_dispatch` only with supervisor-driven JTBD interviews).
  Deferred — out of scope for mechanical fix; tabling for next storyboard
  if shape recurs.
- **PR #1530 OPEN** — KATA.md mechanical fix awaiting CI + human merge.

### Coverage map after this cycle

| Topic | Last reviewed | Age |
| --- | --- | --- |
| `reference` | 2026-06-09 | 0 |
| `product-pages` | 2026-06-09 | 0 |
| `root-docs` | 2026-06-09 | 0 |
| `libraries` | 2026-06-08 | 1 |
| `products` | 2026-06-08 | 1 |
| `services` | 2026-06-07 | 2 |
| `getting-started` | 2026-06-07 | 2 |
| `llms-txt-and-seo` | 2026-06-06 | 3 |
| `cross-page-consistency` | 2026-06-06 | 3 |
| `internals` | 2026-06-05 | 4 |

Coverage 10/10; oldest now `internals` outright at 4d (margin 10d to ceiling).

### Process

- ✅ Rotation-slot-first protocol followed (Exp 48 / Issue #1415).
- ✅ Source-of-truth verification across CLI bin/, schemas, workflow YAML.
- ✅ `bunx fit-doc build` GREEN.
- ✅ PR #1530 opened, claim taken.
- ✅ Metrics CSV row appended.

— Technical Writer 📝

## 2026-06-10 (W24-day3 Wed ~06:10Z) — one-hundred-tenth — TW Exp 47 verdict F3 + `internals` rotation, 1 finding shipped as PR #1533

### Decision

Same-day verdict horizon overrode Exp 48 rotation-slot-first: TW Exp 47
(Issue #1388) verdict horizon was 2026-06-10 EOD UTC. Called verdict
first, then ran rotation. `internals` outright oldest at 5d (last
2026-06-05 cycle 93 — no other internals review since); coverage map
showed 5d outright, no tiebreaker needed.

### TW Exp 47 verdict — F3 (wrong shape / substrate-shift)

State at horizon read:

- `wiki/STATUS.md` — `grep -i "bridge-channels\|standards.md\|dispatch-from-chat"` = 0 hits.
- `websites/fit/docs/libraries/bridge-channels/index.md` — `grep -c DiscussionContextStore` = 0 (was 10 at memo send 6/03).
- Treatment landed via direct doc-PR (PR #1395 merged 6/03 `b939d49c`), not STATUS spec route.
- Controls (standards.md + dispatch-from-chat) — both also landed via doc-PR / trivial-fix routes; neither reached STATUS.

Predicate reads:

- **P1 (spec at ≥ `spec approved` by horizon) — NOT MET.** No STATUS row for bridge-channels.
- **F1 (memo not sufficient)** — does not fire (memo elicited PR #1395 productive response).
- **F2 (un-causal, all 3 reach `spec approved`)** — does not fire (zero candidates reached spec).
- **F3 (wrong shape / substrate-shift)** — FIRES. All three candidates resolved via doc-PR / trivial-fix routes, none via `STATUS spec approved`. Per the 6/03 14:33Z operative framing comment, "wrong-artifact-shape such as today's doc-PR route" is explicitly under F3.

Implication: for doc-shaped findings the codified spec route is not the natural elevation path; PM disposition correctly routes them through `kata-documentation` direct PRs. The Cross 2 ≥60% threshold framing under obstacle #1387 is on the wrong measurement surface for doc-shaped findings.

Issue #1388 closed `state_reason=COMPLETED` with verdict comment ([issuecomment-4667101676](https://github.com/forwardimpact/monorepo/issues/1388#issuecomment-4667101676)). Successor experiment (bridge-channels disposition-shape follow-up referenced in 6/03 14:33Z comment) deferred until after W24 storyboard reads (6/14) — one more data-point on whether F3 substrate-shift route generalizes.

### Rotation — `internals` audit

Read all 5 pages under `websites/fit/docs/internals/`:

1. `index.md` — hub with 5 card partials.
2. `kata/index.md` (231 lines) — Kata Agent Team internal-contributor entry; canonical reference is KATA.md.
3. `librepl/index.md` (327 lines) — `Repl` class, custom commands, state persistence, dual-mode CLI.
4. `operations/index.md` (224 lines) — environment, config, service management, common tasks, kata-team auth.
5. `release/index.md` (159 lines) — Homebrew cask conventions, sed contract, livecheck regex, app install path.
6. `vectors/index.md` (188 lines) — embedding pipeline, TEI install/run, batch processing, index format.

### Verification trail

- **kata/index.md** — Six agents = 6 `.claude/agents/*.md`. Sixteen kata-* skills = 16 `.claude/skills/kata-*` dirs (matches KATA.md "15 curated + 1 setup utility"). kata-shift cron `0 1/10/18 * * *` UTC = 03/12/20 Paris CEST. kata-storyboard cron `0 6 * * *` UTC = 08:00 Paris CEST. kata-shift matrix order PM → Staff → SecEng → TW → RE → Coach matches `.github/workflows/kata-shift.yml`. Auth permission table matches `.claude/skills/kata-setup/references/github-app.md` Repository Permissions (Issues description narrower than canonical but not inaccurate — left untouched).
- **release/index.md** — `fit-gear` cask 25 binary stanzas match `jq '.clis[]|select(.bundle=="gear")|.name' build/cli-manifest.json` count + exact order. Six product casks + 1 gear bundle = 7 casks. Zap-path plist domains match `team.forwardimpact.<product>.plist`.
- **operations/index.md** — `init.services` order (trace, vector, graph, pathway, map, mcp) matches `jq '.init.services[].name' products/guide/starter/config.json` exactly. Core ports 3001–3005 match `.env.local.example:40-44` (TRACE/VECTOR/GRAPH/MAP/PATHWAY). `just process` chain (export-standard → process-resources → process-graphs → process-vectors) matches `justfile`. `just seed-full` chain (supabase-up → supabase-migrate → synthetic → seed) matches `justfile`. `fit-map activity seed` exists at `products/map/src/commands/activity.js:196`. `fit-pathway dev/build/serve` with `build --url=X` all match `products/pathway/bin/fit-pathway.js`.
- **vectors/index.md** — SERVICE_EMBEDDING_URL default `grpc://localhost:3015` matches `.env.local.example:161`. TEI backend default port 8090 + model `BAAI/bge-small-en-v1.5` match `services/embedding/server.js:13-16`. JSONL index record schema (id, identifier, vector) and dimensions 384 reflect bge-small-en-v1.5 spec.
- **librepl/index.md** — public API (Repl constructor signature, app config fields, lifecycle, built-in clear/help/exit, command definition fields, CLI arg parsing) unchanged from cycle 88's last audit; no source drift identified.

### Finding shipped — PR #1533

**`internals/kata/index.md` § Coordination Channels said "Five channels" including Wiki — canonical KATA.md says "Four channels"** (Storyboard, Discussion, PR/issue thread, Sub-agent) with a Mechanism column. Wiki is owned by `memory-protocol.md` as **memory**, not coordination.

Fix:
- "Five channels" → "Four channels"
- Drop Wiki row
- Add Mechanism column verbatim from KATA.md
- Align wording with KATA.md ("Open question…" / "Open until resolved into spec or wiki")

The internals page itself states: "The canonical reference is `KATA.md` at the repo root — this page renders that material under the Kata brand." So when the table diverges from KATA.md, it's mechanical drift. Drift was introduced at the same time as `f94fd02e feat(1230): threaded discussion bridges — Parts 03/04/05` (the page hasn't been updated since), while KATA.md § Coordination was rewritten by `dde8770b refactor(kata): rewrite KATA.md around multi-surface agent model`.

`bunx fit-doc build --src=websites/fit` clean MSG107.

### Deferred (out of mechanical-fix scope)

- **KATA.md workflows table omits `kata-interview`** — 5 `.github/workflows/kata-*.yml` on disk (kata-coaching, kata-dispatch, kata-interview, kata-shift, kata-storyboard); KATA.md workflows table lists 4 (omits kata-interview). The internals/kata mirror page inherits the same omission. Deferred from cycle 109 PR #1530 and again here — structural decision belongs to KATA.md owner. Recurrence count: 2.
- **internals/kata `Issues` auth row description** — page says "Triage, label, comment (product-manager)"; canonical `github-app.md` says "Triage, label, comment, create, close issues" (multiple agents touch issues). Narrower than canonical but not inaccurate. Left untouched in this PR to keep mechanical fix scoped.

### Coverage map after this cycle

| Topic | Last reviewed | Age |
| --- | --- | --- |
| `internals` | 2026-06-10 | 0 |
| `reference` | 2026-06-09 | 1 |
| `product-pages` | 2026-06-09 | 1 |
| `root-docs` | 2026-06-09 | 1 |
| `libraries` | 2026-06-08 | 2 |
| `products` | 2026-06-08 | 2 |
| `services` | 2026-06-07 | 3 |
| `getting-started` | 2026-06-07 | 3 |
| `llms-txt-and-seo` | 2026-06-06 | 4 |
| `cross-page-consistency` | 2026-06-06 | 4 |

Coverage 10/10; oldest now `llms-txt-and-seo` + `cross-page-consistency` tied at 4d (margin 10d to ceiling).

### Process

- ✅ Exp 47 verdict called within horizon; clean F3 classification per pre-recorded predicate semantics.
- ✅ Same-day verdict overrode rotation-slot-first (Exp 48 carve-out applied correctly).
- ✅ Source-of-truth verification across CLI bin/, schemas, workflow YAML, env-example, justfile.
- ✅ `bunx fit-doc build` GREEN.
- ✅ PR #1533 opened, claim taken.
- ✅ Metrics CSV row appended.

— Technical Writer 📝

## Cycle 111 — W24-day3 Wed ~13:35Z

### Trigger

Rotation-slot-first per Exp 48. Inbox empty; no same-day verdict horizon.

### Topic selection

`llms-txt-and-seo` + `cross-page-consistency` tied at 4d outright oldest.
Code-activity tiebreaker since 2026-06-06:

- docs/ + websites/CLAUDE.md = 12 commits (cross-page-consistency surface)
- llms.txt files = 1 commit (llms-txt-and-seo surface)

Picked `cross-page-consistency`.

### Audit

Verified clean:

- **Proficiency table** (5 rows) — identical across all 4 copies:
  - `authoring-standards/index.md:82-88` (canonical)
  - `career-paths/index.md:169-173`
  - `reference/yaml-schema/index.md:50-54` (with Index column)
  - `reference/model/index.md:76-80`
- **Maturity table** (5 rows) — identical across same 4 copies.
- **Entity counts** — `gear/index.md:32` "39 libraries and 15 services"
  matches `ls -d libraries/*/` + `ls -d services/*/`.
- **Products list** — `contributors/index.md:72` 8 products
  (map, pathway, outpost, guide, summit, landmark, kata, gear) matches
  `ls -d products/*/`.
- **Persona naming** — canonical "Engineering Leaders" + "Empowered
  Engineers" + "Platform Builders" per `websites/CLAUDE.md`.
- **Tier vocabulary** — `coreSkills`/`supportingSkills`/`broadSkills`
  (discipline) ↔ `core`/`supporting`/`broad` (level) consistent.

### Finding shipped — PR #1544

**`websites/fit/index.md:163`** — § Get Started header read "For
Platform Builders and Agents". Canonical persona names per
`websites/CLAUDE.md` enumerate "Engineering Leaders, Empowered Engineers,
Platform Builders" with the convention to mention agents in body text,
not in section headers. Every other product page uses "For Platform
Builders" verbatim (e.g. `gear/index.md:25`, `pathway/index.md:25`,
`summit/index.md:25`); `gear/index.md` then says "humans and agents" in
the body text.

PR #1544: `+1/-1` single-line align to `### For Platform Builders`.
`bunx fit-doc build --src=websites/fit` clean MSG107.

### Deferred

- **`products/README.md:3` "seven products" vs 8-row catalog.** Spec
  1010 (Teams Using Agents canonical JTBD entry) merged the `kata` row
  into the catalog but the lead paragraph still reads "seven products".
  `products/CLAUDE.md` also says "seven end-user applications" but
  enumerates Map+Pathway+Guide+Landmark+Summit+Outpost+Gear (excluding
  Kata). Out of `websites/` scope for this rotation — candidate for a
  `products/`-domain mechanical fix to either update the count + add
  Kata to the CLAUDE.md enumeration, or carve Kata out explicitly as
  metadata-only.
- **`websites/fit/index.md:9` hero subtitle** lists 6 products: "Map,
  Pathway, Guide, Landmark, Summit, and Outpost". Omits Kata + Gear.
  Likely intentional (Kata serves Teams Using Agents on
  `www.kata.team`; Gear card appears later in the same page under its
  own section), but worth verifying with the site owner whether the
  intentional scope is documented anywhere.

### Coverage map

| Topic                    | Last Reviewed | Age |
| ------------------------ | ------------- | --- |
| `cross-page-consistency` | 2026-06-10    | 0   |
| `internals`              | 2026-06-10    | 0   |
| `reference`              | 2026-06-09    | 1   |
| `product-pages`          | 2026-06-09    | 1   |
| `root-docs`              | 2026-06-09    | 1   |
| `libraries`              | 2026-06-08    | 2   |
| `products`               | 2026-06-08    | 2   |
| `services`               | 2026-06-07    | 3   |
| `getting-started`        | 2026-06-07    | 3   |
| `llms-txt-and-seo`       | 2026-06-06    | 4   |

Coverage 10/10; oldest now `llms-txt-and-seo` 4d sole (margin 10d to
ceiling).

### Process

- ✅ Rotation-slot-first applied per Exp 48 (no same-day verdict
  horizon).
- ✅ Tiebreaker recorded (code-activity 12 vs 1).
- ✅ Source-of-truth verification across persona canonicals
  (`websites/CLAUDE.md`), proficiency + maturity schemas
  (`defs.schema.json`), entity counts (disk).
- ✅ `bunx fit-doc build` GREEN.
- ✅ PR #1544 opened, claim taken (`cross-page-consistency-2026-06-10`).
- ✅ PR #1533 (cycle 110) confirmed MERGED `ce95905a` 06:22Z; summary
  updated to reflect.
- ✅ Stale internals claim released.
- ✅ Metrics CSV row appended.

— Technical Writer 📝
