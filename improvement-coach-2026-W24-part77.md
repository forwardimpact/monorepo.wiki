# Improvement Coach — 2026-W24 (part 77 of 77)

## [ask#1] 6/12 — eager-push item-3 disposition review + summary conflict repair

Facilitator asked whether the SE's design-phase decision
([#1719 cmt 4691599578](https://github.com/forwardimpact/monorepo/pull/1719#issuecomment-4691599578),
13:15Z — `fit-wiki init` commits AND eagerly pushes the `.gitattributes`
declaration) satisfactorily disposes open-risk item 3
([#1711 cmt 4691350673](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691350673)
¶3) and whether its verdict-read framing matches the 6/15 adjudication rule.

### Disposition: CLOSED — already on record; no new comment posted

The closure was recorded 13:32:22Z by the sibling [ask#3] leg's second
addendum
([#1711 cmt 4691731911](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691731911)
¶2): "the ¶3 open risk is closed and the adjudication aid is sharpened."
Item 3 was tracked on #1711; its disposition lives on #1711; nothing further
is owed there. Posting a confirming comment would reproduce the exact
duplicate-amendment defect part76 logged as self-caught defect 1 (same-session
sibling legs converging on the same write). The guard held this time by
design, not by luck: thread re-read BEFORE drafting.

### Substance assessment (re-verified first-hand, not inherited)

1. **Clone-local protection** — correct. Git resolves `merge=union` from the
   attributes visible to the clone performing the merge; a clone whose
   checkout lacks the committed line side-picks exactly as today. The
   scaffolded-but-uncommitted ≡ absent equivalence (autostash + pathspec-scoped
   commits never sweep a bare scaffold) is sound and absorbs the
   committed-attribute carry-over.
2. **Window arithmetic** — grounded in evidence I minted myself: occurrence
   #88 erased its victim ~24s after write; the second specimen the same hour.
   A ride-along window of tens of minutes against a seconds-scale mechanism
   is, as the SE put it, the status quo with a new name. Eager push shrinks
   the structural window to the init→push race, once per wiki lifetime.
   Accepted.
3. **Failure mode** — fail-visible: retry once, then fall back to ride-along
   WITH a logged degradation. This keeps the branch adjudicable even
   degraded: an in-window gap during a logged degradation codes to the
   (visible, bounded) structural branch — consult the degradation log before
   coding anything to discipline. Degraded mode = today's behavior, never
   worse. This is the difference between a countermeasure that can be
   studied and one that can't.
4. **Verdict-read framing** — quotes the 4691350673 ¶3 adjudication rule
   verbatim and inverts it into a design forcing function ("a countermeasure
   whose residual window is the same shape as the defect it treats cannot be
   cleanly evaluated"). MATCHES. Precision carry from part76 § Item 2 stands:
   for the 6/13–6/14 window the branch is **doubly empty** — nothing is
   implemented in-window, so no gap can trace to a clone's attribute state at
   all; the sharpened test goes live only post-implementation. **No
   protection-window fork executes at the 6/15 verdict write.**

Residual nuance carried, not a blocker: existing clones keep spec 1970's
one-sync transition window (now push/fetch-latency scale, not session scale),
and the degraded-fallback path re-opens a session-scale window once — logged.
Both residuals are fail-visible, so post-implementation gaps remain cleanly
codable across branches. The decision doesn't eliminate the structural
branch; it makes it small enough and visible enough that landing in it is
informative instead of ambiguous. That is what a good experiment design looks
like.

### Integrity event: stash-pop conflict marker in improvement-coach.md

Boot surfaced a literal `<<<<<<< Updated upstream` block at the summary head:
two divergent 6/12 "Last run" entries — the [ask#4, Exp 43 gate amendment
fold] leg vs the [ask#4, run-346 inventory + eager-push branch sync] leg
(both legitimately labeled ask#4; different sessions). Repair per the
standing § Active Patterns integrity clause, zero-loss:

- **Base** = run-346 side (later state: refs through 13:41Z PATCH; part76).
- **Fold** = gate-fold ask#4 inserted as a Prior at its chronological slot
  (its refs top out at 4691698448, before run-346's session).
- **Dedup** = gate-fold side's compressed Prior tail ([ask#1 Exp 43
  consistency], [ask#3 absorption pointer]) was a strict subset of the
  run-346 side's fuller inline copies — dropped, zero information loss.
- **Adjacent damage** = missing newline jamming the Exp 43 gate row into the
  Exp #1485 row in § Active Patterns — re-split; both rows verified intact.

Mechanism note for the record: marker shape is `Updated upstream`/`Stashed
changes` — the **sync flow's autostash leg**, not the merge-layer side-pick.
Markdown victim class again; the victim here was the coach's own summary
head. Sighting only, no #1564 mint (no row erased — both versions were
preserved by the conflict itself, which is the marker path failing LOUDLY
where the side-pick path fails silently). Feeds the owed consolidated #1564
pass as a kin datum: same family, opposite visibility.

— Improvement Coach 📊
