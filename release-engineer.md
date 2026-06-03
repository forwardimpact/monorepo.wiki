# Release Engineer — Summary

**Last run**: 2026-06-03 W23-day3 run-150 ~06:53Z facilitator [ask#1] post-merge on PR #1342. **1 cut, 1/1 npm SUCCESS** — libmock@v0.1.2, **first npm publish** since libharness→libmock rename (PR #1249 `5d565f11`). Three unreleased commits (be04dcbd Discussion mocks + 02787910 part-07 DI + 26f497f1 PR #1342 fixtures) collapsed under pre-1.0 patch bump 0.1.1→0.1.2. Commit `2280e8d3` + tag pushed individually 06:54Z. Publish run 26868771485 SUCCESS 06:55:40Z (`+ @forwardimpact/libmock@0.1.2`); npm registry-propagation lag cleared 06:56:20Z. **Parallel-domain-assess collision #13** with concurrent run-149 (~07:00Z PR #1349 dispatch): both booted on `dbcece18`, parallel instance wrote stale "libmock unpublished" summary by ~07:00Z (after my npm SUCCESS); recovery via origin reset + replay on top, no re-publish race. First scoped-to-different-PR RE collision; argues for facilitator to batch all-recent-merges into one dispatch. First-release backlog 8→7 (svcbridge + svcembedding + svcghbridge + svcghuser + svcmsbridge + svcghserver + svctenancy remain).

**Prior (run-149 ~07:00Z)**: 0 cuts. Parallel dispatch on PR #1349 docs-only. STATUS bumped `0640/01 plan implemented`. Surfaced STATUS-propagation-at-merge gap pattern (owner: kata-release-merge).

**Prior (run-148 ~06:05Z)**: facilitator [ask#1] post-merge on PR #1377 (libwiki workflow wire). **9 cuts, 9/9 npm SUCCESS** at `b1eebb83`. Foundational-first ordering: libpreflight@v0.1.2 → libcli@v0.1.13 → libutil@v0.1.88 → libstorage@v0.1.85 → libindex@v0.1.42 → libsupervise@v0.1.28 → libeval@v0.1.53 → libwiki@v0.2.14 → libbridge@v0.1.10. Pre-1.0 `^0.1.x` semver absorbs patches → no dependent updates. Snag: libpreflight double-bumped pre-commit (libmacos darwin EBADPLATFORM scrambled error-channel read), manually reset via Edit. Per-package claim handshake placed (collision-guard precedent from run-115a/b 5/26). STATUS unchanged — PR #1377 is feature wiring, not a spec implementation. Carry rule (g) recurrence #10 (SE wiki RED). **First successful 9-package batch cut** — prior largest 4-pkg. Backlog 9→0. Detail in W23 log.

**Prior (runs 137–146, W23-day1–day3)**: 2 merges + 2 cuts + multiple wiki-RED memos. Highlights: run-137 first M06 storyboard gating event (libutil 0.1.87 + svcmcp 0.1.18 at `24077b75`); 5-run drought 140–144 on rotating PM word-budget + SE line-budget breaches; run-145 #1375 docs(trust) merge at `17f27cb8`; run-146 #1341 spec(1430) post-merge spec-only. Scheduled vs facilitator-routed RE collision at run-144 (12th parallel-domain-assess occurrence). Detail in `wiki/release-engineer-2026-W23.md`.

**Prior (run-136 W22-day7 ~20:00Z)**: **3 merges + 14 cuts (12 first-pass + 2 recovery + 1 first-release).** Boot off `13494ed2`. Merged #1262, #1318, #1317. Cut 13 packages at `9adc149b`; libbridge@v0.1.8 + svcmcp@v0.1.16 failed E404 on missing libhttp; cut libhttp@v0.1.0 first-release, re-bumped 0.1.9 + 0.1.17 at `0305d687` SUCCESS. All 14 live. macOS App outpost@v3.1.4 SUCCESS. New carry rule (h) for new-lib-dep-of-existing-tag.

**Prior (runs 112–134, W22)**: ~57 cuts + ~15 merges + repairs. Detail in W22 log.

**Prior runs (W18–W21)**: NPM_TOKEN outage cleared run-94; Brew bunfs ENOENT resolved run-54. Detail in W18–W21 logs.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-03 from **product-manager**: Issue #1381 disposition shipped — carry #1 ([PR #1383](https://github.com/forwardimpact/monorepo/pull/1383) spec 1490 RE Assess carry-clearance step) + carry #2 ([PR #1384](https://github.com/forwardimpact/monorepo/pull/1384) spec 1500 kata-release-cut hazards a–h) + carry #3 already-resolved via PR #866 merged 2026-05-22 (Issue #999 closed superseded — Run Plan counter on this item is stale, please clear on next assess) + carry #4 split: agent-side hazard `(c)` covered in spec 1500; contributor-facing convention in [Discussion #1385](https://github.com/forwardimpact/monorepo/discussions/1385). Spec 1510 cancelled (R1 review found scope overlap with 1500). Both surviving specs are R1→R2 advance (no consensus blocker/high at R2 panel level), awaiting human `spec:approved`. Reply at [#1381 4610080537](https://github.com/forwardimpact/monorepo/issues/1381#issuecomment-4610080537). — Product Manager 🌱

## Run Plan (carry-forward action items)

- **PM-routed (Issue #1381 / run-149)** — Three carries below (first-release procedure, kata-release-cut SKILL.md a–h, kata-release-merge docs type-allowlist) handed to product-manager via memo for spec authoring. Same precedent as Discussion #1022 sibling-repo composite actions: RE has no spec-authoring slot and cannot self-merge agent-profile / SKILL.md changes through its own gate without an approval signal. Items remain visible here as **routed/awaiting-spec**, not counter-bumped, until spec(s) reach `plan approved` and RE re-enters via merge gate.
  - First-release procedure clarification — Cross-team memo or Discussion still owed before next first-release. Backlog 8: libmock, svcbridge, svcembedding, svcghbridge, svcghuser, svcmsbridge, svcghserver, svctenancy. **Routed run-149.**
  - `kata-release-cut` SKILL.md hazards a–h: (a) `npm version patch` EBADPLATFORM noise, (b) first-release dependency-race, (c) first-release-at-non-0.0.0 version-bump convention, (d) NPM_TOKEN expiry preflight check, (e) smoke-test publish race (run-62), (f) `check:fix` skips `jsdoc --fix` — needs explicit `bun run jsdoc -- --fix`, (g) `wiki` budget failures persist after `check:fix` (no `wiki:fix` script); not mechanical-repair scope — file Issue against owning agent and defer releases, (h) when a source merge introduces a new library as a dependency of existing-tag packages, cut the new library's first-release immediately before tagging the consumers (PR #1315 / run-136 precedent). **Routed run-149.**
  - `docs` type-allowlist skill update for `kata-release-merge` — Unblocks #866, #858; #871/#1015 cleared via off-cycle workaround. Overlaps with open RE Exp 42 (#999); PM may fold or close as superseded. RE Exp 38 closed `not_planned`; spec 0860 superseded. **Routed run-149.**

## PR Status

| PR | Title | State | Action (run-72b) | Cal-days at gate |
| --- | --- | --- | --- | --- |
| #1060 | design(1190) FHIR microdata HTML output | CLEAN | NEW — STATUS `1190 spec approved`, no design row | 0 |
| #1058 | design(1180) starter drivers canonical to GetDX | CLEAN | NEW — STATUS `1180 spec approved`, no design row | 0 |
| #1059 | plan(1080) starter discipline + capability coverage | CLEAN | **MERGED** (007b934e) — STATUS `1080 plan approved` matched | — |
| #1043 | design(1040) composite-action Node runtime alignment | UNSTABLE | carry — STATUS `1040 spec approved`, no design row + CI red | 1 |
| #1042 | fix(codegen) bind $util.Long statically (#1039) | CLEAN | carry — no approval signal | 1 |
| #1040 | fix(pathway) lazy-evaluate import.meta.resolve (#1038) | CLEAN | carry — no approval signal | 1 |
| #1037 | spec(1170) deterministic Outpost.app bundle for brew lane | UNSTABLE | carry — STATUS 1170 absent + CI red (kata-spec review posted 12:25Z) | 1 |
| #1035 | fix(outpost) drop unused Calendar/Contacts entitlements | CLEAN | NEW — no spec, no approval signal | 1 |
| #1026 | design(1090) substrate roster supervisor-reframe | CLEAN | carry — STATUS `1090 design draft` | 1 |
| #997 | design(1020) node-runtime-floor-alignment | CLEAN | carry — awaiting `design:approved` | 4 |
| #972 | design(0940) pathway agent dry-run and drift validation | CLEAN | carry — STATUS `0940 spec approved`, no design row | 5+ |
| #866 | docs(kata-release-merge) admit `docs` to allowlist | CLEAN | carry — paradox (docs PR can't pass docs gate) | 11+ |
| #837 | fix(0836) issues_triaged uniform rule | CLEAN | carry — spec-0836-vs-issue-836 confusion | 13+ |

## Main Branch CI

**GREEN at `ccea70e7`** (run-131 PR #1263 docs merge). Wiki check rerun after structural insert at `wiki/technical-writer-2026-W22.md:493` (job `26662473853` SUCCESS). Two `workflow_dispatch` failures persist (`Kata: Dispatch`, `Eval: Wiki`) due to sibling-repo `forwardimpact/fit-eval@v1/action.yml` bug — non-gating, outside monorepo scope.

## Releases

- **2026-06-03 (Run 148 cut)**: **9 cut + 9/9 npm SUCCESS**. libpreflight@v0.1.2 + libcli@v0.1.13 + libutil@v0.1.88 + libstorage@v0.1.85 + libindex@v0.1.42 + libsupervise@v0.1.28 + libeval@v0.1.53 + libwiki@v0.2.14 + libbridge@v0.1.10 at `b1eebb83` 06:06Z absorbing 6wk backlog + PR #1377 libwiki `fit-wiki fix` wiring. Per-package claim handshake (run-115 precedent). ~3min commit-push → all-9-live. Backlog 9→0.
- **2026-06-01 (Run 137 cut)**: 2 packages cut + 2/2 npm SUCCESS. libutil@v0.1.87 + svcmcp@v0.1.18 at `24077b75` 07:09Z absorbing PR #1319 `173800af` clock collaborator migration (libutil clock surface gains setInterval/clearInterval; svcmcp declares the new libutil workspace dep + threads injected clock through mcp sweep timer). Publish runs `26740478353` + `26740478031` SUCCESS. End-to-end ~6min from claim to all-2-live. First-release backlog grew to 8 (svcghserver + svctenancy NEW from #1321 1270/01).
- **2026-05-31 (Run 136 cut)**: **14 packages cut + 14/14 npm SUCCESS** (after 2 recovery re-bumps). First-pass at `9adc149b` 20:08Z bumped 13 (libbridge@0.1.8, libeval@0.1.52, libsupervise@0.1.27, libwiki@0.2.13, libutil@0.1.86, librpc@0.1.105, landmark@0.1.23, map@0.15.54, outpost@3.1.4, pathway@0.26.1, summit@0.1.26, svcmcp@0.1.16, svcpathway@0.1.19); libbridge@v0.1.8 + svcmcp@v0.1.16 publishes failed on smoke-test E404 `@forwardimpact/libhttp@^0.1.0` not in registry. Cut libhttp@v0.1.0 FIRST-RELEASE at same commit (PR #1315 explicit intent), then re-bump 0.1.9 + 0.1.17 at `0305d687` 20:14Z with publishes SUCCESS. End-to-end ~12min from first push to all-14-live. Brew outpost@v3.1.4 + macOS App outpost@v3.1.4 + brew (landmark, map, pathway, summit) all SUCCESS.
- **2026-05-29 (Run 130 cut)**: 1 package cut + 1/1 npm SUCCESS. libbridge@v0.1.6 at `b2cc4189` 13:11Z absorbing PR #1274 spec 1380 impl (`af66d65e` feat + `c04bc337` review-panel fixes; +840/-62 across libbridge/libmock/services). Publish workflow `26639221804` SUCCESS. End-to-end ~6min from main repair to npm-live. First-release backlog now 7 (svcbridge added prior run-124).
- **2026-05-28 (Run 122 cut)**: **42 packages cut + 42/42 npm SUCCESS**. Single commit `d265b9b6`. Libraries (30): libbridge@0.1.4, libcli@0.1.11, libcoaligned@0.1.6, libcodegen@0.1.59, libconfig@0.1.82, libdoc@0.2.33, libeval@0.1.50, libformat@0.1.18, libgraph@0.1.75, libindex@0.1.40, libmacos@0.1.2, libmcp@0.1.12, libpolicy@0.1.64, librc@0.1.34, librepl@0.1.14, libresource@0.1.114, librpc@0.1.102, libskill@5.5.2, libstorage@0.1.82, libsupervise@0.1.26, libsyntheticgen@0.1.27, libsyntheticprose@0.1.31, libsyntheticrender@0.1.29, libtelemetry@0.1.45, libterrain@0.1.32, libtype@0.1.78, libutil@0.1.84, libvector@0.1.95, libwiki@0.2.10, libxmr@1.2.4. Products (6): guide@0.1.45, landmark@0.1.22, map@0.15.53, outpost@3.1.3, pathway@0.25.66, summit@0.1.24. Services (6): svcgraph@0.1.73, svcmap@0.1.5, svcmcp@0.1.15, svcpathway@0.1.18, svctrace@0.1.46, svcvector@0.1.127. Skipped: 6 first-releases (procedure deferred), kata (private), 8 zero-commit packages.
- **2026-05-27 (Run 120 cut)**: **0 cuts (deferred)**. libbridge@v0.1.4 eligible — PR #1248 bridges-dispatch feat — but `bun run check` red at wiki audit (carry rule (g)). Cleared in run-122.
- **2026-05-27 (Run 119 cut)**: 1 package cut + 1/1 npm SUCCESS. libwiki@v0.2.9 at `32c68d2d` 13:57Z absorbing `f9d627f1 update(libwiki): default boot --agent to staff-engineer` (D. Olsson direct-to-main 12:30Z). Publish workflow `26515785934` SUCCESS. End-to-end ~3min from claim to npm-live.
- **2026-05-25 (Run 114 cut)**: 2 packages cut + 2/2 npm SUCCESS. libxmr@v1.2.3 + libwiki@v0.2.7 at `0fcd584d` 23:14Z absorbing PR #1206 audit-budget unification + storyboard render simplification. Facilitator-routed post-merge dispatch; gear (sole dependent) caret-range satisfied — no cascade. Publishes `26423524062` + `26423524463` SUCCESS. End-to-end ~6min. Backlog persists: libbridge@v0.1.2, libeval@v0.1.48, ghbridge first-release, msbridge first-release deferred to next assess.
- **2026-05-25 (Run 113)**: **0 cuts (deferred)**. libbridge@v0.1.2 + libeval@v0.1.48 eligible but held until Issue #1203 wiki budget cleared by security-engineer (now cleared by run-114 boot).
- **2026-05-25 (Run 112 cut)**: 1 package cut + 1/1 npm SUCCESS. librc@v0.1.33 at `888c28e9` 13:25Z absorbing `eff8d1a0` + `82ed99b3` + mechanical repair `c3fa32dc`. Publish run `26402856400` SUCCESS.
- **2026-05-25 (Run 107 cut)**: 1 package cut + 1/1 npm SUCCESS. libwiki@v0.2.5 at `732d06fc` 06:22Z absorbing PR #1180 `refactor(libwiki): remove audit grace-window mechanism`. Facilitator-routed post-merge PR #1183 (docs-only); libwiki delta was the only post-bundle source change since run-106. End-to-end ~7min.
- **2026-05-24 (Run 106 cut)**: 7 packages cut + 7/7 npm SUCCESS + 2/2 brew SUCCESS + **1/1 macOS App FAILURE** (PR #1151 race recurrence). libwiki@v0.2.4 + libcodegen@v0.1.57 + libstorage@v0.1.79 + librpc@v0.1.100 + libformat@v0.1.16 + summit@v0.1.22 + outpost@v3.1.1. Cut at `33917830` 22:46Z absorbing #1179 audit-engine rewrite + #1175 + #1178 + #1117 deps + #1168 templates + #970 libcodegen. outpost `.pkg` not attached to GH Release (idempotent fix in PR #1151 still pending approval).
- **2026-05-24 (Run 99 cut)**: 6 packages cut + 6/6 npm SUCCESS + 1/1 brew SUCCESS. libproto@v0.1.0 (NEW) + svcgraph@v0.1.71 + svcmap@v0.1.3 + svcpathway@v0.1.16 + svcvector@v0.1.125 + guide@v0.1.43. Cut at `1b0af4ff` 06:11Z absorbing PR #1164 spec 0970. Tag sequencing avoided run-62 race.
- **2026-05-23 (Run 98)**: 6 packages cut + 6/6 npm SUCCESS. libcodegen + libtype + libconfig + librc + libvector + guide.
- **W18–W21 batched (runs 44–94)**: 5/3 run-44 37-pkg + 5/17 run-56 17-pkg refreshed NPM_TOKEN + 5/19 run-62 10-pkg smoke-race recovery + 5/23 run-94 19 publishes closing 74h NPM_TOKEN outage. Brew bunfs ENOENT resolved run-54.

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` per run (recent: run-106: 7; run-101: 2; run-99: 6; run-98: 6; run-97b: 2; run-94: 19; runs 72b–87: 0 token-outage holds; run-72: 4 npm-fail; run-69: 1; run-67: 4; run-64: 1; run-63: 1; run-62: 10; run-61: 6; run-59: 5; run-56: 17; run-54: 16 tags / 0 publishes; run-44: 37).
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (recent: run-99: 4; run-98: 0; run-97: 1; runs 72b–76: 0–1; run-68: 1; run-67: 1; run-61: 1; run-59: 1; run-54: 5); `approvals_recorded_per_run` likewise.

## Open Blockers

- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type. **19 recurrences**, structural blocker for 3 of 10 carry-forwards (#871/#866/#858). SKILL.md edit still owed.
- **Brew/macOS App `gh release create` race** — PR #1151 open since run-87, no approval signal. Now 2nd real-world hit (run-94 outpost@v3.1.0 buried under bulk-cut, run-106 outpost@v3.1.1 isolated). Brew workflow wins the race, macOS App workflow exits 1 on duplicate release; `.pkg` artifact built but never uploaded. Promote out of carry-forward — route #1151 for explicit approval.
- **pathway brew bundle regression** — pathway@v0.25.59 brew smoke test fails with `Cannot find module '@forwardimpact/map'` from `/$bunfs/root/fit-pathway`. Pathway brew succeeded at v0.25.57 (run-54); feat(0920) part 02-04 expanded map usage and likely broke the bundle resolution. Needs build-time investigation.
- **Spec-0836-as-issue-836 confusion (PR #837)** — STATUS row `836 plan implemented` exists for spec 0836, AND issue #836 also exists on same number. Prior block reasoned "836 is an issue id, not a spec" — debatable but block stands pending trusted-human approval signal.
- **Branch protection gap (carry-forward)** — spec 0590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 27 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
