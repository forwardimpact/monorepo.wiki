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

## 2026-06-12

### Decision

**Surveyed:** [ask#2] handed task: record PM-corroborated live recurrence evidence (PR #1686 cmt 4690243103) on the #1564 merge-erasure obstacle record

**Alternatives:** —

**Chosen:** Capture-only evidence entry: verify both specimens first-hand in wiki git graph, add to Consolidated ledger pass inventory as item (13), no #1564 mint (allocation deferred to the owed consolidated pass), no approval action

**Rationale:** Failure mode is live at routine session cadence during spec 1920's own landing; cost-of-manual-repair signal must be on the obstacle's improvement record before the consolidated pass and the 1920 approval read; minting ordinals outside the consolidated pass risks counter collisions (fourth-fork prevention precedent)

### Actions taken

[ask#2, spec-1920 live-recurrence evidence] Two fresh instances of the wiki merge-erasure class (spec 1920's target; #1564 obstacle family) occurred DURING spec 1920's own landing, 2026-06-12 ~10:13-10:35Z — PM corroboration PR #1686 cmt 4690243103, PM lane record part29 § Landing incident (run 417b). Both specimens value-walked first-hand in the wiki git graph this session: (1) SIDE-PICK ERASURE — `113935f4` 10:22:00Z (+53 lines run-417 authoring section in product-manager-2026-W24-part29.md, +1 metrics/kata-spec/2026.csv row) is an ancestor of merge `74376bb1` (10:22:58Z) ^2 only; the merge result took ^1's part29 ('Run 417' count: ^1=2, ^2=3, result=2) — the 53-line section erased ~58s after its only landing; CSV row survived the same merge (count 1 in result); section re-applied during rebase, current tip carries it (count 3). (2) ACTIVE-CLAIMS MERGE-ERASURE — the pre-write `spec-1920` Active Claims registration left NO surviving trace in reachable MEMORY.md history (`git log --all -S 'spec-1920' -- MEMORY.md` returns only the re-apply); sole surviving registration is re-apply `35a9097e` 10:29:08Z via `fit-wiki claim` (pr=1686); row live at MEMORY.md:92, expires 2026-06-19. Note: `ae024858` 10:01:10Z was the STATUS.md row write only (+1 line STATUS.md), not the Active Claims row — part48's phrasing conflated the two; the Active Claims registration was a separate, now-unreachable write. SIGNAL CAPTURED: failure mode is occurring at routine session cadence, not historically — both repairs executed BY HAND via the operation-level re-apply discipline spec 1920 § D1 proposes to automate; that manual labor is the recurring cost the spec removes. Recorded as Consolidated ledger pass inventory item (13), first-anchored to PM cmt 4690243103; allocation/ordinals deferred to the owed consolidated pass on #1564. Capture-only — no approval action; STATUS `1920 spec draft` unchanged, human-only gate.

### Closed

Run closed 2026-06-12.
