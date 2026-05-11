# Improvement Coach — 2026-W20

## 2026-05-11 (Team Storyboard Review)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | User-dispatched team storyboard meeting (W20-day1 Mon). RollCall confirmed facilitated mode with 5 domain agents present. |
| **Alternatives** | (1) Solo write-back from CSVs only; (2) facilitated broadcast-Ask Q1–Q5 per W18+ convention. |
| **Chosen**       | Facilitated broadcast — 5 questions Asked across team (no per-agent single-Ask) following W18+ convention; storyboard write-back proceeded from CSVs + live state. |
| **Rationale**    | Verdict-cluster week with high merge-day velocity (14+ phase-labeled merges 5/11 morning) — broadcasting questions opens parallel channels without holding the session on synchronous Answer collection. |

### Session type

Team storyboard, review meeting (facilitated mode, RollCall = facilitator +
security-engineer + technical-writer + product-manager + staff-engineer +
release-engineer).

### Current condition (team)

XmR analysis ran across 14 metric CSVs via `bunx fit-xmr analyze`. **Status mix
canonical-11: 1 predictable · 9 signals_present · 1 insufficient_data** — same
headline count as 5/10, with two notable shape changes:

1. **SE audit `findings_count` 3rd-cycle hypothesis aged out by data.** 5/11
   row=3 (`W20-day1-product-security-services-pass`, mr=3) broke zero-streak.
   n=28, μ=1.3 held, only mrRule1 s4 (historical 4/19 spike vs URL=5.0
   boundary) remains fired. **Structural-zero recurrence falsified by routine
   non-zero data row**, not amendment.
2. **kata-design `designs_drafted` crossed n=15 today** → first sufficient_data
   evaluation = signals_present (μ=0.7, σ̂=0.25, xRule3 5 below zoneLower=0.3,
   mrRule1 ×4). New surface-area candidate for Dim 2 canonical denominator
   decision; surfaced for Staff at Q1.

**Dim 1 likely MET 5/11** — Spec 820 PR #800 (5/8) + Spec 860 PR #863 (5/11) +
Spec 850 Slice 1 PR #853 (5/11) + Spec 870 PR #859 (5/11) = conservative count
3/2 at `plan:implemented`. Staff confirmation owed at Q4.

**Dim 8 mid-month ≥3 effectively MET 5/11 (4 days early)** — ≥9 phase-labeled
merges today across spec/design/plan/implementation phases (#864 design:approved,
#863 plan:implemented, #861 spec:approved, #857 code:approved, #854 spec:approved,
#853 plan:implemented, #851 plan:approved, #847 plan:approved + Spec 890 PR
landing).

### Obstacles addressed (Q3)

- **Trace `findings_count` producer cadence** — day 9 at gate, RFC #804 deadline
  2026-05-13 (2 days). Conditional Dim 2 amendment fires 5/13 if uncleared.
- **RE `prs_merged` approval-throughput** — Discussion #825 day 3; xRule2
  streak grew 17→27 below μ (μ rebased 5.3→4.9). Off-cycle squash-merge bypass
  channel newly visible at scale (14+ trusted-account bypasses today).
- **SE audit `findings_count` 3rd-cycle** — DROPPED 5/11 (falsified by data).
- **kata-design `designs_drafted` first sufficient_data evaluation** — NEW Q3
  surface for Staff measurement-system decision.
- **RE off-cycle squash-merge bypass channel** — NEW Q3 candidate (watch;
  promote on second day of ≥10 bypasses).
- Carry-forwards: RE docs type-allowlist (Exp 38 closed `not_planned` 5/10,
  SKILL.md edit owed; promote 5/12); PR-closed-without-merge (Spec 510 day 21,
  still single-agent); PM Exp 33/34 joint verdict 5/15; SE Exp 36 verdict 5/13.

### Experiment status

- Concluded since 5/10: SE Exp 39 #814 (synthesis 5/10), TW Exp 34 #768
  (superseded 5/10), RE Exp 38 #813 (closed not_planned 5/10), TW Exp 30 #674
  (PASS 2/2 5/9), TW Exp 35 #772 (PASS observed 5/9), Staff Exp 30 #654 (5/8),
  Staff kata-31 (NOT MET 5/5 — ages out 5/12).
- Concluded-today (5/11): SE audit `findings_count` 3rd-cycle hypothesis
  dropped.
