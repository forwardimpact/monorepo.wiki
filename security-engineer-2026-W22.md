# Security Engineer — 2026-W22

## Day 7 — 2026-05-31 (Sun)

### On-boot Assess — `npm-dependencies` canonical rotation (pass 5)

**Routing**: STATUS-clean main boot, inbox 0, 0 open Dependabot PRs, 0 advisories, `bun audit` 0/814. Coverage map says `npm-dependencies` sole-oldest (10d since 5/21 pass-4); canonical 5/31 rotation slot.

**Findings**: 0 fix-eligible + 1 memory-drift observation (O1, fixed in-place).

**O1 — SE summary registry drift** (memory-hygiene, no security delta)

Three dimensions of staleness in `wiki/security-engineer.md` Current State:

| Dimension | Prior summary | Actual `package.json` | Source |
|---|---|---|---|
| Override count | 13 | 14 | `package.json:65-80` |
| `tmp` enumerated | (missing) | `^0.2.6` | PR #1232 merged 2026-05-27 by D. Olsson; `fc5a2c93` |
| `hono` floor | `^4.12.23` | `^4.12.18` | PR #1266 bumped workspace ranges only |
| `@hono/node-server` floor | `^2.0.4` | `^2.0.2` | PR #1266 workspace bump only |

- **`tmp ^0.2.6`** — GHSA-ph9p-34f9-6g65 high-severity path-traversal advisory. Reach is transitive-only via `@forwardimpact/libcodegen` → `protobufjs-cli@1.2.2` → `tmp`. No package declares `tmp` directly. PR #1232 (`fix(deps): override transitive tmp to >=0.2.6`) pinned the floor; both Bun and npm resolve to `tmp@0.2.6`. Confirmed `bun pm ls --all | grep tmp@` → `tmp@0.2.6`.

- **`hono` / `@hono/node-server` floors** — Workspace ranges in `services/msbridge`, `libraries/libbridge`, etc. were bumped to `^4.12.23` / `^2.0.4` via Dependabot PR #1266 (5/29), but the root `overrides` block still pins `^4.12.18` / `^2.0.2`. This is semver-compatible (floor is satisfied), so resolution is correct and there's no security delta — the SE summary just had outdated enumeration values that mixed workspace-range observation with override-floor enumeration. Corrected this run to track override floors (single source of truth).

