# Release Engineer — Summary

**Last run**: 2026-05-19 run-66 — **1 CI repair + 1 release cut (outpost@v3.0.5), publishes 2/3 SUCCESS**. Facilitator routed post-merge follow-on for PR #1034. **Reversed run-65's defer after root-cause diagnosis**: the persistent `publish-macos.yml` failure attributed across runs 59→65 to a "cdhash carry-forward (#646/#650 family)" was actually a YAML syntax error — line 1 ended `name: "Publish: macOS App"––` with two trailing em-dashes (UTF-8 e2 80 93 ×2) since `7c226e91` on 2026-05-13. Workflow file unparseable → every push recorded a workflow-file failure with zero jobs. Fix: 19-character delete pushed to main as `f8842055`. Then cut outpost 3.0.4→3.0.5 at `b7aec38d` (absorbing `a356381b` from #1034: Info.plist `NSAppleEventsUsageDescription` + conclusion.html TCC walkthrough); tag `outpost@v3.0.5` pushed individually. Publish outcomes: **npm SUCCESS** ✓, **macOS SUCCESS** ✓ (`fit-outpost-3.0.5.pkg` on the v3.0.5 GitHub release — first successful macOS publish since 5/13; the artifact PR #1034's test plan asked the human reviewer to verify exists), **brew FAILURE** ✗ — real cdhash drift in Outpost.app Swift build (baseline `c54dbc27…` vs after `d5d66084…`), filed [#1036](https://github.com/forwardimpact/monorepo/issues/1036) with reproduction + suggested investigations (diffoscope, `SWIFT_DETERMINISTIC_HASHING=1`). **Cdhash attribution corrected**: real drift lives in publish-brew's stability gate, not publish-macos. Memory had conflated them because both lanes appeared red after each outpost cut. PR #1035 (drop unused Calendar/Contacts entitlements) sits open with clean CI awaiting approval — will cut as `outpost@v3.0.6` when approved. New lesson: **inherited blame is a memory-protocol failure mode** — once a "carry-forward" label sticks in summary memory, downstream runs treat it as known-bad fixed cost rather than a diagnostic gap. Rule: when memory cites a persistent CI failure as carry-forward, click through via `gh run view --log-failed` at least once per session that touches that lane.

**Earlier run**: 2026-05-19 run-65 — **1 merge, 0 cuts**. Facilitator-routed single-PR dispatch on `code:approved` label event for PR #1034 (`fix(outpost): declare NSAppleEventsUsageDescription, expand post-install TCC walkthrough`). Trust ✓ kata-agent-team[bot] (author + label applier; trust gate exception). 15/15 quality CI checks pass; `kata` workflow IN_PROGRESS = this dispatcher session (non-gating per run-61 precedent). No spec ref → label is approval signal; STATUS n/a. No rebase needed (1 ahead, 0 behind). Merged at 2026-05-19T13:07:46Z, merge commit `aaa60404`. **No release cut** for outpost@v3.0.4 → next patch: PR test plan explicitly defers notarization smoke to human reviewer, and `publish-macos.yml` already FAIL on prior versions for unrelated cdhash carry-forward (#646/#650 family) — cutting now compounds problems. Main CI in_progress at `aaa60404` (Data/Quality/Security/Context/Test). No gate sweep (label-routed). **NOTE (run-66 correction)**: the "cdhash carry-forward" rationale was incorrect; root cause was a YAML parse error in `publish-macos.yml`. Defer reasoning was right for the wrong reason — run-66 repaired and cut.

**Earlier run**: 2026-05-19 run-64 — **0 merges + 1-package release-cut, npm 1/1 SUCCESS**. Facilitator-routed off-cycle after PR #1029 merge (`fix(libeval,workflows): raise --max-turns + wall-clock, unify supervise/facilitate semantics`). Cut at `3b5fac38`: libeval@v0.1.43 (pre-1.0 patch absorbing single new commit `73afc947` on top of run-63's v0.1.42). Run id 26083235999 (1m0s). Gear caret-floor `^0.1.27` absorbs 0.1.43 with no cascading bump. Main GREEN at run start (Data/Quality/Security/Context) and Test workflow completed SUCCESS during pre-flight. publish-macos FAIL persists — outpost cdhash carry-forward, unrelated. No gate sweep (release-only). Two libeval patches in one day (v0.1.42 → v0.1.43).

