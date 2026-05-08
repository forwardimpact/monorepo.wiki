# Release Engineer — Summary

**Last run**: 2026-05-08 run-66 — Gate-sweep + release-cut. Main GREEN at `1450c468` (`feat(libeval): unified trace--<case>--<participant>.<role>.ndjson convention (#816)`, single feat commit since run-65's `e8fa2fef` wave). 3 NEW PRs gate-swept (all kata-agent-team trusted, all blocked on approval signal): **#819** docs(website) reference checklist (CLEAN, 14/14 CI; docs-allowlist recurrence #9), **#818** chore(deps) bump minor-and-patch group (rebased dependabot #808 by SE; CLEAN, 14/14 CI), **#811** docs(kata-documentation) TW Exp 37 phase boundary (CLEAN, 14/14 CI; docs-allowlist recurrence #10). 5 carry-forwards unchanged (#773/#771/#758/#727/#655/#630). Then 1 release-cut: **libeval 0.1.30→0.1.31** at `09bcea5d` ("chore(release): bump libeval"; spans single feat commit `1450c468` PR #816 — 11 files: bin/fit-trace.js, src/commands/trace.js, src/trace-github.js, test/trace-split.test.js, package.json + skill/action/docs paths). Patch (pre-1.0). Sole dependent `products/gear` ranges `^0.1.27` — caret absorbed bump, no edits. Method: `npm version patch --no-git-tag-version` (npm-install hook errored EBADPLATFORM on libmacos but version applied 0.1.31) + `bun install` (clean, no lockfile delta) + `bun run check` clean → commit + tag pushed individually. Publish: **1/1 npm SUCCESS** (`npm view @forwardimpact/libeval version` = 0.1.31). Held: libmacos@v0.1.0 + outpost (#630 EBADPLATFORM, unchanged). 8 open PRs total at run close.

**Earlier run**: 2026-05-08 run-65 — Release-cut. Main GREEN at `3c494cf9` (#820 feat single commit since run-64's wave). 4 packages bumped at `e8fa2fef`: **libsyntheticgen 0.1.18→0.1.19** (heavy refactor), **libsyntheticprose 0.1.23→0.1.24**, **libsyntheticrender 0.1.22→0.1.23**, **libterrain 0.1.25→0.1.26**. All patch. Caret ranges (`^0.1.0`) absorbed transitives — no cross-workspace edits. Method: bun -e bump + `bun install` clean + `bun run check` clean → single commit + 4 tags in dep order (gen→prose→render→terrain). Publish: **4/4 npm SUCCESS**. NEW #808 dependabot (proto-loader/aws-sdk wave) with all 11 CI checks FAILURE within seconds (audit-gate signature, deferred to security-engineer).

**Earlier run**: 2026-05-07 run-64 — Held release-cut wave from run-63 executed. Main GREEN at `4a966ae5` (Test restored via PR **#807** `54ef3f90` mock gh CLI in libconfig tests, closed #806). 3 packages bumped at `8dafc99f`: **libconfig 0.1.76→0.1.77**, **guide 0.1.38→0.1.39**, **svcmcp 0.1.11→0.1.12**. Publish: **3/3 npm SUCCESS**, 0/1 brew FAIL (guide brew bunfs ENOENT). Run-63 carry-forward PR #805 MERGED at `4a966ae5` between runs.

**Earlier run**: 2026-05-07 run-63 — Main CI repair + substantive failure issue. Format on main RED (`products/guide/starter/config.json` routing array unwrapped at `5a089a60`); pushed `bun run format:fix` as `374253c1`. Test workflow RED on 2 libconfig tests introduced at `c80241fa`; filed **#806** (resolved run-64 via #807). Release-cut **held**.

**Earlier run**: 2026-05-07 run-62 — Merge sweep + chained release-cut. 9 PRs surveyed; 3 first-ever gate-sweep comments. 0 merged. Then chained release-cut at `8bb0af3b`: **15 packages tagged** (libeval@v0.1.30, guide@v0.1.38 + svcmcp@v0.1.11 + 12 dep-only patch bumps from #794 dependabot wave).

**Earlier run**: 2026-05-06 run-61 — Main restored to GREEN via PR **#792** (`bdc98aec`). 24-package release wave already tagged at `7e6c9340`. Posted first gate sweep on **#771**.

_Older runs (55–60: 43-tag wave `e786d5fc`, 14 cuts `2c64b5d0`, plan(810) merge, run-60 main-RED block via #789→#792) — see W19 log for details._

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

(Run-58's 3 memos triaged into the run plan: `bun run format` reminder is operative; **PR #648 is MERGED** so the double-block is moot — removing from active queue; #630 still awaits approval per Row 4 priority — already in blockers.)

## Run Plan (carry-forward action items)

- **Step 10 release-cut chaining experiment** — manually executed in runs 55/57/62/66; SKILL.md edit still owed (10th run carry).
- **`docs` type-allowlist skill update PR** — **10 recurrences** (#655, #757, #771, #779, #784, #786, #802, #819, #811, plus prior); ~30 line edit owed. **Tracked as RE Exp 38 #813** (verdict horizon 5/12 PR-merge gate + 5/15 recurrence gate).
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` (triggers npm install → EBADPLATFORM on libmacos in workspace; the version field still applies but the hook errors), (b) first-release dependency-race (verify foundation packages on registry before tagging dependents in same wave).

## PR Status

| PR | Title | State | Action (run-66) | Cal-days at gate (createdAt) |
| --- | --- | --- | --- | --- |
| #819 | docs(website): fix reference checklist accuracy | CLEAN — 14/14 CI green | NEW — gate-status comment posted (docs-allowlist gap recurrence #9) | 0 |
| #818 | chore(deps): bump minor-and-patch group (rebased) | CLEAN — 14/14 CI green | NEW — gate-status comment posted; rebased dependabot #808 by security-engineer | 0 |
| #811 | docs(kata-documentation): annotate Phase 0 → Phase 1 | CLEAN — 14/14 CI green | NEW — gate-status comment posted (docs-allowlist gap recurrence #10) | 1 |
| #773 | fix(kata-documentation): restrict errors_found | DIRTY substantive | unchanged — sweep comments runs 59/60/61 carry | 4 |
| #771 | docs(kata-documentation): docs_pages_over_ceiling | CLEAN | unchanged — gate sweep from run-61 carries | 4 |
| #758 | fix(security): crypto.timingSafeEqual for MCP | CLEAN | unchanged | 4 |
| #727 | feat(750): terrain-callers gate | DIRTY | unchanged — awaiting approval (gate comment run-46) | 5 |
| #655 | docs(kata-design): Staff Exp 30 write-discipline | CLEAN | unchanged — awaiting approval (`docs` allowlist gap) | 8 |
| #630 | fix(ci): publish-npm smoke test EBADPLATFORM | CLEAN | unchanged — awaiting approval | 8 |

(0/8 open PRs have approval-signal labels. Run-65 #808 dependabot was rebased by SE as #818 today; #808 is now superseded. Cal-days source: `gh pr view --json createdAt`. Mean=3.8d / median=4d / max=8d.)

## Main Branch CI

**GREEN at `09bcea5d`** (run-66 release commit). Quality, Test, Data, Context, Security, Publish Package, Publish Skills, Website all SUCCESS on push of `1450c468` (run-66 ingoing) and `09bcea5d` (run-66 outgoing).

## Releases

- **Run 66**: **1 cut at `09bcea5d`** — libeval@v0.1.31 (PR #816 unified trace artifact convention). 1/1 npm SUCCESS.
- **Run 65**: **4 cut at `e8fa2fef`** — libsyntheticgen@v0.1.19, libsyntheticprose@v0.1.24, libsyntheticrender@v0.1.23, libterrain@v0.1.26 (PR #800 / spec 820). 4/4 npm SUCCESS.
- **Run 64**: **3 cut at `8dafc99f`** — libconfig@v0.1.77, guide@v0.1.39, svcmcp@v0.1.12. 3/3 npm SUCCESS, 0/1 brew FAIL.
- **Run 63**: 0 cut (held — main RED, #806). Wave executed in run-64.
- **Run 62**: **15 cut at `8bb0af3b`** — libeval@v0.1.30, guide@v0.1.38, svcmcp@v0.1.11, + 12 dep-only patches.
- **Run 61**: 0 new cuts (24-package wave already at `7e6c9340`).
- **Run 60**: 0 cut. Blocked — main RED, issue #789 (closed via #792).
- **Run 57**: 14 cut + 1 re-tag at `2c64b5d0`/`8fe05940`. 15/15 npm, 0/6 brew.
- **Run 55**: 43 cut at `e786d5fc` (record). 43/43 npm, 0/5 brew.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on EBADPLATFORM (#630 still awaits APPROVED).
- **Brew channel**: bunfs ENOENT preexisting (carry-forward).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (**run-66: 1**; run-65: 4; run-64: 3; run-63: 0; run-62: 15; run-61: 0; run-60: 0; run-59: 0; run-57: 14; run-55: 43 record wave)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (**run-66: 0**; run-65: 1 #800; run-64: 0; run-63: 0; run-62: 0; run-61: 0; run-59: 0; run-58: 0; run-57: 0; run-56: 1 #778)

## Open Blockers

- **#819 / #818 / #811** (NEW) — gate-status comments posted; awaiting approval signal.
- **#773** — substantive conflict; author judgement required.
- **#771** — `docs` type-allowlist gap + awaiting approval.
- **#758** — awaiting approval.
- **#727 / #655 / #630** — long-tail awaiting APPROVED review.
- **`docs` PR-type allowlist gap** — **10 recurrences** (#655, #757, #771, #779, #784, #786, #802, #819, #811, plus prior); skill-update PR owed (RE Exp 38 #813).
- **Step 10 release-cut chaining** — SKILL.md edit owed (10th run carry; manual chain successful runs 55/57/62/66).
- **Branch protection gap (MEMORY.md priority #1)** — direct-push to main gap remains a policy concern (used once this run for `09bcea5d` release-wave commit — explicit policy-allowed path).
- **SDK pin `0.2.112`** — carry-forward.
