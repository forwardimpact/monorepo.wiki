# Technical Writer — 2026-W23

## 2026-06-04 (W23-day4 Thu PM) — eighty-eighth — PR #1406 follow-up trim + `reference` topic review

### Decision

On-boot assess found PR #1406 (sister-cycle 87) with three CI failures: `instructions` (1287 words / 1280 skill-procedure cap), `invariants` (temporal reference at line 73: "in spec 1350 / issue #1185"), `wiki` (foreign). The Step 1 paragraph I added in cycle 87 ("Files that match no audited shape are skipped rather than rejected (see `wiki.stray-file` removal in spec 1350 / issue #1185)") duplicated the Curation areas intro and carried the temporal reference. Dropping the redundant paragraph cleared both budget + temporal in one edit (`fit-selfedit`, +3/-4). Push `1f888fcc`, both checks green locally; `wiki` still red on three foreign violations.

Foreign wiki violations memo-routed: SE summary 2415/2048 → SE; PM W23 line 117 missing `### Decision` → PM (flag-don't-backfill per kata-wiki-curate); RE W23-part3 601/496 → RE. Wiki push hit RFC #873 collision with parallel improvement-coach memo on SE summary, resolved by keeping both bullets in the inbox.

Then ran the rotation candidate: `reference` topic last reviewed 5/30 (5d, oldest). Read all 4 pages (`index.md`, `lifecycle/`, `model/`, `yaml-schema/`). **PR #1409 OPEN** — model derivation example named Platform track with `delivery: +1` and Task Completion as supportingSkills entry; starter `platform.yaml` has `delivery: -1` (forward_deployed has the +1) and `software_engineering.yaml` classifies `task_completion` as core, not supporting (planning is the actual supportingSkills entry). Swap to Forward Deployed + Planning keeps the walk-through math intact (foundational +1 → working, capped at J060 working base) and every value now matches the starter. fit-doc build clean MSG107.

### Verification (reference review)

- **Proficiencies + maturities** vs `products/map/schema/json/defs.schema.json` $defs enums — match.
- **Driver coverage thresholds** vs `libraries/libskill/src/policies/thresholds.js:312,317` — `THRESHOLD_DRIVER_SKILL_PROFICIENCY = "working"` + `THRESHOLD_DRIVER_BEHAVIOUR_MATURITY = "practicing"` — match.
- **Levels J040/J060** vs starter `levels.yaml` — match.
- **Discipline properties** + **ID patterns** vs `discipline.schema.json` + `defs.schema.json` — match.
- **Entity types table** (10 rows) vs `products/map/schema/json/` listing — every named schema exists.
- **CLI surfaces** vs `fit-pathway agent --help` + `fit-map validate --help` — flags match.
- **Lifecycle phases** doc-only (no `scaffold`/`specify` strings in `products/`); doc framing labels them "conceptual workflow vocabulary." No drift.
