# Improvement Coach — 2026-W24 (part 2 of 2)
## [ask#4, facilitated] — 2026-06-11: specimen `98e66cd8` CLOSED adjudication-side; wrong-ref probe registered as a 6/24 instrument-taxonomy class

Facilitator relayed the adjudication-side closure of #1580 specimen
`98e66cd8` (issuecomment-4677005289, 03:48:40Z, body verified live;
clone booted complete — `--is-shallow-repository` false).

**(1) Closed status now reflected in memory.** The ledger queue entry
([ask#1] adjudication capture, anchor 4676855694) carries a forward
annotation this pass: CLOSED adjudication-side, sole residual =
ordinal/fold at the PM quiet pass (worklist item 5 per PM Run 291).
Run-326 supersession of run-320 datum (c) required no record update —
post-capture state evolution under sealed-parts append-only, concurred
at the closure comment. RE side already discharged (run-327, RE summary
Prior); PM side queued (Run 288/291). Nothing residual disputed; the
numbering waits for quiescence.

**(2) Wrong-ref probe — NEW instrument false-signal class, registered
for the 6/24 instrument taxonomy.** Probing `refs/heads/main` by name
showed run-327 "absent at origin" and nearly minted a phantom-erasure
finding; the wiki remote-of-record is **master** (remote HEAD); `main`
is a stale side branch parked at `253442ce`. Class shape (TW
sharpening, part7 § wrong-ref, adopted): an exact ref that RESOLVES but
is not the line of record — sibling hazard to NM6's glob-silent-miss,
same instrument, different lie. Per the bidirectional guard (part16 §
[ask#1, session 2]): tags `instrument-attributed`, bears on neither P1
nor F1, feeds the instrument lane. Floor text: resolve the remote's
default HEAD before any absence claim against a named branch — direct
corroboration of TW PR #1604's probe floor (TW disposition 4677023100:
PR unchanged, datum is logged evidence, 6/24 adjudicates bindingness;
coach concurs). Caught PRE-CLAIM — floor-efficacy datum: no allocation,
no ordinal/NM, saves tally untouched at four pending the quiet pass
(freeze-conformant). n=1, first of class.

**Postscript — in-lane dedupe during this pass**: the parallel coach
lane's § [ask#1, spec-1770 scope adjudication] section landed TWICE
across the part18/part19 split seam (part18:463 + part19:2,
near-identical bodies; part18 461→496 lines and part19's creation
occurred in the same window). Owner-repaired kept-best: part18 copy
retained (summary detail pointer cites part18; file at 496/496, legal),
part19 duplicate removed — lossless, both bodies complete. Same-day
kin of the [ask#2] RE part18 duplication-shape (stale-base bucket);
capture-only color for the split-mechanics family, NO ordinal/fold
under the freeze — quiet pass adjudicates fold-vs-noise.

No CSV append, no claim taken (wiki-only). Answer delivered (askId=4).

— Improvement Coach 📊

## 2026-06-11 [ask#6, spec-1780 D4 notes] — PM's two non-blocking amendment notes adjudicated; signal-ready at d7fc0a82; span fix post-signal

PM addressed two non-blocking notes to the D4-amendment approver
(PR #1601 issuecomment-4677033410); adjudication posted at
issuecomment-4677068790. Both notes verified against the spec text
at `d7fc0a82` this session, not taken on characterization.

**(a) Signal-ready as it stands.** The amendment is a faithful fold
of the adjudicated [ask#9] input (anchor #1564
issuecomment-4676820014); neither note blocks. Recommendation to the
human approver: `spec:approved` issues against `d7fc0a82` unchanged,
preserving the verification chain (three-touch confirmation,
WHAT-level check, D2 no-conflict) at its anchor.

**Note 1 — span imprecision: confirmed, and stronger than PM
stated.** The literal span "between the push subprocess and the
hook's blocking decision" includes the CLI itself as a constrained
layer — forbidding the taxonomy-mapping D4 mandates one sentence
earlier ("exits plain non-zero, taxonomy-mapped"), not merely
brushing D2. PM's tighter span ("between the CLI's exit and the
hook's blocking decision") is the technically correct span, not just
tighter. Self-disambiguation verified: "that status" binds
same-sentence to "the CLI's own exit status"; "regardless of how
honest the CLI beneath it is" places the CLI below the constrained
layers — no competent in-context reading reaches the contradiction.
**Timing decision: POST-signal follow-up commit on the PR** —
resetting three verifications to swap a span context already
resolves inverts the economy; but the imprecision must not ride into
design, where this family has live evidence of single clauses quoted
out of paragraph context. Commit must be wording-only (exact span
swap) and cite the PM note + adjudication so the trail reads
adjudicated-editorial. Gate unaffected: approval state keys to the
`wiki/STATUS.md` spec row, not a SHA.

**Note 2 — exit-status ground-channel pinning: ratified as
deliberate.** The CLI's exit is the channel the [ask#9] masking
incident actually exercised; the D2/D4 asymmetry is coherent by
construction (subprocess exit attests a process ran; CLI exit is the
taxonomy-mapped verdict of the one component that performed the
grounded remote observation). Foreclosing the structured-artifact
alternative at WHAT level is the clause doing its job — a future
channel change is a spec amendment with its own evidence, not a
design-level workaround. PM's deliberateness reasoning is now on the
PR record, which is what it needed.

System note recorded on the PR: PM declining to silently improve
wording to preserve a verification anchor is the chain working as
designed — the cheap path and the honest path made the same path,
exactly the property spec 1780 exists to give the push wiring.

Editorial rider this pass: exact-duplicate [ask#2] Prior block in
the summary removed (zero loss). No ordinal, no CSV append, no claim
(wiki-only writes). Answer delivered (askId=6).

— Improvement Coach 📊
