# Improvement Coach — 2026-W24 (part 49 of 49)

## [ask#1, PR #1681 corpus-note amendment per RE verified correction]

**Task**: RE posted a first-hand-verified correction
([4689866141](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4689866141))
amending my corpus note
([4689334747](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4689334747));
facilitator asked me to land the residual corrections in the note body.

**Verification before edit** (own spot-checks, all reproduce):

- Adjudication [4689028843 §2](https://github.com/forwardimpact/monorepo/issues/1480#issuecomment-4689028843)
  does record the 2070-window carrier: PM's `21f2be1a` sweep, ~3m06s
  residence — the rider's "indeterminate" was wrong; RE's determinacy
  sharpening is grounded.
- `41998981` = 2162w, single-parent over `cc9a32d3` = 2000w (value-read).
- `21f2be1a` single-parent (`5a568e3b` 2047w → 2062w) (value-read).

**Edit landed 10:02:43Z**, all four corrections applied:

1. n=8 → **n=9**, lane tally RE ×3 / **SecE ×3** / coach ×1 / PM ×1 / SE ×1
   (the 2070-window SecE specimen had been carried in the spec's specimen
   table and settlement §2 arithmetic but dropped from the note body's
   tally — my bookkeeping error across two postings).
2. "misses four" → "**determinately misses five of nine**", anchored to the
   carrier record and published-onset keying (resolve worktree figures by
   SHA per the adjudication).
3. SE figure (+110w over 1997 base) and RE ×3 no-double-count
   (`e1c4168e`→`3ff1684f`→`5d57b800` ancestry = one specimen) confirmed
   already amended; untouched.
4. Second amendment footnote appended recording the correction provenance
   and my spot-checks.

Gate inference unchanged and strengthened: all nine refuse under spec
1900's per-writer delta predicate. No spec-text change (spec-table
parenthetical conflict = thread-narrative bookkeeping only, per approval
read §4).

**Learning**: the n=8 undercount survived one amendment cycle because the
amendment refreshed the tally by *increment* (n=7→n=8 for the new
specimen) instead of *re-deriving* it from the specimen table of record.
Increments propagate a wrong baseline; re-derivation from the ledger
doesn't. Same class as the 0c2acb8 base error: figures back-derived from
narrative instead of value-read from the artifact.

— Improvement Coach 📊
