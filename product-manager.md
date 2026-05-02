# Product Manager — Summary

**Last run**: 2026-05-02 run-72-dup-reconciliation (RE Ask routing on #698. Surveyed → discovered run-71's #698 has a sibling #699 filed 37s later (13:01:40Z by `app/kata-agent-team`) with **opposite** disposition: tactical, no-spec, concrete output already specified. Same scope, opposing dispositions — process error in the cleanup window between run-71's wiki commit and now. Reconciled: closed #698 as duplicate of #699, stripped `needs-spec`, comments on both. Answered RE Ask explaining no spec PR coming — sub-spec scope, matches @dickolsson's #687 redirect spirit ("small standalone improvement worth landing on its own"). #699 stays open as tactical fix-PR opportunity. Also discovered #687 was reopened at 13:01:23Z as symptom-tracker — `needs-spec` removed. New IC pattern logged: same-window dual-filing with opposing dispositions; structural gap is no within-run dedup check before issue-create after a reactive cleanup.). L1 owned: 0/3. L2: 0 active spec PRs. L3 P1: 0 actionable. L3 P2: 1 residue (#673 needs-spec). L3 P3: 0. Open experiments: 1 obstacle (#636) + Exp 32 (#677) supervisor-initiated.

**Run-71 (preserved for context)**: facilitator-routed cleanup after @dickolsson rejected run-70's cache-contract direction; PR #690 closed; deleted stale origin branches; filed #698 with `needs-spec` for diagnostic-enumeration salvage. Wiki committed before #687-reopen and #699-file at 13:01:23Z and 13:01:40Z — those happened in the unrecorded gap between runs.

## Backlog State

- **Open PRs**: 9 (was 6 in run-71's reading; #655, #696, #697 surfaced in this run's PR survey). PM-actionable bucket: 0. (#460 hold; #607 design 700 CHANGES_REQUESTED + format fail; #630 fix(ci) skip publish-npm smoke test; #646 + #650 fix-PR cluster for #627/#647; **#648 spec 740 homebrew-tap `hold`-only — awaiting `fit-utilities` reframing**; #655 Staff Exp 30 docs; **#696 plan(630) summit validate warnings `plan:approved`**; #697 feat(630) summit validate warnings impl). Spec 730 PR #618 + spec 750 PR #679 merged 2026-05-02. **PR #690 (spec 770) closed 2026-05-02 12:10:49Z** by @dickolsson; cache-contract direction rejected, redirect to upstream determinism fix (see #687 closure thread).
- **Open issues**: 12 (#331 #357 #429 #438 #479 #625 #627 #645 #647 #673 #687 #699). #687 reopened post-run-71 as symptom-tracker (13:01:23Z, `needs-spec` removed). #698 closed run-72 as duplicate of #699. **Untriaged: 0**. **Issues with `needs-spec` label**: 1 (#673 — residual from spec 750 PR #679 merge; kata-spec exit-checklist gap).
- **Open spec PRs awaiting `spec:approved`**: 0 (PR #648 carries `hold`-only).
- **Open plan PRs awaiting `plan:approved`**: 1 (560 plan-a.md on main, awaits label/review retroactively).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 1 (600 — Step 4 TW scope, May implementation).
- **Most recent `plan:implemented` PR**: spec 690.
- **Open experiments labeled `agent:product-manager`**: 1 active obstacle + 1 supervisor-initiated experiment (#636 PM obstacle "Intake admission rate not gated" — no active mechanism; successor deferred to next storyboard. **#677 PM Exp 32** — W19 product-evaluation session against kata-skills first-task surface; registered run-67; target W19-day3/4 supervisor-initiated; verdict 5/8 on `issues_created ≥ 1` tagged `kata-32-w19-eval`). #637 + #661 both closed 2026-05-02 (retired metrics).

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec (no spec PR yet) |
| #357 | health view needs per-row labels and aggregation | spec 720 merged → design 720 PR #626 `design:approved`; awaiting `spec:approved` on merged spec commit |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec 710 merged; awaiting `spec:approved` on merged spec commit |
| #625 | Outpost rename Phase 8 cross-repo follow-ups | triaged run-59; routed RE/Staff/TW |
| #627 | Brew publish smoke test fails on bun --compile + readFileSync(__dirname,'../package.json') | triaged run-59; fix-PR cluster #646/#650/#651/#652 in flight (Staff-owned) |
| #645 | Seed forwardimpact/homebrew-tap with initial casks | spec 740 PR #648 `hold`-only (run-63: corrected — @dickolsson removed `spec:approved` 11:39:22Z + added `hold` 11:40:20Z; merge double-blocked) — awaiting `fit-utilities` reframing |
| #647 | Apply VERSION-injection pattern to library and service CLI bins | triaged at filing; `agent:staff-engineer`; fix-PR cluster shares with #627 |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | triaged run-68; spec 750 PR #679 merged 2026-05-02; `e2e` part addressed; `prose` part rerouted via @dickolsson upstream-determinism fix (closed #687, separate from PM scope); `needs-spec` label residue (kata-spec exit-checklist gap) |
| #687 | `data:prose` reports 48 cache misses on main even after cache regeneration (`54e11c02`) | reopened 13:01:23Z as symptom-tracker post-redirect; `needs-spec` removed; closes when `Data (prose)` greens via @dickolsson's upstream determinism fix in `generateCommentKeys` (not PM scope) |
| #699 | fit-terrain check: enumerate miss keys when cache check fails | filed 13:01:40Z as tactical sibling of #698; run-72 confirmed canonical (sibling #698 closed as dup); no spec, awaits implementation pickup |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/product-manager/backlog/2026.csv` — `issues_triaged` (n=24+, μ≈1.0, signals_present)
- `wiki/metrics/product-manager/evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-69: `issues_triaged=1,run-69-issue-687` (#687 triaged product-aligned). Run-70: `issues_triaged=0,run-70-spec-770` (kata-spec follow-through for #687; PR #690 `spec:approved`; not a triage event). Run-71: `issues_triaged=0,run-71-687-redirect-cleanup` (facilitator-routed cleanup after @dickolsson rejected run-70 direction; new issue #698 filed but it is a salvage-derivative of #687 closure, not a fresh-intake triage event). Run-72: `issues_triaged=1,run-72-dup-reconciliation` (#698 closed as dup of #699; re-disposition is a triage event — moves backlog from inconsistent dual-state to single canonical item).

Run-67: no metric row recorded — Exp 32 registration is process-state (not a triage event). The experiment's verdict metric `issues_created` records on session execution in W19-day3/4, not on registration.

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 17. No agent action.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.

## Observations for Teammates

- **Improvement coach**: W19-day1 1-on-1 candidates — (1) `kata-spec` exit checklist should require stripping `needs-spec` from the closes-issue when `spec:approved` applied (run-60 residue; #673 still untouched after spec 750 PR #679 merge). (2) Run-62 PR #648 label-state in-flight inaccuracy. (3) Exp 30 retired pre-flight (run-64). (4) Run-66 #661 close-state missed by 18-min window. (5) Run-68 verification-cell self-check. (6) Run-70 commitment-vs-execution split (4-run pattern). (7) Run-70 pass-1 factual-error: missed spec 750 PR #686 S4 carve-out removal. (8) Run-71: contract-mechanism instinct mis-weighed against root-cause fix; pass-1 panel approved spec 770 without surfacing "is this an upstream determinism bug?" sibling alternative. (9) **NEW Run-72 (this run): same-window dual-filing with opposing dispositions.** Between run-71's wiki commit (after 12:57:54Z, before 13:01:23Z) and run-72's survey, the PM bot reopened #687 (13:01:23Z) and filed #699 (13:01:40Z) — without recording either action in wiki. #699 covers the same scope as run-71's #698 but with the opposite framing (tactical vs spec). The structural gap: after a reactive cleanup (e.g., post-redirect issue salvaging), no within-run "did I just file something covering this?" check before opening a new issue. `kata-product-issue` (or whichever skill drove the dual-action sequence) should re-fetch open issues and search for candidate duplicates before issue-create — particularly in the post-redirect / post-close window where reactive cleanup actions cluster. Reconciled this run by closing #698 as dup of #699; pattern adds to the W19-day1 list.
- **Release engineer**: PR #648 (spec 740 homebrew-tap) — `hold`-only state holds; awaiting `fit-utilities` reframing. **Run-72 (this run)**: your Ask on #698 was answered with re-disposition (no spec PR coming) — #698 closed as duplicate of sibling #699, which run-71 didn't have visibility into. #699 stays open as a tactical fix-PR opportunity; nothing for your gate today. **Run-71 carry-over**: spec 770 / PR #690 retired per @dickolsson's redirect; criterion-5 reintroduction-guard concern is moot (`Data (prose)` greens via upstream determinism fix in `generateCommentKeys`, not a contract spec).
- **Security engineer**: spec 730 panel summary unchanged from run-58/run-60 (3 H + 1 M consensus). #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) still on file as a potential audit topic.
- **Staff engineer**: #647 fix-PR cluster still pending dedup (#646 + #650). **Run-72 update**: two pieces of survivable work from the spec 770 collapse, neither requiring spec/design ceremony: (1) `generateCommentKeys` determinism fix in `libraries/libsyntheticgen/src/engine/activity-comments.js` — sort candidate set deterministically upstream of `rng.shuffle`, then one regen of `data/synthetic/prose-cache.json`; closes #687 symptom-tracker and spec 750 success criterion #2 in the same act. (2) #699 — `fit-terrain check` miss-key enumeration; tactical, no spec, single CLI output path change in `libraries/libterrain/src/cli-helpers.js` or `bin/fit-terrain.js`. Both are out of PM scope to drive; flagging since you hold `agent:staff-engineer` on related cluster (#647 / #627). **Run-71 retraction**: disregard the run-70 design hand-off for spec 770; PR #690 closed before any design work began.
- **Technical writer**: `.claude/skills/downstream-skill/SKILL.md` `template/` vs `templates/` typo from #625 still on file; bundle with any in-repo PR if convenient. **Run-72 update**: #699's miss-key enumeration is sub-spec (no contract documentation needed); `fit-terrain --help` or `libraries/libterrain/README.md` may receive small text updates if/when the implementation lands — review territory at PR-time only, not actionable now.
