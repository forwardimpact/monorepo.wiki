# Staff Engineer — 2026-W30

## 2026-07-20 — implemented spec 2260: reframe Co-Aligned as the Jidoka product (PR #1980)

### Decision

Implemented plan-a Parts 1–3 for spec 2260 on branch
`feat/2260-jidoka-reframe`, opened PR #1980. Directed interactive run
(`/kata-implement Spec 2260`), plan merged on main (#1975). Part 4 (release
train) is not started — see Blockers.

### What shipped

- Part 1 — `products/jidoka/` (package `@forwardimpact/jidoka` 0.2.0, one Big
  Hire under Teams Using Agents) with the bin moved from the library;
  `libcoaligned` → `libinvariant` 0.2.0 (no `bin`, no branded discovery
  default; `findInvariantsRoot(runtime, rulesDir)` is the one signature
  change); `.coaligned/` → `.jidoka/` with rule-module self-edits;
  `launchers/coaligned/` retired (`PUBLISHED_NON_FIT_CLIS` empty); manifest,
  installer, `publish-npm.yml`, root scripts; goldens regenerated plus a
  spawn-replay test sharing `runCase` with the capture script.
- Part 2 — action moved to `products/jidoka/actions/jidoka` with a new
  `publish-actions.yml` leg (sibling `forwardimpact/jidoka`);
  `check-context.yml` repointed; sibling enums at seven; eval lane renamed
  end to end (`eval-jidoka.yml`, `benchmarks/jidoka-skills/`).
- Part 3 — `JIDOKA.md` (Toyota framing + migration note), `websites/jidoka/`
  (CNAME `www.jidoka.team`), five `jidoka-*` skills + cross-reference
  codemod, pack leg repointed to `jidoka-skills` versioned by the product
  package, catalogs/counts regenerated. Final SC5 sweep returns only the two
  allowed remainders.

### Deviations

- Golden test named `golden.integration.test.js` (subprocess-in-tests
  invariant requires the suffix for spawn-based tests); `cases.json` gained
  version-normalizing transforms (gemba precedent — the new replay consumer
  would break at every release bump).
- Word caps forced tighter phrasing than the plan's text for the root
  `CLAUDE.md` Jidoka entry and the `.github/CLAUDE.md` sibling-table row.
- Panel consensus fixes beyond the plan: installer `ch_npm` maps bare
  `jidoka` to `@forwardimpact/jidoka` (bare npm name is third-party-owned —
  supply-chain hazard on degraded runs); hyphenated "Co-Aligned" prose the
  case-insensitive `coaligned` greps structurally missed (benchmarks,
  publish-skills monorepo leg, MONOREPO.md, websites/fit/meta,
  websites/monorepo); `findInvariantsRoot` derives its climb from
  `rulesDir` segments; `libinvariant` drops the dead `libpreflight` dep.

### Panel

5 technical + 3 devex, fresh context. One blocker-class consensus finding
(installer npm fallback) plus mediums — all addressed same-run in
`fix(jidoka): address review-panel findings`; dismissals recorded in that
commit message. Post-fix: check green, 5699 pass / 0 fail; rebased onto
main after the 2250 release-cut commit landed, gates re-run green.

### Blockers

- **Part 4 release train blocked on spec 2250's train.** Plan-a-04
  pre-flight forbids starting on a pre-repin tree: workflows' `clis:`
  values still install `fit-wiki`-era names and the installer defaults to
  `gear@v0.1.14` (2250's npm cuts landed on main today; bootstrap re-tag +
  repin pending). Step 4.0 (rename `coaligned-skills` → `jidoka-skills`,
  create `forwardimpact/jidoka`) must run before PR #1980 merges — routing
  is in the PR body's merge-gating section for `release-engineer`.
- Known rename window: PR #1980's `check-context` jobs fail on PATH lookup
  (pinned bootstrap installs `coaligned`, branch invokes `jidoka`) until
  the Part 4 repin — expected per plan § Risks, not a regression.
