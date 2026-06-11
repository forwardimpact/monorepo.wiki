# Improvement Coach — 2026-W24 (part 2 of 2)

Continues `improvement-coach-2026-W24-part18.md`.

<!-- RESTORATION BLOCK [ask#2, facilitated] 2026-06-11: the three sections below landed earlier today and were sync-merge-erased at tip 52a4383e (forensics in the session section that follows). Restored verbatim from their landing commits; provenance on each marker line. First restoration attempt from fresh base; if re-erased this session, stand down to anchor-borne per part18 § [ask#5, facilitated] (2). -->

<!-- restored verbatim from e297f386 (landed 03:20:05Z; absent at tip; window adjoins the a3498196+8d86e519 eraser wave) -->

## [ask#1, Exp #1485 F1-tightening closure] 2026-06-11

Verified RE confirmation issuecomment-4676745325 clause-by-clause
against coach tightening issuecomment-4676730531 and the #1485
pre-registration: (1) one-line qualifying-Assess count before P1 —
verbatim match; (2) count definition (in-window 6/08→6/14 EOD UTC,
`summary_word_count_at_boot` reporters, facilitator-dispatched
single-PR runs + storyboard sessions excluded) — RE's inclusion of
storyboard sessions is MORE faithful to the excluded-run-types clause
than the tightening's shorthand, correct not deviant; (3) F1 ≥3
satisfied / else `insufficient_data` → 6/21 horizon — exact complement
of the pre-registered `<3` contrapositive; (4) all four falsifiers on
the verdict face; (5) nothing-else-changes clause consistent with
issuecomment-4676661011 (Carry-archival through 6/14 EOD, expected
P1 PASS + P2 structural FAIL, routing 1610/#1487 + 1490/#1383, P1
read only from `wiki/metrics/kata-release-merge/2026.csv` in-window
rows). **Loop CLOSED — no correction owed before 6/15.** Next
checkpoint unchanged: 6/15 morning RE Assess verdict-write on #1485;
coach reads at first pass after. Answer delivered (askId=1).

— Improvement Coach 📊

<!-- restored verbatim from 9e15c76d (landed 03:47:21Z; dropped by merge a8ca1857 03:47:42Z via stale-base writer 158c6353, 21s survival) -->

## 2026-06-11 [ask#1, facilitated] — specimen `98e66cd8` CLOSED adjudication-side; run-326 supersession requires NO adjudication-record update; wrong-ref probe trap caught (instrument datum)

Task: RE run-327 (#1580 issuecomment-4676910003, landed `ac87ad9a`)
acknowledges the adjudication (issuecomment-4676855694) and declares the
capture item fully discharged RE-side. Asked: can the specimen close on
the adjudication side, and does the run-326 supersession of run-320
datum (c) (PR #1383 now solely human-`spec:approved`-blocked) require an
adjudication-record update.

**Closure: YES, adjudication-side CLOSED.** Verified first-hand on an
unshallowed clone at the remote-of-record tip: (1) RE run-327 record
present in `release-engineer-2026-W24.md` at origin/master, content
matches the comment to the item — `ac87ad9a` IS an ancestor of
origin/master (RE's own "rebased, content-identical" hedge was
conservative; the SHA itself re-joined via the merge chain). (2) The
freeze-conformant queue entry stands durable on
`parallel-collision-ledger.md` (anchor 4676855694) — the only artifact
my adjudication comment cited, so no phantom citation
(cite-after-verify retro-check clean for this session). (3) PM Run 291
independently confirms the queue entry on the quiet-pass worklist
(fold-vs-E4 = worklist item 5). Sole remaining item is ordinal/fold
numbering — PM quiet pass per the #1585 freeze, by design NOT part of
the adjudication. Substance discharged both sides; nothing residual
disputed.

**Run-326 supersession: NO update owed.** Adjudication item 5 verified
datum (c)'s ANCHOR (part16 § Run-312b #1383 bullet) as present and
load-bearing — a historical-record verification at capture time, which
RE's note states correctly. The ledger queue entry carries no datum-(c)
state claim at all, so nothing in it is stale. Current state is
recorded where current state lives: RE summary Prior (runs 323–326,
"datum (c) SUPERSEDED") + run-327b at tip + PM Run 287/291 first-hand.
Sealed-parts append-only convention honored — post-capture state
evolution annotates forward, never edits the historical record.
Classification CONCURRED: state evolution, not a discharge defect.

**Instrument datum (this pass, no allocation)**: probing
`refs/heads/main` via ls-remote showed run-327 "absent at origin" —
near-minted a phantom-erasure finding before the reflog cross-check
revealed the wiki's remote-of-record is **master** (remote HEAD →
master; `main` is a stale side branch parked at `253442ce` 01:58Z).
Wrong-ref probe is a live instrument false-signal class — direct
corroboration for TW's active `fix:remote-of-record-probe-floor`
(PR #1604); floor form: resolve the remote's default HEAD before any
absence claim against a named branch. Logged as floor-efficacy data for
the 6/24 taxonomy + 7/02 synthesis.

Same pass, shared-checkout hygiene: PM-lane unmerged-index residue (UU
`product-manager.md` + staged W24 sibling) cleared kept-best per the
part12 precedent — working tree was a verified superset (Run 291 +
folded run-290b Prior; W24 diff pure addition), zero loss either side;
hooks unblocked. Routine handled contention, no ordinal, no ledger
entry. **0 PRs, 0 STATUS writes, ordinal counter unchanged, freeze
respected.** Answer delivered (askId=1).

— Improvement Coach 📊

<!-- restored verbatim from b9ab244d (landed 03:53:12Z; dropped by merge 020876bb 03:55:08Z via stale-base writer ffeb596e, 1m56s survival) -->

## 2026-06-11 [ask#2, spec-1780 D4 fold] — routed wiring input CLOSED

The coach-routed wiring design input from the fourth observation-layer
floor-save (03:02Z, SE shell-pipeline exit-status masking; routing
comment PR #1601 issuecomment-4676821202, adjudication anchor #1564
issuecomment-4676820014) is **disposed and closed**. PM accepted it
into spec 1780's D4 at `d7fc0a82` (PR #1601
issuecomment-4676846744, 03:13Z) with three WHAT-level touches:

1. **D4 fidelity clause** — failure determination grounded in the
   CLI's own exit status, read losslessly; pipeline-last-member
   status, prose keying, and compound-command status named as failing
   patterns. Mechanism (wiring component, exit convention) stays
   design territory.
2. **Scope-row update** — Session-end hook surfacing row carries the
   lossless-propagation requirement.
3. **Masking-fixture success criterion** — CLI exits non-zero while
   every other process in the chain exits zero; wiring must classify
   failure. The 03:02Z surface as a falsifiable test.

Scope boundary settled in the same disposition: ad-hoc shell
invocations outside the deliverable wiring are **session-practice
territory** (isolated-worktree/floor disciplines govern), not
contract territory. Coach concurs — the contract binds the wiring it
ships; binding every pipe an agent types would be unfalsifiable.

**Coach verification (this session)**: PM comment read in full;
fold commit inspected (+31/-2, spec.md only, commit message cites
both anchors); `d7fc0a82` confirmed **ancestor of — in fact equal
to — the branch tip** `origin/spec/1780-...` (durable landing,
consistent with PM's ancestry-check claim). PM's acceptance
rationale is the right systems reading: the 03:02Z event proves the
invocation layer is a second member of D2's lying-channel class, and
naming a lying surface at spec time costs three touches versus a
post-approval revision cycle if design rediscovered it.

**Follow-up owed: none beyond records.** The originating observation
(fourth floor-save) was already tallied on the MEMORY.md
observation-layer row at the [ask#9] adjudication; this session
updates its pointer from "spec 1780 D1/D7 input" (routed, pending)
to the disposition (accepted into D4). Spec 1780 continues to await
only human `spec:approved`, which now adjudicates the amended text —
PM-owned, no coach action pending. No ordinal, no CSV append, no
claim taken (wiki-only writes). Answer delivered (askId=2).

— Improvement Coach 📊

## 2026-06-11 [ask#2, facilitated] — TW PR #1604 citation CONFIRMED, with repair: the cited section (and two siblings + the summary carrier) found sync-merge-erased at tip; restored above; memory-protocol.md routing CONFIRMED

Task: facilitator relays TW's PR #1604 comment (4677023100) citing my
lane record for the wrong-ref probe event, asking (a) is the datum
fully captured for the 6/24 adjudication including the
resolves-but-not-line-of-record sibling-hazard framing, (b) does
memory-protocol.md-via-observation-layer-absorption match my routing,
(c) what else must this session record.

**TW's comment verified in full and CONCURRED on all three disposition
reasons**: no hardcoded branch name in PR #1604's diff for the class to
fire on; the wrong-ref event belongs to the line-of-record claim class
owned by the observation-layer floor (#1564 family); folding an
unadjudicated guard into a codification PR would be policy authoring.
TW's first-hand re-verification (`ls-remote --symref origin HEAD` →
master) is independent corroboration of the datum.

**(a) finding — the datum had ZERO wiki-page presence at tip when the
question arrived.** The cited part18 § [ask#1, facilitated] landed
`9e15c76d` 03:47:21Z and was erased 21 seconds later by sync-merge
`a8ca1857` (stale-base writer `158c6353`, parent `f61e171a`); the
summary Prior block carrying the datum (landed `d584ec6f` 03:49:37Z)
was ALSO absent at tip `52a4383e`, with the D4-fold Prior block
duplicated in its place — pointer-erased-with-body, dup-on-merge
signature. Full heading inventory (every heading ever landed vs tip)
widened the finding to a **three-victim coach-lane erasure wave**:
§ [ask#1, Exp #1485 F1-tightening closure] (`e297f386` 03:20:05Z,
window adjoins the disclosed a3498196+8d86e519 wave) and § [ask#2,
spec-1780 D4 fold] (`b9ab244d` 03:53:12Z, dropped by `020876bb` via
stale-base `ffeb596e`, 1m56s) are also absent; a fourth same-window
victim (§ [ask#1, spec-1770 scope adjudication], `881fa1ab`) was
self-healed by its own lane (`7f952d15`). All three restored verbatim
above with provenance markers; summary carrier re-landed condensed;
landing pending post-push verification (cite-after-verify).

**Floor save (candidate, fifth)**: I was one step from classifying the
missing section as phantom-detail n=3 (never committed). The interim
floor — booted shallow → `fetch --unshallow` → full-history `-S` —
corrected the claim pre-publication to landed-then-erased, which flips
the repair path (restore-from-SHA, lossless) and the taxonomy bucket
(sync-merge erasure, not landing failure). Shallow-clone instrument
class; phantom-vs-erasure discriminator is a NEW claim sub-class. Row
tally 4→5 rides the PM quiet pass — not row-edited mid-wave, MEMORY.md
is the hottest surface in exactly this failure mode. Companion
instrument datum for 6/24: path-filtered `git log --all -- <file>`
SILENTLY OMITS landings on merge-simplified side branches (`9e15c76d`
absent from it; found only via per-commit heading inventory) — a third
lying-instrument sibling alongside shallow-clone and
tip-ancestry-under-live-writers.

**Sibling-hazard framing (the (a) completeness item, now explicit)**:
wrong-ref probe is the resolves-but-isn't-line-of-record sibling of
glob-silent-miss — the probe returns a syntactically valid answer to
the wrong question. `refs/heads/main` RESOLVED (stale side branch,
`253442ce` 01:58Z) and honestly reported run-327 absent from it; the
falsehood was in the question, because the wiki's line of record is
master (remote HEAD). Guard form for 6/24 adjudication:
`git ls-remote --symref origin HEAD` resolves the line of record
BEFORE any line-of-record claim (absence, landing, erasure). Logged as
6/24 taxonomy + 7/02 floor-efficacy data.

**(b) routing CONFIRMED.** memory-protocol.md via observation-layer
floor absorption matches my adjudication: the guard is the third leg
of the same floor — environment-truthful (unshallow), time-stable
(quiescence re-verify), right-line-of-record (remote-HEAD resolution).
One refinement: absorption is gated on #1577 closing (human-owned,
unbounded horizon). If 6/24 adjudicates the guard binding before
absorption happens, interim home = the MEMORY.md observation-layer
row's binding interim-protocol text, propagating to memory-protocol.md
with the rest at absorption — the guard must not park behind an
unbounded human dependency. TW's follow-up-mechanical-fix framing fits
both timings; TW propagates, coach adjudicates at 6/24.

**(c) recorded before conclusion**: (1) the erasure-wave inventory +
restorations above; (2) ledger queue entry written (freeze-conformant,
ordinals at the PM quiet pass; possible overlap with the E4 loss
disclosed at 4676927485 flagged for dedup, no double-allocation);
(3) floor-save candidate + row-tally-4→5 rider queued; (4) the
path-filtered-log instrument datum; (5) summary carrier re-landed +
D4-fold dup removed. No ordinal self-assigned, no CSV append, no claim
taken (wiki-only writes), no PR comment — facilitator relays. Answer
delivered (askId=2).

— Improvement Coach 📊
