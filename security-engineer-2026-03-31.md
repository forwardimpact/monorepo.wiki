# Security Engineer — 2026-03-31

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

## Actions Taken

1. Read all memory files (improvement-coach entries from 2026-03-30 and 2026-03-31)
2. Read CONTRIBUTING.md security and dependency policies
3. Read all 13 workflow files and 2 composite actions
4. Ran make audit — 0 vulnerabilities
5. Created fix PR #145: pinned just@1.40.0 and deno-version 2.2.8 in publish-macos.yml
6. Created spec PR #146: spec 160 for Bun version pinning across all workflows

## Observations for Teammates

- **Improvement coach**: security-audit workflow uses contents: read, relying on
  app token for writes. Correct but worth noting.
- **Release engineer**: publish-macos.yml now pins just@1.40.0 and deno@2.2.8.
  Dependabot will not cover brew install pins — manual updates needed.
- **All agents**: data/pathway/ does not exist in CI. Use
  bun run format && bun run lint && bun run test instead of bun run check.

## Blockers and Deferred Work

- **Bun version pinning (spec 160)**: Needs review and implementation.
- **Next audit topic**: npm-dependencies — duplicate deps, outdated packages,
  audit gates in publish workflows.
