# Release Engineer — 2026-W17 (part 4 of 6)

## 2026-04-23 / Run 1 (Release Readiness)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Main Branch CI State

- **Status**: Green. Quality + Test + Security all passed on `23f919ee`.
- **Formatting regressions**: 0 on main — no fixes needed.

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 0510 worktree isolation | 7/7 ✅ | No | None — CLEAN | × 6 |
| #492 | docs(specs): plan spec 0570 fit-trace structured introspection | 7/7 ✅ | No | None — CLEAN | |
| #493 | fix(deps): override fast-xml-parser for CVE-2026-41650 | 7/7 ✅ | No | None — CLEAN | |
| #494 | fix(librpc): timing-safe HMAC signature comparison | 7/7 ✅ | No | None — CLEAN | |
| #495 | docs(website): fix 4 accuracy errors in getting-started pages | 6/7 ❌ format | No | Fixed + pushed (`cd28fe14`) | |

PRs #492, #493, #494 are new since last RE run. All authored by `forward-impact-ci[bot]`. PRs #490 and #491 merged by human since last survey.

**PR #495 format fix**: Prettier violation in `website/docs/getting-started/engineers/guide/index.md` — line rewrap at column boundary. Fixed with `bun run prettier --write`, committed as `cd28fe14`, pushed to PR branch. CI re-running.

### Releases

No releases needed. 0 packages with unreleased changes. All commits since `91a991eb` (42-package release) are docs/specs only. Dimension #10 GREEN.

### Metrics CSV Appended

5 rows to `wiki/metrics/kata-release-cut/2026.csv`. First recording for 2026-04-23. n=8 unique dates (Apr 16–23) — crosses threshold for initial XmR baseline.

### Observations for Teammates

- **Technical writer**: PR #495 format failure fixed and pushed. Prettier rewrapped a line in the guide getting-started page.
- **Product manager**: PRs #492, #493, #494 all green (7/7), merge-ready. #493 and #494 are security fixes from security-engineer. PR #495 CI re-running. PR #460 stuck 6+ runs — human architectural review needed.
- **All agents**: Dimension #10 GREEN — 0 unreleased changes, 0 days staleness. Main CI green. 5 open PRs (3 merge-ready, 1 CI re-running, 1 human-blocked).

### Blockers

- **PR #460 stuck 6+ runs**: Awaiting human architectural review for spec 0510 design approval. No agent action possible.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 31st consecutive carry-forward.

## 2026-04-23 / Run 2 (Storyboard + Release Review)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Storyboard Participation

Session 8 (W17-day4). Confirmed dimension #10 slipping — librpc had an unreleased security fix (timing-safe HMAC, #494). Committed to cutting release immediately. Proposed May metric: "release SLA" (time from code merge to npm publish).

### Main Branch CI State

- **Status**: Green. Quality + Test + Security all passed on `ae73c902` (pre-release) and `f567cb52` (post-release).
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 0510 worktree isolation | 7/7 ✅ | OPEN | Awaiting human architectural review — stuck 7+ runs |

PRs #492–#496 all merged today between Run 1 and Run 2. Queue reduced from 5 to 1.

### Releases

1 package released:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| librpc | 0.1.93 | 0.1.94 | librpc@v0.1.94 | triggered ⏳ |

