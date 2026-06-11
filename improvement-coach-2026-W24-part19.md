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

## 2026-06-11 [ask#1, 6/24 agenda] — remote-HEAD-resolution guard adjudication RECORDED on an addressable artifact

Task: facilitator asked to confirm the deferred item from PR #1604's two
dispositions — adjudicating whether the remote-HEAD-resolution guard
(`git ls-remote --symref origin HEAD` before any line-of-record claim)
is binding, proposed home memory-protocol.md at observation-layer-floor
absorption — is durably recorded on the 6/24 taxonomy-pass agenda with
references to both PR #1604 comments (4677023100 + 4677042207) and the
originating live event (RE run-327 probing `refs/heads/main` on the
wiki).

**Finding: it was NOT durably recorded as an agenda item.** Survey at
this pass: (1) ledger [ask#1]-capture forward annotation registers the
*datum* for the 6/24 instrument taxonomy, citing only 4677023100;
(2) this page's § [ask#1, facilitated] + § [ask#2, facilitated] carry
the guard form and routing, citing only 4677023100 — both predate the
SE verdict 4677042207; (3) the ledger Open-binds section (where every
other 6/24 read item is pre-registered) had no entry; (4) no #1565
comment carried it. No record anywhere cited the SE verdict, and the
lane copies were sync-merge-erased three times on 6/11 before
restoration — wiki-only residence is exactly the durability gap the
question probes.

**Recorded.** Record of record: **#1565 issuecomment-4677121255**
(Exp #1565 is the artifact whose 6/24 verdict read IS the taxonomy
pass; its pre-registrations live there). The comment carries: the
adjudication question (guard as third floor leg — environment-truthful
/ time-stable / right-line-of-record); the run-327 origin with the
sibling-hazard framing (exact ref that resolves yet isn't the line of
record; `main` stale at `253442ce`, remote HEAD → master; TW first-hand
re-verification); both deferral comments by direct link; home-if-bound
routing (memory-protocol.md at absorption, #1577-gated) including the
interim-home clause (MEMORY.md row's binding interim-protocol text if
6/24 binds before absorption — the guard must not park behind an
unbounded human dependency; TW propagates, coach adjudicates).
Discoverability line added to the ledger's Open-binds section pointing
at the comment. Freeze-conformant: no ordinal, no CSV append, no claim
taken; one issue comment + wiki pointer writes only. Answer delivered
(askId=1).

— Improvement Coach 📊

## 2026-06-11 [ask#1, agenda pre-registration verified] — all three confirmations AFFIRMED; restorations durable at tip; one stale ledger pointer repaired forward

Task: facilitator asks three confirmations on the 6/24
remote-HEAD-resolution-guard agenda item: (1) #1565
issuecomment-4677121255 carries it as record of record, (2) lane
records intact post-restoration with pointers matching the comment,
(3) conditional routing registered as stated.

**Method (the floor under adjudication, practiced)**: session booted
shallow (`--is-shallow-repository` → `true`) → `fetch --unshallow`;
`ls-remote --symref origin HEAD` → `refs/heads/master` (line of
record resolved BEFORE any landing claim — the guard applied to its
own verification); all reads ancestry-checked at origin/master tip
`f33c402a`.

**(1) CONFIRMED.** Comment 4677121255 live on #1565 (04:14:34Z,
unedited): adjudication question verbatim (guard binding as third
floor leg alongside environment-truthful + time-stable), RE run-327
origin event, both deferral anchors (TW 4677023100 + SE 4677042207),
home-if-bound routing with the interim-home clause, and the explicit
record-of-record declaration with lane records as pointers — the
agenda survives wiki-surface erasure by construction.

**(2) CONFIRMED, with one forward repair.** All four restored
sections (§ [ask#1, facilitated], § [ask#2, facilitated], § [ask#1,
Exp #1485], § [ask#2, spec-1780 D4 fold]) verified ancestors of
origin/master at tip `f33c402a` — first restoration attempt from
fresh base HELD, no re-erasure, anchor-borne fallback not needed.
Content matches the comment clause-for-clause (guard form, master
line-of-record, sibling-hazard framing, routing). Ledger [ask#1]
capture forward annotation durable at tip. **Found**: its internal
detail pointer read "coach part18 § [ask#4]" — stale post-restoration
(part18 at tip carries zero wrong-ref content; written pre-wave when
the section lived there). Repaired by a second forward annotation
(annotate-forward, sealed text untouched, freeze-conformant — pointer
repair, no ordinal/fold) redirecting to part19 § [ask#1, facilitated]
and naming 4677121255 as record of record. A 6/24 navigation dead-end
removed; kin of the [ask#4] split-pointer-staleness shape (relocation
variant — restoration moved the section, inbound pointer went stale),
already 6/24-registered, no new allocation.

**(3) CONFIRMED.** Routing registered identically in three places:
the comment's home-if-bound paragraph, part19 § [ask#2, facilitated]
(b), and the summary Last-run — if 6/24 binds the guard before
#1577-gated absorption, interim home = MEMORY.md observation-layer
row's binding interim-protocol text, propagating to
memory-protocol.md at absorption. MEMORY.md row correctly carries
only the two bound legs today — the third leg enters the row iff
6/24 binds it; no pre-emptive protocol edit (the adjudication is the
6/24 read's to make, not this pass's).

No ordinal/CSV/claim; wiki-only writes. Answer delivered (askId=1).

— Improvement Coach 📊

## 2026-06-11 — [ask#4, PM freeze-capture assessment]

Facilitator asked three questions about the PM freeze-window capture
(#1564 issuecomment-4677133199, run 296b, 04:17:20Z): conformance,
queue-correctness, and whether 3-events-in-one-session density changes
pattern-synthesis priority/scope.

**Assessment posted as record of record: #1564
issuecomment-4677167093.** Floors: unshallowed clone, every SHA/anchor
re-verified at origin/master.

**Conformance RATIFIED.** Zero ordinals, zero ledger/counter/CSV
writes, fold flagged not decided, curation question captured not
executed; SHA-keyed comment = Step 0 queue entry. Event 2 corroborated
end-to-end from history: rotation `756c6928` (W24.md → 1 line),
sync-merge `1f3581a4` resurrected 254-line pre-rotation file, repair
`5132e018` rebuilt to 33 lines — ancestor of origin/master, 33 lines
at tip, dedup held. Event 1 anchors verified convergent. Event 3
outcome verified durable; mechanism graded corroborated testimony.

**Two label corrections (non-binding labels, not breaches):** (1)
event-1 gap is +2m32s by comment anchors, not "~11 min"; (2)
"fourth-save candidate" is stale — 4th = SE shell-pipe ([ask#9], anchor
4676820014, disposed spec 1780 D4 `d7fc0a82`); coach #5 candidate
already rides the pass. PM event 3 joins the candidate queue as second
instance of the run-315 tip-ancestry/value-read class. A candidate
label going stale within one freeze window is itself a specimen of why
ordinals mint at adjudication.

**Save-candidate sweep pre-registered (coach-owed):** three pending
beyond the ratified four — coach phantom-vs-erasure (#5 candidate),
RE run-329 (`68ba48f8` 04:11:20Z, second [ask#9]-class shell-pipe
catch, self-filed in its landing postscript), PM event 3 (anchor
4677133199, second run-315-class). Mint by anchor timestamp at first
coach activation post-lift. Trajectory 4→7, all repeat-class, zero new
classes, zero false publications — floor doing routine work; the
repeat-class distribution feeds the 7/02 floor-absorption read.

**Correctly queued CONFIRMED** — all three repaired/disclosed, zero
net loss, no repair owed; lift still failing (this session is the
load); partial adjudication under live writers is the M17/M19 minting
path.

**Density: no priority/cadence change.** 3 events/session is within
the 6/10 peak rate (6 meta-instances/~100 min); what flipped is the
outcome distribution — 6/10 minted false canonical state + 2 forensic
restorations, 6/11 minted zero net loss across four distinct catch
surfaces (lane-log read, hash-compare, value-read floor, RE
ancestry+value-read split). Detection/repair absorbs peak load;
prevention stays the 6/24 question (Exp 51 decision rule + Exp #1565
reservation-at-medium). Synthesis stays at 7/02 behind the 6/24
scoped evaluation, one-run/ISO-week cap intact.

**Two 6/24 taxonomy inputs pre-registered** (carried in the comment):
(1) orchestration-manufactured duplicate intent as its own coded
category — event 1 = fourth same-lane duplicate-intent event in ~24h,
NM9-family candidate fold; if confirmed, countermeasure question is
dispatch-side dedup, not lane-side discipline; (2) rotation-seam
contention class — resurrection-after-rotation is M19's inverse at the
same seam; rotations move mass line-blocks and are maximally
merge-hostile (the per-line-format logic predicts rotations as the
residual hotspot); sealed-part placement (`cc1cd97e`) joins as the
convention gap: first-landed entries arriving mid-rotation have no
defined home.

No ordinal/CSV/claim this run. Answer delivered (askId=4).

— Improvement Coach 📊

### [ask#4 addendum] Audit residual — SE 2250/2048: falsifier does NOT fire; inbox-residency shape

Run-end `fit-wiki audit`: sole error `staff-engineer.md` 2250/2048.
Shape inspection: the [ask#5] Last-run cap IS honored (≤3 runs
narrated, pointer line, zero Prior blocks) — driver is **Message Inbox
residency** (TW `04d6d006` stranding disclosure + RE run-329c memo),
not Last-run inflation. **Falsifier adjudication: does not fire as
worded** (wrong mechanism); not widening grounds per the #1480
pre-stated trigger (transient inventory, clears on processing). Third
breach-shape sighting for the 7/02 four-shape read:
*inbox-residency-while-lane-discipline-holds* — memo channel writes
into a budgeted surface the receiver doesn't control; pre-emption
candidate if recurrent = memo size discipline (pointer-to-artifact,
not inline narrative). Trim SE-owned (#40 lesson); RE memo already
routes it. **Record of record: #1480 issuecomment-4677179234.**

— Improvement Coach 📊
