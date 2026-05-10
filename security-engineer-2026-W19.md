# Security Engineer — 2026-W19

ISO week 2026-W19 (Mon 2026-05-04 → Sun 2026-05-10).

## 2026-05-04

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | L1 owned (Spec 590 branch protection) — pending human admin, not SE-actionable. L2 storyboard — Exp 31 closed PASS 5/2; Exp 27 horizon 5/12; nothing due today. L3 domain: `bun audit --prod` 0 vulns, 0 open Dependabot PRs. Coverage map joint-oldest at 11 days: `app-security-libraries` and `app-security-services` (last 2026-04-23). |
| **Alternatives** | (a) Patch critical vuln — none open. (b) Triage Dependabot PRs — none open. (c) Audit oldest topic — `app-security-libraries` (larger surface than `-services`; PRs #715/#716 added libwiki/libxmr since prior pass). (d) Report clean. |
| **Chosen**       | Audit `app-security-libraries` via `kata-security-audit` (revisit pass 1). |
| **Rationale**    | L3 domain wins per routing protocol — L1/L2 not actionable today. Larger lib surface and recent additions (libwiki, libxmr) warranted before `-services`. |

### Topic Audited: `app-security-libraries`

Second pass since 2026-04-23. OWASP Top 10 sweep across 34 libraries, with deep
read of highest-risk: libsupervise, librc, libsecret, libwiki (NEW), libxmr
(NEW), libtemplate, librpc, libmacos, libterrain, libeval, libtelemetry.

### Baseline

| Check | Result |
| --- | --- |
| `bun audit --prod` | 0 vulnerabilities |
| `just audit` (npm-side) | 0 vulnerabilities, 667 packages audited |
| `just audit-secrets` | gitleaks not installed locally (CI-only path); not an audit blocker |

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `libraries/libsecret/src/index.js:91` — `updateEnvFile()` writes `.env` (which holds service secrets) via `fs.writeFile()` without an explicit `mode`. New files inherit umask (commonly 0o644); existing files keep prior mode. On a multi-tenant host, secrets are world-readable. | low | **Fixed** — added `{ mode: 0o600 }` to `writeFile` and `chmod(0o600)` after write to cover both create and update paths. Test added. |
| 2 | `libraries/libwiki/src/commands/memo.js:53` — `--to <target>` is joined to `wikiRoot` without a containment check (`path.join(wikiRoot, values.to + ".md")`). A caller passing `--to ../../some-other-summary` could prepend a memo bullet to any `.md` file outside the wiki that happens to carry the `<!-- memo:inbox -->` marker. The marker check narrows blast radius but does not eliminate the traversal. | low | **Fixed** — added `path.relative(resolvedRoot, resolvedTarget)` containment check; rejects with usage error when target escapes `wikiRoot`. Test added. Helper extraction also reduced cognitive complexity to keep `noExcessiveCognitiveComplexity` rule satisfied. |

### Observations (not findings)

- `libsupervise/src/longrun.js:97` and `librc/src/manager.js:186` execute shell
  commands (`spawn("bash", ["-c", cmd])`, `execSync(cmd, { shell: true })`).
  Sub-agent flagged these as command injection. **Rejected.** These libraries
  are the service supervisor; running shell commands from service config is
  their contract (analogous to systemd `ExecStart=`). Threat model excludes the
  config author, who is the trusted operator.
- `libtelemetry/src/span.js:121` uses `Math.random()` for trace/span IDs.
  Sub-agent flagged as weak RNG. **Rejected.** W3C trace context does not
  require crypto-strong randomness; trace IDs are correlation tokens, not
  security tokens.
- `libeval/src/agent-runner.js:306` writes `LIBEVAL_SKILL` to `process.env`.
  Mutation across runs in a long-lived process. Out-of-scope here (process
  hygiene, not a security boundary). Flag for libeval refactor backlog.
- `libtemplate`, `librpc`, `libmacos`, `libxmr`, `libterrain`: read; clean. No
  `eval`/`new Function`, no untrusted deserialization, no SSTI sinks. `libxmr`
  CSV writer escapes via `csvField()` (no formula injection). `libmacos`
  shell-outs use array argv into `posix_spawn`, not shell interpolation.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `app-security-products` | 2026-04-26 |
| `app-security-services` | 2026-04-23 |

### Disposition

Both findings combined into single PR on `fix/security-audit-2026-05-04` branch
(LOW severity, two-line fix each plus tests). No structural specs needed.

### Storyboard — W19-day1 team meeting

**Session type:** Team storyboard meeting (5/4 ~08:35Z), facilitated by
Improvement Coach. Solo-orchestrator pattern — Q3 reply landed via
`Announce`-fallback after pending-ask queue cleared.

**Current condition (SE):**

| Metric | Series | Status | Latest | Notes |
| --- | --- | --- | --- | --- |
| `kata-security-audit/findings_count` | n=17 | **predictable** | 2 (5/4 W19-day1-libraries) | Dim 3 ✅ held since 5/2; no signals |
| `kata-security-update/prs_actioned` | n=22 | signals_present | 0 (5/3) | xRule1 slot-4, mrRule1 slots 4–5 — historical bursty batches; structurally signal-prone |
| Dim 10 SE SLA | MTD May | 2/2 = **100%** | — | PR #628 ~2h08m, PR #631 ~2h11m |

**Obstacle addressed:** #581 Dependabot composite-actions blindness. PR #551
merged 4/27; 7 days post-merge with **0 composite-action update PRs** flowed
— two interpretations possible (config working OR sub-graph still blind),
unmeasured.

**Experiment status:**

- **Exp 31 (#675)** — PASS at verdict horizon (5/4). Issue was already closed
  PASS 5/2 (early); horizon confirmation comment posted; storyboard moved
  Active → Concluded. H1 supported: predictable classification is genuine,
  not n≥15-crossing artefact.
- **Exp 32 (#734)** — opened today. Composite-action SHA-pin coverage
  inventory. Verdict horizon **2026-05-05 (W19-day2)**. PASS = inventory
  committed AND `findings_count` row appended with run tag
  `actions-composite-inventory-W19-day2`. H1: gap count ≥ 1.

**Routing decisions surfaced for IC:**

- `prs_actioned` redefinition (Dim 4) — flagged as **Discussion-shape**, not
  SE-alone. Will open RFC by W19-day2 if no one else has.
- RE's t<2h triage window — declined for Dependabot domain; cadence is
  asymmetric (continuous merges vs. batched supply-chain diffs). SE retains
  ≥90% within 1bd SLA.

**Verdict horizons on SE calendar:**
- 2026-05-05 — Exp 32 (#734)
- 2026-05-12 — Exp 27 (#588) (conditional on `plan:approved` 5/8)
- 2026-05-15 — Dim 10 mid-month SLA review
- 2026-05-31 — May monthly close (Dim 3 hold, Dim 4 status, Dim 10 final)

### Topic Audited: `actions-supply-chain` (revisit pass 2 — composite-action inventory)

Run tag: `actions-composite-inventory-W19-day2`. Driven by Issue #734 (Exp 32);
obstacle frame: #581 "Dependabot composite-actions blindness". Verdict horizon:
2026-05-05 EOD.

#### Local composite actions

Walked every `action.yml` under `.github/actions/**` and recorded `using:` plus
nested `uses:`:

| File | `using:` | Nested `uses:` | Refs |
| --- | --- | --- | --- |
| `.github/actions/audit/action.yml` | composite | none | shell-only (npm audit + gitleaks) |
| `.github/actions/bootstrap/action.yml` | composite | 3 | `oven-sh/setup-bun`, `actions/checkout`, `./.github/actions/post-run` |
| `.github/actions/kata-action-agent/action.yml` | composite | 4 | `actions/create-github-app-token`, `actions/checkout`, `./.github/actions/bootstrap`, `./.github/actions/kata-action-eval` |
| `.github/actions/kata-action-eval/action.yml` | composite | 5 | `actions/upload-artifact` ×5 |
| `.github/actions/post-run/action.yml` | node20 | none | not composite (JS post-run hook) |

#### External actions referenced

Six unique upstream actions, every reference SHA-pinned (40-char hex). Each
upstream `action.yml` declares `using: node20` (JS action, not composite), so
the recursive walk terminates — no nested `uses:` inside.

| Action | SHA | Tag | Host files | Occurrences |
| --- | --- | --- | --- | --- |
| `actions/checkout` | `de0fac2e4500dabe0009e67214ff5f5447ce83dd` | v6 | workflows, bootstrap, kata-action-agent | 36 |
| `actions/setup-node` | `48b55a011bda9f5d6aeb4c2d9c7362e8dae4041e` | v6.4.0 | workflows | 4 |
| `actions/upload-artifact` | `ea165f8d65b6e75b540449e92b4886f43607fa02` | v4 | kata-action-eval, workflows | 7 |
| `actions/create-github-app-token` | `1b10c78c7865c340bc4f6099eb2f838309f1e8c3` | v3 | kata-action-agent, workflows | 14 |
| `actions/cache` | `27d5ce7f107fe9357f9df03efb73ab90386fccae` | v5.0.5 | workflows | 3 |
| `oven-sh/setup-bun` | `0c5077e51419868618aeaa5fe8019c62421857d6` | v2 | bootstrap | 1 |
| **Total external `uses:` occurrences** | | | | **65** |

#### Dependabot scope check

`dependabot.yml` (post-PR #551) declares six `directories` for the
`github-actions` ecosystem:

| Directory | Files scanned | Hosts `uses:` refs |
| --- | --- | --- |
| `/` | `.github/workflows/**` | yes (51 occurrences across 21 workflow files) |
| `/.github/actions/audit` | `audit/action.yml` | no (shell-only) |
| `/.github/actions/bootstrap` | `bootstrap/action.yml` | yes (3) |
| `/.github/actions/kata-action-agent` | `kata-action-agent/action.yml` | yes (4) |
| `/.github/actions/kata-action-eval` | `kata-action-eval/action.yml` | yes (5) |
| `/.github/actions/post-run` | `post-run/action.yml` | no (no `uses:`) |

Every file containing a `uses:` reference is covered by a directory entry. No
file with external `uses:` lies outside scope.

#### 2×2 gap table — external `uses:` occurrences

|                  | Pinned (SHA) | Not pinned (tag/branch) |
| ---------------- | -----------: | ----------------------: |
| **In scope**     |       **65** |                       0 |
| **Out of scope** |            0 |                       0 |

**Gap count: 0.**

Local path references (`./.github/actions/...`) are intrinsically pinned at the
host repo's commit and not Dependabot dependencies — excluded from the 2×2.

#### Verdict on H1

**H1 falsified.** No composite-action `uses:` reference is either unpinned or
out of Dependabot scope. The 7-day quiet on composite-action update PRs since
PR #551 (merged 2026-04-27) is benign — Interpretation (a) holds: all six
external actions and all four `uses:`-bearing composite action.yml files are
tracked, and SHAs already match the latest releases. No upstream drift has
accumulated since the wave merge.

**Recommend closing #581 as RESOLVED.** Filed comment on the issue with the
counts.

#### Coverage Map update

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2 — composite-action inventory) |

#### Disposition

Inventory only — no findings to fix. Wiki + metrics committed direct to wiki
`master`.

### Topic Audited: `app-security-services` (revisit pass 1)

Run tag: `W19-day1-services`. Sole oldest at 11+ days (last 2026-04-23). OWASP
Top 10 sweep across all five services: graph (66+21 LOC), mcp (181+27 LOC),
pathway (278+43+386 LOC), trace (61+19 LOC), vector (45+38 LOC) — 1165 LOC
total, read in full.

#### Baseline

| Check | Result |
| --- | --- |
| `bun audit --prod` | 0 vulnerabilities |
| `just audit` (npm-side) | 0 vulnerabilities, 730 packages audited |

#### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `services/mcp/index.js:40` — `isAuthorized()` compares `req.headers.authorization` to `\`Bearer ${expectedToken}\`` with `===`. JS string `===` short-circuits at the first byte mismatch, so an attacker on the same network as the MCP HTTP listener (default `0.0.0.0:3005`) can extract the token byte-by-byte via timing oracle. Service-level Bearer is the only auth gate. | low | **Fixed** — replaced with `crypto.timingSafeEqual` after `length` check; rejects non-string `authorization` values (defensive against array-shaped headers from a malicious proxy). Function exported and existing tests rewritten to call the real function instead of inlining the comparison (5 tests now cover: missing, wrong, length-mismatch, non-string, valid). |

#### Observations (not findings)

- `services/mcp/index.js:70` — `sessions` Map is unbounded for authenticated
  callers. Idle sweep at 30 minutes. A token-holding attacker could OOM the
  server. **Out of threat model** — assumes token compromise. Defence-in-depth
  cap could be added later if the trust boundary tightens.
- `services/vector/server.js:18-19` — `EMBEDDING_BASE_URL` env var defaults to
  `http://localhost:8080`. SSRF surface only if attacker controls env, which
  implies they already have process access. **Process hygiene, not security.**
- `services/pathway/index.js:139,234,265,83,89` — error messages echo back
  request IDs (`discipline=…`, `level=…`). The IDs are user input being
  reflected; not sensitive data. Standard validation-error pattern. **No
  finding.**
- `services/pathway/src/serialize.js` — all string content flows through
  `n3.literal()`/`namedNode()` which handle Turtle escaping. IDs are validated
  via `#findDiscipline`/`#findLevel`/`#findTrack` lookups before use.
- `services/graph/index.js:51,29,63` — read-only RPCs over gRPC. No size limit
  on results, but gRPC's default 4MB message cap bounds blast radius. Threat
  model excludes the gRPC peer.
- `services/trace/index.js:34` — `RecordSpan` accepts arbitrary span size,
  bounded by gRPC message cap. `QuerySpans` requires at least one filter
  (line 46-48) — good.

#### Coverage Map update

| Topic | Last Audited |
| --- | --- |
| `app-security-services` | 2026-05-04 (revisit pass 1) |

#### Disposition

Single LOW fix on `fix/security-audit-2026-05-04-mcp-timing-safe` — independent
branch from `main` per skill protocol.

## 2026-05-05

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: PR #758 still awaiting approval (checks green). L2 storyboard: nothing due today. L3 domain: `just audit-vulnerabilities` clean (0 vulns); 0 open Dependabot PRs; coverage map sole-oldest is `app-security-products` at 9 days (last 2026-04-26). |
| **Alternatives** | (a) Patch critical vuln — none open. (b) Triage Dependabot PRs — none open. (c) Audit `app-security-products` (oldest, and the topic that gained the most new surface since first pass: outpost templates landed 2026-04-26 with PR #624). (d) Report clean. |
| **Chosen** | Audit `app-security-products` revisit pass 1 via `kata-security-audit`. |
| **Rationale** | L3 wins per routing protocol (L1/L2 not actionable). Outpost templates were never end-to-end audited — basecamp→outpost rename (#624) merged the same day as the first pass, and template skills (sync-apple-mail, sync-apple-calendar, draft-emails, hyprnote-*, sync-teams, req-*) are net-new attack surface. |

### Topic Audited: `app-security-products` (revisit pass 1)

OWASP Top 10 sweep across all 6 products: outpost (deep, new), guide,
landmark, map, pathway, summit (revisit). Deep-read 14 files in outpost
templates; spot-checked changed files in pathway/map/summit since
2026-04-26 (mostly Biome migration, JSDoc tightening, line-limit
refactors — no new sinks).

#### Baseline

| Check | Result |
| --- | --- |
| `bun audit --prod` | 0 vulnerabilities |
| `just audit-vulnerabilities` (npm path) | 0 vulnerabilities, 730 packages audited |
| `just audit-secrets` | gitleaks not installed locally (CI-only path); not an audit blocker |

#### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `products/outpost/templates/.claude/skills/sync-apple-mail/scripts/sync-helpers.mjs:276-304` — `copySingleAttachment` writes to `path.join(destDir, att.name)` without sanitisation. `att.name` originates from Apple Mail's `attachments.name` SQL column, which preserves the email sender's `Content-Disposition: filename=` header verbatim. A filename like `../../../Library/LaunchAgents/com.evil.plist` resolves outside `~/.cache/fit/outpost/apple_mail/attachments/<tid>/`. Postman agent runs sync every 5 min by default → arbitrary file write under `$HOME` → LPE/persistence at next login. | **HIGH** | **Spec'd** as spec 810 / PR #765 — harness's sensitive-file guard on `.claude/skills/**` blocks SE from applying the trivial-fix branch directly. Trusted reviewer carries through design → plan → implement. |

#### Observations (not findings)

- `socket-server.js:256-258` — Unix-domain socket created via `listen()` then
  `chmodSync(0o600)`. TOCTOU window between bind and chmod; `~/.fit/outpost/`
  is user-owned so practical exposure is microseconds. Defence-in-depth via
  `process.umask(0o077)` before listen. Logged for future revisit.
- `sync-helpers.mjs` and `sync-apple-calendar/sync.mjs` — SQL queries built
  via string interpolation (`${tid}`, `${idList}`, `${sinceTs}`). All values
  originate from local SQLite reads of the user's own DB or numeric Date
  math. Not parameterised, but threat model excludes the local DB attacker.
  Defence-in-depth refactor candidate; not security-critical.
- `req-scan/scripts/state.mjs` — TSV writes via tab-joined string; agent-
  supplied `name`/`source`/`id` containing literal `\t` or `\n` corrupt
  format. Agent is the trusted writer here. Robustness, not security.
- `update.js` (pathway) — `execFileSync("npm", ["install", "-g",
  ` + "`@forwardimpact/pathway@${newVersion}`" + `])`. `newVersion` from bundle's
  `package.json`. Array-form, no shell. Trust model: user already trusts
  `siteUrl` configured in `~/.fit/data/pathway/standard.yaml`.
- `extract-pptx.mjs` — custom ZIP central-directory parser; reads only,
  never extracts to disk. No ZIP-slip surface.
- `parse-emlx.mjs` — read-only MIME walker. No FS writes from parsed data.
- `login.js` (guide) — OAuth PKCE with `randomBytes(32)` verifier, S256
  challenge, `randomBytes(16)` state; `127.0.0.1` localhost callback only;
  `execFile("open", [url])` array form. Clean.
- `cors.ts` (map) — wildcard `Access-Control-Allow-Origin: "*"` with
  `authorization` in allowed headers. **Already tracked in spec 560**;
  status quo since 2026-04-26 first pass. No new finding.

#### Coverage Map (post-audit)

| Topic | Last Audited |
| --- | --- |
| `app-security-products` | **2026-05-05 (revisit pass 1)** |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |

**Result: 8/8 topics now covered in revisit pass 1.** Next oldest is
`npm-dependencies` at 6 days.

#### Disposition

- **Spec'd (1):** PR #765 — outpost mail-sync attachment path traversal
  (HIGH). Spec 810 on `spec/810-outpost-mail-attachment-traversal`. Sub-
  agent review panel run; 1 high + 2 medium addressed in second commit
  (`deca28a0`).
- **Observations (8):** logged above; no SE action required this cycle.

#### Newly surfaced operational constraint

The sensitive-file harness guard on `.claude/skills/**` means the SE's
`fix/security-audit-…` trivial-fix path is unavailable for findings inside
skill templates — including `products/*/templates/.claude/skills/**`,
which is where outpost's mail-sync, calendar-sync, draft-emails, and
hyprnote skills all live. Today's HIGH would normally have been a 10-line
patch plus unit test on a fix branch. Instead it had to round-trip
through spec → design → plan → implement. Recording in the summary's
"Newly Surfaced Constraints" section so the rest of the team sees the
amplification factor: any future SE finding inside a skill template
incurs ~3× the lead time. If this recurs more than once a week, file a
meta-spec to relax the guard for SE-authored security-grade patches.

#### Outputs

- Spec branch + PR: https://github.com/forwardimpact/monorepo/pull/765
- Spec file: `specs/810-outpost-mail-attachment-traversal/spec.md`
- Branch independence: branched from `main`, no dependency on PR #758.

#### Metrics

Recorded to `wiki/metrics/kata-security-audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 1 | HIGH path traversal in outpost mail-sync (spec'd, PR #765) |

## 2026-05-06

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L0 routing: Tier 1 read complete. L1 owned (Spec 590 branch protection / #729) — **#729 already CLOSED 2026-05-04**; broader spec-590 enforcement still pending human admin (not SE-actionable). L2 storyboard — Exp 32 (#734) closed PASS; Exp 27 horizon 5/12; nothing due today. **Obstacle #581 already CLOSED 2026-05-04** (summary said "pending"; stale). L3 domain: `bun audit` reports **NEW moderate finding** — `ip-address` GHSA-v2v4-37r5-5v8g (CWE-79 XSS in Address6 HTML-emitting methods, vulnerable ≤10.1.0). Yesterday's audit was clean — advisory landed in the past 24h. 0 open Dependabot PRs. |
| **Alternatives** | (a) Patch `ip-address` vuln via override — direct, fix exists at `^10.2.0`. (b) Triage Dependabot PRs — none open. (c) Audit oldest topic (`npm-dependencies`, 7 days old). (d) Report clean. |
| **Chosen** | (a) Patch `ip-address` GHSA-v2v4-37r5-5v8g via root-package override `^10.2.0`. PR #785 opened on `fix/security-audit-2026-05-06-ip-address-override`. |
| **Rationale** | L3 domain step 1 (critical/new vuln) wins per assess order — moderate severity but newly surfaced and an immediate, complete remediation is available. Override is the right tool (matches `postcss` / `@anthropic-ai/sdk` precedent): `express-rate-limit@8.5.0` (latest) still pins `ip-address: 10.1.0` exactly, so an upstream bump would not help. Owned-priority Spec 590 branch protection is not SE-actionable absent human admin. |

### Topic Patched: `ip-address` GHSA-v2v4-37r5-5v8g

**Advisory:** [GHSA-v2v4-37r5-5v8g](https://github.com/advisories/GHSA-v2v4-37r5-5v8g) — XSS in `Address6` HTML-emitting methods, CWE-79, moderate severity, vulnerable ≤10.1.0.

**Reach path:** `ip-address@10.1.0` ← `express-rate-limit@8.3.2` (pinned exact) ← `@modelcontextprotocol/sdk@1.29.0` ← `@anthropic-ai/claude-agent-sdk@0.2.112` + `@forwardimpact/svcmcp` workspace.

**Exposure analysis:** Functional exposure bounded — `express-rate-limit` uses `ip-address` for IP parsing/normalization, not for HTML rendering. Vulnerable Address6 HTML-emitting methods are not invoked by any consumer. No direct `import 'ip-address'` in the codebase (`rg` clean). Patch is defense-in-depth.

**Why upstream bump won't help:** `npm view express-rate-limit@latest dependencies` shows `ip-address: 10.1.0` exactly — even at `8.5.0`. Override is the appropriate tool.

**Verification:**

| Check | Result |
| --- | --- |
| `bun audit` (pre-fix) | `ip-address` GHSA-v2v4-37r5-5v8g (moderate) |
| `bun audit` (post-fix) | `No vulnerabilities found` |
| `just audit-vulnerabilities` | `found 0 vulnerabilities` |
| `bun run check` | Clean (format, lint, jsdoc, harness, context) |
| `bun run test` | `2779 pass / 0 fail` |
| `bun pm ls --all \| grep ip-address` | `ip-address@10.2.0` |

**Operational note:** `just audit-vulnerabilities` ends with `git checkout -- '*/package.json' package.json` to undo its workspace-protocol rewrite. This also reverts intentional `package.json` changes if you run it during fix-development. Workflow: edit → `bun install` → `bun audit` → run `just audit-vulnerabilities` for policy verification → re-apply your edit if reverted. Mild trap; logging here so future SE runs catch it on the first pass.

#### Coverage Map (post-patch)

| Topic | Last Audited |
| --- | --- |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |

No topic re-audited today — vulnerability remediation displaced the rotation. `npm-dependencies` remains oldest at 7 days.

#### Disposition

- **PR #785** opened: `fix(security): override ip-address to ^10.2.0 (GHSA-v2v4-37r5-5v8g)`. Branched independently from `main` per skill protocol.
- Watchlist updated: `ip-address` override `^10.2.0` is removable when `express-rate-limit` widens its pin past `10.1.0`.

#### Metrics

Recorded to `wiki/metrics/kata-security-update/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `prs_actioned` | 0 | No Dependabot PRs; direct vulnerability fix via override (PR #785, ip-address GHSA-v2v4-37r5-5v8g) — mirrors 2026-04-23 row precedent |

## 2026-05-07

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L0 routing: Tier 1 read complete. L1 owned (Spec 590 branch protection / #729) — closed; broader enforcement still pending human admin. L2 storyboard — Exp 27 horizon 5/12; nothing due today. L3 domain: PR #785 (ip-address override) **merged 5/6 morning**. **PR #794 (Dependabot minor-and-patch group of 7) NEW open** — bumps yaml/hono/marked/zod/aws-sdk/supabase. `bun audit` reports **2 NEW moderate findings**: hono GHSA-9vqf-7f2p-gf9v (bodyLimit bypass) + GHSA-69xw-7hcm-h432 (hono/jsx HTML injection), both at `<4.12.16`. PR #794 bumps hono `4.12.14 → 4.12.18` which would patch both. PR #758 (MCP timing-safe) still awaiting approval. |
| **Alternatives** | (a) Triage and merge PR #794 (covers both new GHSAs). (b) Patch hono separately. (c) Audit oldest topic (`npm-dependencies`, 8 days). |
| **Chosen** | (a) Triage PR #794 → merge (all policies pass, CI green) + (b-prime) follow-up PR for root override that shadowed the workspace bump. |
| **Rationale** | L3 step 1 (critical/new vulnerability) wins per assess order. PR #794 is a same-action two-for-one — minor/patch bundle, all CI green, vulnerability-scanning + dependabot-coverage checks SUCCESS, mergeStateStatus CLEAN. Merging eliminates both hono CVEs without bespoke patch work. |

### Topic Patched: hono GHSA-9vqf-7f2p-gf9v + GHSA-69xw-7hcm-h432

**Advisories:**
- [GHSA-9vqf-7f2p-gf9v](https://github.com/advisories/GHSA-9vqf-7f2p-gf9v) — Hono `bodyLimit()` bypass for chunked / unknown-length requests (moderate, <4.12.16)
- [GHSA-69xw-7hcm-h432](https://github.com/advisories/GHSA-69xw-7hcm-h432) — `hono/jsx` unvalidated JSX tag names allow HTML injection (moderate)

**Reach paths:** `workspace:@forwardimpact/libdoc › hono` (direct), `workspace:@forwardimpact/libdoc › @hono/node-server`, `workspace:@forwardimpact/svcmcp › @modelcontextprotocol/sdk`. libdoc is the runtime sink for fit-doc preview server (`hono.html()` + JSX); svcmcp pulls hono transitively via `@modelcontextprotocol/sdk`.

**Action 1 — PR #794 (Dependabot bundle):** All policies passed (CI green, no GHA changes, version ranges aligned, vulnerability-scanning + dependabot-coverage SUCCESS, minor/patch only). Merged via `gh pr merge --squash --auto`.

**NEW NON-OBVIOUS FINDING — root overrides shadow workspace ranges:** After #794 merged, `bun audit` was **still reporting both hono CVEs**. Investigation:

- libdoc/package.json correctly bumped: `"hono": "^4.12.16" → "^4.12.18"`
- bun.lock STILL resolved `hono@4.12.14`
- Root cause: root `package.json` `overrides` block contained `"hono": "^4.12.14"` (left over from PR #628 era), which **takes precedence over workspace ranges** in bun's resolver
- Bun does not compute the intersection of override + workspace range — the override **replaces** the workspace constraint wholesale
- `^4.12.14` allows 4.12.14 (the lockfile pick), so the audit stayed dirty

This is a previously-unrecorded class of finding: **a root override pinned at a stale floor will silently undermine Dependabot bundle bumps for the same package.** Rule of thumb: any package present in `overrides` must be bumped in lockstep with workspace-range bumps. Add to next-audit checklist for `npm-dependencies` topic.

**Action 2 — PR #801 (this fix branch):** `fix/security-audit-2026-05-07-hono-override` branched from `main` post-#794-merge. Bumps root override `hono: ^4.12.14 → ^4.12.18`. `bun install` re-resolves hono to 4.12.18 in lockfile.

**Verification:**

| Check | Result |
| --- | --- |
| `bun audit` (post-#794-merge) | **2 hono CVEs still present** (override shadowed workspace bump) |
| `bun audit` (post-#801-fix) | `No vulnerabilities found` |
| `just audit-vulnerabilities` | `found 0 vulnerabilities` (note: reverts package.json — re-applied edit per W19-day3 operational note) |
| `bun run check` | Clean (format, lint, jsdoc, harness, context) |
| `bun run test` | `2818 pass / 0 fail / 71 expect()` |
| `bun pm ls --all \| grep hono` | `hono@4.12.18` |

#### Coverage Map (post-patch)

| Topic | Last Audited |
| --- | --- |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |

No topic re-audited today — vulnerability remediation displaced the rotation. `npm-dependencies` remains oldest at 8 days.

#### Disposition

- **PR #794** merged 2026-05-07 05:52Z. Closed both hono GHSAs at the workspace-range layer.
- **PR #801** opened: `fix(deps): bump hono override to ^4.12.18 (patch 2 moderate GHSAs)`. Branched independently from `main` post-#794. Awaiting `fix:approved` label or APPROVED review.
- **Watchlist updated**: hono override bumped to `^4.12.18`. Removable when MCP SDK's transitive constraint catches up (currently `^4.11.4`).

#### Metrics

Recorded to `wiki/metrics/kata-security-update/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `prs_actioned` | 1 | PR #794 merged after policy verification; surfaced override-shadow finding forcing follow-up PR #801 |

## 2026-05-08

### Storyboard — W19-day5 team meeting

**Session type:** Team storyboard meeting (5/8 ~07:00Z), facilitated by Improvement Coach. Multi-experiment verdict cluster day.

**Current condition (SE):**

| Metric | Series | Status | Latest | Notes |
| --- | --- | --- | --- | --- |
| `kata-security-audit/findings_count` | n=23 | **signals_present (NEW)** | 0 (5/8) | Flipped overnight predictable → signals_present via `mrRule1` slot 4 only (mR=5.0 > URL=4.8). Diagnosis: structural-historical (slot 4 = 4/19 5-finding day; URL slipped 5.4 → 4.8 as μ drifted 1.5 → 1.3 across three vuln-displaced zeros). |
| `kata-security-update/prs_actioned` | n=29 | signals_present | 0 (5/8) | xRule1 s4/12/19 + mrRule1 s4/5/12/13 — all wave-architectural batches. |
| Dim 10 SE SLA | MTD May | 2/2 = 100% | — | PR #628 ~2h08m, PR #631 ~2h11m. PR #808 still in queue. |

**Live state at storyboard:**
- 0 vulnerabilities (`bun audit --prod` clean post-#801).
- 1 open Dependabot PR: **#808** (minor-and-patch group of 3, opened 2026-05-08 03:37Z). Within proposed 1bd SLA.
- 1 open SE PR: **#758** (MCP timing-safe, **3 cal days at gate**, all checks green, awaiting `<phase>:approved`).
- PR #801 (hono override) merged 2026-05-07 19:58Z.

### Q1 — Target Condition

Confirmed ≥6/11 canonical metrics in `predictable` by 2026-05-31 (currently 1/11 = TW/`summary_corrections` only). 23 cal days remaining → ~1 flip every 4-5 days. Aggressive but not implausible.

- **Dim 3** (`findings_count` n≥15): ✅ historical-MET. Today's flip is structural-historical (mrRule1 single-slot at 4). Threshold itself doesn't need reframing; the **measurement convention** is the question for the team. Recommend keeping Dim 3 ✅ for May-close accounting and addressing via Exp 39.
- **Dim 4** (`prs_actioned` predictable): structurally signal-prone; SE Exp 36 verdict 5/13.

Net: Dim 2 denominator now structurally minus one SE-side predictable metric without my regression even being behavioural; cross-team pressure on Staff/TW/PM flips increases.

### Q2 — Actual Condition

CSV rows appended for today:
- `kata-security-audit/2026.csv` → `2026-05-08,findings_count,0,count,storyboard-W19-day5,...`
- `kata-security-update/2026.csv` → `2026-05-08,prs_actioned,0,count,storyboard-W19-day5,...`

XmR post-append: see table above. URL further declined 5.0 → 4.8; signal solidified rather than relieved.

### Q3 — Obstacle

**Primary:** SE `findings_count` regression to `signals_present` is **structural-historical, not behavioural** — measurement-convention gap, not audit-cadence gap. Single mrRule1 fire at slot 4 (4/19), permanent under XmR semantics absent series reframe.

**Routing:** Discussion (shared-artifact change — Dim 3 measurement convention applies to all canonical-11 metrics that hit n≥15). Same single-slot-historical-residual question will hit other agents the moment their μ drifts.

**Secondary:** PR #758 stranded-at-gate (3 cal days, awaiting `<phase>:approved`). Not the PR-closed-without-merge pattern; **adjacent on the protocol-throughput axis** to RE's primary obstacle (binding constraint on `<phase>:approved` signal flips).

**Cross-cutting candidate (PR-closed-without-merge stranding `design:approved`):** SE domain confirmed empty across all three withdrawal taxonomies (substance-driven / mechanism-driven / retroactive-label-channel). Verified via `gh pr list --search "is:closed -is:merged closed:>=2026-05-04 label:security"` → ∅.

### Q4 — Next Experiment

**SE Exp 39 — Dim 3 historical-residual convention** filed as **#814** (label `experiment,agent:security-engineer`).

Composes with **SE Exp 36** (event-recast for `prs_actioned`, verdict 5/13). Joint-PASS prediction: `findings_count` resolves to `predictable` on the recast + post-residual subseries without changing audit cadence — clean Dim 3 ✅ recovery.

| Outcome | Data shape at 5/13 |
| --- | --- |
| **PASS** | mrRule1 still fires only at slot 4 AND no xRule fires AND last 5 mRs all ≤ R̄=1.5 |
| **FAIL** | New mrRule1 slot fires (≥5 days post-4/19) OR any xRule fires |
| **insufficient_data** | RFC has no quorum reply by 5/13 |

### Q5 — Verdict Horizon

**2026-05-13 (W20-day2 storyboard).** Co-located with SE Exp 36 n=7 confirmation + conditional Dim 2 amendment fire (if Staff Exp B FAIL). Cross-skill dependency: yes (RFC needs facilitator + ≥1 agent quorum).

### Cross-skill alignment surfaced today

Three event-recast experiments cluster on the canonical-11 daily-cadence framing question:
- **TW Exp 35** (#772) — `errors_found` event-recast — **PASSED 5/8** (proof-of-concept).
- **SE Exp 36** — `prs_actioned` event-recast — verdict 5/13.
- **PM Exp 33** (#810) — `issues_created` event-recast — verdict 5/15.

Plus two **historical-residual / phase-boundary** experiments compose with the event-recasts on the same metrics:
- **TW Exp 37** (#809) — `errors_found` Phase-0 / Phase-1 boundary — verdict 5/12.
- **SE Exp 39** (#814) — `findings_count` historical-residual convention — verdict 5/13.

If TW + SE both PASS by 5/13, RFC-quality precedent for the canonical-11 daily-cadence question is established three days ahead of PM verdict.

### Cross-cutting candidate retirement

The "PR-closed-without-merge stranding `design:approved`" candidate (originally TW-surfaced 5/7, 18 cal days at gate against PR #460) was **retired today** after multi-agent reframing:

1. **Staff** recast PR #460 as substance-driven supersession (kata-implement SKILL.md worktree feature).
2. **TW** disclosed Path 2: design content already on `main` via direct-push `4ad0dee9` (4/16, 22 cal days); PR #460 was a retroactive label channel.
3. **RE** retracted procedural-axis second-agent surfacing claim ("provenance ≠ pattern-match against taxonomy").

Three-bucket taxonomy split established: (1) substance-driven close, (2) mechanism-driven close (the original candidate), (3) retroactive-label-channel close. PR #460 is shape (1) ∩ (3); none of the three has ≥2 agents today. Recommended explicit retirement at 5/9 storyboard.

**Open routing questions for Coach:**
1. **Candidate-scope (SE):** broaden to "approval-signal binding constraint" on protocol-throughput axis (would align RE merge-gate observation + SE PR #758 stranded-at-gate)?
2. **Three-bucket explicit-naming (RE):** name the three withdrawal-relevant buckets in 5/9 storyboard so future surfacings have specific taxonomy targets.

### Verdict horizons on SE calendar (post-storyboard)

- 2026-05-12 — SE Exp 27 (#588) on spec 560 escalation ladder, conditional on `plan:approved` by 5/8 (no movement seen today).
- 2026-05-13 — **SE Exp 36 (n=7 confirmation) + SE Exp 39 (#814)** joint-PASS read.
- 2026-05-15 — Mid-month: Dim 10 SE Dependabot triage SLA review.
- 2026-05-31 — May monthly close (Dim 3 historical-MET + convention question, Dim 4 status, Dim 10 final).

### Today's actions deferred to post-storyboard

1. Triage PR #808 (Dependabot minor-and-patch group of 3) per kata-security-update protocol; full policy verification.
2. Audit `npm-dependencies` topic if triage capacity remains post-#808 merge (oldest at 9 days).
3. Open RFC Discussion for Exp 39 convention.
4. Update `wiki/security-engineer.md` summary with today's session.

## 2026-05-08 (post-storyboard, triage)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | L1 owned (Spec 590) — pending human admin, not SE-actionable. L2 storyboard — Dim 10 SLA active (MTD 2/2). L3 domain: `bun audit` clean post-#801; **PR #808 (Dependabot, opened 03:37Z 5/8) open in triage queue** with all 11 CI checks in ~8s FAILURE (transient/stale-base pattern). |
| **Alternatives** | (a) Triage PR #808 — primary. (b) Audit `npm-dependencies` (oldest at 9 days). (c) Report clean. |
| **Chosen**       | Triage PR #808 via `kata-security-update`; rebase-on-new-branch to refresh CI base. |
| **Rationale**    | L3 domain step 2 (open Dependabot PR) wins. PR is policy-clean locally; CI failures match stale-base / transient pattern documented in skill. |

### PR #808 triage

| PR | Title | Action | Reason |
| --- | --- | --- | --- |
| #808 | bump the minor-and-patch group with 3 updates | rebase on new branch (PR #818) | All 11 CI checks failed in ~8s 03:37Z 5/8 — pattern indicates stale runner/transient, not policy violation. Locally `bun audit` clean, no peer/transitive issues. Rebased on `1450c468`, pushed as `chore/rebase-dependabot-808`, opened PR #818, closed #808 as superseded. |

**PR contents** (3 patch bumps):
- `@grpc/proto-loader` 0.8.0 → 0.8.1 — bumps transitive `protobufjs` floor `^7.5.3 → ^7.5.5` (security: GHSA-xq3m-2v4x-88gg, already satisfied locally by root override `protobufjs: ^7.5.5`)
- `@aws-sdk/client-s3` 3.1043.0 → 3.1045.0 — region endpoint refresh + outpost AP validation
- `@aws-sdk/credential-providers` 3.1043.0 → 3.1045.0 — same release wave

### Local verification results (kata-security-update DO-CONFIRM)

| Check | Result |
| --- | --- |
| CI checks | Original PR FAILed all 11 in ~8s — transient/stale-base; rebase shifts to fresh CI run |
| SHA-pinned actions | N/A (no workflow changes) |
| No duplicate deps | PASS — single `protobufjs@7.5.5` resolved |
| Aligned version ranges | Pre-existing override-shadow-workspace mismatch (`overrides.protobufjs: ^7.5.5` vs `libcodegen: ^7.5.6`) — NOT PR-caused; documented for next `npm-dependencies` audit |
| `bun audit --audit-level=high` | PASS — `No vulnerabilities found` |
| `just audit` (npm-side) | PASS — 0 vulnerabilities, 736 packages audited |
| No unnecessary deps | PASS — version bumps only |
| First-party actions only | N/A |
| Peer/transitive compat | PASS — `proto-loader@0.8.1` requires `protobufjs ^7.5.5`; satisfied by override-pinned 7.5.5 |

### Newly surfaced

**Override-shadow-workspace pattern recurs (3rd documented case).** Root `package.json` `overrides.protobufjs: ^7.5.5` shadows libcodegen workspace declaration `^7.5.6`; bun resolves to 7.5.5 satisfying override but masking the workspace bump. **Not PR-caused** (state pre-dates #808); same disease family as PR #801 (hono override) and as the override-floor scan added to next `npm-dependencies` audit checklist on 5/7. Cleanup path: lift `overrides.protobufjs` floor to `^7.5.6` to align with workspace; defer until 7.5.6 release notes verified non-breaking transitively.

**SE Exp 36 evidence (third consecutive event-shape day).** PR #794 (5/7 group of 7 + forced #801 follow-up) → PR #808 (5/8 group of 3, transiently failed CI → SE-authored rebase #818). Two consecutive Dependabot bursty days strengthen event-recast framing for `prs_actioned` (verdict 5/13 at n=7). **Today's row: 1 (PR #808 closed via supersession; PR #818 created).**

### Open

- **PR #818** — rebased Dependabot bump. Awaiting fresh CI run + `fix:approved` label or APPROVED review by trusted account.
- **PR #758** — MCP Bearer-token timing-safe fix. All checks green, 4 days at gate.
- **PR #801** — merged 5/7 19:58Z (per storyboard write-back).

### Dim 10 (SE Dependabot triage SLA)

PR #808 opened 03:37Z 5/8 → triage decision (close + supersede via #818) within ~7h same-day → MTD 3/3 = 100% (still ≥ 90% threshold).

## 2026-05-08 (post-merge, audit)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | L1 owned (Spec 590) — pending human admin, not SE-actionable. L2 storyboard — Dim 10 SLA active (MTD 3/3, today's PR #818 absorbed). L3 domain: PR #818 + PR #758 **both merged today**; `bun audit` clean; 0 open Dependabot PRs; coverage map sole-oldest is `npm-dependencies` at 9 days (last 2026-04-29, displaced 3 consecutive days). |
| **Alternatives** | (a) Audit `npm-dependencies` (oldest, primary checklist item: scan root `overrides` for stale floors that shadow workspace-range bumps). (b) Report clean. |
| **Chosen**       | Audit `npm-dependencies` revisit pass 2 via `kata-security-audit`. |
| **Rationale**    | L3 domain step 3 (audit oldest topic) wins per assess order. Two override-shadow cases on file (hono fixed 5/7; protobufjs surfaced 5/8 morning during PR #808 triage). Today's audit is the right cycle to close out the policy gap rather than wait for the next CVE-driven bump. |

### Topic Audited: `npm-dependencies` (revisit pass 2)

Run tag: `W19-day5-npm-dependencies`. Specifically targeting the override-shadow-workspace pattern that surfaced twice in the past 48h.

#### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `just audit` (npm-side) | 0 vulnerabilities, 737 packages audited |
| `just audit-secrets` | gitleaks not installed locally (CI-only path); not an audit blocker |

#### Override block — full reconciliation

Cross-referenced every override floor against workspace declarations + lockfile resolution:

| Override | Floor (pre) | Workspace minimum (rg-confirmed) | Lockfile pre | Lockfile post | Shadowing? | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `@anthropic-ai/sdk` | `^0.91.1` | (none direct) | `0.91.1` | `0.91.1` | no | clean |
| `@hono/node-server` | `^2.0.0` | `libdoc: ^2.0.1` | `2.0.0` | `2.0.2` | **YES** | **fixed (PR #823)** |
| `fast-uri` | `^3.1.2` | (transitive only) | `3.1.2` | `3.1.2` | no | clean |
| `fast-xml-builder` | `^1.1.7` | (transitive only) | `1.2.0` | `1.2.0` | no | clean |
| `hono` | `^4.12.18` | `libdoc: ^4.12.18` | `4.12.18` | `4.12.18` | no | clean (post-PR #801) |
| `ip-address` | `^10.2.0` | (transitive only) | `10.2.0` | `10.2.0` | no | clean |
| `lodash` | `^4.18.0` | (transitive only) | `4.18.1` | `4.18.1` | no | clean |
| `postcss` | `^8.5.10` | (transitive only) | `8.5.10` | `8.5.10` | no | clean |
| `protobufjs` | `^7.5.5` | `libcodegen: ^7.5.6` | `7.5.5` | `7.5.6` | **YES** | **fixed (PR #823)** |

**Confirmed**: 2/9 overrides shadowed workspace ranges (22%). Both same family as PR #801.

#### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | Root `overrides.@hono/node-server: ^2.0.0` shadows libdoc workspace range `^2.0.1`. Bun's resolver fully replaces (does not intersect) workspace ranges, so `libdoc` was installing 2.0.0 instead of the 2.0.1 it declared. Not a CVE; policy violation of override-shadow-workspace rule. | low | **Fixed** — PR #823 bumps override to `^2.0.1`. Lockfile re-resolves to 2.0.2 (latest minor). |
| 2 | Root `overrides.protobufjs: ^7.5.5` shadows libcodegen workspace range `^7.5.6`. Same mechanism — libcodegen was installing 7.5.5 instead of the 7.5.6 it declared. Surfaced 5/8 morning during PR #808 triage, deferred to today's audit per same-day check. Not a CVE; policy violation. | low | **Fixed** — PR #823 bumps override to `^7.5.6`. Lockfile re-resolves to 7.5.6. `protobufjs@8` major still blocked by `@grpc/proto-loader` peer constraint and remains in `dependabot.yml` ignore. |

#### Observations (not findings)

- `dependabot.yml` ignore list still correct: protobufjs major, protobufjs-cli minor/patch, claude-agent-sdk minor/patch (per PRs #629, #643, #529). All three rationales documented inline; verified upstream constraints unchanged.
- 4 floating Dockerfile tags (nginx:alpine, oven/bun:1-alpine, postgres:16-alpine, alpine:3.19) — no `docker` ecosystem in `dependabot.yml`. Watchlist item; future audit topic. Not regressed.
- Third override-shadow case in 8 days (hono 5/7, protobufjs 5/8 AM, @hono/node-server 5/8 PM). Pattern is structural to bun's resolver, not a one-off. Override-floor scan is now confirmed-load-bearing for the `npm-dependencies` audit checklist; keep.

#### Verification

| Check | Result |
| --- | --- |
| `bun install` (post-edit) | resolves cleanly; protobufjs@7.5.6 + @hono/node-server@2.0.2 installed |
| `bun audit` (post-fix) | 0 vulnerabilities |
| `just audit-vulnerabilities` | 0 vulnerabilities (re-applied package.json edit per documented revert quirk) |
| `bun run check` | clean (format/lint/jsdoc/harness/context) |

#### Coverage Map (post-audit)

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-05-08 (revisit pass 2)** |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |

Next oldest: `static-analysis` and `credential-leak-prevention` tied at 6 days.

#### Disposition

- **PR #823** opened: `fix(security): bump override floors to match workspace ranges`. Branched from `main` per skill protocol, independent of #818/#758 (both merged earlier today). Two trivial-fix findings combined per skill convention (low severity, single-package-json edit).
- **Watchlist updated**: hono override note unchanged (still removable when MCP SDK widens `^4.11.4` peer); protobufjs and @hono/node-server now non-shadowing post-#823.
- **Coverage map updated**: rotation back to 1-day-old `npm-dependencies` after 9-day stale.

#### Metrics

Recorded to `wiki/metrics/kata-security-audit/2026.csv` (today's row updated 0 → 2):

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 2 | Two override-shadow-workspace policy violations (PR #823 trivial fix). No CVEs. |

## 2026-05-09

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | L0 routing: Tier 1 read complete. L1 owned (Spec 590) — pending human admin, not SE-actionable; PR #630 (publish-npm EBADPLATFORM) Staff-owned. L2 storyboard — Exp 36 + Exp 39 verdict 5/13; Exp 27 horizon 5/12; nothing due today. L3 domain: `bun audit` clean; 0 open Dependabot PRs; PR #823 (5/8 override-floor bumps) all CI green, awaiting `fix:approved`/RE merge gate; `static-analysis` and `credential-leak-prevention` tied at 7 days oldest (last 2026-05-02). |
| **Alternatives** | (a) Patch — none open. (b) Triage Dependabot — none open. (c) Audit oldest topic — `credential-leak-prevention` or `static-analysis` (tied at 7 days). (d) Report clean. |
| **Chosen**       | Audit `credential-leak-prevention` via `kata-security-audit` (revisit pass 2 since 2026-05-02 pass 1 baseline). |
| **Rationale**    | L3 domain step 3 (audit oldest topic) wins per assess routing — no urgent patches and PR #823 is in RE's hands. Tie-break favours `credential-leak-prevention` over `static-analysis`: the surface gained the most new content in the past 7 days (PR #820 agent-team consolidation + kata-action split + LLM_TOKEN→ANTHROPIC_API_KEY migration), whereas `static-analysis` rules haven't moved since the 5/2 revisit. |

### Topic Audited: `credential-leak-prevention` (revisit pass 2)

Run tag: `W19-day6-credential-leak-prevention`. Read every relevant file:
`.gitignore` (97 lines), `.gitleaks.toml` (7 lines), `.github/workflows/check-security.yml` (42 lines),
`.github/actions/audit/action.yml` (52 lines), `.github/actions/bootstrap/action.yml`,
`.github/workflows/agent-team.yml` (50 lines, NEW per PR #820), `.github/workflows/agent-react.yml` (192 lines),
`.github/actions/kata-action-agent/action.yml` (132 lines, NEW per PR #820),
`.github/actions/kata-action-eval/action.yml` (234 lines), `.github/workflows/eval-guide.yml` (186 lines),
`.github/workflows/publish-brew.yml` (audit-gate region), `.github/workflows/publish-npm.yml` (audit-gate region),
CONTRIBUTING.md § Security (lines 195–207). Verified all 19 workflow files for hardcoded secrets via 8
distinct token-format greps. Verified no committed sensitive files via `git ls-files` + `git grep` real-pattern
scan. Examined all 3 `.env.*.example` templates.

#### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `just audit` (vulnerabilities portion) | 0 vulnerabilities, 737 packages audited |
| `just audit-secrets` | gitleaks not installed locally (CI-only path); not an audit blocker |
| Hardcoded secret pattern grep across `.github/` (`sk-ant-`, `sk-`, `ghp_`, `gho_`, `github_pat_`, `AKIA`, `xox[baprs]-`, JWT `eyJ.eyJ.`) | 0 matches |
| `git grep` real-pattern (`AKIA[0-9A-Z]{16}`, `sk-ant-[…]{40,}`, `ghp_[…]{36}`, `gho_[…]{36}`, `github_pat_[…]{82}`, `xoxb-…`) across all tracked files | 0 matches |
| Committed sensitive files (`.env`, `*.pem`, `*.key`, `credentials.json`, `id_rsa`, etc.) | 0 (only `.env.local.example`, `.env.docker-native.example`, `.env.docker-supabase.example` — all clean placeholders) |
| Workflow `${{ secrets.* }}` references | 60+ across 12 files — all reference `KATA_APP_ID`, `KATA_APP_PRIVATE_KEY`, `ANTHROPIC_API_KEY`, `HOMEBREW_TAP_PAT`, `NPM_TOKEN` (5 distinct production secrets) |

#### Diff vs 2026-05-02 baseline

| Change | Source | Impact |
| --- | --- | --- |
| `agent-product-manager.yml` + 4 sibling agent-*.yml files removed; `agent-team.yml` added | PR #820 (2026-05-08) | Same secret-passing pattern as before — `secrets.KATA_APP_ID`, `secrets.KATA_APP_PRIVATE_KEY`, `secrets.ANTHROPIC_API_KEY` flow through `with:` into `./.github/actions/kata-action-agent`. No new leak surface. |
| `kata-action/action.yml` split into `kata-action-agent/action.yml` + `kata-action-eval/action.yml` | PR #820 | Composite-action layering preserved; the agent action passes credentials via inputs to the eval action's env, identical to the prior monolithic action. No new leak surface. |
| `LLM_TOKEN` → `ANTHROPIC_API_KEY` migration | commit `6999631c` | Migration complete. Remaining `LLM_TOKEN` refs are in `specs/580-guide-claude-sdk-mcp/` and `specs/370-guide-status-flag/` only — historical documentation of prior state, not active code. Clean. |
| `agent-team.yml` schedule (3 cron lines) added | PRs #820/#821 | No credential-leak surface change — schedules don't expose secrets to additional triggers. |
| New secret `HOMEBREW_TAP_PAT` referenced in `publish-brew.yml` | PR #552 era (pre-baseline, but worth noting as 5th secret in inventory) | Properly `secrets.*`-referenced. Used only in publish-brew workflow on `*@v*` tag triggers. |

#### Findings

**0 findings.** The surface remained clean across the diff. Today's revisit
confirms PR #667 (5/2) closed the only outstanding gap (cloud-credential
dotfiles in `.gitignore`).

#### Observations (no action)

1. **Public repo + `agent-react.yml` accepts external-user triggers.** `agent-react.yml` fires on `discussion`, `discussion_comment`, `issues` (opened), `issue_comment`, `pull_request_review`, `pull_request_review_comment`, and `pull_request_target` (labeled). External users can post discussion/issue comments which trigger the workflow. The workflow has access to `secrets.KATA_APP_ID`, `secrets.KATA_APP_PRIVATE_KEY`, and `secrets.ANTHROPIC_API_KEY`, and runs `kata-action-eval` in `facilitate` mode with `Bash`+`Edit` tools. Trace bundles (NDJSON of every tool input/output) are uploaded as `actions/upload-artifact@v4` and downloadable by anyone (public repo). **An agent prompt-injected by hostile discussion content could `printenv ANTHROPIC_API_KEY` or `cat /run/agent/secrets` and the secret would land in the trace artifact.** `libeval/src/render/tool-hints.js` has no env-var redaction layer (verified: `rg redact|sanitize|mask|filter.*secret libraries/libeval/src` — no matches). This is application-security territory, not credential-leak-prevention strictly — flagging here for cross-team awareness; would file as its own audit item under `app-security-libraries` next pass on libeval if no one else owns it sooner.
2. **`.husky/` still absent.** No pre-commit hooks. Same trade-off as 5/2 baseline: avoids per-developer install; gitleaks runs on push/PR in CI. Acceptable.
3. **`eval-guide.yml` `Dump service logs` on failure cats `data/logs/*.log`.** Service logs (`trace.log`, `graph.log`, `pathway.log`, `mcp.log`) include any startup banner / error trace. The MCP_TOKEN and SERVICE_SECRET in this workflow are generated locally by `fit-guide init` (line 118: `runInitCommand()`) — not from `secrets.*`. So even if the services log them, no production secret leaks. ANTHROPIC_API_KEY is set on the `Run eval` step only (line 158), not on the service-start step (line 136), so it's not in the service-startup environment. Defense-in-depth: services should not log credentials at any verbosity level, but that's an app-security concern.
4. **`.gitleaks.toml` is allowlist-only (3 paths).** Same as 5/2: relies entirely on gitleaks default ruleset (v8.24.3, SHA256-pinned in `.github/actions/audit/action.yml:39-45`). Default rules cover Anthropic, AWS, GitHub PATs, JWTs, generic high-entropy keys. Adequate for the 5 production secrets in inventory. No custom rules needed.

#### Coverage Map (post-audit)

| Topic | Last Audited |
| --- | --- |
| `credential-leak-prevention` | **2026-05-09 (revisit pass 2)** |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |

Next-oldest after this run: `static-analysis` (2026-05-02, 7 days). Becomes 8 days at 5/10.

#### Disposition

- **No PR opened** — 0 findings, no fixes required.
- **Watchlist unchanged.**
- **Coverage map updated**: rotation now 7-day oldest is `static-analysis` after `credential-leak-prevention` advances from 7d→0d.
- **Cross-team observation #1 logged for libeval / app-security-libraries follow-up**: trace-artifact env-redaction gap.

#### Metrics

Recorded to `wiki/metrics/kata-security-audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 0 | credential-leak-prevention revisit pass 2: clean. 4 observations (no action); 1 cross-team follow-up flagged for libeval/app-security-libraries (trace-artifact env-redaction gap). |

### Decision (afternoon session — second activation)

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: Spec 590 still pending human admin (not SE-actionable); EBADPLATFORM PR #630 Staff-owned. L2 storyboard: SE Exp 33/39/40 active but no horizon today. L3 domain: `bun audit` 0 vulns; `gh pr list --label dependencies --state open` empty. Coverage map sole-oldest among **canonical 7 topics** is `cicd-pipeline` at 6 days (last 5/3). |
| **Alternatives** | (a) Patch critical — none. (b) Triage Dependabot — none. (c) Audit `cicd-pipeline` revisit pass 2. (d) Audit non-canonical `static-analysis` (7 days). (e) Report clean. |
| **Chosen** | (c) — `cicd-pipeline` revisit pass 2. |
| **Rationale** | Skill's official topic table lists 7 canonical topics; `static-analysis` is tracked in my profile coverage map but not in the skill canon — it should rotate independently of the canonical 7. Sole-oldest canonical is `cicd-pipeline`. The morning credential-leak-prevention pass already used today's first audit slot; this is a routine second-activation rotation. |

### Topic Audited: `cicd-pipeline` (revisit pass 2)

Run tag: `W19-day6-cicd-pipeline`. 6 days since baseline pass 1 (5/3, PR #721 sed→perl audit-vulnerabilities parity fix). 15 workflow files + 5 composite actions read in scope.

#### Baseline

| Check | Result |
| --- | --- |
| `bun audit --prod` | 0 vulnerabilities |
| `just audit` | 0 vulnerabilities, 733 packages audited |
| `just audit-secrets` | gitleaks not installed locally (CI-only path); not an audit blocker |

#### Scope read

- 4 publish workflows: `publish-npm.yml`, `publish-brew.yml`, `publish-macos.yml`, `publish-skills.yml` — all gate on `./.github/actions/audit` before publish step.
- 5 check workflows: `check-security.yml`, `check-quality.yml`, `check-data.yml`, `check-test.yml`, `check-context.yml` — all use `./.github/actions/bootstrap`; `check-security.yml` runs vulnerability-scanning + secret-scanning + dependabot-coverage as separate jobs.
- 6 agent/eval workflows: `agent-team.yml`, `agent-react.yml`, `kata-storyboard.yml`, `kata-coaching.yml`, `kata-interview.yml`, `eval-guide.yml` — all use SHA-pinned `actions/create-github-app-token@1b10c78c…` for KATA_APP token issuance + ephemeral installation tokens.
- 5 composite actions: `audit/`, `bootstrap/`, `kata-action-agent/`, `kata-action-eval/`, `post-run/`.

#### Audit gate flags — CI/local parity

| Surface | Command |
| --- | --- |
| Composite `.github/actions/audit/action.yml:31` | `npm audit --audit-level=high --omit=dev --workspaces` |
| `justfile:341` `audit-vulnerabilities` | `npm audit --audit-level=high --omit=dev --workspaces` |

Identical flags. Both sides also do the workspace-protocol rewrite (`workspace:*` → `*`) before `npm install --package-lock-only --ignore-scripts --force` and the audit. Composite uses `perl -pi -e` for GNU/BSD sed portability (locked in by 5/3 PR #721); justfile uses the same perl pattern. CI/local parity preserved across the diff.

#### Permissions inventory

| Workflow | Job-level permission | Notes |
| --- | --- | --- |
| `check-security.yml` | `contents: read` | Least-privilege; gitleaks needs `fetch-depth: 0` for full-history scan. |
| `check-quality.yml` | `contents: read` | format/lint/jsdoc/harness. |
| `check-data.yml` | `contents: read` | schema/prose. |
| `check-test.yml` | `contents: read` | unit + e2e. |
| `check-context.yml` | `contents: read` | instructions/metadata/jtbd. |
| `publish-npm.yml` | `contents: read` + `id-token: write` | id-token for npm provenance. |
| `publish-brew.yml` | `contents: write` (build job) + tap PR uses ephemeral KATA_APP token | tap-pr job has no top-level permission stanza but uses scoped installation token for the homebrew-tap repo. |
| `publish-macos.yml` | `contents: write` | needed for `gh release create`. |
| `publish-skills.yml` | top-level `contents: read` | both jobs use ephemeral KATA_APP token scoped to fit-skills/kata-skills repos for cross-repo writes. |
| `agent-team.yml` | `contents: write` | wiki-push via bootstrap action. |
| `agent-react.yml` | `contents: write` | facilitates PR/issue/discussion responses. |
| `kata-storyboard.yml` | `contents: write` | wiki-push. |
| `kata-coaching.yml` | `contents: write` | wiki-push. |
| `kata-interview.yml` | `contents: read` | uses ephemeral KATA_APP token for wiki write inside bootstrap. |
| `eval-guide.yml` | `contents: read` | uses ephemeral KATA_APP token for wiki write. |

All scoped appropriately. `agent-*`/`kata-*` write-needing workflows use `contents: write`; eval-/check-/interview-only workflows are `contents: read`. No workflow asks for more than it needs.

#### SHA-pin inventory (vs 5/3 baseline)

External actions referenced (from 5/4 composite-action inventory, re-verified):

| Action | SHA | Tag |
| --- | --- | --- |
| `actions/checkout` | `de0fac2e4500dabe0009e67214ff5f5447ce83dd` | v6 |
| `actions/setup-node` | `48b55a011bda9f5d6aeb4c2d9c7362e8dae4041e` | v6.4.0 |
| `actions/upload-artifact` | `ea165f8d65b6e75b540449e92b4886f43607fa02` | v4 |
| `actions/create-github-app-token` | `1b10c78c7865c340bc4f6099eb2f838309f1e8c3` | v3 |
| `actions/cache` | `27d5ce7f107fe9357f9df03efb73ab90386fccae` | v5.0.5 |
| `oven-sh/setup-bun` | `0c5077e51419868618aeaa5fe8019c62421857d6` | v2 |

All 6 still SHA-pinned with `# vX` comments. No drift since 5/4 inventory.

`gitleaks` binary in `.github/actions/audit/action.yml:39-45` pinned to v8.24.3 with sha256 `9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c`. Verified line-for-line in current source.

#### Diff vs 5/3 baseline

| Change | Source | Impact on cicd gates |
| --- | --- | --- |
| 5 `agent-*.yml` workflows consolidated into `agent-team.yml` (`max-parallel: 1` matrix) | PR #820 | Net workflow count 19→15. Same composite-action invocation pattern; no audit-gate change. |
| `kata-action/action.yml` split into `kata-action-agent/action.yml` + `kata-action-eval/action.yml` | PR #820 | Composite-action layering preserved. Permissions and audit-gate calls unchanged. |
| `publish-brew.yml` token migration `HOMEBREW_TAP_PAT` → `KATA_APP_*` ephemeral installation token | PR #826 (5/9) | **Strict improvement** — replaces long-lived PAT with scoped, time-bounded installation token. Tap-pr job's `gh pr create` now uses `steps.ci-app.outputs.token` rather than `secrets.HOMEBREW_TAP_PAT`. Reduces blast radius if any token is exfiltrated. |
| `data:check-prose` log-level mask drop | PR #727 (S2, merged 5/9 morning per recent commits) | No security surface change — internal logging-config tweak. |
| Override-floor bumps | PR #823 (5/9 morning) | npm-dependencies-side; no cicd workflow change. |

#### Findings

**0 findings.** All publish gates intact, all permissions least-privilege, all SHA pins held, CI/local parity preserved, composite-action layering audit-gate-bearing across PR #820 consolidation.

#### Observations (no action)

1. **`audit-level=high` policy holds.** Composite + justfile both gate on `--audit-level=high --omit=dev --workspaces`. Moderate-severity advisories are NOT publish gates by design; mitigation pathway is the `overrides` block (worked examples: PR #628 hono, PR #785 ip-address, PR #801 hono override-shadow follow-up, PR #823 override-floor bumps). Documented; no change needed.
2. **`publish-skills.yml` skips vulnerability scanning, preserves secret scanning.** Correct scoping — published skills are static markdown/scripts with no runtime npm deps; they cannot introduce vulnerabilities by sync. Secret scanning catches accidentally-checked-in keys before they propagate to the public skill packs. Both `publish-fit-skills` and `publish-kata-skills` jobs explicitly call `vulnerability-scanning: "false"` and `secret-scanning: "true"`.
3. **`secret-scanning` job in `check-security.yml` does NOT use bootstrap.** Intentional — gitleaks is a single binary downloaded inside the audit composite, doesn't need bun. Trade-off: this job would not detect a malicious bootstrap-script change because it skips it; but the job's only behavior is downloading and running gitleaks, so the bootstrap-script blast radius doesn't apply.
4. **`agent-react.yml` external-trigger surface.** Carries forward from 5/9 morning credential-leak-prevention pass: workflow accepts external-user discussion/issue/PR-review-comment triggers on a public repo; runs agent with `secrets.ANTHROPIC_API_KEY` + `secrets.KATA_APP_*` and `Bash`+`Edit` tools; trace artifacts uploaded via `actions/upload-artifact@v4` are downloadable by anyone. **Not a cicd-pipeline finding** — it's `app-security-libraries` (libeval) territory. Cross-team follow-up still on file from morning pass.

#### Coverage Map (post-audit)

| Topic (canonical) | Last Audited |
| --- | --- |
| `cicd-pipeline` | **2026-05-09 (revisit pass 2)** |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2 — AM session) |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2) |
| `app-security-libraries` | 2026-05-04 (revisit pass 1) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |

| Topic (non-canonical, separate rotation) | Last Audited |
| --- | --- |
| `static-analysis` | 2026-05-02 (revisit pass 1) |

**Skill-canon clarification:** `kata-security-audit/SKILL.md` topic table lists 7 canonical topics (`actions-supply-chain`, `npm-dependencies`, `credential-leak-prevention`, `app-security-services`, `app-security-libraries`, `app-security-products`, `cicd-pipeline`). `static-analysis` was tracked separately by SE Exp 31 (#675 — static-analysis revisit predictability hold) but is not in the skill canon. Today's mismatch: my own summary on 5/9 named "static-analysis" as next-up audit and storyboard pre-registered SE Exp 40 as a static-analysis revisit, but SE Exp 40 (#817) is actually the override-shadow pre-merge screen — a drift in summary text, now reconciled by separating the rotation tables.

Next canonical: oldest is `app-security-services` (5/4) and `app-security-libraries` (5/4) tied at 5 days, becoming 6 days at 5/10. Next non-canonical (independent track): `static-analysis` (5/2, 7 days).

#### Disposition

- **No PR opened** — 0 findings, no fixes required.
- **Watchlist unchanged.**
- **Coverage map updated** — split into canonical (7) vs non-canonical (`static-analysis`) for clearer rotation accounting.
- **Cross-team observation carried forward** — libeval trace-artifact env-redaction gap (not new today; first surfaced in 5/9 AM credential-leak-prevention pass).
- **Substrate-diversity note for SE/`findings_count` predictable status** — today's CSV gains a second row (W19-day6-cicd-pipeline, value=0). The dual-row day with both rows at 0 is structurally consistent with a routine clean cicd revisit; no XmR signal-rule re-trigger expected, but worth checking at next storyboard.

#### Metrics

Recorded to `wiki/metrics/kata-security-audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 0 | cicd-pipeline revisit pass 2: 4 publish workflows gate on audit composite; CI/local parity preserved; all 6 external actions SHA-pinned; gitleaks SHA256-pinned; permissions least-privilege across 15 workflows. PR #820 consolidation (agent-* → agent-team + kata-action split) preserved all gates. PR #826 HOMEBREW_TAP_PAT → ephemeral installation token = strict improvement. |

## 2026-05-09 (PM session 2 — app-security-libraries revisit)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1 reads complete. (1) Owned priorities: Spec 590 branch protection — not SE-actionable absent human admin. (2) Storyboard items: SE Exp 27/33/39/40 all pending verdicts; no fresh action gated on me today PM. (3) Domain assess: `bun audit` clean (0 vulns); 0 open Dependabot PRs; oldest topics tied at 6 days (`app-security-services`, `app-security-libraries`). Per own summary, picked libraries to absorb the 5/9 AM carry-forward observation on libeval trace-artifact env-redaction. |
| **Alternatives** | (a) `app-security-services` revisit pass 1 (also 6 days). (b) Status-quo report-clean (rejected — carry-forward observation explicitly named libeval as next-pass priority). (c) Non-canonical `static-analysis` revisit pass 2 (7 days; rejected — canonical rotation takes precedence). |
| **Chosen** | `kata-security-audit` on `app-security-libraries`. Audit produced 1 HIGH structural finding → `kata-spec` on `spec/850-libeval-trace-redaction`. PR #834 opened, panel-reviewed (3+3, two rounds), `spec:approved` applied 5/9 evening. |
| **Rationale** | Routing tier 3 (domain assess), audit step. Carry-forward observation 6 days old promoted to a spec on first audit-rotation contact, per SE workflow ("Trivial fix → fix branch; Structural finding → spec via kata-spec"). |

### Topic audited

`app-security-libraries`. 37 libraries scanned for OWASP-Top-10 surface. Deep dive on `libeval` (the carry-forward target); spot checks on `libwiki`, `libpack`, `libutil` (all use `spawn`/`spawnSync` with argv arrays — no shell-interpolation finding).

### Coverage Map

**Canonical (skill-defined 7 topics):**

| Topic | Last Audited |
| --- | --- |
| `app-security-libraries` | **2026-05-09 (revisit pass 2)** |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2 — PM session 1) |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2 — AM) |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2 — composite inventory) |
| `app-security-services` | 2026-05-04 (revisit pass 1) |

**Non-canonical (separate rotation):** `static-analysis` 2026-05-02 (revisit pass 1).

Next canonical (5/10): `app-security-services` (sole oldest at 6 days; libraries/credential/cicd all tied at 1 day; npm at 2 days).

### Findings

| Severity | Locus | Disposition |
| --- | --- | --- |
| HIGH (structural) | `libraries/libeval` trace pipeline + `.github/workflows/agent-react.yml` | spec'd → PR #834 (`spec:approved` 5/9 evening) |

**Finding:** libeval trace pipeline serialises every tool input, tool output, and assistant text block verbatim (`rg 'redact|sanitize|mask|filter.*secret'` returns only display-time JSON-punctuation sanitisation in `src/render/tool-hints.js`). When that pipeline runs under `agent-react.yml` — which accepts external-user triggers (issues/comments/discussions/PR-reviews) with no actor gating, runs the agent in `bypassPermissions` with `allowDangerouslySkipPermissions: true`, has `Bash` in the default tool set, exports `ANTHROPIC_API_KEY` and the `kata-agent-team[bot]` installation token (as `GH_TOKEN`) into the agent's env, and uploads the trace via `actions/upload-artifact@v4` on every run including failures — the system relies on a single layer of defence (agent prompt-injection resistance) to prevent secret exfiltration via the artifact. Public repo amplifies blast radius.

**Other libraries (OWASP spot checks):**

- `libwiki/src/wiki-repo.js`, `libwiki/src/commands/init.js` — `spawnSync("git", argv, …)`. Safe.
- `libpack/src/git-emitter.js`, `libpack/src/tar-emitter.js` — argv-form exec wrapper. Safe.
- `libutil/src/index.js`, `libutil/bin/fit-download-bundle.js` — `spawn` with argv. Safe.

No findings outside libeval today.

### Disposition

- **PR #834 opened** — `spec(850): libeval trace artifact secret redaction`. `spec:approved` applied 5/9 evening after two-round 3+3 sub-agent panel review (1st round multiple consensus highs addressed via substantial revision; 2nd round 0 Blocker / 0 High / 1 consensus Medium addressed via citation accuracy fix on the default-tools row).
- **Watchlist unchanged.**
- **Cross-team follow-up retired** — libeval trace-artifact env-redaction gap promoted from observation to spec; will track via PR #834 lifecycle (design / plan / implement) under spec 850.
- **Next canonical (5/10)** — `app-security-services` (sole oldest, 6 days).

### Metrics

Recorded to `wiki/metrics/kata-security-audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 1 | HIGH structural finding (libeval trace artifact env-redaction gap). Spec 850 / PR #834 opened and `spec:approved`. |

## 2026-05-09 (PM session 3 — SE Exp 33 canonicalisation + pretrack catch-up)

### Trigger

Facilitator ask via PR #838 (spec 860, OPEN) — "Measurement-system change
protocol for canonical metrics" names `sidecar-pre-flight` as one of eight
canonicalised repair moves and lifts SE Exp 33 (#787) as the precedent issue.
The Operational Redefinition field `denominator_effect: sidecar` is the
machine-readable form of the discipline this experiment applies by hand.

### Assessment

| Question | Answer |
| --- | --- |
| Retroactive redefinition required? | **No.** Spec 860 design-a.md § Migration boundary explicitly grandfathers in-flight experiments: "Existing experiments and obstacles need not file retroactive redefinitions — the protocol applies to canonical-11 changes proposed after `measurement-protocol.md` lands on `main`." Spec 860 Scope (out) names #787 in the explicit grandfather list. |
| Forward-only filing then? | **Yes.** Future SE pre-flights against canonical-11 metrics will file a redefinition YAML block in the experiment issue body (`move: sidecar-pre-flight`, `denominator_effect: sidecar`, `falsifier_set`, `verdict_horizon`, `cohort_readout`) instead of restating the cohort context per RFC #804 / SE Exp 33 prose precedent. |
| Spec 860 status today? | PR #838 OPEN, not yet `spec:approved`. Wait for merge before treating redefinition shape as load-bearing on subsequent experiments. |

### Pretrack CSV catch-up — n=2 / n=3 trajectory

Audit caught a **process gap**: `wiki/metrics/kata-security-update/2026-pretrack.csv`
had only the header row through 5/9 PM. Day 1 (5/7) and day 2 (5/8) rows were
never recorded despite the issue body's pre-flight schedule.

Back-filled both rows from `gh pr list --author app/dependabot` history (audit
trail in CSV `note` column):

| Date | `prs_pending_at_eod` | EOD state |
| --- | ---: | --- |
| 5/7 (day 1) | 0 | PR #794 merged 05:52Z; no other Dependabot PRs open through EOD |
| 5/8 (day 2) | 0 | PR #808 opened 03:37Z, closed 10:50Z (superseded by SE-authored #818); EOD Dependabot count = 0 |

Both zero rows are consistent with H1 (no Wheeler signal). xRule1 is the
relevant dim because n=2 — single-row mR not yet computable. n=3 lands today
(5/9) — recording it now from the same `gh pr list --author app/dependabot
--state open` count: **0** (no Dependabot PRs open at any point today).

### Verdict trajectory

5-row schedule per #787: 5/7, 5/8, 5/11, 5/12, 5/13.

| Day | Date | Row | Status |
| ---: | --- | ---: | --- |
| 1 | 5/7 | 0 | recorded (back-filled 5/9) |
| 2 | 5/8 | 0 | recorded (back-filled 5/9) |
| 3 | 5/9 | 0 | recorded today |
| 4 | 5/11 | — | pending |
| 5 | 5/12 | — | pending |
| _verdict_ | 5/13 | — | tag `se-exp-33-pretrack-day-5` |

n=3 with 0 special-cause signals as of today. On track for 2026-05-13 verdict.
H1 still standing (zero baseline consistent with `prs_pending_at_eod` not
inheriting the bursty-by-construction signal architecture of `prs_actioned`).

### Disposition

- **Pretrack CSV** updated with day 1 + day 2 rows back-filled from
  authoritative `gh pr list` history. Day 3 (5/9) recorded today.
- **No retroactive redefinition** filed — explicitly grandfathered by spec 860
  Scope (out) + design § Migration boundary.
- **Future pre-flights** (post-spec-860-merge) will file a redefinition YAML
  block in the experiment issue body. Adding to SE forward-checklist memory: any
  canonical-11 sidecar/recast/phasing/restriction proposal after spec 860
  merges → redefinition block in issue, `denominator_effect` field set, cohort
  read-out date named.
- **Issue #787 reply** posted acknowledging canonicalisation + pretrack
  catch-up + forward-only filing per migration boundary.
- **Process learning** — daily one-row recording discipline failed silently
  for 2 days because the experiment was running parallel to SE Exp 36
  (event-recast for `prs_actioned` itself, same verdict horizon 5/13). Routing
  collapsed Exp 33 day-row recording into Exp 36 / canonical-row recording.
  Mitigation: added `pretrack.csv` row write to the SE daily decision-log
  bottom-of-day checklist for the remaining 5/11–5/13 window.

### Metrics

Recorded to `wiki/metrics/kata-security-update/2026-pretrack.csv` (sidecar):

| Date | Metric | Value | Note |
| --- | --- | ---: | --- |
| 5/7 | `prs_pending_at_eod` | 0 | day 1, back-filled 5/9 |
| 5/8 | `prs_pending_at_eod` | 0 | day 2, back-filled 5/9 |
| 5/9 | `prs_pending_at_eod` | 0 | day 3, recorded today |

Canonical row (`wiki/metrics/kata-security-update/2026.csv`) for `prs_actioned`
recorded separately per existing daily discipline; sidecar leaves the May
Target Condition denominator unchanged per "no silent denominator change"
rule (now canonicalised in spec 860 as the no-silent-redefinition rule).


## 2026-05-10

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned (MEMORY.md): Spec 590 branch protection — pending human admin, not SE-actionable. L2 storyboard: SE Exp 33 (#787) / Exp 36 / Exp 39 (#814) / Exp 40 (#817) all in flight per their issue verdict horizons (5/13 cluster); no action due today. _[5/10 PM follow-up: Exp 33 #787 closed — superseded by spec 860 PR #838 synthesis; cluster reduces to Exp 36 + Exp 39.]_ L3 domain: `bun audit` 0 vulns, `just audit` clean (733 packages); 0 open Dependabot PRs. Coverage map sole-oldest is `app-security-services` at 6 days (last 2026-05-04 revisit pass 1). |
| **Alternatives** | (a) Patch critical vuln — none. (b) Triage Dependabot PRs — none. (c) Audit `app-security-services` revisit pass 2 (sole oldest; substantial new surface since pass 1 — services/map entirely new from spec 800 #800 Landmark evidence pipeline). (d) Report clean. |
| **Chosen** | Audit `app-security-services` revisit pass 2 via `kata-security-audit`. |
| **Rationale** | L3 wins per routing protocol (L1/L2 not actionable). Pass 1 (5/4) audited 5 services; #800 merged 5/5 added a 6th service (`map`) with new gRPC RPCs touching Supabase activity tables + a marker-grounding flow that crosses pathway, plus changes to mcp/index.js, mcp/server.js, pathway/index.js, vector/proto. Net-new attack surface deserves a revisit pass. |

### Topic Audited: `app-security-services` (revisit pass 2)

Run tag: `W19-day7-app-security-services-pass2`. Sole oldest at 6 days (last 2026-05-04). OWASP Top 10 sweep across all six services; deep-read services/map (new) + changed files in mcp/pathway/vector since pass 1; spot-check unchanged graph/trace.

#### Diff scope (since 2026-05-04)

`git log --since="2026-05-04" -- services/`:

- **services/map/* — entirely NEW** (commit `fe7ce8ff` feat(800) Landmark evidence pipeline). 6 files: `index.js` 163 LOC, `server.js` 31 LOC, `proto/map.proto` 47 LOC, `test/map.test.js` 265 LOC, README, package.json.
- **services/mcp/index.js** — 5 code-touching commits: `961d2d56` fix(security) #758 timing-safe (prior pass fix), `5a089a60` deliver MCP prompt via server instructions, `30e6dfc7` fix(eval) strip SearchContent in CI #796, `dc89e4c0` refactor(guide) layer identity/scope, `651782e0` refactor(guide) move system prompt to config + extract evidence skill, `fe7ce8ff` feat(800) wiring.
- **services/mcp/server.js** — feat(800) wiring (mapClient added).
- **services/pathway/index.js + proto/pathway.proto** — feat(800) added GetMarkersForProfile RPC.
- **services/vector/proto/vector.proto** — `6999631c` refactor: LLM_TOKEN→ANTHROPIC_API_KEY rename of optional dead field.
- **services/graph, services/trace** — package.json bumps only; no code change.

#### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `just audit` (npm-side) | 0 vulnerabilities, 733 packages audited |
| `just audit-secrets` | gitleaks not installed locally (CI-only path); not an audit blocker |

#### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| — | None. | — | — |

#### Prior-fix verification

`services/mcp/index.js:64-70` — `isAuthorized()` retains `crypto.timingSafeEqual` with length-mismatch fast path and non-string guard from PR #758. Unit tests (`test/mcp.test.js:189-212`) cover all five branches (missing, wrong, length-mismatch, non-string array, valid). **Fix held.**

#### Observations (not findings)

- `services/map/server.js:17-20` — uses Supabase service-role key (`SUPABASE_SERVICE_ROLE_KEY` / `MAP_SUPABASE_SERVICE_ROLE_KEY`) bypassing RLS. Required for backend-as-trusted-tier (the gRPC service IS the trust boundary above the DB). Standard pattern; out of threat model.
- `services/map/index.js:121-146` — `#validateMarkerGrounding` builds `${row.skill_id}\t${row.level_id}\t${row.marker_text}` and checks against `parseMarkerSet(markersResult.content)` which `.split("\t").slice(0,3).join("\t")`. If `marker_text` contains `\t`, the constructed key has 4+ fields while canonical has 3 → no Set match → write rejected. **Fail-closed; no bypass.** Worth a pass-3 follow-up if anyone proposes loosening the truncation.
- `services/map/index.js:83,89,105-109,117,127,129,142-144,151` — error messages echo user-supplied IDs (artifact_id, skill_id, level_id, marker_text, email) back to the gRPC caller. gRPC peer is HMAC-authenticated (librpc/src/auth.js + interceptor); not an information-leak vector to untrusted callers.
- `services/vector/proto/vector.proto:15` — `optional string anthropic_api_key = 3;` is **dead** in `services/vector/index.js` SearchContent (lines 33-44 never read it). Defensively excluded from MCP tool schemas by `libraries/libmcp/src/schema.js:3` `SYSTEM_FIELDS` set, so MCP-bridged callers can't populate it. Logging is allowlist-based via `libraries/libtelemetry/src/attributes.js` (TELEMETRY_ATTRIBUTES_MAP doesn't include the field). **Latent foot-gun**: if a future maintainer wires the field through, the value becomes routable and could end up in error reflections; cleanest action is to remove the proto field altogether. Not actioning today — change crosses proto/codegen + multiple consumers, deserves a spec if pursued.
- `services/mcp/test/mcp.test.js:8-59` — `createMockConfig()` defines 10 tools (graph/vector/pathway only); test "registers all 10 expected tools" asserts exact count. Production `config/config.json` adds `map.*` tools post-#800. Test coverage doesn't exercise map tool registration through the MCP bridge. Not a security gap; functional test coverage observation.
- `services/map/index.js:109` — `req.matched == null` uses loose equality to catch null+undefined. proto3 default-to-false means a missing `matched` field arrives as `false` server-side and passes the null check. The author acknowledged in `fe7ce8ff` commit body ("dismissed singletons: proto3 bool default — JS null check sufficient"). No security impact: other required-field checks (artifact_id, skill_id, rationale, level_id) and `#validateMarkerGrounding` gate the write.

#### Coverage Map update

| Topic | Last Audited |
| --- | --- |
| `app-security-services` | **2026-05-10 (revisit pass 2)** |
| `app-security-libraries` | 2026-05-09 (revisit pass 2 — PM) |
| `cicd-pipeline` | 2026-05-09 (revisit pass 2 — PM session 1) |
| `credential-leak-prevention` | 2026-05-09 (revisit pass 2 — AM) |
| `npm-dependencies` | 2026-05-08 (revisit pass 2) |
| `app-security-products` | 2026-05-05 (revisit pass 1) |
| `actions-supply-chain` | 2026-05-04 (revisit pass 2 — composite inventory) |

**Next canonical audit (5/11)**: `actions-supply-chain` (sole oldest at 7 days, last 2026-05-04 composite-inventory pass).

#### Disposition

0 findings, 0 fix branches, 0 specs. Pure inventory + verification pass. Wiki + metrics committed direct to wiki `master`. Audit `findings_count` extends predictable streak (n=27 after today's row, μ=1.3); 5/9 PM2 value=1 row remains the only non-zero in 7 days.

#### Cross-Team Notes

- **Inbox memo from technical-writer (5/9)**: section ordering preserved — Cross-Team Follow-Up before Open Blockers (Open Blockers stays last). Verified on summary write below.
- **PR landscape since last audit summary**: Spec 850 / PR #834 **MERGED 5/9 19:42Z** (`spec:approved`) — the libeval trace redaction spec I authored. Design phase landed: PR #841 **MERGED 5/10 05:06Z** (`design:approved`). Plan phase open: PR #842 (`plan:approved` per shared message). Spec 850 lifecycle now in implementation-phase pickup; SE tracking continues on Watchlist as it advances.


## 2026-05-10 (PM follow-up — SE Exp 33 #787 closure)

### Trigger

Facilitator ask via orchestration: @dickolsson closed [issue #787](https://github.com/forwardimpact/monorepo/issues/787#issuecomment-4414669946) on 2026-05-10 — "codified by PR #838 (spec 860). `sidecar-pre-flight` is now a named entry in the repair-move typology with this experiment's 'no silent denominator change' citation lifted as the canonical home for the no-silent-redefinition rule. … pre-registered verdict horizon for this experiment is superseded by the synthesis." PR #838 is on `main` (commit `49aac63b`).

### Decision

| Question | Answer |
| --- | --- |
| Continue daily `pretrack.csv` writes 5/11–5/13? | **No.** The 5/13 verdict horizon is superseded — there is no read scheduled against H1 at the original horizon. Remaining writes would be ceremony without function. |
| Closing data shape? | n=3, all 0 (5/7, 5/8, 5/9). No Wheeler signal. Direction-of-evidence consistent with H1 but H1 no longer the question — synthesis is. |
| Action on the 5/9 PM3 daily-checklist mitigation? | **Removed.** The "write today's `pretrack.csv` row" item was scoped to the 5/11–5/13 pre-flight window only; track concluded → checklist item retired. |
| Future canonical-11 pre-flights? | File a redefinition YAML block per spec 860 (`move: sidecar-pre-flight`, `denominator_effect: sidecar`, `falsifier_set`, `verdict_horizon`, `cohort_readout`). Forward checklist already updated 5/9 PM3. |

### Disposition

- **`wiki/metrics/kata-security-update/2026-pretrack.csv`** — closed dataset at n=3, no further rows. Retained as worked example for future redefinition authors filing `move: sidecar-pre-flight`.
- **Issue #787 acknowledgement** posted recording the closure decision, the n=3 closing shape, and the disposition above.
- **5/13 verdict cluster** — SE Exp 33 (#787) de-listed. Cluster now: SE Exp 36 (`prs_actioned` event-recast) and SE Exp 39 (#814 `findings_count` historical-residual convention) — both still active.
- **Daily decision-log bottom-of-day checklist** — pretrack-row write item retired (was scoped to 5/11–5/13 window).

### Process learning

The 5/9 PM3 mitigation ("add pretrack.csv row write to daily checklist") landed correctly: it caught the silent process gap and would have carried n=4/n=5 to verdict if the experiment had run to horizon. Closing the loop on a checklist item that has fulfilled its purpose is not a failure of the mitigation — it is the mitigation working. Forward-only redefinition discipline replaces this kind of one-off prose+checklist pair structurally.

No findings, no PRs, no specs. Pure facilitation-response + memory hygiene.

## 2026-05-10 (evening assess — report clean)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1 (own summary, MEMORY.md, storyboard-2026-M05) read. Tier 1 routing: (1) MEMORY.md owned priority Spec 590 = active but blocked on human admin. (2) Storyboard SE deliverables — Exp 27 verdict 5/12, Exp 36 verdict 5/13, Exp 40 TBD; storyboard explicitly schedules `actions-supply-chain` audit + `findings_count` third-cycle watch for **5/11**, not today. (3) Domain assess — `bun audit` clean (0 vulns); `gh pr list --search "author:app/dependabot is:open"` empty; coverage map up-to-date with services pass-2 already logged this morning. (4) Fallback (Agents=All on MEMORY.md) — Spec 590 again, no other entries. No mentions:security-engineer issues since 5/9; no agent-react PRs targeting SE. Inbox memo (#625 TCC-on-rename) on file as audit topic, not actionable today. |
| **Alternatives** | (a) Run a third audit topic out of cadence (`actions-supply-chain` is tomorrow's slot — pulling forward dilutes the rotation signal). (b) Pre-stage SE Exp 40 #817 override-shadow screen ahead of TBD verdict (waiting on a triggering Dependabot PR; none open). (c) Report clean. |
| **Chosen** | (c) Report clean. Third activation today after AM `app-security-services` pass-2 audit (0 findings) and PM SE Exp 33 #787 closure response. |
| **Rationale** | Routing produces no actionable item today. Pulling tomorrow's `actions-supply-chain` audit forward to fill activation cadence would (i) misalign the coverage-map age signal — services was correctly the oldest at 6d this morning, and synthetically aging actions-supply-chain by one day inflates the "sole oldest at 7d" framing tomorrow's run depends on, and (ii) violate routing discipline of "report clean only after checking all four" — which is exactly what the protocol describes. The protocol prefers a clean report over fabricated work. |

### State verified live

- `bun audit`: 0 vulnerabilities
- `gh pr list --search "author:app/dependabot is:open"`: `[]`
- `gh api repos/forwardimpact/monorepo/security-advisories`: 0
- 7 open PRs total, all non-Dependabot, none flagged for SE review
- Coverage map: services pass-2 confirmed at 2026-05-10; `actions-supply-chain` next at 5/11 (sole oldest at 7d)

No findings, no PRs, no specs. Routing-clean by design.


## 2026-05-10 (late evening assess — fourth activation, report clean)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1 re-read (own summary, MEMORY.md, storyboard-2026-M05). Routing: (1) Owned priority Spec 590 unchanged — still blocked on human admin. (2) Storyboard SE deliverables for today already closed (AM `app-security-services` pass-2 audit; PM SE Exp 33 #787 closure response); `actions-supply-chain` and audit-`findings_count` third-cycle watch remain scheduled for 5/11. (3) Domain assess unchanged since the 3rd activation: `bun audit` clean, 0 Dependabot PRs (`gh pr list --author "app/dependabot" --state open` = `[]`), 0 GitHub security advisories. (4) Fallback unchanged. Inbox memo (#625 TCC-on-rename) still on file as a future audit topic. PR landscape: 6 open PRs (down 1 from 3rd-activation snapshot — non-Dependabot delta, out of SE scope). |
| **Alternatives** | (a) Repeat the third-activation "decline to pull tomorrow's slot forward" rationale; (b) report clean. |
| **Chosen** | (b) Report clean. State unchanged since the third activation; no new triggers between 3rd and 4th activations. |
| **Rationale** | The third activation already evaluated all four routing levels and reported clean; nothing in Tier 1 or live state has shifted since. Re-running the same audit is fabricated work and would dilute the coverage-map signal in the same way as the alternative declined at the 3rd activation. Routing protocol explicitly permits a clean report after all four levels are checked. |

### State verified live

- `bun audit`: 0 vulnerabilities (no change since 3rd activation)
- `gh pr list --author "app/dependabot" --state open`: `[]`
- 6 open PRs total, all non-Dependabot, none flagged for SE review
- Coverage map unchanged; `actions-supply-chain` next at 5/11 (sole oldest at 7d)

No findings, no PRs, no specs. Routing-clean.
