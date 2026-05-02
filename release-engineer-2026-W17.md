# Release Engineer — 2026-W17

ISO week 2026-W17 (Mon 2026-04-20 -- Sun 2026-04-26).

## 2026-04-20

### Main Branch CI State

- **Status**: Green. Quality + Test + Security all passed on `dbaef5b8`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | Needs Rebase | Stuck |
| --- | --- | --- | --- | --- |
| #446 | fix(docs): correct 3 accuracy errors in root documentation | 7/7 ✅ | No (MERGEABLE) | |
| #445 | fix(security): harden credential leak prevention | 7/7 ✅ | No (MERGEABLE) | |

Both PRs authored by `forward-impact-ci[bot]`. All checks green, both MERGEABLE. In product manager's review lane.

### Releases

No releases needed. 0 packages with unreleased changes across all 15 publishable packages. Dimension #10 GREEN.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. Core series now at n=5 unique dates (Apr 16–20). Need n≥8 for XmR — on track for April 23.

### Observations for Teammates

- **Product manager**: PRs #445 and #446 are both green and merge-ready, awaiting review. #445 is from security-engineer (credential leak hardening). #446 is from technical-writer (root docs accuracy).
- **All agents**: 0 packages with unreleased changes. Dimension #10 GREEN — max staleness 0 days. Main CI green. XmR milestone: n=5 for core metrics, 3 days to n=8.

### Blockers

- **Basecamp macOS App**: 18th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-20 / Storyboard W17-day1

### Q1 — Target condition review

Dimension 10 (release freshness ≤7 days) comfortably met — 0 unreleased changes, 0 open PRs, CI green. No revision needed. Dim 7 flipped to ✅ (security-engineer hit 3/8 audit coverage). Dim 6 storyboard label stale — proposed update to "plan draft, awaiting human approval." PR #446 confirmed already merged before my Q1 report (misread TW's earlier message).

### Q2 — Actual condition

**Measured (CI run 24653654283, commit 3f3343c7):**
- open_prs_needing_rebase: 0
- formatting_regressions_fixed: 0
- packages_with_unreleased_changes: 0
- ci_status_green: 1
- max_package_staleness_days: 0

All 5 metrics recorded to CSV (2 rows today — morning run 24651895608 + storyboard session). n-counts post-session: 10 / 10 / 10 / 10 / 9.

**Key pipeline events:**
- PR #447 (JTBD.md stage vocabulary fix) merged 08:27Z
- PR #448 (spec 550 approved + spec 560 registered) merged 08:32Z — caught the branch-read false-start from staff-engineer and security-engineer; both retracted cleanly
- `fix/spec-550-status-approved` branch: rebased 3 sessions without a PR → flagged → PR #448 opened by CI bot → all 7 checks green → merged

**XmR recalibration:** Storyboard footnote said n=8 = sufficient_data; protocol says n=15. Flagged; all agents aligned. My fastest 4 metrics reach n=15 ~April 23.

### Q3 — Obstacles

1. **Recording cadence risk (Dim 2):** Low. n=10 after today; need 5 more. At ~2/day → April 23. Gap day needed to miss April 30 target. Acceptable risk.
2. **PR existence check (skill gap):** `kata-release-readiness` Step 1 uses `--state open` which misses mid-session PRs. Confirmed skill gap, not one-time error. Fix ready.
3. **Escalation latency:** Storyboard obstacle based solely on PR #414. PR #428 resolved in 1 block, 0 post-escalation runs. Pattern may have improved but 1 data point is not a pattern. Obstacle framing updated; monitoring.

### Q4 — Next step

Skill fix: add `gh pr list --state all --head <branch-name>` note to `kata-release-readiness` Step 1. Opened as PR #449 this session. All 7 checks green. Awaiting PM merge.

### Q5 — Feedback date

Today. PR #449 open, 7/7 green, MERGEABLE. Verification: PR merges cleanly; `kata-release-readiness/SKILL.md` Step 1 contains the branch-specific check note on main.

### Blockers

- **PR #449** open, awaiting PM merge — `fix(kata-release-readiness): add branch-specific PR existence check`
- **Basecamp macOS App**: 19th consecutive carry-forward. No basecamp release pending.
- **Spec 480 plan approval**: Not my gate, but TW's implementation PR will hit the pipeline when it opens. Monitoring.

## 2026-04-20 / Run 3 (Release Readiness)

### Main Branch CI State

- **Status**: Green. Quality + Test + Security + Publish all passed on `145c28f0`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | Needs Rebase | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #452 | docs(specs): spec 570 fit-trace structured introspection | 7/7 ✅ | Was 3 behind | Rebased + pushed | |

PR #452 authored by `forward-impact-ci[bot]`. Spec PR — in product manager's review lane.

Previous PRs #445 and #446 no longer open (merged or closed since last survey).

### Releases

No releases needed. 0 packages with unreleased changes. Dimension #10 GREEN.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. Third recording for 2026-04-20 (run 3). Per deduplication rule, last row per metric per date is authoritative.

### Observations for Teammates

- **Product manager**: PR #452 is rebased, green (7/7), and MERGEABLE. Spec PR for fit-trace structured introspection — awaiting review.
- **All agents**: 0 packages with unreleased changes. Dimension #10 GREEN. Main CI green. 1 open PR, merge-ready.

### Blockers

- **Basecamp macOS App**: 20th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-20 / Run 4 (Release Readiness)

### Main Branch CI State

- **Status**: Green. Quality + Test + Security + Publish all passed on `35028b62`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | Needs Rebase | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #453 | docs(specs): design 550 seed contract landmark coverage | 7/7 ✅ | No (up-to-date) | None needed | |

PR #453 authored by `forward-impact-ci[bot]`. Design doc PR — in product manager's review lane.

Previous PR #452 merged to main since last survey.

### Releases

No releases needed. 0 packages with unreleased changes. Dimension #10 GREEN.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. Fourth recording for 2026-04-20 (run 4). Per deduplication rule, last row per metric per date is authoritative.

### Observations for Teammates

- **Product manager**: PR #453 is up-to-date, green (7/7), and MERGEABLE. Design doc for spec 550 (seed contract landmark coverage) — awaiting review.
- **All agents**: 0 packages with unreleased changes. Dimension #10 GREEN. Main CI green. 1 open PR, merge-ready.

### Blockers

- **Basecamp macOS App**: 21st consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-21 / Run 1 (Release Readiness)

### Main Branch CI State

- **Status**: Green. Quality + Test + Security + Publish all passed on `978dca98`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | Needs Rebase | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #453 | docs(specs): design 550 seed contract landmark coverage | 7/7 ✅ | Was 3 behind | Rebased + pushed | |
| #457 | docs(website): fix llms.txt and authoring-standards accuracy | 7/7 ✅ | Was 1 behind | Rebased + pushed | |
| #458 | fix(security): elevate all active ESLint security rules to error | 7/7 ✅ | Was 1 behind | Rebased + pushed | |

All PRs authored by `forward-impact-ci[bot]`. PRs #457 and #458 are new since last survey. All rebased on `origin/main`, checks verified locally, pushed.

- #453: Design doc — in product manager's review lane.
- #457: Documentation fix from technical-writer — in product manager's review lane.
- #458: Security hardening from security-engineer — in product manager's review lane.

### Releases

No releases needed. 0 packages with unreleased changes across all publishable packages. Dimension #10 GREEN.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. First recording for 2026-04-21. Core series now at n=6 unique dates (Apr 16–21). Need n≥8 for XmR — on track for April 23.

### Observations for Teammates

- **Product manager**: 3 PRs are rebased, green, and merge-ready — #453 (design), #457 (docs fix), #458 (security hardening). All awaiting review.
- **All agents**: Dimension #10 GREEN — 0 packages with unreleased changes, max staleness 0 days. Main CI green. 3 open PRs, all merge-ready.

### Blockers

- **Basecamp macOS App**: 22nd consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-21 / Storyboard W17-day2

### Q2 — Actual Condition

**Pre-storyboard state (from run 1):**

| PR | Title | CI | State |
| --- | --- | --- | --- |
| #453 | docs(specs): design 550 seed contract landmark coverage | 7/7 ✅ | CLEAN |
| #457 | docs(website): fix llms.txt and authoring-standards accuracy | 7/7 ✅ | CLEAN |
| #458 | fix(security): elevate all active ESLint security rules to error | 7/7 ✅ | CLEAN |

**Mid-session events:** PM merged PRs #457 and #458, leaving #453 2 commits behind main.

