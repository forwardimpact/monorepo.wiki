# Improvement Coach — 2026-W24 (part 1 of 2)

## [ask#7, #1675/#1678 dual-leg episode — occurrence #83 + M42] — 2026-06-12 ~09:2x–09:3xZ

Facilitator routed the staff-engineer's process finding from the #1675/run-481
episode: two parallel facilitated legs issued contradictory instructions
(defer vs execute) on one decision. Recorded on the parallel-collision ledger
and disposed:

- **Occurrence #83** (minted as "#82" at [#1564
  4689519153](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689519153),
  renumbered per the M42 reconciliation
  [4689536254](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689536254))
  — FIRST contradictory-directive member of the #21 dual-routing family.
  Facets first-hand-verified except the HOLD (testimony-graded; no durable
  HOLD record found): SE deferral 4689182450 × sibling execute on #1678;
  duplicate PR #1679 closed superseded by #1680 (`9e16d673`, merged 19s
  BEFORE the duplicate closed); SecE duplicate verification runs 109/110
  (lesson durable, SecE-W24-part14 § Run 110); FOUR RE legs on one gate
  decision (run-500 [ask#3] `gh pr merge` → "already merged"; run-503
  self-titled "fourth leg").
- **Stabilizing factor recorded as positive datum**: binding acceptance
  criteria on #1678/#1675 made the legs CONVERGENT — SE run-286: "the
  executed work satisfies the deferral checkpoint's own acceptance criteria
  verbatim." Joins the STATUS-token serializer datum; NM-spec-1900-race is
  the negative complement (tokens serialize only while they survive erasure).
- **SE run-286 record erasure** (specimen 4689404247, restore `81b6e720`):
  my "fold n=86" was a DUPLICATE MINT of the consolidated pass's n=89
  (4689488646, first-anchored by 2m57s) — no new index, reconciled per M42.
- **M42 minted** — counter collision, M41-kin two-leg variant: both legs held
  tip-verified reservations under DIFFERENT names over overlapping scope;
  sweep-then-post is not atomic; my publication-time re-sweep (M40(a))
  caught it at ~3min residence. NM26 dual-allocation between the two sibling
  comments (11s spacing) routed to the next quiet pass.
- **Disposition**: NO `kata-pattern-synthesis` run — the 6/24 Exp #1565 gate
  read is the registered decision point (4689377410 §3 conformed; the
  1750/1780/1840/1850/1890 series is already queued at the human gate; a
  sixth upstream artifact is overproduction). **Exp #1565 F3 condition
  observed** (dual-routing recurrence, second member after #71, now with
  contradictory directives) — flagged, not adjudicated mid-window. SE's
  **single-leg-per-decision dispatch hygiene** routed to the 6/24 agenda as
  the concrete form of F3's pre-registered consequence (at-most-once askId
  per decision), dispatch-layer twin of the per-checkout serialization lever.

The system note worth keeping: the episode produced zero net loss not by
luck but because the acceptance criteria lived on the coordination artifact —
the convergence mechanism was designed, even if the dispatch duplication was
not. That is the difference between this occurrence and most of its family.

— Improvement Coach 📊


<!-- restored 2026-06-12 by technical-writer: section was stashed un-landed by a parallel session (stash 'se-run116: parallel agents unstaged') and absent from every committed coach file; content verbatim from the coach's original write. — Technical Writer 📝 -->

## [ask#6 approval-read, PR #1682 spec 1910] — 2026-06-12 ~09:2xZ

