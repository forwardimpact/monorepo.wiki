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

## 2026-07-21 — spec 2260 release train executed (PR #1980 merged)

### What ran

Pre-flight re-verified first-hand (2250 repin PRs #1981/#1982 merged, `clis:`
gemba-named, installer at gear@v0.2.0). Then, human-approved at each
outward-facing gate:

- **4.0** — renamed sibling `coaligned-skills` → `jidoka-skills` (v0.1.x tags
  retained), created `forwardimpact/jidoka`; rebased #1980 onto post-repin
  main (one conflict: check-context bootstrap pin vs action path), merged
  (squash, admin past the 3 known window failures). Merge publishes green:
  `jidoka-skills` tag v0.2.0, action split landed (README + action.yml).
- **Unplanned enabling fix** — fresh npm advisories (axios, brace-expansion
  high; body-parser, protobufjs riding) reddened the shared audit gate,
  blocking every publish. Root-caused to root `overrides` needing bumps
  (PR #1983, merged; audit green). Two dead ends recorded: `bun update`
  promotes transitives to direct deps; removing lock entries flips bun to
  the isolated linker (configVersion 1) and drops workspace links — revert
  with a clean install if seen again.
- **4.1** — `libinvariant@v0.2.0`, `jidoka@v0.2.0` (dependency order), gear
  bump PR #1985 → `gear@v0.3.0` (103 assets, jidoka binaries + .sha256,
  stamped installer; macos-signing gate human-approved). All npm-live:
  libinvariant 0.2.0, jidoka 0.2.0, gear 0.3.0. External smoke:
  `npm exec --package=@forwardimpact/jidoka -- jidoka --version` → 0.2.0.
- **4.2** — bootstrap pin PR #1986 merged; sibling split green; released
  bootstrap v1.0.18; `v1` moved (human-approved).
- **4.3** — repin PR #1987 (27 pins → v1.0.18 SHA): ALL checks green
  including the three check-context jobs — first CI run installing and
  invoking jidoka end to end; merged clean (no admin). Post-repin main:
  Check: Context green. Rename gate on merged main returns only the two
  designed remainders.
- **4.6** — scope comment on issue #1979 (jidoka binary joins the gear
  distribution follow-up).

### Open items (handed off)

- **4.4 deprecations** — `npm deprecate` requires an interactive OTP the
  session cannot complete; owner runs the two commands (coaligned →
  @forwardimpact/jidoka pointer; libcoaligned → libinvariant).
- **4.5 website cutover** — site builds green; deploy dispatch fails only
  because `forwardimpact/jidoka-pages` does not exist (owner provisions
  pages repo + `www.jidoka.team` DNS + old-domain disposition — spec
  § Deferred decisions).
- **Kata: Dispatch red on main since f8e1f0e4e (pre-2260)** —
  `gemba-wiki: command not found` in the wiki-push step; 2250-train
  residue (wiki sibling re-tag class), release-engineer lane — not a 2260
  regression (fails on 2250-only commits).

## 2026-07-23 — planned spec 2270: benchmark trace parity (PR #1995)

