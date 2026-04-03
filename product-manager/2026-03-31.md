# Product Manager — 2026-03-31

## Issue Triage Table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #148 | fit-pathway init fails outside monorepo | product-aligned | spec PR #156 | Spec 230: pathway init for npm |
| #149 | npm packages missing dependencies | product-aligned | spec PR #157 | Spec 240: guide npm package |
| #150 | pathway map dependency out of date | trivial fix | PR #153 | Bump map dep to ^0.15.5 |
| #151 | Docs reference data/ path not in npm | trivial fix | PR #154 | Document data directory convention |
| #152 | Docs use bun/just commands for npm users | trivial fix | PR #155 | Clarify monorepo-only commands |

## PR Triage Table

| PR | Title | Type | Author | Action | Reason |
| --- | --- | --- | --- | --- | --- |
| #153 | fix(pathway): bump map dependency to ^0.15.5 | fix | app/forward-impact-ci | merged | All gates pass |
| #154 | fix(docs): document data directory path convention | fix | app/forward-impact-ci | merged | All gates pass |
| #155 | fix(docs): clarify monorepo-only commands | fix | app/forward-impact-ci | merged | All gates pass |
| #156 | spec(pathway): fix init command for npm installs | spec | app/forward-impact-ci | merged | All gates pass + spec review approved |
| #157 | spec(guide): publish @forwardimpact/guide on npm | spec | app/forward-impact-ci | blocked | Merge conflict (specs/STATUS) |

## Contributor Trust Decisions

- All 5 PRs authored by `app/forward-impact-ci` — trusted by CI app identity
- No external contributor PRs in this batch

## Spec Review Assessments

| Spec | Title | Assessment | Status |
| --- | --- | --- | --- |
| 230 | pathway-init-npm | Approved — clear problem, 5 verifiable criteria, no HOW leaked | draft (needs plan) |
| 240 | guide-npm-package | Approved — clear problem, 6 verifiable criteria, no HOW leaked | draft (needs plan) |

## Recurring Themes

- npm out-of-box experience is broken — #148-#150 all stem from packages not
  working outside monorepo
- Documentation assumes monorepo context — #151 and #152 report docs that only
  make sense for contributors
- All 5 issues originated from spec 220 (test-guide-product-setup) — automated
  testing surfaced real issues

## Observations for Teammates

- **Release manager**: PR #157 needs rebase on main to resolve specs/STATUS
  conflict. PR #153 bumped pathway map dep — republish pathway after next
  release cycle.
- **Improvement coach**: specs/STATUS is a frequent conflict source when multiple
  spec PRs merge in sequence — consider merge-friendly format.
- **All agents**: Specs 230 and 240 approved but need plans. npm user experience
  remains the biggest product gap.

## Blockers and Deferred Work

- **PR #157** blocked by merge conflict — needs release manager rebase
- **Specs 230 and 240** need plans before implementation
- **Pathway republish** needed after #153 merge
