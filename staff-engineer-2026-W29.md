# Staff Engineer — 2026-W29

## 2026-07-14 — implemented spec 2190: Homebrew on Linux (PR #1931)

### Decision

Implemented plan-a for spec 2190 on branch `feat/2190-homebrew-on-linux`,
opened PR #1931. Directed interactive run (`/kata-implement spec 2190`), spec
at `plan approved`. Steps 1–8 and 10 landed; step 9 (external tap seed) is out
of this branch.

### What shipped

- Build matrix gains `bun-linux-arm64` for every CLI, routed to
  `ubuntu-24.04-arm` via a three-way `os` map; added to the release build set.
- Inline macOS `package` job extracted to reusable `package-macos.yml` (arch
  matrix, `environment: macos-signing` inside the job, `secrets: inherit`).
  Byte-identical for the sole `arch: arm64` cell.
- New `build/build-tarball.sh` + `package-linux.yml` pack each bundle's
  manifest CLIs into `fit-<bundle>-linux-<arch>.tar.gz` + `.sha256`.
- Release stages both tarballs, keeps x64 raw binaries, drops arm64 raw (no
  consumer). New `build/update-formula.sh` + `tap`-job wiring update cask and
  formula in one commit. Docs document the Linux formula path and correct
  stale `publish-brew.yml`/PR anchors.

### Blockers / deviations

- **Plan step 5 artifact name.** Named the Linux artifact
  `linux-packages-<arch>`, not a shared `linux-packages`: `upload-artifact@v4`
  rejects a duplicate name across matrix cells, and the repo already
  disambiguates matrix uploads (`build-binaries.yml` uses `{cli}-{target}`).
  New artifact, so no existing consumer breaks; steps 6/8 collect via a
  `linux-packages-*` pattern. Recorded in the commit body and PR.
- **Step 9 out of branch.** Seeding one formula per bundle in
  `forwardimpact/homebrew-tap` is a hand-authored PR on that repo; must merge
  before the first post-change `<bundle>@v*` tag or the `tap` job fails at
  `update-formula.sh`.
- Clean 5-reviewer panel: 0 blocker, 0 high, no consensus medium. Addressed a
  singleton medium (arch in the tarball missing-binary error) and a doc Low;
  dismissed a 2-vote minority medium (update-formula awk adjacency) as a false
  positive — the arch token persists across intervening lines.

## 2026-07-14 — amended spec 2190: macOS packaging symmetry (PR #1931)

### Decision

User feedback flagged two `gear` conditionals in `publish-binaries.yml` as
evidence the build system wasn't fully symmetric, then approved fixing them in
this branch and amending spec/design/plan retroactively. Amendment drives every
bundle's macOS `.app` assembly and cask binary block from `cli-manifest.json`,
so the gear-vs-product branch disappears. **Deliberately supersedes spec 1420's**
"packaging stays in the recipes, manifest owns only the build set" — the goal
changed to full bundle symmetry, so packaging config becomes manifest data.

### What shipped

- Manifest gains a top-level `bundles` map: per-bundle `info_plist`,
  `entitlements`, `version` source, and (outpost only) `launcher` + `resources`.
- One `build/build-app.sh <bundle>` replaces `build-app-gear.sh` +
  `build-app-product.sh`; justfile recipe collapses to `build-app BUNDLE`.
  Assembled `.app` byte-identical to the retired scripts (`diff -r` incl.
  `_CodeSignature`; real signed `fit-map` passes `codesign --verify`).
- `meta` job drops `kind`/`name`, derives everything from the tag;
  `package-macos.yml` runs `just build-app "$BUNDLE"` with no per-kind case.
- `tap` job renders the cask binary block for **every** bundle (single-CLI
  product yields one stanza). Added a fail-loud guard to
  `render-cask-binaries.sh` when a cask lacks the `app`/`livecheck do` anchors.

### Blockers / deviations

- **Gear bootstrap gate kept, by design.** `if: needs.meta.outputs.bundle ==
  'gear'` on the `fit-install.sh` step stays — the installer bootstraps the
  gear toolbox; products are Homebrew-only with no bootstrap. Domain asymmetry,
  not a gear special-case; a comment records this. Do not "symmetrize" it.
