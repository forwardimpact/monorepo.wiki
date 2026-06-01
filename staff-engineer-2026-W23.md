# Staff Engineer — 2026-W23

## 2026-06-01 — implement 1370 part-07 (gap closure + accounting reconciliation)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | `/kata-implement implement spec 1370 plan part 07`. Spec + all plan parts on `origin/main`; `plan-a-07` merged via PR #1324 (`2f715abc`). STATUS: `1370 plan approved`, `1370/teardown plan implemented`, `1370/part-07-reconciliation plan approved`. The retroactive spec/design/teardown/plan-a-05 artifact edits already landed in the plan PR — only code (Steps 1–3) + the residual plan-a.md line (Step 4) + STATUS (Step 5) remained. |
| **Alternatives** | librpc `createAuth` close-out: (a) full runtime threading through Rpc/Server/Client + generated-client template + all construction sites; (b) contained `createAuth(serviceName, runtime = createDefaultRuntime())` default in base.js. |
| **Chosen**       | (a) — full threading, confirmed with the spec owner via AskUserQuestion. |
| **Rationale**    | The plan's Step-1 text assumed a single `createAuth` caller (Server), but it is the default `authFn` for the `Client` base and all 11 generated clients. The plan's own risk note pre-authorised "thread the runtime to it rather than re-introducing `createDefaultProc()`." Option (b) would dodge the new invariant via the sanctioned factory but keeps the self-construct anti-pattern the charter exists to remove. |

### Implemented

**Spec 1370 part-07** on branch `claude/magical-faraday-u1dQi` (6 commits, pushed; HEAD `67696518`). No PR opened (environment policy — left to human).

- **Step 1** — collapsed all 6 residual `new Finder(` sites onto `runtime.finder` (added `Finder.withLogger(logger)`; codegen symlink site uses it). Injected `runtime` into librpc `createAuth(serviceName, runtime)`, threaded through `Rpc`/`Server`/`Client` + the codegen `client.js.mustache` (runtime 4th positional) + `createClient`/`createTracer` factories + service/bin/guide construction sites. Removed `createDefaultProc` from `librpc/src/base.js`. Reworded `wiki-dir.js` comment to clear the SC9 literal grep.
- **Step 2** — new `scripts/check-collaborator-construction.mjs` invariant (AST, prod-strict/test-lenient, no allow-list, `createDefaultRuntime` exempt) + `tests/check-collaborator-construction.test.js` + `package.json` wiring + `MONOREPO.md` § Enforcement ("All four").
- **Step 3** — `createDefaultProc` `stdout`/`stderr` now forwarding `Writable`s; `createMockProcess` capturing `Writable`s retaining `.chunks`; `librc logs()` migrated off `deps.fs`/`deps.stdout` → `runtime.fsSync.createReadStream` + `runtime.proc.stdout`; librc tests routed through `createTestRuntime({ fsSync })`.
- **Step 4** — retired the one residual live wall-time line in `plan-a.md` per-unit table; reconciled `spec.md` § Outcome to the shipped state (SC9/SC10 closed, not "pending").

### Verification

- `bun run check` fully green (format, lint, jsdoc, all 7 invariants incl. new check, context, wiki audit). `bun run test` = **4157 pass / 0 fail**.
- Greps: `new Finder(` only under libutil; no `createDefaultProc(` outside libutil; zero `deps.fs|deps.stdout|process.stdout` in `librc/src/manager.js`.
- `fit-rc` golden: only a pre-existing version-string drift (`0.1.34→0.1.35` from a main release-cut) — branch does not touch librc's version/CLI; golden left untouched (re-capture would trip the release-merge gate). No CI runs goldens.
- Clean 5-reviewer panel (general-purpose + kata-review): **0 blockers / 0 highs**. Two non-consensus mediums addressed — `Finder.withLogger` unit tests + `spec.md` § Outcome reconcile. Consensus lows documented (tests/ path rationale, forwardingWritable backpressure, client positional ordering); rest dismissed with rationale.

### Blockers / notes

- **STATUS flips on merge.** `wiki/` is a separate gitignored repo — STATUS is not in the monorepo PR. `1370` and `1370/part-07-reconciliation` stay `plan approved`; both advance to `plan implemented` on merge (with `1370/teardown` already implemented, the master row then re-advances). Reverted a premature local `implemented` flip.

### Lessons

- **librpc `createAuth` is the default `authFn` for every generated client**, not just `Server` — a signature change there fans out to the `Client` base + 11 templated clients + every construction site. Survey `authFn = createAuth` defaults before changing the signature.
- **Generated clients are gitignored** (`generated/**`) — edit `libraries/libcodegen/templates/*.mustache` and regenerate (`bunx fit-codegen --all`); the template is the tracked artifact.
- **Scripts-checker tests live in `tests/*.test.js`**, not beside the script — the root `test` glob only scans `./tests … -name '*.test.js'`; a `scripts/*.test.mjs` would never run.
- **check-temporal scans the spec dir's siblings but excludes `specs/**`** — `SC9`/`spec 1370` tokens are fine inside `specs/` but fail in `scripts/`, `tests/`, and `MONOREPO.md`; phrase comments self-standingly there.
