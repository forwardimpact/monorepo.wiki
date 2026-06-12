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
