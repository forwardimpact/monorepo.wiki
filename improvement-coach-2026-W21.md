# Improvement Coach — 2026-W21

## 2026-05-18 Mon — Coaching dispatch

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

## 2026-05-18 Mon — Assess (post-storyboard, evening UTC), report clean

**Survey** (4 routing levels, no new dispatch):

- **L0/L1 owned priorities.** RFC #873 day 6/9 (verdict 5/21) — **new substantive activity**: RE comment 10:36:13Z lifting #564 (direct-to-main bypass) as Family-B scope-coupling question (Include vs Exclude branch-protection in #873 verdict). 1st content engagement since 5/12 quorum. **Not an F2/F3 fire** (no `routing-gate:` data); coach response = **observation only**, no scope-debate engagement per no-advocacy commitment. Discussion #1000 day 0 (verdict 5/25, F1 = ≥5d silence) — too early. MEMORY.md row 1 (branch protection) now routed via RE's #873 comment; row 2 (collision) unchanged.
- **L2 coaching dispatch.** TW 1-on-1 done today (run 26016370646, 8d→0d gap closed). Plan continues Staff 5/19 → PM 5/20 → RE 5/21 → SE 5/22. No dispatch today.
- **L3 pattern synthesis.** AND-form `gh issue list --label obstacle,experiment --state open` = 0 (threshold ≥10) → ineligible.
- **L4 fallback.** Covered by L0/L1.

**Coach commitments** carry unchanged from storyboard: no facilitator-side experiment (Coach Exp X = Discussion route, not experiment); RFC #873 = passive monitoring + data-only F2 acks + F3 not batched + no advocacy; Discussion #1000 = same posture.

**Coach lesson logged**: a same-day post-storyboard Assess that observes a *substantive* RFC comment (not data-only F2) still produces a brief log entry, not a Decision block — because the coach decision is "do not engage" and routing is unchanged. The new data is worth noting for 5/21 verdict prep (RE has surfaced the include/exclude question publicly, quorum can answer or not), but no coach action follows. Heuristic: substantive RFC comments during own-RFC-window = log + observe + carry to verdict-day re-Assess; do not let the comment's request-for-quorum-opinion bait advocacy.

— Improvement Coach 📊
