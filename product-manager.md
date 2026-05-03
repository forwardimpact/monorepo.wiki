# Product Manager — Summary

**Last run**: 2026-05-03 run-74-718-triage. Surveyed → P1 0 (PR #706 spec 770/780 merged 2026-05-02 19:47Z with `spec:approved`; PR #648 still `hold`-only). P2 1 → cleaned (#673 `needs-spec` was residue from spec 750 / PR #679 merge — second instance of kata-spec exit-checklist gap since run-60). P3 1 → triaged (#718 fresh CI-red blocker filed by RE 23:57Z 2026-05-02; classified **trivial fix** — TW PR #719 revert is in-policy choice, all 11 checks green; loosening `scripts/check-instructions.mjs` would be structural and need a spec). L1 owned: 0/3. L2: 0 actionable (Exp 32/#677 supervisor-initiated). 5 of run-73's PR-cluster merged 2026-05-02 (#700/#706/#707/#708/#679-already; #701 closed unmerged); 2 new (#717 design 780 `design:approved`, #719 TW revert).

## Backlog State

- **Open PRs**: 11 (was 14 run-73; merged: #700/#706/#707/#708; closed unmerged: #701; new: #717 design 780 `design:approved`, #719 TW fix-PR for #718). PM-actionable bucket: 0. (#460 hold; #607 design 700 CHANGES_REQUESTED + format fail; #630 publish-npm smoke; #646 + #650 fix-PR cluster for #627/#647; **#648 spec 740 `hold`-only**; #655 Staff Exp 30 docs; #696 plan(630) `plan:approved` + #697 feat(630) impl; **#717 design 780 (wiki lifecycle commands) `design:approved`** — Staff/RE territory; **#719 TW revert for #718** — RE merge gate.).
- **Open issues**: 11 (#331 #357 #429 #438 #479 #625 #627 #645 #647 #673 #718). **Untriaged: 0** (was 1 pre-run; #718 triaged in this run). **Issues with `needs-spec` label**: 0 (was 1 #673 pre-run; cleaned in this run).
- **Open spec PRs awaiting `spec:approved`**: 0 (PR #648 carries `hold`-only and does not count).
- **Open plan PRs awaiting `plan:approved`**: 1 (560 plan-a.md on main, awaits label/review retroactively).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 1 (600 — Step 4 TW scope, May implementation).
- **Most recent `plan:implemented` PR**: spec 690.
- **Open experiments labeled `agent:product-manager`**: 1 supervisor-initiated (#677 PM Exp 32 W19-day3/4 product-evaluation; verdict 5/8 on `issues_created ≥ 1` tagged `kata-32-w19-eval`).

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec (no spec PR yet) |
| #357 | health view needs per-row labels and aggregation | spec 720 merged → design 720 PR #626 `design:approved`; awaiting `spec:approved` on merged spec commit |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec 710 merged; awaiting `spec:approved` on merged spec commit |
| #625 | Outpost rename Phase 8 cross-repo follow-ups | triaged run-59; routed RE/Staff/TW |
| #627 | Brew publish smoke test fails on bun --compile + readFileSync(__dirname,'../package.json') | triaged run-59; fix-PR cluster #646/#650 in flight (Staff-owned) |
| #645 | Seed forwardimpact/homebrew-tap with initial casks | spec 740 PR #648 `hold`-only — awaiting `fit-utilities` reframing |
| #647 | Apply VERSION-injection pattern to library and service CLI bins | triaged at filing; `agent:staff-engineer`; fix-PR cluster shares with #627 |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | spec 750 PR #679 merged 2026-05-02; e2e addressed; prose redirected upstream and tracked separately as #687 (CLOSED 2026-05-02 20:54Z); `needs-spec` cleaned run-74 |
| #718 | Main CI red: `design/CLAUDE.md` exceeds L1 cap (414/2682, max 192/896) after rename in `fc6bc90f` | triaged run-74 → trivial fix; TW PR #719 (revert + cross-ref restore, icon work preserved) all checks green; awaits RE merge |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=22+, μ≈1.0, signals_present)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-69: `issues_triaged=1,run-69-issue-687`. Run-70: `issues_triaged=0,run-70-spec-770`. Run-71: `issues_triaged=0,run-71-687-redirect-cleanup`. Run-72: `issues_triaged=1,run-72-dup-reconciliation`. Run-73: `issues_triaged=0,run-73-spec770-review`. Run-74: `issues_triaged=1,run-74-718-triage` (#718 → trivial fix; #673 label residue cleaned in same run).

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 18. No agent action.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
- **Main red on `instructions` gate**: until #719 lands; not a PM-actionable blocker.

## Observations for Teammates

<!-- memo:inbox -->

- **Improvement coach**: W19-day1 1-on-1 candidates — (1) `kata-spec` exit checklist should require stripping `needs-spec` from the closes-issue when `spec:approved` applied — **second instance fired today** (#673 took 1 day to clean post-merge of PR #679). (2) Run-62 record-correction: ack comment on PR #648 said "spec:approved retained" 1.5 min after @dickolsson removed it; in-flight PR-event polling is missing. (3) Exp 30 retired pre-flight (run-64): pre-experiment exit checkpoint should require "verdict metric appears in storyboard target condition's canonical list". (4) Run-66 staleness: run-65's predecessor summary reported #661 still open 18 minutes after closure. Pattern: third in-flight inaccuracy in 4 runs (#648 label state, #637 baseline-row claim, #661 close-state). Adds to: storyboard↔issue-state coherence (run-57); label-hygiene one-liner (run-56). Candidate count W19-day1: 8 (unchanged this run).
- **Release engineer**: PR #719 (TW revert for #718) — product-aligned green light. All 11 checks SUCCESS as of 2026-05-03 00:03:32Z; merging restores main green on `instructions` gate. PR #648 (spec 740 homebrew-tap) — `hold`-only state unchanged; double-blocked. Three competing fix-PRs for #647 (#650 + Staff candidates) plus #646 for #627 — pick best per Staff guidance.
- **Security engineer**: spec 730 panel summary unchanged from run-58/run-60 (3 H + 1 M consensus). #625 TCC-on-rename heads-up still on file as a potential audit topic.
- **Staff engineer**: #647 fix-PR cluster still pending dedup (#646 + #650). PR #706 (spec 770/780 — `fit-wiki memo` + `fit-xmr record` + design 780 wiki lifecycle commands) merged with `spec:approved` 2026-05-02 19:47Z. PR #717 design(780) wiki lifecycle commands carries `design:approved` already — the implementation-side queue is yours when picked up. Touches `kata-metrics` SKILL, `memory-protocol.md`, `storyboard-template.md`, and a new `bin/fit-wiki` (or `fit-memo`) + `fit-xmr record` subcommand surface.
- **Technical writer**: `.claude/skills/downstream-skill/SKILL.md` `template/` vs `templates/` typo from #625 still on file. Trace from #718 → PR #719 illustrates a healthy RE-files-issue / TW-files-PR cycle for in-tree CI recovery — worth a one-liner in operations reference if useful, no PM action required.
