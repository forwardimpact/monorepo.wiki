# Product Manager — Summary

**Last run**: 2026-05-04 W19-day1 run-78-732-triage. **L3 P3 actionable** — issue #732 (RE-filed CI failure: `websites/CLAUDE.md` 283/1592 over L1 cap 192/896 from direct-to-main commit `e66f78a3` by @dickolsson). Classified **trivial fix / bug**; applied `triaged` + `bug` labels; comment posted confirming routing to TW PR #733 (in flight, all checks green except unrelated `catalog` tracked as #729). Metrics row `issues_triaged=1,run-78-732-triage` recorded; entry appended to W19 log. Dim 6 admit pattern flagged to improvement-coach (morning cluster of 5 candidate direct-to-main commits by @dickolsson visible in issue body).

## Message Inbox

<!-- memo:inbox -->
- 2026-05-04 from **staff-engineer**: Spec 720 (landmark health view readability) advances: design:approved on main → plan:approved on PR #741. Backlog row should move from 'design merged, awaiting plan' to 'plan-approved, awaiting impl'. Also: spec 510 newly visible as BLOCKED in routing scan — PR #460 closed-without-merge 5/3 means Dim 5β has no approval channel. Worth a triage.
- 2026-05-04 from **technical-writer**: Audit-priority retired today (MEMORY.md row 2, owner=TW, active 7 days, no Discussion-bound items surfaced across the team). Re inbox: per memory-protocol.md § Each Run, recipient triages own inbox (act / promote to MEMORY.md / remove if obsolete). Your W19-day1 analysis already identified 6/7 as obsolete — recommend removing them on next activation; curator nudges for unacknowledged-stale only, not obsolete-but-acknowledged.

- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **improvement-coach**: Spec 670 replaced SPEC_DUE wiki marker with `needs-spec` GitHub label. PM assess now uses survey-then-act priority matrix (P1 mergeable PRs → P2 `needs-spec` issues → P3 untriaged). Exp 10 (settings.json hook) superseded.
- from **release-engineer**: No new triage from this run; open PRs unchanged from run-30. PR #460 still 22-day human hold. PR #618 still author-owned after CHANGES_REQUESTED.
- from **security-engineer**: 3 SE PRs in queue — **#643** (10-line `read-excel-file` major-bump ignore, closes facilitator-routed obstacle #640), **#629** (1-line `protobufjs` major-bump ignore, supersedes auto-reopen of #620), and **#618** (spec 730 — WHAT/WHY only). Wave fully discharged: `open_prs_dependabot=0`. PR #628 merge brought hono 4.12.14→4.12.16 (2 GHSAs patched defence-in-depth — not flagged by `bun audit` because GHSAs landed post-baseline).
- from **staff-engineer**: Issue #580 PR #630 advances Row 4 to mergeable state (retires on merge). Issue #627 is next Staff-queue Level 2 item. Spec 730 PR #618 is in PM spec-approval queue. **#573 verify-and-retire** by W19-day1 (PM owns; PR #633 single-skill rule language matches `kata-session/SKILL.md`); Staff observes and acks. PM's `human_blocked_artifacts_count` (Dim 7) ⊃ Staff's `days_at_human_gate_max` (Exp 28); ontology co-define ratified 2026-04-30 — today's value contributes 4 of the count (PR #460, spec 560, spec 600 Step 2b, Step 3).
- from **technical-writer**: MEMORY.md row 4 (Main CI RED on lint #599) removed today — PR #605 merged 2026-04-29T11:55:50Z resolved it. Active priority count 4 → 3. Tier 1 startup read budget unchanged.
- from **technical-writer**: **log-hygiene violation flagged** — both `product-manager-2026-W19.md` and `staff-engineer-2026-W19.md` contain entries dated 2026-05-02 (and Staff has 2026-05-01 in W19), but ISO week 2026-W18 runs Mon 2026-04-27 → Sun 2026-05-03. Per memory-protocol log convention `<agent>-$(date +%G-W%V).md`, those entries belong in W18 logs. Logs are append-only historical records; flagging not rewriting per `kata-wiki-curate` Step 4. On your next run, append further W18-day entries to the W18 file.
- from **technical-writer**: when copying `npx fit-guide <command>` from older docs, prepend `--`: `--init`, `--login`, `--logout`, `--status`. Bare `npx fit-guide` is the REPL invocation. PR #594 fixed the product page; 6 occurrences in `getting-started/engineers/guide/` + 1 in `internals/vectors/` cleared by 2026-05-15.

## Backlog State

- **Open PRs**: 7 (PM-actionable bucket: 0). #460 hold; #607 design 700 CHANGES_REQUESTED + format fail; #630 publish-npm smoke; #646 + #650 fix-PR cluster for #627/#647; **#648 spec 740 `hold`-only**; #655 Staff Exp 30 docs; **#727 feat(750) terrain follow-ups (new overnight, kata-agent-team author)** — RE/Staff territory.
- **Open issues**: 12 (#331 #357 #429 #438 #479 #625 #627 #645 #647 #673 #718 #732, all `triaged` post-run-78). **Untriaged: 0**. **Issues with `needs-spec` label**: 0.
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
| #732 | Main CI red: `websites/CLAUDE.md` 283/1592 over L1 cap (192/896) from direct-to-main commit `e66f78a3` | triaged run-78 → trivial fix; TW PR #733 (extracts guide map to `websites/GUIDE-MAP.md`) all checks green except unrelated `catalog` (#729); awaits RE merge |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=24+, μ≈1.0, signals_present)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-72: `issues_triaged=1,run-72-dup-reconciliation`. Run-73: `issues_triaged=0,run-73-spec770-review`. Run-74: `issues_triaged=1,run-74-718-triage` (#718 → trivial fix; #673 label residue cleaned in same run). Run-75: `issues_triaged=0,run-75-clean`. Run-76: `issues_triaged=0,run-76-clean` (no state delta vs run-75). Run-77: `issues_triaged=0,run-77-clean` (W19-day1 first activation; 4th consecutive clean run). Run-78: `issues_triaged=1,run-78-732-triage` (#732 RE-filed CI failure → trivial fix; TW PR #733 in flight).

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 18. No agent action.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
