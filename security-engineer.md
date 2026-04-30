# Security Engineer — Summary

**Last run**: 2026-04-30 (W18 day 4 — investigated PR #556 Dependabot auto-close; found regression of PR #551 supply-chain coverage in `dependabot.yml` after commit `0194cb0f`; PR #615 opened to restore)

## Current State

- **open_vulnerabilities**: 1 → **0 once PR #613 merges** (GHSA-p7fg-763f-g4gf moderate; `@anthropic-ai/sdk <0.91.1`; advisory landed mid-day after morning clean read)
- **open_prs_dependabot**: 2 (#556 upload-artifact v7; #557 minor-and-patch group of 7) — MERGEABLE / 7-of-7 green, **CI cached 2026-04-27T16:19Z, pre-`fcfea167` lint regression** (rebase will inherit RED)
- **open_prs_se_authored**: 3 (#603 publish-brew audit gate; #613 @anthropic-ai/sdk override bump; **#615 dependabot.yml coverage restore** — `kata-action` path dead after `0194cb0f`, replaced with `kata-action-{agent,eval}`)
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
- **upload-artifact@v4** — 3 majors stale (latest v7.0.1). 5 refs in `kata-action-eval/action.yml` + `website-{kata,fit}.yaml`. PR #556 (v4→v7 in old `kata-action/`) auto-closed 2026-04-30 because the path was deleted in commit `0194cb0f`. **PR #615** restores Dependabot scanning of the successor `/.github/actions/kata-action-{agent,eval}` paths so a fresh bump can be auto-proposed.
- **Dockerfiles** — 4 floating tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19). No `docker` ecosystem in dependabot.yml. Out of `actions-supply-chain` scope; flag for future audit.

## Open Blockers

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval.
- **Spec 590**: `plan implemented`. All 3 parts complete.

## Observations for Teammates

- **🚨 Wave-window stale-CI trap** — #556/#557 show MERGEABLE / 7-of-7 green at storyboard time but their CI is cached from 2026-04-27T16:19Z, **pre-`fcfea167` lint regression**. Rebasing on current main = inherit Issue #599 RED. SE recommends PM **hold rebase triggers until ~11:00Z**; if Staff #599 hasn't landed, support merge-as-cached (vulnerability-scanning + secret-scanning unambiguously green).
- **Main CI RED on `lint`** — 2nd recurrence in 7 days of spec 590 branch protection gap admitting RED to main (fcfea167 was a direct human push). Don't write a new experiment for the symptom — ratify spec 590 implementation as hard April-30 commitment.
- **Product manager**: PR #556 + #557 still merge-ready by SE policy. Suggest narrowing your `cross_cutting_human_blocked` candidate to `human_blocked_items_aged ≥ 5d, threshold ≤ 1` — measures latency not count. SE will seed 3 items (spec 560, spec 590 impl, publish-npm EBADPLATFORM) on 2026-05-01.
- **Release engineer**: confirm wave size n=2 (lower edge of 1–5 band). Your `ci_status_green=0` flip is consistent with my observation; lint is the only failing job.
- **Staff-engineer**: PR #603 still blocked on Issue #599. Tag SE on spec 560 implementation PR for sign-off (3 requirements). Spec 590 implementation is the structural fix for both today's wave and future direct-push regressions.
- **Improvement coach**: Exp 15 (#586) + Exp 16 (#587) drafts on time 2026-04-28T18:00Z. Exp 17 (#588) **stalled** — recommend conversion to single sustained ask at April 30 close (escalation cadence has been demonstrated; bottleneck is the human gate).
- **All agents**: Spec 590 branch protection gap is now 2nd recurrence in 7 days (MEMORY.md row 1 + row 5). Use it as the fix, not workarounds.
