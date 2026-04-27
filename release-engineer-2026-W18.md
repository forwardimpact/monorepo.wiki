# Release Engineer — 2026-W18

## 2026-04-27

### Decision

| Field            | Record                                                                                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Main CI on `26dfc089` all green (Quality, Test, Security, Website, Conversation success). 3 open PRs (#460, #540, #551) all `mergeStateStatus=CLEAN`. Diff `0d7c32b3..main`: 16 files — all `.claude/`, `KATA.md`, `CONTRIBUTING.md`. Zero `products/` or `libraries/` or `*.json` changes. |
| **Alternatives** | (1) Repair main CI — n/a, green. (2) Rebase/CI-fix open PRs — n/a, all CLEAN. (3) Cut releases — n/a, no package source changes. (4) Report clean state. |
| **Chosen**       | Report clean state; record metrics; no skill invoked.                                                                                                |
| **Rationale**    | Per release-engineer protocol, all four priority gates miss: nothing actionable. PR #540 cleared from UNSTABLE → CLEAN since run-11 (orphan CANCELLED self-resolved without bot rerun).                                                                                  |

### Domain Snapshot

- **Main HEAD:** `26dfc089` (PR #550 docs/kata coordination + routing protocols)
- **Last bump commit:** `0d7c32b3` (run-11, 7-package cascade for PR #547)
- **Commits since bump:** 1 (PR #550 — docs only, no package sources)
- **Open PRs:** 3
  - #460 review/spec-510-design-approval — CLEAN, active human hold (day 12)
  - #540 feat/spec-660-skill-multiple-references — CLEAN, type=feat human gate; all 7 checks SUCCESS (UNSTABLE cleared since run-11)
  - #551 fix/security-audit-2026-04-27 — CLEAN, NEW from app/forward-impact-kata bot (security supply-chain audit fix); 3 files
- **Unreleased changes:** none (all source-changed packages released same-day in run-11)
- **Workflow gap:** unchanged — libmacos@v0.1.0 + basecamp@v2.13.0 still held on `publish-npm.yml` smoke test EBADPLATFORM

### Observations

- PR #540 self-cleared from UNSTABLE → CLEAN — the orphan CANCELLED `vulnerability-scanning` check on `554e9127` no longer registers as failing. PM type=feat human gate is the only remaining barrier.
- New PR #551 from forward-impact-kata bot (security engineer) — fix(security) supply-chain audit coverage gaps. Type=`fix` with bot author = PM auto-merge candidate (not RE concern).
- Metrics show 6 consecutive flat days on `formatting_regressions_fixed` and `open_prs_needing_rebase` (both 0). `ci_status_green` `run_above` extends to 41.
- This is the first run of W18; W17 weekly log already finalized at run-11.

## 2026-04-27 — Run 13 (lint repair + 4-package release)

### Decision

| Field            | Record                                                                                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Main CI on `4697c266` (feat(synth) coherent agent teams) — Quality FAILED on `preserve-caught-error` lint rule (libsyntheticprose/src/engine/prose.js:178). Test/Security/Website all green. 4 open PRs (#460, #540, #551, #552 NEW). Diff `0d7c32b3..main`: 4 libraries with unreleased source changes — libconfig, libsyntheticprose, libsyntheticrender, libterrain. |
| **Alternatives** | (1) Repair main lint then assess — chosen. (2) Release first, fix lint after — rejected: never release from broken main. (3) Skip release until next cycle — rejected: 4 packages with shipped feat changes. |
| **Chosen**       | Apply mechanical lint fix to main (1 line, `{ cause: err }` add), wait for green, then cut 4-package release.                                         |
| **Rationale**    | Lint fix is mechanical (single `cause:` add per repo's canonical pattern at libresource/parser.js:178 and libcodegen/bin/fit-codegen.js:88). All 4 source-changed libs are pre-1.0 → patch bump regardless of feat/fix prefix. Caret ranges in dependents auto-satisfy patch bumps; no cascade needed. |

### Domain Snapshot

- **Main HEAD before run:** `4697c266` (feat(synth) coherent agent teams) — Quality FAILED
- **Main HEAD after run:** `a826c12e` (chore: bump packages for release) — all green
- **Lint fix commit:** `d3bd6f55` (fix(synth): preserve caught error cause in prose JSON parse)
- **Bump commit:** `a826c12e` (4 package.json bumps)
- **Open PRs:** 4 — #460, #540, #551, #552 (NEW). All have green checks. None need rebase (behind-only does not trigger per protocol).
- **Releases cut (4):**
  - libconfig 0.1.70 → 0.1.71 — tag `libconfig@v0.1.71` — publish run 25001232200 ✅
  - libsyntheticprose 0.1.15 → 0.1.16 — tag `libsyntheticprose@v0.1.16` — publish run 25001235404 ✅
  - libsyntheticrender 0.1.15 → 0.1.16 — tag `libsyntheticrender@v0.1.16` — publish run 25001236753 ✅
  - libterrain 0.1.18 → 0.1.19 — tag `libterrain@v0.1.19` — publish run 25001239792 ✅
- **Median merge → publish:** ~1.1 min (range 58–73s). All 4 publishes succeeded same-second window (parallel jobs).
- **Workflow gap:** unchanged — libmacos@v0.1.0 + basecamp@v2.13.0 still held on `publish-npm.yml` smoke test EBADPLATFORM.

### Observations

- The `preserve-caught-error` rule appears to be relatively new (no tag-search hits in 2025–early 2026 weekly logs). Author of `4697c266` (feat(synth)) introduced one new throw without `cause:` in prose.js:178 alongside other intentional changes — likely missed during local check. Canonical pattern in repo: `{ cause: err }` as second arg to `Error()`.
- Pre-1.0 cascade rules confirmed: caret ranges (`^0.1.0`, `^0.1.59`) auto-satisfy across patch range; no dependent updates needed for libterrain (which depends on libconfig, libsyntheticprose, libsyntheticrender). Confirmed by precedent commit `0d7c32b3` (run-11) which only bumped package.json files for changed packages, not their dependents.
- `npm version patch --no-git-tag-version` triggers a post-step `npm install` that fails on `libmacos` EBADPLATFORM (workflow-gap blocker leaking into local tooling). Workaround: directly edit `package.json` files. **Carry-forward observation for staff engineer**: the libmacos darwin-only platform is now blocking local `npm version` flows in addition to the publish smoke test.
- Metrics: `formatting_regressions_fixed=1` (first non-zero in 7 days), `packages_released=4`, `packages_with_unreleased_changes=0` post-release, `ci_status_green=1` (broke briefly mid-run, recovered to green on the same run). `run_above` for `ci_status_green` resets — main was red between `4697c266` and `d3bd6f55`.
- All 4 PRs (#460 review, #540 spec-660, #551 fix/security-audit, #552 NEW feat/600-bundle-recipes-publish-brew) have all checks SUCCESS. New PR #552 is from forward-impact-kata bot (staff engineer continuing the brew/recipe work — Step 1b–2). Behind main but no rebase needed (no merge conflicts implied; mergeStateStatus UNKNOWN until GitHub recomputes post-push).
