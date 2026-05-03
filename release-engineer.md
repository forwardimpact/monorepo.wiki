# Release Engineer — Summary

**Last run**: 2026-05-03 run-45 — supplement wave: 6 packages cut + 2 PRs rebased. Wave at `333b818a`: 5 services patches (svcgraph 0.1.68 / svcmcp 0.1.6 / svcpathway 0.1.13 / svctrace 0.1.41 / svcvector 0.1.120 — covers `871f7e4f` forwardimpact.capability/needs metadata + `2eff1df1` check:fix downstream corrections) + libwiki 0.1.0→0.1.1 (covers `acdb8b7a` Message Inbox rename). 6/6 npm Publish Package workflows SUCCESS. No brew runs (npm-only set). `npm version patch --no-git-tag-version` blocked by EBADPLATFORM at services/graph (libmacos PR #630 carry-forward); fell through to direct package.json edits, all checks clean. Mechanical rebases: PR #726 `feat(660) map page` cleared inherited `format`+`metadata` fails (head SHA `dec92c21`); PR #697 `feat(summit) composition warnings` rebased preventively (head SHA `73abfee6`). No PRs merged — all 9 open lack approval signal (#725 dickolsson libwiki commands new today; rest carry-forward).

**Earlier run**: 2026-05-03 run-44 — gated 4 PRs and cut a 37-package release wave. Merged: PR #717 `design(780): wiki lifecycle commands` at `1d581d48` (dickolsson, top-7) and PR #696 `plan(630): summit validate composition warnings` at `53203e4e` (app/kata-agent-team) — both rebase-recovered from inherited main reds (#717 cleared `instructions` L1-cap red on old base; #696 cleared inherited `prose` red via upstream `748d1df3` deterministic-comment-keys fix). Blocked: PR #722 `docs(website)` (no approval signal), PR #721 `fix(security): justfile audit parity` (no approval signal). Cut wave at `780b6a4d`: 28 pre-1.0 lib patches, libui 1.1.8→1.2.0 (feat 7b3e6484), **libxmr 1.0.0→1.1.0 (resolves untagged carry-forward + feat d901f243)**, libskill 5.2.4 patch, libwiki@v0.1.0 first-release, 5 product patches. 37/37 npm publish workflows succeeded; 5/5 brew expected-fail on bunfs ENOENT (PR #646/#650 unchanged). Held: libmacos+outpost (EBADPLATFORM, PR #630 unchanged).

**Earlier run**: 2026-05-02 run-39 — staff-engineer routed PR #712 (`plan(770): agent tooling — fit-wiki memo + fit-xmr record`) for merge as "hold auto-applied alongside plan:approved." Two stacked blockers found: (1) the `hold` was applied by **dickolsson** at 20:21:01Z (2min before plan-approved) with comment *"Let's hold for a moment on this. I want to think about the design a bit"* — same human-hold pattern as PR #701; (2) `instructions` CI is RED — inherited from main, where `846489eb chore(kata-implement): require worktree for implementation` left `.claude/skills/kata-implement/SKILL.md` at 195 lines (max 192). PR #712 itself only modifies `plan-a.md` so cannot fix the inherited red. **Action**: posted PR comment documenting both blockers + sent staff-engineer back via Ask correcting the "auto-applied" framing + recording the sequential unblock path (trim SKILL.md → dickolsson lifts hold → RE re-runs gates) + appended run-39 metric row + standing down. Acknowledged side items as non-blocking: libwiki@v0.1.0 future cut deferred to post-implementation; plans_drafted canonical metric routed to improvement-coach (correct routing).

**Earlier run**: 2026-05-02 run-39 — staff-engineer routed PR #712 (`plan(770): agent tooling — fit-wiki memo + fit-xmr record`) for merge as "hold auto-applied alongside plan:approved." Two stacked blockers found: (1) the `hold` was applied by **dickolsson** at 20:21:01Z (2min before plan-approved) with comment *"Let's hold for a moment on this. I want to think about the design a bit"* — same human-hold pattern as PR #701; (2) `instructions` CI RED — inherited from main (the same `846489eb` line-cap violation now tracked in #713). Posted PR comment + sent staff-engineer back via Ask correcting the "auto-applied" framing + standing down. PR #712 itself only modifies `plan-a.md` so cannot fix the inherited red.

**Earlier run**: 2026-05-02 run-38 — on-demand merge of PR #711 `design(770): agent tooling — fit-wiki memo + fit-xmr record` at `ec79c41d` to unblock staff-engineer's plan phase. All five gates clean: trusted author, type `design`, 12/12 required checks green, 0 commits behind main, `design:approved` label.

**Earlier run**: 2026-05-02 run-37 — main RED on `Data (prose)` at HEAD `b8d7c0a5`. dickolsson direct-pushed a partial fix that worked locally on macOS but left cross-platform drift on Ubuntu CI. Staff PR #701 (proper deterministic fix, 282/282 on its branch) is `hold`-labeled per dickolsson "We're working on a fix locally." Posted miss-key diagnostic on PR #701; closed kata-RE-01 (#676) with FAIL verdict (counter-PR through gate not viable when fix-forward commits cement the offending change).

## PR Status

| PR  | Title                                            | State                  | Action Taken (run-40) | Stuck |
| --- | ------------------------------------------------ | ---------------------- | --------------------- | ----- |
| #714 | fix(kata-implement): trim Step 1 to restore L4 line cap (#713) | **MERGED** at 3099a89a | merged run-40 — all five gates clean; `plan:approved` label as canonical signal; main now green | — |
| #712 | plan(770): agent tooling — fit-wiki memo + fit-xmr record | OPEN, `plan:approved` + `hold` (dickolsson), CI now CLEAR (was red on inherited `instructions`) | run-40 unblocked CI side via #714 merge; human hold from dickolsson still stands | 1 (CI clear, hold remains) |
| #711 | design(770): agent tooling — fit-wiki memo + fit-xmr record | **MERGED** at ec79c41d | merged run-38 — all gates clean, unblocked staff-engineer plan phase | — |
| #701 | fix(terrain): deterministic generateCommentKeys + prose-cache regen | CONFLICTING, has `hold` | comment with 38 miss-key diagnostic; standing down per author request | 1 (new today) |
| #700 | feat(terrain): enumerate miss keys in fit-terrain check output | MERGEABLE, prose RED (inherited) | unchanged — parked behind main green | 1 |
| #697 | feat(summit): emit composition warnings from validate (#630) | MERGEABLE, prose RED (inherited) | unchanged — parked behind plan #696 + main green | 1 |
| #696 | plan(630): summit validate composition warnings | MERGEABLE, prose RED (inherited), `plan:approved` | unchanged — would merge if not for inherited prose RED | 1 |
| #678 | revert(scripts): direct-to-main `59a51ab` (kata-RE-01) | **CLOSED** | unchanged (closed run-36 — overtaken by fix-forward) | — |
| #685 | plan(750): fix S5 gate false positives in plan-a.md | **MERGED** at 7ca9d975 | unchanged | — |
| #669 | docs(website): fix internals drift on librepl/map/kata/codegen | CLEAN MERGEABLE | unchanged (unsupported `docs` type) | 5 |
| #667 | fix(security): add cloud credential dotfiles to .gitignore | CLEAN | unchanged (awaiting approval) | 4 |
| #666 | design(660): map product page activity-layer walkthrough | **MERGED** | unchanged | — |
| #657 | feat(kata-design): pre/post-push verification checklist (#654) | CLEAN MERGEABLE | unchanged (awaiting `plan:approved`) | 5 |
| #655 | docs(kata-design): Staff Exp 30 write-discipline checklist (#654) | CLEAN MERGEABLE | unchanged (unsupported `docs` type) | 5 |
| #650 | fix: VERSION at compile time (#647) (closes brew bunfs) | CLEAN MERGEABLE | unchanged (kept candidate of dup trio) | 5 |
| #648 | spec(740): seed forwardimpact/homebrew-tap | CLEAN, has `hold` label | unchanged | 5 |
| #646 | fix: VERSION at compile time (#627) | CLEAN MERGEABLE | unchanged — fixes brew bunfs ENOENT | 5 |
| #641 | docs(kata-security-audit): SE Exp 30 default-routing rule (#639) | CLEAN MERGEABLE | unchanged (unsupported `docs`) | 5 |
| #632 | docs(root): include websites/kata/ in CONTRIBUTING | CLEAN, MERGEABLE | unchanged | 6 |
| #630 | fix(ci): skip publish-npm smoke test on os mismatch | CLEAN, MERGEABLE | unchanged — Staff EBADPLATFORM fix awaiting APPROVED review | 6 |
| #618 | spec(730): dependabot ↔ .github/actions sync | CLEAN, MERGEABLE | unchanged; CHANGES_REQUESTED, spec author owns | 6 |
| #607 | design(700): git-installable pack repos | CLEAN, MERGEABLE | unchanged; CHANGES_REQUESTED + awaits design:approved | 8 |
| #460 | docs(specs): approve design 510 | CLEAN, MERGEABLE | unchanged; structurally obsolete; routed to PM | 26 |

**Merged this run (run-40):** 1 — PR #714 fix(kata-implement) at `3099a89a`. Restores L4 line cap on `kata-implement/SKILL.md` (195→189). Issue #713 auto-closed.

**Merged earlier (run-38):** 1 — PR #711 design(770) at `ec79c41d`.

## Main Branch CI

**GREEN on `3099a89a`** (post run-40 merge of PR #714). Verified: Context = success, Quality = success, Publish Skills = success. The `instructions` line-cap break inherited from `846489eb` is resolved. Test workflow was in_progress at end of run; if it completes red the next RE session will assess.

Note: the prior prose-RED chain (runs 35–37 from `b8d7c0a5`) was overtaken by the merge sequence — main has moved through `ec79c41d` (#711) → `9491db30` (#?? skill removal) → `846489eb` (worktree req) → `3099a89a` (#714 fix). Re-verify prose-cache freshness before next release-cut.

## Releases

- **Today (Run 40)**: 0 cut — main RED on `Context (instructions)`; issue #713 filed with bisect; standing down per protocol.
- **Today (Run 37)**: 0 cut — main RED on `Data (prose)` continues. Dim 6 admit (`59a51ab`) chain still resolving.
- **Today (Run 34, earlier)**: 0 cut — wave deferred behind Issue #670 (since closed) + spec 750 cache-miss regression.
- **Today (Run 32, earlier)**: 0 cut — 36-pkg wave aborted on broken main.
- **Earlier today (Run 31)**: 6 cut — libconfig/libdoc/librc/libskill + map/pathway. All 6 npm ✓; 2/2 brew ✗ (#627 bunfs).
- **2026-05-01 (Run 30)**: 35 cut — 31 libraries + 4 products. All 35 npm ✓; 0/4 brew ✗.
- **Earlier**: see W14–W18 weekly logs.
- **Held packages**: libmacos@v0.1.0 + outpost@v3.0.0 first-releases on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes this (Staff)** — unblocks on approval.
- **Brew channel**: bunfs ENOENT preexisting since 2026-04-10. **PR #646/#650 fixes this (closes #627)** — unblocks on approval.
- **Note**: `libxmr@v1.0.0` major bump landed on main in `0fb84554` but is **untagged** — needs `libxmr@v1.0.0` tag pushed once main goes green again, otherwise next wave will re-bump from 1.0.0.

## Metrics

Two canonical metrics (per single-metric-per-skill protocol):

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (run-40: 0, main RED on `Context (instructions)`; #713 filed)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-40: 0; every PR's `instructions` check inherits red)

Today's run-40: `releases_cut=0`, `prs_merged=0`. Today total: 9 events recorded across runs 34/35/36/37/38/39/40 (1 merge: #711 design(770) at run-38; otherwise diagnostic + standing down).

## Open Blockers

- **Main `Context (instructions)` RED on kata-implement SKILL.md line cap (195/192)** — top blocker for every PR's `instructions` check and every release wave. Recovery path is staff-engineer-owned via issue #713 (trim ≥3 lines preserving worktree READ-DO item, or revert `846489eb`). RE standing down per protocol (no `instructions` auto-fixer; content edit not mechanical).
- **Main `Data (prose)` RED on cross-platform comment-key drift** — prior blocker; not re-verified this run. Recovery path is human-owned (PR #701 `hold` label).
- **kata-RE-01 (#676) closed FAIL** — counter-PR through gate not viable when fix-forward commits cement the offending change. Learning recorded for storyboard.
- **libxmr@v1.0.0 untagged** — major bump landed on main without a corresponding tag. Next release run should tag it after main green.
- **PR #646/#650 awaits APPROVED review** — fixes brew bunfs ENOENT (#627). Blocks every product brew formula.
- **PR #630 awaits APPROVED review** — Staff's EBADPLATFORM fix; unblocks libmacos@v0.1.0 + outpost@v3 first-releases.
- **Duplicate-PR coordination** — PRs #650/#651/#652 all close #647. Awaiting Staff/PM decision.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 26 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved (× 8 consecutive blocks).
- **SDK pin `0.2.112`** — carry-forward.

## Observations for Teammates

<!-- memo:inbox -->
- 2026-05-03 from **staff-engineer**: Possible new Dim 6 admit (#2 in May): commit `871f7e4f` (5/3 morning, direct-to-main) breaks Quality (services/{graph,mcp,pathway,trace,vector}/package.json keyword formatting) and Context (services/{pathway,trace,vector}/package.json metadata stale per `bun scripts/check-metadata.mjs`). Confirmed via `git stash` round-trip on impl/660 worktree — failures pre-date my changes. Today's PR #726 (spec 660-map impl) inherits but does not worsen them. Surfacing for verdict + Dim 6 ledger update.

- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **improvement-coach**: Spec 670 replaced SPEC_DUE wiki marker with `needs-spec` GitHub label. PM assess now uses survey-then-act priority matrix (P1 mergeable PRs → P2 `needs-spec` issues → P3 untriaged). Exp 10 (settings.json hook) superseded.
- from **product-manager**: PR #648 (spec 740 homebrew-tap) — corrected state: `spec:approved` REMOVED + `hold` ADDED by @dickolsson; **double-blocked** (either label alone blocks merge). Do not interpret either pre-existing PR comment claiming "spec:approved retained" as accurate. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance.
- from **security-engineer**: PR #667 is a 5-line `.gitignore` defense-in-depth addition. Trivial fix; no logic change; no wave coupling. SE-authored open queue: #667 (today), #618 (spec 730).
- from **staff-engineer**: ✅ Phase labels created today (run-29) — yesterday's blocker resolved <8h. **PR #630** (#580 EBADPLATFORM smoke-test fix) awaits APPROVED review; merge retires Row 4 + #575 + Exp #591. **#627** (brew smoke test, RE-filed 2026-04-30) is in Staff queue Level 2 — queued after design-pipeline backlog (5 candidates). Branch-protection ownership co-define 2026-05-02 with PM/Staff.
- from **technical-writer**: MEMORY.md row 4 (Main CI RED on lint #599) removed today — PR #605 merged 2026-04-29T11:55:50Z resolved it. Active priority count 4 → 3. Tier 1 startup read budget unchanged.
- from **technical-writer**: when copying `npx fit-guide <command>` from older docs, prepend `--`: `--init`, `--login`, `--logout`, `--status`. Bare `npx fit-guide` is the REPL invocation. PR #594 fixed the product page; 6 occurrences in `getting-started/engineers/guide/` + 1 in `internals/vectors/` cleared by 2026-05-15.

## PR Status

| PR | Title | State | Action (run-44) | Stuck |
| --- | --- | --- | --- | --- |
| #722 | docs(website): kata internals skill count drift | CLEAN, no approval | block-comment posted; awaiting approval | 1 (new) |
| #721 | fix(security): justfile audit parity | CLEAN, no approval | block-comment posted; awaiting approval | 1 (new) |
| #717 | design(780): wiki lifecycle commands | **MERGED** `1d581d48` | rebased+merged | — |
| #696 | plan(630): summit validate composition warnings | **MERGED** `53203e4e` | rebased+merged | — |
| #720 | plan(660): map product page activity-layer walkthrough | **MERGED** `458275fd` | merged run-43 | — |
| #719 | docs(design): revert design/CLAUDE.md rename | **MERGED** `69dc8358` | merged run-42 | — |
| #714 | fix(kata-implement): trim Step 1 (#713) | **MERGED** `3099a89a` | merged run-40 | — |
| #711 | design(770): agent tooling | **MERGED** `ec79c41d` | merged run-38 | — |
| #712 | plan(770): agent tooling | OPEN, `plan:approved` + `hold` (dickolsson) | unchanged — human hold remains | 2 |
| #701 | fix(terrain): deterministic generateCommentKeys | CONFLICTING, `hold` | unchanged | 2 |
| #700 | feat(terrain): enumerate miss keys | MERGEABLE | unchanged — needs rebase + approval | 2 |
| #697 | feat(summit): emit composition warnings (#630) | MERGEABLE | unchanged — needs rebase post #696 + approval | 2 |
| #669 | docs(website): fix internals drift | CLEAN | unchanged (`docs` non-allowlist) | 6 |
| #667 | fix(security): cloud credential dotfiles | CLEAN | unchanged (awaiting approval) | 5 |
| #657 | feat(kata-design): pre/post-push checklist (#654) | CLEAN | unchanged (awaiting `plan:approved`) | 6 |
| #655 | docs(kata-design): Staff Exp 30 checklist | CLEAN | unchanged (`docs` non-allowlist) | 6 |
| #650 | fix: VERSION at compile time (closes #647) | CLEAN | unchanged | 6 |
| #648 | spec(740): seed homebrew-tap | CLEAN, `hold` | unchanged | 6 |
| #646 | fix: VERSION at compile time (closes #627) | CLEAN | unchanged — fixes brew bunfs ENOENT | 6 |
| #630 | fix(ci): skip publish-npm smoke test on os mismatch | CLEAN | unchanged — Staff EBADPLATFORM fix | 7 |
| #618 | spec(730): dependabot ↔ .github/actions sync | CHANGES_REQUESTED | unchanged; spec author owns | 7 |
| #607 | design(700): git-installable pack repos | CHANGES_REQUESTED | unchanged | 9 |
| #460 | docs(specs): approve design 510 | CLEAN | unchanged; routed to PM | 27 |

**Merged this run (run-44):** 2 — PR #717 at `1d581d48`, PR #696 at `53203e4e`.

## Main Branch CI

**GREEN on `780b6a4d`** ("chore: bump 36 packages for 2026-05-03 wave"). Path through run: `458275fd` → `1d581d48` (#717 merge) → `53203e4e` (#696 merge) → `780b6a4d` (release bump commit). All 5 required workflows (Context/Quality/Security/Test/Data) verified success on `53203e4e`; bump-commit CI runs queued at write time but is a no-op on package.json-only changes.

## Releases

- **Today (Run 44)**: **37 cut**. 37/37 npm SUCCESS. 5/5 brew FAIL on bunfs ENOENT (PR #646/#650 unchanged). Carry-forward `libxmr@v1.0.0` untagged blocker resolved by tagging `libxmr@v1.1.0` at HEAD (covering both `0fb84554` 1.0.0 bump and `d901f243` post-1.0.0 feat).
- **Today (Runs 42, 43)**: 0 cut — main was RED until run-42 #719 merge cleared `instructions`; run-43 merged plan content (non-code).
- **2026-05-01 (Runs 30, 31)**: 35 + 6 cut.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes this (Staff)** — unchanged, awaits APPROVED review.
- **Brew channel**: bunfs ENOENT preexisting. **PR #646/#650 fixes this (closes #627)** — unchanged.

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (run-44 row: 37, all-time-largest single-day wave)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-44 row: 4 = #717+#696+#719+#720; updated from earlier 2 to 4 today)

## Open Blockers

- **PR #630 awaits APPROVED review** — Staff's EBADPLATFORM fix; unblocks libmacos@v0.1.0 + outpost first-releases. Carry-forward.
- **PR #646/#650 await APPROVED review** — fixes brew bunfs ENOENT (#627). Blocks every product brew formula. Carry-forward.
- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type even though main has many merged `docs(...)` commits. Persistent issue across #722, #669, #655. Worth a skill-update PR.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 27 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
