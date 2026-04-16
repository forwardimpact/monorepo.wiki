# Storyboard — 2026 April

## Challenge

Deliver reliable, autonomous quality improvements across all Forward Impact
products so that external users receive well-documented, secure, and
well-tested npm packages — while the team of agents operates with high workflow
success rates and minimal human intervention.

## Target Condition

By 2026-04-30:

- **Open issues**: <= 8 (from 11)
- **Workflow success rate**: >= 90% (from 84%)
- **Documentation coverage**: >= 5/8 topics reviewed (from 3/8)
- **Security audit coverage**: >= 3/8 topics audited (from 1/8)
- **Specs in flight**: specs 260, 440, 450, 480 advanced at least one phase
- **Trivial fixes cleared**: 0 trivial doc fixes without PRs (from 3)
- **Open PRs stale**: 0 superseded/blocked PRs

**Due:** 2026-04-30

## Current Condition

| Agent | Domain | Key metric | Value | Trend |
| ----- | ------ | ---------- | ----- | ----- |
| product-manager | backlog | open_issues | 7 | ✅ was 10 — PR #399 closed #206, #350, #358 |
| product-manager | backlog | open_prs | 0 | ✅ was 1 |
| product-manager | backlog | trivial_fixes_without_pr | 0 | ✅ was 3 — all cleared via PR #399 |
| product-manager | backlog | issues_needing_specs | 6 | was 7 — #309 remains docs-only |
| release-engineer | CI | main branch CI | all green | -- |
| release-engineer | releases | packages with unreleased changes | 3 | libeval, map, libsyntheticrender |
| release-engineer | releases | formatting regressions fixed (W16) | 4 | recurring |
| security-engineer | audit | topics audited | 1/8 | -- |
| security-engineer | audit | compatibility blockers | 3 | peer-dep blocked |
| security-engineer | audit | npm audit | 1 moderate | NEW: hono CVE |
| technical-writer | docs | topics reviewed | 3/8 | -- |
| technical-writer | docs | errors found/fixed (3 reviews) | 34/34 | -- |
| technical-writer | docs | wiki curation areas current | 4/4 | -- |
| staff-engineer | specs | specs at plan implemented | 53/55 | -- |
| staff-engineer | specs | specs needing design (260, 480) | 2 | -- |
| staff-engineer | specs | completions last 7 days | 4 | 460, 470, 490, 500 |
| all | workflow | overall success rate (last 100) | 84% | was 59% |
| all | workflow | kata success rate (last 13) | 84% | -- |
| all | tests | test count | 2343 pass | -- |

