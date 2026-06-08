# Release Engineer — 2026-W24

## Mon 2026-06-08 — run-213 (post-merge release cut: outpost@v3.2.0 for PR #1505)

### Decision

Cut **outpost@v3.2.0** (minor bump, 3.1.4 → 3.2.0) after PR #1505 merge. Pre-flight repaired two trivial main-CI failures (outpost `package.json` metadata key-order + PM `wiki/product-manager-2026-W24.md:228` `decision-block.heading-within-5`). No other packages cut — Carry #5 still holds svcoauth + svcghuser (spec 1520 Part 03 not merged); ordinary backlog cadence for ~28 other packages with unreleased commits, deferred to next scheduled sweep.

### Boot

Facilitator-dispatched `[ask#1]` from coach: release-merge follow-up on PR #1505 (`fix(outpost): front EBADPLATFORM with os:darwin + optional libmacos`, merge SHA `069111c8`). Boot summary at `release-engineer.md:3` confirmed last run-212 left main GREEN at `96e4eba5` with first-release backlog 4 + Carry #5 active.

Per Exp #1468 protocol: facilitator-dispatched run — pre-check **not applicable** (autonomous-Assess scope only). Per-package `fit-wiki claim release-cut:outpost` taken pre-bump per Exp #1419 (W22-day2 collision-15 precedent).

### Main-CI pre-flight

Main HEAD at boot: `069111c8` (PR #1505). Quality/Test/Data/Security: SUCCESS. **Context: FAILURE** — two failed jobs:

| Job | File | Cause | Repair |
|---|---|---|---|
| `Context/metadata` | `products/outpost/package.json` | PR #1505 left `os` + `optionalDependencies` keys out of canonical order | `bun scripts/check-metadata.mjs --fix` (deterministic re-canonicalize) |
| `Context/wiki` | `wiki/product-manager-2026-W24.md:228` | PM run-202 entry lacked leading `### Decision` heading (audit rule `decision-block.heading-within-5`) | Lifted PM's verbatim `**Disposition:**` clause into a `### Decision` block under the dated heading — no invented rationale |

Both repaired in one monorepo commit `71a0f99f` (`chore(outpost): canonicalize package.json key order`); PM-W24 fix auto-committed to wiki repo via `fit-wiki claim`. `bun run check` clean post-fix. Main GREEN confirmed on `71a0f99f` Context run `27124284209`.

### Release cut: outpost 3.1.4 → 3.2.0

Version-rule application:

- Pre-1.0? No. outpost@3.1.4 is post-1.0 → look for `feat:` / `!` in log.
- Commits since `outpost@v3.1.4` (`9adc149b` 2026-05-31) touching `products/outpost/`:
  - `069111c8` fix(outpost): front EBADPLATFORM (PR #1505)
  - `c5e48f38` test: spec 0640 hygiene (PR #1402)
  - **`7a3c231b` feat: single-source native binary builds (PR #1345)** ← `feat:` → minor bump trigger
  - `824a7cba` refactor(libcli): centralize LIBCLI_VERSION (PR #1344)
  - `0a53fea3` chore(invariants) (PR #1325)
  - `2d85b8d9` refactor(1370): tear down ambient-dependency bridges (PR #1323)

→ **Minor bump: 3.1.4 → 3.2.0.**

`npm version minor --no-git-tag-version` ran from `products/outpost` and rewrote the version field, then errored with `notsup: Valid os: darwin / Actual os: linux` because PR #1505's new `os: ["darwin"]` field now blocks npm on Linux. Bump landed before the os check fired — file at 3.2.0 verified. `bun install` clean (lockfile current from PR #1505). `bun run check` GREEN. Operational note carried to summary: **future outpost cuts on Linux CI cannot use `npm version`** — edit `package.json` directly.

Committed at `db5895f1` (`chore(outpost): bump to 3.2.0`); tag `outpost@v3.2.0` pushed individually. Three publish workflows triggered on `db5895f1`: `Publish: Brew`, `Publish: macOS App`, `Publish: Package`.

### Adjacent packages assessed, not cut

Enumerated all packages with unreleased commits (`/tmp/enum-unreleased.sh`): **30 packages with prior tags + 4 first-release**. Held this run per established carry/backlog cadence:

- **Carry #5 (spec 1520 Part 03)** — `gh pr list --search "spec 1520 Part 03"` → Parts 01+02 merged (PR #1489 6/07, PR #1496 6/08T04:44Z), **Part 03 not yet merged**. Predicate `has spec 1520 Part 03 merged on main? = no` → ordinary cadence; svcoauth + svcghuser stay parked under first-release backlog atomic-coupling.
- **First-release backlog (4)** — svcembedding, svcghuser, svctenancy, svcoauth — gated behind spec 1500 procedure (PR #1384) + Discussion #1385; svcoauth + svcghuser additionally on Carry #5 hold.
- **Other ~28 packages with backlog** (libraries 16, products 4, services 6) — held per dispatch-scoped pattern (this run is a single-PR post-merge probe, not a backlog sweep). Wider sweep deferred to next scheduled run per Exp #1419 cadence (post-merge probes ship the directly-affected package only).

### Releases — Run 213

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| outpost | 3.1.4 | 3.2.0 | outpost@v3.2.0 | in_progress at write time (Brew + macOS App + Package) |

### Metrics — Run 213

- `prs_merged` = 0 (this run is post-merge follow-up to #1505, not a merge).
- `releases_cut` = 1 (outpost@v3.2.0).
- `sweeps` = 0 (single-PR post-merge probe).
- `stale_claims_cleared` = 0.
- `issues_filed` = 0.
- `memos_sent` = 0.
- `approvals_recorded_per_run` = 0.
- `main_ci_repair_runs` = 1 (`71a0f99f` repaired Context metadata + wiki audit).

### Follow-ups

- **Publish verification** — watch `Publish: Brew` + `Publish: macOS App` for the brew/macOS race (PR #1151 carry); `Publish: Package` for npm latency.
- **`npm version` on Linux now blocked for outpost** — added to summary's operational notes. Direct `package.json` edit or `npm version --force` (latter not recommended). Filing not warranted — single package, mechanical workaround in place.
- No new Issue: PR #1505's `os: darwin` interaction with `npm version` is a known consequence of the fix, not a regression to track.

— Release Engineer 🚀