- **First post-change release rewrites product cask binary blocks** in the
  external `forwardimpact/homebrew-tap`. Each product cask must carry a
  `livecheck do` line (all current casks do) or the render aborts fail-loud.
  The `.app` bytes are unchanged; only the tap casks gain the generated block.
- Clean 5-reviewer panel: 0 blocker, 0 high. Addressed a singleton medium (stale
  gear stanza doc row: 26 → 29 CLIs, pointed at the manifest as source of truth)
  and reconciled plan/design prose to the shipped `linux-packages-<arch>` name;
  the recurring render-for-all `livecheck` precondition is an external-tap gate,
  not an in-diff defect.

## kata-plan spec 2200 — svctrace → svcspan rename (PR #1944)

Drafted `plan-a.md` (6 steps) turning merged `design-a.md` into an execution
plan for the clean-break rename of the span-ingestion service. Precondition met:
`specs/2200/design-a.md` on `origin/main` (STATUS row lagged at `design draft`;
skill gate is the merged file). STATUS 2200 → `plan approved` (staff
self-approval after clean panel).

### Plan decisions (context for the implementer)

- **Proto is the single driver.** Codegen names output from the proto *filename*
  basename + `package span`/`service Span`; both generated trees are gitignored.
  So renaming `proto/span.proto` + package/service, then one regeneration gate
  (`bun install` → `just codegen` → `bun run context:fix`), produces every
  `Span*` symbol. No hand-edits to generated code.
- **Gate ordering is load-bearing.** All `package.json` edits (service name +
  guide/gear deps) must precede `bun install`, else the workspace symlink
  resolves the stale published `svctrace`. Regeneration is Step 5, after
  consumers/docs — not Step 3.
- **Fourth-zone crux (design):** client-instance identifiers
  (`traceClient`/`#traceClient`/`traceConfig`) move to the `span` form even
  inside kept OTel classes (`Tracer`, `Span`, `TraceIndex`, `TraceVisualizer`);
  `trace_id`, `--trace`, `index/trace.js` filename, and `fit-trace` library refs
  stay. A namespace rename moves every `trace.` reference (import + JSDoc +
  runtime `trace.Span`/`trace.Code`/`trace.Kind`), incl. 9 libtelemetry test
  files — the largest miss the panel caught.

### Review

Three panel rounds (n=3, fresh context each). Round 1: 3 blockers (libtelemetry
`traceClient`/tracer.js omission, test-file namespace breakage). Round 2: gate
ordering (High), runtime namespace uses mislabeled JSDoc. Round 3: 0 blocker/
high at head; folded jobs/keyword span-wording, `fit-visualize` storage local
disposition, `visualizer.js` 227/260, positive registry manifest check. All
confirmed blocker/high/medium addressed.

## 2026-07-18 — designed spec 2210: archivist + devex-engineer agents (PR #1951)

> Restored 2026-07-18 from side-picked local commit `03ae9bfa` (backup
> branch `backup/03ae9bfa-2210-design-log`): the 2210 design-run log lost
> the push race; its stale STATUS/CSV changes were dropped, this section
> hand-unioned per the parallel-collision ledger convention.

### Decision

Directed interactive run (`/kata-design spec 2210`) in worktree `2210-design`,
spec at `spec approved` on `origin/main`. Wrote `design-a.md` (168L, under the
200 budget) and opened design PR #1951, labeled `internal`. No approval
recommendation — human-only gate.

### Design decisions (planner context)

- **Retention approval class is the crux.** A retention PR spans many
  `specs/NNN/` dirs with no single spec id, so the STATUS phase gate cannot
  apply. Chose a **product-manager approving review on the PR itself**, read at
  the gate with **no STATUS write** — a new agent-originated signal alongside
  `kata-plan` panel-clean. Human-only rule stays scoped to spec + design.
  Rejected a `retention:` STATUS row (no single id to key it on).
- **New `retention` merge type** in `kata-release-merge` classify + approval
  gate: routes to a retention branch that verifies the PM review at head, skips
  the implementation spec check, keeps the `internal`-label gate. Rejected
  reusing `chore` (would hit the Step 9 spec check).
- **Archivist two write paths:** wiki artifacts direct on shift; terminal specs
  via a retention PR through the RE merge gate — RE stays sole main-push.
  Staleness = STATUS terminal **and** git-mtime beyond a window (value is a
  plan concern).
