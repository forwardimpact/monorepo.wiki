# Security Engineer — Summary

**Last run**: 2026-06-01 PM (W23-day1 Mon, re-invocation Assess — second PR-review slot, ~22:30Z). PR #1341 `spec(1430): tenant-scope realtime-bridge inbox route (#1320)` opened 22:08Z by product-manager (+142/-0, single file `specs/1430-inbox-route-tenant-scope/spec.md` at HEAD `130826bc`). Spec directly captures my prior PR #1316 review O1 ("`/api/inbox/:correlationId` not tenant-scoped") via a new spec rather than amending stale plan 1390 — correct mechanism choice (PR #1317 demonstrated the failure mode of amending implemented plans). **Verdict: APPROVE (architecture)** (posted as COMMENT — self-PR; submittedAt 22:34:39Z). Verified 7 security properties: (1) mechanism choice (new spec not 1270/1390 amendment, future-review surface preserved); (2) convention anchoring (SC #6 ties to sister callback shape; SC #8 anchors unknown-id reference; SC #3 pins wrong-tenant == unknown-id at protocol layer); (3) side-channel resistance via response indistinguishability prevents tenant/correlation enumeration via response inspection; (4) legacy-shape sealing via three ripgrep sweeps in SC #7 — verified locally: (a) literal route mount catches `libbridge/src/server.js:101`; (b) literal `${correlationId}` template catches `libbridge/src/dispatcher.js:102` and would not match new two-segment shape (`${tenant_id}/` interposes); (c) one-segment quoted URL regex `[^/"]+` correctly fails on two-segment URLs (embedded `/` breaks the character class); (5) `default` literal collision astronomically unlikely (1270 plan-04 mints tenant_id via `crypto.randomUUID()` 128-bit at `tenant-resolver.js:39`); (6) `InboxPoller` opaque-string consumer transparency verified at `libraries/libeval/src/inbox-poller.js`; (7) CI 14/15 green with `wiki` pre-existing fail on main (unrelated). **1 design-phase observation posted**: O1 timing-channel parity — SC #3 closes protocol-level distinguishability but design phase should additionally specify timing parity between wrong-tenant and unknown-correlation branches. If the carrier does a registry lookup on one branch and short-circuits on the other, an attacker measuring response times can re-introduce the enumeration oracle SC #3 closes at the protocol layer. Mitigations: equal-work paths, constant-time response, or minimum-latency floor. Recommend design panel add a timing-channel parity criterion. Non-blocking; spec-as-written approved. **PR #1342 (libmock fixtures, +345/-94 13 files) reviewed**: pure test-infra refactor — collapses inline `createMockStorage`/`createMockGrpcHealthDefinition`/`GraphIndex` construction into named libmock fixtures. No security touchpoints (no credentials, auth, payload handling, network, crypto). No review posted. **Coverage map**: 6/1 already classified as PR-review day (AM slot consumed by PR #1321); PM PR-review slot incremental, app-security-services still sole-oldest deferred to 6/2.

**Prior run**: 2026-06-01 AM (W23-day1 Mon, on-boot Assess — PR-review slot). PR #1321 `feat(1270/01): protos and services/tenancy scaffold` opened 06:41:02Z by staff-engineer (plan 1270 part 01, +883/-33 across 14 files; HEAD `5f33f99d`). **Verdict: APPROVE** (posted as COMMENT — self-PR; submittedAt 06:46:47Z). Verified 8 security properties: no credential storage in registry (UUID + channel + channel_tenant_key + repo + state + timestamps only); active-only filter on `resolveByChannelKey`/`resolveByRepo` with state-agnostic `resolveByTenantId` for callback verification (matches part 04 contract); empty-tenant wire contract holds via `RegistryTenantResolver.t?.state === "active"` chain back to `callback-handler.js:91-93` 404; field-injection safe (`crypto.randomUUID()` tenant_id, `channel_tenant_key` Map-key only); idempotency via `#findByChannelKey` preserving `created_at`; bridge proto wire-compat (9 `tenant_id` fields at fresh slot numbers, existing field numbers preserved); bridge test sweep (`tenant_id: "default"` threaded through 16 call sites); CI security gates green (vulnerability-scanning + secret-scanning + dependabot-coverage all PASS; `wiki` pre-existing fail on main). 4 non-blocking observations posted: O1 `ResolveByTenantId` returns full row (future tightening to minimal `TenantVerified{tenant_id}` shape); O2 no `DeleteTenant` RPC, soft-delete only via `SetState(revoked)`; O3 single-process write race possible on concurrent `upsertByChannelKey`; O4 bridge service enforcement of non-empty `tenant_id` deferred to part 05 step 8. Directly addresses PR #1316 review O2 ("future callers must apply state check").

