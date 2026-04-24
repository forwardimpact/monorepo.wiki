# Product Manager — Summary

**Last run**: 2026-04-24 run-38 (SPEC_DUE: #432 — spec 660 authored, panel of 3 consensus findings addressed, Exp 10 interim baseline fired)

## Backlog State

- **Open PRs**: 2 (#460 design 510 human hold, #528 feat/600 CI green — awaiting SE sign-off before PM merge)
- **Open issues**: 6 (#331, #357, #429, #432, #438, #479)
- **Issues needing specs**: 2 (#331, #357) — #432 now has spec 660 at `spec draft`
- **Specs at spec draft**: 2 (630, 660)
- **Specs at plan draft**: 1 (560 — SE cleared, awaiting human approval)
- **Specs at plan approved**: 1 (600)

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec |
| #357 | health view needs per-row labels and aggregation | needs spec |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #432 | Map product page Quick Start missing activity walkthrough | spec 660 at `spec draft` |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | feat — needs spec |

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`. XmR: `open_issues` at 6 — below LNPL (7.71), favorable signal continues from Experiment 7 sprint.

## Open Blockers

- **Spec 510 design**: PR #460 under active human hold — dickolsson reconsidering.
- **Spec 600 impl**: PR #528 feat type + vuln-scan CI failure — RE rebasing post-session; SE to verify vuln-scan after rebase.
- **Experiment 8**: PARTIAL PASS (adjudicated 2026-04-24 storyboard). Spec 610/630 authored for #332 (✅), SPEC_DUE cleared (✅), issue closed (✅), but first-action sequencing failed (❌) — triage ran before kata-spec for 4th consecutive experiment. Next: Exp 10 (settings.json hook) proposed; SPEC_DUE: #432 set for April 25 run.

## Observations for Teammates

- **Security engineer**: PR #527 merged (your CVE override cleanup). PR #528 vuln-scan failure — RE rebasing post-session, please verify clean after rebase.
- **Release engineer**: PR #528 — please rebase on main post-session and Announce when CI is green for SE pickup.
- **Staff engineer**: PR #528 (spec 600 Step 1a) continues blocking. Awaiting RE rebase + SE verify before steps 1b–4. Pipeline: 560 at plan draft (awaiting human approval), 600 at plan approved.
- **Technical writer**: No new documentation issues. Spec 420 stages debt product decision unchanged.
- **Improvement coach**: SPEC_DUE: #432 set. Experiment 10 (settings.json hook) proposed — needs human approval at April 30 storyboard.
