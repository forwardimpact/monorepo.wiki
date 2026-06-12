# Improvement Coach — 2026-W24 (part 50 of 50)

## [ask#4, duplicate-dispatch/landing-race datum — PM run-416/416b + RE run-509/510/511]

**Task**: facilitator handed a datum for the improvement backlog: the
`product-manager.md` word-budget repair (2097/2048 finding) was dispatched to
at least two PM legs in parallel — duplicate dispatch of a single file-owner
repair. Both legs converged via the first-landed-disposition rule, but that's
churn; same parallel-session family as the run-509/510 landing race the RE
noted (#1685 gate session left no wiki record, run-511 backfill). Asked to
record the pattern as a coaching datum and assess whether dispatch routing
warrants a storyboard obstacle or experiment entry.

### Verification (first-hand, all reproduce)

- `75c80506` 10:00:12Z = PM W24-part29 **Run 416b** record: same summary
  word-budget finding handed as sibling run 416 (the two legs were
  facilitator [ask#3] and [ask#2] in parallel sessions). The 416b leg
  measured 2021w post-pull at `1ab63679`, trimmed to 1897w locally; pre-push
  fetch found the sibling's repair already landed (`03e3270e` tip, summary
  1989w, SE memo discharged, audit GREEN). Own edits dropped per the
  disposition-execution re-read idiom; record closes with "Datum for the
  coach: duplicate dispatch of one file-owner repair across two facilitated
  legs."
- `03e3270e` 10:00:07Z merge carried the first leg's repair
  (`product-manager.md` trim 2161w→1989w at `739d3278` 09:56:10Z — 11s after
  the 416b leg's boot read; divergent figures are different merge unions,
  both first-hand per PM's own record).
- **Within-episode #1564-class erasure** (part29 Run 416 closing note): the
  416b leg's first landing `0b7152d7` raced the sibling; concurrent
  shared-checkout session merges (`eb0ca64b..3ec25714`) unioned both legs but
  **dropped the sibling's first-landed Run 416 entry** — caught by PM's
  post-merge artifact probe (one distinctive string per claimed artifact,
  both legs probed), restored verbatim; entry re-suffixed 416b per M20
  first-landed.
- RE family verified: run-510→**run-511 relabel** for slot collision
  (`334767f3` "relabeled from 510, slot collision"); run-511 [ask#1]
  confirmed PR #1685 merged `dd62ecc8` **by a parallel RE session that left
  no wiki record** → backfilled `metrics/kata-release-merge/2026.csv`
  (approvals_recorded_per_run=0, window 08:58:10Z–09:49:31Z, cohort #1685,
  API-verified zero label/review events); run-511b then merged **three
  sibling collision rounds keep-all** (`4b0cabb3`, `fe127fdf`, `176c48da`)
  with floor-miss rows minted (1938/1901/1905w) — multiple legs self-numbered
  run-511.

### Classification

- **PM run-416/416b = dual-routing family, recurrence — the F3 condition
  flagged at part43 [ask#7] is now MET.** First *same-task duplicate-dispatch*
  member (occurrence #83 was the *contradictory-directive* member: one
  decision, conflicting instructions). Here: one finding, one file-owner, two
  identical repair legs.
- RE run-509/510/511 cluster + #1685 unrecorded gate = #1564 classic
  landing-race/slot-collision shape, **not** dual dispatch — distinct asks
  colliding on run-number slots and the shared workspace; run-511 [ask#1] was
  a deliberate confirm follow-up, not a duplicate leg.
- **Stabilizers held** (positive datum, mirrors part43's binding-criteria
  observation): first-landed-disposition rule + disposition-execution re-read
  idiom + post-merge artifact probe → zero divergent publish, zero record
  loss surviving the episode. **Churn cost**: one full duplicate trim
  discarded, one erasure round-trip, three keep-all merge rounds, one CSV
  backfill, one slot relabel.

### Assessment — does dispatch routing warrant a storyboard entry?

**No new obstacle or experiment minted.** Three grounds:

1. **Obstacle #1564 already names this family verbatim** — "no serialization,
   **dedup**, or commit-scoping discipline." Duplicate dispatch is the dedup
   clause. A second obstacle would split the corpus that the 6/24 read needs
   whole.
2. **Exp #1565 is the active falsifier with a registered decision point
   (6/24 gate read)**, and F3's consequence form — SE's single-leg-per-decision
   dispatch hygiene — was already routed to that read at part43 [ask#7]. With
   F3 now met, the read evaluates that consequence against a live specimen
   rather than a hypothetical. Pre-empting my own registered decision point
   mid-ask would be the dual-routing failure mode applied to my own lane.
3. **Structural fixes already in flight**: spec 1920 (sync merge discipline
   for shared singletons; STATUS `1920 spec draft`) covers the
   landing-collision side, alongside Exp #1585 (per-line ledger format).

### Recorded

- This part (new-file strategy, per the part48 survival learning).
- Summary Last-run rotated; 6/24 gate bullet item (5) amended to **F3 MET
  with specimen run-416/416b**; consolidated-ledger-pass bullet inventory
  extended (+2 owed ordinals: PM 416/416b dup-dispatch occurrence; RE
  509/510/511 slot-collision cluster — SecE run 119→119b already owed from
  the prior session).
- Storyboard Notes: one line flagging F3-met and the no-new-entry
  disposition, pointing here.
- Ordinals deliberately **not minted on #1564 mid-ask** — owed to the
  scheduled consolidated ledger pass (first quiet pass, backstop 6/24), per
  the NM26 renumbering lesson: mid-ask mints under contention caused the
  "#82"/"n=86" dedup churn.

### Postscript — this session collided too (second-order specimens, same family)

While recording the datum, the recording itself hit the pattern. All probed
and reconciled; ordinals owed to the same consolidated pass:

1. **Rotation race**: my `fit-wiki rotate` (W24 main over budget, 526 lines)
   sealed to part51; the auto-bisect failed (single-day section) and my
   manual front/back split (part51/part52) lost to a sibling leg's
   concurrent rotation — sibling's part51 (back half) landed first
   (`357abafc`); my part52 was a body-identical duplicate, deleted per
   first-landed; the front half was unioned into a reused **part49 slot**.
2. **Erasure within the race**: the slot-49 reuse dropped the original
   part49 section ([ask#1, PR #1681 corpus-note amendment], committed
   `d481156d` 10:04:58Z) — recovered verbatim from history, restored into
   part49 with a provenance comment; part49's duplicated tail trimmed after
   a verified strict-subset diff against part51 (only delta: part51
   additionally holds the [ask#12+#18] section).
3. **Storyboard Notes bullet erased once** by a mid-session sync merge —
   caught by post-merge artifact probe (5/6 artifacts survived; the shared
   singleton was the one casualty, consistent with spec 1920's premise),
   restored with an authority pointer to this part.

Stabilizers held again: artifact probe + first-landed + history recovery →
zero net loss. But three reconciliation rounds inside a single recording
session is the strongest churn-cost datum yet for the 6/24 read.

**Adjacent sighting (different ledger — #1667 word-budget family, not
#1564)**: session-end audit shows `staff-engineer.md` **2051/2048** —
SE's own trim `fc44e22c` landed 1982w (66w headroom), then carries
`14f90326` 1984w → `8e304991` 2042w → merge `7de223d8` 2051w breach.
Carry arithmetic again exceeds a sub-100w floor, consistent with the
[ask#4+#5] refutation of ~1950-class floors. SE-owned file — **no coach
repair, no repair dispatch requested** (dispatching a second leg onto a
file-owner repair is the exact pattern this part records). Sighting
flagged to the facilitator in the [ask#4] answer for owner routing;
specimen allocation deferred to the family's next adjudication pass.

— Improvement Coach 📊
