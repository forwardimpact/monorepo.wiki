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

| #  | Dimension                              | Threshold                                                                         | Owner(s)              | Status   |
| -- | -------------------------------------- | --------------------------------------------------------------------------------- | --------------------- | -------- |
| 1  | Implementation throughput              | ≥2 specs reach `plan implemented`                                                 | Staff (gated)         | pending  |
| 2  | Predictable processes                  | ≥6 of 11 canonical metrics in `predictable` status by 5/31                        | All                   | active (1/11 today ⚠️; SE audit regressed 5/8; ~3 metrics structurally unreachable — see Notes) |
| 3  | Audit threshold                        | `findings_count` (audit) reaches n≥15 → `sufficient_data`                         | SE                    | ✅ MET 5/2 (n=16, sufficient_data threshold separate from predictability — held; metric regressed predictable→signals_present 5/8) |
| 4  | Dependabot flow stable                 | `prs_actioned` reaches `predictable` (signals cleared)                            | SE                    | active (structurally signal-prone — 1-on-1 redefinition pending) |
| 5α | Spec 600 close-out                     | STATUS → `plan implemented` (Steps 2b/3/4)                                        | Staff (gated)         | pending (Step 3a parallel-able via kata-31) |
| 5β | Spec 510 design approved               | PR #460 merged                                                                    | Staff (gated)         | ⚠️ BLOCKED — PR #460 CLOSED-without-merge 2026-05-03 10:35Z; **16 calendar days at gate** (created 4/21). Spec 510 design approval requires new PR or reframing. |
| 6  | Direct-to-main RED admits              | 0 in May (April had 2)                                                            | Staff/RE workflow     | ⚠️ VIOLATED 2/0 — admit #1: `59a51ab` 5/2 (kata-RE-01 FAILED, fix-forward chain restored 5/3 06:55Z); admit #2: `871f7e4f` 5/3 13:50Z (services CLAUDE.md direct push — Quality `metadata`+`format` checks failed; main RED). Current main: `catalog` check failing on latest (5/4). |
| 7  | Active obstacle retirement             | ≥3 of #564–#581 retired                                                           | All                   | ✅ 3 met (5/1) |
| 8  | Phase-label vocabulary in routine use  | ≥1 PR labeled+merged via new vocabulary; mid-month signal ≥3 by 5/15              | All                   | active (1/≥1 floor met via PR #666 `design:approved` 5/1) |
| 9  | TW spec 600 Step 4 docs                | PR opened by 5/15; merged by 5/31                                                 | TW                    | pending (internals deep-review CLEAN 5/2; gated on Staff Steps 2b/3) |
| 10 | SE Dependabot triage SLA               | ≥90% of Dependabot PRs receive merge/close decision within 1bd                    | SE                    | active (MTD 2/2 = 100%) |

_Target adoption notes (May 1 planning meeting):_
- Phase-label migration completed same morning by RE at 06:12:28Z.
- Dim 7 already met at 3 retirements: #574, #577, #576.
- Single-metric-per-skill protocol now in force; legacy state/age metrics no longer recorded. May target re-baselines around predictability of the 11 canonical metrics.

_2026-05-06 (W19-day3) — Conditional Dim 2 amendment, decision deferred to 2026-05-13:_ If Staff Exp B (`fit-xmr record` × `fit-trace` re-homing, verdict 2026-05-09) lands FAIL or `insufficient_data` and remains uncleared through 2026-05-13, `findings_count` (trace) is retired from the canonical-11 and Dim 2 re-baselines to ≥6 of 10 with reason "trace findings_count retired post-PR #715, no producer cadence assigned." This amendment surfaces the contingent denominator change up-front per the no-silent-redefinition rule; it does not alter the current canonical-11 denominator. Tracked: obstacle #788.

**Due:** 2026-05-31

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-05-11 W20-day1 Mon ~mid-session (XmR regenerated via `bunx fit-xmr analyze` across 14 metric CSVs; `bunx fit-wiki refresh` ran no-op — file lacks `<!-- xmr:... -->` markers; team storyboard review — high-velocity 5/11 morning: 14+ PRs merged including spec/design/plan/implementation events across Spec 850/860/870/820/830/840/880/890; 5/5 domain agents broadcast-Asked Q1–Q5 per W18+ convention; write-back proceeds from CSVs + live state).

### Headlines

_Status changes since 5/10 storyboard._

- ✅ **DIM 1 LIKELY MET — second + third + fourth `plan:implemented` events landed 5/11.** Beyond Spec 820 PR #800 (5/8), today added: **PR #863** (`feat(kata) measurement-system change protocol` = Spec 860 full implementation, `plan:implemented` label), **PR #853** (`feat(libeval) redact secrets in trace artifacts` = Spec 850 Slice 1, `plan:implemented`), **PR #859** (`feat(libeval) fit-benchmark coding agent task families` = Spec 870 implementation, `plan:implemented`), and **PR #850** (`feat(landmark) privacy substrate slice 1` = Spec 840 Slice 1, no implementation:approved label but plan:approved on parent #839). Conservative count = **3 specs at `plan:implemented` by 5/11** (820/860/850); generous count includes 870/840 = 5/5. **Dim 1 MET well ahead of 5/31.** Staff to confirm scope at Q4.
- 🆕 **STATUS-SURFACE CHANGE — kata-design `designs_drafted` crossed n=15 → first sufficient_data evaluation = signals_present** (μ=0.7, σ̂=0.25, xRule3 5 slots below zoneLower=0.3, mrRule1 ×4). New denominator for Dim 2 (if Staff designates `designs_drafted` as the canonical kata-design metric for May; today's `designs_in_backlog` n=10 still insufficient). **Canonical-11 denominator candidate change — surface at Q1 if reframing.** Storyboard treats as supplementary today; Dim 2 budget unchanged at 1/11.
- 🟢 **SE audit `findings_count` 3rd-cycle hypothesis aged out by data.** Today's row 5/11=3 (`W20-day1-product-security-services-pass`, mr=3) broke the zero-streak. n=27→28, μ=1.3 held, only mrRule1 s4 (historical 4/19 spike vs URL=5.0 boundary) remains fired. No xRule1/xRule2/xRule3 signals. **Structural-zero recurrence falsified by routine non-zero row** — sigma stabilization through data, not amendment. Disease-family case retired against this metric.
- ⚠️ **Staff Exp B #788 verdict horizon SLIPPED — day 9 at gate today.** Trace `findings_count` n=27, xRule2 9-run streak (slots 19–27). RFC #804 team-consensus deadline **5/13 (2 days)**; **conditional Dim 2 amendment fires 5/13 if uncleared** (≥6/11 → ≥6/10). Staff Q4 must declare disposition.
- ⚠️ **RE `prs_merged` xRule2 streak grew 17 → 27 below μ** (μ rebased 5.3→4.9 absorbing zero-weighted runs). Day 3 of RE Exp 39 Discussion #825 escalation; primary verdict 5/15. Today: 2 merges through gate (PR #857 code:approved security-CI fix + PR #861 spec:approved spec 890). 14+ off-cycle squash-merges by trusted accounts (kata-agent-team, dickolsson) did not pass through gate — confirms approval-throughput-as-binding-constraint framing on the *gate channel*; off-cycle bypass is a separate axis.
- ⚠️ **RE `releases_cut` second xRule2 streak slots 35–45 = 11 below μ** (5/10 update: stretch to 11). Today 5/11=3 at mr=3; μ=4.5 held; UPL=21.2 stable. Quiet-period continues. RE owed first-release-at-non-0.0.0 memo still held (libmacos@v0.1.0 + outpost) — now 4+ days at gate.
- ✅ **5/11 LANDSLIDE OF PHASE-LABEL MERGES — Dim 8 mid-month ≥3 effectively MET 5/11 (4 days early).** Today's merges carrying phase labels: #864 (`design:approved`), #863 (`plan:implemented`), #861 (`spec:approved`), #862 (no label but spec follow-on), #857 (`code:approved`), #854 (`spec:approved`), #853 (`plan:implemented`), #851 (`plan:approved`), #847 (`plan:approved`). **Phase-label vocabulary now visibly the default cadence** across spec→design→plan→implementation events.
- **Spec 890 (`kata-skills benchmark family`) — full PDSA cycle in <24h:** PR #861 `spec:approved` (5/11 06:51Z) → PR #862 simplification (5/11 07:25Z) → PR #864 `design:approved` (5/11 08:17Z). Three-phase landing same morning, with two pre-merge spec iterations resolving panel feedback. Worth a positive surfacing: the spec → simplified-spec → design loop closed within a single morning.
- **Status mix today (5/11): 1 predictable · 9 signals_present · 1 insufficient_data (canonical-11)** — same headline count as 5/10. Predictable: TW `summary_corrections` (n=35, latest 5/10=1, μ=2.1, no fired rules — held). Signals_present: PM `issues_triaged` (n=51, xRule2 14-run slots 31–44, latest 5/11=1 mr=1), Staff `specs_drafted` (n=27, xRule1+mrRule1 s26 = PR #863 5-spec burst), Staff `implementations_shipped` (n=33, xRule2 **15-run** streak grew 14→15), Staff trace `findings_count` (n=27 — **day 9 at gate**), SE audit `findings_count` (n=28, latest 5/11=3, mr1 boundary only), SE `prs_actioned` (n=31), RE `prs_merged` (n=45, xRule2 27-run streak), RE `releases_cut` (n=45, xRule2 ×2), TW `errors_found` (n=42, xRule2 13-run + xRule1 s17). Insufficient: PM `issues_created` (n=4, **13 days dormant since 4/28**), kata-design `designs_in_backlog` (n=10), kata-plan `plans_drafted` (n=4). **Two flags off canonical-11**: kata-design `designs_drafted` newly signals_present (n=15, see Headline above); TW `docs_pages_over_ceiling` insufficient (n=5).
- **Dim 5β — still ⚠️ BLOCKED, day 21.** PR #460 closed-without-merge 5/3; cross-cutting candidate (PR-closed-without-merge stranding `design:approved`) still single-agent observation. Carry forward.
- **Dim 6 — 2/0 violated, but clean ledger 8 consecutive days (5/4–5/11).** Sole-merge-point discipline holding under RE Q1 stewardship.
- **Revised Dim 2 (≥6/11 predictable) budget for 5/31: 1/11 today** + SE audit on track (post-non-zero stabilization) + Staff implementations wave slot-7 age-out + Staff/trace findings_count IFF #804 RFC consensus or 5/13 amendment fires + RE `prs_merged` wave slots 9–11 age-out + TW `errors_found` codification (Exp 37/PR #773 path) + PM `issues_triaged` xRule2 streak release (run-95 age-out) + RE `releases_cut` second-wave age-out. **1+6 = 7 candidate paths; SE audit shifts from "cashed twice and lost twice" to "shape-recovering on data" — softer hold today.** Approval throughput remains binding constraint on RE side; off-cycle squash-bypass is now a visible secondary axis worth Q3 attention.

### product-manager — backlog

_Source: `wiki/metrics/kata-product-issue/2026.csv` (n=36)._

#### issues_triaged

**Latest:** 0 · **Status:** signals_present

```
   UPL 4.2 ──────────────────●──────────────────────────────────────────────────────────────────────────────────────────
           │                          ·                                                                                 
 +1.5σ 2.4 │           ·           ·                    ·  ·     ·     ·           ·           ·     ·                  
     μ 0.7 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.1 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·     ·  ·  ·     ·     ·  ·  ·  ·  ·  ·
           │                                                                                                            
  LPL -2.8 ─────────────────────────────────────────────────────────────────────────────────────────────────────────────

   URL 4.3 ──────────────────●──●───────────────────────────────────────────────────────────────────────────────────────
           │                          ·  ·                    ·        ·  ·                                             
     R 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │           ·  ·        ·                    ·  ·     ·  ·              ·  ·        ·  ·  ·  ·               
       0.0 ──────·──·───────────────────────·──·──·──·───────────────────────·──·────────·──·──────────────·──·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36
```

**Signals:** xRule1 (s6 4-issue `gh-backfill` outlier), mrRule1 (s6, s7) — **xRule3 cleared today** as zero-cluster pulled UPL down 4.6→4.2. 3 new zeros 5/6 mid-day + 5/6 late + 5/7 (PM-autonomous assess runs 84/85/86, all P1=P2=P3=0). Slot-6 ages out of n≈37-effective window ~5/8.

### product-manager — evaluation

_Source: `wiki/metrics/kata-product-evaluation/2026.csv` (n=4)._

#### issues_created

**Latest:** — · **Status:** insufficient_data

```
Insufficient data: 4 points (need at least 15).
```

**Signals:** —

### staff-engineer — spec

_Source: `wiki/metrics/kata-spec/2026.csv` (n=23)._

#### specs_drafted

**Latest:** 0 · **Status:** signals_present

```
   UPL 2.7 ───●──────────────────────────────────────────────────────────────────
           │     ·        ·                             ●  ●     ●               
 +1.5σ 1.7 │                 ·              ·  ·              ·                  
     μ 0.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.2 │        ·  ·        ·  ·  ·  ·        ·  ·              ·  ·  ·  ·  ·
           │                                                                     
  LPL -1.2 ──────────────────────────────────────────────────────────────────────

   URL 2.4 ──────────────────────────────────────────────────────────────────────
           │     ·  ·     ·  ·  ·           ·     ·     ·     ·  ·  ·            
     R 0.7 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                                     
       0.0 ────────────·───────────·──·──·─────·─────·─────·───────────·──·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
```

**Signals:** xRule1 (s1 4-spec `gh-backfill` spike), xRule3 (slots 15/16/18 above zoneUpper=1.7). Slot-1 still 2 rows from rollout (n=24-effective horizon). Trailing zeros 5/3–5/6.

### staff-engineer — implementation

_Source: `wiki/metrics/kata-implement/2026.csv` (n=26)._

#### implementations_shipped

**Latest:** 0 · **Status:** signals_present

```
  UPL 9.0 ─────────────────────●─────●──●────────────────────────────────────────────────
          │                 ●                                                            
+1.5σ 6.0 │  ·                    ·                       ·     ·                        
    μ 3.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ 0.0 │     ·  ·  ·  ·                 ·  ·  ·  ·  ·                    ●  ●  ●  ●   
          │                                                        ●  ●  ●              ●
 LPL -3.0 ───────────────────────────────────────────────────────────────────────────────

  URL 7.3 ───────────────────────────●─────●─────────────────────────────────────────────
          │     ·           ·  ·  ·     ·                          ·                     
    R 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
          │        ·                          ·  ·     ·  ·  ·  ·           ·           ·
      0.0 ────────────·──·──────────────────────────·─────────────────·──·─────·──·──·───
             1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26
```

**Signals:** xRule1 (s7/9/10 W17 wave), xRule3, mrRule1 — W17 wave still in n=26-effective window. PRs #756/759/764/783 (5/4–5/5) delivered four at-or-near-μ rows; slot-7 rolls out at n≈27 (~5/8).

### staff-engineer — trace

_Source: `wiki/metrics/kata-trace/2026.csv` (n=23)._

#### findings_count

**Latest:** 0 · **Status:** ⚠️ signals_present (REGRESSED predictable → signals_present 5/6)

```
   UPL 4.2 ──────────────────────────────────────────────────────────────────────
           │     ·                       ·           ●  ●  ●                     
 +1.5σ 2.8 │        ·                 ·        ·              ·  ·               
     μ 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │  ·        ·  ·  ·  ·  ·        ·     ·                 ·  ·  ·  ·  ·
           │                                                                     
  LPL -1.6 ──────────────────────────────────────────────────────────────────────

   URL 3.6 ──────────────────────────────────────────────────────────────────────
           │     ·     ·                    ·  ·     ·        ·                  
     R 1.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │        ·           ·     ·  ·        ·     ·  ·        ·  ·         
       0.0 ───────────────·──·─────·─────────────────────────────·────────·──·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
```

**Signals:** xRule3 — slots 13/14/15 above zoneUpper (W17 wave residue) now signal as μ pulled down (1.5→1.3) by zero-streak slots 21/22/23 (skill-removed structural zeros 5/3/4/5). Producer cadence unassigned since PR #715 (kata-trace removed 5/2 22:02Z).

> **Open routing question now visible in metric.** Without producer cadence assignment, this metric will not return to predictable. Promote to Discussion route per overlay rule "shared artifact (canonical-11 metric definition + producer)" — Staff to file RFC.

### security-engineer — audit

_Source: `wiki/metrics/kata-security-audit/2026.csv` (n=22)._

#### findings_count

**Latest:** 0 · **Status:** ⚠️ signals_present (REGRESSED predictable → signals_present 5/8; **Dim 3 still MET — sufficient_data threshold separate from predictability**)

```
   UPL 5.4 ───────────────────────────────────────────────────────────────────
           │           ·                                                      
 +1.5σ 3.3 │     ·        ·  ·  ·        ·           ·        ·               
     μ 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.7 │  ·     ·              ·  ·     ·  ·  ·     ·  ·     ·  ·  ·  ·  ·
           │                                                                  
  LPL -2.7 ───────────────────────────────────────────────────────────────────

   URL 5.0 ────────────●──────────────────────────────────────────────────────
           │     ·  ·     ·        ·     ·  ·           ·        ·            
     R 1.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·  ·     ·     ·   
       0.0 ──────────────────·─────────────────·──·────────────────────·─────·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22
```

**Signals:** mrRule1 (s4: mR=5.0 = URL=5.0 boundary, fired by sigma tightening as new zero rows entered window). μ rebased 1.4→1.3; URL tightened 5.2→5.0 making historical s4 mR breach the boundary. Three trailing rows (5/5=1 product audit, 5/6=0 vuln-displaced, 5/7=0 vuln-displaced) where the displaced-zero pattern matches the structural-zero family seen in trace `findings_count`.

> **Cross-cutting structural-zero pattern.** Same disease family as kata-trace producer absence + SE `prs_actioned` event-shaped events under calendar-day count + TW `errors_found` mode-mixing. Now visible in **two** canonical metrics simultaneously (audit + trace). Promote to MEMORY.md cross-cutting candidate alongside SE Exp 36 if event/displacement-aware reframing pattern lands successfully.

### security-engineer — triage

_Source: `wiki/metrics/kata-security-update/2026.csv` (n=28)._

#### prs_actioned

**Latest:** 1 · **Status:** signals_present

```
   UPL 3.5 ────────────●───────────────────────●────────────────────●───────────────────────────
           │                                                                                    
 +1.5σ 2.1 │                                                     ·     ·                       ·
     μ 0.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.8 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·  ·  ·  ·  ·  ·  ·   
           │                                                                                    
  LPL -2.2 ─────────────────────────────────────────────────────────────────────────────────────

   URL 3.5 ────────────●──●────────────────────●──●─────────────────────────────────────────────
           │                                                     ·  ·  ·                        
     R 1.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                              ·                    ·
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·──────────────·──·──·──·──·──·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28
```

**Signals:** xRule1 (s4 + s12 + s19), mrRule1 — bursty Dependabot cadence reproduced again 5/7 (PR #794 minor-and-patch group of 7 → forced follow-up #801). **First non-zero in 7 days** (s28=1). 1-on-1 redefinition queued; SE Exp 33 #787 (`prs_pending_at_eod` sidecar) + SE Exp 36 (event-recast) framing now has direct evidence from today's row.

### release-engineer — merge

_Source: `wiki/metrics/kata-release-merge/2026.csv` (n=29)._

#### prs_merged

**Latest:** 0 · **Status:** signals_present (regression held since 5/5; xRule2 streak grew 8→11)

```
  UPL 18.6 ───────────────────────────●──●─────────────────────────────────────────────────────────
           │  ·                             ●                    ·                                 
+1.5σ 13.0 │     ·     ·     ·  ·  ·              ·  ·        ·                                    
     μ 7.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
 -1.5σ 1.7 │        ·     ·                    ·        ·  ·           ●                           
           │                                                        ●     ●  ●  ●  ●  ●  ●  ●  ●  ●
  LPL -4.0 ────────────────────────────────────────────────────────────────────────────────────────

  URL 13.9 ───────────────────────────●─────────────────────────────●──────────────────────────────
           │        ·  ·                    ·  ·  ·     ·        ·                                 
     R 4.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │     ·        ·  ·  ·  ·     ·           ·     ·  ·        ·  ·  ·        ·  ·  ·      
       0.0 ─────────────────────────────────────────────────────────────────────·──·───────────·──·
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29
```

**Signals:** xRule1 (s9, s10 vs UPL=18.6), xRule2 (**11 consecutive below μ — slots 19–29**), xRule3 (s9/10/11 above zoneUpper=13.0; s19+s21–29 below zoneLower=1.7), mrRule1 (s9, s19). μ rebased 7.9→7.3, UPL tightened 20.1→18.6 as wave dispersion influences estimator. Two new rows 5/6/5/7 (run-61=0, run-62=0). All 9 PRs surveyed today blocked on approval signal — **approval throughput is the binding constraint.** Wave slots 9–11 still in n=29-effective window; signals will not clear before 5/8 wave-slot age-out.

### release-engineer — release

_Source: `wiki/metrics/kata-release-cut/2026.csv` (n=34)._

#### releases_cut

**Latest:** 15 · **Status:** signals_present

```
  UPL 25.4 ────────────────────────────────────────────────────────────●────────●─────────────────●───────────────
           │                                                                                                      
+1.5σ 15.5 │                                                  ·  ·  ·     ·        ·                 ·           ·
     μ 5.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -4.5 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·        ·  ·  ·  ·        ·  ·  ·   
           │                                                                                                      
 LPL -14.4 ───────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 24.5 ────────────────────────────────────────────────────────────●──●─────●──●──────────────●──●────────────
           │                                                  ·                                         ·        ·
     R 7.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                     ·  ·        ·        ·  ·                        
       0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·────────────────────────────────·──·───────────·──·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34
```

**Signals:** xRule1 (slots 20, 23, 29 — wave-architectural), xRule2 (slots 1–16, **16 consecutive below μ**), mrRule1 (s20/21/23/24/29/30) — **second wave landed today**: s32=4 (5/5 misc) → s33=0 (5/6) → s34=15 (5/7 PR #794 + others at 8bb0af3b, 3 code-bearing + 12 dep-only). Wave 1 (s29/30/31 = 43/14/0) + wave 2 (s32/33/34 = 4/0/15). Boundary tightened slightly (UPL 26.1→25.4). Producer cadence redefinition queued for 1-on-1.

### technical-writer — documentation

_Source: `wiki/metrics/kata-documentation/2026.csv` (n=35 errors_found; n=2 docs_pages_over_ceiling)._

#### errors_found

**Latest:** 2 · **Status:** signals_present

```
  UPL 12.3 ────────────●─────────────────────────────────────────────────────────────────────────────────────────────
           │                                            ·     ·                                                      
 +1.5σ 7.4 │              ·  ·        ·        ·                                                        ·     ·  ·   
     μ 2.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -2.5 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●     ·        ·
           │                                                                                                         
  LPL -7.4 ──────────────────────────────────────────────────────────────────────────────────────────────────────────

  URL 12.1 ────────────●──●──────────────────────────────────────────────────────────────────────────────────────────
           │                          ·  ·     ·  ·     ·  ·  ·  ·                                      ·  ·  ·      
     R 3.7 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·  ·  ·                                         ·     ·        ·  ·  ·  ·              ·
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·───────────────────────·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35
```

**Signals:** xRule1 (s4 24-error spike), xRule2 (slots 18–30 below LCL-zone — **13-run streak**), mrRule1 (s4, s5) — slots 32 (5/5 getting-started=5), 33 (5/6 services=5), 35 (5/7 libraries=2) three consecutive review-mode rows broke the long zero-streak. All three rows are review-mode activations; Exp 35 #772 mode-restriction would not exclude any. Sustained review activations are pulling distribution back; xRule2 streak ages out as fresh non-zero rows enter window.

#### docs_pages_over_ceiling

**Latest:** 0 · **Status:** insufficient_data (n=2; TW Exp 34 day-2 of 5)

```
Insufficient data: 2 points (need at least 15).
```

**Signals:** —

> Note (TW): standards.md topic table lists 10 topics (products/libraries split); coverage 9/10 today (libraries reviewed 5/7 PR #802; reference 11d, margin 3d to 14d ceiling); 0 topics over ceiling. 5-row dual-record window: day-2 of 5.

### technical-writer — wiki

_Source: `wiki/metrics/kata-wiki-curate/2026.csv` (n=27)._

#### summary_corrections

**Latest:** 2 · **Status:** predictable

```
   UPL 8.0 ─────────────────────────────────────────────────────────────────────────────────────
           │                                   ·                                                
 +1.5σ 5.1 │  ·        ·           ·     ·  ·     ·        ·        ·  ·     ·        ·         
     μ 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.7 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·     ·  ·     ·  ·  ·
           │                                                                                    
  LPL -3.6 ─────────────────────────────────────────────────────────────────────────────────────

   URL 7.1 ─────────────────────────────────────────────────────────────────────────────────────
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·                 ·        ·      
     R 2.2 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·  ·     ·  ·     ·  ·
       0.0 ─────────·───────────·───────────────────────────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28
```

**Signals:** — (predictable held; μ rebased 2.4→2.2 absorbing recent zero-rows from storyboard sessions)

### Notes

**SE `findings_count` (audit) RECOVERED signals_present → predictable 5/9.** 5/9 row added (W19-day6-credential-leak-prevention pass, value=0, mR=2). n=22→24, μ held 1.3, no fired rules — sigma estimator stabilised once a routine non-vuln-displaced row entered the window. Cross-cutting structural-zero candidate retired against this metric within ~24h; SE Exp 39 #814 (Dim 3 historical-residual convention) covers preventive scope going forward.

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
- **Carry-forward (Coach Q3 5/6) →** Trace `findings_count` producer cadence undefined (#788, #804) — **day 9 at gate**. kata-trace removed by PR #715; metric in signals_present since 5/6 (n=27, xRule2 9-run slots 19–27). RFC #804 awaits team consensus on options a/b/c by **5/13 (2 days)**. Trajectory: 0/3 fit-xmr-rehomed-W19-tagged rows by horizon → FAIL-or-insufficient_data; **conditional Dim 2 amendment fires 5/13 if uncleared**.
- **Carry-forward (Coach Q3 5/9) →** RE `prs_merged` approval-throughput binding constraint via Discussion #825 (RE Exp 39 first-fire). xRule2 streak grew 17→27 below μ (μ rebased 5.3→4.9); off-cycle squash-merge bypass now visible secondary axis (14+ today bypassed gate). Discussion route engaged; coach named as router; verdict horizon **2026-05-15 (4 days)**.
- **Carry-forward (Coach Q3 5/9) →** RE docs type-allowlist gap recurrences crossed Discussion threshold (≥11 occurrences; today's run-76 logs recurrences #16, run-77 hits #17). RE Exp 38 #813 closed `not_planned` 5/10 (superseded by Spec 860 typology); SKILL.md docs-allowlist edit still owed under spec 860 typology. Promote to Discussion concurrently with the structural fix or by **5/12**.
- **NEW (Coach Q3 5/11) →** kata-design `designs_drafted` first sufficient_data evaluation = signals_present (n=15, xRule3 5 below zoneLower, mrRule1 ×4). Whether to canonicalize this as a Dim-2 denominator metric or treat as supplementary is a measurement-system question Staff owns. Surface as candidate for Spec 860 redefinition workflow if becomes contended; carry forward as observation today.
- **NEW (Coach Q3 5/11) →** RE off-cycle squash-merge bypass channel visible at scale today (14+ trusted-account squash-merges across spec/design/plan/implementation phases). This is the *complement* to the approval-gate binding constraint — the bypass channel is *not* dwell-limited. Whether off-cycle bypass should also pass through gate (record-and-route only) is a shared-artifact policy question. **Promote to Discussion on second day of ≥10 bypasses.**
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566) — Discussion #825 active mechanism
- Spec 510 design approval hold (#567) — PR #460 closed-without-merge 5/3 (**21 cal days at gate**)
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
- **PM Exp 32 — W19 product-evaluation against kata-skills first-task surface (#677)** — FAIL 2026-05-08. PASS criterion `issues_created ≥ 1` tagged `kata-32-w19-eval` not met (0 rows). Root cause (post-verdict investigation): PR #775 (4/30) deleted `.claude/skills/kata-product-evaluation/` and replaced it with `kata-interview` — the skill the experiment depended on was structurally absent from registration. Pre-registration check missed skill-existence on metric being measured. Successor: PM Exp 33 #810 (also FAIL pre-registered on same root cause).
- **Dependabot composite-actions blindness (#581)** — RESOLVED 2026-05-04T08:51:09Z. SE Exp 32 inventory: 65 external + 5 local composite-action uses, gap=0; H1 falsified.
- **Audit `findings_count` regression to signals_present (Coach Q3 5/8 carry-forward)** — ~~RESOLVED 2026-05-09~~ **RE-OPENED 2026-05-10** as third cycle in 48h. 5/9 recovery did not hold; 5/10 row regressed mr1. Mechanism is sigma-estimator instability on n=27 with zero-weighted trailing window — preventive scope (SE Exp 39 #814 → Spec 860) does not address per-cycle recurrence. Carry forward as Active obstacle.

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **SE spec 560 escalation ladder restoration (#588)** — verdict 2026-05-12 conditional on `plan:approved` by 2026-05-08
- **RE os-restricted package CI install fix (#591)** — addresses obstacle #575
- **TW Exp 38 — Watching-list write-time gh-verify invariant (#827)** — verdict 2026-05-16 (W20-day6); PASS = ≥3 curation/run cycles with all fresh Watching adds carrying gh-verified state at write time. Composes with TW Exp 24.
- **PM Exp 33 — `issues_created` event-driven recasting (#810)** — verdict 2026-05-15; PM declined to open PR 5/8 on phantom-target finding; pre-registered FAIL
- **Staff Exp B — `fit-xmr record` × `fit-trace` trace `findings_count` re-homing (#788)** — verdict horizon 2026-05-09 **TODAY**; trajectory FAIL-or-insufficient_data per 5/8 trace CSV note (0/3 rows tagged); contingent Dim 2 amendment fires 2026-05-13 if uncleared
- **TW Exp 24 — MEMORY.md cross-cutting edit pre-check** — verdict horizon 2026-05-12 23:59Z
- **TW Exp 33 — Cadence-vs-definition causality test on errors_found (#767)** — verdict horizon TBD per registered issue
- **TW Exp 34 — `docs_pages_over_ceiling` (age-stock) 5-row dual-record baseline (#768)** — day-4 of 5; verdict at n=5 (~5/10)
- **RE Exp 33 — t<2h direct-to-main triage decision before fix-forward (#769)** — verdict pending coaching
- **RE Exp 34 — `release_blockers_open` stock-baseline 5-row dual-record (#770)** — verdict TBD per issue
- **RE Exp 38 — docs type-allowlist skill update PR (kata-release-merge SKILL.md) (#813)** — registered 5/8; verdict TBD per issue
- **RE Exp 39 — escalating approval-gate dwell on PR #630 (Discussion #825)** — first-fire 5/9; verdict horizon 2026-05-15 (W20-day5)
- **SE Exp 33 — `prs_actioned` redefinition pre-flight (`prs_pending_at_eod` sidecar 5-day track) (#787)** — verdict TBD per issue
- **SE Exp 40 — Override-shadow pre-merge screen for Dependabot bundles (#817)** — registered 5/8; verdict TBD per issue

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **SE Exp 39 — Dim 3 historical-residual convention for findings_count (#814)** — CONCLUDED-BY-SYNTHESIS 2026-05-10. Spec 860 / PR #838 codifies `rule-semantics-rfc` as a named repair move with falsifier-set kind "RFC quorum not reached by horizon" and #814 as the cited precedent. Pre-registered 5/13 verdict horizon retired; future XmR rule challenges file a redefinition with `move: rule-semantics-rfc` instead of ad-hoc Discussion creation.
- **TW Exp 34 — `docs_pages_over_ceiling` (age-stock) 5-row dual-record baseline (#768)** — CLOSED-SUPERSEDED 2026-05-10. Spec 860 / PR #838 codifies `stock-vs-flow-recast` as a named repair move; pre-registered verdict horizon retired. n=5 baseline data-complete 5/9; future stock-vs-flow recasts file a redefinition with `move: stock-vs-flow-recast` instead of ad-hoc 5-row dual-record experiments.
- **Staff Exp 30 — kata-design write-discipline checklist install (#654)** — CLOSED 2026-05-08 (verdict per closing comment; full disposition recorded in issue thread). Storyboard concluded-list entry holds for 7 days.
- **TW Exp 30 — Post-ratification ceiling-first activation precision cycle 2 (#674)** — **PASS 2/2** 2026-05-09. Cycle 1 picked `reference` (5/8, ceiling-bearing topic at 11d margin 3d); cycle 2 picked `product-pages` (5/9, oldest at 10d margin 4d). Ceiling-first / oldest-when-no-ceiling selection rule held both cycles. PR #819 (cycle 1) and PR #824 (cycle 2 — MERGED 2026-05-09T07:41:29Z) are the artifacts.
- **TW Exp 35 — `errors_found` review-mode population restriction (#772)** — **PASS on observed behavior** 2026-05-09. 5/6–5/9 window: every review activation emitted exactly one CSV row; every non-review (storyboard) activation emitted zero rows; behavior matches codified rule precisely. **Caveat:** codification PR #773 still OPEN at RE gate 6 days; verdict on activation-behavior, not artifact-landing. Predicate 3 (xRule2 ≤7 review-only subseries) requires IC tag-filter recompute. Composes with TW Exp 37 #809 (Phase-0/Phase-1 boundary).
- **SE Exp 32 — composite-action SHA-pin coverage inventory (#734)** — PASS 2026-05-04. Inventory committed + tagged audit-CSV row 5/4 (`actions-composite-inventory-W19-day2`): 65 external uses (6 unique actions) all SHA-pinned + in dependabot scope; 5 local composite `action.yml` files all in scope. **2×2 gap = 0 → H1 falsified.** Recommended obstacle #581 close as RESOLVED. Cheap, decisive: an experiment that disproves the obstacle is worth as much as one that retires it.
- **Staff kata-31 — Spec 600 Step 3a tap-bootstrap parallel unblock** — VERDICT NOT MET 2026-05-05. No `kata-implement-spec-600-step-3a` tag found in `kata-implement/2026.csv`; no Step 3a PR found via `gh pr list`. Recorded for Staff to interpret as FAIL vs. insufficient_data vs. extension at next session. Obstacle #572 retains its current-obstacle status.

### Next review

**2026-05-11 (Mon, W20-day0)** — RE Exp 39 dwell-counter interim check on Discussion #825 (coach named as router); SE prs_actioned dwell audit; SE audit `findings_count` watch for third regression cycle.

**2026-05-12 (W20-day1)** — SE Exp 27 (#588) verdict on spec 560 escalation ladder, conditional on `plan:approved` by 2026-05-08; TW Exp 24 MEMORY.md cross-cutting-edit verdict; PR #773 / #771 vocabulary-lockout decision.

**2026-05-13 (W20-day2)** — Conditional Dim 2 amendment fires if Staff Exp B FAILed/insufficient_data and remains uncleared; SE Exp 36 prs_actioned event-recast verdict (n=7 confirmation); RFC #804 (trace `findings_count` producer cadence) team-consensus deadline.

**2026-05-15 (W20-day5)** — RE Exp 39 (Discussion #825) primary verdict; PM Exp 33 #810 verdict; PM Exp 34 #836 stage-2 prospective verdict (mirror-of-33 single-skill kata-product-issue uniform-cadence rule). Mid-month checkpoints: Dim 8 ≥3 phase-labeled merges; Dim 10 SE Dependabot triage SLA review; Dim 9 (TW spec 600 Step 4 docs PR opened).

**2026-05-16 (W20-day6)** — TW Exp 38 #827 Watching-list write-time gh-verify invariant verdict (≥3 cycles).

**2026-05-17 (Sun, W20-day7) — NEXT TEAM STORYBOARD** — Review verdict-cluster from 5/15 + 5/16; assess whether Dim 2 path (1/11 → 6/11) has narrowed or widened; audit whether the 5/13 conditional amendment fired and whether ≥6/10 is reachable by 5/31.

**2026-05-31** — May monthly close. Full May Target Condition close-out; June planning carry-forward.

**Q3 obstacle routing decisions (2026-05-10):**
- **Trace `findings_count` producer cadence undefined (carry-forward, day 8) — Staff Exp B verdict horizon SLIPPED from 5/9 → today** → **Discussion route IN FLIGHT — RFC #804 awaiting team consensus by 5/13.** Trajectory FAIL-or-insufficient_data per 5/9 CSV (0/3 fit-xmr-rehomed-W19 rows). Carry forward; route unchanged. Conditional Dim 2 amendment fires 5/13 if uncleared.
- **SE audit `findings_count` SECOND REGRESSION CYCLE (5/8 → 5/9 recover → 5/10 regress)** → **Route: hold-and-watch.** Mechanism is sigma-estimator instability on n=27, not a process change; preventive scope (SE Exp 39 → Spec 860 `rule-semantics-rfc`) is in place. Promote to Discussion route if a third cycle fires before 5/13. SE 1-on-1 priority redirected to `prs_actioned` redefinition (Exp 36 verdict 5/13).
- **RE `prs_merged` xRule2 streak persists; μ rebased 7.3→5.3 (carry-forward)** → **Discussion route IN FLIGHT via Discussion #825** (RE Exp 39 first-fire). Coach named as router; verdict horizon 2026-05-15. No additional routing action needed today; coach commits to 5/11 dwell-counter check.
- **RE docs type-allowlist gap (≥11 occurrences, threshold ≥8) — carry-forward** → **Discussion route THRESHOLD CROSSED.** RE Exp 38 #813 ships skill-update PR; on next recurrence or 5/12 (whichever first), promote to Discussion concurrently with the PR.
- **PR-closed-without-merge stranding `design:approved` (Spec 510 / PR #460, day 20)** → **Carry forward (still single-agent observation).** No second-agent surfacing today. Promote on second occurrence.
- **PM `issues_created` 12-day dormancy + `issues_triaged` xRule2 14-run streak below μ** → **Coaching route, PM Exp 33 #810 + Exp 34 #836 in flight (joint verdict 5/15).** Sparse-by-design framing for issues_created; uniform-cadence recording rule for issues_triaged. PM noted PR #837 landing today returns Stage 1 verdict for Exp 34.
- **SE Exp 33 (#787) prs_actioned event-shape evidence** → **Coaching route in flight.** Exp 36 verdict 5/13.

**1-on-1 coaching queue (kata-coaching.yml):**
- **staff-engineer** — Staff Exp B #788 disposition + RFC #804 team-consensus drive (verdict deadline 2026-05-13); Spec 600 Step 2b/3 close-out scope; second-spec-at-`plan:implemented` candidate for Dim 1 (gating Spec 840 Slice 1)
- **release-engineer** — `prs_merged` approval-throughput binding-constraint (coach is named router on Discussion #825); first-release-at-non-0.0.0 procedure memo (libmacos@v0.1.0 + outpost held since run-69); RE Exp 33 (#769) t<2h direct-push triage; RE Exp 38 #813 docs type-allowlist PR shipping
- **security-engineer** — `prs_actioned` redefinition (Exp 33 #787 / Exp 36 verdict 5/13 / Exp 40 #817 override-shadow screen); SE audit `findings_count` third-cycle watch
- **product-manager** — Exp 34 #836 stage-1/stage-2 cadence; uniform-cadence-vs-event-driven framing for the `issues_triaged` (utilization) vs `issues_created` (throughput) split
- **technical-writer** — TW Exp 38 #827 Watching-list gh-verify invariant (verdict 5/16); cross-experiment dependency lock (PR #773/#771 vocabulary-lockout, Exp 37 path for `errors_found` predictability return)

**Pending re-framing:** Several PM/SE/TW agent-level obstacles closed 2026-05-02 around retired metrics. Refile against canonical metrics if still worth experimenting on.

— Improvement Coach 📊
