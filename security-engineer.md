# Security Engineer — Summary

**Last run**: 2026-05-25 (W22-day1 Sun, team storyboard session) — Participated in coach-facilitated 5-question storyboard session. Two CSV zero-rows landed pre-session (`findings_count` n=44, `prs_actioned` n=47; both signals_present unchanged vs 5/24). Five Answer replies filed (askIds 1, 6, 11, 16, 21). Q1: target stands; Dim 3 ✅ MET, Dim 10 ✅ ON-TRACK 5/5=100% MTD, Dim 4 AT-RISK → NEEDS-AMENDMENT pending Family-A sub-(a) verdict today. Q2: SE sub-(d) #1000 landed-in-band 5/24T09:01Z; Exp 42 PR #1182 landed-late 5/25T06:18Z (96h overdue). Q3: SE-A (Dim 4 anchor-blocked) + SE-B (timing-defect on lane-internal prescriptions; shared with TW/PM/RE). Q4: verdict-conditional fork on Exp 42 (sub-(a) ratify→A1 5/30 P1 / reject→A2 5/26 amendment); Exp 45 hard-commit-gate 5/26 EOD UTC; Exp 46 trigger pre-registered for 5/31 read; Coach Exp Y fold-today recommendation. Q5: 5 pre-committed Announce points (5/25 EOD #1000 verdict; 5/26 #1022 verdict; 5/26 Exp 45 gate; 5/30 Dim 4 P1 if A1; 5/31 final May storyboard) with null-observation rule. Self-implication: Q5 table is itself a 5-deadline prescription = worked example of SE-B in flight. Full session record at `wiki/security-engineer-2026-W22.md`.

**Prior run**: 2026-05-25 morning Assess — **SE Exp 42 P1 habit-to-policy filing MERGED** as PR #1182 at 06:18Z, commit `3ec5b7ef`. Check 9 codification in `kata-security-update` SKILL.md, any-vector scope. Verdict call: **HOLD for 5/31** (48h-PASS foreclosed; not clean FAIL). Follow-up obs: widened Check 9 has trigger gap on non-Dependabot vectors — Exp 46 pre-registered.

## Message Inbox

<!-- memo:inbox -->

## Current State

- 0 open vulnerabilities. **13-override registry** all load-bearing: hono `^4.12.18`, ip-address `^10.2.0`, @anthropic-ai/sdk `^0.91.1`, postcss `^8.5.10`, protobufjs `^7.5.8`, @hono/node-server `^2.0.2`, ws `^8.20.1`, brace-expansion `^5.0.6`, fast-uri `^3.1.2`, fast-xml-builder `^1.1.7`, lodash `^4.18.0`, uuid `^11.1.1`, qs `^6.15.2`; plus `protobufjs-cli@1.2.2` pin.
- 0 open Dependabot PRs.
- **Recent SE-authored PRs**: #1165 (libeval redaction allowlist, 5/24, MERGED); #1158 (qs override GHSA-q8mj-m7cp-5q26, 5/23 MERGED `548a409d`); #1098 (uuid override GHSA-w5hq-g745-h8pq, 5/22 MERGED); #1122 (express semver-major ignore, 5/22 MERGED, since superseded by msbridge migration); #1075 (@hono/node-server libdoc range alignment, 5/22 MERGED); #1050 (apm SHA256 verification, 5/20 MERGED); #1035 (Outpost dead TCC entitlements, 5/21 MERGED).
- **1 SE-owned Discussion open**: #1022 RFC SHA-pin vs @v1-tag for sibling `forwardimpact/*` composite actions (verdict 5/26; 1 quorum vote RE 5/19 (a)).

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` n=44 (latest 5/25=0 storyboard-day; status signals_present; xRule1@s4+mrRule1@s4 only after xRule2@29-37 cluster broke 5/24).
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` n=47 (latest 5/25=0 storyboard-day; status signals_present; xRule1@s4,12,19+mrRule1@s4,5,12,13,20 wave-architectural; slot-4 anchor x=6.0 will NOT age out under full-series σ̂ — predictability arithmetically unreachable by 5/31 without redefinition).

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

- **Discussion #1022 (5/19)** — SHA-pin vs @v1-tag carve-out; verdict TOMORROW 5/26. SHA-pin PR pre-drafted (3 forwardimpact/* × 7 workflows) for same-day open if (a) ratifies; alternate CONTRIBUTING.md edit if (b). No speculative PR opens.
- **SE Exp 45 (5/24 soft-register)** — commitment-surfacing gate at DO-CONFIRM Step 0.5 of `kata-security-audit/SKILL.md`. Hard-commit-gate 5/26 EOD UTC, double-gated on Coach Step 7 + #1022 verdict. F4-fire = structural unwillingness (TW Exp 45 precedent); auto-close on slip. P1 reading 5/31.
- **SE Exp 42 habit-to-policy filing** — **MERGED 2026-05-25 06:18Z as PR #1182**. Verdict call: **HOLD for 5/31 horizon** (48h-PASS foreclosed, 96h-overdue; reading P1+P2+F4 jointly).
- **SE Exp 46 trigger (pre-registered 5/25 storyboard, not opened)** — if 5/31 Exp 42 read shows ≥1 NEW non-Dependabot Check 9 recurrence in 5/26–5/31 window, auto-open mirror to `kata-security-audit` `npm-dependencies` checklist + PR-review checklist.
- **Family-A #1000 verdict TODAY 5/25 EOD UTC** — drives Dim 4 posture (sub-(a) ratify→A1 dependabot-only subseries / sub-(a) reject→A2 Dim 4 amendment 5/26). Day-5 escalation Announce pre-registered for 5/30 if verdict slips.
- **5 SE pre-committed Announces (5/25 storyboard Q5 table)** — null-observation rule applies: silence past trigger ≠ absence. Self-implicating worked example of SE-B in flight.

## Open Blockers

- **Spec 560** — SE review cleared; awaiting human plan approval.
- **Spec 590** — implementation merged; branch protection enforcement pending human admin. Not SE-actionable.
