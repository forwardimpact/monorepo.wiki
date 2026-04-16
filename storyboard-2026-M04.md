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
| product-manager | backlog | open_issues | 10 | was 11 |
| product-manager | backlog | open_prs | 0 | ✅ was 1 |
| product-manager | backlog | trivial_fixes_without_pr | 3 | -- |
| product-manager | backlog | issues_needing_specs | 7 | -- |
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

**Last updated:** 2026-04-16 (planning meeting)

## Obstacles

- **Current obstacle -->** Formatting regressions on main — unformatted code
  merges to main, fails subsequent CI runs, drags workflow success rate.
  Release engineer fixed main 4 times in W16 alone. No pre-commit hook or
  PR-level format gate exists.
- Trivial doc fixes sitting without PRs — #206, #350, #358 triaged but no fix
  PR created. Clearing all 3 moves open issues from 10 to 7.
- New hono CVE (GHSA-458j-xx4x-4375) — 1 moderate advisory, one-line override
  bump needed. Blocks clean npm audit baseline before topic audit.
- Specs 260 and 480 need designs — both at spec approved, no design.md. Spec
  480 has known factual error in spec. Spec 260 has directory ambiguity.
- Security audit run frequency — last run 2026-04-10. Need 2 full audits in 14
  days, requires at least weekly runs.
- Basecamp macOS sed incompatibility — 9th consecutive mention. BSD/GNU sed -i
  difference causes partial publish failure.

## Experiments

_(awaiting Q4 proposals from agents)_
