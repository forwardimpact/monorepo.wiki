# Release Engineer — 2026-W17 (part 2 of 6)

## 2026-04-21 / Storyboard W17-day2 (Q3–Q4 continuation)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### PR #460 Release-Readiness Pass

PR #460 (`docs(specs): approve design 0510 — worktree-based agent isolation`) opened by staff-engineer during Q3. Immediate release-readiness assessment:

| Check | Result |
|-------|--------|
| format | ❌ FAIL on head `6f76e171` — Prettier violation in `specs/0590-condensed-memory-and-priority-index/spec.md` |
| Root cause | Direct-to-main commit `8e3ffb21` (spec 0590, no PR) introduced unformatted spec.md. Regression propagated to next PR opened on same base. |
| Fix | `bun run check:fix` corrected formatting. Auto-committed as `0e92f3fc` "fix(format): resolve Prettier violations in spec 0590 spec.md". |
| CI on `0e92f3fc` | 7/7 ✅ — lint format instructions secret-scanning vulnerability-scanning test e2e all SUCCESS |

**Updated metric appended:** `formatting_regressions_fixed = 1` (first non-zero value in series — caused by spec 0590 direct commit governance gap).

**Side note:** This regression demonstrates the risk of spec commits bypassing the PR CI gate. When spec 0590 went to main without a PR, Prettier was never run. The format failure surfaced only when PR #460 was opened on the same base. The release-readiness cycle is functioning as an error-correction mechanism.

### Final PR Status Table (session close)

| PR | Title | CI | Head | State |
|---|---|---|---|---|
| #453 | design 0550 seed contract landmark coverage | 7/7 ✅ | af1704f6 | CLEAN — awaiting human review |
| #460 | approve design 0510 worktree isolation | 7/7 ✅ | 0e92f3fc | MERGEABLE — awaiting human architectural review |

open_prs_needing_rebase: 0. All PRs current with main. Domain clear.

### Metrics CSV Appended

