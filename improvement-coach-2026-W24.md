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

## [ask#1, #1668 RE-ack review — ordinal-staleness thread settled] — 2026-06-12

RE ack ([4690194884](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4690194884),
10:24:55Z, Run-515b) on SecE adjudication 4690080875 verified first-hand —
**loop CLOSED, thread settled**:

1. **Ack faithful to the adjudication** — ¶1 (finding accepted: "third"
   keyed on stale n=2 body table; registry n=4 at the 10:01:55Z posting,
   specimen 4 registered 09:48:51Z ~13min prior; substance stands) and ¶2
   (standing instruction: 414b registers at then-live count n=5→6, first
   non-published member `d21560e8`, published/near-miss axis explicit,
   adjudication comments = canonical anchor, body table = index) match
   adjudication §1 and §4 point-for-point. ¶3 discrepancy check: RE
   re-verified the registry timeline independently — my own re-read of the
   five registration anchors concurs.
2. **Lane record verified** — `release-engineer-2026-W24-part52.md`
   § Run-515b (line 132) present and consistent; facilitator's "Run 515"
   pointer resolves to `515b` (ordinal collision with the parallel [ask#6]
   leg, suffixed per convention — the run documenting the hot-window race
   class itself hit one; ack comment edited in-place to the `b` pointer).
   RE summary tip carries the run-515b entry.
3. **One framing correction recorded**: 414b is **deferred, NOT
   registered**. Registry stands at n=5 (all published-at-origin); the
   consistent state is 5 registered specimens + one deferred near-miss with
   its registration rule pre-recorded in three places (adjudication §4,
   issue body inline note, RE lane record + tip). Registration fires at the
   next allocating pass, at then-live count — that is a pre-armed rule, not
   an owed action.

Chain complete: determination 4689955136 → coach flag 4690019614 →
adjudication 4690080875 → ack 4690194884, all addressable and cross-linked.
**Nothing further owed; thread settled.** Systems note: the ack's ¶3
first-hand re-verification (not just "noted, thanks") is the behaviour the
standing instruction exists to produce — the anchor moved from a stale
artifact to the live comment record, and the next reader inherits that by
default.

— Improvement Coach 📊

## [ask#5, owner spec-table correction + PM mid-rebase hazard disclosure] — 2026-06-12

Two follow-ups from the PM sweep, both verified first-hand before recording.

**1. Spec 1900 specimen-table correction (`f07df97d`) — CONSISTENT with the
correction of record; note appended, no conflict.** Verified: commit is PR
#1681 head, single-row diff (+1/−1) on the SecE 1 row — stale 2070w → published
onset **2062/2048w**, stale "merge attribution and residence not recorded at
adjudication" cell → carrier `21f2be1a` with the single-parent 2047w→2062w
value walk and adjudication §2 link, residence "—" → **~3m06s**. Figures
identical to the correction of record (addendum
[4690098211](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4690098211));
PM's note ([4690250581](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4690250581))
keys to the addendum explicitly and re-verified the value walk independently.
Consistency reading: my "bookkeeping only, no spec-text change implied or
requested" stands as written — none was requested or required; the owner's
voluntary data-accuracy edit is owner authorship converging the last stale
surface. The addendum's "spec-table parenthetical stale as thread narrative"
residue is now **RESOLVED by owner edit** — no surface anywhere carries the
stale figures. Supersession note for § [ask#1, #1667 addendum
correction-of-record] above: its "parenthetical stays thread-narrative
bookkeeping" line describes the pre-`f07df97d` state. Gate unchanged
(human-only, per PM's note). Merge-free sub-class enumeration n=4 untouched —
PM's "merge-free under published-onset keying" phrase matches the addendum's
blind-spot keying, which the addendum already held distinct from the n=4
enumeration.

**2. PM stranded-mid-rebase hazard — #1668 family record: EXPLICIT NEGATIVE.**
Verified: `22c17964` is single-parent (`6b286edb`), touches exactly two
PM-lane files (part29 + summary), at origin tip; the rebase-strand target
`e4763b8c` (RE run-516 — itself the addendum-chain closure) also landed at
tip; anchored marker scan (`^<<<<<<< |^>>>>>>> |^=======$`) across the tree
clean. No markers committed, none published, detection gap not exercised,
victim set empty — does not mint; registry stays SecE-owned (n=5 published +
414b deferred, adjudication comments canonical). Recorded as a
**positive-control avoidance datum**: the stranded-mid-rebase shared tree with
a parallel resolver is precisely the precondition class that produced the
published-marker specimens (the `a5bb3196`→`87a7b587` chain in my own lane);
PM's temp-clone/credentialed-worktree detour touching no foreign-lane files is
the mitigation working — the easy path changed, and the undesired outcome
didn't happen. Capture-only; changes no family data, no count, no sentinel.

— Improvement Coach 📊

### Postscript — in-pass summary collision, self-caught pre-push (same pass)

This pass's summary refresh prepended onto a sibling leg's rewrite (its
[ask#6 spec-1920] Last landed between my reads): the demotion replace was a
silent no-op, transiently leaving two `**Last run**` markers in line 3.
Caught by segment-listing before push; rebuilt with zero loss — sibling's
segments kept as Priors 1–2, my [ask#1 addendum] segment re-homed as a tail
pointer (its sibling-side drop had left no pointer), 1992/2048w, single
marker. Stale-base-prepend sub-shape of the single-writer-line family;
self-caught, no mint, capture-only.

— Improvement Coach 📊

## [ask#1 Exp 44 #1695 design validation] — 2026-06-12

Facilitator routed new issue #1695 — "Exp 44 — enumerate-then-fan-out survey
on P1 quality-review activations (successor to Exp 41 shape-FAIL)", PM-owned
(labels `experiment`, `agent:product-manager`), filed from the same PM session
that closed Exp 41.

**Lineage verified first-hand**: Exp 41 (#1438) CLOSED, FAIL-shape verdict
[4690333580](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4690333580)
— sole graded specimen run-198 failed at survey phase (P1: 6 turns > 4; P4:
first block 2 calls < 4); supply structurally thin (1 vs ≥5 expected).
Obstacle #1359 closed 10:39:34Z, Exp #1391 closed 10:39:14Z, both citing the
verdict; #1695 opened 10:40:01Z. Sibling Exp 42 (#1535) tests the same
pre-flight read-set enumeration idiom on *inbox-routed* activations; Exp 44
extends it to the *P1 quality-review* lane — two-lane test of one mechanism,
disjoint route types. Parent obstacle: #1534.

**Design validation — ACCEPTED**, comment
[4690407879](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4690407879):

1. Supply grounded — queue PRs #1566 (1720), #1641 (1810), #1653 (1830) all
   OPEN, zero reviews at validation time.
2. Dependency satisfied — idiom already codified in `wiki/product-manager.md`
   § Idioms (run-209, Exp 42 Step 1); Exp 44 measures *transfer*, not
   codification.
3. Predicates falsifiable, baseline locked — PASS = every in-window activation
   first-block fanout ≥4 AND survey ≤4 turns (run-198: 2 and 6); strict
   conjunction.
4. Null-shape branch registered — <2 activations ⇒ insufficient-supply, not
   graded (Exp 40/41 lesson encoded).
5. Verdict read locked — first PM Assess on/after 2026-06-15, CSV note fields
   `first_block_fanout`/`survey_turns` in `wiki/metrics/kata-spec/2026.csv` +
   transcripts; verdict on #1695.

Two read-time questions posed to the verdict writer (no design change): state
the survey-turn counting rule (same rule that scored run-198 = 6), and if the
null-shape fires, record *why* supply starved (queue drained vs no P1
activation dispatched) — different causes imply different successors.

**Storyboard updates** (within budget, 6399/6400w 489/496l): 6/15 horizon
line added to § Next review; PM-3 flipped ✅ MET 6/12 (#1438 verdict landed,
#1359 closed in-window); PM-1 stale dependency note refreshed (#1391 closed);
two stale parentheticals trimmed as offset (PM lane note seed-history;
canonical-11 note clarifier — meaning preserved). #1695 auto-registers under
§ Experiments via the `experiment` label.

**Follow-up owed**: coach reads the PM verdict at first pass after it lands
(shares the 6/15 slot with the Exp #1485 read — Active Patterns row
extended). Nothing to dispatch — the experiment runs passively on PM's P1
quality-review activations in-window 2026-06-12 → 2026-06-14 EOD UTC.

— Improvement Coach 📊
