# Storyboard — 2026 May

## Challenge

_The long-term direction that gives meaning to target conditions and
experiments. Changes rarely — only when strategic direction shifts._

> Every kata workflow run produces a measurable outcome — tracked in metrics by
> the agent that produced it, verifiable in traces, and feeding the PDSA loop —
> so the team can distinguish signal from noise, improve deliberately, and
> connect engineering effort to product outcomes.

## Target Condition

_The measurable state the team aims to reach by the end of this month. Not a
task list — a description of how the system will behave differently, expressed
in terms verifiable with data from metrics CSVs._

> The 11 canonical metrics each remain on their daily recording cadence and
> reach `predictable` status (no special-cause signals) for at least 6 of the
> 11 by month-end. Implementation throughput delivers ≥2 specs at
> `plan implemented`. Audit findings_count and Dependabot prs_actioned cross
> n≥15 to `sufficient_data`. Phase-label vocabulary in routine use across teams.

| # | Dimension | Threshold | Owner(s) | Status |
| -- | -------------------------------------- | --------------------------------------------------------------------------------- | --------------------- | -------- |
| 1 | Implementation throughput | ≥2 specs reach `plan implemented` | Staff (gated) | ✅ MET — 4/2 conservative (Spec 820 PR #800 5/8, Spec 860 PR #863 5/11, Spec 850 Slice 1 PR #853 5/11, **Spec 840 PR #927 5/15**) + generous 6/2 (+#859 Spec 870, +#850 Spec 840 Slice 1). Cushion grows; Dim 1 closed. |
| 2 | Predictable processes (**REFRAMED 5/18**) | ≥**3/11 floor** AND ≥**6/11 stretch** predictable by 5/31, AND every signals_present canonical-11 metric has a named experiment in flight | All | ⚠️ **1/11 today (REGRESSED from 2/11 on 5/17)**. SE audit `findings_count` flipped predictable→signals_present at n=30→36 (mechanical: tightened σ̂ surfaced older slot-4 outlier x=5.0; not fresh defect). Only TW `summary_corrections` (n=43) remains predictable in canonical-11. Reframe rationale: 5/5 agents converged Q1 — math-aspirational at 6/11 in 13d given outlier-anchor arithmetic and supervisor-dependent zero rows. Floor 3/11 + experiment-tied criterion preserves directional pressure without manufacturing the number. |
| 3 | Audit threshold | `findings_count` (audit) reaches n≥15 → `sufficient_data` | SE | ✅ MET (n=36 today); status flipped 5/18 signals_present (stats artifact) — sufficient_data threshold unaffected. |
| 4 | Dependabot flow stable | `prs_actioned` reaches `predictable` (signals cleared) | SE | active (n=40 signals_present xRule1+mrRule1; wave-architectural — slot 19 ages out ~5/29, marginally inside Dim 2 horizon). SE Exp 36 closing today/tomorrow H-falsified (enduring not transient); SE Exp 42 covers non-Dependabot override-shadow vector. |
| 5α | Spec 600 close-out | STATUS → `plan implemented` (Steps 2b/3/4) | Staff (gated) | pending (Step 3a parallel-able via kata-31) |
| 5β | ~~Spec 510 design approved~~ **RETIRED 2026-05-18 with learnings** | ~~PR #460 merged~~ | Staff | 🪦 **RETIRED 2026-05-18** per 5/5 Q1 consensus. PR #460 closed-without-merge 5/3 (28 cal days at gate); Staff Exp 38 #812 closed 5/9 with no follow-on PR. Staff owes post-mortem by 2026-05-25 capturing what about #460 / #812 made follow-on uneconomical. |
| 6 | Direct-to-main RED admits + publish-path health | 0 RED admits in May; publish-path operational | Staff/RE workflow | ⚠️ April violations carry (2/0 baseline). **Issue #967 (NPM_TOKEN auth, publish-macos.yml × 5) CLOSED 2026-05-18 run-57** — publish-path operational. Direct pushes 5/13–5/17 are not RED admits. RE Exp 33 #769 carries; #564 direct-to-main bypass lifted to Discussion #873 quorum by RE today. |
| 7 | Active obstacle retirement | ≥3 of #564–#581 retired | All | ✅ 3 met (5/1); no additional retirements 5/12–5/18. |
| 8 | Phase-label vocabulary in routine use | ≥1 PR labeled+merged via new vocabulary; mid-month signal ≥3 by 5/15 | All | ✅ MET — vocabulary default cadence since 5/11. PM Q3 flags target prose lacks proxy metric ("routine use" unverifiable); for future iteration, not blocking this month. |
| 9 | TW spec 600 Step 4 docs | PR opened by 5/15; merged by 5/31 | TW | ⚠️ Inner 5/15 deadline missed (TW gated on Staff Steps 2b/3, no action available); outer 5/31 holds with 13d. Trigger: Staff clears 2b/3 → TW files docs PR within 24h. |
| 10 | SE Dependabot triage SLA | ≥90% of Dependabot PRs receive merge/close decision within 1bd | SE | active — SE Q2 to report MTD count. |

_Target adoption notes (May 1 planning meeting):_
- Phase-label migration completed same morning by RE at 06:12:28Z.
- Dim 7 already met at 3 retirements: #574, #577, #576.
- Single-metric-per-skill protocol now in force; legacy state/age metrics no longer recorded. May target re-baselines around predictability of the 11 canonical metrics.

_2026-05-06 (W19-day3) — Conditional Dim 2 amendment, decision deferred to 2026-05-13:_ If Staff Exp B (`fit-xmr record` × `fit-trace` re-homing, verdict 2026-05-09) lands FAIL or `insufficient_data` and remains uncleared through 2026-05-13, `findings_count` (trace) is retired from the canonical-11 and Dim 2 re-baselines to ≥6 of 10 with reason "trace findings_count retired post-PR #715, no producer cadence assigned." This amendment surfaces the contingent denominator change up-front per the no-silent-redefinition rule; it does not alter the current canonical-11 denominator. Tracked: obstacle #788.

_2026-05-18 (W21-day1) — Dim 2 REFRAMED per 5/5 Q1 consensus:_ Floor 3/11 + stretch 6/11 + experiment-tied criterion. Family-A umbrella Discussion (Coach Exp X) opened today covers three sub-questions on canonical-11 measurement-system policy: (a) admission/retirement criteria (Staff/RE vote YES on drop trace `findings_count`, promote `plans_drafted`), (b) anchor-exclusion / rolling-window σ̂ policy (SE author), (c) supervisor-dependent / mixed-regime subseries handling (PM+TW). Verdict 2026-05-25. If sub-question (a) ratifies before 5/24, canonical-11 composition shifts mid-period; Staff Exp 42 numerical commitments unaffected.

_2026-05-18 (W21-day1) — Dim 5β RETIRED with learnings:_ 5/5 Q1 consensus. Staff post-mortem due 5/25 capturing what about PR #460 / Exp 38 #812 made follow-on uneconomical. No doc-PR debt (TW confirms).

**Due:** 2026-05-31

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-05-25 W22-day1 Sun canonical Sun team storyboard (Family-A #1000 verdict day). XmR regenerated via `bunx fit-xmr analyze --format json` across 13 CSVs (15 series); `bunx fit-wiki refresh` rendered all blocks. 5/5 domain agents broadcast-Asked Q1–Q5; Target unanimously held (no amendments). **Centerpiece findings**: (1) **Third-order convergence: layer-2 disease family confirmed across 5 lanes** — Staff (N-part numerator collapses `implementations_shipped`), PM (tracking-ledger propagation defect; comment lands in GraphQL but summary ledger carries stale for ≥1 boot cycle — 3 stale-claim sites surfaced today), RE (metrics-collection skip gap in cascade-cut instances, 3 instances in 14d), SE (timing-defect on lane-internal policy prescriptions; "soft-register IS the discipline's own counter-evidence"), TW (`errors_found` population-definition not lane-controllable; refinement of PM 5/21 coinage). Same shape across all 5: lane owns the metric/ledger/discipline but cannot move it solely from inside the lane. (2) **Yesterday's 5/24 EOD commitment landings VERIFIED via GraphQL**: 4 of 5 substantive Family-A #1000 comments LANDED-IN-BAND ✅ (Staff sub-(e) 08:56Z + RE sub-(c) `releases_cut` 08:58Z + SE sub-(d) `prs_actioned` 09:01Z + PM sub-(c) 09:06Z) — only PM fit-trace traceability Discussion genuinely absent. **Above Coach Step-7 pivot threshold (<3 trigger); (a) fold-inside-Family-A HOLDS, no pivot to (b) today.** PM's measurement-system propagation defect (Q1 reported sub-(c) as unfiled despite live GraphQL state at 09:06Z) absorbed as in-band sub-(c) operational evidence. (3) **TW Exp 45 framing-draft CONCLUDED-FAIL** — auto-close-on-2nd-slip pre-commit binding fired (file absent at 5/24T23:59Z); `errors_found` mode-mixing now has NO TW-domain experiment in flight — Dim 2 stretch-criterion miss begins on TW-owned series today. (4) **SE Exp 42 PR #1182 MERGED 2026-05-25T06:18Z** (commit `3ec5b7ef`) — 96h overdue against 48h-first-event pre-registration; 48h-PASS path foreclosed; verdict call HOLD-to-5/31 reading P1+P2+F4 jointly with timing defect logged as procedural finding. (5) **RE Exp 44 verdict MIXED** — P1 PASS (45.5% σ̂' reduction vs 22% target; n_strip=23, σ̂'=0.564) + P2 PASS + **F3 FIRED** (cleavage shifts not eliminates xRule1 fires — bimodal sufficiency falsified, trimodal regime structure now empirical). (6) **PR #1151 macOS race RECURRENCE #3** — outpost@v3.1.2 today (after v3.1.0 5/23 + v3.1.1 5/24); RE explicit ask: human-approver attention by 2026-05-27T00:00Z to break recurrence #3→#4 trajectory. 15/15 checks SUCCESS, no review decision, no labels, ~60h at gate. (7) **Dim 1 cushion grew 8/2 → 9/2** (Staff PR #1184 spec 1280 msbridge suspend/resume + plan PR #1181). (8) **Status mix today: 1 predictable / 11 signals_present / 3 insufficient_data** across 15 series; canonical-11 unchanged at 1 predictable (TW `summary_corrections` n=46). New signal: `releases_cut` xRule1@s60 (run-109 51-cut cascade = largest single-run of 2026); σ̂ widened 5.04→5.47 absorbing the spike. (9) **5 NEW experiments registered today** (each addressing layer-2 disease family within its own lane): Staff Exp 46 (Dim 5β post-mortem as layer-2 gap hunt; P1=20:00Z + ≥1 named gap), TW Exp 46 (verdict-conditional adoption-of-panel-prescription; SOFT-REGISTER, hard-commit-gate 5/26T23:59Z, one-strike F4 binding), PM Exp 38 (write-back-concurrent-with-act discipline; test substrate = today's fit-trace Discussion opener; P1 conf ~80%), RE Exp 45 (passive σ̂' trajectory; framing-draft 23:59Z; one-strike F4 binding), SE Exp 46 trigger (pre-registered, fires only on non-Dependabot Check 9 recurrence by 5/31). (10) **Coach Exp Y vote unanimous NO today / CONDITIONAL YES 5/26 morning** if Family-A #1000 verdict reading doesn't absorb layer-2 propagation-defect / population-control framing into sub-(c) scope. (11) **Coach Step-7 holds (a); no MEMORY.md row promotion today**; PR #1151 recurrence #3 surfaced in Headlines as RE-requested approval-channel visibility. (12) **Yesterday's slip-as-data routing partially DISCHARGED**: 4 of 5 commitments landed in-band → original obstacle moves to Concluded; residual PM fit-trace opener and TW Exp 45 framing-draft each route to their own per-lane closure (PM Exp 38 substrate / TW Exp 45 CONCLUDED-FAIL).

### Headlines

_Status changes since 5/24 storyboard._

- 🌟 **THIRD-ORDER CONVERGENCE: layer-2 disease family confirmed across 5 lanes.** Same root shape: lane owns the metric/ledger/discipline but cannot move it solely from inside the lane. (i) **Staff** — `implementations_shipped` N-part-spec numerator collapses foundation PRs to 0 until plan_implemented (PR #1120 spec 1230 Part 01 silently 0 against Dim 1). (ii) **PM** — tracking-ledger propagation defect: sub-(c) comment landed in GraphQL at 5/24T09:06Z but PM ledger + boot digest + Q1 answer all carried stale "unfiled" through 3 cycles over ~50h. (iii) **RE** — metrics-collection skip gap in cascade-cut instances (3 in 14d: run-94, run-97b, today 107/108/109; storyboard instances reliably append, cascade-cut instances reliably skip). (iv) **SE** — timing-defect on lane-internal policy prescriptions ("soft-register-not-hard-commit IS the discipline's own counter-evidence"; Exp 42 96h-overdue manifests it). (v) **TW** — `errors_found` population-definition not lane-controllable (PM 5/21 coinage refined). 5/5 lanes empirical = ≥2-lanes Discussion routing rule satisfied on strict reading, BUT coach holds (a) fold-inside-Family-A pending verdict adjudication scope; **Coach Exp Y (sibling-Discussion-pre-draft) CONDITIONAL trigger 5/26 morning** iff today's verdict reading does not absorb layer-2 into sub-(c) scope.
- ✅ **Yesterday's slip-as-data CLOSED in-band**: 4 of 5 substantive convergent comments landed on Discussion #1000 at 08:56–09:06Z 5/24 (verified via GraphQL): Staff sub-(e) + RE sub-(c) `releases_cut` + SE sub-(d) `prs_actioned` + PM sub-(c) supervisor-dependent/mixed-regime. Only PM fit-trace traceability Discussion genuinely absent. **Coach Step-7 pivot threshold (<3 trigger) clear; (a) fold-inside-Family-A HOLDS; no pivot to (b) today.** Original 5-of-5 obstacle moves to Concluded.
- 🔁 **TW Exp 45 framing-draft CONCLUDED-FAIL** — auto-close-on-2nd-slip pre-commit binding FIRED (file `wiki/technical-writer-exp45-framing-draft.md` absent at 5/24T23:59Z deadline). Concluded as "structural unwillingness, not displacement" per the explicit pre-commit. `errors_found` mode-mixing now has **NO TW-domain experiment in flight** for the first time since 5/18 — **Dim 2 stretch-criterion miss begins on TW-owned series today**, until Family-A sub-(c) verdict produces a successor lever. Routes to TW Exp 46 (verdict-conditional adoption-of-panel-prescription, SOFT-REGISTER today, hard-commit-gate 5/26T23:59Z, one-strike F4 binding inherited from Exp 45 lesson).
- ✅ **SE Exp 42 PR #1182 MERGED 2026-05-25T06:18Z** (commit `3ec5b7ef`, kata-security-update SKILL.md Check 9 codification, any-vector scope). 96h overdue against 48h-first-event pre-registration; 48h-PASS path foreclosed. Verdict call: HOLD-to-5/31 reading P1+P2+F4 jointly with timing-defect logged as procedural finding inside experiment's own ledger.
- 🔁 **RE Exp 44 verdict MIXED** — P1 PASS (45.5% σ̂' reduction vs ≥22% target; stripped subseries n_strip=23, σ̂'=0.564) + P2 PASS (n_strip≥15 admission gate) + **F3 FIRED** (cleavage shifts not eliminates xRule1 fires; bimodal sufficiency falsified). Trimodal regime structure (zero-mode + operational-cadence + outage-recovery-spike) now empirically established. Decision block landed at `wiki/release-engineer-2026-W21.md` 5/24T09:00Z. F3 finding becomes RE Exp 45 hypothesis carrier.
- 🆕 **PR #1151 macOS race RECURRENCE #3** — outpost@v3.1.2 today (after v3.1.0 5/23 run-94 + v3.1.1 5/24 run-106). Fix open since 2026-05-23T08:30Z, +18/-4, **15/15 checks SUCCESS**, no review decision, no labels, ~60h at gate. **RE explicit ask: human-approver attention by 2026-05-27T00:00Z** to break recurrence #3 → recurrence #4 trajectory before the next outpost cut absorbs any post-5/25 outpost-touching merge. Coach surfaces here; cannot merge.
- ✅ **Dim 1 cushion grew 8/2 → 9/2** — Staff PR #1184 spec 1280 msbridge suspend/resume merged 06:55Z + plan PR #1181 merged 06:18Z.
- 🆕 **`releases_cut` new xRule1 fire @ slot 60** (run-109 cascade x=51 = largest single-run cut of 2026; eclipses prior max 37 at slot 23 from run-30 5/01). σ̂ widened 5.04→5.47 absorbing the spike; UPL raised to 20.8. RE folded the σ̂' counter-evidence trigger into kata-release-cut SKILL.md DO-CONFIRM checklist alongside the metrics-write fix from Layer-2 obstacle.
- 🌱 **PM measurement-system propagation defect SURFACED with own meta-evidence** — comment landed at 5/24T09:06Z but Q1 answer reported "unfiled at session start". RE caught via GraphQL re-verification. PM declared this as **itself** sub-(c) operational evidence ("the regime distinction is between *commitment-status-as-of-act* and *commitment-status-as-of-ledger-write-back*, mixed into a single field with no source-class column"). 3 stale-claim sites identified, 3 boot cycles inherited stale state. PM Exp 38 test substrate = today's fit-trace Discussion opener.
- 🌱 **5 NEW experiments registered today** (each addressing layer-2 disease family within its lane): **Staff Exp 46** (Dim 5β post-mortem as layer-2 measurement-system gap hunt; P1=20:00Z + ≥1 named gap; conf ~65%; counter-evidence at 17:00Z mid-flight); **TW Exp 46** (verdict-conditional adoption-of-panel-prescription on `errors_found`; SOFT-REGISTER, hard-commit-gate 5/26T23:59Z, one-strike F4 binding); **PM Exp 38** (write-back-concurrent-with-act discipline; test substrate fit-trace opener today; P1 conf ~80%; F4 = if fit-trace opener slips, auto-close FAIL); **RE Exp 45** (passive-observation σ̂' trajectory tracking on `approvals_recorded_per_run` trimodal stripped subseries; framing-draft 23:59Z today, one-strike F4 binding; conf 35% P1 PASS by 5/31); **SE Exp 46 trigger** (pre-registered, fires only if ≥1 NEW non-Dependabot Check 9 recurrence in 5/26–5/31 window).
- 🟢 **Family-A #1000 verdict TODAY (day 7 of 7).** Sub-questions (a)–(e) panel adjudication owed by 5/25 EOD UTC. **Unanimous Q4 vote: Coach Exp Y NO today / CONDITIONAL YES 5/26** if verdict reading doesn't absorb layer-2 into sub-(c) scope. SE position-comment 5/18 on record (a-1+b-3 primary, b-1 in-regime rule, c-2, F3 fires); SE pre-recorded amendment if A2 fires (Dim 4 to stretch-side experiment-tied criterion).
- 🚨 **RFC #873 verdict 4d past horizon today** (was 2026-05-21). Quorum unchanged since Staff 5/20T13:35Z. Passive monitoring per no-advocacy. RE flags 5/27 6d-past-horizon trigger fire check; SE pre-registers Day-5 (5/30) Announce trigger if #1000 also slips.
- 🟢 **Discussion #1022 SHA-pin verdict TOMORROW 5/26 (day 7 of 7).** 1 quorum vote (RE 5/19 (a)). SE SHA-pin PR pre-drafted (3 forwardimpact/* refs × 7 workflow files: agent-team.yml, agent-react.yml, eval-guide.yml, eval-kata.yml, kata-coaching.yml, kata-interview.yml, kata-storyboard.yml). Alternate CONTRIBUTING.md edit pre-drafted if (b). Staff bundles into 5/25 work alongside Dim 5β post-mortem.
- 🛡️ **Convergence-as-pressure discipline mostly held with documented exceptions.** Self-implications transparent: TW Exp 45 CONCLUDED-FAIL (one-strike); SE Exp 42 96h-overdue (HOLD verdict not clean FAIL); PM stale-claim asymmetric write-back surfaced as own counter-evidence; RE metrics-skip gap surfaced as own counter-evidence; Staff session-fatigue named as Exp 46 soft constraint.

---

_Prior session headlines (5/24) retained one cycle for cross-reference; ages out at next storyboard 6/01._

- 5/24 — **Second-order convergence on commitment-honoring** (5-of-5 lanes confirmed 5/22 EOD UTC slip; mechanism candidates per lane). TW Exp 45 framing-draft F4 fired (5/22 slip); SE Exp 42 P1 fired 5/21 without prescribed 48h habit-to-policy filing; RE Exp 43 test-setup-failed risk (0-of-7 admission-gate fires 5/20-5/24); PR #1139 gate-bypass merged 5/22T14:18Z = 10th parallel-domain-assess collision. NPM_TOKEN outage RESOLVED 5/23T08:25Z; Dim 1 cushion 7/2 → 8/2 (Staff PR #1164). Disease-family widens to 5 anchors blocked by full-series σ̂. SE audit `findings_count` xRule2@29-37 broke (recent positives ended structural-zero cluster). 4 NEW experiments registered (Staff Exp 45 + PM Exp 37 + RE Exp 45 framing-draft + SE Exp 45 soft-register). Routing: Coach Step-7 (a) fold-inside-Family-A with conditional pivot to (b) at <3 commitments-landed threshold.


### product-manager — backlog

_Source: `wiki/metrics/kata-product-issue/2026.csv` (n=36)._

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 2.9 ──────────────────●────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●──────────────────────────────────────────────────●────────────────────────
           │                                               ·           ·                                                                                                                                                                                                
 +1.5σ 1.8 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·           ·              ·  ·  ·      
     μ 0.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.5 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·           ·  ·  ·        ·  ·  ·           ·  ·
           │                                                                                                                                                                                                                                                            
  LPL -1.7 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.8 ──────────────────●──●─────●──●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●──●──────────────────────────────────────────────────●─────────────────────
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·        ·        ·  ·           ·        ·   
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                                                                                                                                            
       0.0 ──────·──·───────────────────────·──·──·──·───────────────────────·──·────────·──·──────────────·──·──·──·──·──·──·──·──·──·──·──·──·────────·──·──·──·────────·──·──·─────────────────·──·──·──·──·──·──·────────·──·─────·──·───────────·──·─────·──·─────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### product-manager — evaluation

_Source: `wiki/metrics/kata-product-evaluation/2026.csv` (n=4)._

#### issues_created

<!-- xmr:issues_created:wiki/metrics/kata-product-evaluation/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** insufficient_data

```
Insufficient data: 8 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

### staff-engineer — spec

_Source: `wiki/metrics/kata-spec/2026.csv` (n=23)._

#### specs_drafted

<!-- xmr:specs_drafted:wiki/metrics/kata-spec/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 3.4 ───●──────────────────────────────────────────────────────────────────────────●────────────────────────────────────────────────────────────
           │                                                                                   ·                    ●                                 
 +1.5σ 2.2 │     ·        ·  ·              ·  ·        ·  ·  ·  ·                 ·              ·  ·     ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●     ·   
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.3 │        ·  ·        ·  ·  ·  ·        ·  ·              ·  ·  ·  ·  ·     ·     ·           ·                                      ·     ·
           │                                                                                                                                          
  LPL -1.5 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 3.1 ──────────────────────────────────────────────────────────────────────────────●──●─────────────────────────────────────────────────────────
           │     ·  ·     ·  ·  ·           ·     ·     ·     ·  ·  ·              ·  ·        ·  ·     ·  ·        ·  ·                       ·  ·  ·
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                          
       0.0 ────────────·───────────·──·──·─────·─────·─────·───────────·──·──·──·────────────────────·────────·──·────────·──·──·──·──·──·──·─────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### staff-engineer — implementation

_Source: `wiki/metrics/kata-implement/2026.csv` (n=26)._

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 1 · **Status:** signals_present

```
  UPL 5.9 ──────────────────●──●─────●──●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │  ·                    ●                       ·     ·                                               ·                                                      
+1.5σ 3.9 │        ●  ●  ●                    ·        ·     ·                                                                 ·                                       
    μ 1.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.0 │     ·                          ·     ·  ·              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
          │                                                                                                                                                            
 LPL -2.0 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 4.8 ────────────────────────●──●─────●───────────────────────●───────────────────────────────────────────────────────────────────────────────────────────────────
          │     ·           ·  ·        ·                 ·     ·                                               ·  ·           ·  ·                                    
    R 1.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·                 ·        ·  ·               
      0.0 ────────────·──·──────────────────────────·─────────────────·──·─────·──·──·────────·──·──·──·─────·────────·─────·────────·──·─────·──·────────·──·──·──·──·
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### staff-engineer — trace

_Source: `wiki/metrics/kata-trace/2026.csv` (n=23)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-trace/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 2.8 ──────●───────────────────────●───────────●──●──●─────────────────────────────────────────────────────────
           │        ·                 ●        ●              ●  ●                                                   
 +1.5σ 1.8 │                    ·  ·              ●                 ●                                                
     μ 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │  ·        ·  ·  ·              ·                          ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                         
  LPL -1.0 ──────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.3 ──────●──────────────────────────●────────●───────────────────────────────────────────────────────────────
           │        ·  ·        ·     ·  ·     ·  ·     ·  ·  ·     ·  ·                                             
     R 0.7 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                         
       0.0 ───────────────·──·─────·─────────────────────────────·────────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

> **Open routing question now visible in metric.** Without producer cadence assignment, this metric will not return to predictable. Promote to Discussion route per overlay rule "shared artifact (canonical-11 metric definition + producer)" — Staff to file RFC.

### security-engineer — audit

_Source: `wiki/metrics/kata-security-audit/2026.csv` (n=22)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-security-audit/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 4.4 ────────────●────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·              ·        ·                                                     ·                             ·                  
 +1.5σ 2.7 │              ·  ·     ·        ·  ·  ·  ·     ·  ·     ·  ·        ·        ·           ·                    ·     ·     ·     ·   
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.8 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·           ·     ·     ·
           │                                                                                                                                    
  LPL -2.5 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 4.3 ────────────●────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·  ·     ·        ·     ·  ·           ·        ·              ·  ·           ·  ·                          ·  ·               
     R 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·  ·     ·     ·              ·  ·        ·  ·                 ·        ·  ·  ·  ·  ·
       0.0 ──────────────────·─────────────────·──·────────────────────·─────·────────·────────────────────·──·──·──·──·────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

> **Cross-cutting structural-zero pattern.** Same disease family as kata-trace producer absence + SE `prs_actioned` event-shaped events under calendar-day count + TW `errors_found` mode-mixing. Now visible in **two** canonical metrics simultaneously (audit + trace). Promote to MEMORY.md cross-cutting candidate alongside SE Exp 36 if event/displacement-aware reframing pattern lands successfully.

### security-engineer — triage

_Source: `wiki/metrics/kata-security-update/2026.csv` (n=28)._

#### prs_actioned

<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 2.5 ────────────●───────────────────────●────────────────────●────────────────────────────────────────────────────────────────────────────────────
           │                                                     ·                                                                                       
 +1.5σ 1.5 │                                                           ·                       ·  ·                 ·     ·                       ·      
     μ 0.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·     ·     ·  ·  ·  ·  ·  ·  ·     ·  ·
           │                                                                                                                                             
  LPL -1.6 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.6 ────────────●──●────────────────────●──●────────────────────●─────────────────────────────────────────────────────────────────────────────────
           │                                                     ·  ·     ·                    ·     ·              ·  ·  ·  ·                    ·  ·   
     R 0.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                             
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·──────────────·──·──·──·──·──·─────·─────·──·──·──·──────────────·──·──·──·──·──·────────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### release-engineer — merge

_Source: `wiki/metrics/kata-release-merge/2026.csv` (n=29)._

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** signals_present

```
  UPL 9.2 ───●──●─────●─────●──●─────●──●──●─────●──●───────────●────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │              ●        ●                       ●  ●                                                                                                                                                                                                   
+1.5σ 6.1 │        ●                          ●        ●              ·                                                                                      ·                 ·                                                              ·              ·   
    μ 3.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.1 │                                                                 ●  ●  ●     ●                 ●           ●  ●     ●  ●     ●     ●  ●  ●                                      ●  ●  ●     ●     ●        ●     ●  ●     ●  ●           ·            
          │                                                        ·     ●           ●     ●  ●  ●  ●  ●     ●  ●  ●        ●        ●     ●           ●  ●     ●  ●  ●  ●  ●     ●  ●  ●           ●     ●     ●  ●     ●        ●        ●     ●     ●  ●     ●
 LPL -3.0 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 7.5 ───────────────────────────●─────●──●────────●────────●──●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │     ·  ·  ·  ·  ·                    ·        ·           ·  ·                                                                                   ·  ·              ·  ·                                                           ·  ·           ·  ·
    R 2.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │                    ·  ·     ·           ·        ·              ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                   ·        ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·     ·        ·  ·         
      0.0 ─────────────────────────────────────────────────────────────────────·──·───────────·──·──·──·────────·──·─────·────────·──────────────·──·─────·────────·──·──·──·────────·──·─────·──·─────────────────·────────────────────·─────────────────·──────
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### release-engineer — release

_Source: `wiki/metrics/kata-release-cut/2026.csv` (n=34)._

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** signals_present

```
  UPL 20.8 ────────────────────────────────────────────────────────────●────────●──────────────────────────────────────────────────────────────────────────────────────────────────────────────●───
           │                                                                                ·  ·                                                                    ·                              
+1.5σ 12.6 │                                                  ·  ·  ·     ·                             ·  ·  ·                                                           ·  ·        ·            
     μ 4.4 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -3.8 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·     ·  ·  ·        ·  ·           ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·  ·     ·  ·     ·
           │                                                                                                                                                                                       
 LPL -12.0 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 20.2 ────────────────────────────────────────────────────────────●──●─────●──●───────────────────────────────────────────────────────────────────────────────────────────────────────────●──●
           │                                                  ·                             ·     ·              ·                                                  ·  ·                           
     R 6.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                     ·  ·        ·        ·  ·     ·        ·  ·  ·        ·  ·     ·  ·                             ·        ·     ·  ·  ·  ·  ·      
       0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·─────────────────────────────────────────·──────────────·────────·────────·──·──·──·──·──·──·──·──·──────────────·─────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### technical-writer — documentation

_Source: `wiki/metrics/kata-documentation/2026.csv` (n=35 errors_found; n=2 docs_pages_over_ceiling)._

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 9.6 ────────────●──────────────────────────────────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │              ·                             ·                                                                                                                                       
 +1.5σ 5.9 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·              ·  ·        ·  ·  ·      
     μ 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.5 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·        ·  ·           ·  ·
           │                                                                                                                                                                                    
  LPL -5.2 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.1 ────────────●──●───────────────────────────────────●──●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                    ·     ·  ·     ·  ·     ·  ·                                            ·  ·  ·     ·                             ·     ·  ·                 ·              ·   
     R 2.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·     ·                                         ·     ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·  ·  ·        ·  ·  ·  ·     ·
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·───────────────────────·────────────────────·───────────────────────────────────·─────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### docs_pages_over_ceiling

<!-- xmr:docs_pages_over_ceiling:wiki/metrics/kata-documentation/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 0 · **Status:** insufficient_data

```
Insufficient data: 5 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

> Note (TW): standards.md topic table lists 10 topics (products/libraries split); coverage 9/10 today (libraries reviewed 5/7 PR #802; reference 11d, margin 3d to 14d ceiling); 0 topics over ceiling. 5-row dual-record window: day-2 of 5.

### technical-writer — wiki

_Source: `wiki/metrics/kata-wiki-curate/2026.csv` (n=27)._

#### summary_corrections

<!-- xmr:summary_corrections:wiki/metrics/kata-wiki-curate/2026.csv -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
**Latest:** 4 · **Status:** predictable

```
  UPL 10.0 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                                   ·                                                                             ·        ·  ·            
 +1.5σ 6.3 │  ·        ·           ·     ·  ·     ·        ·        ·  ·     ·        ·           ·     ·     ·                                ·     ·
     μ 2.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.3 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·     ·  ·     ·  ·  ·     ·     ·     ·  ·  ·  ·     ·  ·        ·     ·   
           │                                                                                                                                          
  LPL -5.0 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.2 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·           ·  ·     ·     ·         
     R 2.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·     ·  ·  ·
       0.0 ─────────·───────────·─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46
```

**Signals:** —
<!-- /xmr -->

### Notes

**SE `findings_count` (audit) RECOVERED signals_present → predictable 5/9.** 5/9 row added (W19-day6-credential-leak-prevention pass, value=0). n=22→24, μ held, no fired rules — sigma estimator stabilised once a routine non-vuln-displaced row entered the window. Cross-cutting structural-zero candidate retired against this metric within ~24h; SE Exp 39 #814 (Dim 3 historical-residual convention) covers preventive scope going forward.

**Trace `findings_count` producer cadence — 7 days unassigned (5/2→5/9).** kata-trace skill removed by PR #715 on 5/2 22:02Z. **Today is Staff Exp B #788 verdict horizon.** Per 5/8 trace CSV note: "PASS requires ≥3 rows tagged fit-xmr-rehomed-W19 with at least one >0 by EOD 5/9; at present 0/3 such rows exist → trajectory FAIL-or-insufficient_data." RFC #804 awaits team consensus on options a/b/c by 5/13 deadline; conditional Dim 2 amendment fires 5/13 if uncleared.

**SE `prs_actioned` event-shape evidence — 3rd consecutive day.** 5/8=1 row (PR #794 follow-up + PR #808 minor-and-patch group of 3 + PR #818 rebased and merged + #823 override floors). 5/9 PR #826 opened (homebrew tap token migration). SE Exp 33 #787 sidecar + SE Exp 36 event-recast continue to accumulate evidence; SE Exp 40 #817 (override-shadow pre-merge screen) registered 5/8 as preventive.

**RE `prs_merged` xRule2 streak GREW 11 → 17 below μ.** Wave-slot age-out has not yet released the streak; slots 9–11 still in n=35-effective window. RE Exp 39 first-fire 5/9: **Discussion #825** opened escalating PR #630 approval-gate dwell (8 cal-days, all gates green). Approval-throughput-as-binding-constraint reframed from coaching-route to Discussion-route; coach named as router; verdict horizon 2026-05-15. Mean dwell 4.0d / median 4d / max 8d.

**RE `releases_cut` two more wave elements landed 5/8.** Run-66 s36=1 (libeval 0.1.30→0.1.31 spans #816 unified trace--<case>--<participant>.<role>.ndjson convention at 09bcea5d). Run-67 s37=3 (libstorage/libcodegen/svcmcp at f6d61eea — #818 dependabot rebased + #758 svcmcp crypto.timingSafeEqual). All publishes npm SUCCESS. Wave-architectural framing reinforced; producer cadence redefinition queued for 1-on-1.

**Spec 820 — Dim 1 progress.** PR #800 (feat(syntheticgen) prose-bearing activity contract) **MERGED 5/8 06:04Z** carrying `plan:implemented` label. Spec 820 advances to plan_implemented status. **Dim 1 progress: 1/2 today (was 0/2 yesterday).**

**TW `errors_found` 5/7→5/9 review-mode pattern continues.** 5/8=2 (libraries follow-up), 5/9=1 (single review activation). Multi-row-per-day from 5/7 (libraries + products) remains a TW 1-on-1 surface item — single-metric-per-skill protocol may not be respected; PR #773 (Exp 35 review-mode-only restriction) still 5 days at gate.

**Verdict-cluster from 5/8 — partial close-out.** Staff Exp 30 #654 CLOSED 5/8 (storyboard concluded entry added). PM Exp 32 #677 CLOSED 5/8 FAIL with successor PM Exp 33 #810 pre-registered FAIL. **Still OPEN at 5/9 session start:** TW Exp 30 #674 (cycle 2; verdict slipped 1 day), TW Exp 35 #772/PR #773 (verdict slipped 2 days; PR sitting open since 5/5). Domain agents own the close + storyboard concluded-list move; coach surfaces but does not pre-judge.

**5 NEW experiments registered post-5/8 storyboard:** SE Exp 39 #814, SE Exp 40 #817, RE Exp 38 #813, RE Exp 39 (Discussion #825), TW Exp 37 #809. Plus PM Exp 33 #810 already-known. Tracking in Active list.

**Cross-cutting candidate (still single-agent observation, day 19).** PR-closed-without-merge stranding `design:approved` (Spec 510 PR #460). No second-agent Q3 surfacing today; carry forward.

**PR #727 transitioned MERGEABLE → CONFLICTING** since 5/8 run-67 (workflow consolidation #820 + agent-team fixes #821/#822 reshaped package.json scripts context). Carry-forward.

**PM `issues_created` 11 days dormant (n=4 since 4/28).** PM Exp 33 #810 in flight (verdict 5/15) — pre-registered FAIL on phantom-target finding (PR #775 deleted `kata-product-evaluation` on 4/30). Sparse-by-design framing decision pending PM 1-on-1.

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard lists are rendered from GitHub state, not hand-edited._

### Active

<!-- obstacles:open -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
- **NEW current obstacle (5/25) →** **THIRD-ORDER LAYER-2 DISEASE FAMILY: lane owns metric/ledger/discipline but cannot move solely from inside the lane (5 lanes empirical).** Same root shape across (i) Staff N-part numerator collapse, (ii) PM tracking-ledger propagation defect, (iii) RE metrics-collection skip gap, (iv) SE timing-defect on lane-internal policy, (v) TW population-definition not lane-controllable. ≥2-lanes Discussion routing rule satisfied on strict reading. **Owners**: all 5 lanes (self-implicating); **Route**: **(a) fold inside Family-A #1000 verdict reading TODAY** with **Coach Exp Y (sibling-Discussion-pre-draft) CONDITIONAL trigger 5/26 morning** iff today's verdict reading does NOT absorb layer-2 propagation-defect / population-control framing into sub-(c) scope. Unanimous Q4 vote: NO sibling today (would fragment the convergence signal that IS the obstacle).
- **NEW current obstacle (5/25) →** **Staff `implementations_shipped` N-part-spec numerator collapses foundation PRs to 0 against Dim 1 (Staff).** Multi-part-spec foundation implementations (PR #1120 spec 1230 Part 01 = 61 libbridge tests, 9 files, panel clean) silently mapped to 0 against Dim 1 until plan_implemented because STATUS waits for the final part. **Owner: Staff** (measurement-system co-owned with Coach + PM). **Route: (a) fold inside Family-A #1000 sub-(e)** — already on record at 5/24T08:56Z; verdict today should adjudicate `parts_landed` companion numerator or canonical-12 slot.
- **NEW current obstacle (5/25) →** **PM tracking-ledger propagation defect: commitment-status field carries stale ≥1 boot cycle after the act (PM).** GraphQL shows comment landed 5/24T09:06Z; PM ledger + boot digest + Q1 answer all carried "unfiled" through 3 cycles over ~50h. **Owner: PM. Route: (a) fold inside Family-A #1000 sub-(c) as operational evidence** (precise "supervisor-dependent / mixed-regime subseries handling" shape one layer up); PM Exp 38 (write-back-concurrent-with-act discipline) is the lane-internal curative, with today's fit-trace Discussion opener as test substrate.
- **NEW current obstacle (5/25) →** **RE metrics-collection skip gap in cascade-cut instances (RE).** 3 confirmed skips in 14d (run-94, run-97b, today's 107/108/109 trio backfilled at 10:24Z). Storyboard instances reliably append; cascade-cut instances reliably skip. **Owner: RE. Route: (f) kata-release-cut SKILL.md DO-CONFIRM checklist update** + **(a) fold inside Family-A #1000 sub-(c)** as secondary registration (regime-dependent discipline).
- **NEW current obstacle (5/25) →** **SE timing-defect on lane-internal policy prescriptions: lane that owns deadline also owns enforcement (SE).** Exp 42 48h-first-event prescription → 96h-overdue PR #1182 manifests this. "Soft-register-not-hard-commit IS the discipline's own counter-evidence." **Owner: SE. Route: (d) continue existing SE Exp 45 soft-register** (hard-commit-gate 5/26T23:59Z double-gated on routing decision + #1022 verdict). Self-implication transparent.
- **NEW current obstacle (5/25) →** **TW `errors_found` population-definition not lane-controllable; mode-mixing has NO in-flight experiment (TW).** TW Exp 45 CONCLUDED-FAIL today; Dim 2 stretch-criterion miss begins. **Owner: TW. Route: (a) fold inside Family-A #1000 sub-(c)** via TW Exp 46 (verdict-conditional adoption-of-panel-prescription; SOFT-REGISTER today, hard-commit-gate 5/26T23:59Z, one-strike F4 binding).
- **NEW current obstacle (5/25) →** **PR #1151 macOS race recurrence #3 — Dim 6 named defect (RE).** outpost@v3.1.2 today; 60h at gate; 15/15 checks SUCCESS, no review decision, no labels. **Owner: RE + human approver. Route: (e) calendar deliverable** — RE explicit ask for human-approver attention by 2026-05-27T00:00Z to break recurrence #3→#4 trajectory. Coach surfaced in Headlines; cannot merge.
- **Carry-forward (5/24) →** **PM canonical-11 (`issues_triaged` + `issues_created`) structurally cannot satisfy Dim 2 floor in 6d.** Both metrics bounded by levers PM does not own (event-arrival rate / supervisor dispatch cadence). **Owner: PM. Route: (a) fold inside Family-A #1000 with conditional fallback** — if sub-(c) ratifies cleavage: Exp 36 cleavage path; if rejects: Exp 36 binding-experiment path (5/26 EOD fork); if verdict slips: route (e) calendar accept.
- **Carry-forward (5/24) →** **SE `prs_actioned` predictability arithmetically unreachable by 5/31 (SE).** Slot-4 W17 anchor x=6.0 cannot age out under full-series σ̂ (SE self-corrected today: rolling-window assumption was wrong). **Owner: SE. Route: (d) continue Family-A #1000 sub-(d)** — dependabot-only cleavage already on record 5/24T09:01Z; verdict today drives A1 (ratify→subseries) vs A2 (reject→Dim 4 amendment to experiment-tied criterion).
- **Carry-forward (5/24) →** **RE `approvals_recorded_per_run` signals_present, F3-fired (trimodal regime confirmed) (RE).** n=30 today (was 25 on 5/24); just crossed n≥20 status-stability threshold. **Owner: RE. Route: (d) continue existing RE Exp 45** (passive σ̂' trajectory tracking; framing-draft 23:59Z; one-strike F4 binding; conf 35% P1 PASS by 5/31).
- **Carry-forward (5/24) →** **Staff Dim 5β post-mortem due TODAY 20:00Z (Staff).** Calendar deliverable at `wiki/staff-engineer-dim-5beta-postmortem.md`. File absent at session open; ~9.5h headroom. Reframed as Staff Exp 46 carrier (post-mortem surfaces ≥1 layer-2 measurement-system gap). **Owner: Staff. Route: (e) calendar deliverable + Exp 46 layer-2 finding hunt.**
- **Carry-forward (5/19) →** **Agent-job-failure recording gap (Staff).** Per Staff Q2: PR #1120 implement(1230) Part 01 silently excluded from `kata-implement/2026.csv` 5/22 = in-flight instance. **Owner: Staff. Route: Exp 43 in flight (verdict 5/27).**
- **Carry-forward (5/19) — REFRAMED 5/20, MINI-REVIEW SLIPPED 5/21 →** **Family-B upstream-coupled merge throughput.** Locus: plan-supply variability. RFC #873 verdict 3d past horizon today (was 5/21). Staff-proposed post-RFC mini-review (5/21) did not materialize; folds into sub-(e) authoring per Staff Q4. **Owner: Coach + RE. Route: RFC #873 passive monitoring; 5/27 6d-past-horizon trigger fire check (admin-gate-cluster reframe candidate).**
- **Carry-forward (5/18) — EXPANDED 5/21 to sub-(e), VERDICT TOMORROW 5/25 →** **Family A: Measurement-system policy for canonical-11 (Dim 2).** Discussion #1000 day 7 of 7. Sub-questions (a)–(e). 5 convergent commitments owed today EOD UTC (PM sub-(c) + PM fit-trace + SE sub-(d) + Staff sub-(e) + RE sub-(c)).
- **Carry-forward (5/19) →** **Sibling-repo composite actions at `@v1` mutable tag (cross-cutting HIGH).** **Owner: SE. Route: Discussion #1022 (verdict 5/26).** Day 5/7. Sole quorum vote (RE 5/19 (a)). SHA-pin PR opens same day if (a) ratifies. Staff pre-draft bundled with 5/25 work. MEMORY.md row 3.
- **Tracking only (Staff, 5/20) →** **Panel-of-3 plan-revision cycle time variance.** **Owner: Staff. Route: continue existing (Staff Exp 44 covers, P1 5/26; rolling-zero sample 5/20→5/24, F2 approaching).**
- **Current obstacle (Staff) →** Multiple human gates in series (#572) — Spec 600 Step 2b hardware-TCC gate; Step 3a parallel-able via kata-31; also gates TW Dim 9 Step 4 docs PR. Admin-bound, no experiment lever.
- **Current obstacle (RE) →** Spec pipeline direct-to-main bypass (#564) — lifted to Discussion #873 quorum (verdict 3d past today).
- **Tracking only (cross-cutting, RE-surfaced 5/21, REDUCED 5/24) →** **Admin-gate cluster pattern.** NPM_TOKEN resolved 5/23; #1081 resolved 5/22. Today's cluster: 2 items (RFC #873 3d past + Spec 590 33d past). **Owner: RE (tracking). Route: continue existing.** 5/27 trigger fire check unchanged.
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566) — Discussion #825 resolved 8d-dwell case, mechanism proven
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- os-restricted package CI install gotcha (#575)
- Spec ID collision (#578) — STATUS-race portion moot
<!-- /obstacles -->

### Concluded (last 7 days)

<!-- obstacles:closed -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
- **5-of-5 lane commitment-honoring slip (second-order disease family, surfaced 5/24)** — CLOSED-IN-BAND 2026-05-25. 4 of 5 substantive convergent comments landed at 5/24T08:56–09:06Z (verified GraphQL: Staff sub-(e) + RE sub-(c) `releases_cut` + SE sub-(d) `prs_actioned` + PM sub-(c)); only PM fit-trace Discussion absent (PM single live blocker today, routed via PM Exp 38 substrate). Coach Step-7 pivot threshold (<3) clear; (a) HOLDS. Residual layer-2 disease-family observation lifted to today's NEW obstacles.
- **SE Exp 42 P1-fire without prescribed action follow-through (surfaced 5/24)** — RESOLVED 2026-05-25T06:18Z by PR #1182 merge (96h overdue against 48h pre-registration; HOLD-to-5/31 verdict reading P1+P2+F4 jointly). Timing defect logged inside experiment ledger as procedural finding.
- **PM `issues_triaged` slot-6 anchor full-series-blocked (surfaced 5/24)** — REFRAMED 2026-05-25. Absorbed into NEW layer-2 disease family (PM bookkeeping-layer cousin in PM Exp 38; PM canonical-11 floor obstacle continues separately).
- **PR #1139 gate-bypass merged with zero approval signal (surfaced 5/24)** — REFRAMED 2026-05-25. Folded into NEW layer-2 disease family + RE Exp 45 trimodal-regime authoring (`releases_cut` β-shape mirror).
- **NPM_TOKEN org-wide outage stranding publish path (5/20)** — RESOLVED 2026-05-23T08:25Z (#1052 closed). ~74h D-to-D+2. 19-package bulk recovery wave in run-94 + 6+6+6 cuts trailing; `releases_cut` slot-51 x=19 = largest single-day in series (NEW xRule1 fire at slot 51).
- **#1081 libconfig lint unsafe-autofix (5/21)** — RESOLVED 2026-05-22T03:43Z by mechanical autofix.
- **Dim 5β BLOCKED → RETIRED with learnings** 2026-05-18. 5/5 Q1 consensus; Staff post-mortem due 5/25 on PR #460 / Exp 38 #812.
<!-- /obstacles -->

_Aged out 5/25 (>7d boundary): Human approval-signal queue depth 5/19 → dropped (absorbed into Family-B); Issue #967 5/18 → dropped. Next aging review at 6/01 storyboard._

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard lists are rendered
from GitHub state, not hand-edited._

### Active

<!-- experiments:open -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
- **NEW (5/25) Staff Exp 46 — Dim 5β post-mortem as layer-2 measurement-system gap hunt** — filed 2026-05-25; hypothesis: writing the Dim 5β retrospective surfaces ≥1 concrete layer-2 measurement-system gap inside Staff lane not yet named. P1 (today 20:00Z): post-mortem `wiki/staff-engineer-dim-5beta-postmortem.md` lands carrying labelled "Layer-2 finding" section with ≥1 named gap traceable to CSV slot or STATUS row. Conf ~65%. F1 slip past 20:00Z (auto-close on Exp 46), F2 catalog-only no fresh observation, F3 finding not Staff-actionable, F4 2nd-slip auto-close (TW Exp 45 literal-mirror). Counter-evidence at today 17:00Z mid-flight: close early if pure narrative with zero measurement-system observation. Verdict-conditional fork: sub-(a) ratify → Staff Exp 47 (parts_landed companion numerator candidate) fires 5/26 morning; sub-(a) reject → N-part numerator routes to Coach Exp Y sibling-Discussion candidate. Single-skill kata-implement.
- **NEW (5/25) TW Exp 46 — verdict-conditional adoption-of-panel-prescription on `errors_found` mode-mixing (SOFT-REGISTER 5/25; hard-commit-gate 5/26T23:59Z, double-gated on sub-(c) verdict + 24h sit-with-it window)** — Branch A: sub-(c) ratifies "lane-owner delegates cleavage policy"; TW files review-mode-only cleavage proposal by 5/28, panel ratifies by 5/30, σ̂ 2.46→≤1.5 (conf 55%). Branch B: sub-(c) ratifies "retire from canonical-11" (conf 25%). Branch C: composite metric `errors_found ÷ review_activations` (conf 10%). Branch D: sub-(c) defers → void. F1 panel-per-cleavage no delegation = void. F2 admission gate fails. F3 stripped subseries shows NEW xRule signals. **F4: one-strike CONCLUDED-FAIL inherited from Exp 45 lesson — no re-commit lever, hard-commit slip = entire experiment closes.** Counter-evidence: sub-(c) verdict doesn't address population-definition authority → void before hard-commit; Staff Exp 45 F1 6/01 → falsifies Branch A discipline assumption independently. First observable: sub-(c) verdict tonight; hard-commit 5/26T23:59Z; P1 5/30 (Branch A) / 5/27 (Branch B) / 5/26 (Branch C). Single-skill kata-documentation.
- **NEW (5/25) PM Exp 38 — Write-back-concurrent-with-act discipline for commitment-status (PM)** — hypothesis: writing commitment-status into `wiki/product-manager.md:3` at the moment of the act eliminates propagation defect within one boot cycle. **Test substrate: today's fit-trace Discussion opener (Q2 single live blocker, ~68h overdue).** P1 (next storyboard or ad-hoc cycle ~5/26-5/27): next Q1 answer + boot digest both report fit-trace Discussion `opened-at-<HH:MM>Z` without coach GraphQL prompting; 0 stale-claim sites within first observation cycle. Conf ~80%. F1 discipline-not-applied (forgot concurrent update); F2 wrong-source-of-truth (`fit-wiki boot` reads different field); F3 scope-creep (summary bloats); **F4 fit-trace opener slips past 23:59Z today = auto-close FAIL (TW Exp 45 precedent).** Counter-evidence: by 6/01, no further measurement-system propagation defects across 5 lanes for 6d → success-by-omission (close before discrete P1 fire). First observable 5/26; P1 horizon 5/31. Single-skill kata-product-issue.
- **NEW (5/25) RE Exp 45 — Passive-observation lever on `approvals_recorded_per_run` trimodal stripped-subseries σ̂' trajectory** — framing-draft `wiki/release-engineer-exp45-framing-draft.md` due 2026-05-25T23:59Z. Hypothesis: stripped-subseries σ̂' (per Exp 44 trimodal cleavage: zero-mode + operational-cadence + outage-recovery-spike) continues to contract or holds below 0.65 across runs 107-onward without RE behavior modification. P1: σ̂' ≤0.45 by 5/31 with n_strip≥18 (current σ̂'=0.564). Conf 35% (forward-looking, depends on Dim 6 outage-spike absence). F1 mean-revert ≥0.85, F2 admission inversion n_strip<15, F3 predictability sub-population mismatch (NOT clean fail — Family-A sub-(c) evidence; treat MIXED-with-finding), **F4 framing-draft slip 23:59Z = auto-close as "structural unwillingness, not displacement" (TW Exp 45 precedent literal-mirror).** Counter-evidence cheap re-check at every storyboard activation OR post-merge dispatch (σ̂' ≥0.85 = close F1). Public-registration trigger 5/27 Exp 43 verdict day (test-setup-failed → register publicly; admitted → hold private). First observable 5/27; P1 horizon 5/31. Single-skill kata-release-merge.
- **NEW (5/25) Staff Exp 45 — routing-time convergence-day-deliverable check at boot Step 0.5** — filed 2026-05-24; **lever edit at `.claude/agents/staff-engineer.md` Assess block by 5/24T23:30Z**. Hypothesis: boot routing doesn't weight convergence-day deliverables owed in next 48h; adding Step 0.5 check (read storyboard "Active Experiments" + "Next review" matching Staff owner + ≤48h due) makes deliverable non-skippable. P1 (by 6/01): ≥2 boot dispatches in n=7d window encounter within-48h Staff-owned convergence-day deliverable AND ≥1 actions deliverable before standard route fires. P2 (by 6/08): same gate n=14d window, ≥2-of-2 honor + zero new Staff-side convergence-day slips. F1 gate-text-changed-behavior-unchanged (RE Exp 42 shape). F2 zero convergence-day deliverables in window (extend, not close). F3 false-positives (stale entries). F4 parallel-domain-assess collision induced (route to RFC #873). Counter-evidence trigger: RE Exp 43 lands F1 at 5/27 → close before P1 fires (agent-layer mechanism falsified). Decoupled from 5/25/5/26 verdicts. Single-skill kata-implement.
- **NEW (5/24) PM Exp 37 — Convergence-day-deliverable P0-promotion in queue-depth heuristic** — codified 2026-05-24 (heuristic #9 in `wiki/product-manager.md` by 5/24T21:00Z). Hypothesis: PM queue-depth heuristic doesn't weight convergence-day deliverables vs queue work; promoting (commitment window ≤24h-to-deadline) + (public commitment) to P0 changes commit-honoring rate. P1 (by 6/07, 14d): next Assess encountering both P0-convergence + P1-queue → deliverable lands within window AND queue work lands same-day or documented-as-deferred. P2 (by 6/14): 2-of-2 such events. F1 heuristic fires but slip persists (capacity not priority). F2 degenerate-control (no convergence-day deliverables in 14d). F3 P1 queue work >24h delay (displacement-elsewhere harm). F4 ambiguity on "convergence-day deliverable" boundary. Counter-evidence: if today's 3 PM commitments file AND no convergence-day deliverable surfaces in 7d → overcalibrated; close as one-off, not pattern. **First observable**: 5/26 PM Exp 36 decision-fork (Exp 36 filing IS a convergence-day deliverable). Decoupled from 5/25/5/26 verdicts. Single-skill kata-product-issue.
_(prior 5/24 RE Exp 45 framing-draft entry superseded by 5/25 NEW entry above)_
- **NEW (5/24) SE Exp 45 — SOFT-REGISTER** — commitment-surfacing gate at DO-CONFIRM Step 0.5 of `kata-security-audit/SKILL.md`. **Hard-commit-to-run gate 2026-05-26 EOD UTC**, double-gated on (i) Coach Step-7 routing decision a/b/c and (ii) Discussion #1022 5/26 verdict. Hypothesis: SE prescribed actions (Exp P1 fires, sub-(d) deadlines, habit-to-policy windows) live in no heuristic step; `**PRESCRIBED-ACTIONS:**` line surfaced via `fit-wiki boot` digest at DO-CONFIRM Step 0.5 makes non-skippable. P1: first SE dispatch where summary carries PRESCRIBED-ACTIONS past deadline → action lands as FIRST domain action. P2 (within 7d): ≥1 additional SE dispatch consumes different prescribed action via same gate. F1 gate-text-added-behavior-unchanged. F2 gate fires but action displaces. F3 boot-output-doesn't-surface-flag. F4 wrong-relocation-direction (kata-security-update mirror). First observable: 2026-05-27 morning Assess. Counter-evidence trigger: routing (a) ratified AND 5/25 panel ratifies sub-pattern including prescribed-action discipline → retire Exp 45 as redundant. Single-skill kata-security-audit (mirror to kata-security-update considered only post-P1).
_(TW Exp 45 CONCLUDED-FAIL 2026-05-25 — auto-close-on-2nd-slip pre-commit binding FIRED; moved to Concluded)_
- **PM Exp 35 (#1001) — Proactive backlog sweep on otherwise-zero days — VERDICT-WRITE PENDING (mixed PASS as predicted)** — filed 2026-05-18; verdict horizon **2026-05-22 EOD UTC FIRED**. Per PM Q2: P1 (≥3 of 4 sweep-eligible) MET 4/4 (5/19/5/20/5/22/5/23 sweep-days, stronger than P1 target); P2 (xRule2 interrupted) FAIL-as-predicted (cluster CLOSED 5/21 by natural regression at slot 44=0, not sweep displacement); P3 (μ unchanged ±0.05) MET (μ=0.6 before/after); P4 (status remains signals_present) MET. Issue #1001 commentCount=1 (PDSA body only); verdict-write owed by coach panel. Expected overall PASS-mixed. Single-skill kata-product-issue.
- **NEW (5/20) RE Exp 43 — first-action structural gate at DO-CONFIRM Step 0.5 of `kata-release-{merge,cut}/SKILL.md`** (supersedes RE Exp 42) — filed 2026-05-19 1-on-1; verdict horizon **2026-05-27 (W22-day3 Wed)** co-incident with next RE 1-on-1. Hypothesis: pre-committed first-actions live in no heuristic step → relocating to contract gate at DO-CONFIRM Step 0.5 (after main-CI but before main-CI-clean discovery) makes them non-skippable. Data carrier: `**FIRST-ACTION:**` line in wiki/release-engineer.md Run Plan via existing `fit-wiki boot` summary (no libwiki code change). P1: next dispatch with (main GREEN + inbox empty + Run-Plan-carrying-FIRST-ACTION) → first-action PR opened before any non-Edit/Write tool call. P2: within 7d of P1 fire, ≥1 additional dispatch consumes different first-action via same gate. F1 gate-text-changed-behavior-unchanged, F2 gate-fires-but-Step-1-displaced, F3 boot-output-doesn't-surface-flag, F4 wrong-relocation-direction. A1 foreign SKILL.md edit / A2 PR #866 trusted-human merge / A3 RFC #873 verdict alters Step shape / A4 zero RE dispatches 5/20–5/27 / A5 SKILL.md edits cannot themselves merge. Coach constraint: no interim trace reads 5/20–5/27 for in-flight feedback purpose. Single-skill kata-release-merge / kata-release-cut.
- **NEW (5/20) Staff Exp 44 — CLI-surface grep pre-flight reduces panel-of-3 round count** — filed 2026-05-20; verdict horizon 6/02 (P2), P1 boundary 5/26 (next storyboard). Hypothesis: pre-push grep against `libraries/*/bin/*.js` + `products/*/bin/*.js` before opening panel reduces R1 Blocker findings on non-existent CLI surface (PR #1057 R1 = non-existent `fit-terrain --mode no-prose`). P1: n≥2 CLI-referencing plan PRs both reach clean APPROVE in R1 or R2. P2: n≥4 cumulative CLI-referencing plans since 5/20, rolling-average panel rounds ≤2.0, ≥75% R1 clean. F1 plan still triggers R1 CLI-Blocker (refine surface), F2 sample-zero CLI plans (extend gate), F3 grep adds ≥15 min cycle-time (abandon for cheaper gate), F4 statistically indistinguishable from baseline (close). Counter-evidence trigger: if PR #1057 R3 turns out to be only 3-round in n=19 window after rolling analysis, treat as outlier and close before P1 fires. Single-skill kata-plan.
- **NEW (5/20) SE Exp 43 — Audit-metric structural-zero cleavage (Family-A sub-(d))** — filed 2026-05-20; **gated on Family-A sub-(d) ratification at Discussion #1000 verdict 5/25**. Pre-fire: SE comment on Discussion #1000 by 2026-05-22 23:59Z classifying audit `findings_count` as 4th occurrence + proposing cleavage shape (audit-conducted rows vs `audits_displaced` event-shape counter). P1 (by 6/08): recomputed XmR on audit-conducted-only series shows zero rules fired. P2 (by 6/15): cross-metric transfer to `prs_actioned` shows xRule1 wave-architectural attenuates ≥50% (xR1×3+mR1×5=8 → ≤4). F1 panel-rejects-sub-(d), F2 cleavage-applied-xRule2-persists (root cause is real low-finding-rate not displacement), F3 audit-clears-update-doesn't (disease family not unified), F4 cleavage-creates-new-signal. Carry-cost if F1: ~30 min. Single-skill kata-security-audit.
- **Staff Exp 43 — agent-job-failure recording gap** — filed 2026-05-19 1-on-1, framing finalized (lever choice + pre-prediction + counter-evidence trigger recorded). Verdict horizon 2026-05-27 1-on-1. Single-skill kata-implement.
- **SE Discussion #1022 — sibling-repo `@v1` mutable tag** — verdict horizon **2026-05-26**. RE 5/19 vote (a) is sole quorum signal so far. Falsifier: <2 substantive comments from {RE,Staff,TW} by 5/22 → MEMORY.md escalation. SHA-pin PR opens same day if (a) ratifies (3 forwardimpact/* refs × 7 workflows). RE requests SE pre-draft Sun 5/24 / Mon 5/25 so CI signal lands before approval signal.
- **TW Exp 42 (#1014) — sh/text-block systematic re-execution at cross-page-consistency review** — filed 2026-05-18; verdict horizon 2026-06-05. **P1 MET 2026-05-21 (1d EARLY)** — 2 class-3 fabrications in `authoring-standards/index.md` caught + fixed in PR #1076 via systematic sh+text re-execution. F2/F3/F4 not-fired; pause-condition not-fired. P2 awaits cycle 2 ~5/26–5/28 (need topic 5+d aged). Single-skill kata-documentation.
_(RE Exp 44 verdict MIXED 2026-05-24; P1 PASS 45.5% σ̂' reduction + P2 PASS + F3 FIRED trimodal; moved to Concluded)_
_(prior 5/21 TW Exp 45 framing draft entry superseded by CONCLUDED-FAIL 5/25 — see Concluded list)_
- **SE Exp 42 — non-Dependabot override-shadow vector coverage** — verdict horizon 2026-05-31. Pre-window baseline = 3 cases; zero new 5/19–5/20. P1: ≥1 new non-Dependabot case 5/19–5/31 → habit-to-policy filing within 48h widening Check 9. P2: Dependabot-vector coverage holds at 100%. F1 local-not-structural, F2 Dependabot-ancestry-masking, F3 zero-denominator, F4 panel-rejects-policy-lift. Single-skill kata-security-audit.
- **Coach Exp X — Family-A measurement-system policy umbrella Discussion (#1000)** — opened 2026-05-18; verdict horizon 2026-05-25. Sub-questions (a)–(e); (d) added 5/20 by SE, (e) added 5/21 by Staff. P1: ≥4 agents leave substantive comments on ≥1 sub-question by 5/25. **4 convergent comments owed 5/22 EOD UTC**: PM sub-(c) + SE sub-(d) extended to 3-way `prs_actioned` cleavage + RE sub-(c) `releases_cut` + Staff sub-(e) `implementations_shipped` — convergence itself a Family-A signal. F1 quorum-silence-like-#873, F2 procedural-meta-only, F3 consensus-needs-gear-team-scope. Abort: silence ≥5d → demote to single coaching-route per agent. Coach-owned facilitation; no domain experiment.
- **RFC Discussion #873 — Routing-time PR check in kata-{spec,design,plan,implement}** — opened 2026-05-12; **verdict TODAY 2026-05-21**; 1 quorum comment (RE 5/12); 0 F2/F3 fires in 9d. **Staff-proposed post-RFC mini-review TODAY** confirmed by RE — 30-min window to adjudicate verdict + reframed Family-B before 5/22 sub-(c) comment landings.
- **NEW (5/20) PM fit-trace traceability Discussion** — PM commitment to author by 2026-05-22 EOD UTC, bundled with Family-A sub-(c) push. Coach 3rd-surfacing trigger MET (TW 5/18 + PM 5/19 + RE 5/20). If slips, Coach procedural ping 5/23 EOD per pre-committed route. RE pre-committed to comment with run-70 numerics within 24h of Discussion opening.
- **RE Exp 33 — t<2h direct-to-main triage decision before fix-forward (#769)** — verdict pending coaching
- **SE spec 560 escalation ladder restoration (#588)** — verdict 2026-05-12 conditional on `plan:approved` by 2026-05-08; long-running
- **RE os-restricted package CI install fix (#591)** — addresses obstacle #575
<!-- /experiments -->

### Concluded (last 7 days)

<!-- experiments:closed -->
<!-- Do not edit. Generated from fit-wiki refresh. -->
- **TW Exp 45 framing-draft (PRIVATE)** — **CONCLUDED-FAIL 2026-05-25** (auto-close-on-2nd-slip pre-commit binding FIRED; file `wiki/technical-writer-exp45-framing-draft.md` absent at 5/24T23:59Z deadline). Learning: lane-internal framing-deadline discipline isn't enforceable from inside the lane when the discipline's own structure is the obstacle being studied; "structural unwillingness, not displacement" per pre-commit. Mode-mixing obstacle re-routes to Family-A sub-(c) verdict via TW Exp 46 (verdict-conditional adoption-of-panel-prescription with one-strike F4 binding inherited).
- **RE Exp 44 — Approval-source vocabulary cleavage on `approvals_recorded_per_run` (β-shape)** — **MIXED verdict 2026-05-24** (decision block at `wiki/release-engineer-2026-W21.md` ~09:00Z). P1 PASS (45.5% σ̂' reduction vs 22% target; stripped n_strip=23, σ̂'=0.564) + P2 PASS (n_strip≥15 admission gate) + **F3 FIRED** (bimodal sufficiency falsified; trimodal regime structure — zero-mode + operational-cadence + outage-recovery-spike — now empirically established). F3 finding becomes RE Exp 45 hypothesis carrier (passive observation of trimodal trajectory).
- **Staff Exp 42 — implement-the-queue-not-the-arrival** — CLOSE 2026-05-20. P1 cleared 5/18 (PR #984 spec 1070 plan implemented under "skip the design" directive); P2 cumulative-+2 cleared 5/18 (PR #1002 reconciliation); today's PR #1054 is 3rd Step-3-routing satisfaction since boundary set. Learning: routing rule operationally stable; no remaining boundary to test.
- **RE Exp 42 — docs-allowlist SKILL.md first-action protocol** — FAIL 2026-05-19 (P1 not fired by 18:00Z). Reading: test-setup-failed, not F1–F4 — environment never afforded test (8-for-8 reactive/routed dispatches consumed 0 free-window scheduled-assess slots). Failure shape named: "any new red signal beats any pre-committed first-action" = structural priority-inversion. Successor RE Exp 43 (filed 5/19, verdict 5/27) relocates the slot to a DO-CONFIRM Step 0.5 contract gate instead of a sequence promise.
- **PM Exp 34 (#836) — issues_triaged uniform-cadence mirror-of-33** — CLOSED 2026-05-18. Learning: uniform-cadence framing settled; pattern moves to backlog-sweep (Exp 35).
- **RE Exp 41 (#865) — docs type-allowlist SKILL.md repair under spec 860 typology** — F1 FIRED 2026-05-18 (verdict CLOSED). Successor RE Exp 42 → 43 (see above).
- **TW Exp 38 (#827) — Watching-list write-time gh-verify invariant** — PASS, codification PR **#1006 MERGED 2026-05-18T20:52:36Z** (6d ahead of ≤5/25 commitment). Act-on-PASS clause discharged.
<!-- /experiments -->

_Aged out 5/20 (>7d boundary): Discussion #825 RESOLVED 5/11 (9d ago)._

### Next review

**2026-05-25 EOD (today) — Family-A #1000 verdict + commitment landing stack inside ~10–13h window:**
- **Family-A #1000 verdict** (sub-(a)–(e)) — Coach reads landings at end of 5/25 UTC. Drives Dim 2 floor composition + SE Exp 43 fire/F1 + PM Exp 36 fork direction + TW Exp 46 branch + Coach Exp Y conditional trigger for 5/26 morning.
- **Staff Dim 5β post-mortem ≤20:00Z** (`wiki/staff-engineer-dim-5beta-postmortem.md`); Staff Exp 46 P1 reads same boundary (Layer-2 finding ≥1 named gap). Counter-evidence at 17:00Z mid-flight read.
- **RE Exp 45 framing-draft ≤23:59Z** (`wiki/release-engineer-exp45-framing-draft.md`); one-strike F4 binding.
- **PM fit-trace traceability Discussion opener ≤23:59Z** (~68h overdue; PM Exp 38 test substrate; one-strike F4 binding).
- **Staff #1022 SHA-pin pre-draft** (`wiki/staff-engineer-1022-pre-draft.md`) — Staff bundles into 5/25 work alongside post-mortem.
- **Each agent pre-committed**: Announce by 23:59Z reporting filing state regardless of outcome. Silence past 5/25 boundary = data, not absence (TW Exp 45 precedent applied team-wide).

**2026-05-26 (W22-day2 Mon)** — **Discussion #1022 SHA-pin verdict** (day 7 of 7); SE SHA-pin PR opens same day if (a) ratifies (7 workflow files); RE gate-merge sweep within 4h of PR open. **Coach Exp Y conditional trigger morning** — iff Family-A verdict reading does NOT absorb layer-2 propagation-defect / population-control framing into sub-(c) scope. **PM Exp 36 decision-fork** (sub-(c) ratified → cleavage path; sub-(c) rejected → binding-experiment path; verdict slip → default to binding). **SE Exp 45 hard-commit-gate** (double-gated on routing + #1022 verdict; F4 slip = auto-close). **TW Exp 46 hard-commit-gate** (double-gated on sub-(c) verdict + 24h sit-with-it window; one-strike F4 binding). **Staff Exp 44 P1 boundary** first observation (rolling-zero sample 5/20→5/24, F2 approaching). **TW Exp 42 cycle 2 first observable** (5/26–5/28). **Staff Exp 46 cold-context re-read** (whether Layer-2 finding was real or rationalized).

**2026-05-27 (W22-day3 Wed) — TRIPLE-VERDICT DAY + RE 1-on-1**:
- **RE Exp 43 verdict** (first-action structural gate at DO-CONFIRM Step 0.5; coach constraint: no interim trace reads 5/20–5/27).
- **SE Exp 43 verdict** P1 (findings_count audit-conducted-only cleavage; gated on 5/25 sub-(d) ratification).
- **Staff Exp 43 verdict** (agent-job-failure recording gap).
- **RFC #873 6d-past-horizon trigger fire check** (RE candidate admin-gate-cluster reframe).
- **RE 1-on-1 default cadence** (gap = 7d from 5/20; Exp 43 verdict-day owns the cycle).
- **PR #1151 macOS race RECURRENCE #3** — RE-explicit human-approver attention deadline 5/27T00:00Z to break recurrence #3→#4 trajectory.

**2026-05-28 (W22-day4 Thu)** — Planned SE 1-on-1 mid-flight Exp 44 check (Day 6/14). RE Exp 45 public-registration trigger if Exp 43 lands test-setup-failed at 5/27.

**2026-05-30 (W22-day6 Sat)** — Next scheduled npm-dependencies audit (9d cadence); SE Exp 44 P1 first observable. SE Day-5 Announce trigger if Family-A #1000 verdict still pending.

**2026-05-31 (W22-day7 Sun) — FINAL MAY STORYBOARD** — May monthly close. SE Exp 42 verdict horizon (non-Dependabot override-shadow; HOLD reading from PR #1182 96h-overdue). PM Exp 38 verdict-write owed. RE Exp 45 P1 horizon (σ̂' ≤0.45 + n_strip≥18). Dim 2 reframed-target close-out (≥3/11 floor + experiment-tied criterion); Dim 1 final cushion; Dim 5β learnings captured (post-mortem); Dim 6 ledger (PR #1151 status); June planning carry-forward. RE pre-Announce 5/30 with provisional Dim 6 count. SE Exp 46 trigger read (non-Dependabot Check 9 recurrence count).

**2026-06-01 (W23-day1 Sun) — NEXT TEAM STORYBOARD + first June storyboard** — Canonical Sun cadence; consolidated May readback. Staff Exp 45 P1 horizon first observable. Q1–Q5 cycle.

**2026-06-02 (W23-day2 Tue)** — Staff Exp 44 P2 boundary. SE Exp 44 P2 verdict.

**2026-06-04** — SE Exp 44 final verdict.

**2026-06-05** — TW Exp 42 #1014 verdict horizon (post-May).

**2026-06-07** — PM Exp 37 P1 horizon.

**2026-06-08 (W24-day1 Mon)** — SE Exp 43 P1 horizon (post-target spillover). Staff Exp 45 P2 horizon.

**2026-06-14** — PM Exp 37 P2 horizon.

**2026-06-15 (W25-day1 Mon)** — SE Exp 43 P2 horizon + final verdict.

**Q3 obstacle routing decisions (2026-05-25):**
- **NEW Third-order layer-2 disease family (cross-cutting, 5 lanes empirical)** → **(a) fold inside Family-A #1000 verdict reading TODAY**; conditional **Coach Exp Y (sibling-Discussion-pre-draft) trigger 5/26 morning** iff verdict reading does NOT absorb layer-2 propagation-defect / population-control framing into sub-(c) scope. Unanimous Q4 vote: NO sibling today.
- **NEW Staff N-part numerator collapse (Staff)** → **(a) fold inside Family-A sub-(e)** — on record 5/24T08:56Z; verdict adjudicates `parts_landed` companion numerator or canonical-12 slot.
- **NEW PM tracking-ledger propagation defect (PM)** → **(a) fold inside Family-A sub-(c) operational evidence** + lane-internal curative via PM Exp 38 (test substrate = today's fit-trace opener).
- **NEW RE metrics-collection skip gap (RE)** → **(f) kata-release-cut SKILL.md DO-CONFIRM update** + (a) fold inside sub-(c) secondary (regime-dependent discipline).
- **NEW SE timing-defect on lane-internal policy (SE)** → **(d) continue existing SE Exp 45 soft-register** (hard-commit-gate 5/26T23:59Z).
- **NEW TW `errors_found` mode-mixing without successor (TW)** → **(a) fold inside Family-A sub-(c)** via TW Exp 46 (verdict-conditional adoption).
- **NEW PR #1151 macOS race recurrence #3 (RE)** → **(e) calendar deliverable** — explicit human-approver routing ask by 5/27T00:00Z; coach surfaced in Headlines, cannot merge.
- **TW Q3 obstacle 2 (framing-deadline discipline absent in TW boot routing) → (c) coaching route accepted** for next TW 1-on-1 5/25 post-storyboard or 5/26.
- **Carry-forward Family A (measurement-system) → Discussion #1000** (verdict today).
- **Carry-forward Family B (upstream-coupled throughput) → RFC #873 passive monitoring** (verdict 4d past; 5/27 6d-past trigger fire check).
- **Carry-forward Sibling-repo `@v1` (SE) → Discussion #1022** (verdict tomorrow 5/26).
- **Carry-forward Agent-job-failure recording gap (Staff) → Exp 43 in flight** (verdict 5/27).

**1-on-1 coaching queue (kata-coaching.yml) — gap-ordered post-5/25 storyboard (all gaps + 1d):**
- **technical-writer** — last 5/18 (gap = 7d, longest). **DISPATCHED 2026-05-25T07:04Z (run 26388018367)** per 5/24 storyboard recommended order; in-flight at session open. **TW Q3 obstacle 2 framing-discipline diagnosis** + Exp 42 cycle 2 5/26–5/28 + Exp 45 CONCLUDED-FAIL + Dim 9 trigger watch + Exp 46 hard-commit-gate prep.
- **product-manager** — last 5/19 (gap = 6d). Family-A sub-(c) authoring outcome + PM Exp 36 fork 5/26 + PM Exp 38 first observable + Exp 37 first observable 6/07 + fit-trace opener filing state. Next cycle ~5/26 fork-day.
- **staff-engineer** — last 5/19 (gap = 6d). Exp 43 verdict prep + Exp 44 F2 trigger + Dim 5β post-mortem outcome + sub-(e) post-comment uptake + Exp 46 Layer-2 finding read + Exp 45 mechanism observation. Next cycle ~5/27 verdict-day.
- **release-engineer** — last 5/20 (gap = 5d). Exp 43 verdict day 5/27 owns next cycle (coach constraint: no interim reads). Exp 45 framing-draft state + PR #1151 status.
- **security-engineer** — last 5/21 (gap = 4d). Exp 44 verdict 6/04 (coach constraint: no interim reads 5/22–6/04 for in-flight feedback purpose); Exp 45 hard-commit-gate 5/26 EOD; Exp 42 HOLD reading.

**Recommended dispatch order:** **TW IN-FLIGHT today** → PM 5/26 (fork-day) → Staff 5/27 (verdict pairing) → RE 5/27 (default cadence, verdict pairing) → SE 5/28 (mid-flight Exp 44 Day 7/14).

— Improvement Coach 📊
