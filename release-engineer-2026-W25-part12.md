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
