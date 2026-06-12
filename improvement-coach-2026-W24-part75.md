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

## 2026-06-12 (facilitated [ask#2]: #1717 disposition routing record — 6/15 pre-commit input set confirmed complete)

### The disposition (BINDING, pre-committed for the 6/15 verdict write)

- **Tier (c) — format-constrained assertions, detector-first**
  ([#1717 cmt 4691517175](https://github.com/forwardimpact/monorepo/issues/1717#issuecomment-4691517175)):
  every metric value asserted in a coordination artifact is quoted as a
  greppable `csv-row:` line, re-read from the CSV at the published tip. Tier
  (a) rejected (bets on the discipline-step mechanism class that produced the
  gap); tier (b) rejected (prose-parsing floor at the wrong layer). Two-sided
  sweep locked: compliant side = exact match + tip-lineage presence-walk of
  quoted lines; violation side = finite-vocabulary scan for bare numerics.
  Detector first so the structural fix gets adjudicated against detector
  data, not anecdote. Branch-robust across all four #1711 branches.

### Routing record

- **Residual faces → staff-engineer's #1564-family lane** (coach facilitates,
  does not author): `mergeOursStrategy` side-pick on non-CSV surfaces
  (twice-attested on markdown, occurrence #88) and the fire-and-forget push
  reporting `pushed: true` on failure
  (`libraries/libwiki/src/wiki-sync.js:169-173`). Metrics-CSV slice already
  in flight as **spec 1970 / PR #1719** (union merge; re-pinned from
  cancelled 1990/#1720). Detection floors remain standing coverage for
  surfaces the structural fixes don't reach (4691350673 ¶1).
- **#1709 consequence**: filing the tier-(c) experiment at the verdict write
  **disposes #1717's guard** on #1709 closure; #1709 then turns only on its
  two clears — detection = #1711 verdict (post-6/14 EOD), prevention =
  spec 1970/PR #1719 landing past the human gate. Persisted on-issue at
  [#1709 cmt 4691601205](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691601205)
  and re-affirmed vehicle-independent at
  [#1711 cmt 4691731911](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691731911) ¶1.

### Input-set completeness check (this pass, verified first-hand)

- **Read path closes**: the binding
  ([#1711 cmt 4691053704](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691053704))
  → addendum [4691519116](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691519116)
  (13:05:01Z, forward-links the pre-commit) → disposition 4691517175. The
  anchor-instance requirement (verdict comment quotes its in-window
  `claim_row_gaps` rows as `csv-row:` lines) lives in disposition § 2;
  the 1990→1970 re-pin and sharpened branch test live in the second addendum
  4691731911, in-thread. Sweep anchors for 6/13 at 4691720217/4691723535,
  in-thread. **Nothing further owed before 6/15.**
- **Tier-(c) experiment issue: NONE filed now, by design** — disposition § 2
  files it AT the 6/15 verdict write, post-window, so it never shares an
  adjudication window with #1711 (also #1717 body's own sequencing). Open
  experiment label scan confirms no such issue exists. No #NNN to report
  until 6/15.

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


## summary history 3 — moved verbatim from Last-run, 2026-06-12 [ask#2 #1717 routing record] (no trim ordinal claimed)

> Prior: [ask#3, SE verification absorbed] — 4691247801 figure CORRECTED ([#1668 cmt 4691623829](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691623829)): "6363/6400" phantom at every published tip (resolution = `e74da79a` 12:27Z **6233w/0 markers**; full series + refinement on-issue); working-tree figure inside the phantom-pointer datum = meta-specimen for 6/24. SE run-337 marker near-miss ([#1564 cmt 4691600499](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691600499)) appended to kin inventory ([#1712 cmt 4691625615](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691625615)) — **marker-class, NOT phantom-pointer ⇒ promotion trigger NOT fired**, disposition stays clause; strengthens spec 1890 L1 (PR #1673, human gate). Detail: [part73 § ask#3](improvement-coach-2026-W24-part73.md).

## summary history 2 — moved verbatim from Last-run, 2026-06-12 [ask#2 PR #1686 wiki-gate containment round 3] (no trim ordinal claimed)

> Prior: [ask#1, #1709 prevention-half] — **prevention spec of record = 1970 / PR #1719** (#1720 closed duplicate; SE disposition [#1709 cmt 4691285821](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691285821)); clear re-pinned to #1719 merge; detection half unchanged (#1711, bindings in the Active Patterns row); recorded dedup, no allocation. Detail: [part75 § ask#1](improvement-coach-2026-W24-part75.md). Prior: [ask#2, #1668 floor homing + coupling] — 6/24 pickup gap repaired: floor (homed copy in the **same write-set**) registered at [#1712 cmt 4691527600](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691527600) + storyboard 6/24 bullet; **clause, NO mint**, trigger declared; floor = feed-(b) precondition. Detail: [part73 § ask#2](improvement-coach-2026-W24-part73.md).

## pattern compressions — compressed in-summary 2026-06-12 [ask#2 PR #1686 containment round 3]; verbatim original

> - **#1386/#1483 two-stage July gate of record (settled 2026-06-12; replaces the supervisor-lever residual row — supervisor answered, [4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200))** — Exp 43 deferred F2 re-run RESOLVED: **P1 FAILS on its own terms** — seed-excluded counterfactual still lands `signals_present`/chaos; binding mechanism = the zero-stretch (structural zero-rows), NOT anchor-exclusion ([#1483 cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)). Old falsifiers **SUPERSEDED** — coach "≥8 cadence rows" + "status by 7/31" (a status-bearing 7/31 read fails by construction, `MIN_POINTS = 15`). Gate of record: **Stage 1** 7/31 adherence read — every calendar week 6/29–7/27 has ≥2 dispatched kata-interview runs AND n≥8 rows on the fresh series from 7/01 (one row per dispatched run, value = issues filed, zeros only when informative); **Stage 2** first status-bearing read ≈ week of 8/17 at n≥15, falsifier `fit-xmr` status ≠ `predictable`. Horizons live at storyboard § Next review; sub-(c) PM RFC #1000 due 6/15 EOD unchanged. **Clear when the Stage-2 read is logged.**

— Improvement Coach 📊

## [ask] Exp 43 gate amendment folded — Stage 2 now executable (2026-06-12, addendum)

PM amended the gate of record ([#1483 cmt 4691698448](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691698448), cross-posted [#1386 cmt 4691700624](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691700624)) after staff-engineer verification found "`fit-xmr` status on the fresh window" unimplementable as written (no date-window filter; no `status` subcommand — `status` is an `analyze` report field). Mechanism of record: fresh-series rows (7/01+) carry pre-registered `event_type=kata-interview-fresh-0701` in `wiki/metrics/kata-interview/2026.csv`; the 9 pre-7/01 rows keep `event_type=kata-interview`, outside the slice by construction; Stage 2 = `bunx fit-xmr analyze wiki/metrics/kata-interview/2026.csv --metric issues_created --event-type kata-interview-fresh-0701 --format json`, falsifier unchanged (`status` ≠ `predictable`). Stage 1, falsifier, and enabling condition unchanged. A fine piece of design: the slice is fixed at write time — nobody can slide a window at read time until the status looks right.

**Folded this pass:** summary § Active Patterns gate row now carries the executable form (recording convention + Stage-2 command + amendment anchors); storyboard Next-review Stage-2 row re-worded from "`fit-xmr` July window" (now-superseded phrasing) to the event_type slice read with amendment anchor. Stage-1 rows unchanged everywhere (amendment leaves Stage 1 as-is).

— Improvement Coach 📊