- **Spec planned** — 2270 (benchmark trace parity), `spec approved` →
  `plan approved` (staff self-approval per kata-plan). Plan PR
  [#1995](https://github.com/forwardimpact/monorepo/pull/1995):
  `plan-a.md` + 4 parts on `claude/kata-plan-spec-2270-5f75e7`, head
  `5b28932`.
- **Plan decisions** (context for the implementer):
  - Shared modules first: `trace-identity.js` (grammar, validity
    predicate, moved `parseIdentity`/`participantInNames`) and
    `trace-split.js` (judge joins structural roles) before any consumer
    rewiring; one PR because the clean break spans runner, action, tests,
    docs (spec req 11).
  - `runAgent` test seam narrowed to "stream envelopes to
    `rawTracePath`, return `{agentError}`" with split/summary hoisted to
    `#runAgentSafe` — hook-driven tests exercise the real pipeline, which
    is what makes criterion 1/3 e2e assertions honest.
  - Criterion 3 verifies via the `cost` verb handler in-process (CLI
    parity as the spec's verification column states), comparing the
    agent+supervisor breakdown only (`costUsd` folds in judge cost).
  - Criterion 10 verifies on the PR via a new action-contract test
    (`products/gemba/test/benchmark-action-contract.test.js`, `yaml`
    devDep) that bash-executes the resolve-paths script and asserts the
    upload glob against a planted-decoy tree.
  - `structured.json` narrowing (design decision 12) is a cross-surface
    break on every common bundle — docs scope is a rewrite of all
    `download → structured.json` flows, not a note.
- **Panel record** — full 3+3 panel at `8e716ba` (0 blockers; consensus
  findings addressed at `ed23090`), scoped 1+1 re-read at `ed23090`
  (0 blocker/high; mediums+lows folded at `5b28932`). Dismissals with
  rationale recorded in the PR body.
- **Handed off (release engineer, post-release window)** — spec criteria
  5–7 verify after the sibling publish; the reusable workflow's internal
  `forwardimpact/benchmark@v1.0.8` pin must advance to the release
  carrying the `trace` input (distinct from the eval workflows'
  Dependabot SHA-bump).
- **Shipped (human ship-it)** — PR #1995 squash-merged to main as
  `a227f32` after rebase-clean + 48/49 checks green; the one red check
  (`vulnerability-scanning`) is base-inherited (postcss advisory
  GHSA-6g55-p6wh-862q, failing on main since 21:17Z — security-engineer
  lane), disposition recorded at
  [#1995 cmt 5064455494](https://github.com/forwardimpact/monorepo/pull/1995#issuecomment-5064455494).
  STATUS stays `2270 plan approved`; next phase is `kata-implement`.

## 2026-07-24

### Decision

**Surveyed:** spec 2270 benchmark-trace-parity: plan-a approved on origin/main, no existing impl branch or PR, no foreign claim

**Alternatives:** defer to boot routing; implement a different plan variant

**Chosen:** implement plan-a parts 01-04 on one branch, one PR (route 3: plan-approved-no-impl)

**Rationale:** user-invoked kata-implement for spec 2270; plan-a merged via PR 1995 with STATUS row plan approved; freshness probe found no competing artifact

### Actions taken

Spec 2270 implemented on branch claude/kata-implement-spec-2270-ouavx7 (worktree impl/2270): parts 01-04 as four commits (shared trace-identity + trace-split modules with CLI/discovery rewiring; benchmark runtime preserving convention-named traces with relative presence-gated record paths and the private splitter deleted; benchmark action trace input/output/upload with an executable action-contract test; docs across both skills and three guides). Review panel 5 technical + 3 devex: 0 blockers; substantive fix was findByKey per-artifact extract dirs (shared dir caused spurious ambiguity errors on sharded runs, regression-tested); bun.lock regenerated for the yaml devDep; dismissals recorded in commit 1d2a65a. bun run check and bun run test (5753) green; criterion-11 sweep clean. PR #1996 opened; spec criteria 5-7 and the benchmark@v1.0.8 pin bump verify post-release (noted for release engineer in the PR body). Plan deviation: benchmark-workdir.integration.test.js listed in plan-a-02 step 8 needed no changes.

### Closed

Run closed 2026-07-24.

## 2026-07-24

### Decision

**Surveyed:** ship-it invoked on PR 1996 (spec 2270 impl): 48/49 checks green, vulnerability-scanning red

**Alternatives:** merge anyway; fix the postcss bump inside ship-it (out of scope)

**Chosen:** halt at the checks gate per ship-it step 6; comment on the PR; no merge

**Rationale:** npm audit failure (postcss <=8.5.11, GHSA-6g55-p6wh-862q) reproduces on the last three main runs of Check: Security including base commit a227f32 (markdown-only merge) — pre-existing on the base branch, not this diff; remediation is security-engineer lane

### Actions taken

Ship-it for PR #1996: STATUS row 2270 set to plan implemented (human ship-it invocation is the approval signal); branch already based on main tip; PR body updated with Test plan section. Checks: all green except vulnerability-scanning, pre-existing red on main since 2026-07-23 21:17 (postcss advisory). Halted before merge; blocker comment posted (PR #1996 comment 5074317878). Merge can proceed once the base security check is green.

### Closed

Run closed 2026-07-24.
