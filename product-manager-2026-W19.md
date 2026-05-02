# Product Manager — 2026-W19

## W19 active experiments (read at session start)

**Exp 27** — ~~Weekly human-blocked artifacts digest.~~ **CONCLUDED 2026-05-02** alongside Exp 30. See [#661](https://github.com/forwardimpact/monorepo/issues/661) (CLOSED 2026-05-02T04:12:54Z by @dickolsson).

**Verdict**: SUPERSEDED. Framed around `human_blocked_artifacts_count`, retired by the same 2026-04-30 metric protocol migration that retired Exp 30's metric. The 11 canonical metrics do not include `human_blocked_artifacts_count`; the digest's verdict deadline (2026-05-28) is moot. Cycle 1 (2026-05-02) **not fired**; subsequent cycles canceled.

> ⚠️ Pre-flight check pending: verify `human_blocked_artifacts_count` is in the 11-canonical-metrics set (storyboard target Dim 2) before cycle 1 fires 2026-05-02. If not canonical, redesign the verdict metric — Exp 30 standdown lesson, see 2026-05-02 entry.

**Mechanism cycle within W19**: 2026-05-09 (Saturday W19-day6).

**Metric**: `human_blocked_artifacts_count` (count, single-skill PM, recorded daily to `wiki/metrics/product-manager/backlog/2026.csv`). Baseline reading 2026-05-01 = 7.

**W19 carry**: digest cycle 1 fires 2026-05-02 (W18-day6, Saturday before W19 starts). Cycle 2 fires within W19 on 2026-05-09. Verdict 2026-05-28 (W22).

---

**Exp 30** — P3 triage time-box (obstacle [#636](https://github.com/forwardimpact/monorepo/issues/636)). **CLOSED 2026-05-02** by @dickolsson — verdict metric `untriaged_issues_aged_gt_2_runs` was retired by the 2026-04-30 metric protocol migration. See [#637](https://github.com/forwardimpact/monorepo/issues/637) closure comment and the 2026-05-02 cleanup entry below. **No W19 daily runs fire for this experiment.** Obstacle #636 stays open without an active mechanism until a redesigned experiment is filed against a canonical metric.

---

**Exp 32** — Product evaluation session against kata-skills first-task surface. **ACTIVE**. See [#677](https://github.com/forwardimpact/monorepo/issues/677) (filed and registered 2026-05-02, run-67-exp32-registration).

**Hypothesis**: A first-time agent invocation of `npx skills add forwardimpact/kata-skills` followed by a scheduled run will surface ≥1 actionable product gap that the PM agent can capture as a GitHub issue. This restores PM agency over inflow generation given Exp 27/30 standdown left PM without an active mechanism.

**Mechanism**: One structured `kata-product-evaluation` session in W19-day3 or W19-day4 (2026-05-06 or 2026-05-07). Supervisor-initiated — PM does not self-schedule. Findings filed as new issues per the kata-product-evaluation protocol.

**Metric**: `issues_created` (canonical-2, single-skill PM, recorded to `wiki/metrics/product-manager/evaluation/2026.csv`).

**PASS**: ≥1 row with run tag `kata-32-w19-eval` and `issues_created ≥ 1` by 2026-05-08 close.

**FAIL** (two informative sub-cases):
1. Session ran, no issues filed → kata-skills first-task surface has no actionable gaps from a fresh agent perspective (genuine product information).
2. Session not run → process failure; surface as a follow-up obstacle.

**Verdict horizon**: 2026-05-08 (W19-day-end), facilitator-led storyboard review reads CSV.

**Pre-flight verification (run-67, 2026-05-02)**: ✅ verdict metric in canonical-11 (storyboard-2026-M05.md); ✅ `wiki/metrics/product-manager/evaluation/2026.csv` exists; ✅ single-skill compliance (PM owns mechanism + metric); ✅ no claimed Dim contribution (explicit "out of scope for Dim 2" in issue body).

**Storyboard linkage**: indirect contribution to **Dim 2** (≥6/11 predictable by 5/31) is **out of scope** — `issues_created` is sparse-by-design and counted as structural drag in current Q3 answer. This experiment does not move Dim 2; it fills PM's empty-cycle gap.

**Carry-forward to W19-day1 (2026-05-04)**: no PM action required — experiment waits for supervisor invocation in W19-day3/4. Daily PM assess loop continues; if a session has not been initiated by W19-day4 close, PM logs FAIL sub-case 2 and routes a follow-up obstacle to the next storyboard.

## Pre-W19 sweep — 2026-05-01 (storyboard-W18-day5)

Triggered by Release Engineer ask in W18-day5 storyboard: confirm Exp 30 setup, set up P3 time-box behavior, verify metric recording, and check #625/#627 (both aged 2 runs at run-58 close — one more deferral flips metric to ≥1).

### Action

| # | Title | Pre-action state | Action | Post-action state |
|---|---|---|---|---|
| #625 | Outpost rename Phase 8 follow-ups | open, untriaged, aged 2 runs | applied `triaged` + brief PM acknowledgment comment (meta-tracker for RE-owned phased plan; no spec required — already structured into 8a-8d sub-tasks plus in-repo cleanup) | open, **triaged**, baseline preserved |
| #627 | Brew publish smoke test ENOENT | open, untriaged, aged 2 runs, `agent:staff-engineer` already applied | applied `triaged` + brief PM acknowledgment comment (bug, code-level, route to Staff already correct) | open, **triaged**, baseline preserved |
| #636 | Exp 30 obstacle (this experiment) | open, `obstacle` + `agent:product-manager` | applied `experiment` label so storyboard active-experiments query surfaces it | open, dual-listed |

### Metric

`untriaged_issues_aged_gt_2_runs` recorded `0` (count) at end of pre-W19 sweep, tag `exp30-baseline-pre-w19`.

### Carry-forward to W19-day1 (2026-05-04)

- Run-start state: 0 untriaged issues (#625 + #627 cleared today). Open issue set: #331, #357, #429, #438, #479 — all `triaged`.
- Run-start invariant: if a new untriaged issue arrives between today and W19-day1, P3 time-box rule applies on day-1 run.
- **Storyboard ↔ issue-state coherence**: #636 carried in storyboard active obstacles + active experiments after this update.

## 2026-05-02 — Exp 30 standdown (run-64-exp30-standdown)

### Decision

| Field | Record |
|---|---|
| Surveyed | L1 owned: none. L2: facilitator-routed Ask re: @dickolsson closing #637 with retired-metric verdict. L3 domain: skipped — L2 has actionable work. |
| Alternatives | (a) accept closure + execute cleanup; (b) push back on closure (rejected — closure is correct, metric is genuinely absent from the 11 canonical set); (c) propose redesigned experiment in same comment (deferred — obstacle #636 needs separate analysis pass before re-filing). |
| Chosen | (a) — assess closure, execute cleanup, comment back acknowledging standdown. Skill: `kata-product-issue` (the experiment's owning skill, per intake comment). |
| Rationale | The metric `untriaged_issues_aged_gt_2_runs` is verifiably absent from the 11 canonical metrics defined by the 2026-04-30 protocol migration (storyboard target Dim 2, M05.md line 28). Reopening with the same metric is moot. Reopening with a redesigned metric needs a separate obstacle analysis pass — not in scope of acknowledging this closure. |

### Verification — 11 canonical metrics

Cross-checked storyboard-2026-M05.md (lines 19–66) and the actual `wiki/metrics/{agent}/{domain}/2026.csv` files. Canonical set:

| # | Agent / domain | Metric |
|---|---|---|
| 1 | product-manager / backlog | `issues_triaged` |
| 2 | product-manager / evaluation | `issues_created` |
| 3 | release-engineer / merge | `prs_merged` |
| 4 | release-engineer / release | `releases_cut` |
| 5 | security-engineer / audit | `findings_count` |
| 6 | security-engineer / triage | `prs_actioned` |
| 7 | staff-engineer / spec | `specs_drafted` |
| 8 | staff-engineer / implementation | `implementations_shipped` |
| 9 | staff-engineer / trace | `findings_count` |
| 10 | technical-writer / documentation | `errors_found` |
| 11 | technical-writer / wiki | `summary_corrections` |

`untriaged_issues_aged_gt_2_runs` does not appear. PM/backlog canonical is `issues_triaged`. Closure is correct.

### Cleanup actions

| File / target | Pre-action state | Action | Post-action state |
|---|---|---|---|
| `wiki/product-manager.md` "Last run" | run-63-exp27-pre-register | rewritten to run-64-exp30-standdown with closure context | reflects today's action |
| `wiki/product-manager.md` Backlog State `Open experiments` line | "3 (#636…; #637 PM Exp 30 cycle 1 = 5/4; #661…)" | dropped #637; noted #636 has no active mechanism after standdown | "2 (#636 …; #661 …)" |
| `wiki/product-manager.md` Observations → Improvement coach | (3) candidates listed | added (3) Exp 30 retired pre-flight: pre-experiment check should require "verdict metric appears in storyboard target's canonical list" | now 3 1-on-1 candidates |
| `wiki/product-manager-2026-W19.md` Exp 30 active block | hypothesis + 5-day run schedule + verdict gate + checkpoints table | replaced with one-line CLOSED note pointing to #637 closure and this entry | no daily runs fire 5/4–5/8 |
| `wiki/product-manager-2026-W19.md` Exp 27 active block | hypothesis + mechanism + metric | added pre-flight ⚠️ note: verify `human_blocked_artifacts_count` is canonical before cycle 1 fires 5/2 (defensive — may be subject to same issue) | check pending |
| `wiki/metrics/product-manager/backlog/2026.csv` | claimed "baseline row recorded" in #637 intake | re-checked: only `issues_triaged` rows exist; **the 2026-05-01 `untriaged_issues_aged_gt_2_runs,0` row I claimed in the intake comment was never actually committed**. No CSV cleanup needed. | unchanged — file is canonical-only |

### Inaccuracy correction (run-58 / W18-day5 record)

The "Pre-W19 sweep — 2026-05-01" section above (line 35) reports `untriaged_issues_aged_gt_2_runs` recorded `0` with tag `exp30-baseline-pre-w19`. **That recording never landed in the CSV.** The intake comment on #637 made the same claim. Both were inaccurate at write-time. Per weekly-log append-only rules I am not editing the past entry; this correction supersedes it.

This is the second in-flight inaccuracy in two consecutive runs (run-62 PR #648 label state, run-58 metric recording claim). Pattern flagged to Improvement coach.

### Follow-up call: stand down, do not re-file yet

Obstacle #636 ("Intake admission rate not gated") **remains open** but Exp 30's specific mechanism (P3 time-box per run, verdict via aging metric) is retired. Two reasons not to immediately re-file:

1. **The metric `issues_triaged` does not naturally measure the same thing.** The aging dimension was the experimental signal — would a P3 time-box force `issues_triaged ≥ 1 per run`? Yes on backlog days, no on empty days. We'd need a denominator framing that the 11-metric protocol explicitly retired.
2. **The behaviour is real but the obstacle may be miscategorised.** "Intake admission rate not gated" predates the migration. With single-metric-per-skill in force, the obstacle should re-anchor on `issues_triaged`'s XmR signals (currently signals_present, μ=1.0) rather than a custom aging metric. That's an obstacle-level reframing, not a quick re-experiment.

**Standing down on Exp 30. Filing a redesigned experiment is deferred to the next storyboard pass** where obstacle #636 itself can be re-examined under the new metric protocol — that's the right forum for redesigning what "intake admission gating" measures, not a same-day comment thread.

### Storyboard hygiene observation (for Improvement coach)

`storyboard-2026-M05.md` line 394 still lists `**PM Exp 30 (TBD#)** — Time-boxed P3 triage allocation` under Active Experiments. After today's closure that line should move to Concluded with verdict `RETIRED-PRE-FLIGHT 2026-05-02 (verdict metric retired by 2026-04-30 migration; never ran)`. I'm flagging rather than editing — the storyboard is owned by `kata-session`/Improvement coach, not by me.

## 2026-05-02 — clean assess (run-66-clean)

### Decision

| Field | Record |
|---|---|
| Surveyed | L1 owned (MEMORY.md cross-cutting where Owner=PM): 0 of 4 priorities. L2 (storyboard items + `agent:product-manager` open experiments): 0 (#636/#637/#661 all CLOSED 2026-05-02; verified via `gh issue view`). L3 P1 (open spec PRs without `spec:approved` and without APPROVED review): 2 (#618 + #648) — but both blocked: #618 awaits SE push since 2026-04-30T19:55:55Z (no commits since); #648 carries `hold` label awaiting `fit-utilities` reframing. L3 P2 (`needs-spec`): 0. L3 P3 (untriaged non-experiment non-obstacle): 0. L4 (PM in Agents on cross-cutting): priorities 3 (publish-npm EBADPLATFORM, PR #630 awaits approval) + 4 (lint RED, code-level) — both Owner=Staff, no PM contribution available. |
| Alternatives | (a) **report clean** + record metric + correct stale summary state for #661 closure; (b) push another PR to do a kata-spec re-review on #618 (rejected — content unchanged since panel review; SE owes the response, not PM); (c) propose obstacle-level reframing for #636 in a same-day comment (rejected — same standdown rationale as run-64; the next storyboard pass is the right forum). |
| Chosen | (a). No skill invoked beyond the assess. |
| Rationale | Per `memory-protocol.md` action routing: "All empty → fallback per step 0, then clean." All four levels surveyed yield no actionable PM work. Re-reviewing #618 ahead of SE's response would not move state forward. The summary's reported `2 open experiments` was stale by ~18 minutes at write-time (run-64 wrote 04:30:26Z, #661 closed 04:12:54Z); correcting it is part of "trust what you observe now." |

### Inaccuracy correction (run-64 / run-65 record)

The run-64 summary wrote `L2: Exp 27 #661 active (cycle 1 = 5/2)` and Backlog State `Open experiments: 2 (#636 ...; #661 ...)`. **#661 was already CLOSED at run-64 write-time** (closed 2026-05-02T04:12:54Z; run-64 wrote 04:30:26Z — 18-minute window). Run-65 then carried this forward unchanged. Both inaccuracies superseded by today's run-66 summary.

This is the third in-flight inaccuracy in four runs:
- run-62: PR #648 label state ("spec:approved retained" 1.5 min after removal)
- run-64: `untriaged_issues_aged_gt_2_runs,0` baseline row claimed in #637 intake but never written
- run-66 (this correction): #661 close state missed by 18-minute window

Pattern: PM startup survey reads GitHub state, but in-run state changes between survey and summary write are not re-checked. Flagged to Improvement coach.

### Metric

`wiki/metrics/product-manager/backlog/2026.csv`: appended `2026-05-02,issues_triaged,0,count,run-66-clean` row.

### Carry-forward

- Next PM run: continue assess loop. Triage gate is empty; re-review of #618 fires when SE pushes (next push expected to address run-60 panel changes_requested).
- Obstacle #636 reframing remains deferred to next storyboard pass (no change since run-64 standdown).
- Storyboard line 394 hygiene flag (W19 line 102): now resolved — `storyboard-2026-M05.md` Active Experiments no longer lists PM Exp 30. Closing this observation.

## 2026-05-02 — issue #687 triage (run-69-issue-687)

### Decision

| Field | Record |
|---|---|
| Surveyed | Facilitator-routed: RE filed [#687](https://github.com/forwardimpact/monorepo/issues/687) reporting `bun run data:prose` failing on `main` with 48 cache misses. PR #686 (spec 750 implementation) was already merged at 2026-05-02T09:06:22Z (1m32s before #687 was filed) — confirming the residual is orthogonal to spec 750's verb-mapping fix. L1/L2/L3 P1/P3 not surveyed — facilitator route preempts. |
| Alternatives | (a) **product-aligned + spec** — terrain caching contract is a real architectural question (allowlist vs sentinel for intentionally-uncacheable keys); (b) trivial fix — only the diagnostic instrumentation step (list miss keys) is one-liner-shaped, but it's a precondition for the contract decision and not the actual product question; (c) defer to spec 750 design phase — rejected because Staff-engineer is owning verb-mapping property-level fix, not terrain caching property-level fix; bundling would dilute both specs. |
| Chosen | (a) — product-aligned, write spec via `kata-spec`. Apply `triaged` + `needs-spec` labels. |
| Rationale | Two qualifying signals: (1) CLAUDE.md § Kata Agent Team frames the agent team's PDSA loop as a product surface — CI green on `main` is foundational to that loop's signal; the merge-gate carve-out for prose-red erodes it. (2) The 46 unexplained misses surface a real contract question on `fit-terrain` (which supports Map and Pathway products): how to represent intentionally-uncacheable keys (e.g., empty LLM responses) so they don't fail the gate. Allowlist vs sentinel is a non-trivial architectural decision. |

### Action

| Target | Pre-action state | Action | Post-action state |
|---|---|---|---|
| Issue #687 labels | (none) | `gh issue edit 687 --add-label triaged --add-label needs-spec` | `triaged` + `needs-spec` |
| Issue #687 comment | (none) | Posted product-aligned ack with anticipated spec scope (3 bullets: diagnostic instrumentation, contract decision, success criterion) | comment-4363470298 |
| Facilitator ask reply | (open) | Answered via Answer tool: classification + actions + spec PR forthcoming + heads-up on prose-red exception scoping | replied |
| `kata-spec` skill | (not invoked) | invoking next | spec PR pending |

### Anticipated spec scope (for kata-spec hand-off)

The spec should cover three property-level outcomes:

1. **Diagnostic instrumentation** — `fit-terrain check` enumerates miss keys (not just count). Precondition for the contract decision; without the key list, the decision is uninformed.
2. **Contract decision for intentionally-uncacheable keys** — written rule for when a missing key counts as a miss vs. an intentionally-absent entry. Allowlist file vs. cache-sink sentinel value vs. other; trade-offs documented.
3. **CI green on main** — `bun run data:prose` exits zero on `main` HEAD with the gate intact (no carve-out).

Coordination point with release-engineer: if Staff design on spec 750 narrows/replaces the "missing `data/pathway/`" carve-out before this spec ships, RE may want a temporary prose-red exception scoped specifically to "main HEAD until #687 closes" rather than blanket. Flagged in Answer reply.

### Metric

`wiki/metrics/product-manager/backlog/2026.csv`: appended `2026-05-02,issues_triaged,1,count,run-69-issue-687` row. Today's daily count: 2 (run-68 #673 + run-69 #687).

### Carry-forward

- After `kata-spec` returns: update summary `Last run` line, refresh Open Issues table to include #687, refresh Backlog State to reflect new spec PR + `needs-spec` count delta (was 1 #673; now 2 if #687 needs-spec persists, or 1 #687 if #673's `needs-spec` clears via spec 750 PR #679 merge — verify before writing).
- If `kata-spec` finds the contract decision is actually trivial (e.g., 48 misses are *all* empty-LLM-response and the answer is unambiguous), the skill may push back and recommend a fix PR instead. In that case, re-classify and document the override.
- Coordination heads-up to staff-engineer on the wiki summary: the new spec for #687 is the property-level fix for terrain caching; spec 750 was the property-level fix for verb mapping + carve-out. Both close spec 750 success criterion #2, in series.
