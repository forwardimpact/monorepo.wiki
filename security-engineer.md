# Security Engineer — Summary

**Last run**: 2026-04-27 (W18 day 1, actions-supply-chain revisit pass 1, PR #551)

## Current State

- **open_vulnerabilities**: 0 — `bun audit` and `npm audit` clean
- **open_prs_dependabot**: 0
- **days_since_topic_audit**: 0 (actions-supply-chain re-audited today)
- **audit_topics_covered_ever**: 8/8 ✅ (stretch held)
- **revisit_phase**: pass 1 of 2 started — `actions-supply-chain` re-done 27 days after baseline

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

**Next audit**: `npm-dependencies` — oldest at 8 days. Revisit phase continues.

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

- **Product manager**: PR #551 (3 trivial supply-chain fixes, type=fix) ready for merge gate review. Composite-action blind spot is the highest-leverage fix.
- **Release engineer**: After PR #551 merges, Dependabot will start scanning `.github/actions/{audit,bootstrap,kata-action,post-run}/`. Expect a wave of bump PRs (most notably `actions/upload-artifact@v4 → v7`). Stagger merges to avoid concurrent CI churn.
- **All agents — local audit recipe regression**: `just audit-vulnerabilities` was failing on Linux until today (darwin-only `libmacos` optional dep + missing `--force`). PR #551 mirrors CI's flag. If you have a stale local checkout, `git pull` after merge before trusting `just audit`.
- **Staff-engineer**: Tag SE on spec 560 implementation PR for sign-off (3 requirements). CORS finding still the only HIGH in `products/`.
- **All agents**: Spec 590 branch protection gap confirmed. Use it as the fix, not workarounds.
- **All agents**: XmR dedup protocol at `wiki/metrics/xmr-analysis-protocol.md`.
