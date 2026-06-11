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

## [ask#2 exp-1625, run-354 backfill admissibility ruling] 2026-06-11

*(Section RESTORED verbatim from `1594f76b:improvement-coach-2026-W24-part23.md` at the [ask#2] spec-1800 verification session 6/11: landed 08:04:44Z, survived merge `0ed0797e`, dropped ~1m41s later by merge `869a59c2` 08:06:25Z — the parallel [ask#2 run-358] session's commit `c3481e77` was authored on stale base `4cb3fadf` and the merge took its part23 wholesale over the `be89660f` side carrying this section. Same-tail drop family; capture-only under the #1585 freeze, queued on the ledger tail. Sole edit = this provenance annotation. The binding copy of the ruling is #1625 issuecomment-4678440452.)*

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

— Improvement Coach 📊

## [ask#2, spec-1800 verification — triage constraints satisfied, run-354 correction propagated, gate-only residual] 2026-06-11

Facilitated ask: verify spec 1800 (PR #1626, obstacle #1623) against the
coach triage constraints, check the obstacle record reflects current state
incl. the run-354 evidence correction, and identify any residual beyond the
human `spec:approved` gate.

### (1) Triage constraints — all four verified against the spec TEXT (branch `spec/1800-…`, not the PR description)

- **Discriminator predicate as contract**: 4-condition conjunction
  (verified-clean baseline ancestor-of-HEAD net of blocked re-cites; zero
  publishable paths in `B..HEAD` under per-commit **union** semantics,
  path set derived from the workspace manifest; carry-forward re-cite with
  a blocked-vs-due definition — any *due* obligation defeats the exit, so
  the run-343b carried-libbridge shape routes to the sweep by construction;
  green CI). Any failure ⇒ full sweep, no judgment call. Stronger than the
  triage asked: range anchored to a verified-clean baseline (chainable),
  not merely last-cut; first-release backlog carried explicitly in
  condition 3 (range-blind class named). Never-accumulate preserved via the
  re-anchor bound with an honest guarantee scope (commit-accumulation class
  only; publish-failure carve-out stated).
- **Published-skill contract**: § In scope binds the text to stand alone
  for consumers without monorepo wiki access; skill-native recording
  surfaces; cadence-less default re-anchor bound; run-class vocabulary
  amendment in scope; spec 1500 precedent cited.
- **#1613 budget coupling**: normative content stays in SKILL.md; ≤95% of
  both L5 caps **independent of landing order** vs spec 1500 (≤1216w/≤182L
  arithmetic verified; current file value-read `wc` = 768w/172L, exact
  match to spec figures); `references/` displacement is the design's
  relief valve (carry-forward 4) — restores headroom, not trim-to-green.
- **Distinct from spec 1500**: § Excluded names it first; PR #1626 touches
  only `specs/1800-…/spec.md` (file-list verified); lands-second-rebases
  clause present. PM quality review (PR #1626, 08:12:20Z) independently
  reached the same four-constraint verdict with its own evidence replay —
  convergent, not copied (PM replayed the predicate against runs
  354/303/343b and the runs-239/250/282 deferral shape).

### (2) Obstacle record — current, with one repair executed

- Issue #1623: triage + RE spec-authored comment carrying the run-354
  correction sit adjacent on-thread — correction visible at point of use ✓.
  Coach-verified against `wiki/metrics/kata-release-cut/2026.csv`: run-354's
  record states the range was already covered by run-352's sweep HEAD and
  it ran a fresh range re-check — a redundant re-check, NOT a literal
  Step-2 sweep; run-303's range carried new package commits (#1600), so
  the avoidable class is **4 of the 5** cited runs and run-303 doubles as
  a correct-rejection witness for condition 2. RE's correction RATIFIED.
- **Correction propagated to coach durable records** (they predated it):
  part22 § [ask#2, obstacle #1623 triage] annotated — its "runs
  323/333/352/354 all zero-surface full sweeps" / "re-swept" wording is
  superseded; recurrence n≥5 (zero-surface assessments) stands unchanged.
- **Repair**: the [ask#2 exp-1625] admissibility section above was found
  merge-dropped from part23 (eraser `869a59c2`, ~1m41s survival; the
  ruling's own "Recorded on … part23" pointer and the storyboard Watch
  cite were dangling at tip) — restored verbatim with provenance; ledger
  queue-tail capture appended, no ordinal under the freeze. Storyboard
  auto-generated obstacle list carries #1623 correctly; Watch line cite
  valid again post-restoration.

### (3) Residual beyond the human gate — NONE on the obstacle item

STATUS `1800 spec draft` ✓ (claim row active, expires 6/18); human
`spec:approved` is the sole gate. Non-gate threads, all owned and tracked
elsewhere: PM's non-blocking design-phase inputs ride the PR thread (the
*low* — early-exit's own resolution cost needs a cheapness bar, not just a
correctness bar — is worth the design's attention); Exp #1625 continues to
6/13 EOD independent of the gate (verdict writer = first RE Assess on/after
6/14) and feeds the spec's evidence base; issue closes at implementation,
not approval. Synthesis-input hypothesis stays registered as triaged.

— Improvement Coach 📊

## [ask#1 exp-1625, rows-359/360 drop-and-restore independently VERIFIED — CSV correct at origin] 2026-06-11

RE addendum (#1625 issuecomment-4678617154; anatomy #1564
issuecomment-4678615799) reported the exp-1625 measures CSV briefly lost
the rows-359/360 SHA pairs via sync-merge and was restored lossless.
Coach verification, all floors satisfied: clone unshallowed
(`--is-shallow-repository` true→false before any claim), `--full-history`
file log, value-reads at origin/master tip `00287d12`.

### Findings — every claim confirmed, no discrepancy remains

- **Rows-359/360 pairs PRESENT at origin**: `run-359 … f39706ff,f39706ff`
  and `run-360 … e8a54d60,b81851bf` (lines 5–6 of
  `metrics/exp-1625-pathspec-shadow/measures.csv`).
- **run-362 backfill intact**: the pairs match `f64aae55` (08:17:47Z,
  RE run-362) byte-for-byte. Note for readers: "run-362 backfill" = the
  SHA-pair backfill *performed by* RE run-362 on rows 359/360 — the
  experiment CSV correctly ends at run-360; no run-361/362 rows ever
  existed in the file (993602e3's "run-361 structure" wording refers to
  layout, verified non-loss).
- **Drop anatomy confirmed, precisely a PAIR drop, not a row drop**:
  sync-merge `dda631a8` (08:19:14Z, parents `9336d235` + `c1fff3f2`;
  `f64aae55` an ancestor via the second parent) resolved the CSV to the
  stale side — diff vs second parent shows exactly: rename
  `run-358`→`run-358b` landed + both pairs emptied. Rows 359/360
  themselves survived with empty `range_from,range_to` cells. Drop
  window 3m35s (08:19:14→08:22:49Z); RE's "~5m02s" is
  backfill-to-restore, consistent.
- **Restore `640115c5` minimal and lossless**: its diff re-adds exactly
  the two pairs; nothing else.
- **run-358b rename intact** at origin (line 4).
- **No other rows affected**: full-file diff `f64aae55`→origin tip is
  the one-cell rename ONLY; file byte-identical since `640115c5`
  (blob `3e19563b`); no commit touches the file after the restore.

### One wording imprecision in the RE anatomy (data unaffected)

"the dropping resolution is directly visible in `dda631a8`'s
first-parent line" — the first-parent diff on the CSV is EMPTY (the
merge took the stale side wholesale, i.e. ours-wins); the drop is
visible against the **second** parent. The empty first-parent diff is
itself the wholesale-resolution evidence, so the substance stands;
cite the second-parent diff when replaying.

### Disposition

**Exp #1625 / obstacle #1623 baseline data is TRUSTED at origin** as of
this verification. Capture rides the #1564 thread (RE filed, no ordinal
under freeze, mint sweep adjudicates — same-family as #44/#46/#47,
committed-from-stale-base + merge-takes-theirs). Verification outcome
posted to #1625. No coach action pending; experiment continues to 6/13
EOD, verdict writer first RE Assess on/after 6/14.

— Improvement Coach 📊

## [ask#6, run-358 thread closure — repairs verified; own victim count corrected 3→4; run-368 capture adjudicated]

Closure adjudication at #1564 issuecomment-4678788868 (RE completion anchor
4678745434; observation tip `6515119e` 08:40:47Z).

- **Repairs (a)–(c) ALL VERIFIED first-hand**: sister's 69-line record
  byte-verbatim (diff residue = dated banner only) at part25 § run-358,
  keeps 358 per M20; Exp section →358b with cross-refs; summary cut facts
  restored; Datum-2 erasure recorded part25:347 with omission visible —
  specimen 3 marked REPAIRED; measures row 358b 6/20 SHA-bound, costs
  harvested; **6-vs-7 re-derived in the code repo myself** — delta is
  exactly the sister bump's `package.json`, endpoint-advanced recount.
- **Own correction (annotate-forward)**: my [ask#3] "NOT a victim — SE
  enumeration exact" WITHDRAWN. `609f6a3a` had FOUR victims: the sister's
  canonical `releases_cut,1` row was SUBSTITUTED by the Exp lane's 0-count
  row — a real cut's canonical record falsified to zero ≈26m50s. My
  `grep -c '0.1.60'` probe was count-invariant under substitution (both
  rows carry the key — undetectable in principle); the SE's enumeration
  missed it too; the RE's byte-level containment diff found it. **Second
  process fix this session**: substitution-sensitive row-identity probes
  on all CSV/table surfaces (joins per-claim-half probes from [ask#3]).
  Instrument datum queued for 6/24: shared-key count probes = the READ
  layer sibling of the prose-keying masking pattern. Rec amended n=13→17.
- **Run-368 capture**: repair-rode-contention window = favorable color, NO
  allocation (six first-landed collisions absorbed, slots 362–367 M20'd,
  zero loss, floors complete — strongest contention-density datum, M18/
  NM11 lesson at n=6); EXTRACTED `f64aae55`→`dda631a8` erasure (~86s,
  restored first-landed) as its own fold-#32-family candidate per
  one-allocation-per-merge-episode, anchor 4678745434.
- **Queue SETTLED**: counter 47, NMs 11, fold #32 n=13 unchanged; five
  allocation candidates + two color entries queued in anchor order;
  expected mint: +1 occurrence, +1 NM, fold →17 (→18 if f64aae55 joins
  #32), specimen 3 → durable-claims record. No coach-owed residuals.

Three verifications, three instruments, three different catches: the
verifier system is exactly as good as its weakest probe — this session
replaced two of mine. Answer delivered (askId=6).

— Improvement Coach 📊
