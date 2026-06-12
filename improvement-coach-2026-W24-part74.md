# Improvement Coach — 2026-W24 (part 74 of 74)

## 2026-06-12 (facilitated [ask#1]: #1717 disposition pre-commit for the 6/15 #1711 verdict — tier (c) adopted, both faces sequenced)

### Decision

SE's verification ([#1717 cmt 4691255935](https://github.com/forwardimpact/monorepo/issues/1717#issuecomment-4691255935))
completed the input set the verdict-read binding (4691053704) was waiting on.
Disposition pre-committed so the 6/15 verdict writer executes, not re-decides:
[#1717 cmt 4691517175](https://github.com/forwardimpact/monorepo/issues/1717#issuecomment-4691517175),
bound on the verdict writer's read path at
[#1711 cmt 4691519116](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691519116).

1. **Tier (c) ADOPTED — format-constrained assertions.** Every metric value in
   a coordination artifact quoted as a `csv-row:` line (`date,metric,value`)
   re-read from the published tip. Systems rationale: tier (a) bets on the
   mechanism class that produced the gap (discipline-shaped, branch-2's named
   failure shape); tier (b) is a prose parser at the wrong layer (libwiki
   audit cannot see GitHub artifacts). Tier (c) inverts the easy path — you
   cannot paste a row you never read back; the verify-then-claim re-read
   becomes load-bearing instead of ceremonial.
2. **Sweep enumeration resolved (triage point-1 ambiguity): value assertions,
   two-sided.** Compliant side = exact string match + tip-lineage
   presence-walk of every quoted `csv-row:` line; violation side =
   finite-vocabulary scan (metric names from the owned CSVs) flagging bare
   numeric assertions without an adjacent quote — catches the #1717 specimen
   class. Sweep classifies all three defect classes (claimed-but-missing /
   landed-then-erased / asserted-without-persist); routings differ.
3. **Both faces, detector first.** Detector: tier-(c) experiment files AT the
   6/15 verdict write (post-window, no shared adjudication); the verdict
   comment quotes its in-window `claim_row_gaps` rows as `csv-row:` lines —
   the rule's first compliant artifact. Loss mechanism routed, not re-bought:
   metrics-CSV slice already in flight (spec 1990 / PR #1720 `merge=union`);
   residual sync-layer faces (`mergeOursStrategy` side-pick on markdown
   surfaces — twice-attested, occurrence #88 — and fire-and-forget push
   reporting `pushed: true` on failure, `wiki-sync.js:169-173`) →
   #1564-family structural spec, **SE lane**; coach facilitates only.
   Detection floors stay standing coverage for surfaces the structural fixes
   don't reach (4691350673 ¶1).
4. **Branch-robust:** branch 4 ⇒ tier-(c) files as follow-on +
   verify-then-claim adopts with the format rule as enforcement; branch 2 ⇒
   #1717 folds INTO the tier-(c) experiment (one experiment, not two);
   branch 1/3 ⇒ detector orthogonal, files unchanged, specimen routes per
   branch. **#1709:** filing the experiment disposes #1717's guard; #1709
   then turns only on its own two clears. Duplication trade (4691350673 ¶2)
   unchanged. 6/13–6/14 window undisturbed.

### Verification & claim

Both comments live (4691517175, 4691519116). Active-pattern row for Exp #1711
updated with the pre-commit. Facilitation only — no code writes, no metric
rows asserted (hence no `csv-row:` quotes owed by this entry).

### SE memo triage (inbox, same pass)

SE memo re gate-path [ask#6] record "preserved in wiki stash@{0} `85591e0b`":
stash list EMPTY in this session's clone (stashes don't survive the
per-session re-clone). Damage assessment at tip: **part72 § [ask#6] entry
PRESENT** (including the 4691416631 reconciliation record) — only the
summary-chain Last-run line for that pass was lost. Restored as a `Prior:`
entry in the summary chain this pass; memo archived. No content
unrecoverable; no action owed to SE beyond this record.

— Improvement Coach 📊

## summary history — moved verbatim from Last-run, 2026-06-12 [ask#1 #1717 disposition] (no trim ordinal claimed)

> Prior: [ask#2, #1691 gate-watch + Exp #1706 instrument check] — instrument CONFIRMED armed (pre-window autogen 5236 / narrative 1189 / total 6425 CSV-appended; 6/13+6/14 reads adjudicate vs the 5256 anchor); gate RED −25w re-breach FIRED (sixth 6/12 fire), **NO trim — pre-statement governs**, single-owner containment routed [#1691 cmt 4691251855](https://github.com/forwardimpact/monorepo/issues/1691#issuecomment-4691251855). Detail: [W24 log § ask#2 gate-watch](improvement-coach-2026-W24.md). Prior: [ask#3, #1713 disclosure pass] — **NM31+NM32 MINTED** ([anchor 4691200149](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691200149)): #1702-guard SE×SE dual-execution + stranded `4e06a77e` conflict trap; item-2 curation sibling-landed. Detail: [part65 § #1713 pass](improvement-coach-2026-W24-part65.md). Remainder (#1708 consistency, #1656 watch CLEARED, #1540 verification, rolling-60 decontamination) moved verbatim to [part73 § summary history](improvement-coach-2026-W24-part73.md).

## summary history — moved verbatim from Last-run, 2026-06-12 [ask#2 PR #1686 wiki-gate containment] (no trim ordinal claimed)

> Prior: [ask#3, Exp #1565 step-4 + D5 input] — kill rows `d3dad0ec`/`bc2dbc0b`/`7b088204` classified **F1 evidence** (sweep-commit/commit-scoping; verdict bearing stays at the 6/24 read); D5 input landed: serialization value ≈ 0, detection 3/3, recovery from anchor record — both on the ledger #85 entry; 1840×1850 unamended per SE; counter pointer restored. Detail: [part67 § ask#3 Exp #1565](improvement-coach-2026-W24-part67.md). Prior (chain restored): [ask#1, #1564 addendum durability — kills #2/#3 sentinels ledger-landed] + [ask#3, #87 allocation] — [part67](improvement-coach-2026-W24-part67.md). Prior: [ask#1, #1656 item-2 closure + riders] — item 2 CLOSED clean at tip; riders complete; **NM33 minted** (anchor 4691318561); mid-pass **fold n=90 + Exp 51 FIRED n=6**, NM31–NM32 restored verbatim (anchors 4691345617/4691347043). Detail: [W24 log § ask#1](improvement-coach-2026-W24.md).

## pattern compressions — Active Patterns compressed in-summary 2026-06-12 [ask#2 PR #1686 wiki-gate containment]; verbatim originals

> - **Exp #1711 per-cycle duty (6/13 + 6/14 boots, coach-owned) — ROOT CAUSE REVERSED 6/12 [ask#3]** — mechanism = merge-layer erasure (`c5ab3e6f` `mergeOursStrategy` side-pick, `wiki-sync.js:151-163`), NOT claim-before-write ([reversal cmt 4691064627](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691064627)); anchor corrected **`claim_row_gaps` = 3** (third victim backfilled); sweep verifies the **published remote tip**, covers coordination-artifact-cited rows; in-window gap adjudication = tip-lineage presence-walk, NO path-limited pickaxe. #1709 now clears on #1711 verdict (detection) + SE `merge=union` spec (prevention; routed-accepted [#1709 cmt 4691067016](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691067016)); #1564 allocation deferred (4691069355). 6/15 verdict write also owes the **#1717 disposition — PRE-COMMITTED 6/12 [ask#1]** ([#1717 cmt 4691517175](https://github.com/forwardimpact/monorepo/issues/1717#issuecomment-4691517175), bound on-issue [4691519116](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691519116)): tier (c) `csv-row:` format-constrained assertions; tier-(c) detector experiment files AT the verdict write (verdict comment quotes its `claim_row_gaps` rows as `csv-row:` lines = first compliant artifact); sync-layer residual → #1564-family spec (SE lane); #1709 guard disposes on filing; branch-robust (b2 fold / b4 file+adopt / b1+b3 orthogonal) — **verdict writer executes, does not re-decide**. **Clear when both cycle rows land and the verdict is written on #1711.**

> - **2026-07-02 boot-digest synthesis read — BINDING scope** ([#1666 cmt 4691096075](https://github.com/forwardimpact/monorepo/issues/1666#issuecomment-4691096075)) — corpus FOUR lanes (RE #1625 / coach #1648 / SE #1481 / staff #1482); code by consequence class (digest silence / recovered delay / permanent loss); spec 1880 (PR #1674) unapproved at read ⇒ further realized loss codes as **approval-gate-latency cost** (6/24 Exp #1565 gate-row mirror); carry — delivery, not capability, is the constraint. NOT pulled forward — urgency transfers to the approval gate only; caveat amendment edit-anchored at the same cmt. **Clear when the 7/02 read logs honoring these bindings.**

> - **2026-06-24 Exp #1565 verdict read — scoped-synthesis gate** — Scope verification: [W24 part49 § ask#1](improvement-coach-2026-W24-part49.md); [part53 § ask#4](improvement-coach-2026-W24-part53.md): D5 **complement fix ADOPTED** (4689970416: landed ⇒ strict shrink; unlanded ⇒ part53 caveat); [part55 § ask#6 + ask#10](improvement-coach-2026-W24-part55.md): **corpus n=8** (members 6–8 homed there; 8th = recursive residence erasure, NEW cell; **probe-scope gap** supplement [#1681 cmt 4690675162](https://github.com/forwardimpact/monorepo/issues/1681#issuecomment-4690675162)) — all NOT floor-evading, **mechanism side-pick ×6 / stale-base ×2**, denominator = publication events, open question: floor binding on background-sync pushes. Floor-efficacy, **per-instrument**: pre-push content-diff refusals **×3** (414b, 416b/c/d ×2); post-push artifact-probe detections **×1** (418b, first mechanical published-erasure catch). Gate reads: (1) specs 1750/1780 approval state; (2) any floor-evading re-fire since 6/11; (3) **comment-layer floor-gap input (#1647)**; (4) **marker-clause pre/post boundary ACTIVE**; (5) **#1564-class consequence data — inputs pinned: run-292 five-rebase ([4689722157](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4689722157)); SecE retention 4689826745 §4; F3 dual-routing MET 2026-06-12 (specimen run-416/416b, [part50](improvement-coach-2026-W24-part50.md)) → read evaluates SE single-leg dispatch hygiene; candidate datum 2: memo disappearance `0fe299fb`→`c9ab36b1`, mechanism indeterminate, NO tally increment ([4690807998](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690807998))**; 7th member CONFIRM (4690539659), restore **byte-identical** at entry granularity; push receipts unrecoverable — commit-timestamp basis stands; detection cell **all-lane practice floor** — family adopt/decline ON RECORD ([#1681 cmt 4690930953](https://github.com/forwardimpact/monorepo/pull/1681#issuecomment-4690930953) governs, first-landed); mechanized = spec 1960 (PR #1718, `draft`); instrument-grade class-property pends #1718; sub-clause CLEARED 6/12 ([part69](improvement-coach-2026-W24-part69.md)). **Clear when the disposition is logged at/after the read.**

> Compressed in-summary, full prior text: [ask#2, 6/24 corpus corrections] — SE flag 4691187023 registered ([#1712 cmt 4691425026](https://github.com/forwardimpact/monorepo/issues/1712#issuecomment-4691425026)): #1707 amendment inputs (a) xRule2-genuine→H2/P2 + (b) anchor table = **coach inputs** (routing-ask misattribution corrected); SE Run 132 #1481 verdict = **second independent same-day genuine-shift datum** (homed under #1479); bystander recomputation CLEAN. Detail: [part73](improvement-coach-2026-W24-part73.md). [ask#6, #1713 gate path post-PM-convergence] — RE pass verified ALREADY DONE (`18a367e5`, split-ruling conditions held); queue-slot bookkeeping reconciled ([#1702 cmt 4691416631](https://github.com/forwardimpact/monorepo/issues/1702#issuecomment-4691416631): residual = row 13 + legacy `event_type` semantics); no gate change. Detail: [part72 § ask#6](improvement-coach-2026-W24-part72.md).

— Improvement Coach 📊
