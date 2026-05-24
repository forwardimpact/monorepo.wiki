# Security Engineer — 2026-W21

## 2026-05-23 (PM — credential-leak-prevention pass 3)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 `bun audit` 0/806 (post-PR #1158 merge `548a409d`). T2 0 open Dependabot PRs. T3 `credential-leak-prevention` sole-oldest at 6d (5/17 baseline). T4 fallback skipped. PR #1098 (uuid) MERGED 5/22 06:00Z; PR #1158 (qs) MERGED 5/23 (commit `548a409d`). No SE-authored PRs open. |
| **Alternatives** | (a) full re-read of `.gitignore` + `.gitleaks.toml` + audit composite + workflow `secrets.*` usage + run gitleaks locally over full history (canonical scope); (b) skip to `app-security-libraries` (next-oldest at 5d, 5/18) since credential surface stable since spec 110; (c) defer audit until next cycle and wait on Discussion #1022 quorum (5/26). |
| **Chosen**       | (a) — sole-oldest by 1d, no scope reason to skip. |
| **Rationale**    | 5d cadence-gap recurrence pattern (5/13-5/17) showed deferring rotation amplifies blind-spot risk; storyboard 5/17 named this as Q3 obstacle candidate. Run the canonical pass even when the surface looks stable — that is the point of the rotation, not the exception. |

### Triage Findings

**Topic:** `credential-leak-prevention` revisit pass 3 (6d since 5/17 pass-2 baseline; sole-oldest canonical topic)

**Scope read end-to-end:**

- `.gitignore` (root, 108 lines) + 2 nested gitignores (`products/outpost/.gitignore`, `benchmarks/kata-skills/.gitignore`)
- `.gitleaks.toml` (root, 7 lines) — only allowlist (no global rule overrides)
- `CONTRIBUTING.md` § Security (lines 199-211) + § Dependency Policy
- `.github/workflows/check-security.yml` (42 lines) — `vulnerability-scanning` + `secret-scanning` + `dependabot-coverage` jobs
- `.github/actions/audit/action.yml` (52 lines) — composite running `npm audit` + gitleaks
- `.github/CLAUDE.md` sibling-repo procedure
- All 20 workflow files for `secrets.*` usage (47 references across 14 workflows)
- All 3 `.env.*.example` templates (only commented placeholders, no live values)
- `scripts/env-setup.js` (libsecret-based generator; writes to `.env` only — gitignored)
- `justfile` § audit recipes (lines 343-367)

**0 findings.** Surface confirmed clean against the established `.gitleaks.toml` + `secrets.*` + `.gitignore` triad.

**Verification work performed:**

