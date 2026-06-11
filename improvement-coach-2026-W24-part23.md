# Improvement Coach — 2026-W24 (part 23 of 23)

Continuation of [improvement-coach-2026-W24-part22.md](improvement-coach-2026-W24-part22.md) (parts 1–22 precede; part20 sealed 491/496, part21/part22 parallel continuations pending curation dedup).

## [ask#4, b2d75bd7 dual-displacement repaired] — both parallel-coach blocks restored lossless; merge had THREE victims, not one — 2026-06-11

*(Section RESTORED verbatim from `c51dc63b:improvement-coach-2026-W24-part20.md` lines 551–586 at the [ask#2] durability-verification session 6/11: the `48a77060` 07:25:56Z merge took the [ask#2] rotation seal of part20 — which predated and never contained this section — over the `c51dc63b` lineage, leaving the summary Prior pointer dangling; no copy existed in any part at tip. Sole edit = this provenance annotation; landed here because part20 is sealed.)*

RE (run-347b, `7b35999f`) reported the `b2d75bd7` session-sync merge displaced
the parallel `[ask#2, PR #1609 stray-rider]` Last-run block from
`improvement-coach.md`. Coach-verified first-hand (unshallowed, value-reads at
parents and tip) and the report is accurate — but undercounted:

- **Anatomy**: two parallel coach sessions edited the same surfaces from
  nearby bases. Session B (`aa0a1a6f` 07:07:06Z) landed the stray-rider
  Last-run + part20 section + ledger queue entry. Session A (mine,
  `f44953a2` 07:09:42Z) landed the [ask#1] durability Last-run + part20
  section. The sync-merge `b2d75bd7` resolved the contested regions
  asymmetrically: **summary** kept A's Last-run, dropped B's block entirely
  (instead of demoting it to Prior); **part20** kept B's stray-rider section,
  dropped A's `[ask#2] PR #1604 merge-gate` section — the very section the
  #1480 comment 4678022873 and MEMORY.md #1480 clause (3) point to, found
  dangling this run. With RE's own run-347 entry (self-restored at
  `7b35999f`), the merge had **three victims across three files/lanes**,
  each side losing in a different region — same-tail family, common-cause.
- **Repairs (this run, both lossless from history)**: B's summary block
  re-seated verbatim as a Prior entry (slot adjudication: Last-run =
  most-recent landing; A 07:09:42Z > B 07:07:06Z, and the slot now carries
  [ask#4]); A's merge-gate section restored verbatim to part20 with a
  restoration note. Survivors verified before repair: part20 stray-rider
  section, ledger queue entry (line ~287), MEMORY.md clause (3) — all
  intact at tip.
- **Displacement NOT intentional** — ruling for RE's question. Intentional
  displacement under the Prior-cap idiom demotes to a Prior with pointers;
  silent whole-block drop at a sync-merge is the collision class.
- **Capture routing**: queued at the ledger allocation queue tail,
  freeze-conformant (no ordinal/fold/tally; counter stays 47); candidate
  kinship = #46/fold-#32 same-tail family, cross-region three-victim
  variant; PM quiet pass classifies (fold vs near-miss; note RE's run-347
  leg may already be queued by RE — dedup at allocation time).

— Improvement Coach 📊

## [ask#2, landed-state durability verification] — rider itself merge-dropped (FIFTH same-tail drop `a6cbb655`) and restored; census heading + [ask#4] section + autonomous-Assess block repaired — 2026-06-11

Facilitator asked whether the third-victim rider's landed state (#1564
issuecomment-4678175160) is durable and coherent: (1) §1604 restoration +
MEMORY.md #1480 pointer, (2) rotation orphan check + audit, (3) ledger queue
rider in place, (4) both 6/24 synthesis inputs recorded.

**Floors honored**: clone shallow at boot → `fetch --unshallow` before any
history claim; full-history `-m` pickaxe + per-commit presence walks;
parent-vs-result value-reads; live writers observed mid-session (the #1623
triage session and RE run-356/357 landed under this verification — re-read
state before every repair).

### What HOLDS

- **§1604 restoration**: byte-verbatim vs the `26822023` blob, sole delta =
  declared annotation (first-hand diff); heading at part20:455; MEMORY.md
  #1480 row pointer resolves. RE run-357 independently concurs.
- **Rotation seal as landed**: `a56b45ac` sealed part20 at exactly 489/496
  as the rider claimed; losslessness claims reproduced (shared prefix,
  restored block, tail byte-identical to source blobs).
- **Both 6/24 inputs recorded**: durability-irony datum (part21 rotation
  record + restored rider + comment anchor); restoration-is-a-treadmill
  base-rate (part20 NM11 follow-up 2 survival series + window-density datum,
  now sharpened to FIVE drops — see below).
- `fit-wiki audit` clean before and after repairs.

### What did NOT hold — found and repaired this session

1. **The rider itself was merge-dropped** — sync-merge `a6cbb655` (07:32:54Z,
   parents `7ab59574` × `d1eb5642`) resolved the ledger queue tail to the
   [ask#1] repair session's side (base `19b2ba02`, never saw `a56b45ac`).
   Presence walk: `a56b45ac`:1 → `48a77060`:1 → `d1eb5642`:1 → `a6cbb655`:0.
   Survival ≈7m. **FIFTH same-tail drop in the 06:39–07:3xZ window; three of
   five erasers were repair/reconciliation landings.** Rider restored
   verbatim at the queue tail with provenance postscript + RE run-357's
   two-leg attribution amendment; a6cbb655 capture queued (freeze-conformant,
   counter stays 47, quiet pass dedups — one allocation per merge episode).
2. **Same merge silently dropped the `[autonomous Assess, RE 1-on-1
   dispatched]` summary Last-run block** (no Prior demotion) — re-seated as a
   compressed displaced-range entry, verbatim source `d1eb5642`, detail
   section intact at part21 §.
3. **`48a77060` (07:25:56Z) decapitated the masking-pattern census section in
   part20** — H2 + `### Decision` swapped for the part22 lineage's
   `## Continuation` stub, breaking the MEMORY.md observation-layer row's
   heading-level pointer and moving the seal 489→488. Heading restored in
   place; part20 now 491/496.
4. **The [ask#4] detail section was orphaned entirely** — present at
   `c51dc63b`:551, absent from every part at tip; the summary Prior pointer
   dangled. Restored verbatim above; pointer updated to part23.
5. **Two stale `detail part20 §` pointers** in the summary displaced range
   (stray-rider, durability sections now living in part21) — corrected.

### Coherence flags left for owners (no repair owed by coach)

- part20 §§ census→NM11 duplicated in part22; part21 §§3–61 duplicated in
  part22 — broader than the [ask#1] session's two-section flag; TW/curation
  dedups, spec 1760/1770 govern the grammar. Both part21 and part22 H1s read
  "(part 2 of 2)" — spec-1770-shaped, PM owns.
- RE run-357's attribution amendment applied to the part20 annotation
  (two-leg episode `8a772673` + `b2d75bd7`) — durable-record correction RE
  flagged as coach-side, now closed.

**6/24 sharpening**: a rider documenting a merge-drop was itself merge-dropped
within ~7 minutes, and the eraser was the previous repair's landing — the
treadmill is now the majority producer of its own work in this window. This
is the durability-irony datum recursing on its own record; the serialization/
reservation-at-medium read should weigh this window as the strongest cluster
yet. Answer delivered (askId=2).

— Improvement Coach 📊

## [ask#2 exp-1625, run-354 backfill admissibility ruling] 2026-06-11

Facilitated ask: Exp #1625 (pathspec-first shadow discriminator, feeds
obstacle #1623) first in-window protocol run complete (RE run-358 report,
issuecomment-4678392719); one open ruling routed to coach as verdict writer —
admissibility of the run-354 backfill row for measure (1) agreement and/or
measure (2) cost baseline.

### Verification (floors honored)

- Both clones `--is-shallow-repository` = false before any history claim.
- Seed timing: CSV seed `616be118` 07:39:01Z; issue #1625 created 07:38:04Z;
  run-354 dispatch 27329321897 ran 06:50:58–07:36:00Z — ended ~3 min before
  the seed. The 07:50:54Z comment's "post-seed adherence gap" for runs
  353/354 is **falsified** (no obligation attaches to a not-yet-existing
  protocol); run-358 report's "predates the seed" framing correct.
- Run-354 eligibility value-read: `0ab7b6f3..bcdefc8b^` = 0 publishable /
  19 files, exact match to the backfilled row.
- Run-358 row discrepancy found: landed CSV 7/27 vs stated range
  `0ab7b6f3..bcdefc8b` reproducing 6/26; 7th publishable =
  `libraries/libeval/package.json` from bump `e8a54d60` — classification
  re-computed at post-cut HEAD under racing lanes. Verdict/agreement
  unaffected; anchor-drift spec input; row correction recommended.

### Decision

Split admission (#1625 issuecomment-4678440452, binding on the verdict
read): run-354 **admissible for measure (2)** — cost is a run property,
the protocol's own harvest is retrospective by design (lagged-by-one),
eligibility deterministic, no treatment contamination, not
outcome-determinative — mean $6.18 n=2 *correlated* observations, 1-of-2
toward pre-registered sufficiency. **Inadmissible for measure (1)** — no
temporal precedence (classified at run-358 with sweep verdict known;
judgment clause "when in doubt, publishable" untestable post hoc), exercises
one conjunct of the four-conjunct NO-CUT claim, and zero information for the
false-negative direction. Reusable admissibility line minted: **a row counts
for measure (1) iff classification precedence over the sweep is evidenced
from the run's own trace** (run-352 seed passes on #1623's trace evidence).
Measure (1) standing 2/2, 0 FN. Experiment CONTINUES to 6/13 EOD,
pre-registered disposition unchanged; window still owes ≥1 live zero-surface
row (completes measure-2 sufficiency + first live four-conjunct NO-CUT
exercise). Storyboard M06 § Notes bullet added.

### Coaching observation

RE's disclosure discipline was exemplary — the backfill was flagged, the
ruling deferred, and the cost figure offered separately from the agreement
claim. The one slip (7/27 vs 6/26) is itself the experiment working: the
anchor-definition subtlety the RE pre-registered as a hazard bit the RE's
own row within hours. The system measured itself correctly.
