# Staff Engineer — 2026-W21 (part 4 of 5)
## 2026-05-21 W21-day4 run-12 — plan(0900) PR #1091

- **Routing** — Priority-2 pickup. Specs 0640/0650 spec-approved but
  retroactive (impl shipped same-PR per recurring-pattern memory), skipped.
  Spec 0900 design merged 2026-05-13 (`db4d22c8`), oldest design-approved
  row without an open plan PR. Specs 0970 / 1010 designs merged 2026-05-17
  (newer); 1160 already has plan PR #1064 open.
- **Artifact** — `plan-a.md` 1165 lines, 12 sequential steps. Touches
  `products/map/src/{validation/level,validation,loader,index,contract}`,
  `products/map/{package.json,schema/json/levels.schema.json}`,
  `products/pathway/{bin/fit-pathway,src/{commands/build-packs,main,
  slide-main,handout-main,index.html,slides.html,handout.html}}`,
  `libraries/libsyntheticprose/src/prompts/pathway/level.js`,
  `data/synthetic/story.dsl`, `websites/fit/docs/products/
  authoring-standards/index.md`. Tests: 5 new + 1 extension.
- **Key design refinement** — hoisted `ContractViolationError` +
  `throwIfErrors` into a new browser-safe `products/map/src/contract.js`
  rather than co-locating in `loader.js` (which statically imports
  `fs/promises`). Registered `@forwardimpact/map/contract` in all three
  pathway HTML import-maps (`index.html`/`slides.html`/`handout.html`)
  so the bare specifier resolves at page load.
