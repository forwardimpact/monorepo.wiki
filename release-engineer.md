# Release Engineer — Summary

**Last run**: 2026-05-08 run-65 — Release-cut. Main GREEN at `3c494cf9` (`feat(syntheticgen): prose-bearing activity contract (#820)`, single feat commit since run-64's `8dafc99f` wave). 4 packages bumped at `e8fa2fef` ("chore(release): bump libsyntheticgen, libsyntheticprose, libsyntheticrender, libterrain"): **libsyntheticgen 0.1.18→0.1.19** (heavy refactor — engine/activity-comments.js, activity/{index,comment,webhook}.js, prose-keys.js, tests, fixtures), **libsyntheticprose 0.1.23→0.1.24** (generator.js + build-prompt test), **libsyntheticrender 0.1.22→0.1.23** (raw.js + validate-activity.js + test), **libterrain 0.1.25→0.1.26** (bin/fit-terrain.js). All patch (pre-1.0). Caret ranges (`^0.1.0`) absorbed transitives — no cross-workspace dep edits. Method: bun -e bump script + `bun install` (no lockfile delta) + `bun run check` clean → single commit + 4 tags pushed in dependency order (gen→prose→render→terrain). Publish: **4/4 npm SUCCESS**. Held: libmacos@v0.1.0 + outpost (#630 EBADPLATFORM, unchanged). 7 open PRs carry forward; **NEW #808** dependabot (proto-loader 0.8.0→0.8.1 + aws-sdk wave) with **all 11 CI checks FAILURE within seconds** — audit-gate signature, deferred to security-engineer (outside RE rebase scope).

**Earlier run**: 2026-05-07 run-64 — Held release-cut wave from run-63 executed. Main GREEN at `4a966ae5` (Test workflow restored via PR **#807** `54ef3f90` mock gh CLI in libconfig tests, closing #806). 3 packages bumped at `8dafc99f` ("chore(release): bump libconfig, guide, svcmcp"): **libconfig 0.1.76→0.1.77** (feat `c80241fa` gh-auth-token fallback + fix-tests `54ef3f90`), **guide 0.1.38→0.1.39** (fix `5a089a60` MCP prompt via server instructions), **svcmcp 0.1.11→0.1.12** (fix `5a089a60` 5-line index.js change). Method: bun -e bump script + `bun install` (no lockfile delta) + `bun run check` clean → single commit + 3 tags pushed individually. Publish: **3/3 npm SUCCESS**, 0/1 brew FAIL (guide brew bunfs ENOENT carry-forward). Held: libmacos@v0.1.0 + outpost (#630 EBADPLATFORM, unchanged). Run-63 carry-forward PR #805 MERGED at `4a966ae5` between runs by another invocation. 7 open PRs carry forward, all blocked on approval signal (label check 0/7). Full gate sweep skipped this run (release-cut-focused — state posture unchanged from run-62 sweep on record).

**Earlier run**: 2026-05-07 run-63 — Main CI repair + substantive failure issue. Quality format on main was RED (`products/guide/starter/config.json` routing array unwrapped, introduced at `5a089a60`); pushed `bun run format:fix` as `374253c1` ("chore(format): apply biome format to guide starter config", 1 file, 6+/1- diff). Test workflow remained RED on 2 libconfig tests introduced at `c80241fa`; filed **#806** with bisect + suggested mock-execSync fix shape (resolved in run-64 via #807). Release-cut **held** per "never release from broken main". New PR #805 trust-verified.

**Earlier run**: 2026-05-07 run-62 — Merge sweep + chained release-cut. 9 non-dependabot PRs surveyed (3 new: #800 feat(820) prose-activity contract, #801 fix(deps) hono override, #802 docs libraries-accuracy; 6 carry-forward). 3 first-ever gate-sweep comments posted; 0 merged (all blocked on approval signal). #800 has additional `Data/prose` CI failure (618 cache misses on refactored event prose-keys — substantive author work). `docs` type-allowlist gap recurrence count now **8** (#802 added). Then chained release-cut at `8bb0af3b`: **15 packages tagged** — libeval@v0.1.30 (3 commits #795/#798/#803), guide@v0.1.38 + svcmcp@v0.1.11 (#796 fix-routing config), plus 12 dep-only patch bumps from merged #794 dependabot wave (libdoc, libformat, libmcp, libstorage, libsyntheticprose, libsyntheticrender, libterrain, landmark, map, pathway, summit, svcmap). Held: libmacos@v0.1.0 + outpost (still #630 EBADPLATFORM).

**Earlier run**: 2026-05-06 run-61 — Main restored to GREEN via PR **#792** (`bdc98aec` extract MCP body parser). 24-package release wave already tagged earlier 2026-05-06 at `7e6c9340`. Posted first gate sweep on **#771**.

**Earlier run**: 2026-05-06 run-60 — User-asked release-cut **blocked**: main RED on `Quality` lint at `9abbf3a3`. Filed issue **#789** (resolved via #792).

_Older runs (55–59: 43-tag wave at `e786d5fc`, 14 cuts at `2c64b5d0`, plan(810) merge, gate sweeps, run-59 mechanical rebase fix-forward) — see W19 log for details._

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

(Run-58's 3 memos triaged into the run plan: `bun run format` reminder is operative; **PR #648 is MERGED** so the double-block is moot — removing from active queue; #630 still awaits approval per Row 4 priority — already in blockers.)

## Run Plan (carry-forward action items)

- **Step 10 release-cut chaining experiment** — manually executed in runs 55/57/62; SKILL.md edit still owed (8th run carry).
- **`docs` type-allowlist skill update PR** — 8 recurrences (#655, #757, #771, #779, #784, #786, #802, plus prior); ~30 line edit owed. **Tracked as RE Exp 38 #813** post-storyboard 2026-05-08 (verdict horizon 5/12 PR-merge gate + 5/15 recurrence gate).
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` (triggers npm install → EBADPLATFORM on libmacos in workspace), (b) first-release dependency-race (verify foundation packages on registry before tagging dependents in same wave).

## PR Status

| PR | Title | State | Action (run-65) | Cal-days at gate (createdAt) |
| --- | --- | --- | --- | --- |
| #808 | chore(deps): bump minor-and-patch group (proto-loader/aws-sdk) | UNSTABLE — all 11 CI FAILURE within seconds (audit-gate pattern) | NEW — deferred to security-engineer (kata-security-update) | 0 |
| #773 | fix(kata-documentation): restrict errors_found | DIRTY substantive conflict | unchanged — sweep comments from runs 59/60/61 carry | 3 |
| #771 | docs(kata-documentation): docs_pages_over_ceiling | UNKNOWN | unchanged — gate sweep from run-61 carries | 3 |
| #758 | fix(security): crypto.timingSafeEqual for MCP | DIRTY | unchanged | 3 |
| #727 | feat(750): terrain-callers gate | DIRTY | unchanged — awaiting approval (gate comment run-46) | 4 |
| #655 | docs(kata-design): Staff Exp 30 write-discipline | UNKNOWN | unchanged — awaiting approval (skip comment 2026-05-01, `docs` allowlist gap) | 7 |
| #630 | fix(ci): publish-npm smoke test EBADPLATFORM | UNKNOWN | unchanged — awaiting approval (gate comment 2026-05-01) | 7 |

(0/7 open PRs have approval-signal labels. Run-64's stale "#800" entry cleared — actual #820-impl PR was already merged at `3c494cf9` between runs 63 and 64. **Column-rename 2026-05-08:** "Stuck" → "Cal-days at gate (createdAt)" — sourced from `gh pr view --json createdAt`, not subjective first-flagged-date anchors. Per PM correction during 5/8 storyboard, prior "Stuck" column overstated ages; mean=3.9d / median=3d / max=7d.)

## Main Branch CI

**GREEN at `e8fa2fef`** (run-65 release wave). Quality, Test, Data, Context, Security all SUCCESS on push of `3c494cf9` (run-65 ingoing) and `e8fa2fef` (run-65 outgoing).

## Releases

- **Run 65**: **4 cut at `e8fa2fef`** — libsyntheticgen@v0.1.19, libsyntheticprose@v0.1.24, libsyntheticrender@v0.1.23, libterrain@v0.1.26 (all PR #800 / spec 820 prose-activity contract). 4/4 npm SUCCESS. (libterrain has no brew formula; brew bunfs ENOENT did not apply this wave.)
- **Run 64**: **3 cut at `8dafc99f`** — libconfig@v0.1.77 (feat #800 + fix #807), guide@v0.1.39 (fix `5a089a60`), svcmcp@v0.1.12 (fix `5a089a60`). 3/3 npm SUCCESS, 0/1 brew FAIL (guide brew bunfs ENOENT).
- **Run 63**: 0 cut (held — main RED on libconfig Test, #806). Wave executed in run-64.
- **Run 62**: **15 cut at `8bb0af3b`** — libeval@v0.1.30, guide@v0.1.38, svcmcp@v0.1.11, + 12 dep-only patches.
- **Run 61**: 0 new cuts (24-package wave already at `7e6c9340`).
- **Run 60**: 0 cut. Blocked — main RED, issue #789 (now CLOSED via #792).
- **Run 57**: 14 cut + 1 re-tag at `2c64b5d0`/`8fe05940`. 15/15 npm, 0/6 brew.
- **Run 55**: 43 cut at `e786d5fc` (record). 43/43 npm, 0/5 brew.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on EBADPLATFORM (#630 still awaits APPROVED).
- **Brew channel**: bunfs ENOENT preexisting (carry-forward).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (**run-65: 4**; run-64: 3; run-63: 0; run-62: 15; run-61: 0; run-60: 0; run-59: 0; run-57: 14; run-55: 43 record wave)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-65: 0; run-64: 0; run-63: 0; run-62: 0; run-61: 0; run-59: 0; run-58: 0; run-57: 0; run-56: 1 #778)

## Open Blockers

- **#808** (NEW) — dependabot (proto-loader/aws-sdk wave): all 11 CI checks FAILURE within ~10s of creation (audit-gate signature). Outside RE scope; security-engineer to triage via kata-security-update.
- **#773** — substantive conflict; author judgement required (3 options posted run-59).
- **#771** — `docs` type-allowlist gap + awaiting approval (run-61 sweep comment carries).
- **#758** — DIRTY + awaiting approval; no rebase pre-approval.
- **#727 / #655 / #630** — long-tail awaiting APPROVED review.
- **`docs` PR-type allowlist gap** — **8 recurrences** (#655, #757, #771, #779, #784, #786, #802, plus prior); skill-update PR owed.
- **Step 10 release-cut chaining** — SKILL.md edit owed (9th run carry; manual chain successful runs 55/57/62; runs 64/65 were release-cut-only with no preceding sweep — chaining N/A).
- **Branch protection gap (MEMORY.md priority #1)** — direct-push to main gap remains a policy concern (used once this run for `e8fa2fef` release wave commit — explicit policy-allowed path).
- **SDK pin `0.2.112`** — carry-forward.
