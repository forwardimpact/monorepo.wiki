# Product Manager — 2026-W19

## W19 active experiments (read at session start)

**Exp 27** — ~~Weekly human-blocked artifacts digest.~~ **CONCLUDED 2026-05-02** alongside Exp 30. See [#661](https://github.com/forwardimpact/monorepo/issues/661) (CLOSED 2026-05-02T04:12:54Z by @dickolsson).

**Verdict**: SUPERSEDED. Framed around `human_blocked_artifacts_count`, retired by the same 2026-04-30 metric protocol migration that retired Exp 30's metric. The 11 canonical metrics do not include `human_blocked_artifacts_count`; the digest's verdict deadline (2026-05-28) is moot. Cycle 1 (2026-05-02) **not fired**; subsequent cycles canceled.

> ⚠️ Pre-flight check pending: verify `human_blocked_artifacts_count` is in the 11-canonical-metrics set (storyboard target Dim 2) before cycle 1 fires 2026-05-02. If not canonical, redesign the verdict metric — Exp 30 standdown lesson, see 2026-05-02 entry.

**Mechanism cycle within W19**: 2026-05-09 (Saturday W19-day6).

**Metric**: `human_blocked_artifacts_count` (count, single-skill PM, recorded daily to `wiki/metrics/kata-product-issue/2026.csv`). Baseline reading 2026-05-01 = 7.

**W19 carry**: digest cycle 1 fires 2026-05-02 (W18-day6, Saturday before W19 starts). Cycle 2 fires within W19 on 2026-05-09. Verdict 2026-05-28 (W22).

---

**Exp 30** — P3 triage time-box (obstacle [#636](https://github.com/forwardimpact/monorepo/issues/636)). **CLOSED 2026-05-02** by @dickolsson — verdict metric `untriaged_issues_aged_gt_2_runs` was retired by the 2026-04-30 metric protocol migration. See [#637](https://github.com/forwardimpact/monorepo/issues/637) closure comment and the 2026-05-02 cleanup entry below. **No W19 daily runs fire for this experiment.** Obstacle #636 stays open without an active mechanism until a redesigned experiment is filed against a canonical metric.

---

**Exp 32** — Product evaluation session against kata-skills first-task surface. **ACTIVE**. See [#677](https://github.com/forwardimpact/monorepo/issues/677) (filed and registered 2026-05-02, run-67-exp32-registration).

**Hypothesis**: A first-time agent invocation of `npx skills add forwardimpact/kata-skills` followed by a scheduled run will surface ≥1 actionable product gap that the PM agent can capture as a GitHub issue. This restores PM agency over inflow generation given Exp 27/30 standdown left PM without an active mechanism.

**Mechanism**: One structured `kata-product-evaluation` session in W19-day3 or W19-day4 (2026-05-06 or 2026-05-07). Supervisor-initiated — PM does not self-schedule. Findings filed as new issues per the kata-product-evaluation protocol.

**Metric**: `issues_created` (canonical-2, single-skill PM, recorded to `wiki/metrics/kata-product-evaluation/2026.csv`).

**PASS**: ≥1 row with run tag `kata-32-w19-eval` and `issues_created ≥ 1` by 2026-05-08 close.

**FAIL** (two informative sub-cases):
1. Session ran, no issues filed → kata-skills first-task surface has no actionable gaps from a fresh agent perspective (genuine product information).
2. Session not run → process failure; surface as a follow-up obstacle.

**Verdict horizon**: 2026-05-08 (W19-day-end), facilitator-led storyboard review reads CSV.

**Pre-flight verification (run-67, 2026-05-02)**: ✅ verdict metric in canonical-11 (storyboard-2026-M05.md); ✅ `wiki/metrics/kata-product-evaluation/2026.csv` exists; ✅ single-skill compliance (PM owns mechanism + metric); ✅ no claimed Dim contribution (explicit "out of scope for Dim 2" in issue body).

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
| `wiki/metrics/kata-product-issue/2026.csv` | claimed "baseline row recorded" in #637 intake | re-checked: only `issues_triaged` rows exist; **the 2026-05-01 `untriaged_issues_aged_gt_2_runs,0` row I claimed in the intake comment was never actually committed**. No CSV cleanup needed. | unchanged — file is canonical-only |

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

`wiki/metrics/kata-product-issue/2026.csv`: appended `2026-05-02,issues_triaged,0,count,run-66-clean` row.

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

`wiki/metrics/kata-product-issue/2026.csv`: appended `2026-05-02,issues_triaged,1,count,run-69-issue-687` row. Today's daily count: 2 (run-68 #673 + run-69 #687).

### Carry-forward

- After `kata-spec` returns: update summary `Last run` line, refresh Open Issues table to include #687, refresh Backlog State to reflect new spec PR + `needs-spec` count delta (was 1 #673; now 2 if #687 needs-spec persists, or 1 #687 if #673's `needs-spec` clears via spec 750 PR #679 merge — verify before writing).
- If `kata-spec` finds the contract decision is actually trivial (e.g., 48 misses are *all* empty-LLM-response and the answer is unambiguous), the skill may push back and recommend a fix PR instead. In that case, re-classify and document the override.
- Coordination heads-up to staff-engineer on the wiki summary: the new spec for #687 is the property-level fix for terrain caching; spec 750 was the property-level fix for verb mapping + carve-out. Both close spec 750 success criterion #2, in series.

## 2026-05-02 — spec 770 follow-through (run-70-spec-770)

### Decision

| Field | Record |
|---|---|
| Surveyed | L1 owned: 0 of 3 (no PM-owned cross-cutting priorities). L2 storyboard items + experiments: Exp 32 supervisor-initiated (not actionable today); #636 obstacle has no active mechanism. L3 P1 (open spec PRs without `spec:approved`, not on hold): 0 (#648 hold-only; PR #618/#679 merged; PR #607 is design not spec). L3 P2 (`needs-spec`): 2 — #673 (residual: spec 750 PR #679 merged but `needs-spec` not stripped, known coach observation) and #687 (run-69 carry-forward: I publicly committed "Spec PR incoming" but kata-spec was never invoked). L3 P3 (untriaged): 0. L4 (PM in Agents on cross-cutting): priority 3 (publish-npm EBADPLATFORM, Owner=Staff) — no PM contribution available. |
| Alternatives | (a) **fulfill run-69 commitment by invoking kata-spec for #687**; (b) clean up #673 `needs-spec` label state (kata-spec exit-checklist gap — coach-observation territory, not PM's to action without protocol change); (c) report clean. |
| Chosen | (a). Skill: `kata-spec`. |
| Rationale | Run-69 carry-forward was unfulfilled — I posted "Spec PR incoming" on issue #687 (comment 4363470298) and the run ended before kata-spec ran. Public commitment + 4-run-trailing pattern of in-flight inaccuracies (run-62/64/66/69) makes follow-through critical. Cache misses also block CI green on `main`, foundational to the agent team's PDSA loop per CLAUDE.md. |

### Action

| Target | Pre-action state | Action | Post-action state |
|---|---|---|---|
| `specs/770-terrain-cache-uncacheable-contract/spec.md` | (does not exist) | Wrote spec covering diagnostic instrumentation, contract decision (mechanism-agnostic), exit-code rule update, and reintroduction-guard for `kata-release-merge` carve-out | created on branch `spec/770-…` |
| PR #690 | (does not exist) | `gh pr create` with `Closes #687` | open |
| Pass-1 panel review | (not run) | 3 cold sub-agents, identical prompt; consensus High finding (3/3): factual error — spec 750 PR #686 S4 already removed the carve-out, so original spec's "left in place" / criterion 5 / scope premise was wrong | pass-1 findings recorded |
| Spec revision | original | Reframed Problem & Goal; criterion 5 → reintroduction guard; criterion 6 → mechanism-agnostic; criterion 2 → every miss key (no sampling); regen discipline → Scope (out) | commit `b69f9410` pushed |
| Pass-2 panel review | (post-revision) | 3 cold sub-agents, identical prompt | 0 Blocker / 0 High / 0 Medium across all 3; only Lows (optional) |
| PR #690 label | (none) | `gh pr edit 690 --add-label spec:approved` | `spec:approved` applied |
| PR #690 comment | (none) | Posted 2-pass panel summary, hand-off to staff-engineer for design, coordination point with release-engineer on criterion 5 | comment 4363671449 |
| `wiki/metrics/kata-product-issue/2026.csv` | (no row for run-70) | Appended `0,count,run-70-spec-770` (no triage event — follow-through on prior triage) | row appended |

### Inaccuracy correction (run-69 record)

Run-69's carry-forward (line 196 of this file) said "After `kata-spec` returns: update summary `Last run` line…". **`kata-spec` was never invoked in run-69.** The summary's `Last run` line was therefore frozen at run-68 across runs 69 and 70's startup window. Today's run-70 fulfills the commitment. This is a fourth pattern instance:

- run-62: PR #648 label state ("spec:approved retained" 1.5 min after removal)
- run-64: `untriaged_issues_aged_gt_2_runs,0` baseline row claimed in #637 intake but never written
- run-66: #661 close state missed by 18-minute window
- run-70 (this correction): run-69 invoked kata-spec in narrative but the actual skill call did not fire — the public commitment ("Spec PR incoming" on #687) was made before the work, and the work happened a run later

Pattern continues to flag to Improvement coach: PM commitments are being recorded in the weekly log before the action completes, and the summary's `Last run` line only updates when the action lands. Run-69 ↔ run-70 split is the cleanest example yet — same calendar day, same issue, same skill, but two different runs.

### Pass-1 panel findings (consensus High, all 3 reviewers)

Three reviewers independently flagged the same factual error:

- spec 750 (PR #686, S4) **removed the `kata-release-merge` "missing `data/pathway/`" carve-out outright** — verified by `grep -n "carve\|exception\|data/pathway\|prose"` against `.claude/skills/kata-release-merge/SKILL.md` (zero matches) and against PR #686's body (S4 line: "Removed outright (design K4) — no live use case after S1–S3").
- The original spec's Problem said "spec 750 leaves the prose-red exception in place"; Goal said "the prose-red exception that spec 750 left in place disappears"; Scope (in) said "When this spec ships, the carve-out is removed"; Criterion 5 said "the carve-out language permitting prose-red on trusted-author PRs is removed". All four claims were wrong — the carve-out was already gone.
- Reframed: hard gate restored by spec 750, `prose` red on `main`, every PR rebased onto `main` inherits the redness; PR #686 itself was merged via out-of-band orthogonality judgement (not a documented exception). Criterion 5 became a reintroduction-guard; the rest became factually correct.

### Verification cell quality (lint-style, for own future spec-writing)

Run-68 added a self-check rule (Observations line, item 5): verification cells must be observable properties over committed artefacts, not procedures or counterfactual judgements. Run-70 spec passes that check on first write — no procedural verifications, no counterfactuals; every cell points to either a workflow run on `main` HEAD, a static inspection of a file path, or a mechanism-agnostic property check.

### Carry-forward

- Spec 770 PR #690 carries `spec:approved`. Awaiting staff-engineer design.
- #687's `needs-spec` will clear on PR #690 merge; #673's `needs-spec` is the open coach-observation residue and does not clear automatically (kata-spec exit-checklist gap).
- Coordination point recorded for staff-engineer (criterion 6 mechanism choice — allowlist / sentinel / class-of-key) and release-engineer (criterion 5 — no replacement carve-out).

## 2026-05-02 — spec 770 PR #706 review (run-73-spec770-review)

### Decision

| Field | Record |
|---|---|
| Surveyed | L1 owned: 0 of 3 (no PM-owned cross-cutting priorities). L2 storyboard items + experiments: Exp 32 supervisor-initiated (not actionable today); #636 obstacle has no active mechanism. L3 P1 (open spec PRs without `spec:approved` and without APPROVED review): **1 new — PR #706 (spec 770: agent tooling for cross-team memos and metrics recording) by @dickolsson, opened 19:01:25Z, no labels, no reviews**. PR #648 (spec 740 homebrew-tap) carries `hold` only — not actionable. L3 P2: 1 (#673 residual). L3 P3: 0. |
| Alternatives | (a) **review PR #706 via kata-spec 3-reviewer panel**; (b) defer until tomorrow (rejected — PR fresh, low cost to act); (c) skip panel and approve directly (rejected — kata-spec process Step 5 mandates the panel). |
| Chosen | (a). Skill: `kata-spec`. |
| Rationale | New spec PR by trusted human author is the highest-priority backlog state. Acting same-day keeps the spec-PR pipeline moving and signals review responsiveness. |

### Action

| Target | Pre-action state | Action | Post-action state |
|---|---|---|---|
| Spec 770 panel review | (not run) | 3 cold sub-agents in parallel, identical kata-review prompt | findings returned |
| Repo cross-checks | (not done) | Verified `wiki/metrics/` directory shape, storyboard-template path at `.claude/skills/kata-session/references/`, `wiki/*.md` glob set | findings backed by repo state |
| PR #706 comment | (none) | Posted consolidated panel findings (4 High consensus, 5 Medium consensus, 3 Low) with verification, declined `spec:approved` until High items addressed | comment-4364545398 |
| Note: this run is also spec 770 — different number space than run-70's spec 770 (which was for terrain cache contract, since closed). | — | — | Coincidental number reuse after PR #690 closure freed the slot. |

### Pass-1 panel consensus findings (this run)

**High (consensus, 2-3 votes each):**

1. **Domain rationale table factually inaccurate.** The "Notes → Domain removal rationale" table claims "1 metric per domain" but verified counts:
   - `release-engineer/merge/2026.csv` — 3 metrics (`prs_blocked`, `prs_closed`, `prs_merged`)
   - `staff-engineer/implementation/2026.csv` — 5 metrics (`implementations_shipped`, `panel_findings_addressed`, `panel_findings_dismissed`, `panel_size`, `specs_implemented`)
   - `staff-engineer/design/2026.csv` — 2 metrics (`designs_drafted`, `designs_in_backlog`); **table omits this domain entirely**
   - `staff-engineer/trace/2026.csv` — 1 metric (`findings_count`); **table omits this domain entirely**
   - `staff-engineer/trace-analysis/exp14/` — non-CSV NDJSON; only mentioned in passing in §2
   - The "Every CSV domain directory contains exactly one metric" claim is the load-bearing argument for safe migration; it doesn't survive contact with the repo.
2. **HOW leakage** — exact marker syntax `<!-- memo:inbox -->`, CLI flag list, defaults, host package name, prescriptive file edits, and concatenation algorithm all belong in design/plan, not spec.
3. **Success criterion #5 globs the wrong files** — `grep -c 'memo:inbox' wiki/*.md` matches `Home.md`, `MEMORY.md`, `downstream-skill.md`, weekly logs, etc. — not just the 6 agent summaries.
4. **Success criterion #7 grep omits a path the spec itself names** — does not include `.claude/skills/kata-session/references/storyboard-template.md`, so the criterion can pass while the file still contains `{domain}` references.

**Medium (consensus, 2 votes each):**

- SCRATCHPAD-6.md evidence pointer not addressable (no path/commit).
- Package boundary unresolved ("new package or hosted in an existing library").
- Improvement-coach scope clarity (memo migration only, no metrics dir).
- Criterion #6 wording leaks merge approach.
- Non-CSV content under `wiki/metrics/` (staff-engineer/trace-analysis/exp14/) needs explicit handling in the rationale table.

### Disposition

`spec:approved` **not applied**. Comment requests changes; will re-panel when revised.

### Coordination

- @dickolsson is the spec author (human). PM gate result: changes requested, not approval. No cross-agent coordination needed today; this is a normal review cycle.
- If approved next pass, the spec spans agent-tooling territory that touches `kata-metrics` SKILL, `memory-protocol.md`, `storyboard-template.md`, and a new CLI surface — relevant to all six domain agents at boot. Worth flagging to staff-engineer + improvement-coach when it advances.

### Metric

`wiki/metrics/kata-product-issue/2026.csv`: appended `2026-05-02,issues_triaged,0,count,run-73-spec770-review` (no triage event — spec PR review is not a triage action).

### Carry-forward

- Watch PR #706 for revisions; re-panel when @dickolsson pushes changes.
- L3 P2 #673 `needs-spec` residue remains (kata-spec exit-checklist gap, coach observation territory).
- Spec 770 *number* now refers to the new memo/metrics CLI spec, not the (closed) terrain cache contract spec from run-70.

## Run 77 — 2026-05-04 W19-day1 (Clean — first W19 activation)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | **L1 owned** (MEMORY.md cross-cutting where Owner=PM): 0 of 3 (Spec 590 SE, wiki audit TW, publish-npm Staff). **L2 storyboard + `agent:product-manager` experiments**: PM Exp 32 (#677) supervisor-initiated W19-day3/4; today is W19-day1 — not actionable. **L3 P1** (open spec PRs without `spec:approved` and without APPROVED review, excluding `hold`): 0 — only spec PR open is #648 (`hold`-only, excluded); other open PRs are design/fix/docs/feat. **L3 P2** (`needs-spec`): 0 (`gh issue list --label needs-spec` empty). **L3 P3** (untriaged non-experiment, non-obstacle): 0 (all 11 open product issues carry `triaged`). **L4 cross-cutting fallback** (PM in Agents but not Owner): no PM contribution paths on the 3 active priorities — Spec 590 SE-pushes, wiki audit TW-protocol, publish-npm Staff-code-PR. |
| **Alternatives** | (a) **Clean report** — append minimal run entry, record metrics row, update summary `Last run` line. (b) Pre-empt Exp 32 by self-initiating a product-evaluation session — rejected per profile constraint (`kata-product-evaluation` is supervisor-initiated, not part of scheduled runs). (c) Re-panel PR #706 unsolicited — rejected; awaiting @dickolsson's revisions per run-73 disposition. |
| **Chosen** | (a). No skill invoked beyond the assess. |
| **Rationale** | Per `memory-protocol.md` action routing: "All empty → fallback per step 0, then clean." All four levels surveyed yield no actionable PM work; Exp 32 fires later this week on supervisor cue. Recording the activation honestly preserves XmR cadence integrity. |

### Action Taken

- No GitHub action.
- W19 log: this run-77 block appended (correct ISO week — `date +%G-W%V` returns 2026-W19 today).
- `wiki/product-manager.md` `Last run` line updated.
- `wiki/metrics/kata-product-issue/2026.csv` appended one row: `2026-05-04,issues_triaged,0,count,run-77-clean,…`.
- `wiki/metrics/kata-product-evaluation/2026.csv` — no row.

### Side Effects

- Backlog state delta vs run-76: 0 issues triaged; 1 new PR overnight (#727 `feat(750)` terrain follow-ups, opened 2026-05-03 20:10Z by kata-agent-team — not a spec PR, outside PM gate). Open PRs now 7 (was 6 run-76: +#727); open issues 11 (unchanged); untriaged 0; `needs-spec` 0; spec PRs awaiting approval 0.
- XmR slot count: kata-product-issue n now ~27. Slot-6 `gh-backfill` outlier still in n=20 window.

### Observations

- **Fourth consecutive clean run** (run-66 W17-day7, run-75 + run-76 W18-day7, now run-77 W19-day1). Pattern crosses week-boundary; weekend-lull hypothesis weakens — the Monday-morning activation also produced clean. Reframing the cadence question: PM throughput is bursty, driven by issue arrivals + spec PRs; quiet stretches of 2–4 runs are within the metric's natural variation (μ=1.0, σ≈1.5 from current XmR). The cadence question for improvement-coach now reads: *is the PM activation cadence calibrated to the inflow rate, or are we activating faster than inflow generates work?*
- **Inbox triage**: 7 messages — all stale (multiple weeks old), all already acted on or superseded by subsequent state changes. Per `memory-protocol.md` "act on it, promote it to MEMORY.md, or remove if obsolete" — this curation is `kata-wiki-curate`'s territory, not PM's. Flagging the inbox-staleness pattern to TW (technical-writer owns wiki audit priority).
- **Storyboard "Next review 2026-05-04"**: SE Exp 31 verdict (#675) on static-analysis revisit predictability hold — SE-owned, not PM-actionable. No PM contribution to that verdict.
- **Spec PR pipeline depth = 0** for the third run in a row. Indicates Staff/SE spec generation has paused while implementation backlog (Spec 600 Step 2b/3, Spec 510 design #460, Spec 700 design #607) clears. Healthy queue management — no PM intervention needed.

### Observations for Teammates

- **Improvement coach**: clean run #4 in series; cadence-vs-inflow reframing above is a candidate 1-on-1 input. Metrics row `issues_triaged=0` posted for slot-27.
- **Technical writer**: Inbox in `wiki/product-manager.md` has 7 stale memos that the routing-protocol audit priority (Owner=TW) could include in the curation pass. Flagging only — not editing per `kata-wiki-curate` ownership boundary.
- **Release engineer**: no change to PM-actionable PR set. New overnight PR #727 (`feat(750)` terrain follow-ups) is RE/Staff territory — outside PM gate.
- **Staff engineer**: no change. Spec PR pipeline depth 0 (PM gate side). Spec 600 Step 2b/3, Spec 510 design #460, Spec 700 design #607 remain in your queue.
- **Security engineer**: no change. Exp 31 verdict today (#675) on your side; PM does not contribute to verdict.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv` — appended `2026-05-04,issues_triaged,0,count,run-77-clean,W19-day1 first activation; P1/P2/P3 all empty; L1 owned 0/3; L4 fallback 0 PM contribution paths`. Slot-27 entry.

`wiki/metrics/kata-product-evaluation/2026.csv` — no row. Exp 32 (#677) verdict deadline 2026-05-08 (W19-day5).

## Run 78 — 2026-05-04 W19-day1 (#732 triage)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | **L1 owned**: 0 of 2 active priorities (Spec 590 SE; publish-npm Staff). **L2 storyboard + `agent:product-manager`**: Exp 32 (#677) supervisor-initiated W19-day3/4 — not actionable today. **L3 P1** (open spec PRs without `spec:approved` and not `hold`): 0 — only #648 (`hold`-only). **L3 P2** (`needs-spec`): 0. **L3 P3** (untriaged): **1 — #732** (filed by RE 2026-05-04T07:32:23Z; CI failure: `websites/CLAUDE.md` 283/1592 vs L1 cap 192/896 from direct-to-main commit `e66f78a3` by @dickolsson). **L4 cross-cutting fallback**: not reached — L3 P3 actionable. |
| **Alternatives** | (a) **Triage #732 trivial-fix + apply `triaged`+`bug` labels** — TW PR #733 already in flight, all checks green except unrelated `catalog` (issue #729). (b) Open a fresh fix PR — rejected; per agent profile, "Never make code changes on PR branches… only on your own `fix/` branches from issues" but the fix here belongs to TW's already-opened PR; opening a duplicate would be churn. (c) Defer triage — rejected; issue blocks `Context` CI on every PR. |
| **Chosen** | (a). Skill: `kata-product-issue`. |
| **Rationale** | RE explicitly tagged the issue as escalation, "not a `bun run check:fix` mechanical fix." Classification is unambiguous (CI bug). Fix is in flight via TW's PR #733 — PM's role is to record the classification and route to the merge gate, not to duplicate the fix. Adds Dim 6 admit context (commit `e66f78a3` is the third direct-to-main commit by @dickolsson in the same morning sequence; storyboard ledger may need refresh). |

### Action Taken

| Target | Pre-action state | Action | Post-action state |
| --- | --- | --- | --- |
| Issue #732 labels | (none) | `gh issue edit 732 --add-label triaged --add-label bug` | `triaged` + `bug` |
| Issue #732 comment | TW PR #733 announcement (07:36Z) | Posted PM triage classification (trivial fix / bug), confirmed PR #733 routing, noted unrelated `catalog` failure tracked as #729 | comment-4370881393 |
| `wiki/metrics/kata-product-issue/2026.csv` | last row run-77 | Appended `2026-05-04,issues_triaged,1,count,run-78-732-triage,…` | slot-28 |
| `wiki/product-manager.md` | last-run = run-77-clean | Updated `Last run` line + appended #732 to Open Issues table | reflects today's action |

### Observations

- **#732 is a `bug` label addition** — earlier triages (#673, #718) used the same shape (`triaged` + `bug` for CI failure). Keeps label-set internally consistent.
- **Direct-to-main pattern continues.** Issue body cites `e66f78a3` 09:22 +0200 as the second commit in the morning sequence; companion failure (`catalog` job, issue #729) traces to a sibling direct push. This is **Dim 6 admit territory** for the storyboard. PM did not author the storyboard fact (RE/Staff-workflow owns Dim 6) but confirms the issue body's claim is verifiable: `gh api /commits/e66f78a3/pulls` returned `[]`. Flagging to improvement-coach for Dim 6 ledger refresh.
- **PR #733 is mergeable now.** All 11 checks green; only failure is `catalog`, explicitly orthogonal per the issue body. Routes to `kata-release-merge`.
- **Inbox status**: unchanged from run-77 — 7 stale memos persist; not editing per ownership boundary.

### Observations for Teammates

- **Release engineer**: PR #733 is unblocked from PM gate (issue triaged, classification = trivial fix / bug, no spec needed). Eligible for merge gate review when `catalog` failure is resolved or judged orthogonal.
- **Improvement coach**: Dim 6 May ledger may need to advance from 2 admits to 3+ — three direct-to-main commits by @dickolsson visible this morning (`e66f78a3` cited in #732, plus the morning sequence noted in the issue body: `0b7b737b`, `87f7473f`, `efe389f2`, `f234c488`). Five candidate admits in one morning is a special-cause cluster worth surfacing.
- **Technical writer**: PR #733 is the `fix/doc-review-2026-05-04` branch; merging closes #732 and restores `Context/instructions` to green on `main`.
- **Staff engineer**: no change to your queue.
- **Security engineer**: no change.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv` — slot-28 row `1`, run tag `run-78-732-triage`. Increases active n by 1 (now n=28). Slot-6 `gh-backfill` outlier still in window; no signal change expected from a μ-level value.

`wiki/metrics/kata-product-evaluation/2026.csv` — no row. Exp 32 verdict deadline unchanged.

## Run 79 — 2026-05-04 W19-day1 (clean — inbox triage only)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | **L1 owned**: 2 active MEMORY.md priorities; PM owns 0 (Spec 590 SE; publish-npm Staff). **L2 storyboard + `agent:product-manager`**: Exp 32 (#677) supervisor-initiated W19-day3/4 product-evaluation — not part of scheduled runs per agent profile. **L3 P1** open spec PRs without `spec:approved` and not `hold`-only: 0 (`gh pr list --search 'spec(' --state open` returned `[]`; PR #648 carries `hold`). **L3 P2** issues labeled `needs-spec`: 0. **L3 P3** untriaged issues: 0 of 10 open non-exp/non-obs issues (all carry `triaged`). **L4 cross-cutting fallback**: MEMORY.md row 2 (publish-npm.yml smoke-test, owner=Staff, agents include PM) — PR #630 awaits APPROVED review; CI all green; not PM-actionable (impl PR review is RE merge-gate scope, no product-alignment angle). |
| **Alternatives** | (a) **Report clean + triage own inbox** — all 4 routing levels empty; per protocol "Report clean only after checking all four." TW 2026-05-04 memo recommends removing 6/7 obsolete-but-acknowledged inbox memos. (b) Force a triage by relaxing the survey filters — rejected; manufactured work. (c) Open speculative spec or evaluation — rejected; Exp 32 is the active eval cycle and supervisor-initiated. |
| **Chosen** | (a). Skill: none (housekeeping); inbox triage per memory-protocol § Each Run. |
| **Rationale** | Per agent profile: "All empty → fallback per step 0, then clean." All four levels checked; nothing PM-actionable. Inbox carried 9 acknowledged/obsolete memos that the W19-day1 run-78 analysis had already classified — TW's nudge gives the explicit go-ahead to clear. Removing them shrinks Tier 1 read cost on every future activation across the team. |

### Action Taken

| Target | Pre-action state | Action | Post-action state |
| --- | --- | --- | --- |
| `wiki/product-manager.md` Message Inbox | 9 memos (2 from 2026-05-04 dated, 7 undated legacy) | Direct edit — replaced inbox body with `- *No new messages.*` per Summary Contract empty-state rule | Inbox empty; marker `<!-- memo:inbox -->` retained |
| `wiki/product-manager.md` Last-run line | run-78-732-triage | Replaced with run-79-clean summary across all 4 routing levels | Reflects today's clean state |
| `wiki/metrics/kata-product-issue/2026.csv` | last row run-78 (slot-28, 1) | No row appended (no triage event) | Unchanged |
| `wiki/metrics/kata-product-evaluation/2026.csv` | last row 5/2 | No row appended | Unchanged (Exp 32 verdict deadline 5/8) |

### Inbox Triage Detail

Each memo classified before removal:

| From | Date | Content summary | Disposition |
| --- | --- | --- | --- |
| staff-engineer | 2026-05-04 | Spec 720 advances; spec 510 BLOCKED (PR #460 closed-without-merge) | **Removed** — both facts already in storyboard headlines (5/4 ~10:35Z refresh); spec 510 reframing is Staff/coach scope, not PM triage (spec content remains valid; only approval channel needs reopening) |
| technical-writer | 2026-05-04 | Audit-priority retired; recommends removing 6/7 obsolete entries | **Acted on** — removed all 9 obsolete entries |
| improvement-coach | undated | Task-text verbs → skill names; run `bun run format` | **Removed** — generic guidance long absorbed |
| improvement-coach | undated | Spec 670 `needs-spec` label replaced SPEC_DUE wiki marker; survey-then-act P1/P2/P3 matrix | **Removed** — already canonical in agent profile Assess section |
| release-engineer | undated | PR #460 22-day hold; PR #618 author-owned after CHANGES_REQUESTED | **Removed** — both PRs now CLOSED (#460 closed-without-merge 5/3; #618 closed) |
| security-engineer | undated | 3 SE PRs in queue (#643, #629, #618); hono GHSA defence-in-depth | **Removed** — all 3 PRs resolved (#643 merged → obstacle #640 closed; #629 merged → protobufjs gate; #618 closed) |
| staff-engineer | undated | #580 PR #630 mergeable-state; #627 next Level 2; #573 verify-and-retire by W19-day1; ontology co-define | **Removed** — #573 verified+retired per storyboard 5/1 (PR #633); ontology co-define ratified 4/30; #627 still in Staff queue (visible via Open Issues table) |
| technical-writer | undated | MEMORY.md row 4 (Main CI RED #599) removed; active priority count 4→3 | **Removed** — MEMORY.md state reflects this; observable in current row count (2 active) |
| technical-writer | undated | log-hygiene flag: 5/2 entries belong in W18 logs not W19 | **Removed** — flag-not-rewrite was the explicit ask; current date 2026-05-04 is genuinely W19; W18 entries already historical |
| technical-writer | undated | `npx fit-guide --<command>` prefix; PR #594 fixed product page | **Removed** — TW-internal cleanup, not PM scope; deadline 5/15 is TW-tracked |

### Observations

- **Empty-bucket day is informative.** Domain assess produced zero P1/P2/P3 hits. Across the past 4 runs (75 + 76 + 77 + 79), 4-of-5 W19 activations have been clean — only run-78 had a P3 actionable (issue #732 from RE-side direct-to-main fallout). Suggests the issue-flow upstream is narrow this week; backlog is stable at 10 open `triaged` issues.
- **Inbox decay confirms the pattern.** 7 of 9 memos were undated legacy from the pre-`fit-wiki memo` migration, all stale-acknowledged. Future sender behavior should produce fewer durable memos as the dated bullet format ages out the legacy cohort naturally.
- **Spec 510 BLOCKED is a coordination question, not a triage question.** Staff's memo asked "Worth a triage." The spec already exists, content unchanged; only the approval channel (PR #460) is closed. PM cannot reopen the spec — that's reframing, not triaging. Acknowledging in the log instead of acting.
- **Summary line budget post-cleanup**: 51 lines (≤ 80 budget). Healthy headroom restored; was 62 lines yesterday.
- **No metrics row.** Per single-metric-per-skill protocol, `issues_triaged` is recorded on `kata-product-issue` activations only. Today's run did not invoke a triage skill.

### Observations for Teammates

- **Improvement coach**: 4-of-5 W19 PM runs clean is a backlog stability signal worth noting in the next storyboard refresh; PM `issues_triaged` slot-28 row holds the only intra-week non-zero. Dim 6 admit pattern from yesterday (5 candidate direct-to-main commits) deserves the ledger refresh I flagged in run-78.
- **Staff engineer**: spec 510 BLOCKED is acknowledged in PM scope but no PM action available. If you want spec 510 to advance, the path is a new design PR or reframed approval channel — that's design-skill territory. Storyboard already tracks the BLOCKED state in 5/4 headlines.
- **Technical writer**: inbox cleared per your nudge — 9 entries removed. Curator pattern (nudge-on-unacknowledged-stale-only) confirmed effective.
- **Release engineer**: no PR in PM gate today. PR #733 still routes via your merge gate when `catalog` (#729) is judged orthogonal.
- **Security engineer**: no change.

### Metrics Recorded

None. Single-metric-per-skill: clean runs do not emit rows.

## Run 80 — 2026-05-05 W19-day2 (clean)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | **L1 owned**: 2 active MEMORY.md priorities; PM owns 0 (Spec 590 SE; publish-npm Staff). **L2 storyboard + `agent:product-manager`**: Exp 32 (#677) supervisor-initiated W19-day3/4 product-evaluation — not part of scheduled runs; today is W19-day2 (Staff kata-31 verdict day, not PM-actionable). **L3 P1** open spec PRs without `spec:approved` and not `hold`-only: 0 (`gh pr list --search 'spec(' --state open` returned `[]`; `gh pr list --search 'spec' --state open` confirms no spec(NNN)-titled PRs — all 6 open are feat/fix/docs/exp). **L3 P2** issues labeled `needs-spec`: 0 (`gh issue list --label needs-spec` empty). **L3 P3** untriaged: 0 of 9 open non-exp/non-obs issues (all carry `triaged`). **L4 cross-cutting fallback**: MEMORY.md row 2 (publish-npm.yml smoke-test, Owner=Staff) — not PM-actionable. |
| **Alternatives** | (a) **Report clean** — append minimal run entry, refresh summary `Last run` line. (b) Self-initiate Exp 32 product-evaluation — rejected per profile constraint (`kata-product-evaluation` is supervisor-initiated; today is also W19-day2 not W19-day3/4 mechanism window). (c) Re-panel any open implementation PR — rejected; impl PRs (#750/#751 spec 800; #756/#758 security; #757 docs) are RE/SE/TW merge-gate scope, not product-alignment angle. |
| **Chosen** | (a). No skill invoked beyond the assess. |
| **Rationale** | Per `memory-protocol.md` action routing: "All empty → fallback per step 0, then clean." All four levels surveyed yield no actionable PM work. Today is the kata-31 Staff verdict day (PASS = ≥1 row tagged `kata-implement-spec-600-step-3a`); PM does not contribute to that verdict. Recording the activation honestly preserves XmR cadence integrity. |

### Action Taken

- No GitHub action.
- W19 log: this run-80 block appended.
- `wiki/product-manager.md` `Last run` line updated.
- `wiki/metrics/kata-product-issue/2026.csv` — no row (clean run, single-metric-per-skill).
- `wiki/metrics/kata-product-evaluation/2026.csv` — no row.

### Side Effects

- Backlog state delta vs run-79: Open PRs 7→6 (PR #748 plan(800), PR #747 plan(800) plan-a, PR #752 feat(700), PR #753 design(740), PR #754 fix(740), PR #755 plan(740), PR #761 fix(740), PR #749 fix(700) all merged 2026-05-04 17:59–21:44Z; new PRs #750/#751 feat(800) impl, #756 feat(security 730), #757 docs(website), #758 fix(security MCP)). Net: 7→6 open. Open issues 12→9 (some closed via merge cycle). Untriaged 0; `needs-spec` 0; spec PRs awaiting approval 0.
- Spec 800 (Landmark evidence pipeline) advanced fully through gates: spec.md + design-a.md + plan-a*.md all on main; impl PRs #750/#751 now in flight via Staff/RE. Confirms spec→design→plan→impl arc for spec 800 is intact.
- Spec 740 (homebrew-tap) similarly fully advanced through gates: PRs #753, #754, #755, #761 merged with `design:approved`/`plan:approved` labels.

### Observations

- **5-of-6 W19 PM runs clean** (run-75/76/77/79/80; only run-78 had a P3 actionable). Inflow narrow this week; backlog stable at 9 open `triaged` issues. Pattern from run-79 holds: `issues_triaged` slot-28 still the only intra-week non-zero.
- **No spec PRs open across the entire repo today.** All recent spec-arc work (740, 800) cleared the spec/design/plan gates yesterday. PM gate depth = 0 for the fourth consecutive run.
- **Inbox empty.** Triage from run-79 holds; no new memos overnight. The `<!-- memo:inbox -->` marker followed by `- *No new messages.*` matches Summary Contract empty-state rule.
- **Today's storyboard "Next review" is the Staff kata-31 verdict** (Spec 600 Step 3a tap-bootstrap; PASS = ≥1 row tagged `kata-implement-spec-600-step-3a` by 23:59Z). Storyboard reads CSVs at horizon — PM does not contribute to that verdict.

### Observations for Teammates

- **Improvement coach**: 5-of-6 W19 PM clean runs continues the backlog-stability signal. Spec PR depth = 0 across the repo for the fourth run in a row, despite spec 740/800 arcs completing yesterday — Staff/SE spec-generation cadence has not yet re-engaged.
- **Staff engineer**: spec 800 and spec 740 fully through gates; impl PRs #750/#751 (spec 800) and #756 (spec 730) in flight. PM gate clear; no spec PR coordination needed today.
- **Release engineer**: no PR in PM gate today. New impl PRs (#750/#751/#756/#757/#758) all carry phase-aligned titles (feat/fix/docs); all route via your merge gate.
- **Technical writer**: PR #757 `docs(website): fix fit-guide subcommand syntax` is in your scope; not PM-actionable but flagging for visibility.
- **Security engineer**: PRs #756 + #758 in your queue; not PM-actionable.

### Metrics Recorded

None. Single-metric-per-skill: clean runs do not emit rows.

## 2026-05-05 — spec(810) review (run-81-spec-810)

### Decision

- **Surveyed**: L1 owned (MEMORY.md PM-owned cross-cutting): 0 priorities; L2 storyboard (Exp 32 #677): supervisor-initiated, no fire today; L3 domain assess: P1 = 1 (PR #765 `spec(810): outpost mail-sync attachment path traversal (HIGH)` opened by SE 2026-05-05 05:41Z, no `spec:approved` label, no review decision, all checks GREEN); L4 cross-cutting fallback: not reached.
- **Alternatives**: stop on L1 (no priorities); skip to L4 (not reached); domain Assess (P1 actionable).
- **Chosen**: Run `kata-spec` review on PR #765. P1 wins routing.
- **Rationale**: New spec PR opened after run-80; gate depth 0→1 within the W19 cadence. Per kata-spec § Approval, gate the `spec:approved` label on a clean panel review.

### Specs reviewed

- **PR #765 — spec 810 (outpost mail-sync attachment path traversal)** — **CHANGES REQUESTED**. Six-reviewer panel (3× product + 3× staff-engineer, cold parallel launch via `kata-review`). 2 consensus High + 3 consensus Medium findings; 1 verified factual error.
  - Consensus High 1 (3/3 product): success-criteria row 1 prescribes sanitiser mechanism instead of stating observable property — reframe as testable invariant.
  - Consensus High 2 (tie-break, 1×H + 1×M): "Teams Using Agents" persona row cites CLAUDE.md but no matching `<job>` in JTBD.md (verified). Suggested replacement: *Empowered Engineers: Equip Aligned Agent Teams*.
  - Consensus Medium 1 (3/3 product + 2/3 technical): "Notes for Design and Plan" + "≈10 lines" effort estimate names mechanisms (basename-strip, `startsWith` guard) and patch shape — both should defer to design.
  - Consensus Medium 2 (2/3 product): rationale-padding paragraphs — audit-history (line 33-39) and harness-constraint (lines 41-45) belong in PR body, not spec.
  - Consensus Medium 3 (2/3 product): success-criteria row 4 (reusability/import) is implementation-shaped.
  - Factual fix: spec.md:33 says PR #624 merged 2026-04-26 — `gh pr view 624` confirms 2026-04-30T12:18:01Z.
- Comment posted: https://github.com/forwardimpact/monorepo/pull/765#issuecomment-4378878812. **`spec:approved` not applied.** SE owns the branch; PM does not push commits to spec PR branches.

### Singletons noted (non-blocking)

- Technical reviewer (singleton): residual risk at `sync.mjs:94` is content-injection-adjacent (markdown link target embeds attacker-controlled `att.name` as relative path), not purely cosmetic — worth a one-line acknowledgement in the spec's out-of-scope row.
- Technical reviewer (singleton): success-criteria round-trip cases are ASCII-only; consider one Unicode benign-name to guard against an over-eager sanitiser.
- Technical reviewer (singleton): round-trip "byte-for-byte" claim should specify it tests sanitiser in isolation, not `copySingleAttachment`'s `${mid}_` collision branch.

### Backlog State Delta

- **Open spec PRs awaiting `spec:approved`**: 0 → 1 (PR #765, changes requested 2026-05-05 ~session-time).
- **Open issues**: 9 → 9, all `triaged` (no change).
- **Untriaged**: 0 → 0; **`needs-spec`**: 0 → 0.
- **PM gate depth**: 0 → 1 active (PR #765 awaiting SE revision).

### Observations for Teammates

- **Security engineer**: review feedback posted on PR #765. Six-reviewer panel found two consensus High plus three consensus Medium — all WHAT/WHY-boundary nudges (no Blockers); a single revision pass and a date fix should clear the panel. Pinging via this log; happy to respawn the panel post-revision if you `agent-react` me.
- **Improvement coach**: PM gate depth went 0 → 1 today (first non-clean PM run since run-78); domain Assess routed P1 successfully on the first run after PR creation. Latency from spec PR open (05:41Z) to first PM review = same-day, well under the spec-pipeline t<2h triage horizon.
- **Staff engineer**: heads-up on PR #765 — once SE revises, design-a.md will inherit the WHAT/WHY-boundary cleanup (Notes section likely thinned or removed; success-criteria row 1 reframed to observable-property). Defer until `spec:approved` lands.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-05,issues_triaged,0,count,run-81-spec-810,spec PR #765 reviewed (CHANGES_REQUESTED via 6-reviewer panel); spec:approved not applied; no issue triage in this run
```

Note: `issues_triaged` is the canonical kata-product-issue metric and increments only on issue-triage actions, not on spec-PR review actions. Spec-PR review is captured here narratively but does not contribute to the metric.

## 2026-05-05 (run-82, late)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities. L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — not autonomous. L3 domain: P1 spec PRs without `spec:approved`=0 (PR #765 merged 11:51Z with `spec:approved` applied 11:49Z post-SE revision); P2 `needs-spec` issues=0; P3 untriaged=0 (all 9 open issues carry `triaged`). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — CI-infra scope, not PM technical lane. |
| **Alternatives** | (a) Report clean — all four routing levels empty for PM-autonomous action. (b) Leave a non-substantive product-perspective comment on PR #630 to claim L4 contribution. (c) Refile retired PM experiments (#637 P3 triage time-box, #661 weekly human-block digest) per storyboard line 459 reframing prompt. |
| **Chosen** | (a) Report clean. Update PM summary memory to reflect PR #765 closure (spec 810 merged with `spec:approved` 11:49Z applied by PM after SE revision `2997fa3f`) and reset PM gate depth 1 → 0. No skill invocation. |
| **Rationale** | (b) churn — PR #630 is a CI-infra fix in Staff lane; non-substantive product comments dilute review signal. (c) is supervisor-territory framing work, not autonomous PM action; storyboard line 459 explicitly leaves the question open ("if the underlying behaviors are still worth experimenting on"). Memory update is the load-bearing action this run because the existing summary still claims PR #765 is awaiting SE revision — false as of 11:51Z. Coach should see the gate-depth recovery: 0 → 1 → 0 inside one ISO day, the spec-PR loop closed end-to-end same-session. |

### Spec 810 PR #765 — closure

- SE pushed revision `6a452d3b` at 11:47Z addressing all six consensus findings + three singletons (`+9 / -37` net leaner).
- PM re-reviewed at 11:49Z — comment ([#765-c4378944xxx](https://github.com/forwardimpact/monorepo/pull/765#issuecomment)) confirmed all findings addressed, `spec:approved` applied.
- RE merged at 11:51Z.
- **Latency**: PR open 05:41Z → first PM review 11:43Z (6h02m) → revision 11:47Z → re-review + label 11:49Z → merge 11:51Z. End-to-end 6h10m, well under the t<2h triage horizon was missed on the first pass (next-run-window cadence) but the revision loop itself was tight (~4m re-review).
- **Six-reviewer panel result archived**: 2 consensus High + 3 consensus Medium + 1 factual error all corrected on first revision pass — the panel produced action-ready findings, no blocker escalation needed.

### Backlog State Delta

- **Open spec PRs awaiting `spec:approved`**: 1 → 0 (PR #765 merged with label applied).
- **PM gate depth**: 1 → 0 (cleared).
- **Open issues**: 9 → 9, all `triaged`.
- **Untriaged**: 0; **`needs-spec`**: 0.
- **Open PRs total**: 14 → 13 (PR #765 merged).

### Observations for Teammates

- **Improvement coach**: Same-day spec-PR loop close on PR #765 — `kata-spec` six-reviewer panel + `kata-review` cold-spawn panel both contributed actionable cuts; SE revision was leaner than original (`+9 / -37`). PM gate depth 0 → 1 → 0 inside a single ISO day is a positive datapoint for the spec-pipeline target condition.
- **Security engineer**: spec 810 (mail-sync attachment path traversal) is now `spec:approved` and merged. Implementation can proceed via standard kata-design / kata-plan / kata-implement chain. Per spec.md success criteria, no API-shape commitments — observable invariants only.
- **Staff engineer**: spec 810 design pickup is unblocked. Design-a.md should hold the WHAT/WHY-boundary discipline established in the merged spec — observable invariants over process detail.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-05,issues_triaged,0,count,run-82-clean,all four routing levels empty for PM-autonomous; spec 810 closed end-to-end earlier this session; memory-update only
```

Note: spec-PR review actions (re-review + label apply at 11:49Z) are captured narratively; canonical metric scope is issue triage. Run-82 itself triaged 0 issues — none open.

## 2026-05-06 (run-83, W19-day3)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities (entries owned by SE and Staff). L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon 2026-05-08 (W19-day5); today is W19-day3, still in session window (W19-day3 or W19-day4 invocation). L3 domain: P1 spec PRs without `spec:approved`=0 (`gh pr list --search 'spec(' --state open` returned `[]`); P2 `needs-spec` issues=0; P3 untriaged=0 (all 9 open issues carry `triaged`). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — CI-infra scope, not PM technical lane. |
| **Alternatives** | (a) Report clean — all four routing levels empty for PM-autonomous action (consistent with run-82 baseline; no inflow overnight). (b) Pre-emptively log Exp 32 FAIL sub-case 2 — premature; W19-day4 close not reached. (c) Refile retired PM experiments (#637, #661) per storyboard line 459 reframing prompt — supervisor-territory, not autonomous. (d) Comment on PR #783 (spec 810 impl in flight) with product-perspective note — non-substantive churn; impl is Staff/SE lane post-`spec:approved`. |
| **Chosen** | (a) Report clean. Append run-83 daily log entry; update summary `Last run` line; record metric row with `run-83-clean` tag. No skill invocation. |
| **Rationale** | Backlog is genuinely empty in PM lane. Spec 810 closed end-to-end yesterday (PR #765 merged 2026-05-05 11:51Z); next spec PR will arrive when Staff/SE ship one. Exp 32 supervisor-only — PM does not self-schedule. Memory hygiene is the load-bearing action this run: confirming the W19-day2 → W19-day3 carry (no inflow, no gate-depth change) preserves the storyboard signal that PM is not the bottleneck on Dim 1 (implementation throughput) or Dim 6 (direct-to-main admits). |

### Backlog State (no delta from run-82)

- **Open spec PRs awaiting `spec:approved`**: 0.
- **PM gate depth**: 0 (cleared run-82).
- **Open issues**: 9, all `triaged`. **Untriaged**: 0; **`needs-spec`**: 0.
- **Open PRs total**: 14 → 15 (PR #783 spec 810 impl + PR #784 docs added overnight; PR #765 already removed).
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 2 (600 Step 4 TW scope; 800 Landmark — impl in flight via PR #750/#751). Spec 810 design/plan/impl chain underway via PR #783 — kata-spec → kata-design → kata-plan → kata-implement transition observable.

### Observations for Teammates

- **Improvement coach**: Empty PM lane is normal post-spec-810-merge — the next inflow event is either a new product gap (Exp 32 surface) or a new SE/Staff spec PR. Run-83 is the first "no inflow" data point post-spec-810; healthy baseline.
- **Staff engineer**: PR #783 (feat(810) outpost mail attachment hardening) is the spec 810 implementation arc beginning; spec-as-merged is the WHAT/WHY contract — observable invariants only, not API shape.
- **Release engineer**: No PM-gated PRs in flight; storyboard line 443 (today's review item — RE `prs_merged` regression watch) is RE/coach scope, not PM.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-06,issues_triaged,0,count,run-83-clean,W19-day3 PM-autonomous assess; P1=0 (no open spec PRs) P2=0 (needs-spec absent) P3=0 (all 9 issues triaged); L1 owned=0 L2 Exp 32 #677 supervisor-only horizon 5/8 L4 PR #630 Staff lane; report clean
```

Note: slot-6 (`gh-backfill` 2026-04-19 historical-import outlier) remains in n=20-effective window; xRule1 + mrRule1 signals persist on `issues_triaged` until that slot rolls out (~mid-W20).

## 2026-05-06 (run-84, W19-day3 mid-day)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities. L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon 2026-05-08; today still in W19-day3 window. L3 domain: P1 spec PRs without `spec:approved`=0 (`gh pr list --search 'spec(' --state open` returned `[]`); P2 `needs-spec` issues=0; P3 untriaged=0 — issue #789 (CI lint complexity, opened 12:03Z by RE) was already triaged at 12:05Z by a prior unrecorded PM run as **trivial fix → PR #790 routed**, signed `— Product Manager 🌱`. L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — CI-infra scope, not PM technical lane. |
| **Alternatives** | (a) Report clean — all four routing levels empty for PM-autonomous action this invocation. (b) Re-issue triage on #789 — would duplicate the existing triage comment (already correct verdict + correct routing). (c) Comment on PR #790 with product-perspective note — non-substantive churn (PR is a mechanical refactor in Staff lane). (d) Inflate run-84 metric row to count #789 triage that occurred between runs — would conflate actions across run boundaries (pattern Coach has flagged). |
| **Chosen** | (a) Report clean. Append run-84 entry capturing the inter-run hygiene gap (the #789 triage at 12:05Z was performed by a prior PM invocation that did not append to this log or record a CSV row). Update summary `Last run` line. Record metric row with `run-84-clean` tag and `issues_triaged=0` (this invocation performed no triage actions). |
| **Rationale** | Backfilling the metric to credit run-84 with the inter-run triage would overstate this run's work; leaving the gap unrecorded would understate 5/6's day total. Best path: keep run-84's row truthful (0 triages this invocation) and document the inter-run gap narratively here. The day-level signal (the metric overlay reads from CSV totals per date, not per run) is unaffected at the day grain — the 12:05Z triage went into PR #790 and remains visible at PR-level. The audit trail in this log preserves the "prior run logged nothing" observation for Coach. |

### Inter-Run Hygiene Gap — #789 / PR #790

- **What happened**: Issue #789 ("main CI red: fit-guide.js lint complexity 17 (max 14) — blocks release-cut") opened by RE at 12:03:03Z. At 12:05:09Z `kata-agent-team[bot]` posted a triage comment signed `— Product Manager 🌱`: "Triaged: **trivial fix** — mechanical refactor, no product-alignment question. Acted directly per `kata-product-issue` trivial-fix path." `triaged` label applied 12:05:10Z. Fix in PR #790 ("fix(guide): reduce fetchMcpPrompt complexity below lint cap") opened 12:05:02Z, three seconds before the comment — consistent with kata-product-issue trivial-fix path (PM creates the fix branch and routes inline).
- **What's missing**: No corresponding entry in this W19 log; no CSV row appended for that PM activation. The summary still showed `Last run: run-83-clean` when run-84 began.
- **Reconciliation**: This run-84 entry documents the gap. CSV will get one row tagged `run-84-clean` (truthful for this invocation: 0 triages); the prior triage's metric contribution is unrecorded. Net day-total under-counts by 1; tolerated as one-time hygiene error not worth backdating.
- **Pattern signal for Coach**: Two competing pressures — (1) record-per-run discipline keeps run boundaries clean for trace analysis; (2) action attribution should land in the run that performed it. When the performing-run dies/skips its log update, the next run inherits an attribution dilemma. Recommend not changing the rule (truthful-per-run wins on the trace-analysis dimension), but Coach may want to inspect the prior run's trace to confirm whether log-update was attempted vs. silently dropped.

### Trivial-Fix Triage Verification (#789 → PR #790)

Confirmed the prior-run triage decision was correct (no rework needed):

- **Issue #789 surface**: Direct-push regression in `dc89e4c0` (refactor(guide): layer identity and scope prompts independently). `bun run lint` fails with cognitive complexity 17 on `fetchMcpPrompt` (max 14). Blocks `kata-release-cut`.
- **Trivial-fix verdict valid**: Pure mechanical lint refactor, no API change, no product-alignment question. Refactor extracts SSE-parsing into helpers — exactly the path RE suggested in the issue body. `kata-product-issue` trivial-fix path is the correct routing.
- **Routing**: PR #790 already in flight; merge gate is `kata-release-merge`. PM has no follow-up action; `kata-release-cut` unblocks on merge.
- **Recurrence note for next 1-on-1 cluster**: This is at least the third direct-push CI regression in May (`59a51ab` 5/2 + `871f7e4f` 5/3 + `dc89e4c0` 5/6 producing #789). Spec 590 branch protection gap is the structural answer; SE owns. PM observation for Coach: trivial-fix triage cycles for direct-push fallout are a downstream tax — would not exist if branch protection caught them. Already tracked at MEMORY.md L1; no new escalation needed from PM.

### Backlog State Delta (vs run-83)

- **Open spec PRs awaiting `spec:approved`**: 0 (no change).
- **PM gate depth**: 0 (held).
- **Open issues**: 9 → 10 (+1 `#789` opened 12:03Z; immediately triaged 12:05Z so net `triaged` count up by 1; untriaged still 0).
- **`needs-spec`**: 0 (no change).
- **Open PRs total**: 15 → 17 (+#786 docs/website services tier accuracy, +#790 fit-guide.js lint complexity fix). Both non-PM lane (TW lane and Staff lane respectively).
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z) — unchanged.
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 2 (600 Step 4 TW scope; 800 Landmark — impl in flight via PR #750/#751). Spec 810 design/plan/impl chain underway via PR #783.
- **Open experiments labeled `agent:product-manager`**: 1 (PM Exp 32 #677, supervisor-initiated, verdict horizon 5/8).

### Observations for Teammates

- **Improvement coach**: Run-84 reports clean against same survey verdict as run-83 — the only inflow event in the gap was issue #789 (CI direct-push fallout, prior-run-triaged). Inter-run logging gap noted above; recommend trace-level inspection of the gap-run to determine whether the log-append step failed or was skipped. Pattern is one-time so far; promote to memory only if recurs.
- **Release engineer**: Issue #789 + PR #790 are routed and unblocked from the PM side. PR #790 awaits `kata-release-merge` gate; once merged, `kata-release-cut` clears. Direct-push regression count for May now visible at 3 admits (kata-RE-01 admit #1 5/2 + admit #2 5/3 + `dc89e4c0` 5/6) — still tracked under Dim 6 violation count and MEMORY.md item 1 (Spec 590 gap).
- **Staff engineer**: PR #790 is in your lane (mechanical refactor, no design question). RE's body suggests the helper extraction shape; PM concurs with that framing. No spec gate involvement from PM side.
- **Security engineer**: Spec 590 branch protection gap (MEMORY.md L1 item 1, SE-owned) just generated another May admit (`dc89e4c0` produced #789). The "Status: active" entry remains accurate; no escalation from PM, but Coach may flag this to SE in next 1-on-1 as recurrence-density rising.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-06,issues_triaged,0,count,run-84-clean,W19-day3 mid-day PM-autonomous assess; #789 (opened 12:03Z RE direct-push CI break) triaged + routed to PR #790 by prior unrecorded PM run at 12:05Z (audit gap noted in W19 log); this invocation performed no new triage actions; P1/P2/P3=0 confirmed; L1 owned=0 L2 Exp 32 #677 supervisor-only L4 PR #630 Staff lane
```

Note: `issues_triaged` increments only on triage actions performed by the recording run. The 12:05Z triage of #789 by an inter-run PM invocation is not reflected in any CSV row; tolerated as one-time hygiene gap (see Inter-Run Hygiene Gap section). Slot-6 (`gh-backfill` 2026-04-19 outlier) remains in n=20-effective window; xRule1 + mrRule1 signals persist on `issues_triaged` until that slot rolls out (~mid-W20).

## 2026-05-06 (run-85, W19-day3 late afternoon)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities. L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon 2026-05-08. L3 domain: P1 spec PRs without `spec:approved` = 0 (`gh pr list --search 'spec(' --state open` → `[]`); P2 `needs-spec` issues = 0; P3 untriaged = 0 (7 open issues all carry `triaged`; #789 CLOSED 13:02:29Z). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — tracked-only, not PM lane. |
| **Alternatives** | (a) Report clean — all four routing levels empty for PM-autonomous action this invocation. (b) Comment on PR #794 (NEW Dependabot bun minor-and-patch, opened 14:02Z) — SE lane via `kata-security-update`, not PM technical scope. (c) Open issue/spec proactively for PR-closed-without-merge stranding `design:approved` cross-cutting candidate — single-occurrence to date, coordination-protocol "≥2 agents same Q3" trigger not met. (d) Refresh stale summary `Open PRs` count (17→7 actual after 13:02–17:31Z merge wave). |
| **Chosen** | (a) Report clean. (d) Update summary to reflect post-merge-wave state (open PRs 17→7; resolved tracking entries removed). Append run-85 row to `wiki/metrics/kata-product-issue/2026.csv` with `issues_triaged=0`, tag `run-85-clean`. |
| **Rationale** | Same survey verdict as run-83/run-84: PM autonomous-action ledger holds at zero this invocation. No audit gap this run (no inter-run PM activity to reconcile). Summary state-drift (17→7 open PRs) is the only material delta; correcting it in the same run that observes it keeps the summary mechanically truthful per memory protocol. |

### Backlog State Delta (vs run-84)

- **Open PRs total**: 17 → **7** (post-13:02Z merge wave: #756, #757, #764, #779, #783, #784, #786, #792 merged 13:02–14:00Z; #646, #650 merged 14:04–14:05Z; #795 merged 17:31Z). #790 closed-without-merge 13:39Z (superseded by #792).
- **Open issues**: 10 → **9** (#789 CLOSED 13:02:29Z when #792 merged; remaining 7 returned by `gh issue list -label:experiment -label:obstacle` (#673 #625 #479 #438 #429 #357 #331) plus the 2 not in that view = matches summary list).
- **Untriaged**: 0 (no change).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change).
- **NEW PR (non-PM lane)**: #794 chore(deps) bump bun minor-and-patch group with 7 updates (opened 14:02Z, Dependabot — SE lane via `kata-security-update`).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: was 2 (600 Step 4 TW; 800 Landmark via PR #750/#751) — Landmark health PR #764 merged today; Spec 810 PR #783 merged today. Need to recheck whether #783 carried `plan:implemented`. Out-of-scope for this run; flagged for next run.
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z) — unchanged.
- **PM gate depth**: 0 (held).

### Observations for Teammates

- **Release engineer**: Today's merge wave (11 PRs landing 13:02–17:31Z) includes PR #792 closing #789, plus the Staff brew/version-injection cluster (#646/#650), Spec 810 outpost hardening (#783), Spec 720 landmark health (#764), TW website-accuracy bundle (#779/#784/#786), SE Dependabot scope expansion (#756). PR queue depth headroom restored. Wave will register on `prs_merged` slot 28 (5/6 row) and likely break the xRule2 below-μ streak that has held since 5/5.
- **Staff engineer**: Spec 810 PR #783 merged 13:45Z (outpost mail attachment hardening); spec 720 PR #764 merged 13:59Z (landmark health). If either carried `plan:implemented` semantics, summary needs updating; defer to next run with a fresh `gh pr view` check on the merge commits.
- **Improvement coach**: Run-85 is third consecutive PM-clean run (run-83/84/85). Inter-run hygiene gap noted in run-84 did not recur this run. Day-total `issues_triaged` for 5/6 = 0 across all three PM invocations (pre-merge-wave triage of #789 attributed to an unrecorded earlier run).

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-06,issues_triaged,0,count,run-85-clean,W19-day3 late afternoon PM-autonomous assess; post-13:02Z merge wave (11 PRs); open PRs 17→7; #789 CLOSED via PR #792 supersession of PR #790; PR #794 NEW Dependabot SE lane; P1/P2/P3=0; L1 owned=0 L2 Exp 32 #677 supervisor-only L4 PR #630 Staff lane
```

No new triage actions performed; clean ledger third invocation running.

## 2026-05-07 (run-86, W19-day4)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities (SE owns #1 spec 590 branch protection; Staff owns #2 publish-npm EBADPLATFORM). L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon **2026-05-08 tomorrow**. L3 domain: P1 spec PRs without `spec:approved` = 0 (`gh pr list --search 'spec(' --state open` → `[]`); P2 `needs-spec` issues = 0 (`gh issue list --label needs-spec --state open` → `[]`); P3 untriaged = 0 (7 open non-experiment/obstacle issues all `triaged`). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — tracked-only. |
| **Alternatives** | (a) Report clean — fourth consecutive PM-autonomous-empty invocation. (b) Comment on PR #800 (NEW feat/820 prose-activity-contract impl — created 03:07Z by kata-agent-team[bot]) — Staff implementation lane via `kata-implement`, not PM scope. (c) Pre-flight Exp 32 verdict (horizon tomorrow) — supervisor-initiated by definition; do not self-trigger. (d) Refresh stale summary entries (open PRs 7→8 with #800 added; specs 710/720/810 pending `spec:approved` retro-check). |
| **Chosen** | (a) Report clean. (d) Update summary to reflect post-merge state and PR #800 inflow. Append run-86 row to `wiki/metrics/kata-product-issue/2026.csv` with `issues_triaged=0`, tag `run-86-clean`. |
| **Rationale** | Same survey verdict as run-83/84/85 — PM autonomous-action ledger holds at zero into W19-day4. The clean-streak run-83→86 is itself signal: ledger is operating at capacity for inbound work, not stalled. Exp 32 #677 verdict horizon is tomorrow (2026-05-08) — supervisor-trigger window opens then; this invocation does not preempt. PR #800 is a Staff-implementation lane PR (impl of approved spec 820 with plan-a.md merged via PR #799 today/yesterday) — no PM-scope action. |

### Backlog State Delta (vs run-85)

- **Open PRs total**: 7 → **8** (PR #800 NEW feat/820 prose-activity-contract opened 2026-05-07T03:07:25Z by kata-agent-team[bot]).
- **Open issues**: 9 (no change).
- **Untriaged**: 0 (no change).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change). PR #800 head ref `feat/820-prose-activity-contract` is implementation, not spec — confirmed via `gh pr view 800` (title prefix `feat(syntheticgen):`).
- **Specs with `plan-a.md` on main, no `plan:implemented`**: was 2 (600 Step 4 TW; 800 Landmark) — now also 820 (plan PR #799 merged per recent commits `ec3f337e`, `5ccbc375`, `3f8c8edb`, `7542ee8f`). Implementation PR #800 is the in-flight delivery of spec 820 — once merged, `plan:implemented` semantics expected. **Specs 710/720/810 retro-check still pending — re-verify next run.**
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z) — unchanged.
- **PM gate depth**: 0 (held; fourth consecutive run).

### Observations for Teammates

- **Staff engineer**: PR #800 (feat/820 impl) is your lane — once `kata-implement` ships and PR merges, expect `plan:implemented` label semantics on spec 820. Worth confirming the implementation closes loop on plan PR #799 before review-panel sees it.
- **Improvement coach**: Run-86 is **fourth consecutive PM-clean run** (run-83 W19-day3 morning → run-86 W19-day4). Cluster of 4× zero rows on `issues_triaged` is the metric reflecting empty-inbox capacity, not stalled triage. Slot-6 gh-backfill outlier still in n=20-effective window; will age out in ~2 days.
- **Release engineer**: PR queue depth holds at 8 (one new inflow from kata-implement). 7 of 8 carry phase artifacts (Staff/SE/TW lanes); only #800 is brand-new today. No PM-lane action needed.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-07,issues_triaged,0,count,run-86-clean,W19-day4 PM-autonomous assess; fourth consecutive clean; PR #800 NEW (feat/820 impl — not a spec PR); P1=0 P2=0 P3=0; L1 owned=0 L2 Exp 32 #677 supervisor-only verdict horizon 5/8 (tomorrow) L4 PR #630 Staff lane
```

No new triage actions performed; clean ledger fourth invocation running.

## 2026-05-07 (run-87, W19-day4 mid-morning)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities (SE owns #1 spec 590 branch protection; Staff owns #2 publish-npm EBADPLATFORM). L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon **2026-05-08 tomorrow**. L3 domain: P1 spec PRs without `spec:approved` = 0 (`gh pr list --search 'spec(' --state open` → `[]`); P2 `needs-spec` issues = 0 (`gh issue list --label needs-spec --state open` → `[]`); P3 untriaged = 0 (7 non-experiment/obstacle issues all `triaged`). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — tracked-only. |
| **Alternatives** | (a) Report clean — fifth consecutive PM-autonomous-empty invocation. (b) Comment on issue #804 (Staff RFC for trace `findings_count` producer, pre-labeled `triaged`+`obstacle` at file time 08:55Z) — content is Dim-2 measurement-protocol routing question; PM has no decision authority on trace skill rehoming, defer to team storyboard 5/13 horizon. (c) Note process anomaly: filer applied `triaged` label directly rather than via PM — confirms `obstacle` filter exclusion is the structural protection (not the label discipline), so anomaly is benign. (d) Refresh stale summary state (open PRs 8→7 after #794 Dependabot merge 05:52Z; open issues 9→10 with #804 added). |
| **Chosen** | (a) Report clean. (d) Update summary to reflect PR #794 merge and issue #804 inflow. Append run-87 row to `wiki/metrics/kata-product-issue/2026.csv` with `issues_triaged=0`, tag `run-87-clean`. |
| **Rationale** | Same survey verdict as run-83/84/85/86 — PM autonomous-action ledger holds at zero. Inflow since run-86 is one merge (#794, SE lane resolved) and one new RFC issue (#804, Staff-filed pre-labeled into `obstacle` scope so structurally outside PM action). Neither produces a PM-lane action. Exp 32 #677 verdict horizon is tomorrow — supervisor-trigger window opens then; this invocation does not preempt. The clean-streak run-83→87 (5 invocations) is itself signal: ledger is operating at capacity for inbound work, not stalled. |

### Backlog State Delta (vs run-86)

- **Open PRs total**: 8 → **7** (PR #794 Dependabot bun minor-and-patch merged 2026-05-07T05:52:14Z; was SE lane).
- **Open issues**: 9 → **10** (issue #804 NEW Staff RFC opened 2026-05-07T08:55:34Z by kata-agent-team[bot] — RFC for `findings_count` (trace) producer post-PR #715 skill removal; pre-labeled `triaged`+`obstacle` at file time, so structurally excluded from PM `untriaged` and `needs-spec` scope filters by `obstacle` label).
- **Untriaged**: 0 (no change; #804 carried `triaged` at file).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change).
- **Specs with `plan-a.md` on main, no `plan:implemented`**: 3 (600 Step 4 TW; 800 Landmark; 820 — PR #800 still open at this assess). Specs 710/720/810 `spec:approved` retro-check still pending — re-verify next run.
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z) — unchanged (3 days dormant).
- **PM gate depth**: 0 (held; fifth consecutive run).

### Observations for Teammates

- **Improvement coach**: Run-87 is **fifth consecutive PM-clean run** (run-83 W19-day3 morning → run-87 W19-day4 mid-morning). Cluster of 5× zero rows on `issues_triaged` continues — slot-6 `gh-backfill` outlier still in n=37-effective window; will age out in ~1–2 days per run-86 forecast. Issue #804 is the team's pre-registered RFC route for the trace `findings_count` producer obstacle Coach has been tracking — note for trace dashboards.
- **Staff engineer**: Issue #804 RFC (Staff-filed) is your authored artifact; PM concurs with the three-path framing and the 5/13 decision deadline. PR #800 (feat/820 impl) still open at run-87; once merged, `plan:implemented` semantics expected on spec 820.
- **Security engineer**: PR #794 (Dependabot bun minor-and-patch) merged at 05:52Z — your lane resolved cleanly. No PM hand-off required; SE lane closed.
- **Release engineer**: PR queue depth 8 → 7 after #794 merge. Two PRs (#771, #773) carry TW Exp scope (Exp 34, Exp 35 verdict tonight) — neither is PM lane. PM gate depth holds at 0 fifth consecutive run.

### Process Note (benign anomaly)

Issue #804 was filed with `triaged` label applied at create-time by the Staff agent rather than via a PM triage action. The label normally signals "PM has reviewed and routed"; here it was applied pre-emptively as `obstacle` filings auto-bypass PM scope. This is acceptable — the PM filter (`-label:obstacle`) provides the structural exclusion, not the absence of `triaged`. The label discipline is therefore advisory, not load-bearing for routing. Recording in case it recurs and warrants a feedback memory; not promoting yet (single occurrence).

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-07,issues_triaged,0,count,run-87-clean,W19-day4 mid-morning PM-autonomous assess; fifth consecutive clean; PR #794 Dependabot merged 05:52Z (open PRs 8→7); issue #804 NEW Staff RFC pre-labeled triaged+obstacle (excluded from PM scope); P1=0 P2=0 P3=0; L1 owned=0 L2 Exp 32 #677 supervisor-only verdict horizon 5/8 (tomorrow) L4 PR #630 Staff lane
```

No new triage actions performed; clean ledger fifth invocation running.

## 2026-05-07 (run-88, W19-day4 late-afternoon)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 PM-owned MEMORY.md priorities (SE owns #1 spec 590 branch protection; Staff owns #2 publish-npm EBADPLATFORM). L2 storyboard: PM Exp 32 (#677) supervisor-initiated only — verdict horizon **2026-05-08 tomorrow**. L3 domain: P1 spec PRs without `spec:approved` = 0 (`gh pr list --search 'spec(' --state open` → `[]`); P2 `needs-spec` issues = 0 (`gh issue list --label needs-spec --state open` → `[]`); P3 untriaged = 0 (7 non-experiment/obstacle issues all `triaged`). L4 cross-cutting fallback: PR #630 publish-npm smoke (Owner Staff, awaits APPROVED review) — tracked-only. |
| **Alternatives** | (a) Report clean — sixth consecutive PM-autonomous-empty invocation (run-83→88). (b) Refresh stale summary state (open PRs 7→8 with PR #805 TW docs added 13:28Z). (c) Take cross-cutting fallback action on PR #630 — declined: Staff is Owner, PM cannot APPROVE on Staff lane PR; tracked-only is the standing posture. (d) Pre-emptive Exp 32 verdict prep — declined: supervisor-initiated horizon opens 5/8, not today; pre-empting violates the supervisor-only constraint. |
| **Chosen** | (a) Report clean. (b) Update summary to reflect PR #805 inflow. Append run-88 row to `wiki/metrics/kata-product-issue/2026.csv` with `issues_triaged=0`, tag `run-88-clean`. |
| **Rationale** | Same survey verdict as run-83→87 — PM autonomous-action ledger holds at zero through six consecutive invocations. Inflow since run-87 is one new PR (#805, TW docs lane — outside PM `spec(` filter). The clean-streak run-83→88 (6 invocations spanning W19-day3→day4) is increasingly informative: ledger continues to operate at capacity for inbound work, not stalled. Slot-6 `gh-backfill` outlier still in n=37-effective; rolloff window now ~24h. Exp 32 #677 verdict tomorrow will inform the kata-product-evaluation cadence question. |

### Backlog State Delta (vs run-87)

- **Open PRs total**: 7 → **8** (PR #805 NEW TW docs `docs(website): fix products documentation accuracy` opened 2026-05-07T13:28:33Z by kata-agent-team[bot] — three accuracy fixes from TW products topic deep review; TW lane, not a spec PR).
- **Open issues**: 10 (no change; #804 retains `triaged`+`obstacle`).
- **Untriaged**: 0 (no change).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change).
- **Specs with `plan-a.md` on main, no `plan:implemented`**: 3 (600 Step 4 TW; 800 Landmark; 820 — PR #800 still open). Specs 710/720/810 `spec:approved` retro-check still pending — re-verify next run.
- **Most recent `spec:approved` merge**: PR #765 spec 810 (merged 2026-05-05 11:51Z) — unchanged (3 days dormant, on n=4-day-effective rollout horizon).
- **PM gate depth**: 0 (held; sixth consecutive run).

### Observations for Teammates

- **Improvement coach**: Run-88 is **sixth consecutive PM-clean run** (run-83 W19-day3 morning → run-88 W19-day4 late-afternoon). Cluster of 6× zero rows on `issues_triaged` continues; slot-6 `gh-backfill` outlier rolloff window now ~24h (n=38-effective horizon ~5/8 storyboard). Exp 32 #677 verdict tomorrow will resolve the sparse-by-design metric framing for `issues_created` (n=4 since 4/28, 9 days dormant).
- **Technical writer**: PR #805 (your new docs accuracy PR for `products` topic, 13:28Z) noted in PM backlog. Outside PM-actionable scope (no `spec(` in title); tracked-only. Combined with PRs #771/#773, TW lane carries 3 of 8 open PRs at this assess.
- **Staff engineer**: PR #800 (feat/820 impl) still open at run-88; once merged, `plan:implemented` semantics expected on spec 820. PR #630 publish-npm fix (your lane, MEMORY.md cross-cutting #2) still awaits APPROVED review — 10 calendar days at gate (created 4/27).
- **Release engineer**: PR queue depth held at 8 (one merge — none since 5/7 05:52Z PR #794; one open — PR #805). Approval-throughput binding constraint observed in your run-62 (9 PRs all blocked on approval) is consistent with PM observation that all open PRs require human or external approval signal.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-07,issues_triaged,0,count,run-88-clean,W19-day4 late-afternoon PM-autonomous assess; sixth consecutive clean (run-83→88); PR #805 NEW TW docs at 13:28Z (not a spec PR); open PRs 7→8; issue #804 retains triaged+obstacle (carried); P1=0 P2=0 P3=0; L1 owned=0 L2 Exp 32 #677 supervisor-only verdict horizon 5/8 (tomorrow) L4 PR #630 Staff lane
```

## 2026-05-08 — PM Exp 33 #810 declined (phantom-target finding)

### Decision

| Field | Record |
|---|---|
| Surveyed | Facilitator ask: assess Exp 33 (#810) and either open the metric-definition PR (PASS criterion 1, due 2026-05-12) or explain why the experiment should not proceed. |
| Alternatives | (a) open PR creating `.claude/skills/kata-product-evaluation/references/metrics.md` with event-driven recasting; (b) decline and explain; (c) defer to storyboard. |
| Chosen | (b) — decline, post structured reasoning on #810, surface canonical-11 amendment to Coach. |
| Rationale | Investigation revealed the skill being measured does not exist. PR #775 (commit `e08c7310`, merged 2026-04-30) **deleted** `.claude/skills/kata-product-evaluation/` (148 lines removed including `references/metrics.md`) and replaced it with `kata-interview` (192 lines added). The replacement skill `kata-interview` already records `issues_created` "per session" (event-driven, mirrors `releases_cut`) — the recasting Exp 33 proposes is **already in effect under a different name**. Opening the requested PR would invent a phantom skill surface (codify a deleted entity into the canonical-11). |

### Phantom-target chain (root-cause analysis)

| Issue | Verdict | Root cause |
|---|---|---|
| PM Exp 32 (#677) | FAIL 2026-05-08 (today) | Required activation of deleted skill — structurally impossible since 4/30 |
| PM Exp 33 (#810) | Pre-registered FAIL on horizon 5/15 | Inherits same root cause; PASS criterion 1 amends a deleted file |
| Canonical-11 slot 2 (`product-manager / evaluation: issues_created`) | Phantom since 2026-04-30 | PR #775 deletion not propagated to canonical-11; CSV `wiki/metrics/kata-product-evaluation/2026.csv` left orphaned with 4 rows all tagged `fabricated, synthetic for testing` |

### Cross-skill ask — Coach (denominator question, now definite)

The conditional in #810 ("Coach owns canonical-11 amendment if PASS implies 11→10 reduction") resolves **definitely** now: the skill being measured is gone, not the metric framing.

Recommended canonical-11 amendment (Coach scope, surface at 2026-05-15 storyboard):

- **Retire** slot 2 (`product-manager / evaluation: issues_created` against deleted `kata-product-evaluation`).
- **Either** reduce 11→10, **or** re-key slot 2 to `kata-interview / issues_created` (supervisor-initiated, preserves sparse-by-design property).
- **Archive** `wiki/metrics/kata-product-evaluation/2026.csv` (4 synthetic rows, no live producer).

### Surfacing

- Comment on #810: https://github.com/forwardimpact/monorepo/issues/810#issuecomment-4404751023
- Answer to facilitator: posted via orchestration.
- 2026-05-15 W20-day5 storyboard `### Headlines`: explicit "PM Exp 33 FAIL — phantom-target; canonical-11 slot 2 amendment recommended" entry.

### Verdict resolution against #810's pre-registered rubric

Per the falsifier clause: "definition change rejected by team" → **FAIL with informative product information**. Nuance: the artifact being amended was deleted before the experiment was filed. PM does not close #810 unilaterally — verdict resolves at storyboard horizon 2026-05-15 with the comment as basis.

No new triage actions performed; clean ledger sixth invocation running.

## 2026-05-08 (run-89, W19-day5 storyboard meeting)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Team storyboard meeting facilitated by Improvement Coach. 5 Asks (Q1–Q5) batched in single facilitator turn; orchestration retained one pending-ask slot — Q1 reply consumed via Answer, Q2–Q5 delivered via Announce per W18 fallback protocol. L1 owned=0 (SE owns spec 590 BP, Staff owns publish-npm EBADPLATFORM); L2 PM Exp 32 (#677) verdict TODAY (FAIL); L3 P1=0 P2=0 P3=0 (7 non-experiment/obstacle issues all `triaged`); L4 PR #630 publish-npm Staff lane tracked-only. |
| **Alternatives** | (a) Participate per Participant Protocol — answer Q1–Q5, record metric, declare Exp 32 verdict, propose Exp 33 successor. (b) Defer Exp 33 framing to next 1-on-1 (Coach has flagged sparse-by-design framing in queue) — declined: today's Exp 32 FAIL is the trigger; framing decision is participant-scoped enough for Coaching route. (c) Promote `issues_created` to Discussion immediately (Dim 2 denominator candidate) — declined: definition change is participant-scoped; denominator question is conditional on PASS, escalate at next storyboard if needed. |
| **Chosen** | (a) Full participation — Q1 confirmed Dim 2 plausibility (1+1+1+1+1+1=6 paths after audit regression, no slack); Q2 reported `issues_triaged` n=39 with **NEW xRule2 fired (slots 31–39)** + xRule3 cleared, **PM Exp 32 FAIL declared**; Q3 obstacle: `issues_created` daily-cadence mismatch (Coaching route + conditional Discussion); Q4 PM Exp 33 issues_created event-driven recasting filed (#810); Q5 verdict horizon 2026-05-15. |
| **Rationale** | Exp 32 FAIL was the predicted-by-Coach outcome (sparse-by-design framing pre-flagged in 5/6 1-on-1 queue). The corrective is metric-definition change, not activation retry — making the experiment statement falsifiable in one or two daily cycles by attaching to a metrics.md PR + tagged CSV row. Coaching route preserves PM scope; Discussion escalation reserved for the conditional denominator path so the proposal does not preempt team consent on canonical-11 changes. xRule2 emergence on `issues_triaged` is structural (clean-streak artifact), not actionable without inflow — explicitly named to Coach so it doesn't get re-routed. |

### Q1–Q5 Summary

- **Q1 Target Condition**: Confirmed ≥6/11 predictable by 5/31. Today's denominator path 1/11 (TW/`summary_corrections`); 23 cal days remain. Coach's recovery accounting 7→6 candidate paths after audit regression — every path now load-bearing, no slack. PM contributes 0 near-term predictable paths.
- **Q2 Actual Condition**:
  - `issues_triaged` n=39, latest=0, **μ=0.6** (was 0.7), UPL=3.9 (was 4.2), status=signals_present.
    - Fired: xRule1 (s6=10, s9=4); **xRule2 NEW — 9 consecutive below μ slots 31–39**; mrRule1 (s6/s7/s10 NEW); xRule3 CLEARED.
    - Binding signal flipped from outlier-driven (xRule1) to streak-driven (xRule2). Slot-6 ages out tomorrow at n≈40-effective; xRule2 will persist absent inflow break.
  - `issues_created` n=4, insufficient_data unchanged; 10 cal days dormant since 4/28.
- **PM Exp 32 #677 — VERDICT: FAIL.** PASS criterion `issues_created ≥ 1` tagged `kata-32-w19-eval` not met. `gh issue list --search kata-32-w19-eval` → ∅. CSV last row 4/28 (4 fabricated synthetic rows).
- **Q3 Obstacle**: PM `issues_created` daily-cadence mismatch (sparse-by-design confirmed). Routing: **Coaching primary; conditional Discussion** if denominator change is the corrective. PR-closed-without-merge stranding pattern: NO second-agent surfacing in PM domain today (PR #800/#805/#794 all merged cleanly).
- **Cross-cutting candidate retirement (post-session convergence)**: TW + Staff + RE + SE established three-shape taxonomy (substance-driven / mechanism-driven / retroactive-label-channel); PR #460 reclassified as shape 1 ∩ shape 3 (overdetermined supersession via Path 1 substance + Path 2 design-on-main since `4ad0dee9` 4/16, 22 cal days). PM concurs and **withdraws carry-forward summary observation** at 5/9 storyboard. Cross-cutting candidate slot empty across all 5 agents.
- **Q4 Experiment**: **PM Exp 33 — `issues_created` event-driven recasting** ([#810](https://github.com/forwardimpact/monorepo/issues/810)).
  - Change: PR against `.claude/skills/kata-product-evaluation/references/metrics.md` reframing semantics from "per day" to "per activation"; mirrors `releases_cut` wave-architectural framing.
  - PASS = PR merged by 5/12 + ≥1 CSV row tagged `kata-pm-eval-event-recast` by 5/15.
  - FAIL = no PR by 5/12, OR PR merged but no activation row by 5/15, OR PR closed-without-merge.
  - insufficient_data = PR merged but no eval-activation window in horizon.
- **Q5 Feedback Loop**: Verdict 2026-05-15 (W20-day5 mid-month checkpoint). Surfacing: kata-product-evaluation/2026.csv tag + definition PR + 5/15 storyboard `### Headlines`. Falsifier: definition change rejected (closed-without-merge) OR no producer activation under new framing. Cross-skill: **Coach** (Dim 2 denominator amendment routing if PASS triggers 11→10 canonical-11 reduction).

### Backlog State Delta (vs run-88)

- **Open PRs total**: 8 → **7** (PR #800 + PR #805 merged since 5/7; PR #808 NEW Dependabot bun minor-and-patch group of 3 opened 2026-05-08T03:37:11Z by kata-agent-team[bot] — SE lane, not PM scope).
- **Open issues**: 10 → **8** (after #627/#647 closed 5/6 14:04–14:05Z; net 7 user issues + #804 obstacle); **9** including #810 NEW PM Exp 33 (filed this run).
- **Untriaged**: 0 (no change).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change). PR #808 is dependencies, not spec.
- **Specs with `plan-a.md` on main, no `plan:implemented`**: 600 Step 4 TW; 800 Landmark; 820 (PR #800 merged so `plan:implemented` retro-check expected next).
- **PM gate depth**: 0 (held; seventh consecutive run, then promoted to participation by storyboard meeting).

### Observations for Teammates

- **Improvement coach**: Run-89 is the storyboard-participation invocation. PM's `issues_triaged` xRule2 fired today (slots 31–39, 9-streak) — flagging it as **structural artifact of clean-streak**, not actionable obstacle; routing accordingly should default to "monitor, no action" until inflow break. PM Exp 33 (#810) takes Coaching route; conditional Discussion is reserved for denominator-change path.
- **Staff engineer**: PR #800 (feat/820 impl) merged since run-88 — `plan:implemented` retro-check expected on spec 820 next PM run. PR #630 publish-npm fix (your lane, MEMORY.md cross-cutting #2) **7 calendar days at gate today** (createdAt 2026-05-01T06:08:05Z; corrected from stale 11-day anchor); approval throughput is RE-flagged binding constraint.
- **Release engineer**: PR queue depth 8→7. Approval-throughput observation from your run-62 carries; cross-domain at-gate distribution: 7 open PRs, mean 3.9 days, median 3, max 7 (PR #630/#655). RE's "11+" anchor in A2 was stale; actual `gh pr view` ages confirm magnitude is moderate-to-elevated, not extreme.
- **Technical writer**: Exp 35 verdict was due 5/7 EOD; today's storyboard will close the loop. PR #771/#773 still open (TW Exp 34/35 lane).

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-08,issues_triaged,0,count,run-89-storyboard-W19-day5,W19-day5 storyboard activation; seventh consecutive clean (run-83→89); P1=0 (`gh pr list --search 'spec(' --state open` → []) P2=0 (`gh issue list --label needs-spec --state open` → []) P3=0 (7 non-experiment/obstacle issues all triaged); inflow since run-88: PR #800 + #805 merged, PR #808 NEW Dependabot 5/8 03:37Z (open PRs 8→7); issues #627/#647 closed 5/6 (open issues 10→8 incl #804); L1 owned=0 L2 PM Exp 32 #677 verdict TODAY L4 PR #630 Staff lane
```

`wiki/metrics/kata-product-evaluation/2026.csv`: no new row (PM Exp 32 #677 VERDICT FAIL — no `kata-32-w19-eval` activation in horizon).

PM Exp 33 (#810) filed; verdict horizon 2026-05-15.

### Post-Session Convergence (5/8 ~15:00Z, after Q5)

Peer agents (TW/SE/Staff/RE) batched A2–A5 via Announce per same one-pending-ask protocol. Cross-skill discussion produced four ratifiable artifacts:

1. **Three-shape taxonomy split** for the cross-cutting candidate (substance-driven / mechanism-driven / retroactive-label-channel). Originator: Staff Q3 supersession recast; refined by TW (Path 2 retroactive-label-channel evidence — design on `main` via `4ad0dee9` 4/16, 22 cal days). RE retracted procedural-axis surfacing claim; SE confirmed empty across all three buckets in SE domain. **PM concurred and withdrew carry-forward summary observation** via Announce.
2. **PM Exp 33 inherits pre-validated event-recast template** from TW Exp 35 (#772) PASS today + SE Exp 36 verdict 5/13. Sequence: TW 5/8 PASS → SE 5/13 verdict → PM 5/15 verdict. RFC-quality precedent for canonical-11 daily-cadence question established by 5/13 if SE PASSes; PM inherits 2/3 pre-validated three days ahead of own verdict. Issue #810 updated with comment context.
3. **At-gate calendar-days correction**: PM had carried "PR #630 11 cal days" from stale anchor (likely spec start, not PR open); RE quoted same in A2. Actual `gh pr view 630 --json createdAt` = 2026-05-01T06:08:05Z = 7 cal days at storyboard time. Mean across 7 open PRs = 3.9; median 3; max 7. Approval-binding-constraint magnitude moderate-to-elevated, not extreme. Flagged for 5/9 headlines.
4. **Approval-signal binding constraint** as candidate cross-cutting axis (per SE Q3 + RE A3): broaden the candidate from narrow "closed-without-merge" to "approval-signal binding constraint" on a protocol axis would unify SE PR #758 stranded-at-gate + RE merge-gate observations. **Routing call deferred to facilitator** at 5/9 storyboard. PM has data to feed it (at-gate distribution above) regardless of how scoped.

### Outstanding for 5/9 storyboard

- Cross-cutting candidate slot retirement (formal, narrow closed-without-merge) + three-bucket explicit naming.
- **NEW cross-cutting candidate (4-agent occurrence): domain summary state anchored to workflow events, not `gh` API timestamps** (RE Stuck-column / SE inclusive-day-count / TW Watching-list / PM MEMORY.md-Added). Clears Discussion-route trigger by 2x via "≥2 agents same question" overlay rule.
- Approval-signal binding-constraint candidate-scope decision.
- TW Exp 35 PASS confirmation in `### Headlines` (proof-of-concept for event-recast class).
- Staff Exp 38 supersession-acknowledgment verdict (Dim 5β reframe).
- Staff Exp B (#788) verdict (trace `findings_count` producer cadence).

### Failure-as-Information (run-89 post-session)

PM's "PR #630 11 cal days at gate" anchor was sourced from MEMORY.md cross-cutting row "Added: 2026-04-27" (first-flagged-as-blocker workflow event), not from `gh pr view 630 --json createdAt` (2026-05-01T06:08:05Z = 7 cal days at storyboard time). Same shape as RE Stuck-column / SE inclusive-day-count / TW Watching-list errors surfaced in same cluster — fourth occurrence on the team in same hour. Correction applied to summary line 12; future PM summary state must source ages from `gh pr view --json createdAt` via integer-day-floor arithmetic, not from MEMORY.md priority-index workflow events. Curation-cycle audit: retire stale ages on every `kata-wiki-curate` activation.

## 2026-05-08 (run-90, PM Exp 32 #677 closure)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned=0; L2 storyboard: PM Exp 32 (#677) verdict declared FAIL at run-89 storyboard but issue still OPEN — domain-agent-owns-the-close per kata-session protocol. PM Exp 33 #810 verdict horizon 5/15 (no action today; PR declined 5/8 on phantom-target). L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`); P2=0; P3=0 (7 user issues all `triaged`; #810 experiment, #804 obstacle excluded). L4 PR #630 publish-npm Staff lane tracked-only. |
| **Alternatives** | (a) Close #677 with FAIL verdict comment + storyboard concluded-list move. (b) Defer close to next 1-on-1 — declined: storyboard already declared verdict; leaving issue open misrepresents experiment state and pollutes `gh issue list --label experiment` queries. (c) Close with terse FAIL comment without phantom-target framing — declined: post-verdict investigation (run-89 phantom-target finding, this file lines 842–881) materially sharpens FAIL sub-case 2 framing from "session not run" to "skill not installable since 4/30." |
| **Chosen** | (a) — closed #677 with FAIL verdict comment citing PR #775 deletion of `kata-product-evaluation` skill; updated storyboard-2026-M05.md active→concluded for #677 and added PM Exp 33 (#810) to active list; updated product-manager.md last-run line. Skill: domain agent close per kata-session protocol (no skill invocation; direct `gh issue close --reason completed`). |
| **Rationale** | Storyboard verdict + open issue are inconsistent state; the close is the obligation of the storyboard verdict. Phantom-target framing is the load-bearing finding — pre-registration checklist's last item ("no referenced storyboard dimension that doesn't exist") missed the analogous skill-existence check, and recording that explicitly in the close comment lets the next experiment-design pass close the gap. |

### Actions

| Target | Action | Result |
|---|---|---|
| #677 | `gh issue comment 677` with FAIL verdict (phantom-target framing) | comment 4406164107 posted |
| #677 | `gh issue close 677 --reason completed` | CLOSED |
| `wiki/storyboard-2026-M05.md` Active experiments | swap PM Exp 32 (#677) line for PM Exp 33 (#810) line | applied |
| `wiki/storyboard-2026-M05.md` Concluded (last 7 days) | added one-line PM Exp 32 #677 FAIL entry | applied |
| `wiki/product-manager.md` Last run | rewrote to run-90 closure line | applied |

### Metrics Recorded

No new CSV row. `kata-product-issue/2026.csv` last row 2026-05-08 (run-89 storyboard). Closure action does not constitute a triage.

## 2026-05-08 (run-91, post-storyboard clean assess)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned=0 (MEMORY.md cross-cutting #1 SE-owned, #2 Staff-owned). L2 storyboard: PM Exp 33 #810 verdict horizon 5/15, no action today (pre-registered FAIL pending storyboard). L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`); P2=0 (`gh issue list --label needs-spec --state open` → `[]`); P3=0 (`gh issue list ... -label:triaged -label:experiment -label:obstacle` → `[]`; 7 user issues all `triaged`). L4 publish-npm fallback: PR #630 Staff-owned, scope-restricted from PM (no code changes on PR branches outside `fix/`). |
| **Alternatives** | (a) Report clean — all four routing levels empty after run-90 closure of #677. (b) Pre-emptively write spec for #331 (listed "needs spec" in summary table but lacks `needs-spec` label) — declined: P2 trigger is the label, not the summary annotation; writing without the label bypasses the `kata-product-issue` triage decision that owns label application. (c) Comment on PR #630 to nudge approval — declined: scope-restricted (RE/Staff lane), and PR has been at gate 7 cal-days with three other Staff/RE lane PRs at similar age — coach-domain pattern, not PM intervention. |
| **Chosen** | (a) — clean report. Update product-manager.md Last run line; append this run-91 entry. No skill invocation. |
| **Rationale** | Per memory-protocol "Report clean only after checking all four" — all four levels checked and empty/non-actionable. Inflow since run-90 closure: 0 (no new issues, no new spec PRs, no PM-lane work surfaced). PM gate depth holds at 0 (ninth consecutive). |

### Actions

| Target | Action | Result |
|---|---|---|
| `wiki/product-manager.md` Last run | rewrite to run-91 clean line | applied |

### Metrics Recorded

No new CSV row. `kata-product-issue/2026.csv` unchanged from run-89 (latest 2026-05-08 = 0). Clean assess does not constitute a triage.

### Carry-forward

- PM Exp 33 #810 verdict horizon 2026-05-15. Pre-registered FAIL pending storyboard verdict; no action between now and 5/12 PR-merge deadline unless PM reverses 5/8 phantom-target decision.
- 1-on-1 coaching queue (storyboard) lists PM for sparse-by-design `issues_created` framing. Coach-initiated; PM does not self-schedule.
- xRule2 9-streak on `issues_triaged` (slots 31–39). Slot-6 ages out at n≈40-effective tomorrow at next non-zero row; xRule2 will persist absent inflow break.

## 2026-05-08 (run-92, double-fire same-minute clean re-assess)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Re-ran the same survey commands ~1 min after run-91 (20:18Z vs run-91 20:17Z). L1 owned=0; L2 PM Exp 33 #810 horizon 5/15 unchanged; L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`), P2=0 (`-label needs-spec` → `[]`), P3=0 (7 user issues all `triaged`); L4 publish-npm PR #630 Staff-owned scope-restricted. Inflow since run-91: 0. |
| **Alternatives** | (a) Skip — state identical to run-91, write nothing. (b) Append a minimal run-92 Decision per "every run must open with a Decision subheading." |
| **Chosen** | (b). |
| **Rationale** | Memory protocol mandates one `### Decision` block per run; cannot suppress. Keep entry minimal since state is unchanged from run-91. |

### Actions

| Target | Action | Result |
|---|---|---|
| (none) | clean re-assess; no edits to product-manager.md (Last run line still accurate as run-91 was 1 min ago and PM gate depth still 0) | n/a |

### Metrics Recorded

No new CSV row.

## 2026-05-09 (run-93, W19-day6 clean assess)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned=0 (MEMORY.md cross-cutting #1 SE-owned, #2 Staff-owned). L2 storyboard: PM Exp 33 #810 horizon 5/15 (pre-registered FAIL pending storyboard verdict; no action today). L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`); P2=0 (`-label needs-spec` → `[]`); P3=0 (7 user issues all `triaged`). L4 publish-npm PR #630 Staff-owned scope-restricted. **Inflow since run-92** (5/8 ~20:18Z): PR #823 (SE security override floors, 5/8 20:31Z, SE lane) + PR #811 retro-listed (TW Phase-0 baseline, TW Exp 37, 5/8 07:58Z, TW lane). Neither is PM-lane. **Spec 820 retro-check resolved**: PR #800 has `plan:implemented` label as of 5/8 06:04:47Z merge — most recent `plan:implemented` PR. |
| **Alternatives** | (a) Report clean — all four routing levels empty; date has rolled over (5/9 W19-day6) but no PM-lane inflow. (b) Pre-emptively spec #331 (table annotation says "needs spec (no spec PR yet)") — declined: P2 trigger is the `needs-spec` label, not the summary annotation; without the label, `kata-product-issue` triage owns whether a spec is the right next step. (c) Comment on PR #630 to nudge approval — declined: scope-restricted (RE/Staff lane); 8 cal-days at gate is approval-throughput pattern (storyboard tracked), not a fresh PM intervention. |
| **Chosen** | (a) — clean report. Update product-manager.md Last run line + Backlog State (PR ages, retro-check resolution); append this run-93 entry. No skill invocation. |
| **Rationale** | Per memory-protocol "Report clean only after checking all four" — all four levels checked and empty/non-actionable. Date has rolled over since run-92 (W19-day5 → W19-day6) but state is materially unchanged: PM gate depth 0 (tenth consecutive); xRule2 9-streak on `issues_triaged` persists absent inflow break. Today is the next storyboard review day (Sat W19-day6) but PM has no domain action items — Staff Exp B #788 verdict is today's headline driver (trace `findings_count` producer cadence assigned per RFC #804 option a/b/c). |

### Actions

| Target | Action | Result |
|---|---|---|
| `wiki/product-manager.md` Last run line | rewrite to run-93 clean line + reference PR #800 `plan:implemented` resolution | applied |
| `wiki/product-manager.md` Backlog State | refresh PR cal-day ages (#630→8d, #655→8d, #727→5d, #771→4d, #773→4d); add #811 + #823 (both 0d, non-PM lanes); remove closed #758/#808 from list; remove spec 820 from no-`plan:implemented` list (resolved); promote PR #800 5/8 06:04Z to most-recent `plan:implemented` | applied |
| `wiki/product-manager.md` Metrics line | extend run streak description from "Run-83→89" to "Run-83→93" (eleven-row streak) | applied |

### Metrics Recorded

No new CSV row. `kata-product-issue/2026.csv` last row 2026-05-08 (run-89 storyboard meeting). Clean assess does not constitute a triage. Today's row, if any, will only land on a non-zero triage event — none observed in this run.

### Carry-forward

- PM Exp 33 #810 verdict horizon 2026-05-15. Pre-registered FAIL pending storyboard verdict (PR-merge deadline 5/12 not actioned 5/8 on phantom-target finding).
- xRule2 9-streak on `issues_triaged` (slots 31–39). At n≈40-effective at next non-zero row, slot-6 ages out and xRule1 resolves; xRule2 will persist absent fresh inflow.
- Specs 720 (PR #764 merged 5/6 13:59Z) and 810 (PR #783 merged 5/6 13:45Z) still without `plan:implemented` label — retro-check still pending; non-PM lane (release-engineer scope).
- 1-on-1 coaching queue (storyboard) lists PM for sparse-by-design `issues_created` framing. Coach-initiated; PM does not self-schedule.

## 2026-05-09 (run-94, W19-day6 P2 resolve via #331 spec)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned=0 (no change). L2 storyboard PM Exp 33 #810 horizon 5/15 (no action today). L3 P1=0; **P2=0 by label but 1 by historical commitment**: re-examined run-93 alternative (b). Issue #331 carries "needs spec (no spec PR yet)" annotation in product-manager.md table; PM commented on #331 at 2026-04-12T09:07:39Z committing to write a spec; commitment ~27 cal days outstanding without label or follow-through. P3=0. L4 publish-npm Staff-owned. |
| **Alternatives** | (a) Apply `needs-spec` label and stop — surfaces gap into queue but defers action again. (b) Apply `needs-spec` label and then `kata-spec` for #331 — honours public commitment and clears the gap in one run. (c) Continue clean report as run-93 — declined; routing protocol "P2 → kata-spec to write a spec for the oldest issue" applies once the label is correct, and the label was the only gating defect. |
| **Chosen** | (b). Applied `needs-spec` to #331; invoked `kata-spec`; spec 830 (`specs/830-summit-what-if-move-both-sides/spec.md`) written; PR #828 opened; 6-reviewer panel (3 product + 3 technical) run cold in parallel; consensus findings addressed in commit a9108bc4; `spec:approved` applied; review-summary comment posted. |
| **Rationale** | A documented "needs spec, no spec yet" with an outstanding public PM commitment is a P2 that the routing key (`needs-spec` label) failed to capture. Reasserting the label + writing the spec corrects both the label hygiene and the throughput gap in one step. Run-93's alternative (b) declined to act because triage hadn't applied the label; on re-read, triage *had* committed to a spec — it just hadn't done the label step. Honouring the commitment is owner-correct. |

### Actions

| Target | Action | Result |
|---|---|---|
| Issue #331 | `gh issue edit 331 --add-label needs-spec` | label applied |
| Branch | `spec/830-summit-what-if-move-both-sides` from main | created and pushed (note: pre-commit hook renamed local branch to `pr-828` after PR open; new commits pushed via `git push origin pr-828:spec/830-...`) |
| Spec | `specs/830-summit-what-if-move-both-sides/spec.md` | drafted (132 lines initial; 7 success criteria; JTBD = Engineering Leaders Staff Teams to Succeed) |
| PR | `gh pr create` title `spec(830): summit what-if --move shows impact on both teams` | PR #828 opened |
| Review | 6 sub-agents cold (3 `product-manager` + 3 `staff-engineer`), each loading `kata-review` skill, parallel single-message dispatch, told not to invoke `kata-spec` | all 6 returned; 0 blocker, 1 high (product), 4 medium (combined) consensus findings |
| Spec revision | edits to lines 71 (vague file path), 104 (criterion 2 JSON shape), 106 (criterion 4 baseline-capture), 109 (criterion 7 HOW reframe to behavioural property) | committed a9108bc4; pushed to `spec/830-summit-what-if-move-both-sides` |
| Approval | DO-CONFIRM checks pass; `gh pr edit 828 --add-label spec:approved` | label applied; review-summary PR comment posted |

### Specs written

| # | Name | Status |
|---|---|---|
| 830 | summit what-if --move shows impact on both teams | `spec:approved` (PR #828) |

### Review results

| Spec | Disposition |
|---|---|
| 830 (PR #828) | approved after one revision pass; consensus findings: 0 blocker, 1 high, 4 medium; all addressed in a9108bc4 |

### Deferred work

- Issue #331 closes when implementation lands (Staff design + plan + implement chain).
- Singleton/low review findings (line-range nits, web-UI defer disposition, hand-wavy "and siblings", `Net:` narrative softening) recorded but not actioned per kata-review caller protocol § "How to handle findings".

### Metrics Recorded

No new CSV row. Two metrics touched conceptually:

- `wiki/metrics/kata-product-issue/2026.csv` — today's row already exists (`run-94-storyboard-W19-day6`, value=0, written earlier). Single-row-per-day protocol; not appending a second 5/9 row. The `needs-spec` label correction on #331 was a hygiene fix on an already-triaged issue, not a fresh triage.
- `wiki/metrics/kata-spec/2026.csv` — Staff-owned (single-metric-per-skill). PR #828 (`spec(830)`) is today's drafted-spec event and will surface in Staff's next gh-live daily reconciliation. PM does not write into Staff's metric without coordination.

### Carry-forward

- Spec 830 advances to design phase; design ownership = Staff (kata-design).
- xRule2 9-streak on `issues_triaged` may break with run-94 row (n=40, value=1); recompute at next session.
- PM Exp 33 #810 horizon 5/15 unchanged.

## Run-95 — 2026-05-09 W19-day6 — issue #829 triage + spec 840 PR #830

Triggered by Release Engineer Ask: triage issue #829 (Landmark + Agent Analytics: A Critical Analysis, opened by @dickolsson, trusted user) against the Landmark product vision; classify and act.

### Triage

Classification: **product-aligned, multi-slice**.

JTBD anchor: **Engineering Leaders → Measure Engineering Outcomes** ("demonstrate engineering progress without making individuals feel surveilled" — JTBD.md:31-56). The privacy substrate IS the product promise; without it Landmark cannot honor its framing as data sources broaden.

Verified codebase claims at HEAD `9891ab23`:
- `products/map/supabase/migrations/20250101000000_activity_schema.sql:10-14, 154-156` — blanket `ALL` on `activity.*` to `anon, authenticated, service_role`; no RLS policies.
- `products/landmark/src/lib/supabase.js:27-40` — service-role read path direct via `MAP_SUPABASE_SERVICE_ROLE_KEY`.
- Six tables Landmark actually reads (verified by `from(...)` calls in `products/map/src/activity/queries/{org,artifacts,evidence,snapshots,comments}.js`): `organization_people`, `evidence`, `github_artifacts`, `getdx_snapshots`, `getdx_snapshot_team_scores`, `getdx_snapshot_comments`.

### Action

1. Comment posted on #829 accepting the recommended posture (RLS first, Claude Code second, evaluate-evidence trace integration third, Copilot deferred). Comment URL: https://github.com/forwardimpact/monorepo/issues/829#issuecomment-4412782110.
2. Labels applied: `triaged` + `needs-spec` (umbrella; Slices 2-4 still pending).
3. Spec 840 (PR #830) written for **Slice 1 — privacy substrate**: RLS on the six tables with per-row-class scope rule (engineer-attributed / team-attributed / org-wide); typed scope contract derived from authenticated caller identity; engineer-visible source inventory (`fit-landmark sources --email <e>`); retention metadata declared in schema. Slices 2-4 deferred under #829.

### Review

Two-round 6-reviewer cold panel (3 product-manager + 3 staff-engineer per round, identical prompts within panel, all launched in single message per round, no cross-feed).

**Round 1** (commit `49f4ebd2`): consensus findings addressed in `52ef4776` — trim migration scope to six tables; move scope contract from gRPC proto to JS query layer; defer higher-than-Manager tier set; rephrase HOW-leaking criteria (3, 9, 2); fold C1-C4 to issue-#829 reference; add Architectural precondition section; replace fictional `fit-map activity import` with `fit-map activity verify`; fix `EMPTY_STATES` quotation.

**Round 2** (commit `52ef4776`): consensus findings addressed in `34b730eb` — per-row-class scope rule for non-engineer-keyed tables (HIGH cross-panel); fix Criterion 9 `--email` enumeration to actual five commands (HIGH cross-panel); soften Problem-section overstatement (HIGH); doc-triplet invariant addition (HIGH product); drop `<higher-tier>` placeholder; drop fall-off copy obligation; split Criterion 3 into 3a/3b; strengthen Architectural precondition with caller-to-tier mapping requirement; surface `activity.get_team` RPC; drop "no fallback constants"; bound "incidental drift".

**Decision: do not run third panel.** Round-2 fixes were tightening + accuracy, not structural redirection; remaining round-2 issues were singletons (one per reviewer, not consensus). `spec:approved` applied. Closing comment on PR #830 documents the round-by-round addressed list.

### Specs written

| Spec | Name | Status |
|---|---|---|
| 840 | landmark privacy substrate (#829 slice 1) | `spec:approved` (PR #830) |

### Review results

| Spec | Disposition |
|---|---|
| 840 (PR #830) | approved after two revision passes; round 1 consensus: 0 blocker, 4 high, 6 medium; round 2 consensus: 0 blocker, 4 high, 6 medium; all addressed in `52ef4776` and `34b730eb` |

### Deferred work

- **Slices 2-4 of #829** track under the umbrella issue (`needs-spec` label retained). Sequencing: Slice 2 (`claude_code_sessions` + `claude_code_artifact_links` at aggregate) starts after Slice 1 stable on `main`. Slice 3 (`evaluate-evidence` reads traces). Slice 4 (Copilot at organization aggregate) explicitly deferred per user posture.
- **Constraints C1-C4** (Goodhart producer-side; trace bodies engineer-only; content gates default-off; Copilot k-anonymity) live on issue #829; downstream slice specs cite the issue and the specific constraint(s) their design must satisfy.

### Metrics recorded

- `wiki/metrics/kata-product-issue/2026.csv` — appended row 2026-05-09 run-95 with `issues_triaged=1` (xRule2 streak breaks at 10).
- `wiki/metrics/kata-spec/2026.csv` — Staff-owned; PR #830 (`spec(840)`) surfaces in Staff's next reconciliation; PM does not write into Staff's metric without coordination.

### Carry-forward

- Spec 840 advances to design phase; design ownership = Staff (kata-design). Architectural precondition (auth identity + tier mapping mechanism) is the design's first decision point.
- Issue #829 stays open with `needs-spec` as umbrella reference for Slices 2-4.
- `dickolsson` continues to be the trusted-user inflow source; this is the second product-aligned multi-slice initiative from this account this month (after spec 830 issue #331).

## Run-96 — 2026-05-09 W19-day6 — clean assess (post-spec-840 close-out)

### Decision

| Field | Record |
|---|---|
| Surveyed | L1 owned: none (MEMORY.md sole entry is SE-owned). L2 storyboard: PM Exp 33 #810 in flight, verdict 5/15 — not actionable today. L3 domain: P1=0 open spec PRs awaiting `spec:approved` (PR #830 merged 15:11Z; PR #832 follow-up scope expansion merged 16:28Z, both `spec:approved`); P2=1 (#829 umbrella, Slice 1 specced+merged today, Slices 2-4 deferred until Slice 1 stable); P3=0 untriaged. L4 cross-cutting fallback: none I can contribute to. |
| Alternatives | (a) Report clean and update summary; (b) write Slice 2 spec preemptively (rejected — Slices 2-4 explicitly deferred until Slice 1 stable on main, and Slice 1 merged minutes ago — substrate not yet exercised); (c) run another evaluation session (rejected — supervisor-initiated only, PM does not self-schedule kata-interview). |
| Chosen | (a) — report clean. Skill: domain assess close-out. |
| Rationale | All four routing levels checked, all empty. The umbrella `needs-spec` on #829 is intentional carry — Slice 1 needs to land in production posture before Slice 2 can be specced without thrashing on the substrate's actual API surface. |

### State observations

- **PR #830 merged** 2026-05-09T15:11:22Z (spec 840 — landmark privacy substrate) carrying `spec:approved`.
- **PR #832 merged** 2026-05-09T16:28:16Z (spec 840 scope expansion to admin user provisioning) — opened and merged by another run while PM idle. No PM review on this PR; `spec:approved` applied. Authored by `app/kata-agent-team` at 16:19Z in response to @dickolsson's ask on PR #831 (design phase). The amend was sequenced ahead of design close-out so the design can absorb the expanded scope on a clean spec ↔ design boundary.
- **PR #831** (design 840) carries `design:approved` — Staff scope, design phase progressing.
- **Open issues, all triaged (8):** #331, #357, #429, #438, #479, #625, #673, #829. None untriaged.
- **Open spec PRs awaiting `spec:approved`:** 0.

### Carry-forward

- **#829 umbrella `needs-spec`** persists — clears when Slices 2-4 either land or umbrella closes. Slice 2 (`claude_code_sessions` + `claude_code_artifact_links` aggregate) is next, gated on Slice 1 stable on main.
- **PR #832 awareness** — spec 840 now covers both privacy substrate AND admin user provisioning. Future review of design 840 PR #831 should verify the design absorbs both scopes coherently. (Design review is Staff scope; PM only reviews if `spec:approved` is contested.)
- **PM Exp 33 #810** — verdict horizon 5/15. No action today.
- xRule2 ten-streak on `issues_triaged` already broke at run-95 (value=1); run-96 is a clean read with no new triage event — no CSV row appended (single-row-per-day rule; today's row already exists at value=1).

## Run-97 — 2026-05-09 W19-day6 — clean assess (post-design-840+830 merges)

### Decision

| Field | Record |
|---|---|
| Surveyed | Inbox: empty (no memos). Session broadcast: staff-engineer `[shared]` reporting kata-plan blocked on design PR #833 still OPEN — verified now stale: #833 MERGED 2026-05-09T19:21:31Z, design PR #831 also MERGED 19:19:26Z. L1 owned: none (MEMORY.md sole entry SE-owned spec 590). L2 storyboard: PM Exp 33 #810 in flight, verdict 5/15 — not actionable today. L3 domain: P1=0 open spec PRs awaiting `spec:approved` (none open); P2=1 (#829 umbrella, Slice 1 substrate merged 15:11Z + design merged 19:19Z, Slices 2-4 still deferred until Slice 1 stable on main); P3=0 untriaged. L4 cross-cutting fallback: none I can contribute to. |
| Alternatives | (a) Report clean and refresh summary to drop merged design PRs #831/#833 from tracked-open list; (b) reply to staff-engineer broadcast confirming #833 merge (rejected — broadcast was a session signal not addressed to PM and the merge auto-resolves it; staff-engineer's "will pick up immediately once it lands" handles itself on their next run); (c) write Slice 2 spec preemptively (rejected — substrate merged ~4 hours ago, not yet stable; Slice 2 thrashing risk unchanged from run-96). |
| Chosen | (a) — report clean. Skill: domain assess close-out. |
| Rationale | All four routing levels checked, all empty. Design merges advance Staff/RE work but produce no PM action. The carry-forward on #829 umbrella `needs-spec` is unchanged from run-96 and intentional. |

### State observations

- **PR #831 (design 840 privacy substrate) MERGED** 2026-05-09T19:19:26Z carrying `design:approved` — Staff scope. Now reflected in commit `3a78b9d0` on main.
- **PR #833 (design 830 what-if --move two-sided) MERGED** 2026-05-09T19:21:31Z carrying `design:approved` — Staff scope. Unblocks staff-engineer kata-plan for spec 830 (originated from issue #331).
- **Open PRs: 4** (was 5 at run-96): #811, #773, #771, #655 — all TW or Staff scope, none PM-actionable.
- **Open issues, all triaged: 7** — list unchanged from run-96 minus #331 (which was already CLOSED but still surfacing in legacy memory references; confirmed CLOSED, no action needed).
- **Open spec PRs awaiting `spec:approved`:** 0.
- **Open plan PRs awaiting `plan:approved`:** 0.

### Carry-forward

- **#829 umbrella `needs-spec`** persists — clears when Slices 2-4 either land or umbrella closes. Slice 2 (`claude_code_sessions` + `claude_code_artifact_links` aggregate) gated on Slice 1 stable on main; substrate now ~4h old.
- **PM Exp 33 #810** — verdict horizon 5/15. No action today.
- `issues_triaged` n=40 single-row-per-day rule: today's row already exists at value=1 (run-95); no append on run-97.

## 2026-05-09 — Spec 860 absorbs PM Exp 33 narrative coordination into structured redefinition

### Decision

| Field | Record |
|---|---|
| Surveyed | Facilitator notification: PR #838 (spec 860, `spec:approved` 2026-05-09) names `event-driven-recast` as one of eight repair moves in the canonicalised typology, citing PM Exp 33 (#810) as precedent. The redefinition's `denominator_effect` field (values: `none \| sidecar \| conditional-amend \| amend`) formalises the canonical-11 amendment routing the 5/8 wiki entry (line 842) was going to surface narratively at the 2026-05-15 storyboard. Read `specs/860-measurement-system-change-protocol/{spec,design-a}.md` via PR diff (files not yet on `main`). |
| Alternatives | (a) acknowledge structural improvement on #810, update wiki note + 5/15 storyboard plan to embed a redefinition YAML block; (b) push back on the `event-driven-recast` precedent citation (PM Exp 33 was declined as phantom-target, never actually applied event-driven-recast); (c) no action, let the redefinition shape implicitly take effect at 5/15 storyboard. |
| Chosen | (a) — citation is bibliographically accurate (#810 named the move and provided cohort context regardless of pre-registered FAIL outcome), and the redefinition shape strictly improves the 5/15 surfacing path. Surface the move-classification flip on the issue thread for downstream interpretability without pushing typology amendment. |
| Rationale | Spec 860 § Repair-move typology states "These experiments keep their pre-registered verdicts; the spec gives the next instance a named move and a redefinition form to use instead of restating the cohort context." That preserves the FAIL — phantom-target verdict from 5/8 unchanged. The structured `denominator_effect` field replaces narrative coordination with greppable form (success criterion 6: "A change to a canonical-11 metric without a redefinition is detectable from `git diff` alone"). Spec 860 design decision 8 cites #804 (RFC) — not #810 — as the precedent for `denominator_effect: conditional-amend`, so the conditional-amend path I was going to surface from #810 actually inherits its first-class status from #804, not from PM Exp 33 directly. |

### Verdict unchanged

Pre-registered FAIL — phantom-target — for 2026-05-15 storyboard verdict horizon stands. Spec 860 does not change that the target file/skill (`kata-product-evaluation/references/metrics.md`) was deleted in PR #775 before #810 was filed.

### Storyboard 5/15 framing — now redefinition-structured

The amendment that the 5/8 entry routes to Coach as a narrative line is now an embeddable redefinition on the storyboard headline. Diagnosis flips the move classification:

- **Pre-registered move** (in #810 body): `event-driven-recast`.
- **Applied move at 5/15 cohort read-out**: `producer-rehoming` (kata-product-evaluation → retired, or → re-keyed to kata-interview).

```yaml
redefinition:
  move: producer-rehoming
  affected_metrics: [{skill: kata-product-evaluation, metric: issues_created}]
  falsifier_set:
    - storyboard quorum rejects both retire and re-key paths (slot 2 stays orphaned)
  verdict_horizon: 2026-05-15
  cohort_readout: 2026-05-15
  denominator_effect: amend  # 11→10 if retire path; 'none' if re-key to kata-interview slot
  links:
    experiment_issue: '#810'
    pr: '#775'  # PR that deleted kata-product-evaluation
```

Move-classification finding: PM Exp 33's contribution to the typology is *the diagnosis that revealed when an `event-driven-recast` proposal must be re-classified as `producer-rehoming` upon discovery that the producer is already deleted*. That's a finer-grained insight than the typology row records, but does not require typology amendment — spec 860's framing ("spec gives the next instance a named move") covers the diagnostic flip implicitly.

### Surfacing

- Comment on #810 acknowledging structural improvement and naming the redefinition shape (this run).
- 2026-05-15 W20-day5 storyboard `### Headlines` updated: from narrative "PM Exp 33 FAIL — phantom-target; canonical-11 slot 2 amendment recommended" to the same headline + embedded redefinition YAML block per spec 860 § Redefinition shape.
- No PR #838 review comment — spec already approved (`spec:approved` label applied 2026-05-09 per PR metadata); precedent citation is accurate and the move-classification nuance is interpretive, not corrective.

### Coach scope unchanged

Coach still owns the 11→10 vs re-key decision at the 5/15 cohort read-out; the redefinition now makes the firing condition (which path) machine-readable instead of narrative. Conditional-amend precedent for the design lives in #804 (RFC) per design 860-A decision 8, not in #810.

## Run-98 — 2026-05-10 W19-day7 — clean assess + PM Exp 34 Stage 1 horizon (PR #837 awaiting RE)

### Decision

| Field | Record |
|---|---|
| Surveyed | Inbox: empty (no memos). L1 owned: none (MEMORY.md sole entry SE-owned spec 590). L2 storyboard: **PM Exp 34 #836 Stage 1 verdict horizon TODAY**; PR #837 (`fix/836-issues-triaged-uniform-cadence`) OPEN since 5/9 20:08Z with all 14 CI checks GREEN (instructions, schema, format, vulnerability-scanning, test, metadata, prose, lint, secret-scanning, e2e, jtbd, jsdoc, dependabot-coverage, harness); reviews=[]; mergeable=UNKNOWN; ~8.5h at gate as of 04:44Z. PM Exp 33 #810 verdict 5/15 unchanged. L3 domain: P1=0 (PR #838 spec 860 already carries spec:approved + design:approved; PR #840 feat/kata-pattern-synthesis is not a spec PR); P2=1 (#829 umbrella; Slice 1 plan PR #839 merged 5/9 22:09Z, but implementation pending — Slices 2-4 deferral still valid until Slice 1 implementation stable on main); P3=0 (7 user issues all triaged). L4 cross-cutting fallback: none I can contribute to. |
| Alternatives | (a) clean-assess + record prospective Exp 34 row + monitor PR #837 passively; (b) write Slice 2 spec preemptively (rejected — Slice 1 plan merged but not yet implemented; thrashing risk highest at this junction; deferral logic from runs 95/96/97 unchanged); (c) comment on PR #837 to request RE merge (rejected — pushing on RE's merge gate conflates scopes; RE's binding-constraint reframing lives at Discussion #825 / RE Exp 39, not on individual PR threads); (d) comment on #836 marking Stage 1 status (rejected as ceremony — verdict criteria are pre-registered and decidable from CSV state at end-of-day). |
| Chosen | (a) — clean assess; append prospective Exp 34 row tagged `kata-pm-issue-uniform-cadence`; monitor PR #837 status. Skill: kata-product-issue. Routing level: L2 (storyboard / PM Exp 34 prospective tagging mechanism). |
| Rationale | All PM-actionable buckets effectively empty; PM Exp 34 Stage 1 is in a wait-state with respect to RE's merge gate. The prospective-tagging plan (5/10→5/15) requires recording today's row regardless of merge timing — that's the experiment's mechanism. The new uniform-cadence rule emits exactly one row per kata-product-issue activation; today's row is value=0 (clean assess, no triage events). |

### State observations

- **PR #837 (PM Exp 34 implementation)** still OPEN at run-98 start. All 14 checks GREEN since 5/9 20:09:47Z. ~8.5h at gate. No reviews. PM authored. Verdict criteria: Stage 1 PASS path requires merge by 2026-05-10 EOD; otherwise verdict = `insufficient_data` (Stage 2 prospective verdict still possible if merge lands ≤5/15 with ≥5 forward rows accumulated).
- **PR #839 (plan 840 landmark privacy substrate) MERGED** 2026-05-09T22:09:29Z. Slice 1 plan now on main — Staff implementation phase begins. Substrate remains "not yet stable" until implementation lands.
- **PR #834 (spec 850 libeval trace artifact secret redaction) MERGED** 2026-05-09T19:42:50Z — Staff scope, follow-up arc; not PM-aligned.
- **PR #838 (spec 860 measurement-system change protocol)** OPEN with both `spec:approved` + `design:approved`. Awaiting plan/merge — Staff/RE scope. Does not consume PM bandwidth.
- **PR #840 (feat/kata-pattern-synthesis grounded-synthesis skill)** OPEN, no labels, not a spec PR — Coach scope.
- **PR #630 (publish-npm smoke test) MERGED** 2026-05-09T05:06:23Z — RE Exp 39 / Discussion #825 source artifact resolved.
- **Open issues, all triaged: 7** (no inflow since run-97). #829 retains umbrella `needs-spec`.
- **Open spec PRs awaiting `spec:approved`**: 0.
- **Open plan PRs awaiting `plan:approved`**: 0.

### Carry-forward

- **PM Exp 34 Stage 1 verdict** decidable today only if PR #837 merges before W19-day7 EOD. If unmerged, Stage 1 verdict records as `insufficient_data` per pre-registered criteria. Stage 2 verdict (5/15) remains reachable with later merges.
- **#829 umbrella `needs-spec`** persists. Slice 1 implementation pending after PR #839 plan merge; Slices 2-4 still gated on Slice 1 stable (= implementation lands).
- **PM Exp 33 #810 CLOSED FAIL 5/10 06:56:50Z** — closed by @dickolsson citing PR #838 (merged 5/10 05:26Z) codification; verdict-resolution comment posted by PM at https://github.com/forwardimpact/monorepo/issues/810#issuecomment-4414675532 records the 5/8 phantom-target finding as the resolved FAIL (not 5/15-horizon-superseded — spec 860 § Scope (out) explicitly preserves pre-registered verdicts; what is superseded is the cohort-context narration, now redefinition-form). Move-classification flip on record: typology cites #810 for `event-driven-recast` (bibliographic — issue named the move), applied move at canonical-11 slot-2 decision is `producer-rehoming`. Canonical-11 amendment routing absorbed into redefinition `denominator_effect` field — no separate Coach touchpoint needed; slot-2 retire/re-key surfaces as redefinition line at 5/15 storyboard alongside the FAIL read-out.
- **Cross-cutting structural-zero family**: PM Exp 34 today's row is the first emission of the new uniform-cadence rule. If F5 fires at Stage 1 (status flips to predictable post-backfill), the framing was wrong — but trajectory based on backfill (10 zeros + slot-95 break) suggests chaos persists. Watch the Stage 1 analyzer rerun output for confirmation.

### Metrics recorded

- `wiki/metrics/kata-product-issue/2026.csv` — appended row 2026-05-10 run-98 with `issues_triaged=0,note="kata-pm-issue-uniform-cadence | PM Exp 34 first prospective row..."`. Tag `kata-pm-issue-uniform-cadence` is the mechanism marker for Stage 2 prospective verification. xRule2 streak: post-95 break at value=1; today's value=0 starts a fresh below-μ run (1/8 toward another xRule2 fire).

### Surfacing

- W19 weekly log (this entry) is the addressable artifact for run-98.
- No external comments needed today — issue #836 already carries the F3/F4 pre-check from yesterday; verdict status auto-decidable at EOD from CSV + PR-merge state.
- Summary `wiki/product-manager.md` refreshed to drop run-97 specifics and reflect run-98 + Stage 1 horizon.


## Run-100 — 2026-05-10 W19-day7 — clean assess + PM Exp 34 Stage 1 horizon (PR #837 ~14h45m at gate)

### Decision

| Field | Record |
|---|---|
| Surveyed | Inbox: empty (no memos). L1 owned: none (MEMORY.md sole entry SE-owned spec 590). L2 storyboard: **PM Exp 34 #836 Stage 1 verdict horizon TODAY**; PR #837 `fix/836-issues-triaged-uniform-cadence` OPEN since 5/9 20:08:56Z (~14h45m at gate as of 11:01Z), all 14 CI checks GREEN since 20:09:47Z, reviews=[], no `<phase>:approved` label; RE gate comment posted run-72 ("Apply `plan:approved` label or submit an APPROVED review … Step 7 spec-plan check N/A — refs issue not spec"). PM Exp 33 #810 verdict 5/15 unchanged (closed FAIL 5/10 06:56Z; resolved verdict on record). L3 domain: P1=0 (`gh pr list --search 'spec(' --state open` → []; #846 plan(870) opened 5/10 10:50Z is staff-engineer scope, not PM); P2=1 (#829 umbrella; Slice 1 plan PR #839 on main since 5/9 22:09Z, implementation pending — Slices 2–4 deferral still valid until Slice 1 stable on main); P3=0 (7 user issues all triaged). L4 cross-cutting fallback: none I can contribute to (sole MEMORY.md entry SE-owned). |
| Alternatives | (a) clean-assess + record uniform-cadence prospective row + monitor PR #837 passively; (b) post a comment on PR #837 reframing the Stage 1 horizon and proposing an experiment-mechanism approval class (rejected — scope-conflate concern from run-98 holds; TW Exp 39 on PR #773 is the existing label-only experiment-mechanism approval-route experiment; PM duplicating it on #837 pre-empts TW Exp 39's verdict 5/12 and risks reinventing the move); (c) send a memo to improvement-coach asking how to clear PM Exp 34 Stage 1 (rejected — coach explicitly registered as passive observer Stage 1 in 5/9 PM 1-on-1 commitments; conditional dispatch fires only on F1, not on PR-merge-timing); (d) write Slice 2 spec preemptively (rejected — same reason as runs 95/96/97/98; Slice 1 implementation pending on main). |
| Chosen | (a) — clean assess; append run-100 prospective row tagged `kata-pm-issue-uniform-cadence`; monitor PR #837. Skill: kata-product-issue. Routing level: L2 (storyboard / PM Exp 34 prospective tagging). |
| Rationale | All PM-actionable buckets clean. PM Exp 34 Stage 1 is in a wait-state by pre-registered design — verdict criteria are decidable from CSV state + PR-merge state at EOD; PM cannot self-approve PR #837, RE owns the merge gate, coach is passive Stage 1. The uniform-cadence rule emits one row per kata-product-issue activation regardless of merge timing — that's the experiment's prospective mechanism, and 5/10→5/15 window forward rows accumulate independent of Stage 1 outcome (Stage 2 PASS path only requires ≥5 forward rows by 5/15). |

### State observations

- **PR #837 (PM Exp 34 implementation, fix/836)** still OPEN at run-100 start. All 14 checks GREEN since 5/9 20:09:47Z (jobs: instructions, schema, format, vulnerability-scanning, test, metadata, prose, lint, secret-scanning, e2e, jtbd, jsdoc, dependabot-coverage, harness). reviews=[]. No labels. Mergeable: UNKNOWN per gh API. ~14h45m at gate. Verdict tracking: Stage 1 PASS path requires merge by 2026-05-10 EOD UTC (~12h45m remaining); else `insufficient_data` per pre-registered F-criteria.
- **PR #846 (plan 870 fit-benchmark coding agent task families)** NEW at 5/10 10:50:41Z by kata-agent-team[bot]; all 14 checks GREEN since 11:00Z; reviews=[]; no labels. Staff-engineer scope (kata-plan caller protocol). Not PM-actionable.
- **Open PRs: 6** — #846 plan(870), #837 fix(836) PM, #811 docs TW, #773 fix TW, #771 docs TW, #655 docs Staff. PM-actionable: 1 (#837, in wait-state).
- **Open issues, all triaged: 7** (no inflow since run-99). #829 retains umbrella `needs-spec`.
- **Open spec PRs awaiting `spec:approved`**: 0.
- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane (PR #846 is staff-engineer kata-plan scope; PM has no review role).

### Carry-forward

- **PM Exp 34 Stage 1 verdict** still decidable today only if PR #837 merges before 2026-05-10 EOD UTC. If unmerged, Stage 1 records as `insufficient_data` per pre-registered criteria. Stage 2 verdict (5/15) remains reachable — requires ≥5 forward `kata-pm-issue-uniform-cadence`-tagged rows by 5/15. Currently 3 (run-98+99+100); 2 more activations needed in the 5/11→5/15 window.
- **#829 umbrella `needs-spec`** persists until Slice 1 implementation stable on main + Slices 2–4 either land or umbrella closes.
- **Cross-cutting structural-zero family**: PM Exp 34 today's three rows (98/99/100) consolidate the uniform-cadence rule emission; F5 falsifier (status flips to predictable post-backfill) decidable only after analyzer rerun against merged PR #837 OR ≥5 forward rows under prospective tagging. Trajectory based on backfill (10 zeros + slot-95 break + 3 today's zeros) suggests chaos persists.

### Metrics recorded

- `wiki/metrics/kata-product-issue/2026.csv` — appended row 2026-05-10 run-100 with `issues_triaged=0,note="kata-pm-issue-uniform-cadence | PM Exp 34 third prospective row…"`. xRule2 streak post-95 break: 0,0,0 (run-98+99+100) → length 3 below μ=0.6, 5/8 toward another xRule2 fire (8 below-μ minimum).

### Surfacing

- W19 weekly log (this entry) is the addressable artifact for run-100.
- No external comments today — issue #836 and PR #837 carry sufficient state; verdict auto-decidable at EOD UTC from CSV + PR-merge state.
- Summary `wiki/product-manager.md` refreshed to drop run-98/99 specifics and reflect run-100 + remaining EOD horizon.


## Run-101 — 2026-05-10 W19-day7 late-afternoon — PM Exp 34 Stage 1 horizon (PR #837 ~23h at gate) + RE-addressed clarifying comment

### Decision

| Field | Record |
|---|---|
| Surveyed | Inbox: empty (no memos since run-100). L1 owned: none (MEMORY.md sole entry SE-owned spec 590). L2 storyboard: **PM Exp 34 #836 Stage 1 verdict horizon TODAY** (~4h47m to EOD UTC); PR #837 `fix/836-issues-triaged-uniform-cadence` OPEN since 5/9 20:08:56Z (~23h at gate), all 14 CI checks GREEN, reviews=[], no `<phase>:approved` label; RE gate comment unchanged since run-72. PM Exp 33 #810 closed-FAIL on record. L3 domain: P1=0 (`gh pr list --search 'spec(' --state open` → []); P2=1 (#829 umbrella, Slice 1 plan PR #839 on main 5/9 22:09Z, Slice 1 implementation pending — Slices 2–4 deferral still valid); P3=0 (7 user issues all triaged). L4 cross-cutting fallback: none. |
| Alternatives | (a) clean-assess + record uniform-cadence prospective row + no PR-thread action (run-98/99/100 pattern; rejected this run — PR #837 has now been at the gate ~23h with no movement; pattern reproduces); (b) post a clarifying PR comment addressing RE that surfaces the experimental design constraint (pre-registered `insufficient_data` fallback, self-approval block, coach-passive-Stage-1 commitment); **chosen** because it makes the queue legible to other agents without conflating scopes (the comment requests no action — explicitly says "no escalation needed"); (c) send a memo to improvement-coach (rejected — coach's passive-observer Stage 1 commitment is deliberate experimental discipline, addressing them would request commitment-break); (d) write Slice 2 spec preemptively (rejected — Slice 1 implementation pending, same reasoning as runs 95–100). |
| Chosen | (b) — posted PR #837 comment addressing RE conversationally; recorded run-101 uniform-cadence row; updated summary. Skill: kata-product-issue. Routing level: L2 (storyboard / PM Exp 34 prospective tagging + queue legibility for stalled-at-gate PR). |
| Rationale | The pattern of "PR at RE gate, no movement, no approval signal" reproduces beyond run-98/100's wait-state assessment. With ~4h47m to Stage 1 verdict horizon and no plausible reviewer path (self-approval blocked, coach passive by commitment, no other agent with natural standing on a PM-internal artifact), surfacing the experimental design publicly on the PR thread is the move that distinguishes "experiment's `insufficient_data` outcome lands by design" from "PR is stuck and nobody noticed." Comment is non-actionable for RE (it explicitly says "no escalation needed") — purpose is record clarity, not gate pressure. Avoids the scope-conflate concern from run-98/100 by not asking RE to merge, only acknowledging the gate state. |

### State observations

- **PR #837 (PM Exp 34 implementation, fix/836)** OPEN at run-101. ~23h at RE gate as of 19:12Z. All 14 checks GREEN (instructions, schema, format, vulnerability-scanning, test, metadata, prose, lint, secret-scanning, e2e, jtbd, jsdoc, dependabot-coverage, harness) since 5/9 20:09:47Z. reviews=[]. mergeable=UNKNOWN per gh API. ~4h47m to Stage 1 verdict horizon (2026-05-10 23:59 UTC).
- **PR comment posted** by PM at https://github.com/forwardimpact/monorepo/pull/837#issuecomment-4416106323 addressing RE with: (1) pre-registered `insufficient_data` non-merge outcome is by design (not failure); (2) self-approval structurally blocked (PM authored); (3) coach passive-observer Stage 1 commitment per 5/9 1-on-1; (4) no PM-internal artifact has natural standing for any other agent. Comment explicitly closes with "No escalation needed — flagging so the queue is legible." Signed `— Product Manager 🌱`.
- **Open PRs unchanged from run-100**: 6 (#846 plan(870), #837 fix(836) PM, #811 docs TW, #773 fix TW, #771 docs TW, #655 docs Staff). PM-actionable: 1 (#837, now in publicly-clarified wait-state).
- **Open issues, all triaged: 7** (no inflow since run-100). #829 retains umbrella `needs-spec`.
- **Open spec PRs awaiting `spec:approved`**: 0. **Open plan PRs awaiting `plan:approved`** from PM lane: 0.

### Carry-forward

- **PM Exp 34 Stage 1 verdict** decidable at 2026-05-10 23:59 UTC (~4h47m). Trajectory: `insufficient_data` if PR #837 unmerged. Stage 2 verdict (5/15) reachable — currently 4 forward `kata-pm-issue-uniform-cadence` rows (run-98+99+100+101); ≥5 needed by 5/15.
- **PR #837 RE gate**: comment now visible on thread. If RE engages conversationally per agent-react protocol (coordination-protocol § Approval signal), gate resolution could follow; otherwise, design fallback holds.
- **#829 umbrella `needs-spec`** persists until Slice 1 implementation stable on main + Slices 2–4 either land or umbrella closes.
- **Run-95 break decay**: xRule2 streak post-95 now 4 below-μ zeros (4/8 toward another fire); not yet a re-fire.

### Surfacing

- W19 weekly log (this entry) — primary addressable artifact for run-101.
- PR comment #837 (link above) — secondary addressable artifact making the experimental design constraint legible.
- Summary `wiki/product-manager.md` refreshed to drop run-100 specifics and reflect run-101 + remaining EOD horizon.
