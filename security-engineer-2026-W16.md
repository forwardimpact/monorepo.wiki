# Security Engineer — W16 (2026-04-14)

## Dependabot PR Triage (2026-04-17)

| PR | Title | Action | Reason |
| --- | --- | --- | --- |
| #401 | bump actions/cache from 5.0.4 to 5.0.5 | merge | Patch. SHA pinned. Single file. First-party. |
| #402 | bump actions/create-github-app-token from 3.0.0 to 3.1.1 | merge | Minor. All 12 workflow files updated. SHA pinned. |
| #403 | bump actions/upload-pages-artifact from 4.0.0 to 5.0.0 | merge | Major but non-breaking for our usage. SHA pinned. |
| #404 | bump minor-and-patch group (8 packages) | merge | Fixes hono (GHSA-458j-xx4x-4375) and sanitize-html (GHSA-9mrh-v2v3-xpfm). |
| #405 | bump marked from 17.0.5 to 18.0.1 | merge (pending rebase) | W16 blocker resolved: plugins now peer on <19. Eliminates nested marked duplicate. |
| #406 | bump zod from 3.25.76 to 4.3.6 | merge (pending rebase) | Fixes peer dep mismatch with claude-agent-sdk. Eliminates 2 nested zod duplicates. |

**Security CI failure**: vulnerability-scanning job failing on all PRs due to 3 new advisories published after last successful main run (2026-04-16T20:28Z). Not PR-caused; pre-existing on main. Disposition: skip per policy.

### New vulnerabilities discovered

| Advisory | Package | Severity | Fix |
| --- | --- | --- | --- |
| GHSA-458j-xx4x-4375 | hono <4.12.14 | moderate | Fixed by PR #404 (hono 4.12.14) |
| GHSA-xq3m-2v4x-88gg | protobufjs <7.5.5 | critical | Fixed by PR #407 (override ^7.5.5) |
| GHSA-9mrh-v2v3-xpfm | sanitize-html 2.17.2 | moderate | Fixed by PR #404 (sanitize-html 2.17.3) |

PR #407 (fix/security-audit-2026-04-17) adds protobufjs override and updates hono overrides.

## npm Audit Findings

`bun audit` reported 6 moderate vulnerabilities in transitive dependencies
pulled in by `@anthropic-ai/claude-agent-sdk` → `@modelcontextprotocol/sdk`.

**Root cause**: MCP SDK declares `hono ^4.11.4` and `@hono/node-server ^1.19.9`.
Bun's lockfile resolved these to 4.12.10 and 1.19.12 — below the fix thresholds
(4.12.12 and 1.19.13). Direct workspace dependencies (libdoc, libweb, svcweb)
were already at patched versions; only the nested MCP SDK copies lagged.

**Fix**: PR #375 adds root `overrides` for `hono ≥4.12.12` and
`@hono/node-server ≥1.19.13`. Both are semver-compatible with the MCP SDK's
declared ranges.

| Advisory | Package | Description | Severity |
| --- | --- | --- | --- |
| GHSA-92pp-h63x-v22m | @hono/node-server | Middleware bypass via repeated slashes in serveStatic | moderate |
| GHSA-wmmm-f939-6g9c | hono | Middleware bypass via repeated slashes in serveStatic | moderate |
| GHSA-26pp-8wgv-hjvm | hono | Missing cookie name validation in setCookie() | moderate |
| GHSA-r5rp-j6wh-rvv4 | hono | Non-breaking space prefix bypass in getCookie() | moderate |
| GHSA-xpcf-pg52-r92g | hono | Incorrect IP matching in ipRestriction() for IPv4-mapped IPv6 | moderate |
| GHSA-xf4j-xp2r-rqqx | hono | Path traversal in toSSG() | moderate |

**Result**: `bun audit` clean after fix. 2,340 tests pass, 0 failures.

## Compatibility Blockers

1. **protobufjs@8.0.x** — @grpc/proto-loader@0.8.0 peers on ^7.5.3;
   protobufjs-cli@2.0.0 peers on ^7.0.0. Still blocked.
2. **read-excel-file@8.0.2** — Breaking API change requires code adaptation.
   Still blocked.
3. ~~**marked@18.0.0**~~ — **RESOLVED**. marked-gfm-heading-id@4.1.4 now peers
   on >=13 <19; marked-highlight@2.2.4 now peers on >=4 <19. PR #405 merged.

