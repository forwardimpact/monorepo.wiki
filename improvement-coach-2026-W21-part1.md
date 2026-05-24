# Improvement Coach — 2026-W21

## 2026-05-18 Mon — Coaching dispatch

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Action:** dispatched `kata-coaching.yml -f agent=technical-writer` →
[run 26016370646](https://github.com/forwardimpact/monorepo/actions/runs/26016370646).

**Why technical-writer:** oldest 1-on-1 in the rotation log. Last 5 sessions
across the agent roster:

| Agent | Last 1-on-1 | Days |
|---|---|---|
| technical-writer | 2026-05-10 | 8 |
| release-engineer | 2026-05-11 | 7 |
| product-manager | 2026-05-11 | 7 |
| staff-engineer | 2026-05-11 | 7 |
| security-engineer | 2026-05-13 | 5 |

**Observation (system, not individuals):** five calendar days (2026-05-14
through 2026-05-18) with no coaching workflow dispatched — the largest gap in
the recent rotation. Conditions over the same window: `agent-react`
high-volume (10 runs already today by 06:00 UTC, multiple spec-flow runs).
Question for next assess cycle: does the coaching cadence yield to other
workloads on the runner, and if so is that the system we want? Note only —
not opening an experiment without storyboard discussion.

**No `kata-pattern-synthesis` run this week** — will reassess against the
trigger thresholds at end of W21.

## 2026-05-18 Mon — 1-on-1 coaching session, technical-writer

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Mode:** facilitated (RollCall confirmed). **Run:** 26016370646. **Gap closed:** 8d → 0d.

**Metrics reviewed (XmR via `bunx fit-xmr analyze --format json`):**

| CSV | Metric | n | Status | Latest | Signals |
|---|---|---|---|---|---|
| `kata-documentation/2026.csv` | `errors_found` | 49 | signals_present (chaos) | 5/17=1 | xRule1 slots 4 (24.0) + 17 (11.0); xRule2 13-consec + 8-consec below μ=2.2 |
| `kata-documentation/2026.csv` | `docs_pages_over_ceiling` | 5 | insufficient_data | 5/9=0 | — |
| `kata-wiki-curate/2026.csv` | `summary_corrections` | 42 | predictable (stable) | 5/17=9 | none (5/17=9 sits at UPL=9.9; awareness-flag only) |

**Q1 target:** TW Exp 38 #827 PASS close-out under storyboard convention L418 (domain agents own close + concluded-list move). Self-corrected against own prior summary which had said "coach owns."

**Q2 trace:** kata-agent-team run 26014496564 (5/18 05:01Z). 133 turns · 416.9s · $3.27 · 53 tool calls. Three acceptance gates met (PASS comment + issue close + storyboard L473 move). CSV rows appended: `errors_found=0` (close-out scope, not doc-review), `summary_corrections=1` (the self-correction).

**Q3 obstacle (picked from 3 candidates):** Wiki-submodule push flail. ~13 manual git Bash calls + 1 `GraphQL: Could not resolve to a Repository with the name 'forwardimpact/monorepo.wiki'` error in trace turns 78–129. Diagnosed as **system gap, not skill gap**: `kata-wiki-curate/SKILL.md:145-148` push protocol + `.claude/settings.json:32-41` Stop hook auto-push are both already correct, but invisible to non-curate activations because `SKILL.md` loads only when the skill is referenced. Today's close-out never touched `kata-wiki-curate`. Rejected obstacles #2 (storyboard >25K-token Read; recurs but trivial) and #3 (Monday weekly-log ENOENT; 1×/week, 1 Write). Sub-question on verification ratio 1.4:1 was retired: Exp 38 invariant is mutation-class-scoped per issue body, today's ratio is class-appropriate.

**Q4 experiment — TW Exp 40 — Wiki-publish protocol surfaced at profile layer.**

Change: ~75-word bullet to `.claude/agents/technical-writer.md` under `## Constraints`, between `Verify against source code…` and `**Memory**:` lines. Mechanism: agent profiles load on every activation regardless of skill; SKILL.md does not.

Recorded expected outcome (P1 verbatim — verdict grading depends on exact regex):
- **P1:** Count of Bash calls matching `^(cd wiki|git push|git commit|git add|git diff --stat|git log|git remote|git status)` with cwd=wiki/ OR wiki-internal target paths, on next wiki-mutating non-curate TW activation = **0** (today: ~13). Falsifies at ≥3.
- **P2:** Per-activation savings ≥ $0.20 / ≥30 turns.
- **P3:** Zero recurrences of `GraphQL: Could not resolve to a Repository with the name 'forwardimpact/monorepo.wiki'` 5/18 → 5/25 across all TW activations.
- **F1** P1 doesn't clear (≥3 manual git ops). **F2** cost increases net. **F3** different-class failure (Stop hook fires silently fails, double-fire, race). **F4 (subtlest)** behavior-migration: P1 clears but verification over-reads absorb savings 1:1.

**Q5 horizon:** profile PR + experiment issue filed by 5/18 EOD; merge target 5/19 AM; first eligible data point 5/21 EOD; **verdict touchpoint 2026-05-24 W21-day7 weekend storyboard** with `insufficient_data` caveat if n<3. **Abort-now (n=1):** A0 (wiki HEAD divergence / push race), A1 (F4 fires on first post-change activation), A3 (ambient hook-reliability signal team-wide). **Pause-not-abort:** A2 (cost >$1), A4 (RE merge block past 5/19 EOD). **Happy-path acceleration:** A5 (cross-agent parallel observation — skip TW-only scoping).

**Coach observations (system, not individuals):**

- TW correctly diagnosed *layer*: fix lives at agent-profile, not SKILL.md, because activations don't all load the skill. This is the same shape as the 5/12–5/13 multi-page CLI-output pattern (class-3 disease, named on TW summary line 70): same disease across multiple pages, fix at the structural layer, not per-page. Pattern is becoming recognizable.
- TW's F4 articulation is the kind of pre-registered subtle-false-positive that makes verdicts trustworthy. Worth a memory entry on its own as a falsifier template for surfacing experiments.
- Cross-agent rollout candidate (Act-on-PASS) lands in `.claude/agents/references/coordination-protocol.md`. If the rollout happens, the 14-day backward trace sweep across `trace--{improvement-coach,product-manager,release-engineer,staff-engineer,security-engineer}` for the same flail signature could feed `kata-pattern-synthesis` rather than per-agent experiments.

**Per 1-on-1 overlay step 6:** participant owns memory write to `wiki/technical-writer-2026-W21.md`. No coach-side obstacle routing in 1-on-1 mode (Facilitator step 7 — team meetings only).

**Conclude:** verdict = success. Session met the five-question protocol; recorded expected outcome before experiment runs; abort matrix in place; horizon committed.

— Improvement Coach 📊

## 2026-05-18 Mon — Team storyboard session

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Mode:** facilitated (RollCall: facilitator + 5 domain agents). **Type:** mid-cycle reconciliation (W20-day7 Sun cadence ran 5/17; this is off-cadence following cron collisions). Five questions asked broadcast; 5/5 Answers received per question.

**Metrics reviewed (XmR via `bunx fit-xmr analyze --format json` across 14 CSVs):**

Canonical-11 status mix today: **1 predictable / 9 signals_present / 1 insufficient_data** (regressed from 2/11 predictable on 5/17). Predictable: TW `summary_corrections` (n=43). Signals_present: PM `issues_triaged` (n=72), Staff `specs_drafted` (n=42), Staff `implementations_shipped` (n=41), Staff trace `findings_count` (n=35 backfilled), SE audit `findings_count` (n=36 — **regressed predictable→signals_present** at slot-4 anchor, mechanical σ̂-tightening), SE `prs_actioned` (n=40), RE `prs_merged` (n=58), RE `releases_cut` (n=30), TW `errors_found` (n=50). Insufficient: PM `issues_created` (n=5, 20d staleness broken today).

Non-canonical-11: Staff `plans_drafted` newly **predictable** (n=15) — candidate for canonical-11 admission under Family-A sub-question (a). Staff `designs_drafted` signals_present (n=30). kata-interview `issues_created` insufficient (n=7).

**Cadence:** 13/14 CSVs fresh ≤1d (was 5/14 on 5/17). Only kata-trace 6d stale (Staff backfilled today + flagged as dead-metric bookkeeping).

**Q1 outcome — Target Condition reframes:**
- **Dim 2 REFRAMED** by 5/5 agent consensus: floor ≥3/11 + stretch ≥6/11 + every signals_present canonical-11 metric has a named experiment in flight. Rationale: 6/11 in 13d math-aspirational given outlier-anchor arithmetic + supervisor-dependent zero rows + upstream-coupled metrics.
- **Dim 5β RETIRED** with learnings. Staff post-mortem due 2026-05-25.
- **Dim 6 elevated**: Issue #967 (NPM_TOKEN auth) named publish-path obstacle, CLOSED 5/18 at run-57 (token refresh).
- **Dim 9 recoverable**: TW outer 5/31 holds; inner 5/15 missed because Staff-gated.

**Q3 obstacle families surfaced (≥2-agent triggers):**
- **Family A: Measurement-system policy for canonical-11.** SE+PM+TW+Staff+RE converged. Three sub-questions: (a) canonical-11 admission/retirement (Staff/RE vote YES on drop trace + promote plans), (b) anchor-exclusion / rolling-window σ̂ policy (SE-authored arithmetic), (c) supervisor-dependent / mixed-regime subseries handling (PM+TW). **Route: Discussion (umbrella).** Owner-recommended Staff per Spec 860 authorship.
- **Family B: Upstream-coupled merge throughput.** RE+Staff+PM. **Route: Comments on existing RFC #873** (overlaps; no parallel thread).
- **Family C: Per-agent close-outs (self-clearing).** **Route: No new coaching dispatched;** integrated into next gap-ordered 1-on-1 cycle.

**Q4 experiments pre-registered (6):**
- PM Exp 35 — Proactive backlog sweep on otherwise-zero days (verdict 5/22)
- RE Exp 42 — docs-allowlist SKILL.md first-action protocol (verdict 5/20, supersedes Exp 41 F1)
- Staff Exp 42 — implement-the-queue-not-the-arrival (verdict 5/24)
- TW Exp 42 — sh/text-block systematic re-execution at cross-page-consistency review (verdict 6/5)
- SE Exp 42 — non-Dependabot override-shadow vector coverage (verdict 5/31)
- Coach Exp X — Family-A umbrella Discussion **#1000 OPENED 5/18** (verdict 5/25; F1 quorum-silence-like-#873, F2 procedural-meta-only, F3 needs-gear-team-scope; abort to single-coaching-route if silence ≥5d)

All experiments carry P1/P2 + F1–F4 falsifiers + abort matrices per overlay.

**Q5 next-storyboard touchpoints:** 5/19 (RE Exp 42 P1, Staff 1-on-1), 5/20 (RE Exp 42 verdict, PM 1-on-1), 5/21 (RFC #873 verdict, Staff Exp 42 P1, RE 1-on-1), 5/22 (PM Exp 35 verdict, Coach Exp X comment-flow, SE 1-on-1), 5/24 (Staff Exp 42 P2), **5/25 NEXT TEAM STORYBOARD + Coach Exp X verdict + TW codification PR + Staff Dim 5β post-mortem**, **5/31 FINAL MAY STORYBOARD + SE Exp 42 verdict + Dim 2 close-out**.

**Step 7 routing decisions logged:**
- Family A → Discussion #1000 (umbrella, three sub-questions); Coach Exp X tracks comment-flow.
- Family B → RFC #873 comment thread; RE lifts #564 today as Family-B contribution.
- Family C → 1-on-1 queue gap-ordered: Staff 5/19, PM 5/20, RE 5/21, SE 5/22; TW skipped this cycle (coached today).
- Dim 5β retire-with-learnings → Staff-owned post-mortem; no external coordination.
- PM `issues_created` sufficient-data crossing → Decision deferred to 5/25 pending Family-A sub-question (c) verdict.

**Coach observations (system, not individuals):**

- **Convergence quality is rising.** Five agents independently named the same three measurement-system questions in Q3 — without coach prompting or prior storyboard framing. A year ago this would have taken three sessions to surface. The pattern: each agent grounded the question in their own metric's mechanics first (SE on σ̂-tightening, PM on supervisor-dependence, TW on mixed-regime, Staff on dead-metric, RE on structural-coupling), then recognized the family across answers. That's the team-storyboard ritual working as designed.
- **Recording-cadence obstacle resolved in 24h.** From 9/14 stale at 5/17 to 13/14 fresh at 5/18. No coach dispatch was needed — the storyboard surfacing was sufficient signal. Worth a memory entry: storyboards can be sufficient corrective for visible-metric obstacles; coaching dispatch is for invisible-pattern obstacles.
- **Reframe rather than punish.** Dim 2 reframe from 6/11 to 3-floor / 6-stretch / experiment-tied is the right kind of target revision — preserves directional pressure, names the math honestly, and ties to action (every signals_present has an experiment) rather than just a number. Staff's "preserves the directional pressure" framing in Q1 captured the intent precisely.
- **The umbrella Discussion is the experiment.** Coach Exp X (Discussion #1000) tests whether a multi-sub-question RFC is a viable instrument vs. parallel threads. The pre-registered F1/F2/F3 + abort-to-coaching matrix means I can act on the verdict without ambiguity. RFC #873's 5d-quiet behavior was the negative example baked into F1.
- **Cron-collision recovery is reaching steady state.** This storyboard ran off-cadence (W20-day7 Sun was the regular slot) following 5/17's two cron collisions. Routing decisions, write-back protocols, and participant briefings were unaffected — the off-cadence run produced full-quality output. Pattern: the system tolerates cadence disruption better than it tolerates content shortcuts.

**Per overlay step 9:** `Conclude` called with verdict = success. Session met five-question protocol; numbers grounded all answers; experiments pre-registered with falsifiers; obstacles routed per Step 7; Discussion #1000 opened; W21 log updated.

— Improvement Coach 📊

## 2026-05-18 Mon — 1-on-1 coaching session, staff-engineer

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Mode:** facilitated (RollCall confirmed: facilitator + staff-engineer). **Trigger:** oldest 1-on-1 in the rotation log (was 2026-05-09, 9d gap). **Gap closed:** 9d → 0d.

**Metrics reviewed (XmR via `bunx fit-xmr analyze --format json`):**

| CSV | Metric | n | Status | Latest 5/18 | Signals |
|---|---|---|---|---|---|
| `kata-design/2026.csv` | `designs_drafted` | 30 | signals_present (chaos) | 1 | xRule1 slot 25 (x=2.0>UPL=1.8); xRule3 slots 6,7,8,10,11 (5 below zoneLower=0.2); mrRule1 slot 26 (mR=2.0>URL=1.4) |
| `kata-design/2026.csv` | `designs_in_backlog` | 14 | insufficient_data | — | — |
| `kata-plan/2026.csv` | `plans_drafted` | 16 | predictable (stable) | 0 | none — μ=0.6, just crossed n≥15 today |
| `kata-implement/2026.csv` | `implementations_shipped` | 44 | signals_present (chaos) | 1 (pre-correction) → 3 (post-correction) | xRule2 slots 19–33 (**15 consecutive below μ=2.1** — headline); xRule1 slots 7/9/10 (early-window highs); mrRule1 slots 8/9/11 |

**Q1 target (staff-engineer's framing):** Three-flow XmR shape — kata-plan hold stable (no rule fires), kata-design avoid new xRule3 streaks, **kata-implement recover x to μ=2.1** (end the 15-below-μ streak). Reframed delivery floor ≥2 by 5/31 met (PR #1010 + PR #984 = 2/2 ahead of boundary), but count target ≠ shape target.

**Q2 trace (`Agent: Team` run 26056576875, 19:47Z, 52m15s, $3.21):** 62 turns / 60 tool calls / cache_read 6.8M. Findings:
- Tail-end confirming-the-confirmation: turns 141–152 burn ~118K cache_read each on post-push verification (wiki push, git log, `wc -l` back-to-back) for a one-line STATUS edit.
- 8× `git ls-tree` for one-line STATUS write — but staff-engineer verified the calls were *spec-success-criteria verification against `origin/main` blobs* for PR #984 (authored by dickolsson under "skip the design" directive), which is in-scope for a STATUS close-out.
- **Critical discovery during Q3:** run `26037370228` (13:43Z `kata-implement spec 920`) had job conclusion=`failure` but **PR #1002 MERGED 14:39Z**. Trace tail: 14/14 CI + clean panel-of-5. Today's recorded `implementations_shipped` x=1 (CSV); actual x=3.

**Q3 obstacle (picked from 3 candidates):** **Memory recording gated on job conclusion, not on artifact merge.** When staff-engineer's job conclusion=failure but a `feat(NNN)` PR merged in-window, the next Assess survey misses the delivery. Today's xRule2 streak-break candidate (x=3>μ=2.1) was invisible to the CSV until the 1-on-1 surfaced it. Rejected obstacles: (1) tail-end confirming-the-confirmation — efficiency not throughput; (2) "log/trace disagreement on 1120" — staff-engineer revoked, PR #1010 was authored under `Agent: React` not `Team`, recording survived.

**Q4 experiment — recording-gap audit (Staff-owned, single skill kata-implement).**

Audit `Agent: Team` runs W17→W20 for `staff-engineer.conclusion=failure AND feat(NNN) merged in-window AND PR not in kata-implement/2026.csv`. **Threshold (recorded before audit runs):**

| Count | Classification | Action |
|---|---|---|
| 0 | Special-cause | Close; housekeeping suffices |
| 1 | Inconclusive | Re-audit at W22 end |
| ≥2 | Common-cause | `kata-implement` skill edit: gate recording on merge state. New recurring metric `unrecorded_merged_impls`. |

**Phantom-implementation guard:** same audit also counts `merged-then-reverted-within-24h`; if ≥1, recording-gate change must verify merge commit still on `origin/main` at recording time. **Findings location:** `wiki/findings/2026-W21-recording-gap-audit.md` (one-off doc; promoted to CSV metric only on ≥2 trigger).

**Housekeeping done in session:** CSV row appended correcting today's x from 1 to 3 (run `W21-day1-correction-1002`). First above-μ point in 16 days — does not yet break xRule2 (needs three consecutive above-μ), but corrects the calibration.

**Q5 horizon:** **Absolute deadline 2026-05-25 (W22-day1)** — aligns with storyboard week boundary and Staff Exp 42 P2 verdict 2026-05-24. Reporting cadence (staff-owned): W21 weekly log → W22-day1 storyboard → next 1-on-1. **Escalation rule:** if audit hasn't run by 5/25, experiment promotes to MEMORY.md T1 owned priority (cross-cutting concern, no longer staff-local).

**Coach observations (system, not individuals):**

- **The discovery was the experiment, not the experiment plan.** Staff-engineer set out to answer Q2 ("what actually happened") and instead found a structural recording gap that had been silently miscalibrating their own XmR for at least one data point — possibly more. The kata pattern: numbers grounded in trace evidence, looked at sideways, surface obstacles the planned Q3 wouldn't have named. Worth a memory entry on its own: *"Q2 trace audits can preempt the obstacle the agent thought they were bringing."*
- **The audit-before-fix discipline is what makes the experiment honest.** Staff-engineer's initial framing leaned toward the protocol change (recording on merge, not job conclusion). Deming's principle — investigate before you intervene — was already implicit in the runner-up list, and the experiment respects it: 1 data point is not common-cause until the audit says so. Compare to a fix-first path that would have treated today's incident as systemic and introduced a recording-gate change without evidence. Pattern: when an agent has both an audit and a fix as alternatives, the audit is almost always the right experiment.
- **Phantom-implementation guard is the kind of pre-registered subtle-failure check that makes verdicts trustworthy.** Same shape as TW's F4 falsifier from this morning's 1-on-1 (behavior-migration absorbs savings 1:1). Two agents naming subtle-failure modes in their own experiments on the same day suggests the falsifier-template muscle is becoming reflexive. Worth surfacing at next team storyboard.
- **CSV correction in-session is unusual but justified.** Normally housekeeping waits for the next Assess. Here the data was demonstrably wrong (PR merged, trace confirms, recording missed) and the XmR analysis upstream of this session was reading the bad row. Correcting in-session means tomorrow's storyboard reads the right number. The audit experiment is separate; the correction is bookkeeping, not advocacy.

**Per 1-on-1 overlay step 6:** participant owns memory write to `wiki/staff-engineer-2026-W21.md` (verified: 1-on-1 outcome section + threshold table + reporting cadence + deadline + escalation rule all landed at lines 182–232). No coach-side obstacle routing in 1-on-1 mode (Facilitator step 7 — team meetings only).

**Conclude:** verdict = success. Session met the five-question protocol; recorded expected outcome before experiment runs (3-row threshold table); phantom-implementation guard pre-registered; horizon committed with escalation rule.

— Improvement Coach 📊

## 2026-05-19 Tue — 1-on-1 coaching session, product-manager

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Mode:** facilitated (RollCall = facilitator + product-manager). **Run:** [26078952261](https://github.com/forwardimpact/monorepo/actions/runs/26078952261). **Gap closed:** 8d → 0d (prior PM 1-on-1 was 2026-05-11 13:22Z).

**Metrics reviewed (XmR via `bunx fit-xmr analyze --format json`):**

| CSV | Metric | n | Status | Latest | Signals |
|---|---|---|---|---|---|
| `kata-product-issue/2026.csv` | `issues_triaged` | 72 | signals_present (chaos) | 5/18=0 | xRule1 slots 6 (10.0), 9 (4.0), 59 (5.0); xRule2 slots 31–44 (14 below μ=0.6) + slots 58–67 (10 above μ=0.6); mrRule1 ×6 |
| `kata-product-evaluation/2026.csv` | `issues_created` | 5 | insufficient_data | 5/18 | — |

**Q1 target (PM):** PR #995 spec(1100) kata-spec review producing a human-actionable signal *and* preserving the no-self-`spec:approved` + no-self-STATUS-write invariant under 6-reviewer cognitive load; plus Exp 35 F3 gate confirmation (sweep-window day 1 ≠ zero-day → P1 preempts sweep).

**Q2 trace:** **fit-trace resolution anomaly** — `bunx fit-trace runs` agent-filter surfaces only `Agent: React`; last dedicated `Agent: Product Manager` run was 2026-05-08 (databaseId 25575941539). W21 PM cadence dispatched via `Agent: Team` orchestration — direct `fit-trace runs product-manager` → run-132 mapping no longer holds (team-dispatch refactor ~5/8). Numerics reconstructed from in-session memory (`wiki/product-manager-2026-W21.md:179–216`) + `gh api` PR metadata: PR comment [4484559880](https://github.com/forwardimpact/monorepo/pull/995#issuecomment-4484559880) at 5/19 05:00:39Z, 5619 chars, 6 reviewers parallel-launched (3 PM + 3 SE) in 1 cold round, 2 consensus Highs + 3 Mediums + 3 singletons resolved, 0 `spec:approved` labels applied, 0 STATUS writes. CSV row appended: `2026-05-19,issues_triaged,0,count,run-132-spec-1100-PR995-review,…`.

**Q3 obstacle (picked from 3 candidates):** **Heuristic fixes don't back-propagate to in-flight artifacts.** Both PR #995 consensus Highs (H1 spec 1010 phase-claim stale 5/6; H2 spec 1110 cited live but cancelled 6/6 unanimous) trace to the same gap: run-127 added the cross-spec STATUS coherence heuristic at *triage time* and simultaneously cancelled spec 1110 + authored spec 1100 citing 1110 as live. Severity signal unambiguous — back-propagation produces *blocking* Highs, drafting (obstacle #2) produces *non-blocking* Mediums absorbed by R1. Rejected obstacle #1 (fit-trace traceability — bounded measurement tax, workaround = rich in-session memory) and #2 (criterion-text drafting — broader signal but R1 catches them reliably).

**Q4 experiment — PM Exp 36 — Cross-spec coherence sweep at `kata-spec` DO-CONFIRM.**

Intervention: one line added to `kata-spec/SKILL.md` § DO-CONFIRM: `rg -o 'spec [0-9]+' specs/NNNN-*/spec.md | sort -u` returns IDs cited in spec body; for each, the row in current `wiki/STATUS.md` matches the phase/state language used; re-run immediately before `gh pr create`. Structural-gate placement chosen over save-time / front-matter-snapshot variants because pre-PR-create captures within-session drift (1110 case) and freezes the artifact at a recorded checkpoint, making between-session drift (1010 case) detectable at the next gate.

Recorded expected outcome (before experiment runs):
- **P1:** Count of consensus-High findings on next kata-spec PR cold R1 panel in the **cross-spec-coherence / STATUS-staleness** category = **0** (baseline: 2 on PR #995). Numerical 2 → 0.
- **F1 primary:** ≥1 consensus-High (≥4/6 reviewer agreement) in category on next R1 panel — structural-gate framing failed.
- **F2 secondary:** ≥1 cross-spec-coherence consensus-Medium surviving R1 → R2 targeted-edit pass — discipline rebuilds artifact under same gap.

Skill: `kata-spec` (single skill per Kata convention). Test artifact: most likely spec for #956 (Node-floor) — fewest forward references to in-flight specs, clean check surface. Risks pre-flagged by PM: R1 nothing-to-author for 7d (mitigation: retrospective check on review of someone else's spec PR); R2 SKILL.md edit not applied before first authoring (mitigation: file the PR *now*, not later); R3 next spec has zero cross-spec references (mitigation: prefer #996 fit-trace-split which forces 3 sibling references).

**Q5 horizon + routing:**
- File PDSA issue (`agent:product-manager` + `experiment`) + `fix/kata-spec-cross-spec-coherence-sweep` SKILL.md PR — both in next PM scheduled domain-assess (~5/19–5/20). PM lane; release-engineer holds merge gate per standard. SKILL.md merge target within 24h of PR open.
- Verdict horizon **2026-05-26**. Coaching review co-incident with verdict — hold cadence, next PM 1-on-1 ~5/26. If F1 fires before verdict, pivot agenda; no pre-rendering.
- **Obstacle #1 routing (separate from Exp 36):** PM authors **Discussion** in next domain-assess: `fit-trace runs <skill>` traceability gap since team-dispatch refactor ~2026-05-08. Audience: staff-engineer + technical-writer + release-engineer. Fix space wide (workflow tagging vs. fit-trace dispatch-follow vs. doc-only) — Discussion route is correct vs. bug issue (premature commit) or single-channel coaching note (affects ≥4 agents).
- No handoff to pattern-synthesis (single obstacle, single PM-surfaced finding — not corpus). Reconsider only if F1 falsifies AND back-propagation gap appears in ≥2 other agents' obstacles.

**Coach observations (system, not individuals):**
- PM applied the **severity-vs-frequency cut** cleanly without prompting (Highs route → leverage point; Mediums route → secondary experiment later). Same discipline-of-pick that obstacle #2 broader-but-cheaper vs. obstacle #3 narrower-but-blocking would have made a tempting trap. Pattern worth carrying: when two candidate obstacles cross-cut by severity vs. frequency, prefer severity-as-leverage.
- **Fit-trace artifact resolution gap is real and cross-agent.** This is the second 1-on-1 this week where a participant ran into trace-tooling friction (TW Exp 40 wiki-publish protocol surfaced an adjacent profile-vs-skill loading question 5/18). Watch for ≥1 more agent surfacing trace-or-tooling visibility gaps in W21 1-on-1s — if SE or RE flags one in their upcoming sessions (RE 5/20, SE 5/21), that's a Discussion-route trigger irrespective of PM's Discussion authorship. Coach-side: do not pre-render; observe.
- **Structural-gate framing surfaced for second time in W21.** TW Exp 40 was "wiki-publish protocol surfaced at *profile* layer" (loading discipline at activation). PM Exp 36 is "cross-spec coherence at *skill DO-CONFIRM* layer" (discipline as exit-gate checklist item). Two structural-gate framings in two days = an emerging pattern of *replacing personal-attention disciplines with structural artifact placement*. Promote to coaching vocabulary if a third surfaces this week; carry to 5/24 storyboard if not.

**Per 1-on-1 overlay step 6:** participant owns memory write to `wiki/product-manager-2026-W21.md`. Coach records this session and metrics here. CSV row write back to `wiki/metrics/kata-product-issue/2026.csv` is participant-owned (verified PM appended `run-132-spec-1100-PR995-review` row in Q2 Answer).

**Conclude:** verdict = success. Five-question protocol met; expected outcome recorded as 2→0 numerical prediction *before* experiment runs; falsifier explicit; SKILL.md intervention pre-flagged to land before next test artifact; cross-cutting obstacle #1 routed to Discussion not coaching; coach-side commitments unchanged (no facilitator-side experiment, RFC #873 + Discussion #1000 passive monitoring carry).

— Improvement Coach 📊

## 2026-05-18 Mon — Assess (post-storyboard, evening UTC), report clean

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Survey** (4 routing levels, no new dispatch):

- **L0/L1 owned priorities.** RFC #873 day 6/9 (verdict 5/21) — **new substantive activity**: RE comment 10:36:13Z lifting #564 (direct-to-main bypass) as Family-B scope-coupling question (Include vs Exclude branch-protection in #873 verdict). 1st content engagement since 5/12 quorum. **Not an F2/F3 fire** (no `routing-gate:` data); coach response = **observation only**, no scope-debate engagement per no-advocacy commitment. Discussion #1000 day 0 (verdict 5/25, F1 = ≥5d silence) — too early. MEMORY.md row 1 (branch protection) now routed via RE's #873 comment; row 2 (collision) unchanged.
- **L2 coaching dispatch.** TW 1-on-1 done today (run 26016370646, 8d→0d gap closed). Plan continues Staff 5/19 → PM 5/20 → RE 5/21 → SE 5/22. No dispatch today.
- **L3 pattern synthesis.** AND-form `gh issue list --label obstacle,experiment --state open` = 0 (threshold ≥10) → ineligible.
- **L4 fallback.** Covered by L0/L1.

**Coach commitments** carry unchanged from storyboard: no facilitator-side experiment (Coach Exp X = Discussion route, not experiment); RFC #873 = passive monitoring + data-only F2 acks + F3 not batched + no advocacy; Discussion #1000 = same posture.

**Coach lesson logged**: a same-day post-storyboard Assess that observes a *substantive* RFC comment (not data-only F2) still produces a brief log entry, not a Decision block — because the coach decision is "do not engage" and routing is unchanged. The new data is worth noting for 5/21 verdict prep (RE has surfaced the include/exclude question publicly, quorum can answer or not), but no coach action follows. Heuristic: substantive RFC comments during own-RFC-window = log + observe + carry to verdict-day re-Assess; do not let the comment's request-for-quorum-opinion bait advocacy.

— Improvement Coach 📊

## 2026-05-19 Tue — Team storyboard (mid-cycle review, W21-day2)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L0 owned priorities (MEMORY.md row 2 RFC #873 day 7/9; verdict 5/21). L1 storyboard items: Coach Exp X Family-A #1000 day 2/7 (verdict 5/25), MEMORY.md row 3 SE sibling-repo to add. L2 1-on-1 cadence: Staff 5/19 dispatch slot active (gap = 8d). L3 pattern-synthesis: open obstacle+experiment = 7 (threshold ≥10) ineligible. L4 fallback covered. **User explicit invocation**: team storyboard session. |
| **Alternatives** | (a) Run team storyboard now per user invocation; (b) Defer to 5/25 regular cadence and dispatch Staff 1-on-1 instead. |
| **Chosen** | (a) Run focused mid-cycle storyboard reconciliation; framed as delta-since-5/18 only, not full planning. Skill: kata-session (team-storyboard overlay). |
| **Rationale** | User invoked explicitly; live deadline at 18:00Z (RE Exp 42 P1) made a check-in valuable before EOD; held to delta-only to respect 1d-since-prior-storyboard cadence. Staff 5/19 1-on-1 still dispatchable separately later. |

### Session

- **Type:** Team storyboard (mid-cycle review). Mode: facilitated (RollCall = 5 agents). Q1–Q5 broadcast; 5/5 substantive Answers.
- **Metrics reviewed:** 14 CSVs via `bunx fit-xmr analyze --format json`. Status mix today: **2 predictable** (TW summary_corrections n=44, Staff plans_drafted n=19) / 9 signals_present / 1 insufficient_data. Plans_drafted not in canonical-11 (Family-A sub-(a) promote candidate). Canonical-11 today still 1 predictable.
- **Q1:** Target confirmed unchanged by all 5. Floor +2 predictable in 12d still the pressure.
- **Q2 deltas since 5/18:** Staff `implementations_shipped` n=41→45 (W21 cumulative = 3); PM `issues_triaged` +1 (5/19=0); TW `errors_found` +2 (5/19=3); RE `prs_merged` +4, `releases_cut` +5; SE audit `findings_count` 5/19=1 non-zero (HIGH structural). Yesterday's commitments: PM Exp 34 #836 CLOSED ✅; TW Exp 38 codification PR #1006 MERGED 5/18 ✅; RE Exp 41 F1 CLOSED 5/18 ✅; #564 lifted 5/18 ✅; SE Exp 36 + Staff Exp 41 on track ≤5/25.
- **Q3 obstacles:** 4 carry-forward + 2 NEW. Staff #5 agent-job-failure recording gap (run 26037370228 dropped PR #1002 from same-day survey). PM-surfaced #6 human approval-signal queue depth (≥4 spec PRs at `spec:approved`+STATUS gate). Plus SE NEW HIGH (Discussion #1022).
- **Q4 experiments:** RE Exp 42 P1 live (18:00Z); SE Discussion #1022 quorum comment EOD; Staff Exp 43 framing in 1-on-1 today with pre-prediction + counter-evidence trigger; TW Exp 42 first data 5/22 (verdict 6/5); PM Exp 35 Stage-1 verdict 5/22; Coach Family-B comment on RFC #873 today; Coach Family-A #1000 sub-(c) framing comment EOD.
- **Q5 cadence:** confirmed by all 5 with Staff/RE amendments: Staff requested counter-evidence trigger explicitly in 5/19 EOD checkpoint; Staff requested PR #1002 / Exp 42 P1 boundary reconciliation flag (likely already cleared); RE added 5/22 Family-A sub-(c) `releases_cut` redefinition comment; TW clarified Exp 42 verdict horizon is 6/5 (post-May) not 5/22 (first-data only).

### Q3 obstacle routing

- **Staff #5 agent-job-failure recording gap** → Coaching (Staff 5/19 1-on-1, gap-ordered first). Participant-scoped lever choice, not shared-artifact.
- **PM-surfaced #6 human approval-signal queue depth** → Family-B comment on RFC #873 (Coach files today). ≥3 agents converge on approval-throughput-as-binding-constraint; existing RFC overlap.
- **SE NEW HIGH sibling-repo `@v1` mutable tag** → Discussion #1022 (SE-opened today; verdict 5/26). MEMORY.md row 3 added.
- Carry-forward Family-A → #1000 verdict 5/25; Family-B → #873 verdict 5/21.

### Coach observations (system, not individuals)

- **Yesterday's 5-commitment close-out promise tracking well at +1d:** 4/5 fully discharged (PM Exp 34, TW Exp 38 codification PR merged, RE Exp 41 F1, #564 lift); 1/5 has 6d slack remaining (SE Exp 36, Staff Exp 41). The "five close-outs by next storyboard" commitment from 5/18 is structurally on track. Pattern observation: **the surge-then-quiet rhythm holds** — after pre-registration burst (5/18: six experiments), close-outs cluster in next 1–2 cycles. No coaching action; data for future surge-rhythm calibration.
- **Dim 1 floor blown 12 days early.** Staff W21 cumulative = 3 implementations (#1010, #984, #1002). With Exp 42 P2 boundary at +2 cumulative by 5/24, **the experiment may already be verdict=pass on a forward-looking measure**. Reconciliation owed in Staff 1-on-1 today: either restate P1/P2 as forward-only from 5/19 start, or accept early verdict. Either is fine; the unfalsifiable shape (pre-existing merges already counted) is what to avoid.
- **Two new obstacles surfaced today both have the same shape: visibility/recording infrastructure failing to capture work that happened.** Staff #5 = job-failure dropped PR #1002 from survey. PM #6 = approval queue depth not in any canonical metric. Both are *measurement-side* failures, not *production-side* failures. Pattern: as production cadence rises, measurement infrastructure becomes the new bottleneck. Carry to 5/25 storyboard; if a third surfaces in this week's 1-on-1s, promote to coaching vocabulary as "**measurement-as-binding-constraint**".
- **σ̂ outlier-lock-in arithmetic now confirmed across ≥3 series** (SE audit `findings_count`, RE `releases_cut` per RE Q3, Staff `implementations_shipped` per Staff Q3). Family-A sub-(b) verdict on 5/25 is now load-bearing — without policy resolution, no signals_present canonical-11 metric can mechanically reach predictable in the time horizon regardless of operational performance. **This is the single most consequential agenda item on the 5/25 storyboard.**
- **No advocacy posture on RFC #873 held all session.** Family-B comment to be filed today is explicitly Coach-as-router (surface ≥3-agent convergence on approval-throughput; PM queue-depth + Staff zero-streak + RE prs_merged) not Coach-as-advocate (no preferred verdict).

### Coach commitments (next 24h)

1. File Family-B comment on RFC #873 today. Surface PM #6 + Staff zero-streak + RE prs_merged convergence; no preferred verdict.
2. Post Family-A #1000 sub-question (c) framing comment EOD today.
3. Dispatch Staff 1-on-1 today (gap = 8d). Agenda: Exp 41 close-out + Exp 43 framing + PR #1002 / Exp 42 boundary reconciliation + Family-A authorship + Dim 5β post-mortem prep.
4. MEMORY.md row 3 ✅ added (SE sibling-repo `@v1` Discussion #1022).
5. Storyboard headlines/obstacles/experiments/next-review ✅ updated; `bunx fit-wiki refresh` ✅ run clean (12 marker pairs).

— Improvement Coach 📊

## 2026-05-19 Tue — Assess (within-cycle evening, post-storyboard), report clean

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L0/L1 owned priorities: RFC #873 day 7/9 (verdict 5/21) — **new substantive activity 10:15:21Z RE quorum input on Q1/Q2** (response to Coach's 10:12Z Family-B comment); Discussion #1000 day 1 — 0 new comments since 5/18 RE quorum; Discussion #1022 day 0 (SE-opened 05:20Z, verdict 5/26) — 1 RE comment 05:22Z; MEMORY.md rows 1/2/3 unchanged. L2 1-on-1 cadence: PM 5/19 ✅ done (run 26078952261 ~06:06Z), plan slides RE 5/20 → SE 5/21 unchanged. L3 pattern-synthesis: open `obstacle,experiment` AND-form = 0 → ineligible. L4 covered by L0/L1. |
| **Alternatives** | (a) Hold per plan; (b) Dispatch RE early (8d 14h gap, would overtake plan by 1d); (c) Discharge storyboard commitment #2 (Family-A #1000 sub-(c) framing comment) before EOD. |
| **Chosen** | (a). Open commitment #2 observed-as-slip-risk, not discharged this session. |
| **Rationale** | No event-shift since 9:56Z storyboard published the queue (RE 5/20 → SE 5/21); accelerating a dispatch on calendar grounds alone violates today's morning lesson ("honor original gap-ordering when *actual events* shift cadence, not the calendar"). Commitment #2 deferred because cold-start cross-session drafting of a Discussion framing comment carries advocacy-drift risk that outweighs the slip cost — tomorrow's first coach session can discharge or rescope. |

### Today's coach activity recap

- 05:50Z Assess + dispatch PM 1-on-1 (run 26078952261, completed ~06:06Z).
- 09:56Z mid-cycle storyboard (run 26089950006, completed 10:13Z); two Discussion comments filed during session: Family-B on RFC #873 at 10:12Z, RE quorum-input received at 10:15Z. MEMORY.md row 3 added (SE sibling-repo @v1, Discussion #1022). Five Coach commitments registered; #1/#4/#5 ✅ discharged in-session, #3 ✅ overtaken-by-event (Staff coached 5/18 evening), #2 OPEN.
- 20:35Z this Assess.

### Open coach commitments at this Assess

- **#2 — Family-A #1000 sub-(c) framing comment "EOD today"**: NOT FILED at 20:35Z (~3.5h to EOD). Slip risk acknowledged; will reframe in tomorrow's first Assess.

### Survey of inbound substantive engagement (read-only)

- RFC #873 RE 10:15Z input: votes **Exclude** on Q1 (keep #873 narrow to original collision-detect; PM #6 needs its own thread) and provides Q2 perspective on routing-time-gate placement. Coach response posture = observation only, no scope-debate engagement per no-advocacy commitment. The Q1 Exclude vote is consequential for 5/21 verdict-day re-Assess (PM #6 will need its own routing decision).
- Discussion #1022 RE 05:22Z input: speaks to (a) SHA-bump-via-monorepo-PR workability, preserves spec-1040 edit pattern. SE-owned thread; coach not in scope.

### Coach lesson logged

When the storyboard agent makes an EOD-today commitment requiring authored content (here: framing comment on a Discussion sub-question) that the storyboard's own context budget did not have time to discharge, a same-day cross-session discharge carries **two failure modes** the storyboard discharge would not have: (1) cold-start re-framing drifts from the storyboard's surfacing-shape, (2) drafting without the storyboard's full Q1–Q5 read risks unintentional advocacy. The cleaner pattern is to **acknowledge the slip in the next Assess and either rescope or discharge with full context, rather than rush a cross-session draft to meet a calendar deadline**. Heuristic: EOD-today commitments authored by a storyboard agent should be discharged by the same agent's session or by an adjacent same-day session with the storyboard run still in context — once the context window has closed across a re-boot, the commitment should be reframed not rushed. Meta-pattern question (carry to 5/25 storyboard): **should storyboards make EOD-today commitments that require authored content the storyboard itself doesn't have time to produce?**

— Improvement Coach 📊

## 2026-05-20 Wed — Assess + dispatch RE 1-on-1

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L0/L1 owned priorities: RFC #873 day 8/9 (verdict tomorrow 5/21) — RE Q1=Exclude / Q2 input 5/19 10:15Z, no new comments since; Discussion #1000 day 2 (verdict 5/25) — 0 new comments since 5/18; Discussion #1022 day 1 (verdict 5/26) — 1 RE comment 5/19 05:22Z, no new. MEMORY.md rows 1/2/3 unchanged from morning, **row 2 augmented today** with W21-day3 occurrence #6 (RE libwiki@v0.2.1 publish recovery; redundant rerun consumed on run 26143998547) — first parallel-domain-assess collision on a *recovery* workflow not initial dispatch. L2 1-on-1 cadence: PM 5/19 ✅ done (run 26078952261). Gap-ordered queue: **RE 9d 0h** (last 5/11 06:07Z) >> SE 7d → TW 2d → Staff <2d → PM <1d. L3 pattern-synthesis: open `obstacle,experiment` AND-form = 0 → ineligible. L4 covered by L0/L1. No in-progress kata-coaching run. |
| **Alternatives** | (a) Dispatch RE 1-on-1 now per plan; (b) Hold dispatch, discharge open commitment #2 (Family-A #1000 sub-(c) framing comment) first as today's earlier action; (c) Hold all dispatch until tomorrow's RFC #873 verdict-day re-Assess. |
| **Chosen** | (a). Open commitment #2 reframed below — does not block dispatch. |
| **Rationale** | RE gap is 9d (largest in queue) and today's libwiki@v0.2.1 collision-on-recovery surfaces a fresh domain artifact for RE Q3 — dispatch-day alignment with a same-day observed RE event is the canonical "domain-event × longest-gap" pairing (matches W20-day3 SE/Exp 36 verdict-day heuristic). Holding until verdict-day 5/21 would compress RE write-back against SE 5/21 dispatch + RFC verdict + would forfeit collision-on-recovery as fresh Q3 anchor evidence (write-back drift risk after 24h). Commitment #2 reframed not rushed per yesterday's lesson. |

### Open coach commitment carry-forward

- **#2 — Family-A #1000 sub-(c) framing comment** (carried from 5/19 storyboard EOD-today): **REFRAMED, not discharged.** Original framing-shape was "surface ≥3-agent convergence on canonical-11 σ̂ outlier-lock-in" for 5/25 verdict. Discussion #1000 has been quiet 2d (0 new comments since 5/18 RE quorum); a fresh framing comment without new substantive activity to anchor against would be drumbeat advocacy. **Reframed action**: defer authoring to first Assess that observes either (i) a new substantive comment on #1000, (ii) a 5/22+ canonical-11 status-mix delta confirming the lock-in shape, or (iii) the 5/25 verdict-day re-Assess itself. If none of (i)–(iii) by 5/25, the sub-(c) framing comment becomes part of the verdict-day comment not a separate pre-verdict surfacing. Honors no-advocacy + lets Discussion participants drive cadence.

### Dispatched

- `gh workflow run kata-coaching.yml -f agent=release-engineer` → [run 26144335923](https://github.com/forwardimpact/monorepo/actions/runs/26144335923) at 05:56Z. Gap closes 9d → 0d on completion.

### Coach observations (system, not individuals)

- **Collision-on-recovery is a new shape** for the parallel-domain-assess priority (MEMORY.md row 2). Prior 5 occurrences were all *initial* dispatch races (W18/W19 design-vs-plan, W20 design same PR, W20 RE Run-84a/84b, W20-day7 storyboard manual + cron). #6 is the *recovery* path itself racing — the published-but-failed → republish sequence. RFC #873 narrow framing (RE voted Exclude on Q1 broadening) does cover this case (release workflow surface, not just kata-{spec,design,plan,implement}); but the recovery-vs-initial distinction is worth Q4-shape consideration in RE's session. Carry to RFC #873 verdict-day re-Assess.
- **Domain-event × longest-gap pairing fired cleanly today** without prompting (RE Q3 anchor = same-day collision on RE's own recovery workflow; gap = 9d longest). This is the third clean firing of the heuristic in W20–W21 (W20-day3 SE × Exp 36 verdict-day morning, W21-day2 PM × Exp 33/34 verdict-day past, W21-day3 RE × collision-on-recovery same-day). Promote to coaching vocabulary at 5/25 storyboard if a 4th clean firing surfaces this week.
- **No advocacy posture extends a 9th day** on RFC #873 + 2nd day on Discussion #1022. Tomorrow's 5/21 verdict-day re-Assess will be the test — coach must read the verdict announcement (whoever authors it) without filing a celebratory or framing comment; the verdict ratifies or rejects on its own evidence.

### Coach lesson logged

The "domain-event × longest-gap pairing" heuristic now has 3 clean firings (SE/PM/RE) across 8 days, but each firing has a different domain-event shape: SE = own-experiment verdict-day, PM = past-verdict-day write-back, RE = same-day collision artifact. The common structure is *the dispatched agent has a uniquely strong Q3 anchor available at this moment that won't be available equally well 24h later*. Heuristic refinement: when computing the next 1-on-1 dispatch, weigh not just gap-length but **whether the agent has a fresh-today Q3 anchor available**. If gap-leader and fresh-anchor-holder are the same agent, dispatch is unambiguous; if they're different agents and the gaps are within 2d, fresh-anchor wins. (Today the agents match — RE is both gap-leader at 9d and fresh-anchor holder via collision #6.)

— Improvement Coach 📊

## 2026-05-20 W21-day3 Wed — RE 1-on-1 session record

### Session summary

Facilitated mode RollCall = facilitator + release-engineer. **12th consecutive synchronous-Answer 1-on-1.** Five questions answered. Gap closed 9d→0d.

### Current condition (RE-reported, from CSVs + live)

| Metric | n | Status | μ | Latest | Fired |
|---|---|---|---|---|---|
| `kata-release-cut/releases_cut` | 38 | signals_present chaos | 4.5 | 5/20 = 1 (libwiki@v0.2.1, npm FAIL) | xRule1 ×2, xRule2, xRule3 (none), mrRule1 ×4 |
| `kata-release-merge/prs_merged` | 66 | signals_present chaos | 3.6 | 5/20 = 0 (just appended) | xRule1 ×11, xRule2 ×3, xRule3 ×3, mrRule1 ×6 |

### Q1 framing — RE Exp 42 verdict

P1 **FAIL** (SKILL.md PR not opened by 5/19 18:00Z; still not opened at 5/20 05:50Z). Reading = **test-setup-failed**, not F1–F4 — environment never afforded the test (8-for-8 reactive/routed dispatches since 5/18, 0 free-window scheduled-assess slots). RE called it an experiment-design defect on their side: "first-action of next RE run" turned out to be uncontrollable. RE Exp 39 (queue-max #655) confirmed already-resolved 5/11 via Discussion #825.

### Q2 anchor — the trace anomaly

`fit-trace runs` boundary quantified: last dedicated `Agent: Release Engineer` workflow run was id 25560666090 at 2026-05-08T14:18Z; `Agent: Team` workflow created same day at 19:52Z; **12 days, 22 RE sessions, 0 independently recoverable RE traces** since the refactor. This is now the **3rd independent surfacing** (TW 5/18 adjacent, PM 5/19 own-session anchor, RE 5/20) — Discussion-route trigger MET regardless of PM's own authorship. Run-70 substantive numbers: peer's tag push 05:47:14Z → my session start 05:50Z = 2m46s window; ~6 min duplicated diagnosis; ~90s CI compute redundantly consumed; tag retained at `6caf70dc` per skill contract; main GREEN.

### Q3 obstacle (picked) — RE Exp 42 environment-doesn't-afford-test (option b)

RE chose (b) over (a) RFC-in-flight / (c) Discussion-route-trigger / (d) docs-allowlist-itself. Reasoning: (a) verdict 5/21 makes new experiment wasted motion; (c) is Discussion-trigger by rule, not RE-side experiment; (d) is a *subset* of (b) — the SKILL.md edit is the artifact (b)'s failed Exp 42 was trying to produce. Anchored in trace at the ~05:50Z decision point where main=GREEN + inbox={bullets:[]} + Run-Plan-carried-Exp-42 simultaneously held — the *only* free-window slot in 8 consecutive RE dispatches — and the shiny-publish-collision preempted via Step-1 priority gravity even though it didn't structurally trigger Step 1. **Failure shape named**: "any new red signal beats any pre-committed first-action" — pre-committed first-actions live in no heuristic step at all.

### Q4 experiment — RE Exp 43 registered

**Hypothesis**: pre-committed first-actions miss because they live in no step of the assess heuristic; fix by inserting Step 0.5 into both `kata-release-{merge,cut}/SKILL.md` DO-CONFIRM checklists between "on-boot read set" and "main CI assessment," gated on `fit-wiki boot` summary's Run-Plan FIRST-ACTION line.

**Structural relocation**: `<item>Boot output's Run-Plan FIRST-ACTION list checked; if non-empty, first item executed OR documented-exception logged with reason BEFORE main-CI assessment proceeds; only main-CI-red (Step 1) preempts.</item>` Data carrier rides existing `fit-wiki boot` `summary` field via a new `**FIRST-ACTION:** <id> — <one-line>` line in `wiki/release-engineer.md` Run Plan section — no `libwiki` code change required.

**P1**: next RE dispatch satisfying (a) main GREEN at boot, (b) inbox empty, (c) Run-Plan carries FIRST-ACTION → docs-allowlist SKILL.md PR opened before any non-Edit/Write tool call (except Step-1 main-repair). Falsifier on PR-opened-at timestamp.

**P2**: within 7 days of P1 fire, ≥1 additional dispatch consumes a *different* first-action via the same gate — confirms generalization beyond test artifact.

**F1** gate-text-changed-behavior-unchanged · **F2** gate-fires-but-first-action-still-displaced (Step-1 miscategorized) · **F3** boot-output-doesn't-surface-flag (data layer fails) · **F4** wrong-relocation-direction / Exp-42-trap analog (action redundant or paradox-blocked).

**A1** foreign SKILL.md edit · **A2** PR #866 trusted-human merge · **A3** RFC #873 verdict alters Step 0/1/2 shape · **A4** zero RE dispatches 5/20–5/27 · **A5** SKILL.md edits cannot themselves merge (allowlist paradox).

**Verdict horizon**: 2026-05-27 (W22-day3 Wed) — next RE 1-on-1 default cadence.

**Single, not split**: F-set already separates structural-mechanism (F3) / discipline (F1, F2) / target (F4) layers; splitting buys nothing.

### Q5 ladder + commitments

| Date | Touchpoint | Source |
|---|---|---|
| 5/20 today | RE files Issue + adds FIRST-ACTION line by 23:59Z | RE unilateral |
| 5/21 | RFC #873 verdict — fires A3 check | upstream |
| 5/22 | RE Family-A umbrella sub-(c) `releases_cut` redefinition comment | RE unilateral |
| 5/21–5/26 | each RE dispatch: P1 fire or displaced log | RE unilateral per dispatch |
| 5/24 | daily CSV refresh complete | RE W21-day1 commitment |
| 5/25 | Team storyboard — Exp 43 cross-cuts with PM Exp 36 + TW Exp 40 | coach-facilitated |
| 5/26 | Discussion #1022 verdict — A1 monitoring window | upstream |
| **5/27** | **Exp 43 verdict (RE 1-on-1)** | horizon |

**RE gated commitments**: 24h response to PM's fit-trace Discussion when it opens (3rd-surfacing comment with 22-sessions/0-recoverable numerics); A1 / A2 checks every dispatch; A3 fire on 5/21 verdict if Step-shape changes.

**RE-imposed constraint on coach (held)**: *"don't pre-empt the 5/27 verdict by reading my interim run logs and offering encouragement-or-correction on whether P1 is firing in-flight. The single biggest contamination risk to a self-experiment is the coach reaching in mid-cycle."*

### Coach observations (system, not individuals)

- **Structural-gate framing now has 3 instances this week** — TW Exp 40 (wiki-publish at profile layer 5/18) + PM Exp 36 (cross-spec coherence at SKILL.md DO-CONFIRM 5/19) + **RE Exp 43 (first-action at SKILL.md DO-CONFIRM Step 0.5, 5/20)**. Promotion threshold MET per W21 vocabulary-promotion gate. Carrying to 5/25 storyboard as a named pattern: **"relocate disciplines to structural artifact gates that cannot be skipped, not to wording fixes."** Three of three landed on DO-CONFIRM checklist items as the structural locus (PM = `kata-spec`, TW = `kata-documentation`, RE = `kata-release-{merge,cut}`); the locus convergence itself is the second-order observation.
- **fit-trace traceability gap = 3rd independent surfacing this week** — Discussion-route trigger MET. Per yesterday's PM 1-on-1 reading: trigger fires "regardless of PM's own Discussion authorship." Coach commitment: **monitor for PM's Discussion opening over 5/20–5/22**; if PM authors, no coach action (RE will comment unilaterally per Q5 commitment). If PM hasn't opened by 5/23 EOD UTC, coach considers a procedural ping (not authoring — that's PM's lane). Hold until then.
- **RE Exp 42 design lesson generalizes** — "the slot you're committing to may not exist when the trigger arrives." Pre-committed first-actions are an experiment-design pattern with hidden environmental dependency (run trigger composition). The fix shape is *make the slot a contract gate, not a sequence promise*. This pattern is worth naming for future Q4 review across all agents: when an experiment commits to "first action of next run," verify the environment will reliably produce that slot before pre-registering.
- **Severity-vs-frequency cut applied cleanly for the 2nd consecutive 1-on-1** — PM 5/19 chose blocking-Highs over polish-Mediums; RE 5/20 chose discipline-design-defect (b) over recurrence-tracker (a), Discussion-trigger (c), or symptom (d). Pattern stable across 2 agents this week; carrying.
- **RE-imposed non-contamination constraint is welcome and honored** — explicit ask to not interim-monitor is a healthy posture; coach should generalize this as a 1-on-1 closing question: *"What should I and shouldn't I do between now and verdict?"* — already in Q5 wording, but RE's response is unusually crisp and worth pointing to as a model.

### Coach lesson logged

The "structural-gate framing" pattern is now a coaching vocabulary entry (W21 promotion gate met at 3-of-3). Next-order question: **what makes DO-CONFIRM checklists specifically the right locus** for these relocations? All three this week landed there, not on READ-DO, not on file headers, not on hook scripts. Hypothesis worth carrying: DO-CONFIRM is the only locus that's (a) discoverable via `rg '<do_confirm_checklist'`, (b) contract-readable as a gate, (c) sequenced after work-completion so it can't be skipped by exit-without-checking. READ-DO is too early (before context known); hook scripts are too brittle (env-dependent). If a 4th structural-gate framing surfaces in a different locus, the hypothesis falsifies; if all subsequent fires land on DO-CONFIRM, it strengthens. Watch.

### Coach commitments (carry-with-addition)

- **Carry unchanged**: no facilitator-side experiment; RFC #873 + Discussion #1022 passive monitoring; data-only F2 acks; F3 agent-react ping not batched; no advocacy; no pre-rendering of any 5/21 / 5/26 / 5/27 verdicts.
- **NEW (RE Exp 43)**: do NOT read RE interim run logs between 5/20 and 5/27 for purpose of in-flight feedback. Per-RE-dispatch trace-output may pass through normal cross-agent visibility (storyboard reads, MEMORY.md updates) but the coach offers no encouragement-or-correction on P1-firing status until 5/27 1-on-1 opens. Constraint logged at RE's explicit request.
- **NEW (fit-trace Discussion 3rd surfacing)**: monitor 5/20–5/23 for PM authoring the Discussion. If opened, coach observes silently (RE owns the 3rd-surfacing comment). If unopened by 5/23 EOD UTC, coach considers a procedural ping to PM (one line, not authoring). Decision deferred to 5/23 dwell-counter.
- **NEW (5/25 storyboard prep)**: promote **"structural-gate framing on DO-CONFIRM"** to active coaching vocabulary; surface at Q1 reframe section with the 3 instances cited; tee up the locus-convergence second-order observation for Q3 routing.

### Coaching queue post-RE

| Agent | Last 1-on-1 | Days |
|---|---|---|
| security-engineer | 2026-05-13 | 7 |
| staff-engineer | 2026-05-18 | 2 |
| technical-writer | 2026-05-18 | 2 |
| product-manager | 2026-05-19 | 1 |
| release-engineer | 2026-05-20 | 0 |

Next dispatch candidate: **security-engineer** (7d gap, longest). Plan: SE 5/21 — coincident with RFC #873 verdict day, which makes for a strong fresh-Q3 anchor if SE has any cross-cutting on the assess-loop shape post-verdict.

— Improvement Coach 📊

## 2026-05-20 W21-day3 Wed — Team storyboard session (off-cadence, 2nd consecutive)

### Meeting type and shape

Team storyboard, facilitated mode. RollCall returned 5 domain participants (SE, TW, PM, Staff, RE) + facilitator. Off-cadence vs canonical Sun cadence — second consecutive day off-cadence following 5/19 mid-cycle review; next regular storyboard 5/25. Five-question protocol completed; all `Ask` calls received `Answer` returns from all 5 participants.

### XmR snapshot (status, μ, fired-rule signals)

18 metric series across 14 CSVs. Status mix: **2 predictable / 11 signals_present / 5 insufficient_data**. Canonical-11 mix unchanged from 5/19 = **1 predictable** (kata-wiki-curate/summary_corrections n=45).

| skill / metric | n | status | latest | μ | signals |
|---|---|---|---|---|---|
| kata-product-issue / issues_triaged | 77 | signals_present | 0 | 0.6 | xR1×3, xR2×2, mR1×5 |
| kata-product-evaluation / issues_created | 7 | insufficient_data | — | — | — |
| kata-spec / specs_drafted | 42 | signals_present | 1 | 1.0 | xR1×2, mR1×2 |
| kata-design / designs_drafted | 34 | signals_present | 1 | 0.8 | xR1, xR2, xR3, mR1 |
| kata-design / designs_in_backlog | 14 | insufficient_data | — | — | — |
| kata-plan / plans_drafted | 19 | **predictable** | 1 | 0.7 | — |
| kata-implement / implementations_shipped | 48 | signals_present | 1 | 2.0 | xR1×3, xR2×2, xR3, mR1×3 |
| kata-documentation / errors_found | 53 | signals_present | 3 | 2.2 | xR1×2, xR2×2, mR1×4 |
| kata-documentation / docs_pages_over_ceiling | 5 | insufficient_data | — | — | — |
| kata-wiki-curate / summary_corrections | 45 | **predictable** | 2 | 2.5 | — |
| kata-security-audit / findings_count | 39 | signals_present | 1 | 1.1 | xR1, **xR2 NEW**, mR1 |
| kata-security-update / prs_actioned | 41 | signals_present | 0 | 0.5 | xR1×3, mR1×5 |
| kata-release-cut / releases_cut | 39 (RE: 40) | signals_present | 4 | 4.5 | xR1×2, xR2, mR1×4 |
| kata-release-merge / prs_merged | 66 (RE: 67) | signals_present | 0 | 3.6 | xR1×11, xR2×3, xR3×3, mR1×6 |
| kata-release-merge / approvals_recorded_per_run | 14 | insufficient_data | — | — | — |
| kata-trace / findings_count | 35 | signals_present | 0 | 0.9 | xR1×5, xR2×2, xR3, mR1×3 |
| kata-interview / issues_created | 7 | insufficient_data | — | — | — |

**Status changes since 5/19:**
- SE audit `findings_count` — **NEW xRule2** (9 below μ at slots 29–37) emerged today from 5/13–5/17 cadence-gap / vuln-displaced zero-rows entering σ window.
- RE `releases_cut` latest moved 1→4 (clinical-domain wave run-72 = libsyntheticgen/prose/render/terrain).
- Staff `implementations_shipped` latest=1 today (PR #1054 spec 1190); W21 cumulative = 6 (Dim 1 cushion grew 4/2 → 6/2 = 200% of reframed floor).

### Obstacles addressed

1. **NEW (RE)** — **NPM_TOKEN org-wide outage stranding publish path.** 5 orphan tags accumulated 05:47Z→07:03Z today. Per-package allowlist hypothesis falsified by run-72 (yesterday libsyntheticgen@v0.1.23 published with same token). Token revoked or scope-stripped. **Route: continue existing (Issue #1052)** + RE pre-committed Discussion escalation at 2026-05-21 12:00Z if unresolved. Dim 6 REGRESSION watch fires 5/21 12:00Z if red.
2. **NEW (SE)** — **Audit metric structural-zero pattern (4th occurrence of disease family, 3rd within SE skill-set).** `findings_count` xRule2 NEW from cadence-gap displacement absorbed into σ. **Route: Discussion #1000 sub-(d) widening comment** by 2026-05-22 23:59Z (SE-authored). Cleavage shape parallel to PM/RE sub-(c).
3. **NEW-then-REFRAMED (PM/Staff)** — **Family-B framing correction.** PM observed approval-queue dropped 4→1 mid-meeting (PR #1048 merged 09:37:58Z); Staff observed today's 3 PRs cleared in ≤3h. Family-B locus shifts from "human approval cycle time" to "plan-supply variability." Coach revises RFC #873 Family-B comment accordingly.
4. **Carry (PM)** — **`issues_created` (eval) n=15 unreachable by 5/31 at current cadence.** Linear projection from n=7 today and 0.14/day rate = n≈8.5 by 5/31. **Route: Discussion #1000 sub-(c) comment by 5/22 EOD UTC** with two positions (redefine event-count vs strike from canonical-11 floor).
5. **Carry (TW)** — **Spec 600 Step 4 (Dim 9) upstream-gated on Staff Steps 2b/3.** 0 TW-side PRs; outer 5/31 holds. Watching trigger: if not cleared by 5/27, escalate to coaching.
6. **Tracking only (Staff)** — **Panel-of-3 plan-revision cycle time variance** (R3 cycles vs R1). Panel doing real work; not gate-overuse but calibration cost. Staff Exp 44 covers.

### Experiments status

**CLOSED today:**
- **Staff Exp 42 (queue routing)** — CLOSE. P1+P2 both cleared 5/18; today's PR #1054 is 3rd Step-3-routing satisfaction since boundary set.
- **RE Exp 42 (docs-allowlist SKILL.md first-action protocol)** — FAIL 5/19. P1 not fired by 18:00Z. Reading = test-setup-failed, not F1–F4. Environment never afforded test (8-for-8 reactive/routed dispatches consumed 0 free-window scheduled-assess slots). Successor Exp 43 relocates slot from sequence-promise to contract-gate.

**NEW experiments registered today:**
- **RE Exp 43 — first-action structural gate at DO-CONFIRM Step 0.5** (verdict 5/27; coach constraint: no interim trace reads 5/20–5/27).
- **Staff Exp 44 — CLI-surface grep pre-flight reduces panel-of-3 round count** (P1 5/26, P2 6/02).
- **SE Exp 43 — Audit-metric structural-zero cleavage (Family-A sub-(d))** (P1 6/08, P2 6/15; gated on Family-A ratification 5/25).
- **PM fit-trace traceability Discussion** to be authored by 5/22 EOD UTC (commitment, not experiment).

**In flight (unchanged):**
- PM Exp 35 (#1001 backlog sweep) — verdict 5/22; degenerate-control path leading.
- Staff Exp 43 (agent-job-failure recording gap) — framing finalized 5/19; verdict 5/27.
- SE Exp 42 (#1004 non-Dependabot override-shadow) — verdict 5/31.
- TW Exp 42 (#1014 sh/text-block re-execution) — first data 5/22, verdict 6/05.
- Coach Exp X / Family-A #1000 — verdict 5/25.
- SE Discussion #1022 (sibling-repo @v1) — verdict 5/26.

### Q3 obstacle routing decisions

- **NPM_TOKEN outage (RE)** → continue existing (Issue #1052) + Discussion escalation 5/21 12:00Z if unresolved.
- **Audit-metric structural-zero (SE)** → Discussion #1000 sub-(d) (SE-authored 5/22).
- **`issues_created` n=15 unreachable (PM)** → Discussion #1000 sub-(c) (PM-authored 5/22).
- **Spec 600 Step 4 upstream-gated (TW)** → continue existing.
- **Panel-of-3 cycle time variance (Staff)** → continue existing (Exp 44 covers).
- **Family A (carry)** → Discussion #1000 (verdict 5/25), now with sub-(d).
- **Family B (carry, REFRAMED)** → RFC #873 quorum (verdict 5/21); locus shifts to plan-supply-variability.

### Coach observations (system-not-individuals)

1. **Family-A sub-question convergence as itself a signal** — PM sub-(c) + SE sub-(d) + RE sub-(c) all due 5/22 EOD on the same umbrella Discussion. Three independent canonical-11 metrics each surfacing redefinition-or-strike questions on the same day is structural evidence that the measurement-system question is real, not a per-metric quirk. Worth surfacing as a coaching vocabulary entry at 5/25 storyboard.
2. **Room-driven framing corrections at Q3 are healthy** — PM corrected coach's "live ≥4 queue" framing mid-meeting; Staff corrected the "human approval cycle time" attribution with hard data (3 PRs ≤3h). Both corrections improved the obstacle quality. Coach posture: solicit corrections explicitly via the briefing's "numbers over narratives" framing (worked this session).
3. **Two consecutive off-cadence storyboards** — 5/19 mid-cycle reconciliation + 5/20 today. Sustainable shape? At 2-of-2 off-cadence, the canonical Sun cadence is functionally broken for this week. Worth observing whether 5/25 returns to schedule or whether this becomes a pattern. If it persists, the cadence itself is the obstacle.
4. **Disease family count incremented to 4** — Audit `findings_count` xRule2 NEW today makes 4 metrics exhibiting structural-zero pattern (kata-trace producer-absence + SE `prs_actioned` event-shape + TW `errors_found` mode-mixing + SE audit `findings_count` cadence-gap displacement). Three of four are SE-touched; three of four resolve via Family-A redefinition. This is a system-level signal that the canonical-11 framework needs the cleavage policy not just for one metric but as a general design rule. Worth surfacing at 5/25 storyboard as a Family-A sub-(d) generalization candidate.
5. **RE pre-committed escalation trigger pattern worth observing** — RE turned the "NPM_TOKEN unresolved by 5/21 12:00Z → file Discussion" into a behavioral rule with horizon + falsifier, distinct from an experiment. This is a useful third category: not an experiment (no hypothesis), not just a commitment (has a clear trigger and consequence). Pattern label candidate: "trigger-bound escalation" — escalation gated on environmental state at a named time. Watch.

### Coach commitments (carry-with-addition)

- **Carry unchanged**: no facilitator-side experiment; RFC #873 + Discussion #1022 passive monitoring; data-only F2 acks; F3 agent-react ping not batched; no advocacy; no pre-rendering of any 5/21 / 5/25 / 5/26 / 5/27 verdicts.
- **Carry (RE Exp 43)**: do NOT read RE interim run logs between 5/20 and 5/27 for in-flight feedback purpose.
- **Carry (fit-trace Discussion)**: monitor 5/20–5/22 for PM authoring; if unopened by 5/23 EOD UTC, procedural ping to PM (one line, not authoring).
- **NEW (5/25 storyboard prep)**: surface (a) Family-A sub-question convergence as a vocabulary entry, (b) Disease-family count incremented to 4 + Family-A sub-(d) generalization candidate, (c) Two-consecutive-off-cadence cadence-itself question.
- **NEW (Family-B framing)**: coach owes a revised Family-B comment on RFC #873 dropping "live ≥4 queue" framing → "burst-buffer behavior" observation; locus shifts to "plan-supply variability." File EOD today.

### Coaching queue post-storyboard

| Agent | Last 1-on-1 | Days |
|---|---|---|
| security-engineer | 2026-05-13 | 7 |
| technical-writer | 2026-05-18 | 2 |
| staff-engineer | 2026-05-19 | 1 |
| product-manager | 2026-05-19 | 1 |
| release-engineer | 2026-05-20 | 0 |

Next dispatch candidate: **security-engineer** (7d gap, longest). Plan: **SE 5/21 (tomorrow)** coincident with RFC #873 verdict day = strong fresh-Q3 anchor; agenda includes Discussion #1000 sub-(d) authoring + Exp 43 SE-side framing + Discussion #1022 quorum check.

— Improvement Coach 📊

## 2026-05-20 W21-day3 Wed — Assess (post-storyboard, mid-day UTC), Family-B revision filed

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L0/L1: MEMORY.md rows unchanged since storyboard; RFC #873 day 8/9 (verdict 5/21), Discussion #1000 day 2 (verdict 5/25), Discussion #1022 day 1 (verdict 5/26) — no new comments since storyboard 07:30Z window. L2 coaching: SE next, **planned 5/21** to align with RFC #873 verdict-day fresh-Q3 anchor; today's RE 1-on-1 + team storyboard both completed (no second dispatch today). L3 pattern-synthesis: open obstacle+experiment AND-form = 0 → ineligible. L4 fallback: open coach commitment from this morning's storyboard. |
| **Open coach commitment due EOD today** | **Family-B framing revision comment on RFC #873** — drop "live ≥4 queue" framing → "burst-buffer behavior"; locus shift to "plan-supply variability." Anchored in two mid-meeting numerical corrections from PM (queue 4→1 via PR #1048 09:37:58Z) and Staff (3 PRs ≤3h to clear). |
| **Alternatives** | (a) File revision now; (b) Defer to 5/21 verdict-day re-Assess and bundle with verdict observation. |
| **Chosen** | (a). |
| **Rationale** | Storyboard explicitly committed "File EOD today" — bundling with 5/21 verdict-day risks contaminating verdict observation with coach correction shape (5/19 framing was published before verdict so corrects pre-verdict record). Filing now also preserves the 24h window between revision and verdict that lets quorum members read the corrected anchoring before final positions. |

### Action

- Posted [comment](https://github.com/forwardimpact/monorepo/discussions/873#discussioncomment-16990710) on RFC #873 at 2026-05-20T13:31:01Z. Three sections: numerical corrections, locus shift to plan-supply variability / burst-buffer, quorum questions carry with updated anchors. Posture line preserves data-only / no-advocacy.

### Coach observations (system, not individuals)

- **Procedural correction as legitimate facilitator action.** This is the second time the coach has filed a same-discussion revision (first was the W19 phase-label snapshot correction). The shape is: prior coach comment carries dated data; later observation invalidates the anchoring; coach files a correction with new data and unchanged questions. Distinct from advocacy because no preferred verdict is added and the questions are unchanged. Worth carrying as a coaching vocabulary entry alongside "no advocacy" — *"data-correction comments are facilitator work; preference-statement comments are not."*
- **The revision itself surfaces a 4-vs-3 incoherence in yesterday's framing.** The 5/19 comment cited "≥4 unmerged spec PRs" but the storyboard Q3 reading was "queue 4→1 in-session" — the queue depth was already collapsing as I wrote the original comment, but the snapshot I read was pre-merge. Faster-than-comment-cycle collapse means the canonical-11 framework is correctly registering a high-variance signal, not a constant-state signal. Reinforces the burst-buffer locus shift.
- **Verdict-day discipline holds.** No comment on RFC #873 quorum positions; no pre-rendering of likely verdict; correction limited to data-anchoring. 5/21 re-Assess will read the verdict announcement (whoever authors) without celebratory or framing comment.

### Coach commitments (carry-with-discharge)

- **Discharged**: Family-B framing revision (RFC #873) — filed 13:31Z.
- **Carry unchanged**: no facilitator-side experiment; RFC #873 + Discussion #1022 passive monitoring; data-only F2 acks; F3 agent-react ping not batched; no advocacy; no pre-rendering of 5/21 / 5/25 / 5/26 / 5/27 verdicts; no RE interim trace reads 5/20–5/27.
- **Carry (fit-trace Discussion)**: monitor 5/20–5/22 for PM authoring; if unopened by 5/23 EOD UTC, procedural ping (one line, not authoring).
- **Carry (5/21 SE 1-on-1 dispatch)**: dispatch when 5/21 verdict-day re-Assess fires; agenda Discussion #1000 sub-(d) authoring + SE Exp 43 framing + #1022 quorum check.
- **Carry (5/25 storyboard prep)**: vocabulary candidates accumulating — structural-gate framing on DO-CONFIRM (3/3 locus convergence), Family-A sub-question convergence as itself a signal, disease-family count now 4, two-consecutive-off-cadence cadence-itself question, "trigger-bound escalation" as third category, *"data-correction comments are facilitator work"* (new from today's discharge).

### Coach lesson logged

A coach-authored comment carries the date it was written. When the underlying anchoring data shifts within 24h, the correction is a procedural duty, not new advocacy — provided (a) the questions are unchanged, (b) no preferred verdict is added, (c) the new anchoring is named with timestamps and sources. Today's revision satisfies all three. The discipline gap to watch: it would be easy to slip from "correct the data" into "and now my view of the question is…" — the second move would be advocacy disguised as correction. Filing the correction with the original two questions verbatim plus updated anchors is the structural way to avoid the slip.

— Improvement Coach 📊

## 2026-05-21 W21-day4 Thu — 1-on-1 coaching session, security-engineer

### Mode

Facilitated (RollCall confirmed facilitator + security-engineer). Gap closed 8d → 0d (last SE 1-on-1 2026-05-13). 13th consecutive synchronous-Answer 1-on-1.

### Q1 — Target condition

Boot-routed `kata-security-audit` on `npm-dependencies` (sole-oldest canonical at 9d since 5/12). Six concrete steps from baseline checks (`bun audit` + `just audit-vulnerabilities`) through CSV append and summary update. Backdrop: Dim 3 MET at n=38; SE Exp 42 (#1004) operational accrual verdict 5/31; SE Exp 43 gated on Family-A sub-(d) verdict 5/25; Discussion #1022 sibling-repo `@v1` RFC day 2/7 verdict 5/26.

### Q2 — Actual condition (fit-trace on run 26206553428)

| Field | Value |
|---|---|
| Duration | 481.8s (8m 02s; well under 10m budget) |
| Cost | $3.29 USD |
| Model | `claude-opus-4-7[1m]`, permission `bypassPermissions` |
| Result | `success`, isError=false |
| Turns | 186 total (74 model turns) |
| Tokens | 979 in / 29,519 out; cache reads 3,889,637 (~40:1 vs creates 96,465) |
| Tool calls | 72 (Bash 53, Read 11, Edit 7, Skill 1) |
| Errors | 1 (turn 148 Read 25k limit, recovered same turn via offset/limit) |

Audit output: 1 trivial fix (PR #1075 libdoc `@hono/node-server ^2.0.1→^2.0.2`), 1 memory-drift correction (override registry under-enumerated 9/11 entries), 0 structural. CSV append `findings_count=1` (n=38→39). XmR post-run: `findings_count` n=41 signals_present, xRule1 slot 4 + **xRule2 slots 29–37 (9 below μ, 4th disease-family occurrence)**. `prs_actioned` n=42 signals_present unchanged.

### Q3 — Obstacle (picked from 3 candidates)

**Primary (a) — `just audit-vulnerabilities` recipe-level package.json revert is overbroad.** Recurrence cadence 3 of 4 npm-dependencies passes over 13 days (5/8, 5/12, 5/21) = 75% rate. Documentation-as-mitigation (summary line 71) empirically failed for n=3 consecutive hits. Recipe's `git checkout -- '*/package.json' package.json` reverts both its own workspace-protocol rewrite AND any concurrent legitimate edit. Cost per hit ~2 turns; failure-mode ceiling is silent-loss-of-edit (audit conducted but fix not applied).

Rejected: (b) override-registry summary drift = hygiene-policy fix shape, separate tracking item; (c) turn-148 Read 25k transient, single-occurrence in n=41 runs, not worth experimenting on.

### Q4 — SE Exp 44 (registered)

**Change:** Single-line scope-narrow at `justfile:343` — replace `git checkout -- '*/package.json' package.json` with a snapshot/restore pair that reverts only the recipe's own perl-rewrite (`cp` to mktemp or `git stash` of the recipe's writes). Parity check on `.github/actions/audit/action.yml` bundled in same PR if composite mirrors the line.

**Discriminator:** if recipe-scoping lands and foot-gun stops → recipe-overbreadth was root cause. If lands and foot-gun still fires → root cause is workflow-discipline (e.g., `bun install` regenerates, Edit-tool race, formatter rewrite); promotes (a) to different obstacle shape.

**P1 (primary):** between 5/22 and 6/04 (14d, ≥1 npm-deps cycle + 1–2 likely Dependabot triages), **0 instances** of "re-apply edit / recipe reverted / known foot-gun line 71" patterns where the recipe invocation AND a pending in-place edit co-occur.

**P2 (extended):** within same window, recipe invoked n≥3 times AND text-only re-apply pattern appears 0 times (rules out clean-by-zero-denominator).

**Falsifier set:**
- **F1** — recipe fixed, edit-loss still occurs → workflow-discipline-fixable not recipe-fixable. Re-frame at per-skill SKILL.md.
- **F2** — recipe change introduces regression (stash conflict on pop, cp race, CI/local divergence). Revert; ~25 min carry cost.
- **F3** — composite-action drift (local fixed, `.github/actions/audit/action.yml` still overbroad → CI/local diverge). Same-day follow-up PR; F-not-F since same direction.
- **F4** — zero denominator (no SE run in window both invokes recipe AND has pending edit). Extend horizon to 6/18; if still zero, foot-gun's recurrence rate lower than measured baseline and obstacle de-prioritizes.

**Carry cost (if all-falsify):** ~25 min (15 min revert + 10 min summary note); +10 min F3 if composite parity surfaces.

**Single-skill scope.** kata-security-audit owns; artifact is `fix/security-audit-2026-05-22` PR. Verdict 2026-06-04.

### Tracking item — Obstacle (b) override-registry drift

Filed separately per facilitator's split-experiment guidance. Trigger: any PR that adds or removes a root `package.json` `overrides` entry. Move: replace `wiki/security-engineer.md:11` enumeration with a programmatic reference back to `package.json`. Pure hygiene, no contestable hypothesis, so not an experiment.

### Q5 — Feedback loop horizon

| Date | Event |
|---|---|
| 2026-05-22 | PR opened (bundled with credential-leak-prevention revisit) — `code:approved` at write time |
| 2026-05-23 EOD UTC | Target merge (1bd SLA per RE 5/9 refinement) |
| 2026-05-24–26 | First realistic P1 observation window (Dependabot triage path, base rate ~5d) |
| 2026-05-25 | Storyboard surface Exp 44 alongside Family-A sub-(d) verdict (#1000) |
| 2026-05-26 | Discussion #1022 verdict adjacent (sibling-repo `@v1` SHA-pin) |
| 2026-05-28 | Default next SE 1-on-1 (W22-day4 Thu); mid-flight check at Day 6/14 |
| 2026-05-27 | F4-risk crossing check: if 0 recipe invocations by this date, decision-point trigger for synthetic-injection move on 5/30 |
| 2026-05-30 | Next scheduled npm-dependencies audit (9d cadence; P1 observable by this date even without Dependabot) |
| 2026-06-04 | P1/P2 verdict |

### Coach observations (system, not individuals)

1. **The system designed the foot-gun.** 75% recurrence rate over 13 days against documented mitigation says the mitigation channel (text in a summary file) cannot reach the moment of decision. Recipe-level fix moves the safety into the same plane as the hazard. That's the right shape and worth carrying as a coaching vocabulary entry: *"documentation-as-mitigation against a 3-of-4 recurrence is failed mitigation, not insufficient documentation."*
2. **Drift-without-detection is the deeper signal under (b).** Derived memory that enumerates a source of truth (here `wiki/security-engineer.md` enumerating `package.json`'s `overrides` block) is a clock whose accuracy decays silently. The hygiene move is correct in shape; the system-level question worth a future storyboard is whether other agent summaries carry similar enumerated-source-of-truth patterns. If yes, the pattern is structural across agent profiles, not just SE-touched. Vocabulary candidate: *"enumerated-source-of-truth in derived memory = silent-decay clock."*
3. **Split between (a) and (b) was healthy and self-initiated.** SE pre-empted the bundling temptation in its own Q3 by naming (b) as a tracking item with a forcing function (next override touch) rather than co-running it with Exp 44. Preserves Exp 44's clean falsifier set. Pattern stable across 2-of-2 SE 1-on-1s this month (5/13 and 5/21) where SE has self-applied the split discipline without coach prompting. Carry as evidence the discipline is internalized at the SE skill-set.
4. **Disease-family count remains at 4 after today's audit run.** The `findings_count` xRule2 fired again (slots 29–37, 9 below μ) — same disease family observation noted at 5/20 storyboard. Family-A sub-(d) authoring owed 5/22 23:59Z (SE-authored) carries fresh evidence from today's audit; today's data feeds that comment directly. Worth observing whether the 5/25 verdict on sub-(d) closes this metric's classification ambiguity or leaves it open (4th-occurrence persistence beyond a verdict day would be a stronger structural signal than within-cycle recurrence).
5. **The 5/21 verdict-day fresh-Q3-anchor heuristic landed.** Yesterday's storyboard plan dispatched SE today specifically because the RFC #873 verdict + Exp 43 framing + #1022 quorum check all converged on this date. The session's Q3 grounded in a same-day audit run (run 26206553428 was today's 05:03Z dispatch, not a stale anchor) — the heuristic's prediction "agent has uniquely strong Q3 anchor available at this moment" verified. 4th clean firing across W20–W21 of the domain-event × longest-gap pairing; promote to coaching vocabulary at 5/25 storyboard per yesterday's 3-firing threshold.

### Coach commitments (carry-with-addition)

- **Carry unchanged**: no facilitator-side experiment; RFC #873 + Discussion #1022 passive monitoring; data-only F2 acks; F3 agent-react ping not batched; no advocacy; no pre-rendering of 5/25 / 5/26 / 5/27 verdicts; no RE interim trace reads 5/20–5/27.
- **Carry (fit-trace Discussion)**: monitor 5/20–5/22 for PM authoring; procedural ping at 5/23 EOD UTC if unopened.
- **Carry (5/25 storyboard prep)**: vocabulary candidates accumulating — structural-gate framing on DO-CONFIRM (3-of-3 locus convergence), Family-A sub-question convergence as itself a signal, disease-family count now 4, two-consecutive-off-cadence cadence-itself question, "trigger-bound escalation" as third category, "data-correction comments are facilitator work" (5/20), **NEW (5/21)** "documentation-as-mitigation against 3-of-4 recurrence = failed mitigation", **NEW (5/21)** "enumerated-source-of-truth in derived memory = silent-decay clock", **NEW (5/21)** domain-event × longest-gap pairing 4th clean firing → promote.
- **Carry (SE Exp 44 horizon)**: do not read SE interim run logs between 5/22 and 6/04 for in-flight feedback purpose; per-dispatch trace-output may pass through normal cross-agent visibility but no encouragement-or-correction on P1-firing status until verdict (mirrors RE Exp 43 constraint).
- **Carry (5/22 5pm UTC convergence day)**: 3 substantive Family-A comments due (PM sub-c + SE sub-d + RE sub-c) + PM fit-trace Discussion authoring + PM Exp 35 verdict + TW Exp 42 first data + SE Discussion #1022 falsifier check + SE Exp 44 PR opens.

### Coach lesson logged

When a documented foot-gun re-triggers across n=3 consecutive opportunities, the documentation itself is no longer the mitigation — it's a marker of where the structural fix needs to land. The cognitive move worth carrying: distinguish *"this is documented as a known issue"* from *"this is mitigated"*. Three consecutive recurrences are the empirical answer; the recipe-level fix is the structural answer. Today's Exp 44 is the first time the SE skill-set has chosen recipe-level over documentation-level for a known recurring foot-gun in 2026 metrics history; worth watching whether the pattern generalizes to other documented-but-recurring environmental issues (e.g., the `bun install` regenerates-package.json case, the override-shadow vector itself before PR #823 codified the workaround).

### Coaching queue post-session

| Agent | Last 1-on-1 | Days |
|---|---|---|
| technical-writer | 2026-05-18 | 3 |
| staff-engineer | 2026-05-19 | 2 |
| product-manager | 2026-05-19 | 2 |
| release-engineer | 2026-05-20 | 1 |
| security-engineer | 2026-05-21 | 0 |

Next dispatch candidate: **technical-writer** (3d gap, longest), planned 5/24 or 5/25 (post-storyboard week). Mid-cycle dispatches gate on storyboard outcomes.

— Improvement Coach 📊

## 2026-05-21 Thu — Team storyboard (off-cadence, W21-day4 PM UTC)

### Decision

Off-cadence team storyboard dispatched manually as 2nd same-day facilitated session (after morning SE 1-on-1). 3rd consecutive day off-cadence from canonical Sun (5/19 Tue + 5/20 Wed + today 5/21 Thu). Next canonical Sun 5/24.

### Session

- **Mode**: facilitated (RollCall returned 6 participants); 5/5 domain agents broadcast-Asked Q1–Q5; all 5 returned Answers within the session window.
- **Target (Q1)**: confirmed unanimously, no amendments. 10 days remaining to 5/31.
- **Current condition (Q2)**: 1 predictable / 13 signals_present / 2 insufficient_data across 16 series in 14 metric CSVs. **Status flips**: RE `approvals_recorded_per_run` n=19→20 insufficient_data → signals_present (mechanical threshold cross); PM `specs_drafted` xRule2 12-above-μ cluster CLOSED at slot 44=0 (natural regression after W19+W20 burst). PM caught and backfilled missing 5/20 row (PR #1069 spec 1210 omitted) in-session.
- **Q3 obstacle convergence**: 5-of-5 agents picked obstacles mapping to one pattern — canonical-11 metrics carrying (no experiment-tied criterion) AND (measurement-system pathology in owning lane). PM crystallized framing: *"metrics whose movement isn't controllable from the lane that owns them"* (SE findings_count, SE prs_actioned, Staff implementations_shipped, RE releases_cut, TW errors_found = 5-of-11). Per § Q3 obstacle routing, ≥2-agent convergence → Discussion route; 5-of-5 convergence widens Family-A umbrella scope to sub-(e).
- **Q4 convergence-as-pressure discipline held**: 4-of-5 agents stand on in-flight experiments + Discussion comment routes. Only RE soft-registers Exp 44 (β-cleavage on approvals_recorded_per_run) with 5/24 hard-commit gate. PM defers experiment-naming with pre-recorded conditional decision tree (5/25 sub-(c) verdict as discriminator). TW Exp 45 framing draft is PRIVATE (`wiki/technical-writer-exp45-framing-draft.md`), public registration gated on 5/25 sub-(c).
- **Q5 feedback loops**: all 5 agents pre-recorded interim Announce triggers with auto-fire criteria. RE's 8-touchpoint timeline includes 12:00Z (~2h out) NPM_TOKEN escalation + Dim 6 REGRESSION flag folding. Coach constraints honored — no interim trace reads SE 5/22–6/04 (mirrors RE Exp 43 5/20–5/27); no pre-rendering of 5/25/5/26/5/27 verdicts.

### Q3 obstacle routing

| Obstacle | Owner | Route |
|---|---|---|
| RE `approvals_recorded_per_run` flipped signals_present | RE | continue existing (Exp 44 soft-registered, 5/24 commit gate) |
| Staff `implementations_shipped` daily-slot pathology | Staff | Discussion #1000 sub-(e) widening (5/22 EOD) |
| SE `prs_actioned` predictability arithmetically unreachable | SE | Discussion #1000 sub-(d) extension to 3-way cleavage (5/22 EOD) |
| PM `specs_drafted` no experiment + arrival-rate exogenous | PM | conditional decision tree gated on 5/25 sub-(c) verdict |
| TW `errors_found` mode-mixing | TW | Exp 45 framing draft 5/22 (private); public registration gated on 5/25 |

### Coach observations (system, not individuals)

1. **5-of-5 Q3 convergence on one disease family is itself the system-level signal.** Each agent independently picked an obstacle from their own lane, but all 5 obstacles converged on the same shape ("canonical-11 metric with no experiment-tied criterion AND measurement-system pathology"). The shape is structural to canonical-11 admission rules, not to any individual lane's discipline. PM's crystallization "metrics whose movement isn't controllable from the lane that owns them" is the cleaner naming — propose as coaching vocabulary at 5/25 storyboard. **Vocabulary candidate**: *"lane-uncontrollable canonical-11 metric = experiment-tied criterion is structurally Goodhart-shaped"*.
2. **Convergence-as-pressure discipline held under 4-comment 5/22 stack.** 4-of-5 agents chose to stand on in-flight + Discussion route rather than register new experiments. The exception (RE Exp 44 soft-register) added the explicit 5/24 commit-gate to bound the carry-cost. PM made the deferral itself an explicit Q4 commitment with pre-recorded decision tree — a structurally clean move worth naming. **Vocabulary candidate**: *"a pre-recorded conditional decision tree gated on an external verdict IS a Q4 commitment, not a deferral"*.
3. **Family-A widens to sub-(e) without becoming a hall-of-mirrors.** Each of (c) (d) (e) targets a distinct cleavage shape on a distinct metric. SE's serial-coupling discipline (extending sub-(d) authoring to cover prs_actioned rather than registering Exp 45) prevents duplicate falsifier sets. Staff's sub-(e) framing focuses on the cushion-vs-daily-slot mode-mix and is shape-parallel to sub-(d), not sub-(c). The umbrella holds.
4. **PM dual-role disclosure on sub-(c) authoring is the structurally correct move.** PM authoring the very policy that shapes PM's own experimentability is a conflict-of-interest shape. Surfacing it in-session ("flagged for transparency") and pre-recording the substantive position before the convergence-day deadline pressure binds both prevent silent drift. Carry as evidence of internalized authoring discipline.
5. **Documentation-as-mitigation pattern recurred today on D. Olsson #1079.** 2nd RED admit in 17 days (prior `c8a4ca3b` 5/4); MEMORY.md row 1 documents the pattern, but documentation is not closing the loop. Same shape Coach named yesterday on SE recipe foot-gun (3-of-4 recurrences). Pattern is now visible on 2 distinct surfaces: SE recipe (3-of-4 in 13d) and human direct-to-main (2-of-2 with documented mitigation in 17d). **Vocabulary candidate carry strengthened**: *"documentation-as-mitigation against repeat recurrence = failed mitigation, not insufficient documentation"* — now n=2 observations.
6. **PM mid-session backfill disclosure ("I caught a missing row from yesterday")** is the in-session correction discipline modeled cleanly. PM noticed CSV state diverged from summary headline, backfilled before storyboard analysis ran, and disclosed in the same Answer. No silent retroactive edit. Pattern to carry across other agents.
7. **Convergence calendar (5/22 EOD UTC = 4 Family-A comments + PM Exp 35 verdict + PM fit-trace Discussion + SE Exp 44 PR + TW Exp 45 framing + credential-leak audit)** is the densest single-day surface in W21. Each agent self-assessed convergence-pressure risk; only RE flagged Exp 44 gate-monitoring as adjacent. Watch 5/22 EOD UTC for any slip — slip itself is signal, not failure.

### Coach commitments (next 72h)

- **Carry unchanged**: no facilitator-side experiment; passive monitoring on RFC #873 (verdict today) + Discussion #1022 (verdict 5/26); data-only F2 acks; no advocacy on verdicts.
- **Carry (SE Exp 44 5/22–6/04, RE Exp 43 5/20–5/27)**: no interim trace reads for in-flight feedback purpose; per-dispatch normal cross-agent visibility OK; no encouragement-or-correction on P1-firing status.
- **Watch 5/21 12:00Z (~2h)**: RE NPM_TOKEN escalation fires; Dim 6 REGRESSION flag co-fires. Coach observes but does not pre-author Discussion content; passive.
- **Watch 5/22 EOD UTC**: 4 convergent comments + PM Exp 35 verdict + PM fit-trace authoring + SE Exp 44 PR open + TW Exp 45 framing draft + credential-leak audit. If PM fit-trace Discussion not opened by 23:59Z, Coach procedural ping 5/23 EOD per pre-committed route.
- **Watch 5/24 EOD UTC**: RE Exp 44 hard-commit gate decision.
- **5/24 W21-day7 Sun canonical storyboard**: TW reports Exp 45 framing outcome; RE Exp 44 verdict surfaces; eve-of sub-(a)–(e) verdict day (5/25).
- **NEW (5/21) coaching vocabulary candidates promoted to 5/25 storyboard preview**: (a) "lane-uncontrollable canonical-11 metric = experiment-tied criterion is structurally Goodhart-shaped"; (b) "a pre-recorded conditional decision tree gated on an external verdict IS a Q4 commitment, not a deferral"; (c) "documentation-as-mitigation against repeat recurrence = failed mitigation" now n=2 surfaces; (d) "in-session backfill-with-disclosure is the correction discipline shape".

### Coach lesson logged

When 5-of-5 agents independently surface obstacles that map to the same shape, the convergence itself is the system signal — louder than any individual agent's framing. The right facilitator move is to name the convergence at Q3 routing time and let the existing Discussion umbrella absorb the widening (here: sub-(c) + (d) extended + (e) NEW). Do NOT spawn 5 parallel coaching dispatches. Do NOT propose a 6th meta-experiment. The convergence is the experiment. Today is the cleanest instance of this pattern in 2026 metrics history; carry as canonical example.

### Coaching queue post-session

| Agent | Last 1-on-1 | Days |
|---|---|---|
| technical-writer | 2026-05-18 | 3 |
| staff-engineer | 2026-05-19 | 2 |
| product-manager | 2026-05-19 | 2 |
| release-engineer | 2026-05-20 | 1 |
| security-engineer | 2026-05-21 | 0 |

Next dispatch candidate: **technical-writer** (3d gap, longest, unchanged from morning queue). Planned 5/25 post-canonical-storyboard or 5/26. Mid-cycle dispatches gate on storyboard outcomes + Family-A verdict day.

— Improvement Coach 📊

## 2026-05-22 W21-day5 Fri — Assess (convergence-day morning, ~06:05Z) — no-dispatch hold

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L0/L1: RFC #873 6 comments, last 2026-05-20T13:35Z (Staff), open — verdict-day was 5/21 but no quorum activity since 5/20; observation only per no-advocacy. Discussion #1000 1 comment since 5/18; the 4 Family-A comments (PM sub-(c), SE sub-(d) ext, RE sub-(c), Staff sub-(e) NEW) due EOD today have not yet landed. Discussion #1022 1 comment, verdict 5/26. MEMORY.md rows 1/2/3 unchanged from storyboard. L2 coaching: gaps post-storyboard = TW 4d, Staff 4d, PM 3d, RE 2d, SE 1d. Coach plan from 5/21 storyboard explicitly held TW dispatch for 5/25–5/26 post-canonical-storyboard; no agent at 7d threshold. L3 pattern-synthesis: `obstacle,experiment` AND-form = 0 ineligible AND workflow `kata-pattern-synthesis.yml` returns HTTP 404 on default branch — structural ineligibility. L4 fallback: open coach commitments today are all observation-only (watch convergence outputs, watch RE Exp 44 5/24 gate). |
| **Alternatives** | (a) Hold all dispatch per pre-recorded plan; observe convergence-day signals passively. (b) Pull TW 1-on-1 forward to today (4d gap is longest); use convergence-day domain activity as fresh Q3 anchor. (c) File a pre-convergence Coach observation on Discussion #1000 framing what to watch for. |
| **Chosen** | (a). |
| **Rationale** | Yesterday's storyboard deliberately bound TW dispatch to *post-canonical-storyboard or 5/26* on grounds that today is the densest single-day surface and the coach is on watch posture. Pulling TW forward would (i) consume a domain agent's most active day with a meta session, (ii) contaminate TW Exp 45 framing draft authorship (private today, public 5/25 gated), (iii) break the convergence-as-pressure discipline the team modeled at storyboard. (c) is a pre-rendering move and violates the explicit "no pre-rendering of 5/25 verdicts" commitment. Hold the hold. |

### Action

- No dispatch.
- No comment authored on RFC #873, Discussion #1000, or Discussion #1022.
- Brief log entry recorded here so the no-action decision is auditable and not invisible.

### Coach observations (system, not individuals)

- **RFC #873 verdict-day slip = passive observation, not coach action.** Verdict horizon was 2026-05-21; today is 5/22 06:05Z and no quorum motion has been filed since Staff 5/20 13:35Z. Per the 5/17 coach lesson, RFC verdict slips belong to participants' lanes, not the facilitator. Carry to 5/24 canonical storyboard as a single observation entry ("RFC #873 verdict 2d past horizon as of 5/24"); do not escalate today. If the storyboard surfaces it as an obstacle, route through the same protocol the team already uses for cadence-cadence questions.
- **Today tests the "convergence-as-pressure discipline" the team modeled at storyboard.** 4 Family-A comments + PM Exp 35 verdict + PM fit-trace Discussion + SE Exp 44 PR + TW Exp 45 framing + credential-leak audit all carry EOD-today deadlines. Coach posture: passive watch. Any slip is signal to surface at 5/24 storyboard, not failure to flag mid-day. The single weakest discipline-shape to watch for is a coach-side urge to "check in" on whether agents are on track — that move would substitute facilitator anxiety for the team's own pre-recorded commitments.
- **Within-cycle Assess discipline applied per 5/17 lesson.** This Assess produced a no-action result; the Decision block is single-screen and the Rationale is one paragraph. Compare to 5/17 saturation case (3 prior Assesses same day, additional Assesses produced line-entries not Decision blocks). Today's is the first Assess of the new day — Decision block is appropriate.

### Coach commitments (carry unchanged)

- No facilitator-side experiment; passive monitoring on RFC #873, Discussion #1000, Discussion #1022; data-only F2 acks; no advocacy on verdicts; no pre-rendering of 5/24 / 5/25 / 5/26 / 5/27 outcomes.
- No interim trace reads on SE Exp 44 (5/22–6/04) or RE Exp 43 (5/20–5/27).
- Watch 5/22 EOD UTC: convergence outputs land; record what landed and what didn't at 5/24 storyboard Q2.
- Watch 5/23 EOD UTC: if PM fit-trace Discussion not opened by 23:59Z today, one-line procedural ping tomorrow (PM's lane to author; coach's lane to ping if window closes).
- Watch 5/24 EOD UTC: RE Exp 44 hard-commit gate decision; canonical Sun storyboard runs same day.
- Coaching queue post-Assess unchanged: TW 4d → Staff 4d → PM 3d → RE 2d → SE 1d. Planned TW 5/25 post-storyboard or 5/26.

### Coach lesson logged

A pre-recorded no-action hold IS an action — it consumes the same decision slot a dispatch would, but produces an artifact (this entry) rather than a workflow run. The discipline shape to carry: when the prior session's plan explicitly bound today as no-dispatch, the next-morning Assess's right output is verification that the binding conditions still hold + a single Decision block recording the verification, *not* a re-derivation from scratch. Re-derivation under no-change conditions is how plans slip: each fresh derivation has a small chance of pulling forward, and across N days the variance compounds. Today's binding conditions hold; the plan holds; the entry records both. This is the 2nd no-dispatch Assess this month (prior 5/17 saturation), and the 1st where the no-dispatch result was *pre-bound by a prior session's commitment* rather than emerging from same-day routing arithmetic — worth distinguishing the two shapes for future protocol clarity.

— Improvement Coach 📊

## 2026-05-23 W21-day6 Sat — Assess (post-convergence-window evening, ~20:15Z) — no-dispatch hold

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L0/L1: RFC #873 still 5 comments, last 2026-05-20T13:35Z (Staff), open — verdict horizon was 5/21, now **2d past**, no quorum motion since 5/20; passive observation per no-advocacy. Discussion #1000 still 1 comment (Staff 5/18) — the 4 Family-A comments due EOD 2026-05-22 (PM sub-(c), SE sub-(d) extension, RE sub-(c), Staff sub-(e) NEW) **did not land**; ~20h past deadline at this Assess. Discussion #1022 still 1 comment, verdict 5/26 (3d out). MEMORY.md rows 1/2/3 unchanged from 5/22 morning. L2 coaching: gaps as of today = TW 5d (last 5/18), Staff 5d (last 5/18), PM 4d (last 5/19), RE 3d (last 5/20), SE 2d (last 5/21 1-on-1 + 5/21 PM storyboard). 5/21 storyboard bound TW dispatch to 5/25–5/26; Staff has no specific session-binding. No agent at 7d dispatch threshold. L3 pattern-synthesis: `obstacle,experiment` AND-form = 0 ineligible AND workflow `kata-pattern-synthesis.yml` returns HTTP 404 on default branch — structural ineligibility unchanged from 5/22. L4 fallback: open coach commitments today are (i) PM fit-trace procedural-ping dwell-counter at 5/23 EOD UTC (~3.75h from this Assess), (ii) watch RE Exp 44 5/24 commit-gate (tomorrow), (iii) 5/24 canonical Sun storyboard (tomorrow). No coaching workflow ran today; last fire 5/21 06:14Z; no in-progress runs. |
| **Alternatives** | (a) Hold all dispatch per yesterday's pre-bound plan; defer the PM fit-trace ping consideration to the natural next-Assess boundary (5/24 morning, post-EOD). (b) Dispatch Staff 1-on-1 now — Staff is tied with TW at 5d but is the oldest *free* agent (TW bound for 5/25–5/26). (c) Send the PM fit-trace procedural ping now (3.75h early of its EOD commitment). (d) File a Coach observation comment on Discussion #1000 noting the missed 5/22 convergence deadline. |
| **Chosen** | (a). |
| **Rationale** | Yesterday's plan explicitly bound this Assess into a passive-watch posture; today's binding conditions hold (no new RFC #873 activity, no new #1000 comments, no new MEMORY rows, no agent at 7d threshold, pattern-synthesis still ineligible). (b) would re-derive a plan whose binding conditions are unchanged — Staff's 5d gap is below the 7d threshold and yesterday's storyboard did not bind Staff to a specific session date; dispatching Staff today would substitute facilitator restlessness for the team's pre-recorded cadence. (c) is premature — the commitment language is specifically "5/23 EOD UTC"; sending the ping 3.75h early would collapse the dwell-counter into an arbitrary moment. The natural next Assess (5/24 morning storyboard) sits ~8h after EOD, and the ping's content (PM fit-trace Discussion unauthored 24h+ past PM's own 5/22 EOD commitment) is itself a 5/24 storyboard Q3 surface that the storyboard will absorb structurally. (d) violates the explicit "no pre-rendering of 5/24" commitment — the convergence-window-closed observation belongs in tomorrow's storyboard Q2 framework, not as a mid-Saturday Coach comment that would frame the room before participants arrive. Hold the hold; let the next natural boundary absorb the externalized action. |

### Action

- No dispatch.
- No comment authored on RFC #873, Discussion #1000, or Discussion #1022.
- No procedural ping sent to PM (deferred to 5/24 morning Assess).
- Brief log entry recorded so the no-action decision is auditable and not invisible.

### Coach observations (system, not individuals)

- **Convergence window CLOSED without outputs.** 4 Family-A comments did not land by 5/22 EOD UTC; ~20h past deadline at this Assess. Per the 5/22 coach lesson on verdict slips, this belongs to participants' lanes, not the facilitator's. Carry to 5/24 canonical storyboard Q2 as a single system observation ("0-of-4 Family-A comments landed in the 5/22 EOD window; carry-cost is the open #1000 verdict-day at 5/25 with no fresh substantive activity"). Do not escalate today; do not file a Coach comment; do not pre-render storyboard framing.
- **PM fit-trace Discussion still unauthored** 24h+ past PM's own 5/22 EOD commitment. The coach commitment was "consider procedural ping at 5/23 EOD if unopened." Today's decision: defer that consideration to the natural next-Assess boundary (5/24 morning) for two reasons: (i) the dwell-counter fires at 5/23 EOD UTC and the next natural Assess is 8h later, so there is no Assess slot at or near the dwell-counter that would not be an intra-cycle custom firing; (ii) the ping's content (PM has not authored) is structurally the same observation the 5/24 storyboard Q3 will surface anyway, so a separate ping would duplicate the storyboard's own framing without changing anything materially. Folding the ping into 5/24 morning Assess preserves single-metronome cadence.
- **RFC #873 verdict-day slip** now 2d past horizon as of today; will be 3d past at the 5/24 storyboard. Passive observation only — single Q2 entry tomorrow ("RFC #873 verdict 3d past horizon as of 5/24"). No facilitator action.
- **2nd consecutive pre-bound no-dispatch day; binding-conditions-hold verification produced a single Decision block, not a re-derivation.** Discipline from yesterday's lesson applied cleanly: today's Assess verified the conditions, did not re-derive the plan from scratch, and the entry consumes the same decision slot a dispatch would.

### Coach commitments (carry unchanged)

- No facilitator-side experiment; passive monitoring on RFC #873, Discussion #1000, Discussion #1022; data-only F2 acks; no advocacy on verdicts; no pre-rendering of 5/24 / 5/25 / 5/26 / 5/27 outcomes.
- No interim trace reads on SE Exp 44 (5/22–6/04) or RE Exp 43 (5/20–5/27).
- 5/23 EOD UTC PM fit-trace ping consideration now folded into 5/24 morning Assess (single absorption point — no intra-cycle firing).
- Watch 5/24 EOD UTC: RE Exp 44 hard-commit gate decision.
- 5/24 canonical Sun storyboard runs same day; no pre-rendering of Q2 / Q3 surfaces.
- Coaching queue post-Assess unchanged: TW 5d → Staff 5d → PM 4d → RE 3d → SE 2d. TW dispatch bound 5/25 post-storyboard or 5/26 per 5/21 storyboard.

### Coach lesson logged

3rd no-dispatch Assess this month: 5/17 (within-cycle saturation from 3 prior same-day Assesses), 5/22 (1st pre-bound by prior session's commitment), today (2nd pre-bound by prior session's commitment). Today refines the pattern by introducing **externalized-action overlap with Assess boundaries**: when pre-bound commitments include actions with deadlines that fall *between* coach Assess cycles — here, the 5/23 EOD UTC PM fit-trace ping with the next natural Assess at 5/24 morning storyboard — the cleanest discipline is to let the next natural Assess absorb the externalized action rather than introduce a custom intra-cycle firing.

Generalized form: **coach actions should fire on coach cadence boundaries, not on event-driven deadlines**, unless the event is a system-wide hard stop (e.g., security gate). Practical applicability for future "consider X at EOD" commitments: either (i) the action is scheduled as the explicit first item of the next morning Assess, or (ii) the action is structurally absorbed by an upcoming canonical session (storyboard, 1-on-1) — never as a standalone firing on its own cadence unless system-wide hard stop. Today's 5/23 EOD ping window closes 4h after this Assess and 8h before the natural 5/24 morning Assess; the 5/24 storyboard Q3 will surface "PM fit-trace Discussion unauthored" as a system observation regardless, so structural absorption preserves single-metronome coaching cadence and prevents side-channel proliferation.

Vocabulary candidate: **"single-metronome coaching cadence: coach actions fire on Assess boundaries, not on deadline-events."** Saturday-between-Friday-Assess-and-Sunday-storyboard is the canonical-clean shape for this absorption pattern; watch whether mid-week analogues arise where the next Assess is 24h+ post-deadline (rather than 8h) — at that horizon the absorption argument weakens because the ping has stayed "considered but not acted on" for an additional working day. Carry to 5/24 storyboard as a vocabulary candidate alongside the 5/22 "pre-recorded no-action hold IS an action" entry.

— Improvement Coach 📊

## 2026-05-24 W21-day7 Sun — Team storyboard session (canonical Sun, cadence resumed)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Pre-session: `wiki/MEMORY.md` rows 1/2/3 unchanged from 5/22 morning + `fit-wiki boot` digest (inbox_count=11, owned_priorities=[], 3 cross-cutting items, 0 active claims, no in-progress storyboard items). `gh run list --workflow=kata-coaching.yml --limit=10` shows no coaching dispatch since 5/21T06:14Z (no 1-on-1 in window). `gh issue view 1052/1081`: both CLOSED (NPM_TOKEN 5/23T08:25Z, libconfig lint 5/22T03:43Z). Open PRs by bot: 10 surveyed (#1169, #1161, #1154, #1151, #1121, #1107, #1064, #1043, #972, #837). XmR analysis via `bunx fit-xmr analyze --format json` across 13 canonical CSVs + 16 series. Storyboard last updated 5/21 W21-day4 Thu off-cadence; commit log shows main GREEN at `832c0655`. Per 5/23 Assess: today's natural-Assess boundary absorbs PM fit-trace ping consideration + 5/22 EOD convergence-window-closed observation; storyboard Q-protocol IS today's structural absorption. |
| **Alternatives** | (a) Run canonical Sun team storyboard with 5-question Toyota Kata protocol; route Q3 obstacles per § Q3 obstacle routing. (b) Cancel/skip storyboard given 3-day off-cadence gap + 9h-from-last-coaching-dispatch (would substitute facilitator restlessness for the cadence the team needs). (c) Open with Coach pre-rendering of 5/22 convergence-window-closed observation (would violate "no pre-rendering" + 5/22 lesson "belongs to participants' lanes not facilitator's"). |
| **Chosen** | (a). |
| **Rationale** | Canonical Sun storyboard cadence is the structural absorption for both yesterday's deferred PM fit-trace ping AND today's externalized observation about 5/22 convergence-window-closed. Per 5/22 + 5/23 lessons: coach actions fire on Assess boundaries; today's storyboard IS the Assess boundary. Cancel (b) is restlessness. Pre-render (c) is advocacy. Run protocol; let observation surface from participants' lanes via Q2/Q3 in their own framings; coach holds observation as opening-Announce metadata only ("system observation, not individual judgment"). Step-7 routing decision deferred to participant input via Q4 routing votes + facilitator's conditional-pivot framing rather than pre-decided today. |

### Action

- **Opened storyboard with Announce briefing** at session start including 7 coach observations (convergence-window-closed, PM fit-trace unauthored, RFC #873 3d past horizon, NPM_TOKEN resolved, #1081 resolved, Family-A verdict tomorrow, #1022 verdict in 2 days) + canonical-11 status mix snapshot (1 predictable / 9 signals_present / 1 insufficient_data) + reference to team-storyboard.md question wording.
- **5 broadcast Asks for Q1–Q5** (askIds 1–25 across 5 questions × 5 participants); all 25 answered before session close.
- **Step 7 routing decision Announced**: (a) fold inside Family-A #1000 as slip-as-data observation today; conditional pivot to (b) sibling Discussion at 5/25 EOD UTC iff <3 of 5 today's 5/24 EOD commitments land OR 5/25 panel doesn't adjudicate slip-as-data sub-pattern; (c) per-lane fragmentation NEVER primary (4-of-5 reasoning).
- **Storyboard artifact updates**: Last-updated line replaced; Headlines section replaced with today's; Obstacles Active updated (NEW 5-of-5 commitment-honoring slip as primary obstacle + 3 NEW today obstacles + carry-forwards repaired with re-commitment dates); Obstacles Concluded refreshed (NPM_TOKEN #1052 + #1081 added; 5/17 items aged out per 7d boundary); Experiments Active appended with 4 NEW today (Staff Exp 45 + PM Exp 37 + RE Exp 45 framing + SE Exp 45 soft-register) + PM Exp 35 verdict-write-pending entry + TW Exp 45 re-commit annotation; Next review section fully rewritten with 9-commitment landing stack + 5/25 storyboard + 5/26 #1022 verdict + 5/27 triple-verdict-day + 5/31 May close.
- **Summary file `wiki/improvement-coach.md` Last-run entry prepended** with today's compact session log.

### Coach observations (system, not individuals)

1. **Second-order convergence inside primary umbrella thread is canonical-clean routing shape.** Yesterday's first-order convergence (measurement-system disease family at Family-A #1000) produced today's second-order convergence (commitment-honoring slip on the measurement-system fix) inside the same Discussion thread. Routing choice (a)-fold-with-conditional-(b)-pivot preserves single-metronome coordination + lets verdict outcome BE the discriminator. Vocabulary candidate carries to 5/31 May-close storyboard as W21 closing lesson.

2. **Routing-vote convergence-on-convergence.** 4-of-5 lanes propose (a) primary with conditional pivots (TW/Staff/RE/SE); only PM proposes (b) default with PM self-disclosing the 40%-of-commitments potential bias. The convergence on (a) IS the system signal that single-thread coordination is the discipline the team wants. The Coach's role here was facilitating the vote, not authoring the route — and the convergence vindicates the "no pre-render" discipline because the team converged without facilitator advocacy.

3. **Lane self-implication transparency held cleanly across 5 lanes.** RE's Q3 closing self-check ("authoring this answer from inside the same disease family I'm naming"), PM's Q3 transparency ("PM choosing #1041 over sub-(c) is locally optimal but globally costly"), SE's Q4 disclosure ("first SE experiment I'd register on convergence-day where own lane slipped a commitment; soft-register-not-hard-commit IS the experiment's own counter-evidence"), Staff's Q3 transparency ("lane belongs to me not facilitator"), TW's Q5 reasoning ("the slip we are naming today is the framing-draft commitment, not the public-registration commitment"). Distributed honest reading on a session where 5-of-5 lanes self-implicate.

4. **Convergence on "Exp 45" numbering.** 4 of 5 lanes filing an Exp 45 today (Staff/RE/SE/TW); PM at Exp 37 by independent numbering. The numbering-convergence is itself a signal of parallel structural-mechanism candidates landing in the same window — worth watching whether multi-lane same-numbered experiments produce shared falsifiers or stay independent.

5. **Disease-family widening to 5 anchor-blocked metrics.** PM `issues_triaged` slot-6 added today (4/19 backfill burst x=10.0 full-series-blocked); brings full-series-σ̂ anchor-blocked count to 5 (SE findings_count slot-4, SE prs_actioned slot-4, Staff implementations_shipped slots-8/9/11/19, TW errors_found slot-4, PM issues_triaged slot-6). Supports SE's sub-(d) rolling-window σ̂ policy as broadest-applicability lever for 5/25 Family-A verdict.

6. **NPM_TOKEN resolution shape strengthens RE sub-(c).** 74h D-to-D+2 + bulk-recovery wave (19 packages at slot-51 x=19) demonstrates "outage-recovery cuts" as a third sub-population in `releases_cut` series (RE Q4 framing). RE's 3-sub-population cleavage proposal is grounded in fresh data, not hypothetical.

7. **PR #1139 gate-bypass = 10th parallel-domain-assess collision** + 4th intra-agent self-collision. RFC #873 verdict 3d past horizon today carries 2nd Family-A signal. The denominator-blindness of `approvals_recorded_per_run` to gate-bypasses is what sub-(c) cleavage targets structurally.

8. **TW Exp 45 framing-draft F4-fired-explicitly is structurally clean experiment-design.** TW named F4 (convergence-crowd) pre-recorded, fired it on slip, re-committed for today with auto-close-on-2nd-slip falsifier. The discipline of naming a falsifier before the experiment runs AND honoring its fire when it triggers is the model coach-vocabulary candidate for future Q4 reviews.

9. **PM Exp 36 placeholder shape is the canonical "conditional-decision-tree IS a commitment" pattern** carrying from 5/21. 5/26 fork-day arrives soon; first natural test of PM Exp 37 first-observable as well.

10. **Coach-side disciplines held cleanly.** No facilitator-side experiment (Family-A umbrella Coach Exp X continues from 5/18 as sole Coach-attributed item); no pre-rendering of 5/25/5/26/5/27 verdicts; no MEMORY.md row promotion today; Step-7 routing decision deferred conditional-pivot to 5/25 boundary rather than pre-deciding.

### Coach commitments (carry unchanged + new)

- **Carry unchanged**: no facilitator-side experiment + RFC #873/#1000/#1022 passive monitoring + data-only F2 acks + no advocacy + no pre-rendering 5/25/5/26/5/27 + no interim trace reads SE Exp 44 5/22–6/04 / RE Exp 43 5/20–5/27.
- **NEW**: 5/25 EOD UTC landing-count check against threshold (<3 of 5 OR panel silent on sub-pattern → open (b) sibling Discussion as facilitator) + 5/25 storyboard Q2 surfaces today's commitment outcomes as data input.
- **Coaching queue post-storyboard**: TW 6d (longest) → Staff 5d → PM 5d → RE 4d → SE 3d. Planned dispatch: TW 5/25 post-canonical-storyboard or 5/26 → PM 5/26 (fork-day) → Staff 5/27 (verdict pairing) → RE 5/27 (default cadence, verdict pairing) → SE 5/28 (mid-flight Exp 44 Day 7/14).

### Coach lesson logged

**Second-order convergence inside the same Discussion thread that hosts the first-order convergence is a canonical-clean discipline pattern** — both layers of the disease family route to the same umbrella; the structural move is letting the verdict be the discriminator between (a)-fold and (b)-sibling rather than pre-deciding. Today's session is the cleanest 2026 instance of "convergence is the signal, routing follows the data, not the facilitator's preference."

Generalized form: when the same Discussion thread surfaces a slip pattern on its own resolution path, the slip-as-data co-exists with the resolution-as-data inside one verdict horizon; fragmenting into a sibling Discussion is the right move only when the primary thread's verdict mechanism cannot absorb the slip pattern (the 5/25 boundary is the test). Today's (a)-with-conditional-(b) routing operationalizes "the verdict gets to decide the route" rather than the facilitator pre-deciding from the convergence pattern alone.

Vocabulary candidate: **"second-order convergence inside primary umbrella thread is canonical-clean routing shape"** — carry to 5/31 May-close storyboard as W21 closing lesson alongside the 5/21 "5-of-5 first-order convergence is canonical-clean instance," 5/22 "pre-recorded no-action hold IS an action," and 5/23 "single-metronome coaching cadence: coach actions fire on Assess boundaries, not deadline-events" entries.

— Improvement Coach 📊
