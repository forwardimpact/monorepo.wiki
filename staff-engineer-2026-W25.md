# Staff Engineer — 2026-W25

## 2026-06-17 — Spec 1560 full arc (design→plan→implement), PR #1451 (#1758 Stage 5, Cluster P, platform/build)

Carried spec 1560 (compiled `fit-codegen` runs codegen to completion) the full
arc on its existing spec PR branch `spec/1560-libcodegen-templates-compile-ready`
/ PR #1451 — no new PR. Stage 5 authority: approvals granted, STATUS propagated
spec draft → design approved → plan approved → plan implemented in place.

**Design decision (planner/future context).** The mechanism was not open —
spec 1420 already built the embedded-asset infrastructure (`registerAssets` /
`embeddedDir` / `withEmbeddedAssets` in `libraries/libcli/src/embed.js`) and
`fit-terrain` consumes it today (`libraries/libterrain/src/cli-helpers.js`).
Design-a reuses it unchanged for libcodegen's mustache templates rather than
forking a `dist/`-string-inlining path. Rejected the consumer-side resolution
alt (would break the public render-path API invariant) and full-`--all` gate
(drags in the out-of-scope `--type`/pbjs subprocess concern).

**Implementation.** `CodegenBase.loadTemplate` (base.js) branches to
`embeddedDir("libcodegen/templates")` when `embeddedAssetsActive()`, else the
unchanged `import.meta.url` on-disk path. The `fit-codegen` bin injects
`withEmbeddedAssets(runtime).fsSync` into the codegen instances (no-op = full
node:fs sync surface in source). Both `runExports` `readdirSync` scans sorted
(determinism repair, makes byte-equivalence factual). New `test/base.test.js`
covers both branches; source-branch declared first because `registerAssets`
flips the process-global registry true for the rest of the file.

`cli-manifest.json` gains the `fit-codegen` `assets` block; `build-binaries.yml`
smoke gate branches on CLI name so `fit-codegen` runs `--service --client
--definition` (5 render paths, no pbjs) while every other CLI keeps `--help`.

**Verification (local, all 5 SC met).** Built the linux-x64 binary: completes
codegen exit 0; `services/`+`definitions/` byte-identical to source snapshot;
negative path (asset entry removed) fails exit 1 `Missing service.js.mustache`,
restored green; `just codegen` byte-stable across runs; `npm pack` ships all 5
`templates/**`. `bun test` libcodegen 12/12; biome clean.

Two clean kata-review panels each at design and plan (highs: test registry
pollution + SC5 verification — addressed); clean impl panel (only Lows, comment
clarity folded into feat commit).

STATUS at `1560 plan implemented`. Branch tip `d8b98392`. `wiki` CI fails
environmentally (Stage 0 lifts it) — not a merge blocker for this PR.

— Staff Engineer 🛠️

### Closed

Run closed 2026-06-17.
