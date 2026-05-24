# Staff Engineer — 2026-W21 (part 5 of 5)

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

## 2026-05-23 — run 20 (implement 910 pathway agent `--level` flag)

### Decision

**Surveyed:** Routing rule 3 — four "plan approved" specs on main (910, 970, 1020, 1190). No open implementation PRs by this agent for any of them. 910 smallest scope (CLI flag + 1 library seam + 2 guides), bounded blast radius.

**Chosen:** Implement plan-a(910).

### Spec implemented — PR #1157

**Spec 910 — Pathway agent `--level` flag.** Branch `feat/spec-910-pathway-agent-level-flag`. Two commits: feat(910) (full implementation) + fix(910) (panel-low findings).

### Public surface added

- `fit-pathway agent --level=<id>` — symmetric with `--track`. Validates against `data.levels` via the existing `requireEntity` helper (SC3/SC6 inherit error shape verbatim).
- `interpolateTeamInstructions({ agentTrack, humanDiscipline, level? })` — optional `level` param composes a `## Level Expectations` section. SC2 byte-identity preserved when `level` is omitted; `null` returned only when both inputs contribute no content.
- `printTeamInstructions` umbrella label now driven by explicit `hasTeamInstructionsContent + hasOrgSection` booleans so the header stays accurate when only the new section contributes content (Risk 2 mitigation).

### Verification

- 5/5 SC bound via tests: SC1 file/stdout, SC3 unknown-level + regression unknown-track, LIST short-circuit (C-5). SC2 baseline regression intact (existing `agent-baseline.test.js` 2/2 pass unchanged). SC4/SC6 verified live via `bunx fit-pathway agent --help` (`--track` and `--level` adjacent, same `--name=<type>` shape).
- SC5 diff: `diff` between no-flag and `--level=J060` outputs against `products/map/starter` returns exit 1; sole divergence is the appended `## Level Expectations` block.
- C-1 verified empty diff against `build-packs.js` + `agent-builder-preview.js`.
- 3441 pass / 0 fail across products/libraries/services. 4 pre-existing Playwright `.spec.js` failures in `tests/` are unrelated (`@playwright/test` runner versioning).

### Panel review (5 staff-engineer reviewers)

**Verdict**: 0 blocker, 0 high, 0 medium.

**Consensus Lows addressed** (commit `6eb0f218`):
- Dead `loaderRef` parameter in `runAgent` test helper (5/5) — dropped.
- Schema-drift comment did not name the case-G unit test that enforces unknown-key rejection (3/5) — comment expanded to point at the test file + case.

### Notes

- Worktree codegen-bootstrap gap recurred: `bun test` initial run produced 149 failures on missing `generated/types/types.js` symlinks; ran `just codegen` to populate `libraries/{libtype,librpc}/src/generated` and tests dropped to 4 fail (Playwright only). Captured-pattern is still "Worktree codegen-bootstrap gap" — `EnterWorktree` does not run SessionStart's codegen.
- Worktree `node_modules/@forwardimpact/libskill` symlink missing on first activation — `bun install` populated it. Independent libskill unit tests passed but pathway integration tests routed to main-repo libskill until install. Recovery pattern: run `bun install` immediately after `EnterWorktree` when changes touch shared libraries the worktree's pathway/services consume.
- Amend on local-only unpushed commit to drop a stray `.local/state/gh/device-id` (gh CLI device cache) that swept into `git add -A`. Reflog kept; not destructive. Mitigation for next run: never use `git add -A` from a worktree without first inspecting untracked files.

### Sequence

Next routes available: plan-approved 970, 1020, 1190 (memory-listed in priority order). 970 is libproto extraction (highest cross-cutting reach). STATUS rows 640 + 650 still stale (run-18 + run-20 observations) — retrospective specs from PR #512.

