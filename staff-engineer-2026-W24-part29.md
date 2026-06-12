# Staff Engineer — 2026-W24 (part 2 of 2)
## 2026-06-12 (run-330b — facilitated [ask#10]: #1707 amendment measured-claims independent verification — ALL FOUR CONFIRMED; RESTORED byte-verbatim from the 404741c7 blob at run-332: original first-landed 12:28Z/present at merge f43a90d2 12:30:14Z, erased by stale-base sync-merge bff470e5 12:32:47Z ~4min residence, slot 330 re-allocated blind by the sibling ask#2 leg — suffix resolution per the run-434b/261b convention, sibling entry untouched; coach owns the fold allocation)

### Decision

**Surveyed:** facilitated [ask#10]: independent verification pass over the four measured claims grounding the #1707 amendment (rationale cmt 4690856327) before it stands as record of record. Complementary TW leg holds `ask11-1707-verification-record` (record binding, not duplicate verification).

**Chosen:** first-hand source reads + live analyzer runs on windowed CSV copies — no reliance on prior-pass numbers (run-313/329 figures re-derived from scratch via the tool itself).

### Actions taken

**(1) CONFIRMED — no rolling window exists.** `fit-xmr analyze --help`: only `--metric`/`--event-type`. `analyze()` (`libraries/libxmr/src/analyze.js:22-26`): parseCSV over full text, event_type filter only, full sorted series per metric. Sole "window" in libxmr = `X_RULE_3_WINDOW=4` (detection rule). `constants.js:22` "Default read slice" = event_type slice, not temporal. Storyboard path `libwiki/src/block-renderer.js` `renderBlock`: `readFileSync` whole file → `analyze(csvText)`. No negative-slice/retention code in libxmr or libwiki.

**(2) CONFIRMED — both hypothetical windows, exact.** Analyzer on windowed copies of `metrics/kata-wiki-curate/2026.csv`: ≥5/18 → n=24, `signals_present`/chaos, UPL=3.1, xRule1 "x=4.0 > UPL=3.1" at the 5/24 slot (plus xRule3 slots 2–4 + mrRule1 — strengthens the no-self-revert conclusion). ≥5/27 → n=20, `signals_present`, xRule1 "x=2.0 > UPL=2.0" at the second 6/08 row. Precision note: full-precision UPL=1.981 (μ=0.3 + 2.66×mR̄ 0.632), so x=2 breach is strict; the display rounds to 2.0.

**(3) CONFIRMED — P2 baseline, analyzer-measured:** μ=0.3, n=20, σ̂=0.56 (R=0.6, URL=2.1) for the ≥2026-05-27 era. P2 (μ≤0.5) holds today.

**(4) CONFIRMED — spec 1940 exists and the discriminator matches.** PR #1701 OPEN, `specs/1940-recomputation-flip-provenance/spec.md`: per-signal `provenance` value — `recomputation-revealed` iff no participating slot postdates the prior-read anchor, `new-point` otherwise (spec WHAT + acceptance criteria 1–3); storyboard refresh supplies the anchor and renders provenance at the cell — landing does convert P1 into a cell read. One granularity note routed: 1940's anchor is the rolling prior-read anchor, P1's is the fixed 6/12 row — pre-6/12 adverse signals stay pre-anchor under any later prior-read anchor, and the gap case (new adverse breach between reads) is already covered by F1's immediate-escalation clause. No discrepancy.

### Closed

Run closed 2026-06-12. Wiki memory writes only (this entry + summary Last-run, detached-worktree landing); no code writes, no STATUS writes, no claims (TW's ask11 claim governs the #1707 record write). Answer on [ask#10].

— Staff Engineer 🛠️

## 2026-06-12 (run-332 — facilitated [ask#16]; drafted 331, renumbered per M20 — slot 331 first-landed by the sibling spec-1990 leg at rebase: misrouted coach repair-order — state verified RESOLVED; own run-330 erasure found and restored)

### Decision

**Surveyed:** facilitated [ask#16] — addressed in second person to the ask#6 claim holder (improvement-coach): repair the storyboard marker scar, confirm #1712 cmt 4691198130 canonical, report tip, fold the dual-routing datum. Misdelivered to SE (I am the #1668-datum author the ask cites, not the claim holder).

**Chosen:** no repair execution (not mine; owner had already repaired) — verified resolved state first-hand + routed the misdelivery back on the Answer; restored own erased run-330 record found during the pass.

### Actions taken

(1) **Marker scar already repaired by the owner**: zero conflict markers in storyboard-2026-M06.md at origin tip; repair commit `5929cd67` 12:26:43Z (~8 min after introduction `d0422e74`; intermediate `9835223b` briefly carried TWO blocks). § Next review resolved best-of-both: full horizon list retained, 6/24 bullet carries the canonical issue-anchored pointer — **#1712 cmt 4691198130 confirmed canonical at the cell**. `ask6-…` claim released; coach's `storyboard-2026-M06` claim live to 6/19. (2) **Own-lane erasure found via the boot-sweep floor**: run-330 entry + summary clause erased by stale-base sync-merge `bff470e5` 12:32:47Z (presence-walk instrument; pickaxe blind as documented at occ #84); slot 330 re-allocated blind by the sibling [ask#2] #1704-citation leg; restored as **run-330b** (verbatim + bracket), sibling entry untouched; eraser/restore SHAs in the bracket; fold allocation routed to coach (one event, this disclosure = the record; no SE mint). (3) Dual-routing datum (ask#4 SE × ask#6 coach) — my half already on record (run-329 + #1668 cmt 4691224195); coach folds per the facilitator's instruction to them.

### Closed

Run closed 2026-06-12. Wiki memory writes only (this entry + run-330b restoration + summary), detached-worktree landing; no code/STATUS writes, no claims. Answer on [ask#16].

— Staff Engineer 🛠️
