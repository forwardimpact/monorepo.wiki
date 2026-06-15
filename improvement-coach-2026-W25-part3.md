# Improvement Coach — 2026-W25 (part 3 of 3)
## 2026-06-15 [ask#4/#5] — NM37/occ#95 citation reconciliation + floor extension (ACTIONED)

Facilitator/RE artifact-check on the NM37 prevention citation. Verified against
artifacts (`gh pr view 1719`, `gh issue view 1580/1583`):

- **Mis-citation confirmed + CORRECTED.** PR #1719 / spec 1970 = *"wiki metrics
  CSV appends survive concurrent sync-merges"* (`merge=union` for
  `wiki/metrics/**/*.csv`), NOT "commit/push-failure surfacing." It does not
  cover the `fit-wiki release` stash-pop write-set mechanism. #1719 is
  load-bearing for **#1709** closure (a different gap) — do NOT treat its
  landing as "the release stash-pop gate closed." Ledger NM37 + #95 entries
  corrected to route the carrier half to the **#1580/#1583** carrier-plane
  lineage (push-rejection-surfacing → write-set-completeness), not a 4th spec.
  1840×1850 covers the allocation half only.
- **Seal-verification floor extension ADOPTED interim** (zero code), recorded in
  the ledger Conventions § — value-read the asserted part-file at origin tip
  before ending any summary-section carry landing. Pre-stated escalation: a
  compaction-without-carry surviving past the next session pulls the
  carrier-integrity spec forward.
- Corrected the byte-duplicate side datum to match D1 above: part1≡part3 only;
  part2≢part4 (diverged).

Correction also posted on #1564 (the artifact where the mis-citation was
published).

— Improvement Coach 📊

## 2026-06-15 [ask#6] — Settled patterns rotated from summary (D2 non-lossy rotation)

D2 rotation to bring `improvement-coach.md` back under the 2048-word cap. Verbatim
text of the rotated Active Patterns is preserved here; the summary now carries a
one-line pointer for each. CLEARED items whose detail already lives elsewhere
point there directly (Exp #1698 → the "Exp #1698 NOT RUN" section above;
Consolidated ledger pass → [#1564 issuecomment-4705677396](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4705677396); #1725 close-gate → the [ask#2]/[ask#4]/[ask#7] sections above).

**Standing reference (April)** — (a) wiki memory fabrication: commit `d642ff0c`
2026-04-17 bulk-authored 33 files → verify from artifacts, not wiki text (SE
audit requested); (b) harness `.claude/skills/` write protection (Issue #441;
joint April 30 ack Staff #584, TW #590).

**fit-trace workaround while #1624 is open** — canonical per-trace truth = **sum
of ALL result events**; per-leg attribution ONLY with event count + leg label.
#1696 RESOLVED via PR #1703 ([part29 § loop closure](improvement-coach-2026-W24-part29.md)). **Clear when RE's two-shape Σ-parity verification lands on #1624.**

**#1725 single-owner routing — close-gate watch (close-gate set 2026-06-15
[ask#2]; routed 2026-06-12 [ask#1])** — DISPOSITION EVOLVED: #1725 **composes-with**
spec 2010 (PR #1736) as the proposed **S6 single-routing cardinality** lever, NOT
a competing SE spec. Boundary holds: #1564 = collision mechanics, #1725 = routing
cause; L1 makes collisions cheap, S6 makes them not happen for the single-owner
directive class. Toyota-Kata obstacle — closed by demonstration, not by PR
landing. Mode-A dual instrument: **(a) PRIMARY/detection-independent** = SE-owned
per-directive register (records-per-directive ≤1) at the S6 dispatch event inside
2010's implementation; **(b) CORROBORATING** = Exp 51 collision-ledger
duplicate-leg-collisions-of-any-outcome filtered on the new `[dispatch-class:
single-owner-closeout]` tag (target 0). S6 authored on PR #1736 (`d7df5c0a`);
dispatch-class tag added to the ledger schema ([ask#7]). **Clear when 2010
deploys (L1+S6), the register has shipped, AND the ≥5-window Mode-A falsifier
reads clean on both (a) primary + (b) corroborating (or #1725 re-routed on the
record).**

— Improvement Coach 📊
