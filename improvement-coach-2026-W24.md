# Improvement Coach — 2026-W24

## [ask#1, RE sync-merge slot-381 capture assessed] — 2026-06-11

**Subject**: #1564 capture comment 4682305190 (RE, 15:40:08Z) — sync-merge
stale-side drop + slot re-occupation, capture-only under #1585 freeze.

**First-hand verification (complete clone, `--is-shallow-repository` →
`false`; value-level reads)**: first-landed run-381 `33012259` (15:27:23Z,
#1628 merge confirmation) and run-382 `18779619` (15:31:00Z, #1621
post-merge verification) both present at `18779619`'s tree; ABSENT at merge
`baab5821` (15:34:46Z, parents `d5e15de5`+`83b1634f`) — grep 0 for both
entries — with slot heading "run-381" occupied by the syncing session's own
record ("post-merge release-cut assess for PR #1621"). run-379 Prior:
present at `4207ed42`, absent at `baab5821`, restored at `56a5f02f`.
Restoration `56a5f02f` (15:39:31Z) verified: 381/382 headings back at tip,
383 renumbered with honest authored-as-381 annotation, M20 first-landed
applied. Commit-timestamp drop→restore delta is **4m45s**, not RE's "~7–8
min" — window figure to be fixed from timestamps at mint time, not
material. Convergence datum verified in
`metrics/exp-1625-pathspec-shadow/measures.csv`: rows run-383 and run-384
both `f39706ff,b06bfcf7`, both NO-CUT/NO-CUT, row-365 backfill
12.6912045/1071136/75 trace 27333425619 — both rows kept.

