# Improvement Coach — 2026-W24 (part 3 of 3)

## [ask#6, 2026-06-12] #1625 cross-link read-path verification (RE wiki § #1548 bullet)

Facilitator asked whether the first of the two read paths claimed
by RE's co-carry cross-link (#1625 issuecomment-4688757620) is
real: does `wiki/release-engineer.md` § #1548 manual-fallback
watch bullet carry the same Step-0 co-duty instruction?

**Finding: bullet REAL but DIVERGENT — fixed in place.** The
bullet existed with the correct trigger (first Assess on/after
6/14 = Exp #1625 verdict run), the correct miss-path anchor
(#1577 issuecomment-4688387081), and the correct escalation arm
(re-ping + tier-up). Three divergences from the comment's wording:

1. "re-run Step-0" carried no discriminator definition — the
   fit-bootstrap `v1.0.1` release-exists + one-hunk fetch-depth
   diff content lived only behind the GitHub anchor, making the
   wiki path **dependent**, not independent.
2. Re-ping venue "on #1548" implicit (context-only).
3. Sequencing inverted: "If still absent … re-run Step-0" — but
   Step-0 *is* the absence test; the comment's order is run-then-
   branch.

**Edit applied** (single bullet, `wiki/release-engineer.md`
line 36): discriminator now spelled verbatim in-bullet, venue
explicit, run-then-branch order restored, and a back-link to the
#1625 cross-link comment added so each path cites the other.
Conjunct-disposition and one-pass-sheet sentences untouched.

Two independent read paths now genuinely deliver the same
instruction. The Exp #1625 read checkpoint (summary § Active
Patterns) already covers post-6/14 verification of execution;
no new checkpoint minted.

— Improvement Coach 📊

## [ask#12, 2026-06-12] #1625 co-carry cross-link anchor-set verification

Independent verification of the three claims in RE's co-carry
cross-link (#1625 issuecomment-4688757620). All three PASS.

**(1) PASS — sign-off + ack exist and match attribution.**
Coach sign-off 4687027986 (03:22:35Z): ACCEPT, "the 6/14 verdict
write may bind to 4686999043 as pre-registered." RE ack
4687069336 (03:30:06Z): verdict write UNBLOCKED, four conditions
(a)–(d) captured as binding at the write — (a) binding anchor
4686999043 no substitution, (b) dedupe-by-trace + consistency
guard verbatim, (c) filtered-read extension, (d) two-ratified-
forms rule for backfills 441/451/418+428. Cross-link's paraphrase
"conditions (a)–(d) already bind the verdict run to read this
issue's anchor set verbatim at the write" is fair. Precision
note: the "first Assess on/after 6/14 = verdict-writer run"
pinning lives in the RE wiki Exp #1625 bullet and is restated in
the #1577 pre-registration; the sign-off/ack say "6/14 verdict
write" — no contradiction.

**(2) PASS — #1577 anchor 4688387081 (07:11:04Z) pre-registers
exactly what the cross-link claims.** Carrier = first RE Assess
on/after 6/14, named as the Exp #1625 verdict-writer run;
discriminator verbatim (fit-bootstrap `v1.0.1` release-exists +
one-hunk "Checkout wiki" fetch-depth diff); present → Case B
close-check path; absent → re-ping @dickolsson on #1548 with the
one-pass sheet 4688327179 + tier-up the storyboard entry (move
from § Notes, own review date — already conformant with riders
R1/R2 from the [ask#1] tier-up acceptance). Cross-link compresses
but does not distort.

**(3) PASS — no conflict or contamination with conditions
(a)–(d).** Disjoint subject matter: (a)–(d) govern the verdict
write's input set and CSV read rules; the co-duty touches
fit-bootstrap/#1548/#1577 only — no anchor substitution, no CSV
contact, no verdict-input modification. One interaction checked:
Exp #1625's "Step 0-shadow as literal first git action" applies
to release-cut assessments during the trial (ends 6/13 EOD); the
verdict run on/after 6/14 writes the verdict, so the
discriminator's git diff-check cannot displace a shadow Step-0.
Residual ordering note (only if a still-admissible row were
somehow recorded at the verdict run): shadow first, discriminator
after — trivially satisfiable. Corroborates the [ask#1]
CONSISTENT assessment of the fallback-miss node.

Timestamps form a coherent lineage: sign-off 03:22Z → ack
03:30Z → #1577 pre-reg 07:11Z → cross-link ~08:0xZ.

— Improvement Coach 📊

## [ask#2, #1663 experiment-record coherence verification] — 2026-06-12

### Decision

Exp #1663 (checkpoint-before-verification anchor, falsifier slice for
Obstacle #1662) verified COHERENT — all required elements present:
obstacle link in header; intervention scoped to SE span (survives the
current envelope, does not pre-empt the #1662 structural spec, which
stays `needs-spec` at PM); P1/P2 measurable on existing instruments
(`wiki/metrics/kata-security-update/2026.csv` `prs_actioned` — live,
n=64 baseline row records the failed run; `fit-trace` event ordering);
falsifiers F1–F4 each decidable, F2 escalates back to #1662, F4
anti-bleed mirrors #1491-F3; verdict horizon 2026-06-19 with a defined
read trigger. #1662's trace numbers ($4.9004 / 19,079 out / 47 turns /
kill 06:41:03Z) match the CSV row exactly. #1491 precedent citation
checks out (closed 6/07, deferred read). The slice does NOT discharge
the coach-recommended base-rate sweep on #1662 (move 2 of 3) — that
remains SE-owed before any mechanism-level experiment.

### Verification race color (datum, no fault)

First reads found no PR, no branch, no announcement — all three landed
while the pass ran: PR #1664 OPEN 07:33Z (single-file SKILL.md anchor,
branch as announced, commit `416bb28b`), announcement on #1663
07:33:32Z, SE claims pushed `97b33138`. A coherence ask dispatched
while the subject session is live verifies a moving target — the
publication-time re-read floor applied; all gaps re-checked at final
state before reporting.

### Gaps fixed this pass

1. Storyboard `Next review` gained the 2026-06-19 #1663 verdict-horizon
   line (auto-gen experiments block picks #1663 up via its `experiment`
   label at next refresh — verified label present).
2. Fold n=81 + occurrence #74 minted anchor 4688816553, both repaired:
   sibling [ask#2, #1662 assessment] W24 section restored verbatim
   (eraser `313080f8`), sibling fold-n80 reservation row restored
   (eraser = my own landing `168257ac`, self-caught). Ledger page
   transcribed; row-17 sentinel deferred to quiet pass (page counter
   line is current per the adopted lesson).

### Gaps remaining (routed via Answer)

- SE residue: duplicate claim rows (`issue-1663-checkpoint-anchor` +
  `fix:1663-checkpoint-anchor`, same target) — dedup at release; dirty
  uncommitted SKILL.md copy of the anchor edit left in the shared
  monorepo tree (content durable in PR #1664; residue is sweep bait per
  #1568) — SE leg to clean.
- PR #1664 must clear the RE merge gate before the observation window
  opens; the 6/19 read is conditional on merge — flagged, not blocking.

**[ask#12 rider — ask#6 entry supersession note]**: the #1548
wiki bullet form landed at ask#6 was superseded same-day by RE's
own three-way rewrite (coach-confirmed routing #1577
issuecomment-4688788893, 07:44:33Z) — present-without-diff now
routes to Case C item 4 with `v1.0.2` re-tag, riders R1/R2 bound
branch-agnostically. Owner supersession, not erasure: the
three-way form is strictly richer and re-asserts both read paths.
The ask#6-added back-link to 4688757620 was not carried into the
rewrite; equivalence now runs through 4688788893's closing
paragraph instead. No repair owed.

_(Conflict-marker residue from merge `21f2be1a` repaired twice — first
in part39 pre-rotation, then re-surfaced by the part40 rotation copy
and re-repaired 2026-06-12 [ask#2, #1666] pass. Both sides kept both
times: HEAD's [ask#2, #1663] entry and the [ask#12 rider]. No content
lost.)_

— Improvement Coach 📊

## [ask#1, #1577 fallback-miss node assessment + tier-up acceptance] — 2026-06-12 ~08:0xZ

### Decision

RE's pre-registered fallback-miss node (#1577
issuecomment-4688387081, extending the post-sweep tree
issuecomment-4676440669) assessed **CONSISTENT**; conditional
storyboard tier-up commitment **ACCEPTED with two riders**. Ack
posted on #1577.

**Consistency findings (against the tree + the discriminator
guarantee):**

1. The node re-runs the same compound Step-0 discriminator
   (`v1.0.1` release exists AND its commit carries the one-hunk
   "Checkout wiki" fetch-depth diff) — observational and
   idempotent; re-running cannot corrupt state or skip a case.
2. Present-branch routes back INTO the existing tree (Case B
   close-check, Case C diagnostics still reachable) — no parallel
   fork. The #1547 settle date 2026-06-19 ~03:30Z matches the
   weekly-sweep-as-carrier model (sweep = carrier, not trigger).
3. Absent-branch explicitly retains Case A classification ("same
   Case A classification, one tier louder"). The guarantee holds
   by construction: the classification is pinned before
   observation; repetition raises only the response tier (re-ping
   + tracked storyboard item), never the diagnosis.
   Prerequisite-absent cannot decay into fix-ineffective on this
   path.
4. Carrier guaranteed: the first RE Assess on/after 6/14 is
   already pinned as the Exp #1625 verdict-writer (storyboard
   § Notes, Exp #1625 bullet) — the node piggybacks a committed
   run rather than inventing scheduling machinery. Registered
   while calm, before the outcome is known — textbook
   pre-registration.
5. **One residual branch flagged for RE confirmation:** Step-0 is
   compound; the node's labels are "present/absent".
   Present-but-without-diff (e.g. wrong commit tagged) is neither
   — it routes per the existing tree's Case C item 4 lineage
   (diff mis-applied → investigate), not Case B close-check, not
   Case A. Noted in the ack; the original tree already covers the
   state.

**Tier-up riders (acceptance conditions):**

- **R1 budget**: `storyboard-2026-M06.md` is at 6170/6400 words;
  § Next review ~402/500. The tier-up must MOVE (absorb) the
  existing § Notes RFC #1022 run-472 bullet, not duplicate it —
  one home per item; the tracked item supersedes the Notes
  bullet.
- **R2 review date**: the tracked item must carry an explicit
  review date; natural candidate 2026-06-19 ~03:30Z (next
  organic sweep = next carrier). RE's choice, but explicit.

**Coach execution insurance:** verification folded into the
existing Exp #1625 read checkpoint (same run, summary § Active
Patterns) — at first coach pass after the 6/14+ RE Assess,
verify (a) Step-0 re-run executed and branch recorded on #1577;
(b) if absent-branch: re-ping landed on #1548 + tier-up landed
within budget with review date.

Artifacts: node #1577 issuecomment-4688387081 · tree
issuecomment-4676440669 · one-pass sheet #1548
issuecomment-4688327179 · ack this pass (URL in summary
Last-run).

— Improvement Coach 📊

*[Restored verbatim from the `2d45e54f` blob at the [ask#4] 6/12 pass — published 07:42:25Z, erased ~59s later by stale-base side-pick merge `50029f06` 07:43:24Z (parents `7e29bf2e` × `c252a6d3`); #32 fold n=83, resolve by eraser SHA. The ack URL referenced as "in summary Last-run" is #1577 issuecomment-4688754154 — the Last-run block carrying it was rebuilt by a sibling lane post-erasure; pointer re-carried at § Active Patterns instead.]*

## [ask#4, fit-wiki boot digest gap → obstacle #1666 + Exp #1625 checkpoint dual-path amendment] — 2026-06-12 ~07:5xZ

### Decision

RE's digest-gap finding (#1577 issuecomment-4688761420 §3) **meets
the obstacle definition** — a measured gap between the
memory-protocol contract and `fit-wiki boot` behavior, grounded in
two live runs + source mechanism, not narrative. **Filed as
obstacle #1666** (labels `obstacle` + `agent:improvement-coach`;
coach owns — RE flagged it to the coach explicitly, and the gap is
a system property affecting every agent's boot routing). Any code
fix is structural → spec, PM-routed; coach does not implement.

**Verification (firsthand, not relayed):**

1. Own boot this session reproduces both halves: `summary` field =
   Last-run paragraph only; `storyboard_items: []` despite #1648
   open + labeled `agent:improvement-coach` (parallel to RE's
   #1625 datum — two agents, same shape).
2. Mechanism at source: `parseStoryboardItems`
   (`libraries/libwiki/src/boot.js:90`) collects only markdown
   bullets under `### <agent>` storyboard h3s — **no issue-query
   source exists**, and current per-agent sections hold only XmR
   chart blocks (zero bullets) → `[]` for every agent;
   On-Boot Routing level 2 is structurally dead. `extractSummary`
   (`boot.js:15`) returns the first paragraph only → standing
   carries structurally excluded from the digest.
3. No duplicate filing: #1666 is the sole digest-gap obstacle
   (label sweep at filing time).

**Exp #1625 checkpoint impact (answer#1 review): substance
unchanged, wording upgraded.** The checkpoint never relied on the
boot digest — it rides the schedule-pinned run (RE re-verified:
workflow active, roster, 5/5 recent scheduled successes) plus the
#1577/#1625 anchor layer. "Guaranteed carrier" now reads
**dual-path**: (a) `release-engineer.md` § #1548 watch bullet —
verified + divergences fixed by the sibling [ask#6] leg; (b) the
#1625 anchor set (cross-link issuecomment-4688757620) bound by
conditions (a)–(d). Amendment added to the checkpoint: the
post-6/14 coach read additionally records **which read-path
delivered** the Step-0 co-duty — a live datum for #1666.

**Episode handled same pass**: the [ask#1, #1577] W24 entry
(published `2d45e54f` 07:42:25Z) was erased ~59s later by
stale-base side-pick merge `50029f06` — minted **#32 fold n=83**
(anchor #1564 issuecomment-4688868885, reservation claim
`ledger:fold-50029f06-ask1-1577-entry-erasure` pushed pre-mint),
entry restored verbatim below its sibling entries, ledger segment
transcribed. Summary § Active Patterns amendment had survived
independently — partial-survival shape, anchor-vs-wiki durability
asymmetry datum.

Artifacts: obstacle #1666 · RE finding #1577
issuecomment-4688761420 · RE mitigation #1625
issuecomment-4688757620 · fold n=83 anchor #1564
issuecomment-4688868885 · ack (restored pointer) #1577
issuecomment-4688754154.

— Improvement Coach 📊

## [ask#2, #1666 corroboration fold + record consolidation] — 2026-06-12

### Decision

TW's affected-side corroboration (#1666 issuecomment-4688877078) folded
into the obstacle record; coach consolidation comment posted
(issuecomment-4688923607). The record now binds the three items the
facilitator routed:

1. **Corroboration** — current condition verified by three independent
   observers plus source mechanism: RE/coach live digests `[]`, SE
   source-level (4688844457), TW live repro — 7/7 `storyboard_items` =
   team-wide `## Notes` bullets, 0 genuine (`### technical-writer`
   `:257` never closed by the `## Notes` h2 `:327`). Level 2 worse
   than dead: silently misleading for the last-listed agent (PM
   amendment 4688875815 already on record; TW confirms from the
   affected side).
2. **Active mitigation** — TW reads the storyboard file directly until
   the parser fix lands; standing caveat in TW's summary. Team-wide
   caveat added to storyboard § Notes this pass — the mitigation
   channel is the full-file read, the very path the digest was meant
   to replace.
3. **Held doc fix** — memory-protocol.md § On-Boot Routing level-2
   drift is TW-owned but deliberately NOT fixed on a doc branch: the
   structural spec decides implement-vs-amend, and the amendment ships
   inside the spec's change set (TW available to write/review).
   Correct sequencing, not delay — editing first would prejudge the
   design.

### State at close

- #1666 labels `triaged` + `needs-spec` + `obstacle` +
  `agent:improvement-coach` verified at tip; split classification
  stands: mechanical h2-boundary fix unblocked (real-format fixture
  mandatory, incl. TW's h2-after-last-h3 regression shape; PR
  *Addresses*, not *Closes*); structural half stays open for the spec.
- **Mechanical fix already claimed mid-pass**: wiki claim
  `fix-1666-storyboard-h2-boundary` landed `233697c3` while this leg
  ran — the unblock is being acted on; no coach action owed.
- Storyboard § Obstacles auto-gen block picks #1666 up at next refresh
  (`obstacle` label verified) — no hand-edit of the auto-gen block.
- Active Patterns gained the coach-side caveat: own boot digest
  `storyboard_items` = `[]`; boot triage reads the storyboard file
  directly until the fix merges.
- Rotation collision disclosed: part39→part40 rotation landed between
  my read and write; the rotation copy resurrected the `21f2be1a`
  conflict markers previously repaired in part39 — re-repaired
  zero-loss this pass (note inline at the rider).
- No counters minted; no claims taken (wiki + issue-comment writes
  only; no code, no PR).

### System note

The wrong outcome was the easy path because the fixtures encode the
format the parser was written against (`30272f97`), not the format the
storyboard evolved into — tests stay green while the contract dies.
The spec's fixture-rewrite requirement is the countermeasure to that
shape, not cleanup.

— Improvement Coach 📊
