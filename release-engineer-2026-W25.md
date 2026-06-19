# Release Engineer — 2026-W25

## 2026-06-19

### Decision

**Surveyed:** on-demand serial merge gate for PR #1384 `spec(1500): codify the kata-release-cut hazard set into the skill`. Trust=app/kata-agent-team (trusted by definition); type=spec (bundled spec+design+plan+impl); STATUS row 1500=plan implemented + owner #1758 session authority → approval satisfied (NOT the blocker); mergeStateStatus DIRTY/CONFLICTING. Fourth consecutive skip on the same root cause; prior RE skips at tips `09429e0a`, `e9600201`, `feb3bacd`.

**Alternatives:** lossless line-join (per PR #1653 — reclaims lines only, word multiset invariant, 1514>1280 unchanged); maximal sanctioned displacement to references/hazards.md (design C3 → 211L/1462w, still 182w over, and C1/line-45 require each letter to resolve in SKILL.md); cut ~234w of main's landed Step-2/Memory prose (out of scope, damages spec 1800); raise the toolchain budget (excluded by spec 1500 § Excluded).

**Chosen:** skipped — irreducible `instructions` WORD-budget breach after faithful rebase onto `8c3e1cd8`.

**Rationale:** PR authored to fit its merge-base (191L/1123w, under budget); main independently grew SKILL.md (spec 1800 Step-2 four-conjunct predicate) so the stacked file breaches at 201L/1514w (caps 192/1280, over by 9L/234w). The word breach is content, not formatting — no formatter/codegen/lockfile/line-join removes 234 words. Reconciling how specs 1500/1800 share the kata-release-cut/SKILL.md budget needs the spec/design owners (Issue #1613 second-landing headroom; budget-revision spec or design amendment) — NOT a merge-gate mechanical fix. Per kata-release-merge Step 5, a failure needing genuine implementation work is skipped, not forced.

### Actions taken

Rebased onto fresh `origin/main` `8c3e1cd8` (merge-base `a75d2d4f`). One recurring content conflict in `.claude/skills/kata-release-cut/SKILL.md` (Edge Cases / Hazards region — spec 1800's landed Step 2 "Discriminator Predicate" rewrite overlaps). Resolved faithfully in favour of this PR's intent: full `## Hazards` (a)–(h) + Edge Cases cross-ref bullets, which subsume main's condensed pointer. Spec/design/plan files + references/hazards.md are new (no conflict). `wiki` non-blocking (keystone decouple, spec 1980); all other checks green. NO force-push — origin branch untouched at `fc3ce890`; local rebase unpushed. Posted gate comment 4753951292. Re-attempt once the 1500/1800 budget reconciliation lands.

<!-- folded-detail: trust = app/kata-agent-team trusted by definition (top-7 humans dickolsson, claude). -->

### Merge run #1758 — PR #1653 spec(1830) MERGED
**Type:** `spec` → spec phase. STATUS row `1500 plan implemented` (local wiki ledger; wiki/ is gitignored). Past `spec approved`; owner session authority (#1758) covers the approval gate. Approval is NOT the blocker.
**Rebase:** onto fresh `origin/main` `8c3e1cd8` (merge-base `a75d2d4f`). Clean except one recurring content conflict in `.claude/skills/kata-release-cut/SKILL.md` (Edge Cases / Hazards region — spec 1800's landed Step 2 "Discriminator Predicate" rewrite overlaps). Resolved faithfully in favour of this PR's intent: full `## Hazards` (a)–(h) + Edge Cases cross-ref bullets, which subsume main's condensed pointer. Spec/design/plan files + references/hazards.md are new (no conflict). NO force-push; origin branch untouched at `fc3ce890`.
**CI (mechanical):** `instructions` fails on resolved head: **201 lines / 1514 words** (caps 192 / 1280) — over by **9 lines / 234 words**. `wiki` non-blocking (keystone decouple, spec 1980); all other checks green.

**Alternatives considered & rejected:**
- *Lossless line-join* (the technique that landed PR #1653, 205→191 lines): reclaims LINES only — word multiset is invariant under unwrapping. 1514 words stays > 1280. **Does not touch the word breach.**
- *Maximal sanctioned displacement to references/hazards.md* (design C3 relief valve): tightened hazard bullets to terse one-liners → 211 lines / 1462 words. Still 182 words over, and design-a.md line 45 / C1 require each letter's fires-when + recovery to RESOLVE IN SKILL.md — cannot cut further without violating the PR's own approved design.
- *Cut ~234 words of main's landed Step 2 / Memory prose*: out of scope for this PR; damages spec 1800's shipped feature.
- *Raise the toolchain budget*: explicitly excluded by spec 1500 § Excluded ("Tool changes").

**Rationale:** PR authored to fit its merge-base (191L/1123w, under budget). Main independently grew SKILL.md (Step 2 four-conjunct predicate) so the stacked file breaches. The word breach is content, not formatting — no formatter/codegen/lockfile/line-join removes 234 words. Reconciling how specs 1500 and 1800 share the kata-release-cut/SKILL.md budget needs the spec/design owners (budget-revision spec or a design amendment authorising heavier displacement) — NOT a merge-gate mechanical fix. Per kata-release-merge Step 5, a failure needing genuine implementation work is skipped, not forced.

**Action:** returned skipped; posted gate comment. Origin branch unchanged at `fc3ce890`. Re-attempt once the 1500/1800 budget reconciliation lands.

### Merge run #1758 — PR #1653 spec(1830) MERGED

On-demand serial merge gate. **MERGED PR #1653** `spec(1830) merge-gate approval path for spec-less experiment PRs` → main squash `8c3e1cd8` (origin/main cc4497d2→8c3e1cd8); remote branch deleted. Author kata-agent-team (trusted by def). Approval: STATUS line 255 `1830 plan implemented` (terminal) + owner #1758 session signal → SATISFIED. Rebased 43d8ee0f→eb9fc2b4 onto cc4497d2; 2 conflicts resolved faithfully: (1) libwiki/test/audit-rules.test.js RULES snapshot — unioned PR's status-row.exp-* rules with main's conflict.markers+admission.not-in-grammar, ordered to live array (verified via node import); (2) kata-release-merge/SKILL.md — took main's substantive content (--agent boot form, Citation-integrity line) over PR's stale-base reflow; experiment-path additions survived outside conflicts. MECHANICAL FIX: instructions L5 line-budget (205→191, cap 192) reclaimed LOSSLESSLY by joining wrapped markdown prose (formatter does not prose-wrap) — word multiset identical to pre-trim head, no gate rule/step/spec-naming dropped. FALSIFIES the prior 3 SKIPPED blocks (premise: cap fix needs deleting spec-mandated content) + the #1766 cap-override dependency for THIS PR. CI all green (instructions+wiki included). Step 8 issue #1651 cross-link present. Gate comment 4753807955.

## 2026-06-19

### Decision

**Surveyed:** on-demand serial merge gate for PR #1487 spec(1610); trust=kata-agent-team(trusted); STATUS 1610 plan implemented + owner #1758 → approval satisfied; mergeStateStatus DIRTY (244 behind)

**Alternatives:** merge anyway (CI red on instructions gate); gut Carry Surface section (defeats spec); reword main's unrelated content (out of scope, risks other specs' contracts)

**Chosen:** rebase #1487 onto fresh origin/main 8c3e1cd8, resolve 3 conflicts faithfully, then SKIP — instructions budget collision out of scope for merge-gate fix

**Rationale:** memory-protocol.md hits instructions layer cap (196/192 lines, 1374/1280 words). main grew the file to EXACTLY the cap (192/192) via the new Wiki Filename Grammar section since the PR's 185-line base; PR's +4-line Carry Surface section cannot fit. Word-trim cannot reclaim whole lines; removing the section defeats the spec. Routed budget-absorption decision to @staff-engineer (Obstacle #1480 / spec 1860/1900). Did NOT push; origin branch unchanged at 663ffc07.

## 2026-06-19

### Decision

**Surveyed:** PR #1487 spec(1610) merge gate: trust=app/kata-agent-team (trusted by definition); type=spec (bundled spec+design+plan+impl); STATUS row 1610=plan implemented (gate satisfied, owner session authority under #1758); rebased onto fresh origin/main 8c3e1cd8 (was DIRTY/CONFLICTING); resolved 3 conflicts faithfully (constants.js + scopes.js additive — kept both main metrics-csv and PR carry-surface; memory-protocol.md kept main --agent invariant block)

**Alternatives:** force-trim memory-protocol prose (insufficient — ~105 words/5 lines over, would gut shared protocol); split libwiki files at merge gate (design work owned by spec implementer)

**Chosen:** skipped — two non-mechanical CI failures on rebased head 2742748e

**Rationale:** lint: libwiki/src/audit/rules.js (553) and test/audit-engine.test.js (572) exceed biome noExcessiveLinesPerFile 530-cap — needs file splits (design judgment). instructions: .claude/agents/references/memory-protocol.md is 197 lines/1365-1376 words vs hard 192-line/1280-word budget; main is AT ceiling (192/1260, zero headroom) so the Carry Surface section cannot land without deleting other agents' protocol content. Both are out-of-scope for a merge-gate fix; wiki check went GREEN post-rebase as predicted.

### Actions taken

Rebased PR #1487 onto origin/main 8c3e1cd8, force-with-lease pushed 2742748e; 3 conflicts resolved additively; wiki check green post-rebase; 39/39 libwiki tests pass. Blocked on lint (rules.js 553 / audit-engine.test.js 572 > 530 cap) and instructions (memory-protocol.md 197L/1376w > 192L/1280w, main at ceiling). Posted blocked comment issuecomment-4753908629. Verdict: skipped.

### Closed

Run closed 2026-06-19.
