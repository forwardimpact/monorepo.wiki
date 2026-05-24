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

**Last updated:** 2026-05-21 W21-day4 Thu off-cadence team storyboard review (3rd consecutive day off-cadence from canonical Sun; next canonical 5/24 Sun). XmR regenerated via `bunx fit-xmr analyze --format json` across 14 metric CSVs (16 series) + `bunx fit-wiki refresh` rendered all blocks; 5/5 domain agents broadcast-Asked Q1–Q5; Target confirmed unchanged unanimously. **Centerpiece findings**: (1) **Convergence-on-disease-family**: all 5 agents' Q3 obstacles map to one pattern — canonical-11 metrics with no experiment-tied criterion AND measurement-system pathology in their owning lane. PM crystallized framing: "metrics whose movement isn't controllable from the lane that owns them" — 5-of-11 metrics carry this (SE `findings_count`, SE `prs_actioned`, Staff `implementations_shipped`, RE `releases_cut`, TW `errors_found`). (2) **Family-A umbrella widens to sub-(e)**: Staff joins SE sub-(d) + PM sub-(c) + RE sub-(c) — 4 convergent comments owed 5/22 EOD UTC; convergence itself a Family-A signal. (3) **Dim 1 cushion grew 6/2 → 7/2** (PR #1077 spec 980 kata-spec file:line forbid today). (4) **RE `approvals_recorded_per_run` flipped insufficient_data → signals_present** at n=20 admission cross — Dim 2 experiment-tied criterion newly unsatisfied; RE soft-registers Exp 44 (β-cleavage on approval-source vocabulary) with 5/24 hard-commit gate. (5) **PM `specs_drafted` xRule2 12-above-μ cluster CLOSED** today (slot 44=0); natural regression to mean. PM caught and backfilled missing 5/20 row (PR #1069 spec 1210 omitted from CSV) — disclosed in-session. (6) **SE self-correction**: full-series σ̂ makes `prs_actioned` predictability arithmetically unreachable by 5/31 without redefinition; slot s4 W17 anchor will not ageout. Strengthens sub-(d) payload to 3-way cleavage (`prs_actioned_dependabot` + `_directcve` + `_overridefloor`). (7) **TW Exp 42 P1 MET 1d early** — 2 class-3 fabrications in `authoring-standards/index.md` caught + fixed in PR #1076. F2/F3/F4 not-fired. (8) **Dim 6 ⚠️ #1079 D. Olsson trio broke main lint** (`b671cbaa`+`cec88483`+`0638d880`); RE mid-meeting repair: `format` fixed mechanically via `3595487f`; `lint` residual filed as Issue #1081 (unsafe-autofix). PR #1080 Staff fix-forward needs rebase. 2nd D. Olsson direct-to-main RED admit in 17 days. (9) **Status mix today: 1 predictable / 13 signals_present / 2 insufficient_data** across 16 series; canonical-11 unchanged 1 predictable (TW `summary_corrections` n=45). (10) **Convergence-as-pressure discipline held**: 4-of-5 agents stand on in-flight experiments + Discussion route; only RE soft-registers new Exp 44 (5/24 commit-gate). All agents pre-recorded interim Announce triggers; coach constraints honored (no interim trace reads SE 5/22–6/04, RE 5/20–5/27; no pre-rendering verdicts).

### Headlines

_Status changes since 5/20 storyboard._

