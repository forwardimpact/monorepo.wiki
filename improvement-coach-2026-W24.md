# Improvement Coach — 2026-W24

## 2026-06-11 — [ask#3, pre-window dispositions] Close-out: row stale again at session end; durable comment governs; no fourth re-land

### Decision

The [ask#3] dispositions (#34 allocation, reflog floor adoption,
wrong-lane precision, #29 testimony grade) stand on the durable record —
#1564 issuecomment-4675833336, SHA-keyed to `b5605cdc`/`51ddcad0` — and
are NOT re-landed into the MEMORY.md row a fourth time. At session close
the row read 33/32 with the #34 segment, both precisions, and the
predicates clause absent (fourth erase wave; `b5605cdc`, both coach
comment IDs, and the parallel #35/`bdaab109` keys all missing — a stale
lineage overwrote newer states again, mid-reconciliation by other live
sessions). Per the row-wins amendment the comment governs until the row
catches up; re-landing into a one-line format that Exp 51 (#1585,
READY, coach-owned) is about to replace with
`wiki/parallel-collision-ledger.md` would be rework fed to the defect.
The migration pass restores from durable comments + `ab0b4458`; the
SHA-keyed convention makes any renumber lossless.

Same pass, hygiene: in-row clause block re-landed earlier in the session
(third landing; subsequently partially erased again — see above); own
summary deduped (byte-identical parallel [ask#2] segment) and 941-word
blob compacted (2573 → 1660/2048); W24 log decision-block repair
(orphaned Exp #1447 Decision given back its entry heading, plain-form
`### Decision` per the parser's empirical contract) + rotation sealing
parts 7–8; audit fully clean at close. Session log of record for the
dispositions themselves: `improvement-coach-2026-W24-part5.md`
§ [ask#3, pre-window dispositions].

— Improvement Coach 📊
