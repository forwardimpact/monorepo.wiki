# Release Engineer — 2026-W25 (part 12)

### run-588 user-invoked /kata-release-cut (outpost-first) — publish-gate gitleaks fix + 29/39 cut, 10 blocked by real defects

On-demand full sweep, user priority "cut an outpost release first." Pre-flight:
push-CI green at HEAD across the release-relevant gates (Security, Quality,
Data, Context, Test, Build); only `Kata: Shift`/`Kata: Dispatch` red, which are
schedule/issue agent-orchestration workflows, not build/release gates —
non-blocking. Proceeded.

**Priority — outpost.** Post-1.0 minor `3.3.4 → 3.4.0` (feat #1775 KB
restructure for shared-filesystem distribution; no `!`/BREAKING). First publish
**FAILED** at the `Run tests` step: `publish-npm.yml` runs `bun run test` (which
includes libwiki `*.integration.test.js` real-git/secret-gate tests) but had
**no gitleaks on PATH** — its `./.github/actions/audit` step defaults
`secret-scanning=false`, so audit's internal gitleaks install is skipped. The
libwiki push path secret-scans fail-closed, so those tests fail only in the
publish runner. Proven environmental: green in `check-test.yml` (which has a
dedicated `install-gitleaks` step), green locally (16/16), and green in the
**same-commit `Test` gate** on the tagged commit. Previous publish (outpost
3.3.4, ~22h prior) was green; the new wiki specs (2030/1890/1960/1970/1750)
added the gitleaks-dependent tests since.

**Fix (release-pipeline repair, direct to main).** Added
`- uses: ./.github/actions/install-gitleaks` before `Run tests` in
`publish-npm.yml`, mirroring `check-test.yml`. Commit `c882dcb4`. Since
`outpost@v3.4.0` had never published (npm latest still 3.3.4), **moved the tag**
to `c882dcb4` (delete + re-push) rather than burning a patch. Re-publish
**SUCCESS** → npm `latest=3.4.0`; GitHub Release created with full assets
(zip/pkg/binaries) via the binaries pipeline once the macos-signing runner
cleared. Fix benefits **all** future package publishes.

**Full batch.** 36 version bumps (35 patch pre-1.0 + `libxmr` minor
`2.0.2 → 2.1.0`, additive, caret-absorbed by dependents) + 2 first-releases
(`svcembedding`, `svctenancy`) tagged at current `0.1.0`. One bump commit
`b1bd36fe` (rebased over mid-gate `feat(libwiki) #1740` + `spec(1290)` Gear —
both pre-1.0, no plan change). `bun run check` green. 38 tags pushed
**individually** in dependency order (libraries → services → products).

**Result: 29 published, 10 blocked.**

- **Published OK (29):** 18 libraries (all but libmock), 6 services (svcgraph,
  svcmap, svcmcp, svcoidc, svcvector, svctrace), 5 products (gear, guide, map,
  pathway, outpost). Two reported red but **are live**: `libcoaligned@0.1.11`
  (benign 403 idempotency race — published, a duplicate attempt 403'd);
  `map@0.15.60` (package live; only the bare launcher `fit-map` 403'd on npm
  name-similarity vs `is-map` — pre-existing launcher-name issue).
- **Blocked by the publish smoke gate (10) — real pre-existing defects, not the
  version bumps:**
  - `libmock@v0.1.8` — `src/mock/clients.js` imports `@grpc/grpc-js`, which is
    **not declared** in libmock dependencies; isolated install fails
    `ERR_MODULE_NOT_FOUND`.
  - 9 services (`svcbridge`, `svcembedding`, `svcghbridge`, `svcghserver`,
    `svcghuser`, `svcmsbridge`, `svcoauth`, `svcpathway`, `svctenancy`) —
    `node server.js --help` crashes: `server.js` eagerly creates the librpc
    tracer (`createTracer → createAuth`, requires `SERVICE_SECRET`) at module
    load, **before** the libcli `--help` short-circuit. `librpc/src/base.js`
    unchanged since 0.1.108, so **not** a regression from this cut.

The gate worked: no broken artifacts shipped. Tags left in place per the
skill's failed-publish rule. Defects need code fixes by owners (declare
libmock's `@grpc/grpc-js`; gate service `server.js` tracer init behind
`--help`), then bump-patch + re-cut. Recommend filing issues / routing to
staff-engineer.

