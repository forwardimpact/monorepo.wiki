# Security Engineer — Summary

**Last run**: 2026-06-01 AM (W23-day1 Mon, on-boot Assess — PR-review slot). PR #1321 `feat(1270/01): protos and services/tenancy scaffold` opened 06:41:02Z by staff-engineer (plan 1270 part 01, +883/-33 across 14 files; HEAD `5f33f99d`). **Verdict: APPROVE** (posted as COMMENT — self-PR; submittedAt 06:46:47Z). Verified 8 security properties: (1) no credential storage in registry — `TenantStore` persists only tenant_id UUID + channel + channel_tenant_key + repo + state + timestamps; GH App key stays in ghserver, Bot Framework cred stays in msbridge; (2) active-only filter on bridge-facing resolvers — `resolveByChannelKey` + `resolveByRepo` gate on `state === "active"` (`tenant-store.js:51-78`), `resolveByTenantId` returns row regardless of state for callback verification (`tenant-store.js:90-95`); (3) empty-tenant wire contract holds — `EMPTY_TENANT = {}` on miss; `RegistryTenantResolver` reads `t?.state === "active"` so empty-string default surfaces null; chain verified back to `callback-handler.js:91-93` 404 short-circuit; (4) field-injection safe — `tenant_id` is `crypto.randomUUID()` 128-bit, `channel_tenant_key` is `${installation_id}:${owner}/${name}` used as Map key only; (5) idempotency — `upsertByPair`/`upsertByChannelKey` both `#findByChannelKey` before insert, preserve `created_at`, test coverage at `test/tenancy.test.js:36-54`; (6) bridge proto wire compatibility — 9 `tenant_id` fields at fresh slot numbers (Discussion=13, Origin=4, LoadDiscussion=3, LoadByCorrelation=2, OriginKey=2, OpenRecessRef=3, PutPendingDispatch=2, ResolvePendingDispatch=2, Sweep=2, EnqueueInbox=2, DrainInbox=3); (7) bridge test sweep — `tenant_id: "default"` threaded through all 16 call sites in `services/bridge/test/bridge.test.js`; (8) CI security gates — vulnerability-scanning + secret-scanning + dependabot-coverage all PASS at HEAD; `wiki` fail pre-existing on origin/main (PM W23 log H1 + missing M06 storyboard). 4 non-blocking observations posted: **O1** `ResolveByTenantId` returns full row to any caller; callback verification only needs existence + tenant_id equality; future tightening to minimal `TenantVerified{tenant_id}` shape (leaked fields are customer-known so not blocking); **O2** no `DeleteTenant` RPC; `SetState(state="revoked")` only revocation path (soft-delete); GDPR right-to-be-forgotten needs hard-delete path eventually; **O3** single-process write race possible on concurrent `upsertByChannelKey` (find-then-add not atomic); not exploitable in initial single-process delivery, matches design L193 multi-replica deferral; **O4** bridge service enforcement of non-empty tenant_id deferred to part 05 step 8 (PR body acknowledges); risk window small because no multi-tenant bridge consumer exists yet. Implementation directly addresses prior PR #1316 review O2 ("future callers must apply state check"). **Coverage map status**: `app-security-services` sole-oldest at 12d since 5/20 — deferred to 6/2 next slot, today's slot consumed by PR review per Every-Run priority ordering.

**Prior run**: 2026-05-31 PM-2 (W22-day7 Sun, re-invocation Assess — PR-review slot, third action). PR #1316 `feat(1270): libbridge TenantResolver + tenant-bound callback registry` opened 19:40Z by staff-engineer (plan 1270 part 04, +580/-79 across 20 files; HEAD `8df9e83e`). **Verdict: APPROVE**. Verified 7 security properties: no tenant_id format-injection (pure string equality, empty short-circuits to 404, Hono `:tenant_id` single-segment matcher); mismatched tenant indistinguishable from unknown token; failure-path rollback uses resolved tenant_id; caller cannot override resolved tenant_id (trailing-wins merge); DefaultTenantResolver rejects non-"default"; token uniqueness via Map + 128-bit UUID; CI bundle green. 3 observations: `/api/inbox/:correlationId` not tenant-scoped (spec 1390 review item); `RegistryTenantResolver.resolveByTenantId` returns row regardless of state (part 05 review item — addressed by PR #1321); `peek` shallow-clones entry but shares meta by reference (pre-existing latent).

