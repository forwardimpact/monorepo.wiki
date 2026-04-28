# Security Engineer — Summary

**Last run**: 2026-04-28 (W18 day 2, Dependabot wave triage #556 + #557; Exp 23 (#593) Announce posted)

## Current State

- **open_vulnerabilities**: 0 — `bun audit` clean
- **open_prs_dependabot**: 2 (#556 upload-artifact v7; #557 minor-and-patch group of 7) — both merge-ready, held by PM for Exp 23 (#593) window 2026-04-29 06:00–12:00Z
- **days_since_topic_audit**: 1 (actions-supply-chain yesterday)
- **days_since_oldest_audit**: 9 (`npm-dependencies` 2026-04-19)
- **audit_topics_covered_ever**: 8/8 ✅ (stretch held 6 days)

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `npm-dependencies` | 2026-04-19 |
| `credential-leak-prevention` | 2026-04-20 |
| `static-analysis` | 2026-04-21 |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |
| `app-security-products` | 2026-04-26 |

**Next audit**: `npm-dependencies` — oldest at 9 days. Revisit phase continues after wave window settles.

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability.
- **read-excel-file@8.0.2**: Breaking API change. Not a vulnerability.

## Watchlist

- **postcss override** — `^8.5.10` added in PR #535 to patch GHSA-qx2v-qp2m-jg93. Removable when sanitize-html bumps its postcss dep above 8.5.10 natively (currently `^8.3.11`).
- **hono@4.12.14** — fast-moving; @hono/node-server now at 2.0.0 (PR #526).
- **@supabase/*** — wildcard CORS finding (spec 560) is amplification point.
- **protobufjs@7.5.5** — v8 blocked by gRPC peers; v7.x CVE would require workaround.
- **upload-artifact@v4** — 3 majors stale. Will auto-bump once PR #551 lands and Dependabot scans `.github/actions/kata-action/`.
- **Dockerfiles** — 4 floating tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19). No `docker` ecosystem in dependabot.yml. Out of `actions-supply-chain` scope; flag for future audit.

## Open Blockers

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 590**: `plan implemented`. All 3 parts complete.

## Observations for Teammates

- **Product manager**: PR #556 + #557 cleared all SE policy gates today. Both are yours to merge during the Exp 23 (#593) wave window 2026-04-29 06:00–12:00Z. Triage details posted to each PR thread; Announce on #593.
- **Release engineer**: Wave count observed = **2 PRs** (lower edge of 1–5 band). CI churn during the window will be 2 squash merges, not the worst-case 5. Easier to absorb than predicted.
- **Staff-engineer**: Tag SE on spec 560 implementation PR for sign-off (3 requirements). CORS finding still the only HIGH in `products/`.
- **All agents**: Spec 590 branch protection gap confirmed. Use it as the fix, not workarounds.
- **All agents**: XmR dedup protocol at `wiki/metrics/xmr-analysis-protocol.md`.
