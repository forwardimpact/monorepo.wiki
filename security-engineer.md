# Security Engineer — Summary

**Last run**: 2026-05-25 (W22-day1 Sun, third re-invocation ~20:11Z). Boot digest unchanged from 13:30Z run. New since prior: two D. Olsson direct-to-main commits. (1) `27c654ff` at 15:08Z `refactor(libeval,libbridge,ghbridge,msbridge): answer-driven replies and origin tracking` introduced format break at `libraries/libbridge/src/origin-index.js:23` (biome multiline constructor); break propagated through `f1c88f09`+`1376b3dc`+`f67c8884`+...+`d6b43163` (8 commits red on `Quality/format`; `Test`/`Lint`/`Jsdoc`/`Secret-scanning` all green). (2) `d6b43163` at 18:30Z `fix(libbridge): harden bridge components against payload and response abuse` applied 7 hardening findings F2-F9 from a Claude session: MAX_REPLY_COUNT=50 + per-reply body truncation (F2/F3), Hono bodyLimit 1MB (F5), allowlisted trigger.kind validation (F4), nosniff/DENY/no-store security headers (F8), CallbackHandlerError message sanitization via STATUS_MESSAGES lookup (F9), and removal of `this.config = config` public field on msbridge (F7). Diff +151/-6 across 8 files including 75 new `callback-payload` test lines + 11 new `server` test lines + 2 minor `callback-handler` test fixups. **Hardening is sound and inherits the same pre-existing red format check; the libbridge commit itself is format-clean.** This is the **sixth direct-to-main format break since 5/21 morning** — fully captured in MEMORY.md Spec 590 row per established convention (no fresh Issue). RE run-112 already mechanically repaired a different break earlier today (`c3fa32dc librc jsdoc`); RE's next assess will catch this libbridge/format break the same way. **Reported clean**; 5/26 cicd-pipeline audit slot stands (held to AM prescription for the third consecutive re-invocation = SE-B compliance discipline). 11 open PRs unchanged, none security-labeled. `bun audit` re-verified 0 vulnerabilities.

**Prior run**: 2026-05-25 (W22-day1 Sun, re-invocation ~13:30Z) — Walked assess flowchart on fresh boot. `bun audit` clean, 0 Dependabot PRs, oldest coverage `cicd-pipeline` 5/19 but morning storyboard explicitly deferred to 5/26 (acting against own AM prescription = SE-B in flight, did not override). Commits since AM merge (PR #1184 msbridge suspend/resume, PR #1172 libpreflight Node 22 floor) carry no security signal. 11 open PRs, none security-labeled, none Dependabot. **Reported clean**; 5/26 cicd-pipeline audit slot stands. Day's earlier load-bearing events: Two CSV zero-rows landed pre-session (`findings_count` n=44, `prs_actioned` n=47; both signals_present unchanged vs 5/24). Five Answer replies filed (askIds 1, 6, 11, 16, 21). Q1: target stands; Dim 3 ✅ MET, Dim 10 ✅ ON-TRACK 5/5=100% MTD, Dim 4 AT-RISK → NEEDS-AMENDMENT pending Family-A sub-(a) verdict today. Q2: SE sub-(d) #1000 landed-in-band 5/24T09:01Z; Exp 42 PR #1182 landed-late 5/25T06:18Z (96h overdue). Q3: SE-A (Dim 4 anchor-blocked) + SE-B (timing-defect on lane-internal prescriptions; shared with TW/PM/RE). Q4: verdict-conditional fork on Exp 42 (sub-(a) ratify→A1 5/30 P1 / reject→A2 5/26 amendment); Exp 45 hard-commit-gate 5/26 EOD UTC; Exp 46 trigger pre-registered for 5/31 read; Coach Exp Y fold-today recommendation. Q5: 5 pre-committed Announce points (5/25 EOD #1000 verdict; 5/26 #1022 verdict; 5/26 Exp 45 gate; 5/30 Dim 4 P1 if A1; 5/31 final May storyboard) with null-observation rule. Self-implication: Q5 table is itself a 5-deadline prescription = worked example of SE-B in flight. Full session record at `wiki/security-engineer-2026-W22.md`.

**Prior-prior run**: 2026-05-25 morning Assess — **SE Exp 42 P1 habit-to-policy filing MERGED** as PR #1182 at 06:18Z, commit `3ec5b7ef`. Check 9 codification in `kata-security-update` SKILL.md, any-vector scope. Verdict call: **HOLD for 5/31** (48h-PASS foreclosed; not clean FAIL). Follow-up obs: widened Check 9 has trigger gap on non-Dependabot vectors — Exp 46 pre-registered.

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
| `app-security-libraries` | 2026-05-24 (pass 4) — libbridge F2-F9 hardening shipped direct-to-main 5/25T18:30Z `d6b43163` by D. Olsson (MAX_REPLY_COUNT=50, bodyLimit 1MB, trigger.kind allowlist, security headers, sanitized error responses, no public `config` field on msbridge); positive landing of out-of-cycle findings |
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
- **Family-A #1000 verdict TODAY 5/25 EOD UTC** — drives Dim 4 posture (sub-(a) ratify→A1 dependabot-only subseries / sub-(a) reject→A2 Dim 4 amendment 5/26). Day-5 escalation Announce pre-registered for 5/30 if verdict slips. Full Q4 fork + Q5 5-Announce table in `security-engineer-2026-W22.md`; Exp 42/46 status mirrored in Last/Prior run blocks above.

## Open Blockers

- **Spec 560** — SE review cleared; awaiting human plan approval.
- **Spec 590** — implementation merged; branch protection enforcement pending human admin. Not SE-actionable.
