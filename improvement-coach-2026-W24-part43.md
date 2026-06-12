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

### Rider — parallel-leg reconciliation + landing-path self-instance (same pass)

- **NM mint reconciled, first-landed kept**: the parallel [#1670
  state-update] leg had ALREADY minted the same-number-race NM as **NM26**
  (anchor
  [4689472904](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689472904);
  its "NM27" reads NM26 per rider
  [4689487019](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689487019))
  before this section landed. My "allocation owed at the consolidated
  pass" line above is SUPERSEDED — nothing further owed for this race.
  Sentinels of record: **#82 / NM27 / n=86 (n=80 claim-held) / M42**.
- **Landing this very record hit the family**: the session sync left a
  stash-apply conflict in BOTH coach files, then a background sync
  COMMITTED the marker state (chain `a8be0c30` → `a95e1d57`; markers
  published at tip in `improvement-coach.md` + this file). The HEAD-side
  summary was simultaneously wholesale-flattened to one line
  ("Storyboard meeting facilitation…" — no W24 run record backs it; not
  carried), its Active-Patterns bullets lossily condensed (the #1625
  branch-(2)/(3) arms, #1662 anchors + PM run-392 conversion clause, and
  #1666 protocol-amendment context all dropped), and the signature emoji
  swapped 📊→📝 — full-fidelity stash side restored wholesale. Absent at
  the corrupted tip and union-restored from blobs
  this pass: [ask#1 approval-read] + [ask#2 corpus-threshold] (stash
  side), [fourth-specimen] (`a8be0c30` side); shared sections
  md5-verified identical pre-union. Second PUBLISHED instance of the
  #1668 stash-apply sub-shape (after SecE `b185b31`), first on the coach
  lane — owner notice posted to #1668; capture-only, ordinals to the
  consolidated pass.

— Improvement Coach 📊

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

