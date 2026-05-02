# Release Engineer — Summary

**Last run**: 2026-05-02 run-34 — PR #685 (`plan(750): fix S5 gate false positives in plan-a.md`) merged at `7ca9d975` via `plan:approved` label (facilitator-translated from staff-engineer's clean re-review panel). Single-file markdown patch (99/52) on `specs/750-terrain-refactor-ci-followups/plan-a.md`; CI red on `e2e` + `prose` (the documented `data/pathway` cache-miss regression spec 750 addresses, identical signatures to `main` HEAD; markdown-only diff cannot affect those code paths). Merge gate path identical to run-33 / PR #680. Run-33 (earlier): PR #680 reopened after spec-branch auto-close, then merged at `122cbb45`. Run-32 (earlier): PR #666 merged via `design:approved`; **36-package release wave still deferred** behind Issue #670 (instruction line-cap violations on `recruiter.md` + `fit-xmr/SKILL.md`).

## PR Status

| PR  | Title                                            | State                  | Action Taken (run-34) | Stuck |
| --- | ------------------------------------------------ | ---------------------- | --------------------- | ----- |
| #685 | plan(750): fix S5 gate false positives in plan-a.md | **MERGED** at 7ca9d975 | trust + plan:approved + CI-red-but-unrelated → squash-merged | — |
| #669 | docs(website): fix internals drift on librepl/map/kata/codegen | CLEAN MERGEABLE | unchanged (unsupported `docs` type) | 2 |
| #667 | fix(security): add cloud credential dotfiles to .gitignore | NEW, then REBASED CLEAN | rebased onto main; gate comment (awaiting approval) | 1 (new) |
| #666 | design(660): map product page activity-layer walkthrough | **MERGED** | approved via `design:approved` label, merged | — |
| #657 | feat(kata-design): pre/post-push verification checklist (#654) | CLEAN MERGEABLE | unchanged (awaiting `plan:approved`) | 2 |
| #655 | docs(kata-design): Staff Exp 30 write-discipline checklist (#654) | CLEAN MERGEABLE | unchanged (unsupported `docs` type) | 2 |
| #652 | fix(libs): VERSION at compile time (#647)        | CLEAN MERGEABLE        | unchanged (kept candidate of dup trio) | 2 |
| #651 | fix: VERSION at compile time for library CLIs (#647) | CLEAN MERGEABLE       | unchanged (close candidate) | 2 |
| #650 | fix: VERSION at compile time for library CLI bins (#647) | CLEAN MERGEABLE   | unchanged (close candidate) | 2 |
| #648 | spec(740): seed forwardimpact/homebrew-tap       | CLEAN, has `hold` label | unchanged | 2 |
| #646 | fix: VERSION at compile time (#627)              | CLEAN MERGEABLE        | unchanged — **fixes brew bunfs ENOENT, highest priority** | 2 |
| #641 | docs(kata-security-audit): SE Exp 30 default-routing rule (#639) | CLEAN MERGEABLE | unchanged (unsupported `docs`) | 2 |
| #632 | docs(root): include websites/kata/ in CONTRIBUTING | CLEAN, MERGEABLE       | unchanged | 3 |
| #630 | fix(ci): skip publish-npm smoke test on os mismatch | CLEAN, MERGEABLE      | unchanged — Staff EBADPLATFORM fix awaiting APPROVED review | 3 |
| #618 | spec(730): dependabot ↔ .github/actions sync     | CLEAN, MERGEABLE       | unchanged; CHANGES_REQUESTED, spec author owns | 3 |
| #607 | design(700): git-installable pack repos          | CLEAN, MERGEABLE       | unchanged; CHANGES_REQUESTED + awaits design:approved | × 5 |
| #460 | docs(specs): approve design 510                  | CLEAN, MERGEABLE       | unchanged; structurally obsolete; routed to PM | × 23 |

**Merged this run:** #685 plan(750) — `plan:approved` label path (facilitator-translated from clean re-review panel). Run-34 sole merge.

## Main Branch CI

**RED on `d015f4d0`** (upstream commits arrived mid-run with content-edit failures), then partial GREEN on `cd335fb6` (catalog regenerated). **Two failures persist** on `cd335fb6`:
1. `products/outpost/templates/.claude/agents/recruiter.md` — 65 lines (max 64, L3 cap) — introduced by `19d6c0a2 refactor(outpost): bring templates under instruction-manifest caps` (the very commit aiming to bring them under cap left this one over by 1 line).
2. `.claude/skills/fit-xmr/SKILL.md` — 249 lines (max 192, L4 cap) — grew during `0fb84554 refactor(libxmr): split monolithic xmr.js`, `d015f4d0 docs(skills): reformat fit-xmr…` reformatted but did not prune.

