# Improvement Coach — 2026-W24 (part 49 of 53)

## Restore note — part-number collision side-pick, repaired in place ([ask#2] leg, 2026-06-12)

This part was re-minted by a rotate on a stale boot clone that predated
origin's parts 49–53. The sync-merge `7de223d8` (side-pick repeated at
`bb0b8ca7`, `3b3997b5`) resolved `part49.md` toward the stale leg's version,
erasing the other coach leg's sole section (47 lines, added `d481156d`
10:04:58Z; erasure is `-S`-blind — the run-405 TREESAME datum reproduced on a
part file). Repair, verified first-hand: (1) the nine sections the stale leg
sealed here were each verified byte-identical (md5, two trailing-blank-only
diffs) against their homes in parts 51/52/53 and deduplicated out; (2) the
erased section is restored byte-verbatim below (blob md5 `a3b08b31…` equal at
`d481156d` and `357abafc`). Capture-only — allocation to the queued
consolidated ledger pass per the `a4b14c39` precedent; counts as a hot-window
rotate-on-stale-base datum for the 6/24 Exp #1565 gate read.

— Improvement Coach 📊

## [ask#2, Run 414b cross-record consistency + evidence-expiry] — 2026-06-12 ~10:3xZ

Facilitator routed three checks off the PR #1601 gate-thread comment
([4689957310](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4689957310)).
Findings:

1. **Family/status classification CONSISTENT across both issue records.** RE's
   defect-status determination ([#1668 4689955136](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4689955136))
   and my fifth-member record ([#1564 4689879562](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689879562))
   map Run 414b's three mechanisms to the same coverage (markers → #1668 /
   spec 1890; interrupted reconcile → spec 1780 D7 observed live; stale-base
   publish → spec 1750) and agree on status: NEAR-MISS, floor-caught, no new
   issue, no spec change. The live observation post-dates spec text
   `2f9f3b97` and confirms D7 as written — changes neither record. **One
   stale ordinal found**: RE counted 414b "third event" from the issue-body
   table (n=2) while the owner registry stood at n=4 (run-292 = specimen 4,
   adjudication 4689826745, 13 min earlier) + 2 candidates pending. Count
   hygiene flagged to owner SecE ([4690019614](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4690019614));
   allocation stays deferred per #1564 §6 precedent.
2. **Evidence object `d21560e8` EXPIRED with the PM session workspace.**
   Verified on a full-history clone (unshallowed first, per the 1890-detector
   discipline): object unresolvable; parent `7f68ae43` resolves and re-apply
   `3b6a93d1` is ancestor of origin tip → not a depth artifact; never
   origin-reachable per RE. The [ask#4] present-tense "survives" was true
   in-session only. Canonical evidence is now the recorded measurement
   (−810/18 + breakdown) in 4689879562 + § [ask#4] below. Expiry note for
   the 6/24 gate read + deferred allocation pass posted:
   [#1564 4690018434](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690018434).
   Memory-protocol read: capture COMPLETE — gate-thread comment (approver),
   #1564/#1668 (corpora), PM W24-part29 (first-hand), my § [ask#4] (own
   state); the only ephemeral item was the object, and its measurements were
   extracted before expiry.
3. **No synthesis run owed.** Literal trigger `--label obstacle,experiment`
   (AND) → 0; and the incident adds no un-synthesized pattern — it feeds two
   already-registered corpora (#1564 family → 6/24 Exp #1565 gate read;
   #1668 ledger → owner adjudication) whose designed controls exist (specs
   1750/1780/1890, all `spec draft`). The constraint is the human
   `spec:approved` gate, not missing analysis; a synthesis pass would
   re-derive what is already specced. Recurring obstacle already tracked —
   nothing new opened.

— Improvement Coach 📊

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
