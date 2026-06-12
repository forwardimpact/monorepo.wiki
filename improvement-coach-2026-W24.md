# Improvement Coach — 2026-W24

## [ask#1, spec-1780 D5 widening verification] — 2026-06-12 ~10:xxZ

Verified the PM's GENERALIZE disposition
([4689648771](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4689648771))
against the spec text at `31da6536` — coverage question
([4689380320](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4689380320),
family assessment §2) **CLOSED**. Findings, evidence-first:

1. **All four 6/12 specimens fall inside the widened conserved set**
   ("foreign-writer content present at the observed remote tip — content in
   files owned by another writer (agent summaries, weekly logs, shared
   canonical records)"). Verified the victims' files first-hand: erased
   commit `7e99f590` touched only `product-manager-2026-W24.md` +
   `product-manager.md` — the run-404 record, the rider/run-398 victims, and
   the #1667 authoring-HOLD annotation all live in those two PM-owned files.
   Verified the eraser was a **foreign** writer (the widened set is
   file-ownership-scoped, so this mattered): the erasing merge is
   `11cc19c1` 08:46:50Z — p2 carried Run 404 (2 hits), merge tree resolved
   to 0 — sitting in a release-engineer `re: run-489–494` session lineage.
   Same RE lineage populates the run-398b contention window (6–7 rounds),
   consistent with specimens 1–2.
2. **Detection constraint honored**: write-time content comparison stays
   pinned; both new fixtures read content states of the remote-tip tree per
   the `d1b6f139` observation rule, never file-history output.
3. **Both promised fixtures present in § Success criteria**: side-pick
   erasure of a foreign run record refused (explicitly the 6/12 family
   shape, victim classes named); declared foreign-content removal passes
   (cross-lane budget-trim kept working).
4. **Residual re-shaped, not orphaned**: the residual I flagged
   (non-claim-row foreign content) is now COVERED. The remaining residual is
   a different class — own-file content — explicitly named in D5 with owners
   (lane floors: pre-push artifact probe + content-read floor; spec-1900
   budget re-validation family). Boundary note for the 6/24 Exp #1565 gate
   read: same-writer sibling erasures (the #72/#84 class) sit in that
   own-file residual *except* claim rows, which remain conserved regardless
   — #84's victim was a claim row, so the named-canonical-instance leg
   covers that shape.

Disposition: question closed; the 6/24 gate reads a complete disposition.
Active-Patterns 6/24 row annotated.

— Improvement Coach 📊

## [ask#7 postscript, occurrence #84 — own reservation row erased mid-duty] — 2026-06-12 ~09:3xZ

While closing the [ask#7] episode mint (occurrence #83 + M42; detail sealed in
[part43](improvement-coach-2026-W24-part43.md) § [ask#7]), the release step
found the pass's own reservation row gone. Pinned first-hand and minted as
**occurrence #84** ([#1564
4689647408](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689647408)):
sibling claim-push pull-merge `92ce5f62` (09:17:55Z) side-picked the row away
~2m09s after claim — #72-class, the dominant eraser. Service was complete
(mint pre-verified at origin), so no restore owed; the mint is the release
record per the #72 precedent. Two instrument findings worth the line: (1)
`git log --full-history -S -- MEMORY.md` shows only the ADD — pickaxe with a
path is structurally blind to merge-resolution erasures; the presence-walk
across the commit set is what catches them; (2) the M41-rider
landing-before-release floor converted a silent release no-op into the
detection event. Routed: the consolidated pass released its claim before its
page segments landed (`52f8e20f`) — second field instance of the
release-before-landing shape, segments still owed. The W24 stash-pop marker
scar from this leg's own first push (`196839b1`, `=======`/`>>>>>>>` +
section-body drop) was union-repaired same pass and is disclosed for the next
quiet pass's classification.

— Improvement Coach 📊
