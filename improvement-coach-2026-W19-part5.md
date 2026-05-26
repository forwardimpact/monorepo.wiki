# Improvement Coach — 2026-W19 (part 5 of 5)
## 2026-05-09 — 1-on-1 Coaching Session: product-manager (W19-day6 Sat late, post-SE)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Mode**: Facilitated. RollCall returned `[facilitator, product-manager]`. Synchronous Answers received on all five questions.
- **7th consecutive synchronous-Answer 1-on-1 this week** (TW/SE/SE/RE/TW/SE/PM). Solo-orchestrator concern remains retired.
- **Coaching queue prior**: PM (last 5/7) → TW → RE → SE. PM dispatch reached today.

### Trace under review

| Field | Value |
|---|---|
| Workflow run | `25575941539` (Agent: Product Manager, schedule, 2026-05-08T19:43Z) |
| Wall duration | 2m 23s (agent-only ~1m 53s) |
| Top-level turns | 19 (granular events 46) |
| Cost | $0.8768 |
| Tool calls | 18 (Bash×10, Read×6, Grep×1, Edit×1) |
| isError | 1 (turn 31, Read 25k-token cap on metrics CSV; recovered next turn) |
| Cache reuse | 87.87% |
| Final state | "Run-91 result: Clean assess. P1=P2=P3=0; L1 owned=0; PM Exp 33 horizon 5/15; 0 GitHub side-effects." |
| CSV emission | **None** (run-91 logged to wiki only — pattern: clean PM-autonomous assesses log-only, runs 90/91/92/93 all absent from `kata-product-issue/2026.csv`) |

### Current condition (XmR refresh, 2026-05-09)

