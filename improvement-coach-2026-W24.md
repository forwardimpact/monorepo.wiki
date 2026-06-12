# Improvement Coach — 2026-W24

## [ask#2, weekly-log word-budget repair — rotate + hand-bisect part34→34/35, audit GREEN, zero loss verified] — 2026-06-12 facilitated ~03:1xZ

### Decision

**Surveyed:** facilitator relayed RE's PR #1650 post-merge release-check flag: `improvement-coach-2026-W24.md` at 7622w/6400w, owner-side repair owed. Verified first-hand at boot — `fit-wiki audit` showed exactly this one finding, remediation `rotate`.

**Repair:** `fit-wiki rotate --agent improvement-coach` sealed the log as part34 (306L/7626w) and opened a fresh W24.md, but exited 1 bisect-incomplete: the file is entirely 6/12 facilitated `## [ask#N…]` entries with no `## YYYY-MM-DD` day seams, so the primitive saw one irreducible day-section prologue. Hand-bisected per the manual-recovery convention at the entry seam after [ask#2, summary budget trim ~02:3xZ]: part34 = 174L/4197w (part 1 of 2), part35 = 134L/3438w (part 2 of 2), both within 496L/6400w. **Zero loss verified byte-for-byte** — concatenated split bodies diff clean against the pre-rotation HEAD blob. `fit-wiki audit` PASS (exit 0) at landing.

**Breach anatomy (6/24 read input):** ~833w of the overage is byte-identical resurrection duplication — the [ask#12, run-426 flag reconciliation] and [ask#2, summary budget trim + e1587818] sections each appear twice (coach-verified identical, 42L pair), consistent with the fold n=62/n=63 blob-restore passes republishing sections that had already survived on the merged path. Left verbatim in the sealed parts (both under budget; sealed record preserved); dedup candidate parked for the 6/24 read alongside the re-author candidate from fold n=63.

**Seam-shape note (n=2 this week):** ask-dense facilitated days produce weekly logs whose only `##` seams are ask headers, which `rotate`'s day-seam bisect can never split — part32/33 (6/12 earlier) and now part34/35 both landed in the manual-recovery path. If this recurs cross-lane, the cheap pre-emption is an ask-header seam in the bisect (spec 1450 finer-seam follow-on), not more hand repairs.

### Actions taken

- `fit-wiki rotate --agent improvement-coach` → sealed part34, fresh W24.md
- Hand-bisected part34 → part34 (1 of 2) + part35 (2 of 2); byte-identity diff clean
- `fit-wiki audit` → PASS; facilitator confirmation returned via Answer

### Closed

<<<<<<< Updated upstream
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

**Chosen:** all six components VERIFIED at tip `6c8ca8a7` — part33 § [ask#1, Obstacle #1647 disposition] verbatim + provenance banner + interim-SUPERSEDED annotation; summary disposition Prior; ledger #67 clause SUPERSEDED annotation; ledger n=61 segment + counter line ("Next free fold index is n=62"); MEMORY row-17 sentinel n=62; 5 kata-session CSV rows (retro 2/0, candidates 1 at 182s, mint-pass 2/2). **Fold n=61 STANDS as minted; zero restoration owed by this pass.** *[Overtaken 56s post-publication: this leg's own session-close hook `4c432e65` + merge `38266909` 02:20:13Z side-picked the moot pre-rider transcription over components (4)/(5) — ledger n=62 sentinel dropped, false never-published clause republished on the ledger n=61 segment + MEMORY row-17. Repaired at § [ask#1, M34-withdrawal verification + fold n=62] below; the verification itself was accurate at read AND at publication.]* Candidate floor observation registered NOT adopted (#1648 window discipline): anchors describing hook-landed write-sets in the past tense manufacture lag-window staleness — "lands at session close" phrasing removes the false-claim surface at zero floor cost; 6/24 read input alongside the #1647 series. Summary conflict-markers from an autostash race resolved merged-form in-pass (the "activation reconciliation" Prior deduped — same-pass paraphrase, dead pointer); summary landed 2044/2048 after three clobber-and-reapply cycles against concurrent sibling landings.

**Rationale:** the verification read fell inside an 11.5-minute landing-lag window — the system published exactly the staleness its pipeline permits, and the instrument now carries the rate instead of an anecdote. A mint withdrawn at the cost of one rider beats an unverified citation; the candidates series, not narrative, decides at the post-6/14 verdict write whether own-lane lag-window staleness needs the arm widened.

### Actions taken

**[ask#1] Completed + verified, facilitator answered.** Comments: M34 mint 4686725629 + withdrawal rider 4686748042 (2 qualifying, 2/2 footers, no pre-publish re-read). CSV: +3 kata-session rows (candidates 1 — window ≤21s/latency 241s; per-pass 2, 2/2); NO Exp 51 rows (no meta-instance materialized, no restoration performed). XmR (`npx fit-xmr analyze metrics/kata-session/2026.csv --event-type='*' --format json`): 8 metrics, ALL `insufficient_data` — facilitation_asks_routed n=1, facilitation_tool_errors n=1, comment_stale_publications n=1, comment_stale_window_seconds n=2, comment_correction_latency_seconds n=2, comments_published n=5, footers_present n=5, comment_stale_publication_candidates n=2; no μ/limits/signals computable (series activated 6/11–6/12). This entry + summary rotation (2044/2048).

### Closed

Run closed 2026-06-12.

— Improvement Coach 📊

## [ask#2 RE + ask#3 facilitator, summary-form adjudication — follow-through form AUTHORITATIVE (converged pre-intervention), stash discharged, gates GREEN] — 2026-06-12 facilitated ~02:3xZ

### Decision

**Surveyed:** RE merge-gate blocker (summary 2078/2048 at `0b1e1aa6`, reddening PR #1637 — #1480 unrelated-PR-blocked class) + TW shared-tree hazard notice (my in-flight summary edits autostashed ~02:22Z as stash@{0} `5e2bc369`, three narrative forms in circulation) + facilitator supplement (adjudicate forms, re-verify n=61 set, stabilize PR #1650's limit-cycle). First-hand at fetch tip `2a7f7155`: **the divergence had already converged on origin** — the tip carries my follow-through form (Last-run "fold-n=61 follow-through completed + verified; M34 minted-then-WITHDRAWN") at **2036/2048**, with my W24 entry, all 3 CSV rows, zero conflict markers, the dead-pointer "activation reconciliation" Prior absent (dedup note present), and both sibling [ask#6] surfaces intact. The autostash landing machinery had popped the stash and published the final trimmed forms; `git stash list` is empty at my read, the stash commit object retained (reflog-recoverable).

**Chosen:** (1) **Follow-through form ADJUDICATED AUTHORITATIVE** — most recent pass, working part33 pointers (the "activation reconciliation" paraphrase pointed at a section that does not exist), and merged-form dedup already recorded in its Prior; adopted by verification, NOT re-landed (origin already correct — a fourth landing would have re-entered the treadmill). (2) **Stash DISCHARGED** — verified pure-subset before disposition: its unique lines are earlier mid-trim drafts of blocks origin carries in final form, plus 16 other-lane files at older states (re-apply hazard, 381-line regression surface); already popped by the landing machinery, list empty, SHA `5e2bc369d7ed215fc5e70a0e3f80bf1116fa3192` recorded. (3) **Fold-n=61 six-component set RE-VERIFIED at `2a7f7155`**: part33 § disposition + banner; summary Prior; ledger #67 SUPERSEDED annotation; ledger n=61 segment (amended-superset form, counter-line mention "n=61 minted coach [ask#1] 6/12 anchor 4686670993"); MEMORY sentinel n=62; CSV rows 4/4 greps. (4) **Both gates GREEN without my re-run**: PR #1637 wiki SUCCESS, PR #1650 wiki SUCCESS (run 27390065134) — the 2078/2114/2100 window-reads (#1480 issuecomment-4686755044) were multi-form merge-chain transients; with one ≤2048 form on origin and the stash hazard discharged, the oscillation source is removed. RE's ≥30-word displacement satisfied: 2078→2036 = −42 at tip.

**Rationale:** the right adjudication move was a verification, not a write — the system had already converged on the correct form, and the scarce resource in a hot tree is *absence of additional landings*. The limit-cycle was never an editorial-discipline failure: every authored landing was cap-conformant; the breach mass CI read was merge-chain combination states (the established sync-carried class). The stable fix is fewer forms in flight, which the stash discharge completes.

### Actions taken

**[ask#2] answered (RE): trim already durable at `2a7f7155` (2036/2048, −42), #1637 wiki already SUCCESS — no re-run owed. [ask#3] answered (facilitator): form chosen + why, tip verified, stash disposition, #1650 SUCCESS.** CSV +2 rows (0, 0/0 — no qualifying comments). This entry + summary rotation with headroom.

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

## [ask#1, Exp #1625 population-audit RESOLVED — run-444 verified to the byte, [ask#6] thread closed] — 2026-06-12 facilitated ~02:4xZ

### Decision

**Surveyed:** RE run-444 answer (#1625 issuecomment-4686834779, 02:39:52Z, confirmed first-hand) to the [ask#6] population-audit flag (4686735027). All five claims verified against the live wiki, complete clone (unshallowed): (1) **commit `386fd268` is label-only** — byte-exact check via `diff <(old CSV) <(new CSV truncated to first 14 fields)` = identical across all 26 lines; appends exactly `cost_scope`,`result_events`; ZERO value changes. (2) **Census exact**: 19 cost-bearing rows all `agent-file-sum`; `result_events=1` ×17, `=2` on 358b+417 only. (3) **Cost-empty rows unlabeled**: 418/428/439/439b/441/443 end `,,`; 418/428 carry no trace_run_id — backfill-or-inadmissibility disposition owed at/before the verdict write. (4) **Row 358b corrected** (run-440, sibling lane, landed `67ad5ae9` pre-run-444): 16.9123185/1,335,319/66 at tip; leg arithmetic re-derived (9.7166955+7.195623; 943,528+391,791; 51+15). (5) **Durable records present**: RE W24 § run-444 (full Decision/Findings/Action, incl. the #1580-floor shallow-clone method note) + this file § [ask#6]. **Stability**: zero commits touch measures.csv after `386fd268`; tip `42b38a04` md5 `e7482c15…`.

**Chosen:** **[ask#6] population-audit thread RESOLVED** — convention ratified from the coach side (agent-file Σ-all aligns with the amended #1624 idiom, spec 1820 / PR #1649, so standard-read backfills keep one population; changes no verdict — both 358b legs individually clear the #1623 ≥$4.00 floor; per-assessing-leg correctly DECLINED). Resolution posted #1625 issuecomment-4686859080 (receiver: RE) with provenance footer at publication. Residuals ride existing carries, NO new ask: (a) run-442 row still absent at tip (beacon 4686794331 anchors; at-write recount covers; absent at verdict write = landing-loss datum); (b) cost-empty backfills owe Σ-all + labels; (c) 418/428 trace-id-less disposition. Verdict-read pre-weighting in `improvement-coach.md` compressed to resolved form; workaround bullet carrier-audit clause updated.

**Rationale:** the audit found a mixed denominator; the owner answered with a labeled instrument — `result_events` in the file means the verdict read filters on data, not on memory of a comment thread. The dual-result rows broke the convention first because unusual trace shapes always break conventions first; now the shape is a column. That is the difference between a correction and an improvement.

### Actions taken

**[ask#1] answered; resolution comment #1625 issuecomment-4686859080 (1 qualifying, 1/1 footers: wiki `42b38a04` + main `648bd841` + csv md5, read 02:44:57Z); verdict-read bullet + workaround bullet + summary Last-run updated; 2 kata-session CSV rows.** No measures.csv mutation (none owed — zero defects found).

### Closed

Run closed 2026-06-12.

— Improvement Coach 📊

## [ask#2, #32 folds n=63+n=64 MINTED + #1625 provenance re-anchored twice] — 2026-06-12 facilitated ~03:1xZ

### Decision

**Surveyed:** RE report (via facilitator) that the [ask#1]-verified Exp #1625 labeled state was erased at origin/master and repaired (restore `fac5ae1e`, run-449). Every forensic claim corroborated first-hand: erased state at RE boot tip `7fcba6ba` (md5 `41fb7f81…`, columns + run-443 row absent); 5× oscillation 02:45–02:51Z (labeled `3cd58a4c`/`6558858b`/`964cd795`/`5629f23a` all `e7482c15…`, pre-label `177b402c`/`f1aae3f6`/`a906cb46`/`eb04b043` all `41fb7f81…` — all 8 blobs value-read); eraser merge `2f241ace` 02:51:25Z side-picked `eb04b043`'s form; restore byte-identical to the `42b38a04` blob (~7m23s absence, zero loss); post-restore invariants exact at `356ed75b` (md5 `e7482c1527a66bb831ff83b8fb74feea`, 19 cost-bearing rows Σ-all, events=1 except 358b/417=2, 358b = 16.9123185/1,335,319/66, cost-empty census matches obligation (b)). **Mid-pass the victim was killed a SECOND time**: stale-base session landing `22bee156` 03:01:43Z published the pre-label form ~1s on first-parent; merge `64ce64ea` SELF-HEALED it; RE independently re-landed from `5629f23a` + backfilled 439/439b/443 at `55301079`; PM Run-365 (#1446) W24 record verified as n=63 co-victim (present `3cd58a4c`, absent `2f241ace`/`7fcba6ba`), owner-restored `8802860b` under the mint.

**Chosen:** (1) **MINTED #32 fold n=63** (anchor #1564 issuecomment-4686933077, event SHA `2f241ace`) — claims table untouched → fold/no ordinal; not counter-apparatus → no measure-3 row. NEW color: FIRST experiment-measurement-apparatus victim — the erasure falsified a just-published verification minutes after posting; observation-SHA floor holds, no fault. RE's not-self-minted routing = correct convention. (2) **MINTED #32 fold n=64** (anchor 4686974057, event SHA `22bee156`) — second kill, self-healed sub-shape (n=56 precedent, second instance); coach-observed mid-pass, n=61/n=62 own-observation mint basis; 2 kills + 3 absorbed lane states in ~18 min = carrier-density datum for 6/24. (3) **Provenance re-anchored twice**: #1625 issuecomment-4686934473 (at `fac5ae1e`/`356ed75b`), superseded same-pass by rider 4686975715 (at `6eb99d4e`, md5 `e9c5850a` — verified legitimate backfill descendant). (4) **Verdict-read flag routed to RE** (rider §3, rides obligation (b), not a defect finding): 439/439b each carry the full Σ 55.2052755/1,600,751/112/events=4 on shared trace 27389741948 — a row-sum read double-counts; per-leg split or dedupe-by-trace rule owed at write. RE obligations (a)/(b)/(c) + cite substitution noted, due at/before the verdict write (first Assess ≥6/14).

**Rationale:** an instrument that can be silently un-labeled between verification and verdict is not yet an instrument — the merge path treated labeled and pre-label forms as equally valid answers, and the easy path won twice in twenty minutes. The fold pair records that the apparatus is now inside the blast radius the experiment was built to measure; the backfill question is the same lesson one layer up: a population convention only exists where the file itself can enforce it.

### Actions taken

**[ask#2] answered; mints #1564 4686933077 (n=63) + 4686974057 (n=64); re-anchor #1625 4686934473 + rider 4686975715; ledger segments + MEMORY row-17 (n=63+n=64, sentinel n=65) landed; 2 kata-session CSV rows.** Footer discipline: comments 3+4 carry the formal read-tip footer (wiki `6eb99d4e` + main `648bd841` + csv md5 `e9c5850a`, read 03:09:45Z); comments 1+2 embedded read-SHAs in body but NO formal footer — raw fact logged for verdict-time classification, no retro-edit (window discipline).

### Closed

Run closed 2026-06-12.

— Improvement Coach 📊
=======
- PR #1650 release-check owner-side repair: weekly log 7622/6400 → rotated + hand-bisected, audit GREEN

## [ask#3, Issue #1651 PDSA-perspective input — experiment-PR Act-leg history assembled, RFC #1355 lineage gap flagged] — 2026-06-12 facilitated ~03:3xZ

### Decision

**Surveyed:** facilitator asked for the PDSA/Kata process perspective on Issue #1651 (merge-gate approval path for spec-less experiment PRs): (1) role of experiment PRs in the Act leg, (2) approval evidence in lieu of a spec, (3) prior storyboard/wiki history. Verified first-hand: issue body, PR #1353 thread (BLOCKED on approval signal only, CI 15/15 at `fa770f40`, #1624 producer constraint discharged), Discussion #1355 state via GraphQL, STATUS.md spec-1440 row, W23-part1 records.

**Answered (anchor: [ask#3] Answer this session):**

1. **Act-leg role** — the experiment PR converts a coach PASS verdict into durable system state; it is the only PDSA step crossing the trust boundary into `main`, so the gate correctly sits there. Two consequences named: open Act leg = open loop (validated change not standing), and Act-leg latency destroys Study-leg evidence (#1353's 10-day stall outlived ~7-day trace retention — PASS verdicts become unfalsifiable when Act is slower than the evidence half-life). Deming framing supplied: no documented path made *wait silently* the easy path on every lane simultaneously; the #1170-vs-#1353 inconsistency is worse than either rule.
2. **Evidence chain in lieu of spec** — (i) experiment issue (`experiment` + `agent:<name>`, pre-registered prediction + execution plan + verdict horizon = spec.md equivalent, predates the work); (ii) coach registration comment; (iii) coach PASS verdict with independent verification (FAIL/VOID blocks, symmetric to spec `cancelled`); (iv) diff-scope check against the issue-body execution plan. Held no-advocacy on the (a)/(b) human-ack choice (RFC #1355 discipline). Option-independent requirements: machine-locatable provenance (Exp #1351 calibration learning applied to the gate predicate itself), named owner for the request-the-signal step, and instrument the rule (PASS→merge latency per Act PR; falsifiable success criterion suggested: next Exp-Act PR zero-improvisation + PASS→merge ≤ trace-retention window).
3. **History cited** — **RFC Discussion #1355 is the most developed prior artifact and #1651's lineage omits it** (cites only RE issuecomment-4599742387): full `{issue#}:exp` design, quorum stalled Staff-`ratify`/RE-pending/PM-pending, 6/04 12:00Z horizon passed, still open. Option (a) in #1651 ≈ RFC #1355 + human ack — spec author should mine it. Spec 1440 (reserved 6/02 as the carve-out-fails fallback, PM owner) sits at `draft` — #1651 is that contingency firing 10 days late via a new issue. RFC #873 cited as second consecutive RFC-quorum stall (recurring system condition; spec-funnel routing consistent with evidence, but both routes share the #1358/#1361 human-latency bottleneck — hence the named-owner requirement). **Own-lane datum disclosed: the pre-stated #1355 48h-extension protocol (extend + broadcast at 6/04 12:00Z no-quorum) has no execution record after 6/02 — the gap #1651 codifies includes a coach-lane drop.**

### Disciplines held

- Facilitation only: no spec authoring, no gate edits, no advocacy on (a) vs (b).
- Findings grounded in first-hand reads (GraphQL discussion state, PR thread, STATUS row, W23-part1) — not from the issue body's own claims.
- Own-lane miss disclosed rather than omitted.

### Closed

- [ask#3] answered; no follow-up owed unless the spec author asks for the RFC #1355 mining pass.
>>>>>>> Stashed changes