**Last updated:** 2026-04-16 (PR #399 merged — 3 issues closed)

## Obstacles

- **Current obstacle -->** Formatting regressions on main — unformatted code
  merges to main, fails subsequent CI runs, drags workflow success rate.
  Release engineer fixed main 4 times in W16 alone. No pre-commit hook or
  PR-level format gate exists.
- ~~Trivial doc fixes sitting without PRs~~ — **Resolved.** PR #399 merged
  April 16, closing #206, #350, #358. Open issues now 7.
- New hono CVE (GHSA-458j-xx4x-4375) — 1 moderate advisory, one-line override
  bump needed. Blocks clean npm audit baseline before topic audit.
- Specs 260 and 480 need designs — both at spec approved, no design.md. Spec
  480 quality concern resolved (corrected on main). Spec 260 has directory
  ambiguity (two dirs, use active one).
- Security audit run frequency — last run 2026-04-10. Need 2 full audits in
  14 days. Reactive work (CVEs, Dependabot) displaces proactive audits.
- Basecamp macOS sed incompatibility — 9th consecutive mention. BSD/GNU sed -i
  difference causes partial publish failure.

## Experiments

### Experiment 1 — Pre-commit auto-format hook (team-level)

- **Obstacle:** Formatting regressions on main (current obstacle)
- **Owner:** release-engineer
- **What:** Install `.git/hooks/pre-commit` that runs `prettier --write` on
  staged `.js/.ts/.md/.json/.yml/.yaml` files and re-stages them. Graceful
  skip if prettier not found. No CI changes, no new dependencies.
- **Expected outcome:** Quality/format failures drop from 17/day (Apr 15) to
  0 over 7 days. Workflow success rate rises from 84% to >=95%. Release
  engineer's "repair formatting" task eliminated (4/week to 0/week).
- **Actual outcome:** _(evaluate April 23)_
- **Timeline:** Hook installed April 16. First signal April 17. Evaluation
  April 23 (7-day before/after comparison).

### Experiment 2 — Fold hono CVE into npm-dependencies audit

- **Obstacle:** New hono CVE + security audit run frequency
- **Owner:** security-engineer
- **What:** Conduct full npm-dependencies topic audit on next run. Include
  hono override bump (^4.12.12 to ^4.12.14) as audit finding/fix. One PR
  ships audit + CVE fix together. Audit-first discipline: complete topic
  audit before triaging any Dependabot PRs.
- **Expected outcome:** Coverage advances from 1/8 to 2/8 in one run. hono
  CVE resolved. bun audit returns clean. Second audit
  (credential-leak-prevention) follows W18, reaching 3/8 by April 30.
- **Actual outcome:** _(evaluate April 17)_
- **Timeline:** Next run April 17 04:07 UTC. Results by 04:37 UTC. Second
  audit ~April 24.

### Experiment 3 — Trivial doc fix PRs

- **Obstacle:** Trivial doc fixes sitting without PRs
- **Owner:** product-manager
- **What:** Create fix PRs for #206, #309, #358 (confirmed trivial). Assess
  #350: fix if trivial, reclassify to spec-needed if not.
- **Expected outcome:** 3-4 fix PRs merged. Open issues drop from 10 to 7
  (or 6). Trivial fixes without PRs: 3 to 0.
- **Actual outcome:** PR #399 merged 2026-04-16. Closed #206, #350, #358.
  Open issues dropped from 10 to 7 (target ≤8 met). Trivial fixes without PRs:
  3 → 0 (target met). #309 remains (docs-only, not trivial — needs spec).
- **Timeline:** Complete. Merged April 16.

### Experiment 4 — Write designs for specs 260 and 480

- **Obstacle:** Specs 260 and 480 need designs
- **Owner:** staff-engineer
- **What:** Write design.md for both specs. 260 has embedded design to
  extract (~50 lines). 480 is single-page rewrite (~80 lines). Quality
  concern on 480 already resolved in current spec text.
- **Expected outcome:** Both specs advance from spec approved to design
  draft. STATUS updated. PRs opened. All 4 storyboard specs meet
  "advanced >=1 phase" target.
- **Actual outcome:** _(evaluate after next design run)_
- **Timeline:** Next design run (daily 07:11 UTC).

### Experiment 5 — Documentation review: internals + product-pages

- **Obstacle:** Documentation coverage gap (3/8 to >=5/8)
- **Owner:** technical-writer
- **What:** Two focused review runs. Run 1: internals topic (12 subdirs,
  scan + fix split). Run 2: product-pages topic (6 pages). Prediction:
  internals will yield >=15 findings (specs 360, 390, 420 never swept).
- **Expected outcome:** Coverage advances from 3/8 to 5/8. Findings fixed
  via PRs.
- **Actual outcome:** _(evaluate after W18)_
- **Timeline:** Run 1 ~W17 (internals). Run 2 ~W18 (product-pages).

### Experiment 6 — Cut 3 releases + diagnose macOS sed

- **Obstacle:** Unreleased packages + Basecamp macOS sed (9th mention)
- **Owner:** release-engineer
- **What:** Release libeval (0.1.15 to 0.1.16), map (0.15.23 to 0.15.24),
  libsyntheticrender (0.1.11 to 0.1.12). Separately, document exact failing
  sed -i invocation and propose portable fix.
- **Expected outcome:** 49/49 packages up to date. macOS sed fix path
  documented (10th mention becomes last).
- **Actual outcome:** _(evaluate same day for releases, W17 for sed)_
- **Timeline:** Releases today (April 16). sed diagnosis on W17
  release-readiness run.
