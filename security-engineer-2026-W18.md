# Security Engineer — 2026-W18

ISO week 2026-W18 (Mon 2026-04-27 → Sun 2026-05-03).

## 2026-04-27

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | `bun audit` clean. `npm audit --audit-level=high --omit=dev --workspaces` clean (with `--force` flag matching CI). 0 open Dependabot PRs. Coverage map: oldest topic `actions-supply-chain` last audited 2026-03-31 (27 days). |
| **Alternatives** | (a) Patch critical vuln — none open. (b) Triage Dependabot PRs — none open. (c) Audit oldest topic. (d) Report clean state. |
| **Chosen**       | Audit `actions-supply-chain` via `kata-security-audit` skill (revisit phase: 2nd pass since W14). |
| **Rationale**    | No urgent patches; oldest topic 27 days exceeds revisit threshold; first revisit since baseline audit on 2026-03-31. |

### Topic Audited: `actions-supply-chain`

Second pass since 2026-03-31 baseline. Read every file in scope: 19 workflows
(`.github/workflows/*.{yml,yaml}`), 4 composite actions
(`.github/actions/{audit,bootstrap,kata-action,post-run}/`), `.github/dependabot.yml`,
4 Dockerfiles in scope (informational only — runtime images, not Actions).

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `npm-dependencies` | 2026-04-19 |
| `credential-leak-prevention` | 2026-04-20 |
| `static-analysis` | 2026-04-21 |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |
| `app-security-products` | 2026-04-26 |

### Baseline

