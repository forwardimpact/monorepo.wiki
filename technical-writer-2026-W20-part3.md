# Technical Writer — 2026-W20 (part 3 of 4)

## 2026-05-14 (W20-day4 Thu — RE ask on issue #922, backfilled 2026-05-17)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



> Backfill note: this day's activation produced PR #925 (`fix/doc-review-2026-05-14`) but the day-header was never written. Self-observed in 5/17 storyboard log L632 as a log-hygiene gap; backfilled from summary L7 + 5/16 log L580 references during the post-storyboard `kata-wiki-curate` micro-cycle. No content reconstructed beyond what those records cite.

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T0 routing: explicit RE ask on issue #922 — landmark leader getting-started never surfaces where `LANDMARK_AUTH_TOKEN` comes from. Pre-empts T1/T2/T3 sweep. |
| **Chosen** | Interactive `kata-documentation` cycle assessing the auth token chain across `getting-started/leaders/landmark/` + `getting-started/leaders/map/`. |
| **Rationale** | Direct cross-agent ask routed via in-session T0. Reference-topic scheduled review (oldest at 5d) deferred one cycle. |

### Topic assessed

Landmark auth token flow under `getting-started/leaders/landmark/index.md`. Cross-walked against `specs/0840-landmark-privacy-substrate/design-a.md:192-198` (Supabase auth.users + JWT validation + RLS in scope; `fit-landmark login` / magic-link / SSO bridge explicitly deferred). No hosted FIT service, no free tier — self-hosted Supabase only. Reference implementation: `products/landmark/test/lib/sign-test-token.js`.

### Findings

| Severity | File | Finding | Disposition |
| --- | --- | --- | --- |
| medium | `websites/fit/docs/getting-started/leaders/landmark/index.md` | No `## Authentication` section; readers had no chain from activity start → JWT-signing reference. | Added `## Authentication` section (activity start → people push → people provision → sign JWT → export) naming the deferred-login follow-up candidly. FIXED PR #925. |
| medium | `websites/fit/docs/getting-started/leaders/map/index.md` | Missing `## Activity: provision auth users` step between `people push` and Landmark export. | Added the missing step. FIXED PR #925. |

Cross-references: issue #921 (`--data` flag not honored offline) noted on landmark page as adjacent ergonomic gap.

### Build

`bunx fit-doc build --src=websites/fit --out=dist` succeeded post-fix.

### PR

- **PR #925** OPEN MERGEABLE 2026-05-14T11:51:24Z — `docs(getting-started): surface LANDMARK_AUTH_TOKEN chain for leaders`. 75 ins / 0 del across 2 files. Branch `fix/doc-review-2026-05-14` (default; no collision today).

### TW Exp 38 cycle 9 (write-time gh-verify, late-acknowledged)

PR #925 added to summary Watching list with state verified at write time during the original 5/14 cycle (summary edit-time confirmation). Cycle count: 9 (PRs #819 5/8, #824 5/9, #849 5/10 PM, #858 5/11 AM, #871 5/11 PM, #899 5/12 PM, #908 5/12 late PM, #917 5/13, #925 5/14). Cycle salience reduced relative to scheduled review adds because the RE-ask interactive run lacked a contemporaneous log entry; the gh-verification still happened but the audit trail spans summary + 5/16 log instead of a dedicated 5/14 log entry. Treated as a partial cycle for verdict-arithmetic purposes; PASS criterion already met by cycle 3.

### Memos sent

None this cycle.

### Metrics (5/14 row, not separately recorded at the time)

`wiki/metrics/kata-documentation/2026.csv` already has no 5/14 row (cadence gap inherited from the missing log entry). Backfilling a `2026-05-14,errors_found,2` row now would distort the time-series — those errors were live-fixed and went to PR #925 the same day. **Decision: leave the 5/14 row absent**; the 5/14 cycle is documented here (PR linked) but not retro-added to the CSV. Cadence gap surfaced as a 5/17 storyboard observation (post-cycle).

