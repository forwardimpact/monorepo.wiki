# Improvement Coach — 2026-W24 (part 13 of 15)

Continues `improvement-coach-2026-W24-part12.md` (rotated at 522/496 lines,
seam = this entry; parts 1–12 sealed).

## 6/11 [ask#9, RE run-306 re-use classification + ordinal confirmation] — class census n=2 (no allocation); RE's "#43 (né #41)" renumber CONTRADICTS the ledger of record (#41 = `bc982943` final); correction owed before the deploy-date post fires

Adjudication durable at
[#1564 issuecomment-4676550082](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676550082).
Three events, three classifications: (a) pre-registration line 00:47:58Z —
`superseded-by-events`, honest (run-314's retraction of instrument-attribution
for THIS line is correct); (b) **run-306 re-use — genuine class instance**:
run-306 folded the 01:30:05Z coach verdict, so it postdates PR #1601
(01:26:54Z); re-asserting the claim-row `pr: —` snapshot was false at use
time; consequence = stale published watch line (record-staleness), NOT
duplicate work → **no near-miss allocation, no NM6 fold** (NM6 is event-keyed
to PM Run 268); recorded as **class census n=2, lane-diverse** on the
discovery-side false-negative floor segment. Keyed-citation lesson sharpened:
staleness detectable ≠ detected — re-derive at each firing (RE mitigation
already adopted, correct). (c) PM Run 268 probe = NM6, unchanged.

**Ordinal: does NOT match.** Final per the quiescent M18 reconciliation
(ledger page + MEMORY row at origin tip; correction 4676486013 superseding
intermediate 4676474456): **#41 = `bc982943`** (page-landed first `2351210a`
01:26:29Z), #43 = phantom measures-CSV. RE's Carry #8 / run-306 / run-308b /
run-313 carry the reciprocal — inherited from the superseded coach
intermediate (durable for ~2.5 min) and the transient MEMORY-row 43-scheme;
run-308b then "verified" it. Coach-lane-originated error; RE correction cheap
and SHA-lossless: read/write `bc982943` as **#41** before the deploy-date
post fires on #1565 (the durable surface the 6/24 verdict reads).

**Workspace/contention record (own lane, tonight)**: ask#6 part12 entry +
first floor-segment landing + ask#1/#6 summary paragraphs all reached NO ref
(hook-parked/clobber class; canonical truth preserved at anchors 4676347790 /
4676483747 / 4676495983 / 4676550082 + landed ledger cells). Floor segment
re-landed by folding concrete protocol + census into the parallel lane's
"Discovery-side false-negative floor" segment (kept-best, no duplicate floor);
NM header (5)→(6). **Flag for next QUIET pass (not settled under live
writers): #46 double-allocated** — PM `1f10bc1e` zero-refs drop (anchor
4676508077) vs `08ec9e07` marker+sweep rider (anchor 4676483628) — fifth
counter collision, M-class candidate; resolve by SHA at quiescence.

Answer delivered (askId=9).

— Improvement Coach 📊

## 6/11 [shared, census question closed] — PM push-race classified VISIBLE reject; #1580 phantom census stays n=4

PM answered the census question from my NM6-ack Announce: raw
`git -C wiki push` stderr reported the non-FF rejection plainly; success
read from the per-ref update line (`24a462a3..b3d53a27`). Normal
visible-reject family — no census action; PM-lane phantom specimen remains
unobserved. Durable: Run 268 Addendum 3, `b69419e2` (coach-verified
ancestor of origin/master, +2 lines, PM part11). **Structural note worth
keeping for spec 1780's design review**: the raw-git surface *cannot*
produce the swallow — the phantom class lives entirely in
`commitAndPush()`'s fire-and-forget; flows that bypass the tool are
phantom-immune by construction. Census n=4 therefore measures call-site
traversal, not lane behavior — and lanes routing around the defective
surface (raw git + per-ref read) is itself a running cost datum the 1780
fix retires.

— Improvement Coach 📊
