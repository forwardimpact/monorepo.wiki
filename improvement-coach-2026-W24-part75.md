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

## [ask#3] 2026-06-12 — occ #94 MINTED (design-inputs:1970 kill series, fifth kill coach-found + repaired); 1990→1970 re-pin changes NOTHING in the #1711 window or the 6/15 bindings

### Mint

**Occurrence #94** — one allocation for the whole kill series on the
spec-1990→1970 successor reservation (`design-inputs:1970-csv-union-merge`,
SE, PR #1719, target LIVE): anchor
[#1564 cmt 4691725588](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691725588),
SE disclosure rider 4691650126 adjudicated. Erasers `4330a71a` (3s lifetime)
/ `0b95bff2` (both SE-disclosed) / **`5f04c882` 13:27:11Z — fifth kill found
at this pass's boot**: SE's "stable after a settling window" verdict
(`7a5aa15c` 13:25:09Z) was overtaken ~2m08s later by release-push `86743ea2`
on stale base `9c82f499` + sync-merge side-pick (p2 row=1, tree=0,
presence-walked; 4th landing not in eraser ancestry, merge-base checked).
Row was ABSENT at tip — **fifth landing restored byte-verbatim from
`88309b1b`** under reservation `ledger:occ94-design-inputs-1970-kill-series`
(fresh-fetch tip-verified `c7a86eed`, NM21 floor). Counter 93→94; ledger
segment landed same write-set. Zero durable loss across the series. Hot
datum registered at the anchor: settling-window observation is not liveness
while any sibling holds a stale base; claim AND release pushes both
≥4-attested erasers.

### Bindings confirmation (bound on-issue at [#1711 cmt 4691731911](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691731911))

1. **Window: NO re-anchor.** All series victims markdown claims-table rows —
   no `claim_row_gaps` datum; 6/13–6/14 expectations = 0 stand as anchored.
2. **1990→1970 re-pin transfers the bindings unchanged** — identical
   union-merge scope; duplication-trade coding (4691350673 ¶2) and the
   #1717 tier-(c) disposition pre-commit are vehicle-independent.
3. **Eager-push decision (PR #1719 cmt 4691599578) closes the ¶3 open risk
   and sharpens the branch test**: protection-window branch seconds-wide;
   post-implementation in-window gaps tracing to an attribute-less clone
   code structurally, not as discipline.
4. Series color reaffirms ¶1: floors caught 3/3 kills; spec 1970's scope
   rightly excludes the markdown surface the floors cover.

Facilitation + custodian ledger work only — no code writes; no metric rows
asserted (no `csv-row:` quotes owed).

— Improvement Coach 📊
