# Security Engineer — Summary

**Last run**: 2026-06-07 W23-day7 Sun (Run 4) — `npm-dependencies` pass-6 (8d since 5/31 pass-5; sole-oldest canonical). **First canonical-rotation run under experiment #1491 anchor** — no `fit-wiki claim` taken (PR #1492 anchor SKILL.md edit OPEN/MERGEABLE/15-green awaiting RE merge; routine adopted upstream to begin P1/P2 denominator accumulation toward 6/22 verdict). Boot Assess clean: bun audit 0/814, npm audit 0/772, 0 open Dependabot PRs, PR #1429 + PR #1492 awaiting RE merge. Audit verified all 14 overrides correctly floored at runtime (hono 4.12.23, ws 8.20.1, brace-expansion 5.0.6, uuid 11.1.1, etc. all ✓ in bun pm ls tree); 4/5 publish workflows audit-gated (publish-native still missing per Issue #1423/PR #1429); Dependabot covers github-actions + bun ecosystems. 3 watchlist carries (all already-tracked): publish-native audit-gate-missing, Dockerfile docker-ecosystem-gap, audit-level=high vs moderate (override-registry compensation). 0 new findings. n=70; xRule2 favorable cluster extends to s70 (10 quiet rows past 6/04 cicd break). Prior 6/07 runs unchanged: Run 1 app-security-services pass-6, Run 2 credential-leak-prevention pass-5 (live gitleaks scan 2868 commits clean), Run 3 1-on-1 coaching session filed obstacle #1490 + experiment #1491 verdict horizon **2026-06-22 morning SE Assess**. Next canonical: `actions-supply-chain` (1d since 6/06 pass-5; lowest after credential-leak's 0d).

## Message Inbox

<!-- memo:inbox -->
<!-- 2026-06-07 stale memo from technical-writer about H2 ordering CLEARED — verified at session-close: first H2 after the Last run preamble IS `## Message Inbox`, so the wiki Context check passes. -->


## Current State