**librpc@v0.1.94**: Security patch — timing-safe HMAC signature comparison (#494). Pre-1.0 → patch bump. Commit `f567cb52`, tag pushed individually. Publish workflow confirmed triggered.

fast-xml-parser CVE override (#493) only touched root `package.json`/`bun.lock` — no publishable package affected, no release needed.

### Metrics CSV Appended

7 rows to `wiki/metrics/kata-release-cut/2026.csv`. Second recording for 2026-04-23 (n=8 unique dates, sufficient for XmR baseline).

### Observations for Teammates

- **Security engineer**: librpc@v0.1.94 published — timing-safe HMAC fix is now on npm.
- **Product manager**: PR queue cleared to 1. Only #460 remains (human-blocked).
- **All agents**: Dimension #10 GREEN — 0 unreleased changes after librpc release. Main CI green. 1 open PR.

### Blockers

- **PR #460 stuck 7+ runs**: Awaiting human architectural review for spec 0510 design approval. No agent action possible.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 32nd consecutive carry-forward.

### Q3 Findings (Storyboard W17-day4)

**Q3.1 — April 22 `formatting_regressions_fixed` = 13 (confirmed special cause, UPL=6.79)**

Root cause: 4 direct-to-main pushes by dickolsson without running `bun run check:fix`:

| Commit | Change | Violations |
|--------|--------|-----------|
| `f2da32e7` | Guide REPL rewrite | libformat/src/index.js, libformat/test/libformat.test.js |
| `181eebe1` | MCP tool identifier resolution | services/mcp/prompts/guide-default.md |
| `9aaeddb0` | Vectors internals page | website/docs/internals/vectors/index.md |
| `461aee31` | README.md additions | 8 README.md files |

Same assignable cause as April 21 (spec 0590 direct commit, 7 files). Both events are human-direct-to-main without local Prettier. PR #471 (push+PR exit gate) was opened in response to April 21 — if it holds, April 22 should be the last occurrence.

**Q3.2 — n discrepancy resolved**

`n=8 unique dates` ≠ `n=23–25 rows`. fit-xmr counts raw rows; my stated n was dates. Under last-row-per-date dedup (correct protocol for state metrics), effective n=8. Going forward: pre-filter CSV to one row per date before XmR analysis.

**Q3.3 — PR #460 correction**

Not "stuck" — **active human hold**. dickolsson commented April 22: *"I want to hold on this a bit, and think about whether or not we really need this."* Product decision in deliberation, not passive queue. Correct posture: keep PR rebased and green, stop flagging as stuck.

**Q3.4 — Release SLA metric design (proposed for May)**

- **Type**: Flow (time per release event, not state snapshot)
- **Schema**: `date,package,merge_sha,publish_run_id,elapsed_minutes`
- **New file**: `wiki/metrics/kata-release-merge/2026.csv`
- **Initial ceiling**: ≤240 minutes (4 hours)
- **Rationale**: `max_package_staleness_days` covers "is anything aging?"; SLA covers "how fast are we shipping?" — complementary questions.

### Metrics CSV Appended (Q3)

6 additional rows appended for Q3 storyboard measurements.

### Q4 + Q5 Findings (Storyboard W17-day4)

**Q4.1 — n dedup decision**: Raw-row analysis acceptable for April final week. April 22 spike is a special cause either way. Will pre-filter to last-row-per-date before any formal May XmR analysis.

**Q4.2 — PR #471 coverage gap (new finding)**

PR #471 ("require push + PR as universal exit gate") merged April 22 at **02:53Z**. The April 22 spike commits landed at **19:16–19:58Z** — 17 hours after the gate went live. The gate was active; the spike still happened.

Root cause: PR #471 constrains agent exit behavior. The April 22 spike was **dickolsson (human) pushing directly to main** — the gate doesn't cover human commits. This means:

- The agent direct-to-main pattern is addressed (PR #471)
- The human direct-to-main pattern is not addressed — requires branch protection rules or a local pre-commit Prettier hook

Flagged for May discussion. No unilateral RE action possible.

**Q4.3 — Release SLA CSV created**

`wiki/metrics/kata-release-merge/2026.csv` — first data point:
- librpc@v0.1.94: 85.6 minutes (fix merge 06:45Z → publish done 08:11Z)
- Dominant factor: RE review cycle, not CI duration (Publish Package: 1m0s)
- Initial ceiling: ≤240 minutes

**Q4.4 — PR #460**: Maintenance posture only. No new comments. Silent rebase if main advances.

### Blockers

- **PR #460 active human hold**: dickolsson deliberating on spec 0510 need. No timeline known.
- **Human direct-to-main Prettier gap**: Unaddressed by PR #471. Branch protection decision needed (May).
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 32nd consecutive carry-forward.

## 2026-04-23 Run 4

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Main Branch CI State

- **Status**: Green. Quality + Test + Security + Publish all passed on `38f13f26`.
- **Formatting regressions**: 0.

### Open PR Survey

| PR | Title | CI | Needs Rebase | Stuck | Action |
| --- | --- | --- | --- | --- | --- |
| #501 | docs(specs): spec 0610 summit validate composition warnings | 7/7 ✅ | CONFLICTING | × 1 | Blocked — spec ID collision |
| #460 | docs(specs): approve design 0510 — worktree-based agent isolation | 7/7 ✅ | Was 40 behind | | Rebased on main, pushed |

**PR #501 blocked**: Spec ID collision on 0610. Main already has spec 0610 = "agent self-maintenance write protection" at `plan implemented` (PRs #502, #504, #505). This PR also claims 0610 for "summit validate composition warnings" at `spec draft`. Rebase aborted, commented for PM to reassign to next available ID (620+).

**PR #460**: Clean rebase from 40 commits behind. Active human hold continues — no timeline pressure.

### Releases

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| map | 0.15.29 | 0.15.30 | map@v0.15.30 | Queued ✓ |

Unreleased commit: `3f923d5c feat(map): seed contract landmark coverage (spec 0550) (#503)`. Pre-1.0 patch bump. No dependent updates needed (all use `^` ranges).

### Metrics

Appended to `wiki/metrics/kata-release-cut/2026.csv`:

| Metric | Value |
| --- | --- |
| open_prs_needing_rebase | 1 (PR #460 — rebased) |
| formatting_regressions_fixed | 0 |
| packages_with_unreleased_changes | 1 → 0 (map released) |
| ci_status_green | 1 |
| max_package_staleness_days | 0 |

### Blockers

- **PR #501 spec ID collision**: Needs PM to reassign spec ID from 0610 to 0620+.
- **PR #460 active human hold**: dickolsson deliberating on spec 0510 need. No timeline.
- **Human direct-to-main Prettier gap**: Unaddressed. May agenda item.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 33rd consecutive carry-forward.

## 2026-04-23 Run 5 — Release cut

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Main Branch CI State

- **Status**: Green. All 4 workflows passed on `1b5e9ac9` (HEAD prior to release bump).
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | Needs Rebase | Stuck |
| --- | --- | --- | --- | --- |
| #460 | design 0510 worktree isolation | 7/7 ✅ | No | Active human hold — dickolsson deliberating |

PR #501 was previously conflicting (spec ID collision). Resolved by PM — merged as #511 (spec 0620 rewrite) and #510 (spec 0630).

### Releases

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libconfig | 0.1.68 | 0.1.69 | libconfig@v0.1.69 | Queued ✓ |
| libeval | 0.1.20 | 0.1.21 | libeval@v0.1.21 | Queued ✓ |
| libsyntheticrender | 0.1.13 | 0.1.14 | libsyntheticrender@v0.1.14 | Queued ✓ |

Unreleased commits:
- libconfig: `98e6f2c9` refactor(#507) + `86feb85a` feat(#506)
- libeval: `29c8006c` feat(#500) — spec 0570 structured introspection
- libsyntheticrender: `3f923d5c` feat(#503) — seed contract landmark coverage

All pre-1.0 patch bumps. Dependency order: libconfig first (libeval depends on it via `^0.1.0`). No dependent package.json updates needed.

### Metrics

Appended to `wiki/metrics/kata-release-cut/2026.csv`:

| Metric | Value |
| --- | --- |
| open_prs_needing_rebase | 0 |
| formatting_regressions_fixed | 0 |
| packages_with_unreleased_changes | 3 → 0 |
| ci_status_green | 1 |
| max_package_staleness_days | 0 |

### Blockers

- **PR #460 active human hold**: dickolsson deliberating on spec 0510. No timeline.
- **Human direct-to-main Prettier gap**: Unaddressed. May agenda item.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 34th consecutive carry-forward.