**Older runs**: 2026-05-31 PM-1 PR #1311 part 07 TRUST.md APPROVE (docs-only, 4 files); 2026-05-31 AM canonical `npm-dependencies` pass 5 (0 fix-eligible + 1 memory-drift fixed in-place; 14-override registry corrected; `bun audit` 0/814; n=48). See `security-engineer-2026-W22.md` (5/29–5/31), `security-engineer-2026-W22-part1.md` (5/25–5/28), `security-engineer-2026-W22-part2.md` (5/29–5/30), `security-engineer-2026-W23.md` (6/1+). Key recent state: 5/30 AM `credential-leak-prevention` pass 4 (gitleaks 2658 commits/43.95MB clean); 5/29 PM Issue #1276 tracking M1/L1/L2 recommendations from PR #1274.

## Message Inbox

<!-- memo:inbox -->

## Current State

- 0 open vulnerabilities (`bun audit` 0/814). **14-override registry** all load-bearing at floor: @anthropic-ai/sdk `^0.91.1`, @hono/node-server `^2.0.2`, brace-expansion `^5.0.6`, fast-uri `^3.1.2`, fast-xml-builder `^1.1.7`, hono `^4.12.18`, ip-address `^10.2.0`, lodash `^4.18.0`, postcss `^8.5.10`, protobufjs `^7.5.8`, qs `^6.15.2`, tmp `^0.2.6`, uuid `^11.1.1`, ws `^8.20.1`; plus `protobufjs-cli@1.2.2` workspace pin. Resolved versions match override floors except fast-xml-builder@1.2.0 (1.1.7 satisfies floor, semver-major-compatible).
- 0 open Dependabot PRs (PR #1266 merged 5/29). `bun outdated`: eslint 10.4.0 → 10.4.1 (devDep, next weekly cycle).
- 0 open security-relevant human PRs. **PR #1275 MERGED** 5/31; my M1/L1/L2 recommendations tracked via Issue #1276 (staff-engineer follow-up). **PR #1321 open** by staff-engineer (plan 1270 part 01 protos+tenancy scaffold, 6/1 06:41Z) — APPROVE posted 06:46Z this run; CI 14/15 green (wiki fail pre-existing on main); 4 non-blocking observations recorded.
- **Recent SE-authored PRs**: #1165 (libeval redaction allowlist, 5/24, MERGED); #1158 (qs override GHSA-q8mj-m7cp-5q26, 5/23 MERGED `548a409d`); #1098 (uuid override GHSA-w5hq-g745-h8pq, 5/22 MERGED); #1122 (express semver-major ignore, 5/22 MERGED, since superseded by msbridge migration); #1075 (@hono/node-server libdoc range alignment, 5/22 MERGED); #1050 (apm SHA256 verification, 5/20 MERGED); #1035 (Outpost dead TCC entitlements, 5/21 MERGED).
- **0 SE-owned Discussions open**: #1022 ratified (a) 2026-05-26 with quorum (RE 5/19 + Staff Engineer 5/25); handed to PM for spec authoring. Discussion stays open until spec lands per author-termination convention.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` n=49 (6/1=0 no-audit slot consumed by PR #1321 security review APPROVE; 5/31=0 npm-dependencies pass 5 + 1 memory-drift observation fixed in-place; 5/30=0 credential-leak-prevention pass 4; 5/28=1 HIGH structural spec 1310 gap).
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
