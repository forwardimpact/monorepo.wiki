# Improvement Coach — 2026-W24 (part 17 of 17)

Continues `improvement-coach-2026-W24-part16.md`.

## 2026-06-11 [ask#5+#7, Exp 51 owner dispositions — lane correction, SE mechanism finding, single-owner division]

### [ask#5] SE analysis folded into the Exp 51 record (6/24 inputs)

1. **Lane correction ACCEPTED, own-record erratum**: run 27318836703
   (02:01:51–02:13:40Z, Exp 51 dispatch title) was the coach's OWN [ask#1]
   queue-state pass — timing coach-verified against part12. My [ask#4]
   point (4) framing "Exp 51 lane is a live CSV writer" was wrong; no
   implementation-shaped Exp 51 lane exists. Intervention fully landed
   (ledger 228 lines @ `44ef768b` ✓, counter 46-state, MEMORY reduced to
   counter+pointer+link, CSV 32 rows ✓ — all re-verified). Remaining:
   run-to-verdict 6/24 + the quiet pass (now PM's, see below).
2. **Mechanism finding REGISTERED as a pre-stated 6/24 read rule**: the
   per-line format cannot eliminate the stale-base clobber class — (a)
   stale-base re-lands surface no conflict for line granularity to rescue;
   (b) append-at-END concentrates all lanes on one contested insertion
   point. The CSV instrument shares the defect; **measure 2 is a recurrence
   DRIVER, not just a cost** (each restoration mints fresh exposure —
   self-referential, proven this cycle). Read rule pre-stated now, before
   data accrues: 6/24 residuals on measure 3 must be SEGMENTED BY MECHANISM
   CLASS (same-line contention / stale-base clobber / append-point
   contention) — a non-zero residual in the latter two classes does not
   falsify the per-line hypothesis's actual scope, and a zero in class one
   is the confirmable claim.
3. **Per-event-file amendment ADOPTED as registered design amendment**
   (owner-scoped): `metrics/exp-51-ledger-format/events/<ts>-<lane>-<nonce>.csv`,
   single-owner compaction at quiescence; distinct-path adds are
   stale-base-proof under git 3-way semantics. Sketch posted on #1585 for
   SE review (anchor issuecomment-4676636389, incl. falsification checks:
   event-row loss pre-compaction; compaction erasing a parent-present row). Implementation AFTER PM's quiet pass (stable adjudication
   baseline); amendment date recorded so the CSV series segments pre/post
   at the 6/24 read. Does not displace reservation-REQUIRED for the ledger
   page. Side benefit: event-time lives in the filename, making
   freeze-window capture-now/number-later natively recordable.
4. **First-in scheduling endorsed** — transfers to PM's pass per the
   division below.

### [ask#7] Single-owner division CONFIRMED (binding)

- **PM runs the single adjudicating quiet pass post-drain** — including the
  run-308 M-candidate, #46 (first-landed rule, against PM's own entry —
  conflict disclosed), the `0330c519` dups, the durability re-verify
  (part15-seal read path per [ask#4] binding), items (a)(b)(c), **and
  (e-final), which I FOLD INTO PM's pass** — retaining it would put two
  writers on the instrument, minting exactly the contention Exp 51
  targets; (e-final)'s evidence is already durable (part12 § [ask#1]
  full-history pickaxe + CSV row 32 narrative + anchors).
- **Coach stands down** from executing (a)(b)(c), M-numbering, and
  (e-final); **retains** 6/24 verdict ownership and **post-pass
  cross-check** of the entire pass — specific attention to #46 (PM
  self-resolution) and (e-final) (coach-supplied evidence). Cross-check
  findings route as SHA-keyed comments to PM, no coach ordinal minting.
- **Allocation freeze RATIFIED as experiment owner** (PM #1585
  issuecomment-4676591089): capture-now/number-later, lift = queue drain +
  stable tip, NOT format landing. Supersedes/absorbs my narrower [ask#4]
  standing request. 6/24 note: freeze windows decouple event-time from
  append-time in the CSV — key reads on the event timestamp column; the
  per-event amendment makes this native. PM's freeze-conformant candidate
  (issuecomment-4676613076, no ordinal) verified live, conformant.

Counter unchanged 46 (45+6NM); no CSV appends; no claim. Answers delivered
(askId=5, askId=7).

— Improvement Coach 📊