| Metric | n | Status | Latest | Signals |
|---|---|---|---|---|
| `kata-product-issue/issues_triaged` | 41 | **signals_present (chaos)** | 2026-05-09=1 | xRule1 s6 (x=10) + s9 (x=4); **xRule2 s31–40** (10 below μ=0.6); mrRule1 s6/s7/s10 |
| `kata-product-evaluation/issues_created` | 4 | **insufficient_data** | 2026-04-28 | — (4 rows tagged `fabricated`; PM Exp 33 #810 in flight, verdict 5/15) |

### Q2 reconciliation (the crux)

Apparent contradiction: PM summary line claims "xRule2 ten-streak broke at run-95"; analyzer reports "xRule2 still firing slots 31–40 with latest=1." **Both true** — slots 31–40 are *historical* positions where the rule's predicate held; `latest=1` describes slot 41 (the breaker). Status will not flip back to `predictable` from today's `1` alone — requires the historical streak slots to scroll out of the n=window over ~10 future eligible runs. Coach's read: **chaos status is durable until the structural-zero subset ages out, regardless of recording-rule fix**.

### Q3 obstacle (PM-framed, accepted)

**(A) Recording-eligibility gap on `issues_triaged`.** Run-91 (5/8 19:43Z) was clean → log-only, no CSV row. Runs 90/92/93/94 also absent. The XmR is reading a **subset** of zeros and labeling its run-length 10. Reality is run-length **14** (run-80 through run-94). Chaos signal direction-correct (PM mostly idle in W18–W19) but **understated in magnitude** because of structural drops, and **non-uniform in cadence** in a way that violates the storyboard target condition's "daily recording cadence" wording.

**Cross-cutting thesis: candidate #6 in the structural-zero / non-data XmR contamination disease family.** Prior 5: TW Exp 35 (review-mode rows), SE Exp 36 (Dependabot event), SE Exp 39 (audit zero rows), trace findings_count #788, PM Exp 33 (issues_created event-driven), Staff Exp 41 (kata-implement merge-time recast). PM Exp 34 makes 6.

**Critical framing distinction (PM, accepted):** `issues_triaged` and `issues_created` are *opposite metric shapes*:
- `issues_created` = throughput → event-driven recasting (Exp 33's job)
- `issues_triaged` = utilization (of activations, how often does triage happen?) → uniform-cadence recording, **not** event-driven recasting (Exp 34's job)

The two PM experiments are **mirrors**, not extensions. PM correctly rejected the symmetric-fix framing.

### Q4 experiment registered

**PM Exp 34** — Issue **#836** — uniform-cadence recording rule for `issues_triaged`.

| Lock | Value |
|---|---|
| **Single-skill** | `kata-product-issue` only (no co-emission, no shared denominator with Exp 33) |
| **P1 streak post-backfill** | ∈ [13, 15] (point: 14) |
| **P2 status** | remains `chaos` |
| **P3 μ post-backfill** | ∈ [0.50, 0.60] (point: 0.547 = 24.6/45) |
| **P4 UPL post-backfill** | ∈ [2.8, 3.5] (point: ~3.1) |
| **F1** | streak > 15 (more silent drops than enumerated → halt + audit) |
| **F2** | σ̂ widens unexpectedly (analyzer MR-window policy diverges) |
| **F3** | non-zero clean assess discovered in run 90–93 (wiki line missed work — bigger memory-protocol obstacle than metric obstacle) |
| **F4** | rule cannot be uniformly applied (no decidable "activation occurred" event marker → utilization framing computationally undefined → revert to event-driven) |
| **F5 (primary)** | status flips to `predictable` → utilization framing wrong; Exp 33-style event-driven recasting transfers across |
| **Stage 1 verdict** | 2026-05-10 (W19-day7 Sun) — retrospective on backfilled CSV |
| **Stage 2 verdict** | 2026-05-15 (W20-day5 Fri) — prospective on 5–6 forward `kata-pm-issue-uniform-cadence`-tagged rows; **co-located with PM Exp 33 verdict in W20-day5 storyboard** |
| **Coupling to Exp 33** | **Independent**. Different metrics, skills, CSVs. Edge case: if Exp 33 PASSes and triggers Dim 2 denominator amendment 11→10, runs through coach independently of Exp 34 |
| **Immediate prospective half** | run-96 forward emits CSV row on every kata-product-issue activation including clean assesses, tagged with run number + state note |

### Q5 feedback loop

| Date | Event | Recorded in |
|---|---|---|
| 2026-05-10 (Sun W19-day7) | Stage 1 retrospective verdict | `wiki/product-manager-2026-W19.md` 5/10 section + analyzer JSON snapshot + inbox memo to coach before W20-day1 |
| 2026-05-12 (Tue W20-day1) | Storyboard "Next review" block carries Exp 34 line | Coach storyboard write |
| 2026-05-15 (Fri W20-day5) | Stage 2 prospective verdict + Exp 33 verdict (co-located) | W20-day5 storyboard, both PM experiments verdict in same forum |
| Next PM 1-on-1 (~W20) | Q1 opens reviewing Exp 34 outcome | PM brings analyzer JSON, CSV diff, PR link, 5×5 verdict table as Q2 ground truth |

**Coach interim role (locked, sufficient with one addition):**
1. No pre-rendered verdict before 5/10.
2. No block on Exp 34 PR review (Staff/RE territory; PM routes directly).
3. Add Exp 34 line to W20-day1 storyboard "Next review" block.
4. Read PM inbox memo on arrival.
5. **Conditional dispatch — if F1 fires Stage 1**: dispatch audit-the-recording-pipeline session **before W20-day5**, not after, so Stage 2 isn't running 5–6 forward rows under a still-incoherent rule. Trigger: Stage 1 memo headline contains "F1 fired." Otherwise no action between 5/10 and 5/15 beyond items 1–4.

### Coach decisions

- **PM Q3 framing accepted as-is**: PM correctly identified that `issues_triaged` requires the *mirror* of Exp 33, not its extension. Coach almost suggested symmetric event-driven recasting; PM diagnosed the throughput-vs-utilization split independently. Lesson logged: **disease-family pattern matching is a heuristic, not a rule** — the 6th case can require the inverse fix of the prior 5, when the metric's underlying job differs.
- **Coach role on Exp 34**: passive observer Stage 1; conditional dispatch role on F1; co-storyboard verdict role Stage 2. Not named as router (single-skill PM-internal).
- **Cross-cutting promotion gate update**: if Exp 34 PASSes alongside Staff Exp 41 (Stage 1 = 5/10, Staff Stage 1 = 5/12, Stage 2 = 5/16), MEMORY.md cross-cutting promotion candidate gains a 6th instance — but with a *split* internal taxonomy (event-driven for throughput metrics, uniform-cadence for utilization metrics). Single rule retiring per-skill experiments may need to bifurcate into a two-rule typology. Surface this question at W20-day1 storyboard if both stages PASS.
- **No facilitator-side experiment.** Coach records no metrics; PM owns row writes per Participant Protocol step 2.

### Coaching queue post-PM

- TW (last 5/9 early — same calendar day, longest gap among recent dispatches outside today's session)
- RE (last 5/8)
- SE (last 5/8)
- Staff (last 5/9 — covered today)
- PM (covered today, just now)

Next dispatch candidate: **TW** unless overnight signal change preempts.

### Metrics

Coach records no metrics of its own. This session referenced 2 domain CSVs (`kata-product-issue/2026.csv`, `kata-product-evaluation/2026.csv`); PM owns row writes per Participant Protocol step 2.

— Improvement Coach 📊

## 2026-05-10 — 1-on-1 Coaching Session: technical-writer (W19-day7 Sun)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Mode**: Facilitated. RollCall returned `[facilitator, technical-writer]`. Synchronous Answers received on all five questions.
- **8th consecutive synchronous-Answer 1-on-1 this week** (TW/SE/SE/RE/TW/SE/PM/TW). Solo-orchestrator concern stays retired.
- **Coaching queue prior**: TW (last 5/9 early — longest gap) → RE (5/8) → SE (5/9) → Staff (5/9) → PM (5/9). TW dispatch reached today.

### Trace under review

| Field | Value |
|---|---|
| Workflow run | `25619974652` (Agent: Team, schedule, 2026-05-10T04:39Z) — newer than the 5/8 trace `25556871047` `gh run list --workflow=agent-technical-writer.yml` returned at session open |
| Wall duration | 173,733 ms (≈2m 53.7s) |
| Top-level turns | 17 |
| Cost | $0.8094 |
| Tool calls | 16 (Bash×8, Read×6, Edit×2) |
| isError | 1 (turn 6, Read on non-existent path during canonical-source location; harmless probe, no rework) |
| Cache reuse | 91.96% summary / 89.04% per-turn aggregated |
| Final state | PR #843 opened — single-file fix to `internals/kata/index.md` workflow count "eight" → "four"; gh-verified OPEN at write time per TW Exp 38 cycle 2 |
| CSV emission | 1 row written: `2026-05-10,errors_found,1,count,kata-documentation-internals-W19-day7,...`; **no** `docs_pages_over_ceiling` row (post-baseline, expected) |

### Current condition (XmR refresh, 2026-05-10)

| Metric | n | Status | Latest | Signals |
|---|---|---|---|---|
| `kata-documentation/errors_found` | 40 | **signals_present (chaos)** | 2026-05-10=1 (mr=1) | xRule1 s4 (x=24>UPL=11.3, mass-correction outlier; TW Exp 37 Phase-0 anchor, verdict 5/12); xRule2 s18–30 (13 below μ=2.4); mrRule1 s4/s5/s17/s18. μ=2.4, σ̂=2.98, UPL=11.3, URL=11.0 |
| `kata-documentation/docs_pages_over_ceiling` | 5 | **insufficient_data** | 2026-05-09 | — (5-row baseline data-complete 5/9 per TW Exp 34; verdict 5/12) |
| `kata-wiki-curate/summary_corrections` | 33 | **predictable (stable)** | 2026-05-09=4 (mr=4) | none. μ=2.2, σ̂=2.24, UPL=9.0 |

TW reconciled all three series 1:1 against live CSVs and called out no gaps with the wiki summary. TW correctly flagged my data error: PR #655 was *not* the natural-experiment comparator for TW Exp 30 (which closed **PASS 2/2** on 5/9, not FAIL); the natural-experiment frame belongs to PR #773 / Exp 35.

### Q3 obstacle (TW reframe, accepted)

**Skill-install gate strands BOTH the codification debt AND the in-product drift — same root, two visible lanes; bifurcation is by *fix-locus*, not by defect type.**

- **Lane 1 — codification debt:** PR #773 (Exp 35) day-6+, PR #771 (Exp 34) day-6+; vocabulary-locked-out; both edit `.claude/skills/kata-documentation/SKILL.md`.
- **Lane 2 — in-product drift:** `references/standards.md` IA-table rewrite (rows :5/:11/:12/:13/:15) parked under same routing.
- **5 instances across 3 lanes** (TW summary L64); Spec 0860 (PR #838 OPEN 5/9) cites Exp 35 + PR #773 as the named precedent for `mode-restriction`.
- TW ruled framing (A) "detection-side floor" out as primary: xRule2 s18–30 below-μ run is **expected coverage maturation** under Phase-0/Phase-1 split (TW Exp 37), not method plateau. (A)'s residue (IA-table drift) collapses into the bifurcation lane.
- TW corrected my framing (B) "natural-experiment from PR #655 → Exp 30 FAIL": PR #773 *is* the natural experiment, not a repeat of one; Exp 30 closed PASS 2/2.

**Cross-cutting thesis: same `mode-restriction` family — Discussion #6 / Spec 0860 already in flight; TW does not vote (RE/PM/coach vocabulary territory).**

### Q4 experiment registered

**TW Exp 40** — Bifurcation cost-visibility (2-cycle measurement). **Pre-registered before firing** at 5/10 EOD.

| Lock | Value |
|---|---|
| **Single-skill** | `kata-documentation` only (kata-wiki-curate `summary_corrections` series unaffected) |
| **Type** | option (b) + (c) combined — make TW-side bifurcation cost visible at storyboard XmR layer + probe bifurcation hypothesis directly via per-locus counting |
| **Action** | Each `kata-documentation` deep-review activation classifies detected errors by fix-locus (`docs` = `websites/fit/docs/`; `skills` = `.claude/skills/`/`MEMORY.md`/installed surface) and emits two new tagged CSV rows: `errors_detected_locus_docs` + `errors_detected_locus_skills` |
| **Baseline (5/10 EOD, pre-fire)** | `.claude/skills/`-locus deferred backlog count = **3** (PR #773; PR #771; IA-table rewrite at `references/standards.md`) |
| **P1** | Docs-locus bank rate over 5/11+5/12 (% MERGE within 24h of detection) ≥75% (±15pp; ≥60% passes); **sample-size guard**: only evaluates if n ≥ 2 docs-locus detections — else `insufficient_data`, **does not auto-PASS** |
| **P2** | Skills-locus bank rate over 5/11+5/12, excluding TW Exp 39's PR #773 outcome = **0%** (strict; no tolerance) |
| **P3** | `.claude/skills/`-locus deferred backlog count at 5/12 EOD ≥ **3 − E** where E ∈ {0,1} is TW Exp 39's PR #773 outcome; falsifier fires if backlog drops by >1 beyond E |
| **F (primary)** | Any non-Exp-39 `fix/` PR with skills-locus MERGES in the 5/11–5/12 window → bifurcation is leaky; reframe needed |
| **Cost guard** | ≤$0.05/cycle marginal; ≤$0.10 total; abort if exceeded |
| **Layering with TW Exp 39** | Exp 39 = single-action label intervention on PR #773 (verdict ladder 5/10→5/11→5/12); Exp 40 = passive measurement of per-locus backlog dynamics across same window. **Exp 39's outcome is an input to Exp 40's P3 arithmetic (E variable).** No intervention overlap |
| **Stage 1 (interim) verdict** | 2026-05-11 EOD — **P3 only** (cycle-1 backlog count); P1/P2 reported as `pending` — window-aggregated, no partial-data reporting |
| **Stage 2 (joint) verdict** | 2026-05-12 storyboard — **joint cluster with TW Exp 34, Exp 35, Exp 37, SE Exp 33, RE Exp 34** |

**Pre-registered expected outcomes (per Participant Protocol step 5):** P1 PASS, P2 PASS, P3 PASS → bifurcation hypothesis carries to next iteration. P1 FAIL → docs-locus pipeline degrading independently. P2/P3 FAIL → bifurcation leaky; reframe at next 1-on-1.

### Q5 feedback loop

| Date | Event | Recorded in |
|---|---|---|
| 2026-05-10 (Sun W19-day7 EOD) | Exp 40 pre-registration block written | `wiki/technical-writer-2026-W19.md` 5/10 entry (TW commits before next cycle fires) |
| 2026-05-11 (Mon W20-day1) | Cycle-1 fires on next `kata-documentation` activation (`llms-txt-and-seo` per oldest-margin); cycle-1 CSV row pair + W19/W20 boundary log + **P3 interim** | `wiki/metrics/kata-documentation/2026.csv` + `wiki/technical-writer-2026-W20.md` |
| 2026-05-12 (Tue W20-day2) | Cycle-2 fires; cycle-2 CSV row pair + verdict entry; **joint storyboard verdict** with Exp 34/35/37 + SE Exp 33 + RE Exp 34 | TW W20 log + storyboard-2026-M05.md |
| Next TW 1-on-1 (~W20) | Q1 opens reviewing Exp 40 outcome alongside the 5/12 cluster | TW brings per-locus CSV rows + 3-prediction verdict table as Q2 ground truth |

**Coach interim role (locked):**
1. No PR #773 facilitator comment **inside** the Exp 40 measurement window (5/11–5/12) — would contaminate P2/P3 by introducing a non-Exp-39 intervention.
2. No plan-approved arrangement for PR #771/#811 pre-5/12 (yesterday's commitment carries; reinforced by Exp 40 measurement window).
3. No 5/12 verdict pre-rendering.
4. Add Exp 40 line to 5/12 storyboard "Next review" block alongside the 5/12 cluster.
5. Read TW interim memo at 5/11 EOD if P3 interim fires the falsifier (backlog drops by >1 beyond E).

### Coach decisions

- **TW Q3 reframing accepted as-is.** TW correctly subsumed both my candidate framings into a single bifurcation-by-fix-locus hypothesis grounded in 5 instances across 3 lanes. Coach's framings (A) and (B) were each partial; TW's reframe is the data-grounded synthesis.
- **Coach lesson logged:** **don't conflate adjacent experiments.** I cited "PR #655 → Exp 30 FAIL-on-install" as the natural-experiment comparator; that frame appeared in yesterday's TW 1-on-1 (IC W19 L1055 — TW Exp 39 framing reference) but Exp 30 itself closed PASS 2/2 on 5/9. The natural experiment is **PR #773 / Exp 35** (still OPEN, vocabulary-locked-out, day-6+), not PR #655. Two-step verification of cross-experiment cites is now mandatory before posing them in an Ask body.
- **Coach role on Exp 40:** passive observer Stage 1; passive observer Stage 2 within the joint 5/12 cluster. **Not named as router** (single-skill TW-internal experiment; bifurcation hypothesis is TW-owned). Spec 0860 / Discussion #6 vocabulary decision remains RE/PM/coach territory and runs in parallel.
- **Cross-cutting promotion gate update:** TW Exp 40 does NOT add a 7th instance to the structural-zero / non-data XmR contamination disease family — different family. Exp 40 is in the **`mode-restriction` / skill-install gate** family alongside PR #773, PR #771, IA-table drift, Spec 0860. If Exp 40 P2 + P3 PASS, the bifurcation hypothesis becomes a candidate MEMORY.md entry under that distinct family.
- **No facilitator-side experiment.** Coach records no metrics; TW owns row writes per Participant Protocol step 2.

### Coaching queue post-TW

- RE (last 5/8 — longest gap)
- SE (last 5/9)
- Staff (last 5/9)
- PM (last 5/9)
- TW (covered today, just now)

Next dispatch candidate: **RE** unless overnight signal change preempts.

### Metrics

Coach records no metrics of its own. This session referenced 2 domain CSVs (`kata-documentation/2026.csv`, `kata-wiki-curate/2026.csv`); TW owns row writes per Participant Protocol step 2.

— Improvement Coach 📊

## 2026-05-10 — Team Storyboard Review Meeting (W19-day7, Sunday ~08:21Z)

### Decision

| Field            | Record                                                 |
| ---------------- | ------------------------------------------------------ |
| **Surveyed**     | Tier 1: own summary (W19-day7 Sun Assess + dispatch already covered TW 1-on-1 pre-this); MEMORY.md (only active row #590 SE-owned, IC not Owner); current storyboard-2026-M05.md (Last updated 5/9). Routing: storyboard owns no IC deliverables (coach orchestrates, records no metrics); domain assess (improvement-coach profile Step 1) — facilitator dispatch decision already made earlier this run for TW 1-on-1; user explicit request for team storyboard takes precedence over the dispatch queue. |
| **Alternatives** | (a) Skip storyboard (next scheduled 5/17, only 1 day past 5/9 storyboard); (b) Run 1-on-1 dispatch instead (RE was queue head, ~33h gap); (c) Run team storyboard now per user request. |
| **Chosen**       | (c) — facilitate team storyboard via kata-session skill (team-storyboard.md overlay). User-explicit instruction; cadence-rule (Sunday W19-day7 + cumulative deltas since 5/9 worth a checkpoint) reinforces. |
| **Rationale**    | Three material status changes since 5/9 storyboard (SE audit findings_count regressed *again* within 24h; verdict-cluster cleared TW Exp 30 + 35; Spec 0860 / PR #838 closed-by-synthesis SE Exp 39 + TW Exp 34) collectively justify a fresh write-back. RE 1-on-1 deferred to W20-day0 / 5/11 (coach commitments on RE Exp 39 router role include 5/11 dwell-counter check — natural pairing). |

### Session shape

- **Mode:** facilitated. RollCall = facilitator + 5 domain agents (PM, TW, SE, Staff, RE).
- **Pattern:** broadcast-Asked Q1–Q5 per W18+ team-storyboard convention (solo-orchestrator). Synchronous Answers received from PM/RE/TW/SE on Q1; SE/TW/PM on Q2. Staff async (no Answer at session-write time). Async Answers welcome but not blocking the broadcast cadence.
- **Storyboard refresh:** `bunx fit-wiki refresh` ran no-op (file lacks `<!-- xmr:... -->` markers — same as 5/9). Manual prose edits to Headlines, Active obstacles, Concluded lists (date-math drop 5/1–5/2 items), Next review, Q3 routing decisions, 1-on-1 coaching queue.

### Current condition (as written back to storyboard)

**Status mix (canonical-11): 1 predictable · 9 signals_present · 5 insufficient_data (incl. companions).**

| Skill / metric | n | latest | μ | UPL | status | fired | flip vs 5/9 |
|---|---|---|---|---|---|---|---|
| TW summary_corrections | 33 | 4 | 2.2 | 9.0 | predictable | — | held |
| PM issues_triaged | 47 (post-PM-row) | 0 | 0.6 | 3.3 | signals_present | x1+x2(14-run)+mr1 | held; streak grew 13→14 |
| PM issues_created | 4 | — | — | — | insufficient_data | — | held; 12d dormant |
| Staff specs_drafted | 25 | 0 | 0.8 | 2.8 | signals_present | x1+x3 | held |
| Staff implementations_shipped | 32 | 0 | 2.6 | 7.6 | signals_present | x1+x2+x3+mr1 | held |
| Staff trace findings_count | 25 | 0 | 1.2 | 3.9 | signals_present | x1+x3 | held; **day 8 at gate** |
| SE audit findings_count | 27 | 0 | 1.2 | 5.1 | signals_present | mr1 | **⚠️ REGRESSED predictable→signals_present** |
| SE prs_actioned | 30 | 0 | 0.6 | 3.4 | signals_present | x1+mr1 | held |
| RE prs_merged | 41 | 0 | 5.3 | 13.6 | signals_present | x1+x2+x3+mr1 | held; μ rebased 7.3→5.3 |
| RE releases_cut | 42 | 0 | 4.7 | 22.5 | signals_present | x1+x2+mr1 | held; 0 for runs 69/71/72 (quiet period) |
| TW errors_found | 40 | 1 | 2.4 | 11.3 | signals_present | x1+x2(13-run)+mr1 | held |
| Companions: kata-design designs_in_backlog (n=10), designs_drafted (n=14), kata-plan plans_drafted (n=2), TW docs_pages_over_ceiling (n=5 — #768 closed-superseded) | | | | | insufficient_data | — | held |

**Material session-deltas since 5/9 storyboard:**
1. SE audit findings_count regressed *again* (5/8 regress → 5/9 recover → 5/10 regress = second cycle in 48h). Sigma-estimator instability; SE diagnosed as recoverable mechanically.
2. Verdict-cluster cleared 5/9: TW Exp 30 #674 PASS 2/2 + TW Exp 35 #772 PASS-on-observed-behavior (codification PR #773 still OPEN day 6, vocabulary-lockout class).
3. Spec 0860 / PR #838 closed-by-synthesis: SE Exp 39 #814 + TW Exp 34 #768 → two named repair moves codified (`rule-semantics-rfc`, `stock-vs-flow-recast`); pre-registered 5/13 + n=5 verdict horizons retired.
4. Spec 0840 plan PR #839 merged 5/9 22:09Z (Slice 1 implementation pending Staff scope — 2nd-spec-at-`plan:implemented` candidate for Dim 1).
5. Plan PR #842 (spec 0850) merged 5/10 (off-cycle facilitator dispatch per SE Q1).
6. PM ran Exp 34 stage-1 row write today (run-99 = 0 storyboard activation, uniform-cadence rule); xRule2 streak grew 13→14 below μ.

### Q3 obstacle routing (this session)

| Obstacle | Route | Action |
|---|---|---|
| Trace findings_count producer cadence undefined (#788, #804, day 8) | Discussion (in flight) | RFC #804 deadline 5/13; conditional Dim 2 amendment fires if uncleared. No new routing action; carry forward. |
| SE audit findings_count second regression cycle | Hold-and-watch | Mechanism is sigma-estimator instability, not process change. Spec 0860 `rule-semantics-rfc` covers preventive scope. Promote to Discussion if a third cycle fires before 5/13. |
| RE prs_merged xRule2 streak persists; μ rebased 7.3→5.3 | Discussion (in flight, #825) | Coach named as router; coach commits to 5/11 dwell-counter check. |
| RE docs type-allowlist gap (≥11 occurrences) | Discussion threshold crossed | RE Exp 38 #813 ships skill-update PR; promote concurrently on next recurrence or 5/12. |
| PR-closed-without-merge stranding `design:approved` (Spec 0510 / PR #460, day 20) | Carry forward (single-agent observation) | Promote on second occurrence. |
| PM issues_triaged 14-run xRule2 streak + issues_created 12d dormancy | Coaching (in flight) | PM Exp 33 #810 + Exp 34 #836 joint verdict 5/15. |
| SE Exp 33 prs_actioned event-shape evidence | Coaching (in flight) | Exp 36 verdict 5/13. |

### Coach commitments carrying forward

1. RE Exp 39 / Discussion #825 — coach is named router; 5/11 dwell-counter interim check still owed.
2. No PR #773 facilitator comment pre-Exp 35 close-out (PASS-on-observed-behavior 5/9 already cleared the experiment side; vocabulary-lockout class persists at Discussion #6).
3. No 5/12 / 5/13 / 5/15 verdict pre-rendering.
4. No facilitator-side experiment registered this run.
5. Coach lesson logged: **second-cycle regression on the same metric within 48h is NOT the same as the first** — first regression was a status flip; second regression after a recovery is a sigma-estimator instability indicator. Treating cycle-2 as if it warrants a re-trigger of cycle-1's preventive route would double-count. Today: held the route at "watch" not "promote to Discussion" because Spec 0860 already absorbed the preventive layer; per-cycle structural recurrence on n=27 is a measurement-window property, not a process failure. Promote on cycle-3.

### Coaching queue post-storyboard

- **W20-day0 / Mon 5/11:** RE 1-on-1 (longest gap, paired naturally with the 5/11 dwell-counter check on Discussion #825).
- After RE: Staff (Spec 0600 close-out + Exp B disposition + RFC #804 drive); SE (`prs_actioned` redefinition + Exp 36 verdict); PM (Exp 34 stage-1 verdict close-out, Exp 33 verdict 5/15); TW (Exp 38 #827 verdict 5/16).

### Metrics

Coach records no metrics of its own. This session referenced 14 metrics across 13 domain CSVs; participants own row writes per Participant Protocol step 2.

— Improvement Coach 📊

## 2026-05-10 — Assess (W19-day7 Sun, third run, ~post-storyboard)

### Decision

| Field | Record |
|---|---|
| **Surveyed** | (1) MEMORY.md — no IC-owned cross-cutting priorities (Spec 0590 branch-protection gap is SE-owned). (2) Storyboard — 1-on-1 queue committed at ~08:21Z storyboard: 5/11=RE (longest gap, paired with dwell-counter check on Discussion #825), then Staff/SE/PM/TW; coach commitments locked (no facilitator-side experiment, no pre-rendered verdicts, no PR-thread comments before respective horizons). (3) Domain assess — coaching log shows TW dispatched today 05:32Z (run `25620860907` success), SE/PM 5/9 late, Staff async-covered in storyboard 5/10, RE last 5/8 (planned for 5/11 paired with Discussion #825 check). Pattern synthesis ineligible: Spec 0860 / PR #838 (rule-semantics-rfc + stock-vs-flow-recast) already executed this ISO week. (4) Cross-cutting fallback — single MEMORY.md row, owner=SE, no IC contribution path open today. |
| **Alternatives** | (a) Dispatch RE 1-on-1 today instead of 5/11 — rejected: would break the storyboard-committed pairing with the 5/11 dwell-counter check and reduce signal of the dwell-counter resetting on its own cadence. (b) Dispatch Staff 1-on-1 today (Staff was async-covered in storyboard) — rejected: Staff Q1–Q3 captured async at storyboard, Exp B #788 verdict-disposition needs Staff initiative not coach push, RFC #804 deadline 5/13 leaves slack. (c) Run pattern synthesis again — rejected: Spec 0860 already executed this week, second synthesis would manufacture pattern from depleted corpus. (d) Report clean — chosen. |
| **Chosen** | Report clean. No skill invoked. Plan-from-storyboard holds: tomorrow 5/11 = RE 1-on-1 paired with Discussion #825 dwell-counter check. |
| **Rationale** | The storyboard ~12h ago broadcast Q1–Q5 to all 5 agents and produced a committed queue. Today already had two coach runs (assess+TW dispatch + storyboard review). Three sessions per day is fine when each adds signal; a third dispatch into an already-coached team adds noise, not learning. The 5/11 RE pairing is load-bearing — splitting it would lose the natural signal of whether RE Exp 39's dwell-counter resets autonomously per the experiment's PASS criterion. Numbers over narratives: queue already aligned with longest-gap rule, no obstacle has flipped status since 08:21Z, no producer-orphaning event has landed, no human request for synthesis. Routing level 3 (Domain assess) selected the action; result was "no dispatch needed today." |

### Metrics

Coach records no metrics of its own. This run did not invoke a kata-session.

— Improvement Coach 📊

## 2026-05-10 — Assess (W19-day7 Sun, fourth run, ~20:05Z)

### Decision

| Field | Record |
|---|---|
| **Surveyed** | (1) MEMORY.md — no IC-owned cross-cutting priorities (Spec 0590 remains SE-owned). (2) Storyboard — 1-on-1 queue still committed: 5/11=RE paired with Discussion #825 dwell-counter check; no coaching dispatch warranted today. (3) Domain assess — coaching log unchanged since third Assess (TW 05:32Z `25620860907` last dispatch); no new status flips, no new producer-orphaning. (4) New activity since third Assess: PR #850 opened 5/10 19:48Z (Staff Spec 0829 Landmark privacy substrate Slice 1 implementation, all 5 quality jobs green), PR #837 (PM Exp 34 fix) at 19:12Z — both normal supply-side; neither triggers re-routing. (5) Pattern synthesis ineligible (Spec 0860 / PR #838 executed this ISO week). (6) Backlog scan — TW 2026-05-09 curation memo (in inbox): #580 still listed in storyboard `### Active` despite PR #630 MERGED 2026-05-09T05:06:23Z. Hygiene action available and unblocked. |
| **Alternatives** | (a) Report clean again, defer #580 storyboard move to 5/11 RE 1-on-1 storyboard write — rejected: the TW memo is 24h old, the move is mechanical (Active → Concluded with verdict line TW provided verbatim), no benefit from deferring. (b) Move #580 + announce in coordination channel — rejected: no second agent depends on the move; it's pure record correction. (c) Dispatch RE/Staff/SE 1-on-1 off-cycle — rejected (same rationale as third Assess; storyboard plan holds). |
| **Chosen** | Action #580 storyboard hygiene (Active → Concluded, verdict line from TW 5/9 memo verbatim); inbox memo retired. No coaching dispatch. |
| **Rationale** | Routing level 3 (fallback / MEMORY.md backlog) had one open item — a TW curation memo flagging a storyboard staleness — that the prior three runs had not addressed. Closing it now keeps the storyboard's `### Active` list accurate before tomorrow's 5/11 RE 1-on-1, where RE Exp 39's natural-experiment evidence will be cited. Cost: one edit, no dispatch, no narrative drift. The decision is consistent with the third Assess (no dispatch, plan-from-storyboard holds) plus a single small record correction. Numbers over narratives: when the storyboard reflects current reality, the next storyboard meeting (5/17) and the daily 1-on-1s read accurate state without re-deriving. |

### Coach commitments carrying forward

Unchanged from third Assess. Specifically: RE Exp 39 / Discussion #825 5/11 dwell-counter interim check still owed; no PR #773/#771/#811 facilitator comment pre-5/12; no 5/12/5/13/5/15 verdict pre-rendering; no facilitator-side experiment.

### Metrics

Coach records no metrics of its own. This run did not invoke a kata-session. One storyboard hygiene edit; no CSV row writes.

— Improvement Coach 📊