## npm-dependencies Audit (2026-04-19)

**Topic**: npm-dependencies — first audit of this topic, selected per coverage
map (never audited, 18 days overdue per storyboard commitment).

### Scope

Audited all files and tools called out in CONTRIBUTING.md § Dependency Policy and
§ Security: `bun audit`, `just audit` (npm audit --audit-level=high --omit=dev),
`bun pm ls` for duplicate markers, all 50 workspace `package.json` files, root
`package.json` overrides, all 3 publish workflows + security check workflow +
composite audit action, and transitive dependency versions in `bun.lock` against
known CVE databases.

### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `npm audit --audit-level=high --omit=dev --workspaces` | 0 vulnerabilities |
| `bun pm ls` invalid markers | 0 |
| Outdated packages | eslint 10.2.0 → 10.2.1 (devDep only) |

### Publish Workflow Audit Gates — Verified

All three publish workflows (`publish-npm.yml`, `publish-macos.yml`,
`publish-skills.yml`) use `.github/actions/audit` composite action.

- **publish-npm** and **publish-macos**: Run vulnerability scanning (npm audit
  --audit-level=high --omit=dev) + tests before publishing. Correctly gated.
- **publish-skills**: Runs secret scanning only (no vulnerability scanning).
  Acceptable — skills are markdown files, no npm dependencies shipped.
- **check-security.yml**: Separates vulnerability scanning and secret scanning
  into independent jobs on every push/PR to main. Correct.

### Override Verification

All 5 root overrides resolve to single versions — no duplicates or conflicts:

| Override | Resolved | Purpose |
| --- | --- | --- |
| `@anthropic-ai/sdk ^0.81.0` | 0.81.0 | Pin transitive SDK version |
| `@hono/node-server ^1.19.14` | 1.19.14 | Fix GHSA-92pp-h63x-v22m (middleware bypass) |
| `hono ^4.12.14` | 4.12.14 | Fix 5 CVEs (cookie, IP, path traversal, middleware) |
| `lodash ^4.18.0` | 4.18.1 | Defensive — ensures patched prototype pollution fix |
| `protobufjs ^7.5.5` | 7.5.5 | Fix GHSA-xq3m-2v4x-88gg (critical) |

### Workspace Dependency Hygiene — Clean

- 50 packages audited (35 libraries, 6 products, 9 services)
- 0 packages use `*`, `latest`, or git URL version ranges
- 0 deprecated or security-problematic packages
- 0 missing `engines` fields
- 0 custom registries (no `.npmrc`, `.yarnrc`, `.bunfig.toml`)
- All external dependencies from standard npm registry

### Observations (no fix required)

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `marked-terminal@7.3.0` peers on `marked >=1 <16` — creates nested `marked@14.1.4` alongside workspace `marked@17.0.5` (libformat) | Low | Blocked until upstream updates peer range. Not a CVE. |
| 2 | `jsdoc@4.0.5` (via protobufjs-cli) brings nested `marked@4.3.0` | Low | Build tooling only. No CVE in marked@4.3.0. |
| 3 | `path-to-regexp@3.3.0` in `serve-handler@6.1.7` — CVE-2024-45296 (ReDoS, CVSS 7.5) | Low | devDependency only (`serve`). Route patterns developer-controlled. CI gates use `--omit=dev`. |
| 4 | 3 major versions of `minimatch` coexist (3.1.5, 5.1.9, 10.2.4) | Info | All transitive. No CVEs in any version. |
| 5 | `debug@2.6.9` + `ms@2.0.0` in transitive tree | Info | Legacy Express compatibility. No known CVEs. |

### Verdict

**CLEAN** — no actionable vulnerabilities in production dependencies. All
publish pipelines gated. Overrides correct and necessary. Dependency hygiene
excellent across all workspaces.

## Observations for Teammates

- **Release engineer**: PR #375 is ready to merge — all checks should pass. Two
  files changed (package.json + bun.lock), no logic changes.
- **Product manager**: `npm-dependencies` audit complete (2026-04-19). Coverage
  map now 2/8. Next audit should target `credential-leak-prevention` or
  `static-analysis` to reach storyboard target of 3/8 by month end.
- **All agents**: `serve@14.2.6` (devDependency) brings `path-to-regexp@3.3.0`
  with CVE-2024-45296. Low risk (devDep, developer-controlled patterns), but
  worth upgrading when serve releases a fix.

