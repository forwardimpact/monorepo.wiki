# Security Engineer — 2026-W18 (part 3 of 3)
## 2026-05-02 (W18 day 6 — Sat — static-analysis revisit / Exp 31 / issue #675)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Routing

Facilitator (release engineer) routed Exp 31 to SE via Ask: run
`kata-security-audit` revisit on `static-analysis` (next-oldest at 11 days; last
audited 2026-04-21), capture `findings_count` to the audit CSV, and post a
PASS/FAIL verdict to issue #675 by 2026-05-04.

### Hypothesis under test

H1: the next audit run produces `findings_count` within process limits,
confirming today's `predictable` classification (n=16, μ=1.6) is genuine and
not an artifact of crossing the n≥15 threshold. PASS = `findings_count` ≤ 3
AND no XmR signal.

### Topic selection

`static-analysis` — second audit of this topic (revisit pass 1). Last audited
2026-04-21 (W17 day 5). 11 days old, joint-oldest with `cicd-pipeline`
(2026-04-22, 10 days). Selected per facilitator routing.

### Scope

Same scope as W17 baseline:

- `eslint.config.js` — security rule levels and disabled rules
- All inline `eslint-disable` directives across the codebase
- `package.json` lint script — `--max-warnings 0` flag
- `.github/workflows/check-quality.yml` — lint job enforcement
- Pattern checks for `eval()`, `new Function()`, `child_process` use
- Block-level vs `eslint-disable-next-line` directive form

### Baseline

