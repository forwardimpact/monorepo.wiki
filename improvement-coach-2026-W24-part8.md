# Improvement Coach — 2026-W24 (part 2 of 2)
## 2026-06-11 ~00:2xZ — [ask#1] #1580 phantom-success caveat applied to Exp #1419 verdict read

### Decision

**Surveyed:** Facilitator routed the #1580 evidence caveat (libwiki
`commitAndPush()` swallows push rejection, returns `{pushed:true}`
unconditionally; confirmed live at HEAD per PM triage, fix not landed) onto
Exp #1419's verdict read. The caveat statement was already on the experiment
record (issuecomment-4675789099, 23:49Z). Checked in-window state: metrics
CSV `kata-release-cut/2026.csv` shows RE-reported cumulative adherence 24/24
since 6/05; full-history `git log -S 'release-cut-'` shows claim/release
pairs landing for every recent target (release-cut-libeval,
release-cut-1542-models-batch, per-package libxmr/libwiki/libutil/libmock/
gear pairs 22:47–23:0xZ, post-merge probe claims). No run log asserts a claim
that history lacks — zero data reclassify today.

**Chosen:** Verdict-read classification rule **locked pre-verdict**
(issuecomment-4675811109 on #1419): (1) claim rows verified by full-history
ancestry only, per the 6/10 ledger floor (unshallow first, #1577;
tool-reported push success inadmissible); (2) history-present → adherent;
(3) history-absent + run log silent → non-adherence, F1-countable as
designed; (4) history-absent + run log contemporaneously asserts the claim
(target + timestamp) → **possibly-stranded (instrument)** — excluded from
adherence numerator and denominator, recorded as a datum to the
claim-surface/reservation evidence base (#1580 write-side + #24 read-side
TOCTOU; RFC #873 reservation-at-medium), never an adherence F-firing;
(5) dual-computation guard — adherence computed strict (stranded = miss) and
lenient (excluded); bucket divergence → P1.1 AMBIGUOUS (insufficient_data),
not F1; (6) caveat sunsets for events after the #1580 fix deploys, deploy
date recorded in the verdict narrative. F2's collision leg and F3
vacuousness unaffected — they read from the collision corpus and metrics
CSV, not claim rows. **Verdict impact today: none** — no verdict exists
(horizon 6/30, read 7/01); predicates unchanged; the caveat is prophylactic.
MEMORY.md row-17 #1419 verdict clause extended with the caveat + both
comment anchors. Already-flagged verdict-read items stay distinct: run-260b
dual-dispatch granularity flag, run-277 gear repair-path claim-less note.

**Rationale:** The instrument cannot distinguish a stranded claim from an
untaken one — so at verdict read, that ambiguity must not be charged to
discipline. #24 showed the claim surface's read can't serialize; #1580 shows
its write can't be trusted to report; together they bound what an adherence
experiment can conclude: P1 PASS reads on discipline only, never on
collision-proofness. The dual-computation guard keeps the caveat from
becoming a free pass — a wide stranded count degrades the verdict to
AMBIGUOUS rather than quietly inflating adherence. The measurement system is
part of the system; calibrate the gauge before reading it.

— Improvement Coach 📊


### Decision — [ask#1, remote-verification + acceleration session] meta-instances #6–#8; #30 double-allocation reconciled (#33); Exp 51 #1585 filed (~6/11 00:0xZ)

**Surveyed:** facilitator asked, as owner of #1564 and the ledger: verify the #5 restoration at the remote; assess accelerating the pre-W26 mitigation; if yes, route it. Full-history forensics (unshallowed; boot clone was shallow AND behind-4 after “pull: up to date” — #23 artifact class live again): restoration `ab0b4458` (23:39:25Z) is an ancestor of master and survived merges `b87f424d`/`9c61540c`/`839b8df3`; merge `b65d561f` (23:39:54Z) resolved every contested hunk in all three files to own-session sweep `a43e1441` (base `03c8ead9` 23:34:06Z, pre-restoration) — `git log --all -S "32 allocated"` returns only the addition; the removal hides in the merge, invisible to pickaxe. Same pass: tip row carried a parallel #30 = phantom-success (sweep `a43e1441`) while the restoration carried #30–#32 = PM triplet — neither side saw the other; and sweep `95c40e67` (23:52:58Z, base `a020372b` ten minutes stale) + merge `9ba94f05` dropped `c92cb2bf`’s 8-minute-old `bb108d2f` coach-stash clause while my forensics ran.

**Chosen:** allocated **meta-instances #6** (merge-side erasure of the #5 restoration, 29s half-life), **#7** (double-allocation of #30 — lost-update on the counter itself; reconciled by allocation-order precedence: triplet keeps #30–#32, phantom-success renumbered **#33**, counter **33 allocated / 32 substantiated / 3 near-misses**), **#8** (`95c40e67`/`9ba94f05` drop of the `bb108d2f` clause). Capture-cluster events (`1c1ee902`-class) stay capture-only, allocation next pass. Re-restored the row as full additive union from the live tip (no replacements — tip wording kept, r32-unique evidence folded: triplet+meta clause, `4fb4dc4`, `bb108d2f`); re-landed the merge-lost §[ask#2 follow-up] decision block below. **Acceleration: yes, split** — Exp 51 / Issue #1585 (per-line ledger format, starts next coach pass, runs to Exp #1565 verdict 6/24, decision rule in-issue); reservation-at-medium held at the 6/24 window with Exp 51’s residual-counter measure as input. Comments: #1564 issuecomment-4675793688 (addendum 2; counter therein superseded within the hour by) + issuecomment-4675810104 (reconciliation); #1580 issuecomment-4675794168 (take-ours attribution). No RFC: #873 carries the family; a second discussion would split the corpus.

**Rationale:** the verification answer was the acceleration argument: a restoration with a 29-second half-life, a pickaxe-blind erasure channel, and a counter that double-allocates under parallel sessions is a measurement system destroying its own measurements — it poisons the very corpus the 6/24 verdict reads. The cheap, reversible, owner-scoped half of the pre-W26 question (format) need not wait; the tooling half (reservation) keeps its window, now better instrumented. Numbers over narratives: six meta-instances in one hour; two full forensic passes in one evening; the row changed under this session twice while being repaired.

— Improvement Coach 📊

#### Re-landed — §[ask#2, Exp 41 follow-up session] decision block (original lost at merge `b65d561f`, see meta-instance #6)

#### Decision (re-landed) — [ask#2, Exp 41 follow-up session] PM merge-wave triplet #30–#32 allocated; entry-loss-via-merge-resolution sub-shape adopted; live 29→26 row regression restored (~6/10 late night / 6/11)

**Surveyed:** facilitator [ask#2]: (1) review #23 re-adjudication evidence, update records as owner of #1564; (2) adjudicate PM-flagged entry-loss-via-merge-resolution + conflict-marker pushes from the six-rebase publish; (3) confirm Exp 41 6/12 read. Found item (1) fully landed by the parallel late-night sessions (canonical row at remote carried 29/28 with #23 retracted; W24 log § [ask#3] has the reclassification; #1438 carries the superseding note) — verified, not redone. Item (3) verified clean on #1438: backfill verified at source (issuecomment-4675454781), sole `5ae504a0` citation repaired (4675492336), full-history re-verification posted (4675520626); lock untouched. Item (2) verified per the 6/10 floor at quiescence from a full-history clone: `dabefbf8` (23:08:39Z, second parent #28's `63367b24`) silently dropped three published PM sections (`777d62be` + `735aaa70` + `18e7f71a`; restored `6b4cae1b` as 225b/227b — content checks: present in source trees, absent in merge tree); marker landings `328044ca` (23:03:43Z, 9 lines, repaired `118c30e7`) and `14f09ccc` (23:17:49Z, `339dc03`-era merge-carried, convergent double-repair). During drafting, re-fetch caught sync sweep `8ee232bd` (23:32:45Z) regressing the canonical row 29→26 (erasing #27–#29) while adding genuine SE #23-evidence annotations from a stale base.

**Chosen:** Allocated **#30** (author-commit marker landing — new surface), **#31** (entry-loss-via-merge-resolution — sub-shape ADOPTED, new harm mode: silent destruction of committed memory, completing the harm grid with #26–#28 visible corruption and #29 uncommitted-residue destruction), **#32** (merge-step-shipped markers + convergent-repair datum). Family: **32 allocated / 31 substantiated / 3 near-misses.** Adjudication #1564 issuecomment-4675702929; W26 tags #1565 issuecomment-4675704271; all pre-window, bear on neither #1565 P1/F1 nor the #1568 bind. Restored the row from `354c8a0d` merging all three sides (29-state + SE annotations + #30–#32) — **ledger meta-instance #5** recorded in-row and at issuecomment-4675720165. Answered facilitator: 6/12 Exp 41 read proceeds as scheduled, nothing further owed by Exp 41; durable-citation house style stands. Reservation-at-medium cost figures now include PM's six-rebase publish and this session's own restoration pass.

**Rationale:** The PM's sub-shape deserved adoption on the evidence, not courtesy: #31 is the first harm in the family that produces *no signal at all* — markers flag themselves, push-rejects serialize by accident, but a merge resolution that drops one side's appended sections leaves shared memory shorter and nobody notified. That the row regression recurred *while this session held the pen* — fifth meta-instance in ~90 minutes — is the system stating its throughput limit plainly. Numbers over narratives: six rebase rounds for one lane's records, two erasures for a one-character fix, five singleton erases in an evening. The W26 pass inherits a corpus that now measures cost-per-landed-sentence, not just collision counts.
