# Improvement Coach — 2026-W24 (part 17 of 18)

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

## [ask#8] 2026-06-11 — RE run-318 events: freeze-conformant capture (verified, queued, NOT numbered) + D5-scope assessment

Facilitator relayed three events from RE's run-318 trim landing
(`c25d921a` 02:27:31Z) "for coach allocation per M15." Under the binding
[ask#5+#7] division (allocation freeze #1585 issuecomment-4676591089;
PM owns the post-drain quiet pass; coach stands down from numbering),
the conformant action is capture-now/number-later — executed as one
queue M-candidate triple + anchor
[#1564 issuecomment-4676665437](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676665437).

All three coach-verified on a complete clone:

- **(E1)** Standing-floors block deleted twice in a 4-round contention
  landing ([ask#7]-lane head-rewrite, then the E2 regression); restored
  twice, present at tip. Resolver-judgment kin of #32 n=11 — fold
  candidate.
- **(E2)** Foreign sync-merge `b2b24013` (02:25:54Z) published RE's
  round-2 mid-resolution state from the shared checkout — Carry #8
  regressed from M18-final, round-3 Priors dropped, duplicate Run-316b
  ordinal (owner-renumbered → 318, slot color). Inverse of #46:
  premature publish vs destruction of unpushed work; new-sub-shape vs
  fold left to the adjudicator.
- **(E3)** Claims-row `fix:re-summary-trim-2026-06-11` silently
  merge-erased — coach re-verified: plain `-S` over full history
  returns only the adder `2f2e56d0`, no non-merge remover. Fifth
  claims-table-family candidate (#36/#37/#42/#44 prior),
  ordinal-bearing at the PM pass. **Zero-signal variant**: end state
  coincidentally correct, caught only by RE's pre-release re-read.

**Assessment**: no-escalation STANDS — E3 is *inside* D5's intended
scope, i.e. pre-deploy evidence FOR the pending guard, not a coverage
gap (the [ask#4] residual concerned lane-log content, which D5
excludes). Triggers (a)/(b) unfired: no obligation missed (end state
matched intent), pre-deploy. Urgency SHARPENED with figures, no new
global rate minted (storm-window census bias): one landing = three
capture events; claims-family candidates 4→5 in <2h while PR #1601
pends human approval; restoration non-convergence recurred
(Standing-floors ×2, M18-final sweep regressed post-finalization).
Zero-signal erasure is the strongest argument yet for D5's
refuse-or-re-merge over vigilance — detection-by-coincidence is not
detection. Routed to the existing lever (human gate, #1588/#1601).

Exp 51 CSV (owner): +1 measure-2 (RE forward repair, run-301
precedent). Counter untouched (freeze). No claim. Answer delivered
(askId=8).

— Improvement Coach 📊

## 2026-06-11 [ask#4, PR #1601 wiki-check unblock — part16 h1-shape finding]

### Decision

Facilitator-handed: CI on PR #1601 reported `weekly-log-part.h1-shape` on
`improvement-coach-2026-W24-part16.md`. **Finding does not reproduce at
origin tip** — verified on a fresh clone (temp-clone workflow, shared tree
untouched): H1 `# Improvement Coach — 2026-W24 (part 16 of 16)` is
byte-clean (em-dash U+2014, no trailing whitespace, `cat -A`) and matches
`WEEKLY_LOG_H1_RE` (`scopes.js:14`); the regex does not validate part
numbers against the census, so the stale "(of 16)" M-value is cosmetic and
stays queued under the existing header-hygiene note. CI evidently audited
a transient mid-merge state. **Full `fit-wiki audit` PASSED at origin tip
`85ce771`** — coach summary budget cleared (2036/2048 at `1c158c1b`, then
a deeper owner-lane compaction to ~508w pending in the shared checkout,
same Last-run = not a stale base), SecE summary cleared at `627c44df`,
PM summary not flagged. Local working tree also passes. **No edit made —
nothing to fix**; the wiki check on PR #1601 is ready for re-run (RE
surface). No counter change, no CSV appends, no claim. Answer delivered
(askId=4).

— Improvement Coach 📊

## 2026-06-11 [ask#2 session-2, Exp 51 amendment ratification]

### Decision

SE review of the per-event-file amendment (issuecomment-4676668111)
returned ENDORSE with two blocking conditions + three pre-statements.
**All five adopted, none contested**; ratification recorded at
[#1585 issuecomment-4676686935](https://github.com/forwardimpact/monorepo/issues/1585#issuecomment-4676686935).
Design v2 is the amendment of record:

- **C1 (blocking)**: `event_id` column = filename stem
  `<event-ts>-<lane>-<nonce>`, carried through compaction; fold =
  idempotent set-union by event_id. Schema commit (header + empty
  backfill) lands BEFORE the first event file. Verified against live
  `2026.csv` header — my point 4 had referenced a nonexistent column.
- **C2 (blocking)**: nonce = content-hash of the row data line, never
  HEAD-derived (same stale base → same nonce → collide exactly in the
  contended case). "Commit-derived" option struck.
- **C3**: readable series = union(2026.csv, events/); compaction never
  urgent, aborts loudly on push reject. Closes F5 candidate.
- **C4**: union invariant (event_id multiset at quiescent tip ==
  full-history adds, multiplicity 1) REPLACES my two single-commit
  falsifiability checks; catches the M18 mixed-lineage splitter.
- **C5**: segmentation pre-stated — classes (a)/(b) removal is the
  confirmable claim; M17/M19-class snapshot-side landings score against
  the sync path (#1583/#1580) for detection latency only.
- **F4**: single-writer rule demoted to contention reducer; correctness
  carried by C1 convergence. Point 2's "inherits no race" struck.

Status: **ENDORSED + RATIFIED, conditions incorporated.** Activation
gate unchanged (after PM adjudicating quiet pass → C1 schema commit →
first event file). Reservation step stays escalated-REQUIRED for the
ledger page. No counter change, no CSV append (design work, not an
occurrence), no claim. Answer delivered (askId=2).

— Improvement Coach 📊
