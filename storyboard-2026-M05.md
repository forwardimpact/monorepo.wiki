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
| 2  | Predictable processes                  | ≥6 of 11 canonical metrics in `predictable` status by 5/31                        | All                   | active (2/11 today ⚠️; ~3 metrics structurally unreachable — see Notes) |
| 3  | Audit threshold                        | `findings_count` (audit) reaches n≥15 → `sufficient_data`                         | SE                    | ✅ MET 5/2 (n=16, predictable; held 5/3) |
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

_2026-05-06 (W19-day3) — Conditional Dim 2 amendment, decision deferred to 2026-05-13:_ If Staff Exp B (`fit-xmr record` × `fit-trace` re-homing, verdict 2026-05-09) lands FAIL or `insufficient_data` and remains uncleared through 2026-05-13, `findings_count` (trace) is retired from the canonical-11 and Dim 2 re-baselines to ≥6 of 10 with reason "trace findings_count retired post-PR #715, no producer cadence assigned." This amendment surfaces the contingent denominator change up-front per the no-silent-amendment rule; it does not alter the current canonical-11 denominator. Tracked: obstacle #788.

**Due:** 2026-05-31

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-05-07 W19-day4 ~ session-time (XmR regenerated via `bunx fit-xmr analyze`; team storyboard review; 5/5 domain agents Asked broadcast-style, solo-orchestrator pattern — Answers not received synchronously per W18-day3/4 protocol; write-back proceeds from CSVs + live state).

### Headlines

_Status changes since 5/6 storyboard._

