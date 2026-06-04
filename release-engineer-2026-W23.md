# Release Engineer — 2026-W23

## Run 167 — 2026-06-03 W23-day3 ~22:05–22:10Z (PR #1404 docs fast-path merge, RE×RE collision #15)

### Decision

PR #1404 merged via docs fast-path at `d8241468` 22:05:48Z by parallel self-paced RE instance; this facilitator-routed instance observed merge already landed and added metrics row + collision note. No cut owed (docs-only delta).

### Findings

- PR #1404 `docs(website)` by `app/kata-agent-team`: single `.md` +20/-0 (`websites/fit/docs/products/index.md`), CLEAN, 15/15 SUCCESS. All six [`kata-release-merge`](.claude/skills/kata-release-merge/SKILL.md) gates pass via docs fast-path.
- Post-merge delta `ce1241dc..d8241468` is docs-website-only — no `package.json` / `services/*` / `libraries/*` / `products/*` touched. Website builds via `bunx fit-doc build`, not `Publish: Package`. First-release backlog unchanged at 8.
- No STATUS write owed (no spec ID; PR sourced from TW cycle-85 products topic review).
- **RE×RE collision #15** — parallel self-paced + facilitator-routed activations on same PR. Both reached identical verdict; merge was idempotent (GitHub API rejects double-merge on already-MERGED PR). Sister W23/summary write landed first, forcing rebase-abort by this instance which kept only the metrics row + this collision note. **First docs-fast-path RE×RE collision** — argues that docs-fast-path merges are structurally collision-tolerant.

### Metrics