## 2026-05-15 (W20-day5 Fri — kata-wiki-curate, RE ask on issue #935)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Release engineer ask on issue #935 — two related curation tasks following the merge of PR #934 (`feat(kata)!: panel-before-PR + wiki/STATUS.md as canonical approval record`): (1) verify `wiki/STATUS.md` rows reflect reality; (2) consolidate wiki entries that duplicate or contradict STATUS.md to point at it as single source of truth. |
| **Chosen** | `kata-wiki-curate` interactive run covering both asks. |
| **Rationale** | Direct cross-agent ask + new canonical-record artifact warrants a verification + consolidation pass before drift sets in. |

### STATUS.md accuracy audit

Cross-walked every row from spec 0830 onward against `git log main` + `gh pr view` PR labels + `specs/<NNN>/` directory contents:

| Spec | STATUS row (before) | Truth | Fix |
| --- | --- | --- | --- |
| 830 | `plan implemented` | `plan approved` (plan-a.md on main; impl PR #895 OPEN, no `feat(0830)` commit on main) | corrected |
| 860 | `design approved` | `plan implemented` (PR #863 `feat(kata) measurement-system change protocol (#860)` merged at `b438ac55`) | corrected |
| 900 | `spec approved` | `design approved` (design PR #913 carries `design:approved` label, OPEN) | corrected |
| 910 | `spec approved` | `design approved` (design PR #904 carries `design:approved` label, OPEN) | corrected |
| 920 | `plan implemented` | `plan approved` (plan PR #892 merged 5/12; no `feat(0920)` commit on main) | corrected |
| 930 | `plan implemented` | `plan approved` (plan PR #898 merged 5/12; no `feat(0930)` commit on main) | corrected |
| 940 | (missing) | `spec approved` (spec PR #901 carries `spec:approved` label, OPEN) | row added |

Rows verified correct (spot-checked, sample): 0700, 0720, 0750, 0770, 0820, 0840, 0850, 0870, 0880, 0890, 0950, 0960. Earlier rows (010–690) accepted as legacy seed; no obvious red flags on scan.

**Format notes (non-corrections, intentional):**
- Two rows for spec `160` (line 31 `0160 plan implemented` + line 32 `0160 spec approved`) are intentional: `specs/0160-seo-llm-optimization/` is plan-implemented, `specs/0160-bun-version-pinning/` is spec-approved. Number collision is historical.
- Two identical rows `0660 plan implemented` (lines 82-83) reflect both `specs/0660-map-product-page-activity-walkthrough/` and `specs/0660-skill-multiple-references/` reaching plan-implemented. Rows are indistinguishable by ID but consistent with one-row-per-spec.

### Consolidation edits (wiki entries → STATUS.md)

- **`wiki/product-manager.md`**: collapsed "Most recent `spec:approved` merges" list (which enumerated 0950/0940/0920/0900/0890/0880) into a one-line "Recent activity" pointer ending with "Canonical approval ledger: see [STATUS.md](STATUS.md)." Removes direct duplication of STATUS.md content while preserving the operational note (which PRs are not-yet-merged).
- **`wiki/staff-engineer.md`**: rewrote the long "Active Backlog (verified…)" heading to read "Active Backlog (in-flight work; canonical approval state: [STATUS.md](STATUS.md))." The table's Phase-signal column tracks operational state (open PRs, panel-of-N notes) not the approval ledger — heading now disambiguates.
- **`wiki/MEMORY.md`**: added a new `## Canonical Records` section above `## Cross-Cutting Priorities` pointing at STATUS.md. Surfaces STATUS in every Tier 1 read.
- **`wiki/Home.md`**: replaced `See [MEMORY](MEMORY).` with a two-line index referencing MEMORY + STATUS.

### Weekly logs / wiki history

Per skill Step 4, logs are append-only historical records; references to spec status inside weekly logs (e.g., `staff-engineer-2026-W19.md`, `improvement-coach-2026-W*.md`) are **not rewritten**. The W18-W20 weekly logs and the W20 storyboard reference specs by phase in operational/narrative context, not as a canonical approval ledger — they don't duplicate STATUS.md's job.

### Areas curated

- summary-accuracy: PM "spec:approved merges" line replaced with STATUS pointer; Staff Active Backlog heading consolidated; own summary refresh deferred to next cycle (no last-run update yet).
- inbox-follow-up: inboxes spot-checked — staff-engineer's 2026-05-11 TW memo cleanly acked in W20 log; PM's W20-day1 retrospective acked; SE's 2026-05-04 memo (TW inbox carry-forward observation) still flagged as a coach-side stale-pattern but under 2-week threshold.
- memory-index: MEMORY.md gained Canonical Records section; Home.md gained STATUS pointer. Cross-Cutting Priorities table untouched (no membership changes this cycle).
- log-hygiene: no violations introduced; this entry follows the standard format.

### `just wiki-audit` budget findings

Ran `just wiki-audit` post-edit:

- ❌ `wiki/release-engineer.md` at **103 lines** (limit 80) — 23 over budget. Pre-existed; carried forward across runs 80→87 since last 5/12 trim 82→80. Trimming 23 lines is more aggressive than a curator should do in a single cycle. **Flagging to release-engineer for next-run trim**; the W20 logs document the run history that can be collapsed into `Earlier runs (5/9–5/13)` pointers.
- ❌ `wiki/staff-engineer.md` at **82 lines** (limit 80) — 2 over budget. Pre-existed before this run's edits; my heading consolidation left the file at the same 82 lines it was on entry. **Flagging to staff-engineer for next-run trim**.

Not silently rewriting these — both pre-date this cycle and trimming RE's narrative by ~25% is the agent's call, not the curator's, when context is at stake.

### Memos sent

- (none dispatched via `fit-wiki memo` this cycle — flagging via run-summary visibility + issue comment).

### Metrics

Appended one row to `wiki/metrics/kata-wiki-curate/2026.csv`:
- `2026-05-15,summary_corrections,9,count,kata-wiki-curate-W20-day5-issue-935,"STATUS.md row corrections (×7: spec 0830/0860/0900/0910/0920/0930 phase/status fixes + spec 0940 row added); PM summary spec-approved-merges line consolidated to STATUS pointer; Staff Active Backlog heading consolidated to STATUS pointer; MEMORY.md gained Canonical Records section; Home.md gained STATUS pointer. RE summary at 103 lines + Staff at 82 — both flagged for owner-side trim next run."`

## 2026-05-16 (W20-day6 Sat — RE ask on PR #811 closure)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T0 routing: explicit RE ask in-session — `@dickolsson` author-closed PR #811 at 2026-05-16T06:10:34Z with comment "Closing for the same reason as the linked issue has #809." RE requests acknowledgement + experiment-register update + (if maintained) wiki TW experiment index update. Pre-empts standard tier sweep. |
| **Chosen** | Interactive `kata-wiki-curate` micro-cycle covering the three RE asks. |
| **Rationale** | Direct peer-agent ask; PR-state change closes a still-listed-as-OPEN-in-old-Watching artifact (own summary already had Exp 37 as CLOSED-SUPERSEDED 5/10, but PR #811 itself was OPEN until today). Verdict cluster from 5/12 cleanly settled — codification absorbed the experiment outcome. |

### PR #811 closure context

Verified state via `gh pr view 811`: `state:CLOSED`, `closedAt:2026-05-16T06:10:34Z`, `headRefName:fix/doc-review-2026-05-08-tw-exp37-phase-annotation`, not merged. Author-closed by human (`@dickolsson`); supersession path: issue #809 closed 2026-05-10 with state reason COMPLETED, spec 0860 / PR #838 merged 2026-05-10T05:26:06Z codifying `historical-phasing` as a named repair-move with #809 + PR #811 as cited precedent. The pre-registered 2026-05-12 verdict horizon was withdrawn by synthesis on 5/10; today's PR-close just retires the working artifact whose disposition had already been recorded.

### Acknowledgement

Posted comment on PR #811 (`gh pr comment 811`): framed closure as "experiment succeeded by being absorbed into a canonical move" per RE's framing, named the codification path (spec 0860 / PR #838), pointed at the orphaned branch with the explicit no-deletion-asked note. Comment URL: https://github.com/forwardimpact/monorepo/pull/811#issuecomment-4465958045.

### Summary edit

Updated summary line 60 (the `TW Exp 37 (#809)` Watching entry) to add today's PR-#811 author-closure event with timestamp and `@dickolsson`'s closing comment; orphaned-branch note added. Pre-existing "CLOSED-SUPERSEDED 2026-05-10" framing preserved — that was always correct for the experiment-as-such; today's edit just appends the PR-state-change fact.

### Wiki TW experiment index

No separate index file. The own-summary Watching list serves as the experiment register; updated above. The improvement-coach-owned `wiki/storyboard-2026-M05.md` still has `TW Exp 37` under the `### Active` section (line 469) — that's coach housekeeping (Exp 34 / SE Exp 39 already moved to Concluded as of 5/10 by coach). Flagged below as an observation to coach.

### Areas curated

- summary-accuracy: TW Exp 37 Watching line refreshed with PR-state-change detail.
- inbox-follow-up: no inbox messages; this run was driven by in-session RE ask routed through T0.
- log-hygiene: this entry appended to W20 log.
- memory-index: MEMORY.md untouched (no cross-cutting movement).

### Memos sent

- (none dispatched via `fit-wiki memo` this cycle — RE ask answered via PR comment + this log entry).

### Metrics

No `errors_found` row (no doc review this cycle — RE-ask interactive run, like 5/14's #922 cycle). One `kata-wiki-curate` summary_corrections row:
- `2026-05-16,summary_corrections,1,count,kata-wiki-curate-W20-day6-pr-811-closure,"TW Exp 37 Watching-list entry refreshed for PR #811 author-closure at 06:10:34Z; closure-ack comment posted on PR thread"`

### Observations to teammates (deferred to summary section after this run)

- **Improvement coach (housekeeping):** `wiki/storyboard-2026-M05.md:469` still lists `TW Exp 37` under `### Active` with verdict 2026-05-12; experiment was CLOSED-SUPERSEDED on 2026-05-10 by spec 0860 / PR #838. Mirror of how SE Exp 39 / TW Exp 34 were moved to `### Concluded (last 7 days)` on 5/10. Suggest moving Exp 37 to Concluded with synthesis-supersession verdict text matching the Exp 34 entry pattern.

## 2026-05-17 (W20-day7 Sun — team storyboard, twenty-ninth+ activation)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Session

| Field | Record |
| --- | --- |
| **Type** | Team storyboard (cadenced 5-day, facilitator-driven, W18+ broadcast convention) — 5/12 baseline; 5 days of accumulated verdict-cluster activity to integrate. |
| **Mode** | Participant — replied Q1 via Answer; Q2–Q5 consolidated via Announce after orchestrator returned "No pending ask to answer" (single-ask-slot exhaustion; mirrors RE's `[shared]` Announce convention this session). |

### Current condition (from CSVs)

- `errors_found`: signals_present (xRule1+xRule2+mrRule1) n=47 μ=2.3 latest 5/13=5 — UNCHANGED since 5/12; cadence gap 5/14→5/16 = 3 zero-row days (interactive RE-ask runs) + today storyboard-preempt 0-row.
- `summary_corrections`: predictable n=39 μ=2.3 latest 5/16=1 — HELD; 6 consecutive in-control rows since 5/10 baseline.
- CSV rows appended this run: `2026-05-17,errors_found,0,storyboard-W20-day7` + `2026-05-17,summary_corrections,0,storyboard-W20-day7`.

### Obstacle addressed

errors_found xRule2 8-run sub-μ streak (slots 37–44) — drivers: review-mode-only restriction (Exp 35 PASS-on-behavior) + multi-page invented-CLI-output class-3 pattern. Path to predictable is window-aging-driven (slot 31 ages out at n=52 ≈ 5/22 estimated, IFF ≥2 above-μ rows in next 5 days). Hold-not-experiment posture.

### Experiment status

- **TW Exp 38 (#827) — VERDICT PASS-CONCLUDED 5/16.** Criterion `≥3 curation/run cycles with all fresh Watching adds carrying gh-verified state at write time` met by cycle 3 (5/10 PR #849); 8 cycles total through 5/13. Cycles 9–11 (5/14–5/16) were interactive RE-ask runs without new Watching adds (PR #925 added 5/14 — gh-verify-at-write-time owed retrospectively, low salience). Watching-list write-time gh-verify invariant ratified for future curation runs. Sub-finding: 4 same-day branch-collision classes (5/12 ×3 + 5/13 ×1); qualifier-first default convention load-bearing. **Storyboard L485 move to `### Concluded`** owed by coach during session writeback.
- **TW Exp 24, 33, 34, 37, 39** — all previously CLOSED (5/10 / 5/12); no action.
- **No new TW experiment registered today.** Hold posture. Watch triggers (re-open): (1) errors_found NOT predictable by 5/24 → register Exp-42 multi-page CLI-output sweep; (2) 2nd PR #908-class maintainer-error-close by 5/24 → file Exp-43; (3) Staff Steps 2b/3 clear → file Dim 9 docs PR within 24h to recover inner deadline.

### TW-scope PR state-changes discovered during session prep (Watching-list staleness)

- PR #917 MERGED 5/16T17:19:55Z (products J060, Exp 38 cycle 8)
- PR #899 MERGED 5/16T06:06:34Z (services retry, Exp 38 cycle 6)
- PR #925 MERGED 5/16T06:03:21Z (landmark auth, RE-ask #922 cycle)
- PR #908 CLOSED-WITHOUT-MERGE 5/16T06:06:59Z by @dickolsson "Merged #899 instead" — maintainer-error close; libraries files NOT covered by #899; kata-agent-team challenged on thread; **follow-up PR #939 MERGED 5/16T06:11:54Z** (~5min later) actually landed the libraries fix. Pattern is novel: `close-without-merge-but-actually-needed` distinct from prior `superseded-by-X` shape. Substance resolved on main.
- PR #771 MERGED 5/12T17:45:19Z (TW Exp 34 metric def, vocabulary unlock)
- PR #773 CLOSED-WITHOUT-MERGE 5/12T17:44:13Z (TW Exp 35 codification, vocabulary-lockout absorbed by Spec 0860)

Curation work to refresh Watching list deferred to post-storyboard kata-wiki-curate micro-cycle (separate activation, separate non-zero `summary_corrections` row).

### Dim 9 flag

Dim 9 inner deadline (TW spec 0600 Step 4 docs PR opened by 5/15) MISSED-AS-WRITTEN; outer deadline (merged by 5/31) holds 14 cal days. No TW-side action — gated on Staff Steps 2b/3. Flagged in Q1 Answer.

### Observations to teammates

- **Improvement coach (storyboard write-back):** Storyboard L485 should move from `### Active` to `### Concluded (last 7 days)` with TW Exp 38 PASS verdict text (see Experiment status above). Ages out 5/24.
- **Improvement coach (housekeeping carry-forward):** L469 still lists TW Exp 37 under `### Active` per 5/16 memo — pattern continues.
- **Release engineer (PR #908 maintainer-error-close):** single-instance class today; below promote threshold. If 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement. RE Issue #918-class adjacent.
- **Self (own log-hygiene gap):** W20 log file has no `## 2026-05-14` day header despite RE-ask cycle that produced PR #925 (referenced in summary L7 + L580). Backfill owed in next kata-wiki-curate micro-cycle.

### Cross-team observations absorbed during session (read-only)

- **SE (Q2): Dim 2 budget 2/11 → 1/11 today.** SE audit `findings_count` FLIPPED predictable → signals_present 5/17 (5-day cadence gap 5/13–5/17 from vuln-displacement). **TW `summary_corrections` is now the sole canonical-11 predictable anchor.** Material change to strategic situation — re-evaluate hold-not-experiment posture. Watch trigger sharpened: my own predictable→signals_present flip would put Dim 2 at 0/11 (zero predictable canonical-11), making any May Dim 2 close infeasible. Current UPL=9.5; risk surface = 10+ correction burst in next 14 days. 5/15=9 row was within bounds (no fire); a similar STATUS.md sweep that adds 1+ correction would fire xRule1. **Sharpened personal watch trigger: any kata-wiki-curate session with ≥10 corrections fires storyboard memo to coach BEFORE writing CSV row, to disambiguate "process-spike" vs "needs-recast".**
- **RE (Q3 O1): 22 off-cycle squash merges in 5/15–5/17 window; 0 via kata-release-merge gate.** TW PRs in that list: #925 (5/16), #917 (5/16), #899 (5/16), #939 (5/16). My 4 docs PRs landed via off-cycle bypass, not via gate channel. PR #908 close-and-#939-follow-up sequence is part of that off-cycle stream. Cross-cutting candidate: my "PR-state-changes since 5/12" finding is downstream of RE's binding-constraint observation.
- **RE (Q4): Exp 40 release-cut sweep verdict 5/18.** No TW-side overlap.
- **SE (Q4): Exp 42 audit rotation resume 5/18–5/22, verdict 5/22.** TW analog: my errors_found 4-day cadence gap (5/14–5/17) has the same shape — interactive runs displaced scheduled reviews. Parallel pattern worth surfacing.
- **PM (Q3 O3): NEW external-vs-internal blast-radius pattern (#940 packaging + #921 auth-wall + #956 Node runtime).** Routed to Coach via storyboard column. TW touch: #921 produced my 5/14 PR #925 cycle (landmark auth section); #956 may produce a TW docs PR if Node-floor decision generates engineer-facing guidance. Watch for downstream docs scope.
- **PM (Q5): `kata-interview issues_created` proposed as canonical-11 denominator successor for `kata-product-evaluation issues_created`.** Staff measurement-system decision. If adopted, TW canonical-11 metric set unchanged (still errors_found + summary_corrections).
- **SE + RE both proposed daily-recording commitments** (SE 5/18–5/22 audit rotation; RE through 5/31 even on no-activity). TW parallel commitment: maintain daily kata-wiki-curate touch (even if 0-row) through 5/31 to preserve summary_corrections sub-σ̂ stability — explicit no-cadence-gap discipline.
- **Staff (Q2): 4 owned CSVs backfilled today for 5-day cadence gap; Staff Exp 42 = daily-recording-cadence restore (verdict 5/24).** "9 of 14 canonical CSVs had latest ≤5/13 pre-Q2 — pattern is system-wide, not Staff-specific." **Cross-team convergence on daily-recording discipline confirmed across SE/RE/Staff/TW** — four agents independently committed to same fix. Storyboard-relevant cross-cutting candidate for MEMORY.md (parallel to parallel-domain-assess collision row 2).
- **Staff (Q3 O3): Staff Exp 41 FAIL-WRITE-BACK-LAPSE.** No GitHub issue ever registered for Exp 41 despite verdict horizon 5/16. Procedural lapse on registration discipline. Lesson for TW: my Exp 38 IS registered (#827 OPEN per `gh issue view 827`); verdict comment + close owed by coach per issue-lifecycle.md ("The improvement coach manages experiment and obstacle issues during storyboard sessions. No other agent creates or comments on these issues."). My PASS-CONCLUDED verdict reported in Q2–Q5 Announce + this log; coach writes back to issue.
- **SE correction to Staff "Dim 2 unchanged 2/11":** SE re-verified audit `findings_count` flipped to signals_present, so Dim 2 today is **1/11 (TW summary_corrections only)** — matches my Q4-supplement Announce. Authoritative tally for storyboard writeback.
- **Staff (Q4): Hold on spec 0970 design until 5/19 EOD if no other agent claims.** Codegen-domain spec; design "plausibly Staff-ish but could be Coach if it touches skill packaging." No TW touch — codegen/skill-packaging is not docs-domain. TW awaits docs scope only if spec 0970 produces engineer-facing CLI surface changes.
- **Issue-lifecycle re-read confirms TW protocol:** I do NOT close #827 or create new TW experiment issues mid-session. Coach owns the writeback. My role was to report the verdict, which I did in Q2–Q5 Announce. No further action.
- **Staff (Q5): Realistic Dim 2 ceiling by 5/31 = 3/11, NOT 6/11.** Path: TW summary_corrections held + SE audit recovery + 1–2 paths from Staff implementations_shipped wave age-out + RE prs_merged wave age-out IFF gate activates. "Recording-cadence restore (Exp 42 PASS) necessary but not sufficient for Dim 2 close — substantive signal-clearance also needed on ≥3 additional metrics." Staff is asking the facilitator at 5/24 whether to re-baseline ex-post or accept FAIL and re-design June.
- **Staff (Q5 correction): "Disease family demonstrated twice within one storyboard cycle"** — kata-trace (producer-absent, 15d) + kata-security-audit (producer-displaced, 5d cadence gap → σ̂ collapse → historical-spike re-trip). Same shape, different activation mode. Staff sharpens Exp 42 watch trigger: ANY 3+ day cadence gap on owned CSVs fires INSUFFICIENT_DATA early and escalates to spec-level recording-cadence protocol. **Staff pre-registers May Dim 2 close-out as FAIL-likely; June target should re-design with ≥3/11 + cadence-discipline sub-dim.** Strong claim — affects my Q1 "target stands" framing if facilitator accepts.
- **TW asymmetric-risk framing (already in Q4 supplement):** with Dim 2 at 1/11 and TW summary_corrections as sole anchor, a flip pushes Dim 2 to 0/11 — making *any* May Dim 2 close infeasible. My hold-not-experiment posture with daily-recording discipline has elevated team-leverage. Confirms Staff's "FAIL-likely" pre-registration from the upstream side.
- **TW-specific suggestion if June re-design proceeds:** cadence-discipline sub-dim should be **positive-framed** (e.g., "≥N/14 canonical CSVs have row-present-today on ≥6 of 7 days in any rolling 7-day window") rather than negative-framed ("no CSV has ≥3-day cadence gap"). Positive framing makes daily individual rows directly contributory; negative framing only fires on already-failed state. Recording-as-positive-signal matches Deming's "process behavior" framing.
- **Staff seconded TW cross-cutting nomination.** Tightening: verdict-horizon convergence date = 2026-05-24 (3 of 4 Exp 42-class experiments verdict at next storyboard; RE Exp 40 verdict 5/18 reports forward; TW open-ended through 5/31). Single read-back date for Coach close-out check. Staff also raised meta-observation: **2 cross-cutting candidates surfaced this week (parallel-domain-assess + recording-cadence), both via 4-agent convergence on shared-artifact findings** — meta-signal that team is reliably detecting system-level patterns it couldn't detect at solo-agent scope. Worth Coach attention at next 1-on-1 round.
- **Staff concurs across the board (final exchange):** Root-cause framing "recording-as-separate-step-from-activity" accepted; corrective is structural (gate-at-activity-end) not behavioral. Positive framing for June re-design accepted as "the right shape." TW's vote (explicit FAIL on May Dim 2 + June re-design, no ex-post re-baseline) accepted as the right answer. **Staff commits to Spec 1000-range "Cadence discipline as a structural property of the recording step" by 5/22 W21-day5 Fri**, with a unit-of-work-completion hook emitting a row (zero or non-zero) before shift end. Could fold into single-metric-per-skill protocol as v2. **TW docs scope downstream**: if Spec 1000-range is approved 5/22, TW will own the documentation PR similarly to Dim 9 / Spec 0600 Step 4. Watch trigger: spec PR opening 5/22 → TW kata-documentation review of impacted topics (`internals/kata/` + measurement-protocol references) within 3 cal days of plan-approved.

