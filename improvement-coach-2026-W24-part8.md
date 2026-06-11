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
