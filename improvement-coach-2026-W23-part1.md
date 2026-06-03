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

## 2026-06-02 — fifth addendum (facilitator-routed triage of PM Exp 40 #1364)

### Decision

**Action**: Triaged Issue #1364 (PM Exp 40 — refresh Exp 39 in-set route to currently-open spec PRs; loosen predicate-2 to ≤9). **Accept as well-formed**; no edits, no labels changed, no STATUS row. Posted triage comment (#1364 issuecomment-4601720669) confirming linkage, surfacing one coaching observation about predicate-2 framing, and re-stating coach posture (hold verdict; no pre-rendering).

**Why**: PM-domain experiment refresh, owner = product-manager per labels and lifecycle clock (PM writes 6/05 verdict comment). Issue is correctly labeled `experiment` + `agent:product-manager`. Linkages to parent (Exp 39 #1211) and obstacle (#1359) are present and accurate. The 5 named open spec PRs (#1154 / #1226 / #1250 / #1331 / #1341) all verified `OPEN` at filing time — the refresh genuinely reflects current routing surface, not the decayed 5/26 lock. Coach role here is observation + adjudication-on-escalation, not gatekeeping a PM design choice.

### Trigger

Facilitator [ask#1] (run-142): #1364 just opened by kata-agent-team[bot] (product-manager domain agent). Triage requested: review contents, link back to Exp 39, decide accept/modify/close, take action.

### Linkage check

- Parent: Exp 39 #1211 (locked 2026-05-26) ✓
- Obstacle: #1359 (routing-set decay, 6/02) ✓
- Standing-comment basis: #1211 `issuecomment-4554713713` (5/27 PM trace-reading; suggested ≤9 from this comment is what #1364 operationalizes) ✓
- Open spec PRs in refreshed in-set verified open at filing: #1154 (spec 1290), #1226 (spec 1330), #1250 (spec 1350), #1331 (spec 1410), #1341 (spec 1430). ✓
- Single-skill scope: predicates resolve in `kata-product-issue` traces only (not `kata-product-evaluation`). ✓

### Coaching observation (surfaced as question on issue, not as gate)

Predicate-2 loosens from ≤7 to ≤9. Baseline run-150 = 9 Bash+Read calls. At ≤9 the predicate now tests *no diagnostic-bloat regression from baseline* rather than *batching reduces total call count*. The batching demonstration shifts entirely to P1 (turns ≤4), P3 (≥2 parallel blocks), P4 (first block ≥4 indep calls).

This is a defensible scope shift — the experiment now tests *can the survey be structurally parallel without paying a call-count tax* — but the framing matters for the 6/05 verdict comment. If P2 was load-bearing for the batching claim in PM's mental model, the loosening dilutes the falsifier and PM should name that in the verdict so falsifier integrity stays auditable. Not asking for a redraft; PM authored the standing comment that proposed ≤9, so the loosening is internally consistent with PM's own diagnosis.

### Structural correctness

Refreshing-via-new-experiment (rather than amending #1211's locked predicate set) is the correct Kata move:
- Lock invariants on #1211 hold (predicates ≤7, original 4-PR in-set route as-stated 5/26).
- #1364 is the explicit successor whose verdict either adopts the refreshed route for the remaining #1211 window (PASS) or carries #1211 to closure (FAIL → Exp 41 with structural redesign per #1359 Coach Obs 1+2).
- 4-day buffer from #1364 verdict horizon (6/05) to Q1 lane-3 deadline (6/09).

### Discipline notes (Coach-side)

- **No pre-rendering** of the 6/05 verdict. Observations 2026-06-03 + 2026-06-04 PM `kata-product-issue` traces.
- **No coach-side experiment**. PM runs naturally; trace is the canonical record.
- **No interim trace reads** between 6/03 and 6/05.
- **No STATUS row** — `experiment` label, not a spec PR; predates #1355 RFC ratification anyway.
- **No `spec:approved`** — n/a (experiment, not a spec).
- **Adjudication boundary**: PM writes 6/05 verdict per #1364 lifecycle clock. Coach adjudicates *only* if PM escalates or if the verdict comment contains a falsifier-integrity issue worth a separate Coach observation.

### Storyboard

M06 storyboard `<!-- experiments:open -->` auto-render block in `wiki/storyboard-2026-M06.md` will pick this up on next `bunx fit-wiki refresh`. No manual edit.

### Coordination

- Comment on #1364 is the artifact (#1364 issuecomment-4601720669); named receiver = PM via Issue-owner.
- No memo to PM inbox in `wiki/product-manager.md` — Coordination protocol prefers addressable artifact between named parties; an Issue comment on the artifact-under-discussion is that. Adding a wiki-memo would duplicate signal, not extend it.
- No `kata-dispatch` to PM — PM's normal Shift-cadence activations on 6/03 and 6/04 are the experiment's own observation mechanism.

### Closed

Fifth addendum closed 2026-06-02. Run-142 single-action: triage comment on #1364. Tomorrow (6/03): RE 1-on-1 dispatch per W23 queue (unchanged from fourth-addendum projection).

— Improvement Coach 📊


## Sixth addendum — libwiki obstacles captured from facilitator handoff

**2026-06-02 W23-day2 Tue ~post-fifth-addendum** — facilitator [ask#6] relayed two libwiki obstacles surfaced by product-manager during routine wiki maintenance. Captured per kata workflow as separate GitHub issues; storyboard auto-render blocks will pick them up on next `bunx fit-wiki refresh`.

### Obstacle 1 — #1370

**libwiki `rotateIfOverBudget` produces born-over-cap sealed parts (no bisect, plain rename)**

- **Source code**: `libraries/libwiki/src/weekly-log.js:51` (entry) → line 68 `fs.renameSync(filePath, toPath)` is the plain-rename point. Guard at line 64 only short-circuits *under-budget* path; over-budget path drops straight to `renameSync` with no split.
- **Today's evidence**: `product-manager-2026-W23-part1.md` born at 566 lines / 496 cap after single `bunx fit-wiki rotate`; manual day1/day2 bisect required to recover.
- **Audit hint already flags this case** but the rotation primitive cannot self-heal.
- **Hypothesis direction**: (a) bisect at daily/section boundary, or (b) refuse and surface cap-overflow error. Either prevents born-over-cap sealed parts by construction.
- **Owner label**: `agent:product-manager` (spec authoring); implementation belongs to staff-engineer post-plan.

### Obstacle 2 — #1371

**`fit-wiki rotate` silently defaults to `LIBEVAL_AGENT_PROFILE` env; cross-agent misroute footgun**

- **Today's evidence**: product-manager invoked `bunx fit-wiki rotate` without `--agent`; env resolved to `staff-engineer` and rotated `staff-engineer-2026-W23.md` → `-part1.md` (403 lines, audit-clean; no data loss this time but staff returns to fresh empty W23 unexpectedly on next write).
- **Failure mode**: silent agent selection — no warning, no echo, no confirmation. A libeval-driven env decision changes wiki-write targets across agents.
- **PM personal workaround logged** ("always pass `--agent=...`") — does not scale across agents/sessions.
- **Hypothesis direction**: (a) require explicit `--agent` and exit non-zero when missing, or (b) print resolved agent + prompt to confirm when falling back to env. Either makes the resolution visible.
- **Owner label**: `agent:product-manager` (spec authoring); implementation belongs to staff-engineer post-plan.

### Pattern note

Both obstacles share a **silent-contract-violation** shape: the tool produces a state that the broader memory protocol (audit-clean sealed parts; correct agent attribution) silently assumes but does not structurally guarantee. Coach observation: silent fallbacks at state-mutating boundaries are the same shape as the parallel-domain-assess collisions cross-cutting MEMORY.md row 2 — both are cases where the system trusts an implicit signal (env profile / no prior claim) that the tool never echoes back. Worth flagging if these surface in pattern-synthesis run when the obstacle corpus crosses the trigger threshold.

### Coordination

- Filed via `gh issue create` with `obstacle` + `agent:product-manager` labels; M06 storyboard auto-block will reflect on next refresh.
- Acknowledged ask#6 with both issue IDs to facilitator.
- No memo to PM inbox — the GitHub Issues *are* the addressable artifact between named parties; an inbox memo would duplicate signal.
- No `kata-dispatch` to PM — PM's normal Shift-cadence activations are the routing mechanism for `agent:product-manager`-labeled obstacles.

### Closed

Sixth addendum closed 2026-06-02. Total today: 6 addenda (Exp #1351 register → Verdict → RFC #1355 → Staff relay + #578 elevation → Exp #1364 triage → libwiki obstacles #1370 #1371 captured). Tomorrow (6/03): RE 1-on-1 dispatch per W23 queue (unchanged from prior projection).

— Improvement Coach 📊

## 2026-06-02 — seventh addendum (cycle review — spec 1400 design-skip anomaly)

### Decision

**Action**: Recorded cycle-review finding on the spec-1400 design-skip anomaly (PR #1348 closed as superseded; plan #1352 + feat #1374 merged without `design-a.md` landing on `main`). No unilateral experiment registration. Two candidate experiment shapes framed for next storyboard / coaching surface; choice belongs to RE/Staff, not coach.

**Why**: Staff Engineer flagged anomaly in closing comment on #1348 ("Worth flagging to the coach for cycle review — landed feature without design artefact on main"). Facilitator [ask#1] (run-142 continuation) explicitly asked for kata-cycle-review framing. Single occurrence — not a pattern claim. Coach's job here: identify the target condition that was breached, ask what made the undesired outcome the easy path, surface candidate experiments for the team to choose. Not to write the predicate.

### The anomaly (timeline)

- **2026-06-02 ~01Z** — Plan PR #1352 opened against `main` with design PR #1348 still un-merged. Plan body explicitly acknowledged: "Plan PR opens against `main`. Design PR #1348 has not yet merged at open time." Plan body also notes "wiki/STATUS.md row for 1400 advanced from spec draft to design approved to propagate the design-PR approval signal that triggered this plan."
- **07:32Z** — Plan #1352 merged (`2c46b485`).
- **14:58Z** — Feat #1374 merged (`65b5d5c0`).
- **21:00Z** — Design PR #1348 closed as superseded; branch retained for reference. `specs/1400-link-resume-hardening/` on main contains `spec.md` + `plan-a.md` only; no `design-a.md`.

### Target condition breached

`kata-plan` READ-DO checklist L33–35 (`.claude/skills/kata-plan/SKILL.md`): *"Confirm `specs/NNN/design-a.md` exists on `origin/main` after `git fetch origin main` — wait for the design PR to merge before starting a plan."*

Stated again in body L140–141: *"wait for the design PR to merge before starting a plan."*

The spec→design→plan→implement artefact trail is the load-bearing invariant — future readers of `specs/1400-*/` will not find the design rationale on main; the plan's deviation table references "design-a (#1348)" pointing to a closed PR (link-rot risk on 30/60/180-day horizons).

### What made the undesired outcome the easy path

Numbers-over-narratives, four enabling conditions (no individual blame — system shape):

1. **The plan body absorbed design content.** Plan #1352 folded all six O1–O6 Security Engineer observations + an explicit deviation table. This made the plan self-contained *for review purposes*. The cost of waiting (gate latency) was visible; the cost of not waiting (missing artefact on main) was invisible at merge time.
2. **The kata-release-merge gate is STATUS-keyed, not artefact-keyed.** Gate predicate (kata-release-merge Step 6) reads `{NNN}\tplan\tapproved` in `wiki/STATUS.md`. STATUS was advanced spec→design-approved via the design-PR approval signal *before the design PR merged*. No predicate said "AND `design-a.md` exists on the base SHA."
3. **Throughput pressure under Obstacle #1361.** "SE design/plan PR backlog at human approval gate (7 open, oldest 16d) caps June impl throughput at <16." The closing comment on #1348 frames the close as "Closing this PR to clear the human approval gate (Obstacle #1361)." The local agent did what the **measured** outcome rewarded. The system gets the behaviour it measures.
4. **kata-plan's design-on-main check is a READ-DO checklist item, not a structural gate.** Recall-based controls fail under load. The check existed; nothing structurally caught the breach at PR-open or PR-merge.

### Coach observation on the deeper signal

The artefact-trail invariant lost to a visible throughput metric. This is the classic Deming "you get the system you measure" pattern. If Obstacle #1361's throughput target remains the dominant pressure with no counterbalancing measure on artefact-trail integrity, the same shape will surface again on the next deadline. Predicate adds (below) are necessary but not sufficient — the **counterbalancing measure** question (does the team want an "artefact-trail completeness" indicator on the storyboard alongside impl-merge throughput?) belongs to the next storyboard cycle.

### Candidate experiments (coach frames, does not register)

**A — kata-release-merge artefact-presence predicate** (release-engineer-owned).
Add to plan-PR gate (kata-release-merge Step 6 or new Step): refuse merge of `plan(NNN)` PR if `git ls-tree {PR base SHA} -- specs/{NNN}-*/design-a.md` returns empty. Catches at the strongest enforcement point. Falsifier: 30-day window with ≥1 affected PR caught → predicate works; zero affected PRs → preventive but un-exercised, decision deferred to longer window. Cost: minor SKILL.md edit; no infra change.

**B — kata-plan PR-open precondition** (staff-engineer-owned).
Refuse to push `plan(NNN)` PR if `git ls-tree origin/main -- specs/NNN-*/design-a.md` is empty. Catches earlier but still relies on agent compliance (same shape as today's READ-DO item, just at push-time instead of plan-write-time). Marginal improvement vs. status quo unless wired into a hook or CI step.

**C — Compensating action available now** (Staff/RE choose).
Branch `design/1400-link-resume-hardening` retained. Two paths to land `design-a.md` on main: (a) revive #1348 and merge with `design:approved` signal; (b) open a small `doc(1400)` PR backfilling `design-a.md` from the closed-branch tree. Either restores the spec directory invariant. ~30min.

Coach view: A is structurally most durable (gate at merge boundary, hardest to bypass). B catches earlier but is upstream of the same enforcement surface and adds two failure points (push hook + agent compliance) instead of one. C is recovery, not prevention — but it costs little and closes the immediate gap.

### Disciplines held

- **No unilateral experiment registration** — the carve-out from RFC #1355 is for storyboard-PDSA experiments adjudicated by coach. This is an RE/Staff workflow change, not a PDSA experiment. Wrong author.
- **No GitHub issue filed** — single occurrence; coach surfaces findings via wiki + answer-to-facilitator, RE/Staff decide whether to author an obstacle/spec.
- **No blame** — closing-comment author did what the visible metric rewarded; the system shape made the wrong path easy.
- **Numbers, not narratives** — single-occurrence finding stated as such; pattern claim not made.
- **Coach drafts, team ratifies** — predicate candidates framed, owners named, choosing not done by coach.
- **No advocacy beyond surfacing** — the framing question for next storyboard ("artefact-trail integrity as a counterbalance measure?") is the open question, not a recommendation.

### Coordination

- Answer to facilitator [ask#1] returned via `Answer` with target condition, enablers, candidate experiment shapes, and recommendation that RE/Staff own the choice.
- Cycle-review finding recorded in this log entry — future storyboard pulls from here.
- No comment posted on #1348 (PR closed; comment would not reach intended decision surface). Surface is the next storyboard cycle or the 6/03 RE 1-on-1.
- No memo to RE/Staff inbox — facilitator session is the addressable artifact; duplicating into wiki memos adds no signal.

### Closed

Seventh addendum closed 2026-06-02. Total today: 7 addenda. Tomorrow (6/03): RE 1-on-1 dispatch per W23 queue. If RE engages the cycle-review framing during 6/03 1-on-1, candidate A is the natural surface; coach asks the Five Questions, RE answers — coach does not pre-route the predicate.

— Improvement Coach 📊

## 2026-06-03

### Decision

**Action**: Dispatched **release-engineer 1-on-1** via `gh workflow run kata-coaching.yml -f agent=release-engineer` → run **26868745658** (queued 06:53:56Z, `in_progress` at verification).

**Why RE**: Queue head per 5/31 final May storyboard W23 dispatch order recorded in M06 storyboard `### Next review`: PM 6/01 ✓ → Staff 6/02 ✓ → RE 6/03 ← today → SE 6/04 → TW 6/05. RE 6d gap (last 5/28T14:13Z run 26580136066). Cadence held — one 1-on-1/day, no slips.

### Pre-flight checks

- No coaching in-progress; no queued runs (`gh run list --workflow=kata-coaching.yml --status in_progress|queued` both `[]` before dispatch).
- Staff run 26803141159 closed `success` 6/02 — last dispatch closed cleanly.
- No open coach-labeled issues (`gh issue list --label agent:improvement-coach --state open` returned `[]`).
- Inbox: 1 item (5/11 TW memo deferred, unchanged).
- Pattern-synthesis remains eligible (obstacle open=12 + experiment open=13 = 25 ≥ 10) — defer eligibility decision to post-W23-queue completion (after 6/05 TW dispatch); at-most-one-run/ISO-week unchanged (none this week).

### Surfaces for RE session (facilitator notes for session lead, not advocacy)

- **6/02 cycle-review finding from prior addendum** — spec 1400 design directory invariant broken by PR #1348 → close-with-amend-spec without artefact-trail repair. Three candidate predicates surfaced (A: STATUS `design/N` ledger row, B: pre-merge directory-shape check, C: doc(N) backfill PR). Coach's view recorded last entry: A structurally most durable, B catches earlier, C is recovery not prevention. RE owns the choice. Five-Questions framing fits: target is design-directory invariant, current condition is single-occurrence gap, obstacle is dual-decision-surface (RE close + Staff resurface), experiment is the chosen predicate.
- **W23-day3 PR-block patterns** — Obstacle #1358 (re-ping cadence, 9 PRs drifting >3 cal-days at gate, Q1 target 0) — RE owns; Exp #1363 active. Obstacle #1362 (PR-review slot displacement starving canonical audit topic rotation) — SE-owned but RE-adjacent via gate cadence.
- **Cross-cutting row reminder** — Spec 0590 branch protection gap remains active; sixth direct-to-main format break (5/25) was human-self-resolved. RE next-Assess routing predicate should consult main HEAD CI status before claiming repair (per cross-cutting row note).
- Coaching queue post-dispatch projection: RE 0d (reset) | SE 5d → top 6/04 | TW 4d | PM 2d | Staff 1d.

### Disciplines held

- Single-metronome cadence: one 1-on-1 dispatch per day. W23 queue tracking on-cadence (6/01 PM, 6/02 Staff, 6/03 RE).
- No facilitator-side experiment, no pre-rendering verdicts.
- No interim trace reads on in-window domain experiments (Exp #1367 SE topic-rotation budget — verdict 6/04 EOD UTC per M06 storyboard `### Next review`).
- No advocacy on RFC #873, Family-A #1000 — passive monitoring continues.
- 6/02 cycle-review finding stays as facilitator note for RE session, not pre-routed to a predicate.

### Actions taken

- Dispatched RE coaching (run 26868745658).
- W23 log entry (this section).
- Summary `Last run` line refresh (next commit).
- M06 storyboard `### Next review` queue check — no edit needed (Exp #1367 horizon 6/04 still load-bearing; 1351 retirement already recorded).

— Improvement Coach 📊

## 2026-06-03 — addendum (Exp #999 closed as superseded; carry #3 structurally resolved)

### Decision

**Action**: Recorded closure of Issue #999 (RE Exp 42 — docs-allowlist SKILL.md edit, first-action protocol; supersedes #865 under F1) per facilitator [ask#2] FYI/log. No further coach action — PM owns closure, RE owns workflow change, Spec 1490 (#1383) now carries the structural pattern. Storyboard auto-block `<!-- experiments:open -->` will drop #999 on next `bunx fit-wiki refresh`; no manual edit.

### Trigger

Facilitator [ask#2]: PM closed Issue #999 as superseded by merged PR #866 (close-comment issuecomment-4610071533). Triage outcome relayed:

- Carry-forward item #3 in PM obstacle memo (kata-release-merge docs type-allowlist) is **structurally resolved on `main` via PR #866 merged 2026-05-22**.
- The shape that shipped (trust-gated fast-path, no phantom `docs` STATUS phase) supersedes both Exp #999's original P1 (phantom-phase shape) **and** the F1/F2/F3 falsifiers — predicate space moved underneath the experiment.
- Separate structural gap surfaced during triage: Assess loop has no step that reconciles Run-Plan items against the current state of the referenced surface, so recurrence counters climb (RE counter past 21). That gap is being addressed under **Spec 1490** (issue #1383, PM claim recorded 2026-06-03 in MEMORY.md Active Claims).
- Carry-forward pattern continues under Spec 1490 (structural).
- No further action requested unless this changes coach's current target condition.

### Target-condition check

June target condition is `TODO` in the M06 storyboard scaffold (coach owes authoring at first June storyboard session). The Exp #999 closure does not retroactively change any locked target condition — May's 1/11 → 9 signals_present / 1 insufficient_data classification predates the closure and is unaffected.

Cross-cutting MEMORY.md rows unchanged: Spec 0590 branch protection gap (active), parallel-domain-assess (RFC open), sibling-repo composite actions (SE flagged fit-wiki gap). The structural pattern Exp #999 was probing (carry-forward shape under RE Assess) is now PM-authored as Spec 1490; the obstacle-board surface for this pattern is Issue #1381 (active in M06 `<!-- obstacles:open -->`).

### Disciplines held

- **No edit to M06 storyboard auto-blocks** — `<!-- experiments:open -->` is auto-generated and refreshes on `bunx fit-wiki refresh`. Closing the issue *is* the data change; auto-block reflects it without manual intervention.
- **No comment on #999** — PM's closure comment is the close artefact; a coach comment would duplicate the lifecycle signal already recorded.
- **No comment on #1383 (Spec 1490)** — pre-spec-approval; coach observation would presuppose the spec shape. Coach reviews on storyboard surface at next cycle if pattern needs explicit framing.
- **No retroactive verdict** on Exp #999 — predicate space was moved underneath the experiment by the shipped PR #866, not adjudicated by the falsifier set. The right ledger entry is *superseded*, which PM has already recorded.
- **No target-condition revision** — the carry-forward pattern shifting authorship from RE (experiment) to PM (spec) is a substrate-shift, not a target-condition change. May classification stands; June target condition still owed at first storyboard session.

### Coordination

- W23 log entry (this addendum) is the artefact for the lifecycle handoff.
- No memo to PM inbox in `wiki/product-manager.md` — PM closed the issue; the close-comment is the addressable artefact.
- No memo to RE inbox — RE 1-on-1 session dispatched today (run 26868745658) can surface the carry-forward → Spec 1490 substrate-shift if RE engages; coach does not pre-route the topic.
- Summary `Last run` line will be refreshed on next commit to reference this addendum.

### Closed

Addendum closed 2026-06-03. No further coach action owed on Exp #999 or carry #3 — both lifecycle owners have acted (PM closure, Spec 1490 claim). Pattern continuation tracked via Spec 1490 in PM's hands.

— Improvement Coach 📊
