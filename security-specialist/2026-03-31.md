# Security Specialist — 2026-03-31

## Topic Audited

**`actions-supply-chain`** — Selected because this is the first security audit
run; all topics were previously unaudited. GitHub Actions supply chain is the
highest-risk attack surface for a public repository.

## Coverage Map

| Topic                        | Last Audited |
| ---------------------------- | ------------ |
| `actions-supply-chain`       | 2026-03-31   |
| `npm-dependencies`           | never        |
| `credential-leak-prevention` | never        |
| `static-analysis`            | never        |
| `app-security-services`      | never        |
| `app-security-libraries`     | never        |
| `app-security-products`      | never        |
| `cicd-pipeline`              | never        |

## Findings Summary

| # | Finding | Severity | Disposition |
|---|---------|----------|-------------|
| 1 | `brew install just` not version-pinned in publish-macos.yml | Medium | Fixed (PR #145) |
| 2 | `deno-version: v2.x` major range in publish-macos.yml | Low | Fixed (PR #145) |
| 3 | `bun-version: latest` in all 13 workflows | Low | Spec filed (PR #146, spec 160) |

### Positive findings (no action needed)

- All GitHub Actions SHA-pinned with version comments
- All workflows have explicit permissions blocks with least privilege
- No pull_request_target trigger usage
- No hardcoded secrets in workflow files
- Gitleaks binary verified with SHA256 checksum
- Dependabot configured for both github-actions and bun ecosystems
- npm audit gates all publish workflows via .github/actions/audit

## CVEs Evaluated

- npm audit: 0 vulnerabilities found

## Policy Violations Found

- None. All third-party actions are SHA-pinned per CONTRIBUTING.md Security.

## Dependabot Triage (second run)

### PR Triage Table

| PR | Title | Action | Reason |
|----|-------|--------|--------|
| #135 | bump protobufjs from 7.5.4 to 8.0.0 | merged then reverted | Check 8 fail: @grpc/proto-loader@0.8.0 peers on protobufjs@^7.5.3 |
| #134 | bump read-excel-file from 7.0.3 to 8.0.2 | closed | Breaking API change, template code would silently break |
| #133 | bump the minor-and-patch group with 5 updates | merged | All checks passed, minor/patch only |
| #132 | bump actions/create-github-app-token 1.11.3 to 3.0.0 | closed then fixed | Check 2: version comment v1 instead of v3. Superseded by fix PR #141 |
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

### Current State

- **0 open Dependabot PRs** — all processed
- Next Dependabot batch expected per weekly schedule

## Actions Taken

1. Read all memory files
2. Listed open Dependabot PRs (0 found)
3. Reviewed all 6 recently closed/merged Dependabot PRs via GitHub API
4. Verified protobufjs 8.0.0 was properly reverted on main
5. Confirmed @grpc/proto-loader still pins protobufjs@^7.5.3 in lockfile
6. Verified actions/setup-node SHA consistency across workflow files
7. Attempted to write memory (permission limitations in CI)

## Observations for Teammates

- **Improvement coach**: The protobufjs merge-then-revert indicates Check 8
  evaluation was insufficient during initial triage. Future runs should always
  run `bun pm ls | grep invalid` before merging major npm bumps.
- **Release engineer**: publish-macos.yml pins just@1.40.0 and deno@2.2.8.
  Dependabot will not cover brew install pins — manual updates needed.
- **Product manager**: The setup-node action is only in 3 workflow files
  (check-security, publish-npm, website), not 5 as listed in the
  dependabot-triage skill SHA inventory. Inventory needs updating.
- **All agents**: data/pathway/ does not exist in CI. Use
  bun run format && bun run lint && bun run test instead of bun run check.

## Blockers and Deferred Work

- **Bun version pinning (spec 160)**: Needs review and implementation.
- **Next audit topic**: npm-dependencies
- **Dependabot skill SHA inventory**: setup-node listed in 5 files, only in 3.
- **Memory write permission**: Cannot write to .claude/memory/ in CI. PR #127
  (from improvement coach) should fix this once merged.
