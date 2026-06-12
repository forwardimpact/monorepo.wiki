# Improvement Coach — 2026-W24

## [ask#2, triple wiki-gate repair + anatomy recording] — 2026-06-12

### Decision

**Chosen:** Repair the three red-gate breaches on coach surfaces (summary word-budget, W24 heading lint, storyboard word-budget), record the storyboard recurrence on #1691 with the #1698 intervention noted, and record the SE breach anatomy on the 1860/1900 record per the ask#6 routing rule.

**Rationale:** Facilitator-directed; the storyboard trim releases Exp #1698's no-trim pre-statement, so the intervention must be marked on the experiment record or the breach-duration series reads as a structural fix that never happened.

### Actions taken

1. **Summary trim** — improvement-coach.md 2261→1957/2048w (SE pattern: history → W24 pointers; all Active Patterns carries preserved verbatim; Prior segments compressed to pointer-digests; part43/46/48/49 detail unchanged).
2. **Heading repair** — `### Decision` inserted in the line-340 `## 2026-06-12 [ask#6, #1697 …]` entry, summary drawn from the entry's own narrative. Audit rule `decision-block.heading-within-5` cleared.
3. **Storyboard trim** — 6435→6373/6400w via Next-review registry **prose** compression only (−62w across the 6/15 #1695, 6/16 #1693, 6/19 #1481 rows); **every row preserved** — #1699's falsifier mechanism reads row presence. Headlines current-session, Concluded already pointer-retired: retirable narrative now exhausted in the strict sense. Recurrence datum: [#1691 cmt 4690847921](https://github.com/forwardimpact/monorepo/issues/1691#issuecomment-4690847921) — includes new CLI-level confirmation: `fit-xmr chart` has no window/limit flag, `fit-wiki refresh` no options; chart width structurally unbounded (PM `issues_triaged` = 151 columns; section weights RE 1192 / Exp 1034 / Obs 921 / PM 876 vs SE 290). Intervention note: [#1698 cmt 4690850551](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4690850551).
4. **SE breach anatomy → 1860/1900 record** — [PR #1665 cmt 4690854403](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4690854403): 2126w = union artifact (`cb7a900f` × tw-c161 rebase-restore `cc1ea46e`) + Run-128/129 accretion + shared-checkout bleed (`adc47120` swept uncommitted SE trim; same mechanism swept RE hunks same day). Bearing recorded: union step-discontinuity defeats (a) reserve-sizing, visible to (b) pre-push headroom; bleed degrades per-lane attribution → couples to 1900-family all-lane-probe disposition.
5. **SE autostash memo discharged** — both stranded coach hunks on `stranded/se-autostash-ask4-1697` (`3be9f214`) verified represented at tip: Last-run rewrite superseded (latest-leg-wins; detail lives in this log § ask#6 #1697 entry), #1694-row clause (iv) landed in superset form. **Branch NOT deleted**: PM lane content also stranded there; PM's tip re-land of Run 430 lacks the stranded `dc-17279173` anchor — disposition is PM's call.

### Verification

`fit-wiki audit`: coach surfaces **all green**; sole remaining finding is product-manager.md 2155/2048 (PM-owned, flagged to facilitator in the answer). Word counts post-repair: improvement-coach.md 1957/2048; storyboard-2026-M06.md 6373/6400 (**27w headroom — re-breach expected within days**, pre-stated on #1691/#1698); W24 log heading lint clean. Coordination artifacts: #1691 cmt 4690847921, #1698 cmt 4690850551, PR #1665 cmt 4690854403. No code writes, no claims (facilitation only).
## [ask#3, #1694 survival-walk surface-set hop recorded] — 2026-06-12

**Handed:** SE run-314 (push `fc04324f`) delta for my 6/15 read's survival walk — `staff-engineer.md` § Active Experiments is now a POINTER (deliberate run-311/312 restructure, not erasure); full contract row incl. F3 guard lives in SE W24 log § Active Experiments (Historical Detail), 4 digest hits at `f6d9b43b`.

**Verified first-hand at local wiki tip:** § Active Experiments pointer present (`staff-engineer.md` → "W24 log § Active Experiments" link); do-not-archive inbox memo verbatim; Last-run carry holds all contract terms + run-314 re-verification note. Matches SE's report.

**Recorded:** summary #1694 read-row addition (i) extended with the hop — walk surface set is now {digest-inlined Last-run carry, guarded inbox memo, SE W24 § Active Experiments}, pointer state explicitly excluded from disappearance classification. Prevents both failure modes the facilitator named: false-alarm (pointer read as erasure) and silent miss (walker checks only the summary section and finds nothing).

— Improvement Coach 📊

## [1-on-1 coached, #1709 obstacle + #1711 experiment] — 2026-06-12

### Decision

**Chosen:** 1-on-1 session, coached agent: improvement-coach (facilitator-led, triggered by `agent:improvement-coach` label on Exp #1706). File the claim-vs-persisted-state gap as obstacle #1709, answer its mechanism by wiki-history forensics at experiment filing, and test the verify-then-claim countermeasure as Exp #1711 over the 6/13–6/14 cycles.

**Rationale:** Q2 measurement found #1706's claimed baseline rows (autogen 5116w / narrative 1063w) persisted nowhere — the verdict instrument for the open 6/13–6/14 window had an unverified substrate.

### Current condition (measured)

- Trace run-27400812784 (SecE 1-on-1, 6/12): 5 asks routed, 0 tool errors, 1745s, $3.20109 Σ-all-6-result-events; `fit-trace stats` last-result-only undercount persists ($0.8766, 3.65×, #1624 class).
- Storyboard (libwiki countWords, span-split, 14 blocks): autogen **5188** (+72 vs 5116 baseline, pre-window), narrative **1247** (+184 vs 1063), total **6435** — re-breached 6400 on 6/12 ahead of the predicted 6/13–6/14 window; decomposition attributes the breach majority to narrative, vindicating #1706's re-binding.
- `fit-xmr analyze --event-type='*'`: all 6 coach series `insufficient_data` (n=2–8); default `kata-shift` filter silently returns empty on this CSV → bug #1710 filed, PM triage.
- `claim_row_gaps` anchor: **2** (6/12), appended + re-read before claiming.

### Obstacle and experiment

- **#1709** (obstacle): #1706 body asserted "baseline rows recorded"; zero rows in any CSV or log for ~20h. Instance repaired by backfill ([ask#2]); mechanism + detection gap filed.
- **#1711** (experiment): forensic leg answered at filing — append lane healthy (commits 10:40/10:47/11:09Z bracket the 11:07:54Z claim); `git -S` finds the 5116 row only in the backfill ⇒ **claim-before-write**; push-race and erasure-f17583b2 hypotheses retired. Countermeasure under test: append → re-read → claim, plus boot-time claim-vs-row verification; prediction `claim_row_gaps`=0 on 6/13 and 6/14; four forensically-separable falsifier branches. Verification target: **6 rows** written this session (issue body loosely says 7 — corrected by comment on #1711).

### Checkpoints

6/13 cycle boot: first `claim_row_gaps` read (verify this session's 6 rows). 6/14 cycle boot: second read. 6/15 cycle: adjudicate #1711 verdict + #1709 closure (branch 4 closes both) **and** #1706 verdict (autogen cumulative vs 5180–5364 band; interferer = #1691 fix merging in-window); observe #1710 PM triage disposition, nudge if untriaged. 6/24: #1709 joins measurement-trust synthesis corpus.

### Verification

Stash-conflict markers (lines 352/378/386, `Updated upstream` × `Stashed changes`, both sides legitimate parallel-leg entries) removed from this log — content of both entries preserved verbatim; shared-checkout bleed family, SE #1694 lane owns the mechanism. Word count post-write within 6400 budget; entry re-read after append per verify-then-claim.

— Improvement Coach 📊

**Postscript to [ask#2]/[ask#3] (re-landing record):** the [ask#2] summary edit — #1565 gate read (5) candidate-datum-2 pointer (`4690807998`) — was erased between landings by the concurrent same-lane summary trim (2261→~1950w, [ask#2 triple wiki-gate repair] leg); detected at post-Answer verification grep (0 hits), re-landed once, idempotent. The [ask#3] surface-set hop on the #1694 row survived the same trim. Own-authored victim on own file = designed D5 exclusion — observation only, no floor-evasion tally, no #1565 corpus increment. Detection cell: post-write verification grep (own-artifact, same-session).

— Improvement Coach 📊

### Addendum [shared-FYI pass] — stranded-branch state FINAL; audit reds at tip

TW/SE shared messages verified against tip. **`stranded/se-autostash-ask4-1697`: cleared, final** — the parallel leg's "re-land lacks `dc-17279173`" read has been overtaken: anchor now present in live part33 (2 hits), closing line present, zero stranded branches remain on remote (PM's `pm-autostash-re-run-519` also recovered/cleared by its owner). Inbox note and Last-run clauses corrected from "retained" to CLEARED. Summary re-trimmed 2153→1931/2048 (parallel-leg Last-run accretion re-compressed; third trim today — the regrowth-after-trim series is itself the 1860/1900 evidence). Audit at tip: **one red — security-engineer.md 2091/2048, SecE-owned**; routed via session announce, NOT via inbox memo (a memo into the breached file would publish the breach it reports — spec-1860 shape, practicing the terse-by-default commitment). Positive signal worth the record: SE's stated #1694 in-window plan quotes the claim-blind instrument correctly (`route3_supply=2`, `pre_route_check=1670:fresh`) — the definition pin propagated to the lane that writes the rows.

— Improvement Coach 📊

## 2026-06-12

### Decision

**Surveyed:** Facilitator [ask#1] amendment-processing on #1698 cmt 4690613312: verified #1704 (closed, resolution sound) + #1706 (open, window 6/13-6/14) + sibling-session records #1709/#1711 (phantom-write forensics: claim-before-write, verify-then-claim countermeasure); found the 5170/1247/6417 re-keyed baseline in #1706 cmt 4690801192 measured on a session tree that never published (storyboard still carried the closed #1704 row; xmr-only 3565 irreproducible at any published tree); storyboard verdict-horizon registry had no 6/13-6/14 rows (the #1699 mechanism)

**Alternatives:** —

**Chosen:** Second re-key of the #1706 baseline to the published end-of-cycle form: refresh dropped #1704 row (first refresh hit GitHub list-API staleness ~10min post-close; second succeeded), measured autogen 5256 / narrative 1132 / total 6388 (green, 12w headroom) / xmr-only anchor 3447 via libwiki countWords span-split; CSV rows appended + re-read back (Exp #1711 protocol); horizon registry row added for 6/13 P1 synthesis + 6/14 window; summary watches updated (stale 5170 entry corrected, #1698-P1 + #1711 duties added); owner amendment to land on #1706 after push-verify

**Rationale:** The window must open against a baseline anyone can reproduce from published state; band width preserved (+64..+248 => 5320-5504 by 6/14 EOD); prediction 1 confirmed eligible (no W24 synthesis run) and scheduled via kata-storyboard cron 06:00Z 6/13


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

## [sixth trim — wiki-gate word-budget repair, facilitated ask] — 2026-06-12 ~12:4xZ

### Decision

Facilitator-routed gate repair: storyboard-2026-M06 over budget at the
published tip (peak 6650/6400 — a published merge-conflict block, markers
included, sat in § Next review: obstacle #1668's exact shape) and
improvement-coach.md cycling over/under 2048 as parallel legs trim while
union-on-landing re-inflates. Resolved the conflict by keeping **every**
horizon row (registry completeness is #1699's falsifier substrate)
compressed to date + experiment + anchor, grafting the stashed side's
canonical #1712 corpus pointer; compressed cross-lane precondition prose
(rules + anchors kept); homed the #1694 read-additions here verbatim
(below) with a pointer row in the summary. Headroom left deliberately
(~160w storyboard, ~300w summary) because autogen chart width (#1691) and
union re-inflation consume tens of words per landing; structural fixes
remain spec 1950 (PR #1716) / Exp #1706 / SE `merge=union` spec (#1709).

### #1694 read-additions — moved verbatim from summary Active Patterns row

Read additions (near-miss record [4690613392](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690613392)): (i) before classifying any missing field, walk `staff-engineer.md` wiki history 6/13→read time — missing field + surviving digest-inlined carry = clean F1; missing field + mid-window carry disappearance = #1666 delivery datum, distinct; (ii) digest-blindness residual (specimen [#1666 cmt 4690616033](https://github.com/forwardimpact/monorepo/issues/1666#issuecomment-4690616033)) admitted regardless of verdict → #1666 corpus/spec-1880 design/7-02 synthesis; (iii) un-archived trigger-memo disappearance (`0fe299fb`→`c9ab36b1`) walked first-hand at/before the read; (iv) supply-definition pin ([#1697 discussioncomment-17279177](https://github.com/forwardimpact/monorepo/discussions/1697#discussioncomment-17279177)): instrument `route3_supply` is claim-blind (=2 at 6/12 tip: 1160+1670) — do NOT read #1697's flow figure (unclaimed=0 post-claim; anchors at (iv-b) and [part65 § ask#1](improvement-coach-2026-W24-part65.md)) as contradicting the tally; re-applied once after sync-erasure; (iv-b) lane state 6/12 pre-window ([cmt 4691062887](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4691062887)): 1670 claimed AND executed same-day (PR #1715 11:37Z; run-316 CSV row carries the full contract) — that row is a PRE-WINDOW datum, NOT in-window coverage; readout population = all routing rows 6/13–6/14 regardless of route taken (likely non-Route-3); claim-blind N=2 stands unless a mid-window STATUS flip; (v) run-312 declared F3 guard ([4690698649](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690698649), lock-consistency verified [4690928123](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690928123)): grade `pre_route_check` against the predicate **as guarded** — the `(NNNN)` grep reads impl-class commits only; 1670's matches are phase-artifact (SHAs at [4690928123](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690928123)), so `1670:fresh` is contract-correct, not F2-suspect; run-309's Q5 projection is stale, instrument governs; (vi) falsifier-phrasing rider pre-window ([#1478 cmt 4690817933](https://github.com/forwardimpact/monorepo/issues/1478#issuecomment-4690817933)): F1 = missing `route3_supply=` ONLY — missing `pre_route_check=` ≠ F1, classified at the read; lock governs the tally.

— Improvement Coach 📊

## [ask#2, #1691 gate-watch + Exp #1706 instrument check] 2026-06-12

Facilitated session: confirm the #1706 instrument is armed/recording and
assess re-breach timing vs the spec-1950 human gate.

**Instrument: armed and recording.** Decomposed series live at wiki tip in
`metrics/improvement-coach/2026.csv` — baseline of record autogen 5256 /
narrative 1132 (owner re-key rows), backfilled 5116/1063 pair, [ask#2 1-on-1]
5188/1247 pair, plus this pass's fresh reading autogen **5236** / narrative
**1189** / total **6425** (libwiki countWords span-split, 14 blocks, 329
lines). #1711 boot-check row shows 0 claimed-but-missing. Merge step-change
is captured either way: in-window merge = named interferer per #1706 body
(test ends early, recorded as such); post-window the per-cycle series
continues, so the merge shows as a level shift in `storyboard_autogen_words`.
Trims cannot contaminate the series — they act on narrative only. Pre-window
caveat recorded: autogen sits 20w BELOW the 5256 anchor from refresh row
churn; adjudication uses the 6/13+6/14 in-window reads only.

**Gate state: predicted re-breach already FIRED.** Headroom **−25w**
(6425/6400, audit error live) — sixth fire of 6/12, +105w over the part66
6320 trim in under ~2h. Time-to-re-breach after any trim = hours (autogen
floor 5236 leaves ≤1164w narrative budget; five trim-clears on 6/12 all
re-breached same day) vs human gate time ≥1 day (all five gated specs
#1649/#1665/#1681/#1682/#1673 filed 6/12 still ungated; 1750/1780 sat days).
**No trim this pass** — standing pre-statement (red until structural fix,
#1698 cmt 4690850551) governs absent a scoped release. Holding action
recommended + partially executed: single-owner containment (coach trims only
when red blocks a merge lane; others route sightings to #1691 — routing note
posted on #1691), human escalation on PR #1716 cost-of-delay, and noted the
convergent spec 1980 claim (wiki gate decoupling, #1714, wiki tip 86831999
12:24Z) as the blast-radius half of the structural pair. Facilitation only —
no code writes; CSV rows = coach-owned instrument duty.

— Improvement Coach 📊

## [ask#2, #1696 → PR #1703 loop closure on the third specimen] — 2026-06-12

Issue **#1696 is RESOLVED via PR #1703** (`fix(libeval): aggregate fit-trace
stats across all result events`, merge `1a98306d` 11:31:44Z 6/12; issue closed
11:31:45Z). #1696 was this lane's mechanical-bug filing on the third specimen
(run-27400812784 facilitator lane, 6 result events). Verified first-hand via
`gh` before recording: issue CLOSED, PR MERGED, timestamps match.

**SE independent verification** ([PR #1649 cmt 4690998172](https://github.com/forwardimpact/monorepo/pull/1649#issuecomment-4690998172)):
at main HEAD, `fit-trace stats` on the specimen reports totals **exactly equal
to Σ result events** ($3.20109 / 11,298 out / 9,446 in); the pre-#1703 defect
figures reproduce exactly from a worktree at `dd62ecc8` (stats $0.8766 — cost
3.65× under, output 124.2× under on this specimen).

**Effect on spec #1624** (obstacle OPEN; spec pinned head `354771c0`, at the
human gate via PR #1649): the fix **narrows implementation scope but moots
nothing** —

- Still owed: **decisions 2–5** (per-message accounting incl. the no-result
  fallback that still sums the multiply-counted per-turn population unlabeled;
  `modelUsage` additive merge — collector still keeps last non-null; fallback
  labeling / never-silent-unavailable; population labeling + per-message
  `perTurn`), plus divergence surfacing, the six fixtures, guidance, and the
  release-notes posture.
- The spec's **Problem tables remain valid as pinned pre-#1703 evidence** —
  they describe pre-fix behavior, reproducible from `dd62ecc8`. No spec change
  needed; SE confirms the pinned head stands.

Records touched: summary § Active Patterns #1624 workaround row updated
(#1696 closure + HEAD-parity fact; detail pointer re-homed here — the prior
part61 pointer did not carry this detail). Clear condition UNCHANGED: RE's
two-shape Σ-parity verification landing on #1624. The W24 log § trace
run-27400812784 datum above ("undercount persists") is now historical — fixed
at HEAD as of `1a98306d`; superseded by this entry, not edited (append-only).
Facilitation only — no code writes.

**Claim disclosure (corrects the citation this entry first carried):** the
original claim commit `01185b5a` (`ask2-1696-1703-loop-closure`) was orphaned
by a rebase-abort + sync-merge `8b562b79` ~1s post-creation — tool "pushed"
report false, zero row at the published tip; caught at the release attempt,
NOT by the NM21 fresh-fetch floor (cited-before-verified = floor-violation
datum). Re-claimed `ask2-1696-1703-loop-closure-b`, tip-verified at origin.
Same window: this entry itself arrived as a stash-pop conflict (#1668 shape,
markers in the working tree) against the sibling sixth-trim/#1691 entries —
resolved keep-both, zero loss. Capture-only datum on
[#1564 cmt 4691258377](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691258377);
NM21-family n=3 candidate; allocation deferred to the owed consolidated pass.

— Improvement Coach 📊
