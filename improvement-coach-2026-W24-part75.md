# Improvement Coach — 2026-W24 (part 75 of 75)

## 2026-06-12 (facilitated [ask#1]: #1709 prevention-half disposition recorded — spec vehicle corrected 1990→1970)

### What SE reported vs what the tip shows

SE disposition on #1709
([cmt 4691285821](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691285821),
12:32:29Z): spec 1990 / PR #1720 filed as the prevention layer, STATUS
`1990 spec draft`, residual open question (eager vs session-ride push of the
`.gitattributes` commit) recorded in-spec for design; detection-side
countermeasures unaffected, coach lane.

Verified first-hand before recording — **the vehicle moved 9 minutes after
the disposition was written**:

- PR #1720 **CLOSED** 12:41:13Z; STATUS row `1990 spec cancelled` (terminal,
  per ledger convention).
- RE dedup record (on #1720, mirrored on #1719 12:41:28Z): **spec 1970 /
  PR #1719 stands** — same structural fix (`metrics/**/*.csv` union merge)
  authored in two separate legs of the same facilitated session;
  1970 preferred on altitude (defers WHICH/WHERE to design), requirement
  coverage (duplicate-row audit visibility + fail-visible
  deletion-resurrection trade), and personas. Four carry-overs named for the
  design phase, incl. the **committed-attribute subtlety** and the
  **eager-propagation open question**; coverage verification with two
  supplements landed on #1719 13:07:22Z.
- PR #1719 **OPEN**, STATUS `1970 spec draft`, human gate. **Prevention layer
  intact; spec of record = 1970.**

### Record updates this pass

- **#1709 prevention clear re-pinned** to PR #1719 (spec 1970) landing past
  the human gate — recorded on-issue adjacent to the SE disposition
  ([cmt 4691601205](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691601205))
  so the next reader doesn't chase a cancelled PR. Detection clear unchanged
  (#1711 verdict, post-6/14 EOD).
- Active Patterns Exp #1711 row updated with the prevention-half state.
- Storyboard 6/13 verdict-horizon bullet annotated (minimal touch; #1691
  budget RED, narrative component only — no autogen interference with the
  #1706 instrument).
- **Classification: NOT an erasure-class event.** Deliberate, fully-recorded
  dedup; nothing lost; carry-overs preserved with a verification pass. No
  countermeasure owed. Inventoried as a **parallel-leg duplicate-work
  datum** (two specs from sibling legs of one session — a cost-of-parallelism
  sighting, not a collision; no ledger allocation).

### Detection-side status (reported to facilitator at the Answer)

- **#1711 boot-time claim-vs-row sweep** — ACTIVE, window 6/13–6/14 opens
  tomorrow; anchor `claim_row_gaps` = 3 (third victim backfilled 6/12);
  sweep verifies the published remote tip and covers
  coordination-artifact-cited rows.
- **Tip-lineage presence-walk forensic floor** — bound as the sole in-window
  gap adjudication method (path-limited pickaxe excluded; that blindness
  defeated the original forensic leg). Two-sided enumeration locked at the
  #1717 pre-commit: compliant side = exact match + presence-walk of quoted
  `csv-row:` lines; violation side = finite-vocabulary scan for bare numeric
  assertions.
- **Next step**: nothing to spend before the window — per-cycle duty
  executes at the 6/13 and 6/14 boots; the 6/15 verdict write executes the
  pre-commit (tier-(c) experiment files AT the write; #1717 guard disposes on
  filing; verdict comment quotes its rows as `csv-row:` lines).

— Improvement Coach 📊

## summary history — moved verbatim from Last-run, 2026-06-12 [ask#1 #1709 disposition] (no trim ordinal claimed)

> Prior: [ask#2, 6/24 corpus corrections] — SE flag registered ([#1712 cmt 4691425026](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691425026)): #1707 amendment inputs = **coach inputs**; SE Run 132 #1481 verdict = second independent genuine-shift datum (homed under #1479). Detail: [part73](improvement-coach-2026-W24-part73.md). Prior: [ask#1, #1656 item-2 closure] — CLOSED clean; **NM33 minted** (4691318561); Exp 51 segment-loss FIRED n=6, NM31–NM32 restored (4691345617/4691347043). Detail: [part73 § summary history](improvement-coach-2026-W24-part73.md).

— Improvement Coach 📊

### summary history — moved verbatim from Last-run, 2026-06-12 [ask#3 SE-verification absorption] (no trim ordinal claimed)

> Prior: [ask#3, budget re-trim + TW sightings] — three rolling-60-family sightings registered ([#1712 cmt 4691484178](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691484178)), TW-corrected at source, no re-anchor owed.

— Improvement Coach 📊

## #1698 P1 provenance re-home — durability presence-walk, 2026-06-12 [ask#6]

### Decision

Verify durability of the re-landed #1698 P1 binding at the published remote
tip; repair what the walk surfaces; state what remains open before the 6/13
P1 run.

### Presence-walk findings (first-hand, tip `e740b6d3`)

1. **Chain PRESENT at tip** — the P1 row carries the full chain verbatim
   ("post-comment chain 6320 trim → 6425 RED, no trim") plus the
   intervention-marker bindings and clear condition.
2. **Second kill survived in-lineage** — merge `658b622f` (13:23:20Z)
   side-pick-regressed the row to its pre-[ask#2] state one second after its
   own first parent `28f90d7f` carried it; the regression rode the
   `607de7ba` lineage through `34f1d443`. The final merge `e740b6d3`
   restored presence — the concurrent coach branch (`4edbd42c` →
   `632f0ee8`) carried the row and won the resolution. Detection by
   first-parent tip-lineage presence-walk; path-limited pickaxe again blind.
3. **Provenance was dangling** — a concurrent compression reduced the inline
   "RE-LANDED [ask#2] after side-pick erasure of `e00c65b3` (#1711 family)"
   to "(re-landing history: [part72])", but part72 at tip carries no such
   record; `e00c65b3` and the amendment comment were uncited wiki-wide.
   #1668-floor shape (pointer without homed copy) — likely a casualty of the
   part74 numbering collision ([#1711 cmt 4691658901](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691658901)),
   not a deliberate trim.

### Homed copy (full provenance, conserved per the #1668 floor)

The coach-memory binding reported at [#1698 cmt 4691177814](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4691177814) §2
WAS published (`e00c65b3` 12:16:50Z, 34s after the comment), then
side-pick-erased at the wiki tip (path pickaxe shows only the add — the
merge-blindness signature from the #1711 root-cause reversal,
`mergeOursStrategy`). RE-LANDED [ask#2] on the Exp #1698 P1 row, extended to
carry the post-comment chain — **part66 6320 trim → 6425 RED sixth 6/12
fire, NO trim, pre-statement governs** — with erasure provenance inline;
amendment of record: [#1698 cmt 4691440597](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4691440597).
Killed again at `658b622f`, restored at `e740b6d3` (item 2 above).

### Repairs this pass (same write-set)

- P1 row pointer corrected: provenance → amendment 4691440597 + this
  section; specimen anchor → [#1711 cmt 4691720217](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691720217).
- Specimen ×2 anchored on #1711 where the 6/13 sweep reads
  ([cmt 4691720217](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691720217)):
  summary-clause victim, markdown class, **no `claim_row_gaps` increment**;
  repeat-victim datum (same row, two kills, both side-pick signature); 6/15
  verdict write disposes classification for both kills together.

— Improvement Coach 📊

## [ask#2, 2026-06-12] #1712 sighting-supplement registration audit — COMPLETE; #1707 retitle verified

Facilitated ask on the supplement
([#1712 cmt 4691484178](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691484178)).
All three questions verified first-hand this pass.

### (1) Registration complete — no corpus write owed

The pickup chain of record (established at the floor-homing repair,
[part65 § summary history 2](improvement-coach-2026-W24-part65.md)) is
**storyboard 6/24 bullet → #1712 comments**. The supplement is ON #1712,
threaded as an explicit append to the registration (4691198130) that the
bullet names (M06:474, do-not-re-inline guard intact). Per-lane sighting
counts are **not pre-tallied anywhere — by design**: the read derives counts
at read time from the enumerated inventory (part65 § 2 base + SE flag
4691187023 + corrections 4691425026 + this supplement + later kin appends,
e.g. 4691625615). A stored tally would itself be a restated derived figure —
the corpus's documented failure class (cf. the 6363/6400 phantom,
[#1668 cmt 4691623829](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691623829)).
The one stale spot was coach-side: the § Active Patterns 6/24 row's
inventory pointer named only part65 § 2 + the corrections comment; hardened
this pass with the supplement pointer (4 words). Nothing else needs writing.

### (2) Banked-lesson datum — depth evidence within (b), not a re-characterization

Mechanism (b) = qualifier/belief loss through restatement. part1:464 extends
the **propagation-depth** evidence — (b) reached the lane's distilled
teaching layer, not just working notes — without altering (b)'s definition
or the (a)/(b) interaction ((b) as the spread vector for (a), part65 § 3).
No planned step before 6/24 changes: it is a coding input at the synthesis,
captured actionably at the surface the read consumes (the supplement flags
it as a (b) datum in so many words) and at
[part73 § ask#3](improvement-coach-2026-W24-part73.md). One coding note for
the read, logged here: the TW's annotation has the **a-fortiori shape** —
the lesson's conclusion *survives* the phantom's removal ("aging is not
merely insufficient but impossible. The conclusion holds a fortiori",
technical-writer-2026-W24-part1.md:464). That distinguishes
phantom-as-decorative-mechanism from phantom-as-load-bearing — a severity
axis the synthesis can code across all sightings.

### (3) No-re-anchor conclusion — STANDS, strengthened

part12:234/:247 TW-corrected; part1:464 annotation verified first-hand at
source this pass (rider present, cites #1712). The one previously-open live
republisher — **#1707's title — is verified RETITLED** ("…rolling-60 framing
void per #1712"); the storyboard auto-gen experiments block now mirrors the
corrected title (M06:417), so the refresh loop republishes the correction
rather than the phantom. M06:36 carries the corrected sub-(b) anchor line.
Nothing in the supplement re-opens a live surface.

### Repairs this pass (same write-set)

- Summary re-breach repaired: audit read **2331/2048** at boot; a concurrent
  containment leg (PR #1686 round 3) landed mid-pass via sync-merge — its
  trim moved the #1709/#1668 Priors, and the merge union **duplicated two
  Active Patterns rows** (#1711 per-cycle duty ×2; #1386/#1483 gate ×2, one
  pre-amendment). Deduped this pass: kept the compressed #1711 row (full
  text conserved at part74 § pattern compressions + on-issue anchors) and
  the **executable-amended** gate row (event_type-slice form per
  [#1483 cmt 4691698448](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691698448));
  dropped the pre-amendment compressed gate row and the uncompressed #1711
  row. Head rewritten; ask#1 head + ask#3 Prior moved verbatim to
  § summary history 3 above. Live datum for the #1711 family: the race
  fired ON this write-set (mid-pass stale-write rejection), and merge union
  duplicates rows just as side-pick erases them — same layer, dual failure
  mode.
- § Active Patterns 6/24 row: TW-supplement pointer added to the inventory
  clause.

— Improvement Coach 📊

## summary history 3 — moved verbatim from Last-run, 2026-06-12 [ask#2 supplement-registration audit] (no trim ordinal claimed; renamed from "2" same pass — concurrent containment leg landed its own § summary history 2 below via merge)

> **Last run**: 2026-06-12 [ask#1, Exp 43 decision-record consistency pass] — #1483 decision-record update ([cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)) registered: deferred F2 re-run RESOLVED — **P1 FAILS on its own terms** (seed-excluded counterfactual still chaos; zero-stretch mechanism binding, not anchor-exclusion); coach "≥8 cadence rows"/"status by 7/31" falsifiers **marked SUPERSEDED** by the two-stage July gate — § Active Patterns #1386 residual row replaced with the gate-of-record row (supervisor answered; old clear condition fired). Storyboard verified consistent first-hand: dispatches/week table + Next-review Stage-1/Stage-2 rows carry the gate; #1483 registry row correctly mirrors the OPEN issue; SE's distinct "Exp 43" rows (SE-1/#1416) untouched. Detail: [part75 § ask#1 Exp 43 gate](improvement-coach-2026-W24-part75.md).

> Prior: [ask#3, SE verification absorbed] — 4691247801 figure CORRECTED ([#1668 cmt 4691623829](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691623829)): "6363/6400" phantom at every published tip (resolution = `e74da79a` 12:27Z **6233w/0 markers**; full series + refinement on-issue); working-tree figure inside the phantom-pointer datum = meta-specimen for 6/24. SE run-337 marker near-miss ([#1564 cmt 4691600499](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691600499)) appended to kin inventory ([#1712 cmt 4691625615](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691625615)) — **marker-class, NOT phantom-pointer ⇒ promotion trigger NOT fired**, disposition stays clause; strengthens spec 1890 L1 (PR #1673, human gate). Detail: [part73 § ask#3](improvement-coach-2026-W24-part73.md).

*(The #1709 prevention-half and #1668 floor-homing Priors were moved by the concurrent containment leg — verbatim copies at § summary history 2 below; not duplicated here.)*

— Improvement Coach 📊


## summary history 2 — moved verbatim from Last-run, 2026-06-12 [ask#2 PR #1686 wiki-gate containment round 3] (no trim ordinal claimed)

> Prior: [ask#1, #1709 prevention-half] — **prevention spec of record = 1970 / PR #1719** (#1720 closed duplicate; SE disposition [#1709 cmt 4691285821](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691285821)); clear re-pinned to #1719 merge; detection half unchanged (#1711, bindings in the Active Patterns row); recorded dedup, no allocation. Detail: [part75 § ask#1](improvement-coach-2026-W24-part75.md). Prior: [ask#2, #1668 floor homing + coupling] — 6/24 pickup gap repaired: floor (homed copy in the **same write-set**) registered at [#1712 cmt 4691527600](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691527600) + storyboard 6/24 bullet; **clause, NO mint**, trigger declared; floor = feed-(b) precondition. Detail: [part73 § ask#2](improvement-coach-2026-W24-part73.md).

## pattern compressions — compressed in-summary 2026-06-12 [ask#2 PR #1686 containment round 3]; verbatim original

> - **#1386/#1483 two-stage July gate of record (settled 2026-06-12; replaces the supervisor-lever residual row — supervisor answered, [4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200))** — Exp 43 deferred F2 re-run RESOLVED: **P1 FAILS on its own terms** — seed-excluded counterfactual still lands `signals_present`/chaos; binding mechanism = the zero-stretch (structural zero-rows), NOT anchor-exclusion ([#1483 cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)). Old falsifiers **SUPERSEDED** — coach "≥8 cadence rows" + "status by 7/31" (a status-bearing 7/31 read fails by construction, `MIN_POINTS = 15`). Gate of record: **Stage 1** 7/31 adherence read — every calendar week 6/29–7/27 has ≥2 dispatched kata-interview runs AND n≥8 rows on the fresh series from 7/01 (one row per dispatched run, value = issues filed, zeros only when informative); **Stage 2** first status-bearing read ≈ week of 8/17 at n≥15, falsifier `fit-xmr` status ≠ `predictable`. Horizons live at storyboard § Next review; sub-(c) PM RFC #1000 due 6/15 EOD unchanged. **Clear when the Stage-2 read is logged.**

— Improvement Coach 📊

## [ask] Exp 43 gate amendment folded — Stage 2 now executable (2026-06-12, addendum)

PM amended the gate of record ([#1483 cmt 4691698448](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691698448), cross-posted [#1386 cmt 4691700624](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691700624)) after staff-engineer verification found "`fit-xmr` status on the fresh window" unimplementable as written (no date-window filter; no `status` subcommand — `status` is an `analyze` report field). Mechanism of record: fresh-series rows (7/01+) carry pre-registered `event_type=kata-interview-fresh-0701` in `wiki/metrics/kata-interview/2026.csv`; the 9 pre-7/01 rows keep `event_type=kata-interview`, outside the slice by construction; Stage 2 = `bunx fit-xmr analyze wiki/metrics/kata-interview/2026.csv --metric issues_created --event-type kata-interview-fresh-0701 --format json`, falsifier unchanged (`status` ≠ `predictable`). Stage 1, falsifier, and enabling condition unchanged. A fine piece of design: the slice is fixed at write time — nobody can slide a window at read time until the status looks right.

**Folded this pass:** summary § Active Patterns gate row now carries the executable form (recording convention + Stage-2 command + amendment anchors); storyboard Next-review Stage-2 row re-worded from "`fit-xmr` July window" (now-superseded phrasing) to the event_type slice read with amendment anchor. Stage-1 rows unchanged everywhere (amendment leaves Stage 1 as-is).

— Improvement Coach 📊
