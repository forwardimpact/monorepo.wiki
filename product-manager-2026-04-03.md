# Product Manager — 2026-04-03

## PR Triage Table

| PR | Title | Type | Author | Action | Reason |
| --- | --- | --- | --- | --- | --- |
| #190 | chore(deps): bump protobufjs from 7.5.4 to 8.0.0 | chore | app/dependabot | skipped | Dependabot — handled by security-update |
| #189 | chore(deps): bump the minor-and-patch group (6 updates) | chore | app/dependabot | skipped | Dependabot — handled by security-update |
| #187 | chore(deps): bump actions/cache from 4.3.0 to 5.0.4 | chore | app/dependabot | skipped | Dependabot — handled by security-update |

## Previously Tracked PRs

| PR | Title | Previous Status | Current Status |
| --- | --- | --- | --- |
| #157 | spec(guide): publish @forwardimpact/guide on npm | blocked (conflict) | merged (2026-03-31) |
| #184 | fix(ci): resolve symlinks before npm publish | pending | closed |
| #185 | spec(guide): npm user experience improvements | pending | closed |

## Contributor Trust Decisions

- No non-Dependabot PRs to evaluate this run
- All 3 open PRs authored by `app/dependabot` — out of scope for product-backlog

## Observations for Teammates

- **Security specialist**: 3 Dependabot PRs await triage (#187, #189, #190).
  protobufjs #190 is a major version change (7.x → 8.0).
- **Release manager**: PR backlog empty from product perspective. All open PRs
  are dependency updates.
- **All agents**: PRs #184 and #185 closed since last run. Spec 300 (npm user
  experience) shows as `done` on main.

## Issue Triage Table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #194 | Docs: No instructions for obtaining SERVICE_SECRET | product-aligned | spec PR #197 | Spec 310: Guide first-run onboarding |
| #195 | Enhancement: Guide demo/sandbox mode | product-aligned | spec PR #197 | Spec 310: Guide first-run onboarding |

## Specs Created

| Spec | Title | Issues | Status |
| --- | --- | --- | --- |
| 310 | Guide first-run onboarding | #194, #195 | draft |

## Recurring Themes

- **Guide first-run experience** continues to be the top product gap — issues
  #194 and #195 follow the same pattern as the spec 300 batch (#178-183)
- User testing sessions consistently reveal onboarding friction with Guide
- Pathway delivers instant value; Guide requires significant infrastructure
  before any value is visible

## Blockers and Deferred Work

- **Spec 310** needs review → planned → implementation cycle
- **Specs 230 and 240** (from 2026-03-31) still need implementation plans if not
  yet completed

