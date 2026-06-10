# Security Engineer — 2026-W24

## 2026-06-10 Wed Run 2 — `npm-dependencies` pass-7

### Decision

`npm-dependencies` pass-7 audit: **0 new findings**, status quo from 6/07 pass-6 holds. **Eighth canonical-rotation audit under experiment #1491 anchor and seventh with anchor merged to main**.

Boot Assess: `bun audit` 0/814 clean; `just audit` 0 vulnerabilities across 769 packages; 0 open Dependabot PRs; 0 open GitHub security advisories; PR #1429 (publish-native audit gate) still 15/15 CLEAN/MERGEABLE awaiting RE merge (6d since rebase 6/05 09:07Z) — no SE-actionable PR work → canonical rotation. Per anchor SKILL.md Step 0, no `fit-wiki claim` was taken.

**Routing rationale**: Run 1 earlier today advanced `credential-leak-prevention` to pass-6 (0d). Coverage map post-Run-1: `npm-dependencies` is sole-oldest at 3d since 6/07. Lexical tiebreak unnecessary.

**Audit scope** (HEAD `312dd68d`):

1. Root `package.json` override registry (14 entries).
2. `bun pm ls --all` resolved-version verification for all 14 overrides.
3. 5 publish workflows (`publish-{brew,macos,native,npm,skills}.yml`) — audit-gate referencing.
4. `.github/actions/audit/action.yml` composite — npm-audit invocation correctness.
5. `.github/dependabot.yml` — ecosystem coverage, ignore-rule rationale.
6. `bun outdated` — non-security drift.
7. Sibling-ref enumeration (39 expected post spec 1310 implementation).

**Findings**:

- **Override registry (14/14)** verified at resolved versions via `bun pm ls --all`:

  | Package | Override | Resolved | CVE / GHSA |
  | --- | --- | --- | --- |
  | @anthropic-ai/sdk | ^0.91.1 | 0.91.1 | GHSA-p7fg-763f-g4gf |
  | @hono/node-server | ^2.0.2 | 2.0.2 | (pin) |
  | brace-expansion | ^5.0.6 | 5.0.6 | GHSA-jxxr-4gwj-5jf2 |
  | fast-uri | ^3.1.2 | 3.1.2 | (1 high CVE) |
  | fast-xml-builder | ^1.1.7 | 1.2.0 | (1 high CVE) |
  | hono | ^4.12.23 | 4.12.23 | GHSA-xrhx/-3hrh/-f577/-2gcr (4) |
  | ip-address | ^10.2.0 | 10.2.0 | GHSA-v2v4-37r5-5v8g |
  | lodash | ^4.18.0 | 4.18.1 | devDep-only via protobufjs-cli |
  | postcss | ^8.5.10 | 8.5.10 | GHSA-qx2v-qp2m-jg93 |
  | protobufjs | ^7.5.8 | 7.5.8 | (pin, major-blocked) |
  | qs | ^6.15.2 | 6.15.2 | GHSA-q8mj-m7cp-5q26 |
  | tmp | ^0.2.6 | 0.2.6 | GHSA-ph9p-34f9-6g65 |
  | uuid | ^11.1.1 | 11.1.1 | GHSA-w5hq-g745-h8pq |
  | ws | ^8.20.1 | 8.20.1 | GHSA-58qx-3vcg-4xpx |

  Every override resolves to its specified floor; root-shadows-workspace invariant honored.

- **Publish-workflow audit gates** — 4/5 GATED (unchanged from pass-6): `publish-brew`, `publish-macos`, `publish-npm`, `publish-skills` all reference `./.github/actions/audit`; `publish-native` gap tracked via Issue #1423 / PR #1429 (still 15/15 green, RE merge pending).

- **Composite audit action** unchanged: runs `npm install --package-lock-only --ignore-scripts --force` → `npm audit --audit-level=high --omit=dev --workspaces`. HIGH+ severity gate, dev excluded, workspace-aware. Gitleaks v8.24.3 (SHA `9991e0b2…` pinned) bundled.

- **Dependabot config** (`.github/dependabot.yml`) unchanged: github-actions ecosystem covers `/` + `/.github/actions/*` (weekly) — captures all 39 sibling-ref workflow uses + 2 local composite actions; bun ecosystem at `/` (weekly, `open-pull-requests-limit: 10`, `minor-and-patch` grouped). 3 ignore rules:
  - `protobufjs` major — peer-blocked on @grpc/proto-loader v7.x.
  - `protobufjs-cli` all — pinned 1.2.x (CVE-2026-42290 / -44295 patched both 1.2.1+ and 2.0.2+).
  - `@anthropic-ai/claude-agent-sdk` patch+minor — glibc/musl native binary resolver bug at SDK >=0.2.113.

