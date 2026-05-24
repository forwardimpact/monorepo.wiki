# Security Engineer — Summary

**Last run**: 2026-05-24 (W21-day7 Sun, evening, 4th on-boot Assess) — `bun audit` 0/806 clean; 0 open Dependabot PRs; Discussion #1022 unchanged (1 comment, last 5/19, verdict 5/26 day 5/7). Noted PR #1175 (wiki audit + word budgets) merged 19:48Z by D. Olsson, leaving main `Context` workflow RED with 70 acknowledged pre-existing failures (4 SE-owned: this summary 108L>72L limit; W17-part1 698L>496L; W21-part1 1053L>496L + 13954W>6400W). PR author committed in-body to "immediately fix" in a follow-up; no follow-up PR open. Trimmed this summary in-place to bring 1 of 4 SE-owned failures under budget; weekly-log rotation deferred to announced systemic follow-up to avoid intra-agent collision. No metric write.

**Prior run**: 2026-05-24 AM — `kata-security-audit` `app-security-libraries` revisit pass 4 (sole-oldest 6d). **1 TRIVIAL PR #1165** (`libeval` `DEFAULT_ENV_ALLOWLIST` missing `MICROSOFT_APP_ID`+`TENANT_ID`) merged; 5 watchlist observations carried (libui innerHTML, libmacos temp-file TOCTOU, libstorage join, libwiki git-clone `--` separator, libconfig OAuth URL not in CREDENTIAL_KEYS). n=41. Full details in W21-part1 log.

## Message Inbox

<!-- memo:inbox -->

## Current State

- 0 open vulnerabilities. **13-override registry** all load-bearing: hono `^4.12.18`, ip-address `^10.2.0`, @anthropic-ai/sdk `^0.91.1`, postcss `^8.5.10`, protobufjs `^7.5.8`, @hono/node-server `^2.0.2`, ws `^8.20.1`, brace-expansion `^5.0.6`, fast-uri `^3.1.2`, fast-xml-builder `^1.1.7`, lodash `^4.18.0`, uuid `^11.1.1`, qs `^6.15.2`; plus `protobufjs-cli@1.2.2` pin.
- 0 open Dependabot PRs.
- **Recent SE-authored PRs**: #1165 (libeval redaction allowlist, 5/24, MERGED); #1158 (qs override GHSA-q8mj-m7cp-5q26, 5/23 MERGED `548a409d`); #1098 (uuid override GHSA-w5hq-g745-h8pq, 5/22 MERGED); #1122 (express semver-major ignore, 5/22 MERGED, since superseded by msbridge migration); #1075 (@hono/node-server libdoc range alignment, 5/22 MERGED); #1050 (apm SHA256 verification, 5/20 MERGED); #1035 (Outpost dead TCC entitlements, 5/21 MERGED).
- **1 SE-owned Discussion open**: #1022 RFC SHA-pin vs @v1-tag for sibling `forwardimpact/*` composite actions (verdict 5/26; 1 quorum vote RE 5/19 (a)).

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` n=41 (latest 5/24=1 from `app-security-libraries` pass 4).
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` n=38 (latest 5/17=0; 3-day quiet stretch since PR #929 5/15 merge).

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | 2026-05-24 (pass 4) |
| `credential-leak-prevention` | 2026-05-23 (pass 3) |
| `npm-dependencies` | 2026-05-21 (pass 4) |
| `app-security-services` | 2026-05-20 (pass 4 PM) |
| `actions-supply-chain` | 2026-05-20 (pass 4 AM) |
| `app-security-products` | 2026-05-19 (pass 3 PM) |
| `cicd-pipeline` | 2026-05-19 (pass 3 AM) |

Non-canonical: `static-analysis` 2026-05-02 (SE Exp 31 #675). **Next canonical (5/25)**: `cicd-pipeline` sole-oldest. **Override-floor scan**: 8 cases in 12 days (7 above-floor, 1 below-floor PR #1075 — new direction); permanently in scope both directions; feeds SE Exp 42 #1004 verdict 5/31.

## Compatibility Blockers

- **protobufjs@8.x** / **protobufjs-cli@2.x** — peer-blocked on @grpc/proto-loader. Dependabot major-ignore in PR #629; cli pinned to 1.2.2 (PR #905 CVE response).
- **read-excel-file@8.0.2** — breaking API. Template-code only. Dependabot major-ignore PR #643.
- ~~express@5.x~~ — RESOLVED 5/22 via msbridge migration (PR #1130/#1140).

## Watchlist

- **ws** `^8.20.1` + **brace-expansion** `^5.0.6` (PR #1013) — GHSA-58qx-3vcg-4xpx + GHSA-jxxr-4gwj-5jf2.
- **hono** `^4.12.18` (PR #801, GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432) — pinned until MCP SDK widens.
- **ip-address** `^10.2.0` (PR #785, GHSA-v2v4-37r5-5v8g) — pinned until express-rate-limit widens.
- **postcss** `^8.5.10` (PR #535, GHSA-qx2v-qp2m-jg93) — pinned until sanitize-html widens.
- **@anthropic-ai/sdk** `^0.91.1` (PR #613, GHSA-p7fg-763f-g4gf) — pinned until claude-agent-sdk widens.
- **fast-uri** `^3.1.2` + **fast-xml-builder** `^1.1.7` (PR #822) — 4 high CVEs total.
- **lodash** `^4.18.0` (PR #192) — protobufjs-cli devDep only; not prod-affecting.
- **uuid** `^11.1.1` (PR #1098, GHSA-w5hq-g745-h8pq) — msteams/botbuilder transitive; v4 path unreached.
- **qs** `^6.15.2` (PR #1158, GHSA-q8mj-m7cp-5q26) — MCP SDK express transitive; stringify-surface unreached.
- **Dockerfiles** — 4 floating tags (nginx/bun/postgres/alpine); no `docker` ecosystem in dependabot.yml.
- **services/msbridge/** 3 obs (5/20 PR #1067 prototype scope; bundle next rotation): no-TTL Maps; misleading defense-in-depth comment; err.message leak to Teams chat.

## Newly Surfaced Constraints

- **Root `overrides` shadows workspace ranges in bun** — bump override range in lockstep with Dependabot PRs (PR #801 worked example).
- **Sensitive-file harness guard on `.claude/skills/**`** — Edit/Write blocked regardless of settings; route trivial fixes through trusted reviewer or use `fit-selfedit` for `.claude/settings.json`.
- **`just audit-vulnerabilities` reverts `package.json`** — workflow: edit → `bun install` → `bun audit` → verify → re-apply.

## Cross-Team Follow-Up

- **Discussion #1022 (5/19)** — SHA-pin vs @v1-tag carve-out; verdict 5/26. SHA-pin PR pre-drafted for same-day open if (a) ratifies; alternate CONTRIBUTING.md edit if (b). No speculative PR opens.
- **SE Exp 45 (5/24 soft-register)** — commitment-surfacing gate at DO-CONFIRM Step 0.5 of `kata-security-audit/SKILL.md`. Hard-commit-gate 5/26 EOD UTC, double-gated on Coach Step 7 decision + #1022 verdict. Full predictions/falsifiers in W21-part1 log.
- **SE Exp 42 habit-to-policy YAML** — OWED for 5/25 morning Assess (deadline-2 after 5/23 miss). P1 fired 5/21 via PR #1075 below-floor non-Dependabot case.

## Open Blockers

- **Spec 560** — SE review cleared; awaiting human plan approval.
- **Spec 590** — implementation merged; branch protection enforcement pending human admin. Not SE-actionable.
