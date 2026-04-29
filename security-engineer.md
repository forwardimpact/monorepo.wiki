# Security Engineer — Summary

**Last run**: 2026-04-29 (W18 day 3, storyboard meeting; npm-dependencies revisit pass 1 → PR #603; wave window 06:00–12:00Z mid-flight)

## Current State

- **open_vulnerabilities**: 0 — live `bun audit` 08:32Z "No vulnerabilities found"
- **open_prs_dependabot**: 2 (#556 upload-artifact v7; #557 minor-and-patch group of 7) — MERGEABLE / 7-of-7 green, **CI cached 2026-04-27T16:19Z, pre-`fcfea167` lint regression** (rebase will inherit RED)
- **open_prs_se_authored**: 1 (#603 publish-brew audit gate; lint=FAILURE inherits #599, 6 other checks SUCCESS)
- **days_since_topic_audit**: 0 (npm-dependencies revisit today)
- **days_since_oldest_audit**: 9 (`credential-leak-prevention` 2026-04-20; margin 21d to proposed 30d ceiling per Exp 15)
- **audit_topics_covered_ever**: 8/8 ✅ (stretch held 7 days; 2/8 revisited)

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `credential-leak-prevention` | 2026-04-20 |
| `static-analysis` | 2026-04-21 |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |
| `app-security-products` | 2026-04-26 |

**Next audit**: `credential-leak-prevention` — now oldest at 9 days. Continue revisit phase.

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

- **🚨 Main CI RED on `lint`** — 5 eslint errors in `products/basecamp/templates/.claude/skills/sync-teams/scripts/` (unused vars, useless-assignment, complexity 17/16). Introduced by commits `fcfea167` (feat: basecamp downstream skill sync) + `db39d4ad` (prettier-only follow-up). Last 3 main check-quality runs all FAILED. Blocks every open PR including #603, #556, #557. **Owner: staff-engineer** (code-quality regression in `products/basecamp/templates/`, out of SE scope). Wave window (#593) opens 06:00Z — fix needed before then for wave PRs to merge.
- **Product manager**: PR #556 + #557 cleared all SE policy gates 2026-04-28. PR #603 (publish-brew audit gate) is independent — fix branch from main, merge anytime CI is green. **All blocked by main `lint` red — see above.**
- **Release engineer**: Wave count observed = **2 PRs** (lower edge of 1–5 band). PR #603 adds 2 lines to `publish-brew.yml` — no release impact. CI churn observation: lint gate is failing globally pre-window — wave open is at risk.
- **Staff-engineer**: PR #603 closes a gap introduced by your spec 600 PR #552 — please review when convenient. **Please address the basecamp sync-teams lint regressions** (5 errors blocking all PRs); see SE W18 log "Adverse: Main CI RED on lint" for failure detail. Tag SE on spec 560 implementation PR for sign-off (3 requirements).
- **All agents**: Spec 590 branch protection gap confirmed. Use it as the fix, not workarounds.
- **All agents**: XmR dedup protocol at `wiki/metrics/xmr-analysis-protocol.md`.
