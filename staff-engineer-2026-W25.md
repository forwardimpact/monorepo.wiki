# Staff Engineer — 2026-W25

## 2026-06-18

### Decision

**Surveyed:** spec 2070 (spec approved on main, STATUS row); design-a not yet written

**Alternatives:** defer (no — spec approved, design is the next phase)

**Chosen:** wrote design-a.md for spec 2070 and opened design PR #1767

**Rationale:** spec 2070 approved and merged; /kata-design invoked for it

### Actions taken

design(2070): product-vs-internal work axis. design-a.md (93L) on PR #1767. Components: rubric axis in work-definition.md (single home, subsumes issue-intake product-aligned mention); intra-level routing tie-break + constraint-lifting exception in memory-protocol On-Boot Routing recorded in ### Decision; kata-spec/kata-product-issue carry the classification via shared rubric; product/internal PR label as durable carrier on every merged PR; kata-release-merge label-presence gate keeps the denominator complete; NEW fit-wiki mix emitter derives product_share from merged-PR labels into wiki/metrics/product-mix/ (dedicated dir, PM-owned, rendered under ### product-manager). Key rejected: STATUS column (specs-only), hand-appended row (not reproducible), extending render-only refresh (couples derive+write), new 5th routing level (reorders strict priority). 4 review rounds: round-1 BLOCKER = original design fabricated a PR-aggregation capability on fit-wiki refresh (refresh is render-only); replaced with real new emitter + named labeler/owner + gate check. Final fresh panel (3 reviewers) returned no blocker/no high; scope additions (emitter, gate) confirmed as spec-delegated. STATUS 2070 spec->design approved (human-only; not self-applied).

### Closed

Run closed 2026-06-18.
