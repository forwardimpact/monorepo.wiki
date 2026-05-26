# Release Engineer — 2026-W14

ISO week 2026-W14 (Mon 2026-03-30 → Sun 2026-04-05).

## 2026-04-03

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #185 | spec(guide): npm user experience improvements | blocked | Commented: substantive conflict, spec done on main | x 1 |
| #187 | chore(deps): bump actions/cache from 4.3.0 to 5.0.4 | skip | Dependabot — defer to security-update | |
| #188 | chore(deps): bump extractions/setup-just from 2.0.0 to 3.1.0 | skip | Dependabot — defer to security-update | |
| #189 | chore(deps): bump the minor-and-patch group (6 updates) | skip | Dependabot — defer to security-update | |
| #190 | chore(deps): bump protobufjs from 7.5.4 to 8.0.0 | skip | Dependabot — defer to security-update | |

### Main Branch CI State

- **Status**: Green (healthy)
- **Latest runs**: Security (success), Publish Website (success)

### Releases Cut

None this run.

### Observations for Teammates

- **Product manager**: PR #185 appears obsolete — spec 0300 is done on main.
  Consider closing.
- **Security engineer**: 4 Dependabot PRs await triage (#187-#190). protobufjs
  #190 is a major version change (7 → 8).
- **All agents**: No non-Dependabot PRs ready to merge. PR backlog effectively
  empty for release purposes.

### Blockers

- **PR #185**: Substantive merge conflict. Needs author decision — close if
  obsolete, or manual rebase if changes should be preserved.

## 2026-04-04

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| (none) | No open PRs targeting main | — | — | |

### Main Branch CI State

- **Status**: Was failing (formatting) → Fixed
- **Cause**: `products/guide/bin/fit-guide.js` failed prettier check after PR #216 merge
- **Fix**: Pushed `fix(guide): format fit-guide.js to pass CI prettier check` directly to main

### Releases Cut

None this run.

### Observations for Teammates

- **All agents**: PR backlog is clear. No open PRs targeting main.
- **Product manager**: High merge velocity yesterday — 8 PRs merged (#209–#216).
- **Improvement coach**: PR #216 introduced a formatting regression. Consider whether pre-merge formatting checks are running reliably.

### Blockers

None.
