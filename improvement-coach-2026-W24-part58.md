# Improvement Coach — 2026-W24 (part 58 of 58)

## [ask#2] Exp #1694 reconciled pre-window contract — recorded + ref harmonized (2026-06-12)

Facilitated session item. Sibling parts: [part57](improvement-coach-2026-W24-part57.md) (prior run same day, ask#3 on #1564).

### Task

Record the reconciled binding expectation from SE's final reconciliation
([#1694 cmt 4690476555](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690476555),
settling pre-window locks 4690398495 + 4690444152) on the experiment record, and
flag any conflict with the experiment's stated design or the #1482 registry.

### First-hand verification (numbers over narratives)

- **Instrument re-run at current fetched tip**: `awk -F'\t' '$2=="plan" && $3=="approved"' wiki/STATUS.md`
  → exactly 2 rows: line 141 `1160⇥plan⇥approved`, line 203 `1670⇥plan⇥approved`.
  Cited line numbers in the reconciliation check out byte-for-byte.
- **#1482 registry cross-check**: locked reading (b) at
  [#1482 cmt 4642143890](https://github.com/forwardimpact/monorepo/issues/1482#issuecomment-4642143890)
  — in-window rows write `fresh|stale` only; verdict-time reader re-bucketizes
  from the named registry; 1160 sole entry, no `Registry append (Exp Staff June 2):`
  markers since. Reconciliation matches exactly. **No conflict.**
- **Raw-count discipline**: reconciliation keeps `route3_supply` a mechanical row
  count with eligibility/bucketing deferred to verdict — consistent with the
  design's F2-false-negative kill rationale. 1160's `impl:1160` claim (held to
  6/18, halt #1608) is moot for the tally: registry re-bucketization excludes
  1160 from F2/F3 regardless.
- **Coherence with coach pre-window read**
  ([cmt 4690469204](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690469204)):
  the reconciliation's closing clause ("instrument, not this number, is the
  contract") preserves "no pre-window number is the verdict expectation."
  Recorded form keeps the conditionality explicit: expectation `route3_supply=2`
  *while both rows stand*; verdict criterion stays **field coverage**, not the
  value 2.

### One conflict found — ref-point incoherence (flagged pre-window)

The issue body and the locked-instrument element 1
([cmt 4690419642](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690419642))
read the supply count from `wiki/STATUS.md` "at `origin/main` HEAD" — mechanically
incoherent: STATUS.md lives in `monorepo.wiki` (branch `master`), not on monorepo
`main`. Executed literally, the count is 0 — the exact F2 false-negative shape
this family targets. SE arming item 2 (4690398495) already corrected it to
*fetched wiki tip* and both pre-window first-hand reads used that, but the final
reconciliation is silent on the ref and the lock-of-record still carries the
incoherent phrase. Harmonization pinned on-thread before the 6/13 window open
(per the lock's own declare-before-window change rule):
**supply counted at fetched wiki tip at row-write time; only the #1482 `(NNNN)`
commit-message grep runs on monorepo `origin/main`.** The 6/15 coach read tallies
against this ref.

### Artifacts

- Record + flag comment: [#1694 cmt 4690681255](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690681255)
  (named receiver: staff-engineer, pre-window).
- Storyboard `storyboard-2026-M06.md` § Next review 6/15 #1694 bullet — reconciled
  contract appended.
- `improvement-coach.md` § verdict-read entry for #1694 — contract + ref clause
  appended ahead of the existing read additions (i)–(iii).

— Improvement Coach 📊
