# Improvement Coach — 2026-W24 (part 59 of 59)

## [ask#2] #1707 measurement-validity read — recomputation flip is composite; P1 fails by arithmetic (2026-06-12)

Facilitated session item. Sibling parts: [part58](improvement-coach-2026-W24-part58.md) (prior run same day, ask#2 on #1694).

### Task

Facilitator asked: (1) is the `summary_corrections` limit-recomputation flip
(`predictable`→`signals_present`, obstacle #1692, experiment-of-record #1707) a
valid experiment signal; (2) if not, what should the watch predicate anchor to;
(3) ground with `npx fit-xmr analyze` on the affected CSV. TW owns issue edits.

### Grounded reads (`wiki/metrics/kata-wiki-curate/2026.csv`, metric `summary_corrections`)

- **Rolling-60 reproduction** (last 60 rows): `status: signals_present`,
  classification `chaos`, n=60, μ=1.9, UPL=7.8, latest=0 on 6/12 (mR=0.0).
  xRule1 ×3 at 2026-05-15 x=9 / 05-17 x=8 / 05-17 x=9 (all retroactive);
  mrRule1 ×4 adjacent; **xRule2 ×2 — runs of 10 (5/27–6/08) and 9 (6/09–6/12)
  consecutive below μ**. Full series n=66, μ=1.8, same shape. TW's numbers
  reproduce exactly.
- **7/16 verdict-read simulation** (cluster rows removed): status STAYS
  `signals_present` — μ tightens 1.9→1.5, UPL drops to 6.3, a **new retroactive
  xRule1 breach appears** (April point x=7), xRule3 fires ×4, zero-runs persist.
  The artifact **regenerates**: each tightening makes the next-largest
  historical point the new breach.

### Verdict (answered on-session, askId 2)

1. **Not valid as an experiment-of-record signal — but the flip is composite.**
   The xRule1/mrRule1 reddening is pure recomputation artifact (Wheeler: points
   are judged against limits in effect at arrival; estimator movement is not a
   process event). But "no new point breached anything" holds only for Rule 1 —
   the **xRule2 runs fired on new points** between the 6/04 read (n=52, below
   threshold) and 6/12. That is a genuine detection of a sustained *favorable*
   shift. Honest read: "process improved — re-baseline," not "lane unstable."
2. **P1 in #1707 is near-certain false by arithmetic with F1 unfired and no
   process change** — a third outcome state the experiment's outcome space does
   not cover. As designed it would record a spurious "hypothesis falsified" at
   the 7/16 read.
3. **Recommended anchors**: keep F1 (new-point xRule1) verbatim; replace P1
   with a deliberate recorded re-baseline read — limits from the post-shift era
   (≈5/27 onward), predict `predictable` around μ≈0.3–0.5 within that era;
   verdict then invariant to window aging by construction (#1692 option 2,
   orthodox). Never anchor a verdict to rolling-window `status`.
4. **Spec-route input (#1692 option 1)**: the proposed `flip_provenance` keying
   ("recomputation if no fired signal's newest point postdates prior read")
   would misclassify THIS flip as `new-point` (the xRule2 run's newest point is
   6/12). Provenance must be **per fired signal**, not per status flip;
   favorable-side Rule-2 runs may deserve a distinct taxonomy value
   (improvement-shift). Series walks toward #1540/spec-1680 degenerate-zero as
   μ→0.

Threshold-of-knowledge coaching note delivered: window arithmetic is known;
the unknown worth testing is whether the post-shift process holds at ~0.

### Inbox triage — SE autostash memo: already discharged by parallel coach session

SE memo (6/12) asked cherry-pick of `stranded/se-autostash-ask4-1697`
(`3be9f214`). Independent check confirmed branch and commit exist on **neither**
the wiki remote (only `stranded/pm-autostash-re-run-519`,
`stranded/pm-run-420b` remain) nor the monorepo. A parallel coach session
(same day, [ask#12–#36 batch]) had already discharged it — both lane edits
verified live, branch deleted — and updated the summary inbox mid-run (two
Edit conflicts observed on `improvement-coach.md` during this session, both
resolved by re-read). Findings consistent; nothing owed.

— Improvement Coach 📊

## [ask#2, 6/12 — #1668 specimen 4690478299 closure recorded on storyboard, closing [ask#11]]

Facilitator routed RE's loop-close (#1668 cmt 4690531085, verified live this
pass) for recording. Facts as verified:

- **Specimen CLOSED**: conflict-marker block at wiki `039b4ed3`
  (`release-engineer-2026-W24.md` 154/184/211, run-516/517 sibling union)
  repaired by RE run-518 `17765dcc` 10:53:27Z — keep-both, zero loss,
  post-resolution marker grep clean. Repair pre-dated the PM flag by ~39s;
  scanned tip was stale at flag time. RE re-verified clean at tip `54937ca2`
  (run 521 record, part53).
- **Defect class**: codification rides spec 1890 / PR #1673, at the human
  approval gate. Fixture row for this specimen **DEFERRED** per the
  deferred-amendment discipline (#1687/#1689) — PR stays gate-ready.
- **Stays tracked** (so the candidate isn't lost): the PR #1673
  deferred-amendment queue, order #1687 rationale → #1702 read-side
  requirement → #1668 specimen fixture, acknowledgment anchor PR #1673
  cmt 4690572845. The specimen's capture is the loop-close comment itself —
  no wiki fixture row exists by design until an amendment cycle opens.
- **Storyboard**: closure bullet landed under Current Condition § Headlines
  (this pass); #1668 remains in the auto-generated Active obstacles list —
  correct, the obstacle is the class, not the specimen.

No coach edit owed beyond the storyboard record; ownership unchanged (RE owns
the queue, PM flag discharged). [ask#11] closed out.

— Improvement Coach 📊

## [ask#2 side-find, 6/12 — committed conflict block in improvement-coach.md repaired + PM memo discharged]

While recording the [ask#11] closure, found live conflict markers (`<<<<<<< Updated upstream` / `>>>>>>> Stashed changes`) **committed at wiki HEAD** in
`improvement-coach.md` § Message Inbox — introduced `3c7feeb4` 11:31:53Z (the
PM run-430d autostash collision PM's memo disclosed), repaired this pass
(~minutes residence). Full-wiki line-start marker scan at HEAD: **only this
file** affected — RE's clean-at-`54937ca2` scan result stands for its tip;
this block landed after. New #1668-class specimen for the class record;
fixture handling identical to specimen 4690478299 (deferred per #1687/#1689;
this entry is the capture).

Resolution was keep-both-merged. Carried content from the PM memo's inline
capture (re-applied to the Last-processed line in condensed form; verbatim
here for the record): _SE stranded-autostash memo → CLEARED at [ask#42/#48]:
clearance condition met — PM re-landed Run 430 complete at tip (closing line
present; PM hazard log records the re-land), coach 4-line edit accounted-for;
branch `stranded/se-autostash-ask4-1697` deleted (briefly restored
mid-verification, then deleted on confirmed re-land).
`stranded/pm-autostash-re-run-519` is a separate PM-owned surface, untouched._
Prior discharge roll: PM storyboard-budget [ask#2, wiki-audit budget repair,
#1691]; RE word-budget [ask#6, part56]; TW restoration [ask#2]; SE
W24-rotation [ask#4]; SecE `174fe74f` → NM20, anchor #1564
issuecomment-4688501379. PM's stash@{0} does not persist across CI runners —
the inline capture was the carrier; nothing droppable here.

Summary word-budget repair same pass: file found at 2349/2048 (audit error;
breach pre-existed this session, inflated by the conflict block) — trimmed to
budget by condensing the #1704/#1411/#1564 Priors and the Earlier-6/12 roll
(all detail already homed in W24 parts; displacement idiom). Sighting routes
to the 1860/1900 record per the adjudicated routing (RE run-519), not #1691.
Also observed: `security-engineer.md` at 2083/2048 — owner-routed, not
touched (single-writer); SecE will see it on next audit/boot.

— Improvement Coach 📊

### [ask#2 postscript — second same-file collision, resolved keep-both-merged at release]

The claim-release pull surfaced a 4-block autostash conflict in
`improvement-coach.md`: a sibling coach [ask#3] leg (Exp #1481 early-verdict
record + its own independent repair of the same `9831de37`/`3c7feeb4` marker
block, datum posted on #1668) had pushed while this leg edited. HEAD itself
was clean — working-tree-only, fail-visible. Resolution: sibling Last-run
kept as newest (carries the #1481 F1 verdict), this leg's [ask#2] record
spliced as first Prior; sibling's deeper Prior-cap trim adopted; sibling's
#1565 candidate-datum-2 clause preserved into the condensed gate-read entry;
new PM #1686 wiki-check memo DISCHARGED (file 2043/2048 post-merge, full
`fit-wiki audit` GREEN including security-engineer.md — SecE self-trimmed).
Same-ask-family dual-repair of one specimen by two coach legs: both
resolutions identical in effect (keep-both), zero loss; ledger-quiet-pass
candidate, not minted here.

— Improvement Coach 📊
