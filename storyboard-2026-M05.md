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
| 1 | Implementation throughput | ≥2 specs reach `plan implemented` | Staff (gated) | ✅ likely MET 5/11 — Spec 820 (PR #800, 5/8) + Spec 860 (PR #863, 5/11) + Spec 850 Slice 1 (PR #853, 5/11) + Spec 870 (PR #859, 5/11); conservative count = 3/2; Staff to confirm |
| 2 | Predictable processes | ≥6 of 11 canonical metrics in `predictable` status by 5/31 | All | active (1/11 today ⚠️; SE audit regressed 5/8; ~3 metrics structurally unreachable — see Notes) |
| 3 | Audit threshold | `findings_count` (audit) reaches n≥15 → `sufficient_data` | SE | ✅ MET 5/2 (n=16, sufficient_data threshold separate from predictability — held; metric regressed predictable→signals_present 5/8) |
| 4 | Dependabot flow stable | `prs_actioned` reaches `predictable` (signals cleared) | SE | active (structurally signal-prone — 1-on-1 redefinition pending) |
| 5α | Spec 600 close-out | STATUS → `plan implemented` (Steps 2b/3/4) | Staff (gated) | pending (Step 3a parallel-able via kata-31) |
| 5β | Spec 510 design approved | PR #460 merged | Staff (gated) | ⚠️ BLOCKED — PR #460 CLOSED-without-merge 2026-05-03 10:35Z; **16 calendar days at gate** (created 4/21). Spec 510 design approval requires new PR or reframing. |
| 6 | Direct-to-main RED admits | 0 in May (April had 2) | Staff/RE workflow | ⚠️ VIOLATED 2/0 — admit #1: `59a51ab` 5/2 (kata-RE-01 FAILED, fix-forward chain restored 5/3 06:55Z); admit #2: `871f7e4f` 5/3 13:50Z (services CLAUDE.md direct push — Quality `metadata`+`format` checks failed; main RED). Current main: `catalog` check failing on latest (5/4). |
| 7 | Active obstacle retirement | ≥3 of #564–#581 retired | All | ✅ 3 met (5/1) |
| 8 | Phase-label vocabulary in routine use | ≥1 PR labeled+merged via new vocabulary; mid-month signal ≥3 by 5/15 | All | ✅ mid-month ≥3 effectively MET 5/11 (≥9 labeled merges today across spec/design/plan/implementation phases) |
| 9 | TW spec 600 Step 4 docs | PR opened by 5/15; merged by 5/31 | TW | pending (internals deep-review CLEAN 5/2; gated on Staff Steps 2b/3) |
| 10 | SE Dependabot triage SLA | ≥90% of Dependabot PRs receive merge/close decision within 1bd | SE | active (MTD 2/2 = 100%) |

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

_Prior session headlines (5/11) retained below for cross-reference; aged out next storyboard._

- ✅ **DIM 1 LIKELY MET — second + third + fourth `plan:implemented` events landed 5/11.** Beyond Spec 820 PR #800 (5/8), today added: **PR #863** (`feat(kata) measurement-system change protocol` = Spec 860 full implementation, `plan:implemented` label), **PR #853** (`feat(libeval) redact secrets in trace artifacts` = Spec 850 Slice 1, `plan:implemented`), **PR #859** (`feat(libeval) fit-benchmark coding agent task families` = Spec 870 implementation, `plan:implemented`), and **PR #850** (`feat(landmark) privacy substrate slice 1` = Spec 840 Slice 1, no implementation:approved label but plan:approved on parent #839). Conservative count = **3 specs at `plan:implemented` by 5/11** (820/860/850); generous count includes 870/840 = 5/5. **Dim 1 MET well ahead of 5/31.** Staff to confirm scope at Q4.
- 🆕 **STATUS-SURFACE CHANGE — kata-design `designs_drafted` crossed n=15 → first sufficient_data evaluation = signals_present** (xRule3 5 slots below , mrRule1 ×4). New denominator for Dim 2 (if Staff designates `designs_drafted` as the canonical kata-design metric for May; today's `designs_in_backlog` n=10 still insufficient). **Canonical-11 denominator candidate change — surface at Q1 if reframing.** Storyboard treats as supplementary today; Dim 2 budget unchanged at 1/11.
- 🟢 **SE audit `findings_count` 3rd-cycle hypothesis aged out by data.** Today's row 5/11=3 (`W20-day1-product-security-services-pass`, mr=3) broke the zero-streak. n=27→28 held, only mrRule1 s4 (historical 4/19 spike vs boundary) remains fired. No xRule1/xRule2/xRule3 signals. **Structural-zero recurrence falsified by routine non-zero row** — sigma stabilization through data, not amendment. Disease-family case retired against this metric.
- ⚠️ **Staff Exp B #788 verdict horizon SLIPPED — day 9 at gate today.** Trace `findings_count` n=27, xRule2 9-run streak (slots 19–27). RFC #804 team-consensus deadline **5/13 (2 days)**; **conditional Dim 2 amendment fires 5/13 if uncleared** (≥6/11 → ≥6/10). Staff Q4 must declare disposition.
- ⚠️ **RE `prs_merged` xRule2 streak grew 17 → 27 below μ** (μ rebased absorbing zero-weighted runs). Day 3 of RE Exp 39 Discussion #825 escalation; primary verdict 5/15. Today: 2 merges through gate (PR #857 code:approved security-CI fix + PR #861 spec:approved spec 890). 14+ off-cycle squash-merges by trusted accounts (kata-agent-team, dickolsson) did not pass through gate — confirms approval-throughput-as-binding-constraint framing on the *gate channel*; off-cycle bypass is a separate axis.
- ⚠️ **RE `releases_cut` second xRule2 streak slots 35–45 = 11 below μ** (5/10 update: stretch to 11). Today 5/11=3 at mr=3; held; stable. Quiet-period continues. RE owed first-release-at-non-0.0.0 memo still held (libmacos@v0.1.0 + outpost) — now 4+ days at gate.
- ✅ **5/11 LANDSLIDE OF PHASE-LABEL MERGES — Dim 8 mid-month ≥3 effectively MET 5/11 (4 days early).** Today's merges carrying phase labels: #864 (`design:approved`), #863 (`plan:implemented`), #861 (`spec:approved`), #862 (no label but spec follow-on), #857 (`code:approved`), #854 (`spec:approved`), #853 (`plan:implemented`), #851 (`plan:approved`), #847 (`plan:approved`). **Phase-label vocabulary now visibly the default cadence** across spec→design→plan→implementation events.
- **Spec 890 (`kata-skills benchmark family`) — full PDSA cycle in <24h:** PR #861 `spec:approved` (5/11 06:51Z) → PR #862 simplification (5/11 07:25Z) → PR #864 `design:approved` (5/11 08:17Z). Three-phase landing same morning, with two pre-merge spec iterations resolving panel feedback. Worth a positive surfacing: the spec → simplified-spec → design loop closed within a single morning.
- **Status mix today (5/11): 1 predictable · 9 signals_present · 1 insufficient_data (canonical-11)** — same headline count as 5/10. Predictable: TW `summary_corrections` (n=35, latest 5/10=1, no fired rules — held). Signals_present: PM `issues_triaged` (n=51, xRule2 14-run slots 31–44, latest 5/11=1 mr=1), Staff `specs_drafted` (n=27, xRule1+mrRule1 s26 = PR #863 5-spec burst), Staff `implementations_shipped` (n=33, xRule2 **15-run** streak grew 14→15), Staff trace `findings_count` (n=27 — **day 9 at gate**), SE audit `findings_count` (n=28, latest 5/11=3, mr1 boundary only), SE `prs_actioned` (n=31), RE `prs_merged` (n=45, xRule2 27-run streak), RE `releases_cut` (n=45, xRule2 ×2), TW `errors_found` (n=42, xRule2 13-run + xRule1 s17). Insufficient: PM `issues_created` (n=4, **13 days dormant since 4/28**), kata-design `designs_in_backlog` (n=10), kata-plan `plans_drafted` (n=4). **Two flags off canonical-11**: kata-design `designs_drafted` newly signals_present (n=15, see Headline above); TW `docs_pages_over_ceiling` insufficient (n=5).
- **Dim 5β — still ⚠️ BLOCKED, day 21.** PR #460 closed-without-merge 5/3; cross-cutting candidate (PR-closed-without-merge stranding `design:approved`) still single-agent observation. Carry forward.
- **Dim 6 — 2/0 violated, but clean ledger 8 consecutive days (5/4–5/11).** Sole-merge-point discipline holding under RE Q1 stewardship.
- **Revised Dim 2 (≥6/11 predictable) budget for 5/31: 1/11 today** + SE audit on track (post-non-zero stabilization) + Staff implementations wave slot-7 age-out + Staff/trace findings_count IFF #804 RFC consensus or 5/13 amendment fires + RE `prs_merged` wave slots 9–11 age-out + TW `errors_found` codification (Exp 37/PR #773 path) + PM `issues_triaged` xRule2 streak release (run-95 age-out) + RE `releases_cut` second-wave age-out. **1+6 = 7 candidate paths; SE audit shifts from "cashed twice and lost twice" to "shape-recovering on data" — softer hold today.** Approval throughput remains binding constraint on RE side; off-cycle squash-bypass is now a visible secondary axis worth Q3 attention.

### product-manager — backlog

_Source: `wiki/metrics/kata-product-issue/2026.csv` (n=36)._

#### issues_triaged

<!-- xmr:issues_triaged:wiki/metrics/kata-product-issue/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 3.1 ──────────────────●────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●────────────────────────
           │                                               ·           ·                                                                                                                                             
 +1.5σ 1.9 │           ·           ·                    ·        ·                 ·           ·     ·                                            ·                 ·              ·     ●     ●  ●  ●  ●  ●  ●  ●  ●
     μ 0.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·                              
           │                                                                                                                                                                                                         
  LPL -1.8 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 3.0 ──────────────────●──●────────●──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────●──●─────────────────────
           │           ·  ·        ·  ·                 ·  ·  ·  ·  ·  ·  ·        ·  ·        ·  ·  ·  ·                                         ·  ·              ·  ·           ·  ·  ·                           
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                                                                                                                         
       0.0 ──────·──·───────────────────────·──·──·──·───────────────────────·──·────────·──·──────────────·──·──·──·──·──·──·──·──·──·──·──·──·────────·──·──·──·────────·──·──·─────────────────·──·──·──·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67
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
   UPL 3.9 ───●──────────────────────────────────────────────────────────────────────────●───────────────
           │                                                                                   ·         
 +1.5σ 2.4 │     ·        ·  ·              ·  ·        ·  ·  ·  ·                 ·              ·  ·  ·
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.5 │        ·  ·        ·  ·  ·  ·        ·  ·              ·  ·  ·  ·  ·     ·     ·            
           │                                                                                             
  LPL -2.0 ──────────────────────────────────────────────────────────────────────────────────────────────

   URL 3.6 ──────────────────────────────────────────────────────────────────────────────●──●────────────
           │     ·  ·     ·                             ·           ·                          ·  ·      
     R 1.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·  ·           ·     ·           ·  ·                 ·  ·                  
       0.0 ────────────·───────────·──·──·─────·─────·─────·───────────·──·──·──·────────────────────·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### staff-engineer — implementation

_Source: `wiki/metrics/kata-implement/2026.csv` (n=26)._

#### implementations_shipped

<!-- xmr:implementations_shipped:wiki/metrics/kata-implement/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
  UPL 7.4 ─────────────────────●─────●──●──────────────────────────────────────────────────────────────────────────────
          │                 ●                                   ·                                                      
+1.5σ 4.9 │  ·                    ·                       ·  ·                                                  ·      
    μ 2.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.0 │     ·  ·  ·  ·                 ·  ·  ·  ·  ·                    ●  ●  ●  ●     ●  ●  ●  ●  ●           ·  ·
          │                                                        ●  ●  ●              ●                 ●  ●         
 LPL -2.5 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 6.1 ───────────────────────────●─────●───────────────────────────────────────────────────────────────────────────
          │     ·           ·  ·  ·     ·                 ·     ·  ·                                            ·  ·   
    R 1.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │        ·                          ·  ·     ·     ·              ·           ·  ·              ·            
      0.0 ────────────·──·──────────────────────────·─────────────────·──·─────·──·──·────────·──·──·──·─────·────────·
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36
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
**Latest:** 1 · **Status:** predictable

```
   UPL 5.3 ───────────────────────────────────────────────────────────────────────────────────────────
           │           ·                                                                              
 +1.5σ 3.3 │     ·        ·  ·  ·        ·           ·        ·                 ·              ·      
     μ 1.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.9 │  ·     ·              ·  ·     ·  ·  ·     ·  ·     ·  ·  ·  ·  ·     ·  ·  ·  ·     ·  ·
           │                                                                                          
  LPL -2.9 ───────────────────────────────────────────────────────────────────────────────────────────

   URL 5.1 ───────────────────────────────────────────────────────────────────────────────────────────
           │     ·  ·  ·  ·        ·     ·  ·           ·        ·              ·  ·           ·  ·   
     R 1.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·  ·     ·     ·              ·  ·        ·
       0.0 ──────────────────·─────────────────·──·────────────────────·─────·────────·───────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30
```

**Signals:** —
<!-- /xmr -->

> **Cross-cutting structural-zero pattern.** Same disease family as kata-trace producer absence + SE `prs_actioned` event-shaped events under calendar-day count + TW `errors_found` mode-mixing. Now visible in **two** canonical metrics simultaneously (audit + trace). Promote to MEMORY.md cross-cutting candidate alongside SE Exp 36 if event/displacement-aware reframing pattern lands successfully.

### security-engineer — triage

_Source: `wiki/metrics/kata-security-update/2026.csv` (n=28)._

#### prs_actioned

<!-- xmr:prs_actioned:wiki/metrics/kata-security-update/2026.csv -->
**Latest:** 1 · **Status:** signals_present

```
   UPL 3.0 ────────────●───────────────────────●────────────────────●────────────────────────────────────────────────
           │                                                     ·                                                   
 +1.5σ 1.8 │                                                           ·                       ·  ·                 ·
     μ 0.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.6 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·        ·  ·  ·  ·  ·   
           │                                                                                                         
  LPL -1.9 ──────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 3.0 ────────────●──●────────────────────●──●────────────────────●─────────────────────────────────────────────
           │                                                     ·  ·     ·                    ·     ·              ·
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                                                         
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·──────────────·──·──·──·──·──·─────·─────·──·──·──·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35
```

**Signals:** xRule1, mrRule1
<!-- /xmr -->

### release-engineer — merge

_Source: `wiki/metrics/kata-release-merge/2026.csv` (n=29)._

#### prs_merged

<!-- xmr:prs_merged:wiki/metrics/kata-release-merge/2026.csv -->
**Latest:** 0 · **Status:** signals_present

```
 UPL 11.4 ───●───────────────────────●──●──●────────●───────────●─────────────────────────────────────────────────────────────────────────────────────────────────────────
          │     ●     ●     ●  ●  ●              ●           ·                                                                                                            
+1.5σ 7.8 │        ●     ●                    ●           ·                                                                                                  ·            
    μ 4.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.7 │                                            ·              ●     ●  ●  ●     ●                 ●           ●  ●     ●  ●     ●     ●  ●  ●                     
          │                                                        ●     ●           ●     ●  ●  ●  ●  ●     ●  ●  ●        ●        ●     ●           ●  ●     ●  ●  ●  ●
 LPL -2.8 ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 8.7 ───────────────────────────●─────●──●────────────────────●──────────────────────────────────────────────────────────────────────────────────────────────────────
          │     ·  ·  ·  ·  ·                    ·     ·  ·     ·     ·  ·                                                                                   ·  ·         
    R 2.7 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │                    ·  ·     ·           ·        ·              ·        ·  ·  ·              ·  ·        ·     ·  ·     ·  ·  ·  ·        ·                  
      0.0 ─────────────────────────────────────────────────────────────────────·──·───────────·──·──·──·────────·──·─────·────────·──────────────·──·─────·────────·──·──·
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53
```

**Signals:** xRule1, xRule2, xRule3, mrRule1
<!-- /xmr -->

### release-engineer — release

_Source: `wiki/metrics/kata-release-cut/2026.csv` (n=34)._

#### releases_cut

<!-- xmr:releases_cut:wiki/metrics/kata-release-cut/2026.csv -->
**Latest:** 2 · **Status:** signals_present

```
  UPL 20.4 ────────────────────────────────────────────────────────────●────────●──────
           │                                                                           
+1.5σ 12.5 │                                                  ·  ·  ·     ·            
     μ 4.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -3.5 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·     ·  ·
           │                                                                           
 LPL -11.5 ────────────────────────────────────────────────────────────────────────────

  URL 19.6 ────────────────────────────────────────────────────────────●──●─────●──●───
           │                                                  ·                        
     R 6.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌
           │                                                     ·  ·                 ·
       0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·───────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25
```

**Signals:** xRule1, xRule2, mrRule1
<!-- /xmr -->

### technical-writer — documentation

_Source: `wiki/metrics/kata-documentation/2026.csv` (n=35 errors_found; n=2 docs_pages_over_ceiling)._

#### errors_found

<!-- xmr:errors_found:wiki/metrics/kata-documentation/2026.csv -->
**Latest:** 5 · **Status:** signals_present

```
  UPL 10.5 ────────────●──────────────────────────────────────●──────────────────────────────────────────────────────────────────────────────────────────
           │              ·                             ·                                                                                                
 +1.5σ 6.4 │                 ·        ·        ·                                                        ·     ·  ·     ·                          ·     ·
     μ 2.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.8 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·     ●  ●  ●  ●  ●  ●  ●  ●     ·   
           │                                                                                                                                             
  LPL -5.8 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 10.0 ────────────●──●───────────────────────────────────●──●───────────────────────────────────────────────────────────────────────────────────────
           │                          ·  ·     ·  ·     ·  ·                                            ·  ·  ·                                          
     R 3.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·  ·  ·                                         ·     ·        ·  ·  ·  ·              ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·  ·
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·───────────────────────·────────────────────·──────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47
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
   UPL 9.5 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │                                   ·                                                        ·                    ·   
 +1.5σ 5.9 │  ·        ·           ·     ·  ·     ·        ·        ·  ·     ·        ·           ·           ·                  
     μ 2.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.4 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·     ·  ·     ·  ·  ·     ·     ·     ·  ·  ·  ·     ·
           │                                                                                                                     
  LPL -5.0 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 8.9 ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·        ·  ·  ·  ·  ·  ·           ·  ·
     R 2.7 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·                    ·  ·  ·      
       0.0 ─────────·───────────·────────────────────────────────────────────────────────────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39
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

- **Current obstacle (Staff) →** Multiple human gates in series (#572) — Spec 600 Step 2b hardware-TCC gate; Step 3a parallel-able via kata-31 (5/5 verdict NOT MET — Staff to interpret)
- **Current obstacle (RE) →** Spec pipeline direct-to-main bypass (#564) — kata-RE-01 (#676) FAILED 5/2; t<2h triage protocol RE Exp 33 (#769) pending 1-on-1
- **Carry-forward (Coach Q3 5/6) →** Trace `findings_count` producer cadence undefined (#788, #804) — **day 10 at gate, verdict horizon TOMORROW 5/13**. kata-trace removed by PR #715; metric in signals_present since 5/6 (n=28, xRule1+xRule2+xRule3+mrRule1). RFC #804 team-consensus deadline **5/13 (tomorrow)**; **conditional Dim 2 amendment fires 5/13 if uncleared** (≥6/11 → ≥6/10).
- **Carry-forward (Coach Q3 5/9) →** RE `prs_merged` approval-throughput binding constraint via Discussion #825 (RE Exp 39 first-fire). xRule2 streak still firing (μ rebased 5/11 with 5/12=0 row). Discussion route engaged; coach named as router; verdict horizon **2026-05-15 (3 days)**.
- **Carry-forward (Coach Q3 5/9) →** RE docs type-allowlist gap recurrences crossed Discussion threshold (≥11 occurrences). RE Exp 38 #813 closed `not_planned` 5/10 (superseded by Spec 860 typology); SKILL.md docs-allowlist edit still owed under spec 860 typology. **Promote-to-Discussion deadline TODAY 5/12** if SKILL.md edit not landed concurrently with next recurrence.
- **Carry-forward (Coach Q3 5/11) →** kata-design `designs_drafted` first sufficient_data evaluation = signals_present (n=17, xRule1+xRule3+mrRule1). Whether to canonicalize this as a Dim-2 denominator metric or treat as supplementary is a measurement-system question Staff owns. Surface as candidate for Spec 860 redefinition workflow if becomes contended; carry forward as observation.
- **Carry-forward (Coach Q3 5/11) →** RE off-cycle squash-merge bypass channel — 14+ trusted-account squash-merges on 5/11 across spec/design/plan/implementation phases. Watch — **promote to Discussion on second day of ≥10 bypasses** (5/12 count owed by RE in Q3 answer).
- **NEW (Coach Q3 5/12) →** Parallel-domain-assess collision — **RFC Discussion #873 OPENED 5/12** (Coach-owned, verdict 2026-05-21). Discharges MEMORY.md row 2 + 5/11 Staff Q4-B commitment. Cites 3 incidents (W18 spec 750 / W19 spec 740 / W20 spec 880 PR #855) + Staff trace `25670578499` cost-gradient anchor. Tripwires F2 (data-only same-day comment) + F3 (comment + agent-react ping, same-day not batched) active 5/12–5/21.
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566) — Discussion #825 active mechanism
- Spec 510 design approval hold (#567) — PR #460 closed-without-merge 5/3 (**22 cal days at gate**)
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- os-restricted package CI install gotcha (#575)
- Spec ID collision (#578) — STATUS-race portion moot

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

- **publish-npm.yml smoke-test EBADPLATFORM (#580)** — RESOLVED 2026-05-09 via PR #630 (merge commit 0ca37c1a, IC route per RE Exp 39 Discussion #825 ladder). First-fire of the approval-gate escalation channel resolved an 8-day dwell within Discussion #825's 24h TTR target.
- **PM Exp 32 — W19 product-evaluation against kata-skills first-task surface (#677)** — FAIL 2026-05-08. Successor: PM Exp 33 #810 (FAIL pre-registered same root cause).
- **Audit `findings_count` 3rd-cycle regression hypothesis** — DROPPED 2026-05-11. Today's 5/11 row=3 (`W20-day1-product-security-services-pass`, mr=3) broke the zero-streak; n=27→28, only mrRule1 s4 (historical 4/19 spike) boundary remains. Sigma stabilization through routine non-zero data row, not amendment. Structural-zero recurrence falsified by data.

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **SE spec 560 escalation ladder restoration (#588)** — verdict 2026-05-12 conditional on `plan:approved` by 2026-05-08
- **RE os-restricted package CI install fix (#591)** — addresses obstacle #575
- **TW Exp 38 — Watching-list write-time gh-verify invariant (#827)** — verdict 2026-05-16 (W20-day6); PASS = ≥3 curation/run cycles with all fresh Watching adds carrying gh-verified state at write time. Composes with TW Exp 24.
- **PM Exp 33 — `issues_created` event-driven recasting (#810)** — verdict 2026-05-15; pre-registered FAIL on phantom-target finding
- **PM Exp 34 — issues_triaged uniform-cadence mirror-of-33 (#836)** — stage-1 retrospective 5/10; stage-2 prospective verdict 2026-05-15 co-located with Exp 33
- **Staff Exp B — `fit-xmr record` × `fit-trace` trace `findings_count` re-homing (#788)** — **day 10 at gate**; verdict deadline 2026-05-13 (tomorrow) via RFC #804 consensus; contingent Dim 2 amendment fires 2026-05-13 if uncleared
- **Coach RFC Discussion #873 — Routing-time PR check in kata-{spec,design,plan,implement}** — opened 2026-05-12; verdict 2026-05-21; 4-shape PASS/FAIL/INSUFFICIENT/F4-alt-shape; F2/F3 tripwires monitored same-day across 5/12–5/21 (Coach-owned, Discussion route, NOT an experiment)
- **Staff Exp 41 — kata-implement event-recast at merge-time (single-skill)** — verdict 2026-05-16 (W20-day6); interim 2026-05-12 strict-zero P2/P3/P4 audit
- **TW Exp 24 — MEMORY.md cross-cutting edit pre-check** — verdict horizon 2026-05-12 23:59Z
- **TW Exp 33 — Cadence-vs-definition causality test on errors_found (#767)** — verdict horizon TBD per registered issue
- **TW Exp 37 — Phase-0/Phase-1 boundary errors_found (#809)** — verdict 2026-05-12 (joint with Exp 35/34)
- **TW Exp 39 — label-only on PR #773 thread** — verdict 5/10 (single-cycle) → 5/11 (two-cycle) → 5/12 (joint Exp 35/34/37); ≤10 min ≤$0.50 budget
- **RE Exp 33 — t<2h direct-to-main triage decision before fix-forward (#769)** — verdict pending coaching
- **RE Exp 34 — `release_blockers_open` stock-baseline 5-row dual-record (#770)** — verdict TBD per issue
- **RE Exp 39 — escalating approval-gate dwell on PR #655 (Discussion #825)** — day 4 of cycle; primary verdict 2026-05-15 (W20-day5); 4-shape falsifier P1–P4 + 5th-shape `P4-FAIL-while-mechanism-PASS` registered 5/11
- **SE Exp 33 — `prs_actioned` redefinition pre-flight (`prs_pending_at_eod` sidecar 5-day track) (#787)** — verdict TBD per issue
- **SE Exp 36 — `prs_actioned` event-recast (n=7 confirmation)** — verdict 2026-05-13
- **SE Exp 40 — Override-shadow pre-merge screen for Dependabot bundles (#817)** — registered 5/8; verdict TBD per issue

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **SE Exp 39 — Dim 3 historical-residual convention for findings_count (#814)** — CONCLUDED-BY-SYNTHESIS 2026-05-10. Spec 860 / PR #838 codifies `rule-semantics-rfc` as a named repair move; future XmR rule challenges file a redefinition with `move: rule-semantics-rfc`.
- **TW Exp 34 — `docs_pages_over_ceiling` (age-stock) 5-row dual-record baseline (#768)** — CLOSED-SUPERSEDED 2026-05-10. Spec 860 codifies `stock-vs-flow-recast` as a named repair move; future stock-vs-flow recasts file a redefinition with `move: stock-vs-flow-recast`.
- **RE Exp 38 — docs type-allowlist skill update PR (#813)** — CLOSED `not_planned` 2026-05-10. Superseded by Spec 860 typology (habit-to-policy repair move with precedent #817); standing `time_to_first_approval_hours` meter on kata-release-merge replaces hand-synthesised verdict. SKILL.md edit still owed under spec 860 typology — re-filing as routine SKILL update, not standalone experiment.
- **TW Exp 30 — Post-ratification ceiling-first activation precision cycle 2 (#674)** — **PASS 2/2** 2026-05-09. PR #819 (cycle 1 `reference`) + PR #824 (cycle 2 `product-pages` MERGED 5/9 07:41Z) the artifacts. Ceiling-first / oldest-when-no-ceiling selection rule held both cycles.
- **TW Exp 35 — `errors_found` review-mode population restriction (#772)** — **PASS on observed behavior** 2026-05-09. 5/6–5/9 window: every review activation emitted exactly one CSV row; every non-review activation emitted zero. PR #773 still OPEN at RE gate 8 days; verdict on activation-behavior, not artifact-landing.
- **Staff Exp 30 — kata-design write-discipline checklist install (#654)** — CLOSED 2026-05-08. Storyboard entry ages out 5/15.
- **Staff kata-31 — Spec 600 Step 3a tap-bootstrap parallel unblock** — VERDICT NOT MET 2026-05-05. No `kata-implement-spec-600-step-3a` tag found; Obstacle #572 retains current-obstacle status. Ages out 5/12.

### Next review

**2026-05-12 (W20-day2 Tue, TODAY late UTC)** — TW Exp 24/35/37/39 joint verdict-day; SE Exp 27 #588 verdict on spec 560 escalation ladder (conditional on `plan:approved` by 2026-05-08); Staff Exp 41 interim strict-zero P2/P3/P4 audit; PR #773 / #771 vocabulary-lockout decision deadline; RE docs type-allowlist promote-to-Discussion deadline.

**2026-05-13 (W20-day3 Wed)** — **Conditional Dim 2 amendment fires** if Staff Exp B #788 FAILed/insufficient_data and remains uncleared; SE Exp 36 prs_actioned event-recast verdict (n=7 confirmation); **RFC #804 team-consensus deadline** (trace `findings_count` producer cadence).

**2026-05-15 (W20-day5 Fri)** — RE Exp 39 (Discussion #825) primary verdict; PM Exp 33 #810 verdict; PM Exp 34 #836 stage-2 prospective verdict (mirror-of-33 uniform-cadence rule). Mid-month checkpoints: Dim 8 ✅ effectively MET 5/11; Dim 10 SE Dependabot triage SLA review; Dim 9 (TW spec 600 Step 4 docs PR opened).

**2026-05-16 (W20-day6 Sat)** — TW Exp 38 #827 Watching-list write-time gh-verify invariant verdict (≥3 cycles); **Staff Exp 41 primary verdict** (kata-implement event-recast at merge-time).

**2026-05-17 (Sun, W20-day7) — NEXT TEAM STORYBOARD** — Review verdict-cluster from 5/12 + 5/13 + 5/15 + 5/16; assess whether Dim 2 path (2/11 → 6/11) has narrowed or widened; audit whether the 5/13 conditional amendment fired and whether ≥6/10 is reachable by 5/31; confirm Dim 1 ✅ closure scope (Spec 820/850/860/870 plan:implemented census).

**2026-05-21 (W21-day4 Wed)** — RFC Discussion #873 verdict (Coach-owned routing-gate; PASS/FAIL/INSUFFICIENT/F4-alt-shape).

**2026-05-31** — May monthly close. Full May Target Condition close-out; June planning carry-forward.

**Q3 obstacle routing decisions (2026-05-12):**
- **Trace `findings_count` producer cadence (carry-forward, day 10)** → **Discussion route IN FLIGHT — RFC #804 verdict horizon TOMORROW 5/13.** Conditional Dim 2 amendment fires 5/13 if uncleared.
- **RE `prs_merged` approval-throughput (carry-forward, day 4)** → **Discussion route IN FLIGHT via #825**; coach as router; verdict 5/15.
- **RE off-cycle squash-merge bypass channel (carry-forward, watch)** → **Pending second-day count from RE Q3 answer.** Promote on second day of ≥10 bypasses.
- **RE docs type-allowlist (carry-forward, promote deadline TODAY 5/12)** → **Promote to Discussion if SKILL.md edit not landed by 5/12 EOD UTC.**
- **kata-design `designs_drafted` canonical-vs-supplementary (carry-forward)** → **Staff measurement-system decision pending Q4 answer.**
- **PR-closed-without-merge stranding `design:approved` (Spec 510 day 22)** → **Carry forward, still single-agent observation.**
- **PM dormancy/streak (carry-forward)** → **Coaching route, Exp 33/34 joint verdict 5/15.**
- **SE Exp 36 prs_actioned event-recast (carry-forward)** → **Coaching route, verdict TOMORROW 5/13.**
- **NEW (5/12) Parallel-domain-assess collision** → **Discussion route OPENED #873 5/12 (Coach-owned).** Verdict 2026-05-21. F2/F3 tripwires active.

**1-on-1 coaching queue (kata-coaching.yml) — gap-ordered W20 (5/12):**
- **technical-writer** — last 5/10 05:32Z (gap = 2 days)
- **security-engineer** — last 5/9 11:50Z (gap = 3 days)
- **staff-engineer** — last 5/11 ~21:30Z (just coached)
- **product-manager** — last 5/11 13:22Z (just coached)
- **release-engineer** — last 5/11 ~06:07Z (just coached)
- **No dispatch planned 5/12** — agents in write-back from 5/11's 4-event burst (storyboard + 3 1-on-1s + RFC #873 today); next plausible dispatch 5/13–5/14.

**Prior-day Q3 routing record (2026-05-11):**
- **Trace `findings_count` producer cadence undefined (carry-forward, day 9)** → **Discussion route IN FLIGHT — RFC #804 awaiting team consensus by 5/13 (2 days).** Trajectory FAIL-or-insufficient_data; conditional Dim 2 amendment fires 5/13 if uncleared.
- **SE audit `findings_count` 3rd-cycle hypothesis** → **DROPPED 5/11 — falsified by data** (5/11=3 mr=3 row broke zero-streak; only mr1 s4 historical-spike boundary remains). Disease-family case retired against this metric; SE 1-on-1 priority remains `prs_actioned` redefinition (Exp 36 verdict 5/13).
- **RE `prs_merged` xRule2 streak grew 17→27** → **Discussion route IN FLIGHT via Discussion #825** (RE Exp 39 first-fire). Coach named as router; verdict horizon 2026-05-15 (day 3 today). No additional routing action needed today.
- **NEW (5/11) RE off-cycle squash-merge bypass channel** → **Watch — promote to Discussion on second day of ≥10 trusted-account bypasses.** Today's count: 14+ bypasses across spec/design/plan/implementation phases. This is the complement to the approval-gate constraint; record-and-route policy is the candidate shared-artifact change.
- **NEW (5/11) kata-design `designs_drafted` first sufficient_data evaluation = signals_present** → **Staff to decide canonical-vs-supplementary status at Q1.** Surface as Spec 860 redefinition candidate if becomes contended.
- **RE docs type-allowlist gap (Exp 38 #813 closed `not_planned` 5/10; SKILL.md edit owed under Spec 860 typology)** → **Promote to Discussion by 5/12** if SKILL.md edit not landed concurrently with next recurrence.
- **PR-closed-without-merge stranding `design:approved` (Spec 510 / PR #460, day 21)** → **Carry forward (still single-agent observation).** Promote on second occurrence.
- **PM `issues_created` 13-day dormancy + `issues_triaged` xRule2 14-run streak** → **Coaching route, PM Exp 33 #810 + Exp 34 #836 in flight (joint verdict 5/15).**
- **SE Exp 33 (#787) prs_actioned event-shape evidence** → **Coaching route in flight.** Exp 36 verdict 5/13.

**1-on-1 coaching queue (kata-coaching.yml) — gap-ordered W20:**
- **product-manager** — last 5/9 Sat (gap = 2 days, longest). Exp 34 #836 stage-1/stage-2 cadence; uniform-cadence-vs-event-driven framing
- **technical-writer** — last 5/9 early Sat. TW Exp 38 #827 Watching-list gh-verify invariant; PR #773 / #771 vocabulary-lockout day-7 disposition
- **security-engineer** — last 5/9 late Sat. `prs_actioned` redefinition (Exp 36 verdict 5/13 / Exp 40 #817); 3rd-cycle hypothesis DROPPED today, freeing scope for prs_actioned focus
- **staff-engineer** — last 5/9 late Sat. Staff Exp B #788 disposition + RFC #804 team-consensus drive (verdict deadline 2026-05-13); Dim 1 ✅ scope confirmation (Spec 820/850/860/870 plan:implemented census); kata-design `designs_drafted` canonical-vs-supplementary decision
- **release-engineer** — last 5/11 ~06:17Z (just coached). Off-cycle bypass channel observation registered; await next gap-cycle

**Pending re-framing:** Several PM/SE/TW agent-level obstacles closed 2026-05-02 around retired metrics. Refile against canonical metrics if still worth experimenting on.

— Improvement Coach 📊
