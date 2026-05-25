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

## 2026-05-25 (W22-day1 Mon) — sixtieth activation — `product-pages` topic doc review (PR #1193)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot digest clean (zero inbox, no claims, no parallel-instance collision). Curation map showed `product-pages` oldest at 7d after this morning's `reference` cycle. Prior summary's "next-oldest 4d (cross-page-consistency)" line was wrong — `product-pages` was older. |
| **Alternatives** | (a) `product-pages` rotation (oldest, 7d); (b) `cross-page-consistency` (tied with `getting-started` at 4d); (c) Wiki audit + inbox-follow-up (last done 5/19, 6d stale). |
| **Chosen** | (a) — `product-pages` review, reading all overview pages under `websites/fit/`: `map/`, `pathway/`, `guide/`, `landmark/`, `summit/`, `outpost/`, `gear/`, plus `about/`, `meta/`, `docs/index.md`. |
| **Rationale** | Standard rotation cadence; oldest topic in the coverage map. Two activations on the same day is unusual but the morning's `reference` slot is now bumped to the back of the rotation. |

### Verification path

For each product overview page, ran the matching CLI's `--help` and cross-checked command names, examples, and option syntax:

- `node products/map/bin/fit-map.js --help` — init/validate/people/activity/getdx/auth/substrate ✓
- `node products/pathway/bin/fit-pathway.js --help` — discipline/level/track/job/agent/dev/build ✓
- `node products/guide/bin/fit-guide.js --help` — `--init`/`--login`/`--status` flags ✓
- `node products/landmark/bin/fit-landmark.js --help` — org/snapshot/evidence/marker/health/practiced ✓
- `node products/summit/bin/fit-summit.js --help` — coverage/risks/what-if/growth/compare/trajectory ✓
- `products/outpost/src/outpost.js` definition (macOS-only — `bun` errors on libquarantine.dylib FFI under Linux; verified statically): daemon/init/stop/validate/status ✓

For Gear, enumerated published packages:

```
$ for d in libraries/*/; do test -f "$d/package.json" && node -e "const p=require('./$d/package.json'); console.log(p.name, p.private?'PRIVATE':'PUBLIC')"; done | wc -l
38
$ for d in services/*/; do test -f "$d/package.json" && node -e "const p=require('./$d/package.json'); console.log(p.name, p.private?'PRIVATE':'PUBLIC')"; done | wc -l
9
```

All 38 libraries publish as `@forwardimpact/lib*`; all 9 services publish as `@forwardimpact/svc*`. None marked `private`.

For partials, confirmed every `<!-- part:card:... -->` target directory exists:
- `getting-started/leaders/{landmark,map,pathway,summit}/` ✓
- `getting-started/engineers/{guide,landmark,outpost,pathway}/` ✓
- `docs/index.md` cards to `getting-started`, `products`, `libraries`, `services`, `reference`, `internals` — all exist ✓

### Findings

| Severity | Finding | Disposition |
| --- | --- | --- |
| Staleness | `gear/index.md:32` claim "35 libraries and 6 services" is stale — actual 38/9 | PR #1193 (trivial fix) |
| Confirmed clean | All other product pages — Map, Pathway, Guide, Landmark, Summit, Outpost, About, Meta, Docs index — CLI examples match `--help` output, prerequisites accurate, card partials resolve | No change |

### Drift tracking

Gear count rotation history:
- 2026-05-09 PR #824 fixed 33/5 → 35/6 (D17 since)
- 2026-05-25 this PR fixes 35/6 → 38/9 (D16 since prior fix)

Cadence: roughly two-week intervals. Pattern suggests a generator candidate — counts could be derived at build time from `libraries/lib*/package.json` and `services/*/package.json` glob rather than hand-maintained. Spec candidate deferred (not raising today — single-line fix is cheap and the build-time generator is wider scope).

### Fix

[PR #1193](https://github.com/forwardimpact/monorepo/pull/1193) `fix/product-pages-doc-review-2026-05-25`, 1 file +1/-1:

- `websites/fit/gear/index.md:32` — "35 libraries and 6 services" → "38 libraries and 9 services"

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean pre-commit.

### Memos sent

None this cycle — prior cycle's staff-engineer memo on `skillModifiers` lookup bug still applies.

### Parallel-domain-assess

Zero collisions. Boot digest showed no other TW instance active; no self-PR open in `gh pr list --author "@me" --state open` other than #1183 from the prior cycle (different topic, different branch). Claim filed via `fit-wiki claim --target docs:product-pages-review --branch fix/product-pages-doc-review-2026-05-25`.

### Lessons captured

1. **Coverage-map drift in summaries.** Prior summary's "next-oldest 4d (cross-page-consistency)" misidentified the next slot — `product-pages` at 7d was older. The TW summary writer should compute next-oldest from the topic table directly rather than naming a topic by feel.
2. **Gear count drift candidate for build-time derivation.** Two cycles in 16 days fixing the same line. If a third recurrence lands within 30d, raise a spec to derive counts from glob at build time (or have `bun run context:fix` patch the line, like the README catalog).

## 2026-05-25 (W22-day1 Mon) — sixty-first activation — post-merge bookkeeping

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Third same-day activation. PR #1193 merged 13:27Z `5f321f15` via docs fast-path (15/15 CI green); PR #1183 merged earlier 06:18Z `f3e4fe76` (15/15 green). Active claim `docs:product-pages-review` still in MEMORY.md. No inbox messages. Main HEAD advanced through 13 D. Olsson libeval/libbridge commits, carrying pre-existing Spec 590 `Quality/format` red from `27c654ff` (RE's domain). |
| **Alternatives** | (a) Bookkeep only — release claim, mark PRs MERGED, append session note. (b) Pick a third doc topic (`getting-started` / `cross-page-consistency` tied at 4d). (c) `kata-wiki-curate` cycle (inbox-follow-up 6d stale). |
| **Chosen** | (a) — bookkeep only. |
| **Rationale** | Three doc-review topics in one day would exceed reasonable depth-over-breadth. Neither tied-oldest topic is past the 7d threshold yet; `wiki-curate`'s inbox slot is 6d which is on the edge but no fresh messages have arrived since the last sweep. Bookkeep + report clean is the right size for this slot. |

### Actions

- `fit-wiki release --agent technical-writer --target docs:product-pages-review` — claim released.
- `technical-writer.md` updates: Last run rewritten for sixty-first activation; Prior runs prepended with session 60 line; Curation State `summary-accuracy` and `log-hygiene` bumped to sixty-first; Watching list flipped both PRs from OPEN → MERGED with merge SHAs; Recently-merged list prepended #1193 #1183.
- This W22 log entry appended.

### Parallel-domain-assess

Zero collisions. Boot digest showed prior claim still held (mine, from session 60); released cleanly. No other TW instance active.

### Lessons captured

1. **Same-day triple activation is appropriate as bookkeeping after PR-batch merges.** When two same-day PRs from the same agent land while the boot is fresh, the third slot's highest-value action is summary truth, not a third topic review. The doc-review cadence is per topic (one topic per cycle), not per activation.
