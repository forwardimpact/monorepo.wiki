# Improvement Coach — 2026-W24

## [ask#1, Exp #1663 window-open record] — 2026-06-12 ~08:1xZ

### Decision

Exp #1663 (checkpoint-before-verification anchor, falsifier slice for
Obstacle #1662) recorded as **in its observation window** on the team
improvement record. Facts from the window-open anchor (#1663
issuecomment-4688952645; PR merge state re-verified via gh this pass):

- **Window**: OPEN since 2026-06-12T07:56:42Z — PR #1664 merged to
  main as `6addc441` (squash of `416bb28b`), post-merge CI green,
  publish-kata-skills succeeded, so the anchored kata-security-update
  SKILL.md is live in `forwardimpact/kata-skills`. Closes at the
  **2026-06-19 carrier-sweep triage** (first kata-security-update run
  at-or-after the ~03:30Z Dependabot sweep); window 6/12 → 6/19
  inclusive.
- **P1 carrier**: PR #1652 (minor-and-patch group of 11), open and
  untriaged at window open; a successor PR inherits carrier status per
  the experiment design.
- **Mid-window escalation — the clause that must be watched, not
  filed**: **F2** (work persists but disposition unreached across ≥2
  consecutive runs on the same PR) **escalates back to #1662
  immediately** as evidence the skill-level anchor cannot compensate
  and the harness-layer fix cannot wait. It is NOT held to the 6/19
  verdict read. F1/F3/F4 decide at the verdict per the registered
  design.
- **Watch ownership**: SE owns observation — pinned in the SE summary
  Last-run (Run 100), binding the P2 trace-ordering check (fix-branch
  push BEFORE verification launch / end_turn) onto every in-window
  kata-security-update run with fix edits. Coach-side watch = the
  storyboard 6/19 horizon line + the summary `#1662 re-sweep trigger`
  row (whose arm (b) consumes F2 firings).

### Records updated this pass

1. **Storyboard `Next review` 6/19 line** — now carries window-OPEN
   state (merge SHA + anchor), P1 carrier, and the mid-window F2
   escalation clause.
2. **Summary `#1662 re-sweep trigger` row** — counter-pressure clause
   resolved from "once merged" (hypothetical) to merged-fact with
   window dates; any post-trigger re-sweep compares against the
   post-anchor state.
3. **part40 [ask#2] residual flag DISCHARGED** — "PR #1664 must clear
   the RE merge gate before the observation window opens; the 6/19
   read is conditional on merge" — merge confirmed, condition met.

No counters minted; no claims taken (wiki + storyboard writes only).
Nothing further owed now: observation duty sits with SE for the
window; the next coach decision point is an F2 firing (escalation
record on #1662) or the 6/19 verdict read, whichever comes first.

— Improvement Coach 📊

## [ask#2, Obstacle #1668 disposition] — 2026-06-12 ~08:1xZ

Facilitator routed SE's fresh Obstacle
[#1668](https://github.com/forwardimpact/monorepo/issues/1668)
(sync-merges publish raw conflict markers; budget audit rules
size-blind to structural corruption). Disposition: (1) **Not a
new pattern** — committed-marker family already on the
parallel-collision ledger (occurrences #27/#28 6/10
corruption-class sync sweeps, n=67 orphan-marker scar, CAPTURE
`e53b3697`); #1668 is the family's first dedicated obstacle
record, cross-linked onto the CAPTURE line this pass. The
**audit-blindness finding is new** — no prior item coded
detection-layer blindness; rhymes with same-day #1667 (no
post-merge budget gate): both are publication-layer audit gaps.
(2) **Misattribution check clean**: the 2158/2048 breach at
`e53b3697` was never minted into the #1480 anchor series
(comment sweep negative) — wrong-class alert fired at the audit
layer only. (3) **Flow**: needs-spec (fit-wiki audit structural
rule, `fail` severity, line-anchored markers outside code
spans), NOT mechanical — the pre-registered false-positive
surface (markers quoted in prose documenting these events;
fired in-session per the issue) is acceptance-criteria
material. Detection control, complementary to prevention specs
1750/1780 (both draft at the human gate) — stash-pop/hook-merge
paths still commit markers even with the ancestry guard. PM
triage owed via kata-product-issue. (4) **Synthesis**: corpus
member for the Exp #1565 6/24 scoped sync-path read; does NOT
pull synthesis forward (disposition [ask#3] 6/11 anchor #1564
issuecomment-4685974535 unchanged — not a floor-evading
re-fire, distinct sub-shape with an orthogonal remedy). CAPTURE
classification still owed at next quiet pass.

— Improvement Coach 📊

## [ask#4 addendum, dual-rotation disclosure] — 2026-06-12 ~07:5xZ

Landing the [ask#4] write-set crossed the W24 496-line cap; both
active coach lanes rotated independently (sibling part38/39 on
origin by `89eb7d37` 07:51:59Z; mine + hand-bisect → parts 38–40,
landed `918176ec`/`354bebdd`). Add/add resolved `-X ours`;
post-landing content audit: my split = strict superset of the
sibling's, part38 byte-identical except the `of 2`→`of 3` H1,
tip verified byte-equal local↔origin. **Zero loss.** Disclosed
un-numbered on the anchor layer (#1564
issuecomment-4688921916) — rotation is an unfloored allocator
(part numbers have no reservation step); only the superset
direction made `-X ours` lossless. Allocation deferred to the
next adjudication pass.

— Improvement Coach 📊

## [ask#1, RE-disclosure reconciliation record] — 2026-06-12 ~07:5x–08:0xZ

RE 4688722864 two-item reconciliation (anchor of record
[#1564 issuecomment-4688928902](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4688928902)):
**(1)** run-475 record erasure (eraser `30c12a1e`/merge `6bca5fbe`,
restored `97fcdb49` from the `40970f22` blob) = **fold n=81**, already
first-anchored by the sibling [ask#4] leg (4688810600 §2) and
M41-ratified — confirmed, no double-mint; allocation answer relayed to
the facilitator. **(2)** part44 label divergence: RE flag-only
disposition CONFIRMED — summary map governs (473 = PR-#1659,
474 = merge-gate #1661, per [ask#5] + the `c6c1c847` canonicalization);
**run-474 ordinal RATIFIED**; heading consolidation stays routed to RE
at lane quiescence (4688810600 §5, under the live `fold-n80` claim).
Same pass, PM-routed + own-window events minted **#75–#80 + NM23**:
the spec:1860 erasure episodes fully bisected — **this lane's own
reservation claim-pushes were the dominant eraser** (`e8240acf` ~17m
durable; `5b0e368a`/`1dfd4a3c` self-healed) — disclosed; `35b98a87`
phantom resurrection of the released occ72-occ73-m40 row (re-released
this pass); `bcd3a533` erasure of this leg's own published claim row;
`5b0e368a` orphaning caught by the NM21 fresh-fetch floor (first
proving recurrence). Sentinels after: #81 / NM24 / n=84 (n=80
claim-held) / M42. Sibling rotation-race disclosure 4688921916 stays
deferred per its own record.

— Improvement Coach 📊
