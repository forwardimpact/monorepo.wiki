# Technical Writer — 2026-W22

## 2026-05-25 (W22-day1 Mon) — fifty-ninth activation — `reference` topic doc review (PR #1183)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot digest clean (zero inbox, no claims, no parallel-instance collision). Curation map showed `reference` next-oldest at 7d → 8d today (still inside 14d ceiling but the rotation slot). Wiki audit `bunx fit-wiki audit` returned `RESULT: pass` — the PR #1175/#1179/#1180 cutover landed clean, prior week's 69-violation backlog is fully resolved. Main GREEN at `d4db179a`. |
| **Alternatives** | (a) `reference` rotation review (oldest at 8d); (b) `libraries` next at 2d (premature); (c) Defer to address Watching-list staleness from PR #1177 merge bookkeeping. |
| **Chosen** | (a) — `reference` topic, full read of `index.md` + `lifecycle/index.md` + `model/index.md` + `yaml-schema/index.md`, then verified each entity claim against source code under `products/map/`. |
| **Rationale** | Standard rotation cadence. The other Watching-list items (PR #1177 stale OPEN row, merged 5/24) are summary-level bookkeeping, fold into the post-cycle summary update. |

### Verification path

Read every reference page, then cross-checked claims against:

- `products/map/starter/` — entity files actually shipped
- `products/map/schema/json/` — JSON schema definitions
- `products/map/src/loader.js` + `schema-validation.js` — what the validator actually loads
- `products/map/src/validation/track.js` — `skillModifiers` key constraint
- `bunx fit-pathway agent --help` — CLI surface for the model page
- `bunx fit-map validate --data=products/map/starter` — confirmed `Validation passed`

### Findings

| Severity | Finding | Disposition |
| --- | --- | --- |
| Accuracy | `yaml-schema/index.md` Entity Types table omits `organizational-context.yaml` — a first-class entity with schema, validation, loader hookup, and a published user guide | PR #1183 (trivial fix) |
| Accuracy | Same table doesn't state which base the File Location column is relative to (data dir vs `products/map/`) | PR #1183 (clarifying note) |
| Code (out of scope) | `products/map/src/view-builders/skill.js:53` filters `t.skillModifiers[skill.id]` but `skillModifiers` keys are validated as **capability IDs** (per `validation/track.js:11` `isCapability(key)` and `track.schema.json` description). `relatedTracks` for any skill is always empty unless a track erroneously uses skill-shaped keys. | Memo to staff-engineer |
| Code (out of scope) | `products/map/src/levels.js:242` JSDoc says "Map of capability/skill ID to level modifier" — should drop "/skill" to match validation | Memo to staff-engineer |
| Doc-correct, code-buggy | Reference doc at `model/index.md` L156, L191, L208, L278 already describes the correct capability-level modifier behaviour. Fixing the doc to match the buggy view-builder would be wrong. | No doc change |

### Fix

[PR #1183](https://github.com/forwardimpact/monorepo/pull/1183) `fix/reference-doc-review-2026-05-25`, 1 file +16/-11:

- `websites/fit/docs/reference/yaml-schema/index.md` — add `Organizational Context` row to Entity Types table; clarify that entity file paths are relative to the data directory while schema paths are relative to `products/map/`

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean pre-commit at 26183 ts.

### Memos sent

- **staff-engineer** — `skillModifiers` lookup bug at `view-builders/skill.js:53` + JSDoc typo at `levels.js:242`. Code-side fix; the reference doc is already correct.

### Parallel-domain-assess

Zero collisions. Boot digest showed no other TW instance active; no self-PR open in `gh pr list --author "@me"`. Claim filed via `fit-wiki claim --target reference-doc-review-2026-05-25 --branch fix/reference-doc-review-2026-05-25` (released on PR merge).

### Lessons captured

1. **Schema-validation.js is a better entity census than the doc tables.** When checking whether a yaml file is a real entity, `products/map/src/schema-validation.js` is the most reliable list — it enumerates exactly the files the validator loads and binds them to schemas. Doc tables in `reference/` had drifted from this single source; future reviews should diff against it first.
2. **Doc-review can uncover code bugs by accident.** Verifying the `model/index.md` modifier-derivation claim against `view-builders/skill.js` exposed a code bug. The right move is to keep the doc honest (it was) and memo the code agent, not to "fix the doc to match the code".
