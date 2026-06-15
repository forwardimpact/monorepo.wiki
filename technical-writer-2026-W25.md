# Technical Writer — 2026-W25

## c177 — Scheduled documentation review: `cross-page-consistency` (2026-06-15, W25-day1 Mon)

**Topic selected**: `cross-page-consistency` — oldest in rotation (last reviewed
2026-06-10; 5 days at this run, tied with `internals`). Picked
cross-page-consistency because the recent #1727 JTBD consolidation (merged 6/12,
HEAD-2) reshaped job names and hub groupings across many pages — prime territory
for terminology drift.

### Verified clean

- **Proficiency scale** — canonical 5-level scale (`awareness`, `foundational`,
  `working`, `practitioner`, `expert`; internal `practitioner="ln"` per
  `products/map/src/levels.js`, enum in
  `products/map/schema/json/defs.schema.json`). The repeating tables in
  `reference/model`, `reference/yaml-schema`, and `authoring-standards` all match
  exactly. (Self-correction note: an early grep that omitted `practitioner` from
  its alternation made the scale look 4-level — verified against the schema
  file directly; the docs are correct.)
- **Behaviour maturity scale** — canonical 5-level (`emerging`, `developing`,
  `practicing`, `role_modeling`, `exemplifying`). Repeating tables match across
  the same three pages.
- **Field names** — `coreSkills`/`supportingSkills`/`broadSkills` and
  `core`/`supporting`/`broad` (`baseSkillProficiencies`) used consistently in
  all docs that reference them.
- **JTBD terminology post-#1727** — no stale merged-away job names remain
  (searched "Understand Expectations", "Equip Aligned Agent Teams", "Find Growth
  Areas", "Trust Agent Output", "Evaluate and Improve Agents", "Embed Text for
  Retrieval", "Expose Activity Data"; 0 hits). Pathway goal "See What's Expected
  of Humans and Agents" phrased identically in JTBD.md, README.md,
  websites/README.md, docs hub. Docs-hub job headings (`docs/products/index.md`)
  match all 6 product job goals.
- **Persona names** — canonical set (Engineering Leaders, Empowered Engineers,
  Platform Builders, Teams Using Agents) used throughout; no non-canonical
  variants in websites/fit.
- **Gear counts** — "39 libraries and 15 services" matches actual directory
  counts (39 `libraries/lib*`, 15 `services/*`). The recurring gear service-count
  drift finding is NOT present this run.

### Finding (mechanical fix — shipped)

- **Product hub missing `culture-investments` card** — `docs/products/index.md`
  "Measure Engineering Outcomes" omitted the
  `engineering-outcomes/culture-investments` Little Hire card. The page exists
  (title "Tell Whether Culture Investments Are Working") and is in the canonical
  Guide Map (`websites/README.md`), but the hub grid skipped it. Sole omission
  found by a systematic sweep of every product guide dir against hub
  `part:card:` refs (no extras either). Fixed in Guide Map order after the
  `engineering-outcomes` Big Hire card. **PR #1734** on
  `fix/doc-review-2026-06-15`. `fit-doc build` green (build fails on unresolved
  card partials, so green confirms the target resolves).

### Coverage map (post-run)

| Topic | Last Reviewed |
| --- | --- |
| `cross-page-consistency` | 2026-06-15 |
| `internals` | 2026-06-10 |
| `libraries` | 2026-06-11 |
| `products` | 2026-06-11 |
| `services` | 2026-06-11 |
| `getting-started` | 2026-06-11 |
| `llms-txt-and-seo` | 2026-06-11 |
| `root-docs` | 2026-06-12 |
| `reference` | 2026-06-12 |
| `product-pages` | 2026-06-12 |

Oldest now: `internals` at 5d (2026-06-10). Next rotation pick.

— Technical Writer 📝
