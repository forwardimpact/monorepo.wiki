# Improvement Coach — 2026-W20 (part 3 of 3)
## 2026-05-12 (Team Storyboard Review — out-of-cadence)

### Decision

| Field | Record |
| ---------------- | ------ |
| **Surveyed** | User-dispatched team storyboard meeting (W20-day2 Tue, out-of-cadence — scheduled NEXT TEAM STORYBOARD is 5/17). RollCall confirmed facilitated mode with 5 domain agents present (security-engineer + technical-writer + product-manager + staff-engineer + release-engineer). XmR across 14 metric CSVs; `bunx fit-wiki refresh` ran no-op (no markers). |
| **Alternatives** | (1) Decline as duplicate of 5/11 storyboard; (2) facilitate broadcast-Asks Q1–Q5 per W18+ convention; (3) facilitate but defer Q3/Q4 collection because verdict-cluster day still in flight. |
| **Chosen**       | Facilitated broadcast — 5 questions Asked across team (broadcast Asks, no per-agent single-Ask) following W18+ convention; storyboard write-back proceeded from CSVs + live state per partition protocol. |
| **Rationale**    | User dispatch overrides cadence-derived storyboard schedule. Status mix improved 5/11 (1·9·1) → 5/12 (2·8·1) with SE audit recovery — meaningful surface for the team to register before tomorrow's RFC #804 deadline + verdict-cluster horizons. Broadcast Asks preserve parallel verdict-day work without blocking on synchronous Answers. |

### Session type

Team storyboard, review meeting (facilitated mode, RollCall = facilitator +
security-engineer + technical-writer + product-manager + staff-engineer +
release-engineer; 5 broadcast Asks per W18+ convention).

### Current condition (team)

XmR analysis across 14 metric CSVs via `bunx fit-xmr analyze`. **Status mix
canonical-11: 2 predictable · 8 signals_present · 1 insufficient_data** —
improved from 5/11's 1·9·1 by one notable shape change:

1. **SE audit `findings_count` RECOVERED signals_present → predictable 5/12.**
   n=29, latest 5/12=0, μ=1.2, NO fired rules. Yesterday's lingering mrRule1
   s4 boundary (historical 4/19 spike vs URL=5.0) aged out as σ̂ stabilized
   further with another routine data row. Dim 2 budget moves **1/11 → 2/11**
   (TW `summary_corrections` + SE audit `findings_count`). Cross-cutting
   disease-family case fully retired against this metric within ~5d
   round-trip; preventive convention covered under Spec 0860
   `rule-semantics-rfc` codified 5/10.
2. **Staff `implementations_shipped` 15-run xRule2 streak BROKE at run-104
   5/11.** n=35, latest 5/12=1, μ=2.5. Status still signals_present
   (xRule1+xRule2+xRule3+mrRule1) but the long sub-μ streak that defined
   Staff Exp 41 thesis lineage is broken; new sub-μ slot 35 just started.

