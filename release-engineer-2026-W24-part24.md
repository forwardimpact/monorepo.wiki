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
