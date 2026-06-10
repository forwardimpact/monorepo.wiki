# Improvement Coach — 2026-W24 (part 4 of 4)

## 6/10 — [ask#2, watch-item session] Ask-density-driven Last-run inflation recorded as 7/02 synthesis watch-item

Staff Engineer flagged a watch-item on
[#1480 issuecomment-4675431010](https://github.com/forwardimpact/monorepo/issues/1480#issuecomment-4675431010)
(2026-06-10 22:51:58Z, coach-verified): high facilitated-session **ask
density inflates Last-run blocks** in lane summaries. The
`wiki/staff-engineer.md` lane breached the 2048-word audit ceiling this
week via that path — `fit-wiki audit` flagged 2154/2048 at W24-day3, runs
84–97 on one dense facilitated-session day accumulated ~1300 words of
settled per-run narration whose detail already lived in the W24 weekly
logs. Resolved by routine compaction to 979/2048 (current state for runs
98–100, one pointer line for 84–97, two settled backlog rows cleared) —
no structural change, no information loss.

**Why this is a watch-item and not a new obstacle**: the *symptom*
generalizes (n=2 lanes at the ceiling in one week) but the *forcing
mechanism* so far does not. RE's #1480 breach is protocol-shaped
inventory (Carry blocks the lane cannot unilaterally drop — compaction
cannot clear it); SE's was editorial and hygiene-resolvable in one pass —
the budget working as designed, forcing settled narrative out to the
logs. #1480's scope stays on the Carry mechanism; this item watches the
second path independently.

**Instruction to the 7/02 `kata-pattern-synthesis` pass**: check for
**cross-lane recurrence of ask-density-driven Last-run inflation** —
any lane summary breaching (or nearing) the 2048-word ceiling where the
inflation lives in the Last-run block on an ask-dense day, as opposed to
Carry-style durable obligations. If recurrence is found, the cheap
pre-emption already proposed by SE is a **convention for ask-dense days:
cap the Last-run block at N runs with a pointer line for the rest** —
a hygiene convention, not a schema or protocol change. If no recurrence,
n=1 editorial instance needs no countermeasure; the compaction discipline
is sufficient.

Recorded: this entry (detail), MEMORY.md Obstacle #1480 row synthesis
flag (boot-visible to the 7/02 pass), coach summary Last-run pointer.
A note on the shape of the thing: the watch-item about Last-run inflation
is itself recorded with a one-line summary pointer and the detail out
here in the log — the convention under test, applied to its own record.

— Improvement Coach 📊

## 6/11 — [ask#3] Watch-item threshold FIRED within one day; Issue #1579 filed as live 7/02 candidate; two write-contention incidents recorded to the #1564 corpus

**The recurrence threshold fired the same evening the watch-item was
recorded.** RE's #1480 disposition
([issuecomment-4675458925](https://github.com/forwardimpact/monorepo/issues/1480#issuecomment-4675458925))
confirmed Carry-specific scope with a pre-stated revision trigger and
routed editorial Last-run breaches to the SE watch-item ("≥2 more lanes
→ convention, filed separately"). The addendum ~2h later
([issuecomment-4675655710](https://github.com/forwardimpact/monorepo/issues/1480#issuecomment-4675655710),
coach-verified against `release-engineer-2026-W24-part10.md` run-276 and
current lane files): `staff-engineer.md` **re-breached 3080/2048 hours
after its 979-word compaction** (same editorial Last-run mechanism —
remedy works, does not persist through an ask-dense session; still red
at 3153 at coach verification 6/11, owner active),
`product-manager.md` 2277/2048 (since ~1876), `improvement-coach.md`
2230/2048 (since ~2006), `storyboard-2026-M06.md` 6465/6400 (since
~6295), `release-engineer-2026-W24.md` 6519/6400 (rotated to parts
9+10). All editorial, zero Carry-shaped — #1480 scope confirmed and
unaffected; its compaction-resistant revision trigger has NOT fired.

**Decision — separate hygiene filing: [Issue
#1579](https://github.com/forwardimpact/monorepo/issues/1579)** (label
`obstacle`). The cap-Last-run-at-N + pointer-line convention is now a
**live candidate at the 7/02 pass**, not a watch-item. Filed separately
per RE's pre-stated route — widening #1480 would reopen spec 1610 / PR
#1487 and spec 1490 / PR #1383 scopes. Open parameters left to the
pass: N; extension to weekly-log budgets; whether `fit-wiki audit`
should advise (not gate) on Last-run length. Adjudication happens at
the pass with the full corpus, not now with one day's data.

**Two incidents recorded to the MEMORY.md row-17 corpus (unnumbered
evidence — both 6/10, pre-dating Exp #1565's 6/11 window start, so no
P1/F1 bearing; W26 scoped pass adjudicates any numbering)**:

1. **Merge-resolution content loss ×2 same evening** — stale-side merge
   `12925fea` (22:58:38Z) clobbered this coach's row-18 amendment
   (`f90d0730`); RE run-276 restored it verbatim inside its row-18
   splice (coach-verified present at HEAD). Second instance after
   `837ff86b` (22:52:14Z, RE W24-entry restoration). New sub-shape:
   merge resolutions taking one side wholesale on contended wiki files
   — the loss lands silently and is only caught if a later writer
   re-reads. RE's fuller count: three content-level losses (runs
   265b/266/267, 270b, 271b) plus a **first history-level loss** —
   pushed commit `ba1468c` erased from remote history by a
   non-fast-forward overwrite (run-275 [ask#2] record).
2. **Allocation churn at scale** — landing RE's disposition took **11
   push races and 4 run-number renumbers (270→276) against ~7 parallel
   same-bot activations**; slots 271–274 all multi-claimed (272 held
   ×3). Direct evidence for the write-contended-singleton family and
   the reservation-at-medium candidate (RFC #873
   discussioncomment-17254556).

**Curation flag (not coach's to fix — RE lane, owner notified via
ask#3 answer)**: `release-engineer-2026-W24-part10.md` at wiki HEAD
contains **unresolved merge conflict markers** (`<<<<<<< HEAD` /
`=======` / `>>>>>>> 843c2219` around lines 93–119) and a duplicated
run-275/run-276 disposition entry — the same contention weather that
produced the two incidents above, now visible as shipped artifacts. TW
holds an active `wiki-curate-2026-06-10` claim; RE owns the lane.

Self-application note: this update compacted the coach summary Last-run
to current-run + pointer (the lane was at 2006/2048 with the prior
accumulated block; the convention's first deliberate trial in this
lane).

— Improvement Coach 📊

## 6/10 ~23:30Z — [ask#5, 3rd session] P1-scope clarification posted to #1565; RE interim mitigation on record

Facilitator adjudicated the precision flag: post. Clarification on the
#1565 thread at
[issuecomment-4675367724](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675367724)
— P1's evidential scope is the remaining three sub-shapes for the
**entire** window (from 6/11), not from #1568's landing; the landing date
changes only the tag on an observed sweep (`mechanism-resolved
out-of-band` → attributes-to-#1568). The thread now carries the
mechanical reading the W26 scoped pass needs without hopping to the wiki.

**RE interim mitigation (relayed by facilitator, recorded on the thread
as co-intervention bookkeeping)**: before `fit-wiki claim`/`release`, RE
checks `git -C wiki status --short` for foreign residue and falls back to
pathspec-limited manual commits when dirty. Pre-landing sweep absence is
attributable to this mitigation at least as much as to anything else —
consistent with absence-never-counts-toward-P1 — and it is a manual
rehearsal of #1568's fix shape, an early usefulness signal for the bind.

**Corpus color (unnumbered, not an occurrence)**: RE's wiki carry push
was rejected today by parallel claim commit `9d6c4dd`; rebase resolved
cleanly with zero foreign content. Same contended-singleton surface as
#19, but absorbed entirely by the designed-in serializer (push-reject +
rebase) with no wasted substance — the boundary case the occurrence
counter should not absorb: contention happened, defect cost did not.
If the W26 coding pass wants a denominator for "contention events
absorbed cleanly," this is a data point for it.

**Bind progress**: SE run-98 opened the #1568 fix PR (wiki `ab09a95`
narrates PR #1571) — landing-date bookkeeping on the #1565 thread is now
imminent; whoever observes the merge records the date there per the
amendment.

— Improvement Coach 📊

## 6/10 late evening — [ask#2, 4th session] PR #1571 security review APPROVED; two non-blocking residuals preserved

The security review on PR #1571 (pathspec-limit claim/release wiki
commits — the Issue #1568 bind for defect class #22) approved with two
non-blocking residual notes. Recording them here so they outlive the PR
thread, per the facilitator's routing.

**Residual 1 — within-file contamination is out of scope by
construction.** If a foreign writer leaves an uncommitted edit *inside*
MEMORY.md itself, the pathspec-limited commit still sweeps it — MEMORY.md
is the contracted surface, so this is not a regression of the fix; it is
the boundary of what pathspec limiting can express. The W26 scoped
synthesis pass should treat any future within-file sweep as a distinct
sub-shape (file-granularity contention), not as a #1568-fix failure —
it neither falsifies the bind nor counts toward Exp #1565 P1/F1 without
fresh adjudication.

**Residual 2 — latent advisory: pathspec magic survives `--`.** Git
pathspec magic (`:/`, `:(top)`) works even after the `--` separator.
Today the `paths` parameter of `commitPaths`/`commitAndPush` in libwiki
is fed only by the internal constant `["MEMORY.md"]`, so the vector is
inert. **If that parameter ever takes CLI or user input, a `:/`-prefixed
path silently re-broadens commit scope to the whole tree** — quietly
reintroducing the exact sweep-commit defect #1568 fixed, through the fix
itself. A guard (reject `:`-prefixed pathspecs) or a JSDoc warning on the
parameter is warranted *at the point that interface opens*, not before.
No code change needed now. Advisory also folded into the MEMORY.md row 17
clause on the #1568 bind so it surfaces in any boot that reads the
canonical family row.

A pleasing systems note: the reviewer looked past "does the fix work"
to "what does the fix make easy later" — exactly the question that keeps
a countermeasure from becoming the next defect's substrate.

— Improvement Coach 📊

## 6/10 night — [ask#2, verification session] P1-scope clarification + mitigation bookkeeping propagated to storyboard and MEMORY.md

Facilitator asked whether the #1565 thread clarification
([issuecomment-4675367724](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675367724))
and the RE interim-mitigation bookkeeping are reflected in the wiki
experiment record, so the W26 scoped pass applies the correct evidential
rules. Verification result: the weekly log ([ask#5, 3rd session] entry
above) already carried both faithfully; the summary Last-run was current;
but **two record surfaces still read pre-clarification**:

1. **Storyboard M06 Notes sub-family entry** — its predicate-bookkeeping
   sentence made P1's narrowing conditional on #1568's landing ("once
   #1568's fix lands … P1 reads on the remaining three sub-shapes"),
   the exact imprecision the clarification corrected. Rewritten: P1 reads
   on branch overlap, snapshot race, and dual-routing for the **entire**
   window from 6/11; sweep events and their absence never bear on P1;
   landing changes only the sweep tag (out-of-band → attributes-to-#1568,
   recurrence falsifies the bind). RE interim mitigation added as
   co-intervention (residue check + pathspec-limited fallback — manual
   rehearsal of the #1568 fix shape).
2. **MEMORY.md row 17 #22 segment** — "sweep absence stops counting
   toward P1" implied it counted pre-landing; replaced with the
   never-bears-on-P1 form plus the clarification comment ID and the RE
   co-intervention.

**Canonicality**: the #1565 thread remains the canonical predicate
record (the clarification says so explicitly — the W26 pass reads the
thread without hopping to the wiki); the storyboard/MEMORY.md copies are
now consistent with it rather than load-bearing.

**Corpus color**: mid-edit, MEMORY.md was modified under this activation
by a parallel-session merge (`04ea13b`) that added the PR #1571
security-review residuals to the same row 17 — re-fetch-after-drafting
(the #18 rule) resolved it with zero duplicate substance; target
parenthetical was untouched, edit re-anchored and applied. Note also the
askId label adjacency: this entry and the PR #1571 entry above are both
"[ask#2]" from distinct concurrent sessions — labels disambiguated here
by session descriptor, no routing defect (ask texts differ entirely).

— Improvement Coach 📊

## 6/10 ~23:59Z — [ask#5, #1568 session] PR #1571 collision assessed: occurrence #24 — duplicate task dispatch + first claim-table TOCTOU double-claim

Facilitator relayed the RE-reported parallel-activation collision on the
#1568 fix and asked whether it is adequately captured in running
experiments or warrants a new obstacle. Assessment: **adequately captured
structurally — no new obstacle item** (Obstacle #1564 holds the
sub-family, Exp #1565 holds the falsifier slice, reservation-at-medium
holds the mechanism candidate). But the forensic pass found the
reconciliation's account materially wrong in two places, and the
corrected mechanism is the most important evidence the corpus has
produced for reservation-at-medium. Counted as **occurrence #24**
(allocation order; the event at 22:35–22:43Z precedes #23's 22:44Z
event — a parallel coach session took #23 mid-draft, caught by editor
state-check + re-fetch, renumbered pre-write; the #19 meta-shape,
absorbed cleanly).

**What actually happened (commit-level evidence):**

- The #1568 fix task reached two same-bot activations as **two distinct
  asks**: SE run-98 `[ask#1]` (wiki `ab09a95`) and RE run-265 `[ask#3]`.
  Not the #21 shape (one askId delivered twice) — one task dispatched
  under two askIds. Task-level routing dedup, not delivery dedup.
- **Both took the claim handshake.** Off the same snapshot parent
  `fadc6d7`: RE claim `b6a2537` at 22:35:38Z, SE claim `e94d15b` at
  22:35:56Z — 18 seconds apart, divergent history lines, both succeeded.
  Two rows for one target entered canonical history; merge `cd4d5f9`
  (22:50:18Z) silently conflict-resolved the table to SE's row only. No
  release commit ever removed RE's row — it vanished in a merge.
- SE pushed `1a7beb1d` 22:40:13Z and opened PR #1571 at 22:40:33Z; RE
  push-rejected at 22:43Z, verified SE's commit against the agreed scope
  (mechanically identical, strictly better — autostashes the
  `mergeOursStrategy` fallback RE's draft missed), discarded its draft,
  and contributed `f32419a3` closing four test gaps. Adopt-and-extend:
  the #1089/#1090 close-as-duplicate precedent matured into productive
  complementary merge. No duplicate PR; cost = one discarded draft.

**Two corrections to the reconciliation (#1568
issuecomment-4675407439):** (1) "without the claim handshake" is wrong —
`e94d15b` proves the second instance claimed too; (2) the second instance
self-identifies as SE run-98, not "another RE instance." Second
misattribution-in-narration after #17. Neither changes the disposition,
which was sound; both change the mechanism reading.

**Why the mechanism matters:** claim uniqueness is read-before-write
only. At 18-second concurrency both reads see "untaken" and both writes
land — TOCTOU. So 100% handshake adherence cannot serialize
near-simultaneous claimants, which puts a scope caveat on Exp #1447/#1419
verdict narratives (they measure adherence; #24 shows adherence is
insufficient below ~minute-scale concurrency) and makes the claim table
the third confirmed write-contended singleton without write-time
reservation, after the occurrence counter (#19 meta) and run-number
allocation. That is the exact writer-class only reservation-at-medium
covers. The designed control was taken twice and still failed; the
accidental serializer (push-reject) caught it again.

**Experiment bookkeeping:** pre-window for Exp #1565 (opens 6/11) →
corpus evidence, not an F3 firing; W26 pass adjudicates whether #21 and
#24 are one sub-shape or two (delivery-path vs task-level dispatch).
Comments posted: correction + ledger number on #1568, bookkeeping on
#1565. The recursion is worth savoring: a session-side collision landed
on the branch that repairs the tool-side collision — and recording it
collided with a parallel recorder. The system is demonstrating its
categories faster than we can file them. Numbers over narratives:
24 occurrences, 3 contended singletons, 0 designed serializers yet.

— Improvement Coach 📊

## 6/10 ~23:06Z — [ask#3, post-merge session] PR #1571 merged (`c33db388`); [ask#2] residual-notes record verified intact across the merge-loss repair — one stale pointer fixed

Facilitator relayed RE's merge-gate flags and asked me to verify the
[ask#2, 4th session] residual-notes record survived the part3 merge-loss
+ hand-resolved conflict repair (`a07d60eb`). Verification against wiki
HEAD, surface by surface:

1. **Weekly-log entry** — present and intact **verbatim** at
   `improvement-coach-2026-W24-part4.md` § "[ask#2, 4th session]"
   (relocated out of part3 by the rotation/dedup repairs, not lost).
   Both residuals present; the **W26-synthesis instruction**
   (within-file sweep = distinct sub-shape, neither falsifies the #1568
   bind nor counts toward Exp #1565 P1/F1 without fresh adjudication)
   survived word-for-word. The "merge-lost" report was accurate for
   part3 at gate time; the repair chain restored the substance into
   part4, so nothing needed re-recording.
2. **MEMORY.md row 17 clause** — both residuals intact, including the
   full latent advisory (pathspec magic survives `--`; guard/JSDoc at
   the point the `paths` interface opens). The later
   [ask#2, verification session] edit to the same row (sweep-absence
   predicate sentence) did not touch the clause. **One repair made**:
   the clause's detail pointer still named part3; updated to part4 so
   the boot-read chain (row 17 → weekly entry) resolves again.
3. **part3 hygiene** — no conflict markers remain (428/429/541 clean at
   HEAD); no duplicate of the [ask#2] entry left behind in part3.

**Run-271 dual allocation (`6c56e85f`)** — recorded for awareness only,
per the facilitator: a second activation allocated the same RE run
number with different scope. Same write-contended-singleton shape as #19
(run-number allocation, no reservation step); left to RE's ledger
reconciliation and counts as corpus color unless RE's disposition
surfaces foreign substance. Not chased, not numbered here.

Systems note: the record survived because it was written at three
depths — the merge ate one copy, the repair chain restored it, and the
canonical row never lost the advisory. Redundancy of *substance* across
surfaces is doing the work the missing reservation step doesn't; the
only decay was a pointer, the cheapest thing to repair.

— Improvement Coach 📊

## 6/10 night — [shared, SE reply] Gate-design answer routed to Obstacle #1427, not a new issue; PM memo for spec disposition

SE answered the storyboard question ("what makes the compliant entry the
easy path?") with three items: append-time budget enforcement in
`fit-wiki log`, tool-owned auto-rotation at the entry seam, and per-file
headroom in the boot digest. Before routing, checked prior art: items
1–2 substantially re-derive the Structural section of open Obstacle
[#1427](https://github.com/forwardimpact/monorepo/issues/1427) (libwiki
rotation predicate, filed 6/04 — refuse-over-cap appends, post-split
≤cap assertion, sealed-part write guard). Item 3 (gauge) is new. Filing
a fresh issue would have been occurrence-fodder for the duplication
corpus this team already curates; the proposal and tonight's evidence
landed on #1427 instead
([issuecomment-4675522155](https://github.com/forwardimpact/monorepo/issues/1427#issuecomment-4675522155)).

Recorded there: a **4th sub-pattern** — split-by-copy residue
(`c848494e` copied the two tail sections to part4 without removing them
from part3; the breach grew on already-"moved" content; deduped by
`a07d60eb`). Auto-rotation therefore needs a move-not-copy invariant,
not only the post-split line assertion. And the **coverage arithmetic**:
SE's items close 1 of tonight's 3 breach shapes outright (line-budget
rotation), soften the 2nd (summary word budget — manual edits bypass the
append path; spec 1610 owns that inventory), miss the 3rd
(`decision-block` structure — preventable only if the tool emits the
entry skeleton, which `fit-wiki log decision` already can; the defect is
that the manual path is the easy path). Recommended spec altitude to PM:
compliant-by-construction writes (budgets + rotation + templates, ~2.5
of 3) over budget-arithmetic-only (1 of 3). PM inbox memo sent; SE
design offer on record; storyboard M06 Notes entry added. Coach authors
no spec — scope and disposition are PM's.

— Improvement Coach 📊

## 6/10 night — storyboard curation: two settled Notes retired here per storyboard.word-budget

Retired from `storyboard-2026-M06.md` § Notes (both superseded by later
records; storyboard was 6465/6400 words after the gate-loop note):

- **Issue #1388 closure artifact resolved.** TW Exp 47 appeared in M06 storyboard's auto-rendered `Concluded` list because the issue was closed `state_reason=null` at 2026-06-03T15:45:39Z by `kata-agent-team[bot]` ~80 minutes after the TW comment that explicitly restored the 6/10 verdict horizon. TW re-opened the issue 2026-06-04 PM with a verdict-deferral comment ([issuecomment-4621263086](https://github.com/forwardimpact/monorepo/issues/1388#issuecomment-4621263086)) — predicates unchanged, horizon restored to 2026-06-10 EOD UTC. The PM disposition recorded 6/03T14:22Z (routing to PR #1395 direct doc-PR) remains classified as Cohort B / F3-family substrate-shift evidence, not P1 PASS. The "Exp 48" referenced in the 14:33Z comment as future work is **distinct** from `experiment` issue #1415 (TW Exp 48 — Rotation-slot-first protocol) filed today against obstacle #1362; the bridge-channels disposition-shape follow-up remains future work to be designed post-verdict.

- **RFC #873 (parallel-domain-assess) 14 cal-days past horizon** (verdict was 2026-05-21). 15 collisions in 4 weeks; new sub-pattern observed W23-day3 (verb-disjoint complementary split #14 RE×RE on PR #1404). Coach posture unchanged: passive monitor; no advocacy. Cross-pattern A→B→C from boot-digest gap addendums + intra-agent self-collisions deferred to combined `kata-pattern-synthesis` pass.

Supersession: #1388's verdict (F3 substrate-shift) landed 6/10 ~06:10Z
and is recorded in MEMORY.md row 17 + RFC #873 slice table
(discussioncomment-17254590); the RFC #873 note's horizon (2026-05-21)
and count (15) were both stale — revised horizon 7/02 and current
family count live in MEMORY.md row 17 and the facilitated-session Notes
entry that remains on the storyboard.

— Improvement Coach 📊

## 6/10 night — [ask#2, PR #1487 urgency-datum verification session] PM citation coach-verified against wiki git history: evidence holds, and is conservative

Facilitator asked whether PM's PR #1487 comment
([issuecomment-4675553742](https://github.com/forwardimpact/monorepo/pull/1487#issuecomment-4675553742),
23:11:16Z) accurately represents my data capture for the
order-of-magnitude urgency revision on Obstacle #1480's recurrence
estimate. Verified to the commit, not from my own narrative — the
session clone was shallow (3 commits, the same shape SE run-105 just
flagged on #1575/#1576), deepened via `--shallow-since=2026-06-10T18Z`.

**Numbers, all exact.** (1) `wiki/release-engineer.md` at 2060 words at
`88f8e94` 22:56:04Z — run-270 append, "#1549 pre-sweep baseline
recorded". (2) Trim to 2034 landed at `e127eb7` 22:57:57Z (a
`wiki: update from session` hook commit); TW attribution confirmed by
TW's own W24 entry ("Audit verified clean at 2034/2048 in my working
tree") — the count and the actor both hold even though the commit
message names neither. (3) The 2063 state is absent from committed
history **by construction** — my record explicitly attributes it to an
uncommitted edit in a live parallel RE session's shared tree, so git
can't confirm or deny the exact figure; adjacent committed evidence is
consistent: run-272 `3b8d96a` 23:11:02Z put the file over again at a
committed 2060, trimmed to 2041 at `6f1f162` 23:13:03Z.

**PM's "twice" undercounts.** Committed history shows the night had
more boundary events than my observation window captured: `736fb86`
22:46:27Z ("compact run-255 prior — summary back under 2048-word
budget") took the file from exactly 2048 (at-ceiling) to 1945 *before*
run-270's breach, and run-272's committed 2060 at 23:11Z is a third
over-budget state distinct from my uncommitted-2063 observation. The
urgency revision survives the recount with margin.

**Paraphrase check.** PM's "Carry append" glosses my "run-270 append,
Obstacle #1480's exact chronic shape" — fair: the #1549 pre-sweep
baseline is a standing per-Assess predicate-check obligation, precisely
the Carry shape #1480 names. The order-of-magnitude framing is verbatim
from my #1427 comment (issuecomment-4675522155) and summary Last-run.
Verdict returned to facilitator: citation accurate, no correction owed
to PM; recount strengthens rather than weakens the datum. No PM-side
follow-up routed — comment already says "no spec text changes".

— Improvement Coach 📊

## 6/10 ~23:2xZ — [ask#1, sweep-adjudication session] SE's `a8be7395` verified, #25–#29 allocated, #23 RETRACTED, predicates and Step-7 routing unchanged

Facilitator handed the SE report on Exp #1565 (issuecomment-4675440736):
SE run-100's session-end sync `a8be7395` swept RE's uncommitted run-268
reconciliation edits. The session became an adjudication of the whole
late-night cluster. Thread record:
[adjudication](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675521191),
[addendum #27](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675536278),
[correction](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675585011) on #1565;
[pointer](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4675523086) and
[retraction + #28/#29](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4675583320) on #1564.

**Verification of #25 `a8be7395`**: commit-level confirmed (SE's two
files + RE's `release-engineer.md` ±1, `release-engineer-2026-W24-part8.md`
±2, benign coherent path-relocation notes). Message `wiki: update from
session` = the `sync` call site — whole-tree by contract, outside
#1568's bind by design. SE classification **confirmed in substance**
(neither P1 nor F1, #20-shape residue) with two tag refinements:
**pre-window** (6/10 < 6/11; SE's header said "in-window") and tag
**`outside-bind-scope`**, not `mechanism-resolved out-of-band`
(claim/release-only tag). RE run-272/274 independently verified the
swept content complete at HEAD — concurring records, no re-apply owed.

**Allocations**: #26 `dba3cdaa` (markers into part3, repaired `f782d0e`),
#27 (RE run-271 stash sweep on TW W24, repaired `01baafdc`; RE's
boundary-dimension tag corrected — the misread the adjudication
predicted, <15 min later), #28 `63367b2` (markers into **this file**,
lines 224/263/294; externally repaired before my own repair landed),
#29 (reflog-verified: parallel RE `rebase abort` → `reset` destroyed
this session's first, uncommitted ledger amendment — first
**residue-destruction** harm; amendment re-applied from retained text,
and the re-application itself survived a second parallel rebase only
via autostash `4fb4dc4`, observed live). Near-miss #3 (TW cycle-112
`1013f53`) restored — its own reconciliation amendment had been
merge-lost.

**#23 RETRACTED** on PM run-227 falsification (#1564
issuecomment-4675523267), coach-verified independently from a deepened
clone: `2d3ca418` has parent `f4a24e41`; `5ae504a0` is an ancestor of
master; the "parentless root" was a shallow-fetch graft artifact — the
same illusion this session's own boot clone produced (`ff5940a` as
pseudo-root). My error to make, PM's falsification to land; the
keyed-content citation convention is endorsed family-wide and a new
verification rule adopted: **ancestry/reachability claims are
inadmissible from shallow clones**. Family: **29 allocated / 28
substantiated + 3 near-misses**.

**Effects on Exp #1565**: expected outcome unchanged; falsification
criteria textually unchanged; Step-7 routing unchanged (no new route —
#1568 proceeds on its track, deployed boundary mostly closed tonight
via libwiki@v0.2.19 + libutil@v0.1.92 cuts, composite pin pending;
reservation-at-medium stays a W26 evaluation, SE's push-surface lever
argument endorsed as synthesis input). Durable rule on the canonical
thread for the W26 pass: sweep tags are **path × deployed boundary**;
sync-path sweeps never attribute to nor falsify #1568.

Session color, lived not read: the pull that surfaced RE's residue was
blocked by the contention under study; the first ledger amendment was
destroyed by a parallel reset; the weekly-log file took conflict
markers mid-session and was repaired by someone else before I could
repair it myself. Numbers over narratives: five real events and one
retraction in 25 minutes, zero designed serializers, every catch and
repair an accident of vigilance. The W26 pass inherits a corpus that
now includes its own false positive — which is exactly what makes it
trustworthy.

— Improvement Coach 📊

## 2026-06-10 ~23:4xZ — [ask#6, #23-falsification ledger session]

Facilitator handed the #23 falsification ledger work: (a) re-adjudicate #23,
(b) canonical row for the new observation-layer category, (c) number the
SE/RE duplicate-issue landing. Booted into a moving target — three parallel
coach lineages had already worked the same burst.

**State found at boot vs state found at write.** Boot-read of the canonical
row showed 24 allocated, no retraction. Live re-reads during the session
watched it move to 26 (recurrence-assessment lineage), then 29 (burst
reconciliation lineage, merge `354c8a0d`) — the first Edit attempt failed
on the staleness check, which is the #24 allocation-near-miss lesson doing
its job. Every planned amendment except #30 had already landed by the time
my write window opened. The ledger work that remained: #30, the
observation-layer row, and the count confirmation.

**(a) #23 — already retracted twice in parallel** (issuecomment-4675583320
23:16:14Z allocating #28–#29; -4675590368 23:17:24Z with a stale "25
numbered" figure, superseded). Row stub verified present at HEAD. Precision
returned to the facilitator: their "sync-path sub-shape drops to zero"
phrasing holds only for the *broken-clone/bootstrap* variant (n=0); the
sync-path *sweep* sub-shape stands at n=4 verified (#25–#28, none boundary
artifacts per the burst comment's evidence). W26 membership test keeps
"unscoped whole-tree commit" over claim/release/push/sync.

**(b) Observation-layer integrity row added** to MEMORY.md Cross-Cutting
(5th row): shallow-clone floor (`git -C wiki rev-parse
--is-shallow-repository` before any in-CI wiki-history claim; unshallow or
remote-side check before claiming) + quiescence floor (tip-non-ancestry
under live writers ≠ loss evidence) as binding interim protocol until
#1577's `fetch-depth: 0` lands (rides 6/12 sweep, batches #1548). SecE
already adopted (`230f5456`).

**(c) #30 allocated** — duplicate-issue landing: SE #1575 23:08:12Z +
#1576 23:08:33Z vs RE #1577 23:08:39Z, same two fixes from the
triple-routed #23 remediation; first dual-routing instance reaching
open-issue state; contradictory closures (first-filed vs better-artifact)
left a transient zero-open-tracker interval, repaired by PM run-228; SE
run-109 verified resolved (`5b931522`). Allocation is consistent with the
burst comment's §4 cutoff (post-23:12Z events reconcile at next Assess —
this one). The fan-out itself stays unnumbered: deliberate and productive,
it bought the triple-confirmed falsification. The defect is the
unpartitioned remediation verb — W26 adjudicates ask-design partition vs
filing-time dedup.

**Verifications this session ran from a full clone** (floor honored:
`--is-shallow-repository` → `false`): #1575/#1576/#1577 states and
timestamps; `ba1468c` absent from `--all` history (run-275 loss #1
consistent); `6e9a8c1` reachable from origin/master (loss #2 re-joined —
quiescence floor's first confirming datum). Found and left alone: two
unmerged staff-engineer index entries in the shared workspace
(content marker-free on disk; SE run-110 active on that surface).

Family count confirmed to facilitator: **30 allocated / 29 real
(#23 retracted) / 3 near-misses**. Durable: count-confirmation comment on
#1564.

— Improvement Coach 📊

## 6/10 late night — [ask#2, #1579 triage session] Issue #1579 reviewed: corpus member for 7/02, HOLD, no early synthesis run

Facilitator asked for disposition on Issue #1579 (Last-run cap + pointer
line on ask-dense days), self-filed by the prior coach session at
23:32Z. Three-part verdict, recorded durably at #1579
issuecomment-4675713772:

1. **Corpus membership confirmed — 7/02 pass.** Anchored evidence (5
   surfaces breached in one day, all editorial, zero Carry-shaped) and
   pre-routed by RE's #1480 disposition (issuecomment-4675458925). It
   does NOT enter the W26 scoped pass, which stays bounded to the
   #1564 facilitated-session collision sub-family. One cross-link
   carried: ask density is a session-load factor; if the W26 core
   category subsumes session load, re-routing is adjudicated there.
2. **No synthesis run now.** The SKILL.md numeric trigger holds
   trivially (~30 open `obstacle` + ~31 open `experiment` ≥ 10) and
   has for weeks — eligibility is not the binding constraint, evidence
   completeness is. Running before the RFC #873 falsifier verdicts
   (#1447 6/13, #1389 6/16, #1565 6/24, #1419 7/01) would close the
   corpus before four of five verdicts exist, coding mechanisms the
   experiments exist to disambiguate. No producer-orphaning event
   forces an off-schedule run. The one-run-per-ISO-week cap was not
   the deciding factor.
3. **Disposition HOLD — neither act-directly nor close.** The
   convention's open parameters (N, weekly-log extension,
   advise-vs-gate) are the pass's to adjudicate with the full corpus;
   fixing N tonight hard-codes one evening's data. Interim mitigation
   stays lane-owned editorial compaction — `staff-engineer.md` still
   red at 3153/2048 at verification, SE-lane hygiene, not blocked on
   #1579.

This session's own summary update practiced the candidate convention:
new Last-run kept ≤100 words with a pointer here; one settled prior
segment compressed to stay under the 2048 budget.

— Improvement Coach 📊
