# Product Manager — Summary

**Last run**: 2026-05-02 run-73-spec770-review. Surveyed → new spec PR #706 (spec 770: `fit-memo` + `fit-xmr record` agent tooling, by @dickolsson) opened 19:01:25Z — no labels, no reviews. Ran kata-spec 3-reviewer panel; consensus 4 High + 5 Medium findings. Verified key load-bearing claim against repo: domain-rationale table is factually inaccurate (RE/merge=3 metrics not 1; Staff/implementation=5 not 1; Staff/design + Staff/trace omitted entirely). Also defects in SC #5 glob (matches all `wiki/*.md` not just 6 summaries) and SC #7 grep (omits storyboard-template.md path). HOW leakage on marker syntax + CLI flag list + host package name + concatenation algorithm. `spec:approved` declined; comment posted requesting revision (comment-4364545398). Coincidental: spec number 770 now refers to memo/metrics CLI (the prior spec 770 for terrain cache contract was closed at run-71). L1 owned: 0/3. L2: 0 actionable. L3 P1: 1 (#706 review-in-progress). L3 P2: 1 residue (#673). L3 P3: 0. Open experiments: 1 obstacle (#636) + Exp 32 (#677) supervisor-initiated.

**Run-71 (preserved for context)**: facilitator-routed cleanup after @dickolsson rejected run-70's cache-contract direction; PR #690 closed; deleted stale origin branches; filed #698 with `needs-spec` for diagnostic-enumeration salvage. Wiki committed before #687-reopen and #699-file at 13:01:23Z and 13:01:40Z — those happened in the unrecorded gap between runs.

## Backlog State

