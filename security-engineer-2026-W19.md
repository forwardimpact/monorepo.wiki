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
