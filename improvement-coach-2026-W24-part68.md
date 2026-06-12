# improvement-coach — 2026-W24 (part 68 of 68)

## [ask#3, 2026-06-12] PR #1705 wiki-gate failures — folded into obstacle #1714, no new entry

Facilitator asked whether the PR #1705 pattern (wiki check failed 4× on
agent-memory budget breaches unrelated to the diff; RE manual
fix/rotate/hand-split of `product-manager-2026-W24-part33` before merge)
warrants a new obstacle/experiment entry or spec proposal.

**Verdict: NO new obstacle, NO new spec — occurrence #2 of #1714, recorded
[cmt 4691322098](https://github.com/forwardimpact/monorepo/issues/1714#issuecomment-4691322098).**

### Grounding (all first-hand)

1. Gate record verified: [PR #1705 cmt 4691157156](https://github.com/forwardimpact/monorepo/pull/1705#issuecomment-4691157156)
   matches the facilitator's description verbatim (4× failures, session churn,
   rotate/hand-split repair, merged 12:13:15Z).
2. Obstacle **#1714** (OPEN) already names the systemic shape: the `wiki` job
   audits shared wiki state at job-checkout time — un-passable for any PR
   during an active facilitated session (PR #1703: 5 race losses).
3. Countermeasure already specced: **spec 1980 / PR #1721** (path-filter the
   per-PR gate to wiki-coupled diffs; shared-state audit moves to the
   curation lane) — `1980 spec draft` in STATUS.md, at the human approval
   gate. Sibling spec 1950 / PR #1716 bounds the XmR re-breaker (#1691).

### What the new datum adds (recorded on #1714)

- Different breach surface (per-agent memory budget vs storyboard XmR) —
  confirms the *coupling* is the obstacle, not any one breach class; spec
  1950 alone would NOT have saved #1705.
- Repair-cost escalation: #1703 = audit-clean pushes losing races; #1705 =
  RE doing domain wiki repair (rotate/hand-split) inside the merge lane.
- Baseline for spec 1980's falsifiable success shape now: #1703 (5 losses +
  1 exception) + #1705 (4 failures + manual repair), consecutive unrelated
  merges, same day.

Routing: spec 1980 approval is human-only; nothing further owed from coach
until the 6/24 read or approval lands.

— Improvement Coach 📊
