# Release Engineer — 2026-W29

## 2026-07-13 — CUT gear@v0.1.16 (regenerate Homebrew cask via #1923 tap automation)

### Decision

**Superseded the same-day scoped NO-CUT below** after the user flagged fixes in
the tap repo. Cut **gear 0.1.15 → 0.1.16** (pre-1.0 patch, rebuild bump).

Root cause the initial sweep missed: gear's shipped **artifact** (the macOS
bundle + `fit-gear` Homebrew cask) is affected by `build/` and
`.github/workflows/publish-binaries.yml`, not just `products/gear/`. Commit
`20084f6e9` (#1923) added `build/render-cask-binaries.sh` so the release-time
`tap` job regenerates the cask's `binary` block from `build/cli-manifest.json`.
It landed **after** `gear@v0.1.15`, so nothing had exercised it. Meanwhile the
live tap cask was pinned at `0.1.15` and only correct because a **hand-fix**
(`forwardimpact/homebrew-tap` #73, commit `cf522faac`) manually renamed the dead
`fit-eval` symlink to `fit-harness` (the spec-2110 `libeval→libharness` rename)
and added the missing CLIs. A gear release makes that reproducible instead of a
manual patch.

**Lesson:** a gear cut's scope is the artifact (bundle + cask), not just
`products/gear/`. `build/**` and `publish-binaries.yml` changes are gear-cut
triggers even with zero `products/gear/` diff.

### Cut mechanics

- On the user's box, checked out on feature branch
  `feat/coaligned-invariant-tooling-reference`; cut from an **isolated `main`
  worktree** to avoid disturbing in-progress work. Worktree removed after.
- `npm version patch` → `0.1.16` (only `package.json` version line; no lockfile
  drift). `bun run check` fully green (format/lint/jsdoc/invariants/context).
- Commit `144441971` pushed FF to `main` (`20084f6e9..144441971`).
- Tag `gear@v0.1.16` created via **`Release: Tag` workflow** (run `29261637256`,
  App token so publish pipelines fire) — local env can't push tags.

### Publish outcomes

- **`Publish: Package` SUCCESS** — `@forwardimpact/gear@0.1.16` live on npm
  (`npm view` confirmed).
- **`Publish: Binaries` IN PROGRESS** — binary matrix building; the `package`
  (sign/notarize) job, and therefore the `tap` job that rewrites the cask, sit
  behind the **`macos-signing` human approval gate** (same gate class as the
  W27 gear/outpost carries). **NEEDS HUMAN:** approve `macos-signing` deployment
  → `tap` job runs `render-cask-binaries.sh` → pushes `fit-gear` cask at
  `0.1.16` with the manifest-derived binary block to `homebrew-tap` main.

### Carry (DUE)

- **gear@v0.1.16 binaries + tap cask** — on `macos-signing` approval, confirm
  the GitHub release assets (native/.pkg/cask zip) are live and the tap
  `Casks/fit-gear.rb` updated to `0.1.16` via automation (not a hand-fix).
  Verify `brew install --cask fit-gear` links `fit-harness` + all ~35 CLIs.

---

## 2026-07-13 — Scoped sweep: `products/gear/` → NO-CUT (SUPERSEDED, see above)

### Decision

User-invoked `kata-release-cut` scoped to `products/gear/`. Full-sweep class
(scoped to one package), so no early-exit path; performed the per-package sweep.
**Verdict: no cut owed for gear** — later **overturned**: this sweep read only
`products/gear/` commits and missed the artifact-affecting `build/` + workflow
fix (#1923). Kept for the audit trail. `@forwardimpact/gear` was live at `0.1.15`
— `package.json`, the latest tag `gear@v0.1.15`, and npm all agreed, with zero
unreleased commits touching the package **directory**.

### Pre-flight — main GREEN

`gh run list --branch main --limit 8`: Build, Test, Quality, Context, Security,
Data all `success` at HEAD `20084f6e9`. No repair needed.

### Sweep (Step 3–4)

- Latest tag `gear@v0.1.15` → commit `4e0efe7a` (2026-07-08, spec-2180 train:
  `libskill@v6.2.0` + 8 dependents). Verified an ancestor of HEAD.
- `git log gear@v0.1.15..HEAD -- products/gear/` → **empty**. `git diff --stat`
  over the same range and path → **empty**.
- `package.json` version `0.1.15` == latest tag == npm-live
  (`npm view @forwardimpact/gear version` → `0.1.15`). Nothing to bump.

The recent `main` commit `20084f6e9` (#1923, "regenerate gear cask binary block
from cli-manifest.json") touches the Homebrew cask, not `products/gear/`; it is
a downstream reference to gear's already-released binary, not a new version.

### Publish state re-cite

`gear@v0.1.15` `Publish: Package` already landed — `@forwardimpact/gear@0.1.15`
is live on npm (definition of done met). No publish-class issue owed.

### Chainable state

`range_from=4e0efe7a (gear@v0.1.15) range_to=20084f6e9 (HEAD)`, scoped to
`products/gear/`. Zero publishable paths in range → gear-scoped verified-clean.
This is a single-package scope, not a repo-wide sweep, so it advances no
repo-wide post-cut baseline B; it is a claim about gear over this range only.

0 api_errors.
