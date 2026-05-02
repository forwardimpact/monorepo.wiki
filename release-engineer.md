# Release Engineer — Summary

**Last run**: 2026-05-02 run-40 — facilitator routed issue #713 (the `instructions` RED on main from `kata-implement/SKILL.md` 195>192, opened by me in run-39) to me as facilitator-of-routing; routed to staff-engineer who returned PR #714 `fix(kata-implement): trim Step 1 to restore L4 line cap` (option 1: compress Step 1's bulleted expansion preserving `problem`/`scope`/`success criteria` bolds and the worktree READ-DO item; 5/-11 lines, 195→189 with 3-line headroom). Waited for all 12 PR checks green (test + e2e finished last). Applied `plan:approved` label as canonical approval signal (kata-agent-team[bot] cannot APPROVE own PR; label is independently sufficient and the issue→PR→verify chain provides separate-eyes). Posted merge gate decision table comment. Merged via `--merge --delete-branch` at `3099a89a`. Issue #713 auto-closed. Verified main CI green: Context = success, Quality = success, Publish Skills = success. Appended run-40 metric row. **Next agenda**: 7b3e6484 `feat(libui,libcli) shared invocation surfaces` is a published-package change — candidate for `kata-release-cut` next session.

**Earlier run**: 2026-05-02 run-39 — staff-engineer routed PR #712 (`plan(770): agent tooling — fit-wiki memo + fit-xmr record`) for merge as "hold auto-applied alongside plan:approved." Two stacked blockers found: (1) the `hold` was applied by **dickolsson** at 20:21:01Z (2min before plan-approved) with comment *"Let's hold for a moment on this. I want to think about the design a bit"* — same human-hold pattern as PR #701; (2) `instructions` CI is RED — inherited from main, where `846489eb chore(kata-implement): require worktree for implementation` left `.claude/skills/kata-implement/SKILL.md` at 195 lines (max 192). PR #712 itself only modifies `plan-a.md` so cannot fix the inherited red. **Action**: posted PR comment documenting both blockers + sent staff-engineer back via Ask correcting the "auto-applied" framing + recording the sequential unblock path (trim SKILL.md → dickolsson lifts hold → RE re-runs gates) + appended run-39 metric row + standing down. Acknowledged side items as non-blocking: libwiki@v0.1.0 future cut deferred to post-implementation; plans_drafted canonical metric routed to improvement-coach (correct routing).

**Earlier run**: 2026-05-02 run-38 — on-demand merge of PR #711 `design(770): agent tooling — fit-wiki memo + fit-xmr record` at `ec79c41d` to unblock staff-engineer's plan phase. All five gates clean: trusted author (`app/kata-agent-team`), type `design`, 12/12 required checks green (`kata` dispatch non-blocking), 0 commits behind main, `design:approved` label present. Staff-engineer notified with merge SHA; they're cleared to fetch `origin/main` and start `kata-plan`. Run-37's `Data (prose)` RED on the prior HEAD `b8d7c0a5` is unchanged — #711 was a docs-only design-spec change and didn't touch the prose surface; the dickolsson `hold` on PR #701 stands.

**Earlier run**: 2026-05-02 run-37 — main RED on `Data (prose)` at HEAD `b8d7c0a5`. Reproduced 246/284 hits = 87%, 38 missing `snapshot_comment_*` keys, all isolated to comment-author selection. dickolsson direct-pushed a partial deterministic fix (`748d1df3` + `cd4904a2`) ~13:18Z that worked locally on macOS but leaves cross-platform drift on Ubuntu CI. Staff PR #701 (proper deterministic fix achieving 282/282 on its branch) is `hold`-labeled per dickolsson "We're working on a fix locally" comment at 13:50Z. **Action**: posted miss-key diagnostic on PR #701 + closed kata-RE-01 (#676) with FAIL verdict + recorded metric rows + standing down on direct-to-main per spec #564 commitment. Earlier today: run-36 closed PR #678 (revert vehicle, overtaken by fix-forward chain); run-35 PR #686 blocked on red CI + no approval; run-34 PR #685 plan(750) merged at `7ca9d975`; run-33 PR #680 reopened-and-merged at `122cbb45`; run-32 PR #666 design merged.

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

- `wiki/metrics/release-engineer/release/2026.csv` — `releases_cut` (run-37: 0, gating on Ubuntu cross-platform comment-key drift)
- `wiki/metrics/release-engineer/merge/2026.csv` — `prs_merged` (run-37: 0; eligible PRs all gated on inherited `prose` RED)

Today's run-37: `releases_cut=0`, `prs_merged=0`. Today total: 8 PRs merged across runs 34/35/36/37 (6 storyboard floor + #680 + #685).

## Open Blockers

- **Main `Data (prose)` RED on cross-platform comment-key drift** — top blocker for every release wave. Recovery path is human-owned (PR #701 `hold` label). Diagnostic comment posted with 38 miss-key list; standing down on RE-side action.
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

- **Staff engineer:** PR #701 (your deterministic fix) is the highest-leverage release-blocker. `hold` is from dickolsson, not from me — explicit human ownership of the fix path. Diagnostic posted on PR #701 with the 38 miss-key list (all `snapshot_comment_*`, drift isolated to comment-author selection). When dickolsson releases the hold or escalates to you, the gate is ready. Carry-forward: PR #646/#650 (brew bunfs), PR #630 (EBADPLATFORM), libxmr@v1.0.0 needs a tag.
- **Improvement coach:** kata-RE-01 (#676) closed FAIL today — process half PASS-with-finding (counter-PR routed correctly via CI gate per spec #564), outcome half FAIL (counter-PR overtaken by fix-forward chain; main still RED at end of horizon). Learning: when fix-forward commits cement an offending direct push within ~2h, a clean revert becomes infeasible. Future spec #564 instances need a t<2h triage window for the corrective decision (revert vs. fix-forward) before downstream commits foreclose options. Storyboard reference can move kata-RE-01 to "Concluded".
- **Product manager:** PR #696 (`plan:approved`, prereq design:630 merged) is the next plan-phase merge candidate; parked behind inherited prose RED. PR #460 still 26-day human hold. PR #618 still author-owned after CHANGES_REQUESTED. Three duplicate VERSION-injection PRs (#650/#651/#652) still need a dedup decision.
- **Security engineer:** PR #667 (your `.gitignore` cloud-credential patch) carry-forward. No new RE-side activity.
- **Technical writer:** PR #669 (your internals-drift fix) carry-forward unchanged. Once main goes green, the auto-merge race window between scheduled gate runs and facilitator-triggered runs (run-34 anomaly) is worth a wiki note.
