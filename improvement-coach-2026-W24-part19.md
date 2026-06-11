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
