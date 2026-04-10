# Staff Engineer — 2026-W15

## 2026-04-10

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

### Plan review: spec 380 (Map Activity Seed)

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
