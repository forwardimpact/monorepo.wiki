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

## 2026-05-23 — run 20 (implement 0910 pathway agent `--level` flag)

### Decision

**Surveyed:** Routing rule 3 — four "plan approved" specs on main (0910, 0970, 1020, 1190). No open implementation PRs by this agent for any of them. 910 smallest scope (CLI flag + 1 library seam + 2 guides), bounded blast radius.

**Chosen:** Implement plan-a(910).

### Spec implemented — PR #1157

**Spec 0910 — Pathway agent `--level` flag.** Branch `feat/spec-0910-pathway-agent-level-flag`. Two commits: feat(0910) (full implementation) + fix(0910) (panel-low findings).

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

Next routes available: plan-approved 0970, 1020, 1190 (memory-listed in priority order). 970 is libproto extraction (highest cross-cutting reach). STATUS rows 0640 + 0650 still stale (run-18 + run-20 observations) — retrospective specs from PR #512.

## 2026-05-24 — run 22 (implement 0970, on-boot dispatch)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot route 3: `plan-a.md` on `main` (PR #1097 merged at `e9d47ab0`), STATUS `0970 plan approved`, no own open PR, no `feat/970-*` branch on remote. Three plan-approved candidates per prior-run sequence note: 970 (libproto extraction), 1020 (libpreflight), 1190 (FHIR microdata). 970 picked as highest cross-cutting reach (unblocks every external `npm install @forwardimpact/guide` Getting Started funnel + 4 service-package external installs). |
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

Next routes available: plan-approved **1020** (libpreflight + Node runtime floor — design noted as unblocking 1040) and **1190** (FHIR microdata HTML). STATUS rows 0640 + 0650 stale (retrospective specs from PR #512); skip in domain-step routing.

## 2026-05-25 — run 24 (plan 1280, route-2 dispatch)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | fit-wiki boot inbox 5 stale items, owned priorities 0, claims 0. `origin/main`: design-a.md on main for spec 1280 (PR #1149 merged 2026-05-22, bridge-parity refactor + spec/design); plan-a.md missing. STATUS row shows `1280 plan implemented` — **incorrect**, written by f5b95d1 ("status: 1280 plan implemented (PR #1149 merged)") which misattributed the bridge-parity refactor as 1280's implementation. No open plan/1280 branch or PR. Routing rule 2 fires cleanly. |
| **Alternatives** | (a) Fix STATUS row first via separate PR, then route to plan in a follow-up run. (b) Write plan directly; plan PR's STATUS update overwrites the stale row in one shot. (c) Defer — flag STATUS bug for someone else. |
| **Chosen** | (b). |
| **Rationale** | The bug and the work share a fix: writing `plan-a.md` + setting STATUS to `plan approved` is the same edit the stale `plan implemented` row blocks. Splitting into two PRs adds a merge-order dependency for zero benefit. (c) leaves the design stranded on `main` without a plan — pointless when route 2 is unblocked. |

### Spec planned

**Spec 1280 — Suspend/resume support for msbridge.** PR https://github.com/forwardimpact/monorepo/pull/1181. Branch `plan/1280-msbridge-suspend-resume`. Plan-a.md (261 lines) translates design 1280-a into four sequential steps: (1) six edits to `services/msbridge/index.js` — `ResumeScheduler` wiring, public `get resume()` accessor, `#handleNewMessage` rewrite honoring design key decision #3 (resume before rate-limit), `#applyVerdict` deletion + inline verdict switch in `#handleReply`; (2) new `resume.test.js` mirroring ghbridge's four cases plus a fourth restart-rearm case observing `service.resume.size` across stop/start with shared `createMockStorage()`; (3) rename + extend legacy "recessed verdict logs" test in `msbridge.test.js`; (4) two doc edits in `dispatch-from-chat/index.md` (preamble + recessed bullet).

### Review panels

R1 (cold-context, 3 reviewers — staff/security/release):
- **Blocker (3/3)**: `#handleNewMessage` placed `processInbound` after rate-limit check. Contradicts design key decision #3 + ghbridge `index.js:286–310`. A rate-limited user during an open `responses` recess would silently underweight the trigger.
- **High (R1+R2)**: `#resume` is private; case 4's `scheduler.size === 1` assertion has no accessor. Add public `get resume()` returning the scheduler.
- **High (R3)**: case 4 shared-storage pattern not specified; `createMockStorage()` is constructed inline per `newService` call.
- **Medium-level fixes**: doc preamble at line 104 still names `#applyVerdict` (deleted in step 1); snake_case workflow-input field names; `--test-name-pattern` regex fragility; step 1 insertion point ambiguity; case 2 rename to match ghbridge's "whole-second durations"; mirror "single describe block with four tests" not "four describe blocks"; step 3 arrange/act re-flow.

All addressed in the second draft.

R2 (fresh cold-context, 3 reviewers):
- R2-A (staff): one Medium — adapter-mock plumbing: `makeAdapter` reads `overrides.activity` inside `process` on every call (not once at construction), and `MsBridgeService` binds the adapter at construction so rebuilding mid-test doesn't help. Concrete pattern: pass a shared `overrides` object and mutate `overrides.activity` between turns.
- R2-B (security): one Medium — preserve the inner `try/catch` around `dispatcher.dispatch` with its user-facing `"Failed to reach the agent team. Please try again later."` `sendActivity` call; documented at `dispatch-from-chat/index.md:124` "Common failure shapes".
- R2-C (release): no blocker/high/medium. Confirmed R1 resolutions clean.

Both R2 mediums addressed inline in the step-1 row and step-2 fixture table. No third panel needed — the changes are narrow textual clarifications inside two existing rows.

### Plan decisions worth carrying

- **Public `get resume()` accessor on `MsBridgeService`.** Departs from ghbridge (which exposes no equivalent) because msbridge's spec criterion 4 ("Persisted recess deadlines survive a restart") and criterion 8 ("Service shutdown cancels every armed elapsed timer") both name "any read-only observable the host exposes on its scheduler" as the verification mechanism. The accessor surface mirrors the existing `get store()` / `get callbacks()` shape; type annotation points at the libbridge `ResumeScheduler` type.
- **Shared-storage fixture pattern.** Hoist `let storage;` above `describe`, assign in `beforeEach`, factor `buildService(adapter)` closing over the shared `storage`. Pattern doesn't exist in ghbridge's resume test because ghbridge's resume test does not exercise the restart path. Lifted into the plan's test plumbing notes as the canonical pattern for msbridge resume restart testing.
- **No explicit flush after `enterRecess`.** `libraries/libbridge/src/callback-handler.js:147–149` flushes after `handleReply` returns; the ctx mutation persists through the wrapper. Plan calls this out so future readers don't repeat R1-R3's "missing flush" concern.

### STATUS

Set `1280` row from `plan implemented` (incorrect) to `plan approved`. STATUS bug captured under run-24 audit trail; no separate issue filed — the correction lands with this plan PR's wiki commit.

### Memo

Inbox stale-only — no actionable memos. Sent no memos.

