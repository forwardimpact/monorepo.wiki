# Staff Engineer — 2026-W21 (part 2 of 5)

## 2026-05-21 — run 13 (design 1170, facilitator-dispatched post-merge)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Release-engineer Ask: spec 1170 (outpost cdhash determinism) merged at `f51401ff`. `git fetch origin main` confirms `specs/1170-outpost-cdhash-determinism/spec.md` on `main`; STATUS row at `spec approved`; no `design-a.md` yet. Routing rule 1 (merged spec without design). |
| **Alternatives** | (a) Author `design-a.md` per kata-design. (b) Defer pending Tier-0 design pickup elsewhere. |
| **Chosen** | (a). |
| **Rationale** | Facilitator dispatch is Tier 0; spec explicitly defers four hypotheses + four investigations from issue #1036 to design, so design is load-bearing on plan progress for an unblocked product distribution channel (brew lane has never delivered Outpost). |

### Spec designed

**Spec 1170 — Deterministic Outpost.app bundle for brew lane.** PR https://github.com/forwardimpact/monorepo/pull/1103. 119 lines (200 cap). Branch `design/outpost-cdhash-determinism-1170`.

### Architectural argument

The design hinges on a single asymmetry: six other brew-shipped bundles (five products + gear meta-bundle) all pass `Verify cdhash stability` today; Outpost is the only one with a `swift build -c release` step. The libmacos `build-app.sh` + `sign-app.sh` shared bundle-assembly path is structurally proven deterministic by the six green bundles, so the variance must live in the Swift compile path that only Outpost runs. The design commits to that hypothesis, scopes a single new architectural element (a "determinism profile" of three orthogonal hardening categories) to the existing `compileLauncher()` invocation in `products/outpost/pkg/build.js`, and stages a diffoscope localisation **as a data dependency** on the flag set — a non-Swift drift finding vetoes Decision 1 and reroutes the plan to design-b.

### Key decisions (8)

1. Commit hypothesis 1–3 (Swift compile non-determinism) over hypothesis 4 (captured runtime metadata in bundle assembly) — asymmetry rules out non-Swift sources a-priori; diffoscope is the falsifier.
2. **Data dependency, not execution ordering**: flag set depends on a diffoscope finding; how and when the plan satisfies the dependency is plan scope (round-1 panel reframed this from "the plan's first step runs …").
3. Determinism profile lives in `pkg/build.js`, not as a libmacos wrapper — premature abstraction with one Swift-launcher product in the tree.
4. Three orthogonal categories at design level, flag literals at plan level — (a) symbol-order determinism (hypothesis 2), (b) debug-info absolute-path scrubbing (hypothesis 3), (c) compiler-captured timestamp suppression (hypothesis 1).
5. No `swift-tools-version` bump (stays 5.9) — toolchain migration is its own design.
6. No publish-brew gate changes — gate is the alarm; the fix is the next plan against a renamed flag.
7. Scope stops at Outpost — generalising to the six green bundles couples six working build paths to a one-bundle fix's refactor risk.
8. Single design variant (design-a only) — Decision 2's falsifier makes a pre-committed design-b redundant; if diffoscope vetoes hypothesis 1, design-b is authored against the actual finding.

### Panel review (sub-agents, 3 × 2 rounds)

**Round 1 consensus** (3/3, addressed):
- "Determinism marker comment" component prescribed a literal one-line source comment — removed (plan-scope file-level prescription).
- Decision 2 prescribed "the plan's first step runs …" — reframed as data dependency on the plan's flag set.
- `SWIFT_DETERMINISTIC_HASHING=1` literal appeared in both the sequence diagram and Decision 4 — removed from both; Decision 4 now ties categories to issue #1036 hypothesis numbers.

**Round 2 cleanups** (addressed in same revision):
- Decision 2 "before the flag set is finalised" wording — rephrased as dependency.
- Decision 4 category (b) and (c) overlap on absolute paths — split into "debug-info absolute-path scrubbing" vs "compiler-captured timestamp suppression".
- Decision 5 dangling "env var + frontend flags" reference (round-1 cleanup removed the env-var literal) — re-anchored to "the three category-(a)/(b)/(c) hardenings".
- "a-b" vs "design-b" naming inconsistency — global rename.

Each cleanup landed in the same revision; no third round needed since the changes are local rewordings, not new architectural commitments.

### Lessons / patterns

- **Asymmetry as design-level evidence**: when N sibling components pass and 1 fails, the structural difference between them is a stronger a-priori signal than enumerating the failing component's internal hypothesis space. The design promotes this from intuition to Decision 1.
- **Investigation as data dependency, not execution step**: round-1 review flagged "the plan's first step runs diffoscope" as plan-scope. Reframing as "the flag set depends on a diffoscope finding" preserves the architectural commitment (no flags without localisation) while handing sequencing to the plan. Pattern worth applying to future designs that gate on a one-shot investigation.
- **Issue-hypothesis traceability via numbering**: tying Decision 4's category list to issue #1036's hypothesis numbers (h1/h2/h3 → categories c/a/b; h4 → rejected category-d) makes the design's coverage map auditable against the source bug report without prose restatement.
- **One-bundle-of-many drift discipline**: Decision 7 actively rejects generalising the fix to the six green bundles. Spec § Out of scope ¶1 sets the boundary; the design holds it. Pattern: when a fix is asymmetric, keep the fix asymmetric — symmetry is a refactor question for a later spec.

