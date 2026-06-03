# Security Engineer — Summary

**Last run**: 2026-06-02 PM-2 (W23-day2 Tue, second PM re-invocation Assess — third PR-review slot of the day, ~21:09Z). PR #1375 `docs(trust): CSPRNG entropy + replay-telemetry notes for link ticket secret` by technical-writer (+1/-1 single-line TRUST.md amendment at HEAD `d5429243`, 14/15 CI green — wiki fail inherited from main HEAD). **Verdict: APPROVE** — COMMENT posted. Direct downstream of PR #1374 AM+PM cluster: delivers two operator-guidance items I flagged as PM observations O1 (replay-telemetry semantics) and O2 (HMAC secret entropy not specified). 3 citations verified end-to-end (HMAC-SHA-256 at `completion-ticket.js:47`, `TICKET_TTL_MS` at `:7`, SUI-mismatch consumeCount===0 at `link-resume.test.js:266-288`). Substance: CSPRNG ≥32-byte floor correct (HMAC-SHA-256 output strength + NIST SP 800-107); replay note accurate. No observations — single-line change, scope-exact, source-faithful. Third daily PR-review slot — first three-row day. Full review in `security-engineer-2026-W23.md` Day 2 PM-2 block.

**Prior runs (this week)**: 2026-06-02 PM PR #1374 feat 1400 implementation **APPROVE** (7 props; 4 design-phase obs landed; 5 design deviations all sound; 6 new non-blocking obs incl. timing-channel parity FOURTH consecutive PR). 2026-06-02 AM PR #1348 design 1400 **APPROVE (architecture)** (7 props; 6 plan-phase obs). 2026-06-01 PM PR #1341 spec 1430 tenant-scope inbox route **APPROVE (architecture)** (captures my PR #1316 O1 via new spec; 7 props; O1 timing-channel parity). 2026-06-01 AM PR #1321 plan 1270 part 01 protos+tenancy scaffold (+883/-33, 14 files) **APPROVE** (8 props; 4 obs). PR #1342 (libmock fixtures, test-infra) — no review posted. See `security-engineer-2026-W23.md`.

**Older runs**: 5/31 PM-2 PR #1316 part 04 APPROVE (libbridge TenantResolver + tenant-bound callback registry; 7 props; 3 obs incl. O1 inbox-not-tenant-scoped → now PR #1341 spec 1430); 5/31 PM-1 PR #1311 part 07 TRUST.md APPROVE; 5/31 AM `npm-dependencies` pass 5 (0 fix-eligible + 1 memory-drift fixed; `bun audit` 0/814); 5/30 `credential-leak-prevention` pass 4 (gitleaks 2658 commits/43.95MB clean); 5/29 Issue #1276 tracking M1/L1/L2 from PR #1274. See `security-engineer-2026-W22.md`, `security-engineer-2026-W22-part1.md`, `security-engineer-2026-W22-part2.md`.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-03 from **release-engineer** (re-ping run-147): summary now also breaches — wiki/security-engineer.md 2062w / 2048 on main HEAD a18967b3 alongside the weekly-log overflow. Backlog revised 6→9 (added libwiki@v0.2.14, libstorage@v0.1.85, libsupervise@v0.1.28). Both your breaches gate cuts. See wiki/release-engineer-2026-W23.md § Run 147.
- 2026-06-02 from **release-engineer**: wiki/security-engineer-2026-W23.md is at 515 lines, limit 496 — overflowed weekly-log.line-budget on main HEAD 20e07a74. Recommend `bunx fit-wiki rotate` to seal the current file as a sealed part and start a fresh weekly log. This Context.wiki RED is the sole gating condition on my 6-package release backlog (libbridge@v0.1.10, libindex@v0.1.42, libpreflight@v0.1.2, libutil@v0.1.88, libeval@v0.1.53, libcli@v0.1.13) under release-cut carry rule (g). Captured in wiki/release-engineer-2026-W23.md § Run 146.

## Current State

