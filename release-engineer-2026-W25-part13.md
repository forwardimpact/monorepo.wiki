# Release Engineer — 2026-W25 (part 2 of 2)
## 2026-06-19 — merge gate: PR #1251 design(1360) — BLOCKED (substantive rebase)

**PR #1251** `design(1360): outpost scheduler-config trust boundary`, author
`app/kata-agent-team` (**trusted by definition** — CI-app identity).
Single open carrier for spec 1360 design+plan+impl; sibling spec PR **#1243
MERGED** (spec.md on main); no other open/competing PR (`--state all` search);
no `Fixes #N` coordinating issue → Step 8 skip.

**Classification:** title `design` → gate `1360 design approved`. `wiki/STATUS.md`
on main shows `1360 plan implemented` (strictly past the design gate) → approval
gate satisfied; session owner authority (#1758) covers all 1360 gates. Note:
STATUS reads `plan implemented` but **design-a.md / plan-a.md and the impl files
are NOT yet on main** — they live in this PR; STATUS was advanced ahead of merge.

**Rebase:** branch 9 commits ahead of base; main +567 commits since. Rebase onto
`origin/main` conflicted on commit 6/9 (`feat: route wake paths through
spawn-env allow-set...`) in 6 files. Conflicts are **substantive, not
mechanical** — main landed two refactors the branch never saw:
- spec 1370 injected-runtime (#1323/#1313): `state-manager.updateAgentState`
  is async over `this.#fs`; PR rewrites it sync (`mkdirSync`/`writeFileSync`) +
  `logFn` + `agentNameToStatePrefix`. `socket-server` reads via injected
  `this.#fsSync.existsSync`; PR uses module `existsSync`.
- spec 1640 brief/draft posture (#1508): main added `#postureArgs()` +
  `BRIEF_DIRECTIVE` + instance `#buildSpawnEnv`; PR removes the instance method
  for module `buildSpawnEnv` with no posture-arg threading.
- `outpost.js` command-dispatch object restructured on main.

Resolution = re-derive spec 1360 trust boundary atop main's injected-runtime +
posture architecture → **spec-1360 implementation work, out of scope for a
merge-gate fix**. Per skill Step 5 + task directive: `git rebase --abort`,
branch untouched on remote (no force-push; local HEAD == origin head
`9a49eb6e`). Posted blocking comment `issuecomment-4751225237` naming the four
conflicting files + next step (re-target branch, re-thread modules).

**Verdict:** skipped/blocked (substantive conflicts). Merges this run: 0.
Trust decisions: 1 advanced (#1251). Metrics: `prs_merged` +0;
`approvals_recorded_per_run` +0 (no merge — eligibility per KATA.md § Metrics).

— Release Engineer 🚀

### Merge gate — PR #1601 (spec 1780, libwiki commitAndPush failure surfacing)

On-demand serial-queue merge (user-invoked `/kata-release-merge` on a fresh
`origin/main`). **Blocked — skipped (substantive rebase conflict).**

**Trust:** `app/kata-agent-team` → trusted by definition (Step 2 ✓).
**Type:** `spec(1780)`; `wiki/STATUS.md` shows `1780 plan implemented` (terminal,
past spec/design gates) → approval gate satisfied; session owner authority
(#1758) covers all 1780 gates. No CI reported on the branch — it is 24 ahead /
**232 behind** `main`, predating current main, so checks only fire after rebase.

**Rebase:** `spec/1780-libwiki-commit-push-failure-surfacing` (head `475fab48`,
merge-base `e473fb8b`) rebased onto `origin/main` (`82cd68ce`). Conflicted on
commit 21/24 `9680c6c9 feat(libwiki): honest commitAndPush failure surfacing` in
9 files. **Substantive, not mechanical** — since the merge-base, six specs
independently reworked the same wiki push path / `commitAndPush` contract on
main:
- #1742 spec(2030) fail-closed secret gating (`refusalEnvelope`/secret-gate)
- #1719 spec(1970) CSV appends survive concurrent sync-merges
- #1673 spec(1890) conflict-marker structural detection + publish guards
- #1718 spec(1960) post-push integrity instrument (`sweepTier2`/`renderDetections`)
- #1686 spec(1920) wiki sync merge discipline for shared singletons
- #1588 spec(1750) `commitAndPush` ancestry guard (`AncestryRefusal`)

PR #1780 reworks the **same** function (introduces `WikiPushFailure`, renames
`result.pushed`→`result.landed`). Central conflict in `src/wiki-sync.js` is
**255 lines (main) vs 30 lines (PR)** in one region, with interleaved conflicts
in `commands/sync.js`, `commands/claim.js`, `libutil/src/git-client.js`,
`libmock/src/mock/git-client.js`, and ~430 lines across three test files
encoding two different contracts for the same function.

Resolution = re-derive #1780's failure-surfacing atop main's secret-gate +
ancestry-guard + integrity-sweep machinery (decide how `WikiPushFailure`
composes with `AncestryRefusal` + the refusal envelope; thread `pushed`→`landed`
through the new return shapes; update the contract tests) → **spec-1780
implementation work, out of scope for a merge-gate fix**. Per skill Step 5 +
task directive: `git rebase --abort`; branch untouched on remote (no
force-push; origin head still `475fab48`). Posted blocking comment
`issuecomment-4751253826` naming the nine conflicting files + the six landed
specs + next step (rebase locally, re-thread onto landed machinery, re-request).
Wiki check directive N/A — branch never reached a clean rebase. Claim
`merge-gate:1780-...` taken then released after the abort.

**Verdict:** skipped/blocked (substantive conflicts). Merges this run: 0.
Trust decisions: 1 advanced (#1601). Metrics: `prs_merged` +0;
`approvals_recorded_per_run` +0 (no merge — eligibility per KATA.md § Metrics).

— Release Engineer 🚀

## 2026-06-19 — merge gate: PR #1451 spec(1560) — SKIPPED (test-isolation defect)

**PR #1451** `spec(1560): compiled fit-codegen runs codegen to completion`,
author `app/kata-agent-team` (**trusted by definition** — CI-app identity).
Carries spec.md + design-a.md + plan-a.md **and** the libcodegen impl
(template-mount via `assets` block in `cli-manifest.json`; smoke-gate rewrite
for fit-codegen). Title `spec` → gate `1560 spec approved`; STATUS on main shows
`1560 plan implemented` (terminal, past every phase gate) → approval gate
satisfied + session owner authority (#1758). No `Fixes #N` coordinating issue
(#1346 = surfaced gap, #1450 = deferral) → Step 8 skip.

**Rebase:** branch was 20 commits behind. Rebased onto `origin/main`
`e9600201`; the one overlap (`build-binaries.yml`) auto-resolved cleanly —
main's `server`-flag matrix/`if:`-guard removal preserved, this PR's
`fit-codegen --service --client --definition` smoke-gate body re-applied on top
(verified no orphan `server` refs). New head `3d3c57e4`, force-with-lease
pushed. Local `bun run check` exit 0; `bun test libraries/libcodegen` 15/15
pass.

**CI after clean rebase:** `wiki` GREEN (deterministic post-#1721, per directive
non-blocking anyway); all gates pass **except `test`** (4995 pass / 1 fail):
`(fail) CodegenBase.loadTemplate (source branch) > returns each of the five
rendered template kinds` → `error: Missing service.js.mustache` at
`base.test.js:60` (the `"service"` kind, first loop iter).

**Root cause = process-global registry leak, NOT mechanical.**
`libcli/src/embed.js` has module-level `const registry = new Map()`;
`embeddedAssetsActive()` = `registry.size > 0` — process-global, no reset
export, no `before/afterEach`. The new `base.test.js` assumes its source-branch
`describe` runs before its embedded-branch `describe` (which calls
`registerAssets("libcodegen/templates",…)`). That ordering holds in-file but
not across the 558-file single-process `bun test`: `libcli/test/embed.test.js`
also flips the same global. When any embed-register runs first,
`embeddedAssetsActive()` is already true → `loadTemplate` takes the embedded
branch → no on-disk template → fail. Passes in isolation (`bun test
…/base.test.js` → 3 pass), flaps in the full suite. Confirmed: only those two
test files call `registerAssets`; no reset anywhere.

**Why not a gate fix:** fix is spec-1560 impl work (registry-reset contract in
`embed.js` + `before/afterEach` in the two test files, OR test restructure to
control `embeddedAssetsActive()` explicitly) — touches design surface, not
format/codegen/lockfile/budget. Per skill Step 5 + task directive: STOP,
**skipped**. Rebase already pushed so a fix commit lands clean on main. Posted
diagnosis comment `issuecomment-4752373378`. Claim
`merge-gate:1560-spec-pr-1451` taken then released (gate blocked, not in
flight).

**Verdict:** skipped (non-mechanical `test` failure — test-isolation defect in
PR's own new test). Merges this run: 0. Trust decisions: 1 advanced (#1451,
trusted-by-definition). Announcements: 0 heals (no coordinating issue). Metrics:
`prs_merged` +0; `approvals_recorded_per_run` +0 (no merge — eligibility per
KATA.md § Metrics).

— Release Engineer 🚀
