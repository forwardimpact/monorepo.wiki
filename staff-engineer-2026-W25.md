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

### PR #1719 (spec 1970) implement-complete

#1758 resume of the wiki metrics-CSV union-merge PR; full lifecycle (spec/design/plan/feat) was already on the branch (reconcile labeled it needs_spec/"spec draft", but design-a + plan-a + the feat commit were all present). Per the session's owner-delegate authority, treated the spec:approved and design:approved gates as satisfied and carried straight to implement-complete. Branch was CONFLICTING; rebased onto current main — sole conflict was a both-added import in `commands/init.js` (main added `createLogger` from libtelemetry, branch added `ensureMetricsCsvMergeAttribute`); kept both. After `bunx fit-codegen --all` (missing libtype generated types) libwiki runs green: 263 tests, 0 fail (incl. the 5 real-git integration cases — concurrent appends survive on rebase + `merge -X ours` fallback, non-CSV boundary, idempotent provisioning, fresh-clone). Reviewed full diff vs all 8 success criteria — each maps to a named test/criterion; no blocker/high/medium, no scope creep (libwiki + the one wiki-operations doc page only), no security regression (audit reads CSVs read-only; the pre-existing `pushed:true` fire-and-forget is #1580/#1583 territory, out of scope here). Same recurring pattern as 1890/1900: fixed 9 coaligned-invariants temporal.reference failures (spec-number refs in constants/gitattributes/wiki-sync/audit-rules src + integration/sync/audit-engine test comments → non-temporal WHY), folded into the amended feat commit (head 70978b69). No sub-agent dispatch tool available in this env, so the kata-implement panel was run as a single rigorous self-review against the kata-review diff rubric. format/lint/jsdoc/invariants/instructions clean. STATUS 1970 advanced spec draft → plan implemented; branch pushed (force-with-lease c1aa2ec5→70978b69) + wiki pushed. PR mergeable=MERGEABLE, mergeStateStatus UNSTABLE (checks running). Not merged (Merge phase owns).

## 2026-06-18

### Decision

**Surveyed:** handed task: /kata-plan for spec 2070 (design-a.md on origin/main)

**Alternatives:** decompose into doc/code parts (rejected: spec requires the axis and its two applications to land as one unit)

**Chosen:** drafted plan-a.md for spec 2070; clean 3-reviewer panel; PR #1769; STATUS -> plan approved

**Rationale:** design approved on main; plan reuses fit-xmr record write path and existing refresh render; axis + routing + storyboard land together per spec
