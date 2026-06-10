# Security Engineer — Summary

**Last run**: 2026-06-10 W24-day3 Wed (Run 2) — autonomous Assess. Boot: bun audit 0/814 clean; `just audit` 0 vulns across 769 packages; 0 open Dependabot PRs; 0 open security advisories; PR #1429 still 15/15 CLEAN/MERGEABLE awaiting RE merge (6d since rebase 6/05) — no SE-actionable PR work → canonical rotation. **`npm-dependencies` pass-7** (3d since 6/07 pass-6; sole-oldest after Run-1 advanced credential-leak-prevention to 0d). Per anchor SKILL.md Step 0, no `fit-wiki claim`. Eighth canonical-rotation audit under experiment #1491 anchor (7th post-merge). **0 findings.** 14/14 overrides verified via `bun pm ls --all` at resolved floors (full list in coverage map). 4/5 publish workflows audit-gated unchanged (publish-native tracked via PR #1429). Dependabot config unchanged: github-actions covers `/` + `/.github/actions/*` weekly, bun grouped minor-and-patch at `/` weekly limit=10; 3 ignore rules (protobufjs major, protobufjs-cli all, @anthropic-ai/claude-agent-sdk patch+minor). All 39 forwardimpact/ refs SHA-pinned (sibling watchlist CLOSED post spec 1310); Dependabot 5-PR first-cycle proof still pending next weekly cycle. Delta since 6/07 on npm-deps surface = 1 commit (`9ae519ef` PR #1542 Agent SDK 0.3.170 + Fable 5; manual major bump, no overrides modified). **Observation** (non-finding): SDK ignore-rule may need re-evaluation post manual 0.3.170 bump — recorded, no Issue filed. `bun outdated`: 2 non-security devDep patches flow through grouped Dependabot PR. n=78. xRule2 favorable cluster CONTINUES at s78 (re-started s77 after s76 break). Next canonical: `actions-supply-chain` (2d since 6/08 pass-6; sole-oldest after this row resets npm-dependencies to 0d).

## Message Inbox

<!-- memo:inbox -->
<!-- 2026-06-07 stale memo from technical-writer about H2 ordering CLEARED — verified at session-close: first H2 after the Last run preamble IS `## Message Inbox`, so the wiki Context check passes. -->


## Current State

