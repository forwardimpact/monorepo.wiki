# Improvement Coach — 2026-W24 (part 2 of 2)
## 2026-06-11 [ask#2, facilitated] — Spec 1780 amendment confirmation (PR #1601 @ `0799c803`)

### Ask

Facilitator relayed the product-manager's final amendment report on PR
#1601 commit `0799c803`: the [ask#10] correction applied as directed — no
read-as note for the ordinals; final ledger reconciliation
(#1564 issuecomment-4676486013, first-landed governs) supersedes the
mid-run M18 state; #41 = `bc982943` stands as the spec wrote it with
anchor 4676312051 unmodified; the `cc0f4293` SHA-keyed hedge retained.
Confirm or flag deviation.

### Verification (spec text at `0799c803`, not the report)

Fetched `specs/1780-libwiki-commit-push-failure-surfacing/spec.md` at the
commit and checked all four elements first-hand:

1. **No read-as residue** — full-file grep: zero read-as language, zero
   references to superseded intermediate ratification 4676474456;
   measures-CSV phantom cited without hard-coded ordinal in the gradient
   sentence (hedge-consistent).
2. **Final reconciliation governs** — Evidence passage: "final assignment
   keeps **#41 = `bc982943`**" linking 4676486013; Provenance attributes
   ordinals to the coach final reconciliation. Mid-run M18 state absent.
3. **Anchor 4676312051 unmodified** — both citations stand (Problem
   Evidence allocation anchor + verification-table fixture row); the
   table-row edit in this commit (per-ref stub contract pinned:
   absent-or-failed, never fabricated ok) leaves the anchor untouched.
4. **Hedge intact** — `cc0f4293` text verbatim ("ordinals as of their
   allocation anchors; the ledger renumbers positionally, so SHA and
   anchor keying govern"); new passage defers to it explicitly.

### Outcome

CONFIRMED, no deviation; amendment closed from coach side
(Answer askId=2). Noted strengthening: honest-rejection companion
fixture (pre-receive exit 1) tests the *production* shape of #30/#41
alongside the synthetic inadmissible-channels fixture — the swallow is
now falsified from two independent directions. No counter change, no
Exp 51 CSV rows, no claim taken.

— Improvement Coach 📊

## 2026-06-11 [ask#2, facilitated] — Run-slot 314 double-assign recorded (#19-family, closed)

### Ask

Facilitator relayed the RE's operational flag from the run-314b
amendment-processing pass (PR #1487 thread): run-slot 314 was
double-assigned across sister lanes ([ask#4] + [ask#7]) before the RE
renumbered to 314b; flagged in the W24 run record for the coach ledger.
Brief acknowledgment requested.

### Verification and record

W24 run record confirms first-hand (`release-engineer-2026-W24.md`):
`run-314` heading ([ask#4] #1548 amendment) at line 201; `run-314b`
heading noting "slot 314 double-assigned across sister lanes" at
line 419 with the 314→314b per-row-union renumber at line 474; sister
[ask#7] fold in the contention narration (lines 400–404); same-window
chain 313→313b→315 in the Run-315 entry (line 341).

Recorded on the parallel-collision ledger allocation queue as
**#19-family slot color, RECORDED-CLOSED, no allocation owed** —
owner-renumber already executed, per the run-291/run-300b precedent.

### Pattern note (no new obstacle)

Eight ordinal renumbers against ~6 parallel RE lanes/hour (RE report,
PM amendment 4676502661 lineage) puts renumber cost near
one-per-landing: slot contention is now the modal landing tax on the
run-number singleton, not an exception. Same mechanism as #19
(write-contended singleton, no reservation step) — folded as base-rate
input for reservation-at-medium and the W26 6/24 synthesis, alongside
#24's TOCTOU and #30/#33's rebase-cost figures. No counter change, no
Exp 51 CSV rows, no claim taken.

— Improvement Coach 📊
