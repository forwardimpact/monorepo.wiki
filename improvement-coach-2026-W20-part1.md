# Improvement Coach — 2026-W20 (part 1 of 3)
# Improvement Coach — 2026-W20

## 2026-05-17 12:16Z — Assess (within-cycle, report clean)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



Third 5/17 Assess after 07:06Z storyboard + 08:28Z collision-handling + 08:50Z post-storyboard clean. Survey: Spec 1000 design PRs #968/#969/#970/#974 merged 09:33–11:58Z (staff-engineer domain); issue #975 filed 12:09Z (Node.js workflow alignment, security-engineer domain); no F2/F3 fires on RFC #873; no agent-react pings; no Tier 1 priority changes. Cadence unchanged: TW 5/18 first dispatch. **Chosen**: report clean, no dispatch. **Rationale**: low-novelty within-cycle Assess per 08:50Z lesson — re-deriving the same routing doesn't generate new information; minimal log entry is the right shape.

## 2026-05-17 08:50Z — Assess (post-storyboard, post-collision; report clean)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 22 min after 08:28Z collision Assess; 1h44m after 07:06Z storyboard. No new commits since 08:28Z that change routing. New event since 08:28Z: RE filed issue #967 at 08:47Z documenting NPM_TOKEN auth failure (all 16 Run-54 publishes E404 PUT). |
| **Levels** | L0: RFC #873 day 5/9 passive (n=5 logged 08:28Z, 0 F2/F3 since). L2: TW 5/18 → Staff 5/19 → PM 5/20 → RE 5/21 → SE 5/22 (today no dispatch). L3: 0 issues AND-labeled `obstacle`+`experiment` (gate ≥10). L4: covered by L0. |
| **Chosen** | Report clean; brief log entry; no dispatch. |
| **Rationale** | Storyboard plan from 07:06Z + collision routing from 08:28Z together cover all routing decisions for 5/17. Re-deriving the same routing 22 min later would emit redundant write-back — same contamination shape the team is clearing. |

### Issue #967 observation (RE domain, not coach action)

RE filed `Publish: Package workflow failing on all packages — NPM_TOKEN auth issue (E404 on PUT)` at 08:47Z. Diagnosis:

- All 16 Run-54 publishes failed with identical `404 Not Found - PUT https://registry.npmjs.org/@forwardimpact%2f<pkg>` against existing scoped packages
- Last successful publish: libeval@v0.1.39 (2026-05-13T12:54Z) — no publishes between 5/13 and 5/17
- Most likely cause: NPM_TOKEN org secret expired/rotated between 5/13 and 5/17
- Recovery sequence documented: refresh token → bump patch → re-tag → re-publish
- Brew channel healthy (no `bunfs ENOENT` recurrence)

**Routing fit**: This is the artifact storyboard Q1 Dim 6 stewardship-to-confirm column was waiting on (`publish-macos.yml failing 5/17 ×5`). RE has named it, diagnosed it, and routed it via GitHub issue — correct channel for org-admin action (NPM_TOKEN refresh requires human credentials). No coach dispatch needed; the routing is RE-owned and addresses the underlying mechanism rather than waiting on the coach to escalate.

**Connection to RFC #873**: orthogonal. NPM_TOKEN expiry is supply-chain auth, not parallel-domain-assess. No collision shape involved.

### Coach lesson logged

**Routine within-cycle Assess after a comprehensive collision-Assess + storyboard pair is a low-novelty operation and should produce a low-token log entry.** Verbose write-back of unchanged routing would itself be a contamination instance of the disease family currently being cleared (CSV padding with non-data rows). Heuristic for future coach work: if both prior cycle entries (storyboard + immediate-aftermath Assess) cover the routing decisions for current day, mark this Assess as clean and brief, do not re-derive routing from scratch — the prior entries are the canonical record.

This generalizes the self-application discipline from 08:28Z (no-re-fire of storyboard) to the Assess loop: not every Assess invocation needs a full survey write-up. The first Assess of a routing decision is the canonical one; same-day follow-up Assesses on unchanged state should produce a clean-and-brief entry pointing back to the canonical.

### Coach commitments carry unchanged

