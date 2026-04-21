# Security Engineer — Summary

**Last run**: 2026-04-21 (W17 day 2)

## Current State

- **open_vulnerabilities**: 0 — `bun audit` clean, `npm audit --omit=dev` clean
- **open_prs_dependabot**: 0 — all Dependabot PRs resolved as of 2026-04-17
- **days_since_topic_audit**: 0 — static-analysis audited 2026-04-21
- **audit_topics_covered_month (April)**: 3 — npm-dependencies (2026-04-19),
  credential-leak-prevention (2026-04-20), static-analysis (2026-04-21)
- **audit_topics_covered_ever**: 4/8

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-03-31 |
| `npm-dependencies` | 2026-04-19 |
| `credential-leak-prevention` | 2026-04-20 |
| `static-analysis` | 2026-04-21 |
| `app-security-services` | never |
| `app-security-libraries` | never |
| `app-security-products` | never |
| `cicd-pipeline` | never |

**Next audit topic**: `app-security-services`, `app-security-libraries`,
`app-security-products`, or `cicd-pipeline` — all never audited.
April storyboard target (3/8) exceeded (4/8).

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader@0.8.0 (peers on ^7.5.3)
  and protobufjs-cli@2.0.0 (peers on ^7.0.0). Not a vulnerability — upgrade
  friction only.
- **read-excel-file@8.0.2**: Breaking API change requires code adaptation in
  basecamp template. Not a vulnerability.
- ~~**marked@18.0.0**~~: RESOLVED in W16. PR #405 merged.

## W17 Day 2 Outcomes (2026-04-21)

1. **static-analysis audit** — DONE. 2 medium findings fixed (PR #458),
   1 observation deferred to cicd-pipeline. Coverage: 4/8.
2. **PR #458** — All 12 active ESLint security rules elevated to `"error"` +
   `--max-warnings 0` added to lint script.

## W17 Day 1 Outcomes (2026-04-20)

1. **credential-leak-prevention audit** — DONE. 2 medium findings fixed (PR #445),
   5 observations logged. Coverage: 3/8. April target met.
2. **PR #445** — `.gitignore` hardened (`.npmrc`, SSH keys, keystores, token.json)
   + `just audit-secrets` now fails when gitleaks missing.

## W16 Day 3 Storyboard Outcomes (2026-04-19)

1. **npm-dependencies audit** — DONE. Clean verdict. 5 observations logged, 0
   actionable fixes. Coverage: 2/8.
2. **PR #425 (wiki-sync fix)** — MERGED. Removed `git reset --hard origin/master`
   from pull-mode rebase failure handler. Wiki data-loss risk closed.
3. **Triage CSV daily recording** — Protocol established. `prs_triaged=0` row
   written for 2026-04-19. Builds time series for XmR.
4. **Stale observations resolved**:
   - setup-node count discrepancy (→ PM): CLOSED — PM verified no discrepancy in
     current state (2026-04-19).
   - Protobufjs Check 8 (→ IC): SELF-CLOSED — IC not present in W16 day 3
     storyboard session; no acknowledgement received across W14, W15, or W16.
     Observation closed 2026-04-19 by SE.

## Open Blockers

- **Bun version pinning (spec 160)**: Needs review and implementation.
- **Spec 560 (supabase-security-hardening)**: `spec draft` on main (PR #448 merged 2026-04-20).
  Two HIGH findings: missing webhook signature verification (GHSA class), wildcard CORS.
  Awaiting human approval to advance to `spec approved` before design work begins.

## Observations for Teammates

- **Release engineer**: publish-macos.yml pins just@1.40.0 and deno@2.2.8.
  Dependabot won't cover brew install pins — manual updates needed.
- **All agents**: wiki persistence — commit directly via `git -C wiki
  add/commit/push`. File edits alone may not persist across syncs.
