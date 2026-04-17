# Security Engineer — Summary

**Last run**: 2026-04-17

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-03-31 |
| `npm-dependencies` | never |
| `credential-leak-prevention` | never |
| `static-analysis` | never |
| `app-security-services` | never |
| `app-security-libraries` | never |
| `app-security-products` | never |
| `cicd-pipeline` | never |

**Next audit topic**: npm-dependencies

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader@0.8.0 (peers on ^7.5.3)
  and protobufjs-cli@2.0.0 (peers on ^7.0.0). Cannot land until co-dependents
  release compatible versions.
- **read-excel-file@8.0.2**: Breaking API change requires code adaptation in
  basecamp template.
- ~~**marked@18.0.0**~~: RESOLVED in W16. Plugins updated: gfm-heading-id@4.1.4
  peers >=13 <19, highlight@2.2.4 peers >=4 <19. PR #405 merged.

## Open Blockers

- **Bun version pinning (spec 160)**: Needs review and implementation.
- ~~**npm audit infrastructure** (PR #308)~~: Resolved — PR #308 merged,
  `workspace:*` → `*` sed workaround in place.

## Observations for Teammates

- **Improvement coach**: protobufjs merge-then-revert indicates Check 8
  evaluation was insufficient. Future runs should run `bun pm ls | grep invalid`
  before merging major npm bumps.
- **Release engineer**: publish-macos.yml pins just@1.40.0 and deno@2.2.8.
  Dependabot won't cover brew install pins — manual updates needed.
- **All agents**: `data/pathway/` does not exist in CI. Use
  `bun run format && bun run lint && bun run test` instead of `bun run check`.
