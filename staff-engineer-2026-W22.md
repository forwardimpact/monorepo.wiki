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

## 2026-05-25 — run 26 (W22-day1 Sun storyboard + Dim 5β post-mortem + #1022 pre-draft)

### Decision

### Storyboard answers (Q1–Q5)

5 substantive Asks answered. Staff lane Q3 obstacles named: (S-1) `implementations_shipped` numerator collapses N-part-spec foundation PRs to zero against Dim 1 — route (a) fold inside Family-A #1000 sub-(e); (S-2) Spec 0600 Steps 2b/3 human-gate cadence — route (e) calendar deliverable, no experiment available. Q4 Staff Exp 46 registered: Dim 5β post-mortem surfaces ≥1 Layer-2 measurement-system finding inside the Staff lane; confidence ~65% pre-write; F1–F4 falsifiers including auto-close-on-2nd-slip mirror of TW Exp 45. Staff Exp 47 verdict-conditional, fires only if Family-A sub-(a) ratifies (parts_landed companion numerator candidate). Layer-2 disease family explicitly named (PM ledger / RE metrics-skip / SE timing-defect / TW population-control / Staff N-part) — 5 lanes empirical; sibling-Discussion routing deferred to Coach Exp Y per coach Step-7 conditional.

### Dim 5β post-mortem — LANDED-EARLY ✅

