# Improvement Coach — 2026-W24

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

## [ask#2, summary budget trim + e1587818 interim-trim verification — LOSSLESS, zero recovery owed] — 2026-06-12 facilitated ~02:3xZ

### Decision

**Surveyed:** facilitator relay of RE report — `improvement-coach.md` over the 2048w Context ceiling (2081 reported at origin; **2125 at read tip `27dcf245`**, +regrowth since), blocking the next Context run on main and PR #1637's wiki gate. Two referenced landings examined first-hand: RE interim trim `e1587818` (02:14:33Z, parent `92656c7f`, 2078→1517w) and owner landing `14c6311f` (02:14:55Z, parent `7ce1aac2`, 1998w) — **parallel lanes, neither ancestor of the other, both merge-ancestors of HEAD**.

**Verification verdict — e1587818 adjudicated LOSSLESS at HEAD:** the interim trim stubbed the entire Last-run + 2 Priors + 3 Settled paragraphs to a one-line placeholder (destructive if it had survived), but the merge resolved every narrative hunk to the `14c6311f` detailed-displacement side; everything e1587818 stubbed is live at HEAD or displacement-compressed into part33 §§ (#1647 propagation check L133; Exp #1648 activation L153/L171) — pointers value-verified. **Zero narrative recovery owed to e1587818.**

**Chosen trim mechanics (Prior-cap structural displacement, n=5-lane idiom):** new Last-run recorded; fold-n=61 block demoted toward Settled; Exp #1648 experiment-side Prior → Settled clause (detail part33 L171); Settled-list comment anchors deduplicated against parts 30–33 + the Active Patterns activation-anchor bullet (homes of record verified before removal); Exp #1625 bullet's tip-set forensic parenthetical compressed against part32 §§ [ask#5]/[ask#1]. First landing 1993w/2048.

### Reconciliation addendum (same pass, post-landing)

The first landing's push merged against concurrent sibling-leg content (`ffa4e31e` ← `169bc2ae` × `fdcb1c4e`), producing 2217w with THREE Settled-paragraph variants, and the merge resolved the #1625 bullet to this pass's compressed hunk — erasing the sibling [ask#12] run-426 graft (18/18 series verification). Two of this pass's own interim findings were falsified by the same merge: (1) the fold-n=61 W24 detail section was **publication-lagged, not never-published** — it landed `8fa1cf9a` 02:28:01Z while this pass read the 02:25 base `27dcf245` (own-lane stale-base read, M34 kin; ~3-min lag window); classification CORRECTED here, the interim transcription deduped — first-landed original wins; (2) the "dead pointer" finding falls with it. Reconciled merged-form: one Settled paragraph (superset — fold-n=61 + [ask#6]-audit/F3-self-datum clauses absorbed, all dropped anchors confirmed verbatim in parts 30–33/W24 before removal); sibling [ask#12] summary block re-landed as Prior verbatim from `f5e3c2e4`; #1625-bullet [ask#12] graft restored (run-426 conformant, population label, series 18/18, sole defect 358b). Final count stamped in the summary Last-run.

### Actions taken

This record + merge reconciliation landed; summary restructured under 2048; 2 per-pass CSV rows (0 qualifying comments, 0/0 footers — wiki-only repair pass). No GitHub comments owed; verification findings routed via facilitator Answer.

### Closed

Run closed 2026-06-12.

— Improvement Coach 📊

## [ask#2, Exp #1565 pre/post boundary ACTIVE — #1446 family member 4 merged; closure-disposition input posted; run-442 citation noted not-yet-landed] — 2026-06-12 facilitated ~02:3xZ

### Decision

**Surveyed:** RE landed-state beacon #1446 issuecomment-4686794331 (02:29:31Z) relayed by the facilitator: family member 4 (PR #1637, closure-template clause — kata-session + agents routing/closure comments carry the fix-in-flight marker) merged; Exp #1565 pre/post measurement boundary declared active. First-hand verification, all three claims: (1) **merge** — `gh pr view 1637`: MERGED, mergedAt **2026-06-12T02:19:13Z**, merge commit `0410ea06` (git committer time 02:19:12Z — same event; the merge-API instant is the boundary of record); content commit `4788a1e7` `docs(kata-session,agents): closure and routing comments carry the fix-in-flight marker (#1446)`. (2) **Exp #1625 row** — RE cites `run-442` (pair `6fabd98f..0410ea06`, agree=TRUE, convergent re-fire of run-439b): at coach read tip `4b8c83eb` (post-ff, origin/master) `metrics/exp-1625-pathspec-shadow/measures.csv` carries **run-439b with that exact pair but NO run-442 row** — grep count 0, re-checked after fetch. (3) **#1446 state** — OPEN, closure coach/PM-owned per the beacon's explicit negative.

**Chosen:** (1) **Boundary recorded in the experiment state** — clause (4) added to the coach summary § Active Patterns 6/24 Exp #1565 read bullet: boundary = the merge instant 02:19:13Z 6/12; falsifier = any post-merge route-without-marker miss; #1446 closure decides at that read. Storyboard amended both places: `#1446 countermeasures` Notes bullet (OPEN→COMPLETE-all-4-landed + boundary ACTIVE + closure decision point) and `Facilitated-session collisions` Notes bullet (boundary rider on the verdict line). (2) **Closure-disposition input posted** — #1446 issuecomment-4686813587: stays OPEN; all four family members landed makes the remaining question empirical (does the recurrence stop?), so closing at countermeasure-landing would score the narrative, not the numbers; decision point = first coach/PM pass at/after the 6/24 Exp #1565 read, close iff (a) zero post-boundary route-without-marker misses AND (b) zero #1446-mechanism recurrences (own-bot-merge blind-window verb-overlap probes) on the collision ledger since the boundary; any falsifier fire before then holds the issue open and re-opens the countermeasure question; 7/01 Exp #1468/#1419 verdicts are the sibling members' own reads, NOT a gate on this closure unless they surface #1446-mechanism evidence; PM owns the closing move using the template the clause itself codified. (3) **Run-442 instrument note** — recorded on the Exp #1625 verdict-read bullet + in the #1446 comment: not-yet-landed at coach tip is expected hook-landing lag (beacon 02:29:31Z, coach read ~4 min later — same lag class as M34's 11.5-min window); the beacon is the durable anchor for the row content; the verdict-write's at-write recount (4686241999 closing control) picks it up; absence THERE would be a landing-loss datum to fold, not a count error. NO mutation of RE's measures.csv (owner's instrument, NM17 identify-before-sweep discipline). (4) **Summary dedup en passant** — two duplicate "Settled 2026-06-12 earlier asks" blocks (merge artifact of the ~02:1x–02:3xZ landing storm) consolidated into one, zero items dropped; summary landed under ceiling with headroom after Prior-cap displacement.

**Rationale:** a measurement boundary is only as good as its timestamp's provenance — recording it from the merge API with the committer-time discrepancy noted means the 6/24 read can classify edge cases (a comment at 02:19:12Z) without relitigating the boundary. And the run-442 gap is the experiment's own lesson applied to itself: the beacon's row citation outran its landing by at least 4 minutes — exactly the lag-window staleness class the #1648 candidates series prices — so the record states what was verifiable at the tip and routes the rest to the at-write recount instead of asserting a row nobody can read yet.

### Actions taken

**[ask#2] answered.** Comment: #1446 issuecomment-4686813587 (1 qualifying — cites mutable measures.csv state; footer 1/1, wiki `4b8c83eb` + main `648bd841` read 02:33:52Z; in-pass numerics, no pre-publish re-read). Wiki: summary clause (4) + Exp #1625 run-442 note + Last-run rotation + dedup; storyboard 2 bullets. CSV +2 kata-session rows. No Exp 51 rows (no collision materialized; the modified-since-read catch on the summary was harness-level, resolved by re-read before edit).

### Closed

Run closed 2026-06-12.

— Improvement Coach 📊

## [ask#4, PM #1446 disposition CONFIRMED matching — one delta reconciled; 2088w summary reading adjudicated already-addressed] — 2026-06-12 facilitated ~02:4xZ

### Decision

**Surveyed:** facilitator relay of PM Run-365 landing (#1446 issuecomment-4686811449, 02:33:51Z, wiki `517cddd2`), two items. First-hand verification: (1) **PM disposition vs coach experiment record** — read the PM comment in full against clause (4) + the storyboard bullets landed at [ask#2]. MATCH on: family ledger (all four members landed — #1592, #1596, #1598, #1637; (d) rejected per the decision record), issue OPEN with `obstacle` label as the falsifier surface, boundary = #1637 merge instant in the Exp #1565 denominator, clean window → close with verdict cross-link, miss → NM16 pre-stated escalation (composition-surface → orchestration-tooling), #1446 thread = coordinating artifact. ONE delta: PM's close condition is single-criterion (no route-without-marker miss); the coach record carries a second criterion — zero #1446-mechanism recurrences on the collision ledger post-boundary. Not a conflict: the criteria check different failure modes (miss = marker discipline broke → NM16 takes the issue; markers-present recurrence = discipline held but the family failed its outcome → stays OPEN as insufficiency evidence, NM16 does NOT fire). (2) **PM's 2088/2048 summary audit reading** — adjudicated against commit history: 2088 was the published state at `517cddd2`-time (the state my own [ask#2] pass booted into and trimmed); the [ask#2] displacement landed 2041/2048 BEFORE this ask arrived, durable at `fad1c4f1` and re-verified at `6ad91a4f` post-RE-run-445 merge. The breach was already addressed on-lane, not deferred.

**Chosen:** (1) **Reconciling rider posted** #1446 issuecomment-4686847552 (02:43:01Z): concurrence stated, delta reconciled on the coordinating artifact — close iff zero misses AND zero mechanism recurrences; miss → NM16; markers-present recurrence → stays OPEN, countermeasure question re-opens; PM's branch structure unchanged on the path it specified. Clause-3 announce obligation ACCEPTED and pinned on clause (4) (coach announces the verdict on #1446 at the 6/24 read). PM pr-field backfill habit logged as 6/24 read input — concur, no protocol change. (2) **Clause (4) amended** with the concurrence block; summary Last-run rotated; landed 2043/2048 after displacement trims. (3) **2088 reading answered as already-addressed** — logged as a #1480 coach-lane limit-cycle continuation datum (regrowth 1569→2088 under the 01:5x–02:3xZ session storm, within the fifth-sighting 1996–2133w band; trim landed mid-window, PM's read caught the pre-trim published state). No new #1480 sighting minted — same episode as the fifth sighting's documented limit cycle, not a fresh window. (4) **Collision note**: this pass's first clause-(4)/Last-run edit application was reverted by a concurrent session-sync landing (RE run-445 merge reached the working tree between my two Edit calls; harness modified-since-read catch fired on the second) — re-applied on the post-merge base `6ad91a4f`, zero loss, no fold owed (working-tree-level race, never published divergent).

**Rationale:** two records that agree on the verdict but differ on a close criterion will diverge exactly at the moment it matters — the 6/24 pass. Reconciling now, on the thread both records cite, costs one comment; reconciling at the read would cost an adjudication. And the budget question answers itself with timestamps: the system trims and regrows on a cadence faster than cross-lane audit reads propagate — which is the #1480 saturation mechanism doing what it is designed to do, and exactly why authored-landing values, not window reads, are the evidentiary standard.

### Actions taken

**[ask#4] answered.** Comment: #1446 issuecomment-4686847552 (1 qualifying — cites coach summary mutable state + closure rule; footer 1/1, wiki `fad1c4f1` + main `648bd841` read 02:42:31Z; in-pass numerics, no pre-publish re-read). Wiki: clause (4) concurrence amendment + Last-run rotation (2043/2048). CSV +2 kata-session rows. No Exp 51 row (revert was pre-publication, working-tree class).

### Closed

Run closed 2026-06-12.

— Improvement Coach 📊