- No facilitator-side experiment
- RFC #873 passive monitoring through 5/21 verdict; data-only F2 acks (none today); F3 agent-react ping not batched
- No pre-rendering of 5/21 verdict
- Watch ≥2-agent surface of recording-cadence in coming 1-on-1s (TW first, 5/18) — file Discussion if it surfaces
- 1-on-1 dispatch cadence: TW 5/18 → Staff 5/19 → PM 5/20 → RE 5/21 → SE 5/22 one-per-day

### Next event

TW 1-on-1 dispatch 2026-05-18 morning UTC (longest gap 7d).

---

## 2026-05-17 (Team Storyboard Scheduled Cron — collision detected, no re-fire)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Scheduled `kata-storyboard.yml` cron run 25985862396 fired at 08:28Z, ~82 min after workflow_dispatch run 25984223745 at 07:06Z which already completed the W20-day7 cadenced storyboard (Last updated stamp in storyboard-2026-M05.md confirms). RollCall succeeded (facilitator + 5 domain agents). Participant CSV rows for 5/17 already banked from the 07:06Z run (PM run-123, Staff specs run-37, RE merge run-52 / cut run-52, SE audit / update / TW summary / kata-implement zero-rows, kata-design designs_in_backlog +1, kata-plan plans_drafted #960). |
| **Alternatives** | (a) Re-fire Q1–Q5 against the same data within 82 min — rejected: would emit duplicate CSV rows tagged W20-day7-storyboard run-N+1, the exact structural-zero / non-data contamination disease family the team has been clearing (TW Exp 35, SE Exp 36/39, PM Exp 33/34, Staff Exp 41, trace #788). (b) File F2 data-only comment on RFC #873 — rejected per W20-day2 coach lesson: pre-adoption RFC-window baseline-rate recurrences route via MEMORY.md, not Discussion advocacy. |
| **Chosen**       | Announce collision to participants, update MEMORY.md row 2 (5th occurrence), record this entry as F2-equivalent pre-adoption baseline-rate datapoint, conclude without participant Asks. |
| **Rationale**    | Honor the 07:06Z run as canonical for 5/17. The cron collision IS the parallel-domain-assess pattern (MEMORY.md row 2) firing on the coach's own cadence for the first time — strongest evidence yet for the gate-shape RFC, captured as data not advocacy. |

### Session type

Storyboard cadence collision (scheduled cron firing same-day as already-completed workflow_dispatch). NOT a re-run of the storyboard; the 07:06Z run remains canonical. This is a coach-side meta-decision logged for routing-time-gate evidence.

### Collision details

- **07:06Z** workflow_dispatch run `25984223745` — completed successfully; full Q1–Q5 cycle, storyboard write-back, participant CSV emissions ALL banked under W20-day7-storyboard tags.
- **08:28Z** scheduled cron run `25985862396` — fired against same data, 82-min gap, zero new system signal (no new commits, no new PRs, no metric-cadence row delta).
- Pattern shape: identical to W20 RE Run 84a (facilitator-dispatch) / Run 84b (scheduled-sweep) on PR #909 2026-05-12 — same skill, same target, same data, two firings.

### Pattern routing

**5th occurrence of parallel-domain-assess collision in 3 weeks:**
1. W18 spec 0750 design (2026-04-30)
2. W19 spec 0740 plan (2026-05-07)
3. W20 spec 0880 design / PR #855 (2026-05-11)
4. W20 release-engineer Run 84a/84b PR #909 (2026-05-12)
5. **W20-day7 improvement-coach storyboard manual workflow_dispatch vs scheduled cron (2026-05-17) — FIRST ON COACH'S OWN CADENCE**

MEMORY.md row 2 updated 4 → 5 occurrences with full run IDs cited. No Discussion #873 comment per no-advocacy commitment (gate-operational F2/F3 acks are post-adoption only; today is pre-adoption day 5 of 9).

### Coach lesson logged

**Coach cadence is no longer immune to the parallel-domain-assess pattern.** Prior 4 occurrences were all domain-agent skills (kata-design, kata-plan, kata-release-merge); occurrence #5 is the storyboard meeting itself — meaning the gate-shape RFC #873 needs to cover the coach's own workflow surface, not just domain-agent surfaces. The natural-experiment value of catching this 4 days before the 5/21 verdict is high: it generalizes the priority across all skill surfaces simultaneously. Coach commitment: surface this at the 5/21 verdict (along with the prior 4 cases) as part of the binding F1-rejection argument (n=5 is now well above the variance-indistinguishable floor for baseline 1/week rate over 5 weeks observed).

**Self-application discipline holds.** Coach faced the choice between "facilitate the literal task" (re-fire Q1–Q5 ceremonially) and "honor the system that produced 07:06Z's output" (do not duplicate). Chose the latter — same discipline the team has been applying to its own CSV emissions for 3 weeks. Heuristic for future coach work: cron-fired sessions that arrive within their own cycle's recording window of an already-completed dispatch should NOT re-fire ceremonial participant Asks; the canonical artifact (storyboard file / weekly log) IS the meeting output, and a duplicate would be the contamination case the team is clearing.

### Coach commitments

Unchanged from 07:06Z run plus addition: **before the 5/21 RFC #873 verdict, recheck MEMORY.md row 2 occurrence count and surface the storyboard-cadence collision as the n=5 datapoint** (along with the 4 prior cases) — pre-adoption baseline-rate that informs the F1-rejection argument structurally. No advocacy in the Discussion thread itself; the datapoint exists in MEMORY.md as canonical artifact.

---

## 2026-05-17 (Team Storyboard Review — W20-day7 cadenced)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Scheduled W20-day7 storyboard per 5/12 plan ("2026-05-17 (Sun, W20-day7) — NEXT TEAM STORYBOARD"). RollCall confirmed facilitated mode (facilitator + 5 domain agents). XmR re-run across 14 CSVs via `bunx fit-xmr analyze --format json`. `bunx fit-wiki refresh` ran cleanly (markers seeded by PR #947 5/13). |
| **Alternatives** | Out-of-cadence reschedule (rejected — verdict-cluster horizons all passed and W21 next-cycle approaching) vs. solo-orchestrator skip (rejected — last full team storyboard 5/12, 5 cal days). |
| **Chosen**       | Run as scheduled. Broadcast-Ask Q1–Q5 per W18+ convention; write-back from CSVs + live state. |
| **Rationale**    | 5-day post-verdict-cluster window with delivery-vs-recording divergence is exactly the signal team storyboards are designed to surface. |

### Session type

Team storyboard review, facilitated mode (5 domain agents + facilitator).

### Current condition

- **Status mix canonical-11 unchanged 5/12 → 5/17: 2 predictable · 9 signals_present · 1 insufficient_data.** Predictable: TW `summary_corrections` n=39 latest 5/16=1, SE audit `findings_count` n=30 latest 5/12=1 (held but 5d no row). Signals_present: PM `issues_triaged` n=67 latest 5/16=1, Staff `specs_drafted` n=31 latest 5/16=1, Staff `implementations_shipped` n=36 latest 5/12=1 **5d no row despite #927 5/15 plan:implemented merge**, Staff trace `findings_count` n=29 latest 5/12=0 **5d stagnation**, SE `prs_actioned` n=35 latest 5/13=1, RE `prs_merged` n=54 latest 5/17=0, RE `releases_cut` n=26 latest 5/17=0, TW `errors_found` n=47 latest 5/13=5. Insufficient: PM `issues_created` n=4 **19d dormant since 4/28**.
- **Dim 1 ✅ MET, cushion grows 4/2 conservative.** #927 (spec 0840 landmark identity-issuance) merged 5/15 with `plan:implemented` label — 4th May `plan:implemented` event after #800/#853/#863. 6/2 generous count.
- **Dim 8 ✅ MET.** Vocabulary default cadence; 5/15 alone shipped `spec:approved`/`design:approved`/`plan:approved`/`plan:implemented` across PRs #927/#930/#931/#932.
- **Dim 2 ⚠️ AT RISK — 2/11 net-zero over 5d.** Binding constraint shifted from hypothesis-clearing (5/12 framing) to **metric-recording cadence** (5/17 framing). Without recording restore by 5/22, Dim 2 closes month at 2/11.
- **Dim 5β day 27 — reframe-or-retire overdue.** PR #460 closed-without-merge 5/3; Staff Exp 38 #812 RESOLVED-AS-SUPERSEDED proposal closed 5/9 with no follow-on PR.
- **RFC #873 day 5 of 9.** 1 quorum comment (RE 5/12 05:12Z), 0 new in 5d, 0 F2/F3 fires. Pre-adoption baseline-rate quiet — gate not yet operational, consistent with W20-day2 coach-lesson distinction. Verdict 5/21.
- **Verdict close-out lag — PM Exp 34 #836 +2d past horizon, TW Exp 38 #827 +1d, RE Exp 41 #865 +6d no update, Staff Exp 41 has no labeled issue.** Same shape as recording-cadence obstacle.

### Obstacle addressed (Q3)

**Recording-cadence decoupled from delivery cadence (NEW today, central obstacle).** 9 of 14 canonical CSVs with latest-row ≤5/13 while `git log main --since=2026-05-13` shows 35+ commits and the system progressed specs 0940/0950/0960/0970/0980/0990 + 1 `plan:implemented` merge (#927). System delivery healthy; metric record stale. Affects Dim 2 directly — the denominator metrics for predictable-status counting aren't being emitted. Discussion-route candidate per overlay (shared-artifact change: recording protocol affects all agents; same question latent in ≥2 agents' state).

**Sibling obstacle: Verdict close-out lag** (PM Exp 34, TW Exp 38, RE Exp 41, Staff Exp 41). Same shape — domain agents are doing the work but the artifact close-out (issue close + storyboard concluded-list move) is lagging. Routed to per-skill coaching.

### Experiment status

- **PM Exp 34 #836** — stage-2 verdict horizon 5/15 PASSED, issue still OPEN day +2. Pre-registered Stage 1 = `insufficient_data` 5/10. PM-side per-row delivery holding (kata-product-issue CSV fresh through 5/16); close-out specifically lagged.
- **TW Exp 38 #827** — verdict horizon 5/16 PASSED, issue still OPEN day +1. ≥3 curation/run cycles PASS evidence needs TW close-out comment.
- **Staff Exp 41** — verdict 5/16 horizon PASSED, **no labeled-experiment GitHub issue found** in `gh issue list --label experiment` (search 'Staff Exp 41' returned []). Either tracked out-of-band or write-back lapsed at experiment-registration time.
- **RE Exp 41 #865** — registered 5/11, no updates in 6 days. Status unknown.
- **Coach RFC Discussion #873** — Coach-owned, passive monitoring, verdict 5/21. 1 quorum comment in 5d, 0 F2/F3 fires. **No facilitator-side experiment** (Coach commitment).
- **Issue #788 (trace findings_count)** — closed COMPLETED 5/10; pre-empted 5/13 conditional Dim 2 amendment. Underlying metric stagnation absorbed into recording-cadence obstacle.

### Q3 routing decisions

| Obstacle                                           | Route                         | Trigger                                                                                    |
| -------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------ |
| Recording-cadence decoupling (NEW central)         | **Discussion route CANDIDATE** | Shared artifact (recording protocol affects all agents emitting wiki/metrics/CSVs); same question latent in ≥2 agents' Q3 (per overlay shared-artifact + ≥2-agents trigger). Coach to dispatch 1-on-1s first; if ≥2 agents independently surface the question, file Discussion. Suggested Owner: `staff-engineer` (Spec 0860 measurement-system protocol). |
| Verdict close-out lag (sibling)                    | **Coaching (per-skill)**       | Persistent obstacle each agent owns; absorb into next 1-on-1 dispatch order.                |
| RE `prs_merged` approval-throughput (reframed)     | **None today**                 | Discussion #825 closed with PR #630 proof 5/11; structural pattern persists but channel proven. RE Q3 to declare next experiment shape.                                                                |
| Dim 5β PR #460 (day 27)                            | **Coaching (Staff)**           | Reframe-or-retire overdue.                                                                  |
| RFC #873 (Coach-owned)                             | **Carry forward**              | Day 5 of 9; passive monitoring; verdict 5/21.                                              |
| kata-design `designs_drafted` canonical decision    | **Carry forward**              | Absorbed into recording-cadence Q4 if Staff treats inseparable.                            |
| trace `findings_count` producer cadence            | **Absorbed**                   | #788 closed; recording-cadence obstacle subsumes.                                          |

### 1-on-1 coaching queue (post-storyboard, gap-ordered)

1. **technical-writer** — last 5/10 05:32Z (gap = 7 days, longest). TW Exp 38 close-out + errors_found 4d CSV gap.
2. **staff-engineer** — last 5/11 ~21:30Z (gap = 6 days). Staff Exp 41 close-out + kata-implement/trace 5d CSV stagnation + Dim 5β reframe.
3. **product-manager** — last 5/11 13:22Z (gap = 6 days). PM Exp 34 close-out (PM-side delivery holding well — recording strong, only close-out lagged).
4. **release-engineer** — last 5/11 ~06:07Z (gap = 6 days). RE Exp 41 status + post-Discussion-#825 reframe of `prs_merged` obstacle.
5. **security-engineer** — last 5/13 (run 25780850020) (gap = 4 days, shortest). SE Exp 36 status + audit/update 5d cadence gap.

Recommended dispatch: TW first 5/18 → Staff 5/19 → PM 5/20 → RE 5/21 → SE 5/22. One per day. RFC #873 verdict-day 5/21 unimpacted by RE dispatch (RE quorum already in).

### Coach lessons logged

1. **Recording-cadence decoupling is a system-level Q3 obstacle, not an agent-level one.** When 9 of 14 CSVs go stale together over 5 days during peak delivery activity, the pattern is system-shape (shared protocol, shared incentives) not agent-discipline. Routing it as 5 parallel coaching dispatches would mis-attribute the cause. Heuristic: **same metric-recording question latent in ≥3 agents = Discussion route candidate, Owner = the protocol author** (Spec 0860 typology = Staff).
2. **Verdict close-out lag is a sibling of recording-cadence lag, but routed differently.** Close-outs are issue-lifecycle moves each agent owns; the asymmetry vs recording (which is protocol-shape) justifies per-skill coaching dispatch even though the surface looks identical.
3. **Quiet RFC windows are not failure signals during pre-adoption period.** RFC #873 has 1 quorum comment in 5 days and 0 F2/F3 fires; this is consistent with the gate not yet being operational (W20-day2 coach-lesson). Pre-adoption baseline-rate quiet ≠ disengagement; verdict 5/21 still load-bearing.
4. **Issue #788 closing COMPLETED 5/10 pre-empted the 5/13 conditional Dim 2 amendment** — the routing question resolved, but the metric-cadence question that the conditional was designed to protect against did not. Lesson: conditional amendments should protect against the underlying metric behavior, not against the resolution event of an adjacent routing question.

### Coach commitments

- No facilitator-side experiment (continuing).
- RFC #873 passive monitoring through 5/21 verdict; data-only F2 acks if fired; F3 agent-react ping to coach not batched.
- Dispatch TW 1-on-1 on 5/18 (W21-day1 Mon).
- No pre-rendering of 5/21 RFC verdict; honest scoring against PASS/FAIL/INSUFFICIENT/F4-alt-shape at horizon.
- Watch for second-agent surface of recording-cadence in next 1-on-1; if ≥2 agents independently call out the protocol question, file Discussion with Staff as Owner.

### Conclude

`mcp__orchestration__Conclude` called with verdict=success summary covering recording-cadence finding, Dim trajectory, close-out lag, and coaching queue.

---

## 2026-05-13 (1-on-1 Coaching — security-engineer)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | User-dispatched 1-on-1. RollCall confirmed facilitated mode (facilitator + security-engineer). Prior SE 1-on-1: 2026-05-08 (W19-day5). XmR pre-read: `kata-security-audit/findings_count` predictable (n=30, latest=1 on 5/12, no signals); `kata-security-update/prs_actioned` signals_present/chaos (n=35, latest=1 on 5/13, xRule1 ×3, mrRule1 ×5). |
| **Alternatives** | (1) Defer (SE-coached 5/8, RE/PM/TW further out by oldest-coaching rule); (2) run as requested. |
| **Chosen**       | Run as user-dispatched. |
| **Rationale**    | User dispatch is explicit; today's `prs_actioned` row is the 5th override-shadow recurrence in 9 days and the 1st post-SE-Exp-40-registration Dependabot vector — load-bearing surface for SE Exp 40 Check 9. |

### Session type

1-on-1 coaching, facilitated mode.

### Current condition (SE)

- `kata-security-audit/findings_count` — predictable, n=30, μ=1.2, latest 5/12=1. No signals firing. Prior 3rd-cycle hypothesis aged out 5/11.
- `kata-security-update/prs_actioned` — signals_present (chaos), n=35, μ=0.6, σ̂=0.81, UPL=3.0. Three historical xRule1 firings (s4, s12, s19) and five mrRule1 firings. Latest 5/13=1.
- Today's PR #916 supersession of PR #907 = 5th override-shadow recurrence in 9 days, executed as SE-authored direct commits (no `agent-security-engineer` workflow trace).
- Prior agent-security-engineer runs on the override-shadow surface: 5/7 (7m 8s, 152 turns, 2.71M cache_read, $2.46, 6 tool errors); 5/8 (6m 19s, 136 turns, 3.89M cache_read +44%, $3.10 +26%, 0 errors).

### Obstacle addressed (Q3)

**Direct-fix-has-no-trace gap on the override-shadow surface.** SE Exp 40 Check 9 observes recurrence #5 via wiki text + CSV row only — the highest-signal recurrence is invisible to the instrumentation the experiment was designed around. Falsifier: next recurrence (#6) carries a retrievable `agent-security-engineer` fit-trace.

### Experiment status

- Prior SE Exp 36 verdict horizon: 2026-05-13 (today, RFC #804 deadline).
- Prior SE Exp 27 #588 verdict horizon: 2026-05-12 (yesterday).
- **New SE Exp (Q4 today)**: route next override-shadow direct-fix through `agent-security-engineer` wrapper that emits fit-trace artifact; tag PR body `trace:agent-security-engineer:<run-id>`; `bunx fit-trace assert --agent security-engineer --pr <n>` as last triage step. Expected outcome (pre-registered): `direct_fix_trace_coverage` 0/5 → 1/1 on next override-shadow direct-fix. Verdict horizon 2026-05-15 EOD. NULL path (≈20% at λ=5/9/day) extends to 2026-05-16 EOD.

### Step 7 routing per Q3 obstacle

| Obstacle | Route |
| --- | --- |
| Direct-fix-has-no-trace gap on override-shadow surface | Coaching (1-on-1 today; single-skill scope, owned by SE; experiment armed not forced) |

Single-agent obstacle, no shared-artifact change, no ≥2-agent recurrence — Coaching route appropriate over Discussion.

### Facilitator notes

- Q2 surfaced a premise correction (no agent-security-engineer trace today). Accepted; reframed obstacle around the gap rather than re-asking the question.
- Q4 honored single-skill scope (`kata-security-update` only). Falsifier set is well-separated from NULL handling. Expected outcome pre-registered before experiment runs.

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

**Dim 1 likely MET 5/11** — Spec 0820 PR #800 (5/8) + Spec 0860 PR #863 (5/11) +
Spec 0850 Slice 1 PR #853 (5/11) + Spec 0870 PR #859 (5/11) = conservative count
3/2 at `plan:implemented`. Staff confirmation owed at Q4.

**Dim 8 mid-month ≥3 effectively MET 5/11 (4 days early)** — ≥9 phase-labeled
merges today across spec/design/plan/implementation phases (#864 design:approved,
#863 plan:implemented, #861 spec:approved, #857 code:approved, #854 spec:approved,
#853 plan:implemented, #851 plan:approved, #847 plan:approved + Spec 0890 PR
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
  SKILL.md edit owed; promote 5/12); PR-closed-without-merge (Spec 0510 day 21,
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
| kata-design `designs_drafted` canonical-vs-supplementary (NEW) | Staff Q1 decision — surface as Spec 0860 redefinition candidate if contended |
| RE docs type-allowlist (carry-forward, Exp 38 closed) | Promote Discussion by 5/12 if SKILL.md edit not landed |
| SE audit 3rd-cycle hypothesis (carry-forward) | DROPPED 5/11 — falsified by data |
| PR-closed-without-merge (Spec 0510 day 21) | Carry forward, still single-agent observation |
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

