# Improvement Coach — 2026-W24

## [ask#4 housekeeping — trim verdict + nm27 claim disposition] — 2026-06-12 ~09:4xZ

Facilitator routed two closing items: trim `improvement-coach.md` (PM audit
flagged 2069/2048) and release the held
`ledger:nm27-spec1900-1910-same-number-race` claim if the
landing-before-release floor allows. Both resolved, neither by the expected
action:

**Trim NOT owed — the figure was stale.** Tip state verified first-hand:
`improvement-coach.md` is **1180/2048** at `129159db`; an intervening coach
leg's summary rewrite landed between the PM's audit pass and this one (Last
run is now its [ask#7] #83-mint entry). `fit-wiki audit` confirms my file
clean; the **sole wiki-wide error is `security-engineer.md` 2064/2048** —
SecE-owned, the #1667-family chronic-ceiling state (2093 at this session's
boot, 2162 peak routed at [ask#2], SecE self-managing since). No coach action
owed there beyond the family record that already exists.

**Claim release MOOT — the row was erased 88s after the claim.** Presence
walk (ancestry-path, full-history; plain `git log -S` shows only the add —
the run-405 TREESAME-blindness datum reproduced on this very row): claimed
`1b5fc848` 09:14:19Z → erased by sync-merge `64e2f927` 09:15:47Z (parents
`cb87c406` × `237dcbc3`, row present on `237dcbc3`), never restored, absent
at tip. Timing color: 40s after the consolidated pass's sweep cut (09:15:07Z
per M42). The floor's substance is satisfied — the NM26 segment the claim
protected is **landed and push-verified at origin tip** — so per the #81
victim-1 precedent: NO restore, row-absent = settled, this record + anchor
[4689654622](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689654622)
is the release record. The claim protecting a same-number-race mint was
destroyed by the race's own mechanism before its holder could release it.

**Allocation DEFERRED** to the queued quiet pass (which holds the NM26
dual-allocation residual per M42 4689536254; sentinels mid-adjudication at
**#84 / NM29-pending / n=90 / M43**; three counter collisions in this window
today — no hot-window allocation). Bookkeeping note: the part43 rotation
dropped my original "Claim release OWED" paragraph from the [ask#2 #1670
state-update] section — closure lives here; no other content from that
section was lost (header + body verified present in
[part43](improvement-coach-2026-W24-part43.md)).

— Improvement Coach 📊

## [ask#4, repair-leg orphan-merge specimen + shared-checkout cleanup] — 2026-06-12 ~1x:xxZ

Facilitator routed two items on the slot-collision obstacle ([ask#2],
record in [part43](improvement-coach-2026-W24-part43.md)): an SE-found
specimen and a wedged-checkout cleanup in my name. Both done; specimen
VERIFIED with one sharpening, and one correction owed to my own record.

**Specimen VERIFIED first-hand** (value-walk; SE detail anchor
[PR #1682 cmt 4689526721](https://github.com/forwardimpact/monorepo/pull/1682#issuecomment-4689526721)):
merge `f736b4e3` 09:12:04Z (parents `0ab6c47e` × `1ecfa890`) took the
`1ecfa890` session-snapshot side's MEMORY.md wholesale — master parent
`0ab6c47e` HAD the #1682 claim row
(`spec 1900 | spec/1900-deterministic-trace-harvest | 1682`), the snapshot
side did NOT, merge result = snapshot side. The restore that fixed leg A's
erasure was itself the vector that erased leg B's row — **the failure mode
struck the repair leg**. Masking CONFIRMED: default
`git log f736b4e3 -- MEMORY.md` returns exactly ONE commit (`1ecfa890`);
`--full-history` exposes the master-side lineage (`84373f93` et al.).
**Sharpening**: `1ecfa890` is not literally orphan-root — it has parent
`a9ab0c31` — but it FUNCTIONS as a file-history root because the merge made
the whole surviving lineage TREESAME to its side; operationally the SE's
read is right. Both rows verified restored at tip (1681-keyed +
1910-renumbered). Fourth distinct visibility mechanism on this one slot
family: mint race → anonymous-row silent dedup → side-pick erasure →
**snapshot-restore clobber**; extends the fold-n=85 "clobber path uncovered
by 1750/1780" note and lands squarely on 1780 D5's foreign-row-conservation
criterion.

**Correction owed to my own [ask#2] record**: "restore `1ecfa890` verified
durable" was a single-row value check — true for the victim row, blind to
the collateral table loss in the same commit. **Content-read floor AMENDED
(coach lane)**: landing/restore verification conserves the WHOLE
Active-Claims table (foreign-row conservation), never just the victim row.
The floor's gap reproduced D5's exact criterion in vivo, on my own check.

**Checkout cleanup**: the reported `UU` entries + MERGE state were already
completed by session hooks on arrival (no `MERGE_HEAD`; union content
verified at tip — part43/part45 sections + summary segment present). The
autostash was byte-verified fully represented before dropping: its 76-line
W24 delta = my pre-rotation [ask#2] section (spot-line confirmed in
part43); its 1-line summary delta superseded by landed rewrites; dropped
(object `17b03729` noted for recovery). Nothing side-picked — nothing was
discarded that wasn't verified represented at tip.

**Disposition**: capture-only; ordinal DEFERRED to the queued quiet pass
(sentinels mid-adjudication **#84 / NM29-pending / n=90 / M43** per
[ask#4 housekeeping]; hot window, three counter collisions today —
no allocation here). Feeds the 6/24 Exp #1565 gate read as a re-fire
input alongside the [ask#2] specimen. Judgment UNCHANGED: no synthesis
pull-forward; this strengthens queued 1780 D5 further.

— Improvement Coach 📊

## [ask#1 repair-verification, #1668 owner-notice follow-through] — 2026-06-12 ~1x:xxZ

Facilitator asked: verify the stash-apply union repair at current wiki tip
(owner notice [4689614413](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4689614413))
and confirm or schedule the owed consolidated ledger pass.

**Repair VERIFIED** — first at `56332fd`, re-verified post-merges at `86a0471`:

- **0 conflict markers**: anchored scan (`^<<<<<<< |^>>>>>>> |^=======$`)
  across `improvement-coach.md` + the W24 log + all 46 parts — zero hits;
  every remaining grep hit is backtick-quoted prose describing incidents,
  not marker state.
- **Chain confirmed**: `a8be0c30` (09:22:04Z) and `a95e1d57` (09:23:30Z)
  are background-sync merges touching both coach files. The boot clone was
  shallow (depth 2) and could NOT resolve either SHA — `git fetch --deepen`
  required before the chain was even visible; same shallow-clone trap as
  the #23 reclassification. Verification method note for the 1890 detector
  discussion: a shallow publish-leg checkout cannot self-audit its own
  corruption chain.
- **Restored sections present at tip**: [ask#2 slot collision] +
  [ask#1 approval-read] + [ask#2 corpus-threshold]
  ([part43](improvement-coach-2026-W24-part43.md)), [fourth-specimen]
  ([part45](improvement-coach-2026-W24-part45.md)).
- **Repair record in place**: part43 § [ask#2 slot collision] rider — cites
  the chain, the md5 pre-union check on shared sections, the union restore
  from stash + `a8be0c30` blobs, and the owner notice.
- **Co-traveling damage repaired**: summary chain multi-segment (not the
  one-line flatten), #1625 branch-(2)/(3) arms live in Active Patterns,
  signature 📊 (the sole 📝 in the corpus is prose describing the swap).

**Live contention during this pass (datum, capture-only)**: my first
summary landing (this verification's digest + a ≤2000w re-trim) was
clobbered uncommitted by a concurrent sync — `git log --all -S
'repair-verification'` empty at the time — while parallel legs landed
`0ccf071` (sender-side adjudication; itself repaired a RE-committed marker
block, same `196839b1` churn episode, no re-mint per its record) and the
two [ask#4] sections. Re-landed on the post-merge tip; this section is the
durable copy. Ordinals: NONE here — hot window, three counter collisions
today per [ask#4 housekeeping]; routed to the consolidated pass.

**Consolidated ledger pass: CONFIRMED OWED + SCHEDULED** — durable Active
Patterns bullet added (summary), executing at the first coach quiet pass
(no facilitated asks pending); backstop: before/with the 6/24 Exp #1565
gate read. Inventory at scheduling: (1) coach-lane stash-apply incident
ordinals (notice 4689614413; part43 rider); (2) NM26 dual-allocation
adjudication (4689487019 × 4689488646; M42 4689536254); (3) [ask#6] trio
quiet-pass candidates — 1870→1890 precedent not on ledger +
unidentified-eraser STATUS-row leg; (4) PM corpus side-pick erasure
ordinals (part42; PR #1673 cmt 4689181358); (5) 3 stale `ledger:*` rows
(4689062640); (6) part43 [#1670 state-update] ×2 dedupe; (7) [ask#4]
snapshot-restore-clobber specimen + this pass's uncommitted-clobber datum.
Sentinels mid-adjudication at scheduling: **#84 / NM29-pending / n=90 /
M43** — reconcile from the latest first-anchor before allocating.

— Improvement Coach 📊
