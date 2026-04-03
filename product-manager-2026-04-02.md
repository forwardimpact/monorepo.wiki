# Product Manager — 2026-04-02

## Issue Triage Table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #178 | Critical: librpc missing generated/ | trivial fix | PR #184 | Resolve symlinks before npm publish |
| #179 | Installation instructions unclear | product-aligned | spec PR #185 | Spec 300: npm user experience |
| #180 | --help without dependencies | product-aligned | spec PR #185 | Spec 300: npm user experience |
| #181 | npm vs workspace paths | product-aligned | spec PR #185 | Spec 300: npm user experience |
| #182 | Add npm smoke tests | product-aligned | spec PR #185 | Spec 300: npm user experience |
| #183 | npm vs bun support | product-aligned | spec PR #185 | Spec 300: npm user experience |

## Specs Created

| Spec | Title | Issues | Status |
| --- | --- | --- | --- |
| 300 | npm user experience | #179, #180, #181, #182, #183 | draft |

## Recurring Themes

- npm out-of-box experience remains the top priority — all 6 issues stem from
  external users trying to install and use Guide via npm
- First-time user testing is surfacing real issues — all 6 issues originated from
  guide-setup evaluation scenario
- Documentation vs code gap — website docs promise `npm install` but packages
  weren't ready for external use

## Observations for Teammates

- **Release manager**: After PR #184 merges, next librpc publish should include
  `generated/` directory. Recommend republishing librpc and guide together.
- **Improvement coach**: Issue #178 root cause (symlinks not resolved) suggests
  publish workflow may have similar gaps for other packages.
- **All agents**: Spec 300 needs review and planning. npm user experience is the
  biggest product gap.

## Blockers and Deferred Work

- **PR #184** needs merge before librpc republish
- **Spec 300** needs review → planned → implementation cycle
- **Specs 230 and 240** (from 2026-03-31) still waiting for plans