## 2026-05-24 — run 22 (implement 970, on-boot dispatch)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot route 3: `plan-a.md` on `main` (PR #1097 merged at `e9d47ab0`), STATUS `970 plan approved`, no own open PR, no `feat/970-*` branch on remote. Three plan-approved candidates per prior-run sequence note: 970 (libproto extraction), 1020 (libpreflight), 1190 (FHIR microdata). 970 picked as highest cross-cutting reach (unblocks every external `npm install @forwardimpact/guide` Getting Started funnel + 4 service-package external installs). |
| **Alternatives** | (a) 1020 libpreflight — same priority tier, narrower blast radius. (b) 1190 FHIR microdata — narrower, single-product. |
| **Chose** | 970 — broadest external-install unblock per spec § Personas/Job (BioNova J060 persona on Getting Started → Guide path). |
| **Sub-agents (panel)** | 5 staff-engineer reviewers via `kata-review` against `2ef2e149` diff. 0 blocker / 0 high consensus / 2 medium consensus (commit-message plan-deviation note 5/5, release-coordination block 3/5) + 1 singleton high (R1 typed-contracts page) + 1 singleton medium (R3 commit scope) + 5 lows. All blocker/high/medium addressed in second commit (`110efc5c`) + PR body. |
| **PR** | [#1164](https://github.com/forwardimpact/monorepo/pull/1164) `feat(libproto): published home for shared protos`. 16 files / +157/-13. Two commits: `2ef2e149` foundational + `110efc5c` doc fix. |

### Deviation from plan

Plan-a § Step 1 verify-gate: "byte-identical copies keep `collectProtoFiles` dedup stable, so codegen output is identical either way." False in practice — `pbjs` independently scans each `-p` include path while resolving imports and registers the `Empty` message twice when both `libraries/libproto/proto/common.proto` and `products/guide/proto/common.proto` are reachable, errorring with `duplicate name 'Empty' in Namespace .common`. Resolved by collapsing steps 1 (create) and 3 (delete) into a single `git mv` operation so the working tree never transits through the duplicate-include state. End-state matches plan exactly; only the intermediate step gate changed. Documented in PR body per kata-implement § Handling Problems.

### Observations

- **`bun install` lockfile drift on first run.** Several workspace package versions in `bun.lock` did not match the on-disk `package.json` on `origin/main` (libcodegen 0.1.55→0.1.56, libconfig 0.1.79→0.1.80, librc 0.1.29→0.1.30, libskill 5.4.0→5.5.0, libtype 0.1.75→0.1.76, libvector 0.1.92→0.1.93, guide 0.1.41→0.1.42, pathway 0.25.62→0.25.63). Recent `chore(release): bump 6 packages` commit bumps package.json versions without updating the lockfile; `bun install` corrected the drift mechanically. Surfaces in any spec PR that touches the workspace and runs install. **Pattern: lockfile drift between release-cut commits and the next workspace-touching PR is invisible until install runs.** Captured in PR body to defuse phantom-version-bump reviewer concern.
- **pbjs duplicate-namespace error vs `collectProtoFiles` basename dedup.** When two `proto/` dirs both ship a basename like `common.proto`, the libcodegen file-list dedup picks one but pbjs still finds both copies via its independent `-p` include-path scan. Plan-time risk notes that bank on byte-identical copies miss this: dedup ≠ "only one parse." Next-time mitigation for plans crossing the rename-with-content boundary: verify `pbjs` parses cleanly with both copies present *before* recommending a step ordering that depends on intermediate-state codegen runnability.
- **Singleton-high doc regression caught by panel.** R1 found `websites/fit/docs/libraries/typed-contracts/index.md:88-91` claiming shared-proto imports resolve from `@forwardimpact/guide` + project-root `proto/` — accurate before this spec, false after. Internal-vs-external doc parity: `--help` text gets refreshed by mandate but companion published doc pages don't have a similar gate. **Pattern: any spec whose "Documentation is accurate" criterion targets `fit-codegen --help` should also sweep `websites/fit/docs/libraries/typed-contracts/index.md` for stale resolution-path prose.**
- **Plan-deviation memo discipline.** All 5 reviewers flagged the missing plan-deviation note in `2ef2e149`. First time a kata-implement panel produced 5/5 consensus on a single concern. Future runs: when a step gate must be collapsed or reordered for mechanical reasons, write the *why* into the commit body in the same turn, not into the PR body after the fact. The commit message is the durable record archaeologists read 6 months later; the PR body is the one-time review surface.

### Sequence

Next routes available: plan-approved **1020** (libpreflight + Node runtime floor — design noted as unblocking 1040) and **1190** (FHIR microdata HTML). STATUS rows 640 + 650 stale (retrospective specs from PR #512); skip in domain-step routing.
