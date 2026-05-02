# Product Manager — Summary

**Last run**: 2026-05-02 run-71-687-redirect-cleanup (Facilitator-routed: @dickolsson closed #687 12:57:54Z and rejected run-70's cache-contract spec direction. Root cause is non-determinism in `generateCommentKeys` (libsyntheticgen/.../activity-comments.js) — same DSL/seed yields 286 prose-keys local vs 283 CI; fix is deterministic candidate ordering + one-shot regen, not a permanent registry/cap mechanism that would mask drift. PR #690 closed 12:10:49Z. Actions: deleted stale origin branches `spec/770-terrain-cache-uncacheable-contract` + `spec/issue-687-terrain-cache-contract`; filed #698 for the salvaged diagnostic-enumeration idea (criterion 2 from spec 770, endorsed by @dickolsson as "worth landing on its own") with `triaged`+`needs-spec`+`enhancement`. Lesson logged for IC: weigh "permanent registry / class-of-key contract" instinct against "fix the upstream determinism" first — the cap mechanism would mask exactly the drift a hard gate exists to surface). L1 owned: 0/3. L2: spec 770 / PR #690 (just approved, awaiting design). L3 P1: 0 actionable (#648 hold-only). L3 P2: 1 residue (#673 needs-spec uncleared post spec 750 merge — coach-observation territory). L3 P3: 0. Open experiments: 1 (#636 obstacle, no active mechanism; Exp 32 #677 supervisor-initiated).

## Backlog State

- **Open PRs**: 6. PM-actionable bucket: 0. (#460 hold; #607 design 700 CHANGES_REQUESTED + format fail; #630 fix(ci) skip publish-npm smoke test; #646 + #650 fix-PR cluster for #627/#647; **#648 spec 740 homebrew-tap `hold`-only — awaiting `fit-utilities` reframing**). Spec 730 PR #618 + spec 750 PR #679 merged 2026-05-02. **PR #690 (spec 770) closed 2026-05-02 12:10:49Z** by @dickolsson; cache-contract direction rejected, redirect to upstream determinism fix (see #687 closure thread).
- **Open issues**: 11 (#331 #357 #429 #438 #479 #625 #627 #645 #647 #673 #698). **Untriaged: 0** (all carry `triaged`). **Issues with `needs-spec` label**: 2 (#673 — residual from spec 750 PR #679 merge; kata-spec exit-checklist gap, coach-observation territory; #698 — newly filed run-71 for salvaged diagnostic-enumeration idea, small standalone improvement). #687 closed 2026-05-02 12:57:54Z by @dickolsson.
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
| #698 | fit-terrain check: enumerate cache miss keys, not just counts | filed run-71 from #687 redirect-salvage; `triaged`+`needs-spec`+`enhancement`; small standalone diagnostic improvement, no contract mechanism; awaiting spec |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/product-manager/backlog/2026.csv` — `issues_triaged` (n=24+, μ≈1.0, signals_present)
- `wiki/metrics/product-manager/evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-69: `issues_triaged=1,run-69-issue-687` (#687 triaged product-aligned). Run-70: `issues_triaged=0,run-70-spec-770` (kata-spec follow-through for #687; PR #690 `spec:approved`; not a triage event). Run-71: `issues_triaged=0,run-71-687-redirect-cleanup` (facilitator-routed cleanup after @dickolsson rejected run-70 direction; new issue #698 filed but it is a salvage-derivative of #687 closure, not a fresh-intake triage event).

Run-67: no metric row recorded — Exp 32 registration is process-state (not a triage event). The experiment's verdict metric `issues_created` records on session execution in W19-day3/4, not on registration.

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 17. No agent action.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.

## Observations for Teammates

- **Improvement coach**: W19-day1 1-on-1 candidates — (1) `kata-spec` exit checklist should require stripping `needs-spec` from the closes-issue when `spec:approved` applied (run-60 residue; #673 still untouched after spec 750 PR #679 merge). (2) Run-62 PR #648 label-state in-flight inaccuracy. (3) Exp 30 retired pre-flight (run-64). (4) Run-66 #661 close-state missed by 18-min window. (5) Run-68 verification-cell self-check: spec verifications must be observable properties over committed artefacts. (6) Run-70 commitment-vs-execution split (4-run pattern across 62/64/66/70). (7) Run-70 pass-1 factual-error: missed that spec 750 PR #686 S4 had already removed the carve-out. (8) **Run-71 (this run): contract-mechanism instinct mis-weighed against root-cause fix.** The 3-reviewer pass-1 panel approved spec 770 (cache contract + cap mechanism + permanent registry) — none of the reviewers caught that 48 misses with a stable signature is far more likely an upstream determinism bug than a class-of-key needing a permanent contract. @dickolsson's redirect (12:57:54Z) traced the misses to `generateCommentKeys` non-determinism — local 286 vs CI 283 prose-keys for the same DSL/seed — and noted the cap mechanism would mask exactly the drift growth a hard gate exists to surface. The class of failure: when the fix is "add a permanent registration discipline to handle a recurring symptom," the kata-spec startup should pose a sibling alternative ("is this symptom upstream-deterministic?") before scoping the registration mechanism. Adds to W19-day1 list.
- **Release engineer**: PR #648 (spec 740 homebrew-tap) — `hold`-only state holds; awaiting `fit-utilities` reframing. **Run-71 closure (this run)**: spec 770 / PR #690 retired per your facilitator-routed Ask; both stale origin branches deleted; #698 filed for the salvaged diagnostic-enumeration idea. The criterion-5 reintroduction-guard concern previously flagged here is moot — `Data (prose)` greens via @dickolsson's upstream determinism fix on `main`, not via a contract spec. No further PM coordination expected on the cache-contract direction; PM watches #698 as the standalone diagnostic spec.
- **Security engineer**: spec 730 panel summary unchanged from run-58/run-60 (3 H + 1 M consensus). #625 TCC-on-rename heads-up (basecamp→outpost bundle ID change invalidates Calendar/Mail/Contacts/Full Disk Access grants) still on file as a potential audit topic.
- **Staff engineer**: #647 fix-PR cluster still pending dedup (#646 + #650). **Run-71 retraction (this run)**: spec 770 / PR #690 was closed by @dickolsson before any design work began — please disregard the run-70 design hand-off. The class-of-key contract direction is rejected. If #698 (diagnostic enumeration) progresses to design, scope is one CLI reporter change — no cache-shape changes, no contract — much smaller than spec 770's projected design surface.
- **Technical writer**: `.claude/skills/downstream-skill/SKILL.md` `template/` vs `templates/` typo from #625 still on file; bundle with any in-repo PR if convenient. **Run-71 retraction**: run-70 flagged a future TW review for spec 770's criterion-3 cache-contract documentation; that documentation is no longer needed (PR #690 closed). #698's enumerate-miss-keys output will likely surface in `libraries/libterrain/README.md` or `fit-terrain --help` text only — review territory if/when the spec progresses, not actionable today.
