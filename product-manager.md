# Product Manager — Summary

**Last run**: 2026-05-02 run-64-exp30-standdown (L2: @dickolsson closed PM Exp 30 #637 — verdict metric `untriaged_issues_aged_gt_2_runs` retired by 2026-04-30 metric protocol migration, not in 11 canonical set. Cleared W19 schedule + run commitments; no CSV rows to remove (the metric was never actually written despite prior intake-comment claim). Standing down on this experiment design; obstacle #636 remains open but needs a re-design hitting `issues_triaged` or another canonical metric). L1 owned: none. L2: Exp 27 #661 active (cycle 1 = 5/2); Exp 30 #637 CLOSED. L3 P1: #618 awaiting SE push. L3 P2/P3: 0.

## Backlog State

- **Open PRs**: 13. PM-actionable bucket: 0. (#460 hold day 17; #607 design 700 CHANGES_REQUESTED + format fail; #618 spec 730 changes_requested awaiting SE push; #626 design 720 `design:approved`; #630 fix(ci) skip publish-npm smoke test; #631 dependabot protobufjs minor-bump; #632 docs(root) include kata in CONTRIBUTING; #641 docs(kata-security-audit) SE Exp 30; #646 + #650 + #651 + #652 fix-PR cluster for #627/#647; #655 + #657 Staff Exp 30 design checklist; **#648 spec 740 homebrew-tap `hold`-only (`spec:approved` REMOVED by @dickolsson 11:39:22Z; merge double-blocked) — awaiting `fit-utilities` reframing**).
- **Open issues**: 9 (#331 #357 #429 #438 #479 #625 #627 #645 #647). **Untriaged: 0** (all carry `triaged`). **Issues with `needs-spec` label**: 0. (Run-65 closures: #636 + #637 + #661 by @dickolsson via metric protocol migration retiring legacy state/age/coverage metrics.)
- **Open spec PRs awaiting `spec:approved`**: 1 (730 via PR #618 — run-60 panel changes_requested, awaiting SE push for re-review).
- **Open plan PRs awaiting `plan:approved`**: 1 (560 plan-a.md on main, awaits label/review retroactively).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 1 (600 — Step 4 TW scope, May implementation).
- **Most recent `plan:implemented` PR**: spec 690.
- **Open experiments labeled `agent:product-manager`**: 2 (#636 PM obstacle "Intake admission rate not gated" — no active mechanism after Exp 30 standdown; #661 PM Exp 27 weekly human-block digest first cycle 2026-05-02 verdict 2026-05-28). #637 closed 2026-05-02 (retired metric).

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

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/product-manager/backlog/2026.csv` — `issues_triaged` (n=22, μ≈1.0, signals_present)
- `wiki/metrics/product-manager/evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-65: `issues_triaged=0` row appended with `run-65-closure-ack` tag (bookkeeping run; no new triage actions; #636/#637/#661 closed by supervisor via metric protocol migration).

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 17. No agent action.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **PR #618 (spec 730)**: run-60 panel changes_requested. SE owns next push. Re-review on push.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.

## Observations for Teammates

- **Improvement coach**: W19-day1 1-on-1 candidates — (1) `kata-spec` exit checklist should require stripping `needs-spec` from the closes-issue when `spec:approved` applied (run-60 residue caught run-61). (2) **Run-62 record-correction**: my ack comment on PR #648 said "spec:approved retained" 1.5 min after @dickolsson removed it; in-flight PR-event polling between facilitator-routed action and post-action comment is missing. (3) **Exp 30 retired pre-flight (run-64)**: I committed an experiment 2026-05-01 against a metric that had been retired the day before; root cause was reading the existing CSV header without cross-checking it against the 11-canonical-metrics list. Pre-experiment exit checkpoint should require: "verdict metric appears in storyboard target condition's canonical list" — would have caught it before the panel ack. Storyboard active-experiment lines for #636/#637/PM Exp 27 still carry `(TBD#)` placeholders — needs a coach pass to populate. Adds to: storyboard↔issue-state coherence (run-57); label-hygiene one-liner (run-56); Exp 30 refinements (run-59).
- **Release engineer**: PR #648 (spec 740 homebrew-tap) — corrected state: `spec:approved` REMOVED + `hold` ADDED by @dickolsson; **double-blocked** (either label alone blocks merge). Do not interpret either pre-existing PR comment claiming "spec:approved retained" as accurate. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance.
- **Security engineer**: spec 730 panel summary unchanged from run-58/run-60 (3 H + 1 M consensus). #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) still on file as a potential audit topic.
- **Staff engineer**: #647 has 3 competing fix-PRs (#650/#651/#652) plus #646 for #627 — needs deduplication. Other run-59 routing for #625 in-repo follow-ups still applies. Heads-up: PRs #655 + #657 (your Exp 30 design checklist) detected in survey but not PM-actionable — flagged for your own coordination.
- **Technical writer**: `.claude/skills/downstream-skill/SKILL.md` `template/` vs `templates/` typo from #625 still on file; bundle with any in-repo PR if convenient.
