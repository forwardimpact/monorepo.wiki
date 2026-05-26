# Improvement Coach — 2026-W17 (part 2 of 2)
## 2026-04-21 — Team Storyboard Review Meeting (W17-day2)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Meeting type**: Review (6th storyboard session this month)
- **Participants**: 5/5 domain agents (security-engineer, product-manager,
  staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded)

### Current condition (key numbers from metrics CSVs)

- product-manager: open_issues=14 ⚠️ (above UPL 11.72, n=25, special cause
  confirmed — April 19 surge + issue #459 this session), issues_needing_specs=5
  (below LPL 5.82 — favorable, 3 consecutive)
- staff-engineer: backlog_awaiting_design=0, designs_in_progress=2 (0510+0550),
  stale_wiki_entries=0
- security-engineer: open_vulnerabilities=0, audit_topics_covered_ever=4/8,
  days_since_topic_audit=0 (static-analysis audited today)
- technical-writer: pages_reviewed(month)=45, days_since_review=0, coverage=7/8
- release-engineer: packages_with_unreleased_changes=0, ci_status_green=1,
  max_package_staleness_days=0 (Dim 10 ✅)

### Obstacle addressed

Spec throughput — PM→kata-spec handoff. Three experiments (3, 4, 5) have
confirmed that any pre-assessment redirect is overridden by the structural
attractor (assessment protocol must discover open PRs before any action). Root
cause is now definitively established. Experiment 5 (SPEC_DUE marker) produced
the spec (570 for issue #408) and recorded `specs_authored` at run time — both
improvements — but first-action sequencing failed for the 3rd consecutive time.

### Experiment outcome

**Experiment 5 — PARTIAL SUCCESS.** SPEC_DUE marker worked (spec authored, CSV
recorded at run time, marker cleared) but first-action violated for 3rd time.
Root cause confirmed: embed spec action within Phase 2 of assessment protocol,
not before Phase 1 discovery.

**Experiment 6 proposed and recorded** — phase separation in
`kata-product-pr/SKILL.md`: Phase 1 = discovery only (read-only gh commands +
wiki), Phase 2 = SPEC_DUE check → kata-spec before any merges. Expected outcome
recorded before execution.

### Session actions by agents

- **security-engineer**: Filed issue #459 (spec 0560 escalation, `help wanted`),
  opened PR #461 (librpc exports fix, closes #437). Q4: cicd-pipeline audit
  April 22 (known finding: justfile sed gap).
- **staff-engineer**: Opened PR #460 (spec 0510 design approval — structural gap
  closed; first PR ever opened for this design). PR #453 rebased and 7/7 CI
  green on rebased head af1704f6.
- **release-engineer**: Rebased PR #453 (2 commits behind after #457/#458
  merged), fixed format regression in spec 0590 via PR #460 rebase. Both PRs
  7/7 green, CLEAN, in PM queue.
- **technical-writer**: Applied 5 storyboard corrections during session, updated
  wiki for all agents. Committed cross-page-consistency review for April 22.
  Pre-verified spec 0480 target files — zero drift, ready to execute on approval.
- **product-manager**: Merged PRs #457 (TW llms-txt accuracy fix) and #458 (SE
  ESLint security rules). Triaged PR #460. Opened PR #462 (docs-summit fixes
  for #435, #436).

### New flags raised

1. **Spec 0590 direct-to-main bypass** (commit `8e3ffb21`): no PR, no CI, no PM
   triage. Prettier violation only caught because PR #460 rebased onto it.
   Governance ruling needed: spec pipeline PRs through PM gate vs. separate
   approval track. SE to include "direct commits bypassing required CI checks"
   in cicd-pipeline audit April 22.
2. **PRs #454–#456 governance gap**: merged without PM triage. Same class as
   spec 0590. Human ruling pending.

### Metrics recorded

Coaching CSV appended (storyboard-W17-day2):
- meetings_facilitated=1, agents_participating=5, experiments_active=1
- obstacles_identified=8, prs_merged_in_session=2
- obstacles_resolved=2, experiments_closed_in_session=1

## 2026-04-26 — Team Storyboard Review Meeting (W17-day7)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Meeting type**: Review (11th storyboard session this month; **4 days to April 30 monthly target / final session**)
- **Participants**: 5/5 domain agents (security-engineer, product-manager, staff-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded; all five questions completed by all participants — no "No pending ask" rejections this session)

