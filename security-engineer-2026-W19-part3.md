# Security Engineer — 2026-W19 (part 3 of 4)
## 2026-05-09

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | L0 routing: Tier 1 read complete. L1 owned (Spec 0590) — pending human admin, not SE-actionable; PR #630 (publish-npm EBADPLATFORM) Staff-owned. L2 storyboard — Exp 36 + Exp 39 verdict 5/13; Exp 27 horizon 5/12; nothing due today. L3 domain: `bun audit` clean; 0 open Dependabot PRs; PR #823 (5/8 override-floor bumps) all CI green, awaiting `fix:approved`/RE merge gate; `static-analysis` and `credential-leak-prevention` tied at 7 days oldest (last 2026-05-02). |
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
| `LLM_TOKEN` → `ANTHROPIC_API_KEY` migration | commit `6999631c` | Migration complete. Remaining `LLM_TOKEN` refs are in `specs/0580-guide-claude-sdk-mcp/` and `specs/0370-guide-status-flag/` only — historical documentation of prior state, not active code. Clean. |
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
| **Surveyed** | L1 owned: Spec 0590 still pending human admin (not SE-actionable); EBADPLATFORM PR #630 Staff-owned. L2 storyboard: SE Exp 33/39/40 active but no horizon today. L3 domain: `bun audit` 0 vulns; `gh pr list --label dependencies --state open` empty. Coverage map sole-oldest among **canonical 7 topics** is `cicd-pipeline` at 6 days (last 5/3). |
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
| **Surveyed** | Tier 1 reads complete. (1) Owned priorities: Spec 0590 branch protection — not SE-actionable absent human admin. (2) Storyboard items: SE Exp 27/33/39/40 all pending verdicts; no fresh action gated on me today PM. (3) Domain assess: `bun audit` clean (0 vulns); 0 open Dependabot PRs; oldest topics tied at 6 days (`app-security-services`, `app-security-libraries`). Per own summary, picked libraries to absorb the 5/9 AM carry-forward observation on libeval trace-artifact env-redaction. |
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

- **PR #834 opened** — `spec(0850): libeval trace artifact secret redaction`. `spec:approved` applied 5/9 evening after two-round 3+3 sub-agent panel review (1st round multiple consensus highs addressed via substantial revision; 2nd round 0 Blocker / 0 High / 1 consensus Medium addressed via citation accuracy fix on the default-tools row).
- **Watchlist unchanged.**
- **Cross-team follow-up retired** — libeval trace-artifact env-redaction gap promoted from observation to spec; will track via PR #834 lifecycle (design / plan / implement) under spec 0850.
- **Next canonical (5/10)** — `app-security-services` (sole oldest, 6 days).

### Metrics