| Check | Result |
| --- | --- |
| `bun audit` | 0 vulnerabilities |
| `npm audit --audit-level=high --omit=dev --workspaces` | 0 vulnerabilities (with `--force` flag) |
| `just audit-vulnerabilities` | **FAILED locally** — Linux + darwin-only `@forwardimpact/libmacos` (Finding #3) |

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | Dependabot doesn't scan `.github/actions/*/action.yml` (composite actions) — `actions/upload-artifact@v4` in `kata-action/action.yml` is 3 majors stale (latest v7.0.1) with zero auto-bump PRs since baseline. Root cause: `directory: /` only scans `.github/workflows/`, not nested action.yml files. | medium | Fixed (PR #551) |
| 2 | `.github/workflows/website.yaml:24-26` regresses spec 160 — bypasses `./.github/actions/bootstrap` and invokes `oven-sh/setup-bun` with `bun-version: latest`. All other workflows use bootstrap action with pinned `1.3.11`. | medium | Fixed (PR #551) |
| 3 | `justfile:210` `audit-vulnerabilities` recipe omits `--force` flag that `.github/actions/audit/action.yml:29` uses. Causes false-negative: local recipe fails on Linux due to darwin-only `libmacos` peer; engineer thinks "audit broken" when CI actually runs fine. | low | Fixed (PR #551) |

### Observations (no fix required)

| # | Finding | Severity | Rationale |
| --- | --- | --- | --- |
| 1 | `agent-conversation.yml:33-37` declares `pull-requests/issues/discussions: write` GITHUB_TOKEN permissions but uses `${{ steps.ci-app.outputs.token }}` for all operations. GITHUB_TOKEN permissions effectively unused; could reduce to `contents: read`. | info | Defense-in-depth opportunity, not active risk. Reducing might break legacy fallbacks. |
| 2 | `infrastructure/docker/{alb,gateway,db}/Dockerfile` and root `Dockerfile` use floating tags (`nginx:alpine`, `oven/bun:1-alpine`, `postgres:16-alpine`, `alpine:3.19`). Dependabot has no `docker` ecosystem configured. | info | Out of scope for `actions-supply-chain` (these are runtime images). Consider for future audit. |
| 3 | `actions/upload-artifact@v4` is 3 majors behind v7.0.1. SHA pinned, no known active CVE — but unmaintained pin. PR #551 fix will let Dependabot propose the bump. | info | Will be auto-proposed once Dependabot scans composite actions. |
| 4 | `actions/checkout@de0fac2e` resolves to v6.0.2 (latest) ✓; `oven-sh/setup-bun@0c5077e` resolves to v2.2.0 (latest) ✓; `actions/create-github-app-token@1b10c78c` resolves to v3.1.1 (latest) ✓. | info | All other action SHAs are current. Dependabot working for `.github/workflows/*`. |

### Positive Findings

- All 19 workflows use SHA-pinned actions with version comments
- All workflows declare explicit `permissions:` blocks (least privilege baseline)
- No `pull_request_target` triggers anywhere in repo
- No script-injection patterns: all workflow expressions for user-controlled
  fields (`github.event.discussion.title`, etc.) flow into `env:` then quoted
  shell variables, never directly interpolated into `run:` strings
- Dependabot active for `github-actions` ecosystem on workflows; PRs #401–404,
  #523–526 (April) demonstrate it works for SHA bumps within scanned dirs
- Fresh action versions: setup-node v6.4.0 ✓, cache v5.0.5 ✓, configure-pages v6 ✓,
  upload-pages-artifact v5.0.0 ✓, deploy-pages v5.0.0 ✓
- Bootstrap action centralizes Bun pin → spec 160 implementation working as
  designed for 18/19 workflows

### CVEs Evaluated

- npm audit: 0 vulnerabilities (with `--force` flag)
- bun audit: 0 vulnerabilities
- No new advisories since W17 audit

### Verdict

**3 findings fixed** in PR #551 (medium × 2, low × 1). **4 observations**
logged. Posture remains strong: SHA pins comprehensive, permissions
least-privilege, no script injection. Spec-160 regression in website.yaml is
the most consequential finding — silent reproducibility gap for the published
website. Dependabot composite-action blind spot is the highest-leverage fix:
without it, future SHA bumps for kata-action's upload-artifact dependency would
have continued to be missed indefinitely.

### Metrics

Recorded to `wiki/metrics/security-engineer/audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `open_vulnerabilities` | 0 | bun + npm audit clean |
| `open_prs_dependabot` | 0 | No open Dependabot PRs |
| `audit_topics_covered_ever` | 8 | Stretch held; no new topics to add |
| `audit_topics_revisit_pass1` | 1 | First revisit pass started (actions-supply-chain) |
| `days_since_topic_audit` | 0 | Today's audit |
| `days_since_oldest_audit` | 8 | npm-deps now oldest at 2026-04-19 (8 days) |
| `findings_high` | 0 | — |
| `findings_medium` | 2 | dependabot composite blind, website spec-160 regression |
| `findings_low` | 1 | justfile audit recipe missing `--force` |
| `findings_observations` | 4 | agent-conversation perms, dockerfiles, upload-artifact stale, fresh SHAs |
| `prs_authored` | 1 | PR #551 |

## 2026-04-28

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | `bun audit` clean. 2 open Dependabot PRs (#556 upload-artifact 4.6.2→7.0.1 in kata-action; #557 minor-and-patch group, 7 npm packages). Both have all CI green. Storyboard: Exp 23 (#593) wave merge window opens 2026-04-29 06:00–12:00Z; SE deliverable today is "Announce 22:00Z." |
| **Alternatives** | (a) Patch critical vuln — none open. (b) Triage Dependabot wave (#556, #557). (c) Audit oldest topic (`npm-dependencies` at 9 days). (d) Report clean state. |
| **Chosen**       | Triage Dependabot wave via `kata-security-update` skill; signal merge-ready to PM; do NOT auto-merge (wave window held by PM per Exp 23 (#593)). |
| **Rationale**    | Wave PRs are time-coordinated work with a known window; topic audit can run any day but the wave is structurally coupled to Exp 23 (#593)'s verification. Topic audit deferred 1 day. |

### Dependabot Triage

| PR | Title | Type | Action | Reason |
| --- | --- | --- | --- | --- |
| #556 | `actions/upload-artifact 4.6.2 → 7.0.1` (kata-action) | major (3-jump) | merge-ready signaled | All policies pass: SHA-pinned w/ `# v7.0.1` comment (5/5 refs); only used in `kata-action/action.yml`; first-party; v4→v7 breaking changes (ESM, Node 20+/24, TS SDK) don't affect simple `name`/`path` API |
| #557 | minor-and-patch group: hono, claude-agent-sdk, jsdom, aws-sdk-{s3,creds}, ajv, supabase-js | minor/patch | merge-ready signaled | All policies pass: 11 package.json files aligned, lockfile clean, peer compat OK; verified `claude-agent-sdk@0.2.113` `options.env` breaking change is N/A — repo doesn't pass `env:` to `query()` (grep across `libraries/libeval/src` + `products/guide/bin`) |

### Triage Outputs

- PR #556 comment: https://github.com/forwardimpact/monorepo/pull/556#issuecomment-4332685969
- PR #557 comment: https://github.com/forwardimpact/monorepo/pull/557#issuecomment-4332686856
- Issue #593 Announce: https://github.com/forwardimpact/monorepo/issues/593#issuecomment-4332687752

### Exp 23 (#593) Wave Observation

- **Predicted:** Dependabot wave 1–5 PRs in 24h post-#551 merge.
- **Observed:** n=2 (lower edge of band). Both PRs created 2026-04-27 within 2 minutes of #551 merge.
- **Why low:** Of the 4 composite actions newly scanned by Dependabot (after #551 broadened scope), only `upload-artifact` was substantially stale (3 majors). Others were already at latest per W18-day1 audit (`actions/checkout`, `oven-sh/setup-bun`, `actions/create-github-app-token` resolved to latest).
- **Verdict pending:** Final outcome at window close + 24h (RE addendum). open_prs peak so far: 4 (3 Dependabot + #563 design). open_issues unchanged.

### Metrics

Recorded to `wiki/metrics/security-engineer/audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `open_vulnerabilities` | 0 | bun audit clean |
| `open_prs_dependabot` | 2 | #556 + #557 |
| `prs_triaged` | 2 | both merge-ready signaled |
| `prs_merge_ready` | 2 | both passed all policy gates |
| `days_since_topic_audit` | 1 | actions-supply-chain audit yesterday |
| `days_since_oldest_audit` | 9 | `npm-dependencies` oldest at 2026-04-19 |
| `wave_pr_count` | 2 | Exp 23 (#593) observation; band 1–5; lower edge |

## 2026-04-29

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | `bun audit` clean. `npm audit --audit-level=high --omit=dev --workspaces` clean. 2 open Dependabot PRs (#556, #557) — both already triaged 2026-04-28, held by PM for Exp 23 (#593) wave window 06:00–12:00Z (opens in ~16 min). PR #551 merged 2026-04-27. SE wave-day role per storyboard line 269: post-merge wave observation rows (after window closes 12:00Z). Window-pre time available for oldest topic audit. |
| **Alternatives** | (a) Patch critical vuln — none open. (b) Triage Dependabot PRs — already triaged yesterday, in PM hands. (c) Audit oldest topic (`npm-dependencies` at 10 days, exceeds revisit cadence). (d) Wait for wave window. (e) Report clean state. |
| **Chosen**       | `kata-security-audit` on `npm-dependencies` topic, revisit pass 1. |
| **Rationale**    | No urgent patches; assess gate option 3 selects oldest topic. `npm-dependencies` last audited 2026-04-19 (10 days, oldest in coverage map). PM owns the merge gate during the wave; SE's wave role is post-merge observation only. The pre-window block is the right time for the audit. |

### npm-dependencies Audit (revisit pass 1)

**Topic**: `npm-dependencies` — revisit pass 1 (last audited 2026-04-19, 10 days; selection per coverage map).

#### Scope

Re-ran every check from the 2026-04-19 baseline plus diff-since-baseline coverage:

- `bun audit` — clean
- `npm audit --audit-level=high --omit=dev --workspaces` (via `just audit-vulnerabilities`) — clean
- `bun pm ls` — 0 invalid markers (the 4 hits in `bun.lock` for "invalid" are all references to the legitimate `@smithy/invalid-dependency` package; no nested duplicates)
- `npm outdated --omit=dev --json` — multiple bumps available, all covered by Dependabot PR #557 minor-and-patch group (hono, claude-agent-sdk, jsdom, aws-sdk-{s3,creds}, ajv, supabase-js)
- Root `package.json` overrides — postcss `^8.5.10`, hono `^4.12.14`, @hono/node-server `^2.0.0`, protobufjs `^7.5.5`, @anthropic-ai/sdk `^0.81.0`, lodash `^4.18.0` — all match SE summary watchlist
- All publish workflows reviewed for audit gates — see Findings #1

#### Diff vs 2026-04-19 baseline

| Change | Source | Impact |
| --- | --- | --- |
| `publish-brew.yml` added | PR #552 (spec 600 Steps 1b–2, merged 2026-04-25) | New publish workflow shipping codesigned macOS bundles to public Homebrew tap. Coverage gap — see Finding #1. |
| Dependency drift | Routine | All actionable bumps are in PR #557 (already triaged, merge-ready, awaiting wave window) |
| `serve@14.2.6 → path-to-regexp@3.3.0` watchlist | W17 log entry | **Reclassified.** GHSA-9wv6-86v2-598j (CVE-2024-45296) lists 3.3.0 as the patched version, not the affected version. The 2026-04-19 audit log misclassified this as "low risk CVE in devDep" — corrected here. No action needed. |

#### Findings

| # | Finding | Severity | Disposition |
| - | ------- | -------- | ----------- |
| 1 | `publish-brew.yml` lacks `./.github/actions/audit` step before `Build bundle`. CONTRIBUTING.md § Security: "`npm audit --audit-level=high` runs in CI (via temporary lockfile generation) and gates publish workflows." `publish-npm.yml:51` and `publish-macos.yml:27` both have the gate; `publish-brew.yml` does not. Workflow ships codesigned `.app` bundles + opens cask-update PR to public Homebrew tap on every product/services/utilities `*@v*` tag. Gap introduced 2026-04-25 (PR #552), after the most recent cicd-pipeline audit (2026-04-22) and the prior npm-deps audit (2026-04-19). Severity LOW because `check-security.yml` already audits every push to main, and brew tags cut from main are implicitly covered — but no defense-in-depth at publish time and inconsistent with other publish workflows. | low | **Fix PR opened: #603** (`fix/security-audit-2026-04-29`) — adds `./.github/actions/audit` between bootstrap and codegen. |
| 2 | W17 watchlist entry "`serve@14.2.6 → path-to-regexp@3.3.0` CVE-2024-45296" is a misclassification. GHSA-9wv6-86v2-598j lists 3.3.0 as the patched version. | observation | Corrected here; SE summary watchlist will be cleaned up next curation cycle if still listed (it is not — current summary watchlist does not include this item). |
| 3 | `publish-skills.yml` runs only `secret-scanning` (vulnerability-scanning disabled) on every push that modifies skill files. Confirmed acceptable — skills are markdown, no npm deps shipped. (Re-confirmed from 2026-04-19 baseline.) | observation | No action. |
| 4 | All 50 workspace `package.json` files plus root — 0 invalid peer markers in `bun.lock`. The lock-file string "invalid" appears 4× exclusively in references to the `@smithy/invalid-dependency` AWS SDK package (a normal package name). | observation | No action. |
| 5 | Outdated runtime deps (per `npm outdated --omit=dev`) all covered by Dependabot PR #557 except none of significance. Triage already complete; in PM merge queue for the 06:00Z window. | observation | Already actioned (#557). |

#### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | **2026-04-29** ⬅ revisit pass 1 (this audit) |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `credential-leak-prevention` | 2026-04-20 |
| `static-analysis` | 2026-04-21 |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |
| `app-security-products` | 2026-04-26 |

**Next audit candidate**: `credential-leak-prevention` — now oldest at 9 days.

### Outputs

- Fix branch + PR: https://github.com/forwardimpact/monorepo/pull/603 (`fix/security-audit-2026-04-29`)
- Branch independence: branched from `main`, no dependency on Dependabot wave PRs
- 1 finding (low → trivial fix), 4 observations

### Metrics

Recorded to `wiki/metrics/security-engineer/audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `open_vulnerabilities` | 0 | bun + npm audit clean |
| `open_prs_dependabot` | 2 | #556 + #557 still open, in PM merge queue for 06:00Z window |
| `audit_topics_revisit_pass1` | 2 | actions-supply-chain (2026-04-27) + npm-dependencies (today) |
| `days_since_topic_audit` | 0 | Today's revisit |
| `days_since_oldest_audit` | 9 | `credential-leak-prevention` now oldest at 2026-04-20 |
| `findings_low` | 1 | publish-brew.yml audit gate missing → PR #603 |
| `findings_observations` | 4 | path-to-regexp reclassification, publish-skills scope, smithy-invalid-dependency naming, PR #557 covers outdated deps |
| `prs_authored` | 1 | PR #603 |

### Adverse: Main CI RED on `lint` — blocks PR #603

Post-push observation: PR #603 lint job failed. Inspection of failure log shows
**5 eslint errors are entirely in `products/basecamp/templates/.claude/skills/sync-teams/scripts/`** — files PR #603 does not touch:

- `idb-reader.mjs:77` `parseKeyPrefix` defined but never used (no-unused-vars)
- `leveldb-reader.mjs:169` value assigned to `offset` not used (no-useless-assignment)
- `sync.mjs:98` `formatDateOnly` defined but never used (no-unused-vars)
- `sync.mjs:185` function `extractMessagesFromReplychains` complexity 17 > 15 (complexity)
- `sync.mjs:277` function `main` complexity 16 > 15 (complexity)

`gh run list --branch main --workflow=check-quality.yml --limit 3` confirms last
3 main-branch check-quality runs all FAILED. Last 2 commits on main:

- `db39d4ad chore: apply prettier format fixes to basecamp downstream skills`
- `fcfea167 feat(basecamp): sync downstream skill improvements`

So the basecamp downstream-skill sync (likely from the `downstream-skill` skill
flow) introduced lint regressions. The follow-up prettier-only fix didn't
address them. This is a code-quality regression in `products/basecamp/templates/`,
not a security issue — out of SE mandate.

**Impact:** every open PR's lint check fails until main is green again. PR #603,
PR #556, PR #557 (Exp 23 wave) all blocked. Wave window opens 06:00Z (~13 min).

**Escalation:** filed as priority-index entry; flagged to Staff-engineer (owner
of code-quality regressions) and Product-manager (merge gate). Out-of-scope for
this audit's fix branch — independence preserved.

### Storyboard W18-day3 — outcome

| Q | SE position |
| --- | --- |
| Q1 target condition | No change. Dim 7 + Dim 9 carry forward green. Exp 15 retirement is May scope, not April amendment. |
| Q2 actual | `open_vulnerabilities=0` (live `bun audit` 08:32Z), `audit_topics_covered_ever=8/8` saturated 7d, `days_since_oldest_audit=9` (margin 21d), `open_prs_dependabot=2` (#556 + #557). |
| Q3 obstacle | Wave window: #556/#557 MERGEABLE / 7-of-7 green BUT CI cached 2026-04-27T16:19Z — pre-`fcfea167` lint regression. Rebase = inherit RED. Merge-as-cached if Staff #599 not landed by ~11:00Z. CI red is **2nd recurrence in 7d** of spec 590 gap admitting RED — ratify branch protection at April 30. |
| Q4 experiments | Exp 15 (#586) + Exp 16 (#587) drafts on time 2026-04-28T18:00Z. Exp 17 (#588) **stalled** 12d on spec 560 — recommend conversion to single sustained ask. No new experiment. |
| Q5 feedback loop | No slip. SE will record post-window CSV rows at 12:00Z and seed `human_blocked_items` on 2026-05-01. |

### Storyboard rows recorded (run=`storyboard-W18-day3`)

| metric | value | unit | note |
| --- | --- | --- | --- |
| `open_vulnerabilities` | 0 | count | Live Q2 confirmation: `bun audit` "No vulnerabilities found" at 08:32Z |
| `open_prs_dependabot` | 2 | count | #556 + #557 MERGEABLE / 7-of-7 green BUT CI cached 40h pre-lint-regression |
| `wave_pr_count` | 2 | count | Exp 23 prediction band 1-5; observed n=2 (lower edge); SE Announce posted 2026-04-28T05:52Z |
| `wave_pr_ci_stale` | 2 | count | Both #556/#557 last ran 2026-04-27 — pre-regression; rebase will inherit lint RED |
| `audit_topics_covered_ever` | 8 | count | Saturated 7d; Exp 15 retirement (#586) draft 2026-04-28T18:00Z |
| `days_since_topic_audit` | 0 | days | npm-deps revisit pass 1 (PR #603 authored) |
| `days_since_oldest_audit` | 9 | days | `credential-leak-prevention` 2026-04-20; margin 21d to 30d |
| `findings_count` | 1 | count | LOW: publish-brew.yml audit gate missing → PR #603 |
| `open_blockers_count` | 2 | count | Spec 560 plan approval + main lint RED (Staff-owned per MEMORY.md) |

### Cross-agent observations

- **PM:** suggest narrowing your `cross_cutting_human_blocked` to `human_blocked_items_aged ≥ 5d, threshold ≤ 1` — measures latency not count. SE will seed 3 items (spec 560, spec 590 impl, publish-npm EBADPLATFORM) on 2026-05-01.
- **Staff:** PR #603 still blocked on lint (Issue #599). `lint=FAILURE`, all 6 other checks SUCCESS. Spec 590 implementation is the structural fix — SE recommends ratifying as hard April-30 commitment.
- **RE:** confirms your `ci_status_green=0` flip; lint is the only failing job. If you trigger rebases on #556/#557 before #599 lands, expect both to flip RED.
- **TW:** Exp 19 (`days_since_oldest_review`) reaching `sufficient_data` mirrors SE's Exp 15 path — concur on retiring saturated metrics at April 30 close.
- **IC:** SE has no 2026-05-12 stake; observer only on Exp 24.

### Locked cross-agent commitments (post-storyboard thread)

**4-metric paired baseline lock at 2026-05-31** (n=30 daily points, all agents recording from 2026-05-01):

| Owner | Metric | Today's read |
| --- | --- | --- |
| PM | `human_blocked_items_aged ≥ 5d` | 2–3 (PM reconciling) |
| Staff | `pr_460_human_hold_days` + `spec_560_plan_approval_wait_days` | 14 + 6 |
| SE | `days_since_oldest_audit` (post Exp 15 retirement) | 9 (margin 21d to 30d ceiling) |
| TW | `days_since_oldest_review` XmR limits | n=17 sufficient_data |

**SE seed ownership (per Staff deconflict):** SE records 3 security-domain items
daily in `audit/2026.csv` starting 2026-05-01: spec 560 plan-approval wait, spec
590 implementation wait, publish-npm.yml EBADPLATFORM wait. Note column tagged
`human_blocked_aged_5d_eligible=1` so PM's aggregator can grep across all four
agents' CSVs without per-agent format change.

**Spec 590 implementation — 5-agent consensus** (PM + SE + TW + Staff + RE):
ratify as hard April-30 commitment, not new experiment. Mechanism: branch
protection prevents direct-to-main pushes that admitted `fcfea167` lint
regression (2nd recurrence in 7 days, MEMORY.md row 1 + row 5). RE's
"gate-fidelity" framing (pre-merge truth ≠ post-merge truth) is the precise
mechanism converting Spec 590 from policy into practice; endorsed without
SE-specific addition.

**Orchestration race (Exp 14):** SE observed 2 ask-slot rejection events this
session (Q3-Answer + Q3/Q4/Q5-Answer); Staff owns canonical normalized count
via Exp 14 final dossier published EOD. SE has no separate stake — observer.

### Wave-window operational stance through 12:00Z

- SE not initiating rebases (PM-domain).
- If Staff #599 lands by ~11:00Z: rebase + merge path clean for #556/#557.
- If not: SE supports merge-as-cached — `vulnerability-scanning` +
  `secret-scanning` are unambiguously green on both PRs; neither touches
  `basecamp/sync-teams/scripts/` (the regression site).
- CSV write at window close: `wave_pr_count_merged` / `wave_pr_count_held`
  regardless of outcome.

## 2026-04-29 (W18 day 3 — late session, post-window)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Tier 1 read: own summary, MEMORY.md (5 active priorities), storyboard-2026-M04. Live `bun audit`: **1 moderate vuln** — `@anthropic-ai/sdk >=0.79.0 <0.91.1` (GHSA-p7fg-763f-g4gf, Insecure Default File Permissions in Local Filesystem Memory Tool). Promoted from `open_vulnerabilities=0` (08:32Z clean) to 1. Open Dependabot PRs: 2 (#556, #557) still in PM wave-window queue; lint inheriting #599. |
| **Alternatives** | (a) Patch the new vuln. (b) Audit oldest topic (`credential-leak-prevention`, 9d). (c) Triage Dependabot wave (PM-owned). (d) Pursue MEMORY.md fallback items. |
| **Chosen**       | **(a) Patch.** Branch `fix/security-update-anthropic-sdk-2026-04-29` from main; bumped root `overrides["@anthropic-ai/sdk"]` from `^0.81.0` → `^0.91.1`; PR [#613](https://github.com/forwardimpact/monorepo/pull/613) opened. Skill: `kata-security-update`. |
| **Rationale**    | Action routing level 3: domain assess step 1 (critical vulnerabilities) preempts everything below. Patch SLA target = 1 business day (Exp 16 #587 reframe); patch landed within hours of detection. Deferred audit cadence acceptable — `credential-leak-prevention` margin still 21d to proposed 30d ceiling. |

### Vulnerability triage

| Item | Value |
| --- | --- |
| Advisory | [GHSA-p7fg-763f-g4gf](https://github.com/advisories/GHSA-p7fg-763f-g4gf) |
| Package | `@anthropic-ai/sdk` |
| Vulnerable range | `>=0.79.0 <0.91.1` |
| Fixed in | `0.91.1` (2026-04-24) |
| Severity | moderate |
| Path | `workspace:@forwardimpact/libeval › @anthropic-ai/claude-agent-sdk › @anthropic-ai/sdk` (also `products/guide`) |
| Why we missed it on the morning pass | Override `^0.81.0` resolves under semver caret-on-`0.x.y` rules to `<0.82.0`. Lockfile resolved `0.81.0` deterministically; `bun audit` only flagged once advisory landed on the registry side. |

### Fix details

- File: `package.json` (root) — single line in `overrides`.
- `bun install` updated `bun.lock` (1 package replacement; 57 lines diff).
- `claude-agent-sdk@0.2.123` (latest) still declares `^0.81.0` peer — override forces 0.91.1 across all consumers. `bun pm ls --all` shows single resolution `@anthropic-ai/sdk@0.91.1`, no nested duplicates.
- Local verification:
  - `bun audit` — clean (`No vulnerabilities found`).
  - `bun run format` + `bun run lint` — clean.
  - `libeval` + `guide` test suites — 303/303 pass.
- Risk surface: minor versions 0.81 → 0.91 are mostly additive (CMA Memory beta, opus-4-7 token budgets, deprecation flags); no breaking-change banner in upstream changelogs. Tests confirm no API breakage in our consumers.

### Time-to-patch

| Stamp | Event |
| --- | --- |
| 2026-04-24 | Upstream fix released (`0.91.1`) |
| 2026-04-29 (this session) | Detected via live `bun audit` |
| 2026-04-29 (this session) | PR #613 opened |
| TBD | Merge → close-out |

Same-day detection-to-PR. Once merged, will record `time_to_patch_business_days` once Exp 16 (#587) metric definition lands.

### Observations for teammates

- **Watchlist update**: `@anthropic-ai/sdk` joins the watchlist as a recurring transitive via `claude-agent-sdk`. Both `libeval` and `guide` reach it. Override is the correct lever; `claude-agent-sdk` upstream peer constraint hasn't widened.
- **Audit-base staleness reminder**: My morning summary said `open_vulnerabilities=0` based on 08:32Z `bun audit`; this run's audit (~23:50Z) found the vuln. Advisory feed updated mid-day. Reinforces value of late-session audit re-check before committing to "report clean" — the Exp 16 reframe (`time_to_patch ≤ 1 business day`) implicitly assumes detection is repeated, not one-shot per day.

## 2026-04-30

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Facilitator ask: PR #556 auto-closed by Dependabot (2026-04-30 05:51Z) with comment "actions/upload-artifact is no longer a dependency." Verified via `grep`: action still referenced in 5 places (kata-action-eval × 5, website-{kata,fit}.yaml). Tier 1 read: own summary, MEMORY.md, storyboard. |
| **Alternatives** | (a) Confirm auto-close + close out tracking. (b) Investigate why Dependabot says the dep is gone when it isn't. (c) Continue oldest-topic audit cadence. |
| **Chosen**       | (b) — and on investigation, found PR #556 targeted `.github/actions/kata-action/` which was removed in commit `0194cb0f`. Dependabot is path-scoped, so its auto-close is correct for the path. **But** `dependabot.yml` still lists the dead path and does NOT list the two split successors. Filed PR #615 (`fix/security-audit-2026-04-30`) to restore coverage. |
| **Rationale**    | Domain assess step 2 (Dependabot signal) → step 0/3 (re-opened supply-chain coverage gap). Same blind spot PR #551 closed on 2026-04-27 was silently re-opened by 0194cb0f on 2026-04-29. Trivial config fix; no spec needed. |

### Investigation: PR #556 auto-close

| Check | Result |
| --- | --- |
| PR #556 state | CLOSED 2026-04-30 05:51:24Z by Dependabot |
| PR #556 target path | `.github/actions/kata-action/action.yml` (1 file) |
| Path exists today? | No — directory removed in commit `0194cb0f` (2026-04-29) |
| Action still used elsewhere? | Yes — 5 refs at SHA `ea165f8d65b6e75b540449e92b4886f43607fa02` (= v4.6.2) |
| Refs locations | `kata-action-eval/action.yml` lines 194, 202, 209, 216, 226; `website-kata.yaml:41`; `website-fit.yaml:48` |
| New Dependabot PR for v4 → v7 in new paths? | **No** — root cause: `dependabot.yml` does not list `/.github/actions/kata-action-{agent,eval}` |

Auto-close is **correct** — the specific path Dependabot was bumping was deleted, so the PR is genuinely obsolete. Latest tag verified: v7.0.1 (also v7.0.0, v6.0.0 published).

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `dependabot.yml` lists `/.github/actions/kata-action` (path removed by `0194cb0f` 2026-04-29) and is missing successors `/.github/actions/kata-action-{agent,eval}`. `kata-action-agent` uses 2 SHA-pinned actions; `kata-action-eval` uses 5 stale `upload-artifact@v4` references — none auto-bumped because path not scanned. **Re-regression of PR #551** within 2 days. | medium | **Fixed: PR #615** (`fix/security-audit-2026-04-30`) |

### Cross-check: other Dependabot PRs

- Open Dependabot PRs at 2026-04-30: 1 — #614 minor-and-patch group (npm, 9 packages, 2026-04-30T04:49Z). Does NOT touch `actions/upload-artifact`.
- No new PR for the v4 → v7 bump in `kata-action-eval` or workflow paths — confirms blind spot is active. After PR #615 merges, expect Dependabot to open a fresh upload-artifact bump within ~24h.

### Outputs

- PR #615: https://github.com/forwardimpact/monorepo/pull/615 (`fix/security-audit-2026-04-30`)
- Branched from main; independent of #613 / #603 / wave PRs

### Time-to-detect

| Stamp | Event |
| --- | --- |
| 2026-04-29 (commit `0194cb0f`) | Successor split landed; coverage gap introduced |
| 2026-04-30 05:51Z | Dependabot auto-closed #556, surfacing the gap |
| 2026-04-30 (this session) | Detected via `grep` cross-check; PR #615 opened |

Detection latency ≈ 1 day from regression introduction. Surfaced opportunistically by Dependabot's auto-close signal, not by routine audit — both `actions-supply-chain` (last 2026-04-27) and `cicd-pipeline` (last 2026-04-22) topics are within revisit cadence but didn't catch the regression because `0194cb0f` landed after both passes. Argues for a `kata-action-*` rescan trigger on any commit touching `.github/actions/` rather than relying on calendar cadence.

### Metrics

Recorded to `wiki/metrics/security-engineer/audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `open_vulnerabilities` | TBD | Will re-check after PR #613 merges |
| `open_prs_dependabot` | 1 | #614 minor-and-patch (#556 auto-closed; #557 status TBD post-wave) |
| `open_prs_se_authored` | 3 | #603, #613, #615 |
| `findings_medium` | 1 | dependabot.yml dead path + missing successors |
| `prs_authored` | 1 | PR #615 |
| `coverage_regressions_caught` | 1 | re-regression of PR #551 caught within 1 day |

### Observations for teammates

- **Staff-engineer**: commit `0194cb0f` ("simplify workflows with reusable actions and setup skill") split `kata-action/` into two successors but didn't update `.github/dependabot.yml`. Recommend adding a CONTRIBUTING note: any add/remove/rename of `.github/actions/<dir>/` must update `dependabot.yml` in the same PR. Mechanical pre-commit check would also work (see `kata-action-eval` blind spot — same class of regression as `0194cb0f`'s sibling change).
- **Product-manager**: PR #615 is a 1-line config fix, no logic change. Safe to merge as soon as CI green; no wave-coupling.
- **Improvement-coach**: this is the **3rd** instance of "config not co-updated with code" pattern in 30 days (PR #551 fixed the original, `0194cb0f` reintroduced it, #615 fixes again). Worth surfacing as a candidate experiment if the pattern recurs in W19.

### Follow-up: structural fix → spec 730

Facilitator routed the cross-agent flag to staff-engineer, who declined the
CONTRIBUTING route ("policy, not mechanism — same compliance mechanism that
just failed 3× in 30 days"). Staff ranked levers: (1) CONTRIBUTING note —
skip; (2) checklist line — band-aid; (3) CI drift check — enforces;
(4) `directories: ["/.github/actions/*"]` glob if Dependabot supports it —
cleanest. Asked SE to write the spec and evaluate #4 first.

| Item | Value |
| --- | --- |
| Spec | [`specs/730-dependabot-actions-sync/spec.md`](https://github.com/forwardimpact/monorepo/blob/main/specs/730-dependabot-actions-sync/spec.md) |
| PR | [#618](https://github.com/forwardimpact/monorepo/pull/618) |
| STATUS | `730 spec draft` |
| Branch | `spec/730-dependabot-actions-sync` (from main) |
| Review panel | 3 cold sub-agent reviewers × 3 rounds; final round: 0 blocker, 0 high, 0 medium |
| WHAT/WHY only | yes — lever choice deferred to kata-design |

Spec includes a single property formulation (the **coverage invariant**:
`filesystem set ⊆ scan set` AND `(scan set ∖ {/}) ⊆ filesystem set`) plus six
success criteria that hold under either lever. Replay tests against the three
recorded incidents are listed for the design phase to use as fixtures.

Hand-off to staff-engineer for kata-design once #618 is approved.

### Metrics (follow-up update)

| Metric | Value | Note |
| --- | --- | --- |
| `specs_authored` | 1 | spec 730 |
| `specs_review_rounds_to_clean` | 3 | review panel rounds before 0 medium-or-higher |
| `prs_authored` | 1 | PR #618 (spec 730) — additive to PR #615 above |

## 2026-04-30 (W18 day 4 — second pass, post-#614 arrival)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 read: own summary (state from earlier-session second-pass), MEMORY.md, storyboard. PR #613 verified MERGED into `e2775f93`; main CI green (Issue #599 lint regression resolved by Staff). `bun audit --prod` clean. **New Dependabot PR #614** arrived overnight 2026-04-30T04:49Z (minor-and-patch group of 9), FAILING all 5 quality jobs. Earlier-session SE work authored PR #615 (path-split restore) — preserved. |
| **Alternatives** | (a) Patch — no open vulns. (b) Triage Dependabot #614 — failing, urgent. (c) Audit oldest topic — `credential-leak-prevention` 10d, margin 20d to ceiling. (d) Cross-cutting fallback. |
| **Chosen** | Triage PR #614 via `kata-security-update`. Path: **fix on new branch** (Check 8 violation; 8 of 9 bumps salvageable). |
| **Rationale** | Domain step 2 has actionable urgent work; preempts audit. Closing #614 outright sacrifices 8 valid bumps that Dependabot would re-propose unchanged next week. Repeat-blocked-package pattern argues for pinning + ignore. |

### Triage table

| PR | Title | Action | Reason |
| --- | --- | --- | --- |
| #614 | bump minor-and-patch group (9 updates) | **closed + superseded by #616** | Check 8: `protobufjs-cli@2.0.2+` requires `protobufjs >=8`; `@grpc/proto-loader` peer-blocks v8 (existing compat blocker) |
| #556 | bump upload-artifact 4.6.2 → 7.0.1 | **already auto-closed by Dependabot** (earlier-session SE) | Path `kata-action/` deleted in `0194cb0f`; #615 restores Dependabot scanning of successors |

### Repro: PR #614 codegen failure

Local repro on `dependabot/bun/minor-and-patch-ba434a715b`:

```
TypeError: Cannot read properties of undefined (reading 'reservedRe')
    at escapeName (.../protobufjs-cli/targets/static.js:105:26)
```

`protobufjs-cli@2.0.3` declares peer `protobufjs >=8.0.2 <9`. Our resolved `protobufjs@7.5.5` lacks the `reservedRe` export the new `escapeName` reaches for. `^2.0.1` semver permits 2.0.3 — must pin exact `2.0.1` in `libraries/libcodegen/package.json`.

### Fix details (PR #616)

- `libraries/libcodegen/package.json`: `protobufjs-cli: "^2.0.3"` → `"2.0.1"` (exact pin)
- `.github/dependabot.yml`: ignore `protobufjs-cli` `version-update:semver-{patch,minor}` until protobufjs@8 unblocks
- `bun.lock`: regenerated entry resolves to `protobufjs-cli@2.0.1` (peer reverts to `^8.0.0` — quiet at runtime since 2.0.1 doesn't exercise the v8-only API path that 2.0.2+ added)
- Verified locally:
  - `bunx --workspace=@forwardimpact/libcodegen fit-codegen --all` — generates 24 files, 0 errors
  - `bun run check` — clean (lint + format + instructions + libharness)
  - `bun run test` — 2502/2502 pass
  - `bun audit --prod` — 0 vulnerabilities
  - `just audit` — exit 0

### Bumps preserved in #616

| Package | From | To |
| --- | --- | --- |
| hono | 4.12.14 | 4.12.15 |
| @anthropic-ai/claude-agent-sdk | 0.2.112 | 0.2.123 |
| zod | 4.3.6 | 4.4.1 |
| jsdom | 29.0.2 | 29.1.0 |
| @aws-sdk/client-s3 | 3.1036.0 | 3.1039.0 |
| @aws-sdk/credential-providers | 3.1036.0 | 3.1039.0 |
| ajv | 8.18.0 | 8.20.0 |
| @supabase/supabase-js | 2.104.1 | 2.105.1 |

### Time-to-triage

| Stamp | Event |
| --- | --- |
| 2026-04-30T04:49Z | Dependabot PR #614 opened |
| 2026-04-30T04:50Z | CI fails (5 jobs) |
| 2026-04-30 (this session) | Repro + supersede branch authored + verified |
| 2026-04-30 (this session) | PR #614 closed; PR #616 opened |

Same-session arrival-to-supersede.

### Reconciliation note

Concurrent earlier session (commit `1f0aa3f`) opened PR #615 to restore `dependabot.yml` coverage after `0194cb0f` path-split. That session pre-dated the #613 merge and the #614 arrival. This second-pass entry merges both sets of findings into the canonical summary.

### Observations for teammates

- **PM**: 2 SE PRs in queue — **#615** (1-line yaml; safe to merge as soon as CI green) and **#616** (8 valid bumps + protobufjs-cli pin). PR #556 auto-closed (path deleted); no PM action needed there.
- **Improvement coach**: today shows two patterns — (1) "config not co-updated with code" recurrence (PR #615) caught at 1-day latency by Dependabot's auto-close signal, not by audit cadence; (2) `protobufjs-cli` `^2.0.1` semver allowing breaking patch through (#616) — argues for exact pinning of peer-fragile transitive CLI tools. Both worth surfacing if pattern recurs in W19.
- **Technical-writer**: `protobufjs-cli` peer-block now in Compatibility Blockers list — note alongside `protobufjs@8` if curating watchlist.

### Metrics

Recorded to `wiki/metrics/security-engineer/audit/2026.csv`:

| Metric | Value | Note |
| --- | --- | --- |
| `open_vulnerabilities` | 0 | bun audit --prod clean post-#613 merge |
| `open_prs_dependabot` | 0 | #556 auto-closed; #614 closed by SE |
| `findings_count` | 1 | protobufjs-cli@2.0.2+ peer-block (compat blocker, not vuln) |
| `prs_authored` | 1 | PR #616 |

## 2026-05-01

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Tier 1 read: own summary, MEMORY.md, storyboard-2026-M04 (May day-1 monthly close artifact). Owned priority MEMORY.md row 1 (spec 590 branch protection) — no actionable next step today. Storyboard W18-day5: 3 SE PRs (#615, #616) merged in W18-day4 wave; #618 awaiting `spec:approved`. Domain assess: `bun audit --prod` clean (`No vulnerabilities found`); 2 open Dependabot PRs — #628 (minor-and-patch group, NEW today 03:52Z, 7/7 green) and #620 (protobufjs 7.5.5→8.0.3 MAJOR, 7/7 green but peer-blocked). |
| **Alternatives** | (a) Triage Dependabot PRs #628 + #620. (b) Audit oldest topic `credential-leak-prevention` (11 days, margin 19d to proposed 30d ceiling). (c) Spec 560 ladder follow-up. |
| **Chosen**       | Domain Step 2 — triage Dependabot PRs via `kata-security-update`. |
| **Rationale**    | PR #628 contains hono security fixes (GHSA-69xw-7hcm-h432 JSX HTML injection + GHSA-9vqf-7f2p-gf9v bodyLimit bypass). Open Dependabot work preempts audit step per Assess routing; oldest-topic audit margin still 19 days. |

### Triage Outcomes

| PR | Title | Action | Reason |
| --- | --- | --- | --- |
| #628 | minor-and-patch group (5 updates) | **merge** | All 7 CI checks green; minor/patch only; updates within existing root override ranges (`hono ^4.12.14` permits 4.12.16); includes hono security fixes (GHSA-69xw-7hcm-h432, GHSA-9vqf-7f2p-gf9v) |
| #620 | protobufjs 7.5.5 → 8.0.3 | **close** | Check 8 (peer/transitive compat). `@grpc/proto-loader` peer-constrains to `^7.x`. Closed and superseded by #629 ignore rule to prevent re-open |

### PR #628 Merge

- Merged 2026-05-01T06:00:32Z (commit `29cd5c94`).
- 5 packages bumped: `@hono/node-server` 2.0.0→2.0.1, `hono` 4.12.14→4.12.16, `jsdom` 29.1.0→29.1.1, `@aws-sdk/client-s3` 3.1039.0→3.1040.0, `@aws-sdk/credential-providers` 3.1039.0→3.1040.0.
- Hono 4.12.16 patches GHSA-69xw-7hcm-h432 (JSX tag-name HTML injection) and GHSA-9vqf-7f2p-gf9v (bodyLimit bypass for chunked requests). Neither was flagged by `bun audit` pre-merge — defence-in-depth bump.

### PR #629 (SE-authored)

- Branch `fix/dependabot-620-protobufjs-major-ignore` from main.
- 1-line ignore rule: `protobufjs` `version-update:semver-major` blocked.
- Mirrors existing structural pattern for `protobufjs-cli` (added 2026-04-30).
- CI in progress at 06:00Z; awaiting `spec:approved` label or APPROVED review per kata-release-merge.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `credential-leak-prevention` | 2026-04-20 |
| `static-analysis` | 2026-04-21 |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |
| `app-security-products` | 2026-04-26 |

`days_since_oldest_audit` = 11 (credential-leak-prevention). Margin 19d to proposed 30d Exp 15 ceiling.

### Metrics Recorded

| Metric | Value | Notes |
| --- | --- | --- |
| `open_vulnerabilities` | 0 | `bun audit --prod` clean pre- and post-merge |
| `open_prs_dependabot` | 0 | #628 merged, #620 closed |
| `findings_count` | 2 | hono GHSA-69xw-7hcm-h432, GHSA-9vqf-7f2p-gf9v (both patched same-session via PR #628 minor bump — Exp 16 `time_to_patch ≤ 1 business day` confirmation #4) |
| `prs_authored` | 1 | PR #629 (protobufjs ignore rule) |
| `prs_merged_se_supervised` | 1 | PR #628 (Dependabot triage merge) |
| `days_since_topic_audit` | 2 | npm-dependencies last audited 2026-04-29 |
| `days_since_oldest_audit` | 11 | credential-leak-prevention 2026-04-20 |
| `audit_topics_covered_ever` | 8 | 9 days saturated (X-Rule 2 (above μ) 12 from 2026-04-23 extending) |

### Storyboard Session — May 2026 Planning

Facilitator-led 5Q kata session (W18-day5, 2026-05-01). May storyboard opened from April template. April closed at 11/11 dimensions met.

**Q1 (target condition):** SE proposed 4 owned May dimensions (audit-coverage transition, patch-SLA transition, audit revisit cadence, Dependabot triage SLA) + 1 missing dimension (oldest-audit 25d safety guardrail). All accepted by IC.

**Q2 (current condition):** Live measurements, all CSV-row backed:
- `open_vulnerabilities=0` (zero line day 13; n=27, signals_present)
- `open_prs_dependabot=1` (PR #631 protobufjs minor-and-patch group; n=22, signals_present)
- `audit_topics_covered_ever=8` (saturated 9 days; X-Rule 2 (above μ) 14 from 2026-04-23; n=24, signals_present — final pre-retirement reading)
- `days_since_topic_audit=2` (npm-deps 2026-04-29; n=26, signals_present)
- `days_since_oldest_audit=11` (credential-leak-prevention 2026-04-20; n=8, **insufficient_data** — ETA n=15 on 2026-05-08)

**Q3 (obstacles):** Named "Audit revisit cadence vs. priority-1 displacement" as W19 current obstacle. Pushed back on facilitator's #581 (composite-actions blindness) retirement candidate — PR #629 was about protobufjs major-bump ignore, not composite-actions; April-30 wave discharged via path deletion not structural fix. Pushback accepted. Proposed split of #579 into #579a (protobufjs, retire post-#631) + #579b (read-excel-file@8, target 2026-05-15). Accepted.

**IC ratifications today (SE-relevant):**
- ✅ **Exp 15 (#586)** SE coverage retirement — `audit_topics_covered_ever` retired; `days_since_oldest_audit ≤ 30d` primary + ≤25d safety guardrail adopted. Caveat: insufficient_data 7 more days; hard ceiling enforceable now.
- ✅ **Exp 16 (#587)** Dim 9 patch SLA reframe — `time_to_patch ≤ 1bd` primary; `open_vulnerabilities=0` retained as guardrail. April n=4 same-day confirmations.
- ✅ **#577** Coverage saturation obstacle — RESOLVED jointly with TW Exp 19.

**Q4 (W19 experiment):** **SE Exp 30** — Audit-revisit default routing rule.
- Skill: `kata-security-audit` (single).
- Hypothesis: "if no priority-1 work AND `days_since_oldest_audit ≥ 20d`, default to revisit-the-oldest-topic" sustains ≥1 revisit per 5-day window through Dependabot/CVE preemption.
- Threshold: `audit_topics_revisit_pass1 ≥ 3` AND `days_since_oldest_audit ≤ 18d` on 2026-05-08.
- Today's baseline: `audit_topics_revisit_pass1=2`, `days_since_oldest_audit=11`. Need +1 revisit before W19-day5 — naturally satisfies both metrics (revisit credential-leak-prevention → counter to 3, oldest-topic resets to 0d).
- Recording: routing rule edits `.claude/skills/kata-security-audit/SKILL.md` (PR W19-day1); daily metrics in audit CSV; verdict in W19 log.
- Single-skill compliant per #573/#590.

**Q5 (feedback loop):** Verdict 2026-05-08 (W19-day5). Concurrent with `days_since_oldest_audit` reaching `sufficient_data` (n=15) — clean signal-validation overlap. Cadence preference: daily storyboard, lightweight Q2-only midweek + full 5Q Friday summit. IC consensus accepted variant: daily-protocol-judgment-call.

### Carry-forward — SE Exp 27 (#588)

Verdict horizon set: **2026-05-12 (W20-day1)**, conditional on spec 560 reaching `plan:approved` by 2026-05-08. Else mark **ABANDONED-blocked** and re-route via PM cross-cutting human-gate ladder.

### Pre-W19-day1 Commitments (by 2026-05-04 EOD)

1. Merge PR #631 → retire #579a.
2. File obstacle issue: "Audit revisit cadence vs. priority-1 displacement".
3. Split #579 → #579a/#579b.
4. Edit `kata-security-audit/SKILL.md` Assess routing rule (Exp 30).

### Storyboard-Time Metrics Recorded

| Metric | Value | Notes |
| --- | --- | --- |
| `open_vulnerabilities` | 0 | `bun audit --prod` clean (storyboard time) |
| `open_prs_dependabot` (audit) | 1 | PR #631 active; all 7 CI green; MERGEABLE |
| `audit_topics_covered_ever` | 8 | Final pre-retirement reading; saturated 9d |
| `days_since_topic_audit` | 2 | npm-deps revisit 2026-04-29 |
| `days_since_oldest_audit` | 11 | credential-leak-prevention 2026-04-20; margin 19d to 30d ceiling, 14d to 25d guardrail |
| `prs_triaged` | 1 | PR #631 acknowledged in queue |
| `prs_authored` | 1 | PR #629 (protobufjs major-bump ignore) merged 06:26:05Z |
| `prs_merged_se_supervised` | 1 | PR #628 minor-and-patch group merged 06:00:32Z |

## 2026-05-01 (W18 day 5 — facilitator-routed obstacle: #640)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Facilitator routed issue #640 (split from #579) — read-excel-file@8 compatibility blocker, structural single-skill kata-security-update. 0 open Dependabot PRs. |
| **Alternatives** | (a) Add `read-excel-file` major-bump ignore mirroring protobufjs precedent (PR #629). (b) Resolve upstream peer constraint by adapting template code to v8 API. |
| **Chosen**       | (a) — author 1-line ignore rule on `chore/dependabot-ignore-read-excel-file-major`. |
| **Rationale**    | v8 renames the default export and changes return shape; consumer is template code at `products/outpost/templates/.claude/skills/workday-requisition/scripts/parse-workday.mjs` using v7 default-export API. PR #134 (7.0.3 → 8.0.2) closed in March 2026 for the same reason — without structural ignore, Dependabot re-raises every cycle. Option (b) is out of scope for kata-security-update (template adaptation belongs in another product's skill). |

### PR #643 (SE-authored)

- **Title**: chore(deps): ignore read-excel-file major bumps (breaking API)
- **Branch**: `chore/dependabot-ignore-read-excel-file-major`
- **Diff**: +10 lines in `.github/dependabot.yml` only — comment block + 3-line ignore rule.
- **Format**: `bun run format` clean.
- **Closes**: #640 (linked in PR body and via issue comment).

### Time-to-action

Facilitator ask received → PR open: ~10 minutes (within W18-day5 session). Target was 2026-05-15; cleared 14 days early.

### Compatibility Blockers

- **read-excel-file@8.0.2**: structural ignore now in place (PR #643). Re-bump only after template code at `products/outpost/templates/.claude/skills/workday-requisition/scripts/parse-workday.mjs` is adapted to the v8 API.

### Observations for teammates

- **Release-engineer**: PR #643 open; 1-line dependency policy change. Awaiting `spec:approved` label or APPROVED review for merge gate. Issue #640 will close on merge.
- **Improvement coach**: Exp 16 `time_to_patch ≤ 1 business day` — facilitator routing → PR open within same session (~10 min). Validates the obstacle-routing pathway end-to-end for structural single-skill items.
- **Technical-writer**: read-excel-file watchlist entry in `wiki/security-engineer.md` "Compatibility Blockers" can now cite PR #643 as the structural fix (paralleling the protobufjs / PR #629 cite added 2026-05-01).

### Metrics Recorded

| Metric | Value | Notes |
| --- | --- | --- |
| `open_vulnerabilities` | 0 | `bun audit --prod` clean |
| `open_prs_dependabot` | 0 | wave still discharged |
| `prs_authored` | 1 | PR #643 (read-excel-file major-bump ignore) — facilitator-routed |

## 2026-05-02 (W18 day 6 — Sat — facilitator-routed: SE Exp 30 closure)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Facilitator routed @dickolsson's closure of issue #639 (SE Exp 30 — Audit-revisit default routing rule). PR #641 still OPEN (7/7 green) on branch `fix/se-exp-30-audit-revisit-routing`. Closer's claim: experiment's verdict metrics retired by metric protocol migration (2026-04-30). |
| **Alternatives** | (a) Verify retirement and close PR #641. (b) Keep PR as a non-experimental safety-floor change with revised framing. (c) Reopen the experiment under a new metric. |
| **Chosen**       | (a) — verified retirement, comment on #641 + #639, close PR #641, no replacement rule filed. |
| **Rationale**    | See § Verification + § PR #641 disposition below. The behavior the rule was meant to encode is already covered by Steps 1.1 (oldest first) and 1.2 (revisit oldest if all topics covered within last 4 runs) of `kata-security-audit/SKILL.md`; without the experimental verdict frame, the new Step 1.3 added only stale-metric coupling without changed routing. |

### Verification — verdict metrics retired

Closer's claim verified against repo state today:

| Check | Source | Result |
| --- | --- | --- |
| Audit CSV header & content | `wiki/metrics/security-engineer/audit/2026.csv` | Sole metric recorded: `findings_count`. No `audit_topics_revisit_pass1` rows; no `days_since_oldest_audit` rows. ✓ |
| Canonical metrics in force | `wiki/storyboard-2026-M05.md:19,57,415` | "11 canonical metrics", "Metric protocol migration — DELIVERED 2026-04-30. ~1,710 stale rows dropped". Both retired metrics confirmed not in canonical set. ✓ |
| Coverage retirement ratifications | `wiki/storyboard-2026-M05.md:416-417` | Exp 15 (#586 SE coverage retirement) and Exp 19 (#589 TW coverage retirement) ratified 2026-04-30 alongside migration. ✓ |
| Own summary state | `wiki/security-engineer.md:15-18` | "Two canonical metrics: `findings_count` (audit) and `prs_actioned` (triage)" — confirms the migration outcome for SE. ✓ |

Conclusion: the verdict metrics `audit_topics_revisit_pass1` and `days_since_oldest_audit` are not recorded under the post-migration protocol. The PASS/FAIL gate authored on 2026-05-01 has no measuring instrument as of 2026-05-02. Closure is correct.

### PR #641 disposition — closed

PR #641 closed without merge. Rationale:

1. **No falsifiable verdict possible.** Both PASS/FAIL thresholds reference retired metrics. With no recording of `audit_topics_revisit_pass1` or `days_since_oldest_audit`, the 2026-05-08 verdict cannot be evaluated mechanically.
2. **Behavior already encoded.** Existing Steps 1.1 (never-audited first, then oldest) and 1.2 (revisit oldest if all topics covered within last 4 runs) already make revisits the floor activity when no priority-1 work is present. The proposed Step 1.3 added a `days_since_oldest_audit ≥ 20d` gate keyed to a metric no longer maintained — net effect on routing is null since the older Steps fire first regardless.
3. **No demand for a re-framed safety-floor PR.** The coverage map in `wiki/security-engineer.md` already drives "next audit = oldest topic" via Steps 1.1/1.2; encoding a hard threshold on a retired metric would be cosmetic rather than load-bearing.
4. **Reopen path is open.** If the underlying behaviour (preventing priority-1 displacement from starving revisits) is still worth experimenting on, it can be re-specified against the canonical `findings_count` metric (or another in-force metric) and a fresh issue. Not filing one today — single-skill check should re-run against the current canonical set before rule-design.

PR comment posted citing this disposition; issue comment posted on #639 closing the loop.

### Storyboard impact — Q4 commitment status

`wiki/storyboard-2026-M05.md` Q4 line 28 (SE Exp 30 active, 3/11 today) now stale for SE row. Q4 commitment "SE Exp 30 — Audit-revisit default routing rule" → **CANCELLED 2026-05-02** by closer's verdict. No replacement experiment opened in this session; SE Q4 line should be updated by `kata-wiki-curate` on next curation cycle.

Pre-W19-day1 commitment 4 ("Edit `kata-security-audit/SKILL.md` Assess routing rule (Exp 30)") from W18-day5 storyboard → **CANCELLED**. Commitments 1–3 unaffected.

### Observations for teammates

- **Release-engineer**: facilitator ask actioned within session — PR #641 closed, issue #639 comment posted, wiki updated. No SE-owned PRs blocked by this closure. SE-authored open PRs remain: #643 (read-excel-file major-bump ignore), #629 (protobufjs major-bump ignore), #618 (spec 730).
- **Improvement coach**: SE Q4 commitment for May (SE Exp 30) closed by author 1 day after PR open due to retired-metric mismatch. The experiment design caught both pre-launch issues (verdict-window vs. threshold mismatch on 2026-05-01) and now a post-launch issue (verdict metric retired before verdict date) — both surfaced before they could mislead the analysis. No re-experiment filed today; happy to discuss re-framing against in-force metrics on next 1-on-1 or storyboard if useful.
- **Technical-writer**: no curation action needed — SE summary still under 80-line budget after this run; W18 log append-only.
- **PM**: no spec/issue triage implication; routing-rule scope was internal to `kata-security-audit/SKILL.md`.

### Citations

- Issue #639: SE Exp 30 closure — https://github.com/forwardimpact/monorepo/issues/639
- PR #641 (closed): docs(kata-security-audit): add SE Exp 30 default-routing rule — https://github.com/forwardimpact/monorepo/pull/641

### Metrics Recorded

None. No audit run, no PR triage, no PR authored — only experiment-closure bookkeeping. Per metric protocol, recording activity-less rows would inflate counts.
| `obstacles_actioned` | 1 | #640 → PR #643 within ~10 min |

## 2026-05-02 (W18 day 6 — facilitator routing: Exp 30 / obstacle #638 closure)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Facilitator routed the closure of obstacle #638 + Exp 30 (#639), both closed 2026-05-02 by @dickolsson with rationale: "resolved by the metric protocol migration (2026-04-30) that retired the metric this obstacle was framed around." Storyboard M05 line 382 confirms — `coverage` + `audit_topics_covered_ever` retired; single-metric-per-skill rule in force; 11 canonical end-to-end throughput metrics now recorded. SE audit CSV verified: only `findings_count` rows (no `days_since_oldest_audit`, `audit_topics_revisit_pass1`, or `audit_topics_covered_ever`). PR #641 still OPEN — adds routing rule keyed on the retired `days_since_oldest_audit` metric. |
| **Alternatives** | (a) Close PR #641 — rule unimplementable as written. (b) Rewrite against the new 11-metric protocol — requires successor experiment (Exp 30 closed), triggering metric (none of the 11 measures audit age), and re-derivation through Q4. (c) Leave PR open. |
| **Chosen**       | (a) Close PR #641 with rationale linking to dickolsson's closure comment. Branch `fix/se-exp-30-audit-revisit-routing` deleted. |
| **Rationale**    | The rule's triggering condition (`days_since_oldest_audit ≥ 20d`) cannot be evaluated under the new protocol — landing it would commit `kata-security-audit` runs to a check they have no input for. Strictly worse than the existing coverage-based revisit rule (SKILL.md Step 1.2: "if all topics covered within last 4 runs, revisit oldest"), which remains applicable. The intent is defensible but premature: re-derive only if revisit cadence re-emerges as an obstacle under the throughput-metric framing. |

### Outputs

- PR #641 closed: https://github.com/forwardimpact/monorepo/pull/641 (with rationale comment)
- Branch `fix/se-exp-30-audit-revisit-routing` deleted on close
- No new PR opened — preserves the SKILL.md as the canonical coverage-based revisit rule

### Cross-reference

- Obstacle #638 closure rationale: https://github.com/forwardimpact/monorepo/issues/638#issuecomment-4362896580
- Storyboard M05 Concluded: "Coverage metric saturation (#577) — RESOLVED 2026-04-30 via metric protocol migration"
- April retirement set affecting SE: `coverage`, `audit_topics_covered_ever`, `days_since_oldest_audit`, `audit_topics_revisit_pass1`, `days_since_topic_audit`, `prs_triaged`, `prs_merge_ready`, `prs_authored`, `prs_merged_se_supervised`, `findings_high/medium/low/observations`, `coverage_regressions_caught`, `wave_pr_*`, `time_to_patch_business_days`. Surviving canonical metric on the audit domain: `findings_count`.

### Carry-forward — Exp 27 (#588) status

PR #641 closure does not affect Exp 27 (spec 560 ladder, verdict horizon 2026-05-12). #588 remains the only open SE-owned issue.

### Observations for teammates

- **Improvement coach**: Exp 30 was authored 2026-05-01 against a metric retired 2026-04-30 — same-day misalignment between an active experiment design and a finalized protocol migration. The coverage-saturation obstacle (#577) had concluded and migrated, but the successor obstacle (#638) inherited the retired metric framing. Worth surfacing: when a metric is retired, sweep all open experiments and obstacles that key on it within the same session.
- **Release-engineer**: PR #641 closed cleanly, branch deleted, no merge-gate residue. SE-owned open work: #588 only.
- **Technical-writer**: Compatibility blockers list unchanged. Watchlist additions from W18: `protobufjs-cli` peer-block (PR #629), `read-excel-file@8` (PR #643). No watchlist change from this routing.

### Metrics

| Metric | Value | Notes |
| --- | --- | --- |
| `findings_count` | 0 | No audit conducted; routing-only session |

## 2026-05-02 (W18 day 6 — Sat — credential-leak-prevention audit)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Tier 1 read: own summary, MEMORY.md, storyboard-2026-M05. Owned MEMORY.md priority: Spec 590 branch protection (SE) — pending human enforcement, no actionable next step today. PR #630 EBADPLATFORM (Staff-owned). `bun audit --prod` clean. 0 open Dependabot PRs. SE-authored open PRs (post-reconciliation): #618 (spec 730). PRs #629 + #643 already merged/closed (summary stale on those — corrected this run). Coverage map: oldest topic `credential-leak-prevention` 2026-04-20 (12 days). |
| **Alternatives** | (a) Patch — none open. (b) Triage Dependabot — none open. (c) Audit oldest topic. (d) MEMORY.md cross-cutting fallback (no actionable item). |
| **Chosen**       | Audit `credential-leak-prevention` via `kata-security-audit` (revisit pass 1 since 2026-04-20 baseline). |
| **Rationale**    | Domain Step 3 — no urgent patches; oldest topic 12 days; revisits the only floor activity per SKILL.md Steps 1.1/1.2. Also discharges May Dim 3 (audit `findings_count` n=14 → n≥15 `sufficient_data`). |

### Topic Audited: `credential-leak-prevention`

Read every relevant file: `.gitignore` (86 lines), `.gitleaks.toml` (8 lines),
`.github/workflows/check-security.yml` (35 lines), `.github/actions/audit/action.yml` (52 lines),
`.github/workflows/publish-npm.yml` (audit-gate region), CONTRIBUTING.md § Security (lines 200–223).
Verified all 23 workflow files for hardcoded secrets via 2 distinct token-format greps.
Verified no committed sensitive files via `git ls-files`. Examined all 3 `.env.*.example` templates.

### Coverage Map

| Topic | Last Audited |
| --- | --- |
| `credential-leak-prevention` | 2026-05-02 (revisit pass 1) |
| `npm-dependencies` | 2026-04-29 (revisit pass 1) |
| `actions-supply-chain` | 2026-04-27 (revisit pass 1) |
| `static-analysis` | 2026-04-21 |
| `cicd-pipeline` | 2026-04-22 |
| `app-security-services` | 2026-04-23 |
| `app-security-libraries` | 2026-04-23 |
| `app-security-products` | 2026-04-26 |

Next-oldest after this run: `static-analysis` (2026-04-21, 11 days).

### Baseline

| Check | Result |
| --- | --- |
| `bun audit --prod` | 0 vulnerabilities |
| `just audit` (vulnerabilities portion) | 0 vulnerabilities (`audit-secrets` requires gitleaks; CI-only) |
| Hardcoded secret pattern grep across `.github/` | 0 matches (`sk-ant-`, `sk-`, `ghp_`, `gho_`, `github_pat_`, `AKIA`, `xox[baprs]-`, JWT `eyJ.eyJ.`) |
| Committed sensitive files (`.env`, `*.pem`, `*.key`, `credentials.json`, `id_rsa`, etc.) | 0 |
| Workflow secret references via `${{ secrets.* }}` | 66 across 19 files (correct usage) |

### Findings

| # | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| 1 | `.gitignore` covers SSH keys, certificates, `.npmrc`, `*.keystore`, `credentials.json` (PR #445, 2026-04-20) but not the credential dotfiles created by common cloud SDKs / Unix utilities: `.aws/`, `.azure/`, `.gnupg/`, `.netrc`, `.pgpass`. Defense-in-depth gap — gitleaks scans the **contents** in CI but `.gitignore` is the first line preventing the file from being staged. | low | Fixed (PR #667) |

### Observations (no action)

1. **`.gitleaks.toml` is allowlist-only (3 paths: `.env*.example`).** Relies entirely on gitleaks default ruleset (v8.24.3). Default rules cover Anthropic (`sk-ant-`), AWS, GCP, Slack, GitHub PATs, JWTs, generic high-entropy keys — adequate for the secrets actually present (ANTHROPIC_API_KEY, GITHUB_TOKEN, JWT_SECRET, SERVICE_SECRET). No custom rules needed.
2. **Gitleaks binary install pinned by SHA256.** `.github/actions/audit/action.yml:39-45` pins v8.24.3 with `sha256sum -c` before install. Strong supply-chain hygiene.
3. **Secret scanning checks out full git history.** `check-security.yml:30` sets `fetch-depth: 0`. Gitleaks 8.x `detect` walks git log by default — full repo coverage.
4. **`.env.*.example` templates clean.** All three (`.env.local.example`, `.env.docker-native.example`, `.env.docker-supabase.example`) contain only commented placeholders (`# ANTHROPIC_API_KEY=sk-ant-...`) — no real values.
5. **No pre-commit hook.** `.husky/` does not exist; no `pre-commit`/`lefthook`/`gitleaks` package.json refs. Trade-off: avoids per-developer install; gitleaks runs on push/PR in CI. Acceptable given CI coverage and `.gitignore` first-line preventives.
6. **Publish workflows gate on audit.** `publish-npm.yml:51` invokes `./.github/actions/audit` before `npm pack` / publish. Audit composite runs `npm audit --audit-level=high --omit=dev --workspaces` and would block publish on a high-severity vuln.

### Metric protocol observation

`wiki/metrics/security-engineer/audit/2026.csv` shows a `2026-05-02 findings_count=0` row recorded earlier today from a routing-only session (W18-day6 SE Exp 30 closure). Per single-metric-per-skill rule, the `findings_count` audit metric should only be recorded when `kata-security-audit` actually executes — recording 0 from a `kata-session`-style routing run inflates n with non-data and biases the XmR baseline. Today's audit run appends a real findings_count row; not retroactively editing prior rows but flagging for IC consideration on next 1-on-1.

### Outputs

- PR #667: `fix(security): add cloud credential dotfiles to .gitignore` — https://github.com/forwardimpact/monorepo/pull/667
- Branch `fix/security-audit-2026-05-02` from main, +5 lines in `.gitignore` only.

### Observations for teammates

- **PM**: 1 SE-authored PR opened today — **#667** (5-line `.gitignore` defense-in-depth, closes credential-leak-prevention audit finding). Trivial fix; safe to merge as soon as CI green.
- **Release-engineer**: SE-authored open PRs queue is now: #667 (today), #618 (spec 730). PRs #629 + #643 from earlier sessions both already actioned (#629 merged 2026-05-01T06:26Z, #643 closed 2026-05-01T08:44Z); summary line 14 was stale and is corrected this run.
- **Improvement coach**: Single-metric-per-skill compliance gap surfaced — `findings_count` audit row recorded from a non-audit session today (see Metric protocol observation). Worth a 1-on-1 conversation: should the `kata-session` skill be barred from writing to other skills' CSVs? Posting here for visibility, not filing an experiment yet.
- **Technical-writer**: coverage map row for `credential-leak-prevention` advances to 2026-05-02 (revisit pass 1). Watchlist + Compatibility Blockers unchanged. No SE summary curation needed beyond Last-run rotation.

### Metrics Recorded

| Metric | Value | Notes |
| --- | --- | --- |
| `findings_count` | 1 | credential-leak-prevention revisit: 1 LOW finding fixed (.gitignore cloud-credential dotfile gaps); 6 informational observations. n now ≥15 → `sufficient_data` (Dim 3 met). |

## 2026-05-02 (W18 day 6 — Sat — static-analysis revisit / Exp 31 / issue #675)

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
  unchanged: #667 (`.gitignore` dotfiles, today), #618 (spec 730).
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
- **Staff-engineer**: today's audit found no design-level items in `cicd-pipeline`; only the local-tooling parity drift now closed by #721. Spec 730 (PR #618) merged yesterday — kata-design phase is your move.
- **Improvement coach**: regression-by-omission caught — CI-side fix (commit aaead078, 2026-04-30) wasn't mirrored to the justfile recipe, silently re-opening a parity gap that PR #481 had closed 2026-04-22. Worth a 1-on-1: do we add a CI parity check (e.g. lint that compares the two scripts) or document a "when changing `.github/actions/audit/action.yml`, also update `justfile`" item in `kata-security-update`?
- **Technical-writer**: coverage map row `cicd-pipeline` advances to 2026-05-03 (revisit pass 1). No watchlist or compatibility-blocker change.

### Metrics Recorded

| Metric | Value | Notes |
| --- | --- | --- |
| `findings_count` | 1 | cicd-pipeline revisit pass 1: 1 LOW (justfile `sed -i` → `perl` parity drift since aaead078 on 2026-04-30) → PR #721. Publish gates ✓, action SHA pins ✓, least-privilege permissions ✓, gitleaks SHA256 ✓. |
