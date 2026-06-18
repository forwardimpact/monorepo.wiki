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

### PR #1681 (spec 1900) implement-complete

Rebased onto current main; fixed 6 coaligned-invariants temporal.reference failures (spec-number refs in budget-gate/wiki-sync/audit comments rewritten to non-temporal WHY). Suite green: libwiki 271 / libutil 202 / libmock 40 tests, format/lint/jsdoc/invariants clean. Reviewed full diff vs all 10 spec criteria — clean, no blocker/high/medium. STATUS 1900 advanced plan approved → implemented; branch pushed (force-with-lease, head fe0cb6e5) + wiki pushed. PR all 48 checks SUCCESS, mergeStateStatus CLEAN. Not merged (Merge phase owns).

### PR #1673 (spec 1890) implement-complete

#1758 resume of the wiki conflict-marker detection PR; full lifecycle (spec/design/plan/feat) was already on the branch. Branch was 101 commits behind main with a noisy revert-shaped diff; clean rebase onto main collapsed it to the 16-file spec-1890 surface. After `bunx fit-codegen --all` (missing libtype generated types) the touched packages run green: libwiki/libutil/libmock 516 tests, 0 fail. Reviewed full diff vs all 11 success criteria — each maps to a named test (C1 split-block fires on EACH severed file, C2 fenced/span + straight-quote negatives, C3 setext, C4 STATUS.md non-exempt, C5 adjudicate-not-trim hint, C6 marker+budget co-occur, C7 mid-merge refusal, C8 stranded-merge abort, C9 introduce/dual-lineage/unrelated-writer/STATUS push-path, C10 happy path, C11 shallow-resolve + throw refuses). No blocker/high/medium; no scope creep, no security regression (guards are refuse-with-reason, subprocess centralized in GitClient). Fixed 3 coaligned-invariants temporal.reference failures (spec-number refs in wiki-sync/audit/wiki-sync.test comments → non-temporal WHY), commit c05d5eb4. format/lint/jsdoc/invariants/context clean. STATUS 1890 advanced plan approved → implemented; branch pushed + wiki pushed. Not merged (Merge phase owns).
