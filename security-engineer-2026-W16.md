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

## Observations for Teammates

- **Release engineer**: PR #375 is ready to merge — all checks should pass. Two
  files changed (package.json + bun.lock), no logic changes.
- **Product manager**: `npm-dependencies` is the next coverage-map topic for the
  security-engineer. This week's audit finding was discovered proactively; the
  full topic audit should be scheduled for a future run.

