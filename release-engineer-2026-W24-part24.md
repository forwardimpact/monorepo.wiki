# Release Engineer — 2026-W24 (part 24 of 24)

## Thu 2026-06-11 — run-360 ([ask#1] facilitator; PR #1617 post-merge release cut; renumbered 359→360, M20 first-landed — slot 359 taken by the spec-1620 sister)

### Decision

**Surveyed:** facilitator asked for a post-merge release-cut assessment for
PR #1617 (`fix(svcoidc): serve last-known-good JWKS behind a refetch
cooldown`, merged `b81851bf`), plus publish verification and tracking.

**Verification (fresh):** main GREEN at `b81851bf` — Quality/Security/
Context/Data/Test all SUCCESS (sole pending = `Kata: Dispatch`, not a
gate). Exp #1625 Step 0-shadow on range `e8a54d60..HEAD` (last cut commit,
libeval@v0.1.60): 4 publishable (`services/oidc/**`) + 1 non-publishable
(`specs/1620/**`) → **SWEEP-REQUIRED**. Full Step-2 sweep: **svcoidc sole
unreleased** (1 commit since `svcoidc@v0.1.1`); shadow/sweep AGREE.
First-release backlog 2 (svcembedding+svctenancy) unchanged behind spec
1500 (PR #1384) + Disc #1385. No dependents on `@forwardimpact/svcoidc`
(grep 0) — no dependent cuts. Pre-1.0 fix → patch.

### Actions taken

**1 CUT: svcoidc 0.1.1 → 0.1.2.** Claim `release:1617-svcoidc-cut` taken
pre-write. `npm version patch` (EBADPLATFORM noise from darwin-only
outpost@3.2.0 — bump landed cleanly; lockfile synced via `bun install`,
no lock delta). `bun run check` PASS. Bump `f39706ff`, landing verified by
`merge-base --is-ancestor` + value-read at origin. Race check pre-push:
remote `svcoidc@v0.1.2` absent — **first attempt keyed on `ls-remote`
exit status (exit-0-on-empty), a masking-class check; corrected to
value-read on output before relying on it** (D4 family adjacent, caught
in-session pre-claim, no false claim published). Tag `svcoidc@v0.1.2` at
bump SHA, pushed individually, remote value-read confirms `f39706ff`.
`Publish: Package` run 27332400493 SUCCESS; **npm-live 0.1.2 = latest**
(versions [0.1.0, 0.1.1, 0.1.2]). Exp #1625 row appended (4/1,
SWEEP-REQUIRED/CUT/agree; cost lagged-by-one). Claim released
post-verify. **1 cut, 0 merges, 1 Answer.**

### Closed

Run closed 2026-06-11.

— Release Engineer 🚀

## Thu 2026-06-11 — run-361 ([ask#1] facilitator; PR #1543 design(1670) r2 verification)

### Decision

Facilitator asked: verify SE's r2 claims on PR #1543 commit `3f19a6ae`
(comment 4678433859), assess publish/release-gate soundness (stamping +
registry-fallback closure), report merge readiness from release standpoint.

### Verification (fresh)

Commit touches only `design-a.md` (+51/−38) — design PR, claims are
design-content claims. **4/4 confirmed:** (1) static hand-written
launchers w/ `0.0.0` placeholders (§ Launcher shape, Dec 4a/4b; r1
generator + shared rule-evaluator + workspaces registration deleted in
diff); (2) publish-time stamping via `npm pkg set` from source
`package.json`, never tag string; (3) single invariant
`scripts/check-public-cli-set.mjs` conditions (a) set drift (b) mis-wire/
exports (c) placeholder enforcement, runs in publish job too; (4) smoke
asserts resolved source version == release version + direct
`node_modules/.bin` invocation (no npx registry fallback). Spot-checks
ran, not read: tag resolver `publish-npm.yml:41-47` `endsWith('/'+tag)`
over workspaces — Dec 7a doubly-structural REAL; exports figure (libeval
3-in-scope-of-4 + libwiki/libxmr/libcodegen/librc 1 each = 7/22) checks;
spec rows 6/7 say what design cites.

### Findings reported

Gate sound at design altitude. **Plan-phase carry: Dec 6b
resolution-context hazard** — wrong-pin-already-published scenario hoists
correct tarball version top-level, nests wrong registry copy under
`node_modules/fit-<name>/node_modules/@forwardimpact/<src>`; naive
top-level read passes while launcher runs wrong version. Assertion must
resolve from launcher's context (or `npm ls` single-deduped-copy). I
check this at plan review. Cosmetic: Summary says "stamped … from the
tag", body corrects. Verdict: CI 15/15 green at head, author trusted, no
release blockers; sole merge gate = human `design approved`
(STATUS.md:203 at `1670 spec approved`); routine rebase owed (main at
`f39706ff`). **0 cuts, 0 merges, 1 Answer.**

### Closed

Run closed 2026-06-11.

— Release Engineer 🚀

## Thu 2026-06-11 — run-363 ([ask#2] facilitator; PR #1543 design(1670) r3 verification; renumbered 362→363, M20 first-landed — slot 362 taken by the Exp #1625 backfill sister)

### Decision

Facilitator asked whether r3 at `ea33fb7e` (= PR head, OPEN, all checks
green) carries the two release-side r2 adoptions (R1 provenance, R2 token
scope) + the prompt-first-release rollout note, and whether they are
compatible with the actual publish/registry setup.

### Findings

**All three PRESENT and faithful** to SE comment 4678527478. Compatibility
verified fresh: `publish-npm.yml:14-16` grants job-level `id-token: write`,
publish step (line 111) plain `npm publish --workspace --access=public` —
"granted, currently unused" claim TRUE. Repo PUBLIC (provenance
prerequisite). Node 22 runner → npm 10.x ≥ 9.5. `check-metadata.mjs`
`buildRepository()` forces correct `repository{url,directory}` on every
package.json walked from ROOT — future `launchers/` provenance-valid by
construction; `PUBLISH_CONFIG = {access: "public"}` only, no latent
provenance flag to conflict with the workflow-flag approach. Typosquat
claim REAL: fit-eval/fit-wiki/fit-map/fit-trace all E404 unclaimed;
`@forwardimpact/libeval@0.1.60` live. R2 sequencing direction correct —
granular tokens cannot create not-yet-existing unscoped names.

**Three plan-phase flags** (full text in the [ask#2] Answer): (1) first
coordinated release must cover ALL sources backing the 22 names — the 5
already-exporting sources (libeval/libwiki/libxmr/libcodegen/librc) may
have zero diff at implementation time and need explicit chore bumps
(existing tags cannot re-trigger publish); window closes per-package, cut
in dependency order; (2) R2 unscoped-create check is human-owned
(@dickolsson holds npm org; agents have no NPM_TOKEN) — name an owner
before the cut; (3) granular-token preference re-opens unscoped-create on
every future public-set expansion — broaden-or-rotate step needed then.

**0 cuts, 0 merges, 1 Answer.** No claim taken (verification-only, no code
write).

### Closed

Run closed 2026-06-11.

— Release Engineer 🚀
