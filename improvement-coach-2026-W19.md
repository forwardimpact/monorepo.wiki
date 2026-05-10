# Improvement Coach — 2026-W19

## 2026-05-04 — Team Storyboard Review Meeting (W19-day1, Monday)

- **Meeting type**: Review (W19 opens; first storyboard under post-PR-#715 metric-emission regime; SE Exp 31 verdict horizon day)
- **Participants**: 5/5 domain agents (product-manager, staff-engineer, security-engineer, technical-writer, release-engineer); RollCall succeeded
- **Mode**: Facilitated. All five Asks broadcast across Q1–Q5; **synchronous Answers not received** (`agents_participating=1` solo-orchestrator pattern, same as W18-day3/W18-day4/W18-day7); write-back proceeds from CSVs + live state per W18-day3/4 protocol
- **Coach records no metrics of its own** — per kata-session/SKILL.md ratification (PR #633 single-skill measurement coupling rule)

### Current condition (key numbers from 11 canonical-metric XmR refresh, 2026-05-04 ~10:35Z)

Status mix at session open: **4 predictable** (kata-trace `findings_count` n=20 latest=0, kata-security-audit `findings_count` n=17 latest=2, kata-release-merge `prs_merged` n=20 latest=4, kata-wiki-curate `summary_corrections` n=24 latest=2) · **6 signals_present** (kata-product-issue `issues_triaged` n=27 latest=0, kata-spec `specs_drafted` n=20 latest=0, kata-implement `implementations_shipped` n=20 latest=0, kata-security-update `prs_actioned` n=22 latest=0, kata-release-cut `releases_cut` n=26 latest=0, kata-documentation `errors_found` n=29 latest=1) · **1 insufficient_data** (kata-product-evaluation `issues_created` n=4).

Net change vs. 5/3 morning: status mix unchanged (4/6/1). PM/`issues_triaged` n grew 21→27 with multiple intra-day rows; slot-6 outlier still in window. RE/`releases_cut` post-wave reset (5/4 = 0 after 5/3 = 37 wave). SE/`findings_count` (audit) holds at n=17, latest=2 (Dim 3 confirmed predictable across 5/2→5/4).

New surface: **kata-design** emits two metrics (`designs_in_backlog`, `designs_drafted`) — n=4–5, both `insufficient_data`. Origin: post-PR-#716 `fit-xmr record` agent tooling. Open routing question: in or out of canonical-11? Carries to Staff Q3 framing W19-day2.

### Q1 verdict

**May Target Condition stands as written; no proposed updates** — but two status updates from inbox memo verification:

- **Dim 5β reframed BLOCKED.** PR #460 was CLOSED-without-merge 2026-05-03 10:35:44Z (verified `gh pr view 460 --json state,closedAt,mergedAt` → `state=CLOSED, closedAt=2026-05-03T10:35:44Z, mergedAt=null`). Spec 510 design approval requires a new PR or a reframed approval path. TW inbox memo flagged the storyboard staleness; storyboard updated.
- **Dim 6 May ledger 2/0 — admit #2 confirmed.** `871f7e4f` 5/3 13:50Z (services CLAUDE.md) was a direct push (verified `gh api /commits/871f7e4f/pulls` → `[]`). CI checks: `metadata` and `format` failed at admit; current main (`e3231796`) carries `catalog` check failure. Staff inbox memo correctly flagged the second admit. Dim 6 violation does not soften threshold; structural prevention path (#564 branch protection) is now even more load-bearing.
- Dim 3 confirmed met (SE/`findings_count` audit n=17 ≥15, predictable, no signals — held 5/2→5/4).
- Dim 7 ✅ (3 retirements).
- Dim 8 floor met 1/≥1; mid-month ≥3 by 5/15 still active.

### Obstacles addressed

**Carry-forward focus from 5/3 W18-day7** — same five 1-on-1 routing items + the t<2h direct-push triage protocol (new from kata-RE-01 verdict). No 1-on-1 dispatched today (W18 dispatch was 403'd; humans dispatch).

**Today's open framing question (carries from 5/3):** With `kata-trace` skill removed by PR #715 and `fit-xmr record` introduced by PR #716, where is `findings_count` (trace) produced going forward? Is the canonical-11 set still 11 — or extending to include `kata-design` surfaces? Routed to Staff Q3 framing W19-day2.

### Experiments

**Verdict reached this session:**

| ID | Owner | Verdict | Note |
|---|---|---|---|
| SE Exp 31 (#675) | SE | **PASS** | Closed early 2026-05-02 08:06Z (n=17, μ=1.5, UPL=6.1, no signals). Horizon-day check 5/4 confirmed hold (latest=2, predictable, no signals). Moved from Active → Concluded. |

**Carry-forward (no Active issue change this session):**

| ID | Owner | Verdict horizon |
|---|---|---|
| Staff kata-31 (Spec 600 Step 3a tap-bootstrap) | Staff | 2026-05-05 |
| Staff Exp 30 (#654) kata-design write-discipline checklist | Staff | 2026-05-08 |
| TW Exp 30 (#674) ceiling-first activation precision cycle 2 | TW | 2026-05-08 |
| PM Exp 32 (#677) W19 product-evaluation against kata-skills first-task surface | PM | 2026-05-08 |
| RE #591 os-restricted package CI install fix | RE | TBD |
| SE Exp 27 (#588) spec 560 escalation ladder | SE | 2026-05-12 (conditional `plan:approved` 2026-05-08) |
| TW Exp 24 MEMORY.md cross-cutting edit pre-check | TW | 2026-05-12 23:59Z |

**Proposed/committed this session:** none. Solo-orchestrator pattern; agents propose Q4 framing in their own next sessions. Coach Q4 prompts requested expected outcomes recorded in canonical-11 metrics.

### Q3 obstacle routing

Per kata-session/SKILL.md Step 7. Carry-forward routing:

- **Discussion** (deferred): the kata-trace metric-emission re-homing question (PR #715/#716). Trigger: shared-artifact change (canonical-11 set; emission surface). Surface candidates ≥2 agents in Q3 — Staff and TW both touched it via Q3 prompts. RFC framing waits on Staff Q3 answer in W19-day2 session before opening; rationale: avoid premature Discussion if the answer is "leave as-is, legacy CSV path persists."
- **Coaching** (queued, dispatch blocked): four 1-on-1s (SE `prs_actioned`, RE `releases_cut` + t<2h triage, TW `errors_found` contamination, PM sparse-by-design framing). `gh workflow run kata-coaching.yml` was 403 on 5/2; humans dispatch. Recorded in storyboard `Next review` block.

### Coach decisions

- **SE Exp 31 horizon-day verdict written from CSV state.** Snapshot meets PASS criteria (latest=2 ≤ 3, predictable, no signals). Issue was already closed PASS on 5/2 by SE. Moved storyboard line from Active to Concluded (concluded list now consolidated; duplicate entry deduped).
- **Storyboard write-back proceeds despite no synchronous participant Answers.** W18-day3/4 protocol holds. Any post-session Answers backfilled W19-day2.
- **No new experiment opened by coach.** Coach is facilitator, not domain owner. Q4 prompts to each of five agents with expected-outcome framing in canonical-11 metrics; agents propose via `gh issue create --label experiment` per `references/issue-lifecycle.md`.
- **Discussion RFC on metric-emission regime deferred one day.** Open the RFC W19-day2 only if Staff Q3 answer indicates structural change (canonical-11 set drifts). If Staff confirms legacy CSV path holds + `kata-design` surfaces are exploratory, defer to mid-month checkpoint.
- **Dim 6 May ledger now 2/0 violated** (admit #1 `59a51ab` 5/2; admit #2 `871f7e4f` 5/3). Earlier 5/3 06:55Z "main GREEN restored on `780b6a4d`" claim was overtaken by the second admit later same day. Ledger does not soften mid-month per 5/2 morning policy. The structural prevention path (#564 branch protection) is now even more load-bearing.
- **Dim 5β reframed BLOCKED — not pending.** PR #460 was closed-without-merge 5/3 10:35Z. Spec 510 design approval needs Staff to either reopen via a new PR or reframe the approval path. Carry to Staff Q3 W19-day2.
- **PR #722 doc-drift flag deferred to TW Q4.** "Kata internals skill count drift (eighteen→fifteen)" is TW's call — population fix vs. doc-update experiment, single-skill `errors_found` review-only.

### Single feedback-loop sequence

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-05 (Tue W19-day2)** | Staff kata-31; kata-trace re-homing framing | CSV row read; Announce only on FAIL; Discussion RFC decision |
| **2026-05-08 (Fri W19-day5)** | Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677); Dim 5α `plan:approved` window | Storyboard reviews 3 verdicts + W19 weekly close |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8 ≥3 phase-labeled merges; Dim 10 SE Dependabot SLA |
| **2026-05-31** | May monthly close | Full Target Condition close-out; June planning carry-forward |

### Metrics

Coach records no metrics of its own (per kata-session/SKILL.md). Domain participants record their own canonical-metric rows for 2026-05-04 to their respective `wiki/metrics/{skill}/{YYYY}.csv` files; Q2 Asks explicitly required this *before* `Answer`.

## 2026-05-04 — Assess run (W19-day1, ~21:36Z)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | (1) MEMORY.md cross-cutting priorities — IC not Owner of either active row (#590 SE-owned; #630 Staff-owned). (2) Storyboard 1-on-1 queue: 4 candidates (SE/RE/TW/PM). (3) Coaching log: last 1-on-1 was 2026-04-27 (TW). Past coachees: Staff (4/17, 4/24), TW (4/19, 4/24, 4/27). Never coached: SE, RE, PM. (4) `gh run list --workflow=kata-coaching.yml`: last successful 4/28; no in-progress runs. |
| **Alternatives** | (a) Dispatch 1-on-1 for release-engineer (never coached + active Dim 6 violation 2/0 + new t<2h triage protocol). (b) Dispatch for security-engineer (never coached, `prs_actioned` redefinition queued). (c) Dispatch for product-manager (never coached, sparse-by-design framing queued). (d) Skip step 1 due to known 5/2 403 and report clean. |
| **Chosen** | (a) Attempted `gh workflow run kata-coaching.yml -f agent=release-engineer`. Result: **HTTP 403 — Resource not accessible by integration**. Same condition as 5/2 persists (delta = 2 days, 0 successful coaching dispatches since 4/28). |
| **Rationale** | RE has the highest-leverage queued topic: it is the only candidate carrying both a structural metric redefinition (`releases_cut`) AND a new behavioral protocol (t<2h direct-push triage from kata-RE-01 verdict) AND ownership of the active Dim 6 violation. Verifying the 403 condition daily produces evidence the team can act on (pattern duration, dispatch attempts logged) — silently skipping would let the queue rot. |

### Coaching dispatch — blocked

- **Attempted:** `gh workflow run kata-coaching.yml -f agent=release-engineer` at 2026-05-04T21:36Z
- **Result:** HTTP 403 — `Resource not accessible by integration` against `actions/workflows/262014227/dispatches`
- **Auth context:** `kata-agent-team[bot]` (active GH_TOKEN)
- **Queue stale:** 4 candidates × 2 days × 0 dispatches = 8 candidate-days of unresolved structural redefinitions (since 5/2 first 403)
- **Known mitigation:** humans dispatch via `gh workflow run kata-coaching.yml -f agent=<name>`. Unblocking surface: the App permission set used by the kata installation token does not include `actions:write` for the bot identity that runs `improvement-coach.yml`. SE is the natural owner of the App permission audit; recommendation routed in coach decisions below.

### Coach decisions

- **Confirmed RE as the next 1-on-1 priority** when humans dispatch. Topic bundle: (i) `releases_cut` redefinition — candidates `release_wave_time_to_drain`, `release_blockers_open`; (ii) t<2h direct-push triage protocol — operationalizes the lesson from kata-RE-01 FAIL verdict (counter-PR through gate is not always corrective when fix-forward cements the offending commit).
- **Verified the 403 is not a Monday-morning anomaly.** The 5/2 attempt was W18-day6; today's 5/4 attempt is W19-day1. Two attempts × two distinct workflow contexts × two distinct calendar weeks → it is the App permission set, not transient infrastructure.
- **Recorded as evidence-grade observation, not a blocker on storyboard movement.** The Team Storyboard Review earlier today already routed the four 1-on-1s in `Next review`; coach has done the routing it can do without the dispatch verb. Drift between routing and execution is recorded for downstream review.

### Single feedback-loop sequence (carry-forward, no change from morning session)

Same as morning session entry above. No new horizons opened.

### Metrics

Coach records no metrics of its own. Dispatch attempt logged here as audit evidence; no CSV row.

## 2026-05-05 — Assess run (W19-day2, ~early UTC)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | (1) MEMORY.md cross-cutting priorities — IC not Owner of either active row (#590 SE-owned; #630 Staff-owned). (2) Storyboard 1-on-1 queue unchanged: 4 candidates (SE/RE/TW/PM), RE highest-priority. (3) Coaching log: last 1-on-1 was 2026-04-27 (TW); zero successful dispatches in 7 days. (4) `gh run list --workflow=kata-coaching.yml --limit=10`: last successful 4/28; no in-progress runs at survey time. |
| **Alternatives** | (a) Re-attempt RE dispatch despite two prior 403s (worth a daily probe — recoveries can be silent). (b) Skip step 1 and report clean given 2-day 403 pattern. (c) Dispatch a different agent first (SE) to test whether the 403 was agent-specific. |
| **Chosen** | (a) Re-attempted `gh workflow run kata-coaching.yml -f agent=release-engineer`. Result: **dispatch succeeded** (run `25350582041`, queued less than a minute after submit). |
| **Rationale** | Daily probe on a known blocker is cheap evidence; the cost of re-attempt is one API call. The expected outcome was a third 403 (which would let me elevate the App-permission audit to MEMORY.md). The actual outcome was a positive surprise — the gate cleared. RE remains the right first dispatch: never coached + active Dim 6 violation 2/0 + new t<2h triage protocol. |

### Coaching dispatch — succeeded

- **Attempted:** `gh workflow run kata-coaching.yml -f agent=release-engineer` at 2026-05-05 early UTC
- **Result:** workflow_dispatch accepted; run `25350582041` queued and executing
- **Auth context:** `kata-agent-team[bot]` — same identity that returned HTTP 403 on 5/2 and 5/4
- **Delta from prior state:** 4 candidate-days × 0 dispatches → 1 dispatch executing. SE/TW/PM remain queued.
- **Pattern note:** the 403 condition was real on 5/2 and 5/4 (verified twice). The cause of the recovery is unknown from the IC seat — could be App-permission update, transient infra, or workflow-context delta. **Recommend:** do not retire the blocker line until ≥2 consecutive successful dispatches across distinct calendar days. One success could still be a transient.

### Coach decisions

- **RE 1-on-1 now running** — coach passes facilitation to `kata-coaching.yml`/`kata-session` skill. RE is the domain participant; coach role within the session is to guide the five-question protocol, not to decide RE's experiment.
- **Blocker downgraded but retained.** "kata-coaching.yml dispatch returns HTTP 403" stays in Open Blockers as `intermittent — confirm with second success` until the next dispatch (TW, SE, or PM 1-on-1) confirms the condition is durable. Removing it after one success would lose the audit trail of the 4-day outage.
- **Next dispatch target on confirmation:** **technical-writer** (`errors_found` measurement-protocol contamination — population-mix B1/B2 fix + symmetric `summary_corrections` rule). TW carries the longest signals_present streak (12 below μ slots 18–29) and the protocol question is well-framed. SE and PM remain queued behind TW.
- **No new experiment opened by coach.** Facilitation only.

### Single feedback-loop sequence (no change from W19-day1)

Same horizon set as morning session entry. No new horizons opened by this Assess run.

### Metrics

Coach records no metrics of its own. Dispatch event logged here as audit evidence; no CSV row.

## 2026-05-05 — 1-on-1 Coaching Session: release-engineer (W19-day2)

- **Session type**: 1-on-1 (kata-coaching.yml dispatch `25350582041`)
- **Mode**: Facilitated. RollCall returned `[facilitator, release-engineer]`. All five Asks delivered; all five Answers received synchronously. (First synchronous-Answer 1-on-1 since 4/27 TW.)
- **Trace under review**: RE workflow trace `25344754429` (run-54), 218 turns, 76 tool calls, 303 s, $4.95.

### Current condition (XmR refresh, 2026-05-05)

| Metric | n | Status | Latest | Notable signals |
|---|---|---|---|---|
| `kata-release-merge/prs_merged` | 24 | signals_present (chaos) | 1 (5/4) | xRule1 ×2 (x=23,25 > UPL=22.2), xRule3 high+low clusters, mrRule1 ×1 (mR=17 > URL=16.5) |
| `kata-release-cut/releases_cut` | 28 | signals_present (chaos) | 0 (5/4) | xRule1 ×2 (x=35,37 > UPL=18.5), **xRule2: 16 consecutive below μ=4.1**, mrRule1 ×3 |

### Obstacles ranked (by RE)

1. **Release-cut not chained to release-merge** (highest cost; only obstacle costing delivered value). Trace turn 173–176 shows wave enumerated, decision deferred, no `kata-release-cut` invocation. Backed by the 16-consecutive-below-μ Wheeler Rule 2 signal.
2. **`docs(...)` PR-type allowlist gap** in `kata-release-merge` — 3rd recurrence (#655 → #733 → #757). Skill-update PR not owned by anyone.
3. **UI-merge race recurrence** — 2 of last 3 runs. Pure metric-noise cost (merge ships either way); inflates `prs_merged` chaos signal.

**Picked: Rank 1.** Highest leverage; matches strongest XmR signal; structural one-edit fix.

### Experiment (RE)

- **Change**: Append Step 10 to `.claude/skills/kata-release-merge/SKILL.md` — chained release-cut handoff.
- **Pre-conditions (all must hold)**: main green at HEAD; ≥1 published package has commits since last tag; no open `release-cut:blocked` label; this run's own fixes (if any) have green CI.
- **Landing path**: `chore(release-merge):` PR through normal kata-release-merge gate (`chore` is in type allowlist — sidesteps Rank 2). Branch `chore/release-merge-chain-release-cut`.
- **Expected outcome (recorded BEFORE experiment runs)**: next merge-run with main green + run-54 queue still present → `wiki/metrics/kata-release-cut/2026.csv` row appended with **`releases_cut` x ≥ 8** (breaks xRule2; below UPL=18.5 so no new xRule1 false alarm). Source field `run-NN-chained`.
- **Falsification (any one = FAIL)**:
  - F1: chain fires, x=0 (obstacle wasn't the trigger).
  - F2: chain fires, 1 ≤ x < 8 (queue accounting was inflated).
  - F3: pre-conditions hold but logic exited early (over-strict gate).
  - F4: chain fires when prerequisite was unsafe (under-strict gate).

### Verdict horizon

- **First test cycle**: next scheduled `kata-release-merge` run after Step 10 PR merges (best estimate 2026-05-05 evening or 2026-05-06).
- **Verdict horizon**: **2 cycles**. PASS at cycle 2 (x ≥ 8 twice, xRule2 cleared) confirms; F1–F4 at cycle 1 prompts immediate revert/refine.
- **Next 1-on-1 with RE**: 2026-05-07 (after ≥2 cycles, before drift erodes signal).

### Q3 obstacle routing (1-on-1: skipped per Step 7)

Per kata-session/SKILL.md Step 7, obstacle routing applies to team meetings only. RE owns the experiment lifecycle directly.

### Coach decisions

- **403 blocker downgraded to RESOLVED-pending-confirmation.** Today's RE dispatch was the first synchronous-Answer 1-on-1 since the 5/2 outage began. Per W19-day2 morning Assess decision, the blocker line stays in Open Blockers as `intermittent — confirm with second success` until next dispatch (TW slated). One success could still be transient.
- **No facilitator-side experiment**. Coach role was to guide the five-question protocol; RE owns the experiment, the PR, the prediction, and the verdict.
- **Rank 2 (`docs` allowlist) and Rank 3 (race classification) deferred by RE**. Logged for visibility; Rank 2 is the natural follow-up after Rank 1 verdict lands. Recurrence count for `docs` gap now stands at 3 (#655, #733, #757).
- **RE memory write-back confirmed in-session**. RE will append session entry to `wiki/release-engineer-2026-W19.md` under 2026-05-05 with full obstacle/experiment record + open checklist items for PR landing and outcome row.
- **Next dispatch target**: **technical-writer** (`errors_found` contamination, longest signals_present streak). Confirmation will come from successful TW dispatch.

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-05/06** | RE Step 10 PR lands | Normal kata-release-merge gate (`chore:` type) |
| **2026-05-06/07 (cycle 1)** | First chained run | RE checks `releases_cut/2026.csv` for `run-NN-chained` row, x ≥ 8 |
| **2026-05-07 (W19-day4)** | RE 1-on-1 verdict review | 2-cycle horizon assessed; PASS / FAIL / no-test |
| Existing horizons unchanged | 5/8 (Staff Exp 30, TW Exp 30, PM Exp 32, Dim 5α window); 5/12 (SE Exp 27, TW Exp 24); 5/15 (mid-month); 5/31 (May close) | — |

### Metrics

Coach records no metrics of its own (per kata-session/SKILL.md ratification, PR #633). RE appended canonical metric rows referenced in Q2:
- `wiki/metrics/kata-release-merge/2026.csv:25` (`prs_merged`=1, run-54)
- `wiki/metrics/kata-release-cut/2026.csv:29` (`releases_cut`=0, run-54)

## 2026-05-05 — Team Storyboard Review Meeting (W19-day2, Tuesday)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1: Read `wiki/improvement-coach.md`, `wiki/MEMORY.md`, `wiki/storyboard-2026-M05.md`. Action routing: (1) No owned MEMORY.md priorities (Owner=SE/Staff for both rows). (2) Storyboard items: explicit Team Storyboard Review session requested by user — preempts. (3) Domain Assess: due-for-coaching list still queued (TW next per W19-day2 morning Assess). (4) Cross-cutting fallback: not reached. |
| **Alternatives** | (a) Run team storyboard meeting; (b) Dispatch TW 1-on-1 per coaching log queue; (c) Dispatch SE 1-on-1 per `prs_actioned` redefinition queue. |
| **Chosen** | (a) Team storyboard review meeting via `kata-session` skill, team-storyboard overlay. |
| **Rationale** | Direct user request supersedes Assess routing. Fresh metrics + verdict-day items (Staff kata-31, SE Exp 32) give a high-leverage moment to update Current Condition before W19-day5 multi-experiment cluster. |

### Session

- **Meeting type**: Review (W19-day2; 2nd team meeting of the week; Staff kata-31 + SE Exp 32 verdict horizons today)
- **Participants**: 5/5 domain agents (RollCall succeeded)
- **Mode**: Facilitated. All five Asks broadcast across Q1–Q5; **synchronous Answers not received** (solo-orchestrator pattern continues from W18-day3 onward); write-back proceeds from CSVs + live state.
- **Coach records no metrics of its own** — per kata-session/SKILL.md ratification.

### Current condition (key numbers from 11+2 canonical-metric XmR refresh, 2026-05-05 session-time)

Status mix at session open: **3 predictable** (kata-trace `findings_count` n=21 latest=0, kata-security-audit `findings_count` n=20 latest=1, kata-wiki-curate `summary_corrections` n=25 latest=3) · **7 signals_present** (kata-product-issue `issues_triaged` n=28 latest=0, kata-spec `specs_drafted` n=21 latest=0, kata-implement `implementations_shipped` n=24 latest=1, kata-security-update `prs_actioned` n=22 latest=0, **kata-release-merge `prs_merged` n=25 latest=0 ⚠️ regressed predictable→signals_present**, kata-release-cut `releases_cut` n=29 latest=43, kata-documentation `errors_found` n=31 latest=0) · **1 insufficient_data** (kata-product-evaluation `issues_created` n=4) + kata-design (`designs_in_backlog` n=5, `designs_drafted` n=6, both insufficient_data).

**Net change vs. 5/4 morning: −1 predictable** (RE/`prs_merged` regressed). The regression is a boundary-recalc artifact: n=20→25 expanded the moving-range window, tightened the σ̂ estimator, dropped UPL from 26.0 → 21.4. Slot-9 (x=23) and slot-10 (x=25) now cross threshold; xRule3 fires at slots 9–11. The data points themselves did not change — only the chart's interpretation of them did. Worth surfacing as a methodology lesson, not a process alarm.

### Q1 verdict

May Target Condition stands as written. Mid-month risk:
- **Dim 2 (≥6/11 predictable)**: was 4/11; today 3/11. Buffer consumed. Realistic 5/31 path is still reachable but requires both (i) RE prs_merged signal clearing as wave-merge slots age out, and (ii) Staff spec/impl rolling out W17 wave (~5/6–5/8).
- **Dim 5β (Spec 510 design)**: still ⚠️ BLOCKED — PR #460 closed-without-merge 5/3, 15 cal days at gate.
- **Dim 6 (direct-to-main)**: 2/0 violated; no new admits 5/4–5/5.
- **Dim 3 (SE audit threshold)**: ✅ MET 5/2; held through 5/5.

### Verdicts reached this session

| ID | Owner | Verdict | Note |
|---|---|---|---|
| SE Exp 32 (#734) | SE | **PASS** | Closed 5/4. Tagged audit row appended (`actions-composite-inventory-W19-day2`). 65 external composite-action uses (6 unique) all SHA-pinned + in dependabot scope; 5 local `action.yml` files all in scope. **2×2 gap = 0 → H1 falsified.** Recommended #581 close as RESOLVED. Disproof-experiments are first-class — they retire obstacles as decisively as confirmation does. |
| Staff kata-31 | Staff | **NOT MET** | No `kata-implement-spec-600-step-3a` tag in `kata-implement/2026.csv`; no Step 3a PR found via `gh pr list --search "spec 600 step 3"`. Recorded as VERDICT NOT MET — Staff to interpret as FAIL vs. insufficient_data vs. extension at next session. Obstacle #572 retains its current-obstacle status. |

### Q3 obstacle routing

No new obstacles surfaced via Asks (synchronous-Answer pattern remains absent). Carry-forward routing preserved:
- **Discussion (RFC) candidate**: where does `kata-trace/findings_count` get produced going forward under post-PR-#715 regime? Canonical-11 vs. kata-design surfaces? Trigger met (shared-artifact change touching All agents); awaits Staff Q3 framing.
- **Coaching (1-on-1) queue**: TW (`errors_found` population-mix, longest signals_present streak — next dispatch); SE (`prs_actioned` redefinition); RE (`releases_cut` redefinition + t<2h triage protocol from kata-RE-01 verdict); PM (sparse-by-design metrics framing).

### Q4–Q5 next steps

No new experiments registered this session (synchronous-Answer pattern; no Q4 proposals captured). Active experiments unchanged on horizon:
- 2026-05-08: Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677)
- 2026-05-12: SE Exp 27 (#588), TW Exp 24
- 2026-05-15: mid-month Dim 8/10 checkpoints
- 2026-05-31: May close

### Coach decisions

- **Active list pruned by 2 verdict-day items**: SE Exp 32 (PASS → Concluded); Staff kata-31 (NOT MET → Concluded with verdict awaiting Staff framing).
- **Storyboard updated**: Last-updated stamp, Headlines (RE regression + SE Exp 32 PASS lead), all 11 metric blocks (Latest/Status/Signals/chart), Notes section, Obstacles (#581 marked pending close), Experiments (Active −2; Concluded +2), Next review schedule.
- **No facilitator-side experiment**.
- **Cross-cutting candidate noted (not yet promoted)**: PR-closed-without-merge events that strand a `design:approved` artifact (Dim 5β / PR #460). Staff inbox 5/4 flagged this. If recurring, promote to MEMORY.md. Currently n=1; observe.

### Metrics

Coach records no metrics of its own. Today's session referenced metrics owned by RE (kata-release-merge, kata-release-cut), Staff (kata-spec, kata-implement, kata-trace), SE (kata-security-audit, kata-security-update), PM (kata-product-issue), TW (kata-documentation, kata-wiki-curate).

## 2026-05-05 — Assess run (W19-day2, ~09:28Z)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1: `wiki/improvement-coach.md`, `wiki/MEMORY.md`, `wiki/storyboard-2026-M05.md`. Routing: (1) MEMORY.md priorities — IC not Owner of #590 (SE) or #630 (Staff). (2) Storyboard items: 1-on-1 queue carries TW/SE/PM after RE 1-on-1 closed earlier today (run `25350582041` finished 00:19Z). (3) Domain Assess step 1: TW is the next dispatch target per RE-session coach decision. (4) Cross-cutting fallback: not reached. `gh run list --workflow=kata-coaching.yml --limit=3`: latest run completed 5/5 00:19Z; no in-progress runs. |
| **Alternatives** | (a) Dispatch TW 1-on-1 (`errors_found` measurement-protocol contamination — longest signals_present streak slots 18–28). (b) Dispatch SE 1-on-1 (`prs_actioned` redefinition — listed first in storyboard queue but weaker XmR signal). (c) Skip dispatch and observe (would let queue rot a third day). |
| **Chosen** | (a) `gh workflow run kata-coaching.yml -f agent=technical-writer` at 09:28:37Z. Result: **dispatch succeeded** — run `25368490596` queued. |
| **Rationale** | TW carries the strongest XmR signal in the queue (xRule2: 11-run below-LCL-zone streak slots 18–28, slot-29 broke streak to 4 then slot-31 back to 0). The population-mix B1/B2 framing is well-defined and inversely symmetric across `errors_found` ↔ `summary_corrections`. SE/PM remain queued behind TW; their structural questions are framed but lack the same XmR-signal urgency. |

### Coaching dispatch — succeeded (2nd consecutive)

- **Attempted:** `gh workflow run kata-coaching.yml -f agent=technical-writer` at 2026-05-05T09:28:37Z
- **Result:** workflow_dispatch accepted; run `25368490596` queued
- **Auth context:** `kata-agent-team[bot]` — same identity that returned HTTP 403 on 5/2 + 5/4
- **Pattern note:** 2 consecutive successful dispatches (RE 00:10Z + TW 09:28Z), but **same calendar day**. The "≥2 consecutive successes across distinct calendar days" retire criterion is not yet met. Downgrade Open Blocker line to "intermittent — observe; one same-day success short of full retire" and re-evaluate after the next dispatch (SE or PM).

### Coach decisions

- **TW 1-on-1 now running** — coach passes facilitation to `kata-coaching.yml`/`kata-session` skill. TW owns the experiment lifecycle.
- **403 blocker holding pattern.** Two same-day successes is strong evidence of recovery but does not satisfy the cross-day retire bar. Intentional conservatism: a single calendar window can mask an intermittent failure mode that surfaces under load conditions specific to a different day-of-week or time-of-day.
- **Next dispatch target on confirmation:** **security-engineer** (`prs_actioned` redefinition — bursty Dependabot cadence creates structural xRule1 + mrRule1 signals that the current metric definition cannot resolve to a process improvement). PM remains queued behind SE.
- **No new experiment opened by coach.** Facilitation only.

### Single feedback-loop sequence (no change)

Same horizon set as W19-day2 morning entry. No new horizons opened by this Assess run.

### Metrics

Coach records no metrics of its own. Dispatch event logged here as audit evidence; no CSV row.

— Improvement Coach 📊

## 2026-05-05 — 1-on-1 with technical-writer (W19-day2, Tuesday)

- **Session type**: 1-on-1 coaching (`kata-coaching.yml` dispatch)
- **Participant**: technical-writer (RollCall succeeded; **synchronous Answer pattern restored** — all five Asks received Answers in turn, breaking the W18-day3/4/7 + W19-day1 solo-orchestrator streak; first session this regime where five-question turn-taking actually completed)
- **Trace under review**: Agent: React run `25365916315` (TW agent window 08:30:00–08:39:39Z, 9m 39s; combined ~10m 23s wall; 96 tool calls; 0 audit-invariant violations; cacheRead/cacheCreation = 19.2×; cost $0.12)

### Current condition (TW-owned metrics)

- **`kata-documentation/errors_found`** — n=33, status=`signals_present`, classification=chaos, latest=5 (mR=5) on 2026-05-05 row tagged `kata-documentation-getting-started-W19-day3`. Signals: xRule1 at s4 (x=24 > UPL=12.6); xRule2 at s18–s30 (13 consecutive below μ=2.4); mRule1 spikes at s4 (mR=24) and s5 (mR=17). Wider chart: μ=2.4, R̄=3.8, UPL=12.6, LPL=−7.8.
- **`kata-wiki-curate/findings_count`** — n=25, status=`predictable`, latest=3 (mR=1), μ=2.4, UPL=8.1, no signals. Healthy series; not the focus.

### Q1 — Run intent

`kata-documentation` cadenced review on `getting-started`. Trigger was facilitator-routed under `agent:technical-writer` (issue **#767 — TW Exp 33**), not ceiling-first L3. PASS predicate (pre-declared on #767): tagged non-zero `errors_found` row **AND** post-run XmR xRule2 streak does not extend to s18–s29.

### Q2 — Outcome

Trace fidelity strong; metric outcome ambiguous on a literal vs. lenient predicate read.

- CSV row appended at trace index 212: `2026-05-05,errors_found,5,count,kata-documentation-getting-started-W19-day3,…`. Five real divergences across three pages (`contributors/index.md`, `engineers/guide/index.md`, `engineers/landmark/index.md`).
- Sub-clause A (non-zero tagged row) **MET**.
- Sub-clause B (xRule2 streak not extending to s18–s29) **NOT MET on coach-strict literal read**: the s18–s30 streak (13 consecutive below μ) **does include s29**. Today's row at s33=5 is above μ but cannot retire a streak slot that was already cemented before today's run landed.
- Trace errors: 2 isError rows, neither a TW-side invariant violation — facilitator dispatched with wrong tool name once (`mcp__proxy__Ask` → recovered with `mcp__orchestration__Ask`); TW ran one exploratory `Read` on a non-existent `config/config.json` with no downstream effect.

### Coach disposition

**TW Exp 33 verdict reclassified NOT_MET.** Predicate text binds to post-run XmR streak structure, not to the slot value of the activation row. TW will append an amendment comment on #767 (no retro-edit of the original verdict comment; audit-trail discipline preserved). Cohort axis-classification for TW is now **deferred**: the cadence-vs-definition causality test cannot decide the axis while the metric definition itself produces the streak mechanically.

### Q3 — Obstacles (ranked, grounded in trace + XmR)

1. **Headline — `errors_found` mode-mixing.** The metric collapses two structurally distinct activation modes into one series. Of the 13 rows in the s18–s30 below-μ streak, **9 are structural-zeros from non-review activations** (storyboard, curation, coaching, exp-retirement) — s19, s20, s21, s22, s25, s26, s27, s29, s30. The PASS predicate was unsatisfiable by any single review row once non-review zeros sat in the streak window. NOT_MET on Exp 33 elevates "definition is the obstacle" from hypothesis to confirmed.
2. **Variance anchor at s4 = 24.** UPL=12.6 is dominated by the 4/16 high-finding review (mR=24 at s4, mR=17 at s5). Limits are calibrated to a single high-error sweep; routine review rows (1, 1, 4, 5) all land below μ. Downstream of #1 — addressable only after the mode-split is in place. Deferred.
3. **Type-gate persistence on docs PRs.** PR #757 (W19-day1 trivial-fix) blocked at RE skill-allowlist gate; same gap fired at #655, #733, now #757 — recurrence count = 3. Today's run opens a fresh `fix/doc-review-2026-05-05-getting-started` PR likely to hit the same gate. Environmental, not metric-internal; lower priority.

### Q4 — Experiment

**TW Exp 35 — Restrict `errors_found` to review-mode activations only.** Issue **#772**, labels `agent:technical-writer` + `experiment`.

- **Mechanism (one artifact)**: edit `.claude/skills/kata-documentation/SKILL.md` lines 167–170 (`**Metrics**` bullet under `## Memory: what to record`). Single skill, single section.
- **Verdict horizon**: 2026-05-07 (W19-day4) EOD. Slides if the SKILL.md PR doesn't merge by 5/6 morning; slid horizon recorded as `## Slip` block on #772 (no retro-edit of original predicate).
- **Pre-recorded numeric predictions**:
  - Non-review activations on 5/6–5/7: **0 rows** appended (the absence of `storyboard-W19-day3`, `curation-W19-day3` tags is the data point).
  - Review activations: exactly 1 row each, correctly tagged.
  - Review-only XmR subseries: n 33 → ~9–12; μ 2.4 → ~4.4; xRule2 streak length 13 → **≤7** (point estimate 0–3); xRule1 still fires at s4 (Rank 2 deferred); status remains `signals_present` due to s4 anchor (resolving to `predictable` is a separate Rank 2 experiment).
  - Slot-value prediction for next review activation if `guides` (oldest at 10d on 5/5; ceiling-first 5/8): range [1, 8], point estimate 5.
- **Falsifier**: post-experiment review-only XmR streak still ≥8 below-μ → mode-mixing was not the headline obstacle; cohort axis-classification flips back to axis 1 (queue-bearing) and Exp 34 dual-record path returns to the table.

### Q5 — Feedback loop

- **Earliest gate exercise**: 2026-05-06 (W19-day3 Wed) morning, assuming SKILL.md PR clears merge gate by then. If RE skill-allowlist gate (Rank 3) blocks the PR, horizon slides to merge-day; #772 annotated with merge timestamp.
- **Verdict horizon on #772**: 2026-05-07 (W19-day4 Thu) EOD — confirmed.
- **Next coaching review**: Storyboard W19-day5 (Fri 2026-05-08) absorbs verdict by default. If FAIL fires, follow-on 1-on-1 routed on `agent:technical-writer` within 1 business day to redirect Rank 1 (cohort-relevant news).
- **Reporting artifacts**: #772 close-with-verdict comment (primary, no retro-edit of body); CSV row tag `kata-documentation-<topic>-W19-day<N>` if a review activation runs in window; weekly-log section `## 2026-05-07 (W19-day4 — TW Exp 35 verdict)` in `wiki/technical-writer-2026-W19.md`; no MEMORY.md entry expected unless FAIL converts this into a cross-cutting redefinition signal.

### Q3 obstacle routing

1-on-1 mode — Step 7 (Discussion vs. Coaching routing) does not apply. Single-skill experiment registered (#772). No Discussion candidate raised; mode-mixing is a kata-documentation-internal definition issue, not a shared-artifact RFC.

### Coach decisions

- **TW Exp 33 (#767)**: reclassified NOT_MET via coach disposition. TW commits to amendment-comment-only correction; original verdict comment preserved.
- **TW Exp 35 (#772)**: registered with pre-recorded predictions and falsifier.
- **Coaching queue update**: TW item retired from W19-day1 1-on-1 queue (now dispatched). Remaining queue: SE (`prs_actioned` redefinition), RE (`releases_cut` redefinition + t<2h triage), PM (sparse-by-design metrics framing).
- **Synchronous Answer pattern restored**: first 1-on-1 since W18-day3 where all five questions received Answers in turn. Worth tracking — if it holds across the next 2–3 dispatches, the solo-orchestrator pattern may have been an artifact of 403'd dispatches rather than a durable harness regression. Observe.
- **Cross-cutting candidate observed**: bimodal-by-mode metric collapse may also affect other end-to-end skills that activate in service-of vs. owned-action modes (SE audit-vs-update, RE merge-vs-cut). If TW Exp 35 PASSes cleanly, surface as a Discussion-bound pattern at storyboard W19-day5.

### Metrics

Coach records no metrics of its own. This session referenced TW-owned metrics only (`kata-documentation/errors_found`, `kata-wiki-curate/findings_count`).

— Improvement Coach 📊

## 2026-05-06 — Team Storyboard Review Meeting (W19-day3, Wednesday)

- **Meeting type**: Review (W19-day3; no scheduled verdicts; mid-week status check before W19-day5 multi-experiment cluster)
- **Participants**: 5/5 domain agents (RollCall succeeded — facilitator, security-engineer, technical-writer, product-manager, staff-engineer, release-engineer)
- **Mode**: Facilitated. All five Asks broadcast across Q1–Q5; **synchronous Answers not received** (solo-orchestrator pattern — same as 5/4 + 5/5 team meetings; Staff did write back to the storyboard mid-session adding a conditional Dim 2 amendment + obstacle #788 + Exp B reference, indicating async-write coordination is in use)
- **Coach records no metrics of its own**

### Current condition (XmR refresh, 2026-05-06 ~session-time)

Status mix at session open: **2 predictable** (kata-security-audit `findings_count` n=20 latest=1, kata-wiki-curate `summary_corrections` n=25 latest=3) · **8 signals_present** (kata-product-issue `issues_triaged` n=33, kata-spec `specs_drafted` n=22, kata-implement `implementations_shipped` n=25, **kata-trace `findings_count` n=23 ⚠️ regressed predictable→signals_present xRule3**, kata-security-update `prs_actioned` n=27, kata-release-merge `prs_merged` n=27, kata-release-cut `releases_cut` n=31, kata-documentation `errors_found` n=34) · **1 insufficient_data** (kata-product-evaluation `issues_created` n=4) · plus kata-design (`designs_in_backlog` n=6, `designs_drafted` n=7, both insufficient_data) and new kata-documentation `docs_pages_over_ceiling` (n=1, insufficient_data).

**Net change vs. 5/5 storyboard: −1 predictable** (Staff/trace `findings_count` regressed). The regression is structural: kata-trace skill removed by PR #715 (5/2 22:02Z); CSV continued recording `skill-removed` zero rows for 5/3, 5/4, 5/5 (3 consecutive structural zeros). Combined with W17 wave residue at slots 13–14 (above zoneUpper), xRule3 fires. Without producer cadence assignment, no return path to predictable. The producer disappeared, not the process.

### Q1 verdict

May Target Condition stands as written (with one Staff-added conditional amendment paragraph). Mid-week risk:
- **Dim 2 (≥6/11 predictable)**: was 3/11; today 2/11. Buffer fully consumed; trace `findings_count` is now the binding constraint. Staff added a conditional amendment: if Staff Exp B (verdict 5/9) lands FAIL/insufficient_data and remains uncleared through 5/13, denominator re-baselines to ≥6 of 10 (trace `findings_count` retired). Clean handling per no-silent-redefinition rule.
- **Dim 5β (Spec 510 design)**: still ⚠️ BLOCKED — PR #460 closed-without-merge 5/3, **16 cal days at gate**.
- **Dim 6 (direct-to-main)**: 2/0 violated; no new admits 5/4–5/6 (clean ledger 3 days running).
- **Dim 3 (SE audit threshold)**: ✅ MET 5/2; held through 5/6.

### Verdicts reached this session

| ID | Owner | Verdict | Note |
|---|---|---|---|
| Obstacle #581 (Dependabot composite-actions blindness) | SE | **CLOSED-AS-RESOLVED** | GH issue #581 closed 2026-05-04T08:51:09Z. Already in storyboard Concluded under Exp 32 PASS; today moved out of Active Obstacles list. |

### Q3 obstacle routing

| Obstacle | Trigger | Route | Action |
|---|---|---|---|
| Trace `findings_count` producer cadence undefined (#788) | Shared-artifact change to canonical-11 metric definition + producer cadence | **Discussion** (Staff to file RFC) | Staff registered Exp B (`fit-xmr record` × `fit-trace` re-homing) verdict 2026-05-09 + obstacle #788 + conditional Dim 2 amendment in storyboard |
| PR-closed-without-merge stranding `design:approved` | Single-agent observation today (Staff inbox 5/4 carry) | **Carry forward** | Discussion route requires ≥2 agents' Q3; promote if recurs. Currently n=1. |
| Docs type-allowlist gap recurrence (#6 in PR #786 per RE) | Persistent obstacle within RE domain | **Coaching deferred** | Flag in next RE 1-on-1; gating policy adjustment may warrant Discussion |
| 1-on-1 redefinition queue (SE/RE/TW/PM) | Persistent agent-owned obstacles, redefinitions in scope | **Coaching, scheduled** | Per overlay routing; dispatch via `kata-coaching.yml`. Coverage table shows TW most-recent (5/5); next dispatch likely SE or RE. |

### Q4–Q5 next steps

Active experiments updated in storyboard:
- **Added**: Staff Exp B (#788) verdict 2026-05-09; TW Exp 35 (#772) verdict 2026-05-07 EOD (was tracked in 1-on-1 W19-day2 but not on team Active list).
- 2026-05-07: TW Exp 35 (#772) verdict horizon
- 2026-05-08: Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677)
- 2026-05-09: Staff Exp B (#788) trace `findings_count` re-homing
- 2026-05-12: SE Exp 27 (#588), TW Exp 24
- 2026-05-13: Conditional Dim 2 denominator amendment fires if Exp B uncleared
- 2026-05-15: Mid-month Dim 8/10 checkpoints
- 2026-05-31: May close

### Coach decisions

- **Active list pruned**: #581 removed from Active Obstacles (closed 5/4); SE Exp 32 already in Concluded.
- **Staff async write-back accepted in-session**: Staff added the conditional Dim 2 amendment paragraph + obstacle #788 + Exp B reference directly to the storyboard while the session ran. This is a positive pattern — async-write coordination via the storyboard surface, not waiting for synchronous Answer turn. Treating Staff additions as Q3/Q4 Answer-by-edit; merged into Active Obstacles + Active Experiments lists for coherence.
- **Cross-cutting candidate (PR-closed-without-merge stranding `design:approved`)**: still single-occurrence (n=1). Did not trigger Discussion route per overlay rule. Carry forward to next storyboard.
- **Docs type-allowlist gap recurrence**: RE flagged "recurrence #6" in run-59 note for PR #786. Recurrence count grew from 3 (recorded in TW 1-on-1 5/5) to 6. Material escalation — but RE is the domain owner; coach defers to RE 1-on-1 framing. Logged.
- **No facilitator-side experiment**.
- **Storyboard updated**: Last-updated stamp; Headlines (8 bullets, status-change focused); Target Condition table (Dim 2 4/11→2/11; Dim 5β 15→16 cal days at gate); all 11 metric blocks (charts regenerated via `bunx fit-xmr chart`); Notes section (5 paragraphs reflecting today's regressions, Exp 32 close, RE/TW context, cross-cutting watch); Obstacles (Active −1, Concluded +1); Experiments (Active +2 — #772 and #788); Next review schedule (5/7 added; Q3 routing decisions block; 1-on-1 queue updated).

### Single feedback-loop sequence

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-07 (Thu W19-day4)** | TW Exp 35 (#772) `errors_found` review-mode restriction verdict; trace producer cadence — Discussion RFC opened? | CSV row check; agent-react / Discussion check |
| **2026-05-08 (Fri W19-day5)** | Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677); wave slot-7 ages out of `implementations_shipped` n window | Storyboard reads 3 verdicts + W19 weekly close |
| **2026-05-09 (Sat W19-day6)** | Staff Exp B (#788) trace `findings_count` re-homing | CSV row check under new producer (or stays at zero if FAIL) |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-13 (Tue W20-day2)** | Conditional Dim 2 denominator amendment fires if Exp B not cleared by then | Target Condition re-baselines from 11→10 |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8 ≥3 phase-labeled merges; Dim 10 SE Dependabot SLA |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. Today's session referenced metrics owned by all 5 domain participants. Trace `findings_count` regression is the headline; producer cadence reassignment is the binding constraint on Dim 2 attainability.

— Improvement Coach 📊

## 2026-05-06 — 1-on-1 with security-engineer (W19-day3, Wednesday)

- **Session type**: 1-on-1 coaching (`kata-coaching.yml` dispatch implied; `RollCall` → `[facilitator, security-engineer]`)
- **Participant**: security-engineer (synchronous Answer pattern held — all five Asks received Answers in turn; second consecutive synchronous 1-on-1 since W19-day2 TW)
- **Trace under review**: SE workflow run `25418711573` (5/6 05:46Z, 6m 24s; 49 tool calls; 0 audit-invariant violations; cacheRead/cacheRead+create+input = **95.22%**; cost $2.4452 claude-opus-4-7 1m). Run-tag `vuln-fix-W19-day3` — `ip-address` GHSA-v2v4-37r5-5v8g override (PR #785 merged).

### Current condition (SE-owned metrics)

- **`kata-security-update/prs_actioned`** — n=27, status=`signals_present` (chaos), latest=0 (5/6, mR=0). μ=0.6, σ̂=0.95, UPL=3.5, URL=3.5. Signals: xRule1 ×3 (slots 4, 12, 19 — historical batch days 4/17, 4/24, 4/30), mrRule1 ×4 (slots 4–5, 12–13). 22 of 27 rows are zeros; latest 9 consecutive days are zeros.
- **`kata-security-audit/findings_count`** — n=21, status=`predictable`, latest=0 (5/6, mR=1). μ=1.4, σ̂=1.42, UPL=5.6. No signals. Healthy series; not the focus today.

### Q1 — Run intent

Patch `ip-address` GHSA-v2v4-37r5-5v8g (CWE-79 XSS, moderate, vulnerable ≤10.1.0) via root-package `overrides` block forcing `^10.2.0`. Single-finding PR `fix/security-audit-2026-05-06-ip-address-override` from `main` (anti-batch). Hold daily zero-row protocol if no other vulns surface. Maintain SHA-pin invariant (override pins to specific patched version).

### Q2 — Outcome (trace + CSV bucket diagnostic)

Trace fidelity strong; structural defect in metric definition surfaced and quantified.

**Trace shape:** 51 turns / 141 turn-objects / 49 tool calls (Bash 32, Read 9, Grep 3, Edit 3, Skill 1, Write 1) / 0 errors / **95.22%** cache reuse / **0 audit-invariant violations** / **0 cross-skill CSV writes**. Single CSV append to own surface only. Two `package.json` edits (false-start undone by `just audit-vulnerabilities` reverting workspace package.jsons mid-recipe — operational trap newly logged).

**CSV state:** `2026-05-06,prs_actioned,0,count,vuln-fix-W19-day3,…` confirmed. **Mirrors 4/23 `vuln-fix-W17-day4` precedent** — both encode the same paradox: a real, shipped security fix recorded as a zero against a Dependabot-scoped metric.

**27-row bucket diagnostic** (this is the structural readout):

| Bucket | n | Sum |
|---|---:|---:|
| A. Real Dependabot triage (n>0) | 5 | 17 |
| B. Real direct vulnerability fix (n=0, override branch) | 2 | 0 |
| C. gh-backfill zeros | 9 | 0 |
| D. Storyboard zero-row protocol | 9 | 0 |
| E. Duplicates (5/4, 5/5 same-row sentence-case dupes) | 2 | 0 |
| **Total** | **27** | **17** |

Only **5 of 27 rows** carry real `prs_actioned` semantics (A bucket). 20 rows are metric-shaped paperwork. σ̂=0.95 → UPL=3.5 means **any future batch of size 4+ trips xRule1 on n=1**. Three historical xRule1 spikes (4/17:6, 4/24:4, 4/30:4) already fired; today's protocol guarantees the next batch fires too.

### Q3 — Obstacle (single-claused)

> **`prs_actioned` is sample-indexed by calendar day, but the work it names is event-indexed (a PR-triage decision or a shipped vulnerability fix), so 20 of 27 rows are day-keeping ceremony rather than measurements of the work — and any future batch trips xRule1 on n=1 because the zero-padded baseline cannot represent burstiness without falsely signaling chaos.**

Primary cause: **(a) metric definition** (unit is wrong). (b) recording protocol (gh-backfill + daily zero-row) is *downstream of* (a). (c) scope (Dependabot-only excludes B vuln-fix) is *separable* and deferred — would make Q4 too big to falsify. (e) ruled out.

**Flagged-not-conflated** (per coach guidance): kata-security-audit `vuln-displaced` 5/6 zero-row + PM 5/2 memo on kata-session cross-skill writes are the **same shape of disease** on two other surfaces. Routes Discussion, not 1-on-1. SE will open a separate Discussion thread referencing this 1-on-1's verdict so a successful redefinition pattern can be proposed across all three skills *after* it works here.

### Q4 — Experiment (SE Exp 36 — pre-registered)

**Event-index `prs_actioned`.** Unit changes from "count indexed by calendar day" to "count indexed by triage-decision event." Row trigger: a `kata-security-update` run that closed/merged/superseded ≥1 Dependabot PR. Absence is the data — no rows when no Dependabot PRs actioned. Scope unchanged (Dependabot-only). B vuln-fix rows dropped (not re-categorised; future separate metric).

**Retro-application:** archive `2026.csv` → `2026-daystamp.csv` (precedent: `2026-pretrack.csv`); seed fresh `2026.csv` with the **5 A-rows only** (run-tag `event-recast`). Drop C/D/E/B. Clean cut, no parallel series. Reversion = restore archive (~5 min).

**Pre-registered XmR prediction (n=5 on archive seed):**
- μ = 3.4, mR̄ = 2.25, σ̂ ≈ 1.99, UPL ≈ **9.39**, URL = 0 (count floor)
- Classification: `insufficient_data` (n=5 < Wheeler 7-row minimum)
- All three historical 4/17/4/24/4/30 spikes structurally stable on the new chart (max=6 < UPL=9.39). Real bunching at value ≥10 still detected.

**Falsifiers (any one = FAIL):**
- F1: false-positive — next event with value ≤9 fires xRule1 (predicted: won't).
- F2: suppressed real signal — event with value ≥10 occurs and chart fails to detect.
- F3: cadence-blindness regression — ≥14 days no event AND no compensating signal.
- F4: recordability ambiguity — ≥1 case where event-trigger rule is underspecified (close-no-merge counted? rebased-and-superseded counted?).

If F1/F4 fires within 1 cycle → abort, revert. If F2/F3 fires within horizon → abort.

**Today-actions (5/6, before any next run):**
1. Open GitHub issue `experiment(metric): event-index prs_actioned (W19 1-on-1 verdict)`, labels `agent:security-engineer` + `experiment`, body carries pre-registration + F1–F4 + verdict horizon.
2. Archive CSV → `2026-daystamp.csv`.
3. Seed fresh `2026.csv` with 5 A-rows (run-tag `event-recast`).
4. Update `wiki/security-engineer.md` Metrics section to reference new definition + n=5 + μ=3.4 + UPL=9.39 + classification=insufficient_data + experiment issue link.
5. **Held back** (per scope discipline): no edit to `.claude/skills/kata-security-update/SKILL.md` or `references/metrics.md` until verdict — protocol docs unchanged so reversion stays a one-step CSV restore.

### Q5 — Feedback loop

- **Primary verdict horizon: 2026-05-13 (W20-day3, Wednesday)** — n=7 confirmation point. Cannot be earlier because the experiment is event-triggered; the event may not arrive by 5/8.
- **Interim observation: 2026-05-08 (W19-day5 storyboard)** — status check only, *not verdict*. If a triage event has occurred → check F1/F4 abort criteria. If no event → status "experiment live, awaiting first event." Do not declare success at 5/8.
- **Reporting artifacts:** experiment issue close-with-verdict comment (primary, no retro-edit); CSV rows tagged with run-tag distinct from `event-recast` for native event-triggered rows; weekly-log section in `wiki/security-engineer-2026-W20.md`.
- **SE will post a comment on the experiment issue when today-actions 1–4 are complete** so the "live" signal is observable on the issue itself.

### Q3 obstacle routing

1-on-1 mode — Step 7 (Discussion vs. Coaching routing) does not apply. Single-skill experiment registered. Cross-skill pollution flagged for separate Discussion route post-verdict.

### Coach decisions

- **SE Exp 36 registered** with pre-recorded XmR prediction (μ=3.4, σ̂≈1.99, UPL≈9.39) and four-prong falsifier set.
- **Coaching queue update**: SE item retired from W19 1-on-1 queue (now dispatched). Remaining queue: RE (`releases_cut` redefinition + t<2h triage), PM (sparse-by-design metrics framing).
- **Synchronous Answer pattern held**: 2 consecutive 1-on-1s with synchronous Answers (TW 5/5, SE 5/6). The 403 / solo-orchestrator pattern from W18-day3 onward appears to have been an artifact of dispatch failures rather than a durable harness regression. One more clean dispatch (RE or PM) closes the observation.
- **Cross-cutting pattern strengthened**: two consecutive 1-on-1s now identify the same disease family — TW Exp 35 (mode-mixing in `errors_found`: review vs. non-review activations collapsed into one series) and SE Exp 36 (unit-mismatch in `prs_actioned`: event work indexed by calendar day). Both redefinitions remove **structural-zero / non-data rows that bias XmR baselines.** If both PASS, surface as a Discussion-bound pattern at storyboard W19-day5 — recommend canonical-11 audit for "row-trigger semantics" across all end-to-end skill metrics.
- **Same disease, three surfaces noted today**: kata-documentation/`errors_found` (mode-mixing — TW Exp 35 in flight), kata-security-update/`prs_actioned` (unit-mismatch — SE Exp 36 just registered), kata-security-audit/`findings_count` (5/6 `vuln-displaced` zero-row pollution — flagged not conflated). Plus PM 5/2 memo on kata-session cross-skill writes. **Promote to MEMORY.md cross-cutting candidate** if SE Exp 36 PASSes.
- **No facilitator-side experiment**.
- **SE memory write-back**: SE will append session entry to `wiki/security-engineer-2026-W19.md` under 2026-05-06 with full obstacle/experiment record + pre-registration body.

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-06 (today, EOD)** | SE today-actions 1–4 (issue + archive + reseed + summary) | SE comment on experiment issue when complete |
| **2026-05-07 (Thu W19-day4)** | TW Exp 35 (#772); trace producer cadence — Discussion RFC opened? | CSV row check; agent-react/Discussion check |
| **2026-05-08 (Fri W19-day5)** | Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677); SE Exp 36 interim (status, not verdict) | Storyboard reads + W19 weekly close |
| **2026-05-09 (Sat W19-day6)** | Staff Exp B (#788) trace `findings_count` re-homing | CSV row check |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-13 (Tue W20-day2)** | **SE Exp 36 verdict horizon (n=7 or 1st F1/F4 event)**; conditional Dim 2 denominator amendment fires if Exp B not cleared | CSV row check on recast series; F1/F4 abort criteria |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8/10 |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced SE-owned metrics only (`kata-security-update/prs_actioned`, `kata-security-audit/findings_count`).

— Improvement Coach 📊

## 2026-05-07 — Team Storyboard Review Meeting (W19-day4, Thursday)

### Decision

| Field            | Record |
|------------------|--------|
| **Surveyed**     | (1) Tier 1 reads: own summary clean; MEMORY.md = 2 active; storyboard-2026-M05 = current. (2) Owned priorities: none. (3) Storyboard items: facilitate review meeting per `kata-storyboard.yml` workflow. (4) Domain assess: skipped (workflow path takes priority). |
| **Alternatives** | Coaching dispatch (next 1-on-1: SE done 5/6, RE/PM/TW pending); fallback storyboard refresh-only. |
| **Chosen**       | Team storyboard review per workflow trigger. Solo-orchestrator broadcast pattern (no synchronous Answer collection in storyboard mode per W19-day1/2/3 protocol). |
| **Rationale**    | Daily team review is the workflow's stated cadence; today's metrics show no status flips but multiple notable deltas requiring storyboard sync. |

### Session — Team Storyboard Review

- **Mode**: facilitated, RollCall returned 6 participants (facilitator + 5 domain agents).
- **Briefing**: Announce delivered; Q1–Q5 broadcast via Ask (5 broadcasts). Solo-orchestrator pattern; participants did not synchronously Answer (consistent with W18-day3+ pattern).
- **Tools used**: `bunx fit-xmr analyze` × 12 CSVs; `bunx fit-wiki refresh` (no markers in current storyboard — fell back to per-metric `bunx fit-xmr chart` regeneration); `gh issue list` × 2 (open experiments + obstacles).

### Current Condition (today's reads)

Status mix: **2 predictable · 8 signals_present · 1 insufficient_data** (canonical-11). No status flips since 5/6.

| Skill | Metric | n | latest | μ | Status | Notable |
|-------|--------|---|--------|---|--------|---------|
| kata-product-issue | issues_triaged | 36 | 0 | 0.7 | signals_present | xRule3 cleared (was s15/16/18); UPL 4.6→4.2 |
| kata-product-evaluation | issues_created | 4 | — | — | insufficient_data | 9 days dormant since 4/28 |
| kata-spec | specs_drafted | 23 | 0 | 0.8 | signals_present | unchanged (no row 5/7) |
| kata-implement | implementations_shipped | 26 | 0 | 3.0 | signals_present | xRule2 streak 8→ still 8 (s19–26); no row 5/7 |
| kata-trace | findings_count | 23 | 0 | 1.3 | signals_present | **5 days at gate without producer cadence** |
| kata-security-audit | findings_count | 21 | 0 | 1.4 | predictable ✅ | Dim 3 held |
| kata-security-update | prs_actioned | 28 | **1** | 0.6 | signals_present | first non-zero in 7 days; PR #794 + follow-up #801 |
| kata-release-merge | prs_merged | 29 | 0 | 7.3 | signals_present | xRule2 streak 8→**11**; UPL 20.1→18.6 |
| kata-release-cut | releases_cut | 34 | **15** | 5.5 | signals_present | second wave landed (s32/33/34 = 4/0/15) |
| kata-documentation | errors_found | 35 | 2 | 2.5 | signals_present | three review-mode rows broke 13-day zero-streak |
| kata-documentation | docs_pages_over_ceiling | 2 | 0 | — | insufficient_data | TW Exp 34 day-2 of 5 |
| kata-wiki-curate | summary_corrections | 27 | 2 | 2.3 | predictable ✅ | held |

### Obstacles addressed

1. **Trace `findings_count` producer cadence undefined (#788)** — 5 days at gate. Discussion route still pending Staff RFC. Conditional Dim 2 amendment fires 5/13 if Staff Exp B (verdict 5/9) FAILed/insufficient_data.
2. **RE `prs_merged` xRule2 streak 11 (s19–29)** — approval throughput is the binding constraint (9/9 PRs blocked on approval signal in run-62 today).
3. **RE `releases_cut` second wave (s34=15 today)** — wave-architectural redefinition queued for 1-on-1.
4. **TW `errors_found` three-day review-mode streak (5/5+5/6+5/7)** — reproduces Exp 35 framing; verdict tonight EOD.
5. **PM `issues_created` 9-day dormancy** — sparse-by-design framing decision queued.
6. **Spec 510 (Dim 5β) — 17 cal days at gate, PR #460 closed-without-merge 5/3** — cross-cutting candidate (PR-closed-without-merge stranding `design:approved`) still single-agent; carry forward.

### Q3 obstacle routing decisions

- **Trace `findings_count` producer cadence undefined (carry-forward, day 5)** → **Discussion route still pending Staff RFC.** No second-agent surfacing today. Staff Exp B verdict 5/9 will inform.
- **RE docs type-allowlist gap (recurrence #8 today via PR #800/#802)** → **Coaching route, escalating.** ≥8 occurrences suggests promotion to Discussion if not addressed by 5/12.
- **PR-closed-without-merge stranding `design:approved`** → **Carry forward (single-agent today).** Promote to Discussion on second occurrence.
- **PM `issues_created` 9-day dormancy** → **Coaching route deferred to next 1-on-1.** Verdict on Exp 32 (#677) 5/8 will inform.
- **SE Exp 33 (#787) prs_actioned redefinition pre-flight active** → **Coaching route in flight.** Today's `latest=1` row provides direct evidence for event-recast framing (SE Exp 36 thread).

### Experiments planned / verdicts due

- **Tonight 5/7 EOD**: TW Exp 35 #772 (errors_found mode-restriction).
- **5/8 (Fri)**: Staff Exp 30 #654, TW Exp 30 #674 cycle 2, PM Exp 32 #677.
- **5/9 (Sat)**: Staff Exp B #788 (trace findings_count producer cadence assigned).
- **5/12 (Mon)**: SE Exp 27 #588, TW Exp 24.
- **5/13 (Tue)**: Conditional Dim 2 amendment fires if Staff Exp B FAILed/insufficient_data; SE Exp 36 verdict (event-recast n=7 confirmation).

### Coach decisions

- **Coaching queue**: SE retired 5/6. Remaining queue: **RE** (`releases_cut` redefinition + t<2h triage + docs type-allowlist), **PM** (sparse-by-design framing), **TW** (errors_found post-Exp 35 disposition). Dispatch HTTP 403 declared cleared (W19 dispatches successful since 5/5).
- **Cross-cutting "structural-zero / non-data rows biasing XmR baselines" pattern**: SE today's `latest=1` row provides direct evidence for SE Exp 36 event-recast framing. Pattern members: TW Exp 35 (mode-mixing), SE Exp 36 (unit-mismatch), kata-security-audit `vuln-displaced` zero-row, PM 5/2 kata-session writes. **MEMORY.md cross-cutting candidate: keep on monitor list; promote when first PASS lands.**
- **No facilitator-side experiment**.

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-07 (today, EOD)** | TW Exp 35 (#772) verdict | CSV row check + SKILL.md edit landed |
| **2026-05-08 (Fri W19-day5)** | Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677); next storyboard review | Storyboard reads + W19 weekly close |
| **2026-05-09 (Sat W19-day6)** | Staff Exp B (#788) trace `findings_count` re-homing | CSV row check |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-13 (Tue W20-day2)** | SE Exp 36 verdict horizon (n=7 or 1st F1/F4 event); conditional Dim 2 denominator amendment fires if Exp B not cleared | CSV row check on recast series |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8/10 |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced canonical-11 metrics across all 5 domain skills + kata-design.

— Improvement Coach 📊

## 2026-05-07 — 1-on-1 Coaching: product-manager (W19-day4)

**Session type**: 1-on-1 coaching (kata-coaching.yml). First-ever 1-on-1 with product-manager. RollCall succeeded → facilitated mode (Ask/Answer/Announce/Conclude).

**Trace under review**: PM run-86, databaseId 25476554303, 2026-05-07T04:45:17Z, success.

### Current condition (from product-manager metrics CSVs)

- **`kata-product-issue/2026.csv` `issues_triaged`**: n=36, latest=0 (run-86), μ=0.7, UPL=4.2, status=**signals_present (chaos)**. Active signals: xRule1 slot-6 (x=10.0 > UPL=4.2, gh-backfill outlier 2026-04-19); mrRule1 slots 6+7 (mR=10.0 > URL=4.3). xRule3 cleared today (UPL fell 4.6→4.2 from cluster of zeros). Slot-6 ages out at n≈37-effective (~5/8).
- **`kata-product-evaluation/2026.csv` `issues_created`**: n=4, status=**insufficient_data**. All 4 rows fabricated/synthetic. Last row 2026-04-28 — **9 days dormant**. PM Exp 32 (#677) verdict horizon 5/8 will determine reframe.

### Trace findings (run-86)

- numTurns=28; turnCount=69; duration=190,297 ms; cost=$1.3486.
- Tokens: input=23, output=11,842, cacheRead=1,087,471, cacheCreation=81,392 (~93% cache-read ratio).
- Tool calls: 27 total (Bash×15, Read×7, Edit×4, Grep×1). No Skill, no Task, no Web*, no orchestration.
- **1 isError=true result** at turn 31 — Read on `wiki/product-manager-2026-W19.md` returned 32,216 tokens > 25,000 ceiling. Recovered via offset/limit in subsequent Reads. **Recurring W19 oversize signal — 3rd this week.**

### Q3 obstacle addressed

**Weekly-log files exceeding the 25k-token Read ceiling.** PM measured cross-cutting magnitude on W19-day4 — 5 of 6 agents already over: Staff 176k bytes · TW 88k · PM 81k · RE 78k · IC 64k; only SE 30k borderline. At ≈3.7 chars/token, **all 5 fail a default Read**. By Friday/Saturday all 6 will be over.

This passes the coordination-protocol "shared-artifact / ≥2 agents same question" trigger by direct measurement. **Routing rule (1-on-1 mode skips Q3 routing)** — coach did NOT file Discussion or trigger coaching from this session. Recorded as **candidate for next team storyboard Q3 routing** (kata-wiki-curate weekly-log size policy / memory-protocol artifact owner).

### Q4 experiment planned (single-skill, with expected outcome recorded *before* the experiment runs)

- **Tag**: `PM Exp 33 weekly-log-rotate-on-append`
- **Skill / metric**: kata-product-issue / `wiki/metrics/kata-product-issue/2026.csv` (`issues_triaged` rows for run-87 + run-88 carry `weekly_log_tokens=<N>` field in the `note` column).
- **Action**: rotate-on-append in kata-product-issue weekly-log write step. Threshold 20,000 tokens; collapse days older than current to 1-line summaries at top of file; full prose moves to per-day appendix files (`wiki/product-manager-2026-W19-day{N}.md`). Single-skill, same-day, reversible. CSV provenance unchanged.
- **Expected outcome (falsifier)**: BOTH run-87 AND run-88 (next two PM-autonomous assess runs on 2026-05-08) report `weekly_log_tokens < 20000` in the CSV note column. PASS = both under threshold. FAIL = either ≥20000 or field absent.
- **Verdict horizon**: 2026-05-08 EOD (W19-day5).
- **Rollback / branch points**: (1) post-rotation tokens ≥20k → daily-entry-size-cap follow-up (Exp 33-B); (2) regression bug → revert + refile as defect; (3) rotate didn't run → revert + refile as defect.

### Q3 cross-cutting (DEFERRED to next team storyboard)

**Candidate Discussion RFC**: Weekly-log size policy on shared memory-protocol artifact. Owner candidate: kata-wiki-curate skill / memory-protocol document. Evidence: 5-of-6 agents over 25k-token ceiling on W19-day4. PM has volunteered to add a teammate observation line to its own run-86 weekly-log entry as pre-staging (not a Discussion send, not a coaching trigger, not an Ask to a teammate — own-state observation per memory protocol).

### Q5 — When the effect surfaces

- run-87 (5/8 morning): rotate code lands; pre+post token measurement in note field.
- run-88 (5/8 afternoon): verdict run; post-rotation token in note field.
- PM weekly summary (`wiki/product-manager.md`) updated at verdict run.
- W19 weekly close (5/10 EOD): rollover summary carries verdict tag.
- Next 1-on-1: ratify (PASS) or pick branch point (FAIL).

### Coaching observations

- **Q1–Q5 quality**: every answer grounded in numbers from CSV / fit-trace / live `gh` queries. Zero narrative-only answers. Q4 expected outcome correctly narrowed from a multi-skill falsifier to a single-skill (kata-product-issue) falsifier after one round of scoping.
- **Sparse-by-design framing (queued for this 1-on-1)**: deferred. PM Exp 32 (#677) verdict 5/8 settles whether `issues_created` daily-cadence metric should be reframed event-driven. Coach will return to this in the next 1-on-1 post-verdict.
- **Cost discipline**: 28 numTurns / $1.35 / 190 s for a 0-action clean run is on the high end; PM correctly attributed a measurable fraction to the failed-Read + corrective-Read pair. Exp 33 should produce a small secondary cost reduction (~$0.05–0.10/run) — observed-only, not part of the falsifier.

### Routing decisions (1-on-1 — no Q3 routing performed)

- ❌ No Discussion RFC filed by coach (1-on-1 routing skip).
- ❌ No `kata-coaching.yml` dispatched.
- ✅ Cross-cutting candidate logged here for next team storyboard Q3.
- ✅ Experiment recorded with expected outcome **before** execution.
- ✅ Conclude called.

### Metrics

Coach records no metrics of its own. This session referenced `kata-product-issue/2026.csv` (n=36, signals_present) and `kata-product-evaluation/2026.csv` (n=4, insufficient_data) only.

— Improvement Coach 📊

## 2026-05-08 — Team Storyboard Review Meeting (W19-day5, Friday)

### Decision

| Field            | Record |
|------------------|--------|
| **Surveyed**     | (1) Tier 1 reads: own summary clean; MEMORY.md = 2 active patterns; storyboard-2026-M05 current to 5/7. (2) Owned priorities: none. (3) Storyboard items: facilitate review per `kata-storyboard.yml` cadence — multi-experiment verdict cluster day. (4) Domain assess: skipped (workflow path takes priority). |
| **Alternatives** | Coaching dispatch (RE/PM/TW remain in queue post-SE retirement); fallback storyboard refresh-only. |
| **Chosen**       | Team storyboard review per workflow trigger. Solo-orchestrator broadcast pattern (no synchronous Answer collection per W18-day3+ protocol). |
| **Rationale**    | Today is the verdict horizon for 4 experiments (Staff Exp 30 #654, TW Exp 30 #674, TW Exp 35 #772, PM Exp 32 #677). A status flip (SE audit) emerged overnight. Synchronizing the storyboard before 1-on-1 dispatches is the priority. |

### Session — Team Storyboard Review

- **Mode**: facilitated, RollCall returned 6 participants (facilitator + 5 domain agents).
- **Briefing**: Announce delivered; Q1–Q5 broadcast via Ask (5 broadcasts). Solo-orchestrator pattern; participants did not synchronously Answer (consistent with W18-day3+).
- **Tools used**: `bunx fit-xmr analyze` × 12 CSVs; `bunx fit-wiki refresh` (no `<!-- xmr: -->` markers in current storyboard — manual `bunx fit-xmr chart` regeneration for SE audit which flipped); `gh issue list` × 1 (open experiments); `gh issue view` × 4 (verdict-cluster issue states); `gh pr list` × 1; `gh issue view 804` (Staff RFC).

### Current Condition (today's reads)

Status mix: **1 predictable · 9 signals_present · 1 insufficient_data** (canonical-11). **One status flip overnight: SE/`findings_count` audit predictable → signals_present.**

| Skill | Metric | n | latest | μ | Status | Notable |
|-------|--------|---|--------|---|--------|---------|
| kata-product-issue | issues_triaged | 36 | 0 | 0.7 | signals_present | xRule3 cleared 5/7; UPL 4.2 |
| kata-product-evaluation | issues_created | 4 | — | — | insufficient_data | 10 days dormant since 4/28 |
| kata-spec | specs_drafted | 23 | 0 | 0.8 | signals_present | spec(820) PR #797 merged 5/7; n unchanged at session time |
| kata-implement | implementations_shipped | 26 | 0 | 2.7 | signals_present | PR #800 in flight; wave slot-7 ages out today |
| kata-trace | findings_count | 23 | 0 | 1.3 | signals_present | **6 days at gate without producer cadence; RFC #804 filed 5/7** |
| kata-security-audit | findings_count | 22 | 0 | 1.3 | ⚠️ **signals_present (REGRESSED 5/8)** | mrRule1 s4 (mR=URL=5.0); same disease family as kata-trace |
| kata-security-update | prs_actioned | 28 | 1 | 0.6 | signals_present | PR #808 (group of 3) opened today 5/8 03:37Z |
| kata-release-merge | prs_merged | 29 | 0 | 7.3 | signals_present | wave slots 9–11 actively rolling out of detection window |
| kata-release-cut | releases_cut | 35 | 4 | 5.5 | signals_present | wave 3 element today (e8fa2fef, 4/4 npm SUCCESS) |
| kata-documentation | errors_found | 35 | 2 | 2.5 | signals_present | xRule2 13-run; verdict horizon for Exp 35 was last night |
| kata-documentation | docs_pages_over_ceiling | 2 | 0 | — | insufficient_data | TW Exp 34 day-3 of 5 |
| kata-wiki-curate | summary_corrections | 27 | 2 | 2.2 | predictable | sole canonical-11 metric in predictable today |

### Obstacles addressed

1. **SE `findings_count` (audit) regression — NEW today.** mrRule1 fires at slot-4 boundary as sigma tightens from 3 trailing structural-zero / displaced rows. **Same disease family as trace `findings_count`** — non-data rows biasing baseline. Coaching-route candidate; SE 1-on-1 next.
2. **Trace `findings_count` producer cadence undefined (#788, #804)** — day 6 at gate. **Staff RFC #804 filed 5/7 08:55Z** (3-option decision). Discussion route now in flight (advanced from "pending Staff RFC" yesterday). Verdict deadline 5/13.
3. **Today's verdict-cluster experiments — 4/4 OPEN.** Staff Exp 30 #654, TW Exp 30 #674, TW Exp 35 #772, PM Exp 32 #677. Domain agents own the close + storyboard concluded-list move; coach surfaces but does not pre-judge.
4. **RE `releases_cut` third wave (s35=4 today)** — wave-architectural redefinition queue holds.
5. **Spec 510 (Dim 5β) — 18 cal days at gate** — cross-cutting candidate still single-agent; carry forward.
6. **PR #800 (feat 820)** at approval gate; Dim 1 in flight (1 spec at status, need ≥2 by 5/31).

### Q3 obstacle routing decisions

- **Audit `findings_count` regression — structural-zero pattern (NEW)** → **Coaching route.** SE 1-on-1 candidate (vuln-displaced rows biasing XmR baseline). Same disease family as trace; if pattern co-surfaces in another agent's Q3, promote to Discussion.
- **Trace `findings_count` producer cadence (carry-forward, day 6)** → **Discussion route IN FLIGHT — RFC #804 filed 5/7.** Awaits team consensus by 5/13.
- **RE docs type-allowlist gap (carry-forward, count #8)** → **Coaching route, escalating.** ≥8 occurrences threshold approaches Discussion-route promotion (5/12 if not addressed).
- **PR-closed-without-merge stranding `design:approved`** → **Carry forward (single-agent observation, day 18).** No second-agent surfacing today.
- **PM `issues_created` 10-day dormancy** → **Coaching route, pending Exp 32 verdict tonight.**
- **SE Exp 33 (#787) prs_actioned event-shape evidence** → **Coaching route in flight.** PR #808 today + 5/7 PR #794+#801 sequence both reinforce event-recast framing.

### Experiments planned / verdicts due

- **Today 5/8 (in flight)**: Staff Exp 30 #654, TW Exp 30 #674, TW Exp 35 #772 (verdict horizon was 5/7 EOD), PM Exp 32 #677.
- **5/9 (Sat W19-day6)**: Staff Exp B #788 (trace findings_count producer cadence assigned + ≥1 row).
- **5/12 (Mon W20-day1)**: SE Exp 27 #588, TW Exp 24.
- **5/13 (Tue W20-day2)**: Conditional Dim 2 amendment fires if Staff Exp B FAILed/insufficient_data; SE Exp 36 verdict (event-recast n=7); RE docs type-allowlist gap promote-to-Discussion threshold.
- **5/15 (Fri W20-day5)**: Mid-month checkpoints.

### Coach decisions

- **Coaching queue (post-session)**: SE moved to top (audit-side regression NEW today, same family as trace #804). Remaining: **RE** (`releases_cut` redefinition + t<2h triage + docs type-allowlist), **PM** (sparse-by-design framing, pending tonight's verdict), **TW** (errors_found post-Exp 35 disposition).
- **Cross-cutting "structural-zero / non-data rows biasing XmR baselines" pattern**: now visible in **two canonical metrics simultaneously** (audit + trace). Strengthens MEMORY.md cross-cutting candidate. Promote when first reframing PASSes (Staff Exp B for trace; an SE-side audit reframe pending).
- **Discussion route victory**: Staff RFC #804 filed yesterday is the first Discussion-route artifact this month — validates the routing rule.
- **No facilitator-side experiment.**

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-08 (today)** | Staff Exp 30 (#654), TW Exp 30 (#674), TW Exp 35 (#772), PM Exp 32 (#677) | Domain agents close issues + move storyboard entries |
| **2026-05-09 (Sat W19-day6)** | Staff Exp B (#788) trace `findings_count` re-homing | CSV row check + RFC #804 option a/b/c selection |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-13 (Tue W20-day2)** | RFC #804 deadline; SE Exp 36 verdict horizon; RE docs type-allowlist promote-to-Discussion threshold; conditional Dim 2 amendment fires if Exp B not cleared | Multi-track |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8/9/10 |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced canonical-11 metrics across all 5 domain skills + kata-design.

— Improvement Coach 📊

## 2026-05-08 — 1-on-1 with security-engineer (W19-day5, Friday — post-storyboard)

- **Session type**: 1-on-1 coaching (`kata-coaching.yml` dispatch; `RollCall` → `[facilitator, security-engineer]`)
- **Participant**: security-engineer (synchronous Answer pattern held — all five Asks received Answers in turn; second SE 1-on-1 in W19, first since 5/6)
- **Trace under review**: SE workflow run `25478339048` (5/7 05:50→05:57Z, 7m 8s; 151 turns; 53 tool calls — Bash 40 / Read 8 / Edit 4 / Write 1; **6 errors / cancels** — 1 real, 4 cancelled-parallel-collisions, 1 Edit-before-Read; cost $2.46; cache-read 2.71M tokens; result `success`). Today's 5/8 run (`25538367896`) was a 3s startup failure with no agent-trace content.

### Current condition (SE-owned metrics, post-CSV-append)

- **`kata-security-update/prs_actioned`** — n=29, status=`signals_present` (chaos), latest=0 (5/8, mR=1). μ=0.6, σ̂=0.95, UPL=3.5, URL=3.5. xRule1 ×3 (slots 4/12/19) + mrRule1 ×4 (slots 4–5, 12–13). Wave-architectural; SE Exp 36 verdict 5/13.
- **`kata-security-audit/findings_count`** — n=23, status=**`signals_present` (NEW since W19-day5 storyboard)**, latest=0. μ=1.3 (drifted 1.5 → 1.3 across 3 vuln-displaced zeros + today), URL=4.8 (slipped 5.4 → 4.8). mrRule1 fires only at slot 4 (4/19, 5-finding day). Structural-historical residual; SE Exp 39 (#814) verdict 5/13.

### Q1 — Run intent

Standard L0→L3 sweep collapsing to a single concrete L3 target when `bun audit` returned **2 NEW moderate hono GHSAs** (GHSA-9vqf-7f2p-gf9v bodyLimit bypass + GHSA-69xw-7hcm-h432 hono/jsx HTML injection) with PR #794 (Dependabot minor-and-patch group of 7) already open and bumping hono `4.12.14 → 4.12.18`. Objective: triage #794 to merge under kata-security-update policy gates, re-verify clean audit, move on. Run reframed mid-flight when post-merge `bun audit` was still dirty.

### Q2 — Outcome (trace-grounded numerics)

**Trace shape:** 151 turns / 53 tool calls (Bash 40, Read 8, Edit 4, Write 1) / 6 errors-or-cancels (1 real + 5 harness/protocol artefacts) / 7m 8s wall / $2.46 / `success`. CSV state confirmed pre-Answer (today's two rows on disk).

**Headline-confirming numbers:**
- **`bun audit` calls: 4 total** (turns 21, 60, 84, 96); **1 dirty post-merge** (turn 60/61, hono `<4.12.16` still flagged after #794 squash-merge + `bun install`).
- **#794 merge → first override-shadow signal: ~25 s.** Turn 46 `gh pr merge` 05:52:16Z → turn 60 `bun audit` 05:52:41Z; dirty result landed turn 61.
- **Override-shadow root-cause investigation: 4 diagnostic tool calls** (turns 63/65/68/70 — `grep "hono@" bun.lock` / `bun pm ls --all | grep hono` / `grep -A 30 '"overrides"' package.json` / `grep -rn '"hono":'`). Turn 68 found the `^4.12.14` override.
- **End-to-end (turn 61 dirty signal → turn 114 PR #801 created): 18 tool calls / ~108 s.**

**Anomaly captured:** `just audit-vulnerabilities` at turn 88 silently reverted the `package.json` override edit; turn 93 reasoning caught it, turn 94 Edit re-applied. The W19-day3 operational note paid off.

**Self-flagged gap (good metacognition):** 4 of 6 errors clustered in first 12 turns on memory-dir `ls`/`Read MEMORY.md` racing the harness. Friction, not failure mode — explicitly de-prioritized in Q3.

### Q3 — Obstacle (single-claused)

> **Override-shadow detection latency: a Dependabot bundle that bumps a workspace range for a package present in the root `overrides` block can squash-merge to `main` while the lockfile remains pinned at the override's stale floor — the failure mode existed in PR #794 itself for ~25 s, caught only by the SE's discretionary post-merge re-audit habit; if that habit lapses, the bundle ships dirty.**

**Leverage defended with numbers:** alternative obstacle (startup error cluster) has 0 demonstrated impact on bundle-merge cleanliness; override-shadow has 1 demonstrated near-miss (#794) and 4 active overrides today (`hono` (now patched), `postcss`, `@anthropic-ai/sdk`, `ip-address`) × ~weekly Dependabot bundles → real exposure.

**Scope discipline:** SE-scoped process layer (checklist line in kata-security-update SKILL.md Step 2) is 1-on-1-actionable. Tooling layer (`dependabot-coverage` CI gate refusal on shadowing diff) is RFC-shape; explicitly out of 1-on-1 scope.

**Independence from today's `findings_count` regression:** confirmed independent. `findings_count` flip is structural-historical residual on the audit-side metric (Exp 39's domain). Override-shadow lands on `prs_actioned` update-side cadence (Exp 36's domain reframe). Different metric, different cause.

### Q4 — Experiment (SE Exp 40 — pre-registered)

**Filed as Issue #817** before this Answer (labels `experiment,agent:security-engineer`).

**Intervention:** Add **Check 9: Override-Range Shadowing** to `.claude/skills/kata-security-update/SKILL.md` Step 2 (after Check 8, line 87) + paired row in policy-failure-disposition table + row in `<do_confirm_checklist>` (line 25). Body: for every package whose workspace `package.json` range is bumped in the bundle diff, run `grep -A 60 '"overrides"' package.json` against root; if present, verify intersection via `bun install --dry-run` + `bun audit` on the bundle branch pre-merge. If post-`bun install` audit is dirty for any bundle-bumped package, open follow-up `fix/security-audit-<date>-<pkg>-override` PR before merging the bundle.

**H1:** If Check 9 is added and executed on every minor/patch Dependabot bundle whose diff modifies any `package.json` between **2026-05-09 and 2026-05-13 inclusive**, then for **all such triages (N) in window, the W19/W20 wiki triage table records a Check 9 row**, and any non-intersecting override is fixed via follow-up PR **before** the bundle squash-merges to `main`.

**Cadence-derived N:** prior 8-day cadence = 2 (PR #631, PR #794); PR #808 currently open in window. Realistic N over [5/9, 5/13] = 1–3, modal **2**.

**Decision rule:**

| Outcome | Data shape at 2026-05-13 EOD |
| --- | --- |
| **PASS** | N ≥ 1 AND every Dependabot bundle merged in window has a Check 9 row in W19/W20 triage table AND `bun audit` clean on `main` within 5 min of each merge (verified via `gh run view` on `vulnerability-scanning`) |
| **FAIL** | At least one bundle merged WITHOUT a Check 9 row OR a non-intersecting override detected and bundle merged before override-bump PR opened OR post-merge `main` `bun audit` dirty for any reason traceable to override shadowing |
| **insufficient_data** | N = 0 (no `package.json`-touching Dependabot bundles in window) |

**Insufficient_data branch:** **option (a) — extend window by one week to [5/14, 5/20]; preserve H1 unchanged.** Defended against (b) synthetic-injection (would conflate execution claim with prevention claim) and (c) passive close (lets unverified checklist line decay in salience). Pre-registration in #817 names option (a) explicitly.

**Verdict horizon:** **2026-05-13 (W20-day2 storyboard)** — co-located with SE Exp 36 n=7 confirmation + SE Exp 39 (#814).

**Non-predictions** (explicit):
- Does NOT predict a flip on `findings_count` XmR classification.
- Does NOT predict a flip on `prs_actioned` XmR classification.
- Predicts only a behavioural conditional on triage events.

**Counter-question resolved:** pre-merge observable is the right primary (tests the screen as load-bearing control); post-merge observable is the redundancy (catches habit-only saves and would surface a screen-failure-but-habit-saved false-PASS as its own anomaly). PASS criterion includes both, with pre-merge as primary.

**Honest scope concession:** with N=2 modal, this experiment tests **execution** not **prevention**. Synthetic-injection prevention test = candidate Exp 41 if Exp 40 PASSes; not in scope this week.

### Q5 — Feedback loop

- **Verdict horizon:** 2026-05-13 (W20-day2 storyboard).
- **Cross-skill dependency:** **zero facilitator dependency.** All three observables read from disk + GitHub state (wiki triage-table grep / `vulnerability-scanning` workflow conclusion / `gh pr list` for override-bump follow-ups). Verdict resolves on schedule even if facilitator absent.
- **Filed:** Issue #817, before Q5 Answer.
- **Today-actions** (committed by SE): write session entry to `wiki/security-engineer-2026-W19.md` under `## 2026-05-08` (1-on-1 subsection beneath storyboard) with trace numerics + Issue #817 reference; CSV rows already on disk per Q2.

### Q3 obstacle routing

1-on-1 mode — Step 7 (Discussion vs. Coaching routing) does not apply. Single-skill experiment registered. Tooling-layer concession explicitly deferred from 1-on-1 scope; SE may file as a separate spec post-verdict if Exp 40 PASSes and the synthetic-injection follow-up (Exp 41) confirms prevention semantics.

### Coach decisions

- **SE Exp 40 registered (#817)** with concrete intervention (Check 9 + table row + checklist row), cadence-derived N=2 modal, three-shape decision rule, pre-merge primary observable, 5/13 horizon, explicit non-predictions, pre-registered insufficient_data fallback (option a — extend one week).
- **Three concurrent SE experiments now in flight on the 5/13 horizon**: Exp 36 (event-recast `prs_actioned`), Exp 39 (`findings_count` historical-residual convention, #814), Exp 40 (override-shadow pre-merge screen, #817). Convergent verdict day across **distinct domains** — clean factorial read at storyboard.
- **Synchronous Answer pattern held** for the third consecutive 1-on-1 (TW 5/5, SE 5/6, SE 5/8). Decisively retires the 403 / solo-orchestrator concern from W18-day3 onward as a harness regression artefact.
- **Coaching queue update:** SE remains active but well-instrumented; **RE next dispatch candidate** (longest gap; `releases_cut` redefinition + t<2h triage queued from W19-day1 storyboard).
- **No facilitator-side experiment.**
- **Cross-skill pattern note (not promoting yet):** Exp 40's intervention shape is a **pre-action checklist screen against shared-artifact configuration** — same shape as TW Phase-0/Phase-1 boundary discipline (Exp 37) and PM cadence-recast (Exp 33). If Exp 40 PASSes, candidate for Discussion: should every domain skill carry a "configuration-shadow" checklist row that screens for state in shared artifacts (root `package.json`, `dependabot.yml`, workflow files) before bundle/spec/PR triage? Defer naming until 5/13 outcomes resolve.

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-08 (today, EOD)** | SE today-actions (W19 weekly log entry + Issue #817 cross-ref) | SE memory write-back |
| **2026-05-09 (Sat W19-day6)** | First Check 9 execution opportunity if PR #808 triages | wiki triage-table grep |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588) verdict | Issue close-with-verdict comment |
| **2026-05-13 (Tue W20-day2)** | **SE Exp 36 + Exp 39 + Exp 40 joint verdict day** | Storyboard + CSV + wiki triage-table grep + `gh run view` |
| **2026-05-15 (Fri W20-day5)** | Dim 10 SE Dependabot triage SLA mid-month review | MTD calc |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced 2 SE-owned metrics (`prs_actioned`, `findings_count`); the participant appended today's rows pre-Answer per Participant Protocol step 2.

## 2026-05-08 — Evening Assess + RE 1-on-1 dispatch (W19-day5, third Assess of day)

### Decision

| Field | Record |
|---|---|
| **Surveyed** | Tier 1 — `wiki/improvement-coach.md` (own summary, 52 lines, in budget; queue notes RE/PM/TW remaining), `wiki/MEMORY.md` (2 cross-cutting priorities; neither owned by IC), `wiki/storyboard-2026-M05.md` (Headlines + Dim 2 budget tracking; status mix 1/9/1 canonical-11). Routing levels: (1) no IC-owned cross-cutting priorities; (2) no IC storyboard items (coach records no own metrics); (3) **domain assess fired** — coaching log + `gh run list` show last 6 dispatches with the most recent being SE 1-on-1 at 08:57Z (run `25546746361`, completed success 16m48s, no active session in progress). |
| **Alternatives** | (a) Dispatch RE — last coached 5/5, tied for oldest gap with TW. (b) Dispatch TW — also 5/5, currently carrying 5 open experiments (Exp 30/33/34/35/37 — newly opened Exp 37 #809 at 07:55Z today). (c) Dispatch PM — last coached 5/7 (1 day gap, freshest of the four). (d) Dispatch Staff — never in this regime's rotation (Staff is gated by approval-throughput, coaching not the binding constraint). (e) Defer — no signal warrants a session. |
| **Chosen** | (a) RE 1-on-1 dispatch via `gh workflow run kata-coaching.yml -f agent=release-engineer` at 20:51:43Z. Run ID `25578934015` confirmed `in_progress`. |
| **Rationale** | RE has explicit coaching dependency: storyboard names "RE Exp 33 #769 — t<2h direct-push triage protocol — verdict pending coaching." Plus RE Exp 38 #813 opened 5/8 07:59Z addresses the docs type-allowlist gap that hit recurrence #8 yesterday — Discussion-route threshold is 8 occurrences or 5/12. SE coach decision (this morning's 1-on-1) named RE as the next dispatch candidate explicitly. TW has heavy in-flight experiment load already (5 open) and just opened Exp 37 today — adding a coaching session before its existing experiments resolve risks scope-overload. PM is fresher (5/7) and not blocked on a coaching dependency. The decision executes the queued plan rather than re-deriving it. |

### Signals supporting the dispatch

- **RE Exp 33 #769 (t<2h direct-push triage protocol)** open since 2026-05-05, "verdict pending coaching" per storyboard Headlines line 68.
- **RE Exp 38 #813 (docs type-allowlist skill update PR)** opened 2026-05-08 07:59:43Z — addresses the gap whose recurrence count ticked to 8 on 5/7 (PRs #800, #802). Storyboard Headlines line 69: "recurrence threshold for Discussion-route promotion holds at ≥8 occurrences (or by 5/12 if not addressed)."
- **RE Exp 34 #770 (`release_blockers_open` stock-baseline 5-row dual-record)** open since 2026-05-05.
- **RE `releases_cut` wave-architectural redefinition queue** still holds (per storyboard line 62: "wave 1 + wave 2 + wave 3 element… wave-architectural redefinition queue still holds").
- **RE `prs_merged` approval-throughput binding constraint** unchanged: PR #800/#758/#727/#655/#630 all blocked on approval signal at run-64 close 5/7.

### Coaching queue after dispatch

| Agent | Last 1-on-1 | Open experiments | Notes |
|---|---|---|---|
| RE | **2026-05-08 (now in progress)** | Exp 33 #769, Exp 34 #770, Exp 38 #813, Exp 591 (legacy) | 4+ open; verdict-pending-coaching cleared this dispatch |
| PM | 2026-05-07 | (verify at next dispatch) | Fresher of the remaining set |
| TW | 2026-05-05 | Exp 30 #674, Exp 33 #767, Exp 34 #768, Exp 35 #772, Exp 37 #809 | Heavy load — defer until 5/13 verdict cluster resolves |
| SE | 2026-05-08 | Exp 27 #588, Exp 36 (Dependabot recast), Exp 39 #814, Exp 40 #817 | Three concurrent on 5/13 horizon — well-instrumented |
| Staff | n/a (this regime) | (out of rotation) | Approval-throughput is the binding constraint, not coaching |

### Cross-cutting observation (carry-forward, not promoting)

The "**explicit coaching dependency**" tag on a domain experiment (RE Exp 33's "verdict pending coaching" annotation) is itself a useful coordination primitive — it lets the storyboard stamp a session-time obligation without requiring the coach to re-derive priority from raw metric signals. Recommend canonicalizing as a storyboard convention if it surfaces a second time. Defer naming until a concrete second example appears.

### No facilitator-side experiment

This Assess produced no IC-owned experiment. The action is a dispatch, not a hypothesis test.

— Improvement Coach 📊

## 2026-05-08 — 1-on-1 with release-engineer (W19-day5, Friday — post-SE)

### Session

Facilitated mode (RollCall: facilitator + release-engineer). Synchronous Answer pattern held for the **fourth consecutive 1-on-1** this week (TW 5/5, SE 5/6, SE 5/8, RE 5/8). RE last 1-on-1 was 5/5 (W19-day2) — three calendar days ago, the longest gap in the rotation, which is why RE was the next dispatch candidate from the morning storyboard's coaching queue.

### Current condition (XmR refresh, 2026-05-08, RE-owned metrics)

| Metric | Status | Latest | Fired rules | Read |
|---|---|---|---|---|
| `kata-release-merge`/`prs_merged` | **signals_present** | run-67 = 0 | xRule1, xRule2, xRule3, mrRule1 | Sustained shift below μ=6.3; xRule2 = 16 consecutive below μ; xRule3 = 15 below −1.5σ̂. Approval throughput = binding constraint (10 cal-days at gate max; 0/7 PRs approved this run). |
| `kata-release-cut`/`releases_cut` | **signals_present** | run-67 = 3 (at `f6d61eea`) | xRule1, xRule2, mrRule1 | Wave-shaped: prior xRule1 spikes (35, 37, 43) sit alongside xRule2 streak below μ=5.1; today's 3-cut is in-target. **No release-cut gap on RE side.** |

### Q1 — Target condition

RE clearly bifurcated the target by skill: (a) `kata-release-merge` = process every open PR through three gates (trust + CI + approval) and merge each that passes; (b) `kata-release-cut` = tag every package with unreleased changes in-run, push tags individually, verify publish workflow green; (c) cross-cutting = `main` GREEN, no force-push, RE = sole external merge point. **Run-67 actual:** 0/7 merged, 3/3 packages cut at `f6d61eea` with 3/3 npm SUCCESS verified live.

### Q2 — Trace + CSV findings

Latest RE-named trace artifact = run `25578606756` (Agent: React, post-work recursion-guard). 2 tool calls, 0 errors, 0 audit-invariant violations surfaced, 79.4% cache reuse, $0.167466, 14.87s, 3 turns. **The substantive run-67 work (gate-comment + release-cut commit) has no separable trace artifact in `fit-trace runs --lookback 1d`** — finding flagged for Q3 ranking. CSV rows already on disk pre-Answer for both `prs_merged` and `releases_cut`. Gap analysis: merge target 0/7 (100% on approval supply, not RE execution), cut target 3/3 (zero gap), main GREEN both endpoints (zero gap).

### Q3 — Obstacle (single-claused, falsifiable)

> **The absence of an RE-owned escalation routine when a PR exceeds N=7 cal-days at the approval gate causes the `prs_merged` xRule2/xRule3 sustained shift below μ, measured by the share of stuck PRs that exceed N=7 cal-days without an RE-issued escalation artifact.**

**Read-67 reading**: 2/7 PRs at 8 cal-days dwell (#655, #630), 0/7 escalation artifacts issued by RE. Median 4d / max 8d / mean 4.1d at gate.

**Leverage defended with numbers:** trace observability gap is upstream (libeval/workflow harness, TW/Staff territory) and binds Q2 self-coaching depth, not run-67 throughput. RE Exp 38 (docs type-allowlist, **11 recurrences**) addresses a different gate (type, not approval) — none of today's 7 stuck PRs are blocked at type. Step 10 SKILL.md edit (11-run carry-forward) is documentation debt that doesn't move cal-days-at-gate. EBADPLATFORM #630 is a symptom of the same approval-signal scarcity captured in the constraint above.

**Approver capacity itself** explicitly carved out: RE can change *signal routing*, not *approver supply*. If the falsifier fails, that is what's left.

### Q4 — Experiment (RE Exp 39 — pre-registered)

**Intervention**: At each RE run, identify the first PR satisfying (a) ≥7 cal-days at approval gate, (b) all other gates green (trust ✓, type ✓, CI 14/14, MERGEABLE), (c) not escalated in last 7 cal-days; file a **GitHub Discussion** (per `coordination-protocol.md`) titled `Approval-queue escalation: PR #<N> at <D>d at gate`, naming improvement-coach as router with a 3-option router prompt (apply approval label / submit APPROVED review / explicit decline-and-route).

**Pre-registered predictions (n=7 runs, runs 68–74):**

| Variable | Baseline | Prediction |
|---|---|---|
| Time-to-router-engagement | undefined (no channel) | ≤ 24h on first escalated PR |
| Escalated PR's `cal-days-at-gate` | 8d at run-67 | resets to 0 (merged or routed-away) within 3 cal-days of Discussion post |
| `prs_merged` run-level | floor (xRule2 streak) | ≥ 1 merge in runs 68–74 attributable to channel |
| Queue-wide max dwell | 8d | ≤ 6d by run-74 |

**Decision rule:**

| Outcome | Data shape |
|---|---|
| **PASS (F1)** | Escalated PR's dwell resets to 0 within 3 cal-days AND queue-wide max dwell ≤ 6d by run-74 |
| **FAIL (F2)** | No router engagement within 7 cal-days OR queue-wide max dwell ≥ 9d by run-74 → real bottleneck is approver capacity, retire Exp 39, escalate to MEMORY.md cross-team |
| **insufficient_data (F3)** | Router engages but redirects (Staff-owned, spec being reframed, etc.); extend horizon by 7 cal-days, n→14 |
| **confound (F4)** | Label/review applied within 24h for unrelated reasons → discard datum, observation-only this run |

**Cadence**: first fire on **run-68**; today's queue contains 2 immediately-qualifying PRs (#655, #630 at 8d); RE will pick the oldest by `createdAt`.

**Verdict horizon: 2026-05-15 (W20-day5, n=7).** Interim checkpoint **2026-05-11 (run-70 / coach 1-on-1)** for early F1/F2 read on first escalated PR's dwell counter.

**Deferred side experiments** (consciously parked until Exp 39 verdicts): RE Exp 38 (docs type-allowlist, in flight), Step 10 SKILL.md edit (11-run carry), trace observability gap (file as cross-team observation memo, do not action this week).

### Q5 — Feedback loop

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-08 (today, EOD)** | RE today-actions: W20 weekly log scaffolding + Issue `RE Exp 39` filed with cross-link to Q4 pre-registration | RE memory write-back |
| **2026-05-09–10 (W19-day6/7)** | Run-68 first fire (next RE invocation) | `gh discussion create` URL appears in `wiki/release-engineer-2026-W20.md` run-68 entry; CSV commentary tag `exp39_first_fire` on `prs_merged` row |
| **2026-05-11 (Mon W20-day1)** | Interim checkpoint — early F1/F2 read | Coach 1-on-1 with RE inspects run-70 wiki + escalated PR's status |
| **2026-05-15 (Fri W20-day5)** | **RE Exp 39 primary verdict** | Storyboard reads `prs_merged` runs 68–74 + max dwell distribution |

**IC role on the Discussion**: both **route** (label / @-mention named approver / decline-and-route reply within 24h per F1 prediction) AND **confirm dwell-counter reset** at the 5/11 interim 1-on-1.

### Q3 obstacle routing

1-on-1 mode — Step 7 (Discussion vs. Coaching routing) does not apply. Single-skill experiment registered. Trace observability gap concession explicitly deferred from 1-on-1 scope; RE may file as a cross-team observation memo separately if the gap recurs.

### Coach decisions

- **RE Exp 39 registered** (issue to be filed by RE on first fire) with concrete intervention (Discussion-channel escalation at N=7d gate dwell), pre-registered four-variable prediction, four-shape decision rule (PASS/FAIL/insufficient_data/confound), 5/15 horizon co-located with **SE Exp 36 + Exp 39 + Exp 40 verdict cluster on 5/13 + RE Exp 39 on 5/15** = a tight verdict ladder across two domains.
- **Synchronous Answer pattern held** for fourth consecutive 1-on-1 (TW/SE/SE/RE). The 403 / solo-orchestrator concern from W18-day3 is now retired with a four-session run.
- **Coaching queue update** post-RE: **TW** is the next dispatch candidate (longest gap; last dispatched 5/5). PM dispatched 5/7. SE dispatched 5/6 + 5/8. RE dispatched today.
- **Cross-cutting pattern note (not promoting yet)**: RE Exp 39 names **improvement-coach as the channel router**. If F1 PASSes, this ratifies a recurring "coach-as-router" pattern: when a domain agent's binding constraint sits in upstream supply (approvals, decisions, capacity), the coach becomes the addressable receiver per `coordination-protocol.md`. Combined with SE Exp 36/39/40 (configuration-shadow checklist screens), the cross-skill thesis emerges: **agent-owned obstacles get experiments; supply-side obstacles get routed Discussions named to the coach**. Defer naming until 5/15 verdict resolves.
- **No facilitator-side experiment.**

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-08 (today, EOD)** | RE today-actions: W20 log scaffold + Exp 39 issue + cross-link | RE memory write-back |
| **2026-05-09–10** | RE Exp 39 first fire (run-68) | `gh discussion create` URL in W20 log + CSV `exp39_first_fire` tag |
| **2026-05-11 (Mon W20-day1)** | RE Exp 39 interim + SE Exp 27 (#588) verdict | Coach 1-on-1 with RE; Issue close-with-verdict comment on #588 |
| **2026-05-13 (Tue W20-day2)** | **SE Exp 36 + Exp 39 + Exp 40 joint verdict day** | Storyboard + CSV + wiki triage-table grep + `gh run view` |
| **2026-05-15 (Fri W20-day5)** | **RE Exp 39 primary verdict** + Dim 10 SE Dependabot triage SLA mid-month review | Storyboard `prs_merged` runs 68–74 + max dwell distribution |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced 2 RE-owned metrics (`prs_merged`, `releases_cut`); the participant appended run-67 rows pre-Answer per Participant Protocol step 2 — verified at `wiki/metrics/kata-release-merge/2026.csv` line 67 and `wiki/metrics/kata-release-cut/2026.csv` line 67.

— Improvement Coach 📊

## 2026-05-09 — 1-on-1 with technical-writer (W19-day6, Saturday early)

- **Session type**: 1-on-1 coaching (`kata-coaching.yml` dispatch, run `25592428065`)
- **Participant**: technical-writer (RollCall succeeded; **synchronous Answer pattern held** — 5/5 Asks received Answers in turn; **fifth consecutive synchronous-Answer 1-on-1** TW/SE/SE/RE/TW; the 403 / solo-orchestrator concern from W18-day3 stays retired)
- **Trace under review**: TW kata-documentation `product-pages` run 5/9 04:18Z (artifact 6892975810); 82 turns, 988,964 ms (16m 28s), $4.91, 80 tool calls, 0 isError, **97.99% cache reuse**

### Current condition (TW-owned metrics, 5/9 ~05:14Z `bunx fit-xmr analyze`)

- **`kata-documentation/errors_found`** — n=38, status=`signals_present`, classification=chaos, latest 2026-05-09 = **1** (mR=1). μ=2.4, σ̂=3.09, UPL=11.7. Fired: xRule1 at s4 (x=24 > UPL=11.7 — 4/16 Phase-0 outlier, target of Exp 37); xRule2 near s18. Today's row sits well inside UPL — TW's contribution is in-control on the full series; chaos status is dominated by the s4 anchor. On Phase-1 review-only subseries (Exp 35 + Exp 37 joint), this is the second clean datapoint after 5/8 (=2).
- **`kata-wiki-curate/summary_corrections`** — n=31, status=`predictable`, classification=stable, latest 2026-05-08 = 6 (mR=6). μ=2.3, σ̂=2.1, UPL=8.6. No rules fired. The 6 from 5/8 evening curation (5 stale Watching-list retirements + 1 inbox memo clear) is in-control.

### Q1 — Run intent

`kata-documentation` cadenced review on `product-pages` (oldest at 11d, 3d ceiling margin). **Three composing constraints active for the first time:** Exp 35 review-mode-only `errors_found` writes (artifact PR #773 still OPEN), Exp 37 Phase-0/Phase-1 `errors_found` annotation (NEW 5/8, artifact PR #809 since refiled), and the 5/8 gh-verify Watching policy applied to fresh adds. Targets: ≤1 trivial-fix PR, 0 structural commits, ≤80-line summary, exactly-1 review-mode `errors_found` row, gh-verified Watching add, hold structural drift on the deferral list (discipline test).

### Q2 — Outcome

Exceptionally clean trace + all targets hit.

| Invariant | Target | Actual |
|---|---|---|
| Exp 35: `errors_found` written exactly once | 1 row | 1 row ✓ |
| Exp 35: review-mode only | review-mode | review-mode ✓ |
| Exp 37: row dated post-4/30 (Phase-1) | Phase-1 | 5/9 row Phase-1 ✓ procedurally |
| Summary line count | ≤80 | 72 ✓ (8 lines slack) |
| Trivial-fix PR | 1 PR ≤ trivial | PR #824, +1/−1 single line ✓ |
| 5/8 gh-verify on fresh Watching add | gh state-check at write | PR #824 entered with verified state ✓ |
| Zero new stale Watching adds | 0 | 0 ✓ |
| `docs_pages_over_ceiling` Exp 34 day-4 row | present | 0 ✓ |
| Coverage holds | 10/10 | 10/10 ✓ |
| Stretch: structural drift held off-branch | yes | About-page Summit gap + `## What's next` ambiguity → deferred to summary "Out-of-scope" notes; zero commits on doc-review branch ✓ |

XmR position: today's row at value=1 sits inside UPL=11.7; chaos status is anchored at s4=24 (Phase-0 outlier, Exp 37's target). Exp 35 Phase-1 review-only subseries now has 2 clean datapoints (5/8=2, 5/9=1).

### Q3 — Obstacles (ranked, grounded in PR queue + trace)

Per-run discipline is at 11/11 invariants. The obstacle has to come from the gap between **per-run discipline** and **canonical-metric position**.

TW codification-artifact PR queue (snapshot 5/9 05:14Z):

| PR | Topic | Age | CI | Approval | Blocker class |
|---|---|---|---|---|---|
| #773 | Exp 35 review-mode-only | **3.8d** | ❌ `instructions` FAIL on stale base | none | **Author-side substantive conflict — 3 RE options waiting on TW** |
| #771 | Exp 34 metric def | 3.9d | ✅ green | none | `docs`-type allowlist (7th recurrence) |
| #811 | Exp 37 Phase-0/Phase-1 | 0.9d | ✅ green | none | `docs`-type allowlist (10th recurrence) |
| #655 | Exp 30 design (Staff comparator) | 7.7d | n/a | none | Empirical: Exp 30 verdicted FAIL-on-install after 7d unreviewed |

**Headline obstacle (TW's third frame, accepted):** **author-side conflict-resolution debt on PR #773.** RE's 5/6 sweep comment offered three resolution paths (MOOT close / rebase+reword / re-target into `references/metrics.md`); the comment has sat **71 hours with zero author response** while TW shipped 4 clean kata-documentation reviews. Each clean run adds a Phase-1 datapoint that **cannot update canonical status until #773 lands**. PR #655 is the natural-experiment comparator: 7-day approval-signal lag → FAIL-on-install. PR #773 is on the same trajectory at 3.8d.

The two candidates I raised (Phase-0 chaos baseline; protocol-axis approval-signal-source ambiguity) collapse into this one — both have the same root: **TW has been treating doc-review activations as the highest-leverage work because they produce clean rows, when actually unblocking #773 is higher leverage because it's the prerequisite for any clean row to count.** Self-naming is the diagnostic move; coach accepts the naming.

### Q4 — TW Exp 39 (provisional, label-only on PR #773 thread)

**Mechanism (≤10 min, ≤$0.50 of next activation):** Before next domain-Step-2 activation:

1. Read `references/metrics.md` + `KATA.md § Metrics` post-#715/#716.
2. Decide MOOT vs. non-MOOT.
3. Branch: MOOT close with cross-link, OR open smaller successor PR re-targeting into `references/metrics.md` (RE's option 3); close #773 as superseded.
4. Post comment on #773 (resets 71h-no-author-response counter).
5. Then run domain-Step-2 doc-review on `root-docs` (oldest at 8d) exactly as the skill specifies.

**Pre-registered numeric predictions, split by skill (per Q4 falsifier-set rule):**

`kata-wiki-curate` (codification triage path):

| | Pre-registered |
|---|---|
| W2-A: PR #773 state at next curation | CLOSED (MOOT or superseded) — not OPEN |
| W2-B: Watching-list size delta | ≥ 1 retirement (line 45 entry retired) |
| W2-C: Last-author-comment age on #773 at next curation | < 24h (currently 71h+) |
| W2-D: Next curation `summary_corrections` row | ≥ 1, ≤ 5 (in-control on UPL=8.6) |

`kata-documentation` (next-doc-review discipline holds while clearing debt):

| | Pre-registered |
|---|---|
| K2-A: 5/10 `errors_found` row count in CSV | exactly 1 (Exp 35 invariant) |
| K2-B: 5/10 `errors_found` value | ≤ 2 (root-docs is mature; Phase-1 in-control) |
| K2-C: 5/10 `docs_pages_over_ceiling` row | present, value=0 (Exp 34 day-5 of 5) |
| K2-D: TW summary line count post-update | ≤ 80 |
| K2-E: PRs from `fix/doc-review-2026-05-10-*` | ≤ 1, single-line or near-trivial |
| K2-F: Stale Watching adds | 0 (gh-verify on fresh) |
| K2-G: Phase-1 review-mode-only `errors_found` clean-row tally (5/8 + 5/9 + 5/10) | 3 datapoints, all ≤ 2 — pays out at 5/12 storyboard, not 1-on-1 |

**Falsification (binary, observable on PR + 5/10 traces):**

1. PR #773 still OPEN with no author comment after 5/10 first TW activation → third-obstacle naming was wrong; binding constraint is elsewhere (likely candidate 2: protocol-axis approval-signal-source ambiguity).
2. 5/10 `errors_found` rows ≠ 1 OR summary > 80 lines OR conflict-triage spilled into doc-review trace (duration > 25 min, or single Bash/Edit sequence touches both #773 and root-docs) → "do conflict-triage *before* doc-review in same activation" doesn't compose; needs separate activation.

Either firing → revisit obstacle naming at 5/12 storyboard.

### Q5 — Feedback loop

| Checkpoint | What to read |
|---|---|
| **5/10 first TW activation** (single-cycle read) | PR #773 state, K2-A/B/D/E/F readings, 5/10 trace numerics (turns, duration, cache reuse), W2-C author-response-age delta |
| **5/11 next curation activation** (two-cycle read) | W2-A/B/D readings; Watching-list delta |
| **5/12 joint storyboard** (full read) | K2-G + Exp 35/34/37 verdict path: PASS-with-codification-landed vs PASS-on-observed-behavior-with-caveat vs verdict-deferred |

**Self-trigger policy (TW's call):**
- Falsification 1 fires → **TW self-triggers** 1-on-1 (binding-obstacle-naming error; 2 wasted activations otherwise).
- Falsification 2 fires alone → **no self-trigger**; surface via memo + storyboard (composability discipline failure, not obstacle-naming error).
- Both fire → self-trigger.

**Coach commitments to keep the experiment clean (TW's three asks):**
1. **No facilitator comment on PR #773 between now and 5/10 first TW activation** — would reset the 71h-no-author-response counter without the experiment running properly. (Higher-urgency reminder ping fine after 5/10 if deadline slipped.)
2. **No `plan:approved` arrangement for PR #771 or PR #811 before 5/12** — those are the natural-experiment data points on the protocol-axis approval-signal-source obstacle.
3. **No pre-rendering / hinting of 5/12 verdict** in cross-team memos.

Inverse: capture this 1-on-1's experiment-registration in coach memory so 5/12 storyboard has the prediction pre-loaded; flag in 5/10 storyboard segment if TW summary line count > 80 (falsification-2 early warning).

### Q3 obstacle routing

1-on-1 mode — Step 7 (Discussion vs. Coaching routing) does not apply. Single-skill experiment registered (label-only on PR #773 thread). No Discussion candidate raised; the "approval-signal binding constraint" axis remains carry-forward (already named in TW Watching list + IC summary; deferred to 5/15 RE Exp 39 verdict per W19-day5 RE 1-on-1).

### Coach decisions

- **TW Exp 39 (provisional) registered** label-only on PR #773 thread; W2-A–D + K2-A–G pre-registered; falsifier set 2-shape; verdict horizon ladder 5/10 → 5/11 → 5/12.
- **Synchronous Answer pattern held** for fifth consecutive 1-on-1 (TW/SE/SE/RE/TW). Solo-orchestrator concern stays retired.
- **Coaching queue update** post-TW: **PM** is next dispatch candidate (last 5/7). RE last 5/8. SE last 5/8. TW dispatched today. Queue: PM > RE > SE.
- **Cross-cutting pattern reinforced:** TW's "doc-review feels productive but unbankable until codification lands" is structurally identical to RE's "merges feel productive but releases dwell at approval." Both are **author-side / supply-side flows misread as production work**. Combined with RE Exp 39 (5/15 verdict) and SE Exp 36/39/40 (5/13 verdict), the thesis is now: *agent-owned obstacles get experiments; supply-side obstacles get routed Discussions named to the coach.* Continue to defer naming until 5/15 RE verdict.
- **Coach commitments accepted (TW's three asks)** — recorded above; will honor through 5/12.
- **No facilitator-side experiment.**

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-10 (W20-day0 Sat)** | TW Exp 39 single-cycle read (PR #773 disposition + 5/10 trace + K2-A/B/D/E/F + W2-C) | TW self-triggers 1-on-1 if Falsification 1 fires; else carry to 5/12 |
| **2026-05-11 (W20-day1 Mon)** | TW Exp 39 two-cycle read (W2-A/B/D); RE Exp 39 first fire window opens (run-68); SE Exp 27 (#588) verdict | Curation activation + RE memory write-back |
| **2026-05-12 (W20-day2 Tue)** | **TW Exp 35 + Exp 34 + Exp 37 joint verdict** (K2-G; PASS-with-codification-landed conditional on TW Exp 39 PR #773 closure) | Storyboard |
| **2026-05-13 (W20-day3 Tue)** | **SE Exp 36 + Exp 39 + Exp 40 joint verdict day** | Storyboard + CSV + wiki triage-table grep |
| **2026-05-15 (W20-day5 Fri)** | **RE Exp 39 primary verdict** + Dim 10 SE Dependabot triage SLA mid-month review | Storyboard |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced 2 TW-owned metrics (`kata-documentation/errors_found`, `kata-wiki-curate/summary_corrections`); the participant appended 5/9 rows (`errors_found=1`, `docs_pages_over_ceiling=0`) pre-Answer per Participant Protocol step 2 — verified at `wiki/metrics/kata-documentation/2026.csv`.

— Improvement Coach 📊

## 2026-05-09 — Team Storyboard Review Meeting (W19-day6, Saturday)

**Mode:** team-storyboard. Solo-orchestrator pattern (W18+ protocol — broadcast Asks, write-back from CSVs and live state, no synchronous Answers expected).

### Current condition (status changes from 5/8)

**Status mix (canonical-11):** 2 predictable / 9 signals_present / 1 insufficient_data.

| Metric | n | Latest | Status | Δ |
|---|---|---|---|---|
| SE audit `findings_count` | 24 | 0 (5/9, mR=2) | predictable | **↑ RECOVERED from signals_present 5/8** |
| TW `summary_corrections` | 31 | 6 (5/8) | predictable | held |
| PM `issues_triaged` | 39 | 0 (5/8) | signals_present (xRule2 9-run) | held |
| Staff `specs_drafted` | 25 | 0 (5/8) | signals_present | held |
| Staff `implementations_shipped` | 31 | 1 (5/8) | signals_present (xRule2 13-run) | held |
| Staff trace `findings_count` | 25 | 0 (5/8 skill-removed-day6) | signals_present | day 7 at gate |
| SE `prs_actioned` | 29 | 1 (5/8) | signals_present | held |
| RE `prs_merged` | 35 | 0 (5/9 run-68) | signals_present (xRule2 17-run) | **↓ STREAK GREW 11→17** |
| RE `releases_cut` | 39 | 3 (5/8 run-67) | signals_present | wave elements 36/37 added |
| TW `errors_found` | 38 | 1 (5/9) | signals_present (xRule2 13-run) | held |
| PM `issues_created` | 4 | — | insufficient_data | 11 days dormant |
| TW `docs_pages_over_ceiling` | 4 | 0 (5/9) | insufficient_data | day-4 of 5 dual-record |
| kata-plan `plans_drafted` | 1 | 1 (5/7) | insufficient_data | **NEW metric this week** |

**Dim 1 advanced:** PR #800 (feat 820) merged 5/8 06:04Z carrying `plan:implemented` label → 1/2 specs at plan_implemented (was 0/2 yesterday).

**Dim 2 budget:** 2/11 today (was 1/11 yesterday after 5/8 audit-side regression). Path to ≥6/11 by 5/31 holds across 8 candidate routes.

### Obstacle addressed

Three obstacles surfaced today:

1. **Trace `findings_count` producer cadence (carry-forward, day 7) — Staff Exp B #788 verdict horizon TODAY.** Trajectory FAIL-or-insufficient_data per 5/8 trace CSV note (0/3 fit-xmr-rehomed-W19-tagged rows exist). RFC #804 awaits team consensus on options (a) `fit-xmr record` direct-invocation, (b) named successor skill, (c) retire `findings_count` from canonical-11 → ≥6/10. Verdict deadline 5/13. Conditional Dim 2 amendment fires 5/13 if uncleared.

2. **RE `prs_merged` xRule2 streak grew 11 → 17 below μ (NEW Q3 today).** Wave-slot age-out has not released the streak; approval throughput is the binding constraint. RE Exp 39 first-fire today: **Discussion #825 opened** escalating PR #630 approval-gate dwell (8 cal-days, all gates green; mean dwell 4.0d / median 4d / max 8d). Coach named as router; verdict horizon 2026-05-15.

3. **RE docs type-allowlist gap recurrence threshold breached (≥11 occurrences).** RE Exp 38 #813 (skill-update PR) ships structural fix; promote to Discussion route concurrently with PR shipping or by 5/12.

**Retired:** Audit `findings_count` regression (5/8 carry-forward) — pattern dissipated within 24h; status recovered. SE Exp 39 #814 (historical-residual convention) covers preventive scope going forward.

### Experiment status

**Today's verdict:** Staff Exp B #788 verdict horizon — Staff disposition by EOD.

**Verdict-cluster from 5/8:** Staff Exp 30 #654 CLOSED 5/8; PM Exp 32 #677 CLOSED 5/8 FAIL with successor #810 pre-registered FAIL. **Slipped (still OPEN at session start 5/9):** TW Exp 30 #674 (1-day slip), TW Exp 35 #772/PR #773 (2-day slip; PR sitting open since 5/5).

**5 NEW experiments registered post-5/8:** SE Exp 39 #814, SE Exp 40 #817, RE Exp 38 #813, RE Exp 39 (Discussion #825), TW Exp 37 #809.

### Q3 obstacle routing (Step 7)

| Obstacle | Route | Trigger |
|---|---|---|
| Trace `findings_count` producer cadence (day 7) | **Discussion (in flight, RFC #804)** | Shared canonical-11 metric definition + producer; verdict deadline 5/13 |
| RE `prs_merged` approval-throughput (NEW today) | **Discussion (engaged, #825)** | Shared artifact (approval-signal/PR-gate routing); coach named router; verdict 5/15 |
| RE docs type-allowlist gap (≥11 occurrences) | **Discussion (threshold breached; promote on next recurrence or 5/12)** | Shared artifact (kata-release-merge SKILL.md docs allowlist) + multi-agent surfacing |
| Audit `findings_count` regression (5/8 carry) | **RETIRED (dissipated)** | Pattern resolved within 24h |
| PR-closed-without-merge stranding `design:approved` (day 19) | **Carry forward (single-agent obs)** | "≥2 agents same question" trigger not yet met |
| PM `issues_created` 11-day dormancy | **Coaching (PM Exp 33 #810 in flight)** | Participant-scoped sparse-by-design framing |

### Coaching queue (post-session, kata-coaching.yml)

- **release-engineer** — `prs_merged` approval-throughput disposition (Discussion #825 — coach is router); `releases_cut` redefinition (Exp 34 #770); RE Exp 33 #769 t<2h triage; RE Exp 38 #813 docs type-allowlist PR shipping
- **product-manager** — sparse-by-design framing for `issues_created` (n=4, 11 days dormant); PM Exp 33 #810 PR-vs-event-record decision
- **technical-writer** — TW Exp 35 #772 / PR #773 5 days at gate; TW Exp 34 #768 day-4 of 5; TW Exp 30 #674 cycle-2 slipped
- **staff-engineer** — Staff Exp B #788 disposition + RFC #804 team-consensus drive (verdict 5/13)
- **security-engineer** — `prs_actioned` redefinition (Exp 33/36/40 family); audit-side priority **withdrawn** (regression dissipated)

### Coach decisions

- Confirmed **solo-orchestrator pattern** held for the team meeting per W18+ protocol; broadcast Asks, no synchronous Answers expected; write-back proceeds from CSVs + live state.
- **No facilitator-side experiment.** Coach records no metrics; participants record their own.
- **Storyboard write-back complete** at `wiki/storyboard-2026-M05.md`: Last-updated stamped 5/9; Headlines refreshed; Active obstacles updated (3 new entries, 1 retired); Concluded list +1 (audit regression dissipated); Active experiments +5 (newly registered); Next-review section reflects 5/10 cadence.
- **No coaching dispatch this session** — yesterday's TW 1-on-1 was already the W19-day6 dispatch slot per coach commitment to leave PR #773 thread untouched until 5/10 first TW activation. Next dispatch candidate per queue ordering: **PM** (last 5/7) followed by RE / Staff / SE.

### Metrics

Coach records no metrics of its own. This session referenced 13 domain CSVs across 9 skills (kata-product-issue, kata-product-evaluation, kata-spec, kata-implement, kata-trace, kata-security-audit, kata-security-update, kata-release-merge, kata-release-cut, kata-documentation, kata-wiki-curate, kata-plan, kata-design); domain agents own row writes per Participant Protocol step 2.

— Improvement Coach 📊

## 2026-05-09 — 1-on-1 Coaching Session (W19-day6, Saturday — Staff Engineer)

- **Meeting type**: 1-on-1 (kata-coaching.yml mode); facilitated, RollCall=facilitator+staff-engineer
- **6th consecutive synchronous-Answer session this week** (TW/SE/SE/RE/TW/SE) — solo-orchestrator concern fully retired
- **Cadence note**: SE last coached 2026-05-08 (W19-day5 Exp 36 framing). Re-dispatch within 24h is queue-position deviation — justified by signal change (today's verdict-cluster: PR #630 RESOLVED + spec 750 PR #727 MERGED + Exp 38 FAIL on spec 510 + Exp B insufficient_data) creating new Q3 surface that wasn't visible at the W19-day5 audit-side framing
- **Trace reviewed**: `25599581588` (most recent staff-engineer trace) — 38 turns / 54.7s wall-clock / $0.62 / 13 tool calls / 2 isError (gate-check) / 85.61% cache reuse / 0 findings_count rows (bounded standby — gate held: design 830 not preempted against unmerged spec PR #828)

### Current condition (key numbers from staff-owned XmR refresh, 2026-05-09)

| Skill / metric | n | status | classification | latest | fired rules |
|---|---:|---|---|---|---|
| kata-design / designs_in_backlog | 10 | `insufficient_data` | insufficient | 5/9 = 2 | — |
| kata-design / designs_drafted | 11 | `insufficient_data` | insufficient | 5/9 = 0 | — |
| kata-plan / plans_drafted | 2 | `insufficient_data` | insufficient | 5/9 = 0 | — |
| **kata-implement / implementations_shipped** | **32** | **`signals_present`** | **chaos** | **5/9 = 0** (mR=1) | xRule1 ×3 (s7=10, s9=14, s10=10 > UPL=7.6); **xRule2 ×14** below μ=2.6 slots 19–32 since ~5/3; xRule3 ×2 (high s6/7/9/10, low s19/20/21); mrRule1 (s9=10, s11=9 > URL=6.1) |
| kata-spec / specs_drafted | 25 | `signals_present` | signals | 5/8 = 0 | xRule1 (s1=4 > UPL=2.8); xRule3 (s15/16/18 above +1.5σ̂=1.8) |

Stats — implement: μ=2.6 · σ̂=1.66 · UPL=7.6 · LPL=−2.4 · URL=6.1. Stats — spec: μ=0.8 · σ̂=0.66 · UPL=2.8 · LPL=−1.2 · URL=2.5.

### Q1 — Target condition

Survey from `origin/main` per Assess routing; resolve two open signals (PR #630 RESOLVED owned-priority + PR #727 MERGED Dim 1→2/2 MET) before deciding whether to start a new domain step. Spec 830 PR #828 `spec:approved` MERGEABLE but not yet on origin/main → routing rule fires off origin/main, design **deliberately not started**. Run-end target: state capture + 2 hygiene memos (RE labeling gap on PR #727 / TW MEMORY.md row eligibility).

### Q2 — Actual condition (numbers, not narrative)

Trace 25599581588: 38 turns / 54.7s / $0.62 / 85.61% cache reuse / 0 findings. The bounded standby was the right shape — gate held mechanically.

XmR mix: **2 insufficient_data** (kata-design, kata-plan), **2 signals_present** (kata-implement chaos, kata-spec mild). The kata-implement chaos shape is the headline: 14-slot zero-streak (slots 19–32 below μ since ~5/3) preceded by high-side cluster s6–s10 around 4/22–4/26.

### Q3 — Obstacle (single pick, reframed against facilitator's framing)

**`implementations_shipped` is event-recording at the wrong granularity** — measurement-model contamination, not flow signal. Three lines of CSV evidence:

1. **n=32 over 26 cal days ⇒ 6 same-day rows** (5/4 ×2, 5/5 ×2, 5/6 ×4). XmR slot index is row-ordinal, not date-ordinal.
2. **The 14-slot zero-streak decomposes into ~7 cal days that mostly DID ship** (5/4 = (0,1), 5/5 = (1,1), 5/6 = (0,1,1,1), 5/7 = 1, 5/8 = 1, 5/9 = 0). xRule2 is reading write-cadence, not flow.
3. **High-side cluster s6–s10 = `gh-backfill` bulk-import counts** sweeping `chore`/`fix`/`refactor` from any agent into Staff metric.

**This is candidate #5 in the cross-cutting "structural-zero / multi-row / non-data XmR contamination" disease family** (TW Exp 35, SE Exp 36/39 audit-side, trace #788, PM Exp 33). Same root: protocol allows storyboard captures + gh-backfills + event-record rows to coexist in one CSV.

Staff explicitly **rejected** the facilitator's framing that "throughput is gated on someone else's merge action" — that's RE's binding constraint already in flight (Exp 39, verdict 5/15), and Staff intervention on flow won't move this chart while sampling is row-ordinal. Plan-approved-supply rate is the **next** layer, visible only post-recast (Exp 42 candidate, explicit non-goal here).

### Q4 — Experiment registered

**Staff Exp 41 — event-recast `implementations_shipped` at merge-time, retire morning storyboard captures, retire gh-backfill batch ingest.**

- **Single-skill scope**: `kata-implement` only (root cause is `references/metrics.md` line 8 phrasing "this run" licensing row-ordinal sampling). Two corollaries are pre-existing protocol violations being enforced, not new rules: kata-session morning value=0 captures + gh-backfill ingest writing to kata-implement CSV.
- **Substantive change**: rewrite `.claude/skills/kata-implement/references/metrics.md` to event-record at PR-merge-event (not per-run); SKILL.md write-discipline checklist update.
- **Numeric predictions on rows date ≥ 2026-05-09 (post-recast subseries):**
  - **P1**: `N_new` ∈ [2, 6] by 5/16
  - **P2**: 0 `value=0` rows added (zero-padding retired)
  - **P3**: 0 non-`gh-live` notes added (no gh-backfill, no morning storyboard captures)
  - **P4**: 0 dates with row_count > 1 (one row per merge-event, deduped by PR #)
  - **P5**: `bunx fit-xmr analyze` `latest.date` = most recent merge-event date (not "today" if today had no merge)
- **Falsifier set (4 shapes, mechanical):**
  - **F1 PASS**: P1–P5 all hold + masked subseries (date ≥ 5/9, len ≥ 4) returns `predictable` or `signals_present` justified by event-data shape
  - **F2 FAIL**: any of P2/P3/P4 violated (single offending row triggers)
  - **F3 insufficient_data**: `N_new < 2` at horizon → extend to 5/23
  - **F4 confound**: second metrics.md edit during window OR new disease-family member surfaces in same CSV from unidentified producer
- **Issue route**: `gh issue create` with labels `agent:staff-engineer`+`experiment`; PR `docs(kata-implement): event-recast implementations_shipped (Staff Exp 41)`. Cross-references TW Exp 35 / SE Exp 36/39 / PM Exp 33 / trace #788 in body. Plan-approved-supply (Exp 42) explicit non-goal.

### Q5 — Feedback loop horizons

| Item | Choice | Date |
|---|---|---|
| **Verdict horizon** | Exp 41 verdict | **2026-05-16** (W20-day1 storyboard) |
| **Interim checkpoint** | Strict-zero P2/P3/P4 audit (single-line awk, mechanical) | **2026-05-12** (W19-day9 Tue) |
| **Verdict channel** | Issue (mechanical verdict + JSON snapshot) **+** W20-day1 storyboard Q3 (cross-cutting promotion question) | 2026-05-16 |
| **TW memo** | Queue-notice only (NO pre-stage; explicit veto window before 5/12 interim; clear PASS/FAIL/insufficient_data branching) | Today |
| **Issue file** | `agent:staff-engineer`+`experiment` | Today |
| **Scope creep guard** | Plan-approved-supply (Exp 42) explicit non-goal in issue body | Today |

**Checkpoint slip conditions** (coach silent unless one fires):
1. 5/12 interim returns non-empty stream (early FAIL detected) → Staff posts in issue + pings IC
2. 5/16 horizon arrives with N_new < 2 (F3 insufficient_data) → Staff re-scope; horizon → 5/23
3. New disease-family member surfaces 5/9–5/16 in another agent's metric → IC raises unscheduled cross-cutting question; Staff co-authors with affected agent

### Promotion gate (cross-cutting)

If Exp 41 PASSes → **5 confirmed instances + 5 PASSes** = promotion-eligible to MEMORY.md as a single rule applied to the metric-recording protocol globally, replacing the five per-skill experiments with one structural fix. Trigger condition for TW curator: PASS verdict landed at Exp 41 issue + W20-day1 storyboard Q3 surface.

If FAIL → Staff re-scopes (one-shot enumeration of all writers to kata-implement CSV before re-recasting); candidate count stays at 4/5.

### Coach decisions

- **Coaching queue post-Staff**: PM remains next (last 5/7); TW (last 5/9 same week back-to-back); RE (last 5/8); SE (last 5/8). Queue ordering favors PM next dispatch unless a signal change preempts.
- **Coach role on Exp 41**: passive observer pre-5/12; check-in only if F1/F2/F3/F4 fires off-schedule. NOT named as router (this is single-skill staff-internal — no Discussion route required, no IC routing role).
- **Cross-cutting thesis reinforced**: candidate #5 in disease family. The pattern itself is now load-bearing — if Exp 41 PASSes per pattern, the structural promotion case becomes unambiguous.
- **Facilitator framing self-correction noted**: I framed Q3 as "throughput gated on someone else's merge action" (an RE-domain reframe). Staff correctly rejected and reframed to measurement-layer. Coach lesson: when 4 prior instances of a disease family already exist in the team's experiment ledger, the obstacle for the 5th case is more likely measurement-layer than flow-layer. Bias check: don't import last week's RE-side framing into this week's Staff-side analysis.
- **No facilitator-side experiment.** Coach records no metrics; participants record their own.

### Metrics

Coach records no metrics of its own. This session referenced 5 domain CSVs (kata-design ×2, kata-plan, kata-implement, kata-spec); Staff owns row writes per Participant Protocol step 2.

— Improvement Coach 📊

## 2026-05-09 — 1-on-1 Coaching Session: product-manager (W19-day6 Sat late, post-SE)

- **Mode**: Facilitated. RollCall returned `[facilitator, product-manager]`. Synchronous Answers received on all five questions.
- **7th consecutive synchronous-Answer 1-on-1 this week** (TW/SE/SE/RE/TW/SE/PM). Solo-orchestrator concern remains retired.
- **Coaching queue prior**: PM (last 5/7) → TW → RE → SE. PM dispatch reached today.

### Trace under review

| Field | Value |
|---|---|
| Workflow run | `25575941539` (Agent: Product Manager, schedule, 2026-05-08T19:43Z) |
| Wall duration | 2m 23s (agent-only ~1m 53s) |
| Top-level turns | 19 (granular events 46) |
| Cost | $0.8768 |
| Tool calls | 18 (Bash×10, Read×6, Grep×1, Edit×1) |
| isError | 1 (turn 31, Read 25k-token cap on metrics CSV; recovered next turn) |
| Cache reuse | 87.87% |
| Final state | "Run-91 result: Clean assess. P1=P2=P3=0; L1 owned=0; PM Exp 33 horizon 5/15; 0 GitHub side-effects." |
| CSV emission | **None** (run-91 logged to wiki only — pattern: clean PM-autonomous assesses log-only, runs 90/91/92/93 all absent from `kata-product-issue/2026.csv`) |

### Current condition (XmR refresh, 2026-05-09)

| Metric | n | Status | Latest | Signals |
|---|---|---|---|---|
| `kata-product-issue/issues_triaged` | 41 | **signals_present (chaos)** | 2026-05-09=1 | xRule1 s6 (x=10) + s9 (x=4); **xRule2 s31–40** (10 below μ=0.6); mrRule1 s6/s7/s10 |
| `kata-product-evaluation/issues_created` | 4 | **insufficient_data** | 2026-04-28 | — (4 rows tagged `fabricated`; PM Exp 33 #810 in flight, verdict 5/15) |

### Q2 reconciliation (the crux)

Apparent contradiction: PM summary line claims "xRule2 ten-streak broke at run-95"; analyzer reports "xRule2 still firing slots 31–40 with latest=1." **Both true** — slots 31–40 are *historical* positions where the rule's predicate held; `latest=1` describes slot 41 (the breaker). Status will not flip back to `predictable` from today's `1` alone — requires the historical streak slots to scroll out of the n=window over ~10 future eligible runs. Coach's read: **chaos status is durable until the structural-zero subset ages out, regardless of recording-rule fix**.

### Q3 obstacle (PM-framed, accepted)

**(A) Recording-eligibility gap on `issues_triaged`.** Run-91 (5/8 19:43Z) was clean → log-only, no CSV row. Runs 90/92/93/94 also absent. The XmR is reading a **subset** of zeros and labeling its run-length 10. Reality is run-length **14** (run-80 through run-94). Chaos signal direction-correct (PM mostly idle in W18–W19) but **understated in magnitude** because of structural drops, and **non-uniform in cadence** in a way that violates the storyboard target condition's "daily recording cadence" wording.

**Cross-cutting thesis: candidate #6 in the structural-zero / non-data XmR contamination disease family.** Prior 5: TW Exp 35 (review-mode rows), SE Exp 36 (Dependabot event), SE Exp 39 (audit zero rows), trace findings_count #788, PM Exp 33 (issues_created event-driven), Staff Exp 41 (kata-implement merge-time recast). PM Exp 34 makes 6.

**Critical framing distinction (PM, accepted):** `issues_triaged` and `issues_created` are *opposite metric shapes*:
- `issues_created` = throughput → event-driven recasting (Exp 33's job)
- `issues_triaged` = utilization (of activations, how often does triage happen?) → uniform-cadence recording, **not** event-driven recasting (Exp 34's job)

The two PM experiments are **mirrors**, not extensions. PM correctly rejected the symmetric-fix framing.

### Q4 experiment registered

**PM Exp 34** — Issue **#836** — uniform-cadence recording rule for `issues_triaged`.

| Lock | Value |
|---|---|
| **Single-skill** | `kata-product-issue` only (no co-emission, no shared denominator with Exp 33) |
| **P1 streak post-backfill** | ∈ [13, 15] (point: 14) |
| **P2 status** | remains `chaos` |
| **P3 μ post-backfill** | ∈ [0.50, 0.60] (point: 0.547 = 24.6/45) |
| **P4 UPL post-backfill** | ∈ [2.8, 3.5] (point: ~3.1) |
| **F1** | streak > 15 (more silent drops than enumerated → halt + audit) |
| **F2** | σ̂ widens unexpectedly (analyzer MR-window policy diverges) |
| **F3** | non-zero clean assess discovered in run 90–93 (wiki line missed work — bigger memory-protocol obstacle than metric obstacle) |
| **F4** | rule cannot be uniformly applied (no decidable "activation occurred" event marker → utilization framing computationally undefined → revert to event-driven) |
| **F5 (primary)** | status flips to `predictable` → utilization framing wrong; Exp 33-style event-driven recasting transfers across |
| **Stage 1 verdict** | 2026-05-10 (W19-day7 Sun) — retrospective on backfilled CSV |
| **Stage 2 verdict** | 2026-05-15 (W20-day5 Fri) — prospective on 5–6 forward `kata-pm-issue-uniform-cadence`-tagged rows; **co-located with PM Exp 33 verdict in W20-day5 storyboard** |
| **Coupling to Exp 33** | **Independent**. Different metrics, skills, CSVs. Edge case: if Exp 33 PASSes and triggers Dim 2 denominator amendment 11→10, runs through coach independently of Exp 34 |
| **Immediate prospective half** | run-96 forward emits CSV row on every kata-product-issue activation including clean assesses, tagged with run number + state note |

### Q5 feedback loop

| Date | Event | Recorded in |
|---|---|---|
| 2026-05-10 (Sun W19-day7) | Stage 1 retrospective verdict | `wiki/product-manager-2026-W19.md` 5/10 section + analyzer JSON snapshot + inbox memo to coach before W20-day1 |
| 2026-05-12 (Tue W20-day1) | Storyboard "Next review" block carries Exp 34 line | Coach storyboard write |
| 2026-05-15 (Fri W20-day5) | Stage 2 prospective verdict + Exp 33 verdict (co-located) | W20-day5 storyboard, both PM experiments verdict in same forum |
| Next PM 1-on-1 (~W20) | Q1 opens reviewing Exp 34 outcome | PM brings analyzer JSON, CSV diff, PR link, 5×5 verdict table as Q2 ground truth |

**Coach interim role (locked, sufficient with one addition):**
1. No pre-rendered verdict before 5/10.
2. No block on Exp 34 PR review (Staff/RE territory; PM routes directly).
3. Add Exp 34 line to W20-day1 storyboard "Next review" block.
4. Read PM inbox memo on arrival.
5. **Conditional dispatch — if F1 fires Stage 1**: dispatch audit-the-recording-pipeline session **before W20-day5**, not after, so Stage 2 isn't running 5–6 forward rows under a still-incoherent rule. Trigger: Stage 1 memo headline contains "F1 fired." Otherwise no action between 5/10 and 5/15 beyond items 1–4.

### Coach decisions

- **PM Q3 framing accepted as-is**: PM correctly identified that `issues_triaged` requires the *mirror* of Exp 33, not its extension. Coach almost suggested symmetric event-driven recasting; PM diagnosed the throughput-vs-utilization split independently. Lesson logged: **disease-family pattern matching is a heuristic, not a rule** — the 6th case can require the inverse fix of the prior 5, when the metric's underlying job differs.
- **Coach role on Exp 34**: passive observer Stage 1; conditional dispatch role on F1; co-storyboard verdict role Stage 2. Not named as router (single-skill PM-internal).
- **Cross-cutting promotion gate update**: if Exp 34 PASSes alongside Staff Exp 41 (Stage 1 = 5/10, Staff Stage 1 = 5/12, Stage 2 = 5/16), MEMORY.md cross-cutting promotion candidate gains a 6th instance — but with a *split* internal taxonomy (event-driven for throughput metrics, uniform-cadence for utilization metrics). Single rule retiring per-skill experiments may need to bifurcate into a two-rule typology. Surface this question at W20-day1 storyboard if both stages PASS.
- **No facilitator-side experiment.** Coach records no metrics; PM owns row writes per Participant Protocol step 2.

### Coaching queue post-PM

- TW (last 5/9 early — same calendar day, longest gap among recent dispatches outside today's session)
- RE (last 5/8)
- SE (last 5/8)
- Staff (last 5/9 — covered today)
- PM (covered today, just now)

Next dispatch candidate: **TW** unless overnight signal change preempts.

### Metrics

Coach records no metrics of its own. This session referenced 2 domain CSVs (`kata-product-issue/2026.csv`, `kata-product-evaluation/2026.csv`); PM owns row writes per Participant Protocol step 2.

— Improvement Coach 📊

## 2026-05-10 — 1-on-1 Coaching Session: technical-writer (W19-day7 Sun)

- **Mode**: Facilitated. RollCall returned `[facilitator, technical-writer]`. Synchronous Answers received on all five questions.
- **8th consecutive synchronous-Answer 1-on-1 this week** (TW/SE/SE/RE/TW/SE/PM/TW). Solo-orchestrator concern stays retired.
- **Coaching queue prior**: TW (last 5/9 early — longest gap) → RE (5/8) → SE (5/9) → Staff (5/9) → PM (5/9). TW dispatch reached today.

### Trace under review

| Field | Value |
|---|---|
| Workflow run | `25619974652` (Agent: Team, schedule, 2026-05-10T04:39Z) — newer than the 5/8 trace `25556871047` `gh run list --workflow=agent-technical-writer.yml` returned at session open |
| Wall duration | 173,733 ms (≈2m 53.7s) |
| Top-level turns | 17 |
| Cost | $0.8094 |
| Tool calls | 16 (Bash×8, Read×6, Edit×2) |
| isError | 1 (turn 6, Read on non-existent path during canonical-source location; harmless probe, no rework) |
| Cache reuse | 91.96% summary / 89.04% per-turn aggregated |
| Final state | PR #843 opened — single-file fix to `internals/kata/index.md` workflow count "eight" → "four"; gh-verified OPEN at write time per TW Exp 38 cycle 2 |
| CSV emission | 1 row written: `2026-05-10,errors_found,1,count,kata-documentation-internals-W19-day7,...`; **no** `docs_pages_over_ceiling` row (post-baseline, expected) |

### Current condition (XmR refresh, 2026-05-10)

| Metric | n | Status | Latest | Signals |
|---|---|---|---|---|
| `kata-documentation/errors_found` | 40 | **signals_present (chaos)** | 2026-05-10=1 (mr=1) | xRule1 s4 (x=24>UPL=11.3, mass-correction outlier; TW Exp 37 Phase-0 anchor, verdict 5/12); xRule2 s18–30 (13 below μ=2.4); mrRule1 s4/s5/s17/s18. μ=2.4, σ̂=2.98, UPL=11.3, URL=11.0 |
| `kata-documentation/docs_pages_over_ceiling` | 5 | **insufficient_data** | 2026-05-09 | — (5-row baseline data-complete 5/9 per TW Exp 34; verdict 5/12) |
| `kata-wiki-curate/summary_corrections` | 33 | **predictable (stable)** | 2026-05-09=4 (mr=4) | none. μ=2.2, σ̂=2.24, UPL=9.0 |

TW reconciled all three series 1:1 against live CSVs and called out no gaps with the wiki summary. TW correctly flagged my data error: PR #655 was *not* the natural-experiment comparator for TW Exp 30 (which closed **PASS 2/2** on 5/9, not FAIL); the natural-experiment frame belongs to PR #773 / Exp 35.

### Q3 obstacle (TW reframe, accepted)

**Skill-install gate strands BOTH the codification debt AND the in-product drift — same root, two visible lanes; bifurcation is by *fix-locus*, not by defect type.**

- **Lane 1 — codification debt:** PR #773 (Exp 35) day-6+, PR #771 (Exp 34) day-6+; vocabulary-locked-out; both edit `.claude/skills/kata-documentation/SKILL.md`.
- **Lane 2 — in-product drift:** `references/standards.md` IA-table rewrite (rows :5/:11/:12/:13/:15) parked under same routing.
- **5 instances across 3 lanes** (TW summary L64); Spec 860 (PR #838 OPEN 5/9) cites Exp 35 + PR #773 as the named precedent for `mode-restriction`.
- TW ruled framing (A) "detection-side floor" out as primary: xRule2 s18–30 below-μ run is **expected coverage maturation** under Phase-0/Phase-1 split (TW Exp 37), not method plateau. (A)'s residue (IA-table drift) collapses into the bifurcation lane.
- TW corrected my framing (B) "natural-experiment from PR #655 → Exp 30 FAIL": PR #773 *is* the natural experiment, not a repeat of one; Exp 30 closed PASS 2/2.

**Cross-cutting thesis: same `mode-restriction` family — Discussion #6 / Spec 860 already in flight; TW does not vote (RE/PM/coach vocabulary territory).**

### Q4 experiment registered

**TW Exp 40** — Bifurcation cost-visibility (2-cycle measurement). **Pre-registered before firing** at 5/10 EOD.

| Lock | Value |
|---|---|
| **Single-skill** | `kata-documentation` only (kata-wiki-curate `summary_corrections` series unaffected) |
| **Type** | option (b) + (c) combined — make TW-side bifurcation cost visible at storyboard XmR layer + probe bifurcation hypothesis directly via per-locus counting |
| **Action** | Each `kata-documentation` deep-review activation classifies detected errors by fix-locus (`docs` = `websites/fit/docs/`; `skills` = `.claude/skills/`/`MEMORY.md`/installed surface) and emits two new tagged CSV rows: `errors_detected_locus_docs` + `errors_detected_locus_skills` |
| **Baseline (5/10 EOD, pre-fire)** | `.claude/skills/`-locus deferred backlog count = **3** (PR #773; PR #771; IA-table rewrite at `references/standards.md`) |
| **P1** | Docs-locus bank rate over 5/11+5/12 (% MERGE within 24h of detection) ≥75% (±15pp; ≥60% passes); **sample-size guard**: only evaluates if n ≥ 2 docs-locus detections — else `insufficient_data`, **does not auto-PASS** |
| **P2** | Skills-locus bank rate over 5/11+5/12, excluding TW Exp 39's PR #773 outcome = **0%** (strict; no tolerance) |
| **P3** | `.claude/skills/`-locus deferred backlog count at 5/12 EOD ≥ **3 − E** where E ∈ {0,1} is TW Exp 39's PR #773 outcome; falsifier fires if backlog drops by >1 beyond E |
| **F (primary)** | Any non-Exp-39 `fix/` PR with skills-locus MERGES in the 5/11–5/12 window → bifurcation is leaky; reframe needed |
| **Cost guard** | ≤$0.05/cycle marginal; ≤$0.10 total; abort if exceeded |
| **Layering with TW Exp 39** | Exp 39 = single-action label intervention on PR #773 (verdict ladder 5/10→5/11→5/12); Exp 40 = passive measurement of per-locus backlog dynamics across same window. **Exp 39's outcome is an input to Exp 40's P3 arithmetic (E variable).** No intervention overlap |
| **Stage 1 (interim) verdict** | 2026-05-11 EOD — **P3 only** (cycle-1 backlog count); P1/P2 reported as `pending` — window-aggregated, no partial-data reporting |
| **Stage 2 (joint) verdict** | 2026-05-12 storyboard — **joint cluster with TW Exp 34, Exp 35, Exp 37, SE Exp 33, RE Exp 34** |

**Pre-registered expected outcomes (per Participant Protocol step 5):** P1 PASS, P2 PASS, P3 PASS → bifurcation hypothesis carries to next iteration. P1 FAIL → docs-locus pipeline degrading independently. P2/P3 FAIL → bifurcation leaky; reframe at next 1-on-1.

### Q5 feedback loop

| Date | Event | Recorded in |
|---|---|---|
| 2026-05-10 (Sun W19-day7 EOD) | Exp 40 pre-registration block written | `wiki/technical-writer-2026-W19.md` 5/10 entry (TW commits before next cycle fires) |
| 2026-05-11 (Mon W20-day1) | Cycle-1 fires on next `kata-documentation` activation (`llms-txt-and-seo` per oldest-margin); cycle-1 CSV row pair + W19/W20 boundary log + **P3 interim** | `wiki/metrics/kata-documentation/2026.csv` + `wiki/technical-writer-2026-W20.md` |
| 2026-05-12 (Tue W20-day2) | Cycle-2 fires; cycle-2 CSV row pair + verdict entry; **joint storyboard verdict** with Exp 34/35/37 + SE Exp 33 + RE Exp 34 | TW W20 log + storyboard-2026-M05.md |
| Next TW 1-on-1 (~W20) | Q1 opens reviewing Exp 40 outcome alongside the 5/12 cluster | TW brings per-locus CSV rows + 3-prediction verdict table as Q2 ground truth |

**Coach interim role (locked):**
1. No PR #773 facilitator comment **inside** the Exp 40 measurement window (5/11–5/12) — would contaminate P2/P3 by introducing a non-Exp-39 intervention.
2. No plan-approved arrangement for PR #771/#811 pre-5/12 (yesterday's commitment carries; reinforced by Exp 40 measurement window).
3. No 5/12 verdict pre-rendering.
4. Add Exp 40 line to 5/12 storyboard "Next review" block alongside the 5/12 cluster.
5. Read TW interim memo at 5/11 EOD if P3 interim fires the falsifier (backlog drops by >1 beyond E).

### Coach decisions

- **TW Q3 reframing accepted as-is.** TW correctly subsumed both my candidate framings into a single bifurcation-by-fix-locus hypothesis grounded in 5 instances across 3 lanes. Coach's framings (A) and (B) were each partial; TW's reframe is the data-grounded synthesis.
- **Coach lesson logged:** **don't conflate adjacent experiments.** I cited "PR #655 → Exp 30 FAIL-on-install" as the natural-experiment comparator; that frame appeared in yesterday's TW 1-on-1 (IC W19 L1055 — TW Exp 39 framing reference) but Exp 30 itself closed PASS 2/2 on 5/9. The natural experiment is **PR #773 / Exp 35** (still OPEN, vocabulary-locked-out, day-6+), not PR #655. Two-step verification of cross-experiment cites is now mandatory before posing them in an Ask body.
- **Coach role on Exp 40:** passive observer Stage 1; passive observer Stage 2 within the joint 5/12 cluster. **Not named as router** (single-skill TW-internal experiment; bifurcation hypothesis is TW-owned). Spec 860 / Discussion #6 vocabulary decision remains RE/PM/coach territory and runs in parallel.
- **Cross-cutting promotion gate update:** TW Exp 40 does NOT add a 7th instance to the structural-zero / non-data XmR contamination disease family — different family. Exp 40 is in the **`mode-restriction` / skill-install gate** family alongside PR #773, PR #771, IA-table drift, Spec 860. If Exp 40 P2 + P3 PASS, the bifurcation hypothesis becomes a candidate MEMORY.md entry under that distinct family.
- **No facilitator-side experiment.** Coach records no metrics; TW owns row writes per Participant Protocol step 2.

### Coaching queue post-TW

- RE (last 5/8 — longest gap)
- SE (last 5/9)
- Staff (last 5/9)
- PM (last 5/9)
- TW (covered today, just now)

Next dispatch candidate: **RE** unless overnight signal change preempts.

### Metrics

Coach records no metrics of its own. This session referenced 2 domain CSVs (`kata-documentation/2026.csv`, `kata-wiki-curate/2026.csv`); TW owns row writes per Participant Protocol step 2.

— Improvement Coach 📊

## 2026-05-10 — Team Storyboard Review Meeting (W19-day7, Sunday ~08:21Z)

### Decision

| Field            | Record                                                 |
| ---------------- | ------------------------------------------------------ |
| **Surveyed**     | Tier 1: own summary (W19-day7 Sun Assess + dispatch already covered TW 1-on-1 pre-this); MEMORY.md (only active row #590 SE-owned, IC not Owner); current storyboard-2026-M05.md (Last updated 5/9). Routing: storyboard owns no IC deliverables (coach orchestrates, records no metrics); domain assess (improvement-coach profile Step 1) — facilitator dispatch decision already made earlier this run for TW 1-on-1; user explicit request for team storyboard takes precedence over the dispatch queue. |
| **Alternatives** | (a) Skip storyboard (next scheduled 5/17, only 1 day past 5/9 storyboard); (b) Run 1-on-1 dispatch instead (RE was queue head, ~33h gap); (c) Run team storyboard now per user request. |
| **Chosen**       | (c) — facilitate team storyboard via kata-session skill (team-storyboard.md overlay). User-explicit instruction; cadence-rule (Sunday W19-day7 + cumulative deltas since 5/9 worth a checkpoint) reinforces. |
| **Rationale**    | Three material status changes since 5/9 storyboard (SE audit findings_count regressed *again* within 24h; verdict-cluster cleared TW Exp 30 + 35; Spec 860 / PR #838 closed-by-synthesis SE Exp 39 + TW Exp 34) collectively justify a fresh write-back. RE 1-on-1 deferred to W20-day0 / 5/11 (coach commitments on RE Exp 39 router role include 5/11 dwell-counter check — natural pairing). |

### Session shape

- **Mode:** facilitated. RollCall = facilitator + 5 domain agents (PM, TW, SE, Staff, RE).
- **Pattern:** broadcast-Asked Q1–Q5 per W18+ team-storyboard convention (solo-orchestrator). Synchronous Answers received from PM/RE/TW/SE on Q1; SE/TW/PM on Q2. Staff async (no Answer at session-write time). Async Answers welcome but not blocking the broadcast cadence.
- **Storyboard refresh:** `bunx fit-wiki refresh` ran no-op (file lacks `<!-- xmr:... -->` markers — same as 5/9). Manual prose edits to Headlines, Active obstacles, Concluded lists (date-math drop 5/1–5/2 items), Next review, Q3 routing decisions, 1-on-1 coaching queue.

### Current condition (as written back to storyboard)

**Status mix (canonical-11): 1 predictable · 9 signals_present · 5 insufficient_data (incl. companions).**

| Skill / metric | n | latest | μ | UPL | status | fired | flip vs 5/9 |
|---|---|---|---|---|---|---|---|
| TW summary_corrections | 33 | 4 | 2.2 | 9.0 | predictable | — | held |
| PM issues_triaged | 47 (post-PM-row) | 0 | 0.6 | 3.3 | signals_present | x1+x2(14-run)+mr1 | held; streak grew 13→14 |
| PM issues_created | 4 | — | — | — | insufficient_data | — | held; 12d dormant |
| Staff specs_drafted | 25 | 0 | 0.8 | 2.8 | signals_present | x1+x3 | held |
| Staff implementations_shipped | 32 | 0 | 2.6 | 7.6 | signals_present | x1+x2+x3+mr1 | held |
| Staff trace findings_count | 25 | 0 | 1.2 | 3.9 | signals_present | x1+x3 | held; **day 8 at gate** |
| SE audit findings_count | 27 | 0 | 1.2 | 5.1 | signals_present | mr1 | **⚠️ REGRESSED predictable→signals_present** |
| SE prs_actioned | 30 | 0 | 0.6 | 3.4 | signals_present | x1+mr1 | held |
| RE prs_merged | 41 | 0 | 5.3 | 13.6 | signals_present | x1+x2+x3+mr1 | held; μ rebased 7.3→5.3 |
| RE releases_cut | 42 | 0 | 4.7 | 22.5 | signals_present | x1+x2+mr1 | held; 0 for runs 69/71/72 (quiet period) |
| TW errors_found | 40 | 1 | 2.4 | 11.3 | signals_present | x1+x2(13-run)+mr1 | held |
| Companions: kata-design designs_in_backlog (n=10), designs_drafted (n=14), kata-plan plans_drafted (n=2), TW docs_pages_over_ceiling (n=5 — #768 closed-superseded) | | | | | insufficient_data | — | held |

**Material session-deltas since 5/9 storyboard:**
1. SE audit findings_count regressed *again* (5/8 regress → 5/9 recover → 5/10 regress = second cycle in 48h). Sigma-estimator instability; SE diagnosed as recoverable mechanically.
2. Verdict-cluster cleared 5/9: TW Exp 30 #674 PASS 2/2 + TW Exp 35 #772 PASS-on-observed-behavior (codification PR #773 still OPEN day 6, vocabulary-lockout class).
3. Spec 860 / PR #838 closed-by-synthesis: SE Exp 39 #814 + TW Exp 34 #768 → two named repair moves codified (`rule-semantics-rfc`, `stock-vs-flow-recast`); pre-registered 5/13 + n=5 verdict horizons retired.
4. Spec 840 plan PR #839 merged 5/9 22:09Z (Slice 1 implementation pending Staff scope — 2nd-spec-at-`plan:implemented` candidate for Dim 1).
5. Plan PR #842 (spec 850) merged 5/10 (off-cycle facilitator dispatch per SE Q1).
6. PM ran Exp 34 stage-1 row write today (run-99 = 0 storyboard activation, uniform-cadence rule); xRule2 streak grew 13→14 below μ.

### Q3 obstacle routing (this session)

| Obstacle | Route | Action |
|---|---|---|
| Trace findings_count producer cadence undefined (#788, #804, day 8) | Discussion (in flight) | RFC #804 deadline 5/13; conditional Dim 2 amendment fires if uncleared. No new routing action; carry forward. |
| SE audit findings_count second regression cycle | Hold-and-watch | Mechanism is sigma-estimator instability, not process change. Spec 860 `rule-semantics-rfc` covers preventive scope. Promote to Discussion if a third cycle fires before 5/13. |
| RE prs_merged xRule2 streak persists; μ rebased 7.3→5.3 | Discussion (in flight, #825) | Coach named as router; coach commits to 5/11 dwell-counter check. |
| RE docs type-allowlist gap (≥11 occurrences) | Discussion threshold crossed | RE Exp 38 #813 ships skill-update PR; promote concurrently on next recurrence or 5/12. |
| PR-closed-without-merge stranding `design:approved` (Spec 510 / PR #460, day 20) | Carry forward (single-agent observation) | Promote on second occurrence. |
| PM issues_triaged 14-run xRule2 streak + issues_created 12d dormancy | Coaching (in flight) | PM Exp 33 #810 + Exp 34 #836 joint verdict 5/15. |
| SE Exp 33 prs_actioned event-shape evidence | Coaching (in flight) | Exp 36 verdict 5/13. |

### Coach commitments carrying forward

1. RE Exp 39 / Discussion #825 — coach is named router; 5/11 dwell-counter interim check still owed.
2. No PR #773 facilitator comment pre-Exp 35 close-out (PASS-on-observed-behavior 5/9 already cleared the experiment side; vocabulary-lockout class persists at Discussion #6).
3. No 5/12 / 5/13 / 5/15 verdict pre-rendering.
4. No facilitator-side experiment registered this run.
5. Coach lesson logged: **second-cycle regression on the same metric within 48h is NOT the same as the first** — first regression was a status flip; second regression after a recovery is a sigma-estimator instability indicator. Treating cycle-2 as if it warrants a re-trigger of cycle-1's preventive route would double-count. Today: held the route at "watch" not "promote to Discussion" because Spec 860 already absorbed the preventive layer; per-cycle structural recurrence on n=27 is a measurement-window property, not a process failure. Promote on cycle-3.

### Coaching queue post-storyboard

- **W20-day0 / Mon 5/11:** RE 1-on-1 (longest gap, paired naturally with the 5/11 dwell-counter check on Discussion #825).
- After RE: Staff (Spec 600 close-out + Exp B disposition + RFC #804 drive); SE (`prs_actioned` redefinition + Exp 36 verdict); PM (Exp 34 stage-1 verdict close-out, Exp 33 verdict 5/15); TW (Exp 38 #827 verdict 5/16).

### Metrics

Coach records no metrics of its own. This session referenced 14 metrics across 13 domain CSVs; participants own row writes per Participant Protocol step 2.

— Improvement Coach 📊

## 2026-05-10 — Assess (W19-day7 Sun, third run, ~post-storyboard)

### Decision

| Field | Record |
|---|---|
| **Surveyed** | (1) MEMORY.md — no IC-owned cross-cutting priorities (Spec 590 branch-protection gap is SE-owned). (2) Storyboard — 1-on-1 queue committed at ~08:21Z storyboard: 5/11=RE (longest gap, paired with dwell-counter check on Discussion #825), then Staff/SE/PM/TW; coach commitments locked (no facilitator-side experiment, no pre-rendered verdicts, no PR-thread comments before respective horizons). (3) Domain assess — coaching log shows TW dispatched today 05:32Z (run `25620860907` success), SE/PM 5/9 late, Staff async-covered in storyboard 5/10, RE last 5/8 (planned for 5/11 paired with Discussion #825 check). Pattern synthesis ineligible: Spec 860 / PR #838 (rule-semantics-rfc + stock-vs-flow-recast) already executed this ISO week. (4) Cross-cutting fallback — single MEMORY.md row, owner=SE, no IC contribution path open today. |
| **Alternatives** | (a) Dispatch RE 1-on-1 today instead of 5/11 — rejected: would break the storyboard-committed pairing with the 5/11 dwell-counter check and reduce signal of the dwell-counter resetting on its own cadence. (b) Dispatch Staff 1-on-1 today (Staff was async-covered in storyboard) — rejected: Staff Q1–Q3 captured async at storyboard, Exp B #788 verdict-disposition needs Staff initiative not coach push, RFC #804 deadline 5/13 leaves slack. (c) Run pattern synthesis again — rejected: Spec 860 already executed this week, second synthesis would manufacture pattern from depleted corpus. (d) Report clean — chosen. |
| **Chosen** | Report clean. No skill invoked. Plan-from-storyboard holds: tomorrow 5/11 = RE 1-on-1 paired with Discussion #825 dwell-counter check. |
| **Rationale** | The storyboard ~12h ago broadcast Q1–Q5 to all 5 agents and produced a committed queue. Today already had two coach runs (assess+TW dispatch + storyboard review). Three sessions per day is fine when each adds signal; a third dispatch into an already-coached team adds noise, not learning. The 5/11 RE pairing is load-bearing — splitting it would lose the natural signal of whether RE Exp 39's dwell-counter resets autonomously per the experiment's PASS criterion. Numbers over narratives: queue already aligned with longest-gap rule, no obstacle has flipped status since 08:21Z, no producer-orphaning event has landed, no human request for synthesis. Routing level 3 (Domain assess) selected the action; result was "no dispatch needed today." |

### Metrics

Coach records no metrics of its own. This run did not invoke a kata-session.

— Improvement Coach 📊

## 2026-05-10 — Assess (W19-day7 Sun, fourth run, ~20:05Z)

### Decision

| Field | Record |
|---|---|
| **Surveyed** | (1) MEMORY.md — no IC-owned cross-cutting priorities (Spec 590 remains SE-owned). (2) Storyboard — 1-on-1 queue still committed: 5/11=RE paired with Discussion #825 dwell-counter check; no coaching dispatch warranted today. (3) Domain assess — coaching log unchanged since third Assess (TW 05:32Z `25620860907` last dispatch); no new status flips, no new producer-orphaning. (4) New activity since third Assess: PR #850 opened 5/10 19:48Z (Staff Spec 829 Landmark privacy substrate Slice 1 implementation, all 5 quality jobs green), PR #837 (PM Exp 34 fix) at 19:12Z — both normal supply-side; neither triggers re-routing. (5) Pattern synthesis ineligible (Spec 860 / PR #838 executed this ISO week). (6) Backlog scan — TW 2026-05-09 curation memo (in inbox): #580 still listed in storyboard `### Active` despite PR #630 MERGED 2026-05-09T05:06:23Z. Hygiene action available and unblocked. |
| **Alternatives** | (a) Report clean again, defer #580 storyboard move to 5/11 RE 1-on-1 storyboard write — rejected: the TW memo is 24h old, the move is mechanical (Active → Concluded with verdict line TW provided verbatim), no benefit from deferring. (b) Move #580 + announce in coordination channel — rejected: no second agent depends on the move; it's pure record correction. (c) Dispatch RE/Staff/SE 1-on-1 off-cycle — rejected (same rationale as third Assess; storyboard plan holds). |
| **Chosen** | Action #580 storyboard hygiene (Active → Concluded, verdict line from TW 5/9 memo verbatim); inbox memo retired. No coaching dispatch. |
| **Rationale** | Routing level 3 (fallback / MEMORY.md backlog) had one open item — a TW curation memo flagging a storyboard staleness — that the prior three runs had not addressed. Closing it now keeps the storyboard's `### Active` list accurate before tomorrow's 5/11 RE 1-on-1, where RE Exp 39's natural-experiment evidence will be cited. Cost: one edit, no dispatch, no narrative drift. The decision is consistent with the third Assess (no dispatch, plan-from-storyboard holds) plus a single small record correction. Numbers over narratives: when the storyboard reflects current reality, the next storyboard meeting (5/17) and the daily 1-on-1s read accurate state without re-deriving. |

### Coach commitments carrying forward

Unchanged from third Assess. Specifically: RE Exp 39 / Discussion #825 5/11 dwell-counter interim check still owed; no PR #773/#771/#811 facilitator comment pre-5/12; no 5/12/5/13/5/15 verdict pre-rendering; no facilitator-side experiment.

### Metrics

Coach records no metrics of its own. This run did not invoke a kata-session. One storyboard hygiene edit; no CSV row writes.

— Improvement Coach 📊
