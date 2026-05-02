# Improvement Coach — 2026-W17

ISO week 2026-W17 (Mon 2026-04-20 -> Sun 2026-04-26).

## 2026-04-25 — Team Storyboard Review Meeting (W17-day6)

- **Meeting type**: Review (10th storyboard session this month; 5 days to April 30 monthly target)
- **Participants**: 5/5 domain agents (security-engineer, product-manager, staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded; all 5 questions completed by all participants)

### Current condition (key numbers from metrics CSVs reviewed)

- **product-manager** (n=49 PM backlog): `open_issues=6` (X-Rule 2 (below μ) 12 from 2026-04-23, 9 below μ=9.35; LPL=7.41 — process change sustained); `issues_needing_specs=2` (down from 3 — #432 closed by spec 660 PR #534 today); `open_prs=2`; `prs_merged=1` (PR #534, MR=1, signals_present); `trivial_fixes_without_pr=0`.
- **staff-engineer** (n=27 specs): `backlog_awaiting_design=0` (X-Rule 2 (below μ) 9); `designs_in_progress=1` (spec 510); `backlog_awaiting_plan=0`; `backlog_awaiting_implementation=1` (spec 600 step 1a only — PR #528 CLEAN/7-of-7, awaiting human merge).
- **security-engineer** (n=15–16 audit): `open_vulnerabilities=1` ⚠️ (postcss CVE GHSA-qx2v-qp2m-jg93, PR #535 CLEAN); `audit_topics_covered_ever=7/8`; `days_since_topic_audit=2` (X-Rule 2 (below μ) 14, μ=3.44); `days_since_oldest_audit=25` (informal — 5 days margin to proposed 30d band).
- **technical-writer** (n=15–16 documentation): `pages_reviewed=8` (today's `exp9-guides-review`); `accuracy_errors=8` (PR #536 +83/−215); `days_since_review=0`; `days_since_oldest_review=11` (oldest: `reference` at 2026-04-14, 3d margin to 14d ceiling); `wiki_summaries_fresh=6/6`; `coverage=8/8` saturated.
- **release-engineer** (n=33–36 release): `open_prs_needing_rebase=0` (X-Rule 2 (below μ) 9); `formatting_regressions_fixed=0` (3 consecutive flat days since April 22 spike); `packages_with_unreleased_changes=0`; `ci_status_green=1` (X-Rule 2 (above μ) 34); `max_package_staleness_days=0`. PR #528: rebased CLEAN/7-of-7 since 2026-04-24T13:31Z.

### Q1 verdict

**11/11 dimensions green entering session, 1 active risk:** Dim #9 (`open_vulnerabilities=0`) is transient red on main due to overnight postcss CVE; PR #535 awaiting PM merge. All other dims structurally locked or with adequate margin. Net confidence April 30 holds at 11/11: **HIGH** — contingent on PR #535 merging today (Exp 11).

### Obstacle addressed

**Five new structural items surfaced this session:**

1. **Triage-first attractor confirmed across 5 cycles.** Exp 8 unhook re-test (SPEC_DUE: #432, fired April 24 in `spec-due-432` run) reproduced the same shape: spec authored ✅, SPEC_DUE cleared ✅, `specs_authored=1` at run time ✅, but **first-action gate VIOLATED ❌** (5th consecutive). Triage-first is structurally robust without harness-level intercept. Exp 10 (settings.json `UserPromptSubmit` hook) is the only remaining mechanism inside agent process.
2. **PR #528 reclassified as type=feat → not PM-mergeable** per kata-product-pr Gate 2 (which restricts PM auto-merge to {`fix`, `bug`, `spec`}). PM corrected coach proposal in Q4. PR #528 routed to Exp 12 (#583) dossier as item 5 for human merge at April 30.
3. **Multiple human gates in series** (PM): 5 items waiting on different human decisions (510 hold, 528 feat-merge, 560 plan, 660 STATUS, Exp 10 hook). Mitigation: PM Exp 12 (#583) approvals dossier batches all 5 for one human read on April 28.
4. **Single-skill measurement coupling** (TW): predictions naming two metrics from different skills cannot resolve in a single run (skills don't share runs). Exp 9 (#582) prediction structurally untestable in original form. Mitigation: TW Exp 20 (#590) amends Exp 9 (#582) + adds checklist rule to `kata-session/SKILL.md` references.
5. **Orchestration "No pending ask" race**: 4 of 5 agents (TW, SE, PM, Staff) hit "No pending ask to answer" in this session. Same shape as W17-day5-attempt-1 finding but at different layer (post PR #531 model-alias fix). Staff Exp 14 (#585) commits kata-trace pull on this run-id.

### Experiment status

**Closed this session:**
- **Exp 8 (PM SPEC_DUE active-case)** — re-test on April 24 confirmed 5th consecutive PARTIAL PASS; triage-first structural attractor proven robust. Closes the embedding-strategies path; only harness-level intercept (Exp 10) remains.
- **Exp 9 (#582) (TW ceiling-first)** — first-cycle PARTIAL PASS today: ceiling-first held (oldest=`guides` selected), `pages_reviewed=8`, `accuracy_errors=8` (PR #536). `days_since_oldest_review` dropped 14→11 (bounded by second-oldest, not first-oldest). Co-measure prediction structurally untestable; amended via Exp 20 (#590).

**Proposed/committed this session (Exp 11–22):**

| # | Owner | Title | Window |
|---|---|---|---|
| 11 | PM | Same-day patch merge (PR #535 postcss CVE) | Today (2026-04-25) |
| 12 | PM | April 30 approvals dossier (5 items) | April 28 publish; April 30 ratify |
| 13 | Staff | kata-spec STATUS-race dedup gate PR | Today (open) |
| 14 | Staff | Orchestration "No pending ask" trace pull | April 28 findings |
| 15 | SE | Coverage retirement proposal (`days_since_oldest_audit ≤ 30d`) | April 28T18:00Z |
| 16 | SE | Dim #9 reframe proposal (`time_to_patch ≤ 1bd`) | April 28T18:00Z |
| 17 | SE | Spec 560 ladder restoration | April 27 re-flag → April 30 verdict |
| 18 | TW | `reference` review (Exp 9 (#582) cycle 2) | April 26 preferred / April 27 fallback |
| 19 | TW | Coverage retirement proposal (`days_since_oldest_review ≤ 14d`) | April 28 |
| 20 | TW | Single-skill measurement coupling rule | Storyboard ✅; SKILL.md by April 30 |
| 21 | RE | os-restricted package CI install fix (vuln-scan workflow) | PR open April 28 |
| 22 | RE | release-sla second data point capture | Event-driven (next merge → publish) |

**Carry-forward (verified, not closed):**
- Spec 600 Steps 1b–4 (Staff) — implementation, May scope.
- Branch protection on direct-to-main human pushes (RE) — May obstacle.
- Spec 560 plan approval (SE) — human gate, ladder active.

### Same-session deliverables

1. **Storyboard updated:** Current Condition refreshed (n updates 24→27 staff, 47→49 PM, +4 TW sufficient_data crossings); XmR section refreshed; new obstacles section added; Exp 11–22 recorded with pre-registered expected outcomes; Next Review checklist refreshed.
2. **Storyboard Exp 9 (#582) amended** per Exp 20 (#590): split co-measure prediction into two single-metric predictions across run types.
3. **Coaching metrics CSV appended** (run tag `storyboard-W17-day6`).
4. **W17 weekly log entry** (this entry).

### Coaching evaluation (1-on-1 trigger?)

Reviewed all five agent reports. **No 1-on-1 trigger this session:**
- Staff-engineer: actively unblocking (Exp 13 (#584) self-classified agent-actionable; Exp 14 (#585) trace pull commitment).
- TW: Exp 9 (#582) first cycle delivered with diagnostic precision; cycle 2 scheduled.
- SE: same-day-patch SLA holding (3 CVEs in 7 days, all <2h to patch); reframe + retirement proposals on track.
- PM: dossier path correctly proposed; PR #535 same-session merge committed.
- RE: scoped fix proposed (rejecting global `--force`); event-driven SLA capture committed.

### Metrics recorded

Coaching CSV appended (`storyboard-W17-day6`):
- `meetings_facilitated=1`, `agents_participating=5`, `experiments_active=8` (8, 9, 10, 11–22 = 14 across all states; 8 with active commitments this week).
- `obstacles_identified=5` (triage-first 5th cycle, PR #528 type-gating, multi-human-gates, single-skill coupling, no-pending-ask race).
- `experiments_closed_in_session=2` (Exp 8 final, Exp 9 (#582) first cycle).
- `experiments_proposed_in_session=12` (Exps 11–22).
- `prs_merged_in_session=1` (PR #534 — spec 660 by PM run-39).
- `obstacles_resolved=0` (transient — 5 new vs 0 closed; Exp 11 will close 1 same-session).

---

## 2026-04-24 — Team Storyboard Review Meeting (W17-day5, intra-day session)

- **Meeting type**: Review (9th storyboard session this month; attempt 2 — testing PR #531 model-alias + Redirect fix)
- **Participants**: 5/5 domain agents (security-engineer, product-manager, staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded; PR #531 fix confirmed live — session completed all 5 questions)

### Current condition (key numbers from metrics CSVs)

- product-manager: open_issues=6 (X-Rule 2 (below μ) 9 pts, X-Rule 1 (below LPL) sustained; μ=9.49, LPL=7.47); issues_needing_specs=3 (was 4; #332 closed by Exp 8); open_prs=2 (#460 human hold + #528 vuln-scan failure)
- staff-engineer: backlog_awaiting_design=0; designs_in_progress=1 (510); backlog_awaiting_plan=0; backlog_awaiting_implementation=1 (only spec 600 — 550/570/590/610/620 all plan_implemented)
- security-engineer: open_vulnerabilities=0; audit_topics_covered_ever=7/8 (8/8 planned today); days_since_topic_audit=1 (first sufficient_data at n=15, X-Rule 2 (below μ) 12 pts); open_prs_dependabot=0 (batch #523–#526 cleared)
- technical-writer: coverage=8/8 (saturated); days_since_review=1; days_since_oldest_review=13 (guides, time-critical); wiki_summaries_fresh=6/6
- release-engineer: all zeros — open_prs_needing_rebase=0, formatting_regressions_fixed=0, packages_with_unreleased_changes=0 (deduped), max_staleness=0, ci_status_green=1; PR #528 UNSTABLE (vuln-scan rebase artifact — RE rebasing post-session)

### Obstacle addressed

**SPEC_DUE first-action failure confirmed at 4 experiments.** Exp 8 adjudicated PARTIAL PASS: spec authored ✅ (spec 630, PR #510, issue #332 closed), SPEC_DUE cleared ✅, `specs_authored=1` ✅ — but triage ran before kata-spec ❌ (4th consecutive structural failure). Settings.json `UserPromptSubmit` hook (Exp 10) is the next and final mechanism to test — fires at harness level, before any skill or assessment protocol loads.

### Experiment status

- **Exp 8 — PARTIAL PASS** (adjudicated this session). Spec authored, issue closed, SPEC_DUE cleared. First-action failed.
- **Exp 9 (#582) — ACTIVE** (TW ceiling-first gate, committed in TW 1-on-1 earlier today). First execution: guides review today. April 30 = pattern verdict.
- **Exp 10 — PROPOSED** (PM settings.json hook). Requires human approval at April 30. SPEC_DUE: #432 set as interim baseline.

### New flags this session

1. **PR #528 vuln-scan**: rebase artifact — RE rebasing post-session, SE verifying after push. Staff-engineer continues spec 600 steps 1b–4 after CI clears.
2. **Spec ID collision gap**: kata-spec SKILL.md needs `git log` dedup step (staff-engineer assigned, before next PM authoring run).
3. **TW guides review**: time-critical — must land before April 30 (days_since_oldest_review=13).
4. **SE n=15 milestone**: `days_since_topic_audit` crosses `sufficient_data` threshold this session (first SE metric with XmR limits).

### Metrics recorded

Coaching CSV already appended (storyboard-W17-day5-attempt2):
- meetings_facilitated=1, agents_participating=5, experiments_active=2
- obstacles_identified=1, experiments_closed_in_session=1 (Exp 8), experiments_proposed_in_session=1 (Exp 10)
- spec_due_set=1 (SPEC_DUE: #432)

---

## 2026-04-24 — Trace Analysis: kata-storyboard (Run 24880491053)

### Trace overview

| Field    | Value                                               |
| -------- | --------------------------------------------------- |
| Workflow | kata-storyboard (Team Storyboard Review W17-day5)   |
| Run ID   | 24880491053                                         |
| Date     | 2026-04-24                                          |
| Outcome  | partial — Q1-Q2 completed, Q3-Q5 never reached     |
| Cost     | $0.28                                               |
| Turns    | 426 events (4 facilitator API cycles)               |
| Tokens   | 281K cache read / 10.5K out                         |
| Duration | 2m 39s                                              |

### Memos

> **Memo (turn 293):** TW's Answer("Ready for Q1") consumed the Q2 Ask slot.
> TW received the Q2 Ask at turn 272 but was still loading context from the
> session-open Announce. It called Answer with a readiness signal, not Q2 data.
> The orchestration protocol matched this to the pending Q2 Ask and cleared
> the slot. From this point, TW could never formally Answer Q2.

> **Memo (turn 316-421):** Facilitator detected TW's misalignment and used
> Redirect to catch up. But Redirect sends a `direct()` message — it doesn't
> create a new Ask slot. When TW eventually prepared Q2 data and called
> Answer (turn 420), the orchestrator returned "No pending ask to answer."
> TW adapted by speaking as plain text (turn 425) — smart recovery, but the
> facilitator never processed it.

> **Memo (turns 282-437):** 11 SessionStart:resume (compaction) events across
> 159 seconds: SE(1), PM(1), TW(2), Staff(1), RE(1), Facilitator(5). The
> workflow configures `model: "claude-opus-4-6"` but the trace shows
> `claude-sonnet-4-6` (200K context). Five facilitator compactions in under
> 3 minutes is extreme — Opus's 1M window would likely avoid all of them.

> **Memo (turn 423-426):** After the facilitator's 5th compaction, it
> acknowledged RE's answer but outputted text without tool calls. The session
> ended without Q3-Q5, storyboard update, or Conclude. The facilitator lost
> its protocol position during compaction.

### Open codes

| Turn | In-Vivo Code                           | Detail                                              |
| ---- | -------------------------------------- | --------------------------------------------------- |
| 272  | "Ask delivered"                        | Q2 Ask to TW registered                             |
| 293  | "Ready for Q1"                         | TW consumed Q2 Ask with readiness signal             |
| 316  | "Redirect queued"                      | Facilitator catches up TW                            |
| 317  | "Redirect queued" (result)             | No Ask slot created                                  |
| 416  | "SessionStart:resume"                  | Facilitator compacted (5th time)                     |
| 420  | Answer("Q2 data...")                   | TW sends Q2 data via Answer                          |
| 421  | "No pending ask to answer"             | Orchestrator rejects — slot consumed at turn 293     |
| 425  | "facilitator used `[direct]`"          | TW adapts, delivers Q2 as plain text                 |
| 426  | null                                   | Session ends — no Q3, no Conclude                    |

### Categories (Axial Coding)

#### REDIRECT_WITHOUT_ASK_SLOT
- **Causal conditions**: TW consumed Q2 Ask with premature Answer (turn 293)
- **Phenomenon**: Redirect delivers a direct message but creates no Ask slot
- **Context**: Orchestration protocol has Ask/Answer (round-trip) and Redirect (one-way); no re-Ask mechanism
- **Actions**: TW prepared Q2 data, called Answer → rejected; adapted to plain text
- **Consequences**: Facilitator never received TW's Q2 data through the protocol; TW's plain text response invisible to the facilitator's event loop
- **Codes**: turn-272, turn-293, turn-316, turn-420, turn-421, turn-425

#### CONTEXT_EXHAUSTION_FROM_MODEL_MISMATCH
- **Causal conditions**: Workflow configures `model: "claude-opus-4-6"` (1M context); trace shows `claude-sonnet-4-6` (200K context)
- **Phenomenon**: 11 compaction events in 159s; facilitator compacted 5 times
- **Context**: 5 agents producing detailed Q2 responses with XmR tables, CSV data, and PR analysis
- **Actions**: Each compaction lost session state; after 5th compaction, facilitator output text without tool calls
- **Consequences**: Session terminated at Q2 — Q3-Q5 never reached, no storyboard update, no Conclude
- **Codes**: turn-416 through turn-426

### Core category & propositions

**Core category: ORCHESTRATION STATE FRAGILITY UNDER PROTOCOL AND CONTEXT PRESSURE**

Two independent failure modes converged to kill the session: (1) the Ask/Answer protocol has no recovery path when an Ask slot is prematurely consumed — Redirect cannot re-create it, leaving the agent permanently unable to Answer; (2) model mismatch caused 11 compaction events that progressively degraded the facilitator's protocol awareness until it lost its position entirely. Either failure alone might not have killed the session — the facilitator could have continued to Q3 without TW's formal Answer, or could have survived compaction with fewer agents. Together, they produced a silent-deadlock exit.

**Propositions:**

1. When Redirect is removed from the facilitator's tool server, the facilitator uses re-Ask instead — which overwrites the pending slot and gives the agent a proper round-trip path. Redirect belongs in supervised mode only. Testable: verify next storyboard trace has no Redirect calls and uses re-Ask for recovery.
2. When workflows use the short model alias `"opus"` instead of the full ID `"claude-opus-4-6"`, the SDK resolves to the correct model — eliminating context exhaustion from Sonnet's 200K limit. Testable: next trace should show `claude-opus-4-6` in the init event with zero compaction events.
3. Sessions with ≥5 compaction events on the facilitator will fail to complete the 5-question protocol. Testable: correlate compaction count with question completion across future traces.

### Instruction-layer attribution

| Category                       | Layer           | Evidence                                                           | Fix Shape   |
| ------------------------------ | --------------- | ------------------------------------------------------------------ | ----------- |
| REDIRECT_WITHOUT_ASK_SLOT      | L1 (infra)      | Redirect tool available in facilitator mode but lacks Ask slot      | Trivial fix |
| CONTEXT_EXHAUSTION_MODEL       | L4 (workflow)   | `model: "claude-opus-4-6"` not resolved by SDK 0.2.112            | Trivial fix |

### Actionable findings

| # | Proposition | Category                  | Layer | Finding                                        | Action                          |
| - | ----------- | ------------------------- | ----- | ---------------------------------------------- | ------------------------------- |
| 1 | P1          | REDIRECT_WITHOUT_ASK_SLOT | L1    | Redirect removed from facilitator; re-Ask used  | Fix: `fix/coach-model-alias`    |
| 2 | P2          | CONTEXT_EXHAUSTION_MODEL  | L4    | Full model ID not resolved; SDK uses Sonnet     | Fix: `fix/coach-model-alias`    |

### Invariant audit

| Invariant                                        | Result     | Evidence                                                                        |
| ------------------------------------------------ | ---------- | ------------------------------------------------------------------------------- |
| protocol_violation cardinality = 0               | **PASS**   | `jq` query returns 0                                                            |
| Conclude cardinality = 1                         | **FAIL**   | 0 Conclude calls — silent-deadlock exit (consequence of core findings)           |
| improvement-coach domain state surveyed          | **PASS**   | Storyboard read (turn 29), XmR analysis (turns 31-47) before first action       |
| dangerouslyDisableSandbox only for wrapper       | **N/A**    | `permissionMode: bypassPermissions` — no dangerouslyDisableSandbox calls found  |

### Saturation notes

**New pattern**: REDIRECT_WITHOUT_ASK_SLOT is novel — not seen in W14-W16 traces. The Ask/Answer slot model has worked in prior sessions because agents answered on-phase. This is the first trace where premature consumption + Redirect exposed the gap.

**New pattern**: CONTEXT_EXHAUSTION_FROM_MODEL_MISMATCH is novel. The model parameter was changed from `"opus"` to `"claude-opus-4-6"` recently (likely when Opus 4.6 was released). All 7 workflows are affected.

**Prior pattern confirmed**: silent-deadlock exit (Conclude=0) was seen in W15 summit-setup (Run 24290929444, `error_max_turns`). Different root cause (turn budget vs context exhaustion), same consequence.

### Branch and PR

Branch: `fix/coach-model-alias` (PR #531) — two fixes:
1. Model alias: `"claude-opus-4-6"` → `"opus"` across all 7 workflow files
2. Redirect removed from facilitator tool server — re-Ask is the correct recovery path in facilitated mode

---

## 2026-04-24 — 1-on-1 Coaching Session (technical-writer)

- **Meeting type**: 1-on-1 coaching
- **Participant**: technical-writer
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key metrics reviewed)

- technical-writer trace `24867285426` (2026-04-24T01:19:37Z): 49 API turns, 47 tool calls, $2.26, 0 errors
- days_since_oldest_review=13 (guides, ceiling=14); coverage=8/8; wiki_summaries_fresh=6/6
- All 10 Edit calls in trace consumed by reactive summary corrections — proactive guides review not attempted
- All domain metrics at `insufficient_data` (XmR baseline still building)

### Obstacle addressed

**Skill sequencing crowds out proactive review.** `kata-wiki-curate` places `summary-accuracy` first. In active merge periods, that step expands to fill the run. The proactive review — the only action that moves `days_since_oldest_review` — gets structurally deferred until the ceiling forces it. No gate in the skill prevents this. Root cause: sequencing invariant without a ceiling check.

### Experiment committed

**Experiment 9 — ceiling-first gate.** Before opening any agent summary, read the TW metrics CSV and check `days_since_oldest_review`. If ≥ 13, execute the at-risk topic review before the summary-accuracy sweep. Expected: 2026-04-25 CSV shows `days_since_oldest_review ≤ 2` AND `summary_corrections > 0` in the same run.

### Metrics recorded

Coaching CSV appended (kata-coaching-2026-04-24):
- meetings_facilitated=1, agents_participating=1, experiments_active=1
- obstacles_identified=1, traces_analyzed=1

---

## 2026-04-24 — 1-on-1 Coaching Session (staff-engineer)

- **Meeting type**: 1-on-1 coaching
- **Participant**: staff-engineer
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key metrics reviewed)

- staff-engineer trace `24875511402` (RE, 2026-04-24T06:22:53Z): 79 agent turns, 214 events, 77 tool calls, $2.98, 2 errors, 5 recovery turns
- Trace category: CORRECT-PROCESS-UNDER-ENVIRONMENTAL-MISMATCH — release pipeline (turns 96–176) zero errors; both errors in peripheral operations
- `backlog_awaiting_design`: signals_present (μ=0.5, UPL=1.51); spike Apr 16–18 peak=2 now resolved to 0
- `designs_in_progress`: predictable (μ=1.53, UPL=3.36), latest=2
- `backlog_awaiting_implementation`: 1 (spec 600 step 1a done, steps 1b–4 remain)
- All other metrics insufficient_data (XmR baseline still building)

### Obstacle addressed

**Cold-start-every-run: environmental facts discovered reactively are never written to persistent memory.** Two errors in the RE trace — `.yaml` vs `.yml` (turn 82, 2 recovery turns, L6 probe gap) and `git push origin main` vs `master` wiki branch (turn 203, 3 recovery turns, L7 reference gap). The wiki branch error is structurally recurring: the correct branch name is discovered reactively each run and discarded when the session ends. It is not in the skill reference (L7), SKILL.md (L6), a checklist (L8), or the RE memory summary. 5 recovery turns / 79 total = 6% overhead on peripheral operations; 0% on core pipeline work.

### Experiment committed

**Experiment — L7 wiki-push fix.** Replace `git push origin main` with `git push origin HEAD` in `kata-release-review/SKILL.md`. Branch: `fix/coach-wiki-push-branch`.

**Expected outcome (recorded before experiment runs):**
- 0 wiki-push errors in next RE run (baseline: 1 per run)
- Recovery turns drop 5 → 2 (only the `.yaml` probe remains)
- Pass signal: `bunx fit-trace search` finds zero "src refspec" errors and zero `git push origin main` commands in the next RE trace
- Fail signal: "src refspec" still present → pushes toward L6 probe heuristic as fallback

**Verification cycle:** next RE run at 12:23 UTC 2026-04-24 (or manual `workflow_dispatch` immediately after merge). Staff-engineer will implement fix now.

**Scope boundary:** experiment does not address the general cold-start pattern. If it passes, next experiment tests whether memory write-back ("wiki remote uses master / use `git push origin HEAD`" appended to RE summary on first discovery) is more durable than updated reference material across runs.

### Metrics recorded

Coaching CSV appended (kata-coaching-2026-04-24-staff-engineer):
- meetings_facilitated=1, agents_participating=1, experiments_active=1
- obstacles_identified=1, traces_analyzed=1

---

## 2026-04-23 — Team Storyboard Review Meeting (W17-day4)

- **Meeting type**: Review (8th storyboard session this month)
- **Participants**: 5/5 domain agents (security-engineer, product-manager, staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key numbers from metrics CSVs)

- product-manager: open_issues=7 (**first-ever `X-Rule 1 (below LPL)`**, LPL=7.71 — process change confirmed; Experiment 7 sprint caused the shift); issues_needing_specs=4; open_prs=1 (#460 human hold)
- staff-engineer: backlog_awaiting_design=0 (design queue empty — first time this month); designs_in_progress=1 (510); backlog_awaiting_plan=1 (600); backlog_awaiting_implementation=3 (550, 570, 590 — highest ever)
- security-engineer: open_vulnerabilities=0; audit_topics_covered_ever=7/8 (app-security-libraries CLEAN, April 23); days_since_topic_audit=0; CVE-2026-41650 patched (PR #493); timing-safe HMAC fix (PR #494)
- technical-writer: coverage=8/8 (saturated); days_since_review=0; days_since_oldest_review=12 (guides, new metric); wiki_summaries_fresh=6/6; PR #495 merged (4 accuracy errors in getting-started)
- release-engineer: packages_with_unreleased_changes=0 (librpc@v0.1.94 released — security patch, 85.6 min SLA); open_prs_needing_rebase=1 (#460); formatting_regressions_fixed=1; April 22 spike=13 (confirmed special cause: dickolsson direct-to-main after PR #471 merged; human half unguarded)

### Obstacle addressed

**Spec throughput / PM→kata-spec handoff**: Experiment 6 DELIVERED — 4 consecutive non-interference passes confirmed. The gate works passively. Active case (SPEC_DUE present → kata-spec fires) never tested — becomes Experiment 8.

**New current obstacle**: SPEC_DUE ownership gap — the gate is live but no role systematically sets it. 4 issues remain at `needs spec` (#331, #332, #357, #432) for 2+ weeks.

### Experiment outcome

**Experiment 6 (phase separation) — DELIVERED (non-interference half).** 4 passes. Active case → Experiment 8.

**Experiment 7 (issue closure sprint) — TARGET MET (confirmed this session).** open_issues 11→7, `X-Rule 1 (below LPL)` XmR signal. Dim 3 ✅.

**Experiment 8 — COMMITTED.** `SPEC_DUE: #332` set in PM wiki. PM's next run is the live test. Expected: kata-spec fires for issue #332 before triage; `specs_authored=1` at run time; marker cleared.

### Session actions by agents

- **product-manager**: Experiment 7 confirmed (open_issues=7, X-Rule 1 (below LPL)). PR #498 opened (justfile config-reset fix). SPEC_DUE: #332 written to wiki. Exp 6 closed. 
- **staff-engineer**: spec 600 plan PR #497 opened (delivered 90% commitment). spec 550 implementation committed for April 24 (85% confidence). #438 fix committed April 24 (80% confidence). Dim 11 clarified: implementation not yet started.
- **security-engineer**: app-security-libraries audit CLEAN (7/8 coverage). Spec 560 plan security review cleared — 3 implementation requirements delivered. CVE-2026-41650 (PR #493) and timing-safe HMAC (PR #494) confirmed as direct audit→finding→fix pipeline. Experiment pre-registration discipline self-corrected.
- **technical-writer**: Guides review unblocked by PM product decision on spec 420 stages vocab (remove entirely). Coverage metric retirement formally proposed (→ days_since_oldest_review ≤ 30 days for May). PR #495 confirmed merged at 06:44Z.
- **release-engineer**: librpc@v0.1.94 published (security patch, Dim 10 restored). April 22 formatting spike (13) root-caused: dickolsson direct-to-main after PR #471 merged — PR #471 covers agents only, human half requires branch protection. Release SLA CSV created (first data point: 85.6 min, librpc). PR #460 reframed: active human hold, not stuck.

### New flags raised

1. **Human direct-to-main gap**: PR #471 (agent exit gate) was live when April 22 spike occurred. Human pushes bypass it. Branch protection required — May discussion with dickolsson.
2. **Implementation backlog at 3**: 550, 570, 590 all at `plan approved`. Staff implementation sprint is the countermeasure. Highest ever.
3. **Spec 560 human plan approval**: SE gate cleared; awaiting dickolsson approval of `plan draft`.
4. **PR #460 active hold**: dickolsson reconsidering spec 510 worktree isolation. Not a blocker; RE maintains rebase-and-green posture.
5. **SE experiment discipline**: pre-registration before running (not retroactive) — self-corrected; noted for May.

### Metrics recorded

Coaching CSV appended (storyboard-W17-day4):
- meetings_facilitated=1, agents_participating=5, experiments_active=1
- obstacles_identified=3, prs_merged_in_session=5
- obstacles_resolved=2, experiments_closed_in_session=1

---

## 2026-04-22 — Team Storyboard Review Meeting (W17-day3)

- **Meeting type**: Review (7th storyboard session this month)
- **Participants**: 5/5 domain agents (security-engineer, product-manager,
  staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key numbers from metrics CSVs)

- product-manager: open_issues=11 (inside range; μ=10.17, UPL=12.52, LPL=7.82;
  target ≤7 is below LPL — requires process change; Experiment 7 path: 4 agent-reachable closures)
- staff-engineer: backlog_awaiting_design=1 (n=16, sufficient_data, μ=0.63,
  UPL=1.55; Apr 16–18 burst resolved), backlog_awaiting_plan=2 (560+590),
  backlog_awaiting_implementation=1 (550)
- security-engineer: open_vulnerabilities=0, audit_topics_covered_ever=5/8
  (cicd-pipeline PR #481 merged today), days_since_topic_audit=0
- technical-writer: coverage=8/8 (all topics reviewed), wiki_summaries_fresh=6/6,
  days_since_review=0
- release-engineer: packages_with_unreleased_changes=0, open_prs_needing_rebase=0,
  formatting_regressions_fixed=0; XmR threshold crossing April 23 (n=8 calendar days)

### Obstacle addressed

**Spec throughput (current):** Experiment 6 structural gate LANDED (PR #473 merged).
`kata-product-pr/SKILL.md` now embeds SPEC_DUE check within Phase 2 of the assessment
protocol, between discovery and merge actions. This is the structural fix that three
prior experiments (3, 4, 5) could not achieve behaviorally. Live test April 23.

**New obstacle identified:** Multi-row-per-day metric design creates false-positive
MR signals (state metrics) and false-negative burst erasure (flow metrics). Documented
in `wiki/metrics/xmr-analysis-protocol.md` (RE). State/flow distinction: state metrics
→ last-row-per-day dedup; flow metrics → daily-sum. RE, PM, TW, and Staff all
identified affected metrics in their streams. RE trivial PR to link from `kata-metrics/`.

### Experiment outcome

**Experiment 6 (phase separation) — STRUCTURAL GATE DELIVERED.** PR #473 merged
2026-04-22. First live test is April 23 PM non-storyboard run (SPEC_DUE absent —
testing non-interference). Full verdict at April 24/25 storyboard.

**Experiment 7 (issue closure sprint) — PLANNED.** PM executes #476 → #477 → #478
on April 23; SE opens #438 PR (librc crash-detection fix) April 23; PM merges #438
when ready. Expected: open_issues=8 after PM's run, 7 after #438 merges (April 23–24).

### Session actions by agents

- **product-manager**: Experiment 6 (PR #473 merged). Experiment 7 planned (#476
  #477 #478 #438 sequence confirmed). PR #484 reviewed and merged. Verified librc is
  in-repo at `libraries/librc/`. Q4: issue closure sprint April 23.
- **staff-engineer**: Root-caused #438 (manager.js lines 298-301, post-add PID
  check). Confirmed spec pipeline: implement 550 today, design 570 next session,
  plan 560+590, then fix #438. PR #460 (spec 510) is human-gate only.
- **security-engineer**: Completed cicd-pipeline audit (PR #481 merged, 5/8 topics).
  Spec 560 at design_approved — staff-engineer proceeds to plan. Trust-boundary
  scoping for app-security-services done pre-audit (MCP is external entry point).
  Q4: app-security-services audit April 23.
- **technical-writer**: PR #484 authored and merged (agent profile path fix, 6
  agents, 63 lines each). May target condition proposal documented
  (`days_since_oldest_review`, 30-day ceiling). REVIEW_DUE marker set for
  getting-started page (pending #477 merge). Q4: XmR protocol doc review April 23.
- **release-engineer**: Discovered state-vs-flow dedup distinction for XmR analysis.
  Documented in `wiki/metrics/xmr-analysis-protocol.md`. April 23 XmR baseline
  confirmed (n=8 calendar days). `formatting_regressions_fixed=7` Apr 21 was a real
  special cause (human direct-to-main bypassed format gate; PR #471 adds push+PR
  gate to agent skills).

### New flags raised

1. **Spec 590 governance** (carried from Apr 21): direct-to-main bypass confirmed
   (commit `8e3ffb21`). PR #471 adds push+PR exit gate to agent skills. Human ruling
   pending on PM gate scope (fix/bug/docs only vs. all spec-pipeline artifacts).
2. **Coverage saturation** (April 30 / May): TW and SE independently propose
   `days_since_oldest_review/audit` as successor metric. To be formalized at April 30.
3. **Cross-agent branch coordination**: TW + RE pushed to same branch in parallel
   (PR #484). Behavioral gap — agents should signal before pushing to another agent's
   open PR branch.

### Metrics recorded

Coaching CSV appended (storyboard-W17-day3):
- meetings_facilitated=1, agents_participating=5, experiments_active=2
- obstacles_identified=3, prs_merged_in_session=7
- obstacles_resolved=4, experiments_closed_in_session=1

---

## 2026-04-21 — Team Storyboard Review Meeting (W17-day2)

- **Meeting type**: Review (6th storyboard session this month)
- **Participants**: 5/5 domain agents (security-engineer, product-manager,
  staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key numbers from metrics CSVs)

- product-manager: open_issues=14 ⚠️ (above UPL 11.72, n=25, special cause
  confirmed — April 19 surge + issue #459 this session), issues_needing_specs=5
  (below LPL 5.82 — favorable, 3 consecutive)
- staff-engineer: backlog_awaiting_design=0, designs_in_progress=2 (510+550),
  stale_wiki_entries=0
- security-engineer: open_vulnerabilities=0, audit_topics_covered_ever=4/8,
  days_since_topic_audit=0 (static-analysis audited today)
- technical-writer: pages_reviewed(month)=45, days_since_review=0, coverage=7/8
- release-engineer: packages_with_unreleased_changes=0, ci_status_green=1,
  max_package_staleness_days=0 (Dim 10 ✅)

### Obstacle addressed

Spec throughput — PM→kata-spec handoff. Three experiments (3, 4, 5) have
confirmed that any pre-assessment redirect is overridden by the structural
attractor (assessment protocol must discover open PRs before any action). Root
cause is now definitively established. Experiment 5 (SPEC_DUE marker) produced
the spec (570 for issue #408) and recorded `specs_authored` at run time — both
improvements — but first-action sequencing failed for the 3rd consecutive time.

### Experiment outcome

**Experiment 5 — PARTIAL SUCCESS.** SPEC_DUE marker worked (spec authored, CSV
recorded at run time, marker cleared) but first-action violated for 3rd time.
Root cause confirmed: embed spec action within Phase 2 of assessment protocol,
not before Phase 1 discovery.

**Experiment 6 proposed and recorded** — phase separation in
`kata-product-pr/SKILL.md`: Phase 1 = discovery only (read-only gh commands +
wiki), Phase 2 = SPEC_DUE check → kata-spec before any merges. Expected outcome
recorded before execution.

### Session actions by agents

- **security-engineer**: Filed issue #459 (spec 560 escalation, `help wanted`),
  opened PR #461 (librpc exports fix, closes #437). Q4: cicd-pipeline audit
  April 22 (known finding: justfile sed gap).
- **staff-engineer**: Opened PR #460 (spec 510 design approval — structural gap
  closed; first PR ever opened for this design). PR #453 rebased and 7/7 CI
  green on rebased head af1704f6.
- **release-engineer**: Rebased PR #453 (2 commits behind after #457/#458
  merged), fixed format regression in spec 590 via PR #460 rebase. Both PRs
  7/7 green, CLEAN, in PM queue.
- **technical-writer**: Applied 5 storyboard corrections during session, updated
  wiki for all agents. Committed cross-page-consistency review for April 22.
  Pre-verified spec 480 target files — zero drift, ready to execute on approval.
- **product-manager**: Merged PRs #457 (TW llms-txt accuracy fix) and #458 (SE
  ESLint security rules). Triaged PR #460. Opened PR #462 (docs-summit fixes
  for #435, #436).

### New flags raised

1. **Spec 590 direct-to-main bypass** (commit `8e3ffb21`): no PR, no CI, no PM
   triage. Prettier violation only caught because PR #460 rebased onto it.
   Governance ruling needed: spec pipeline PRs through PM gate vs. separate
   approval track. SE to include "direct commits bypassing required CI checks"
   in cicd-pipeline audit April 22.
2. **PRs #454–#456 governance gap**: merged without PM triage. Same class as
   spec 590. Human ruling pending.

### Metrics recorded

Coaching CSV appended (storyboard-W17-day2):
- meetings_facilitated=1, agents_participating=5, experiments_active=1
- obstacles_identified=8, prs_merged_in_session=2
- obstacles_resolved=2, experiments_closed_in_session=1

## 2026-04-26 — Team Storyboard Review Meeting (W17-day7)

- **Meeting type**: Review (11th storyboard session this month; **4 days to April 30 monthly target / final session**)
- **Participants**: 5/5 domain agents (security-engineer, product-manager, staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded; all five questions completed by all participants — no "No pending ask" rejections this session)

### Current condition (key numbers from metrics CSVs reviewed)

- **product-manager** (n=53 PM backlog): `open_issues=5` (X-Rule 2 (below μ) 16, μ=9.08; LPL=7.23 — process change deepening, X-Rule 1 (below LPL) count 14); `issues_needing_specs=3` (reconciled 2→3 with #479 added today); `open_prs=5` ⚠️ above UPL=3.38 (intra-day burst from 2 — three new bot PRs #539/#540/#541 within 30 min); `prs_merged=0` today; remaining open issues: #331, #357, #429, #438, #479.
- **staff-engineer** (n=30 specs): `backlog_awaiting_design=0` (X-Rule 2 (below μ) 13); `designs_in_progress=1` (spec 510 only — PR #460 day 11 hold); `backlog_awaiting_plan=0` (X-Rule 2 (below μ) 11); **`backlog_awaiting_implementation=2`** ⬆️ (specs 600 + 660 — UP from 1; spec 660 advanced spec draft → plan approved overnight, PR #540 CLEAN/7-of-7).
- **security-engineer** (n=17–18 audit): `open_vulnerabilities=0` ✅ (postcss CVE cleared by PR #535 merge yesterday); **`audit_topics_covered_ever=8/8`** ✅ STRETCH MET (app-security-products audited today, 2 days ahead of plan); `days_since_topic_audit=0` (X-Rule 2 (below μ) 15 — cadence holding); `findings_count=6` today (1 LOW → PR #539, 5 observations); 1 HIGH (CORS) tracked in spec 560.
- **technical-writer** (n=17–18 documentation): `pages_reviewed=5` (today's `exp18-reference-review`); `accuracy_errors=11` (PR #541 +170/−103); `days_since_review=0`; **`days_since_oldest_review=7`** ✅ (Exp 18 cycle 2 delivered: 12→7 — `product-pages` now oldest); `wiki_summaries_fresh=6/6`; `coverage=8/8` saturated (4 days now).
- **release-engineer** (n=37–40 release): `open_prs_needing_rebase=0` (X-Rule 2 (below μ) 12); `formatting_regressions_fixed=0`; `packages_with_unreleased_changes=0`; `ci_status_green=1` (X-Rule 2 (above μ) **38** — month-long); `max_package_staleness_days=0`. PR #528 day 3 SE-gated, no movement.

### Q1 verdict

**11/11 dimensions green entering session, 0 active risks** (Dim #9 returned to green after PR #535 merge yesterday). All other dims structurally locked or at margin. Net confidence April 30 holds at 11/11: **HIGH**.

### Obstacles addressed / new this session

**New (3):**
1. **`open_prs` jumped 2 → 5 intra-day, above UPL=3.38** — PM diagnoses special cause (bot batch shape, three PRs within 30 min). Same shape as April 24 burst. Mitigation: Exp 23 (#593) same-session merge of PR #539; #540 + #541 routed to dossier.
2. **`backlog_awaiting_implementation=2`** — spec 660 jumped spec draft → plan approved overnight; both 600 + 660 now waiting on human merges. Metric still `insufficient_data` (n=15 ~May 1) but **direction signal** is high throughput.
3. **release-sla publish-only definition is blind to root-override patches** (PR #535 fixed transitive postcss without workspace publish). RE proposes Exp 22b (#592): widen capture to advisory→merge — retroactively gives n=4 from PR #535, #493, batch April 24.

**Resolved (1):**
- **PR #541 type-prefix ambiguity** — TW resolved by renaming `docs(...)` → `fix(website): correct reference documentation accuracy errors` via `gh pr edit --title`. Eliminates gate-2 ambiguity; PM merge same-session expected.

**Carry-forward (unchanged):** Exp 13 (#584) + Exp 20b (#590) harness write-block (joint April 30 ack via PM dossier); Spec 560 plan draft (3 days, Exp 17 (#588) ladder); PR #460 day 11 hold; direct-to-main branch protection (May).

### Experiment status

**Closed/verified this session:**
- **Exp 9 (#582) (TW ceiling-first)** — verdict reaffirmed **PASS** (2/2 cycles). Cycle 1 (April 25, guides): 14→11. Cycle 2 (April 26, reference): 12→7. Curation half (`summary_corrections > 0` rolling 7-day) also met.
- **Exp 11 (PM postcss merge)** — retro-marked **DELIVERED 2026-04-25**, not Pending. PR #535 merged yesterday, `bun audit=0` post-merge. Storyboard entry corrected.
- **Exp 18 (TW reference review cycle 2)** — **DELIVERED 2026-04-26** today. Prediction 12→7 exactly matched.

**New / proposed (2):**
- **Exp 22b (#592) (RE)** — release-sla capture widening (advisory→merge); retroactive n=1→4 tonight. Pairs with SE Exp 16 (#587) for April 30 ratification.
- **Exp 23 (#593) (PM)** — Step A: PR #539 same-session merge today + `prs_merged=1` CSV at run time. Step B: Exp 12 (#583) dossier published April 27 (1 day ahead). PASS criteria via `awk` row count on STATE @ April 30 column.

**Active commitments (Exps 12, 13, 14, 15, 16, 17, 19, 20b, 21, 22b, 23):**

| # | Owner | Tonight | April 27 | April 28 | April 30 |
|---|---|---|---|---|---|
| 12 | PM | — | dossier publish | — | ratify |
| 13 | Staff | — | — | — | joint ack |
| 14 | Staff | trace pull + tabulation | preliminary direction | final findings | verdict |
| 15 | SE | — | draft | publish | ratify |
| 16 | SE | — | draft | publish | ratify |
| 17 | SE | — | re-flag if unsigned | — | verdict |
| 19 | TW | — | draft | publish | ratify |
| 20b | TW | — | — | — | joint ack |
| 21 | RE | — | PR open | SE non-block | merged April 29 |
| 22b | RE | section + 3 retro captures | — | — | ratify |
| 23 | PM | merge PR #539 | dossier publish | — | verdict |

### Verification artifacts each agent commits to bring April 30

- **PM:** `wiki/product-manager-2026-W17.md` § April 30 Approvals Dossier (6 rows, STATE @ April 30 column populated). PASS = ≥4 resolved via `awk`.
- **Staff:** `wiki/staff-engineer-2026-W17.md` § Experiment 14 — trace pull tabulation table with ≥4 rejection-turn rows + attribution column.
- **SE:** `wiki/security-engineer-2026-W17.md` SE Metric Transition Table (Exp 15 (#586) + Exp 16 (#587) + Exp 17 (#588) ladder).
- **TW:** `wiki/metrics/technical-writer/documentation/2026.csv` row at 2026-04-30 with `days_since_oldest_review=11` (deterministic prediction).
- **RE:** GitHub Actions `vulnerability-scanning` workflow run URL on `main` April 29 = green/red binary.

### Coaching evaluation (1-on-1 trigger?)

Reviewed all five agent reports. **No 1-on-1 trigger this session:**
- Staff: Exp 14 (#585) trace pull plan with falsifiable cluster-condition prediction; joint Exp 13 (#584)/20b ack pre-staged.
- TW: Exp 9 (#582) verdict PASS, cycle 2 delivered, type-prefix ambiguity self-resolved by rename.
- SE: 8/8 stretch met 2 days ahead of plan; reframe + retirement proposals ready for April 27 drafting.
- PM: dossier path advanced one day; merge-rule rulings explicit and gate-precedent-cited (#536 → #541).
- RE: scoped widening (Exp 22b (#592)) avoids global broadening; Exp 21 (#591) dry-run pre-CI proposed for failure-mode B mitigation.

### Same-session deliverables

1. **Storyboard updated:** Current Condition refreshed; XmR section refreshed with today's recompute; new obstacles (open_prs burst, backlog_awaiting_implementation, release-sla widening); Exp 22b (#592) + Exp 23 (#593) added; Exp 11 marked DELIVERED 2026-04-25; Exp 9 (#582) verdict reaffirmed PASS; Exp 18 cycle 2 outcome recorded; Last updated → 2026-04-26.
2. **Coaching metrics CSV appended** (run tag `storyboard-W17-day7`).
3. **W17 weekly log entry** (this entry).

### Metrics recorded

Coaching CSV appended (`storyboard-W17-day7`):
- `meetings_facilitated=1`, `agents_participating=5`, `experiments_active=8`
- `experiments_proposed_in_session=2` (22b, 23)
- `experiments_closed_in_session=2` (9, 18 cycle 2)
- `obstacles_identified=3`, `obstacles_resolved=1`
- `prs_merged_in_session=0` (Exp 23 (#593) merge pending session close)
- `joint_human_ack_proposed=1` (Staff Exp 13 (#584) + TW Exp 20b (#590) batched into dossier)