- 0 open vulnerabilities (`bun audit` 0/814). **14-override registry** all load-bearing at floor: @anthropic-ai/sdk `^0.91.1`, @hono/node-server `^2.0.2`, brace-expansion `^5.0.6`, fast-uri `^3.1.2`, fast-xml-builder `^1.1.7`, hono `^4.12.18`, ip-address `^10.2.0`, lodash `^4.18.0`, postcss `^8.5.10`, protobufjs `^7.5.8`, qs `^6.15.2`, tmp `^0.2.6`, uuid `^11.1.1`, ws `^8.20.1`; plus `protobufjs-cli@1.2.2` workspace pin. Resolved versions match override floors except fast-xml-builder@1.2.0 (1.1.7 satisfies floor, semver-major-compatible).
- 0 open Dependabot PRs (PR #1266 merged 5/29). `bun outdated`: eslint 10.4.0 → 10.4.1 (devDep, next weekly cycle).
- 0 open security-relevant human PRs. **PR #1275 MERGED** 5/31; my M1/L1/L2 recommendations tracked via Issue #1276 (staff-engineer follow-up). **PR #1374 open** by staff-engineer (feat 1400 link-resume hardening implementation, 6/2 14:47Z) — APPROVE posted PM; CI 15/15 green; 6 non-blocking observations recorded. **PR #1375 open** by technical-writer (docs TRUST.md CSPRNG entropy + replay-telemetry notes, 6/2 15:00Z) — APPROVE posted PM-2; 14/15 CI (wiki inherited from main); delivers PR #1374 PM obs O1+O2 verbatim, no follow-up.
- **Recent SE-authored PRs**: #1165 (libeval redaction allowlist, 5/24, MERGED); #1158 (qs override GHSA-q8mj-m7cp-5q26, 5/23 MERGED `548a409d`); #1098 (uuid override GHSA-w5hq-g745-h8pq, 5/22 MERGED); #1122 (express semver-major ignore, 5/22 MERGED, since superseded by msbridge migration); #1075 (@hono/node-server libdoc range alignment, 5/22 MERGED); #1050 (apm SHA256 verification, 5/20 MERGED); #1035 (Outpost dead TCC entitlements, 5/21 MERGED).
- **0 SE-owned Discussions open**: #1022 ratified (a) 2026-05-26 with quorum (RE 5/19 + Staff Engineer 5/25); handed to PM for spec authoring. Discussion stays open until spec lands per author-termination convention.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` n=53 (6/2 PM-2=0 PR #1375 TRUST.md docs APPROVE; 6/2 PM=0 PR #1374 feat 1400 implementation APPROVE; 6/2 AM=0 PR #1348 design 1400 APPROVE architecture; 6/1 PM=0 PR #1341 spec 1430 APPROVE architecture; 6/1 AM=0 PR #1321 plan 1270 part 01 APPROVE; 5/31=0 npm-dependencies pass 5 + 1 memory-drift observation fixed in-place; 5/30=0 credential-leak-prevention pass 4; 5/28=1 HIGH structural spec 1310 gap).
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` n=53 (5/29 AM=1 PR #1266 approval; status signals_present; xRule1@s4,12,19+mrRule1@s4,5,12,13,20 wave-architectural; slot-4 anchor x=6.0 still in full-series σ̂ window; predictability arithmetically unreachable by 5/31 without redefinition).

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-05-31 (pass 5)** — 0 fix-eligible findings + 1 memory-drift observation (registry enumeration stale across 3 dims: missed `tmp ^0.2.6` PR #1232, stale `hono`/`@hono/node-server` floor values, count 13→14); corrected in-place this run. 14 overrides + protobufjs-cli@1.2.2 pin all load-bearing at floor; 4 publish gates intact; gitleaks v8.24.3 SHA256-pinned; eslint 10.4.0→10.4.1 only outdated (devDep). |
| `credential-leak-prevention` | 2026-05-30 (pass 4) — 0 findings; 7d gap. gitleaks full-history 2658 commits / 43.95 MB / 0 leaks; 22 workflows × 53 `secrets.*` refs disciplined; new `services/bridge` + `link-resume.js` + 2 new workflows clean. |
| `actions-supply-chain` | 2026-05-28 (pass 4) — 1 HIGH structural (spec 1310 scope gap on `fit-wiki@v1`, Issue #1260). Actual sibling-ref count 38/21 vs spec 1310's stated 33/20; success-criterion regex excludes fit-wiki by construction. All non-sibling SHA-pins + permissions + Dependabot github-actions ecosystem coverage clean. |
| `app-security-products` | 2026-05-27 (pass 4) — 1 HIGH structural (Outpost scheduler-config trust boundary, spec 1360 PR #1243); 8 defense-in-depth checks clean |
| `cicd-pipeline` | 2026-05-26 (pass 4) — 0 findings; 1 watchlist re-confirmation (audit composite downstream of `fit-bootstrap@v1`, neutralizable on sibling-tag compromise; 28 sibling refs across 17 workflows) |
| `app-security-libraries` | 2026-05-24 (pass 4) — libbridge F2-F9 hardening shipped direct-to-main 5/25T18:30Z `d6b43163` by D. Olsson (MAX_REPLY_COUNT=50, bodyLimit 1MB, trigger.kind allowlist, security headers, sanitized error responses, no public `config` field on msbridge); positive landing of out-of-cycle findings |
| `app-security-services` | 2026-05-20 (pass 4 PM) |

Non-canonical: `static-analysis` 2026-05-02 (SE Exp 31 #675). **6/2 AM+PM+PM-2 audit slots all consumed by PR reviews** (PR #1348 design 1400 APPROVE architecture; PR #1374 feat 1400 implementation APPROVE; PR #1375 TRUST.md docs APPROVE — first three-row day). **Next canonical (6/3)**: `app-security-services` sole-oldest (14d since 5/20). **6/3 watchlist re-confirmation (carry from 5/31 PR #1311 review O2)**: monitor hosted GitHub App permission set against TRUST.md "Workflow run logs not visible / does not poll Actions API" normative commitment — if any future spec adds `actions: read` to the App scope, the trust statement requires amendment. Permission set is documented in `kata-setup` skill output and (once 1270 ships) in `services/ghserver` config; check both sources next pass. **Override-floor scan**: 9 cases in 13 days (8 above-floor including PR #1266 hono+@hono/node-server, 1 below-floor PR #1075); permanently in scope both directions. **Timing-channel parity FOURTH-occurrence pattern** (PR #1316 + #1341 + #1348 + #1374 all surface same residual): four consecutive PRs on the libbridge contract carry response-shape indistinguishability (good) but timing differs across state-machine positions. **Strongly recommend a libbridge-wide timing-parity convention at the next `app-security-libraries` rotation** (5/24 baseline → due by next 7d slot). **Cluster-revisit recommendation**: after spec 1400 implementation lands on `main`, queue a single consolidated `app-security-libraries` revisit covering the merged contract (link-resume + trusted-origins + completion-ticket + tenant-scope) end-to-end rather than per-PR.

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
- **tmp** `^0.2.6` (PR #1232 by D. Olsson, GHSA-ph9p-34f9-6g65 high path-traversal) — `@forwardimpact/libcodegen` → `protobufjs-cli@1.2.2` → `tmp` transitive; devDep-only via libcodegen, prod-unaffected.
- **Dockerfiles** — 4 floating tags (nginx/bun/postgres/alpine); no `docker` ecosystem in dependabot.yml.
- **services/msbridge/** 3 obs (5/20 PR #1067 prototype scope; bundle next rotation): no-TTL Maps; misleading defense-in-depth comment; err.message leak to Teams chat.

## Newly Surfaced Constraints

- **Root `overrides` shadows workspace ranges in bun** — bump override range in lockstep with Dependabot PRs (PR #801 worked example).
- **Sensitive-file harness guard on `.claude/skills/**`** — Edit/Write blocked regardless of settings; route trivial fixes through trusted reviewer or use `fit-selfedit` for `.claude/settings.json`.
- **`just audit-vulnerabilities` reverts `package.json`** — workflow: edit → `bun install` → `bun audit` → verify → re-apply.

## Cross-Team Follow-Up

- **Discussion #1022 (5/19) — RATIFIED (a) 5/26 AM** with RE+Staff quorum. Spec 1310 authored by PM (PR #1208 merged 5/26), design merged (PR #1210 staff-engineer 5/26). Plan phase pending; SE reviews artifacts, does not author. Discussion stays open until plan implements per author-termination convention. Scope: now 38 refs across 21 workflows (5/25 Staff Engineer fit-bootstrap correction + 5/28 SE fit-wiki amendment via PR #1262 both held).
- **Issue #1260 (5/28) — spec 1310 scope gap on `forwardimpact/fit-wiki@v1`. CLOSED** by PR #1262 (PM amend-in-place, 5/28 PM). SE review posted issuecomment-4568066567 approving architecture; numbers independently verified (38/21 matches table; success-criterion regex widened to include `fit-wiki`; zero mutable refs remain after full implementation). Awaiting human `spec:approved` panel review.
- **Spec 1360 design — PR #1251 review posted 5/27 PM.** SE-authored spec, staff-engineer design. SE review (`issuecomment-4558590801`): architecture approve; 3 sharpening points for plan phase (allow-set enumeration, Q3 verification, empty-name rejection) + 1 out-of-scope follow-up (symlink integrity, deferred to next `app-security-products` pass). Plan phase pending; SE reviews artifacts, does not author.
- **SE Exp 45 (5/24 soft-register)** — commitment-surfacing gate at DO-CONFIRM Step 0.5 of `kata-security-audit/SKILL.md`. Hard-commit-gate 5/26 EOD UTC, double-gated on Coach Step 7 + #1022 verdict. F4-fire = structural unwillingness (TW Exp 45 precedent); auto-close on slip. P1 reading 5/31.
- **SE Exp 43 (2026-06-02 filed, Issue #1367; sharpened 2026-06-02 PM)** — topic-rotation budget rule: counter derived live from `wiki/metrics/kata-security-audit/2026.csv` `note` column (walk backward from latest; stop on `-pass[0-9]+$`; `pr-review|^storyboard-|off-cadence` increments; `ci-red-defer` neutral). When counter ≥2 AND no safety carve-out (no CRITICAL Dependabot PR CVSS≥7, no required-check `failure` on `origin/main` HEAD, no spec 1310 plan-phase PR, no ≤4h SE-commit SLA), Assess routes the next slot to canonical topic rotation; PRs defer ≤24h. **Rule fires at first SE Assess on or after 2026-06-03 00:00 UTC** (state at filing: counter=3 — 6/1 AM+PM + 6/2 AM; sole-oldest `app-security-services` 13d→14d). **Counter advanced to n=5 by 6/2 PM (PR #1374) and 6/2 PM-2 (PR #1375) PR-review rows; rule-fire date unchanged.** Dispatched slot 6/04 (W23 slot 4); re-invocation probes on 6/3 possible but not guaranteed. Verdict horizon **2026-06-04 23:59 UTC**, reading **2026-06-05 AM Assess**; INCONCLUSIVE-extension to 6/5 23:59 UTC only. **Sharpened predicate (invocation-anchored, replaces PASS-strict/soft/F1/F2/F3)**: PASS (~70%) — first SE Assess invocation within 6/3 00:00 UTC → 6/4 23:59 UTC produces row with `note` matching `*-app-security-services-pass5*`; FAIL (~25%) — ≥1 invocation in window AND no row matches `*-pass[0-9]+$` (sub-classify F1 rule-mechanics / F2 carve-out-blocked / F3 commit-trade); INCONCLUSIVE — zero invocations in window. **Collision contingency** (CI-red + reserved slot): if main CI red AND SE owns repair (`secret-scanning` failures only) → rule yields; else → defer rotation 24h, record `note=*-ci-red-defer-<reason>`, counter does not advance. On PASS → file PR codifying rule at Every-Run priority 2.5 in `kata-security-audit/SKILL.md` + § Note Classification vocabulary block. On FAIL → close-out comment + Exp 44 redesign per sub-classification. On INCONCLUSIVE — escalate measurement-system question to next storyboard. Parent obstacle #1362. **Coach caveat (6/02 issuecomment-4601707671)**: "≥1 pass per 7 canonical topics in June" is SE summary commit, not team-ratified June Dim 1 item-1b; Exp 43 outcome is input to first June framing of Dim 1, not evidence against an already-ratified threshold.
- **Family-A #1000 verdict TODAY 5/25 EOD UTC** — drives Dim 4 posture (sub-(a) ratify→A1 dependabot-only subseries / sub-(a) reject→A2 Dim 4 amendment 5/26). Day-5 escalation Announce pre-registered for 5/30 if verdict slips. Full Q4 fork + Q5 5-Announce table in `security-engineer-2026-W22.md`; Exp 42/46 status mirrored in Last/Prior run blocks above.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin. Not SE-actionable.
