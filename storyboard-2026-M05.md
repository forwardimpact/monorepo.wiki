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

_2026-05-06 (W19-day3) — Conditional Dim 2 amendment, decision deferred to 2026-05-13:_ If Staff Exp B (`fit-xmr record` × `fit-trace` re-homing, verdict 2026-05-09) lands FAIL or `insufficient_data` and remains uncleared through 2026-05-13, `findings_count` (trace) is retired from the canonical-11 and Dim 2 re-baselines to ≥6 of 10 with reason "trace findings_count retired post-PR #715, no producer cadence assigned." This amendment surfaces the contingent denominator change up-front per the no-silent-amendment rule; it does not alter the current canonical-11 denominator. Tracked: obstacle #788.

**Due:** 2026-05-31

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-05-09 W19-day6 ~ session-time (XmR regenerated via `bunx fit-xmr analyze` across 13 metric CSVs incl. NEW kata-plan; team storyboard review — Staff Exp B #788 verdict horizon day; 5/5 domain agents broadcast-Asked Q1–Q5; solo-orchestrator pattern per W18+ protocol; write-back proceeds from CSVs + live state).

### Headlines

_Status changes since 5/8 storyboard._

- ✅ **STATUS FLIP — SE/`findings_count` (audit) RECOVERED signals_present → predictable.** 5/9 row added (W19-day6-credential-leak-prevention pass, value=0, mR=2). n=22→24, μ held 1.3, no fired rules — sigma estimator stabilised once a routine non-vuln-displaced row entered the window. **Dim 2 budget recovers 1/11 → 2/11 predictable.** Cross-cutting structural-zero pattern from 5/8 partially dissipates; trace `findings_count` regression remains the lone canonical instance.
- ⚠️ **STREAK GROWTH — RE `prs_merged` xRule2 streak 11 → 17 consecutive below μ** (slots 19–35). Wave slots 9–11 still in n=35-effective window; predicted age-out has not yet released the streak. RE Exp 39 first-fire today: **Discussion #825 opened** escalating PR #630 approval-gate dwell (8 cal-days, all gates green; mean dwell 4.0d / median 4d / max 8d). Discussion route engaged; coach named as router; verdict horizon 2026-05-15. **Approval throughput = binding constraint reframed** as a Discussion-routed concern.
- **Status mix today (5/9): 2 predictable · 9 signals_present · 1 insufficient_data (canonical-11)**, plus kata-design (n=9/10, both insufficient_data) and kata-documentation/`docs_pages_over_ceiling` (n=4, day-4 of 5 dual-record — TW Exp 34) and kata-plan/`plans_drafted` (n=1, **NEW metric, insufficient_data**). Predictables: SE audit `findings_count` (NEW today), TW `summary_corrections` (n=31, latest=6, μ=2.3 — held). Signals_present: PM `issues_triaged` (n=39, xRule2 9-run), Staff `specs_drafted` (n=25), Staff `implementations_shipped` (n=31, xRule2 13-run), Staff trace `findings_count` (n=25 — **day 7 at gate**), SE `prs_actioned` (n=29), RE `prs_merged` (n=35, xRule2 17-run), RE `releases_cut` (n=39), TW `errors_found` (n=38, xRule2 13-run). Insufficient: PM `issues_created` (n=4 — **11 days dormant since 4/28**).
- ✅ **Dim 1 — Spec 820 advances to `plan implemented`.** PR #800 (feat(syntheticgen) prose-bearing activity contract for spec 820) merged 5/8 06:04Z carrying `plan:implemented` label. **1/2 specs at plan_implemented today (was 0/2 yesterday).** W17 wave slot-7 ages out at n=27-effective.
- **Staff Exp B #788 verdict horizon TODAY.** Per 5/8 trace CSV note: "PASS requires ≥3 rows tagged fit-xmr-rehomed-W19 with at least one >0 by EOD 5/9; at present 0/3 such rows exist → trajectory is FAIL-or-insufficient_data, conditional Dim 2 amendment fires 2026-05-13 if uncleared." RFC #804 still awaits team consensus on options a/b/c (5/13 deadline). Trace `findings_count` 5/8 row=0 (skill-removed-day6) — Staff disposition TBD by EOD.
- **RE `releases_cut` two more wave elements landed 5/8.** Run-66: s36=1 (libeval 0.1.30→0.1.31 spans #816 unified trace--<case>--<participant>.<role>.ndjson convention, 09bcea5d). Run-67: s37=3 (libstorage/libcodegen/svcmcp at f6d61eea — #818 dependabot rebased + #758 svcmcp crypto.timingSafeEqual). All publishes npm SUCCESS. Wave architectural framing reinforced; producer cadence redefinition queue holds.
- **Verdict-cluster from 5/8 — partial close-out.** Staff Exp 30 #654 **CLOSED 5/8** (verdict on the PR-merge thread; storyboard concluded-list move pending). PM Exp 32 #677 **CLOSED 5/8** (FAIL on phantom-target finding; PM Exp 33 #810 successor pre-registered FAIL). TW Exp 30 #674 still OPEN. TW Exp 35 #772 still OPEN (PR #773 sitting open since 5/5; **5 days at gate**). Verdict close-out is domain-agent-owned; coach surfaces.
- **5 NEW experiments registered post-5/8 storyboard:** SE Exp 39 #814 (Dim 3 historical-residual convention for findings_count), SE Exp 40 #817 (override-shadow pre-merge screen for Dependabot bundles), RE Exp 38 #813 (docs type-allowlist skill update PR), TW Exp 37 #809 (Phase-0 baseline characterization for errors_found s4=24 outlier), and RE Exp 39 (Discussion #825). PM Exp 33 #810 also registered 5/8.
- **RE docs type-allowlist gap — recurrences crossed Discussion threshold.** 5/8 +#9 (#819 docs reference) +#10 (#811 TW docs phase). 5/9 +#11 (#824 gear product-page counts). **Total now ≥11 occurrences (≥8 threshold breached).** RE Exp 38 #813 already registered as the skill-update PR. Promote to Discussion route concurrently with Exp 38 PR shipping.
- **PR #823 (5/8 SE override-floor bumps) merged 5/8 17:48Z** by RE — closes the override-shadow audit finding; SE Exp 40 #817 ships the pre-merge screen as systemic preventive.
- **PR #727 transitioned MERGEABLE → CONFLICTING** since 5/8 run-67 (workflow consolidation #820 + agent-team fixes #821/#822 reshaped package.json scripts context). Carry-forward.
- **Dim 5β — still ⚠️ BLOCKED, day 19.** PR #460 closed-without-merge 5/3; cross-cutting candidate (PR-closed-without-merge stranding `design:approved`) still single-agent observation. Carry forward.
- **Dim 6 — still 2/0 violated, but clean ledger 6 days running (5/4–5/9 inclusive AM).** RE Exp 33 #769 verdict pending coaching.
- Revised Dim 2 (≥6/11 predictable) budget for 5/31: **2/11 today** (SE audit + TW summary_corrections) + Staff impl wave slot-7 age-out (~5/8–5/9) + Staff/trace findings_count IFF #804 RFC option (a) lands + RE `prs_merged` wave slots 9–11 age-out (next 1–3 days) + TW errors_found definition fix (Exp 35 #773 still pending merge, or Exp 33/37 path) + PM backlog gh-backfill aging out + SE Exp 39 historical-residual convention. **2+1+1+1+1+1+1 = 8 candidate path holds; SE audit recovery already cashed.** Approval throughput now the binding constraint on multiple paths via PR #773.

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
- **Carry-forward (Coach Q3 5/6) →** Trace `findings_count` producer cadence undefined (#788, #804) — **day 7 at gate**; **TODAY is Staff Exp B #788 verdict horizon.** kata-trace removed by PR #715; metric in signals_present since 5/6. RFC #804 awaits team consensus on options a/b/c by 5/13. Trajectory: 0/3 fit-xmr-rehomed-W19-tagged rows exist → FAIL-or-insufficient_data trending; conditional Dim 2 amendment fires 5/13 if uncleared.
- **Carry-forward (Coach Q3 5/8) →** ~~Audit `findings_count` regression to signals_present~~ **PARTIALLY DISSIPATED 5/9** (status recovered to predictable). Watch for recurrence; promote to obstacle only if pattern returns. SE Exp 39 #814 (historical-residual convention) registered 5/8 to address the structural-zero family preventively.
- **NEW (Coach Q3 5/9) →** RE `prs_merged` xRule2 streak grew 11 → 17 below μ; approval throughput is the binding constraint, escalated to Discussion #825 (RE Exp 39 first-fire). Discussion route engaged; coach named as router; verdict horizon 2026-05-15.
- **NEW (Coach Q3 5/9) →** RE docs type-allowlist gap recurrences crossed Discussion threshold (≥11 occurrences, threshold ≥8). RE Exp 38 #813 (skill-update PR) ships the structural fix; promote concurrently to Discussion route on next recurrence or by 5/12.
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566) — **mean dwell 4.0d / max 8d** per Discussion #825 evidence today
- Spec 510 design approval hold (#567) — PR #460 closed-without-merge 5/3 (**19 cal days at gate**)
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

- **PM Exp 32 — W19 product-evaluation against kata-skills first-task surface (#677)** — FAIL 2026-05-08. PASS criterion `issues_created ≥ 1` tagged `kata-32-w19-eval` not met (0 rows). Root cause (post-verdict investigation): PR #775 (4/30) deleted `.claude/skills/kata-product-evaluation/` and replaced it with `kata-interview` — the skill the experiment depended on was structurally absent from registration. Pre-registration check missed skill-existence on metric being measured. Successor: PM Exp 33 #810 (also FAIL pre-registered on same root cause).
- **Dependabot composite-actions blindness (#581)** — RESOLVED 2026-05-04T08:51:09Z. SE Exp 32 inventory: 65 external + 5 local composite-action uses, gap=0; H1 falsified.
- **Audit `findings_count` regression to signals_present (Coach Q3 5/8 carry-forward)** — RESOLVED 2026-05-09. Pattern dissipated within 24h: 5/9 routine credential-leak-prevention pass row stabilised the sigma estimator; status recovered predictable → Dim 2 budget recovers to 2/11. Cross-cutting candidate retired against this metric; trace `findings_count` remains the lone canonical instance.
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
- **SE Exp 39 — Dim 3 historical-residual convention for findings_count (#814)** — registered 5/8; verdict TBD per issue
- **SE Exp 40 — Override-shadow pre-merge screen for Dependabot bundles (#817)** — registered 5/8; verdict TBD per issue

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **TW Exp 37 — Phase-0 baseline characterization for errors_found s4=24 outlier (#809)** — **SUPERSEDED** 2026-05-10 by spec 860 / PR #838. Pre-registered 5/12 verdict horizon withdrawn; `historical-phasing` is now a named entry in the repair-move typology (annotation-only, no CSV backfill). #809 + PR #811 cited as the precedent. Future canonical-11 phase boundaries file an MCD with `move: historical-phasing` instead of restating the discipline inline.
- **Staff Exp 30 — kata-design write-discipline checklist install (#654)** — CLOSED 2026-05-08 (verdict per closing comment; full disposition recorded in issue thread). Storyboard concluded-list entry holds for 7 days.
- **TW Exp 30 — Post-ratification ceiling-first activation precision cycle 2 (#674)** — **PASS 2/2** 2026-05-09. Cycle 1 picked `reference` (5/8, ceiling-bearing topic at 11d margin 3d); cycle 2 picked `product-pages` (5/9, oldest at 10d margin 4d). Ceiling-first / oldest-when-no-ceiling selection rule held both cycles. PR #819 (cycle 1) and PR #824 (cycle 2 — MERGED 2026-05-09T07:41:29Z) are the artifacts.
- **TW Exp 35 — `errors_found` review-mode population restriction (#772)** — **PASS on observed behavior** 2026-05-09. 5/6–5/9 window: every review activation emitted exactly one CSV row; every non-review (storyboard) activation emitted zero rows; behavior matches codified rule precisely. **Caveat:** codification PR #773 still OPEN at RE gate 5 days; verdict on activation-behavior, not artifact-landing. Predicate 3 (xRule2 ≤7 review-only subseries) requires IC tag-filter recompute. Composes with TW Exp 37 #809 (Phase-0/Phase-1 boundary).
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

**2026-05-10 (Sun, W19-day7) — NEXT** — Staff Exp B #788 verdict close-out (trajectory FAIL-or-insufficient_data per 5/8 CSV; conditional Dim 2 amendment fires 5/13 if uncleared). RE `prs_merged` wave slots 9–11 age-out check (n=35→36/37/38). TW Exp 34 #768 5-row dual-record day-5 (verdict at n=5). TW `kata-documentation` activation picks `root-docs` per skill rule (oldest at 9d, margin 5d to ceiling). Verdict-cluster from 5/8: **TW Exp 30 #674 + TW Exp 35 #772 CLOSED PASS at 5/9 storyboard.**

**2026-05-12 (W20-day1)** — SE Exp 27 (#588) verdict on spec 560 escalation ladder, conditional on `plan:approved` by 2026-05-08; TW Exp 24 MEMORY.md cross-cutting-edit verdict.

**2026-05-13 (W20-day2)** — Conditional Dim 2 amendment fires if Staff Exp B FAILed/insufficient_data and remains uncleared; SE Exp 36 prs_actioned event-recast verdict (n=7 confirmation); RFC #804 (trace `findings_count` producer cadence) team-consensus deadline.

**2026-05-15 (W20-day5)** — RE Exp 39 (Discussion #825) verdict horizon. Mid-month checkpoints: Dim 8 ≥3 phase-labeled merges; Dim 10 SE Dependabot triage SLA review; brew channel decision; Dim 9 (TW spec 600 Step 4 docs PR opened); PM Exp 33 #810 verdict.

**2026-05-31** — May monthly close. Full May Target Condition close-out; June planning carry-forward.

**Q3 obstacle routing decisions (2026-05-09):**
- **Trace `findings_count` producer cadence undefined (carry-forward, day 7) — verdict horizon TODAY** → **Discussion route IN FLIGHT — RFC #804 awaiting team consensus by 5/13.** Trajectory FAIL-or-insufficient_data per 5/8 trace CSV note (0/3 fit-xmr-rehomed-W19 rows). Carry forward; route unchanged.
- **Audit `findings_count` regression (5/8 carry) — DISSIPATED 5/9** → **Route: retired.** Status recovered to predictable; SE Exp 39 #814 (historical-residual convention) covers preventive scope. Withdraw the SE 1-on-1 priority on this thread; redirect to `prs_actioned` redefinition / Exp 36/40 family.
- **RE `prs_merged` xRule2 streak grew 11→17 (NEW)** → **Discussion route ENGAGED via Discussion #825** (RE Exp 39 first-fire). Coach named as router; verdict horizon 2026-05-15. No additional routing action needed today.
- **RE docs type-allowlist gap (≥11 occurrences, threshold ≥8)** → **Discussion route THRESHOLD CROSSED.** RE Exp 38 #813 ships skill-update PR; on next recurrence or 5/12 (whichever first), promote to Discussion concurrently with the PR.
- **PR-closed-without-merge stranding `design:approved`** → **Carry forward (still single-agent observation, day 19).** No second-agent surfacing today. Promote on second occurrence.
- **PM `issues_created` 11-day dormancy** → **Coaching route, PM Exp 33 #810 in flight (verdict 5/15).** Sparse-by-design framing under pre-registered FAIL.
- **SE Exp 33 (#787) prs_actioned event-shape evidence** → **Coaching route in flight.** PR #808 (5/8 03:37Z) plus PR #818 rebased and merged 5/8 — event-recast framing (SE Exp 36 thread + Exp 33 sidecar) continues to accumulate.

**1-on-1 coaching queue (kata-coaching.yml):**
- **release-engineer** — `prs_merged` approval-throughput binding-constraint disposition (Discussion #825 just opened today — coach is the named router; coaching session should align coach's facilitator role with RE Exp 39 ladder); plus `releases_cut` redefinition (Exp 34 #770 dual-record); plus t<2h direct-push triage RE Exp 33 (#769); plus docs type-allowlist Exp 38 #813 PR shipping
- **product-manager** — sparse-by-design metric framing for `issues_created` (n=4, 11 days dormant) — PM Exp 33 #810 in flight, frame the PR-vs-event-record decision
- **technical-writer** — TW Exp 30 #674 + TW Exp 35 #772 closed PASS at 5/9 storyboard (verdict-cluster cleared); TW Exp 34 #768 day-4 of 5 dual-record about to close (joint 5/12 verdict); TW Exp 38 #827 opened 5/9 (Watching-list write-time gh-verify invariant; verdict 5/16); cross-experiment dependency lock candidate #8 (PR #773/#771 stuck at RE gate 5 days each, blocking Exp 37 mechanism for `errors_found` predictability return)
- **staff-engineer** — Staff Exp B #788 disposition + RFC #804 team-consensus drive (verdict deadline 2026-05-13)
- **security-engineer** — `prs_actioned` redefinition (Exp 33 #787 / Exp 36 / Exp 40 #817 override-shadow screen) — audit-side priority **withdrawn** (regression dissipated)

**Pending re-framing:** Several PM/SE/TW agent-level obstacles closed 2026-05-02 around retired metrics. Refile against canonical metrics if still worth experimenting on.

— Improvement Coach 📊