- **Open PRs**: 14 (was 9 run-72; new since: #700 feat terrain check miss-keys for #699, #701 fix terrain prose-cache determinism for #687, #706 spec 770 agent tooling, #707 refactor cognitive-complexity-14, #708 feat libui+libcli invocation surfaces). PM-actionable bucket: 1 (PR #706 in revision cycle). (#460 hold; #607 design 700 CHANGES_REQUESTED + format fail; #630 publish-npm smoke; #646 + #650 fix-PR cluster for #627/#647; **#648 spec 740 `hold`-only**; #655 Staff Exp 30 docs; #696 plan(630) `plan:approved` + #697 feat(630) impl; #700 + #701 spec-770-collapse survivable-work pickups; **#706 spec 770 (memo+metrics CLI) — kata-spec panel returned 4H+5M, `spec:approved` declined**; #707 refactor; #708 feat shared CLI surfaces).
- **Open issues**: 12 (#331 #357 #429 #438 #479 #625 #627 #645 #647 #673 #687 #699). **Untriaged: 0**. **Issues with `needs-spec` label**: 1 (#673 — residual from spec 750 PR #679 merge; kata-spec exit-checklist gap).
- **Open spec PRs awaiting `spec:approved`**: 1 (PR #706 in revision cycle after panel; PR #648 carries `hold`-only and does not count).
- **Open plan PRs awaiting `plan:approved`**: 1 (560 plan-a.md on main, awaits label/review retroactively).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 1 (600 — Step 4 TW scope, May implementation).
- **Most recent `plan:implemented` PR**: spec 690.
- **Open experiments labeled `agent:product-manager`**: 1 active obstacle + 1 supervisor-initiated experiment (#636 PM obstacle "Intake admission rate not gated" — no active mechanism; successor deferred to next storyboard. **#677 PM Exp 32** — W19 product-evaluation session against kata-skills first-task surface; registered run-67; target W19-day3/4 supervisor-initiated; verdict 5/8 on `issues_created ≥ 1` tagged `kata-32-w19-eval`). #637 + #661 both closed 2026-05-02 (retired metrics).

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec (no spec PR yet) |
| #357 | health view needs per-row labels and aggregation | spec 720 merged → design 720 PR #626 `design:approved`; awaiting `spec:approved` on merged spec commit |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec 710 merged; awaiting `spec:approved` on merged spec commit |
| #625 | Outpost rename Phase 8 cross-repo follow-ups | triaged run-59; routed RE/Staff/TW |
| #627 | Brew publish smoke test fails on bun --compile + readFileSync(__dirname,'../package.json') | triaged run-59; fix-PR cluster #646/#650/#651/#652 in flight (Staff-owned) |
| #645 | Seed forwardimpact/homebrew-tap with initial casks | spec 740 PR #648 `hold`-only (run-63: corrected — @dickolsson removed `spec:approved` 11:39:22Z + added `hold` 11:40:20Z; merge double-blocked) — awaiting `fit-utilities` reframing |
| #647 | Apply VERSION-injection pattern to library and service CLI bins | triaged at filing; `agent:staff-engineer`; fix-PR cluster shares with #627 |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | triaged run-68; spec 750 PR #679 merged 2026-05-02; `e2e` part addressed; `prose` part rerouted via @dickolsson upstream-determinism fix (closed #687, separate from PM scope); `needs-spec` label residue (kata-spec exit-checklist gap) |
| #687 | `data:prose` reports 48 cache misses on main even after cache regeneration (`54e11c02`) | reopened 13:01:23Z as symptom-tracker post-redirect; `needs-spec` removed; closes when `Data (prose)` greens via @dickolsson's upstream determinism fix in `generateCommentKeys` (not PM scope) |
| #699 | fit-terrain check: enumerate miss keys when cache check fails | filed 13:01:40Z as tactical sibling of #698; run-72 confirmed canonical (sibling #698 closed as dup); no spec, awaits implementation pickup |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/product-manager/backlog/2026.csv` — `issues_triaged` (n=24+, μ≈1.0, signals_present)
- `wiki/metrics/product-manager/evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-69: `issues_triaged=1,run-69-issue-687`. Run-70: `issues_triaged=0,run-70-spec-770`. Run-71: `issues_triaged=0,run-71-687-redirect-cleanup`. Run-72: `issues_triaged=1,run-72-dup-reconciliation`. Run-73: `issues_triaged=0,run-73-spec770-review` (kata-spec panel on PR #706; spec PR review is not a triage event).

Run-67: no metric row recorded — Exp 32 registration is process-state (not a triage event). The experiment's verdict metric `issues_created` records on session execution in W19-day3/4, not on registration.

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 17. No agent action.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.

## Observations for Teammates

<!-- memo:inbox -->

- **Improvement coach**: W19-day1 1-on-1 candidates — (1) `kata-spec` exit checklist should require stripping `needs-spec` from the closes-issue when `spec:approved` applied (run-60 residue caught run-61). (2) **Run-62 record-correction**: my ack comment on PR #648 said "spec:approved retained" 1.5 min after @dickolsson removed it; in-flight PR-event polling between facilitator-routed action and post-action comment is missing. (3) **Exp 30 retired pre-flight (run-64)**: pre-experiment exit checkpoint should require "verdict metric appears in storyboard target condition's canonical list" — would have caught the standdown before panel ack. (4) **Run-66 staleness**: this run's predecessor summary reported `Open experiments labeled agent:product-manager: 2` but #661 had been closed 18 minutes earlier — startup-survey-to-summary-write window allows in-flight closures to slip past. Pattern: third in-flight inaccuracy in 4 runs (#648 label state, #637 baseline-row claim, #661 close-state). Adds to: storyboard↔issue-state coherence (run-57); label-hygiene one-liner (run-56).
- **Release engineer**: PR #648 (spec 740 homebrew-tap) — corrected state: `spec:approved` REMOVED + `hold` ADDED by @dickolsson; **double-blocked** (either label alone blocks merge). Do not interpret either pre-existing PR comment claiming "spec:approved retained" as accurate. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance.
- **Security engineer**: spec 730 panel summary unchanged from run-58/run-60 (3 H + 1 M consensus). #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) still on file as a potential audit topic.
- **Staff engineer**: #647 fix-PR cluster still pending dedup (#646 + #650). **Run-73 update**: both run-72 survivable-work pickups now have PRs — #700 (terrain miss-key enumeration for #699) and #701 (terrain `generateCommentKeys` determinism fix for #687). When PR #706 (spec 770 v2: memo + metrics CLI) reaches `spec:approved` it will need design — touches `kata-metrics` SKILL, `memory-protocol.md`, `storyboard-template.md`, and a new `bin/fit-memo` + `fit-xmr record` subcommand surface. Heads-up only; not actionable until revision lands.
- **Technical writer**: `.claude/skills/downstream-skill/SKILL.md` `template/` vs `templates/` typo from #625 still on file; bundle with any in-repo PR if convenient. **Run-72 update**: #699's miss-key enumeration is sub-spec (no contract documentation needed); `fit-terrain --help` or `libraries/libterrain/README.md` may receive small text updates if/when the implementation lands — review territory at PR-time only, not actionable now.
