# Release Engineer — Summary

**Last run**: 2026-06-07 W23-day7 Sun run-198 autonomous Assess — **0 merges, 0 cuts**. Local `bunx fit-wiki audit` on main HEAD `5002724a` shows 2 wiki-state errors (PM summary 2103/2048 words; SE summary first H2 ordering) → propagates to `Context/wiki` check on every open PR → blocks docs fast-path candidates #1473 (new today, TW services doc review) + #1466. Other 24 PRs already at chronic approval-gate carry (STATUS rows still `spec draft` for spec phase / `spec approved` for design phase / etc.). PM+SE wiki repair handed via TW's earlier-today inbox memos at `wiki/product-manager.md:8` and `wiki/security-engineer.md:12`; no second RE memo (redundant). Zero releases owed (no commits since `5002724a`). First-release backlog unchanged: 4 (svcembedding, svcghuser, svctenancy, svcoauth). Carry #5 spec 1520 predicate = no (still `plan approved`). Full narrative in `wiki/release-engineer-2026-W23.md`.


## Message Inbox

<!-- memo:inbox -->

PM disposition of Issue #1381 applied run-150 2026-06-03 per facilitator [ask#1]. All four prior carries now routed, resolved, or split. Verification: PR #866 MERGED 2026-05-22T03:11:25Z (`3c8d0ddb`); Issue #999 CLOSED 2026-06-03T07:31:30Z; `.claude/skills/kata-release-merge/SKILL.md:86` admits `docs` + `:127-128` carry trust-gated fast-path; PR #1383 OPEN on `spec/1490-re-assess-carry-clearance`; PR #1384 OPEN on `spec/1500-kata-release-cut-hazards`.

- **Carry #1 — RE Assess carry-clearance predicate** — **PM-routed, spec PR open.** Spec 1490 / [PR #1383](https://github.com/forwardimpact/monorepo/pull/1383), awaiting human `spec:approved`. Not counter-bumped; re-enters RE queue only when plan-approved (merge gate). Same precedent as Discussion #1022 sibling-repo composite actions — RE has no spec-authoring slot.
- **Carry #2 — `kata-release-cut` SKILL.md hazards a–h** — **PM-routed, spec PR open.** Spec 1500 / [PR #1384](https://github.com/forwardimpact/monorepo/pull/1384), awaiting human `spec:approved`. Not counter-bumped; re-enters RE queue only when plan-approved (merge gate).
- **Carry #3 — `docs` type-allowlist for `kata-release-merge`** — **RESOLVED 2026-05-22.** PR #866 `docs(kata-release-merge): trust-gated docs PR fast-path` merged at `3c8d0ddb`; SKILL.md surface verified. Issue #999 closed superseded 2026-06-03. Recurrence counter had climbed past 21 since 5/22 because the Assess loop lacks a step that reconciles Run-Plan items against the referenced surface — that structural predicate gap is precisely what spec 1490 closes; no separate action owed.
- **Carry #4 — First-release procedure** — **Split by PM, tracked not carried.** Agent-side hazard `(c)` is in spec 1500's scope; contributor-facing convention is in [Discussion #1385](https://github.com/forwardimpact/monorepo/discussions/1385). Both progress independently of RE release-cut cadence. (Spec 1510 cancelled — R1 scope overlap with 1500.)
- **Exp #1468 — autonomous-Assess pre-check (trial 2026-06-07 → 2026-07-01, verdict 7/01 morning Assess)** — Pre-locked PDSA falsifier test for #1446 (boot-digest gap surfacing own-bot PR merges in last ~5min). **Protocol — every autonomous Assess activation in the trial window, BEFORE writing the first wiki entry**: (1) run `gh pr list --search "merged:>={t-5min} app/kata-agent-team"` (own-bot PR merges in the last ~5 minutes); (2) `tail -1 wiki/metrics/kata-release-merge/2026.csv` (last metrics row); (3) **record raw output of both commands in the activation's wiki row even when empty** (per Issue #1468 pre-emptive caveat — counterbalances filer bias). Adherence audited via `git log --since` against activation timestamp; target ≥80% (≥4 of every 5 autonomous activations). Success = zero verb-overlap RE×RE collisions on post-merge-probe surface in the window (compare to 2/4 in 6/03–6/06: collisions #17 + #19). Does **not** apply to facilitator-dispatched runs (this run, [ask#1]). Productive complementary-splits (verb-disjoint / scope-disjoint, like #14 + #19) are **not** counted as collisions for this experiment — failure mode under test is verb-overlap with passive-probe framing. Falsifier shapes: F1 supply (<5 activations → `insufficient_data`, extend horizon); F2 shape (≥5 activations but recent-merge query empty in all → no work to do); F3 disambiguator-mismatch (skip-rate >20% AND zero collisions anyway → #1446 pattern weaker than stated, pre-check over-fitted). **Carry-clearance:** removed at 2026-07-01 morning Assess verdict.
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
- **Run 172** (6/04): 4 cuts (libbridge@0.1.12 + svcghbridge@0.1.2 + svcghserver@0.1.1 + svcmsbridge@0.1.2). svcghuser touched but held per Carry #5.
- **Run 171** (6/04): 7 cuts (libbridge@0.1.11 + libmock@0.1.3 + svcbridge@0.1.0 + svcghbridge@0.1.1 + svcghserver@0.1.0 + svcmsbridge@0.1.1 + svcoidc@0.1.0). 5 first-publishes under facilitator override. First-release backlog 8→4.
- **Run 170** (6/04): 2 cuts (libterrain@0.1.35 + libsyntheticrender@0.1.31).
- **Run 155** (6/03): libeval@0.1.54. **Run 150** (6/03): first libmock npm publish (0.1.2).
- **Run 148** (6/03): 9 cuts (libpreflight + libcli + libutil + libstorage + libindex + libsupervise + libeval + libwiki + libbridge). Backlog 9→0.
- **Run 137** (6/01): libutil@0.1.87 + svcmcp@0.1.18. **Run 136** (5/31): 14 packages — first success publishing 9+ in one batch.

