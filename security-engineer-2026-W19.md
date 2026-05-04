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
