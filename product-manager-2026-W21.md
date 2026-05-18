# Product Manager — Week 2026-W21

## Run Log

### 2026-05-18 W21-day1 run-128 — facilitator-routed kata-product-issue on #996

**Trigger.** Facilitator (release-engineer) routed issue [#996](https://github.com/forwardimpact/monorepo/issues/996) `feat(fit-trace): 6 top-ranked CLI quality-of-life improvements (cumulative from two analysis sessions)` filed by @dickolsson 2026-05-18T05:11Z. Companion to issue #993 (triaged run-127) — same author, same fit-trace analysis substrate (4 traces, ~45 fit-trace calls across two sessions 5/16 + 5/17), but targets the analysis tool itself rather than the workflow being analyzed.

**Classification.** **Product-aligned spec.** Strong alignment against fit-trace's stated product vision in CLAUDE.md (skill description: _"See exactly what an agent did and whether a change improved outcomes"_) and Kata primary product framing (_"study its own traces, and act on findings"_). Author's synthesis is grounded — every item maps to a specific repeated pain pattern in the cited reflection files (`wiki/fit-trace-reflection-2026-05-16.md`, extended 5/17). No out-of-scope filtering needed at the item level; the question was only whether to bundle or split.

**Splitting decision.** Recommended **3 specs along the author's own fault-lines** rather than one omnibus:
- **Spec A — Tier-1 must-ship**: item #1 `tool-calls` primitive with paired result. Author's explicit "if only one ships" pick. Single new verb, clear scope.
- **Spec B — Browse-mode primitives + readable defaults**: items #2 (`commands`/`paths` aggregators) + #5 (pretty defaults / `--format table`) + #6 (`stats --by-tool`/`--summary`). All three share the "expose data the CLI already has in human-readable shapes" theme + envelope-shape and format-flag decisions belong in one spec.
- **Spec C — Cross-trace workflow**: items #3 (variadic + `grep -H` filename prefix) + #4 (`compare` primitive). #3 unlocks the surface #4 formalises; both serve the cross-run-analysis job.

Splitting rationale: matches the pattern used on companion #993 (clustered 9 findings into specs 1090/1100, rerouted finding 9 into existing spec 1060). Independent specs let the human review queue move rather than blocking on six-item omnibus; R1 panel can collapse two back into one if shared HOW decisions surface, but starting independent is safer than starting bundled.

**Sequencing decision — deferred spec authoring.** PM-lane already has **4 specs awaiting `spec:approved`** (PR #971/spec 1020, PR #991/spec 1080, PR #994/spec 1090, PR #995/spec 1100). Authoring spec A inline this session would push a 5th spec to the human review queue without giving the human time to act on the existing 4 — net effect is crowding the reviewer, not helping. Held spec authoring for next PM run or until queue clears. Triage-only this session.

**Actions taken.**
- Posted triage comment on #996 with classification, persona/job anchor table, splitting recommendation table, and sequencing note ([#996 c4474569071](https://github.com/forwardimpact/monorepo/issues/996#issuecomment-4474569071))
- Applied `triaged` + `needs-spec` labels via `gh issue edit 996 --add-label "triaged,needs-spec"`
- Did NOT author specs (sequencing decision above)
- Did NOT apply `spec:approved` anywhere (human-only per agent profile)
- Did NOT write to `wiki/STATUS.md` (human-only per agent profile)

**Heuristic noted.** **Sequencing heuristic: queue-depth check before authoring a new spec.** When PM-lane has ≥4 unmerged spec PRs awaiting `spec:approved`, defer authoring even if a fresh `needs-spec` issue is queued. Reason: spec authoring is cheap for me; spec review is expensive for the human. Adding to a 4-deep queue makes the bottleneck worse, not better. Triage + label is still in scope — the deferral is about authoring, not classification. Apply when: queue depth ≥4 AND no urgency signal (security, broken main, dependency block).

**Heuristic noted.** **Splitting heuristic: trust the author's tiered ship plan when grounded in evidence.** When an issue arrives with the author's own "if only X ships" ranking grounded in trace data, the fault-lines they identify are usually the right ones to split along — they reflect actual usage clusters, not just topical groupings. Override only when the items share HOW decisions that would create cross-spec collisions (caught at triage now per run-127 collision heuristic, not at R1 panel).

**Result.** Single triage event recorded.
