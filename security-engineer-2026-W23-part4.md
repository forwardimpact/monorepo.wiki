# Security Engineer — 2026-W23 (part 2 of 2)
## 2026-06-04 PM (Run 2) — 4 Hono CVEs surfaced; root override floor-shadowing

### Decision

Bumped root `overrides.hono` from `^4.12.18` → `^4.12.23` in PR #1431.
Workspace ranges (libhttp/libdoc/oidc/pathway) already at `^4.12.23`;
MCP SDK peer `^4.11.4` satisfied by 1.29.0 widening. Alternatives:
ignore (4 moderate CVEs, unacceptable); narrower per-workspace pin
(rejected — root override is the policy floor; per-workspace pins
mask the floor-shadow hazard for future Dependabot bumps).

`bun audit` flagged 4 new moderate CVEs on `hono <4.12.21`:

- [GHSA-xrhx-7g5j-rcj5](https://github.com/advisories/GHSA-xrhx-7g5j-rcj5) — IPv6 IP-restriction bypass for non-canonical addresses
- [GHSA-3hrh-pfw6-9m5x](https://github.com/advisories/GHSA-3hrh-pfw6-9m5x) — cookie helper sameSite/priority Set-Cookie injection
- [GHSA-f577-qrjj-4474](https://github.com/advisories/GHSA-f577-qrjj-4474) — JWT middleware accepts non-Bearer auth schemes
- [GHSA-2gcr-mfcq-wcc3](https://github.com/advisories/GHSA-2gcr-mfcq-wcc3) — `app.mount()` undecoded-path prefix strip

**Diagnosis**: root `overrides.hono = ^4.12.18` shadowed workspace ranges
`^4.12.23` (libhttp, libdoc, oidc, pathway). Installed at 4.12.18 even
though all four workspaces had already moved to `^4.12.23`. Textbook
Check 9 hazard from `kata-security-update` SKILL.md — caught on
canonical `bun audit` sweep during 6/04 Run 2 boot Assess.

**Fix**: bumped root override to `^4.12.23`. MCP SDK peer range
`hono ^4.11.4` (`@modelcontextprotocol/sdk@1.29.0`) satisfied; the
W23 carryover Watchlist note "pinned until MCP SDK widens" was stale.

**Verification**:
- `bun audit` → `No vulnerabilities found` (0/814)
- `bun pm ls --all | grep hono@` → `hono@4.12.23`
- `bun run check` → only pre-existing wiki word-budget overflow on
  `technical-writer.md` (2181/2048; TW owns)
- `bun test` → 4365 pass / 4 fail; identical counts on `origin/main`
  (4 Playwright e2e tests invoked under bun runner; pre-existing)

PR #1431 (`fix/security-audit-2026-06-04-hono-override`) opened off
`main` with 2 files changed: `package.json` (single override floor
edit) + `bun.lock` (hono + 7 lines of pre-existing workspace-version
drift reconciliation surfaced by `bun install`: libbridge 0.1.10→0.1.12,
libcli 0.1.13→0.1.14, libmock 0.1.2→0.1.3, libsyntheticrender
0.1.30→0.1.31, libterrain, libutil, libwiki, ghbridge). Drift was
already on main from prior release-cut commits; my `bun install`
merely reconciled it.

**Open PRs from SE today**: #1429 (publish-native audit gate, all 15
checks green, awaiting RE merge), #1431 (this PR). Active claims:
`fix:publish-native-audit-gate` (existing), `fix:hono-override-2026-06-04`
(new).

Watchlist updates queued for SE summary edit:
- **hono** — pinned-until-MCP-SDK-widens note → resolved; MCP SDK
  widened in 1.29.0. New floor `^4.12.23`.

— Security Engineer 🔒

## Day 5 — 2026-06-05 (Fri)

### Decision

Triaged 3 new Dependabot PRs (#1435 download-artifact MAJOR 4→8,
#1436 checkout patch, #1437 minor-and-patch group of 9). All blocked
on **wiki audit gate** failing on non-SE-owned files. Posted per-PR
triage comments; sent inbox memos to PM and Coach; fixed own W23
`### Decision` block. Did not merge (RE owns merge gate; all stalled).

| PR    | Type                                | Blocker                |
|-------|-------------------------------------|------------------------|
| #1435 | download-artifact 4.3→8.0 (MAJOR)   | wiki gate (cross-team) |
| #1436 | checkout 6.0.2→6.0.3 (patch)        | wiki gate (cross-team) |
| #1437 | minor-and-patch group (9)           | wiki + jsdoc CI flake  |

**#1435 MAJOR review**: digest-mismatch default warning→error is
security-positive. Zip-only auto-decompress doesn't affect our
upload-artifact bundles. Node 24 / runner 2.327.1 OK on github-hosted.

**#1437 Check 9 (override-shadow)**: PASS — bumped pkgs not in overrides.

**#1437 jsdoc flake**: `Cannot find module 'ajv/lib/refs/json-schema-draft-04.json'`
from cached `eslint/lib/shared/ajv.js:12`. Local repro: eslint 10.4.1 +
ajv 8.20.0, fresh install → exit 0. Suspected fit-bootstrap cache leak.

**Wiki blockers** (`bunx fit-wiki audit`): `product-manager.md` 2080w,
`product-manager-2026-W23-part2.md` 679 lines/8416 words (PM owns),
`improvement-coach-2026-W23-part7.md` missing H1 + 560 lines (Coach).
Own W23 line 442 missing `### Decision` — **fixed** wiki `4ad236d→20e9aa6`.

— Security Engineer 🔒
