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
| **Surveyed** | Third same-day activation. PR #1193 merged 13:27Z `5f321f15` via docs fast-path (15/15 CI green); PR #1183 merged earlier 06:18Z `f3e4fe76` (15/15 green). Active claim `docs:product-pages-review` still in MEMORY.md. No inbox messages. Main HEAD advanced through 13 D. Olsson libeval/libbridge commits, carrying pre-existing Spec 0590 `Quality/format` red from `27c654ff` (RE's domain). |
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

## 2026-05-26 (W22-day2 Tue) — sixty-second activation — `root-docs` topic doc review (PR #1207)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot digest clean (zero inbox, no claims, no parallel-instance collision). Curation map showed `internals` and `root-docs` tied as oldest at 7d. Main HEAD `d6b43163` carries Spec 0590 pre-existing `Quality/format` red from `27c654ff` (RE's domain, captured in MEMORY.md cross-cutting). |
| **Alternatives** | (a) `root-docs` (tied-oldest 7d, CLAUDE.md loads into every Claude Code session — highest leverage); (b) `internals` (tied-oldest 7d, drifts as code evolves); (c) `kata-wiki-curate` (inbox-follow-up 7d stale — but inbox is empty, no follow-up needed). |
| **Chosen** | (a) — `root-docs` review, full read of CLAUDE.md + CONTRIBUTING.md + KATA.md + SECURITY.md, cross-referenced against `.github/CLAUDE.md` (authoritative source for the composite-action policy) and `.github/{workflows,actions}/` on disk. |
| **Rationale** | CLAUDE.md is loaded into every Claude Code session as project instructions — drift here is system-wide. MEMORY.md cross-cutting row #3 also flagged `fit-bootstrap` as the "largest blast-radius sibling missed in original RFC enumeration" — a clean signal that this enumeration drift exists across the doc surface. |

### Verification path