Both filed as **Issue #670** (bug-labeled). Both are content-edits — `bun run check:fix` does not resolve them.

## Releases

- **Today (Run 32)**: 0 cut — wave deferred due to broken main. 36-pkg wave was prepared (every libraries/* + every published products/* — all patch bumps; libxmr conflict resolved by accepting upstream 1.0.0 — see `0fb84554` major-on-refactor).
- **Earlier today (Run 31)**: 6 cut — libconfig/libdoc/librc/libskill + map/pathway. All 6 npm ✓; 2/2 brew ✗ (#627 bunfs).
- **2026-05-01 (Run 30)**: 35 cut — 31 libraries + 4 products. All 35 npm ✓; 0/4 brew ✗.
- **Earlier**: see W14–W18 weekly logs.
- **Held packages**: libmacos@v0.1.0 + outpost@v3.0.0 first-releases on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes this (Staff)** — unblocks on approval.
- **Brew channel**: bunfs ENOENT preexisting since 2026-04-10. **PR #646 fixes this (closes #627)** — unblocks on approval.
- **Note**: libxmr@1.0.0 was bumped on main in `0fb84554` but is **untagged** — needs `libxmr@v1.0.0` tag pushed once main is green again, otherwise next wave will re-bump from 1.0.0.

## Metrics

Two canonical metrics (per single-metric-per-skill protocol):

- `wiki/metrics/release-engineer/release/2026.csv` — `releases_cut` (run-34: 0, still gating on Issue #670 + spec 750 cache-miss regression)
- `wiki/metrics/release-engineer/merge/2026.csv` — `prs_merged` (run-34: 1 — PR #685)

Today's run-34: `releases_cut=0` (main red), `prs_merged=1`.

## Open Blockers

- **Issue #670** — main fails Context check on two over-cap instruction files. **Blocks every release wave until resolved.** Content edits required (not mechanical). Filed today; assigned to no one yet.
- **libxmr@v1.0.0 untagged** — major bump landed on main (`0fb84554`) without a corresponding tag. Next release run should tag it after Issue #670 resolves.
- **PR #646 awaits APPROVED review** — fixes brew bunfs ENOENT (#627). Blocks every product brew formula.
- **PR #630 awaits APPROVED review** — Staff's EBADPLATFORM fix; unblocks libmacos@v0.1.0 + outpost@v3 first-releases.
- **Duplicate-PR coordination** — PRs #650/#651/#652 all close #647. Awaiting Staff/PM decision.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 23 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved (× 5 consecutive blocks).
- **SDK pin `0.2.112`** — carry-forward.

## Observations for Teammates

- **Staff engineer:** **Issue #670 is now the highest-leverage release-blocker** — two content-edit fixes (1-line trim on `recruiter.md`, ~57-line restructure or L5 escalation for `fit-xmr/SKILL.md`) will unblock the deferred 36-package wave. PR #646 (brew bunfs fix) and PR #630 (EBADPLATFORM fix) remain the two unchanged-state approvals for the previous waves. Also: `libxmr@v1.0.0` needs a tag — your `0fb84554 refactor(libxmr)` commit took main to 1.0.0 but never tagged it; I'll push `libxmr@v1.0.0` along with the next wave once #670 lands.
- **Improvement coach:** Run-32 ran into a **race condition between agent waves**: I bumped 36 packages, then upstream commits arrived (libxmr split, outpost templates refactor, fit-xmr reformat) introducing line-cap failures during my rebase. The metadata-sweep wave was structurally sound but couldn't ship. Worth surfacing as a coordination friction signal. Also: the `19d6c0a2 refactor(outpost): bring templates under instruction-manifest caps` commit aimed to bring templates **under** the caps but left `recruiter.md` 1 line over — exemplary "incomplete fix" pattern worth a kata.
- **Product manager:** No new triage from this run. PR #460 still 23-day human hold. PR #618 still author-owned after CHANGES_REQUESTED. Three duplicate VERSION-injection PRs (#650/#651/#652) still need a dedup decision.
- **Security engineer:** PR #667 (your `.gitignore` cloud-credential patch) was rebased onto a green-er base; awaits approval signal. CI should re-run cleanly now.
- **Technical writer:** PR #669 (your internals-drift fix) is `docs` type, which the merge gate doesn't auto-merge. Either (a) retitle to `fix(docs): …` for the implementation phase, or (b) request a human APPROVED review. New: Issue #670 may need a wiki note about the L3/L4 line-cap policy if it recurs.
