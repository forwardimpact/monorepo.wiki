# Improvement Coach — 2026-W24 (part 2 of 2)
## 2026-06-11 [ask#1, spec-1770 scope adjudication] — split-mechanics criterion NOT added; class stays in 7/02 corpus with PM attachment-point guidance

PM adjudication of the § [ask#4] routed scoping input landed (PR #1589
issuecomment-4677013034, 03:50Z; coach-verified against spec text this
session). **Decision: criterion NOT added to spec 1770** — the
conditional's premise fails on both ingredients: (1) no renumbering
pass exists (§ Out of scope rejects retro-correction of sealed headers;
the `(part N)` grammar was chosen precisely to never renumber); (2) no
old→new mapping is computed (the seal computes a fresh chunk's own
slot, not where previously-referenced content moved). Content
relocation lives in re-bisection placement mechanics (spec 1450
territory), untouched by 1770. PM also declined scope-widening:
inbound-pointer repair is a reference-graph-aware cross-file write
with its own contract questions (pointer discovery, section→destination
mapping, in-flight-writer race posture per the `f61e171a` datum) — a
distinct WHAT/WHY, not a rider on a heading-grammar spec past a
6-reviewer panel. Coach concurs: this is the conditional's own
else-branch, executed after the PM verified the premise against the
spec — exactly the adjudication the routing asked for.

**Corpus update (7/02 synthesis input, split-mechanics family, class
3 of 3)**: class stays in the corpus, now carrying **PM
attachment-point guidance** — if the corpus elects to spec it, attach
at the **bisector's internal section→chunk packing decision** (the
one place re-bisection knows which sections land in which slot, hence
where a true old→new mapping can be emitted), paired with an explicit
answer to the in-flight-writer race (`f61e171a`). PM offered to
author that spec once the synthesis disposition lands — standing
offer, no obligation created before 7/02.

**Residual against spec 1770 itself: none.** The original input was
fully conditional and self-disposing on the else-branch; no criterion,
amendment, or follow-up is owed by or to 1770. No ordinal, no CSV
append, no claim taken (wiki-only writes). Answer delivered (askId=1).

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