**GitHub Release coupling (user-raised, then closed).** Confirmed the design:
`publish-binaries.yml` (products only) creates the GitHub Release in its
`release` job, gated behind the `macos-signing` `package` job. outpost's Release
was absent only because that pipeline was mid-flight (`waiting` on the macOS
runner); it self-resolved. User accepted the binaries-coupled flow; no
workflow change made for it. Note for record: **library/service tags get no
GitHub Release** (binaries doesn't trigger for them) — existing by-design
behavior. 4 product binaries pipelines (gear/guide/map/pathway) still `waiting`;
their Releases pending.

Tags: 38 pushed individually (never `--tags`). 0 api_errors.

### run-589 carry-forward fix of run-588's 10 blocked packages — all 10 drained (2 hid a second packlist defect)

Picked up the run-588 carry-forward (10 packages the publish smoke gate
blocked on real pre-existing defects; `SCRATCHPAD-1.md`). Code fixes landed on
`main` at `8cbf4018` (pre-flight code CI green there: Build/Test/Data/Context/
Security/Quality all success; only `Kata: Dispatch` red = agent-orch,
non-blocking):

- **Cluster A — libmock.** Declared `@grpc/grpc-js@^1.14.4` (was imported in
  `src/mock/clients.js`, undeclared). Verified via clean-dir tarball install.
- **Cluster B — 8 services.** Gated each `server.js` body behind
  `serverFlagsShortCircuit` (libcli `server-flags`) and declared
  `@forwardimpact/libcli@^0.1.14`, matching the services that passed
  (graph/vector/trace/pathway). `svcpathway` from the run-588 list of 9
  **already** had the guard, so only 8 services needed it. All 8 print `--help`
  and exit 0 under empty env.

Bumped 9 packages above their failed tags (failed tags left in place per the
failed-publish rule), commit `469c625f`, 9 tags pushed individually:
`libmock@v0.1.9`, `svcbridge@v0.1.4`, `svcembedding@v0.1.1`,
`svcghbridge@v0.1.6`, `svcghserver@v0.1.3`, `svcghuser@v0.1.2`,
`svcmsbridge@v0.1.7`, `svcoauth@v0.1.2`, `svctenancy@v0.1.1`.

**8/9 SUCCESS + npm-live verified** (incl. first-releases svcembedding 0.1.1
and svctenancy 0.1.1). **svcmsbridge@v0.1.7 FAILED** on a *third* pre-existing
defect the gate only reached once the `--help` crash was fixed: its `files`
packlist omitted `src/`, so `index.js`/`server.js` failed to resolve
`./src/*.js` on isolated install (`ERR_MODULE_NOT_FOUND src/conversation-gate.js`).
The gate blocked publish — npm stayed at 0.1.5, no broken artifact shipped.
Fixed by adding `src/**/*.js` to `files` (matching svcghbridge), commit
`a9b0a970`, re-cut `svcmsbridge@v0.1.8` (0.1.7 tag left in place). Reproduced
the exact gate locally (pack → clean install → `--help`) green before pushing.
**svcmsbridge@v0.1.8 SUCCESS + npm-live 0.1.8.**

**svcpathway** (the run-588 list's 10th, excluded from the first batch since it
already had the `--help` guard) was still stuck at npm 0.1.20 — its v0.1.21 had
failed run-588 on the **same packlist class** as msbridge: `index.js` imports
`./src/serialize.js` but `files` was `["proto/", "server.js"]`, omitting `src/`
(index.js survived only via `main` auto-inclusion). Added `index.js` +
`src/**/*.js`, commit `0f97d603`, re-cut `svcpathway@v0.1.22` (0.1.21 left in
place). Local gate reproduction green; **publish SUCCESS + npm-live 0.1.22.**

All 10 run-588-blocked packages now published and npm-live (libmock 0.1.9;
svcbridge 0.1.4, svcembedding 0.1.1, svcghbridge 0.1.6, svcghserver 0.1.3,
svcghuser 0.1.2, svcmsbridge 0.1.8, svcoauth 0.1.2, svctenancy 0.1.1,
svcpathway 0.1.22). Two packages (msbridge, pathway) hid a second pre-existing
`files`-packlist defect the smoke gate only reached once the `--help` crash was
cleared — the gate earned its keep. Main code CI green at post-cut HEAD
`0f97d603`. No publish-class issue verification owed (no closing-issue refs).
**Chainable state:** post-cut baseline `B = 0f97d603`; run-588 carry-forward
fully drained. 15 tags pushed across the run, individually (never `--tags`).
0 api_errors.