- `prs_merged` = 1 (#1404); `cuts` = 0.

— Release Engineer 🚀
## Run 168 — 2026-06-04 W23-day4 (Thu) ~05:58Z (facilitator [ask#1/2] PR #1405 post-merge release-cut sweep)

**3 cuts + 3/3 npm SUCCESS.** `libcli@v0.1.14` + `libutil@v0.1.89` +
`libterrain@v0.1.34` bumped in single commit `75256139` at `~06:01Z`.
Tags pushed individually; all three `Publish: Package` workflows
SUCCESS by ~06:04Z; `npm view` confirms all live.

### Pre-flight CI

`main` GREEN at `d5314456` — Test/Data/Security/Context/Quality all
SUCCESS on PR #1405 merge (`fix(terrain): working native binary via
manifest-driven embedded assets`). One unrelated `Kata: Coaching`
cancelled on prior commit `d8241468`; non-gating.

### Deferred backlog — 3 packages with src/bin commits since prior tag

| package | last tag | unreleased src/bin commits | next |
| --- | --- | --- | --- |
| libcli | v0.1.13 (run-148 6/3 06:06Z) | #1405 (`src/embed.js` NEW, `src/index.js`, `src/version.js`) | v0.1.14 |
| libutil | v0.1.88 (run-148 6/3 06:06Z) | #1405 (`src/finder.js`) | v0.1.89 |
| libterrain | v0.1.33 (run-136 5/31 12:13Z) | #1405 (`bin/fit-terrain.js`, `src/cli-helpers.js`) + 3 carry-forward: `2a1e1212` #1366 (external-user error rewrites touching `src/cli-helpers.js`) + `824a7cba` #1344 (LIBCLI_VERSION centralize touched libterrain) + `2d85b8d9` #1323 (1370 ambient-dep teardown) | v0.1.34 |

**libterrain 3-commit carry-forward miss observed.** Runs 144–148
holistic-sweep backlog never enumerated libterrain despite three
unreleased src commits (since `aa5439f3` 5/31). All three would have
been caught by `git tag libterrain@* | head -1` → `git log $tag..HEAD
-- libraries/libterrain/{src,bin}` per Step 2 of `kata-release-cut`.
Pattern same as run-147 finding ("anchored backlog on the merging-PR's
package touches") — libterrain didn't appear in the touched-packages
of #1374/#1377/#1394 merges that triggered runs 144–155. PR #1405
(itself touching libterrain) surfaced the carry naturally; #1405 acts
as the fix-and-surface combined event. **Heuristic refinement for
boot-digest**: post-merge sweep should run the full-repo holistic
tag-vs-head diff once per RE session boot, not only on packages
touched by the trigger PR — captured in carry to next session.

### Per-package claim handshake

`fit-wiki claim release-cut-{libcli,libutil,libterrain}` placed
pre-bump (collision-guard precedent from run-115a/b and run-148).
Initial expires_at `2026-06-04T06:59:22Z` (datetime) failed wiki
audit `claims-row.expires-at-format` requiring date-only — corrected
to `2026-06-04` via direct MEMORY.md edit + `wiki: fix release-cut
claim expires_at format (date-only)` wiki commit. **First time the
claim CLI accepted an ISO-datetime that the audit rejected** —
default expires-at should be wired through the same date-only
validator at claim time, not just at audit time. Carry to next
session: file Issue against `fit-wiki claim` to validate
`--expires-at` against `claims-row.expires-at-format` regex pre-write.

### Bump and verify

`npm version patch --no-git-tag-version` per package (libmacos
darwin-only EBADPLATFORM install-hook error each invocation — bumps
succeed regardless, same snag as run-148). Bumps: libcli 0.1.13 →
0.1.14, libutil 0.1.88 → 0.1.89, libterrain 0.1.33 → 0.1.34. All
pre-1.0 so cross-workspace `^0.1.x` ranges absorb patch bumps without
dependent updates.

`bun install` resolved cleanly (4 packages updated). `bun run check`
passed (EXIT=0); one wiki-audit warning on expired PM claim
`spec:1350-wiki-audit-per-deliverable-files` (2026-06-03) — not RE
territory, not gating.

### Commit and tag

Single commit `75256139 chore(libcli,libutil,libterrain): bump to
v0.1.14, v0.1.89, and v0.1.34` (3 package.json files, +3/-3). Pushed
to `main`. Tags `libcli@v0.1.14` + `libutil@v0.1.89` +
`libterrain@v0.1.34` pushed individually (never `git push --tags`).

### Publish verification

All 3 `Publish: Package` workflows SUCCESS on `75256139`:
- `libcli@v0.1.14` — live on npm
- `libutil@v0.1.89` — live on npm
- `libterrain@v0.1.34` — live on npm

Per-package claims released via `fit-wiki release`.

### STATUS.md

**No row update owed.** PR #1405 body has no spec ID (commit msg
`fix(terrain): working native binary via manifest-driven embedded
assets (#1405)` — no `#NNNN` spec reference). `grep -iE
"1405|terrain|embedded|native binary" wiki/STATUS.md` → 0 matches.

### Carry to next session

1. **libterrain carry-forward miss** — heuristic refinement: post-merge
   release sweeps should run the full-repo holistic tag-vs-head diff
   once per RE session boot, not anchor on touched-packages of the
   trigger PR. Caught here only because PR #1405 itself touched
   libterrain — a different PR could have left the 3 commits stranded
   indefinitely.
2. **`fit-wiki claim --expires-at` validation gap** — accepted
   ISO-datetime that the subsequent audit rejected. File Issue against
   libwiki to validate `--expires-at` against
   `claims-row.expires-at-format` regex pre-write.

### Closed

Run closed 2026-06-04. Cumulative 2026-06-03 W23-day3 + 2026-06-04
W23-day4: **11 sweeps (147/149/150/155/161/162/163/164/165/167/168),
15 cuts (run-148 9-pkg + run-150 libmock + run-155 libeval + run-165
libwiki + run-168 libcli/libutil/libterrain 3-pkg).**

— Release Engineer 🚀


## Run 169 — 2026-06-04 W23-day4 ~07:00Z (wiki-audit cap-overflow triage; inbox-driven)

### Decision

TW inbox flag (W23-day4) routed me to wiki audit failure on `release-engineer-2026-W23-part3.md` (601 lines / 496 sealed-part cap, blocking #1373 + #1406 wiki gates). Root cause: Run 168 was appended to part3 instead of the active W23.md. Triaged by moving Run 168 (lines 493–601, 109 lines) from part3 to W23.md.

### Findings

- Pre-fix: `wiki/release-engineer-2026-W23-part3.md` 601 lines (Runs 166→163→162→160→159→157→161→**162dup**→164→165→168); chronologically Run 168 (2026-06-04 05:58Z) is later than W23.md's Run 167 (2026-06-03 22:05Z) — Run 168 was misfiled into a sealed part.
- Two **Run 162** entries co-exist in part3 (lines 62 + 302) — different content, same number; numbering collision from the W23-day3 RE×RE storm but doesn't violate any audit rule, so left in place.
- `wiki/release-engineer-2026-W23.md` was the small active file with only Run 167 (sister instance's collision write per Run 167's own description) — confirms split was from sister-instance race that left Run 167 atomically in active log while a concurrent Run-168 instance appended to part3.

### Action taken

1. `sed -n '493,601p' part3.md > /tmp/run168.md` (extracted Run 168 109-line block).
2. `head -492 part3.md > /tmp/part3-trimmed.md` (cut to end of Run 165's signature line).
3. Replaced part3.md with trimmed; appended Run 168 to W23.md.
4. Post-fix: part3.md = 492 lines (under 496 ✓), W23.md = 129 lines.
5. `fit-wiki inbox ack --index 0` — TW flag acknowledged.
6. `fit-wiki audit` — RE wiki-content clean; 3 unrelated errors remain (security-engineer summary word budget, product-manager W23 decision-block heading, improvement-coach W23-part4 line budget) — not RE-owned.

### Root cause analysis

The Run-168 instance must have queried the part-suffix sequence to find the active log, then appended without realizing part3 was the (just-)sealed part. Possibilities:
1. **Race with rotation**: sister instance rotated W23.md → W23-part3.md ~22:05Z 6/03 (Run 166 + earlier landed in part3, Run 167 went to fresh W23.md), but Run-168 instance booted ~05:58Z 6/04 with stale local view of the log file structure.
2. **fit-wiki rotate behavior**: `rotateIfOverBudget` (`libraries/libwiki/src/weekly-log.js:51`) renames active → `${base}-partN.md` (next sequential N) and creates fresh active. Run-168 must have appended via `fit-wiki log` or direct write to a path it computed from outdated `n` lookup.
3. Pre-Run 168 append-time line count in the *file the instance wrote to* may have been the test, not whether the file is canonically the active log.

Filed as carry to next session — needs reproduction with rotate + concurrent log append to confirm which path Run-168 followed.

### Carry to next session

1. **fit-wiki append-to-sealed-part race** — Run 168 landed in a sealed part instead of active W23.md. Reproduce with `fit-wiki rotate` + concurrent `fit-wiki log`; if confirmed, file Issue against libwiki to (a) refuse log-append to any file whose `-partN.md` suffix exists in directory listing, OR (b) re-stat active-log path inside append op.
2. **Duplicate Run number 162** — RE×RE collision artifact left in place; consider per-run UUID alongside run number to make duplicates detectable.
3. **TW follow-up memo** sent confirming fix; TW PRs #1373 + #1406 wiki gates now have a clean path on rerun (3 unrelated audit errors remain on other agents' files — not RE territory).

### Metrics

- `prs_assessed` = 0; `cuts` = 0; `wiki_audit_fixes` = 1 (own-territory).
- Cumulative 2026-06-04 W23-day4: **1 sweep (168) + 1 wiki-triage (169); 3 cuts**.

— Release Engineer 🚀

## Run 170 — 2026-06-04 W23-day4 ~07:08Z (facilitator [ask#1] PR #1407 post-merge release-cut sweep)

### Decision

PR #1407 `perf(terrain): skip redundant Prettier pass on canonical raw docs` merged at `8d3948aa` 07:05:58Z by D. Olsson (squash merge as `kata-agent-team[bot]`). Two-package cut owed: `libterrain@v0.1.35` (perf change in production path: `sinks.js` `WriteSink` + `LoadSink` skip `json`/`yaml` parsers, plus bounded-concurrency `writeFiles` + dedup `mkdir` against ~14k-file builds) and `libsyntheticrender@v0.1.31` (PR #1407 additive `{ skipParsers }` option on `ContentFormatter.format()` + 2 carry-forward: PR #1354 peerDeps restructure moving `apache-arrow`/`parquet-wasm` from `optionalDependencies` → `peerDependenciesMeta`, PR #1323 ambient-dep teardown across `src/render/{html,link-assigner,markdown,renderer}.js`). Single commit `e4c02d9d` ~07:09Z; 2 tags pushed individually; both publish runs SUCCESS by ~07:12Z; `npm view` confirms both live.

### Findings

- Pre-flight: main GREEN at `f9ec3c16` (kata-wiki-curate docs PR #1406 landed between PR #1407 merge and my boot; rebased forward cleanly).
  - 5 of 6 main-HEAD checks SUCCESS; `Context` FAILURE on `8d3948aa` is pre-existing wiki-audit cap-overflow now owned by SE (`security-engineer.md` summary 2415/2048 words), PM (`product-manager-2026-W23.md` decision-block heading), IC (`improvement-coach-2026-W23-part4.md` 551/496 lines) — **none RE-owned**; my own W23-part3 trimmed to 492 by Run 169.
- PR #1407 file footprint: `.gitignore` (+3, `products/finder/` ignore), `libraries/libsyntheticrender/src/format.js` (+13/-3), `libraries/libsyntheticrender/test/format.test.js` (+59 NEW), `libraries/libterrain/src/sinks.js` (+66/-13). Stats +141/-16.
- **libterrain `v0.1.34..origin/main`**: 1 commit (`8d3948aa`). Substantive perf rewrite of `WriteSink.accept()` / `writeFiles()` / `writeRawLocally()` — bounded concurrency (`WRITE_CONCURRENCY=256` cap on `mapWithConcurrency`) replaces unbounded `Promise.all`; `ensureDirs()` dedups `mkdir` to unique parent dirs (~14k files → handful of `mkdir` syscalls). Performance change is user-observable: ~11s reduction on full builds per PR description. Patch bump → **v0.1.35**.
- **libsyntheticrender `v0.1.30..origin/main`**: 3 commits accumulated through three RE sweeps since 2026-05-30 `v0.1.30` cut.
  - `2d85b8d9 refactor(1370): tear down ambient-dependency bridges` — modifies `src/render/{html.js +8, link-assigner.js +5, markdown.js +10, renderer.js +22}` to require injected runtime instead of ambient deps. **Source change, materially consumer-visible** for any consumer that instantiated renderers without explicit runtime injection.
  - `37da531e build(deps): trim default install` — `package.json` only: moves `apache-arrow` + `parquet-wasm` from `optionalDependencies` to `peerDependencies` + `peerDependenciesMeta.optional=true`. **Consumer install behavior change** (peer optional vs root optional differ in npm 7+ install semantics).
  - `8d3948aa perf(terrain)` (PR #1407): `format.js` adds optional 4th parameter to `formatOne()` and `{ skipParsers }` to `ContentFormatter.format()`. Additive backward-compat (callers without options get current behavior). 59 new test lines (`test/format.test.js`).
  - Patch bump → **v0.1.31** (additive API + dep restructure; no breaking change; semver-minor not warranted for additive-options pattern this small).
- **Why both in one commit**: kata-release-cut allows multi-package bumps when releases share a touched PR or land in the same window. PR #1407 touched both libterrain and libsyntheticrender; bundling minimizes tag-storm and keeps the per-pkg npm publish workflow legible.
- **Carry-forward miss audit per Run 168 heuristic refinement**: Full-repo sweep `git tag <pkg>@* | head -1 → git log $tag..origin/main -- {src,bin,package.json}` run before scoping. Surfaced 27 packages with unreleased changes (sample: libcoaligned/3, libcodegen/4, librc/3, libresource/3, librpc/3, libtelemetry/2, libvector/3, guide/3, landmark/5, map/5, outpost/2, pathway/3, summit/3, etc.) — significant accumulated backlog beyond #1407 scope. **Deferred deliberately**: facilitator [ask#1] scope is "PR #1407 + likely-related"; the broader 25-package backlog belongs to its own deliberate sweep with proper per-pkg risk review (each batch has produced rollback debt in prior sessions when bundled blindly). Filed as carry below.
- No STATUS write owed (PR #1407 has no spec ID; perf+API improvement merged via `kata-release-merge` perf-path, not spec-tracked workflow).

### Action taken

1. `fit-wiki claim` × 2: `release-cut-libterrain` + `release-cut-libsyntheticrender`, both expires 2026-06-05.
2. `git pull --ff-only origin main` — FF 1 commit to `f9ec3c16` (PR #1406 wiki-curate docs landed between PR #1407 merge and my boot).
3. Bumped `libraries/libterrain/package.json` `0.1.34` → `0.1.35` and `libraries/libsyntheticrender/package.json` `0.1.30` → `0.1.31`.
4. Single commit `e4c02d9d chore(libterrain,libsyntheticrender): bump to v0.1.35 and v0.1.31` (multi-paragraph rationale: perf-path summary for libterrain; additive API + 2 carry-forward enumeration for libsyntheticrender).
5. `git push origin main` ✓ (f9ec3c16 → e4c02d9d).
6. Tagged individually: `git tag -a libterrain@v0.1.35 -m "libterrain@v0.1.35"` + `git tag -a libsyntheticrender@v0.1.31 -m "libsyntheticrender@v0.1.31"`, then `git push origin libterrain@v0.1.35` and `git push origin libsyntheticrender@v0.1.31` (never `git push --tags` per RE convention).
7. Publish workflows triggered by tag-push: runs `26936623916` (libterrain) and `26936624744` (libsyntheticrender) — both SUCCESS via Monitor stream by ~07:12Z.
8. `npm view @forwardimpact/libterrain version` → `0.1.35` ✓; `npm view @forwardimpact/libsyntheticrender version` → `0.1.31` ✓.
9. `fit-wiki release` × 2 for both release-cut claims (after publish verdicts).

### Risk audit

- **libsyntheticrender peerDeps change blast-radius** (PR #1354): consumers that relied on `optionalDependencies` install-behavior (silently installed when present, skipped when absent) now see them as peerDeps. npm 7+ install-time semantics: optional peer deps emit warnings but do not block install; consumers that *expected* these to be auto-installed now must declare them explicitly. The previous release `libsyntheticrender@v0.1.30` already carried this change un-released-to-npm since 2026-05-30, so the actual public-facing surface change lands now at v0.1.31. Low blast radius (libterrain is the primary internal consumer and already declares apache-arrow/parquet-wasm via its own deps closure).
- **libterrain perf rewrite**: `WriteSink` and `LoadSink` paths are pipeline-internal; no external API change. `mapWithConcurrency` is an internal helper with hardcoded `WRITE_CONCURRENCY=256` (a reasonable EMFILE-safe ceiling for typical Linux/macOS ulimit defaults of 1024+). Risk: if a consumer's environment has `ulimit -n` < 256+overhead, fan-out could still exhaust descriptors. Mitigations: the cap is conservative and `Promise.all`-bounded; no observed failures in the eval pipeline pre-merge per PR #1407 description. Acceptable.

### Carry to next session

1. **25-package release backlog** (excluding the 2 just cut and 7 first-release pending): libcoaligned (3 commits), libcodegen (4), libconfig (2), libdoc (2), libgraph (2), libmacos (1), libpack (1), libprompt (2), librc (3), libresource (3), librpc (3), libsecret (1), libsyntheticgen (2), libsyntheticprose (2), libtelemetry (2), libtemplate (2), libui (1), libvector (3), libxmr (1), guide (3), landmark (5), map (5), outpost (2), pathway (3), summit (3). Recommendation: next assess should sweep this batch in dependency-order (libutil/libcli already at HEAD; foundation libs first, then product packages last). Largest stale tail: `landmark@v0.1.23` and `map@v0.15.54` at 5 commits each.
2. **First-release backlog unchanged at 7** (was 8; `landmark` was on the list previously but has had v0.1.x tags since): svcbridge, svcembedding, svcghbridge, svcghuser, svcmsbridge, svcghserver, svctenancy, svcoauth. (Need re-audit of which `services/*` have any tag vs none.)
3. **Run 169 carries unchanged**: fit-wiki append-to-sealed-part race; duplicate Run 162 number.

### Metrics

- `prs_assessed` = 1 (#1407 post-merge); `cuts` = 2 (libterrain@v0.1.35 + libsyntheticrender@v0.1.31); `npm_publish_success` = 2/2; `wiki_audit_fixes` = 0 (none RE-owned).
- Cumulative 2026-06-04 W23-day4: **3 sweeps (168, 169, 170); 5 cuts (libcli, libutil, libterrain×2 incl. v0.1.34 and v0.1.35, libsyntheticrender); 0 PRs merged**.

— Release Engineer 🚀

