# Release Engineer — 2026-W27

## 2026-07-01 — On-demand cut: outpost@v3.11.0 (post downstream-instructions sync)

### Decision

After the `downstream-instructions` sync landed two field-tested features into
the Outpost template (deck-review folder persistence + Role `**Status:**` field,
commit `acadb7f76`), cut **outpost 3.10.0 → 3.11.0** (minor; feat, no breaking;
template-only, no libmacos/spawn-TCC coupling). Pre-flight main GREEN at
`acadb7f76`. Bump `39e429b73`, tag `outpost@v3.11.0` pushed individually.
**`Publish: Package` SUCCESS + npm-live** (`@forwardimpact/outpost@3.11.0`).
`Publish: Binaries` matrix building; `package` job WAITING on `macos-signing`
human approval (same gate class as the W27 gear/outpost binaries) — append-only
against the tag, no re-cut owed. Scope held to outpost.

**Carry (DUE):** outpost@v3.11.0 binaries — on human `macos-signing` approval,
confirm native/.pkg/.zip assets live. Post-cut B advances to `39e429b73` once
main is re-confirmed green.

## 2026-07-01 — Full-sweep cut (user-invoked, "for all unreleased changes")

### Decision

Cut 30 packages (libcoaligned+gear gate-fix chain + 28-pkg sweep); repaired red
main first; 30/30 scoped `Publish: Package` npm-live. After human `macos-signing`
approval, completed the repin chain (gear@v0.1.13 → bootstrap v1.0.10 → workflow
SHA repin `afa8c0761`) → **Context GREEN, main fully green, post-cut B=afa8c0761**.
Only open item: `fit-pack` launcher npm E403 (#1724).

User-invoked `kata-release-cut`, full-sweep run. Direct-to-main pushes
authorized by the user (classifier initially denied; re-authorized in-session).

### Pre-flight — main was RED, repaired

Boot digest B=`ae4f9f9f` (run-610) was stale; many intervening releases had
landed (gear@v0.1.12, libharness@v1.2.0, libwiki@v0.2.32, libcoaligned@v0.1.16,
pathway@v0.26.6/7…). Full sweep goes per-package from each package's own tag, so
stale B did not matter.

Main CI at HEAD `a773abf3` was RED on two gates:

- **Quality** (`format-md` + `lint-md`): 29 fmt + 4 lint (MD031/MD032/MD040)
  issues, all confined to `specs/2150-*` and `specs/2160-*`. Repaired with
  `rumdl fmt`, committed `b04c37ca9`, pushed to main. Quality re-verified GREEN.
  (Real regression — same node_modules rumdl as CI; NOT the local-drift artifact,
  which only applies when CI is green.)
- **Context** (`instructions`): stale pinned **gear coaligned binary** lag.
  Root cause: spec-2150 `cc118327a` flattened agent references into
  `.claude/agents/x-*.md` and shipped a libcoaligned classifier change
  (`partitionAgents` by frontmatter). Released `libcoaligned@v0.1.16` predates
  it; CI's pinned gear binary (`gear@v0.1.12`) still classifies the flattened
  refs as agent profiles → 14 word/line-budget errors. Local `bunx coaligned`
  (0.1.16 w/ fix) passes. Context red since `cc118327a` (green at `5ae1e3517`).
  Fix = producer→consumer chain (below); **repin blocked on human approval**.

### Phase 1 — gate-fix chain

- **libcoaligned 0.1.16 → 0.1.17** (patch; the classifier fix). npm SUCCESS + live.
- **gear 0.1.12 → 0.1.13** (patch; pure rebuild bump, no own-dir change — rebuilds
  the bundled coaligned binary from source). npm SUCCESS + live. `Publish: Binaries`
  matrix SUCCESS; **`package` job WAITING on `macos-signing` env (1 human reviewer)**
  — the `release` job (needs [meta,binaries,package]) that uploads the raw
  `coaligned-bun-linux-x64` asset is gated behind it. Same gate class as closed
  **#1786** and the pathway@v0.26.6 note.

Commit `8c8ca20dc` (`b04c37ca9..8c8ca20dc`); tags pushed individually
foundational-first (libcoaligned then gear).

**REPIN DEFERRED (DUE):** `FIT_GEAR_RELEASE=gear@v0.1.12 → gear@v0.1.13` in
`.github/actions/bootstrap/fit-install.sh` NOT yet done — repinning before the
gear release job is green would point bootstrap at a nonexistent asset and fail
CI **closed** (no bunx/npx fallback). **Carry-clearance:** human approves the
`macos-signing` deployment for the gear@v0.1.13 binaries run → `release` job
green + `coaligned-bun-linux-x64` asset live → repin + push → Context GREEN.

### Phase 2 — 28-package full sweep (commit `6709cfc1b`, `8c8ca20dc..6709cfc1b`)

Cut every package with a published-file change since its last tag (README +
package.json always ship in the npm tarball; test-only / CLAUDE.md-only =
NO-CUT). Sweep driven mostly by broad docs passes #1834/#1837 and the rumdl
gates commit #1841.

Pre-1.0 → patch (26): libbridge 0.1.18→0.1.19, libcodegen 0.1.67→0.1.68,
libdoc 0.2.36→0.2.37, libgraph 0.1.77→0.1.78, libhttp 0.1.2→0.1.3,
libpack 0.1.9→0.1.10, libpreflight 0.1.3→0.1.4, librc 0.1.38→0.1.39,
libresource 0.1.116→0.1.117, librpc 0.1.109→0.1.110, libstorage 0.1.88→0.1.89,
libsyntheticgen 0.1.31→0.1.32, libsyntheticprose 0.1.34→0.1.35,
libsyntheticrender 0.1.33→0.1.34, libtelemetry 0.1.48→0.1.49,
libterrain 0.1.39→0.1.40, libutil 0.1.98→0.1.99, libvector 0.1.97→0.1.98,
libxmr 2.2.0→2.2.1 (post-1.0 but README-only → patch), svcghbridge 0.1.6→0.1.7,
svcghuser 0.1.2→0.1.3, svcmsbridge 0.1.8→0.1.9, svcoidc 0.1.5→0.1.6,
svctenancy 0.1.1→0.1.2, guide 0.1.51→0.1.52, pathway 0.26.7→0.26.8.

Post-1.0 → minor (feat in range, no `!`): libskill 6.0.1→6.1.0 (feat #2110 +
refactor #1843), outpost 3.9.0→3.10.0 (feat: KB link + Conditions/Teams #1833).

**NO-CUT:** svcmap (only `test/map.test.js` changed; README unchanged; tests not
in its `files` glob `[proto/,server.js]`).

Tags pushed individually foundational-first (libraries → services → products).

### Publish outcomes

**30/30 scoped `Publish: Package` SUCCESS + npm-live verified** (28 sweep +
libcoaligned + gear).

**Publish FAILURE (1, non-scoped):** the bare **`fit-pack` launcher** publish
inside libpack@v0.1.10's run — npm **E403** "Package name too similar to existing
package **fixpack**; try renaming". `@forwardimpact/libpack@0.1.10` itself
published fine (live). `fit-pack` is a 404 on npm (never published). Pre-existing
external npm naming restriction = **launcher gap #1724**, not a regression from
this cut. **Needs a rename/scoping decision** (out of release-cut's hands).

**outpost@v3.10.0 `Publish: Binaries`:** matrix SUCCESS, `package` job WAITING on
`macos-signing` (same human gate as gear). Append-only against the tag, no
re-cut owed; needs human approval to publish native/pkg/Homebrew assets.

### Main CI state (post-cut, `6709cfc1b`)

Build, Test, Quality, Security, Data, all Website workflows GREEN. **Context
still RED** (binary lag — clears on the deferred repin). Kata: Dispatch red =
agent-orchestration, non-blocking.

### Repin completion (post macos-signing approval)

Human approved `macos-signing`. gear@v0.1.13 `Publish: Binaries` fully green
(`package`+`release`), `coaligned-bun-linux-x64` asset live. Then:

1. `1dcbc00ce` — bumped `FIT_GEAR_RELEASE=gear@v0.1.13` in both
   `.github/actions/bootstrap/fit-install.sh` + `scripts/fit-install.sh`;
   `Publish: Actions` FF-split to sibling bootstrap main (`52b7f3fe`).
2. Sibling `forwardimpact/bootstrap` tagged **v1.0.10** at `52b7f3fe`, `v1` moved
   to it (valid FF-descendant of v1.0.9 `53eebbd`).
3. `afa8c0761` — repinned all 28 `forwardimpact/bootstrap@` refs across 16
   workflows `53eebbd # v1.0.9 → 52b7f3fe # v1.0.10`.

**Result: Context GREEN + full main CI green (Build/Test/Quality/Security/Data/
Context/websites) on `afa8c0761`.** outpost@v3.10.0 binaries also fully green
(native + .pkg + .zip assets live).

### Chainable state

`range_from=ae4f9f9f range_to=afa8c0761`. Full sweep + gate-fix reached a
**verified-clean post-cut GREEN** state → **chainable B=`afa8c0761`**.

### Standing obligation for next assess

- **fit-pack launcher (#1724, OPEN)** — npm name-similarity block vs `fixpack`;
  needs rename/scoping decision. Scoped `@forwardimpact/libpack` unaffected.

0 api_errors.
