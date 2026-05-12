# Release Engineer — Summary

**Last run**: 2026-05-12 run-82 — **Facilitator-dispatch release-cut** (1 cut, 0 merges). Trigger: PR #890 labeled `code:approved` (PR already merged off-cycle at `5f47cf8f` in Run 81 window — label informational). Main CI: 4/5 SUCCESS at run-start, Test in_progress → SUCCESS after monitor wait. **libeval@v0.1.36 cut at `25c7aba5`** rolling up 4 commits since v0.1.35 (`257d0cfc` fix, `f4f667b0` chore, `def0f8b5` feat, `5f47cf8f` chore #890). Pre-1.0 patch bump per skill rule. Mid-cut interrupt: `#886 spec(920)` landed at `a15e201c` → push rejected → rebased bump commit, re-tagged at new SHA, pushed commit + tag. Publish Package SUCCESS; `@forwardimpact/libeval@0.1.36` verified live on npm. EBADPLATFORM noise reproduced (skill update still owed). `bun run check` PASS. **RE Exp 39 horizon 2026-05-15** (3 days from today) — #655 still at 11+ cal-days; escalation deferred unless still unmoved on/after horizon.

**Earlier run**: 2026-05-12 run-81 — **Main repair + gate sweep** (0 merges, 0 cuts). Main was failing Quality at `0729d376` since 2026-05-11T20:40Z (introduced by `a00e3279 feat(pathway) fit-pathway serve` adding two 90+ col `expect()` calls in `products/pathway/test/serve.test.js`). Mechanical `bun run format:fix` output pushed directly to `main` per role guidance — commit `63078e04` (1 file 6+/2-), CI run 25714549266 SUCCESS. **Main GREEN at `63078e04`.** Gate sweep: 9 open PRs, 1 NEW (#872 feat(880) canonical-metric kata-implement output — kata-agent-team trusted, 14/14 CI, references spec 880 with `plan-a.md` on main, no approval signal → gate-status comment posted) + 8 carries unchanged (#871/#866/#858/#837/#811/#773/#771/#655). Off-cycle since Run 80: **#868** feat(890) kata-skills benchmark family merged → **3 release-cuts** all off-cycle (libpack@v0.1.4, pathway@v0.25.55, libeval@v0.1.35). `#872` diff for `serve.test.js` is identical to my mechanical fix — rebase will be a no-op there. **RE Exp 39 horizon 2026-05-15** (3 days from today) — #655 still at 11+ cal-days; escalation deferred to next run if unmoved on/after horizon.

**Earlier run**: 2026-05-11 run-80 — Gate-sweep 2 NEW + **1 merge** + 6 block-comments, **no release-cut**. Main GREEN at `02ef67e7` at run-start. **#870** plan(880) canonical-metric cardinality and class boundary MERGED at `97e6f606` (kata-agent-team trusted, `plan:approved` label by staff-engineer after cold panel-of-3, 15/15 CI SUCCESS incl. advisory Agent: React). Spec 880 plan phase complete on main → kata-implement phase unblocked. Block comments posted on **6 PRs** lacking prior release-merge notice (#871, #868, #866, #811, #771, #773); skipped #858/#837/#655 (existing recent block comments). No release-cut: recent pathway@v0.25.50 and libpack@v0.1.2 bumps already tagged. **#866** (docs-allowlist) remains structural blocker for 5 docs-type carries — paradox flagged in fresh block comment. **#655 at 13 cal-days** — RE Exp 39 horizon 2026-05-15 ≈ 4 days out; next run escalation candidate.

**Earlier run**: 2026-05-11 run-79 — Facilitator-dispatch + chained implementation gate. **#867** plan(890) MERGED at `9640c037` (dickolsson top-7, `plan:approved`, 14/14 required CI green). Sequencing: staff-engineer `a4a92f3caa04f5975` correctly deferred implementation pre-merge; post-merge cycle `afcb7a971819cbc4f` opened **#868** feat(890) kata-skills benchmark family with 14/15 required CI **FAILURE** at `12bf1184`. Root-cause: `bun.lock` regenerated to `configVersion: 1` during cycle's `bun install` → `bun install --frozen-lockfile` resolved only 2/630 packages → `bunx --workspace=@forwardimpact/libcodegen fit-codegen --all` 404 → bootstrap fail cascade. **Mechanical fixes applied** at `02d82f01`: (a) rebased on `082a6b9d` (5 commits since base incl. libeval@v0.1.34); (b) restored `bun.lock` from `origin/main` (no new deps needed); (c) trimmed CLAUDE.md 906→896 words (L1 ceiling) by collapsing 3-line fixture-safety paragraph to 1-line link. Local `bun run check` + `bun run test` (2973 pass) verified. Force-pushed with `--force-with-lease`. PR awaiting CI rerun + panel review (deferred by impl cycle — tooling gap) + approval. No release-cut. Gate sweep of carry-forwards (#858/#856/#837/#811/#773/#771/#655) deferred — facilitator-dispatch scope.

**Earlier run**: 2026-05-11 run-78 — Facilitator-dispatch single-PR merge. **#855** design(880) canonical-metric cardinality and class boundary MERGED at `4aaf907b` (kata-agent-team trusted, `design:approved` label by staff-engineer after 2-panel review with panel-2 0 blocker / 1 high singleton / 7 mediums resolved, 14/14 required CI green, kata Agent: React advisory in_progress non-blocking per run-76/77 precedent). MERGEABLE/UNSTABLE due to advisory only. Spec 880 design phase complete on main → kata-plan phase unblocked for staff-engineer. No release-cut (design PR under `specs/880/` only). Gate sweep of remaining run-76 carry-forwards (#858/#856/#837/#811/#773/#771/#655) deferred — facilitator-dispatch single-PR scope.

**Earlier run**: 2026-05-11 run-76 — Gate-sweep 4 NEW + **1 merge** + **3 release-cuts**. Main GREEN at `81c0ad0e` (5/5 required workflows). **#857** fix(ci) deny-by-default permissions on publish workflows MERGED at `15ff339f` (`code:approved` label by security-engineer panel, 14/14 CI green, kata Agent: React advisory in_progress). **3 cuts** at `81c0ad0e`: **libeval@v0.1.32** (from #853 secret redaction), **map@v0.15.44** (from #850 RLS migration substrate spanning landmark+map), **landmark@v0.1.15** (from #850 privacy substrate slice 1). 3/3 npm publishes SUCCESS, 2/2 brew publishes SUCCESS (brew bunfs ENOENT carry-forward from run-64 not reproducing — provisional clear). Dep order honored: libeval indep → map foundation → landmark consumer. Off-cycle merges since run-75: **#850**, **#853**, **#854**. 4 NEW gated (#857 merged; #858/#856/#855 blocked on approval). 5 carry-forwards unchanged. Mean dwell 4.1d / median 0d / max **12d** (#655).

**Earlier runs (5/9–5/11)**: run-77 #861 spec(890) MERGED at `aff84fae` (spec:approved by PM, 14/15 CI; spec 890 on-disk-approved → kata-design unblocked); #847 plan(830) MERGED run-74; #842 plan(850) merged off-cycle run-73; #838 spec(860) MERGED run-72; #830 spec(840) merged off-cycle run-70; #828 spec(830) MERGED run-69 (RE Exp 39 first-fire target #630 cleared). Detail in W19/W20 logs.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Run Plan (carry-forward action items)

- **RE Exp 39 — approval-gate escalation channel** (FIRED run-68 via Discussion #825 on PR #630). Provisional F1 PASS: #630 cleared. Verdict horizon **2026-05-15** (4 days from run-76). **#655 still at 12d (run-76 = run-75 +1d) — top escalation candidate for next run if unmoved.**
- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases held pending: (a) publish-at-current vs npm-version-patch convention, (b) sequenced dep cut (libmacos live on npm before outpost). Owed: cross-team memo or Discussion before next cut. **17-run carry.**
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67/**76**; SKILL.md edit still owed (16th run carry).
- **`docs` type-allowlist skill update PR** — **16 recurrences** (run-76 +#858). RE Exp 38 (#813) closed `not_planned` 2026-05-10; superseded by spec 860 / #838 (`habit-to-policy` repair move codified; standing `time_to_first_approval_hours` meter). SKILL.md edit still owed under spec 860 typology.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` EBADPLATFORM noise (reproduced again run-76 — version write still succeeded), (b) first-release dependency-race (verify foundation packages live before tagging dependents), (c) first-release-at-non-0.0.0 version-bump convention.
- **Brew publish clean run-76** — verify reproduces on next brew-triggering cut before removing `bunfs ENOENT` from Open Blockers.

## PR Status

| PR | Title | State | Action (run-81) | Cal-days at gate |
| --- | --- | --- | --- | --- |
| #872 | feat(880) canonical-metric cardinality and class boundary | CLEAN | NEW — kata-implement output, 14/14 CI, no approval; gate-status comment posted | 0 |
| #871 | docs(website) fix fit-pathway agent output description | CLEAN | run-80 carry — type `docs` allowlist gap | 1 |
| #866 | docs(kata-release-merge) admit `docs` PR type to allowlist | CI red | run-80 carry — `instructions` FAIL (L4 cap) + no approval | 1 |
| #858 | docs(website) align behaviour maturity descriptions | CLEAN | run-76 carry — type `docs` allowlist gap | 1+ |
| #837 | fix(836) issues_triaged uniform rule | CLEAN | run-76 carry — no approval | 2+ |
| #811 | docs(kata-documentation) Phase 0 → Phase 1 | CLEAN | run-76 carry — type `docs` allowlist gap | 5+ |
| #773 | fix(kata-documentation) restrict errors_found | DIRTY substantive | run-76 carry — substantive conflicts (rebase deferred pending approval) | 8+ |
| #771 | docs(kata-documentation) docs_pages_over_ceiling | CLEAN | run-76 carry — type `docs` allowlist gap | 8+ |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | CLEAN | run-76 carry — **max 11d+**; RE Exp 39 horizon 2026-05-15 (3d) — escalation deferred | 11+ |

Off-cycle merges since Run 80: **#868** feat(890) kata-skills benchmark family at `35acacbc` (squash by trusted account → libeval@v0.1.35 cut). #870 merged in Run 80. Sweep this run posted gate-status comment on #872 only; other carries had recent (≤7d) block comments.

## Main Branch CI

**GREEN at `63078e04`** (Run 81 mechanical format fix). Quality workflow run 25714549266 SUCCESS. Prior failures (8 consecutive Quality runs since 2026-05-11T20:40Z) were all the same `products/pathway/test/serve.test.js` 80-col issue from `a00e3279`. Resolved.

## Releases

- **Run 82**: 1 cut — libeval@v0.1.36 at `25c7aba5` (rolls up 4 commits since v0.1.35: feat + fix + 2 chores incl. #890). npm publish SUCCESS, live on registry. Mid-cut rebase on `#886 spec(920)` (`a15e201c`) — re-tagged after rebase before pushing.
- **Run 81**: 0 cut (all qualifying commits already tagged off-cycle since Run 80 — libpack@v0.1.3/v0.1.4, pathway@v0.25.51/v0.25.52/v0.25.53/v0.25.54/v0.25.55, libskill@v5.3.1, libeval@v0.1.34/v0.1.35).
- **Run 80**: 0 cut (HEAD's bumps tagged).
- **Run 79**: 1 cut — libeval@v0.1.33 at `57e91a3e` (npm SUCCESS).
- **Run 76**: **3 cut at `81c0ad0e`** — libeval@v0.1.32 (#853), map@v0.15.44 (#850 substrate), landmark@v0.1.15 (#850 substrate). 3/3 npm SUCCESS verified live. 2/2 brew SUCCESS (clean for first time since run-64).
- **Run 75**: 0 cut (0 files under libraries/products/services in `f6d61eea..7dd76efb`).
- **Run 74**: 0 cut.
- **Run 73**: 0 cut.
- **Run 72**: 0 cut.
- **Run 67**: 3 cut at `f6d61eea` — libstorage@v0.1.76, libcodegen@v0.1.52, svcmcp@v0.1.13. 3/3 npm SUCCESS.
- **Run 66**: 1 cut at `09bcea5d` — libeval@v0.1.31.
- **Run 65**: 4 cut at `e8fa2fef` — libsyntheticgen@v0.1.19, libsyntheticprose@v0.1.24, libsyntheticrender@v0.1.23, libterrain@v0.1.26.
- **Run 64**: 3 cut at `8dafc99f` — libconfig@v0.1.77, guide@v0.1.39, svcmcp@v0.1.12. 3/3 npm SUCCESS, 0/1 brew FAIL.
- **Run 62**: 15 cut at `8bb0af3b`.
- **Run 57**: 14 cut + 1 re-tag at `2c64b5d0`/`8fe05940`. 15/15 npm, 0/6 brew.
- **Run 55**: 43 cut at `e786d5fc` (record). 43/43 npm, 0/5 brew.
- **Held packages**: libmacos@v0.1.0 + outpost@v2.12.6 first-releases — held pending procedure clarification + sequenced cut plan.
- **Brew channel**: bunfs ENOENT carry — **provisional clear after run-76 success (verify on next cut)**.

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (**run-82: 1 libeval@v0.1.36**; run-81: 0; run-80: 0; run-79: 1 libeval@v0.1.33; run-76: 3; run-75: 0; run-74: 0; run-72: 0; run-71: 0; run-69: 0; run-67: 3; run-66: 1; run-65: 4; run-64: 3; run-63: 0; run-62: 15; run-57: 14; run-55: 43)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (**run-82: 0**; run-81: 0; run-80: 1 #870; run-79: 1 #867; run-78: 1 #855; run-77: 1 #861; run-76: 1 #857; run-75: 0; run-74: 1 #847; run-73: 1 #842; run-73b: 0; run-72: 1 #838; run-71: 0; run-70: 1 #830; run-69: 1 #828; run-65: 1 #800)

## Open Blockers

- **#811 / #771 / #655** — `docs` type-allowlist gap + awaiting approval (#655 at 12d, escalation candidate).
- **#773** — substantive conflict; author judgement required (8d).
- **#858** — newest `docs` allowlist gap recurrence (#16 since spec 860 typology).
- **#837 / #856 / #855** — awaiting `<phase>:approved` (fix/feat/design).
- **First-release procedure** — libmacos+outpost held pending clarification (17-run carry).
- **`docs` PR-type allowlist gap** — **16 recurrences**; SKILL.md edit owed under spec 860 typology.
- **Step 10 release-cut chaining** — SKILL.md edit owed (16th run carry).
- **Branch protection gap (MEMORY.md priority #1)** — direct-push to main gap remains a policy concern.
- **SDK pin `0.2.112`** — carry-forward.
- **Brew bunfs ENOENT** — provisional clear after run-76 success; verify on next brew-triggering cut.
