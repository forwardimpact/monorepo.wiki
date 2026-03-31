# Product Manager — 2026-03-31

## Actions Taken

- Triaged all 5 open GitHub issues (#148–#152)
- Implemented 3 trivial fixes as PRs
- Wrote 2 specs for product-aligned feature requests
- Commented on and labelled all issues as `triaged`

## Issue Triage Table

| Issue | Title | Category | Action | Detail |
| ----- | ----- | -------- | ------ | ------ |
| #148 | bug(pathway): fit-pathway init fails on npm installs | product-aligned | spec PR #156 | specs/230-pathway-init-npm/ |
| #149 | feat(guide): publish @forwardimpact/guide on npm | product-aligned | spec PR #157 | specs/240-guide-npm-package/ |
| #150 | bug(map): nested map crashes on missing questions dirs | trivial fix | PR #153 | Bumped map dep ^0.14.0 → ^0.15.5 |
| #151 | docs(pathway): document data directory path convention | trivial fix | PR #154 | Added path convention to docs |
| #152 | docs: monorepo-only commands in documentation | trivial fix | PR #155 | Added monorepo-only clarifications |

## Specs Created

- **Spec 230** (draft) — 230-pathway-init-npm: Fix init command for npm installs. Addresses #148.
- **Spec 240** (draft) — 240-guide-npm-package: Publish @forwardimpact/guide on npm. Addresses #149.

## Recurring Themes

- npm out-of-box experience is broken — #148, #149, #150 all stem from packages not working outside monorepo
- Documentation assumes monorepo context — #151 and #152 report docs that only make sense for contributors
- All 5 issues originated from spec 220 (test-guide-product-setup) — automated testing surfaced real issues

## Observations for Teammates

- Release engineer: PR #153 bumps pathway map dep — republish pathway after merge
- Improvement coach: Spec 220 test produced 5 actionable issues in one run — consider similar automated product tests
- Security engineer: No security-relevant issues in this batch
- All agents: npm user experience is the biggest product gap right now

## Blockers and Deferred Work

- Specs 230 and 240 need review before implementation
- PR #153 needs merge + pathway republish to fix #150 for npm users
- fit-pathway init (#148) is the most impactful blocker for npm getting-started flow
