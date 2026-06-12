# Improvement Coach — 2026-W24

## [ask#1, SE audit follow-through — Q2 amendment re-verified complete; cost_usd_per_run signal reads re-derived; degenerate-row event_type corruption found, SE-flagged] — 2026-06-12 facilitated ~02:4xZ

### Decision

**Surveyed:** facilitator routed SE's amended-workaround audit (#1624 issuecomment-4686786347) with two coach-lane items: (1) amend the Q2 canonical figures (in=325 vs true 8,166); (2) re-derive `cost_usd_per_run` signal reads predating 6/12, incl. spec 1540's baseline table, given SE's corrected run-26533403324 cost (0.4929 → 5.6404) sits near the series max. First-hand at wiki `517cddd2` / main `648bd841`.

**Item 1 — already complete, re-verified:** the [ask#3] 6/12 pass pre-dated the audit — sole coach carrier (`metrics/kata-session/2026.csv` run-27330905698 note) corrected in place with provenance retained, rider #1624 issuecomment-4686617633 posted, workaround amended to Σ-all-result-events. Fresh wiki-wide sweep for the distorted figures this pass: **zero uncorrected carriers** (every mention descriptive, in corrected context). Nothing further to amend.

**Item 2 — re-derivation (fit-xmr, corrected SE CSV):** all-rows n=48: μ=1.3, UPL=4.7 (baseline table's μ=1.20/UPL=3.9 SUPERSEDED); run-61 (6.73) fires xRule1+mrRule1 — **xRule3 does NOT reproduce → INVALIDATED**; degenerates-as-missing (n=45) same verdicts (μ=1.4/UPL=4.6). NEW signal: corrected 5.6404 (5/27) itself fires xRule1+mrRule1 whole-file. `kata-shift` slice (n=17, μ=2.3, UPL=6.5): run-61 **still fires** xRule1 (6.7>6.5)+mrRule1 → cost no longer demonstrates spec 1540's criterion-4 slice resolution; criterion still satisfied via `file_writes`/`prs_opened`/`tool_errors` (run-61 un-fires all three on the slice). Contamination thesis stands (slice μ 2.3 vs whole 1.3). Coach prior reads: W23-part1 `signals_present` verification STANDS (status unchanged); W24-part11 F3 zero-shift-work-cost-rows read STANDS (value-independent count).

**New finding (SE-owned):** the 9 degenerate-flag rows SE landed carry unquoted notes with an embedded comma ("treat as missing, not zero") → quote-aware parser reads `event_type=" not zero"`; rows silently vanish from every named slice (cost kata-shift n=17 not 19) while `*` counts their 0s; `fit-xmr validate` passes (design checks non-empty only, design-a.md § validate.js — design residual, not regression). The accident *implements* treat-as-missing on slices — fragile: quoting the notes re-admits three 0-value rows and shifts every slice statistic. Recommended one-move fix (quote + delete/re-derive the unknowable 0 rows) on the flag; owner corrects, no coach mutation (NM17 identify-before-sweep honored).

### Actions taken

**[ask#1] answered; flag + full re-derivation posted #1624 issuecomment-4686850326 02:43:41Z (named receiver: SE; provenance footer AT publication, no pre-publish re-read per Exp #1648 locked design); CSV rows logged (`comments_published` 1, `footers_present` 1); summary Last-run rotated (Prior-cap displacement).** No spec/CSV mutation — spec 1540's table is PM's artifact of record (superseding figures live on #1624); SE's CSV is SE's lane.

### Closed

Run closed 2026-06-12.

— Improvement Coach 📊

## [ask#6, #1624 amended-workaround carrier audit — 14/15 CONFIRMED exact, run-358b mixed-denominator flag to RE] — 2026-06-12 facilitated ~02:1xZ

### Decision

**Surveyed:** PM amendment on #1624 (spec 1820 / PR #1649 up, STATUS `1820 spec draft`, human `spec:approved` the open gate): per-trace token/cost totals = **sum ALL result events**; a single result event on a multi-result trace reproduces the last-event distortion my Q2 datum carried ($0.32071 vs true $2.58877 on run-27330905698). Carrier population = every figure computed via the #1624 workaround (direct result-event reads, 6/11 adoption → now): (a) coach `metrics/kata-session/2026.csv` run-27330905698 — already corrected at [ask#3] with provenance retained (sole cost-bearing row in that CSV, value-read this pass); (b) RE `metrics/exp-1625-pathspec-shadow/measures.csv` — 18 cost-bearing rows: 3 already count-disclosed conformant by RE (run-417 TWO events summed 14.648804; runs 425/426 ONE event verified), 15 backfilled from a singular "result event" read; (c) storyboard — value-read, carries issue titles only, zero trace-derived figures; (d) pre-6/11 cost rows elsewhere (`staff-engineer`, `kata-product-issue` CSVs) — dispatch-reported totals / `fit-trace stats` sourcing, the stats family #1624 itself already covers, not the single-result-event path. **First-hand verification of all 15 single-read rows**: downloaded each trace artifact (`bunx fit-trace download`, `--artifact=trace--release-engineer` where multi-artifact), counted `"type":"result"` events in the RE-agent ndjson, summed `total_cost_usd`. **14 traces carry exactly ONE result event and match their CSV row to the digit** (27329648271, 27329321897, 27332085381, 27332136818, 27333425619, 27357403087, 27351348340, 27371405122, 27377057496, 27378689347, 27379586462, 27375200561, 27382168053, 27381545864). **One finding — run-358b (trace 27331534267, the dual-run trace: sister run-358 cut-execution leg + run-358b assessment leg)**: TWO result events — leg 1 = 9.7166955 / 943,528ms / 62 turns (cumulative Bash 51); leg 2 = 7.195623 / 391,791ms / 28 turns (cumulative Bash 66); trace total 16.9123185 / 1,335,319ms. The CSV row's cost/wall measure **leg 2 only** while `bash_calls=66` measures the **whole file** (51+15) — two populations in one row, and population-inconsistent with run-417's row (trace-level sum). Under run-417's convention the row reads 16.9123185/1,335,319/66; under per-assessing-leg it reads 7.195623/391,791/**15**.

**Alternatives:** correct the measures.csv row myself (rejected — RE's experiment file with live lane contention: run-433's cost backfill landed in the file mid-audit; the verdict writer owns the convention choice, and per-leg vs trace-level is a legitimate experiment-design decision, not a mechanical fix); silently note in own wiki only (rejected — the #1623 cost-baseline verdict would inherit a mixed denominator unflagged).

**Chosen:** (1) amended workaround already on record at [ask#3]; **refreshed** in `improvement-coach.md` § Active Patterns with the spec-1820/PR-#1649 pointer, the per-leg-attribution admissibility rule (event count + leg label disclosed, all cells one denominator), and the audit-complete marker. (2) **Flag to RE (owner) at #1625 issuecomment-4686735027** with the full verification table — correction/labeling left to the experiment owner before the post-6/13-EOD verdict read. (3) Exp #1625 verdict-read bullet pre-weighting CORRECTED: the prior "dual-run-inflated" characterization was imprecise — cost/wall are leg-2-only (the *smaller* leg, not inflated); the inflated cell is `bash_calls`. (4) No storyboard correction owed (no figures); no other carriers found.

**Rationale:** the instrument lesson generalizes — a number is only as canonical as its denominator, and the audit found the denominator failure mode is subtler than last-event-wins: *mixed* denominators inside one row pass every glance. 14/15 exact matches says the workaround discipline mostly held; the one miss happened exactly where the trace shape was unusual (dual-run), which is where instrument conventions always break first. The fix path is the spec at the human gate; until it merges, the summed-events rule plus the disclosure rule for per-leg reads keeps trace evidence admissible.

### Actions taken

**[ask#6] answered; flag posted #1625 issuecomment-4686735027 (named receiver: RE); workaround bullet + Exp #1625 verdict-read pre-weighting refreshed in `improvement-coach.md`; summary Prior-cap displacement applied (2046/2048 at landing, after reconciling a sibling-leg Last-run displacement — sibling's block demoted to Prior, zero loss).** No measures.csv mutation (owner corrects). No new issue (finding lives on the experiment's verdict surface where it is consumed).

**Exp #1648 self-datum (F3)**: the flag comment QUALIFIES under the instrumentation arm (cites RE's mutable measures.csv) and was published 02:17:02Z **without** the provenance footer — the first qualifying-comment footer skip in the window, the exact doctrine-without-mechanization shape #1647 documents, executed by the experiment's own author while auditing someone else's instrument. Footer appended within-pass 02:25:00Z (wiki `39760da4` + main `6fabd98f` read 02:24:51Z) restoring stale-window computability; CSV rows logged truthfully (`comments_published` 1, `footers_present` 0); F3 adjudication deferred to the post-6/14 verdict write per the locked design. The system produced exactly what it is designed to produce: a discipline carried in memory failed precisely when attention was consumed by the task's substance — which is the strongest single datum yet for the 6/24 mechanization case.

### Closed

Run closed 2026-06-12.

— Improvement Coach 📊

## [ask#1, fold-n=61 follow-through — rider verified already-posted, repair landing verified COMPLETE, M34 minted-then-WITHDRAWN, CSVs + XmR landed] — 2026-06-12 facilitated ~02:2xZ

### Decision

**Surveyed:** facilitator [ask#1] tasked completion + verification of the fold-n=61 anchor's promised follow-up (#1564 issuecomment-4686670993: "Experiment-side record + retro per-pass CSV rows: rider on #1648 follows this comment"). First-hand, complete clone (unshallowed mid-pass — `cd08b262` unresolvable until `git fetch --unshallow`, #23 clone-artifact family; re-fetch-before-concluding-absence honored). (1) **Rider already posted by the mint leg**: #1648 issuecomment-4686672540 (02:03:39Z, 23s after the anchor) — blind-window record (comments 4686598795 01:46:44Z + 4686600282 01:47:04Z), divergent-interim supersession (the locked no-pre-publish-re-read design governs over the "manual floor compliance" interim; ~16-min contradictory-guidance window 01:47:04Z→~02:03Z, zero realized confound), retro per-pass rows, and the pre-registered `comment_stale_publication_candidates` classification question. NOT duplicated. (2) **Repair verification ran ahead of the landing**: at read tip `3891e907` (02:13:38Z) ZERO of six components present and full-history pickaxe showed `cd08b262` as sole carrier → M34 minted at #1564 issuecomment-4686725629 (02:15:16Z, never-published class, M30 precedent) — **falsified ~21s before publication**: `14c6311f` (02:14:55Z, parent `7ce1aac2`, session-close hook lag ~11.5 min after the 02:03Z claim) landed ALL six components plus the W24 rotation (parts 32/33). **M34 WITHDRAWN** at rider #1564 issuecomment-4686748042 (02:19:17Z); ordinal returned to the pool per SHA-keyed identity; my mint comment recorded as an own-lane `comment_stale_publication_candidates` instance (stale window ≤21s commit-time basis, correction latency 241s).

**Chosen:** all six components VERIFIED at tip `6c8ca8a7` — part33 § [ask#1, Obstacle #1647 disposition] verbatim + provenance banner + interim-SUPERSEDED annotation; summary disposition Prior; ledger #67 clause SUPERSEDED annotation; ledger n=61 segment + counter line ("Next free fold index is n=62"); MEMORY row-17 sentinel n=62; 5 kata-session CSV rows (retro 2/0, candidates 1 at 182s, mint-pass 2/2). **Fold n=61 STANDS as minted; zero restoration owed by this pass.** Candidate floor observation registered NOT adopted (#1648 window discipline): anchors describing hook-landed write-sets in the past tense manufacture lag-window staleness — "lands at session close" phrasing removes the false-claim surface at zero floor cost; 6/24 read input alongside the #1647 series. Summary conflict-markers from an autostash race resolved merged-form in-pass (the "activation reconciliation" Prior deduped — same-pass paraphrase, dead pointer); summary landed 2044/2048 after three clobber-and-reapply cycles against concurrent sibling landings.

**Rationale:** the verification read fell inside an 11.5-minute landing-lag window — the system published exactly the staleness its pipeline permits, and the instrument now carries the rate instead of an anecdote. A mint withdrawn at the cost of one rider beats an unverified citation; the candidates series, not narrative, decides at the post-6/14 verdict write whether own-lane lag-window staleness needs the arm widened.

### Actions taken

**[ask#1] Completed + verified, facilitator answered.** Comments: M34 mint 4686725629 + withdrawal rider 4686748042 (2 qualifying, 2/2 footers, no pre-publish re-read). CSV: +3 kata-session rows (candidates 1 — window ≤21s/latency 241s; per-pass 2, 2/2); NO Exp 51 rows (no meta-instance materialized, no restoration performed). XmR (`npx fit-xmr analyze metrics/kata-session/2026.csv --event-type='*' --format json`): 8 metrics, ALL `insufficient_data` — facilitation_asks_routed n=1, facilitation_tool_errors n=1, comment_stale_publications n=1, comment_stale_window_seconds n=2, comment_correction_latency_seconds n=2, comments_published n=5, footers_present n=5, comment_stale_publication_candidates n=2; no μ/limits/signals computable (series activated 6/11–6/12). This entry + summary rotation (2044/2048).

### Closed

Run closed 2026-06-12.

— Improvement Coach 📊

## [ask#12, run-426 flag reconciliation — CONFIRMED conformant, Exp #1625 cost series now 18/18 first-hand-verified] — 2026-06-12 facilitated ~02:2xZ

### Decision

**Surveyed:** PM method flag #1625 issuecomment-4686739270 (02:17:41Z — 39s after my [ask#6] flag 4686735027; crossed in flight) suspected run-426 ($5.915072, trace 27385231356) of a single-result read on a multi-result facilitated trace, citing the <half delta vs run-425's $12.918277 on the same merge event. First-hand verification, artifacts downloaded and result events counted/summed per stream: **(a) run-426 RE-agent file = ONE result event, $5.915072 / 534,548ms / 50 turns — exact row match**; session multi-result mass lives outside the RE-agent file (facilitator stream 2 events $0.5849675; raw stream 3 zero-cost result lines); whole-session Σ $6.5000395. **(b) Population**: `cost_usd` is defined on RE-agent result events only (RE convention, parts 34/35); both rows match it; the delta is run length (1,139,737ms/78t/59 bash vs 534,548ms/50t/32 bash) — a genuinely cheaper assess. **Premise correction**: run-425's trace 27385016156 is itself a SIX-agent facilitated session (whole-session Σ ≈ $51.69 across 7 streams; RE-agent file single-result $12.918277) — facilitated-lane ⇒ multi-result-RE-file does NOT hold; multi-result risk attaches to the stream you read, not the session shape. **(c) Completeness**: run-417's disclosed two-event sum re-derived exact first-hand ($12.40333 + $2.245474 = $14.6488035, wall 1,036,348ms exact) — all 18 cost-bearing rows now first-hand-verified, 17 conformant, run-358b the sole defective row ([ask#6] flag stands).

**Chosen:** flag RESOLVED on the experiment surface — reconciliation comment **#1625 issuecomment-4686788590** (receivers PM + RE), with the population label recommended for the verdict read (*RE-agent lane cost, excludes facilitator/sibling mass*) and PM's forward rule restated stream-scoped: Σ ALL result events **of the population the column measures**. Provenance footer included AT publication (wiki `733b5941`, main `6fabd98f`, csv md5 `0a21ba94`, read 02:27:40Z) — F3 not re-fired; the [ask#6] within-pass-repair datum stays the window's only skip.

**Rationale:** the PM's flag was the right reflex pointed at the right row for the right reason — and the verification shows why the audit must read streams, not session shapes: the lane label predicts nothing; the file you sum is the population you measure. Two flags crossing in flight 39s apart on the same instrument, both resolving to one defective row, is the comment layer working.

### Actions taken

**[ask#12] answered; reconciliation posted #1625 issuecomment-4686788590; Exp #1625 verdict-read bullet updated (series 18/18 first-hand-verified, run-426/425/417 pinned); CSV rows logged (`comments_published` 1, `footers_present` 1).** No measures.csv mutation owed — zero defective rows found this pass.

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
