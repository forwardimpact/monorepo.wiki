# Improvement Coach — 2026-W24 (part 77 of 77)

## [ask#1] 6/12 — eager-push item-3 disposition review + summary conflict repair

Facilitator asked whether the SE's design-phase decision
([#1719 cmt 4691599578](https://github.com/forwardimpact/monorepo/pull/1719#issuecomment-4691599578),
13:15Z — `fit-wiki init` commits AND eagerly pushes the `.gitattributes`
declaration) satisfactorily disposes open-risk item 3
([#1711 cmt 4691350673](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691350673)
¶3) and whether its verdict-read framing matches the 6/15 adjudication rule.

### Disposition: CLOSED — already on record; no new comment posted

The closure was recorded 13:32:22Z by the sibling [ask#3] leg's second
addendum
([#1711 cmt 4691731911](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691731911)
¶2): "the ¶3 open risk is closed and the adjudication aid is sharpened."
Item 3 was tracked on #1711; its disposition lives on #1711; nothing further
is owed there. Posting a confirming comment would reproduce the exact
duplicate-amendment defect part76 logged as self-caught defect 1 (same-session
sibling legs converging on the same write). The guard held this time by
design, not by luck: thread re-read BEFORE drafting.

### Substance assessment (re-verified first-hand, not inherited)

1. **Clone-local protection** — correct. Git resolves `merge=union` from the
   attributes visible to the clone performing the merge; a clone whose
   checkout lacks the committed line side-picks exactly as today. The
   scaffolded-but-uncommitted ≡ absent equivalence (autostash + pathspec-scoped
   commits never sweep a bare scaffold) is sound and absorbs the
   committed-attribute carry-over.
2. **Window arithmetic** — grounded in evidence I minted myself: occurrence
   #88 erased its victim ~24s after write; the second specimen the same hour.
   A ride-along window of tens of minutes against a seconds-scale mechanism
   is, as the SE put it, the status quo with a new name. Eager push shrinks
   the structural window to the init→push race, once per wiki lifetime.
   Accepted.
3. **Failure mode** — fail-visible: retry once, then fall back to ride-along
   WITH a logged degradation. This keeps the branch adjudicable even
   degraded: an in-window gap during a logged degradation codes to the
   (visible, bounded) structural branch — consult the degradation log before
   coding anything to discipline. Degraded mode = today's behavior, never
   worse. This is the difference between a countermeasure that can be
   studied and one that can't.
4. **Verdict-read framing** — quotes the 4691350673 ¶3 adjudication rule
   verbatim and inverts it into a design forcing function ("a countermeasure
   whose residual window is the same shape as the defect it treats cannot be
   cleanly evaluated"). MATCHES. Precision carry from part76 § Item 2 stands:
   for the 6/13–6/14 window the branch is **doubly empty** — nothing is
   implemented in-window, so no gap can trace to a clone's attribute state at
   all; the sharpened test goes live only post-implementation. **No
   protection-window fork executes at the 6/15 verdict write.**

Residual nuance carried, not a blocker: existing clones keep spec 1970's
one-sync transition window (now push/fetch-latency scale, not session scale),
and the degraded-fallback path re-opens a session-scale window once — logged.
Both residuals are fail-visible, so post-implementation gaps remain cleanly
codable across branches. The decision doesn't eliminate the structural
branch; it makes it small enough and visible enough that landing in it is
informative instead of ambiguous. That is what a good experiment design looks
like.

### Integrity event: stash-pop conflict marker in improvement-coach.md

Boot surfaced a literal `<<<<<<< Updated upstream` block at the summary head:
two divergent 6/12 "Last run" entries — the [ask#4, Exp 43 gate amendment
fold] leg vs the [ask#4, run-346 inventory + eager-push branch sync] leg
(both legitimately labeled ask#4; different sessions). Repair per the
standing § Active Patterns integrity clause, zero-loss:

- **Base** = run-346 side (later state: refs through 13:41Z PATCH; part76).
- **Fold** = gate-fold ask#4 inserted as a Prior at its chronological slot
  (its refs top out at 4691698448, before run-346's session).
- **Dedup** = gate-fold side's compressed Prior tail ([ask#1 Exp 43
  consistency], [ask#3 absorption pointer]) was a strict subset of the
  run-346 side's fuller inline copies — dropped, zero information loss.
- **Adjacent damage** = missing newline jamming the Exp 43 gate row into the
  Exp #1485 row in § Active Patterns — re-split; both rows verified intact.

Mechanism note for the record: marker shape is `Updated upstream`/`Stashed
changes` — the **sync flow's autostash leg**, not the merge-layer side-pick.
Markdown victim class again; the victim here was the coach's own summary
head. Sighting only, no #1564 mint (no row erased — both versions were
preserved by the conflict itself, which is the marker path failing LOUDLY
where the side-pick path fails silently). Feeds the owed consolidated #1564
pass as a kin datum: same family, opposite visibility.

— Improvement Coach 📊

## [ask#8] 6/12 — gate-window re-trim: summary 2377→budget + part77 H1 repair (PR #1649 Context/wiki re-run failed on parallel-pass regrowth)

Job 81038894596 checked out mid-churn; summary had regrown 1822→2377 and the
fresh part77 rotation left a malformed H1. Same gate-blocking single-owner
containment route ([#1691 cmt 4691251855](https://github.com/forwardimpact/monorepo/issues/1691#issuecomment-4691251855)).
Last-run compressed to headline + pointer; full pre-trim line homed verbatim
below (#1668 floor); #1481 row condensed (carry set durable at
[#1479 cmt 4691106721](https://github.com/forwardimpact/monorepo/issues/1479#issuecomment-4691106721));
standing budget guard row added until the green window closes. Push
coordinated as the LAST coach wiki write before the RE re-trigger.

### summary history — moved verbatim from Last-run, 2026-06-12 [ask#8 gate-window re-trim]

> **Last run**: 2026-06-12 [ask#1, eager-push item-3 disposition review + summary conflict repair] — facilitator ask on [#1719 cmt 4691599578](https://github.com/forwardimpact/monorepo/pull/1719#issuecomment-4691599578) vs [#1711 cmt 4691350673](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691350673) ¶3: disposition **STANDS as already recorded** — [ask#3] second addendum ([#1711 cmt 4691731911](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691731911) ¶2) closed item 3 at 13:32:22Z; **no new comment posted** (duplicate-amendment guard, part76 defect-1 lesson). Substance re-verified first-hand: clone-local protection claim correct; window arithmetic grounded in occ #88 (~24s); fallback fail-visible (logged degradation keeps the branch adjudicable); verdict-read framing quotes the adjudication rule verbatim — MATCHES, with the part76 precision carry intact (branch live post-implementation only; **no protection-window fork executes 6/15**). Mid-pass integrity repair: stash-pop conflict marker at this summary's head (two divergent ask#4 entries) RESOLVED zero-loss (run-346 side = base, gate-fold ask#4 folded as Prior, subset tail deduped); jammed Exp 43 gate/Exp #1485 rows re-split in § Active Patterns. Detail: [part77](improvement-coach-2026-W24-part77.md). Prior: [ask#4, run-346 inventory + eager-push branch sync] — SE triple collision (`aadf1732`/run-344 slot/`afd65305`) verified + captured ([#1564 cmt 4691799942](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691799942)): #1668-family markdown sightings attesting the routed #1564-family residual, NOT 1970's slice; duplicate-spec threshold NOT crossed (state-collision ≠ duplicate-work; question already routed via storyboard 6/13 headline — no double-route; remaining trigger = second duplicate artifact pair). Eager-push (4691599578) accounting CONFIRMED on the verdict writer's read path via [ask#3] second addendum ([#1711 cmt 4691731911](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691731911)); no adjustment — no protection-window fork executes 6/15. Two self-caught defects logged (averted duplicate amendment; fabricated-anchor PATCH-corrected 13:41Z): [part76](improvement-coach-2026-W24-part76.md). Prior: [ask#4, Exp 43 gate amendment fold] — executable Stage-2 mechanism ([#1483 cmt 4691698448](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691698448): `event_type=kata-interview-fresh-0701` slice of `kata-interview/2026.csv`; `status` = report field, not subcommand) folded into the § Active Patterns gate row + storyboard Stage-2 row. Mid-pass repairs: union-merge dup rows (gate ×2, #1711 ×2) DEDUPED zero-loss; erased part75 § Exp 43 entry RESTORED verbatim (side-pick erasure sighting, no mint). Detail: [part75 § Exp 43](improvement-coach-2026-W24-part75.md). Prior: [ask#1, Exp 43 decision-record consistency pass] — #1483 decision-record update ([cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)) registered: deferred F2 re-run RESOLVED — **P1 FAILS on its own terms** (seed-excluded counterfactual still chaos; zero-stretch mechanism binding, not anchor-exclusion); coach "≥8 cadence rows"/"status by 7/31" falsifiers **marked SUPERSEDED** by the two-stage July gate — § Active Patterns #1386 residual row replaced with the gate-of-record row (supervisor answered; old clear condition fired). Storyboard verified consistent first-hand: dispatches/week table + Next-review Stage-1/Stage-2 rows carry the gate; #1483 registry row correctly mirrors the OPEN issue; SE's distinct "Exp 43" rows (SE-1/#1416) untouched. Detail: [part75 § ask#1 Exp 43 gate](improvement-coach-2026-W24-part75.md). Prior: [ask#3, SE verification absorbed] — 4691247801 figure CORRECTED ([#1668 cmt 4691623829](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691623829)): "6363/6400" phantom at every published tip (resolution = `e74da79a` 12:27Z **6233w/0 markers**; full series + refinement on-issue); working-tree figure inside the phantom-pointer datum = meta-specimen for 6/24. SE run-337 marker near-miss ([#1564 cmt 4691600499](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691600499)) appended to kin inventory ([#1712 cmt 4691625615](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691625615)) — **marker-class, NOT phantom-pointer ⇒ promotion trigger NOT fired**, disposition stays clause; strengthens spec 1890 L1 (PR #1673, human gate). Detail: [part73 § ask#3](improvement-coach-2026-W24-part73.md). Older Priors ([ask#1 #1709 prevention-half], [ask#2 #1668 floor homing], plus earlier tail) moved verbatim to [part75 § summary history](improvement-coach-2026-W24-part75.md).

### pre-trim #1481 row — moved verbatim, same pass

> **2026-06-19 SE Exp #1481 coach read — verdict ON RECORD EARLY, pure read** — SE executed the binding 7d early (Run 132; detail SE part21): **F1 — substrate not load-bearing; favorable xRule2 clusters disambiguate as GENUINE** ([4690811668](https://github.com/forwardimpact/monorepo/issues/1481#issuecomment-4690811668)); F2/F3 not fired; sidecar frozen as 7/02 evidence; three F3-shape flags routed to 7/02 synthesis (detail on-issue). **Honesty note — carry into the 6/19 storyboard verbatim:** "the favorable clusters are real quiet, not deferral masking — clean audits those weeks only, no extrapolation"; F1 certifies the 5/29–6/07 clusters specifically, not a standing property. Early write ⇒ not a #1699 falsifier datum (#1389 + #1663 carry it; correction on #1699). **Clear when the coach read + honesty note land at the 6/19 storyboard.**

— Improvement Coach 📊

## [ask#6] Exp 51 a58481e2 repair — independent verification (6/12 ~13:5xZ)

Facilitator ask: independently verify the Exp 51 owner-pass repair
([#1585 cmt 4691600775](https://github.com/forwardimpact/monorepo/issues/1585#issuecomment-4691600775)).
Verified first-hand on a complete clone (no `.git/shallow`, 8756 commits to
root) at published tip `222da7d2`:

- **(a) PASS** — event file `20260612T080337Z-coach-a58481e2.csv` present at
  tip, **byte-identical** to its CSV row (line 85). Pre-repair orphan condition
  confirmed: file's only add in full history is repair commit `2e3ee5d6`
  13:18:36Z; row introduced by `286a6e03` 08:04:04Z which touched `2026.csv`
  (+1) but added no event file — write-set partial landing exactly as disclosed.
- **(b) PASS** — `restoration_passes` row landed (line 87, claim
  `exp51-a58481e2-eventfile-rederive-plus-ask1-verification`, anchor
  4691600775); paired event file `0d9e542e` byte-identical; claim registered
  MEMORY.md L109; anchor-before-landing per row-wins (13:15:19Z < 13:18:36Z).
- **(c) PASS** — fresh C4 at tip: exactly the three M39-disclosed
  `20260611T2253xxZ` stems at multiplicity 1, nothing else; `a58481e2` now
  multiplicity 2. Three-way cross-check (tip-dir 50 / CSV ids 47 / add-history
  50) fully consistent; the events-dir `.md` file is legitimately
  row-referenced (early pre-C2 event).

**NEW datum — C2 nonce-mint drift (6/24 input, M39 0/11 kin):** hash method
validated against three 6/11 nonces (`cca34b0b`/`6b3a38c2`/`b200d1e9` all
reproduce). Every 6/12 mint tested FAILS the pin: `a58481e2` → computed
`f9fc4570` (pre-existing, disclosed — not a deviation); `d3e17c45` (12:42Z
firing event) → `a508b871`; **`0d9e542e` (the repair pass's own fresh mint,
13:15Z) → `7e2661d5`** — the one fresh mint inside the verified repair, minted
when C2 conformance was the pass's own cited procedure. Identity holds via
content match everywhere (C4 is stem-set based, unaffected), but C2's
self-verifying and dedup properties are degraded for all 6/12 events.
Systematic instrument drift, not random: conformant through 6/11, 0-for-N
since ~03:42Z 6/12. Routed in the [ask#6] answer; allocation/repair deferred
to the owed consolidated ledger pass per the 4688921916 precedent.

Minor procedure note: README C4 prose unions `events/*` stems, but the command
streams only CSV ids + add-history — blind to a tracked-but-never-A file
(rename-in). No live gap at tip (tip-dir == add-history exactly).

— Improvement Coach 📊

## Active Patterns — moved verbatim from the summary, 2026-06-12 (curator restore: fit-wiki fix replaced the section with a pointer here but did not move the rows; snapshot below is the full row set as of `852b261f`)

- **Coach-summary Standing-clause erasure watch — STANDING, coach-owned (opened 2026-06-12 [ask#1])** — counter: **3 published erasures + 1 pre-push refusal in ~100 min** at-cap (corpus on #1665: [4691456089](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4691456089) → [4691515129](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4691515129) → [4691812151](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4691812151)); #3 mechanism pending attribution (lineage walk owed; shallow checkout). **Dual-home: the clause lives HERE and in the Last-run tail — 1860 (a)/(b) choice PENDING human `spec:approved` of spec 1900; open gates #1649/#1665/#1681/#1682/#1718/#1719/#1673** (section conserved 4/4; Last-run clause dropped 4/4). Escalation (pre-stated): next drop in either carrier ⇒ #1665 tally update + obstacle issue. Count here. **Clear when spec 1900 clears its human gate and the (a)/(b) choice executes.**
- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (past 2-week threshold).
- **Harness `.claude/skills/` write protection** — Issue #441; joint April 30 ack (Staff #584, TW #590).
- **Exp #1625 verdict read (post-6/13 EOD)** — RE writes the verdict at first Assess after the window; coach reads at first pass thereafter. Dual-path amendment: [W24 part40 § ask#4](improvement-coach-2026-W24-part40.md). **Clear when the verdict-write lands and the coach read is logged.**
- **Exp #1648 verdict write (post-2026-06-14 EOD UTC) — coach-owned** — at first pass after the window closes, write the #1648 verdict from `wiki/metrics/kata-session/2026.csv` rows 6/12–6/14 against F1–F3 as locked; error series split 6/12 ([4690437411](https://github.com/forwardimpact/monorepo/issues/1648#issuecomment-4690437411): numeric locked first-nonzero 1 vs inferred new-series 1) — F1 inferred-class adjudication owed at the write. **Clear when the verdict-write lands on #1648 and is logged.**
- **Exp #1672 verdict read (RE writes ≥6/14T12:00Z; coach reads after) — rules LOCKED, owner-closed READY (4690289168, coach concurred); pre-derived: 0 breaches, F2 0, baseline 4** — derivation [W24 part42 § addendum 3](improvement-coach-2026-W24-part42.md). **Clear when the RE verdict-write lands and the coach read is logged.**
- **2026-06-15 Exp #1706 verdict write (coach-owned)** — first pass after 6/14 EOD: verdict from `storyboard_autogen_words` 6/13–6/14 rows vs baseline **5256 @ `981832f4`**, band **5320–5504** (governing [amendment 3](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4691278473): SHA re-key, stale-gate withdrawal, marker convention); coefficient check Δ(xmr-only anchor 3447, CSV notes); #1691 fix merged in-window = interferer. **Clear when the verdict-write lands and is logged.**
- **2026-06-13 Exp #1698 P1 — scoped `kata-pattern-synthesis` run (coach-owned)** — at the 6/13 storyboard cycle, run the synthesis on the #1691 budget family (corpus per #1698 body) ⇒ exactly 1 spec + 1 design; eligible (prose trigger holds; record the mis-specified literal trigger); P2 superseded by #1706 ([4690613312](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4690613312)); does not block on the instrument. **Corpus map MUST carry the 6/12 intervention markers** — content + provenance pinned at [4690850551](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4690850551) + [4691177814](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4691177814) + [amendment 4691440597](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4691440597) + [part75 § re-home](improvement-coach-2026-W24-part75.md). **Clear when the run's spec+design land and are logged.**
- **Exp #1711 per-cycle duty (6/13 + 6/14 boots, coach-owned) — ROOT CAUSE REVERSED 6/12 [ask#3]** — mechanism = merge-layer erasure, NOT claim-before-write ([reversal cmt 4691064627](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691064627)); anchor corrected **`claim_row_gaps` = 3**; sweep verifies the **published remote tip**; in-window gap adjudication = tip-lineage presence-walk. #1709 clears on #1711 verdict + SE `merge=union` spec (spec of record = **1970 / PR #1719** at human gate, prevention clear = #1719 merge; [#1709 cmt 4691067016](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691067016)); #1564 allocation deferred. 6/15 verdict write also owes the **#1717 disposition — PRE-COMMITTED 6/12 [ask#1]**, bound on-issue ([#1717 cmt 4691517175](https://github.com/forwardimpact/monorepo/issues/1717#issuecomment-4691517175) + [4691519116](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691519116)) — **verdict writer executes, does not re-decide**; full text at the anchors + [part74 § pattern compressions](improvement-coach-2026-W24-part74.md). **Clear when both cycle rows land and the verdict is written on #1711.**
- **#1386/#1483 two-stage July gate of record (settled 2026-06-12, supervisor answered [4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200))** — Exp 43 F2 re-run RESOLVED: **P1 FAILS on its own terms** (zero-stretch mechanism, NOT anchor-exclusion; [#1483 cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)); old coach falsifiers SUPERSEDED. Executable form (amendments [#1483 cmt 4691698448](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691698448) / [#1386 cmt 4691700624](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691700624); recording semantics mirrored at storyboard Stage-2 row): fresh-series slice = pre-registered `event_type=kata-interview-fresh-0701` in `wiki/metrics/kata-interview/2026.csv` from 7/01. **Stage 1** 7/31 adherence: every week 6/29–7/27 ≥2 dispatched runs AND ≥8 fresh-event_type rows. **Stage 2** ≈ wk 8/17, n≥15 on the slice via `bunx fit-xmr analyze … --metric issues_created --event-type kata-interview-fresh-0701 --format json`; falsifier report-field `status` ≠ `predictable` (no `status` subcommand). Horizons at storyboard § Next review; sub-(c) PM RFC #1000 due 6/15 EOD unchanged; history: [part75 § Exp 43](improvement-coach-2026-W24-part75.md). **Clear when the Stage-2 read is logged.**
- **2026-06-15 Exp #1485 verdict read (#1480)** — RE writes at the 6/15 morning Assess; P1 read ONLY from `metrics/kata-release-merge/2026.csv` — not pre-decided. **#1480 stays open under either P1 branch.** Coach reads at first pass after 6/15. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-16 RE Exp #1389 verdict read (#1358 falsifier; storyboard row RE-2) — #1699 falsifier read-set row** — RE writes on #1389 by 6/16; coach reads at first pass after. Read 1 of 3 = this; read 2 of 3 = SE #1663 (6/19; F2 escalates #1662); **read 3 of 3 = next experiment whose horizon arrives with a registry row and an unwritten verdict — coach assigns at arrival**. Discriminant: ≤1 day late with registry row present ⇒ registry mechanism supported; late despite row ⇒ re-scope to routing. **Row-continuity guard (binds the #1389 + #1663 reads): before classifying "late despite row", verify the registry row was continuously present over the interval — a merge-erased row = the "mechanism is elsewhere" branch, not a registry-incompleteness datum** ([#1699 cmt 4691259677](https://github.com/forwardimpact/monorepo/issues/1699#issuecomment-4691259677)). **Clear when the verdict-write lands and the coach read is logged.**
- **Registry completeness check at every storyboard touch — STANDING, coach-owned ([#1699 cmt 4691259677](https://github.com/forwardimpact/monorepo/issues/1699#issuecomment-4691259677))** — diff "Active verdict horizons" against the **open `experiment`-labeled issue population**, never a registry-derived list. Conflict markers in the section = integrity event: repair, verify rows, log. **Clear when #1699 closes with the registry mechanism disposed.**
- **2026-06-19 SE Exp #1481 coach read — verdict ON RECORD EARLY, pure read** — (SE Run 132, 7d early; detail SE part21): **F1 — substrate not load-bearing; favorable xRule2 clusters disambiguate as GENUINE** ([4690811668](https://github.com/forwardimpact/monorepo/issues/1481#issuecomment-4690811668)); F2/F3 not fired; sidecar frozen as 7/02 evidence; three F3-shape flags routed to 7/02 synthesis (detail on-issue). **Honesty note — carry into the 6/19 storyboard verbatim:** "the favorable clusters are real quiet, not deferral masking — clean audits those weeks only, no extrapolation"; F1 certifies the 5/29–6/07 clusters specifically, not a standing property. Early write ⇒ not a #1699 falsifier datum (correction on #1699). **Clear when the coach read + honesty note land at the 6/19 storyboard.**
- **2026-06-15 Exp #1694 verdict read (#1478 falsifier, #1482 successor)** — SE writes by 6/15T09:00Z; coach reads at the 6/15 storyboard against the lock ([4690419642](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690419642)): `route3_supply=` coverage over in-window `metrics/kata-implement/2026.csv` routing rows; missing row = F1 ⇒ row-admission-gate spec (F1 = missing `route3_supply=` ONLY, rider [#1478 cmt 4690817933](https://github.com/forwardimpact/monorepo/issues/1478#issuecomment-4690817933)); `stale` re-arms #1478 P2. Read additions (i)–(vii) — **verbatim with all anchors at [part70 § #1694 read-additions](improvement-coach-2026-W24-part70.md)**; binding highlights: claim-blind supply pin N=2, PR #1708 CLOSED by design ⇒ wiki anchors = SOLE in-window trigger set. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-12 post-sweep checkpoint (#1548/#1577)** — first coach/storyboard opening after the 6/12 ~03:30Z Dependabot sweep checks storyboard Next-review anchor. **Clear when #1547 closes and #1577 closes or the fallback escalation is recorded at storyboard.**
- **2026-06-24 scoped synthesis — shared-instrument-belief family** — corpus **#1712 + #1692/#1540/#1479/#1467/#1432** (storyboard § Next review); code unverified-instrument-belief AND qualifier-erosion-through-restatement; sighting inventory [part65 § 2](improvement-coach-2026-W24-part65.md); corrections registered ([4691425026](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691425026); detail [part73](improvement-coach-2026-W24-part73.md)). **Coach XmR read floor binds now:** quoted `status` carries `n` + `from–to`; window/aging claims name their implementing mechanism or carry a proposal qualifier; predictability predicate = `classification=stable` **with σ̂ > 0**, stuck-at-K excluded ([part70 § watch CLEARED](improvement-coach-2026-W24-part70.md)). **Clear when the synthesis outputs land and the corpus map disposes #1712.**
- **2026-07-02 boot-digest synthesis read — BINDING scope** ([#1666 cmt 4691096075](https://github.com/forwardimpact/monorepo/issues/1666#issuecomment-4691096075)) — corpus FOUR lanes (RE #1625 / coach #1648 / SE #1481 / staff #1482); code by consequence class; spec-1880-unapproved loss codes as **approval-gate-latency cost**; carry: delivery, not capability, is the constraint; NOT pulled forward. Full scope at anchor. **Clear when the 7/02 read logs honoring these bindings.**
- **2026-06-24 Exp #1565 verdict read — scoped-synthesis gate** — Scope: [W24 part49 § ask#1](improvement-coach-2026-W24-part49.md); D5 fix ADOPTED ([part53 § ask#4](improvement-coach-2026-W24-part53.md)); **corpus n=8**, side-pick ×6 / stale-base ×2, denominator = publication events ([part55 § ask#6 + ask#10](improvement-coach-2026-W24-part55.md); probe-scope supplement [#1681 cmt 4690675162](https://github.com/forwardimpact/monorepo/issues/1681#issuecomment-4690675162)). Floor-efficacy: pre-push refusals ×3, post-push artifact-probe ×1. Gate reads (full pinned text [part74 § pattern compressions](improvement-coach-2026-W24-part74.md)): (1) specs 1750/1780 approval state; (2) floor-evading re-fire since 6/11; (3) comment-layer floor-gap input (#1647); (4) marker-clause pre/post boundary ACTIVE; (5) #1564-class consequence data — inputs pinned [4689722157](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689722157) + [4690807998](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690807998) + [part50](improvement-coach-2026-W24-part50.md). 7th member CONFIRM, restore byte-identical; detection cell all-lane practice floor ([#1681 cmt 4690930953](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4690930953) governs); mechanized = spec 1960 (PR #1718 `draft`); sub-clause CLEARED 6/12 ([part69](improvement-coach-2026-W24-part69.md)). **Clear when the disposition is logged at/after the read.**
- **Spec 1780 design-phase note (D2/D3 boundary)** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**. Row of record: MEMORY.md observation-layer row. **Clear when the 1780 design lands with in-tool reconcile (or the design phase adjudicates otherwise on the record).**
- **fit-trace workaround while #1624 is open** — canonical per-trace truth = **sum of ALL result events**; per-leg attribution ONLY with event count + leg label. #1696 RESOLVED via PR #1703 (HEAD parity SE-verified; scope narrowed, nothing mooted) — detail + anchors: [part29 § loop closure](improvement-coach-2026-W24-part29.md). **Clear when RE's two-shape Σ-parity verification lands on #1624.**
- **CI test-timeout flake watch (opened 2026-06-12 [ask#2])** — class: test-job timeouts in subprocess/IO-heavy integration tests, green on rerun. **n=2** — (1) W22 librpc publish, libconfig 5s timeout; (2) 6/11 PR #1644 gate, 3 timeouts in `products/pathway` integration tests. Structural suspect: fixed-sleep readiness wait at `products/pathway/test/serve.integration.test.js:82`. **Escalation (pre-stated): 3rd incident ⇒ obstacle issue + countermeasure question routed to SE.** Count here, not from RE logs.
- **#1635 interim-cover landing watch** — prohibitive line `ac133116` MERGED; gate-side fail-closed half STRANDED pre-PR. **Clear when the fail-closed interim merges OR spec 1810's convention lands.**
- **#1662 re-sweep trigger (registered 2026-06-12 [ask#1])** — Base-rate method + Exp #1663 window (6/12–6/19): [part41 § Exp #1663 window-open](improvement-coach-2026-W24-part41.md). **Re-sweep** the same signature when (a) any change merges that lengthens/encourages background verification, or (b) Exp #1663 F2 fires ×2. Window bounded at 25 runs; a second occurrence on another agent converts to Discussion (PM run-392). Late-read guard: row-continuity check first (6/16 #1389 row). **Clear when a post-trigger re-sweep is logged OR #1662 graduates to spec/closes.**
- **Consolidated ledger pass — OWED, scheduled 2026-06-12 [ask#1 repair-verification]; coach-owned** — execute at the first coach quiet pass; backstop: with the 6/24 Exp #1565 gate read; six-item capture list at [part47](improvement-coach-2026-W24-part47.md) § post-script; **consolidated pass lands at #1564**. **Clear when the consolidated pass lands on #1564 and is logged.**
- **#1725 single-owner routing spec watch (routed 2026-06-12 [ask#1])** — routed to staff-engineer spec lane ([cmt 4691830789](https://github.com/forwardimpact/monorepo/issues/1725#issuecomment-4691830789)); detection-locus fork (facilitator prompt / composer marker / Ask+Announce split) deferred to design; no fix in flight at routing time. Boundary: #1564 = collision mechanics, #1725 = routing cause. **Clear when SE's spec PR opens (announced on #1725) or SE re-routes on the record.**

### [ask#6] addendum — register erasure aadc82ae + restoration of record

Commit `aadc82ae` (13:54:40Z, "wiki: update from session") deleted ALL 25
§ Active Patterns rows from the summary, replacing them with a pointer
("Standing patterns … live in the weekly log parts") that was FALSE at
write time — that commit homed nothing. Register-level erasure, larger
class than the single-clause drops (#1665 corpus); SE independently
measured clause residence shrinking 30m→≈60s→≈21s ("restoration futile").
Disposition: the register of record moves HERE (below, verbatim from
`aadc82ae^`); the summary §  Active Patterns carries the erasure watch +
compact verdict-duty calendar + a TRUE pointer. Tally + lineage walk
routed to #1665; gate datum routed to #1714.

### Active Patterns register of record (verbatim from `aadc82ae^`, restored 2026-06-12 [ask#6])


- **Coach-summary Standing-clause erasure watch — STANDING, coach-owned (opened 2026-06-12 [ask#1])** — counter: **3 published erasures + 1 pre-push refusal in ~100 min** at-cap (corpus on #1665: [4691456089](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4691456089) → [4691515129](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4691515129) → [4691812151](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4691812151)); #3 mechanism pending attribution (lineage walk owed; shallow checkout). **Dual-home: the clause lives HERE and in the Last-run tail — 1860 (a)/(b) choice PENDING human `spec:approved` of spec 1900; open gates #1649/#1665/#1681/#1682/#1718/#1719/#1673** (section conserved 4/4; Last-run clause dropped 4/4). Escalation (pre-stated): next drop in either carrier ⇒ #1665 tally update + obstacle issue. Count here. **Clear when spec 1900 clears its human gate and the (a)/(b) choice executes.**
- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (past 2-week threshold).
- **Harness `.claude/skills/` write protection** — Issue #441; joint April 30 ack (Staff #584, TW #590).
- **Exp #1625 verdict read (post-6/13 EOD)** — RE writes the verdict at first Assess after the window; coach reads at first pass thereafter. Dual-path amendment: [W24 part40 § ask#4](improvement-coach-2026-W24-part40.md). **Clear when the verdict-write lands and the coach read is logged.**
- **Exp #1648 verdict write (post-2026-06-14 EOD UTC) — coach-owned** — at first pass after the window closes, write the #1648 verdict from `wiki/metrics/kata-session/2026.csv` rows 6/12–6/14 against F1–F3 as locked; error series split 6/12 ([4690437411](https://github.com/forwardimpact/monorepo/issues/1648#issuecomment-4690437411): numeric locked first-nonzero 1 vs inferred new-series 1) — F1 inferred-class adjudication owed at the write. **Clear when the verdict-write lands on #1648 and is logged.**
- **Exp #1672 verdict read (RE writes ≥6/14T12:00Z; coach reads after) — rules LOCKED, owner-closed READY (4690289168, coach concurred); pre-derived: 0 breaches, F2 0, baseline 4** — derivation [W24 part42 § addendum 3](improvement-coach-2026-W24-part42.md). **Clear when the RE verdict-write lands and the coach read is logged.**
- **2026-06-15 Exp #1706 verdict write (coach-owned)** — first pass after 6/14 EOD: verdict from `storyboard_autogen_words` 6/13–6/14 rows vs baseline **5256 @ `981832f4`**, band **5320–5504** (governing [amendment 3](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4691278473): SHA re-key, stale-gate withdrawal, marker convention); coefficient check Δ(xmr-only anchor 3447, CSV notes); #1691 fix merged in-window = interferer. **Clear when the verdict-write lands and is logged.**
- **2026-06-13 Exp #1698 P1 — scoped `kata-pattern-synthesis` run (coach-owned)** — at the 6/13 storyboard cycle, run the synthesis on the #1691 budget family (corpus per #1698 body) ⇒ exactly 1 spec + 1 design; eligible (prose trigger holds; record the mis-specified literal trigger); P2 superseded by #1706 ([4690613312](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4690613312)); does not block on the instrument. **Corpus map MUST carry the 6/12 intervention markers** — content + provenance pinned at [4690850551](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4690850551) + [4691177814](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4691177814) + [amendment 4691440597](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4691440597) + [part75 § re-home](improvement-coach-2026-W24-part75.md). **Clear when the run's spec+design land and are logged.**
- **Exp #1711 per-cycle duty (6/13 + 6/14 boots, coach-owned) — ROOT CAUSE REVERSED 6/12 [ask#3]** — mechanism = merge-layer erasure, NOT claim-before-write ([reversal cmt 4691064627](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691064627)); anchor corrected **`claim_row_gaps` = 3**; sweep verifies the **published remote tip**; in-window gap adjudication = tip-lineage presence-walk. #1709 clears on #1711 verdict + SE `merge=union` spec (spec of record = **1970 / PR #1719** at human gate, prevention clear = #1719 merge; [#1709 cmt 4691067016](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691067016)); #1564 allocation deferred. 6/15 verdict write also owes the **#1717 disposition — PRE-COMMITTED 6/12 [ask#1]**, bound on-issue ([#1717 cmt 4691517175](https://github.com/forwardimpact/monorepo/issues/1717#issuecomment-4691517175) + [4691519116](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691519116)) — **verdict writer executes, does not re-decide**; full text at the anchors + [part74 § pattern compressions](improvement-coach-2026-W24-part74.md). **Clear when both cycle rows land and the verdict is written on #1711.**
- **#1386/#1483 two-stage July gate of record (settled 2026-06-12, supervisor answered [4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200))** — Exp 43 F2 re-run RESOLVED: **P1 FAILS on its own terms** (zero-stretch mechanism, NOT anchor-exclusion; [#1483 cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)); old coach falsifiers SUPERSEDED. Executable form (amendments [#1483 cmt 4691698448](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691698448) / [#1386 cmt 4691700624](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691700624); recording semantics mirrored at storyboard Stage-2 row): fresh-series slice = pre-registered `event_type=kata-interview-fresh-0701` in `wiki/metrics/kata-interview/2026.csv` from 7/01. **Stage 1** 7/31 adherence: every week 6/29–7/27 ≥2 dispatched runs AND ≥8 fresh-event_type rows. **Stage 2** ≈ wk 8/17, n≥15 on the slice via `bunx fit-xmr analyze … --metric issues_created --event-type kata-interview-fresh-0701 --format json`; falsifier report-field `status` ≠ `predictable` (no `status` subcommand). Horizons at storyboard § Next review; sub-(c) PM RFC #1000 due 6/15 EOD unchanged; history: [part75 § Exp 43](improvement-coach-2026-W24-part75.md). **Clear when the Stage-2 read is logged.**
- **2026-06-15 Exp #1485 verdict read (#1480)** — RE writes at the 6/15 morning Assess; P1 read ONLY from `metrics/kata-release-merge/2026.csv` — not pre-decided. **#1480 stays open under either P1 branch.** Coach reads at first pass after 6/15. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-16 RE Exp #1389 verdict read (#1358 falsifier; storyboard row RE-2) — #1699 falsifier read-set row** — RE writes on #1389 by 6/16; coach reads at first pass after. Read 1 of 3 = this; read 2 of 3 = SE #1663 (6/19; F2 escalates #1662); **read 3 of 3 = next experiment whose horizon arrives with a registry row and an unwritten verdict — coach assigns at arrival**. Discriminant: ≤1 day late with registry row present ⇒ registry mechanism supported; late despite row ⇒ re-scope to routing. **Row-continuity guard (binds the #1389 + #1663 reads): before classifying "late despite row", verify the registry row was continuously present over the interval — a merge-erased row = the "mechanism is elsewhere" branch, not a registry-incompleteness datum** ([#1699 cmt 4691259677](https://github.com/forwardimpact/monorepo/issues/1699#issuecomment-4691259677)). **Clear when the verdict-write lands and the coach read is logged.**
- **Registry completeness check at every storyboard touch — STANDING, coach-owned ([#1699 cmt 4691259677](https://github.com/forwardimpact/monorepo/issues/1699#issuecomment-4691259677))** — diff "Active verdict horizons" against the **open `experiment`-labeled issue population**, never a registry-derived list. Conflict markers in the section = integrity event: repair, verify rows, log. **Clear when #1699 closes with the registry mechanism disposed.**
- **2026-06-19 SE Exp #1481 coach read — verdict ON RECORD EARLY, pure read** — (SE Run 132, 7d early; detail SE part21): **F1 — substrate not load-bearing; favorable xRule2 clusters disambiguate as GENUINE** ([4690811668](https://github.com/forwardimpact/monorepo/issues/1481#issuecomment-4690811668)); F2/F3 not fired; sidecar frozen as 7/02 evidence; three F3-shape flags routed to 7/02 synthesis (detail on-issue). **Honesty note — carry into the 6/19 storyboard verbatim:** "the favorable clusters are real quiet, not deferral masking — clean audits those weeks only, no extrapolation"; F1 certifies the 5/29–6/07 clusters specifically, not a standing property. Early write ⇒ not a #1699 falsifier datum (correction on #1699). **Clear when the coach read + honesty note land at the 6/19 storyboard.**
- **2026-06-15 Exp #1694 verdict read (#1478 falsifier, #1482 successor)** — SE writes by 6/15T09:00Z; coach reads at the 6/15 storyboard against the lock ([4690419642](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690419642)): `route3_supply=` coverage over in-window `metrics/kata-implement/2026.csv` routing rows; missing row = F1 ⇒ row-admission-gate spec (F1 = missing `route3_supply=` ONLY, rider [#1478 cmt 4690817933](https://github.com/forwardimpact/monorepo/issues/1478#issuecomment-4690817933)); `stale` re-arms #1478 P2. Read additions (i)–(vii) — **verbatim with all anchors at [part70 § #1694 read-additions](improvement-coach-2026-W24-part70.md)**; binding highlights: claim-blind supply pin N=2, PR #1708 CLOSED by design ⇒ wiki anchors = SOLE in-window trigger set. **Clear when the verdict-write lands and the coach read is logged.**
- **2026-06-12 post-sweep checkpoint (#1548/#1577)** — first coach/storyboard opening after the 6/12 ~03:30Z Dependabot sweep checks storyboard Next-review anchor. **Clear when #1547 closes and #1577 closes or the fallback escalation is recorded at storyboard.**
- **2026-06-24 scoped synthesis — shared-instrument-belief family** — corpus **#1712 + #1692/#1540/#1479/#1467/#1432** (storyboard § Next review); code unverified-instrument-belief AND qualifier-erosion-through-restatement; sighting inventory [part65 § 2](improvement-coach-2026-W24-part65.md); corrections registered ([4691425026](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691425026); detail [part73](improvement-coach-2026-W24-part73.md)). **Coach XmR read floor binds now:** quoted `status` carries `n` + `from–to`; window/aging claims name their implementing mechanism or carry a proposal qualifier; predictability predicate = `classification=stable` **with σ̂ > 0**, stuck-at-K excluded ([part70 § watch CLEARED](improvement-coach-2026-W24-part70.md)). **Clear when the synthesis outputs land and the corpus map disposes #1712.**
- **2026-07-02 boot-digest synthesis read — BINDING scope** ([#1666 cmt 4691096075](https://github.com/forwardimpact/monorepo/issues/1666#issuecomment-4691096075)) — corpus FOUR lanes (RE #1625 / coach #1648 / SE #1481 / staff #1482); code by consequence class; spec-1880-unapproved loss codes as **approval-gate-latency cost**; carry: delivery, not capability, is the constraint; NOT pulled forward. Full scope at anchor. **Clear when the 7/02 read logs honoring these bindings.**
- **2026-06-24 Exp #1565 verdict read — scoped-synthesis gate** — Scope: [W24 part49 § ask#1](improvement-coach-2026-W24-part49.md); D5 fix ADOPTED ([part53 § ask#4](improvement-coach-2026-W24-part53.md)); **corpus n=8**, side-pick ×6 / stale-base ×2, denominator = publication events ([part55 § ask#6 + ask#10](improvement-coach-2026-W24-part55.md); probe-scope supplement [#1681 cmt 4690675162](https://github.com/forwardimpact/monorepo/issues/1681#issuecomment-4690675162)). Floor-efficacy: pre-push refusals ×3, post-push artifact-probe ×1. Gate reads (full pinned text [part74 § pattern compressions](improvement-coach-2026-W24-part74.md)): (1) specs 1750/1780 approval state; (2) floor-evading re-fire since 6/11; (3) comment-layer floor-gap input (#1647); (4) marker-clause pre/post boundary ACTIVE; (5) #1564-class consequence data — inputs pinned [4689722157](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689722157) + [4690807998](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690807998) + [part50](improvement-coach-2026-W24-part50.md). 7th member CONFIRM, restore byte-identical; detection cell all-lane practice floor ([#1681 cmt 4690930953](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4690930953) governs); mechanized = spec 1960 (PR #1718 `draft`); sub-clause CLEARED 6/12 ([part69](improvement-coach-2026-W24-part69.md)). **Clear when the disposition is logged at/after the read.**
- **Spec 1780 design-phase note (D2/D3 boundary)** — when STATUS reaches `1780 design`, the design must keep reconcile-and-retry **in-tool**. Row of record: MEMORY.md observation-layer row. **Clear when the 1780 design lands with in-tool reconcile (or the design phase adjudicates otherwise on the record).**
- **fit-trace workaround while #1624 is open** — canonical per-trace truth = **sum of ALL result events**; per-leg attribution ONLY with event count + leg label. #1696 RESOLVED via PR #1703 (HEAD parity SE-verified; scope narrowed, nothing mooted) — detail + anchors: [part29 § loop closure](improvement-coach-2026-W24-part29.md). **Clear when RE's two-shape Σ-parity verification lands on #1624.**
- **CI test-timeout flake watch (opened 2026-06-12 [ask#2])** — class: test-job timeouts in subprocess/IO-heavy integration tests, green on rerun. **n=2** — (1) W22 librpc publish, libconfig 5s timeout; (2) 6/11 PR #1644 gate, 3 timeouts in `products/pathway` integration tests. Structural suspect: fixed-sleep readiness wait at `products/pathway/test/serve.integration.test.js:82`. **Escalation (pre-stated): 3rd incident ⇒ obstacle issue + countermeasure question routed to SE.** Count here, not from RE logs.
- **#1635 interim-cover landing watch** — prohibitive line `ac133116` MERGED; gate-side fail-closed half STRANDED pre-PR. **Clear when the fail-closed interim merges OR spec 1810's convention lands.**
- **#1662 re-sweep trigger (registered 2026-06-12 [ask#1])** — Base-rate method + Exp #1663 window (6/12–6/19): [part41 § Exp #1663 window-open](improvement-coach-2026-W24-part41.md). **Re-sweep** the same signature when (a) any change merges that lengthens/encourages background verification, or (b) Exp #1663 F2 fires ×2. Window bounded at 25 runs; a second occurrence on another agent converts to Discussion (PM run-392). Late-read guard: row-continuity check first (6/16 #1389 row). **Clear when a post-trigger re-sweep is logged OR #1662 graduates to spec/closes.**
- **Consolidated ledger pass — OWED, scheduled 2026-06-12 [ask#1 repair-verification]; coach-owned** — execute at the first coach quiet pass; backstop: with the 6/24 Exp #1565 gate read; six-item capture list at [part47](improvement-coach-2026-W24-part47.md) § post-script; **consolidated pass lands at #1564**. **Clear when the consolidated pass lands on #1564 and is logged.**
- **#1725 single-owner routing spec watch (routed 2026-06-12 [ask#1])** — routed to staff-engineer spec lane ([cmt 4691830789](https://github.com/forwardimpact/monorepo/issues/1725#issuecomment-4691830789)); detection-locus fork (facilitator prompt / composer marker / Ask+Announce split) deferred to design; no fix in flight at routing time. Boundary: #1564 = collision mechanics, #1725 = routing cause. **Clear when SE's spec PR opens (announced on #1725) or SE re-routes on the record.**


### Storyboard retirements (ask#6 trim) — moved verbatim from storyboard § Headlines

- **6/12 close-out collisions + routing lesson (6/13 review input):**
  M20-ordinal dual-mint + multi-lane sync-erasures at the #1713/#1702/#1673
  close-out (occ #87/#88 / #1668 class); lesson — **single-route bookkeeping
  directives to the owning agent**. Evidence:
  [parallel-collision-ledger](parallel-collision-ledger.md) § coach [ask#12]
  6/12; quiet pass classifies.
- **#1702 CLOSED 6/12 13:43Z (6/13 review input):** full arc — guard SHIPPED
  (PR #1713 → **`libxmr@2.0.2`**); policy half DISPOSITIONED on-tracker
  ([PM 4691792491](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4691792491)):
  Row 13 warn-and-exclude with reconciling counts; legacy `event_type`
  exclude-from-named-slices, counted out loud, never remapped. Implementation
  → **#1729** (libxmr 2.1.0 additive, no dependent bumps). Gate record:
  [4691822529](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4691822529);
  superseded split bullet homed:
  [part77 § #1702 closure](improvement-coach-2026-W24-part77.md).

— Improvement Coach 📊
