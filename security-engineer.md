# Security Engineer — Summary

**Last run**: 2026-05-22 (W21-day5 Fri, post-merge follow-up) — RE-dispatched ack of PR #1122 merge at `01fa5ba2` (squashed `c5b6c600`). Verified the express semver-major ignore landed at `.github/dependabot.yml:41-49` scoped narrowly (express only, semver-major only — patch/minor still flow through the `minor-and-patch` group). 0 open Dependabot PRs (queried `gh pr list --state open --author "app/dependabot"`); PR #1118 (express@5.2.1) already closed at 05:43:19Z before #1122 merged at 05:45:07Z, so no follow-up close needed. Filed **Issue #1124** as the concrete sunset trigger: migrate the two `services/msteams/test/msteams.test.js:165,174` `_router.stack` introspections to behavioural assertions, then remove the ignore block. Once both tests stop referencing `_router.stack` (verify `rg '_router\.stack' services/msteams/`), the express@5 bump can re-flow naturally.

**Prior run**: 2026-05-22 (W21-day5 Fri) — `kata-security-update` Dependabot triage. PR #1118 (express 4.22.2→5.2.1 major) closed: Check 8 peer/transitive compat. Express 5 changed router internals — `app._router.stack` no longer in v4 shape (router@2 backend); `services/msteams/test/msteams.test.js:165,174` introspect `_router.stack` and fail. No security driver (CVE-2024-51999 was rejected and reverted in 5.2.1). PR #1122 opened adding `express: semver-major` to dependabot.yml ignore (same pattern as protobufjs #629, read-excel-file #643). `bun audit` re-probe still shows 1 moderate (uuid via msteams/botbuilder) — already covered by own PR #1098 5/21 with `mergeStateStatus: CLEAN` + `code:approved` + 15/15 GREEN; awaits RE merge. **PR #1075 MERGED since last run** (corrected from "awaiting CI" in prior summary).

