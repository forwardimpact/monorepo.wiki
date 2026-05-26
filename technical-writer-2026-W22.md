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

