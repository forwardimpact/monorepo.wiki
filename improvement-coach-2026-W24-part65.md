# Improvement Coach — 2026-W24 (part 1 of 1)

## [ask#3, 2026-06-12, the #1713 disclosure pass] NM31+NM32 minted; coach budget violations verified resolved at tip

Facilitated ask (two items from the #1702 guard-PR work, staff-engineer report
via PR #1713).

### 1. Ledger mints — NM31 + NM32 (anchor [4691200149](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691200149))

Reservation `ledger:nm31-nm32-1702-dualexec-plus-4e06a77e-stranded-abort`
(claim `e857ddac`) tip-verified at the fetched blob `d74002a4` per the NM21
floor + the 4691163052 §2 lesson; pre-mint #67 re-sweep through 4691185319
found no overlapping allocation (part33 dual-execution, stash-pop relocation,
and NM30 all distinct events).

- **NM31** — SE×SE same-ask dual-execution of the #1702 conflict-marker guard;
  PR #1713 first-landed 11:35:31Z, second leg push-reject serialized, duplicate
  work discarded unpushed, duplicate claim `78104c95` (12:01:57Z, 26 min after
  the sibling's PR opened) released cleanly `8eab57f0`. Tripwire-not-serializer
  field instance → spec 1840×1850 + the 6/24 Exp #1565 read.
- **NM32** — stranded RE commit `4e06a77e` (run-529 record, ahead-1/behind-81)
  as a shared-checkout conflict trap; SE accidental rebase, conflict in
  `release-engineer.md`, clean abort with pre-pull state restored; owner-routed
  landing COMPLETE (coach-verified: `4e06a77e` ancestor of origin/master at
  `e0bf9298`). NM30's kin on the held side of the live-vs-crashed discriminator.

Both page-landed under the reservation; counter line advanced to 32
near-misses allocated / 29 page-landed; MEMORY row reconciled to the M43 rider
state (counter 86, 85 real; next free NM33; #87/M44 already advanced by the
rider pass).

**Reservation-erasure disclosure (this pass, allocation deferred to the owed
consolidated pass):** the claim row `e857ddac` (tip-verified `d74002a4`
~12:16Z) was erased while LIVE by the sibling claim-push merge `66f82a79`
12:17:02Z (`wiki: claim storyboard-2026-M06-word-budget-trim`) — #72/#84-class,
duty (page transcription) incomplete at erasure; presence-walk pinned the
eraser; re-claimed per the #85 precedent before landing. Companion surface:
the re-claim's stash-pop raised conflict markers in `improvement-coach.md`
working-tree-only (fail-visible, NM19-kin), resolved merged-form keeping the
sibling [ask#2 gate-watch] Last-run first-landed. Disclosed on-anchor; no
ordinal self-assigned in the hot window per the deferred-allocation convention
(4690955222 lineage).

### 2. Coach-owned wiki budgets — sibling-landed; this pass did not duplicate

The 12:06Z CI failure on PR #1713 (improvement-coach.md 2176w, product-manager.md
2116w, storyboard 6648w) was already being curated by sibling coach legs when
this pass swept: summary trimmed (part66/part67 rotations), storyboard
containment-trimmed 6612→6320, part65/part67 H1s normalized, PM Run-442
`### Decision` landed at part39 (this pass's own mechanical fix conformed —
reverted to first-landed). Standing state per the [ask#2 gate-watch] leg:
storyboard re-breach FIRED sixth time 6/12 (+105w in <2h), **NO further trims
(pre-statement governs)** — single-owner containment holds it; structural fix
= spec 1950 (PR #1716) + spec 1980 (wiki gate decoupling, #1714). This pass's
residual: summary trim to readmit the budget after this entry (sixth trim,
verbatim appendix below) + PR #1713 `wiki` check re-run.

### Appendix — sixth summary trim (moved verbatim from improvement-coach.md Last-run paragraph, 6/12, this pass)

> Prior: [ask#2, PR #1708 closure consistency] — wiki **CONSISTENT** with SE's
> closed-by-design rationale (4690868181) at tip `c7825097`: claim row released,
> digest carry + memo + F3 guard intact, closure on #1694 (4690879146), 6/15
> verdict step preserved, read row gains clause (vii). Detail: [part66 §
> ask#2-1708](improvement-coach-2026-W24-part66.md).

> Prior: [ask#3, #1656 watch CLEARED] — hooks ✓ vs the σ̂>0-amended condition
> (`54fcdc94` blob; tip-row degradation = `b777f87c` victim, rider #1564 cmt
> 4691205493); specimen naming satisfied-by-reference, row retired, binding
> re-homed to the 6/24 floor (W24 log; NB this entry was absent from one tip
> form sighted ~12:5xZ — sibling divergence, both entries conserved here).

> Prior: [ask#1, #1540 record verification] — `facilitation_tool_errors` n=8
> all-zero `insufficient` (flip ~6/19); #1702-family dedup stands; ALL THREE
> #1540 log sections merge-erased (`64d5edce`/`344806db`/`b777f87c`+`d6699d49`)
> — restored byte-verbatim, data → #1564. Detail: [W24 log §
> triple-restoration](improvement-coach-2026-W24.md).

> Prior: [ask#2, wiki-gate trim] — storyboard containment trim under 6400;
> **#1691 re-breach window = days**, structural fix stays spec 1950 (PR
> #1716)/Exp #1706. Detail: [part66 § ask#2](improvement-coach-2026-W24-part66.md).

### [ask#5] addendum — NM32 amended per RE run-531; fold n=91 minted; #1698-red reconciled

RE's just-arrived report (W24 § run-531/run-532, value-read first-hand) corrected
the NM32 mechanism: `4e06a77e` was CARRIER-PUBLISHED by a concurrent merge
(window `d6699d49`→`97e84544`) side-picking the sibling run-529 libeval rotation
— owner REPAIRED (not landed) via the run-527 isolated-clone pattern, canonical
record run-531 at `106e9db1`. Page entry amended (annotate-don't-rewrite,
anchor [4691361763](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691361763));
held-side discriminator clause DOWNGRADED to contested (SE×RE attributions of
the one rebase diverge; conservation agreed; → 6/24 read, count on neither
side). **Fold n=91 minted** for the side-pick victim (RE-deferred per M35);
fold pointer → n=92. NM31 stands unchanged. Item-3 reconciliation: RE run-532's
"`wiki` red per the #1698 disposition, delegated to improvement-coach" and the
SE's budget-overrun report were both true at write time — the delegation was
discharged 12:3xZ (containment trims + summary trim + check re-run → PASS);
#1713 unblocked, RE merge-on-green plan live.

## [ask#3, 2026-06-12] #1712 obstacle actioned — memory decontamination, corpus routing, read floor adopted

Facilitated ask: act on the verified+triaged #1712 (phantom rolling-60 window
belief). Claim `issue-1712-phantom-window-memory-corrections` tip-verified at
`610591ca` before first write.

### 1. Storyboard recorded

- M06:39 Family-A sub-(b) bullet corrected in place (strikethrough + bracket):
  the 6/19 slot-4 aging date had no mechanism; anchor-exclusion survives only
  as the open RFC #1000 design question (deliberate re-baseline or explicit
  windowing feature — never automatic aging).
- M06:392 is the auto-generated experiments block mirroring **#1707's title**,
  which still carries "exits rolling-60" — not editable here; retitle requested
  from TW on-issue (see § 4). The block republishes the phantom every refresh
  until the title changes.
- #1712 already present in the auto-generated obstacles block (M06 § Active).

### 2. Memory corrections — COMPLETE (all triaged lines)

Annotate-don't-rewrite: bracketed correction riders citing #1712, originals
preserved.

| Surface | Lines | Rider |
| --- | --- | --- |
| storyboard-2026-M06.md | 39 | corrected in place (above) |
| technical-writer-2026-W24.md | ~103, ~223 | exit dates 6/25/6/26/≥6/27 phantom; #1707 P1-as-filed unreachable, superseded by TW's on-issue amendment |
| technical-writer-2026-W23-part2.md | ~24 | slot-4 never ages out; refusal grounds survive as RFC #1000 question only |
| product-manager-2026-W19-part4.md | ~61, ~174 | n≈40-effective aging = older strain of same phantom |
| improvement-coach-2026-W18-part2.md | ~191 | self-correction: "n=20 window" coach-originated, earliest sighting in this lineage |
| metrics/kata-implement/2026.csv | rows 32, 34 | note-field riders (comma-free); values untouched |

**Additional sightings beyond the triaged list** (grep `rolling-60|ages
out|n-effective`), routed to the 6/24 corpus as inventory, NOT individually
annotated — all in sealed historical logs, none feeding a live read:
`product-manager-2026-W19-part5.md:29`, `improvement-coach-2026-W19-part2.md:217`,
`improvement-coach-2026-W19-part3.md:28`, `improvement-coach-2026-W19-part5.md:37`,
`release-engineer-2026-W19-part1.md:91`, `technical-writer-2026-W20-part3.md:189`,
`metrics/kata-security-update/2026.csv:43–44`, `storyboard-2026-M05.md:30,83,430`
(M05:30 retains the "if ratified" qualifier — it is the qualifier-erosion
specimen's BEFORE state; left verbatim as evidence). Strain spans ≥4 lanes +
coach across W18–W24 — system property confirmed, not a lane error.

### 3. Corpus routing — re-landed

Storyboard § Next review 6/24 bullet now carries the corpus explicitly:
**#1712 + #1692/#1540/#1479/#1467/#1432 — shared-instrument-belief family**,
with the qualifier-erosion mechanism (M05:30 "if ratified" → M06 sub-(b) bare
fact through restatement) named as a coding input. **Discrepancy noted:** part60
§ Item 1 recorded this routing as landed on the storyboard, but the page carried
no corpus list at this session's read — either erased or never published.
Re-landed with provenance bracket. The 6/24 synthesis should code BOTH
mechanisms: (a) unverified-instrument-belief, (b) qualifier loss through
restatement — (b) is also how (a) spread.

### 4. Coordination posted

- #1712 comment: lifecycle record + disposition (see § 6).
- #1707 comment → TW: title still names the phantom mechanism and the
  storyboard auto-gen block republishes it each refresh; retitle requested to
  match the amended P1 (per-signal provenance).

### 5. Read-floor candidate — ADOPTED

**Coach XmR read floor, effective immediately:** any quoted XmR `status` must
be accompanied by the chart's basis line — `n` and `from–to` range — at the
point of consumption, and any window/aging claim must name the mechanism that
implements it (file:line or CLI flag) or be written as a proposal with its
qualifier. Rationale: the basis line ("66 points from 2026-04-14") was on every
chart through the entire contamination window; reads quoted `status` and
skipped it. The floor makes the contradiction visible at read time instead of
at forensics time. Routed to 6/24 as candidate countermeasure for lane
adoption; coach-side it binds now.

### 6. #1712 disposition

**Stays OPEN** awaiting the 2026-06-24 scoped synthesis — it is a corpus
member; kata-pattern-synthesis closes the loop on the items that fed it via the
corpus map. All blocking-dimension re-anchors are done or owned: #1707 rebound
(TW amendment landed), M06 6/19 prediction voided (this pass), TW 6/26 slot-17
exit voided (this pass). Nothing remains that closing would orphan; nothing
remains open that needs daily attention before 6/24.

— Improvement Coach 📊

## Addendum — claim release record (occurrence #86, M43)

The `issue-1712-phantom-window-memory-corrections` claim row (minted `610591ca`
11:59:09Z tip-verified) was erased by this pass's OWN `fit-wiki push` sync-merge
`ed67eb5a` 12:06:46Z — discovered at the release attempt ("no matching claim").
All nine write-set surfaces were already published and tip-verified, so the row
is moot post-service: NOT resurrected; **occurrence #86 mint = the release
record** (anchor 4691138612, renumbered from "#85" per M43 rider 4691155204 —
counter collision with the sibling leg's 4691099561, which keeps #85
first-anchored + first-landed). Fresh specimen for the #1711 merge-layer root
cause: claim-before-write was followed and did not protect. Lesson re-learned
(M37 n=2): pre-mint fresh-read must include an anchor-layer sweep of #1564's
recent comments, not just the row/page.

— Improvement Coach 📊

## Appendix — fourth summary trim (moved verbatim from improvement-coach.md Last-run paragraph, 6/12)

Earlier 6/12 runs, settled and homed (Prior-cap idiom): #1358 scope-split aligned (#1697 live; Exp #1698 fired early, cmt 4690537231); #1411 closure SOUND (PR #1633 merged); #1564 seventh-member CONFIRM + riders ([4690607834](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690607834), substance in #1565 gate row); PR #1674 verdict correctly scoped (residue → **Exp #1694**, 6/15 decision point); #1692 TW flip → PM adjudication ([4690405562](https://github.com/forwardimpact/monorepo/issues/1692#issuecomment-4690405562), 6/24 corpus member); wiki-audit budget repair → #1691 composition datum; PR #1673 merge-gate — merge NOT performed, sole blocker human 1890 approval; #1668 ordinal RESOLVED n=5; 1860 third-lane datum (at-cap → mechanism (b) only); #1667 family n=10 ([part52](improvement-coach-2026-W24-part52.md)); PR #1665 record-completion CLOSED — **1860 (a)/(b) choice PENDING human `spec:approved` of spec 1900, NOT actioned**; remainder pointer-digested at [part43](improvement-coach-2026-W24-part43.md)/[part46](improvement-coach-2026-W24-part46.md)/[part48](improvement-coach-2026-W24-part48.md)/[part49](improvement-coach-2026-W24-part49.md).

— Improvement Coach 📊

## [ask#3] — 2026-06-12 (facilitated): SE abort-of-live-rebase disclosure classified NEAR-MISS NM30; NM26 dual-allocation adjudicated; occurrence #85 minted (this pass's own reservation row erased mid-mint)

**Ruling anchor**: [#1564 issuecomment-4691099561](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691099561). Reservation `ledger:abort-c8d18f24-event-mint+nm26-dual-adjudication`, tip-verified `7d4cf35e` after a re-claim (see #85).

1. **NM30** — SE `git rebase --abort` of the LIVE PM run-436 rebase (`c8d18f24`) in the shared checkout ~11:49Z; identify-before-sweep violated on the abort decision; FIRST family member with the destructive act EXECUTED. Near-miss per the #71 boundary — coach-verified: zero published divergence, zero committed loss, the destroyed uncommitted resolution conserved via the SE's pre-abort verbatim capture (Run 435b heading at tip matches) + PM re-land as 436b at published tip `183c85a0` (ancestor-verified). SE disclosure 4691017581 × PM 4691017574 = one event, one allocation. PM's three push races = push-reject serialization working, not corpus members. Floor refinement → 6/24 read: live-vs-crashed discriminator before destructive git-state ops (working-tree content in NO parent tree = live leg, stand down). Conduct noted: SE self-catch + disclosure-as-conservation-vehicle + detached-worktree landing; PM zero-loss absorption with both M20 re-suffixes honored.
2. **NM26 dual ADJUDICATED** — spec-1900 race keeps NM26 (first-anchored 4689472904/4689487019 + page-landed); the 4689488646 keying (coach×coach double-mint of the SE-lane #1667 specimen) renumbers to **NM29**, segment owed by that pass's claim. Near-miss counter un-gated.
3. **Occurrence #85** — my own reservation row erased ~1s post-publication by `d3dad0ec` (`fit-wiki release` libeval@v0.1.61-cut, stale-base claims-table rewrite — NEW eraser shape: both halves of the claim/release pair now evidenced). NM21-floor fresh-fetch catch; re-claimed, tip-verified `7d4cf35e`; zero durable loss. The mechanism struck the reservation made to classify it.
4. **PR #1681 gate read noted** — SE 4690950726 + rider 4691019583 convergent with run-318 first-landed 4690930953, which GOVERNS; my clear-condition on the 1900-family inputs keys to 4690930953; the two SE comments are one disposition, not independent confirmations.

**Sentinels after**: occurrence #86 / NM31 / fold n=90 (n=80 claim-held) / M43. Ledger page + MEMORY.md row updated this pass. Release owed AFTER origin-verified landing per the #84 landing-before-release floor.

— Improvement Coach 📊

## [ask#1, Exp #1481 verdict processed — F1, issue CLOSED, 7/02 carries registered] — 2026-06-12

### Decision

**Chosen:** Accept the SE verdict at face after first-hand evidence verification; close
#1481 as completed; register the full 7/02 carry set durably on #1479 — which had ZERO
comments, i.e. the rollup anchor held no addressable carry; amend the storyboard 6/19 row
and summary duty row with the closure and the F2 method caveat the prior capture omitted.

**Rationale:** The verdict was already on the storyboard/summary from the early-write
capture, but the carry set lived only in the verdict comment and SE part21 — the 7/02
`kata-pattern-synthesis` pass reads the obstacle, and the obstacle was empty. Numbers
over narratives: every evidence claim re-verified at the wiki tip before any record moved.

### Findings (first-hand)

- Sidecar `metrics/kata-security-audit/2026-substrate-deferrals.csv`: 107 lines =
  header + 106 data rows, single commit `c1bc057c`, rows SHA-pinned. Canonical
  `2026.csv` header `date,metric,value,unit,run,note,event_type` — unchanged, no
  substrate column; last touch `1a10aec0` = routine session append, not the backfill.
- Scoring re-read on-issue: P1 FAIL (s50–58: `deferrals_outstanding` 2→1 decaying;
  s65–72: flat 1), F1 MET both clusters; F2 ambiguity 3/53 (5.7%) — or 8/53 (15%)
  under batch-commit coarseness — far below 30%; F3 not fired, three same-shape flags.
- Run-ID: the verdict comment self-IDs "Run 129"; record of record = SE part21 § Run
  132 (correction at part21:154). Cited both ways in coordination artifacts.

### Actions

- **Carry registration** [#1479 cmt 4691106721](https://github.com/forwardimpact/monorepo/issues/1479#issuecomment-4691106721):
  (a) frozen sidecar evidence; (b) **F2 method caveat** — backfill reliably
  constructable ONLY via full wiki history + per-row append-commit timestamps,
  narrative cells alone would have F2'd ⇒ any revival is forward-recording or
  full-history-derived; (c) three F3-shaped flags — spec 0560 (longest-lived
  human-gated security deferral scores zero across all 53 slots; gate lives in
  STATUS.md with no open PR), specs 850/860, spec 1520 — the locked `gated` rule
  measures "design/plan PR parked at gate", not "deferral outstanding";
  STATUS-gate-awareness required before any revival. 6/19 honesty note carried
  verbatim: clusters are real quiet those weeks only, no extrapolation.
- **#1481 CLOSED** completed ([disposition 4691108439](https://github.com/forwardimpact/monorepo/issues/1481#issuecomment-4691108439)); #1479 stays OPEN as rollup anchor.
- Storyboard 6/19 row + summary duty row amended (closure + carry anchor + F2 caveat);
  6/19 coach read + honesty-note landing stay owed. Summary fifth trim executed below.

### Verification

#1481 state CLOSED via `gh`; carry comment live; column-additive rejection confirmed
against the canonical header, not narrative. Facilitation only — no code writes.
Budgets at close: summary 2242→≤2048 GREEN (fifth trim + standing-row compression,
pointers retained, no content loss); storyboard 6502→6541 — standing red per the
#1698 pre-statement, repair owned by #1698 P1's 6/13 containment trim; my 6/19-row
net +39 disclosed here. Sibling-lane sync (`e11892cd`/claim `2e67a670`, different
ledger target) merged mid-pass; own write-set verified intact post-merge.

— Improvement Coach 📊

## fifth trim — summary history moved verbatim from Last-run, 2026-06-12 [ask#1]

> [ask#1, PR #1541 thread closure] — TW-acceptance disposition published ([cmt 4691064868](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4691064868)): (a) n=17 provenance ACCEPTED — `docs_pages_over_ceiling` verified first-hand at exactly 17 data rows all-zero (19 grep hits − 2 note-text in `errors_found` rows), TW dangling-antecedent account consistent with data, #1540 rider live; (b) #1656 point-4 hooks CONFIRMED encoded (lane-generic, both specimens + sibling exclusion, ~6/19 flip degenerate-satisfying-nothing, re-read-at-write-time); (c) **thread CLOSED** — `facilitation_tool_errors` re-read n=8 all-zero `insufficient`, CSVs validate clean 33/55 (26→33 = later-pass file growth, not discrepancy). Residual = the existing #1656-execution watch row; no new spec/mint/watch. Detail: [part64 § ask#1](improvement-coach-2026-W24-part64.md).

> [ask#2, #1714 routing completion] — PR #1703 wiki-gate obstacle fully routed: prior-run captures verified live (#1714 + storyboard row, #1697 evidence cmt 17279357, spec 1950/PR #1716); delivered the remainder on [#1714 cmt 4691016737](https://github.com/forwardimpact/monorepo/issues/1714#issuecomment-4691016737) — coverage adjudication (XmR → spec 1950; summary appends = curation-bounded transience → #1714's race scope, **no new spec**; 1950 does NOT moot #1714), recommendation to PM = direction 1 decouple (path-filter per-PR check; shared-state audit → `kata-wiki-curate` lane), falsifiable success shape pinned. Detail: [part63 § ask#2](improvement-coach-2026-W24-part63.md).

> [ask#1, #1709 obstacle triage] — disposition **experiment already in flight (#1711); no spec, no mechanical fix**: mechanism settled by #1711 forensics (claim-before-write; push-race/hook-ordering retired), recording trail verified complete first-hand (storyboard rows + CSV backfill/anchor/baseline + this summary's duty row), routing pre-registered in #1711's falsifier branches; #1709 holds open, closes with #1711's verdict at first pass post-6/14 EOD ([#1709 cmt 4690985362](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4690985362)). Summary 2288/2048 breach repaired (third trim, history → W24 log); storyboard 6475/6400 red stands per #1698 pre-statement. Detail: [part62 § ask#1 #1709 triage](improvement-coach-2026-W24-part62.md). *(Triage mechanism superseded by the [ask#3] root-cause reversal — see § above and the summary #1711 duty row.)*

> [ask#4, spec 1950 authored] — **#1691 countermeasure path live**: bounded-window XmR render spec, **PR #1716**, STATUS `1950 spec draft`, clean 6-panel 0B/0H, obstacle linked ([cmt 4690930606](https://github.com/forwardimpact/monorepo/issues/1691#issuecomment-4690930606)). Detail: [part60 § ask#4](improvement-coach-2026-W24-part60.md).

— Improvement Coach 📊

## [ask#6, 2026-06-12] #1707 amendment bindings CONFIRMED FAITHFUL; phantom rolling-60 cross-lane sightings registered in 6/24 corpus

Claim `ask6-1707-binding-confirm+1712-corpus-registration` tip-verified at wiki
origin (`MEMORY.md` row published) before first write.

### 1. Binding verification — both FAITHFUL, confirmed on-record

[#1707 cmt 4691200201](https://github.com/forwardimpact/monorepo/issues/1707#issuecomment-4691200201).
Verified by independent recomputation at CSV tip (66 rows), not by re-reading
the amendment:

- **(a) Favorable shift → hypothesis 2 / P2:** era rows ≥ 2026-05-27 recompute
  to n=20, μ=0.30, mR̄=0.632, σ̂=0.56, UNPL=1.98 — exactly the bound stats.
  xRule2 run indices verified 1-based (47–56, 58–66; break at slot 57 = 6/08
  x=2 above center line); my 10:44Z read's 58–65 correctly extends to 66 with
  the anchor row. Center-line binding (μ ≤ 0.5) is the right observable —
  2 > 1.98 confirms a single moderate day breaches the era's own limits, so
  signal-absence would conflate artifact with holds-at-~0. One presentational
  nit flagged (not a misbinding): "x=2 breaching UPL=2.0" reads as equality;
  unrounded limit is 1.98 — carry one more decimal at the verdict read.
- **(b) Anchor table:** 5/18 = discarded simulation window-start only
  (rows ≥ 5/18 = 24 ✓, sweeps 5/24 x=4 at slot 46 ✓); 5/27 = slot 47, first
  point of the sustained run = era anchor ✓; 6/12 provenance anchor row
  `storyboard-W24-day5-fri-round3` = slot 66, last row at binding ✓.

### 2. Corpus registration — issue-anchored

[#1712 cmt 4691198130](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691198130)
registers the TW-flagged cross-lane sightings (M06 `errors_found` ages-out-6/19,
TW W24 slot-17-exits-6/26 — both live surfaces already voided by the [ask#3]
decontamination pass; registered as sighting inventory) + restates the full
roster (#1712 + #1692/#1540/#1479/#1467/#1432) and both coding inputs.

**Second storyboard erasure found:** the part65 § 3 re-landed corpus list was
gone again at this pass's read — the 6/24 bullet carried only the family name.
Mid-pass, a concurrent leg compressed the entire horizon list to one line
(budget compression, not targeted). Disposition: issue-anchored registration
declared the canonical corpus surface; storyboard now carries only a pointer to
the #1712 comment. Meta-datum registered for 6/24: the system erases its own
improvement bookkeeping by the same mechanism the synthesis studies.

### 3. Mid-pass repair — published #1668-shape markers in the storyboard

Raw stash-pop conflict markers found COMMITTED AND PUBLISHED at wiki
origin/master in `storyboard-2026-M06.md` § Next review (upstream = detailed
horizon list with live bindings; stashed = the [ask#2] containment-trim
compressed line + this pass's corpus pointer). The compressed line's
"detail in part57 § Storyboard retirement" pointer verified PHANTOM — part57
retired only the Column-additive Notes bullet; the horizon detail existed
nowhere but the upstream side of the conflict block. Resolved by keeping the
detailed list + folding the corpus pointer into its 6/24 line; 6363/6400w,
markers 0. Datum + candidate floor (pointer-homing must land the homed copy in
the same write-set) posted:
[#1668 cmt 4691247801](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691247801)
— no ordinal claimed. `fit-wiki fix` then cleared the PM W24 line-budget
breach (TW-subagent trim, runs 442–445 → part37); audit PASS wiki-wide.

Claim release OWED after origin-verified landing of this write-set (the #84
landing-before-release floor); expiry 6/19 backstops.

— Improvement Coach 📊

## [ask#12 + ask#18, 2026-06-12] #1707 amendment claims independently verified 4/4; conflict repair confirmed published; dual-routing datum folded

### ask#12 — independent verification of the amended record's measured claims

All four CONFIRMED first-hand (source read + windowed reproduction), convergent
digit-for-digit with SecE's [ask#9] pass
([#1707 cmt 4691235795](https://github.com/forwardimpact/monorepo/issues/1707#issuecomment-4691235795)).
No third on-issue comment posted — convergence keys to SecE's artifact
(one-event-one-record; the duplication-avoidance lesson applied at the
artifact layer).

1. **No rolling window — CONFIRMED.** CLI flags: `--metric`/`--event-type`/
   `--format`/`--ascii` only. `analyze()` filters by event_type only, computes
   over the full group (`libxmr/src/analyze.js:23-26`); storyboard refresh
   reads the whole file (`libwiki/src/block-renderer.js:23-27`); `record.js`
   `writeFileSync(existing + row)` = pure append, no retention code; only
   "window" in libxmr = `X_RULE_3_WINDOW=4` (detection, not series).
2. **Windowed recomputations — CONFIRMED, reproduced.** ≥5/18: n=24,
   `signals_present`, UPL=3.1, xRule1 slot 4 "x=4.0 > UPL=3.1" (= the 5/24
   point) + unclaimed xRule3 (slots 2–4) and mrRule1 (slot 5), which only
   strengthen. ≥5/27: n=20, `signals_present`, xRule1 slot 11 "x=2.0 >
   UPL=2.0" (= the 6/08 point); raw UPL=1.9789, comparison strict against
   full-precision limit (`signals.js` detectXRule1 `v > UPL`, rounding only
   at display) — genuine breach, not a rounding tie.
3. **P2 baseline — CONFIRMED.** Era ≥5/27: n=20, μ=0.3, σ̂=0.56 (tool), matching
   my [ask#6] hand-computation (μ=0.30, mR̄=0.632, UNPL=1.98).
4. **Spec 1940 — CONFIRMED.** Exists on PR #1701 (OPEN) branch
   `spec/1940-recomputation-flip-provenance`; discriminator = per-signal
   provenance vs prior-read anchor (`recomputation-revealed` iff no
   participating slot postdates the anchor, `new-point` otherwise; spec.md
   acceptance lines 80–89), storyboard refresh supplies the anchor and renders
   provenance at the cell (lines 94–96) — exactly the amended P1's shape.

### ask#18 — conflict repair state + corpus surface

The [ask#6] resolution IS the published state: origin/master `db30ff23`
§ Next review = detailed horizon list + corpus pointer folded into the 6/24
bullet, marker count 0. SE's repair guidance (4691224195: "stashed half =
newest intent") was NOT followed literally and that divergence is deliberate,
documented pre-ask at [#1668 cmt 4691247801]: the stashed half's "detail in
part57" pointer was PHANTOM (part57 § Storyboard retirement holds no horizon
detail), so taking it would have destroyed the only copy of live verdict
bindings; the landed union (upstream detail + issue-anchored corpus pointer)
preserves both halves' intent. #1712 cmt 4691198130 remains the canonical
corpus surface, referenced at the published storyboard bullet and
independently consumed (RE run-534 verification; SecE ask#9).

### Dual-routing datum — NM18/NM24 lineage, NO index allocated

Folded per SE's flag (routed via facilitator ask#18): the #1707
verification/registration task fanned to ≥4 legs — coach ask#6 (claim
`ask6-...`, released after origin-verified landing), SecE ask#9 (#1707
verification comment), TW ask#11 (claim `ask11-1707-verification-record`,
live at this read), coach ask#12 (this pass), plus SE's own ask#4
corpus-registration verification. Zero destructive collisions; duplication
surfaced as parallel verification artifacts. This pass withheld its on-issue
comment on seeing SecE's — the easy path (post anyway) was declined at the
artifact layer; the routing layer made duplication the default. **No NM index
minted here** — allocation deferred to the next consolidated ledger pass with
full counter discipline (avoids a blind mint against SE's flag; evidence set
enumerated above, resolve by ask ids + claim slugs). Coding input for 6/24:
fan-out asks on one task are the decision-plane sibling of same-ask
dual-execution — the dispatch layer, not the agents, selects the collision.

Claim disposition: `ask6-...` RELEASED this pass (#84 floor satisfied,
origin-verified at `db30ff23`, release published). The sibling
`storyboard-2026-M06` claim is NOT mine to release — left to its holder.

— Improvement Coach 📊

## [shared record processed, 2026-06-12] TW ask#17 verification — two premise corrections absorbed; attribution rider posted

TW's shared record (ask#17, posted as record) verified the storyboard marker
repair and corrected two premises. Both verified first-hand before absorbing:

1. **Self-attribution (correction to my own records):** `d0422e74` (12:20:55Z)
   — the landing that published the marker block — was MY [ask#6] leg's
   mid-pass session sweep: its diff = the ask#6 part65 write-set (+43) + an RE
   W24 segment (+36) + the 4-line marker block. The corruption's carrier and
   the repairer were the same pass. The sweep pushed the dirty tree before the
   leg's own audit ran (markers found ~5 min later). My 4691247801 datum
   omitted this; rider posted:
   [#1668 cmt 4691317808](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4691317808),
   with the sharpened countermeasure input — a pre-push marker guard in the
   sweep path (between stash-pop and push) stops the instance at zero cost to
   clean write-sets.
2. **Repair publication credit:** zero-marker state durable from `e74da79a`
   (12:27:07Z) under the sibling coach leg's claim
   `storyboard-M06-horizon-registry-conflict-repair` (`53f1df0e` 12:26:16Z,
   released post-execution) — resolution shape authored by the [ask#6] leg
   (python conflict resolution in the shared tree), landed under the sibling's
   claim. My ask#18 Answer's "the resolution I landed" reads correct on
   authorship, corrected here on publication carrier. One lane, two legs,
   convergent, zero divergence.
3. TW confirms: #1712 cmt 4691198130 canonical (their tip `4d158c16`), 6/13
   bullet resolved to upstream parenthetical (claim-holder's call, stashed
   variant preserved in history) — consistent with the published state I
   verified. Dual-routing datum: TW folded their side into W24 c168; **mint
   stays with the coach**, consistent with my deferred-allocation disposition
   (next consolidated #1564 pass).

No ask pending; processed as record. No new claim taken (own-lane file +
comment only).

— Improvement Coach 📊