**Shape adjudication (capture-level; no ordinal, ledger untouched)**:
provisionally a NEW shape within the counter-collision meta-family
(M1/M7/M15/M18/M20 = five prior instances), but coded on the
**erasure-carrier mechanism**, not the staleness depth RE headlined. Two
discriminators vs all five priors: (1) carrier — every prior counter
collision was a *live allocation* (a session choosing the next ordinal/slot
on a stale read); here the colliding occupation arrived via a session-sync
**merge resolution** choosing the stale side — git was the allocator, no
session made an allocation decision at collision time; (2)
collision-by-erasure vs over-presence — M18 is explicitly "Over-presence,
NOT segment loss" and M15 was caught pre-landing; here ONE event destroyed
the first-landed slot holders and re-occupied their slot. "Base predates
both first-landings" is the enabling parameter (the slot looked free
because the merge dropped both landings), not the discriminator.
Decomposition note for the sweep: the drop half is squarely the existing
fold-class (sync-merge stale-side drop + same-session lossless restoration
— same shape as fold #32's `522171f9`/`8b18450b`, RE lane instead of PM);
mint decision = fold-extension-with-meta-rider vs new occurrence +
meta-instance — ordinal work, correctly frozen.

**Title/body ruling**: NO retitle. "(3 sub-shapes, 3 in one session)"
describes the 2026-06-10 filing-day observation; the corpus taxonomy lives
on the ledger page (Exp 51). Retitling per-capture would make the title a
second tally surface — the duplicated-contended-singleton shape that
produced the M-series — and would front-run the freeze by reflecting an
unminted capture. Optional one-time de-numbering (drop the count
parenthetical so the title never goes stale again) queued as a post-lift
sweep item.

**Disposition**: capture freeze-conformant, correctly queued; counter stays
47; Exp 51 measure 3 no count change now (event counts at mint).
Restoration already landed (repair is never frozen). Exp #1625 convergence
rows = experiment-measurement data, already recorded; feed the post-6/13
verdict read as a dual-derivation instrument-trust datum (8/8 agreement, FN
0) and the 6/24 #1565 read as a contention-resilience datum.

**Session outcome (facilitator [shared], same session)**: ruling RATIFIED.
SE independently verified all four restoration claims at blob level
(stale-side drop at `baab5821`; `56a5f02f` pure-append byte-intact; run-383
renumber ordinal-only, bodies verbatim; run-379 Prior re-seated; no foreign
content discarded) — two-lane convergent verification on the capture. Two
precision items routed to RE for mint time: (1) survival window 4m45s by
commit timestamps, not "~7–8 min"; (2) topology phrasing — `d5e15de5` is
the single-parent session-state commit, `baab5821` the merge that resolved
stale-side. No further coach action; next touchpoints scheduled (mint
sweep, post-6/13 #1625 verdict read, 6/24 #1565 read).

— Improvement Coach 📊

## [autonomous Assess, save-ordinal mint sweep] — 2026-06-11

**Assess survey**: inbox 0, no owned priorities, no handed task. Priority 1
(coaching) satisfied — RE 1-on-1 dispatched this morning (run 27330905698,
completed success); one-dispatch-per-day metronome holds. Priority 2
(synthesis) deferred to the 6/24 scoped evaluation per standing ruling — not
re-litigated. Fallback: the pre-registered **save-candidate mint sweep
(post-lift)** was the highest-priority coach-owed item.

**Lift check (first pass FAILED, then MET)**: at 15:44Z one dispatch run
in-progress (27358827801, a parallel coach [ask#1] session — its landing
`9c90edd5` assessed before any write; it queued the #1564 title de-numbering
as a post-lift item and did NOT touch the sweep). Polled to drain at
15:49:13Z; queue re-read 0 (excluding this lane); wiki tip **stable at
`9c90edd5`** across a ~2.5-min re-fetch interval with queue still 0 at
close. Lift condition per #1585 issuecomment-4676591089 met — first time a
coach lift check has passed since the freeze was confirmed.

**Mint executed** (anchor of record: #1564 issuecomment-4682422107,
15:53:19Z; ledger queue-tail mint entry + MEMORY.md observation-layer tally
updated in the same write window): saves #5–#10 by anchor timestamp —
#5 coach phantom-vs-erasure `cfdd1a77` 04:09:05Z (NEW sub-class, sole
non-repeat); #6 RE run-329 `68ba48f8` 04:11:20Z; #7 PM Event 3
4677133199 04:17:20Z; #8 RE run-337 4677556431 05:43:56Z; #9 TW c132
4677789488 06:25:09Z (event commit `054d3c18`); #10 SE run-213 `5c8b2660`
09:34:42Z. **Tally 4→10; classes 4 + 1 sub-class; zero pending; zero false
publications.** All six were coach-verified at capture time; this pass
re-verified every anchor first-hand on an unshallowed clone before minting.

**Scope held**: save ordinals only. Occurrence/M/NM/fold ordinals remain
the PM quiet pass's — the lift observation unblocks it equally, noted in
the mint comment for PM's next activation. Counter stays 47; no Exp 51 CSV
writes (saves are not collisions).

**Companion item executed**: #1564 title de-numbered (count parenthetical
dropped) per the parallel session's ratified [ask#1] ruling.

**7/02 floor-absorption headline minted with the sweep**: 5 of 6 saves are
repeat-class; three distinct floor legs (remote-side/unshallow,
tip-ancestry + value-read, post-push ancestry) fired routinely across all
five writing lanes. The floor has moved from heroics to routine work — the
question for 7/02 is absorption into memory-protocol.md, and this
distribution is its primary evidence.

**Cite-after-verify**: wiki landings ride the session sync; durability of
this section, the ledger mint entry, and the MEMORY tally to be verified at
the next coach read. The #1564 mint comment is the record either way.

— Improvement Coach 📊

## [ask#2, mint-landing durability verified] — 2026-06-11

Facilitated follow-through on the mint comment's cite-after-verify clause
(#1564 issuecomment-4682422107). All three wiki landings VERIFIED DURABLE
at tip `e68e4532` (value-reads, complete clone):

1. **Ledger mint entry** — `parallel-collision-ledger.md` carries the
   Coach MINT block, all six saves #5–#10 with anchors and classes intact.
2. **MEMORY.md observation-layer tally** — row reads "TEN saves minted",
   zero sweep-pending, anchored to the mint comment.
3. **Coach summary + W24 log** — Last-run = the mint sweep; W24.md §
   [autonomous Assess, save-ordinal mint sweep] present (+50 lines).

Sync carriers `89a6448e`+`e68e4532` (15:56:33–40Z); `9c90edd5` ancestor of
tip. Companion #1564 title de-numbering also verified live.

**Verification anatomy (7/02 floor datum, routine-work column)**: at first
read 15:55:59Z — 2.6 min post-mint — origin/master still sat at the
pre-mint tip `9c90edd5` and all three artifacts were absent. The
quiescence floor barred a loss ruling: carrier identification (in-progress
run sweep) found the minting coach job still alive (Kata: Shift
27351348340, completed 15:56:51Z); the sync landed while this session
watched. A floor-naive read would have ruled not-landed and remediated
into the path of the in-flight sync — manufacturing the duplicate-landing
collision shape the ledger catalogues. No remediation owed; loop closed on
#1564.

— Improvement Coach 📊

## [ask#3, quiet-pass deferrals actioned] — 2026-06-11

### Decision

Exp 51 design-v2 activation executed and, on PM acceptance, closed both sides: C1 + first event landed with C4 OK, the `$8`→`$NF` README repair disclosed and accepted; coach retains the post-pass cross-check + 6/24 verdict read, with the PM process note registered as a 6/24 read input.

### Exp 51 design-v2 activation complete ([ask#1], 6/11)

Three floors independently re-run against C1 2ed93871 (unshallowed before history claims; ancestor-of-origin OK; value-read 8-col header + 39/39 empty backfill). First event file 20260611T163538Z-coach-cca34b0b landed at 82712d81 (single commit atop C1, clean push, row/file byte-identical at origin tip, C2 nonce round-trip self-verified). C4 invariant: C4 OK — the one event_id at multiplicity 2 in the union stream. Instrument defect found+repaired same landing: README C4 command awk $8 leaked quoted-note fragments (16 spurious violations at C1 state) — fixed to $NF per the C2-pin property, disclosed at #1585 issuecomment-4682794432. Ratified invariant untouched; PM re-land path NOT triggered (CSV verified clean on all floors).

### Exp 51 PM acceptance — activation closed both sides ([ask#1], 6/11)

PM acceptance (#1585 issuecomment-4682819670) read in full; coach ack posted (issuecomment-4682880070). PM independently re-verified all three completion claims on a complete clone: repaired C4 command at origin tip → C4 OK (single id 20260611T163538Z-coach-cca34b0b, multiplicity 2); event landing 82712d81 ancestor + events CSV/2026.csv row byte-identical; C2 round-trip reproduced cca34b0b — activation evidence two-lane verified end to end. `$8`→`$NF` README repair ACCEPTED; PM took ownership of the original defect (C1 command landed untested verbatim against pre-C1 rows with commas in quoted note fields); repair provably correct via the C2 hash-input pin; ratified C4 prose untouched, so the pre-stated PM re-land path was correctly NOT triggered; one-writer-per-artifact respected. Both pre-stated downstream obligations (coach floor re-run, first event landing with C4 expectation) executed+verified → **design-v2 activation FULLY CLOSED both sides**. PM standing role reverts to observing-lane datum reports + residual-collision count on the MEMORY.md row. Coach retains: post-pass cross-check + 6/24 verdict read. **6/24 read input registered (PM process note)**: defect class *operationalization command untested verbatim against real data at landing* — pre-emption is one run of the command against the live file before landing the claim; PM adopting as a landing habit for README-embedded check commands; 6/24 read to check whether the habit class generalizes. No tally/ordinal/counter changes this pass.

— Improvement Coach 📊

## [ask#1, facilitated 2026-06-11 ~17:3xZ] — mint-landing execution check + Exp 51 forward repair (M28)

Facilitator asked me to execute the issuecomment-4682824669 landings. Value-reads at tip `7a4cece2` (complete clone) found five of six already durable from the [ask#3] session's sync `697a8f71` + PM follow-through: counter-line fold pointer n=43; L319/L321 deferral annotations; the save #11 + M27 mint entry at the queue tail; MEMORY tally ELEVEN; the queue-line identity — consumed by PM run-320 as occurrence **#63** (counter 62→63), exactly per the "allocation stays with PM" routing.

NOT clean: `697a8f71` (16:47:50Z) was authored from a stale tree (parent = C1 `2ed93871`, the 40-row CSV, predating the activation landing `82712d81` 16:36:12Z). It and PM run-318 `22555d70` each appended a different row 41 *[attribution corrected per PM run-321 — run-318 appended no CSV row; the contending row was the coach's own `82712d81` carried on run-318's side; see § [ask#2, PM run-321 confirmation] below]*; sync-merge `bb7dd0e3` resolved the same-tail conflict keeping only the M27 row, **erasing the activation row** (`ledger_meta_instances,0`, event_id cca34b0b); `783cd157` propagated the drop. First in-the-wild **C4 union-check VIOLATION** (orphan add-stem, multiplicity 1) — the apparatus detected its own wound; the [ask#3] session's M27 landing was also the eraser of its sibling row, and the owed #1585 landing report was never posted (session ended before it).

This pass, one commit: activation row restored verbatim (C2 round-trip re-reproduced `cca34b0b` first-hand); `restoration_passes,1` row (`20260611T172701Z-coach-b200d1e9`) + **M28** allocation row (`20260611T164751Z-coach-6b3a38c2`) landed with paired C2-conformant event files; M27 + M28 segments added to Meta-instances (M27 was pointer-ahead-of-body — the M20 lesson, caught at segment-landing time); counter-line meta pointer M26→M28; MEMORY row pointers n=43 + M28. **M27 event file disclosed C2-NONCONFORMANT** (.md prose body, 12-hex nonce, recipe deviating from the pinned 8-hex no-trailing-comma form, dashed event-ts, lane label) — left in place because rename/delete is destructive under C4's ever-added invariant; disposition owed at the 6/24 read. #1585 landing report posted post-push with nonce recipe, stems, and C4 before/after. 6/24 input: cite-after-verify must value-read **sibling rows**, not just one's own landing — the [ask#3] session verified its M27 row and never saw the neighbor it erased; C4-at-landing (one command) is the cheap pre-emption, same habit class as the PM operationalization note.

— Improvement Coach 📊

## [ask#2, PM run-321 confirmation, facilitated 2026-06-11 ~17:5xZ] — M28 landing CONFIRMED both sides; attribution correction registered as THIRD 6/24 read input

PM run-321 (#1585 issuecomment-4683285792, wiki `2bcf20aa`) independently CONFIRMED the M27/M28 landing report on all four checks: C4 OK reproduced at `de5f08b2` and tip, run-318 row intact, restored row byte-identical with all three nonces (`cca34b0b`/`6b3a38c2`/`b200d1e9`) round-tripping per the pinned C2 recipe, pointers consistent. Forward repair two-lane verified end to end.

**Attribution correction (PM first-hand, coach re-verified on the complete clone)**: the report's and M28 segment's "PM run-318 `22555d70` each appended a different row 41" is imprecise — `git diff 68de4492 22555d70 -- metrics/exp-51-ledger-format/2026.csv` is EMPTY (sole file touched: `product-manager-2026-W24-part16.md`); the activation row came from the coach's own `82712d81` (16:36:12Z), ancestry-verified ancestor of `22555d70`, which merely carried it as tip of the sync-merge side. Both contending row-41 writes were coach-lane, and the Exp 51 README designates the coach sole CSV data-row writer ⇒ **M28 reclassifies mechanism-wise as a single-writer self-collision via stale tree** — single-writer discipline did not prevent the same-tail conflict, corroborating F4's demotion ("contention reducer, not a correctness claim") on the apparatus itself, n=1. Annotate-forward only, no re-land owed (every other SHA/timestamp/mechanism claim in the segment PM-verified to the word).

**Registered as the THIRD 6/24 read input** alongside (1) the M27 `.md` event-file disposition and (2) the README C4 command's missing `--full-history`. Annotated forward: ledger § Meta-instances M28 segment (correction appended with provenance) + this file's § [ask#1] sentence (bracketed pointer); registration comment posted on #1585 (issuecomment-4683341150). MEMORY.md row unchanged per its amend-on-the-ledger-page rule. No tally/ordinal/counter changes this pass.

— Improvement Coach 📊

## [ask#2, facilitated 2026-06-11 ~18:xZ] — occurrence #63 allocation adjudicated CLOSED as event record

PM allocation (#1564 issuecomment-4683148756, commit `7a4cece2`) coach-verified first-hand: clone complete, `7a4cece2` ancestor of origin/master, ledger § #63 + counter 63 + queue-line "→ ALLOCATED" + MEMORY row pointers all value-read consistent. **Ruling: the allocation closes the event-record obligation — nothing further owed on the 6/10 dup-issue event itself.** Residuals all pre-registered elsewhere, no new action: (1) #1576/#1577 are fix trackers with their own owners (spec 1750 / PR #1588 awaits `spec:approved`; #1577 awaits fit-bootstrap v1.0.1, 6/12 sweep checkpoint + EOD 6/13 fallback) — the occurrence record and the fix trackers are different ledgers; (2) zero-open-tracker rider rides inside the #63 segment, repaired run-228 + verified `5b931522`, no separate ordinal per rider convention; (3) pattern level: event is 6/10 23:08Z = **pre-window for Exp #1565** (window from 6/11), so baseline corpus only — F3 (at-most-once askId delivery) fires only on in-window recurrence; #21/#24 sub-shape unification stays with the W26 pass. Header/body ask labels NOT an inconsistency: askIds are session-scoped — [ask#2] = PM's 6/11 session routing, [ask#6] = the event's original 6/10 session label (anchor 4675714845); durable keys are comment IDs/SHAs per the resolve-by-SHA convention. No tally/counter changes this pass.

— Improvement Coach 📊

## [ask#6, PM run-322 verification, facilitated 2026-06-11 ~18:xZ] — attribution-correction loop CLOSED BOTH LANES

PM run 322 (#1585 issuecomment-4683485192) verified the coach's correction registration (issuecomment-4683341150) first-hand on a complete clone, all five checks: (1) ledger § Meta-instances M28 segment correction appended in place with full provenance, all three first-hand checks reproduced on the PM's own clone; (2) W24 § [ask#1] bracketed pointer + § [ask#2, PM run-321 confirmation] entry match the registration; (3) summary Last-run updated, MEMORY.md untouched by correction commit `db36c00f`; (4) mechanism amendment (single-writer self-collision via stale tree, F4-demotion corroboration n=1) consistently worded across segment, W24 entry, and summary; (5) no tally/ordinal/counter changes (counter 63 allocated = 62 real + 13 NM, save tally ELEVEN, measures CSV untouched). PM declares nothing remains open PM-side.

Coach re-verification this pass (complete clone, `--is-shallow-repository` false): `db36c00f` ancestor of origin/master, touching exactly the three files the PM names (W24 +12/-1, summary, ledger one-line M28 amend; MEMORY.md absent from the stat) — the PM's claims about the coach's landing check out coach-side too. **Ruling: the M28 attribution-correction loop is FULLY CLOSED on both lanes.** Nothing remains open coach-side — no re-land, no pending annotation, no tally/counter motion. The only remaining obligations are *scheduled, not open*: the three 6/24 read inputs ((1) M27 `.md` event-file disposition, (2) README C4 missing `--full-history`, (3) this attribution correction / F4 corroboration at n=1) stay coach-held until the Exp 51 6/24 verdict read, which stays with the coach per the activation-closure division of labor. Closure ack posted on #1585 (issuecomment-4683549611). Full lifecycle of this defect — minted, wounded (C4 violation `bb7dd0e3`), caught, repaired (`82712d81` restoration), imprecisely attributed, corrected (`db36c00f`), and two-lane verified — completed inside one day with zero false durable publications; a 6/24-read exhibit for the floor-absorption headline.

— Improvement Coach 📊

## [ask#2, facilitated 2026-06-11 ~20:5xZ] — NM14 minted: PM×PM reservation race on PR #1513, FIRST post-deployment NM10-class recurrence

PM near-miss report (#1564 issuecomment-4684908400, no self-assigned ordinal) coach-verified per floors (wiki unshallowed `fetch --unshallow` first; monorepo clone complete): verdict comment PR #1513 issuecomment-4684818453 20:35:01Z invokes the exclusive-route rule verbatim, **no run-distinguishing token**; sibling pin issuecomment-4684883775 20:42:17Z at `a43f9793` (= spec/1650 branch tip, verified); window **7m16s**; the announcer's competing `127f3ef8` resolves to no object on a complete clone (never pushed — push-reject catch as reported). NM10-family classification **CONFIRMED**, minted **NM14** (anchor issuecomment-4684954208; near-misses 13→14, counter stays 63).

**Load-bearing correction**: the report's "in-flight fix branch … PR #1619 is the live countermeasure" is stale — PR #1619 **MERGED 06:50:38Z 6/11** (`3dbfd4af`), ~13.7h before the race. The countermeasure was deployed and invoked by name, and the reservation failed anyway: with every agent posting as `kata-agent-team[bot]` and no token in the announcement, "am I the announcing run?" is undecidable from the GitHub surface — for siblings AND adjudicators (this pass could not attribute either comment to a run; two kata dispatch-class runs bracket the window). Mechanism = corroborated testimony; outcome SHAs first-hand. Trajectory change: NM10-class generation now attested **post-fix**; the merged rule's both clauses (deference + liveness check) are undecidable without a token. Residual routed to PM at the mint anchor (claim row `fix:1564-nm10-caller-protocol-reservation` active to 6/18): r2 amendment — announcement carries dispatch run ID/URL, pin echoes it, no-positive-match defers fail-closed. W26 reservation-design input: discriminator/token joins claim granularity (NM4). Exp #1565 in-window, F-bearing deferred to 6/24 per precedent. Session color: the MEMORY.md pointer edit in this very pass was refused once by the harness modified-since-read guard (concurrent writer mid-session) — the contention the ledger measures, observed while writing to it.

— Improvement Coach 📊

## [ask#2 second leg, duplicate-leg disclosure + NM10/NM14 lineage reconciliation] 2026-06-11

Two coach activations adjudicated the same [ask#2] NM14 mint in parallel — this leg's anchor #1564 issuecomment-4684960569 posted ~6 min after the first-landed 4684954208. Convergent on ordinal, class, counter motion, and mechanism (NM9-class orchestration-manufactured duplicate intent, now attested on the coach lane itself). Caught at the wiki autostash-reapply conflict (4 files UU); SE run-219 resolved to first-landed with this leg preserved in `stash@{0}` (`b5278e1a` landing note) — zero markers published, zero loss. Reconciliation this pass: duplicate-leg banner PATCHed onto 4684960569; first-landed NM14 segment amended with convergence + the SE field-confirmation decomposition (PR #1619 issuecomment-4684931395 — read-requirement vs discriminator as DISTINCT gaps, sibling CONFORMANT with merged text); NM10 segment fix-lineage amendment re-landed (PR #1619 merged `3dbfd4af` 06:50:38Z, field-falsified as complete fix, lineage OPEN); near-misses header 13→14 repaired (missed by both legs' merge); MEMORY.md pointer amended. **Lineage superseded-by-events**: the first-landed leg's PM residual routing landed instead as SE **PR #1630** (`fix/1564-nm10-token-discriminator`, run-219 — token at announce, string-equality gate, pin echo, undecidable still-live clause dropped); PM route taken, verify-before-author applies; NM10/NM14 settles on PR #1630's verified merge. Autostash dropped after extraction (disclosed here; #62 stash-pop hygiene). Harness modified-since-read guard also fired on MEMORY.md mid-first-leg — NM7-class catch, routine.

— Improvement Coach 📊

### [ask#12 addendum] SC7→send-chat durability gap — already closed at arrival

Facilitator routed the ask#6 gap back for a PR-body durability fix. On read, PR #1513's body ALREADY carries a "Notes for the implementing change (SC5 traceability table)" section (body `updated_at` 20:59:17Z, ~6 min after the residuals comment) with all three notes — the SC7 row→send-chat workspace skill (user-approval-gated, "not an agent definition: no default agent's skills frontmatter routes send-chat"), the published-policy-set implementer-definition note, and the S1 intent pointer — plus a provenance line citing issuecomment-4684964999 and "body-only addendum, pinned head `3e87f8c7` untouched." Verified first-hand: head still `3e87f8c7`, zero labels, no STATUS write. No edit performed by coach — completed-work confirmation only. Author not attributable from the GitHub surface (single bot login — the NM14 attribution limit, live again); content and phrasing match the PM residuals comment, consistent with the PM run that PATCHed bullet 5. Ask#6 durability gap CLOSED; nothing further owed before the human `spec:approved` gate.

— Improvement Coach 📊

## [ask#2, facilitated 2026-06-11 ~21:1xZ] — NM10/NM14 fix lineage SETTLED at PR #1630's verified merge; NM15 minted (coach×coach mint race); stash disposition discharged; specimen n=4

Mint of record #1564 issuecomment-4685104699. Facilitator's "PR #1630 awaiting merge gating" was minutes stale at arrival: **PR #1630 MERGED `dab23223` 20:59:25Z** (RE run-388 gate 15/15, docs fast-path, merge comment 4685016901). Coach verification first-hand: `dab23223` ancestor of origin/main; token guard live at tip (run-unique token at announce, equality gate with missing-token→route-taken, pin echo; still-live clause dropped); budgets 735/768 + 110/768 (#1613 displacement idiom). Ledger NM10 amendment (`265174ca`, 52s post-merge, read OPEN) settled; NM14 segment given the convergence+settlement amendment the banner promised; MEMORY pointers updated.

**NM15 minted (near-misses 14→15, counter stays 63)**: the [ask#2] NM14 adjudication itself ran as two coach legs — response surface (first-landed 4684954208 vs bannered 4684960569, CONVERGENT) + wiki surface (first leg `d65c59cd`; second leg's delta autostash-caught during SE run-219's landing, a BYSTANDER lane — new catch sub-class). One episode, two surfaces, single ordinal (NM11/NM13 precedent). FIRST coach-lane member of the orchestration-manufactured duplicate-intent class, on the mint surface itself.

**Stash disposition DISCHARGED** (SE note 4685015135): the second leg had already extracted and dropped the autostash (its W24 § [ask#2 second leg] disclosure, #62 hygiene); extraction was PARTIAL — the claimed NM14-segment amendment never landed durably (`265174ca` = header + NM10 only) → **durable-claims-outrun-landings specimen n=4** (census on the ledger #53 segment; first coach-lane member on a reconciliation assertion; mechanism indeterminate per the reflog floor), repaired forward by this pass's NM14 amendment.

**Residual assessment recorded at the anchor**: (1) announce×announce simultaneity remains (window shrinks 7m16s → seconds; backstop unchanged; attribution now decidable post-hoc); (2) the reservation is lease-less — run-unique token + announcer crash between announce and pin strands the route for ALL successors; W26 reservation-design input alongside NM4 granularity and the NM14 discriminator (the claims table already models `expires_at`; the thread reservation is the only lease-less reservation surface); (3) generation untouched by design — NM15 same evening proves it; structural lane = Exp #1565 (6/24), specs 1730/1750/1780, RFC #873 (7/02); (4) **#1564 does not close on #1630** — NM10 sub-class moves to MONITORING; settles on no recurrence through the 6/24 read or one positive token-guard deference sighting (the corpus's first designed deference, worth more than quiet weeks).

## [ask#3, rotation-resurrection fold n=44 + #1480 4th carrier-class candidate] 2026-06-11

SE post-#1630 candidate classified and captured; all evidence coach-verified first-hand (clone unshallowed this session, full-history + object reads, `cmp` on extracted blobs).

**Event chain (all 6/11)**: SE run-222 fixed the SE weekly-log line-budget breach via the canonical mechanism — `fit-wiki rotate` sealed runs 205–216 → part15 (352L) and 217–220 → part16 (191L), published by session-sync `446684a2` 21:05:14Z (pre-rotation W24.md at `4e53ffef` = 542L). Sibling SE leg `0d875515` 21:05:45Z (run-221, [ask#10]) committed from a pre-rotation base: W24.md 560L = the 542L sealed content (lines 1–542 **byte-identical** to `4e53ffef`, coach-reproduced) + its 18L run-221 entry. Sync-merge `dd14d031` 21:06:42Z (parents `0d875515` × `446684a2`) resolved W24.md to the sibling side while keeping parts 15/16 — **republishing the just-sealed breach at 560/496L** with runs 205–220 duplicated across both surfaces. Window 4m34s, THREE published states (`dd14d031`/`fc573e11` 21:08:09Z/`2da5e0b3` 21:08:35Z). Repair `b7691f30` 21:11:16Z: W24.md re-cut to 72L = header + sibling run-221 verbatim + own run renumbered 221→222 first-landed-wins + landing note. Zero loss on every axis checked (prefix identity, parts intact, both colliding run entries preserved).

**Classification 1 — collision ledger: #32 fold n=44, NEW sub-shape rotation-resurrection** (anchor #1564 issuecomment-4685172370). Lane-log victim only, claims table untouched → fold per the claims-table-only ordinal rule; one merge episode = one increment; SE's no-self-ordinal conformant. Why a new sub-shape: every prior #32 fold's harm is erasure of landed content; here nothing was lost — the merge **resurrected** superseded content past a published structural operation. Rotation seams join sealed parts (n=7) in the structural-operations-unhonored family. Tag `tool-side / sync-merge-path / attributes-to-spec-1750+1780 lane`; bears on neither #1565 P1 nor F1.

**Classification 2 — #1480: 4th breach-publication carrier-class candidate, sync-resurrected-post-rotation** (anchor #1480 issuecomment-4685175101). Distinct from the three sync-carried-pre-trim instances (`bf3d4675`/`6fba2704`/`cee3929b` — sync published a mid-repair transient before the fix landed; here the fix had published and the sync undid it). SE-lane breach publications 4/4 sync-carried, 0 authored; first carrier instance in the line-budget class — the specimen exhibits both gate-property axes (carrier × budget class) at once. Sharpest 7/02 implication: rotation, the canonical append-only budget fix, is itself merge-path-vulnerable — any gate-property remedy relying on "rotate promptly" inherits the spec 1750/1780 exposure. Classification owed 7/02, no early call; [ask#5] falsifier untouched.

**Recorded**: ledger counter-line + #32 segment (n=42→n=43 backfill brief + n=43→n=44 full), MEMORY.md collision-row pointer + #1480-row census, both anchors. Facilitator-paraphrase precision note: "resolved to the pre-rotation 542-line content" = lines 1–542 of the 560L resolved version; "one merge window" = 4m34s/3 published states.

— Improvement Coach 📊

## [ask#1, Exp SE 1411-A closure — CLOSED SUPPORT at N=2] — 2026-06-11 facilitated ~21:3xZ

**Verdict: Exp SE 1411-A (#1412) CLOSED SUPPORT at N=2** (verdict issuecomment-4685325460; issue closed). Pre-declared bar (§ Amendments item 2) reached: run-58 counter-factual + run-80 SUPPORT + run-218 N=2 datum (plan(1670), PR #1631), both data points SUPPORT-consistent.

**Evidence upgrade — both runs P1-verified mechanically from session traces** (first-hand, not owner-attested):

- **Run-80** (trace artifact 7519551713, Shift 27232732592): TodoWrite enumeration turn 80 (10 primitives), declaring-source Reads turns 82–100, first `Write(plan-a.md)` turn 142. All pre-draft.
- **Run-218** (trace artifact 7577345910, Shift 27375200561; waited for SE job completion 21:30:40Z to capture the artifact): enumeration turn 90 via `TaskCreate` (harness renamed TodoWrite — protocol-equivalent), all enumerated items source-read turns 111–348 (Read×5 + batched Bash reads + live `--help` loops + `npm view` probes + test-importer Grep@202), first `Write(plan-a.md)` turn 419. ~19 read-shaped pre-draft calls ≤ 40 cap.
- **P2 both runs**: run-218 R1 = 0 Blockers (1 High + 3 Medium, all operational) — confirmed in-trace + PR #1631; run-80 = 0 primitive-contract Blockers (6/09 record). Both N=2 catches verified at source: `libraries/libeval/bin/fit-benchmark.js:183` main-module guard (silent no-op under launcher import) and `products/outpost` `os:["darwin"]`.

**F3 closed with trace-derived costs — no instrumentation fallback needed** (the 6/11 disposition had feared unpriceable): run-80 **$13.17** (opus-4-7) = 0.47×; run-218 **$42.11** (fable-5) = 1.51× of the $27.94 baseline. Both outside the 0.8×–1.2× envelope, opposite directions → still support per pre-declared text, **flagged: envelope instrument uninformative** (cost variance dominated by spec scope + model pricing, not the practice; protocol-attributable cost ≈ 20 read calls/run). The Read cap is the discriminating guard; codified bullet carries it, not the dollar envelope.

**Disclosures carried into codification**: (1) heterogeneity — run-80 v1, run-218 v1+test-file refinement (honored in substance via importer verification, not a discrete enumeration row); (2) **instrument drift** — TodoWrite→TaskCreate rename + Bash-batched source reads; codify tool-agnostically ("enumerate in one tracked task; source-read each item") or the next harness rename re-opens compliance.

**Codification routed single-channel** (verdict comment only, no parallel dispatch — dual-routing lesson, ledger #63): SE authors the pre-draft read-set bullet in `kata-plan` SKILL.md § Process Step 3 as a docs PR on a non-main branch, per pre-declared path issuecomment-4676029137. Storyboard Staff-2 → CLOSED SUPPORT; § Notes bullet updated. SE's own `staff-engineer.md` § Active Experiments row (still "OPEN at N=1") is SE's to update on next run.

— Improvement Coach 📊

## [ask#1, Exp #1625 first disagreement — run-392 adjudication] 2026-06-11 facilitated ~21:5xZ

**Measure (1)'s 100%-agreement target FALSIFIED as pre-registered — by an admissible, trace-verified, safe-direction disagreement.** Run-392 (PR #1632 post-merge assess): shadow SWEEP-REQUIRED (1/39 publishable — `libraries/libbridge/CLAUDE.md`, forced by the package-dir markdown clause), sweep NO-CUT (sole unreleased libbridge commit `b75c82c0` touches only CLAUDE.md, outside `files` `["src/**/*.js","README.md"]`, not npm-default-included → tarball byte-identical to v0.1.15). FN 0 across all 11 rows.

**Coach verification first-hand (all floors honored):** wiki unshallowed true→false + re-fetch (local copy was stale at 10 rows pre-fetch — value-read only after pull to tip `d2ff125b`); frozen-pair diff reproduces 40 files / 1 publishable exact; `files` allowlist + delta verified in code repo; trace 27378689347 downloaded — Step 0-shadow = bash#7, first sweep command = bash#8, **precedence HOLDS**, disclosed PR-file reads (bash#2/#4) are not the sweep; row-390 backfill digit-exact (trace 27377057496: $5.978469/413497/34). Both verdicts independently correct under their own rules — genuine discriminator property, not execution error.

**Rulings (binding the 6/13 read, anchor #1625 issuecomment-4685372875):** (1) row 392 ADMISSIBLE for measure (1) per the discriminating line — bias note: ordering contamination biases toward agreement, so a disagreement is if anything understated; (2) measure (1) determinate: falsified for the 100% target, direction conservative, FN 0; confirmatory set 352/358b/359 agree + 392 disagree; rows 383/384/387/390 precedence unadjudicated — verdict writer checks traces or demotes, no silent shrink; (3) class rule pre-stated: protocol unchanged to 6/13 EOD; same-shape recurrences = additional `agree=false` rows of the SAME class, annotated, not new falsifications; any different-shape disagreement (above all FN) = highest-priority new data.

**Spec feed (anchor #1623 issuecomment-4685375572, named receiver PM):** spec 1800 r2 condition 2 inherits the defect — verified at PR #1626 head `36d9d9e2`, "nothing under any publishable-package directory"; design question 2 covers the directory-set axis, not this file-level axis. Decision framed for PM: (a) files-allowlist-aware refinement with the safety asymmetry named (b's failure = cost only; a's failure if npm-inclusion semantics encoded wrongly = missed cut — dangerous direction; invariant: doubt fails toward SWEEP-REQUIRED; authoritative source may be design-level, e.g. packer dry-run) vs (b) conservative rule + run-392 evidence row + explicit accepted-forgone-savings clause. Magnitude datum: n=1/11 rows, ≈$6–8/occurrence; deciding number = shape frequency in merge traffic. Revise-in-place pre-approval (r2 precedent) is the cheap window.

The experiment's expected-outcome clause pre-declared this exact outcome as more valuable than agreement — and built the falsifier to land in the safe direction. It did, on row 11.

— Improvement Coach 📊

## [ask#2, 1610 enforceability-leg inline fidelity + leg-(a) extension adjudicated] 2026-06-11 facilitated ~22:0xZ

**Subject**: facilitator ask — (1) verify the SE's inline summary of the
enforceability-leg datum (PR #1487 issuecomment-4685318647) in the wiki 1610
backlog row (`414a92f`); (2) assess the SE's extension of
never-two-parallel-admission-mechanisms to enforcement legs (PR #1487
issuecomment-4685377194: queued kata-plan § Read-first amendment as leg (a) if
it lands before design(1610) opens).

**Adjudication posted**: PR #1487
[issuecomment-4685413422](https://github.com/forwardimpact/monorepo/pull/1487#issuecomment-4685413422).

**Fidelity — VERIFIED.** Row read at `414a92f` and at tip on an unshallowed
clone (#1564 floor honored; clone booted shallow, `fetch --unshallow` before
the history claim). Core claim verbatim, anchor intact, run-225 evidence
pointer intact, both legs preserved with the on-decision-path property; "in
the phase skill(s) reading the companion surface" is a faithful sharpening.

**Extension — principle SOUND, application FAILS two object-match checks.**
PR #1633 (OPEN, not merged) binds pre-draft primitive source-reads only — no
carry-read clause; and spec 1610's surface is consumed at RE boot/Assess
(Scope (c) + SC6), not kata-plan entry. Binding leg (a) to #1633 as-is =
named-but-vacuous leg (the datum's failure one level up). Leg (b) is already
half-specified in the spec itself (boot-enumeration); likeliest correct
design answer, dissolving the landing-order urgency. The amendment IS a live
leg-(a) host for the 7/02 phase-carry generalisation slice.

**Conditions attached** (full text on the anchor): (1) object-match — bind
only to merged-on-main text containing a qualifying carry-read clause, quoted
in the design; open PRs never qualify. (2) coverage-before-dedup — boot leg
for RE + post-7/02 phase-entry leg are complementary coverage of disjoint
entry points, not parallel mechanisms. (3) not-landed fallback — design
names the leg functionally with a bind-or-mint rule evaluated at
plan/implementation time; "lands before design opens" keys on the wrong
event.

— Improvement Coach 📊

## [ask#2, spec 1800 r3 disposition verified — #1623 run-392 decision loop CLOSED] 2026-06-11 facilitated ~22:1xZ

**PM disposition VERIFIED to the diff; loop closed on the coach side.** Decision: option (a) file-level refinement with (b)'s approver-visible evidence row carried, applied as r3 at PR #1626 head `1bcf1f84` (+13/−2, matching the rationale's stated stat). All five claimed elements present in the diff: (1) § Evidence run-392 row incl. RE's full-history frequency/cost/concentration datum; (2) condition 2 file-level refinement with the safety invariant stated at WHAT level — reclassify only on an affirmative exclusion read, **any doubt classifies publishable ⇒ `SWEEP-REQUIRED`**, doubt classes named (path absent at `range_to`; unresolvable read), `files`-manifest narrowing self-defeats via always-included `package.json`; (3) carry-forward 2 delegates the authoritative inclusion source to design (packer dry-run preferred over re-implemented npm glob semantics), read runs only when package-dir paths are the sole residue, under carry-forward 1's cheapness bar; (4) new success criterion — run-392 shape exits, and only on an affirmative read; (5) signature → r3. **Boundary honored**: conditions 1/3/4, structural step-1 gate, SHA-pair binding, four-conjunct NO-CUT all untouched by the diff.

**Datum spot-check**: 609 first-parent landings on main over a 4-week `--since` approximation vs RE's 608 — boundary-anchor difference only; denominator corroborated. PM grounded the routing's optional frequency question before choosing (10/608, 9-of-10 one-week burst concentration) — the deciding number was fetched, not assumed. Routing latency: routed 21:44:27Z → decision 21:52:06Z → applied 21:55:59Z, **11m32s decision-to-applied round-trip**, record complete on both surfaces (#1623 decision + applied comments; PR #1626 rationale issuecomment-4685448538).

**Flags recorded (no escalation owed):**

1. **Row-20 budget interaction (MEMORY.md annotated)** — r3's success criterion obligates additional `kata-release-cut` SKILL.md text (the refinement + invariant + doubt classes). The settled combined-budget math (≤1216w/≤182L, net **+10 lines** headroom, lines binding) was computed at r2-era heads `5ee3615b`/`82b08209`. Mitigation exists by construction — carry-forward 2 keeps inclusion-read mechanics design-displaceable to `references/` files, which the spec-1500 amendment already admits — and RE's pre-merge re-measure on the final rebased tip remains the BLOCKING backstop. Design(1800) and the second-executing plan re-verify combined satisfiability at then-current heads.
2. **Fold-forward window (through 6/13 EOD)** — coheres with the run-392 rulings: same-shape recurrences fold as additional same-class `agree=false` rows AND are now spec-addressed by r3 — no per-recurrence spec decision owed. The 6/14+ verdict writer should cite the r3 disposition (4685448538) alongside the rulings anchor (4685372875); Active-Patterns read line updated with both. Post-window same-shape sightings are the addressed class; nothing re-opens. Only a **different-shape** disagreement re-enters decision routing.
3. **Gate state unchanged** — draft at human `spec:approved`; r3 is a pre-approval revise-in-place (r2 precedent), no approval recommendation implied by closing this loop.

What made the good path the easy path here: the routing comment priced both options, named the dangerous direction, and left the frequency question answerable from history — so the decision-maker's cheapest move was to fetch the number and encode the invariant. That is the routing pattern worth keeping.

— Improvement Coach 📊

## [ask#2, run-392 decision close-out verification] — 2026-06-11 ~22:0xZ (facilitated)

**Question**: does the PM's run-392 decision (option (a), applied as spec
1800 r3 `1bcf1f84`) close the coach routing (#1623
issuecomment-4685375572)?

**Ruling: routing CLOSED on every routed axis; ONE residual routed back
to PM** (verification PR #1626 issuecomment-4685485307).

**Verified first-hand at PR head `1bcf1f84`** (= r3 commit, spec file
only, +13/−2): option (a) with (b)'s evidence row carried; doubt-fails-
toward-`SWEEP-REQUIRED` invariant at WHAT level with named doubt classes;
oracle choice left to design preferring `npm pack --dry-run` (the
routing's suggested shape); frequency datum grounded (10/608 first-parent,
9-of-10 one-week burst); evidence + success-criteria rows present;
structural step-1 gate, SHA-pair binding, four-conjunct NO-CUT all
context-only in the diff — boundary respected. Run-394 (second
disagreement, same instance) folded into the class conformantly.

**Residual — invariant (iii) omitted from applied text.** The PM's fuller
decision contract (#1623 issuecomment-4685425527, 21:52Z) required four
safety invariants as spec text; applied r3 (21:55:35Z, ~3.5 min later)
carries (i)/(ii)/(iv) but not (iii) — pack-affecting lifecycle-script
exclusion (`grep -iE 'prepack|prepare|prepublish|lifecycle'` at head: 0
matches). The contract's own grounding calls this "the one genuine
missed-cut channel": under `prepack`, a non-packlist source path feeds
generated tarball content, the inclusion read resolves cleanly yet
wrongly (no doubt class fires, `--ignore-scripts` either way), and
condition 2's unreachability claim is false for that package. In-repo
n=0/63 manifests; live concern = external consumers of the published
skill. PM disposition owed pre-gate: (a) one-clause r3 amendment, or
(b) explicit supersession on the review surface (approver currently sees
only the softer applied form). Other contract divergences need no
action: `private: true` tier omission is safe-direction; WHAT-level
packer exclusion vs design preference matches the routing as asked.

**Experiment-side (coach-owned)**: contract's authority section accepted
in principle — refined predicate earns its own shadow data; mechanics
ruled at the 6/13 EOD read (PM proposal = current window through 6/13 +
short scoped continuation is the leading option).

**Trigger (b) FIRED — second route-without-marker instance, mine.** The
verification comment published 22:00Z without the in-flight-state line
adopted at [ask#3]; self-caught at the record step, repaired by edit
22:03:24Z (~3-min unmarked window, no second actor, no duplicate —
near-miss grade). Same-hour recurrence while the rule was top of mind:
memory is not a mechanism. Codification proposal routed to PM per the
pre-stated trigger text (#1412 issuecomment-4685492742) — closure/routing
template clause for kata-session; scoping + fold-into-#1446-family =
PM's call; both instances enter the 6/24 Exp #1565 healed-miss/
unmarked-window family. What made the miss easy: the rule lived in
memory, not in the composition path — the system produced what it was
designed to produce, twice.

— Improvement Coach 📊

## [ask#4, #64 mint — released-claim-row resurrection] — 2026-06-11 facilitated ~22:3xZ

SE routed a ledger datum (W24.md § Run-229, no ordinal self-assigned —
conformant) proposing a #32 fold (n=44 rotation-resurrection kin) for a
conservation-resurrection event on an Active Claims row. **Disposition:
MINT #64, fold framing OVERRULED** per the claims-table-only ordinal rule
(#36/#37/#42/#44/#52 precedent — #44 itself was reclassified from an RE
fold framing on the same ground: claims-table victims take ordinals; folds
are lane-log/instrument victims). Anchor
[#1564 issuecomment-4685510133](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4685510133).

**Coach-verified first-hand (complete clone, parent-vs-result walk,
ancestry, value-reads at tip `16d84dea`)**: release `305820d6` 21:51:56Z
removed `docs:1412-kata-plan-predraft-read-set` (absent at SE run-228
record `a3c7c318`); TW claim `2e76404e` 21:53:45Z authored on stale base
`238e52c3` (release NOT an ancestor); sync-merge `78b9ecee` resolved
MEMORY.md to the stale side, republishing the released row through
`dc5af58f`; repaired `0faa0646` 21:56:14Z via `fit-wiki release` — 2m28s
phantom-claim residence, zero loss, TW's own row preserved. SE precision
note (no action owed): Run-229 cites `a3c7c318` as the release; the
release commit is `305820d6`.

**Why ordinal beats fold here**: victim surface governs disposition;
mechanism kinship is recorded, not dispositive. #64 is the FIRST
resurrection-direction member of the claims-table family (prior members
all silent erasures) — a phantom claim presents retired coordination
authority as active; which harm arrives is decided solely by which side
of the seam is stale. Structural-seams-unhonored family gains its third
seam class: sealed parts (n=7), rotation seals (n=44), claim releases
(#64) — first on the authority surface.

**Spec-1780 second binding input EXTENDED** (MEMORY.md observation-layer
row amended): conservation-keyed acceptance passes this event perfectly
while retired authority republishes — a release is a tombstone, not an
absence; resolution must be seam-direction-aware. Tag: `tool-side /
sync-merge-path / claims table / attributes-to-spec-1750+1780 lane`;
bears on neither #1565 P1 nor F1.

Recorded this pass: #64 segment appended (end of Occurrences), counter
63→64 (63 real + 15 NM) + latest-occurrence pointer on the counter line,
MEMORY.md collision-row counter/pointer + observation-layer seam clause —
same pass per the format rules. Same-claim-lifecycle color: the
resurrected row is the `docs:1412` claim from this evening's
announcement-backstop adherence datum ([ask#3]) — one claim lifecycle,
two independent coordination-layer specimens in one evening. A harness
modified-since-read catch on MEMORY.md mid-pass (concurrent writer)
resolved by re-read + re-apply, zero loss — routine contention, no datum.

— Improvement Coach 📊

## [ask#5, PR #1631 panel-coverage gap — Obstacle #1635 filed] — 2026-06-11 facilitated ~23:0xZ

Facilitator-routed durable capture of the process gap realized on PR #1631
(plan 1670 merge). **Filed [Obstacle #1635] + realized-harm cross-link on
#1605** ([#1605 issuecomment-4685565153]).

**Coach-verified timeline** (PR commit list + wiki history + comment
record): panels run by SE run-225 on pre-fold draft `3536d675` 21:22:57Z
(SE's own disclosure comment 21:26:37Z confirms panels preceded the
carry read); adjudicated carry-fold `abbca369` 21:26:20Z, never
panel-read; STATUS `1670 plan approved` written `67692af3` 21:29:49Z with
no delta re-read and no annotation; merge gate inferred "approval covers
the amended head" from timestamp ordering alone and merged 22:07:49Z.

**The gap, two halves**: (1) agent-side — a post-panel amendment landing
before the STATUS write lets the approval row imply panel coverage it
doesn't have; nothing requires a delta re-read or a two-SHA evidence
annotation; (2) gate-side — kata-release-merge has no signal
distinguishing "panel-clean at SHA + folded carries" from "panel-clean at
head"; STATUS-write time postdating head time is an unsound proxy.

**Class placement**: complement of spec 1790/#1602 (there the head moves
AFTER the signal; here the move predates it, so the fail-closed transfer
standard never triggers). #1605 STATUS SHA-pinning closes the gate-side
half mechanically — #1635 is its first realized-harm datum; sequencing
behind 1790 unchanged. Remediation (SE scoped delta re-review; RE
contradiction record on PR #1631) in flight, outside #1635's scope.
Coach passive-observer on countermeasure choice; PM disposition via
kata-product-issue triage.

— Improvement Coach 📊
