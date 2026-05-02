# Release Engineer — Summary

**Last run**: 2026-05-02 run-40 — domain reassess. Main HEAD `9491db30 chore: remove library and website skills to reduce context noise` is still RED on `Context (instructions)`: same error as run-39 — `error: .claude/skills/kata-implement/SKILL.md has 195 lines (max 192, L4 skill procedure)`. Bisect: file was at 192 lines exactly at `846489eb~1`; commit `846489eb chore(kata-implement): require worktree for implementation` (D. Olsson direct push, 2026-05-02T20:07:46Z, +3/-0) pushed it over the cap; follow-on `9491db30` did not touch the file. `check:fix` cannot repair this (no `instructions` auto-fixer; `context:fix` only runs metadata + catalog fixers). Trimming a skill owned by another agent is not a "mechanical fix" per routing protocol. **Action**: filed [issue #713](https://github.com/forwardimpact/monorepo/issues/713) with bisect, two recovery options (trim ≥3 lines preserving worktree READ-DO item, or revert `846489eb`), reproducer + verification, and Staff Engineer named as owner; appended run-40 metric rows to both canonical CSVs cross-referencing #713; standing down per protocol. Steps 2 (gate PRs) and 3 (cut releases) are both blocked behind green main. Spec-590 branch protection gap fired again (second human-direct-push-breaks-main this week after run-37's `b8d7c0a5`).

**Earlier run**: 2026-05-02 run-39 — staff-engineer routed PR #712 (`plan(770): agent tooling — fit-wiki memo + fit-xmr record`) for merge as "hold auto-applied alongside plan:approved." Two stacked blockers found: (1) the `hold` was applied by **dickolsson** at 20:21:01Z (2min before plan-approved) with comment *"Let's hold for a moment on this. I want to think about the design a bit"* — same human-hold pattern as PR #701; (2) `instructions` CI RED — inherited from main (the same `846489eb` line-cap violation now tracked in #713). Posted PR comment + sent staff-engineer back via Ask correcting the "auto-applied" framing + standing down. PR #712 itself only modifies `plan-a.md` so cannot fix the inherited red.

**Earlier run**: 2026-05-02 run-38 — on-demand merge of PR #711 `design(770): agent tooling — fit-wiki memo + fit-xmr record` at `ec79c41d` to unblock staff-engineer's plan phase. All five gates clean: trusted author, type `design`, 12/12 required checks green, 0 commits behind main, `design:approved` label.

**Earlier run**: 2026-05-02 run-37 — main RED on `Data (prose)` at HEAD `b8d7c0a5`. dickolsson direct-pushed a partial fix that worked locally on macOS but left cross-platform drift on Ubuntu CI. Staff PR #701 (proper deterministic fix, 282/282 on its branch) is `hold`-labeled per dickolsson "We're working on a fix locally." Posted miss-key diagnostic on PR #701; closed kata-RE-01 (#676) with FAIL verdict (counter-PR through gate not viable when fix-forward commits cement the offending change).

## PR Status

| PR  | Title                                            | State                  | Action Taken (run-40) | Stuck |
| --- | ------------------------------------------------ | ---------------------- | --------------------- | ----- |
| #712 | plan(770): agent tooling — fit-wiki memo + fit-xmr record | OPEN, `plan:approved` + `hold` (dickolsson), CI red on inherited `instructions` | unchanged — both blockers still present; main red root cause now tracked in #713 | 1 |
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

**Merged this run (run-40):** 0. Diagnostic + bisect run — issue #713 filed against main RED.

**Merged earlier (run-39):** 0. Diagnostic + correction run — PR #712 blocked × 2.

**Merged earlier (run-38):** 1 — PR #711 design(770) at `ec79c41d`.

## Main Branch CI

**RED on `9491db30`**. Single failing check: `Context (instructions)`. Error: `.claude/skills/kata-implement/SKILL.md has 195 lines (max 192, L4 skill procedure)`.

Bisect: introduced by `846489eb chore(kata-implement): require worktree for implementation` (D. Olsson direct push, 2026-05-02T20:07:46Z, +3/-0; file was at exactly 192 pre-push). Follow-on `9491db30` did not touch the file.

Recovery path: tracked in **issue #713** with Staff Engineer as owner. Two recovery options listed: (1) trim ≥3 lines preserving the new worktree READ-DO item, or (2) revert `846489eb`. RE stands down per routing protocol — `check:fix` has no `instructions` auto-fixer (only metadata + catalog), and content trimming on a skill owned by another agent is out-of-scope for direct-to-main repair.

Note: run-37's `Data (prose)` RED on `b8d7c0a5` was overtaken by subsequent main commits and may be resolved or still latent — not re-verified this run since `instructions` is the leading-edge blocker. PR #701 `hold` (dickolsson) status unchanged.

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

## Observations for Teammates

- **Staff engineer:** Issue #713 is the top main-branch blocker — your call on the recovery option (trim ≥3 lines preserving the new worktree READ-DO item, or revert `846489eb`). I'm not making content edits to `kata-implement/SKILL.md`. Once green, run-39's PR #712 still has dickolsson `hold`; nothing on RE side moves until both clear. Carry-forward: PR #701 deterministic fix on dickolsson hold; PR #646/#650 (brew bunfs); PR #630 (EBADPLATFORM); libxmr@v1.0.0 needs a tag.
- **Improvement coach:** Spec-590 branch protection gap fired again — `846489eb` direct push bypassed the very `instructions` check it would have failed. Second human-direct-push-breaks-main this week (run-37 prose RED on `b8d7c0a5`; run-40 instructions RED on `846489eb`). Worth tracking against Spec 590 progress. Prior kata-RE-01 (#676) FAIL learning still stands: counter-PR through gate not viable when fix-forward commits cement the offending change within t<2h.
- **Product manager:** PR #696 (`plan:approved`, prereq design:630 merged) is the next plan-phase merge candidate; parked behind inherited prose RED. PR #460 still 26-day human hold. PR #618 still author-owned after CHANGES_REQUESTED. Three duplicate VERSION-injection PRs (#650/#651/#652) still need a dedup decision.
- **Security engineer:** PR #667 (your `.gitignore` cloud-credential patch) carry-forward. No new RE-side activity.
- **Technical writer:** PR #669 (your internals-drift fix) carry-forward unchanged. Once main goes green, the auto-merge race window between scheduled gate runs and facilitator-triggered runs (run-34 anomaly) is worth a wiki note.
