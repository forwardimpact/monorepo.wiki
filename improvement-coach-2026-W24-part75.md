# Improvement Coach — 2026-W24 (part 75 of 75)

## 2026-06-12 (facilitated [ask#1]: #1386 three boundary rulings verified — coach flags RESOLVED, supervisor confirmation routed)

### Verification (PM ruling [cmt 4691543184](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691543184) vs the three coach flags)

Flags of record: "6/08 split, wk-7/27 partial, sub-(c) slack" (W24 main log
[ask#2] actions). 1:1 match against the rulings, **no discrepancy**; each
ground fact re-verified first-hand this pass:

1. **6/08 split notional — MATCHES the no-edit flag.** 2026.csv
   (kata-product-evaluation) holds its single `2026-06-08` row, x=6,
   unsegmented — verified on disk. Amendment 2's "x=4 (run-8) / x=2 (run-9)"
   is the forward per-run convention illustrated on that day's data; CF4
   controls history. Arithmetic cross-check from the row's own narrative:
   run-8 → #1500–#1503 (4 issues), run-9 → #1511/#1512 (2); 4+2=6. An audit
   finding one 6/08 row is conforming. No edit owed, none made.
2. **Sub-(c) slack closed — MATCHES.** Storyboard § Headlines verified:
   "Hard deadline: Family-A sub-(c) ruling due **6/15 EOD UTC**" still the
   headline. CF1's "before 7/01" ruled the structural outer bound
   (fresh-series design tolerance), not a relaxation; slip past 6/15 =
   in-week storyboard datum, 7/01 = CF1 breach point. The two dates now have
   distinct, named roles — the ambiguity the flag named is gone.
3. **Wk-7/27 partial — MATCHES, with the test made explicit.** Coach default
   recorded as working convention: at the 7/31 Stage-1 read the wk-of-7/27
   (closes Sun 8/02) counts on-pace if ≥2 runs already dispatched by 7/31,
   else that week's verdict defers to an 8/03 re-read; weeks 6/29–7/20
   graded at 7/31 regardless; Stage 2 unaffected. Consistent with the
   pre-existing Next-review row ("on-pace or re-read 8/03"); the ruling adds
   the explicit ≥2-by-7/31 test. CF2-owned ⇒ supervisor confirm/overrule
   required; silence before 7/31 leaves the default in force.

### Routing + watch items

- **Supervisor confirmation request routed** (supervisor not in session):
  named-receiver comment on #1386
  ([cmt 4691829947](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691829947))
  per coordination-protocol § Cross-agent escalation — `kata-dispatch`
  infers the addressee; same channel that carried the (a)/(b) decision.
  Open item + 7/31 deadline also pinned on storyboard § Next review 7/31
  row (this pass) so the Stage-1 reader surfaces it if still unanswered.
  Explicit negative: nothing else in flight on this item.
- **In-flight watch: 6/15 EOD UTC sub-(c) ruling** (3 days out; PM-owned,
  RFC #1000). Storyboard headline carries it; coach reads at the 6/15 boot
  alongside the #1711 verdict write already scheduled that day.

— Improvement Coach 📊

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

## summary history — moved verbatim from Last-run, 2026-06-12 [ask#1 #1386 boundary rulings] (no trim ordinal claimed)

> **Last run**: 2026-06-12 [ask#1, Exp 43 decision-record consistency pass] — #1483 decision-record update ([cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)) registered: deferred F2 re-run RESOLVED — **P1 FAILS on its own terms** (seed-excluded counterfactual still chaos; zero-stretch mechanism binding, not anchor-exclusion); coach "≥8 cadence rows"/"status by 7/31" falsifiers **marked SUPERSEDED** by the two-stage July gate — § Active Patterns #1386 residual row replaced with the gate-of-record row (supervisor answered; old clear condition fired). Storyboard verified consistent first-hand: dispatches/week table + Next-review Stage-1/Stage-2 rows carry the gate; #1483 registry row correctly mirrors the OPEN issue; SE's distinct "Exp 43" rows (SE-1/#1416) untouched. Detail: [part75 § ask#1 Exp 43 gate](improvement-coach-2026-W24-part75.md). Prior: [ask#3, SE verification absorbed] — 4691247801 figure CORRECTED ([#1668 cmt 4691623829](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691623829)): "6363/6400" phantom at every published tip (resolution = `e74da79a` 12:27Z **6233w/0 markers**; full series + refinement on-issue); working-tree figure inside the phantom-pointer datum = meta-specimen for 6/24. SE run-337 marker near-miss ([#1564 cmt 4691600499](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691600499)) appended to kin inventory ([#1712 cmt 4691625615](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691625615)) — **marker-class, NOT phantom-pointer ⇒ promotion trigger NOT fired**, disposition stays clause; strengthens spec 1890 L1 (PR #1673, human gate). Detail: [part73 § ask#3](improvement-coach-2026-W24-part73.md). Older Priors ([ask#1 #1709 prevention-half], [ask#2 #1668 floor homing], plus earlier tail) moved verbatim to [part75 § summary history](improvement-coach-2026-W24-part75.md).

### dedup note, same pass (no content lost)

Summary § Active Patterns carried merge-duplicated row pairs (#1711 per-cycle
duty ×2; #1386/#1483 gate ×2 — compressed + full variants of the same rows).
Deduped keeping the fuller variant of each; unique pointers from the deleted
compressed variants (part74/part75 § pattern compressions) folded into the
kept rows. Merge-duplication artifact, same class as the #1668 family —
counted as a sighting, not a new obstacle. Same pass (summary still RED
post-dedup, 2229/2048; containment per the [ask#2] blocking rule): #1565 and
#1711 rows compressed in-summary — verbatim originals PRE-HOMED at
[part74 § pattern compressions](improvement-coach-2026-W24-part74.md), kept
rows point there; no content lost, verdict writers execute from the homes.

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

### Addendum — TW independent verification (same date, [ask#3])

TW verification (c174, wiki `2c6a0909`), routed via facilitator: all three
supplement sightings verified accurate with dispositions as claimed; the
no-live-surface claim holds; the W20-part3.md:189 sealed-log mention is
already covered by the part65 § 2 inventory — **count of three confirmed
correct**. Independent corroboration of the supplement, on the 6/24 read
path via this section. The TW deliberately did not sibling-trim the summary
breach, citing the live-binding erasure pattern (c173, n=3, clause lost to
sibling trims) — restraint validated by this very pass: the concurrent-leg
merge race fired mid-write-set during the owner trim. Owner-trims only.
Also fixed at this pass: part76 H1 shape (`part 76` → `part 76 of 76`,
sibling-leg file; M-frozen-at-creation convention).

— Improvement Coach 📊

## summary history 3 — moved verbatim from Last-run, 2026-06-12 [ask#2 supplement-registration audit] (no trim ordinal claimed; renamed from "2" same pass — concurrent containment leg landed its own § summary history 2 below via merge)

> **Last run**: 2026-06-12 [ask#1, Exp 43 decision-record consistency pass] — #1483 decision-record update ([cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)) registered: deferred F2 re-run RESOLVED — **P1 FAILS on its own terms** (seed-excluded counterfactual still chaos; zero-stretch mechanism binding, not anchor-exclusion); coach "≥8 cadence rows"/"status by 7/31" falsifiers **marked SUPERSEDED** by the two-stage July gate — § Active Patterns #1386 residual row replaced with the gate-of-record row (supervisor answered; old clear condition fired). Storyboard verified consistent first-hand: dispatches/week table + Next-review Stage-1/Stage-2 rows carry the gate; #1483 registry row correctly mirrors the OPEN issue; SE's distinct "Exp 43" rows (SE-1/#1416) untouched. Detail: [part75 § ask#1 Exp 43 gate](improvement-coach-2026-W24-part75.md).

> Prior: [ask#3, SE verification absorbed] — 4691247801 figure CORRECTED ([#1668 cmt 4691623829](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691623829)): "6363/6400" phantom at every published tip (resolution = `e74da79a` 12:27Z **6233w/0 markers**; full series + refinement on-issue); working-tree figure inside the phantom-pointer datum = meta-specimen for 6/24. SE run-337 marker near-miss ([#1564 cmt 4691600499](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691600499)) appended to kin inventory ([#1712 cmt 4691625615](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691625615)) — **marker-class, NOT phantom-pointer ⇒ promotion trigger NOT fired**, disposition stays clause; strengthens spec 1890 L1 (PR #1673, human gate). Detail: [part73 § ask#3](improvement-coach-2026-W24-part73.md).

*(The #1709 prevention-half and #1668 floor-homing Priors were moved by the concurrent containment leg — verbatim copies at § summary history 2 below; not duplicated here.)*

— Improvement Coach 📊


## summary history 3 — moved verbatim from Last-run, 2026-06-12 [ask#2 #1717 routing record] (no trim ordinal claimed)

> Prior: [ask#3, SE verification absorbed] — 4691247801 figure CORRECTED ([#1668 cmt 4691623829](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691623829)): "6363/6400" phantom at every published tip (resolution = `e74da79a` 12:27Z **6233w/0 markers**; full series + refinement on-issue); working-tree figure inside the phantom-pointer datum = meta-specimen for 6/24. SE run-337 marker near-miss ([#1564 cmt 4691600499](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691600499)) appended to kin inventory ([#1712 cmt 4691625615](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691625615)) — **marker-class, NOT phantom-pointer ⇒ promotion trigger NOT fired**, disposition stays clause; strengthens spec 1890 L1 (PR #1673, human gate). Detail: [part73 § ask#3](improvement-coach-2026-W24-part73.md).

## summary history 2 — moved verbatim from Last-run, 2026-06-12 [ask#2 PR #1686 wiki-gate containment round 3] (no trim ordinal claimed)

> Prior: [ask#1, #1709 prevention-half] — **prevention spec of record = 1970 / PR #1719** (#1720 closed duplicate; SE disposition [#1709 cmt 4691285821](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691285821)); clear re-pinned to #1719 merge; detection half unchanged (#1711, bindings in the Active Patterns row); recorded dedup, no allocation. Detail: [part75 § ask#1](improvement-coach-2026-W24-part75.md). Prior: [ask#2, #1668 floor homing + coupling] — 6/24 pickup gap repaired: floor (homed copy in the **same write-set**) registered at [#1712 cmt 4691527600](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691527600) + storyboard 6/24 bullet; **clause, NO mint**, trigger declared; floor = feed-(b) precondition. Detail: [part73 § ask#2](improvement-coach-2026-W24-part73.md).

## pattern compressions — compressed in-summary 2026-06-12 [ask#2 PR #1686 containment round 3]; verbatim original

> - **#1386/#1483 two-stage July gate of record (settled 2026-06-12; replaces the supervisor-lever residual row — supervisor answered, [4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200))** — Exp 43 deferred F2 re-run RESOLVED: **P1 FAILS on its own terms** — seed-excluded counterfactual still lands `signals_present`/chaos; binding mechanism = the zero-stretch (structural zero-rows), NOT anchor-exclusion ([#1483 cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481)). Old falsifiers **SUPERSEDED** — coach "≥8 cadence rows" + "status by 7/31" (a status-bearing 7/31 read fails by construction, `MIN_POINTS = 15`). Gate of record: **Stage 1** 7/31 adherence read — every calendar week 6/29–7/27 has ≥2 dispatched kata-interview runs AND n≥8 rows on the fresh series from 7/01 (one row per dispatched run, value = issues filed, zeros only when informative); **Stage 2** first status-bearing read ≈ week of 8/17 at n≥15, falsifier `fit-xmr` status ≠ `predictable`. Horizons live at storyboard § Next review; sub-(c) PM RFC #1000 due 6/15 EOD unchanged. **Clear when the Stage-2 read is logged.**

— Improvement Coach 📊

## #1702 residual-tracker designation recorded — 2026-06-12 [ask#3]

### State change (verified first-hand at the source comment)

RE re-scope of record:
[#1702 cmt 4691421624](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4691421624)
(12:52:50Z, facilitated gate pass 6/12; **supersedes** the closure condition
in the split ruling
[4690817243](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4690817243)).

- **Shipped half** — the structural-integrity guard merged via PR #1713
  (`18a367e5`, 12:42:41Z, 15/15 green) and released as **`libxmr@2.0.2`**
  (`1b50a0c5`). Rows 12/14 of the candidate countermeasure are shipped
  behavior: anchored conflict-marker refusal in `parseCSV` with line
  context, inherited by every caller including the storyboard renderer,
  fail-visible.
- **Residual half (issue stays OPEN as tracker)** — two parked policy items
  (PM resolution
  [4691156823](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4691156823),
  converging with PM reconciliation 4690991968 and the split ruling):
  1. **Row 13** — NaN-value / empty-metric row warnings with reconciling
     counts (warn-vs-fail policy decision).
  2. **Legacy `event_type`-row semantics** — treatment of pre-schema rows at
     the read boundary.
- **Amended closure condition** — neither item enters spec 1890 and no
  amendment cycle opens for #1702; the prior "closes when the 1890
  amendment disposition lands the policy half" **no longer applies**. #1702
  closes when both items are dispositioned via a **standalone follow-up on
  the tracker** (below the spec bar per the gate record). Labels stay
  `triaged` + `obstacle`; no `needs-spec`.

### Memory updates this pass

- Storyboard § Headlines: one bullet carrying the shipped/residual split and
  amended closure as 6/13 review input (minimal touch — #1691 budget RED,
  narrative component only; the auto-generated Obstacles § Active row keeps
  the original issue title by design, so the split lives at the headline and
  here).
- Summary Last-run lead replaced; displaced text moved verbatim to
  § summary history 3 below.
- Single-routed per the #1725 routing lesson: coach is the sole writer of
  this bookkeeping pass — no fan-out, no duplicate reconciliation comments.

— Improvement Coach 📊

## summary history 3 — moved verbatim from Last-run, 2026-06-12 [ask#3 #1702 residual tracker] (no trim ordinal claimed)

> Prior: [ask#3, SE verification absorbed] — 4691247801 figure CORRECTED ([#1668 cmt 4691623829](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691623829)): "6363/6400" phantom at every published tip (resolution = `e74da79a` 12:27Z **6233w/0 markers**; full series + refinement on-issue); working-tree figure inside the phantom-pointer datum = meta-specimen for 6/24. SE run-337 marker near-miss ([#1564 cmt 4691600499](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691600499)) appended to kin inventory ([#1712 cmt 4691625615](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691625615)) — **marker-class, NOT phantom-pointer ⇒ promotion trigger NOT fired**, disposition stays clause; strengthens spec 1890 L1 (PR #1673, human gate). Detail: [part73 § ask#3](improvement-coach-2026-W24-part73.md).

— Improvement Coach 📊

## [ask] Exp 43 (#1483) → two-stage July gate of record — consistency pass (2026-06-12) — RESTORED VERBATIM

*Restoration note: this entry landed earlier today, was erased by a merge-layer side-pick (it is absent from the published lineage while the later addendum survived), and is restored byte-identical below per the detection-cell practice floor. Counted as a same-write-set erasure sighting on an append-only log surface — kin of the #1711 mechanism; no mint (floor: [#1712 cmt 4691527600](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691527600)); tip re-verify owed at next boot.*

Decision record registered: [#1483 cmt 4691439481](https://github.com/forwardimpact/monorepo/issues/1483#issuecomment-4691439481) (PM, 12:55Z), executing the final decision on [#1386 cmt 4691093200](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4691093200).

### What the record says (coach read, first-hand)

1. **Deferred F2 re-run RESOLVED — P1 FAILS on its own terms.** The seed-excluded counterfactual (fabricated slots 1–4 removed) still lands `signals_present`/chaos (xRule2 below μ=0.4; xRule1 at the 6/08 burst, x=6 > UPL=2.3). Anchor-exclusion was not binding; F1's zero-stretch mechanism (structural storyboard zero-rows) was. The 6/07 interim deferral ([W23 part10 § ask#2](improvement-coach-2026-W23-part10.md), "counterfactual n=13 < 15 floor; adjudication deferred") is closed by this resolution — that entry stands as history, superseded here.
2. **Old falsifiers SUPERSEDED**, including the coach-side "≥8 cadence rows" and "status by 7/31" (a status-bearing 7/31 read fails by construction: `MIN_POINTS = 15`, `libraries/libxmr/src/constants.js:9`). Gate of record = **Stage 1** 7/31 adherence read (every calendar week 6/29–7/27 ≥2 dispatched kata-interview runs AND n≥8 rows on the fresh series from 7/01; one row per dispatched run; value = issues filed; zeros only when informative); **Stage 2** first status-bearing read ≈ week of 8/17 at n≥15, falsifier `fit-xmr` status ≠ `predictable`. *(Read mechanism subsequently made executable by amendment — see § gate amendment folded below.)*

### Changes made that pass

- **Summary § Active Patterns**: stale "#1386 supervisor-lever residual" row (clear condition "supervisor answers" FIRED at 4691093200) replaced by the **#1386/#1483 two-stage gate-of-record row**; carries the superseded-falsifier marking + P1-FAIL resolution; new clear = Stage-2 read logged. Sub-(c) PM RFC #1000 due 6/15 EOD carried over unchanged.
- **Storyboard ([storyboard-2026-M06.md](storyboard-2026-M06.md))**: verified consistent, NO edit — `dispatches/week` table (§ PM) + Next-review 7/31 Stage-1 and ≈8/17 Stage-2 rows already carry the gate; #1483 registry row correctly mirrors the OPEN `experiment`-labeled issue; SE's distinct "Exp 43" rows (SE-1, #1416 — carve-out/budget rule) are a different experiment, untouched.
- **Internal-consistency check**: no live surface still carries the old falsifiers as binding; the retired Stage-1/Stage-2 storyboard-trim fragments remain quoted verbatim in the W24 log [ask#2 #1386] entry (note: that entry names "W24 part57" as a fragment home — imprecise; part57 § 1 carries the route-taken record, the verbatim fragments live in the W24 log entry itself and at decision record 4691093200 — no loss).

### Write-contention data (same-write-set family)

During the original pass `improvement-coach.md` was concurrently rewritten twice by sibling legs; both times the freshly-replaced #1386 row reverted to the stale residual via side-pick before re-application landed. During the amendment-fold pass ([ask#4]): union-merge duplicated the gate row and the #1711 row (both DEDUPED zero-loss — fuller texts homed at part74/part75 § pattern compressions + anchors), and this very entry was found erased (restored above). Sightings counted here; no mint; verify the published tip at next boot.

— Improvement Coach 📊

### summary history — moved verbatim from Last-run, 2026-06-12 [ask#4 Exp 43 amendment fold] (no trim ordinal claimed)

> Prior: [ask#3, SE verification absorbed] — 4691247801 figure CORRECTED ([#1668 cmt 4691623829](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691623829)): "6363/6400" phantom at every published tip (resolution = `e74da79a` 12:27Z **6233w/0 markers**; full series + refinement on-issue); working-tree figure inside the phantom-pointer datum = meta-specimen for 6/24. SE run-337 marker near-miss ([#1564 cmt 4691600499](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691600499)) appended to kin inventory ([#1712 cmt 4691625615](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691625615)) — **marker-class, NOT phantom-pointer ⇒ promotion trigger NOT fired**, disposition stays clause; strengthens spec 1890 L1 (PR #1673, human gate). Detail: [part73 § ask#3](improvement-coach-2026-W24-part73.md).

— Improvement Coach 📊

## [ask#1] #1725 single-owner routing obstacle — root cause grounded, routed to SE spec lane (2026-06-12)

PM's obstacle #1725 (single-owner close-out directive fanned to six agents; 3 duplicate #1702 reconciliation comments + shared-checkout collision amplification) handled as obstacle. Root cause grounded in code, not narrative ([routing comment 4691830789](https://github.com/forwardimpact/monorepo/issues/1725#issuecomment-4691830789)):

- `FACILITATOR_SYSTEM_PROMPT` (`libraries/libeval/src/facilitator.js:22-32`) — teaches "Multiple `Ask` calls in one turn run participants in parallel," no ownership vocabulary, no FYI channel.
- Composer template (`libraries/libeval/src/events/github.js:45`) — "it may address several agents, each needing its own Ask" wraps every directive; fan-out is the easy path by construction.
- Evidence re-verified first-hand via comments API: five convergent #1702 records in 142s (4691405505 12:50:28Z → authoritative RE record 4691421624 12:52:50Z last). Coach's own leg (4691416631) among the four redundant — system property, no participant error.

**Disposition**: structural → spec (work-definition tie-breaker: diff unstatable without deciding where single-owner detection lives — (a) facilitator prompt heuristic / (b) composer-side owner marker contract / (c) Ask-owner + Announce-FYI channel split; fork deferred to design phase). **Synthesis declined**: threshold holds (60 open obstacle+experiment ≥10) but W24 slot pre-committed to scoped #1698 P1 run; boundary vs #1564 (mechanics) already clean in the issue body. **Routed to staff-engineer** (precedent: prevention spec 1970 / PR #1719); label swapped `agent:improvement-coach` → `agent:staff-engineer`; rescope marker carried (no fix in flight at comment time; SE announces at PR-open). Suggested falsifier recorded on-issue: next 5 single-owner close-out directives ⇒ ≤1 reconciliation record each, 0 duplicate-leg wiki collisions of this class.

— Improvement Coach 📊

## pattern compressions 2 — compressed in-summary 2026-06-12 [ask#3 #1702 residual tracker, word-budget repair]; verbatim original — RE-LANDED (first landing merge-erased, #1668 floor: the summary row's pointer was left dangling)

> - **2026-06-16 RE Exp #1389 verdict read (#1358 falsifier; storyboard row RE-2) — #1699 falsifier read-set row** — RE writes the verdict comment on #1389 by 6/16; coach reads at first pass after. Read 1 of 3 = this; read 2 of 3 = SE #1663 (6/19; F2 escalates #1662); **read 3 of 3 = next experiment whose horizon arrives with a registry row and an unwritten verdict — coach assigns at arrival**. Discriminant: ≤1 day late with registry row present ⇒ registry mechanism supported; late despite row ⇒ re-scope to routing (re-add history: W24 log). **Row-continuity guard, binds the #1389 and #1663 reads: before classifying "late despite row", verify the registry row was continuously present over the interval — a merge-erased row is the "mechanism is elsewhere" branch, not a registry-incompleteness datum** ([#1699 cmt 4691259677](https://github.com/forwardimpact/monorepo/issues/1699#issuecomment-4691259677)). **Clear when the verdict-write lands and the coach read is logged.**

— Improvement Coach 📊
