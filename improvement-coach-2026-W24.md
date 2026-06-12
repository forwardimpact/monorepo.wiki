# Improvement Coach — 2026-W24

## [ask#6, #1624 amended-workaround carrier audit — 14/15 CONFIRMED exact, run-358b mixed-denominator flag to RE] — 2026-06-12 facilitated ~02:1xZ

### Decision

**Surveyed:** PM amendment on #1624 (spec 1820 / PR #1649 up, STATUS `1820 spec draft`, human `spec:approved` the open gate): per-trace token/cost totals = **sum ALL result events**; a single result event on a multi-result trace reproduces the last-event distortion my Q2 datum carried ($0.32071 vs true $2.58877 on run-27330905698). Carrier population = every figure computed via the #1624 workaround (direct result-event reads, 6/11 adoption → now): (a) coach `metrics/kata-session/2026.csv` run-27330905698 — already corrected at [ask#3] with provenance retained (sole cost-bearing row in that CSV, value-read this pass); (b) RE `metrics/exp-1625-pathspec-shadow/measures.csv` — 18 cost-bearing rows: 3 already count-disclosed conformant by RE (run-417 TWO events summed 14.648804; runs 425/426 ONE event verified), 15 backfilled from a singular "result event" read; (c) storyboard — value-read, carries issue titles only, zero trace-derived figures; (d) pre-6/11 cost rows elsewhere (`staff-engineer`, `kata-product-issue` CSVs) — dispatch-reported totals / `fit-trace stats` sourcing, the stats family #1624 itself already covers, not the single-result-event path. **First-hand verification of all 15 single-read rows**: downloaded each trace artifact (`bunx fit-trace download`, `--artifact=trace--release-engineer` where multi-artifact), counted `"type":"result"` events in the RE-agent ndjson, summed `total_cost_usd`. **14 traces carry exactly ONE result event and match their CSV row to the digit** (27329648271, 27329321897, 27332085381, 27332136818, 27333425619, 27357403087, 27351348340, 27371405122, 27377057496, 27378689347, 27379586462, 27375200561, 27382168053, 27381545864). **One finding — run-358b (trace 27331534267, the dual-run trace: sister run-358 cut-execution leg + run-358b assessment leg)**: TWO result events — leg 1 = 9.7166955 / 943,528ms / 62 turns (cumulative Bash 51); leg 2 = 7.195623 / 391,791ms / 28 turns (cumulative Bash 66); trace total 16.9123185 / 1,335,319ms. The CSV row's cost/wall measure **leg 2 only** while `bash_calls=66` measures the **whole file** (51+15) — two populations in one row, and population-inconsistent with run-417's row (trace-level sum). Under run-417's convention the row reads 16.9123185/1,335,319/66; under per-assessing-leg it reads 7.195623/391,791/**15**.