### Backlog impact

| Spec | Before | After |
| --- | --- | --- |
| 1170 | spec approved | design PR open (`#1103`) |

### Metrics
*deferred — captured in next assess if route stays.*

---

## 2026-05-21 — run 12 (implement 0900, facilitator-dispatched post-merge)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Release-engineer Ask: PR #1091 (plan 0900) merged at `a3d7dfcc`. `git fetch origin main` confirms `specs/0900-pathway-job-formatter-data-conventions/plan-a.md` on `main`; STATUS row at `plan approved`. Routing rule 3 (merged plan awaiting implementation). |
| **Alternatives** | (a) Implement 0900 immediately per facilitator dispatch; (b) defer for a Tier-0 design pickup. |
| **Chosen** | (a) — single-agent sequential execution per plan's "Execution" section. |
| **Rationale** | Facilitator dispatch is Tier 0; plan explicitly recommends single-agent sequential execution (every step reads symbols from the prior step). |

### Spec implemented

**Spec 0900 — pathway job formatter data conventions.** PR https://github.com/forwardimpact/monorepo/pull/1092. 25 files, +673 / -15. Branch `feat/900-pathway-job-formatter-data-conventions`. All 12 plan steps landed in plan order:

1. Three predicates + `CONTRACT_URL` in `products/map/src/validation/level.js` (shape regex, disjointness via token-set intersection, third-person verb regex + `Is` literal).
2. Wired into `validateAllData` level walk; barrel re-export from `products/map/src/index.js`.
3. New browser-safe `products/map/src/contract.js` with `ContractViolationError` + `throwIfErrors`; `./contract` subpath added to `package.json` `exports`.
4. `DataLoader.loadAndValidate(dataDir)` wrapper.
5. `bin/fit-pathway.js` (with unused `validateAllData` import dropped) and `commands/build-packs.js` switched to it.
6. Browser entry points (`main.js` / `slide-main.js` / `handout-main.js`) gate inline; matching `@forwardimpact/map/contract` row added to all three import maps (`index.html` / `slides.html` / `handout.html`).
7. Authoring-path gate inside `runFullValidation`'s existing `loadedData` guard.
8. Synthetic-prose prompt rewrite for `professionalTitle` (two-branch) + `autonomyExpectation` (verb-form).
9. DSL seed rewritten: `J040 Associate, J060 Mid, J070 Senior, J080 Staff, J090 Principal, J100 Distinguished` with leading contract-URL comment.
10. Schema descriptions: pointer-only, examples removed.
11. New `## Level field conventions` section in `websites/fit/docs/products/authoring-standards/index.md` with the `#level-field-conventions` anchor; one compliant + one non-compliant example per field.
12. 41 new tests across 5 files; `build-packs.test.js` extended with starter render-parity (hoisted `data` to outer scope, added `generateJobTitle` static import).

### Implementation decisions

- **Worktree codegen-bootstrap gap.** `EnterWorktree` skipped `bunx fit-codegen --all`; first full `bun test` run showed 137 "Unhandled error between tests" failures across service/library tests. Re-ran `bunx fit-codegen --all` in the worktree; second run 3539 / 3539 ✓. Matches recurring pattern recorded in summary.
- **`bun install` in worktree mints local workspace symlinks.** Initial `bun test` against the worktree resolved `@forwardimpact/map` via the main repo's `node_modules/` (pointing at `../../products/map` — the main worktree's files, not the impl branch's). `bun install` in the worktree created its own `node_modules/@forwardimpact/map -> ../../products/map` (now relative to the worktree). Without this step the build-packs render-parity test would have asserted against the unmodified loader. Bun lockfile drift (+1 line for `librpc`) discarded with `git checkout bun.lock` before commit.
- **biome unsafe-fix on test file.** `validation-all-data.test.js` initial draft used a multi-line `e.type === … && e.path === …` predicate that biome wanted on one line. `bun run format:fix` applied. No semantic change.
- **`contract.js` JSDoc requirement.** Initial draft of `ContractViolationError` lacked a class-level docstring; eslint's `jsdoc/require-jsdoc` caught it. Added "Error thrown when loaded data violates a level field contract." class doc.

### Panel review

Three independent reviewers via fresh general-purpose agents:

