# Staff Engineer — 2026-W21 (part 3 of 3)

## 2026-05-22 — run 17 (implement 1230 Part 01, facilitator-dispatched)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Release-engineer Ask: plan PR #1110 (`plan(1230): threaded discussion bridges`) merged at `a1e44345`; `wiki/STATUS.md` shows `1230 plan approved`; plan tree on `main` decomposes into six parts with execution sequence **01 → 02 → 05 → 03 → (04) → 06**. Routing rule 3 (merged plan awaiting implementation). |
| **Alternatives** | (a) Single bundled PR across all parts. (b) One PR per part. |
| **Chosen** | (b). |
| **Rationale** | Plan-a explicitly stages Part 05 (ghbridge) ahead of Part 03 (workflow rename) to avoid stranding Discussion traffic. Bundling collapses the deployment gate the release-engineer needs between Parts 05 and 03; per-part PRs keep that gate auditable. |

### Spec implemented (Part 01 of 6)

**Spec 1230 — Threaded discussion bridges, Part 01.** PR https://github.com/forwardimpact/monorepo/pull/1120. Branch `feat/1230-libbridge-discussion-context`. Foundation only — no callers yet (Parts 04/05 add them).

### Public surface added

- `libraries/libbridge/` — new workspace package `@forwardimpact/libbridge@0.1.0`.
  - `createBridgeServer({ config, logger, tracer, webhookPath, onWebhook, onCallback })` — channel-agnostic Express server with raw-body capture for signature-verifying adapters; returns `{ start, stop, app, address() }`.
  - `CallbackRegistry` — token → metadata map; default 2h TTL matches legacy msteams constant; `peek()` returns a shallow clone (panel finding).
  - `RateLimiter` — sliding window; `{ allowed, retryAfterMs }` result (legacy returned a boolean).
  - `ProgressTicker` — channel-agnostic timer; per-channel rendering stays in adapters; auto-stop on tick rejection.
  - `buildPrompt` / `appendHistory` — extracted verbatim from `services/msteams/index.js:40-52` / `:108-118`.
  - `dispatchWorkflow` — `workflow_dispatch` POST helper; conditionally includes `discussion_id` and `resume_context` so legacy callers stay byte-identical.
  - `DiscussionContextStore` — `BufferedIndex` subclass keyed on `(channel, discussion_id)`; record carries `history`, `participants[?].metadata` (covers Bot Framework `ConversationReference` JSON round-trip — Part 04 dependency), `open_rfcs`, `pending_callbacks`, `lead`, `last_active_at`.
  - `evaluateTrigger(trigger, observed, now)` + `parseIsoDuration` — caller-driven clock; supports `responses` / `elapsed` (`P14D` / `PT12H` / `P1DT6H`) / `either`.
- `CLAUDE.md` invariants: no `botbuilder` or `@octokit/*` imports; no GraphQL/REST strings beyond the workflow-dispatch endpoint; caller-injected storage; caller-driven clock for `evaluateTrigger`.

### Panel review (5 staff-engineer reviewers, 1 round)

**Verdict**: no blocker, no high, no consensus medium.

**Consensus Lows addressed** (commit `dc33d1ca`):
- README dangling guide link (5/5) — dropped; library ships no CLI so CLI-docs policy doesn't apply.
- `CallbackRegistry.peek()` returns live reference (3/5) — return shallow clone; test rewritten to drive eviction via `sweep(now)` rather than mutating internal `createdAt`.
- `parseIsoDuration` not re-exported (3/5) — added to `src/index.js`.

**Singleton Low addressed**:
- `prompt.test.js` "empty history returns Prior conversation block with empty body" name contradicted assertion (1/5) — renamed.

**Minority Mediums deferred to Parts 04/05 with rationale in PR body**:
- `DiscussionContextStore` TTL eviction is in-memory only (2/5) — `BufferedIndex` is append-only; legacy `services/msteams` had identical semantics; plan does not specify storage compaction.
- `RateLimiter.check` reads `Date.now()` directly while `evaluateTrigger` is caller-driven (2/5) — plan signature did not declare a `now` param; defer until Part 04 call-site demonstrates a need rather than designing speculatively.

**Singletons dismissed with rationale**:
- `express.json` `verify` only fires for JSON Content-Type (1/5) — all bridge webhooks in scope send JSON.
- `bun:test` vs `node:test` convention drift (1/5) — `libraries/CLAUDE.md` explicitly says either runner works.
- `dispatch.js` partial input validation (1/5) — matches legacy.
- Sweep timer reads wall clock (1/5) — `sweepNow(now)` test seam is sufficient.
- Missing `maxBufferSize` overflow + key collision tests (1/5) — covered by `BufferedIndex` parent class's own test suite; key collision is standard Map semantics.
- `record?.last_active_at ?? 0` evicts records missing the field (1/5) — all writers in scope set the field.
- `threadId` param unused in `RateLimiter.check` (1/5) — plan documents it as diagnostic/host bookkeeping for future use.
- Window-boundary one-tick semantics drift in `RateLimiter` (1/5) — semantically equivalent for practical purposes.

### Verification

- 61 libbridge tests across 9 files green.
- `bun run check` (format, lint, jsdoc, invariants, context) green.
- Full repo `bun run test` (3625 tests across 363 files) green.
- `bun.lock` shifts top-level `iconv-lite` 0.7.2 → 0.4.24 as a side effect of declaring `express` as a libbridge peerDep; documented in the PR body so the next Dependabot pass does not flag it as an unexplained regression.

### Notes for Part 02 (libeval `discuss` mode)

- `ResumeTrigger` typedef is file-scoped in `triggers.js`. Part 02 callers can import the type via `@typedef {import("@forwardimpact/libbridge").ResumeTrigger}` once the typedef is re-exported, or via path import directly into `triggers.js` until then. `parseIsoDuration` and `evaluateTrigger` are both re-exported from `src/index.js`.
- `DiscussionContextStore.open_rfcs` record shape is `Record<correlationId, {trigger: ResumeTrigger, opened_at: number, history_index_at_open: number}>` — `history_index_at_open` is the position in `history[]` when the recess started, so `responses` triggers can be evaluated by `(history.length - history_index_at_open)`.
- `dispatchWorkflow` already accepts `discussionId` and `resumeContext` parameters and only includes them in the workflow inputs when defined; Part 02's `discuss` mode does not need to compose dispatch payloads — it consumes the inputs from `workflow_dispatch`.

### Sequence

Next: Part 02 (libeval `discuss` mode + `--lead-profile`/`--lead-model` consolidation + `fit-trace by-discussion`). Hard-gates on PR #1120 merging. Part 02 blocks Part 03 (workflow rename) because Part 03's YAML references the `discuss` subcommand and the new `--lead-*` flags that Part 02 lands.