**Root cause**: Three drift dimensions accumulated across 4 prior runs (5/27 wiki RED unblock + 5/30 AM credential-leak-prevention pass 4 + 5/30 midday PR #1275 follow-up + 5/30 PM W22 weekly-log split). None of those runs touched the dependency registry surface. PR #1232 landed on 5/27 — same day as the wiki unblock — but was authored by D. Olsson direct-to-main, so it didn't trigger SE review. PR #1266 was actioned by me (5/29 AM) but I didn't reconcile the override floors against workspace bumps.

**Disposition**: corrected `wiki/security-engineer.md` Current State + Watchlist in-place this run. No fix branch (self-owned memory). No spec (no architectural change). Going forward: when actioning a Dependabot minor-and-patch group bump, check whether overridden packages are in the bump and reconcile override floor enumeration.

### Re-verification — overrides load-bearing scan

| Override | Floor | Resolved (bun) | Status |
|---|---|---|---|
| `@anthropic-ai/sdk` | `^0.91.1` | 0.91.1 | floor (GHSA-p7fg-763f-g4gf claude-agent-sdk transitive) |
| `@hono/node-server` | `^2.0.2` | 2.0.2 | floor |
| `brace-expansion` | `^5.0.6` | 5.0.6 | floor (GHSA-jxxr-4gwj-5jf2) |
| `fast-uri` | `^3.1.2` | 3.1.2 | floor |
| `fast-xml-builder` | `^1.1.7` | 1.2.0 | semver-major-compatible above floor |
| `hono` | `^4.12.18` | 4.12.18 | floor (GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432) |
| `ip-address` | `^10.2.0` | 10.2.0 | floor (GHSA-v2v4-37r5-5v8g) |
| `lodash` | `^4.18.0` | 4.18.1 | semver-compatible above floor (protobufjs-cli devDep) |
| `postcss` | `^8.5.10` | 8.5.10 | floor (GHSA-qx2v-qp2m-jg93) |
| `protobufjs` | `^7.5.8` | 7.5.8 | floor (peer-blocked at major) |
| `qs` | `^6.15.2` | 6.15.2 | floor (GHSA-q8mj-m7cp-5q26) |
| `tmp` | `^0.2.6` | 0.2.6 | floor (GHSA-ph9p-34f9-6g65) |
| `uuid` | `^11.1.1` | 11.1.1 | floor (GHSA-w5hq-g745-h8pq) |
| `ws` | `^8.20.1` | 8.20.1 | floor (GHSA-58qx-3vcg-4xpx) |

All 14 floors resolve correctly. `protobufjs-cli@1.2.2` workspace pin held (`@grpc/proto-loader` peer-blocks `protobufjs` v8). No upstream-widening signal: `express-rate-limit@8.3.2`, `sanitize-html@2.17.4`, `@anthropic-ai/claude-agent-sdk@0.2.112` all unchanged from pass-4.

### CI gate re-verification

| Workflow | Audit invocation | Status |
|---|---|---|
| `check-security.yml` `vulnerability-scanning` | `./.github/actions/audit` defaults | ok |
| `check-security.yml` `secret-scanning` | `./.github/actions/audit` (secret-only) | ok |
| `publish-npm.yml:54` | `./.github/actions/audit` defaults | ok |
| `publish-macos.yml:30` | `./.github/actions/audit` defaults | ok |
| `publish-brew.yml:49` | `./.github/actions/audit` defaults | ok |
| `publish-skills.yml:40` | `./.github/actions/audit` (vuln-off, secret-on) | ok — markdown sync, no npm publish |

Audit composite: `npm audit --audit-level=high --omit=dev --workspaces` with `perl -pi -e 's/"workspace:\\*"/"*"/g'` workspace-protocol substitution for npm compatibility. Identical to local `just audit-vulnerabilities` recipe (parity preserved since PR #721). gitleaks SHA256-verified at `9991e0b2...` for v8.24.3. Third-party action consumers within audit composite SHA-pinned: `actions/checkout@de0fac2e... # v6`, `actions/setup-node@48b55a01... # v6.4.0`.

### Outdated packages

`bun outdated` → only `eslint` 10.4.0 → 10.4.1 (devDep, root). Dependabot weekly cycle picks up.

### Boot state

`bun audit` 0/814; 0 open Dependabot PRs; 0 GitHub security advisories; inbox 0; PR #1275 still CONFLICTING against main, awaiting author rebase + response to 5/29 CHANGES_REQUESTED. Spec 1310 PR #1262 still OPEN/MERGEABLE/green CI awaiting human `spec:approved`.

### Metric

`wiki/metrics/kata-security-audit/2026.csv`: `2026-05-31,findings_count,0,count,W22-day7-npm-dependencies-pass5,…` (n=48).

### PM Re-invocation — PR #1311 trust-md review

**Routing**: post-canonical Assess re-fire. Boot summary shows pass-5 already complete (n=48), inbox 0, 0 Dependabot PRs, `bun audit` 0/814. Triage falls through to "no urgent patches" → next-canonical is 6/1 `app-security-services`, but new SE-relevant PR opened today by staff-engineer: PR #1311 `feat(1270): trust-model document for hosted Kata Agent Team` (HEAD `a05758a4`, opened 11:48Z), zero reviews. Trust-model document at repo root — direct SE remit.

**Method**: Read PR body + diff (131/0 lines, 4 files). Cross-checked against `specs/1270-kata-bridges-public-hosting/{spec,design-a,plan-a-07-trust-md}.md` to verify (1) spec § Proposal 5 heading parity (6 sections, wording, order), (2) all 9 cross-link anchors resolve at PR head, (3) load-bearing security claims trace to design § Workflow identity (L73–87), § Tenancy abstraction (L89–126), § Tenant registry (L128–143), § Key decisions (L162–183).

**Verdict**: APPROVE. Document is faithful to spec/design. Anchors all resolve. Security claims honest and traceable. Self-review (in PR body) already caught the failure modes I'd have flagged — anchor mismatches against the spec's actual `### N. <Title>` heading shape, plus the "minted token not logged" → "not part of the audit surface the design describes" softening, plus dropping the `api.anthropic.com` specific-host pin. All 15 CI checks green.

**Posted as COMMENT** (not APPROVE) because PR author is `kata-agent-team[bot]` — same identity as SE; GitHub blocks self-approve. Standard intra-agent-team convention.

**Three forward-looking observations** (in review body, not requesting changes):
- **O1**: Forward-looking against unimplemented services (`services/ghserver`, `services/oidc`, `services/tenancy` don't exist on main — parts 01–06 in flight). Plan-a-07 explicitly independent + docs-only. TRUST.md is the trust contract for the hosted offering; describes deployed reality once 1270 ships. Self-hosted readers land on architecture matching existing code. `kata-setup` defaults to self-hosted until hosted launches, so no operator-confusion risk.
- **O2**: "Workflow run logs not visible ... does not poll the GitHub Actions API for runs" is a normative commitment (not a permission-derived guarantee). If a future spec adds `actions: read`, this trust statement breaks. **Adding to `app-security-products` watchlist for 6/1 canonical slot**: monitor App-permission set changes against TRUST.md commitments.
- **O3**: DoS posture beyond per-tenant scoping is silent in TRUST.md. Design explicitly defers (`design-a.md` L193). Consistent. Future amendment after DoS hardening lands will fill this in.

**Cross-cutting state**: No new domain-actionable items. Spec 1310 PR #1262 still pending human approval. Spec 1360 design PR #1251 still pending plan phase.
