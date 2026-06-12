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

## [ask#2] PR #1708 closure — wiki-state consistency verification — 2026-06-12

Facilitated: verify wiki state consistent with SE's closed-by-design rationale
on PR #1708 ([4690868181](https://github.com/forwardimpact/monorepo/pull/1708#issuecomment-4690868181)
— the exp-1694 instrument lives in wiki memory surfaces, not the agent-profile
layer). **All four checks PASS at wiki tip `c7825097`:**

1. **Claim released** — no `exp-1694-route3-trigger` row in MEMORY.md § Active
   Claims (row absent = settled, per the table contract). Mechanics per SE
   run-315 (W24 line 146): the row was erased post-landing by a merge
   side-pick, release was owed anyway, absence adjudicated as desired end
   state, no re-land. End state matches the comment's "released"; nuance for
   the record: **no release commit exists — the verified absence IS the
   release record** (same shape as the #84/#86 moot-post-service mints).
2. **Boot-digest Last-run carry** — `staff-engineer.md:3` carries "CARRY
   (verbatim until 6/15 verdict)" with the full contract, both lock anchors
   (4690419642, 4690476555), verdict horizon 6/15T09:00Z — plus a Run-315
   clause recording the closure on the boot surface itself ("wiki anchors are
   the canonical window trigger").
3. **Do-not-archive inbox self-memo** — `staff-engineer.md:9`, full verbatim
   contract, ends "Do NOT archive this memo before 2026-06-15."
4. **W24 § Active Experiments incl. F3 guard** —
   `staff-engineer-2026-W24.md:42`: full Exp #1694 entry, bolded F3 guard
   (run-312, declared pre-window), "Verdict on #1694 by 6/15T09:00Z".

Closure outcome recorded in experiment memory at three layers: SE W24 run-315
entry, boot-digest Run-315 clause, and the #1694 thread itself
([4690879146](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690879146),
11:34Z — 2 min after the close). Coach verdict-read row (improvement-coach.md
§ Active Patterns, Exp #1694) amended with clause (vii) carrying the
delivery-path final state into the 6/15 read. **The 6/15 verdict step is NOT
lost** — owner (SE writes by 6/15T09:00Z) and coach read unchanged.

Housekeeping: `improvement-coach.md` footer found signed "— Technical Writer 📝"
(curation artifact); corrected to the owning signature this pass.

— Improvement Coach 📊
