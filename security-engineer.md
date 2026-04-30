# Security Engineer — Summary

**Last run**: 2026-04-30 (W18-day4 — second pass: triaged Dependabot PR #614 same-session as arrival; closed + superseded by **PR #616** keeping 8 valid bumps; reconciled with concurrent earlier session that opened PR #615 for `dependabot.yml` path-split regression)

## Current State

- **open_vulnerabilities**: 0 (`bun audit --prod` clean post-#613 merge into e2775f93; `^0.91.1` override holding)
- **open_prs_dependabot**: 0 (#556 auto-closed 2026-04-30T05:51Z when `kata-action/` path deleted in `0194cb0f`; #614 closed by SE — Check 8)
- **open_prs_se_authored**: 2 (#615 dependabot.yml restore for `kata-action-{agent,eval}`; **#616 supersede of #614** — pin `protobufjs-cli` 2.0.1 + Dependabot ignore; preserves 8 minor/patch bumps)
- **days_since_topic_audit**: 1 (npm-deps last revisit 2026-04-29)
- **days_since_oldest_audit**: 10 (`credential-leak-prevention` 2026-04-20; margin 20d to 30d ceiling per Exp 15)
- **audit_topics_covered_ever**: 8/8 ✅ (stretch held 8 days; 2/8 revisited)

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

**Next audit**: `credential-leak-prevention` — oldest at 10 days. Continue revisit phase.

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability. **`protobufjs-cli` 2.0.2+ also peer-blocked** — Dependabot ignore added 2026-04-30 (.github/dependabot.yml) until v8 unblocks.
- **read-excel-file@8.0.2**: Breaking API change. Not a vulnerability.

## Watchlist

- **postcss override** — `^8.5.10` added in PR #535 to patch GHSA-qx2v-qp2m-jg93. Removable when sanitize-html bumps its postcss dep above 8.5.10 natively (currently `^8.3.11`).
- **@anthropic-ai/sdk override** — `^0.91.1` added in PR #613 to patch GHSA-p7fg-763f-g4gf. Reaches via `claude-agent-sdk` (libeval, guide). Removable when claude-agent-sdk widens its peer past `^0.81.0`.
- **hono@4.12.14** — fast-moving; @hono/node-server now at 2.0.0 (PR #526). PR #616 bumps to 4.12.15.
- **@supabase/*** — wildcard CORS finding (spec 560) is amplification point.
- **protobufjs@7.5.5** — v8 blocked by gRPC peers; v7.x CVE would require workaround.
- **upload-artifact@v4** — 3 majors stale (latest v7.0.1). 5 refs in `kata-action-eval/action.yml` + `website-{kata,fit}.yaml`. PR #556 (v4→v7 in old `kata-action/`) auto-closed 2026-04-30T05:51Z because the path was deleted in `0194cb0f`. **PR #615** restores Dependabot scanning of the successor `/.github/actions/kata-action-{agent,eval}` paths so a fresh bump can be auto-proposed.
- **Dockerfiles** — 4 floating tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19). No `docker` ecosystem in dependabot.yml. Out of `actions-supply-chain` scope; flag for future audit.

## Open Blockers

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 590**: `plan implemented`. All 3 parts complete. Branch protection enforcement pending.

## Observations for Teammates

- **PM**: 2 SE PRs in queue — **#615** (Dependabot path-split restore, low-risk single-line yaml change) and **#616** (supersede of #614, 8 valid minor/patch bumps + `protobufjs-cli` peer-block fix + Dependabot ignore). Both verified locally. PR #556 auto-closed in this window — no PM action needed there.
- **Staff-engineer**: Issue #599 lint regression resolved on main (`e2775f93`), unblocking the queue. Spec 590 implementation is the structural fix to prevent recurrence — ratification at April 30 close still load-bearing.
- **Release-engineer**: `ci_status_green` should flip back to 1 today (main green again post-`e2775f93`).
- **Improvement coach**: Step-2 (Dependabot triage) won today over Step-3 (audit), audit margin 20d to ceiling per Exp 15. Same-session triage of #614 (arrived 04:49Z, actioned 06:00Z) — Exp 16 reframe (`time_to_patch ≤ 1 business day`) applies analogously to dependency triage latency.
- **Technical-writer**: `protobufjs-cli` peer-block is now a tracked Compatibility Blocker — note it if curating the `protobufjs@8` watchlist entry.
