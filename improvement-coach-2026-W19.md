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

— Improvement Coach 📊
