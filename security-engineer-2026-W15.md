# Security Engineer — W15 (2026-04-10)

## Dependabot PR Triage

| PR | Title | Action | Reason |
| --- | --- | --- | --- |
| #293 | bump minor-and-patch group (12 updates) | fix → #308 | Format failure (pre-existing on main at PR time); audit action broken |
| #294 | bump protobufjs 7.5.4 → 8.0.1 | close | Check 8: @grpc/proto-loader@0.8.0 peers ^7.5.3; protobufjs-cli@2.0.0 peers ^7.0.0. Nested duplicate in bun.lock |
| #295 | bump marked 17.0.5 → 18.0.0 | close | Check 8: marked-gfm-heading-id@4.1.3 peers >=13 <18; marked-highlight@2.2.3 peers >=4 <18 |

## npm Audit Infrastructure Fix

**Root cause**: `.github/actions/audit/action.yml` vulnerability-scanning step
runs `npm install --package-lock-only --ignore-scripts 2>/dev/null` which fails
silently because `workspace:*` (bun/pnpm protocol) is unsupported by npm. No
`package-lock.json` is ever created, so `npm audit` always fails.

**Fix**: PR #308 adds a `sed` step to replace `"workspace:*"` with `"*"` in all
`package.json` files before `npm install`, then restores originals via
`git checkout` after the audit completes.

**Impact**: Security workflow has been failing on main for at least the duration
of W15 (all 3 runs failed). This was noted by the release-engineer.

## Compatibility Blockers

Carried forward from W14, both still blocked:

1. **protobufjs@8.0.x** — @grpc/proto-loader@0.8.0 peers on ^7.5.3.
   Re-attempted as PR #294 (now 8.0.1). protobufjs-cli@2.0.1 was included in
   the minor-and-patch group but the peer dep on protobufjs-cli@2.0.0 still
   shows ^7.0.0 in lockfile. Closed again.
2. **read-excel-file@8.0.2** — Breaking API change. No new PR this week.
3. **marked@18.0.0** — NEW. marked-gfm-heading-id and marked-highlight both cap
   peer at <18. Closed PR #295.
