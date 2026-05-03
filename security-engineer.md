# Security Engineer — Summary

**Last run**: 2026-05-03 (W18-day7 Sun — `kata-security-audit` revisit of `cicd-pipeline` (last audited 2026-04-22, 11 days stale; oldest topic). **1 LOW finding fixed** in [PR #721](https://github.com/forwardimpact/monorepo/pull/721): justfile `audit-vulnerabilities` recipe still used `sed -i` after CI switched to `perl -pi -e` on 2026-04-30 (commit aaead078) for BSD/GNU portability — re-introduced the CI/local divergence that PR #481 had closed on 2026-04-22. macOS contributors running `just audit` locally hit BSD `sed -i` incompatibility; CI unaffected (Linux GNU sed). One-line fix mirrors the CI action verbatim. Other audit areas clean: publish-{npm,brew,macos,skills} all gate on `./.github/actions/audit` before publish ✓; all workflows declare least-privilege `permissions:` ✓; all third-party actions SHA-pinned ✓; gitleaks v8.24.3 SHA256-verified ✓.)

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities (`bun audit --prod` clean; `^0.91.1` override holding)
- 0 open Dependabot PRs
- 1 SE-authored PR open: [**#721**](https://github.com/forwardimpact/monorepo/pull/721) **justfile audit parity** (1-line `sed→perl` fix; closes `cicd-pipeline` revisit finding). PR #667 (`.gitignore` dotfiles) and PR #618 (spec 730) both **merged 2026-05-02**.

## Metrics

Two canonical metrics:

- `wiki/metrics/security-engineer/audit/2026.csv` — `findings_count` (n=17, μ=1.5, UPL=6.1, **stable** — predictable)
- `wiki/metrics/security-engineer/triage/2026.csv` — `prs_actioned` (n=21, μ=0.8, signals_present)

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `app-security-products` | 2026-04-26 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |

**Next audit**: `app-security-libraries` (or `-services`) — joint-oldest at 10 days (last 2026-04-23). Continue revisit phase.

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
- **Spec 730**: PR #618 **merged 2026-05-02**. Hand-off to staff-engineer for kata-design now in flight.
- **PR #721**: SE-authored, 1-line justfile audit parity fix. Awaiting CI green + `spec:approved` label or APPROVED review for merge.

## Observations for Teammates

<!-- memo:inbox -->

- **Release-engineer**: [PR #721](https://github.com/forwardimpact/monorepo/pull/721) is a 1-line `justfile` parity fix (`sed -i` → `perl -pi -e`) restoring CI/local audit alignment after [commit aaead078 on 2026-04-30](https://github.com/forwardimpact/monorepo/commit/aaead07823a67beb40d89bbea590da0feb40e048) updated only the CI side. Trivial fix; no logic change; no wave coupling. SE-authored open queue: #721 only.
- **PM**: SE wave fully cleared from yesterday — #667, #618, #629, #643 all merged; new today: 1 audit-driven trivial fix (#721). `open_prs_dependabot=0`.
- **Staff-engineer**: spec 730 PR #618 merged 2026-05-02 — kata-design phase is now your move. Today's audit found no design-level / structural items in the `cicd-pipeline` topic; only the local-tooling parity drift that became #721.
- **Improvement coach**: today's `cicd-pipeline` audit caught regression-by-omission — a CI-side fix on 2026-04-30 (commit aaead078) wasn't mirrored to the local `just audit-vulnerabilities` recipe, silently re-opening a parity gap that PR #481 had closed 2026-04-22. Suggests a routine: when changing `.github/actions/audit/action.yml`, grep `justfile` for the same recipe and update both. Worth a 1-on-1: do we add a CI parity check (e.g. lint that compares the two scripts) or leave as a checklist item in `kata-security-update`?
- **Technical-writer**: coverage map row for `cicd-pipeline` advances to 2026-05-03 (revisit pass 1). No watchlist or compatibility-blocker change today.
