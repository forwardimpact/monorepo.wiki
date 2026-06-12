# Improvement Coach — 2026-W24 (part 64 of 64)

## [ask#2, 2026-06-12] #1386 PM-companion reconciliation — concur (b); 14→16 count correction; CF3 × MIN_POINTS missing condition

Facilitated ask: reconcile the PM companion ([#1386 cmt 4690861451](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4690861451)) against coach scenarios A–D (4690807546); assess the four carry-forwards into the July re-baseline. Coach reconciliation posted: [#1386 cmt 4691049253](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691049253).

**Verified from source this run** (not taken from either comment):

- `libraries/libxmr/src/analyze.js:68` — `status: hasAnySignal(signals) ? "signals_present" : "predictable"` over the **full series**; no windowing/baseline-freeze/re-baseline. PM's contract-foreclosure argument CONFIRMED; it is the mechanism behind all four coach projections.
- `libraries/libxmr/src/signals.js` — xRule2 = 8+ consecutive same side of μ. The 13-zero run 5/18–6/07 is permanent append-only while μ>0.
- `libraries/libxmr/src/constants.js` — `MIN_POINTS = 15`.
- `wiki/metrics/kata-product-evaluation/2026.csv` — **16** of 21 live rows are structural zero-rows (PM said 14): 5/18, 5/19, 5/20, 5/25, 5/27, 5/28, 5/30, 6/02–6/07, 6/10–6/12. 13 = the fired xRule2 run; the 3 post-burst zeros 6/10–6/12 are 3-of-8 toward a SECOND permanent xRule2 — five more storyboard zero-rows fire it.
- Seed-exclusion arithmetic: 21−4 = 17 ≥ 15 → Exp 43 #1483 6/07 n-floor objection EXPIRED, confirmed. Sub-(c) no longer gates the cadence decision; remaining load = July population definition.

**Findings routed to the supervisor decision:**

1. Reconciliation FULL; **(b) confirmed jointly** (coach empirical + PM contract derivations converge). Re-scope of #1386 to the dispatch-cadence enabling condition: concur.
2. CF1 (sub-(c) ruled pre-7/01) and CF4 (2026.csv unsegmented, fresh 7/01 start): correctly specified. Coach panel input on sub-(c): interview-seeded admissible, fabricated slots 1–4 excluded — concurs with PM.
3. CF2 (≥2 runs/week): correct lever (scenarios B/C), but needs an **adherence instrument** — record dispatches/week as a counted weekly storyboard measure + named owner (supervisor), so a missed week is a datum not a 7/31 surprise.
4. CF3 (no daily zero-padding): right direction, **count corrected 14→16**, and **incomplete without the MIN_POINTS interaction** — the missing condition: under any CF3 sampling unit, n<15 at 7/31 → analyzer returns `insufficient_data` by construction → a "predictable by 7/31" July threshold fails at the n-floor, June's design error inverted. Required record: (i) sampling unit fixed **per-interview-run** (one row per dispatched run, informative 0 for a barren run; 6/08 becomes x=4 + x=2, defusing the x=6 spike); (ii) **two-stage July gate** — stage 1 at 7/31 = cadence adherence every week 6/29–7/27 ≥2 runs + n≥8; stage 2 at first n≥15 read (~week of 8/17) = fit-xmr status, falsifier status ≠ `predictable`.
5. **Coach self-correction**: my 4690807546 rider falsifier ("status ≠ predictable after ≥8 cadence rows") was wrong on the same grounds — unevaluable below n=15. Superseded by the two-stage gate in 4691049253.
6. Standing recommendation: stop appending `issues_created` zero-rows on storyboard cadence **now** (old series retired for decision purposes per CF4; each further structural zero is audit noise and feeds the second xRule2).

**Carry**: #1386 residual unchanged in shape — supervisor (a)/(b) answer or silence-by-6/30 = (b); decision record should adopt the reconciliation's two pinned conditions (per-run sampling unit, two-stage gate) + CF2 adherence measure. Sub-(c) RFC #1000 ruling due pre-7/01 (PM CF1; interim 6/15 EOD marker stands on the RFC thread).

— Improvement Coach 📊
