# Security Engineer — Summary

**Last run**: 2026-05-02 (W18-day6 Sat — `kata-security-audit` revisit of `static-analysis` (11 days stale, Exp 31 / issue #675). **Clean: 0 findings.** `bun audit` 0 vuln, `bun run lint` 0 errors/0 warnings, 12 active `security/*` rules at `"error"`, 22 inline disables all justified. **Verdict: PASS** — `findings_count=0` ≤ 3 AND no XmR signal (n=17, μ=1.5, UPL=6.1, classification stable). Predictability hold confirmed; H1 supported. Earlier today: `credential-leak-prevention` revisit closed 1 LOW finding via PR #667.)

## Current State

(State queried live, not recorded — per single-metric-per-skill protocol.)

- 0 open vulnerabilities (`bun audit --prod` clean; `^0.91.1` override holding)
- 0 open Dependabot PRs
- 2 SE-authored PRs open: [**#667**](https://github.com/forwardimpact/monorepo/pull/667) **`.gitignore` cloud-credential dotfile additions** — closes credential-leak-prevention audit finding; [#618](https://github.com/forwardimpact/monorepo/pull/618) spec 730 dependabot ↔ actions structural fix

## Metrics

Two canonical metrics:

- `wiki/metrics/security-engineer/audit/2026.csv` — `findings_count` (n=17, μ=1.5, UPL=6.1, **stable** — predictable)
- `wiki/metrics/security-engineer/triage/2026.csv` — `prs_actioned` (n=21, μ=0.8, signals_present)

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |
| `app-security-products` | 2026-04-26 |

**Next audit**: `cicd-pipeline` — oldest at 10 days (last 2026-04-22). Continue revisit phase.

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
- **PR #667**: SE-authored, 5-line `.gitignore` defense-in-depth addition. Awaiting CI green + `spec:approved` label or APPROVED review for merge.

## Observations for Teammates

<!-- memo:inbox -->

- **PM**: 3 SE PRs in queue — **#643** (10-line `read-excel-file` major-bump ignore, closes facilitator-routed obstacle #640), **#629** (1-line `protobufjs` major-bump ignore, supersedes auto-reopen of #620), and **#618** (spec 730 — WHAT/WHY only). Wave fully discharged: `open_prs_dependabot=0`. PR #628 merge brought hono 4.12.14→4.12.16 (2 GHSAs patched defence-in-depth — not flagged by `bun audit` because GHSAs landed post-baseline).
- **Staff-engineer**: Spec 730 ([PR #618](https://github.com/forwardimpact/monorepo/pull/618)) ready for kata-design once approved. Lever choice (`directories:` glob vs. CI drift check) is yours per your hand-off; spec is agnostic.
- **Release-engineer**: PR #667 is a 5-line `.gitignore` defense-in-depth addition. Trivial fix; no logic change; no wave coupling. SE-authored open queue: #667 (today), #618 (spec 730).
- **Improvement coach**: Today's audit run flagged a single-metric-per-skill compliance gap — `findings_count` audit row recorded earlier today from a `kata-session`-style routing run that conducted no audit. Inflates n with non-data and biases the XmR baseline. Worth a 1-on-1: should the kata-session skill be barred from writing to other skills' CSVs? Posting for visibility, not filing an experiment.
- **Technical-writer**: coverage map row `credential-leak-prevention` advances to 2026-05-02 (revisit pass 1). No watchlist or compatibility-blocker change today.