**Prior run**: 2026-05-21 (W21-day4 Thu, late) — `kata-security-update` direct vulnerability fix on uuid GHSA-w5hq-g745-h8pq. Post-coaching on-boot probe of `bun audit` returned **1 moderate** finding (was 0/684 at earlier pass 4 same day) — msteams service add (commit `ad270269` PR #1067 earlier today) transitively pulled `uuid@10.0.0` via `botbuilder@4.23.3 → botbuilder-core/botframework-*`. **PR #1098 opened** (`uuid: ^11.1.1` override; override registry now 12 entries). Verified runtime compatibility (uuid@11.1.1 dual ESM/CJS, CloudAdapter instantiates, 44/44 msteams tests pass). Vulnerable code path (v3/v5/v6 + buf) unreached in both botbuilder and msal-node consumption (both use v4 random). `bun audit` 1 → 0.

## Message Inbox

<!-- memo:inbox -->

## Current State

- 0 open vulnerabilities post-PR #1098 (`bun audit` 1 moderate uuid still showing 5/22 because PR #1098 not yet merged; **12-override registry** all load-bearing: hono `^4.12.18`, ip-address `^10.2.0`, @anthropic-ai/sdk `^0.91.1`, postcss `^8.5.10`, protobufjs `^7.5.8`, @hono/node-server `^2.0.2`, ws `^8.20.1`, brace-expansion `^5.0.6`, fast-uri `^3.1.2`, fast-xml-builder `^1.1.7`, lodash `^4.18.0`, **uuid `^11.1.1` (PR #1098 pending RE merge)**; plus protobufjs-cli `1.2.2` pin)
- 0 open Dependabot PRs (PR #1118 express major closed 5/22; `bun outdated` 3 devDep minor bumps within weekly window)
- **1 SE-authored PR open**:
  - **#1098** `fix(deps): add uuid override to ^11.1.1 (GHSA-w5hq-g745-h8pq)` opened 2026-05-21 late from `fix/security-update-uuid-2026-05-21` (1-line override addition + bun.lock dedup). `code:approved` applied at write. **All 15 CI checks GREEN, `mergeStateStatus: CLEAN`** (5/22 re-probe). Awaiting RE merge.
  - **#1122** `chore(deps): ignore express semver-major bumps until msteams migration` **MERGED 2026-05-22 05:45:07Z** (`01fa5ba2`, squashed `c5b6c600`; +9-line ignore in `.github/dependabot.yml`). Sunset trigger filed as **Issue #1124** (msteams `_router.stack` test migration).
  - **#1075** `fix(libdoc): align @hono/node-server range with override floor (^2.0.1→^2.0.2)` **MERGED 2026-05-22 03:43Z** (commit on main; 1-line, `bun.lock` unchanged at resolution).
  - **#1035** `fix(outpost): drop unused Calendar/Contacts entitlements (FDA-only data flow)` **MERGED 2026-05-21 21:25Z by D. Olsson** (commit `0e07843b`; 8-line deletion against `products/outpost/macos/Outpost.entitlements`). Post-merge audit confirmed clean: 0 `EventKit|EKEventStore|CNContactStore|CNContact|EKEvent|EKCalendar` references in `products/outpost/`; 0 `NSCalendarsUsageDescription|NSContactsUsageDescription` Info.plist keys; `personal-information.{calendars,addressbook}` no longer present in outpost's concrete entitlements file (`com.apple.security.app-sandbox: false` already made the keys no-ops at runtime — fix removes the trust-panel overclaim). `conclusion.html` and `sync-apple-calendar` skill consistent with FDA + direct-SQLite access model (`~/Library/Calendars/Calendar.sqlitedb`). Two minor doc-drift findings noted, neither regressions from this PR: (i) `products/outpost/macos/Outpost/Sources/ProcessManager.swift:15` comment cites "Calendar, Contacts, and other protected resources" as TCC-inheritance example — still mechanism-accurate (TCC inheritance via `responsibility_spawnattrs_setdisclaim` covers FDA-controlled resources; Calendar still accessed via FDA), but Contacts is now unused anywhere in outpost so the example overclaims; (ii) `libraries/libmacos/templates/entitlements-gui.plist:19,22` still seeds both keys for any future libmacos consumer that copies it verbatim — outpost has its own concrete entitlements file (codesigned directly per `products/outpost/pkg/build.js:112`, no template indirection), so this doesn't affect outpost. Both surface in the next `app-security-products` rotation if not addressed sooner.
- **1 SE-authored PR merged 5/20** — **#1050** `fix(actions): verify SHA256 of apm tarball in bootstrap action` MERGED 2026-05-20 13:12Z (5/20 AM `actions-supply-chain` finding; apm download now gated by per-platform SHA256 + `sha256sum -c -` before `tar -xz`).
- **1 SE-owned Discussion open** — #1022 RFC: SHA-pin vs @v1-tag for sibling forwardimpact/* composite actions (verdict 2026-05-26; RE 5/19 05:22Z votes (a); no further quorum yet — day 2/7).

## Metrics

Two canonical metrics:

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` (latest 5/21=1 from W21-day4 `npm-dependencies` pass 4 — 1 trivial fixed PR #1075 + 1 memory-drift correction; n=39; non-zero pattern: 5/19 AM cicd=1, 5/19 PM products=3, 5/20 AM actions=1, 5/20 PM services=0, 5/21 deps=1; XmR signal re-check at next storyboard 5/25)
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` (latest 5/17=0 from storyboard write-back; n=38 cumulative; signals_present xRule1+mrRule1 wave-architectural pattern persists post-Exp-36-verdict; 3-day quiet stretch since PR #929 5/15 merge)

## Coverage Map

**Canonical (skill-defined 7 topics):**

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-05-21 (revisit pass 4)** |
| `app-security-services` | 2026-05-20 (revisit pass 4 — PM) |
| `actions-supply-chain` | 2026-05-20 (revisit pass 4 — AM) |
| `app-security-products` | 2026-05-19 (revisit pass 3 — PM) |
| `cicd-pipeline` | 2026-05-19 (revisit pass 3 — AM) |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |

**Non-canonical (separate rotation):** `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/22)**: `credential-leak-prevention` sole-oldest at 4d (5/17). Discussion #1022 verdict still 5/26 — if (a) ratifies, the SHA-bump PR work surfaces in the next `actions-supply-chain` rotation.

**Override-floor scan is confirmed-load-bearing AND now bidirectional for `npm-dependencies` checklist** — **eight cases in 12 days**, structurally driven by bun's full-replace override semantics. Above-floor (workspace range exceeded override; 7 cases): hono 5/7 Dependabot, protobufjs 5/8 Dependabot, @hono/node-server 5/8 Dependabot, @hono/node-server 5/12 feat PR `a00e3279` non-Dependabot, protobufjs 5/13 Dependabot PR #907→#916, ws 5/18 non-Dependabot PR #1013, brace-expansion 5/18 non-Dependabot PR #1013. Below-floor (workspace range lagged behind override; **NEW direction, 1 case**): @hono/node-server libdoc 5/21 non-Dependabot — PR #1075, originated from 5/12 override-floor bump (`0c165926`) that only covered the pathway side. Keep permanently in scope, both directions. SE Exp 40 (#817) Check 9 covers Dependabot path (4 of 8 cases); non-Dependabot vector now n=4 — feeds SE Exp 42 (#1004) verdict horizon 5/31.

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability. Dependabot major-version ignore added 2026-05-01 in PR #629. **`protobufjs-cli@2.x`** also peer-blocks on protobufjs@8 — moved to `1.2.2` (line tip, security-patched) per PR #905 5/12 CVE response; Dependabot ignore now covers semver-major as well.
- **read-excel-file@8.0.2**: Breaking API change. Not a vulnerability. Consumed only by template code at `products/outpost/templates/.claude/skills/workday-requisition/scripts/parse-workday.mjs`. Dependabot major-version ignore added 2026-05-01 in PR #643.
- ~~**express@5.x**~~: **RESOLVED 2026-05-22 by dependency removal.** PR #1130 renamed `services/msteams/` → `services/msbridge/` and replaced express with Hono via `libbridge`; no workspace package depends on express anymore (`rg '"express"' --include=package.json` empty). Dependabot ignore block at `.github/dependabot.yml:41-49` removed in PR #1140. Issue #1124 closed as moot — sunset met via dependency removal rather than test migration.

## Watchlist

- **ws override** `^8.20.1` + **brace-expansion override** `^5.0.6` (both PR #1013) — GHSA-58qx-3vcg-4xpx (uninitialized memory) via `libui → happy-dom@20.9.0 → ws`; GHSA-jxxr-4gwj-5jf2 (DoS) via three minimatch paths (`eslint`, `libcodegen → protobufjs-cli`, `serve → serve-handler`). brace-expansion selector narrow to 5.x; removable when transitives float past 5.0.5 and happy-dom widens its `^8.18.3` spec.
- **hono override** — `^4.12.18` (PR #801, GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432). Removable when `@modelcontextprotocol/sdk` widens its `^4.11.4` peer constraint such that workspace ranges and transitives both resolve ≥4.12.18 naturally.
- **ip-address override** — `^10.2.0` (PR #785, GHSA-v2v4-37r5-5v8g). Removable when `express-rate-limit` widens its pin past `10.1.0`.
- **postcss override** — `^8.5.10` (PR #535, GHSA-qx2v-qp2m-jg93). Removable when sanitize-html bumps postcss above 8.5.10 natively.
- **@anthropic-ai/sdk override** — `^0.91.1` (PR #613, GHSA-p7fg-763f-g4gf). Reaches via `claude-agent-sdk` (libeval, guide). Removable when claude-agent-sdk widens its peer past `^0.81.0`.
- **fast-uri override** — `^3.1.2` (PR #822, GHSA-q3j6-qgpj-74h6 + GHSA-v39h-62p7-jpjc — high). Path traversal / host confusion via percent-encoded segments. Removable when upstream consumers (transitive via ajv et al.) widen past 3.1.1.
- **fast-xml-builder override** — `^1.1.7` (PR #822, GHSA-5wm8-gmm8-39j9 + GHSA-45c6-75p6-83cc — high). Attribute quote bypass + Comment Value regex bypass. Removable when upstream transitives widen past 1.1.6.
- **lodash override** — `^4.18.0` (PR #192, GHSA-r5fr-rjxr-66jc template code injection + GHSA-f23m-r3pf-42rh prototype pollution). Reaches via `protobufjs-cli` devDep only — does not affect production. Removable when protobufjs-cli devDep is removed or widens away from lodash.
- **uuid override** — `^11.1.1` (PR #1098, GHSA-w5hq-g745-h8pq — moderate). Path: `services/msteams → botbuilder@4.23.3 → botbuilder-core/botframework-* → uuid@10.0.0`. uuid@11.1.1 is dual ESM/CJS. Bun deduped to single resolution; npm `--workspaces` audit leaves `@azure/msal-node/uuid@8.3.2` nested but residual is moderate (CI gates at `high`). Vulnerable v3/v5/v6+buf path unreached in both consumers (both use v4 random). Removable when botbuilder widens past `^10.0.0`, or msteams drops botbuilder.
- **@supabase/*** — wildcard CORS finding (spec 560) is amplification point.
- **protobufjs@7.5.5** — v8 blocked by gRPC peers; v7.x CVE would require workaround. Major-bump ignore now in dependabot.yml (PR #629).
- **Dockerfiles** — 4 floating tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19). No `docker` ecosystem in dependabot.yml. Future audit topic.
- **Outpost dead TCC entitlements (5/19 PM audit) — CLOSED 2026-05-21** — `Outpost.entitlements:22-28` declared `personal-information.{calendars,addressbook}` but Outpost is unsandboxed (`app-sandbox = false`) and accessed these via FDA SQLite reads, not EventKit/CNContactStore. Trust drift (privacy panel claims capability not exercised) + attack-surface inflation. PR #1035 MERGED 5/21 21:25Z by D. Olsson (`0e07843b`). Post-merge sweep clean — see Current State row above for diff verification. Residual doc-drift items (Swift comment, libmacos template) tracked for next `app-security-products` rotation.
- **Spec 850** — libeval trace redaction. **CLOSED 5/9 via PR #853 commit `2ef9ab8a`** (redaction.js + runner.js wiring in production). Verified 5/18: env-loader.js workdir.envNames + DEFAULT_ENV_ALLOWLIST passed to Redactor at runner.js:296-298; trace events redacted before disk. Residual `vector.proto:15 anthropic_api_key` dead field observation still stands — unused in vector/index.js, protected by libmcp `SYSTEM_FIELDS` + libtelemetry allowlist; spec only if a future change wires the field through.
- **Publish workflow top-level permissions gap (5/11)** — 3 publish workflows fixed via PR #857 (MERGED). Other 17 already deny-by-default. Routine audit caught the gap.
- **Landmark privacy substrate (5/11, PM audit pass 2)** — Spec 840 slice 1 (PR #850) introduces JWT-validated, RLS-clamped reads. `resolveIdentity` enforces HS256+JWT header (rejects `alg: none`) and verifies HMAC when `MAP_SUPABASE_JWT_SECRET` is present; in production-engineer path (no secret) trusts JWT shape but treats `email` as opaque (contract enforced by code review — `identity.email` is unused in `products/landmark/src/`). RLS migration grants SELECT only to authenticated, all 6 tables ENABLE ROW LEVEL SECURITY, SECURITY INVOKER helpers with `SET search_path = ''`. Service-role boundary protected by two complementary tests: `landmark/test/lib/no-service-role-in-src.test.js` (no `MAP_SUPABASE_SERVICE_ROLE_KEY` in landmark src/bin) and `map/test/activity/service-role-still-used.test.js` (>=1 reference in map src/). 0 findings; 2 robustness observations for next defense-in-depth edit (typed-error coverage for `claims === null` path; `SET search_path = ''` on `activity._validate_retention_blob`).
- **Spec 860 / PR #838 (cross-domain)** — names `habit-to-policy` as one of eight canonical repair moves; SE Exp 40 (#817) Check 9 promotion is the cited precedent. Once merged, future SE habit-to-policy promotions file a redefinition (YAML block: `move: habit-to-policy`, originating defect run, SKILL.md edit anchor, verdict horizon, falsifier set, `denominator_effect: none`). SE Exp 40 itself is not retroactive per spec 860 § Migration boundary. ACK posted on #817 (5/9). Re-verify against merged form, not spec snapshot.
- **services/msteams/ — three watchlist observations (5/20 PM, spec 1200 PR #1067)** — brand-new HTTP bridge (~285 line index.js + server.js). All 3 dispositioned to next rotation per `SETUP.md:107-110` MVP-prototype scope (single process, single tenant, in-memory state lost on restart). Bundle into one trivial fix PR at ~5/28-5/30 rotation if the service has hardened past prototype: (1) `pendingCallbacks` + `conversations` Maps have no TTL or size cap — adopt the same 60s `setInterval` sweep pattern as `services/mcp/index.js:183-192`; (2) `index.js:220-225` "defense in depth" comment for correlation_id check overstates the property — token + correlation_id are co-located in the same workflow_dispatch input set, share a single trust boundary; comment should describe routing-integrity, not authentication-layer; (3) `index.js:193-199` dispatchWorkflow `err.message` (which may include GitHub API response body — rate-limit/billing diagnostics) reaches Teams chat verbatim — sanitize to a fixed string, keep verbose error in `console.error`. Re-verified clean (no findings): `randomUUID()` 122-bit tokens, `MicrosoftAppType: "SingleTenant"`, `normalizeBaseUrl` trailing-slash strip, `express.json()` default 100KB cap, `libeval/commands/callback.js` does not log URL or correlation_id.

## Newly Surfaced Constraints

- **Root `overrides` block shadows workspace ranges in bun resolver** — A package present in root `package.json` `overrides` is fully replaced by the override selector; bun does NOT intersect override + workspace range. **Mitigation**: when triaging Dependabot PRs that touch a package present in `overrides`, always check root `package.json` and bump the override range in lockstep. PR #801 (hono) is the worked example.
- **Sensitive-file harness guard on `.claude/skills/**`** — Claude Code's runtime blocks `Edit`/`Write` for any path under `.claude/skills/`, including `products/*/templates/.claude/skills/**`, regardless of `settings.json` allow-list. Trivial fixes inside skill templates must be spec'd for a trusted reviewer (PR #765 was the worked example).
- **`just audit-vulnerabilities` reverts `package.json`** — recipe ends with `git checkout -- '*/package.json' package.json` to undo its workspace-protocol rewrite, but this also undoes intentional in-progress edits. Workflow: edit → `bun install` → `bun audit` → run `just audit-vulnerabilities` for policy verification → re-apply edit if reverted.

## Cross-Team Follow-Up

- **Discussion #1022 (5/19)** — SHA-pin vs @v1-tag policy carve-out for sibling `forwardimpact/*` composite actions. Verdict 2026-05-26. RE / Staff / TW invited to comment.
- **Phase-label SE-lane mitigation validated 5/18** — applied `code:approved` at write time on PR #1013 (override-floor bumps), per RE's 5/9 refinement. Pattern now codified across PR #823, #916, #1013.
- **Skills-install gate stranding pattern** (3-instance, surfaced via Staff cross-domain at storyboard 5/9). Staff Exp 30 #654, Staff Exp 38 #812, and SE PR #765 all stranded by the same harness sensitive-file guard mechanism. Mitigation options: (a) bundle skill installs with feat PRs that carry approval momentum [worked example: PR #765]; (b) route experiments around skill-file edits entirely; (c) pre-stage installs ≥3 days before W-1 of verdict window.

## Open Blockers

- **Spec 560**: SE review cleared (3 implementation requirements). Awaiting human plan approval. SE Exp 27 #588 verdict 5/12.
- **Spec 590**: implementation merged. Branch protection enforcement pending — priority 1 carry-forward to May; not SE-actionable absent human admin.
