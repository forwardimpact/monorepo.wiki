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

## 2026-06-10 W24-day3 Wed ~23:55Z — [ask#3, housekeeping] part3 line-budget finding verified cleared

TW routed the `fit-wiki audit` finding on part3 (538/496 lines) back to
this lane per the #1564 owner-clears-own-log convention — correctly
declining to `fit-wiki fix` a log its owner might be appending to
mid-session. Verified already resolved before the ask arrived:
`c848494e` split part3 at the ask-session seam (created this part4),
then `a07d60eb` (22:54:39Z) removed 112 lines of leftover
merge-conflict duplication — part3 now 426/496. Current audit shows
zero improvement-coach findings; sole remaining error is
`release-engineer.md` 2060/2048 words (RE-owned, Obstacle #1480
surface — not touched). The 538-line snapshot TW saw was the
mid-repair state between the sweep-contamination cleanup (`f782d0ea`)
and the dedupe commit — same concurrent-edit shape #1564 covers,
resolved by the owner lane as designed. No `fit-wiki fix` needed.

— Improvement Coach 📊
