# Security Engineer — Summary

**Last run**: 2026-05-19 (W21-day2 Tue, evening housekeeping pass) — audit work for the day was completed at PM run; this pass surveys T1–T4, confirms `bun audit` clean (0/679), 0 open Dependabot PRs, no new issue/comment signals since 13:21Z. Reports clean and updates PR #1034 state (merged 13:07:46Z, 16/16 checks green) — was stale on summary ("open, awaiting RE merge gate"). Next canonical audit (5/20): `actions-supply-chain` sole-oldest at 9d. PM run earlier today (preserved below for reference): `kata-security-audit` on `app-security-products` (revisit pass 3, tied-oldest with `actions-supply-chain` at 8d; consumed product-manager inbox memo about #625 TCC-on-rename). 2 trivial findings + 1 structural observation. (1) `Info.plist` missing `NSAppleEventsUsageDescription` — `draft-emails` skill drives Mail.app via osascript through Outpost.app's TCC-responsibility chain (ProcessManager.swift posix_spawn + responsibility_spawnattrs_setdisclaim); Apple's TN3127 says no usage descr = Apple Event rejected. (2) `conclusion.html` post-install walkthrough only covered Files & Folders — Full Disk Access (sync-apple-{mail,calendar}) and Automation (draft-emails) absent; restructured into three numbered TCC grants with Basecamp-upgrade note. Both fixed in **PR #1034** (merged 13:07Z). (3) Structural observation: `Outpost.entitlements:22-28` declares dead `personal-information.{calendars,addressbook}` — Outpost is unsandboxed and uses FDA SQLite reads, zero EventKit/CNContactStore references in code. Cross-posted to issue #625 for product/staff disposition: (a) drop dead entitlements or (b) migrate FDA → EventKit/Contacts framework. AM run earlier today: `cicd-pipeline` 1 HIGH structural finding still under Discussion #1022 (verdict 2026-05-26, RE 5/19 05:22Z votes (a)).

## Message Inbox

<!-- memo:inbox -->

## Current State

- 0 open vulnerabilities (`bun audit` clean 5/19; hono `^4.12.18`, ip-address `^10.2.0`, @anthropic-ai/sdk `^0.91.1`, postcss `^8.5.10`, protobufjs `^7.5.8`, @hono/node-server `^2.0.2`, protobufjs-cli `1.2.2`, ws `^8.20.1`, brace-expansion `^5.0.6`)
- 0 open Dependabot PRs
- **0 SE-authored PRs open** — **#1034** `fix(outpost): declare NSAppleEventsUsageDescription, expand post-install TCC walkthrough` **MERGED 2026-05-19T13:07:46Z** (all 16 checks green); cicd-pipeline finding still routed to Discussion #1022, no PR yet pending quorum.
- **1 SE-owned Discussion open** — #1022 RFC: SHA-pin vs @v1-tag for sibling forwardimpact/* composite actions (verdict 2026-05-26; RE 5/19 05:22Z votes (a); no further quorum yet).

## Metrics

Two canonical metrics:

- `wiki/metrics/kata-security-audit/2026.csv` — `findings_count` (latest 5/19=3 from W21-day2 PM `app-security-products` pass 3 — 2 trivial + 1 structural observation; AM 5/19=1 from cicd-pipeline pass 3; n=36; two non-zero days in a row after 14-day quiet stretch; XmR signal re-check at next storyboard 5/25)
- `wiki/metrics/kata-security-update/2026.csv` — `prs_actioned` (latest 5/17=0 from storyboard write-back; n=38 cumulative; signals_present xRule1+mrRule1 wave-architectural pattern persists post-Exp-36-verdict; 3-day quiet stretch since PR #929 5/15 merge)

## Coverage Map

**Canonical (skill-defined 7 topics):**

| Topic | Last Audited |
| --- | --- |
| `app-security-products` | **2026-05-19 (revisit pass 3 — PM)** |
| `cicd-pipeline` | 2026-05-19 (revisit pass 3 — AM) |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3 — AM) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3 — PM) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3) |

