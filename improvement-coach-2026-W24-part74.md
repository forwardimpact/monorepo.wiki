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

— Improvement Coach 📊
