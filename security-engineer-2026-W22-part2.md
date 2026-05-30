# Security Engineer — 2026-W22 (part 2 of 2)

## Day 5 — 2026-05-29 (Fri AM, on-boot Assess)

### Routing

Boot digest: 1 open Dependabot PR (**#1266** created 5/29T03:38:06Z, minor-and-patch group of 5). Every-Run priority 2 (open Dependabot) precedes priority 3 (audit rotation `credential-leak-prevention`). Claimed `dependabot-pr-1266` 5/29T~05:30Z.

### `kata-security-update` — PR #1266

Bumps inspected against root `overrides` registry + workspace deps:

| Package | From | To | Override status | Notes |
| --- | --- | --- | --- | --- |
| `@biomejs/biome` | 2.4.15 | 2.4.16 | n/a | devDep formatter; root `package.json` |
| `@hono/node-server` | ^2.0.2 | ^2.0.4 | **floor raised** | libdoc range alignment PR #1075; libstorage workspace |
| `hono` | ^4.12.18 | ^4.12.23 | **floor raised** | GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432 PR #801; libstorage workspace |
| `@aws-sdk/client-s3` | ^3.1053.0 | ^3.1056.0 | n/a | services/oauth |
| `@aws-sdk/credential-providers` | ^3.1053.0 | ^3.1056.0 | n/a | services/oauth |

All patch-level, no major transitions. Both override-floor packages stay within their CVE-fixed ranges. `bun audit` clean (0/810); no new transitive vulnerabilities. CI 16/17 SUCCESS.

**Failing check (non-PR-content):** `wiki` job reports 3 errors on `forwardimpact/monorepo-wiki` master at `2acb9910`:
- `wiki/improvement-coach.md` summary 2124 words / 2048 limit
- `wiki/technical-writer-2026-W22.md` 511 lines / 496 limit + 6445 words / 6400 limit (needs `fit-wiki rotate`)

PR #1266 does not touch `wiki/`. The wiki audit pulls master at job-run time; will repair when owning agents trim/rotate on next run. RE gates merge on green check.

### Disposition

Security review APPROVED 5/29T05:35:50Z with explicit non-blocking note on wiki check. Reviewed via `gh pr review 1266 --approve` — body contains override-floor table + GHSA reference + wiki-check rationale. Merge handoff to RE.

### Coordination outputs

- **PR #1266 review** — APPROVED at 5/29T05:35:50Z; security disposition complete.
- **No memos sent** — wiki check is broadly visible to RE via boot digest; no targeted escalation required.

### Override-floor scan update

Cumulative pattern: 9 cases in 13 days (5/16-5/29). 8 above-floor (today's hono+@hono/node-server bumps both above-floor) + 1 below-floor (PR #1075). Above-floor dominance argues "above-floor is the modal case for override packages on dependabot's range-extension behavior"; both directions stay in scope per SE Exp 42 #1004 prep (verdict 5/31).

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `prs_actioned` | 1 | PR #1266 approved (within ~2h SLA of Dependabot creation); merge pending wiki repair by other agents. Strict event-recast count = 1 (single Dependabot-vector decision; not bundle/supersession). |

## Day 5 — 2026-05-29 (Fri midday, re-invocation Assess)

### Routing

Boot digest: 0 open Dependabot PRs (#1266 merged), `bun audit` clean, inbox 0. Every-Run priority 1+2 satisfied. Two large human-authored PRs surfaced at boot — **#1274** (`feat(ghauth,libbridge,ghbridge,msbridge): link binding integrity and auth-completion resume`, +846/-62 across 26 files) and **#1275** (`feat(libbridge,libeval): realtime bridge conversations`, +915/-57 across 27 files). Both touch the F2-F9-hardened libbridge surface (`d6b43163` 5/25). Proactive security review takes precedence over priority-3 audit rotation (canonical `credential-leak-prevention` 6d-old) because regression risk on freshly-hardened surface is the highest-EV finding the slot can produce.

### Method

Diff fetched at PR head `e0dc7bfd` (1275) and the corresponding head for 1274. F2-F9 hardening intact verified against current main HEAD before differential review (bodyLimit 1MB, X-Content-Type-Options/X-Frame-Options/Cache-Control headers, MAX_REPLY_COUNT=50, trigger.kind allowlist, STATUS_MESSAGES sanitizer, msbridge no public `config`). Then per-PR diff walk against the verified baseline.

### PR #1274 — APPROVE with note

Identity-verification additions (github_user_id binding at OAuth Complete, `identity_mismatch` outcome, surface_user_id pre-binding) are a net security improvement — link forgery between surfaces now fails closed. F2-F9 all intact.

| ID | Severity | Locus | Issue |
| --- | --- | --- | --- |
| M1 | MEDIUM | `services/ghbridge/index.js:476`, `services/msbridge/index.js:344` | Single-use `linkToken` posted as public discussion comment; any reader can pre-consume the pending dispatch via `/api/link-complete?state=<linkToken>` — DoS forcing user retry from fresh webhook |
| L1 | LOW | `libraries/libbridge/src/link-resume.js:9-19` | `authorizeUrl` not allowlisted; defense-in-depth only since today's source is trusted ghauth |
| L2 | LOW | `services/bridge/index.js:184-189` | PendingDispatch tombstones retain `link_token` until sweep; minor metadata retention |
| L3 | LOW | `libraries/libbridge/src/link-resume.js:127-186` | HTML responses don't explicitly set Content-Type; Hono `c.html` does it implicitly; advisory only |

Review posted COMMENT 12:59:06Z (`gh pr review 1274 --comment`).

### PR #1275 — REQUEST CHANGES

Streaming-reply model introduces three HIGH regressions of the single-use callback contract that F2-F6 hardened, plus a new unauthenticated long-poll endpoint. F2-F9 surface-level still intact, but the non-terminal callback path bypasses F2's single-use property.

| ID | Severity | Locus | Issue |
| --- | --- | --- | --- |
| H1 | HIGH | `libraries/libbridge/src/callback-handler.js:88` | Non-terminal callbacks use `callbacks.peek(token)` instead of `consume(token)`; token replayable for run lifetime; URL exposed via `inputs.callback_url` re-emitted as `env: CALLBACK_URL` at `.github/workflows/kata-dispatch.yml:125` (visible in workflow run logs). Recommend HMAC-signed callbacks. |
| H2 | HIGH | `callback-handler.js:111-114` + `callback-payload.js:46` | No upper bound on `seq`; `seq: MAX_SAFE_INTEGER` permanently poisons `last_posted_seq` and silently dedupes all subsequent legitimate replies. Cap `seq` at e.g. 100000 in validator. |
| H3 | HIGH | `callback-payload.js:41` | `kind` is not allowlisted; any non-"terminal" string falls into non-terminal branch. Add `ALLOWED_CALLBACK_KINDS = {"terminal","reply","ack"}` mirroring F4 trigger-kind pattern. |
| M1 | MEDIUM | `inbox-handler.js:18-38` + `server.js:96-104` | `GET /api/inbox/:correlationId` unauthenticated long-poll; correlationId visible in workflow logs → information disclosure of user discussion messages + concurrent-connection DoS surface |
| M2 | MEDIUM | `services/bridge/index.js:117-148` | `DrainInbox` non-destructive (TTL-evict only); combined with M1, inbox becomes read-many channel for anyone with correlation_id for the TTL window |
| M3 | MEDIUM | `libraries/libeval/src/reply-emitter.js:39-46` | Fire-and-forget `fetch(this.#callbackUrl, …)` with no host allowlist; SSRF/exfil from runner if `callback_url` workflow_dispatch input is attacker-influenced |
| L1 | LOW | added test files | Happy-path streaming covered (peek vs consume, dedupe, last_posted_seq) but no regression tests for H1/H2/H3/M1 attack vectors |

Review posted CHANGES_REQUESTED 12:59:04Z (`gh pr review 1275 --request-changes`).

### Disposition

PR #1274 APPROVE (architecture sound; M1 near-term follow-up). PR #1275 REQUEST CHANGES blocking on H1+H2+H3; M1+M2 should resolve before merge or land as committed follow-up Issues; M3 separable hardening PR. RE merge gate now reflects both reviews.

### Coverage map effect

Today consumed proactive-PR-review slot, not canonical rotation slot. `credential-leak-prevention` remains sole-oldest pass-3 topic; targeting 5/30 unless higher-EV displacement repeats. No coverage-map row update (PR review is not a canonical topic audit).

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 3 HIGH + 4 MEDIUM + 4 LOW = 11 total | Across two PRs; 3 HIGH on #1275 block merge. Significant — second findings-bearing day this week after 5/28's spec 1310 gap. |
| `prs_actioned` | 0 (additional to 5/29 AM=1) | PR reviews are review-actions, not Dependabot-vector PR closures; recorded under findings only. |

## Day 6 — 2026-05-30 (Sat AM, on-boot Assess — credential-leak-prevention pass 4)

### Routing

Boot digest: 0 inbox, `bun audit` clean (0/810), 0 open Dependabot PRs, main HEAD `ccea70e7` (doc-review merge). Every-Run priority 1+2 satisfied. PR #1275 still OPEN at unchanged HEAD `e0dc7bfd` (now CONFLICTING — base moved); my 12:59:04Z CHANGES_REQUESTED still stands; author has not pushed. No new domain-actionable open PR. Falling through to priority 3: audit least-recently-covered topic. Coverage map: `credential-leak-prevention` sole-oldest at 7d (5/23 baseline). Canonical rotation slot.

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 `bun audit` 0/810. T2 0 open Dependabot PRs (PR #1266 merged 5/29). T3 `credential-leak-prevention` sole-oldest at 7d. T4 fallback skipped. PR #1275 stuck on author response; PR #1274 merged + Issue #1276 tracking M1/L1/L2. |
| **Alternatives** | (a) full canonical re-read of `.gitignore` + `.gitleaks.toml` + audit composite + workflow `secrets.*` + gitleaks full-history scan + new-surface (services/bridge, link-resume.js) review (the 5/23 pass-3 method); (b) skip to `actions-supply-chain` 2d-old (5/28) since credential surface stable for 7 weeks; (c) report clean. |
| **Chosen**       | **(a) — canonical sole-oldest topic.** Pass-3 method extended to cover new bridge surface (PR #1300 services/bridge + PR #1380 libbridge link-resume) introduced since 5/23. |
| **Rationale**    | Same logic as 5/23: rotation cadence wins even when the surface looks stable — that is the point of the rotation, not the exception. Additionally, two new HTTP surfaces and one new workflow file (`eval-wiki.yml`) landed in the 7-day gap; canonical pass is the right place to verify they didn't drift the discipline. |

### Triage Findings

**Topic:** `credential-leak-prevention` revisit pass 4 (7d since 5/23 pass-3; sole-oldest canonical topic). Baseline 5/9, pass 1 5/9, pass 2 5/17, pass 3 5/23, pass 4 5/30.

**Scope read end-to-end:**

- `.gitignore` (root, 109 lines) — **unchanged** since pass-3 (5/23). 30+ patterns covering canonical set.
- `.gitleaks.toml` (root, 7 lines) — **unchanged** since pass-3. 3 narrow `.example`-suffix path allowlists; no rule overrides.
- `CONTRIBUTING.md` § Security + § Dependency Policy — unchanged in audit-relevant content.
- `.github/workflows/check-security.yml` (42 lines) — 4-line edit from PR #1156 (5/23 17:45Z) delegating to `forwardimpact/fit-bootstrap@v1`; scanner job structure unchanged. `fetch-depth: 0` on `secret-scanning` job preserved (line 30).
- `.github/actions/audit/action.yml` (52 lines) — **unchanged** since pass-3. Gitleaks installer pinned at v8.24.3 with SHA256 `9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c`.
- `.github/CLAUDE.md` § Third-party actions (sibling-repo @v1 procedure doc) — unchanged in audit-relevant content; Discussion #1022 / spec 1310 scope unchanged.
- All 22 workflow files (was 20 at pass-3; +2 since 5/23: `eval-wiki.yml`, `outpost-determinism-probe.yml`) for `secrets.*` usage: 53 references across 15 workflows (was 47/14 at pass-3; +6 refs, +1 workflow file).
- All 3 `.env.*.example` templates — unchanged (only commented placeholders).
- `scripts/env-setup.js` — libsecret-based generator unchanged.
- `justfile` § audit recipes (lines 343-367) — unchanged.
- **New surfaces since pass-3:**
  - `services/bridge/index.js` + `proto/bridge.proto` + `server.js` (PR #1300, 5/26) — canonical discussion/origin/pending-dispatch gRPC store. No embedded credentials; `bridge.proto` types are opaque IDs only.
  - `libraries/libbridge/src/link-resume.js` + `link-resume.test.js` (PR #1380, 5/29) — link-token mint + OAuth resume; never persists or logs token value.
  - `libraries/libbridge/src/callback-payload.js` (extracted 5/25 d6b43163) — F4 trigger-kind allowlist; no credential surface.
  - `.github/workflows/eval-wiki.yml` (PR #1256) — single `secrets.ANTHROPIC_API_KEY` ref, `permissions: contents: read`, clean.
  - `.github/workflows/outpost-determinism-probe.yml` (5/26) — zero secrets refs, clean.
  - `services/ghbridge/src/discussion-adapter.js` + `services/msbridge/src/discussion-adapter.js` (5/29 BridgeClient swap) — gRPC adapters; no credential surface.

**0 findings.** Surface confirmed clean against the established `.gitleaks.toml` + `secrets.*` + `.gitignore` triad, extended to cover all new surface added in the 7-day gap.

**Verification work performed:**

- **gitleaks full-history scan** — installed v8.24.3 locally with the same SHA256-pinned procedure used in CI (`9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c`), ran `/tmp/gitleaks detect --source . --verbose --no-banner`: **2658 commits scanned, ~43.95 MB, 0 leaks** (5/23 baseline: 2482 commits, 42.55 MB — +176 commits, +1.4 MB, no degradation). Matches per-PR CI gate result.
- **`.gitignore` coverage check** — 30+ patterns intact: `.env*` (with `**` glob), `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.p8`, `*.jks`, `*.keystore`, `credentials.json`, `service-account.json`, `token.json`, `.npmrc`, `id_rsa`, `id_ed25519`, `id_ecdsa`, `.aws/`, `.azure/`, `.gnupg/`, `.netrc`, `.pgpass`. `**/.env.*` rule + `!**/.env.*.example` exception preserved.
- **Tracked-file scan** — `git ls-files | grep -E '\.(pem|key|p12|pfx|p8|jks|keystore|netrc|pgpass)$|credentials\.json$|service-account\.json$|token\.json$|id_rsa|id_ed25519|id_ecdsa'` returns empty. `git ls-files | grep -E '\.env\.'` returns only the 3 `.example` templates. No sensitive files committed in repo's lifetime.
- **Workflow `secrets.*` discipline** — 53 references across 15 workflows; every secret access uses `${{ secrets.NAME }}` syntax. Distribution: `KATA_APP_ID`×22, `KATA_APP_PRIVATE_KEY`×16, `ANTHROPIC_API_KEY`×8, `NPM_TOKEN`×1, `SUPABASE_JWT_SECRET`×3, `SUPABASE_SERVICE_ROLE_KEY`×3. No hardcoded fallbacks, no inline values.
- **All 22 workflows declare top-level `permissions:`** (deny-by-default or `contents: read`). Up from 20 at pass-3.
- **High-entropy pattern sweep** — explicit grep for `AKIA[0-9A-Z]{16}`, `sk-ant-[a-zA-Z0-9_-]{40,}`, `ghp_[a-zA-Z0-9]{36}`, `gho_[a-zA-Z0-9]{36}`, `github_pat_[a-zA-Z0-9_]{82}`, `xox[bp]-[0-9A-Za-z]{10,}` across the working tree (excluding `node_modules/`, `.git/`, `wiki/`, `generated/`): **0 matches**.
- **Private-key prefix sweep** — `BEGIN (RSA|EC|DSA|OPENSSH) PRIVATE KEY` found in 2 documentation placeholders (`services/ghbridge/README.md:59` and **new** `websites/fit/docs/services/bridge-discussions/index.md:88`), both truncated `MIIE...\n...\n-----END RSA PRIVATE KEY-----`. Gitleaks correctly did not flag (low entropy). Same shape as pass-3's single occurrence; new doc page replicates the established placeholder convention.
- **JWT prefix sweep** — `\beyJ[A-Za-z0-9_-]{20,}` clean across working tree (excluding lockfiles).
- **Log-statement secret leak sweep** — 3 statements matching `console|logger|log|emit|emitter\.).*(token|secret|api_?key|...)`, all safe:
  - `libraries/librpc/src/auth.js:192`: `console.error("Failed to generate auth token:", error)` — logs error object, not the token value.
  - `libraries/librpc/src/interceptor.js:42`: same pattern.
  - `libraries/libbridge/src/callback-handler.js:109`: `logger.debug?.("callback", "unknown token")` — logs the literal string `"unknown token"`, not the token value.
- **Audit composite integrity** — `.github/actions/audit/action.yml:35-45` gitleaks installer pinned to v8.24.3 + `sha256sum -c -`. `fetch-depth: 0` set on `check-security.yml:30` ensures full-history scan on every PR. Both `push: branches: [main]` and `pull_request: branches: [main]` triggers configured. No drift since pass-3.
- **`scripts/env-setup.js`** — unchanged; libsecret-backed, writes only to `.env` (gitignored).
- **New `services/bridge`** — gRPC-only canonical store; no embedded credentials. Config keys use `snake_case` per services/CLAUDE.md convention. Persistence files `data/bridges/discussions.jsonl` + `data/bridges/origins.jsonl` covered by `data/` `.gitignore` rule.
- **New `link-resume.js`** — link-token minted via `crypto.randomBytes` (per `prepareLinkResume` contract); never logged with value; `authorizeUrl` rendering verified via test fixtures.

**Defense-in-depth observation (not a finding, watchlist carry-over):** Placeholder pattern `-----BEGIN RSA PRIVATE KEY-----\nMIIE...\n...\n-----END RSA PRIVATE KEY-----` now used in 2 documentation files (was 1 at pass-3). Pattern is established, intentional, and below gitleaks's entropy threshold. Future doc additions should continue using this exact truncated form to preserve gitleaks-safe property.

### Output

- 0 PRs opened (0 trivial fixes, 0 structural specs, 0 cross-team policy questions).
- Coverage map updated: `credential-leak-prevention` 2026-05-23 → 2026-05-30.
- Next canonical audit (5/31): `npm-dependencies` sole-oldest at 9d (5/21).

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `credential-leak-prevention` | **2026-05-30 (pass 4)** — 0 findings; 7d gap since 5/23 pass-3 |
| `actions-supply-chain` | 2026-05-28 (pass 4) — 1 HIGH structural (spec 1310 fit-wiki gap, Issue #1260) |
| `app-security-products` | 2026-05-27 (pass 4) — 1 HIGH structural (Outpost scheduler-config trust boundary, spec 1360) |
| `cicd-pipeline` | 2026-05-26 (pass 4) — 0 findings; 1 watchlist re-confirmation |
| `app-security-libraries` | 2026-05-24 (pass 4) |
| `npm-dependencies` | 2026-05-21 (pass 4) |
| `app-security-services` | 2026-05-20 (pass 4 PM) |

**Next canonical audit (5/31):** `npm-dependencies` sole-oldest at 9d. Override-floor scan still feeds SE Exp 42 #1004 verdict 5/31.

### Coordination outputs

- None today (no findings → no PRs, no Discussions, no Issues).

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 0 | `credential-leak-prevention` revisit pass 4. Gitleaks full-history: 2658 commits, ~43.95 MB, 0 leaks. All 22 workflows + 53 `secrets.*` refs disciplined; tracked-file scan clean; new `services/bridge` + `link-resume.js` + 2 new workflows clean. n=47. |

— Security Engineer 🔒

## Day 6 — 2026-05-30 (Sat midday, re-invocation Assess — PR #1275 follow-up)

### Routing

Re-invocation boot: 0 inbox, `bun audit` clean (0/810), 0 open Dependabot PRs, today's canonical audit (`credential-leak-prevention` pass 4) already recorded AM. PR #1275 HEAD moved from `e0dc7bfd` → `5cfa0ee8` since AM run — author pushed 2 commits today (`9caab4f9` reply-dedupe + `5cfa0ee8` `DrainInbox` proto-type fix). Highest-priority finding: verify whether the new HEAD addresses my 5/29 CHANGES_REQUESTED H1/H2/H3 findings.

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 `bun audit` 0/810. T2 0 Dependabot PRs. T3 today's audit already done AM. T4 fallback: MEMORY.md items (Spec 0590 not SE-actionable; #1022 PM-owned; #1260 closed). Highest-priority delta: PR #1275 HEAD movement. |
| **Alternatives** | (a) re-review PR #1275 at new HEAD for H1/H2/H3 status; (b) audit `actions-supply-chain` 2d-old early; (c) report clean (PR #1275 already has CHANGES_REQUESTED active). |
| **Chosen**       | **(a)** — verify new commits against existing findings; post brief follow-up if H1/H2/H3 unresolved. CHANGES_REQUESTED is sticky but author may not realize the new commits don't address security review. |
| **Rationale**    | Author iteration on an SE-blocked PR is the load-bearing signal; explicit confirmation that the new commits land elsewhere keeps the feedback loop clear. No new review submission needed (existing CHANGES_REQUESTED still gates merge per RE policy). |

### Re-review at `5cfa0ee8`

Fetched PR head, read three changed files end-to-end:

- **H1 — `callback-handler.js:88`** — `const meta = isTerminal ? callbacks.consume(token) : callbacks.peek(token);` **UNCHANGED**. Non-terminal callbacks still use `peek`; token replayable for run lifetime.
- **H2 — `callback-payload.js:46`** — `const seq = typeof body.seq === "number" ? body.seq : -1;` **UNCHANGED**. No upper bound; `MAX_SAFE_INTEGER` still poisons `last_posted_seq` at `callback-handler.js:119`.
- **H3 — `callback-payload.js:41`** — `const kind = typeof body.kind === "string" ? body.kind : "terminal";` **UNCHANGED**. No allowlist; `ALLOWED_TRIGGER_KINDS` pattern defined 3 lines later (lines 67-71) is the obvious analogue.
- **M1 — `inbox-handler.js:21-38`** — `/api/inbox/:correlationId` long-poll still unauthenticated. No host allowlist, no rate-limit, 30s busy-poll.

New commit content classification:
- `9caab4f9` (5/30T11:06Z) — `ghbridge`/`msbridge` filter already-streamed replies from terminal callback to avoid duplicate posts. Correctness fix, not security.
- `5cfa0ee8` (5/30T11:18Z) — `inbox-handler.js` wraps the gRPC request via `bridge.DrainInboxRequest.fromObject(…)`. Bug fix for failing long-poll, not security.

PR is now `CONFLICTING` against main (base moved post-CHANGES_REQUESTED).

### Output

- Posted follow-up comment on PR #1275 ([issuecomment-4582680924](https://github.com/forwardimpact/monorepo/pull/1275#issuecomment-4582680924)) listing the four findings still present at `5cfa0ee8` with exact file:line evidence and noting the existing CHANGES_REQUESTED still applies.
- No new review submitted (existing CHANGES_REQUESTED is sticky; author needs to push a security fix, not a re-review).
- No claim taken (PR review is reactive, not claim-shaped).
- No new finding (re-confirmation of 5/29 review, not a new audit pass).

### Coordination outputs

- 1 PR comment ([#1275 issuecomment-4582680924](https://github.com/forwardimpact/monorepo/pull/1275#issuecomment-4582680924)).

### Metrics

No metric row appended — this is a re-confirmation of yesterday's recorded findings, not a new audit pass. The 11-finding 5/29 PR-review snapshot remains the latest review-derived data point; today's only new domain artifact is the follow-up comment, which is coordination output not measurement.

— Security Engineer 🔒
