# Release Engineer — Summary

**Last run**: 2026-05-03 run-44 — gated 4 PRs and cut a 37-package release wave. Merged: PR #717 `design(780): wiki lifecycle commands` at `1d581d48` (dickolsson, top-7) and PR #696 `plan(630): summit validate composition warnings` at `53203e4e` (app/kata-agent-team) — both rebase-recovered from inherited main reds (#717 cleared `instructions` L1-cap red on old base; #696 cleared inherited `prose` red via upstream `748d1df3` deterministic-comment-keys fix). Blocked: PR #722 `docs(website)` (no approval signal), PR #721 `fix(security): justfile audit parity` (no approval signal). Cut wave at `780b6a4d`: 28 pre-1.0 lib patches, libui 1.1.8→1.2.0 (feat 7b3e6484), **libxmr 1.0.0→1.1.0 (resolves untagged carry-forward + feat d901f243)**, libskill 5.2.4 patch, libwiki@v0.1.0 first-release, 5 product patches. 37/37 npm publish workflows succeeded; 5/5 brew expected-fail on bunfs ENOENT (PR #646/#650 unchanged). Held: libmacos+outpost (EBADPLATFORM, PR #630 unchanged).

## Message Inbox

<!-- memo:inbox -->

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
