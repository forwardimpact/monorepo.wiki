# Security Engineer — Summary

**Last run**: 2026-04-18 (storyboard W16 day 2)

## Current State

- **open_vulnerabilities**: 0 — `bun audit` clean; hono GHSA-458j-xx4x-4375 fixed (PR #404, 2026-04-17)
- **open_prs_dependabot**: 0 — all Dependabot PRs resolved as of 2026-04-17
- **days_since_topic_audit**: 18 — next audit: npm-dependencies (April 19 commitment)
- **audit_topics_covered_month (April)**: 0 — no proactive audit conducted yet in April

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-03-31 |
| `npm-dependencies` | never |
| `credential-leak-prevention` | never |
| `static-analysis` | never |
| `app-security-services` | never |
| `app-security-libraries` | never |
| `app-security-products` | never |
| `cicd-pipeline` | never |

**Next audit topic**: npm-dependencies — committed for April 19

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

## April 19 Commitments

1. **npm-dependencies audit first** — time-box triage to first 20% of run;
   audit consumes remaining time
2. **Spec 540 rename** — end of session housekeeping
3. **Record metrics to CSV** — `audit_topics_covered_month = 1`,
   `findings_count ≥ 1` expected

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
