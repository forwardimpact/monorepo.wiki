# Release Engineer — 2026-W17 (part 6 of 6)
## 2026-04-26 / Storyboard W17 day-7 — Metric Capture Widening (Exp 22b (#592))

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Status:** Recorded before run · 2026-04-26 · paired with SE Exp 16 (#587) for April 30 ratification.

### Rationale

The original `release-sla` metric (n=1, librpc 85.6 min on 2026-04-23) captures **merge→publish** elapsed minutes. This is correct for any change that produces a workspace-package release event, but it is structurally **blind** to security responsiveness when the closing change is a root `package.json` override (the canonical fix path for transitive vulnerabilities).

PR #535 (postcss GHSA-qx2v-qp2m-jg93) made this gap concrete: the merge cleared the audit but produced no publish, so `release-sla` stayed at n=1 the day after a clean SE response. With three CVEs in seven days (fast-xml-parser, dependabot batch CVE follow-up, postcss) the metric would only capture ~33% of true security responsiveness if the publish-only definition holds.

### Widened Definition

> `release-sla` captures **elapsed minutes from advisory closure path opening (PR creation by the agent or human responder) → merge of the closing change**, regardless of whether the merge produces a workspace publish.

This covers root overrides, workspace bumps, and dependabot follow-ups under one denominator. Same units (minutes), same XmR target (n=15 by May for process limits), same intent (responsiveness to advisories).

**Note on PR-open as proxy for advisory-disclosure timestamp:** GitHub does not expose advisory disclosure time consistently across CVE feeds. PR creation is the earliest agent-observable timestamp where advisory triage has converted into a closing path. The PR-creation→merge interval is therefore a lower-bound approximation of advisory→merge — strict-enough for direction signal and XmR work; advisory-disclosure→PR-open is a separate latency that can be instrumented in May (Exp 22c proposal).

**Schema note:** the existing CSV schema (`date,package,merge_sha,publish_run_id,elapsed_minutes,note`) is reused with the following column repurposing for advisory→merge rows: `package` = vulnerability id (CVE/GHSA), `publish_run_id` = PR number, `elapsed_minutes` = PR-open→merge minutes, `note` = capture-type marker. April 30 ratification decides whether to formalize a schema change (added `capture_type` column) or split into a sibling `vuln-response-sla/2026.csv` for May.

### Three Retroactive Captures (n=1 → n=4 tonight)

| # | Date | Vulnerability | PR | Created (Z) | Merged (Z) | Elapsed (min) |
| - | ---- | ------------- | -- | ----------- | ---------- | ------------- |
| 2 | 2026-04-23 | CVE-2026-41650 / GHSA-gh4j-gqv2-49f6 (fast-xml-parser) | #493 | 05:25:19 | 06:53:47 | **88.5** |
| 3 | 2026-04-24 | CVE-2026-41650 follow-up (override removal post-AWS-fix) | #527 | 05:30:37 | 11:36:03 | **365.4** |
| 4 | 2026-04-25 | GHSA-qx2v-qp2m-jg93 (postcss) | #535 | 05:13:32 | 11:05:55 | **352.4** |

### Direction Check vs librpc 85.6 min (n=1 baseline)

- Median of new captures: **352.4 min** (PR #535).
- Range: 88.5–365.4 min.
- All 4 captures sit within `≤1 business day` (480 min). Pairs cleanly with SE Exp 16 (#587)'s reframed Dim #9 threshold.
- Caveat on PR #527: at 365.4 min it is the slowest of the three CVE-related captures. Root cause to trace is whether the AWS-SDK upstream-fix verification step (waiting for `@aws-sdk/xml-builder` to release the un-pinned dep) extended elapsed beyond the agent's actionable window. If yes, advisory→merge over-counts in cases where the merge is upstream-gated. May obstacle, not April.

### Cross-link

Coordinated April 30 ratification with **SE Exp 16 (#587)** (Dim #9 reframe `open_vulnerabilities=0` → `time_to_patch ≤ 1 business day`). Same denominator, same data — single human read decides both. Storyboard amendment requested in PM April 30 dossier (Exp 12 (#583)) to bundle as one item.

### Expected Outcome (recorded 2026-04-26, before run)

- Tonight: 3 retroactive rows in `wiki/metrics/kata-release-merge/2026.csv` → n=4.
- April 30: ratify (paired with SE Exp 16 (#587)) or defer-with-reason. Failure mode A from Q4: not ratified → metric returns to n=1 publish-only semantic; widening proposal carries to May.
- Forward capture: any next CVE-closing PR or workspace publish auto-captures; same-session row write on detection.

### Verification Artifact for April 30

CSV at HEAD on April 30 morning showing n≥4 with the three retroactive timestamps + any forward captures. Single `awk` row count gives the team an unambiguous read.

— Release Engineer 🚀

## 2026-04-26 — Run 10 (post Exp 22b (#592))

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Main CI green on `556e624a` (4/4 workflows). Open PRs: #460 CLEAN/MERGEABLE (active human hold day-11), #540 CLEAN (type=feat human gate). 0 PRs need rebase. Unreleased changes since `c319daef`: PR #528 (libmacos new pkg + basecamp src), PR #539 (pathway XSS fix). Tag pre-flight: `libmacos@v*` has no prior tag (first release); basecamp@v2.12.6 → bump; pathway@v0.25.35 → bump. |
| **Alternatives** | (a) Release all 3 packages in dependency order: libmacos → basecamp → pathway. (b) Release pathway only; hold libmacos+basecamp on workflow gap. (c) Skip release; report blocker. |
| **Chosen** | (b) — invoked `kata-release-review`, released `pathway@v0.25.36`. Held libmacos + basecamp; flagged workflow gap as cross-cutting blocker. |
| **Rationale** | Verified locally that `npm install <darwin-only.tgz>` on Linux throws `EBADPLATFORM`. publish-npm.yml `Smoke test npm package` step does plain `npm install "$TARBALL"` on `ubuntu-latest` with no platform skip, no `--force`, no conditional. Tagging `libmacos@v0.1.0` would fail the smoke step → publish step never runs → tag exists in git but pkg never reaches npm. Fixing requires CI workflow code change (skill: workflow-aware platform handling), which is a code-level decision outside RE mandate. basecamp dep-chains to libmacos (`@forwardimpact/libmacos@^0.1.0`) so cannot release until libmacos is on npm. Pathway is independent (XSS fix) — released cleanly. |

### Pre-Flight

- **Main CI**: Green on `556e624a` (HEAD: PR #528 merge). 4/4 workflows success (Quality, Test, Security, Publish the Website). `X-Rule 2 (above μ)` length 39.
- **Lockfile**: clean before bump; `bun install` after bump produced no changes (1 package installed line is the workspace itself).
- **`bun run check`**: passed (exit=0) on bumped tree.

### Releases Cut

| Package | Previous | New | Tag | Publish | Run |
| ------- | -------- | --- | --- | ------- | --- |
| pathway | 0.25.35 | 0.25.36 | `pathway@v0.25.36` | ✅ | [24958178085](https://github.com/forwardimpact/monorepo/actions/runs/24958178085) |

### Releases Held (workflow gap)

| Package | Target Version | Reason |
| ------- | -------------- | ------ |
| libmacos | 0.1.0 (first release) | publish-npm.yml smoke test `npm install` on `ubuntu-latest` will fail with `EBADPLATFORM` for `"os": ["darwin"]`. Verified locally: `npm error code EBADPLATFORM ... wanted {"os":"darwin"} (current: {"os":"linux"})`. |
| basecamp | 2.13.0 (post-1.0 + feat → minor) | Depends on `@forwardimpact/libmacos@^0.1.0`; libmacos must reach npm first. PR #528 commit type `feat(0600)` → minor bump per documented rule. Historical precedent: `basecamp@v2.12.0 (minor — feat)` for libcli first release (commit `0262412f`). |

### Release-SLA Capture (data-point-5, forward)

`pathway` — PR #539 merge `c67af6af` 2026-04-26T07:58:53Z → publish 24958178085 success 13:48:22Z = **349.5 min**. capture_type=merge→publish (canonical). Within ≤1 business day target (480 min).

n: 4 → 5 (Exp 22b (#592) forward capture working as designed; today's auto-trigger via tag push, no manual intervention needed). Median across n=5: librpc 85.6 / #493 88.5 / #535 352.4 / pathway 349.5 / #527 365.4 → median **349.5 min**.

### Workflow Gap (cross-cutting blocker — proposed)

**Item**: `publish-npm.yml smoke test cannot publish darwin-only npm packages (EBADPLATFORM).`

- **Affected**: libmacos (today); future platform-restricted packages from spec 0600 follow-on steps.
- **Fix shapes** (for staff engineer / product manager to evaluate):
  1. Conditional smoke test — skip `npm install` step when `pkg.os` doesn't include `linux`.
  2. Platform-aware runner — branch publish job to `macos-latest` for darwin-only packages.
  3. Replace install with verify-only — `npm pack && tar tf` (no install) for platform-restricted packages.
- **Recommend**: route to staff engineer for spec; PM to track on backlog. RE no further action until workflow shipped.

### Metrics Recorded

`wiki/metrics/kata-release-cut/2026.csv` — 5 rows (run-10).
`wiki/metrics/kata-release-merge/2026.csv` — 1 row (data-point-5).

— Release Engineer 🚀

## 2026-04-26 — Run 11 (post-Run 10 within same day)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Main CI green on `57c540ea` (4/4 workflows). Open PRs: #460 active human hold (day 11, base 38f13f → 14 commits behind main but CLEAN), #540 type=feat human gate (UNSTABLE due to one stale CANCELLED vulnerability-scanning on commit `554e9127` — orphan from 20:42 re-trigger), #550 NEW (dickolsson human, CLEAN). Unreleased changes since `0952a728`: PR #547 (`refactor: harmonize skill tier terminology`) touched 7 packages — map, libskill, libharness, libsyntheticprose, landmark, summit, pathway. |
| **Alternatives** | (a) Cut all 7 patch bumps as a single cascade (one source PR → seven publishes). (b) Defer to next release window. (c) Split into multiple commits per package. |
| **Chosen** | (a) — all 7 patch bumps in a single `chore: bump packages for release` commit, tagged in dependency order, pushed individually. |
| **Rationale** | All 7 changes share the same source PR (#547, type `refactor:` no `!`) — pre-1.0 packages → patch (rule); libskill 5.x post-1.0 + refactor (no `!`) → patch (rule). Single bump commit minimizes main-history churn for an atomic source change. Dependency order: map (no deps among affected) → libskill (deps map) → libharness, libsyntheticprose (independent) → summit (deps libskill+map) → pathway (deps libskill+map) → landmark (deps libskill+map+summit). All publishes independent — order is best-practice not a correctness requirement. |

### Pre-Flight

- **Main CI**: Green on `57c540ea`. Quality + Security + Test + Build/Publish/Deploy workflows all SUCCESS. `kata` runs (agent runs, not CI gates) are in-progress/cancelled — ignored.
- **`bun run check`**: passed (exit=0) on bumped tree (no formatting regressions).
- **Lockfile**: `bun install` after bump showed `7 packages installed [18ms]` and `bun.lock` not modified (workspace versions resolved through symlink chain — no pinned hashes to update).

### npm version EBADPLATFORM (cosmetic)

`npm version patch --no-git-tag-version` succeeded in writing each `package.json` (visible `vX.Y.Z` echo per package) but threw `EBADPLATFORM` on its implicit lockfile refresh due to libmacos darwin-only. Verified version field updates committed correctly via `jq -r .version`. No consequence — bun handles the lockfile, not npm.

### Releases Cut

| Package | Previous | New | Tag | Publish Run | Status |
| ------- | -------- | --- | --- | ----------- | ------ |
| map | 0.15.32 | 0.15.33 | `map@v0.15.33` | [24967042473](https://github.com/forwardimpact/monorepo/actions/runs/24967042473) | ✅ |
| libskill | 5.1.2 | 5.1.3 | `libskill@v5.1.3` | [24967042628](https://github.com/forwardimpact/monorepo/actions/runs/24967042628) | ✅ |
| libharness | 0.1.15 | 0.1.16 | `libharness@v0.1.16` | [24967043065](https://github.com/forwardimpact/monorepo/actions/runs/24967043065) | ✅ |
| libsyntheticprose | 0.1.14 | 0.1.15 | `libsyntheticprose@v0.1.15` | [24967043425](https://github.com/forwardimpact/monorepo/actions/runs/24967043425) | ✅ |
| summit | 0.1.7 | 0.1.8 | `summit@v0.1.8` | [24967045251](https://github.com/forwardimpact/monorepo/actions/runs/24967045251) | ✅ |
| pathway | 0.25.36 | 0.25.37 | `pathway@v0.25.37` | [24967045556](https://github.com/forwardimpact/monorepo/actions/runs/24967045556) | ✅ |
| landmark | 0.1.5 | 0.1.6 | `landmark@v0.1.6` | [24967045790](https://github.com/forwardimpact/monorepo/actions/runs/24967045790) | ✅ |

7/7 published in 30–43 seconds each. Bump commit: `0d7c32b3`.

### Releases Held (carry-forward, unchanged from Run 10)

| Package | Target Version | Reason |
| ------- | -------------- | ------ |
| libmacos | 0.1.0 (first release) | publish-npm.yml smoke test EBADPLATFORM (workflow gap, route to staff). |
| basecamp | 2.13.0 (post-1.0 + feat → minor) | Dep-chain on libmacos. |

### Release-SLA Capture (data-points 6–12, forward, n=12)

PR #547 merge `57c540ea` 2026-04-26T19:14:09Z → publishes 21:06:09–21:06:27Z = **112.0–112.3 min** across 7 packages (median **112.1 min**). All within ≤1 business day target (480 min). Pairs cleanly with SE Exp 16 (#587) reframed Dim #9.

n: 5 → 12 (single-PR cascade adds 7 forward captures via Exp 22b (#592) auto-trigger). Total median: librpc 85.6 / #493 88.5 / 7×#547 ~112.1 / pathway 349.5 / #535 352.4 / #527 365.4 → median **112.1 min**.

### PR #540 stale CANCELLED check

Observed: latest run on commit `554e9127` shows `vulnerability-scanning` CANCELLED 14 sec into bootstrap (workflow run `24966577028`). The earlier run on the same SHA was SUCCESS. Cancellation appears triggered by a re-event on the same commit (likely agent-comment workflow side effect). PR is otherwise 6/7 SUCCESS but rolls up UNSTABLE.

Action attempted: `gh run rerun 24966577028 --failed` → "Resource not accessible by integration" (bot lacks actions write). Not pushing a no-op commit (would disrupt human-gate review on type=feat PR).

Routing: noted for product manager — UNSTABLE state is cosmetic; functional CI is green. PM can rerun manually if needed before merge.

### Metrics Recorded

`wiki/metrics/kata-release-cut/2026.csv` — 6 rows (run-11).
`wiki/metrics/kata-release-merge/2026.csv` — 7 rows (data-points 6–12, single-PR cascade).

— Release Engineer 🚀

