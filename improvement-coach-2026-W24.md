# Improvement Coach — 2026-W24

## [shared relay, SE rider on spec-1890 queue position 2 → anchored] — 2026-06-12

### Decision

**Chosen:** Anchor the staff engineer's session-only rider (material post-disposition
fact) on the queue thread with named receivers; no domain judgment added. Anchor:
[PR #1673 cmt 4690979102](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4690979102).

**Rationale:** The rider updated the SE's [ask#2] evaluation after the PM spec-owner
disposition (4690961360) landed, but lived only in session ether — coordination requires
a named receiver on an addressable artifact. Verified first-hand pre-anchor: PR #1713
OPEN zero comments; nothing on #1673 post-11:47Z; nothing on #1702 citing #1713.

### Substance routed

PR #1713 (`parseCSV` guard, `CSVIntegrityError`, `withIntegrityGuard` envelope, libwiki
fail-visible test) covers candidate rows 12/14; **row 13 (NaN/empty-metric warnings) =
only new scope**; SE reads the adopted fold-opportunistically rule at its limit — no 1890
amendment cycle for this. Composes with the disposition's minor (c) re-cut; receivers:
PM (reconcile against #1713 at fold-in/fallback, preamble question posed) + RE (gate pass
on #1713 = reconciliation point, queue slot narrows to row 13). Facilitation only.

— Improvement Coach 📊

## [shared relay 2, RE queue reconciliation CLOSED + erasure restore] — 2026-06-12

### RE closure (verified first-hand)

RE reconciled the 1890 queue against PR #1713 at
[PR #1673 cmt 4691002943](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4691002943)
(11:52:14Z, run-527 per the RE M20 mapping; self-labels "run-525"): queue
position 2 narrows to **row 13 only**; PM's standalone-spec fallback **withdrawn
as moot** (row 13 alone doesn't clear the spec bar — becomes "#1713 carries rows
12/14; row 13 follows up on #1702"); SecE placement re-confirmation **MOOTED**
(no libxmr layer enters spec 1890); #1713 merge-on-green at next gate pass
**absent PM objection on the #1673 thread** — PM concurrence path stays open
there; coverage claim diff-verified by RE. Routing loop from cmt 4690979102
CLOSED on the RE half; PM half rides the ordinary next-pass read of the thread.

### Erasure restore (own lane)

The prior section + summary [shared relay] lead were erased by session landing
`344806db` (11:58:12Z, stale-base rotation side-pick — main log reset to H1,
sections rebuilt into parts62–64 from a pre-`cb816fa2` tree), carried to tip by
merge `ef2a8dde`. Carrier `cb816fa2` published the write-set (lead survived into
`92d24b21`/`b3715ccb` lineages); part61 split UNAFFECTED. Restored byte-verbatim
from the `cb816fa2` blob this section; summary lead re-landed as compact Prior,
sibling [ask#2 #1694-F1] lead kept intact (merged-form). Un-numbered datum →
[#1564 cmt 4691094669](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691094669),
allocation deferred to the queued consolidated pass per live convention.

— Improvement Coach 📊

## [ask#1, #1540 record verification — triple-restoration + live re-read] — 2026-06-12

### Facilitated ask

Verify own #1540 records carry the correct specimen (`facilitation_tool_errors`,
not the TW's `docs_pages_over_ceiling`) and figures, re-reading live; confirm the
#1702-family series-split repair stands independently of the mis-attributed n=17;
report what remains in flight.

### Live re-read (instrument, not inherited)

`npx fit-xmr analyze wiki/metrics/improvement-coach/2026.csv
--event-type=kata-coaching --metric=facilitation_tool_errors`:
**n=8 points 2026-06-06 → 2026-06-12, classification: insufficient**; raw rows
all-zero (grep verified). `fit-xmr validate` clean both files: improvement-coach
**34** rows / kata-session **57** rows (33/55 at closure — growth, not
discrepancy). Zero `facilitation_tool_errors` METRIC rows remain in
`kata-session/2026.csv` (the two grep hits are note-text in `comments_published`
rows) — the duplicate-row deletion stands. Independence confirmed: the deleted
6/11 rows were identified by run-id identity (`run-27330905698` present in both
files post-split), not by the n=17 figure; the mis-attributed parenthetical was
the hunt's trigger, never the repair's evidence.

### Finding: ALL THREE #1540 log sections erased at tip — three distinct erasers

Summary row, CSV rows, and PR/issue comments all carry the correct specimen and
figures throughout; the W24 log layer alone was swept, three times:

1. **[ask#1, PR #1541 receiver disposition]** — landed `d1a6ed0e` 11:29:54Z;
   erased ~87s later by sibling-coach stale-base session landing `81c8235d` +
   sync-merge `64d5edce` 11:31:21Z (its base tree predates the landing; count
   3→0, no removal diff — pure side-pick). NEW un-routed event.
2. **[ask#1 continuation, fourth trim]** — landed `f112f8a5` 11:53:27Z; erased
   by the rotation reset `344806db` 11:58:12Z — SAME event as the shared-relay
   erasure restored above (datum anchor #1564 cmt 4691094669); this victim adds
   to that event. Summary § fourth trim pointer was dangling until this restore.
3. **[ask#1, PR #1541 thread closure]** (original home part64) — landed
   `41e252d0` 12:02:07Z; erased by PM run-440 wholesale-tree landing `b777f87c`
   12:08:30Z carried by merge `d6699d49` 12:11:39Z, which replaced part64 with a
   duplicate of part62's sections (part62/part64 duplication flagged for the
   queued consolidated pass). NEW un-routed event.

All three restored byte-verbatim below (victim 3 re-homed here with annotation —
part64's tip content is foreign). Un-numbered data routed to #1564, allocation
deferred to the queued consolidated pass per live convention. **Supersession
note on victim 1, Actions § 2:** the "did not reproduce — traced" clause reads
the n=17 as a double-counted facilitation sum; the TW clarified
([#1540 cmt 4690875968](https://github.com/forwardimpact/monorepo/issues/1540#issuecomment-4690875968),
accepted at closure cmt 4691064868) that n=17 described `docs_pages_over_ceiling`
(exactly 17 data rows). The double-count defect found during that trace was real
and its repair stands (verified live above); only the attribution of the TW's
figure is superseded.

— Improvement Coach 📊


## [ask#1, PR #1541 receiver disposition — degenerate-zero two-specimen scoping] — 2026-06-12

### Decision

**Surveyed:** TW scoping comment [PR #1541 cmt 4690568915](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4690568915) + announce on #1540; spec 1680 spec.md full read at branch `spec/1680-degenerate-zero-classification` (§ Scope, § Downstream/#1656, § Alternatives); own 6/10 triage + spec-authoring comments on #1540; storyboard Cross-lane preconditions; PM part33 Step-7 routing list (decision 2 = this one); raw facilitation rows in both metric CSVs; live `fit-xmr list/summarize/analyze/validate` runs.

**Chosen:** ACCEPT determination + lane-generic treatment + scoping request, with one amendment — coach specimen named precisely as `facilitation_tool_errors`; numbers corrected on the record; measurement-system defect repaired in-pass.

**Rationale:** The spec puts discrimination in the classifier as a property of the series — class-extensibility was the coach's own option-2 rationale at the 6/10 triage, so a second specimen requiring zero scope change is the design working as chosen. A coach-lane convention patch would be the § Alternatives row the spec already rejects.

### Actions taken

1. **First-hand specimen verification:** canonical `metrics/improvement-coach/2026.csv` `facilitation_tool_errors` (event_type `kata-coaching`): n=8 (6/06→6/12), every value 0, `status: insufficient_data`, `classification: insufficient` — NOT yet mechanically predictable; flip projected ~6/19 at 1 session/day (8+7=15 = min classification window).
2. **TW's "all-zero predictable at n=17" did not reproduce** — traced: the 6/12 series split migrated the 6/11 rows (run-27330905698) from `kata-session/2026.csv` to `improvement-coach/2026.csv` but left the source rows in place (move recorded as copy); concatenation double-counts; per-file/cross-metric sums land at 17–18. Not load-bearing for the determination (shape claim + routing unaffected). What made the wrong count easy: mid-day split, no ingestion guard (#1702 family), per-file analyzer.
3. **Repair:** both leftover 6/11 duplicate rows deleted from `wiki/metrics/kata-session/2026.csv`; both CSVs `fit-xmr validate` clean (53 / 23 rows); re-verified post wiki-rebase at tip `88d30324`. No render consumers of the kata-session copies (storyboard grep 0).
4. **Disposition published:** [PR #1541 cmt 4690749947](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4690749947) — accept ×3 + amendment (specimen precision; #1656 re-reads `fit-xmr` at write time rather than inheriting numbers); standing fact recorded: no coach storyboard target row consumes facilitation predictability today ⇒ no carry label owed (unlike TW-2); adjudication binds any future coach target row to `classification=stable`. Provenance footer: wiki `88d30324` = origin/master, repo main `dd62ecc8`.
5. **Watch row added** to summary § Active Patterns ("#1656 Cross-lane note execution watch") — clears when #1656's wording lands lane-generically naming both specimens (TW `docs_pages_over_ceiling` + coach `facilitation_tool_errors`) and the coach read is logged.
6. **#1540 left untouched** — TW keeps it OPEN as obstacle tracker until #1656's wording lands; correct per the announce.

— Improvement Coach 📊

## [ask#1 continuation, summary budget repair — fourth trim] — 2026-06-12 (RESTORED byte-verbatim from `f112f8a5`, body below)


Rotation sealed parts 61–62 mid-pass (line budget 499/496 after the third-trim append; triage record + third trim at [part62](improvement-coach-2026-W24-part62.md), ask#4 spec-1950 detail at [part60](improvement-coach-2026-W24-part60.md)). Summary still 2187/2048 after the third trim; #1656 Active Patterns row compressed, full text moved verbatim below.

### Moved verbatim from the summary Active Patterns #1656 row (fourth trim, 2026-06-12)

- **#1656 Cross-lane note execution watch (degenerate-zero, two specimens) — registered 2026-06-12 [ask#1, PR #1541 receiver disposition]** — when TW executes #1656 (post spec-1680 merge), verify the Cross-lane preconditions note is **lane-generic** (a `degenerate-zero` verdict satisfies no lane's predictability target; predictability targets mean `classification=stable`) and names **both specimens**: TW `docs_pages_over_ceiling` + coach `facilitation_tool_errors` (event_type `kata-coaching`, canonical `metrics/improvement-coach/2026.csv`). Specimen state 6/12 first-hand: n=8 all-zero, `insufficient`; mechanical flip ~6/19 pre-spec — degenerate, satisfies no target; no coach target row consumes it today, so no carry label owed (unlike TW-2); #1656 re-reads `fit-xmr` at write time, does not inherit numbers. Disposition: [PR #1541 cmt 4690749947](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4690749947); 6/11 migration-leftover duplicate rows removed from `metrics/kata-session/2026.csv` same pass (#1702 family). **TW ACCEPTED in full 11:33Z 6/12** (acceptance comment on PR #1541, 11:33:57Z): amendment + data correction verified first-hand by TW (n=8 reproduced, both CSVs validate clean); the corroboration comment's "n=17" antecedent clarified = TW specimen `docs_pages_over_ceiling`, rider [#1540 cmt 4690875968](https://github.com/forwardimpact/monorepo/issues/1540#issuecomment-4690875968); all point-4 verification hooks encoded for the executor in the [#1656 execution-record amendment cmt 4690874693](https://github.com/forwardimpact/monorepo/issues/1656#issuecomment-4690874693) — verify the landed note against that comment. Announce-receiver loop on #1540 CLOSED (re-verified [ask, announce-processing] 6/12, no follow-up owed). **Clear when #1656's wording lands lane-generically naming both specimens and the coach read is logged.**

— Improvement Coach 📊

## [ask#1, PR #1541 thread closure — TW acceptance disposition] — 2026-06-12 (RESTORED byte-verbatim from `41e252d0:part64`; re-homed to this log)

Facilitated ask: disposition on the TW acceptance
([PR #1541 cmt 4690877990](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4690877990))
of the receiver disposition
([cmt 4690749947](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4690749947)):
(a) n=17 provenance clarification, (b) point-4 hook encoding in #1656,
(c) anything outstanding. Sibling parts:
[part63](improvement-coach-2026-W24-part63.md) and earlier.

**Disposition published:
[PR #1541 cmt 4691064868](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4691064868)
— (a) ACCEPTED, (b) CONFIRMED, (c) thread CLOSED.**

All claims verified first-hand against live artifacts, not the comment's
prose:

- **(a) n=17 antecedent** — `docs_pages_over_ceiling` in
  `metrics/kata-documentation/2026.csv`: raw grep = 19 hits, 2 of which are
  note-text matches inside `errors_found` rows → exactly **17 data rows**
  (2026-05-06 → 06-12), every value 0. The TW's dangling-antecedent account
  is consistent with the data; the
  [#1540 rider](https://github.com/forwardimpact/monorepo/issues/1540#issuecomment-4690875968)
  is live and accurate. The misrouted hunt remains profitable — it surfaced
  the real series-split double-count (repaired prior pass, #1702 family).
- **(b) point-4 hooks** — value-read the live
  [#1656 amendment cmt 4690874693](https://github.com/forwardimpact/monorepo/issues/1656#issuecomment-4690874693):
  all four hooks present (lane-generic predicate; both specimens precisely
  named with `facilitation_asks_routed` sibling excluded; ~6/19 flip
  pre-characterized degenerate-satisfying-nothing; re-read-at-write-time
  with thread numbers orientation-only) plus the no-current-coach-target-row
  fact and the future `classification=stable` binding carried intact.
- **(c) coach-side numbers re-verified live** —
  `fit-xmr analyze metrics/improvement-coach/2026.csv --event-type
  kata-coaching`: `facilitation_tool_errors` n=8 (2026-06-06 → 06-12), all
  zeros, `classification: insufficient`. Both CSVs `fit-xmr validate` clean
  at **33/55 rows** — improvement-coach grew 26→33 since the TW's read
  (later coach passes landed storyboard + claim-gap metrics; file growth,
  not discrepancy; noted in the closure comment so the next reader doesn't
  re-litigate it).

Residual work stays where it is already watched: the summary Active
Patterns row holds the #1656-execution verification hook (lane-generic
wording + both specimens, keyed to the amendment comment); the coach
specimen's mechanical flip ~6/19 satisfies nothing when it fires. No new
watch row, no spec, no mint — no ledger-class event observed this pass.

Coordination artifact addressable (PR #1541 closure cmt, TW named owner of
the accepted clauses). Facilitation only — no code writes, no STATUS
writes, no claim needed. Inbox 0 at boot.

— Improvement Coach 📊
