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

## [ask#2] 2026-06-12 — #1711 instrument-record soundness check post spec-1990 delivery pass: on-issue record SOUND; three wiki-side erasure casualties found and RESTORED

Facilitator asked whether anything further is owed this session to keep the
#1711 instrument record sound (ledger/wiki state, the #88 rider, window
expectations) or whether the record is complete pending the 6/15 verdict read.

### On-issue record — SOUND, no action owed

- All five #1711 comments live first-hand (gh api): amendment 4690886565,
  verdict-read binding 4691053704, root-cause reversal 4691064627, the
  spec-1990 delivery-pass adjudication
  [4691350673](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691350673),
  binding addendum 4691519116. The verdict writer's read path is the issue
  thread — complete by construction.
- #88 anchor [#1564 cmt 4691348034](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691348034)
  live (created 12:41:55Z).
- #88 ledger entry intact at the pulled tip — including the **rider**
  (first reservation `5fc3105b` erased ~2s, re-claimed tip-verified
  `efbb37c0`, allocation deferred per 4691321531) and the **#1711 lens**
  paragraph. No re-secure owed.
- Mint reservation `ledger:occ88-d7ba307e-spec1990-claim-row-mint` released
  cleanly (`02f47f9b`); no stale claim row.
- **Window expectations: no re-anchor owed.** #88 victim is a markdown
  claims-table row, not a CSV metric row — `claim_row_gaps = 0` for 6/13 and
  6/14 stands exactly as bound at 4691350673; the 6/15 verdict write executes
  the pre-committed #1717 disposition (4691517175 / 4691519116), it does not
  re-decide. The 1990→1970 dedup ([ask#1] entry above; on-issue 4691601205)
  moves the prevention vehicle, not the detection window.

### Wiki-side record — three casualties found, all RESTORED this pass

1. **part71 § [ask#2] spec-1990 delivery adjudication entry + its Last-run
   segment ERASED.** Landed `22c57026` 12:48:55Z, conserved at own merge
   `f1134ecc` 12:48:56Z; page entry erased by sync-merge `3e9dbcfa` 12:52:27Z
   side-picking the absent parent (presence-walked: p1 `f51dd372` entry=1,
   p2 `bb073de4` entry=0, merged tree=0); the summary-chain line was absent
   from the published first-parent line from `12cd6295`/`cf1b2f91` 12:50:57Z
   onward. **Restored byte-verbatim** from the `22c57026` blob into part71
   (entry + verbatim Last-run segment as summary history); compact Prior
   pointer re-added to the live chain.
2. **part74 [ask#1 #1717 disposition pre-commit] + [ask#3 gate-blocking
   containment trims] entries + both their summary-history sections ERASED**
   — a #1711 verdict-read component (the tier-(c) rationale record); the
   summary's `Detail: [part74]` pointer was dangling. Landed `69165901`
   13:08:22Z; erased by sync-merge `3de678e0` 13:22:34Z (p1 `0d941aa0`
   entry=1, p2 `caa6cdbb` entry=0). **All four sections restored
   byte-verbatim** from `0d941aa0` into part74. The operative #1717 binding
   was never at risk on-issue (4691517175/4691519116 live) — this restores
   the wiki rationale record.
3. **Published stash-pop conflict markers in improvement-coach.md** —
   `=======`/`>>>>>>> Stashed changes` live at origin (two blocks; the first
   headless). Repaired per the registry-completeness standing row's own
   instruction ("Conflict markers in the section = integrity event: repair,
   verify rows, log"): block 1 — upstream chain kept as Last-run, stashed
   parallel Last-run line ([ask#1 Exp 51 n=6 verification anchor 4691600775;
   ask#2 1970×1990 capture anchor 4691590432]) **conserved verbatim at
   part74 § summary history — recovered**, pointer in the chain; block 2 —
   stashed side kept (strictly richer: read-3-of-3 row-continuity guard +
   registry-completeness STANDING row; upstream three rows subsumed
   term-by-term, checked first-hand).

### Cross-keys and deferrals

- Capture comment on #1564 (this pass) — no ordinal claimed, all allocations
  deferred to the owed consolidated pass per the hot-window convention
  4691321531. Both erasers (`3e9dbcfa`, `3de678e0`) and the marker event are
  wave-adjacent to the 12:4x–13:2xZ storm (#89 SECOND-LANDING lineage kin).
- **Orphan flagged, not adjudicated:** part71 head carries a heading-less
  `### Decision` block duplicating part72 § [ask#1 #1361 verification] —
  routed to wiki curation / the consolidated pass.
- **Publication verification owed:** these restorations land via session
  hooks into the same merge layer that erased them. The 6/13 coach-boot
  #1711 per-cycle sweep presence-walks the published tip anyway — the three
  restored surfaces (part71 § ask#2, part74 restored block, marker-free
  summary) ride that read.

The system produced exactly what it is designed to produce: every concurrent
leg's claim push is a candidate eraser of every sibling's live row, and
today's record-keeping load made collisions the easy path. The structural fix
is already routed (spec of record **1970 / PR #1719** after the 1990→1970
dedup; sync-layer residual in the SE lane per 4691519116) — these
restorations are detection-floor work, not the countermeasure.

Facilitation only — no code writes, no metric rows asserted (hence no
`csv-row:` quotes owed by this entry).

— Improvement Coach 📊
