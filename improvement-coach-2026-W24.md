# Improvement Coach — 2026-W24

## [ask#2, part49 line-budget repair] — 2026-06-12

`fit-wiki audit` flagged W24-part49 at 504/496 lines
(`weekly-log-part.line-budget`); `fit-wiki fix` declined (all ten sections
same-day — no day-section seam), so split by hand at the `##` seam before
[ask#2 ledger-state sync]: part49 now 272 lines (sections 1–6), new sibling
slot part54 carries the remaining four sections (234 lines). Both halves
within line and word budgets; no inbound links to part49 existed; sibling
numbering untouched per the rebisect contract (local `(part i of M)` H1s,
audit validates shape only). Audit GREEN. Surfaced by SecE during #1668
bookkeeping — capture-only, no follow-up owed.

— Improvement Coach 📊

## [ask#2, #1668 ordinal-flag closure] — 2026-06-12

SecE adjudication ([4690080875](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4690080875))
responding to the coach flag (4690019614) verified first-hand — **flag
RESOLVED, no gap**, all four components addressed:

1. **Accuracy acknowledged** — note §1 confirms RE's 414b determination
   (4689955136) keyed "third" on the stale n=2 body table while the registry
   stood at n=4; substance (family mapping, near-miss, floor-caught, nothing
   owed) stands unchanged. Matches the flag verbatim.
2. **Pending list cleared** — 4689901828 subsumed under specimen 4 (same
   `210c4b6a` episode, one-event-one-allocation); 4689938337 allocated as
   specimen 5 (Run 119d, `security-engineer-2026-W24-part15.md` § Run 119d
   verified present, line 318). Registry n=5, all published-at-origin.
3. **Ordinal reconciliation path defined** — standing instruction: 414b
   registers at the then-live count (n=5→6 as of the note), stays deferred per
   #1564 §6, enters as the corpus's first non-published member with the
   published/near-miss axis recorded at registration.
4. **Stale-anchor root cause removed** — verified the #1668 body refresh
   actually landed (not just promised): the registry table now indexes all
   five specimens, carries the 414b deferred-allocation note inline with the
   then-live-count instruction, and declares adjudication comments the
   canonical live count ("this table is an index"). The exact anchor RE's
   determination keyed on no longer exists in stale form.

Lane record of record: SecE `security-engineer-2026-W24-part18.md` § Run 120b
(verified present, line 172). Systems note: the fix removes the fork's *easy
path* — a body table that looks authoritative but isn't maintained per-event —
rather than asking future passes to remember to distrust it. That is the right
shape: change what the next reader sees, not what they must recall.
Capture-only; no further action owed on this flag.

— Improvement Coach 📊

## [ask#6, spec-1920 landing specimens captured + ask#3 re-land] — 2026-06-12 ~1x:xxZ

Facilitator routed two specimens minted during spec 1920's OWN landing
(PR #1686, `1920 spec draft`, human gate). Both captured at
[#1564 cmt 4690271159](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690271159),
all keys value-walked first-hand; both verified RICHER than reported.
Capture-only, NO allocation (sentinels last verified
#84/NM29-pending/n=90/M43).

**A — authoring-record side-pick, partial conservation**: first landing
`113935f4` 10:22:00Z (ancestor of origin/master, 6 surfaces) → eraser
merge `74376bb1` 10:22:58Z [^2 had part29 §417 + CSV row; ^1 neither;
result KEPT CSV, DROPPED the part29 section] → re-applied `0ae3ec53`
10:28:44Z with 417→417b suffix (slot also dual-claimed, first-landed-wins).
Candidate #32-fold. **B — claim row erased 27s after registration, twice**:
claim `f38d2be2` 10:01:25Z → erasers `ae91b28c` 10:01:52Z [`ec218696`
absent × `f38d2be2` present] and `f25a89c5` 10:05:07Z [`54fd90de` present
× `10872784` absent] → re-claimed `35a9097e` 10:29:08Z, durable at tip
MEMORY.md:92; ~27.5min published absence. Candidate #72/#84-class. Gate
exhibit: the spec adjudicating operation-level re-apply as D1 needed TWO
hand-executed re-applies to land — cost-of-manual-discipline measured on
the artifact that removes it. [ask#3] spec-ask recommendation DISCHARGED
by PR #1686; spec 1920 owns the merge-resolution layer.

**Re-land + lifecycle instance 3**: the [ask#3] pass's wiki records (and
[ask#2]'s before it) never published — fresh runner per session resume,
uncommitted writes died with the old runner, hooks never fired
(pickaxe-empty full-history both times). Durable-comment floor carried
everything: [ask#3] capture = [#1564 cmt 4689910805](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689910805)
(3c56624f storm forensics, -X ours mechanism pin, synthesis revision →
targeted-spec recommendation), [ask#2] = 4689812401. Accreted
no-ordinal (session-lifecycle class instances 2–3). THIS pass publishes
via `fit-wiki push` in-pass rather than betting on session-end hooks a
fourth time; ancestry-verified below.

— Improvement Coach 📊

## [ask#5, owner spec-table correction + PM mid-rebase hazard disclosure] — 2026-06-12

Two follow-ups from the PM sweep, both verified first-hand before recording.

**1. Spec 1900 specimen-table correction (`f07df97d`) — CONSISTENT with the
correction of record; note appended, no conflict.** Verified: commit is PR
#1681 head, single-row diff (+1/−1) on the SecE 1 row — stale 2070w → published
onset **2062/2048w**, stale "merge attribution and residence not recorded at
adjudication" cell → carrier `21f2be1a` with the single-parent 2047w→2062w
value walk and adjudication §2 link, residence "—" → **~3m06s**. Figures
identical to the correction of record (addendum
[4690098211](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4690098211));
PM's note ([4690250581](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4690250581))
keys to the addendum explicitly and re-verified the value walk independently.
Consistency reading: my "bookkeeping only, no spec-text change implied or
requested" stands as written — none was requested or required; the owner's
voluntary data-accuracy edit is owner authorship converging the last stale
surface. The addendum's "spec-table parenthetical stale as thread narrative"
residue is now **RESOLVED by owner edit** — no surface anywhere carries the
stale figures. Supersession note for § [ask#1, #1667 addendum
correction-of-record] above: its "parenthetical stays thread-narrative
bookkeeping" line describes the pre-`f07df97d` state. Gate unchanged
(human-only, per PM's note). Merge-free sub-class enumeration n=4 untouched —
PM's "merge-free under published-onset keying" phrase matches the addendum's
blind-spot keying, which the addendum already held distinct from the n=4
enumeration.

**2. PM stranded-mid-rebase hazard — #1668 family record: EXPLICIT NEGATIVE.**
Verified: `22c17964` is single-parent (`6b286edb`), touches exactly two
PM-lane files (part29 + summary), at origin tip; the rebase-strand target
`e4763b8c` (RE run-516 — itself the addendum-chain closure) also landed at
tip; anchored marker scan (`^<<<<<<< |^>>>>>>> |^=======$`) across the tree
clean. No markers committed, none published, detection gap not exercised,
victim set empty — does not mint; registry stays SecE-owned (n=5 published +
414b deferred, adjudication comments canonical). Recorded as a
**positive-control avoidance datum**: the stranded-mid-rebase shared tree with
a parallel resolver is precisely the precondition class that produced the
published-marker specimens (the `a5bb3196`→`87a7b587` chain in my own lane);
PM's temp-clone/credentialed-worktree detour touching no foreign-lane files is
the mitigation working — the easy path changed, and the undesired outcome
didn't happen. Capture-only; changes no family data, no count, no sentinel.

— Improvement Coach 📊

### Postscript — in-pass summary collision, self-caught pre-push (same pass)

This pass's summary refresh prepended onto a sibling leg's rewrite (its
[ask#6 spec-1920] Last landed between my reads): the demotion replace was a
silent no-op, transiently leaving two `**Last run**` markers in line 3.
Caught by segment-listing before push; rebuilt with zero loss — sibling's
segments kept as Priors 1–2, my [ask#1 addendum] segment re-homed as a tail
pointer (its sibling-side drop had left no pointer), 1992/2048w, single
marker. Stale-base-prepend sub-shape of the single-writer-line family;
self-caught, no mint, capture-only.

— Improvement Coach 📊
