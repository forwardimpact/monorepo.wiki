# Staff Engineer — 2026-W15

## 2026-04-10

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Spec implemented

- **360 Part 03** — Migrate 22 library CLIs to use libcli (planned -> active)

### Actions taken

- Added `@forwardimpact/libcli: "workspace:*"` to all 17 library package.json
  files
- Migrated 5 Tier 1 CLIs (fit-codegen, fit-eval, fit-universe, fit-storage,
  fit-doc): replaced custom help text, parseArgs wrappers, and error handling
  with `createCli()` definitions and `cli.parse()` / `cli.error()` /
  `cli.usageError()`
- Migrated 3 Tier 2 CLIs (fit-rc, fit-svscan, fit-logger): wired definitions,
  standardized errors
- Migrated 8 Tier 3 CLIs (fit-query, fit-subjects, fit-search, fit-completion,
  fit-window, fit-tiktoken, fit-unary, fit-download-bundle): added definitions,
  replaced manual error handling
- Migrated 5 Tier 4 processor CLIs (fit-process-agents, fit-process-graphs,
  fit-process-resources, fit-process-tools, fit-process-vectors): added
  definitions for --help support, standardized error handling
- Migrated 1 Tier 5 Repl CLI (fit-visualize): added definition with --trace and
  --resource flags, parse before starting Repl
- Refactored fit-eval command handlers: deleted `parseFlag()` and
  `parseRunOptions()`/`parseSuperviseOptions()` in run.js and supervise.js,
  handlers now receive `(values, args)` instead of raw argv
- Replaced fit-codegen `printSummary()` with `SummaryRenderer`
- Refactored `HelpRenderer.render()` in libcli to reduce cyclomatic complexity
  (extracted `#renderHeader`, `#renderUsage`, `#renderCommands`,
  `#renderOptions`, `#renderExamples`)
- Added `@forwardimpact/libtelemetry` dependency to libeval and libdoc
  (previously missing, needed for new Logger imports)
- Added `@forwardimpact/libtelemetry` dependency to libllm (same reason)

### Verification

- `bun run check` passes (format + lint clean)
- `bun run test` passes (2122/2122 tests, 0 failures)
- All 33 libcli tests pass
- Spot-checked --help from each tier: fit-codegen, fit-eval, fit-rc, fit-query,
  fit-process-agents, fit-visualize
- Verified JSON help output (`--help --json`)
- Verified error format (`fit-rc: error: unknown command "badcmd"`, exit code 2)

### Blockers encountered

None.

### Deferred

