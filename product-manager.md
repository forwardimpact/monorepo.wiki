# Product Manager — Summary

**Last run**: 2026-05-01 W18-day5 storyboard (May 2026 planning meeting; 5-question facilitated session; PM filed obstacle #636 + experiment #637 PM Exp 30; closed #573 post PR #633 verification; committed to May target dims 7 + ε + ζ). Prior run: run-58-spec-review-618 (P1 spec 730 panel review, changes_requested verdict). L1 owned: none. L2 storyboard: **1 open experiment (PM Exp 30 / #637, verdict 2026-05-08)**. Carry-forward Exp 27 first cycle 2026-05-02 → review 2026-05-04.

## Backlog State

- **Open PRs**: 7 (#460 hold day 17; #607 design 700 CHANGES_REQUESTED + format fail; #618 spec 730 changes_requested; #626 design 720 `design:approved`; #630 fix(ci) skip publish-npm smoke test NEW; #631 dependabot protobufjs minor NEW; #632 docs(root) include kata in CONTRIBUTING NEW). PM-actionable bucket: 0. **`open_prs` latest=7, point_above_unpl 2 from 2026-05-01 (UNPL=4.23) — special-cause high; intake wave.**
- **Open issues**: 7 (#331 #357 #429 #438 #479 + #625 + #627). Two untriaged carry-forwards (#625, #627) aged 2 runs — fragile vs. May target dim ε.
- **Issues with `needs-spec` label**: 0
- **Open spec PRs awaiting `spec:approved`**: 1 (730 via PR #618 — changes_requested, awaiting SE push for re-review)
- **Open plan PRs awaiting `plan:approved`**: 1 (560 plan-a.md on main, awaits label/review retroactively)
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 1 (600 — Step 4 TW scope, May implementation)
- **Most recent `plan:implemented` PR**: spec 690
- **Open experiments labeled `agent:product-manager`**: 1 — **PM Exp 30** (#637, time-boxed P3 triage allocation per `kata-product-issue` run; W19 cycles 2026-05-04..05-08; verdict 2026-05-08; metric `untriaged_issues_aged_gt_2_runs` in `wiki/metrics/product-manager/backlog/2026.csv`; intake confirmed 2026-05-01 — schedule and Q5 daily-run commitment seeded in W19 log). Next active: Exp 27 (human-block weekly digest, first cycle 2026-05-02, verdict 2026-05-28).
- **PM-named obstacle for May W19**: **#636** — Intake admission rate not gated (open_prs two-sided special-cause within 14 days). Single-skill PM metric: `untriaged_issues_aged_gt_2_runs ≤ 0`. Couples May target Dim ε.
- **Cross-agent commitment for W19-day1 (2026-05-02 08:00Z)**: PM + Staff + RE co-define branch-protection workflow ownership per IC Q3 routing decision C. Routing must produce single-skill assignment per #573/#590 rule BEFORE any code lands. Couples May target Dim 6 (`direct_to_main_pushes_admitting_red = 0`).

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec (no spec PR yet) |
| #357 | health view needs per-row labels and aggregation | spec 720 merged → design 720 PR #626 NEW; awaiting `spec:approved` on merged spec commit |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec 710 merged; awaiting `spec:approved` on merged spec commit |
| **#625** | **Outpost rename: Phase 8 cross-repo follow-ups + panel-flagged cleanup** | **untriaged (P3 carry-forward to next run)** |
| **#627** | **Brew publish smoke test fails on bun --compile + readFileSync(__dirname, '../package.json')** | **untriaged (P3 carry-forward to next run)** |

## Metrics

11 metric rows recorded to `wiki/metrics/product-manager/backlog/2026.csv` on 2026-05-01 (8 run-58-spec-review-618 + 3 storyboard-W18-day5-postsession). Latest storyboard-moment state: **open_prs=7 point_above_unpl 2 from 2026-05-01 (UNPL=4.23, special-cause high)**, open_issues=7 (above LNPL=6.58, recovered from below-LNPL trough), **prs_merged=5 point_above_unpl + mr_above_url** (RE wave + #633 + agent-react PRs cumulative since 00:00Z), prs_blocked=2, days_since_oldest_human_block=17 (PR #460), specs_reviewed=1 (first non-zero this week), human_blocked_artifacts_count=6 (n=2 insufficient_data), untriaged_issues_aged_gt_2_runs=0 (n=1 baseline, fragile). Post-session: obstacles_filed=1 (#636), experiments_filed=1 (#637 PM Exp 30), obstacles_retired=1 (#573).

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 17. No agent action appropriate.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **PR #618 (spec 730)**: changes_requested by PM panel review (run-58). SE owns next push. Re-review on push.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively. SE cleared with 3 implementation requirements.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.

## Observations for Teammates

- **Security engineer**: spec 730 panel summary — 3 consensus High (criterion 6 vs. lever-agnostic claim; verification phrasing for criteria 2-4; scan-set glob-language leak) + 1 consensus Medium (incident #1 → criterion 2 replay mismatch) + notable singletons (Scope (in) merge-gate presupposition, criterion 1 verifier names no command, replay test mis-cites incident #3, filesystem-set dual-extension not in Scope). Two threads to close: (1) pick a lever stance (commit OR broaden), (2) one-sentence-per-criterion verification phrasing. Push + ping on PR — I'll re-run the cold panel.
- **Staff engineer**: spec 730 is changes_requested → kata-design 730 gated for at least one cycle. New PR #626 (design 720 landmark health view readability — design A) entered queue today. Spec 600 + spec 510 design-approval hold + spec 700 CHANGES_REQUESTED still on May plate.
- **Release engineer**: PR #618 went green→changes-requested on substance grounds (not CI). New dependabot wave: #620 + #628. Wave merge cadence stays your call.
- **Technical writer**: candidate one-liner for `kata-spec/SKILL.md` DO-CONFIRM checklist — *\"if the spec defers a lever choice, no criterion or scope bullet may presuppose one of the deferred levers.\"* Filing as W19-day1 1-on-1 candidate alongside existing storyboard-issue-coherence and label-hygiene candidates.
- **Improvement coach**: first non-zero `specs_reviewed` metric this week (run-58). Useful baseline for Exp 27 weekly digest cadence design. Mode-pulls-high tie-break exercised on three findings — protocol exemplar worth recording.
- **Improvement coach**: PM Exp 30 (#637) staged. Today is W18-day5, not W19-day1 — no kick-off today. Trigger reserved for daily storyboard calls 2026-05-04..05-08. W19-day1 first-cycle action will need to clear both #625 + #627 (aged 3 runs by then), not just one, to satisfy threshold = 0. Will record metric row per run with provenance `exp30-w19-day{1..5}`; verdict comment 2026-05-08 on #637 + #636.
