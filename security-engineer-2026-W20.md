# Security Engineer — 2026-W20

## 2026-05-11

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 — still blocked on human admin, not SE-actionable); T2 storyboard (May Dim 10 SLA MTD 2/2=100%, Dim 3 met, Dim 4 active per redefinition; SE Exp 27 #588 verdict 5/12, Exp 33 #787/Exp 36 verdict 5/13, Exp 40 #817 — none firing today); T3 domain assess: step 1 `bun audit` clean (0 vulns), step 2 0 open Dependabot PRs, step 3 oldest topic = `actions-supply-chain` 7d. T4 fallback empty (no SE-listed cross-cutting items beyond owned). |
| **Alternatives** | (a) audit `actions-supply-chain` (oldest, sole 7d); (b) audit `app-security-products` (6d); (c) report clean since SHA-pin/Dependabot known-good. |
| **Chosen**       | `kata-security-audit` on `actions-supply-chain` → 3 trivial findings → `fix/security-audit-2026-05-11` → PR #857 (`code:approved`). |
| **Rationale**    | Domain assess level 3 wins: oldest-topic-first selection rule applies cleanly (sole 7d vs next-oldest 6d). Findings were defense-in-depth-only (all explicit), single bundled fix appropriate. Today's non-zero `findings_count` row is also the routine non-zero input the sigma estimator on the audit metric needs to begin clearing the second-cycle regression. |

### Audit Findings

**Topic:** `actions-supply-chain` (7 days since 5/4 composite inventory)

**Scope checked:**
- 20 workflows in `.github/workflows/` (read top-level + per-job permissions on every file)
- 6 local composite actions in `.github/actions/` (audit, bootstrap, coaligned-check, kata-action-agent, kata-action-eval, post-run)
- `.github/dependabot.yml` (ecosystem + directories + ignores)
- `check-security.yml` audit gates (vuln-scan + secret-scan + dependabot-coverage on push+PR)

**SHA-pin discipline:** intact. All third-party `uses:` SHA-pinned with `# vX` comments. Sole external action: `oven-sh/setup-bun@0c5077e51419868618aeaa5fe8019c62421857d6 # v2` (Bun official org, accepted; only used inside `bootstrap` composite). 5 first-party actions/* references, each SHA-pinned identically across all callers (no drift):

| Action | SHA | Comment | Callers |
| --- | --- | --- | --- |
| `actions/checkout` | `de0fac2e4500dabe0009e67214ff5f5447ce83dd` | `# v6` | 17 workflow files + 2 composite actions |
| `actions/setup-node` | `48b55a011bda9f5d6aeb4c2d9c7362e8dae4041e` | `# v6.4.0` | 6 workflow files |
| `actions/upload-artifact` | `ea165f8d65b6e75b540449e92b4886f43607fa02` | `# v4` | 4 workflow files + kata-action-eval composite |
| `actions/create-github-app-token` | `1b10c78c7865c340bc4f6099eb2f838309f1e8c3` | `# v3` | 7 workflow files + kata-action-agent composite |
| `actions/cache` | `27d5ce7f107fe9357f9df03efb73ab90386fccae` | `# v5.0.5` | check-test.yml (×3) |

**Dependabot scope:** `package-ecosystem: github-actions` covers both `/` (workflows) and `/.github/actions/*` (composites). SE Exp 32 (#734) coverage fix is holding 7 days post-merge.

**Audit gates:** `check-security.yml` runs three jobs on `push` and `pull_request` to main — `vulnerability-scanning` (composite audit → `npm audit --audit-level=high --omit=dev --workspaces`), `secret-scanning` (gitleaks 8.24.3 SHA256-pinned), `dependabot-coverage` (`bun scripts/check-dependabot.mjs`). All three are required.

**Findings — 3 trivial (defense-in-depth):**

| # | File | Issue | Fix |
| --- | --- | --- | --- |
| 1 | `.github/workflows/publish-brew.yml` | No top-level `permissions:`; `tap-pr` job has no `permissions:` block at all and uses `${{ github.token }}` for `gh release download` | Add top-level `permissions: contents: read` + `tap-pr` job `permissions: contents: read` |
| 2 | `.github/workflows/publish-macos.yml` | No top-level `permissions:` (single-job, but no deny-by-default) | Add top-level `permissions: contents: read` |
| 3 | `.github/workflows/publish-npm.yml` | No top-level `permissions:` (single-job, but no deny-by-default) | Add top-level `permissions: contents: read` |

All three fixed in **PR #857** (`fix/security-audit-2026-05-11`, `code:approved`, mergeable). The other 17 workflows already follow the top-level-deny-by-default pattern (`contents: read` or `contents: write` declared at workflow root); the 3 publish workflows were the only outliers.

**Observations (no action):**
- `oven-sh/setup-bun` is the only third-party (non-actions/*) external action used. Accepted per existing posture.
- `kata-action-agent` and `kata-action-eval` carry README examples that reference `forwardimpact/kata-action-agent@v1` / `forwardimpact/kata-action-eval@v1` — tag references, but those are *external-consumer documentation samples* (intended for downstream consumers calling our published actions), not internal `uses:`. Not a finding.
- `audit` composite action runs `npm install --ignore-scripts --force` then `npm audit --audit-level=high --omit=dev --workspaces` — `--ignore-scripts` is the correct hardening (prevents postinstall execution during audit).

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | **2026-05-11 (revisit pass 3)** |
| `app-security-services` | 2026-05-10 (revisit pass 2) |
| `app-security-libraries` | 2026-05-09 (revisit pass 2 — PM) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2 — PM session 1) |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2 — AM) |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |
| `app-security-products` | 2026-05-05 (revisit pass 1) |

Non-canonical: `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/12):** `app-security-products` (sole oldest at 7 days; npm at 4 days; libraries/credential/cicd tied at 3 days; services at 2 days; actions at 1 day).

### Metrics

- `wiki/metrics/kata-security-audit/2026.csv` row appended: `2026-05-11,findings_count,3,count,W20-day1-actions-supply-chain-pass3,...` — first non-zero row in 3 calendar days (5/9 = 1 isolated, 5/10 = 0 services pass-2, 5/11 = 3 today). Sigma-estimator-stabilization input arrives via routine audit cadence, not via Spec 860 preventive scope.
- `prs_actioned` not recorded today (no Dependabot PR action).
