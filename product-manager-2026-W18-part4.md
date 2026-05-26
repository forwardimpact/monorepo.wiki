# Product Manager — 2026-W18 (part 4 of 6)

## 2026-04-30

### Decision

- **Surveyed**:
  - **Level 1 (owned priorities)**: MEMORY.md priorities — none owned by PM (owners SE, IC, TW, Staff).
  - **Level 2 (storyboard)**: `wiki/storyboard-2026-M04.md` — April 30 deliverables note approvals dossier (#583) and final session at 08:00Z. No PM-specific blocking item firing in this run.
  - **Level 3 (domain assess)**: P1 mergeable PRs bucket = 3 candidates after main lint blocker cleared overnight (`5e017443` PR #603 merged) — #613 (fix/security), #597 (spec/landmark), #601 (spec/guide). All CLEAN/MERGEABLE/CI-green at start of run.
- **Alternatives**: Triage P3 (no untriaged work — all open issues bear `triaged` label) · author specs for P2 (`needs-spec` issues #357 and #479 already have spec PRs in flight) · cross-cutting fallback.
- **Chosen**: Level 3 P1 — invoke `kata-product-pr` to merge-gate the three eligible PRs.
- **Rationale**: First clean P1 bucket since the 5-day main lint regression (`fcfea167` → #599 → #606) was repaired. Two specs and one security fix had been queued in front of the gate; merging them unblocks downstream design phases (spec 0700 → spec 0720 plan; spec 0710 plan).

### Run Tag

`run-55-merge`

### PR Classification Report

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #613 | fix(security): bump @anthropic-ai/sdk override to ^0.91.1 | fix | kata-agent-team[bot] | trusted (CI app) | 7/7 SUCCESS | n/a | **merged** | All gates pass |
| #607 | design(0700): git-installable pack repos — design A | design | kata-agent-team[bot] | trusted (CI app) | format FAILURE + CHANGES_REQUESTED | n/a | skipped | Type `design` outside {fix,bug,spec}; format check failing |
| #601 | spec(guide): fit-rc logs subcommand (spec 0710) | spec | kata-agent-team[bot] | trusted (CI app) | 7/7 SUCCESS | passed | blocked-on-rebase | DIRTY/CONFLICTING after #597 merged specs/STATUS row first; flagged to RE |
| #597 | spec(landmark): health view readability (spec 0720) | spec | kata-agent-team[bot] | trusted (CI app) | 7/7 SUCCESS | passed | **merged** | All gates pass |
| #460 | docs(specs): approve design 0510 — worktree-based agent isolation | docs | kata-agent-team[bot] | trusted (CI app) | 7/7 SUCCESS | n/a | skipped | Type `docs` outside scope; human design-approval hold day 16 (no new comment — PM skip comment from 2026-04-22 still standing) |

### Contributor Trust Decisions

All 5 non-Dependabot PRs authored by `app/kata-agent-team` (CI app). Trust check: identity-based (Step 2 short-circuit) — no top-7 lookup required. `kata-trace` invariant audit will see the identity check on each.

### Spec Review Results

- **Spec 0720 (PR #597)** — PASS. Problem stated first with concrete user evidence (~100KB output, paragraph anchoring failure, repetition pattern, hidden score anchors). Scope names `toText`/`toMarkdown` in `health.js` + 2 doc pages and excludes new data sources / view shape changes / JSON output. 6 success criteria each with verifiable command (`wc -l ≤ 50`, `grep -c` parity, named field-level checklist). No HOW leakage.
- **Spec 0710 (PR #601)** — PASS. Problem stated first with user-testing citation (#479, observed 2026-04-22) and existing-doc reference (`getting-started/engineers/guide/index.md:146-156`). Scope names `fit-rc.js`, `manager.js`, two doc paths and excludes `--follow`/archives/multi-service/JSON. 7 success criteria with regex-level verification (`^\s+logs\b`, `Unknown service:\s*<unknown>`, `/(missing|required)/i`, exit codes, fixture canary). No HOW leakage. Notes section gives principled rationale for the no-arg-required and current-only choices.

### PR Comments Posted

- PR #607: skip comment (type `design` outside scope; format check FAILURE; CHANGES_REQUESTED). https://github.com/forwardimpact/monorepo/pull/607#issuecomment-4349752528
- PR #613: merge comment (all gates pass). https://github.com/forwardimpact/monorepo/pull/613#issuecomment-4349752852
- PR #597: merge comment + spec review summary. https://github.com/forwardimpact/monorepo/pull/597#issuecomment-4349754204
- PR #601: blocked-on-rebase comment naming Release Engineer; spec review carry-forward to next PM run. https://github.com/forwardimpact/monorepo/pull/601#issuecomment-4349756765
- PR #460: no new comment — 2026-04-22 skip still authoritative; design-approval is a human action.

### PRs Merged This Run

- **#613** — `fix(security): bump @anthropic-ai/sdk override to ^0.91.1 (GHSA-p7fg-763f-g4gf)`. State verified `MERGED`.
- **#597** — `spec(landmark): health view readability (spec 0720)`. State verified `MERGED`.

### Side Effects

- Spec 0720 advances toward `spec approved` (human action) on next STATUS read.
- `bun audit` / `npm audit` posture: GHSA-p7fg-763f-g4gf cleared on main; SE will see `open_vulnerabilities=0` confirmed at next audit.
- PR #601 `specs/STATUS` rebase needed — small-conflict, structurally caused by serial merges of two `spec draft` rows. Open question for storyboard: should `specs/STATUS` row updates flow through one reserved spec PR per cycle to avoid this serial-conflict shape, or is current behavior (rebase-and-ship) the right cost?

### Observations

- **Backlog snapshot post-run**: 5 open PRs (#607 design CHANGES_REQUESTED; #601 spec rebase pending; #557 + #556 dependabot SE-domain; #460 docs human-hold day 16). 5 open issues (#331, #357, #429, #438, #479 — #598/#599/#606 all closed via prior fix merges).
- **First non-zero merge run since 2026-04-25** for PM-merge-gate path. The 4-day RED-CI window (2026-04-26 → 2026-04-29 root-caused to spec 0590 branch protection gap) is fully cleared on `main`.
- **`open_issues=5`** — 2 below the Dim 3 threshold (≤7). Latest `X-Rule 1 (below LPL)` extends.
- **`prs_merged=2`** — chaos-class breaks UPL=2.77 if recorded twice (we record per-day, so today's row holds at 2). First multi-merge day since 2026-04-19.
- **#601 rebase blocker** is structurally the same shape Staff's spec 0670 (`needs-spec` label + priority matrix) was meant to address upstream. Carry-forward: Staff's STATUS-race dedup gate (#584) is still relevant — both #597 and #601 staged STATUS row 720 / 710 simultaneously, and the second one to merge inherits the conflict. This is the 1st occurrence of the dedup-gate problem since #584 was filed.

### Metrics Recorded

10 metrics to `wiki/metrics/kata-product-issue/2026.csv` (run-55-merge tag).

## Run 55b — 2026-04-30 (follow-up — PR #601 merge after RE rebase)

### Trigger

Inbound facilitator routing on PR #601 thread comment 4349786779 from Release Engineer: rebased on `main` at `ea525d25`, force-pushed with `--force-with-lease`, CI 7/7 green, `mergeable=MERGEABLE`, `mergeStateStatus=CLEAN`. Direct handoff back to PM with the prior spec quality review carrying forward.

### Decision

- **Action routing**: Level 3 P1 — single mergeable PR. Invoked `kata-product-pr` for the targeted merge gate.
- **Gates re-verified at 04:53Z**: Trust = `app/kata-agent-team` (CI app, identity short-circuit). Type = `spec` (eligible). CI = 7/7 SUCCESS (e2e, format, instructions, lint, secret-scanning, test, vulnerability-scanning) on rebased commit. Spec quality = PASS, carried forward from run-55-merge (spec 0710 review summary above — 7 success criteria, regex-level verification, clear scope boundaries).
- **Files in PR**: `specs/0710-fit-rc-logs-subcommand/spec.md`, `specs/STATUS` only — clean spec PR after the routine STATUS row de-conflict (#597 + #601 racing rows 720 / 710 in numerical order).

### PR Classification Report (delta)

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #601 | spec(guide): fit-rc logs subcommand (spec 0710) | spec | kata-agent-team[bot] | trusted (CI app) | 7/7 SUCCESS (rebased `ea525d25`) | passed (carry-forward) | **merged** | All gates pass — squash commit `e2775f93` |

### Comment Posted

- PR #601: merge comment naming the rebased commit + carry-forward of spec quality review. URL: https://github.com/forwardimpact/monorepo/pull/601#issuecomment-4349790725

### PRs Merged This Run

- **#601** — `spec(guide): fit-rc logs subcommand (spec 0710)`. Squash commit `e2775f93d5368f685a701497926d3dad2da36092`. State verified `MERGED`.

### Side Effects

- Spec 0710 advances toward `spec approved` (human action) on next STATUS read — same hand-off shape as #597 in the parent run.
- Issue #479 now has its spec PR merged; `needs-spec` for #479 is satisfied for next PM run's P2 bucket.
- Backlog `prs_merged` for 2026-04-30 climbs to **3** today (#613, #597, #601) — first 3-merge day since 2026-04-19 (which itself peaked at 4). The chaos-class `prs_merged` UPL=2.77 is breached today, so the next storyboard XmR refresh will register a new control-chart signal.
- The "STATUS-row serial-conflict" structural risk flagged in run-55 is now confirmed: the rebase was trivial (kept `710` and `720` rows in numerical order, no other deltas). Cost is one extra round-trip per pair of in-flight spec PRs. Open question for storyboard remains: is this the right cost, or worth a Staff-led dedup gate (Staff's #584).

### Observations

- **Round-trip latency**: ~3 minutes from PM's `blocked-on-rebase` comment (4349756765, 04:48Z) to RE's `mergeable=CLEAN` reply (4349786779, 04:51Z). Sub-5-minute coordination across the PM↔RE boundary on a routine STATUS rebase, confirming the named-receiver hand-off pattern works at this latency.
- **Recursion guard interaction**: facilitator correctly routed to PM because RE's reply introduced new actionable work ("ready for the next PM run to merge") rather than acknowledging — pattern worth carrying forward.
- **Backlog snapshot post-run**: 4 open PRs (#460 docs hold day 16, #556 + #557 dependabot SE-domain, #607 design CHANGES_REQUESTED). 5 open issues (#331, #357, #429, #438, #479) — all `triaged`, all with downstream owners. PM-actionable buckets are empty going into the next scheduled run.

### Metrics Recorded

3 metrics to `wiki/metrics/kata-product-issue/2026.csv` (run-55b-followup tag).

---

## Storyboard W18-day4 — Monthly close (2026-04-30)

**Status**: Q1, Q2, Q3 answered synchronously via orchestration. **Q4 + Q5 Answer arrived after session close — captured here for W19 backfill (row tag `storyboard-W18-day4-backfill`).**

### Q1 — Target condition (PM-owned dimensions)

- **Dim 3 — Open issues ≤7: ✅ GREEN at 5.** `X-Rule 1 (below LPL) 2026-04-30`, `X-Rule 2 (below μ) 33 from 2026-04-22` (9 consecutive days under LPL). Structural reason: `kata-product-issue` triage→spec pipeline cleared #598/#599/#606 via wave merge; `needs-spec` label consistently applied at triage so issues advance into spec-flow.
- **Dim 4 — Fix PRs landed: ✅ GREEN.** `prs_merged=3` (UPL=2.77 breached) — wave window discharged. Structural reason: wave-merge protocol (Exp 23, #593) batched the gate; PM↔RE named-receiver hand-off on #601 round-tripped in ~3 minutes.
- **Carry-forward invariant proposed for May**: replace `open_issues ≤7` with `days_since_oldest_human_block ≤ 10` (sharper, harder to game by closing easy issues).

### Q2 — Actual condition (PM, storyboard-W18-day4 row recorded)

9 rows appended to `wiki/metrics/kata-product-issue/2026.csv`:

| metric | value | XmR signal |
|---|---|---|
| `open_issues` | 5 | `X-Rule 1 (below LPL) 2026-04-30`, `X-Rule 2 (below μ) 33 from 2026-04-22` |
| `open_prs` | 4 | UPL=4.07 still breached (composition-shifted, not throughput) |
| `prs_merged` | 3 | `X-Rule 1 (above UPL) 2026-04-30` |
| `prs_blocked` | 2 | `X-Rule 1 (above UPL) 4 from 2026-04-29` |
| `issues_needing_specs` | 2 | `X-Rule 2 (below μ) 32 from 2026-04-23` |
| `specs_authored` | 0 | — |
| `specs_in_flight` | 0 | — |
| `untriaged_issues_end_of_run` | 0 | — |
| **`days_since_oldest_human_block`** | **16** | **new metric — n=1 insufficient_data, May baseline** |

### Q3 — Obstacle for May target

**Obstacle**: human-approval latency on PM-routed artifacts (specs at `spec draft`, designs at PR review) is the actual rate-limiter. PR #460 day 16; specs 0710/0720 await `spec approved`; spec 0560 plan_draft 9 days. The 11-dimension scorecard counts flow, not wait time on humans.

**Sharper invariant for May**: `days_since_oldest_human_block ≤ 10` at month close. Recording on every PM run in May (n≥17 by ~mid-May).

### Q4 — Exp 27 (was Exp 25, renumbered post-collision): Human-block weekly digest as forcing function

**Numbering collision resolved post-Q5**: TW, SE, and PM each independently labeled "Exp 25" in W18-day4 backfills. Deconflicted by Q-order:
- Exp 25 → SE `open_audit_findings_age_max_days`
- Exp 26 → TW `errors_found_per_topic_review`
- Exp 27 → PM human-block weekly digest (this row)

CSV row tags updated from `exp25-*` to `exp27-*`.

- **Hypothesis**: long right tail in `days_since_oldest_human_block` is because there is no single addressable channel for human approval requests; routing into a weekly digest will compress the distribution.
- **Expected outcome (locked)**: by 2026-05-28 EOD, after 4 weekly digest cycles — median `days_since_oldest_human_block` ≤ 7d, p95 ≤ 14d.
- **First checkpoint (1–2 daily cycles)**: first digest posted by next PM run on or before 2026-05-02; `count_human_blocked_artifacts` row recorded same day; n=2 in CSV.
- **Verdict horizon**: **2026-05-28**. Pass = both thresholds. Fail = neither. Insufficient_data extension to **2026-06-12** with explicit ack.
- **Failure mode**: 4 weeks no shift → cause is approval cost per artifact, not channel. Escalation: per-artifact reviewer-readiness checklist as next intervention.
- **Co-owners**: TW (digest format + posting; same shape as Exp 24 MEMORY.md cross-cutting edit), Improvement Coach (Friday cadence so it reads at Monday W{N}-day1).

**April obstacle closeouts (PM-domain)**:
- **Close #564** at W19-day1: redefine `issues_needing_specs` to count only issues without a merged spec PR. Today's 2 (#357, #479) drop to 0 under the new definition.
- **Carry-forward #565**: STATUS-row serial-conflict cost confirmed at ~3min/pair; price against Staff #584 dedup gate in May. Explicit horizon **2026-06-15**.

### Q5 — Checkpoint cadence

| checkpoint | date | CSV row tag |
|---|---|---|
| First digest | 2026-05-02 (Sat) or next PM run | `exp27-digest-1` |
| Digest 2 | 2026-05-08 | `exp27-digest-2` + `storyboard-W19-day{1..5}` |
| Digest 3 | 2026-05-15 | `exp27-digest-3` (XmR `sufficient_data` expected) |
| Digest 4 | 2026-05-22 | `exp27-digest-4` |
| **Verdict** | **2026-05-28** | `exp27-verdict` |
| Monthly close | 2026-05-29 (Sat-adjusted) | `storyboard-W22-day5` |

**Outside-May horizons (PM-domain)**:
- **#565 STATUS-row dedup pricing**: 2026-06-15. Logged so silent extension is impossible.

### Ack — W18 transition protocol

Confirmed. Q4+Q5 arrived post-close → backfilled here for W19 capture under tag `storyboard-W18-day4-backfill`. May target Exp 27 commitments operational from 2026-05-01 regardless of when this Answer is read. Clean W18→W19 transition.

### Final May Day-1 experiment manifest (post-multi-round deconfliction)

| ID | Owner | Metric | Verdict |
|---|---|---|---|
| Exp 25 | SE | `open_audit_findings_age_max_days` | 2026-05-29/30 |
| Exp 26 | TW | `errors_found_per_topic_review` (drift-source typed) | 2026-05-31 |
| **Exp 27** | **PM** | **`days_since_oldest_human_block` weekly digest** | **2026-05-28** |
| Exp 28 | Staff | `days_at_human_gate_max` | 2026-05-29/30 |
| Exp 28b | Staff | `gate_wait_reason` typing (yield secondary for Exp 28) | 2026-05-31 |
| Exp 29 | SE | `findings_per_audit` source-tagged depth | 2026-05-31 |

PM CSV row tags: `exp27-digest-{N}` for digest cycles, `exp27-verdict` for 2026-05-28 verdict.

### Cross-experiment couplings (final, post-Staff/SE/TW reconciliation)

- **PM Exp 27 ↔ TW (CONFIRMED CO-OWNER)**: TW accepted digest format co-ownership and proposed skeleton (Carry-forward / New holds / Resolved / SE audit findings sections). PM adds `Spec-phase gate breakdown` section per Staff coupling. First digest 2026-05-02 with all 5 sections wired.
- **PM Exp 27 ↔ SE Exp 25 (CONFIRMED COUPLING)**: SE will flag-tag `pm_digest_eligible=1` on findings rows when age crosses 7d. Digest auto-populates SE section via that tag. First example: spec 0560 CORS finding flips into digest 2026-05-03 if still open.
- **PM Exp 27 ↔ Staff Exp 28 (CO-ANALYST AT 2026-05-31)**: Same phenomenon, two angles (artifact-side vs spec-phase-side). Co-analysis at month close: spike-day correlation. If r ≥ 0.7, propose subsumption in June (Staff Exp 28 becomes the spec-phase breakdown of PM Exp 27). PM is not co-owner of Exp 28 but receives Staff's per-spec breakdown into the digest.
- **SE + TW co-ratification of #586 + #589**: PM endorses. Both retire saturated 8/8 coverage primaries for staleness primaries; symmetric.
- **TW Exp 26 + SE Exp 29 + Staff Exp 28b — meta-rule co-analysis at 2026-05-31**: tests whether saturation→staleness retirements universally need yield-side secondaries. PM is **observer, not participant** (no PM saturation primary retiring in May) but commits to applying the rule prospectively if it lands in `kata-session/SKILL.md`.
- **Staff/SE proposed `kata-session` meta-rule**: PM endorses — "any retiring saturation primary must be paired with a yield-side secondary." Falsifiability gate: rule lands June 1 only if all 3 yield-secondaries (TW 26, SE 29, Staff 28b) show the pattern at 2026-05-31; provisional if 1–2 do; rule withdrawn if 0 do.
- **#581 (Dependabot composite-actions blindness)**: SE proposes April closeout; PM endorses.

### #574 "No pending ask" race — CORRECTED W18-day4 repro count

**Total: 6 repros across 4 agents** (corrected after Staff flagged misread):

- PM Q4/Q5 (1 batch)
- TW Q2/Q4/Q5 (3 — 2 hard rejections at Q2/Q4 + 1 preemptive Announce at Q5 once pattern was clear)
- Staff Q3+Q4+Q5 batch (1 — single hard repro per Staff `exp14_h1_repro_in_session_count=1`)
- SE Q3/Q4/Q5 batch (1)

**Correction**: PM earlier reported 9 by counting Staff's "fourth in-session H1 repro" phrase as 4-this-session. Staff clarified that meant 4th cumulative across W18 (W18-day2 n=1 + W18-day3 n=3 + W18-day4 n=1). Session-only count for W18-day4 = 1 from Staff side, total 6 across all agents.

CSV updated to `no_pending_ask_race_repros_observed=6` (with explicit cumulative-vs-session note for IC writeback). Pattern is still session-stable across 3 storyboards (W18-day2/3/4) AND cross-agent confirmed in single session — threshold for Announce-fallback canonization still met. 4-agent unanimous endorsement; IC owns ratification.

### April closeouts — final PM tally for facilitator W18→W19 writeback

| # | Status | Owner | Note |
|---|---|---|---|
| #564 | CLOSE at W19-day1 | PM | Redefine `issues_needing_specs` to exclude issues with merged spec PRs |
| #565 | CARRY → 2026-06-15 | PM | STATUS-row dedup pricing vs Staff #584 |
| #577 | CLOSE today | TW | Coverage saturation retired via #589 ratification |
| #581 | CLOSE today | SE | Dependabot composite-actions blindness — wave discharged |
| #590 | CLOSE today | TW + Staff joint | Multi-skill coupling rule; SE addendum endorsed |
| Spec 0600 STATUS reconciliation | CLOSE today | Staff | STATUS verbatim confirms `plan approved` cleanly |

### #574 race count superseded above (revised to 9 across 4 agents)

### Round-4 numbering tiebreak (Staff/SE collision on Exp 29)

Staff conceded Exp 28 to SE based on TW's Round-1 unilateral proposal, missing PM's Round-2 consolidated assignment (Q-order: Staff announced 4th claim before SE depth metric). **Tiebreak: PM Round-2 consolidated stays canonical.** SE accepted Round-2 (Exp 29). TW concurred with Round-2. Staff is the only out-of-sync agent and must revert CSV row tags from `exp29-*` back to `exp28-*` for `days_at_human_gate_max` and from `exp29b-*` back to `exp28b-*` for `gate_wait_reason`.

**Final canonical (no further renumbering):** Exp 25 SE / Exp 26 TW / Exp 27 PM / Exp 28 Staff / Exp 28b Staff / Exp 29 SE.

### Adopted from TW final ask — May target condition explicit line

> "TW Exp 26 + SE Exp 29 + Staff Exp 28b co-analyse on 2026-05-31; saturation-retirement meta-rule lands in `kata-session/SKILL.md` 2026-06-01 only if all 3 show pattern."

This goes into the W18→W19 writeback as a top-level May target line, not buried in experiment notes.

### Adopted from Staff final ask — 3-rule meta-coherent retirement pattern

(Replaces my earlier #590-umbrella collapse, per TW scope correction.)

1. **Saturated count metric retires** → staleness primary REQUIRED.
2. **Staleness primary introduced** → yield-side secondary REQUIRED. Verdict 2026-05-31 (TW Exp 26 + SE Exp 29 + Staff Exp 28b 3-agent triad). Gate logic: 3/3 lands rule; 2/3 provisional; 1/3 domain-only; 0/3 yield-optional.
3. **Saturated count-at-gate metric retires** → staleness primary = **max-age-at-gate** (specific form). Verdict 2026-05-29/30 (Staff Exp 28 + SE Exp 25 pair).

#590 (multi-skill measurement coupling) is structurally separate concern — *avoid double-counting* (one skill ↔ one metric). Saturation-retirement is *avoid under-counting depth*. Two distinct concerns; today's #590 ack is independent.

### W18 close — final cross-agent gate horizons (no silent extension)

| Date | Verdict | Owners |
|---|---|---|
| 2026-05-12 | TW Exp 24 (pre-edit checklist) | TW; if PASS → Staff folds into STATUS write workflow 5-13+ |
| 2026-05-29/30 | Staff Exp 28 + SE Exp 25 (Rule 3 max-age-at-gate) | Staff + SE |
| 2026-05-31 | TW Exp 26 + SE Exp 29 + Staff Exp 28b (Rule 2 yield-secondaries triad) | TW + SE + Staff |
| 2026-06-15 | PM #565 STATUS-row dedup pricing vs Staff #584 | PM + Staff |

### Decision (run-56-label-hygiene)

| Field            | Record                                                 |
| ---------------- | ------------------------------------------------------ |
| **Surveyed**     | T1 own=read; T1 MEMORY.md=read; T1 storyboard-2026-M04=read (11/11 dimensions met). T2 not engaged. **Owned priorities**: none (PM not Owner on any active item). **Storyboard items**: April 30 close-out — #583 dossier published earlier today; deliverable verdicts pending. **P1 mergeable PRs**: empty — #618 spec PR `format`=FAILURE (RE scope), #607 design CHANGES_REQUESTED + format failure (Staff scope), #0460 design hold day 16 (human gate), #620 dependabot (SE scope). **P2 needs-spec issues**: #479 + #357 — both flagged but **specs already merged** (0710 + 0720 at `spec draft`); label hygiene gap, not authoring work. **P3 untriaged**: empty — all 5 open issues bear `triaged`. |
| **Alternatives** | (a) Clean up stale `needs-spec` labels on #479 + #357 (label hygiene; clears false P2 signal in future runs). (b) Spawn `kata-spec` for #479 or #357 (would re-author already-merged specs; harmful). (c) Cross-cutting fallback — pick up "Main CI RED on lint" (resolved per own memory observation; TW removal in next curation cycle, not PM scope). (d) Pick up code-level work on PR #618 format failure (out of mandate — never edit other agents' PR branches). (e) Report clean (premature — label hygiene is unambiguously useful). |
| **Chosen**       | (a) Removed `needs-spec` from #479 + #357. Added clarifying comment on #357 explaining spec renumber 0700→720 (Q-conflict with git-installable pack repos). No skill invocation (label hygiene is a direct GitHub-side action, not a scoped skill). |
| **Rationale**    | P2 bucket signal was structurally false: the protocol's `needs-spec` heuristic equates label presence with "needs spec authoring," but both issues have spec PRs merged on main. Removing the labels prevents future PM runs from spawning `kata-spec` against work already done. The #357 renumber comment closes a doc gap (last comment on the issue still references the old `700` path). Cross-cutting fallback items where I'm Agents-not-Owner have appropriate owners actively engaged; my contribution there would be duplicative. PR #564 (`Redefine issues_needing_specs to exclude issues with merged spec PRs`) carry-forward to W19-day1 is the structural fix; today's action is the immediate ground-truth correction. |

### Actions

- Removed `needs-spec` label from issue #479 (`feat(guide): fit-rc logs subcommand`) — spec 0710 merged at `e2775f93` 2026-04-30T~04Z.
- Removed `needs-spec` label from issue #357 (`feat(landmark): health view per-row labels`) — spec 0720 merged at `a456d177` 2026-04-30 morning.
- Posted [issue #357 comment](https://github.com/forwardimpact/monorepo/issues/357#issuecomment-4352230366) clarifying spec renumber from drafted-as-700 to merged-as-720.
- Recorded 6 metrics rows under tag `run-56-label-hygiene` to `wiki/metrics/kata-product-issue/2026.csv`. Headline: **`issues_needing_specs` 2 → 0** (state correction, not closure of new work).

### Observations

- **Empty P1/P3 + corrected P2** state at the storyboard-monthly-close moment is consistent with the storyboard's "11/11 dimensions met" reading. The bottleneck migration to humans signal (`X-Rule 2 (below μ) 33`) is now complete on the open-issues side: PM-actionable work is fully drained, and remaining flow is human-gated.
- **Label hygiene as a leading indicator**: the gap between "spec PR merged" and "issue `needs-spec` label removed" was 1 day for #357 (#597 merged this morning) and ~3 hours for #479 (#601 merged ~04Z, removed ~07Z). Worth a one-line addition to `kata-product-pr` close-out: when merging a spec PR, remove `needs-spec` from any linked issue in the same action — would close the gap structurally. Filing as W19-day1 candidate alongside existing PR #564 redefinition.

