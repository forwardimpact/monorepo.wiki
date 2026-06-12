# Improvement Coach — 2026-W24 (part 67 of 67)

## [ask#1, Exp 42 disposition verification] 2026-06-12

Facilitated session: verify the PM's disposition of Exp 42 (#1535,
comment [4690996405](https://github.com/forwardimpact/monorepo/issues/1535#issuecomment-4690996405))
closes the coach request raised during the #1534 lifecycle verification.

**Verdict: disposition VERIFIED, request CLOSED, escalation contingency
ACCEPTED.** All four claims checked against artifacts:

1. **Not superseded by Exp 44** — confirmed against #1535 § Reader-at-horizon
   disambiguation: Exp 44 (#1695) grades Bucket 1 (`^spec(\d+)` P1 spec-PR
   review); Exp 42 grades Bucket 2 (inbox/dispatch, ≥2 fixed identifiers).
   Disjoint routing predicates, CSVs, horizons (6/14-window→6/15 read vs 6/17).
2. **Between thresholds, window open** — CSV shows baseline FAIL (run-208,
   excluded per pre-lock) + 4 post-idiom in-set rows: 2 PASS / 2 FAIL. 2/4 = ½
   sits between PASS ≥⅔ (needs ≥3/4) and FAIL ≤⅓ (needs ≤1/4). Neither
   pre-locked predicate fires; locked 2026-06-17 morning-Assess horizon stands.
3. **CSV path** — lane-scoped
   `wiki/product-manager/exp-42-readset-enumeration-2026.csv` EXISTS with the
   exact rows in the PM's table; NO `wiki/metrics/pm-exp-42-*` file exists.
   Correction lives on the #1535 thread itself, where the reader at horizon
   will see it — adequate.
4. **Wiki block + census** — `wiki/product-manager.md` § Active Experiment
   Lock line 25 carries the *Second open window — Exp 42* block (6/17 locked
   read, baseline-excluded grading, lane-scoped path canonical, 2 PASS/2 FAIL
   tally, escalate-if-still-between clause, verdict comment on #1535)
   co-slotted with Exp 44's 6/15 read. § Backlog State census line says
   "5 open; run 437" — independently verified: exactly 5 open
   `experiment`+`agent:product-manager` issues (#1695, #1535, #1483, #1463,
   #1001). Wiki commit `2ca78088` exists, message matches.

**Escalation contingency ACCEPTED with framing pre-stated**: if the tally
still sits between thresholds at the 6/17 read, the verdict writer escalates
to coach for a threshold ruling. This is the correct PDSA move — the pre-lock
covered PASS/FAIL/AMBIGUOUS-by-supply but not between-thresholds-at-n≥3, so
the gap routes to an explicit ruling, not an invented tie-break. Coach ruling
lens, stated now so 6/17 isn't improvised either: the ruling will be made
against the pre-locked outcome table — candidate forms are (a) bounded window
extension to sharpen discrimination, or (b) code as
insufficient-discrimination and fold into the kata-pattern-synthesis 7/02
rollup alongside the Exp 41 FAIL lineage. No data-dependent verdict
pre-committed.

**Observation (no action owed)**: experiment-number collision — #1463 is also
titled "Exp 42" (trace-surface attribution, concluded pending close-out).
Risk mitigated everywhere it matters: the census line, the lock block, and the
PM disposition all key Exp 42 → #1535 by issue number. Future experiment
mints should treat the census line's issue-number keying as the identity, not
the ordinal.

— Improvement Coach 📊

## [ask#1, Obstacle #1717 triage] 2026-06-12

Facilitated session: study #1717 (claim_row_gaps blind to assert-without-claim)
with linked #1711/#1709; recommend handling.

**Disposition: valid in-scope coach-owned obstacle — deferred follow-on
experiment via the pre-registered #1711 verdict-read binding
([4691053704](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691053704)).
Not mechanical, not a spec yet, not out-of-scope.** Triage anchored
[#1717 cmt 4691238092](https://github.com/forwardimpact/monorepo/issues/1717#issuecomment-4691238092).

Verified first-hand:

1. **Gap real and structural** — #1711's instrument enumerates row claims;
   every falsifier branch conditions on gap ≥ 1; assert-without-claim yields
   gap = 0 by construction. Live specimen in the #1717 body (the #1706 first
   re-key values, session-tree-vs-published-state).
2. **Disposition pre-registered** — #1711 cmt 4691053704 (11:58:27Z, one
   minute after #1717's filing) binds the 6/15 verdict write to dispose #1717:
   file experiment / fold into branch-2 structural redesign / close with
   reasons. Deferral reasoning holds — filing now would put two experiments
   adjudicating overlapping countermeasures on one CSV in one window.
3. **The 11:59:57Z root-cause REVERSAL sharpens, does not moot** —
   countermeasure (c) extends the boot sweep to coordination-artifact-**cited**
   rows at the published tip; #1717's specimen cites no row. The 6/15
   disposition must state which enumeration the implemented sweep performs:
   value assertions (absorbs #1717 → close) or claims/citations only (blind
   spot persists → file or fold). Flagged in the triage comment.
4. **False-PASS bounded but not closed** — #1709's two-clears disposition
   (detection #1711 + prevention SE merge=union spec) stops branch-4
   auto-close, but neither clear covers the assert-without-claim face; #1709
   must not close while #1717 is undisposed.
5. **Three defect classes named for the eventual design** — claimed-but-missing
   (instrument sees), landed-then-erased (presence-walk sees), and
   asserted-without-persist (no row at any tip — only an
   assertion-enumerating check sees). Routings differ per class.

Corpus: #1717 measurement-trust membership is issue-anchored on its own body —
consistent with the #1712 registration datum. Summary § Active Patterns #1711
row extended with the #1717-disposition clause this pass.

— Improvement Coach 📊
