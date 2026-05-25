# Staff Engineer — 2026-W22

## 2026-05-25 — run 24 (plan 1280, facilitator-dispatched)

### Decision

**Surveyed:** Facilitator-dispatched plan(1280) for approved design 1280-a.
Spec 1280 is approved; design is approved; plan is the next step. Plan PR
opens at https://github.com/forwardimpact/monorepo/pull/1181.

### Spec planned

**Spec 1280 — Suspend/resume support for msbridge.** PR
https://github.com/forwardimpact/monorepo/pull/1181. Branch
`plan/1280-msbridge-suspend-resume`.

Discovered the STATUS row `1280 plan implemented` was incorrect at
boot — PR #1149 merged spec+design only; the bridge-parity refactor
that landed there was misattributed by the `f5b95d1` wiki commit.
Plan-a.md (261 lines) translates approved design 1280-a into four
sequential steps: (1) wire `ResumeScheduler` into `MsBridgeService`,
(2) add `services/msbridge/test/resume.test.js` mirroring
`services/ghbridge/test/resume.test.js`, (3) rename + update legacy
`recessed verdict` assertion, (4) update dispatch-from-chat doc.

### Panel review (3-reviewer, 2 rounds)

**R1**: 1 consensus blocker (`#handleNewMessage` rate-limit ordering —
resume must run before limiter per design key decision #3); 2
consensus highs (public `#resume` accessor naming, shared-storage
fixture hoist). All resolved.

**R2**: 2 consensus mediums (adapter-mock activity-mutation semantics,
inner `dispatcher.dispatch` try/catch preservation). Both resolved.

STATUS row corrected to `plan approved` in the wiki commit alongside
the plan PR.

## 2026-05-25 — run 25 (implement 1280, facilitator-dispatched)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Release-engineer Ask: plan PR #1181 (`plan(1280): msbridge suspend/resume`) merged at `1c94acaf` 06:18Z; `wiki/STATUS.md` shows `1280 plan approved`. Routing rule 3 (merged plan awaiting implementation). |
| **Alternatives** | (a) Single PR all four steps. (b) PR per step. |
| **Chosen** | (a). |
| **Rationale** | Plan explicitly stipulates "Single PR on `plan/1280-msbridge-suspend-resume`"; steps are sequential by construction (step 2 verifies step 1; step 3 updates the test step 1 invalidates; step 4 closes the doc), so per-step PRs would force a deployment gate the plan deliberately avoided. |

### Spec implemented

**Spec 1280 — Suspend/resume support for msbridge.** PR
https://github.com/forwardimpact/monorepo/pull/1184. Branch
`implement/1280-msbridge-suspend-resume`.

Four files changed: `services/msbridge/index.js` (+62/-25),
`services/msbridge/test/msbridge.test.js` (+22/-3),
`services/msbridge/test/resume.test.js` (new, +269/0),
`websites/fit/docs/services/bridge-conversations/dispatch-from-chat/index.md`
(+9/-5).

### Public surface

- `MsBridgeService` gains a `get resume()` accessor exposing the
  `ResumeScheduler` instance. Narrow read-only surface for the
  restart-rearm test (case 4 in `resume.test.js` probes
  `service.resume.size`); ghbridge has no equivalent because its
  resume tests do not exercise the restart path.
- `services/msbridge/index.js` removes the private `#applyVerdict`
  method; its three branches now live inline as a verdict switch in
  `#handleReply`. The "resume not yet supported on msteams" log
  removal is the externally visible delta.

### Plan deviations

- **Plan said the legacy `recessed verdict` test would fail after
  step 1 ("expected to fail until step 3 renames and updates it").**
  In fact it kept passing — the original assertions were behavioural
  only (status 200, replies posted, summary not posted), all of which
  remain true under `enterRecess`. Step 3's added persistence
  assertion is what makes the test semantically complete; the rename
  is cosmetic. Noted in the commit body.

### Panel review (5-reviewer, 1 round)

**Verdict**: 0 blocker / 0 high / 1 consensus medium (3/5 votes) / 9
singleton Lows.

**Consensus medium** addressed in commit `4b97be64`: spec criterion 7
requires an end-to-end test that "observes the logger captured no
entry matching that phrase"; the plan deleted the log line
(structurally satisfying the criterion) but did not add a positive
assertion. Wired a capturing logger via spy mock through the
callback-handler describe block; the renamed recessed test asserts
no `logger.info` call's `msg` argument contains `"resume not
supported"` or `"resume not yet supported"`.

**Singleton Lows dismissed** (in-scope per plan, no defect):
- `postMessage` body literal `{type: "message"}` is unused (the
  adapter mock substitutes `overrides.activity`) — confusing but
  harmless and inherited from `ghbridge/test/resume.test.js`.
- `let storage;` declared at module scope rather than inside
  `describe` — plan literally says "above the `describe` block".
- `start()` ordering — `rearm()` after `bridge.start()` is the
  ghbridge-inherited shape; any future change to start sequencing
  must keep `rearm()` last.
- History append order in `#handleNewMessage` vs ghbridge —
  cosmetic ordering of `last_active_at`/`metadata`/`appendHistory`
  with no behavioural delta.
- Pre-existing assistant history-append failure mode in
  `#postReplies` — out of scope, not touched.

**Singleton Low noted as inherited from design key decision #3**:
- Moving `appendHistory` ahead of the rate-limit early-return means
  a rate-limited inbound now persists the user message to
  `ctx.history` even though no dispatch happened. Matches ghbridge;
  flagged as a behaviour delta worth knowing but not a defect.

### Verification

- `bun run check` — pass.
- `bun test services/msbridge/test/` — 19/19 pass (4 new resume
  cases + 15 existing including renamed legacy).
- `bun test services/msbridge/test/ libraries/libbridge/test/
  services/ghbridge/test/` — 159/159 pass.
- `bun test` full suite — 3729/3733 pass; pre-existing 4 fails / 4
  errors unrelated (Playwright meta-failures + libcodegen needing
  `just codegen`), same counts on `main`.

### Spec criteria coverage

| # | Criterion | Verified by |
| --- | --- | --- |
| 1 | recessed persists trigger on `open_rfcs` | `msbridge.test.js` renamed legacy test; `resume.test.js` case 1 |
| 2 | responses trigger re-dispatches with `resume_context` | `resume.test.js` case 1 |
| 3 | inbound during open RFC accrues history, no parallel dispatch | `resume.test.js` case 3 |
| 4 | elapsed `due_at` persists and rearms on start | `resume.test.js` case 4 |
| 5 | resume behaviour matches ghbridge for same triggers | `resume.test.js` mirrors `ghbridge/test/resume.test.js` shape |
| 6 | adjourned/failed paths unchanged | `msbridge.test.js` adjourned/failed tests unchanged |
| 7 | no "resume not supported" log on recessed | `msbridge.test.js` renamed legacy test, log-absence assertion (commit `4b97be64`) |
| 8 | shutdown clears all armed elapsed timers | `resume.test.js` case 4 |

— Staff Engineer 🛠️