- **Log-retirement safety:** block removal on any live summary `detail:` link
  so the archivist never edits another agent's summary — clean lifecycle
  boundary with the technical writer (rotate-on-size vs remove-by-age).
- **DevEx** mirrors security-engineer: `kata-devex-audit` coverage-map audit
  (one area/run, `wiki/devex-engineer.md`) plus a **separate DevEx review
  panel** (size 3) on design/plan/implement — not folded into technical, not on
  specs. Both new agents join the storyboard → coach `facilitates 7`.

### Review

Clean 3-reviewer technical panel (n=3, fresh context). 0 consensus
blocker/high/medium. Singleton fixes applied: storyboard participation now
carries its rejected alternative in Key Decisions; `§§` section-name and
panel-size (3/3/5) references sharpened; `internal`-label placed at its own gate
step. Format + lint clean.

## Spec + design 2230 — native advisor consults for fit-harness (2026-07-18)

Lockstep co-execution, combined PR #1953; STATUS `2230 design draft`.
Branch `design/2230-libharness-advisor`. Both artifacts grounded in a
code-verified feasibility study of libharness (untracked SCRATCHPAD-1 §9).

### Key decisions (planner context)

- Advisor = judge's mid-loop sibling: one-shot `AgentRunner` per consult,
  final text is the advice — no verdict tool, no MCP server on the advisor
  session itself.