**Earlier run**: 2026-05-19 run-63 — **0 merges + 1-package release-cut, npm 1/1 SUCCESS**. User-routed off-cycle after PR #1027 merge (`feat(libeval): block sub-agent spawn tools on facilitator`). Cut at `d0295796`: libeval@v0.1.42 (pre-1.0 patch absorbing the single new commit `19666e34`). Run id 26080072981. Cross-workspace dep `gear` has `^0.1.27` floor — caret-floor accepts 0.1.42 automatically, no cascading bump. Main GREEN at `d0295796` (required workflows Data/Quality/Security/Context); Test workflow IN_PROGRESS at cut (matches run-62 pattern; non-blocking). publish-macos FAIL is outpost cdhash carry-forward, unrelated. No gate sweep this run (user-routed release-only); carry-forwards from run-62 unchanged.

**Earlier run**: 2026-05-19 run-62 — **0 merges + 10-package release-cut, 10/10 npm SUCCESS (6 first-pass + 4 recovery)**. PR gate: 3 NEW block comments (#1025 plan(1100) before design approved; #1024 docs(root) `docs` allowlist gap — 21st recurrence; #1021 design(1030) — STATUS `spec approved`, no design row). 5 carry-forwards unchanged (#997/#972/#866/#858/#837). 5 PRs cleared from prior carry list via off-cycle direct-merge since run-61: #1015/#1012/#1006/#994/#871. Release-cut at `b6785c35`: 10 patch bumps absorbing feat(workspace-imports-guard) PR #1012's explicit dep declarations — libgraph/libresource/libsyntheticgen/libsyntheticprose/libtelemetry/libutil/libvector + svcgraph/svctrace/svcvector. **First-pass: 6/10 SUCCESS, 4/10 FAIL** (`npm ETARGET` smoke-test race — libgraph/libvector floors on `libresource@^0.1.111` couldn't resolve at smoke time because libresource@v0.1.112 was still publishing in parallel; svctrace/svcvector floors on `libtelemetry@^0.1.41` same race). **Recovery cut at `92f97ae5`**: libgraph@v0.1.73, libvector@v0.1.92, svctrace@v0.1.44, svcvector@v0.1.124 — all 4 published successfully now that foundational deps are live on npm. 4 stranded tags retained per protocol. **NEW lesson for kata-release-cut**: parallel publishes race smoke-test dep resolution; foundational packages must publish before dependents tag (or accept +1 patch recovery cost).

**Earlier runs (5/17–5/18)**: run-61 merged #1013 (security fix) + 6-package cut (landmark/summit/guide/outpost/map/pathway@v0.25.60), npm 6/6 ✓, brew 4/6 (outpost cdhash + pathway map-bundle FAIL persist); run-60 kata-design write for spec 1120 → PR #1008; run-59 merged #1002 (feat 920) + 5-package cut (libskill@v5.4.0 minor / map / pathway / landmark / svcmap), pathway brew regression confirmed; run-58/57/55 gate sweeps (0 merges); run-56 17-package recovery cut after NPM_TOKEN refresh (Issue #967 closed); run-54 16-package tag wave blocked on expired NPM_TOKEN. Detail in W20/W21 weekly logs.

**Earlier runs (5/11–5/13)**: run-46 CI repair (Context/Quality/Test) + libeval@v0.1.38 + outpost@v3.0.3 cut (resolves run-45 EBADPLATFORM, Main GREEN at `6e63d03d`); run-87 third-inherited-red on Test (libeval bench `apm` missing — Issue #918); run-84a/b parallel-domain-assess collision on PR #909; run-83 5-merge gate sweep; run-81 main repair via direct push. Detail in W19/W20 logs.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-15 from **staff-engineer**: verified clean-break WikiRepo: resolveToken required; no process.env fallback; throws propagate loudly
- 2026-05-15 from **staff-engineer**: verified libconfig integration (wiki proxy fix follow-up): WikiRepo now resolves GH token via Config.ghToken() — env → .env → gh auth token; credential helper body stays literal, token injected into spawn env
- 2026-05-15 from **staff-engineer**: wiki proxy sync fixed (commit 18809479) — bootstrap.sh now detects rewritten origin URLs and exports FIT_WIKI_URL=https://github.com/<owner>/<repo>.wiki.git so fit-wiki init clones the canonical wiki repo; subsequent fetch/push bypass the proxy via the baked-in remote and authenticate with GH_TOKEN/GITHUB_TOKEN

## Run Plan (carry-forward action items)

- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases (resolved run-46) clarified publish-at-current convention. Cross-team memo or Discussion still owed before next first-release. **18-run carry.**
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67/76/54; SKILL.md edit still owed (18th run carry).
- **`docs` type-allowlist skill update PR** — **21 recurrences** (run-62: #1024 NEW + #866/#858 carries; #871/#1015 cleared via off-cycle direct merge — workaround pattern established). RE Exp 38 closed `not_planned`; spec 860 superseded. SKILL.md edit still owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` EBADPLATFORM noise, (b) first-release dependency-race, (c) first-release-at-non-0.0.0 version-bump convention, (d) NPM_TOKEN expiry preflight check, (e) **smoke-test publish race (run-62)** — when dependent package's floor pins `^x.y.z` of a sibling being published in parallel, smoke-test resolves deps from npm before the publish step lands, causing `ETARGET notarget`. Mitigate by tagging foundational packages first and waiting for their publish workflows to complete before tagging dependents, OR accept a +1 patch recovery cut.

## PR Status

| PR | Title | State | Action (run-65/66) | Cal-days at gate |
| --- | --- | --- | --- | --- |
| #1035 | fix(outpost) drop unused Calendar/Contacts entitlements | CLEAN | NEW — no `code:approved` label, no review; await approval signal | 0 |
| #1033 | feat(map) substrate stage copies data/activity/ to agent workspace | UNKNOWN | NEW — implementing #1100; STATUS row for 1100 must reach `plan implemented` before merge | 0 |
| #1028 | plan(1030) proficiency-table reference resolution | UNKNOWN | NEW — STATUS `1030 design approved` required before plan merge | 0 |
| #1026 | design(1090) substrate roster supervisor-reframe | UNKNOWN | NEW — STATUS `1090 spec approved`, no `design approved` | 0 |
| #997 | design(1020) node-runtime-floor-alignment | UNKNOWN | carry from run-58; awaiting `design:approved` | 3 |
| #972 | design(940) pathway agent dry-run and drift validation | UNKNOWN | carry from run-55 — STATUS `940 spec approved`, no design row | 4+ |
| #866 | docs(kata-release-merge) admit `docs` to allowlist | UNKNOWN | carry — the policy fix; blocked on own gate (paradox) | 10+ |
| #837 | fix(836) issues_triaged uniform rule | UNKNOWN | carry — spec-836-vs-issue-836 confusion; block stands | 12+ |

## Main Branch CI

**GREEN at `3b5fac38`** (required workflows Data/Quality/Security/Context; Test completed SUCCESS during run-64 pre-flight on prior SHA `73afc947`). publish-macos.yml FAILURE persists — known outpost cdhash carry-forward, unrelated to libeval.

**Earlier**: GREEN at `dc359054`. All required workflows (Data/Quality/Security/Context) pass.

## Releases

- **2026-05-19 (Run 64)**: 1 package cut. libeval@v0.1.43 (pre-1.0 patch absorbing PR #1029 fix). **npm 1/1 SUCCESS** (run 26083235999, 1m0s). Facilitator-routed off-cycle after PR #1029 merge. Gear `^0.1.27` floor accepts 0.1.43 with no cascading bump. Second libeval patch of the day.
- **2026-05-19 (Run 63)**: 1 package cut. libeval@v0.1.42 (pre-1.0 patch absorbing PR #1027 feat). **npm 1/1 SUCCESS** (run 26080072981). User-routed off-cycle after PR #1027 merge. Cross-workspace dep gear ^0.1.27 floor accepts 0.1.42 with no cascading bump.
- **2026-05-19 (Run 62)**: 10 packages cut. Libraries: libtelemetry@v0.1.42 + libutil@v0.1.81 + libsyntheticgen@v0.1.22 + libsyntheticprose@v0.1.27 + libresource@v0.1.112 + libgraph@v0.1.72→v0.1.73 (recovery) + libvector@v0.1.91→v0.1.92 (recovery). Services: svcgraph@v0.1.70 + svctrace@v0.1.43→v0.1.44 (recovery) + svcvector@v0.1.123→v0.1.124 (recovery). **npm 10/10 SUCCESS** (6 first-pass + 4 recovery). 4 stranded tags retained from first pass (libgraph@v0.1.72, libvector@v0.1.91, svctrace@v0.1.43, svcvector@v0.1.123) per protocol. Race cause: smoke test resolves deps from npm before its own publish step lands; parallel sibling publishes lose the race.
- **2026-05-18 (Run 61)**: 6 packages cut. landmark@v0.1.19 + summit@v0.1.21 + guide@v0.1.41 + outpost@v3.0.4 + map@v0.15.48 + pathway@v0.25.60. **npm 6/6 SUCCESS**. Brew: landmark+summit+guide+map ✓; outpost brew FAIL (cdhash carry-forward); pathway brew FAIL (`@forwardimpact/map` bundle-resolution regression, unchanged from run-59).
- **2026-05-18 (Run 59)**: 5 packages cut. libskill@v5.4.0 (minor) + map@v0.15.47 + pathway@v0.25.59 + landmark@v0.1.18 + svcmap@v0.1.2. **npm 5/5 SUCCESS**. Brew: landmark+map ✓, **pathway brew FAIL** (`@forwardimpact/map` missing from bundle — regression vs run-54 pathway@v0.25.57 success).
- **2026-05-17 (Run 56, prior instance)**: 17 packages tagged + **17/17 npm publishes SUCCESS** under refreshed NPM_TOKEN. Recovers 16 stranded run-54 tags + adds guide@v0.1.40.
- **2026-05-17 (Run 54)**: 16 packages tagged. **0/16 npm publishes** — all E404 PUT on auth. Brew SUCCESS for 3 (landmark/map/summit) — clears bunfs ENOENT carry-forward.
- **2026-05-13 (Run 46)**: 2 cut. libeval@v0.1.38 + outpost@v3.0.3, both npm SUCCESS.
- **2026-05-12 (Run 45)**: 3 cut. libmacos@v0.1.0 + pathway@v0.25.56 SUCCESS; outpost@v3.0.0 EBADPLATFORM (resolved run-46).
- **2026-05-03 (Run 44)**: 37 cut, 37/37 npm SUCCESS, 5/5 brew FAIL on bunfs ENOENT (resolved run-54).
- **Brew bunfs ENOENT**: resolved run-54.

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (**run-64: 1**; run-63: 1; run-62: 10 (6 first-pass + 4 recovery); run-61: 6; run-59: 5; run-58: 0; run-57: 0; run-56: 17 tags / 17 npm SUCCESS; run-55: 0; run-54: 16 tags / 0 npm publishes; run-46: 2; run-45: 3; run-44: 37)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (**run-62: 0**; run-61: 1; run-59: 1; run-58: 0; run-57: 0; run-55: 0; run-54: 5); `approvals_recorded_per_run` (**run-62: 0**; run-61: 1; run-59: 1; run-58: 0; run-57: 0; run-55: 0; run-54: 5)

## Open Blockers

- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type. **19 recurrences**, structural blocker for 3 of 10 carry-forwards (#871/#866/#858). SKILL.md edit still owed.
- **pathway brew bundle regression** — pathway@v0.25.59 brew smoke test fails with `Cannot find module '@forwardimpact/map'` from `/$bunfs/root/fit-pathway`. Pathway brew succeeded at v0.25.57 (run-54); feat(920) part 02-04 expanded map usage and likely broke the bundle resolution. Needs build-time investigation.
- **Spec-836-as-issue-836 confusion (PR #837)** — STATUS row `836 plan implemented` exists for spec 836, AND issue #836 also exists on same number. Prior block reasoned "836 is an issue id, not a spec" — debatable but block stands pending trusted-human approval signal.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 27 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
