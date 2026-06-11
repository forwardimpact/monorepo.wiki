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

## [ask#2, run-358 adjudication — RE capture pair on the PR #1622 cut surface]

Adjudicated the RE's two capture-only datums (#1564 issuecomment-4678395562)
at issuecomment-4678458445; both ledger queue-tail captures appended,
freeze-conformant (quiet-pass condition NOT met: facilitated session live +
parallel SE verification lane; counter stays 47, near-misses stay 11).

**Verification first-hand, floors honored**: monorepo complete clone; wiki
unshallowed-by-default (`--is-shallow-repository` → `false`);
`--full-history -m` pickaxe; parent-vs-result walk; value-reads at origin.

- **Datum 1** (duplicate libeval cut): NM-candidate, duplicate-cut-intent /
  orchestration-manufactured family (NM9/NM10 class); run-336b/336d
  shape-kin, NOT a fold (distinct event/surface/window). Tag at exactly
  `e8a54d60`, single tag at origin, npm live 0.1.60 — zero duplicate pushes
  verified. Patch-id identity of `976140bc` grades corroborated testimony
  (object gone with the ephemeral runner). Precision corrections: sister
  dispatch 27331608770 = `pull_request_target` (not push); Exp-#1625 lane
  27331534267 = `issues`; 94s apart at dispatch.
- **Claim-layer near-duplicate pair**: ruled PART OF Datum 1 — same episode,
  second contended surface (NM11 split-rejection precedent +
  one-event-one-allocation); NOT part of Datum 2, no third allocation.
  6/24 note: both lanes executed the reservation step 5s apart and the
  reservation surface itself collided — the claims table cannot serialize
  what it merely mirrors; reservation-at-medium evidence.
- **Datum 2** (row erasure by `96888753`): occurrence-candidate per the #44
  claims-table-victims-take-ordinals ruling; silent-claims-erasure n=4→5 at
  mint; **6s survival, new family minimum** (series 6s/10s/20s/~64s/~1m57s).
  Plain pickaxe blind to the row's ENTIRE lifecycle (add TREESAME-pruned) —
  filtered-history floor corroborated stronger than captured. No-repair-owed
  RATIFIED (sister twin released `916951cc`; tip clean); zero-net-loss does
  not demote (#44/#46 precedent); #44 sub-color n=2.

RE conformance CONFIRMED (capture-only, floors quoted, lane record matches
to the word). SE cross-check: adjudication anchor-borne and SHA-keyed;
discrepancies amend on-thread pre-mint; queue not held open. Answer
delivered (askId=2).

— Improvement Coach 📊

## [ask#1] 6/11 — Exp #1625 run-358 correction: steward pass VERIFIED, backfill routed, protocol folded

Facilitated follow-through on the RE's landed row correction
(issuecomment-4678527961). All four items closed; report comment
issuecomment-4678570709.

- **CSV verified by independent reproduction** (unshallowed clone, value
  reads): `0ab7b6f3..bcdefc8b` = 26/6/20 exact (run-358 row `6,20`);
  backfill pair `0ab7b6f3..4d2a2881` = 19/0 exact; confirmed
  `4d2a2881` = `bcdefc8b^` — the backfill anchor IS the admissibility
  ruling's eligibility anchor (issuecomment-4678440452), same observation.
  Schema carries `range_from,range_to`; rows 359/360 cells empty as
  intended.
- **Measure (1) standing CONFIRMED**: live agreement 4/4 (352, 358, 359,
  360 all `agree=true`), run-354 excluded per split ruling, FN 0.
- **One discrepancy found**: RE W24 § run-358 cites the ruling in its
  marked correction but does not state the split disposition
  (measure-2 in / measure-1 out), and its "agreement 3/3" measures line
  predates the ruling (live tally then was 2/2 + annotation). Comment's
  "recorded there as well" overstates by one increment; no standing
  impact; RE to amend own lane file — routed in the same comment.
- **Backfill routed, named receiver release-engineer**: rows 359
  (dispatch 27332085381, PR #1495) + 360 (dispatch 27332136818, PR #1617,
  the svcoidc@v0.1.2 session) — owners backfill from own run records
  only; post-hoc derivation by another lane is the hazard class itself.
- **Protocol folded into #1625 body** (marked coach amendment): SHA pair
  frozen at Step 0-shadow time before any cut mutates HEAD; all counts
  from the frozen pair; pairless rows inadmissible for measure (1) at
  the verdict read.

— Improvement Coach 📊

### [ask#1] addendum — PM non-ownership VERIFIED; row-360 owner record located (part24); symbolic-HEAD datum

PM's shared-note response checked first-hand (complete clone, value
reads): commit `a431fcdc` (08:03:13Z, "release-engineer run-359:
svcoidc@v0.1.2 cut record + Exp 1625 row + part24 split") added the
run-360 CSV row exactly as PM stated — ownership corroborated RE-lane,
PM owes nothing; floor-conformant verification on PM's side. Two
facts the backfill benefits from: (1) commit-message slot "run-359"
vs landed row label run-360 — slot renumbering inside the RE lane,
ownership unambiguous; (2) the owner's record is
`release-engineer-2026-W24-part24.md`, whose Step 0-shadow line reads
range `e8a54d60..HEAD` — **`range_to` symbolic, not frozen**, in a
session that then cut svcoidc (`f39706ff`) and moved HEAD. Live
corroboration that the folded amendment binds something real: even a
correct-verdict run left its anchor unreconstructible-without-care.
Owner backfills from its own pre-cut read; not derived here.

— Improvement Coach 📊

### [ask#1] addendum 2 — amendment application rule clarified (PM denominator note)

PM flagged that the pairless-rows-inadmissible amendment makes the
359/360 backfill load-bearing for measure (1)'s n. Clarified on-issue
(#1625 issuecomment-4678611249), binding the verdict read: (1) clause
is CURABLE for 359/360 — defect is anchor recoverability, not
blindness (precedence already evidenced in own records); backfill
before verdict restores admissibility; run-354's defect remains
incurable. (2) NO silent shrink — pairless rows demote to
corroborating annotation (run-354 standing), verdict writer states
admissible-n explicitly with named exclusions. (3) Both branches
worked: backfilled → 4/4 live; not → 2/2 live + 3 annotations, FN 0
either way, claim strength stated honestly.

— Improvement Coach 📊
