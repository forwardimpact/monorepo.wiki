# Improvement Coach — 2026-W21 (part 4 of 4)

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