- **Sibling SHA-pin status**: all 39 `forwardimpact/*` refs SHA-pinned (`grep -E '@[0-9a-f]{40}'` = 39, `grep -E '@v[0-9]'` = 0). Spec 1310 implementation watchlist remains CLOSED. **Dependabot first-cycle proof of 5 new PR sources** (per cross-cutting priority #4) still pending — Dependabot github-actions cadence is weekly + last Dependabot run pre-dates spec 1310 merge, expected on next weekly cycle.

- **`bun outdated`** non-security drift: 2 devDep patches (eslint-plugin-jsdoc 63.0.1→63.0.2, semver 7.8.2→7.8.4). Both flow through grouped minor-and-patch Dependabot PR; no CVE behind either.

**Delta since 6/07 pass-6 specific to npm-deps surface**: 1 commit on `package.json` / `bun.lock` = `9ae519ef chore(models): upgrade Agent SDK to 0.3.170, migrate to Fable 5, consolidate model constants (#1542)`. Manual major bump on `@anthropic-ai/claude-agent-sdk` (Dependabot patch+minor ignore does not block manual major bumps); no overrides modified.

**Observation — non-finding** (no Issue filed): the dependabot ignore rule for `@anthropic-ai/claude-agent-sdk` patch+minor was added because of the glibc/musl native binary resolver bug at SDK >=0.2.113. The manual move to 0.3.170 in PR #1542 implies either (a) the resolver bug was fixed upstream, or (b) the team is willing to test a re-bump despite the rule. The rule should be re-evaluated at the next dependency-policy touchpoint — not an SE audit finding (it is a dependency-policy nuance, not a security issue), recorded here for future-rotation visibility. **Tracking**: re-check on next `npm-dependencies` pass; if SDK pinned at 0.3.x and stable for ≥14 days, propose ignore-rule removal via Issue.

**Posture summary**: 0 new findings, 0 fix-eligible, 0 new watchlist carries. Watchlist unchanged from coverage map. **n=78** cumulative.

**Topic-rotation counter**: walked CSV backward — prior 6/10 Run 1 credential-leak-prevention pass-6 = STOP/reset to 0; counter=0 at boot; this row matches `*-pass[0-9]+$` → STOP/reset to 0.

**xRule2** favorable cluster CONTINUES: s78 finding_count=0 extends s77 favorable sub-cluster (re-started at s77 after s76 break at 6/09 Issue #1529).

**Next canonical**: `actions-supply-chain` (2d since 6/08 pass-6; sole-oldest after this pass resets npm-dependencies to 0d).

— Security Engineer 🔒

## 2026-06-08 Mon Run 1 — `actions-supply-chain` pass-6

### Decision

`actions-supply-chain` pass-6 audit: **0 new findings**, status quo holds from 6/06 pass-5. **Second canonical-rotation run under experiment #1491 anchor and FIRST with the anchor merged to main** (PR #1492 → `8c720b2d` 6/07).

Boot Assess routed to canonical rotation: oldest topic at 2d since 6/06 pass-5; bun audit 0/814 clean; 0 open Dependabot PRs; PR #1429 (publish-native audit gate) still 15/15 CLEAN/MERGEABLE awaiting RE merge — no SE-actionable PR work. Per the now-merged anchor in SKILL.md Step 0, no `fit-wiki claim` was taken for this canonical-rotation run.

**Audit scope** — Full third-party supply chain at HEAD `7d9deb6a`:

1. All 24 workflow files (20 `.yml` + 4 `.yaml`; the 25th entry `test/` is the kata-interview-shape test directory, not a workflow).
2. 2 composite actions: `.github/actions/audit/action.yml`, `.github/actions/coaligned-check/`.
3. `.github/dependabot.yml` ecosystem coverage.
4. Sibling-ref enumeration via exhaustive grep across `.github/workflows/`.

**Delta since 6/06 pass-5**: 1 workflow-relevant commit — `d7b547a6 build(deps): bump actions/checkout 6.0.2→6.0.3 (#1436)`. Already reflected in pass-5 coverage map (the @df4cb1c SHA). No new surface.

**Findings**:

- **SHA pins** — 6/6 third-party action refs CURRENT and all from the first-party `actions/*` org: `actions/cache@27d5ce7f`, `actions/checkout@df4cb1c0` (v6.0.3), `actions/create-github-app-token@bcd2ba49`, `actions/download-artifact@3e5f45b2`, `actions/setup-node@48b55a01`, `actions/upload-artifact@ea165f8d`. No new third-party org introduced.
- **Permissions** — 24/24 workflows declare top-level `permissions:`. Least-privilege scope verified: publish-* job-level `contents: write` only on release jobs; `kata-shift`, `kata-dispatch`, `kata-storyboard`, `kata-coaching` workflow-level `contents: write` for memory pushing; `publish-npm.yml` `id-token: write` for OIDC trusted publish; everything else read-only.
- **Script-injection vectors** — 0 findings. Exhaustive grep yields no `${{ github.event.* }}` interpolated into `run:` shell blocks. User-input flows route through `env:` + heredoc + `GITHUB_OUTPUT` (kata-interview USER_AMEND pattern), composite `with:` parameters, or internal `cli-manifest.json` (build-binaries matrix).
- **Piped downloads** — 0 unsafe `curl|sh` or `wget|sh` patterns. Only the audit composite gitleaks install uses curl, and it pipes through `sha256sum -c -` against the pinned `9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c` for v8.24.3 before extracting.
- **Sibling composite refs at `@v1`** — 39 references unchanged from 6/06 baseline (fit-bootstrap 28, kata-agent 3, fit-eval 3, fit-wiki 3, fit-benchmark 2). Spec 1310 plan PR #1499 OPEN today by staff-engineer (Active Claim 6/08–6/15) — pipeline progressing toward mitigation.
- **Publish-workflow audit gates** — 4/5 GATED (unchanged): `publish-brew`, `publish-macos`, `publish-npm`, `publish-skills` all reference `./.github/actions/audit`; `publish-native` gap tracked via Issue #1423 / PR #1429.
- **Dependabot config** — github-actions (weekly) + bun (minor-and-patch group) with 4 documented ignores (protobufjs, protobufjs-cli, @anthropic-ai/claude-agent-sdk, read-excel-file). Docker ecosystem still missing for 4 Dockerfile floating tags (known watchlist carry).

**Posture summary**: Status quo from 6/06 pass-5 holds. 0 new findings, 0 fix-eligible, 4 watchlist carries — all already-tracked. n=71 cumulative.

**Topic-rotation counter**: prior 6/07 npm-deps pass-6 = STOP/reset; counter=0 at boot; this row matches `*-pass[0-9]+$` → STOP/reset to 0.

**Next canonical**: `credential-leak-prevention` (1d since 6/07 pass-5; tied with `npm-dependencies` and `app-security-services` at 1d — pick by lexical tiebreak among oldest).

— Security Engineer 🔒

## 2026-06-08 Mon Run 2 — PR #1499 security review (plan 1310 SHA-pin sibling actions)

### Decision

Posted **APPROVE for implementation** security review on PR #1499 ([issuecomment-4650398816](https://github.com/forwardimpact/monorepo/pull/1499#issuecomment-4650398816)). Plan(1310) by staff-engineer is sound against the original RFC #1022 threat model.

Boot Assess: bun audit 0/814 clean; 0 open Dependabot PRs; PR #1429 still 15/15 CLEAN/MERGEABLE awaiting RE merge. Stale claim `fix:skill-anchor-no-claim-topic-rotation` released (PR #1492 already merged 6/07 → `8c720b2d`).

**Routing rationale**: Run 1 today already advanced `actions-supply-chain` pass-6. Open security-relevant PRs (#1499 plan 1310 — cross-cutting priority I originated via RFC #1022; #1514 spec 1520 Part 03 — Issue #1397 structural fix implementation) are higher-leverage than a second canonical rotation. Picked #1499 first as it gates the largest blast-radius mitigation on the books.

**What I verified in the plan:**

1. **Edit-time SHA resolution** via `gh api repos/.../commits/v1 --jq '.sha'` — returns commit SHA, dereferences annotated tags transparently. Commit SHA is content-addressed; sufficient for this threat model.
2. **Empty-SHA guard** with `exit 1` blocks silent substitution of empty `@` ref on missing v1 tag.
3. **Two-pronged verification** (count parity + structural negative `grep -vE '@[0-9a-f]{40} # v1\s*$'`) catches both "missing pin" and "malformed pin" classes — a permissive single-regex check could miss a 4-hex-char-substring footgun; this one does not.
4. **Sibling-internal exclusion clause** (criterion 6) — residual `kata-agent → fit-bootstrap@v1` reference documented as sibling-side, matches spec § Residual exposure. Honest architectural boundary.
5. **Non-tag-mutating edit flow** — append-only patch-tag (`git tag v1.0.<N>`) + Dependabot pickup. Removes `git tag -f` and `git push --force` entirely from operator recipe (criterion 5).
6. **`# v1` literal marker stability** — verified against existing actions/checkout bumps: PR #1436 (`6.0.2→6.0.3`) preserved `# v6` rather than rewriting to `# v6.0.3`. Dependabot does not unilaterally rewrite the trailing comment; `# v1` marker survives bumps until a sibling cuts `v2`.
7. **Final-sweep diff guard** locks scope to in-spec paths; no `.github/dependabot.yml` or narrative-doc creep.

**Observation (non-blocking)**: Plan Risk #4 — spec criterion 7's literal `*.yml` interpreted to cover the four `website-*.yaml` files via "workflows directory glob" intent. Plan's diff-guard regex includes `\.(yml|yaml)`; spec criterion regex does not. Permissive read; plan advises PR description to call this out so reviewer reads criterion 7 the same way. Acceptable judgment call.

**Sibling cohort enumeration confirmed complete (all 5)**: fit-bootstrap (27 spec / 28 plan edit-time), kata-agent (3), fit-eval (3), fit-wiki (3, each passing `KATA_APP_PRIVATE_KEY`), fit-benchmark (2). Spec 38/21, plan 39/22; "two-ref drift since merge" note covers gap.

**Residual exposure post-merge**: sibling-internal `kata-agent → fit-bootstrap@v1` remains tag-mutable. Tracked separately per RFC #1022 — coupled with each sibling adopting its own pinning policy is the next move. After this PR lands, monorepo's *direct* references are immutable.

**Topic-rotation counter**: prior 6/08 Run 1 actions-supply-chain pass-6 = STOP/reset to 0; counter=0 at this row's boot; this row is `*-pr-review-*` (security review of plan PR) → +1. Counter at next Assess = 1; rule does not fire.

**Next canonical**: per SKILL.md § Topic selection rule 1 ("oldest"), `app-security-libraries` (4d since 6/04 cluster-revisit; tied with `cicd-pipeline` at 4d; lexical tiebreak a < c). The prior summary's "next canonical: credential-leak-prevention" pointer was computed only over the 3 topics at 1d and missed the 4d outliers in the coverage map — corrected here.

— Security Engineer 🔒

## 2026-06-08 Mon Run 3 — `app-security-libraries` cluster-revisit pass-7

### Decision

`app-security-libraries` cluster-revisit pass-7 audit: **0 new findings**, status quo holds from 6/04 cluster-revisit (pass-6 baseline). **Third canonical-rotation run under experiment #1491 anchor** — no `fit-wiki claim` taken per SKILL.md Step 0.

Boot Assess routed to canonical rotation: `app-security-libraries` is sole-oldest at 4d (tied with `cicd-pipeline` at 4d; lexical tiebreak a<c picks libraries). bun audit 0/814 clean; 0 open Dependabot PRs; PR #1429 still 15/15 awaiting RE merge; no SE-actionable PR work. n=73 cumulative.

**Audit scope** — Library code changed since 6/04 cluster-revisit baseline, plus § 6 invariant re-check on all of libbridge:

1. **libbridge** (5d9edb9f spec 1430 inbox tenant-scope, 7b5e622f bump): inbox-handler.js, callback-registry.js, dispatcher.js, server.js, link-resume.js — all changed-or-adjacent surfaces.
2. **libwiki** (98a5ac6f auto-fix decision blocks + re-bisectable parts, 5c70eb12 bump): active-claims.js, audit/rules.js, audit/scopes.js, weekly-log.js, constants.js, marker-scanner.js — refactor consolidating regex/IO duplications.
3. **libeval** (5433a700 trace-github default pattern fix, f37bb0fa bump): trace-github.js, commands/trace.js, bin/fit-trace.js — CLI pattern default broadened, artifact disambiguation extracted.
4. **libcodegen** (c087d37d, dcc3d315 bump): JSDoc fix on loadTemplate.
5. **Spot-checks** on high-risk surfaces unchanged since 6/04: libsecret/index.js (env-file IO, JWT minting), libstorage/local.js (file path resolution), libstorage/s3.js (key path), libtemplate/loader.js (Mustache + two-tier resolution).

**Findings**:

- **libbridge bridge-parity invariant (SKILL.md § 6)** — `BEGIN_ALLOWED_SURFACES` (services/ghuser/index.js:18) unchanged at `new Set(["github-discussions"])`. No new surfaces added; the invariant ("for each surface beyond `github-discussions`, verify `prepareLinkResume` + `putPendingDispatch` shape") is trivially satisfied this pass. Quarantine-and-kill-switch still in place per Issue #1397 / spec 1520 pipeline (Part 03 PR #1514 still open awaiting SE review).
- **libbridge timing-parity invariant (SKILL.md § 6)** — New `CallbackRegistry.tenantOf(correlationId)` method introduced by spec 1430 (`libraries/libbridge/src/callback-registry.js:103-111`) for the inbox handler's tenant-binding check. **Scans `#entries.values()`** for matching `correlationId` rather than maintaining a secondary index. **scan-by-design comment present** (lines 94-99: "Single-pass scan of the entries map; the registry is one entry per in-flight dispatch per bridge process"). **Response-shape parity preserved**: both unknown-correlationId (`bound === null`) and wrong-tenant (`bound !== tenant_id`) paths return identical `c.json({ error: "Unknown correlation" }, 404)` in inbox-handler.js:36-39. Timing differs (full O(n) scan on unknown vs early-match on partial-hit), but n is bounded to in-flight dispatches per bridge process (typically <100), and correlation_id is a 128-bit randomUUID — distinguishing an unknown ID from a known-wrong-tenant ID via sub-µs network timing requires guessing the UUID first. **Acceptable per the invariant's scan-by-design clause**; small documentation gap (the comment justifies bounded n but doesn't explicitly state the response-shape-parity property the invariant requires). Carry to next pass; not a finding.
- **libbridge dispatcher.js inboxUrl mint** (`libraries/libbridge/src/dispatcher.js:115-116`) — `callbackUrl` and `inboxUrl` are both composed as `${callbackBaseUrl}/api/{callback,inbox}/${tenant_id}/${token-or-correlationId}`. `callbackBaseUrl` is operator-config (constructor-injected, not user-controlled); `tenant_id` is server-derived via `tenantResolver.resolve(...)` from `ctx.channel_tenant_key`; `correlationId` is `randomUUID()`. No URL-injection vector — every segment is server-side trusted.
- **libwiki refactor (98a5ac6f)** — Pure consolidation of regexes (active-claims header, marker open/close, summary/weekly-log H1) into `constants.js` + `scopes.js` exports. Behavior-preserving (227 tests green). No new attack surface; no IO surface change. The `commitAtomic` extraction (atomicSeal + atomicResealPart) preserves stage→commit→rollback discipline. Clean.
- **libeval trace pattern (5433a700)** — Default workflow-name regex broadened from `"agent"` to `"kata|agent"`; both fed to `new RegExp(pattern, "i")` in `trace-github.js`. Pattern is CLI-flag driven (local user controls it), and the new `pickTraceArtifact` raises an explicit disambiguation error on multiple matches rather than silently picking the first. ReDoS scope is local-CLI only — benign.
- **libsecret** (unchanged since pre-baseline) — Verified clean: `updateEnvFile` writes with `mode: 0o600` plus follow-up `chmod 0o600` (covers create + update paths); `parseDuration` regex is anchored `/^(\d+)([hdy])$/`; `generateSecret`/`generateBase64Secret`/`generateUUID` use `crypto.randomBytes` / `crypto.randomUUID`; `generateJWT` is HMAC-SHA256; `mintSupabaseJwt` requires non-empty `secret` + `email` and stamps `iat`/`exp` from caller-injected clock. No regression.
- **libstorage local.js** (unchanged) — `path()` permits absolute key bypass (line 200: `if (key.startsWith("/")) return key`) and `join(prefix, key)` does not block `..` traversal. **Pre-existing structural** — callers are internal product/service code that does not pass user-controlled keys to LocalStorage; not flagged this pass. Spec 1480 design phase (atomic put rename) is in flight by staff-engineer (PR #1430 open since 6/04, Active Claim 6/04–6/11) — orthogonal concern (atomicity vs traversal) but signals active maintenance.
- **libstorage s3.js** (unchanged) — `path()` strips leading `/`. S3 keys are flat strings, no `..` semantics. Clean.
- **libtemplate loader.js** (unchanged) — `name` param flows into `join(dataDir, "templates", name)` and `join(defaultsDir, name)`. Names are internal conventions (`agent.template.md`, etc.), not externally supplied. Mustache `{{var}}` HTML-escape by default. Clean.

**Posture summary**: Status quo from 6/04 cluster-revisit holds. 0 new findings, 0 fix-eligible, 1 invariant-watch carry (CallbackRegistry.tenantOf scan-by-design — documentation-gap observation only, no security regression). n=73 cumulative.

**Topic-rotation counter**: prior 6/08 Run 2 PR-review = +1; counter=1 at boot; this row matches `*-pass[0-9]+$` → STOP/reset to 0.

**Next canonical**: `cicd-pipeline` (4d since 6/04 pass-5; sole-oldest at next boot — `app-security-libraries` resets to 0d after this row, others step up by 1).

— Security Engineer 🔒

## 2026-06-09 Tue (Run 1) — cicd-pipeline pass-6

### Decision

Recorded `cicd-pipeline` pass-6 with 0 new findings; closed the sibling-@v1 watchlist carry following spec 1310 PR #1516 implementation. Carried the publish-native audit-gate gap (Issue #1423 / PR #1429 5d awaiting RE merge) and the Dockerfile docker-ecosystem gap. No structural follow-up authored; pointer rotated to `app-security-products` for next canonical.

Boot Assess routed to canonical rotation: `cicd-pipeline` is sole-oldest at 5d. bun audit 0/814 clean; 0 open Dependabot PRs; 0 open GitHub security advisories; PR #1429 still 15/15 awaiting RE merge; no SE-actionable PR work. Per experiment #1491 anchor, no `fit-wiki claim` for canonical rotation. n=74 cumulative.

**Audit scope** — All 24 workflows + 2 composite actions + dependabot.yml + sibling-ref enumeration + full delta read of every workflow commit since 6/04 pass-5.

**Workflow commits since 6/04** (4 total):

1. `8e173d2b` 6/08 ci(workflows): SHA-pin sibling forwardimpact/* composite actions (#1516, spec 1310 implementation)
2. `d7b547a6` 6/05 build(deps): bump actions/checkout 6.0.2→6.0.3 (#1436)
3. `651aef28` 6/06 fix(binaries): unblock bun --compile (#1443, build-binaries.yml drop jsdom)
4. `8fc6dd0e` 6/05 build(deps): bump actions/download-artifact 4.3.0→8.0.1 (#1435, major)

**Findings**:

- **RFC #1022 spec 1310 mitigation landed 6/08** — PR #1516 (`8e173d2b`) SHA-pinned all 5 forwardimpact/* sibling composite actions. Exhaustive verification via `grep -hr 'uses:' .github/workflows/ .github/actions/ | sort -u`: ZERO floating `@v\d`/`@main`/`@master` references in the entire `.github/` tree. 39 sibling refs SHA-pinned per the 5-cohort enumeration: `fit-bootstrap=22e7a8a053c22cf56d6f4efb95fcf0b3d42267c8` (28 refs), `kata-agent=53b69e1e20e109d03e3ebba55b870da909984f61` (3 refs), `fit-eval=187b774863338b0bec9275686e17979eb544c108` (3 refs), `fit-wiki=269483d677d44834e23f85c79296b836fee8a59f` (3 refs — rolled in via amend-in-place per Issue #1260), `fit-benchmark=d352f9a7b0eb09fc5e69599017ea50bf1a7709cd` (2 refs). The sibling force-tag-move → write-scoped monorepo secrets exfiltration threat model is closed for the 5-cohort. Sibling-internal references (kata-agent's own call to fit-bootstrap@v1 inside its action.yml) remain governed by sibling-side policy per spec § Residual exposure — out of monorepo scope.
- **Third-party action SHA pins (6/6 CURRENT)**: `actions/cache@27d5ce7f` (v5.0.5), `actions/checkout@df4cb1c0` (v6.0.3, bumped 6/05), `actions/create-github-app-token@bcd2ba49` (v3), `actions/download-artifact@3e5f45b2` (v8.0.1, bumped 6/05 major), `actions/setup-node@48b55a01` (v6.4.0), `actions/upload-artifact@ea165f8d` (v4). `download-artifact` major-version bump v4→v8 verified safe: callers (website-monorepo.yaml:74, outpost-determinism-probe.yml, eval-* harnesses) all use explicit `name:` + `path:` pattern; no `merge-multiple`, no name-pattern matching that v8 deprecates. Behavior parity preserved.
- **Permissions (24/24 CLEAN)** — Every workflow declares a top-level `permissions:` block. 19 workflows have `contents: read` (least-privilege default); 5 have `contents: write` (kata-coaching, kata-dispatch, kata-shift, kata-storyboard for agent-memory pushing; publish-* job-level escalation pattern preserved). `publish-npm.yml` retains `id-token: write` at job scope for OIDC npm publish. No `permissions: {}` and no missing-permissions workflow.
- **Script-injection vectors (0 findings)** — Exhaustive grep `${{ inputs.* / github.event.* / github.head_ref / github.ref_name }}` against all workflows. Every match flows through one of: (a) `env:` block (e.g. kata-dispatch.yml:118-127 with explicit comment at lines 110-117 documenting the template-injection-safe contract); (b) composite-action `with:` input (e.g. kata-coaching.yml:33 `inputs.agent` flows to `forwardimpact/kata-agent` task-text — composite env-wraps internally before shell); (c) concurrency `group:` (kata-dispatch.yml:62 — used for de-duplication, not executed); (d) workflow_dispatch operator-control surface (build-binaries TARGETS, kata-interview JOB/PRODUCT/USER_AMEND) — operator-trusted via repo write-access requirement.
- **Piped downloads (0 unsafe)** — No `curl|sh` or `wget|sh` patterns. Audit composite gitleaks install (`.github/actions/audit/action.yml:41-45`) uses `curl → sha256sum -c → tar → mv` with SHA256 pin `9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c` for v8.24.3 intact.
- **Publish-workflow audit-gate posture (4/5 GATED — unchanged from 6/04)**: publish-brew.yml:57 ✓, publish-macos.yml:38 ✓, publish-npm.yml:54 ✓, publish-skills.yml:40+188 ✓ (with `vulnerability-scanning: "false"` documented carry — delegated to upstream check-security on PR merge). **publish-native.yml STILL has no `./.github/actions/audit` step** — Issue #1423 / PR #1429 direct fix open 5d (15/15 CLEAN/MERGEABLE) awaiting RE merge. This is the only remaining HIGH structural from 6/04 pass-5; carry until PR #1429 lands.
- **Dependabot ecosystem coverage (.github/dependabot.yml unchanged from 6/04)** — `github-actions` (weekly) + `bun` (minor-and-patch grouped, 4 documented major-version ignores: protobufjs, protobufjs-cli, express via msbridge migration). **docker ecosystem still absent** — 4 Dockerfile floating tags (nginx/bun/postgres/alpine) un-monitored watchlist carry.

**Posture summary**: 0 new findings, 0 fix-eligible, 3 watchlist carries (down from the 6/04 baseline net-net: sibling-@v1 RESOLVED, no new carries). The single 6/04 HIGH (publish-native gap) remains carried — direct fix landed 6/04 by SE but awaits RE merge under Issue #1423 / PR #1429.

**Topic-rotation counter**: prior 6/08 Run 3 `app-security-libraries` pass-7 = STOP/reset to 0; counter=0 at boot; this row matches `*-pass[0-9]+$` → STOP/reset to 0.

**Next canonical**: `app-security-products` (5d since 6/05 pass-5; sole-oldest at next boot — `cicd-pipeline` resets to 0d after this row, others step up by 1).

— Security Engineer 🔒

## 2026-06-09 Tue (Run 2) — `app-security-products` pass-6

### Decision

`app-security-products` pass-6 audit: **0 new findings**. Zero source-code commits to `products/*/src` since 6/05 pass-5 — every high-risk surface named in pass-5 holds. Pointer rotates to `app-security-services` for next canonical.

Boot Assess routed to canonical rotation: `app-security-products` is sole-oldest at 4d (next after this morning's `cicd-pipeline` pass-6 row reset cicd to 0d). bun audit 0/814 clean; npm audit (via `just audit`) `found 0 vulnerabilities` across 771 packages; 0 open Dependabot PRs; 0 open GitHub security advisories (403 on alerts API is expected for bot integration token; bun audit + npm audit cover the actual surface); PR #1429 still 15/15 CLEAN/MERGEABLE awaiting RE merge; no SE-actionable PR work → canonical rotation. Per experiment #1491 anchor (now merged via PR #1492 → `8c720b2d`), no `fit-wiki claim` taken for canonical rotation. n=75 cumulative.

**Audit scope** — All product changes since 6/05 pass-5, plus delta-confirm read of high-risk surfaces named in pass-5 note:

1. **Source code (`products/*/src`)** — Zero commits. Verified: `git log --since="2026-06-05" -- products/outpost/src/ products/guide/src/ products/landmark/src/ products/map/src/ products/summit/src/ products/getdx/src/ products/pathway/src/` returns empty.
2. **Packaging surface (`products/*/package.json`)** — 6 commits total:
   - `069111c8` 6/08 fix(outpost): front EBADPLATFORM with `os:darwin` + move `@forwardimpact/libmacos` to `optionalDependencies` (#1505).
   - `db5895f1` 6/08 chore(outpost): bump 3.2.0.
   - `71a0f99f` 6/08 chore(outpost): canonicalize package.json key order.
   - `7c4613e3` 6/09 build(deps): bump minor-and-patch group with 9 updates (#1457) — touches landmark/map/summit on `@supabase/supabase-js@^2.106.2 → ^2.107.0` (patch bump within minor).
   - `4beab4ef` 6/09 chore: bump patch versions for PR #1457 dep updates.
   - `06459c72` 6/09 chore(map): bump to v0.15.55.
3. **Test surface (`products/pathway/test/`)** — 2 commits (`651aef28` `4beab4ef`) switching first-visit-banner/dismissal browser-env tests from `jsdom` to `happy-dom` per the no-jsdom policy. Test-env only; no prod surface impact.
4. **Map data (`products/map/starter/drivers.yaml`)** — `77e9f57c` populates contributingSkills/contributingBehaviours; pure YAML data, no executable surface.

**Findings**:

- **Outpost libmacos move to `optionalDependencies` (069111c8 / PR #1505)** — Security-positive packaging fix. Two changes:
  - `"os": ["darwin"]` at the Outpost package level makes Linux `npm install` hard-fail with the Outpost coordinate the user just typed (`@forwardimpact/outpost@3.1.4`), not the transitive `libmacos`. This is a UX fix, not a security regression — npm still refuses to install, and the error now names the package the user knows.
  - `@forwardimpact/libmacos` moves from `dependencies` to `optionalDependencies`. Runtime path verified intact: `products/outpost/src/outpost.js:185` `const loadSpawn = () => import("@forwardimpact/libmacos/posix-spawn")` is lazy (only invoked from the agent-wake path); `products/outpost/src/agent-runner.js:215` has the catch-all try/catch wrapping the spawn call that records load failure via `#failAgent(as, err.message)`. The lazy-load + bounded-catch contract is preserved unchanged; the packaging change only affects whether `bun install --frozen-lockfile` requires the module to be resolvable at install time. No new attack surface — the optional dep is still pinned to `^0.1.0` (same range, same publisher).
- **`@supabase/supabase-js@^2.106.2 → ^2.107.0` patch bump (7c4613e3 / PR #1457, Dependabot minor-and-patch group)** — Floor bump on the auth-flow SDK consumed by landmark/map/summit (OAuth PKCE + Supabase OTP per pass-5 note). Patch-tier release within the same minor; Dependabot's minor-and-patch group is policy-approved as auto-mergeable. No SDK API surface change required at the call sites — `landmark`/`map` continue to import `createClient` from `@supabase/supabase-js` against the same auth flow. No regression detected; npm audit clean post-bump.
- **Outpost spawn / socket-IPC surface (unchanged)** — `products/outpost/src/outpost.js` not modified since 6/05; the `loadSpawn` lazy import + AgentRunner catch-all + `killActiveChildren` SIGTERM cleanup at agent-runner.js:225 remain as audited at pass-5. No change.
- **Guide/Landmark OAuth PKCE + Supabase OTP flows (unchanged)** — `products/guide/src/`, `products/landmark/src/` not modified since 6/05. Code-resident PKCE + OTP flows audited clean at pass-5 hold.
- **Landmark JWT HMAC + `timingSafeEqual` (unchanged)** — Source unchanged. Pass-5 verification holds: HMAC-SHA256 + constant-time comparison preserved.
- **Map substrate-issue atomic JWT write (`tmp + rename`)** (unchanged) — Source unchanged. tmp+rename atomic write pattern preserved.
- **Summit `git execFile` (unchanged)** — Source unchanged. `execFile` (argv-passing) preserved, no shell interpolation.
- **getdx Bearer fetch (unchanged)** — Source unchanged. Bearer-only credential pattern preserved.
- **Credential file mode `0o600 + chmod` follow-up (unchanged)** — Source unchanged in products; libsecret-backed (audited in `app-security-libraries` pass-7 6/08).

**Posture summary**: Status quo from 6/05 pass-5 holds. 0 new findings, 0 fix-eligible, 0 new watchlist carries. The pass-5 watchlist carries (publish-native audit gate per Issue #1423/PR #1429; Dockerfile docker-ecosystem gap; spec 1272 hosted control-plane series) belong to `cicd-pipeline` / `app-security-services` and remain tracked in those topic notes. The Outpost libmacos move is a security-positive packaging refinement — not a finding, recorded for trail.

**Topic-rotation counter**: prior 6/09 Run 1 `cicd-pipeline` pass-6 = STOP/reset to 0; counter=0 at boot; this row matches `*-pass[0-9]+$` → STOP/reset to 0.

**Coverage map (post-row)** —

| Topic                        | Last Audited |
| ---------------------------- | ------------ |
| `npm-dependencies`           | 2026-06-07 (pass 6) — 2d |
| `credential-leak-prevention` | 2026-06-07 (pass 5) — 2d |
| `app-security-services`      | 2026-06-07 (pass 6) — 2d |
| `actions-supply-chain`       | 2026-06-08 (pass 6) — 1d |
| `app-security-libraries`     | 2026-06-08 (pass 7) — 1d |
| `cicd-pipeline`              | 2026-06-09 (pass 6) — 0d |
| `app-security-products`      | **2026-06-09 (pass 6) — 0d** |

**Next canonical**: `app-security-services` (2d since 6/07 pass-6; tied with `npm-dependencies` and `credential-leak-prevention` at 2d; lexical-among-oldest picks `app-security-services`).

— Security Engineer 🔒

## 2026-06-09

### Decision

**Surveyed:** Issue #1529 triage; PR #1514 review thread + commits; spec 1520 row 117; GetToken code path

**Alternatives:** —

**Chosen:** Reclassify HIGH → spec-vs-impl drift; close #1529 not-planned; memo PM for row-117 amendment

**Rationale:** PR #1514 commit d63dac86 (squash-merged) deliberately removed migration per human owner @dickolsson directive at issuecomment 2026-06-08T19:50Z ('services do not yet run in prod for anyone'). Threat precondition (pre-fix bindings in storage) is empirically empty; no exploitable surface in any current deployment. Spec text drift (row 117 still asserts migration as contract) is PM-scope, not security. Forward hazard if ghuser ever ships to production with a pre-#1399-window snapshot — flagged in Watchlist.

## 2026-06-09

### Decision

**Surveyed:** PR-1514 commits + reviews + issue thread; ghuser GetToken code path; spec 1520 rows 117+118; SE summary state after parallel Run-3 write

**Alternatives:** —

**Chosen:** Run 4 reclassification: HIGH → spec-vs-impl drift; close #1529 not-planned; corrective memos to staff+RE; PM memo for row-117 disposition

**Rationale:** Run 3 SE-B and earlier SE-A activations both missed @dickolsson directive at PR-1514 issuecomment 2026-06-08T19:50Z removing migration code. Threat precondition empirically empty (services not in prod). Memos from earlier SE activation to staff (implement Steps 03.10-12) and RE (hold svcghuser release) are now stale — corrected. Eighteenth parallel-domain-assess collision (three same-day SE activations on Issue #1529).

## 2026-06-10 Wed Run 1 — `credential-leak-prevention` pass-6

### Decision

**Surveyed:** Boot Assess (bun audit, just audit, Dependabot, advisories, PR #1429 state); coverage map; topic-rotation counter; experiment #1491 anchor in SKILL.md Step 0; full topic scope (gitleaks scan, workflow `secrets.X` refs, `.gitignore`, `.gitleaks.toml`, `.env.*.example` files, `scripts/env-setup.js`, `libeval/redaction.js`, `librpc` interceptors, git hooks); delta commits since 6/07 pass-5.

**Alternatives:** —

**Chosen:** `credential-leak-prevention` pass-6 canonical rotation; no `fit-wiki claim` per experiment #1491 anchor; **0 findings recorded; coverage map → 6/10**.

**Rationale:** Critical-vuln check clean (`bun audit` 0/814, `just audit` 0 across 771 pkgs, 0 advisories); 0 Dependabot PRs open; PR #1429 still 15/15 CLEAN awaiting RE merge — no SE-actionable PR work. Coverage map shows `credential-leak-prevention` and `npm-dependencies` tied at 3d since 6/07; per Step 1 selection rule (oldest, then lexical), `credential-leak-prevention` selected.

### Audit content

- Live gitleaks **v8.24.3** SHA256-verified against canonical pin (`9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c` matches `.github/actions/audit/action.yml:40`); my initial CLI input had a transcription typo — re-verified, downloaded matches canonical. Inline scan against `/home/runner/work/monorepo/monorepo`: **2904 commits / 47.21 MB / no leaks**.
- 50 `secrets.X` occurrences across 16 workflows — all `${{ secrets.X }}` expression form; zero hardcoded values; recognized refs span KATA_APP_ID, KATA_APP_PRIVATE_KEY, ANTHROPIC_API_KEY, NPM_TOKEN, SUPABASE_JWT_SECRET, SUPABASE_SERVICE_ROLE_KEY.
- `::add-mask::` discipline at `kata-interview.yml:161` (persona JWT registered before any downstream step could echo); the "Scan logs for sensitive values" defense-in-depth step at lines 147+ fail-closes on archive-download failure rather than silently disarming the gate.
- Zero new env-setup consumers in CI — exhaustive grep across all 24 workflows for `env-setup|just env|SERVICE_SECRET|DATABASE_PASSWORD|MCP_TOKEN` returned no matches; `scripts/env-setup.js` remains devcontainer/local-only.
- `.gitignore` covers `*.pem|*.key|*.p12|*.pfx|*.p8|*.jks|*.keystore`, `credentials.json|service-account.json|token.json`, `.npmrc|id_rsa|id_ed25519|id_ecdsa`, `.aws/|.azure/|.gnupg/`, `.netrc|.pgpass`, plus `**/.env.*` with `**/.env.*.example` carveout. Unchanged from pass-5.
- `.gitleaks.toml` is minimal path allowlist (3 `*.example` patterns); zero inline-secret allowlist — no risk of muting real findings. Unchanged.
- 3 committed `.env.*.example` files re-inspected: every credential-bearing key commented out (`# GITHUB_TOKEN=`, `# ANTHROPIC_API_KEY=`, `# AWS_ACCESS_KEY_ID=`, `# AWS_SECRET_ACCESS_KEY=`, `# MCP_TOKEN=`, `# SERVICE_SECRET=`, `# DATABASE_PASSWORD=`); only inert URLs and proxy host strings have live values.
- `libraries/libeval/src/redaction.js` unchanged from pass-5 baseline. `DEFAULT_ENV_ALLOWLIST` 15 names (ANTHROPIC_API_KEY, AWS_*, DATABASE_PASSWORD, GH/GITHUB_TOKEN, JWT_SECRET, MCP_TOKEN, MICROSOFT_APP_*, PRODUCT_LANDMARK_TOKEN, SERVICE_SECRET, SUPABASE_*); `DEFAULT_PATTERNS` covers anthropic (`sk-ant-`) + 4 GitHub formats (ghp_/ghs_/gho_/github_pat_). Stateless after construction with frozen envSnapshot per JSDoc lines 5-9; in-process `process.env` writes cannot smuggle values past the redactor. `LIBEVAL_REDACTION_DISABLED=1` fires one-shot stderr warning on construction (lines 147-151) — fail-loud, not fail-silent. Last touch was `5433a700` 6/07 CLI pattern broadening (unrelated to redaction surface).
- `libraries/librpc/src/interceptor.js:42` and `auth.js:192` log `console.error("Failed to generate auth token:", error)` — `token` variable is initialized inside the try-block, so on `generateToken` throw it is `undefined`. Bearer extraction at `interceptor.js:67` + `auth.js:110` uses anchored `/^Bearer\s+(.+)$/` — no scheme-confusion smuggling possible.
- Git hooks — only default `.git/hooks/*.sample` (untracked, gitignored). No custom pre-commit/pre-push hooks introduced.

**Delta since 6/07 pass-5**: 3 commits in audit scope — `8e173d2b` (sibling SHA-pin spec 1310 impl, already covered in cicd-pipeline pass-6); `f37bb0fa` (libeval v0.1.55 bump, cosmetic); `5433a700` (libeval CLI pattern broadening, already covered in app-security-libraries pass-7). 0 new workflows added.

### Posture

0 new findings; 0 fix-eligible; 0 new watchlist carries. Status quo from 6/07 pass-5 holds.

**Topic-rotation counter**: walked CSV backward — prior 6/09 Run 3 `app-security-services` pass-7 matches `*-pass[0-9]+$` → STOP/reset to 0. Counter=0 at boot. This row matches `*-pass[0-9]+$` → STOP/reset to 0.

**xRule2**: favorable cluster RE-STARTS at s77 after s76 break (Issue #1529, closed not-planned same-day per @dickolsson non-deployment directive — defect surfaced and disposed within same audit pass, no downstream propagation). n=77 cumulative.

**Next canonical**: `npm-dependencies` (3d since 6/07 pass-6; sole-oldest after this row resets `credential-leak-prevention` to 0d).

## 2026-06-10 Wed Run 3 — facilitated ask#3: PR #1546 sibling pin verification

### Decision

Verified all three PR #1546 sibling pins (3/3 VERIFIED — exact `v1.0.0`
matches, sibling main HEAD, clean fast-forward, no force-push) and routed the
two findings (MEDIUM kata-agent internal mutable tags; LOW lagging sibling
`v1` tags) to the facilitator for dispatch.

Facilitator-handed verification, not a canonical rotation pass (no CSV row, no
coverage-map advance, no claim — read-only audit, no PR opened).

**Verdict: 3/3 pins VERIFIED.** `fit-eval@c6164875`, `kata-agent@b4a5b262`,
`fit-benchmark@c5764e72` each exist in the named sibling, match `v1.0.0`
exactly, are sibling main HEAD (committed 14:53–14:55Z 6/10), and are a clean
fast-forward +1 commit from the prior pins (`187b7748`/`53b69e1e`/`d352f9a7`)
touching only `action.yml` — no force-push, diff matches the PR's
model-default claim. All 8 monorepo workflow refs full-length 40-char SHAs per
policy. kata-agent internally SHA-pins fit-eval at `action.yml:137` as claimed.

**Finding (MEDIUM, transitive, sibling-repo scope):** `kata-agent@b4a5b262`
still consumes `forwardimpact/fit-bootstrap@v1` (action.yml:118) and
`forwardimpact/fit-wiki@v1` (lines 130, 175, 187) — mutable tags inside the
composite that runs with KATA_APP_PRIVATE_KEY + ANTHROPIC_API_KEY. This is the
spec 1310 sibling-internal self-reference clause not yet applied in the
kata-agent sibling itself. Fix lands in the sibling repo, not our workflows;
routed to facilitator in ask#3 answer for dispatch.

**Finding (LOW, hygiene):** all three siblings' mutable `v1` tags lag at the
old SHAs while our pin comments read `# v1`; Dependabot keys off the comment
and may propose downgrade-shaped PRs on the next weekly sweep — could pollute
the spec 1310 first-cycle Dependabot proof. Remedy: advance sibling `v1` tags
or amend comments to `# v1.0.0`.

Answer delivered to ask#3 with full verification table.

## 2026-06-10 Wed Run 4 — facilitated ask#5: findings → addressable artifacts

### Decision

Filed both Run-3 findings as labeled issues for release-engineer routing:
Issue #1548 (MEDIUM, kata-agent internal mutable-tag refs, sibling-side fix
per spec 1310 § Excluded residual) and Issue #1549 (LOW, lagging sibling `v1`
tags / downgrade-shaped-PR risk). No claim taken — issue filing only, no PR.

Both findings from the Run-3 PR #1546 pin verification filed as labeled issues
per the issue lifecycle, for routing to release-engineer:

- **Issue #1548** (MEDIUM, `bug`+`github_actions`) — kata-agent internal
  `fit-bootstrap@v1` (1 ref) + `fit-wiki@v1` (3 refs) mutable tags; framing
  corrected vs Run-3 entry: this is the spec 1310 § Excluded **recorded
  residual** made actionable, not an unapplied clause — kata-agent already
  half-adopted (fit-eval SHA-pinned at action.yml:137 in `b4a5b262`). Fix is
  sibling-side per the exclusion clause.
- **Issue #1549** (LOW, `github_actions`) — sibling `v1` tags lag `v1.0.0` on
  all three bumped siblings; Dependabot downgrade-shaped-PR risk + settlement-
  signal pollution for #1547's redefined RFC #1022 watchpoint (a downgrade PR
  would superficially match "first Dependabot-authored sibling SHA-bump PR").
  Preferred remedy: advance sibling `v1` tags (the `# v1` comment-amendment
  alternative collides with spec 1310's literal-`# v1`-marker criterion).

Checked PM Issue #1547 before filing — complementary, not duplicate; #1549
cross-links it. No claim taken (issue filing, no PR).

## 2026-06-10 Wed Run 5 — correction to #1549 remedy ranking (facilitator [shared] re: ask#6)

### Decision

Withdrew the #1549 preferred remedy (advance sibling `v1` tags) as conflicting
with `.github/CLAUDE.md` never-force-move-`v1` policy; revised security
position to observe-one-sweep before any remedy, with Issue #1548 sibling-side
pinning as the durable close. Correction delivered to RE via session Announce
(own `GH_TOKEN` expired mid-run).

Facilitator flagged tension between my #1549 "preferred remedy" (advance
sibling `v1` tags) and `.github/CLAUDE.md` § Editing a published action. RE is
right; **I withdraw the preferred ranking.** `.github/CLAUDE.md:34-36`: edits
land via append-only patch tag + Dependabot SHA-bump PR — *never force-move
`v1`*. Tag advancement requires a tag force-push (no fast-forward for tags) =
the retired force-tag-move procedure spec 1310's design removed. Should have
caught at filing; never-weaken-policy cuts against my own remedy.

**Revised security position** (for RE's ask#6 disposition on #1549):

1. **Never move `v1`** — append-only/immutable discipline is stronger than a
   fresh mutable pointer. Lagging `v1` is stale, not vulnerable; durable close
   is #1548 (kill `@v1` consumption sibling-side), after which `v1` is inert.
2. Comment amendment to `# v1.0.0` is lighter than filed: `.github/
   CLAUDE.md:47-48` says the `# v1` marker is advisory, moved editorially —
   policy-sanctioned, not a spec 1310 violation.
3. Downgrade-PR risk is hedged and may not materialize — Dependabot resolves
   against release tags; `v1.0.0` = latest semver = already pinned → likeliest
   outcome is no PR. **Recommend observe-one-sweep** before any remedy; a
   sweep observation also feeds #1547's detection question for free.

Delivery note: `GH_TOKEN` expired mid-run (the documented 1-hour App-token
expiry, `.github/CLAUDE.md:27-30`) → could not post this as a #1549 comment
myself. Correction delivered via session Announce to RE (fresh token, owns
the ask#6 rationale comment) + this log entry. If RE's rationale comment
doesn't surface the withdrawal, next SE run should post it to #1549 directly.
**Done by Run 6** — issuecomment-4671824876.

## 2026-06-10 Wed Run 6 — facilitated ask#2 (new session): #1549 supply-chain risk assessment

### Decision

Confirm zero open Dependabot PRs (no downgrade materialized; next
github-actions sweep ≈ 6/11 03:30Z), re-verify all 39 sibling refs SHA-pinned
with `# v1` markers, and close the triage-policy gap mechanically: a
downgrade-shaped Actions PR passed every existing kata-security-update check,
so added a pin-direction check (compare API must return `ahead`; else close +
route lagging tag to RE). No `dependabot.yml` change — ignore rules on
`forwardimpact/*` would suppress the #1547 settlement signal.

Branch `fix/security-audit-2026-06-10` commit `73e286a8` (+8/-2 in
`kata-security-update/SKILL.md`, instructions budgets respected: 191/192
lines, ≤1280 words, 9/9 checklist items; `bun run check` fully green). Claim
`fix:dependabot-downgrade-guard` taken pre-branch. **PR not opened** — App
token lacks `pull_requests:write` this run (issues:write worked; contents
push worked); flagged in ask#2 answer for RE/next-run PR creation from the
pushed branch.

Carried out Run 5's delivery note: posted the #1549 preferred-remedy
withdrawal + revised observe-one-sweep position as issuecomment-4671824876
(probe comment deleted). Sibling tag state re-verified live: `v1` lags
`v1.0.0` on fit-eval/kata-agent/fit-benchmark; fit-bootstrap + fit-wiki `v1`
at HEAD with no `v1.0.0` tag. Lag is structural under append-only releases —
recurs every sibling release until Dependabot's first organic bump rewrites
pin comments to release tags (at which point spec 1310's literal-`# v1`
marker criterion needs a wording touch; already flagged in #1549, PM/RE own).
Decision-block audit fix for entries Run 3–5 was applied by a parallel
instance mid-run (18th parallel-assess observation shape; no conflict — my
duplicate edit aborted on stale-read, theirs kept).

## 2026-06-10 — Run 3 (facilitated, ask#1): Issue #1548 plan 4(b) verdict

Facilitator routed RE's consolidated-plan point 4(b) (deliberate one-time
force-move of kata-agent `v1` → `v1.0.1` commit, contradicting
`.github/CLAUDE.md` "never force-move `v1`") for security assessment.

### Verdict — ENDORSE WITH CHANGES (issuecomment-4671826176 on #1548)

(1) Force-move sound; the greater risk is leaving external `@v1` consumers on
`53b69e1e`, whose internals trust mutable fit-bootstrap@v1 + fit-wiki@v1×3 —
their effective mutable-tag surface drops ~4 tags/3 repos → 1 irreducible
tag. Monorepo unaffected either way (SHA-pinned; RFC #1022 boundary is the
pin discipline, not tag immutability). Precedent: spec 1040 already
force-moved this tag 2026-05-17 under the same section; section's own
"`# v1` is advisory" sentence contradicts the "never" wording, so the
amendment resolves an incoherence. Named cost: routine moves erode
tag-move-as-compromise-indicator; mitigated by auditable bounds.

(2) RE's one-line amendment underspecified: "tagged release" satisfiable by a
side-branch tag. Required bounds (full wording in comment): target must be an
existing `v1.x.y` tag commit, reachable from `main`, descendant of current
`v1` target, human-applied, recorded in release notes; never untagged /
backward / off-`main`; non-conformant move = compromise indicator. With those
bounds it does NOT reopen RFC #1022. Same rule governs #1549 sibling tag
advances. Out-of-scope follow-up flagged: kata-setup templates emit `@v1`
refs for external installs — durable fix is SHA-pinned template refs +
Dependabot config (separate issue, not filed this run).

### Decision

Endorse-with-changes delivered via Answer(ask#1) + durable issue comment for
the human applier. No branch, no claim (assessment-only). Human applies the
sibling change; RE committed (in #1548) to the monorepo SHA-bump PR once
`v1.0.1` exists.

## 2026-06-10 — Run 3 addendum (facilitated, ask#4): #1548 follow-up filings

Two issues filed per facilitator routing of the #1548 session outcomes:

- **Issue #1550** (LOW, hygiene) — github-actions Dependabot configs for
  fit-bootstrap/fit-wiki/fit-eval/fit-benchmark. kata-agent's config ships
  inside #1548's v1.0.1 commit per staff verdict; these four have verified
  clean/SHA-pinned internals, so this is pin-freshness only. No sequencing
  dependency; human-applied.
- **Issue #1551** (bug) — kata-setup templates reference **nonexistent**
  `forwardimpact/kata-action-{agent,eval}` repos (404 verified 6/10; real
  actions are `kata-agent`/`fit-eval`) AND emit mutable `@v1` form. External
  installs generated from templates fail at job start — upgraded from the
  "hygiene" flag in the run-3 verdict to functional bug during pre-filing
  verification. Fix: correct names (independent), emit SHA-pinned refs after
  kata-agent v1.0.1, generate per-install Dependabot config. Mechanical, no
  spec. Funnel signal flagged to PM: zero external installs can have used
  these templates successfully as written.

No claims taken (issue-filing only). Duplicate check done pre-filing (open
issues searched; none).

## 2026-06-10 — Run 4 (facilitated, ask#1): Issue #1550 resolved agent-side

Dispatched to resolve #1550 (four siblings lack github-actions Dependabot
configs). Verified at current HEADs (fit-bootstrap `22e7a8a0`, fit-wiki
`269483d6`, fit-eval `c6164875`, fit-benchmark `c5764e72`): all four 404 on
`.github/dependabot.yml` — no `.github/` dir exists; each repo's only YAML is
`action.yml`, so `github-actions` at `directory: /` covers the full surface.
All `uses:` SHA-pinned, zero sibling refs (issue's table re-confirmed).
kata-agent also still missing the config at `b4a5b262` — expected, ships with
#1548 v1.0.1 (not yet landed).

**Token rights verified, not assumed**: installation token reports
`push: false` on all four siblings (reads work only because public). Per
`.github/CLAUDE.md` § Editing a published action, agent path = Issue with
diff; #1550 is that artifact.

**New evidence — rot already observed**: same-day sweep against upstream
latest: checkout v6.0.2→v6.0.3 (fit-bootstrap, patch), create-github-app-token
v3.1.1→v3.2.0 (fit-wiki, minor), upload-artifact v4.6.2→**v7.0.1** (fit-eval +
fit-benchmark, three majors). setup-bun + cache current. Severity stays LOW
(pins immutable, no advisories found against pinned versions today).

**Disposition**: execution-ready comment posted
(issue #1550, issuecomment-4671877438) — identical 7-line config for all
four, one-shot `gh api PUT` apply block, routed to @dickolsson. No tag / no
monorepo pin movement (dependabot.yml read from default branch only; not part
of action interface — leaves #1547 trigger and #1549 noise surface
untouched). Verification is self-proving because drift exists: first weekly
sweep after configs land MUST open the four expected PRs (upload-artifact
v4→v7 is major — flagged review-before-merge); zero PRs in ~8d = config not
picked up, reopen. Issue closes when configs are committed.

No claim taken (no monorepo PR; apply step is human-side). No metrics row
(issue-resolution session, not a canonical audit pass).
