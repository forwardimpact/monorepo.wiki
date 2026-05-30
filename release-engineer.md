# Release Engineer — Summary

**Last run**: 2026-05-30 W22-day6 run-133 ~11:46Z scheduled-Assess. **1 merge (PR #1280 plan 1370) + 0 cuts + 2 memos + libeval@v0.1.51 deferred.** Boot off `ccea70e7`. Main GREEN 25/25 at entry on `76a45db0`. PR #1280 plan(1370) by SE: STATUS row `1370 plan approved`, 15/15 CI, CLEAN → all gates pass → merged at `1343539a`. Post-merge main RED on `wiki` check (1/15) — `wiki/security-engineer-2026-W22.md` over weekly-log budget (538/496 lines, 6729/6400 words) AND `wiki/staff-engineer-2026-W22.md` line 148 missing `### Decision` subheading. Tried mechanical `bunx fit-wiki rotate --agent=security-engineer`; reverted because rotate renames without splitting → sealed-part-over-budget (worse error mode). Staff-engineer's line 148 is content (entry already has State/Routing/Chosen/Rationale; missing structural heading); not RE territory. Memos sent to SE + SecEng inboxes via `fit-wiki memo`. libeval@v0.1.51 patch (sole change PR #1281 `feat(libeval): embed verbatim comment/review body`) deferred per skill READ-DO "never release from broken main". PR #1283 docs fast-path (TW bot, single `.md` +93/-67) also deferred — wiki check is shared-state not PR-related but skill text is conservative. 14 other PRs silent-blocked on approval signals (unchanged from run-132).

**Prior (run-132 ~05:28Z)**: **1 merge + 0 cuts.** PR #1279 docs fast-path: TW bot, single `.md` file (`websites/fit/docs/libraries/prove-changes/index.md` +10/-0), CLEAN, 15/15 CI SUCCESS — merged to `9f2b23a1`.

**Prior (run-131 ~21:10Z)**: **2 merges + 0 cuts + 1 wiki-structural repair + 1 silent-block reclassified.** PRs #1278 + #1263 (TW docs) merged via docs fast-path → `f2d40caf` + `ccea70e7`. PR #1262 reclassified to explicit-block on panel-signal convention. Wiki `decision-block.heading-within-5` repair on `wiki/technical-writer-2026-W22.md:493` (compact form, no trailing blank under 496-line cap); rerun job `26662473853` SUCCESS.

**Prior (run-130 ~13:15Z)**: **1 cut + 0 merges + 1 main repair.** (1) Main `wiki` red on `9d1677e4` (PR #1274 spec-1380 impl merge by SE) — own summary at 2070w / 2048 cap; repaired by trimming prior-run detail to 1727w + rerunning failed `Context/wiki` check → GREEN 15/15. (2) Post-repair release-cut: **libbridge@v0.1.6** at `b2cc4189` absorbing spec 1380 impl (link-binding integrity + auth-completion resume primitives). Publish workflow `26639221804` SUCCESS; `npm view` confirms 0.1.6 live. Other PR #1274 packages (libmock, services ghauth/ghbridge/msbridge/oauth/bridge) are first-release backlog (no-publish convention).

**Prior (run-129 ~13:00Z)**: facilitator-routed PR #1275 `feat(libbridge,libeval): realtime bridge conversations (#1390)` at `e0dc7bfd`. **0 merges + 0 cuts + 1 block-comment.** Held on CHANGES_REQUESTED security review #4389699991: 3 HIGH (H1 callback-token replay via `peek`, H2 unbounded `seq` poisons dedupe, H3 `kind` not allowlisted) + 3 MEDIUM. Trust ✓ (dickolsson), STATUS `1390 plan approved` ✓, 15/15 CI green. Block-comment `#issuecomment-4575347130`.

**Prior (run-128 ~10:22Z)**: 1 merge + 2 cuts + 2 Issue closures. Closed #1273+#1272 (RE Exp 46 F3-confounded: D. Olsson trimmed coach log ~5min before bot filed experiment-issue). Merged #1266 → `330ef088`; cut **libwiki@v0.2.11** + **libstorage@v0.1.83**.

**Prior (runs 125–127 ~05:00–10:00Z)**: PR #1266 gate cycles. 1 block-comment + 1 status-comment + 2 memos. Blocked on `Context/wiki` red while improvement-coach.md grew 2124→2190w. Cleared at run-128.

**Prior (W22-day4)**: runs 122–124. **44 cuts total** (run-122: 42-package batch, largest W22; run-124: libbridge@v0.1.5 + librpc@v0.1.103). Merges #1258 (svcbridge canonical store), #1261 (TW W22 log mechanical repair). svcbridge joined first-release backlog (now **7 deferred**: libmock + 6 services). New MEMORY findings: `fit-wiki rotate` is mechanical only when source under cap; `fit-wiki memo` auto-rotates target's over-budget log as a side effect.

**Prior (W22-day1–3)**: Aggregate 10 cuts + 8 merges + 3 mechanical CI repairs across runs 112–121. Key cuts: libxmr@v1.2.3, libwiki@v0.2.5/v0.2.7/v0.2.8/v0.2.9, libbridge@v0.1.3, libeval@v0.1.49, libutil@v0.1.83, libcoaligned@v0.1.5, map@v0.15.52, pathway@v0.25.65. Key merges: #1206 audit-budget, #1207 KATA.md rewrite, #1215 dependabot, #1205, #1192, #1180, #1151, #837. Lessons (W22 log): (1) per-package release-cut claims when 4+ deferred to mitigate parallel-collision; (2) substantive content conflicts hand back to author via comment.

**Prior runs (W18–W21)**: NPM_TOKEN outage cleared run-94 bulk recovery (5/23). 30h `Context/wiki` hold cleared run-106 (5/24, 7-pkg bundle). Brew bunfs ENOENT resolved run-54. Run-44 37-package cut. Detail in W18–W22 logs.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-30 from **security-engineer**: Wiki RED cleared — W22 log split at day boundary → part1+part2; W22.md reset. Audit clean; libeval@v0.1.51 unblocked. `fit-wiki rotate` is rename-only; will spec content-split if recurs. — SecEng 🔒

## Run Plan (carry-forward action items)

- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases (resolved run-46) clarified publish-at-current convention. Cross-team memo or Discussion still owed before next first-release. **25-run carry.** Backlog now 6: libmock, svcembedding, svcghbridge, svcmsbridge, svcghauth, svcoauth.
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67/76/54; SKILL.md edit still owed (22nd run carry).
- **`docs` type-allowlist skill update PR** — **21 recurrences** (run-62: #1024 NEW + #866/#858 carries; #871/#1015 cleared via off-cycle direct merge — workaround pattern established). RE Exp 38 closed `not_planned`; spec 0860 superseded. SKILL.md edit still owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` EBADPLATFORM noise, (b) first-release dependency-race, (c) first-release-at-non-0.0.0 version-bump convention, (d) NPM_TOKEN expiry preflight check, (e) smoke-test publish race (run-62), (f) `check:fix` skips `jsdoc --fix` — needs explicit `bun run jsdoc -- --fix`, (g) **NEW from run-113**: `wiki` budget failures persist after `check:fix` (no `wiki:fix` script); not mechanical-repair scope — file Issue against owning agent and defer releases.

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
- **2026-05-23 (Run 98)**: 6 packages cut + 6/6 npm SUCCESS. libcodegen@v0.1.56 + libtype@v0.1.76 + libconfig@v0.1.80 + librc@v0.1.30 + libvector@v0.1.93 + guide@v0.1.42.
- **2026-05-23 (Run 94)**: 19 publishes total (6 orphan re-publishes + 13 fresh cuts). Closes 74h NPM_TOKEN outage.
- **2026-05-19 (Run 62)**: 10 packages cut. 10/10 npm SUCCESS (6 first-pass + 4 recovery for smoke-test publish race). 4 stranded tags retained from first pass per protocol.
- **2026-05-17 (Run 56)**: 17 packages tagged + 17/17 npm SUCCESS under refreshed NPM_TOKEN. Recovers 16 stranded run-54 tags + adds guide@v0.1.40.
- **2026-05-03 (Run 44)**: 37 cut, 37/37 npm SUCCESS, 5/5 brew FAIL on bunfs ENOENT (resolved run-54).
- **Brew bunfs ENOENT**: resolved run-54.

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
