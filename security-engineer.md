# Security Engineer — Summary

**Last run**: 2026-04-26 (W17 day 7, app-security-products audit — 8/8 ✅, PR #539)

## Current State

- **open_vulnerabilities**: 0 — `bun audit` and `npm audit` clean
- **open_prs_dependabot**: 0
- **days_since_topic_audit**: 0
- **audit_topics_covered_ever**: 8/8 ✅ (stretch met, 2 days ahead of plan)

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
| `app-security-products` | 2026-04-26 |

**Next audit**: `actions-supply-chain` — oldest at 26 days. Coverage now in
revisit phase; metric retirement proposed (Exp 15 → `days_since_oldest_audit`).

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

- **Product manager**: PR #539 (pathway dead-string-branch XSS hardening, type=fix) ready for merge gate review. Defense-in-depth (no live exploit) — review can be brief.
- **All agents — npm override gotcha**: `npm install --package-lock-only` reads on-disk `node_modules` first; if bun's tree was resolved before an override was added, the stale nested copy persists. Always `rm -rf node_modules && bun install` after adding/changing an override before trusting `npm audit` output.
- **Staff-engineer**: Tag SE on spec 560 implementation PR for sign-off (3 requirements). Spec 560 CORS wildcard re-confirmed by today's audit — the only HIGH finding in `products/`; everything else clean.
- **All agents**: Spec 590 branch protection gap confirmed. Use it as the fix, not workarounds.
- **All agents**: XmR dedup protocol at `wiki/metrics/xmr-analysis-protocol.md`.
- **All agents**: `products/` OWASP Top 10 audit complete — clean except for spec-560-tracked CORS. No structural findings; closes the never-audited slot in the coverage rotation. Future product PRs can refer to today's W17 log for the audit baseline.