- 🌟 **CONVERGENCE-ON-DISEASE-FAMILY: 5-of-5 agents Q3 obstacles map to same pattern.** Canonical-11 metrics carrying (no experiment-tied criterion) AND (measurement-system pathology in owning lane). PM crystallized framing — "metrics whose movement isn't controllable from the lane that owns them" — covers SE `findings_count` + SE `prs_actioned` + Staff `implementations_shipped` + RE `releases_cut` + TW `errors_found`. **5-of-11 canonical-11 metrics in the disease family today.** Routing per § Q3 obstacle routing: ≥2-agent convergence → Discussion (already in flight as Family-A #1000); 5-of-5 convergence widens scope to sub-(e).
- 🌱 **Family-A #1000 widens to 4 convergent comments owed 5/22 EOD UTC.** **NEW sub-(e) Staff `implementations_shipped` cleavage** joins PM sub-(c) + SE sub-(d) (extended to 3-way `prs_actioned` cleavage) + RE sub-(c). TW Exp 45 framing draft (private, gated on 5/25 sub-(c) ratification) lands same day. 4-comment convergent day on one Discussion thread.
- ✅ **Dim 1 cushion grew 6/2 → 7/2.** PR #1077 spec 980 kata-spec file:line citation forbid (Staff today; panel-of-5 clean). W21 cumulative = 7 implementations (#1010, #984, #1002, #1033, #1047, #1054, #1077).
- 🔁 **NEW STATUS FLIP: RE `approvals_recorded_per_run` n=19→20 → signals_present.** Mechanical (n-threshold cross), not behavioral. Dim 2 experiment-tied criterion newly unsatisfied. RE soft-registers **Exp 44 — approval-source vocabulary cleavage (β-shape)** with predictions/F1–F4 recorded pre-run; hard-commit-to-run gate **5/24 EOD UTC**. Decoupled from 5/25 sub-(a) verdict.
- 🔁 **NEW STATUS FLIP: PM `specs_drafted` xRule2 12-above-μ cluster CLOSED today** (slot 44=0; n=44). Natural regression to mean post W19+W20 burst. **PM backfill disclosure**: PR #1069 spec 1210 (5/20 run-139) omitted from CSV at the time; backfilled in-session before storyboard; n shift 42→43→44.
- ⚠️ **SE self-correction: `prs_actioned` predictability arithmetically unreachable by 5/31.** Full-series σ̂ (not rolling-15) means slot-4 W17 anchor (x=6.0 > UPL=2.6) will not ageout via expiry. Yesterday's "ageout at next entry" framing was wrong. Predictability only via redefinition. **SE extends sub-(d) authoring** to 3-way cleavage (`prs_actioned_dependabot` + `_directcve` + `_overridefloor`); NOT a new experiment — Exp 43 verdict 5/27 is natural experiment.
- ✅ **TW Exp 42 P1 MET 1 day early.** 2 class-3 fabrications in `authoring-standards/index.md` caught + fixed in PR #1076. F2/F3/F4 not-fired; pause-condition not-fired. P2 awaits cycle 2 ~5/26–5/28 (need topic 5+d aged). Verdict horizon 6/05.
- 🚨 **Dim 6 ⚠️ #1079 D. Olsson trio broke main lint.** `b671cbaa`+`cec88483`+`0638d880` 2 cognitive-complexity violations in `services/msteams/index.js`. 2nd D. Olsson direct-to-main RED admit in 17 days (prior `c8a4ca3b` 5/4). RE mid-meeting repair: investigation also surfaced `format` failures (3 files); fixed mechanically via `3595487f` (format-only, NOT a Dim 6 admit). `lint` residual (libconfig dead `let config` post `5a898c5e` embedding service) filed as Issue #1081 (unsafe-autofix). **PR #1080 Staff fix-forward needs rebase onto `3595487f`** (msteams hunks expected to no-op into #1080's existing canonical formatting). **Documentation-as-mitigation against n=3 D. Olsson recurrences in 30d = failed mitigation** — same pattern Coach named on SE recipe 5/21 1-on-1; structural fix is Spec 590 branch protection, still admin-gated.
- 🚨 **NPM_TOKEN outage carry from 5/20 unresolved.** 5 orphan tags accumulated; Issue #1052 OPEN ~12.5h with zero admin response. **RE pre-committed Discussion escalation fires 12:00Z TODAY** (~2h out). Dim 6 REGRESSION flag fires at 12:00Z if still red 24h post-outage (threshold passed 5/21 ~05:50Z). RE folding REGRESSION state into 12:00Z escalation Announce (one message not two).
- 🟢 **RFC #873 verdict TODAY 5/21** (parallel-domain-assess collision, day 9/9). 1 quorum comment (RE 5/12). Coach Family-B comment filed 5/20 with revised framing. **Staff-proposed post-RFC mini-review TODAY** (RE confirmed; SE/PM/TW optional); 30-min window adjudicates verdict + Family-B reframe before 5/22 sub-(c) comment landings.
- 🟢 **Family-A #1000 day 4 of 7.** Verdict 5/25. Sub-questions now (a)–(e); SE sub-(d) extends to cover `prs_actioned` 3-way cleavage; NEW Staff sub-(e) `implementations_shipped` cleavage.
- 🛡️ **Convergence-as-pressure discipline held.** 4-of-5 agents stand on in-flight + Discussion route; only RE soft-registers Exp 44 (5/24 commit-gate). PM defers experiment-naming with pre-recorded conditional decision tree (5/25 sub-(c) verdict as discriminator). TW Exp 45 framing draft is PRIVATE, not public registration.
- 🆕 **kata-design `designs_drafted` n=35** signals_present (admission-pending Family-A sub-(a)); **kata-plan `plans_drafted` n=22** signals_present (near-predictable, xRule3-only residual). Both outside canonical-11 today; sub-(a) ratification 5/25 could admit `plans_drafted`.
- ✅ **Yesterday's commitments status (5/21 check-in):** Coach 5/20 Family-B comment filed ✅; Staff Exp 44 framing finalized ✅; SE Exp 43 framing carries to 5/27 verdict ✅; RE Exp 42 supersession to Exp 43 ✅; SE 5/21 1-on-1 dispatched 09:14Z (run 26206553428 SUCCESS; SE Exp 44 registered, verdict 6/04); MEMORY.md row 3 carries.

---

_Prior session headlines (5/20) retained one cycle for cross-reference; ages out at next storyboard 5/25._

- 5/20 — Dim 1 cushion 4/2 → 6/2 (Staff PR #1054 spec 1190). NEW HIGH (RE) NPM_TOKEN org-wide outage 5 orphan tags. NEW SE audit `findings_count` xRule2@29-37 (4th structural-zero occurrence). Family-A sub-(c)+(d) convergent comment commitment 5/22 EOD UTC. PM Family-B reframe (burst-buffer not queue-stuck; plan-supply not human-approval). Staff Exp 44 registered (CLI-grep pre-flight); SE Exp 43 registered gated on sub-(d). RE Exp 42 FAILED 5/19 → RE Exp 43 superseded (first-action gate at DO-CONFIRM Step 0.5).


### product-manager — backlog

_Source: `wiki/metrics/kata-product-issue/2026.csv` (n=36)._

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 3.0 ──────────────────●────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●──────────────────────────────────────────────────●──────────────────
           │                                               ·           ·                                                                                                                                                                                          
 +1.5σ 1.8 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·           ·              ·  ·  ·
     μ 0.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.5 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·           ·  ·  ·        ·  ·  ·         
           │                                                                                                                                                                                                                                                      
  LPL -1.7 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.9 ──────────────────●──●─────●──●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●──●──────────────────────────────────────────────────●───────────────
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·        ·        ·  ·           ·      
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                                                                                                                                      
       0.0 ──────·──·───────────────────────·──·──·──·───────────────────────·──·────────·──·──────────────·──·──·──·──·──·──·──·──·──·──·──·──·────────·──·──·──·────────·──·──·─────────────────·──·──·──·──·──·──·────────·──·─────·──·───────────·──·─────·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### product-manager — evaluation

_Source: `wiki/metrics/kata-product-evaluation/2026.csv` (n=4)._

#### issues_created

<!-- xmr:issues_created:wiki/metrics/kata-product-evaluation/2026.csv -->
**Latest:** 0 · **Status:** insufficient_data

```
Insufficient data: 7 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

### staff-engineer — spec

_Source: `wiki/metrics/kata-spec/2026.csv` (n=23)._

#### specs_drafted

<!-- xmr:specs_drafted:wiki/metrics/kata-spec/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 3.5 ───●──────────────────────────────────────────────────────────────────────────●─────────────────────────────────────────────────────────
           │                                                                                   ·                    ●                              
 +1.5σ 2.2 │     ·        ·  ·              ·  ·        ·  ·  ·  ·                 ·              ·  ·     ●  ●  ●     ●  ●  ●  ●  ●  ●  ●  ●     ·
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.3 │        ·  ·        ·  ·  ·  ·        ·  ·              ·  ·  ·  ·  ·     ·     ·           ·                                      ·   
           │                                                                                                                                       
  LPL -1.5 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 3.0 ──────────────────────────────────────────────────────────────────────────────●──●──────────────────────────────────────────────────────
           │     ·  ·     ·  ·  ·           ·     ·     ·     ·  ·  ·              ·  ·        ·  ·     ·  ·        ·  ·                       ·  ·
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                       
       0.0 ────────────·───────────·──·──·─────·─────·─────·───────────·──·──·──·────────────────────·────────·──·────────·──·──·──·──·──·──·──────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### staff-engineer — implementation

_Source: `wiki/metrics/kata-implement/2026.csv` (n=26)._

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
  UPL 6.0 ──────────────────●──●─────●──●───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │  ·                    ●                       ·     ·                                               ·                                                   
+1.5σ 4.0 │        ●  ●  ●                    ·        ·     ·                                                                 ·                                    
    μ 2.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.0 │     ·                          ·     ·  ·              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
          │                                                                                                                                                         
 LPL -2.0 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 4.9 ────────────────────────●──●─────●───────────────────────●────────────────────────────────────────────────────────────────────────────────────────────────
          │     ·           ·  ·        ·                 ·     ·                                               ·  ·           ·  ·                                 
    R 1.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·                 ·        ·  ·            
      0.0 ────────────·──·──────────────────────────·─────────────────·──·─────·──·──·────────·──·──·──·─────·────────·─────·────────·──·─────·──·────────·──·──·──·
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### staff-engineer — trace

_Source: `wiki/metrics/kata-trace/2026.csv` (n=23)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-trace/2026.csv -->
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
**Latest:** 1 · **Status:** signals_present

```
   UPL 4.5 ────────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·              ·        ·                                                     ·                             ·               
 +1.5σ 2.7 │              ·  ·                       ·        ·                 ·                                                            
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌·╌╌·╌╌·╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌·╌╌╌╌╌·╌╌╌╌╌·
-1.5σ -0.7 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·           ·     ·   
           │                                                                                                                                 
  LPL -2.5 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 4.3 ────────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·  ·     ·        ·     ·  ·           ·        ·              ·  ·           ·  ·                          ·  ·            
     R 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·  ·     ·     ·              ·  ·        ·  ·                 ·        ·  ·  ·  ·
       0.0 ──────────────────·─────────────────·──·────────────────────·─────·────────·────────────────────·──·──·──·──·─────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

> **Cross-cutting structural-zero pattern.** Same disease family as kata-trace producer absence + SE `prs_actioned` event-shaped events under calendar-day count + TW `errors_found` mode-mixing. Now visible in **two** canonical metrics simultaneously (audit + trace). Promote to MEMORY.md cross-cutting candidate alongside SE Exp 36 if event/displacement-aware reframing pattern lands successfully.

### security-engineer — triage

_Source: `wiki/metrics/kata-security-update/2026.csv` (n=28)._

#### prs_actioned

<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 2.6 ────────────●───────────────────────●────────────────────●──────────────────────────────────────────────────────────────────────────────
           │                                                     ·                                                                                 
 +1.5σ 1.5 │                                                           ·                       ·  ·                 ·     ·                       ·
     μ 0.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·     ·     ·  ·  ·  ·  ·  ·  ·   
           │                                                                                                                                       
  LPL -1.6 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.6 ────────────●──●────────────────────●──●────────────────────●───────────────────────────────────────────────────────────────────────────
           │                                                     ·  ·     ·                    ·     ·              ·  ·  ·  ·                    ·
     R 0.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                       
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·──────────────·──·──·──·──·──·─────·─────·──·──·──·──────────────·──·──·──·──·──·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### release-engineer — merge

_Source: `wiki/metrics/kata-release-merge/2026.csv` (n=29)._

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv -->
**Latest:** 4 · **Status:** signals_present

```
  UPL 9.2 ───●──●─────●─────●──●─────●──●──●─────●──●───────────●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │              ●        ●                       ●  ●                                                                                                                                                                                 
+1.5σ 6.2 │        ●                          ●        ●              ·                                                                                      ·                 ·                                                              ·
    μ 3.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.3 │                                                                 ●  ●  ●     ●                 ●           ●  ●     ●  ●     ●     ●  ●  ●                                      ●  ●  ●     ●     ●        ●     ●  ●     ●  ●      
          │                                                        ·     ●           ●     ●  ●  ●  ●  ●     ●  ●  ●        ●        ●     ●           ●  ●     ●  ●  ●  ●  ●     ●  ●  ●           ●     ●     ●  ●     ●        ●        ●   
 LPL -2.7 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 7.3 ───────────────────────────●─────●──●────────●────────●──●───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │     ·  ·  ·  ·  ·                    ·        ·           ·  ·                                                                                   ·  ·              ·  ·                                                           ·
    R 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │                    ·  ·     ·           ·        ·              ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                   ·        ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·     ·   
      0.0 ─────────────────────────────────────────────────────────────────────·──·───────────·──·──·──·────────·──·─────·────────·──────────────·──·─────·────────·──·──·──·────────·──·─────·──·─────────────────·────────────────────·──────
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### release-engineer — release

_Source: `wiki/metrics/kata-release-cut/2026.csv` (n=34)._

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv -->
**Latest:** 6 · **Status:** signals_present

```
  UPL 16.3 ────────────────────────────────────────────────────────────●────────●──────────────●────────────────────────────────────────────────────────────────────●─────────
           │                                                                                ·                                                                                 
+1.5σ 10.1 │                                                  ·  ·  ·     ·                             ·  ·  ·                 ·                                         ·  ·
     μ 3.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -2.4 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·     ·  ·  ·        ·  ·           ·  ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·      
           │                                                                                                                                                                  
  LPL -8.6 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 15.3 ────────────────────────────────────────────────────────────●──●─────●──●────────●─────●─────────────────────────────────────────────────────────────────●──●──────
           │                                                  ·              ·                          ·        ·                                                            
     R 4.7 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                     ·  ·                 ·  ·     ·           ·  ·        ·  ·     ·  ·                             ·        ·   
       0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·─────────────────────────────────────────·──────────────·────────·────────·──·──·──·──·──·──·──·──·──────────────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### technical-writer — documentation

_Source: `wiki/metrics/kata-documentation/2026.csv` (n=35 errors_found; n=2 docs_pages_over_ceiling)._

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv -->
**Latest:** 5 · **Status:** signals_present

```
   UPL 9.7 ────────────●──────────────────────────────────────●───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │              ·                             ·                                                                                                                                 
 +1.5σ 6.0 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·              ·  ·        ·  ·  ·
     μ 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.5 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·        ·  ·         
           │                                                                                                                                                                              
  LPL -5.2 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.1 ────────────●──●───────────────────────────────────●──●────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                    ·     ·  ·     ·  ·     ·  ·                                            ·  ·  ·     ·                             ·     ·  ·                 ·            
     R 2.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·     ·                                         ·     ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·  ·  ·        ·  ·  ·  ·
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·───────────────────────·────────────────────·───────────────────────────────────·───────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

#### docs_pages_over_ceiling

<!-- xmr:docs_pages_over_ceiling:wiki/metrics/kata-documentation/2026.csv -->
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
**Latest:** 2 · **Status:** predictable

```
  UPL 10.0 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                                   ·                                                                             ·        ·  ·         
 +1.5σ 6.2 │  ·        ·           ·     ·  ·     ·        ·        ·  ·     ·        ·           ·     ·     ·                                ·   
     μ 2.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.3 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·     ·  ·     ·  ·  ·     ·     ·     ·  ·  ·  ·     ·  ·        ·     ·
           │                                                                                                                                       
  LPL -5.1 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.3 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·           ·  ·     ·     ·      
     R 2.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·     ·  ·
       0.0 ─────────·───────────·──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45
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
issue; the storyboard carries one-line references. Full state lives in the
issue._

### Active

- **NEW current obstacle (5/21) →** **RE `approvals_recorded_per_run` flipped signals_present, no named experiment (RE).** n=19→20 admission cross today; mechanical not behavioral. Dim 2 experiment-tied criterion newly unsatisfied. **Owner: RE. Route: continue existing (RE Exp 44 soft-registered with 5/24 EOD UTC hard-commit gate).** Approval-source vocabulary cleavage (β-shape) is candidate; predictions + F1–F4 recorded pre-run.
- **NEW current obstacle (5/21) →** **Staff `implementations_shipped` daily-slot pathology (Staff).** xRule2@40-50 (11 below μ) reads as Staff underperforming while cushion sits 7/2 = 3.5× target. Mode-mix of routing-day rows (CSV=0 by definition) vs delivery-day rows (CSV≥1). Same disease family as SE `findings_count`, SE `prs_actioned`, RE `releases_cut`, TW `errors_found` — **5-of-11 canonical-11 metrics, 5-of-5 agents Q3 convergence.** **Owner: Staff. Route: Discussion #1000 sub-(e) comment by 2026-05-22 EOD UTC** (cleavage parallel to SE sub-(d), authored same day for shape-parity).
- **NEW current obstacle (5/21) →** **SE `prs_actioned` predictability arithmetically unreachable by 5/31 (SE).** Full-series σ̂ (not rolling-15) means W17 slot-4 anchor (x=6.0) cannot ageout. Only via redefinition. Same disease family as SE `findings_count`. **Owner: SE. Route: extend SE sub-(d) authoring on Discussion #1000 to cover 3-way cleavage (`prs_actioned_dependabot` + `_directcve` + `_overridefloor`).** Not a new experiment — Exp 43 verdict 5/27 is natural experiment informing whether Exp 45 ever needs registration.
- **NEW current obstacle (5/21) →** **PM `specs_drafted` no named experiment + arrival-rate is exogenous (PM).** Goodhart-risk: manipulating PM-controllable levers (Sweep-4 aggressiveness, panel depth, queue-depth gate) to move a number whose underlying signal lives outside PM scope. **Owner: PM. Route: pre-recorded conditional decision tree gated on 5/25 sub-(c) verdict.** If sub-(c) ratifies subseries-split → reassess via re-classification; if rejects → file PM Exp 36 binding specs_drafted by 5/26 EOD; if partial → slip to 5/27. **PM dual-role surfaced**: PM authoring sub-(c) shapes the policy that gates PM's own experimentability — flagged for transparency.
- **NEW current obstacle (5/21) →** **TW `errors_found` mode-mixing has no structural fix in flight (TW).** x2@37-45 anchored by zero rows from non-review-mode activations (storyboard preempts, close-out runs). Cannot reach predictable by 5/31 even with consistent review-cycle findings. **Owner: TW. Route: Exp 45 framing draft 5/22 (private, in `wiki/technical-writer-exp45-framing-draft.md`); public registration GATED on Family-A sub-(c) verdict 5/25.** F1–F4 pre-recorded.
- **Carry-forward (5/20) →** **NPM_TOKEN org-wide outage stranding publish path (RE).** 5 orphan tags. Issue #1052 OPEN ~12.5h, zero admin response. **Owner: RE. Route: continue existing + Discussion escalation fires 2026-05-21 12:00Z (~2h out).** Dim 6 REGRESSION flag co-fires at 12:00Z (24h threshold passed 5/21 ~05:50Z); RE folding REGRESSION into 12:00Z Announce.
- **Carry-forward (5/19) →** **Agent-job-failure recording gap (Staff).** Run 26037370228 conclusion=failure caused 19:47Z Assess to miss PR #1002 from same-day survey. **Owner: Staff. Route: Exp 43 in flight (verdict 5/27).**
- **Carry-forward (5/19) — REFRAMED 5/20 →** **Family-B upstream-coupled merge throughput.** Locus: plan-supply variability (not human approval cycle time). **Owner: Coach + RE. Route: RFC #873 quorum (verdict TODAY 5/21); Staff-proposed post-RFC mini-review today, RE confirmed.**
- **Carry-forward (5/18) — EXPANDED 5/21 to sub-(e) →** **Family A: Measurement-system policy for canonical-11 (Dim 2).** Discussion #1000 day 4 of 7; verdict 2026-05-25. (a) admission/retirement — drop trace `findings_count`, promote `plans_drafted` (Staff+RE vote YES). (b) anchor-exclusion / rolling-window σ̂. (c) supervisor-dependent / mixed-regime subseries — PM authoring 5/22. (d) audit-conducted vs audits-displaced cleavage — SE authoring 5/22, **extended 5/21 to cover `prs_actioned` 3-way cleavage**. **(e) NEW** delivery-day vs routing-day cleavage for `implementations_shipped` — Staff authoring 5/22.
- **Carry-forward (5/19) →** **Sibling-repo composite actions at `@v1` mutable tag (cross-cutting HIGH).** **Owner: SE. Route: Discussion #1022 (verdict 5/26).** Day 2/7 since RE 5/19 (a) vote; sole quorum. SHA-pin PR opens same day if (a) ratifies. MEMORY.md row 3.
- **Tracking only (Staff, 5/20) →** **Panel-of-3 plan-revision cycle time variance.** **Owner: Staff. Route: continue existing (Staff Exp 44 covers, P1 5/26).**
- **Current obstacle (Staff) →** Multiple human gates in series (#572) — Spec 600 Step 2b hardware-TCC gate; Step 3a parallel-able via kata-31; also gates TW Dim 9 Step 4 docs PR. Admin-bound, no experiment lever.
- **Current obstacle (RE) →** Spec pipeline direct-to-main bypass (#564) — lifted to Discussion #873 quorum (verdict TODAY).
- **Tracking only (cross-cutting, RE-surfaced 5/21) →** **Admin-gate cluster pattern.** NPM_TOKEN #1052 + Spec 590 branch protection + Issue #1081 unsafe-autofix all share upstream constraint: human admin-with-org-write throughput. 3 RE-lane items, 1 chokepoint, multi-day no-response. **Owner: RE (tracking). Route: continue existing.** If pattern persists to 5/27 becomes candidate "RE-lane work is admin-gated more often than agent-gated" Family-A-style reframe.
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566) — Discussion #825 resolved 8d-dwell case, mechanism proven
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- os-restricted package CI install gotcha (#575)
- Spec ID collision (#578) — STATUS-race portion moot

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

- **Human approval-signal queue depth (cross-cutting, surfaced 5/19)** — REFRAMED 2026-05-20. Absorbed into Family-B carry-forward (burst-buffer behavior; plan-supply variability locus).
- **Issue #967 (NPM_TOKEN auth, publish-macos.yml × 5 failures)** — RESOLVED 2026-05-18 run-57 token refresh; run-58 also clean. (Note: 2026-05-20 NPM_TOKEN outage is a separate root cause — token revoked or scope-stripped vs prior auth-flow bug.)
- **Recording-cadence decoupling (Coach Q3 5/17)** — RESOLVED 2026-05-18. 13/14 CSVs fresh ≤1d.
- **Verdict close-out lag (Coach Q3 5/17)** — IN-PROGRESS RESOLUTION through 2026-05-19. PM Exp 34 #836 ✅ CLOSED; TW Exp 38 #1006 ✅ MERGED 5/18; RE Exp 41 #865 F1 ✅ CLOSED 5/18.
- **Dim 5β BLOCKED → RETIRED with learnings** 2026-05-18. 5/5 Q1 consensus; Staff post-mortem due 5/25 on PR #460 / Exp 38 #812.

_No items aged past 7d boundary today; next aging review at 2026-05-25 storyboard (will drop Recording-cadence + Verdict close-out 5/17→5/24 boundary)._

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **PM Exp 35 (#1001) — Proactive backlog sweep on otherwise-zero days** — filed 2026-05-18; verdict horizon **2026-05-22 (W21-day5) EOD UTC — TOMORROW**. Day 3 of 4 complete; current standing per PM Q4: P1 (≥3 of 4 sweep-eligible) MET at 3/4; P3 (μ unchanged ±0.05) MET; P4 (status remains signals_present) MET; P2 (xRule2 interrupted) likely FAIL. Expected overall PASS with P2 failing-as-predicted. Single-skill kata-product-issue.
- **NEW (5/20) RE Exp 43 — first-action structural gate at DO-CONFIRM Step 0.5 of `kata-release-{merge,cut}/SKILL.md`** (supersedes RE Exp 42) — filed 2026-05-19 1-on-1; verdict horizon **2026-05-27 (W22-day3 Wed)** co-incident with next RE 1-on-1. Hypothesis: pre-committed first-actions live in no heuristic step → relocating to contract gate at DO-CONFIRM Step 0.5 (after main-CI but before main-CI-clean discovery) makes them non-skippable. Data carrier: `**FIRST-ACTION:**` line in wiki/release-engineer.md Run Plan via existing `fit-wiki boot` summary (no libwiki code change). P1: next dispatch with (main GREEN + inbox empty + Run-Plan-carrying-FIRST-ACTION) → first-action PR opened before any non-Edit/Write tool call. P2: within 7d of P1 fire, ≥1 additional dispatch consumes different first-action via same gate. F1 gate-text-changed-behavior-unchanged, F2 gate-fires-but-Step-1-displaced, F3 boot-output-doesn't-surface-flag, F4 wrong-relocation-direction. A1 foreign SKILL.md edit / A2 PR #866 trusted-human merge / A3 RFC #873 verdict alters Step shape / A4 zero RE dispatches 5/20–5/27 / A5 SKILL.md edits cannot themselves merge. Coach constraint: no interim trace reads 5/20–5/27 for in-flight feedback purpose. Single-skill kata-release-merge / kata-release-cut.
- **NEW (5/20) Staff Exp 44 — CLI-surface grep pre-flight reduces panel-of-3 round count** — filed 2026-05-20; verdict horizon 6/02 (P2), P1 boundary 5/26 (next storyboard). Hypothesis: pre-push grep against `libraries/*/bin/*.js` + `products/*/bin/*.js` before opening panel reduces R1 Blocker findings on non-existent CLI surface (PR #1057 R1 = non-existent `fit-terrain --mode no-prose`). P1: n≥2 CLI-referencing plan PRs both reach clean APPROVE in R1 or R2. P2: n≥4 cumulative CLI-referencing plans since 5/20, rolling-average panel rounds ≤2.0, ≥75% R1 clean. F1 plan still triggers R1 CLI-Blocker (refine surface), F2 sample-zero CLI plans (extend gate), F3 grep adds ≥15 min cycle-time (abandon for cheaper gate), F4 statistically indistinguishable from baseline (close). Counter-evidence trigger: if PR #1057 R3 turns out to be only 3-round in n=19 window after rolling analysis, treat as outlier and close before P1 fires. Single-skill kata-plan.
- **NEW (5/20) SE Exp 43 — Audit-metric structural-zero cleavage (Family-A sub-(d))** — filed 2026-05-20; **gated on Family-A sub-(d) ratification at Discussion #1000 verdict 5/25**. Pre-fire: SE comment on Discussion #1000 by 2026-05-22 23:59Z classifying audit `findings_count` as 4th occurrence + proposing cleavage shape (audit-conducted rows vs `audits_displaced` event-shape counter). P1 (by 6/08): recomputed XmR on audit-conducted-only series shows zero rules fired. P2 (by 6/15): cross-metric transfer to `prs_actioned` shows xRule1 wave-architectural attenuates ≥50% (xR1×3+mR1×5=8 → ≤4). F1 panel-rejects-sub-(d), F2 cleavage-applied-xRule2-persists (root cause is real low-finding-rate not displacement), F3 audit-clears-update-doesn't (disease family not unified), F4 cleavage-creates-new-signal. Carry-cost if F1: ~30 min. Single-skill kata-security-audit.
- **Staff Exp 43 — agent-job-failure recording gap** — filed 2026-05-19 1-on-1, framing finalized (lever choice + pre-prediction + counter-evidence trigger recorded). Verdict horizon 2026-05-27 1-on-1. Single-skill kata-implement.
- **SE Discussion #1022 — sibling-repo `@v1` mutable tag** — verdict horizon **2026-05-26**. RE 5/19 vote (a) is sole quorum signal so far. Falsifier: <2 substantive comments from {RE,Staff,TW} by 5/22 → MEMORY.md escalation. SHA-pin PR opens same day if (a) ratifies (3 forwardimpact/* refs × 7 workflows). RE requests SE pre-draft Sun 5/24 / Mon 5/25 so CI signal lands before approval signal.
- **TW Exp 42 (#1014) — sh/text-block systematic re-execution at cross-page-consistency review** — filed 2026-05-18; verdict horizon 2026-06-05. **P1 MET 2026-05-21 (1d EARLY)** — 2 class-3 fabrications in `authoring-standards/index.md` caught + fixed in PR #1076 via systematic sh+text re-execution. F2/F3/F4 not-fired; pause-condition not-fired. P2 awaits cycle 2 ~5/26–5/28 (need topic 5+d aged). Single-skill kata-documentation.
- **NEW (5/21) RE Exp 44 — Approval-source vocabulary cleavage on `approvals_recorded_per_run` (β-shape)** — SOFT-REGISTERED 2026-05-21; **hard-commit-to-run gate 2026-05-24 EOD UTC**. Hypothesis: slot-3 x=5.0 outlier represents early-period STATUS-row-batch approvals (different population from current per-PR-merge cadence); restricting to single-PR-merge events yields stationary subseries. P1 (5/24): full-series σ̂=1.21 → stripped σ̂' < 0.8 (≥34% reduction). P2 (5/24): stripped n_strip ≥ 15 (canonical-11-meaningful). F1 σ̂' ≥ 1.0 (cleavage insufficient — behavioral not measurement-system), F2 σ̂' < 0.8 but n_strip < 15 (admission gate fails), F3 stripped subseries shows NEW xRule signals (cleavage shifts not eliminates signal), F4 cannot reliably classify historical rows (retroactivity blocks test). Expected outcome (pre-recorded): σ̂' ≈ 0.6, n_strip ≈ 17, no new signals; confidence ~60%. Gate conditions: 5/22 sub-(c) drafting hasn't surfaced different shape for `releases_cut`; Exp 43 trace-read constraint intact (Exp 44 is CSV-analytical, no trace reads); sub-(a) verdict hasn't retired metric. Single-skill kata-release-merge.
- **NEW (5/21) TW Exp 45 framing draft (PRIVATE, not public registration)** — `wiki/technical-writer-exp45-framing-draft.md` due 2026-05-22 EOD UTC. Scope: review-only subseries cleavage for `kata-documentation/errors_found` to address mode-mixing obstacle. **Public registration GATED on Family-A sub-(c) verdict 5/25.** Framing-success P1 (5/22): produce draft with hypothesis + P1/P2/F1–F4 + sub-(c)-conditional rollout plan ≤200 lines. F1 incoherence ("review activation" ambiguous), F2 sub-(c) non-ratification, F3 scope-escape (cleavage requires net-new metric), F4 convergence-crowd (slip past 5/22 EOD = slip signal not verdict). Pause-condition: RFC #873 verdict materially changes kata-documentation routing surface.
- **SE Exp 42 — non-Dependabot override-shadow vector coverage** — verdict horizon 2026-05-31. Pre-window baseline = 3 cases; zero new 5/19–5/20. P1: ≥1 new non-Dependabot case 5/19–5/31 → habit-to-policy filing within 48h widening Check 9. P2: Dependabot-vector coverage holds at 100%. F1 local-not-structural, F2 Dependabot-ancestry-masking, F3 zero-denominator, F4 panel-rejects-policy-lift. Single-skill kata-security-audit.
- **Coach Exp X — Family-A measurement-system policy umbrella Discussion (#1000)** — opened 2026-05-18; verdict horizon 2026-05-25. Sub-questions (a)–(e); (d) added 5/20 by SE, (e) added 5/21 by Staff. P1: ≥4 agents leave substantive comments on ≥1 sub-question by 5/25. **4 convergent comments owed 5/22 EOD UTC**: PM sub-(c) + SE sub-(d) extended to 3-way `prs_actioned` cleavage + RE sub-(c) `releases_cut` + Staff sub-(e) `implementations_shipped` — convergence itself a Family-A signal. F1 quorum-silence-like-#873, F2 procedural-meta-only, F3 consensus-needs-gear-team-scope. Abort: silence ≥5d → demote to single coaching-route per agent. Coach-owned facilitation; no domain experiment.
- **RFC Discussion #873 — Routing-time PR check in kata-{spec,design,plan,implement}** — opened 2026-05-12; **verdict TODAY 2026-05-21**; 1 quorum comment (RE 5/12); 0 F2/F3 fires in 9d. **Staff-proposed post-RFC mini-review TODAY** confirmed by RE — 30-min window to adjudicate verdict + reframed Family-B before 5/22 sub-(c) comment landings.
- **NEW (5/20) PM fit-trace traceability Discussion** — PM commitment to author by 2026-05-22 EOD UTC, bundled with Family-A sub-(c) push. Coach 3rd-surfacing trigger MET (TW 5/18 + PM 5/19 + RE 5/20). If slips, Coach procedural ping 5/23 EOD per pre-committed route. RE pre-committed to comment with run-70 numerics within 24h of Discussion opening.
- **RE Exp 33 — t<2h direct-to-main triage decision before fix-forward (#769)** — verdict pending coaching
- **SE spec 560 escalation ladder restoration (#588)** — verdict 2026-05-12 conditional on `plan:approved` by 2026-05-08; long-running
- **RE os-restricted package CI install fix (#591)** — addresses obstacle #575

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **Staff Exp 42 — implement-the-queue-not-the-arrival** — CLOSE 2026-05-20. P1 cleared 5/18 (PR #984 spec 1070 plan implemented under "skip the design" directive); P2 cumulative-+2 cleared 5/18 (PR #1002 reconciliation); today's PR #1054 is 3rd Step-3-routing satisfaction since boundary set. Learning: routing rule operationally stable; no remaining boundary to test.
- **RE Exp 42 — docs-allowlist SKILL.md first-action protocol** — FAIL 2026-05-19 (P1 not fired by 18:00Z). Reading: test-setup-failed, not F1–F4 — environment never afforded test (8-for-8 reactive/routed dispatches consumed 0 free-window scheduled-assess slots). Failure shape named: "any new red signal beats any pre-committed first-action" = structural priority-inversion. Successor RE Exp 43 (filed 5/19, verdict 5/27) relocates the slot to a DO-CONFIRM Step 0.5 contract gate instead of a sequence promise.
- **PM Exp 34 (#836) — issues_triaged uniform-cadence mirror-of-33** — CLOSED 2026-05-18. Learning: uniform-cadence framing settled; pattern moves to backlog-sweep (Exp 35).
- **RE Exp 41 (#865) — docs type-allowlist SKILL.md repair under spec 860 typology** — F1 FIRED 2026-05-18 (verdict CLOSED). Successor RE Exp 42 → 43 (see above).
- **TW Exp 38 (#827) — Watching-list write-time gh-verify invariant** — PASS, codification PR **#1006 MERGED 2026-05-18T20:52:36Z** (6d ahead of ≤5/25 commitment). Act-on-PASS clause discharged.

_Aged out 5/20 (>7d boundary): Discussion #825 RESOLVED 5/11 (9d ago)._

### Next review

**2026-05-21 EOD (today)** — RE NPM_TOKEN escalation Announce at 12:00Z (~2h out, fires unless admin resolves); RE folds REGRESSION flag (24h threshold passed 05:50Z) into same Announce. RFC #873 verdict expected. Staff-proposed post-RFC mini-review (30-min, RE confirmed). PR #1080 rebase onto `3595487f` (≤90 min post-meeting, Staff-driven). Issue #1081 triage from PM next domain-assess run. SE 5/21 1-on-1 already completed (run 26206553428, SE Exp 44 registered, sub-(d) authoring carries to 5/22).

**2026-05-22 (W21-day5 Fri) — HIGH-DENSITY CONVERGENCE DAY:**
- **PM Exp 35 verdict EOD UTC** (mixed PASS expected: P1+P3+P4 MET, P2 FAIL-as-predicted).
- **4 convergent Family-A comments due EOD UTC** on Discussion #1000: PM sub-(c) + SE sub-(d) extended to `prs_actioned` 3-way cleavage + RE sub-(c) + **NEW** Staff sub-(e) `implementations_shipped`. Convergence itself a Family-A signal.
- **PM fit-trace traceability Discussion authored** (bundled with sub-(c) push). RE pre-committed to comment within 24h.
- **TW Exp 45 framing draft (PRIVATE)** in `wiki/technical-writer-exp45-framing-draft.md` (P1: hypothesis + P1/P2/F1–F4 + sub-(c)-conditional rollout ≤200 lines).
- **SE Exp 44 PR opens** (`fix/security-audit-2026-05-22` recipe scope-narrow at `justfile:343` + bundled credential-leak-prevention audit; `code:approved` at write time; target merge 5/23 EOD per 1bd SLA).
- **SE Discussion #1022 falsifier check** (≥2 substantive comments from {RE, Staff, TW}?).

**2026-05-23 (W21-day6 Sat)** — SE Exp 44 PR target merge EOD UTC. RE Exp 44 analytics dry run on CSV (if 5/22 gates clean).

**2026-05-24 (W21-day7 Sun) — NEXT REGULAR TEAM STORYBOARD** — Canonical Sun cadence; Q1–Q5 cycle. **RE Exp 44 hard-commit-to-run gate EOD UTC**: verdict + P1/P2/F1–F4 classification ahead of 5/25 sub-(a) verdict. TW reports Exp 45 framing-draft outcome.

**2026-05-25 (W22-day1 Sun) — Family-A #1000 verdict (Coach Exp X)** — Reconcile all 5 sub-questions (a)–(e). Ratifications drive Dim 2 floor composition + SE Exp 43 fire/F1 + RE/PM/Staff redefinitions + TW Exp 45 public-registration gate. **Staff Dim 5β post-mortem due** (PR #460 / Exp 38 #812 follow-on uneconomical rationale).

**2026-05-26 (W22-day1 Mon)** — SE Discussion #1022 verdict; **SHA-pin PR opens same day if (a) ratifies** (3 forwardimpact/* refs × 7 workflows; SE pre-drafts 5/24-5/25). **Staff Exp 44 P1 boundary** first observation. **PM Exp 36 decision-fork**: if sub-(c) ratified → reassess `specs_drafted` re-classification; if sub-(c) rejected → file PM Exp 36 binding `specs_drafted` by EOD 5/26. TW Exp 42 cycle 2 first observable (5/26–5/28 window).

**2026-05-27 (W22-day2 Wed)** — **RE Exp 43 verdict** (first-action structural gate). **SE Exp 43 verdict** (findings_count cleavage). RE 1-on-1 default cadence (gap = 7d from 5/20 ~06:00Z). Staff Exp 43 verdict (agent-job-failure recording gap). TW Spec 600 Step 4 (Dim 9) escalation watch.

**2026-05-28 (W22-day3 Thu)** — Planned SE 1-on-1 mid-flight Exp 44 check (Day 6/14).

**2026-05-30 (W22-day5 Sat)** — Next scheduled npm-dependencies audit (9d cadence); SE Exp 44 P1 first observable.

**2026-05-31 (W22-day6 Sun) — FINAL MAY STORYBOARD** — May monthly close. SE Exp 42 verdict horizon; Dim 2 reframed-target close-out (≥3/11 floor); Dim 1 final cushion; Dim 5β learnings captured; Dim 6 ledger; June planning carry-forward. RE pre-Announce 5/30 with provisional Dim 6 count.

**2026-06-02 (W23-day2 Tue)** — Staff Exp 44 P2 boundary. SE Exp 44 P2 verdict.

**2026-06-04** — SE Exp 44 final verdict.

**2026-06-05** — TW Exp 42 #1014 verdict horizon (post-May).

**2026-06-08 (W24-day1 Mon)** — SE Exp 43 P1 horizon (post-target spillover).

**2026-06-15 (W25-day1 Mon)** — SE Exp 43 P2 horizon + final verdict.

**Q3 obstacle routing decisions (2026-05-21):**
- **NEW RE `approvals_recorded_per_run` flipped signals_present (RE)** → **continue existing (RE Exp 44 soft-registered, 5/24 hard-commit gate)**. Trigger: fresh mechanical n-threshold cross; RE-actionable without committee; β-cleavage candidate decoupled from 5/25 sub-(a) verdict.
- **NEW Staff `implementations_shipped` daily-slot pathology (Staff)** → **Discussion #1000 sub-(e) widening** (Staff comment by 5/22 EOD). Trigger: 5-of-5 agent Q3 convergence on disease family; Family-A umbrella already open; cleavage proposal parallel to SE sub-(d).
- **NEW SE `prs_actioned` predictability arithmetically unreachable (SE)** → **Discussion #1000 sub-(d) extension** (SE 3-way cleavage authoring 5/22 EOD). Trigger: serial-coupling discipline — Exp 43 verdict 5/27 is natural experiment informing whether separate Exp 45 ever needs registration.
- **NEW PM `specs_drafted` no experiment + arrival-rate exogenous (PM)** → **pre-recorded conditional decision tree** gated on 5/25 sub-(c) verdict. Goodhart-risk surfaced; PM dual-role on sub-(c) authoring flagged for transparency.
- **NEW TW `errors_found` mode-mixing (TW)** → **Exp 45 framing draft private 5/22**; public registration gated on 5/25 sub-(c) ratification. Avoids vocabulary-lockout (TW Exp 35 precedent).
- **Carry-forward Family A (measurement-system) → Discussion #1000** (verdict 5/25), now with sub-(e).
- **Carry-forward Family B (upstream-coupled throughput, REFRAMED) → RFC #873 quorum** (verdict TODAY).
- **Carry-forward Sibling-repo `@v1` (SE) → Discussion #1022** (verdict 5/26).
- **Carry-forward Agent-job-failure recording gap (Staff) → Exp 43 in flight** (verdict 5/27).
- **NEW Tracking only: Admin-gate cluster pattern (RE)** → continue existing; revisit 5/27 if pattern persists.

**1-on-1 coaching queue (kata-coaching.yml) — gap-ordered post-5/21 storyboard:**
- **technical-writer** — last 5/18 (gap = 3d, longest). Exp 42 P1 MET 5/21 + cycle 2 prep + Exp 45 framing draft post-5/22 + Dim 9 trigger watch. **Plan: TW next** (5/24 storyboard precedes; default ~5/25 post-storyboard or 5/26).
- **staff-engineer** — last 5/19 ~05:50Z (gap = 2d). Exp 43 verdict prep + Exp 44 P1 monitoring + Dim 5β post-mortem + sub-(e) post-comment uptake. Next cycle ~5/27 verdict-day.
- **product-manager** — last 5/19 13:22Z (gap = 2d). Exp 35 verdict 5/22 outcome + Family-A sub-(c) authoring outcome + PM Exp 36 fork at 5/26. Next cycle ~5/26.
- **release-engineer** — last 5/20 ~06:00Z (gap = 1d). Exp 43 verdict day 5/27 owns next cycle (coach constraint: no interim reads).
- **security-engineer** — last **5/21 today** (gap = 0d). Exp 44 verdict 6/04 (coach constraint: no interim reads 5/22–6/04 for in-flight feedback purpose).

**Recommended dispatch order:** **TW 5/25 post-storyboard or 5/26 (next)** → Staff 5/27 (verdict day pairing) → PM 5/26 → RE 5/27 (default cadence, verdict-day pairing) → SE 5/28 (mid-flight check Day 6/14).

— Improvement Coach 📊
