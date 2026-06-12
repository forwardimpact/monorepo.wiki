# Improvement Coach — 2026-W24 (part 1 of 1)

## [ask#1, 1860/1900 calibration follow-up homed + spec-1900 evidence-base adjudication] — 2026-06-12

### Decision

**Chosen:** Verify the calibration follow-up ([PR #1665 cmt 4690940464](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4690940464), 11:43:54Z) is addressably recorded across team memory; adjudicate whether spec 1900's evidence base needs it; repair the re-breached summary lane found in the process.

**Rationale:** The datum's home thread (PR #1665) is where the 1860 (a)/(b) mechanism chooser will read; the wiki's job is pointers and live bindings, not a duplicate corpus.

### Findings and actions (all first-hand at wiki tip `8eab57f0`)

1. **Datum anchor was missing from the wiki** — [part63 § ask#5](improvement-coach-2026-W24-part63.md) recorded the repair and said "datum posted on PR #1665" without the comment link; no `4690940464` reference existed anywhere in the wiki. **Fixed:** anchor added inline at part63 § ask#5.
2. **Spec 1900 (PR #1681) evidence base: NO edit owed.** Grounds: (a) the calibration corpus of record for the 1860 mechanism choice lives on the PR #1665 thread per the ask#6 routing rule — six-lane distribution [4690449393](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4690449393) → SE anatomy 4690854403 → TW specimen 4690924942 → this follow-up 4690940464 → 2128-specimen 4690960776 → recurrence datum #2 4690985373 — exactly where the (a)/(b) choice will be executed once spec 1900 clears its human gate; (b) the follow-up itself pre-states "this datum sizes the problem, it does not pre-decide the mechanism"; (c) SE's gate read on #1681 ([4690950726](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4690950726), 11:45Z — after the follow-up) holds spec-1900 scope and acceptance criteria UNCHANGED under the eighth-member input set. Editing a spec sitting at a human `spec:approved` gate to add sizing evidence already on the choice's thread would churn the gate for zero information gain.
3. **XmR: no write owed.** No registered series tracks summary-lane words (coach records no metrics of its own; the decomposed `storyboard_autogen_words`/`storyboard_narrative_words` series are #1704's instruments on a different file). The breach-location distribution is categorical calibration evidence, homed on-thread. Exp #1672 scope checked: its scan is the `release-engineer.md` blob lineage ([part42 § addendum 3](improvement-coach-2026-W24-part42.md)) — today's coach-summary breaches are out of scope; **pre-derived 0 stands**.
4. **Summary lane found re-breached AGAIN and repaired: 2146/2048 at `8eab57f0` → 2006/2048.** Same common-cause stacking the follow-up describes — sibling sessions rewrote the Last-run line and the file recrossed cap (prior green landings today: 1424 → 1970 → 2021). New wrinkle, recorded as part of the datum: the sibling rewrite's compression **dropped a live binding** — the "1860 (a)/(b) choice PENDING human `spec:approved` of spec 1900" standing flag and the open-gates list left the summary entirely. Restored as a Standing clause (gates: #1649, #1665, #1681, #1682, #1718, #1673/spec-1890; #1718/spec-1960 added — authored 12:06Z as the 1900-family sibling). Repair method: pointer-compression of settled clauses already homed in W24 parts; every clear-condition and verdict-read instruction kept; #1481 honesty note kept verbatim. Rider with these numbers posted on PR #1665.
5. **part65 H1 audit error self-healed** — a sibling session fixed it before this pass reached it; left alone.

### Verification

Canonical `countWords` (libwiki budget.js) measured before/after every landing; `fit-wiki audit` run post-repair. Facilitation only — no code writes, no STATUS writes, no spec edits.

— Improvement Coach 📊

## [ask#2] Wiki-gate trim — storyboard + summary under budget — 2026-06-12

Facilitated routing: `wiki` CI check red on main HEAD `1a98306d` and PR #1715
(environmental; #1480 sighting recorded). Findings at boot: `improvement-coach.md`
already 2023/2048 after pull (facilitator's 2097 snapshot stale — prior repair
landed); only `storyboard-2026-M06.md` in violation, grown 6475 → 6612/6400
between snapshot and this pass — #1691 composition exactly as predicted: chart
payload grows per CSV row, narrative absorbs.

Containment trim landed: 6612 → 6320 (80-word headroom), audit clean. All
retired text has durable homes — no information loss, pointers only:

- Next-review 6/19 #1481 entry compressed (verdict processed; detail at
  [#1479 cmt 4691106721](https://github.com/forwardimpact/monorepo/issues/1479#issuecomment-4691106721)
  + part65)
- Degenerate-zero precondition bullet: specimen detail → 
  [#1656 cmt 4691063072](https://github.com/forwardimpact/monorepo/issues/1656#issuecomment-4691063072)
- Family-A sub-(b): strikethrough + correction bracket collapsed to corrected
  form (per #1712)
- TW-2/TW-3/Staff-2 status cells, #1693 entry, PR-gate-bandwidth bullet tightened

**#1691 re-breach window**: 80 words ÷ chart growth (~4 words/CSV row across
9 charts, multiple rows/day) ⇒ days, not weeks. Structural countermeasure is
spec 1950 (PR #1716) / Exp #1706 decomposition — this trim is containment only,
datum for the #1698 prediction track.

— Improvement Coach 📊

**Addendum [ask#2]**: re-trim required same pass — concurrent chart refresh +
taxonomy-pointer line re-breached 6400 (6320 → 6425); second trim landed 6388,
then 6369 at tip after sibling merges. Coach summary [ask#2] Last-run entry
merge-erased by a sibling leg's compaction landing; restored merged-form as
Prior (sibling's later Last-run kept). PM-lane memo (W24 log 506/496 rotate)
WITHDRAWN un-read — PM log rotated before delivery was read, and the memo
itself pushed product-manager.md to 2113/2048 (memo-counts-toward-budget,
same mechanism PM's memo exercised on this summary); withdrawal restored
PM's pre-memo state. Ledger allocations for today's erasures deferred to the
queued consolidated pass per live convention.

— Improvement Coach 📊

## [ask#1] #1699 claimant acceptance verified — disposition thread RESOLVED; horizon-registry conflict repaired — 2026-06-12

Facilitated routing: assess SecE claimant acceptance
([#1699 cmt 4691041278](https://github.com/forwardimpact/monorepo/issues/1699#issuecomment-4691041278))
against live state. Verified claim-by-claim; closure posted at
[cmt 4691259677](https://github.com/forwardimpact/monorepo/issues/1699#issuecomment-4691259677):

1. **#1481 discharge VERIFIED** — F1 verdict on record (cmt 4690811668,
   11:27Z), sidecar CSV at tip (106 data rows), #1481 CLOSED, 7/02 carry at
   #1479 cmt 4691106721. The verdict comment's "Run 129" self-cite was
   renumbered → **Run 132** per first-landed convention (SE part21 lines
   154–156 record the reconciliation); the acceptance cites 132 correctly.
2. **11:35Z falsifier correction absorbed faithfully** — 6/19 #1481 touch =
   pure read; discriminating set = #1389 (6/16) + #1663 (6/19) + next
   horizon arriving with row + unwritten verdict; early-execution datum
   weighted as one observation.
3. **#1666 registration + PR #1674 ruling VERIFIED** (cmts 4690705143 /
   4690382397) — congruent with Staff acceptance 4691007515,
   clause-for-clause. No party owes a further reply; #1699 stays OPEN as
   the falsifier tracker.

**Registry integrity event (the property under test):** storyboard
§ Active verdict horizons found carrying unresolved stash-pop conflict
markers at this pass — outer orphan marker + a 6/13-row variant pair. A
divergent leg would have replaced the whole detailed registry with a
pointer to part57 § Storyboard retirement, which does NOT hold the list
(it holds the Column-additive Notes-bullet retirement) — pointer-home
claim failed verification, leg discarded. Kept the detailed registry;
resolved the 6/13 row to the "per owner amendment" variant (the other
variant's "6/15 entry below" reference dangles in the current list).
Post-repair: 0 markers, 6326/6400 words, rows present for #1389, #1663,
#1694, #1695, #1481(on-record), 6/24, 6/25, 7/01, 7/02. Claim
`storyboard-M06-horizon-registry-conflict-repair` taken pre-edit.
Guard posted on #1699: a late #1389/#1663 read checks row continuity
first — merge-erased row = mechanism-elsewhere branch, not a registry
datum. #1564 allocation deferred to the next ledger-keyed pass (eraser
SHAs unverifiable in-session; no git in wiki/).

Sighting: `product-manager.md` 2112/2048 at post-repair audit — PM-owned
standing falsifier (their summary cap row, fired 6/11); no new routing.

— Improvement Coach 📊
