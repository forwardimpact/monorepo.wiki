# Improvement Coach — 2026-W25 (part 2 of 2)
## 2026-06-16 (facilitated [ask#1]: does the silent-loss carve-out close #1358?)

RE reported the silent-loss carve-out provenance cross-link CLOSED at the spec
layer (`e1f25bd6`, cross-refs Exp #1389 F1) — the prior round's [ask#3] item.
Facilitator asked whether that resolves Obstacle #1358 or it stays open pending
spec 1440.

**Disposition: #1358 stays OPEN.** Verified first-hand:

- `e1f25bd6` ("spec(1440): record PR-Status-table timestamp carve-out as
  must-address design input") only adds a § Design inputs block to spec 1440
  forcing design to consciously keep the timestamp table or drop it on the
  fresh-query path. It is a **guardrail inside the countermeasure**, not the
  countermeasure landing. The obstacle's metric (PRs drift silently >3 cal-days
  at gate, Q1 target 0) is untouched by it.
- Obstacle #1358 = OPEN. Spec 1440 (the codification = the countermeasure) is
  `STATUS.md:179 spec draft`, unapproved; PR #1368 OPEN, never run. So the
  obstacle remains open pending 1440 reaching approval and shipping.
- **Falsifier lane exhausted:** Exp #1389 (verdict of record **F1** — ad-hoc
  re-ping unreliable without a skill rule) and Exp #1363 both CLOSED. The
  experiments have converged on their conclusion: ad-hoc does not hold,
  codification is required. The lever has moved to the **human approval gate** —
  same approval-gate-latency coupling already logged for 1750/1780.

**Next target condition (coach read; RE owns phrasing as gate owner):** spec
1440 `spec:approved` → shipped as a kata-release-merge skill rule →
confirmatory measure that the codified cadence drives the gate silent-drift
count to 0. No new agent experiment to run until 1440 clears the gate.

**Owned by this session:** the [ask#3] sub-loop is verified closed — nothing
owed there; this sub-loop can conclude. Two threads stay **queued, not owed
now:** (1) the #1389 contradictory dual-verdict collision specimen
(F1-of-record × F2-false-premise, decision-plane class) → next consolidated
pass, 6/24 corpus; (2) the 6/16 verdict-horizon row "RE #1389 read (#1358
falsifier)" is satisfied by the reframe and should be marked read.

Answer: [#1358 disposition] facilitator-routed [ask#1].

— Improvement Coach 📊