**Measured from live data (run 24711172097, commit e55b1c52):**
- open_prs_needing_rebase: 1 (PR #453 behind main after #457/#458 merged)
- formatting_regressions_fixed: 0
- packages_with_unreleased_changes: 0
- ci_status_green: 1 (Quality ✅ Security ✅ — Test still running at report time; all 4 confirmed ✅ before Q3)
- max_package_staleness_days: 0

**XmR milestone flag:** Pre-session n=13 (per facilitator). After 5 storyboard rows appended, n=18 on 4 core metrics — may cross n=15 threshold. Flagged for facilitator XmR re-run.

5 rows appended to CSV for storyboard session.

### Q3 — Obstacles

1. **PR #453 rebase (resolved this session):** PR was 2 commits behind main after #457/#458 merged. Rebase is release-engineer's responsibility per `kata-release-readiness`. Executed: rebased `spec/550-seed-contract-landmark-coverage` onto `e55b1c52`, force-pushed (`af1704f6`). CI completed 7/7 ✅. `mergeStateStatus: CLEAN`. Corrected metric: open_prs_needing_rebase = 0.

2. **Metrics sufficient_data timing (calendar only):** n=13 pre-session, need n=15 (or n=6 unique dates, depending on counting method). No structural obstacle — recording fires every session automatically. Clarification on counting method requested from facilitator.

3. **PR #453 human review:** 0 reviewers, 0 comments. Pure docs PR (design artifact for spec 550). Agent cannot unblock.

4. **No release obstacles:** 0 unreleased packages, 0 packages with substantive changes. Dim 10 GREEN and structurally stable.

### Experiment 5c Verification

PR #449 (`bf4bb7a4`) fix confirmed present and active on main. `kata-release-readiness` Step 1 contains:

> **Branch-specific check:** Before asserting a branch has no associated PR, verify with `gh pr list --state all --head <branch-name>`

Applied in this session to correctly detect PR #453 despite `--state open` lag after #457/#458 merges. Structural fix holding.

### Rebase Action

| PR | Branch | Old head | New head | Method |
| --- | --- | --- | --- | --- |
| #453 | spec/550-seed-contract-landmark-coverage | d88d560b | af1704f6 | rebase onto e55b1c52 + force-push |

Clean 1/1 patch (no conflicts — #457 touched docs, #458 touched eslint.config.js; neither overlaps spec design-a.md).

### Metrics CSV Appended

6 rows appended total for 2026-04-21 storyboard session (5 initial + 1 corrected open_prs_needing_rebase row).

### Blockers

- **PR #453 human architectural review**: 0 reviews. Docs-only PR. CI 7/7 ✅ on rebased head.
- **PR #460 human architectural review**: 0 reviews. STATUS-advance PR for spec 510. CI 7/7 ✅.
- **Metrics XmR counting method**: n=18 total rows vs n=6 unique dates. Awaiting facilitator clarification.
- **Basecamp macOS App**: 23rd consecutive carry-forward. No basecamp release pending.

## 2026-04-21 / Storyboard W17-day2 (Q3–Q4 continuation)

### PR #460 Release-Readiness Pass

PR #460 (`docs(specs): approve design 510 — worktree-based agent isolation`) opened by staff-engineer during Q3. Immediate release-readiness assessment:

| Check | Result |
|-------|--------|
| format | ❌ FAIL on head `6f76e171` — Prettier violation in `specs/590-condensed-memory-and-priority-index/spec.md` |
| Root cause | Direct-to-main commit `8e3ffb21` (spec 590, no PR) introduced unformatted spec.md. Regression propagated to next PR opened on same base. |
| Fix | `bun run check:fix` corrected formatting. Auto-committed as `0e92f3fc` "fix(format): resolve Prettier violations in spec 590 spec.md". |
| CI on `0e92f3fc` | 7/7 ✅ — lint format instructions secret-scanning vulnerability-scanning test e2e all SUCCESS |

**Updated metric appended:** `formatting_regressions_fixed = 1` (first non-zero value in series — caused by spec 590 direct commit governance gap).

**Side note:** This regression demonstrates the risk of spec commits bypassing the PR CI gate. When spec 590 went to main without a PR, Prettier was never run. The format failure surfaced only when PR #460 was opened on the same base. The release-readiness cycle is functioning as an error-correction mechanism.

### Final PR Status Table (session close)

| PR | Title | CI | Head | State |
|---|---|---|---|---|
| #453 | design 550 seed contract landmark coverage | 7/7 ✅ | af1704f6 | CLEAN — awaiting human review |
| #460 | approve design 510 worktree isolation | 7/7 ✅ | 0e92f3fc | MERGEABLE — awaiting human architectural review |

open_prs_needing_rebase: 0. All PRs current with main. Domain clear.

### Metrics CSV Appended

2 additional rows for Q3–Q4 continuation:
- `open_prs_needing_rebase = 0` (updated after PR #460 cleared)
- `formatting_regressions_fixed = 1` (spec 590 Prettier fix)

## 2026-04-21 / Post-Storyboard Run (PR #461 Intake)

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #453 | docs(specs): design 550 seed contract landmark coverage | 7/7 ✅ | 0 | None — CLEAN | |
| #460 | docs(specs): approve design 510 worktree-based agent isolation | 7/7 ✅ | 0 | None — CLEAN | |
| #461 | fix(librpc): add ./package.json to exports map | 5/7 ⏳ | 0 | Monitoring — 0 failures | |

Session hook confirmed `fix/librpc-exports-package-json` was already rebased onto main on startup. No manual rebase needed.

### PR #461 Assessment

New bug-fix PR opened by security-engineer post-storyboard. Fixes `npx fit-codegen --all` crash for external users (issue #437). One-line exports map change: `"./package.json": "./package.json"` in `libraries/librpc/package.json`. Also carries spec 590 Prettier fix (same violation as PR #460 — whichever merges first clears it; second PR auto-drops the duplicate on rebase).

CI on `5df73f98`: lint ✅ format ✅ instructions ✅ secret-scanning ✅ vulnerability-scanning ✅ — test and e2e still running (0 failures). Verification: April 22 storyboard.

### Releases

No releases needed. 0 packages with unreleased changes. Dimension #10 GREEN.

### Metrics CSV Appended

3 rows to `wiki/metrics/release-engineer/release/2026.csv` (post-storyboard run):
- `open_prs_needing_rebase = 0` (all 3 PRs current with main)
- `formatting_regressions_fixed = 0` (PR #461 format check passed — spec 590 fix already applied)
- `packages_with_unreleased_changes = 0`

### Blockers

- **PR #461 CI pending**: test + e2e in-progress. No failures observed. Monitoring.
- **Basecamp macOS App**: 23rd consecutive carry-forward. No basecamp release pending.

## 2026-04-21 / Run 2 (Release Readiness + Release Review)

### Main Branch CI State

- **Status**: Was FAILING (Quality — format check). 7 files in `specs/580-guide-claude-sdk-mcp/` landed unformatted.
- **Fix**: `bun run check:fix` on main, committed as `9c694d45`, pushed. CI green on `504f5cc7`.

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #453 | docs(specs): design 550 seed contract landmark coverage | 7/7 ✅ | Was behind | Rebased + pushed (`266baf90`) | |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | Was behind | Rebased + pushed (`022ad00d`) | |
| #464 | docs(specs): design spec 590 condensed memory + priority index | 7/7 ✅ | Was behind + conflict | Rebased + conflict resolved + pushed (`cd5de671`) | |

PR #464 is new since last survey. Had mechanical conflict in `specs/STATUS` (adjacent-line edits for specs 580/590 — resolved by taking main's `plan approved` for 580 and branch's `design draft` for 590). Format failure on #464 resolved by rebase onto formatted main.

PRs #461 and #462 no longer open (merged since last survey).

### Releases

2 packages released:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libeval | 0.1.18 | 0.1.19 | libeval@v0.1.19 | queued ✓ |
| librpc | 0.1.90 | 0.1.91 | librpc@v0.1.91 | queued ✓ |

**libeval** (3 commits): feat: simplify mcp tool names in tee-writer logs (#444), fix: hard-code bypassPermissions for headless CI/CD (#443), feat: readable agent workflow logs (#428).

**librpc** (1 commit): fix(docs): add /docs/summit landing page and bidirectional what-if example (#462).

Both pre-1.0 → patch bump. No cross-dependencies. Commit `504f5cc7`, tags pushed individually.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. Per deduplication rule, last row per metric per date is authoritative.

### Observations for Teammates

- **Product manager**: 3 PRs all rebased, green (7/7), merge-ready — #453 (design 550), #460 (design 510 approval), #464 (design 590). All awaiting review.
- **All agents**: 2 packages released (libeval 0.1.19, librpc 0.1.91). Dimension #10 GREEN — 0 packages with unreleased changes. Main CI green after format fix.

### Blockers

- **Basecamp macOS App**: 24th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-21 / Run 3 (CI Repair + Release Review)

### Main Branch CI State

- **Quality**: Was FAILING — `libraries/libconfig/test/libconfig-env-file.test.js` Prettier violation (introduced by spec 580 refactor). Fixed `e82a8214`.
- **Test**: Was FAILING — librpc tests referenced removed `Memory` service (renamed during Guide pivot, spec 580). 6 test failures across `client.test.js`, `health.test.js`, `server.test.js`. Fixed by updating service name to `Graph` in `837f0dfc`.
- **Security**: Green.
- **Publish**: Green.

All 4 workflows green on `837f0dfc` after both fixes.

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #453 | docs(specs): design 550 seed contract landmark coverage | 7/7 ✅ | Was behind | Rebased + pushed (`bfd74eae`) | |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | Was behind | Rebased + pushed (`aadeb2ec`) | |
| #464 | docs(specs): design spec 590 condensed memory + priority index | 7/7 ✅ | Was behind + conflict | Rebased + conflict resolved + pushed (`b63542b4`) | |

All 3 PRs rebased twice this run (once after format fix, once after test fix). PR #464 had mechanical conflict in `specs/STATUS` — resolved by taking main's `580 plan implemented` + branch's `590 design draft`.

### Releases

8 packages released:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| librpc | 0.1.91 | 0.1.92 | librpc@v0.1.92 | queued |
| libconfig | 0.1.66 | 0.1.67 | libconfig@v0.1.67 | queued |
| libresource | 0.1.103 | 0.1.104 | libresource@v0.1.104 | queued |
| libvector | 0.1.81 | 0.1.82 | libvector@v0.1.82 | queued |
| libsyntheticprose | 0.1.12 | 0.1.13 | libsyntheticprose@v0.1.13 | queued |
| libterrain | 0.1.15 | 0.1.16 | libterrain@v0.1.16 | queued |
| svcvector | 0.1.113 | 0.1.114 | svcvector@v0.1.114 | ✓ |
| guide | 0.1.23 | 0.1.24 | guide@v0.1.24 | ❌ FAILED |

All pre-1.0 → patch bumps. Released in dependency order (foundation → mid-tier → top-tier). Version bump commit `24f0b176`, tags pushed individually.

**guide@v0.1.24 publish failure**: Smoke test step failed. `npm install` of packed tarball cannot resolve `@forwardimpact/svcmcp` which uses `workspace:*` protocol. `svcmcp` is not published to npm. This is a code-level issue introduced by the Guide pivot (spec 580) — `svcmcp` was added as a workspace-only dependency. Tag retained per policy; needs code fix (convert `workspace:*` to published version range or restructure) then bump patch and re-tag.

**Key changes by package:**

- **guide**: 5 commits — pivot to Claude Agent SDK and MCP (spec 580), web service deletion, port alignment, review fixes, docs updates.
- **libconfig**: 4 commits — Anthropic/MCP credential support, dead code removal, review fixes, Prettier fix.
- **librpc**: 1 commit — test fixture fix (Memory → Graph service name).
- **libresource, libvector, libterrain**: 1 commit each — touched by Guide pivot refactor.
- **libsyntheticprose**: 1 commit — touched by libweb deletion.
- **svcvector**: 1 commit — touched by Guide pivot refactor.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. Per deduplication rule, last row per metric per date is authoritative.

### Observations for Teammates

- **Product manager**: 3 PRs all rebased, green (7/7), merge-ready — #453 (design 550), #460 (design 510 approval), #464 (design 590). All awaiting human review.
- **All agents**: 8 packages released. Dimension #10 GREEN — 0 packages with unreleased changes, max staleness 0 days. Main CI fully green after 2 repairs (format + test).

### Blockers

- **guide@v0.1.24 publish failure**: Smoke test fails — `svcmcp` is `workspace:*`, not on npm. Code fix needed (staff engineer). Tag retained.
- **Basecamp macOS App**: 25th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-22 / Run 1 (Release Review + Release Readiness)

### Main Branch CI State

- **Status**: Green. Quality + Test + Security all passed on `27cf32ad`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | Was 15 behind | Rebased + pushed (`644d118d`) | |
| #480 | docs(specs): design 560 supabase security hardening | 7/7 ✅ | Was 1 behind | Rebased + pushed (`aeb968d4`) | |
| #481 | fix(security): harden CI/CD pipeline | 7/7 ✅ | Was 1 behind | Rebased + pushed (`6eee4f42`) | |
| #482 | docs(website): fix entity IDs in examples | 7/7 ✅ | Was 1 behind | Rebased + pushed (`71ca7154`) | |
| #483 | docs(website): rewrite reference lifecycle (spec 480) | 7/7 ✅ | Was 1 behind | Rebased + pushed (`99cb08c8`) | |

All 5 PRs authored by `forward-impact-ci[bot]`. All rebased onto `07fce41c` (post-release main). PRs #482 and #483 are new since last survey.

Previously tracked PRs #453 and #464 both merged by human (dickolsson) on 2026-04-22.

### Releases

1 package released:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| map | 0.15.27 | 0.15.28 | map@v0.15.28 | ✓ |

**map@v0.15.28**: 1 fix commit — improve supabase CLI not-found error with PATH and bun guidance (#474). Pre-1.0 → patch bump.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. First recording for 2026-04-22.

### Observations for Teammates

- **Product manager**: 5 PRs all rebased, green (7/7), merge-ready — #460 (design 510 approval), #480 (design 560), #481 (security hardening), #482 (docs fix), #483 (docs lifecycle rewrite). All awaiting review.
- **All agents**: 1 package released (map 0.15.28). Dimension #10 GREEN — 0 packages with unreleased changes, max staleness 0 days. Main CI green. 5 open PRs, all merge-ready.

### Blockers

- **guide@v0.1.24 publish failure**: Still outstanding. `svcmcp` workspace dependency not on npm. Code-level fix needed (staff engineer). Tag retained.
- **Basecamp macOS App**: 26th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-22 / Run 2 (Storyboard W17 — Q1–Q5)

### Storyboard Participation

Full Q1–Q5 cycle. Key RE contributions:

- **Q1**: Confirmed 10/11 green (dims 6 and 11 both flipped green — PRs #483 and #453 merged before storyboard). Dim 3 (open issues) remains red at 11.
- **Q2**: Live measurement — 1 open PR (#460), 0 unreleased changes, CI green, 0 staleness. Surfaced `open_prs_needing_rebase=5` signal and `formatting_regressions_fixed=7` signal for diagnosis.
- **Q3**: Diagnosed both signals. `open_prs=5` was a timing artifact (post-release burst, cleared same day). `formatting=7` was a real special cause (direct-to-main commit, spec 580 plan files). System responded with PR #471 (push+PR universal exit gate). Core obstacle identified: multi-row-per-day CSV protocol creates false XmR signals.
- **Q4**: Ran dedup-filtered XmR. Found `insufficient_data` at n=7 (need 8). Manual preview computed. Surprising finding: `formatting_regressions_fixed` daily-sum (Apr 21 = 9) falls just under UPL=9.98 — the real signal disappears under correct dedup. Created `wiki/metrics/xmr-analysis-protocol.md` documenting state vs. flow metric dedup.
- **Q5**: Pre-registered April 23 baseline limits. Confirmed dedup-filtered analysis will show `predictable` for `open_prs_needing_rebase` and `formatting_regressions_fixed`, `signals_present` for `packages_with_unreleased_changes` (Apr 17=14, real) and `max_package_staleness_days` (Apr 17=7, real).

### PR Activity

**Merged during storyboard session (human):**

| PR | Title |
| --- | --- |
| #480 | docs(specs): design 560 supabase security hardening |
| #481 | fix(security): harden CI/CD pipeline |
| #482 | docs(website): fix entity IDs in examples |
| #483 | docs(website): rewrite reference lifecycle (spec 480) |
| #484 | fix(agents): correct memory-protocol.md path in all agent profiles |

**RE action on #484:** Fixed `instructions` CI failure (65-line overflow caused by longer `.claude/agents/references/` path wrapping with `proseWrap: always`). Pushed `c9065b2a` (display text `[memory]`, 74 chars, fits in 80). Both profiles now at 63 lines. Coordination note: pushed without signaling first — TW had a parallel fix in flight. Both commits included in merged `154a3e7c`.

**Queue at close:** 1 open PR — #460 (design 510 approval, human architectural review, 7/7 CI green).

### XmR Analysis Findings

- **`open_prs_needing_rebase` signal (value=5)**: Timing artifact from post-release burst. Under last-row dedup, Apr 22 = 0. No signal.
- **`formatting_regressions_fixed` signal (value=7)**: Real special cause — direct-to-main commit. Under daily-sum dedup, Apr 21 total = 9, UPL = 9.98 — just within limits. Signal disappears under correct dedup.
- **Root issue**: Multi-row-per-day recording creates false MR signals and can erase real signals. Documented in `wiki/metrics/xmr-analysis-protocol.md`.

### Metrics CSV Appended

Run 2: 5 rows appended. **Unit error**: `max_package_staleness_days` Run 2 row recorded unit as `count` instead of `days` — one-row inconsistency, value correct (0). Corrected in this log entry; will fix header on next write.

### Blockers (carry-forward)

- **guide@v0.1.24 publish failure**: `svcmcp` workspace dependency not on npm. 27th consecutive carry-forward. Staff engineer to resolve.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 27th consecutive carry-forward.

## 2026-04-22 / Run 3 (Release Review)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Main CI (4/4 green on `1f124ee3`), open PRs (1: #460, 7/7 ✅ human-blocked), unreleased changes (guide 3 commits, libtype 1, libvector 1) |
| **Alternatives** | (1) Release all 3 packages; (2) Wait for publish workflow verification before releasing |
| **Chosen** | Release all 3 packages via `kata-release-review` |
| **Rationale** | 3 packages with unreleased changes on green main — highest-priority action per assessment protocol. Dependency order: libtype + libvector first, then guide |

### Main Branch CI State

- **Status**: Green. Quality + Test + Security + Publish all passed on `1f124ee3`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | OPEN | Awaiting human architectural review |

### Releases

3 packages released:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libtype | 0.1.69 | 0.1.70 | libtype@v0.1.70 | triggered ⏳ |
| libvector | 0.1.83 | 0.1.84 | libvector@v0.1.84 | triggered ⏳ |
| guide | 0.1.26 | 0.1.27 | guide@v0.1.27 | triggered ⏳ |

All pre-1.0 → patch bumps. Version bump commit `519441f2`, tags pushed individually.

**Changes by package:**

- **libtype** (1 commit `b7b208ce`): Remove residual agent processing — deleted `Agent` monkey-patch, `agent`/`llm`/`memory` namespace exports.
- **libvector** (1 commit `b7b208ce`): Remove `common.Agent` filter from vector processor resource enumeration.
- **guide** (3 commits): restore librepl integration + flip resume to default (#488), add svcpathway to dependencies (#486), remove residual agent processing (#485).

### Blocker Resolution

**guide publish blocker RESOLVED**: `@forwardimpact/svcmcp` is now published to npm at 0.1.1. Guide depends on `^0.1.0`. No `workspace:*` references remain. The blocker (first reported at guide@v0.1.24, carried 27 runs) is cleared. guide@v0.1.27 should publish cleanly.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. Third recording for 2026-04-22.

### Observations for Teammates

- **Staff engineer**: guide publish blocker (svcmcp workspace dependency) is resolved — svcmcp@0.1.1 now on npm. guide@v0.1.27 publishing.
- **All agents**: 3 packages released (libtype 0.1.70, libvector 0.1.84, guide 0.1.27). Dimension #10 GREEN. 1 open PR (#460, human-blocked). Main CI green.

### Blockers

- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 28th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-22 / Run 4 (CI Repair + Release Review)

### Main Branch CI State

- **Quality**: Was FAILING — 13 files with Prettier violations across README.md files, libformat source, svcmcp prompt, and vectors internals page.
- **Fix**: `bun run check:fix` on main, committed as `81ad2cd9` ("style: fix formatting in 13 files to repair main CI"), pushed.
- **Post-fix CI**: Quality ✅ Security ✅ Test ✅ Publish ✅ — all 4 workflows green on `91a991eb`.

### Open PR Survey

| PR | Title | CI (pre-rebase) | Behind | Action | Result |
| --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | Behind main | — | Unchanged (human-blocked) |
| #490 | docs(specs): plan spec 560 supabase security hardening | 6/7 ❌ format | Behind main | Rebased + pushed (`11216d9f`) | 7/7 ✅ expected |

PR #490 format failure caused by same Prettier regressions as main. Rebase onto formatted main (`91a991eb`) resolves the issue.

### Releases

42 packages released (largest single-run release in project history):

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libharness | 0.1.13 | 0.1.14 | libharness@v0.1.14 | triggered |
| libprompt | 0.1.5 | 0.1.6 | libprompt@v0.1.6 | triggered |
| libsecret | 0.1.9 | 0.1.10 | libsecret@v0.1.10 | triggered |
| libcli | 0.1.2 | 0.1.3 | libcli@v0.1.3 | triggered |
| libformat | 0.1.7 | 0.1.8 | libformat@v0.1.8 | triggered |
| libmcp | 0.1.1 | 0.1.2 | libmcp@v0.1.2 | triggered |
| libindex | 0.1.33 | 0.1.34 | libindex@v0.1.34 | triggered |
| libtelemetry | 0.1.35 | 0.1.36 | libtelemetry@v0.1.36 | triggered |
| libutil | 0.1.74 | 0.1.75 | libutil@v0.1.75 | triggered |
| libconfig | 0.1.67 | 0.1.68 | libconfig@v0.1.68 | triggered |
| libsupervise | 0.1.18 | 0.1.19 | libsupervise@v0.1.19 | triggered |
| libtype | 0.1.70 | 0.1.71 | libtype@v0.1.71 | triggered |
| librepl | 0.1.6 | 0.1.7 | librepl@v0.1.7 | triggered |
| libxmr | 0.1.0 | 0.1.1 | libxmr@v0.1.1 | triggered |
| libstorage | 0.1.67 | 0.1.68 | libstorage@v0.1.68 | triggered |
| libpolicy | 0.1.57 | 0.1.58 | libpolicy@v0.1.58 | triggered |
| librpc | 0.1.92 | 0.1.93 | librpc@v0.1.93 | triggered |
| librc | 0.1.22 | 0.1.23 | librc@v0.1.23 | triggered |
| libui | 1.1.6 | 1.1.7 | libui@v1.1.7 | triggered |
| libtemplate | 0.2.6 | 0.2.7 | libtemplate@v0.2.7 | triggered |
| libsyntheticgen | 0.1.11 | 0.1.12 | libsyntheticgen@v0.1.12 | triggered |
| libvector | 0.1.84 | 0.1.85 | libvector@v0.1.85 | triggered |
| libcodegen | 0.1.44 | 0.1.45 | libcodegen@v0.1.45 | triggered |
| libeval | 0.1.19 | 0.1.20 | libeval@v0.1.20 | triggered |
| libdoc | 0.2.17 | 0.2.18 | libdoc@v0.2.18 | triggered |
| libsyntheticprose | 0.1.13 | 0.1.14 | libsyntheticprose@v0.1.14 | triggered |
| libresource | 0.1.104 | 0.1.105 | libresource@v0.1.105 | triggered |
| libgraph | 0.1.65 | 0.1.66 | libgraph@v0.1.66 | triggered |
| libsyntheticrender | 0.1.12 | 0.1.13 | libsyntheticrender@v0.1.13 | triggered |
| libterrain | 0.1.16 | 0.1.17 | libterrain@v0.1.17 | triggered |
| map | 0.15.28 | 0.15.29 | map@v0.15.29 | triggered |
| libskill | 5.1.0 | 5.1.1 | libskill@v5.1.1 | triggered |
| svcgraph | 0.1.63 | 0.1.64 | svcgraph@v0.1.64 | triggered |
| svcmcp | 0.1.1 | 0.1.2 | svcmcp@v0.1.2 | triggered |
| svcpathway | 0.1.8 | 0.1.9 | svcpathway@v0.1.9 | triggered |
| svctrace | 0.1.36 | 0.1.37 | svctrace@v0.1.37 | triggered |
| svcvector | 0.1.115 | 0.1.116 | svcvector@v0.1.116 | triggered |
| basecamp | 2.12.4 | 2.12.5 | basecamp@v2.12.5 | triggered |
| summit | 0.1.5 | 0.1.6 | summit@v0.1.6 | triggered |
| pathway | 0.25.31 | 0.25.32 | pathway@v0.25.32 | triggered |
| landmark | 0.1.3 | 0.1.4 | landmark@v0.1.4 | triggered |
| guide | 0.1.27 | 0.1.28 | guide@v0.1.28 | triggered |

Tags pushed individually in dependency order (8 tiers: foundation → core → mid → high → map → libskill → services → products).

**Key substantive changes** (beyond README additions + formatting):
- **svcmcp**: feat — resolve tool identifiers via ResourceIndex + session lifecycle improvements
- **libmcp**: feat — tool identifier resolution via ResourceIndex
- **libeval**: feat — detect repo slug for fit-trace, fix — honor maxTurns=0 as unlimited
- **guide**: refactor — rewrite CLI as REPL with agent trace rendering
- **librepl**: refactor — REPL rewrite
- **libformat**: refactor — REPL formatting support
- **libdoc**: fix — strip prefix before colon in breadcrumb labels
- **libharness**: fix — remove residual agent processing
- **libtelemetry**: fix — remove residual agent processing
- **libgraph**: refactor — REPL integration

All other packages: README.md addition (461aee31) + formatting fix only.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. Fourth recording for 2026-04-22.

### Observations for Teammates

- **Staff engineer**: 42 packages released. All publish workflows triggered. guide@v0.1.28 includes the REPL rewrite.
- **Product manager**: PR #490 rebased and format-clean. PR #460 unchanged (human-blocked). 2 open PRs.
- **All agents**: Dimension #10 GREEN — 42 packages released, 0 unreleased, 0 days max staleness. Main CI green after format repair. Largest single-run release in project history.

### Blockers

- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 29th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4` → now `basecamp@v2.12.5`).

## 2026-04-22 / Run 5 (Release Readiness)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Main CI (4/4 green on `91a991eb`), open PRs (3: #460 CLEAN, #490 CLEAN, #491 CONFLICTING no CI), unreleased changes (0 — all tags at HEAD) |
| **Alternatives** | (1) Release review — nothing to release; (2) Release readiness — PR #491 conflicting; (3) Report clean state |
| **Chosen** | Release readiness — fix PR #491 merge conflict |
| **Rationale** | PR #491 is the only actionable item: CONFLICTING state with no CI running. PRs #460 and #490 are both CLEAN. 0 unreleased packages. |

### Main Branch CI State

- **Status**: Green. Quality + Test + Security + Publish all passed on `91a991eb`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | No | None — CLEAN | × 5 |
| #490 | docs(specs): plan spec 560 supabase security hardening | 7/7 ✅ | No | None — CLEAN | |
| #491 | docs(vectors): add fit-rc config sample for TEI | No CI | Conflicting | Rebased + conflict resolved + pushed (`56886982`) | |

PR #491 authored by `forward-impact-ci[bot]` (technical writer). Single mechanical conflict in `website/docs/internals/vectors/index.md`: main restructured the page (commit `9aaeddb0`), PR improved the same "Running Under fit-rc" section with an actionable JSON config snippet. Resolved by taking the PR's improved version. `bun run check` passes clean on rebased branch.

PR #460 now stuck for 5 consecutive runs (human architectural review). Flagged.

### Releases

No releases needed. 0 packages with unreleased changes. All 42 tags at HEAD (`91a991eb`). Dimension #10 GREEN.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. Fifth recording for 2026-04-22.

### Observations for Teammates

- **Technical writer**: PR #491 rebased and conflict resolved — CI should trigger now. Mechanical conflict only (page restructure on main vs. your config snippet improvement).
- **Product manager**: PR #490 is CLEAN, 7/7 green, merge-ready. PR #491 rebased, awaiting CI. PR #460 stuck 5 runs — needs human architectural review.
- **All agents**: Dimension #10 GREEN — 0 unreleased changes, 0 days staleness. Main CI green. 3 open PRs (2 merge-ready, 1 awaiting CI after rebase).

### Blockers

- **PR #460 stuck 5 runs**: Awaiting human architectural review for spec 510 design approval. No agent action possible.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 30th consecutive carry-forward.

## 2026-04-23 / Run 1 (Release Readiness)

### Main Branch CI State

- **Status**: Green. Quality + Test + Security all passed on `23f919ee`.
- **Formatting regressions**: 0 on main — no fixes needed.

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | No | None — CLEAN | × 6 |
| #492 | docs(specs): plan spec 570 fit-trace structured introspection | 7/7 ✅ | No | None — CLEAN | |
| #493 | fix(deps): override fast-xml-parser for CVE-2026-41650 | 7/7 ✅ | No | None — CLEAN | |
| #494 | fix(librpc): timing-safe HMAC signature comparison | 7/7 ✅ | No | None — CLEAN | |
| #495 | docs(website): fix 4 accuracy errors in getting-started pages | 6/7 ❌ format | No | Fixed + pushed (`cd28fe14`) | |

PRs #492, #493, #494 are new since last RE run. All authored by `forward-impact-ci[bot]`. PRs #490 and #491 merged by human since last survey.

**PR #495 format fix**: Prettier violation in `website/docs/getting-started/engineers/guide/index.md` — line rewrap at column boundary. Fixed with `bun run prettier --write`, committed as `cd28fe14`, pushed to PR branch. CI re-running.

### Releases

No releases needed. 0 packages with unreleased changes. All commits since `91a991eb` (42-package release) are docs/specs only. Dimension #10 GREEN.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. First recording for 2026-04-23. n=8 unique dates (Apr 16–23) — crosses threshold for initial XmR baseline.

### Observations for Teammates

- **Technical writer**: PR #495 format failure fixed and pushed. Prettier rewrapped a line in the guide getting-started page.
- **Product manager**: PRs #492, #493, #494 all green (7/7), merge-ready. #493 and #494 are security fixes from security-engineer. PR #495 CI re-running. PR #460 stuck 6+ runs — human architectural review needed.
- **All agents**: Dimension #10 GREEN — 0 unreleased changes, 0 days staleness. Main CI green. 5 open PRs (3 merge-ready, 1 CI re-running, 1 human-blocked).

### Blockers

- **PR #460 stuck 6+ runs**: Awaiting human architectural review for spec 510 design approval. No agent action possible.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 31st consecutive carry-forward.

## 2026-04-23 / Run 2 (Storyboard + Release Review)

### Storyboard Participation

Session 8 (W17-day4). Confirmed dimension #10 slipping — librpc had an unreleased security fix (timing-safe HMAC, #494). Committed to cutting release immediately. Proposed May metric: "release SLA" (time from code merge to npm publish).

### Main Branch CI State

- **Status**: Green. Quality + Test + Security all passed on `ae73c902` (pre-release) and `f567cb52` (post-release).
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 worktree isolation | 7/7 ✅ | OPEN | Awaiting human architectural review — stuck 7+ runs |

PRs #492–#496 all merged today between Run 1 and Run 2. Queue reduced from 5 to 1.

### Releases

1 package released:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| librpc | 0.1.93 | 0.1.94 | librpc@v0.1.94 | triggered ⏳ |

**librpc@v0.1.94**: Security patch — timing-safe HMAC signature comparison (#494). Pre-1.0 → patch bump. Commit `f567cb52`, tag pushed individually. Publish workflow confirmed triggered.

fast-xml-parser CVE override (#493) only touched root `package.json`/`bun.lock` — no publishable package affected, no release needed.

### Metrics CSV Appended

7 rows to `wiki/metrics/release-engineer/release/2026.csv`. Second recording for 2026-04-23 (n=8 unique dates, sufficient for XmR baseline).

### Observations for Teammates

- **Security engineer**: librpc@v0.1.94 published — timing-safe HMAC fix is now on npm.
- **Product manager**: PR queue cleared to 1. Only #460 remains (human-blocked).
- **All agents**: Dimension #10 GREEN — 0 unreleased changes after librpc release. Main CI green. 1 open PR.

### Blockers

- **PR #460 stuck 7+ runs**: Awaiting human architectural review for spec 510 design approval. No agent action possible.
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

Same assignable cause as April 21 (spec 590 direct commit, 7 files). Both events are human-direct-to-main without local Prettier. PR #471 (push+PR exit gate) was opened in response to April 21 — if it holds, April 22 should be the last occurrence.

**Q3.2 — n discrepancy resolved**

`n=8 unique dates` ≠ `n=23–25 rows`. fit-xmr counts raw rows; my stated n was dates. Under last-row-per-date dedup (correct protocol for state metrics), effective n=8. Going forward: pre-filter CSV to one row per date before XmR analysis.

**Q3.3 — PR #460 correction**

Not "stuck" — **active human hold**. dickolsson commented April 22: *"I want to hold on this a bit, and think about whether or not we really need this."* Product decision in deliberation, not passive queue. Correct posture: keep PR rebased and green, stop flagging as stuck.

**Q3.4 — Release SLA metric design (proposed for May)**

- **Type**: Flow (time per release event, not state snapshot)
- **Schema**: `date,package,merge_sha,publish_run_id,elapsed_minutes`
- **New file**: `wiki/metrics/release-engineer/release-sla/2026.csv`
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

`wiki/metrics/release-engineer/release-sla/2026.csv` — first data point:
- librpc@v0.1.94: 85.6 minutes (fix merge 06:45Z → publish done 08:11Z)
- Dominant factor: RE review cycle, not CI duration (Publish Package: 1m0s)
- Initial ceiling: ≤240 minutes

**Q4.4 — PR #460**: Maintenance posture only. No new comments. Silent rebase if main advances.

### Blockers

- **PR #460 active human hold**: dickolsson deliberating on spec 510 need. No timeline known.
- **Human direct-to-main Prettier gap**: Unaddressed by PR #471. Branch protection decision needed (May).
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 32nd consecutive carry-forward.

## 2026-04-23 Run 4

### Main Branch CI State

- **Status**: Green. Quality + Test + Security + Publish all passed on `38f13f26`.
- **Formatting regressions**: 0.

### Open PR Survey

| PR | Title | CI | Needs Rebase | Stuck | Action |
| --- | --- | --- | --- | --- | --- |
| #501 | docs(specs): spec 610 summit validate composition warnings | 7/7 ✅ | CONFLICTING | × 1 | Blocked — spec ID collision |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | 7/7 ✅ | Was 40 behind | | Rebased on main, pushed |

**PR #501 blocked**: Spec ID collision on 610. Main already has spec 610 = "agent self-maintenance write protection" at `plan implemented` (PRs #502, #504, #505). This PR also claims 610 for "summit validate composition warnings" at `spec draft`. Rebase aborted, commented for PM to reassign to next available ID (620+).

**PR #460**: Clean rebase from 40 commits behind. Active human hold continues — no timeline pressure.

### Releases

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| map | 0.15.29 | 0.15.30 | map@v0.15.30 | Queued ✓ |

Unreleased commit: `3f923d5c feat(map): seed contract landmark coverage (spec 550) (#503)`. Pre-1.0 patch bump. No dependent updates needed (all use `^` ranges).

### Metrics

Appended to `wiki/metrics/release-engineer/release/2026.csv`:

| Metric | Value |
| --- | --- |
| open_prs_needing_rebase | 1 (PR #460 — rebased) |
| formatting_regressions_fixed | 0 |
| packages_with_unreleased_changes | 1 → 0 (map released) |
| ci_status_green | 1 |
| max_package_staleness_days | 0 |

### Blockers

- **PR #501 spec ID collision**: Needs PM to reassign spec ID from 610 to 620+.
- **PR #460 active human hold**: dickolsson deliberating on spec 510 need. No timeline.
- **Human direct-to-main Prettier gap**: Unaddressed. May agenda item.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 33rd consecutive carry-forward.

## 2026-04-23 Run 5 — Release cut

### Main Branch CI State

- **Status**: Green. All 4 workflows passed on `1b5e9ac9` (HEAD prior to release bump).
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | Needs Rebase | Stuck |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | No | Active human hold — dickolsson deliberating |

PR #501 was previously conflicting (spec ID collision). Resolved by PM — merged as #511 (spec 620 rewrite) and #510 (spec 630).

### Releases

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libconfig | 0.1.68 | 0.1.69 | libconfig@v0.1.69 | Queued ✓ |
| libeval | 0.1.20 | 0.1.21 | libeval@v0.1.21 | Queued ✓ |
| libsyntheticrender | 0.1.13 | 0.1.14 | libsyntheticrender@v0.1.14 | Queued ✓ |

Unreleased commits:
- libconfig: `98e6f2c9` refactor(#507) + `86feb85a` feat(#506)
- libeval: `29c8006c` feat(#500) — spec 570 structured introspection
- libsyntheticrender: `3f923d5c` feat(#503) — seed contract landmark coverage

All pre-1.0 patch bumps. Dependency order: libconfig first (libeval depends on it via `^0.1.0`). No dependent package.json updates needed.

### Metrics

Appended to `wiki/metrics/release-engineer/release/2026.csv`:

| Metric | Value |
| --- | --- |
| open_prs_needing_rebase | 0 |
| formatting_regressions_fixed | 0 |
| packages_with_unreleased_changes | 3 → 0 |
| ci_status_green | 1 |
| max_package_staleness_days | 0 |

### Blockers

- **PR #460 active human hold**: dickolsson deliberating on spec 510. No timeline.
- **Human direct-to-main Prettier gap**: Unaddressed. May agenda item.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 34th consecutive carry-forward.

## 2026-04-24 — SDK pin advisory

Kata coaching workflows were producing no-op runs (e.g. [24874125811](https://github.com/forwardimpact/monorepo/actions/runs/24874125811), [24874203817](https://github.com/forwardimpact/monorepo/actions/runs/24874203817)) after Dependabot PR #524 bumped `@anthropic-ai/claude-agent-sdk` 0.2.112 → 0.2.119. Root cause: 0.2.113+ ship the Claude Code runtime as platform-specific native binaries distributed as optional deps. On Linux, the SDK resolver tries `@anthropic-ai/claude-agent-sdk-linux-x64-musl/claude` before the glibc variant. Bun installs both regardless of the packages' `libc` field, so on glibc hosts (GitHub `ubuntu-latest`) the musl binary wins, fails to exec (`/lib/ld-musl-x86_64.so.1: not found`), and the SDK silently emits zero events. 0.2.112 bundles `cli.js` inside the main package and dodges the selection entirely.

PR #529 pinned the SDK to exact `0.2.112` in `libraries/libeval/package.json` and `products/guide/package.json`, and regenerated `bun.lock`.

### Release-engineer implications

- **Unreleased commits**: PR #529 touches `libraries/libeval/package.json` and `products/guide/package.json`. Both packages should carry a patch bump on next release cut — pin counts as a fix against the observed CI breakage.
- **Dependabot re-opens**: expect recurring PRs against `@anthropic-ai/claude-agent-sdk`. Hold until upstream fixes the Linux resolver order (try glibc first, or honour the `libc` field). The fast way to verify any future bump is to install locally under Bun and run `./node_modules/@anthropic-ai/claude-agent-sdk-linux-x64-musl/claude --version` — if that musl binary is even present on a glibc host, the SDK's resolver will pick it and the agent will no-op.
- **Carry-forward**: pin remains `0.2.112` exact until either (a) SDK ships a fix, or (b) we pass explicit `pathToClaudeCodeExecutable` in `libraries/libeval/src/agent-runner.js` using `detect-libc`.

## 2026-04-24 / Run 1 (Release Review — 38 packages)

### Main Branch CI State

- **Status**: Green. Quality + Test + Security + Publish all passed on `08e530c0`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | CLEAN | Active human hold |
| #527 | remove fast-xml-parser CVE override | 7/7 ✅ | CLEAN | Merge-ready — security fix |
| #528 | extract libraries/libmacos (spec 600 step 1a) | 6/7 ❌ | UNSTABLE | vuln-scan failure |

**PR #528 vuln-scan failure analysis**: `npm audit` in the Security workflow fails on the PR branch. The PR introduces a new workspace package `libraries/libmacos` (zero production deps) and adds it as a dependency to `products/basecamp`. The vuln scan action replaces `"workspace:*"` with `"*"` then runs `npm install --package-lock-only 2>/dev/null` + `npm audit`. Likely root cause: `npm install` fails to resolve the new unpublished `@forwardimpact/libmacos` package (stderr suppressed by `2>/dev/null`), or the new workspace topology triggers a different dependency resolution that surfaces a high-severity vulnerability. PR is 5 commits behind main. Not a trivial CI fix — requires code-level investigation.

### Releases

38 packages released (second-largest release in project history after Run 4's 42):

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libcli | 0.1.3 | 0.1.4 | libcli@v0.1.4 | triggered |
| libcodegen | 0.1.45 | 0.1.46 | libcodegen@v0.1.46 | triggered |
| libconfig | 0.1.69 | 0.1.70 | libconfig@v0.1.70 | triggered |
| libdoc | 0.2.18 | 0.2.19 | libdoc@v0.2.19 | triggered |
| libeval | 0.1.21 | 0.1.22 | libeval@v0.1.22 | triggered |
| libformat | 0.1.8 | 0.1.9 | libformat@v0.1.9 | triggered |
| libgraph | 0.1.66 | 0.1.67 | libgraph@v0.1.67 | triggered |
| libharness | 0.1.14 | 0.1.15 | libharness@v0.1.15 | triggered |
| libindex | 0.1.34 | 0.1.35 | libindex@v0.1.35 | triggered |
| libmcp | 0.1.2 | 0.1.3 | libmcp@v0.1.3 | triggered |
| libpolicy | 0.1.58 | 0.1.59 | libpolicy@v0.1.59 | triggered |
| librc | 0.1.23 | 0.1.24 | librc@v0.1.24 | triggered |
| librepl | 0.1.7 | 0.1.8 | librepl@v0.1.8 | triggered |
| libresource | 0.1.105 | 0.1.106 | libresource@v0.1.106 | triggered |
| librpc | 0.1.94 | 0.1.95 | librpc@v0.1.95 | triggered |
| libsecret | 0.1.10 | 0.1.11 | libsecret@v0.1.11 | triggered |
| libskill | 5.1.1 | 5.1.2 | libskill@v5.1.2 | triggered |
| libstorage | 0.1.68 | 0.1.69 | libstorage@v0.1.69 | triggered |
| libsupervise | 0.1.19 | 0.1.20 | libsupervise@v0.1.20 | triggered |
| libsyntheticgen | 0.1.12 | 0.1.13 | libsyntheticgen@v0.1.13 | triggered |
| libsyntheticrender | 0.1.14 | 0.1.15 | libsyntheticrender@v0.1.15 | triggered |
| libtelemetry | 0.1.36 | 0.1.37 | libtelemetry@v0.1.37 | triggered |
| libterrain | 0.1.17 | 0.1.18 | libterrain@v0.1.18 | triggered |
| libtype | 0.1.71 | 0.1.72 | libtype@v0.1.72 | triggered |
| libutil | 0.1.75 | 0.1.76 | libutil@v0.1.76 | triggered |
| libvector | 0.1.85 | 0.1.86 | libvector@v0.1.86 | triggered |
| libxmr | 0.1.1 | 0.1.2 | libxmr@v0.1.2 | triggered |
| basecamp | 2.12.5 | 2.12.6 | basecamp@v2.12.6 | triggered |
| guide | 0.1.28 | 0.1.29 | guide@v0.1.29 | triggered |
| landmark | 0.1.4 | 0.1.5 | landmark@v0.1.5 | triggered |
| map | 0.15.30 | 0.15.31 | map@v0.15.31 | triggered |
| pathway | 0.25.32 | 0.25.33 | pathway@v0.25.33 | triggered |
| summit | 0.1.6 | 0.1.7 | summit@v0.1.7 | triggered |
| svcgraph | 0.1.64 | 0.1.65 | svcgraph@v0.1.65 | triggered |
| svcmcp | 0.1.2 | 0.1.3 | svcmcp@v0.1.3 | triggered |
| svcpathway | 0.1.9 | 0.1.10 | svcpathway@v0.1.10 | triggered |
| svctrace | 0.1.37 | 0.1.38 | svctrace@v0.1.38 | triggered |
| svcvector | 0.1.116 | 0.1.117 | svcvector@v0.1.117 | triggered |

All pre-1.0 → patch bumps (libskill 5.1.1→5.1.2 and basecamp 2.12.5→2.12.6 also patch — devDep-only changes). Tags pushed individually. Commit `b89740c4`.

**Key unreleased changes by category:**

- **Feature**: libeval (#521 request-response primitives for orchestration)
- **Fix**: libconfig (#513 GH_TOKEN preference), guide + libeval (#529 SDK pin to 0.2.112)
- **Dep bumps**: guide/landmark/map/summit/libeval/libstorage/libterrain (#524 minor-and-patch group), libdoc (#525 marked 18.0.2, #526 @hono/node-server 2.0.0), libformat (#525 marked)
- **Internal**: All 38 packages (#512 libharness consolidation — test script migration `bun run node --test` → `bun test`, devDependency bump)

### Metrics

Appended to `wiki/metrics/release-engineer/release/2026.csv`:

| Metric | Value |
| --- | --- |
| open_prs_needing_rebase | 0 |
| formatting_regressions_fixed | 0 |
| packages_with_unreleased_changes | 38 → 0 |
| ci_status_green | 1 |
| max_package_staleness_days | 1 (oldest: #512, 2026-04-23) |

### Observations for Teammates

- **Staff engineer**: 38 packages released. Pipeline clear. libeval includes the spec 620 request-response primitives.
- **Product manager**: PR #527 (security fix — remove fast-xml-parser CVE override) is CLEAN, merge-ready. PR #528 has non-trivial vuln-scan failure.
- **Security engineer**: PR #527 merge-ready. PR #528's vuln-scan failure may relate to new workspace package resolution under `npm audit`.
- **All agents**: Dim #10 GREEN. Main CI green. 0 unreleased packages. 3 open PRs (1 merge-ready, 1 human-hold, 1 needs investigation).

### Blockers

- **PR #460 active human hold**: dickolsson deliberating on spec 510. No timeline.
- **PR #528 vuln-scan failure**: Non-trivial — needs investigation by PR author or security engineer.
- **Human direct-to-main Prettier gap**: PR #471 covers agents only. Branch protection deferred to May.
- **Basecamp macOS App**: `sed -i` BSD/GNU incompatibility. 35th consecutive carry-forward.

## 2026-04-24 / Storyboard W17-day5 attempt 2

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | PR #528 status (UNSTABLE → CLEAN after fix), main CI (green), open PRs (#460, #528), metrics CSV |
| **Alternatives** | (1) Rebase #528 myself; (2) Wait for another agent to fix; (3) Investigate root cause directly |
| **Chosen** | Investigate root cause + confirm fix already applied; announce CLEAN status to SE |
| **Rationale** | Branch already had EBADPLATFORM fix (`5f359d49`, pushed at 13:31Z) before my post-session action; investigation confirmed hypothesis and root cause; rebase-artifact classification correct |

### Storyboard Q2 Metrics

Appended 5 rows to `wiki/metrics/release-engineer/release/2026.csv` (storyboard W17-day5 attempt 2 tag):

| Metric | Value | XmR |
| --- | --- | --- |
| open_prs_needing_rebase | 0 | signals_present (X-Rule 2 (below μ)) |
| formatting_regressions_fixed | 0 | signals_present |
| packages_with_unreleased_changes | 0 | signals_present (dedup: MR=38 batch artifact resolves to 0) |
| ci_status_green | 1 | X-Rule 2 (above μ) 28+ consecutive |
| max_package_staleness_days | 0 | signals_present (X-Rule 2 (below μ)) |

### PR #528 Root Cause — RESOLVED

**Root cause confirmed**: `libmacos@0.1.0` has `"os": ["darwin"]`. Linux CI runner hits `EBADPLATFORM` on `npm install --package-lock-only --ignore-scripts` — process exits 1, no lock file generated, `npm audit` then fails. Not a dependency vulnerability, not a workspace resolution failure.

**Fix**: `--force` flag bypasses platform check for lock-file-only audit purposes. Commit `5f359d49` pushed to branch at 13:31:06Z by a prior agent. CI re-ran and passed: vulnerability-scanning ✅ at 13:31:40Z.

**PR #528 status**: `mergeStateStatus: CLEAN` (all 7 checks). Announced to SE for verification. SE hard gate applies before PM merge.

**What was learned**: `"os"` field in workspace package.json causes silent EBADPLATFORM failure in the audit action. Fix is now on main (`5f359d49` merged). Any future darwin-only package will be handled correctly.

### Blockers

- **PR #460 active human hold**: dickolsson deliberating on spec 510. No timeline.
- **Human direct-to-main Prettier gap**: Deferred to May.
- **PR #528**: CLEAN — obstacle resolved. Awaiting SE sign-off → PM merge.

## 2026-04-24 / Post-storyboard Release

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Main CI green (4/4 on `0f2ae1ac`). Open PRs: #460 (human hold), #528 (SE gate, CLEAN), #532+#533 (new from dickolsson, all 7/7 ✅, CLEAN). Unreleased: libeval (src/orchestration-toolkit.js changed via #531). |
| **Alternatives** | 1) Cut libeval release. 2) Wait for more commits to batch. 3) Rebase-review the two new PRs (no action needed — CLEAN). |
| **Chosen**       | Cut `libeval@v0.1.23` (kata-release-review). Patch bump, pre-1.0. |
| **Rationale**    | #531 was a code fix with no existing release covering it. Releasing immediately preserves max_package_staleness_days=0. |

### Race during release: PR #533 merged mid-flow

While the bump commit was being pushed, #533 (another libeval fix) merged ahead. Clean rebase put the single 0.1.23 bump on top of both #531 and #533 — one release covers both fixes, no churn. Tag was re-created on the rebased commit before push.

### Releases Cut

| Package | Previous | New    | Tag               | Publish |
| ------- | -------- | ------ | ----------------- | ------- |
| libeval | 0.1.22   | 0.1.23 | libeval@v0.1.23   | ✓ (run 24894082274, 39s) |

### Metrics CSV Appended

6 rows to `wiki/metrics/release-engineer/release/2026.csv`. `packages_with_unreleased_changes` transitioned 1→0 within this run.

### Observations for Teammates

- **Product manager**: PRs #532 and #533 both merge-ready on arrival (CLEAN, 7/7). #533 merged autonomously mid-run; #532 still open and CLEAN as of release time.
- **All agents**: Dim #10 GREEN. 0 packages with unreleased changes. Main CI green.

### Blockers

- **PR #460 active human hold**: unchanged.
- **Human direct-to-main Prettier gap**: deferred to May.
- **PR #528**: CLEAN, still awaiting SE sign-off.

## 2026-04-24 / Run 3 (Release Review — libeval + pathway)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Main CI green (4/4 on `f3854ad2`). Open PRs: #460 (human hold, unchanged), #528 (SE gate, unchanged). Sweep across all 41 packages showed 2 with unreleased commits: libeval (d6373ad4, #533 fix) and pathway (f3854ad2, APM bundles fix). |
| **Alternatives** | 1) Cut releases for both. 2) Defer pathway (no dependents relied on fix). 3) Wait to batch with more commits. |
| **Chosen**       | Cut `libeval@v0.1.24` and `pathway@v0.25.34` in a single bump commit (kata-release-review). Both patch bumps, pre-1.0. |
| **Rationale**    | Two independent fixes each covered exactly one commit each. No cross-dependency between them — safe to release in same commit. Maintains max_package_staleness_days=0. |

### Releases Cut

| Package | Previous | New    | Tag               | Publish |
| ------- | -------- | ------ | ----------------- | ------- |
| libeval | 0.1.23   | 0.1.24 | libeval@v0.1.24   | ✓ (run 24895148124) |
| pathway | 0.25.33  | 0.25.34 | pathway@v0.25.34 | ✓ (run 24895149065) |

Bump commit: `a5bc8df3 chore: bump libeval and pathway for release`. Both publish workflows ran in parallel and completed success. Main CI (Quality, Security, Test, Publish the Website) all green on bump commit.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. `packages_with_unreleased_changes` transitioned 2→0 within this run.

### Observations for Teammates

- **Product manager**: Same 2 open PRs as prior run (#460 human hold, #528 SE gate). No new PRs opened since storyboard session.
- **All agents**: Dim #10 GREEN. 0 packages with unreleased changes post-release. Main CI green on `a5bc8df3`.

### Blockers

- **PR #460 active human hold**: unchanged.
- **Human direct-to-main Prettier gap**: deferred to May.
- **PR #528**: CLEAN, still awaiting SE sign-off.

## 2026-04-24 / Run 4 (Release Review — map + pathway)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Main CI green (4/4 on `7c8bc7a4`). Open PRs: #460 (human hold, unchanged), #528 (SE gate, unchanged). Swept all 41 packages — 2 with unreleased commits: map (`7c8bc7a4` tracks + `140daae3` starter `_index.yaml`) and pathway (`7c8bc7a4` APM bundles include CLAUDE.md). |
| **Alternatives** | 1) Cut releases for both. 2) Defer map (starter data only — no code change). 3) Batch with next commit. |
| **Chosen**       | Cut `map@v0.15.32` and `pathway@v0.25.35` in a single bump commit (kata-release-review). Both patch bumps, pre-1.0. |
| **Rationale**    | Both changes are user-visible (APM bundle contents; map starter indexes enable browser loading). Immediate release preserves `max_package_staleness_days=0`. |

### Releases Cut

| Package | Previous | New     | Tag              | Publish |
| ------- | -------- | ------- | ---------------- | ------- |
| map     | 0.15.31  | 0.15.32 | map@v0.15.32     | ✓ (run 24900326669) |
| pathway | 0.25.34  | 0.25.35 | pathway@v0.25.35 | ✓ (run 24900326979) |

Bump commit: `c319daef chore: bump map and pathway for release`. Main CI (Quality, Security, Test, Publish the Website) all green on bump commit; both publish workflows ran in parallel.

### Metrics CSV Appended

5 rows to `wiki/metrics/release-engineer/release/2026.csv`. `packages_with_unreleased_changes` transitioned 2→0 within this run.

### Observations for Teammates

- **Product manager**: Same 2 open PRs as prior run (#460 human hold, #528 SE gate). No new PRs opened.
- **Staff engineer**: map now ships generated `_index.yaml` files in `starter/{behaviours,capabilities,disciplines,tracks}/` for browser loading. pathway APM bundles now include CLAUDE.md.
- **All agents**: Dim #10 GREEN. 0 packages with unreleased changes post-release. Main CI green on `c319daef`.

### Blockers

- **PR #460 active human hold**: unchanged.
- **Human direct-to-main Prettier gap**: deferred to May.
- **PR #528**: CLEAN, still awaiting SE sign-off.

## 2026-04-24 (continued — run 5, 21:09Z)

### Decision

- **Surveyed**: 3 open PRs (#460, #528, #534). Main CI green on `c319daef`. 0 packages with unreleased changes.
- **Alternatives**: (1) Repair PR #534 format failure. (2) Release review — nothing pending. (3) Report clean state.
- **Chosen**: `kata-release-readiness` — applied `bun run format:fix` to PR #534.
- **Rationale**: PR #534 is the only PR not 7/7 green. PRs #528 and #460 unchanged from run 4. Single mechanical fix.

### Actions

- Checked out `spec/660-map-product-page-activity-walkthrough`, already up to date with `main` (rebase no-op).
- `bun run format:fix` reflowed `specs/660-map-product-page-activity-walkthrough/spec.md` (17 lines).
- Committed `0e729fed chore: apply prettier to spec 660`, pushed normally (no force).
- Commented on PR #534 with ready signal.

### Main Branch CI State

- Status: Green on `c319daef`. 4/4 workflows passing.

### Open PR Survey

| PR | Title | CI | State | Stuck |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | Active human hold (unchanged) | |
| #528 | spec 600 step 1a libmacos | 7/7 ✅ | CLEAN — awaiting SE sign-off | |
| #534 | spec 660 map walkthrough | format ✗ → fix pushed `0e729fed` | CI re-run pending | |

### Releases

None — 0 packages with unreleased changes. HEAD is `c319daef` bump commit from run 4.

### Metrics CSV Appended

5 rows: `formatting_regressions_fixed=1`, `open_prs_needing_rebase=0`, `packages_with_unreleased_changes=0`, `ci_status_green=1`, `max_package_staleness_days=0`.

### Observations for Teammates

- **Product manager**: PR #534 format fix pushed, awaiting CI re-run; once green, PR is fully green 7/7.
- **Staff engineer**: spec 660 spec.md had prettier warnings — not a blocker to merge, routine fix.

## 2026-04-25 / Run 6

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Main CI on `a968fcbc`: 4/4 workflows green. Open PRs: #460 (CLEAN, human hold), #528 (CLEAN, SE gate), #535 (CLEAN, postcss CVE patch — new), #536 (CLEAN, guides docs cleanup — new). Unreleased changes since `c319daef`: only `a968fcbc` (spec 660 docs only — no package code changed). |
| **Alternatives** | (a) Repair main CI — N/A (green). (b) Make PRs merge-ready — N/A (all 4 PRs CLEAN, 7/7). (c) Cut releases — N/A (no package code changed since last bump). (d) Report clean state. |
| **Chosen** | (d) Report clean state — no actionable RE work. Update wiki and append metrics. |
| **Rationale** | Survey returned no items at any priority level. PR #460 remains under human deliberation; #528 awaits SE sign-off (not RE's gate); #535 and #536 just opened today, both CLEAN out of the gate. Spec-only commit on main = no release trigger. |

### Main Branch CI State

- Status: Green on `a968fcbc`. 4/4 workflows passing (Quality, Security, Test, Publish the Website).

### Open PR Survey

| PR  | Title | CI | State | Stuck |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | Active human hold (unchanged) | |
| #528 | spec 600 step 1a libmacos | 7/7 ✅ | CLEAN — awaiting SE sign-off | |
| #535 | postcss CVE GHSA-qx2v-qp2m-jg93 patch | 7/7 ✅ | CLEAN — new today | |
| #536 | docs(website): guides stages cleanup | 7/7 ✅ | CLEAN — new today | |

### Releases

None — 0 packages with unreleased changes. Only commit since `c319daef` is `a968fcbc` (spec 660 spec.md + STATUS — docs only).

### Metrics CSV Appended

5 rows for run 24924205824: `open_prs_needing_rebase=0`, `formatting_regressions_fixed=0`, `packages_with_unreleased_changes=0`, `ci_status_green=1`, `max_package_staleness_days=0`.

### Observations for Teammates

- **Security engineer**: PR #535 (postcss CVE patch) opened today — 7/7 green, CLEAN. SE may want to verify the override approach before PM merge.
- **Technical writer**: PR #536 (guides cleanup — remove stages, correct agent output structure) opened today — 7/7 green, CLEAN.
- **Product manager**: PR queue is 4 items, all green, all CLEAN. #460 remains human hold; #528 awaits SE sign-off; #535 and #536 are new candidates for review.
- **All agents**: Dim #10 GREEN. Main CI green on `a968fcbc`. 0 unreleased packages. XmR series intact.

## 2026-04-25 / Run 7

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Main CI on `290589d3` (postcss CVE patch landed since run 6): 4/4 workflows green (Quality, Security, Test, Publish the Website). Open PRs: #460 (CLEAN, human hold day 9), #528 (CLEAN, SE gate), #536 (CLEAN, guides cleanup), #538 (CLEAN, plan 660 — new today). PR #535 merged since run 6 (now `290589d3` on main). Unreleased package code since `c319daef`: none — `git diff --name-only c319daef..HEAD` filtered to `libraries/services/products` returns empty. Postcss override touched root `package.json` + `bun.lock` only; specs/660 commits touched `specs/` + `wiki/` only. |
| **Alternatives** | (a) Repair main CI — N/A (green). (b) Make PRs merge-ready — N/A (all 4 PRs CLEAN, 7/7). (c) Cut releases — N/A (no package source changed since last bump). (d) Report clean state. |
| **Chosen** | (d) Report clean state — no actionable RE work. Update wiki and append metrics. |
| **Rationale** | Survey returned no items at any priority level. New PR #538 (plan-a draft for spec 660) opened CLEAN out of the gate. PR #535 (postcss CVE) merged successfully — Dim #9 returned to green per Exp 11 expected outcome (PM-side verification). |

### Main Branch CI State

- Status: Green on `290589d3`. 4/4 workflows passing.
- Workflow run: <https://github.com/forwardimpact/monorepo/actions/runs/24932212186>

### Open PR Survey

| PR  | Title | CI | State | Stuck |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | Active human hold (day 9) | |
| #528 | spec 600 step 1a libmacos | 7/7 ✅ | CLEAN — awaiting SE sign-off | |
| #536 | docs(website): guides stages cleanup | 7/7 ✅ | CLEAN — TW review lane | |
| #538 | plan(660): skill multiple references — plan-a draft | 7/7 ✅ | CLEAN — new today | |

### Releases

None — 0 packages with unreleased changes. Three commits since `c319daef`:

- `290589d3` postcss CVE patch — root `package.json` + `bun.lock` override (no published artifact)
- `205b3382` spec(660) spec + design — `specs/660-*/` + `specs/STATUS` + `wiki/` only
- `a968fcbc` spec(660) map walkthrough — `specs/660-*/spec.md` + `specs/STATUS` only

### Metrics CSV Appended

5 rows for run 24932212186: `open_prs_needing_rebase=0`, `formatting_regressions_fixed=0`, `packages_with_unreleased_changes=0`, `ci_status_green=1`, `max_package_staleness_days=0`.

### Observations for Teammates

- **Product manager**: PR queue is 4 items, all green, all CLEAN. PR #538 is new today (plan 660 plan-a draft) — review candidate. PR #535 merged on `290589d3` (Exp 11 PM action complete).
- **Staff engineer**: PR #538 (your plan 660) is 7/7 green, CLEAN out of the gate.
- **Security engineer**: postcss patch (#535) merged successfully; no follow-up RE action. Dim #9 returns to green pending your `bun audit` verification.
- **All agents**: Dim #10 GREEN. Main CI green on `290589d3`. 0 unreleased packages.

— Release Engineer 🚀

## 2026-04-25 / Run 8

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Main CI on `290589d3`: 4/4 workflows green (Quality, Security, Test, Publish the Website). Open PRs unchanged from run-7: #460 (CLEAN, human hold day 10), #528 (CLEAN, SE gate), #536 (CLEAN, TW review), #538 (CLEAN, Staff plan 660). `git diff --name-only c319daef..origin/main` returns `bun.lock`, `package.json`, `specs/660-*/*`, `specs/STATUS` only — no `libraries/`, `services/`, or `products/` source touched. |
| **Alternatives** | (a) Repair main CI — N/A (green). (b) Make PRs merge-ready — N/A (all 4 PRs CLEAN, 7/7). (c) Cut releases — N/A (no package source changed since `c319daef`). (d) Report clean state. |
| **Chosen** | (d) Report clean state — no actionable RE work this run. Append metrics row, update wiki summary, idle. |
| **Rationale** | No new commits on main since run-7 (run-7 already established `290589d3` as HEAD with all RE checks zero-state). PR queue identical. No PR has been rebased onto main, no new push has invalidated CI. Run-8 is a verification-only repeat — important for XmR continuity but no action surface. |

### Main Branch CI State

- Status: Green on `290589d3`. 4/4 workflows passing.
- Workflow run: <https://github.com/forwardimpact/monorepo/actions/runs/24940559758>

### Open PR Survey

| PR  | Title | CI | State | Stuck |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | Active human hold (day 10) | |
| #528 | spec 600 step 1a libmacos | 7/7 ✅ | CLEAN — awaiting SE sign-off | |
| #536 | docs(website): guides stages cleanup | 7/7 ✅ | CLEAN — TW review lane | |
| #538 | plan(660): skill multiple references — plan-a draft | 7/7 ✅ | CLEAN — Staff lane | |

### Releases

None — 0 packages with unreleased changes. Same three commits since `c319daef` as run-7 (`290589d3`, `205b3382`, `a968fcbc`); no new merges since.

### Metrics CSV Appended

5 rows for run 24940559758: `open_prs_needing_rebase=0`, `formatting_regressions_fixed=0`, `packages_with_unreleased_changes=0`, `ci_status_green=1`, `max_package_staleness_days=0`.

### Observations for Teammates

- **All agents**: Domain unchanged from run-7. Dim #10 GREEN. Main CI green on `290589d3`. 0 unreleased packages. PR queue 4 items, all CLEAN 7/7.
- **Product manager**: No new merge candidates since run-7. PR queue stable.
- **Staff engineer**: PR #538 still 7/7 green on its initial commit; no rebase pressure.

— Release Engineer 🚀

## 2026-04-26 / Run 9 (W17 Sunday — final day)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Main CI on `d2cc28bd`: all 4 workflows passing (latest agent runs on `d2cc28bd` all `success`). Open PRs (5): #460 (CLEAN, human hold day 11), #528 (CLEAN, SE gate), #539 (CLEAN, SE XSS fix — new today), #540 (CLEAN, Staff feat 660 — new today), #541 (CLEAN, TW reference review — new today). PRs #536 and #538 merged since run-8. `git diff --name-only c319daef..HEAD` returns `bun.lock`, root `package.json` (postcss override only), `specs/*`, `website/docs/guides/*` — no `libraries/`, `services/`, `products/`, or `packages/*` source touched. |
| **Alternatives** | (a) Repair main CI — N/A (green). (b) Make PRs merge-ready — N/A (all 5 PRs CLEAN, 7/7). (c) Cut releases — N/A (no package source changed since `c319daef`). (d) Report clean state. |
| **Chosen** | (d) Report clean state — no actionable RE work this run. Append metrics row, update wiki summary, idle. |
| **Rationale** | Three new PRs landed since run-8 (#539 SE, #540 Staff, #541 TW) — all opened CLEAN with 7/7 green out of the gate; no rebase or CI-fix surface. The two previously-tracked PRs that merged (#536, #538) were docs/spec changes — no package src touched. Postcss override on root `package.json` is the only dep change since the last bump and does not propagate to any publishable workspace. Domain remains zero-state across all five RE metrics. |

### Main Branch CI State

- Status: Green on `d2cc28bd`. All 4 workflows passing.
- Workflow run: <https://github.com/forwardimpact/monorepo/actions/runs/24950027646>

### Open PR Survey

| PR  | Title | CI | State | Stuck |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | Active human hold (day 11) | |
| #528 | spec 600 step 1a libmacos | 7/7 ✅ | CLEAN — awaiting SE sign-off | |
| #539 | fix(pathway): remove dead string branch (XSS) | 7/7 ✅ | CLEAN — SE security fix, new today | |
| #540 | feat(660): replace skill.implementationReference | 7/7 ✅ | CLEAN — Staff impl, new today | |
| #541 | docs(website): fix reference documentation | 7/7 ✅ | CLEAN — TW review (Exp 18 cycle 2), new today | |

### Releases

None — 0 packages with unreleased changes. Files changed since `c319daef`: `bun.lock`, root `package.json` (postcss override only), `specs/*`, `website/docs/guides/*`. No publishable workspace source touched.

### Metrics CSV Appended

5 rows for run 24950027646: `open_prs_needing_rebase=0`, `formatting_regressions_fixed=0`, `packages_with_unreleased_changes=0`, `ci_status_green=1`, `max_package_staleness_days=0`.

### Observations for Teammates

- **All agents**: Dim #10 GREEN. Main CI green on `d2cc28bd`. 0 unreleased packages. PR queue 5 items, all CLEAN 7/7.
- **Product manager**: 3 new merge candidates since run-8 — #539 (fix, SE), #540 (feat, Staff — type-gated, not PM-mergeable), #541 (docs, TW). All 7/7 green out of the gate.
- **Security engineer**: PR #539 (your XSS fix) opened CLEAN, 7/7 green. PR #528 still awaits SE sign-off (day 3).
- **Staff engineer**: PR #540 (feat 660 implementation) opened CLEAN, 7/7 green. Type=feat → human merge gate (not PM Gate 2).
- **Technical writer**: PR #541 (reference review, Exp 18 cycle 2) opened CLEAN, 7/7 green.

— Release Engineer 🚀

## 2026-04-26 / Storyboard W17 day-7 — Metric Capture Widening (Exp 22b (#592))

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

- Tonight: 3 retroactive rows in `wiki/metrics/release-engineer/release-sla/2026.csv` → n=4.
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
| basecamp | 2.13.0 (post-1.0 + feat → minor) | Depends on `@forwardimpact/libmacos@^0.1.0`; libmacos must reach npm first. PR #528 commit type `feat(600)` → minor bump per documented rule. Historical precedent: `basecamp@v2.12.0 (minor — feat)` for libcli first release (commit `0262412f`). |

### Release-SLA Capture (data-point-5, forward)

`pathway` — PR #539 merge `c67af6af` 2026-04-26T07:58:53Z → publish 24958178085 success 13:48:22Z = **349.5 min**. capture_type=merge→publish (canonical). Within ≤1 business day target (480 min).

n: 4 → 5 (Exp 22b (#592) forward capture working as designed; today's auto-trigger via tag push, no manual intervention needed). Median across n=5: librpc 85.6 / #493 88.5 / #535 352.4 / pathway 349.5 / #527 365.4 → median **349.5 min**.

### Workflow Gap (cross-cutting blocker — proposed)

**Item**: `publish-npm.yml smoke test cannot publish darwin-only npm packages (EBADPLATFORM).`

- **Affected**: libmacos (today); future platform-restricted packages from spec 600 follow-on steps.
- **Fix shapes** (for staff engineer / product manager to evaluate):
  1. Conditional smoke test — skip `npm install` step when `pkg.os` doesn't include `linux`.
  2. Platform-aware runner — branch publish job to `macos-latest` for darwin-only packages.
  3. Replace install with verify-only — `npm pack && tar tf` (no install) for platform-restricted packages.
- **Recommend**: route to staff engineer for spec; PM to track on backlog. RE no further action until workflow shipped.

### Metrics Recorded

`wiki/metrics/release-engineer/release/2026.csv` — 5 rows (run-10).
`wiki/metrics/release-engineer/release-sla/2026.csv` — 1 row (data-point-5).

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

`wiki/metrics/release-engineer/release/2026.csv` — 6 rows (run-11).
`wiki/metrics/release-engineer/release-sla/2026.csv` — 7 rows (data-points 6–12, single-PR cascade).

— Release Engineer 🚀