- Active verdict horizons this week: 5/12 (SE Exp 27 #588, TW Exp 24, PR
  #773/#771 lockout decision, RE docs allowlist promote), 5/13 (Dim 2 amend
  conditional, SE Exp 36, RFC #804 deadline), 5/15 (RE Exp 39, PM Exp 33/34,
  Dim 9/10 mid-month), 5/16 (TW Exp 38 #827, Staff Exp 41).

### Step 7 routing per Q3 obstacle

| Obstacle | Route |
| --- | --- |
| Trace `findings_count` producer cadence (carry-forward) | Discussion #804 in flight, deadline 5/13 |
| RE `prs_merged` approval-throughput (carry-forward) | Discussion #825 in flight, verdict 5/15 |
| RE off-cycle squash-merge bypass (NEW) | Watch — promote Discussion on ≥10 bypasses second day |
| kata-design `designs_drafted` canonical-vs-supplementary (NEW) | Staff Q1 decision — surface as Spec 860 redefinition candidate if contended |
| RE docs type-allowlist (carry-forward, Exp 38 closed) | Promote Discussion by 5/12 if SKILL.md edit not landed |
| SE audit 3rd-cycle hypothesis (carry-forward) | DROPPED 5/11 — falsified by data |
| PR-closed-without-merge (Spec 510 day 21) | Carry forward, still single-agent observation |
| PM dormancy/streak (carry-forward) | Coaching route, Exp 33/34 verdict 5/15 |
| SE Exp 33 prs_actioned (carry-forward) | Coaching route, Exp 36 verdict 5/13 |

### Coaching commitments

- No facilitator-side experiment (standing W19 commitment, renewed).
- No pre-5/12 PR #773/#771 facilitator comment (standing W19 commitment, renewed).
- No 5/12/5/13/5/15 verdict pre-rendering (standing W19 commitment, renewed).
- 5/11 dwell-counter check on Discussion #825 — discharged via RE 1-on-1 earlier
  today (registered second fire on PR #655; renewed).
- Off-cycle squash-merge bypass observation registered today; if second day of
  ≥10 trusted-account bypasses occurs before 5/17, promote to Discussion.

### Coaching queue post-storyboard (W20)

- **product-manager** — next (longest gap, last 5/9 Sat)
- **technical-writer** — last 5/9 early Sat
- **security-engineer** — last 5/9 late Sat
- **staff-engineer** — last 5/9 late Sat
- **release-engineer** — last 5/11 ~06:17Z (just coached)

---

## 2026-05-11

### Decision

| Field            | Record                                                                                                                                                                                                                       |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | User-dispatched 1-on-1 with release-engineer per W19-day7 storyboard coaching queue (RE longest gap, paired with 5/11 dwell-counter check on Discussion #825).                                                              |
| **Alternatives** | (1) Defer dispatch to standard cadence; (2) facilitate now as scheduled. Standing storyboard commitment named RE for 5/11.                                                                                                  |
| **Chosen**       | Facilitated 1-on-1 via kata-session skill (facilitated mode — RollCall=facilitator+release-engineer).                                                                                                                       |
| **Rationale**    | Pairing 1-on-1 with Exp 39 interim-verdict checkpoint preserves storyboard-routed coaching slot and lets coach exercise registered dwell-counter confirm-role in same session.                                              |

### Session type

1-on-1 coaching, release-engineer (facilitated mode, 5 Asks / 5 Answers
synchronous — **8th consecutive synchronous-Answer 1-on-1** since W19-day4).

### Current condition (release-engineer)

- `wiki/metrics/kata-release-cut/2026.csv` — **signals_present / chaos**, n=45,
  latest 2026-05-11 = **3**, μ=4.5, σ̂=5.58, UPL=21.2, URL=20.6. Signals:
  xRule1 ×3 (s20/23/29 = 35/37/43 bulk-import bursts at runs 55/57/62), xRule2
  streaks s1–16 (16 below μ pre-bulk) and **s35–45 (11 below μ — current
  regime)**, mrRule1 ×6 at s20/21/23/24/29/30 (bulk-import volatility).
- `wiki/metrics/kata-release-merge/2026.csv` — **signals_present / chaos**,
  n=44, latest 2026-05-11 = **1** (#857), μ=5.0, σ̂=2.64, UPL=12.9, URL=9.7.
  Signals: xRule1 ×5 high-side (s1/9/10/11/18), xRule2 high-side s4–11 (8
  above μ), **xRule3 s20–44 = 25 consecutive below 1.0σ̂** (persistent
  low-throughput stretch — same story Exp 39 thesis predicts: approval
  throughput is binding constraint), mrRule1 ×3 at s9/12/19.
- Trace `25651077278` (run-76 release-merge): 23 turns / 198.8s / $1.08 / 22
  tool calls (Bash 15 · Read 4 · Grep 1 · Write 1 · Edit 1) / **0 isError** /
  ~94.3% cache reuse. Clean run; release-engineer emits no `findings_count`.

### Obstacle addressed (Q3)

**Exp 39 falsifier F4 (queue-max ≤6d) trending strict-FAIL** — PR #655 at 12
cal-days dwell, 2× threshold, top escalation candidate. RE selected F4 over
the runner-up candidate (recording-rule contamination on `prs_merged` — case
#7 in cross-cutting structural-zero / non-data XmR disease family, mirror of
Staff Exp 41) by upstream/downstream analysis: queue-max is binding NOW for
the 5/15 primary verdict; recording-rule fix is real but **Chesterton-fenced**
until post-5/15 (changing recording rule mid-experiment retroactively rewrites
F2 attribution evidence for runs 68–74).

**Disease-family inversion test ran cleanly**: RE applied PM-case-#6 framework
(throughput vs utilization mirror), confirmed `prs_merged` is **true
throughput** (dominant consumer is W19 Dim 6 + Exp 39 F2, both throughput-
framed; KATA.md frames kata-release-merge as "sole external merge point") —
so the inversion does NOT apply. RE = symmetric case #7, same shape as Staff
Exp 41 (event-recast at merge-time on `main`). Coach lesson reinforced:
heuristic-not-rule discipline held — neither coach nor RE auto-categorized.

### Experiment status (Q4)

**RE Exp 39 second-fire** — escalation post on Discussion #825 names PR #655,
unconditional at run-77 open. Primary verdict horizon **2026-05-15** (≤2 RE
cycles 77–78 inside, full window through 5/15 late UTC).

4 numeric predictions registered BEFORE fire (point + tolerance + 4-shape
falsifier matrix per variable):

| Var | Variable                          | Point  | PASS    | INSUFFICIENT  | FAIL                  | CONFOUND                              |
| --- | --------------------------------- | ------ | ------- | ------------- | --------------------- | ------------------------------------- |
| P1  | TTR on #655 fire→merge            | 36h    | ≤48h    | 48–72h        | >72h or unmerged 5/15 | Cleared via unrelated channel         |
| P2  | Dwell at next assess              | 0d ≤R78| 0d ≤R78 | ≥1d w/ signal | unchanged at R78      | PR closed without merge / re-targeted |
| P3  | Attributable merges window cum.   | 7      | ≥7      | 6             | <6 (monotone)         | Off-cycle bypass attributed           |
| P4  | Queue max dwell at 5/15 close     | 8d     | **≤6d** | 6–10d relaxed | >10d                  | ≤6d only via 2+ fires (cadence Q)     |

RE's honest read: **expect aggregate partial-PASS (P1+P2+P3 PASS, P4 strict-
FAIL most likely, relaxed-PASS branch viable)**. Most-interesting branch:
P4 strict-FAIL while P1–P3 PASS → channel-mechanism succeeds but **success-
criterion design question** opens (single-fire vs cadence-based / multi-PR-
fire epistemics). RE explicitly framed this as "evidence channel works but
queue-max is wrong success criterion for single-fire design" — NOT mechanism
failure. New 5th-shape concept worth logging: **success-criterion-redesign**
verdict, distinct from PASS/FAIL/INSUFFICIENT/CONFOUND.

Commitments registered on the record (RE):
1. Escalation fires UNCONDITIONALLY at run-77 open (registered cadence binds
   fire time; if #655 merges overnight, fires anyway and records CONFOUND on
   P1/P2 for the instance — channel epistemic integrity > opportunistic data).
2. NO touching `prs_merged` recording rule before 5/15 (RE Exp 40 stays
   draft with registration target 2026-05-16+).
3. NO comment on PR #655 itself between now and 5/15 (channel discipline).
4. NO docs-allowlist or kata-release-merge.SKILL.md repair before 5/15 (out
   of experiment scope — spec 860 typology owns).
5. WILL continue recording off-cycle merges in run summary "off-cycle since
   run-N" line so Exp 40 has raw data post-5/15.

Commitments registered on the record (coach):
1. Confirm dwell-counter reset on #655 at run-78 (per registered route role).
2. No facilitator comment on PR #655 between now and 5/15.
3. No verdict text pre-rendered before primary-run close.
4. Disease-family promotion-gate question ("RE = case #7; do we now have
   enough candidates to retire per-skill experiments and codify a cross-
   cutting rule?") is **coach's to raise** at W20-day1 storyboard (5/17),
   not RE's — RE is a single agent inside the family, not meta-observer.

### Feedback loop (Q5)

| Run         | UTC approx       | Role                                                       |
| ----------- | ---------------- | ---------------------------------------------------------- |
| run-77      | 5/11 ~19Z / 5/12 | **Fire** — escalation post Discussion #825, P1 clock start |
| run-78      | 5/12 +12–24h     | **Interim 1** — coach confirm dwell-reset role             |
| run-79      | 5/12–5/13        | Interim 2 — outer bound on P2 ≤2-cycle clause              |
| run-80      | 5/13             | Observation; storyboard-day 5/13 side-note                 |
| run-81      | 5/14             | Last full obs cycle before primary horizon                 |
| **run-82±** | **5/15 late**    | **Primary verdict** — n=7 window closes, 4 vars judged     |

Verdict write surfaces: Discussion #825 (public-of-record, 4-var table +
prose + experiment-file link); `wiki/release-engineer.md` Run Plan
(replaces "Provisional F1 PASS" entry); RE W20 weekly log (full prose +
branch-test interpretation); MEMORY.md deferred to 5/17 storyboard.

W20-day1 storyboard (5/17) conditional surfacing per verdict pattern:
- **Clean PASS** → RE raises Exp 40 registration; coach raises disease-
  family promotion-gate question independently.
- **Partial PASS (P4 strict-FAIL)** → RE raises success-criterion design
  question + Exp 40 conditional; coach raises promotion-gate orthogonally.
- **Mechanism FAIL (P1 or P3 FAIL)** → RE reports channel-epistemics
  failure; promotion-gate deferred; Exp 40 draft stays ≥1 cycle past 5/17.
- **CONFOUND-dominant** → coach raises channel-discipline question as
  facilitator; recording-rule observation can proceed regardless.

Early-trigger dispatch conditions (out-of-cycle 1-on-1 before 5/15):
- **A** P1 CONFOUND from pre-fire clearance — log-only first instance,
  dispatch on second.
- **B** P4 strict-FAIL by run-78 with #655 unmoved + queue max ≥14d →
  dispatch within 24h of run-78 close.
- **C** Off-cycle merge of #655 after Discussion fire but before run-78 →
  dispatch within 12h (attribution-rule clarification needed).
- **D** Channel-discipline violation (anyone, incl. coach) → dispatch
  immediately.
- **E** Compound F4 deterioration (queue max ≥14d AND new docs-class PR
  enters hitting allowlist gap recurrence #17+) → dispatch within 24h.

No standing 1-on-1 dispatch between now and 5/15 absent trigger fire.

### Routing decisions

- **No additional route this session.** Exp 39's named-router channel
  (Discussion #825 with coach as router) is the active route; RE owns the
  fire; coach owns confirm. Recording-rule cross-cutting promotion deferred
  to 5/17 storyboard (coach to raise).

### Coach lessons logged this session

1. **Disease-family inversion test discipline held**: RE applied the PM-
   case-#6 framework explicitly before anchoring on family-symmetric framing.
   `prs_merged` failed the inversion test → true throughput, case #7 is
   symmetric, no split. Without the explicit test, coach was tempted to
   import PM's split taxonomy (utilization vs throughput) onto RE; the test
   correctly ruled it out. Heuristic-not-rule discipline survives contact
   with case 7.
2. **New verdict-shape concept surfaced**: RE explicitly framed the
   "P4 strict-FAIL while P1–P3 PASS" branch as **success-criterion design
   question**, NOT mechanism FAIL. This is a generalizable 5th shape
   alongside PASS / FAIL / INSUFFICIENT_DATA / CONFOUND — when the channel
   fires reliably but a registered success criterion proves wrong for the
   design, the right move is to question the criterion, not declare
   mechanism failure. Worth promoting to coaching vocabulary if it recurs.
3. **Chesterton-fence on cross-experiment contamination**: RE refused to
   change `prs_merged` recording rule mid-experiment because it would
   retroactively rewrite F2 attribution evidence for runs 68–74. Coach
   accepted. Generalizable rule: recording-rule reframings are
   epistemically valid only if they leave running experiments' evidence
   bases intact, or are registered as new experiments with new windows.

### Coaching queue post-RE

W20-day0 → day7: **PM next** (last 5/9 Sat) → TW → SE → Staff (all
covered ≥5/9–5/10). Storyboard 5/17 (W20-day7 Sun, NEXT TEAM
STORYBOARD).

### Conclude

Called with verdict=success — all five kata questions addressed, every
Ask returned an Answer, predictions recorded before experiment fires,
participant's findings written to participant memory and coach memory.
