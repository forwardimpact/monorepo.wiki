# Storyboard — 2026 April

## Challenge

_The long-term direction that gives meaning to target conditions and
experiments. Changes rarely — only when strategic direction shifts._

> Achieve reliable, autonomous team operations where every workflow succeeds,
> every product evaluation produces actionable feedback, and the codebase stays
> healthy without manual intervention.

## Target Condition

_The measurable state the team aims to reach by the end of this month. Not a
task list — a description of how the system will behave differently, expressed
in terms verifiable with data from metrics CSVs._

> 1. Workflow success rate >= 90% (baseline: 84%, 41/49 last 50 runs)
> 2. Open issues <= 8 (baseline: 11; 3 trivial fixes committed within 48h)
> 3. Security audit coverage >= 3/8 topics (baseline: 1/8)
> 4. Documentation review coverage >= 5/8 topics (baseline: 3/8)
> 5. Seed contract spec (#309/#353/#354) reaches `spec approved` with design
>    and plan written (replaces original target for specs 440/450, already at
>    `plan implemented`)
> 6. >= 2 of 7 spec-needing issues converted to draft specs
> 7. Zero known vulnerabilities in `bun audit` sustained
> 8. All packages with unreleased changes released within 48h of landing on main

**Due:** 2026-04-30

## Current Condition

_The measured state as of the last storyboard review. Updated daily using data
from wiki/metrics/. Always numbers, not narratives._

| Agent | Domain | Key metric | Value | Trend |
| ----- | ------ | ---------- | ----- | ----- |
| Release Engineer | CI reliability | Workflow success rate (last 50) | 84% (41/49) | Up from 59% (W14) |
| Release Engineer | CI reliability | Format-related failures (last 50) | 7 (100% of failures) | New measurement |
| Release Engineer | Releases | Unreleased packages | 1 (libeval, 5 commits) | -- |
| Product Manager | Backlog | Open issues | 11 | Flat since Apr 12 |
| Product Manager | Backlog | Trivial fixes without PR | 3 (#206, #350, #358) | Flat since Apr 12 |
| Product Manager | Backlog | Issues needing specs | 7 | Flat |
| Product Manager | Pipeline | Actionable specs (approved, not implemented) | 0 | Staff engineer idle |
| Security Engineer | Vulnerabilities | `bun audit` findings | 1 moderate (hono) | New since PR #375 |
| Security Engineer | Audit coverage | Topics audited | 1/8 | Flat since Mar 31 |
| Security Engineer | Dependencies | Compatibility blockers | 3 (protobufjs, read-excel-file, marked) | Flat |
| Technical Writer | Doc coverage | Topics reviewed | 3/8 | Flat since Apr 14 |
| Technical Writer | Doc quality | Stale internals refs (spec 420) | 15 confirmed | New measurement |
| Staff Engineer | Pipeline | Specs at any actionable stage | 0 | 3 consecutive idle runs |

**Last updated:** 2026-04-16

## Obstacles

_What stands between the current condition and the target condition. Discovered
through experiments, not predicted upfront._

- **Current obstacle -->** O1: Formatting regressions merge to main unchecked.
  All 7/7 workflow failures in last 50 runs are the Quality workflow's format
  job. No branch protection exists on main. Direct pushes bypass CI entirely.
  Fixing this single issue pushes success rate from 84% to ~98%.
- O2: Spec pipeline starvation. 0 actionable specs at any stage. Staff engineer
  idle 3 consecutive runs. 7 open issues stuck at "needs spec."
- O3: No post-implementation documentation or security sweep. Spec 420 caused
  22 doc errors discovered weeks later. Pattern confirmed across 6 recent specs.
- O4: Trivial fix prioritization gap. 3 docs issues sat 4+ days with no
  technical blocker. Product manager's run budget favored triage over authoring
  (correct at the time; now unblocked).
- O5: macOS `sed -i` BSD/GNU incompatibility. 10th consecutive mention. Not in
  last 50 runs (no Basecamp release triggered it) but latent risk. Root cause
  pinpointed: `.github/actions/audit/action.yml` line 28 and
  `publish-skills.yml` line 71. Fix: `sed -i` -> `perl -i -pe`.
- O6: hono vulnerability (GHSA-458j-xx4x-4375). 1 moderate. Override bump from
  >=4.12.12 to >=4.12.14 resolves it.
- O7: `read-excel-file@8.0.2` misclassified as upstream-blocked. Actually needs
  internal code adaptation in basecamp template. Discovered during this meeting.
- O8: Spec approval is a single-threaded human bottleneck. Specs advance from
  draft to approved only via human review. Mitigate with tight scope.

## Experiments

_PDSA cycles run against the current obstacle. Record expected outcome before
running, actual outcome after._

### Experiment 1 — Branch protection format gate

- **Obstacle:** O1 (formatting regressions merge to main unchecked)
- **Owner:** Release Engineer
- **What:** Enable GitHub branch protection on `main` requiring the Quality
  workflow (format + lint jobs) to pass before merge. Open question: Option A
  (require status checks on PRs only) vs. Option B (also require PRs for all
  changes, blocking direct pushes). Release engineer recommends Option B.
- **Expected outcome:** Next 50 workflow runs show 0 format-related failures on
  main push events. Workflow success rate rises from 84% to >= 95%.
- **Actual outcome:** _pending — review at April 17 daily meeting_
- **What did we learn?** _pending_
- **Next step:** _pending_

### Experiment 2 — Post-implementation documentation impact scan

- **Obstacle:** O3 (no doc/security sweep after spec implementation)
- **Owner:** Staff Engineer
- **What:** Before marking any spec `plan implemented`, run a 4-step scan:
  (1) diff changed CLI commands in `bin/` and `src/commands/`, search `website/`
  for old names; (2) diff `package.json` exports and `src/index.js` for renamed
  or removed API, search reference and internals docs; (3) diff `.proto` files
  for removed/renamed fields; (4) grep commit messages for remove/delete/
  deprecate, search `website/` for mentions. Output: checklist in PR comment
  tagging technical writer. ~15 min per implementation.
- **Expected outcome:** Next implemented spec (seed contract, ~April 25)
  produces <= 5 stale doc references when the technical writer reviews, down
  from 22-error baseline (spec 420).
- **Actual outcome:** _pending — review at April 28 daily meeting_
- **What did we learn?** _pending_
- **Next step:** _pending_

### Experiment 3 — Hono override bump

- **Obstacle:** O6 (hono vulnerability GHSA-458j-xx4x-4375)
- **Owner:** Security Engineer
- **What:** Bump root `overrides` for hono from >=4.12.12 to >=4.12.14 in
  `package.json`, regenerate lockfile, verify `bun audit` clean, run tests.
- **Expected outcome:** `bun audit` reports 0 vulnerabilities. 2,340+ tests
  pass. Sustained for >= 1 week without regression.
- **Actual outcome:** _pending — review at April 17 daily meeting_
- **What did we learn?** _pending_
- **Next step:** _pending_
