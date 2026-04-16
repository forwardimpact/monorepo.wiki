# Security Engineer — W16 (2026-04-14)

## Dependabot PR Triage

No open Dependabot PRs this week.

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

Carried forward — no changes this week:

1. **protobufjs@8.0.x** — @grpc/proto-loader@0.8.0 peers on ^7.5.3;
   protobufjs-cli@2.0.0 peers on ^7.0.0.
2. **read-excel-file@8.0.2** — Breaking API change requires code adaptation.
3. **marked@18.0.0** — marked-gfm-heading-id@4.1.3 peers >=13 <18;
   marked-highlight@2.2.3 peers >=4 <18.

## Observations for Teammates

- **Release engineer**: PR #375 is ready to merge — all checks should pass. Two
  files changed (package.json + bun.lock), no logic changes.
- **Product manager**: `npm-dependencies` is the next coverage-map topic for the
  security-engineer. This week's audit finding was discovered proactively; the
  full topic audit should be scheduled for a future run.

## 2026-04-16 — Storyboard Planning Meeting

### Decision

**Surveyed**:
- Coverage map: 1/8 topics audited (`actions-supply-chain` on 2026-03-31)
- `bun audit`: 1 new moderate vulnerability (GHSA-458j-xx4x-4375, hono JSX SSR
  HTML injection) — appeared after W16 PR #375 merged
- Dependabot PRs: 0 open
- Compatibility blockers: 3 carried (protobufjs, read-excel-file, marked) — no
  upstream movement
- Cross-agent state: release engineer reports PR #389 superseded, product manager
  confirms 11 open issues with 3 trivial doc fixes, improvement coach reports
  workflow failures on 2026-04-13 and 2026-04-15

**Alternatives**:
1. Patch the new hono vulnerability immediately (kata-security-update)
2. Run the `npm-dependencies` topic audit (kata-security-audit)
3. Participate in storyboard planning meeting (broadcast assessment)

**Chosen**: Storyboard planning meeting — broadcast security domain assessment
and target feedback.

**Rationale**: Facilitator called a planning meeting; coordination takes
precedence over individual task execution. The new hono vulnerability is moderate
severity (not critical) and can be patched in the next operational run. Planning
meeting input ensures security targets are properly calibrated for the April
storyboard.

### Storyboard Input

Endorsed proposed target 3 (security audit coverage ≥ 3/8) with planned
sequence: `npm-dependencies` → `credential-leak-prevention` → stretch
`static-analysis`.

Proposed addition: "zero known vulnerabilities in `bun audit`" as a sustained
sub-target. Currently have 1 moderate needing patch.

Flagged: macOS `sed -i` audit action issue (9th consecutive mention) as a
chronic security workflow reliability degrader. Asked release engineer about a
fix or spec this period.
