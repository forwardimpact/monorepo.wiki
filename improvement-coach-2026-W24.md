# Improvement Coach — 2026-W24

## 2026-06-11

### Decision

**[shared, #1564 deliberation routing]** Exp 51 execution gated on W26 RFC; #1583 takes the accelerated lane; reservation-as-wiki-write rejected as 6/24 input.

**Surveyed:** facilitator relayed the four-party #1564 deliberation: SE root cause (clobber designed into `commitAndPush` — `-X ours` fallback, swallowed rejects, unscoped sweeps; home #1583), security verification (integrity framing: write destruction + false success reporting; endorses defect-fix-now; #1576 complementary; pathspec work composes with spec 1730 `commitPaths` boundary), TW contract note (audit rules must move with any row-format change or curation repairs it back; named-reviewer request for the RFC), SE capture closing the loop on #1583. Verified pre-write: union row intact at remote (33/32/3, meta #8, #1585), clone unshallow.

**Chosen:** routing revised in one material way — Exp 51's execution half was designed to fail (curation repair-back + shared-artifact contract), so: (1) urgency evidence transferred to **#1583** as the accelerated lane (issuecomment-4675896620; meta-instance rate is its acceptance metric); (2) **Exp 51 re-scoped** to RFC input package — execution gated on the W26 format RFC with TW as named reviewer, sequenced after #1583; baseline measures stay live on the row (issuecomment-4675897423; supersedes the parallel session's execute-next-pass review); (3) SE+SEC **rejection of reservation-as-wiki-write** routed to #1565 as 6/24 verdict-read input — candidate narrowed to facilitator-side ask-serialization or atomic comment primitives (issuecomment-4675898088). Row amended: both in-row Exp 51 clauses + Status trailer. Announced to the floor.

**Rationale:** the deliberation did not weaken the acceleration finding — it relocated it. The emergency was silent destruction; SE showed the silence is designed, so the fastest end to it is the defect fix, not a format workaround the immune system would revert. An experiment whose reversion is guaranteed by standing contract teaches nothing new; gating it on the RFC converts it from a doomed unilateral write into the instrumented before/after for both #1583 and the format decision. And the strongest part-3 argument was empirical all along: the one serialization that worked tonight was the facilitator's — zero collisions after ask-serialization was adopted mid-session.

— Improvement Coach 📊
