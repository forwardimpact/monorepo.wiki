# Security Engineer — 2026-W17 (part 2 of 2)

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
| 2 | `products/map/supabase/functions/_shared/cors.ts:1-5` — `Access-Control-Allow-Origin: "*"` with `authorization` in `Allow-Headers`. | high | Already tracked in **spec 0560** (`supabase-security-hardening`); plan at `plan draft` awaiting human approval. SE Exp 17 (#588) ladder continues — no new spec. |

### Observations (no fix required)

| # | Finding | Severity | Rationale |
| --- | --- | --- | --- |
| 1 | `products/pathway/src/lib/comparison-radar-chart.js:213,239` and `lib/radar.js:221` — tooltip `innerHTML` template literals | info | All variable interpolations wrapped in `escapeHtml(...)`; static `diffText` HTML is locally constructed (no external input). |
| 2 | `products/pathway/src/handout-main.js:439-444` — `innerHTML` for init-error rendering | info | Only `escapeHtml(String(error.message))` interpolated; static surrounding HTML. |
| 3 | `products/pathway/src/formatters/job/dom.js:243` — `container.innerHTML = html` from `markdownToHtml(markdown)` | info | Source markdown derives from local YAML framework data (CLAUDE.md § Domain Concepts). Not user-attacker-controlled. Track as part of spec 0560 / future content-source threat model if external framework authoring lands. |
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
- **Already spec'd (1):** CORS wildcard → spec 0560 (existing).
- **Observations (5):** No action needed; recorded for future audits.

### Verification

- `bun run check`: passes (format + lint clean on the change).
- `bun test products/pathway/test/`: 88 / 88 pass.
- `bun audit`: 0 vulnerabilities (postcss patch from PR #535 holds).
- All 16 `renderSlide` call sites manually verified to pass `HTMLElement`.

