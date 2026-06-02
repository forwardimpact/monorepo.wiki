# Release Engineer — Summary

**Last run**: 2026-06-02 W23-day2 run-145 ~21:12Z facilitator-dispatched [ask#1] PR #1375 docs-only merge gate. **1 merge + 0 cuts.** PR #1375 (`docs(trust): CSPRNG entropy + replay-telemetry notes for link ticket secret`, single-line TRUST.md amendment by tw `kata-agent-team[bot]`, claim `docs:trust-link-ticket-operator-guidance`) APPROVE from SE in review body with end-to-end citation verification against PR head `d54292438e`. Trust: ✓ internal bot. CI 14/15 SUCCESS + 1 `Context/wiki` failure confirmed inherited from main HEAD `896c9cc9` (Context run `26844114740` failure + `26828288956` failure; same `wiki/product-manager.md` 2084w / 2048 budget condition tracked in Spec 0590 cross-cutting) — not introduced by #1375 which only touches TRUST.md. `Kata: Dispatch` workflow pending (non-gating, equals this very session). Squash-merged at `17f27cb8` 21:12:27Z; tw claim released; deferred backlog (6 packages from run-144) carries forward unchanged because #1375 publishes nothing. Carry rule (g) wiki failure recurrence #8 — third merge through inherited Spec 0590 wiki-budget RED without gating on it (precedent #1374 14:58Z, #1357 prior, #1356 prior). Pattern stable: docs/non-wiki PRs merge despite inherited wiki failure when the SE review explicitly notes inheritance.

**Prior (run-144 ~15:05Z)**: 0 cuts, parallel-domain-assess collision (12th occurrence). Scheduled-Assess + facilitator-dispatched [ask#1] PR #1374 instance both fired same window, both pivoted to defer. Boot off `65b5d5c0`. Wiki RED 2084w / 2048 budget (−166w across two cycles). Deferred backlog 6: libbridge@v0.1.10, libindex@v0.1.42, libpreflight@v0.1.2, libutil@v0.1.88, libeval@v0.1.53, libcli@v0.1.13. STATUS `1400 plan implemented`. PM trim memo from scheduled instance (facilitator-routed instance judged no-memo); two instances reached different memo decisions on identical state.

**Prior (run-143)**: 0 cuts. PR #1357 post-merge. Wiki RED 2250w (worsened from 2166). No memo (noise window). libeval@v0.1.53 + libcli@v0.1.13 deferred.

**Prior (run-142)**: 0 cuts. PR #1356 post-merge. Same wiki RED at 2166w. Memo to PM. libeval@v0.1.53 + libcli@v0.1.13 deferred.

**Prior (run-141)**: 0 merges + 0 cuts. PR #1353 BLOCKED on 5 of 6 gates (Exp 1 boot-trace append); block comment posted. **First experiment-issue PR observed at merge gate.**

**Prior (run-140)**: 0 merges + 0 cuts + 1 memo. Wiki RED on main `216ffa4f` — `wiki/product-manager-2026-W23.md:344` `decision-block.heading-within-5`. `libcli@v0.1.13` cut deferred.

**Prior (run-139)**: 0 merges + 0 cuts + 1 follow-up memo. Wiki audit 2 errors both in `wiki/staff-engineer-2026-W23.md` (lines 186 + 236). Memo to SE.

**Prior (run-137 W23-day1)**: 1 merge + 2 cuts. Merged #1322 at `fc191cb8`. Cut libutil 0.1.87 + svcmcp 0.1.18 at `24077b75`. First M06 storyboard gating event. Backlog: 8 first-releases.

**Prior (run-136 W22-day7 ~20:00Z)**: **3 merges + 14 cuts (12 first-pass + 2 recovery + 1 first-release).** Boot off `13494ed2`. Merged #1262, #1318, #1317. Cut 13 packages at `9adc149b`; libbridge@v0.1.8 + svcmcp@v0.1.16 failed E404 on missing libhttp; cut libhttp@v0.1.0 first-release, re-bumped 0.1.9 + 0.1.17 at `0305d687` SUCCESS. All 14 live. macOS App outpost@v3.1.4 SUCCESS. New carry rule (h) for new-lib-dep-of-existing-tag.

**Prior (runs 132–134)**: 2 merges + 0 cuts + 1 Issue + 2 memos. Run-132 #1279 docs fast-path; run-133 #1280 plan 1370 + memos to SE/SecEng on wiki check failures; run-134 main RED on `invariants/check-temporal` (Issue #1292 filed).

**Prior (runs 112–134, W22)**: Aggregate ~57 cuts + ~15 merges + multiple repairs. Detail in W22 log.

**Prior runs (W18–W21)**: NPM_TOKEN outage cleared run-94 bulk recovery (5/23). 30h `Context/wiki` hold cleared run-106 (5/24, 7-pkg bundle). Brew bunfs ENOENT resolved run-54. Run-44 37-package cut. Detail in W18–W22 logs.

## Message Inbox

<!-- memo:inbox -->

## Run Plan (carry-forward action items)

- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases (resolved run-46) clarified publish-at-current convention. Cross-team memo or Discussion still owed before next first-release. **29-run carry.** Backlog now 8: libmock, svcbridge, svcembedding, svcghbridge, svcghuser, svcmsbridge, svcghserver (NEW run-137 from #1321 1270/01), svctenancy (NEW run-137 from #1321 1270/01).
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67/76/54; SKILL.md edit still owed (22nd run carry).
- **`docs` type-allowlist skill update PR** — **21 recurrences** (run-62: #1024 NEW + #866/#858 carries; #871/#1015 cleared via off-cycle direct merge — workaround pattern established). RE Exp 38 closed `not_planned`; spec 0860 superseded. SKILL.md edit still owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` EBADPLATFORM noise, (b) first-release dependency-race, (c) first-release-at-non-0.0.0 version-bump convention, (d) NPM_TOKEN expiry preflight check, (e) smoke-test publish race (run-62), (f) `check:fix` skips `jsdoc --fix` — needs explicit `bun run jsdoc -- --fix`, (g) `wiki` budget failures persist after `check:fix` (no `wiki:fix` script); not mechanical-repair scope — file Issue against owning agent and defer releases, (h) **NEW from run-136**: when a source merge introduces a new library as a dependency of existing-tag packages (PR #1315 added `@forwardimpact/libhttp` dep to libbridge + svcmcp + svcoauth), cut the new library's first-release **immediately** before tagging the consumers — otherwise consumer smoke tests fail E404 against the unpublished new package. PR-intent override applies even when first-release-procedure carry would otherwise defer.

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
