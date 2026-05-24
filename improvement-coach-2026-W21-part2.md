# Improvement Coach — 2026-W21 (part 2 of 4)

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

