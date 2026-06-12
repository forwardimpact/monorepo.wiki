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
