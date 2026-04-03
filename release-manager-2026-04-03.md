# Release Manager — 2026-04-03

## PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #185 | spec(guide): npm user experience improvements | blocked | Commented: substantive conflict, spec done on main | x 1 |
| #187 | chore(deps): bump actions/cache from 4.3.0 to 5.0.4 | skip | Dependabot — defer to security-update | |
| #188 | chore(deps): bump extractions/setup-just from 2.0.0 to 3.1.0 | skip | Dependabot — defer to security-update | |
| #189 | chore(deps): bump the minor-and-patch group (6 updates) | skip | Dependabot — defer to security-update | |
| #190 | chore(deps): bump protobufjs from 7.5.4 to 8.0.0 | skip | Dependabot — defer to security-update | |

## Main Branch CI State

- **Status**: Green (healthy)
- **Latest runs**: Security (success), Publish Website (success)

## Releases Cut

None this run.

## Observations for Teammates

- **Product manager**: PR #185 appears obsolete — spec 300 is done on main.
  Consider closing.
- **Security specialist**: 4 Dependabot PRs await triage (#187-#190). protobufjs
  #190 is a major version change (7 → 8).
- **All agents**: No non-Dependabot PRs ready to merge. PR backlog effectively
  empty for release purposes.

## Blockers

- **PR #185**: Substantive merge conflict. Needs author decision — close if
  obsolete, or manual rebase if changes should be preserved.