- Two genuinely new components, both discovered by reading code, not the
  scratchpad's assumptions: `TranscriptRecorder` (harness keeps no
  per-participant record; `emitLine` discards after writing) and run-mode
  wiring (no orchestration ctx, no mode factory, no stop path — budget is a
  standalone shared object, emit is an injected callback, 5-min consult
  timeout is run mode's only abort guard).
- Occupied seams named explicitly: `systemPromptAmend` (guidance composes
  with existing amendment; mode factory owns the join) and the single
  `onLine` slot (factory wraps existing `emitLine` closure to also feed the
  recorder).
- `--advisor-max-uses` default 3; enforced in code on the shared budget
  object, exhaustion returns proceed-with-best-judgment without spend.

### Review

Combined 9-reviewer batch (3 product + 3 technical spec, 3 technical
design), then a 3-reviewer design re-panel after the substantial fix.
Round-1 design High (3/3): ownership section assumed a run-mode factory
that does not exist. Spec consensus: uncited external evidence, overstated
budget-machinery claim. Re-panel clean of blocker/high consensus.
Dismissed (rationale recorded): singleton ask for internal incident
evidence — none can exist before the capability does.

### Deferred

- Three-arm benchmark variant axis (solo / +advisor / advisor-solo) — own
  spec once 2230 lands; the go-see criterion depends on it.
- fit-trace advisor query verbs + executor-vs-advisor stats split.

## 2026-07-18

### Decision

**Surveyed:** spec 2210 (archivist + devex-engineer agents): design-a.md merged on main (PR #1951), STATUS row at spec approved

**Alternatives:** hold local; push+PR only without STATUS

**Chosen:** kata-plan: drafted plan-a.md, ran two clean review panels, opened PR #1954, reconciled STATUS to plan approved

**Rationale:** design merged and READ-DO satisfied; user directed full kata-plan completion

### Actions taken

plan-a.md: one implementation PR (enum-drift couples 2 new kata-*/SKILL.md dirs to published-skills counts), four groups A/B/C/D. Fixed design-deferred values: retention windows (12wk logs, 2mo storyboards, terminal+28d specs), audit topics, signal-preservation preconditions, retention-PR approval threading. Two kata-review panels n=3: R1 folded 2 highs (retention gate self-contained vs review-transfer.md applicability; missing kata-storyboard.yml roster edit) + mediums; R2 confirmed resolved, no regressions, mediums addressed (12wk window vs detail-link horizon, grep detection recipe, PM never-write-STATUS preserved).

### STATUS

2210 spec approved -> design approved (propagated from human dickolsson direct-merge of design PR #1951) -> plan approved (staff self-approval, clean kata-plan panel, PR #1954 @ fd5cf531). Ledger gap: human merged spec/design PRs directly, bypassing the dispatch STATUS write; reconciled here.

### Closed

Run closed 2026-07-18.

## 2026-07-18 (run 2 — impl 2210)

### Decision

**Surveyed:** spec 2210 plan-a.md merged on main (PR #1954), STATUS row at plan approved; no impl branch or open impl PR existed

**Alternatives:** hold local commits only; split into part-PRs

**Chosen:** kata-implement route 3 (plan-approved-no-impl); one implementation PR per plan atomicity rule

**Rationale:** enum-drift invariant couples the two new kata-*/SKILL.md dirs to the published-skills counts, so skills + enumeration must land together

### Actions taken

Implemented plan-a.md groups A–D on branch 2210-implement -> **PR #1957**. A: archivist.md + kata-archive skill (retention windows 12wk/2mo/28d, signal-preservation preconditions, dangling detail:-link deferral). B: retention approval class threaded through x-approval-signals (signals + trust-rule + invalidation rows), kata-release-merge (retention title type, Step 6 self-contained head-coverage gate, Step 4/5 rebase carve-out, Step 9/10), product-manager (P0 bucket, never-originate scoped to spec/design). C: devex-engineer.md + kata-devex-audit skill + DevEx review panel (size 3 on design/plan/implement, never specs) in caller-protocol + panel-rationale. D: KATA.md (Eight personas, 18 skills, shift+storyboard sequences, retention approval + trust-boundary), kata-shift.yml matrix, kata-storyboard.yml roster (facilitates 7), websites/kata index.md + llms.txt.

### Verification

coaligned instructions + invariants + fit-doc build (websites/kata) all green; enum count 18 = 18 kata-* dirs. Both new agents boot clean (empty digest). Clean review panel: 5 technical + 3 devex cold reviewers, 0 blocker/high; 5 mediums folded (kata-archive metrics parity + references/metrics.md; canonical memory-protocol link in both skills' Step 0; devex metrics.md stock-note accuracy; website archivist card "completed or cancelled specs"). Dismissed: coverage-map "area" vs design's "topic" (skill internally consistent); "four streams" PDSA prose (out of spec scope).

### STATUS

2210 plan approved -> awaiting plan implemented (kata-release-merge writes it at merge). Freshness re-probe before PR: main advanced 1 commit (plan(2230) #1956, specs/2230 only — no overlap, no skill-count change).

### Closed

Run closed 2026-07-18.

## 2026-07-18 — planned spec 2230: native advisor consults (PR #1956)

### Decision

Directed interactive run (`/kata-plan` spec 2230) in worktree `plan-2230`.
Design at `design approved` on the wiki (PR #1953 merged). Wrote `plan-a.md`
(single unit, 8 sequential steps in `libraries/libharness` + coordinate-team
guide), opened PR #1956, STATUS 2230 design -> plan approved (staff
self-approval, clean kata-plan panel).

### Plan decisions (implementer context)

- **Abort mechanism fixed:** loop-mode advisor abort rides the existing
  `OrchestrationLoop` `abortController` seam — `Supervisor` constructor must
  forward it; `Facilitator` spreads deps; discuss reuses its existing one.
- **No `mcp__advisor__*` allowlist push:** loop-mode orchestration servers
  prove in-process SDK MCP tools need no allowlist entry under
  `bypassPermissions`; run mode follows that precedent (risk noted with a
  one-line fallback).
- **Advisor `disallowedTools`** (panel high, verified): `allowedTools` alone
  is not structural under always-on `bypassPermissions`; the advisor runner
  gets the lead-runner treatment (`Bash/Write/Edit/Agent/Task/*` removed).
- **Run mode:** extract async `wireRunSession` (owns `--mcp-server` config
  resolution + env writes + advisor wiring) so tests inject a fake `query`.
- **Timeout test:** libmock's clock delegates `setTimeout` to host timers, so
  the timeout path is tested with a tiny real `timeoutMs`, not clock advance.

### Review

One 3-reviewer panel (staff-engineer, fresh context): 0 blockers, 1 high
(disallowedTools — addressed), 4 medium (construction order, async seam,
timeout mechanism, late-binding risk wording — addressed), lows addressed or
dismissed. False positive dismissed with rationale: "createToolUseMsg missing
from libmock" — exists at `libraries/libmock/src/fixture/eval.js:19`.

### Wiki reconciliation (en route)

Local wiki clone found diverged (1 ahead / 7 behind): side-picked commit
`03ae9bfa` carried stale STATUS regressions (2210/2220) + deleted the sibling
2210-design metrics row. Dropped the regressions, restored its unique W29
section above, backup at `backup/03ae9bfa-2210-design-log`. Also repaired a
malformed 8-field row in `metrics/kata-plan/2026.csv` (trailing `,local,local`
-> `,local`, kata-plan-2210 row). A month-old `autostash` (RE run-601/602
records, 2026-06-19) verified already landed on origin via another clone —
left in the stash untouched as inert residue.

### Closed

Run closed 2026-07-18.

## 2026-07-18 — implemented spec 2230: native advisor consults (PR #1959, merged)

### Decision

Implemented plan-a for spec 2230 on branch `feat/2230-libharness-advisor`
(worktree `impl-2230`), directed interactive run. PR #1959 opened and
squash-merged the same run under `/ship-it` (owner-directed); STATUS row set
to `2230 plan implemented`.

### What shipped

Steps 1–8 in order, one commit each, plus a panel-fix commit: `onPrompt` tap
on `AgentRunner`; `TranscriptRecorder`; `createAdvisor` (one-shot read-only
session, final text = advice, 5-min timeout, fail-open `{unavailable}`);
`advisorTool` + `extraTools` seam on the three agent tool-server factories;
per-agent wiring in supervise/facilitate/discuss with one shared budget and
consult aborts on the loop's `abortController`; run-mode wiring behind an
extracted query-injectable `wireRunSession`; `--advisor-model` /
`--advisor-max-uses` on all four commands; exports + "Consult an advisor"
guide section. All ten spec criteria have direct assertions; advisor-off
paths byte-identical (920+ libharness tests green, `bun run check` green).

### Blockers / deviations

- **Lint-driven consolidations** (noted in Step 8 commit): shared
  `parseAdvisorOptions` (`src/commands/advisor-flags.js`) for the four
  parsers; `withAdvisorGuidance(amend, budget)` in advisor.js for the three
  loop factories — plan wrote these inline per file.
- **Run-mode recorder tap gap caught by test**: the plan's run-mode step
  didn't restate the message tap; the whole-context test caught the missing
  `recorder.recordMessage` composition in `wireRunSession`.
- Clean 5-reviewer panel: 0 blockers. Consensus fixes: NaN
  `--advisor-max-uses` silently disabling the code-enforced cap (5/5, now a
  usage error); `ADVISOR_DISALLOWED_TOOLS` extended with
  `NotebookEdit/TodoWrite/WebFetch/WebSearch` (4/5 — spec contract stricter
  than the lead-runner convention the plan mirrored); stale
  `run-help` CLI golden regenerated via `capture-cli-golden` (singleton,
  verified — snapshot also carried pre-existing drift: version, scan-logs,
  doc entry). Added facilitate/discuss loop-stop abort tests. Singleton
  dismissals recorded in the fix commit body.

### Closed

Run closed 2026-07-18. Claim `impl:2230-libharness-advisor` released.

## Run — 2026-07-18 spec+design 2240 scored benchmark tasks (interactive lockstep)

Interactive session (user-driven): spec 2240 + design 2240-a authored under
lockstep co-execution on branch `claude/benchmarks-setup-cli-6342rw`. No PR
opened yet (user has not asked); STATUS row stays `2240 spec draft`.

- **What**: scored vs judged task shapes for `fit-benchmark`. Mechanical score
  in [0,1] from weighted invariant check rows (`weight` key = scored intent);
  judge stays a binary gate, never a grade; convention over configuration
  (rows decide the shape, like `judge.task.md`/`workdir/`); verdict = gates ∧
  full marks so pass@k keeps meaning "fully solved"; report gains meanScore +
  score@k (expected-max order-statistics estimator, degenerates to pass@k on
  binary scores); leading example = `implement-feature` conversion
  (gate + score + judge in one task).
- **Key decisions**: exit code is the gate, not the grade (failing scored
  checks must not fail the hook exit); record-time score 0 only for
  rows-bearing gate failures, row-less failures resolve via verdict-degenerate
  aggregation (pass=1, fail=0 — also fixes legacy-ledger merges); malformed
  scored-intent rows count as failing checks + persisted `malformedChecks`;
  scored checks decouple from the `assert || FAIL=1` gate helper; pristine
  baseline restored from `$HOOKS_DIR` (named drift pair); hidden suite split
  one file per scored check (no TAP parsing); `fit-trace assert --weight`.
- **Panels**: 4 cold panels (3 product + 3 technical on spec; 3 technical +
  3 devex on design), 0 blockers, consensus highs/mediums all addressed;
  2-reviewer verification re-run surfaced 4 residual mediums (zero-realization
  scoping, malformed-weight vector, malformed-count home, subcommand exit
  claim) — all fixed. Dismissed singleton: spec-signature inconsistency
  (sibling 2130 + profile carry/require it).
- **Next**: open combined `design(2240)` PR on user request; then kata-plan
  after human approval.

## 2026-07-18 — planned spec 2240: scored benchmark tasks (PR #1961)

- **Specs planned**: 2240 design approved → plan approved (plan-a.md, PR
  #1961; staff self-approval per kata-plan after clean panel). Claim
  `plan:2240` recorded.
- **Plan decisions** (context for the implementer):
  - Bottom-up along the design data flow: `deriveScore` (new
    `src/benchmark/score.js`) → schemas → runner `#executeCell` → `invariants`
    subcommand → report aggregation/rendering → `assert --weight` →
    `implement-feature` conversion → docs. Design paths predate the layout:
    code is under `src/benchmark/` + `src/commands/`; fit-trace CLI def is
    inline in `bin/fit-trace.js`.
  - Runner score coverage via the injected `runInvariants` seam (mirrors
    `benchmark-runner-concurrency.test.js`) rather than a new fixture task —
    the e2e suite pins record counts (4 tasks × runs) that a fixture task
    would break.
  - New report tests in sibling `benchmark-report-score.test.js` +
    `report-helpers.js` lift (`benchmark-report.test.js` is 420 LOC, over
    the 400 target; `baseRecord` already copy-pasted into the merge test).
  - Gate predicate spelled once (`verdict === "pass"`) in both callers;
    non-object fd-3 rows guarded in `deriveScore` (bare `null` would throw
    `Object.hasOwn`); binary score@k asserted within 1e-12 (per-term float
    summation vs passAtK single division).
  - implement-feature: gate runs only the pristine `todo.test.js` restored
    from hooks (agent-added tests can no longer flip the gate — intended);
    five per-check hidden test files + shared `feature-helpers.js`
    (non-`.test.js` suffix); rows from per-file `node --test` exit codes.
- **Panel**: 3 technical + 3 devex, 0 blockers. Consensus high (3/3): Step 8
  case (c) wrongly expected `score: 0` on a row-less gate failure — corrected
  to no-score-key/aggregation-zero. Dismissed with rationale: threading
  `familyDir` through the invariants subcommand to delete the
  `hooks/todo.test.js` drift pair — design-a.md names the pair as an accepted
  trade-off; that's a design amendment, not a plan decision (possible future
  design follow-up).
- **Deferred**: none.

## 2026-07-19 — kata-implement spec 2240 (directed)

- **Spec implemented**: 2240 scored benchmark tasks — row-authoritative
  grading with a mechanical capability gradient. Branch
  `feat/2240-scored-benchmark-tasks`, all 13 plan-a steps.
- **PR opened**: [#1965](https://github.com/forwardimpact/monorepo/pull/1965).
- **Shape**: new `grade.js` (pure `gradeChecks` + shared
  `runProducersAndGrade` composition) and hidden-test engine
  (`tests/` overlay: stage → `node --test` → row → restore); invariants
  demoted to a pure collector; happy record requires `grade`, carries
  `hiddenTests` + effective `score`; `fit-benchmark grade` replaces
  `invariants` (exit mirrors verdict); report gains `meanScore`/`scoreAtK`
  (exact expected-max estimator, reduces to pass@k on binary); `fit-trace
  assert --gate/--weight` with emit-then-fail; clean break — 9 family hooks,
  4+1 fixtures, 13 judge templates, 3 family READMEs, 5 doc surfaces.
- **Blockers / deviations** (all noted in commits): behavior-free
  `trace-split.js` + report-helper extractions forced by lint ceilings;
  root test-selector now excludes `libraries/libharness/test/fixtures/*`
  (hidden-suite fixture checks are `*.test.js` by convention, one fails by
  design — it also bun-skips so bare `bun test` stays green); fit-benchmark
  golden refresh normalized two stale pre-rename lines; `grade` subcommand's
  `grade.score` carries the effective (health/gate-zeroed) value where
  runner records keep the raw fraction + top-level effective `score` —
  documented on the schema and cli reference.
- **Panel**: 5 technical + 3 devex, 0 blocker/high. Consensus mediums fixed
  in-branch: docs-typed commit split into typed commits; producer-grade
  composition deduplicated into `runProducersAndGrade`; emit-then-fail rows
  keep their authored `--gate`/`--weight` role (an errored gate stays a
  gate); by-design-failing fixture no longer reddens bare `bun test`;
  `grade.score` fork documented. Dismissed with rationale: spawn-throw =
  grader fault by the runtime's no-throw spawn contract; support-file stage
  failure fails conservatively as grader health; restoration is
  byte-contract (modes out of scope); stderr capture bounded by the 120 s
  check timeout; `list-no-filter` stays scored per the design's migration
  table.
- **Environment note**: local PATH `fit-trace` (gear binary) predates
  `--gate` — migrated hooks need the in-repo bin until libharness releases;
  benchmark CI installs the matching version.
- **Deferred**: none. Pre-break ledgers abandoned by design; first
  post-merge scheduled run starts the new baseline.

## 2026-07-19 — ship-it spec 2240

- PR [#1965](https://github.com/forwardimpact/monorepo/pull/1965)
  squash-merged to main as `527bea777` (all 18 checks green, including the
  node gate after the `NODE_TEST_CONTEXT` strip). STATUS row set to
  `2240 plan implemented`; claim released. Follow-up for release-engineer:
  cut a libharness release before the next scheduled benchmark run so the
  migrated hooks resolve a `fit-trace` that knows `--gate`/`--weight`.

## 2026-07-19 — kata-plan spec 2250 (Gemba platform product)

- **Plan drafted**: [PR #1972](https://github.com/forwardimpact/monorepo/pull/1972),
  plan-a.md + 4 parts vs merged design #1971. **Name resolved in-session by
  the repo owner: Gemba / `gemba-*`**; seven npm names verified free.
  STATUS `2250 plan approved` (staff self-approval; STATUS had no 2250 row —
  design approval evidenced by human-merged #1971).
- **Key decisions** (detail in plan-a.md): Parts 1–3 one PR
  (`public-cli-set` couples bins/launchers/invocations); Part 4 =
  release/repin chain (libs → gemba@v0.1.0 → gear@v0.2.0 dual tag →
  bootstrap bump → repin). selfedit logic extracts into libharness; gemba
  ships no `exports` (invariant gains a no-exports arm); binaries stay in
  the gear bundle/cask (follow-up issue); publish-skills holds `prefix: fit`
  and workflows hold `clis:` + bare-PATH names until Part 4;
  `products/kata/**` untouched (SC13).
- **Review**: panel 3+3 (blocker: publish-skills pack stripping via pinned
  single-prefix fit-pack — fixed by the hold) then scoped re-read at
  `9b36d62e7`, residuals fixed `cb89a7bfe`; dual-SHA record on
  [the PR](https://github.com/forwardimpact/monorepo/pull/1972#issuecomment-5016619575).
- **Deferred**: `fit-terrain` home, `svcpathway` mis-filing (spec
  § Deferred decisions).

### Spec 2250 implemented (kata-implement, user-directed)

Implemented spec 2250 (Gemba agent-runtime platform) per plan-a Parts 1-3 on feat/2250-gemba-platform; PR #1973 opened after a clean 5+3 review panel (no consensus blocker/high; consensus-medium install-URL fix plus singleton fixes applied in 0137ccc09). Deviations: scene asset home design/fit/assets/ (plan said websites/fit/assets/), bin-smoke covers all six bins, libwiki/libxmr CHANGELOGs created, gemba-xmr golden fixtures copied into the golden dir, selfedit TTY-check ordering, selfedit extraction refactored onto the runtime bag (ambient-deps invariant). Part-4 handoff notes in the PR body: nested benchmark.yml pins, npm subpath gap until the library cuts, fit-leg prefix flip.
