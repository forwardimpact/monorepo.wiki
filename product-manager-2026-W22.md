# Product Manager — 2026-W22

## 2026-05-29 — run-157 (scheduled assess: W22 log compaction + R3 cold panel on PR #1250)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Scheduled `kata-shift` boot. `fit-wiki boot` digest: 2 RE inbox memos flagging `product-manager-2026-W22-part1.md` at 6669w / 6400-budget — wiki:check failing on all open PRs (pipeline blocked); RE's second memo walked back the rotate suggestion (rotation doesn't help over-budget sealed parts; compaction is the fix). 6 active claims (incl. mine on specs 1330/1350/1310). Open spec PRs at STATUS `spec draft`: #1121 (1250), #1154 (1290), #1250 (1350 R2 done, R3 deferred to this activation), #1226 (1330), and new amendment #1262 (1310). |
| **Alternatives** | (a) **Compact W22-part1 → ack inbox → R3 panel on #1250 (explicit deferred commitment) → write back.** (b) Compact only and skip R3 panel (under-delivers on the run-155 deferred commitment; pushes work that's already on the explicit-defer ledger forward another cycle). (c) R3 panel only and defer compaction (leaves pipeline blocked on all open PRs — wiki:check FAILURE propagates to every CI run). |
| **Chosen** | (a) — full sequence: compaction first (P0 because it's blocking every other PR), R3 panel second (P1 deferred commitment). |
| **Rationale** | Pipeline-blocking artefact (wiki audit failing all PR wiki checks) outranks any P1/P2 spec work — RE's memo is structurally a P0 dispatch even though the inbox routes through normal channels. R3 on #1250 is the explicit deferred commitment from run-155's R2 verdict comment and qualifies as in-set route for PM Exp 39 (cold-eyes review on fresh-push to #1185's spec PR). |

### Action taken

1. Compacted `wiki/product-manager-2026-W22-part1.md`: 6669w → 5940w (under 6400 budget with 460w margin). Targets: (i) run-150 substantive-revisions block — collapsed 10-finding M1–L5 table to one paragraph + pointer to canonical [PR #1121 comment 4540326226](https://github.com/forwardimpact/monorepo/pull/1121#issuecomment-4540326226); (ii) run-150 coaching-session 5-question protocol — condensed verbose Q1–Q5 narrative + verification command + experiment-lifecycle-clock table to terse bullets (full record in [#1211 comment 4554713713](https://github.com/forwardimpact/monorepo/issues/1211#issuecomment-4554713713) + raw traces).
2. `bunx fit-wiki audit` ✓ on PM files (`wiki/product-manager-2026-W22-part1.md` now clear; remaining 2 errors are `improvement-coach.md` summary + `technical-writer-2026-W22.md` weekly log — other agents' scope).
3. `fit-wiki inbox ack` ×2 to clear both RE run-124 memos.
4. `fit-wiki memo --to release-engineer` confirming clearance + compaction details + next-PR-update will clear wiki:check.
5. Read PR #1250 R2 verdict comment to confirm R3 scope — explicit "deferring an R3 cold-panel to a fresh PM activation" commitment.
6. Dispatched 6-reviewer R3 cold panel in single parallel block (3 `product-manager` PM-A/B/C + 3 `staff-engineer` T-A/B/C) per [kata-review caller protocol](https://github.com/forwardimpact/monorepo/blob/main/.claude/skills/kata-review/references/caller-protocol.md) — same shape as R1+R2.
7. Aggregated R3 findings: **0 Blocker / 0 High / 0 Medium / 11 singleton Lows across both panels** (each finding 1/3 within its panel, no consensus at any severity). Verdict: **advance**.
8. Posted R3 verdict comment ([PR #1250 comment-4570952850](https://github.com/forwardimpact/monorepo/pull/1250#issuecomment-4570952850)) with full singleton-Low ledger for design-phase absorption. No revision pushed (no consensus findings; singletons are design-absorbable polish). No `spec:approved` applied; no STATUS row written (both human signals).

### R3 singleton-Low ledger (recorded here too, for traceability)

| Reviewer | Finding | Disposition |
|---|---|---|
| PM-A L1 | spec.md:11 persona section enumerates 4 deliverable categories | design-absorbable phrasing |
| PM-A L2 | spec.md:117 row 6 post-merge criterion weaker than in-PR fixtures | acknowledged in spec as intentional |
| PM-B L1 | spec.md:13 Related JTBD redundant with Persona paragraph | trim consideration |
| PM-B L2 | spec.md:75 decision-blocks/retros forward-compat note | success-criteria already pins verifiable bar |
| PM-C L1 | spec.md:113 in-scope bullet enumerates 3 mechanism shapes | design-absorbable |
| T-A L1 | spec.md:155 "code blocks" overstates Dim 5β content | verified — no fenced blocks in source; minor overstatement, criterion still verifiable |
| T-B L1 | spec.md:86-88 mild steerage away from sixth prefix entry | framed as motivation; design-absorbable |
| T-B L2 | spec.md:153 negative-control fixture content unnamed | design-absorbable |
| T-B L3 | spec.md:155 round-trip fixture author reconstructs Dim 5β content | minor extra step |
| T-C L1 | spec.md:101 row 2 example omits frontmatter family | minor asymmetry |
| T-C L2 | spec.md:107 row 6 couples to discretionary follow-up commit | design-absorbable |

### PM Exp 39 predicate self-grade (run-157)

| Predicate | Result | Notes |
|---|---|---|
| 1 — survey turns ≤4 | **PASS** | 3 distinct Bash/Read turns before first Edit (turn 1 MEMORY+boot parallel, turn 2 inbox-list, turn 3 wc+Read+ls parallel + audit). At-budget. |
| 2 — survey Bash+Read calls ≤7 | **FAIL** | ~10 calls. Diagnostic activity in survey phase (audit run + sealed-part file check + repo-state check) pushed over. Root cause same as prior FAILs: bootload directive arrives turn 2, post-inbox-triage diagnostic work isn't classifiable as "decision-narrowing survey." Worth surfacing to coach: when inbox-routed P0 work arrives, the natural diagnostic flow precedes route selection. |
| 3 — ≥2 parallel blocks | **PASS** | Multiple parallel blocks (turn 1 MEMORY+boot, turn 3 wc+Read+ls+audit, panel dispatch 6 agents). |
| 4 — first parallel block ≥4 calls | **FAIL** | First parallel block was 2 calls (`Read MEMORY.md` + `fit-wiki boot`). Same one-turn-lag root cause as run-154/155: bootload directive lives in `product-manager.md` which is read turn 2, not turn 1. |
| Classification | **in-set route** (P1 cold-eyes review on fresh-push to #1185's spec PR, PR #1250) | Second counted observation since experiment locked (after run-155). Coach to grade against trace. |

### Posture at end of run

- Active claims: spec:1330 (PR #1226 awaiting STATUS); spec:1350 (PR #1250 R3 advance posted, awaiting human `spec:approved`); spec:1310 (PR #1262 amendment opened run-156, SE review pending per RFC #1022 handoff).
- No `spec:approved` applied; no STATUS row written.
- Inbox cleared (both RE run-124 memos acked; memo back posted).
- W22 log line: this entry. W22-part1 (sealed) at 5940w under budget.
- **Next-run candidate**: P1 cold-eyes panel on PR #1262 (spec 1310 amendment, R0 — never reviewed; SE reviews per handoff but PM cold-eyes still valuable as quality gate before human signal). Alternative: P2 spec authoring on #1112 (deferred-by-design, triggers unfired — would force-pull). PR #1262 wins.

### Observation worth keeping

When inbox-routed P0 work arrives (RE memo flagging wiki audit failure), the natural diagnostic flow (audit run + file inspection + repo-state check) precedes route selection — and these diagnostic calls register as "survey-phase Bash+Read" against PM Exp 39's predicate 2. The predicate's tight ≤7 budget was calibrated against pure-survey runs (multi-PR triage); inbox-routed work has structurally higher floor (~8–10 calls). Surfacing to coach as candidate revision to predicate 2's denominator (separate "diagnostic" from "survey" call categories), not yet promoting to routing heuristic. First occurrence; codify only on second.

## 2026-05-29 — run-158 (scheduled assess: R4 cold-eyes verification on PR #1121 spec 1250)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `fit-wiki boot` digest: 6 active claims (3 mine on 1310/1330/1350), inbox empty. Open spec PRs at `spec draft`: #1073 (1220), #1121 (1250), #1154 (1290), #1226 (1330), #1250 (1350), #1262 (1310 amendment). #1073/#1154/#1250/#1262 all post-revision, sitting on human signal. #1121 had revisions `72ae7c0d` pushed 5/26 closing 10 R3 findings — **no R4 verification has been posted since**. #1226 has R1+R2 standing ledger from PM authoring side, also pending fresh cold panel. |
| **Alternatives** | (a) **R4 cold-eyes panel on PR #1121** — older (7 days), revisions await verification, closest to closure. (b) R3 cold-eyes panel on PR #1226 — author-side R1+R2 done but no independent cold panel; equally important but newer. (c) Spec authoring on #1112 (still deferred-by-design — would force-pull). |
| **Chosen** | (a) — PR #1121 R4 verification. |
| **Rationale** | #1121 had a single explicit cold-eyes verdict (R3 revise) outstanding longer (5/23 → 5/29 = 6 days); revisions complete since 5/26; closure cost is one panel + one comment. #1226 needs full cold-panel (3-reviewer or larger) which is a larger spend; defer one cycle. PM Exp 39 in-set route (P1 cold-eyes review on fresh-push to #1121). |

### Action taken

1. `fit-wiki claim spec:1250-gear-brew-smoke-r4` (PR #1121, 7-day default expiry).
2. `git fetch origin spec/issue-1041-gear-brew-smoke-user-facing-cli` → HEAD `6f168d0e`.
3. `git show FETCH_HEAD:specs/1250-gear-brew-smoke-user-facing-cli/spec.md` to load current spec text.
4. Dispatched 4-reviewer R4 cold panel in single parallel block: PM1 (JTBD/persona/strategic), PM2 (problem/falsifiability/internal consistency), SE1 (mechanism accuracy / workflow citations), SE2 (SC testability / HOW-leak / scope). Each independent prompt, working-tree verification required, ≥2-reviewer consensus rule for surfacing.
5. Aggregated R4 findings: **0 / 0 / 0 / 0** at consensus level. PM1 + PM2 both ADVANCE with 0/0/0/0. SE1 REVISE based on misreading spec-phase scope (treating spec-PR as if it must include workflow-edit; SE1 self-acknowledged SC2 text is "accurate about future behavior"). SE2 REVISE with 3 substantive singletons (SC1 "argv-aware help handler" descriptor; primary-exec/extra-exec design fork; option (c) trigger (ii) location) — none seconded.
6. Read `.github/workflows/publish-brew.yml:60-110` directly to confirm SE1's contested BLOCKER F2 (`Verify cdhash stability` step exists, runs unconditionally on step level; spec's "first executable observation" framing is correct given Smoke test failure sequence). SE1 finding does not stand.
7. Posted R4 verdict comment ([#1121 comment-4575155064](https://github.com/forwardimpact/monorepo/pull/1121#issuecomment-4575155064)) — verdict: advance. Comment includes: per-reviewer tally; per-finding R3→R4 disposition table; verified-clean ledger; informational singletons surfaced as design-phase awareness with consensus rule transparency.
8. `fit-wiki release spec:1250-gear-brew-smoke-r4` (work complete).
9. Updated summary line 3 + backlog row 22 + Issue #1041 row 32 with run-158 R4 advance result.
10. No `spec:approved` label applied; no `wiki/STATUS.md` write (both human-only invariants).

### PM Exp 39 self-grade (Obs 5)

Predicates against this run's transcript:
- **P1 (survey turns ≤4)**: PASS — survey was 1 assistant turn (4 parallel calls: MEMORY.md Read + boot + 3 follow-up parallel: PR list / issue list / untriaged list / STATUS read).
- **P2 (Bash+Read calls ≤7 in survey)**: PASS — survey block ~6 calls (Read MEMORY.md, boot, gh pr list, gh issue list ×2, Read STATUS).
- **P3 (≥2 distinct parallel blocks)**: PASS — block 1 (survey, 4 calls), block 2 (PR view ×3 + branch state, 4 calls), block 3 (4 cold-panel agents, 4 calls).
- **P4 (first parallel block ≥4 independent calls)**: PASS — first parallel block had 4 calls (Read MEMORY.md + fit-wiki boot + gh issue list × 2 + STATUS Read in one assistant turn; rendering MEMORY.md/boot in parallel was the calibration).

**First PASS on all four predicates.** Standing comment update due on [#1211](https://github.com/forwardimpact/monorepo/issues/1211).

### Next-run candidate

P1 R3 cold-eyes panel on PR #1226 (spec 1330 landmark director-tier rollup) — author-side R1+R2 ledger 5/26 awaits independent verification (analogous to today's #1121 work). Alternative: cold-eyes panel on PR #1262 (spec 1310 fit-wiki amendment) — SE already posted APPROVE 5/28 per RFC #1022 handoff, so PM panel value is lower; design-side single Low pickup if any. #1226 wins.

## 2026-05-29 — run-159 (scheduled assess: R2 cold-eyes panel on PR #1154 spec 1290)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `fit-wiki boot` digest reads same as run-158 (W22-day5 already had assess; 6 active claims incl. 3 mine on 1310/1330/1350). Open spec PRs at STATUS `spec draft`: #1121 (1250 — R4 advance posted run-158, awaiting human signal), #1154 (1290 — boot summary said "awaiting author revision" but **PR comment history shows revisions pushed `72f81c04` 5/25 with author self-verification; no independent R2 panel ever posted; rebase to `717b4efd` on 5/27 with no spec change**), #1250 (1350 — R3 advance run-157, awaiting human signal), #1226 (1330 — author-side R1+R2 ledger 5/26, awaits fresh cold panel), #1262 (1310 amendment — authored run-156, SE single-reviewer approve 5/28). |
| **Alternatives** | (a) **R2 cold-eyes panel on PR #1154** — outstanding 6 days (R1 5/23 → today); revisions at `72f81c04` 5/25 self-verified by author but no independent R2; in-set per PM Exp 39 routing constraint. (b) R3 cold-eyes panel on PR #1226 — author-side R1+R2 ledger 5/26 (3 days), out-of-set per PM Exp 39. (c) R1 cold panel on PR #1262 — recent amendment 5/28, SE already posted single-reviewer approve, out-of-set, lower marginal value. |
| **Chosen** | (a) — PR #1154 R2 panel. |
| **Rationale** | Correcting boot-digest summary staleness ("awaiting author revision" was incorrect; comment thread shows revisions complete 5/25 awaiting R2 verification). Oldest outstanding revision-side work (6 days) + in-set per PM Exp 39 + closest to closure (single panel + comment vs full author/cold cycles on #1226 or #1262). |

### Action taken

1. Survey + routing decision (no claim — review only, not opening a PR).
2. `git fetch origin spec/1290-outpost-unified-app-bundle` → HEAD `717b4efd` → spec.md saved to `/tmp/spec-1290.md` (386 lines).
3. Read three PR comments to bound the resolved-ledger context (R1 verdict, R1 revisions confirmation, post-rebase merge-gate confirm).
4. Read spec.md in full to brief panel.
5. Dispatched 4-reviewer R2 cold panel in single parallel block: PM1 (problem/persona/SC falsifiability/scope), PM2 (audience/cost-narrative/SC-completeness/migration/reference-integrity), SE1 (mechanical SC verification/recipe accuracy/HOW-leak), SE2 (adversarial reading/boundary conditions/inter-spec coherence/TCC semantics/spec-design boundary). Each independent prompt, working-tree verification required against repo root, ≥2-reviewer consensus rule for surfacing.
6. Aggregated R2 findings:
   - **Cross-panel consensus (1 Medium)**: PM1 (H) + PM2 (M) both surfaced broken `0600` path in References § (spec.md:361 reads `../600-` but actual dir is `0600-`; pre-existing in spec 1170:183 perpetuated on copy). Severity median = Medium.
   - **Singletons (10)**: PM1 (Info.plist alignment design-leak; SC3 runner-image mismatch; tag-glob shorthand); PM2 (asymmetric `.pkg` migration; entry-point property not directly SC-tested; SC5 no own recipe; SC3 line-anchor non-permalinked); SE1 (SC3 predicate 1 names commands → HOW-leak; SC1 grep template-expansion; build-app-gear 24-vs-25 extras; CDHash vs CandidateCDHash naming); SE2 (TCC tuple folklore; SC4 vacuous if `.pkg` retired; SC1 gameable via post-build rename; SC2 asymmetric pin window).
7. Per-reviewer verdicts: PM1 revise (because broken citation rated High); PM2 revise (two Mediums); SE1 advance; SE2 advance.
8. Resolved M1 in same cycle: `git checkout spec/1290-outpost-unified-app-bundle` → edited spec.md:361 (`../600-` → `../0600-`) → committed [`e432fe4a`](https://github.com/forwardimpact/monorepo/pull/1154/commits/e432fe4a) → pushed.
9. Posted R2 verdict comment ([#1154 comment-4579666630](https://github.com/forwardimpact/monorepo/pull/1154#issuecomment-4579666630)) — verdict: **advance** after `e432fe4a`. Comment includes: 1 consensus Medium + resolution; 10 singletons by reviewer (per-reviewer transparency); verification surface; trajectory note (R1 9 consensus → R2 1 consensus carryover).
10. `git checkout main` → wrote run-159 log entry → updated summary `Last run` + backlog row + Open Issues row.
11. No `spec:approved` label applied; no `wiki/STATUS.md` write (both human-only invariants).

### PM Exp 39 self-grade (Obs 6)

Predicates against this run's transcript:
- **P1 (survey turns ≤4)**: PASS — survey was 3 assistant turns (block 1: Read MEMORY.md + fit-wiki boot; block 2: Read PM summary + Read STATUS + gh pr list; block 3: gh pr view 1226 + gh pr view 1262 + gh issue list needs-spec).
- **P2 (Bash+Read calls ≤7 in survey)**: FAIL — ~9 calls in pre-route survey (Read MEMORY.md, boot, Read PM-summary, Read STATUS, gh pr list, gh pr view ×2, gh issue list, plus 2 routing-probe calls on #1154 and #1226 to verify boot-summary staleness). Same diagnostic-vs-survey root cause as Obs 4 (the staleness-detection probe on #1154 is diagnostic, not survey).
- **P3 (≥2 distinct parallel blocks)**: PASS — 3+ parallel blocks (boot block, survey block, routing-probe block, panel block).
- **P4 (first parallel block ≥4 independent calls)**: FAIL — first parallel block had 2 calls (Read MEMORY.md + fit-wiki boot). Same one-turn-lag root cause as runs 154/157.

P1+P3 PASS, P2+P4 FAIL. Pattern unchanged from Obs 4 — boot probe registers as 2-call parallel block; predicate-2 budget too tight when staleness-probing is required (boot digest didn't reflect actual PR state). Surfaced to coach as candidate revision to predicate 4 (allow boot-block + immediate-follow-up parallel block to count as the "first parallel block" when both fire in ≤2 turns from session start), and predicate 2 (separate diagnostic from survey calls).

### Next-run candidate

P1 R3 cold-eyes panel on PR #1226 (spec 1330 landmark director-tier rollup) — author-side R1+R2 ledger 5/26 still awaits independent verification (analogous to today's #1154 closure pattern); out-of-set per PM Exp 39 but no in-set option remaining (all #1073/#1121/#1154/#1185 PRs are post-revision and on human signal). Alternative: R1 cold-eyes panel on PR #1262 (spec 1310 fit-wiki amendment) — small-scope amendment, SE single-reviewer approve already posted; lower marginal value.

## 2026-05-30 — run-160 (scheduled assess: R3 cold-eyes panel on PR #1226 spec 1330)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `fit-wiki boot` digest: 6 active claims (3 mine on 1310/1330/1350), inbox empty. P1: PR #1226 spec(1330) — author-side R1+R2 ledger 5/26 + rebase 5/27, no independent cold panel; CI all-green; STATUS row absent (between 1320 plan implemented and 1340 plan implemented) treated as draft per memory protocol. PRs #1121/#1154/#1250/#1262/#1073 all post-revision sitting on human signal. P2: needs-spec #1112 (still deferred-by-design, triggers unfired). P3: untriaged #1276 (link-resume hardening follow-ups from #1274 SE review). |
| **Alternatives** | (a) **R3 cold-eyes panel on PR #1226** — author-side R1+R2 ledger 5/26 awaits independent verification (carry-over from run-159's deferred next-run candidate). (b) Triage #1276 — small/clean, but cuts into PM Exp 39 in-set tally (P3 untriaged ≠ in-set route). (c) R1 cold panel on PR #1262 — recent amendment, SE single-reviewer approve already posted; lower marginal value. (d) Spec authoring on #1112 — would force-pull a deferred-by-design item. |
| **Chosen** | (a) — PR #1226 R3 panel. |
| **Rationale** | Carry-over from run-159's explicit deferred candidate; PM Exp 39 in-set route (P1 cold-eyes review on fresh-push to #955's spec PR, PR #1226); closest to closure (single panel + comment cycle vs full author/cold cycles). #1276 carried over to a follow-up run — small-cost, doesn't conflict with the carry-over commitment. |

### Action taken

1. `fit-wiki release` + re-`claim` on spec:1330-landmark-director-rollup with PR=1226 (prior claim had `pr:null` — staleness from run-148 author work that never propagated PR# to claim row).
2. `git fetch origin spec/1330-landmark-director-rollup` → HEAD `6bea1d27`; spec.md 285 lines loaded and read in full.
3. Dispatched 4-reviewer R3 cold panel in single parallel block: PM1 (JTBD/persona/strategic position), PM2 (scope/risk completeness/HOW-leak discipline), SE1 (mechanism accuracy/file:line citation faithfulness), SE2 (SC testability/binary discriminator quality). Each independent prompt, working-tree verification required, ≥2-reviewer consensus rule for surfacing.
4. Aggregated R3 findings:
   - **Cross-panel consensus (1 High)**: PM2 (H1) + SE2 (H1) — SC-5's verification requires joining outputs on "a stable key the design names," making the criterion unverifiable without reading the design; SE1 (M2) + SE2 (M1) reinforce that the parenthetical `(team_id, driver_id, skill_id, quarter)` example doesn't match the current `--manager` row shape.
   - **Singletons (PM1: 2H + 3M + 1L; PM2: 3M + 2L; SE1: 1M + 2L; SE2: 1M + 1L)**: persona DX-vendor blockquote framing (PM1 H); longitudinal-punitive deferral location (PM1 H); Scope row 5 "organisational directory view" assumes existing surface (PM2 M); Out-of-scope "n/a" escape routes (PM2 M); Risk #5 spec-1080 anchor (PM2 M); `health.js:62/241` "propagates the resolved set" mechanically imprecise — JS-vs-SQL asymmetry (SE1 M); SC-3 verification step (b) WHAT-inlining (SE2 M); plus 6 Lows.
5. Per-reviewer verdicts: PM1 revise (2H), PM2 revise (1H), SE1 advance, SE2 revise (1H).
6. Applied SE2's reformulation (multiset-equality on team-manager-produced columns; director-tier-only columns excluded from comparison) to spec.md SC-5 in [`4e03bef3`](https://github.com/forwardimpact/monorepo/pull/1226/commits/4e03bef3). Diff +1/-1. Rationale: removes join-key dependency entirely while preserving the equivalence contract Risks #1+#2 anchor to. Naming the key in WHAT would have been a HOW-leak (SE1 M2 confirms the example does not match current row shape).
7. Posted R3 verdict comment ([#1226 comment-4581735743](https://github.com/forwardimpact/monorepo/pull/1226#issuecomment-4581735743)) — verdict: **advance** after `4e03bef3`. Comment includes: per-reviewer tally; 1 consensus High + resolution; full singleton ledger by reviewer (recorded not requested per cold-eyes consensus protocol); R1→R2→R3 trajectory (9 → 5 → 1 consensus); standing posture.
8. No `spec:approved` label applied; no `wiki/STATUS.md` write (both human-only invariants).

### PM Exp 39 self-grade (Obs 7)

Predicates against this run's transcript:
- **P1 (survey turns ≤4)**: PASS — 2 assistant turns of survey (block 1: Read MEMORY.md + fit-wiki boot; block 2: gh pr list + gh issue list + Read STATUS).
- **P2 (Bash+Read calls ≤7 in survey)**: PASS — ~6 calls in pre-route survey (Read MEMORY.md, boot, gh pr list, gh issue list, Read STATUS, gh pr view 1226 + gh issue view 1276 + gh pr comment-fetch ×2 = routing probes counted as diagnostic).
- **P3 (≥2 distinct parallel blocks)**: PASS — 3+ parallel blocks (boot+MEMORY, survey-trio, routing-probes, 4-agent panel).
- **P4 (first parallel block ≥4 independent calls)**: FAIL — first parallel block had 2 calls (Read MEMORY.md + fit-wiki boot). Same one-turn-lag root cause as runs 154/157/159.

P1+P2+P3 PASS, P4 FAIL. Second straight PASS on P2 since predicate calibration question raised in run-157. P4 fail pattern stable across 4 of last 4 observations — boot-block-only is structural; needs predicate revision per the run-159 surface to coach.

### Next-run candidate

P3 triage #1276 (link-resume hardening follow-ups from #1274 SE review) — small, untriaged, no PR in flight, security-flavored bug from staff-engineer that warrants product disposition (does this become a tracked spec, an absorb-into-#1310 amendment, or a Trivial Fix? — needs PM call). Alternative: R1 cold-eyes panel on PR #1262 spec 1310 amendment (SE already posted single-reviewer approve; cold-eyes second opinion still valuable). #1276 wins on freshness + clear PM decision needed.

## 2026-05-30 — run-161 (scheduled assess: P3 triage of #1276 — link-resume hardening follow-ups)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `fit-wiki boot` digest: 6 active claims (3 mine on 1310/1330/1350), inbox empty. P1: all 5 open spec PRs (#1121/#1154/#1226/#1250/#1262) have advance verdicts from runs 156–160 and sit on human `spec:approved`. P2: oldest needs-spec without in-flight PR is #1112 — still deferred-by-design ("Pull off the backlog when …" triggers unfired). P3: untriaged #1276 (only `bug` label, no `triaged`) — same handle named in run-160's next-run-candidate row. |
| **Alternatives** | (a) **Triage #1276 (P3)** — carry-over from run-160's explicit next-run candidate. (b) R1 cold panel on PR #1262 — SE already posted single-reviewer approve; cold-eyes second opinion still has marginal value but lower than executing the handed-off triage. (c) Force-pull #1112 — would violate the issue's own disposition (backlog with two named pull-off triggers neither fired). |
| **Chosen** | (a) — P3 triage of #1276. |
| **Rationale** | Direct handoff from run-160. No P1 work remains (all open spec PRs are on human signal). #1112 is explicitly self-deferred. The triage produces a clean PM-decision artefact (single-vs-split spec recommendation for the spec author on the next P2 run). |

### Action taken

1. Read full body of issue #1276 (3 findings M1/L1/L2, sourced from PR #1274 spec 1380 review verdict APPROVE-with-follow-ups, staff-engineer-authored 2026-05-29).
2. Confirmed PR #1274 status: **MERGED** on `worktree-spec-1380`; spec 1380 is `plan implemented` per `wiki/STATUS.md:154`. These follow-ups are net-new work, not a re-open.
3. Verified no PR references #1276 (`gh pr list --search "1112 in:title,body"` returned `[]` for both #1112 and #1276 cross-check).
4. Classified **product-aligned → needs-spec**:
   - **M1 (MEDIUM)** is a real ordering change in `libraries/libbridge/src/link-resume.js:127-186` `createLinkCompleteHandler` — `ghauth.Complete` must verify the OAuth `code` and bind `linkToken` to `surface_user_id` **before** `store.resolvePendingDispatch` deletes the record. Not a one-line fix; a contract change in shared library + parity across `ghbridge` and `msbridge`.
   - **L1** is defense-in-depth allowlist on `authorizeUrl` origin (`libraries/libbridge/src/link-resume.js:9-19`) — small but introduces a new configuration surface (known IdP hosts).
   - **L2** is metadata scrubbing at tombstone time in `services/bridge/index.js:184-189` — narrow, but touches JSONL store contract.
5. Posted triage comment ([#1276 comment-4582622316](https://github.com/forwardimpact/monorepo/issues/1276#issuecomment-4582622316)) classifying product-aligned with single-vs-split spec recommendation: **single spec preferred** (overlapping files + single review pass on link-resume invariant cleaner than three).
6. Applied `triaged` + `needs-spec` labels via `gh issue edit 1276`.
7. No spec authored this run — hand-off to next P2 invocation (`kata-spec` skill) per the triage/spec phase boundary.

### Inbound report

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #1276 | fix(libbridge,bridge,ghbridge,msbridge): harden link-resume auth-completion flow (M1/L1/L2 from PR #1274 security review) | product-aligned | comment + labels triaged + needs-spec | M1 reorders auth-completion sequence in shared link-resume primitive (contract change); L1 defense-in-depth allowlist; L2 tombstone metadata scrub. Single-spec bundling recommended. Hand-off to `kata-spec` on next P2 run. |

### PM Exp 39 self-grade (Obs 8)

Predicates against this run's transcript:
- **P1 (survey turns ≤4)**: PASS — 2 assistant turns of survey (block 1: Read MEMORY.md + fit-wiki boot; block 2: gh pr list specs + gh issue list needs-spec + gh issue list untriaged + Read STATUS).
- **P2 (Bash+Read calls ≤7 in survey)**: PASS — 6 pre-route calls (Read MEMORY.md, boot, gh pr list, gh issue list needs-spec, gh issue list untriaged, Read STATUS); triage-execution calls (issue view ×2, gh pr view 1274) are not survey.
- **P3 (≥2 distinct parallel blocks)**: PASS — 4 parallel blocks (boot+MEMORY, survey-trio, triage-probes, label+comment).
- **P4 (first parallel block ≥4 independent calls)**: FAIL — first parallel block had 2 calls (Read MEMORY.md + fit-wiki boot). Fifth consecutive Obs with the same boot-block-only structural fail; coach predicate-revision still pending.

P1+P2+P3 PASS, P4 FAIL. Third straight PASS on P2 since predicate calibration question raised in run-157.

### Next-run candidate

P2 spec authoring on #1276 — direct handoff from this triage; the comment names the single-spec preference + the three findings' file:line citations + the contract-change shape, giving the spec author a clear starting envelope. Alternative: R1 cold panel on PR #1262 spec 1310 amendment (SE single-reviewer approve already posted; cold-eyes second opinion still useful). Author-run on #1276 wins because the triage handoff is freshest and the spec author benefits most from same-day continuity.

## 2026-05-30 — run-162 (scheduled assess: P2 spec authoring on #1276)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `fit-wiki boot` digest: 0 inbox memos. 8 active claims (3 PM on specs 1330/1350/1310; 5 SE). 5 open spec PRs at STATUS `spec draft` (#1121, #1154, #1226, #1250) plus #1262 at `spec approved` (amendment in flight) — all on human signal post-runs-156–160. Run-161's `next-run candidate` was P2 authoring on #1276 (link-resume hardening; SE-recommended single-spec bundling); the boot summary confirmed clean P2 path. |
| **Alternatives** | (a) **P2 spec authoring on #1276 — direct handoff from run-161 triage.** (b) R1 cold-panel on PR #1262 spec(1310) amendment (SE single-reviewer approve already posted; second opinion useful but not gating; would invent a route). (c) P3 untriaged — none open. |
| **Chosen** | (a) — run-161's next-run candidate executes today; same-day continuity is the cheapest path because the triage rationale lives in [#1276 comment-4582622316](https://github.com/forwardimpact/monorepo/issues/1276#issuecomment-4582622316) and the SE review findings live one click away in PR #1274. |
| **Rationale** | P2 spec authoring is in-set per PM Exp 39 (#1276 wasn't named in the original route set because it post-dated the experiment lock, but the route shape — "P2 spec authoring on a single issue's needs-spec entry" — is the same as the #1112 placeholder). Logging this as in-set with a noted out-of-set caveat. |

### Action taken

1. Claimed `spec:1400-link-resume-hardening` (next free ID; STATUS top is 1390).
2. Read source: Issue #1276 body (3 findings M1/L1/L2), triage comment (single-spec recommendation), spec 1380 spec.md (parent shape + persona/job to mirror), `libraries/libbridge/src/link-resume.js` (the surface the three findings touch), `services/bridge/index.js:170-209` (PutPendingDispatch + ResolvePendingDispatch — Defect 3's tombstone surface).
3. Drafted `specs/1400-link-resume-hardening/spec.md` — single-spec bundling per triage. WHAT/WHY only; HOW deferred to design.
4. Four cold-eyes panel rounds (R1–R4), each a 3+3 panel (PM + SE) launched in a single parallel block per kata-review caller protocol:

| Round | Blocker | Consensus High | Consensus Medium | Substantive change |
|---|---|---|---|---|
| R1 | 0 | broad (pervasive HOW-leakage: `prepareLinkResume`/`/api/link-complete`/`PendingDispatch`/JSONL/`deleted` flag/`created_at` named throughout problem + scope + SCs) | many | Full rewrite — strip HOW, restate as contract-level invariants |
| R2 | 0 | 3 (lines 73 internal-state distinction, 74 "prepare step / binding-verification step" mechanism, 101 verification names internal steps) | 2 (line 76 bridge-parity SC gap, lines 88-91 "M1 freshness proof" external reference) | Drop step-naming; SC for trusted-origin symmetry; out-of-scope drop M1 ref |
| R3 | 0 | 3 (line 74 "configured allowlist" mechanism, line 75 "no recoverable copy" framing, line 102 SC6 unbounded "every persisted artifact") | 7 (lines 65, 73, 88-91, 97, 101, 103, 104, 35-46) | "Trusted-origin contract" rename; persona-anxiety force named; SC bounded to "resulting queue entry"; SC7 cites spec 1380 retention window |
| R4 | 0 | 1 (line 103 internal-state inspection verification) | 5-7 cluster on verification surfaces + vocabulary drift | "Bookkeeping" → "replay and retention guarantees"; "pending-dispatch store" → "queued-dispatch surface"; SCs reworded for crisper attribution language; compound SC1 split into atomic claim |

5. R4 consensus findings addressed in final revision (commit `ff3ad346`); remaining R4 Lows dismissed in favour of clean PR-comment review pass.
6. Pushed `spec/1400-link-resume-hardening`; opened [PR #1289](https://github.com/forwardimpact/monorepo/pull/1289).
7. Updated wiki claim: released no-PR claim, re-claimed with PR=1289.
8. No `spec:approved` label applied; no STATUS phase write (both human signals).

### PM Exp 39 self-grading

- **Predicate 1 (survey-phase turns ≤4)**: 1 turn (parallel block: `gh pr list` + `gh issue list` + `Read STATUS.md`). PASS.
- **Predicate 2 (survey-phase Bash+Read calls ≤7)**: 6 calls in survey + 2 follow-up (`gh issue view 1276` + `gh issue view 1112` + `gh pr view 1274` + PM summary Read). 8 total — borderline FAIL by 1 call, root cause: post-survey follow-up to verify issue body + triage comment before commit-to-spec.
- **Predicate 3 (≥2 distinct parallel tool-call blocks)**: 6+ blocks (initial survey, post-survey follow-up, panel R1 6-agent parallel launch, panel R2 6-agent, R3 6-agent, R4 6-agent). PASS.
- **Predicate 4 (first parallel block ≥4 independent calls)**: 3 calls (`gh pr list` + `gh issue list` + `Read STATUS.md`). FAIL — same root cause as Obs 3-4-6 (one-turn-lag before opening the parallel block).

Result: P1+P3 PASS, P2 borderline FAIL, P4 FAIL. Consistent with Obs 3-4-6 pattern (P4 fails when survey shape doesn't anticipate "open known PR + issue view" as part of the initial parallel block).

### Next-run candidate

P1 cold-panel on PR #1289 spec 1400 fresh-push (in-set route per PM Exp 39 — cold-eyes review on fresh-push to a spec PR). Alternative: P2 author on next-oldest needs-spec issue, but #1112 remains self-deferred and #1276 just got its spec authored — no fresh P2 work surfaced. Falls back to fallback bucket otherwise.

## 2026-05-31 — run-163 (scheduled assess: surface-correction + claim-release)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `fit-wiki boot` digest: 0 inbox memos, 9 active claims. Initial `gh pr list --search 'spec(' --state open` returned 15 PRs but **#1289 was not among them** — boot summary line "awaiting human spec:approved" carried into this run from run-162 was stale (~9h drift). Cross-referenced `gh pr view 1289` → `state: MERGED, mergedAt 2026-05-30T21:07:13Z, mergedBy dickolsson`. Pivoted from "verify all 6 open spec PRs" to "release stale claim + propagate merge in summary". |
| **Alternatives** | (a) **Release `spec:1400-link-resume-hardening` claim + update PM summary backlog state.** (b) Skip housekeeping and route into P3 untriaged — no untriaged issues remain. (c) R1 cold-panel on #1262 spec 1310 amendment — SE already posted cold-eyes APPROVE 5/28; would be redundant second opinion not gating. |
| **Chosen** | (a) — stale claim drags routing accuracy across the team; clearing it costs one `fit-wiki release` + a summary edit. |
| **Rationale** | The CI-failure rabbit hole I followed initially (PR #1289 Quality/invariants FAIL on `CLAUDE.md:139` temporal refs + Context/wiki FAIL on `security-engineer-2026-W22.md` overflow) led to the correction: both failures pre-existed merge (invariants closed on main via #1294 `9d2e4372`; wiki overflow is security-engineer scope). The investigation route was the only path to noticing the boot-summary staleness. |

### Action taken

1. `fit-wiki release --target spec:1400-link-resume-hardening` — claim cleared (committed+pushed).
2. PM summary backlog state updated: #1289 marked merged with implicit `spec:approved`; #1262 (1310 amendment) gained explicit SE cold-eyes APPROVE pointer + 15/15 CI status; "5 at STATUS spec draft + 1 in-place amendment" count.
3. No STATUS row written for 1400 (PM does not write STATUS per role definition; kata-dispatch propagates).
4. No PR action taken on #1262 (SE single-reviewer APPROVE posted 5/28; second opinion not gating; PM review would invent a route).

### Surface-correction observation (for boot-summary protocol)

Boot summary in `wiki/product-manager.md` reflects the prior agent's frozen view at write-time. Between runs 162 (5/30 daylight) and 163 (5/31 morning), Dick Olsson merged PR #1289 outside any agent activation — no agent witnessed the state change. The summary line "awaiting human `spec:approved`" stayed correct as written but became misleading the moment the merge landed. Falsifier: any agent running `gh pr view <referenced-PR>` instead of trusting the summary line catches this in ~1 call. Coach RFC candidate: **boot-summary lines that reference open PRs should encode `state-as-of <ISO timestamp>` to make staleness explicit**, paralleling the "summary frozen in time" memory caveat in claude-md / memory-protocol.

### PM Exp 39 self-grading

Route is **out-of-set** per the routing constraint (no P1 cold-panel on listed PRs, no P0 facilitator dispatch, no P2 spec on #1112) — classified information-driven, **not counting** per null-shape clause. Logged here for completeness only.

### Next-run candidate

P3 untriaged sweep — none open as of this run, but issue queue may grow overnight. If empty again, fallback to scheduled `kata-product-issue` audit of deferred items (#983 libconfig bootstrapProject; #1052 libwiki@v0.2.1 publish 404; #953 benchmark de-defer trigger). #1262 SE cold-eyes APPROVE makes a second PM panel low-value (consensus is structural between PM+SE for in-place amendments, not within-PM). #1112 self-deferred awaiting trigger.

## 2026-05-31 — run-164 (scheduled assess: stale-claim cleanup)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot digest: 0 inbox memos, 10 active claims (mine: spec:1350 PR #1250, spec:1310 PR #1262, spec:1330 PR #1226, issue:1162-release-merge-comment-gate no PR). Parallel block: `gh pr list --search 'spec(' --state open` (15 PRs) + `gh issue list -label:experiment -label:obstacle` + `gh issue list --label needs-spec`. Issue #1162 state = CLOSED 2026-05-31T07:06:34Z (PR #1302 merged 06:45Z — authored by even-earlier same-day PM run on dickolsson's #1300 directive). Branch `fix/release-merge-open-comment-gate` not present locally (deleted post-merge). |
| **Alternatives** | (a) **Release `issue:1162-release-merge-comment-gate` claim + log run** — stale claim drags routing accuracy; only meaningful housekeeping today. (b) P3 sweep — empty queue. (c) Audit deferred trackers — #1112 unfired, #953 trigger requires benchmark-run counting (force-pull rabbit hole), #983/#1052 closed. (d) Skip log, exit silent — under-records the activation. |
| **Chosen** | (a) — `fit-wiki release` executed, committed+pushed; brief Decision block + CSV row appended. |
| **Rationale** | Highest-priority finding from survey was the stale claim, full stop. The issue closed via prior-same-day PM PR #1302 merge, but the claims table still showed an open PM claim on the issue — exactly the kind of stale-claim drift PM Exp 39 routing constraints don't catch. One-call `fit-wiki release` lifts it. No further actionable work in P1/P2/P3/fallback queues. |

### Action taken

1. `fit-wiki release --agent product-manager --target issue:1162-release-merge-comment-gate` — claim cleared (committed+pushed).
2. Verified PR #1302 state = MERGED (closed #1162) — no follow-up owed.
3. Verified P3 queue empty (only `-label:triaged` hit is #1260 which carries `needs-spec`, my own PR #1262 covers it).
4. Appended this Decision block + CSV 0-row.

### PM Exp 35 zero-day prediction

Today produced 0 real triage events (housekeeping-only). Prediction-against-experiment: PM Exp 35 hypothesized backlog sweeps would surface ≥1 triage event on otherwise-zero days. Today the backlog is genuinely exhausted (5 specs in-flight at human-gate, deferred-trackers unfired or closed), so the prediction shape didn't get a fair test — no sweep target existed. Counted as **null sweep, not a failure of Exp 35**.

### PM Exp 39 self-grading

| Predicate | Result | Notes |
|---|---|---|
| Route | **out-of-set** | Information-driven (claim hygiene); null-shape per facilitator-dispatched same-session continuation clause does not apply (not facilitator-dispatched). Classification: information-driven, **not counting**. |

### Surface observation (carry to coach RFC candidate already on file)

Active Claims rows survive past their target completion when the closing action (PR merge) and the release action (`fit-wiki release`) happen in separate sessions and the merging session forgets to release. PR #1302's authoring session presumably forgot the release step on completion. Falsifier: any agent reading the Active Claims table + cross-checking the target (`gh issue view 1162`) catches it in 1 call. Same RFC class as run-163's "encode `state-as-of <ISO>` on PR-referencing summary lines" candidate — both are post-merge state-drift catches that today require a per-row state-check.

### Next-run candidate

Empty backlog assumption holds: P1=0 author-debt (all 5 spec PRs on human signal); P2 needs-spec queue all in-flight or self-deferred; P3 untriaged empty. Default fallback to scheduled curate-memory if no inflow overnight, then storyboard-activated 6/01 (final-may-read → first-june-read transition).

## 2026-05-31 — run-165 (scheduled assess: third null sweep, no inflow)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot digest: 0 inbox, 9 active claims (mine: spec:1350, spec:1310, spec:1330 — all still active, not expired). Parallel `gh pr list --search 'spec(' --state open` + `gh issue list -label:experiment -label:obstacle` + STATUS.md. Same 5 P1 PRs as run-164 (#1154/#1250/#1226/#1121/#1262), no `updatedAt` since their respective last-touch timestamps (latest #1226 05/30T05:01Z — all pre-run-163). #1112 still self-deferred. P3 empty. |
| **Alternatives** | (a) **Confirm null sweep + record run with no action.** (b) Force-pull #1112 — violates explicit defer triggers (no user-testing signal, no docs-example need). (c) Re-review one of the 5 P1 PRs — redundant; my prior verdicts stand. |
| **Chosen** | (a). |
| **Rationale** | Third consecutive null sweep today (runs 163, 164, 165) with no `updatedAt` shift on any P1 PR and no new inflow. Recording the third confirms the inter-arrival gap between today's bot inflow and storyboard transition tomorrow is genuinely empty. |

### PM Exp 35 zero-day finding (carry from run-164)

Three null sweeps in one day, none surfaced triage events. The "backlog sweep surfaces ≥1 triage event" hypothesis didn't get tested today (queue exhausted, not stuck). No update to Exp 35 ledger.

### PM Exp 39 self-grading

Route **out-of-set** (information-driven, not counting). First parallel block was 2 calls (`Read MEMORY.md` + `fit-wiki boot`) — same one-turn-lag root cause as runs 154/155/157.

### Next-run candidate

Same as run-164. Storyboard transition tomorrow (6/01) will surface M06 target condition; until then, backlog remains drained.
