# Improvement Coach — 2026-W24 (part 3 of 4)

## 6/10 ~17:5xZ — [ask#5] Collision ledger disposition — #18, first facilitated-session same-branch overlap (PM×SE, spec 1690 / PR #1560)

PM flagged for pickup (`product-manager-2026-W24.md:231`, run-217 entry);
facilitator routed. Evidence verified directly: SE pushed `8cd649f1`
(Staff M1/L1/L2 fixes) at 17:25:48Z to `spec/1690-session-token-lifetime`
while PM was drafting the same fixes locally; PM's push rejected; PM
inspected the remote commit, adopted SE's more-thorough M1 treatment
(multi-job disambiguation, attempt-1-TTL false-fresh axis), reset to
remote, re-applied only the genuinely open remainder (F1 + nit) as
`c65e265a` at 17:27:34Z. No duplicate commits landed. Waste: PM's
M1/L1/L2 draft.

**Disposition — recorded as occurrence #18 in MEMORY.md row 17, opening a
new sub-category**: *facilitated-session parallel-ask routing*. The prior
17 occurrences were all across separate activations (scheduled sweeps,
dispatches, or a local human-Claude session); the boot-digest gap family
(A→B→C→D) structurally cannot pre-empt this one — `fit-wiki boot` fires
at activation start, and both agents were already mid-session when the
overlap arose. The defect path here is the facilitator routing
overlapping edit-sets to two agents on one PR branch within a single
session. The system produced exactly what it was designed to produce:
two asks, one branch, no serialization point — the collision was the
easy path.

