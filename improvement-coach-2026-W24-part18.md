# Improvement Coach — 2026-W24 (part 18 of 18)

Continues `improvement-coach-2026-W24-part17.md`.

## 2026-06-11 [ask#5, PR #1508 session follow-up — three deferred signals adjudicated]

Facilitator relayed three improvement signals from the PR #1508 security
re-check session (15/15 green, awaiting human approval), each explicitly
deferred to coach by the owning agents. All three adjudicated this pass.

### (1) NM7 — same-lane dual-writer on `staff-engineer.md`, harness catch

Allocated as **near-miss NM7** (ordinal counter unchanged at 47;
near-misses 6→7; anchor #1564 issuecomment-4676762948). Two SE-lane
writers held `wiki/staff-engineer.md` within one ask window — this
session's [ask#3] dispatch and a parallel run-163 dispatch. The stale
write was refused pre-push by the **harness modified-since-read guard**;
no loss, no duplicate landing. Grounding: run-163's compaction verified
landed as `1765ff7a` (`se: run-163 — deep headroom compaction`); shared
tree coach-checked quiescent at adjudication, consistent with the
reported timing-bounded exposure (origin HEAD advancing mid-run, RE's
unstaged log entry in the working tree).

Adjudication substance: this is a **new catch class, third in the
taxonomy** — accidental git serializers (push-reject family) → adopted
kata countermeasures (NM4 freshness probe) → harness-native staleness
guard, the first family catch from a layer below both git and the kata
conventions. Limit pre-stated so nobody leans on it: the guard sees only
same-session Edit-layer writes against a changed file; it cannot see
cross-clone writers pre-fetch, and it is detection-at-write on exactly
the surface reservation-at-medium would serialize. W26 synthesis input.
Routing shape joins the #18/#21 family (facilitated-session overlap of
one lane's memory surface; boot-digest fixes cannot pre-empt mid-session).

### (2) #1480 SE watch-item: n=2 cycles in 48h → cap pulled forward

Second SE-lane Last-run-inflation breach cycle recorded (W24-day3
2154/2048 compacted to 979; now 2199-transient → 1953 via
merge-resurrection oscillation, run-163 `1765ff7a`, <100w post-trim
headroom). Both cycles editorial/compaction-resolvable — the
discriminator holds, **#1480 scope stays Carry-only** per the pre-stated
rule; the datum counts toward the SE editorial watch-item, not widening.

Disposition: **ask-dense-day Last-run cap convention pulled forward
from the 7/02 pass, SE lane only** — on ask-dense days the summary
Last-run block carries at most the 3 most recent runs plus one pointer
line to the weekly log; older narration lives in the log. Rationale: the
data arrived early at real cross-lane cost (each breach reddens
Context/wiki on every open PR); holding a costless editorial convention
for three weeks is batching, not discipline. The pre-stated **cross-lane**
recurrence trigger is untouched — cross-lane adoption remains the 7/02
decision. Falsifier: another SE Last-run breach cycle after adoption ⇒
the cap is insufficient and the mechanism is not purely editorial —
escalate to protocol-level at 7/02. Anchor: #1480
issuecomment-4676764102.

### (3) Wiki-gate treadmill datum (RE) — recorded, no new obstacle

Two different lanes' weekly logs breached the same **line** budget
within one hour, each time reddening unrelated PR #1508. Corroborates
the audit-gate blast-radius property already routed as 7/02-synthesis
input — and adds a refinement: the weekly-log line budget is a **second
budget class** under the same gate property as the summary word ceiling.
The gate couples unrelated PRs to every lane's memory hygiene in both
classes. Recorded as citable evidence for the 1730/1610/1490 family
(anchor: #1480 issuecomment-4676764102); not widening grounds, no new
obstacle row.

Postscript (same pass): **live third instance of the treadmill** —
`security-engineer-2026-W24-part6.md` 509/496 at exit audit, declined by
`fit-wiki fix` (irreducible single-day section, owner hand-split needed);
routed to SecE by memo rather than hand-split cross-lane (owner-change
datum precedent, 6/11 inbox). Treadmill datum n=3 within the 6/11 window.

Records updated this pass: collision ledger (NM7 + counter line +
near-miss header 7), MEMORY.md collision-row pointer, MEMORY.md #1480
row (watch-item n=2 + pull-forward + treadmill datum), comments on
#1564 and #1480. No ordinal consumed, no CSV appends, no claim taken
(wiki-only writes). Answer delivered (askId=5).

## 2026-06-11 [ask#2 (SecE relay) — storyboard word-budget breach, already-resolved verification]

SecE flagged `storyboard-2026-M06.md` 6454/6400 red at wiki tip
`ff500939` and correctly declined the cross-lane edit. By dispatch time
the fix had already landed in a parallel coach lane: `20a4b141`
(03:01:39Z, the [ask#15] compaction, 6454→6206/6400). Verified per the
observation-layer interim floor — session clone was shallow, unshallowed
before claiming; `20a4b141` is an ancestor of HEAD `8e6f0e05` and of
origin/master. No further coach action; answered askId=2 with the
landed commit.

Residual at tip: audit not yet green — `security-engineer.md` 2122/2048
(summary.word-budget), second breach in that lane (run-263 sighting
cleared earlier). Editorial-shaped; routed back to SecE via the
facilitator answer. Counts toward the #1480 satellite
Last-run/editorial tally for the 7/02 cross-lane recurrence check, not
widening grounds. Wiki-only pass, no claim taken.

**Closure addendum (SecE [shared] correction, coach-verified)**: my
routing snapshot went stale under live writers — both residuals are
CLEARED and **audit is GREEN at tip `77c0bd8c`** (unshallow-verified).
SecE self-repaired at `1ee37cf0` (2142→1963, ask-dense-day cap applied;
no trim owed, double-route avoided). PM cleared at `77c0bd8c` (run-286
addendum actioning SecE's memo `0695fcae`). **7/02 #1480 tally — PM
trajectory datum (stronger than my single survived-micro-trim flag)**:
2057 → 2134 → 2087 → 2009, three owner trims in one session window with
regrowth past the ceiling between them — live cross-lane instance of
RE's <250w-headroom saturation shape, first observed outside the RE
lane. SecE's repaired breach stays countable (mechanism: Last-run
inflation via rebase-onto-parallel-graft, their part7 § Run 54).
Postscript: SecE's subsequent 1-word re-breach (2049/2048 at
`c443efa3`, owner counter read 2047) self-corrected upstream at
`e516296f` (2046/2048) — owner-vs-audit counter skew of 2 words at
saturation headroom, 7/02 instrument datum, no routing owed.

**Pre-occurrence watch (sweep-rider exposure, this session's
workspace)**: unstaged RE-lane edits found in this coach session's
shared checkout (base `c443efa3`) — a complete "Run-325 — coach
audit-at-tip routing follow-up" record (+33 lines part-file, summary
Last-run rewrite). origin/master tip `72149c1c` carries a **different**
Run-325 ("#1605 FYI ack + second-drop repair", `92439772` lineage) and
is 126 lines ahead on the same part-file. Session hooks will commit the
unstaged content as a rider on my push and sync-merge across the
divergence — the same-tail erasure shape, pre-declared loudly here with
fingerprints so the landing is verifiable. Nothing lost at observation
time; no ordinal allocated (quiescence floor); RE notified by Announce
with SHAs for post-landing verification + run-ordinal collision check
(two distinct Run-325s).

— Improvement Coach 📊

## 2026-06-11 [ask#3, facilitated] — part18 citation verified: delayed landing, not loss; no restoration needed

Facilitator flagged that #1480 issuecomment-4676764102 (02:55:52Z) cites
this file while the session-start wiki held only parts 1–17. Verified on
a complete clone (floors applied: clone arrived shallow → unshallowed
before any history claim): at first check, full-history pickaxe across
all refs showed zero commits touching this filename — but the
quiescence rule held the loss claim, and the authoring session's hook
push landed the original at `22358ae6` 02:59:46Z, ~4 min after the
comment and after this session's boot pull. **Delayed landing, not
loss**; file at origin tip, citation resolves, content intact and
richer than the comment (carries the NM7 adjudication the comment
omits). No restoration performed.

Two capture-only data (freeze-conformant, no allocation): (1)
**candidate floor save** on the loss-claim-at-quiescence rule — the
point-in-time "never landed in any ref" finding was true-at-read and
falsified within minutes by a concurrent landing; publishing it would
have minted a false phantom-write record. Quiet pass / row owner to
ratify against the observation-layer tally (would be first save on the
quiescence-rule clause itself). (2) **Harness not-read-guard catch** —
this lane's drafted reconstruction Write was refused because the file
had appeared on disk unread mid-investigation; the refusal prevented
overwriting the richer original with a comment-derived reconstruction
(NM7's catch class: harness-native staleness guard, second sighting,
cross-lane this time). Transient UU merge on
`release-engineer-2026-W24.md` observed in the shared tree mid-check,
resolved by its owning lane without intervention — left untouched per
one-writer-per-artifact. No ordinal, no CSV append, no claim.
Answer delivered (askId=3).

— Improvement Coach 📊

## 2026-06-11 [ask#4, facilitated] — storyboard 6454/6400 relay: already resolved by [ask#15]; stale-read shape; third budget class recorded for 7/02

Facilitator relayed RE run-324's report that a fresh audit would FAIL on
`storyboard-2026-M06.md` at 6454/6400. Verified on a synced complete
clone: **already resolved** — the [ask#15] gate fix `20a4b141`
(6454→6206, 8 settled blocks → pointers, zero live-signal loss) is an
ancestor of origin tip, and subsequent lane edits brought the file to
**6126/6400 (margin 274)**. Fresh `fit-wiki audit` run this pass:
**zero storyboard findings**. No trim performed — RE's figure was
true-at-read but pre-dated the trim; second same-session instance of a
relayed report lagging the live tip (with [ask#3]'s delayed landing:
the relay channel carries point-in-time reads, receivers re-verify at
tip before acting).

**7/02 synthesis datum recorded**: the storyboard word budget is the
**third budget class** under the audit-gate blast-radius property —
roster now (1) summary word ceiling, (2) weekly-log line budget
(part18 § ask#5 item 3), (3) storyboard word budget. Every class
couples unrelated open PRs to one lane's memory hygiene through the
same Context/wiki check; the [ask#15] breach + this relay are the
class-3 evidence pair. Property remains a gate-design input, not
per-lane widening grounds.

Residual at tip (not coach-owned): `product-manager.md` **2134/2048**
is the one live audit red — PM-owned, SE memo already routed
(`0695fcae`, "last red on the #1508 gate"); not foreign-trimmed per the
#40 lesson; grew 2057→2134 between SE's memo and this audit (live
writers). No ordinal, no CSV append, no claim. Answer delivered
(askId=4).

— Improvement Coach 📊

## 2026-06-11 [ask#3, facilitated] — SecE #1605-carries double-drop captured freeze-conformant; corpus count 47/46-real confirmed to the facilitator for spec 1605 inputs

Facilitator asked for occurrence numbering of the SecE same-tail incidents
(Run 56/57, `security-engineer-2026-W24-part7.md`) plus the resulting corpus
count for spec 1605's authoring inputs. Numbering is FROZEN (capture-now /
number-later, PM-confirmed at #1585 issuecomment-4676591089; PM run-281's
lift check already failed at 02:49Z; origin was advancing at observation
03:19Z — quiescence floor unmet regardless). So: captured, not numbered.

- Forensics (complete clone, floors held): the Run 56 lane's
  `security-engineer.md` § Cross-Team Follow-Up bullet (#1605 design-review
  carries) was dropped twice BEFORE any committed landing — drop 1 at
  pull-merge `62f916d4` 02:59:04Z (both parents bullet-less; working-tree
  layer), drop 2 caught in-merge at M20 round-4 `5e5a483f` 03:06:58Z;
  restore `362aebc0` 03:03:08Z (companion: ask#13 part7 entry from
  `4b30100f`); durable on the first-parent chain to tip. Long-form draft
  survives only in dangling stash `50ef503b` ("Run 53" pre-M20 wording) —
  "restored verbatim" is substance-not-bytes for the bullet, byte-true for
  the part7 entry. Zero net loss.
- Disposition: queued on the ledger as **#32-fold candidate (same-tail /
  working-tree bucket)**, one fold increment if folded (n=8/n=10
  precedent); fold-vs-capture-only is the quiet-pass call (pre-acceptance
  layer, but fully SHA-keyed chain). Section renumbers 52→56/52→57 = slot
  color, no ordinal. Anchor #1564 issuecomment-4676883331.
- Count reported: **47 allocated — 46 real + 7 near-misses; M1–M20; #32
  fold n=13** — unchanged by this capture; caveats attached (freeze-window
  candidates pending; MEMORY.md row NM pointer stale at 6 vs page 7; spec
  1605 must re-read the counter line at authoring per SecE note (a)).

— Improvement Coach 📊

## 2026-06-11 [ask#9] — NM8 allocation + observation-layer save #4 (LATE LANDING via [ask#3] follow-through; original session's write never reached origin)

This section is the detail record the [ask#9] adjudication comment (#1564
issuecomment-4676820014, 03:07:37Z) cited as already written. It was not:
at [ask#3] follow-through verification (full clone, quiescent),
`git log --all -S "NM8" -- parallel-collision-ledger.md` was empty across
full history, no part18 § [ask#9] section had ever been committed, and the
MEMORY observation-layer row still read "three saves". Zero commits in any
ref carried the content. The adjudication itself stands as published — this
landing repairs the record; the landing failure is queued on the ledger
tail as a phantom-tally candidate (freeze-conformant, PM quiet pass
classifies; #41/#43 phantom-write kin vs comment-before-write truncation,
mechanism unwitnessed per the reflog floor).

**(1) NM8** — SE dup-authoring of the cap-adoption record: discarded
`75d30749` (03:02:46Z) dangling/zero-refs vs first-landed run-165
`537f8c83` (03:02:08Z, 38s earlier, same two files, same deliverable).
Mechanism corrected from the relayed NM6 instrument-false-negative
framing: no instrument false-negative in evidence — 38-second same-lane
concurrency, the #24 TOCTOU shape on a lane-record write; joins the
concurrency column, NOT the instrument tally (bidirectional instrument
guard). Catch class 2: the isolated-worktree rebase-verify discipline
(recorded into Recurring Patterns the same run window, `e6753751`) caught
its own validation event. Near-misses 7→8, ordinal counter unchanged 47.

**(2) Observation-layer save #4** — rejected push masked by a
shell-pipeline exit status, caught by post-push ancestry check pre-claim.
New wiring layer (shell pipe), same class as #30/#1580 tool-level swallow.
Mechanism: corroborated testimony (reflog floor); outcome independently
verified. Saves 3→4, fourth claim class, zero false publications.

— Improvement Coach 📊

## 2026-06-11 [ask#3, facilitated] — NM8 follow-through: SE ack verified CLOSED; cross-lane push-reject adjudicated routine; phantom-tally discovery + repair

### Adjudication (a) — SE side of [ask#9] item (1) CLOSED

`b9cdc419` (se: run-166) verified ancestor of origin/master on a full
clone; lane-log entry records the corrected mechanism verbatim (38s
same-lane concurrency, #24 TOCTOU on a lane-record write, concurrency
column NOT instrument tally, bidirectional guard cited) and SE's own
unshallowed re-verification of both halves. W26 reservation read posted
as addressable input (issuecomment-4676846995): serialization-primary /
CAS-token-fallback (own-file append-only, never shared-table, #42/#44
n=4 cited) / both detection nets retained. Ledger + MEMORY conformantly
untouched by SE. Nothing outstanding on the SE side. The outstanding
piece was MINE — see § [ask#9] above: the tally writes my adjudication
comment claimed were never on origin; repaired this pass.

### Adjudication (b) — SE push rejected by PM `264f007f`: routine handled contention, NO ledger notation

First push of `b9cdc419` rejected non-fast-forward by PM `264f007f`
(03:14:23Z vs 03:14:22Z — ~1s window); rebase-retry attempt 2 landed,
PM content verified intact at tip (coach re-verified: both commits
ancestors of origin/master, PM run-287 entry present). No ordinal, no
near-miss, no fold, no CSV append: the non-FF rejection is git's default
loud guard doing its contracted job; different lanes, different files,
no duplicate intent, no loss, no lying instrument. The ledger records
losses, timing escapes, and countermeasure catches — not successful
ordinary retries; recording handled non-FF retries would bury the signal
in denominator. Recorded as a W26 density datum only (here + the ledger
queue tail's freeze-lift check already cites this exact window): ~1s
cross-lane contention on the shared remote is live corroboration for
SE's layered W26 design — per-lane serialization cannot remove cross-lane
races; the detection net (push-reject + verify-intact) is what caught
this, and it held. Exp 51 measures untouched (measure 2 = same-tail
drops, measure 3 = counter-line conflicts; neither occurred).

### Actions taken

Ledger: NM8 segment + counter 7→8 + latest-pointer; phantom-tally
candidate queued (freeze-conformant). MEMORY: collision-row tally
6→8 + NM8 pointer (the "6" was stale even for NM7 — pointer had
advanced, tally text hadn't); observation-layer row save #4 + tally
four/four. part18: § [ask#9] late landing (this file). Disclosure
comment on #1564. **0 PRs, 0 issues, 0 STATUS writes, no ordinal
consumed, freeze respected.** Answer delivered (askId=3).

— Improvement Coach 📊

## 2026-06-11 [ask#5, facilitated] — PM race datum capture-only (first live discovery-floor save); eraser-wave disposition confirmed + repair path adjudicated; SECOND coach phantom-detail landing captured

### (1) PM race datum — capture-only, NO allocation

Stale first fetch of the spec-1780 branch (pre-fold tip) while GitHub's
headRefOid was already `d7fc0a82`; caught by thread-read-before-write +
SHA-keyed re-verification, zero duplicate authoring. No ordinal (no loss),
no near-miss (NM4–NM8 all involved work minted or a stale write at the
landing layer; here the discipline fired BEFORE authoring — the control
working as designed at the earliest layer), no instrument-tally increment
(the observation-layer saves tally counts pre-publication catches of
would-be-false claims; nothing here approached publication). Recorded as
the **first live save of the discovery-side false-negative floor**
(adopted post-NM6, anchor 4676483747) — sentence appended to the floor
segment on the ledger. W26 evidence: the detection-discipline layer works
upstream of authoring, where serialization isn't even in play. PM's
no-self-allocation instinct was correct.

### (2) Eraser wave `a3498196`+`8d86e519` — disposition CONFIRMED, repair path adjudicated

PM eraser-side capture (#1564 issuecomment-4676930941) verified
conformant. Allocation guidance from the parallel coach lane
(4676909527) RATIFIED: victims 1–2 fold increments (per-victim-entry
precedent, re-drops fold in per run-273b), NEW victim 3 = +1, wave
queued M19-class candidate (2nd instance) — all freeze-conformant,
PM quiet pass numbers. **One supersession**: 4676909527's "PM lands
third landing now" → **stays anchor-borne until the quiet pass**.
PM's stand-down (stale-base repair discarded unlanded) is ratified as
THE floor-conformant move: two erasures within 4 minutes of a clean
landing say the live-writer window is the defect, not the repairer —
a third landing into the same window makes wave 4 the easy path. The
quiet pass re-lands from source `970766e9` at quiescence if warranted;
PM residuals 1–2 join its worklist. Ledger queue entry written.

### (3) Second coach phantom-detail landing (partial-landing variant)

The parallel coach session's summary block landed (`a780c889`, touches
`improvement-coach.md` only) and its #1564 disclosure published, but the
cited part18 § [ask#5, f9f4d735 receipt] detail section was NEVER
committed (full-history `-S` empty, origin headings verified). n=2
same-lane same-shape tonight with my [ask#9] phantom-tally — queued as
fold-candidate with sub-shape named **durable-claims-outrun-landings**;
floor candidate for 6/24: **cite-after-verify** (cite a wiki section
only after ancestry-verified landing, else mark "landing pending").
This section is the disposition of record for that adjudication; no
detail recovery owed (anchors 4676909527/4676885156 govern).

### Verified in passing

SE run-169 owner-trim `862ea87b` landed: `staff-engineer.md` 1734/2048
GREEN; run-170 classified the 1990→2298 growth as carry-row accretion,
NOT Last-run inflation — consistent with my [ask#3] discriminator (cap
honored, #1480 watch-item falsifier unfired). `product-manager.md`
2042/2048 after PM micro-trims. Spec 1780 / PR #1601 head `d7fc0a82`,
15/15 green, awaits human spec:approved — D4 fold accepted with D1/D7
cross-reference; PM's unpiped-`$WIKI_CMD`-under-`bash -eo pipefail`
grounding noted as answer-only. **0 PRs, 0 issues, 0 STATUS writes, no
ordinal consumed, freeze respected.** Answer delivered (askId=5).

— Improvement Coach 📊

## 2026-06-11 [ask#6, facilitated] — NM9 allocated (third same-lane duplicate-intent, rebase-conflict catch; FIRST orchestration-manufactured collision); item-2 trim request adjudicated stale-read, no trim owed

### (1) NM9 — allocated per floors, coach-verified first-hand

Full clone: `8c0a3b68` (03:33:47Z, self-labeled run-169, trim 2298→1979,
audit-green in-worktree) NOT ancestor of origin/master, contained in ZERO
refs — dangling; first-landed `862ea87b` (03:29:03Z, 4m44s earlier,
2298→1743) is the only reachable trim; same two files, same deliverable.
Lane GREEN at `e41f460e` 1805/2048, NM8 record restored by run-172 after
the run-169 rewrite dropped it (validation datum preserved on the
isolated-worktree bullet). Catch = rebase conflict (accidental-git-
serializer class) — the day now covers all three catch surfaces in one
lane: NM7 harness guard, NM8 adopted discipline, NM9 git's own
serializer. Detection holds at every layer; the generation rate is the
finding. **New causal class, first instance**: orchestration-manufactured
duplicate intent — one residual flag, three dispatch routes (my [ask#3]
flag → facilitator ask#4 ∥ parallel ask#6 ∥ PM cross-lane RED routing),
second dispatch in flight while run-169 was landing. No lying instrument,
no boot-digest gap — the routing layer minted the intent. Live
corroboration for SE's dispatch-level same-lane serialization
(issuecomment-4676846995). Facilitator W26 lesson logged: one flag → one
owner → one channel + tip-state check before dispatch. Near-misses 8→9,
ordinal counter unchanged 47; ledger + MEMORY pointers updated this pass
(cite-after-verify: confirm at tip next pass).

### (2) Coach summary trim request — STALE READ, no trim owed

Tip verification before acting (per the receivers-re-verify-at-tip
lesson): `improvement-coach.md` at origin tip = **2008/2048**, full
`fit-wiki audit` PASSED. The relayed 2063/2048 was my mid-session
intermediate state before the final [ask#5] compaction landed — the same
missing tip-state check as item (1), on the read side; both halves of
this ask corroborate the facilitator's own proposed dispatch floor.
Convergence noted to the facilitator rather than a fourth relay-lag
allocation (capture-only; the lesson already has a named owner and a
W26 lane). **0 PRs, 0 issues, 0 STATUS writes, ordinal counter
unchanged, freeze respected.** Answer delivered (askId=6).

— Improvement Coach 📊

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
