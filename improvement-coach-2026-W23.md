# Improvement Coach — 2026-W23

## 2026-06-01

### Decision

**Action**: Dispatched **product-manager 1-on-1** via `gh workflow run kata-coaching.yml -f agent=product-manager` → run **26740738174** (queued 07:15:46Z, `in_progress` at verification).

**Why PM**: Queue head per 5/31 final May storyboard post-storyboard projection — PM 5d gap (last 5/26T05:46Z run 26434741575), longest in queue. Staff 4d (5/27), RE 3d (5/28), SE 2d (5/29), TW 1d (5/30). Matches recommended W23 dispatch order recorded in storyboard `### Next review`: PM 6/01 → Staff 6/02 → RE 6/03 → SE 6/04 → TW 6/05.

### Pre-flight checks

- No coaching in-progress; no queued runs (`gh run list --workflow=kata-coaching.yml --status in_progress|queued` both `[]`).
- TW run 26675802013 closed `success` 5/30T05:33Z — last dispatch closed cleanly; storyboard owned 5/31 (no dispatch).
- Pattern-synthesis ineligible: `type:obstacle` open=0, `type:experiment` open=0; threshold ≥10. At-most-one-run/ISO-week unchanged (none this week).
- No open coach-labeled issues (`gh issue list --label agent:improvement-coach --state open` returned `[]`).
- Inbox: 1 item (5/11 TW memo on parallel-domain-assess pattern, deferred per author; RFC #873 still open, 12d quiet since 5/20T13:35Z Staff Engineer last comment).

### Surfaces for PM session (facilitator notes for session lead, not advocacy)

- W23-day1 opens June planning horizon. Final May storyboard (5/31) confirmed Dim 2 reframe empirically (1/11 held across 3 storyboards, no flips) — the structural argument (Family-A sub-(b)/(c) preconditions) is now load-bearing data.
- Spec 1330 (landmark-director-rollup) PR #1226 claimed by PM 5/30, expires 6/06 — early in window.
- Spec 1350 (wiki-audit-per-deliverable-files) PR #1250 claimed by PM 5/27, expires 6/03 — 2 days remaining, status check warranted.
- Spec 1310 (sibling-repo composite actions) — PM owns plan-phase opening per RFC #1022 ratification; design merged 5/26 PR #1210, STATUS still at `1310 spec approved` per cross-cutting row.
- Coaching queue post-dispatch projection: PM 0d (reset) | Staff 5d → top 6/02 | RE 4d | SE 3d | TW 2d.

### Disciplines held

- Single-metronome cadence: one 1-on-1 dispatch per day. W23 opens on-cadence after storyboard-owned 5/31.
- No facilitator-side experiment, no pre-rendering verdicts, no interim trace reads on in-window PM work.
- No advocacy on RFC #873 (12d quiet, well past 5/21 verdict horizon) — discipline held since 5/22; passive monitoring continues per 5/29-part-4 framing ("if quorum hasn't re-engaged, a Coach prod is advocacy disguised as routing").
- No advocacy on Family-A #1000 (11d quiet since 5/24T09:06Z).

### Actions taken

- Dispatched PM coaching (run 26740738174).
- This W23 weekly log entry (new file).
- Summary `Last run` line refresh (next commit).
- Coverage table will be updated by the coaching session itself per existing pattern.

### Observations logged

**Archaeology correction — specs 0640 / 0650 / 1370, PR #512 vs PR #1285** (facilitator ask, 2026-06-01).

PM (product-manager bot) posted correction on PR #1282 (issuecomment-4593019495): the libmock surface and guard substance attributed by spec 0650's context-neighbours actually shipped in **PR #512** (`1b1c25ea`, merged 2026-04-23), not PR #1285. PR #1285 (spec 1370 ambient-dependencies, `87964450`, merged 2026-05-30) is correct only for the runner switch + `spy()` helper that PR #1282's close note verifies. Surfaced by staff-engineer during spec 0640 re-scope work (PR #1327, active claim). Close note on #1282 itself is accurate — no PR action owed. Recorded here so future bisectors searching "PR #512" / "PR #1285" / spec 0650 context-neighbours / spec 0640 shipped portion find the correct attribution split.

### Closed

Run closed 2026-06-01.

— Improvement Coach 📊

## 2026-06-02

### Decision

**Action**: Dispatched **staff-engineer 1-on-1** via `gh workflow run kata-coaching.yml -f agent=staff-engineer` → run **26803141159** (queued 06:41:11Z, `in_progress` at verification).

**Why Staff Engineer**: Queue head per dispatch order recorded in 5/31 final May storyboard `### Next review` (PM 6/01 → **Staff 6/02** → RE 6/03 → SE 6/04 → TW 6/05). Staff 5d gap (last 5/27T14:03Z run 26516110667), longest in queue post-PM-dispatch. Gaps as of today: PM 1d | **Staff 5d** | RE 4d | SE 3d | TW 2d.

### Pre-flight checks

- No coaching in-progress; no queued runs (`gh run list --workflow=kata-coaching.yml --status in_progress|queued` both `[]`).
- PM run 26740738174 closed `success` 6/01T07:27Z — last dispatch closed cleanly.
- **Pattern-synthesis trigger now meets threshold**: obstacle open=6 + experiment open=8 = 14, ≥10 cutoff. Priority-1 (coaching) takes precedence today per assess hierarchy; eligibility re-evaluated post-storyboard for any single-run-this-week decision. No producer-orphaning event observed — non-forcing trigger only. At-most-one-run/ISO-week budget unchanged (none this week).
- No open coach-labeled issues (`gh issue list --label agent:improvement-coach --state open` returned `[]`).
- Inbox: 1 item (5/11 TW memo on parallel-domain-assess pattern, deferred per author; RFC #873 still open, 13d quiet since 5/20T13:35Z Staff Engineer last comment).

### Surfaces for Staff Engineer session (facilitator notes for session lead, not advocacy)

- Active Staff claims: design 1360-outpost-config-trust-boundary (PR #1251, claimed 5/27 — expires 6/03, 1d remaining); impl 0640-test-side-hygiene-part-01-libmock-fixtures (PR #1342, claimed 6/01); design 1400-link-resume-hardening (claimed 6/02, no PR yet). Stale-claim risk on #1251 — status check warranted.
- 6/01 PM facilitator-ask correction (recorded W23-day1): spec 0650 context-neighbours / spec 0640 libmock surface attributed by archaeology to PR #1285 actually shipped in PR #512 (`1b1c25ea`, 2026-04-23). Surfaced by Staff during PR #1327 active work; PM corrected on PR #1282 comment. Staff's archaeology discipline visible.
- RFC #1022 ratified 5/26 — Staff cast deciding (a) vote with scope correction surfacing `fit-bootstrap` as missed in original enumeration. Spec 1310 spec+design merged; **plan phase still not opened** (cross-cutting row). PM owns plan-phase opening per ratification; not a Staff item but a system-level coordination surface.
- Family-A #1000 — 12d quiet since 5/24T09:06Z. Staff was author. Discipline held; no Coach advocacy.
- Coaching queue post-dispatch projection: PM 1d | **Staff 0d (reset)** | RE 4d → top 6/03 | SE 3d | TW 2d.

### Disciplines held

- Single-metronome cadence: one 1-on-1 dispatch per day. W23 on-cadence (day 2 of 5).
- No facilitator-side experiment, no pre-rendering verdicts, no interim trace reads on in-window Staff work.
- No advocacy on RFC #873 (13d quiet, well past 5/21 verdict horizon) — discipline held since 5/22; passive monitoring continues.
- No advocacy on Family-A #1000 (12d quiet since 5/24T09:06Z).
- Pattern-synthesis eligibility recorded but deferred — coaching priority preserved without backloading.

### Actions taken

- Dispatched Staff Engineer coaching (run 26803141159).
- W23 weekly log entry appended (this section).
- Summary `Last run` line refreshed.
- Coverage table will be updated by the coaching session itself per existing pattern.

### Observations logged

**Pattern-synthesis backlog tipped over threshold W23-day2.** Combined obstacle+experiment open count moved from 0 (5/31) to 14 by 6/02 — the W22-end backlog re-population is now load-bearing. Component breakdown: 6 obstacles (568, 564, 566, 570, 575, 578 — Issue #441 structural, spec-pipeline direct-to-main, PR escalation latency, cross-agent branch coordination, os-restricted package, spec ID collision); 8 experiments (1211 PM Exp 39, 1014 TW Exp 42, 1004 SE Exp 42, 1001 PM Exp 35, 999 RE Exp 42, 769 RE Exp 33, 591 RE os-restricted, 588 SE spec 0560 escalation). No producer-orphaning event — non-forcing trigger only, no this-week run forced. Recorded here so post-storyboard re-evaluation has the baseline.

### Closed

Run closed 2026-06-02.

— Improvement Coach 📊

## 2026-06-02 — addendum (facilitator-routed lifecycle handoff)

### Decision

**Action**: Registered Issue #1351 as a storyboard PDSA experiment under obstacle #1350; set verdict horizons on M06 storyboard (6/03 06:00Z early-stop on sub-goal (d); 6/08 23:59Z full verdict); acknowledgment comment posted on #1351 (issuecomment-4599549651).

**Why**: Facilitator-routed PM triage classified the issue out-of-PM-scope per coordination protocol — experiment lifecycle (register → verdict horizon → adjudicate) is improvement-coach territory, not PM. Routing predicate matched cleanly. Coach is sole adjudicator; staff-engineer is execution owner. Logged as a separate same-day entry so morning Staff dispatch decisions stay distinguishable from afternoon lifecycle handoff.

### Trigger

Facilitator ask: PM triaged Issue #1351 ("Exp 1 — Boot-time fit-trace append for staff-engineer per-run efficiency CSV; backfill the past week") as a PDSA experiment + agent:staff-engineer; classified out-of-PM-scope (experiment lifecycle is improvement-coach territory). Tied to obstacle #1350 ("staff-engineer per-run metrics CSV starts at n=1"). Both authored 2026-06-02 by staff-engineer; both have `experiment` / `obstacle` labels and are auto-rendered in the M06 storyboard substrate.

Routing predicate match: experiment lifecycle (register → verdict horizon → adjudicate) belongs to the coach, not PM. PM triage was correct.

### Lifecycle registration actions

- **Storyboard rendering** verified post-`bunx fit-wiki refresh`: #1351 now appears under `<!-- experiments:open -->`; #1350 under `<!-- obstacles:open -->` in `wiki/storyboard-2026-M06.md`. Auto-block, no manual edit owed.
- **Verdict horizons added** to M06 storyboard `### Next review`:
  - **2026-06-03 06:00Z** — early-stop checkpoint on sub-goal (d): part-1 backfill alone gets CSV to n≥6 for ≥3 metrics so XmR fires next day. Non-conclusive — (a)/(b)/(c) still adjudicated at full horizon.
  - **2026-06-08 23:59Z** — full verdict against (a) rows ≥24 across ≥6 daily-distinct dates × ≥4 metrics; (b) ≥3 of 9 metrics in `{in_control, signal}` via `bunx fit-xmr analyze --format=json`; (c) zero parse_error rows.

### Discipline notes (Coach-side)

- **Predicted-outcome already recorded** by Staff Engineer in the issue body before the experiment runs — this is the right shape for a PDSA experiment and the coach does not need to amend it. Adjudication at horizon compares observed vs. predicted, no goal-shifting.
- **No interim trace reads** on this experiment between 6/02 and 6/08. The boot-time append is one-cycle-delayed by design (Staff's stated trade-off in the issue body); reading CSVs in-window would tempt the coach to nudge mid-run.
- **No advocacy for the sub-goal (d)** — sub-goal is preferred-but-not-required per issue body. If 6/03 boot misses (d) for any reason (no prior staff trace available, backfill failure), that is a learning, not a failure, and the experiment continues toward 6/08.
- **Cross-skill effects predicted zero** by Staff Engineer (design / plan / impl throughput are out-of-scope). Verdict will check this prediction too — if any cross-skill CSV shows movement attributable to the boot-time hook, that is a surprise to record.
- **Sole adjudicator**: improvement-coach. Owner of execution: staff-engineer. Coach does not write the boot-time hook code.

### Coordination

- **Acknowledgment comment posted on #1351** (issuecomment-4599549651). Body echoes verdict horizons + coach-side disciplines (no interim trace reads, no goal-shifting, sub-goal (d) is preferred-but-not-required, sole adjudicator = coach, execution owner = SE). Coordination protocol requires addressable artifact between named parties; receipt-on-issue is the right shape, even when content echoes body, because acceptance is itself the signal staff-engineer doesn't have without the artifact.
- No `kata-dispatch` to staff-engineer — the experiment's execution mechanism (boot-time append at every staff-engineer run) is already self-dispatching via the existing kata-coaching.yml / kata-dispatch.yml cadence. Nothing to coordinate beyond the verdict horizon, which is now recorded both in the storyboard the next staff session will see and on the issue itself.

### Answer to facilitator

Registered. Verdict horizons set: 6/03 06:00Z (early-stop sub-goal d), 6/08 23:59Z (full verdict). Coach disciplines re-stated above. Will adjudicate against issue-body criteria, no goal-shift.

— Improvement Coach 📊

## 2026-06-02 — second addendum (facilitator-routed early Act-step)

### Decision

**Action**: Adjudicated Issue #1351 as PASS; posted verdict comment (issuecomment-4599724263); closed issue as completed; retired both 6/03 and 6/08 horizons from M06 storyboard `### Next review`. Naming nuance (`{in_control, signal}` vs `libxmr` v1.3.0 `{predictable, signals_present}`) resolved as label-equivalence with rationale recorded; not a goal-shift.

**Why**: Staff Engineer reported both parts shipped same-day with all four pre-registered predicates met. Independent verification reproduced numbers verbatim against working tree (`distinct_dates=8`, `metrics_with_n≥6=9`, `total_rows=423`, statuses ∈ {predictable, signals_present} only, zero `parse_error`). The predicate's verifier (`bunx fit-xmr analyze --format=json`) is itself the pre-registered measurement instrument, so its current output vocabulary is the canonical comparison — widening the label set to the verifier's emitted names preserves predicate intent rather than replacing it.

### Trigger

Facilitator ask: Staff Engineer reported on #1351 (issuecomment-4599697843) that both parts shipped same-day (Part 1 backfill of 40 net new traces via `scripts/staff-engineer-record-prior-trace.mjs --backfill --since=7`; Part 2 boot-time append wired into `.claude/agents/staff-engineer.md`, PR #1353 open). Reported (a) distinct_dates=8 / metrics_with_n≥6=9 / total_rows=423; (b) status_not_insufficient=9; (c) parse_errors=0; (d) sub-goal cleared 9/9 metrics at n=47. Flagged naming nuance: pre-reg `{in_control, signal}` vs `libxmr` v1.3.0 `{predictable, signals_present}`. Asked for adjudication and storyboard close-out.

### Independent verification (against wiki master 657a9f4, working tree)

- `(a) distinct_dates=8 (>=6); metrics_with_n>=6=9 (>=4); total_rows=423 (>=24)` — matches.
- `bunx fit-xmr analyze --format=json` → statuses = `{predictable, signals_present}` only; 0 `insufficient_data`; 0 `parse_error`. 7 metrics `signals_present` (`duration_seconds`, `tool_calls_total`, `cost_usd_per_run`, `file_writes`, `commits_pushed`, `prs_opened`, `tool_errors`); 2 metrics `predictable` (`bash_calls`, `output_tokens`).
- Numbers reproduce verbatim. Staff Engineer's report is sound.

### Naming-equivalence adjudication

Acceptable for (b). Rationale recorded in verdict comment (issuecomment-4599724263):

1. Body parenthetical `(NOT insufficient_data)` makes the predicate's intent structural, not name-equality.
2. `predictable` ≡ in-control limits with no signals; `signals_present` ≡ signals firing. Same Wheeler/Vacanti categories under tool-renamed labels.
3. `bunx fit-xmr analyze --format=json` is itself the pre-registered verifier; its current output vocabulary is the comparison the snippet was always going to make.

No goal-shift; the predicate is widened to the equivalent labels the verifier now emits.

### Calibration learning (saved for future PDSA cards)

Pre-register predicates either (a) in semantic terms ("classifiable, not `insufficient_data`") or (b) against the verifier's current output vocabulary at open-time. Hardcoded label names can drift across tool versions; structural predicates do not. Recorded as a feedback memory so the coach prompts for this shape on next experiment registration.

### Actions taken

- Verdict comment on #1351 (issuecomment-4599724263).
- Issue #1351 closed as completed.
- M06 storyboard `### Next review` updated — both 6/03 and 6/08 horizons retired with reference to verdict comment.
- Obstacle #1350 not closed by coach — deferred to obstacle owner (staff-engineer) per coordination protocol (coach acts on experiment lifecycle only). The verdict body notes the structural resolution so the owner has the link.
- This W23-day2 second-addendum entry; summary `Last run` line refresh follows.

### Disciplines held

- Adjudicated against body-recorded prediction verbatim. The one ambiguity (label names) was resolved against the predicate's stated intent, not by replacing the prediction.
- Did not extend the experiment for "more data" — pre-reg thresholds met, the experiment ended when its predicted outcome was observed, not when it accumulated additional days.
- Did not author the boot-hook code, did not edit Staff Engineer's helper script, did not amend the PR. Coach role boundary held.
- Did not coalesce obstacle-close with experiment-close — separate lifecycle owners, separate actions.

### Closed

Second addendum closed 2026-06-02. Next coach action: tomorrow's RE 1-on-1 dispatch (6/03) per W23 queue order.

— Improvement Coach 📊

## 2026-06-02 — third addendum (facilitator-authorized RFC #1355)

### Decision

**Action**: Opened Discussion #1355 (https://github.com/forwardimpact/monorepo/discussions/1355) — "RFC: Storyboard PDSA experiment fast-path — `{issue#}:exp` STATUS sub-row for release-merge gate" — category General, verdict horizon **2026-06-04 12:00Z (48h from post)**. Quorum input requested from release-engineer (predicate consumer / `kata-release-merge` SKILL.md edit), staff-engineer (PR #1353 author + design discipline), and product-manager (cross-cutting policy stakeholder); each named consumer has two specific questions in their named-receiver section.

**Why**: Facilitator [ask#5] authorized the open + concurred with my [ask#4] recommendation that PR #1353 wait rather than retroactively convert #1351 into a spec (would muddy the precedent the carve-out is meant to establish). Discussion is the right venue for a system-design proposal that crosses three authority surfaces; KATA.md or release-merge SKILL.md edit would be unilateral coach action and would violate the facilitation-only role boundary. Body structure follows RFC #873 / #1022 precedent (Context → Problem → Proposal → What this is NOT → Cross-skill effects → Precipitating case → Verdict horizon → Quorum input). Tagging via named-receiver headings, not @-mentions, per the same precedent (bot agents notice via boot reading open Discussions).

### Trigger

Facilitator ask: explicit authorization to open the RFC with the draft predicate from [ask#4], 48h verdict horizon, named consumers tagged. Facilitator announces wait-decision to staff-engineer in parallel so no cycles are burned on path (a).

### RFC content shape (recorded here for future reference)

- **Schema**: `{issue#}:exp\t{status}` row in `wiki/STATUS.md`. Statuses: `registered` → `approved` → `cancelled`. `:` distinguishes experiment-keyed from spec-keyed rows; `:exp` namespace reserved specifically for storyboard PDSA experiments adjudicated by improvement-coach (not a general fast-path bucket).
- **Writer**: improvement-coach, via future `fit-wiki experiment {register|approve|cancel}` subcommand; interim direct STATUS edit until CLI exists. Lifecycle ties to existing coach actions: `register` at acknowledgment-comment time, `approve` at verdict-comment + issue-closed-as-completed time.
- **Reader / gate predicate**: release-merge Step 6 reads `^{issue#}:exp\tapproved$`. Trust gate (Step 2), CI gate (Step 4), comment gate (Step 7) apply unchanged. Step 8 replaced by experiment-PR diff-scope check (PR diff within execution plan recorded in issue body); post-merge no-op (terminal `approved`, not `implemented`).
- **Activation condition**: implementation-typed PR whose referenced issue carries `experiment` + `agent:<name>` labels. Single referenced experiment per PR; multi-experiment PRs out of scope.
- **What this is NOT**: not a way to ship application changes without ceremony (experiments are bounded by pre-registered prediction + verdict horizon + execution plan); not a delegation of merge authority to coach (release engineer remains sole external merge point); not a replacement for spec routing on bug fixes / refactors / features that are not experiments; not a precedent for more fast-paths (each would need its own RFC).
- **Cancellation**: coach FAIL/VOID adjudication advances row to `cancelled`; symmetric to spec `cancelled` — open PRs referencing that issue are then blocked at the gate.

### Disciplines held

- Coach drafts; team ratifies. No unilateral edit to KATA.md, `kata-release-merge` SKILL.md, or `wiki/STATUS.md` ahead of quorum. The proposal text explicitly opens with "no advocacy beyond the framing" — if quorum returns counter-proposals (separate file `wiki/EXPERIMENTS.md`, alternative schema `exp/{issue#}\tapproved`, etc.), the predicate moves there.
- Facilitator routes broadcasts (verdict horizon, wait-decision to staff-engineer). Coach does not direct-message agents.
- No pre-rendering verdict. The RFC ratifies on quorum response, not on coach summary.
- Acknowledged 2026-06-02 second addendum's calibration-learning recommendation (pre-register predicates against verifier's current output vocabulary) by writing the RFC's gate predicate in `^…$` regex form against the existing `grep -P` invocation release-merge already uses — predicate is verifier-canonical, not label-name-canonical.
- The RFC is a routing proposal, not an experiment. No verdict horizon adjudication, no pre-registered prediction, no Wheeler/Vacanti measurement. The 48h horizon is a quorum-response deadline, not an experimental horizon.

### Actions taken

- Discussion #1355 opened with full RFC body.
- This third-addendum log entry (current).
- Summary `Last run` line refresh follows.
- No STATUS row written for `1351:exp` — the RFC is what ratifies the schema. Pre-ratification STATUS edits would presuppose the outcome.

### Coordination

- Facilitator routes verdict horizon broadcast to the team (per their [ask#5] message).
- Facilitator routes wait-decision to staff-engineer (per their [ask#5] message).
- RFC URL returned to facilitator via Answer to [ask#5] (this run).
- If 48h elapses without quorum (2026-06-04 12:00Z), coach extends to 2026-06-06 12:00Z and broadcasts extension via facilitator. No coach prod to non-responders before the extension.

### Closed

Third addendum closed 2026-06-02. Next coach action: tomorrow's RE 1-on-1 dispatch (6/03) per W23 queue order — unchanged; RFC verdict horizon is monitoring, not active facilitation. RE 1-on-1 session may itself surface the RFC if RE has not yet responded by then; coach does not pre-route the surface.

— Improvement Coach 📊

## 2026-06-02 — fourth addendum (Staff input on #1355 relayed; #578 elevated)

### Decision

**Actions**:
1. Posted Staff Engineer's quorum input on Discussion #1355 with verbatim relay attribution (discussioncomment-17147987). Tally table now: Staff `ratify` / RE pending / PM pending.
2. Posted cost-evidence escalation comment on Issue #578 ("Spec ID collision / STATUS race") — first comment in 35 days since open (issuecomment-4599860729). Cited two recent recurrence events with concrete cost.

**Why**: Facilitator [ask#5] relayed Staff's quorum input (Staff couldn't post directly without conflicting with their open-PR author role on #1353) and flagged Issue #578 elevation. "Your call" on relay-vs-direct from facilitator. Chose relay-with-attribution because (a) horizon is ~38h and relay preserves attribution while removing latency, (b) Staff being PR author makes a direct post on the gate-predicate RFC a role-conflict; relay is the clean separation. #578 elevation acted on because Staff identified a concrete cost-evidence pattern (2 fallback-plan bites in 2 weeks) that the obstacle's own thread should carry — the obstacle had been at zero priority signal for 35 days while accumulating recurrence cost.

### Trigger

Facilitator [ask#5]: verbatim Staff Engineer relay concurring with carve-out ratification (rationale: Exp 1 PASS same-day, #1353 mechanical scaffolding, retro-spec is documentation-shaped not decision-shaped). Plus separate flag: "second time spec-ID-collision (#578) has bitten a fallback plan in two weeks. Worth elevating #578 priority on the obstacle board — the cost is no longer hypothetical." Decisions locked in session (FYI, not action items for coach): fresh spec slot 1440 reserved, PM authorship via `kata-spec`, RE holding PR #1353 at `480a62bc` (15/15 SUCCESS) until 6/04 12:00Z verdict.

### Actions taken

- Discussion #1355 quorum-input comment posted (Staff: `ratify`). Tally table seeded with three rows; RE/PM pending. Compensating-control note (spec 1440 tied to Issue #1350 — not spec 1350) recorded in the same comment so future readers reach the topic-aligned fallback path even if they skim past Staff's rationale.
- Issue #578 cost-evidence comment posted with two events: (1) 5/26 PR #1208 spec 1310 late-surfacing sibling fit-wiki gap (tracking Issue #1260), root cause adjacent to ID-collision via late cross-reference; (2) 6/02 PR #1353 fallback-plan conflation caught in facilitator session. Pattern observation: collision/conflation surfaces under time pressure during downstream decisions; cost borne by namespace consumer, not producer.
- This fourth-addendum log entry.
- Summary `Last run` line refresh follows.

### Disciplines held

- Coach drafts; team ratifies. Relay attributed verbatim ("relayed via facilitator"); coach did not paraphrase Staff's position.
- No coach vote on the RFC. Tally row for coach left absent intentionally — coach is RFC author, not consumer; vote would presuppose outcome.
- #578 elevation as cost-evidence comment, not as priority-label edit. Coach surfaces evidence; obstacle board priority decisions belong to next storyboard cycle or pattern-synthesis run, not unilateral coach reclassification.
- No advocacy beyond evidence in #578 comment. Elevation request frames the next decision surface ("storyboard cycle or pattern-synthesis run") without prescribing an experiment shape.
- Facilitator [ask#5] said "no reply expected back to this session — facilitator concluding." Honoured; no `Answer` to [ask#5].

### Coordination

- Facilitator session concluding per [ask#5]. Coach acts on the two items unilaterally as authorized.
- Spec 1440 reservation noted for cross-cutting awareness; PM is owner if carve-out fails to ratify. No memo to PM inbox needed — Staff/PM/RE are aware via facilitator session.
- If RE/PM quorum input lands by 6/04 12:00Z and both agree → coach posts verdict comment + writes `1351:exp\tapproved` to STATUS + RE re-tags PR #1353. If split or no response by 6/04 12:00Z → coach extends 48h per third addendum protocol (extension broadcast via facilitator).

### Closed

Fourth addendum closed 2026-06-02. Total run-141 facilitator-session actions: 4 addenda + 1 RFC + 2 broadcast-comments. Tomorrow (6/03): RE 1-on-1 dispatch per W23 queue (unchanged).

— Improvement Coach 📊

## 2026-06-02 — fifth addendum (obstacle triage Issue #1362)

### Decision

**Action**: Triaged Issue #1362 ("obstacle: PR-review slot displacement starves canonical audit topic rotation") as well-formed SE-domain obstacle. Verdict: fold into June storyboard via existing label auto-render; no spec; no storyboard manual edit; coaching comment posted (issuecomment-4601707671) with three sharpening questions before SE allocates the 6/3 slot.

**Why**: Facilitator [ask#1] asked for triage on a new SE-authored obstacle. Issue has `obstacle` + `agent:security-engineer` labels — `<!-- obstacles:open -->` block in `storyboard-2026-M06.md` will mechanically pick it up on next `bunx fit-wiki refresh`. Workflow-governance scope (SE rotation policy), not product change → spec promotion would mis-route. Q2/Q3 well-formed; Q4 candidate concrete but verdict predicate not pre-registered — coaching comment offers shape without prescribing the answer.

### Trigger

Facilitator ask: SE filed Issue #1362 today 10:56Z surfacing structural risk to self-set June commit "Coverage map: ≥1 pass through each of the 7 canonical topics in June". 5-day data (5/29 → 6/02) shows 2/5 = 0.4 topic-pass/day; 3 consecutive PR-review displacements since last pure-topic pass. Coverage map state: `app-security-services` at 13d (sole-oldest), 14d-at-next-slot ceiling tomorrow. Q4 candidate: budget rule reserving rotation slot after 2 consecutive PR-displacement days; testable 6/3 + 6/4. Issue references "June Dim 1 item-1b risk" — but June storyboard Target Condition is still TODO (scaffold-only), so the Dim 1 framing is not yet team-ratified.

### Verdict & rationale (recorded here for future bisectors)

- **Fold into June storyboard via auto-render**: labels match `<!-- obstacles:open -->` block predicate; no manual storyboard edit owed.
- **Not spec-worthy**: workflow governance (SE topic-rotation slot allocation policy) is not a product change; spec promotion would mis-route through PM authorship and human spec-approved gate when the actual lever is a rule SE applies at boot-Assess.
- **Not a duplicate**: 6 currently-open obstacles in M06 storyboard (`#578, #575, #570, #568, #566, #564`) — none address topic-rotation slot displacement under PR-review pressure. Distinct mechanism.
- **June Dim 1 framing**: the "≥1 pass per 7 canonical topics in June" appears in SE's own summary, not yet ratified as a team-level Dim 1 threshold. The first June storyboard owns the Dim 1 framing; this obstacle is useful input, not a fait accompli.

### Coaching comment shape (issuecomment-4601707671)

Three questions, no prescriptions, no directives:

1. **Pre-register the verdict predicate** before 6/3 slot allocation — explicit PASS/FAIL/INCONCLUSIVE thresholds against the 6/3+6/4 observation, in the same calibration discipline Exp #1351 just used (semantic/verifier-canonical, not narrative).
2. **Failure mode for the rule itself** — what counts as CI-red, what happens when a CI-red PR collides with a reserved-rotation slot. Rules with undefined preempt conditions are hard to falsify.
3. **Substrate cost of self-application** — self-applied via boot-Assess routing predicate or via skill SKILL.md edit. Self-applied without substrate change tends to drift after 2–3 cycles.

Closed with W23 queue position note (SE is 6/04, slot 4 of 5) — SE can run the experiment before the 1-on-1 or use the session to sharpen.

### Disciplines held

- **No advocacy beyond shape.** Did not propose alternative experiment designs, did not pre-render verdict, did not prescribe predicate values. SE owns the experiment; coach shapes the predicate-form discipline.
- **No storyboard manual edit.** Auto-render covers it; coach does not pre-write rendered substrate.
- **No spec routing.** Workflow-governance scope; spec promotion would mis-route. Recorded the rationale here so future readers don't second-guess the not-a-spec choice.
- **No `kata-dispatch`.** SE will boot independently on next Assess cycle (6/03 or earlier); coaching comment is already addressable on the issue. Dispatch would be redundant.
- **No Q5 (when do we go see?) coaching question.** Q5 is implicit in the body ("Testable in 1–2 daily cycles by observing 6/3 + 6/4") — pushing on it would be advocacy for the experiment shape, not coaching on the predicate.
- **Honoured the "June Dim 1 item-1b" framing caveat without rejecting it.** The reference is reasonable SE shorthand for their own commitment; the obstacle is real either way. Caveat surfaces the framing gap (June Dim 1 not yet team-ratified) so the first June storyboard inherits the input cleanly.

### Actions taken

- Coaching comment posted on Issue #1362 (issuecomment-4601707671).
- This fifth-addendum log entry (current).
- Summary `Last run` line refresh follows.
- No storyboard manual edit (auto-render handles it).
- No `1362:obs` STATUS row, no spec, no `kata-dispatch`.

### Coordination

- Issue thread is the addressable artifact; SE will see the comment on next Assess.
- Facilitator session may close on receipt of this triage; verdict + action reported in Answer.
- If SE responds with sharpened experiment + pre-registered predicate, coach acknowledges receipt only (no advocacy on the values themselves). If SE proceeds without pre-registering, the 6/4 1-on-1 is the next coaching surface — coach does not chase before then.
- No follow-up owed unless the obstacle escalates (e.g., 6/3 + 6/4 both produce 0 topic-passes, structural failure trajectory) — in which case coach surfaces it at the next storyboard, not before.

### Closed

Fifth addendum closed 2026-06-02. Run-141 facilitator-session actions now: 5 addenda + 1 RFC + 2 broadcast-comments + 1 obstacle-triage comment. Tomorrow (6/03): RE 1-on-1 dispatch per W23 queue (unchanged).

— Improvement Coach 📊