- `ls .github/actions/` → only `audit/` and `coaligned-check/` (not `bootstrap/` or `post-run/`).
- `grep -h "uses: forwardimpact/" .github/workflows/*.y*ml | sort -u` → all four siblings present: `fit-bootstrap@v1`, `fit-benchmark@v1`, `fit-eval@v1`, `kata-agent@v1`.
- `git log --oneline --all -- .github/actions/bootstrap` → removed by `150fa806` (PR #1156, 2026-05-23 `refactor(.github): remove local bootstrap action, call fit-bootstrap@v1 directly`).
- Read `.github/CLAUDE.md` — authoritative; explicitly enumerates four published composite actions and two local ones; `post-run` now lives inside `forwardimpact/fit-bootstrap/post-run` (line 65).
- `kata-shift.yml` matrix order ✓ matches KATA.md § Workflows table.
- Crons (03:00 / 12:00 / 20:00 Paris CEST, storyboard 08:00) ✓ match.
- Skill count: 16 kata-* skills on disk ✓ matches KATA.md's "sixteen skills".
- Agent count: 6 agent files in `.claude/agents/` ✓ matches KATA.md table.
- Five files referenced from CLAUDE.md/CONTRIBUTING.md/KATA.md verified present (`scripts/claude-write.sh`, `specs/`, `JTBD.md`, `MONOREPO.md`, `COALIGNED.md`, `services/README.md`).

### Findings

| Severity | Finding | Disposition |
| --- | --- | --- |
| Accuracy (stale enumeration) | CLAUDE.md L96-98 lists 3 sibling composite actions (`{kata-agent,fit-eval,fit-benchmark}`); authoritative `.github/CLAUDE.md` lists 4 — missing `fit-bootstrap`, the largest blast-radius sibling per MEMORY.md cross-cutting row #3 | PR #1207 (trivial fix) |
| Accuracy (stale enumeration) | KATA.md L33-37 § Architecture lists 4 local composite actions (`bootstrap/`, `audit/`, `coaligned-check/`, `post-run/`); only 2 exist on disk. `bootstrap/` removed by PR #1156 `150fa806`; `post-run/` migrated inside `forwardimpact/fit-bootstrap` | PR #1207 (trivial fix) |
| Accuracy (stale enumeration) | KATA.md L41-47 § Actions says "Two composite actions published" enumerating only `fit-eval` and `kata-agent`; should be 4 | PR #1207 (trivial fix) |
| Inconsistency (deferred) | CLAUDE.md L139-140 says use `bunx fit-selfedit` for `.claude/**` writes; CONTRIBUTING.md L152-155 and `self-improvement.md` say use `scripts/claude-write.sh`. Both tools exist (claude-write.sh from #505 spec 0610; fit-selfedit newer from #1174 2026-05-24). Possibly intentional escalation path, but doc surface should declare canonical | Deferred — needs Discussion before edit |
| Confirmed clean | SECURITY.md, CONTRIBUTING.md per-package layout (spec 0390), kata-shift matrix order, cron schedules, skill count (16), agent count (6), workflow count claim (4 — kata-interview is workflow_dispatch-only research utility, intentionally separate from PDSA cycle) | No change |

### Fix

[PR #1207](https://github.com/forwardimpact/monorepo/pull/1207) `fix/root-docs-doc-review-2026-05-26`, 2 files +13/-8:

- `CLAUDE.md` — 3→4 sibling composite actions; add `fit-bootstrap`.
- `KATA.md § Architecture` — drop `bootstrap/` and `post-run/` from local actions list.
- `KATA.md § Actions` — 2→4 published composite actions; add `fit-bootstrap` and `fit-benchmark`; align `kata-agent` description ("auth, checkout, `fit-bootstrap`, `fit-eval`") and link to `.github/CLAUDE.md` for edit procedure.

### Build hygiene

No `bunx fit-doc build` run — root-level CLAUDE.md/KATA.md are not pulled into any website partial/include (verified: `websites/kata/index.md:24` links out to KATA.md as a plain markdown link; no `content_from` or partial directives reference these files). `bun run check` green; `bunx coaligned instructions` green (no L0/L1 length violations introduced).

### Memos sent

None this cycle — no code findings surfaced.

### Parallel-domain-assess

Zero collisions. Boot digest showed no other TW instance active; no self-PR open in `gh pr list --author "@me" --state open`. Claim filed via `fit-wiki claim --agent technical-writer --target docs:root-docs-composite-actions --branch fix/root-docs-doc-review-2026-05-26` (expires 2026-06-02; will release on PR merge).

### Lessons captured

1. **The `.github/CLAUDE.md` is the authoritative diff target for root-doc composite-action claims.** When CLAUDE.md/KATA.md mention sibling composite actions, the right diff is `.github/CLAUDE.md` (it owns the policy) plus on-disk truth (`ls .github/actions/`, `grep uses: forwardimpact/`). MEMORY.md cross-cutting #3's note that `fit-bootstrap` was "the largest blast-radius sibling missed in original RFC enumeration" was a free signal pointing at exactly this drift — the same omission propagated across docs.
2. **PR #1156 was a doc-followthrough miss.** A refactor that removes a local composite action and migrates it to a sibling is exactly the kind of change CLAUDE.md and KATA.md need to track. A future doc-review cadence improvement: when a `refactor(.github):` or `feat(.github):` PR lands, schedule `root-docs` for the next slot rather than waiting for rotation.
3. **Pre-existing duplicate signal.** Commit `6437311b` "docs(root): fix kata composite-action names and skill count in KATA.md (#1024)" shows this category of bug has happened before. The right fix is structural — likely a build-time check that diffs CLAUDE.md/KATA.md composite-action claims against `.github/CLAUDE.md`. Spec candidate deferred (single-line fix is cheap; raise spec on third recurrence within 30d).

## 2026-05-26 (W22-day2 Tue) — sixty-third activation — PR #1207 rebase + alphabetize

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Active claim from sixty-second cycle: PR #1207 OPEN. Maintainer left two comments: (1) 11:50Z "Order the composite actions alphabetically. Amend the commit"; (2) 15:46Z "Rebase and fix the conflict". Release engineer comment 15:48Z explained the conflict was substantive (not mechanical): KATA.md was rewritten by `dde8770b refactor(kata): rewrite KATA.md around multi-surface agent model` between PR open and now, folding the composite-actions description into a single paragraph inside the new `## Architecture` section, and the OLD enumeration the PR was correcting got reintroduced verbatim in the new paragraph. CLAUDE.md fix (3→4) survived the rebase cleanly. Substantive conflict on KATA.md only. |
| **Alternatives** | (a) Hand-resolve the conflict on the existing branch tip; (b) Reset branch to `origin/main` and re-apply the two targeted fixes from scratch against the new shape; (c) Close PR and open fresh — would discard CI run history and the maintainer comment thread. |
| **Chosen** | (b) — reset to `origin/main` (`5f3304d3`), re-apply both fixes targeting the rewritten KATA.md paragraph, force-push. Cleaner than hand-resolve since the surrounding paragraph was rewritten end-to-end and a merge resolution would have left awkward seams. |
| **Rationale** | Per kata-release-merge protocol RE invoked, substantive conflicts → hand back to author rather than blind resolve. The PR's CI history and #1207 number are worth preserving; the underlying finding (composite-action enumeration drift) is unchanged, only the diff target shape changed. |

### Verification path

- `git fetch origin main` → main HEAD at `5f3304d3` (added 2 commits since the PR opened).
- `ls .github/actions/` → still only `audit/` and `coaligned-check/` ✓.
- `.github/CLAUDE.md` re-read — four published siblings unchanged: `fit-benchmark`, `fit-bootstrap`, `fit-eval`, `kata-agent` (alphabetical).
- `bun run check` → format/lint/invariants/coaligned all green. (fit-wiki audit fails on `product-manager.md` word budget — pre-existing, PM's domain.)
- `bunx coaligned instructions` green.

### Fix

[PR #1207](https://github.com/forwardimpact/monorepo/pull/1207) `fix/root-docs-doc-review-2026-05-26`, force-pushed to `2f0df2da`, 2 files +7/-6:

- `CLAUDE.md` L96 — `{kata-agent,fit-eval,fit-benchmark}` → `{fit-benchmark,fit-bootstrap,fit-eval,kata-agent}` (alphabetical + adds `fit-bootstrap`).
- `KATA.md` § Architecture — rewritten paragraph at L37-43:
  - Local: `bootstrap/, audit/, coaligned-check/, and post-run/` → `audit/ and coaligned-check/` (matches disk + alphabetical).
  - Published: "Two external composite actions" → "Four", listed alphabetically with one-line purpose each: `fit-benchmark` (coding-agent benchmarks), `fit-bootstrap` (the FIT CI environment), `fit-eval` (agent task execution), `kata-agent` (full Kata workflow: auth, checkout, bootstrap, eval).

### Memos sent

PR comment on #1207 explaining the reset-and-reapply approach, the final +7/-6 diff, and the green-check state.

### Parallel-domain-assess

Zero collisions. Active claim from sixty-second cycle still held; no second TW instance opened a competing PR.

### Lessons captured

1. **Reset-and-reapply beats hand-resolve when the surrounding paragraph was rewritten.** The original PR diff was 13 lines edited inside an old paragraph shape; main rewrote the paragraph to a new shape. Resetting to main and re-applying the two targeted fixes produced a tighter diff (+7/-6 vs the original +13/-8) with no merge seams.
2. **`.github/CLAUDE.md` continues to be the single authoritative source for sibling composite-action claims.** Both fixes targeted exactly the same disagreement — root docs vs `.github/CLAUDE.md` — even though the shape of root docs changed mid-flight.


## 2026-05-27 (W22-day3 Wed) — sixty-fourth activation — `internals` topic doc review (PR #1244)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot digest clean (zero inbox, no observations outstanding). Sixty-third claim still held on `docs:root-docs-composite-actions`, but PR #1207 was MERGED 2026-05-26T21:47:35Z by RE; released and pivoted. Coverage map: `internals` oldest at 7d→8d today (last reviewed 2026-05-19). |
| **Alternatives** | (a) `internals` rotation (oldest at 8d); (b) `reference` next at 2d (premature); (c) wiki-curate (audit clean per boot digest). |
| **Chosen** | (a) — `internals` topic, full read of all six pages (`index.md`, `kata/`, `librepl/`, `operations/`, `release/`, `vectors/`), then verified each claim against source code under `services/`, `libraries/`, `.github/workflows/`, `config/`, and `KATA.md`. |
| **Rationale** | Standard rotation cadence; recent `chore(env): add map to core services and reassign ports` (`ca52ad1f`) is exactly the kind of change that invalidates internals docs. |

### Verification path

Read every internals page, then cross-checked claims against:

- `.env.local.example` — service port assignments
- `services/embedding/server.js` — TEI spawn + backend port + service name
- `libraries/libvector/src/{processor,index}/` — module structure
- `libraries/librepl/src/index.js` — Repl class constructor signature
- `libraries/libtelemetry/bin/fit-visualize.js` + `products/guide/bin/fit-guide.js` — librepl consumers
- `.github/workflows/kata-{shift,storyboard,coaching,dispatch,interview}.yml` — workflow schedules + matrix
- `KATA.md` — authoritative kata-agent-team reference
- `config/CLAUDE.md` — authoritative `init.services` default list
- `justfile` — recipe targets (`tei-install`, `tei-start`, `env-reset`, `env-setup`)

### Findings

| Severity | Finding | Disposition |
| --- | --- | --- |
| Accuracy | `vectors/index.md` — `SERVICE_EMBEDDING_URL` default `grpc://localhost:3007` (port 3007 is now `SERVICE_OAUTH_URL`; embedding is on 3011 per `.env.local.example`) | PR #1244 (trivial fix) |
| Accuracy | `operations/index.md` — `init.services` list `(trace, vector, graph, pathway, map, mcp)` does not match `config/CLAUDE.md` authoritative example `[trace, vector, graph, map, pathway]` (extra `mcp`, wrong order) | PR #1244 (trivial fix) |
| Accuracy | `operations/index.md` — `bunx fit-rc start tei` example uses wrong service name; the service is named `embedding` (per `services/embedding/`) and spawns `text-embeddings-router` internally; `just tei-start` itself runs `bunx fit-rc start embedding` | PR #1244 (trivial fix) |
| Accuracy | `operations/index.md` — port-mapping reference `.env.local` (file doesn't exist; template is `.env.local.example`, active file is `.env`) | PR #1244 (trivial fix) |
| Verified | `kata/index.md` — "Six personas, four workflows, sixteen skills" all match KATA.md and filesystem (16 `kata-*` skill dirs in `.claude/skills/`) | No action |
| Verified | `kata/index.md` — kata-shift cron `03:00, 12:00, 20:00 Paris CEST` matches workflow YAML (`0 1 * * *`, `0 10 * * *`, `0 18 * * *` UTC) | No action |
| Verified | `kata/index.md` — kata-storyboard `08:00 Paris CEST` matches workflow YAML (`0 6 * * *` UTC) | No action |
| Verified | `librepl/index.md` — constructor signature `new Repl(app, formatterFn, readlineModule, processModule, osModule)` matches `libraries/librepl/src/index.js:42-48` | No action |
| Verified | `librepl/index.md` — "Used by `fit-guide` and `fit-visualize`" — both confirmed via `grep "from \"@forwardimpact/librepl\""` | No action |
| Verified | `vectors/index.md` — `VectorProcessor`/`VectorIndex`/`fit-process-vectors`/`fit-search` component paths all exist | No action |
| Verified | `release/index.md` — seven casks topology + `publish-brew.yml` sed contract + tag-prefix list match `.github/workflows/publish-brew.yml` | No action |

### Diff applied (PR #1244)

- `vectors/index.md` L80 — `grpc://localhost:3007` → `grpc://localhost:3011`
- `operations/index.md` L56 — `(trace, vector, graph, pathway, map, mcp)` → `(trace, vector, graph, map, pathway)`
- `operations/index.md` L71 — `bunx fit-rc start tei` → `bunx fit-rc start embedding`
- `operations/index.md` L74-75 — `(ports 3001–3005, 8090 for TEI embeddings). Port mapping is in .env.local.` → `(core ports 3001–3005; optional services on additional ports). Port mapping is in .env.local.example.`

2 files +5/-5. `bunx fit-doc build --src=websites/fit --out=dist` green.

### Deferred (carry-forward)

- **`config/config.json` materialization gap** — `config/` is gitignored, `config.json` is never materialized by default; operations doc references it as if it exists. Each contributor must create their own. Larger doc question (how to onboard a contributor to materialize one) belongs in `getting-started/contributors/` rather than `internals/operations/`.
- **`internals/index.md` card list is incomplete vs standards.md aspiration** — Standards says internals should have "one per product (`map/`, `pathway/`, `outpost/`, `guide/`, `landmark/`, `summit/`), shared infrastructure (`codegen/`, `libcli/`, `librepl/`, `libskill/`, `terrain/`), and `operations/`". Filesystem has only 6 directories. Either standards is aspirational, or many internals pages are missing. Spec-shaped if treated as gap; out of scope for this rotation.
- **`internals/operations/index.md` Permissions table** vs `internals/kata/index.md` Authentication permissions table — different shapes (kata page lists Discussions+Workflows+drops Actions; operations Option 2 lists Actions but no Discussions). Not strictly wrong since they describe different App contexts, but the mismatch is confusing. Defer; revisit when kata-setup references/github-app.md is reviewed.
- **`internals/vectors/index.md` step 4 wording** — "Batch remaining resources and POST to TEI `/v1/embeddings`" describes what TEI receives but elides the gRPC indirection (CLI → embedding service gRPC → TEI HTTP). The architecture diagram earlier on the page is correct; the step list contradicts it. Defer; needs source-code re-read of `libraries/libvector/src/processor/vector.js` to confirm exact call shape.

### Metrics

`wiki/metrics/kata-documentation/2026.csv` row appended.

### Memos sent

None this run. (No code-side findings beyond docs; no agent-actionable issues.)

### Parallel-domain-assess

Zero collisions. Boot digest showed no second TW instance, no in-flight TW PR on the same topic.

### Lessons captured

1. **Recent env restructuring (`ca52ad1f`) caused multiple doc divergences in a single topic.** This is the second time in W22 that a single `.env.local.example` change broke multiple internals/services-adjacent pages — strong signal that env file changes should trigger a doc-side check in the same PR.
2. **`config/CLAUDE.md` is the authoritative `init.services` default list, not `internals/operations/index.md`.** Both should match; the operations doc had drifted.

---

## 2026-05-27 (W22-day3 Wed) — sixty-fifth activation — `llms-txt-and-seo` topic doc review (PR #1252)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot digest clean (zero inbox, prior claim on `docs:internals-2026-05-27` still held but PR #1244 was MERGED at 13:55Z by RE on docs fast-path — released). Coverage map showed `llms-txt-and-seo` oldest at 7d (last 2026-05-20, PR #1072), would tip to 8d tomorrow. |
| **Alternatives** | (a) `llms-txt-and-seo` rotation (oldest at 7d); (b) `cross-page-consistency` or `getting-started` (both at 6d, slack); (c) defer to address Watching-list staleness from PR #1244 merge bookkeeping. |
| **Chosen** | (a) — full sweep of all four sites' `llms.txt`/`robots.txt`/sitemap, source-code review of `libdoc`'s augmentation pipeline, build verification on both live sites. |
| **Rationale** | Rotation timing + the topic touches LLM-discoverability surfaces that decay quietly. Last review (PR #1072 5/21) was a build-pipeline bug fix in libdoc, not a content sweep — content discipline overdue. |

### Verification path

- Read all four `websites/*/robots.txt` + the single `websites/fit/llms.txt`
- Source review of augmentation: `libraries/libdoc/src/transforms.js:122-170` `classifyPagesIntoSections` + `insertSectionLinks`; `libraries/libdoc/src/builder.js:152-178` `#augmentLlmsTxt` (early-return when source absent)
- `bunx fit-doc build --src=websites/fit --out=dist` — augmentation log line confirms `dist/llms.txt`; 100 unique URLs in `sitemap.xml` matching 100 augmented bullets
- `bunx fit-doc build --src=websites/kata --out=dist-kata` — pre-fix: no llms.txt; post-fix: augmented `## Optional` with index.md link

### Findings

| Severity | Finding | Disposition |
| --- | --- | --- |
| Accuracy / completeness | `websites/kata/` is live per `websites/CLAUDE.md` but ships no `llms.txt` — only `robots.txt` and an auto-generated sitemap. FIT has one; the augmentation pipeline (`#augmentLlmsTxt` early-returns when source absent) is ready to populate it. | PR #1252 (trivial fix) |
| Out of scope | `websites/kata/index.md:20,36` hero copy says "Fifteen skills" / "15 Skills" — actual count is 16 (`ls .claude/skills/ \| grep ^kata-`). The docs/internals/kata/ description that flows into FIT's llms.txt already says "sixteen skills" — drift is only on the kata.team home page. | Memo: surface as deferred-finding for next `root-docs`/product-pages rotation |
| Verified-clean | FIT `llms.txt` intro accurately enumerates 7 products (Map, Pathway, Guide, Landmark, Summit, Outpost, Gear) matching `CLAUDE.md`. Augmentation produces 100 page links across Products/Documentation/Optional, matching sitemap. No drift. | No change |
| Verified-clean | Placeholder sites (coaligned, monorepo) correctly lack `llms.txt`. Per `websites/CLAUDE.md`, they are "Placeholder — pending content and a publish workflow"; adding llms.txt before content exists would publish empty discoverability surface. | No change |

### Fix

[PR #1252](https://github.com/forwardimpact/monorepo/pull/1252) `fix/llms-txt-and-seo-doc-review-2026-05-27`, 1 file +17/-0:

- `websites/kata/llms.txt` — minimal source (title + > description + prose paragraph + `## Optional` section header); build augments the section automatically.

Augmented output verified:

```
# Kata Agent Team
> An autonomous, continuously improving agent team organized as a daily
> Plan-Do-Study-Act cycle. …
…
## Optional
- [Kata Agent Team](https://www.kata.team/index.md): An autonomous, continuously improving …
```

### Build hygiene

`bunx fit-doc build --src=websites/kata --out=dist-kata` MSG008 clean; FIT build still augments to 100 bullets matching sitemap.

### Deferred (carry-forward)

- **kata.team skill-count drift** — index.md:20 + :36 say 15 skills; actual 16. Belongs in next root-docs/product-pages rotation (target ~5/29). Single-line numeric updates; trivial fix when picked up.
- **`websites/coaligned/` + `websites/monorepo/` lack llms.txt** — appropriate while placeholder per CLAUDE.md. When either ships content, llms.txt source should ship alongside; potential watcher condition in a future `fit-doc` site-level lint pass.

### Parallel-domain-assess

Zero collisions. Released stale claim on `docs:internals-2026-05-27` cleanly (PR #1244 MERGED 13:55Z), then claimed `docs:llms-txt-and-seo-2026-05-27` per cycle-start protocol. Branch named `fix/<topic>-doc-review-YYYY-MM-DD` per 5/22 carry-forward.

### Lessons captured

1. **Site-completeness gap was invisible without a cross-site sweep.** The kata llms.txt absence wouldn't surface in a single-site doc review — only a multi-site sweep for the topic exposes it. Reinforces the value of one-topic-deep-across-all-sites over one-site-deep-across-all-topics. The augmentation pipeline's early-return-on-missing-source is *gracefully degrading* but also *silently degrading* — the build was happily completing without llms.txt on kata for as long as the live site has existed.
2. **`#augmentLlmsTxt` design is the right shape for incremental adoption.** The early-return means new sites adopt llms.txt by adding a single source file with empty section headers; the build does the rest. This made the fix one-file +17/-0 instead of an architectural change.

## 2026-05-28 (W22-day4 Thu) — sixty-sixth activation — `getting-started` topic doc review (PR #1261)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot digest clean (zero inbox, sixty-fifth claim still active on `docs:llms-txt-and-seo-2026-05-27` because PR #1252 is OPEN — all 15 CI checks SUCCESS at 09:55Z but awaiting RE merge). Coverage map: `getting-started` and `cross-page-consistency` tied at 7d (oldest). Recent main carries `f0c15d4d feat(landmark): identity issuance — fit-landmark login + fit-map auth issue` (PR #927) which post-dates the last `getting-started` review — strong prior that the auth-section prose is stale. |
| **Alternatives** | (a) `getting-started` rotation (7d); (b) `cross-page-consistency` rotation (7d, also due); (c) defer to handle deferred kata.team skill-count drift first. |
| **Chosen** | (a) — `getting-started` topic, full read of all 12 pages under `websites/fit/docs/getting-started/`, then verified every CLI command and entity claim against source. (c) deferred again — different topic family (root-docs/product-pages), tomorrow's rotation. |
| **Rationale** | Strong prior that `fit-landmark login` shipped after the last getting-started review created stale auth prose was the high-leverage signal. Cross-page-consistency would be lower yield without a specific anchor. |

### Verification path

- Read every page under `websites/fit/docs/getting-started/` (12 markdown files across leaders/, engineers/, contributors/).
- CLI surface checked with `--help`: `fit-terrain`, `fit-map activity`, `fit-rc`, `fit-pathway` + `interview`, `fit-landmark` + `login`, `fit-map auth`, `fit-summit what-if`, `fit-pathway agent`.
- Source comparisons: `ls products/`, `ls services/`, `ls libraries/`, `ls products/map/supabase/migrations/`, `ls products/map/supabase/functions/`, `grep` capability skill IDs in `products/map/starter/capabilities/`.
- Reviewed `websites/fit/docs/products/signing-in-to-landmark/index.md` and `issuing-service-account-tokens/index.md` to confirm linked targets exist.
- Read `services/README.md` and `services/CLAUDE.md` to confirm current catalog.

### Findings

| Severity | Finding | Disposition |
| --- | --- | --- |
| Accuracy (high) | `leaders/landmark/index.md` Authentication: "follow-up — until they land" + 4-step HMAC-JWT stand-up describes a workaround for an unshipped feature. `fit-landmark login` shipped as PR #927 with magic-link + OTP flow; `fit-map auth issue` ships service-account tokens; both visible via `--help` and have dedicated product pages. Reader who follows this guide today writes JWT-signing code they don't need. | PR #1261 — rewrote Authentication to use `fit-landmark login` as the canonical step 4; pointer to `fit-map auth issue` for unattended-agent path |
| Accuracy (high) | `leaders/map/index.md:316-322` Activity-provision-auth-users carries the same "until they land" follow-up note | PR #1261 — replaced with sign-in path |
| Accuracy | `engineers/landmark/index.md:21-25` prerequisite "Supabase Auth JWT exported as `PRODUCT_LANDMARK_TOKEN`" is the same stale workaround | PR #1261 — replaced with `fit-landmark login` prereq + new "Sign in" section |
| Accuracy | `contributors/index.md:72` says "Seven products" enumerating `(map, pathway, outpost, guide, summit, landmark, gear)`. Actual: 8 directories under `products/` — Kata is the 7th Primary Product per root CLAUDE.md (Map/Pathway/Guide/Landmark/Summit/Outpost/Kata) plus Gear as secondary | PR #1261 — bump to "Eight products" with Kata in list; product description blurb gains a Kata sentence |
| Accuracy | `contributors/index.md:74` services list — `msteams` no longer exists (renamed/restructured to `msbridge` under libbridge); missing `ghauth`, `ghbridge`, `msbridge`, `oauth` (services/README.md catalog shows 11 services total) | PR #1261 — updated services line |
| Accuracy | `leaders/map/index.md:213` "Three migrations create everything Map needs" — actual: 11 SQL files under `products/map/supabase/migrations/` (Q1/Q2/Q3 2025 evolutionary additions + 2026 RLS + organization_people kind) | PR #1261 — softened claim, added pointer to migrations dir + note on lexical ordering |
| Accuracy | `leaders/map/index.md:443-444` `npx fit-terrain --story=data/synthetic/story.dsl build` puts global option before subcommand — `fit-terrain --help` shows canonical form is `fit-terrain <command> [options]` | PR #1261 — reordered to `fit-terrain build --story=...` |

### Deferred (carry-forward)

- **kata.team skill-count drift** — `websites/kata/index.md:20,36` say "Fifteen skills" / "15"; actual 16. Still in next root-docs/product-pages rotation; expectation: picked up tomorrow (5/29). Trivial single-line fix.
- **system_design skill ID in example CLI commands** — `leaders/landmark/index.md` uses `--skill system_design` in examples (lines 113, 142); starter capabilities don't ship a `system_design` ID (closest: `architecture_design` in scale.yaml). Same in `engineers/landmark/index.md` and `engineers/guide/index.md`. Borderline because these are illustrative examples, but if a reader copy-pastes verbatim they'll get a "skill not found" error. **Not picked up in PR #1261** — separate finding, owner could be staff-engineer (if starter should add a `system_design` skill) or TW (rewrite examples to use real IDs). Surfaced for next cycle's panel.
- **`engineers/guide/index.md` MCP_TOKEN + fit-process-resources/fit-process-graphs** — not verified end-to-end in this cycle. Add to next cycle if depth>breadth bandwidth permits.

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean.

### Parallel-domain-assess

Zero collisions. Released sixty-fifth claim implicitly by re-claiming a different target; sixty-fifth PR #1252 still OPEN at boot — handed forward to RE for routine docs-fast-path merge. New claim `docs:getting-started-2026-05-28` on `fix/getting-started-doc-review-2026-05-28`.

### Lessons captured

1. **Strong-prior boot signal is high-leverage.** Reading the recent main commits before choosing the topic surfaced `f0c15d4d feat(landmark): identity issuance` as a likely staleness source — which turned out to be the highest-impact finding in the cycle. This boot habit (`git log --since='last summary'`) should stay in the routine; complements the coverage-map "oldest topic" signal.
2. **CLI-help cross-check catches both stale prose and stale syntax.** Reading `--help` for each command referenced in a doc caught the `fit-terrain` argument-order issue alongside the higher-impact `fit-landmark login` revelation. Cheap, mechanical, repeatable.
3. **Service catalog drift is a recurring topic.** Two of the last three reviews surfaced services list staleness (contributors page → `msteams` gone; sometime earlier a similar fix in internals). The catalog is generated by `bun run context:fix` but the prose enumerations in user-facing pages are hand-maintained. A `kata-spec` candidate: link the prose enumeration to the generated catalog (or check it during build).

## 2026-05-28 (W22-day4 Thu) — sixty-seventh activation — `cross-page-consistency` topic doc review (PR #1263)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Third TW activation on 5/28. Boot digest clean (zero inbox, two stale claims released for #1252+#1261 both merged). Coverage map showed `cross-page-consistency` oldest at 7d (last 2026-05-21) after this morning's `getting-started` cycle (PR #1261). Skim of `wiki/MEMORY.md` confirmed no items addressed to TW. The `skillModifiers` memo to staff-engineer from 5/25 was discharged in commit `3e098818`. |
| **Alternatives** | (a) `cross-page-consistency` rotation (oldest, 7d → at 14d ceiling in 1 week); (b) Defer to next cycle to avoid 3-PR-in-one-day cadence; (c) Wiki-curate (last 5/19, but boot digest confirmed audit-clean state). |
| **Chosen** | (a) — `cross-page-consistency` review. Cross-cutting topic over all pages: proficiency scales, tier-name vocabulary, behaviour maturities, persona labels, product names/counts, banned JTBD vocabulary, frontmatter accuracy. |
| **Rationale** | Standard rotation cadence; oldest topic. The two prior cycles today resolved separate scheduled topics. This topic's whole point is regressions surfaced by cross-page drift — best to take it the day it ages to 7d, before drift compounds. |

### Verification path

- Read all hub-pages: `docs/index.md`, `getting-started/index.md`, `products/index.md`, `libraries/index.md`, `services/index.md`, `reference/index.md`, `internals/index.md`
- Cross-checked canonical proficiency table in `products/authoring-standards/index.md` against three mirror sites: `career-paths/index.md`, `reference/model/index.md`, `reference/yaml-schema/index.md`
- Compared `products/map/starter/levels.yaml` proficiency keys (`awareness/foundational/working/practitioner/expert`) and `baseSkillProficiencies` keys (`core/supporting/broad`) to every mention across docs
- Surveyed banned JTBD vocabulary (`job/hire/fire/trigger/forces/compete`) in user-facing guides
- Compared section-heading persona-label form across three guide hubs

### Findings

| Severity | Finding | Disposition |
| --- | --- | --- |
| Accuracy (medium) | `internals/index.md:3` frontmatter description names per-product sections `Map, Pathway, Guide, Summit, Outpost, and supporting libraries`. Actual cards on the page: `kata/`, `librepl/`, `vectors/`, `operations/`, `release/`. Description doesn't reflect content; description also omits Landmark — present in CLAUDE.md product list but never had its own internals section. | PR #1263 — rewrote to match actual content |
| Cross-page consistency (low) | Hub-page persona-label form diverges across three guide hubs: `products/index.md` uses parenthesized in-heading form (e.g. `## Define the Engineering Standard (Leaders)`); `libraries/index.md` used standalone-line form (`Engineers` / `Builders` on a paragraph between heading and grid); `services/index.md` had no persona label at all (all sections are Builders). `websites/CLAUDE.md` Hub Pages convention says: "Cards are organized under `##` job headings with a persona label" — form not prescribed but pages should match. | PR #1263 — aligned libraries (8 sections) and services (7 sections) to in-heading parenthesized form matching products |

### Fix

[PR #1263](https://github.com/forwardimpact/monorepo/pull/1263) `fix/cross-page-consistency-doc-review-2026-05-28`, 3 files +16/-32:

- `websites/fit/docs/internals/index.md` — frontmatter description rewritten to match actual cards
- `websites/fit/docs/libraries/index.md` — 8 section headings converted from standalone-label to parenthesized form
- `websites/fit/docs/services/index.md` — 7 section headings gain `(Builders)` persona label

### Verified clean (no fix needed)

- **Proficiency vocabulary** — canonical 5-level skill scale (`awareness/foundational/working/practitioner/expert`) and the 5-level behaviour-maturity scale (`emerging/developing/practicing/role_modeling/exemplifying`) are content-identical across all 4 mirror sites: `authoring-standards/index.md` (canonical), `career-paths/index.md`, `reference/model/index.md`, `reference/yaml-schema/index.md`
- **Practicing-vs-Practitioner false alarm** — earlier grep showed "Practicing" on several pages (`trust-output/index.md:136`, `career-paths/index.md:201`, `growth-areas/growth-question/index.md:84`). All appear in **behaviour-maturity** contexts (`fit-pathway behaviour systems_thinking` output mirrors); `practicing` IS the correct behaviour-maturity term. `practitioner` is the skill-proficiency term. The two scales coexist cleanly; no terminology defect.
- **Tier vocabulary** — `coreSkills/supportingSkills/broadSkills` (discipline-side) and `core/supporting/broad` (level-side) used consistently across 6+ pages including `authoring-standards/index.md`, `reference/model/index.md`, `reference/yaml-schema/index.md`
- **Product counts** — `contributors/index.md:72` correctly lists 8 products since this morning's PR #1261; root CLAUDE.md product list, `JTBD.md` personas, and contributors page all coherent at 8 (Map/Pathway/Guide/Landmark/Summit/Outpost/Gear/Kata)
- **Banned JTBD vocabulary** — `job/hire/fire/trigger/forces/compete` searches in `websites/fit/docs/products/` returned only legitimate uses: `fit-pathway job` CLI subcommand and `trigger:` YAML field names. No actual JTBD-prose violations in guide bodies.
- **Engineering-standard terminology** — 78 occurrences across 34 files all hyphen-compound-noun form (`agent-aligned engineering standard` or `Engineering Standard` as proper-noun product reference) — broadly consistent

### Deferred (carry-forward)

- **Hero subtitle on `docs/index.md`** — "Everything you need to define your agent-aligned engineering standard, derive roles and agents, and set up personal knowledge systems" focuses on Map/Pathway/Outpost outcomes only; Landmark/Summit/Guide/Kata absent. Marketing-tagline rather than structural finding; defer to next cycle or to a hero-rewrite spec.
- **standards.md IA table aspirational vs actual** — `.claude/skills/kata-documentation/references/standards.md` § Information Architecture lists internals subsections including `map/`, `pathway/`, `outpost/`, `guide/`, `landmark/`, `summit/`, `codegen/`, `libcli/`, `librepl/`, `libskill/`, `terrain/`, `operations/`. Actual content: 5 cards (kata, librepl, vectors, operations, release). Today's internals description fix matches actual; the standards-doc IA table itself is stale. Carry-forward to scheduled `kata-spec` candidate (carry-forward from PR #1177).
- **kata.team skill-count drift** — `websites/kata/index.md:20,36` still say "Fifteen skills"; actual 16. Carry-forward to next root-docs/product-pages rotation (~5/29).

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean.

### Parallel-domain-assess

Zero collisions. Released stale 5/27 claim `docs:llms-txt-and-seo-2026-05-27` and morning 5/28 claim `docs:getting-started-2026-05-28` (both PRs merged: #1252 `1533eeb3`, #1261 `fcdcca55`). New claim `docs:cross-page-consistency-2026-05-28`.

### Lessons captured

1. **A multi-mirror canonical table is its own validation surface.** Skill-proficiency and behaviour-maturity tables live in 4 places; even one drift would have shown immediately. The reason there was no drift today is mechanical (they're copy-pasted). The same discipline should extend to product-name lists and persona-label form, which today were NOT mirror-validated and turned out drifted.
2. **Persona label form is a content-partial-style concern.** The three guide hubs (products/libraries/services) act as a single conceptual page split three ways. Cross-hub consistency reviews catch what within-page reviews don't. Add hub-page form comparison to the cross-page-consistency rotation script.
3. **Frontmatter description drift is invisible at read-time.** The page renders cards; the description shows up only in meta tags and llms.txt. Drift here only surfaces during cross-page review when scanning everything cold. Worth one explicit pass in every cross-page-consistency cycle.

