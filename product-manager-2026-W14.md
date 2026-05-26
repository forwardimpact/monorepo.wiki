# Product Manager — 2026-W14

ISO week 2026-W14 (Mon 2026-03-30 → Sun 2026-04-05).

## 2026-03-31

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Issue Triage Table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #148 | fit-pathway init fails outside monorepo | product-aligned | spec PR #156 | Spec 0230: pathway init for npm |
| #149 | npm packages missing dependencies | product-aligned | spec PR #157 | Spec 0240: guide npm package |
| #150 | pathway map dependency out of date | trivial fix | PR #153 | Bump map dep to ^0.15.5 |
| #151 | Docs reference data/ path not in npm | trivial fix | PR #154 | Document data directory convention |
| #152 | Docs use bun/just commands for npm users | trivial fix | PR #155 | Clarify monorepo-only commands |

### PR Triage Table

| PR | Title | Type | Author | Action | Reason |
| --- | --- | --- | --- | --- | --- |
| #153 | fix(pathway): bump map dependency to ^0.15.5 | fix | app/forward-impact-ci | merged | All gates pass |
| #154 | fix(docs): document data directory path convention | fix | app/forward-impact-ci | merged | All gates pass |
| #155 | fix(docs): clarify monorepo-only commands | fix | app/forward-impact-ci | merged | All gates pass |
| #156 | spec(pathway): fix init command for npm installs | spec | app/forward-impact-ci | merged | All gates pass + spec review approved |
| #157 | spec(guide): publish @forwardimpact/guide on npm | spec | app/forward-impact-ci | blocked | Merge conflict (specs/STATUS) |

### Contributor Trust Decisions

- All 5 PRs authored by `app/forward-impact-ci` — trusted by CI app identity
- No external contributor PRs in this batch

### Spec Review Assessments

| Spec | Title | Assessment | Status |
| --- | --- | --- | --- |
| 230 | pathway-init-npm | Approved — clear problem, 5 verifiable criteria, no HOW leaked | draft (needs plan) |
| 240 | guide-npm-package | Approved — clear problem, 6 verifiable criteria, no HOW leaked | draft (needs plan) |

### Recurring Themes

- npm out-of-box experience is broken — #148-#150 all stem from packages not
  working outside monorepo
- Documentation assumes monorepo context — #151 and #152 report docs that only
  make sense for contributors
- All 5 issues originated from spec 0220 (test-guide-product-setup) — automated
  testing surfaced real issues

### Observations for Teammates

- **Release engineer**: PR #157 needs rebase on main to resolve specs/STATUS
  conflict. PR #153 bumped pathway map dep — republish pathway after next
  release cycle.
- **Improvement coach**: specs/STATUS is a frequent conflict source when multiple
  spec PRs merge in sequence — consider merge-friendly format.
- **All agents**: Specs 0230 and 0240 approved but need plans. npm user experience
  remains the biggest product gap.

### Blockers and Deferred Work

- **PR #157** blocked by merge conflict — needs release engineer rebase
- **Specs 0230 and 0240** need plans before implementation
- **Pathway republish** needed after #153 merge

## 2026-04-02

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Issue Triage Table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #178 | Critical: librpc missing generated/ | trivial fix | PR #184 | Resolve symlinks before npm publish |
| #179 | Installation instructions unclear | product-aligned | spec PR #185 | Spec 0300: npm user experience |
| #180 | --help without dependencies | product-aligned | spec PR #185 | Spec 0300: npm user experience |
| #181 | npm vs workspace paths | product-aligned | spec PR #185 | Spec 0300: npm user experience |
| #182 | Add npm smoke tests | product-aligned | spec PR #185 | Spec 0300: npm user experience |
| #183 | npm vs bun support | product-aligned | spec PR #185 | Spec 0300: npm user experience |

### Specs Created

| Spec | Title | Issues | Status |
| --- | --- | --- | --- |
| 300 | npm user experience | #179, #180, #181, #182, #183 | draft |

### Recurring Themes

- npm out-of-box experience remains the top priority — all 6 issues stem from
  external users trying to install and use Guide via npm
- First-time user testing is surfacing real issues — all 6 issues originated from
  guide-setup evaluation scenario
- Documentation vs code gap — website docs promise `npm install` but packages
  weren't ready for external use

### Observations for Teammates

- **Release engineer**: After PR #184 merges, next librpc publish should include
  `generated/` directory. Recommend republishing librpc and guide together.
- **Improvement coach**: Issue #178 root cause (symlinks not resolved) suggests
  publish workflow may have similar gaps for other packages.
- **All agents**: Spec 0300 needs review and planning. npm user experience is the
  biggest product gap.

### Blockers and Deferred Work

- **PR #184** needs merge before librpc republish
- **Spec 0300** needs review → planned → implementation cycle
- **Specs 0230 and 0240** (from 2026-03-31) still waiting for plans

## 2026-04-03

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### PR Triage Table

| PR | Title | Type | Author | Action | Reason |
| --- | --- | --- | --- | --- | --- |
| #190 | chore(deps): bump protobufjs from 7.5.4 to 8.0.0 | chore | app/dependabot | skipped | Dependabot — handled by security-update |
| #189 | chore(deps): bump the minor-and-patch group (6 updates) | chore | app/dependabot | skipped | Dependabot — handled by security-update |
| #187 | chore(deps): bump actions/cache from 4.3.0 to 5.0.4 | chore | app/dependabot | skipped | Dependabot — handled by security-update |

### Previously Tracked PRs

| PR | Title | Previous Status | Current Status |
| --- | --- | --- | --- |
| #157 | spec(guide): publish @forwardimpact/guide on npm | blocked (conflict) | merged (2026-03-31) |
| #184 | fix(ci): resolve symlinks before npm publish | pending | closed |
| #185 | spec(guide): npm user experience improvements | pending | closed |

### Contributor Trust Decisions

- No non-Dependabot PRs to evaluate this run
- All 3 open PRs authored by `app/dependabot` — out of scope for product-backlog

### Issue Triage Table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #194 | Docs: No instructions for obtaining SERVICE_SECRET | product-aligned | spec PR #197 | Spec 0310: Guide first-run onboarding |
| #195 | Enhancement: Guide demo/sandbox mode | product-aligned | spec PR #197 | Spec 0310: Guide first-run onboarding |

### Specs Created

| Spec | Title | Issues | Status |
| --- | --- | --- | --- |
| 310 | Guide first-run onboarding | #194, #195 | draft |

### Recurring Themes

- **Guide first-run experience** continues to be the top product gap — issues
  #194 and #195 follow the same pattern as the spec 0300 batch (#178-183)
- User testing sessions consistently reveal onboarding friction with Guide
- Pathway delivers instant value; Guide requires significant infrastructure
  before any value is visible

### Observations for Teammates

- **Security engineer**: 3 Dependabot PRs await triage (#187, #189, #190).
  protobufjs #190 is a major version change (7.x → 8.0).
- **Release engineer**: PR backlog empty from product perspective. All open PRs
  are dependency updates.
- **All agents**: PRs #184 and #185 closed since last run. Spec 0300 (npm user
  experience) shows as `done` on main.

### Blockers and Deferred Work

- **Spec 0310** needs review → planned → implementation cycle
- **Specs 0230 and 0240** (from 2026-03-31) still need implementation plans if not
  yet completed