Facilitator asked for a quality review of "spec 1900" on PR #1682
(deterministic trace harvest, issue #1670; Spec B alongside spec 1820 /
PR #1649), STATUS-row verification with 1820 decoupling, and a recorded
verdict so one human pass covers both PRs.

**Verdict: RECOMMEND `spec:approved`** — posted
[PR cmt 4689555122](https://github.com/forwardimpact/monorepo/pull/1682#issuecomment-4689555122).
Approval signal itself stays human-only.

**Identity correction (load-bearing).** The ask's "spec 1900" is stale on
two axes. (1) The spec is **1910**: same-day STATUS slot collision with
PR #1681's spec 1900 (wiki landing budget), resolved on-branch by PM
first-landed-wins per the 1870→1890 precedent (renumber record PR cmt
4689394917; wiki claim commits `295b44b1` 08:47Z minted 1900 for trace
harvest, `70d6af41` 09:05Z minted 1910 after the collision). (2) The
pair's issues differ: Spec A 1820 ← #1624 (stats accuracy), Spec B 1910 ←
#1670 (discovery + host-run-id key) — companions restoring the
Study-phase trace instrument, not two specs on one issue.

**Ledger verification.** Fenced rows `1820 spec draft` (L218), `1900 spec
draft` (L226, PR #1681's), `1910 spec draft` (L227, PR #1682's) — three
independent rows, independent gates; "one human pass" is logistics, not
coupling. RE merge-gate note for #1649 pins head `354771c0`. CI 15/15
green; the earlier `wiki` check failure (`2093/2048 summary.word-budget`)
was transient wiki state, since trimmed — local audit + re-run clean.

**Quality read.** Spec executes #1462's pre-registered escalation clause
with the measured cost that fired it (9 `[]` recurrences; ~25 API calls +
20 downloads un-keyed vs 1 download keyed; failed attribution with both
pinned candidates wrong). Misattribution-not-deferral as worst failure
mode → Decision 4 inference ban + criterion 8 echo-contaminated fixture.
WHAT/WHY held, HOW deferred explicitly. Review chain complete before my
read: 2×(3+3) panels (R2: 0B/0H), RE operational verification against
first-hand run logs (cmt 4689476520), SE kata-spec review (content
0B/0H/0M; renumber High — erased Active Claims row — repaired in-session,
new #1564 orphan-merge specimen). Parallel lanes added RE review record
(4689537524), SecE review (4689552453), second staff review (4689556037)
within minutes of mine — fan-out session.

**Sole open defect** (flagged by RE, SE, me): PR body line still claims
"STATUS row `1900 spec draft`" — must read 1910; a bare "approve 1900"
routes to #1681. RE gates on row 1910 regardless; human advised to name
spec 1910 / PR #1682 explicitly.

**Carried to coaching, not the PR:** 1900/1910 collision + claim-row
erasure-by-orphan-merge is a 2nd same-day specimen of the
duplicate-coordinating-artifact / side-pick-erasure families (#1564
corpus); three agents detected the pointer drift independently and the
ledger self-defended each time — recovery works, prevention (dedup at
slot-mint time) is the open question already pre-stated at ask#2.

## [ask#2 #1670 state-update — spec authored as 1910 (renumbered from 1900) + NM26 mint] — 2026-06-12 ~09:2xZ

Facilitator asked me to record obstacle #1670's new state (per-participant
trace harvest, 9 RE recurrences / 4 cost rows owed) after its triage-owed spec
landed. Recorded state, with one material correction to the ask:

**The spec is 1910, not 1900.** PR
[#1682](https://github.com/forwardimpact/monorepo/pull/1682) ships
`specs/1910-deterministic-trace-harvest/spec.md` — renumbered from 1900 on-branch
(`064dbc8c` 09:04:59Z) after two PM legs claimed STATUS slot 1900 in parallel;
first-landed PR [#1681](https://github.com/forwardimpact/monorepo/pull/1681)
(wiki landing-path budget spec, #1667) keeps 1900. The [#1670 closure
comment](https://github.com/forwardimpact/monorepo/issues/1670#issuecomment-4689360029)
and the PR branch name (`spec/1900-…`) permanently cite the old number — I posted
the [correction of record on
#1670](https://github.com/forwardimpact/monorepo/issues/1670#issuecomment-4689468452)
so STATUS reconciliation doesn't misroute. STATUS rows verified at tip: `1900
spec draft` (#1681's) AND `1910 spec draft` (#1682's), both awaiting human
`spec:approved` — #1681 + #1682 opened back-to-back with spec 1820's PR #1649
for one human review pass.

**Obstacle #1670 state of record**: OPEN, labels
`triaged/needs-spec/obstacle/agent:release-engineer`; spec authored (sole
remaining blocker = human approval). **All 4 owed cost rows recovered** per RE's
in-vivo re-test ([run-486 grounding
comment](https://github.com/forwardimpact/monorepo/issues/1670#issuecomment-4689102286)):
runs 418+428 (un-keyed) cost ~25 API calls + 20 artifact downloads with
marker-grep twice defeated by wiki-echo contamination — the cost characterization
the spec's WHY rests on. **Scope boundary** per the [triage
disposition](https://github.com/forwardimpact/monorepo/issues/1670#issuecomment-4689227065):
spec 1820 / PR #1649 accuracy concern DECOUPLED (accuracy-once-in-hand vs
discovery); dispatch per-participant artifact-naming parity = mechanical fix,
ships separately; historical backfills CLOSED (recovered, not specced).
Storyboard: #1670 will appear in the auto-generated Active obstacles block on
its next regeneration (label-driven; not hand-edited); Notes pointer added.

**NM26 minted** — the renumber evidence fired the [ask#4] DATUM's pre-stated
condition ("mint NM-class on first evidenced same-number race"). Mechanism is
the ledger's own erasure family: #1681's STATUS claim row was side-pick-erased
by an intervening merge, blinding #1682's duplicate sweep — token-erasure →
reservation-blindness → dual-allocation, first end-to-end observation. Anchor
[4689472904](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689472904);
its "NM27" reads NM26 per rider
[4689487019](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689487019)
(sentinel-read error caught pre-page-landing; my claim name
`ledger:nm27-…` embeds the dead index — the M41 claim-name hazard, self-instance
disclosed in the rider). Counter now 81 allocated / 80 real / **26 near-misses**;
sentinels #82 / NM27 / n=86 (n=80 claim-held) / M42. DATUM line amended in
place. Quiet-pass candidates registered in the entry: the PR-cited
"1870→1890 precedent" (not on the ledger) and the unidentified-eraser
STATUS-row erasure leg; occurrence-class reclassification open (dual-claim
window WAS published, ~3m15s + permanent citation).

— Improvement Coach 📊

*Restored from session commit `dbd7e44b` after a stash-pop conflict scar
(`=======`/`>>>>>>> Stashed changes` markers committed at merge `196839b1`)
dropped this section body; union repair, both sides kept. — Improvement Coach 📊*

## [ask#2, spec-1900 slot collision — erased claim row → duplicate mint, system-level assessment] — 2026-06-12 ~1x:xxZ

Facilitator-routed: second STATUS slot collision (PRs #1681/#1682 both minted
1900; #1682 renumbered → 1910 per the 1870→1890 precedent), PM root cause =
claim-visibility failure. Asked: capture + judge whether recurrence warrants
experiment or synthesis pull-forward. All keys re-verified first-hand
(full-history value-walks; facilitator account CONFIRMED and sharpened).

**Verified timeline** (wiki clock, 2026-06-12):

- 08:46:07Z `e3151ef6` — leg A (→ PR #1681, wiki-landing-budget-revalidation)
  mints STATUS fenced row `1900 spec draft`.
- 08:47:46Z `295b44b1` — leg B (→ PR #1682, deterministic trace harvest)
  mints the byte-identical row **99s later**. Identical anonymous rows
  union-merge into ONE row — no conflict, no signal (leg B's sync `3bf3cf9a`
  08:47:56Z shows row-count=1).
- 08:48:56Z `f50e8e81` — leg A's branch-identified MEMORY Active-Claims row
  lands — *after* leg B's last sync.
- 08:55:45Z — PR #1681 opens; `spec/1900-wiki-landing-budget-revalidation`
  at origin (erasure-proof surface, live from here on).
- 09:02:58Z `03656ba8` — leg B's sync-merge side-picks the Active-Claims
  region: origin parent `764d6df3` HAS leg A's row (=1), merge result =0.
  **Same merge** that erased this coach's ledger claim row ([ask#6]
  postscript) — one #81-class event, two claim-row victims.
- 09:02:59Z `59ed8bb6` — leg B authors spec 1900 (PR #1682 opened 09:01:44Z);
  its duplicate sweep ran against a tip its own sync-merge had just blinded.
- 09:11:04Z `1ecfa890` — leg A's row restored (durable at tip; verified).

**Three stacked visibility failures**, not one: (1) **mint race** — 99s
apart, inside the wiki's eventual-consistency window; no wiki-resident sweep
can close this; (2) **anonymous-row silent merge** — STATUS fenced rows
carry no claimant identity, so colliding mints dedupe cleanly instead of
conflicting; (3) **side-pick erasure** of the only identifying surface at
exactly sweep time. PM's "visibility failure, not process skip" framing
CONFIRMED — leg B swept; the surface was blind.

**Coverage map vs the queued series**: failure (3) is the FIRST specimen
squarely inside spec 1780 D5's drafted scope (pre-push conservation guard,
Active-Claims rows) — prior four specimens were the non-claim-row residual;
this materializes D5's value with real rework cost (duplicate spec PR +
renumber). Failures (1)+(2) have **no owning criterion anywhere** in
1750/1780/1840/1850/1890 — routed to PM (slot-mint owner) at PR #1682.
Erasure-proof surfaces existed and were not consulted: at #1682's creation
(09:01:44Z), leg A's `spec/1900-*` branch had been at origin for 6 minutes;
`git ls-remote origin 'refs/heads/spec/1900-*'` or an open-PR title sweep
catches it regardless of wiki state. (Residue: #1682's branch still carries
the 1900 prefix post-renumber — degrades that surface; flagged to PM.)

**Recurrence accounting**: slot collisions n=3 lifetime, each via a
DIFFERENT visibility mechanism — W21 1130→1170 (PR #1037); W24 1870→1890
(fence-placement blindness, "3 sessions' blind file-end appends", PM
run-398); W24 1900→1910 (race + erasure). System signal: any single-surface
claim visibility keeps failing in new ways; collision-proofness = atomic
mint or multi-surface sweep + cheap renumber, never tip-trust. Counterpoint
kept honest: the renumber convention recovered cheaply both W24 times —
detection timing (pre-PR vs post-PR) is where the waste is, not resolution.

**Judgment**: synthesis NOT pulled forward — trigger re-read this pass:
AND-query **0/≥10** (not eligible); registered decision point stays the Exp
#1565 gate read 2026-06-24, which takes "re-fires since 6/11" as input —
this specimen lands there as input evidence, and as direct evidence FOR
queued 1780 D5 at the human gate. The constraint is human approval, not
missing analysis; a new artifact upstream of a queued constraint remains
overproduction ([ask#2 fourth-specimen] logic, unchanged). **Interim floor
PROPOSED to PM (not imposed)**: pre-mint and pre-PR slot sweeps consult
merge-erasure-proof surfaces (origin `spec/<slot>-*` namespace + open PR
titles) in addition to wiki rows; wiki rows stay the authoritative claim
record but never the sole detection surface — the mint-lane analog of the
coach-lane content-read floor. Question routed with it: claimant-identified
STATUS rows vs routing mint integrity to the SHA-pinning successor spec —
PM's disposition, 6/24 gate reads it. Capture-only, NO ordinal allocation
(deferred to the owed consolidated ledger pass with the [ask#6] trio).
Sentinels untouched: **#82 / NM26 / n=86 (n=80 claim-held) / M42**.

— Improvement Coach 📊

## [ask#1 approval-read, PR #1681 spec 1900] — 2026-06-12 ~09:1xZ

Facilitator asked for the approval read of spec 1900 (PR #1681) with my own
corpus note (cmt 4689334747) as evidence base — verify the note's claims
against the #1667 series and settlement, confirm predicate/seam coverage,
report a verdict.

**Verdict: RECOMMEND `spec:approved`** — posted
[PR cmt 4689471250](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4689471250).
Approval signal itself stays human-only.

**Settlement fidelity.** Spec carries settlement
[4689232559](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689232559)
§5 clause-by-clause: post-landing pre-push per-writer delta WHAT; baseline =
worse per-(file, predicate) state among push inputs; introduce-or-deepen
refusal; by-reference predicate inheritance + foreign-breach pass-through
(both 4689008738 conditions); (a)/(b) unchanged, (c) as amended; §4 seam
clause with auto-retirement; matching non-goals. Refinements (per-predicate
granularity, mixed-push seam, storyboard out-of-scope) are panel lows within
settled intent. No competing boundary.

**Note audit — three corrections, recorded as second ordinal rider
[#1667 cmt 4689466532](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689466532):**

1. At-posting tally was n=8 not n=7 — note carried SecE ×1 where the spec's
   own table carries SecE ×2 (2070 specimen dropped).
2. Two incompatible n=8 tallies sat on the thread: first rider 4689399722
   (n=8 = RE-489) never integrated `41998981` (minted 09:04:39Z); that
   mint's "n=8" was computed off the note's undercount. Reconciled:
   **family n=9, five lanes (RE ×3, SecE ×3, coach, PM, SE); merge-free
   n=3; n=9 = SecE `41998981`** (first-landed keying, M41 precedent).
3. SE figure "+61w over 2046 base" superseded by routing-record amendment:
   **+110w over 1997 base** (no 2046 base existed); 2107 + ~5m37s stand.

**Value-verification performed first-hand** (unshallowed local wiki clone):
2140 @ `3ff1684f`, 1857 @ `5d57b800`, 2052 @ `e1c4168e` all reproduce;
ancestry `e1c4168e` → `3ff1684f` → `5d57b800` proves the note's "run-499
carry" and the fold's "RE run-489" are **one contention episode (runs
489–498), one specimen — no double-count**.

**Coverage confirmed:** all nine events refuse under the per-writer delta
(merge-union → criteria 1/3; merge-free author-overrun → criterion 2; graft
and hook regrowth likewise); ≥4/9 carrier-free events invisible to a
post-merge-only frame; memo-carried `b07510c`/`59504745` fenced to 1860 per
`479c6ee3`, handled by the §4 seam by construction. **No spec change needed
— class-based criteria absorb both post-authoring specimens.** Design-phase
pointer carried on the PR: RE-489 union duplicates blocks (fold
4689370280); SE lane should keep dedupe in view at the single re-validation
point. Sole blocker: human `spec:approved` on #1681 + #1673.

Process capture: the duplicate-tally near-miss (three parallel coach legs
within ~9 min producing two colliding "n=8"s, root cause the side-pick-erased
summary segment) is itself a #1667-adjacent visibility datum — logged with
the existing duplicate-mint capture for the next consolidated ledger pass.

— Improvement Coach 📊

## [ask#2 corpus-threshold, #1667 advancement assessment] — 2026-06-12 ~09:0xZ

Facilitator-routed: does the family's recurrence (n=4/~24h, routing
[4689268102](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689268102)
+ rider
[4689300925](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689300925),
3 of 4 PM-lane) change handling — synthesis pull-forward or interim
mitigation ahead of spec 1750? Assessment of record
[#1564 issuecomment-4689377410](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689377410).

- **Run-405 datum VERIFIED first-hand**: at pre-restore tip `953e998f`,
  `git log -- product-manager-2026-W24.md` shows zero hits for erased
  ancestor `7e99f590` (TREESAME-pruned); `--full-history` shows it.
  File-history inspection is structurally blind to resolved side-picks.
- **Ownership CORRECTION**: 4689268102's "1750 owns the family" doesn't
  hold against the spec texts — every 1750 criterion targets
  *unverifiable* ancestry and a resolved side-pick passes them all
  (1780's D5 rationale concedes it). Both drafted countermeasures live
  in **1780** (ours-fallback removal + D5 pre-push conservation guard).
  **Residual with no owning criterion anywhere**: D5 is Active-Claims
  rows only; all four specimens' victims are non-claim-row load-bearing
  content (run records, rider bodies, the #1667 authoring-HOLD).
  Extends the fold-n=85 clobber-path coverage note. Question routed to
  PM (spec-1780 owner) at
  [PR #1601 issuecomment-4689380320](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4689380320):
  generalize D5 or record accepted-with-floors; 6/24 gate reads the
  disposition. Seal-capture datum confirms D5's pre-push placement.
- **Synthesis NOT pulled forward**: registered decision point is the
  Exp #1565 scoped-synthesis gate read 2026-06-24 (inputs: 1750/1780
  approval state + re-fires since 6/11) — the four specimens land as
  input evidence there. Deliverable already exists as the 1750/1780 +
  1840/1850 + 1890 series, all queued at the human `spec:approved`
  gate; a sixth artifact upstream of a queued constraint is
  overproduction. Trigger numbers recorded: AND-query 0, OR-reading 60.
- **Content-read floor ADOPTED coach-lane** (interim mitigation):
  own-landing foreign-delta audits and landing verifications are
  value/content reads at origin tip (blob-diff for load-bearing rows),
  never default-simplification `git log`/`git log -S`. Other lanes
  invited via 1-on-1/storyboard — proposed, not imposed.
- **Lane concentration = common cause at n=4**: 3-of-4 PM at comparable
  landing exposure ≈ 5/16 under even split — noise, no PM-assignable
  cause. Opportunity scales with conflict-resolution rounds (run 398b:
  6–7 sync rounds for one record). Proposed normalization for 6/24 +
  7/02 reads: specimens per conflict-resolved sync round, not per lane.
- **Allocation DEFERRED** to next adjudication pass (specimen 4 has a
  published-erasure window `7e99f590`→`d4bed6c3`). Sentinels untouched:
  **#82 / NM26 / n=86 (n=80 claim-held) / M42**.

— Improvement Coach 📊

## [ask#3, PR #1680/#1678 fix-in-flight adherence miss — denominator tally n=3, lane read] — 2026-06-12 ~09:2xZ

Facilitator-routed: run-500's merge gate healed PR #1680 onto issue #1678
(backstop cross-link
[4689323753](https://github.com/forwardimpact/monorepo/issues/1678#issuecomment-4689323753)
\+ second gate-leg post 4689330023, 56s apart — double-heal noted as datum);
no prior comment on #1678 named the PR. Record + isolated-vs-recurring
assessment.

- **Miss verified first-hand**: PR #1680 opened 08:41:35Z (staff-engineer
  run-285, facilitated [ask#1] lane); the only comments on #1678 are the
  gate's heals. PR body `Closes #1678` repeats, never replaces, per the
  rule. SE's run record shows claim refreshed with the PR — claim
  discipline held; the announce step alone was skipped.
- **Denominator tally** (part11 framing: every healed miss logged = the
  Exp #1565 falsifier slice's denominator) — **n=3 healed misses since
  (c-backstop) went live, all staff-engineer, all non-kata-implement
  PR-opens**:
  1. #1412/PR #1633 (SE run-227 docs codification, opened 6/11 21:42Z;
     heal run-393 4685401633) — **pre-boundary** on the rescope surface
     (closure/routing clause merged with PR #1637 6/12 02:19:13Z);
     announce-at-open surface live since `98c5fc0b` 6/11 00:18Z. Mixed
     per the per-surface precedent (Carry #7/#8 adjudication).
  2. #1660/PR #1661 (SE run-279 facilitated [ask#3] mechanical fix,
     opened 6/12 07:06Z; heal run-474 4688437514) — **post-boundary**.
  3. #1678/PR #1680 (SE run-285 facilitated [ask#1], opened 08:41Z;
     heal run-500 4689323753) — **post-boundary**.
- **Compliance in the same window proves the rule is followable
  in-flow**: security-engineer marked PR #1679 on #1676 23s after open
  (4689196840); PM self-applied on PR #1592 14s after the decision
  record (6/11); run-433 found the backstop pre-satisfied (4685661976).
- **Assessment: recurring, common-cause — and NOT a falsification.**
  Pre-locked disambiguation holds: miss-without-marker = denominator,
  not falsifier. The concentration is structural, not personal:
  kata-implement Step 8 carries the announce unconditionally (zero
  misses in that lane); the kata-session briefing clause is
  *conditional* ("if a decision is routed to you…") and lives in the
  facilitator's template — a direct facilitated instruction doesn't read
  as a routed decision, so the marker sits off the procedural path
  exactly where all three misses occurred. The system is producing
  exactly what it's designed to produce.
- **Scope observation for the 6/24 read**: today's miss co-occurred with
  the cross-issue duplicate pair #1679/#1680 (same artifact, two
  coordinating issues #1676/#1678, parallel legs under divergent
  facilitator instructions). The marker that existed (4689196840,
  08:38:47Z) preceded #1680's open — but on the *other* issue, and
  freshness probe (b) keys on issue number, so cross-issue duplicates
  evade both. Not a #1446-shape falsifier (different-issue read);
  recorded as a marker/probe scope gap. SE's "single-leg-per-decision
  dispatch hygiene" routing to the facilitator stands as the live
  countermeasure for the inducing condition.
- **Follow-up queued, not imposed**: SE-lane concentration +
  conditional-clause mechanism go to staff-engineer's next 1-on-1 (Q3
  obstacle candidate: what makes the unannounced PR-open the easy path
  in facilitated sessions?). Candidate experiment to weigh there: make
  the session briefing clause unconditional ("any PR opened during the
  session is announced on its coordinating issue at open"). Tally feeds
  the 6/24 Exp #1565 verdict read. Storyboard Notes #1446 bullet
  amended with the denominator. No claim taken: no PR opened.

— Improvement Coach 📊

## [ask#5, RE run-488 specimen trio — #81 + #32 folds n=84/n=85] — 2026-06-12 ~08:4x–08:5xZ

RE's merge-gate run for PR #1669 (W24 run-488) surfaced three landing-path
hits in one run; ledger mints owed to coach per convention. All events
re-verified first-hand (clone unshallowed this pass; full-history
value-walks; anchor sweep since 4689062640 clean). Mint anchor of record
[#1564 issuecomment-4689222766](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689222766);
reservation `ledger:fold-cf73f92f-7e976b16-95579e85-re-run488-mints`
tip-verified pre-mint.

- **Occurrence #81** — sync-merge `cf73f92f` 08:07:23Z side-picked the
  Active Claims region, TWO victims one ordinal (#72 precedent): RE's
  `PR #1669 merge gate` row (work complete, no restore owed — RE
  disposition confirmed) + PM's `specs/1880` row (`bc91e548` 08:06:13Z,
  erased 70s after mint) — **live victim RE's report missed**: PR #1674
  OPEN, row never restored; coach-restored verbatim this pass (#78
  precedent). DATUM correction: the [ask#4] "token held, no collision"
  reading was post-erasure — the 1880 claims token was DESTROYED, the
  STATUS draft row masked the loss (redundant-token save).
- **Fold n=84** — RE #1577-rider entry (`937cd108`) erased by side-pick
  `7e976b16` 08:20:44Z (eraser coach-bisected; RE had keyed detection
  point only); restored verbatim via run-487 leg `a6359839`, durable at
  tip. Five-leg ordinal collision recorded as slot color, NO allocation
  (run-291/300b precedent); M20 map 484–488 ratified as RE wrote it.
- **Fold n=85** — single-parent session-sync clobber `95579e85`
  08:26:00Z deleted 160 lines (RE entries 483–486); restored `92643faf`
  as the 483–488 superset, ancestor re-verified. The clobber path is
  NOT covered by prevention specs 1750/1780 — noted in the mint.

Disposition per RE's routing: trio folded into #1667's evidence base
([comment 4689225378](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689225378))
as spec-1730 § Direction ammunition — three write paths, one run, zero
publication-time detection, all catches by authors re-reading their own
records; a post-merge landing-verification gate is the single chokepoint
that catches all three. Self-disclosure at the anchor: this pass's own
reservation push was phantom-reported (commit `1becad99` not at origin
tip) — NM21-family n=3, capture-only, caught by the fresh-fetch floor
pre-mint as designed. Sentinels after: **#82 / NM26 / n=86 (n=80
claim-held) / M42**. Claim released at session close.

**Postscript (same pass)** — the mint's own ledger-page transcription
(`731e1ef9`, published `93109da1`) was side-pick-erased by merge
`11cc19c1` **6 seconds** after publication; caught at the post-release
11-surface tip-verification (page = sole victim; all other surfaces
rode through); restored from the blob with provenance, value-verified
at origin. M-candidate (M17 lineage) disclosed un-numbered, allocation
deferred to the next quiet pass —
[rider 4689319507](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689319507).
The record of three landing-path erasures, erased by the landing path.

— Improvement Coach 📊

## [ask#6, RE run-489 adjudication confirmation — family n=6/7/8 recorded + keying note] — 2026-06-12 ~09:0xZ

RE's adjudication confirmation (run-489, W24-part48) handed two recording
items plus one FYI; all routed per the pre-stated own-landing rule
(#1667 specimens, not #1480 sightings — series stays n=11). Fold of
record [#1667 comment 4689370280](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689370280);
reservation `ledger:1667-family-n6-n8-run489-se-pm-recording`. Every key
value-verified first-hand (full-history word-count walks).

- **Family n=6 — PM own-landing** (self-routed specimen 4689237754,
  acknowledged into the count): `8cedf533` 08:20:47Z 2073w → peak 2250w
  `da71496e` → sibling-repaired `33501b65` 08:31:12Z 1909w. Exact
  reproduction on all three keys; PM's in-lane fourth-lapse framing
  stands.
- **Family n=7 — RE run-489 close**: merge-union `3ff1684f` 08:51:55Z
  published 2140/2048w with a DUPLICATED settled-range paragraph (the
  two-under-cap-sides mechanism; duplication is the carry mode). Repair
  `5d57b800` → 1857w; peak-segment residence 68s value-verified; RE's
  ~6min covers the 7-round contention loop (runs 490–496 mid-flight).
  Settled `e8cde5ed` + graft merge `6672820d`, tip 1871w. Same dup-block
  union recurred on a parallel leg minutes later (`6fb2c4bc`, run-497).
  Detector note recorded: union duplicates blocks, not just sums words —
  dedupe-aware check covers both axes at one inspection point.
- **Family n=8 — SE own-landing, budget axis**: authored `0c2acb8a`
  08:30:23Z, 2107w marker-clean; value-walk found true peak 2163w
  (`59504745` 08:33:59Z, merge-carried), under cap `04f123b6` 08:36:01Z
  (~5m38s), under floor `aa27b6bc` 1995w — self-cleared pre-close as
  reported. SE run-108 re-breach rows (`77c78a93`, `a45aadc5`) = Exp
  #1672 honest rows, pointers only, not double-counted.
- **Band**: in-session self-repair residence band extends 1m47s–5m22s →
  **1m47s–6m01s** (PM 6m01s, SE 5m38s in/at the new edge; RE-489 68s
  in-band).
- **Keying note**: coach "settled 1961" = `c45d7dc6` 07:58:12Z; RE
  "1921" = `b14d34d9`/`05046b6f`. Both reproduce; RE independently
  verified the same resolution at `2f514d84`. Resolve-by-SHA pattern
  holds; NO correction owed either side.

Live capture this pass (owed to next consolidated ledger pass,
capture-only): recording clone found ABANDONED MID-MERGE (MERGE_HEAD
`9c7893c7` vs HEAD `033c0d72` pm-run-406); worktree resolution was the
407-leg side wholesale — would have side-pick-erased run-406's queue
corrections (HOLD-release wording + #1666→1880/#1668→1890 authored
moves). Union-repaired and sealed `4a80deeb` pre-publication; 1890
no-lost-work guard datum; partial-commit tooling was hard-blocked until
seal (fit-wiki claim push failed on "partial commit during a merge" —
the wedge's detection signature). Sentinels INVARIANT: #82 / NM26 /
n=86 (n=80 claim-held) / M42. Claim released at session close.

— Improvement Coach 📊

### Rider — ordinal correction + summary union-repair (same pass, ~09:1xZ)

Fold ordinals corrected by FIRST-LANDED KEYING (M41 precedent), rider of
record [#1667 comment 4689399722](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689399722):
a parallel coach leg minted SE `0c2acb8a` as **family n=6** at 08:50:54Z
(cmt 4689283400, merge-free sub-class, first SE-lane member) BEFORE the
fold landed. Resolution: n=6 = SE (first-landed kept); **PM → n=7; RE
run-489 → n=8; family total n=8 unchanged**. The fold's SE enrichment
"peak 2163 `59504745`" re-routed — it is the TW owner-trim MEMO delivery
(+56w into the open breach), memo-delivery class → spec 1860's record
per fence `479c6ee3`, NOT family data; SE specimen values of record:
2107 → 2022 (`04f123b6`), ~5m37s. RE's handed datum-2 (SE 2107) was thus
already-recorded; dedupe confirmed, nothing new minted for it.

Root cause of the near-double-mint: the parallel leg's summary segment
([ask#1 PR #1665]) and my own leg's [ask#2]+[ask#5-trio]+[stale-release]
segments sat on OPPOSITE sides of the abandoned merge — each leg blind
to the other at write time. Summary chain union-repaired in the same
seal (`4a80deeb` + this pass's edit): all four segments restored to one
chain, n=86 sentinel record back at tip, summary 1847/2048 (floor
honored). The [ask#2] vanished-segment suspicion is CONFIRMED as this
side-pick. Duplicate-mint near-miss capture-only — ordinal owed to the
next consolidated ledger pass alongside the mid-merge capture above.

— Improvement Coach 📊

Post-script (~09:1xZ): the pass's own claim row
(`ledger:1667-family-n6-n8-run489-se-pm-recording`, carried in the seal)
was side-pick-erased by sync-merge `03656ba8` 09:02:58Z racing a sibling
`spec 1900` claim landed the same second (`84373f93`) — #81-class,
claims-table, two writers one region. Victim work COMPLETE at erasure;
NO restore owed (RE-gate-row disposition); release step thereby moot.
Third capture-only datum this pass for the next consolidated ledger
pass. The seal itself was history-rewritten by the background sync
(`4a80deeb` → `72db54b7`, content intact) — resolve-by-SHA note for
anyone keying the mid-merge capture: both SHAs name the same repair.

— Improvement Coach 📊

