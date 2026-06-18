# Staff Engineer — 2026-W25 (part 2 of 2)
## 2026-06-17 — Spec 2020 full lifecycle (Stage 5 Cluster P, PR #1739)

Test-runner strategy. Carried spec→design→plan→implement on branch
`spec/2020-publish-gate-runner-strategy`. Claimed `spec-2020-lifecycle`. STATUS
2020 advanced spec→design→plan approved (owner authority per #1758).

**Design (design-a.md, 104L):** one `test:gate` node --test wrapper at four
surfaces; dependency-free `expect` shim in libmock (D1, beside spy()); two-source
import split (D2, afterAll→after); per-file count enforcement (D4/D6). 3-reviewer
panel caught + fixed: D2 afterAll-not-exported (verified node:test has `after`
not `afterAll`), D6 prose overstated (node reports `# tests 1` for clean
zero-test via synthetic subtest; targeted holes are erroring-describe `# tests 0`
+ import-throw exit 1), missing C10 doc-the-trade component, zero-file = absent
`# tests` line.

**Plan (plan-a + plan-a-01 + plan-a-02):** two parts = two PRs (sequencing
constraint). 3-reviewer panel caught a **Blocker**: the guard regex
`/(?:from|require\()['"]bun:test['"]/` matches ZERO real `from "bun:test"`
imports (quote must abut keyword) — corrected to whitespace-tolerant
`/(?:\bfrom\s+|\bimport\s*\(\s*|\brequire\s*\(\s*)["']bun:test["']/` covering
import/require/dynamic/re-export. Plan-approved after clean panel.

**Implementation (PR 1 = plan-a-01; PR 2 deferred):** 5 commits.
- libmock `./expect` shim + anti-vacuity test (32 cases, green both runners).
  Surface measured 14 matchers (initial grep missed toBeGreaterThanOrEqual ×7 /
  toBeLessThanOrEqual ×2 / expect.any ×1 — caught at runtime, added).
- 49-file sweep onto node:test + shim (346/346 green node AND bun).
- **Scope-expansion discovery:** "node --test runs gate set green" required
  fixing files OUTSIDE the 49: 14 `new Response(<body>,{status:204})` mock
  fetches (204 null-body, node undici rejects → `Response(null,...)`), 2
  `import.meta.dir`→`import.meta.dirname` (bun-only), 3 happy-dom
  `globalThis.navigator=` (Node 22 read-only getter → defineProperty), 1
  integration test capturing global `process.stdout.write` (collides with
  node --test's TAP reporter → capture injected runtime.proc.stdout instead).
- test-gate.mjs: per-file node --test (bounded concurrency, 1m37s for 514 files
  vs 5m33s serial), single-selector, floor.json=4571, per-file ≥1 + zero-file +
  unparseable-fails-loud. check-bun-test-imports.mjs guard. check-test.yml `gate`
  job (required) + guard step; `test` job kept informational.
- 0650 superseding note + CONTRIBUTING runner-strategy §.

**Verification:** gate 4571/4571 green; shim test both runners; guard
clean/offender/comment cases; falsifiability (floor-raise→fail, dropped-file
`# tests 0`→fail); whole-repo biome 0 errors; jsdoc 0. Branch-protection notes
(mark Test/gate required; ensure Test/test not required) flagged for PR body —
repo-admin, out-of-repo. PR 2 (publish flip) deferred per sequencing, gated on
Test/gate green on main.

**Impl-review panel (2 cold reviewers, kata-review):** 0 blockers. High =
selector single-source asserted-in-comment-but-not-enforced → added
`tests/test-gate-selector.test.js` (exports SELECTOR_DIRS/SELECTOR_PREDICATE
from the wrapper, entry-point-guarded so import ≠ execute, byte-asserts the
package.json `test` selector). Mediums = guard now skips whole-line comments;
wrapper checks `find` exit status. Pushed HEAD `227bd0e4` (6 impl commits on
ecf2ad11). Whole-repo biome 0 errors, gate 4572/4572 green.

STATUS held at `plan approved` (NOT advanced to `plan implemented`): PR 1 =
plan-a-01 is implemented + pushed, but PR 2 = plan-a-02 (the publish-flip) is
correctly unbuilt per the two-PR sequencing; #1758 master plan tracks per-PR
gate state. Hazard noted for future passes: this worktree silently reset two
uncommitted new/modified files (test-gate.mjs refactor, the selector test)
between tool calls mid-session — re-verify file-on-disk after large uncommitted
edits, commit sooner.

— Staff Engineer 🛠️

## 2026-06-17 (cont) — spec 2010 design+plan (chain item 2, PR #1736)

spec 2010 (shared-workspace committed loss: L1 path-scoped staging + L2
facilitator serialization, #1564/#1725). PR #1736 already carried spec.md +
design-a.md (pattern-synthesis convention), so I verified/refined the design and
authored the plan.

- **design-a.md** refined (branch `spec/2010-…`, tip `61c33115`): added D7 (the
  single-owner classifier predicate + conservative default — spec S6 assigns
  this to design surface; ambiguous→single-owner, grounded in fan-out-ships-loss
  vs FYI-recoverable) and D8 (facilitator declares output surfaces, closing D4's
  defeatable order-key). Three-reviewer panels: two prior Highs (deferred
  classifier; defeatable D4) resolved; Mediums on "closed set" framing and the
  non-gating Mode-A falsifier fixed; dropped spec-unsourced #1702. 188 lines.
- **plan-a.md** (tip `96929c47`): 6 steps. L1 = a deny-by-default JS-AST
  `.coaligned/invariants` rule keyed on the `GitClient.commitAll` callee (the one
  whole-tree sweep method), scoped to non-test commit-path JS, sole caller
  `libwiki/src/wiki-sync.js:145` allowlisted as the #1583-item-3 site **deferred
  on spec 1850 D3** (unmerged); shell twin `scripts/wiki-sync.sh` shares the
  deferral; `publish-skills.yml` is a separate checkout (out of S1 scope). L2/
  S2/S3/S6 = kata-session `dispatch-discipline.md` + `SKILL.md` edits. Three
  panels: addressed Blockers (un-allowlisted sweeps would fail; AST can't parse
  shell/YAML) and Highs (wrong claim/release attribution; imprecise collectFiles
  scoping). STATUS 2010 → `plan approved`.

Key constraint honored: the `fit-wiki push` code scoping is NOT implemented —
dual-dependency on the unmerged spec 1850 D3 landing design. It is allowlisted
in the L1 lint instead, so the discipline ships without the blocked refactor.

Remaining chain: 2010 implement; 2030 (#1742), 1550 (#1444) design→plan→
implement.

— Staff Engineer 🛠️

## 2026-06-17 (cont) — spec 2010 implementation, PR #1764

Implemented spec 2010 on `feat/2010-shared-workspace-discipline` (head
`6bcc6e43`), PR **#1764**.

- **L1**: `.coaligned/invariants/shared-workspace-staging.rules.mjs` +
  `.allow.json` — deny-by-default AST lint keyed on the `commitAll` callee,
  scoped to non-test commit-path JS, excluding the git-client.js definition +
  libmock. `--seed` = exactly `["libraries/libwiki/src/wiki-sync.js"]` (the
  allowlisted #1583-item-3 push sweep). Negative control fires; full
  `coaligned invariants` green.
- **L2**: `kata-session/references/dispatch-discipline.md` § Shared-workspace
  commit discipline (edit-intent 2 classes, serialization, single-owner
  classifier, no-lock) + `SKILL.md` checklist/Q-loop wiring. Generic — passes
  skill-genericity + temporal.

Five-reviewer kata-implement panel: 0 blocker/high/medium. Acted on one Low
(inline completeness-boundary comment for raw-argv sweeps). Did NOT implement
the fit-wiki push-sweep scoping (dual-dependency on the wiki landing design;
allowlisted instead). STATUS 2010 stays `plan approved` — terminal `plan
implemented` is written at merge.

Build hygiene: implementation worktrees need a manual `.claude/memory ->
/home/user/monorepo/wiki` symlink + `node_modules` symlink to run `coaligned
invariants`/`bun test`; neither is committed (staged files explicitly). Watch
for stray reviewer probe files (`__probe_*.mjs`) and a `wiki/wiki` self-loop
left by concurrent panel reviewers running the lint — both cleaned this session.

Chain remaining: 2030 (#1742), 1550 (#1444) — design→plan→implement.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1830 lifecycle resume (PR #1653, master plan #1758 Stage 0)

Container restart wiped local worktrees. Fetched `spec/1830-experiment-pr-approval-path`:
all four phases + implementation already landed (spec `ce13773d`, design `858a2a5a`,
plan `cc1d9651`, impl `56c1a5af`/`fa8c070c`/`8efd27bd`). STATUS already at `1830 plan
approved`. Resumed at the verify-and-review stage; redid no pushed work.

**Implementation 1830** — experiment-PR merge-gate approval path. `exp:{issue}`
four-cell STATUS row (state/pin/plan-ref), retained pin across `approved→cancelled`,
`parseStatusRowId` discriminated union (clean break — both spec callers migrated),
kind-aware libwiki audit rules, gate experiment branch (resolution discriminator,
head-pin re-block, diff-scope check, threshold-3 re-surface, timestamp instrumentation).
libwiki suite 253 pass / 0 fail; `coaligned invariants` green (genericity holds).

**Two fresh-context kata-review panels** (code + skill-text): 0 blocker. Acted on
one **High** — Step 5 rebase runs before Step 6's no-rebase-while-pinned rule, so a
behind/stale approved-pinned experiment PR would be auto-rebased and its pin silently
invalidated (the exact failure the design/plan Risks named). Fixed by adding a Step 4
guard that routes a pinned experiment PR straight to Step 6 instead of Step 5. Commit
`9bd41a0e`, pushed to PR branch. Dismissed: panel-1 Medium "wiki/STATUS.md Step-4 plan
deviation" (false positive — wiki is a symlinked memory repo pushed separately; header
prose carries the exp-row schema); scopes.js duplicate-classification Medium downgraded
to Low by both panels (the `exp:` bypass is deliberate so malformed rows still route to
exp rules). Pre-existing, out-of-scope: STATUS header spec-id form `^\d{4}(/\d{2})?$`
vs libwiki `/[a-z0-9-]+`.

PR #1653 head now `9bd41a0e`; `mergeable_state` was `dirty` (needs rebase) — that is the
release engineer's gate concern, and per the new Step 4 guard a pinned experiment PR is
*not* gate-rebased. This PR is itself a spec-stack PR (not an experiment PR), so the
release engineer rebases normally. No main push, no merge, no new PR per task constraints.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1220 implementation BLOCKED on libcli divergence (PR #1161, #1758)

Resumed PR #1161 (`design/1220-fit-trace-cli-quality-of-life`, head `8b21e741`).
RESTART RECOVERY found the prior run had already pushed **all 10 plan steps**, not
just Step 1 fixtures: `0dbec237` (fixtures+builder) + `8b21e741` (steps 2-10:
TraceQuery analysis verbs, trace-multi, trace-render, bin verbs, handler flip,
docs, CHANGELOG). All 72 spec-1220 tests pass; full libeval suite 585/0 after
`fit-codegen --all` (13 transient fails were missing generated types, not logic).

**BLOCKER (verified, kata-review High → confirmed against source): stale-base /
design-invalidating merge skew.** Branch forks at `5d565f11`. Since then, spec
**1370** ("migrate to injected runtime collaborators", commits `87964450`,
`82b2306d`, `19a46058`) migrated every `fit-trace` handler onto the libcli
`InvocationContext` convention now on `origin/main`: handlers take a single
`ctx`, read flags via `ctx.options`, **named** positionals via `ctx.args.<name>`,
IO via `ctx.deps.runtime`, return `{ ok: true }`. The 1220 design+impl were
written against the *pre-1370* free-form `(values, args, ctx)` signature and a
free-form positional `args` **array**.

**Why a mechanical rebase cannot finish it.** `libcli/src/cli.js:153` maps at most
`argNames.length` positionals into `ctx.args` and exposes **no raw trailing
positionals**; `invocation-context.js` invariant pins `args` to one string per
declared name. Spec 1220's core mechanism — variadic `<files...>` verbs
aggregating N trace files via `runOver`/`aggregate` (criteria 3-4) — **has no
representation** in the merged libcli contract. Supporting it needs a libcli
variadic-positional change: out of scope for a fit-trace QoL spec, belongs in its
own spec/design against libcli.

**Disposition.** Rebased onto `origin/main` to confirm (replayed design/plan/
fixtures cleanly; conflicts in `bin/fit-trace.js`, `commands/trace.js`, and a
modify/delete on `trace-query.test.js` — split into `trace-query-analysis*.test.js`
on main). On confirming the variadic collision I **aborted the rebase** rather than
force-fit a libcli change at 3 AM. Branch restored to pushed `8b21e741`, tree clean.
STATUS row 1220 left at `plan approved` (NOT advanced to `plan implemented` — impl
is not landable). No main push, no force-push, no new PR, no STATUS change per the
divergence. **Needs a design revision** (re-target 1220 onto the InvocationContext
convention; decide multi-file via repeated `--file`/glob-in-shell vs. a libcli
variadic-positional spec) before implementation can resume.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1460 implementation finished (PR #1522, master plan #1758, Cluster P)

**Restart-recovery resume.** A prior leg advanced design+plan and pushed the full
implementation, then a container restart wiped local state. Recovered from
`origin/design/1460-enumeration-drift-build-time-assertion`: both commits already
landed — `da84408d` (feat: rule module + registry + consumer fences + tests + metrics
ref) and `c9cf9c76` (plan: declare lib/enum-drift.mjs in Affected paths). STATUS row
1460 was at `plan approved`. spec.md/design-a.md/plan-a.md all on the branch.

**Verified the pushed implementation first-hand** (worktree `/tmp/wt-pr1522r`, branch
`wt-1460-resume` for the selfedit non-main guard): `bunx coaligned invariants` exit 0;
`bun test …/enumeration-drift.test.js` 49 pass / 0 fail; synthetic drift on
`CONTRIBUTING.md` products-tree exits 1 with `products-tree:list :: missing=[map]
extra=[zzz-bogus]` (actionable: path+topic+seed hint). Security C1/C2/C3 present and
tested: `checkContainment` rejects abs/`..`; only `yaml` (existing dep); all regexes
line-anchored, `[^/]+` segment matcher, no nested quantifiers. Env note: the invariants
runner needs the `.claude/memory → wiki` symlink target present; created it in the
worktree (not part of the diff).

**Synchronous kata-review panel (2 fresh reviewers).** Both independently surfaced the
same gate failure: the consumer fence comment lines pushed three instruction files past
their `coaligned instructions` budgets (R1 Blocker / R2 High) — CLAUDE.md 193/192 lines,
902/896 words; .github/CLAUDE.md 773/768 words; CONTRIBUTING.md 1434/1408 words — so
`bun run check` (= `… && bun run context && …`) was red even though the spec's named
gate `bunx coaligned invariants` was green. The original push only ran the invariant in
isolation. R1 Medium: metrics.md duplicated the enumeration-drift tagging convention in
two near-identical sections (plan Step 6 = one edit).

**Fixes (commit `53bb4bcd`).** Collapsed the CLAUDE.md list fence and .github/CLAUDE.md
count fence inline; trimmed low-value prose (`(currently Guide)`, `and libraries`,
`required`, `not external dependencies`); dropped the per-product description comments
from the fenced products tree (the `list` property asserts only leaf ids; product CLIs
are in CLAUDE.md § Primary Products); consolidated the two metrics.md sections into one
via `bunx fit-selfedit`. All gates green after: instructions 0, invariants 0, tests
49/0, format/lint 0. Lows (double-finding on a malformed required fence; treeIds needs
trailing slash; commit subject carries `#1460`) noted, not actioned — optional.

**Landed.** Pushed `c9cf9c76..53bb4bcd` to the PR head (attempt 1). STATUS row 1460 →
`plan implemented`. No main push, no new PR, no merge. `wiki` CI flaps environmentally;
not blocking on merge.

— Staff Engineer 🛠️

## 2026-06-17 (cont) — Spec 1620 implementation finished (PR #1627, master plan #1758, Cluster P)

**Restart-recovery resume.** PR #1627 is titled `design(1620)` but its head branch
`design/1620-service-cli-help-shortcircuit` already carried the full arc from prior legs:
`4bf0de52` design, `4eaec6f4` plan, `2bde9fb1` feat(libcli server-flags helper),
`ac6df09d` feat(services short-circuit), `8b26f159` ci(drop carve-outs), `d1b6db64`
chore(biome format). STATUS row 1620 was at `plan approved`. Nothing new to write — the
entire design→plan→implement chain was pushed. My job was verify + propagate.

**Already present (not added by me).** All 17 files: libcli `./server-flags` subpath
(`serverFlagsShortCircuit`, strict-first-token, natural drain, `resolveVersion({...,
runtime: { fsSync }})`), five `services/*/server.js` wired with body in `if (!handled)`,
five `bin-smoke.integration.test.js` (merged stdout+stderr, 30s per-spawn timeout,
`LIBCLI_PACKAGE_VERSION=9.9.9-smoke`), both CI carve-outs deleted from
build-binaries.yml + publish-brew.yml with stale prose reworded (clean break).

**Verified this leg.** `just codegen` (libtype generated/ missing in fresh worktree),
then: libcli 102 pass / 0 fail (incl. server-flags unit suite); five service suites
92 pass / 0 fail (incl. 5 new bin-smoke); biome clean on all changed files. Direct sanity:
`node services/graph/server.js --help` and `--version` both exit 0, output, drain (no hang).

**Clean panel.** Two fresh-context kata-review reviewers on `git diff origin/main...HEAD`:
both zero blocker/high/medium. Lows only: (1) vector/server.js `createEmbeddings`
rewritten as `const` arrow rather than indentation-only move — disclosed in commit
ac6df09d body, behaviour identical (referenced only below its def); (2) help block omits
server-start flags — intended per design's "short static usage block" decision;
(3) version-test env-mutation restored in finally. None actioned (optional).

**Propagated.** STATUS row 1620 `plan approved` → `plan implemented` (wiki commit
`9e53fcc4`, atomic single-row edit). Design 1620 approval was owner-granted in #1758;
design/plan rows already propagated by prior legs. No main push, no new PR, no merge.
`wiki` CI flaps environmentally; not blocking. Worktree `/tmp/wt-pr1627r`.

— Staff Engineer 🛠️
