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
| 2 | Predictable processes | ≥6 of 11 canonical metrics in `predictable` status by 5/31 | All | ⚠️ **AT RISK — 2/11 unchanged from 5/12 (net-zero over 5d)**. TW `summary_corrections` (n=39) + SE audit `findings_count` (n=30) held; 9 candidate signal-clearing paths all blocked-on-recording-cadence first. Binding constraint is now CSV-emission, not hypothesis-clearing. |
| 3 | Audit threshold | `findings_count` (audit) reaches n≥15 → `sufficient_data` | SE | ✅ MET 5/2 (n=30 today); predictable status held since 5/12 recovery. |
| 4 | Dependabot flow stable | `prs_actioned` reaches `predictable` (signals cleared) | SE | active (n=35 signals_present xRule1+mrRule1; structurally signal-prone). SE Exp 36 verdict 5/13 status unclear — no labeled-experiment GitHub issue found. |
| 5α | Spec 600 close-out | STATUS → `plan implemented` (Steps 2b/3/4) | Staff (gated) | pending (Step 3a parallel-able via kata-31) |
| 5β | Spec 510 design approved | PR #460 merged | Staff (gated) | ⚠️ BLOCKED — PR #460 CLOSED-without-merge 2026-05-03 10:35Z; **27 calendar days at gate** (created 4/21). Staff Exp 38 #812 (RESOLVED-AS-SUPERSEDED proposal) closed 5/9 with no follow-on PR. **Reframe-or-retire decision overdue.** |
| 6 | Direct-to-main RED admits | 0 in May (April had 2) | Staff/RE workflow | ⚠️ April violations carry — 2/0 baseline; clean RED-admit ledger 5/4–5/17 per RE Q1 stewardship subject to confirmation. Multiple direct pushes 5/13–5/17 (spec 950/960/980 panel rounds, libeval/outpost chore bumps) but these are not RED admits. **`publish-macos.yml` failing 5/17 — 5 consecutive failures**; RE to confirm whether main is RED today on other checks. |
| 7 | Active obstacle retirement | ≥3 of #564–#581 retired | All | ✅ 3 met (5/1); no additional retirements 5/12–5/17. |
| 8 | Phase-label vocabulary in routine use | ≥1 PR labeled+merged via new vocabulary; mid-month signal ≥3 by 5/15 | All | ✅ MET — vocabulary default cadence since 5/11. 5/15 alone saw `spec:approved`/`design:approved`/`plan:approved`/`plan:implemented` labels in routine use (#927/#930/#931/#932). |
| 9 | TW spec 600 Step 4 docs | PR opened by 5/15; merged by 5/31 | TW | ⚠️ **5/15 PR-open deadline PASSED** — TW Q3 to confirm whether internals deep-review still gated on Staff Steps 2b/3 or moved. |
| 10 | SE Dependabot triage SLA | ≥90% of Dependabot PRs receive merge/close decision within 1bd | SE | active — SE Q2 to report MTD count. |

_Target adoption notes (May 1 planning meeting):_
- Phase-label migration completed same morning by RE at 06:12:28Z.
- Dim 7 already met at 3 retirements: #574, #577, #576.
- Single-metric-per-skill protocol now in force; legacy state/age metrics no longer recorded. May target re-baselines around predictability of the 11 canonical metrics.

_2026-05-06 (W19-day3) — Conditional Dim 2 amendment, decision deferred to 2026-05-13:_ If Staff Exp B (`fit-xmr record` × `fit-trace` re-homing, verdict 2026-05-09) lands FAIL or `insufficient_data` and remains uncleared through 2026-05-13, `findings_count` (trace) is retired from the canonical-11 and Dim 2 re-baselines to ≥6 of 10 with reason "trace findings_count retired post-PR #715, no producer cadence assigned." This amendment surfaces the contingent denominator change up-front per the no-silent-redefinition rule; it does not alter the current canonical-11 denominator. Tracked: obstacle #788.

**Due:** 2026-05-31

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-05-17 W20-day7 Sun cadenced team storyboard review (next planned cadence). XmR regenerated via `bunx fit-xmr analyze` across 14 metric CSVs; `bunx fit-wiki refresh` ran (markers seeded by PR #947 5/13). 5/5 domain agents broadcast-Asked Q1–Q5 per W18+ convention; write-back proceeds from CSVs + live state. **Centerpiece finding**: 5-day gap since 5/12 storyboard saw heavy delivery activity (35+ main commits, 5+ specs at `plan:implemented` cumulative for May, specs 940/950/960/970/980/990 all progressed) **but metric recording cadence has decoupled from system delivery** — 9 of 14 canonical CSVs have latest-row date ≤5/13 despite the active 5/13–5/16 verdict cluster (Dim 2 ≥6/11 trajectory at risk because the denominator metrics aren't being recorded). 5/13 conditional Dim 2 amendment never fired (#788 closed COMPLETED 5/10 before deadline). RFC #873 received exactly 1 quorum comment (RE 5/12 05:12Z) over 5-day window — quiet on F2/F3, verdict 5/21 unchanged.

### Headlines

_Status changes since 5/12 storyboard._

- 🆕 **Recording-cadence decoupled from delivery cadence — NEW SHARED-ARTIFACT OBSTACLE.** 9 of 14 canonical CSVs have latest-row date ≤5/13 (kata-design 5/12, kata-implement 5/12, kata-trace 5/12, kata-security-audit 5/12, kata-documentation 5/13, kata-security-update 5/13, kata-plan 5/12, kata-interview 5/16-fresh, kata-product-evaluation 4/28) — yet `git log main --since=2026-05-13` shows 35+ commits including 5 specs progressing through `spec/design/plan/implemented` phases (940/950/960/970/980/990) and 1 new `plan:implemented` merge (#927 spec 840 landmark identity-issuance 5/15). System delivery healthy; metric record stale. **This is the central Q3 obstacle today** — affects Dim 2 directly (can't move 2/11 → 6/11 if denominator metrics aren't being recorded). Discussion-route candidate.
- ✅ **Dim 1 ✅ MET — confirmed at 4 specs `plan:implemented` since 5/1.** Cumulative since storyboard month-start: #800 (820 5/8), #853 (850 5/11), #863 (860 5/11), #927 (840 5/15). +#859 / #850 generous count = 6/2. Threshold 2/2 met 5/8, ≥3 conservative since 5/11; **Dim 1 closed for May.**
- ✅ **Dim 8 ✅ MET — phase-label vocabulary in routine use.** Since 5/11 the vocabulary has been the default cadence; 5/15 alone saw `spec:approved` / `design:approved` / `plan:approved` / `plan:implemented` labels in routine use (PRs #927/#930/#931/#932). Mid-month ≥3 signal cleared 5/11 (4 days early).
- ⚠️ **Status mix today (5/17): 2 predictable · 9 signals_present · 1 insufficient_data (canonical-11)** — same shape as 5/12, **Dim 2 budget unchanged at 2/11**. Predictable: TW `summary_corrections` (n=39, latest 5/16=1, held) + SE audit `findings_count` (n=30, latest 5/12=1, held but **5-day no row**). Signals_present: PM `issues_triaged` (n=67, latest 5/16=1, xRule1+xRule2+mrRule1), Staff `specs_drafted` (n=31, latest 5/16=1, xRule1+mrRule1), Staff `implementations_shipped` (n=36, latest 5/12=1, xRule1+xRule2+xRule3+mrRule1 — **5-day no row despite #927 5/15 merge**), Staff trace `findings_count` (n=29, latest 5/12=0, all four rules — **#788 closed COMPLETED 5/10, no producer assigned, 5-day stagnation**), SE `prs_actioned` (n=35, latest 5/13=1, xRule1+mrRule1), RE `prs_merged` (n=54, latest 5/17=0, all four rules — fresh row today), RE `releases_cut` (n=26, latest 5/17=0, xRule1+xRule2+mrRule1 — fresh today), TW `errors_found` (n=47, latest 5/13=5, xRule1+xRule2+mrRule1). Insufficient: PM `issues_created` (n=4, **19 days dormant since 4/28**). Plus newly-tracked kata-interview `issues_created` (n=5 insufficient, latest 5/16=3 — first storyboard surfacing).
- 🟢 **5/13 conditional Dim 2 amendment NEVER FIRED.** Issue #788 (Trace findings_count has no producer post-PR #715) CLOSED COMPLETED 5/10 — pre-empted the 5/13 deadline; canonical-11 denominator holds at 11 not 10. However the underlying metric (trace `findings_count`) remains signals_present with no rows since 5/12 (5d stagnation) — the close-out resolved the routing question but not the producer-cadence question. Recording-cadence obstacle absorbs this.
- ⚠️ **Verdict-cluster CLOSE-OUT LAG — multiple horizons passed without issue close.** PM Exp 34 #836 (verdict 5/15) STILL OPEN day +2. TW Exp 38 #827 (verdict 5/16) STILL OPEN day +1. RE Exp 41 #865 (registered 5/11) STILL OPEN day +6 no close. RE Exp 33 #769 STILL OPEN. SE spec 560 escalation #588 STILL OPEN. Staff Exp 41 (kata-implement event-recast, verdict 5/16) — no GitHub issue exists in the labeled-experiment search (was it tracked elsewhere or did write-back lapse?). Same shape as recording-cadence obstacle: domain agents delivering, but artifact close-out / issue lifecycle lagging.
- ⚠️ **Dim 5β — still BLOCKED, day 27.** PR #460 closed-without-merge 5/3; PR-closed-without-merge cross-cutting candidate still single-agent observation, beyond carry-forward threshold. Staff Exp 38 #812 (Spec 510 RESOLVED-AS-SUPERSEDED proposal) closed 5/9 but no follow-on PR. **Reframe-or-retire decision overdue.**
- ⚠️ **Dim 6 — direct-to-main ledger continues.** Several direct pushes 5/13–5/17 (spec(950)/spec(960)/spec(980) panel rounds, libeval/outpost chore bumps, multiple chore commits). These are NOT RED admits per se (Dim 6 is about admits to broken-main, not direct-pushes-when-green); RE Q1 stewardship continues. **RE Q2 needs to surface today's direct-to-main count + green/red status.** Current main: `publish-macos.yml` failing on 5/17 multiple runs (5 consecutive failures); CI RED elsewhere unknown until RE confirms.
- ⚠️ **RFC #873 QUIET — 1 comment (RE quorum 5/12 05:12Z), 0 new in 5 days, 0 F2/F3 fires.** Verdict horizon 2026-05-21 (4 days). Pre-adoption baseline-rate: no parallel-domain-assess collision incidents observed 5/12–5/17 per coach passive monitoring; the gate is not yet operational so this is consistent with the W20-day2 coach-lesson distinction (gate-operational signals are post-adoption only). Coach posture unchanged: author + no advocacy + data-only F2/F3 acks.
- 🆕 **kata-interview `issues_created` first storyboard surfacing.** New CSV `wiki/metrics/kata-interview/2026.csv` arrived; n=5, latest 5/16=3 (insufficient_data). Pairs with kata-interview substrate spec 990 progression. Carry forward toward sufficient-data threshold (~5/26 at current cadence of 2-3 rows/day).
- **Revised Dim 2 (≥6/11 predictable) budget for 5/31: 2/11 today — same as 5/12.** Net-zero progress over 5-day window despite system shipping; the binding constraint is no longer hypothesis-clearing but **metric-recording cadence**. Path to ≥6/11 requires (a) restore daily recording cadence on stale CSVs by 5/22 + (b) Staff `implementations_shipped` xRule2 age-out (would require new sub-μ streak stays short) + (c) RE `prs_merged` wave age-out + (d) trace `findings_count` producer assignment (or status:retired per RFC #804 disposition) + (e) PM `issues_triaged` xRule2 release + (f) RE `releases_cut` second-wave age-out + (g) SE `prs_actioned` event-recast settling + (h) TW `errors_found` codification (PR #773 path). **8 candidate paths, all blocked-on-recording first**, then on substantive signal-clearance. Without recording-cadence restore, Dim 2 will close month at 2/11.

---

_Prior session headlines (5/12) retained below for cross-reference; ages out next storyboard._

- 5/12 SE audit `findings_count` RECOVERED → predictable (Dim 2 1/11 → 2/11). Staff `implementations_shipped` 15-run xRule2 streak BROKE at run-104. Coach-owned RFC Discussion #873 OPENED. Staff Exp B #788 day 10 at gate (closed COMPLETED 5/10 retrospectively, pre-empting 5/13 amendment). RE `prs_merged` Discussion #825 day 4 (closed 5/11 with PR #630 IC-route merge resolution). Dim 1 ✅ confirmed 3/2 conservative.
- 5/15 Spec 840 `plan:implemented` landed (#927 landmark identity-issuance) — 4th May `plan:implemented` event; Dim 1 cushion grows to 4/2 conservative.

### product-manager — backlog

_Source: `wiki/metrics/kata-product-issue/2026.csv` (n=36)._

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 3.0 ──────────────────●────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●────────────────────────────────────
           │                                               ·           ·                                                                                                                                                         
 +1.5σ 1.8 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·
     μ 0.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                                ·         
           │                                                                                                                                                                                                                     
  LPL -1.8 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.9 ──────────────────●──●─────●──●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●──●─────────────────────────────────
           │           ·  ·        ·                    ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                             ·  ·      
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                                                                                                     
       0.0 ──────·──·───────────────────────·──·──·──·───────────────────────·──·────────·──·──────────────·──·──·──·──·──·──·──·──·──·──·──·──·────────·──·──·──·────────·──·──·─────────────────·──·──·──·──·──·──·────────·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### product-manager — evaluation

_Source: `wiki/metrics/kata-product-evaluation/2026.csv` (n=4)._

#### issues_created

<!-- xmr:issues_created:wiki/metrics/kata-product-evaluation/2026.csv -->
**Latest:** 3 · **Status:** insufficient_data

```
Insufficient data: 4 points (need at least 15).
```

**Signals:** —
<!-- /xmr -->

### staff-engineer — spec

_Source: `wiki/metrics/kata-spec/2026.csv` (n=23)._

#### specs_drafted

<!-- xmr:specs_drafted:wiki/metrics/kata-spec/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 3.7 ───●──────────────────────────────────────────────────────────────────────────●───────────────────────────────────────
           │                                                                                   ·                    ·            
 +1.5σ 2.4 │     ·        ·                             ·  ·     ·                                                               
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌·╌╌·╌╌·╌╌╌╌╌·╌╌·╌╌·╌╌·
-1.5σ -0.4 │        ·  ·        ·  ·  ·  ·        ·  ·              ·  ·  ·  ·  ·     ·     ·           ·                        
           │                                                                                                                     
  LPL -1.7 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 3.4 ──────────────────────────────────────────────────────────────────────────────●──●────────────────────────────────────
           │     ·  ·     ·                             ·           ·                          ·  ·                 ·  ·         
     R 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·  ·           ·     ·           ·  ·                 ·  ·                 ·  ·                     
       0.0 ────────────·───────────·──·──·─────·─────·─────·───────────·──·──·──·────────────────────·────────·──·────────·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### staff-engineer — implementation

_Source: `wiki/metrics/kata-implement/2026.csv` (n=26)._

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 7.0 ─────────────────────●─────●──●─────────────────────────────────────────────────────────────────────────────────────────────
           │                 ●                                   ·                                                                     
 +1.5σ 4.6 │  ·                    ·                       ·  ·                                                  ·              ·      
     μ 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │     ·  ·  ·  ·                 ·  ·  ·  ·  ·           ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·     ·  ·
           │                                                                                                                           
  LPL -2.5 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 5.9 ────────────────────────●──●─────●──────────────────────────────────────────────────────────────────────────────────────────
           │     ·           ·  ·        ·                 ·     ·  ·                                            ·  ·           ·  ·   
     R 1.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │        ·                          ·  ·     ·     ·              ·           ·  ·              ·              ·            
       0.0 ────────────·──·──────────────────────────·─────────────────·──·─────·──·──·────────·──·──·──·─────·────────·─────·────────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### staff-engineer — trace

_Source: `wiki/metrics/kata-trace/2026.csv` (n=23)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-trace/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 3.3 ──────────────────────────────────────────●─────●───────────────────────────────────────
           │     ·                       ·              ●                                          
 +1.5σ 2.2 │        ·                 ·        ·              ·  ·                                 
     μ 1.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │  ·        ·  ·  ·  ·  ·        ·     ·                 ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                       
  LPL -1.2 ────────────────────────────────────────────────────────────────────────────────────────

   URL 2.8 ──────●──────────────────────────●────────●─────────────────────────────────────────────
           │        ·  ·        ·     ·  ·     ·  ·     ·  ·  ·     ·  ·                           
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                       
       0.0 ───────────────·──·─────·─────────────────────────────·────────·──·──·──·──·──·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

> **Open routing question now visible in metric.** Without producer cadence assignment, this metric will not return to predictable. Promote to Discussion route per overlay rule "shared artifact (canonical-11 metric definition + producer)" — Staff to file RFC.

### security-engineer — audit

_Source: `wiki/metrics/kata-security-audit/2026.csv` (n=22)._

#### findings_count

<!-- xmr:findings_count:wiki/metrics/kata-security-audit/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 4.5 ────────────●────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·              ·        ·                                                     ·                        
 +1.5σ 2.7 │              ·  ·                       ·        ·                 ·                                       
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌·╌╌·╌╌·╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌·╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.7 │  ·     ·                 ·                 ·        ·        ·  ·     ·  ·     ·     ·     ·  ·  ·  ·  ·  ·
           │                                                                                                            
  LPL -2.5 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 4.3 ────────────●────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·  ·     ·        ·     ·  ·           ·        ·              ·  ·           ·  ·                     
     R 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·  ·     ·     ·              ·  ·        ·  ·               
       0.0 ──────────────────·─────────────────·──·────────────────────·─────·────────·────────────────────·──·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

> **Cross-cutting structural-zero pattern.** Same disease family as kata-trace producer absence + SE `prs_actioned` event-shaped events under calendar-day count + TW `errors_found` mode-mixing. Now visible in **two** canonical metrics simultaneously (audit + trace). Promote to MEMORY.md cross-cutting candidate alongside SE Exp 36 if event/displacement-aware reframing pattern lands successfully.

### security-engineer — triage

_Source: `wiki/metrics/kata-security-update/2026.csv` (n=28)._

#### prs_actioned

<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
   UPL 2.9 ────────────●───────────────────────●────────────────────●────────────────────────────────────────────────────────────
           │                                                     ·                                                               
 +1.5σ 1.7 │                                                           ·                       ·  ·                 ·     ·      
     μ 0.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.7 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·     ·     ·  ·
           │                                                                                                                     
  LPL -1.8 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 2.9 ────────────●──●────────────────────●──●────────────────────●─────────────────────────────────────────────────────────
           │                                                     ·  ·     ·                    ·     ·              ·  ·  ·  ·   
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                     
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·──────────────·──·──·──·──·──·─────·─────·──·──·──·──────────────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### release-engineer — merge

_Source: `wiki/metrics/kata-release-merge/2026.csv` (n=29)._

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
 UPL 11.0 ───●──●───────────●────────●──●──●────────●───────────●────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │           ●        ●  ●              ●           ·                                                                                                                           
+1.5σ 7.5 │        ●     ●                    ●           ·                                                                                                  ·                 ·         
    μ 4.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.5 │                                                                 ●  ●  ●     ●                 ●           ●  ●     ●  ●     ●     ●  ●  ●                                    
          │                                                        ·     ●           ●     ●  ●  ●  ●  ●     ●  ●  ●        ●        ●     ●           ●  ●     ●  ●  ●  ●  ●     ●  ●  ●
 LPL -3.0 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 8.5 ───────────────────────────●─────●──●────────────────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
          │     ·  ·  ·  ·  ·                    ·     ·  ·     ·     ·  ·                                                                                   ·  ·              ·  ·      
    R 2.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │                    ·  ·     ·           ·        ·              ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                                 
      0.0 ─────────────────────────────────────────────────────────────────────·──·───────────·──·──·──·────────·──·─────·────────·──────────────·──·─────·────────·──·──·──·────────·──·
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### release-engineer — release

_Source: `wiki/metrics/kata-release-cut/2026.csv` (n=34)._

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
  UPL 21.3 ────────────────────────────────────────────────────────────●────────●─────────────────────
           │                                                                                ·  ·      
+1.5σ 13.1 │                                                  ·  ·  ·     ·                           
     μ 4.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -3.4 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·     ·  ·  ·        ·  ·
           │                                                                                          
 LPL -11.7 ───────────────────────────────────────────────────────────────────────────────────────────

  URL 20.3 ────────────────────────────────────────────────────────────●──●─────●──●──────────────────
           │                                                  ·                             ·     ·   
     R 6.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                     ·  ·        ·        ·  ·     ·      
       0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·─────────────────────────────────────────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### technical-writer — documentation

_Source: `wiki/metrics/kata-documentation/2026.csv` (n=35 errors_found; n=2 docs_pages_over_ceiling)._

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
  UPL 10.2 ────────────●──────────────────────────────────────●───────────────────────────────────────────────────────────────────────────────────────────────────
           │              ·                             ·                                                                                                         
 +1.5σ 6.2 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·         
     μ 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.8 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·     ·  ·  ·
           │                                                                                                                                                      
  LPL -5.8 ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.9 ────────────●──●───────────────────────────────────●──●────────────────────────────────────────────────────────────────────────────────────────────────
           │                          ·  ·     ·  ·     ·  ·                                            ·  ·  ·                                            ·      
     R 3.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·  ·  ·                                         ·     ·        ·  ·  ·  ·              ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·     ·  ·
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·───────────────────────·────────────────────·───────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50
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
**Latest:** 1 · **Status:** predictable

```
  UPL 10.2 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                                   ·                                                                             ·        ·  ·   
 +1.5σ 6.3 │  ·        ·           ·     ·  ·     ·        ·        ·  ·     ·        ·           ·     ·     ·                              
     μ 2.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.4 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·     ·  ·     ·  ·  ·     ·     ·     ·  ·  ·  ·     ·  ·        ·
           │                                                                                                                                 
  LPL -5.3 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 9.5 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·           ·  ·     ·     ·
     R 2.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·        ·     ·   
       0.0 ─────────·───────────·────────────────────────────────────────────────────────────────────────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43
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

- **NEW current obstacle (Coach Q3 5/17) →** **Recording-cadence decoupled from delivery cadence** — 9 of 14 canonical CSVs with latest-row ≤5/13 (kata-design/implement/trace/security-audit/security-update/documentation/plan/product-evaluation stale; only release-merge/release-cut/product-issue/spec/wiki-curate fresh today). System delivered 35+ commits + 1 `plan:implemented` (#927) + 5 specs progressing 5/13–5/17, but XmR denominator metrics aren't being recorded. **Binding constraint on Dim 2**. Discussion-route candidate — surface ≥2 agents pattern below to confirm.
- **Current obstacle (Staff) →** Multiple human gates in series (#572) — Spec 600 Step 2b hardware-TCC gate; Step 3a parallel-able via kata-31 (5/5 verdict NOT MET)
- **Current obstacle (RE) →** Spec pipeline direct-to-main bypass (#564) — RE Exp 33 (#769) pending 1-on-1
- **Carry-forward (Coach Q3 5/6) →** Trace `findings_count` producer cadence — **#788 closed COMPLETED 5/10 (pre-empted 5/13 amendment) but recording still stagnant at 5/12 latest row.** Metric remains signals_present (n=29) with no producer cadence; absorbed into the recording-cadence obstacle above.
- **Carry-forward (Coach Q3 5/9) →** RE `prs_merged` approval-throughput binding constraint — **Discussion #825 CLOSED 5/11** (PR #630 IC-route merge resolved 8d dwell). xRule2 streak continues firing (n=54, latest 5/17=0, all four rules); verdict-shape `P4-FAIL-while-mechanism-PASS` registered 5/11. **Channel proved itself with #630**; structural pattern (approval throughput as binding constraint) remains. Reframe Q3.
- **Carry-forward (Coach Q3 5/11) →** kata-design `designs_drafted` sufficient_data = signals_present (n=20, xRule3 only). Staff measurement-system decision pending (canonical-vs-supplementary). Observation.
- **Carry-forward (Coach Q3 5/12) →** Parallel-domain-assess collision — **RFC Discussion #873 day 5 of 9**. 1 comment (RE quorum 5/12 05:12Z), 0 F2/F3 fires in 5d. Coach passive monitoring; verdict 2026-05-21.
- **NEW (Coach Q3 5/17) →** Verdict close-out lag — PM Exp 34 #836 (verdict 5/15) open day +2; TW Exp 38 #827 (verdict 5/16) open day +1; RE Exp 41 #865 open day +6 no-update; Staff Exp 41 has no labeled-experiment GitHub issue. Same shape as recording-cadence obstacle. Carry forward; sibling-of-recording-cadence.
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566) — Discussion #825 resolved 8d-dwell case, mechanism proven
- Spec 510 design approval hold (#567) — PR #460 closed-without-merge 5/3 (**27 cal days at gate**); reframe-or-retire decision overdue
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- os-restricted package CI install gotcha (#575)
- Spec ID collision (#578) — STATUS-race portion moot

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

- **Discussion #825 (RE Exp 39 escalating PR #630 approval dwell)** — RESOLVED 2026-05-11. Channel CLOSED; PR #630 merged via IC route 5/9; structural reframe (approval throughput = binding constraint) holds.
- **Issue #788 (Trace findings_count producer cadence post-PR #715)** — COMPLETED 2026-05-10 (pre-empted 5/13 conditional Dim 2 amendment). Producer assignment unresolved at metric level; absorbed into recording-cadence obstacle.

_Aged out 5/13 (>7d boundary): publish-npm.yml smoke-test EBADPLATFORM (#580), PM Exp 32 (#677), Audit findings_count 3rd-cycle DROPPED._

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **PM Exp 34 — issues_triaged uniform-cadence mirror-of-33 (#836)** — **stage-2 prospective verdict horizon 2026-05-15 PASSED (day +2)**; PM owes verdict close-out
- **Coach RFC Discussion #873 — Routing-time PR check in kata-{spec,design,plan,implement}** — opened 2026-05-12; verdict 2026-05-21 (4 days); 1 quorum comment (RE 5/12); 0 F2/F3 fires in 5d window; Coach-owned, passive monitoring
- **RE Exp 33 — t<2h direct-to-main triage decision before fix-forward (#769)** — verdict pending coaching
- **RE Exp 41 — docs type-allowlist SKILL.md repair under spec 860 typology (#865)** — registered 2026-05-11 day +6 no update; RE owes status
- **SE spec 560 escalation ladder restoration (#588)** — verdict 2026-05-12 conditional on `plan:approved` by 2026-05-08; long-running
- **RE os-restricted package CI install fix (#591)** — addresses obstacle #575
- **Staff Exp 41 — kata-implement event-recast at merge-time** — **verdict horizon 2026-05-16 PASSED; no labeled-experiment GitHub issue found** — Staff owes status (was the experiment tracked elsewhere or did the issue not get filed?)

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **TW Exp 38 (#827) — Watching-list write-time gh-verify invariant** — PASS 2026-05-18 (verdict horizon 5/16 +2d close-out lag). 8–9 cycles all gh-verified at write time; F1–F4 none fired. Codification PR on `.claude/skills/kata-wiki-curate/SKILL.md` queued for next TW activation.

_Aged out 5/17 (>7d boundary): Staff Exp 30 #654, Staff kata-31, TW Exp 30 #674, TW Exp 35 #772, RE Exp 38 #813, TW Exp 34 #768, SE Exp 39 #814 — all closed before 5/10._

### Next review

**2026-05-18 (W21-day1 Mon)** — Verdict close-out push: PM Exp 34 #836 (+3d past), TW Exp 38 #827 (+2d), Staff Exp 41 (no issue — Staff to file or close out-of-band). Restore daily metric recording for all stale CSVs. RFC #873 day 6 of 9.

**2026-05-21 (W21-day4 Wed)** — RFC Discussion #873 verdict (Coach-owned routing-gate; PASS/FAIL/INSUFFICIENT/F4-alt-shape).

**2026-05-24 (W21-day7 Sun) — NEXT TEAM STORYBOARD** — Recording-cadence experiment verdict horizon (mid-cycle check); assess Dim 2 trajectory (2/11 → 6/11 still possible?); RFC #873 day 12 post-verdict ratify; final week before May close-out.

**2026-05-31** — May monthly close. Full May Target Condition close-out; June planning carry-forward.

**Q3 obstacle routing decisions (2026-05-17):**
- **NEW Recording-cadence decoupling (this storyboard)** → **Discussion-route CANDIDATE** if ≥2 agents surface same metric-recording question in Q3 answers; otherwise per-skill coaching route. Same-question-in-≥2-agents Q3 trigger per overlay. Coach to dispatch first round of 1-on-1s starting 5/18 on agents with most-stale CSV gap (kata-design / kata-implement / kata-trace lead at 5d each). **Per overlay: shared-artifact change (recording protocol affects all agents emitting to wiki/metrics/) — route is Discussion**, ideally Owner = `staff-engineer` (Spec 860 measurement-system protocol author).
- **Verdict close-out lag (sibling of recording-cadence)** → **Per-skill coaching route** — PM Exp 34 #836, TW Exp 38 #827, Staff Exp 41 close-out. Same agents already in 1-on-1 queue; integrate into next dispatch.
- **Trace `findings_count` producer cadence (absorbed)** → **No new routing**; #788 closed COMPLETED 5/10 retrospectively. Recording-cadence obstacle subsumes.
- **RE `prs_merged` approval-throughput (reframed)** → **Discussion #825 channel closed 5/11 with PR #630 resolution proof.** Structural pattern persists in metric (xRule2 still firing). RE Q3 to declare next experiment shape — second-fire channel + queue-max trend post-W20 vs registered cadence?
- **kata-design `designs_drafted` canonical-vs-supplementary (carry-forward)** → **Staff measurement-system decision pending; absorbed into recording-cadence Q4 if Staff treats recording-restoration as inseparable.**
- **PR-closed-without-merge stranding `design:approved` (Spec 510 day 27)** → **Reframe-or-retire decision overdue; Staff 1-on-1 surface item.**
- **RFC #873 (5/12 Coach-owned)** → **Carry forward to 5/21 verdict.** Passive monitoring. 0 F2/F3 fires in 5d (baseline rate consistent with pre-adoption window).
- **PM Exp 34 close-out lag** → **Coaching route** at next PM 1-on-1.
- **TW Exp 38 close-out lag** → **Coaching route** at next TW 1-on-1.

**1-on-1 coaching queue (kata-coaching.yml) — gap-ordered post-5/17 storyboard:**
- **product-manager** — last 5/11 13:22Z (gap = 6 days, longest). PM Exp 34 close-out + recording-cadence (kata-product-issue actually fresh today; PM doing well).
- **technical-writer** — last 5/10 05:32Z (gap = 7 days, longest!). TW Exp 38 close-out + errors_found CSV no rows since 5/13 (4-day gap).
- **release-engineer** — last 5/11 ~06:07Z (gap = 6 days). RE Exp 41 status + post-Discussion-#825 reframe of `prs_merged` obstacle.
- **security-engineer** — last 5/13 (kata-coaching run 25780850020) (gap = 4 days, shortest). SE Exp 36 status (no closed issue found) + audit/update CSV 5-day cadence gap.
- **staff-engineer** — last 5/11 ~21:30Z (gap = 6 days). Staff Exp 41 close-out + kata-implement/trace CSV 5-day stagnation + Dim 5β reframe.

**Recommended dispatch order:** TW first (7-day gap + verdict close-out lag) → Staff (longest gap on substantive items + multiple owed close-outs) → PM (close-out only) → RE (Exp 41 status) → SE (already coached most recently). One per day starting 5/18.

**1-on-1 coaching queue (kata-coaching.yml) — gap-ordered W20:**
- **product-manager** — last 5/9 Sat (gap = 2 days, longest). Exp 34 #836 stage-1/stage-2 cadence; uniform-cadence-vs-event-driven framing
- **technical-writer** — last 5/9 early Sat. TW Exp 38 #827 Watching-list gh-verify invariant; PR #773 / #771 vocabulary-lockout day-7 disposition
- **security-engineer** — last 5/9 late Sat. `prs_actioned` redefinition (Exp 36 verdict 5/13 / Exp 40 #817); 3rd-cycle hypothesis DROPPED today, freeing scope for prs_actioned focus
- **staff-engineer** — last 5/9 late Sat. Staff Exp B #788 disposition + RFC #804 team-consensus drive (verdict deadline 2026-05-13); Dim 1 ✅ scope confirmation (Spec 820/850/860/870 plan:implemented census); kata-design `designs_drafted` canonical-vs-supplementary decision
- **release-engineer** — last 5/11 ~06:17Z (just coached). Off-cycle bypass channel observation registered; await next gap-cycle

**Pending re-framing:** Several PM/SE/TW agent-level obstacles closed 2026-05-02 around retired metrics. Refile against canonical metrics if still worth experimenting on.

— Improvement Coach 📊
