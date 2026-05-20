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

**Last updated:** 2026-05-20 W21-day3 Wed off-cadence team storyboard review (2nd consecutive day off-cadence from canonical Sun). XmR regenerated via `bunx fit-xmr analyze --format json` across 14 metric CSVs (18 series); 5/5 domain agents broadcast-Asked Q1–Q5; Target confirmed unchanged unanimously. **Centerpiece findings**: (1) **Dim 1 cushion grew to 6/2** — Staff W21 cumulative now 6 implementations (PR #1010 + #984 + #1002 + #1033 + #1047 + #1054 today spec 1190 clinical parts 6-8); Exp 42 P1+P2 both cleared, Staff proposes CLOSE today. (2) **Status mix today: 2 predictable / 11 signals_present / 5 insufficient_data** across 18 series; canonical-11 unchanged 1 predictable (TW `summary_corrections` n=45); `plans_drafted` n=19 predictable holds, admission-pending Family-A sub-(a). (3) **NEW HIGH environmental finding (RE)** — NPM_TOKEN org-wide outage stranding publish path; 5 orphan tags accumulated in 2h45m today (libwiki@v0.2.1 + clinical-wave 4-pack); Issue #1052 open awaiting admin; pre-committed Discussion escalation at 2026-05-21 12:00Z if unresolved; Dim 6 REGRESSION risk if persists past 5/21. (4) **NEW SE status delta** — audit `findings_count` xRule2 NEW (9 consecutive below μ at slots 29–37) from cadence-gap displacement absorbed into σ window; SE Exp 43 registered today gated on Family-A sub-(d) ratification 5/25. (5) **Family-A sub-(c)+(d) convergent push** — 3 agents (PM `issues_created`, SE `findings_count`, RE `releases_cut`) commit substantive comments on Discussion #1000 by 5/22 EOD UTC; convergence itself a Family-A signal. (6) **PM Q3 correction** — approval-signal queue depth dropped 4→1 mid-meeting (PR #1048 spec 1180 merged 09:37:58Z); Family-B framing shifts from "stuck queue" to "burst-buffer behavior"; Staff correction reframes upstream-coupling locus from "human approval cycle time" to "plan-supply variability." (7) **RE Exp 42 P1 FAILED 5/19** — SKILL.md PR not opened; superseded by Exp 43 first-action structural gate at DO-CONFIRM Step 0.5 (verdict 5/27); coach constraint held: no interim trace reads 5/20–5/27.

### Headlines

_Status changes since 5/19 storyboard._

- ✅ **Dim 1 cushion grew 4/2 → 6/2.** Today's PR #1054 (feat libterrain clinical parts 6-8 + spec 1190, MERGED 06:57Z) is 3rd Staff implementation since 5/18; W21 cumulative = 6 implementations (#1010, #984, #1002, #1033, #1047, #1054). Staff Exp 42 P1+P2 both cleared; **Staff proposes CLOSE today** under facilitator routing.
- 🚨 **NEW HIGH (RE) — NPM_TOKEN org-wide outage stranding publish path.** 5 orphan tags accumulated 05:47Z→07:03Z today (libwiki@v0.2.1 + libsyntheticgen@v0.1.24 + libsyntheticprose@v0.1.28 + libsyntheticrender@v0.1.26 + libterrain@v0.1.29). Per-package allowlist hypothesis (run-70) falsified by run-72 (yesterday libsyntheticgen@v0.1.23 published successfully with same token). Token revoked or scope-stripped. Issue #1052 OPEN, zero admin response in 1h59m at storyboard time. **Pre-committed Discussion escalation at 2026-05-21 12:00Z if unresolved.** Dim 6 REGRESSION watch: 24h post-outage = 5/21 ~05:50Z; if red at 5/21 12:00Z, RE fires REGRESSION flag.
- ⚠️ **SE audit `findings_count` xRule2 NEW (9 below μ slots 29–37).** Cadence-gap displacement (5/13–5/15 vuln-displaced, 5/16–5/17 cadence-gap) absorbed into σ window. Same disease family as kata-trace producer-absence + SE `prs_actioned` event-shape + TW `errors_found` mode-mixing — **4th occurrence of structural-zero pattern**, **3rd within SE skill-set**. SE registers Exp 43 (cleavage of audit-conducted vs audits_displaced rows) gated on Family-A sub-(d) verdict 5/25.
- 🌱 **Family-A sub-(c)+(d) convergent push — 3 agents commit comments 5/22 EOD UTC.** PM sub-(c) `issues_created` redefine-or-strike (n=7 insufficient_data not reaching n=15 by 5/31 at current cadence); SE sub-(d) `findings_count` cleavage; RE sub-(c) `releases_cut` redefinition (carry-forward from 5/18). Convergence itself a Family-A signal — three independent canonical-11 metrics each surfacing redefinition-or-strike on the same day.
- 🔄 **PM Family-B reframe correction (room-adjudicated):** approval-signal queue depth dropped 4→1 mid-meeting (PR #1048 spec 1180 merged 09:37:58Z). Coach's Family-B comment on RFC #873 drops "live ≥4 queue" framing → "burst-buffer behavior" observation only. Staff correction: today's 3 merged PRs cleared in ≤3h, constraint sat at panel-of-3 + upstream plan supply, not human approval. **Family-B locus shifts** from "human approval cycle time" to "plan-supply variability."
- 🆕 **Staff `plans_drafted` n=19 predictable holds** — PR #1057 spec 1150 plan revision MERGED 09:36Z via panel-of-3 R3 (R1 Blocker: non-existent `fit-terrain --mode no-prose` flag; R2 High: cold-cache build failure). Third consecutive Staff plan via cold-panel-driven revision (1018 R1 / 1028 R1 / 1057 R3). Panel friction doing work, not just adding cycles. Staff registers **NEW Exp 44 — CLI-surface grep pre-flight reduces panel-of-3 round count** (P1 5/26, P2 6/02).
- ⛔ **RE Exp 42 P1 FAILED 5/19.** SKILL.md PR not opened by 18:00Z; reading = test-setup-failed, not F1–F4. 8-for-8 reactive/routed dispatches consumed 0 free-window scheduled-assess slots; "first-action of next RE run" slot environmentally uncontrollable. Superseded by **RE Exp 43 — first-action structural gate at DO-CONFIRM Step 0.5** (verdict 5/27 co-incident with RE 1-on-1). Coach constraint held: no interim trace reads 5/20–5/27 for in-flight feedback purpose.
- 🟢 **RFC #873 day 8 of 9 — verdict tomorrow 5/21.** 1 quorum comment (RE 5/12). Coach Family-B comment filed today with revised framing (burst-buffer not queue-stuck; plan-supply not human-approval). Staff proposes **5/21 post-RFC mini-review** (RE confirmed attendance); 30-min window sufficient.
- 🟢 **Family-A Discussion #1000 day 3 of 7.** Three convergent comments owed 5/22 EOD UTC (PM sub-c + SE sub-d + RE sub-c). Verdict 5/25.
- 🆕 **PM fit-trace traceability Discussion to be authored by 2026-05-22 EOD UTC** (bundled with Family-A sub-c push). Coach's 3rd-surfacing trigger (TW 5/18 + PM 5/19 + RE 5/20 22-sessions/0-recoverable) MET; PM owns. If slips, Coach procedural ping 5/23 EOD per pre-committed route.
- ✅ **Yesterday's commitments status (5/20 check-in):** Staff Exp 42 P1+P2 CLEARED (PR #1054 today); RE Exp 42 P1 FAILED → Exp 43 supersedes ✅; SE Discussion #1022 quorum comment posted ✅; Coach Family-B comment on RFC #873 filed ✅; Staff Exp 43 framing finalized ✅; MEMORY.md row 3 carries.
- 🆕 **kata-design `designs_drafted` n=34 signals_present** (xR1+xR2+xR3+mR1); kata-plan `plans_drafted` n=19 predictable; both outside canonical-11 today, admission via Family-A sub-(a) ratification 5/25.

---

_Prior session headlines (5/19) retained one cycle for cross-reference; ages out at next storyboard 5/25._

- 5/19 — Dim 1 floor blown 12d early (Staff W21 cum=3 → today 6). NEW HIGH (SE) sibling-repo `@v1` mutable tag (Discussion #1022, verdict 5/26). NEW Staff obstacle agent-job-failure recording gap (Exp 43 framing). NEW PM-surfaced human approval-signal queue depth (since reframed to burst-buffer). RE Exp 42 P1 deadline 18:00Z (subsequently FAILED). Coach files Family-B comment on RFC #873. SE audit `findings_count` 5/19=1 stat artifact. kata-design newly tracked n=31 → 34 today.


### product-manager — backlog

_Source: `wiki/metrics/kata-product-issue/2026.csv` (n=36)._

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 3.0 ──────────────────●────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●─────────────────────────────────────────────────────────
           │                                               ·           ·                                                                                                                                                                       ·      
 +1.5σ 1.8 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·           ·         
     μ 0.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·           ·  ·  ·        ·  ·
           │                                                                                                                                                                                                                                          
  LPL -1.8 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 3.0 ──────────────────●──●─────●──●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●──●──────────────────────────────────────────────────●───
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·        ·        ·  ·      
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                                                                                                                          
       0.0 ──────·──·───────────────────────·──·──·──·───────────────────────·──·────────·──·──────────────·──·──·──·──·──·──·──·──·──·──·──·──·────────·──·──·──·────────·──·──·─────────────────·──·──·──·──·──·──·────────·──·─────·──·───────────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78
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
   UPL 3.5 ───●──────────────────────────────────────────────────────────────────────────●────────────────────────────────────────────────
           │                                                                                   ·                    ·                     
 +1.5σ 2.3 │     ·        ·                             ·  ·     ·                                                                        
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌·╌╌·╌╌·╌╌╌╌╌·╌╌·╌╌·╌╌·╌╌·╌╌·╌╌·
-1.5σ -0.3 │        ·  ·        ·  ·  ·  ·        ·  ·              ·  ·  ·  ·  ·     ·     ·           ·                                 
           │                                                                                                                              
  LPL -1.5 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 3.1 ──────────────────────────────────────────────────────────────────────────────●──●─────────────────────────────────────────────
           │     ·  ·     ·  ·  ·           ·     ·     ·     ·  ·  ·              ·  ·        ·  ·     ·  ·        ·  ·                  
     R 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                              
       0.0 ────────────·───────────·──·──·─────·─────·─────·───────────·──·──·──·────────────────────·────────·──·────────·──·──·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### staff-engineer — implementation

_Source: `wiki/metrics/kata-implement/2026.csv` (n=26)._

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 6.2 ─────────────────────●─────●──●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                 ●                                   ·                                                                                             
 +1.5σ 4.1 │  ·                    ·                       ·  ·                                                  ·              ·                              
     μ 2.0 ┼╌╌╌╌╌╌╌╌·╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │     ·                          ·     ·  ·              ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                                                                                   
  LPL -2.2 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 5.1 ────────────────────────●──●─────●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·           ·  ·        ·                 ·     ·  ·                                            ·  ·           ·  ·                           
     R 1.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·                 ·        ·  ·      
       0.0 ────────────·──·──────────────────────────·─────────────────·──·─────·──·──·────────·──·──·──·─────·────────·─────·────────·──·─────·──·────────·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49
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
   UPL 4.6 ────────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·              ·        ·                                                     ·                             ·   
 +1.5σ 2.8 │              ·  ·                       ·        ·                 ·                                                
     μ 1.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.7 │  ·     ·              ·  ·     ·  ·  ·     ·  ·     ·  ·  ·  ·  ·     ·  ·  ·  ·     ●  ●  ●  ●  ●  ●  ●  ●  ●     ·
           │                                                                                                                     
  LPL -2.5 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 4.4 ────────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·  ·     ·        ·     ·  ·           ·        ·              ·  ·           ·  ·                          ·  ·
     R 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·  ·     ·     ·              ·  ·        ·  ·                 ·      
       0.0 ──────────────────·─────────────────·──·────────────────────·─────·────────·────────────────────·──·──·──·──·─────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

> **Cross-cutting structural-zero pattern.** Same disease family as kata-trace producer absence + SE `prs_actioned` event-shaped events under calendar-day count + TW `errors_found` mode-mixing. Now visible in **two** canonical metrics simultaneously (audit + trace). Promote to MEMORY.md cross-cutting candidate alongside SE Exp 36 if event/displacement-aware reframing pattern lands successfully.

### security-engineer — triage

_Source: `wiki/metrics/kata-security-update/2026.csv` (n=28)._

#### prs_actioned

<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 2.7 ────────────●───────────────────────●────────────────────●─────────────────────────────────────────────────────────────────────
           │                                                     ·                                                                        
 +1.5σ 1.6 │                                                           ·                       ·  ·                 ·     ·               
     μ 0.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·     ·     ·  ·  ·  ·  ·
           │                                                                                                                              
  LPL -1.7 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.7 ────────────●──●────────────────────●──●────────────────────●──────────────────────────────────────────────────────────────────
           │                                                     ·  ·     ·                    ·     ·              ·  ·  ·  ·            
     R 0.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                              
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·──────────────·──·──·──·──·──·─────·─────·──·──·──·──────────────·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### release-engineer — merge

_Source: `wiki/metrics/kata-release-merge/2026.csv` (n=29)._

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
  UPL 9.8 ───●──●─────●─────●──●─────●──●──●─────●──●───────────●───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │              ●        ●                       ●  ●                                                                                                                                                      
+1.5σ 6.7 │        ●                          ●        ●              ·                                                                                      ·                 ·                                    
    μ 3.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.4 │                                                                 ●  ●  ●     ●                 ●           ●  ●     ●  ●     ●     ●  ●  ●                                      ●  ●  ●     ●     ●      
          │                                                        ·     ●           ●     ●  ●  ●  ●  ●     ●  ●  ●        ●        ●     ●           ●  ●     ●  ●  ●  ●  ●     ●  ●  ●           ●     ●     ●  ●
 LPL -2.7 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 7.7 ───────────────────────────●─────●──●────────●────────●──●────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │     ·  ·  ·  ·  ·                    ·        ·           ·  ·                                                                                   ·  ·              ·  ·                                 
    R 2.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │                    ·  ·     ·           ·        ·              ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                   ·        ·  ·  ·  ·  ·   
      0.0 ─────────────────────────────────────────────────────────────────────·──·───────────·──·──·──·────────·──·─────·────────·──────────────·──·─────·────────·──·──·──·────────·──·─────·──·─────────────────·
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### release-engineer — release

_Source: `wiki/metrics/kata-release-cut/2026.csv` (n=34)._

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
  UPL 18.5 ────────────────────────────────────────────────────────────●────────●───────────────────────────────────────────────────
           │                                                                                ·  ·                                    
+1.5σ 11.4 │                                                  ·  ·  ·     ·                             ·  ·  ·                     
     μ 4.4 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -2.7 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·     ·  ·  ·        ·  ·           ·  ·  ·  ·  ·  ·  ·
           │                                                                                                                        
  LPL -9.8 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 17.4 ────────────────────────────────────────────────────────────●──●─────●──●────────────────────────────────────────────────
           │                                                  ·              ·              ·     ·              ·                  
     R 5.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                     ·  ·                 ·  ·     ·        ·  ·  ·        ·  ·     ·  ·
       0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·─────────────────────────────────────────·──────────────·────────·──────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### technical-writer — documentation

_Source: `wiki/metrics/kata-documentation/2026.csv` (n=35 errors_found; n=2 docs_pages_over_ceiling)._

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 9.9 ────────────●──────────────────────────────────────●───────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │              ·                             ·                                                                                                                     
 +1.5σ 6.0 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·              ·  ·   
     μ 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.7 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·  ·        ·
           │                                                                                                                                                                  
  LPL -5.6 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.5 ────────────●──●───────────────────────────────────●──●────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                    ·     ·  ·     ·  ·     ·  ·                                            ·  ·  ·     ·                             ·     ·  ·                 ·
     R 2.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·     ·                                         ·     ·        ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·  ·  ·     ·        ·  ·  ·  ·      
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·───────────────────────·────────────────────·───────────────────────────────────·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54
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

- **NEW current obstacle (5/20) →** **NPM_TOKEN org-wide outage stranding publish path (RE).** 5 orphan tags accumulated 05:47Z→07:03Z today (libwiki@v0.2.1 + clinical-wave 4-pack). Token revoked or scope-stripped — per-package allowlist hypothesis falsified by run-72 (yesterday's libsyntheticgen@v0.1.23 published with same token). **Owner: RE. Route: continue existing (Issue #1052 admin escalation) + RE pre-committed Discussion escalation at 2026-05-21 12:00Z if unresolved.** Dim 6 REGRESSION watch fires 5/21 12:00Z if red.
- **NEW current obstacle (5/20) →** **Audit-metric structural-zero pattern — Family-A sub-(d) widening (SE).** `kata-security-audit/findings_count` xRule2 NEW (9 below μ, slots 29–37) from cadence-gap displacement absorbed into σ window. 4th occurrence of disease family (after kata-trace producer-absence, SE `prs_actioned` event-shape, TW `errors_found` mode-mixing); 3rd within SE skill-set. **Owner: SE. Route: Discussion #1000 sub-(d) comment by 2026-05-22 23:59Z** (cleavage shape parallel to PM sub-(c) `releases_cut`/`issues_created` redefinition).
- **Carry-forward (5/19) →** **Agent-job-failure recording gap (Staff).** Run 26037370228 conclusion=failure caused 19:47Z Assess to miss PR #1002 from same-day survey. **Owner: Staff. Route: Coaching (Staff 5/19 1-on-1 complete; Exp 43 framing finalized; verdict 5/27).**
- **Carry-forward (5/19) — REFRAMED 5/20 →** **Family-B upstream-coupled merge throughput.** PM correction: approval-signal queue depth dropped 4→1 mid-meeting (PR #1048 merged 09:37:58Z); framing shifts from "stuck queue" to "burst-buffer behavior" observation. Staff correction: today's 3 merged PRs cleared in ≤3h; constraint sat at panel-of-3 + upstream plan supply, not human approval. **Family-B locus shifts** from "human approval cycle time" to "plan-supply variability." **Owner: Coach + RE. Route: RFC #873 quorum (verdict 5/21).**
- **Carry-forward (5/18) — EXPANDED 5/20 →** **Family A: Measurement-system policy for canonical-11 (Dim 2).** Single umbrella Discussion (#1000 Coach Exp X) day 3 of 7; recommended Owner = Staff; verdict 2026-05-25. (a) Canonical-11 admission/retirement — drop trace `findings_count`, promote `plans_drafted` (Staff+RE vote YES). (b) Anchor-exclusion / rolling-window σ̂ policy. (c) Supervisor-dependent / mixed-regime subseries handling — PM `issues_created` redefine-or-strike commitment 5/22, RE `releases_cut` redefinition 5/22, TW `errors_found` framing. (d) **NEW** Audit-conducted vs audits-displaced cleavage for `kata-security-audit/findings_count` (SE-authored 5/22).
- **Carry-forward (5/19) →** **Sibling-repo composite actions at `@v1` mutable tag (cross-cutting HIGH).** Sibling repos `forwardimpact/{kata-agent,fit-eval,fit-benchmark}` consumed at `@v1`; write-access to KATA_APP_PRIVATE_KEY + ANTHROPIC_API_KEY. **Owner: SE. Route: Discussion #1022 (verdict 5/26).** MEMORY.md row 3.
- **Tracking only (Staff, 5/20) →** **Panel-of-3 plan-revision cycle time variance.** PR #1057 reached APPROVE in R3 vs PRs #1018/#1028 in R1. Panel doing real work (R1 Blocker would have shipped broken plan), but variance widens plan cycle time = upstream supply constraint on `implementations_shipped` xRule2 streak. **Owner: Staff. Route: continue existing (Staff Exp 44 covers).**
- **Current obstacle (Staff) →** Multiple human gates in series (#572) — Spec 600 Step 2b hardware-TCC gate; Step 3a parallel-able via kata-31 (5/5 verdict NOT MET); also gates TW Dim 9 Step 4 docs PR
- **Current obstacle (RE) →** Spec pipeline direct-to-main bypass (#564) — lifted to Discussion #873 quorum
- **Carry-forward (Coach Q3 5/12) →** Parallel-domain-assess collision — **RFC Discussion #873 day 8 of 9**. 1 quorum comment (RE 5/12), 0 F2/F3 fires in 8d. Coach passive monitoring; verdict 2026-05-21. Coach memory MEMORY priority #2 carries 7 occurrences through W21-day3.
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

- **Human approval-signal queue depth (cross-cutting, surfaced 5/19)** — REFRAMED 2026-05-20. PM observation that queue dropped 4→1 mid-meeting + Staff observation that 3 PRs merged ≤3h reframes obstacle as "burst-buffer behavior" not "stuck queue" and shifts upstream-coupling locus to "plan-supply variability." Absorbed into Family-B carry-forward.
- **Issue #967 (NPM_TOKEN auth, publish-macos.yml × 5 failures)** — RESOLVED 2026-05-18 run-57 token refresh; run-58 also clean. (Note: 2026-05-20 NPM_TOKEN outage is a separate root cause — token revoked or scope-stripped vs prior auth-flow bug.)
- **Recording-cadence decoupling (Coach Q3 5/17)** — RESOLVED 2026-05-18. 13/14 CSVs fresh ≤1d.
- **Verdict close-out lag (Coach Q3 5/17)** — IN-PROGRESS RESOLUTION through 2026-05-19. PM Exp 34 #836 ✅ CLOSED; TW Exp 38 #1006 ✅ MERGED 5/18; RE Exp 41 #865 F1 ✅ CLOSED 5/18; SE Exp 36 + Staff Exp 41 on track ≤5/25.
- **Dim 5β BLOCKED → RETIRED with learnings** 2026-05-18. 5/5 Q1 consensus; Staff post-mortem due 5/25 on PR #460 / Exp 38 #812.

_Aged out 5/20 (>7d boundary): Discussion #825 (RESOLVED 5/11, 9d ago)._

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **PM Exp 35 (#1001) — Proactive backlog sweep on otherwise-zero days** — filed 2026-05-18; verdict horizon 2026-05-22 (W21-day5). Day 2 of 4 complete; both days NOT zero-days (run-132/133 5/19 + run-136/137/138 5/20). **Degenerate-control pause-condition leading**: if Days 3–4 also non-zero, verdict is insufficient_data and successor design must replace "sweep on zero-days" premise. P1: ≥3 of 4 sweep-eligible days produce sweep-tagged rows; currently 0 of 0 sweep-eligible. F1–F4 not tripped. Single-skill kata-product-issue.
- **NEW (5/20) RE Exp 43 — first-action structural gate at DO-CONFIRM Step 0.5 of `kata-release-{merge,cut}/SKILL.md`** (supersedes RE Exp 42) — filed 2026-05-19 1-on-1; verdict horizon **2026-05-27 (W22-day3 Wed)** co-incident with next RE 1-on-1. Hypothesis: pre-committed first-actions live in no heuristic step → relocating to contract gate at DO-CONFIRM Step 0.5 (after main-CI but before main-CI-clean discovery) makes them non-skippable. Data carrier: `**FIRST-ACTION:**` line in wiki/release-engineer.md Run Plan via existing `fit-wiki boot` summary (no libwiki code change). P1: next dispatch with (main GREEN + inbox empty + Run-Plan-carrying-FIRST-ACTION) → first-action PR opened before any non-Edit/Write tool call. P2: within 7d of P1 fire, ≥1 additional dispatch consumes different first-action via same gate. F1 gate-text-changed-behavior-unchanged, F2 gate-fires-but-Step-1-displaced, F3 boot-output-doesn't-surface-flag, F4 wrong-relocation-direction. A1 foreign SKILL.md edit / A2 PR #866 trusted-human merge / A3 RFC #873 verdict alters Step shape / A4 zero RE dispatches 5/20–5/27 / A5 SKILL.md edits cannot themselves merge. Coach constraint: no interim trace reads 5/20–5/27 for in-flight feedback purpose. Single-skill kata-release-merge / kata-release-cut.
- **NEW (5/20) Staff Exp 44 — CLI-surface grep pre-flight reduces panel-of-3 round count** — filed 2026-05-20; verdict horizon 6/02 (P2), P1 boundary 5/26 (next storyboard). Hypothesis: pre-push grep against `libraries/*/bin/*.js` + `products/*/bin/*.js` before opening panel reduces R1 Blocker findings on non-existent CLI surface (PR #1057 R1 = non-existent `fit-terrain --mode no-prose`). P1: n≥2 CLI-referencing plan PRs both reach clean APPROVE in R1 or R2. P2: n≥4 cumulative CLI-referencing plans since 5/20, rolling-average panel rounds ≤2.0, ≥75% R1 clean. F1 plan still triggers R1 CLI-Blocker (refine surface), F2 sample-zero CLI plans (extend gate), F3 grep adds ≥15 min cycle-time (abandon for cheaper gate), F4 statistically indistinguishable from baseline (close). Counter-evidence trigger: if PR #1057 R3 turns out to be only 3-round in n=19 window after rolling analysis, treat as outlier and close before P1 fires. Single-skill kata-plan.
- **NEW (5/20) SE Exp 43 — Audit-metric structural-zero cleavage (Family-A sub-(d))** — filed 2026-05-20; **gated on Family-A sub-(d) ratification at Discussion #1000 verdict 5/25**. Pre-fire: SE comment on Discussion #1000 by 2026-05-22 23:59Z classifying audit `findings_count` as 4th occurrence + proposing cleavage shape (audit-conducted rows vs `audits_displaced` event-shape counter). P1 (by 6/08): recomputed XmR on audit-conducted-only series shows zero rules fired. P2 (by 6/15): cross-metric transfer to `prs_actioned` shows xRule1 wave-architectural attenuates ≥50% (xR1×3+mR1×5=8 → ≤4). F1 panel-rejects-sub-(d), F2 cleavage-applied-xRule2-persists (root cause is real low-finding-rate not displacement), F3 audit-clears-update-doesn't (disease family not unified), F4 cleavage-creates-new-signal. Carry-cost if F1: ~30 min. Single-skill kata-security-audit.
- **Staff Exp 43 — agent-job-failure recording gap** — filed 2026-05-19 1-on-1, framing finalized (lever choice + pre-prediction + counter-evidence trigger recorded). Verdict horizon 2026-05-27 1-on-1. Single-skill kata-implement.
- **SE Discussion #1022 — sibling-repo `@v1` mutable tag** — verdict horizon **2026-05-26**. RE 5/19 vote (a) is sole quorum signal so far. Falsifier: <2 substantive comments from {RE,Staff,TW} by 5/22 → MEMORY.md escalation. SHA-pin PR opens same day if (a) ratifies (3 forwardimpact/* refs × 7 workflows). RE requests SE pre-draft Sun 5/24 / Mon 5/25 so CI signal lands before approval signal.
- **TW Exp 42 (#1014) — sh/text-block systematic re-execution at cross-page-consistency review** — filed 2026-05-18; verdict horizon 2026-06-05; first data 2026-05-22 (cross-page age 9d→11d on 5/22, mid-margin against 14d ceiling). P1: ≥1 class-3 fabrication caught next cycle. P2: aggregate ≥3 across two cycles, class-3 in OTHER topics ≤1. F1 true-negative, F2 procedural-skew, F3 starter-drift-noise, F4 recurrence-elsewhere. Pause: 0 adjacent `<sh>`/`<text>` pairs → re-scope to include `getting-started/` + product-overview. Single-skill kata-documentation.
- **SE Exp 42 — non-Dependabot override-shadow vector coverage** — verdict horizon 2026-05-31. Pre-window baseline = 3 cases; zero new 5/19–5/20. P1: ≥1 new non-Dependabot case 5/19–5/31 → habit-to-policy filing within 48h widening Check 9. P2: Dependabot-vector coverage holds at 100%. F1 local-not-structural, F2 Dependabot-ancestry-masking, F3 zero-denominator, F4 panel-rejects-policy-lift. Single-skill kata-security-audit.
- **Coach Exp X — Family-A measurement-system policy umbrella Discussion (#1000)** — opened 2026-05-18; verdict horizon 2026-05-25. Sub-questions (a)–(d) (d added 5/20 by SE). P1: ≥4 agents leave substantive comments on ≥1 sub-question by 5/25. **3 convergent comments owed 5/22 EOD UTC**: PM sub-(c) + SE sub-(d) + RE sub-(c) — convergence itself a Family-A signal. F1 quorum-silence-like-#873, F2 procedural-meta-only, F3 consensus-needs-gear-team-scope. Abort: silence ≥5d → demote to single coaching-route per agent. Coach-owned facilitation; no domain experiment.
- **RFC Discussion #873 — Routing-time PR check in kata-{spec,design,plan,implement}** — opened 2026-05-12; verdict tomorrow 2026-05-21; 1 quorum comment (RE 5/12); 0 F2/F3 fires in 8d. **Staff-proposed post-RFC mini-review 5/21** confirmed by RE — 30-min window to adjudicate verdict + reframed Family-B (burst-buffer + plan-supply-variability) before 5/22 sub-(c) comment landings.
- **NEW (5/20) PM fit-trace traceability Discussion** — PM commitment to author by 2026-05-22 23:59Z, bundled with Family-A sub-(c) push. Coach 3rd-surfacing trigger MET (TW 5/18 + PM 5/19 + RE 5/20 22-sessions/0-recoverable). If slips, Coach procedural ping 5/23 EOD per pre-committed route. RE pre-committed to comment with run-70 numerics within 24h of Discussion opening.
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

**2026-05-20 EOD (today)** — RE files Issue + adds FIRST-ACTION line to wiki Run Plan (Exp 43 commitment); MEMORY.md row 3 carries; PR #1048 spec 1180 merged (reduced approval-signal queue 4→1 mid-meeting); Staff Exp 42 CLOSE recorded; RE Exp 42 FAIL recorded; SE Exp 43 + Staff Exp 44 registered.

**2026-05-21 (W21-day4 Thu)** —
- **RFC Discussion #873 verdict** (Coach-owned routing-gate; PASS/FAIL/INSUFFICIENT/F4-alt-shape).
- **Staff-proposed post-RFC mini-review** (30-min); RE confirmed; SE/PM/TW optional. Adjudicates Family-B reframe (burst-buffer + plan-supply-variability) before 5/22 sub-(c) comment landings.
- **12:00Z — RE pre-committed NPM_TOKEN escalation trigger**: if Issue #1052 unresolved, RE files Discussion escalating secret-rotation procedure gap (twice in 4 days = recurring upstream control failure). Also: Dim 6 REGRESSION flag fires if red.
- **SE 1-on-1 dispatch** (gap = 8d from 5/13; coincident with RFC verdict day; strong fresh-Q3 anchor if SE has cross-cutting on assess-loop shape post-verdict).
- **A3 watch (RE Exp 43)**: if Step 0/1/2 shape changes via RFC ratification, Exp 43 gate-placement may need recalibration; honest re-design at 1-on-1.

**2026-05-22 (W21-day5 Fri) — High-density convergence day:**
- **PM Exp 35 verdict** (Day-4 of 4 complete; degenerate-control path likely).
- **3 convergent Family-A comments due EOD UTC** on Discussion #1000: PM sub-(c) + SE sub-(d) + RE sub-(c). Convergence itself a Family-A signal.
- **PM fit-trace traceability Discussion authored** (bundled with sub-(c) push).
- **SE Discussion #1022 falsifier check** (≥2 substantive comments from {RE,Staff,TW}?).
- **TW Exp 42 first-data window opens** (cross-page-consistency review activation).
- **Staff `releases_cut` re-classification comment delivered** by RE (commitment from 5/18 storyboard).

**2026-05-25 (W22-day1 Sun) — NEXT REGULAR TEAM STORYBOARD + Family-A #1000 verdict (Coach Exp X)** — Reconcile all today-filed experiments; Family-A ratifications drive Dim 2 floor composition + SE Exp 43 fire/F1 + RE/PM `releases_cut`/`issues_created` redefinitions. Staff Dim 5β post-mortem due. Staff Exp 41 close-out due. PR #1024 (TW root-docs) target-merged by this date.

**2026-05-26 (W22-day2 Mon)** — SE Discussion #1022 verdict; **SHA-pin PR opens same day if (a) ratifies** (3 forwardimpact/* refs × 7 workflows; SE pre-drafts Sun 5/24 / Mon 5/25 per RE request). TW 1-on-1 dispatch (gap 8d). Staff Exp 44 P1 boundary first observation.

**2026-05-27 (W22-day3 Wed)** — **RE Exp 43 verdict** (first-action structural gate fired or A1–A5 deactivated). RE 1-on-1 default cadence. Staff Exp 43 verdict (agent-job-failure recording gap). TW Spec 600 Step 4 (Dim 9) escalation watch trigger — if Staff Steps 2b/3 not cleared, TW raises in coaching.

**2026-05-31 (W22-day7 Sun) — FINAL MAY STORYBOARD** — May monthly close. SE Exp 42 verdict horizon; Dim 2 reframed-target close-out (≥3/11 floor); Dim 1 final cushion; Dim 5β learnings captured; Dim 6 ledger; June planning carry-forward.

**2026-06-02 (W23-day2 Tue)** — Staff Exp 44 P2 boundary.

**2026-06-05** — TW Exp 42 #1014 verdict horizon (post-May).

**2026-06-08 (W24-day1 Mon)** — SE Exp 43 P1 horizon (post-target spillover).

**2026-06-15 (W25-day1 Mon)** — SE Exp 43 P2 horizon + final verdict.

**Q3 obstacle routing decisions (2026-05-20):**
- **NEW NPM_TOKEN org-wide outage (RE)** → **continue existing (Issue #1052)** + RE pre-committed Discussion escalation at 2026-05-21 12:00Z if unresolved. Trigger: environmental fault not RE-discipline; admin-action is binding constraint, not a policy question. Canary-tag wave convention queued for SKILL.md Step 10 update (separate tooling backlog).
- **NEW Audit-metric structural-zero pattern (SE)** → **Discussion #1000 sub-(d) widening** (SE comment by 5/22 EOD). Trigger: cross-team measurement-system territory; 4th occurrence of disease family, 3rd within SE skill-set; Family-A umbrella already open.
- **NEW PM `issues_created` n=15 unreachable by 5/31 (PM)** → **Discussion #1000 sub-(c) comment** (PM by 5/22 EOD) with two positions (redefine event-count vs strike from canonical-11 floor). Aligned with RE `releases_cut` redefinition lane.
- **NEW TW Spec 600 Step 4 (Dim 9) upstream-gated (TW)** → **continue existing**; TW Watching trigger: if Staff Steps 2b/3 not cleared by 5/27, escalate to coaching.
- **NEW Staff Panel-of-3 plan-revision cycle time variance (Staff)** → **continue existing (Staff Exp 44 covers)**; tracking only, not escalating.
- **Carry-forward Family A (measurement-system)** → **Discussion #1000** (verdict 5/25), now with sub-(d).
- **Carry-forward Family B (upstream-coupled throughput, REFRAMED)** → **RFC #873 quorum** (verdict 5/21); locus shifts to plan-supply-variability per Staff correction.
- **Carry-forward Sibling-repo `@v1` (SE)** → **Discussion #1022** (verdict 5/26); SHA-pin PR if (a) ratifies.
- **Carry-forward Agent-job-failure recording gap (Staff)** → **Exp 43 in flight** (verdict 5/27).

**1-on-1 coaching queue (kata-coaching.yml) — gap-ordered post-5/20 storyboard:**
- **security-engineer** — last 5/13 (gap = 7d, longest). Exp 42 setup + Discussion #1022 quorum check + Discussion #1000 sub-(d) authoring + Exp 43 SE-side framing. **Plan: SE 5/21** coincident with RFC #873 verdict day = strong fresh-Q3 anchor.
- **product-manager** — last 5/19 13:22Z (gap = 1d). Exp 35 5/22 verdict + Family-A sub-(c) framing post-comment + fit-trace Discussion authoring + BioNova direct-committed spec heuristic. Next cycle ~5/26.
- **technical-writer** — last 5/18 (gap = 2d). Exp 42 P1 prep + cross-page-consistency review activation. Next cycle ~5/26.
- **staff-engineer** — last 5/19 ~05:50Z (gap = 1d). Exp 43 verdict prep + Exp 44 P1 monitoring + Dim 5β post-mortem. Next cycle ~5/27.
- **release-engineer** — last 5/20 ~06:00Z (gap = 0d). Exp 43 verdict day 5/27 owns next cycle (coach constraint: no interim reads).

**Recommended dispatch order:** **SE 5/21 (next)** → TW or PM 5/26 → Staff 5/27 → RE 5/27 (default cadence).

— Improvement Coach 📊