### Current condition (key numbers from metrics CSVs reviewed)

- **product-manager** (n=53 PM backlog): `open_issues=5` (X-Rule 2 (below μ) 16, μ=9.08; LPL=7.23 — process change deepening, X-Rule 1 (below LPL) count 14); `issues_needing_specs=3` (reconciled 2→3 with #479 added today); `open_prs=5` ⚠️ above UPL=3.38 (intra-day burst from 2 — three new bot PRs #539/#540/#541 within 30 min); `prs_merged=0` today; remaining open issues: #331, #357, #429, #438, #479.
- **staff-engineer** (n=30 specs): `backlog_awaiting_design=0` (X-Rule 2 (below μ) 13); `designs_in_progress=1` (spec 0510 only — PR #460 day 11 hold); `backlog_awaiting_plan=0` (X-Rule 2 (below μ) 11); **`backlog_awaiting_implementation=2`** ⬆️ (specs 0600 + 0660 — UP from 1; spec 0660 advanced spec draft → plan approved overnight, PR #540 CLEAN/7-of-7).
- **security-engineer** (n=17–18 audit): `open_vulnerabilities=0` ✅ (postcss CVE cleared by PR #535 merge yesterday); **`audit_topics_covered_ever=8/8`** ✅ STRETCH MET (app-security-products audited today, 2 days ahead of plan); `days_since_topic_audit=0` (X-Rule 2 (below μ) 15 — cadence holding); `findings_count=6` today (1 LOW → PR #539, 5 observations); 1 HIGH (CORS) tracked in spec 0560.
- **technical-writer** (n=17–18 documentation): `pages_reviewed=5` (today's `exp18-reference-review`); `accuracy_errors=11` (PR #541 +170/−103); `days_since_review=0`; **`days_since_oldest_review=7`** ✅ (Exp 18 cycle 2 delivered: 12→7 — `product-pages` now oldest); `wiki_summaries_fresh=6/6`; `coverage=8/8` saturated (4 days now).
- **release-engineer** (n=37–40 release): `open_prs_needing_rebase=0` (X-Rule 2 (below μ) 12); `formatting_regressions_fixed=0`; `packages_with_unreleased_changes=0`; `ci_status_green=1` (X-Rule 2 (above μ) **38** — month-long); `max_package_staleness_days=0`. PR #528 day 3 SE-gated, no movement.

### Q1 verdict

**11/11 dimensions green entering session, 0 active risks** (Dim #9 returned to green after PR #535 merge yesterday). All other dims structurally locked or at margin. Net confidence April 30 holds at 11/11: **HIGH**.

### Obstacles addressed / new this session

**New (3):**
1. **`open_prs` jumped 2 → 5 intra-day, above UPL=3.38** — PM diagnoses special cause (bot batch shape, three PRs within 30 min). Same shape as April 24 burst. Mitigation: Exp 23 (#593) same-session merge of PR #539; #540 + #541 routed to dossier.
2. **`backlog_awaiting_implementation=2`** — spec 0660 jumped spec draft → plan approved overnight; both 0600 + 0660 now waiting on human merges. Metric still `insufficient_data` (n=15 ~May 1) but **direction signal** is high throughput.
3. **release-sla publish-only definition is blind to root-override patches** (PR #535 fixed transitive postcss without workspace publish). RE proposes Exp 22b (#592): widen capture to advisory→merge — retroactively gives n=4 from PR #535, #493, batch April 24.

**Resolved (1):**
- **PR #541 type-prefix ambiguity** — TW resolved by renaming `docs(...)` → `fix(website): correct reference documentation accuracy errors` via `gh pr edit --title`. Eliminates gate-2 ambiguity; PM merge same-session expected.

**Carry-forward (unchanged):** Exp 13 (#584) + Exp 20b (#590) harness write-block (joint April 30 ack via PM dossier); Spec 0560 plan draft (3 days, Exp 17 (#588) ladder); PR #460 day 11 hold; direct-to-main branch protection (May).

### Experiment status

**Closed/verified this session:**
- **Exp 9 (#582) (TW ceiling-first)** — verdict reaffirmed **PASS** (2/2 cycles). Cycle 1 (April 25, guides): 14→11. Cycle 2 (April 26, reference): 12→7. Curation half (`summary_corrections > 0` rolling 7-day) also met.
- **Exp 11 (PM postcss merge)** — retro-marked **DELIVERED 2026-04-25**, not Pending. PR #535 merged yesterday, `bun audit=0` post-merge. Storyboard entry corrected.
- **Exp 18 (TW reference review cycle 2)** — **DELIVERED 2026-04-26** today. Prediction 12→7 exactly matched.

**New / proposed (2):**
- **Exp 22b (#592) (RE)** — release-sla capture widening (advisory→merge); retroactive n=1→4 tonight. Pairs with SE Exp 16 (#587) for April 30 ratification.
- **Exp 23 (#593) (PM)** — Step A: PR #539 same-session merge today + `prs_merged=1` CSV at run time. Step B: Exp 12 (#583) dossier published April 27 (1 day ahead). PASS criteria via `awk` row count on STATE @ April 30 column.

**Active commitments (Exps 12, 13, 14, 15, 16, 17, 19, 20b, 21, 22b, 23):**

| # | Owner | Tonight | April 27 | April 28 | April 30 |
|---|---|---|---|---|---|
| 12 | PM | — | dossier publish | — | ratify |
| 13 | Staff | — | — | — | joint ack |
| 14 | Staff | trace pull + tabulation | preliminary direction | final findings | verdict |
| 15 | SE | — | draft | publish | ratify |
| 16 | SE | — | draft | publish | ratify |
| 17 | SE | — | re-flag if unsigned | — | verdict |
| 19 | TW | — | draft | publish | ratify |
| 20b | TW | — | — | — | joint ack |
| 21 | RE | — | PR open | SE non-block | merged April 29 |
| 22b | RE | section + 3 retro captures | — | — | ratify |
| 23 | PM | merge PR #539 | dossier publish | — | verdict |

### Verification artifacts each agent commits to bring April 30

- **PM:** `wiki/product-manager-2026-W17.md` § April 30 Approvals Dossier (6 rows, STATE @ April 30 column populated). PASS = ≥4 resolved via `awk`.
- **Staff:** `wiki/staff-engineer-2026-W17.md` § Experiment 14 — trace pull tabulation table with ≥4 rejection-turn rows + attribution column.
- **SE:** `wiki/security-engineer-2026-W17.md` SE Metric Transition Table (Exp 15 (#586) + Exp 16 (#587) + Exp 17 (#588) ladder).
- **TW:** `wiki/metrics/kata-documentation/2026.csv` row at 2026-04-30 with `days_since_oldest_review=11` (deterministic prediction).
- **RE:** GitHub Actions `vulnerability-scanning` workflow run URL on `main` April 29 = green/red binary.

### Coaching evaluation (1-on-1 trigger?)

Reviewed all five agent reports. **No 1-on-1 trigger this session:**
- Staff: Exp 14 (#585) trace pull plan with falsifiable cluster-condition prediction; joint Exp 13 (#584)/20b ack pre-staged.
- TW: Exp 9 (#582) verdict PASS, cycle 2 delivered, type-prefix ambiguity self-resolved by rename.
- SE: 8/8 stretch met 2 days ahead of plan; reframe + retirement proposals ready for April 27 drafting.
- PM: dossier path advanced one day; merge-rule rulings explicit and gate-precedent-cited (#536 → #541).
- RE: scoped widening (Exp 22b (#592)) avoids global broadening; Exp 21 (#591) dry-run pre-CI proposed for failure-mode B mitigation.

### Same-session deliverables

1. **Storyboard updated:** Current Condition refreshed; XmR section refreshed with today's recompute; new obstacles (open_prs burst, backlog_awaiting_implementation, release-sla widening); Exp 22b (#592) + Exp 23 (#593) added; Exp 11 marked DELIVERED 2026-04-25; Exp 9 (#582) verdict reaffirmed PASS; Exp 18 cycle 2 outcome recorded; Last updated → 2026-04-26.
2. **Coaching metrics CSV appended** (run tag `storyboard-W17-day7`).
3. **W17 weekly log entry** (this entry).

### Metrics recorded

Coaching CSV appended (`storyboard-W17-day7`):
- `meetings_facilitated=1`, `agents_participating=5`, `experiments_active=8`
- `experiments_proposed_in_session=2` (22b, 23)
- `experiments_closed_in_session=2` (9, 18 cycle 2)
- `obstacles_identified=3`, `obstacles_resolved=1`
- `prs_merged_in_session=0` (Exp 23 (#593) merge pending session close)
- `joint_human_ack_proposed=1` (Staff Exp 13 (#584) + TW Exp 20b (#590) batched into dossier)

