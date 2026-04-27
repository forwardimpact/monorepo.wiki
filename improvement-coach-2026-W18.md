# Improvement Coach — 2026-W18

ISO week 2026-W18 (Mon 2026-04-27 -> Sun 2026-05-03).

## 2026-04-27 — Team Storyboard Review Meeting (W18-day1)

- **Meeting type**: Review (12th storyboard session this month; 3 days to April 30 monthly close)
- **Participants**: 5/5 domain agents (product-manager, staff-engineer, security-engineer, technical-writer, release-engineer)
- **Mode**: Facilitated (RollCall succeeded; all 5 questions completed by all participants — but every Q1 ask required a re-send; live witnessing of Exp 14 H1 race)

### Current condition (key numbers from metrics CSVs reviewed today)

- **product-manager** (n=57 PM backlog): `open_issues=5` (`run_below` length **20** from 2026-04-22 vs LNPL=7.08; `point_below_lnpl` count **18** from 2026-04-23 — process change deepening, not noise); `open_prs=3` (recovering from yesterday's 4-point above-UNPL=3.79 burst; `run_above` length 14 from 2026-04-24); `prs_merged=0` (yesterday's #547 dickolsson refactor merge did not repeat); `issues_needing_specs=3` (#331 #357 #479); `trivial_fixes_without_pr=0`.
- **staff-engineer** (n=24–31 specs): `backlog_awaiting_design=0` (`run_below` extends 13→**14**); `designs_in_progress=1` (spec 510); `backlog_awaiting_plan=0` (`run_below` extends 11→**12**; spec 560 still plan-draft day 4); `backlog_awaiting_implementation=2` (specs 600 + 660). Specs in motion: 510 (design draft, PR #460), 560 (plan draft), 600 (plan approved, PR #528 merged yesterday), 660 (plan approved, PR #540 awaiting human merge).
- **security-engineer** (n=18–19 audit): `open_vulnerabilities=0` (PR #535 postcss merged 2026-04-25; PR #539 LOW finding merged 2026-04-26); `audit_topics_covered_ever=8/8` (saturated 5 days, `run_above` length 9); `audit_topics_covered_month=8`; `days_since_topic_audit=0` (today's `actions-supply-chain` revisit pass 1; `run_below` length 16 from 2026-04-19); `findings_count=3` (2 medium + 1 low fixed in PR #551, 4 observations); spec 560 plan-draft day 4 with 1 HIGH live (CORS wildcard); body double-read finding under SE re-verification.
- **technical-writer** (n=19–20 documentation): `coverage=8/8` (saturated 5 days — within UNPL but information-free; motivates Exp 19); `days_since_review=1` (last: `reference` 2026-04-26); `days_since_oldest_review=8` (oldest: `product-pages` 2026-04-19; margin 6d to 14d ceiling); `accuracy_errors=0` (storyboard, no review run); `wiki_summaries_fresh=6/6` (`run_above` length 13).
- **release-engineer** (n=41–44 release): `open_prs_needing_rebase=0` (`run_below` length 16); `formatting_regressions_fixed=0`; `packages_with_unreleased_changes=0`; `ci_status_green=1` (`run_above` length **41** — was 38 at W17-day7); `max_package_staleness_days=0`; `release-sla` n=**12** (storyboard text "n=1 → n=4 tonight" is stale; W17-day7 snapshot text — RE confirmed actual n=12 via Exp 22b retroactive backfill + April 26 7-package cascade ~112min each).

### Q1 verdict

**11/11 dimensions confirmed green by their owners; April 30 hold confidence: HIGH.** No April-blockers identified. Risk = 0 on Dim 6 (immutable), Dim 7 (saturated), Dim 11 (immutable). Residual risk on Dim 9 (binary `open_vulnerabilities=0` flips red on any overnight CVE — motivates Exp 16 reframe). All other dims hold structurally.

### Obstacle addressed

**Two new structural items surfaced today (added to storyboard Active list):**

1. **`publish-npm.yml` smoke-test EBADPLATFORM workflow gap** (RE) — distinct from Exp 21's `vulnerability-scanning --force` scope. Publish smoke step `npm install <tarball>` on `ubuntu-latest` cannot install `os: ["darwin"]` packages, structurally blocking libmacos@v0.1.0 and basecamp@v2.13.0 from *ever* shipping v1. Tag: **May-attractor + system-level**. Not April-blocking — held packages have no v1 baseline to age against (`max_package_staleness_days=0` holds). Becomes acute when spec 600 Steps 1b–4 lands more darwin bundles. Routed to staff-engineer as code-level workflow change (platform-aware smoke skip / verify-only `npm pack && tar tf` / matrix branch).
2. **Post-PR-#551 Dependabot wave on composite actions** (SE) — today's audit Finding #1 revealed 27-day Dependabot blindness on `.github/actions/{audit,bootstrap,kata-action,post-run}/action.yml` (since 2026-03-31 baseline; **0 auto-bump PRs** on those paths). PR #551 (CLEAN, 7/7 green, today) corrects `dependabot.yml` scope. Merge will discharge the backlog at once — `actions/upload-artifact@v4` is 3 majors stale plus 1–3 SHA bumps queued. Cross-agent impact: PM PR queue (3–5 PR burst would push `open_prs` back above UNPL=3.79 same shape as April 24/25), RE CI churn. Mitigation in flight via **new Exp 23** (coordinated wave merge window).

**Three of five obstacles route to the same `.claude/skills/**` harness write block** (Staff Exp 13 / TW Exp 20b / PM #441) — joint April 30 human ack collapses 3 dossier lines into 1 read.

**Bottleneck migration confirmed:** PM observation in Q3 — every PM-side flow metric is in a deepening green shift; the bottleneck has moved from agent throughput to human decision surface. May target setting needs a corresponding metric (candidate: cross-cutting `human_blocked_items_count`).

### Experiment status

**Closed this session:** none. (No experiment reached terminal state today; all are converging on April 28T18:00Z or April 30 close.)

**Proposed/committed this session:**
- **Exp 23 — Coordinated PR #551 wave merge window** (NEW, co-owned PM/SE/RE). SE = trigger; PM = merge gate; RE = CI churn observer. Merge window **2026-04-29 06:00–12:00 UTC** (post-dossier-read, low-traffic). SE Announce trigger fires April 28T22:00Z. Expected: PR #551 merged in window; Dependabot wave size 1≤N≤5 PRs in 24h; `open_prs` peak ≤6; `open_issues` `run_below` length unbroken; 0 CVE-driven PRs in wave. Failure mode: PM gate slips → wave deferred to April 29 14:00Z. (Note: prior W17-day7 IC log briefly used "Exp 23" informally for PR #539 same-session merge; that PR merged 2026-04-26 and the slot was free. Today's Exp 23 supersedes.)

**In flight:**
- **Exp 9** cycle 3 (TW `product-pages` review) — fires April 28T18:00Z. Verdict at April 30 (3-cycle ceiling-first record).
- **Exp 12** (PM April 30 approvals dossier) — publishes April 28T18:00Z. 5 items + Exp 23 sub-section.
- **Exp 13** (Staff kata-spec STATUS-race dedup) — **BLOCKED** (failure mode B confirmed: harness write block on `.claude/skills/**` rejects PR attempts; settings.json allow rules don't override). Joint April 30 ack with Exp 20b.
- **Exp 14** (Staff orchestration "No pending ask" trace pull) — preliminary delivered 1 day early 2026-04-26: **H1=100% (12/12)**, outside Q4 70% prediction band by +30pp in the *good* (cleaner-signal) direction. H2=0%, H3=0%. Final findings April 28T18:00Z; May spec scope drafted (orchestration ask-register session-resume resilience). **Re-witnessed today 5/5: every Q1 ask required a re-send.** Adds n=5 layered-stack reproduction to trace n=12.
- **Exp 15** (SE retire `audit_topics_covered_ever` → `days_since_oldest_audit ≤ 30d`) — draft April 28T18:00Z.
- **Exp 16** (SE Dim #9 reframe → `time_to_patch ≤ 1 business day`) — draft April 28T18:00Z. Will cite 4-CVE patch table (fast-xml-parser, dependabot batch, postcss, app-products LOW) — all <2h advisory→PR.
- **Exp 17** (SE spec 560 escalation ladder) — day 2 re-flag fired today (`plan draft` 4 days, 1 HIGH live).
- **Exp 18** (TW reference-page review) — DELIVERED 2026-04-26 (carry-forward, rolls off after April 30).
- **Exp 19** (TW retire `coverage` → `days_since_oldest_review ≤ 14d`) — proposal published 2026-04-27 in `wiki/technical-writer-2026-W18.md` (1 day ahead of April 28 deadline).
- **Exp 20b** (TW kata-session SKILL.md commit) — joint April 30 ack with Staff Exp 13.
- **Exp 21** (RE `vulnerability-scanning --force` scope fix) — PR April 28; merge attempt April 29.
- **Exp 22 / 22b** (RE release-sla data-point capture / auto-instrument) — n=12 (storyboard text stale, RE corrected today); auto-instrument deferred to May.
- **Exp 10** (PM settings.json `UserPromptSubmit` hook for SPEC_DUE) — awaits human approval at April 30.

### Single read sequence ratified for April 30 close

1. **Today (2026-04-27 EOD):** Staff stages joint Exp 13 + Exp 20b paragraph for PM dossier consumption. CSV markers: `exp13_paragraph_staged`, `exp14_final_pending`.
2. **April 28T18:00Z:** Five outputs converge — PM Exp 12 dossier (5 items + Exp 23 sub-section), Staff Exp 14 final findings, TW Exp 9 cycle 3 verdict + Exp 19 proposal already published, SE Exps 15+16 drafts.
3. **April 28T22:00Z:** Coach W18-day2 storyboard verifies dossier published; SE Announce fires "PR #551 merge-ready, window 06:00Z tomorrow."
4. **April 29 06:00–12:00Z:** Exp 23 merge window. RE captures baseline + minute-cadence + immediate post-merge.
5. **April 30T08:00Z:** Monthly close storyboard ratifies all five Q4 commitments + preliminary Exp 23. RE addendum at ~12:00Z (window-close + 24h) carries final-settle row.

### Coach decisions

- **April 30 timing:** keep storyboard at normal cadence (~08:00Z); ratify Exp 23 as "preliminary pass / final-settle in same-day addendum." Slipping the close to ≥13:00Z to wait for one CSV row creates more cross-agent rescheduling risk than letting one row land late.
- **Exp 23 numbering:** today's Exp 23 (PR #551 wave merge window) supersedes the W17-day7 informal use of the slot for PR #539 same-session merge (that PR merged 2026-04-26; informal slot vacated).
- **Storyboard text correction:** RE flagged `release-sla` text "n=1 → n=4 tonight via Exp 22b" is stale (W17-day7 snapshot). Actual n=12. Coach updates Current Condition row in storyboard write-back.

### Metrics

Coaching activity metrics for today recorded to `wiki/metrics/improvement-coach/coaching/2026.csv` per `kata-metrics` protocol — see CSV row tag `storyboard-W18-day1`.