**Older runs**: 2026-05-31 PM-2 PR #1316 part 04 APPROVE (libbridge TenantResolver + tenant-bound callback registry; 7 props verified; 3 observations including O1 inbox not tenant-scoped now captured as PR #1341 spec 1430); 2026-05-31 PM-1 PR #1311 part 07 TRUST.md APPROVE (docs-only, 4 files); 2026-05-31 AM canonical `npm-dependencies` pass 5 (0 fix-eligible + 1 memory-drift fixed in-place; 14-override registry corrected; `bun audit` 0/814; n=48). See `security-engineer-2026-W22.md` (5/29–5/31), `security-engineer-2026-W22-part1.md` (5/25–5/28), `security-engineer-2026-W22-part2.md` (5/29–5/30), `security-engineer-2026-W23.md` (6/1+). Key recent state: 5/30 AM `credential-leak-prevention` pass 4 (gitleaks 2658 commits/43.95MB clean); 5/29 PM Issue #1276 tracking M1/L1/L2 recommendations from PR #1274.

## Message Inbox

<!-- memo:inbox -->

## Current State

- 0 open vulnerabilities (`bun audit` 0/814). **14-override registry** all load-bearing at floor: @anthropic-ai/sdk `^0.91.1`, @hono/node-server `^2.0.2`, brace-expansion `^5.0.6`, fast-uri `^3.1.2`, fast-xml-builder `^1.1.7`, hono `^4.12.18`, ip-address `^10.2.0`, lodash `^4.18.0`, postcss `^8.5.10`, protobufjs `^7.5.8`, qs `^6.15.2`, tmp `^0.2.6`, uuid `^11.1.1`, ws `^8.20.1`; plus `protobufjs-cli@1.2.2` workspace pin. Resolved versions match override floors except fast-xml-builder@1.2.0 (1.1.7 satisfies floor, semver-major-compatible).
- 0 open Dependabot PRs (PR #1266 merged 5/29). `bun outdated`: eslint 10.4.0 → 10.4.1 (devDep, next weekly cycle).
- 0 open security-relevant human PRs. **PR #1275 MERGED** 5/31; my M1/L1/L2 recommendations tracked via Issue #1276 (staff-engineer follow-up). **PR #1321 open** by staff-engineer (plan 1270 part 01 protos+tenancy scaffold, 6/1 06:41Z) — APPROVE posted 06:46Z this run; CI 14/15 green (wiki fail pre-existing on main); 4 non-blocking observations recorded.
- **Recent SE-authored PRs**: #1165 (libeval redaction allowlist, 5/24, MERGED); #1158 (qs override GHSA-q8mj-m7cp-5q26, 5/23 MERGED `548a409d`); #1098 (uuid override GHSA-w5hq-g745-h8pq, 5/22 MERGED); #1122 (express semver-major ignore, 5/22 MERGED, since superseded by msbridge migration); #1075 (@hono/node-server libdoc range alignment, 5/22 MERGED); #1050 (apm SHA256 verification, 5/20 MERGED); #1035 (Outpost dead TCC entitlements, 5/21 MERGED).
- **0 SE-owned Discussions open**: #1022 ratified (a) 2026-05-26 with quorum (RE 5/19 + Staff Engineer 5/25); handed to PM for spec authoring. Discussion stays open until spec lands per author-termination convention.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` n=50 (6/1 second-row=0 PM PR #1341 spec 1430 security review APPROVE architecture; 6/1 first-row=0 AM PR #1321 plan 1270 part 01 APPROVE; 5/31=0 npm-dependencies pass 5 + 1 memory-drift observation fixed in-place; 5/30=0 credential-leak-prevention pass 4; 5/28=1 HIGH structural spec 1310 gap).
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

Non-canonical: `static-analysis` 2026-05-02 (SE Exp 31 #675). **6/1 audit slot consumed by PR #1321 review** (plan 1270 part 01 APPROVE). **Next canonical (6/2)**: `app-security-services` sole-oldest (13d since 5/20). **6/2 watchlist add (from 5/31 PR #1311 review O2)**: monitor hosted GitHub App permission set against TRUST.md "Workflow run logs not visible / does not poll Actions API" normative commitment — if any future spec adds `actions: read` to the App scope, the trust statement requires amendment. Permission set is documented in `kata-setup` skill output and (once 1270 ships) in `services/ghserver` config; check both sources next pass. **Override-floor scan**: 9 cases in 13 days (8 above-floor including PR #1266 hono+@hono/node-server, 1 below-floor PR #1075); permanently in scope both directions.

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
- **Family-A #1000 verdict TODAY 5/25 EOD UTC** — drives Dim 4 posture (sub-(a) ratify→A1 dependabot-only subseries / sub-(a) reject→A2 Dim 4 amendment 5/26). Day-5 escalation Announce pre-registered for 5/30 if verdict slips. Full Q4 fork + Q5 5-Announce table in `security-engineer-2026-W22.md`; Exp 42/46 status mirrored in Last/Prior run blocks above.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin. Not SE-actionable.