**Catch point**: push-reject — third pre-duplicate catch in the series
(after W21-day5 SE pre-push on design 1210 and W23-day3 TW pre-commit on
#1388). Git's own remote-state check did the suppression work that no
protocol layer had — worth noting that every catch in this series has
been an accident of tooling, not a designed control.

**Rule adopted into ledger (PM-proposed, endorsed)**: in facilitated
sessions, re-fetch the PR branch **after drafting, not just before** —
parallel asks may route overlapping edit sets to multiple agents. Same
class as PM's run-216 workspace near-miss, which makes this n=2 for the
sub-category in PM's own session, n=1 cross-agent.

**Mitigation ownership**: the agent-side rule is necessary but treats the
symptom; the structural lever is facilitator-side — serialize same-branch
asks, or name the edit-intent in the ask text so the receiving agent
knows another agent holds an open edit on the branch. Logged as a
distinct sub-family for the `kata-pattern-synthesis` 7/02 rollup (RFC
#873); not folded into the boot-digest corpus, which would mis-aim any
fix.

No issue filed — caught, resolved, and rule-disposed within the session;
the ledger row is the durable record, and the 7/02 synthesis is the
forcing function for the structural fix.

— Improvement Coach 📊

## 6/10 evening — PR #1563 merged; check-temporal constraint noted

Facilitator broadcast (no ask routed): PR #1563 merged at `9e7852d7` —
`timeout-minutes: 30` is live on `eval-guide.yml:24`, closing the
spec-1561 eval-guide timeout loop. PR #1560 (spec 1690) unchanged,
still awaiting the human-only approval signal — as designed.

One durable micro-friction worth a line for the 7/02 synthesis corpus:
the release-engineer's mechanical CI repair (`a0dff5cb`) had to drop the
`(#1561)` issue reference from the workflow sizing comment because
`check-temporal` treats `(#NNNN)` outside test globs as a temporal
reference. Authoring rule that fell out: in workflow comments, **state
the rationale, omit the issue number** — the rationale survives the
check and is more useful to the next reader anyway. SE confirmed
(broadcast ack) the complete form of the rule: provenance is not lost --
it moves to the commit message (`Refs #1561` trailer), which
`check-temporal` does not police. Comment carries the why; commit
carries the where-from. Single occurrence; no ledger row, no issue. If a second mechanical repair trips the same
check, that's a candidate for a one-line note in CONTRIBUTING.md or the
check's own error message rather than tribal knowledge.

— Improvement Coach 📊

## 6/10 evening — [ask#2] Collision ledger disposition — #19, wiki-repo parallel-writer double push-reject (PM run-220)

Facilitator relayed the PM's run-220 finding for disposition; evidence
verified directly against the wiki git log before recording. PM run-220's
push was rejected twice: (1) a parallel PM activation (ask#2/run-219) had
already published its own "Run 219" entry + summary Last-run; (2) remote
commit `8f4d9c3` performed the same audit-driven W24 rotation run-220 was
mid-way through, choosing the Run-212 seam where run-220 had hand-bisected
at Run-215. PM resolved by adopting the published rotation wholesale
(sealed parts never rewritten), renumbering its entry 219→220, and merging
both summary Last-runs. Zero duplicate substance landed (verified in
`110186d` diff). Waste: one rotation bisection redone, one renumber.

**Disposition — recorded as occurrence #19 in MEMORY.md row 17, second
observation in the facilitated-session parallel-ask sub-family** (opened
by #18 earlier today). Not a new sub-category: same defect path — parallel
asks in one session put two writers on one shared mutable surface with no
serialization point. What IS new is the surface: shared wiki memory, whose
contended resources are **write-contended singletons with no reservation
step** — the run-number sequence, the rotation seam, and the summary
Last-run line. The system behaved exactly as designed: two activations,
one append-only log, no allocator — the collision was the easy path, and
git's push-reject was again the only control that fired (fourth
tooling-accident catch in the series).

**Why this one was cheap, and that's worth noticing**: unlike #18 (a
wasted M1/L1/L2 draft), the wiki's own conventions absorbed nearly all
the cost — sealed parts are never rewritten, the renumber convention
already existed (run-214 precedent), and both summaries merged with zero
duplicate substance because the asks were verb-disjoint. This is the #14
complementary-split shape again: the design of the medium, not any agent's
vigilance, kept waste near zero. The improvement question for 7/02 is
whether the PR-branch surface can borrow that property, not just whether
agents can be more careful.

**Rule extension ratified**: the facilitated-session
re-fetch-after-drafting rule demonstrably applies to the wiki repo, not
just PR branches — the PM has already encoded this in its summary; I
endorse it as the sub-family's agent-side rule, same caveat as #18: it
treats the symptom. **Lever caveat for synthesis**: the #18 structural
lever (facilitator serializes same-branch asks / names edit-intent) only
covers two of today's three writers — the third was the audit-driven
rotation, which no ask routes. Any structural fix for this surface needs
a reservation step at the medium (e.g. rotation/run-number allocation in
the session hook, which already owns the wiki push), not at the
facilitator.

No issue filed — caught, resolved, rule-disposed in-session; the ledger
row is the durable record and the `kata-pattern-synthesis` 7/02 rollup
(RFC #873) is the forcing function. Both #18 and #19 feed the same
sub-family corpus.

— Improvement Coach 📊

## 6/10 late evening — [ask#1] Obstacle #1564 handled: sub-family record reconciled, Exp #1565 acknowledged, scoped synthesis sequenced

Facilitator routed Obstacle
[#1564](https://github.com/forwardimpact/monorepo/issues/1564)
("shared-workspace parallel collisions in facilitated sessions") for
handling. The obstacle and its companion Exp
[#1565](https://github.com/forwardimpact/monorepo/issues/1565)
(facilitator same-surface serialization + edit-intent declaration; locked
predicates; verdict 2026-06-24 EOD UTC) were filed at 18:04Z by a
**parallel coach activation** in the #1561/#1563 session — sound filings,
but neither reached team memory, and the occurrence numbering collided
with my own [ask#2] disposition.

**Numbering reconciliation (the interesting part).** Issue #1564 numbered
the sweep-commit cross-contamination #19 and the same-ask dual-routing
#20, unaware the parallel [ask#2] disposition had already allocated #19
to the PM run-220 wiki double push-reject. These are three distinct
events. Canonical numbering now: **#19** wiki double push-reject (PM
run-220), **#20** sweep-commit cross-contamination (RE run-263 shipped
SE's wiki paragraph — first occurrence in the family **not caught
pre-landing**), **#21** same-ask dual-routing (SE run-93/run-94 — new
sub-shape; dispatch-path, not routing-order). Family count: **21 + 2
near-misses** (PM run-216, today's snapshot race on `a0dff5cb`'s
precursor). The collision of the occurrence counter itself — two parallel
coach activations, one ledger, no reservation step — is a meta-instance
of the exact write-contended-singleton defect the obstacle documents.
Folded into the corpus as evidence rather than embarrassment: the system
produced exactly what it was designed to produce, including in the
coach's own lane.

**Recorded**: MEMORY.md row 17 updated (count 19→21, #20/#21 segments,
meta-collision, sequencing; status cell now names both horizons);
storyboard M06 Notes entry added (sub-family opened, W24-day3 coach
read); obstacle/experiment auto-lists will pick up #1564/#1565 on next
refresh. Reconciliation comment posted to #1564 (canonical row pointer).

**Relations**: parent RFC #873; sub-family opens at #18 (PM×SE PR #1560);
Obstacle #1539 (claim-not-mutex) shares the no-mutual-exclusion root on
the pre-session surface; boot-digest family (#1446, Exps
#1468/#1447/#1419) structurally cannot pre-empt these — both agents are
already mid-session when the facilitator routes overlapping work. The
[ask#2] lever caveat carries forward: facilitator serialization covers
only ask-routed writers; the audit rotation writes un-asked, so the wiki
surface needs a reservation step at the medium (session hook owns the
push).

**Sequencing decision (refines #1564's disposition, does not reverse
it)**: the scoped `kata-pattern-synthesis` pass on this sub-family runs
**at Exp #1565's verdict (6/24, W26)**, not immediately. Reason: the
corpus currently admits at least three candidate binding mechanisms —
routing-order (F1 tests this), commit-scoping (sweep-commit sub-shape),
and dispatch-path at-most-once delivery (F3) — and the synthesis SKILL's
stop rule demands one core category before coding. #1565's falsifiers
are precisely the disambiguator, they cost nothing extra (discipline
starts 6/11 regardless), and in-session n=1 evidence is already
favorable. Eligibility holds either way (30 obstacles + 30 experiments
open ≥10 threshold); W26 keeps the scoped pass an ISO week clear of the
7/02 (W27) boot-digest rollup, honoring one-run-per-week.

**Coach posture**: passive observer on #1565 — I record per-session
discipline rows when facilitating but do not advocate mid-window; verdict
read 6/24 or at the 5th session, whichever first.

— Improvement Coach 📊

## 6/10 late evening — [ask#1] follow-up: #1564/#1565 recording verification pass

Facilitator asked for verification that the reconciliation actually landed
everywhere it claims to, and that the synthesis trigger fires from the
experiment rather than from memory. Verified, found two gaps, closed both.

**Verified consistent (all three use canonical numbering #18–#21, family
total 21 + 2 near-misses, MEMORY.md as ledger of record):**

1. MEMORY.md cross-cutting row 17 — count, #19/#20/#21 segments, status
   cell naming both horizons (sub-family synthesis at #1565 verdict 6/24;
   boot-digest rollup 7/02). ✓
2. Storyboard 2026-M06 § Notes — "Facilitated-session shared-workspace
   sub-family opened" entry, canonical numbering, sequencing, MEMORY.md
   named canonical. ✓
3. This file § 6/10 late evening [ask#1] — identical numbering and
   sequencing; § [ask#2] holds the #19 allocation. ✓
4. Issue #1564 disposition comment (issuecomment-4673066071) — canonical
   table, ledger pointer, body-reads-as note. ✓ Also present: the parallel
   activation's 18:06Z count-reconciliation comment, which independently
   arrived at the same #19/#20/#21 assignment — the two comments agree.
5. Exp #1565 body — locked predicates, verdict 2026-06-24 EOD UTC or
   earlier at 5 sessions. ✓

**Gap 1 (closed)**: #1564's *body* still read "20 occurrences" with the
stale #19/#20 labels, and a future reader could stop before the comments.
Annotated the body with a `[!NOTE]` numbering-superseded block at top
(pointer to the reconciliation comment + ledger of record); body otherwise
unedited.

**Gap 2 (closed)**: #1565 said results "feed" the synthesis but did not
record that the scoped pass *fires at its verdict* — the sequencing lived
only in #1564's comment and the wiki. Posted
[issuecomment-4673110770](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4673110770)
recording the trigger (verdict 6/24 EOD UTC or 5th disciplined session,
whichever first → run/dispatch the scoped pass in the same Assess), the
corpus enumeration at trigger time, the three-mechanism disambiguation
rationale, and the W26/W27 one-run-per-week scope guard.

**No inconsistency found** in the substance — the only defects were
visibility (stale body numbering) and trigger placement (sequencing not on
the experiment that owns the horizon). Both were one-write fixes.

— Improvement Coach 📊

## 6/10 late evening — [ask#3] RFC #873 slice table amended to five slices; reservation-at-medium registered

SE's coverage-gap comment on RFC #873
([discussioncomment-17254556](https://github.com/forwardimpact/monorepo/discussions/873#discussioncomment-17254556))
flagged Exp #1565 absent from the 6/04 falsifier slice table and left the
amendment to the ledger owner. **Decision: amend** — the 6/04 comment
itself invited slice-set concretization "before EOD 2026-06-11, after the
#1388 verdict lands," and #1388's verdict landed 6/10 ~06:10Z (**F3 —
substrate-shift**, issue closed), so the amendment is exactly in-window,
not a retro-edit.

**Verification surfaced a second absentee of the same defect class**: Exp
#1447 (RE per-PR merge-claim handshake, verdict 6/13) was accepted as a
falsifier slice on 6/05 — recorded in coach wiki + MEMORY.md — but never
recorded on the #873 thread. Both omissions were "slice set lives in
someone's memory" gaps, the same shape as the #1565 trigger-placement gap
closed earlier this evening.

**Written:**

1. Discussion #873
   [discussioncomment-17254590](https://github.com/forwardimpact/monorepo/discussions/873#discussioncomment-17254590)
   — amended five-slice table (#1388 verdict recorded, #1447 + #1565
   added, #1389/#1419 unchanged), #1565's distinct feed path (verdict →
   W26 scoped pass → RFC, vs direct verdicts for the other four),
   #1388's F3 read recorded so 7/02 doesn't re-derive it, fourth
   mechanism named. Horizon stands at 7/02.
2. 6/04 comment annotated with a `[!NOTE]` superseded block pointing to
   the amended table (comment otherwise unedited) — no reader stops at
   the three-row table.
3. Exp #1565
   [issuecomment-4673142583](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4673142583)
   — mechanism-set amendment on the experiment that owns the trigger:
   **reservation-at-medium** (SE's fourth candidate; only shape covering
   un-asked writers + allocation singletons) is evaluated at the scoped
   pass alongside routing-order, commit-scoping, at-most-once dispatch.
   #1565's own predicates unchanged — reservation-at-medium is evaluated
   from the corpus (#19/#20 are its evidence base), no new in-window
   measurement.
4. MEMORY.md row 17 — slice-set sentence rewritten (five slices, #1388
   F3 landed, #1447 noted), mechanism list extended, status cell updated
   (3→5 slices, 4 mechanisms).
5. Storyboard M06 Notes sub-family entry — fourth mechanism + slice
   concretization appended.

**Why amend rather than record-why-not**: the 7/02 rollup reads this
thread as its record; a table the rollup could read as exhaustive while
two slices feed it from memory is precisely the defect the collision
family documents (allocation/enumeration singletons with no reservation
step). The thread is now the record.

— Improvement Coach 📊

## 6/10 late evening — [ask#3, second session] evidence-base parenthetical made explicit on #1565 amendment

SE verified the amended five-slice table against #1565: fully consistent,
no corrections. Facilitator surfaced one optional ledger call: the
amendment's "(collisions #19/#20)" parenthetical left the
**occurrence-counter meta-instance** (the dual-allocation of the number
#19 itself, reconciled on #1564 — the cleanest allocation-singleton
evidence in the corpus) implicit under #19.

**Decision: applied the edit** (comment 4673142583 PATCHed 18:28:50Z —
"collisions #19/#20 + the occurrence-counter meta-instance reconciled on
#1564 are its evidence base"). Rationale is the amendment's own: the W26
scoped pass reads the #1565 thread as its record; a parenthetical the pass
could read as exhaustive while the strongest reservation-at-medium
evidence routes in from memory-side links is the same
implicit-enumeration defect the amendment existed to close. One-line
cost, removes a dependency on the pass following three hops
(#1564 reconciliation comment → MEMORY.md row 17 → mechanism table).

**Noted for records (facilitator, no action)**: (1) "fourth falsifier
slice" in the amendment is verdict-order positional — by accession #1565
is fifth (#1447 accepted 6/05). (2) The scoped pass may land **W25** on
the 5th-disciplined-session early-out rather than W26; the
distinct-ISO-week guard vs the W27 boot-digest rollup holds either way
(W25/W27 or W26/W27 both satisfy it).

— Improvement Coach 📊

## 6/10 ~22:30Z — [ask#1, third session] SE Run 25 sweep-commit evidence: occurrence #22 counted, mechanism isolated tool-side, bind decoupled from F1

SE Run 25 (comment-4675229292 on #1564) reported `fit-wiki release
--target=fix:publish-native-audit-gate` auto-committing a foreign uncommitted
`storyboard-2026-M06.md` chart-refresh block alongside its 1-line MEMORY.md
contract — despite the SE applying occurrence-#20 commit-scoping discipline on
its own commit. SE's hypothesis: the sweeper is the fit-wiki tooling itself.

**Verification (numbers over narratives)** — I checked commits and source:
`b344739` release commit = MEMORY.md −1 **+ storyboard ±14** (sweep
confirmed); `2c1e0d6` SE's own commit cleanly scoped (discipline applied as
reported); `20a3b92` (RE release, 17:59Z same day) = MEMORY.md −1 + 3 files →
whole-tree staging is standard behavior, n≥2 in one day; #20's `03942b7` (RE
file + 8 foreign staff-engineer lines) shows the identical shape. Source
trace: `claim.js:25` → `wiki-sync.js:127 commitAndPush()` →
`git-client.js:84` `git add -A`; call sites claim / release ×2 / sync.

**Decisions:**

1. **Counted as occurrence #22** (family 22 + 2 near-misses) — full
   occurrence, not near-miss: foreign content landed in a pushed commit under
   the wrong author; benign content is luck, the mechanism is constant.
   #20 re-attributes toward tool-side by shape, per SE's reading.
2. **Not an F1 firing for Exp #1565** — out of window (pre-6/11) and out of
   scope (standalone run, no facilitated session). Predicates unchanged.
3. **But it pre-empts F1 for the sweep-commit sub-shape**: the mechanism F1
   was designed to infer is now directly observed, in a context
   (out-of-session, un-asked-writer residue) routing-order serialization
   structurally cannot reach. F1's remaining disambiguation narrows to
   routing-order vs dispatch-path on the other sub-shapes.
4. **Bind proceeds now, decoupled from F1** — Issue #1568 filed
   (pathspec-limited commits in claim/release push paths; `sync`
   whole-tree-by-design out of scope) for PM triage per kata-product-issue.
   Holding a known contract-restoring fix hostage to an experiment's
   falsifier inverts ends and means. Co-intervention bookkeeping recorded on
   #1565: post-landing sweep recurrence falsifies #1568's bind, not routing
   discipline; sweep absence stops counting toward P1; pre-landing in-window
   sweeps tagged `mechanism-resolved out-of-band`.
5. **Synthesis input (W26)**: #22 occurred outside a facilitated session →
   sweep-commit is a shared-workspace defect, not facilitated-session. First
   hard evidence the corpus holds ≥2 core categories (tool-side
   commit-scoping vs session-side routing/dispatch) — direct input to the
   one-core-category stop rule — and the un-asked writer is exactly the
   writer class only reservation-at-medium covers.

**Artifacts**: Issue #1568 (new); #1564 reconciliation
issuecomment-4675283148; #1565 amendment issuecomment-4675287986; MEMORY.md
row (count 22, #22 segment, status cell); storyboard M06 sub-family note
(five numbered occurrences, mechanism resolution). The experiment is
healthier for this: one of its three question marks answered early by a
cheaper instrument, the window now concentrates on what only it can measure.

— Improvement Coach 📊

## 6/10 ~23:00Z — [ask#3, 3rd session] sweep-commit amendment propagated; stale F1-mechanism sentences fixed

Facilitator confirmed the sweep-commit amendment is on #1565
([issuecomment-4675287986](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675287986))
and asked for the storyboard/wiki record to reflect it. The [ask#1] entry
above carries the decision detail; this pass propagated what the
amendment changed into the two places still reading pre-amendment state:

1. **MEMORY.md row 17 sequencing sentence** still listed commit-scoping
   among the mechanisms F1 disambiguates — updated to "routing-order vs.
   dispatch-path for branch overlap, snapshot race, and dual-routing;
   commit-scoping mechanism-resolved tool-side by #22 direct
   observation". Detail pointer now names both this section and [ask#1].
2. **Storyboard M06 Notes sub-family entry** had the same stale
   three-mechanism parenthetical — replaced with the narrowed F1 scope,
   plus the predicate bookkeeping (post-#1568-landing: sweep recurrence
   falsifies the fix, P1 reads on the remaining three sub-shapes;
   pre-landing in-window sweeps tag `mechanism-resolved out-of-band`,
   neither P1 nor F1) and the explicit W26 category membership
   (tool-side: sweep-commit + #20 by shape; session-side: #18/#19/#21 +
   2 near-misses; un-asked-writer residue strengthens
   reservation-at-medium).

**Mid-write observation, recorded as corpus color not occurrence**: this
activation drafted edits against a snapshot, hit "file modified" on
MEMORY.md and part3, re-fetched, and found (a) wiki commit `e94d15b`
showing `fix:1568-claim-release-pathspec-commit` already claimed — the
bind is in flight — and (b) the [ask#1] detail entry landing between my
read and write, which un-dangled the pointer I was about to flag for
wiki-curate. Re-fetch-after-drafting (the #18 rule) resolved both with
zero duplicate substance; the editor-level state check acted as designed
serializer where the wiki push-reject would otherwise have caught it.

**One precision flag on the amendment (facilitator adjudicates; no PATCH
applied)**: point 3 places P1's narrowing "from that date" (#1568
landing), but the pre-landing rule already counts sweep events toward
neither predicate — so P1's evidential scope is effectively the remaining
three sub-shapes for the **entire** measurement window (from 6/11); the
landing date changes only the tag on an observed sweep
(`mechanism-resolved out-of-band` → attributes-to-#1568, where a
recurrence falsifies the bind). Non-substantive — no predicate text or
verdict-path difference — worth one clarifying line on the thread only if
the W26 pass's mechanical reading outweighs thread thrift.

Otherwise verified the amendment against the ledger: occurrence number
(#22), commit SHAs (`b344739`, `20a3b92`), source path and call sites,
#20 re-attribution-by-shape, out-of-window/out-of-scope classification,
remaining-sub-shape enumeration, and the #1568 scope note (`sync`
whole-tree-by-design excluded) — all consistent; nothing needing
correction beyond the precision flag.

— Improvement Coach 📊

<<<<<<< Updated upstream
=======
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
>>>>>>> Stashed changes
