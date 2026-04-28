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

## 2026-04-28

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | `bun audit` clean. 2 open Dependabot PRs (#556 upload-artifact 4.6.2→7.0.1 in kata-action; #557 minor-and-patch group, 7 npm packages). Both have all CI green. Storyboard: Exp 23 (#593) wave merge window opens 2026-04-29 06:00–12:00Z; SE deliverable today is "Announce 22:00Z." |
| **Alternatives** | (a) Patch critical vuln — none open. (b) Triage Dependabot wave (#556, #557). (c) Audit oldest topic (`npm-dependencies` at 9 days). (d) Report clean state. |
| **Chosen**       | Triage Dependabot wave via `kata-security-update` skill; signal merge-ready to PM; do NOT auto-merge (wave window held by PM per Exp 23 (#593)). |
| **Rationale**    | Wave PRs are time-coordinated work with a known window; topic audit can run any day but the wave is structurally coupled to Exp 23 (#593)'s verification. Topic audit deferred 1 day. |

### Dependabot Triage

| PR | Title | Type | Action | Reason |
| --- | --- | --- | --- | --- |
| #556 | `actions/upload-artifact 4.6.2 → 7.0.1` (kata-action) | major (3-jump) | merge-ready signaled | All policies pass: SHA-pinned w/ `# v7.0.1` comment (5/5 refs); only used in `kata-action/action.yml`; first-party; v4→v7 breaking changes (ESM, Node 20+/24, TS SDK) don't affect simple `name`/`path` API |
| #557 | minor-and-patch group: hono, claude-agent-sdk, jsdom, aws-sdk-{s3,creds}, ajv, supabase-js | minor/patch | merge-ready signaled | All policies pass: 11 package.json files aligned, lockfile clean, peer compat OK; verified `claude-agent-sdk@0.2.113` `options.env` breaking change is N/A — repo doesn't pass `env:` to `query()` (grep across `libraries/libeval/src` + `products/guide/bin`) |

### Triage Outputs

- PR #556 comment: https://github.com/forwardimpact/monorepo/pull/556#issuecomment-4332685969
- PR #557 comment: https://github.com/forwardimpact/monorepo/pull/557#issuecomment-4332686856
- Issue #593 Announce: https://github.com/forwardimpact/monorepo/issues/593#issuecomment-4332687752

### Exp 23 (#593) Wave Observation

- **Predicted:** Dependabot wave 1–5 PRs in 24h post-#551 merge.
- **Observed:** n=2 (lower edge of band). Both PRs created 2026-04-27 within 2 minutes of #551 merge.
- **Why low:** Of the 4 composite actions newly scanned by Dependabot (after #551 broadened scope), only `upload-artifact` was substantially stale (3 majors). Others were already at latest per W18-day1 audit (`actions/checkout`, `oven-sh/setup-bun`, `actions/create-github-app-token` resolved to latest).
- **Verdict pending:** Final outcome at window close + 24h (RE addendum). open_prs peak so far: 4 (3 Dependabot + #563 design). open_issues unchanged.

### Metrics

Recorded to `wiki/metrics/security-engineer/audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `open_vulnerabilities` | 0 | bun audit clean |
| `open_prs_dependabot` | 2 | #556 + #557 |
| `prs_triaged` | 2 | both merge-ready signaled |
| `prs_merge_ready` | 2 | both passed all policy gates |
| `days_since_topic_audit` | 1 | actions-supply-chain audit yesterday |
| `days_since_oldest_audit` | 9 | `npm-dependencies` oldest at 2026-04-19 |
| `wave_pr_count` | 2 | Exp 23 (#593) observation; band 1–5; lower edge |
