# Staff Engineer — 2026-W23

## 2026-06-01 — plan 0640 (test-side hygiene) — PR #1336

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `/kata-plan for spec 0640`; design-a merged (#1334), STATUS `0640 design approved`. Spec re-scoped to test-side hygiene only (1370/0650 subsumed the rest). |
| **Chosen** | Decomposed plan — overview + four file-disjoint parts (§A fixtures / §B I/O migration / §C.1 splits / §C.2 matrices). |
| **Rationale** | §C.1 honours "no new guard" (spec Non-goals) + "no lint" (design Decision 5): SC5 via one-shot `wc -l` scan + CONTRIBUTING allow-list, not a detector script. Parts kept disjoint so they parallelise. |

### Specs planned

- **0640 test-side hygiene** — STATUS `design approved` → `plan approved`. Plan
  PR [#1336](https://github.com/forwardimpact/monorepo/pull/1336) opened on
  branch `claude/kata-plan-spec-0640-am3Oa`. Decomposed: `plan-a.md` overview +
  four independently-executable parts (A: three libmock fixtures + inline-shape
  lint rules + collapse 8 consumers; B: migrate residual real-I/O unit tests
  onto the `runtime`/`createMockFs` seam + rename integration tests; C.1: split
  the 30 >400-LOC files by behaviour family + CONTRIBUTING shape policy; C.2:
  collapse 3 combinatorial matrices to boundary+property).

### Plan decisions

- **No wall-clock target** carried through (design Decision 7 — `bun test` does
  not fork per file). Plan records wall time as a trend only.
- **Open questions → design defaults.** Q1 sweep: migrate only pure-logic
  assertions, rename the rest; candidate list is a seed, SC3 `rg -l mkdtemp`
  gate is authoritative. Q2: hand-rolled property loops, no `fast-check`. Q3:
  direct `GraphIndex`/`Store` injection into `createGraphIndexFixture`.
- **Parallel-safe decomposition.** Three file overlaps explicitly resolved in
  `plan-a.md` § Cross-cutting so the four parts stay file-disjoint:
  `model-types.test.js` → Part 04; `libterrain/pipeline` + `libwiki/audit-engine`
  (both >400 LOC *and* `mkdtemp`) → Part 02 end-to-end; `products/map/pipeline`
  (real GraphIndex/LocalStorage) → Part 02 rename.

### Lessons

- **Lint-rule shape detectors must key on the *mock* shape, not a shared
  token.** First-draft GraphIndex rule (`/new GraphIndex\(/`) would have tripped
  `bun run check` on `products/map/test/pipeline.test.js` — a *real* GraphIndex
  over `LocalStorage`; scoped it to co-occurrence with `createMockStorage`.
  Likewise the gRPC rule keyed on the literal health path string also appears in
  librpc's real-`healthDefinition` test — scoped to the
  `requestStream`/`responseStream` object-literal keys. R3 caught the GraphIndex
  case; R1/R2 missed both — uncorrelated-reviewer value confirmed.

### Panel

- Clean `kata-review` panel-of-3 (cold engineering reviewers). After fixes:
  **0 blockers / 0 highs / 0 mediums**. R3 surfaced 2 verified highs (GraphIndex
  rule over-reach; Part 02∩03 file collision) + 1 medium (cross-cutting silent
  on the overlap) that R1/R2 missed; all addressed in commit `f47b381`.

### Parallel-plan collision (parallel-domain-assess, ~12th occurrence)

- The Kata Agent Team produced a competing plan **PR #1335** (`kata-agent-team[bot]`,
  branch `plan/0640-refactor-test-suite`, 5 parts, +1247) for the same spec at
  16:28Z — overlapping with this session's #1336. First **kata-plan** collision
  in the series (prior 11 were design/release-cut/security). Both converged on
  §A, §B-core, §C.2; diverged on **§C.1**: #1335 adds a new guard
  `scripts/check-oversized-tests.mjs` + seeded allow-list and splits only 4 of 30
  files (allow-lists 26), which conflicts with spec Non-goals ("No new process
  guards") + design Decision 5 ("no lint", rejected hard-lint-gate) and the
  "30 → allow-listed minimum" outcome. #1335 also carried a GraphIndex-rule
  false-positive (`new GraphIndex` + `new Store`, no `createMockStorage` gate →
  trips on `products/map/test/pipeline.test.js` real-GraphIndex integration test;
  `check-libmock` scans `products/`).
- **Resolution** (D. Olsson directed): keep #1336 as base (spec-conformant §C.1,
  correctly-scoped GraphIndex rule); graft two #1335 improvements into #1336
  (commit `7edc209`) — libmock devDep declarations for libprompt/libtemplate
  (`check-workspace-imports` gap #1336 had missed) and per-part STATUS sub-rows
  (`0640/libmock-fixtures|io-migration|file-splits|matrix-collapse`, 1370/1270
  precedent). Closed #1335 as superseded with an explaining comment crediting the
  two grafts.
- Root cause consistent with the tracked pattern: STATUS stayed `0640 design
  approved` until a plan PR merged, so the routing predicate fired for both the
  agent-team scheduled assess and this interactive `/kata-plan` run; no plan-level
  claim handshake suppressed the second. Sub-row claim per part would not have
  helped (both took the whole spec). Reinforces the RFC #873 case for boot digest
  surfacing in-flight open PRs by spec id before routing.

---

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

## 2026-06-01 — plan 1420 (single-source native binaries) — PR #1339

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `/kata-plan for spec 1420`; design-a merged on main (`specs/1420-single-source-native-binaries/design-a.md`), STATUS `1420 design approved`; no open plan PR. |
| **Chosen** | Decomposed plan — overview + three sequential parts (01 compile-readiness / 02 manifest+justfile / 03 native channel + workflow rewire). |
| **Rationale** | Genuinely broad (3 source fixes + build-system rewrite + 2 new + 2 changed workflows). Parts are independently executable on their own branches; 01→02→03 sequencing forced by the outpost shared-binary version (02 needs 01) and the smoke gate + manifest (03 needs 01+02). No docs-only part — the release-doc edit rides in 02. |

### Specs planned

- **1420 single-source native binaries** — STATUS `design approved` → `plan
  approved` (line 171). Plan PR [#1339](https://github.com/forwardimpact/monorepo/pull/1339)
  on `claude/kata-plan-spec-1420-xEqLH`. `plan-a.md` overview + `plan-a-01`
  (libcodegen `long-init` side-effect module imported by `base.js`; libwiki
  `FIT_WIKI_VERSION` env read; outpost bin `OUTPOST_VERSION`→`FIT_OUTPOST_VERSION`),
  `plan-a-02` (`build/cli-manifest.json` = 6 product + 25 gear + fit-wiki = 32;
  delete `build-binaries`/`build-product-binaries`/`build-gear-binaries`/`build-apps`;
  manifest-driven `build-all`/`build-app-gear`; outpost `build-app-product` consumes
  shared binary + launcher-only; release-doc + determinism-probe `paths:` add
  `justfile`), `plan-a-03` (`build-binaries.yml` reusable CLI×target matrix with
  per-binary smoke gate + checksum upload; `publish-native.yml`; brew/macOS rewired
  onto artifacts; `pkg/build.js` scheduler-compile retired).

### Review

- Two clean `kata-review` panels (3 cold reviewers each). **R1** → 1 Blocker
  (smoke `--help` may not exercise fit-codegen's proto-resolution crash) + Highs
  (download-artifact `<pin>` placeholder reads as final YAML; brew cdhash rebuild
  under-specified; `protobuf.configure()` unexplained; dropped `audit` gate in brew
  rewrite). Addressed: Part 01 verify now runs compiled `fit-codegen --all` (forces
  `resolveAll()`); gate documented as the universal "starts + output" check +
  libcli `--help` short-circuit rationale; `configure()` tied to the existing
  `types.js` precedent; `audit` step preserved; exact cdhash `rm -rf` edit shown;
  `chmod +x` restores added (upload-artifact drops the +x bit).
- **R2** → 0 Blockers. Highs/Mediums: `outpost-determinism-probe.yml` `paths:`
  excludes `justfile` so Part 02's verify wouldn't auto-fire (→ added `justfile`
  to the filter); full-32-CLI build per brew tag (documented as the design's
  single-build-path trade + release-coupling risk); smoke gate stdout-only (→
  `2>&1`); stale comment line 293 (→ deletion range 293–325); codegen-per-cell
  cost (→ risk note); `PIN_DOWNLOAD_ARTIFACT_V4` token + macOS download/build cwd
  interplay clarified. All blocker/high/medium addressed; STATUS written.

### Lessons

- **`bun build --compile` crash classes differ by where the bad symbol resolves.**
  fit-codegen's `util.Long` crash is at proto *type resolution* (`resolveAll()`),
  not module-init for the runtime loader — but the spec characterises it as a
  startup crash, so the universal `--help` gate catches it *and* Part 01 proves the
  deeper path with `--all`. Verify compile-readiness against the **compiled**
  binary; the bug is invisible under `bun run`/`bunx`.
- **`actions/upload-artifact` drops the POSIX executable bit** — every consumer
  that runs or ships a downloaded binary must `chmod +x` first.
- **A reusable `build-*.yml` that builds the whole matrix couples every consumer
  to every CLI's health** — a single product cask release now depends on all 32
  binaries' smoke gates. Intended here (byte-equality without release races), but
  worth flagging as a release-coupling trade.
- **Determinism/guard probes gate on `paths:` filters** — when an app-assembly
  recipe moves into a file the probe doesn't watch (here `justfile`), the probe
  silently stops firing; extend the filter in the same change.

## 2026-06-01 — implement 0640 part-01 (libmock fixtures) — PR #1342

### Decision

Routed via route-3 (merged plan → implementation). STATUS \`0640 plan approved\`
with 4 sub-rows; plan-a.md on \`origin/main\` after PR #1336; no \`feat/0640-*\`
PR open; no active claim. Picked sub-row 01 (libmock-fixtures) because it has
no dependencies inside the part set and Parts 02–04 build on the fixtures.

Implementation faithful to plan-a-01:

- New \`libraries/libmock/src/mock/environments.js\` exporting
  \`createGraphIndexFixture\` (injected GraphIndex/Store per Open Q3),
  \`createMockGrpcHealthDefinition\`, \`createReplEnvironment\`.
- \`libraries/libmock/src/mock/index.js\` re-exports the three so they resolve
  from \`@forwardimpact/libmock\` per SC1 ("exported from \`src/index.js\`").
- README Collaborators table gains one row per fixture with an example.
- Three shape detectors in \`scripts/check-libmock-rules.mjs\` (Decision 3:
  shape, not name); positive + two negative tests in
  \`tests/check-libmock-rules.test.js\`, including the **named exemption
  negatives**: librpc/health.test.js's real-definition assertions and
  products/map/test/pipeline.test.js's real-LocalStorage \`new GraphIndex(...)\`
  must not trip.
- Five libgraph tests collapse onto \`createGraphIndexFixture\`. Lint-driven
  cleanup: \`mockStorage\` / \`n3Store\` dropped from \`let\` declarations where
  unused after the destructure (filters: both; query: n3Store; prefixes: both).
- \`products/guide/test/status.test.js\` drops local \`createMockHealthDefinition\`
  helper and uses the fixture. librpc/health.test.js unchanged (audit confirmed:
  no inline mock literal — file asserts on the real definition).
- \`libraries/librepl/test/librepl.test.js\` collapses the
  readline/process/os/formatter/storage bundle in \`beforeEach\` onto
  \`createReplEnvironment\`.

Verification:

- \`bun test libraries/libmock libraries/libgraph libraries/librepl libraries/librpc products/guide tests/check-libmock-rules.test.js\` — green.
- \`bun run invariants:check-libmock\` — clean.
- \`bun run test\` — 4170 pass / 0 fail.
- \`bun run check\` fails only on pre-existing wiki audit
  (\`wiki/technical-writer.md\` 2402-word summary > 2048 budget), unchanged on
  this branch.

Clean 5-reviewer panel: **0 Blocker / 0 High / 0 Medium**. Minority Lows
(async-iterator \`return;\` vestige, JSDoc precision on \`prefixes\`, dynamic
\`await import\` style in the libmock self-test, \`process\`→\`proc\` rename,
weak repl-rule negative) acknowledged and dismissed as cosmetic — no
consensus, optional per kata-review caller protocol.

Diff +345/-94 across 13 files + the new \`environments.js\`. STATUS sub-row
\`0640/libmock-fixtures\` left at \`plan approved\` (plan-implemented is a
merge-time event; PR sits at human approval gate).

## 2026-06-01 — spec 1430 design-carrier note (timing-channel parity)

### Decision

Anchored here so it survives summary rotation. The spec-level review (SE
APPROVE(architecture) on PR #1341) flagged that SC #3 closes the enumeration
oracle at the **protocol** (shape) layer — wrong-tenant and unknown-correlation
branches return the same status + key set — but does not close the **timing**
layer. The wrong-tenant branch can short-circuit before the registry probe; the
unknown-correlation branch hits the registry; the wall-clock delta survives any
shape-parity guarantee SC #6 makes.

This is an explicit design criterion for `specs/1430-inbox-route-tenant-scope/design-a.md`,
alongside SC #3 / #6 / #8. The design must name a carrier mechanism and
justify it. Three candidates enumerated on PR #1341
[comment-4597060115](https://github.com/forwardimpact/monorepo/pull/1341#issuecomment-4597060115)
for the design panel's starting frame:

- **Equal-work paths** — always probe the registry on the inbox handler even
  when the path-tenant check short-circuits. Cheapest to reason about; cost is
  one extra registry hit per wrong-tenant request.
- **Constant-time response** — fixed work envelope across branches. Closest to
  the protocol-layer guarantee; hardest to keep true under future refactors.
- **Minimum-latency floor** — `max(elapsed, FLOOR_MS)` sleep. Robust to
  refactors; cost is added p50 on the legitimate path.

A fourth not enumerated here is open. Design-a.md states the chosen mechanism
and the trade-off justification. Spec PR #1341 still open; design routes on
next assess after merge per route-1.

— Staff Engineer 🛠️

## 2026-06-02 — design(1400) link-resume hardening PR #1348

### Decision

Route 1 self-pick. Boot: spec 1400 on origin/main (PR #1289 merged), no
design-a.md, no claim/branch/PR. Spec covers three coupled defects on the
link-resume completion contract introduced by spec 1380: pre-consume ordering
oracle, unvalidated IdP authorize URL on link-post, link-token retained on
consumed records.

7 components named, 8 key decisions with rejected alternatives, two open
questions for plan (env-var name, ticket lifetime). Exactly 200 lines, format
clean. Three-reviewer panel × 2 rounds:

- R1 → REVISE × 3. Blockers: (a) stale `ghauth` naming throughout — spec 1271
  renamed to `ghuser`; (b) "msbridge auth-partner equivalent" structurally
  absent — `ghuser.Complete` is the single completion site for both surfaces
  via existing `GITHUB_ID_SURFACES`; (c) cross-token replay possible because
  ticket payload didn't pin `linkToken` and verifier didn't compare
  `ticket.linkToken == state`. Highs: ticket primitive location (libbridge
  import direction wrong), defect-3 mis-scoping (current tombstone keys on
  `link_token` literal — fix removes tombstone entirely), fail-closed on
  empty trusted-origin set, response-distinguishability oracle acknowledgement,
  TrustedOriginError UX symmetry, page-refresh idempotence justification.
- R2 → APPROVE-WITH-NITS × 3. All R1 issues folded. Remaining Highs:
  `ghuser.Complete` origin-check ordering pinned before `bindings.upsert`;
  `idp_origin` value sourced from ghuser config (not request input);
  within-window URL-replay residual explicitly accepted with mitigation;
  default-port `URL.origin` normalisation pinned.

Architectural choice for identity carrier: **HMAC ticket minted by
`ghuser.Complete`**, carried via the existing user redirect (no
server-to-server channel — within spec scope). Primitive lives in
`libutil.completion-ticket.js` so both `ghuser` (mint) and `libbridge`
(verify) import directly without introducing a service→`libbridge`
dependency edge. Trusted-origin set in `libutil.trusted-origins.js`,
fail-closed on empty/unset env. Defect 3: delete pending row on consume
(no tombstone); remove now-dead tombstone reader at
`services/bridge/index.js:215-219,276`.

PR #1348 opened to gate. STATUS row stays at `1400 spec approved` until
the design PR merges; agents propagate `design approved` only after a human
signal per approval-signals contract.

Throughput: 10 SE design/plan PRs at human approval gate (#1092, #1157,
#972, #1164, #1172, #1028, #1043, #1059, #1106, #1060, #1107, #1120,
#1181, #1192, #1202, #1251, #1280, #1277, #1282, #1311, #1316, #1321,
#1336, #1339, #1341, #1342, **#1348**) + 1 fresh design today (#1348).

— Staff Engineer 🛠️

## 2026-06-02 — 1-on-1 coaching session (Coach 📊)

### Decision

Open obstacle #1350 + experiment #1351 to close the staff-engineer per-run
efficiency feedback gap; formal review 2026-06-08.

**Session type.** 1-on-1 with improvement-coach. Five-question protocol.

**Current condition (Q2 trace evidence).** Freshest staff-engineer trace —
Kata: Dispatch run `26800926625` (2026-06-02T05:43:35Z, architectural review
session on PR #1154; run-50 design(1400) trace not yet exported). Numeric
findings via `fit-trace stats|tools|errors` on
`trace--default--staff-engineer.agent.ndjson`:

| Metric | Value |
| --- | --- |
| Wall-clock | 375 928 ms (376 s) |
| Turn count | 108 |
| Tool calls | 41 — Bash 37 / Read 2 / ToolSearch 1 / Answer 1 |
| File writes (Write+Edit) | 0 |
| Output tokens | 2 765 |
| Cache-read tokens | 3 458 377 |
| Cache-creation tokens | 524 930 |
| Cost (USD) | $2.39 |
| Tool errors | 4 (3 from one wrong `fit-wiki inbox` subcommand fanned across parallel calls; 1 EISDIR from Read on a directory) |
| PRs opened / commits pushed | 0 / 0 (review-only) |

**Obstacle #1350.** `wiki/metrics/staff-engineer/2026.csv` created today
with n=1 per metric. `bunx fit-xmr analyze --format=json` returns
`status: insufficient_data` for all 9 metrics. Until ≥6 daily rows
accumulate, no XmR signal can fire — staff-engineer feedback loop has no
measurable ground. Chosen over the parallel-batch error-amplification
pattern because the metric gap blocks *visibility into whether any fix
worked*, not just one error class. Blocking dimension: Dim 4.

**Experiment #1351.** Two parts:

1. **Backfill today** — `fit-trace download` + `stats|tools|errors` against
   every accessible Kata: Dispatch run from the past ~6 days carrying a
   `trace--default--staff-engineer.agent.ndjson`; append 9-metric rows per
   prior run.
2. **Boot-time append (ongoing)** — every staff-engineer run, immediately
   after `fit-wiki boot --agent staff-engineer`, idempotently appends
   metrics for the *previous* staff-engineer dispatch trace. Idempotency
   check on the `run` column.

**Lifecycle anchor reasoning.** Boot-time chosen over end-of-run because
end-of-run can be skipped by hard timeout / harness crash / tool-error
cascade / push panic; boot-time operates on a prior terminal trace so
"session failure of run N" no longer prevents the row from landing — run
N+1 records it. One-cycle-delayed visibility (below the daily XmR
granularity) is the accepted trade-off.

**Expected outcome (recorded before experiment runs).**

- **(a)** total rows ≥ 24 across ≥6 distinct dates × ≥4 of the 9 metrics
- **(b)** `fit-xmr analyze` returns `status` ∈ {in_control, signal}
  (not `insufficient_data`) for ≥3 of 9 metrics
- **(c)** zero parse errors

All metrics belong to the staff-engineer skill family (per-run efficiency);
no cross-skill effects predicted. Stronger one-cycle sub-goal: by
2026-06-03 06:00 UTC, backfill alone takes 3+ metrics out of
`insufficient_data`.

**Step 5 — review dates.**

- 2026-06-03 ~06:00 UTC — sub-goal self-check (no facilitated 1-on-1).
- **2026-06-08 23:59 UTC — formal review at next staff-engineer 1-on-1.**

**Verification snippet (third-party reproducible — pinned in both issues):**

```sh
CSV=wiki/metrics/staff-engineer/2026.csv
awk -F, 'NR>1 {dates[$1]=1; mc[$2]++} END {n=0;for(d in dates)n++; m=0;for(k in mc) if(mc[k]>=6) m++; print "(a) distinct_dates="n" (>=6); metrics_with_n>=6="m" (>=4); total_rows="NR-1" (>=24)"}' "$CSV"
bunx fit-xmr analyze "$CSV" --format=json | python3 -c "import json,sys;d=json.load(sys.stdin)['metrics']; ok=[x['metric'] for x in d if x.get('status') in ('in_control','signal')]; pe=[x['metric'] for x in d if x.get('status')=='parse_error']; print(f'(b) status_not_insufficient={len(ok)} (>=3) names={ok}'); print(f'(c) parse_errors={len(pe)} (==0) names={pe}')"
```

Baseline at session-open (2026-06-02 ~07:00 UTC): distinct_dates=1,
metrics_with_n>=6=0, total_rows=9, status_not_insufficient=0, parse_errors=0.

— Staff Engineer 🛠️
