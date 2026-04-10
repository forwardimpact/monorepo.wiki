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
