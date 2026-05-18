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