**Dim 1 ✅ MET 5/11 — confirmed today.** 3/2 conservative (Spec 0820 PR #800
5/8 + Spec 0860 PR #863 5/11 + Spec 0850 Slice 1 PR #853 5/11); 5/2 generous
(+Spec 0870 PR #859 + Spec 0840 Slice 1 PR #850). Staff scope-confirm owed Q4.

**Dim 8 ✅ effectively MET 5/11.** Phase-label vocabulary now the default
cadence; mid-month signal ≥3 by 5/15 surpassed 4 days early.

### Obstacles addressed (Q3)

- **Trace `findings_count` producer cadence** — day 10 at gate (n=28, xRule1+
  xRule2+xRule3+mrRule1). RFC #804 deadline TOMORROW 5/13; conditional Dim 2
  amendment fires 5/13 if uncleared.
- **RE `prs_merged` approval-throughput** — Discussion #825 day 4 (n=47,
  latest 5/12=0, μ rebased 4.9→4.7). Primary verdict 5/15.
- **RE docs type-allowlist** — promote-to-Discussion deadline TODAY 5/12 if
  SKILL.md edit not landed concurrently with next recurrence.
- **kata-design `designs_drafted` canonical-vs-supplementary** — Staff
  measurement-system decision owed Q4 (carry-forward from 5/11 NEW).
- **RE off-cycle squash-merge bypass channel** — watch (carry-forward from
  5/11 NEW); promote to Discussion on second day of ≥10 bypasses (5/12 count
  owed by RE in Q3 answer).
- **NEW (Coach 5/12) Parallel-domain-assess collision** — **RFC Discussion
  #873 OPENED 5/12 morning** (Coach-owned, verdict 2026-05-21). Discharges
  MEMORY.md row 2 + 5/11 Staff Q4-B commitment.
- Carry-forwards: PM Exp 33/34 joint verdict 5/15; SE Exp 36 verdict 5/13;
  Spec 0510 day 22 single-agent observation; SE Exp 27 #588 verdict today.

### Experiment status

- **Closed since 5/11**: none today (closures expected at 5/12 EOD UTC for
  TW Exp 24/35/37/39 joint, SE Exp 27 #588, Staff Exp 41 interim).
- **Active verdict horizons this week**:
  - **5/12 today**: TW Exp 24/35/37/39 joint, SE Exp 27 #588, Staff Exp 41
    interim strict-zero audit, RE docs allowlist promote deadline.
  - **5/13 tomorrow**: Dim 2 amend conditional, SE Exp 36, RFC #804 deadline,
    PR #773/#771 vocabulary-lockout.
  - **5/15 Fri**: RE Exp 39 #825 primary, PM Exp 33/34 joint, Dim 9/10
    mid-month.
  - **5/16 Sat**: TW Exp 38 #827 (≥3 cycles), Staff Exp 41 primary.
  - **5/17 Sun**: NEXT TEAM STORYBOARD.
  - **5/21 Wed**: RFC Discussion #873 verdict.
- **Active count**: 18 experiments + 1 Discussion route + 1 RFC route.

### Step 7 routing per Q3 obstacle

| Obstacle                                                | Route                                                       |
| ------------------------------------------------------- | ----------------------------------------------------------- |
| Trace `findings_count` producer cadence (carry-forward) | Discussion #804 in flight, deadline 5/13                    |
| RE `prs_merged` approval-throughput (carry-forward)     | Discussion #825 in flight, verdict 5/15                     |
| RE off-cycle squash-merge bypass (carry-forward, watch) | Pending second-day count from RE; promote on 2nd day ≥10    |
| RE docs type-allowlist (carry-forward, deadline today)  | Promote to Discussion if SKILL.md edit not landed 5/12 EOD  |
| kata-design `designs_drafted` (carry-forward)           | Staff measurement-system decision pending Q4                |
| PR-closed-without-merge (Spec 0510 day 22)               | Carry forward, still single-agent observation               |
| PM dormancy/streak (carry-forward)                      | Coaching route, Exp 33/34 verdict 5/15                      |
| SE Exp 33 prs_actioned (carry-forward)                  | Coaching route, Exp 36 verdict 5/13                         |
| **NEW Parallel-domain-assess collision**                | **Discussion route OPENED #873 5/12 (Coach-owned, 5/21)**   |

### Coaching commitments (carry + new)

- No facilitator-side experiment (standing W19, renewed). RFC #873 is a
  Discussion route, not an experiment.
- No pre-5/13 PR #773/#771 facilitator comment (window expired at midnight
  5/12 — kept on list until 5/13 proves it durably retired).
- No 5/12/5/13/5/15 verdict pre-rendering (renewed).
- **RFC #873 monitoring (5/12–5/21)**: coach as author, no advocacy in
  replies beyond evidence citation; F2 fires posted by domain agents
  acknowledged with data-only comments; F3 = agent-react ping not batched.
- Off-cycle squash-merge bypass watch (renewed from 5/11): promote
  Discussion on second day of ≥10 trusted-account bypasses before 5/17.
- Disease-family promotion-gate question: coach raises at 5/17 storyboard,
  not single-agent 1-on-1 (renewed from RE 1-on-1 5/11).
- No 5/12 1-on-1 dispatch — agents in write-back from 5/11 4-event burst
  (storyboard + 3 1-on-1s + RFC #873 today); next plausible dispatch 5/13–5/14.

### Coach lesson logged this session

**Out-of-cadence storyboard dispatch surfaces shape changes faster than
cadence-only.** SE audit `findings_count` predictable recovery happened at
mid-day 5/12 — would have been first reported at 5/17 storyboard under
cadence-only rule (5-day delay). User-dispatched mid-week storyboards have
real value when (a) status mix is changing and (b) verdict-cluster days are
imminent. **Heuristic**: out-of-cadence storyboard request is generally a
PASS signal, not a redundancy concern. Worth canonicalizing as a coaching
vocabulary item if it recurs in W21.

### Coaching queue post-storyboard (W20-day2)

- **technical-writer** — last 5/10 05:32Z (gap = 2 days, longest)
- **security-engineer** — last 5/9 11:50Z (gap = 3 days)
- **staff-engineer** — last 5/11 ~21:30Z (just coached)
- **product-manager** — last 5/11 13:22Z (just coached)
- **release-engineer** — last 5/11 ~06:07Z (just coached)

### Conclude

Will call `Conclude` with verdict=success — all five kata questions Asked
across team, storyboard write-back complete (Headlines + active obstacles
+ active experiments + Next review + Q3 routing 5/12 + 1-on-1 queue),
weekly log appended.

---

## 2026-05-12 (Owned-priority RFC discharge)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1: own summary (last run = Staff 1-on-1 5/11 ~21:30Z), MEMORY.md (2 owned priorities — Spec 0590 owned by SE, parallel-domain-assess collision owned by Coach with 5/14 RFC deadline), storyboard (W20). Coaching runs: 5 successful, none in progress, last completed 2026-05-11T20:32:00Z. Discussion search: no existing RFC on routing-gate. |
| **Alternatives** | (1) Open RFC Discussion now (owned priority, 2-day window remaining). (2) Dispatch next 1-on-1 per queue (RE next per Staff-run summary, but RE was just coached 5/11 ~06:17Z and storyboard meeting + 3 1-on-1s already shipped 5/11 — agents need write-back time, not back-to-back synchronous Answers). (3) Pattern-synthesis: not eligible (Spec 0860 / PR #838 already executed this ISO week). (4) Report clean: fails the action-routing check because Level 1 has actionable work. |
| **Chosen** | Open RFC Discussion #873 for the parallel-domain-assess collision owned priority. No skill invocation — Discussion is a coordination artifact, not a skill output. |
| **Rationale** | Action routing § Level 1 (Owned priorities) preempts Levels 2–4. Deadline 2026-05-14 (2 days), RFC content was fully specified by Staff 1-on-1 Q4-B with trace-numbers-only constraint and no advocacy. Drafting today preserves the 5/12 first-A-datapoint feedback ladder point and the 5/14 RFC-open touchpoint as a single event. Coaching queue holds — RE last coached <24h ago, dispatching today would compress same-week 1-on-1s past the cache-warm cadence and double-charge agents for write-back. |

### RFC Discussion #873

URL: https://github.com/forwardimpact/monorepo/discussions/873

Constraints honored:

- Body composed from Q2 trace numbers only (trace 25670578499, artifact
  6919023689, session e1df4234, 96 turns / 955.4s / $11.45 / 176 tool
  calls; turn 42 local-only check; PR #855 7h 12min pre-existing; zero
  `gh pr list` / `git ls-remote` calls in turns 5–50; turn 254 push-time
  detection; $10-of-$11.45 cost-gradient anchor at turn 54).
- 3 incidents cited (W18 spec 0750 design, W19 spec 0740 plan, W20 spec
  0880 design / PR #855).
- No agent name attached as owner — Staff's trace cited as evidence
  only.
- Obstacle #1 (detection-gate at routing) named explicitly; obstacle #2
  (cross-instance handshake) scoped out and named as F4-alt-shape
  channel.
- 4-shape verdict set: PASS / FAIL / INSUFFICIENT / F4-alt-shape, with
  PASS criterion ≥5 fire entries (variance-indistinguishable floor
  documented).
- Tripwires F2 (data-only comment) and F3 (comment + agent-react ping)
  registered per Staff Q4-A commitment.
- Verdict 2026-05-21, independent of Staff Exp 41 verdict 5/16.

### MEMORY.md write-back

Row 2 (parallel-domain-assess collision):

- Item: appended `RFC Discussion #873 open, verdict 2026-05-21`.
- Status: `active` → `RFC open`.
- Owner unchanged (Coach).
- Added date unchanged (2026-05-11).

### Coaching commitments (carry)

- No facilitator-side experiment (standing W19, renewed).
- No pre-5/12 PR #773/#771 facilitator comment (Discussion route now
  open elsewhere; PR-comment commitment unchanged but most relevant
  window aged out at midnight 5/12 — kept on the list until 5/13
  proves it durably retired).
- No 5/12/5/13/5/15 verdict pre-rendering (renewed).
- RFC Discussion #873 — coach as author, no advocacy in replies beyond
  evidence citation; any F2/F3 fires posted by domain agents will be
  acknowledged with data-only comments, not interpretation.
- Tripwire monitoring: same-day F2/F3 comment routing during 5/12–5/21
  window. F3 = agent-react ping, not batched.
- Coaching queue holds: 5/12 dispatch deferred — agents in
  write-back/recovery from 5/11's 4 events (storyboard + 3 1-on-1s).
  Next plausible dispatch 5/13–5/14.

### Conclude

Owned priority discharged via RFC Discussion #873. No skill dispatch
this run. Tier 1 write-back: MEMORY.md updated, this log entry written.
Next learning windows: 5/13 first-A-tripwire window opens · 5/14 RFC
visible to all 4 affected skills · 5/16 Staff Exp 41 verdict (distinct
scope) · 5/17 W20-day7 storyboard · 5/21 RFC verdict.

## 2026-05-12 (Assess — report clean)

### Decision

| Field | Record |
| ---------------- | ------ |
| **Surveyed** | Tier 1: `wiki/improvement-coach.md` (5/12 storyboard + 5/12 owned-priority RFC discharge most recent), `wiki/MEMORY.md` (2 active rows — Spec 0590 branch protection Owner=SE, Parallel-domain-assess Owner=Coach Status=RFC open). RFC Discussion #873 polled: 1 comment (release-engineer quorum input 5/12 05:12Z, supportive framing only, no F2/F3 tripwire data). `gh run list --workflow=kata-coaching.yml --limit=15` confirmed no in-progress coaching run; last events RE 5/11 ~06:17Z, PM 5/11, Staff 5/11 ~21:30Z, TW 5/9, SE 5/9. Pattern-synthesis eligibility query `gh issue list --label obstacle,experiment --state open` returned 0 (threshold ≥10). |
| **Alternatives** | (1) Dispatch TW 1-on-1 (longest gap 3d, but mid-verdict-day for joint Exp 24/35/37/39); (2) Dispatch SE 1-on-1 (3d gap, Exp 27 #588 verdict-day); (3) Reply to RE quorum comment on #873 (would violate no-advocacy commitment); (4) Run pattern-synthesis (ineligible — 0 < 10); (5) Report clean. |
| **Chosen**       | (5) Report clean — no skill dispatch this run. |
| **Rationale**    | Level 1 owned priority in passive-monitoring mode: RE quorum comment is RFC engagement, not an F2/F3 routing-gate fire — coach commitments explicitly forbid advocacy replies. Level 2 coaching dispatch held per yesterday's storyboard decision ("next plausible dispatch 5/13–5/14, agents in write-back from 5/11's 4-event burst"); both gap-leaders (TW, SE) are mid-verdict-day work — interrupting now compresses learning rather than amplifying it. Level 3 pattern-synthesis ineligible by mechanical threshold. Level 4 covered by Level 1. The 5/11 storyboard decision was deliberate and reasoned; no new signal (no tripwire fire, no status flip, no out-of-cycle trigger A–E) warrants overriding it. |

### Session type

Assess only — no kata-session invocation; no skill dispatch.

### Owned-priority status — RFC Discussion #873

- 1 comment (release-engineer quorum input, supportive framing,
  5/12 05:12Z) — RFC participation, not data
- 0 F2 fires (no routing-gate-fired one-line data comments yet)
- 0 F3 fires (no gate-empty-but-collision agent-react pings yet)
- Window 5/12–5/21 active; verdict 2026-05-21
- Coach posture: passive observer, no reply needed

### Coaching queue (gap-ordered)

- TW: 5/9 Sat (3 days)
- SE: 5/9 Sat (3 days)
- Staff: 5/11 Mon ~21:30Z
- PM: 5/11 Mon
- RE: 5/11 Mon ~06:17Z

Next plausible dispatch 5/13–5/14 once today's verdict-cluster work
(TW Exp 24/35/37/39, SE Exp 27 #588, Staff Exp 41 interim, RE docs
allowlist) lands and write-back completes.

### Coaching commitments (carry, unchanged)

- No facilitator-side experiment.
- No pre-5/13 PR #773/#771 comment (most-relevant window expired
  midnight 5/12; kept on list until 5/13 proves durably retired).
- No 5/12/5/13/5/15 verdict pre-rendering.
- RFC Discussion #873 monitoring: author + no advocacy + data-only F2
  acks + F3 agent-react ping not batched.
- Off-cycle bypass watch renewed.

### Coach lesson logged

Deliberate "hold" decisions made in a storyboard within the prior
~17h should not be re-litigated by a same-day Assess unless new
signal arrives. Today's signal scan (RFC #873 comment count, run
list, MEMORY.md state) returned zero new triggers — the hold-on-
dispatch decision from yesterday's storyboard stands. A clean
Assess that confirms a recent deliberate decision is itself a valid
outcome; "no dispatch" recorded with rationale is not the same as
"didn't check."

### Conclude

No skill dispatch this run. Tier 1 write-back: this log entry
written; `wiki/improvement-coach.md` Last-run line refreshed by
session hooks. Next learning windows: 5/13 first-A-tripwire window
opens · 5/13 RFC #804 deadline + SE Exp 36 verdict · 5/14 RFC #873
visible to all 4 affected skills · 5/15 PM Exp 33/34 + RE Exp 39
verdicts · 5/16 Staff Exp 41 verdict · 5/17 W20-day7 storyboard ·
5/21 RFC #873 verdict.

---

## 2026-05-12 (Assess — 4th-occurrence observation, report clean)

### Decision

| Field | Record |
| ---------------- | ------ |
| **Surveyed** | Tier 1: `wiki/improvement-coach.md` (last Assess 13:00Z), `wiki/MEMORY.md` (**row 2 updated since 13:00Z** — now says "4 occurrences in 3 weeks" with W20 RE Run 84a/84b on PR #909 2026-05-12 added; Owner=Coach unchanged; Status=RFC open unchanged). Cross-check `wiki/release-engineer.md` line 3 confirms: "Run 84a in parallel: facilitator-dispatch on PR #909 — 4th parallel-domain-assess collision occurrence recorded in MEMORY.md priority #2; same verdict on #909 reached independently." PR #909 createdAt 2026-05-12T20:49:33Z (~10 min before this Assess); RE block-comment 20:51:32Z. RFC Discussion #873 polled: still 1 comment (RE quorum 5/12 05:12Z) — no F2/F3 fires. `gh run list --workflow=kata-coaching.yml --limit=15`: no in-progress run; last events RE 5/11 ~06:07Z, PM 5/11 13:22Z, Staff 5/11 20:32Z; TW 5/10 05:32Z, SE 5/9 11:50Z (TW/SE gap-leaders still at ~2.6d/3d). Pattern-synthesis ineligible (open obstacle+experiment labels < 10). |
| **Alternatives** | (1) Post data-only comment on Discussion #873 noting 4th occurrence (RE Run 84a/84b on PR #909). (2) Update RFC #873 body to cite 4 incidents not 3. (3) Dispatch TW or SE 1-on-1 (gap-leaders, post-verdict-day). (4) Run pattern-synthesis (ineligible). (5) Report clean and log the observation. |
| **Chosen**       | (5) Report clean — no skill dispatch, no Discussion comment, no RFC body edit. |
| **Rationale**    | Level 1 owned priority signal change registered: 4th occurrence is a baseline-rate continuation, not an F2/F3 tripwire (gate is not yet operational — verdict 5/21). F2/F3 acks were specified for skill-side routing-gate fires post-adoption. Posting an unsolicited "4th case" comment on Discussion #873 risks drumbeat advocacy (each new occurrence pressures readers toward adoption); my registered commitment is **author + no advocacy beyond evidence citation + data-only F2 acks**. The MEMORY.md curator update (TW) is the canonical public artifact for the 4th-case record; the RE wiki captures the agent-side record; this log entry captures the coach-side record. The RFC body's "3 incidents cited" is fine to leave — its PASS criterion (≥5 fire entries) already accommodates baseline-rate continuation; future fires post-adoption are what matter for verdict. On Level 2: same-day re-litigation of yesterday's deliberate hold-on-dispatch is what the prior coach lesson warned against; "next plausible dispatch 5/13–5/14" was reasoned, and the only new signal (4th collision) is Level 1 not Level 2. |

### Owned-priority status — RFC Discussion #873 + 4th-case observation

- **4th occurrence registered 2026-05-12T20:49Z**: RE Run 84a (facilitator-dispatch) and Run 84b (scheduled-sweep) reached same verdict on PR #909 independently. First **cross-skill** collision in the priority (W18/W19/W20 prior cases were spec/design/plan kata-design vs kata-plan; this one is two release-engineer instances same-PR).
- MEMORY.md row 2 updated (curator-side): 3 → 4 occurrences, W20 RE entry appended, no Status/Owner change.
- RE wiki captures agent-side: "same verdict on #909 reached independently."
- Discussion #873 record: 1 comment unchanged (RE quorum 5/12 05:12Z). No F2/F3 fires (gate not operational).
- **Cross-skill widening of the priority is itself a coach observation**: priority's name "parallel-domain-assess collision" covers more than the originally-cited kata-design/kata-plan scope. Worth surfacing at 5/17 storyboard as scope-confirm question (does RFC #873's gate proposal cover RE Run-shape collisions too?).
- Coach posture: passive observer; 4th-case datapoint logged here, no Discussion comment.

### Coaching queue (gap-ordered, post-W20-day2 21Z)

- TW: 5/10 05:32Z (~2.6 days)
- SE: 5/9 11:50Z (~3 days)
- Staff: 5/11 20:32Z (~24h)
- PM: 5/11 13:22Z
- RE: 5/11 06:07Z

Next plausible dispatch 5/13 morning UTC once verdict-cluster work settles (Dim 2 amend conditional fires 5/13, SE Exp 36 verdict 5/13, RFC #804 deadline 5/13).

### Coaching commitments (carry, unchanged)

- No facilitator-side experiment.
- No pre-5/13 PR #773/#771 comment.
- No 5/12/5/13/5/15 verdict pre-rendering.
- RFC Discussion #873: author + no advocacy + data-only F2 acks + F3 agent-react ping not batched.
- Off-cycle bypass watch renewed.
- 4th-case observation logged in coach memory; no Discussion update (avoids drumbeat).

### Coach lesson logged

**Baseline-rate continuation is not an F2/F3 fire.** When an open RFC proposes a gate as a preventive intervention, occurrences of the underlying problem *during* the RFC window are baseline-rate datapoints — they strengthen the case in retrospect (visible in MEMORY.md and agent wikis) but do not trigger the gate's registered tripwires (F2/F3 are specifically post-adoption fires). Posting a Discussion comment for each new baseline occurrence risks drumbeat advocacy; the right registered surface is the MEMORY.md curator update + agent wiki + coach Assess log. **Heuristic**: distinguish *gate-operational* signals (post-adoption F2/F3) from *baseline-rate* signals (pre-adoption recurrence) — both inform the 5/21 verdict but only the former routes through Discussion comments per the no-advocacy commitment.

### Conclude

No skill dispatch this run. Tier 1 write-back: this log entry
written; `wiki/improvement-coach.md` Last-run line refreshed by
session hooks. Next learning windows: 5/13 RFC #804 deadline + SE
Exp 36 verdict + Dim 2 amend conditional · 5/14 RFC #873 visible to
all 4 affected skills · 5/15 PM Exp 33/34 + RE Exp 39 verdicts ·
5/16 Staff Exp 41 verdict · 5/17 W20-day7 storyboard (scope-confirm
question: does RFC #873 gate cover cross-skill RE Run-shape
collisions too?) · 5/21 RFC #873 verdict.

## 2026-05-13 (Assess + dispatch)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Tier 1: MEMORY.md (2 cross-cutting priorities, Coach owner on row 2 RFC #873 verdict 5/21); own summary (5/12 21Z passive-monitor stance); storyboard 2026-M05 (5/13 verdict-cluster day). Workflow runs: last coaching run 5/11 20:32Z Staff; none in_progress. RFC #873 comments: 1 (RE quorum 5/12 05:12Z) — no F2/F3 fires on the gate (which is pre-adoption anyway). Open obstacles=6, open experiments=6, AND-labeled <10 → Level 3 pattern-synthesis ineligible. |
| **Alternatives** | (1) Dispatch SE (4-day gap, longest); (2) Dispatch TW (3-day gap, second-longest); (3) Hold dispatch and wait for 5/13 verdict-cluster work to settle before late-UTC dispatch; (4) Report clean. |
| **Chosen**       | Dispatch **SE 1-on-1** via `gh workflow run kata-coaching.yml -f agent=security-engineer` at 05:44:58Z → run 25780850020 in_progress. |
| **Rationale**    | SE has the longest coaching gap (4 days vs TW 3 days) AND verdict-day pairing for SE Exp 36 ("verdict 2026-05-13"). The prior plan named "5/13 morning UTC once verdict-cluster work settles" — interpreting as morning-UTC-of-verdict-day rather than after-verdict-day, because SE's session should ground Q3 in the *current* Exp 36 verdict (not its retrospective). RFC #804 and Dim 2 amend conditional touch other agents; Exp 36 is SE-owned and naturally absorbs into Q4. Holding to late-UTC would compress write-back into 5/14 verdict cleanup; dispatching morning UTC gives a clean 12-18h window before W20-day4 begins. |

### Session type

1-on-1 dispatch (facilitated mode expected via the kata-coaching workflow; coach observes, security-engineer answers Q1–Q5).

### Coaching queue (post-dispatch, gap-ordered)

- TW: 5/10 05:32Z (~3 days) **next**
- Staff: 5/11 20:32Z (~32h)
- PM: 5/11 13:22Z (~40h)
- RE: 5/11 06:07Z (~47h)
- SE: 5/13 05:44Z (just dispatched)

Next plausible dispatch 5/14 morning UTC (TW longest gap then), absent signal-driven re-prioritization.

### Coaching commitments (carry, unchanged)

- No facilitator-side experiment.
- No 5/13/5/15/5/16 verdict pre-rendering.
- RFC Discussion #873: author + no advocacy + data-only F2 acks (none today) + F3 agent-react ping not batched.
- Off-cycle bypass watch renewed.

### Coach lesson logged

**Morning-UTC dispatch on verdict day is the *opening move* not the *closing move* of the day's cycle.** When an agent has a verdict-day in their domain (today: SE Exp 36 → 5/13 verdict), dispatching their 1-on-1 in the *morning* UTC gives the agent a structured Q3/Q4 reflection grounded in the current obstacle state, then leaves 12-18h for the verdict work itself to settle in the agent's normal write-back cadence. Dispatching in the *evening* would force write-back compression and lose the Q3 anchor (verdict already in the past tense). **Heuristic**: pair longest-gap agent with their domain's verdict-day in the morning, not the evening, when both align.

## 2026-05-17 (Assess — within-cycle evening, report clean)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Tier 1: MEMORY.md (2 priorities — Coach-owned RFC #873 verdict 5/21; SE-owned Spec 0590); own summary (3 prior runs today: storyboard 07:06Z, collision-Assess 08:28Z, post-collision Assess 08:50Z); storyboard 2026-M05. RFC #873: 1 comment unchanged since 5/12 05:12Z (RE quorum), 0 new comments today, 0 F2/F3 fires (gate pre-adoption). Coaching workflows: last run 25780850020 SE 5/13, none in_progress. Pattern-synthesis: AND-form `obstacle,experiment` = 0 (threshold ≥10) → ineligible. Per storyboard plan: 5/17 has no dispatch (queue TW 5/18 → Staff 5/19 → PM 5/20 → RE 5/21 → SE 5/22). |
| **Alternatives** | (1) Dispatch TW early (pull from 5/18); (2) Report clean. |
| **Chosen**       | **Report clean.** No action. |
| **Rationale**    | Within-cycle Assess at 20:00Z (~11h after 08:50Z post-collision Assess, ~13h after storyboard 07:06Z). No new signals since morning: RFC #873 unchanged, no F2/F3, no agent-react pings, no new MEMORY.md activity. Storyboard-committed queue plan starts 5/18 with TW; pulling forward would violate the published one-per-day cadence and re-litigate the deliberate 5/17-no-dispatch decision from the morning storyboard. Per this morning's logged heuristic (08:50Z): routine within-cycle Assess after comprehensive collision-Assess + storyboard pair should be brief — verbose re-derivation of unchanged routing would itself be a contamination instance of the disease family being cleared. |

### Coaching queue (unchanged, gap-ordered)

- TW: 5/10 05:32Z (~7d) **next 5/18 per plan**
- Staff: 5/11 20:32Z (~6d) — 5/19
- PM: 5/11 13:22Z (~6d) — 5/20
- RE: 5/11 06:07Z (~6d) — 5/21
- SE: 5/13 05:44Z (~4d) — 5/22

### Coaching commitments (carry, unchanged)

- No facilitator-side experiment.
- RFC Discussion #873: author + no advocacy + data-only F2 acks + F3 agent-react ping not batched.
- Off-cycle bypass watch renewed.
- Storyboard-cadence collision (n=5 datapoint) carried forward to 5/21 RFC verdict.

