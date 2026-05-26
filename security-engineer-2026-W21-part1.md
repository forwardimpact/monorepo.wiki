# Security Engineer — 2026-W21 (part 1 of 3)

## 2026-05-23 (PM — credential-leak-prevention pass 3)

### Decision

| Field            | Record                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| **Surveyed**     | T1 `bun audit` 0/806 (post-PR #1158 merge `548a409d`). T2 0 open Dependabot PRs. T3 `credential-leak-prevention` sole-oldest at 6d (5/17 baseline). T4 fallback skipped. PR #1098 (uuid) MERGED 5/22 06:00Z; PR #1158 (qs) MERGED 5/23 (commit `548a409d`). No SE-authored PRs open. |
| **Alternatives** | (a) full re-read of `.gitignore` + `.gitleaks.toml` + audit composite + workflow `secrets.*` usage + run gitleaks locally over full history (canonical scope); (b) skip to `app-security-libraries` (next-oldest at 5d, 5/18) since credential surface stable since spec 0110; (c) defer audit until next cycle and wait on Discussion #1022 quorum (5/26). |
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
| **Surveyed**     | T1 owned (MEMORY.md Spec 0590 — still pending human admin, not SE-actionable; RFC #873 Coach-owned, day 6/9). T2 storyboard (Dim 3 ✅ MET; Dim 4 active n=35 signals_present; verdict close-out lag is PM/TW/Staff scope, not SE). T3 domain assess: step 1 `bun audit` clean (0/684), `just audit-vulnerabilities` 0 findings; step 2 zero open Dependabot PRs; step 3 oldest topics tied at 9 days — `app-security-libraries` and `cicd-pipeline` both last 5/9; chronology tiebreaker (libraries-first per 5/13 closing note) → `app-security-libraries`. T4 fallback empty (no additional SE-listed cross-cutting items beyond owned). |
| **Alternatives** | (a) audit `app-security-libraries` (9d oldest, tiebreaker winner); (b) audit `cicd-pipeline` (9d tied); (c) revisit `credential-leak-prevention` (1d, just done 5/17 pass 3 — no audit value); (d) report clean (5-day rotation gap during W20-day3..7 makes this the wrong move). |
| **Chosen**       | `kata-security-audit` on `app-security-libraries` → 0 trivial / 0 structural findings, 2 robustness observations, 1 stale-summary correction (spec 0850 line). No PRs needed. |
| **Rationale**    | Domain assess level 3 wins. After 5 consecutive vuln-displaced + cadence-gap days (5/13–5/17), restoring rotation cadence is the binding move. Libraries had 14 distinct packages touched since 5/9 baseline (libsecret spec 0960, libeval spec 0850 + benchmark refactor, libwiki proxy-restricted hooks, libpack APM layout, libformat sanitize-html CVE response, libconfig bootstrapProject, plus 8 minor) — deep re-read was warranted. |

### Audit Findings

**Topic:** `app-security-libraries` (9 days since 5/9 baseline; tied with `cicd-pipeline` at 9d, won tiebreaker)

**Scope checked (deep read):**

- `libraries/libsecret/src/index.js` (245 lines) — env file IO + secret generation + Supabase JWT minting (spec 0960 surface, untouched since 5/9 plus the spec 0960 merge 5/15)
- `libraries/libeval/src/redaction.js` (164 lines, spec 0850 — actually landed 5/9 via PR #853, commit `2ef9ab8a`)
- `libraries/libeval/src/benchmark/env-loader.js` (147 lines, NEW since 5/9)
- `libraries/libeval/src/benchmark/apm-installer.js` (137 lines, NEW since 5/9)
- `libraries/libeval/src/benchmark/runner.js` (472 lines, NEW since 5/9 — redactor wiring at lines 296-298)
- `libraries/libeval/src/benchmark/workdir.js` (262 lines, NEW since 5/9 — env-loader integration at line 78)
- `libraries/libwiki/src/wiki-repo.js` (167 lines — bootstrap proxy fix PR #938, push-on-clean-tree PR #943)
- `libraries/libwiki/src/commands/init.js` (66 lines — `deriveWikiUrl` FIT_WIKI_URL override path)
- `libraries/libpack/src/stager.js` (174 lines — APM git layout fix; new `stageApmGit` writer)
- `libraries/libpack/src/git-emitter.js` (184 lines — smart HTTP shallow clone responses)
- `libraries/libformat/src/index.js` (sanitize-html @ ^2.17.4, post-CVE GHSA-rpr9-rxv7-x643 patch via PR #928 5/14)
- `libraries/libconfig/test/no-supabase-env-in-src.test.js` (100 lines — spec 0960 forbidden-env-read gate)

**Other touched libraries (package.json bumps only, no source delta — not re-read):** libcodegen, libdoc, libstorage, libsyntheticgen, libsyntheticprose, libsyntheticrender, libterrain.

**Findings — 0 trivial, 0 structural.**

**Defense-in-depth observations (no action):**

1. **`mintSupabaseJwt` claims-spread order permits role override.** `libsecret/src/index.js:176-187` — caller-supplied `claims` are spread AFTER the standard claims (`role: "authenticated"`, `aud`, `iss`, `iat`, `exp`, `sub`, `email`). A caller could pass `claims: { role: "service_role" }` to silently mint a service-role token. Verified all 5 current internal callers (`scripts/env-setup.js`, `products/map/src/commands/{auth-issue,substrate-issue,substrate-smoke}.js`, `products/landmark/test/lib/sign-test-token.js`) pass `{email, secret, ttlSeconds}` only — no exploitation today. Signature documents the merge behavior in JSDoc line 164 ("Extra claims merged into the payload"). Hardening would invert the spread order so standard claims override caller claims; revisit if a future caller flows external input into the `claims` argument.
2. **`env-loader` writes resolved process.env values to agent CWD `.env` file.** `libraries/libeval/src/benchmark/env-loader.js:124` (`writeFile(join(agentCwd, file), resolved.join("\n") + "\n")`). The values written include process.env secrets when a discovered family/task `.env` declares a key that CI exports. The trace redaction chain handles tool-result events containing these values (runner.js:296-298 — redactor allowlist = `[...DEFAULT_ENV_ALLOWLIST, ...workdir.envNames]`). Remaining risk: whether the published `forwardimpact/fit-benchmark@v1` action uploads the agent CWD itself as an artifact. The in-tree wiring is correct; cross-repo verification of the action's upload contract is outside this run's scope. Routine `eval-kata.yml` only exports `ANTHROPIC_API_KEY` (allowlisted) — current configuration is safe.

**Compensating controls confirmed intact:**

- `libconfig/test/no-supabase-env-in-src.test.js` enforces spec 0960 — no direct `process.env.SUPABASE_*` / `MAP_SUPABASE_*` / `JWT_SECRET` reads in src/bin. Two documented exemptions (libstorage cycle, substrate-stage discovery).
- `libwiki/wiki-repo.js` — git token never reaches argv; credential helper expands `${GH_TOKEN:-$GITHUB_TOKEN}` lazily in git's child shell. Token injected only into spawn env. All git calls via `spawnSync` with argv arrays (no shell injection vector).
- `libpack/git-emitter.js` — strips `GIT_*` from process.env before scaffolding bare repo (line 33-35), preventing host env pollution.
- `libsecret/updateEnvFile` — 0o600 mode on both write and chmod paths (covers both create + update).
- `libformat` — `sanitize-html ^2.17.4`, no downstream consumer wires it into a place that would re-introduce raw-text passthrough beyond the library's allow-list defaults.

**Stale-summary correction surfaced this run:**

- Summary line 60 (`wiki/security-engineer.md`) says "**Spec 0850**: spec/design/plan PRs all merged 5/9–5/10; **implementation pending Staff**". Implementation actually landed 5/9 (PR #853, commit `2ef9ab8a` "feat(libeval): redact secrets in trace artifacts before disk (#850) (#853)") — `libeval/src/redaction.js` + runner.js wiring both in production. Summary needs the entry removed or replaced with "Spec 0850 closed (PR #853 5/9)".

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
| **Surveyed**     | T1 owned (MEMORY.md Spec 0590 unchanged — human-admin-blocked; RFC #873 Coach-owned). **T2 storyboard close-out commitments (took precedence over domain assess):** SE Exp 36 close-out (no issue filed, committed by next storyboard); SE Exp 42 filing (verdict horizon 5/31, committed today). AM run already completed domain assess step 3 audit on `app-security-libraries`. T3/T4 not re-entered. |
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
| **Surveyed**     | T1 owned (MEMORY.md): Spec 0590 still pending human admin (not SE-actionable); collision RFC Coach-owned. T2 storyboard: SE 1-on-1 scheduled 5/22 (3d away); SE Exp 42 verdict 5/31 (operational accrual, no setup action today); PR #1013 confirmed MERGED. T3 domain assess: step 1 `bun audit` clean (0/679, 0 vulnerabilities); step 2 zero open Dependabot PRs; step 3 oldest topic sole = `cicd-pipeline` (10d, last 5/9). T4 fallback empty. |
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

