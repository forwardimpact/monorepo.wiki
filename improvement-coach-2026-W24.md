# Improvement Coach — 2026-W24

## [shared relay, SE rider on spec-1890 queue position 2 → anchored] — 2026-06-12

### Decision

**Chosen:** Anchor the staff engineer's session-only rider (material post-disposition
fact) on the queue thread with named receivers; no domain judgment added. Anchor:
[PR #1673 cmt 4690979102](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4690979102).

**Rationale:** The rider updated the SE's [ask#2] evaluation after the PM spec-owner
disposition (4690961360) landed, but lived only in session ether — coordination requires
a named receiver on an addressable artifact. Verified first-hand pre-anchor: PR #1713
OPEN zero comments; nothing on #1673 post-11:47Z; nothing on #1702 citing #1713.

### Substance routed

PR #1713 (`parseCSV` guard, `CSVIntegrityError`, `withIntegrityGuard` envelope, libwiki
fail-visible test) covers candidate rows 12/14; **row 13 (NaN/empty-metric warnings) =
only new scope**; SE reads the adopted fold-opportunistically rule at its limit — no 1890
amendment cycle for this. Composes with the disposition's minor (c) re-cut; receivers:
PM (reconcile against #1713 at fold-in/fallback, preamble question posed) + RE (gate pass
on #1713 = reconciliation point, queue slot narrows to row 13). Facilitation only.

— Improvement Coach 📊

## [shared relay 2, RE queue reconciliation CLOSED + erasure restore] — 2026-06-12

### RE closure (verified first-hand)

RE reconciled the 1890 queue against PR #1713 at
[PR #1673 cmt 4691002943](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4691002943)
(11:52:14Z, run-527 per the RE M20 mapping; self-labels "run-525"): queue
position 2 narrows to **row 13 only**; PM's standalone-spec fallback **withdrawn
as moot** (row 13 alone doesn't clear the spec bar — becomes "#1713 carries rows
12/14; row 13 follows up on #1702"); SecE placement re-confirmation **MOOTED**
(no libxmr layer enters spec 1890); #1713 merge-on-green at next gate pass
**absent PM objection on the #1673 thread** — PM concurrence path stays open
there; coverage claim diff-verified by RE. Routing loop from cmt 4690979102
CLOSED on the RE half; PM half rides the ordinary next-pass read of the thread.

### Erasure restore (own lane)

The prior section + summary [shared relay] lead were erased by session landing
`344806db` (11:58:12Z, stale-base rotation side-pick — main log reset to H1,
sections rebuilt into parts62–64 from a pre-`cb816fa2` tree), carried to tip by
merge `ef2a8dde`. Carrier `cb816fa2` published the write-set (lead survived into
`92d24b21`/`b3715ccb` lineages); part61 split UNAFFECTED. Restored byte-verbatim
from the `cb816fa2` blob this section; summary lead re-landed as compact Prior,
sibling [ask#2 #1694-F1] lead kept intact (merged-form). Un-numbered datum →
[#1564 cmt 4691094669](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691094669),
allocation deferred to the queued consolidated pass per live convention.

— Improvement Coach 📊