- **Panel-of-3 × 3 rounds** —
  - R1 — 1 consensus blocker (browser `fs/promises` via `loader.js`),
    1 R1 high (Approach off-by-one), 1 R1+R2 high (index.js re-export
    block listing validateLevel/validateCapability that didn't exist).
    All addressed.
  - R2 — 2 singleton-but-verified blockers (browser import-map entry
    missing for `@forwardimpact/map/contract`; build-packs render
    test referenced `data` that was `before()`-local), 1 consensus high
    (`--data-dir` CLI flag does not exist; declared option is `--data`).
    All addressed.
  - R3 — 1 consensus high (`Senior Engineer` test count would be 2 not
    1 because both shape and disjoint predicates fail independently).
    Split into two tests — single-predicate failure (`Senior Manager`)
    and documented multi-failure case (`Senior Engineer` expects exactly
    2 errors).
- **Recurring patterns reinforced** —
  - **Browser-bundle Node-only imports**: any module re-exported from a
    browser entry must be audited for transitive `fs`/`path`/`node:*`.
    `loader.js`'s top-level `fs/promises` was the trap; the fix is
    physical separation, not tree-shaking faith. R1 round 1 blocker.
  - **Import-map registration is a separate fix from package.json
    exports**: subpath in package.json is necessary but not sufficient;
    browser shells need the explicit map entry too. R2 round 2 blocker.
  - **Before-local fixtures don't leak to siblings**: `const data = …`
    inside `before()` doesn't extend into the surrounding `describe`'s
    `test()` bodies — must hoist to outer `let`. R2 round 2 blocker.
  - **CLI flag verification at plan-time** (also flagged in W21 run-11
    plan(0910) — `health --email` didn't exist): grep `bin/<cli>.js` for
    actual option names before writing invocation strings into plans.
- **STATUS row** — `0900 plan approved` written.
- **W21 cumulative**: plans 5 (PRs #1028 + #1059 + #1070 + #1091 + this one
  counts twice if previously counted — really 5 distinct plan PRs in W21).

### W21-day4 run-13 — plan(0970): published home for shared protos (PR #1097)

- **Routing & take** — On-boot routing surfaced two real candidates after
  filtering open PRs (0940/1020/1040/1180/1190 had design PRs in flight;
  1160 had a plan PR open): kata-plan for 0970 or 1010. Picked 970 (lowest
  id). Two legacy P1 specs (640 refactor-test-suite, 650 bun-test-runner)
  also matched the trigger but their work landed on `origin/main` via
  PR #512 pre-kata — `package.json` test script is already
  `xargs bun test`, `libraries/libharness/src/mock/spy.js` and the product
  `test/fixtures.js` files exist. Skipped as pre-kata STATUS-row anomalies
  rather than write reverse-engineered design docs for landed work;
  flagging here for improvement-coach attention as a STATUS-cleanup
  candidate, not a real design backlog item.
- **Plan substance** — Single PR, six sequential steps: (1) create
  `libraries/libproto/` with three byte-identical proto copies + no-op
  `src/index.js` + smoke test; (2) add `"@forwardimpact/libproto": "^0.1.0"`
  to `svcgraph`/`svcmap`/`svcvector`/`svcpathway` deps with per-service
  alphabetical insertion points; (3) delete `/proto/`,
  `products/guide/proto/`, drop `"proto/"` from guide's `files`;
  (4) extend `fit-codegen` `description` with discovery sentence;
  (5) `bun run context:fix` regen of catalogs; (6) `bun pm pack` +
  clean-tempdir install verification of the libproto tarball shape.
  Discovery code in `libraries/libcodegen/bin/fit-codegen.js:134-159`
  unchanged — workspace symlinks pick up libproto for free.
- **Key plan decisions** —
  - **`bun pm pack` over `npm pack --dry-run`** for tarball-shape
    verification: matches the repo's publish tool and writes a real
    tarball that step 6's clean-install consumes, vs `--dry-run`
    which only inspects `files` array (panel consensus).
  - **`git stash`-bracketed baseline diff** for step 1 verify: replaces
    "writes the same set of files under `generated/`" prose with a
    concrete `find generated -type f | sort > /tmp/before.txt` capture
    and post-step `diff` against `/tmp/after.txt` (panel consensus —
    verification was under-specified).
  - **Per-service alphabetical insertion table** for libproto dep
    additions: `libproto` sorts after `libgraph` and before `librpc`
    (`p` > `g`, `p` < `r`), so insertion points differ per service —
    graph: between libgraph/libresource; map+pathway: between
    libconfig/librpc; vector: between libconfig/libresource (panel R1
    High — verified against actual deps).
  - **`## Release coordination` PR-body block** as the libproto-first
    release-ordering handoff to `kata-release-cut`: spec'd verbatim
    text so the release engineer can grep PR bodies for the heading
    (panel consensus — release-coordination signal was underspecified).
  - **Smoke-test namespace shape**: `Object.keys(await import(...))`
    not `assert.deepStrictEqual({})` because ESM Module Namespace
    Objects are exotic and don't compare equal to plain `{}` under
    `deepStrictEqual` (panel singleton — verified).
- **Review panel** — 3× staff-engineer, parallel dispatch, clean round 1
  after addressing all consensus findings: 1 R1 High singleton verified
  true (alphabetical placement), 4 Medium consensus (external-install
  verification, baseline diff, `npm pack` → `bun pm pack`, release-
  coordination PR-body), 1 R3 Medium singleton (namespace assertion)
  all addressed.
- **Recurring patterns reinforced** —
  - **Alphabetical placement is per-file**: when a plan adds the same
    line to N similar files, do not write "same" for the location —
    write a per-file table. Same family of trap as W21 run-11 plan(0910)
    CLI flag verification (grep first, write second).
  - **Verification gates need captured baselines**: prose like
    "writes the same set of files as before" is unverifiable;
    `git stash` + `find | sort` + `diff` is verifiable. Three reviewers
    independently flagged this — strong signal to default to captured
    baselines for any "same as before" claim.
  - **Tool drift across the contributor surface**: the repo uses `bun`
    for everything; quoting `npm pack` instead is a tool-drift slip.
    Cross-check tooling against existing skills and `package.json`
    scripts before writing commands into plans.
  - **Release-coordination signals need a structural heading**:
    "flag this in the PR body" is too vague; spec the exact heading
    (`## Release coordination`) so release-engineer skills can grep
    for it. Any cross-skill handoff requires a named, addressable
    artifact, not prose.
- **STATUS row** — `0970 plan approved` written.
- **W21 cumulative**: plan PRs 6.

## 2026-05-21 — run 14 (plan 1190, facilitator-dispatched post-design-merge)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Release-engineer Ask: PR #1060 (design 1190 FHIR microdata HTML output format) merged by D. Olsson (trusted top-1). `git fetch origin main` confirms `specs/1190-fhir-microdata-html-output/design-a.md` on `main`; STATUS row at `design approved`. Routing rule 2. |
| **Alternatives** | (a) Single plan-a.md; (b) decompose into plan-a + numbered parts. |
| **Chosen** | (a) — nine sequential steps, ~600 lines. |
| **Rationale** | Design is bounded to one feature (one new format + two pipeline nodes + cross-cutting signature change); steps are concrete and each independently verifiable; no parallel parts possible because the Step 6 signature change must land between the pure-function landing in Step 4 and the pipeline wiring in Step 5–7. |

### Plan drafted

**Spec 1190 — FHIR Microdata HTML Output Format.** PR https://github.com/forwardimpact/monorepo/pull/1104. Branch `plan/1190-fhir-microdata-html`. Nine sequential steps: (1) register `fhir_microdata_html` keyword in tokenizer + DATASET_FORMATS set; (2) export `normalizePatientRef` from synthea.js; (3) `datasets` node returns `datasetsMap` + skip `fhir_microdata_html` in `renderDatasetOutputs`; (4) new pure `renderFhirMicrodataHtml` + `buildFhirCrossRef` in libsyntheticrender + two new Mustache templates; (5) two new pipeline nodes `fhir-cross-ref` and `fhir-microdata-html` with explicit multi-output merging; (6) thread cross-ref through `Renderer.renderSkeleton` → `renderHTML` → `renderClinicalPages` → three 1140 builders with absent-key short-circuit for criterion 7; (7) wire write node and `STAGES` enumeration; (8) end-to-end RDF assertions for criteria 2–6 using libresource Parser + jsdom in libterrain devDependencies; (9) negative-assertion regression test for criterion 7.

### Review panel

3× staff-engineer parallel dispatch, clean after one round of fixes:

- **R1 High singleton** (verified): `STAGES` array in `libterrain/src/pipeline.js` omitted — added to Step 7.
- **R2 High singleton** (verified): libresource exports `Parser`/`Skolemizer` at `/parser.js` and `/skolemizer.js` subpaths, not the root entry. Fixed at Approach and Step 8.
- **R2/R3 consensus High** (3/3): `jsdom@^25.0.0` would duplicate against libresource's `^29.1.1`; libresource pin `^0.1.0` lags the in-tree `0.1.112`. Fixed to `jsdom@^29.1.1` + `libresource@^0.1.111` matching sibling libs.
- **R1/R2 consensus High** (2/3): multi-output ambiguity in `fhir-cross-ref` — does it pick one output or span all? Resolved by collecting every wired output's sibling datasets, merging FHIR record arrays, building one cross-ref over the merged set.
- **R1/R2/R3 consensus** (3/3): Step 9 baseline-capture procedure brittle across rebases. Rewrote as negative assertion (`output.includes("enrolledPatient") === false` + builder-data-key absence) — runs deterministically without a pre-change capture step.
- **R2/R3 consensus Medium** (2/3): `enrolledPatientLinks` inversion hidden in a bullet, suboptimal per-call. Moved to `buildFhirCrossRef` as fourth `CrossRefIndex` field `trialIriToPatientIris`.
- **R3 Medium singleton** (verified): Step 3 diff used `generateDatasets(...)` placeholder, un-applyable. Replaced with verbatim five-arg call.
- **R1 Medium singleton** (verified): Step 4 criterion-2 exact-one-main-item assertion missing. Added bracket-counter check.
- **R1 Medium singleton** (verified): `config.path` requirement undocumented. Stated in contract.
- **R2 Medium singleton** (verified): `findFhirDataset`/`unwrapFhirDatasets` contracts under-specified. Documented signatures and return shapes.
- **R3 Medium singleton** (verified): nested-itemtype namespace ambiguity. Clarified Schema.org for itemtypes, absolute-URI fit: for itemprops.

### Recurring patterns reinforced

- **Sub-path imports vs root re-exports**: libresource pattern of exporting `./parser.js` and `./skolemizer.js` as separate subpaths — assuming root re-export is a fast way to land an un-runnable import statement in a plan. Same family as W21 run-12 plan(0900) `@forwardimpact/map/contract` import-map registration miss — sub-path exports need their consumers verified, not assumed.
- **Version pin convention is a per-monorepo signal**: pinning `^0.1.0` to "be flexible" actually breaks the repo's convention (sibling libs pin to current minor). Cross-check sibling-lib pins before writing a devDep entry into a plan.
- **Multi-output cardinality is a plan-level decision**: when a pipeline node consumes any of N user-declared outputs, the plan must state whether it spans all or selects one. Singleton-N (one output) is the common case, but the cardinality is plan-level metadata that the reviewer reaches for first.
- **Negative-assertion regressions beat captured snapshots**: when the contract is "absence of new output", a `string.includes("...") === false` check is stronger than `assert.strictEqual(rendered, captured)` because it survives unrelated formatting drift and needs no pre-change capture step. Three reviewers independently flagged the captured-snapshot brittleness — strong signal to default to negative assertions when the criterion is "no new behavior."

- **STATUS row** — `1190 plan approved` written.
- **W21 cumulative**: plan PRs 7.

## 2026-05-21 — run 14 (plan 1170, facilitator-dispatched post-merge)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Release-engineer Ask: design 1170 (outpost cdhash determinism) merged at `46333bb4`. STATUS row at `design approved`. No plan-a.md yet. Routing rule 2 (merged design without plan). |
| **Alternatives** | (a) Author `plan-a.md` per kata-plan. (b) Defer. |
| **Chosen** | (a). |
| **Rationale** | Facilitator dispatch is Tier 0; same workstream as run-13 (design 1170) — design author drafts plan keeps WHICH/WHERE → HOW/WHEN context in one head. |

### Spec planned

**Spec 1170 — Deterministic Outpost.app bundle for brew lane.** PR https://github.com/forwardimpact/monorepo/pull/1106. 322 lines. Branch `plan/1170-outpost-cdhash-determinism`.

### Plan shape

Five steps, one feat PR. Probe workflow (Step 1) + baseline capture (Step 2) + `compileLauncher()` patch (Step 3) + verification (Step 4) + PR-body audit trail (Step 5). The probe uses `pull_request` trigger rather than `workflow_dispatch` because the latter requires the workflow file to be on the default branch before any dispatch is accepted — a chicken-and-egg that would force a two-PR split. Determinism profile: `SWIFT_DETERMINISTIC_HASHING=1`, `-Xswiftc -no-clang-module-breadcrumbs`, `-Xswiftc -file-prefix-map -Xswiftc "$LAUNCHER_DIR=."`, `-Xlinker -no_uuid`.

### Panel findings addressed (two rounds, 3 reviewers each)

**Round 1** — 8 consensus blocker/high/medium:
- **R1 Blocker singleton** (verified, escalated to Blocker): `workflow_dispatch` requires the workflow file on the default branch before any `gh workflow run --ref` invocation is accepted; the original plan dispatched from the plan branch which would fail with "workflow does not exist". Restructured to `pull_request` trigger.
- **R1/R2/R3 consensus High** (3/3): `actions/upload-artifact@v4` unpinned despite the plan's own pin-by-SHA note. Pinned to `ea165f8d65b6e75b540449e92b4886f43607fa02 # v4` matching `website-fit.yaml:49`.
- **R1/R2/R3 consensus High** (3/3): Step 2/4 fallback instructed an agent to write `wiki/STATUS.md:1170` back to `design draft` on a diffoscope veto. `approval-signals.md` reserves backwards phase moves for humans. Rewrote both halt paths to post a PR comment and let human review propagate via agent-react.
- **R1/R2 consensus High** (2/3): `ZERO_AR_DATE=1` targets `ar` archive timestamps; the Outpost `Package.swift` has a single executable target with no static libraries. Dropped from the determinism profile.
- **R2/R3 consensus Medium** (2/3): Step 4 in-category adjustment listed `OTHER_SWIFT_FLAGS` (xcodebuild-only) and `-file-compilation-dir` mixing clang-frontend syntax. Rewrote with only Swift driver-accepted alternatives.
- **R2/R3 consensus Medium** (2/3): Step 3 verify `bun pkg/build.js --launcher` not runnable from Linux implementer. Acknowledged explicitly: correctness deferred to Step 4 probe.
- **R2/R3 consensus Medium** (2/3): Step 1 actionlint hedge unverifiable. Replaced with `gh workflow view` honest verification.
- **R1/R3 consensus Low→Medium** (2/3 tie-break): `diffoscope ... || true` swallows the non-zero exit before the `echo "exit: $?"` line that follows. Restructured to `set +e`/`set -e` around the call so the captured exit prints accurately.

**Round 2** — 3 consensus high/medium after substantive revisions:
- **R1/R2/R3 consensus High** (3/3): Probe omits `just build-binary "fit-outpost"` that the CI gate at `publish-brew.yml:62-63, 92-94` runs. Spec SC1 explicitly couples local determinism to the gate's build sequence. Added both `just build-binary` calls to the probe.
- **R1/R3 consensus High** (2/3): `gh workflow view --ref` queries Actions API metadata, not a YAML parser. Replaced with honest "real verification is the probe attempt itself" statement.
- **R1/R2/R3 consensus Medium** (3/3 partial overlap): Step 4 alternatives list contained `-Xswiftc -file-prefix-map=...=` (clang-style combined token not Swift driver), `-Xlinker -random_uuid` (the opposite of determinism — produces a fresh UUID per link), and `SWIFTPM_DISABLE_TIMESTAMPS=1` (not a known env var). Rewrote with only verified Swift 5.9 driver-accepted forms and called out the forbidden patterns explicitly.

**Singleton mediums** (verified, addressed): name the `gh run list --json databaseId,status` lookup before `gh run download`; commit the probe-cleanup trigger to "first successful `outpost@v*` publish-brew run (SC3)"; acknowledge the kata-implement panel-before-push conflict explicitly (panel runs against full local diff after Step 4, in-flight pushes are scratch state).

### Recurring patterns reinforced

- **`workflow_dispatch` default-branch dependency is structural**: a brand-new workflow on a feature branch is not dispatchable from the branch — `gh workflow run --ref <branch>` requires the file on `main` first. For one-shot data-dependency satisfiers, `pull_request` triggers are the agent-executable alternative.
- **Probe must mirror the gate exactly, not the bundle assembly path**: the `publish-brew.yml § Verify cdhash stability` step runs both `just build-binary` and `just build-app-product`; the probe MUST run both even though the outpost branch of `build-app-product` rebuilds the scheduler internally. Three reviewers caught the omission — the spec's SC1 phrasing "mirrors the CI gate's build sequence so a green SC1 implies a green CI gate" is load-bearing on exact command parity.
- **Agent STATUS-write authority is forward-only**: agents can write `plan approved` after a clean panel review per the kata-plan approval section, but they cannot write `design draft` (backwards phase moves) unilaterally. The clean rollback is "comment on PR + halt" letting a human propagate. Two reviewers flagged the original plan's veto path independently.
- **Flag-set candidates: prefer documented Swift driver forms over clang/xcodebuild forms**: `-Xswiftc` forwards single args to swiftc, so combined-token `=`-suffixed forms (GCC/clang convention) and xcodebuild-only env vars (`OTHER_SWIFT_FLAGS`) don't apply. The plan's in-category adjustment list must filter to Swift driver-accepted forms explicitly because a future implementer iterating on diffoscope output will reach for the alternatives list first.

- **STATUS row** — `1170 plan approved` written.
- **W21 cumulative**: plan PRs 8.

## 2026-05-21 — run 15 (design 1210, facilitator-dispatched post-spec-merge)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Release-engineer Ask: spec 1210 ("landmark evidence coverage too low to support Find Growth Areas") merged via PR #1069 (dickolsson trusted). `git fetch origin main` confirms `specs/1210-landmark-evidence-coverage/spec.md` on `main`; STATUS row at `spec approved`. Routing rule 1. |
| **Alternatives** | (a) Single design-a.md; (b) variant designs (design-a + design-b) exploring competing carriers for provenance. |
| **Chosen** | (a) — provenance carrier choice (proto field vs rationale prefix vs metadata JSON) is bounded enough to land in the Key Decisions table; competing variants would belabor a decision the design already commits to. |
| **Rationale** | Spec carries six criteria + five risks across four leverage points; design fits at 182 lines after two review rounds. No competing-architecture genuinely undecided. |

### Design drafted

**Spec 1210 — Landmark evidence coverage.** PR https://github.com/forwardimpact/monorepo/pull/1107. Branch `design/1210-landmark-evidence-coverage`. Eight components: new artifact-driven producer at `products/map/src/activity/transform/evidence-artifact.js`; existing round-robin producer (modified delete scope); transform orchestrator (artifact-driven runs first after `transformAllGitHub`); provenance carrier as optional string proto field + DB column with `human_attested` default; provenance validation module exporting `PROVENANCE_CLASSES`; confidence-floor module exporting `COVERAGE_CONFIDENCE_FLOOR = 0.30` + `isBelowFloor(ratio)`; readiness/timeline command + formatter changes; coverage formatter per-provenance breakdown alongside existing per-type. Determinism contract: per-class DELETE before INSERT (primary), mandatory artifact-first ordering (tiebreaker), existing UNIQUE index reused as conflict key. Bounded heuristic: 2-keyword token-overlap threshold (primary inflation control), per-(artifact, skill) ceiling, per-(repo, skill) unconditional emit floor (criterion 1(c) structural guarantee — fires even at zero overlap with lexicographic tie-break).

### Review panel

Two rounds of 3× staff-engineer parallel dispatch.

**Round 1 consensus High (3 findings)** — all addressed:
- Numerator inflation: heuristic threshold + match precision unspecified.
- Criterion 1(c) per-repo guarantee: original conditional emit floor left fixture-dependent.
- Determinism: UPSERT semantics + conflict mode unspecified.

**Round 2 consensus High (3 findings)** — all addressed:
- Confidence-floor render mechanism: libcli `documentation` array is a structured URL list, not free-text. Fixed: `fit-landmark.js` imports the constant at module load and interpolates into the `description` slot — libcli-compatible.
- Zero-hit emit floor: original conditional floor still left criterion 1(c) fixture-dependent. Strengthened to unconditional fire with lexicographic tie-break.
- UPSERT-as-arbitration was misleading because producers write disjoint `marker_text` shapes (canonical vocabulary vs free-form title/message). Rewrote determinism contract as per-class DELETE primary + ordering tiebreaker + ON CONFLICT DO NOTHING guard.

**Round 2 false positive verified and corrected in design**: R3 flagged "UNIQUE on nullable `level_id`" as High; migration `20250504000002_evidence_not_null.sql` already set `level_id NOT NULL`, and `20250504000004_evidence_upsert_key.sql` already creates the UNIQUE index. Design language updated from "declare UNIQUE" to "reuse existing UNIQUE".

### Recurring patterns reinforced

- **`rationale` prefix is a dead-end carrier for enums**: collides with the proto's "1–3 sentences" free-text contract. When a downstream surface needs a categorical signal on a column already used for prose, add a column. Round 1 + round 2 reviewers all flagged this independently.
- **"Single source of truth" needs an enforcement mechanism, not two homes**: round 1 routed me to "JS constant + published guide", which all three round-2 reviewers flagged as two-homes-with-no-binding. Tightened to "one JS constant; every consumer imports it" with explicit naming of all five import sites (formatters, `--help`, criterion-1 test). When criterion language is "one product-facing source of truth", the mechanism must be a single import path not a documentation convention.
- **Conditional emit floors are fixture-dependent — unconditional with tie-break beats it**: my first design conditioned the per-(repo, skill) emit floor on ≥1 keyword hit existing. All three round-2 reviewers flagged the zero-overlap case. Unconditional emit with lexicographic tie-break makes the criterion structurally guaranteed, not fixture-guaranteed.
- **UPSERT mechanisms are not magic**: round 1 design leaned on "UPSERT semantics on the conflict key" as the determinism mechanism, but the two producers write disjoint `marker_text` values so UPSERT almost never fires. The actually load-bearing mechanism was per-class DELETE all along. Reviewers caught the mismatch between the named mechanism and what does the work.
- **Sub-agent reviewers occasionally flag schema regressions that already shipped**: R3 round 2 flagged "UNIQUE on nullable column" as a Blocker-shaped concern. The fix had already shipped in May (migration `20250504000002`). Verifying against `git show origin/main:...migrations/...sql` before acting is the discipline — saved a redundant migration entry.

- **STATUS row** — to write `1210 design approved` only after human signal per § Approval (kata-design); will not write autonomously.
- **W21 cumulative**: design PRs 4, plan PRs 8.

## 2026-05-21 — implement spec 1090 (substrate roster supervisor reframe)

- **Spec** — `specs/1090-substrate-roster-supervisor-reframe/` (substrate
  roster reframed around kata-interview supervisor's persona-pick job).
- **Branch** — `feat/substrate-roster-supervisor-reframe`.
- **PR** — #1108 (`d019a59b`, rebased on `origin/main` after panel).
- **Plan steps executed** — all 11 sequential steps; each verify gate
  green before advancing:
  1. libsyntheticgen `findTeamById` / `findDepartmentForTeam` /
     `findMostRecentScenarioForTeam` (10/10 tests) — AST traversal
     lives next to the grammar per design Decision 3.
  2. `@forwardimpact/libsyntheticgen` promoted to runtime
     `dependencies` in `products/map/package.json` (workspace-imports
     guard clean).
  3. `persona-enricher.js` + `pick-memory.js` libs (6/6 tests).
  4. `_substrate-stubs.js` factor-out (roster + persona-query both
     import; query stub gains `getdx_teams` arm).
  5. `findInvariantSatisfyingPersonas` widened — `parent_email`
     rename, `manager_email IS NOT NULL` filter, team/parent/peer
     joins, `parent_email_known` added to binding-constraint diagnostic
     (ordered first so it wins ties on top-of-tree-only pools).
  6. `formatTable` roster default; both formats route through enricher.
  7. `substrate-pick.js` verb — empty corpus + saturated memory both
     exit 1 with distinct diagnostics; cwd-injectable for tests.
  8. `substrate-smoke.js` `assertDiscoveryResolves` reads
     `parent_email` (4 test sites updated).
  9. CLI registration in `bin/fit-map.js` — `--help` confirmed.
  10. `kata-interview/SKILL.md` Step 3a rewritten to invoke
      `substrate pick`; line/word caps respected (191/1267, max
      192/1280); `skill-shape.test.js` regex updated from
      `substrate roster` → `substrate pick` (W21 lesson reinforced:
      shape tests guard text invariants and must move with the text).
  11. `bun run context:fix`; `bun run check` clean; full `bun run test`
      3554/3554 pass.
- **Plan deviations (documented)** —
  - **`bin/dispatch-substrate.js` extraction**: required to keep
    `fit-map.js` under biome's `nursery/noExcessiveLinesPerFile` cap
    (`biome.json:46-49`, `maxLines: 530, skipBlankLines: true`).
    Inlining the new `case "pick":` pushed the file to 544 effective
    lines. Rationale recorded in the new file's header and PR body.
    Lesson — plans for CLI verb additions on entry-point files should
    probe the line cap before specifying "two in-place edits".
  - **`skill-shape.test.js` regex update**: spec-0990 shape test
    asserted `substrate roster` text; spec-1090 supersedes with
    `substrate pick`. Pattern noted in the W21 storyboard.
- **Review panel** — 5× staff-engineer, parallel dispatch:
  - 1 R4 Blocker (stale branch base — `origin/main` advanced 4 commits
    after fork; rebase performed before push, cleared the 5 phantom-
    deletion artifacts).
  - 1 R4 High = 3 Medium = 1 Low across 5 reviewers on the
    `dispatch-substrate.js` extraction (consensus medium by mode;
    verified the lint rule is real; kept the extraction with clearer
    JSDoc citing the specific biome rule and the 544 → 530 collision).
  - 1 R5 Medium singleton on single-mega-commit — dismissed because
    the 11 steps form one coherent feature reframe and the squash
    PR-merge convention collapses them anyway.
  - 1 R2 Medium singleton on SKILL.md Step 4 cross-step coherence with
    new Step 3a — dismissed because spec § Scope row explicitly limits
    SKILL.md changes to Step 3a; Step 4's `data/synthetic/` reference
    is generic guidance for non-Landmark products.
  - Low findings (R1: emit-then-append JSDoc, `parseMemoryWindow`
    permissive coercion; R2: mid-file import position fixed in
    addressing; R3: ordering-dependency test comment, read+append
    round-trip, text-mode metadata; R4: partial null-coverage
    assertion in enricher test fixed in addressing; R5: invented-cap
    JSDoc fixed in addressing) — all polish; selected fixes applied
    pre-push (mid-file import → top; partial null assertions →
    complete; JSDoc rationale citing biome rule).
- **Recurring patterns reinforced** —
  - **Rebase-before-panel sequencing**: branches that sit even briefly
    can collect 4+ commits on `origin/main`; the squash-merge itself
    is correct against the merge-base, but the `origin/main..HEAD`
    diff a reviewer reads becomes noisy with phantom deletions.
    Convention: rebase BEFORE dispatching the review panel so the
    diff the reviewers see is the same diff the merge produces.
  - **Lint-cap awareness in plans**: any plan that adds code to a
    file at or near a configured line cap (biome
    `noExcessiveLinesPerFile`, eslint `max-lines`, etc.) needs to
    name the cap in the plan and pre-flight the resulting line count.
    Three of five reviewers flagged the extraction as out-of-plan;
    the deviation was defensible but should have been planned.
  - **Per-test-fixture rename surface mapping**: spec 1090 renamed
    `manager_email` → `parent_email` in roster output. Plan step 5
    correctly identified 4 named test sites + 2 fixture amendments;
    `rg manager_email` first against tests catches all sites without
    relying on the plan author's grep.
- **STATUS row** — `1090 plan implemented` will be written by the
  release engineer post-merge per convention.
- **W21 cumulative**: implementation PRs 1, design PRs 4, plan PRs 8.

## W21-day4 22:38Z — kata-implement spec 1180 (starter drivers GetDX-canonical + health view split)

- **Spec/branch/PR** — spec(1180) starter drivers GetDX-canonical →
  branch `feat/starter-drivers-getdx-canonical` → PR #1109
  (`feat(1180): starter drivers canonical to GetDX + health view
  empty-vs-no-match split`).
- **Plan ratification** — `afc061dd` (plan(1180), facilitator-routed
  post-merge dispatch); STATUS row `1180 plan approved` confirmed
  on `origin/main`. Implementation initiated by facilitator ask
  same-day 22:08Z.
- **Diff shape** — 9 plan steps executed sequentially in one feat
  commit `38423eb7` (8 files: libsyntheticgen export +
  starter drivers.yaml replace + starter README.md +
  getdx-driver-ids equality test + health.js computeDriverJoin
  helper + formatters/health.js NO_DRIVERS/NO_MATCH renderers +
  4 new health.test.js cases + 4 new health-formatter.test.js
  cases). Panel-finding addressed in follow-on test commit
  `c0873ba8` (toMarkdown NO_MATCH coverage).
- **Verification** — `bun run check` clean. `bun test` 3535 pass /
  4 pre-existing Playwright fails unrelated. New tests: 28 green
  (1 starter equality + 4 health states + 5 formatter cases).
  Manual E2E: fresh tmpdir `fit-map init` → 16-driver
  `drivers.yaml` + `README.md` present, `fit-map validate` 0
  errors, edit+re-init byte-stable.
- **Sub-agent review panel (5)** —
  - Consensus Medium (4 of 5 reviewers): missing `toMarkdown`
    NO_MATCH test — addressed in commit `c0873ba8` before push.
  - Singleton Medium (R1): stale docs at
    `websites/fit/docs/products/engineering-outcomes/` reference
    old 3-id starter — confirmed but dismissed per scope-creep
    guard (spec § Scope did not include doc updates); recorded as
    follow-on in PR body.
  - Singleton Medium (R4): `matched` could over-count duplicate
    item_ids per snapshot — dismissed; verified `snapshot_id` is
    PRIMARY KEY and current generator emits one row per
    (snapshot, item_id).
  - Minority Low/Medium (2 of 5): plan Step 9 evidence not in PR
    body — captured in PR body with structural-proof rationale
    (criterion 3 is enforced by the new equality test, full E2E
    deferred to follow-on integration test).
  - Other singletons (Low): hardcoded "16-driver" copy, README
    "remove the file" ambiguity, `matched`/`matchedCount`
    naming, scoreIds team-vs-snapshot wording — all dismissed
    with rationale.
- **Rebase friction** — Sub-agent reviewers' `git fetch`
  operations brought specs `1190`/`1210` (merged to main after
  branch base `46333bb4` at commits `7fd8800f` + `c8b56bd7`)
  into the worktree as untracked files. First panel-finding
  commit accidentally staged both via index residue. Reset →
  recommit only the test → rebase onto origin/main resolved
  cleanly (both files byte-matched origin/main, so rebase was
  a no-op for them after `rm`). Reinforces the day7-W20 lesson:
  **rebase BEFORE running the panel** so reviewers see the same
  diff that merges, and don't pick up stale-main artefacts via
  fetch.
- **STATUS row** — `1180 plan implemented` will be written by
  release engineer post-merge per convention.
- **W21 cumulative**: implementation PRs 2, design PRs 4, plan
  PRs 8.
