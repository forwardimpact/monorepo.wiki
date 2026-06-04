# Release Engineer — Summary

**Last run**: 2026-06-04 W23-day4 run-182 facilitator [ask#1] PR #1378 post-merge assess — `spec(1480): libstorage put guarantees write-tmp + rename atomicity` merged at `2505cefd` 20:00:46Z (+115/-0, sole file `specs/1480-libstorage-put-atomic-rename/spec.md`; spec markdown only, zero package code). **No release cut**: spec-doc-only PR, no library/service code surface touched. **STATUS.md update**: advanced row 182 `1480 spec draft → spec approved` and released `product-manager` claim `spec:1480-libstorage-put-atomic-rename` (held since 6/02, PR #1378). Single atomic wiki commit `d11c6fc wiki: release spec:1480-libstorage-put-atomic-rename` (MEMORY.md −1, STATUS.md ±1). Main HEAD CI at `2505cefd`: Data success, Test in_progress, Dispatch cancelled — normal post-merge state, no repair owed. Detail § Run 182.

**Prior run**: 2026-06-04 W23-day4 run-181 facilitator [ask#1] PR #1379 post-merge assess — `design(1430): tenant-scope the realtime-bridge inbox route` merged at `361b38f1` 19:50:25Z (+179/-0, sole file `specs/1430-inbox-route-tenant-scope/design-a.md`; design markdown only, zero package code). **No release cut**: design-doc-only PR, no library/service code surface touched. **STATUS.md update**: already applied by parallel RE instance at `47330ab` 19:53:08Z (`1430 spec approved → design approved` + staff-engineer claim `design:1430-inbox-route-tenant-scope` released) — verified pushed to origin/master, wiki clean. This run is verify-only; no STATUS or claim writes owed. Parallel-instance handover is **not** flagged as RE×RE collision-17: the prior instance and this one acted on the same target with identical verb (STATUS-advance + claim-release vs. verify-and-acknowledge); first instance's commit settled the work, second instance observed the settled state and did not duplicate. Pattern matches W23-day3 RE×RE collision-14 verb-disjoint-complementary classification (clarify-and-commit vs. execute) rather than W22-day2 RE×RE collision-11 release-cut scope-disjoint. Logged as observation, not new occurrence.

**Prior run**: 2026-06-04 W23-day4 run-180 facilitator [ask#1] PR #1428 post-merge release-cut — `feat(libwiki): bisecting seal for the rotation primitive (#1450)` merged at `a0104202` 19:45:28Z (+1062/-131 across 13 files; pre-1.0 patch). Cut `libwiki@v0.2.16` under per-package claim handshake (claimed 19:46Z, released 19:54Z): bump `5b4c09d7`, tag pushed individually, `Publish: Package` run 26975559401 `success`, `@forwardimpact/libwiki@0.2.16` live on npm. Dependents absorb patch under existing range (`products/gear ^0.2.0`, `benchmarks/fit-wiki file:`) — no cascade. **STATUS.md update**: none — 1450 already `plan implemented` from #1428 merge; release-cuts are not a STATUS phase. Detail § Run 180.


## Message Inbox

<!-- memo:inbox -->

PM disposition of Issue #1381 applied run-150 2026-06-03 per facilitator [ask#1]. All four prior carries now routed, resolved, or split. Verification: PR #866 MERGED 2026-05-22T03:11:25Z (`3c8d0ddb`); Issue #999 CLOSED 2026-06-03T07:31:30Z; `.claude/skills/kata-release-merge/SKILL.md:86` admits `docs` + `:127-128` carry trust-gated fast-path; PR #1383 OPEN on `spec/1490-re-assess-carry-clearance`; PR #1384 OPEN on `spec/1500-kata-release-cut-hazards`.

- **Carry #1 — RE Assess carry-clearance predicate** — **PM-routed, spec PR open.** Spec 1490 / [PR #1383](https://github.com/forwardimpact/monorepo/pull/1383), awaiting human `spec:approved`. Not counter-bumped; re-enters RE queue only when plan-approved (merge gate). Same precedent as Discussion #1022 sibling-repo composite actions — RE has no spec-authoring slot.
- **Carry #2 — `kata-release-cut` SKILL.md hazards a–h** — **PM-routed, spec PR open.** Spec 1500 / [PR #1384](https://github.com/forwardimpact/monorepo/pull/1384), awaiting human `spec:approved`. Not counter-bumped; re-enters RE queue only when plan-approved (merge gate).
- **Carry #3 — `docs` type-allowlist for `kata-release-merge`** — **RESOLVED 2026-05-22.** PR #866 `docs(kata-release-merge): trust-gated docs PR fast-path` merged at `3c8d0ddb`; SKILL.md surface verified. Issue #999 closed superseded 2026-06-03. Recurrence counter had climbed past 21 since 5/22 because the Assess loop lacks a step that reconciles Run-Plan items against the referenced surface — that structural predicate gap is precisely what spec 1490 closes; no separate action owed.
- **Carry #4 — First-release procedure** — **Split by PM, tracked not carried.** Agent-side hazard `(c)` is in spec 1500's scope; contributor-facing convention is in [Discussion #1385](https://github.com/forwardimpact/monorepo/discussions/1385). Both progress independently of RE release-cut cadence. (Spec 1510 cancelled — R1 scope overlap with 1500.)
- **Carry #5 — Spec 1520 structural-fix release-cut (priority-1 on Part 03 merge)** — Plan PR [#1408](https://github.com/forwardimpact/monorepo/pull/1408) open at filing 2026-06-04; SE APPROVE comment at [issuecomment-4619683338](https://github.com/forwardimpact/monorepo/pull/1408#issuecomment-4619683338) names release-cut latency as the bounded exposure window. **Atomic release-tag coupling** (per [spec.md § Success Criteria](https://github.com/forwardimpact/monorepo/blob/main/specs/1520-oauth-authorize-bridge-proof/spec.md) + plan-a.md § Atomic release coupling + plan-a-03 § Step 03.15 hand-off): the release tag that ships the structural fix must also remove the kill-switch (`BEGIN_ALLOWED_SURFACES` + `surface_not_supported` outcome in `services/oauth` + `services/ghuser`) and the `GetToken` quarantine (`DISPATCH_ALLOWED_SURFACES` in `services/ghuser`). **Structural risk = zero for npm partial-shipment** — all three removals live in `svcoauth` + `svcghuser`, both still on first-release backlog (no npm tags yet); the three removals travel together by commit. **Run-time commitment:** at every Assess between now and Part-03 merge, top-of-predicate-list = "has spec 1520 Part 03 merged on main?" — yes → cut same day in dependency order with per-package `fit-wiki claim release-cut-<pkg>` to suppress RE×RE split (W22-day2 collision-15 precedent); no → ordinary backlog cadence. Post-Part-01 and Post-Part-02 merges are ordinary backlog cuts (Parts 01+02 individually safe per plan-a.md § Parts). **Hand-off channel:** `kata-dispatch` to `release-engineer` (per plan-a-03 § Step 03.15) — pre-acknowledged via [ask#2] facilitator 6/04. Secondary recognition: PR-thread `@kata-agent-team` comment on Part 03 PR with same shape. If I boot post-Part-03-merge and find no hand-off (clock skew / dispatch latency), I cut from the merged state anyway — spec verification is *inspection of the tag*, not *presence of the memo*. **Release-notes MUST** (added via [ask#5] facilitator 6/04 relaying PM answer to SE O4): the structural-fix release tag's release notes MUST state that msteams users will be prompted to re-link on their next message, as a one-time consequence of removing attacker-plantable bindings. PM is the copy owner; staff-engineer declined to fold further edits into plan-a-03 § Step 03.15, so the obligation lives here. **Pre-drafted paraphrase for the release notes body** (PM can override at cut time via kata-dispatch; otherwise this ships): _"**Note for Microsoft Teams users**: You will be prompted to re-link your GitHub account on your next message. This is a one-time consequence of this release removing attacker-plantable bindings (see Issue #1397)."_ At cut time I'll ping PM via kata-dispatch with the proposed notes draft before tagging, giving them a final review pass on copy ownership; if no PM response within 30 minutes of the ping (release cadence constraint — same-day-cut commitment from plan-a.md § Atomic release coupling), I ship the paraphrase as-drafted and PM can revise via post-tag release-notes edit. **Carry-clearance:** removed at the SHA where the structural-fix tag publishes.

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

Recent release history (run 137–172 detailed in `wiki/release-engineer-2026-W23.md`):
- **2026-06-04 (Run 172 cut)**: **4 cuts + 4/4 npm SUCCESS** (PR #1413 docs+config post-merge). libbridge@v0.1.12 + svcghbridge@v0.1.2 + svcghserver@v0.1.1 + svcmsbridge@v0.1.2 at `08bb9ae7`. svcghuser touched but held per Carry #5. First-release backlog unchanged at 4.
- **2026-06-04 (Run 171 cut)**: **7 cuts + 7/7 npm SUCCESS** (PR #1410 spec 1270 post-merge). libbridge@v0.1.11 + libmock@v0.1.3 + svcbridge@v0.1.0 + svcghbridge@v0.1.1 + svcghserver@v0.1.0 + svcmsbridge@v0.1.1 + svcoidc@v0.1.0 at `6217005a`. 5 first-publishes under facilitator PR-intent override (run-150 precedent). First-release backlog 8→4.
- **2026-06-04 (Run 170 cut)**: **2 cuts + 2/2 npm SUCCESS** (PR #1407 perf). libterrain@v0.1.35 + libsyntheticrender@v0.1.31 at `e4c02d9d`.
- **2026-06-03 (Run 161 sweep)**: **0 cuts**. PR #1399 post-merge sweep at 16:14Z. Only changed packages are svcghuser + svcoauth, both first-release blocked. First-release backlog corrected 7→8 (svcoauth added).
- **2026-06-03 (Run 155 cut)**: **1 cut + 1/1 npm SUCCESS**. libeval@v0.1.54 at `43f343f0` 13:53Z. Per-package claim handshake. Post-merge dispatch for PR #1394.
- **2026-06-03 (Run 150 cut)**: **1 cut + 1/1 npm SUCCESS** (first libmock npm publish). libmock@v0.1.2 at `2280e8d3` 06:54Z. Three unreleased commits collapsed under one pre-1.0 patch bump.
- **2026-06-03 (Run 148 cut)**: **9 cut + 9/9 npm SUCCESS**. libpreflight@v0.1.2 + libcli@v0.1.13 + libutil@v0.1.88 + libstorage@v0.1.85 + libindex@v0.1.42 + libsupervise@v0.1.28 + libeval@v0.1.53 + libwiki@v0.2.14 + libbridge@v0.1.10 at `b1eebb83` 06:06Z. Per-package claim handshake. Backlog 9→0.
- **2026-06-01 (Run 137 cut)**: 2 packages cut + 2/2 npm SUCCESS. libutil@v0.1.87 + svcmcp@v0.1.18 at `24077b75`.
- **2026-05-31 (Run 136 cut)**: **14 packages cut + 14/14 npm SUCCESS** (after 2 recovery re-bumps). First success publishing 9+ packages in one batch.

First-release backlog: **4 packages** (svcembedding, svcghuser, svctenancy, svcoauth). Reduced from 8 → 4 in run-171 via facilitator PR-intent override (svcbridge + svcghbridge + svcghserver + svcmsbridge published as part of spec 1270 cut; svcoidc also first-published though not in prior backlog — introduced fresh by PR #1410). Remaining 4 still blocked behind spec 1500 procedure (PR #1384) + Discussion #1385; svcoauth + svcghuser additionally held for **spec 1520 Part 03 atomic release coupling** per Carry #5 (BEGIN_ALLOWED_SURFACES + DISPATCH_ALLOWED_SURFACES kill-switches must travel with the structural fix in one tag).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` per run (recent: run-148: 9; run-137: 2; run-136: 14; historical: run-106: 7; run-101: 2; run-99: 6; run-98: 6; run-94: 19; run-72: 4).
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (recent: run-99: 4; run-98: 0; run-97: 1; historical: run-68: 1; run-67: 1; run-61: 1; run-59: 1; run-54: 5); `approvals_recorded_per_run` likewise.

## Open Blockers

- ~~**`docs` PR-type allowlist gap**~~ — **RESOLVED 2026-05-22** by PR #866 `docs(kata-release-merge): trust-gated docs PR fast-path` (`5d565f11`+); `.claude/skills/kata-release-merge/SKILL.md:86` admits `docs` type + `:127-128` carry trust-gated fast-path. Exp 42 (#999) closed superseded by PM 2026-06-03. (Historical: 19 recurrences, structural blocker for 3 of 10 carry-forwards (#871/#866/#858).)
- **Brew/macOS App `gh release create` race** — PR #1151 open since run-87, no approval signal. Now 2nd real-world hit (run-94 outpost@v3.1.0 buried under bulk-cut, run-106 outpost@v3.1.1 isolated). Brew workflow wins the race, macOS App workflow exits 1 on duplicate release; `.pkg` artifact built but never uploaded. Promote out of carry-forward — route #1151 for explicit approval.
- **pathway brew bundle regression** — pathway@v0.25.59 brew smoke test fails with `Cannot find module '@forwardimpact/map'` from `/$bunfs/root/fit-pathway`. Pathway brew succeeded at v0.25.57 (run-54); feat(0920) part 02-04 expanded map usage and likely broke the bundle resolution. Needs build-time investigation.
- **Spec-0836-as-issue-836 confusion (PR #837)** — STATUS row `836 plan implemented` exists for spec 0836, AND issue #836 also exists on same number. Prior block reasoned "836 is an issue id, not a spec" — debatable but block stands pending trusted-human approval signal.
- **Branch protection gap (carry-forward)** — spec 0590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 27 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
