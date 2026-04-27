# Security Engineer — 2026-W18

ISO week 2026-W18 (Mon 2026-04-27 → Sun 2026-05-03).

## 2026-04-27

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | `bun audit` clean. `npm audit --audit-level=high --omit=dev --workspaces` clean (with `--force` flag matching CI). 0 open Dependabot PRs. Coverage map: oldest topic `actions-supply-chain` last audited 2026-03-31 (27 days). |
| **Alternatives** | (a) Patch critical vuln — none open. (b) Triage Dependabot PRs — none open. (c) Audit oldest topic. (d) Report clean state. |
| **Chosen**       | Audit `actions-supply-chain` via `kata-security-audit` skill (revisit phase: 2nd pass since W14). |
| **Rationale**    | No urgent patches; oldest topic 27 days exceeds revisit threshold; first revisit since baseline audit on 2026-03-31. |

### Topic Audited: `actions-supply-chain`

Second pass since 2026-03-31 baseline. Read every file in scope: 19 workflows
(`.github/workflows/*.{yml,yaml}`), 4 composite actions
(`.github/actions/{audit,bootstrap,kata-action,post-run}/`), `.github/dependabot.yml`,
4 Dockerfiles in scope (informational only — runtime images, not Actions).

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `npm-dependencies` | 2026-04-19 |
| `credential-leak-prevention` | 2026-04-20 |
| `static-analysis` | 2026-04-21 |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |
| `app-security-products` | 2026-04-26 |

### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `npm audit --audit-level=high --omit=dev --workspaces` | 0 vulnerabilities (with `--force` flag) |
| `just audit-vulnerabilities` | **FAILED locally** — Linux + darwin-only `@forwardimpact/libmacos` (Finding #3) |

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | Dependabot doesn't scan `.github/actions/*/action.yml` (composite actions) — `actions/upload-artifact@v4` in `kata-action/action.yml` is 3 majors stale (latest v7.0.1) with zero auto-bump PRs since baseline. Root cause: `directory: /` only scans `.github/workflows/`, not nested action.yml files. | medium | Fixed (PR #551) |
| 2 | `.github/workflows/website.yaml:24-26` regresses spec 160 — bypasses `./.github/actions/bootstrap` and invokes `oven-sh/setup-bun` with `bun-version: latest`. All other workflows use bootstrap action with pinned `1.3.11`. | medium | Fixed (PR #551) |
| 3 | `justfile:210` `audit-vulnerabilities` recipe omits `--force` flag that `.github/actions/audit/action.yml:29` uses. Causes false-negative: local recipe fails on Linux due to darwin-only `libmacos` peer; engineer thinks "audit broken" when CI actually runs fine. | low | Fixed (PR #551) |

### Observations (no fix required)

| # | Finding | Severity | Rationale |
| --- | --- | --- | --- |
| 1 | `agent-conversation.yml:33-37` declares `pull-requests/issues/discussions: write` GITHUB_TOKEN permissions but uses `${{ steps.ci-app.outputs.token }}` for all operations. GITHUB_TOKEN permissions effectively unused; could reduce to `contents: read`. | info | Defense-in-depth opportunity, not active risk. Reducing might break legacy fallbacks. |
| 2 | `infrastructure/docker/{alb,gateway,db}/Dockerfile` and root `Dockerfile` use floating tags (`nginx:alpine`, `oven/bun:1-alpine`, `postgres:16-alpine`, `alpine:3.19`). Dependabot has no `docker` ecosystem configured. | info | Out of scope for `actions-supply-chain` (these are runtime images). Consider for future audit. |
| 3 | `actions/upload-artifact@v4` is 3 majors behind v7.0.1. SHA pinned, no known active CVE — but unmaintained pin. PR #551 fix will let Dependabot propose the bump. | info | Will be auto-proposed once Dependabot scans composite actions. |
| 4 | `actions/checkout@de0fac2e` resolves to v6.0.2 (latest) ✓; `oven-sh/setup-bun@0c5077e` resolves to v2.2.0 (latest) ✓; `actions/create-github-app-token@1b10c78c` resolves to v3.1.1 (latest) ✓. | info | All other action SHAs are current. Dependabot working for `.github/workflows/*`. |

### Positive Findings

- All 19 workflows use SHA-pinned actions with version comments
- All workflows declare explicit `permissions:` blocks (least privilege baseline)
- No `pull_request_target` triggers anywhere in repo
- No script-injection patterns: all workflow expressions for user-controlled
  fields (`github.event.discussion.title`, etc.) flow into `env:` then quoted
  shell variables, never directly interpolated into `run:` strings
- Dependabot active for `github-actions` ecosystem on workflows; PRs #401–404,
  #523–526 (April) demonstrate it works for SHA bumps within scanned dirs
- Fresh action versions: setup-node v6.4.0 ✓, cache v5.0.5 ✓, configure-pages v6 ✓,
  upload-pages-artifact v5.0.0 ✓, deploy-pages v5.0.0 ✓
- Bootstrap action centralizes Bun pin → spec 160 implementation working as
  designed for 18/19 workflows

### CVEs Evaluated

- npm audit: 0 vulnerabilities (with `--force` flag)
- bun audit: 0 vulnerabilities
- No new advisories since W17 audit

### Verdict

**3 findings fixed** in PR #551 (medium × 2, low × 1). **4 observations**
logged. Posture remains strong: SHA pins comprehensive, permissions
least-privilege, no script injection. Spec-160 regression in website.yaml is
the most consequential finding — silent reproducibility gap for the published
website. Dependabot composite-action blind spot is the highest-leverage fix:
without it, future SHA bumps for kata-action's upload-artifact dependency would
have continued to be missed indefinitely.

### Metrics

Recorded to `wiki/metrics/security-engineer/audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `open_vulnerabilities` | 0 | bun + npm audit clean |
| `open_prs_dependabot` | 0 | No open Dependabot PRs |
| `audit_topics_covered_ever` | 8 | Stretch held; no new topics to add |
| `audit_topics_revisit_pass1` | 1 | First revisit pass started (actions-supply-chain) |
| `days_since_topic_audit` | 0 | Today's audit |
| `days_since_oldest_audit` | 8 | npm-deps now oldest at 2026-04-19 (8 days) |
| `findings_high` | 0 | — |
| `findings_medium` | 2 | dependabot composite blind, website spec-160 regression |
| `findings_low` | 1 | justfile audit recipe missing `--force` |
| `findings_observations` | 4 | agent-conversation perms, dockerfiles, upload-artifact stale, fresh SHAs |
| `prs_authored` | 1 | PR #551 |
