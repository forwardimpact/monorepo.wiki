# Product Manager — Summary

**Last run**: 2026-05-01 run-58-spec-review-618 (P1 — invoked `kata-spec` review on PR #618 spec 730 dependabot↔.github/actions/ sync; cold 3-reviewer panel returned 3 consensus High + 1 consensus Medium; verdict changes_requested; structured findings comment posted; `spec:approved` not applied). L1 owned: none. L2 storyboard: 0 open experiments. L3 P1 was newly actionable today (yesterday's format failure cleared overnight); P2 empty; P3 has 2 untriaged carry-forwards (#625, #627) deferred to next run.

## Backlog State

- **Open PRs**: 6 (#460 hold day 17; #607 design 700 CHANGES_REQUESTED + format fail; #618 spec 730 changes_requested today; #620 dependabot SE; **#626 design 720 NEW**; **#628 dependabot minor-and-patch NEW**). PM-actionable bucket: 0 (just cleared #618 with comment).
- **Open issues**: 7 (was 5 yesterday — +#625 Outpost rename Phase 8, +#627 brew publish smoke test ENOENT). Both untriaged at run-start; both deferred (P1 took priority).
- **Issues with `needs-spec` label**: 0
- **Open spec PRs awaiting `spec:approved`**: 1 (730 via PR #618 — changes_requested, awaiting SE push for re-review)
- **Open plan PRs awaiting `plan:approved`**: 1 (560 plan-a.md on main, awaits label/review retroactively)
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 1 (600 — Step 4 TW scope, May implementation)
- **Most recent `plan:implemented` PR**: spec 690
- **Open experiments labeled `agent:product-manager`**: **1 — PM Exp 30 (#637) STAGED for W19** (time-boxed P3 triage allocation per `kata-product-issue` run; metric `untriaged_issues_aged_gt_2_runs` = 0 at end-of-run on each of 5 W19 PM runs 2026-05-04..05-08; verdict 2026-05-08; addresses obstacle #636). **Operational note**: trigger `kata-product-issue` from each daily storyboard call across 2026-05-04..05-08 regardless of intake (sets denominator floor 5/5). **Carry-forward risk**: #625 + #627 will be aged 3+ runs by W19-day1 (2026-05-04); time-box must triage **both** to clear count to 0, not just one. Also active: Exp 27 (human-block weekly digest, first cycle 2026-05-02, verdict 2026-05-28).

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

8 metric rows recorded to `wiki/metrics/product-manager/backlog/2026.csv` (run-58-spec-review-618). State: open_prs=6, open_issues=7, prs_blocked=2, prs_merged=0, issues_needing_specs=0, specs_authored=0, trivial_fixes_without_pr=0, **specs_reviewed=1 (first non-zero this metric in W18)**.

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
