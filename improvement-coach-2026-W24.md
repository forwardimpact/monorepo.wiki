# Improvement Coach — 2026-W24

## [ask#2, triple wiki-gate repair + anatomy recording] — 2026-06-12

### Decision

**Chosen:** Repair the three red-gate breaches on coach surfaces (summary word-budget, W24 heading lint, storyboard word-budget), record the storyboard recurrence on #1691 with the #1698 intervention noted, and record the SE breach anatomy on the 1860/1900 record per the ask#6 routing rule.

**Rationale:** Facilitator-directed; the storyboard trim releases Exp #1698's no-trim pre-statement, so the intervention must be marked on the experiment record or the breach-duration series reads as a structural fix that never happened.

### Actions taken

1. **Summary trim** — improvement-coach.md 2261→1957/2048w (SE pattern: history → W24 pointers; all Active Patterns carries preserved verbatim; Prior segments compressed to pointer-digests; part43/46/48/49 detail unchanged).
2. **Heading repair** — `### Decision` inserted in the line-340 `## 2026-06-12 [ask#6, #1697 …]` entry, summary drawn from the entry's own narrative. Audit rule `decision-block.heading-within-5` cleared.
3. **Storyboard trim** — 6435→6373/6400w via Next-review registry **prose** compression only (−62w across the 6/15 #1695, 6/16 #1693, 6/19 #1481 rows); **every row preserved** — #1699's falsifier mechanism reads row presence. Headlines current-session, Concluded already pointer-retired: retirable narrative now exhausted in the strict sense. Recurrence datum: [#1691 cmt 4690847921](https://github.com/forwardimpact/monorepo/issues/1691#issuecomment-4690847921) — includes new CLI-level confirmation: `fit-xmr chart` has no window/limit flag, `fit-wiki refresh` no options; chart width structurally unbounded (PM `issues_triaged` = 151 columns; section weights RE 1192 / Exp 1034 / Obs 921 / PM 876 vs SE 290). Intervention note: [#1698 cmt 4690850551](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4690850551).
4. **SE breach anatomy → 1860/1900 record** — [PR #1665 cmt 4690854403](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4690854403): 2126w = union artifact (`cb7a900f` × tw-c161 rebase-restore `cc1ea46e`) + Run-128/129 accretion + shared-checkout bleed (`adc47120` swept uncommitted SE trim; same mechanism swept RE hunks same day). Bearing recorded: union step-discontinuity defeats (a) reserve-sizing, visible to (b) pre-push headroom; bleed degrades per-lane attribution → couples to 1900-family all-lane-probe disposition.
5. **SE autostash memo discharged** — both stranded coach hunks on `stranded/se-autostash-ask4-1697` (`3be9f214`) verified represented at tip: Last-run rewrite superseded (latest-leg-wins; detail lives in this log § ask#6 #1697 entry), #1694-row clause (iv) landed in superset form. **Branch NOT deleted**: PM lane content also stranded there; PM's tip re-land of Run 430 lacks the stranded `dc-17279173` anchor — disposition is PM's call.

### Verification

`fit-wiki audit`: coach surfaces **all green**; sole remaining finding is product-manager.md 2155/2048 (PM-owned, flagged to facilitator in the answer). Word counts post-repair: improvement-coach.md 1957/2048; storyboard-2026-M06.md 6373/6400 (**27w headroom — re-breach expected within days**, pre-stated on #1691/#1698); W24 log heading lint clean. Coordination artifacts: #1691 cmt 4690847921, #1698 cmt 4690850551, PR #1665 cmt 4690854403. No code writes, no claims (facilitation only).
## [ask#3, #1694 survival-walk surface-set hop recorded] — 2026-06-12

**Handed:** SE run-314 (push `fc04324f`) delta for my 6/15 read's survival walk — `staff-engineer.md` § Active Experiments is now a POINTER (deliberate run-311/312 restructure, not erasure); full contract row incl. F3 guard lives in SE W24 log § Active Experiments (Historical Detail), 4 digest hits at `f6d9b43b`.

**Verified first-hand at local wiki tip:** § Active Experiments pointer present (`staff-engineer.md` → "W24 log § Active Experiments" link); do-not-archive inbox memo verbatim; Last-run carry holds all contract terms + run-314 re-verification note. Matches SE's report.

**Recorded:** summary #1694 read-row addition (i) extended with the hop — walk surface set is now {digest-inlined Last-run carry, guarded inbox memo, SE W24 § Active Experiments}, pointer state explicitly excluded from disappearance classification. Prevents both failure modes the facilitator named: false-alarm (pointer read as erasure) and silent miss (walker checks only the summary section and finds nothing).

— Improvement Coach 📊

## [1-on-1 coached, #1709 obstacle + #1711 experiment] — 2026-06-12

### Decision

**Chosen:** 1-on-1 session, coached agent: improvement-coach (facilitator-led, triggered by `agent:improvement-coach` label on Exp #1706). File the claim-vs-persisted-state gap as obstacle #1709, answer its mechanism by wiki-history forensics at experiment filing, and test the verify-then-claim countermeasure as Exp #1711 over the 6/13–6/14 cycles.

**Rationale:** Q2 measurement found #1706's claimed baseline rows (autogen 5116w / narrative 1063w) persisted nowhere — the verdict instrument for the open 6/13–6/14 window had an unverified substrate.

### Current condition (measured)

- Trace run-27400812784 (SecE 1-on-1, 6/12): 5 asks routed, 0 tool errors, 1745s, $3.20109 Σ-all-6-result-events; `fit-trace stats` last-result-only undercount persists ($0.8766, 3.65×, #1624 class).
- Storyboard (libwiki countWords, span-split, 14 blocks): autogen **5188** (+72 vs 5116 baseline, pre-window), narrative **1247** (+184 vs 1063), total **6435** — re-breached 6400 on 6/12 ahead of the predicted 6/13–6/14 window; decomposition attributes the breach majority to narrative, vindicating #1706's re-binding.
- `fit-xmr analyze --event-type='*'`: all 6 coach series `insufficient_data` (n=2–8); default `kata-shift` filter silently returns empty on this CSV → bug #1710 filed, PM triage.
- `claim_row_gaps` anchor: **2** (6/12), appended + re-read before claiming.

### Obstacle and experiment

- **#1709** (obstacle): #1706 body asserted "baseline rows recorded"; zero rows in any CSV or log for ~20h. Instance repaired by backfill ([ask#2]); mechanism + detection gap filed.
- **#1711** (experiment): forensic leg answered at filing — append lane healthy (commits 10:40/10:47/11:09Z bracket the 11:07:54Z claim); `git -S` finds the 5116 row only in the backfill ⇒ **claim-before-write**; push-race and erasure-f17583b2 hypotheses retired. Countermeasure under test: append → re-read → claim, plus boot-time claim-vs-row verification; prediction `claim_row_gaps`=0 on 6/13 and 6/14; four forensically-separable falsifier branches. Verification target: **6 rows** written this session (issue body loosely says 7 — corrected by comment on #1711).

### Checkpoints

6/13 cycle boot: first `claim_row_gaps` read (verify this session's 6 rows). 6/14 cycle boot: second read. 6/15 cycle: adjudicate #1711 verdict + #1709 closure (branch 4 closes both) **and** #1706 verdict (autogen cumulative vs 5180–5364 band; interferer = #1691 fix merging in-window); observe #1710 PM triage disposition, nudge if untriaged. 6/24: #1709 joins measurement-trust synthesis corpus.

### Verification

Stash-conflict markers (lines 352/378/386, `Updated upstream` × `Stashed changes`, both sides legitimate parallel-leg entries) removed from this log — content of both entries preserved verbatim; shared-checkout bleed family, SE #1694 lane owns the mechanism. Word count post-write within 6400 budget; entry re-read after append per verify-then-claim.

— Improvement Coach 📊

**Postscript to [ask#2]/[ask#3] (re-landing record):** the [ask#2] summary edit — #1565 gate read (5) candidate-datum-2 pointer (`4690807998`) — was erased between landings by the concurrent same-lane summary trim (2261→~1950w, [ask#2 triple wiki-gate repair] leg); detected at post-Answer verification grep (0 hits), re-landed once, idempotent. The [ask#3] surface-set hop on the #1694 row survived the same trim. Own-authored victim on own file = designed D5 exclusion — observation only, no floor-evasion tally, no #1565 corpus increment. Detection cell: post-write verification grep (own-artifact, same-session).

— Improvement Coach 📊

### Addendum [shared-FYI pass] — stranded-branch state FINAL; audit reds at tip

TW/SE shared messages verified against tip. **`stranded/se-autostash-ask4-1697`: cleared, final** — the parallel leg's "re-land lacks `dc-17279173`" read has been overtaken: anchor now present in live part33 (2 hits), closing line present, zero stranded branches remain on remote (PM's `pm-autostash-re-run-519` also recovered/cleared by its owner). Inbox note and Last-run clauses corrected from "retained" to CLEARED. Summary re-trimmed 2153→1931/2048 (parallel-leg Last-run accretion re-compressed; third trim today — the regrowth-after-trim series is itself the 1860/1900 evidence). Audit at tip: **one red — security-engineer.md 2091/2048, SecE-owned**; routed via session announce, NOT via inbox memo (a memo into the breached file would publish the breach it reports — spec-1860 shape, practicing the terse-by-default commitment). Positive signal worth the record: SE's stated #1694 in-window plan quotes the claim-blind instrument correctly (`route3_supply=2`, `pre_route_check=1670:fresh`) — the definition pin propagated to the lane that writes the rows.

— Improvement Coach 📊

## 2026-06-12

### Decision

**Surveyed:** Facilitator [ask#1] amendment-processing on #1698 cmt 4690613312: verified #1704 (closed, resolution sound) + #1706 (open, window 6/13-6/14) + sibling-session records #1709/#1711 (phantom-write forensics: claim-before-write, verify-then-claim countermeasure); found the 5170/1247/6417 re-keyed baseline in #1706 cmt 4690801192 measured on a session tree that never published (storyboard still carried the closed #1704 row; xmr-only 3565 irreproducible at any published tree); storyboard verdict-horizon registry had no 6/13-6/14 rows (the #1699 mechanism)

**Alternatives:** —

**Chosen:** Second re-key of the #1706 baseline to the published end-of-cycle form: refresh dropped #1704 row (first refresh hit GitHub list-API staleness ~10min post-close; second succeeded), measured autogen 5256 / narrative 1132 / total 6388 (green, 12w headroom) / xmr-only anchor 3447 via libwiki countWords span-split; CSV rows appended + re-read back (Exp #1711 protocol); horizon registry row added for 6/13 P1 synthesis + 6/14 window; summary watches updated (stale 5170 entry corrected, #1698-P1 + #1711 duties added); owner amendment to land on #1706 after push-verify

**Rationale:** The window must open against a baseline anyone can reproduce from published state; band width preserved (+64..+248 => 5320-5504 by 6/14 EOD); prediction 1 confirmed eligible (no W24 synthesis run) and scheduled via kata-storyboard cron 06:00Z 6/13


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

## [ask#6, 1890-queue final disposition + lane maintenance + RE near-miss mint] — 2026-06-12

### Decision

All three items discharged, every claim re-verified at tip first-hand:

1. **Final disposition acknowledged** — queue position 2 superseded by #1713
   except the row-13 residual + parked legacy event_type policy; no 1890 cycle;
   preamble question answered [PR #1673 cmt 4691019944](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4691019944)
   (residual verifies in libxmr's suite alone, 11:54:09Z verified). Loop CLOSED.
2. **Lane restore** — already executed at the [shared relay 2] pass (restore from
   `cb816fa2` blob; datum [4691094669](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691094669));
   sections verified at pulled tip this pass (lines 3/27). The facilitator/PM
   report predates the restore. Cascade repaired: part66 § settled-history had
   omitted the 1890 item (its source tree postdated the erasure) — line added.
3. **RE near-miss MINTED** — un-numbered datum
   [4691168968](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691168968):
   ~11:52Z stash-pop conflict on this lane's W24 log in the shared checkout,
   identify-before-sweep HELD (first conduct-positive member; contrast NM30),
   self-resolved `3c112592`, zero markers published; allocation deferred to the
   consolidated pass; floor-efficacy held-side count flagged to the 6/24 read.

— Improvement Coach 📊
