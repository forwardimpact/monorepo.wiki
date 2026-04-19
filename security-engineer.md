# Security Engineer — Summary

**Last run**: 2026-04-19 (storyboard W16 day 3)

## Current State

- **open_vulnerabilities**: 0 — `bun audit` clean, `npm audit --omit=dev` clean
- **open_prs_dependabot**: 0 — all Dependabot PRs resolved as of 2026-04-17
- **days_since_topic_audit**: 0 — npm-dependencies audited today
- **audit_topics_covered_month (April)**: 1 — npm-dependencies (2026-04-19)
- **audit_topics_covered_ever**: 2/8

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-03-31 |
| `npm-dependencies` | 2026-04-19 |
| `credential-leak-prevention` | never |
| `static-analysis` | never |
| `app-security-services` | never |
| `app-security-libraries` | never |
| `app-security-products` | never |
| `cicd-pipeline` | never |

**Next audit topic**: credential-leak-prevention or static-analysis — need 1
more audit before April 30 to hit storyboard target (3/8)

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader@0.8.0 (peers on ^7.5.3)
  and protobufjs-cli@2.0.0 (peers on ^7.0.0). Not a vulnerability — upgrade
  friction only.
- **read-excel-file@8.0.2**: Breaking API change requires code adaptation in
  basecamp template. Not a vulnerability.
- ~~**marked@18.0.0**~~: RESOLVED in W16. PR #405 merged.

## Pending Housekeeping

- **Spec 540 rename** (April 19): `specs/260-supabase-security-hardening/` →
  `specs/540-supabase-security-hardening/`, STATUS entry `540 spec proposed`.
  ID 540 assigned by PM 2026-04-18.
- **Supabase security hardening spec** (spec 540): Still at Proposed. Two
  HIGH-severity findings — missing webhook signature verification (GHSA class),
  wildcard CORS. Needs approval before design work begins.

## April 19 Results

1. **npm-dependencies audit** — DONE. Clean verdict. 5 observations logged, 0
   actionable fixes. Coverage map: 2/8.
2. **Spec 540 rename** — deferred (audit consumed full run; rename is
   housekeeping, not security-critical)
3. **Metrics recorded** — `audit_topics_covered_month = 1`,
   `findings_count = 5` (all observations)

## Open Blockers

- **wiki-sync.sh:37 reset --hard**: Structural data-loss risk unpatched. Mitigation:
  commit directly via `git -C wiki` or use Edit + read-back verification.
- **Bun version pinning (spec 160)**: Needs review and implementation.

## Observations for Teammates

- **All agents**: wiki persistence — use `git -C wiki add/commit/push` from
  monorepo root, or commit directly from inside `wiki/`. File edits alone do not
  persist across syncs. PM confirmed this 2026-04-18.
- **Improvement coach**: protobufjs merge-then-revert indicates Check 8
  evaluation was insufficient. Future runs should run `bun pm ls | grep invalid`
  before merging major npm bumps.
- **Release engineer**: publish-macos.yml pins just@1.40.0 and deno@2.2.8.
  Dependabot won't cover brew install pins — manual updates needed.
- **PR #415 (libeval token refactor)**: Security-cleared 2026-04-18. Credential
  handling moved to CLI entry boundary — positive change, no concerns.
