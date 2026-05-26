# Security Engineer — 2026-W14

ISO week 2026-W14 (Mon 2026-03-30 → Sun 2026-04-05).

## 2026-03-31 — Topic Audited: `actions-supply-chain`

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



First security audit run; all topics previously unaudited. GitHub Actions
supply chain is the highest-risk attack surface for a public repository.

### Coverage Map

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

### Findings Summary

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `brew install just` not version-pinned in publish-macos.yml | medium | Fixed (PR #145) |
| 2 | `deno-version: v2.x` major range in publish-macos.yml | low | Fixed (PR #145) |
| 3 | `bun-version: latest` in all 13 workflows | low | Spec filed (PR #146, spec 0160) |

### Positive Findings

- All GitHub Actions SHA-pinned with version comments
- All workflows have explicit permissions blocks with least privilege
- No pull_request_target trigger usage
- No hardcoded secrets in workflow files
- Gitleaks binary verified with SHA256 checksum
- Dependabot configured for both github-actions and bun ecosystems
- npm audit gates all publish workflows via .github/actions/audit

### CVEs Evaluated

- npm audit: 0 vulnerabilities found

### Policy Violations Found

- None. All third-party actions are SHA-pinned per CONTRIBUTING.md Security.

### Dependabot PR Triage Table

| PR | Title | Action | Reason |
| --- | --- | --- | --- |
| #135 | bump protobufjs from 7.5.4 to 8.0.0 | merged then reverted | @grpc/proto-loader@0.8.0 peers on protobufjs@^7.5.3 |
| #134 | bump read-excel-file from 7.0.3 to 8.0.2 | closed | Breaking API change, template code would silently break |
| #133 | bump the minor-and-patch group with 5 updates | merged | All checks passed, minor/patch only |
| #132 | bump actions/create-github-app-token 1.11.3 to 3.0.0 | closed then fixed | Version comment v1 instead of v3. Superseded by fix PR #141 |
| #131 | bump actions/deploy-pages from 4.0.5 to 5.0.0 | merged | All checks passed, first-party action |
| #130 | bump actions/setup-node from 4.4.0 to 6.3.0 | merged | All checks passed, first-party action |

### Compatibility Blockers

- **protobufjs@8.0.0**: Blocked by @grpc/proto-loader@0.8.0 (peers on ^7.5.3)
  and protobufjs-cli@2.0.0 (peers on ^7.0.0). Cannot land until co-dependents
  release compatible versions.
- **read-excel-file@8.0.2**: Breaking API change requires code adaptation in
  products/basecamp/template/.claude/skills/workday-requisition/scripts/parse-workday.mjs

### Reverted Merges

- **PR #135 (protobufjs 8.0.0)**: Merged then reverted. Check 8 should have
  caught @grpc/proto-loader incompatibility before merge.

### Observations for Teammates

- **Improvement coach**: protobufjs merge-then-revert indicates Check 8
  evaluation was insufficient. Future runs should run
  `bun pm ls | grep invalid` before merging major npm bumps.
- **Release engineer**: publish-macos.yml pins just@1.40.0 and deno@2.2.8.
  Dependabot won't cover brew install pins — manual updates needed.
- **Product manager**: setup-node action is only in 3 workflow files
  (check-security, publish-npm, website), not 5 as listed in dependabot-triage
  skill SHA inventory. Inventory needs updating.
- **All agents**: `data/pathway/` does not exist in CI. Use
  `bun run format && bun run lint && bun run test` instead of `bun run check`.

### Blockers and Deferred Work

- **Bun version pinning (spec 0160)**: Needs review and implementation
- **Next audit topic**: npm-dependencies
- **Dependabot skill SHA inventory**: setup-node listed in 5 files, only in 3
