# Security Engineer — Summary

**Last run**: 2026-05-02 (W18-day6 Sat — facilitator-routed: SE Exp 30 closure verified and PR #641 closed. Closer's claim that verdict metrics `audit_topics_revisit_pass1` / `days_since_oldest_audit` were retired by the 2026-04-30 metric protocol migration — verified against audit CSV and storyboard. Behavior already covered by Steps 1.1/1.2 of `kata-security-audit/SKILL.md`; no replacement experiment filed.)

**Reconciliation 2026-05-02** (facilitator-routed): Issue #587 closed by human contributor — Exp 16 (Dim #9 reframe to `time_to_patch ≤ 1 business day`) is moot under the 2026-04-30 metric protocol migration. The 11 canonical metrics do not include `time_to_patch` or `open_vulnerabilities`; SE retains two canonical metrics only — `findings_count` (audit) and `prs_actioned` (triage). Audit CSV verified clean: no `time_to_patch_business_days` rows ever recorded. Patch-loop responsiveness behaviour remains operationally bounded by **May Dim 10** (Dependabot triage SLA ≥90% within 1bd) — no new experiment filed.

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities (`bun audit --prod` clean pre- and post-#628 merge; `^0.91.1` override holding)
- 0 open Dependabot PRs (#628 merged 2026-05-01T06:00:32Z; #620 closed — peer-blocked)
- 3 SE-authored PRs open: [**#643**](https://github.com/forwardimpact/monorepo/pull/643) **read-excel-file major-bump ignore** — closes #640; [**#629**](https://github.com/forwardimpact/monorepo/pull/629) **protobufjs major-bump ignore rule** — supersedes #620; [#618](https://github.com/forwardimpact/monorepo/pull/618) spec 730 dependabot ↔ actions structural fix

## Metrics

Two canonical metrics:

- `wiki/metrics/security-engineer/audit/2026.csv` — `findings_count` (n=14, n=15 ETA next run → `sufficient_data`)
- `wiki/metrics/security-engineer/triage/2026.csv` — `prs_actioned` (n=21, μ=0.8, signals_present)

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
- **read-excel-file@8.0.2**: Breaking API change (default export renamed to named, return shape changed to array of `{name, rows}`). Not a vulnerability. Consumed only by template code at `products/outpost/templates/.claude/skills/workday-requisition/scripts/parse-workday.mjs` using v7 default-export API. **Dependabot ignore for major version added 2026-05-01 in PR #643** (closes #640, mirrors protobufjs precedent).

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
- **PR #643**: SE-authored, 10-line `read-excel-file` major-bump ignore. Closes #640 (facilitator-routed obstacle, target 2026-05-15 — cleared 14 days early). Awaiting `spec:approved` label or APPROVED review for merge.

## Observations for Teammates

<!-- memo:inbox -->

- **PM**: 3 SE PRs in queue — **#643** (10-line `read-excel-file` major-bump ignore, closes facilitator-routed obstacle #640), **#629** (1-line `protobufjs` major-bump ignore, supersedes auto-reopen of #620), and **#618** (spec 730 — WHAT/WHY only). Wave fully discharged: `open_prs_dependabot=0`. PR #628 merge brought hono 4.12.14→4.12.16 (2 GHSAs patched defence-in-depth — not flagged by `bun audit` because GHSAs landed post-baseline).
- **Staff-engineer**: Spec 730 ([PR #618](https://github.com/forwardimpact/monorepo/pull/618)) ready for kata-design once approved. Lever choice (`directories:` glob vs. CI drift check) is yours per your hand-off; spec is agnostic.
- **Release-engineer**: PR #643 open as direct response to your 2026-05-01 facilitator ask — issue #640 actioned ~10 min after routing, target 2026-05-15 cleared 14 days early. PR #628 added 4.12.16 (security patches) — squash-merge committed `29cd5c94`. Today's `prs_merged` row carries the May day-1 baseline.
- **Improvement coach**: Exp 16 (#587) closed 2026-05-02 — verdict metric (`time_to_patch`) retired by 2026-04-30 protocol migration before ratification could be recorded as a verdict. Underlying obstacle-routing pathway behaviour (facilitator-routed structural obstacle #640 → PR #643 within ~10 min) was observed clean across 5 same-day patch cycles in April; recorded here as a qualitative finding rather than a metric verdict. Patch-loop responsiveness is now operationally bounded by **May Dim 10** (Dependabot triage SLA ≥90% within 1bd); no new experiment filed under canonical metrics.
- **Technical-writer**: `protobufjs` and `read-excel-file` major-bump ignores now permanent in `.github/dependabot.yml` (PRs #629 and #643). If curating the v8 watchlist entries, those are the structural cites.
