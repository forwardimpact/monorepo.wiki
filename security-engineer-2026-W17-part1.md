# Security Engineer — 2026-W17 (part 1 of 1)
# Security Engineer — 2026-W17

## credential-leak-prevention Audit (2026-04-20)

**Topic**: credential-leak-prevention — first audit of this topic, selected per
coverage map (never audited). Third topic overall (3/8).

### Scope

Audited all files and tools relevant to credential leak prevention: `.gitignore`
patterns, `.gitleaks.toml` configuration, all 17 GitHub Actions workflows +
4 composite actions for hardcoded secrets, pre-commit hook configuration, env
generation scripts (`env-secrets.js`, `env-storage.js`, `env-github.js`),
Docker configuration, source code search for embedded credentials (API keys,
passwords, private keys, connection strings, JWTs).

### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `npm audit --audit-level=high --omit=dev --workspaces` | 0 vulnerabilities |
| `just audit-secrets` | gitleaks not installed locally (CI enforces) |

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `.gitignore` missing patterns for `.npmrc`, SSH keys (`id_rsa`, `id_ed25519`, `id_ecdsa`), `*.keystore`, `token.json` | medium | Fixed (PR #445) |
| 2 | `just audit-secrets` exits 0 when gitleaks not installed — false sense of security | medium | Fixed (PR #445) |

### Observations (no fix required)

| # | Finding | Severity | Rationale |
| --- | --- | --- | --- |
| 1 | `secrets.CI_APP_ID` in commit email (publish-skills.yml:100) | info | GitHub App IDs are public identifiers; standard bot email pattern |
| 2 | Hardcoded Supabase demo JWT secret (env-secrets.js:53-54) | info | Standard Supabase CLI local-dev convention; well-documented |
| 3 | `.gitleaks.toml` uses only default rules (no custom patterns) | low | Default ruleset covers 100+ patterns; adequate for this repo |
| 4 | No local pre-commit hooks for gitleaks | low | CI catches on every push/PR to main; structural improvement for future |
| 5 | Demo credentials in auth-user.js (`demo@example.com`/`demo123456`) | info | Expected local-dev defaults; clearly documented |

### Positive Findings

- All 17 workflow files use `secrets.*` properly — no hardcoded tokens
- All secrets masked in CI logs via `::add-mask::` directives
- Gitleaks installed with SHA256 checksum verification in CI (action.yml:38-43)
- `crypto.randomBytes()` used for all secret generation (libsecret)
- `.env` files properly gitignored with example file exceptions
- Docker configs use environment variable substitution, no embedded credentials
- ESLint security plugin enabled (`detect-unsafe-regex`, `detect-non-literal-regexp`)
- No `workflow_dispatch` inputs accept secrets
- No shell interpolation of `${{ secrets.* }}` in `run:` steps
- Environment example files contain only placeholders

### Verdict

**2 findings fixed** (PR #445), **5 observations** logged. No critical or high
severity issues. Credential leak prevention posture is strong — defense-in-depth
with CI-enforced gitleaks, proper `.gitignore`, and secrets-based workflow
variables.

## static-analysis Audit (2026-04-21)

**Topic**: static-analysis — first audit of this topic, selected per coverage map
(never audited). Fourth topic overall (4/8).

### Scope

Audited all files and tools relevant to static analysis: ESLint configuration
(`eslint.config.js`), `eslint-plugin-security` rule set and recommended preset,
all inline `eslint-disable` directives across the codebase (20 occurrences), CI
lint enforcement (`check-quality.yml`, `package.json` scripts), `justfile` audit
recipes, and deep pattern analysis for `eval()`, `new Function()`,
`child_process` usage, and block-level/file-level security disables.

### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `npm audit --audit-level=high --omit=dev` | 0 vulnerabilities |
| `bun run lint` | 0 errors, 0 warnings |

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | 10/12 active `eslint-plugin-security` rules at `warn` instead of `error` — CONTRIBUTING.md § Security (line 193) documents policy as all active rules at `"error"`, but `security.configs.recommended` preset sets them to `"warn"` and only `detect-unsafe-regex` + `detect-non-literal-regexp` were explicitly overridden | medium | Fixed (PR #458) |
| 2 | `bun run lint` (`eslint .`) has no `--max-warnings 0` flag — any future warning-level rule violation would pass CI silently | medium | Fixed (PR #458) |

### Observations (no fix required)

| # | Finding | Severity | Rationale |
| --- | --- | --- | --- |
| 1 | `just audit-vulnerabilities` (justfile:209-212) missing `workspace:*` → `*` sed workaround that CI action (`.github/actions/audit/action.yml:27-32`) has. Local audit gives false confidence | medium | Deferred to `cicd-pipeline` topic — crosses audit domain boundaries |

### Positive Findings

- All 11 inline security rule disables use `eslint-disable-next-line` (not block or file level) with proper audit justifications
- No `eval()` or `new Function()` calls in production code
- No `child_process` usage driven by user input — all instances are config-driven (libsupervise, librc, summit git history, basecamp process management)
- ESLint covers the full source tree: products, libraries, services
- Ignore patterns are appropriate: `node_modules/**`, `tmp/**`, `**/dist/**`, `**/generated/**`, `public/vendor/**`
- Two intentionally-disabled rules (`detect-object-injection`, `detect-non-literal-fs-filename`) are documented in CONTRIBUTING.md as high-noise, low-signal — consistent with industry practice
- No TypeScript-specific analysis gap: codebase is pure JavaScript
- `no-empty` override in basecamp section is non-security (empty catch blocks for expected optional-dependency failures)
- `detect-bidi-characters` rule active — prevents trojan-source attacks (CVE-2021-42574)

### Verdict

**2 findings fixed** (PR #458), **1 observation** deferred to cicd-pipeline topic.
No critical or high severity issues. Static analysis posture is now strong —
all 12 active security rules enforce at `"error"` level, warnings are CI-gated,
and all inline suppressions are properly justified.

## cicd-pipeline Audit (2026-04-22)

**Topic**: cicd-pipeline — first audit of this topic, selected per coverage map
(never audited). Fifth topic overall (5/8). Pre-identified findings from
static-analysis audit (justfile sed gap) and spec 590 CI bypass evidence.

### Scope

Audited all 17 GitHub Actions workflow files, 4 composite actions
(audit, bootstrap, kata-action, post-run), justfile audit recipes, bootstrap
script, Dependabot configuration, and branch protection settings. Compared
local and CI audit commands for parity. Checked all `run:` blocks for
expression injection (`${{ }}` in shell context). Verified permissions
declarations, SHA pins, concurrency groups, and timeout settings.

### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `just audit-vulnerabilities` | 0 vulnerabilities (passed, but diverged from CI) |
| `bun run check` | 0 errors, 0 warnings |

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `just audit-vulnerabilities` (justfile:200-203) missing `workspace:*` → `*` sed workaround that CI audit action has (`.github/actions/audit/action.yml:27-32`). Local audit silently skips workspace protocol entries. Also missing post-audit `git checkout` restore. | medium | Fixed (PR #481) |
| 2 | `publish-npm.yml` uses `${{ steps.package.outputs.* }}` directly in shell `run:` blocks (lines 59, 64, 66, 69, 71, 76, 80) — canonical expression injection anti-pattern. Values from own package.json limit blast radius but pattern is unsafe. | medium | Fixed (PR #481) |
| 3 | `publish-skills.yml` missing explicit `permissions:` block — inherits repo-default permissions instead of least-privilege `contents: read`. Cross-repo push uses generated app token; GITHUB_TOKEN only needs read. | low | Fixed (PR #481) |

### Observations (no fix required)

| # | Finding | Severity | Rationale |
| --- | --- | --- | --- |
| 1 | Branch protection rules not verifiable via API (403 on `gh api repos/.../branches/main/protection`). Spec 590 CI bypass concern remains open. | medium | Infrastructure audit gap — requires admin API access to verify whether required status checks apply to direct pushes |
| 2 | All 3 check workflows (quality, test, security) trigger on both `push` and `pull_request` to main | info | Positive — no CI gap between push and PR paths |
| 3 | Both publish workflows (npm, macOS) gate on composite audit action before publishing | info | Positive — defense-in-depth on the publish path |
| 4 | All 20 third-party action references use full SHA pins with version comments | info | Positive — compliant with supply chain policy |
| 5 | All agent workflows use short-lived GitHub App installation tokens (1hr) | info | Positive — no PATs to rotate |
| 6 | Concurrency groups on all agent/kata workflows with `cancel-in-progress: true` | info | Positive — prevents parallel runs |
| 7 | 30-minute timeout on all agent workflows, 45-minute on interviews | info | Positive — bounded resource consumption |
| 8 | Dependabot configured for `github-actions` (weekly) and `bun` (weekly, grouped minor+patch) | info | Positive — automated dependency updates |
| 9 | `post-run/post.mjs` executes `STATE_command` from env — safe within workflow context | info | Positive — no external input reaches this path |

### Positive Findings

- All workflows declare explicit `permissions` (except publish-skills, now fixed)
- `check-security.yml` splits vulnerability-scanning and secret-scanning into separate jobs
- CI audit action restores modified package.json files after sed workaround
- Agent trace sanitization uses `grep -E '^[a-z][a-z0-9-]*$'` to filter agent names
- `kata-action` validates mutual exclusivity of task-file/task-text inputs
- No `${{ github.event.* }}` or `${{ github.head_ref }}` used in any `run:` block
- Bootstrap script uses `--ff-only` for main and `--abort` on rebase conflict

### Verdict

**3 findings fixed** (PR #481), **9 observations** logged. No critical or high
severity issues. CI/CD pipeline posture is strong — SHA-pinned actions,
short-lived tokens, explicit permissions, and audit gates on publish workflows.
The branch protection gap (observation 1) cannot be verified from code alone and
should be checked via repository admin settings.

## Observations for Teammates

- **All contributors**: `just audit` now fails when gitleaks is not installed
  (PR #445). Install with `brew install gitleaks` or use
  `just audit-vulnerabilities` to skip secret scanning.
- **Product manager**: credential-leak-prevention audit complete (2026-04-20).
  Coverage map now 4/8 after static-analysis audit (2026-04-21).
- **Release engineer / cicd-pipeline audit**: `just audit-vulnerabilities`
  justfile recipe (line 209) is out of sync with CI action — missing `sed`
  workaround for `workspace:*` protocol. Local audit silently fails. Queue for
  cicd-pipeline topic.

## app-security-libraries Audit (2026-04-23)

**Topic**: app-security-libraries — second application security audit, selected
per coverage map (never audited). Seventh topic overall (7/8). Covers all 30
`@forwardimpact/lib*` packages under `libraries/`.

### Scope

32 libraries, ~230 source files reviewed. Priority order:

1. **High priority** (external trust boundaries, secrets): libsecret, libmcp,
   libconfig, libvector
2. **Medium priority** (data access, policy): libstorage, libresource, libpolicy,
   libindex
3. **Broad scan** (remaining ~24 libraries): dangerous patterns (`eval`,
   `exec`, `innerHTML`, prototype pollution, path traversal, hardcoded secrets)

### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `bun run lint` | 0 errors, 0 warnings |
| `bun run test` | 2361 tests pass, 0 failures |

### Findings

**None.** No critical, high, medium, or low findings requiring remediation.

### Observations (no fix required)

| # | Library | Observation | Severity | Rationale |
| --- | --- | --- | --- | --- |
| 1 | `libui/src/render.js:22` | `container.innerHTML = content` in the string branch of `render()` — potential XSS if untrusted string content is ever passed | low | Dead code in practice: all current callers (20+ in products/pathway) pass `HTMLElement` objects via the DOM builder functions (`div`, `h1`, etc.). The string branch is never reached in production. No exploitable path exists today, but the API design creates future risk if a caller adds a raw string from user-controlled content. |
| 2 | `libconfig` | `JSON.parse()` on env var values (line 95) accepts arbitrary objects | info | Design choice for config resolution context. No code execution risk — parsed value used for config objects only, not as executable code. |
| 3 | `libpolicy` | Access control stub returns `true` for all evaluations | info | Known placeholder for OPA integration. Documented as TODO. Applies only to resource access policy, not authentication. No regression. |

### Positive Findings

- **libsecret**: Cryptographically secure generation (`crypto.randomBytes()`,
  `crypto.randomUUID()`). HMAC-SHA256 for JWT signing. No hardcoded secrets.
  All values from env or parameters.
- **libmcp**: Zod schema validation on all tool parameters. Allowlist-based field
  filtering excludes `llm_token`, `filter`, `resource_id`. Metadata-driven
  registration prevents unknown method invocations. No eval/exec.
- **libconfig**: Private `#envOverrides` map prevents credential leakage to child
  processes (`process.env` not polluted). Explicit credential key allowlist
  (`ANTHROPIC_API_KEY`, `GITHUB_TOKEN`, `LLM_TOKEN`, `MCP_TOKEN`). OAuth token
  refresh with expiration checks (5-min buffer). Safe `.env` parsing (no eval).
- **libvector**: HTTP handling delegated to caller via dependency injection. No
  eval/exec on API responses. Safe vector math (XOR accumulation, no dynamic code).
- **libstorage**: Path traversal protection via `path.join()` and key prefix
  namespacing. No template injection. S3 via AWS SDK.
- **libresource**: RDF/HTML parsing via trusted established libraries (`n3`,
  `html-minifier-terser`). Type-safe deserialization via protobuf `fromObject()`.
- **Broad scan — no hits on**:
  - `eval()`, `new Function()`, `exec()`, dynamic `require()`
  - Prototype pollution (`__proto__`, `constructor[prototype]`)
  - Path traversal (`../` in file operations) — all use `path.join()`
  - Hardcoded secrets in `src/` directories
  - Shell execution driven by user input
  - SQL/NoSQL query construction

### Verdict

**0 findings**, **3 observations** (all informational). No PRs required.
Library suite demonstrates strong security fundamentals: proper cryptographic
practices, type-safe input validation, no dangerous function usage, and excellent
credential isolation. Overall risk rating: **LOW**.

## Storyboard — 2026-04-20 (W17 day 1)

**Q1 — Target condition review:**
Dim #7 (audit coverage ≥3/8) flipped to ✅ — credential-leak-prevention audit
completed today (PR #445 merged). Dim #9 (open vulnerabilities = 0) confirmed.
Board moved from 7/10 to 8/10 dimensions met.

**Q2 — Actual condition:**
- open_vulnerabilities: 0 (bun audit clean)
- open_prs_dependabot: 0
- audit_topics_covered_ever: 3/8 (on main — PR #448 merged)
- days_since_topic_audit: 0
- XmR n-counts: open_vulnerabilities=5, days_since_topic_audit=5 (n=15 threshold
  corrected from n=8; reaching n=15 ~April 30 at daily pace)
- Spec 560 (supabase-security-hardening) registered on main (PR #448 merged);
  corrected erroneous spec 540 reference in wiki

**Q3 — Obstacles:**
1. Next audit topic: static-analysis (April 21) — no blocking obstacle
2. Spec 560: pure wait on human approval to advance from spec draft to spec approved
3. Assess gate gap: working-tree STATUS read corrected — will use
   `git show main:specs/STATUS` going forward; structural fix belongs in
   storyboard/design/plan skill wording (SE's Experiment 5 covers design/plan;
   TW offered to document the broader practice)

**Q4 — Next step:**
Static-analysis audit April 21. Expected: 0 critical/high, 1–2 medium (unjustified
disabled rules: detect-object-injection, detect-non-literal-fs-filename). Metrics
recorded to audit CSV on April 21 (audit_topics_covered_ever → 4/8).

**Q5 — Feedback date:** April 21. Verification: 0 critical/high findings, 1–2 medium
with fix, `audit_topics_covered_ever=4` in CSV.

## Storyboard — 2026-04-21 (W17 day 2)

**Q1 — Target condition review:**
Dims 7 (audit coverage ≥3/8) and 9 (open vulnerabilities = 0) both ✅. PR #458
(static-analysis fix) merged at 08:04 before session start. Session opened with
4/8 audit topics covered, 0 vulnerabilities.

**Q2 — Actual condition (live measurements):**
- open_vulnerabilities: 0 (bun audit clean — confirmed live)
- open_prs_dependabot: 0 (confirmed via gh pr list)
- audit_topics_covered_ever: 4/8 (static-analysis audited this morning)
- days_since_topic_audit: 0
- PR #458 MERGED at 08:04 — ESLint security rules at "error" + --max-warnings 0
- XmR: all metrics at insufficient_data (n=6 for audit, n=4 for triage)
- 6 rows appended to audit/2026.csv (storyboard-W17-day2 run tag)
- 2 rows appended to triage/2026.csv (storyboard-W17-day2 run tag)

**Q3 — Obstacles:**
1. Spec 560: spec draft awaiting human approval. Two HIGH findings in live code.
   → Issue #459 filed (help wanted) — escalation ladder documented.
2. Issue #437 (librpc exports map): SE-scope fix identified; one-line change;
   write fix PR post-storyboard.
3. Remaining audit topics (4): cicd-pipeline prioritised first — pre-identified
   finding (justfile sed gap) and spec 590 CI bypass evidence add to scope.
4. XmR data: all metrics at insufficient_data; earliest n=8 ~April 23.

**Q4 — Next step:**
cicd-pipeline audit on April 22. Pre-identified finding: just audit-vulnerabilities
justfile recipe missing sed 's/workspace:\*/\*/g' workaround (false confidence on
local audit). Spec 590 direct-commit CI bypass added to audit scope (branch
protection may not require CI on direct pushes to main).

Expected outcomes recorded before running:
- audit_topics_covered_ever = 5/8
- days_since_topic_audit = 0
- findings_count ≥ 1
- fix PR opened for justfile sed gap

Same-session: fix PR for issue #437 (librpc exports map) — post-storyboard today.

**Q5 — Feedback date:** April 22 storyboard. Verification: CSV rows for 2026-04-22
with audit_topics_covered_ever=5 and days_since_topic_audit=0; #437 fix PR in PM
queue.

**Spec 560 escalation ladder:**
- Today: issue #459 filed (help wanted)
- April 23: raise explicitly in storyboard Q3 if no human signal
- April 24: formal risk documentation if still no signal (live HIGH findings,
  no remediation timeline — unacceptable risk for May storyboard record)

## Storyboard — 2026-04-22 (W17 day 3)

**Q1 — Target condition review:**
Board entered at 8/11 green (facilitator snapshot). Corrections confirmed:
dim #6 (spec 480 implemented), dim #11 (spec 550 plan approved) both green.
Dim #3 (open issues) at 11 — still 4 above ≤7 target. **10/11 green**. No
dimension revision needed. Spec 560 escalation ladder retired — spec advanced
to `design approved` (PR #480 merged); issue #459 self-closed.

**Q2 — Actual condition (live measurements):**
- open_vulnerabilities: 0 (bun audit + npm audit --omit=dev clean)
- open_prs_dependabot: 0 (only PR #460 open, non-Dependabot)
- audit_topics_covered_ever: 5/8 (cicd-pipeline audited this morning)
- days_since_topic_audit: 0
- CSV persistence confirmed: audit rows in `74afdcf` (08:05 UTC), triage rows
  in `ea781bf` (08:04 UTC), both pushed to origin. Storyboard-W17-day3 rows
  committed and verified via `git show HEAD:...`
- XmR: audit stream n≈9 raw (7 calendar days), approaching sufficient_data.
  Triage stream n≈5. Dedup protocol (state vs. flow) documented by RE at
  `wiki/metrics/xmr-analysis-protocol.md` — apply before April 28 analysis.

**Q3 — Obstacles:**
1. App-security OWASP scope: not all Top 10 items apply to gRPC. Resolution:
   front-load each audit with trust-boundary scoping pass.
2. Libraries breadth (28): audit high-surface subset (libsecret, librc,
   libstorage, librpc, libsupervise, libharness), document deferred libs.
3. Spec 560 timing-safe comparison: plan must resolve `crypto.subtle.timingSafeEqual`
   availability in Deno — not a blocker to plan start, but a gate before
   plan approved.
4. No obstacle to daily metrics recording — wiki auto-commit working.

**Q4 — Next step:**
`app-security-services` audit — April 23. Trust boundary pre-scooped today:
- MCP service: external-facing (Claude Code entry point) — primary untrusted input
- vector service: outbound HTTP to `EMBEDDING_BASE_URL` — SSRF surface
- graph, pathway, trace: local-only gRPC, limited attack surface

Expected outcomes (pre-registered):
- audit_topics_covered_ever: 5 → 6
- days_since_topic_audit: 0
- 0 HIGH findings (gRPC local services); 1–2 MEDIUM (MCP input propagation,
  SSRF documentation); any HIGH → spec filed same session
- Trust boundary map + OWASP applicability table in wiki artifact

Spec 560 plan review: SE reviews plan draft before it moves to `plan approved`.
Specific focus: `timingSafeEqual` resolved, no string-comparison fallback.

**Q5 — Feedback date:** April 23. Verification (observable without SE report):
- `wiki/metrics/kata-security-audit/2026.csv` — row dated 2026-04-23,
  `audit_topics_covered_ever=6`
- `wiki/security-engineer-2026-W17.md` — section "app-security-services Audit
  (2026-04-23)"
- Coverage map: `app-security-services | 2026-04-23`
- If HIGH findings: new issue or spec opened April 23 (check `gh issue list`)
- If MEDIUM: finding cited with file path and line number in wiki

**Additional: Spec 590 evidence log:**
- April 21: human direct-to-main commit (spec 580 plan, 7 files) bypassed
  format gate. RE measured `formatting_regressions_fixed=7`. Corroborates
  branch protection gap identified in cicd-pipeline audit.
- April 22: PM merged PR #484 with 2/7 CI checks pending (test + e2e).
  Policy-level violation. Technical enforcement (spec 590) would prevent this.
- Spec 590 currently at `design approved` — plan work next session (SE, after
  spec 560 plan).

## 2026-04-23

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `bun audit`: 1 moderate vulnerability (fast-xml-parser <5.7.0, CVE-2026-41650, GHSA-gh4j-gqv2-49f6, CVSS 6.1). `gh pr list --label dependencies`: 0 open Dependabot PRs. Storyboard dim #9 (open_vulnerabilities=0) flipped red. |
| **Alternatives** | (1) Patch vulnerability via override — immediate, restores dim #9. (2) App-security-services audit — planned for today per storyboard Q4. (3) Wait for AWS SDK to update `@aws-sdk/xml-builder` — no ETA, leaves vulnerability open. |
| **Chosen** | Patch vulnerability first (option 1), then proceed to app-security-services audit (option 2). |
| **Rationale** | Vulnerability is priority 1 per agent profile — supersedes planned audit. Storyboard dim #9 must stay green. AWS SDK has not updated `@aws-sdk/xml-builder@3.972.18` (latest version still pins `fast-xml-parser` to exactly `5.5.8`). Override is the correct remediation. |

### Vulnerability Fix — fast-xml-parser CVE-2026-41650

**Advisory:** GHSA-gh4j-gqv2-49f6 — XMLBuilder XML Comment and CDATA Injection
via Unescaped Delimiters. CVSS 6.1 (moderate). Fixed in fast-xml-parser >=5.7.0.

**Root cause:** `@aws-sdk/xml-builder@3.972.18` (latest version) pins
`fast-xml-parser` to exactly `5.5.8`. No AWS SDK release includes the fix yet.

**Fix:** Added `"fast-xml-parser": ">=5.7.0"` to root package.json overrides.
Resolves to 5.7.1. PR #493 opened.

**Verification:**
- `bun audit`: 0 vulnerabilities
- `just audit-vulnerabilities`: 0 vulnerabilities
- `bun pm ls --all | grep fast-xml-parser`: single 5.7.1 (no duplicates)
- `bun run check`: passes
- `bun run test`: 0 failures

**Watchlist update:** `@aws-sdk/xml-builder` added — when AWS SDK releases a
version that pins `fast-xml-parser>=5.7.0`, the override can be removed.

### app-security-services Audit (2026-04-23)

**Topic**: app-security-services — first application security audit, selected per
coverage map (never audited). Sixth topic overall (6/8). Pre-scoped in W17-day3
storyboard: MCP is the primary external trust boundary, vector has SSRF surface,
graph/pathway/trace are local-only gRPC.

### Trust Boundary Map

| Service | Protocol | Exposure | Trust Level |
| --- | --- | --- | --- |
| **mcp** | HTTP + MCP SDK | External (Claude Code entry point) | Untrusted input |
| **vector** | gRPC + outbound HTTP | Internal + outbound to embedding API | Mixed |
| **graph** | gRPC only | Internal | Trusted (behind auth) |
| **pathway** | gRPC only | Internal | Trusted (behind auth) |
| **trace** | gRPC only | Internal | Trusted (behind auth) |

### Scope

Audited all source files across 5 services (mcp, vector, graph, pathway, trace):
14+ files totaling ~1,600 lines. OWASP Top 10 areas checked: injection (shell,
SQL, template), broken auth, sensitive data exposure, security misconfiguration
(CORS, headers), vulnerable components, insufficient logging, SSRF, insecure
deserialization. All gRPC proto definitions reviewed for unbounded fields.

### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities (after CVE-2026-41650 patch, PR #493) |
| `bun run check` | 0 errors, 0 warnings |
| `bun run test` | 2361 tests pass, 0 failures |

### Findings

| # | Finding | Severity | File:Line | Disposition |
| --- | --- | --- | --- | --- |
| 1 | HMAC signature verification uses `!==` instead of `crypto.timingSafeEqual()` — timing side-channel on token forgery | medium | `libraries/librpc/src/auth.js:111` | Fixed (PR #494) |

### Observations (no fix required)

| # | Finding | Severity | Rationale |
| --- | --- | --- | --- |
| 1 | `EMBEDDING_BASE_URL` from `process.env` used directly in `fetch()` — no URL scheme/hostname validation | low | Operator-controlled env var, not user input. SSRF requires compromised deployment config. Defense-in-depth URL validation would strengthen, but no exploitable path from external input. |
| 2 | MCP bearer token has no expiration — relies on session idle timeout (30 min) | low | Token is operator-configured secret, not issued dynamically. Session reaping limits window. |
| 3 | `libpolicy` access control always returns `true` (placeholder for OPA) | info | Known design — documented as TODO. Not a regression. |
| 4 | Pathway error messages echo user-supplied IDs (`Unknown discipline: ${id}`) | low | Internal gRPC services behind HMAC auth. IDs are entity names (disciplines, levels), not sensitive. Error messages propagated via `librpc/src/server.js:174`. |
| 5 | No rate limiting on MCP HTTP endpoint | low | Behind bearer token auth. DoS mitigation is deployment concern (reverse proxy / load balancer). |
| 6 | All gRPC services use `createInsecure()` credentials | info | Expected for local/container networking. Production TLS is deployment config, not application code. |
| 7 | gRPC proto definitions have unbounded `repeated` and `map` fields | low | Mitigated by gRPC default 4MB message size limit. Application-level limits would be defense-in-depth. |
| 8 | Vector service `fetch()` has no request timeout | low | DoS vector via hanging connections to embedding API. Deployment-level timeout (reverse proxy) mitigates. |
| 9 | No CORS headers configured on MCP service | info | Default deny — browser clients blocked. MCP protocol uses dedicated SDK clients, not browsers. |

### Positive Findings

- MCP service: strong session management (crypto.randomUUID, 30-min idle reaping, graceful shutdown)
- MCP service: Zod schema validation on all tool parameters before gRPC dispatch
- MCP service: generic JSON-RPC error responses (no internal details leaked to clients)
- librpc: HMAC-SHA256 with 32-char minimum secret, 60-second token lifetime, base64 encoding
- All services: no shell command execution, no eval(), no dynamic imports
- All services: file system access uses static hardcoded paths only
- All services: Protobuf serialization for all gRPC communication
- Graph, pathway, trace: zero external network calls — pure data processing
- Config layer: credential keys (API keys, tokens) stored in private `#envOverrides` map, never exposed to child processes

### Verdict

**1 finding fixed** (PR #494 — timing-safe HMAC comparison), **9 observations**
logged. No critical or high severity issues. Application security posture is
solid for services layer — strong authentication, no injection vectors, no
dangerous function usage. The main attack surface is the MCP service (external
HTTP), which has adequate input validation via Zod + Protobuf. The timing-safe
fix addresses the only concrete vulnerability found.

## 2026-04-24

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `bun audit`: 0 vulnerabilities. `gh pr list --label dependencies`: 4 open Dependabot PRs (#523 #524 #525 #526). Storyboard dim #9 (open_vulnerabilities=0) green. |
| **Alternatives** | (1) Triage 4 Dependabot PRs — highest priority per protocol. (2) app-security-products audit — planned for today per coverage map. (3) Defer triage, audit first. |
| **Chosen** | Triage all 4 Dependabot PRs (option 1), then cleanup PR for override removal. |
| **Rationale** | Open Dependabot PRs are priority #2 per agent profile (above audits at priority #3). All 4 arrived overnight — batch triage is efficient. |

### Dependabot Triage (2026-04-24)

| PR | Title | Type | Action | Reason |
| --- | --- | --- | --- | --- |
| #523 | bump actions/setup-node 6.3.0 → 6.4.0 | minor | **merge** | SHA inventory verified (all 3 workflow files updated). First-party action. 7/7 CI green. |
| #524 | bump minor-and-patch group (5 deps) | patch/minor | **merge** | eslint 10.2.1, claude-agent-sdk 0.2.119, AWS SDK 3.1036.0, supabase-js 2.104.1. 7/7 CI green. AWS SDK now includes fast-xml-parser 5.7.1 natively. |
| #525 | bump marked 17.0.5 → 18.0.2 | **major** | **merge** | Breaking: trim trailing blank lines (cosmetic), TS v6 (irrelevant — pure JS). Peer compat verified: marked-gfm-heading-id `>=13 <19` ✅. Removes nested marked-terminal/marked duplicate. 7/7 CI green. |
| #526 | bump @hono/node-server 1.19.14 → 2.0.0 | **major** | **merge** | Release notes: "public API stays the same" — performance-only major (up to 2.3x). Only used in libdoc. 7/7 CI green. |

### Override Cleanup — fast-xml-parser CVE-2026-41650

After merging PR #524, confirmed `@aws-sdk/xml-builder@3.972.19` now pins
`fast-xml-parser` to `5.7.1` (exact). The `>=5.7.0` override from PR #493 is
no longer needed. PR #527 opened to remove the override and align
`@hono/node-server` override to `^2.0.0`.

Verification:
- `bun pm ls --all | grep fast-xml-parser` → single 5.7.1 (no override)
- `bun audit` → 0 vulnerabilities
- `bun run check` → passes
- `bun run test` → 2441 pass, 0 fail

### Watchlist Update

- **fast-xml-parser override** — REMOVABLE (PR #527). AWS SDK v3.1036.0 pins 5.7.1 natively.
- **hono@4.12.14** — still fast-moving; @hono/node-server now at 2.0.0.
- **marked@18.0.2** — major bump absorbed cleanly; nested duplicate eliminated.

## 2026-04-25

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `bun audit`: 1 moderate vulnerability (postcss <8.5.10, GHSA-qx2v-qp2m-jg93, XSS via Unescaped `</style>` in CSS Stringify Output, CVSS 6.1). `gh pr list --label dependencies`: 0 open Dependabot PRs. Storyboard dim #9 (open_vulnerabilities=0) flipped red. |
| **Alternatives** | (1) Patch via root override — immediate, restores dim #9. (2) Wait for sanitize-html upstream to bump postcss — no ETA, leaves vuln open. (3) Pin libformat to a different sanitizer — out-of-scope refactor. |
| **Chosen** | Patch via override (option 1). |
| **Rationale** | Vulnerability is priority 1 per agent profile. sanitize-html@2.17.3 already permits `postcss^8.3.11` semver-wise — but both bun and npm had pinned the nested copy at 8.5.6 from cached resolution. Override at root is the canonical fix. |

### Vulnerability Fix — postcss CVE GHSA-qx2v-qp2m-jg93

**Advisory:** GHSA-qx2v-qp2m-jg93 — PostCSS XSS via Unescaped `</style>` in CSS
Stringify Output. CVSS 6.1 (moderate). Fixed in postcss >=8.5.10.

**Root cause:** `libformat` → `sanitize-html@2.17.3` → `postcss^8.3.11`. The
semver range allowed 8.5.10, but bun's resolver chose 8.5.6 for the nested
copy. npm's resolver did the same. Result: vulnerable nested postcss despite
hoisted top-level postcss being patched.

**Fix:** Added `"postcss": "^8.5.10"` to root `package.json` overrides. Forces
all postcss instances (top-level and nested) to ≥8.5.10. PR #535 opened.

**Investigation note (npm override gotcha):** Initial fix attempts with the
override in place still showed `npm audit` flagging the nested 8.5.6 copy.
Root cause: `npm install --package-lock-only` on top of an existing
bun-resolved `node_modules/` reads the on-disk tree. Until `node_modules`
was rebuilt fresh (`rm -rf node_modules && bun install`), npm kept the stale
nested copy. After the rebuild, both `bun audit` and `npm audit` pass clean.
This is now in "Observations for Teammates" — applies to any future override
work in this monorepo.

**Verification:**
- `bun audit`: 0 vulnerabilities
- `just audit-vulnerabilities` (npm path used by CI): 0 vulnerabilities
- `bun pm ls --all | grep postcss`: single 8.5.10 (no duplicates)
- `bun run check`: passes
- `bun run test`: 2443 pass, 0 fail

**Watchlist update:** `postcss override` added — when sanitize-html bumps its
postcss dep above 8.5.10 natively, the override can be removed (mirrors the
`fast-xml-parser` lifecycle from PR #527).

## 2026-04-26

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `bun audit`: 0 vulnerabilities (postcss patch from PR #535 holds on main). `gh pr list --author app/dependabot`: 0 open. Coverage map: `app-security-products` never audited (only remaining topic; 8/8 stretch). |
| **Alternatives** | (1) Re-audit oldest (`actions-supply-chain`, 26 days). (2) Audit `app-security-products` (never audited, planned per storyboard for April 28). (3) Skip — nothing actionable. |
| **Chosen** | Audit `app-security-products` (option 2, 2 days early vs storyboard plan). Skill: `kata-security-audit`. |
| **Rationale** | Never-audited topics take precedence over oldest-audited per skill protocol § Topic selection. Pulling forward by 2 days completes 8/8 coverage rotation in W17 and clears the only remaining never-audited slot before W18. Clean baseline (no CVEs, no Dependabot) frees the run for deep audit work. |

### app-security-products Audit (2026-04-26) — 8/8 ✅

**Topic**: app-security-products — first audit of this topic, completing the
8/8 coverage rotation (last `never` slot in the map).

### Scope

OWASP Top 10 review across all six products: `basecamp`, `guide`, `landmark`,
`map`, `pathway`, `summit`. Scanned `src/`, `bin/`, `macos/`, `templates/`
under each. Skipped `test/`, `starter/`, `schema/` (data/test fixtures).

Vectors checked: shell injection (`exec`/`spawn`/`execSync` with interpolated
input), path traversal (fs paths from external input), insecure
deserialization (`yaml.load`, `eval`, `Function()`, `vm.runInThisContext`),
CORS misconfiguration, auth/secret handling, weak crypto (md5/sha1 for
security purposes), SSRF, XSS (`innerHTML`/template-literal HTML), SQL
injection, sensitive-data logging, TOCTOU.

### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `npm audit --omit=dev --workspaces` (via `just audit-vulnerabilities`) | 0 vulnerabilities |
| `just audit-secrets` | gitleaks not installed locally (CI enforces) |

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `products/pathway/src/slide-main.js:91-102` — `renderSlide(content)` accepts `string\|HTMLElement`; the `string` branch writes `content` directly to `innerHTML`. All 16 callers pass DOM elements (`*ToDOM` formatters / `lib/render.js` helpers); the string branch is dead. Latent XSS sink: any future caller passing untrusted data as a string would silently introduce DOM injection. | low (defense in depth) | Fixed (PR #539) — narrowed contract to `HTMLElement` only, dropped the string branch, `appendChild` unconditional. |
| 2 | `products/map/supabase/functions/_shared/cors.ts:1-5` — `Access-Control-Allow-Origin: "*"` with `authorization` in `Allow-Headers`. | high | Already tracked in **spec 560** (`supabase-security-hardening`); plan at `plan draft` awaiting human approval. SE Exp 17 (#588) ladder continues — no new spec. |

### Observations (no fix required)

| # | Finding | Severity | Rationale |
| --- | --- | --- | --- |
| 1 | `products/pathway/src/lib/comparison-radar-chart.js:213,239` and `lib/radar.js:221` — tooltip `innerHTML` template literals | info | All variable interpolations wrapped in `escapeHtml(...)`; static `diffText` HTML is locally constructed (no external input). |
| 2 | `products/pathway/src/handout-main.js:439-444` — `innerHTML` for init-error rendering | info | Only `escapeHtml(String(error.message))` interpolated; static surrounding HTML. |
| 3 | `products/pathway/src/formatters/job/dom.js:243` — `container.innerHTML = html` from `markdownToHtml(markdown)` | info | Source markdown derives from local YAML framework data (CLAUDE.md § Domain Concepts). Not user-attacker-controlled. Track as part of spec 560 / future content-source threat model if external framework authoring lands. |
| 4 | `products/basecamp/src/posix-spawn.js:126-193` — `posix_spawn` syscall wrapper with `argv` array | info | Direct `posix_spawn(2)` (no shell). `agent-runner.js:138-143` passes a fixed `spawnArgs` array with `agentName` interpolated as a single argv element — no shell metachar evaluation possible. Safe. |
| 5 | `products/pathway/src/slide-main.js:77-83` — `renderError` template-literal `innerHTML` | info | Title and message both `escapeHtml`'d. Static surrounding HTML. |

### Positive Findings

- No `eval`, `Function()` constructor, `vm.runInThisContext`, or `yaml.load`
  unsafe variants found in `products/`.
- All shell/process invocations use array-form `spawn` / direct `posix_spawn`;
  no string-concat command construction anywhere in `products/`.
- All `fs.read*` / `fs.write*` paths use hardcoded constants or
  `path.resolve` + `homedir()` expansion; no external-input path traversal
  surface.
- `crypto.createHash('sha256')` used for OAuth PKCE; no md5/sha1 for security.
- `fetch()` calls use environment-configured endpoints or hardcoded
  allowlisted URLs; no user-supplied URL construction → no SSRF surface.
- All sensitive-data log call sites checked: no tokens, passwords, or API
  keys logged via `console.log`.
- Job description rendering chain (`formatters/job/dom.js`) uses
  `markdownToHtml`, but markdown source is local YAML — not external input.

### Coverage Map (post-audit)

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-03-31 |
| `npm-dependencies` | 2026-04-19 |
| `credential-leak-prevention` | 2026-04-20 |
| `static-analysis` | 2026-04-21 |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |
| `app-security-products` | **2026-04-26** ✅ |

**Result: 8/8 topics covered ever.** Stretch target met 2 days ahead of
storyboard plan (April 28). Dim #7 audit coverage now ✅ at 8/8.

### Disposition Summary

- **Fixed (1):** PR #539 — `slide-main.js` dead string branch removed.
- **Already spec'd (1):** CORS wildcard → spec 560 (existing).
- **Observations (5):** No action needed; recorded for future audits.

### Verification

- `bun run check`: passes (format + lint clean on the change).
- `bun test products/pathway/test/`: 88 / 88 pass.
- `bun audit`: 0 vulnerabilities (postcss patch from PR #535 holds).
- All 16 `renderSlide` call sites manually verified to pass `HTMLElement`.

