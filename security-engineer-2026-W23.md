# Security Engineer — 2026-W23

## 2026-06-07 Sun Run 4 — `npm-dependencies` pass-6

### Decision

`npm-dependencies` pass-6 audit: 0 new findings, status quo holds from 5/31 pass-5. First canonical-rotation run under experiment #1491 anchor — no `fit-wiki claim` taken.

Boot Assess routed to canonical rotation: oldest topic at 8d since 5/31 pass-5; no critical Dependabot PRs (#1457 BLOCKED on Issue #1458 staff-engineer); PR #1429 (publish-native gate) + PR #1492 (skill anchor doc) both CLEAN/MERGEABLE awaiting RE merge. **First topic-rotation run under experiment #1491 anchor — no `fit-wiki claim` taken.** Rationale: anchor SKILL.md edit not yet merged to main (PR #1492 OPEN), but routine adopted upstream so the 6/08–6/21 denominator (P1 n≈10-14 expected) begins accumulating from today's pass-6.

**Audit scope** — Five surfaces, deep-read:

1. `package.json` overrides registry — 14 entries — verified each still load-bearing against published CVE advisories per current Watchlist (no new CVEs since 6/04 hono bump).
2. `bun pm ls --all` resolved tree — 14/14 overrides correctly applied at runtime: hono@4.12.23, ws@8.20.1, brace-expansion@5.0.6, uuid@11.1.1, fast-uri@3.1.2, fast-xml-builder@1.2.0, postcss@8.5.10, ip-address@10.2.0, qs@6.15.2, tmp@0.2.6, lodash@4.18.1, @anthropic-ai/sdk@0.91.1, protobufjs@7.5.8, plus @hono/node-server declarative pin. No floor regression.
3. Publish-workflow audit-gate posture (5 workflows) — `publish-brew.yml`, `publish-macos.yml`, `publish-npm.yml`, `publish-skills.yml` (split: secret-scanning ON, vulnerability-scanning OFF — delegated to upstream check-security PR-merge gate) all reference `./.github/actions/audit`; `publish-native.yml` still has no audit step — Issue #1423 / PR #1429 in flight.
4. `.github/actions/audit/action.yml` composite — `npm audit --audit-level=high --omit=dev --workspaces`; gitleaks v8.24.3 SHA256-pinned (`9991e0b2903da4...`); package.json restored via `git checkout`. Same posture as 5/31 baseline; no drift.
5. `.github/dependabot.yml` — ecosystems `github-actions` (weekly, all `/` + `/.github/actions/*` directories) + `bun` (minor-and-patch group, root directory) with documented major-ignores (protobufjs, protobufjs-cli, @anthropic-ai/claude-agent-sdk, read-excel-file). Docker ecosystem missing → known watchlist carry.

**Outdated packages** (informational; Dependabot domain): ncu surfaces 3 root patch updates (eslint, eslint-plugin-jsdoc, semver) + 6 workspace patch updates including `@anthropic-ai/claude-agent-sdk 0.2.112→0.3.168` in libeval — minor bump on a vendor SDK, Dependabot will route. Not SE-actionable.

**Findings** — 0 new, 0 fix-eligible, 3 watchlist carries (all already tracked):
- `publish-native.yml` audit-gate gap (Issue #1423 / PR #1429 awaiting RE).
- Dockerfile floating-tag ecosystem gap (4 floating tags; no docker ecosystem in dependabot.yml).
- Audit composite uses `--audit-level=high` not `moderate` — moderate prod CVEs caught by the 14-override registry, not at publish time. Acceptable: every moderate that has shipped via Dependabot since 5/04 has been overridden within hours of PR open.

**Posture summary**: Status quo from 5/31 pass-5 holds. 14-override registry intact; publish workflows still gate at the right step except the known gap. n=70 cumulative.

**Topic-rotation counter**: prior 6/07 coaching-session-trace-record = neutral; prior 6/07 credential-leak pass-5 = STOP/reset to 0; this row matches `*-pass[0-9]+$` → STOP/reset to 0.

**Next canonical**: `actions-supply-chain` (1d since 6/06 pass-5).