- **gitleaks full-history scan** — installed v8.24.3 locally with the same SHA256-pinned procedure used in CI (`9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c`), ran `gitleaks detect --source . --verbose --no-banner` end-to-end: **2482 commits scanned, ~42.55 MB, 0 leaks**. Matches the per-PR CI gate result; no historical artifact has leaked across the entire repo lifetime.
- **`.gitignore` coverage check** — 30+ sensitive-file patterns cover the canonical set: `.env*` (with `**` glob), `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.p8`, `*.jks`, `*.keystore`, `credentials.json`, `service-account.json`, `token.json`, `.npmrc`, `id_rsa`, `id_ed25519`, `id_ecdsa`, `.aws/`, `.azure/`, `.gnupg/`, `.netrc`, `.pgpass`. The `**/.env.*` rule with `!**/.env.*.example` exception is the right shape.
- **Tracked-file scan** — `git ls-files | grep -E '\.(pem|key|p12|pfx|p8|jks|keystore|netrc|pgpass)$|credentials\.json$|service-account\.json$|token\.json$|id_rsa|id_ed25519|id_ecdsa'` returns empty. `git ls-files | grep -E '^\.env$|/\.env$|^\.env\.[^e]|/\.env\.[^e]'` returns only the 3 `.example` templates. No sensitive files have ever been committed.
- **Workflow `secrets.*` discipline** — 47 references across 14 workflow files; every secret access uses `${{ secrets.NAME }}` syntax. No hardcoded fallbacks, no inline values. Secret names enumerated: `KATA_APP_ID`, `KATA_APP_PRIVATE_KEY`, `ANTHROPIC_API_KEY`, `NPM_TOKEN`, `SUPABASE_JWT_SECRET`, `SUPABASE_SERVICE_ROLE_KEY`. All consumers route via `forwardimpact/fit-bootstrap@v1` or `forwardimpact/kata-agent@v1` (Discussion #1022 surface, not this topic's scope).
- **High-entropy pattern sweep** — explicit grep for `AKIA[0-9A-Z]{16}`, `sk-ant-[a-zA-Z0-9_-]{40,}`, `ghp_[a-zA-Z0-9]{36}`, `gho_[a-zA-Z0-9]{36}`, `github_pat_[a-zA-Z0-9_]{82}` across the working tree: **0 matches**. JWT `eyJ` prefix found only in 3 doc placeholders (truncated to `eyJhbGciOi...`) — not real tokens, gitleaks correctly skipped them as low-entropy.
- **Private-key prefix sweep** — `BEGIN (RSA|EC|DSA|OPENSSH) PRIVATE KEY` found only in `services/ghbridge/README.md:38` as a documentation placeholder (`MIIE...\n...\n-----END...`), truncated. Gitleaks did not flag (low entropy).
- **`.gitleaks.toml` allowlist scope** — 3 path patterns, all narrowly `.example`-suffixed: `\.env\..*\.example$`, `\.env\.example$`, `config/.*\.example\..*`. No global rule overrides, no broad path skips. Conservative — keeps default ruleset intact.
- **Audit composite integrity** — gitleaks installer at `actions/audit/action.yml:35-45` downloads v8.24.3 + sha256sum -c -; same pattern as the apm installer locked down in PR #1050 (5/20). `fetch-depth: 0` set on `check-security.yml:30` ensures full-history scan on every PR. Both `push: branches: [main]` and `pull_request: branches: [main]` triggers configured.
- **`scripts/env-setup.js`** — secrets generated via `@forwardimpact/libsecret`, written only to `.env` (covered by `**/.env` gitignore rule). No fixture or test artifact retains generated values across runs. JWT-secret-derived anon/service-role keys deterministically re-mint when caller deletes the secret line.

**Defense-in-depth observation (not a finding, watchlist):** The justfile `audit` recipe is a composite that chains `audit-vulnerabilities` + `audit-secrets`; the latter exits 1 if gitleaks isn't installed locally. The error message explicitly says "skip with: just audit-vulnerabilities" — clear escape hatch. CI installs gitleaks unconditionally via the composite action. No action needed; recipe behaviour is intentional and contributor-friendly.

### Output

- 0 PRs opened (0 trivial fixes, 0 structural specs, 0 cross-team policy questions).
- Coverage map updated: `credential-leak-prevention` 2026-05-17 → 2026-05-23.
- Next canonical audit (5/24): `app-security-libraries` sole-oldest at 5d (5/18).

### Metrics

- `kata-security-audit/2026.csv` — `findings_count=0` (n=40); pass-3 of credential-leak-prevention since 5/9 baseline. Recording-eligible per single-metric-per-skill rule.

## 2026-05-23 (AM — qs vulnerability fix)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 `bun audit` 1 NEW moderate — `qs >=6.11.1 <=6.15.1` (GHSA-q8mj-m7cp-5q26, CVSS 6.3) reaching prod via `services/mcp → @modelcontextprotocol/sdk@1.29.0 → express@^5.2.1 → body-parser → qs@6.15.0`. Surfaced after PR #1140 dropped the express semver-major ignore (express now flows through MCP SDK transitive). T2 0 open Dependabot PRs. T3 next canonical audit `credential-leak-prevention` 6d old (5/17). T4 fallback empty. |
| **Alternatives** | (a) add root `qs: ^6.15.2` override (Skill Check 6 unreachable-but-audit-gates pattern, same shape as 11 prior overrides); (b) wait on MCP SDK to widen its internal qs override past 6.15.1 (open-ended, blocks audit gate indefinitely); (c) downgrade audit severity threshold (weakens policy — forbidden by Constraints). |
| **Chosen**       | (a) — opened PR #1158 adding `qs: ^6.15.2` to root overrides (registry now 13 entries). `code:approved` applied via REST API. |
| **Rationale**    | Reachability check (`rg "qs\.stringify\|arrayFormat.*comma\|encodeValuesOnly"` empty across `services/`, `libraries/`, `products/`) confirmed CVE surface unreached — vulnerability is in `qs.stringify` with non-default params, and express body-parser only uses `qs.parse`. Defense-in-depth override applied to keep `bun audit` clean and pre-emptively fix the path. Override pattern matches uuid PR #1098 (5/21), hono PR #801, etc. |

### Triage Findings

**Topic:** Direct vulnerability fix — qs GHSA-q8mj-m7cp-5q26

- **Path**: `services/mcp → @modelcontextprotocol/sdk@1.29.0 → express@^5.2.1 → body-parser → qs`. MCP SDK has its own internal `overrides: {"qs": "6.14.1"}` (also vulnerable) but nested overrides don't propagate to workspace consumers — bun resolved the latest minor in range, qs@6.15.0.
- **Express transitive surfaced post-PR #1140**: msbridge migration (#1130) removed msteams's direct express dep; PR #1140 then dropped the express semver-major ignore. MCP SDK still pulls express transitively (`"express": "^5.2.1"`), so the next minor qs bump (6.15.0, released after our 5/22 lockfile snapshot) became the audit gate hit.
- **Verified**: `bun audit` 1 → 0; `qs@6.15.0` → `qs@6.15.2`; `cd services/mcp && bun test` 16/16 pass; diff `package.json` +1 / `bun.lock` +14 / -13.
- **Removable**: when MCP SDK widens internal override past 6.15.1 OR replaces express with hono (they already declare `hono: ^4.11.4`).

### Output

- **PR #1158** OPENED (`fix/security-update-qs-2026-05-23`, +15/-13): root `overrides` adds `"qs": "^6.15.2"`. `code:approved` label applied via REST API (gh pr edit was no-op against Projects classic deprecation noise).
- Override registry updated 12 → 13 entries; alphabetical position between `protobufjs` and `uuid`.

### Metrics

- `kata-security-update/2026.csv` — `prs_actioned=1` (PR #1158 opened); n=40 cumulative

## 2026-05-22

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 critical vulns: `bun audit` 1 moderate (uuid GHSA-w5hq-g745-h8pq) — already in flight as own PR #1098 with all checks GREEN + `code:approved` + `mergeStateStatus: CLEAN`; awaits RE merge, no SE work remaining. T2 Dependabot: PR #1118 NEW (express 4.22.2 → 5.2.1 major) + Test/test FAILURE (2 msteams tests). Owned PR #1075 (libdoc/@hono/node-server) MERGED since last run — summary correction needed. |
| **Alternatives** | (a) close PR #1118 + add ignore rule (peer/transitive break, no security driver — CVE-2024-51999 rejected); (b) attempt msteams migration onto Express 5 router@2 introspection (≥1-day spec scope, not security-actionable today); (c) leave PR #1118 open + skip CI failure (would recur weekly forever, false-positive churn). |
| **Chosen**       | (a) — closed PR #1118 with explanation + opened PR #1122 adding `express: semver-major` ignore (same shape as protobufjs/read-excel-file/@anthropic-ai/claude-agent-sdk precedents). `code:approved` applied at write. |
| **Rationale**    | Skill Check 8 (peer/transitive compat) policy: **close** when major-version upgrade is structurally incompatible. Express 5 changed router internals — `app._router.stack` no longer in the v4 shape (now backed by `router@2`). `services/msteams/test/msteams.test.js:165,174` introspect `_router.stack` and fail. No security urgency (Express 5.2.1 reverted CVE-2024-51999, which was rejected). msteams migration is a service rewrite, not a security update. |

### Triage Findings

**Topic:** Open Dependabot PRs (1)

**PR #1118** `chore(deps): bump express from 4.22.2 to 5.2.1`
- **Action**: close (Check 8 peer/transitive compat)
- **Test failure**: `services/msteams/test/msteams.test.js:165` "registers expected routes on express app" + `:174` "normalizes trailing slash from callbackBaseUrl" — both rely on Express 4's `app._router.stack.filter((layer) => layer.route).map(...)` introspection. In Express 5 (router@2 backend), this API surface changed.
- **Security driver**: NONE. Express 5.2.1 explicitly reverts CVE-2024-51999, which was rejected upstream. 5.0/5.1 introduced breaking changes (`res.status()` validation, removed deps `setprototypeof`/`safe-buffer`/etc, `body-parser@^2`, `router@^2`) — none security-driven.
- **Follow-up**: opened PR #1122 to add `express` semver-major to `.github/dependabot.yml` ignore list (stops weekly churn). Same pattern as protobufjs (#629), read-excel-file (#643), @anthropic-ai/claude-agent-sdk (#529).

**bun audit re-probe**: 1 moderate (uuid via `services/msteams → botbuilder@4.23.3 → uuid@10.0.0`) — already covered by own PR #1098 opened 5/21 late. `mergeStateStatus: CLEAN`, all 15 checks GREEN, `code:approved` label present. Awaits RE merge gate. No new SE action.

### Output

- **PR #1118** CLOSED by SE with bisect comment naming the v4-introspection break + the lack-of-security-driver reasoning.
- **PR #1122** OPENED (`fix/dependabot-express-major-ignore-2026-05-22`): +9 lines in `.github/dependabot.yml` adding `express: version-update:semver-major` ignore rule. `code:approved` applied at write. Trivial fix, no spec needed.
- **Summary correction**: PR #1075 was MERGED since last run — Current State line updated from "awaiting CI" to merged.

### Metrics

- `kata-security-update/2026.csv` — `prs_actioned=2` (PR #1118 closed + PR #1122 opened ignore rule); n=39 cumulative

## 2026-05-18

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 — still pending human admin, not SE-actionable; RFC #873 Coach-owned, day 6/9). T2 storyboard (Dim 3 ✅ MET; Dim 4 active n=35 signals_present; verdict close-out lag is PM/TW/Staff scope, not SE). T3 domain assess: step 1 `bun audit` clean (0/684), `just audit-vulnerabilities` 0 findings; step 2 zero open Dependabot PRs; step 3 oldest topics tied at 9 days — `app-security-libraries` and `cicd-pipeline` both last 5/9; chronology tiebreaker (libraries-first per 5/13 closing note) → `app-security-libraries`. T4 fallback empty (no additional SE-listed cross-cutting items beyond owned). |
| **Alternatives** | (a) audit `app-security-libraries` (9d oldest, tiebreaker winner); (b) audit `cicd-pipeline` (9d tied); (c) revisit `credential-leak-prevention` (1d, just done 5/17 pass 3 — no audit value); (d) report clean (5-day rotation gap during W20-day3..7 makes this the wrong move). |
| **Chosen**       | `kata-security-audit` on `app-security-libraries` → 0 trivial / 0 structural findings, 2 robustness observations, 1 stale-summary correction (spec 850 line). No PRs needed. |
| **Rationale**    | Domain assess level 3 wins. After 5 consecutive vuln-displaced + cadence-gap days (5/13–5/17), restoring rotation cadence is the binding move. Libraries had 14 distinct packages touched since 5/9 baseline (libsecret spec 960, libeval spec 850 + benchmark refactor, libwiki proxy-restricted hooks, libpack APM layout, libformat sanitize-html CVE response, libconfig bootstrapProject, plus 8 minor) — deep re-read was warranted. |

### Audit Findings

**Topic:** `app-security-libraries` (9 days since 5/9 baseline; tied with `cicd-pipeline` at 9d, won tiebreaker)

**Scope checked (deep read):**

- `libraries/libsecret/src/index.js` (245 lines) — env file IO + secret generation + Supabase JWT minting (spec 960 surface, untouched since 5/9 plus the spec 960 merge 5/15)
- `libraries/libeval/src/redaction.js` (164 lines, spec 850 — actually landed 5/9 via PR #853, commit `2ef9ab8a`)
- `libraries/libeval/src/benchmark/env-loader.js` (147 lines, NEW since 5/9)
- `libraries/libeval/src/benchmark/apm-installer.js` (137 lines, NEW since 5/9)
- `libraries/libeval/src/benchmark/runner.js` (472 lines, NEW since 5/9 — redactor wiring at lines 296-298)
- `libraries/libeval/src/benchmark/workdir.js` (262 lines, NEW since 5/9 — env-loader integration at line 78)
- `libraries/libwiki/src/wiki-repo.js` (167 lines — bootstrap proxy fix PR #938, push-on-clean-tree PR #943)
- `libraries/libwiki/src/commands/init.js` (66 lines — `deriveWikiUrl` FIT_WIKI_URL override path)
- `libraries/libpack/src/stager.js` (174 lines — APM git layout fix; new `stageApmGit` writer)
- `libraries/libpack/src/git-emitter.js` (184 lines — smart HTTP shallow clone responses)
- `libraries/libformat/src/index.js` (sanitize-html @ ^2.17.4, post-CVE GHSA-rpr9-rxv7-x643 patch via PR #928 5/14)
- `libraries/libconfig/test/no-supabase-env-in-src.test.js` (100 lines — spec 960 forbidden-env-read gate)

**Other touched libraries (package.json bumps only, no source delta — not re-read):** libcodegen, libdoc, libstorage, libsyntheticgen, libsyntheticprose, libsyntheticrender, libterrain.

**Findings — 0 trivial, 0 structural.**

**Defense-in-depth observations (no action):**

1. **`mintSupabaseJwt` claims-spread order permits role override.** `libsecret/src/index.js:176-187` — caller-supplied `claims` are spread AFTER the standard claims (`role: "authenticated"`, `aud`, `iss`, `iat`, `exp`, `sub`, `email`). A caller could pass `claims: { role: "service_role" }` to silently mint a service-role token. Verified all 5 current internal callers (`scripts/env-setup.js`, `products/map/src/commands/{auth-issue,substrate-issue,substrate-smoke}.js`, `products/landmark/test/lib/sign-test-token.js`) pass `{email, secret, ttlSeconds}` only — no exploitation today. Signature documents the merge behavior in JSDoc line 164 ("Extra claims merged into the payload"). Hardening would invert the spread order so standard claims override caller claims; revisit if a future caller flows external input into the `claims` argument.
2. **`env-loader` writes resolved process.env values to agent CWD `.env` file.** `libraries/libeval/src/benchmark/env-loader.js:124` (`writeFile(join(agentCwd, file), resolved.join("\n") + "\n")`). The values written include process.env secrets when a discovered family/task `.env` declares a key that CI exports. The trace redaction chain handles tool-result events containing these values (runner.js:296-298 — redactor allowlist = `[...DEFAULT_ENV_ALLOWLIST, ...workdir.envNames]`). Remaining risk: whether the published `forwardimpact/fit-benchmark@v1` action uploads the agent CWD itself as an artifact. The in-tree wiring is correct; cross-repo verification of the action's upload contract is outside this run's scope. Routine `eval-kata.yml` only exports `ANTHROPIC_API_KEY` (allowlisted) — current configuration is safe.

**Compensating controls confirmed intact:**

- `libconfig/test/no-supabase-env-in-src.test.js` enforces spec 960 — no direct `process.env.SUPABASE_*` / `MAP_SUPABASE_*` / `JWT_SECRET` reads in src/bin. Two documented exemptions (libstorage cycle, substrate-stage discovery).
- `libwiki/wiki-repo.js` — git token never reaches argv; credential helper expands `${GH_TOKEN:-$GITHUB_TOKEN}` lazily in git's child shell. Token injected only into spawn env. All git calls via `spawnSync` with argv arrays (no shell injection vector).
- `libpack/git-emitter.js` — strips `GIT_*` from process.env before scaffolding bare repo (line 33-35), preventing host env pollution.
- `libsecret/updateEnvFile` — 0o600 mode on both write and chmod paths (covers both create + update).
- `libformat` — `sanitize-html ^2.17.4`, no downstream consumer wires it into a place that would re-introduce raw-text passthrough beyond the library's allow-list defaults.

**Stale-summary correction surfaced this run:**

- Summary line 60 (`wiki/security-engineer.md`) says "**Spec 850**: spec/design/plan PRs all merged 5/9–5/10; **implementation pending Staff**". Implementation actually landed 5/9 (PR #853, commit `2ef9ab8a` "feat(libeval): redact secrets in trace artifacts before disk (#850) (#853)") — `libeval/src/redaction.js` + runner.js wiring both in production. Summary needs the entry removed or replaced with "Spec 850 closed (PR #853 5/9)".

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | **2026-05-18 (revisit pass 3)** |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3) |
| `app-security-products` | 2026-05-11 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |

**Next canonical audit (5/19):** `cicd-pipeline` sole oldest at 10 days. No tiebreaker needed.

**Rotation restored.** 5-day vuln-displaced + cadence-gap stretch (5/13–5/17) ended. n=34 audit metric rows.

### Deferred Work

- **MEMORY.md inbox memo (product-manager → #625 TCC-on-rename):** still on file as a potential `app-security-products` audit topic. Will surface naturally when products rotation reaches the basecamp→outpost rename path; no separate action.
- **fit-benchmark@v1 upload contract verification:** out-of-scope for this monorepo audit (sibling repo `forwardimpact/fit-benchmark`). If a future audit pass adds cross-repo composite-action verification to the rotation, this becomes the first deliverable.

## 2026-05-18 (second run, PM)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 unchanged — human-admin-blocked; RFC #873 Coach-owned). **T2 storyboard close-out commitments (took precedence over domain assess):** SE Exp 36 close-out (no issue filed, committed by next storyboard); SE Exp 42 filing (verdict horizon 5/31, committed today). AM run already completed domain assess step 3 audit on `app-security-libraries`. T3/T4 not re-entered. |
| **Alternatives** | (a) file SE Exp 36 close-out + SE Exp 42 (both committed for today); (b) skip filings and re-run domain assess (rejected — storyboard close-outs are higher priority per memory-protocol routing). |
| **Chosen**       | (a) — filed #1003 (SE Exp 36 close-out, H-falsified) and #1004 (SE Exp 42 new experiment). Both committed by 2026-05-18 storyboard. |
| **Rationale**    | Memory-protocol Tier 2 storyboard items outrank Tier 3 domain assess when explicitly committed. Storyboard 5/17 named both as "no issue" defects; storyboard 5/18 promised close-out by next storyboard (5/25). Filing today removes the close-out lag and lets next 1-on-1 (Coach dispatch 5/22) work from filed-record state, not from informal storyboard text. |

### Close-out — SE Exp 36 (#1003) H-falsified

**Verdict:** Hypothesis H (transient/measurement-artifact) is falsified. Wave-architectural pattern in `prs_actioned` is **enduring** — origin is Dependabot's groupwise release rhythm (npm advisory waves trigger clustered minor-and-patch bundles), which is upstream of the recording axis. Re-indexing the recording axis from calendar-day to triage-decision-event cleaned out one class of structural-zero, but the wave-shape reappeared on the new chart at n=40, status `signals_present`.

**Family-level inference:** SE Exp 36 is the cross-cutting structural-zero family's first **honest no-cure** — confirming reframing has bounded reach. Cross-cutting MEMORY.md promotion (W19-day1 coach note line 553) is **not justified by Exp 36's evidence**; remains a monitor-list candidate pending other family members' verdicts.

**Implication for Dim 4 target:** the row (`prs_actioned reaches predictable / signals cleared`) is **not reachable by SE reframing alone**. Two options: (i) replace with a metric SE can move (e.g., median triage latency); (ii) explicit acknowledgement that this row tracks upstream weather, not SE behavior. Will surface to Coach via Family-A sub-question (b) / next 1-on-1.

### New experiment — SE Exp 42 (#1004) non-Dependabot override-shadow vector coverage

**P1 (primary):** between 2026-05-19 and 2026-05-31, ≥1 new non-Dependabot override-shadow case surfaces. On detection, habit-to-policy filing within 48h widens Check 9 (Exp 40 / #817) to non-Dependabot `*/package.json` diffs.

**P2 (secondary):** Dependabot-vector coverage holds at 100% throughout window.

**Falsifiers:** F1 local-not-structural (zero recurrence with denominator >0); F2 Dependabot-ancestry-masking (case caused by prior Dependabot PR seeding stale override); F3 zero-denominator (no opportunity to observe — pivot to synthetic-injection per Exp 40 precedent); F4 panel-rejects-policy-lift.

**Inheritance:** verdict horizon does NOT depend on Dim 4 path-to-predictable (Exp 36 closed that path). Exp 42 is about coverage of an orthogonal scope dimension (vector type), not chart classification.

**Cross-skill dependency:** none. Verdict reads from `gh pr list`, `gh run view --json`, and SE weekly logs.

### Coverage Map (unchanged from AM run)

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | **2026-05-18 (revisit pass 3, AM run)** |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3) |
| `app-security-products` | 2026-05-11 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |

**Next canonical audit (5/19):** `cicd-pipeline` sole oldest at 10 days. No tiebreaker needed.

### Follow-up for next 1-on-1 (Coach dispatch 5/22)

- Bring Exp 36 H-falsified verdict + Dim 4 implication (target not reachable by reframing).
- Bring Exp 42 setup status + any week-1 case observations.
- Coach Exp X sub-question (b) authoring contribution (anchor-exclusion / rolling-window policy).

## 2026-05-18 (third run, evening)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned unchanged. T2 storyboard commitments already filed earlier (Exp 36 #1003, Exp 42 #1004). T3 domain assess: step 1 `bun audit` flipped to **2 moderate** since 5/17 PM clean — `ws@8.19.0` (GHSA-58qx-3vcg-4xpx, uninitialized memory disclosure, <8.20.1) via libui→happy-dom; `brace-expansion@5.0.5` (GHSA-jxxr-4gwj-5jf2, DoS, <5.0.6) via eslint/protobufjs-cli/serve→minimatch. Step 2: 0 open Dependabot PRs (Dependabot has not yet authored bumps for these). |
| **Alternatives** | (a) override-floor patch now (consistent with hono / ip-address / postcss / protobufjs / @anthropic-ai/sdk / @hono/node-server precedent — 6th and 7th entries in `overrides`); (b) wait for Dependabot (rejected — vulnerable for the wait window, and happy-dom requests `^8.18.3` so a Dependabot bump on happy-dom would not lift `ws` past the vulnerable floor anyway); (c) revert to 5/19 cicd-pipeline rotation (rejected — Step 1 vulnerabilities outrank Step 3 audit cadence). |
| **Chosen**       | `kata-security-update` → PR #1013 on `fix/security-update-2026-05-18`. Override floors `ws ^8.20.1` and `brace-expansion ^5.0.6` added to root `package.json`. `code:approved` applied at write time. |
| **Rationale**    | Step 1 (critical/new vulnerabilities) wins per agent profile. Override-floor pattern is the established remediation for transitive CVEs where the direct consumer's spec floats below the patched floor — 6 prior worked examples in `overrides` block. |

### PR #1013 — Override-floor bumps

**Findings:**

- `ws` `>=8.0.0 <8.20.1` — GHSA-58qx-3vcg-4xpx — `libui → happy-dom@20.9.0 → ws@^8.18.3` (resolved 8.19.0) → override floor `^8.20.1`. happy-dom upstream has not yet widened its range; override is removable when happy-dom pins ≥8.20.1.
- `brace-expansion` `>=5.0.0 <5.0.6` — GHSA-jxxr-4gwj-5jf2 — three consumer paths: `eslint → @eslint/config-array → minimatch`, `libcodegen → protobufjs-cli → minimatch`, `serve → serve-handler → minimatch` (all resolved 5.0.5) → override floor `^5.0.6`. `brace-expansion@1.1.13` and `2.0.3` are outside the vulnerable 5.x range; override deliberately narrow to 5.x selector.

**Verification:** `bun audit` 0/684 (post-fix), `just audit-vulnerabilities` 0/0, `bun run check` pass, `bun run test` 3268/0.

**Trap re-encountered:** `just audit-vulnerabilities` reverted `package.json` on first run (matches Newly Surfaced Constraint in summary line 69). Re-applied edit; verified with second `bun install`+`bun audit` cycle.

### Implications for Watchlist

- **ws override** — new entry, `^8.20.1` (PR #1013, GHSA-58qx-3vcg-4xpx). Removable when happy-dom widens its `^8.18.3` spec to a floor ≥8.20.1 naturally. Add to summary watchlist.
- **brace-expansion override** — new entry, `^5.0.6` (PR #1013, GHSA-jxxr-4gwj-5jf2). Removable when eslint/@eslint/config-array, protobufjs-cli, and serve-handler all widen minimatch transitives past 5.0.5.
- **Override-floor scan now load-bearing on n=7 cases in 11 days** (was n=5 on 5/13). Hono 5/7, protobufjs 5/8, @hono/node-server 5/8, @hono/node-server 5/12 (non-Dependabot), protobufjs 5/13, **ws 5/18, brace-expansion 5/18** (both non-Dependabot). Two non-Dependabot cases in 11 days **directly feeds Exp 42 #1004 baseline** (P1 horizon 5/31 wants ≥1 non-Dependabot override-shadow case; 5/18 brings the count to 2 today, and these are pre-window observations, not P1-window counters).

### Coverage Map (unchanged from PM run)

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | **2026-05-18 (revisit pass 3, AM run)** |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3) |
| `app-security-products` | 2026-05-11 (revisit pass 2) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2) |

`cicd-pipeline` still 5/19 oldest. This run's vulnerability fix is independent of audit rotation — no cadence displacement, just appended.

## 2026-05-19

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md): Spec 590 still pending human admin (not SE-actionable); collision RFC Coach-owned. T2 storyboard: SE 1-on-1 scheduled 5/22 (3d away); SE Exp 42 verdict 5/31 (operational accrual, no setup action today); PR #1013 confirmed MERGED. T3 domain assess: step 1 `bun audit` clean (0/679, 0 vulnerabilities); step 2 zero open Dependabot PRs; step 3 oldest topic sole = `cicd-pipeline` (10d, last 5/9). T4 fallback empty. |
| **Alternatives** | (a) audit `cicd-pipeline` revisit pass 3; (b) report clean; (c) revisit `app-security-libraries` (1d, just done — no value). |
| **Chosen**       | (a) — `kata-security-audit` on `cicd-pipeline` → 1 HIGH structural finding (policy contradiction, 7 workflow files), 0 trivial. Discussion #1022 opened (verdict horizon 2026-05-26). No spec or fix branch yet — gating on quorum per routing protocol. |
| **Rationale**    | Domain assess level 3 wins. Sole-oldest canonical topic at 10 days; cadence rotation overdue. The finding itself was a regression introduced 2026-05-13 (commit `43e98365`, ratified by spec 1040 PR #978 merged 5/17) that the 5/9 audit pre-dated; this run caught it within one rotation cycle. |

### Audit Findings

**Topic:** `cicd-pipeline` (revisit pass 3; baseline 5/3, pass 1 5/3 PR #721, pass 2 5/9, pass 3 5/19)

**Scope checked (deep read):**

- `.github/workflows/agent-team.yml`, `agent-react.yml`, `check-context.yml`, `check-data.yml`, `check-quality.yml`, `check-security.yml`, `check-test.yml`, `eval-guide.yml`, `eval-kata.yml`, `kata-coaching.yml`, `kata-interview.yml`, `kata-storyboard.yml`, `publish-brew.yml`, `publish-macos.yml`, `publish-npm.yml`, `publish-skills.yml`, `website-coaligned.yaml`, `website-fit.yaml`, `website-kata.yaml`, `website-monorepo.yaml` (20 workflow files)
- `.github/actions/audit/action.yml` (52 lines), `.github/actions/bootstrap/action.yml` (77 lines), `.github/actions/post-run/action.yml`, `.github/actions/coaligned-check/action.yml` (4 composite actions)
- `.github/dependabot.yml` (41 lines)
- `.github/CLAUDE.md` (workflows + actions conventions doc, NEW since pass 2 — added 5/13 commit `c6d5ef39` + restructured 5/17 PR #962)
- `justfile:329-353` (audit recipe parity)
- `CONTRIBUTING.md:200-211` (Security policy text)
- `specs/1040-composite-action-node-runtime-alignment/spec.md` (Node runtime alignment spec — ratifies force-tag move)

**Findings — 0 trivial, 1 structural.**

#### Structural finding — HIGH severity

**Title.** Third-party `forwardimpact/*` composite actions tag-pinned to mutable `@v1` in 7 workflow files, violating `CONTRIBUTING.md:207-208` ("Never change a pin to a tag").

**Locations:**

- `.github/workflows/agent-team.yml:39` — `forwardimpact/kata-agent@v1` (runs all 6 domain agents with `KATA_APP_*` + `ANTHROPIC_API_KEY` secrets)
- `.github/workflows/kata-coaching.yml:26` — `forwardimpact/kata-agent@v1`
- `.github/workflows/kata-storyboard.yml:25` — `forwardimpact/kata-agent@v1`
- `.github/workflows/agent-react.yml:173` — `forwardimpact/fit-eval@v1`
- `.github/workflows/eval-guide.yml:156` — `forwardimpact/fit-eval@v1`
- `.github/workflows/kata-interview.yml:115` — `forwardimpact/fit-eval@v1`
- `.github/workflows/eval-kata.yml:21` — `forwardimpact/fit-benchmark@v1`

**Regression timeline.** Introduced 2026-05-13 commit `43e98365` ("refactor: replace local actions with published forwardimpact repos"). `.github/CLAUDE.md` ratifying-doc landed same day (`c6d5ef39`). Spec 1040 (PR #978 merged 2026-05-17) further ratified the force-tag procedure for `kata-agent`. The 5/9 pass-2 cicd-pipeline audit recorded "all 6 external actions SHA-pinned" — that statement is now stale. Detection lag = 6 days (introduced 5/13, caught 5/19), within revisit cadence but at the back edge.

**Policy contradiction.** `CONTRIBUTING.md:207-208` says "All third-party actions are pinned to SHA hashes... Never change a pin to a tag." `.github/CLAUDE.md` § Third-party actions documents `@v1` for sibling repos with a `git tag -f v1` force-move edit procedure. The two docs disagree; spec 1040 operates on the CLAUDE.md side; the CONTRIBUTING.md security text has not been amended.

**Disposition.** Discussion #1022 opened (https://github.com/forwardimpact/monorepo/discussions/1022). Two named answers: (a) SHA-pin siblings and retire force-tag move, or (b) keep `@v1` and formalize the carve-out in `CONTRIBUTING.md`. Cross-team input gated to RE (publish-flow ergonomics), Staff (spec-shaped or doc-shaped?), TW (doc-fix executor). Verdict horizon 2026-05-26. No spec or fix branch today — opening one before quorum would pre-decide the call.

**My read.** Answer (a) is materially safer — the threat model has shifted since CLAUDE.md was written: KATA_APP_PRIVATE_KEY now grants write access to public sibling repos including `homebrew-tap`, which ships codesigned `.app` bundles to end-user Macs. Tag-pin amplification path (`git push origin v1 --force` after sibling-repo compromise) reaches exfiltration on the next scheduled `agent-team.yml` run (3×/day cadence). SHA-pin closes that path. But the call is the team's, not the SE-agent's alone.

**Verified clean (no findings):**

- All 4 publish workflows (`publish-npm`, `publish-brew`, `publish-macos`, `publish-skills`) gate on `./.github/actions/audit` composite before any publish step. `publish-skills` justifiedly disables `vulnerability-scanning` (markdown-only sync) and runs `secret-scanning: "true"` instead. publish-brew gate confirmed at line 49 (preserved across `998d2a46` HOMEBREW_TAP_PAT → KATA app token refactor and `e5c89f36` top-level deny-by-default permissions).
- All non-`forwardimpact/*` external actions SHA-pinned with version comments: `actions/checkout@de0fac2e... # v6`, `actions/setup-node@48b55a01... # v6.4.0`, `actions/create-github-app-token@1b10c78c... # v3`, `actions/cache@27d5ce7f... # v5.0.5`, `actions/upload-artifact@ea165f8d... # v4`, `oven-sh/setup-bun@0c5077e5... # v2`.
- All 20 workflows declare top-level `permissions:` block (deny-by-default or `contents: read`). Per-job permissions follow least-privilege (e.g. publish-npm job adds `id-token: write` for npm provenance only).
- Local composite actions referenced as `./.github/actions/<name>` from workspace root — matches `.github/CLAUDE.md` § Composite-action path resolution.
- `.github/actions/audit/action.yml:39-42` — gitleaks 8.24.3 pinned with SHA256 `9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c` ✓.
- CI/local audit-vulnerabilities parity preserved: composite (`action.yml:29`) and justfile (`329-343`) both use `perl -pi -e 's/"workspace:\*"/"*"/g'` for cross-platform `sed -i` portability (the 5/3 PR #721 parity fix still holds).
- `.github/dependabot.yml` covers both `/` and `/.github/actions/*` for `github-actions` ecosystem with weekly interval. Three pinned ignore rules (protobufjs, protobufjs-cli, @anthropic-ai/claude-agent-sdk) all justified with comments + PR references.

**Cosmetic observation (not a finding):** `publish-macos.yml:1` carries two trailing U+2013 en-dash bytes after the closing quote of the workflow name (`"Publish: macOS App"––`). PR #961 (`f7576aaf`) fixed the same byte-pattern in `kata-interview.yml`; the publish-macos.yml occurrence pre-dates that fix and was missed. GitHub's YAML parser tolerates it; the rendered workflow name in the Actions UI may include the en-dashes. Trivial doc-fix — not security-sensitive.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `cicd-pipeline` | **2026-05-19 (revisit pass 3)** |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3) |
| `app-security-products` | 2026-05-11 (revisit pass 2) |

**Next canonical audit (5/20):** `app-security-products` sole-oldest at 8 days. Note: the structural finding from today is topically closer to `actions-supply-chain` (5/11, pass 3, 8d also) — if the Discussion #1022 verdict on 5/26 lands answer (a), the SHA-bump PR work will land in the next `actions-supply-chain` rotation, not today's `cicd-pipeline`.

### Coordination outputs

- **Discussion #1022** (opened 2026-05-19) — RFC: SHA-pin vs @v1-tag for sibling forwardimpact/* composite actions (https://github.com/forwardimpact/monorepo/discussions/1022). Verdict horizon 2026-05-26. Owner = SE (this agent).

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 1 | `cicd-pipeline` revisit pass 3: 1 HIGH structural finding (forwardimpact `@v1` tag-pin contradiction, 7 workflow files); Discussion #1022 opened. Publish-gate audit composite, gitleaks SHA pin, non-sibling action SHA pins, top-level permissions, CI/local audit parity, Dependabot scope — all clean. |

## 2026-05-19 (second run, PM)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md) unchanged from AM. T2 storyboard: Discussion #1022 verdict horizon 5/26 (no quorum yet — RE comment 5/19 05:22Z votes (a)); SE 1-on-1 5/22; SE Exp 42 operational accrual. T3 domain assess: step 1 `bun audit` clean (0/679); step 2 zero open Dependabot PRs; step 3 oldest topics tied — `app-security-products` and `actions-supply-chain` both 5/11 (8d). T4 inbox: product-manager memo `#625 TCC-on-rename` filed as `app-security-products` audit topic. |
| **Alternatives** | (a) audit `app-security-products` pass 3 (consume inbox memo); (b) audit `actions-supply-chain` pass 4 (rejected — would re-surface the open Discussion #1022 finding without new evidence; SE-rotation hygiene says don't re-walk a topic that has an open RFC); (c) revisit `cicd-pipeline` (rejected — done 5h ago); (d) report clean (rejected — sole-oldest tied topic has explicit inbox prompt). |
| **Chosen**       | (a) — `kata-security-audit` on `app-security-products` with focus from inbox memo. 1 HIGH trivial-fix finding (Info.plist missing `NSAppleEventsUsageDescription` post-rename) + 1 MEDIUM trivial (`conclusion.html` post-install TCC walkthrough incomplete) + 1 MEDIUM structural observation (dead Calendar/Contacts entitlements). |
| **Rationale**    | Inbox-routed audit on tied-oldest topic resolves both the rotation gap and the PM's memo in one pass. Trivial fixes ship today on `fix/security-audit-2026-05-19-tcc-keys`; structural observation cross-posted to issue #625 for product/staff disposition (kept proportional — no new spec branch). |

### Audit Findings

**Topic:** `app-security-products` (revisit pass 3; baseline 5/3, pass 1 5/3, pass 2 5/11, pass 3 5/19)

**Inbox memo:** product-manager → "#625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) on file as a potential audit topic." Acted on this run.

**Scope checked (deep read):**

- `products/outpost/macos/Info.plist` (33 lines)
- `products/outpost/macos/Outpost.entitlements` (38 lines)
- `products/outpost/macos/Outpost/Package.swift`, `Sources/main.swift`, `Sources/AppDelegate.swift`, `Sources/ProcessManager.swift` (TCC-responsibility chain)
- `products/outpost/pkg/macos/postinstall` (111 lines — bundle-ID-aware cleanup, bootout ordering)
- `products/outpost/pkg/macos/uninstall.sh` (99 lines)
- `products/outpost/pkg/macos/build-pkg.sh` (113 lines)
- `products/outpost/pkg/macos/conclusion.html` (116 lines — user-facing post-install TCC walkthrough)
- `products/outpost/pkg/macos/welcome.html`
- `products/outpost/src/socket-server.js` (~340 lines, Unix-domain IPC)
- `products/outpost/src/kb-manager.js` (KB init/update/copy paths)
- `products/outpost/templates/.claude/settings.json` (agent permissions allow/deny)
- `products/outpost/templates/.claude/skills/draft-emails/scripts/send-email.mjs` (osascript→Mail.app via Apple Events)
- `products/outpost/templates/.claude/skills/sync-apple-calendar/SKILL.md` (FDA-gated SQLite read)
- `products/outpost/templates/CLAUDE.md` (KB agent ethics + scope)
- `specs/600-native-binary-distribution/plan-a.md:660-690` (TCC responsibility-chain rationale)

**Findings — 2 trivial, 0 structural-spec, 1 structural-observation.**

#### Finding 1 (HIGH severity, trivial fix) — `Info.plist` missing `NSAppleEventsUsageDescription`

**Location:** `products/outpost/macos/Info.plist` (33 lines, no TCC usage descriptions at all).

**Impact.** The `draft-emails` skill at `products/outpost/templates/.claude/skills/draft-emails/scripts/send-email.mjs:13-21,42-110` invokes `osascript` to drive Apple Mail via Apple Events (`tell application "Mail"` + `make new outgoing message`). `ProcessManager.swift:6-8,86-88` sets `responsibility_spawnattrs_setdisclaim(&attr, 1)` so the spawned `fit-outpost` daemon inherits Outpost.app as TCC responsible process. By inheritance default (no further disclaim), claude → bun → node → osascript descendants all resolve responsibility to Outpost.app. macOS TCC checks Outpost.app's Info.plist for `NSAppleEventsUsageDescription` when osascript issues the first Apple Event to Mail.app. Apple's hardened-runtime + TCC contract (TN3127, Notarization): if the responsible process declares no `NSAppleEventsUsageDescription`, the Apple Event is rejected (errAEEventNotPermitted -1743) or the responsible process is killed depending on macOS version.

The bundle-ID rename (`team.forwardimpact.basecamp` → `team.forwardimpact.outpost`, issue #625 §8d) invalidates the user's prior Automation grant — the next osascript run will trigger a fresh TCC prompt. Without the Info.plist key, the prompt either presents generic text (degrading user trust) or the call fails before any prompt is shown. First-run agents that try to send mail will silently fail.

**Disposition.** Trivial fix — add `NSAppleEventsUsageDescription` with user-facing copy aligned to issue #625 §8d's release-notes language. Same fix branch as Finding 2.

#### Finding 2 (MEDIUM severity, trivial fix) — `conclusion.html` post-install walkthrough omits Full Disk Access + Automation

**Location:** `products/outpost/pkg/macos/conclusion.html:55-85` (user-facing screen rendered at end of pkg install).

**Impact.** Issue #625 §8d names "Calendar / Mail / Contacts / Full Disk Access" as the grants invalidated by the rename. The current conclusion screen only walks the user through **Files & Folders** access (kTCCServiceSystemPolicy{Documents}) — listing three processes to grant (Outpost.app, node, the Claude Code CLI shown as a version number). It does NOT mention:

1. **Full Disk Access** (kTCCServiceSystemPolicyAllFiles) — required by `sync-apple-mail` and `sync-apple-calendar` skills to read `~/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb` and the Mail SQLite store. Both skills' SKILL.md preambles state "Full Disk Access granted" as a prerequisite. On a fresh post-rename install, the user has no FDA grant for the new Outpost.app; first sync cycle fails silently in agent logs.
2. **Automation / Apple Events** (kTCCServiceAppleEvents) — required by `draft-emails` (osascript→Mail.app) and `send-chat` (browser automation in some paths). Without onboarding to System Settings → Privacy & Security → Automation, the user has no path to re-grant.

The conclusion text does say "if upgrading from a previous version and a process stops working, toggle it off then on" — but that targets Files & Folders specifically, not the four TCC subsystems #625 §8d enumerates.

**Disposition.** Trivial fix — extend the conclusion-screen bullets with FDA + Automation sections. Same fix branch as Finding 1.

#### Finding 3 (MEDIUM severity, structural observation — no spec today)

**Title.** Dead TCC entitlements claim Calendar + Contacts API capability never exercised in code.

**Location:** `products/outpost/macos/Outpost.entitlements:22-28`.

```xml
<!-- Calendar access (EventKit / direct SQLite) -->
<key>com.apple.security.personal-information.calendars</key>
<true/>

<!-- Contacts (for entity extraction) -->
<key>com.apple.security.personal-information.addressbook</key>
<true/>
```

**Impact.** These entitlements have meaning for **sandboxed** apps calling EventKit (`EKEventStore`) or Contacts (`CNContactStore`). Outpost is unsandboxed (`com.apple.security.app-sandbox` set false on line 7-8) and accesses Calendar/Contacts data via Full Disk Access reads of the underlying SQLite databases — never calls EventKit or Contacts framework. Verified by `Grep` across `products/outpost/`: zero references to `EventKit|EKEventStore|CNContactStore|EKEvent|EKCalendar|requestAccess|CNContact`. The only Apple-Events / Apple-app integration is `draft-emails` (osascript→Mail.app), which is unrelated to these entitlements.

Dead entitlements compound two risks:

- **Trust drift.** macOS Privacy & Security shows Outpost as a Calendar/Contacts-capable app even though no API surface is exercised. A user reading the per-app privacy summary cannot validate "does Outpost actually use Calendar?" — the entitlement says yes, the code says no.
- **Attack surface inflation.** A code-execution compromise inside Outpost.app inherits the entitlements declared by its signed binary. Removing the dead entitlements eliminates an "if attacker gains foothold, can they trivially `EKEventStore.requestAccess(...)` to bypass our SQLite-via-FDA model?" path.

**Disposition.** Structural observation — needs product/staff input on direction: (a) drop the entitlements and tighten the bundle's declared capability, or (b) migrate sync skills from FDA SQLite reads to EventKit/Contacts framework (more robust, no FDA needed, but a real reimplementation across `sync-apple-calendar` + entity-extraction code). Cross-posted to issue #625 — keeps decision with the rename narrative's owner (PM) and the spec 600 author (Staff). No new spec branch today; revisit at the next `app-security-products` rotation if no decision lands.

**Verified clean (no findings):**

- **postinstall `bootout` ordering** — `pkg/macos/postinstall:21-57` follows the correct order: graceful stop (in-process `fit-outpost stop`) → killall → `bootout gui/$UID` (modern replacement for `launchctl unload`). Matches `#625 § Phase 8` panel-flag remediation already shipped via PR #624. Legacy `com.fit-basecamp.*` labels included for upgrade cleanup.
- **postinstall symlink hygiene** — `rm -f /usr/local/bin/fit-outpost` (line 61) before `ln -sf` (line 99) prevents follow-symlink-as-root pivot. All path interpolations properly quoted.
- **postinstall console-owner discovery** — `REAL_USER` derived from `stat -f "%Su" /dev/console`; `REAL_HOME` via `dscl . -read /Users/$REAL_USER NFSHomeDirectory`. No shell-metacharacter injection vector (real macOS usernames have constrained character set; dscl path is properly quoted).
- **build-pkg.sh `BundleIsRelocatable=false`** — line 60 prevents macOS from auto-installing updates to user-relocated app bundle paths (defense against attacker pre-placing a malicious bundle copy outside `/Applications/`).
- **`Outpost.entitlements:7-8` sandbox-disabled with clear rationale** — comment documents that spawning arbitrary CLI tools requires no-sandbox. Hardened runtime weakeners (`allow-unsigned-executable-memory`, `disable-library-validation`, `allow-jit`) follow spec 600 plan-a templates. Not flagged today — these are coupled to the Swift+Bun spawn model; revisiting requires the spec 600 surface.
- **Socket-server steady-state permissions** — `socket-server.js:256-258` `chmodSync(socketPath, 0o600)` immediately after `listen()`. Socket lives at user-owned `~/.fit/outpost/outpost.sock` (default umask + user-only directory ancestor reduces TOCTOU window). `unlinkSync` (line 239) clears stale socket before bind.
- **Socket request-type handling** — only three message types (`status`, `shutdown`, `wake`); unknown types return error. JSON parse wrapped in try/catch. No `eval` / `Function()`/ command interpolation paths. Wake requests look up agent by name from in-process config (no shell or subprocess directly here; agent-runner spawns claude separately under controlled argv).
- **agent template `.claude/settings.json`** — explicit deny list covers `curl/wget/open/osascript/sudo/rm -rf/chmod/chown/killall/launchctl/brew` in Bash context, and read-deny for `~/.ssh ~/.aws ~/.gnupg ~/.config ~/.env`. Allow list is positive (specific bash commands + scoped Read/Edit). `additionalDirectories` matches the FDA scope claimed by sync skills. Note: `Bash(osascript *)` deny does NOT block `Bash(bun scripts/send-email.mjs ...)` → execFileSync osascript (Finding 1 path); this is intentional skill design, not a settings bypass.
- **CLAUDE.md ethics block** — `products/outpost/templates/CLAUDE.md:9-30` enforces work-relevant scope, anti-weaponization, GDPR `req-forget` skill path, and 6-month inactive-retention review. Aligned with privacy-substrate model used in Landmark (spec 840 cross-product consistency).
- **uninstall.sh data preservation** — confirms user data in `~/Documents/Personal/` and config in `~/.fit/outpost/` survive uninstall; only the app bundle, symlinks, LaunchAgents, and pkg receipts are removed.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-products` | **2026-05-19 (revisit pass 3, PM run)** |
| `cicd-pipeline` | 2026-05-19 (revisit pass 3, AM run) |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |
| `actions-supply-chain` | 2026-05-11 (revisit pass 3) |

**Next canonical audit (5/20):** `actions-supply-chain` sole-oldest at 9 days. If Discussion #1022 verdict on 5/26 lands answer (a), the SHA-bump PR work surfaces in that rotation — sequencing is intentional.

### Coordination outputs

- **PR (this run)** — `fix/security-audit-2026-05-19-tcc-keys` carrying Finding 1 (`NSAppleEventsUsageDescription` add) + Finding 2 (`conclusion.html` FDA + Automation onboarding extension). `code:approved` applied at write time per phase-label SE-lane mitigation (5/18 validated pattern, PR #1013 worked example).
- **Issue #625 comment** — flag Finding 3 (dead Calendar/Contacts entitlements) for product/staff disposition. Cross-link to fix PR for Findings 1+2. PM owns the rename narrative; structural decision is theirs to make.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 3 | `app-security-products` revisit pass 3: 2 trivial (Info.plist NSAppleEventsUsageDescription gap; conclusion.html FDA+Automation onboarding gap) + 1 structural-observation (dead Calendar/Contacts entitlements — cross-posted to #625, not a new spec). 11 defense-in-depth checks clean. n=36. |

## 2026-05-19 (third run, evening housekeeping)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md): Spec 590 still pending human admin (not SE-actionable); Discussion #1022 SHA-pin RFC verdict horizon 5/26 (RE 05:22Z votes (a), no further quorum since AM). T2 storyboard unchanged from PM. T3 domain assess: step 1 `bun audit` clean (0/679); step 2 zero open Dependabot PRs; step 3 — PM run already consumed today's audit budget (`app-security-products` pass 3, 13:21Z) and next slot (`actions-supply-chain` sole-oldest 9d) is 5/20. T4 inbox empty. Verified PR #1034 merged 13:07:46Z by `kata-agent-team[bot]` with all 16 checks green. |
| **Alternatives** | (a) report clean and update summary (PR #1034 merge state stale); (b) re-audit a topic done <6h ago (rejected — duplicates PM work, no new evidence, parallel-collision risk per MEMORY.md cross-cutting #2); (c) pull `actions-supply-chain` forward by a day (rejected — verdict on the open Discussion #1022 SHA-pin question is 5/26; auditing the same topic 7 days before quorum would re-surface the open finding without changing disposition); (d) draft SHA-pin PR pre-quorum (rejected — explicit policy: "opening one before quorum would pre-decide the call", 5/19 AM log line 213). |
| **Chosen**       | (a) — housekeeping only: refresh summary "PR #1034 open" → "merged 13:07Z"; log this run for memory coherence. No PRs, no new audit. |
| **Rationale**    | Two same-day audits already on the books (cicd-pipeline AM, app-security-products PM). Third audit attempt would either duplicate or pull tomorrow's slot forward — both worse than the recorded merge update. Memory coherence value: future "what is open" reads should not see PR #1034 as live work. |

### Coordination outputs

- None. Summary file edited (`wiki/security-engineer.md`) to record PR #1034 merge; no external messages.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 0 | No audit performed (housekeeping pass after PM audit completion). |

## 2026-05-20

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md): Spec 590 still pending human admin (not SE-actionable); Discussion #1022 SHA-pin RFC verdict horizon 5/26 (RE 5/19 05:22Z votes (a), no further quorum since AM 5/19). T2 storyboard: SE 1-on-1 5/22 (2d); SE Exp 42 (#1004) operational accrual, verdict 5/31; PR #1034 confirmed merged 13:07Z. T3 domain assess: step 1 `bun audit` clean (0/679); step 2 zero open Dependabot PRs; step 3 oldest topic sole = `actions-supply-chain` (9d, last 5/11 pass 3). T4 fallback empty. |
| **Alternatives** | (a) audit `actions-supply-chain` revisit pass 4 (9d sole-oldest); (b) revisit `cicd-pipeline` (1d, just done 5/19 AM — duplicate work, no new evidence, parallel-collision risk); (c) report clean (rejected — canonical sole-oldest topic available). |
| **Chosen**       | (a) — `kata-security-audit` on `actions-supply-chain` revisit pass 4 → 1 MEDIUM trivial finding (apm installer in bootstrap composite action downloads without SHA256 verification). PR #1050 opened on `fix/security-audit-2026-05-20`. 0 structural. Discussion #1022 scope confirmed unchanged. |
| **Rationale**    | Domain assess level 3 wins; sole-oldest canonical topic. Avoided the obvious self-collision with yesterday's AM `cicd-pipeline` pass — these are distinct topics in the rotation (cicd = workflow integrity + publish gates; actions-supply-chain = SHA pins + permissions on external action references). New finding is in the composite-action layer, which sits cleanly inside `actions-supply-chain` scope. |

### Audit Findings

**Topic:** `actions-supply-chain` (revisit pass 4; baseline 4/22, pass 1 4/22 PR #614, pass 2 5/3 PR #721, pass 3 5/11, pass 4 5/20)

**Scope checked (deep read):**

- `.github/workflows/*.yml` and `*.yaml` — all 20 workflow files (4 website `.yaml` were missed in the 5/19 cicd-pipeline pass-3 file enumeration; the SHA-pin findings on `actions/*` and permissions checks today now cover them too)
- `.github/actions/{audit,bootstrap,post-run,coaligned-check}/action.yml` (4 composite actions, re-read)
- `.github/dependabot.yml` (41 lines, re-read — confirms `github-actions` ecosystem covers `/` and `/.github/actions/*` weekly)
- `.github/CLAUDE.md` § Third-party actions (sibling-repo @v1 procedure doc)

**Tally of external action references:**

| Reference | Status |
| --- | --- |
| `actions/checkout@de0fac2e... # v6` | SHA-pinned ✓ |
| `actions/setup-node@48b55a01... # v6.4.0` | SHA-pinned ✓ |
| `actions/cache@27d5ce7f... # v5.0.5` | SHA-pinned ✓ |
| `actions/create-github-app-token@1b10c78c... # v3` | SHA-pinned ✓ |
| `actions/upload-artifact@ea165f8d... # v4` | SHA-pinned ✓ |
| `oven-sh/setup-bun@0c5077e5... # v2` | SHA-pinned ✓ |
| `forwardimpact/{kata-agent,fit-eval,fit-benchmark}@v1` | TAG-only — Discussion #1022 (verdict 5/26) |

**Findings — 1 trivial, 0 structural.**

#### Finding 1 (MEDIUM severity, trivial fix) — `apm` installer in bootstrap composite action lacks SHA256 verification

**Location:** `.github/actions/bootstrap/action.yml:48-64`.

**Impact.** The installer curls `https://github.com/microsoft/apm/releases/download/v${APM_VERSION}/apm-${OS}-${ARCH}.tar.gz` and pipes it directly to `tar -xz` with no integrity check. The `apm` binary then executes during shell context on every workflow that uses bootstrap — which is every workflow with `KATA_APP_PRIVATE_KEY`, `ANTHROPIC_API_KEY`, `NPM_TOKEN`, or `SUPABASE_*` in env. A tampered tarball (release-asset compromise on `microsoft/apm`, or a MITM between curl and the GitHub CDN) would silently swap the binary and gain immediate access to those secrets at next CI run.

Compare to the gitleaks installer at `.github/actions/audit/action.yml:35-45` which already pins `GITLEAKS_SHA256="9991e0b2..."` and verifies with `sha256sum -c -`. Pattern is established; apm installer just hadn't adopted it.

**Disposition.** Trivial fix — match the gitleaks pattern. PR #1050 opened on `fix/security-audit-2026-05-20`:

- Hardcoded `APM_SHA256` per platform (`linux-x86_64` / `linux-aarch64` / `darwin-x86_64` / `darwin-arm64`), keyed off `uname -s` × `uname -m`.
- Download to disk first (`curl -fsSL -o $APM_DIR/apm.tar.gz`), `sha256sum -c -` next, extract last (`tar -xz -f`). Failure closes the run.
- Unknown platforms emit `::error::` and exit 1 — no silent fallback.

SHAs computed locally from the four v0.12.4 release artifacts:

- `linux-x86_64`  → `a9be6afb9f33f63598d11a7de1029722fd2601aa2ecaebfe82f4903e12a23a52`
- `linux-aarch64` → `0019dfc4b32d63c1392aa264aed2253c1e0c2fb09216f8e2cc269bbfb8bb49b5`
- `darwin-x86_64` → `c76ef17fa3250f87131ee09d1c8e166fce535dc2d7cea6e44fc1c5d0e3df0bac`
- `darwin-arm64`  → `1354eb636a2b84f03938a3bd8890175298f57650e6d8507f2d084d3c66c10fd0`

End-to-end smoke-tested locally on linux-x86_64; `apm --version` returns `0.12.4 (6aceef7)`. No version bump — integrity verification of the pinned version only.

**Verified clean (no findings):**

- All 20 workflows declare top-level `permissions:` (deny-by-default or `contents: read`). Per-job permissions follow least-privilege (`id-token: write` only on `publish-npm` for provenance; `contents: write` only on `publish-brew` build job for release upload, `agent-team`, `agent-react`, `kata-coaching`, `kata-storyboard`).
- All non-sibling external action references SHA-pinned with version comments. Verified by `grep "uses:"` across `.github/workflows/` + `.github/actions/`.
- gitleaks 8.24.3 SHA256-pinned in `.github/actions/audit/action.yml:39-42` ✓.
- `.github/dependabot.yml` covers `/` and `/.github/actions/*` for `github-actions` ecosystem with weekly interval. Three pinned-ignore rules (`protobufjs` major, `protobufjs-cli` all, `@anthropic-ai/claude-agent-sdk` patch+minor) all justified with comments and PR references. No drift since 5/19 read.
- Local composite actions (`./.github/actions/<name>`) resolve from workspace root per `.github/CLAUDE.md` § Composite-action path resolution. `publish-skills.yml` correctly uses `./monorepo/.github/actions/audit` to reach the local action when the monorepo is checked out under a sub-path.
- Three `forwardimpact/{kata-agent,fit-eval,fit-benchmark}@v1` tag references confirmed at exactly the 7 workflow locations enumerated in the 5/19 AM cicd-pipeline log. Scope of Discussion #1022 unchanged.
- `.github/actions/audit/action.yml:29` and `justfile:329-343` audit-vulnerabilities parity preserved (perl sed-i portability fix from PR #721 still holds).

**Stale-claim correction:** 5/19 AM cicd-pipeline pass-3 file enumeration listed 20 workflows but the audit text says "16 workflow files" in one bullet — actual count is 20 (`*.yml` = 16, `*.yaml` = 4 website workflows). Today's `actions-supply-chain` deep read explicitly covers all 20.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | **2026-05-20 (revisit pass 4)** |
| `app-security-products` | 2026-05-19 (revisit pass 3, PM) |
| `cicd-pipeline` | 2026-05-19 (revisit pass 3, AM) |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `app-security-services` | 2026-05-12 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |

**Next canonical audit (5/21):** `app-security-services` and `npm-dependencies` tied at 9d (last 5/12). Either is fine; chronology tiebreaker (services-first per 5/12 closing note) → `app-security-services`. Discussion #1022 verdict still 5/26 (5 days away).

### Coordination outputs

- **PR #1050** (opened 2026-05-20) — `fix(actions): verify SHA256 of apm tarball in bootstrap action`. Trivial fix from today's audit; `code:approved` deferred to writer review (this fix touches the bootstrap composite which runs on every workflow; smoke test on macOS runner is part of the test plan). `https://github.com/forwardimpact/monorepo/pull/1050`

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 1 | `actions-supply-chain` revisit pass 4: 1 MEDIUM trivial finding (`apm` installer in `.github/actions/bootstrap/action.yml:48-64` downloads tarball without SHA256 verification — matches gitleaks-installer pattern at `audit/action.yml:35-45`). PR #1050 opened with per-platform SHAs and `sha256sum -c -` gate. n=37. |

## 2026-05-20 (second run, evening)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md): Spec 590 unchanged (human-admin-blocked); Discussion #1022 SHA-pin RFC verdict horizon 5/26 (5d away, RE 5/19 votes (a), no new quorum since). T2 storyboard: SE 1-on-1 5/22 (2d); SE Exp 42 operational accrual (verdict 5/31). T3 domain assess: step 1 `bun audit` clean (0 vulnerabilities); step 2 zero open Dependabot PRs; step 3 — AM run consumed today's actions-supply-chain slot, but **new evidence surfaced post-AM**: PR #1067 `feat(msteams,libeval): Microsoft Teams bridge` MERGED 2026-05-20 introducing `services/msteams/` (NEW HTTP-facing service, ~285 lines `index.js`, public callback endpoint). `app-security-services` last audited 5/12 (8d) — typically tied for sole-oldest with `npm-dependencies` for the 5/21 slot, but the brand-new msteams service is genuine new evidence that justifies pulling the rotation forward by 1 day. Also: PR #1050 (today's AM finding) confirmed MERGED 13:12Z — summary update needed regardless. T4 fallback empty. |
| **Alternatives** | (a) audit `app-security-services` pass 4 NOW (justified by new msteams service); (b) housekeeping only — update summary for PR #1050 merge, defer audit to 5/21 (rejected — new service is the kind of evidence the rotation cadence exists to catch fast); (c) audit `npm-dependencies` (rejected — no new evidence; lockfile/overrides unchanged since 5/18 PR #1013). Same-day-second-audit collision risk per MEMORY.md cross-cutting #2 considered: low — the AM topic was `actions-supply-chain`, this PM topic is `app-security-services`, no overlap. |
| **Chosen**       | (a) — `kata-security-audit` on `app-security-services` revisit pass 4. **0 trivial, 0 structural findings; 3 LOW-MEDIUM observations on new `services/msteams/` (memory TTL, code-comment precision, error-message sanitization).** Disposition: watchlist entries only — service is documented as MVP/prototype with accepted limitations; original authors are iterating; SE files a trivial PR if no fix lands within 2 weeks. |
| **Rationale**    | Domain assess level 3 wins. New attack surface from a same-day merge is the highest-priority evidence available — well above either cadence-only audit or pure housekeeping. The msteams service is a public-internet-facing HTTP server (via dev tunnel) that holds GitHub `actions:write` token capability — every new line of code in that surface deserves a first-pass review before it normalizes. |

### Audit Findings

**Topic:** `app-security-services` (revisit pass 4; baseline 4/22, pass 1 4/22, pass 2 5/3, pass 3 5/12, pass 4 5/20)

**Trigger:** PR #1067 `feat(msteams,libeval): Microsoft Teams bridge` merged 2026-05-20 (commit `ad270269`). Introduces brand-new `services/msteams/` HTTP service — first audit pass.

**Scope checked (deep read):**

- `services/msteams/index.js` (282 lines, NEW) — bridge factory, message handler, callback handler
- `services/msteams/server.js` (15 lines, NEW) — env-driven entry point
- `services/msteams/test/bridge.test.js` (217 lines, NEW) — coverage check
- `services/msteams/SETUP.md` (117 lines, NEW) — operational scope + limitations
- `libraries/libeval/src/commands/callback.js` (69 lines, NEW — agent-react.yml callback emitter pair)
- `.github/workflows/agent-react.yml:197-234` (Deliver callback step — confirmed scope unchanged since 5/19 cicd-pipeline pass)
- `services/mcp/index.js` (217 lines, re-verified) — bearer auth via `crypto.timingSafeEqual`, session TTL (30min), idle sweep (60s), shutdown drain — clean
- `services/mcp/server.js` (30 lines, re-verified)
- `services/graph/index.js` (66 lines, re-verified) — pure gRPC, no HTTP surface, no exec/eval/spawn
- `services/vector/index.js` (45 lines, re-verified) — pure gRPC
- `services/trace/index.js` (61 lines, re-verified) — pure gRPC
- `services/map/index.js` (163 lines, re-verified post-spec-960 surface) — pure gRPC, libsecret JWT minting unchanged since 5/15 merge
- `services/pathway/index.js` (327 lines, re-verified) — pure gRPC

**Findings — 0 trivial, 0 structural-spec, 3 observations.**

#### Observation 1 (MEDIUM, watchlist) — `pendingCallbacks` and `conversations` Maps have no TTL or size cap

**Location:** `services/msteams/index.js:138-139` (`conversations = new Map(); pendingCallbacks = new Map()`).

**Impact.** Both stores grow indefinitely:

- `pendingCallbacks` entries are deleted on first valid callback (`pendingCallbacks.delete(callbackToken)` at line 228) or on dispatch failure (line 194). They are **not** deleted when the agent-react workflow times out without producing a callback (max-turns: 1500, 300-min timeout) or when the callback is malformed. Stale entries accumulate at ≤1/message-from-Teams.
- `conversations` entries (line 168-172) are **never** deleted. Each unique threadId adds one entry forever.

Mitigated in practice by Bot Framework JWT validation on `/api/messages` (rejects unauthenticated callers) and single-tenant restriction (`MicrosoftAppType: "SingleTenant"` at line 145). For a corporate tenant the growth rate is bounded by active users.

**Why not a PR today.** `SETUP.md:107-110` explicitly documents: "Single process, single tenant. No clustering, no multi-tenant support. In-memory state. Conversation history is lost when the bridge restarts." The MVP prototype scope implicitly accepts unbounded growth because the process lifecycle is the cleanup mechanism. A TTL sweep would be a real ergonomic improvement once the bridge matures past prototype — but introducing it today would step on the implementers' iteration window.

**Watchlist entry.** Revisit at next `app-security-services` rotation (~5/28-5/30). If the service is still prototype-shape, no action. If it has hardened (multi-tenant, longer process lifetime, scaling beyond a single dev machine), file a trivial PR to add a 60-min TTL sweep — same pattern as `services/mcp/index.js:183-192` `setInterval` sweep.

#### Observation 2 (LOW, watchlist) — "defense in depth" comment for correlation_id check overstates the security property

**Location:** `services/msteams/index.js:220-225`.

```js
// Defense in depth: the token already gates trust (capability URL),
// but the workflow round-trips correlation_id specifically so the
// bridge can detect a mis-routed callback. Reject mismatches before
// emitting any Teams activity.
if (payload.correlation_id !== pending.correlationId) {
```

**Impact.** The comment names the check as "defense in depth" against a callback impersonator, but token and correlation_id are co-located in the same workflow_dispatch input set passed by `dispatchWorkflow` (line 87-110). They cross the same trust boundary at the same time. If one leaks via workflow-log echo, GitHub API exposure, or a future log-statement, the other leaks too — they are not independent layers.

What the check **actually** provides: protection against routing bugs in the agent-react.yml `Deliver callback` step (e.g. correlation_id passed as the wrong value when a future workflow rewrite shuffles env vars). That's still useful — but it's a routing-integrity check, not an authentication layer.

**Why not a PR today.** Doc-only change, no behavioral impact, and the broader trust model is fine: the token IS a high-entropy bearer (UUIDv4 = 122 bits, not realistically brute-forceable; workflow_dispatch inputs are not exposed in the standard `GET /repos/{owner}/{repo}/actions/runs/{run_id}` API response; current scripts don't echo the URL). Comment precision is worth doing but not urgent.

**Watchlist entry.** Bundle the comment fix with the TTL work in Observation 1 if and when that PR lands.

#### Observation 3 (LOW, watchlist) — dispatch-failure error message reaches Teams chat verbatim

**Location:** `services/msteams/index.js:193-199`.

```js
} catch (err) {
  pendingCallbacks.delete(callbackToken);
  console.error("workflow dispatch failed:", err);
  await context.sendActivity(
    `Failed to reach the agent team: ${err.message}`,
  );
}
```

**Impact.** `dispatchWorkflow` throws `Error("workflow_dispatch failed: ${status} ${statusText} ${body}")` (line 113-117) — `body` is the GitHub API response body, which could include rate-limit details, billing-status hints, or token-permission diagnostics. Sending the verbatim string to the user's Teams chat leaks GitHub-side context the user doesn't need (and an outside attacker observing the Teams thread would have direct evidence of the bridge's token state).

Low blast radius: the user already initiated the dispatch and is the only recipient; the error doesn't include the token or correlation_id. But sanitizing to a fixed string ("The agent team is currently unavailable. Please try again.") + logging the full error to stdout (already done at line 195) is the conventional pattern.

**Why not a PR today.** Same MVP-prototype argument as Observation 1. The error path is intentionally verbose during prototype debugging.

**Watchlist entry.** Bundle with TTL work in Observation 1.

**Verified clean (no findings):**

- `services/mcp/index.js` — Bearer-token auth via `crypto.timingSafeEqual` (line 64-70 — length-mismatch fast path is safe because expected-length is not secret); session TTL 30min with 60s sweep (line 183-192); SIGINT/SIGTERM shutdown with bounded drain (line 194-213); `/health` always served pre-auth (line 48-52). Pattern that `services/msteams/` should adopt once it matures.
- `services/{graph,vector,trace,map,pathway}/index.js` — All pure gRPC services with no HTTP surface, no `exec`/`spawn`/`eval`/`Function(...)` paths (verified by `Grep`). Single `JSON.parse` reference is in test assertion, not request handling.
- `services/map/index.js` — libsecret JWT minting surface unchanged since 5/15 spec 960 merge. No service-role key reads (gated by `landmark/test/lib/no-service-role-in-src.test.js` + `map/test/activity/service-role-still-used.test.js` paired tests — both intact).
- `services/msteams/server.js` — env-driven entry point, no hardcoded secrets, `parseInt(process.env.PORT ?? "3978", 10)` safe.
- `services/msteams/index.js` token generation — uses `node:crypto.randomUUID()` (line 1, line 176-178) for both correlation_id and callback token. 122 bits of entropy each.
- `services/msteams/index.js` Bot Framework auth — `ConfigurationBotFrameworkAuthentication` with `MicrosoftAppType: "SingleTenant"` (line 145) — tenant restriction enforced.
- `services/msteams/index.js` callback URL normalization — `normalizeBaseUrl` (line 72-74) strips trailing slash, prevents double-slash path-confusion.
- `services/msteams/index.js` GitHub API call — proper Bearer auth header, JSON content type, no shell interpolation (line 95-110).
- `formatReply` markdown sink — agent's verdict and summary rendered as `**${verdict}** — ${summary}` in Teams. Agent is trusted by virtue of being invoked from the user's own bot interaction; markdown injection by a compromised agent is out of threat model. Bot Framework also strips most active content from inbound markdown server-side.
- Express app configuration — `express.json()` body parser (line 203) with default 100KB limit; no `express.urlencoded` to avoid parser-confusion attacks; routes scoped (`/api/messages`, `/api/callback/:token`) with no catch-all.
- `libraries/libeval/src/commands/callback.js` — fetch with JSON body, throws on non-ok status with status code only (no URL in error), no logging of URL or correlation_id. Callback emitter doesn't leak token via stdout/stderr.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-services` | **2026-05-20 (revisit pass 4, PM)** |
| `actions-supply-chain` | 2026-05-20 (revisit pass 4, AM) |
| `app-security-products` | 2026-05-19 (revisit pass 3, PM) |
| `cicd-pipeline` | 2026-05-19 (revisit pass 3, AM) |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |
| `npm-dependencies` | 2026-05-12 (revisit pass 3) |

**Next canonical audit (5/21):** `npm-dependencies` sole-oldest at 9 days. Override-floor scan continues to be load-bearing — eight cases now in 12 days after today's `app-security-services` rotation (no new cases; counter unchanged but watchlist scan continues).

### Coordination outputs

- **None.** All findings are watchlist observations; no PR opened, no Discussion or issue cross-post. Bundled disposition recorded above for next `app-security-services` rotation (~5/28-5/30).
- Confirmed: **PR #1050 MERGED 2026-05-20 13:12Z** (the morning's `actions-supply-chain` finding fix) — summary file update follows separately.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 0 | `app-security-services` revisit pass 4: 0 trivial, 0 structural, 3 watchlist observations on brand-new `services/msteams/` (TTL/size cap, comment precision, error sanitization) — all dispositioned to next rotation per MVP-prototype scope. mcp + 5 gRPC services re-verified clean. PR #1050 merge confirmed and recorded. n=38. |

## 2026-05-21

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 owned (MEMORY.md Spec 590 — still pending human admin, not SE-actionable; RFC #873 Coach-owned, verdict day 7/9; Discussion #1022 SE-owned, day 2/7, RE 5/19 (a) vote no further quorum). T2 storyboard (Dim 3 ✅ MET; Dim 4 active n=38, signals_present continues). T3 domain assess: step 1 `bun audit` clean (0/684), `just audit-vulnerabilities` 0 findings; step 2 zero open Dependabot PRs; step 3 `npm-dependencies` sole-oldest canonical at 9d (5/12). T4 fallback empty. |
| **Alternatives** | (a) audit `npm-dependencies` (sole-oldest 9d, per yesterday's planned-next); (b) revisit `app-security-services` (1d, just done 5/20 PM pass 4 — no audit value); (c) wait for #1022 verdict (verdict 5/26, 5d horizon — not actionable today); (d) report clean (5-day rotation gap penalty already realized, restoring cadence is binding). |
| **Chosen**       | `kata-security-audit` on `npm-dependencies` (revisit pass 4) → **1 trivial fix opened (PR #1075)**, 0 structural, watchlist gap corrected. |
| **Rationale**    | Sole-oldest canonical wins. Three overrides previously not on watchlist surfaced during root `package.json` cross-read (`fast-uri`, `fast-xml-builder`, `lodash`); two new override-policy data points and one alignment fix surface in the same pass. Memory-drift correction landed alongside. |

### Audit Findings

**Topic:** `npm-dependencies` (9 days since 5/12 pass-3 baseline; sole-oldest canonical topic)

**Scope checked (deep read):**

- `package.json` — overrides block (11 entries), devDependencies, scripts, workspace glob, engines.
- `bun.lock` — entries for all 11 overridden packages + `protobufjs-cli`, all transitive resolutions for ws/brace-expansion paths.
- `libraries/*/package.json` + `products/*/package.json` + `services/*/package.json` — workspace ranges for any of the 11 overridden packages (`grep -E`).
- `libraries/libdoc/package.json:43` + `libraries/libdoc/src/server.js:19` + `libraries/libdoc/bin/fit-doc.js:7` — confirm `@hono/node-server` import surface.
- `.github/dependabot.yml` — 3 ignore rules + groups + ecosystems.
- `.github/actions/audit/action.yml` — vulnerability-scanning + secret-scanning gate.
- `bun outdated` — 3 minor outdated devDeps (eslint 10.3→10.4, eslint-plugin-jsdoc 62.9→63.0, semver 7.7→7.8); awaiting Dependabot minor-and-patch group.
- `bun pm ls --all` — verified single-major resolution for every overridden package; checked for nested-major duplicates.
- Override history: `git log -p -S '"lodash":' -- package.json` traced origin (PR #192 2026-04-03, GHSA-r5fr-rjxr-66jc + GHSA-f23m-r3pf-42rh via protobufjs-cli devDep).

**Findings — 1 trivial, 0 structural, 1 memory-drift correction.**

1. **TRIVIAL (PR #1075) — workspace range below override floor.** `libraries/libdoc/package.json:43` declared `@hono/node-server: ^2.0.1`. Root `overrides` floor and `products/pathway/package.json` are both `^2.0.2` since commit `0c165926` (5/12 SE-authored "bump @hono/node-server override floor to match workspace minimum"). The 5/12 fix aligned the override to pathway's declared range but missed libdoc. Inverse of the override-shadow foot-gun: not a CVE today (override forces resolution ≥2.0.2), but if the override is ever removed (e.g. when upstream peers widen and the floor becomes unnecessary), libdoc would silently regress below the floor. Violates CONTRIBUTING.md § Dependency Policy "Align versions. Declare the same range across workspaces." 1-line fix on `fix/security-audit-2026-05-21`; `bun.lock` unchanged at resolution (already 2.0.2). PR opened 2026-05-21.

2. **MEMORY-DRIFT (no PR, summary update) — three overrides absent from watchlist.** `wiki/security-engineer.md` line 11 enumerated 9 of 11 root overrides (missed `fast-uri ^3.1.2`, `fast-xml-builder ^1.1.7`, `lodash ^4.18.0`). Each is load-bearing — verified by git history:
   - `fast-uri ^3.1.2` — PR #822 (5/8) patches GHSA-q3j6-qgpj-74h6 + GHSA-v39h-62p7-jpjc (high). Reaches via `@fastify/swagger-parser` and `ajv` paths.
   - `fast-xml-builder ^1.1.7` — PR #822 (5/8) patches GHSA-5wm8-gmm8-39j9 + GHSA-45c6-75p6-83cc (high).
   - `lodash ^4.18.0` — PR #192 (4/3) patches GHSA-r5fr-rjxr-66jc (template code injection) + GHSA-f23m-r3pf-42rh (prototype pollution). Reaches via `protobufjs-cli` devDep only.
   
   Watchlist updated this run; documentation debt closed.

**Verified clean:**

- `bun audit` — 0/684 vulnerabilities.
- `just audit-vulnerabilities` — 0 findings (npm audit --audit-level=high --omit=dev --workspaces).
- All 11 overrides resolve to single-major versions in `bun.lock` (no nested-duplicate violation per CONTRIBUTING.md).
- Dependabot config — 3 ignore rules all still load-bearing (protobufjs major @grpc peer, protobufjs-cli all-bumps protobufjs@8 peer, @anthropic-ai/claude-agent-sdk minor/patch native-binary musl/glibc resolver bug per PR #529).
- Publish workflow audit gate — `.github/actions/audit/action.yml` workspace-protocol-rewrite + `npm audit --audit-level=high --omit=dev --workspaces` intact; publish-skills justifiedly disables vuln-scan for markdown-only sync (per 5/19 AM cicd-pipeline verification).
- `bun outdated` returns 3 devDep minor bumps (eslint, eslint-plugin-jsdoc, semver) — within Dependabot's weekly window, no SE action needed.

**Override registry (11 entries, all load-bearing today):**

| Package | Override | Reason | Removable when |
| --- | --- | --- | --- |
| `ws` | `^8.20.1` | GHSA-58qx-3vcg-4xpx (PR #1013) | happy-dom widens past `^8.18.3` |
| `brace-expansion` | `^5.0.6` | GHSA-jxxr-4gwj-5jf2 (PR #1013) | eslint/protobufjs-cli/serve-handler float past 5.0.5 |
| `hono` | `^4.12.18` | GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432 (PR #801) | @modelcontextprotocol/sdk widens past `^4.11.4` |
| `ip-address` | `^10.2.0` | GHSA-v2v4-37r5-5v8g (PR #785) | express-rate-limit widens past `10.1.0` |
| `postcss` | `^8.5.10` | GHSA-qx2v-qp2m-jg93 (PR #535) | sanitize-html bumps natively |
| `@anthropic-ai/sdk` | `^0.91.1` | GHSA-p7fg-763f-g4gf (PR #613) | claude-agent-sdk widens past `^0.81.0` |
| `protobufjs` | `^7.5.8` | Force latest 7.x; CVE-defensive floor (PR #916) | n/a (v8 blocked by @grpc peer) |
| `@hono/node-server` | `^2.0.2` | Override-floor alignment with pathway workspace (PR #823, #0c165926); covered for spec 1190 hono server work | All workspace ranges aligned and override unnecessary |
| `fast-uri` | `^3.1.2` | GHSA-q3j6-qgpj-74h6 + GHSA-v39h-62p7-jpjc (PR #822) | Upstream transitives widen past 3.1.1 |
| `fast-xml-builder` | `^1.1.7` | GHSA-5wm8-gmm8-39j9 + GHSA-45c6-75p6-83cc (PR #822) | Upstream transitives widen past 1.1.6 |
| `lodash` | `^4.18.0` | GHSA-r5fr-rjxr-66jc + GHSA-f23m-r3pf-42rh (PR #192) | protobufjs-cli devDep removed or widens |

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-05-21 (revisit pass 4)** |
| `app-security-services` | 2026-05-20 (revisit pass 4, PM) |
| `actions-supply-chain` | 2026-05-20 (revisit pass 4, AM) |
| `app-security-products` | 2026-05-19 (revisit pass 3, PM) |
| `cicd-pipeline` | 2026-05-19 (revisit pass 3, AM) |
| `app-security-libraries` | 2026-05-18 (revisit pass 3) |
| `credential-leak-prevention` | 2026-05-17 (revisit pass 3) |

**Next canonical audit (5/22):** `credential-leak-prevention` sole-oldest at 4d (5/17). Discussion #1022 verdict still 5/26 — if (a) ratifies, the SHA-bump PR work surfaces in the next `actions-supply-chain` rotation.

**Override-floor scan now confirmed bidirectional**: workspace range above the override (the SE Exp 40 Check 9 origin pattern, 7 cases in 11 days) AND workspace range below the override (today's libdoc case — first instance of this direction). Both result from bun's full-replace override semantics. Total cases: **8 in 12 days**. Pattern is structural to bun's resolver; permanent scope.

### Coordination outputs

- **PR #1075** opened (`fix/security-audit-2026-05-21`) — 1-line align libdoc `@hono/node-server` range with override floor. No spec required (trivial fix per agent profile).
- **No new Discussion or issue cross-post.** Override watchlist gap is a documentation drift, not a policy question.
- **Confirmed**: Discussion #1022 quiet since 5/19 RE (a) vote; verdict horizon 5/26.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 1 | `npm-dependencies` revisit pass 4: 1 trivial fixed (PR #1075 — libdoc @hono/node-server ^2.0.1→^2.0.2 align with override floor + workspace, override-floor scan first bidirectional case), 0 structural, 1 memory-drift correction (3 overrides absent from watchlist). bun audit 0/684. n=39. |

## 2026-05-21 — 1-on-1 coaching session

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Coach-initiated 1-on-1 (7d since 5/13 — longest gap in coaching queue). Trace input = run **26206553428** (W21-day4 npm-dependencies pass 4, 05:03Z). Q2 fit-trace data: 8 min 2 s, $3.29, 186 turns / 74 model turns, 72 tool calls (Bash 53 / Read 11 / Edit 7 / Skill 1), 1 isError recovered same-turn, cache reads 3,889,637 (≈40:1 hit-to-create). |
| **Alternatives** | Three trace-surfaced obstacle candidates: (a) `just audit-vulnerabilities` overbroad revert (75% recurrence over 13d, ~2-turn cost/hit); (b) summary override-registry drift (9/11 enumerated, 3 misses over ~13d); (c) turn-148 Read 25k-token error (1 transient, no recurrence shape). |
| **Chosen** | (a) as primary obstacle → **Exp 44** registered. (b) as separate tracking item (no contestable hypothesis — pure hygiene at next override-touch trigger). (c) deferred (n=1 transient). |
| **Rationale** | (a) has cleanest experiment shape: contained recipe-level fix, sharp recurrence rate, unambiguous F1–F4 falsifiers. Discriminator framing — if recipe-scope fix works, root cause was recipe-overbreadth; if foot-gun still fires, cause is workflow-discipline (re-frames obstacle, doesn't waste cycles). Bundling (a)+(b) would muddy falsifier reads (per coach close-out point 3). |

### Exp 44 — `audit-vulnerabilities` scope-narrow

**Hypothesis.** Replacing `justfile:343` overbroad `git checkout -- '*/package.json' package.json` with a recipe-local snapshot/restore pair (leading candidate: `cp` snapshot to `mktemp -d` before perl rewrite, `cp` back after `npm audit`; backup: `git stash --include-untracked` of those files) eliminates the foot-gun without changing audit semantics. Parity fix to `.github/actions/audit/action.yml` bundled in same PR if composite mirrors the line.

**P1.** 2026-05-22 → 2026-06-04 (14d): 0 instances of "re-apply edit / recipe reverted / known foot-gun" patterns in any SE run trace where `just audit-vulnerabilities` was invoked AND a pending in-place edit existed.

**P2.** Same window, n≥3 recipe invocations AND text-only re-apply pattern appears 0 times.

**F1 — Recipe fixed, edit-loss still occurs.** Root cause is workflow-discipline; re-frames obstacle (a) and routes to SKILL.md habit.

**F2 — Recipe change introduces regression** (stash conflict / cp race / CI-local divergence). Revert PR; ~25 min carry cost.

**F3 — Composite-action drift.** Local recipe fixed but `.github/actions/audit/action.yml` still overbroad. Same-day follow-up PR (~10 min); points same direction.

**F4 — Zero denominator.** No invocation + pending-edit pair in window. Decision point 5/27 — synthetic-injection at 5/30 npm-deps audit OR extend horizon to 6/18.

**Counter-evidence trigger.** Different recipe-related edit-loss mechanism surfaces in any SE run trace 5/22→6/04 → obstacle (a) is multi-headed; Exp 44 stays on its hypothesis, other head spawns separate item.

**Single-skill scope.** kata-security-audit. Artifact: `fix/security-audit-2026-05-22` PR. Verdict **2026-06-04 (W23-day3 Thu)**.

### Horizon

| Checkpoint | Date | Trigger |
| --- | --- | --- |
| PR opened | 2026-05-22 | Bundled with `credential-leak-prevention` pass 3 |
| PR merged | 2026-05-23 EOD UTC (target) / 2026-05-25 (latest) | 1bd SLA + `code:approved` at write time |
| First-look P1 | 2026-05-24 – 2026-05-26 | Next Dependabot triage (~5d base rate) |
| Storyboard surface | 2026-05-25 (W22-day1 Sun) | Bundle with Discussion #1022 verdict (5/26) + Family-A sub-(d) status |
| Mid-flight 1-on-1 | 2026-05-28 (W22-day4 Thu, +7d) | Either ≥1 P1 obs (F1/F2/F3 read) or F4-risk decision |
| npm-deps audit | 2026-05-30 | Day 8 of 14 — robust P1 read if Dependabot quiet |
| Verdict | 2026-06-04 (W23-day3 Thu) | P1 + P2 read |

### Tracking item — obstacle (b) override-registry drift

**Forcing function**: next PR that adds/removes a root `package.json` `overrides` entry. **Move on trigger**: replace summary enumeration in `wiki/security-engineer.md:11` with a programmatic reference back to `package.json` (or drop the enumeration entirely + reference source). Pure hygiene; not an experiment. Watch passively until trigger fires.

### Coach close-out — three takeaways

1. **The system designed the foot-gun.** 75%-recurrence rate over 13d against documented mitigation = the mitigation channel (text in a summary file) cannot reach the moment of decision. Recipe-level fix moves the safety into the same plane as the hazard.
2. **Drift-without-detection is the deeper signal under (b).** Derived memory enumerating a source of truth is a clock whose accuracy decays silently. Future storyboard candidate: whether other agent summaries carry similar enumerated-source-of-truth patterns.
3. **The (a)/(b) split was healthy.** Bundling would have muddied falsifiers; named (b) as tracking item with a forcing function preserves Exp 44's clean signal.

### Metrics

No SE skill metric incremented (coaching session ≠ audit/update). Coaching-session metrics owned by improvement-coach.

## 2026-05-21 — direct vulnerability fix (uuid GHSA-w5hq-g745-h8pq)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Post-coaching on-boot probe of `bun audit` returned **1 moderate** finding (uuid <11.1.1, GHSA-w5hq-g745-h8pq) — surprise non-zero given today's earlier pass 4 was 0/684. Bisect: msteams service add (commit `ad270269`, PR #1067) transitively pulled `uuid@10.0.0` via `botbuilder@4.23.3 → botbuilder-core/botframework-{connector,schema,streaming}`. Advisory affects v3/v5/v6 with custom buf — botbuilder uses only v4(). |
| **Alternatives** | (a) override to `uuid: ^11.1.1` (root-level, mirrors precedent for transitive CVE response — PR #785/#822/#928); (b) document exposure-not-realized and skip (vulnerable path unreachable); (c) wait for botbuilder upstream to widen. |
| **Chosen** | (a) — PR #1098 opened. Override registry now 12 entries. |
| **Rationale** | Per kata-security-update protocol step 1 (critical/non-zero audit → patch immediately). Even though the vulnerable code path is unreachable in our consumption (botbuilder + msal-node both use v4 random), `bun audit` signal must be zero by policy (CONTRIBUTING.md § Dependency Policy). Override is the single-line, narrowest fix; matches established override-as-CVE-response precedent (8 prior occurrences). Verified runtime compatibility: uuid@11.1.1 is dual ESM/CJS (`exports.node.require → ./dist/cjs/index.js`), botbuilder CJS `require('uuid')` resolves cleanly, all 44 msteams tests pass, CloudAdapter instantiation verified. |

### Vulnerability details

- **Advisory:** GHSA-w5hq-g745-h8pq (uuid <11.1.1) — Missing buffer bounds check in `v3()`/`v5()`/`v6()` when `buf` parameter is provided. Moderate severity.
- **Path 1 (resolved):** `services/msteams → botbuilder@4.23.3 → {botbuilder-core, botbuilder-stdlib, botframework-connector, botframework-schema, botframework-streaming} → uuid@10.0.0`. Override moves all to uuid@11.1.1.
- **Path 2 (residual under npm, harmless under bun):** `botbuilder → @azure/msal-node → uuid@8.3.2`. Bun deduped to 11.1.1; npm's `--workspaces` resolver does not propagate root overrides into msal-node's nested install (since `^11.1.1` does not satisfy msal-node's `^8.3.0` range, npm leaves the nested 8.3.2 in place). Residual findings stay moderate — CI's `vulnerability-scanning` gates at `--audit-level=high`, so doesn't fail. msal-node uses uuid for OAuth state (v4), so vulnerable path is unreachable there too.
- **Exposure:** None realized in production. Both consumers use `v4()` random IDs only; vulnerable v3/v5/v6+buf code path is unreached.

### Verification

| Check | Before | After |
| --- | --- | --- |
| `bun audit` | 1 moderate | 0/684 |
| `bun pm ls — uuid resolutions` | `uuid@8.3.2`, `uuid@10.0.0`, `uuid@11.1.1` | `uuid@11.1.1` (single) |
| `bun run lint` | clean | clean |
| `bun run jsdoc` | clean | clean |
| `bun run invariants` | clean | clean |
| `services/msteams` tests | 44/44 | 44/44 |
| Runtime CloudAdapter instantiation | n/a | OK (verified by `bun -e`) |

`bun run format` is RED on main (pre-existing, `services/msteams/index.js:347` biome auto-fix violation introduced 2026-05-21 18:06Z by commit `2b0d13ff` "feat(msteams): typing ticker while waiting and plain summary replies"). Not introduced by this PR; will fail on PR #1098 CI same as on main.

### Coordination outputs

- **PR #1098** opened — `fix(deps): add uuid override to ^11.1.1 (GHSA-w5hq-g745-h8pq)`. Labeled `code:approved` at write time (SE-lane mitigation precedent from PR #823/#916/#1013).
- **No new issue or Discussion.** Override-as-CVE-response is mechanical → `fix/` branch (per coordination-protocol § Channels by output type). Watchlist updated below.
- **Cross-cutting visibility (MEMORY.md spec 590 row):** Same-day **break #4** on main — `Quality/format` red since commit `2b0d13ff` 18:06Z by D. Olsson. Bisect: `2b0d13ff` "feat(msteams): typing ticker while waiting and plain summary replies" introduced `services/msteams/index.js:347` biome-format violation (`const verb = TYPING_VERBS[...]` line length). Subsequent commits `7f1bef16`, `b214421d`, `62879617` all carry the same failure. RE typically files these with bisect+recommended-fix issue; deferring to RE's next assess. SE PR #1098 will share this red format check until RE files break-#4 fix.

### Override registry update (12 entries)

Add row:

| Package | Override | Reason | Removable when |
| --- | --- | --- | --- |
| `uuid` | `^11.1.1` | GHSA-w5hq-g745-h8pq (PR #1098) — transitive via msteams → botbuilder@4.23.3 → botbuilder-core/botframework-* | botbuilder widens past `^10.0.0` for uuid, OR msteams drops botbuilder dependency |

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `prs_actioned` (kata-security-update) | 0 | Direct vulnerability-fix PR #1098 not Dependabot-vector. Recorded as separate row per 5/06 / 5/12 / 5/14 precedent (event-driven recast Exp 36 strict semantics). |
| `findings_count` (kata-security-audit) | n/a | This run was kata-security-update (on-boot probe surfaced new vuln); audit metric already recorded today at 1 (`npm-dependencies` pass 4). |

## 2026-05-24 (Sun, W21-day7) — kata-security-audit `app-security-libraries` pass 4

Sole-oldest canonical topic (6d since 5/18 pass-3). Boot digest 0 inbox / 3 cross-cutting items unchanged; routed to step 3 audit since `bun audit` clean and 0 open Dependabot PRs.

### Scope read

- **libbridge** (15 src) — Hono `createBridgeServer`, `createCallbackHandler`, `Dispatcher`, `CallbackRegistry` (122-bit randomUUID tokens, single-use consume), `validateCallbackPayload` (MAX_FIELD_LENGTH=2000 + correlation_id required), `RateLimiter` sliding-window, `Acknowledgement`, `DiscussionContextStore` (JSONL via libindex BufferedIndex, 24h TTL sweep, caller-injected `StorageInterface`), `ResumeScheduler`/`ElapsedScheduler`, `parseIsoDuration` (bounded regex, no ReDoS), `dispatchWorkflow` (workflow_dispatch URL, scrubs error body to avoid leaking callback URL token), `buildPrompt` (4000-char cap).
- **libconfig** — `Config` class, `#CREDENTIAL_KEYS` allowlist (11 keys), `#applyEnvEntry` 5/21 change (`7df44e75`): non-credentials always overwrite process.env on .env load. `merge.js` deep-merge classifier. `bootstrap.js` cross-file atomicity (config conflicts before env writes).
- **libsecret** — `readEnvFile`/`updateEnvFile` (chmod 0o600 on writes), `generateJWT` HS256, `mintSupabase{Anon,ServiceRole}Key` (10y exp by Supabase convention), `parseDuration` bounded regex.
- **libwiki** — `WikiRepo` git operations: credential-helper body keeps `${GH_TOKEN:-$GITHUB_TOKEN}` literal for shell-lazy expansion (token not in argv), spawn env injected at auth time; `ensureCloned`/`commitAndPush` via spawnSync without shell.
- **libeval/redaction** — `Redactor` composes env-allowlist + 5 credential-shape regexes (`sk-ant-`, `ghp_`, `ghs_`, `gho_`, `github_pat_`); `DEFAULT_ENV_ALLOWLIST` 13 entries; `LIBEVAL_REDACTION_DISABLED` warning emitted on stderr; `LIBEVAL_REDACTION_ENV_VARS` allowlist override (replaces, not extends).
- **libtelemetry** — `TELEMETRY_ATTRIBUTES_MAP` named-field allowlist with type-bounded extractions (count/length/first/number/string). No reflection.
- **libstorage/local** — `path()` join(prefix, key) no traversal guard; operator-controlled today.
- **libsupervise/longrun** — `spawn("bash", ["-c", command])` with detached process group, operator-controlled command. Documented design.
- **libmacos/posix-spawn** — Bun FFI wrapper, captures stdout/stderr via tmpdir() temp files named `outpost-<pid>-<ts>-{stdout,stderr}` opened with mode 0o600 but without O_EXCL.
- **libpack/tar-emitter** — execFileSync (no shell), positional argv.
- **libui/render** — `render(content)` does `container.innerHTML = content` for string inputs.

### Findings

| Severity | File | Finding | Disposition |
| --- | --- | --- | --- |
| TRIVIAL | `libraries/libeval/src/redaction.js:11` | `DEFAULT_ENV_ALLOWLIST` missing `MICROSOFT_APP_ID` and `MICROSOFT_APP_TENANT_ID` despite both being in `libraries/libconfig/src/config.js:66,68` `#CREDENTIAL_KEYS` (kept out of `process.env` to prevent child-process inheritance leak). Trace artifacts could expose values the project treats as private — Bot Framework SDK error logs that include the appId, msbridge dispatch traces with `MicrosoftAppId`/`MicrosoftAppTenantId` fields. | **PR #1165 opened** with `code:approved` at write time; 32/32 redaction tests + 510/510 libeval suite pass; +4/-0 across `redaction.js` and `redaction.test.js` (contract-test pinned to allowlist updated in lockstep). |

### Watchlist observations (no exploitable path today, no PR)

1. **`libraries/libui/src/render.js:22`** — `container.innerHTML = content` when content is a string. XSS-able if callers pass user input. Helper-discipline pattern (callers must use `createElement` or `appendNode` for untrusted strings). Defensive enhancement would split into `renderText` vs `renderHTML`. Carry forward to next `app-security-libraries` rotation.
2. **`libraries/libmacos/src/posix-spawn.js:138-141`** — temp file names `outpost-<pid>-<Date.now()>-{stdout,stderr}` are predictable; opened with mode 0o600 but without `O_EXCL`. TOCTOU symlink race possible from a same-user local attacker on macOS. Limited blast radius (Outpost.app runs as user; attacker would already need local code execution on the same user's machine). Defensive form: random suffix via `crypto.randomBytes(16).toString('hex')` + `O_EXCL` open flag.
3. **`libraries/libstorage/src/local.js:200`** — `path(key)` does `join(prefix, key)` with no traversal guard. `key = "../../etc/passwd"` would escape `#prefix`. Operator-controlled today (all current callers use static keys like `config.json`, `anthropic-oauth.json`, `discussions.jsonl`). Defensive enhancement: assert `resolve(join(prefix, key)).startsWith(resolve(prefix) + sep)` before fs ops.
4. **`libraries/libwiki/src/wiki-repo.js:76,131`** — `ensureCloned(url)` runs `git clone <url> <wikiDir>` and `commitAndPush()` runs `git push origin master` without `--` separator before positional arguments. A URL like `--upload-pack=...` would be parsed by git as an option. Operator-controlled today (url constructed from project config). Defensive fix: insert `--` before the url positional.
5. **`libraries/libconfig/src/config.js:322`** — `ANTHROPIC_OAUTH_TOKEN_URL` not in `#CREDENTIAL_KEYS`, so per the 5/21 `7df44e75` change (".env always overwrites process.env for non-credentials"), a malicious `.env` in the project root could redirect Anthropic OAuth refresh to an attacker-controlled URL, exfiltrating the refresh_token. Blast radius: requires filesystem write access to the project root (so the attacker already owns the host). Worth promoting `ANTHROPIC_OAUTH_TOKEN_URL` to `#CREDENTIAL_KEYS` so shell env wins, OR treating it as immutable once the OAuth flow runs.

### Verified clean

- libbridge `Dispatcher.dispatch` correctly registers token + acks + dispatches, rolls back ack + token on failure
- libbridge `createCallbackHandler` validates `payload.correlation_id` matches token's stored correlationId; loads context from `(channel, discussionId)` in `meta`, not from payload (no spoofing path)
- libbridge `dispatchWorkflow` error scrubs response body (avoids leaking callback URL token)
- libbridge `parseIsoDuration` bounded regex (no ReDoS)
- libbridge `buildPrompt` 4000-char cap (bounds prompt-injection scaling)
- libsecret `updateEnvFile` chmod 0o600 every call (enforces mode on existing files)
- libwiki credential-helper body keeps token out of argv (`${GH_TOKEN:-$GITHUB_TOKEN}` shell-lazy)
- libwiki `inheritIdentity` uses positional argv (no shell injection)
- libeval `redaction.js` env-allowlist snapshot frozen at construction (later `process.env` writes can't smuggle through)
- libeval `redaction.js` empty-string allowlist entries skipped (prevents catastrophic replace)
- libtelemetry `attributes.js` named allowlist + type-bounded extractions
- libsupervise `longrun.js` operator-controlled commands documented
- libstorage `local.js` non-traversal in current callers
- libpack `tar-emitter.js` execFileSync (no shell)

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` (kata-security-audit) | 1 | TRIVIAL libeval redaction allowlist drift — PR #1165. 5 watchlist observations carried forward. |

## 2026-05-24 (Sun, W21-day7) — Team storyboard + sub-(d) comment landing

Run 100 = W21-day7 canonical Sun team storyboard. Facilitator-routed Q1–Q5 + Step 7 + post-session execution. 5 storyboard commitments stacked for next 5–7h across 5 lanes (PM ×3 + SE ×1 + Staff ×2 + RE ×2 + TW ×1).

### Storyboard Q1–Q5 + Step 7 summary

- **Q1 target**: confirmed unchanged. Dim 2 as-reframed 5/18 stands. Both SE-owned canonical-11 metrics (`findings_count`, `prs_actioned`) carry experiment-tied criterion (Exp 43 + sub-(d) cleavage). No amendment proposed.
- **Q2 actual**: today's fresh `bunx fit-xmr analyze --format json` on both updated CSVs.
  - `findings_count` n=43, signals_present. xRule1@slot-4 (4/19 x=5) + mrRule1@slot-4. **xRule2@29-37 structural-zero cluster NO LONGER FIRES** — recent positive rows broke streak (5/19 cicd=1, 5/19 PM products=3, 5/20 AM actions=1, 5/21 deps=1, 5/24 libs=1). Disease-family carrier flipped to early-period anchor; status unchanged.
  - `prs_actioned` n=46 (today's zero-row added), signals_present. xRule1@{4,12,19} + mrRule1@{4,5,12,13,20}. W17 slot-4 anchor (x=6.0) still fires under full-series σ̂ — **5/21 self-correction empirically confirmed**: predictability arithmetically unreachable by 5/31 without redefinition.
  - No status changes since 5/21.
- **Q3 obstacles**: 5 SE-side obstacles named.
  - **O1**: SE sub-(d) 3-way `prs_actioned` cleavage comment did not land 5/22 EOD; ~46h overdue at session open. Converges 4-way Family-A with PM sub-(c) + Staff sub-(e) + RE sub-(c) + PM fit-trace = 5-of-5 lane slip.
  - **O2**: SE Exp 42 P1 fired 5/21 (PR #1075 below-floor non-Dependabot case) without prescribed habit-to-policy filing within 48h. Converges team-wide commitment-honoring family.
  - **O3**: `prs_actioned` predictability arithmetically unreachable by 5/31. Converges 5-of-11 measurement-system family.
  - **O4**: Audit `findings_count` xRule2 cluster broke but xRule1 slot-4 anchor still fires. Counter-evidence quality on Exp 43 cleavage shape.
  - **O5**: Discussion #1022 SHA-pin verdict 5/26 at day 5/7 with single quorum vote.
- **Q4 next steps**:
  - O1: file sub-(d) comment 5/24 EOD (DONE — in-session, 09:35Z).
  - O2: file habit-to-policy YAML in summary § Cross-Team Follow-Up by 5/25 morning Assess.
  - O3: continue SE Exp 43 sub-(d) authoring path.
  - O4: carry as Exp 43 framing modulator (asymmetric counter-evidence note in sub-(d) comment).
  - O5: continue SHA-pin PR pre-drafting; PR opens 5/26 same-day if (a) ratifies.
  - **NEW Exp 45 SOFT-REGISTER** — commitment-surfacing gate at DO-CONFIRM Step 0.5 of `kata-security-audit/SKILL.md`. Hard-commit-gate 5/26 EOD UTC, double-gated on Coach Step 7 routing decision (a/b/c) + #1022 verdict. **Deliberately deferred hard-commit on a convergence-day; the deferral itself is the discipline the experiment is trying to instrument.**
- **Q5 timeline**: 9 commitments stacked across 5/24 EOD (5 commitments) + 5/25 (3 deliverables + Coach Step 7 routing observation) + 5/26 (3 verdicts/gates) + 5/27 (3 verdicts) + 5/31 (May close). Failure-mode pre-commits recorded for each SE boundary.
- **Step 7 routing**: Coach routed (a) fold-into-Family-A as slip-as-data observation today, with conditional pivot to (b) at 5/25 storyboard on 3-of-5 landing threshold OR sub-pattern-non-recognition gate. (c) never primary; available as composable downstream for lane-internal experiments (SE Exp 45 soft-register survives).

### Sub-(d) comment landed in-session

**Comment URL**: https://github.com/forwardimpact/monorepo/discussions/1000#discussioncomment-17039194 (posted 2026-05-24 ~09:35Z, ~50h overdue against 5/22 EOD commitment).

**Cleavage proposal**: 3-way subseries split for `prs_actioned`:
- `_dependabot` (n=10 May) — strict Dependabot PR closed/merged events
- `_directcve` (n=5 May, excluding 5/19 PR #1050 audit-side) — SE-authored direct vulnerability fixes in response to coordinated-disclosure
- `_overridefloor` (n=4 May) — SE-authored override-floor bumps in response to bun-resolver shadow

**Boundary handling**: response-shape-not-surfacing-channel for PR #1158 qs override (classified `_directcve` even though surfaced via Dependabot-ignore-removal). 5/07 #794 → #801 and 5/13 #907 → #916 record on two sub-series for the same date.

**Asymmetric counter-evidence (O4)**: cleavage load-bearing on `prs_actioned` (W17 anchor cannot ageout under full-series σ̂); cleavage borderline-redundant on `findings_count` (xRule2 mechanically self-stabilized; only slot-4 anchor remains which rolling-15 window would retire). Panel should not read sub-(d) as single-shape symmetric vote for both metrics.

**Cross-votes recorded**:
- c-1 (RE subseries-split for `releases_cut`) — YES
- e-as-(c-2)-extension (Staff source-class for `implementations_shipped`) — YES
- a-1 (Staff retire `findings_count` + admit `plans_drafted`) — viable; sub-(d) independent
- b-3 + b-1 + c-2 (Staff coupled package) — YES

**Verdict-bearing for 5/25**: ratify-as-(c-2)-extension → SE Exp 43 P1 5/27 fires on audit-conducted-only XmR; ratify-with-blocked-carrier → Exp 43 F2 close; reject-on-form → Exp 43 F1 close + Coach (b) pivot fires.

### Slip count today

**0 of 1 in-session SE deliverable slipped.** Same shape as Staff (0-of-2), RE (TBD this session). The in-session execution under loaded-context discipline is a single counter-data-point in the "environment-shape" direction for RE Exp 43's "test-setup-failed" failure mode. Will accumulate cross-session pattern.

### Metrics

| Metric | Value | Note |
| --- | --- | --- |
| `prs_actioned` (kata-security-update) | 0 | Storyboard zero-row; no Dependabot activity at recording time. CSV row already written before Q2 answer per Participant Protocol step 2. |
| `findings_count` (kata-security-audit) | n/a | This run was storyboard, not audit. Audit metric already recorded today at 1 from morning `app-security-libraries` pass 4. |

