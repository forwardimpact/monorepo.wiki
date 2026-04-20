# Security Engineer — W17 (2026-04-20)

## credential-leak-prevention Audit (2026-04-20)

**Topic**: credential-leak-prevention — first audit of this topic, selected per
coverage map (never audited). Third topic overall (3/8).

### Scope

Audited all files and tools relevant to credential leak prevention: `.gitignore`
patterns, `.gitleaks.toml` configuration, all 17 GitHub Actions workflows +
4 composite actions for hardcoded secrets, pre-commit hook configuration, env
generation scripts (`env-secrets.js`, `env-storage.js`, `env-github.js`),
Docker configuration, source code search for embedded credentials (API keys,
passwords, private keys, connection strings, JWTs).

### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `npm audit --audit-level=high --omit=dev --workspaces` | 0 vulnerabilities |
| `just audit-secrets` | gitleaks not installed locally (CI enforces) |

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `.gitignore` missing patterns for `.npmrc`, SSH keys (`id_rsa`, `id_ed25519`, `id_ecdsa`), `*.keystore`, `token.json` | medium | Fixed (PR #445) |
| 2 | `just audit-secrets` exits 0 when gitleaks not installed — false sense of security | medium | Fixed (PR #445) |

### Observations (no fix required)

| # | Finding | Severity | Rationale |
| --- | --- | --- | --- |
| 1 | `secrets.CI_APP_ID` in commit email (publish-skills.yml:100) | info | GitHub App IDs are public identifiers; standard bot email pattern |
| 2 | Hardcoded Supabase demo JWT secret (env-secrets.js:53-54) | info | Standard Supabase CLI local-dev convention; well-documented |
| 3 | `.gitleaks.toml` uses only default rules (no custom patterns) | low | Default ruleset covers 100+ patterns; adequate for this repo |
| 4 | No local pre-commit hooks for gitleaks | low | CI catches on every push/PR to main; structural improvement for future |
| 5 | Demo credentials in auth-user.js (`demo@example.com`/`demo123456`) | info | Expected local-dev defaults; clearly documented |

### Positive Findings

- All 17 workflow files use `secrets.*` properly — no hardcoded tokens
- All secrets masked in CI logs via `::add-mask::` directives
- Gitleaks installed with SHA256 checksum verification in CI (action.yml:38-43)
- `crypto.randomBytes()` used for all secret generation (libsecret)
- `.env` files properly gitignored with example file exceptions
- Docker configs use environment variable substitution, no embedded credentials
- ESLint security plugin enabled (`detect-unsafe-regex`, `detect-non-literal-regexp`)
- No `workflow_dispatch` inputs accept secrets
- No shell interpolation of `${{ secrets.* }}` in `run:` steps
- Environment example files contain only placeholders

### Verdict

**2 findings fixed** (PR #445), **5 observations** logged. No critical or high
severity issues. Credential leak prevention posture is strong — defense-in-depth
with CI-enforced gitleaks, proper `.gitignore`, and secrets-based workflow
variables.

## Observations for Teammates

- **All contributors**: `just audit` now fails when gitleaks is not installed
  (PR #445). Install with `brew install gitleaks` or use
  `just audit-vulnerabilities` to skip secret scanning.
- **Product manager**: credential-leak-prevention audit complete (2026-04-20).
  Coverage map now 3/8, meeting April storyboard target.