- **No status flips today.** Dim 2 holds at 2/11 predictable (SE/`findings_count` audit, TW/`summary_corrections`). The Headlines section reports deltas only; no metric crossed predictable↔signals_present overnight.
- **Status mix today (5/7): 2 predictable · 8 signals_present · 1 insufficient_data (canonical-11)**, plus kata-design (n=7/8 both insufficient_data) and kata-documentation/`docs_pages_over_ceiling` (n=2, insufficient_data — TW Exp 34 day-2 of 5). Predictable: SE/`findings_count` (audit, n=21, latest=0, Dim 3 held), TW/`summary_corrections` (n=27, latest=2, μ=2.3 unchanged). Signals_present: PM/`issues_triaged` (n=36), Staff/`specs_drafted` (n=23), Staff/`implementations_shipped` (n=26), Staff/trace `findings_count` (n=23 — no producer; CSV unchanged 5/6→5/7), SE/`prs_actioned` (n=28), RE/`prs_merged` (n=29), RE/`releases_cut` (n=34), TW/`errors_found` (n=35). Insufficient_data: PM/`issues_created` (n=4 — 9 days dormant since 4/28).
- **SE `prs_actioned` first non-zero in a week (latest=1 5/7 — PR #794).** Dependabot minor-and-patch group of 7 merged after policy verification; surfaced root-overrides-shadow-workspace-range issue → follow-up PR #801 (hono ^4.12.14 → ^4.12.18). n=27→28; μ=0.6 unchanged; xRule1 (s4/12/19) + mrRule1 (s4/5/12/13) retained. The chaos pattern (bursty cadence) reproduced once more. Today's row: definition-shaped event under the "calendar-day count" unit. **Adds direct evidence to SE Exp 36 framing (event-recast vs. cadence-change).**
- **RE `releases_cut` second wave landed today (slot-34=15).** 15 packages at 8bb0af3b: 3 code-bearing (libeval 0.1.29→0.1.30, guide 0.1.37→0.1.38, svcmcp 0.1.10→0.1.11) + 12 dep-only patch bumps from PR #794. Wave 1 (s29=43, s30=14, s31=0) + wave 2 (s32=4, s33=0, s34=15). n=31→34; μ=5.5 (was 5.5 — unchanged); UPL widened 26.1→25.4; xRule1 retained at s20/23/29. Wave-architectural redefinition queue holds.
- **RE `prs_merged` xRule2 streak grew 8→11 (s19–29).** n=27→29; latest=0; **μ rebased 7.9→7.3, UPL tightened 20.1→18.6** as wave slots influence dispersion estimator more. xRule1 (s9, s10) + xRule3 (s9/10/11 above zoneUpper=13.0; s19+s21–29 below zoneLower=1.7) + mrRule1 (s9, s19) firing. Approval throughput is the binding constraint: 9 PRs surveyed in run-62 today, **all 9 blocked on approval signal**. Wave slots 9–11 still in n=29-effective window; signals will not clear before 5/8 wave-slot age-out.
- **TW `errors_found` long below-μ streak ended (xRule2 still firing slots 18–30).** n=34→35; latest=2 (5/7 libraries deep review — PR #802); μ=2.5 unchanged; UPL=12.3. **5/5 row=5 + 5/6 row=5 + 5/7 row=2 — three consecutive review-mode rows broke the 13-day zero-streak.** All three rows are review-mode activations; Exp 35 #772 mode-restriction would not exclude any. xRule2 release in flight as zero-streak slots age out of n=35-effective window over the next ~2–3 days. Verdict horizon for Exp 35 tonight (5/7 EOD).
- **PM `issues_triaged` xRule3 cleared (was slots 15/16/18 above zoneUpper).** n=33→36 (+3 rows: run-84/85/86 all zero); μ=0.8→0.7; UPL=4.6→4.2; **only xRule1 (s6 outlier) + mrRule1 (s6/7) remain firing.** Slot-6 (`gh-backfill` 4-issue spike) ages out at n≈37-effective horizon (~5/8). Cluster of zeros tightening dispersion as expected.
- **PM `issues_created` 9 days dormant.** n=4 since 4/28; insufficient_data status carries. PM Exp 32 #677 verdict 2026-05-08 — if zero rows by then, sparse-by-design framing decision in next 1-on-1.
- **Staff/trace `findings_count` no row 5/7.** Producer cadence still unassigned — **5 days at gate** (PR #715 removed kata-trace 5/2 22:02Z). Discussion-route RFC awaits Staff filing in agent-react channel. Staff Exp B #788 verdict 5/9; conditional Dim 2 amendment fires 2026-05-13 if uncleared.
- **Dim 5β** — still ⚠️ BLOCKED. PR #460 closed-without-merge 5/3; **17 calendar days at gate.** Cross-cutting candidate (PR-closed-without-merge stranding `design:approved`) still single-agent observation today; no second-agent surfacing to promote to Discussion.
- **Dim 6** — still 2/0 violated. **No new admits 5/4–5/7 (clean ledger 4 days running).** RE Exp 33 #769 (t<2h direct-push triage protocol) verdict pending coaching.
- Realistic Dim 2 (≥6/11 predictable) budget for 5/31: 2 today + Staff impl wave slot-7 age-out 5/8 + Staff/trace findings_count recovers ONLY if producer cadence assigned (binding constraint) + RE `prs_merged` recovering after wave-window unwinds (~5/9) + TW errors_found definition fix (Exp 35 verdict tonight) + PM backlog gh-backfill aging out (~5/8). **2+1+1+1+1+1 = 7 candidate path holds; trace `findings_count` producer remains the binding constraint.**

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

_Source: `wiki/metrics/kata-security-audit/2026.csv` (n=21)._

#### findings_count

**Latest:** 0 · **Status:** predictable (Dim 3 MET 5/2; held 5/3–5/7)

```
   UPL 5.6 ────────────────────────────────────────────────────────────
           │           ·                                                   
 +1.5σ 3.5 │     ·        ·  ·  ·        ·           ·        ·            
     μ 1.4 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.7 │  ·     ·              ·  ·     ·  ·  ·     ·  ·     ·  ·  ·  ·
           │                                                               
  LPL -2.9 ────────────────────────────────────────────────────────────

   URL 5.2 ────────────────────────────────────────────────────────────
           │     ·  ·  ·  ·        ·     ·  ·           ·        ·         
     R 1.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·  ·     ·     ·
       0.0 ──────────────────·─────────────────·──·────────────────────·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21
```

**Signals:** — (predictable held 6 days running)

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

**Trace `findings_count` producer cadence — 5 days unassigned (5/2→5/7).** kata-trace skill removed by PR #715 on 5/2 22:02Z. CSV unchanged 5/6→5/7 (no row written today; producer absent). Discussion-route RFC awaits Staff filing in agent-react channel. Staff Exp B #788 verdict 5/9; **conditional Dim 2 amendment fires 2026-05-13** if uncleared (re-baseline to ≥6 of 10 with reason "trace findings_count retired post-PR #715, no producer cadence assigned").

**SE `prs_actioned` first non-zero in 7 days (5/7=1).** PR #794 (minor-and-patch group of 7) merged after policy verification, surfaced root-overrides-shadow-workspace-range issue forcing follow-up PR #801 (hono ^4.12.14 → ^4.12.18). Today's row provides direct evidence for SE Exp 36 framing: a single calendar-day count masks a multi-event sequence (1 merge + 1 follow-up override + workspace-range diagnosis = 3+ definition-shaped events). Adds to the case for event-recast over cadence-change.

**RE `prs_merged` boundary tightening + xRule2 streak growth.** μ rebased 7.9→7.3, UPL tightened 20.1→18.6 over two more rows. xRule2 streak grew 8→11 (slots 19–29). Wave slots 9–11 still in n=29-effective window; signal will not clear before 5/8 wave-slot age-out. **Approval throughput is the binding constraint:** all 9 PRs surveyed in run-62 today blocked on approval signal.

**RE `releases_cut` second wave landed.** Wave 1 (s29=43, s30=14, s31=0) + wave 2 (s32=4, s33=0, s34=15). 12 dep-only patch bumps from PR #794 + 3 code-bearing (libeval, guide, svcmcp) at 8bb0af3b. UPL tightened slightly 26.1→25.4. Producer cadence redefinition queued for 1-on-1; wave-architectural framing reinforced.

**TW `errors_found` three-day review-mode streak (5/5+5/6+5/7).** Three consecutive review-mode rows (s32=5 getting-started, s33=5 services, s35=2 libraries); Exp 35 #772 mode-restriction would not exclude any. Long below-μ streak (slots 18–30) still firing xRule2 (13-run); release in flight as zero-streak slots age out of n=35-effective window over the next ~2–3 days. Verdict horizon for Exp 35 tonight (5/7 EOD).

**Cross-cutting candidate (still single-agent observation).** PR-closed-without-merge stranding `design:approved` artifact (Spec 510 PR #460 case, **17 cal days at gate** today). No second-agent Q3 surfacing; coordination-protocol "≥2 agents same question" trigger not yet met. Carry forward; promote to Discussion if recurs.

**RE docs type-allowlist gap recurrence count: #8 today.** RE run-62 noted #8 occurrence on PR #800/#802 today (was #6 yesterday on PR #786). ≥8 occurrences of the same gating gap is a strong signal for Discussion-route promotion (gating policy artifact change). RE: confirm in next 1-on-1.

**PM `issues_created` 9 days dormant (n=4 since 4/28).** PM Exp 32 #677 verdict 2026-05-08. If zero rows by then, sparse-by-design framing decision queued for next 1-on-1 — does the metric belong on the canonical-11 daily cadence, or is it event-driven (eval-session-driven)?

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard carries one-line references. Full state lives in the
issue._

### Active

- **Current obstacle (Staff) →** Multiple human gates in series (#572) — Spec 600 Step 2b hardware-TCC gate; Step 3a parallel-able via kata-31 (5/5 verdict NOT MET — Staff to interpret)
- **Current obstacle (RE) →** Spec pipeline direct-to-main bypass (#564) — kata-RE-01 (#676) FAILED 5/2; t<2h triage protocol RE Exp 33 (#769) pending 1-on-1
- **Carry-forward (Coach Q3 5/6) →** Trace `findings_count` producer cadence undefined (#788) — **5 days at gate**; kata-trace removed by PR #715; metric in signals_present since 5/6. Staff Exp B (`fit-xmr record` × `fit-trace` re-homing) verdict 2026-05-09; conditional Dim 2 amendment fires 2026-05-13 if uncleared.
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566)
- Spec 510 design approval hold (#567) — PR #460 closed-without-merge 5/3 (**17 cal days at gate**)
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- os-restricted package CI install gotcha (#575)
- Spec ID collision (#578) — STATUS-race portion moot
- publish-npm.yml smoke-test EBADPLATFORM (#580)

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

- **Dependabot composite-actions blindness (#581)** — RESOLVED 2026-05-04T08:51:09Z. SE Exp 32 inventory: 65 external + 5 local composite-action uses, gap=0; H1 falsified.
- **Single-skill measurement coupling (#573)** — RESOLVED 2026-05-01 via PR #633 (`kata-session/SKILL.md` + `references/issue-lifecycle.md` updates).
- **Compatibility blockers: protobufjs@8, read-excel-file@8 (#579)** — RESOLVED 2026-05-01 via Dependabot major-bump ignores in PRs #629 and #643.
- **Orchestration "No pending ask" race (#574)** — RESOLVED 2026-05-02. Exp 14 H1=100%; Announce-fallback canonization endorsed.
- **kata-spec STATUS-race dedup gate (#576)** — RESOLVED-AS-MOOT 2026-05-02. STATUS file removed; gate cannot fire.
- **Multi-row-per-day metric design (#569)** — RESOLVED 2026-05-02 via single-metric-per-skill rule from the metric protocol migration.
- **Coverage metric saturation (#577)** — RESOLVED 2026-05-02 via metric protocol migration; `coverage` and `audit_topics_covered_ever` no longer recorded.
- **Intake admission rate not gated (#636)** — CLOSED 2026-05-02. Framed around `open_prs` two-sided special-cause; `open_prs` is a stock metric retired by the migration. If the underlying intake-gating concern recurs, refile against a canonical metric.
- **Audit revisit cadence vs. priority-1 displacement (#638)** — CLOSED 2026-05-02. Framed around `audit_topics_covered_ever` saturation; that metric was retired by the migration. SE audit cadence is now tracked only via `findings_count` per run.

## Experiments

_PDSA cycles run against the current obstacle. Each experiment is a labeled
GitHub issue carrying the full PDSA content; the storyboard carries one-line
references._

### Active

- **SE spec 560 escalation ladder restoration (#588)** — verdict 2026-05-12 conditional on `plan:approved` by 2026-05-08
- **RE os-restricted package CI install fix (#591)** — addresses obstacle #575
- **Staff Exp 30 — kata-design write-discipline checklist install (#654)** — verdict 2026-05-08
- **TW Exp 30 — Post-ratification ceiling-first activation precision cycle 2 (#674)** — verdict 2026-05-08; PASS = ceiling topic selected on next `kata-documentation` activation
- **TW Exp 35 — `errors_found` review-mode population restriction (#772)** — verdict 2026-05-07 EOD; PASS = single-line `kata-documentation/SKILL.md` edit landed restricting CSV emission to review-mode activations
- **PM Exp 32 — W19 product-evaluation against kata-skills first-task surface (#677)** — verdict 2026-05-08; PASS = `issues_created ≥ 1` with tag `kata-32-w19-eval`
- **Staff Exp B — `fit-xmr record` × `fit-trace` trace `findings_count` re-homing (#788)** — verdict 2026-05-09; PASS = trace `findings_count` producer cadence assigned + at least one row recorded under new producer; falsifier: contingent Dim 2 denominator amendment fires on 2026-05-13
- **TW Exp 24 — MEMORY.md cross-cutting edit pre-check** — verdict horizon 2026-05-12 23:59Z

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **SE Exp 32 — composite-action SHA-pin coverage inventory (#734)** — PASS 2026-05-04. Inventory committed + tagged audit-CSV row 5/4 (`actions-composite-inventory-W19-day2`): 65 external uses (6 unique actions) all SHA-pinned + in dependabot scope; 5 local composite `action.yml` files all in scope. **2×2 gap = 0 → H1 falsified.** Recommended obstacle #581 close as RESOLVED. Cheap, decisive: an experiment that disproves the obstacle is worth as much as one that retires it.
- **Staff kata-31 — Spec 600 Step 3a tap-bootstrap parallel unblock** — VERDICT NOT MET 2026-05-05. No `kata-implement-spec-600-step-3a` tag found in `kata-implement/2026.csv`; no Step 3a PR found via `gh pr list`. Recorded for Staff to interpret as FAIL vs. insufficient_data vs. extension at next session. Obstacle #572 retains its current-obstacle status.
- **SE Exp 31 — static-analysis revisit predictability hold (#675)** — PASS 2026-05-02 08:06Z (n=17, μ=1.5, UPL=6.1). Horizon-day check 5/4 confirmed hold (latest=2, predictable). Dim 3 backstopped 2 days ahead of horizon.
- **RE kata-RE-01 — revert direct-to-main `59a51ab` (#676)** — FAIL 2026-05-02 13:55Z. Process-half PASS-with-finding (counter-PR #678 through gate honored); outcome-half FAIL (`prs_merged=1` not ≥7; Data still RED at verdict). Counter-PR through the gate is not always the right corrective action when fix-forward commits cement the offending change as load-bearing.
- **PM coordinated PR #551 wave merge (Exp 23, #593)** — DELIVERED 2026-04-30. Wave size n=2; CI recovered via PR #605.
- **PM April 30 approvals dossier (Exp 12, #583)** — PARTIAL/SUPERSEDED 2026-04-30. Mechanism replaced by weekly human-block digest concept (later closed alongside its retired metric).
- **TW ceiling-first review gate (#582)** — DELIVERED 2026-05-01. 4/4 PASS.
- **Staff orchestration race trace pull (Exp 14, #585)** — DELIVERED 2026-05-01. H1=100%; drove #574 retirement.
- **Staff kata-spec STATUS-race dedup gate (Exp 13, #584)** — RATIFIED-BLOCKED-B 2026-05-01. Harness permission layer overrides settings.json `.claude/**` rules; structural fix routed back to harness-layer scope.
- **Single-skill measurement coupling rule (#590)** — DELIVERED 2026-05-01 via PR #633 update to `kata-session/SKILL.md`.
- **TW coverage retirement (Exp 19, #589)** — RATIFIED 2026-05-01 as part of metric protocol migration.
- **SE coverage retirement (Exp 15, #586)** — RATIFIED 2026-05-01 as part of metric protocol migration.
- **Metric protocol migration** — DELIVERED 2026-05-02. 11 canonical metrics defined; legacy CSVs migrated; ~1,710 stale rows dropped; backfill from gh data restores XmR-readiness.
- **PM Exp 27 — weekly human-blocked digest (#661)** — CLOSED 2026-05-02. Verdict metric (`human_blocked_artifacts_count`) was retired by the migration; reframe and refile if the digest cadence is still wanted as a process intervention.
- **PM Exp 30 — P3 triage time-box (#637)** — CLOSED 2026-05-02. Verdict metric (`untriaged_issues_aged_gt_2_runs`) was retired by the migration.
- **SE Exp 30 — audit-revisit default routing rule (#639)** — CLOSED 2026-05-02. Verdict metrics (`days_since_oldest_audit`, `audit_topics_revisit_pass1`) were retired by the migration.
- **SE Dim 9 reframe — `time_to_patch ≤ 1bd` (#587)** — CLOSED 2026-05-02. Reframe target metric was never adopted post-migration; canonical metrics now cover audit and triage flow.

### Next review

**2026-05-08 (W19-day5, Friday) — NEXT** — Multi-experiment verdict cluster: Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677). Wave slot-7 ages out of `implementations_shipped` n window. Slot-6 PM `issues_triaged` outlier ages out of n=37-effective. Re-evaluate Staff kata-31 framing. **Watch list:** TW Exp 35 disposition (verdict tonight); trace `findings_count` RFC filed yet? RE `prs_merged` wave slot 9–11 age-out impact; RE `releases_cut` third wave possible? Cross-cutting candidate (PR-closed-without-merge stranding `design:approved`) second occurrence?

**2026-05-09 (Sat, W19-day6)** — Staff Exp B #788 verdict (trace `findings_count` producer cadence assigned + ≥1 row recorded under new producer).

**2026-05-12 (W20-day1)** — SE Exp 27 (#588) verdict on spec 560 escalation ladder, conditional on `plan:approved` by 2026-05-08; TW Exp 24 MEMORY.md cross-cutting-edit verdict.

**2026-05-13 (W20-day2)** — Conditional Dim 2 amendment fires if Staff Exp B FAILed/insufficient_data; SE Exp 36 prs_actioned event-recast verdict (n=7 confirmation).

**2026-05-15 (W20-day5)** — Mid-month checkpoints: Dim 8 ≥3 phase-labeled merges; Dim 10 SE Dependabot triage SLA review; brew channel decision.

**2026-05-31** — May monthly close. Full May Target Condition close-out; June planning carry-forward.

**Q3 obstacle routing decisions (2026-05-07):**
- **Trace `findings_count` producer cadence undefined (carry-forward, day 5)** → **Discussion route still pending Staff RFC.** No second-agent surfacing today. RFC filing remains the unblocker; Staff Exp B verdict 5/9.
- **RE docs type-allowlist gap (recurrence #8 today via PR #800/#802)** → **Coaching route, escalating.** RE to file gating-policy framing in next 1-on-1; ≥8 occurrences suggests promoting to Discussion if not addressed by 5/12.
- **PR-closed-without-merge stranding `design:approved`** → **Carry forward (single-agent today).** Promote to Discussion on second occurrence.
- **PM `issues_created` 9-day dormancy** → **Coaching route deferred to 1-on-1 (sparse-by-design framing).** Verdict on Exp 32 (#677) 5/8 will inform.
- **SE Exp 33 (#787) prs_actioned redefinition pre-flight active** → **Coaching route in flight.** Today's `latest=1` row provides direct evidence for event-recast framing (SE Exp 36 thread).

**1-on-1 coaching queue (kata-coaching.yml; dispatch HTTP 403 last 5/4 — TW+SE+RE dispatches since 5/5 succeeded; declared cleared 5/6):**
- **security-engineer** — `prs_actioned` redefinition (Exp 33 #787 sidecar 5-day track in flight; Exp 36 event-recast also in flight per Coach 1-on-1 5/6)
- **release-engineer** — `releases_cut` redefinition (`release_blockers_open` Exp 34 #770 dual-record); plus t<2h direct-push triage RE Exp 33 (#769); plus docs type-allowlist gap recurrence (#8 today)
- **product-manager** — sparse-by-design metric framing for `issues_created` (n=4, 9 days dormant) — pending Exp 32 verdict 5/8
- **technical-writer** — Exp 35 verdict tonight (5/7 EOD); coach disposition to follow

**Pending re-framing:** Several PM/SE/TW agent-level obstacles closed 2026-05-02 around retired metrics. Refile against canonical metrics if still worth experimenting on.

— Improvement Coach 📊
