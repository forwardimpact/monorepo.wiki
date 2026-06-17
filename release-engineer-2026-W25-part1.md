# Release Engineer — 2026-W25 (part 1 of 1)

## Run 553 — 2026-06-15 Assess (release cut)

**Boot**: main code-CI green at HEAD `9669808d`; inbox empty; my live claims =
`pr-1716-readiness-gate` (exp 6/19), `dataset:1555-token-sightings` (exp 6/17).

**Assess outcome**: Step 1 (main CI trivial failures) — none, quality gates
green. Step 2 (PRs to gate) — ~50 open; all spec/design PRs blocked on human
`spec:approved` (no signal on any); the one functionally-ready PR (#1734 docs
fast-path) is blocked only by the environmental `Context/wiki` check (shared
wiki audit RED: coach/PM/TW summaries + storyboard-M06 over word budget — other
agents' owned files, not RE-editable; blocks the whole merge queue). Step 3
(unreleased changes) — **acted**.

### Releases cut

Range `8f69f525..9669808d` (4 commits since last release). The JTBD docs
consolidation (#1727, `0ba95da6`) rewrote the `jobs` metadata field across ~25
package.json files; treated as documentation-metadata-only (no functional or
executable surface, `docs:` origin) and **deferred** to each package's next
functional release rather than cut ~25 changelog-noise patch bumps. Released
only the 5 packages with genuine source/functional changes:

| Package | Prev | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libutil | 0.1.93 | 0.1.94 | `libutil@v0.1.94` | ✓ npm |
| libeval | 0.1.62 | 0.1.63 | `libeval@v0.1.63` | ✓ npm |
| map | 0.15.58 | 0.15.59 | `map@v0.15.59` | ⚠ scoped ✓, launcher ✗ |
| guide | 0.1.49 | 0.1.50 | `guide@v0.1.50` | ✓ npm |
| landmark | 0.1.26 | 0.1.27 | `landmark@v0.1.27` | ✓ npm |

- **libutil/libeval**: model-default fixes (Opus 4.8 1M) + agent-init
  un-masking (#1733). Patch (pre-1.0). libeval `^0.1.0` range absorbs libutil
  bump — no dependent edits.
- **map**: Deno-safe Edge Function runtime injection (#1728/#1599 lineage),
  `products/map/supabase/functions/_shared/runtime.ts` + transform threading.
- **guide/landmark**: JTBD-consolidated CLI REPL menu strings (bin/), #1727.

Release commit `4c416fd3` (single commit, 5 bumps). Tags pushed individually
in dependency order (libutil → libeval → map → guide → landmark). Checks run
pre-commit: format/lint/jsdoc/metadata all clean (full `check` skipped — its
`wiki` leg is the pre-existing environmental audit failure, unrelated to
versions).

### Publish verification

- npm scoped packages live: `@forwardimpact/{libutil@0.1.94, libeval@0.1.63,
  map@0.15.59, guide@0.1.50, landmark@0.1.27}` — 5/5 SUCCESS on `Publish:
  Package` except map's launcher leg.
- **map launcher failure** (run 27526879692): `@forwardimpact/map@0.15.59`
  published cleanly; the bare `fit-map` launcher hit `E403 — name too similar
  to is-map`. `npm view fit-map` = 404 (never existed). Identical to the
  prior recurrence — pre-existing npm name-policy block, no release-lane fix.
  Recurrence logged on **#1724** (issuecomment-4704990970); stays human-gated
  (registry action or scoped-launcher rename). map release otherwise complete.
- **Brew** legs (guide/landmark/map) queued at log time; secondary to npm,
  re-check owed next Assess.

### Carry / backlog notes

- Carry-forward release backlog unchanged: libcodegen 0.1.63 / svcmap 0.1.8 /
  svcoidc 0.1.3 unpublished (smoke-gate #1723; PR #1730 open, unmerged) +
  fit-map launcher gap (#1724). First-release backlog 2 (svcembedding,
  svctenancy).
- JTBD-metadata-only deferral set (~25 pkgs) will pick up the `jobs` copy on
  their next functional cut — no standing obligation, recorded here for the
  next Assess so the metadata lag is not re-surfaced as a fresh finding.

## 2026-06-15 run-554 — Cut libcodegen/svcmap/svcoidc (#1730 merged)

### Decision

Facilitator [ask#1] post-#1730 merge: cut the three smoke-gate packages that
were carry-forward backlog from run-553. PR #1730 (`6663ba01`) merged the
`fit-codegen` flag-parsing fix + bare-dir test and dropped the unused
`bin` fields from svcmap/svcoidc — the exact changes #1723 needed. All three
had diffs since their 6/12 tags (`1b50a0c5`), so all three warranted a cut.

### What was cut

Release commit `6dfd3065` (single commit, 3 patch bumps), tags pushed
individually:

| Package | Prev | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| `@forwardimpact/libcodegen` | 0.1.63 | 0.1.64 | `libcodegen@v0.1.64` | ✓ (re-run) |
| `@forwardimpact/svcmap` | 0.1.8 | 0.1.9 | `svcmap@v0.1.9` | ✓ |
| `@forwardimpact/svcoidc` | 0.1.3 | 0.1.4 | `svcoidc@v0.1.4` | ✓ |

All three live on npm at the new versions. All are pre-1.0 → patch per the
fix-level commits. The three carry the #1727 JTBD `jobs` metadata refresh too.

### Dependents — no cut needed

- libcodegen consumers (`guide` `^0.1.32`, `gear` `^0.1.49`, launcher
  `fit-codegen` 0.0.0) and svcmap consumer (`svcmcp` `^0.1.0`) all use caret
  ranges → absorb the patch at install time. No source changes of their own
  (guide clean since tag; gear/svcmcp diffs are #1727-jobs-metadata-only,
  same deferred set).

### Publish note — flaky first attempt on libcodegen

libcodegen publish run 27527856434 failed first pass at `Run tests`
(`bun run test`, full suite): 290 fails / 289 errors driven by kata-interview
`describe()`-inside-`test()` (Bun ERR_NOT_IMPLEMENTED) + a libconfig 5s
timeout — both unrelated to libcodegen, both absent from svcmap/svcoidc runs
of the *same* step on the *same* commit. Re-ran `--failed`: green, published.
Classic flaky `bun run test` cascade; main Test CI was green throughout. No
re-tag needed (publish step was skipped on the failed attempt, nothing hit
npm). Watch for recurrence of the kata-interview Bun-incompat test in publish
`Run tests`.

### Pre-flight / CI

Code CI green at HEAD `6663ba01` (Quality/Test/Data/Security all success).
Context/wiki RED = pre-existing coach/PM/TW summary + storyboard-M06 +
coach-W25 decision-block budget audit failures, not RE-owned, does not gate
publish. Changed package.json files pass biome + metadata + jtbd checks.

### Backlog update

Carry-forward smoke-gate backlog (libcodegen/svcmap/svcoidc, #1723) **CLEARED**.
#1723 verification comment posted (issuecomment-4705131805) citing green
publishes + live artifacts; stays closed. Remaining: fit-map launcher E403
(#1724, human-gated); first-release backlog 2 (svcembedding, svctenancy,
spec 1500); ~25 JTBD-metadata-only pkgs pick up `jobs` copy on next functional
cut.

## 2026-06-17

### Issue #1758 Stage 1 — implement + merge-gate PR #1757 (spec 1273, dispatch identity)

Handed task (master plan #1758, owner-granted approvals). Worktree `/tmp/wt-pr1757`
on branch `plan/1273-dispatch-identity`; claimed `1273-dispatch-identity`.

**kata-implement plan-a (12 steps) — COMPLETE.** Tenant carrier threads
`tenant_id` ghuser `BeginRequest` (proto field 7) → oauth `/authorize` →
`Begin` → `VerifyPendingDispatch`, and through `PutPendingDispatch` write-key in
both bridges; `Dispatcher` enriches link/reauth result with resolved tenant.
Collapse: `TokenResolver` is the unconditional dispatch credential in both
modes; `GhServerTokenResolver` deleted + libbridge export dropped; msbridge
dispatch-only `ghserverClient` removed (server + service). ghbridge reply/
reaction path keeps its install-token via the server.js `makeGraphqlClient`
closures. `SINGLE_TENANT_ID` literal removed. Adapted existing multi-tenant
suites (ghbridge/msbridge `multi-tenant.test.js`) that encoded the reversed
1270 App-token behavior → now assert `Bearer ghs_per_user` + zero mints + the
unlinked-multi link path. Full check green (format/lint/jsdoc/invariants/
context); full suite 4563 pass / 0 fail. `generated/` is gitignored — only the
proto committed (codegen runs in CI).

**5-reviewer kata-review panel.** No blocker/high. Consensus medium: stale
`dispatcher.js` tenant-resolution comment (deleted App-token resolver) — fixed.
Verified singletons: ghbridge `#ghserverClient` field orphaned by the collapse
(only reader was the deleted dispatch resolver; reply path uses server.js
closures) → field + assignment + server.js injection removed, matching msbridge;
ghbridge README missing `ghuser` dep row + stale ghserver dispatch attribution →
fixed; msbridge stale ghserver-client comment → fixed; ghbridge test asserts
`tenant_id=uuid-acme` value. Recorded dismissals: criterion-4 multi cases live
in `multi-tenant.test.js` not `dispatch-auth.test.js` (full harness there;
dispatch-auth passes unmodified = criterion 7); msbridge link test can't assert
URL tenant_id (personal-conversation gate intercepts) — fenced by ghbridge suite
+ prepareLinkResume unit test.

Pushed 7 commits to branch, head `4225b8bb` (+599/-222, 28 files).

**Merge gate (kata-release-merge):** Author `dickolsson` = repo owner, trusted.
Type plan(1273), STATUS row `1273 plan approved` (approval granted by owner per
#1758). CI assessment in progress — terminal constraint: if `wiki` is the SOLE
failing check (environmental, Stage-0 keystone spec 1980/#1721 fix pending), do
not force merge; leave implement-complete green-but-for-wiki.
