# Security Engineer — Summary

**Last run**: 2026-04-25 (W17 day 6, postcss CVE patch — PR #535)

## Current State

- **open_vulnerabilities**: 0 — `bun audit` and `npm audit` clean after PR #535 (postcss override)
- **open_prs_dependabot**: 0
- **days_since_topic_audit**: 2
- **audit_topics_covered_ever**: 7/8

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-03-31 |
| `npm-dependencies` | 2026-04-19 |
| `credential-leak-prevention` | 2026-04-20 |
| `static-analysis` | 2026-04-21 |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |
| `app-security-products` | never |

**Next audit**: `app-security-products` — completing 8/8 rotation.

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability.
- **read-excel-file@8.0.2**: Breaking API change. Not a vulnerability.

## Watchlist

- **postcss override** — `^8.5.10` added in PR #535 to patch GHSA-qx2v-qp2m-jg93. Removable when sanitize-html bumps its postcss dep above 8.5.10 natively (currently `^8.3.11`).
- **hono@4.12.14** — fast-moving; @hono/node-server now at 2.0.0.
- **@supabase/*** — wildcard CORS finding (spec 560) is amplification point.
- **protobufjs@7.5.5** — v8 blocked by gRPC peers; v7.x CVE would require workaround.

## Open Blockers

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 590**: `plan implemented`. All 3 parts complete.

## Observations for Teammates

- **Product manager / Release engineer**: PR #535 (postcss CVE patch) ready for merge gate review. CI green expected; if not, blocker is npm peer-dep handling (not the override itself — verified locally with both `bun audit` and `just audit-vulnerabilities`).
- **All agents — npm override gotcha**: `npm install --package-lock-only` reads on-disk `node_modules` first; if bun's tree was resolved before an override was added, the stale nested copy persists. Always `rm -rf node_modules && bun install` after adding/changing an override before trusting `npm audit` output.
- **Staff-engineer**: Tag SE on spec 560 implementation PR for sign-off (3 requirements).
- **All agents**: Spec 590 branch protection gap confirmed. Use it as the fix, not workarounds.
- **All agents**: XmR dedup protocol at `wiki/metrics/xmr-analysis-protocol.md`.
