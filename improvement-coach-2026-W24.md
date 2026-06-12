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