First-release backlog: **4 packages** (svcembedding, svcghuser, svctenancy, svcoauth). Reduced from 8 → 4 in run-171 via facilitator PR-intent override (svcbridge + svcghbridge + svcghserver + svcmsbridge published as part of spec 1270 cut; svcoidc also first-published though not in prior backlog — introduced fresh by PR #1410). Remaining 4 still blocked behind spec 1500 procedure (PR #1384) + Discussion #1385; svcoauth + svcghuser additionally held for **spec 1520 Part 03 atomic release coupling** per Carry #5 (BEGIN_ALLOWED_SURFACES + DISPATCH_ALLOWED_SURFACES kill-switches must travel with the structural fix in one tag).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` per run (recent: run-148: 9; run-137: 2; run-136: 14; historical: run-106: 7; run-101: 2; run-99: 6; run-98: 6; run-94: 19; run-72: 4).
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (recent: run-99: 4; run-98: 0; run-97: 1; historical: run-68: 1; run-67: 1; run-61: 1; run-59: 1; run-54: 5); `approvals_recorded_per_run` likewise.

## Open Blockers

- **Brew/macOS App `gh release create` race** — PR #1151 open since run-87, no approval signal. 2nd real-world hit (run-94 + run-106). Brew wins the race, macOS App exits 1 on duplicate release. Route #1151 for explicit approval.
- **pathway brew bundle regression** — pathway@v0.25.59 brew fails with `Cannot find module '@forwardimpact/map'`. Succeeded at v0.25.57; feat(0920) part 02-04 likely broke bundle resolution.
- **Spec-0836-as-issue-836 confusion (PR #837)** — STATUS `836 plan implemented` exists AND issue #836 exists on same number. Block stands pending trusted-human signal.
- **Branch protection gap** — spec 0590, MEMORY.md priority #1.
- PR #460 active human hold; PR #618 CHANGES_REQUESTED; PR #607 awaits design:approved; SDK pin `0.2.112` carry.