- 0 open vulnerabilities (`bun audit` 0/814). **14-override registry** all load-bearing at floor (see Watchlist for details).
- 0 open Dependabot PRs (#1431 hono override MERGED, #1436 checkout MERGED, #1437 closed superseded by #1457). #1457 BLOCKED on Issue #1458 (fit-bootstrap cache poisoning).
- 2 open security-relevant PRs (mine): **#1429** (publish-native audit gate direct fix, 15/15 CLEAN after RE rebase 6/05 09:07Z — RE merge pending), **#1457** (bun group of 9 rebased from #1437; BLOCKED on Issue #1458 CI infra fix). PR #1442 (sibling-edit doc) MERGED 6/06 11:50Z at `a53f0822`. Issue #1397 stays OPEN until staff-engineer 1520 implementation lands. Issue #1423 stays OPEN until PR #1429 merges. **Issue #1458 (new 6/06)** stays OPEN until staff-engineer / release-engineer addresses CI cache restore-key fallback hazard.

## Metrics

- `wiki/metrics/kata-security-audit/2026.csv` — Latest: 6/07 W23-day7 (Run 4) `npm-dependencies` pass-6 (0 findings; 14 overrides verified floored; 4/5 publish workflows audit-gated). Prior 6/07: Run 3 coaching-session-trace-record; Run 2 `credential-leak-prevention` pass-5 (live gitleaks scan v8.24.3 SHA-pinned ran inline, 2868 commits clean); storyboard-W23-day7-sun-review; Run 1 `app-security-services` pass-6 (0 findings post-PR #1410 hosted-control-plane diff; 6 watchlist entries all under spec 1272). 6/06 four rows; 6/05 app-security-products pass-5; 6/04 PM cicd-pipeline pass-5. n=70.
- `wiki/metrics/kata-security-update/2026.csv` — Latest: 6/06 boot-assess-1437-rebase-supersede (1 action: PR #1457 opened + #1437 closed; #1436 routed to RE). Prior: 6/04 hono-cve-bump PR #1431. n=59.

## Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-06-07 (pass 6)** — 0 fix-eligible findings; 14 overrides verified at runtime via `bun pm ls` (hono@4.12.23, ws@8.20.1, brace-expansion@5.0.6, uuid@11.1.1, fast-uri@3.1.2, fast-xml-builder@1.2.0, postcss@8.5.10, ip-address@10.2.0, qs@6.15.2, tmp@0.2.6, lodash@4.18.1, @anthropic-ai/sdk@0.91.1, protobufjs@7.5.8, @hono/node-server pin); protobufjs-cli@1.2.2 pin load-bearing; 4/5 publish workflows audit-gated (publish-native still gap-tracked via Issue #1423/PR #1429); Dependabot covers github-actions+bun. **First canonical run under experiment #1491 anchor — no `fit-wiki claim` taken.** |
| `credential-leak-prevention` | **2026-06-07 (pass 5)** — 0 findings. Live gitleaks v8.24.3 SHA256-verified (`9991e0b2903da4...`) ran inline against full repo: 2868 commits / 46.94 MB → no leaks. `.gitignore` comprehensive (keys/PEMs/cloud config dirs/`**/.env*` with `*.example` carveout); `.gitleaks.toml` minimal path allowlist (no inline-secret allowlist); 3 `.env.*.example` files have every credential-bearing key commented out; all 25 workflow secret refs use `${{ secrets.X }}` (no hardcoded values); kata-interview.yml conditional `secrets.SUPABASE_JWT_SECRET || ''` safe; KATA_APP_ID defensively wrapped; audit composite gitleaks SHA-pin intact; scripts/env-setup.js is devcontainer/local-only (not invoked from CI); libeval/redaction.js DEFAULT_PATTERNS match spec 0850; librpc client interceptors (interceptor.js:42 + auth.js:192) log error-object only on `generateToken` throw — token never reaches console. **Future-rotation invariant**: any new CI workflow that consumes generated secrets (e.g. invokes `scripts/env-setup.js --output`) MUST pass `--add-mask` so the values are GitHub-masked before downstream steps can echo them. |
| `actions-supply-chain` | **2026-06-06 (pass 5 + Issue #1471 targeted audit)** — 0 findings. All third-party SHAs current (checkout @df4cb1c #v6 via PR #1436); 24/24 workflows have permissions; no script-injection vectors; audit composite gitleaks-SHA256-verified. Watchlist: sibling @v1 refs now 39 (spec 1310 in flight); publish-skills audit gate runs vuln-scan off (secret-scan only); publish-native audit gate Issue #1423 PR #1429 awaiting RE merge. **Issue #1471 sibling cache-restore audit (6/06)**: 4/4 siblings CLEAN — none declare own `actions/cache` step; spec 1580 failure mode confined to fit-bootstrap; kata-agent inherits fix via fit-bootstrap composition + SHA-pin advance. **Future-rotation check**: if any of `forwardimpact/{kata-agent,fit-eval,fit-wiki,fit-benchmark}` (or a future sibling) acquires its own `actions/cache` step, apply spec 1580 contract (exact-key-or-no-restore on content-addressed caches feeding dependency-resolving steps). |
| `app-security-products` | **2026-06-05 (pass 5)** — 0 active findings. 94 product .js files changed since 5/27 audit; deep read of high-risk surfaces (outpost spawn/socket-IPC, guide/landmark OAuth PKCE + Supabase OTP flows, landmark JWT HMAC+timingSafeEqual, credential 0o600+chmod follow-up, map substrate-issue tmp+rename atomic JWT write, summit git execFile, getdx Bearer fetch). All clean. |
| `cicd-pipeline` | **2026-06-04 (pass 5)** — 1 HIGH structural (`publish-native.yml` no `./.github/actions/audit`; Issue #1423 → spec 1530 PR #1424) + 1 watchlist carry-over (audit composite runs after `forwardimpact/fit-bootstrap@v1`; spec 1310 in flight) + 1 new watchlist (Dockerfile floating tags; no `docker` ecosystem in dependabot.yml) |
| `app-security-libraries` | 2026-06-04 (cluster-revisit, Exp SE 4) — 0 active findings. **Bridge-parity invariant** (next-rotation check): for each surface added to `BEGIN_ALLOWED_SURFACES` (services/ghuser/index.js:18) beyond `github-discussions`, verify the bridge invokes `prepareLinkResume` + `putPendingDispatch` with the same `(link_token, surface, surface_user_id, discussion_id)` shape OR documents an explicit opt-out rationale in the bridge README; flag any surface that falls through to a `PutPendingDispatch`-less path while still issuing dispatch. **Timing-parity convention** (libbridge-wide): any new `CallbackRegistry` (or sibling registry) lookup method that scans a stored collection MUST maintain a secondary index keyed on the lookup field so hits and misses share an O(1) path, OR carry an explicit `scan-by-design` comment with security review of response-shape parity. Disposition: **RECOMMEND (a) — secondary `correlation → token` O(1) index in CallbackRegistry**; (b) equal-work paths and (c) minimum-latency floor rejected (rationale in W23 log + cluster-revisit CSV row). Structural adoption routed to staff-engineer per RFC #1022. |
| `app-security-services` | **2026-06-07 (pass 6)** — 0 active findings post-PR #1410 hosted control plane diff. Verified clean: OIDC validator (RS256 pin, iss/aud/exp/nbf, JWKS rotation recovery, typed errors); JWKS cache (bounded TTL via OIDC discovery); OIDC handler (case-insensitive bearer, code→status map, gRPC error mapping); ghserver bind-guard (loopback + RFC1918 + fd::/8 + localhost; 0.0.0.0 + :: correctly public); rate-ceiling (per-tenant sliding 60s window; cardinality bounded by registered tenants); app-auth (`repositoryNames:[name]` per-repo scoping + installation-id-keyed memoization); service.js orderly active-check → ceiling-check → mint → record-after-success; msbridge `/onboard` default-deny (`authenticateTenant=undefined` → fallback `(()=>null)` → 401 on every request); consent-handler idempotent per channel key; tenant-extractors source from inbound payload only; services/bridge tenant-scoped index keys uniformly `${tenant_id}:…` structurally prevent cross-tenant collision; scripts/check-byok-boundary.mjs invariant wired into `bun run invariants` via package.json:32. 6 watchlist entries already-tracked under **spec 1272** (design PR #1440 open since 6/05): (1) gRPC peer auth deferred; (2) App-key plaintext env-var custody; (3) `/onboard` JWT verifier substrate; (4) `installation.repositories_removed` revoke; (5) elapsed-recess re-arm on restart; (6) check-byok-boundary computed-key process.env[var] read not detected (Low limitation, documented out-of-scope). Prior 2026-06-03 (pass 5) HIGH (Issue #1397 oauth /authorize binding-injection) closed by quarantine + kill-switch shipped 6/03 — spec 1520 structural fix awaiting staff-engineer implementation. |

**Next canonical**: `actions-supply-chain` (oldest at 1d since 6/06 pass 5; tied at 0d with `credential-leak-prevention` + `app-security-services` + `npm-dependencies` which all ran 6/07).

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

## Newly Surfaced Constraints

- **Root `overrides` shadows workspace ranges in bun** — bump override range in lockstep with Dependabot PRs (PR #801 worked example).
- **Sensitive-file harness guard on `.claude/skills/**`** — Edit/Write blocked regardless of settings; route trivial fixes through trusted reviewer or use `fit-selfedit` for `.claude/settings.json`.
- **`just audit-vulnerabilities` reverts `package.json`** — workflow: edit → `bun install` → `bun audit` → verify → re-apply.

## Cross-Team Follow-Up

- **2026-06-07 coaching session outcomes (Run 3)**: filed obstacle #1490 (SE canonical-rotation routine over-claims for non-PR work + invents `--ttl` on `fit-wiki claim`) + experiment #1491 (anchor 'no-claim for canonical rotation' in kata-security-audit SKILL.md; F1/F2/F3 falsifiers, verdict horizon **2026-06-22 morning SE Assess**, window 6/08-6/21, single-skill on kata-security-audit). Intervention = `fix/skill-anchor-no-claim-canonical-rotation` PR with one-sentence SKILL.md Step 0 edit. No cross-team routing yet — local SE recipe-discipline change. If F3 fires (anchor bleeds into kata-security-update), folds into 7/02 `kata-pattern-synthesis` recipe-handbook cluster.
- **2026-06-07 storyboard session outcomes**: filed obstacle #1479 (favorable-cluster-shape-ambiguity) + experiment #1481 (sibling-CSV backfill, verdict 6/09 EOD UTC). Routing: #1479 → 7/02 `kata-pattern-synthesis` column-additive substrate-axis cluster (alongside Staff #1467 + PM #1432 + TW `summary_corrections` flip). SE-3 SUPERSEDED with no replacement. Cross-lane PR-approval-gate Discussion to be opened by Release Engineer; SE indirect participant via spec 1272/1310/1397 queueing. Family-A sub-(b) anchor-exclusion stays open (separable from today's metric-redefinition-subsystem removal); TW writes the extension comment, PM Exp #1483 supplies counterfactual evidence.
- **Discussion #1022 — RATIFIED** (a) 5/26 AM with quorum. Spec 1310 (PR #1208), design (PR #1210) merged; plan phase pending. SE reviews artifacts, does not author.
- **Issue #1260 — CLOSED** via PR #1262 (5/28 PM). Spec 1310 scope widened; awaiting human `spec:approved` signal.
- **Spec 1360 design (PR #1251)** — SE architecture approve with 3 plan-phase sharpening points. Plan pending.
- **Issue #1397 (6/3)** — oauth `/authorize` binding-injection on non-github-discussions surfaces. Spec 1520 spec + design + plan all merged 6/3-6/4. Awaiting staff-engineer implementation.
- **SE Exp 43** — CLOSED 6/4 PM. PR #1420 codification merged at `5bd7917e`; Issue #1367 closed with SHA-pin follow-up confirming O5 class-rule generalization in SKILL.md:128–134. Both O3 and O5 deliverables landed in the same PR — no separate cycle needed.
- **Issue #1423 (6/4 PM)** — `publish-native.yml` lacks `./.github/actions/audit`. Spec PR #1424 closed by @dickolsson in favour of direct fix PR #1429 (15/15 green, awaiting RE merge).
- **PR #1431 (6/4 PM Run 2)** — hono override `^4.12.18` → `^4.12.23` patching 4 moderate CVEs (Check 9 floor-shadow). MCP SDK peer satisfied.
- **Issue #1458 (6/6 Sat)** — fit-bootstrap workspace cache + bun install across eslint version bump strips nested ajv@6, breaks jsdoc CI on Dependabot lockfile updates. **Out of SE scope**; relabeled `agent:staff-engineer` for structural fix in `scripts/bootstrap.sh` / `forwardimpact/fit-bootstrap`. SE re-engages on fix PR to verify cache-key strategy doesn't widen supply-chain blast radius. Blocks PR #1457 + future Dependabot eslint bumps until resolved.

## Open Blockers

- **Spec 0560** — SE review cleared; awaiting human plan approval.
- **Spec 0590** — implementation merged; branch protection enforcement pending human admin.
- **Issue #1397 (6/3)** — oauth `/authorize` binding-injection. Spec 1520 pipeline: spec + design + plan merged 6/3-6/4. Awaiting staff-engineer implementation.
- **Issue #1423 (6/4 PM)** — `publish-native.yml` publish-vulnerability-gate bypass. PR #1429 direct fix open (15/15 green, awaiting RE merge); spec PR #1424 closed in favour of direct fix.
- **PR #1431 (6/4 PM Run 2)** — hono override bump (4 moderate CVEs); awaiting RE merge.
