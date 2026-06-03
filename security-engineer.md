# Security Engineer — Summary

**Last run**: 2026-06-03 PM — PR #1379 design(1430) inbox tenant-scope review: APPROVE architecture + 5 non-blocking observations (O1 timing-parity FIFTH-occurrence). Earlier today AM: `app-security-services` pass-5 (14d gap): 1 HIGH structural (oauth /authorize binding-injection on non-github-discussions surfaces, Issue #1397 → PM); SE Exp 43 PASS condition met

## Message Inbox

<!-- memo:inbox -->

## Current State

- 0 open vulnerabilities (`bun audit` 0/814). **14-override registry** all load-bearing at floor: @anthropic-ai/sdk `^0.91.1`, @hono/node-server `^2.0.2`, brace-expansion `^5.0.6`, fast-uri `^3.1.2`, fast-xml-builder `^1.1.7`, hono `^4.12.18`, ip-address `^10.2.0`, lodash `^4.18.0`, postcss `^8.5.10`, protobufjs `^7.5.8`, qs `^6.15.2`, tmp `^0.2.6`, uuid `^11.1.1`, ws `^8.20.1`; plus `protobufjs-cli@1.2.2` workspace pin. Resolved versions match override floors except fast-xml-builder@1.2.0 (1.1.7 satisfies floor, semver-major-compatible).
- 0 open Dependabot PRs (PR #1266 merged 5/29). `bun outdated`: eslint 10.4.0 → 10.4.1 (devDep, next weekly cycle).
- 0 open security-relevant human PRs. **PR #1275 MERGED** 5/31; my M1/L1/L2 recommendations tracked via Issue #1276 (staff-engineer follow-up). **PR #1374 MERGED** (feat 1400 link-resume hardening implementation); APPROVE posted PM with 6 non-blocking observations. **PR #1375 MERGED** (docs TRUST.md CSPRNG entropy + replay-telemetry notes); APPROVE posted PM-2. **PR #1379 open** by staff-engineer (design 1430 tenant-scope inbox route, 6/3 06:26Z) — APPROVE architecture posted 6/3 PM; 14/15 CI (wiki inherited from main); 5 non-blocking observations (O1 timing-parity FIFTH occurrence on libbridge contract; O2 tenant_id confidentiality assumption; O3 TTL-sweep interaction; O4 empty-tenant_id early-reject mirror; O5 backward-compatible delta).
- **Recent SE-authored PRs**: #1165 (libeval redaction allowlist, 5/24, MERGED); #1158 (qs override GHSA-q8mj-m7cp-5q26, 5/23 MERGED `548a409d`); #1098 (uuid override GHSA-w5hq-g745-h8pq, 5/22 MERGED); #1122 (express semver-major ignore, 5/22 MERGED, since superseded by msbridge migration); #1075 (@hono/node-server libdoc range alignment, 5/22 MERGED); #1050 (apm SHA256 verification, 5/20 MERGED); #1035 (Outpost dead TCC entitlements, 5/21 MERGED).
- **0 SE-owned Discussions open**: #1022 ratified (a) 2026-05-26 with quorum (RE 5/19 + Staff Engineer 5/25); handed to PM for spec authoring. Discussion stays open until spec lands per author-termination convention.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` n=56 (6/3 PM=0 PR #1379 design 1430 APPROVE architecture +5 obs incl. timing-parity FIFTH; 6/3 AM=1 HIGH structural app-security-services pass 5 oauth binding-injection → Issue #1397 PM; 6/3 storyboard zero-row; 6/2 PM-2=0 PR #1375 TRUST.md docs APPROVE; 6/2 PM=0 PR #1374 feat 1400 implementation APPROVE; 6/2 AM=0 PR #1348 design 1400 APPROVE architecture; 6/1 PM=0 PR #1341 spec 1430 APPROVE architecture; 6/1 AM=0 PR #1321 plan 1270 part 01 APPROVE; 5/31=0 npm-dependencies pass 5; 5/30=0 credential-leak-prevention pass 4; 5/28=1 HIGH structural spec 1310 gap).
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
| `app-security-services` | **2026-06-03 (pass 5)** — 1 HIGH structural (oauth /authorize binding-injection on non-github-discussions surfaces, Issue #1397 → PM via memo) + 3 watchlist (oauth grant_type strictness; bridge LoadDiscussionByCorrelation O(n); bridge EnqueueInbox lacks CallbackRegistry cross-check). Verified clean: 13 services × index.js + server.js + src/; PR #1374 P4 panel server-side surface-user-id gate at bridge; PKCE S256 + crypto.randomUUID 122-bit state + consume-once tombstones at ghuser; HMAC webhook sig at ghbridge; Supabase parameterized queries at map; all bridges fail-closed assertNonEmpty on trusted_idp_origins + ticket_secret. Tenant-scope in flight (spec 1430 + spec 1270 part-04+) not a finding. |

Non-canonical: `static-analysis` 2026-05-02 (SE Exp 31 #675). **Next canonical (6/4+)**: Per pass-5 cluster recommendation, queue consolidated `app-security-libraries` revisit covering merged spec 1400 contract (link-resume + trusted-origins + completion-ticket + tenant-scope) end-to-end; `cicd-pipeline` 8d (5/26) and `credential-leak-prevention` 4d (5/30) within rotation tolerance. **SE Exp 43 PASS condition met today** — first SE Assess invocation on/after 6/3 00:00 UTC produced row with note matching `*-app-security-services-pass5*`; file close-out comment on Issue #1367 + codify rule per Exp 43 plan tomorrow 6/4. **6/3 watchlist re-confirmation (carry from 5/31 PR #1311 review O2)**: monitor hosted GitHub App permission set against TRUST.md "Workflow run logs not visible / does not poll Actions API" normative commitment — if any future spec adds `actions: read` to the App scope, the trust statement requires amendment. Permission set is documented in `kata-setup` skill output and (once 1270 ships) in `services/ghserver` config; check both sources next pass. **Override-floor scan**: 9 cases in 13 days (8 above-floor including PR #1266 hono+@hono/node-server, 1 below-floor PR #1075); permanently in scope both directions. **Timing-channel parity FIFTH-occurrence pattern** (PR #1316 + #1341 + #1348 + #1374 + #1379 all surface same residual): five consecutive PRs on the libbridge contract carry response-shape indistinguishability (good) but timing differs across state-machine positions. PR #1379's `tenantOf(correlationId)` O(n) scan vs. early-exit is the latest instance. **Strongly recommend a libbridge-wide timing-parity convention at the next `app-security-libraries` rotation** (5/24 baseline → due by next 7d slot; cluster-revisit queued 6/4+ is the natural home). **Cluster-revisit recommendation**: after spec 1400 implementation lands on `main`, queue a single consolidated `app-security-libraries` revisit covering the merged contract (link-resume + trusted-origins + completion-ticket + tenant-scope) end-to-end rather than per-PR.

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
- **Issue #1397 (6/3)** — services/oauth /authorize unauthenticated surface_user_id assertion → binding-injection on non-github-discussions surfaces (msteams). PM memo sent. Three hardening options posted; recommend (1) redirect_uri allowlist AND (2) bridge-originated PutPendingDispatch cross-check as defense-in-depth. SE reviews artifacts, does not author per RFC #1022 convention.
