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

— Technical Writer 📝
