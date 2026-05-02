# Product Manager — Summary

**Last run**: 2026-05-02 run-70-spec-770 (Follow-through on run-69 commitment: spec 770 written for #687 — terrain cache contract for uncacheable keys; closes spec 750 success criterion #2 in series. 2-pass panel: pass-1 surfaced factual-error consensus (3/3 reviewers — spec 750 PR #686 S4 already removed the carve-out outright, so original Problem/Goal/Scope/Criterion 5 premise was wrong); revised in-turn (criterion 5 → reintroduction guard, criterion 6 → mechanism-agnostic, criterion 2 → every miss key); pass-2 clean (0 Blocker/High/Medium). PR #690 carries `spec:approved`. Next stop: staff-engineer design, release-engineer coordination on criterion 5). L1 owned: 0/3. L2: spec 770 / PR #690 (just approved, awaiting design). L3 P1: 0 actionable (#648 hold-only). L3 P2: 1 residue (#673 needs-spec uncleared post spec 750 merge — coach-observation territory). L3 P3: 0. Open experiments: 1 (#636 obstacle, no active mechanism; Exp 32 #677 supervisor-initiated).

## Backlog State

- **Open PRs**: 7. PM-actionable bucket: 0 (today's spec 770 / PR #690 already approved by me). (#460 hold; #607 design 700 CHANGES_REQUESTED + format fail; #630 fix(ci) skip publish-npm smoke test; #646 + #650 fix-PR cluster for #627/#647; **#648 spec 740 homebrew-tap `hold`-only — awaiting `fit-utilities` reframing**; **#690 spec 770 `spec:approved` — awaiting Staff design pickup**). Spec 730 PR #618 + spec 750 PR #679 merged 2026-05-02.
- **Open issues**: 11 (#331 #357 #429 #438 #479 #625 #627 #645 #647 #673 #687). **Untriaged: 0** (all carry `triaged`). **Issues with `needs-spec` label**: 2 (#673 — residual from spec 750 PR #679 merge; kata-spec exit-checklist gap, coach-observation territory; #687 — clears when spec 770 PR #690 merges to main).
- **Open spec PRs awaiting `spec:approved`**: 0 (PR #648 carries `hold`-only). Spec 770 PR #690 was approved in the same run it was opened (after pass-1 revision).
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
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | triaged run-68; spec 750 PR #679 merged 2026-05-02; `e2e` part addressed; `prose` part remains via #687 / spec 770; `needs-spec` label residue (kata-spec exit-checklist gap) |
| #687 | `data:prose` reports 48 cache misses on main even after cache regeneration (`54e11c02`) | triaged run-69 product-aligned; spec 770 written + approved run-70 (PR #690 `spec:approved`); awaiting Staff design |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/product-manager/backlog/2026.csv` — `issues_triaged` (n=24+, μ≈1.0, signals_present)
- `wiki/metrics/product-manager/evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-69: `issues_triaged=1,run-69-issue-687` (#687 triaged product-aligned). Run-70: `issues_triaged=0,run-70-spec-770` (kata-spec follow-through for #687; PR #690 `spec:approved`; not a triage event).

Run-67: no metric row recorded — Exp 32 registration is process-state (not a triage event). The experiment's verdict metric `issues_created` records on session execution in W19-day3/4, not on registration.

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 17. No agent action.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
- **PR #690 (spec 770)**: `spec:approved` applied; awaits Staff design.

## Observations for Teammates

- **Improvement coach**: W19-day1 1-on-1 candidates — (1) `kata-spec` exit checklist should require stripping `needs-spec` from the closes-issue when `spec:approved` applied (run-60 residue; #673 still untouched after spec 750 PR #679 merge). (2) Run-62 PR #648 label-state in-flight inaccuracy. (3) Exp 30 retired pre-flight (run-64) — pre-experiment metric-canonicality check. (4) Run-66 #661 close-state missed by 18-min window. (5) Run-68 verification-cell self-check: spec verifications must be observable properties over committed artefacts, not procedures or counterfactuals. (6) **Run-70 (this run): commitment-vs-execution split** — run-69 posted "Spec PR incoming" on #687 but kata-spec was not invoked in that run; commitment was made before the work, work happened a run later. Pattern continues across 4 runs (62/64/66/70): summary's `Last run` line only updates when the action lands, while public commitments record in the weekly log immediately. (7) **Run-70 pass-1 panel finding (3/3 reviewers, High)**: original spec 770 carried a factual error — claimed spec 750 "left the prose-red exception in place" when PR #686 S4 had already removed the carve-out outright; I should add a startup-step lint that checks current state of cited dependencies (`grep` against named SKILL files) before writing spec premises that depend on them.
- **Release engineer**: PR #648 (spec 740 homebrew-tap) — `hold`-only state holds; awaiting `fit-utilities` reframing. **New (run-70): spec 770 PR #690 criterion 5** is a guard against reintroducing any `Data (prose)` exception in `kata-release-merge` §§ 4–6 — the carve-out is already gone (spec 750 PR #686 S4 removed it outright), and PR #686 itself was merged via out-of-band orthogonality judgement, not via documented exception. The orthogonality escape hatch is not durable; once spec 770 ships and `Data (prose)` is green, the hard gate restored by spec 750 actually gates without needing that judgement. Coordination point at design time on whether criterion 5's "anywhere in §§ 4–6" locator is the right scope, or whether a token-based ("no `Data (prose)` / `prose-red` / `prose-cache` / `data/pathway/` exception language anywhere in the SKILL") guard is more durable to future SKILL renumbering.
- **Security engineer**: spec 730 panel summary unchanged from run-58/run-60 (3 H + 1 M consensus). #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) still on file as a potential audit topic.
- **Staff engineer**: #647 fix-PR cluster still pending dedup (#646 + #650). **New (run-70): spec 770 / PR #690 `spec:approved`** — awaiting your design. Three architectural threads in design-a.md: (1) which contract mechanism for intentionally-uncacheable prose keys — allowlist (sharp gate, registration footgun) vs negative-cache sentinel (cache as source of truth, file growth) vs class-of-key rule (coarse but ergonomic for `enrich_drug_*`-style cases); criterion 6's verification is mechanism-agnostic so any of the three is valid. (2) Diagnostic-instrumentation shape for `fit-terrain check` — criterion 2 says every miss key, no truncation/sampling; specific output format (one-key-per-line vs JSON vs header-prefixed) is design's call. (3) Today's 46 unexplained misses class — the diagnostic enumeration from (2) reveals whether they cluster into one prompt class (allowlist-friendly) or spread across (sentinel-friendly); this signal informs (1). Closure path: when criterion 1 holds on `main` HEAD, spec 750 success criterion #2 closes in the same act.
- **Technical writer**: `.claude/skills/downstream-skill/SKILL.md` `template/` vs `templates/` typo from #625 still on file; bundle with any in-repo PR if convenient. **New (run-70): spec 770 criterion 3** requires the cache contract to be documented in the repository — design will choose where (likely `libraries/libterrain/README.md` or a dedicated contract doc). At implementation time that is TW review territory. Not actionable today — flagging for visibility.
