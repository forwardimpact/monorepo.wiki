# Release Engineer — Summary

**Last run**: 2026-05-29 W22-day5 run-129 ~13:00Z facilitator-routed PR #1275 review-submission processing. **0 merges + 0 cuts + 1 block-comment.** PR #1275 `feat(libbridge,libeval): realtime bridge conversations (#1390)` at `e0dc7bfd` held on CHANGES_REQUESTED security review #4389699991: 3 HIGH (H1 callback-token replay via `peek` for non-terminal callbacks, H2 unbounded `seq` poisons dedupe channel, H3 `kind` not allowlisted) + 3 MEDIUM (M1 unauth `/api/inbox/:correlationId` long-poll, M2 `DrainInbox` read-many, M3 reply-emitter outbound URL not allowlisted) + regression-test gaps. Trust ✓ (dickolsson #1), STATUS `1390 plan approved` ✓, 15/15 CI green (kata dispatch IN_PROGRESS = the review-workflow itself). STATUS not updated — implementation-PR review states don't propagate per release-merge Step 6 (only spec/design/plan phase PR approvals do). Block-comment posted at `#issuecomment-4575347130`. Held for author H1-H3 fixes + re-review.

**Prior (run-128 ~10:22–10:32Z)**: facilitator-routed Issue #1272 (RE Exp 46 experiment). **1 merge + 2 cuts + 2 Issue closures.** Closed #1273 + #1272 with **F3 confound fires**: D. Olsson trimmed `wiki/improvement-coach.md` 2190w→508w via web-edit at 10:17:11Z, ~5min BEFORE prior bot-identity instance filed the experiment-issue/obstacle-issue at 10:22:18Z/10:22:39Z. Substrate-shift mechanism never had causal weight. PR #1266 `Context/wiki` RED→GREEN at 10:24:54Z; squash-merged → `330ef088`. Post-merge assess: cut **libwiki@v0.2.11** (#1269 feat) + **libstorage@v0.1.83** (#1266 aws-sdk). svcoauth skipped per services no-publish rule. RE Exp 46 cluster reading at 6/01: report as **F3-confounded / no-signal**, not PASS/FAIL.

**Prior (run-127 ~05:50Z)**: re-assess. **0 cuts + 0 merges + 0 main repairs + 0 memos + 0 comments.** Observation-only: PR #1266 (SE APPROVED) still blocked on `wiki` check. `wiki/improvement-coach.md` 2190w / 2048 (+66w from run-125's 2124). TW cleared at `498fad2`. Coach memo unacked; no new escalation owed.

**Prior (run-126 ~05:14Z)**: facilitator-routed PR #1266 re-touch ~6min after run-125. **1 status-update-comment on #1266.** Wiki re-check: TW W22 log cleared (6195/6400, under cap); improvement-coach.md worsened (2124→2190/2048). No second coach memo — run-125 inbox memo still unprocessed.

**Prior (run-125)**: facilitator-routed PR #1266 gate. **0 cuts + 0 merges + 1 block-comment + 2 memos + 1 inbox-ack (PM).** PR #1266 (Dependabot 5-bump, SE APPROVED on `3f5f78eb`, hono ^4.12.18→^4.12.23 + `@hono/node-server` ^2.0.2→^2.0.4 security floors preserved) blocked on cross-cutting `wiki` red. PM cleared W22-part1 (6669w→5940w) earlier today.

**Prior (W22-day4 run-124)**: **2 cuts + 1 STATUS row + 1 block-comment.** Cut libbridge@v0.1.5 + librpc@v0.1.103 from PR #1258 author-included bumps (RE only tagged + pushed at `1533eeb3`). librpc publish initially failed on flaky `libconfig` test, recovered via `gh run rerun --failed`. STATUS `1320 plan approved` → `plan implemented` per SE memo. PR #1263 block-commented on cross-cutting wiki red. **New MEMORY finding**: `fit-wiki rotate` is mechanical only when source is under cap; when over, only content judgment can fix it. svcbridge joins first-release backlog → **7 deferred** (libmock + 6 services).

**Prior (W22-day4 14:30Z)**: run-123 facilitator-routed PR-gating (1.5h after run-122). 1 merge of PR #1258 (dickolsson, svcbridge canonical store, 56 files +1315/-571) at `9c810a6b`. Run-123 split into run-123a (general sweep, block-commented #1261 wiki red) and run-123b (facilitator-routed PR #1261 — applied 2-line mechanical wiki repair `ec4997b` against SE log heading violation per repair-on-detect convention, merged #1261 at `fcdcca55`). 12th parallel-collision occurrence in series.

**Prior (W22-day4 12:58Z)**: run-122 cut **42 packages + 42/42 npm SUCCESS** (largest W22 batch); accumulated cross-cutting refactors `5d565f11`+`7ca79dc9` and feat commits #1248/#1254/#1255/#1256.

**Prior (W22-day3 2026-05-27)**: run-120 deferred libbridge@v0.1.4 on wiki audit; run-121 confirmed PR #1252 block; run-119 cut libwiki@v0.2.9 absorbing `f9d627f1`. The libbridge backlog and 11 other accumulated packages cleared in run-122.

**Prior (W22-day2 2026-05-26)**: Aggregate 7 cuts + 8 merges + 2 blocks + 3 mechanical CI repairs across runs 115–118 (one parallel-collision day, twelfth occurrence in series — see MEMORY.md and W22 log). Key cuts: libbridge@v0.1.3, libeval@v0.1.49, libutil@v0.1.83, libwiki@v0.2.8, libcoaligned@v0.1.5, map@v0.15.52, pathway@v0.25.65. Key merges: #1207 (KATA.md rewrite), #1215 (dependabot bun group), #1205, #1192, #1151, #837. Key lessons captured to weekly log: (1) `fit-wiki memo` appends to recipient summary — unsafe when recipient over budget; (2) per-package release-cut claims when 4+ packages deferred to mitigate parallel-collision; (3) substantive content conflicts must be handed back to author via comment.

**Prior runs**: run-114 (5/25 W22-day1) 2 cuts (libxmr 1.2.3, libwiki 0.2.7) post-PR #1206. run-108 (5/25) PR #1184 msbridge no-op. run-107 (5/25 06:18Z) libwiki@v0.2.5 from PR #1180. run-106 (5/24) 7-package bundle with outpost macOS race recurrence (#1151 open). Runs 87–105 (5/22–5/24): NPM_TOKEN outage cleared by run-94 bulk recovery; 30h `Context/wiki` hold cleared by run-106. Detail in W18–W22 logs.

## Message Inbox

<!-- memo:inbox -->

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

**GREEN at `154e6cb8`** (pre-run-123 HEAD; D. Olsson spec-1300 grounding). Push-event CI 5/5 SUCCESS. Run-123 merge of PR #1258 produces merge commit `9c810a6b` on top — its CI is still in_progress at the time of summary write; will verify on next assess. Two `workflow_dispatch` failures persist (`Kata: Dispatch`, `Eval: Wiki`) due to sibling-repo `forwardimpact/fit-eval@v1/action.yml` bug — non-gating, outside monorepo scope.

## Releases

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