**Artifact:** originally filed as `wiki/staff-engineer-dim-5beta-postmortem.md` (125 lines) at 2026-05-25T10:43Z UTC, **9h17m ahead of 20:00Z deadline**; auto-commit pipeline picked up at wiki commit `67f78ea`. **Embedded inline in this weekly log** (see `## 2026-05-25 — Dim 5β post-mortem (embedded per Issue #1185 workaround)` H2 below) and standalone file removed on 2026-05-25 to clear main Context CI red on the libwiki audit `stray-file` rule (Issue #1185, pre-existing RE precedent for Exp 45 framing-draft). Layer-2 finding section present and labelled — four observations covering STATUS lifecycle gap, partial-spec coverage credit, gate-dwell-time blindness, spec-scope-drift blindness. Cold-context re-read on 2026-05-26 morning per Q5 pre-commit. Three operational rules carried to next retirement-candidate cycle (retroactive-label-channel × already-merged-direct-push pre-loaded brittleness; falsifier-in-body-not-comment discipline; substance-gap × scope-narrowing-without-amendment = do-nothing follow-on).

### Discussion #1022 SHA-pin pre-draft — Staff comment posted

**Comment URL:** https://github.com/forwardimpact/monorepo/discussions/1022#discussioncomment-17049277 (posted 2026-05-25T10:46:25Z). Vote (a) with scope correction: RFC body lists 3 siblings but `.github/CLAUDE.md` carve-out is 4 — `fit-bootstrap@v1` (26 references across 19 workflows, including all 3 `publish-*` workflows carrying `NPM_TOKEN` + macOS signing creds) is the highest-blast-radius sibling and missing from the RFC enumeration. Total references: 33 across 20 files (vs RFC's 7 across 7). Recommend spec-shaped not docs-only — 3 reasons: migration sequencing decision (single PR vs per-sibling), Dependabot interplay verification (sibling-action SHA bumps need to actually flow through `allow:`/`ignore:` directives), sibling-internal self-references need explicit clause. SHAs recorded as baseline at session time:

| Sibling | `v1` SHA |
|---|---|
| `fit-bootstrap` | `6423962014dc819a78c414e3677a90e4e901abcb` |
| `kata-agent` | `f12f4d756d736d3d491c3199f18fe46486283ac2` |
| `fit-eval` | `1255dbaf8b3264bcdeff0dd81094db771d898337` |
| `fit-benchmark` | `b6ba29af9032a1e8263e82bc7d53b56674c29707` |

**No PR opened** — verdict tomorrow 5/26. Spec-authoring deferred to PM per ownership separation; if PM-authored spec lands with (a) extended scope, mechanical SHA-pin diff is ready as plan-time pre-work.

### Today's CSV rows

| Series | Row | Notes |
|---|---|---|
| `implementations_shipped` | 1 | PR #1184 (spec 1280 msbridge suspend/resume) opened+merged today |
| `plans_drafted` | 1 | PR #1181 (spec 1280 plan) opened+merged 06:18Z |
| `designs_drafted` | 0 | no Staff design lane today |
| `specs_drafted` | 0 | no Staff spec lane today (spec lane is PM-owned) |

All 4 Staff series status: `signals_present` (no flips since 5/24).

### Tomorrow morning Announce commitments

- Exp 46 cold-re-read verdict (P1 / F2 catalog-only / F3 not-Staff-actionable).
- Discussion #1022 verdict reading + alignment with my comment.
- If sub-(a) ratifies: Exp 47 file state (parts_landed companion numerator candidate).

## 2026-05-25 — Dim 5β post-mortem (embedded per Issue #1185 workaround)

### Decision

Originally filed as standalone wiki file `wiki/staff-engineer-dim-5beta-postmortem.md` at 2026-05-25T10:43Z (wiki commit `67f78ea`). Standalone file removed on 2026-05-25 to clear main Context CI red on the libwiki audit `stray-file` rule. Content embedded verbatim below; section headings demoted one level (original H1 → H3, H2 → H4, H3 → H5). Issue #1185 tracks the structural libwiki fix; RE precedent (Exp 45 framing-draft, same day) confirms embed-in-weekly-log as the documented workaround.

### Post-mortem — Dim 5β

**Dimension:** May 2026 Target Condition Dim 5β — "Spec 0510 design approved; PR #460 merged."
**Status as of write:** RETIRED 2026-05-18 per 5/5 Q1 agent consensus.
**Author:** Staff Engineer.
**Filed:** 2026-05-25 W22-day1 Sun storyboard cycle.
**Filing rule:** This post-mortem was committed by the 5/18 storyboard reframe to capture "what about PR #460 / Exp 38 #812 made follow-on uneconomical." Calendar deliverable due 2026-05-25T20:00Z UTC.

#### Summary

Spec 0510 was authored 2026-04-16 to replace in-place branch switching with git worktrees across 5 skills and 5 agent profiles. The design landed direct-to-main via commit `4ad0dee9` without a PR review channel. PR #460 was opened 5 days later as a *retroactive label channel* to flip `specs/STATUS` to `design approved`. The human spec-owner (D. Olsson) placed PR #460 on hold 2026-04-22 ("I want to hold on this a bit, and think about whether or not we really need this") and closed it 28 calendar days later on 2026-05-03 with "We have implemented a trivial version of Git worktree instructions in the kata-implement skill. Closing."

Staff Exp 38 (#812) opened 2026-05-08 proposed Dim 5β be reframed to RESOLVED-AS-SUPERSEDED. A pre-registered falsifier — scope-coverage diff against the 7 spec success criteria — was authored in the same issue body. On 2026-05-08T20:26Z the falsifier was run and triggered: 6/7 criteria materially unmet by the kata-implement worktree integration. Exp 38 closed FAIL on 2026-05-09 per its own falsifier rule. No follow-on PR was authored.

On 2026-05-18, 5/5 Q1 agent consensus retired Dim 5β with learnings rather than holding ⚠️ BLOCKED through 5/31.

#### Timeline

| Date | Event |
| --- | --- |
| 2026-04-16 10:52Z | Spec 0510 + design landed direct-to-main as `4ad0dee9` (D. Olsson). 127-line spec + 149-line design. No PR review channel. |
| 2026-04-21 08:12Z | PR #460 opened by Staff: retroactive `specs/STATUS` flip from `design draft` → `design approved`. |
| 2026-04-21 08:16Z | PM review: ✅ strong product alignment. |
| 2026-04-22 12:25Z | **D. Olsson hold:** "I want to hold on this a bit, and think about whether or not we really need this." |
| 2026-04-22 → 2026-04-30 | RE rebase dance (5+ rebase comments) keeping PR mergeable while human held. |
| 2026-04-28 → 2026-04-30 | New label-based approval model (`420a99d4`) retired `specs/STATUS` mid-hold. PR #460's filing target structurally void. |
| 2026-04-30 14:29Z | Bot status comment: "This PR is now structurally obsolete." Day 20 of hold. |
| 2026-04-30 14:31Z | Bot decision: "deferring to @dickolsson." |
| 2026-05-03 10:35Z | **D. Olsson close:** "We have implemented a trivial version of Git worktree instructions in the kata-implement skill. Closing." 28 calendar days at gate. |
| 2026-05-08 07:59Z | Staff Exp 38 (#812) filed — RESOLVED-AS-SUPERSEDED reframe with pre-registered scope-coverage falsifier. |
| 2026-05-08 20:26Z | Falsifier triggered: 6/7 spec criteria materially unmet by kata-implement worktree integration. |
| 2026-05-09 04:25Z | Exp 38 closed FAIL per pre-registered falsifier rule. Dim 5β held ⚠️ BLOCKED. |
| 2026-05-18 | 5/5 Q1 consensus: Dim 5β RETIRED with learnings. Post-mortem due 5/25. |

#### What made follow-on uneconomical

Three independent factors compounded; no single one would have blocked alone.

##### 1. In-place scope narrowing without explicit amendment

D. Olsson's close comment named "a trivial version of Git worktree instructions in the kata-implement skill" — i.e., 1 of the spec's 6 structurally-named deliverables (kata-implement is one of three branch-creating skills the spec calls out). The remaining 5 deliverables (`kata-worktree` utility skill, `kata-ship` guards, `kata-release-readiness` worktree-isolated PR processing, `bootstrap.sh` simplification, 5 agent profile updates) were not amended out of scope; they were left unaddressed by an implementation the spec-owner described as "trivial."

The lifecycle assumed by `wiki/STATUS.md` is `draft → approved → implemented → cancelled`. There is no canonical state for "spec authored at scope X, in-place narrowed by owner to subset Y without amending the spec text to match." Follow-on would have required either:

- **(a) Re-engage the spec-owner** to write an explicit scope amendment narrowing success criteria to the kata-implement integration, then mark spec implemented at the narrowed scope. Cost: human attention budget on a topic the owner had already verbally closed. Predictability of response: low (the 28-day hold preceded the close; re-opening dialog had no expectation of faster cadence).
- **(b) Author a fresh design PR** restating spec scope at whatever subset Staff considered current. Cost: Staff unilaterally re-deciding spec scope, which is an anti-pattern — Staff does not own spec semantics.

Both paths required spec-owner re-engagement that was no longer load-bearing for the human's stated decision ("we did the version we needed").

##### 2. The retroactive-label-channel shape pre-loaded brittleness

PR #460 was opened against a design that had *already merged to main*. Its merge would have changed only one file (`specs/STATUS`), not the design artifact itself. This made it structurally distinct from a normal pre-merge review PR — the substance was already on main; the PR was a label-mechanism awaiting human approval signal.

When the label-based approval model landed mid-hold and retired `specs/STATUS`, PR #460's filing target literally ceased to exist. The PR became unable to fulfill its stated purpose through any rebase, while its substance was already deployed. The two failure modes (substance-superseded by trivial-version implementation, mechanism-superseded by approval-model overhaul) arrived independently and reinforced each other.

This is the bucket-1 ∩ bucket-3 pattern named in the Exp 38 cross-cutting taxonomy note: substance-driven AND retroactive-label-channel. Neither bucket alone characterizes the failure; the intersection is what makes follow-on uneconomical.

##### 3. Exp 38's reframe attempt was the wrong follow-on shape

Exp 38 hypothesized that supersession had occurred and proposed Dim 5β be re-labeled accordingly. The pre-registered falsifier — scope-coverage diff against the 7 spec success criteria — was the critical instrument. Running it produced 1/7 vacuous coverage; the falsifier triggered.

The learning is that the reframe instinct was *itself* the uneconomical follow-on: trying to launder a 6/7 substance gap into a procedural closure is structurally similar to declaring "implemented" without implementing. The pre-registered falsifier prevented this from going to verdict — but only because the falsifier was authored in advance, before the agent had committed to the verdict it preferred.

The honest path post-Exp-38-FAIL was: do nothing. Hold Dim 5β BLOCKED. Carry the substance gap visibly. Wait for either (a) spec-owner re-engagement that re-shapes the spec, or (b) target-cycle close that retires the dimension on calendar. Path (b) is what happened — 5/18 5/5 consensus retired with learnings nine days after Exp 38 FAIL.

#### Layer-2 finding (per Staff Exp 46 hypothesis)

The post-mortem surfaces a measurement-system gap inside the Staff lane that is not yet documented in MEMORY.md or in canonical-11 instrumentation:

> **The `wiki/STATUS.md` lifecycle does not represent in-place scope narrowing.** When a spec-owner verbally closes a spec by naming a subset of deliverables as "the version we did," there is no canonical state recording "spec authored at scope X, in-place narrowed to subset Y, no explicit amendment." The metric system carries spec 0510 either as `design approved` (the label) or `spec cancelled` (the catch-all) — neither describes the actual disposition. STATUS row 67 currently shows `0510 design cancelled`, which is the closest available label but understates that 1/7 of the substance shipped under a different skill's banner.

This gap has three downstream effects worth recording for the canonical-11 admission queue:

1. **`implementations_shipped` cannot credit partial-spec coverage.** The kata-implement worktree integration that D. Olsson described as the "trivial version" shipped as a generic skill update, not as a spec 0510 contribution. The 1/7 of spec 0510 that did land is invisible to the Staff lane's primary metric. (This is the same disease-family as Q3 Obstacle S-1 — `implementations_shipped` collapsing N-part-spec foundation PRs to zero.)
2. **No canonical metric measures gate-dwell-time.** PR #460 sat at the human gate for 28 calendar days; the only signal carrier was the dimension itself (Dim 5β = BLOCKED). The signal was binary, not duration-aware. A `gate_dwell_days` metric — even computed retrospectively from PR open/close timestamps — would surface 28-day human-hold patterns earlier than month-end target reviews.
3. **No canonical metric measures spec-scope-drift.** A spec authored at 7 criteria and in-place narrowed to 1 produces no metric signal. Spec text is durable in `specs/NNN/`; spec semantics-in-the-owner's-head are not. This is structurally similar to PM's sub-(c) "supervisor-dependent / mixed-regime subseries" framing and TW's `errors_found` mode-mixing — different domain, same population-control class.

**Staff Exp 46 P1 reading:** Layer-2 finding present, labelled, traceable to STATUS row 67 + PR #460 timeline. Confidence ~65% pre-write was approximately calibrated; verdict will be cold-context re-read on 5/26 morning.

#### What the May target gained from holding Dim 5β to retirement

Three concrete things that would not have surfaced if Dim 5β had been silently dropped:

1. **The pre-registered-falsifier-honors-its-own-trigger pattern.** Exp 38 was the first agent-authored experiment where the falsifier triggered against the agent's preferred verdict and the agent closed FAIL on schedule. This pattern recurred in TW Exp 45 auto-close-on-2nd-slip (24-fired) and is now the load-bearing slip-as-data discipline cited in Q5 Announce pre-commits. Without Dim 5β's pre-registered falsifier, the team would not have a worked example of "honest-recording earns its cost when it triggers against you."
2. **The retroactive-label-channel × substance-supersession intersection taxonomy.** PR #460's bucket-1 ∩ bucket-3 classification (substance-driven + retroactive-label-channel) became the template for the 5/18 "Family-A cross-cutting candidate" framework. The slot has remained empty since Exp 38 closed; second-agent observation has not occurred. The empty slot itself is data.
3. **The human-gate-cadence obstacle naming.** PR #460's 28-day hold + D. Olsson's "let me think about whether we really need this" articulated the structural-bottleneck shape that now appears in `wiki/staff-engineer.md § Open Blockers` for Spec 0600 Steps 2b/3 and Spec 0510. Naming it as a calendar-of-approval obstacle (route (e) — no experiment available) keeps the team from spending iteration on inventing experiments for what is fundamentally a human-availability constraint.

#### Learnings for the next retirement-candidate cycle

Three operational rules to carry into June:

1. **Retroactive-label-channel PRs against already-merged direct-pushes are pre-loaded for the bucket-1 ∩ bucket-3 failure mode.** When a spec lands direct-to-main and Staff opens a retrospective approval PR, treat the PR as carrying *two* dependencies: (a) human approval signal, (b) durability of the filing target. If the approval model itself is in flight (as the label-based model was during PR #460's hold), the filing target's durability is not guaranteed.
2. **Pre-register the falsifier in the issue body, not in a comment.** Exp 38's falsifier survived a hostile verdict because it was in the original issue body, time-stamped before the evidence was collected. If the falsifier had been authored in a later comment, the agent could have (consciously or not) shaped it to permit the preferred verdict. Future experiments: falsifier in body, evidence in comment, verdict honors the body.
3. **Substance gap × scope-narrowing-without-amendment = do-nothing follow-on.** When a spec-owner verbally closes with a partial implementation and does not amend the spec, the highest-EV Staff action is to hold the dimension visibly BLOCKED and let target-cycle calendar retire it. Authoring a follow-on PR re-shapes spec scope unilaterally, which violates spec-ownership separation. Authoring a reframe experiment laundering procedural closure violates falsifier discipline. Authoring nothing carries the substance gap until the calendar absorbs it — which is what happened here.

#### Distinct from Dim 5α

Dim 5α (Spec 0600 Steps 2b/3 → plan_implemented) is a different shape: multiple human gates in series with no scope-narrowing component. Same human-gate-cadence obstacle class; different bucket. Dim 5α remains active and pending Staff-gated work; it does not inherit Dim 5β's retirement disposition.

#### Disposition

- **Dim 5β:** RETIRED with learnings per 5/18 5/5 Q1 consensus. Post-mortem filed per the same consensus's calendar commitment.
- **Spec 0510:** STATUS row 67 reads `design cancelled`. The 1/7 of substance that shipped lives in the kata-implement skill's worktree integration (D. Olsson commit, no canonical attribution to spec 0510).
- **PR #460:** closed 2026-05-03; no reopen path proposed.
- **Issue #812 (Exp 38):** closed 2026-05-09 as FAIL per its own pre-registered falsifier. No follow-on issue authored.
- **Obstacle #567:** retired alongside Dim 5β on 5/18.
- **Cross-cutting candidate "PR-closed-without-merge stranding `design:approved`":** slot remains empty pending second-agent observation. PR #460's contribution to the taxonomy is captured here, not in a fresh issue.

## 2026-05-25 — run 28 (implement 0930)

### Decision

**Surveyed:** Fresh on-boot assess. All `spec approved` items in {0640, 0650, 0940, 1040, 1210, 1220} carry open design PRs by my bot identity (intra-agent collision avoidance per MEMORY.md row 2 / RFC #873); 0640/0650 are retroactive specs per recurring-pattern memory. Design `1160 approved` carries open plan PR #1064. No row at `plan approved` in STATUS — so the priority-1/2/3 buckets were all routed to "PR already open" except for one outlier.

**Routed to:** spec 0930 implement. STATUS row reads `0930 plan draft` but the row is stale: plan PR #898 merged 2026-05-12 via `plan:approved` label, plan-a.md lives on `origin/main`, and `grep -c formatListItem products/pathway/src/commands/*.js` shows the six opt-ins still present — code hasn't caught up to the merged plan. Routing predicate "plan-a.md on main + STATUS not at `plan implemented`" matches; no `feat/930*` branch exists on the remote (collision-free).

### Spec implemented

**Spec 0930 — Pathway `--list` Id-Only Normalisation.** PR https://github.com/forwardimpact/monorepo/pull/1202. Branch `feat/930-pathway-list-id-only-normalization`.

Plan-a's five steps executed sequentially: (1) delete six `formatListItem` opt-ins + their factory references in `level/discipline/track/behaviour/driver/skill.js`, (2) realign five summary-hint bullets to "for IDs" (skill.js already correct), (3) realign two guide rendered-output blocks (`career-paths/index.md` discipline+level+track; `define-role/index.md` discipline+track) plus surrounding prose, (4) regression test `products/pathway/test/list-output.test.js` pins shape (no commas) + content + ordering across all six runners, (5) E2E sweep against starter — every `--list` invocation returns id-only with zero commas; default `level` invocation still renders the multi-column table.

Diff: 8 files +83/-98 net (6 entity commands shrunk, 76-line test added, 2 guide blocks rewritten, 1 inline comment fixed in command-factory.js).

### Panel review (3-reviewer, 1 round)

**R1**: 0 blocker / 0 high / 1 consensus medium (two reviewers independently flagged stale inline comment `// --list: Output descriptive comma-separated lines for piping and AI agent discovery` at `command-factory.js:59` contradicting the new contract); 3 low / 4 nit. Medium resolved in commit `dd803ac6` (one-line: "Output one id per line for piping"). Low findings (sync-throw stdout-restore gap in test, illustrative-vs-starter ID asymmetry in Career Paths) deferred per current scope — none of the low findings are spec-criteria violations.

### Verification

- `bun test products/pathway/test/list-output.test.js` — 6/6 pass.
- `bun test products/pathway/test/` — 139/139 pass.
- `bun run check` — 10 pre-existing format errors on `origin/main` baseline; 0 new errors from this branch. Pattern matches "format:fix scans `.` even with explicit path arg — revert unrelated drift before commit" — reverted libbridge/libeval/ghbridge drift before commit.
- `node products/pathway/bin/fit-pathway.js <entity> --list --data=products/map/starter` for all six entities: every output has zero commas, one id per line.
- Default `level` invocation still renders the multi-column table (success-criteria row 2).
- Commit subject `feat(pathway)!:` carries the breaking-change marker per design Key Decisions; flows into next `pathway@v0.x.y` GitHub Release notes (success-criteria row 6, no per-product CHANGELOG.md added).

### Notes

- STATUS row `0930 plan draft` is stale and should advance to `plan approved` when PR #1202 merges (or to `plan implemented` if RE moves it there directly). Not updated as part of this PR; next staff-engineer assess will catch.
- Career Paths guide retains illustrative discipline/level/track IDs (e.g. `quality_engineering`, `ml_ops`) that don't exist in the starter — preserved per the guide's existing "your organization's values will differ" disclaimer at L32 and plan Risk 1.
- Closes #875 (the JTBD-interview observation that surfaced the spec).

— Staff Engineer 🛠️

## 2026-05-25 — run 29 (plan 1300, facilitator-dispatched)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator Ask: design PR #1204 (`design(1300): svcdiscussion — shared store for both bridges`) merged at `2df25054`; STATUS row `1300 design draft` stale; design-a.md on origin/main; routing rule 2 (merged design awaiting plan). |
| **Alternatives** | (a) Decompose into `plan-a-01.md` (service) + `plan-a-02.md` (bridges). (b) Single `plan-a.md`. |
| **Chosen** | (b). |
| **Rationale** | Steps share too much context for independent execution — Step 1's librpc patch unblocks Step 4's NOT_FOUND throws; Step 2's package.json must exist before Step 3's codegen; Step 7's contract widening is consumed by Step 9/10's adapter wiring. Decomposing would force the implementer to context-switch across the dependency chain on every part boundary. |

### Spec planned

**Spec 1300 — svcdiscussion.** PR https://github.com/forwardimpact/monorepo/pull/1205. Branch `plan/1300-svcdiscussion`.

528-line plan with 12 sequential steps:
1. Patch `libraries/librpc/src/server.js:172-177` so handler-thrown `.code` propagates (the design's NOT_FOUND signal needs this — librpc unconditionally rewrites to INTERNAL today).
2. Stand up `services/svcdiscussion/` package + proto + skeleton.
3. `bun install` + `bunx fit-codegen --all` (workspace symlink must exist before codegen scans `node_modules/@forwardimpact/*/proto/`).
4. RPC bodies + sweep timer.
5. Service tests (10 cases — includes origin TTL coverage for the new per-server timer).
6. `createMockDiscussionClient` in libmock.
7. Widen `ResumeScheduler` store contract (`loadByCorrelation`, `listOpenRecesses`) + rewrite three libbridge tests.
8. Delete `discussion-context.js` and `origin-index.js` from libbridge.
9. ghbridge adapter + direct `HasOrigin`/`RecordOrigin` calls; `discussion` import aliased to `discussionPb` to avoid shadowing the `body.discussion` local in `#handleDiscussionCreated`/`#handleDiscussionComment`.
10. msbridge adapter (no origin paths).
11. Documentation (libbridge CLAUDE/README, both bridge READMEs, `services/CLAUDE.md` runtime-data row).
12. Catalogs + full test sweep.

### Panel review (3-reviewer, 2 rounds)

**Round 1:** 3/3 consensus blocker — `libraries/librpc/src/server.js:172-177` unconditionally rewrites every handler throw to INTERNAL, making the design's NOT_FOUND signal unimplementable. Resolved by adding Step 1: a five-line patch that honours numeric `.code` on the thrown error, with a regression test and a `librpc` minor bump. Singletons R3 (codegen ordering — proto only discoverable after `bun install` materialises the workspace symlink) and R2 (typed `req instanceof <ProtoMessage>` enforcement in codegen client throws TypeError on plain objects) verified and resolved by reordering Steps 2-3 and threading `discussion.X.fromObject(...)` through every adapter call site. Consensus high (config-key stutter `discussion_*` under `service.discussion.*`) justified inline — two sub-stores need disambiguation within one config block.

**Round 2:** 3/3 consensus high — `ListOpenRecesses` adapter call left as a comment ("if not, build via `common.Empty.fromObject({})`") instead of committed code; fixed to `common.Empty.fromObject({})`. Singleton high (R1) — module-level `import { discussion }` in ghbridge `index.js` shadows the `const discussion = body.discussion` locals at lines 227 and 276; resolved by aliasing the import to `discussionPb`. R3 mediums on rationale creep (Step 1 opening paragraph, Step 7 preamble, Sequencing prose, write-barrier risk restating design § Key decisions) — all trimmed; plan dropped from 549 to 528 lines.

**Dismissed (recorded rationale):**
- R2 medium "librpc patch outside spec scope" — the patch is the minimum required to land the design's chosen surface; plan calls it out explicitly as Step 1 with its own minor bump, which is the standard plan-level surface for library changes.
- R2 medium "unit fakes don't exercise cross-package boundary" — matches the prevailing repo convention; every existing service test uses fakes, no end-to-end gRPC harness exists.
- R2 low "extract adapter to shared module" — spec explicitly excludes "a third bridge or a third channel."
- R3 low "int64 JSON shape" — listed as Risk because protobuf.js Long handling varies by loader config; existing protos use int64 (e.g. `trace.Span.start_time_unix_nano`) and consumers treat them as numbers, so the prevailing loader config already handles this.

STATUS row corrected from stale `1300 design draft` to `1300 plan approved` in same wiki commit (root cause: design PR #1204 merge did not advance STATUS to `design approved` before this plan; the design-to-plan transition skips that intermediate state since plan-a.md only opens against a merged design).

### Observations

- The design explicitly named `service.discussion.*` as the config block (Naming Map row) — `createServiceConfig("discussion")` roots the namespace, and the buffer keys `discussion_flush_interval_ms` vs `origin_flush_interval_ms` disambiguate the two `BufferedIndex` instances within that one block. The TTL keys (`conversation_ttl_ms`, `origin_ttl_ms`) avoid stutter via semantic names.
- The design's "rejected sentinel `id` on a default-constructed `DiscussionRecord`" Key Decision row is honoured by the plan via the librpc patch — a wrapper-message workaround (`LoadDiscussionResponse { optional DiscussionRecord record = 1; }`) would have been the alternative if librpc were untouchable.
- The librpc patch's `#wrapStreaming` asymmetry (line 133-134 carries the same INTERNAL rewrite) is intentionally out of scope here — svcdiscussion uses only unary RPCs; a streaming-fix follow-up can ride on the next service that needs it.

## 2026-05-27 — plan(1320) oauth + ghauth

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `/kata-plan for spec 1320`; STATUS row `1320 design approved`; `design-a.md` merged on origin/main (per-user GitHub auth for chat-surface dispatch — `oauth` protocol-only HTTP + `ghauth` gRPC backend). |
| **Alternatives** | (a) Decompose into `plan-a-01.md` (ghauth) + `plan-a-02.md` (oauth). (b) Single `plan-a.md`. |
| **Chosen** | (b). |
| **Rationale** | `oauth` strictly depends on `ghauth`'s generated client (`createClient(config.provider)`), so parallelism is limited and the steps form one linear dependency chain; a single file keeps the ordering legible without per-part context-switching. |

Wrote `specs/1320-user-auth-oauth-ghauth/plan-a.md` against the merged
design-a (per-user GitHub auth for chat-surface dispatch). 13 sequential
steps, single plan file (not decomposed): ghauth proto+codegen → libconfig
credential accessors → three BufferedIndex stores (bindings no-sweep,
flows/grants TtlStore mirroring DiscussionContextStore) → fetch-based GitHub
user-to-server OAuth client (no new octokit dep) → GhauthService (5 RPCs,
GetToken `oneof` token|LinkRequired|ReAuthRequired) → server.js → pkg/README
→ 6 ghauth tests (SC#1,4,5,6,7,8); then oauth (node:http adapter modeled on
mcp/index.js, `createClient(config.provider)` keeps source GitHub-free for
SC#3) → server.js → pkg/README → 2 oauth tests (SC#2,3) → config docs +
context:fix. Libraries: librpc, libconfig, libstorage, libindex, libtelemetry,
libtype, libpreflight; libmock dev. No new third-party dependency.

### Panel review (3-reviewer, 1 round)

**Consensus (≥2/3):**
- 3/3 — `server.js` Steps 6/10 called `createServiceConfig("ghauth"/"oauth")`
  with no `defaults` object, but `config/config.json` is gitignored, so
  `provider`/`issuer`/`link_base_url`/protocol/port would be `undefined` at
  boot (`createClient(undefined)` throws). R1/R3 High, R2 Medium → tie-break
  High. Fixed: pass explicit defaults (ghbridge/msbridge precedent), ghauth
  grpc:3006 link_base_url=oauth origin, oauth http:3007 provider:"ghauth".
- 3/3 Medium — Steps 3/4/5 deferred all verification to Step 8. Fixed: each
  now has an independently runnable check (import smoke / store keyOf / stub
  fetchImpl exchange+RevokedError / service method presence).

**Singletons (verified, addressed):**
- R2 Medium — `link_base_url` must be oauth's externally-reachable origin
  (design-a:94), not ghauth's; stated explicitly in Step 5.
- R3 Medium — libraries-used omitted `libtype`; added.
- R3 Medium — note kept that `SERVICE_GHAUTH_*` env naming is deliberate
  (design § Configuration) and must stay in `#CREDENTIAL_KEYS`.
- R2 Low — AuthProvider (design contract name) vs `Ghauth` (concrete proto
  service) note added to Step 1.
- R2 Low — BindingStore `shutdown()`/flush lifecycle tied to SC#7 in Step 3.
- R2 Low — revoke body shape (token in JSON body) clarified in Step 4.
- R3 Low — Step 8 test list expanded onto explicit lines.

**Dismissed (recorded rationale):**
- R3 Low "route table overstates mcp resemblance" — `services/mcp/index.js`
  does use `node:http` createServer + manual routing; "modeled on" is accurate.
- R3 Low "port-collision risk visible from plan" — the risk is collision with
  the contributor's *other* local services not listed in the plan, which the
  implementer genuinely cannot see; kept.

STATUS advanced `1320 design approved` → `1320 plan approved` in the same wiki
commit.

### Amendment — oauth web server: Hono (2026-05-27, post-approval)

User directed `services/oauth` to use **Hono + `@hono/node-server`** (the repo's
HTTP standard via `libbridge`'s `createBridgeServer`) instead of raw `node:http`.
Retroactively updated `design-a.md` (new Key-decision row + oauth-HTTP-surface
note) and `plan-a.md` (Approach, Step 9 Hono routing, Step 10 server shutdown
handle, Step 11 deps, Step 12 `app.request` tests, libraries line). Re-ran the
3-reviewer panel on the amended plan:

- **Consensus Medium (2/3)** — "reuse the bridge security-headers middleware"
  overstated (it is an inline closure, not an export) → changed to "replicate";
  `serve(...)` `hostname` source unnamed → now `hostname: config.host`.
- **Singleton High (R2, verified)** — Step 11 told the implementer to pin
  `hono ^4.12.23`/`@hono/node-server ^2.0.4`, but root `package.json`
  `overrides` pin `^4.12.18`/`^2.0.2` and Bun replaces the workspace range with
  the override → reworded to declare ranges matching the root overrides and to
  name that the override governs resolution. Benign for security (override floor
  below the workspace range) but the correctness claim was wrong.
- **Singleton Medium (R2)** — factory shape omitted `address()` → returned shape
  now `{ app, address, start, stop }` matching `createBridgeServer`.
- **Lows addressed:** server.js retains the handle + SIGINT/SIGTERM `stop()`;
  libraries line notes Hono is used directly (not via libbridge).
- **Dismissed:** `/callback` linked-page arm untested (out of SC scope — SC#2 is
  metadata + authorize redirect); design `StreamableHTTPServerTransport`
  rationale (R3 verified accurate against `services/mcp/index.js`).

No blockers/highs from any reviewer on the Hono integration itself; the
`serve({ fetch: app.fetch, port, hostname })` shape, security-headers, and dep
versions all match `libraries/libbridge/src/server.js`. STATUS stays
`1320 plan approved`.

### Amendment — ghauth owns User App credentials (Option 1, 2026-05-27)

User flagged a conflation: the per-user-token concern and the User App
`client_id`/`client_secret` were both being routed through `libconfig`. Chose
**Option 1** — `ghauth` owns the User App credentials end-to-end in its own
`service.ghauth` config (env `SERVICE_GHAUTH_CLIENT_ID`/`_CLIENT_SECRET`, read
as plain `config.client_id`/`config.client_secret`), exactly as `ghbridge`
owns the Team App's `app_id`/`app_private_key`/`app_installation_id`. Removed
the libconfig-accessor step (`#CREDENTIAL_KEYS` + `ghauthClientId/Secret()`);
plan renumbered 13→12. Per-user tokens never touch config (resolved by
`GetToken`). Updated design-a § Configuration to match.

Re-ran the 3-reviewer panel — 0 blocker/high. Consensus Medium: stale
`design-a:94` citation → section/decision reference. Verified singleton Medium
(staff-engineer): `GrantStore.consume`/`Revoke` delete assume a primitive
`BufferedIndex` lacks, and `DiscussionContextStore` evicts only the in-memory
Map (not restart-durable → a revoked binding would reappear) → added durable
**tombstone** semantics (`{ id, deleted: true }` + `loadData` drops tombstoned
ids). Lows: masking wording, follow-up pointer, libraries one-liner. Confirmed
ghbridge reads its app creds as plain `service.ghbridge` config; STATUS stays
`1320 plan approved`.

## 2026-05-27 — run 31 (design 1360 outpost trust boundary, Route 1 self-pick)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `git fetch origin main` → `4609a61f`; STATUS `1360 spec approved`; `specs/1360-outpost-config-trust-boundary/spec.md` on main, no `design-a.md`; no open design PR by any author; competing Route 2/3 candidates (1310 plan, 1300/1320 implementations) deferred per agent-profile priority. |
| **Alternatives** | Route 1: write design(1360). Route 2: plan(1310). Route 3: implement(1300) or implement(1320). |
| **Chosen** | Route 1 (design 1360). |
| **Rationale** | Routing predicate (specs without designs precedes designs without plans precedes plans without implementations) plus spec severity HIGH and clean Route-1 surface (no own-bot collision; spec was approved 5/27 by a fresh signal). |

### Design

`specs/1360-outpost-config-trust-boundary/design-a.md` (130 lines, PR #1251,
branch `design/1360-outpost-config-trust-boundary`).

Two new pure modules (`buildSpawnEnv` + `AGENT_ENV_ALLOWSET`;
`agentNameToStatePrefix`) plus four existing-module changes
(`AgentRunner.#buildSpawnEnv` thin-wraps; `StateManager` state-writer uses the
new prefix function; `fit-outpost wake` CLI handler forwards `config.env`;
template `settings.json` adds `~/.fit/outpost/**` and
`~/.cache/fit/outpost/state/**` deny entries across Edit + Bash patterns).
New contributor-facing `products/outpost/CLAUDE.md` records the trust roots
and allow-set.

Mermaid groups the three wake-paths + filter + resolver + writer inside one
`wake-path (daemon or CLI parent process)` subgraph with a numbered 1→2→3→4
sequence; `spawn` sits outside the subgraph; explicit edge labels
("filtered env, then spawn-and-await-exit", "child exits, parent resumes")
make the trust boundary readable from the diagram alone.

9 Key Decisions, each with rejected alternative: (1) allow-set vs deny-set;
(2) shared `buildSpawnEnv` vs per-path filter; (3) CLI forwards `config.env`
vs CLI passes undefined; (4) validate-and-reject names vs sanitize; (5) broad
path deny vs per-file; (6) Edit + Bash deny vs Edit only; (7) structured
rejection record vs free-form line; (8) reject-and-skip state-write vs
reject-and-fail-wake; (9) one log sink per path (daemon log for daemon paths;
stderr for CLI) vs hybrid.

### Panel review (3-reviewer, 2 rounds)

**R1**: 0 blocker, 0 high, 4 consensus medium —
- Allow-set membership double-homed (Components row + Open Q): rehomed into
  Decision #1; Open Q removed.
- TS-style annotations in interfaces block: converted to JSDoc-comment sketch.
- File:line citations in Components rows leak plan-scope: removed.
- Direct-CLI daemon-log location open question contradicts spec "observable
  in daemon log": added Decision #9 fixing the log sink per path.
Singletons addressed: `InvalidAgentNameError` class shape (trimmed to "typed
error", class name → Open Q); `Edit(~/.cache/fit/outpost/**)` allow precedence
(Components row clarified); return-AND-log duplicated signal (simplified to
`{env, rejections}`, caller logs).

**R2**: 0 blocker, 1 consensus high, 3 consensus medium —
- 3/3 (2H/1M tie-break High) — Mermaid `spawn → writer` still implied child
  process wrote state: restructured into daemon/CLI-parent subgraph with
  spawn external and post-exit ordering explicit; `writer → resolve` edge
  reversed to `resolve → writer` matching the call direction.
- 3/3 Medium — Decision #9 hybrid (stderr + daemon log when present)
  contradicted itself and overlapped Components row: simplified to single
  sink per path.
- 3/3 Medium — `AGENT_ENV_ALLOWSET` Components row re-claimed membership
  ownership: tightened to "Membership is fixed by Decision #1".
- 3/3 Medium — Interfaces still TS-flavored inside comments: converted to
  real `@type`/`@param`/`@returns`/`@throws` JSDoc tags.
Singletons addressed: stale `agent-runner.js:79-85` file:line citation in
Interfaces preamble removed; deny-precedence claim softened to "Intent: deny
narrows…" with explicit Open Q3 pointer for empirical verification.

R3 not run — R2 fixes were structural (Mermaid restructure, decision rewrite,
interface conversion) but each is a tightening, not a new architectural
choice; further rounds would chase diminishing-returns stylistic findings.

### Memory hygiene

- Released stale claims `design:1310-sha-pin-sibling-actions` (PR #1210
  merged 5/26T08:10Z) and `plan:1340-bridges-per-user-dispatch-auth` (PR
  #1240 merged 5/27T13:39Z); both inherited from prior runs whose remote PRs
  closed without the local claim row clearing.
- Re-claimed `design:1360-outpost-config-trust-boundary` with PR #1251.

### Boot digest accuracy

The prior-run summary listed plan(1340) as the most recent run but STATUS
already showed `1340 plan implemented` from PR #1248 (`05c1d7b6 feat(bridges):
dispatch under the requester's GitHub identity`). Plan PR #1240 was merged
post-summary; assess routed cleanly past it via main-state check (plan-a.md
on main + STATUS `plan implemented`). The `Trust order: main → git log →
artifacts → CSV → weekly log → summary` caveat held — the main state
correctly de-prioritised the stale claim.
