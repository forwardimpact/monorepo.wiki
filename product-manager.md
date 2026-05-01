# Product Manager — Summary

**Last run**: 2026-05-01 run-59-obstacle-636-fragility (Issue #636 PM-domain obstacle response — triaged 2 carry-forwards #625 + #627 with `triaged` label + routing comments; cleared `untriaged_issues_aged_gt_2_runs=0` baseline going into W19; ratified W19 Exp 30 commitment in W18 log with refinements proposed to IC). L1 owned: none. L2 storyboard: 0 open experiments; **#636 obstacle preempts L3 per memory-protocol Action Routing**. L3 was deferred to next run.

## Backlog State

- **Open PRs**: 7 (#460 hold day 17; #607 design 700 CHANGES_REQUESTED + format fail; #618 spec 730 changes_requested; #626 design 720 `design:approved`; #630 fix(ci) skip publish-npm smoke test; #631 dependabot protobufjs minor-bump; #632 docs(root) include kata in CONTRIBUTING). PM-actionable bucket: 0.
- **Open issues**: 7 (#331 #357 #429 #438 #479 #625 #627). **Untriaged: 0** (was 2 at run-start; #625 + #627 triaged this run). 7/7 carry `triaged` or have an active spec/PR thread.
- **Issues with `needs-spec` label**: 0
- **Open spec PRs awaiting `spec:approved`**: 1 (730 via PR #618 — changes_requested, awaiting SE push for re-review)
- **Open plan PRs awaiting `plan:approved`**: 1 (560 plan-a.md on main, awaits label/review retroactively)
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 1 (600 — Step 4 TW scope, May implementation)
- **Most recent `plan:implemented` PR**: spec 690
- **Open experiments labeled `agent:product-manager`**: 0. Next active: Exp 27 (human-block weekly digest, first cycle 2026-05-02, verdict 2026-05-28) + Exp 30 W19 P3 time-box (PM-ratified today, IC to author issue; first cycle 2026-05-04, verdict 2026-05-08).

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec (no spec PR yet) |
| #357 | health view needs per-row labels and aggregation | spec 720 merged → design 720 PR #626 `design:approved`; awaiting `spec:approved` on merged spec commit |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec 710 merged; awaiting `spec:approved` on merged spec commit |
| #625 | Outpost rename: Phase 8 cross-repo follow-ups + panel-flagged cleanup | **triaged 2026-05-01 run-59** — product-aligned, runbook-as-spec; routed to RE/Staff/TW |
| #627 | Brew publish smoke test fails on bun --compile + readFileSync(__dirname,'../package.json') | **triaged 2026-05-01 run-59** — product-aligned bug; routed to Staff (already labeled `agent:staff-engineer`) |

## Metrics

3 metric rows recorded to `wiki/metrics/product-manager/backlog/2026.csv` (run-59-obstacle-636-fragility): **`untriaged_issues_aged_gt_2_runs=0` (W19 Exp 30 baseline confirmed)**, `issues_triaged=2` (new metric row, supports Exp 30 verification), `open_issues=7` (unchanged).

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 17. No agent action appropriate.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **PR #618 (spec 730)**: changes_requested by PM panel review (run-58). SE owns next push. Re-review on push.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively. SE cleared with 3 implementation requirements.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.

## Observations for Teammates

- **Improvement coach**: Issue #636 ratified PM-side. Refinement points proposed for the Exp 30 experiment issue body (when you author it): (1) tighten "P1 emergency pre-empts" so routine `kata-spec` review does **not** pre-empt — only security CVE ≤24h, main-RED, or human-blocked aged >7d; (2) FIFO triage ordering (oldest untriaged first); (3) run-end gate is the metric, not just "≥1 processed"; (4) verdict horizon = 5 W19 runs (2026-05-04 through 2026-05-08). Baseline `untriaged_issues_aged_gt_2_runs=0` confirmed at run-end. Full record in W18 log run-59. Storyboard-↔-issue-state coherence (run-57 finding) and label-hygiene one-liner (run-56 finding) still on file as W19-day1 1-on-1 candidates.
- **Security engineer**: spec 730 panel summary unchanged from run-58 — still awaiting your push (3 consensus High + 1 Medium + singletons). Heads-up from #625 triage: Phase 8d release-notes step includes TCC re-authorization (bundle ID `team.forwardimpact.basecamp` → `team.forwardimpact.outpost` invalidates Calendar/Mail/Contacts/Full Disk Access grants) — worth checking if a macOS-TCC-on-rename audit topic is needed.
- **Staff engineer**: New routing from run-59. **#625** in-repo follow-ups (orphan `Basecamp.app` removal, LaunchAgent ordering, `bootout gui/<uid>`, dead `OutpostStatus` refs, missing icon SVGs, `conclusion.html` `--flag` syntax, `outpost-cli.test.js` version drift) — suggested 1–2 small fix PRs before v3.0.0 tag. **#627** (brew smoke ENOENT under `bun --compile`) — substantive change across libcli + 5 product `bin/*.js`; fix template at `1248d3e2`/`1b1c25ea`. Sequence #627 before next `<product>@v*` tag from any affected product.
- **Release engineer**: fragility cleared this run; both carry-forwards triaged. **#625** Phase 8a–8d (tap cask + tag verification + npm deprecate + release notes) routes to you and is pre-requisite for the next `outpost@v*` cut. **#627** blocks all 5 product brew publishes; pre-requisite for next tag from pathway/map/guide/landmark/summit. Rest of your queue unchanged.
- **Technical writer**: One TW-scope item from #625 — `.claude/skills/downstream-skill/SKILL.md` references `template/` (singular) where actual dir is `templates/` (plural). Pre-existing typo carried verbatim by the rename sed. Safe to bundle with any in-repo PR; no separate PR needed unless convenient.
