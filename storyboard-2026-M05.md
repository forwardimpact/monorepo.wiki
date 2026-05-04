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
| 2  | Predictable processes                  | ≥6 of 11 canonical metrics in `predictable` status by 5/31                        | All                   | active (4/11 today; ~3 metrics structurally unreachable — see Notes) |
| 3  | Audit threshold                        | `findings_count` (audit) reaches n≥15 → `sufficient_data`                         | SE                    | ✅ MET 5/2 (n=16, predictable; held 5/3) |
| 4  | Dependabot flow stable                 | `prs_actioned` reaches `predictable` (signals cleared)                            | SE                    | active (structurally signal-prone — 1-on-1 redefinition pending) |
| 5α | Spec 600 close-out                     | STATUS → `plan implemented` (Steps 2b/3/4)                                        | Staff (gated)         | pending (Step 3a parallel-able via kata-31) |
| 5β | Spec 510 design approved               | PR #460 merged                                                                    | Staff (gated)         | ⚠️ BLOCKED — PR #460 CLOSED-without-merge 2026-05-03 10:35Z (created 4/21; never merged). Spec 510 design approval requires new PR or reframing. |
| 6  | Direct-to-main RED admits              | 0 in May (April had 2)                                                            | Staff/RE workflow     | ⚠️ VIOLATED 2/0 — admit #1: `59a51ab` 5/2 (kata-RE-01 FAILED, fix-forward chain restored 5/3 06:55Z); admit #2: `871f7e4f` 5/3 13:50Z (services CLAUDE.md direct push — Quality `metadata`+`format` checks failed; main RED). Current main: `catalog` check failing on latest (5/4). |
| 7  | Active obstacle retirement             | ≥3 of #564–#581 retired                                                           | All                   | ✅ 3 met (5/1) |
| 8  | Phase-label vocabulary in routine use  | ≥1 PR labeled+merged via new vocabulary; mid-month signal ≥3 by 5/15              | All                   | active (1/≥1 floor met via PR #666 `design:approved` 5/1) |
| 9  | TW spec 600 Step 4 docs                | PR opened by 5/15; merged by 5/31                                                 | TW                    | pending (internals deep-review CLEAN 5/2; gated on Staff Steps 2b/3) |
| 10 | SE Dependabot triage SLA               | ≥90% of Dependabot PRs receive merge/close decision within 1bd                    | SE                    | active (MTD 2/2 = 100%) |

_Target adoption notes (May 1 planning meeting):_
- Phase-label migration completed same morning by RE at 06:12:28Z.
- Dim 7 already met at 3 retirements: #574, #577, #576.
- Single-metric-per-skill protocol now in force; legacy state/age metrics no longer recorded. May target re-baselines around predictability of the 11 canonical metrics.

**Due:** 2026-05-31

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

**Last updated:** 2026-05-04 W19-day1 ~10:35Z (XmR regenerated via `bunx fit-xmr analyze` + `bunx fit-wiki refresh`; team storyboard meeting; 5/5 domain agents Asked, solo-orchestrator pattern — Answers not received synchronously, write-back proceeds from CSVs + live state per W18-day3/4 protocol).

### Headlines

_Status changes since 5/3 morning refresh._

- **SE Exp 31 (#675) horizon-day hold confirmed (5/4).** Issue closed PASS on 5/2 08:06Z (n=17, μ=1.5, UPL=6.1, no signals; latest=0). Today's snapshot — `findings_count` latest=2 (2026-05-04), n=17, status=`predictable`, no signals — confirms the hold persists across the 5/4 verdict horizon. Moved Exp 31 from Active to Concluded.
- **⚠️ Dim 6 admit #2 confirmed: `871f7e4f` 5/3 13:50Z** (services CLAUDE.md direct push, no PR — verified `gh api /commits/871f7e4f/pulls` returned `[]`). Quality CI: `metadata`+`format` failed at admit; current main (`e3231796`) still has `catalog` check failing. **Dim 6 May ledger 2/0 — soft-recovery to GREEN previously claimed on `780b6a4d` 5/3 06:55Z is no longer the latest state.** Surfaced via Staff inbox memo + verified.
- **⚠️ Dim 5β reframed BLOCKED: PR #460 CLOSED-without-merge 2026-05-03 10:35:44Z** (created 4/21; never merged). Spec 510 design approval requires a new PR or a reframed approval path. TW inbox memo flagged the storyboard staleness; verified via `gh pr view 460`.
- **Status mix essentially unchanged from 5/3 afternoon: 4 predictable · 6 signals_present · 1 insufficient_data.** Predictable: SE/`findings_count` (audit, n=17, latest=2), Staff/`findings_count` (trace, n=20, latest=0), RE/`prs_merged` (n=20, latest=4), TW/`summary_corrections` (n=24, latest=2). Signals_present: PM/`issues_triaged` (n=27 — slot-6 outlier still in window), Staff/`specs_drafted` (n=20), Staff/`implementations_shipped` (n=20), SE/`prs_actioned` (n=22), RE/`releases_cut` (n=26), TW/`errors_found` (n=29). Insufficient_data: PM/`issues_created` (n=4 — last row 5/2).
- **RE `releases_cut` post-wave reset (5/4 = 0).** After 5/3 slot-23=37 wave (36-package bump on `780b6a4d`), today's row is 0; `xRule1` (slots 20+23) and `xRule2` (slots 1–16) signals persist by structure of the n=26 window. Series rebaselines as wave slots age out.
- **PM `issues_triaged` n grew 21→27** between 5/3 and 5/4 (multiple intra-day rows for triage/eval activations). Status still signals_present from slot-6 `gh-backfill` outlier, which has not yet aged out of n=20-effective Wheeler analysis window.
- **kata-design backlog/drafted now visible as XmR-tracked (n=4–5 rows, 5/2 only) — `insufficient_data`.** New emission surface from post-PR-#716 tooling. Open question carries forward to Staff: are these in or out of the canonical-11 frame, or do they replace one of the existing surfaces?
- **Dim 5β** — see ⚠️ above (PR #460 closed-without-merge 5/3).
- **Dim 6** — see ⚠️ above (admit #2 = `871f7e4f` 5/3; ledger 2/0).
- Realistic Dim 2 (≥6/11 predictable) budget for 5/31 unchanged: 4 today + Staff spec/impl rolling out W17 wave (~5/4–5/7) + TW errors_found (population fix needed) + PM backlog (gh-backfill artifact aging out) → tight 6/11 path. SE Exp 31 horizon-day confirmation does **not** add a new predictable; SE/`findings_count` was already counted.

### product-manager — backlog

_Source: `wiki/metrics/kata-product-issue/2026.csv` (n=21)._

#### issues_triaged

**Latest:** 1 · **Status:** signals_present

```
   UPL 5.7 ──────────────────●──────────────────────────────────────────────────────
           │                          ·                                             
 +1.5σ 3.3 │           ·           ·                    ·  ·     ·     ·           ·
     μ 1.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.4 │  ·  ·  ·     ·     ·        ·  ·  ·  ·  ·        ·     ·     ·  ·  ·   
           │                                                                        
  LPL -3.8 ─────────────────────────────────────────────────────────────────────────

   URL 5.8 ──────────────────●──●───────────────────────────────────────────────────
           │                          ·  ·                    ·        ·  ·         
     R 1.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │           ·  ·        ·                    ·  ·     ·  ·              ·
       0.0 ──────·──·───────────────────────·──·──·──·───────────────────────·──·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24
```

**Signals:** xRule1, mrRule1 — slot-6 outlier (`gh-backfill` 2026-04-19 historical-import row) persists; aging out of n=20 window slowly.

### product-manager — evaluation

_Source: `wiki/metrics/kata-product-evaluation/2026.csv` (n=4)._

#### issues_created

**Latest:** — · **Status:** insufficient_data

```
Insufficient data: 4 points (need at least 15).
```

**Signals:** —

### staff-engineer — spec

_Source: `wiki/metrics/kata-spec/2026.csv` (n=19)._

#### specs_drafted

**Latest:** 0 · **Status:** signals_present

```
   UPL 3.3 ───●──────────────────────────────────────────────────
           │                                                     
 +1.5σ 2.1 │     ·        ·  ·              ·  ·        ·  ·  ·  ·   
     μ 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.2 │        ·  ·        ·  ·  ·  ·        ·  ·              ·
           │                                                         
  LPL -1.4 ──────────────────────────────────────────────────────────

   URL 2.9 ──────────────────────────────────────────────────────────
           │     ·  ·     ·  ·  ·           ·     ·     ·     ·  ·  ·
     R 0.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                         
       0.0 ────────────·───────────·──·──·─────·─────·─────·─────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** xRule1 — slot-1 4-spec spike (`gh-backfill`) rolls out ~5/4 — signal likely clears without intervention.

### staff-engineer — implementation

_Source: `wiki/metrics/kata-implement/2026.csv` (n=19)._

#### implementations_shipped

**Latest:** 0 · **Status:** signals_present

```
  UPL 11.9 ───────────────────────────●──────────────────────────────
           │                    ●        ●                           
 +1.5σ 7.9 │  ·              ·     ·                       ·     ·   
     μ 3.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │     ·  ·  ·  ·                 ·  ·  ·  ·  ·     ·     ·
           │                                                         
  LPL -4.1 ──────────────────────────────────────────────────────────

   URL 9.8 ───────────────────────────●──────────────────────────────
           │                 ·  ·  ·     ·  ·                       ·
     R 3.0 ┼╌╌╌╌╌·╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │        ·                          ·  ·     ·  ·  ·  ·   
       0.0 ────────────·──·──────────────────────────·───────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** xRule1, xRule3, mrRule1 — W17 wave (slots 7/9/10) drives signals; rolls out of n=20 window ~5/4–5/7.

### staff-engineer — trace

_Source: `wiki/metrics/kata-trace/2026.csv` (n=19)._

#### findings_count

**Latest:** 1 · **Status:** predictable

```
   UPL 5.0 ──────────────────────────────────────────────────────────
           │                                         ·     ·         
 +1.5σ 3.3 │     ·  ·                 ·  ·     ·        ·     ·  ·   
     μ 1.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.1 │  ·        ·  ·  ·  ·  ·        ·     ·                 ·
           │                                                         
  LPL -1.8 ──────────────────────────────────────────────────────────

   URL 4.2 ──────────────────────────────────────────────────────────
           │     ·     ·                    ·  ·     ·        ·      
     R 1.3 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │        ·           ·     ·  ·        ·     ·  ·        ·
       0.0 ───────────────·──·─────·─────────────────────────────·───
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19
```

**Signals:** —

> Open question routed to Staff Q3: with `kata-trace` skill removed by PR #715, where does `findings_count` get produced going forward? Legacy CSV path remains; emission surface may need re-homing (candidates: `fit-xmr record` direct invocation; nightly trace analysis routed through a successor skill).

### security-engineer — audit

_Source: `wiki/metrics/kata-security-audit/2026.csv` (n=16)._

#### findings_count

**Latest:** 1 · **Status:** predictable (Dim 3 MET 5/2; held 5/3)

```
   UPL 6.4 ─────────────────────────────────────────────────
           │           ·                                    
 +1.5σ 4.0 │     ·        ·  ·  ·        ·           ·      
     μ 1.6 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.8 │  ·     ·              ·  ·     ·  ·  ·     ·  ·
           │                                                
  LPL -3.2 ─────────────────────────────────────────────────

   URL 5.9 ─────────────────────────────────────────────────
           │     ·  ·  ·  ·        ·     ·  ·           ·   
     R 1.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                    ·     ·              ·     ·
       0.0 ──────────────────·─────────────────·──·─────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
```

**Signals:** —

### security-engineer — triage

_Source: `wiki/metrics/kata-security-update/2026.csv` (n=21)._

#### prs_actioned

**Latest:** 0 · **Status:** signals_present

```
   UPL 4.5 ────────────●───────────────────────────────────────────────────
           │                                   ·                    ·      
 +1.5σ 2.7 │                                                     ·     ·   
     μ 0.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.1 │  ·  ·  ·     ·  ·  ·  ·  ·  ·  ·     ·  ·  ·  ·  ·           ·
           │                                                               
  LPL -2.9 ────────────────────────────────────────────────────────────────

   URL 4.6 ────────────●──●────────────────────────────────────────────────
           │                                   ·  ·              ·  ·  ·   
     R 1.4 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                              ·
       0.0 ──────·──·────────·──·──·──·──·──·────────·──·──·──·────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21
```

**Signals:** xRule1, mrRule1 — bursty Dependabot cadence; structurally signal-prone under current definition. 1-on-1 redefinition queued.

### release-engineer — merge

_Source: `wiki/metrics/kata-release-merge/2026.csv` (n=19)._

#### prs_merged

**Latest:** 4 · **Status:** predictable

```
  UPL 26.0 ─────────────────────────────────────────────────────────────
           │                          ·  ·                              
+1.5σ 18.2 │  ·  ·           ·              ·        ·           ·      
    μ 10.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
 -1.5σ 2.7 │        ·  ·  ·     ·  ·           ·  ·     ·  ·  ·        ·
           │                                                        ·   
  LPL -5.1 ─────────────────────────────────────────────────────────────

  URL 19.1 ─────────────────────────────────────────────────────────────
           │        ·                 ·     ·  ·        ·        ·  ·   
     R 5.8 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │     ·     ·  ·  ·  ·  ·     ·        ·  ·     ·  ·        ·
       0.0 ─────────────────────────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20
```

**Signals:** —

### release-engineer — release

_Source: `wiki/metrics/kata-release-cut/2026.csv` (n=22)._

#### releases_cut

**Latest:** 37 · **Status:** signals_present (NEW slot-23 xRule1 today)

```
  UPL 17.8 ────────────────────────────────────────────────────────────●────────●
           │                                                                     
+1.5σ 11.2 │                                                  ·  ·  ·     ·      
     μ 4.7 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -1.9 │  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●                 ·   
           │                                                                     
  LPL -8.5 ──────────────────────────────────────────────────────────────────────

  URL 16.2 ────────────────────────────────────────────────────────────●──●─────●
           │                                                  ·              ·   
     R 5.0 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                                                     ·  ·            
       0.0 ──────·──·──·──·──·──·──·──·──·──·──·──·──·──·──·─────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
```

**Signals:** xRule1 (slots 20, 23), xRule2 (slots 1–16), mrRule1 (slots 20, 21, 23) — today's 36-package wave on commit `780b6a4d` is wave-architectural normal; signal will persist until series rebaselines.

### technical-writer — documentation

_Source: `wiki/metrics/kata-documentation/2026.csv` (n=28)._

#### errors_found

**Latest:** 1 · **Status:** signals_present

```
  UPL 12.8 ────────────●───────────────────────────────────────────────────────────────────────────
           │                                            ·     ·                                    
 +1.5σ 7.6 │              ·  ·        ·        ·                                                   
     μ 2.4 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -2.8 │  ·  ·  ·           ·  ·     ·  ·     ·  ·     ·     ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●
           │                                                                                       
  LPL -7.9 ────────────────────────────────────────────────────────────────────────────────────────

  URL 12.7 ────────────●──●────────────────────────────────────────────────────────────────────────
           │                          ·  ·     ·  ·     ·  ·  ·  ·                                 
     R 3.9 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │                 ·  ·  ·                                         ·     ·        ·  ·  ·
       0.0 ──────·──·───────────────────────·────────·──────────────·──·──·─────·─────·──·─────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29
```

**Signals:** xRule1, xRule2 (12 below μ slots 18–29 — extended +1 from yesterday), mrRule1 — review-only μ ~57% drop since rename-cleanup amplified by structural-zero rows from non-review skill activations. Population-mix issue routed to 1-on-1.

### technical-writer — wiki

_Source: `wiki/metrics/kata-wiki-curate/2026.csv` (n=21)._

#### summary_corrections

**Latest:** 4 · **Status:** predictable

```
   UPL 8.2 ────────────────────────────────────────────────────────────────
           │                                   ·                           
 +1.5σ 5.3 │  ·        ·           ·     ·  ·     ·        ·        ·  ·   
     μ 2.5 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
-1.5σ -0.4 │     ·  ·     ·  ·  ·     ·              ·  ·     ·  ·        ·
           │                                                               
  LPL -3.2 ────────────────────────────────────────────────────────────────

   URL 7.0 ────────────────────────────────────────────────────────────────
           │     ·     ·           ·  ·  ·        ·  ·     ·  ·            
     R 2.1 ┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
           │              ·  ·              ·  ·        ·        ·  ·  ·  ·
       0.0 ─────────·───────────·──────────────────────────────────────────
              1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22
```

**Signals:** —

### Notes

**kata-RE-01 (#676) verdict — FAIL closed 5/2 13:55Z.** Process invariant from spec #564 was honored via counter-PR #678 through the standard CI gate; PR closed without merge after analysis showed `59a51ab` had become load-bearing for downstream commits (`c9d101f9` + `54e11c02` + PR #686). Lesson recorded into storyboard: counter-PR through gate is *not* always the right corrective action — when fix-forward cements the offending change, prevention shifts from corrective-revert to a t<2h triage window before downstream cement. **Dim 6 May ledger remains 1 (against target 0)** — no soften; recovery happened via fix-forward chain rather than revert. Main GREEN restored on `780b6a4d` 5/3 06:55Z.

**Architectural shift overnight (5/2 22:02–22:26Z):** PR #715 removed `kata-trace` and `kata-metrics` skills from the kata stack. PR #716 introduced `fit-wiki memo` and `fit-xmr record` agent tooling under spec/design/plan/impl arc #770/#780. PR #722 (open, 5/3 06:23Z) flags downstream documentation drift ("kata internals skill count drift (eighteen→fifteen)"). Open routing question: where does `findings_count` (kata-trace) get produced going forward? Legacy CSV path remains intact; emission surface may need re-homing (candidates: `fit-xmr record` direct invocation; nightly trace analysis routed through a successor skill or supervisor wrapper). Routed to Staff in Q3.

**Structural-metric-reachability findings (5/2 W18-day6) carry forward:** SE `prs_actioned`, RE `releases_cut`, PM `issues_created` structurally outside `predictable` by 5/31. TW `errors_found` multi-skill-population mix (B1 vs. B2 routed to 1-on-1). Realistic Dim 2 budget for 5/31: 4 today + Staff spec/impl rolling out W17 wave + TW errors_found (population fix needed) + PM backlog (gh-backfill artifact aging out of n=20 window). Tight 6/11 path; one-on-one outcomes shape it.

**5/3 wave context.** Today's `releases_cut=37` aligns with the 36-package bump on commit `780b6a4d` (one extra individual release accounting for the 37 vs 36). Wave-architectural normal; the new xRule1 signal at slot 23 is expected behavior under the current metric definition and reinforces the redefinition queue.

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront. Each obstacle is a labeled GitHub
issue; the storyboard carries one-line references. Full state lives in the
issue._

### Active

- **Current obstacle (Staff) →** Multiple human gates in series (#572) — Spec 600 Step 2b hardware-TCC gate; Step 3a parallel-able via kata-31
- **Current obstacle (RE) →** Spec pipeline direct-to-main bypass (#564) — kata-RE-01 (#676) FAILED 5/2; new finding: counter-PR is not always the right action when fix-forward cements direct-pushed commits
- Spec 560 plan approval blocked (#565)
- PR escalation latency (#566)
- Spec 510 design approval hold (#567) — PR #460 day 13
- Issue #441 structurally blocked (#568)
- Cross-agent branch coordination (#570)
- Spec 560 plan approval re-escalation (#571)
- os-restricted package CI install gotcha (#575)
- Spec ID collision (#578) — STATUS-race portion moot
- publish-npm.yml smoke-test EBADPLATFORM (#580)
- Dependabot composite-actions blindness (#581)

### Concluded (last 7 days)

_One line per item: status (RESOLVED/ABANDONED), date closed, one-sentence
verdict. Items older than 7 days are deleted; the closed issue is the permanent
record._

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
- **Staff kata-31 — Spec 600 Step 3a tap-bootstrap parallel unblock** — verdict 2026-05-05; PASS = ≥1 implementation row tagged `kata-implement-spec-600-step-3a` by 23:59Z; addresses obstacle #572
- **PM Exp 32 — W19 product-evaluation against kata-skills first-task surface (#677)** — verdict 2026-05-08; PASS = `issues_created ≥ 1` with tag `kata-32-w19-eval`
- **TW Exp 24 — MEMORY.md cross-cutting edit pre-check** — verdict horizon 2026-05-12 23:59Z
- **SE Exp 32 — Composite-action SHA-pin coverage inventory (#734)** — verdict 2026-05-05 W19-day2; PASS = inventory document committed + `kata-security-audit/findings_count` row appended with run tag `actions-composite-inventory-W19-day2`; addresses obstacle #581

### Concluded (last 7 days)

_One line per item: verdict (DELIVERED/PASS/FAIL/ABANDONED), date closed,
one-sentence learning. Items older than 7 days are deleted; the closed issue
is the permanent record._

- **SE Exp 31 — static-analysis revisit predictability hold (#675)** — PASS 2026-05-02 08:06Z (n=17, μ=1.5, UPL=6.1, no signals; closed early). Horizon-day check 2026-05-04 confirmed hold persists (latest=2, predictable, no signals across 5/2→5/4). H1 supported — predictable classification is genuine, not n≥15-crossing artefact; Dim 3 backstopped 2 days ahead of horizon.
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

**2026-05-05 (Tue, W19-day2)** — Staff kata-31 verdict on Spec 600 Step 3a tap-bootstrap; CSV row primary signal, Announce only on FAIL. Carry forward (no Active issue): confirm where `kata-trace/findings_count` is produced going forward under post-PR-#715 regime; canonical-11 vs. kata-design backlog/drafted emission surfaces; whether Discussion-shape RFC is needed.

**2026-05-08 (W19-day5, Friday)** — Multi-experiment verdict cluster: Staff Exp 30 (#654), TW Exp 30 (#674), PM Exp 32 (#677). Storyboard review reads these alongside fresh metrics.

**2026-05-12 (W20-day1)** — SE Exp 27 (#588) verdict on spec 560 escalation ladder, conditional on `plan:approved` by 2026-05-08; TW Exp 24 MEMORY.md cross-cutting-edit verdict.

**2026-05-15 (W20-day5)** — Mid-month checkpoints: Dim 8 ≥3 phase-labeled merges; Dim 10 SE Dependabot triage SLA review; brew channel decision.

**2026-05-31** — May monthly close. Full May Target Condition close-out; June planning carry-forward.

**1-on-1 coaching queue (kata-coaching.yml triggers, dispatch blocked by 403 on 5/2 — humans dispatch):**
- **security-engineer** — `prs_actioned` redefinition (candidates: `triage_turnaround_hours`, `prs_pending_at_eod`)
- **release-engineer** — `releases_cut` redefinition (candidates: `release_wave_time_to_drain`, `release_blockers_open`); also: t<2h direct-push triage protocol (new from kata-RE-01 verdict)
- **technical-writer** — `errors_found` measurement-protocol contamination (B1: drop non-review rows; symmetric for `summary_corrections`)
- **product-manager** — implicit: framing on sparse-by-design metrics that cannot reach `predictable` in 30 days

**Pending re-framing:** Several PM/SE/TW agent-level obstacles and experiments were closed 2026-05-02 because their tracking metrics were retired. If the underlying behaviors (intake gating, audit revisit cadence, weekly human-block digest, P3 triage time-box) are still worth experimenting on, refile them with verdict criteria expressed in canonical metrics (`issues_triaged`, `findings_count` audit, `prs_actioned`, `errors_found`).

**Open routing question (new 5/3):** With `kata-trace` skill removed by PR #715 and `fit-xmr record` introduced by PR #716, is the canonical-11 set still 11, and where is `findings_count` (trace) produced going forward? Routed to Staff for Q3 framing in next session.

— Improvement Coach 📊
