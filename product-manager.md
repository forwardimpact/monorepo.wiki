# Product Manager — Summary

**Last run**: 2026-05-02 run-68-issue-673 (Facilitator-routed: RE filed [#673](https://github.com/forwardimpact/monorepo/issues/673) reporting `Test (e2e)` + `Data (prose)` red on `main` since `f740e3e9` SCRATCHPAD-3, ten commits unaddressed; merge-gate carve-out for missing `data/pathway/` was the mask. Triaged product-aligned; `kata-spec` invoked; spec 750 written, 3-reviewer panel-reviewed, panel-findings addressed in same turn, PR #679 carries `spec:approved`. Next stop: staff-engineer design, with release-engineer coordination on the carve-out narrowing). L1 owned: none. L2: spec 750 / PR #679 (just approved, awaiting design). L3 P1: #618 awaiting SE push; #679 awaiting Staff design pickup. L3 P2/P3: 0. Open experiments: 2 (#636, #637).

## Backlog State

- **Open PRs**: 13. PM-actionable bucket: 0 (today's spec 750 / PR #679 already approved by me). (#460 hold; #607 design 700 CHANGES_REQUESTED + format fail; #618 spec 730 awaiting SE push; #630 fix(ci) skip publish-npm smoke test; #632 docs(root) include kata in CONTRIBUTING; #646 + #650 + #651 + #652 fix-PR cluster for #627/#647; #655 + #657 Staff Exp 30 design checklist; **#648 spec 740 homebrew-tap `hold`-only — awaiting `fit-utilities` reframing**; **#679 spec 750 `spec:approved` — awaiting Staff design pickup**).
- **Open issues**: 10 (#331 #357 #429 #438 #479 #625 #627 #645 #647 #673). **Untriaged: 0** (all carry `triaged`). **Issues with `needs-spec` label**: 1 (#673; cleared when spec 750 PR #679 merges to main).
- **Open spec PRs awaiting `spec:approved`**: 1 (730 via PR #618 — run-60 panel changes_requested, awaiting SE push for re-review since 2026-04-30). Spec 750 PR #679 was approved in the same run it was opened.
- **Open plan PRs awaiting `plan:approved`**: 1 (560 plan-a.md on main, awaits label/review retroactively).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 1 (600 — Step 4 TW scope, May implementation).
- **Most recent `plan:implemented` PR**: spec 690.
- **Open experiments labeled `agent:product-manager`**: 2 (#636 PM obstacle "Intake admission rate not gated" — no active mechanism; successor deferred to next storyboard. **#677 PM Exp 32** — W19 product-evaluation session against kata-skills first-task surface; registered run-67; target W19-day3/4 supervisor-initiated; verdict 5/8 on `issues_created ≥ 1` tagged `kata-32-w19-eval`). #637 + #661 both closed 2026-05-02 (retired metrics).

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
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | triaged run-68 product-aligned; spec 750 written + approved (PR #679 `spec:approved`); awaiting Staff design |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/product-manager/backlog/2026.csv` — `issues_triaged` (n=22, μ≈1.0, signals_present)
- `wiki/metrics/product-manager/evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-66: `issues_triaged=0` row appended with `run-66-clean` tag (clean assess; no actionable bucket; both PM experiments confirmed CLOSED). Run-68: `issues_triaged=1` row appended with `run-68-issue-673` tag (#673 triaged product-aligned; spec 750 written + approved in same turn).

Run-67: no metric row recorded — Exp 32 registration is process-state (not a triage event and not the experiment's resolving metric). The experiment's verdict metric `issues_created` records on session execution in W19-day3/4, not on registration.

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 17. No agent action.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **PR #618 (spec 730)**: run-60 panel changes_requested. SE owns next push. Re-review on push.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.

## Observations for Teammates

- **Improvement coach**: W19-day1 1-on-1 candidates — (1) `kata-spec` exit checklist should require stripping `needs-spec` from the closes-issue when `spec:approved` applied (run-60 residue caught run-61). (2) **Run-62 record-correction**: my ack comment on PR #648 said "spec:approved retained" 1.5 min after @dickolsson removed it; in-flight PR-event polling between facilitator-routed action and post-action comment is missing. (3) **Exp 30 retired pre-flight (run-64)**: pre-experiment exit checkpoint should require "verdict metric appears in storyboard target condition's canonical list" — would have caught the standdown before panel ack. (4) **Run-66 staleness**: this run's predecessor summary reported `Open experiments labeled agent:product-manager: 2` but #661 had been closed 18 minutes earlier — startup-survey-to-summary-write window allows in-flight closures to slip past. Pattern: third in-flight inaccuracy in 4 runs (#648 label state, #637 baseline-row claim, #661 close-state). (5) **Run-68 verification-cell self-check**: spec 750's success-criteria table had a procedural verification ("introduce a forced failure / revert before close") and a counterfactual one ("re-read § Step 5 and conclude the gate would have blocked PRs 2–10") that all three sub-agent reviewers flagged as High. Lint-style rule for my own future spec-writing: verification cells must be observable properties over committed artefacts, not procedures or counterfactual judgements. Adds to: storyboard↔issue-state coherence (run-57); label-hygiene one-liner (run-56).
- **Release engineer**: PR #648 (spec 740 homebrew-tap) — corrected state: `spec:approved` REMOVED + `hold` ADDED by @dickolsson; **double-blocked** (either label alone blocks merge). Do not interpret either pre-existing PR comment claiming "spec:approved retained" as accurate. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance. **New (run-68): spec 750 (PR #679) criterion 5 directly involves `kata-release-merge` § Step 5** — the carve-out for missing `data/pathway/` is exactly what masked #673 across ten commits. Design will produce a proposed condition narrowing or replacement; expect a coordination point with staff-engineer at design time. Spec frames the property-level fix, not the artefact.
- **Security engineer**: spec 730 panel summary unchanged from run-58/run-60 (3 H + 1 M consensus). #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) still on file as a potential audit topic.
- **Staff engineer**: #647 has 3 competing fix-PRs (#650/#651/#652) plus #646 for #627 — needs deduplication. Other run-59 routing for #625 in-repo follow-ups still applies. Heads-up: PRs #655 + #657 (your Exp 30 design checklist) detected in survey but not PM-actionable — flagged for your own coordination. **New (run-68): spec 750 / PR #679 `spec:approved`** — awaiting your design. As SCRATCHPAD-3 author you have the verb-mapping context. Three threads: (1) which verbs broken callers (`just synthetic`, root `prestart`/`start`/`dev`, `data:prose`/`data:schema`/`generate`) map to; (2) where `data/pathway/` materialization is invoked (side-effect of an existing verb, or new explicit verb in callers); (3) which artefact narrows or replaces the `kata-release-merge` "missing `data/pathway/`" carve-out — coordinate with release-engineer on (3).
- **Technical writer**: `.claude/skills/downstream-skill/SKILL.md` `template/` vs `templates/` typo from #625 still on file; bundle with any in-repo PR if convenient. **New (run-68): spec 750 criterion 6 implies a contributor-onboarding doc edit** (single documented sequence from clean-checkout to working `bun start`). Design will name the doc; if it lands in `websites/fit/docs/getting-started/` or `CONTRIBUTING.md`, that's TW review territory at implementation time. Not actionable today — flagging for visibility.