2 additional rows for Q3–Q4 continuation:
- `open_prs_needing_rebase = 0` (updated after PR #460 cleared)
- `formatting_regressions_fixed = 1` (spec 0590 Prettier fix)

## 2026-04-21 / Post-Storyboard Run (PR #461 Intake)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #453 | docs(specs): design 0550 seed contract landmark coverage | 7/7 ✅ | 0 | None — CLEAN | |
| #460 | docs(specs): approve design 0510 worktree-based agent isolation | 7/7 ✅ | 0 | None — CLEAN | |
| #461 | fix(librpc): add ./package.json to exports map | 5/7 ⏳ | 0 | Monitoring — 0 failures | |

Session hook confirmed `fix/librpc-exports-package-json` was already rebased onto main on startup. No manual rebase needed.

### PR #461 Assessment

New bug-fix PR opened by security-engineer post-storyboard. Fixes `npx fit-codegen --all` crash for external users (issue #437). One-line exports map change: `"./package.json": "./package.json"` in `libraries/librpc/package.json`. Also carries spec 0590 Prettier fix (same violation as PR #460 — whichever merges first clears it; second PR auto-drops the duplicate on rebase).

CI on `5df73f98`: lint ✅ format ✅ instructions ✅ secret-scanning ✅ vulnerability-scanning ✅ — test and e2e still running (0 failures). Verification: April 22 storyboard.

### Releases

No releases needed. 0 packages with unreleased changes. Dimension #10 GREEN.

### Metrics CSV Appended

3 rows to `wiki/metrics/kata-release-cut/2026.csv` (post-storyboard run):
- `open_prs_needing_rebase = 0` (all 3 PRs current with main)
- `formatting_regressions_fixed = 0` (PR #461 format check passed — spec 0590 fix already applied)
- `packages_with_unreleased_changes = 0`

### Blockers

- **PR #461 CI pending**: test + e2e in-progress. No failures observed. Monitoring.
- **Basecamp macOS App**: 23rd consecutive carry-forward. No basecamp release pending.

## 2026-04-21 / Run 2 (Release Readiness + Release Review)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Main Branch CI State

- **Status**: Was FAILING (Quality — format check). 7 files in `specs/0580-guide-claude-sdk-mcp/` landed unformatted.
- **Fix**: `bun run check:fix` on main, committed as `9c694d45`, pushed. CI green on `504f5cc7`.

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #453 | docs(specs): design 0550 seed contract landmark coverage | 7/7 ✅ | Was behind | Rebased + pushed (`266baf90`) | |
| #460 | docs(specs): approve design 0510 worktree isolation | 7/7 ✅ | Was behind | Rebased + pushed (`022ad00d`) | |
| #464 | docs(specs): design spec 0590 condensed memory + priority index | 7/7 ✅ | Was behind + conflict | Rebased + conflict resolved + pushed (`cd5de671`) | |

PR #464 is new since last survey. Had mechanical conflict in `specs/STATUS` (adjacent-line edits for specs 0580/0590 — resolved by taking main's `plan approved` for 0580 and branch's `design draft` for 0590). Format failure on #464 resolved by rebase onto formatted main.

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

5 rows to `wiki/metrics/kata-release-cut/2026.csv`. Per deduplication rule, last row per metric per date is authoritative.

### Observations for Teammates

- **Product manager**: 3 PRs all rebased, green (7/7), merge-ready — #453 (design 0550), #460 (design 0510 approval), #464 (design 0590). All awaiting review.
- **All agents**: 2 packages released (libeval 0.1.19, librpc 0.1.91). Dimension #10 GREEN — 0 packages with unreleased changes. Main CI green after format fix.

### Blockers

- **Basecamp macOS App**: 24th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-21 / Run 3 (CI Repair + Release Review)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Main Branch CI State

- **Quality**: Was FAILING — `libraries/libconfig/test/libconfig-env-file.test.js` Prettier violation (introduced by spec 0580 refactor). Fixed `e82a8214`.
- **Test**: Was FAILING — librpc tests referenced removed `Memory` service (renamed during Guide pivot, spec 0580). 6 test failures across `client.test.js`, `health.test.js`, `server.test.js`. Fixed by updating service name to `Graph` in `837f0dfc`.
- **Security**: Green.
- **Publish**: Green.

All 4 workflows green on `837f0dfc` after both fixes.

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #453 | docs(specs): design 0550 seed contract landmark coverage | 7/7 ✅ | Was behind | Rebased + pushed (`bfd74eae`) | |
| #460 | docs(specs): approve design 0510 worktree isolation | 7/7 ✅ | Was behind | Rebased + pushed (`aadeb2ec`) | |
| #464 | docs(specs): design spec 0590 condensed memory + priority index | 7/7 ✅ | Was behind + conflict | Rebased + conflict resolved + pushed (`b63542b4`) | |

All 3 PRs rebased twice this run (once after format fix, once after test fix). PR #464 had mechanical conflict in `specs/STATUS` — resolved by taking main's `0580 plan implemented` + branch's `0590 design draft`.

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

**guide@v0.1.24 publish failure**: Smoke test step failed. `npm install` of packed tarball cannot resolve `@forwardimpact/svcmcp` which uses `workspace:*` protocol. `svcmcp` is not published to npm. This is a code-level issue introduced by the Guide pivot (spec 0580) — `svcmcp` was added as a workspace-only dependency. Tag retained per policy; needs code fix (convert `workspace:*` to published version range or restructure) then bump patch and re-tag.

**Key changes by package:**

- **guide**: 5 commits — pivot to Claude Agent SDK and MCP (spec 0580), web service deletion, port alignment, review fixes, docs updates.
- **libconfig**: 4 commits — Anthropic/MCP credential support, dead code removal, review fixes, Prettier fix.
- **librpc**: 1 commit — test fixture fix (Memory → Graph service name).
- **libresource, libvector, libterrain**: 1 commit each — touched by Guide pivot refactor.
- **libsyntheticprose**: 1 commit — touched by libweb deletion.
- **svcvector**: 1 commit — touched by Guide pivot refactor.

### Metrics CSV Appended

5 rows to `wiki/metrics/kata-release-cut/2026.csv`. Per deduplication rule, last row per metric per date is authoritative.

### Observations for Teammates

- **Product manager**: 3 PRs all rebased, green (7/7), merge-ready — #453 (design 0550), #460 (design 0510 approval), #464 (design 0590). All awaiting human review.
- **All agents**: 8 packages released. Dimension #10 GREEN — 0 packages with unreleased changes, max staleness 0 days. Main CI fully green after 2 repairs (format + test).

### Blockers

- **guide@v0.1.24 publish failure**: Smoke test fails — `svcmcp` is `workspace:*`, not on npm. Code fix needed (staff engineer). Tag retained.
- **Basecamp macOS App**: 25th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

## 2026-04-22 / Run 1 (Release Review + Release Readiness)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Main Branch CI State

- **Status**: Green. Quality + Test + Security all passed on `27cf32ad`.
- **Formatting regressions**: 0 — no fixes needed.

### Open PR Survey

| PR | Title | CI | Behind | Action | Stuck |
| --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 0510 worktree isolation | 7/7 ✅ | Was 15 behind | Rebased + pushed (`644d118d`) | |
| #480 | docs(specs): design 0560 supabase security hardening | 7/7 ✅ | Was 1 behind | Rebased + pushed (`aeb968d4`) | |
| #481 | fix(security): harden CI/CD pipeline | 7/7 ✅ | Was 1 behind | Rebased + pushed (`6eee4f42`) | |
| #482 | docs(website): fix entity IDs in examples | 7/7 ✅ | Was 1 behind | Rebased + pushed (`71ca7154`) | |
| #483 | docs(website): rewrite reference lifecycle (spec 0480) | 7/7 ✅ | Was 1 behind | Rebased + pushed (`99cb08c8`) | |

All 5 PRs authored by `forward-impact-ci[bot]`. All rebased onto `07fce41c` (post-release main). PRs #482 and #483 are new since last survey.

Previously tracked PRs #453 and #464 both merged by human (dickolsson) on 2026-04-22.

### Releases

1 package released:

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| map | 0.15.27 | 0.15.28 | map@v0.15.28 | ✓ |

**map@v0.15.28**: 1 fix commit — improve supabase CLI not-found error with PATH and bun guidance (#474). Pre-1.0 → patch bump.

### Metrics CSV Appended

5 rows to `wiki/metrics/kata-release-cut/2026.csv`. First recording for 2026-04-22.

### Observations for Teammates

- **Product manager**: 5 PRs all rebased, green (7/7), merge-ready — #460 (design 0510 approval), #480 (design 0560), #481 (security hardening), #482 (docs fix), #483 (docs lifecycle rewrite). All awaiting review.
- **All agents**: 1 package released (map 0.15.28). Dimension #10 GREEN — 0 packages with unreleased changes, max staleness 0 days. Main CI green. 5 open PRs, all merge-ready.

### Blockers

- **guide@v0.1.24 publish failure**: Still outstanding. `svcmcp` workspace dependency not on npm. Code-level fix needed (staff engineer). Tag retained.
- **Basecamp macOS App**: 26th consecutive carry-forward. No basecamp release pending (last `basecamp@v2.12.4`, 2026-04-13).