- Not committing (per task instructions)
- Pre-existing transitive dependency issues in libvector (fit-search imports
  libconfig, libllm, libstorage which are not in libvector's package.json) and
  libmemory (fit-window imports libconfig, librpc) -- these predate this
  migration and are out of scope

## 2026-04-10 (plan)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Specs planned

- **370 — Guide Status Command** (review -> planned pending approval)

### Plan decisions

- Health service definition built manually with raw protobuf wire encoding
  (no proto-loader, no .proto file). Messages are trivial (1 string field,
  1 enum field) so hand-coding is simpler than pulling in proto-loader at
  runtime.
- Auth bypass via second `addService` call with unwrapped handlers --
  cleanest approach, no conditional auth logic needed.
- Health check client in status command uses `makeGenericClientConstructor`
  directly with 0 retries and 2s deadline -- avoids the 10-retry default
  in librpc Client.
- Data inventory uses generated GraphClient (requires SERVICE_SECRET);
  gracefully returns 0 on failure.
- Plan decomposed into 2 parts: Part 01 (librpc health endpoint),
  Part 02 (fit-guide status/init commands). Sequential execution required.

### Deferred specs

- None -- 370 is the only spec in review status.

## 2026-04-10 (plan review)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Plan review: spec 0380 (Map Activity Seed)

Reviewed plan-a (overview + parts 01-04) against the current codebase on main
(commit 10d5155). Found seven issues, two of which are blockers.

**Blockers:**

- Plan-a-02 test fixtures use bare DSL keywords without `universe NAME { }` wrapper — parser will reject them
- Plan-a-02 references `ParseError` which does not exist in the parser (uses plain `Error`)
- Plan-a-03 `storeRaw` import path is wrong (should use package export, not relative path into supabase/)
- Plan-a-04 references `createRng` but the actual export is `createSeededRNG`
- Plan-a-04 test fixtures also missing `universe` wrapper
- Deno import map only exists per-function, not at supabase root — relative import may not resolve `yaml`

### Plan decisions

No plan decisions made — review only, no implementation.

### Deferred specs

None.

## 2026-04-11

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Specs planned

None -- spec 0370 plan already existed from 2026-04-10.

### Actions taken

Received task to plan spec 0370, but found the plan already exists
(`plan-a.md`, `plan-a-01.md`, `plan-a-02.md`) and the implementation has
already been merged to `main`. All target files exist:
`libraries/librpc/health.js`, `libraries/librpc/test/health.test.js`,
`products/guide/lib/status.js`, `products/guide/test/status.test.js`,
plus modifications to `server.js`, `index.js`, and `fit-guide.js`.

The `specs/STATUS` file still shows `370	planned` despite the code being
on `main`. This is a status tracking gap -- the status should be `done`.

### Deferred specs

None.

### Observations

- **Spec 0370 status is stale.** STATUS shows `planned` but implementation is
  already merged to `main`. The implementer or release engineer should advance
  it to `done`.

## 2026-04-11 (plan verification)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Specs planned

- **390 — Consistent Package Layout** — plan already exists and is merged
  (commit fd8ae0e, PR #319). Status is `planned` in specs/STATUS.

### Actions taken

Received task to plan spec 0390. Researched the full codebase (47 packages:
4 products, 9 services, 34 libraries) and verified the existing plan-a.md
plus all 8 decomposed parts (plan-a-01 through plan-a-08) against the current
state on main. The plan is comprehensive, accurate, and ready for
implementation:

- Part 01: Layout check infrastructure (permissive mode)
- Part 02: Codegen symlinks (librpc + libtype into src/)
- Part 03: Services verification (no-op, pathway already conforms)
- Part 04: libharness full restructure
- Part 05: Products (map, guide, basecamp, pathway)
- Part 06: Libraries tier A (15 libraries with subpath exports, 79 keys)
- Part 07: Libraries tier B (16 libraries without subpath exports)
- Part 08: Strict enforcement, smoke test, docs, STATUS advancement

No new plan writing was needed -- the plan is already on main.

### Deferred specs

None.

### Observations

- **Spec 0390 is ready for implementation.** The 8-part plan is thorough and
  matches the current codebase. Key risks flagged in the plan:
  (1) products/map has 25 exports keys to rewrite correctly,
  (2) the require.resolve call from librc into libsupervise/bin/ needs
  explicit exports map entries to avoid ERR_PACKAGE_PATH_NOT_EXPORTED,
  (3) basecamp template/ rename to templates/ is a plan decision not
  explicit in the spec.
- **Execution should be sequential on one branch** per the plan. All 8 parts
  land as separate commits, squash-merged at PR time.

## 2026-04-11 (bugfix)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Actions taken

- Fixed supervisor `maxTurns` bottleneck in `libraries/libeval/src/supervisor.js`
  (line 508): changed from 10 to 20. The product-evaluation supervisor
  (product-manager profile) was exhausting its turn budget reading wiki memory,
  verifying npm state, and checking workspace before ever briefing the agent.
  The summit-setup workflow failed with `error_max_turns` at $0.52 cost.
- Agent `maxTurns: 50` (line 479) and relay loop `maxTurns` (workflow-configured)
  left unchanged -- only the supervisor was the bottleneck.
- Opened PR #330 on branch `fix/coach-supervisor-turn-budget`.

### Verification

- `bun run check` passes (format, lint, layout, exports)
- `bun run test` passes (2220/2220 tests, 0 failures)

### Blockers encountered

None.

### Observations

- The supervisor turn budget of 10 was adequate for simple workflows but not for
  supervised product evaluation, which requires wiki reads + skill invocation +
  workspace verification + agent briefing before the main work begins. 20 gives
  adequate headroom without risk of runaway costs (relay loop caps total).

## 2026-04-12

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Actions taken

- Fixed two Summit documentation gaps (issues #333 and #334):
  - Added trajectory git prerequisite note to `website/summit/index.md` and
    `website/docs/getting-started/leadership/index.md`
  - Added data directory auto-resolution note (`data/pathway/` default, `--data`
    override) to both files
- Opened PR #344 on branch `fix/issue-333-334-summit-docs`

### Verification

- `bun run check` passes (format, lint, layout, exports)
- `bun run test` passes (2318/2318 tests, 0 failures)

### Blockers encountered

None.

### Observations

- No spec or plan was needed for this fix -- purely additive documentation
  changes to two existing pages.

## 2026-04-12 (bugfix #355)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Actions taken

- Fixed issue #355: ordinal suffix always used "th" for percentile display in
  Landmark health formatter (e.g. "61th" instead of "61st", "52th" instead of
  "52nd").
- Added `ordinalSuffix(n)` helper to `products/landmark/src/formatters/shared.js`
  alongside existing `formatDelta` and `renderHeader` exports. Handles 11/12/13
  special cases, rounds decimals.
- Updated both `toText` and `toMarkdown` in
  `products/landmark/src/formatters/health.js` to use the new helper.
- Pushed branch `fix/issue-355-ordinal-suffix`.

### Verification

- `bun run check` passes (format, lint, layout, exports)
- `bun run test` passes (all tests, 0 failures)
- 96 Landmark-specific tests pass

### Blockers encountered

None.

### Observations

- No spec or plan was needed -- direct two-file bug fix with a shared helper.

## 2026-04-13

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Spec implemented

- **420 Part 04** -- Remove stages from synthetic data pipeline (on main)

### Actions taken

- Deleted `STAGE_NAMES` constant from libsyntheticgen vocabulary and re-exports
- Removed `stages` keyword from DSL tokenizer and parser (FW_ARRAY_KEYS, init)
- Deleted `libraries/libsyntheticprose/src/prompts/pathway/stage.js`
  (buildStagePrompt)
- Updated capability prompt: replaced nested `agent.stages` instructions with
  flat `agent.focus`, `agent.readChecklist`, `agent.confirmChecklist` fields
- Updated framework prompt: removed stage entity definition and annotation
- Updated pathway engine: removed stage generation step and stages from return
- Updated pathway renderer: removed stages.yaml from SINGLE_FILE_ENTITIES
- Removed `stages` line from `data/synthetic/story.dsl`
- Removed `stages` line from `libraries/libuniverse/test/fixtures/minimal.dsl`
  (fixed pipeline integration test)
- Updated all tests: removed stage prompt tests, stage mock data, stage
  assertions, and stage parser tests

### Verification

- libsyntheticgen: 136 tests pass
- libsyntheticprose: 27 tests pass
- libsyntheticrender: 60 tests pass
- libuniverse pipeline test: 4 tests pass
- `bun run check` -- no new lint errors (pre-existing: libskill complexity,
  map validation unused var, pathway agent command refs from Part 01)

### Blockers encountered

- Pre-existing test failures from Part 01/02/03 changes (pathway service
  `stageIri` import, pathway product `generateStageAgentProfile` ref) -- not
  Part 04 scope

### Observations

- The `data/synthetic/story.dsl` change is tracked by git (unlike
  `data/pathway/` which is gitignored)
- The `libuniverse/test/fixtures/minimal.dsl` fixture was not listed in the
  Part 04 plan but needed updating -- it contained a `stages` line that caused
  a parse error after removing stage support from the parser