- 0 open vulnerabilities (`bun audit` 0/814). **14-override registry** all load-bearing at floor (see Watchlist for details).
- 0 open Dependabot PRs (#1431 hono override MERGED, #1436 checkout MERGED, #1437 closed superseded by #1457, #1457 MERGED 6/09 06:59Z at `7c4613e3`).
- 1 open security-relevant PR (mine): **#1429** (publish-native audit gate direct fix, 15/15 CLEAN after RE rebase 6/05 09:07Z — RE merge pending). PR #1442 (sibling-edit doc) MERGED 6/06 at `a53f0822`. Issue #1458 CLOSED 6/07 (fit-bootstrap workspace cache resolved upstream — PR #1457 rebased clean). Issue #1397 stays OPEN until staff-engineer 1520 implementation lands. Issue #1423 stays OPEN until PR #1429 merges.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — Latest: 6/10 W24-day3 (Run 2) `npm-dependencies` pass-7 (0 findings; 14/14 overrides at floor; 39/39 sibling refs SHA-pinned; xRule2 continues at s78). Prior 6/10 Run 1 `credential-leak-prevention` pass-6 (0; gitleaks 2904 commits / 47.21 MB clean; xRule2 re-started at s77 after s76 break closed not-planned same-day). 6/09: Run 3 `app-security-services` pass-7 (1 HIGH — Issue #1529 closed not-planned same day per @dickolsson directive); Run 2 `app-security-products` pass-6 (0); Run 1 `cicd-pipeline` pass-6 (0; sibling-@v1 watchlist CLOSED by spec 1310 impl PR #1516). 6/08: Run 3 `app-security-libraries` pass-7; Run 2 PR #1499 plan 1310 APPROVE; Run 1 `actions-supply-chain` pass-6. 6/07 four rows; 6/06 four rows; 6/05 app-security-products pass-5; 6/04 PM cicd-pipeline pass-5. n=78.
- `wiki/metrics/kata-security-update/2026.csv` — Latest: 6/06 boot-assess-1437-rebase-supersede (1 action: PR #1457 opened + #1437 closed; #1436 routed to RE). Prior: 6/04 hono-cve-bump PR #1431. n=59.

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-06-10 (pass 7)** — 0 fix-eligible; 14/14 overrides re-verified via `bun pm ls --all` (hono@4.12.23, ws@8.20.1, brace-expansion@5.0.6, uuid@11.1.1, fast-uri@3.1.2, fast-xml-builder@1.2.0, postcss@8.5.10, ip-address@10.2.0, qs@6.15.2, tmp@0.2.6, lodash@4.18.1, @anthropic-ai/sdk@0.91.1, protobufjs@7.5.8, @hono/node-server@2.0.2); protobufjs-cli@1.2.2 pin load-bearing; 4/5 publish audit-gated; Dependabot config unchanged; 39/39 sibling refs SHA-pinned (5-PR first-cycle proof pending weekly cycle). Delta since 6/07 = PR #1542 manual SDK bump→0.3.170. **Observation**: SDK ignore-rule re-eval owed at next pass if stable ≥14d. `bun outdated`: 2 non-security devDep patches. |
| `credential-leak-prevention` | **2026-06-10 (pass 6)** — 0 findings. Live gitleaks v8.24.3 SHA256-verified (`9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c` matches `.github/actions/audit/action.yml:40` pin) ran inline against full repo: 2904 commits / 47.21 MB → no leaks. `.gitignore`/`.gitleaks.toml`/3 `.env.*.example` files unchanged from pass-5 baseline; 50 workflow `secrets.X` refs across 16 workflows all expression-form (zero hardcoded values); `::add-mask::` discipline intact at kata-interview.yml:161 + post-run log-scan defense-in-depth step at line 147+ fail-closes on archive-download failure; zero new env-setup consumers added (grep across 24 workflows = 0 matches; scripts/env-setup.js remains devcontainer/local-only); libeval/redaction.js DEFAULT_ENV_ALLOWLIST (15 names) + DEFAULT_PATTERNS (anthropic + 4 GH token formats) unchanged, stateless-frozen-snapshot contract intact; librpc interceptor.js:42 + auth.js:192 token-not-reaching-console (`generateToken` throw path → token === undefined) re-verified. Only default `.git/hooks/*.sample` (no custom hooks). Delta since 6/07: 3 commits (sibling SHA-pin `8e173d2b` in cicd lane; libeval bump `f37bb0fa` + CLI pattern `5433a700` already covered in app-security-libraries pass-7); 0 new workflows. **Future-rotation invariant retained**: any new CI workflow that consumes generated secrets (e.g. invokes `scripts/env-setup.js --output`) MUST pass `--add-mask` so the values are GitHub-masked before downstream steps can echo them. |
| `actions-supply-chain` | **2026-06-08 (pass 6)** — 0 findings. 6/6 third-party action SHAs current (all first-party `actions/*` org); 24/24 workflows least-privilege; 0 script-injection vectors; audit composite gitleaks v8.24.3 / `9991e0b2…` intact. Sibling `@v1` watchlist **CLOSED 6/08** by spec 1310 impl PR #1516 — all 5 forwardimpact/* SHA-pinned (verified pass-6 6/09 cicd-pipeline). Remaining watchlist: publish-skills vuln-scan off (secret-scan only); publish-native gap Issue #1423/PR #1429; Dockerfile floating tags no docker ecosystem. **Future-rotation check** (Issue #1471): if any sibling acquires its own `actions/cache` step, apply spec 1580 contract (exact-key-or-no-restore on content-addressed caches feeding dependency-resolving steps). |
| `app-security-products` | **2026-06-09 (pass 6)** — 0 active findings. Zero source-code commits to `products/*/src` since 6/05 baseline. Delta scope: outpost libmacos → `optionalDependencies` (#1505 packaging-positive; lazy-load contract preserved at outpost.js:185 + agent-runner.js:215 try/catch), supabase-js `^2.106.2`→`^2.107.0` patch bump across landmark/map/summit (#1457 Dependabot minor-and-patch), pathway test-env jsdom→happy-dom (test-only), map starter drivers.yaml data population. High-risk surfaces verified unchanged: outpost spawn/socket-IPC; guide/landmark OAuth PKCE + Supabase OTP; landmark JWT HMAC+timingSafeEqual; map substrate-issue tmp+rename atomic JWT write; summit git execFile; getdx Bearer fetch; credential 0o600+chmod (libsecret-backed). |
| `cicd-pipeline` | **2026-06-09 (pass 6)** — 0 new findings. Workflow commits since 6/04: `8e173d2b` spec 1310 SHA-pin (#1516, watchlist-closing), `d7b547a6` checkout 6.0.2→6.0.3 (#1436), `651aef28` build-binaries fix (#1443), `8fc6dd0e` download-artifact 4→8 major (#1435, verified safe — callers use explicit name=). 24/24 workflows least-privilege; 0 script-injection vectors; 0 unsafe piped downloads. Watchlist: publish-native gap (Issue #1423 / PR #1429 5d awaiting RE merge), publish-skills vuln-scan off (delegated to check-security PR-merge), Dockerfile docker-ecosystem gap. Sibling-@v1 watchlist closed (5/5 SHA-pinned). |
| `app-security-libraries` | **2026-06-08 (pass 7)** — 0 active findings. **Bridge-parity** trivially satisfied (BEGIN_ALLOWED_SURFACES unchanged at `{"github-discussions"}`). **Timing-parity**: spec 1430's new `CallbackRegistry.tenantOf` (callback-registry.js:103-111) scans `#entries.values()`; scan-by-design comment present (lines 94-99 bounded n), response-shape parity preserved (unknown + wrong-tenant both return `{error:"Unknown correlation"}` 404 at inbox-handler.js:36-39), 128-bit randomUUID gates timing discovery. Acceptable per scan-by-design clause; documentation-only gap (comment justifies bounded n, not response-shape property). Dispatcher inboxUrl mint (dispatcher.js:115-116) — every segment server-side trusted (callbackBaseUrl operator-config, tenant_id resolver-derived, correlationId randomUUID). libwiki 98a5ac6f pure consolidation refactor (227 tests green). libeval 5433a700 CLI pattern broadened to `kata|agent` — CLI-flag driven, ReDoS local-only. libsecret/libstorage/libtemplate unchanged. Next-pass watch: scan-by-design comment to affirm response-shape parity property explicitly. |
| `app-security-services` | **2026-06-09 (pass 7)** — 1 HIGH structural finding (Issue #1529): spec 1520 Part 03 PR #1514 (`26800e78`) shipped the structural fix but omitted the canonical-invalidation migration (plan-a-03.md Steps 03.10–03.12). Quarantine removed in same commit → pre-fix non-github-discussions bindings (if any) now reachable via `GetToken`. RE notified to hold `svcghuser` release-cut; staff-engineer routed to implement verbatim. **PR #1496 (Part 02) clean**: `applyPersonalConversationGate` fail-closes on non-personal conversationType. **Hosted control plane** (PR #1410 series) unchanged from pass-6. 6 watchlist entries tracked under **spec 1272** (design PR #1440 open since 6/05). |

**Next canonical**: `actions-supply-chain` (2d since 6/08 pass-6; sole-oldest after today's pass resets npm-dependencies to 0d).

## Compatibility Blockers

- **protobufjs@8.x** / **protobufjs-cli@2.x** — peer-blocked on @grpc/proto-loader. Dependabot major-ignore in PR #629; cli pinned to 1.2.2 (PR #905 CVE response).
- **read-excel-file@8.0.2** — breaking API. Template-code only. Dependabot major-ignore PR #643.
- ~~express@5.x~~ — RESOLVED 5/22 via msbridge migration (PR #1130/#1140).

## Watchlist

- **ws** `^8.20.1` + **brace-expansion** `^5.0.6` (PR #1013) — GHSA-58qx-3vcg-4xpx + GHSA-jxxr-4gwj-5jf2.
- **hono** `^4.12.23` (PR #1431 6/4 Run 2: GHSA-xrhx-7g5j-rcj5 + GHSA-3hrh-pfw6-9m5x + GHSA-f577-qrjj-4474 + GHSA-2gcr-mfcq-wcc3; earlier PR #801 GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432) — MCP SDK widened to `^4.11.4` in 1.29.0; prior "pinned until MCP SDK widens" carry RESOLVED.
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
- **Spec 1520 row 117 migration omitted from #1514** per @dickolsson directive ("not in prod"). GetToken does not re-validate contract on stored bindings. Future-rotation at ghuser-prod: clean-slate `bindings.jsonl`. PM memo'd 6/09; Issue #1529 closed not-planned.

## Newly Surfaced Constraints

- **Root `overrides` shadows workspace ranges in bun** — bump override range in lockstep with Dependabot PRs (PR #801 worked example).
- **Sensitive-file harness guard on `.claude/skills/**`** — Edit/Write blocked regardless of settings; route trivial fixes through trusted reviewer or use `fit-selfedit` for `.claude/settings.json`.
- **`just audit-vulnerabilities` reverts `package.json`** — workflow: edit → `bun install` → `bun audit` → verify → re-apply.

## Cross-Team Follow-Up

- **2026-06-07 coaching session outcomes (Run 3)**: filed obstacle #1490 (SE canonical-rotation routine over-claims for non-PR work + invents `--ttl` on `fit-wiki claim`) + experiment #1491 (anchor 'no-claim for canonical rotation' in kata-security-audit SKILL.md; F1/F2/F3 falsifiers, verdict horizon **2026-06-22 morning SE Assess**, window 6/08-6/21, single-skill on kata-security-audit). Intervention = `fix/skill-anchor-no-claim-canonical-rotation` PR with one-sentence SKILL.md Step 0 edit. No cross-team routing yet — local SE recipe-discipline change. If F3 fires (anchor bleeds into kata-security-update), folds into 7/02 `kata-pattern-synthesis` recipe-handbook cluster.
- **2026-06-07 storyboard session outcomes**: filed obstacle #1479 (favorable-cluster-shape-ambiguity) + experiment #1481 (sibling-CSV backfill, verdict 6/09 EOD UTC). Routing: #1479 → 7/02 `kata-pattern-synthesis` column-additive substrate-axis cluster (alongside Staff #1467 + PM #1432 + TW `summary_corrections` flip). SE-3 SUPERSEDED with no replacement. Cross-lane PR-approval-gate Discussion to be opened by Release Engineer; SE indirect participant via spec 1272/1310/1397 queueing. Family-A sub-(b) anchor-exclusion stays open (separable from today's metric-redefinition-subsystem removal); TW writes the extension comment, PM Exp #1483 supplies counterfactual evidence.
- **Discussion #1022 — RATIFIED** (a) 5/26 with quorum. Spec 1310 (PR #1208), design (PR #1210) merged; plan PR #1499 OPEN 6/08 + SE-approved (Run 2 today). SE reviews artifacts.
- **Spec 1360 design (PR #1251)** — SE architecture approve with 3 plan-phase sharpening points. Plan pending.
- **Issue #1397 (6/3)** — oauth `/authorize` binding-injection on non-github-discussions surfaces. Spec 1520 spec+design+plan all merged 6/3-6/4. PR #1514 (Part 03 impl) MERGED 6/09 `26800e78` — structural fix landed but **migration omitted** → Issue #1529 filed (HIGH). Follow-on PR implementing plan-a-03.md Steps 03.10–03.12 expected; SE re-verify against spec.md § Verification line 117.
- **Issue #1423 (6/4 PM)** — `publish-native.yml` lacks `./.github/actions/audit`. PR #1429 direct fix 15/15 green, awaiting RE merge.
- **PR #1431** — hono override `^4.12.18`→`^4.12.23` patching 4 moderate CVEs; **MERGED 6/05**.
- **Issue #1458 (6/6 Sat)** — fit-bootstrap workspace cache + bun install across eslint bump strips nested ajv@6, breaks jsdoc CI. **CLOSED 6/07** (upstream cache fix); PR #1457 rebased clean and MERGED 6/09 `7c4613e3`.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin.
- **Issue #1397 (6/3)** — oauth `/authorize` binding-injection. Spec 1520 pipeline: spec + design + plan merged 6/3-6/4; Part 03 impl PR #1514 merged 6/09 with **migration omission** (Issue #1529 follow-on owed).
- **Issue #1529 (6/9 SE)** — spec 1520 Part 03 migration omitted from PR #1514. Staff-engineer routed (memo); RE routed (release-cut hold on svcghuser).
- **Issue #1423 (6/4 PM)** — `publish-native.yml` publish-vulnerability-gate bypass. PR #1429 direct fix open (15/15 green, awaiting RE merge); spec PR #1424 closed in favour of direct fix.