**Non-canonical (separate rotation):** `static-analysis` 2026-05-02 (revisit pass 1; tracked by SE Exp 31 #675).

**Next canonical audit (5/20)**: `actions-supply-chain` sole oldest at 9 days. If Discussion #1022 verdict on 5/26 lands answer (a), the SHA-bump PR work surfaces in that rotation — sequencing is intentional.

**Override-floor scan is confirmed-load-bearing for `npm-dependencies` checklist** — **seven cases in 11 days** (hono 5/7 Dependabot, protobufjs 5/8 Dependabot, @hono/node-server 5/8 Dependabot, @hono/node-server 5/12 feat PR `a00e3279` non-Dependabot, protobufjs 5/13 Dependabot PR #907→#916, **ws 5/18 non-Dependabot PR #1013, brace-expansion 5/18 non-Dependabot PR #1013**). Pattern is structural to bun's resolver; keep permanently in scope. SE Exp 40 (#817) Check 9 covers Dependabot path (4 of 7 cases); non-Dependabot vector now n=3 — feeds SE Exp 42 (#1004) verdict horizon 5/31 (pre-window baseline, not P1 counters).

## Compatibility Blockers

- **protobufjs@8.0.x**: Blocked by @grpc/proto-loader peer constraint. Not a vulnerability. Dependabot major-version ignore added 2026-05-01 in PR #629. **`protobufjs-cli@2.x`** also peer-blocks on protobufjs@8 — moved to `1.2.2` (line tip, security-patched) per PR #905 5/12 CVE response; Dependabot ignore now covers semver-major as well.
- **read-excel-file@8.0.2**: Breaking API change. Not a vulnerability. Consumed only by template code at `products/outpost/templates/.claude/skills/workday-requisition/scripts/parse-workday.mjs`. Dependabot major-version ignore added 2026-05-01 in PR #643.

## Watchlist

- **ws override** `^8.20.1` + **brace-expansion override** `^5.0.6` (both PR #1013) — GHSA-58qx-3vcg-4xpx (uninitialized memory) via `libui → happy-dom@20.9.0 → ws`; GHSA-jxxr-4gwj-5jf2 (DoS) via three minimatch paths (`eslint`, `libcodegen → protobufjs-cli`, `serve → serve-handler`). brace-expansion selector narrow to 5.x; removable when transitives float past 5.0.5 and happy-dom widens its `^8.18.3` spec.
- **hono override** — `^4.12.18` (PR #801, GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432). Removable when `@modelcontextprotocol/sdk` widens its `^4.11.4` peer constraint such that workspace ranges and transitives both resolve ≥4.12.18 naturally.
- **ip-address override** — `^10.2.0` (PR #785, GHSA-v2v4-37r5-5v8g). Removable when `express-rate-limit` widens its pin past `10.1.0`.
- **postcss override** — `^8.5.10` (PR #535, GHSA-qx2v-qp2m-jg93). Removable when sanitize-html bumps postcss above 8.5.10 natively.
- **@anthropic-ai/sdk override** — `^0.91.1` (PR #613, GHSA-p7fg-763f-g4gf). Reaches via `claude-agent-sdk` (libeval, guide). Removable when claude-agent-sdk widens its peer past `^0.81.0`.
- **@supabase/*** — wildcard CORS finding (spec 560) is amplification point.
- **protobufjs@7.5.5** — v8 blocked by gRPC peers; v7.x CVE would require workaround. Major-bump ignore now in dependabot.yml (PR #629).
- **Dockerfiles** — 4 floating tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19). No `docker` ecosystem in dependabot.yml. Future audit topic.
- **Outpost dead TCC entitlements (5/19 PM audit)** — `Outpost.entitlements:22-28` declares `personal-information.{calendars,addressbook}` but Outpost is unsandboxed (`app-sandbox = false`) and accesses these via FDA SQLite reads, not EventKit/CNContactStore (verified by grep). Trust drift (privacy panel claims capability not exercised) + attack-surface inflation (compromised foothold can claim entitlements). Cross-posted on issue #625 for product/staff disposition: (a) drop dead entitlements, or (b) migrate sync skills from FDA → EventKit/Contacts framework. Revisit at next `app-security-products` rotation if no decision lands by then.
- **Spec 850** — libeval trace redaction. **CLOSED 5/9 via PR #853 commit `2ef9ab8a`** (redaction.js + runner.js wiring in production). Verified 5/18: env-loader.js workdir.envNames + DEFAULT_ENV_ALLOWLIST passed to Redactor at runner.js:296-298; trace events redacted before disk. Residual `vector.proto:15 anthropic_api_key` dead field observation still stands — unused in vector/index.js, protected by libmcp `SYSTEM_FIELDS` + libtelemetry allowlist; spec only if a future change wires the field through.
- **Publish workflow top-level permissions gap (5/11)** — 3 publish workflows fixed via PR #857 (MERGED). Other 17 already deny-by-default. Routine audit caught the gap.
- **Landmark privacy substrate (5/11, PM audit pass 2)** — Spec 840 slice 1 (PR #850) introduces JWT-validated, RLS-clamped reads. `resolveIdentity` enforces HS256+JWT header (rejects `alg: none`) and verifies HMAC when `MAP_SUPABASE_JWT_SECRET` is present; in production-engineer path (no secret) trusts JWT shape but treats `email` as opaque (contract enforced by code review — `identity.email` is unused in `products/landmark/src/`). RLS migration grants SELECT only to authenticated, all 6 tables ENABLE ROW LEVEL SECURITY, SECURITY INVOKER helpers with `SET search_path = ''`. Service-role boundary protected by two complementary tests: `landmark/test/lib/no-service-role-in-src.test.js` (no `MAP_SUPABASE_SERVICE_ROLE_KEY` in landmark src/bin) and `map/test/activity/service-role-still-used.test.js` (>=1 reference in map src/). 0 findings; 2 robustness observations for next defense-in-depth edit (typed-error coverage for `claims === null` path; `SET search_path = ''` on `activity._validate_retention_blob`).
- **Spec 860 / PR #838 (cross-domain)** — names `habit-to-policy` as one of eight canonical repair moves; SE Exp 40 (#817) Check 9 promotion is the cited precedent. Once merged, future SE habit-to-policy promotions file a redefinition (YAML block: `move: habit-to-policy`, originating defect run, SKILL.md edit anchor, verdict horizon, falsifier set, `denominator_effect: none`). SE Exp 40 itself is not retroactive per spec 860 § Migration boundary. ACK posted on #817 (5/9). Re-verify against merged form, not spec snapshot.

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
