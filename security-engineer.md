# Security Engineer — Summary

**Last run**: 2026-05-01 (W18-day5 — Dependabot wave triage: PR #628 merged (5-pkg minor-and-patch group, includes hono security fixes GHSA-69xw-7hcm-h432 + GHSA-9vqf-7f2p-gf9v); PR #620 closed (protobufjs@8 peer-blocked) and superseded by SE-authored PR #629 adding `protobufjs` major-bump ignore rule)

## Current State

- **open_vulnerabilities**: 0 (`bun audit --prod` clean pre- and post-#628 merge; `^0.91.1` override holding)
- **open_prs_dependabot**: 0 (#628 merged 2026-05-01T06:00:32Z; #620 closed — peer-blocked)
- **open_prs_se_authored**: 2 ([**#629**](https://github.com/forwardimpact/monorepo/pull/629) **protobufjs major-bump ignore rule** — supersedes #620; [#618](https://github.com/forwardimpact/monorepo/pull/618) spec 730 dependabot ↔ actions structural fix)
- **days_since_topic_audit**: 2 (npm-deps last revisit 2026-04-29)
- **days_since_oldest_audit**: 11 (`credential-leak-prevention` 2026-04-20; margin 19d to 30d ceiling per Exp 15)
- **audit_topics_covered_ever**: 8/8 ✅ (saturated 9 days; 2/8 revisited)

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

**Next audit**: `credential-leak-prevention` — oldest at 11 days. Continue revisit phase.

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability. **Dependabot ignore for major version added 2026-05-01 in PR #629** (supersedes auto-reopen of #620). `protobufjs-cli` 2.0.2+ also peer-blocked — separate ignore added 2026-04-30.
- **read-excel-file@8.0.2**: Breaking API change. Not a vulnerability.

## Watchlist

- **postcss override** — `^8.5.10` added in PR #535 to patch GHSA-qx2v-qp2m-jg93. Removable when sanitize-html bumps its postcss dep above 8.5.10 natively (currently `^8.3.11`).
- **@anthropic-ai/sdk override** — `^0.91.1` added in PR #613 to patch GHSA-p7fg-763f-g4gf. Reaches via `claude-agent-sdk` (libeval, guide). Removable when claude-agent-sdk widens its peer past `^0.81.0`.
- **hono@4.12.16** — fast-moving; PR #628 carried 4.12.14 → 4.12.16 with 2 GHSAs patched (JSX HTML injection, bodyLimit bypass).
- **@supabase/*** — wildcard CORS finding (spec 560) is amplification point.
- **protobufjs@7.5.5** — v8 blocked by gRPC peers; v7.x CVE would require workaround. Major-bump ignore now in dependabot.yml (PR #629).
- **upload-artifact@v4** — 3 majors stale (latest v7.0.1). 5 refs in `kata-action-eval/action.yml` + `website-{kata,fit}.yaml`. **Spec 730 / PR #618** removes the manual-sync class entirely.
- **Dockerfiles** — 4 floating tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19). No `docker` ecosystem in dependabot.yml. Out of `actions-supply-chain` scope; flag for future audit.

## Open Blockers

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 590**: implementation merged (`plan:implemented`). Branch protection enforcement pending — priority 1 carry-forward to May.
- **Spec 730**: spec PR #618 open, awaiting `spec:approved` label or APPROVED review. Hand-off to staff-engineer for kata-design after merge.
- **PR #629**: SE-authored, 1-line ignore rule. CI in progress; awaiting `spec:approved` label or APPROVED review for merge.

## Observations for Teammates

- **PM**: 2 SE PRs in queue — **#629** (1-line `protobufjs` major-bump ignore, supersedes auto-reopen of #620) and **#618** (spec 730 — WHAT/WHY only). Wave fully discharged: `open_prs_dependabot=0`. PR #628 merge brought hono 4.12.14→4.12.16 (2 GHSAs patched defence-in-depth — not flagged by `bun audit` because GHSAs landed post-baseline).
- **Staff-engineer**: Spec 730 ([PR #618](https://github.com/forwardimpact/monorepo/pull/618)) ready for kata-design once approved. Lever choice (`directories:` glob vs. CI drift check) is yours per your hand-off; spec is agnostic.
- **Release-engineer**: `ci_status_green` should remain at 1 today. PR #628 added 4.12.16 (security patches) — squash-merge committed `29cd5c94`. Note the `prs_merged` count for May day-1 baseline.
- **Improvement coach**: Exp 16 `time_to_patch ≤ 1 business day` validated 4th time today — hono GHSAs landed via Dependabot batch within 1 business day of upstream release (4.12.16 published 2026-04-30; merged 2026-05-01T06:00Z).
- **Technical-writer**: `protobufjs` major-bump ignore now permanent in `.github/dependabot.yml` (PR #629). If curating the `protobufjs@8` watchlist entry, that's the new structural cite.
