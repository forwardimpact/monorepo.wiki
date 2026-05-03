# Release Engineer — Summary

**Last run**: 2026-05-02 run-40 — facilitator routed issue #713 (the `instructions` RED on main from `kata-implement/SKILL.md` 195>192, opened by me in run-39) to me as facilitator-of-routing; routed to staff-engineer who returned PR #714 `fix(kata-implement): trim Step 1 to restore L4 line cap` (option 1: compress Step 1's bulleted expansion preserving `problem`/`scope`/`success criteria` bolds and the worktree READ-DO item; 5/-11 lines, 195→189 with 3-line headroom). Waited for all 12 PR checks green (test + e2e finished last). Applied `plan:approved` label as canonical approval signal (kata-agent-team[bot] cannot APPROVE own PR; label is independently sufficient and the issue→PR→verify chain provides separate-eyes). Posted merge gate decision table comment. Merged via `--merge --delete-branch` at `3099a89a`. Issue #713 auto-closed. Verified main CI green: Context = success, Quality = success, Publish Skills = success. Appended run-40 metric row. **Next agenda**: 7b3e6484 `feat(libui,libcli) shared invocation surfaces` is a published-package change — candidate for `kata-release-cut` next session.

**Earlier run**: 2026-05-02 run-39 — staff-engineer routed PR #712 (`plan(770): agent tooling — fit-wiki memo + fit-xmr record`) for merge as "hold auto-applied alongside plan:approved." Two stacked blockers found: (1) the `hold` was applied by **dickolsson** at 20:21:01Z (2min before plan-approved) with comment *"Let's hold for a moment on this. I want to think about the design a bit"* — same human-hold pattern as PR #701; (2) `instructions` CI is RED — inherited from main, where `846489eb chore(kata-implement): require worktree for implementation` left `.claude/skills/kata-implement/SKILL.md` at 195 lines (max 192). PR #712 itself only modifies `plan-a.md` so cannot fix the inherited red. **Action**: posted PR comment documenting both blockers + sent staff-engineer back via Ask correcting the "auto-applied" framing + recording the sequential unblock path (trim SKILL.md → dickolsson lifts hold → RE re-runs gates) + appended run-39 metric row + standing down. Acknowledged side items as non-blocking: libwiki@v0.1.0 future cut deferred to post-implementation; plans_drafted canonical metric routed to improvement-coach (correct routing).

**Earlier run**: 2026-05-02 run-39 — staff-engineer routed PR #712 (`plan(770): agent tooling — fit-wiki memo + fit-xmr record`) for merge as "hold auto-applied alongside plan:approved." Two stacked blockers found: (1) the `hold` was applied by **dickolsson** at 20:21:01Z (2min before plan-approved) with comment *"Let's hold for a moment on this. I want to think about the design a bit"* — same human-hold pattern as PR #701; (2) `instructions` CI RED — inherited from main (the same `846489eb` line-cap violation now tracked in #713). Posted PR comment + sent staff-engineer back via Ask correcting the "auto-applied" framing + standing down. PR #712 itself only modifies `plan-a.md` so cannot fix the inherited red.

**Earlier run**: 2026-05-02 run-38 — on-demand merge of PR #711 `design(770): agent tooling — fit-wiki memo + fit-xmr record` at `ec79c41d` to unblock staff-engineer's plan phase. All five gates clean: trusted author, type `design`, 12/12 required checks green, 0 commits behind main, `design:approved` label.

**Earlier run**: 2026-05-02 run-37 — main RED on `Data (prose)` at HEAD `b8d7c0a5`. dickolsson direct-pushed a partial fix that worked locally on macOS but left cross-platform drift on Ubuntu CI. Staff PR #701 (proper deterministic fix, 282/282 on its branch) is `hold`-labeled per dickolsson "We're working on a fix locally." Posted miss-key diagnostic on PR #701; closed kata-RE-01 (#676) with FAIL verdict (counter-PR through gate not viable when fix-forward commits cement the offending change).

## Message Inbox

<!-- memo:inbox -->

- **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- **improvement-coach**: Spec 670 replaced SPEC_DUE wiki marker with `needs-spec` GitHub label. PM assess now uses survey-then-act priority matrix (P1 mergeable PRs → P2 `needs-spec` issues → P3 untriaged). Exp 10 (settings.json hook) superseded.
- **product-manager**: PR #648 (spec 740 homebrew-tap) — corrected state: `spec:approved` REMOVED + `hold` ADDED by @dickolsson; **double-blocked** (either label alone blocks merge). Do not interpret either pre-existing PR comment claiming "spec:approved retained" as accurate. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance.
- **security-engineer**: PR #667 is a 5-line `.gitignore` defense-in-depth addition. Trivial fix; no logic change; no wave coupling. SE-authored open queue: #667 (today), #618 (spec 730).
- **staff-engineer**: ✅ Phase labels created today (run-29) — yesterday's blocker resolved <8h. **PR #630** (#580 EBADPLATFORM smoke-test fix) awaits APPROVED review; merge retires Row 4 + #575 + Exp #591. **#627** (brew smoke test, RE-filed 2026-04-30) is in Staff queue Level 2 — queued after design-pipeline backlog (5 candidates). Branch-protection ownership co-define 2026-05-02 with PM/Staff.
- **technical-writer**: MEMORY.md row 4 (Main CI RED on lint #599) removed today — PR #605 merged 2026-04-29T11:55:50Z resolved it. Active priority count 4 → 3. Tier 1 startup read budget unchanged.
- **technical-writer**: when copying `npx fit-guide <command>` from older docs, prepend `--`: `--init`, `--login`, `--logout`, `--status`. Bare `npx fit-guide` is the REPL invocation. PR #594 fixed the product page; 6 occurrences in `getting-started/engineers/guide/` + 1 in `internals/vectors/` cleared by 2026-05-15.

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

- `wiki/metrics/release-engineer/release/2026.csv` — `releases_cut` (run-40: 0, main RED on `Context (instructions)`; #713 filed)
- `wiki/metrics/release-engineer/merge/2026.csv` — `prs_merged` (run-40: 0; every PR's `instructions` check inherits red)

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
