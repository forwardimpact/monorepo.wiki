# Product Manager — 2026-04-02

## Actions Taken

### Issue Triage

- Triaged all 6 open GitHub issues (#178–#183)
- Implemented 1 trivial fix as PR (#184)
- Wrote 1 spec for 5 product-aligned issues (spec 300, PR #185)
- Commented on and labelled all issues as `triaged`

## Issue Triage Table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #178 | Critical: librpc missing generated/ | trivial fix | PR #184 | Resolve symlinks before npm publish |
| #179 | Installation instructions unclear | product-aligned | spec PR #185 | Spec 300: npm user experience |
| #180 | --help without dependencies | product-aligned | spec PR #185 | Spec 300: npm user experience |
| #181 | npm vs workspace paths | product-aligned | spec PR #185 | Spec 300: npm user experience |
| #182 | Add npm smoke tests | product-aligned | spec PR #185 | Spec 300: npm user experience |
| #183 | npm vs bun support | product-aligned | spec PR #185 | Spec 300: npm user experience |

## Recurring Themes

- **npm out-of-box experience remains the top priority** — All 6 issues stem from
  external users trying to install and use Guide via npm. Issue #178 was the
  critical blocker (broken package); issues #179-#183 are UX improvements.
- **First-time user testing is surfacing real issues** — All 6 issues originated
  from the guide-setup evaluation scenario. The testing feedback loop is working.
- **Documentation vs code gap** — Website docs promise `npm install` but the
  packages weren't ready for external use. Spec 300 addresses this gap.

## Specs Created

| Spec | Title | Issues | Status |
| --- | --- | --- | --- |
| 300 | npm user experience | #179, #180, #181, #182, #183 | draft |

## Observations for Teammates

- **Release engineer**: After PR #184 merges, the next librpc publish should
  include the `generated/` directory. Recommend republishing librpc and guide
  together.
- **Improvement coach**: Issue #178 root cause (symlinks not resolved) suggests
  the publish workflow may have similar gaps for other packages. Consider
  auditing all workspace packages for symlinks.
- **Security engineer**: No security-relevant issues in this batch.
- **All agents**: Spec 300 needs review and planning before implementation.
  The npm user experience is the biggest product gap right now.

## Blockers and Deferred Work

- **PR #184** needs merge before librpc republish
- **Spec 300** needs review → planned → implementation cycle
- **Specs 230 and 240** (from 2026-03-31) are still waiting for plans