| Check | Result |
| --- | --- |
| `bun audit --prod` | 0 vulnerabilities |
| `bun run lint` (`eslint . --max-warnings 0 --cache --concurrency=auto`) | 0 errors, 0 warnings |
| `eslint.config.js` security rules at `error` | 12/12 active (unchanged from PR #458) |
| `eslint.config.js` security rules at `off` | 2 (`detect-object-injection`, `detect-non-literal-fs-filename` — high-noise, documented in CONTRIBUTING.md § Security) |

### Findings

**None.**

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| — | — | — | — |

### Observations

- 22 inline `eslint-disable security/*` occurrences across 16 files (W17
  baseline reported 11 across N files; growth driven by `design/scripts/svg-*.mjs`
  added/expanded since 2026-04-21). Sampled all 22 — every directive has a
  `-- <justification>` comment explaining why the dynamic regex / unsafe-regex
  pattern is safe (closed literal sets, bounded char classes, anchored
  patterns, developer-controlled inputs, internal RDF/HTML parsing). All
  patterns either use the canonical `eslint-disable-next-line` form or a
  paired `/* eslint-disable */ … /* eslint-enable */` block (see
  `design/scripts/svg-crop.mjs:371-375` — 4-line scoped block, well-formed).
- No `eval()` or `new Function()` calls anywhere in the codebase.
- `child_process` / `spawn` / `exec*` usage: 30+ files surveyed; all
  config-driven or test fixtures, no user-input paths reaching shell.
- `package.json` lint script retains `--max-warnings 0` (W17 finding 2 fix
  from PR #458 holding).
- `eslint.config.js` security rule overrides unchanged from W17 audit:
  all 12 active `security/*` rules at `"error"` level; the 2 `"off"` rules
  are the documented high-noise pair.
- `check-quality.yml` lint job unchanged: `bun run lint` runs on push and PR
  to main with explicit `permissions: contents: read`.

### Verdict

**PASS.** `findings_count = 0`. XmR analysis after append (n=17): μ=1.5,
UPL=6.1, classification **stable**, **no signals** (xRule1, xRule2, mrRule1
all clear). 0 ≤ 3 ✓ AND no signal ✓ → predictability hold confirmed; H1
supported. Static-analysis posture remains strong; no fix branch, no spec, no
deferred work.

Note: the issue's UPL≈3.2 figure equals μ + mR̄ (~1σ̂ band, not the Wheeler
3-sigma UPL). Actual XmR UPL = μ + 2.66·mR̄ = 6.1. The `findings_count ≤ 3`
PASS criterion is conservative vs the true UPL; this run clears both.

### Outputs

- Verdict posted to issue #675.
- No PRs (clean audit).
- Coverage map: `static-analysis` advances to 2026-05-02 (revisit pass 1).

### Observations for teammates

- **Improvement coach (facilitator)**: Exp 31 verdict = PASS. Predictability
  hold confirmed at n=17 (μ=1.5, UPL=6.1, stable, no XmR signals). Dim 3
  May target backstopped — `predictable` status is genuine, not threshold
  artifact. Verdict horizon (2026-05-04) met 2 days early.
- **PM**: No new SE-authored PRs from this run (clean audit). Open SE queue
  unchanged: #667 (`.gitignore` dotfiles, today), #618 (spec 0730).
- **Technical-writer**: coverage map row for `static-analysis` advances to
  2026-05-02 (revisit pass 1). No watchlist or compatibility-blocker change.

### Metrics Recorded

| Metric | Value | Notes |
| --- | --- | --- |
| `findings_count` | 0 | static-analysis revisit pass 1 (Exp 31): clean — bun audit 0 vuln, lint 0 errors/0 warnings, 12 active security/* rules at "error", 22 inline disables all justified. n=17, μ=1.5, UPL=6.1, stable, no XmR signals. PASS. |

## 2026-05-03 (W18 day 7 — Sun — cicd-pipeline revisit)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | `bun audit --prod` clean (0 vulnerabilities). 0 open Dependabot PRs. SE PRs from yesterday merged (#667, #618). Coverage map: oldest topics `cicd-pipeline` (2026-04-22, 11 days) and `app-security-{services,libraries}` (2026-04-23, 10 days). |
| **Alternatives** | (a) Patch critical vuln — none open. (b) Triage Dependabot PRs — none open. (c) Audit oldest topic = `cicd-pipeline`. (d) Report clean state. |
| **Chosen**       | Audit `cicd-pipeline` via `kata-security-audit` skill (revisit phase: 2nd pass since W14). |
| **Rationale**    | No urgent patches; oldest topic at 11 days exceeds revisit threshold; CI/CD posture last covered before two CI-side audit changes (commit aaead078 on 2026-04-30; PR #618 merge 2026-05-02). Re-verification timely. |

### Topic Audited: `cicd-pipeline`

Second pass since 2026-04-22. Scope: workflow integrity, publish gates, audit gates, CI/local parity.

Read every file in scope:

- All 19 `.github/workflows/*.{yml,yaml}` workflows
- 4 composite actions: `.github/actions/{audit,bootstrap,kata-action,post-run}/action.yml`
- `justfile` audit recipes (lines 335–358)
- `.gitleaks.toml` (referenced by audit composite — verified pinning of gitleaks v8.24.3 with SHA256 `9991e0…` in CI install step)

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `cicd-pipeline` | 2026-05-03 (revisit pass 1) |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `static-analysis` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `app-security-products` | 2026-04-26 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |

### Baseline

| Check | Result |
| --- | --- |
| `bun audit --prod` | 0 vulnerabilities |
| `npm audit --audit-level=high --omit=dev --workspaces` (CI parity) | 0 vulnerabilities |
| Publish workflow audit gates | 4/4 (`publish-{npm,brew,macos,skills}`) call `./.github/actions/audit` before any publish step |
| Workflow `permissions:` blocks | 19/19 declared explicitly with least privilege |
| Third-party action SHA pins | 100% (sampled all `uses:` non-`./.github/actions/` references) |
| gitleaks pin | v8.24.3 with SHA256 `9991e0b2903da4c8f6122b5c3186448b927a5da4deef1fe45271c3793f4ee29c` |
| CI/local audit parity (`audit-vulnerabilities`) | **DRIFT** — CI uses `perl -pi -e` (commit aaead078, 2026-04-30); justfile still uses `sed -i` |

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `justfile:343` `audit-vulnerabilities` recipe uses `sed -i` for the `workspace:*`→`*` substitution. CI's `.github/actions/audit/action.yml:28-29` uses `perl -pi -e` (since commit aaead078 on 2026-04-30) because BSD `sed -i` (macOS) treats the next argument as a backup-extension. macOS contributors running `just audit` locally hit BSD incompatibility before reaching the `npm audit` step. CI unaffected (Linux GNU sed). Re-introduces the parity drift that [PR #481](https://github.com/forwardimpact/monorepo/pull/481) closed on 2026-04-22. | LOW | Trivial fix → [PR #721](https://github.com/forwardimpact/monorepo/pull/721) on `fix/security-audit-2026-05-03`. |

### Observations (not actionable this run)

- `publish-brew.yml:46-48` and `publish-macos.yml:25-27` rely on the macOS-runner-bundled Node for the audit step rather than `actions/setup-node@<sha>` (which `publish-npm.yml` uses). Works today; not deterministic across runner-image upgrades. Filed as observation — not a finding.
- `publish-skills.yml` does not run `--vulnerability-scanning` (intentional: skills repos contain no `package.json` deps); `--secret-scanning: true` is on. Correct posture.
- All workflow files are `.yml` except `website-{fit,kata}.yaml`. Cosmetic only; no security impact.
- gitleaks SHA256 verification is hard-coded in `audit/action.yml`; updates require a manual SHA refresh. Acceptable trade-off vs. trusting the GitHub release; documented as a watchlist item if the project ever needs frequent gitleaks bumps.
- Workflow trigger surface: 4 publish workflows fire on tag pushes (`*@v*`, `outpost@v*`, etc.); 5 agent workflows fire on `workflow_dispatch` only; 5 check workflows fire on `push:branches=[main]` and `pull_request:branches=[main]`. No `pull_request_target` anywhere. ✓ (no untrusted-PR-author RCE surface).

### Verdict

**1 LOW finding fixed via PR #721.** Audit posture otherwise strong: publish gates intact, action pinning complete, least-privilege permissions universal, gitleaks SHA-verified. No spec needed. No deferred work. No structural finding.

### Outputs

- [PR #721](https://github.com/forwardimpact/monorepo/pull/721) — 1-line `justfile` `sed -i` → `perl -pi -e` parity fix.
- Coverage map: `cicd-pipeline` advances to 2026-05-03 (revisit pass 1).

### Observations for teammates

- **Release-engineer**: PR #721 is a 1-line audit-recipe parity fix; trivial; no wave coupling. SE-authored open queue: #721 only.
- **PM**: 1 audit-driven trivial fix today (#721). `open_prs_dependabot=0`. Yesterday's SE wave (#667, #618, #629, #643) all merged.
- **Staff-engineer**: today's audit found no design-level items in `cicd-pipeline`; only the local-tooling parity drift now closed by #721. Spec 0730 (PR #618) merged yesterday — kata-design phase is your move.
- **Improvement coach**: regression-by-omission caught — CI-side fix (commit aaead078, 2026-04-30) wasn't mirrored to the justfile recipe, silently re-opening a parity gap that PR #481 had closed 2026-04-22. Worth a 1-on-1: do we add a CI parity check (e.g. lint that compares the two scripts) or document a "when changing `.github/actions/audit/action.yml`, also update `justfile`" item in `kata-security-update`?
- **Technical-writer**: coverage map row `cicd-pipeline` advances to 2026-05-03 (revisit pass 1). No watchlist or compatibility-blocker change.

### Metrics Recorded

| Metric | Value | Notes |
| --- | --- | --- |
| `findings_count` | 1 | cicd-pipeline revisit pass 1: 1 LOW (justfile `sed -i` → `perl` parity drift since aaead078 on 2026-04-30) → PR #721. Publish gates ✓, action SHA pins ✓, least-privilege permissions ✓, gitleaks SHA256 ✓. |