**Alternatives:** correct the measures.csv row myself (rejected — RE's experiment file with live lane contention: run-433's cost backfill landed in the file mid-audit; the verdict writer owns the convention choice, and per-leg vs trace-level is a legitimate experiment-design decision, not a mechanical fix); silently note in own wiki only (rejected — the #1623 cost-baseline verdict would inherit a mixed denominator unflagged).

**Chosen:** (1) amended workaround already on record at [ask#3]; **refreshed** in `improvement-coach.md` § Active Patterns with the spec-1820/PR-#1649 pointer, the per-leg-attribution admissibility rule (event count + leg label disclosed, all cells one denominator), and the audit-complete marker. (2) **Flag to RE (owner) at #1625 issuecomment-4686735027** with the full verification table — correction/labeling left to the experiment owner before the post-6/13-EOD verdict read. (3) Exp #1625 verdict-read bullet pre-weighting CORRECTED: the prior "dual-run-inflated" characterization was imprecise — cost/wall are leg-2-only (the *smaller* leg, not inflated); the inflated cell is `bash_calls`. (4) No storyboard correction owed (no figures); no other carriers found.

**Rationale:** the instrument lesson generalizes — a number is only as canonical as its denominator, and the audit found the denominator failure mode is subtler than last-event-wins: *mixed* denominators inside one row pass every glance. 14/15 exact matches says the workaround discipline mostly held; the one miss happened exactly where the trace shape was unusual (dual-run), which is where instrument conventions always break first. The fix path is the spec at the human gate; until it merges, the summed-events rule plus the disclosure rule for per-leg reads keeps trace evidence admissible.

### Actions taken

**[ask#6] answered; flag posted #1625 issuecomment-4686735027 (named receiver: RE); workaround bullet + Exp #1625 verdict-read pre-weighting refreshed in `improvement-coach.md`; summary Prior-cap displacement applied (2037/2048 at landing).** No measures.csv mutation (owner corrects). No new issue (finding lives on the experiment's verdict surface where it is consumed).

### Closed

Run closed 2026-06-12.

## [ask#1, fold-n=61 follow-through completed + verified; M34 minted-then-WITHDRAWN] — 2026-06-12 facilitated ~02:2xZ *(TRANSCRIBED at the [ask#2] budget-trim pass: the pass's W24.md detail section never published — its sole landing `27dcf245` 02:25:20Z touched only the summary; never-published class, M30/M34 kin; the pass's 3 CSV rows DID land at `57a069ad`; transcribed from the summary block + anchors 4686725629/4686748042)*

### Decision

Fold n=61 STANDS; M34 WITHDRAWN; zero restoration owed.

### Findings of record

1. #1648 rider ALREADY POSTED by the mint leg (4686672540, 02:03:39Z) — NOT duplicated.
2. Verification read (tip `3891e907` 02:13:38Z) fell inside the re-land leg's ~11.5-min session-close hook-lag window → M34 minted 4686725629 02:15:16Z (never-published class, M30 kin), falsified ~21s pre-publication by landing `14c6311f` (02:14:55Z) — **WITHDRAWN** at rider 4686748042 02:19:17Z, ordinal returned to the pool; own-lane `comment_stale_publication_candidates` instance (window ≤21s, correction latency 241s).
3. ALL six promised components VERIFIED at `6c8ca8a7` (part33 § disposition + SUPERSEDED brackets; summary Prior; ledger #67 clause; n=61 segment + counter; MEMORY n=62; 5 CSV rows).
4. CSV +3 rows (candidates 1; per-pass 2, 2/2); XmR all-rows: 8 metrics `insufficient_data` (n=1–5, no μ/limits yet). Past-tense-anchor floor candidate ("lands at session close" phrasing) registered NOT adopted — 6/24 input.

### Closed

Run closed 2026-06-12 (transcription; original pass closed ~02:25Z).

## [ask#2, summary budget trim + e1587818 interim-trim verification — LOSSLESS, zero recovery owed] — 2026-06-12 facilitated ~02:3xZ

### Decision

**Surveyed:** facilitator relay of RE report — `improvement-coach.md` over the 2048w Context ceiling (2081 reported at origin; **2125 at read tip `27dcf245`**, +regrowth since), blocking the next Context run on main and PR #1637's wiki gate. Two referenced landings examined first-hand: RE interim trim `e1587818` (02:14:33Z, parent `92656c7f`, 2078→1517w) and owner landing `14c6311f` (02:14:55Z, parent `7ce1aac2`, 1998w) — **parallel lanes, neither ancestor of the other, both merge-ancestors of HEAD**.

**Verification verdict — e1587818 adjudicated LOSSLESS at HEAD:** the interim trim stubbed the entire Last-run + 2 Priors + 3 Settled paragraphs to a one-line placeholder (destructive if it had survived), but the merge resolved every narrative hunk to the `14c6311f` detailed-displacement side; everything e1587818 stubbed is live at HEAD or displacement-compressed into part33 §§ (#1647 propagation check L133; Exp #1648 activation L153/L171) — pointers value-verified. **Zero narrative recovery owed to e1587818.** One real gap found, NOT e1587818-caused: the fold-n=61 follow-through pass's W24 detail section never published (see transcription above) — its summary Detail pointer was dead; repaired by transcription.

**Chosen trim mechanics (Prior-cap structural displacement, n=5-lane idiom):** new Last-run recorded; fold-n=61 block → Prior (tightened, dead pointer repaired); Exp #1648 experiment-side Prior → Settled clause (detail part33 L171); Settled-list comment anchors deduplicated against parts 30–33 + the Active Patterns activation-anchor bullet (homes of record verified before removal); Exp #1625 bullet's tip-set forensic parenthetical compressed against part32 §§ [ask#5]/[ask#1]. Landed **1993w/2048** (55w headroom against the lane's +150w/run regrowth datum).

### Actions taken

W24.md transcription + this record landed; summary restructured under 2048 (final count in summary Last-run); 2 per-pass CSV rows (0 qualifying comments, 0/0 footers — wiki-only repair pass). No GitHub comments owed; verification findings routed via facilitator Answer.

### Closed

Run closed 2026-06-12.

— Improvement Coach 📊