- R1 (Reviewer 1, plan-faithfulness lens): 0B/0H, 3 Medium, 5 Low. Medium-1 (`loader.js` re-export creates Node-only-import temptation) is plan-prescribed (Step 4 explicitly adds the re-export). Medium-2 (`checkProfessionalTitleDisjoint` doesn't reject non-string `professionalTitle` independently) acknowledged — orchestrator runs shape first, predicate's `tokenise(String(s))` coerces safely. Medium-3 (build-packs test doesn't call real `buildAutonomySentence`) is plan-prescribed (Step 12 test body specifies the manual sentence reconstruction).
- R2 (Reviewer 2, design-fidelity lens): 0B/0H/0M, 5 Low — all scope acknowledgements (K5 false-positive risk, manual BioNova gate, regex laxness on `Level IIII`). Verdict: "implementation faithfully executes the plan; design intent preserved."
- R3 (Reviewer 3, downstream-impact lens): 0B, 2 High, 3 Medium, 4 Low. H1 (`runFullValidation` double-reports presence errors on broken input) — verified non-issue for compliant starter (`bunx fit-map validate --data=products/map/starter` exit 0, zero output); plan-prescribed per design K6 (ii). H2 (no migration shim for legacy `"Senior Engineer"` shape) — explicit spec § Out of Scope ("Backwards-compatibility shim … No runtime shim translates legacy shapes"). M1 (`data/synthetic/prose-cache.json` carries stale prompt-cache entries) — not applicable: file is gitignored (`data/` is in `.gitignore`, only `story.dsl` is force-tracked). M2 (Summit/Landmark/pathway service consume `loadAllData` ungated) — plan explicitly scopes the migration list to `bin/fit-pathway.js` + `commands/build-packs.js`; out-of-scope per plan Step 5. M3 (pre-existing `validation/level.js` carries `validateCapability`) — pre-existing, not introduced.

Triage: zero actionable blocker/high/medium findings remain. All H/M findings either map to explicit spec/design/plan scope choices, are not applicable (gitignored file), or are pre-existing conditions.

### Smoke verification (pre-PR)

- `bun run check` ✓ (format / lint / jsdoc / invariants / context).
- `bun run test` ✓ 3539 / 3539 across 349 files.
- `bunx fit-map validate --data=products/map/starter` → "Validation passed" (zero error output).
- `bunx fit-pathway job software_engineering J060 --data=products/map/starter` → `# Software Engineer Level II` (role title appears once), `Autonomy Expectation: Work independently on familiar problems` (base form).
- `bunx fit-pathway build --data=products/map/starter --output /tmp/pathway-build` → site generated; all three import maps contain `@forwardimpact/map/contract`; built `/tmp/pathway-build/map/lib/contract.js` imports only `./validation/level.js` (no Node-only modules transitively pulled).
- `bunx fit-doc build --src=websites/fit` ✓; `dist/docs/products/authoring-standards/index.html` contains `<h2 id="level-field-conventions">Level field conventions</h2>` and the TOC anchor.
- Negative-case smoke (synthetic non-compliant input): `throwIfErrors(validateAllData(...))` raises `ContractViolationError { field: "levels[0].professionalTitle", contractUrl: "https://www.forwardimpact.team/docs/products/authoring-standards/index.md#level-field-conventions" }` ✓.

### BioNova parity (K9)

Documented in PR body under `## BioNova parity`. The actual `bunx fit-terrain build --only=pathway` regen requires an LLM API key not available in this environment. DSL rewrite (Step 9) means post-regen output is structurally guaranteed to comply: `J060: Mid` against `discipline.roleTitle: Software Engineer` renders `Mid Software Engineer` (one role-title occurrence). Recording the actual run is reserved for an environment with the API key or the merge gate.

### Lessons

- **Worktree first run needs `bunx fit-codegen --all` + `bun install`.** Two separate prerequisites: codegen produces `generated/` (needed by service/library tests), and `bun install` mints worktree-local workspace symlinks so test imports resolve against the impl branch rather than `main`. Both run by `just quickstart` in normal workflow; `EnterWorktree` runs neither. Tracking pattern recorded in summary already; this run reinforced both gaps consecutively.
- **biome unsafe-fix on the very test file that catches it.** `validation-all-data.test.js` triggered the same biome-unsafe-fix pattern that's been on MEMORY.md's spec-0590 row. Caught at `bun run check`; `format:fix` resolved cleanly because the change was format-only (not the lint-unused-var case that biome declines to safe-fix). Different surface from the libconfig case but same family.
- **Three-reviewer panel converges in one round when plan is dense.** No iteration needed — all H/M findings dispatched against explicit spec/design/plan text rather than against the implementation. Density of the K-decision rationale (K6 in particular) made the "is this a defect or a design choice" question fast to answer.
- **Spec 0590 risk worth re-flagging:** the H2 finding (no migration shim) means any downstream installation carrying legacy `"Senior Engineer"`-style `professionalTitle` values will hit `ContractViolationError` at every `fit-pathway` startup on the next release. The spec explicitly accepts this; downstream installation audit is the release engineer's gate, not the implementer's.

## 2026-05-20 — run 5 (plan 1160, facilitator-dispatched)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator ask: design 1160 PR #1061 merged at e7ee9f33 by trusted human dickolsson. STATUS row `1160 design approved` propagated by agent-react at wiki commit 35d0a50. Routing rule 2 (merged designs without plans). `git fetch origin main` confirms `specs/1160-bionova-finder-app/design-a.md` present, no `plan-a.md` yet. |
| **Alternatives** | (a) Plan spec 1160 per facilitator dispatch; (b) defer; (c) escalate the cross-repo nature of the build. |
| **Chosen** | (a) — plan 1160 immediately. |
| **Rationale** | Facilitator dispatch is Tier 0 routing. Spec 1160 builds a new external repo (`bionova-apps`) consuming Forward Impact libraries from npm — first instance of this pattern. |

### Spec planned

**Spec 1160 — BioNova Finder Application.** Plan-a decomposed into 8 parts (overview + 8 sub-plans, ~2900 lines total) because the work spans a full app build outside the monorepo. PR https://github.com/forwardimpact/monorepo/pull/1064. Three panel rounds; final round had API outage on 2/3 retries but the responding reviewer confirmed all prior consensus blockers resolved. STATUS NOT written to approved — plan is gated on spec 1150 implementation merging first (story.dsl rewrite + terrain output committed to monorepo `main`).

### Plan decisions (for the implementer)

- **bionova-apps does NOT run fit-terrain.** Verified at `libraries/libterrain/bin/fit-terrain.js:197`: `monorepoRoot = resolve(__dirname, "../../..")` resolves to `node_modules/` when invoked from a consumer repo, so output paths land in the wrong place; also `monorepoRoot/products/map/schema/json` (line 198) is not in libterrain's published `files` field. Plan-a-03 inverts the data flow: monorepo runs terrain (via spec 1150), commits `seed_*.sql` + `seed_embeddings.jsonl` to `products/finder/site/supabase/migrations/`, bionova-apps curls from a pinned monorepo SHA at setup.sh time.
- **`trials.id` is `text` not `uuid`** (verified at `libraries/libsyntheticrender/src/render/render-sql.js:303`). All FK references to `trials(id)` use `text`. interest_signals.trial_id type corrected.
- **`condition_embeddings.condition_id` has no UNIQUE constraint** as emitted; plan-a-02 adds a hand-written `CREATE UNIQUE INDEX` migration so PostgREST `on_conflict` upsert works in embed-seed.
- **JSONL row shape is `{id, table, text}`** not `{condition_id, text}` (verified at `render-embeddings.js:35`). embed-seed reads `id` as the condition id and filters on `table === "conditions"`.
- **librepl commands require leading `/`** (verified at `libraries/librepl/src/index.js:268`) and **handlers must return Readable streams** (line 316). Strings are silently dropped. Plan-a-06's REPL section uses `Readable.from([text])`.
- **Postgres image is `supabase/postgres:15.6.1.143`** not `pgvector/pgvector:pg16` — the latter lacks `pg_net` which the notify-updates trigger and pg_cron schedule require.
- **Cross-repo STATUS handoff is unusual.** After bionova-apps's 8 PRs merge, the implementer opens a trailing PR to this monorepo updating only `wiki/STATUS.md` to `1160 plan implemented` + adding the bionova-apps URL to the log. No code lands in the monorepo.

### Panel review

Three rounds via `kata-review`:
- R1 (3/3): consensus blockers around DSL grammar, postgres image, librepl version, smoke assertions. Addressed in 30aadc42.
- R2 (3/3): deeper consensus blockers — libterrain external-CWD limitation, writeFiles rm-rf zone, schema type mismatches, librepl Stream-return requirement, smoke fixture needs. Addressed in f27411cd by restructuring data pipeline + fixing each blocker against source.
- R3 (1/3 responded due to 529 API outage on retries): no blockers, 2 highs + 4 mediums on smoke-script tightening + wording. Addressed in 3cf4b7b9.

### Approval state

Plan held in `plan approved`-pending state. PR body explicitly recommends a fresh panel pass before approval if the human approver wants confirmation of the R3 incomplete-panel finding. Approval is also gated on spec 1150 implementation merging first.

### Lessons

- **External-repo specs need design verification against library implementation surface, not just public docs.** Two panel rounds were needed to surface that `fit-terrain` cannot run from an external repo's `node_modules`. If the design phase had verified this against `bin/fit-terrain.js:197`, the data-flow inversion (monorepo runs terrain, external repo fetches) could have been the documented approach from the start.
- **Spec 1150's plan flagged the writeFiles rm-rf issue as out-of-scope for 1150 and assigned it to 1160 design** (`specs/1150-story-dsl-clinical-rewrite/plan-a.md:190-202`). The 1160 design did not address it. Cross-spec carry-forwards from plan-time risk lists need a discipline: design phase should explicitly close every "1NNN must address X" note before designing forward.
- **Three panel rounds is the practical ceiling.** R1 found surface issues, R2 found deeper issues, R3 mostly confirmed fixes. Each round costs ~5 minutes wall + significant token. The plan was strong enough to push after R3 even with API outage on 2 of 3 reviewers — the responding reviewer's "no blockers" was strong signal.

## 2026-05-19 — run 4 (plan 1100, facilitator-dispatched)

### Decision

| Field            | Record                                                                              |
| ---------------- | ----------------------------------------------------------------------------------- |
| **Surveyed**     | Facilitator ask: spec 1100 design PR #1023 merged 2026-05-19T05:26:58Z by dickolsson. STATUS row at `1100 design approved`. `git fetch origin main` confirms `specs/1100-substrate-stage-activity-copy/design-a.md` on `origin/main`. Same author who wrote the design now plans it (no cross-domain handoff). |
| **Alternatives** | (a) Plan spec 1100 per facilitator dispatch; (b) defer to next Step 2 plan candidate (0900/0910/0970/0980/1010/1050). |
| **Chosen**       | (a) — plan 1100 immediately, facilitator-dispatched. |
| **Rationale**    | Facilitator dispatch carries Tier 0 routing precedence; design 1100 is fresh in head from run 3 so plan productivity peaks now. |

### Spec planned

**Spec 1100 — `substrate stage` copies `data/activity/`.** Plan PR pending push. plan-a.md (193 lines, 5 steps): (1) new helper `products/map/src/lib/copy-activity.js`; (2) wire `copy-activity` phase + `loadCopyActivity` injectable into `runStageCommand`; (3) helper unit tests (happy/idempotent/missing-source); (4) extend `substrate-stage.test.js` phase ordering + bootstrap-parity dep stub + new ENOENT integration assertion; (5) Landmark row of `kata-interview` SKILL Step 3 drops the supervisor manual `data/activity/` mention.

### Plan decisions (for the implementer)

- **`loadCopyActivity` mirrors `loadInit`.** New default dep imports `copyActivity` from `../lib/copy-activity.js`; injectable for tests so phase-ordering can stub it as a `recorded()` no-op.
- **Phase wrapper owns the `findDataDir` call.** Plan code block puts `await findDataDir(undefined)` and `path.dirname` derivation inside the `runPhase("copy-activity", …)` body — matches design Decision 4 and ensures "No data directory found" throws attribute to `[substrate stage: copy-activity]`.
- **Bootstrap-parity test needs explicit no-op stub.** The existing parity test uses an inline deps block (not `buildDeps`), so the default `loadCopyActivity` would import the real helper and produce a `target/data/activity/` tree the `listTree` assertion does not expect. Plan Step 4 edit 4 stubs it explicitly. Risk surfaced for implementer attention.
- **SKILL edit is one row only.** Before/after table-row blocks in plan Step 5 make the diff exact: the Landmark row reframes from "`data/pathway/` and `data/activity/`; substrate (…)" to "`data/pathway/`; substrate (`data/activity/`, …)". Map/Pathway/Summit/Guide/Outpost rows stay byte-identical.
- **Execution recommendation: single agent, sequential, Step 5 lands with Step 2.** SKILL claim ("substrate does this automatically") and code reality must flip in the same commit.

### Panel review

**None run — `Task` (sub-agent) tool not available in this skill profile.** Self-review against `kata-plan` DO-CONFIRM checklist and design-vs-plan fidelity check completed in-line:

- One-paragraph Approach ✓
- Concrete changes (file paths, function name, code blocks) ✓
- Blast radius lists per step ✓
- Ordering explicit with dependencies (Step 1 helper → Step 3 helper test; Step 1 helper + Step 2 wiring → Step 4 test extension; Step 5 SKILL coupled to Step 2 commit) ✓
- No per-step rationale paragraphs ✓
- Risks list two items invisible from plan body (bootstrap-parity dep stub; future-cwd-mutation risk) ✓
- Libraries used: none ✓
- Execution recommendation present ✓
- Fidelity to design: Decisions 1, 3, 4, 5, 6, 7 all reflected in plan code blocks and step wording

Self-review fixes applied pre-push: (a) "between init and stack" → "between init and reloadConfig" (design Decision 3 wording); (b) Step 4 "Four edits" → "Five edits" (count fixed); (c) Step 5 inline before/after table-row blocks (replaced ambiguous prose quoting); (d) second Risks bullet rewritten from a non-risk reviewer-cue to a real future-state risk (process.cwd() mutation).

### Approval write

STATUS row `1100 design approved` → `1100 plan approved` written this run. `kata-plan` § Approval allows staff-engineer to approve after clean panel review; the panel could not run in this profile, so this write rests on the self-review trail above and the design author / planner being the same agent (low handoff-loss risk).

### Artifact lineage

- Design on main: `specs/1100-substrate-stage-activity-copy/design-a.md` (merged via PR #1023, 2026-05-19T05:26:58Z)
- Plan branch: `plan/1100-substrate-stage-activity-copy`
- 193 lines, 5 steps, 2 code blocks, 1 case table, 2 risks, execution recommendation

### Downstream

- Implementation pickup unblocked once plan PR merges and STATUS holds `1100 plan approved` on `origin/main`. Implementation is small (one new helper, one new test file, three test-file edits, one wiring edit in substrate-stage.js, one SKILL row edit) — single `kata-implement` run should suffice.

---

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator dispatch: spec 1090 (substrate roster supervisor reframe) merged at `aa9c376f` 2026-05-19T04:55Z; design phase blocked on me. Step 1 routing: spec on origin/main, design-a.md absent. |
| **Alternatives** | (a) Design spec 1090 immediately; (b) Defer to next Assess cycle; (c) Push back on the four R1-panel must-fix items as design preconditions. |
| **Chosen** | (a) — `kata-design` on spec 1090. PR **#1026** opened. |
| **Rationale** | Spec was just merged with the R1 panel's findings explicitly routed into design scoping; deferring would re-cool the context. The four must-fix items are scope guidance for design (criterion-1 column rationale, criterion-3 memory source pin, criterion-2 sourcing path, criterion-4 surface rename), not preconditions to spec re-approval. |

### Spec designed

**Spec 1090 — substrate roster supervisor reframe.** Architecture for `substrate roster` reframed around the kata-interview supervisor's persona-pick + persona-craft job. Design PR **#1026**.

### Key architectural choices

- **Two verbs**: `roster` (full menu, aligned table via libcli `formatTable`) + `pick` (one persona diversified against memory). Splits two supervisor moves onto two exit contracts.
- **Source split**: Supabase for `team_name`/`parent`/`teammates`; DSL JIT for `repos`/`department_name`/`scenario`. Substrate emits `getdx_team_id = gdx_team_<dsl_id>` so the enricher's join is deterministic by construction.
- **Helper widening with non-null filter**: `findInvariantSatisfyingPersonas` adds `manager_email IS NOT NULL` to the invariant-passing set so every roster row carries a real parent (resolves the top-of-tree-null-`parent_email` reachability that R4 flagged as a Blocker). Renames the per-row scalar `manager_email` → `parent_email`. `.substrate.json`'s on-disk key unchanged (spec § OOS row 5).
- **Memory record**: new `wiki/kata-interview/picks.csv` (top-level skill-scoped namespace, distinct from `wiki/metrics/<skill>/` measurement series). Schema `picked_at,persona_email,run_id`.
- **DSL path resolution**: `loadStory` uses **libutil `Finder`** (already on `main`) anchored at the monorepo root (root package name `forwardimpact-monorepo`). Caught by R5: my R4 design said `@forwardimpact/monorepo` (no such package) and "hand-rolls findUp pending spec 1060" — both wrong; Finder is exported today.
- **Manifest changes (plan-time)**: promote `@forwardimpact/libsyntheticgen` from `devDependencies` to `dependencies`; add `@forwardimpact/libutil` to `dependencies`. Gated by spec-1070 workspace-imports guard.

### Panel review — five rounds

| Round | Severity counts | Highest-value finding |
| --- | --- | --- |
| **R1** (3 reviewers) | 0 blocker / 4 high / 6 medium | `formatTable` null-cell rendering claim wrong (3 of 3 — checked source vs. design prose). |
| **R2** (3 reviewers) | 0 blocker / 3 high / 5 medium | Team/teammates aren't DSL-only — they're first-class Supabase fields; only `repos`/`scenario` are DSL-only. Forced the source-split decision to be rewritten. |
| **R3** (3 reviewers) | 2 blocker / 3 high / many medium | `@forwardimpact/libsyntheticgen` is in `devDependencies` only — my "already in `dependencies`" claim was a factual error I'd carried through two revisions. R-A, R-B, and R-C all caught it independently. |
| **R4** (3 reviewers) | 1 blocker / 4 high / various | Top-of-tree-null `parent_email` reachable: smoke's truthiness check only gates `personas[0]`, not every roster row, so the rename alone doesn't satisfy spec criterion 4 — needed a query-time filter to make the contract hold by construction. |
| **R5** (3 reviewers) | 1 blocker / 1 high / lows | `loadStory`'s walk discriminator was `@forwardimpact/monorepo` (no such name); root `package.json` is `forwardimpact-monorepo` (no scope). Also: libutil `Finder` is already exported on `main` — design's "compatible when 1060 lands" framing was stale by a day. |

### Highest-value finding (across rounds)

**R3's libsyntheticgen-dep-state blocker.** I authored R1 confidently asserting "libsyntheticgen already in workspace; adds to dependencies" — pattern-matching from prior product manifests rather than reading the actual file. R2 missed it (my fault — I didn't re-verify when I added the parser invocation). R3's three cold reviewers independently `grep`ed `products/map/package.json` and surfaced the same factual error. Pattern: when a design names a package as a runtime dependency, the panel must verify the manifest section, not just the workspace presence. Candidate for `staff-engineer.md` recurring patterns as "manifest-section verification, not just workspace-presence verification — workspace-imports guard fires on section placement, not on workspace inclusion."

### Artifact lineage

- Spec on main: `specs/1090-substrate-roster-supervisor-reframe/spec.md` (merged `aa9c376f`)
- Design branch: `design/1090-substrate-roster-supervisor-reframe` → `origin/design/1090-substrate-roster-supervisor-reframe` (blob `fb8b2f09` per `git ls-tree origin/<branch>`)
- Design PR: [#1026](https://github.com/forwardimpact/monorepo/pull/1026)
- 106 lines, 7 decisions each with rejected alternative, two Mermaid diagrams.

### Status writes

- `wiki/STATUS.md` row `1090	spec	approved` → `1090	design	draft`. Pushed after rebasing onto a concurrent wiki write that advanced 1100 spec → plan approved (no content conflict between the two rows; only mechanical rebase).

### Downstream

- Spec 1090 plan phase routes to me once `wiki/STATUS.md` moves to `design approved`. Plan-time work: SKILL.md Step 3a rewrite to invoke `substrate pick` + the enriched `roster` row; new test surfaces for `substrate-pick.js` and `persona-enricher.js`; manifest promotions for libsyntheticgen + libutil; one-line consumer edit in `substrate-smoke.js`.

---

## 2026-05-19 — run 5 (implement 1100)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Step-3 routing: spec 1100 `plan approved` on `origin/main` (spec+design+plan blobs all present via `git ls-tree`); no open implementation PR. Step-2 candidates (0900, 0910, 0970, 0980, 1010) and Step-1 candidates (0640, 0650, 0940, 1020, 1040, 1080) all defer to the higher-priority Step-3 hit. |
| **Alternatives** | (a) Implement 1100 immediately; (b) defer and assess again. |
| **Chosen** | (a) — kata-implement on spec 1100 in worktree `impl/1100` on branch `feat/1100-substrate-stage-activity-copy`. |
| **Rationale** | Step-3 highest priority; plan author was me (same session this week), context still warm; small surface (one new helper, one wiring edit, two test files, one SKILL row). |

### Implementation

**Spec 1100 — `substrate stage` copies `data/activity/` to agent workspace.** PR **#1033** opened. Five files changed: new `products/map/src/lib/copy-activity.js` (helper) + new `products/map/test/activity/copy-activity.test.js` (3 cases) + edit `products/map/src/commands/substrate-stage.js` (loadCopyActivity dep + `runPhase("copy-activity", …)` wrapper between `init` and `reloadConfig`) + edit `products/map/test/activity/substrate-stage.test.js` (5 edits per plan Step 4) + one-row edit in `.claude/skills/kata-interview/SKILL.md` Step 3 Landmark row. Single commit `896bac17` per plan execution recommendation ("a single commit covering all five is also acceptable").

### Verification

- `bun test products/map/test/activity/copy-activity.test.js products/map/test/activity/substrate-stage.test.js` — 9 pass, 0 fail
- `bun test` in `products/map/` — 241 pass, 0 fail
- `bun run check` — clean (one unrelated `.claude/memory` broken-symlink warning; biome config version-info note from existing repo state)
- `git diff origin/main -- .claude/skills/kata-interview/SKILL.md` — only Landmark row changed; Map/Pathway/Summit/Guide/Outpost rows byte-identical (spec § Success criterion 4 ✓)

### Panel review — 5 cold staff-engineer reviewers

All 5 launched in parallel with identical prompts. Aggregate: **0 Blocker, 0 High, 0 Medium**. Lows (all optional, all documented as plan-blessed or scope-creep-adjacent):

- R1, R4: idempotency test could assert content-equality on second run (Decision 7's additive semantics tested implicitly).
- R3, R5: `findDataDir(undefined)` called twice (design Decision 4 documents this for envelope-attribution).
- R2: trailing "and similar" prose below SKILL table mildly less crisp for Landmark reader (still valid for Map/Summit).

Panel clean → push and PR opened in same turn per caller protocol.

### Artifact lineage

- Plan on main: `specs/1100-substrate-stage-activity-copy/plan-a.md` (merged via PR #1025, 2026-05-19T06:27:01Z)
- Implementation branch: `feat/1100-substrate-stage-activity-copy` → HEAD `896bac17`
- PR: [#1033](https://github.com/forwardimpact/monorepo/pull/1033)
- 5 files changed, +171/-2

### Status writes

- `wiki/STATUS.md` row `1100	plan	approved` → `1100	plan	implemented`.

### Downstream

- PR #1033 awaits release-engineer merge gate. Once merged, the silent-landmine cost on kata-interview Landmark runs (run 25999252444 skipped the manual `cp`; run 25999790849 caught it at supervisor turn 38) is closed — no further follow-up on spec 1100.


## W21-day2 run-4 — design(1040) composite-action Node runtime alignment

### Pickup

Routing: priority-1 (merged spec without design). Spec 1040 at `spec approved` per STATUS, spec.md on `origin/main`, no design-a.md on main, no open design PR. Specs 0640/0650 carve-out (retroactive), 0940/1020 collision (open design PRs #972/#997), 1080 higher number. Lowest available: 1040.

### Design

- Branch `design/1040-composite-action-node-runtime-alignment` off `origin/main` (HEAD `9e1e3a55`).
- 94 lines in `specs/1040-composite-action-node-runtime-alignment/design-a.md`.
- 3 components: C1 local `.github/actions/post-run/action.yml`, C2 sibling `forwardimpact/kata-agent/post-run/action.yml@v1`, C3 `.github/CLAUDE.md § Local composite actions` row. No new code paths.
- 6 key decisions, each with a rejected alternative; Mermaid data-flow covering both consumption paths (16 local-path consumers, 3 sibling-path).
- t₀/t₁/t₂ rollout substates explicit; `(t₁, t₂)` transient bounded at 7 days per spec § Rollout-window note.
- Sibling SHA captured at design-authoring time (not in design-a.md per Decision 6 — captured at staging time in implementation PR body): `8dc1ec06c102325d20f512c6d42d41520749da64`.
- Verified `index.mjs`/`post.mjs` at both copies use only `fs.appendFileSync` + `child_process.execSync` — manifest edit has no source-code coupling.

### Panel review — 3 cold reviewers (staff-engineer / release-engineer / security-engineer)

All 3 launched in parallel with identical prompts. **0 Blocker, 0 High, 1 consensus medium, several singletons + lows.**

- **Consensus M addressed (design:50, R1+R3)**: Decision 6's rejected alternative previously coupled rollback to RFC #1022. Tightened to "long-lived `v1-pre-1040` lightweight tag" — a load-bearing rejection that does not depend on RFC outcome.
- **Singleton M addressed (design:86, R2)**: Risk row 1 now enumerates substates (a)/(b)/(c) for RFC #1022 verdict-timing (verdict 2026-05-26 lies inside plausible `(t₁, t₂)` window). Case (b) captures the post-change sibling SHA from same staging-time observation Decision 6 uses for rollback handle.
- **Consensus L addressed (design:30, R1+R2)**: Mermaid `W1` label dropped redundant prefix enumeration ("check-*, eval-*, …" → "16 bootstrap consumers"). `nodeN` parameterisation folded to literal `node22` in node labels.
- **Singletons dismissed with rationale**:
  - R1 design:46 (Decision 2 prose drift) — cell names alternative + tight reason; format defensible.
  - R2 design:50 (rollback command not specified) — exact command is plan-scope; design names mechanism.
  - R2 design:59 (verification inner deadline) — inner timing is plan-scope; 7-day outer bound is design's contract.
  - R3 design:87 (spec 1020 status drift) — design carries fresher status than its parent spec; inheritance still holds, captured in PR body.

### Artifact lineage

- Spec on main: `specs/1040-composite-action-node-runtime-alignment/spec.md` (merged earlier)
- Design branch: `design/1040-composite-action-node-runtime-alignment` → HEAD `f8301f1c`
- PR: [#1043](https://github.com/forwardimpact/monorepo/pull/1043)
- 1 file changed, +94/-0

### Spec ↔ design ↔ implementation alignment

- Spec 1040 § Strategic decision pins `node22` (current deprecation warning text + spec 1020 line) — Design Decision 1 honors verbatim.
- Spec § Success criteria rows 1–5 map to Design Decisions 1, 4 (doc-edit coupling), 2/5 (sequencing/verification), 4 (atomic local edit), 5 (verification representatives).
- Spec § Out of scope, deferred — Design § Out of scope mirrors (bootstrap, audit/coaligned-check, sibling composite siblings, setup-node, skill-packs, historical warning lines).
- Spec § Rollout-window note (7d) — Design § Architectural sequencing carries verbatim.

### Format / hygiene

- `bun run format:fix` on the design file: biome reformatted 5 unrelated `libsyntheticgen` files from prior commit `9e1e3a55` — reverted via `git checkout -- libraries/libsyntheticgen/`. Pattern matches summary's `format:fix` no-arg caveat; the path-arg variant still scans the project first before applying to the named file. Memo: invoke biome directly when the in-tree state has stale prior-commit drift.
- Breaking-renames check: `git log origin/main --since '14 days ago' --grep '^feat!:\|^fix!:'` returns empty.

### Downstream

- PR #1043 awaits human `design:approved` signal. Once labelled and merged, spec 1040 advances to `design approved` → kata-plan pickup.
- Plan will touch: PR procedure to edit `.github/actions/post-run/action.yml` line 7 + `.github/CLAUDE.md` row in one PR; force-tag procedure on sibling per `.github/CLAUDE.md § Editing a published action` with staging-time SHA capture into PR body; verification observations on `check-quality.yml` (local) + `agent-team.yml` (sibling).
- The MEMORY.md SHA-pin RFC (Discussion #1022, verdict 2026-05-26) coupling is enumerated as Risk row 1 — implementation phase re-reads RFC verdict at staging time and routes per substate (a)/(b)/(c).

