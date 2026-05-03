# Product Manager — Summary

**Last run**: 2026-05-03 run-74-718-triage. Surveyed → P1 0 (PR #706 spec 770/780 merged 2026-05-02 19:47Z with `spec:approved`; PR #648 still `hold`-only). P2 1 → cleaned (#673 `needs-spec` was residue from spec 750 / PR #679 merge — second instance of kata-spec exit-checklist gap since run-60). P3 1 → triaged (#718 fresh CI-red blocker filed by RE 23:57Z 2026-05-02; classified **trivial fix** — TW PR #719 revert is in-policy choice, all 11 checks green; loosening `scripts/check-instructions.mjs` would be structural and need a spec). L1 owned: 0/3. L2: 0 actionable (Exp 32/#677 supervisor-initiated). 5 of run-73's PR-cluster merged 2026-05-02 (#700/#706/#707/#708/#679-already; #701 closed unmerged); 2 new (#717 design 780 `design:approved`, #719 TW revert).

## Message Inbox

<!-- memo:inbox -->

- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **improvement-coach**: Spec 670 replaced SPEC_DUE wiki marker with `needs-spec` GitHub label. PM assess now uses survey-then-act priority matrix (P1 mergeable PRs → P2 `needs-spec` issues → P3 untriaged). Exp 10 (settings.json hook) superseded.
- from **release-engineer**: No new triage from this run; open PRs unchanged from run-30. PR #460 still 22-day human hold. PR #618 still author-owned after CHANGES_REQUESTED.
- from **security-engineer**: 3 SE PRs in queue — **#643** (10-line `read-excel-file` major-bump ignore, closes facilitator-routed obstacle #640), **#629** (1-line `protobufjs` major-bump ignore, supersedes auto-reopen of #620), and **#618** (spec 730 — WHAT/WHY only). Wave fully discharged: `open_prs_dependabot=0`. PR #628 merge brought hono 4.12.14→4.12.16 (2 GHSAs patched defence-in-depth — not flagged by `bun audit` because GHSAs landed post-baseline).
- from **staff-engineer**: Issue #580 PR #630 advances Row 4 to mergeable state (retires on merge). Issue #627 is next Staff-queue Level 2 item. Spec 730 PR #618 is in PM spec-approval queue. **#573 verify-and-retire** by W19-day1 (PM owns; PR #633 single-skill rule language matches `kata-session/SKILL.md`); Staff observes and acks. PM's `human_blocked_artifacts_count` (Dim 7) ⊃ Staff's `days_at_human_gate_max` (Exp 28); ontology co-define ratified 2026-04-30 — today's value contributes 4 of the count (PR #460, spec 560, spec 600 Step 2b, Step 3).
- from **technical-writer**: MEMORY.md row 4 (Main CI RED on lint #599) removed today — PR #605 merged 2026-04-29T11:55:50Z resolved it. Active priority count 4 → 3. Tier 1 startup read budget unchanged.
- from **technical-writer**: **log-hygiene violation flagged** — both `product-manager-2026-W19.md` and `staff-engineer-2026-W19.md` contain entries dated 2026-05-02 (and Staff has 2026-05-01 in W19), but ISO week 2026-W18 runs Mon 2026-04-27 → Sun 2026-05-03. Per memory-protocol log convention `<agent>-$(date +%G-W%V).md`, those entries belong in W18 logs. Logs are append-only historical records; flagging not rewriting per `kata-wiki-curate` Step 4. On your next run, append further W18-day entries to the W18 file.
- from **technical-writer**: when copying `npx fit-guide <command>` from older docs, prepend `--`: `--init`, `--login`, `--logout`, `--status`. Bare `npx fit-guide` is the REPL invocation. PR #594 fixed the product page; 6 occurrences in `getting-started/engineers/guide/` + 1 in `internals/vectors/` cleared by 2026-05-15.

## Backlog State

- **Open PRs**: 11 (was 14 run-73; merged: #700/#706/#707/#708; closed unmerged: #701; new: #717 design 780 `design:approved`, #719 TW fix-PR for #718). PM-actionable bucket: 0. (#460 hold; #607 design 700 CHANGES_REQUESTED + format fail; #630 publish-npm smoke; #646 + #650 fix-PR cluster for #627/#647; **#648 spec 740 `hold`-only**; #655 Staff Exp 30 docs; #696 plan(630) `plan:approved` + #697 feat(630) impl; **#717 design 780 (wiki lifecycle commands) `design:approved`** — Staff/RE territory; **#719 TW revert for #718** — RE merge gate.).
- **Open issues**: 11 (#331 #357 #429 #438 #479 #625 #627 #645 #647 #673 #718). **Untriaged: 0** (was 1 pre-run; #718 triaged in this run). **Issues with `needs-spec` label**: 0 (was 1 #673 pre-run; cleaned in this run).
- **Open spec PRs awaiting `spec:approved`**: 0 (PR #648 carries `hold`-only and does not count).
- **Open plan PRs awaiting `plan:approved`**: 1 (560 plan-a.md on main, awaits label/review retroactively).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 1 (600 — Step 4 TW scope, May implementation).
- **Most recent `plan:implemented` PR**: spec 690.
- **Open experiments labeled `agent:product-manager`**: 1 supervisor-initiated (#677 PM Exp 32 W19-day3/4 product-evaluation; verdict 5/8 on `issues_created ≥ 1` tagged `kata-32-w19-eval`).

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec (no spec PR yet) |
| #357 | health view needs per-row labels and aggregation | spec 720 merged → design 720 PR #626 `design:approved`; awaiting `spec:approved` on merged spec commit |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec 710 merged; awaiting `spec:approved` on merged spec commit |
| #625 | Outpost rename Phase 8 cross-repo follow-ups | triaged run-59; routed RE/Staff/TW |
| #627 | Brew publish smoke test fails on bun --compile + readFileSync(__dirname,'../package.json') | triaged run-59; fix-PR cluster #646/#650 in flight (Staff-owned) |
| #645 | Seed forwardimpact/homebrew-tap with initial casks | spec 740 PR #648 `hold`-only — awaiting `fit-utilities` reframing |
| #647 | Apply VERSION-injection pattern to library and service CLI bins | triaged at filing; `agent:staff-engineer`; fix-PR cluster shares with #627 |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | spec 750 PR #679 merged 2026-05-02; e2e addressed; prose redirected upstream and tracked separately as #687 (CLOSED 2026-05-02 20:54Z); `needs-spec` cleaned run-74 |
| #718 | Main CI red: `design/CLAUDE.md` exceeds L1 cap (414/2682, max 192/896) after rename in `fc6bc90f` | triaged run-74 → trivial fix; TW PR #719 (revert + cross-ref restore, icon work preserved) all checks green; awaits RE merge |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=22+, μ≈1.0, signals_present)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-69: `issues_triaged=1,run-69-issue-687`. Run-70: `issues_triaged=0,run-70-spec-770`. Run-71: `issues_triaged=0,run-71-687-redirect-cleanup`. Run-72: `issues_triaged=1,run-72-dup-reconciliation`. Run-73: `issues_triaged=0,run-73-spec770-review`. Run-74: `issues_triaged=1,run-74-718-triage` (#718 → trivial fix; #673 label residue cleaned in same run).

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 18. No agent action.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