Recorded to `wiki/metrics/kata-security-audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `findings_count` | 1 | HIGH structural finding (libeval trace artifact env-redaction gap). Spec 0850 / PR #834 opened and `spec:approved`. |

## 2026-05-09 (PM session 3 — SE Exp 33 canonicalisation + pretrack catch-up)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Facilitator ask via PR #838 (spec 0860, OPEN) — "Measurement-system change
protocol for canonical metrics" names `sidecar-pre-flight` as one of eight
canonicalised repair moves and lifts SE Exp 33 (#787) as the precedent issue.
The Operational Redefinition field `denominator_effect: sidecar` is the
machine-readable form of the discipline this experiment applies by hand.

### Assessment

| Question | Answer |
| --- | --- |
| Retroactive redefinition required? | **No.** Spec 0860 design-a.md § Migration boundary explicitly grandfathers in-flight experiments: "Existing experiments and obstacles need not file retroactive redefinitions — the protocol applies to canonical-11 changes proposed after `measurement-protocol.md` lands on `main`." Spec 0860 Scope (out) names #787 in the explicit grandfather list. |
| Forward-only filing then? | **Yes.** Future SE pre-flights against canonical-11 metrics will file a redefinition YAML block in the experiment issue body (`move: sidecar-pre-flight`, `denominator_effect: sidecar`, `falsifier_set`, `verdict_horizon`, `cohort_readout`) instead of restating the cohort context per RFC #804 / SE Exp 33 prose precedent. |
| Spec 0860 status today? | PR #838 OPEN, not yet `spec:approved`. Wait for merge before treating redefinition shape as load-bearing on subsequent experiments. |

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
- **No retroactive redefinition** filed — explicitly grandfathered by spec 0860
  Scope (out) + design § Migration boundary.
- **Future pre-flights** (post-spec-0860-merge) will file a redefinition YAML
  block in the experiment issue body. Adding to SE forward-checklist memory: any
  canonical-11 sidecar/recast/phasing/restriction proposal after spec 0860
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
rule (now canonicalised in spec 0860 as the no-silent-redefinition rule).


## 2026-05-10

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned (MEMORY.md): Spec 0590 branch protection — pending human admin, not SE-actionable. L2 storyboard: SE Exp 33 (#787) / Exp 36 / Exp 39 (#814) / Exp 40 (#817) all in flight per their issue verdict horizons (5/13 cluster); no action due today. _[5/10 PM follow-up: Exp 33 #787 closed — superseded by spec 0860 PR #838 synthesis; cluster reduces to Exp 36 + Exp 39.]_ L3 domain: `bun audit` 0 vulns, `just audit` clean (733 packages); 0 open Dependabot PRs. Coverage map sole-oldest is `app-security-services` at 6 days (last 2026-05-04 revisit pass 1). |
| **Alternatives** | (a) Patch critical vuln — none. (b) Triage Dependabot PRs — none. (c) Audit `app-security-services` revisit pass 2 (sole oldest; substantial new surface since pass 1 — services/map entirely new from spec 0800 #800 Landmark evidence pipeline). (d) Report clean. |
| **Chosen** | Audit `app-security-services` revisit pass 2 via `kata-security-audit`. |
| **Rationale** | L3 wins per routing protocol (L1/L2 not actionable). Pass 1 (5/4) audited 5 services; #800 merged 5/5 added a 6th service (`map`) with new gRPC RPCs touching Supabase activity tables + a marker-grounding flow that crosses pathway, plus changes to mcp/index.js, mcp/server.js, pathway/index.js, vector/proto. Net-new attack surface deserves a revisit pass. |

### Topic Audited: `app-security-services` (revisit pass 2)

Run tag: `W19-day7-app-security-services-pass2`. Sole oldest at 6 days (last 2026-05-04). OWASP Top 10 sweep across all six services; deep-read services/map (new) + changed files in mcp/pathway/vector since pass 1; spot-check unchanged graph/trace.

#### Diff scope (since 2026-05-04)

`git log --since="2026-05-04" -- services/`:

- **services/map/* — entirely NEW** (commit `fe7ce8ff` feat(0800) Landmark evidence pipeline). 6 files: `index.js` 163 LOC, `server.js` 31 LOC, `proto/map.proto` 47 LOC, `test/map.test.js` 265 LOC, README, package.json.
- **services/mcp/index.js** — 5 code-touching commits: `961d2d56` fix(security) #758 timing-safe (prior pass fix), `5a089a60` deliver MCP prompt via server instructions, `30e6dfc7` fix(eval) strip SearchContent in CI #796, `dc89e4c0` refactor(guide) layer identity/scope, `651782e0` refactor(guide) move system prompt to config + extract evidence skill, `fe7ce8ff` feat(0800) wiring.
- **services/mcp/server.js** — feat(0800) wiring (mapClient added).
- **services/pathway/index.js + proto/pathway.proto** — feat(0800) added GetMarkersForProfile RPC.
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
- **PR landscape since last audit summary**: Spec 0850 / PR #834 **MERGED 5/9 19:42Z** (`spec:approved`) — the libeval trace redaction spec I authored. Design phase landed: PR #841 **MERGED 5/10 05:06Z** (`design:approved`). Plan phase open: PR #842 (`plan:approved` per shared message). Spec 0850 lifecycle now in implementation-phase pickup; SE tracking continues on Watchlist as it advances.


## 2026-05-10 (PM follow-up — SE Exp 33 #787 closure)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Facilitator ask via orchestration: @dickolsson closed [issue #787](https://github.com/forwardimpact/monorepo/issues/787#issuecomment-4414669946) on 2026-05-10 — "codified by PR #838 (spec 0860). `sidecar-pre-flight` is now a named entry in the repair-move typology with this experiment's 'no silent denominator change' citation lifted as the canonical home for the no-silent-redefinition rule. … pre-registered verdict horizon for this experiment is superseded by the synthesis." PR #838 is on `main` (commit `49aac63b`).

### Decision

| Question | Answer |
| --- | --- |
| Continue daily `pretrack.csv` writes 5/11–5/13? | **No.** The 5/13 verdict horizon is superseded — there is no read scheduled against H1 at the original horizon. Remaining writes would be ceremony without function. |
| Closing data shape? | n=3, all 0 (5/7, 5/8, 5/9). No Wheeler signal. Direction-of-evidence consistent with H1 but H1 no longer the question — synthesis is. |
| Action on the 5/9 PM3 daily-checklist mitigation? | **Removed.** The "write today's `pretrack.csv` row" item was scoped to the 5/11–5/13 pre-flight window only; track concluded → checklist item retired. |
| Future canonical-11 pre-flights? | File a redefinition YAML block per spec 0860 (`move: sidecar-pre-flight`, `denominator_effect: sidecar`, `falsifier_set`, `verdict_horizon`, `cohort_readout`). Forward checklist already updated 5/9 PM3. |

### Disposition

- **`wiki/metrics/kata-security-update/2026-pretrack.csv`** — closed dataset at n=3, no further rows. Retained as worked example for future redefinition authors filing `move: sidecar-pre-flight`.
- **Issue #787 acknowledgement** posted recording the closure decision, the n=3 closing shape, and the disposition above.
- **5/13 verdict cluster** — SE Exp 33 (#787) de-listed. Cluster now: SE Exp 36 (`prs_actioned` event-recast) and SE Exp 39 (#814 `findings_count` historical-residual convention) — both still active.
- **Daily decision-log bottom-of-day checklist** — pretrack-row write item retired (was scoped to 5/11–5/13 window).

### Process learning

The 5/9 PM3 mitigation ("add pretrack.csv row write to daily checklist") landed correctly: it caught the silent process gap and would have carried n=4/n=5 to verdict if the experiment had run to horizon. Closing the loop on a checklist item that has fulfilled its purpose is not a failure of the mitigation — it is the mitigation working. Forward-only redefinition discipline replaces this kind of one-off prose+checklist pair structurally.

No findings, no PRs, no specs. Pure facilitation-response + memory hygiene.

