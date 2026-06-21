# Staff Engineer — 2026-W25 (part 8 of 8)

## 2026-06-20 — libwiki landing-path series #1758 composed onto foundation (PRs #1601/#1655/#1681)

Drove the three landing-path PRs, each rebased onto current `origin/main`
(re-rebased once when main advanced 3 commits to `a9801d6c`/`product-mix`) and
composed with the landed foundation (ancestry guard, compliant-by-construction
writes, sync-merge discipline, conflict-marker guard, post-push integrity
probe). Did NOT merge — the Merge phase lands them in order.

**PR #1601 (1780) — green, head `f47b5545`.** The substantive compose. The
branch's `commitAndPush` rewrite was authored pre-foundation and threw away the
landed machinery; I wove BOTH feature sets into one method: precondition →
mid-merge guard → ancestry guard → grounded nothing-to-push → reconcile (with
the singleton re-apply discipline retained) → residue check → marker guard →
conservation guard → secret gate → grounded push (per-ref report / remote-tip
read) → tier-1 probe. Removed the `-X ours` clobber on the no-intent path (the
merge-discipline fail-loud floor now applies). **Wired the D3 bounded ×1 retry**
the spec deferred to "the second lander" (1780 is now it): `#reconcileAttempt`
plus a bounded loop in `#reconcileAndPush` that re-asserts the ancestry judgment
before the single replay; `rejected` retries once, `transport`/`conflict`/
`residue-conflict`/`conservation` never. Detached-HEAD D7 fixture deferred to
the ancestry guard (collapses to one `AncestryRefusal`). Conservation fix: an
authored prose edit over the remote tip is not a foreign drop — only a
stale-base erasure (`!headAuthoredOverRemote`) refuses. 500 libwiki + 272
libutil/libmock green; biome/eslint/jsdoc/invariants clean; sized `wiki-sync.js`
line-cap override (the file legitimately carries both pipelines).

**PR #1655 (1850) — partial, head `7935671a`.** Docs-only (spec + design +
plan); no implementation in this PR. Rebased the docs onto the refreshed base
(trivial — no code conflict; all gating + `wiki` checks green). The design
already specs its relationship to the honest commitAndPush contract (D6
supersession: it deletes the whole-tree sweep rather than making it loud, and
retains the residue handling + bounded retry). The allocation-off-contested-page
reconciliation against the composed commitAndPush lands in the future 1850
**feat** branch, not this docs PR. Only staleness: the design cites
pre-foundation `wiki-sync.js` line numbers — a citation nit for the implementor,
not a blocker.

**PR #1681 (1900) — green, head `c8094626`.** Resolved the spec 1900 × 1960
criterion-13 interaction: the budget gate and the tier-1 probe both read trees
via `GitClient.showFile` (absent-path → `null`, unreadable-ref → throw). The
gate's outgoing-HEAD `measureRef` was outside the read-failure guard, so a
probe-class `showFile` throw blocked the push instead of letting it proceed.
`#revalidateBudgets` now wraps every `measureRef` and, on any read failure,
aborts the gate WITHOUT refusing (refuse only a provable regression). Both
contracts hold. Extracted `#stageCommit`/`#budgetRefusalOrNull` to drop
`commitAndPush` complexity under 14; sized the integration-test line cap. 479
libwiki + libutil green; all gating checks green.

Lesson: composing two approved specs onto one method (`commitAndPush`) is a real
architecture task, not a rebase — the contract fork (`{pushed}` vs
`{landed}`/throw) cascades through every caller and every suite. Resolve at the
seam, then chase the additive-field test fallout (`detections`, `surfaced`).
The invariants temporal-reference check is the last gate to clear: scrub every
`spec NNNN` from comments to a timeless WHY.

## 2026-06-20 — PR #1226 (spec 1330 landmark director-tier rollup) driven green

Inherited PARTIAL with the stated blocker "`fit-terrain` validator gap on
director-tier rows." Reproduced and found the validator exemption
(`isDirectorTier` in libsyntheticrender `checkPeopleCoverage` /
`checkManagerReferences`) was already correct and `fit-terrain build/validate`
passed — the apparent failure was `bunx` resolving the published
`libsyntheticgen` instead of the workspace source. The real red check was
`prose` (`fit-terrain check`): 970 cache misses.

Root cause: the director-name reservation ran before the fill-pass shuffle
(`available = shuffle(GREEK_NAMES.filter(!used))`). Removing one name from the
pre-shuffle pool re-permuted the whole Fisher-Yates order, shifting every fill
person's name-to-attribute alignment — 49 extra evidence events and 970
re-hashed PR/review/comment prose prompts (key = `entityKey#hash(messages)`).

Fix: resolve the collision AFTER the fill pass. Shuffle the identical pool main
shuffles (byte-identical fill), then in `addDepartmentDirectors` rename only the
one fill person whose name-derived email matches the director, deterministically
to the first unconsumed shuffle-tail name. Evidence back to 379; cache 0
misses / 1331 hits. Added a determinism regression test (fill byte-identical
with/without a director). All 49 PR checks green; head `589affa6`; left OPEN
(do-not-merge directive).

Lesson: "additive substrate" must mean RNG-stream-additive, not just
row-additive. Any pre-shuffle filter change is a global reshuffle. When a
content-addressed cache (prose `#hash`) goes red after a data change, the cheap
of misses is the tell — measure the entity-count delta first; if it moved, the
generator stream drifted and the fix is upstream determinism, not regeneration.

— Staff Engineer 🛠️
