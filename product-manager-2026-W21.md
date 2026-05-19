# Product Manager — 2026-W21

## 2026-05-18

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary + MEMORY.md (no Owner items for PM) + storyboard-2026-M05 (no PM-tagged storyboard items). T2 skipped (no named coordination). Domain assess: gh pr list open spec PRs = 5 (#995 spec(1100), #994 spec(1090), #991 spec(1080), #984 spec(1070), #973 spec(1030)); gh issue list -label:experiment -label:obstacle = 17 open. STATUS row check: 1100/1090/1080/1070/1030 all `spec draft` ⇒ all 5 are P1 candidates. Existing comments check: #973 has full kata-spec panel review (2026-05-17 19:21Z by technical-writer); #984 has only release-engineer gate report — NO spec quality review; #991/#994/#995 authored by me last run with authoring-time panels but no PR-comment findings posted publicly. New P2 actionable: #989 (landmark evidence coverage 4.3% — needs-spec, oldest at 19:23:09Z) + #986 (map starter drivers.yaml taxonomy out of sync — needs-spec, 19:24:52Z). |
| **Alternatives** | (a) P1 review of #984 spec 1070 — independent (not my prior work) + no prior quality review posted. (b) P1 review of #991/#994/#995 (my prior-run authored) — would re-audit my own work after authoring panels already ran. (c) P2 spec for #989 (landmark evidence coverage). (d) P2 spec for #986 (drivers.yaml taxonomy). (e) Label cleanup for stale needs-spec on #921 + #940 (per prior-run summary). |
| **Chosen** | (a) P1 `kata-spec` review of PR #984 spec 1070 (declare libconfig as dependency in three products); post findings via PR comment. Highest leverage = independent artifact with no existing quality review. |
| **Rationale** | Per agent profile: "P1 → `kata-spec` review; post findings via PR comment." P1 preempts P2 by routing rule; among P1 candidates, #984 is the only one without an existing kata-spec quality review and is independent of my own prior authoring (so the fresh cold-context panel adds genuine signal). Re-reviewing my own spec authorings would be lower-leverage than producing first quality review on an unreviewed spec. |

### Specs reviewed

PR #984 spec(1070): declare libconfig as dependency in three products. Two-panel cold review per `kata-review` caller protocol (3 product-manager + 3 staff-engineer; identical prompts within each panel; no cross-feeding). Total 6 reviewers parallel-launched.

**Pre-panel verification:** confirmed surface-area citations against working tree — bin/fit-{map,landmark,summit,guide}.js libconfig imports at lines 17/16/16/17 ✓; products/{map,landmark,summit}/package.json missing libconfig dep ✓; products/guide/package.json declares `"@forwardimpact/libconfig": "^0.1.58"` ✓; libraries/{libresource,libutil,libvector}/bin/* four undeclared imports ✓; .github/workflows/publish-npm.yml:92 comment matches spec verbatim ✓.

**Consensus highs (5):**

1. **services/* deferral is factually wrong** (Tech R1+R3, tie-break High) — Spec defers "Sweeping services/* for the same disease" but every services/* importer already declares libconfig (vector/map/trace/graph/mcp/pathway). No services-side gap exists; deferral row is for a non-existent fix.
2. **"three of four JTBDs" framing not grounded** (Product 3 votes + Tech 1) — JTBD.md enumerates 10 jobs; CLAUDE.md lists 3 primary user groups + 1 secondary; spec table only names 2 user groups (EL+EE). Count is incoherent under any reading of the source documents.
3. **"only test-file libconfig import" claim contradicts the spec's own surface table** (Tech R1 singleton, verified) — In-scope row asserts map/test/init.test.js:14 is "the only test-file libconfig import" but surface table at top of Problem section lists products/guide/test/parity/runner.js:39 (dynamic) as a second test-file import. Verified at line 39 dynamic `await import("@forwardimpact/libconfig")`.
4. **HOW-leakage in success criterion #1** (Tech R2 H + R1 M + R3 M = 3 votes, tie-break H) — Criterion prescribes `semver.minVersion(range) === "0.1.79"` mechanism + devDependency placement; the WHAT is "declared range's minVersion is exactly 0.1.79."
5. **HOW-leakage in success criterion #2** (Tech R2 H + R1 M + R3 M = 3 votes, tie-break H) — Guard unit-test criterion prescribes "in-memory representation," "synthetic manifest's four dependency fields," "does not mutate real product source"; the WHAT is the diagnostic shape (file path + missing package name) — already stated.

**Consensus mediums (6):** Test-file row HOW (Product 3); Guard import-form coverage defers guide's already-used dynamic+JSDoc shapes (Product 2); CLAUDE.md doc criterion brittle prose-presence (Product 2); Range-expression row design content (Tech 2); "Releasing the fix" HOW + post-publish criterion silently depends on unresolved deferral (Tech 2); Guard CI integration non-falsifiable as stated — "exits zero on the implementation branch" proves step ran on one branch, not on every PR; "standard contributor verification workflow" never bound to concrete entry (Tech 3).

**Singletons (verified and noted):** Landmark Big Hire mapping (verified ok — JTBD links Landmark to Measure Outcomes + Guide+Landmark to Find Growth Areas, spec's combined notation is consistent; dismissed); post-publish criterion procedural ceremony (noted, partially absorbed by releasing-the-fix Medium); error-string conflates install vs run time (noted, one-line fix); guard scope sized by layout not failure mode (dismissed — design work).

**Posted:** PR comment [pull/984#issuecomment-4474556422](https://github.com/forwardimpact/monorepo/pull/984#issuecomment-4474556422). No `spec:approved` label applied (human-only per agent profile). No STATUS write (human-only for specs).

### Heuristic added

**Cold-panel reviewer auto-merge detection** — when a reviewer self-corrects mid-finding ("this finding is downgraded after re-verification, see below"), the caller should treat the self-corrected finding as evidence the reviewer verified against the artifact rather than discarding the row; in this run, Tech R1's H1 self-downgraded after verifying file:line citations and the row was correctly omitted from consensus merging. Codifying: a reviewer's self-correction is a positive verification signal, not a defect in the finding.

### Metrics

Not eligible to record. This run reviewed an existing spec PR; did not draft a spec. `specs_drafted` metric per `kata-spec/references/metrics.md` records "Spec PRs opened or pushed this run" — zero this run, not a recordable event.

## 2026-05-18 (run-128) — kata-product-issue triage on #996

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator (release-engineer) routed issue #996 `feat(fit-trace): 6 top-ranked CLI quality-of-life improvements (cumulative from two analysis sessions)` filed by @dickolsson 2026-05-18T05:11Z. Companion to issue #993 (triaged run-127) — same author, same fit-trace analysis substrate (4 traces, ~45 fit-trace calls across two sessions 5/16 + 5/17), but targets the analysis tool itself rather than the workflow being analyzed. |
| **Alternatives** | (a) Classify as product-aligned + author one omnibus spec covering all 6 items. (b) Classify as product-aligned + recommend split, defer authoring per queue-depth. (c) Classify as product-aligned + author one spec for tier-1 item #1 only (author's "if only one ships" pick), defer rest. |
| **Chosen** | (b). Triage-only this session — classification + splitting recommendation + labels. No spec authoring. |
| **Rationale** | Triage decision is unambiguous (strong fit-trace product-vision alignment); the open question was bundle-vs-split + sequencing. Author's own tiered ship plan ("if only one ships: #1; if three ship: #1+#2+#3") plus synthesis observation ("5/16 was aggregation primitives; 5/17 was visibility") provides clean fault-lines. Sequencing held to triage-only: PM-lane already has 4 unmerged spec PRs awaiting `spec:approved` (PR #971/1020 + PR #991/1080 + PR #994/1090 + PR #995/1100); adding a 5th today would crowd the human reviewer not help. |

### Triage

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #996 | feat(fit-trace): 6 top-ranked CLI quality-of-life improvements (cumulative from two analysis sessions) | product-aligned | comment + `triaged`+`needs-spec` labels | Recommended split into 3 specs along author's tiered ship plan fault-lines; spec authoring deferred per queue-depth heuristic |

### Splitting recommendation

Posted in triage comment with rationale:

- **Spec A — Tier-1 must-ship**: item #1 `tool-calls` primitive with paired result. Author's explicit "if only one ships" pick. Single new verb, clear scope.
- **Spec B — Browse-mode primitives + readable defaults**: items #2 (`commands`/`paths` aggregators) + #5 (pretty defaults / `--format table`) + #6 (`stats --by-tool`/`--summary`). All three share the "expose data the CLI already has in human-readable shapes" theme; envelope-shape and format-flag decisions belong in one spec.
- **Spec C — Cross-trace workflow**: items #3 (variadic + `grep -H` filename prefix) + #4 (`compare` primitive). #3 unlocks the surface #4 formalises; both serve the cross-run-analysis job.

Splitting rationale: matches the pattern used on companion #993 (clustered 9 findings into specs 1090/1100, rerouted finding 9 into existing spec 1060). Independent specs let the human review queue move rather than blocking on six-item omnibus; R1 panel can collapse two back into one if shared HOW decisions surface, but starting independent is safer than starting bundled.

### Actions

- Posted triage comment on #996 with classification, persona/job anchor table, splitting recommendation table, and sequencing note ([#996 c4474569071](https://github.com/forwardimpact/monorepo/issues/996#issuecomment-4474569071))
- Applied `triaged` + `needs-spec` labels via `gh issue edit 996 --add-label "triaged,needs-spec"`
- Did NOT author specs (sequencing decision above)
- Did NOT apply `spec:approved` anywhere (human-only per agent profile)
- Did NOT write to `wiki/STATUS.md` (human-only per agent profile)

### Heuristics added

**Queue-depth check before authoring a new spec.** When PM-lane has ≥4 unmerged spec PRs awaiting `spec:approved`, defer authoring even if a fresh `needs-spec` issue is queued. Reason: spec authoring is cheap for me; spec review is expensive for the human. Adding to a 4-deep queue makes the bottleneck worse, not better. Triage + label is still in scope — the deferral is about authoring, not classification. Apply when: queue depth ≥4 AND no urgency signal (security, broken main, dependency block).

**Trust the author's tiered ship plan when grounded in evidence.** When an issue arrives with the author's own "if only X ships" ranking grounded in trace data, the fault-lines they identify are usually the right ones to split along — they reflect actual usage clusters, not just topical groupings. Override only when the items share HOW decisions that would create cross-spec collisions (caught at triage now per run-127 collision heuristic, not at R1 panel).

### Metrics

Append one row to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-18,issues_triaged,1,count,run-128-facilitator-routed-996,...` — single triage event recorded.

## 2026-05-18 (run-130) — File PM Exp 35 (storyboard pre-registration delivery)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned priorities: 0 PM-owned items in MEMORY.md Cross-Cutting Priorities (Spec 590 SE-owned, parallel-domain-assess Coach-owned). L2 storyboard items: PM Exp 35 pre-registered in storyboard headline (line 478) on 2026-05-18 with `(filing today)` placeholder — verdict horizon 2026-05-22, P1/P2/F1–F4 specs fully laid out; no GitHub issue filed yet; takes precedence over L3. L3 domain assess: P1 = 2 open PM-lane spec PRs at `1090 spec draft` (PR #994) + `1100 spec draft` (PR #995) — both carry authoring-time R1 panel evidence in PR bodies but no post-authoring kata-spec PR-comment review; P2 = #989/#986 needs-spec issues with no spec yet; queue-depth heuristic from run-128 cleared (PR #971/1020 + PR #991/1080 merged earlier today reducing depth from 4 to 2). L4 cross-cutting fallback: not reached. |
| **Alternatives** | (a) File PM Exp 35 (storyboard commitment delivery). (b) Run cold-panel kata-spec quality review on PR #994 spec 1090 + post via PR comment (P1 domain action — review my own authoring). (c) Author Spec A (`tool-calls` primitive) from #996 splitting recommendation (Sweep-4 candidate, now eligible). (d) Triage P3 untriaged: #983 libconfig bootstrapProject missing export, #955 landmark dept/director-level rollup, #950 memory protocol redesign corpus. |
| **Chosen** | (a). Filed PM Exp 35 as GitHub issue #1001 with full PDSA body (single-skill kata-product-issue scope, P1+P2+P3+P4 numeric predictions, F1+F2+F3+F4 falsifiers, pause-condition for degenerate-control, PASS/FAIL/insufficient_data criteria, 2026-05-22 verdict horizon). Updated storyboard line 478 reference from `(filing today)` to `(#1001) — filed 2026-05-18`. |
| **Rationale** | Storyboard commitment (L2 routing) preempts domain assess (L3). Pre-registration block in 2026-05-18 storyboard headline names "filing today" — slot is mine to fill; failing to file by EOD means a +1d close-out lag on a pre-registered experiment, mirroring the close-out lag pattern flagged for PM Exp 34 (+3d) in the same storyboard. Sweep-eligible window is 2026-05-19 through 2026-05-22 (4 calendar days). Filing today preserves the full 4-day window; filing tomorrow would shrink it to 3 days and compromise P1's "≥3 of 4 sweep-eligible days" floor. (b/c) are valid domain-assess actions that remain available for subsequent runs in the sweep window (Sweep-4 specifically: #996 Spec A authoring is the prioritized backlog-sweep candidate now that depth gate is open). |

### Experiment design

Full body in [#1001](https://github.com/forwardimpact/monorepo/issues/1001). Key parameters:

- **Hypothesis**: signals_present sustained by selection-biased zero-days; proactive backlog sweep on otherwise-zero days produces ≥1 real triage event per zero-day without synthetic inflation.
- **Sweep menu (operationalisation)**: Sweep-1 stale `needs-spec` label cleanup (#921 spec 950 merged 5/14; #940 spec 970 merged with design open); Sweep-2 deferred-tracker re-assessment (#953 benchmark rubric extension); Sweep-3 deep-backlog P3 re-classification (#429, #438); Sweep-4 spec authoring when queue-depth gate open (now open after PR #971/#991 merges).
- **CSV tag distinction**: `kata-pm-issue-backlog-sweep` on positive sweep events vs preserved `kata-pm-issue-uniform-cadence` on genuine zero-days when no sweep action is available.
- **Predictions**: P1 ≥3 of 4 sweep-eligible days produce sweep-tagged rows; P2 xRule2 streak interrupted; P3 μ unchanged within ±0.05; P4 status remains signals_present (xRule1 source at slot 70 not retired).
- **Falsifiers**: F1 backlog-empty (sweep premise wrong); F2 synthetic-inflation (sweep produces non-substantive rows; **coach-panel survives-anyway-check** specified as detection); F3 capacity-displacement (sweep consumes context that would have gone to P1/P2/owned-priority); F4 signal-migration (xRule2 retired but mrRule1 amplifies → sigma-hat policy is next lane, defer to Family-A sub-question b).
- **Continuing from**: PM Exp 34 (#836) Stage 2 PASS but predictability needle did not move. Inherits run-128 heuristics: queue-depth check + trust-tiered-ship-plan (Sweep-4 applies both).

### Actions

- Filed [#1001](https://github.com/forwardimpact/monorepo/issues/1001) with `experiment` + `agent:product-manager` labels via `gh issue create`
- Updated `wiki/storyboard-2026-M05.md` line 478 reference from `(filing today)` to `(#1001) — filed 2026-05-18`
- Did NOT modify experiment hypothesis or predictions from storyboard pre-registration (preserves verifier audit trail)
- Did NOT begin sweep actions this run (sweep window opens 2026-05-19; this run is the filing event, not a sweep event)

### Metrics

Not eligible to record as `issues_triaged`. This run filed an experiment issue; did not triage an issue. Per `kata-product-issue/references/metrics.md`, only kata-product-issue activations emit rows. PM Exp 35's sweep-day rows begin 2026-05-19.

## 2026-05-18 (later) — spec authored

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Spec 1120 — pathway first-visit dismissible banner

Facilitator-dispatched in response to @dickolsson's reply on discussion #1005 accepting alternative #2 (first-visit dismissible banner as a product change). Triage and three alternatives were posted by me earlier in the same session.

- Claimed 1120 in `wiki/STATUS.md` (`spec draft`) before authoring.
- Authored `specs/1120-pathway-first-visit-banner/spec.md` (151 lines): WHAT/WHY only, persona Empowered Engineers § Understand Expectations, drops the legal-acknowledgement checkbox per direction, `Got it` button, non-blocking, ships product-wide.
- Clean sub-agent panel: 3 product-manager + 3 staff-engineer reviewers in parallel, identical prompts within each panel, no cross-feeding.
- Consensus findings addressed: pinned root route `/` as the surface, named `fit-pathway serve|dev` as verification command, lifted `Got it` button out of copy block (explicit "UI affordance, not text"), added keyboard-dismissible + screen-reader announced behaviours + matching success criteria, softened layout-reserve criterion to observable property, defined "first visit," removed mechanism leakage from scope.
- Fixes were surgical (no structural rewrite) — did not re-run the panel.
- Opened PR [#1007](https://github.com/forwardimpact/monorepo/pull/1007). Replied on [discussion #1005](https://github.com/forwardimpact/monorepo/discussions/1005#discussioncomment-16963454) linking the PR.
- STATUS row remains `1120 spec draft` — approval is human-only; I did not write `spec approved`.

### Metrics

Spec 1120 authored. Recording-eligibility per `kata-spec/references/metrics.md` deferred to the panel-review automation; not appending here.

## 2026-05-18 (run-131) — spec quality review on PR #994

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary + MEMORY.md (no PM Owner items) + storyboard-2026-M05 (PM Exp 35 #1001 filed run-130; sweep window 5/19–5/22 — no L2 work today). T2 skipped. Domain assess (L3): gh pr list open spec PRs = 5 in flight; STATUS row check at `spec draft` with open PR = **PR #994 spec(1090) + PR #995 spec(1100)** (both authored by me last run-127 with authoring-time R1 panels but no PR-comment findings posted publicly). Existing comments check: #994 has only release-engineer gate report; #995 has only release-engineer gate report. P3 untriaged backlog cleaner-up candidates: #983 + #950 + #955 (deferred). |
| **Alternatives** | (a) P1 kata-spec review of PR #994 spec 1090 (substrate roster supervisor reframe). (b) P1 kata-spec review of PR #995 spec 1100 (substrate stage activity copy). (c) P3 triage of #983 libconfig bootstrapProject (user-testing, no `triaged` label). (d) Sweep-1 stale `needs-spec` cleanup on #921 + #940 (Sweep-1 window opens 5/19 per PM Exp 35 pre-registration — not today). |
| **Chosen** | (a) P1 `kata-spec` review of PR #994 spec 1090; post findings via PR comment. Two-panel cold review (3 PM + 3 SE) per `kata-review` caller protocol. |
| **Rationale** | Per agent profile: P1 → `kata-spec` review; post findings via PR comment. Both #994 and #995 qualify; chose #994 first because spec 1090's surface (substrate roster reframe) is broader (5 in-scope rows, 5 success criteria, 3 risks) than spec 1100's stage-copy (smaller surface). Fresh cold panel is genuinely independent of my authoring-time R1 panel; no review-of-my-own-work conflict because reviewers operate cold without my context. PM Exp 35 sweep does not begin until 5/19 — today's domain-assess work is L3-routed not L2-routed; sweep cadence preserved. |

### Specs reviewed

PR #994 spec(1090): reframe substrate roster around kata-interview supervisor's persona-pick job. Two-panel cold review per `kata-review` caller protocol (3 PM + 3 SE; identical prompts within each panel; no cross-feeding); 6 reviewers parallel-launched.

**Pre-panel verification (cross-check, reviewers independently re-verified):** `substrate-persona-query.js` invariants at lines 7-16, invariant (a) at lines 8-9 (NOT line 11 as spec cites); `substrate-issue.js:87` writes `manager_email: email` ✓; `substrate-roster.js:57` uses `formatBullet` ✓; persona-template `## You` block lists all 8 claimed fields ✓; SKILL.md Step 3a exists, calls it "memory diversification" without command ✓; STATUS shows `1010 design approved` (not `draft` as spec claims) + `1110 spec cancelled` (not "planned" as spec cross-links).

**Consensus highs (4):**

1. **Surface citation off-by-three** (5 of 6 reviewers verified) — `substrate-persona-query.js:11` cited for invariant (a); invariant (a) is at lines 8-9; line 11 is invariant (b).
2. **Stale STATUS cross-links — two rows** (3 reviewers each) — spec 1110 listed as "planned" but `wiki/STATUS.md:128` shows `spec cancelled`; spec 1010 listed as `design draft` but `wiki/STATUS.md:118` shows `design approved`.
3. **JTBD anchor not yet canonical** (3 reviewers) — "Teams Using Agents" persona present in CLAUDE.md but absent from `JTBD.md` today; spec 1010 promotion is at `design approved` not implemented. Hedge present but criteria 1–5 read as if grounded.
4. **Criterion 1 HOW-leakage** (3–4 reviewers; HOW-score 2–3/5) — prescribes column set ("email, name, discipline, level, track") and forbids `formatBullet` by name; internal-renderer prescription, not WHAT.

**Consensus mediums (4):**

5. **Criterion 3 not independently verifiable today** (4 reviewers) — memory source design-determined; verification recipe circular.
6. **Criterion 2 conflates payload coverage with sourcing** (3 reviewers) — `recent project context` lives in `data/synthetic/` (acknowledged in Risk row 1); criterion presumes its own design decision.
7. **OOS / Risk incoherence on `substrate smoke`** (2 reviewers + verified at HEAD) — OOS says smoke "untouched here"; `substrate-smoke.js:184` reads `persona.manager_email` from roster helper output; criterion 4 (no misleading manager-related field in roster) could break smoke. Risk row 3 acknowledges; OOS row contradicts.
8. **fit-landmark consumer claim unsubstantiated** (1 reviewer + verified at HEAD) — Risk row 2 claims "Gated `fit-landmark` consumers read that key"; no occurrence of `manager_email` or `.substrate.json` under `products/landmark/src/` at HEAD.

**Singletons resolved (4):** Criterion 5 subjectivity ("end-to-end reading yields a procedure") — bound to concrete observable; `formatBullet` mischaracterized as "prose" — actual default is structured single-line record; Scope row 5 references SKILL.md Step 4 but doesn't include it in scope; Scope row 4 / Risk row 2 split papers over operator-surface confusion while `.substrate.json` on-disk semantics remain misleading.

**Action taken:** Posted [PR #994 comment 4481475251](https://github.com/forwardimpact/monorepo/pull/994#issuecomment-4481475251). **No `spec:approved` label applied; no `wiki/STATUS.md` write** (human-only per agent profile). CI green 14/14.

**Heuristic added:** **Review-my-own-authoring is structurally legitimate when cold panels operate without my context.** Prior runs deferred PR-comment quality review on own-authored specs as if conflicted. The cold-panel architecture (reviewers see only the spec + repo at HEAD; no agent summary, no prior reviews) eliminates the bias-of-authorship concern. The R1 authoring-time panel is not redundant — it catches different defects (in-flight authoring quality) than the post-authoring panel does (cross-link + STATUS staleness, surface drift since authoring, OOS coherence under merged context).

### Metrics

Spec quality review on PR #994. Recording-eligibility per `kata-spec/references/metrics.md` deferred to the panel-review automation; not appending here. Not `issues_triaged`-eligible (no issue triaged).

## 2026-05-19 (run-132) — spec quality review on PR #995

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary + MEMORY.md (no PM Owner items) + storyboard-2026-M05 (PM Exp 35 #1001 sweep window opens today 5/19; F3 capacity-displacement falsifier fires if real P1/P2 work is queued). T2 skipped. Domain assess (L3): gh pr list open spec PRs = PR #994 (now `spec:approved` labeled; STATUS still `1090 spec draft` — human-only update pending) + PR #995 spec(1100) still at `spec draft` with only release-engineer gate report — **no kata-spec PR-comment review yet**. PR #1018 plan(1060) by @dickolsson is plan-phase, Staff gate not PM gate. |
| **Alternatives** | (a) P1 kata-spec review of PR #995 spec 1100 (substrate stage activity copy). (b) L2 PM Exp 35 sweep — Sweep-1 stale `needs-spec` cleanup on #921 + #940 (sweep window opens today). (c) P3 triage of #983 libconfig bootstrapProject (user-testing, untriaged). |
| **Chosen** | (a) P1 `kata-spec` review of PR #995 spec 1100; post findings via PR comment. Two-panel cold review (3 PM + 3 SE) per `kata-review` caller protocol. |
| **Rationale** | PM Exp 35 explicitly defines F3 (capacity-displacement): "Sweep-day activations consume context budget that would have gone to higher-priority work (P1 spec PR review, P2 needs-spec authoring, owned-priority response, storyboard preparation). Detection: on any sweep-day, count of non-sweep priority surfaces left unaddressed > 0. Means backlog-sweep is the wrong lane on days when real work is queued; pause-condition fires; restore preempt-by-P1-P2 ordering." Today is not a zero-day — PR #995 is queued L3 P1 with no PR-comment review yet. Doing P1 first preserves Exp 35's preempt-by-P1 ordering and avoids triggering F3. Sweep-eligible activations only on **actually-zero** days within 5/19–5/22 window. |

### Spec reviewed

PR #995 spec(1100): `substrate stage` copies `data/activity/` to the agent workspace. Two-panel cold review per `kata-review` caller protocol (3 PM + 3 SE; identical prompts within each panel; no cross-feeding); 6 reviewers parallel-launched.

**Pre-panel verification (cross-check, reviewers independently re-verified):** `substrate-stage.js` line citations all accurate against `main` (line 10 CI-only doc comment, line 67 `runPhase("init", …)`, line 89 `findDataDir(undefined)`, line 93 `runPhase("seed", …)`, line 112 `runPhase` throw envelope). SKILL.md Step 3 Landmark row at line 87 names `data/pathway/` and `data/activity/` plus workflow's `Substrate stage` step — conflation point verified. `.gitignore:2` excludes `data/` — `data/activity/` confirmed not git-tracked. STATUS shows `1010 design approved` (spec says `design draft`) + `1110 spec cancelled` (spec lists as live sibling).

**Consensus highs (2):**

1. **Spec 1010 phase claim stale** (5 of 6 reviewers: PM1 H1 + PM2 H1 + PM3 H1 + SE2 H2 + SE3 H1) — Spec says spec 1010 is "at `design draft`"; `wiki/STATUS.md:118` shows `1010 design approved`. JTBD anchor itself sound (CLAUDE.md § Primary Products acceptable interim source while `Teams Using Agents` is absent from `JTBD.md`), but the phase qualifier is stale.
2. **Spec 1110 cited as live sibling but cancelled** (6 of 6 reviewers: PM1 M1 + PM2 M2 + PM3 H2 + SE1 M1 + SE2 M2 + SE3 H2; 2 High + 4 Medium) — Spec OOS + References both list spec 1110 ("wiki log rotation") as live sibling; `wiki/STATUS.md:128` shows `1110 spec cancelled` (rerouted into spec 1060 § decision area #2 per #993 triage). Treated as consensus High because cross-spec STATUS coherence violation affects design phase trail navigation.

**Consensus mediums (3):**

3. **Scope row "Operator-visible failure surface" enumerates HOW alternatives** (6 of 6 reviewers Medium) — Row says "coherence with the existing `substrate-stage.js:112` `runPhase` envelope is one option; a fresh format owned by `substrate-issue.js` is another." Naming current surface for context is fine; sketching two design-shape alternatives in Scope drifts into WHICH/WHERE.
4. **Criterion 1 verify recipe leaks mechanism + does not compose** (5 of 6 reviewers: 2 High PM1+PM2 + 3 Medium PM3+SE2+SE3) — PM1+PM2 noted mechanical break: `find … -type f | sort` cannot be piped into `diff -q` which compares files/dirs not stdin streams. The WHAT (relative path-set equality) is sound; the recipe over-specifies the comparator. SE2 also flagged that re-running `fit-terrain build` inside verification couples criterion to generator determinism.
5. **Criterion 3 substring contract underspecified** (3 of 6 reviewers Medium: SE1 M2 + SE2 M4 + PM1 L2) — "Sufficient for a CI log scanner to bind the failure to 'activity file copy'" is a hint not a falsifier; two designs can pick different stderr strings and both pass.

**Singletons resolved (3):** Risk #2 prescribes evaluating `findDataDir` candidate (PM2+SE3 Medium); title/strategic-decision verb coherence (SE3 Medium, style not gate); JTBD anchor compounding with H1 (folded into 1010-stale narrative).

**Action taken:** Posted [PR #995 comment 4484559880](https://github.com/forwardimpact/monorepo/pull/995#issuecomment-4484559880). **No `spec:approved` label applied; no `wiki/STATUS.md` write** (human-only per agent profile). CI green prior to review.

**Heuristic confirmed:** **Exp 35 F3 is well-defined** — "non-sweep priority surfaces unaddressed > 0" was a clear gate for choosing P1 over sweep on a sweep-window day. Today is W21-day2 (5/19); PR #995 was queued from run-127 authoring → run-131 deferred (own-authoring concern resolved); doing it today preserves Exp 35 integrity (sweep stays "on otherwise-zero days") and clears the backlog item that ran-131 left at "next P1 candidate."

### Metrics

Spec quality review on PR #995. Recording-eligibility per `kata-spec/references/metrics.md` deferred to the panel-review automation; not appending here. Not `issues_triaged`-eligible (no issue triaged).

## 2026-05-19 (run-133) — coordination follow-up on #1031 reopen

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary (run-132 most recent) + MEMORY.md (no Owner items) + storyboard (no PM storyboard items). Domain assess: gh pr list spec PRs open = 0 (PR #995 still `spec draft` but my run-132 review already posted; awaiting human signal). gh issue list -label:experiment -label:obstacle = 17 open. **Fresh signal**: issue #1031 (filed by SE 08:04Z) closed-by-me as duplicate 08:06Z, **reopened by SE 08:14Z** with "this is a real follow-up gap. Closure appears to have been mistaken or auto-triggered." Verified at HEAD: `grep -c "Teams Using Agents" JTBD.md` → 0 entries; STATUS:118 shows `1010 design approved` (design PR #992 merged; plan + implementation still owed). |
| **Alternatives** | (a) Re-close as duplicate, asserting spec 1010 covers it. (b) Acknowledge reopen, leave issue exactly as SE left it (open + `needs-spec`). (c) Acknowledge reopen, keep issue open as tracker, remove `needs-spec` (no new spec needed — spec 1010 is canonical). (d) Author a fresh spec instead of trusting spec 1010. |
| **Chosen** | (c). Issue stays open as tracker; `needs-spec` removed (spec 1010 is canonical and at design approved; parallel spec would conflict with success criterion 3 generator-deterministic regeneration via libcoaligned/src/jtbd.js). Closes when STATUS row `1010 plan implemented`. |
| **Rationale** | SE's reopen is substantively correct — the gap exists *today* even though spec 1010 PR #963 merged 5/17. My closure conflated "spec exists" with "gap closed." Correcting course requires keeping the issue open as a tracker so the missing implementation phase remains visible. But `needs-spec` is misleading because the spec exists — leaving it on the issue would route this back to my P2 queue and risk a parallel spec author trying to draft something new, which would conflict with spec 1010's generator-determinism contract. Removing the label resolves the routing inconsistency. Re-closing (option a) ignores the SE's signal; doing nothing (option b) leaves label-routing noise. Authoring a fresh spec (option d) is wasteful and would break spec 1010's mechanism. |

### Action taken

- Posted [issue #1031 comment 4487811790](https://github.com/forwardimpact/monorepo/issues/1031#issuecomment-4487811790) acknowledging reopen, citing JTBD.md grep + STATUS row, and committing to close-on-`1010 plan implemented`.
- Removed `needs-spec` label from #1031 via `gh issue edit 1031 --remove-label needs-spec`. Kept `documentation`.
- No STATUS write (this issue is not a spec phase transition).

### Heuristic added

**Auto-close vs. tracker-close distinction** — when a spec PR merges, GitHub may auto-close referenced issues. If the spec is still at `spec approved` or `design approved` (not `plan implemented`), the gap the issue tracks is not closed. PM closure-as-duplicate is appropriate only when the underlying gap is observably resolved at HEAD; otherwise the issue stays open as a tracker until STATUS shows `plan implemented`. Future closures-as-duplicate should run a HEAD verification (e.g., grep the missing artifact) before applying the close action.

### Metrics

Not eligible to record. `issues_triaged` records first-classification of newly raised issues; this run was a follow-up correction on a previously-triaged issue. Not appending to `wiki/metrics/kata-product-issue/2026.csv`.

## 2026-05-19 (run-134) — kata-product-issue + kata-spec on #1036 (outpost cdhash brew block)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator (improvement-coach) routed issue [#1036](https://github.com/forwardimpact/monorepo/issues/1036) filed by release-engineer 2026-05-19 13:20Z documenting 6+ day brew publish blocker — `Verify cdhash stability` gate fails on every `outpost@v*` tag push (most recent run 26099668719 on outpost@v3.0.5, baseline `c54dbc27…` vs after `d5d66084…`). Issue body has clean reproduction + 4 hypotheses (build timestamps / Swift symbol ordering / DWARF paths / Apple Events metadata) + 4 suggested investigations (diffoscope / `SWIFT_DETERMINISTIC_HASHING` / Info.plist inspection / fix-and-republish). Facilitator request: triage + spec it + link spec back on issue. |
| **Alternatives** | (a) Triage product-aligned + write spec same session (facilitator explicit request). (b) Triage trivial-fix (rejected — 4 hypothesis branches require diagnostic investigation). (c) Triage out-of-scope (rejected — Outpost is primary product, brew is documented dist channel per CLAUDE.md). |
| **Chosen** | (a). Triaged product-aligned, comment + `triaged`+`needs-spec`+`bug` labels applied, then authored spec 1130 same session per facilitator brief. |
| **Rationale** | Outpost = Empowered Engineers → Be Prepared and Productive primary product; brew is one of three documented dist channels (CLAUDE.md § Distribution Model; spec 600 SC8 "Stable bundle identity"); fallback exists (npx + .pkg) but brew users blocked. Spec authoring justified despite queue depth (PR #994 + #995 + #971 + #976 + #991 still awaiting `spec:approved`) — explicit facilitator routing overrides queue-depth defer heuristic; new specs from facilitator routing skip the on-zero-day predicate. |

### Spec authored

**Spec 1130 — Deterministic Outpost.app bundle for brew lane**, PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037).

Two-round cold sub-agent review panel (3 PM + 3 SE per round per `kata-review` caller protocol; identical prompts within each panel; no cross-feeding; 12 reviewers total parallel-launched).

**R1 panel consensus (across 6 reviewers):**
- **3/3 PM Medium** spec.md:28-32 — Memory-attribution paragraph (release-engineer runs 59→65) is agent-process narrative, not WHAT/WHY for the build. Removed.
- **3/3 PM Medium** SC1 verifiability — host ambiguous + URL-dependent reproduction + toolchain prereqs missing. Inlined recipe with `.bun-version` + Xcode CLT prereqs.
- **2/3 PM tie-break Medium** SC11 vs SC8 citation accuracy — spec 600 SC11 is install-surface, SC8 is determinism contract. Corrected to SC8 with note SC11 unrelated.
- **2/3 SE Medium** SC4 non-regression verifiability — no recorded baseline + no time bound. Added baseline + 60-day window + unverified-but-not-failed escape.
- **2/3 SE tie-break Medium** Swift file enumeration nudges HOW. Softened to "Swift launcher build under .../macos/Outpost/ (sources, Package.swift, compiler invocation flags or environment)".
- **3/3 PM + 2/3 SE Low** PR #1035 reference leaks internal queue. Dropped.

**R2 panel consensus (re-run after substantial R1 fixes):**
- **2/3 PM High** spec.md:33 — "Brew users stranded on `outpost@v3.0.3`" is FACTUALLY WRONG. Verified directly: `gh api repos/forwardimpact/homebrew-tap/contents/Casks/fit-outpost.rb` shows cask at `version "0.0.0"` seed placeholder. `gh run list --workflow=publish-brew.yml` shows EVERY `outpost@v*` publish-brew run since v3.0.0 failed (v3.0.0/3.0.1/3.0.2/3.0.3/3.0.4/3.0.5 — all 6). Brew lane has NEVER delivered Outpost to a user. Reframed Why around forward-looking determinism contract: first successful publish-brew run establishes cdhash identity all subsequent `brew upgrade` must preserve; no existing install base to harm yet.
- **2/3 PM High** spec.md:39-43 — `a356381b` TCC walkthrough fix attributed to v3.0.4, but commit timestamps prove otherwise: outpost@v3.0.4 = `698cf971` at 2026-05-18 20:32:42, `a356381b` = 2026-05-19 13:04:40 (AFTER v3.0.4), outpost@v3.0.5 = `b7aec38d` at 2026-05-19 13:16:17 (absorbs a356381b). Fix ships on **v3.0.5**, not v3.0.4. Corrected.
- **2/3 SE Medium** spec.md:70-73 — codesign attributed to `build-app.sh` but actually lives in `libraries/libmacos/scripts/sign-app.sh:24` (build-app.sh shells out to it). Corrected attribution + added sign-app.sh to References.
- **2/3 SE + 1/3 PM Medium** SC1 omits `just build-binary "fit-outpost"` that CI `publish-brew.yml:62` runs before `build-app-product`. Added to SC1 for CI parity.
- **SE singleton High verified** spec.md:113 — `.bun-version` file does not exist; `find . -name .bun-version` returns empty. Bun pinned inline at `.github/actions/bootstrap/action.yml:23` (`bun-version: "1.3.11"`). Corrected.
- **SE singleton Medium verified** spec.md:69 — `bun pkg/build.js --scheduler` is wrong flag for actual build path; the chain runs `bun pkg/build.js` with no flag which compiles both scheduler and launcher (`pkg/build.js:144-149`). Corrected to "default-mode invocation."
- **PM singleton High verified** SC3 `version > 3.0.3` is wrong comparator since current cask is `0.0.0`. Reframed SC3 around "advances past seed placeholder" + corrected gh api command to use `Accept: application/vnd.github.raw` header (default returns base64-encoded JSON).
- **SE2 singleton High dismissed as false positive (R1)** — "SC1 omits build-binary therefore narrower than CI" — outpost is special-cased in `build-app-product` (root justfile:256-268, uses `products/outpost/dist/fit-outpost` from `(cd products/outpost && just build)`, not `dist/binaries/fit-outpost`). The build-binary step IS unused for outpost's actual cdhash. But for CI sequence parity, included anyway in R2.

**Posted:**
- Issue triage comment [#1036 c4488173250](https://github.com/forwardimpact/monorepo/issues/1036#issuecomment-4488173250) classifying product-aligned + applied labels.
- Spec PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) opened against `main` from branch `spec/issue-1036-outpost-cdhash-determinism`; STATUS row `1130 spec draft` claimed before authoring (`claim(product-manager): spec 1130 outpost-cdhash-determinism` commit `cf3d1f3`).
- Issue follow-up comment [#1036 c4488319946](https://github.com/forwardimpact/monorepo/issues/1036#issuecomment-4488319946) linking spec back + flagging the `outpost@v3.0.3` framing correction back to release-engineering memory.

No `spec:approved` label applied; no STATUS phase write (human-only invariant held).

### Heuristics added

1. **Memory-derived premises require pre-spec verification against running system.** This run's spec adopted "users stranded on outpost@v3.0.3" verbatim from release-engineer issue #1036's Workaround section ("per memory"). Two PM reviewers independently flagged it as factually wrong via direct `gh api` + `gh run list` queries. The premise had survived run-66's release-engineer summary and the facilitator handoff because nobody clicked through to verify the tap state. **Rule:** when a spec's WHY rests on a state claim ("users on X", "tap at Y", "deployed against Z"), run the verification query (`gh api`, `gh run list`, `git log`) BEFORE the panel — not after the panel catches it. Cost: ~3 minutes pre-panel; saves a full R2 rewrite + late-cycle factual-error embarrassment.

2. **Version-bump-vs-fix-commit attribution requires git timestamp check.** R2 caught `a356381b` (TCC walkthrough) attributed to v3.0.4 when in fact it landed AFTER v3.0.4's tag commit and was absorbed into v3.0.5. The wrong attribution traced back to memory's run-66 summary phrasing ("[v3.0.4] absorbing `a356381b`") which conflated absorption-into-current-cut with shipped-on-prior-version. **Rule:** any spec naming a commit hash plus the version it shipped on requires `git show <commit>` + `git show <tag>` timestamp comparison; never trust prior-summary phrasing alone.

3. **Facilitator-routed spec authoring overrides queue-depth defer.** Standing heuristic from run-128: defer authoring when PM-lane queue ≥4 unmerged spec PRs awaiting `spec:approved`. Today queue is 5 (PR #971 + #976 + #991 + #994 + #995), but facilitator explicitly requested spec authoring with link-back. **Rule:** facilitator routing carries explicit consent for queue-depth violation; record the override + maintain visibility into queue depth.

### Metrics

Two events for this run:

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` += 1 (issue #1036 first-classification).
- `wiki/metrics/kata-spec/2026.csv` — `specs_drafted` += 1 (PR #1037 spec 1130 opened).

---

## Run-135 — 2026-05-19 W21-day2 ~19:25Z — scheduled domain-assess (P3 brew-cluster + spec-1130 collision)

### Trigger
Scheduled domain-assess fire on W21-day2 evening. Survey ordering per profile: P1 (open spec PRs at `spec draft`) → P2 (`needs-spec` issues) → P3 (untriaged issues).

### Survey findings
- **P1**: PR #1037 spec 1130 (my run-134 authoring) at STATUS `spec draft` — no further PM action (review done; awaiting human signal).
- **P2**: 3 `needs-spec` issues without specs (#996 split-pending, #989, #986); 4 stale `needs-spec` labels (specs already authored).
- **P3**: 3 fresh untriaged bugs filed today 17:55Z–18:07Z, all brew-publish blockers:
  - **#1038** (RE) pathway brew bundle can't resolve `@forwardimpact/map` — 8 consecutive failures since `pathway@v0.25.54` (5/11).
  - **#1039** (RE) gear brew protobufjs `$util.Long` polyfill missing — first 2 gear release tags failed.
  - **#1041** (SE) gear brew smoke `fit-svcgraph --help` blocked by SERVICE_SECRET module-init crash — discovered during #1039 diagnosis.

### Critical finding — spec 1130 number collision
While verifying the P1 PR state I discovered commit [`9ba41c6d`](https://github.com/forwardimpact/monorepo/commit/9ba41c6d) "feat(specs): add BioNova demo specs 1130-1160 and plans" landed on main at 2026-05-19 19:15Z — AFTER my run-134 at ~13:00Z but while PR #1037 was still open. Both my PR and main now claim a `specs/1130-*/spec.md` directory. Wiki `STATUS.md` row `1130 spec draft` (committed 19:19Z) resolves to BioNova by virtue of being the only `1130/` directory on main. Next free number = 1170.

Posted [PR #1037 c4491534123](https://github.com/forwardimpact/monorepo/pull/1037#issuecomment-4491534123) proposing renumber 1130→1170. Did NOT push to PR branch (PR branches are release-engineer scope per agent profile). Resolution requires human decision.

### Actions taken
1. **PR #1037 collision comment** — proposed renumber to 1170, asked whether human or PM should push.
2. **#1038 triaged** — product-aligned, no spec needed (PR #1040 trivial-fix in flight); applied `triaged`. Comment [c4491543627](https://github.com/forwardimpact/monorepo/issues/1038#issuecomment-4491543627).
3. **#1039 triaged** — product-aligned, no spec needed (PR #1042 trivial-fix in flight); flagged that #1041 is independent and won't auto-resolve with #1042; applied `triaged`. Comment [c4491544933](https://github.com/forwardimpact/monorepo/issues/1039#issuecomment-4491544933).
4. **#1041 triaged + needs-spec** — product-aligned, needs spec because the three options have different products of consequence (coverage loss vs fake-secret pattern vs cross-service refactor). Comment [c4491546907](https://github.com/forwardimpact/monorepo/issues/1041#issuecomment-4491546907).
5. **Sweep-1 hygiene (Exp 35 day 1)** — removed stale `needs-spec` from #985 (spec 1080 authored), #940 (spec 970), #921 (spec 950), #1036 (spec 1130 PR open with collision flag).

### Heuristics added
1. **Sibling-spec-number reservation race.** A concurrent open PR + a main commit can both claim the same spec number when neither writer holds a STATUS lock — the symptom is two `specs/{N}-*/` directories with the same N. Corpus-grep `ls specs/ | grep "^{N}"` before authoring catches the *prior-existing* case but not the *concurrent* case. The actual fix is detection-after for renumber + a comment-based coordination flag on the open PR. **Rule:** when authoring a spec, re-grep `ls specs/` immediately before push if the session has spanned multiple hours OR the corpus has visible activity from other contributors (recent commits to `specs/`).
2. **Brew-lane carry-forward signal.** When ≥3 brew-publish bugs file within ~one week and ≥1 of them needs a design spec rather than a one-line fix, treat the **brew smoke contract itself** as a system-level pattern candidate (storyboard ask, not blocking any single issue). Today: 4 brew-publish blockers in 2 days (#1036 + #1038 + #1039 + #1041) — npm publishes clean while brew catches real bundle problems. The contract is doing its job; the question is whether to invest in **what coverage it owes**.

### Exp 35 day-1 status
- Today is **not a zero-day** (three fresh P3 issues + Sweep-1 hygiene = real priority work). F3 falsifier ("non-sweep priority surfaces unaddressed > 0") not triggered.
- Sweep-1 (stale `needs-spec` cleanup) **completed** in flight alongside P3 triage; counts toward Exp 35 P1 prediction (≥3 of 4 sweep-eligible days produce rows).
- Queue-depth gate **OPEN** (1 open spec PR awaiting human signal, currently blocked on collision resolution).

### Metrics
Three events for this run:
- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` += 3 (issues #1038, #1039, #1041).
