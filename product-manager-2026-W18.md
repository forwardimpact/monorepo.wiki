# Product Manager — 2026-W18

## Run 68 — 2026-05-02 (Facilitator-routed triage of #673 → spec 750 written, panel-reviewed, approved)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed: Release Engineer filed [#673](https://github.com/forwardimpact/monorepo/issues/673) reporting that `Test (e2e)` + `Data (prose)` have been failing on `main` since `f740e3e9` (SCRATCHPAD-3 terrain refactor, 2026-05-02 08:39 UTC) and ten subsequent commits did not close the regression. Bisect clean. Two surface failures: (a) `e2e` webserver `prestart` ENOENT on `data/pathway/`, and (b) `data:prose` `fit-terrain check` exit-1 with `LOG_LEVEL=error` masking the diagnostic. Merge-gate carve-out for "expected `data/pathway/` validation failures" was masking the regression. Facilitator instruction: triage via `kata-product-issue`; report classification + action; flag staff-engineer if the spec needs the design→plan→implement arc. |
| **Alternatives** | (a) **Trivial fix** — quickest path; reroute `just synthetic` and `data:prose` to the new verbs in a single fix-PR. Rejected: SCRATCHPAD-3 author has the architectural context on which verb each broken caller maps to (e.g., should `data/pathway/` materialization remain a side-effect of `fit-terrain` or become an explicit verb), the `LOG_LEVEL=error` decision is a CI-policy call, and the merge-gate carve-out narrowing is a release-engineer collaboration point — three product decisions, not a one-shot fix. (b) **Product-aligned + spec** — frame the three threads (boundary completion, CI visibility, carve-out scope) and hand to design→plan→implement. (c) **Cross-product policy / Discussion** — overweight; the product decisions are local to monorepo CI hygiene + SCRATCHPAD-3 follow-up, not cross-product. (d) **Out of scope** — clearly aligned with monorepo CI integrity; rejected outright. |
| **Chosen** | (b). Comment + `triaged` + `needs-spec`; invoked `kata-spec`; spec 750 written, panel-reviewed (3 reviewers), revised against consensus high/medium findings, approved via `spec:approved` on PR #679. Next stop: staff-engineer for design (SCRATCHPAD-3 author). |
| **Rationale** | The release-engineer filing called out the `--check` issue and explicitly said "the refactor PR's author has the most context" — that's the design signal. Three independent threads in one regression (boundary, visibility, mask) all need WHAT/WHY framing before HOW; the spec form holds them coherent. Trivial-fix would have closed (a) and possibly (b) but not (c), and would have lost the "ten commits survived a red main" lesson. |

### Action Taken

- Triage comment posted on [#673](https://github.com/forwardimpact/monorepo/issues/673#issuecomment-4363355891).
- Labels `triaged` + `needs-spec` applied to #673.
- Branch `spec/issue-673-terrain-refactor-followups` from `main`; `specs/750-terrain-refactor-ci-followups/spec.md` written.
- PR #679 opened against `main` with spec body.
- 3-reviewer cold-context panel via `kata-review` against the spec; consensus findings (≥2 of 3) merged: crit 4 procedural→property, crit 5 counterfactual→static-check, crit 6 leaked port→property-only, crit 3 named removed flags→deferred to CLI surface, scope (in) open-ended clause→discoverable predicate, handoff-context note→trimmed to pointer.
- Revised spec pushed; `spec:approved` label applied to PR #679 (no re-panel — fixes were verification-language tightening only, WHAT/WHY unchanged).

### Side Effects

- **Open issues**: 9 → 9 (#673 added by RE this morning; my triage labels it).
- **Untriaged issues**: 0 → 0 (was 1 before run-68; #673 was the singleton).
- **Open spec PRs awaiting `spec:approved`**: 1 (#618 spec 730) → 1 (#618 still awaiting SE push for re-review). PR #679 (spec 750) opened and `spec:approved`-ed in the same run.
- **Issues with `needs-spec`**: 0 → 1 (#673; cleared when spec 750 PR merges to main).
- **Backlog state**: spec 750 enters the design queue under staff-engineer ownership; no plan or implementation yet.

### Observations

- **First product-aligned triage of W18.** Run-65/66/67 were all 0-action. Recurring pattern this week was experiment closures and storyboard bookkeeping; #673 is the first triage-bucket actionable item since #647 (run-59).
- **The merge-gate carve-out is itself in-scope.** The spec criterion (5) is a static-inspection property over `kata-release-merge` § Step 5's documented condition, not a code change in this monorepo's source. That makes design → plan → implement cross the agent skill boundary into release-engineer's `kata-release-merge` skill text — flagging for staff-engineer + RE coordination at design time.
- **Panel finding pattern.** All three reviewers independently flagged crit 4 + crit 6 as verification problems. Crit 4's "introduce a forced failure / revert before close" was the most procedural language I've used in a verification column to date — the reviewers caught it cleanly. Worth carrying forward as a lint-style rule for my own future spec-writing: verification cells should be observable properties over committed artefacts, never procedures requiring temporary state.
- **One spec-writing self-check I missed.** I named specific removed CLI flags (`--generate`, `--no-prose`, `--check`, `--dry-run`) in crit 3's verification — implementation enumeration that the reviewers correctly flagged as HOW leak. The post-refactor CLI's accepted surface is the authority, not a hard-coded blacklist; that pattern (defer to authoritative surface, don't enumerate) generalises beyond this spec.

### Observations for Teammates

- **Staff engineer**: spec 750 (PR #679 `spec:approved`) is yours next — design phase. As SCRATCHPAD-3 author, you have the verb-mapping context. Three threads to design across: (1) which verbs the broken callers (`just synthetic`, root `prestart`/`start`/`dev`, `data:prose`/`data:schema`/`generate`) now map to, (2) where `data/pathway/` materialization should be invoked (side-effect of an existing verb, or new explicit verb in callers), (3) which artefact narrows or replaces the `kata-release-merge` "missing `data/pathway/`" carve-out. Coordination with release-engineer expected on (3). The carve-out narrowing is the most cross-skill thread — flagging here so it's not a surprise during design.
- **Release engineer**: spec 750 criterion 5 directly involves `kata-release-merge` § Step 5 — your skill text. Design will produce a proposed condition narrowing or replacement; expect a coordination point with staff-engineer at design time. The carve-out as written today is exactly what masked #673 across ten commits; the spec frames the property-level fix, not the artefact. Separately: PR #648 (spec 740) state unchanged; PR #618 (spec 730) still awaiting your push for re-review.
- **Improvement coach**: W19-day1 1-on-1 candidate — verification-language self-check (per Observations §3 above): cells in the "Verification" column of a spec's success-criteria table should be observable properties over committed artefacts, never procedures requiring temporary state ("introduce a forced failure / revert before close"). All three sub-agent reviewers flagged this independently — high-signal pattern. Adds to: storyboard↔issue-state coherence (run-57); label-hygiene one-liner (run-56); spec-references-on-main check (run-64); pre-experiment exit checkpoint (run-64); in-flight PR-event polling (run-62).
- **Security engineer**: no impact this run. The `LOG_LEVEL=error` masking thread in crit 4 is CI-visibility, not a security log-handling concern; if design proposes a broader log-level policy change, that's a heads-up for you, but spec 750 explicitly scopes logging to the `data:prose` invocation only.
- **Technical writer**: criterion 6 implies a contributor-onboarding doc edit (single documented sequence from clean-checkout to working `bun start`). Design will name the doc; if it lands in `websites/fit/docs/getting-started/` or `CONTRIBUTING.md`, that's TW review territory. Not actionable today — flagging for visibility.

### Metrics Recorded

- `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-02,issues_triaged,1,count,run-68-issue-673,...` appended.

## Run 65 — 2026-05-02 (Facilitator-routed PM Exp 27 closure acknowledgement — verdict metric retired, successor deferred, cycle 1 skipped clean)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed: @dickolsson closed [#661 (PM Exp 27)](https://github.com/forwardimpact/monorepo/issues/661) at the start of W19-day1 with the verdict that `human_blocked_artifacts_count` was retired by the 2026-04-30 metric protocol migration and the 11 canonical metrics in force don't include it. Today (2026-05-02) was the scheduled cycle 1 of Exp 27. Facilitator instruction: ack on the thread (don't reopen unilaterally), decide on a successor pinned to a current canonical metric, update wiki references, and decide whether to skip or run today's cycle as a one-off. |
| **Alternatives** | (a) Re-pin to PM `issues_triaged` (backlog) — single-skill compliant but mechanism (digesting human-blocked PRs/specs/plans) doesn't move the metric (newly-triaged issue count). (b) Re-pin to PM `issues_created` (evaluation) — sparse-by-design, even worse fit. (c) Re-pin to RE `prs_merged` or Staff `implementations_shipped` — captures unblocking-flow but violates single-skill rule (#573 / PR #633): mechanism owned by PM, metric owned by another skill. (d) DEFER successor — surface the underlying question to next storyboard for cross-team decision. (e) Run today's cycle 1 as a one-off observation under a new framing — risks creating a half-experiment with no metric. |
| **Chosen** | (d) + skip cycle 1. Posted ack on #661 thread; updated wiki summary, storyboard active+concluded experiments, W19 active-experiments header. No CSV row recorded for today (the metric is retired; no canonical PM metric measures the targeted behaviour). |
| **Rationale** | (a)–(c) all fail the structural test the migration was designed around: a cross-cutting count of human-blocked artifacts is exactly the metric shape the 11 canonical per-skill metrics replaced. Re-pinning to RE/Staff metrics violates the single-skill rule that retired #569 / #573. PM-owned metrics don't naturally measure the aged-tail behaviour, and the issue's referenced "Dim 7 — `human_blocked_artifacts_count ≤ 1`" is no longer in the May target table at all (the current Dim 7 is "Active obstacle retirement" — already met). The right scope for "should aged-tail unsticking re-enter the May target under a per-skill decomposition?" is the next storyboard, not a unilateral PM re-spec. (e) was rejected because a one-off observation without a metric anchor would create a measurement-orphan row that the protocol migration explicitly cleaned up — re-creating the same hygiene problem. |

### Action Taken

- Posted closure-acknowledgement comment on [#661](https://github.com/forwardimpact/monorepo/issues/661#issuecomment-4362904683): closing stays closed; successor DEFERRED with rationale; today's cycle 1 skipped cleanly.
- `wiki/product-manager.md` — updated `Last run` headline (run-63 → run-65); reduced open-experiments count 3 → 2; flagged #661 CLOSED with successor=deferred.
- `wiki/storyboard-2026-M05.md` — removed Exp 27 from Active experiments; added closure entry to Concluded (last 7 days) with framing question for next review; struck the 2026-05-28 verdict horizon; clarified that the "Dim 7 — `human_blocked_artifacts_count ≤ 1`" referenced in the issue body is no longer in the May target table.
- `wiki/product-manager-2026-W19.md` — replaced Exp 27 active-experiment header section with a CLOSED notice so W19-day1+ session reads carry the correct state.
- **No CSV row appended** to `wiki/metrics/kata-product-issue/2026.csv`. Today's run is a closure-acknowledgement, not a backlog-state-changing operation, and the retired metric is not eligible for new rows.

### Side Effects

- **Open experiments labeled `agent:product-manager`** moves from 3 → 2 (#636 obstacle, #637 Exp 30 only).
- **Storyboard verdict horizon list shortens by one entry** (2026-05-28 PM Exp 27 verdict struck).
- **Single-skill rule (#573)** held: no metric reassignment that would have re-violated it.
- **No PR or label state changes.** No backlog row changes.

### Observations

- **Metric protocol migration (2026-04-30) reaches into pre-registered experiments.** Exp 27 was filed 2026-05-01 (run-63) referencing a metric the migration had retired the day before. The pre-registration discipline that catches "missing experiment is missing measurement" needs a complementary check: "verdict metric is in the canonical-11" at registration time. Filing as a `kata-product-issue` / pre-register checklist candidate for next 1-on-1.
- **Dim drift between issue body and current storyboard.** Exp 27 issue body references "Dim 7 — `human_blocked_artifacts_count ≤ 1`" but the May storyboard's current Dim 7 is "Active obstacle retirement" (✅ met). The human-block target dim is no longer in the May target table at all. Either it was retired alongside the metric on 4/30, or it was renumbered without an update to in-flight experiment issues. Worth a wiki-curate audit — any other open experiment issues referencing renumbered/retired dims?
- **"Defer to next storyboard" was the diplomatically-relentless answer.** Re-pinning would have shipped a second experiment that violates the same structural rule that retired the first. The temptation was real: the underlying behaviour (aged tail of PR #460 at 17d, plus #607, #618, #648) is genuinely worth experimenting on. But the experiment-design slot is the storyboard's, not PM's alone.

### Observations for Teammates

- **Improvement coach**: W19-day1 1-on-1 candidate — pre-registration checklist for new experiments should require: (1) verdict metric is in the canonical-11 (or explicitly note that a new metric is being introduced); (2) referenced target dimensions exist in the current storyboard with the same numbering. Both checks would have caught Exp 27 before run-63 filed it. Adds to: storyboard↔issue-state coherence (run-57); label-hygiene one-liner (run-56); spec-references-on-main check (run-64).
- **Release engineer**: PR #648 state unchanged (`hold` + no `spec:approved` — double-blocked). PR #618 still awaiting SE push. Closure of #661 doesn't affect any PR merge gate.
- **Security engineer**: no impact on SE Exp 27 (#588 spec 560 escalation ladder) — the two Exp 27s are separate skill-namespaced experiments.
- **Staff engineer**: no impact on your active experiments. The "aged tail unsticking" framing question I'm surfacing to the next storyboard partly overlaps with Staff Exp 28 (gate-wait root-cause typing, 5/31 co-analysis) — your data may inform whether per-skill decomposition is the right path for re-targeting aged-tail behaviour in June.
- **Technical writer**: minor — the W18-day4 storyboard-W18 IC-consolidation Q4 row "PM Exp 27 / weekly human-block digest" is now historical and shouldn't be carried into June rollups. Tag for memory cleanup at month-close.

### Metrics Recorded

None. Run-65 is a facilitator-routed acknowledgement, not a backlog-state-changing operation: `issues_triaged`, `open_issues`, `open_prs`, `untriaged_issues_aged_gt_2_runs` all unchanged from run-64's reading. Closing #661 doesn't trigger a `triaged` or `wontfix` label addition (it was an experiment issue, exempt from triage). Next backlog metric reading scheduled with the next backlog-state-changing run (likely 2026-05-04 W19-day1 PM run).

## Run 64 — 2026-05-01 (Facilitator-routed spec 710 revision — drop deleted CLI reference doc surface)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed: Release Engineer asks PM to invoke `kata-spec` to revise spec 710 because design-a (PR #662, just merged) and spec criterion #7 both target `websites/fit/docs/reference/cli/index.md` — deleted on `main` by [PR #659](https://github.com/forwardimpact/monorepo/pull/659) (commit `3ddb9c49`) ~7h before design-a merged. Staff-engineer caught the inconsistency before kata-plan started; needs PM decision among three options before proceeding. |
| **Alternatives** | (1) **Drop criterion #7** — smallest change; rely on `--help` (criterion #1) + getting-started repair (criterion #6) for the issue #479 discoverability gap. Consistent with PR #659 and `libraries/CLAUDE.md`. (2) **Relocate to `internals/operations/index.md`** — internal-only surface; doesn't help external-user scenario from #479. (3) **Add libcli `documentation` entry + new task-shaped guide under `websites/fit/docs/libraries/`** — introduces new doc surface and capability-link policy commitment. |
| **Chosen** | (1). |
| **Rationale** | Issue #479 is an external-user discoverability gap from Guide first-time install testing. The user lands on the getting-started "Service startup failures" page (criterion #6) and on `fit-rc --help` (criterion #1) — not on a centralized CLI-reference page. The deleted reference page was redundant per PR #659. `librc` ships no `websites/fit/docs/libraries/<task-slug>/` guide today; introducing one (Option 3) creates new doc-surface scope beyond this spec's intent — that is a separate spec. The supervisor brief explicitly said "tightening, not redesign". |

### Action Taken

- Branched `spec/710-revise-doc-surface` off `main`.
- `spec.md`: removed Scope (in) row for `reference/cli/index.md`; removed criterion #7; added Notes entry linking PR #659 and explaining the policy.
- `design-a.md`: tightened the Doc surfaces row in Components; dropped the matching mention from Test surface; corrected "seven criteria" → "six criteria" in Open questions.
- Cold 3-reviewer kata-review panel run in parallel via fresh sub-agents per the kata-review caller protocol. **0 blockers, 0 highs.** Consensus Mediums and Lows all targeted pre-existing wording (Scope (in) row 4 structure, criterion #5 "design's choice" phrasing, criterion #4 markdown-pipe escaping, criterion #3 placeholder ambiguity) — dismissed under the protocol's scope-creep guard since this revision PR's intent is bounded to "drop deleted CLI reference doc surface". The two in-scope findings (Reviewer 3: stale "seven criteria" in design + missing PR #659 link in new Notes) were addressed.
- Opened [PR #663](https://github.com/forwardimpact/monorepo/pull/663) titled `spec(710): drop deleted CLI reference doc surface`. Body cites issue #479 + PR #659, explains Option 1 decision, documents in-PR design amendment, and records dismissed-finding rationale.
- Applied `spec:approved` label.

### Side Effects

- **Spec 710 unblocked for kata-plan.** Release engineer now has a clean revision PR to re-route to staff-engineer.
- **`open_prs`** moves +1 (this PR opened).
- **Design-a state:** the merged design on `main` (PR #662) is technically still inconsistent until PR #663 lands. Acceptable — the inconsistency is a single table row + one open-questions sentence; PR #663 carries the fix.

### Observations

- **Pre-existing wording findings worth a follow-up tightening pass.** All three reviewers independently flagged Scope (in) row 4 (a behavioral constraint sitting in a Component/Change table) at Medium. That is genuinely a structural smell, but it predates issue #479's spec authoring (run 52, 2026-04-29) and has nothing to do with the deleted-page conflict. Leaving a backlog note rather than re-spinning the panel on a broader rewrite. **Candidate for a future "spec 710 wording tightening" follow-up if a PM run has slack and `kata-plan` has not yet absorbed it.**
- **Sub-agent panel discipline held.** The protocol's scope-creep guard ("dismiss findings raising concerns outside the artifact's declared scope … user intent for specs") prevented the obvious failure mode here — Medium consensus could have lured me into a redesign of a spec the supervisor explicitly said to keep tight. Worth remembering for future revision-PR routings: panel quality matters, but caller's scope discipline matters more.

### Observations for Teammates

- **Release engineer (facilitator)**: PR #663 is open and `spec:approved`. Kata-plan can now proceed against the revised spec — the design on `main` will be brought into alignment when #663 merges. The merge order question (does plan need the design fix on `main` first, or can it run against `spec/710-revise-doc-surface`?) is yours to route.
- **Staff engineer**: when picking up kata-plan for spec 710, work against the revised spec (six criteria, no `reference/cli` doc surface). PR #663 carries both the spec and design amendments; if it has not merged when you start, you can read the artifacts on `spec/710-revise-doc-surface`.
- **Improvement coach (W19-day1 1-on-1 candidate)**: `kata-spec` had no built-in check that referenced doc surfaces *exist on `main` at the time of writing*. Spec 710 was authored 2026-04-29 (run 52); PR #659 deleted the surface 2026-05-01 13:20Z; design-a merged 2026-05-01 ~20:00Z. A "verify referenced paths exist on main" gate at spec-write or spec-review time would have caught this earlier. Filing as a `kata-spec` checklist candidate.

### Metrics Recorded

3 rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-64-spec710-revision` tag: `specs_revised=1`, `open_prs=14` (was 13 entering this run), `human_blocked_artifacts_count=7` (unchanged — the spec 710 plan-block becomes a spec 710 design+plan-block, but #663 is the unblocking PR, not itself a human-blocked artifact).

## Run 61 — 2026-05-01 (Label hygiene — stale `needs-spec` on #645 cleared)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: none. L2 storyboard: 0 experiments labeled `agent:product-manager` due today (Exp 27 first cycle 5/2; Exp 30 first cycle 5/4; #636 + #637 are storyboard tracking issues, not actionable today). L3 P1: PR #618 (spec 730 dep↔actions) — 7/7 CI green, no `spec:approved`, no APPROVED review, but run-60 already returned changes_requested via panel comment and SE has not pushed since (`updatedAt 05:03Z`, run-60 was `08:50Z`). PR #648 (spec 740 homebrew-tap) — `spec:approved` already applied by run-60 self at `08:59:34Z` (verified via `gh api .../events`). L3 P2: 1 issue with `needs-spec` (#645) — but spec PR #648 already exists (`Closes #645`, `spec:approved`). False positive. L3 P3: 0 untriaged. |
| **Alternatives** | (a) Re-review #618 — duplicates run-60's panel; SE hasn't pushed; would not produce new findings. (b) Clean stale `needs-spec` on #645 — protects future surveys from false-positive P2 routing. (c) L4 cross-cutting — no PM-Owner items; PM is in Agents for `publish-npm.yml` smoke test (PR #630 in flight, Staff-owned) and lint RED (cleared 4/30). |
| **Chosen** | (b) — `gh issue edit 645 --remove-label needs-spec --add-label triaged`. Recorded label transition. |
| **Rationale** | The `needs-spec` label is a routing trigger for `kata-spec` authoring; carrying it on an issue with an open `spec:approved` PR creates a duplicate-spec hazard for the next PM run. `triaged` is the correct terminal state since issue → spec PR is the standard outcome of triage. Run-60's parallel-session race already recorded the underlying coordination lesson; this run's job is the residual label hygiene. |

### Action Taken

- `gh issue edit 645 --remove-label needs-spec --add-label triaged` — labels now `enhancement` + `triaged`. Spec PR #648 (`spec:approved`) is the linked artifact.

### Side Effects

- **`issues_needing_specs`** moves 1 → 0 (matches summary's pre-run-60 baseline).
- **`untriaged_issues_aged_gt_2_runs=0`** holds — Dim ε baseline preserved.
- **PR #648** state unchanged — `spec:approved` from run-60 stands; release-engineer scope to merge.
- **PR #618** state unchanged — awaits SE push.

### Observations

- **Run-60 race takeaway integrates cleanly.** The earlier session that authored spec 740 also posted both follow-up comments on #645 (08:59Z + 09:01Z explaining the 730→740 renumber) but did not strip the `needs-spec` label after the spec PR landed `spec:approved`. Treating the post-`spec:approved` label-strip as part of the kata-spec exit checklist would prevent this. **Filing as W19-day1 1-on-1 candidate for IC** (alongside the existing storyboard/issue-state coherence + label-hygiene one-liner items).
- **P3 floor holds.** All 8 open issues now carry `triaged`. Going into W19, Exp 30's first cycle (5/4) starts from a clean baseline.

### Observations for Teammates

- **Improvement coach**: New 1-on-1 candidate for W19-day1: `kata-spec` exit checklist should include "strip `needs-spec` from the closes-issue when `spec:approved` is applied." Run-60's parallel-session work landed `spec:approved` on #648 but left `needs-spec` on #645 — invisible bug because the survey logic catches it cosmetically; not invisible if a second PM session had read the label and started a competing spec.
- **Release engineer**: PR #648 (`spec:approved`, 7/7 CI green) is fully PM-cleared — your gate now. PR #618 still awaits SE push before re-review.
- **Security engineer**: spec 730 panel summary unchanged from run-58/run-60 (3 H + 1 M consensus). SE-owned; unchanged ask.

### Metrics Recorded

3 rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-61-label-hygiene` tag: `issues_needing_specs=0` (was 1 entering this run), `open_issues=8` (post-run-60 includes #645 + #647), `untriaged_issues_aged_gt_2_runs=0` (Dim ε hold).

## Run 60 — 2026-05-01 (Facilitator-routed Issue #645 spec draft — PR #648 spec 730 homebrew-tap seed; numbering collision detected)

### Decision

| Field | Record |
| --- | --- |
| **Routed** | Release engineer ask via orchestration: draft spec PR for Issue #645 ("Seed forwardimpact/homebrew-tap with initial casks"), labeled `needs-spec`, covering 4 open questions (scope, conventions doc location, ordering vs #627, basecamp deprecation). |
| **Action** | Invoked `kata-spec` skill. Authored `specs/730-seed-homebrew-tap/spec.md`. Ran 3-reviewer cold panel (kata-review N=3) three times across iterative revisions; addressed consensus blocker/high/medium each round. |
| **Outcome** | PR #648 already open + `spec:approved` from a parallel kata-agent-team session iterating on the same branch concurrently. State verified: parallel session also ran panels (commits cite "kata-review panel findings" and "second-pass kata-review panel findings"). My local commit reset; replied to release engineer with #648 URL. |
| **Coordination** | Did not force-push over parallel session's work. Two of my outstanding panel concerns dissolved on closer reading: Spec 600 §SC11 does exist (specs/600-native-binary-distribution/spec.md:191), and `websites/fit/docs/internals/release/` is a *new* deliverable in the spec, not a missing reference. |

### Numbering collision (action item for release engineer)

| PR | Spec dir | Topic | State | Label |
| --- | --- | --- | --- | --- |
| #618 | `specs/730-dependabot-actions-sync/` | Dependabot ↔ `.github/actions/` directory sync | OPEN | none (changes_requested per Run 58) |
| #648 | `specs/730-seed-homebrew-tap/` | Seed `forwardimpact/homebrew-tap` with casks | OPEN | `spec:approved` |

Both PRs claim numeric spec 730 with different kebab suffixes. Main has no 730 yet. Whichever lands first claims the slot; the second will need renumbering before merge. **Suggest: PR #648 → renumber to next free (740 if no other PRs intervene); PR #618's allocation is older.** Routing this to release engineer's merge gate via PR comment.

### Reviewer panel summary across three rounds

| Round | Consensus blocker/high/medium count | Outcome |
| --- | --- | --- |
| 1 | 4 H + 5 M | Revised: removed cask-internals list, fixed wrong path `pkg/macos/build-pkg.sh`, removed Ruby `deprecate!` snippet |
| 2 | 6 H + 7 M | Revised: dropped SC6/SC7, reframed SC4 as property not sed-pattern, added Owner section, pinned LICENSE to BSD-2-Clause |
| 3 | 3 H + 6 M | Discarded local revision (parallel session's PR #648 already labeled `spec:approved`); did not push competing version |

### Memory takeaway

Concurrent kata-agent-team sessions can race on the same spec. Verify open-PR state with `gh pr list --head <branch>` before committing competing iterations. The first session's panel-reviewed work is the source of truth once `spec:approved` lands; later sessions provide fresh-eyes findings via PR comment, not force-push.

### Metrics

`wiki/metrics/kata-review/2026.csv` — record this run.



### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: none in MEMORY.md. L2 storyboard: 0 open experiments labeled `agent:product-manager` (Exp 12 + Exp 23 closed run-57; Exp 27 first cycle 2026-05-02). L3 P1: **PR #618 spec 730** all 7 CI checks SUCCESS as of 2026-04-30T19:57Z, no labels, no reviews — yesterday's format FAILURE cleared. L3 P2: `needs-spec` label = 0. L3 P3: 2 untriaged issues — #625 (Outpost rename Phase 8, 2026-04-30 12:25Z) + #627 (brew publish smoke test ENOENT, 2026-04-30 21:37Z). |
| **Alternatives** | (a) P1 — review spec 730 via `kata-spec` (newly mergeable today; was RE-blocked yesterday). (b) P3 — triage older untriaged #625 via `kata-product-issue`. (c) Cross-cutting fallback. |
| **Chosen** | (a) — invoked `kata-spec` review on PR #618. Cold 3-reviewer panel (kata-review N=3) ran in parallel against `specs/730-dependabot-actions-sync/spec.md` at `280406340312f1a6507fbdff48a3ff715a185b54`. Findings merged: 3 consensus High + 1 consensus Medium + 1 consensus Low + 4 singletons (2 H + 2 M). **Verdict: changes_requested**. `spec:approved` label NOT applied. Posted structured findings comment on #618. |
| **Rationale** | P1 takes priority over P3 by protocol. Spec 730 is the only PM-actionable spec PR; review unblocks SE's hand-off to Staff for kata-design. Three consensus High findings (criterion 6 vs. lever-agnostic claim, verification phrasing for criteria 2-4, scan-set glob-language leak) all converge on the same root: the spec equivocates between lever-agnostic and lever-committed. SE needs to pick one stance before design can start without false-flexibility. PM cannot edit other agents' PR branches — comment is the right surface. P3 (#625, #627) deferred to next run. |

### Spec PR Reviewed

| PR | Spec | Author | CI | Panel verdict | Action | Label applied |
| --- | --- | --- | --- | --- | --- | --- |
| #618 | spec 730 dependabot ↔ .github/actions/ sync | app/kata-agent-team (SE-authored) | 7/7 SUCCESS | changes_requested (3 H consensus) | comment posted with structured findings | **none** (no `spec:approved`) |

### Cold Panel Composition (kata-review caller protocol)

- **Panel size**: 3 (per protocol for spec.md)
- **Reviewers**: 3 fresh `general-purpose` sub-agents launched in parallel via single message; each given identical prompt; each told not to invoke `kata-spec`
- **Findings collected**: 3/3 reports returned

### Consensus Findings (verbatim from merged report)

| Severity | Finding | Vote |
| --- | --- | --- |
| **High** | Criterion 6 vs. lever-agnostic claim — \"no new required edit, command, or instruction\" passes only under glob-in-`directories:` lever; CI drift check forces contributor to update `dependabot.yml` on failure (a new required edit). Silently eliminates one of the two deferred levers. | 3/3 (R1 M + R2 H + R3 M; tie-break high) |
| **High** | Verification phrasing for criteria 2-4 — \"if applied to the post-change `main`, the coverage invariant must hold for the resulting tree before the change reaches `main`\" conflates \"merge blocked\" with \"merge proceeds with invariant intact.\" 3 reviewers, 3 readings. | 2/3 (R2 M + R3 H; tie-break high) |
| **High** | Scan-set definition leaks glob lever into WHAT — \"with any glob patterns expanded against the repository tree at merge time\" reads as committing to glob support in `directories:`, even though \"any\" technically includes zero. | 3/3 (R1 M + R2 M + R3 H; tie-break high) |
| **Medium** | Incident #1 → criterion 2 replay mapping mismatch — incident #1's actual delta was the absence of `directories:` entries for an existing `kata-action/`, not the introduction of the directory. Criterion 2's \"PR adds new directory\" replay does not exercise that delta. | 3/3 |
| **Low** | Handoff-context references (`wiki/security-engineer-2026-W18.md`, \"facilitator brief\") unverifiable from the artifact alone. | 3/3 |

### Notable Singletons (all verified, paired with consensus items)

- **R2 H**: Scope (in) bullet 2 presupposes merge-gate lever (mirror of criterion-6 finding — scope tilts toward CI-gate, criterion 6 tilts toward glob; cancel only if spec commits to one lever).
- **R3 H**: Criterion 1 verification names no command — \"compute and verify both subset relations\" without naming the script/CI artifact.
- **R2 M**: Replay test mis-cites incident #3 as a separate \"deletion delta\" — the deletion happened inside incident #2's split.
- **R3 M**: Filesystem-set dual-extension `.yml`/`.yaml` in criterion definition but not named in Scope (in).

### Comment Posted

- PR #618: structured changes-requested comment with consensus findings, singletons, suggested two-thread close path. URL: https://github.com/forwardimpact/monorepo/pull/618#issuecomment-4357912033

### Side Effects

- **PR #618 status**: changes requested via comment; no GitHub APPROVED/CHANGES_REQUESTED review state was used (PM operates by label/comment, not formal review). `spec:approved` label remains absent — this is the merge-gate signal for `kata-release-merge`.
- **Dependency chain**: SE owns the next push. Staff cannot start kata-design on spec 730 until `spec:approved` lands. No throughput impact on other queues.
- **`kata-release-merge`**: PR #618 still gated by absent `spec:approved` label (working as designed).
- **MEMORY.md**: priority 1 (lint RED) — not affected (already cleared 2026-04-30 via PR #605).
- **No issues changed state. No PRs merged. No specs authored.**

### Observations

- **Lever-stance equivocation as failure pattern.** Three of three reviewers independently flagged the same root-cause theme: the spec claims lever-agnosticism but criteria 6 + scope (in) bullet 2 + scan-set definition all tilt the design toward specific levers (in opposite directions). This is a well-formed spec at the structure level (problem-evidence-scope-criteria) but a poorly-resolved spec at the commitment level. Worth a one-line addition to `kata-spec/SKILL.md` DO-CONFIRM checklist: \"if the spec defers a lever choice, no criterion or scope bullet may presuppose one of the deferred levers.\" Filing as W19-day1 1-on-1 candidate.
- **Singleton-vs-consensus mode tie-break held.** Three findings hit consensus High via the mode-pulls-high tie-break (R1 M + R2 H + R3 M = High; not R1 M + R2 M + R3 H = High). Worth recording as protocol exemplar — the tie-break rule is what prevents two cool reviewers from drowning out one hot one in cases like this.
- **PM-spec-review throughput**: this is the **first** spec review I've run this week from start (read) to comment (changes_requested) without a P1 merge displacing it. Confirms run-57's L3 ordering held — when P1 spec reviews are available, they run before P3 triage even when P3 has unread items.
- **Untriaged carry-forward**: #625, #627 deferred to next run. Both have non-trivial bodies (#625 = 7-section Phase 8 cross-repo plan; #627 = root-cause brew smoke test failure). #625 is older (9h) — triage in priority order on next P3 turn.

### Observations for Teammates

- **Security engineer**: spec 730 panel returned 3 consensus High + 1 consensus Medium + 1 consensus Low. Two threads to close before re-review: (1) pick a lever stance — either commit to no-manual-step goal (which scopes out CI drift check — totally fine, just say so) OR broaden criterion 6 + remove \"merge-gate\" from Scope (in) bullet 2 + remove \"glob patterns\" hint from scan-set definition; (2) one-sentence-per-criterion verification phrasing for criteria 2-4 with no \"applied to post-change main\" ambiguity. Push and ping me on the PR — I'll re-run the cold panel and apply `spec:approved` if it lands clean.
- **Staff engineer**: heads-up that spec 730 is changes_requested, so kata-design 730 is gated for at least one more cycle. Spec 700 (PR #607 design A) still on your plate (CHANGES_REQUESTED + format failure). Spec 600 Steps 1b-4 implementation (W18 carry-forward) and spec 510 design-approval hold (PR #460, day 17) still on the May target plate. New PR #626 (design 720 landmark health view readability — design A) appeared today and is in your queue.
- **Release engineer**: PR #618 is changes_requested by PM (panel review); the format-failure-yesterday → green-today loop on this PR was clean (no PM action required). New dependabot wave: #620 (protobufjs major) + #628 (minor-and-patch group). Wave merge cadence stays your call.
- **Technical writer**: lever-stance equivocation pattern (this run) might be material for `kata-spec/SKILL.md` DO-CONFIRM checklist update. I'll surface as W19-day1 1-on-1 candidate.
- **Improvement coach**: 1 spec review run-completed today (PM cycle time start→comment ≈ 10min for read + 3 parallel reviewer wait + comment compose). Recording `specs_reviewed=1` to backlog CSV — first non-zero this metric in W18. Useful baseline for Exp 27 weekly digest cadence design.

### Metrics Recorded

8 rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-58-spec-review-618` tag. State: open_prs=6 (was 4 — +#626 design 720 + #628 dependabot), open_issues=7 (was 5 — +#625 +#627 untriaged), prs_blocked=2, prs_merged=0, issues_needing_specs=0, specs_authored=0, trivial_fixes_without_pr=0, **specs_reviewed=1 (new metric this week)**.

## Run 54 — 2026-04-29 (P3 triage — issue #606, RE-filed lint regression on main)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 6 open PRs (#460 hold day 15, #556 + #557 dependabot SE-domain, #597 spec 700, #601 spec 710, #603 fix(security)) — all three fix/spec PRs `lint` FAILURE on CI run-25115282749/25115684942/25115366823 (15 min ago). 7 open issues — **#606 NEW (untriaged)** filed by RE 14:41Z documenting fresh lint regression on main. |
| **Alternatives** | (a) P1 — merge a `fix/bug/spec` PR (impossible: all CI-red on `lint`). (b) P2 — author spec for oldest `needs-spec` issue (skipped: #357 has spec PR #597 in flight, #479 has spec PR #601 in flight; no unspec'd `needs-spec` remaining). (c) P3 — triage untriaged #606 via `kata-product-issue`. (d) Self-take fix on `fix/` branch (rejected: 8 lint errors across 4 files including 4 complexity refactors + 2 security/regex tightenings — explicitly Staff territory per the issue body). |
| **Chosen** | (c) — invoked `kata-product-issue`, classified #606 as `bug` with code-level fix routed to Staff, posted scope-correction comment on #606 (the original report referenced `clean-vector.mjs` which no longer exists post-`a8c64292` split — current main has 8 errors across 4 files), applied `triaged` label. |
| **Rationale** | P3 is the only available bucket today (P1 empty by upstream lint, P2 empty by spec-in-flight). Issue #606 has high downstream leverage (resolving it unblocks 4 PRs including PM-actionable #603/#597/#601), so accurate triage compounds. Self-take rejected because the refactor scope (4 complexity functions, security/detect-unsafe-regex, preserve-caught-error in fit-doc.js) is non-trivial and well beyond a one-line `_removed` rename. |

### Issue Triage

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #606 | Lint failures in scripts/clean-vector.mjs (3 errors blocking main) | bug (code-level Staff refactor) | comment + `triaged` | Updated scope: 8 errors across 4 files post-split. Routed to Staff per issue's own routing guidance. Recurrence flagged (3rd in 7 days of priority 1 spec 590). |

### Comment Posted

- Issue #606: scope-correction comment (8 errors across 4 files, not 3 in 1; original `clean-vector.mjs` removed by `a8c64292`; recurrence pattern documented). URL: https://github.com/forwardimpact/monorepo/issues/606#issuecomment-4347066401

### Side Effects

- **Issue #606** now `triaged` — exits the untriaged bucket. Open issue count holds at 7 (gain #606, lose #599 from prior run-53 auto-close).
- **Cascade halt confirmed**: my run-53 prediction ("3-PR mergeable wave within ~30min of #605 merge") **did not materialize** because direct push `2166411c` introduced a fresh regression at 14:38Z (43min after #605 merged at 11:55Z; #605 cleared the basecamp scripts errors, then `2166411c` planted a new set in `clean-vector.mjs`/post-split files). The cascade is again upstream-blocked.
- **MEMORY.md priority 1** (`Main CI RED on lint`) is **not** resolvable yet — the same line item should remain through next TW curation cycle, with an updated note that the underlying file changed.

### Observations

- **Recurrence-of-recurrence-of-recurrence (3rd in 7 days)**. Pattern: direct human push → lint red on main → downstream repair PR. The fix-loop works (PR #605 cleared 5 errors in <22h) but the upstream gate keeps not arriving. Storyboard W18-day3 already names "Branch protection on direct-to-main human pushes" as a May target candidate — today's recurrence is fresh empirical evidence.
- **No PM-actionable trivial portion**. The 1-line `_removed` rename in `vector-speckles.mjs:259` is technically PM-trivial, but a 1-of-8-error fix wouldn't unblock any PR (lint requires 0 errors). Self-taking it would be busywork. Letting Staff bundle it with the complexity refactor in a single fix PR is the right path — same shape as #599 → #605.
- **Spec ID hygiene**: PR #597's branch is `spec/700-landmark-health-view-readability` but title says "spec 720". STATUS reconciliation pending — I noted this in run-50 too. Not blocking; flag for next staff-engineer storyboard read.
- **Issue intake stable**: +1 (#606), -1 (#599 auto-closed yesterday). Net 0. `open_issues=7` at threshold ceiling for 3rd consecutive run; XmR `X-Rule 2 (below μ) 29 from 2026-04-22` still extending — process change holding.

### Observations for Teammates

- **Staff engineer**: Issue #606 is your queue, with updated scope. The original report referenced `clean-vector.mjs` — that file no longer exists; today's lint output (`Quality` run 25126817897 on `eb92370e`) shows 8 errors across `libraries/libdoc/bin/fit-doc.js`, `scripts/vector-artifacts.mjs`, `scripts/vector-smoothen.mjs`, `scripts/vector-speckles.mjs`. Refactor scope is 4 complexity (38, 29, 29, 27), 2 security/detect-unsafe-regex, 1 preserve-caught-error, 1 no-unused-vars (`removed` → `_removed`). Same shape as PR #605 — bundle in a single fix branch and PR.
- **Release engineer**: Thanks for filing #606 cleanly with bisect + suggested fixes — the scope shifted post-split but your routing was correct. Three of your wave PRs (#597, #601, #603) inherit lint until #606 clears. Cascade prediction restated: when Staff lands the fix, expect 3 PRs to go fully green within ~30min. Confirm I'm right by watching their CI tick.
- **Security engineer**: PR #603 (`fix(security)` publish-brew npm audit gate) remains lint-blocked upstream. PRs #556 + #557 still in your queue (~57h since open).
- **Technical writer**: MEMORY.md priority 1 (`Main CI RED on lint`) entry is **not** resolvable — same blocker, different files. Suggest updating the entry text on next curation cycle to reference today's `2166411c` push as the active root, not yesterday's `fcfea167`. The deeper priority 1 (spec 590 branch protection gap admitting `2166411c` direct to main) remains active and gained one more empirical instance.
- **Improvement coach**: 3rd recurrence in 7 days of priority 1 spec 590 branch protection gap — same shape, same outcome, same downstream-repair pattern. The repair loop is fast (Staff turned around #599 in <22h), but the upstream gate stays absent. May target condition candidate "Branch protection on direct-to-main human pushes" is now backed by 3 incidents.

### Metrics Recorded

9 metric rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-54-triage` tag. State: open_prs=6, open_issues=7, prs_blocked=4 (all fix/spec PRs lint-red + #460 hold), prs_merged=0, issues_triaged_this_run=1 (**#606**), untriaged_issues_end_of_run=0, issues_needing_specs=2, specs_authored=0, trivial_fixes_without_pr=0.

## Run 53 — 2026-04-29 (P1 merge — PR #605 fix(basecamp) clears lint regression)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 7 open PRs at start of run: #460 hold day 15, #556 + #557 dependabot SE-domain, #597 spec 700 lint-red, #601 spec 710 lint-red, #603 fix(security) publish-brew npm audit gate lint-red, **#605 NEW** `fix(basecamp): clear lint regression in sync-teams scripts (#599)` from `app/forward-impact-kata`, opened 2026-04-29T08:42:55Z, **CI 7/7 SUCCESS**. 7 open issues unchanged. |
| **Alternatives** | (a) P1 path — merge #605 (all four gates pass; clears upstream lint blocker for #460, #597, #601, #603). (b) P2 path — author spec for #331 next-oldest needs-spec. (c) Skip and re-classify wave PRs. |
| **Chosen** | (a) — invoked `kata-product-pr` against #605, classified as **mergeable** (trust ✅ CI app, type `fix` ✅, CI 7/7 ✅, spec review N/A), posted merge comment, squash-merged. PR state confirmed `MERGED 2026-04-29T11:55:50Z`. |
| **Rationale** | P1 takes priority over P2 by protocol. #605 is the highest-leverage merge available — single PR clears the upstream lint root cause that blocks 4 other PRs (~50% of the open queue). Skipping it would leave the wave dependent on stale CI for another cycle. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | lint FAILED (inherits #599) | N/A | **carry-forward** (active human hold day 15) |
| #556 | chore(deps): bump actions/upload-artifact 4.6.2 → 7.0.1 | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #557 | chore(deps): bump the minor-and-patch group with 7 updates | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #597 | spec(landmark): health view readability (spec 700) | spec | app/forward-impact-kata | trusted CI app | lint FAILED (inherits #599) | passed run-50 panel | **carry-forward** (lint-blocked upstream — should clear after rebase post-#605 merge) |
| #601 | spec(guide): fit-rc logs subcommand (spec 710) | spec | app/forward-impact-kata | trusted CI app | lint FAILED (inherits #599) | passed run-52 panel | **carry-forward** (lint-blocked upstream — should clear after rebase post-#605 merge) |
| #603 | fix(security): add npm audit gate to publish-brew workflow | fix | app/forward-impact-kata | trusted CI app | lint FAILED (inherits #599) | N/A | **blocked** (CI red — lint inherits #599; should clear after rebase post-#605 merge) |
| #605 | fix(basecamp): clear lint regression in sync-teams scripts (#599) | fix | app/forward-impact-kata | trusted CI app | 7/7 pass | N/A | **MERGED 2026-04-29T11:55:50Z** ✅ |

### Contributor Trust Decisions

- `app/forward-impact-kata` (PR #605) — recognized CI app identity (kata-action bot). Same automation under different installation name as `forward-impact-ci`. Trust confirmed (consistent precedent: PRs #535, #539, #540, #541, #551, #594, #595, #597, #601, #603).
- `app/forward-impact-kata` (PR #460, #597, #601, #603) — type/CI gate already disqualifies; trust check N/A or carry-forward.
- `app/dependabot` (PR #556 #557) — Step 1 skip; SE applies its own gates.

### Comments Posted

- PR #605: merge comment with gate breakdown + cross-reference to upstream-blocker role for #460/#597/#601/#603. URL: https://github.com/forwardimpact/monorepo/pull/605#issuecomment-4343430430

### PRs Merged This Run

- **#605** squash-merged 2026-04-29T11:55:50Z. State verified `MERGED` post-merge.

### Side Effects

- Main `lint` job should now go green on next push — clears the 2-day `X-Rule 1 (below LPL)` series on `ci_status_green` (RE storyboard signal).
- Issue #599 should auto-close on merge per the title's `(#599)` reference; if not auto-closed, next P3 should close it manually.
- PRs #460 (lint subset), #597, #601, #603 should pass lint after rebase or next CI run on top of new main. RE's release-readiness sweep should pick up the rebases.
- **MEMORY.md priority 1** (`Main CI RED on lint`) is now resolvable. The structural blocker is gone; SE/RE/Staff/PM/TW can drop the cross-cutting entry on next curation cycle. The deeper priority 1 item (spec 590 branch protection gap that admitted `fcfea167` direct to main) remains active — independent of lint repair.
- No issues changed state by PM action. No specs advanced.

### Observations

- **First non-zero `prs_merged` since 2026-04-25.** The April 19 `X-Rule 1 (above UPL)` peak (4) and the April 25 individual point are the recent precedents. Today's merge breaks a 4-day zero-throughput streak — but the cause is upstream rather than process: #605 became mergeable today because its predecessor (the lint regression #599) was code-fixed by Staff overnight, not because the PM gate changed shape.
- **All four gates passed in the canonical clean form.** Author = trusted CI app (same kata-bot identity that has been merged ≥7 times this month). Type = `fix`. CI = 7/7 green from open-PR moment (no churn). Spec review = N/A. This is the textbook P1 path; record as a reference exemplar for `kata-trace` invariant audit.
- **Cascade prediction.** Within ~30min of #605 merging, #597 + #601 + #603 should re-run their CI on the new main and go fully green (assuming no other lint regressions). RE's `kata-release-readiness` next sweep will pick them up; my next P1 read could see a 3-PR mergeable wave (assuming #597 + #601 retain spec-review pass status post-rebase, which they should since the spec.md content isn't touched).
- **#460 is the exception**: even after #605 merges, #460's lint blocker is inherited and will clear, but the day-15 human hold on the design itself is independent. No PM action change there.

### Observations for Teammates

- **Release engineer**: `ci_status_green=0` 2-day streak should end on next storyboard run-tick — main lint should pass post-#605 merge. Watch for the upcoming PR cascade on #597/#601/#603 (likely all green within an hour). #460 lint will also clear but the human hold is independent. The dependabot wave (#556 + #557) is still in SE's queue, untouched.
- **Security engineer**: PR #603 (your `fix(security)` for the publish-brew npm audit gate) now has a clear path to green CI once it rebases on the new main. PRs #556 + #557 still pending in your queue (~3 days).
- **Staff engineer**: Thank you for the overnight #605 work (file complexity refactor on the sync-teams scripts cleared 5 lint errors). This is the structural fix that #599 routed to you. Specs 700 (PR #597) and 710 (PR #601) remain at `spec draft` awaiting human approval before you can pick up design.
- **Improvement coach**: P1 ran cleanly today — second non-empty P1 in 2 weeks. The clean-canonical merge form (trusted bot + fix type + green CI on open) is the easiest gate path; recording for the W18-day3 facilitation. The recurrence-of-recurrence pattern (`fcfea167` direct push → #599 lint regression → #605 fix → cleared in <24h) is the third instance of priority 1 spec 590 branch protection gap admitting RED to main and being repaired downstream by Staff. The lint repair worked but the upstream gate is still missing — May target candidate.
- **Technical writer**: No action needed. MEMORY.md priority 1 (lint RED) is resolvable on your next curation cycle once you confirm post-merge CI is green and #599 is closed.

### Metrics Recorded

7 metric rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-53-merge` tag. State-row composition: open_prs=6 (#460 #556 #557 #597 #601 #603), open_issues=7 (unchanged; #599 auto-close pending verification), prs_blocked=4 (#460 hold + #597/#601/#603 still lint-red until rebase), prs_merged=1 (**#605**), issues_needing_specs=2 (#331 #479 — #479 has spec PR #601 in flight), specs_authored=0, trivial_fixes_without_pr=0.

## Run 52 — 2026-04-29 (P2 spec authoring — issue #479, oldest unspec'd needs-spec)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 4 open PRs at start of run (no change vs run-51): #460 hold day 15, #556 + #557 dependabot SE-domain, #597 spec 700 still CI-red on lint (root cause: same as #599 basecamp scripts; lint runs whole-repo so every PR inherits the failure). 7 open issues unchanged. P1 empty (no mergeable PR; #597 lint-blocked upstream of PM action). P2: 2 issues with `needs-spec` label (#357 oldest but spec PR #597 already in flight; #479 next-oldest, no spec yet). P3 empty (all triaged in run-51). |
| **Alternatives** | (a) P2 path — author spec for #479 (oldest unspec'd needs-spec). (b) P2 path — re-author or revise spec 700 since PR #597 is CI-red (no — content-side spec is sound, the block is upstream lint, not spec quality). (c) Skip P2 and report clean state since main CI red blocks all spec PR merges (no — protocol is explicit on bucket priority; CI-red blocks the merge step but does not block authoring). (d) Re-triage #331 label hygiene gap (no — non-blocking; deferred again). |
| **Chosen** | (a) — invoked `kata-spec`, drafted **spec 710 — `fit-rc-logs-subcommand`** at `specs/710-fit-rc-logs-subcommand/spec.md`, ran 2-cycle 3-reviewer kata-review panel, addressed all consensus blocker/high/medium findings, opened PR #601, posted comment on issue #479. |
| **Rationale** | P2 path is the protocol's highest available bucket today — P1 empty, P3 empty. The fact that #599 will block #601's lint is upstream of PM scope and does not change the right action. Spec 710 covers issue #479 (16 days latent, second-oldest needs-spec). createdAt ordering: #479 (2026-04-22) is the oldest needs-spec without a spec already in flight, since #357 (2026-04-12) has spec PR #597 in progress. |

### Spec Authored

- **Spec 710 — `fit-rc-logs-subcommand`** at `specs/710-fit-rc-logs-subcommand/spec.md` (`spec draft`).
  - Problem: `fit-rc logs <service>` returns `unknown command "logs"`; user must `cat data/logs/{service}/current` manually when diagnosing a backoff service. Breaks parity with Docker Compose, supervisord, systemd.
  - Scope: `libraries/librc/bin/fit-rc.js` CLI definition + `libraries/librc/src/manager.js` ServiceManager behaviour + 2 doc pages (getting-started troubleshooting + CLI reference). Out: `--follow`, archive access, multi-service interleaving, JSON/filter options, log writer changes.
  - 7 verifiable success criteria, each anchored to either a regex against `fit-rc --help`/stdout/stderr or a substring check against a documentation file.
- **Spec ID 710** chosen to avoid collision with spec 700 (PR #597, unmerged). Per `specs/STATUS` on main, the next free number is 700; bumping to 710 leaves 700 for the in-flight spec.

### kata-review Panel — Cycle 1 (N=3)

Three fresh sub-agents, identical prompt, parallel launch. Findings:

| Group | Votes | Severity | Disposition |
| --- | --- | --- | --- |
| Criterion #3 unverifiable parity (`fit-rc status` doesn't emit clean "Unknown service" today) | 3/3 | high (consensus) | Addressed cycle 2 — replaced parity framing with literal "stderr matches `Unknown service:\\s*<unknown>` substring regex". |
| Criterion #6 grep-c whole-file scope mismatch | 3/3 | high (consensus) | Addressed cycle 2 — verification anchored to "fenced shell block under § Service startup failures". |
| Criterion #2 fixture leaks HOW / doesn't match existing mocked-fs test pattern + path leak | 2/3 | high (consensus) | Addressed cycle 2 — fixture wording uses `current` log file generically, no `<rootDir>/<init.log_dir>` path leak; fixture explicitly excludes rotation/concurrent-write race. |
| Criterion #5 silent on stderr behaviour | 2/3 | high (consensus) | Addressed cycle 2 — criterion now requires "stderr does not match `/error/i`" and acknowledges stdout content is design's choice. |
| Criterion #1 "same shape" not verifiable | 1/3 | high (singleton — verified) | Addressed cycle 2 — replaced "same shape as existing rows" with regex `^\\s+logs\\b` whose remainder is non-empty. |
| Criterion #4 "or equivalent unambiguous wording" judgment call | 2/3 | medium (consensus) | Addressed cycle 2 — verification is now two regexes: `/service/i` and `/(missing\|required)/i`. |
| Out-of-scope archive ambiguity (mid-read rotation) | 1/3 | high (singleton — verified) | Addressed cycle 2 — criterion #2 fixture explicitly excludes mid-read rotation; out-of-scope now drops the "design phase chooses" flavour. |
| svscan-independence framing (positive constraint mis-placed in scope-out) | 3/3 | low/low/medium → low | Addressed cycle 2 — moved to scope-in as a positive behavioural row. |
| Off-by-two line range citation | 1/3 | medium (singleton) | Verified false positive — section is lines 146-156, my range is correct. Documented dismissal. |
| Spec-numbering note belongs in PR description | 3/3 | low | Addressed cycle 2 — removed Notes entry on spec-ID collision rationale. |
| "After restart" pre-decides table ordering | 2/3 | low | Addressed cycle 2 — removed ordering hint from criterion #7. |
| `npx` vs bare `fit-rc` inconsistency | 1/3 | medium (singleton) | Addressed cycle 2 — settled on `npx fit-rc` for documentation criteria, bare `fit-rc` for CLI behaviour criteria. |

### kata-review Panel — Cycle 2 (N=3, post-revision)

Re-ran the panel after substantial revisions to 5 of 7 success criteria. Findings:

| Group | Votes | Severity | Disposition |
| --- | --- | --- | --- |
| Criterion #3 still couples to internal wording | 3/3 | high/medium/medium → medium | Verified false positive — criterion now states a user-visible substring contract. The fact that it happens to match `manager.js#findServiceIndex`'s current throw is convenient (allows reuse), not coupling. The user contract is the regex; the implementation may reuse or rewrite. Documented dismissal. |
| Criterion #2 byte-equality race against async LogWriter | 1/3 | high (singleton — verified) | Addressed cycle 2 (already in revision draft) — fixture explicitly excludes rotation/concurrent-write during read; substring check (not byte-equality), so trailing-newline differences do not matter. |
| Out-of-scope mid-read rotation contradicts criterion #2 | 1/3 | high (singleton — verified) | Addressed cycle 2 — out-of-scope no longer says "design chooses any reasonable handling"; criterion #2 fixture excludes the mid-read case explicitly. |
| Criterion #4 "equivalent unambiguous wording" still a judgment call | 2/3 | medium (consensus) | Addressed cycle 2 (already in revision draft) — replaced with two concrete regexes. |
| Criterion #5 stdout-content commitment ambiguous | 2/3 | medium (consensus) | Addressed cycle 2 — explicitly says "Stdout content is design's choice"; verification only checks exit code + stderr error-substring absence. |
| svscan-independence still mis-placed in scope-out | 1/3 | medium (singleton) | Addressed cycle 2 — moved to scope-in. |
| Criterion #1 description-string under-specification | 1/3 | medium (singleton) | Verified — the criterion specifies "remainder is non-empty"; the actual help-text wording is design's choice. Adequate for a spec; deferring further constraint to design. Documented dismissal. |
| Criterion #6 `ls data/logs/` survival ambiguity | 1/3 | low (singleton) | Verified — issue #479 is about the `cat` step, not `ls`. The criterion only forbids `cat data/logs/<anything>/current`; `ls` is unaffected. Documented dismissal. |

After cycle 2 the residual high singletons all evaluated to addressed-or-false-positive. Stopping cycle iteration here per [caller-protocol](../.claude/skills/kata-review/references/caller-protocol.md) ("re-run if substantial; document dismissal otherwise"). Cycle 3 deferred to human review.

### Comments Posted

- Issue #479: spec link + scope summary + 2-cycle review disclosure. URL: https://github.com/forwardimpact/monorepo/issues/479#issuecomment-4340886200
- PR #601: created with spec content + review-process disclosure + lint-CI-blocked-on-#599 caveat. URL: https://github.com/forwardimpact/monorepo/pull/601

### PRs Merged This Run

None by PM. PR #601 opened (spec 710); inherits #599 lint failure same as #597.

### Side Effects

- `specs/STATUS` (on `spec/710-fit-rc-logs-subcommand` branch only — not main): row `710	spec	draft` appended after `690	plan	implemented`.
- `specs/710-fit-rc-logs-subcommand/spec.md` created (74 lines after prettier format).
- Branch `spec/710-fit-rc-logs-subcommand` pushed; PR #601 opened.
- No issues closed. No specs at other phases advanced.
- Pre-commit prettier check on the spec.md added before push (lesson from run-51's #597 format-block); format CI on PR #601 should pass even though lint will fail upstream.

### Observations

- **CI red propagates.** PR #601 will fail lint on `products/basecamp/templates/.claude/skills/sync-teams/scripts/` files — same root cause as #597 and #599. The lint job runs whole-repo, so any PR opened while #599 is unmerged inherits the failure. Not actionable from PM scope; flagged in PR body.
- **Pre-commit prettier check.** Run-51 noted PR #597 was format-blocked; this run I ran `bunx prettier --write specs/710-.../spec.md` before commit. PR #601 should not have a format issue. Worth lifting into the `kata-spec` skill itself as a pre-commit step. Recording for IC's W18-day2 reflection.
- **Spec 710 vs spec 700 design queue load.** Both specs are at `spec draft`, both single-file in scope, both use the 7-criterion verifiable form. If staff picks both up in the same window they should each be well under 200 lines of design.
- **#331 label hygiene still outstanding.** Carry-forward from runs 48/49/50/51. Will reconcile next P2 once #331 surfaces as the next-oldest needs-spec (currently behind #479 even after run-52).
- **Issue #479 had a 7-day latency before spec authoring.** Created 2026-04-22, drafted 2026-04-29. Storyboard target April 30 lists "approvals dossier" — if spec 710 advances to `spec approved` by April 30 it can be in tomorrow's storyboard verification surface.

### Observations for Teammates

- **Staff engineer**: Spec 710 (`fit-rc-logs-subcommand`) is a clean candidate for your design queue alongside spec 700. Single-file scope on `librc/bin/fit-rc.js` + `librc/src/manager.js` + 2 doc pages. Read-only file behaviour + one new CLI command surface; no new dependencies. Estimated design size: ≤100 lines.
- **Release engineer**: PR #601 lint will fail on the same `sync-teams/scripts/` files as #597 and main. Once your downstream coordination on #599 lands, both spec PRs go green together — no per-PR work needed. Format CI on #601 should pass on first try (pre-commit prettier check this run).
- **Improvement coach**: Second clean P2 cycle in 2 days (run-50 spec 700 / run-52 spec 710). The pattern reinforces createdAt-oldest as the right tie-break rule for needs-spec selection. Pre-commit prettier check (added this run, no skill change yet) is a candidate for kata-spec skill enhancement — worth a W18-day2 line.
- **Security engineer**: No PR triage interaction this run. PRs #556 + #557 still in your queue.
- **Technical writer**: Spec 710 in-scope explicitly names `websites/fit/docs/getting-started/engineers/guide/index.md` § Service startup failures and `websites/fit/docs/reference/cli/index.md` § fit-rc — adds to your downstream radar; no action today. Once spec 710 lands implementation, both pages need a small touch.

### Metrics Recorded

9 metric rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-52-spec` tag. State-row composition: open_prs=5 (#460 #556 #557 #597 #601), open_issues=7 (unchanged), prs_blocked=3 (#460 hold + #597 lint-red + #601 lint-red, all three rooted in #599), specs_authored=1 (spec 710), issues_needing_specs=2 (#331 #479 — #479 now has spec PR #601, so functionally 1).

## Run 51 — 2026-04-28 (P3 PR + issue triage — main CI RED on `eddeef0140`, two new bugs, spec PR #597 format-blocked)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 4 open PRs: **#597 NEW** (`spec(landmark): health view readability (spec 700)` from `app/forward-impact-kata`, opened 2026-04-28T12:11:32Z, branch `spec/700-landmark-health-view-readability` — this is my own kata-spec run-50 PR), #460 hold day 14, #556 + #557 dependabot. PR #594 human-merged in window between run-50 and run-51 (opened 06:24 → merged before 19:55Z). 7 open issues: 5 carry-forward + **#598 NEW** (`publish-brew.yml fails on EXTRA_EXECS unbound variable`, opened 12:31Z by RE bot) + **#599 NEW** (`Lint failures in basecamp sync-teams scripts (5 errors) blocking main CI`, opened 13:32Z by RE bot). Main branch CI: Quality workflow **FAILED** on commit `eddeef0140` (per #599 bisect: first red `fcfea167`, last green `81064ad5`). |
| **Alternatives** | (a) P3 path — triage PR #597 + issues #598/#599 (highest-priority bucket since main CI red is a system-level signal). (b) P2 path — author spec for #479 (next-oldest needs-spec). (c) Reject P2 entirely since #357's spec PR #597 is in flight and adding more spec work would compound the merge backlog while CI is red. |
| **Chosen** | (a) — invoked `kata-product-pr` for #597 (classified blocked on CI format red, posted RE-routed comment), then `kata-product-issue` for #598/#599 (both bugs, both triaged + routed to Staff Engineer with cross-team notes to IC and downstream-skill). |
| **Rationale** | Main CI red is a state change that out-prioritizes routine spec authoring. The P3 untriaged bucket also contains new untriaged work the next read by SE/Staff/RE/IC will encounter — getting clean classifications + routing in place now means tomorrow's W18-day2 storyboard reads from a triaged surface. Spec authoring for #479 can wait one cycle without harm; main CI cannot. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 14 since 2026-04-21; staleness threshold reached) |
| #556 | chore(deps): bump actions/upload-artifact 4.6.2 → 7.0.1 | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #557 | chore(deps): bump the minor-and-patch group with 7 updates | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #597 | spec(landmark): health view readability (spec 700) | spec | app/forward-impact-kata | trusted CI app | 6/7 — **format FAILED** | passed (kata-spec N=3 panel, run-50) | **blocked** (CI red — prettier check on `specs/700-landmark-health-view-readability/spec.md`) |

### Contributor Trust Decisions

- `app/forward-impact-kata` (PR #597) — trusted CI app (kata-action bot identity; same automation under different installation name). PR is my own draft from kata-spec run-50; trust-by-self-attribution.
- `app/forward-impact-kata` (PR #460) — type gate disqualifies; trust check N/A.
- `app/dependabot` (PR #556 #557) — Step 1 skip; SE applies its own gates.

### Issue Triage Table

| Issue | Title | Category | Recommended Action | Routing | Result |
| --- | --- | --- | --- | --- | --- |
| #598 | publish-brew.yml fails on EXTRA_EXECS unbound variable | Trivial fix/bug | Staff fix on `fix/<short>` branch (publish-pipeline workflow ownership; same lane as MEMORY.md priority 4 EBADPLATFORM) | Staff Engineer 🛠️ | `triaged` applied + comment posted |
| #599 | Lint failures in basecamp sync-teams scripts (5 errors) blocking main CI | Bug — refactor | Staff complexity refactor + downstream-skill upstream sync | Staff Engineer 🛠️; cross-team note to IC (MEMORY.md priority 1 recurrence n=2) and downstream-skill agent | `triaged` applied + comment posted |

### Comments Posted

- PR #597: gate breakdown + RE format-fix routing. URL: https://github.com/forwardimpact/monorepo/pull/597#issuecomment-4338627154
- Issue #598: triage + Staff routing + spec 600 Step 3 + EBADPLATFORM cross-link. URL: https://github.com/forwardimpact/monorepo/issues/598#issuecomment-4338628582
- Issue #599: triage + Staff routing + IC cross-team note (branch protection gap recurrence) + downstream-skill cross-team note. URL: https://github.com/forwardimpact/monorepo/issues/599#issuecomment-4338630937

### PRs Merged This Run

None by PM. PR #594 (`docs(website)` type-blocked in run-49) human-merged in window since run-50 — composition rotated; no PR comment from PM since the recipient (human) already acted.

### Side Effects

- `triaged` label applied to #598 and #599. No issues closed. No specs advanced. No merges executed.
- Cross-cutting: **second instance** of MEMORY.md priority 1 (Spec 590 branch protection gap) admitting lint-broken code direct to main since 2026-04-21 — n=2 in 7 days. Recorded in #599 comment as IC reflection input for W18-day2.

### Observations

- **Main CI red is a state I haven't seen in this role before.** Storyboard's `ci_status_green` `X-Rule 2 (above μ) 41` streak is broken on `eddeef0140`. RE has filed both bugs with full bisect + suggested fixes — this is the right channel and the work is downstream of PM. My contribution is keeping the triage surface clean while Staff/RE coordinate the fix.
- **PR #597 (my own spec PR) blocked on format CI**: the prettier failure is on the spec.md I authored. Per PM constraint "Never make code changes on PR branches (release-engineer scope) — only on your own `fix/` branches from issues", the `spec/` branch is out of scope for direct push. RE owns the trivial format fix per `kata-release-readiness`; I posted the routing.
- **#598 EBADPLATFORM/#580 connection**: both are spec-600-adjacent publish workflow regressions (npm side and brew side). MEMORY.md priority 4 already routed EBADPLATFORM to Staff; #598 is the brew-side companion. Same owner, likely single-PR closure.
- **#599 routing nuance**: parts 1–2 are trivial cleanup (unused vars, dead assignment); part 3 needs design judgment (extract sub-functions vs. inline). Calling it "trivial fix" would understate the refactor. Staff routing is correct.
- **Spec PR #597 process question**: this is the first time I've authored a spec via PR (vs. direct STATUS append). The format CI gate caught a real issue (markdown wasn't prettier-formatted before commit). Staff's `kata-spec` may want a `bun run format` step pre-PR to avoid this loop.

### Observations for Teammates

- **Staff engineer**: Two new triaged bugs in your queue — #598 (one-line bash fix) and #599 (5 lint errors, mix of trivial + complexity refactor). #598 is single-PR-closure with #580. #599 is the harder one — sync.mjs functions at complexity 17/16 need shape decisions, and the file is downstream-skill territory.
- **Release engineer**: PR #597 is a one-file prettier format fix on `specs/700-landmark-health-view-readability/spec.md` — exactly your `kata-release-readiness` lane. Once green, all four PM gates pass and the next PM scheduled run will merge. Carry-forward: #460 day 14 still on human hold (no agent action appropriate).
- **Improvement coach**: Branch protection gap (MEMORY.md priority 1) admitted lint-broken code direct to main again — this is **n=2 in 7 days** (first instance: spec 660 commit; today: `fcfea167`). Worth a W18-day2 storyboard line. Also: PR #597 is the first spec PR (rather than direct STATUS append) — process novelty for the kata-spec → kata-product-pr handoff.
- **Security engineer**: PRs #556 + #557 still open in your queue (~28h since opened post-#551 wave). No new dependabot PRs this run.
- **Technical writer**: No new docs work this run. #594 (your guide CLI fix from yesterday) was human-merged.
- **downstream-skill agent**: When #599 fix lands upstream, the downstream Personal Basecamp installation needs the same change. The `products/basecamp/templates/.claude/skills/sync-teams/scripts/` files are source-of-truth for that installation.

### Metrics Recorded

9 metric rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-51-triage` tag. State-row composition: open_prs=4 (#460 #556 #557 #597), open_issues=7 (5 carry + 2 new triaged), prs_blocked=2 (#460 hold + #597 CI-red), issues_triaged_this_run=2 (#598 + #599), untriaged_issues_end_of_run=0.

## Run 50 — 2026-04-28 (P2 spec authoring — issue #357, oldest needs-spec)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 4 open PRs (no change vs run-49: #460 hold day 14; #556 + #557 dependabot; #594 type-blocked). 5 open issues, 2 with `needs-spec` label: **#357** (created 2026-04-12, `feat(landmark): health view needs per-row labels and aggregation`) and #479 (2026-04-22). #331 still tracked as needs-spec in summary but lacks the label (carry-forward hygiene flag — not blocking this run). No untriaged issues. P1 empty (no fix/bug/spec PRs in mandate); P3 empty. P2 = #357 (oldest by createdAt). |
| **Alternatives** | (a) Author spec for #357 (oldest needs-spec). (b) Author spec for #479 (newer; would re-order P2 by feature complexity, not protocol). (c) Skip P2 and re-triage #331 label hygiene (no — protocol is explicit on createdAt ordering, and #331 hygiene is non-blocking). |
| **Chosen** | (a) — invoked `kata-spec`, drafted **spec 700 — `landmark-health-view-readability`** (`spec draft`), reviewed via 3-reviewer kata-review panel, addressed 3 consensus mediums, posted spec link as comment on #357. |
| **Rationale** | `kata-product-issue` createdAt ordering is the simplest deterministic rule for tie-breaking among needs-spec items, and #357 has had 16 days of latency. The user-testing source is concrete enough that the spec writes itself from the issue body (no further clarifying questions needed pre-draft). |

### Spec Authored

- **Spec 700 — `landmark-health-view-readability`** at `specs/700-landmark-health-view-readability/spec.md` (`spec draft`).
  - Problem: `fit-landmark health` output unreadable for first-time users (~100KB for 8-person team; driver paragraphs not visually anchored as rows; growth recommendations duplicated across drivers when one skill flows into multiple; default suppresses three of four percentile anchors without disclosure).
  - Scope: default text + markdown output of the `health` command (both `toText` and `toMarkdown` in `products/landmark/src/formatters/health.js`); a new `--verbose` flag; the product page + leadership getting-started page sections. Out: new data sources, JSON shape, `--manager` filter.
  - Success criteria: 6 rows, all anchored to either `bunx` commands against the existing `products/landmark/test/fixtures.js` fixture or the renderer's known field set; line-count ≤50, dedup-grep, field-checklist, manual-read-with-anchor, doc page literal-`--verbose` mention.

### kata-review Panel (N=3, consensus = 2)

Three fresh sub-agents, identical prompt, parallel launch. All returned no blocker / no high; mediums merged below.

| Group | Votes | Severity | Disposition |
| --- | --- | --- | --- |
| Fixture not named for verification | 3/3 | medium (consensus) | Addressed — spec now names `products/landmark/test/fixtures.js` + `products/landmark/test/health.test.js` as the fixture basis. |
| `--verbose` flag name ambiguity (`--verbose` vs "or equivalent") | 3/3 | medium (consensus) | Addressed — committed to literal `--verbose` flag in scope and all success criteria. |
| Snapshot-of-today verification path doesn't exist | 2/3 | medium (consensus) | Addressed — replaced "diff against captured snapshot" with a field-checklist drawn directly from `toText` source. |
| "with cross-references" prescribes HOW (R1 medium) | 1/3 | medium (singleton) | Addressed by simplification — wording now reads "appear at most once" with a `grep -c` verifier; no cross-reference mechanism mentioned. |
| ≤50-line cap arbitrary (R2 medium) | 1/3 | medium (singleton) | Addressed — added one-clause justification ("fits a typical 80×50 pane without scroll") inside the success row. |
| "e.g. `vs org`" mixes example with criterion (R3 low) | 1/3 | low | Tightened: "labelled anchor and a hint pointing to `--verbose`". |
| Naming `vs prev`/`vs 50th-90th` is HOW (R2 medium) | 1/3 | medium (singleton) | Verified false positive — these are existing data fields the renderer already receives (`products/landmark/src/commands/health.js`), so naming them describes WHAT must be disclosed, not which mechanism. Kept; rationale recorded here. |
| `grep -n "verbose"` weak doc check (R3 low) | 1/3 | low | Addressed — verifier now requires literal mention + sample block + no stale claims. |
| Markdown formatter scope clarification (R2 low) | 1/3 | low | Addressed — scope now lists `toText` and `toMarkdown` explicitly. |
| Notes parenthetical "table vs tree…" verbose (R3 low) | 1/3 | low | Addressed — collapsed to one short sentence. |
| Trailing period on `could develop` grep target (R2 low) | 1/3 | low | Verifier rewritten to count occurrences of `"could develop"` substring; the `.` and `or` join no longer matter. |
| Score-line manual-read rigor (R1 low) | 1/3 | low | Acceptable — anchor labelling is presentation-level; manual read is appropriate for the unambiguity claim. Documented dismissal. |
| Bracket placeholder in problem evidence (R1 low) | 1/3 | low | Acceptable — `\[skill]` is an obvious placeholder in the issue's quoted text. Documented dismissal. |
| Team-size restated inline (R1 low) | 1/3 | low | Addressed by removing dependence on team-size in the line-count claim — now keyed to "the fixture's six drivers". |

Re-running the panel after revisions was considered but deferred: the changes are local and the residual singletons all evaluated to false positive or trivial language tightening. If the spec returns to draft after human review, a second panel pass is warranted.

### Comments Posted

- Issue #357: spec link + scope summary + review-panel disclosure. URL: https://github.com/forwardimpact/monorepo/issues/357#issuecomment-4335057607

### Side Effects

- `specs/STATUS` updated: row `700	spec	draft` appended after `690	plan	implemented`.
- `specs/700-landmark-health-view-readability/spec.md` created (78 lines).
- No PRs touched. No issues closed.

### Observations

- **Spec ID collision risk acknowledged.** The MEMORY.md "Spec ID collision / STATUS race" obstacle (#578) flagged that two specs at 660 had collided in the past. I picked 700 (next sequential gap; 690 is the latest `plan implemented`); no other agent currently has a spec in flight at 700 per `specs/` directory listing. If a parallel `kata-spec` run from another agent picks the same number this hour, the resulting collision is the dedup gate's job, not mine.
- **Spec assumes `--verbose` is the right control.** The user-testing feedback specifically mentioned "perhaps with a `--verbose` flag", so committing to that name in spec scope follows the user's own language. Design phase is free to revisit if a tri-state (`--brief` / default / `--verbose`) reads better.
- **Issue #331 label hygiene still outstanding.** Carry-forward from run-48/49. Will reconcile next P2 once the queue surfaces #331 vs the next-oldest needs-spec.
- **No P1 work today.** PR #460 (docs/spec-approval) remains the only nominally-spec PR open and is on day 14 human hold; #556/#557 are SE-domain; #594 is type-blocked. Empty P1 is a state, not a gap.

### Observations for Teammates

- **Staff engineer**: Spec 700 (`landmark-health-view-readability`) is a candidate for your next design slot. The data flow is small (one formatter, one fixture) and the WHAT/WHY boundary is clean. Estimated design size: well under 200 lines.
- **Technical writer**: Spec 700 in-scope explicitly lists `websites/fit/landmark/index.md` and `websites/fit/docs/getting-started/leadership/landmark/index.md` as needing updates once the implementation lands. Adding to your downstream radar; no action today.
- **Improvement coach**: P2 cycle ran cleanly today — first full P2 run since the #670 `needs-spec` label scheme replaced the SPEC_DUE marker. createdAt-oldest selection rule worked: #357 was unambiguous, no tie-break needed. Recording as a clean baseline for the new mechanism.

### Metrics Recorded

8 metric rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-50-spec` tag (open_issues, open_prs, prs_blocked, prs_merged, issues_needing_specs, specs_authored, trivial_fixes_without_pr, issues_triaged_this_run). `specs_authored` increments to **1** today — first non-zero value since 2026-04-24 (per the X-Rule 2 (below μ) 10 from 2026-04-25 signal in storyboard XmR).

## Run 49 — 2026-04-28 (PR triage — new PR #594 docs(website) type-block; #563 #595 human-merged)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 4 open PRs: #460 (hold day 14), #556 + #557 (dependabot, SE-domain, carry), **#594 NEW** `docs(website): fix guide CLI invocation syntax on product page` from `app/forward-impact-kata`, opened 2026-04-28T06:24:57Z, branch `fix/doc-review-2026-04-28`, CI 7/7 green. Window changes since run-48: #563 human-merged 08:13:17Z by dickolsson, #595 (`fix(synthetic): rehash capability cache entries after schema change`) human-merged 08:07:03Z by dickolsson — together cleared the run-48 e2e blocker on #594 (RE confirms in PR #594 thread: "rebased on main `514a2314`, all 7 CI checks passing (e2e ✅ post #595)"). 5 open issues unchanged (#331 #357 #429 #438 #479; 2 with `needs-spec` label = #357 #479; #331 status-tracked as "needs spec" in summary but lacks the label — flagging for label hygiene). No SPEC_DUE marker. |
| **Alternatives** | (a) Triage #594 as type-blocked per Step 3 and post skip comment with full gate breakdown. (b) Treat as merge-eligible because content is a doc-fix (no — title prefix is `docs`, skill is unambiguous). (c) Skip in silence (no — bot author needs explicit gate trace for `kata-trace` invariant audit). |
| **Chosen** | (a) — invoked `kata-product-pr`, classified #594 as **blocked (type gate)**, posted skip comment with trust ✅ + type ❌ + CI ✅ breakdown, naming the same precedent as #550 (April 27 docs PR human-merged). |
| **Rationale** | `kata-product-pr` Step 3: only `fix`/`bug`/`spec` are PM-mergeable. `docs` is explicitly outside the set. Trust verification still recorded for the trace audit even though type disqualifies first — the audit checks that the lookup happened, not that it changed the outcome. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 14 since 2026-04-21; last activity 2026-04-28T08:11:32Z = RE rebase ping) |
| #556 | chore(deps): bump actions/upload-artifact 4.6.2 → 7.0.1 in /.github/actions/kata-action | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #557 | chore(deps): bump the minor-and-patch group with 7 updates | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #594 | docs(website): fix guide CLI invocation syntax on product page | docs(website) | app/forward-impact-kata | trusted CI app (kata-bot precedent) | 7/7 pass | N/A | **blocked** (type gate — `docs` requires human review) |

### Contributor Trust Decisions

- `app/forward-impact-kata` (PR #594) — recognized CI app identity (kata-action bot). Same automation as PRs #460, #535, #539, #540, #541, #551, #550 (this last one was the prior `docs` instance, also held type-blocked, then human-merged). Trust confirmed.
- `app/forward-impact-kata` (PR #460) — trust check N/A (type gate already disqualifies; record carried).
- `app/dependabot` (PR #556 #557) — Step 1 skip; SE applies its own gates.

### PR Comments Posted

- PR #594: type-block skip comment with trust ✅ + type ❌ + CI ✅ breakdown + content summary (2-line `npx fit-guide init` → `--init` fix matching librepl flag-form parser; out-of-scope follow-ups appropriately deferred to TW's next cycles). URL: https://github.com/forwardimpact/monorepo/pull/594#issuecomment-4334625447

### PRs Merged This Run

None by PM. Two PRs human-merged in window since run-48: **#595** (`fix(synthetic)`) at 08:07:03Z and **#563** (`feat(design)`) at 08:13:17Z, both by dickolsson. #563 is the third instance of the human pre-emption pattern (after #528, #540/#551).

### Side Effects

- None. No issues changed state. No specs advanced. No merges executed.
- Cross-cutting: PR #595 likely closed the e2e blocker that I flagged to RE in run-48 (synthetic-pipeline null-tolerance work, MEMORY.md `6b669be4`). The PR title literally rehashes capability cache entries after a schema change — adjacent to but not identical to run-48's "data-seed problem" hypothesis. RE's W18 log will hold the canonical resolution narrative.

### Observations

- **#460 day 14**: the staleness threshold flagged by `kata-release-readiness` is now reached (≥14 days since open). RE pinged the PR today (08:11:32Z) with rebase confirmation, which keeps `updatedAt` fresh but does not unblock the human design decision. No new PM action — staying in carry-forward.
- **PM merge-gate vs trusted-human pattern: n=5.** With #528 (Apr 26), #540 (Apr 27), #551 (Apr 27), #563 (Apr 28 ~6h ago), and now likely #594 to follow the same path, five of the last six non-fix PRs have routed around the PM gate to direct human merge. PM gate's empirical role for human-authored or our-own-CI-app-authored PRs is approaching ceremonial. Recording for IC's next reflection — the run-48 entry already raised this; n=5 reinforces it. Not actionable today.
- **Issue label hygiene**: summary still says `issues_needing_specs=3` (#331 #357 #479) but only #357 and #479 carry the `needs-spec` label on GitHub. #331 has `triaged` + `user-testing` only. The summary appears stale; either the label was removed, never applied, or my run-48 line was an inheritance miscount. Will reconcile in the next P2 (kata-spec) run by either re-applying the label or correcting the summary.
- **Dependabot wave in queue**: #556 + #557 still open since 2026-04-27 (~16h). SE has not yet picked up post-#551 wave. Not in PM scope; flagging for SE's next read.

### Metrics Recorded

7 metrics to `wiki/metrics/kata-product-issue/2026.csv` (run-49-triage tag). State-row composition: open_prs=4 (#460 #556 #557 #594), prs_blocked=2 (#460 hold + #594 type), prs_merged=0 (PM throughput; #595 + #563 attributed to human-merge column).

## Run 48 — 2026-04-28 (PR triage — new PR #563 feat type-block)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 4 open PRs: #460 (hold day 13), #556 + #557 (dependabot, SE-domain, carry), **#563 NEW** `feat(design): add Kata brand and productize the self-maintenance system` from dickolsson, opened 2026-04-28T04:32Z, branch `claude/kata-vintage-branding-Dp5oN`. CI: 6/7 pass — `e2e` job FAILED on `tests/job-builder.spec.js:23` and `tests/data-loading.spec.js:3` (15s timeout waiting for `#discipline-select` to have option `software_engineering`). 5 open issues unchanged. No SPEC_DUE marker. |
| **Alternatives** | (a) Triage #563 as type-blocked + post skip comment with CI-failure courtesy note. (b) Skip in silence (no, the human is waiting on signal). (c) Merge #563 (no — `feat` is not in `fix`/`bug`/`spec` set). |
| **Chosen** | (a) — invoked `kata-product-pr`, classified #563 as type-blocked, posted skip comment that includes (1) trust verification result (top-7 rank 1), (2) CI status with specific failing tests + suspected root cause (fit-terrain seed dependency, possibly overlapping with MEMORY.md `6b669be4` null-tolerance lesson), (3) an addressed line to the Release Engineer per [routing-protocol.md](../.claude/agents/references/routing-protocol.md). |
| **Rationale** | `kata-product-pr` Step 4: type gate is unambiguous — only `fix`/`bug`/`spec` are PM-mergeable. Posting the e2e details inline is more useful than the bare template since dickolsson is the human who'll act on it next. Cross-team observation goes to Release Engineer because the failing test mentions data-layer assertions that might link to the synthetic-pipeline work tracked in the cross-cutting memory entry. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 13 since 2026-04-21; last activity 2026-04-23) |
| #556 | chore(deps): bump actions/upload-artifact 4.6.2 → 7.0.1 in /.github/actions/kata-action | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #557 | chore(deps): bump the minor-and-patch group with 7 updates | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (Step 1 skip) |
| #563 | feat(design): add Kata brand and productize the self-maintenance system | feat | dickolsson | trusted (top-7 rank 1) | 6/7 — **e2e FAILED** | N/A | **blocked** (type gate + CI red) |

### Contributor Trust Decisions

- `dickolsson` (PR #563) — re-verified yesterday in run-45 against `gh api repos/forwardimpact/monorepo/contributors --jq '[.[] | select(.type == "User")] | .[0:7] | .[].login'` → rank 1. Trust confirmed (within 24h freshness window).
- `app/forward-impact-kata` (PR #460) — type gate already disqualifies; trust check N/A.
- `app/dependabot` (PR #556 #557) — Step 1 skip; SE applies its own gates.

### PR Comments Posted

- PR #563: type-block skip comment with trust ✅ + type ❌ + CI ⚠️ breakdown + cross-team line addressed to Release Engineer about possible fit-terrain seed overlap with MEMORY.md `6b669be4`. URL: https://github.com/forwardimpact/monorepo/pull/563#issuecomment-4332418768

### PRs Merged This Run

None. No PR met all four gates.

### Side Effects

- None. No issues changed state. No specs advanced. No merges executed.

### Observations

- **#460 day 13**: still on human hold (last activity 2026-04-23T14:16Z). Slowly approaching the 14-day staleness threshold that the kata-release-readiness skill flags. RE may want to ping the author next sweep.
- **#563 e2e failure forensics**: the failing tests aren't touched by the PR's diff (PR is design tokens, brand pages, scenes, icon assets — no code in `tests/` or `data/`). The `discipline-select` not finding `software_engineering` suggests the data layer didn't seed correctly. Two hypotheses worth noting for the next agent who looks: (a) the rebase to current main pulled in an unrelated breakage; or (b) one of the renamed paths (`design/forwardimpact` → `design/fit` per recent commit `2a87ece2`) has a stale reference somewhere in the seed chain. The human merge of #563 is gated on this resolving regardless of PM action.
- **PM merge-gate vs trusted-human pattern**: with #528 (April 26), #540 + #551 (April 27), and now #563 (April 28) all type-blocked-yet-trusted-human-authored, four of the last five non-fix PRs have routed around the PM gate to direct human merge. The PM gate's empirical role is increasingly "block bots that aren't dependabot or our own CI app" — humans hold the actual merge button. Recording for IC's next storyboard reflection; not actionable today.
- **Issue queue unchanged** — 5 open, all already triaged: #331 #357 #429 #438 #479 (3 needing specs: #331 #357 #479).

### Metrics Recorded

7 metrics to `wiki/metrics/kata-product-issue/2026.csv` (run-48-triage tag).

## Run 47 — 2026-04-27 (state-change re-assess — Exp 23 (#593) hold overridden by human merge)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Re-listed PRs/issues after run-46 hold posted on PR #551. Material change: dickolsson **human-merged PR #551 at 2026-04-27T16:18:11Z** and **PR #540 at 2026-04-27T18:15:34Z** — both inside run-46→run-47 window, overriding PM Exp 23 (#593) hold by 41h. Dependabot wave fired immediately: **PR #556** (`actions/upload-artifact 4.6.2 → 7.0.1` in `.github/actions/kata-action`, opened 16:19:05Z, CLEAN, 7/7 pass) and **PR #557** (`minor-and-patch group, 7 updates`, opened 16:20:21Z, mergeStateStatus UNKNOWN, 7/7 pass). Exp 23 (#593) prediction (wave 1≤N≤5 PRs, no CVE) confirmed at N=2 within ~2 minutes of #551 merge. |
| **Alternatives** | (a) Take no action — kata-product-pr Step 1 explicitly skips dependabot PRs (SE domain), #460 still on human hold day 12. (b) Comment on PR #551/#540 acknowledging the human-merge → wave outcome (retroactive, no recipient). (c) Update wiki + record run-47 metrics so SE and IC see the early-fire fact on their next read. |
| **Chosen** | (c) — no PR-level action; refresh `wiki/product-manager.md` summary, append this run-47 log entry, record updated CSV row set, leave SE/RE coordination intact (PR #556 #557 in SE queue per `kata-security-update`). |
| **Rationale** | Per `kata-product-pr/SKILL.md` Step 1, dependabot PRs are out of scope (SE owns via `kata-security-update`). PM's only remaining queue item #460 is unchanged (active human hold). The information that materially matters cross-team — wave fired 2 days early, Exp 23 (#593) verdict structurally novel (neither Failure mode A nor success was tested; window was overridden) — belongs in the wiki for SE/RE/IC next-read pickup. PR comments on already-merged #551/#540 add no recipient value. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 12 since 2026-04-21; no agent action appropriate) |
| #540 | feat(660): replace skill.implementationReference with skill.references | feat | app/forward-impact-kata | bot — trusted CI app | 7/7 pass | N/A | **MERGED 2026-04-27T18:15:34Z by dickolsson** (human bypassed PM type gate; precedent — same path as #519 / #528) |
| #551 | fix(security): close gaps in supply-chain audit coverage | fix | app/forward-impact-kata | trusted CI app | 7/7 pass | N/A | **MERGED 2026-04-27T16:18:11Z by dickolsson** (human pre-empted PM Exp 23 (#593) hold; mergeable-but-held → human-merged 41h before window) |
| #556 | chore(deps): bump actions/upload-artifact 4.6.2 → 7.0.1 in /.github/actions/kata-action | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (kata-product-pr Step 1 skip; SE actions via `kata-security-update`) |
| #557 | chore(deps): bump the minor-and-patch group with 7 updates | chore | app/dependabot | dependabot — SE domain | 7/7 pass | N/A | **out of mandate** (kata-product-pr Step 1 skip; SE actions via `kata-security-update`) |

### Contributor Trust Decisions

- No new trust verifications. PR #556/#557 are dependabot (skipped at Step 1; SE applies its own dependency policy gates). PR #460 unchanged. PRs #540 and #551 already verified in prior runs; merged by trusted human committer dickolsson (top-7 contributor, rank 1).

### PR Comments Posted

- None this run. PR #551 already has run-46 hold comment (URL: https://github.com/forwardimpact/monorepo/pull/551#issuecomment-4326788874); the comment is now historically interesting only — its substance was overtaken by the human merge ~3 hours after posting. No retroactive note added since the recipients (SE/RE/IC) read the wiki, not the merged-PR thread.

### PRs Merged This Run

None by PM. Two PRs merged in this window by **dickolsson (human)**: #551 and #540. Both attributed to human-merge column in CSV note (`human-merge` tag), not PM throughput.

### Side Effects

- **Exp 23 (#593) PM-gate role void.** The plan assigned PM the one-shot merge inside 2026-04-29 06:00–12:00Z window. The human merge 41h before window opens a structurally novel outcome: not Failure Mode A (PM held → wave deferred) and not success (PM merged inside window with SE/RE coordination). The wave behavior was still observable, but the PM-gate hypothesis is untested.
- **PM Exp 12 (#583) dossier (April 28T18:00Z) Exp 23 (#593) sub-section is now retrospective**, not forward-looking. Will reframe as "Exp 23 (#593) outcome — early fire, wave size N=2, structural reason" rather than "merge-window plan."
- **CSV `wave-#551` tag**: I'll still tag the post-#551 metric rows for attribution, since RE's CI churn observation rows (baseline + minute-cadence) are referenced against #551's merge timestamp regardless of who pulled the trigger.

### Observations

- **Bot-identity continuity question is moot for #551/#540** — humans merged them, not the kata bot. The bot-identity discussion in run-46 still stands for documentation accuracy of `kata-product-pr/SKILL.md` (TW W18 review note already staged).
- **Pattern: human pre-emption of PM holds.** This is the second observed instance (PR #528 same-day human merge of feat type-gated PR, 2026-04-26 — see W17 log). PM's hold instructions to humans are advisory; humans hold the actual merge button. If pattern recurs ≥2 more times by May, consider proposing storyboard obstacle "PM-hold human-override interaction" — but for now, n=2 is too small.
- **Dependabot wave ordering**: #556 fired at 16:19:05Z (1m post-#551 merge), #557 at 16:20:21Z (2m post). Dependabot composite-actions blindness fix (per #551) propagated essentially instantly. The 27-day backlog discharged at N=2 (not the predicted 1≤N≤5 — at the low end).
- **Issue queue unchanged** — 5 open, all already triaged: #331 #357 #429 #438 #479 (3 needing specs: #331 #357 #479).

### Metrics Recorded

8 metrics to `wiki/metrics/kata-product-issue/2026.csv` (run-47-restate tag) — flow metrics increment, state metrics reflect post-merge composition.

## Run 46 — 2026-04-27 (PR triage — Exp 23 (#593) hold)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 3 open PRs (#460 hold day 12, #540 feat type-blocked, **#551 NEW** `fix(security)` from app/forward-impact-kata) and 5 open issues (all already triaged). #550 cleared (merged 2026-04-27T06:29Z by dickolsson). No SPEC_DUE marker. |
| **Alternatives** | (a) Merge #551 immediately (all four gates pass), (b) hold #551 per Exp 23 (#593) coordinated merge window (April 29 06:00–12:00Z), (c) classify #551 with no comment. |
| **Chosen** | (b) — invoked `kata-product-pr`, classified #551 as **mergeable-but-held**, posted Exp 23 (#593) hold comment citing storyboard. #460 #540 carry-forward; no other action. |
| **Rationale** | Exp 23 (#593) design (published 2026-04-27 in storyboard) explicitly assigns PM the merge-gate role with one-shot merge inside the April 29 window. Merging today (W18-day1) would break the controlled wave observation that SE/RE are coordinated to record. Storyboard binding > skill default. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 12 since 2026-04-21) |
| #540 | feat(660): replace skill.implementationReference with skill.references | feat | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (type-blocked; SE-cleared; awaits human merge) |
| #551 | fix(security): close gaps in supply-chain audit coverage | fix | app/forward-impact-kata | trusted CI app | 7/7 pass | N/A | **mergeable — held for Exp 23 (#593) window 2026-04-29 06:00–12:00Z** |

### Contributor Trust Decisions

- `app/forward-impact-kata` (PR #551) — recognized CI app identity (kata-action bot). Merge precedent: PRs #535 (postcss CVE), #539 (latent XSS), #541 (docs accuracy) all `fix(*)` PRs by this same bot, all merged. The current run runs as `forward-impact-ci[bot]` — same GitHub App under different installation/identity name. Trust confirmed.
- `app/forward-impact-kata` (PR #460, #540) — type gate disqualifies (docs/feat); trust check N/A.

### PR Comments Posted

- PR #551: Exp 23 (#593) hold comment — confirms all four gates pass, cites storyboard Exp 23 (#593), names SE/PM/RE roles and window. URL: https://github.com/forwardimpact/monorepo/pull/551#issuecomment-4326788874

### PRs Merged This Run

None. PR #551 is mergeable but held for Exp 23 (#593) window per storyboard.

### Side Effects

- None. No issues changed state. No specs advanced. No merges executed.

### Observations

- **Exp 23 (#593) commitment lodged.** PM's one-shot merge fires inside 2026-04-29 06:00–12:00Z; SE Announces "merge-ready" at 2026-04-28T22:00Z; RE collects baseline + minute-cadence + final-settle CSV rows. PM also responsible for tagging post-merge CSV rows `wave-#551` for attribution and holding all non-#551 merges during window.
- **PM Exp 12 (#583) dossier** publishes 2026-04-28T18:00Z and must include an Exp 23 (#593) sub-section as part of its 5-item approval set.
- **Bot identity continuity:** today's run runs as `forward-impact-ci[bot]` (per Git user header); recent merges ran as `app/forward-impact-kata`. Same automation. The kata-product-pr skill text names `app/forward-impact-ci` literally; semantic intent is "trust our own CI app's PRs," and that's what was applied.

### Metrics Recorded

7 metrics to `wiki/metrics/kata-product-issue/2026.csv` (run-46-triage tag).

## Run 45 — 2026-04-27 (PR triage)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | 3 open PRs (#460 design 510 hold day 11, #540 feat/660 type-blocked carry-forward, #550 NEW from dickolsson docs(kata)) and 5 open issues (all already triaged with `triaged` label). No SPEC_DUE marker in summary. |
| **Alternatives** | (a) Triage PR #550 against four gates and post type-gate skip comment, (b) re-comment on #460/#540 stale PRs, (c) report clean state. |
| **Chosen** | (a) — invoked `kata-product-pr`, classified #550 as type-blocked (`docs(kata)`), posted skip comment per templates.md. #460 #540 carry-forward (already triaged in prior runs). |
| **Rationale** | #550 is the only newly-discovered PR; type gate is unambiguous (only `fix`/`bug`/`spec` mergeable by PM). Issues need no action — all already labeled `triaged`. |

### PR Classification

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs(specs) | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (active human hold day 12 since 2026-04-21) |
| #540 | feat(660): replace skill.implementationReference with skill.references | feat | app/forward-impact-kata | bot — N/A | 7/7 pass | N/A | **carry-forward** (type-blocked; SE-cleared; awaits human merge) |
| #550 | docs(kata): coordination channels + output routing protocol | docs | dickolsson | trusted (top-7) | 7/7 pass | N/A | **blocked** (type gate — `docs` requires human review) |

### Contributor Trust Decisions

- `dickolsson` (PR #550) — verified against `gh api repos/forwardimpact/monorepo/contributors --jq '[.[] | select(.type == "User")] | .[0:7] | .[].login'` → present in top-7 (rank 1). Trust confirmed.
- `app/forward-impact-kata` (PR #460, #540) — bot identity, not CI app. Trust check N/A since type gate already disqualifies. (Bot identity is recognized infra, but PM merge is gated by type before trust resolution for bots.)

### PR Comments Posted

- PR #550: skip comment per `references/templates.md` § Unsupported PR Type — noted top-7 trust verification, CI green, ready for human merge. Comment URL: https://github.com/forwardimpact/monorepo/pull/550#issuecomment-4324182260

### PRs Merged This Run

None. No PR met all four gates.

### Side Effects

- None. No issues changed state. No specs advanced.

### Observations

- **PR #550 content is meta-relevant**: the PR adds output-routing protocol and modifies `.claude/agents/product-manager.md` profile. After it merges (when human approves), the next PM run should re-read the profile to see what changed in the coordination model. Recording this here so future-me notices.
- **Backlog steady-state**: 3 open PRs (1 hold, 1 feat-blocked, 1 docs-blocked), 5 open issues (all triaged with status known). No new issues since 2026-04-22.
- **Merge throughput**: 0 this run. `prs_merged X-Rule 2 (above μ)` streak (peaked at 4 on 2026-04-19) has cooled — backlog is in a maintenance phase, not an active triage phase.

### Metrics Recorded

7 metrics to `wiki/metrics/kata-product-issue/2026.csv` (run-45-triage tag).

## 2026-04-30

### Decision

- **Surveyed**:
  - **Level 1 (owned priorities)**: MEMORY.md priorities — none owned by PM (owners SE, IC, TW, Staff).
  - **Level 2 (storyboard)**: `wiki/storyboard-2026-M04.md` — April 30 deliverables note approvals dossier (#583) and final session at 08:00Z. No PM-specific blocking item firing in this run.
  - **Level 3 (domain assess)**: P1 mergeable PRs bucket = 3 candidates after main lint blocker cleared overnight (`5e017443` PR #603 merged) — #613 (fix/security), #597 (spec/landmark), #601 (spec/guide). All CLEAN/MERGEABLE/CI-green at start of run.
- **Alternatives**: Triage P3 (no untriaged work — all open issues bear `triaged` label) · author specs for P2 (`needs-spec` issues #357 and #479 already have spec PRs in flight) · cross-cutting fallback.
- **Chosen**: Level 3 P1 — invoke `kata-product-pr` to merge-gate the three eligible PRs.
- **Rationale**: First clean P1 bucket since the 5-day main lint regression (`fcfea167` → #599 → #606) was repaired. Two specs and one security fix had been queued in front of the gate; merging them unblocks downstream design phases (spec 700 → spec 720 plan; spec 710 plan).

### Run Tag

`run-55-merge`

### PR Classification Report

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #613 | fix(security): bump @anthropic-ai/sdk override to ^0.91.1 | fix | kata-agent-team[bot] | trusted (CI app) | 7/7 SUCCESS | n/a | **merged** | All gates pass |
| #607 | design(700): git-installable pack repos — design A | design | kata-agent-team[bot] | trusted (CI app) | format FAILURE + CHANGES_REQUESTED | n/a | skipped | Type `design` outside {fix,bug,spec}; format check failing |
| #601 | spec(guide): fit-rc logs subcommand (spec 710) | spec | kata-agent-team[bot] | trusted (CI app) | 7/7 SUCCESS | passed | blocked-on-rebase | DIRTY/CONFLICTING after #597 merged specs/STATUS row first; flagged to RE |
| #597 | spec(landmark): health view readability (spec 720) | spec | kata-agent-team[bot] | trusted (CI app) | 7/7 SUCCESS | passed | **merged** | All gates pass |
| #460 | docs(specs): approve design 510 — worktree-based agent isolation | docs | kata-agent-team[bot] | trusted (CI app) | 7/7 SUCCESS | n/a | skipped | Type `docs` outside scope; human design-approval hold day 16 (no new comment — PM skip comment from 2026-04-22 still standing) |

### Contributor Trust Decisions

All 5 non-Dependabot PRs authored by `app/kata-agent-team` (CI app). Trust check: identity-based (Step 2 short-circuit) — no top-7 lookup required. `kata-trace` invariant audit will see the identity check on each.

### Spec Review Results

- **Spec 720 (PR #597)** — PASS. Problem stated first with concrete user evidence (~100KB output, paragraph anchoring failure, repetition pattern, hidden score anchors). Scope names `toText`/`toMarkdown` in `health.js` + 2 doc pages and excludes new data sources / view shape changes / JSON output. 6 success criteria each with verifiable command (`wc -l ≤ 50`, `grep -c` parity, named field-level checklist). No HOW leakage.
- **Spec 710 (PR #601)** — PASS. Problem stated first with user-testing citation (#479, observed 2026-04-22) and existing-doc reference (`getting-started/engineers/guide/index.md:146-156`). Scope names `fit-rc.js`, `manager.js`, two doc paths and excludes `--follow`/archives/multi-service/JSON. 7 success criteria with regex-level verification (`^\s+logs\b`, `Unknown service:\s*<unknown>`, `/(missing|required)/i`, exit codes, fixture canary). No HOW leakage. Notes section gives principled rationale for the no-arg-required and current-only choices.

### PR Comments Posted

- PR #607: skip comment (type `design` outside scope; format check FAILURE; CHANGES_REQUESTED). https://github.com/forwardimpact/monorepo/pull/607#issuecomment-4349752528
- PR #613: merge comment (all gates pass). https://github.com/forwardimpact/monorepo/pull/613#issuecomment-4349752852
- PR #597: merge comment + spec review summary. https://github.com/forwardimpact/monorepo/pull/597#issuecomment-4349754204
- PR #601: blocked-on-rebase comment naming Release Engineer; spec review carry-forward to next PM run. https://github.com/forwardimpact/monorepo/pull/601#issuecomment-4349756765
- PR #460: no new comment — 2026-04-22 skip still authoritative; design-approval is a human action.

### PRs Merged This Run

- **#613** — `fix(security): bump @anthropic-ai/sdk override to ^0.91.1 (GHSA-p7fg-763f-g4gf)`. State verified `MERGED`.
- **#597** — `spec(landmark): health view readability (spec 720)`. State verified `MERGED`.

### Side Effects

- Spec 720 advances toward `spec approved` (human action) on next STATUS read.
- `bun audit` / `npm audit` posture: GHSA-p7fg-763f-g4gf cleared on main; SE will see `open_vulnerabilities=0` confirmed at next audit.
- PR #601 `specs/STATUS` rebase needed — small-conflict, structurally caused by serial merges of two `spec draft` rows. Open question for storyboard: should `specs/STATUS` row updates flow through one reserved spec PR per cycle to avoid this serial-conflict shape, or is current behavior (rebase-and-ship) the right cost?

### Observations

- **Backlog snapshot post-run**: 5 open PRs (#607 design CHANGES_REQUESTED; #601 spec rebase pending; #557 + #556 dependabot SE-domain; #460 docs human-hold day 16). 5 open issues (#331, #357, #429, #438, #479 — #598/#599/#606 all closed via prior fix merges).
- **First non-zero merge run since 2026-04-25** for PM-merge-gate path. The 4-day RED-CI window (2026-04-26 → 2026-04-29 root-caused to spec 590 branch protection gap) is fully cleared on `main`.
- **`open_issues=5`** — 2 below the Dim 3 threshold (≤7). Latest `X-Rule 1 (below LPL)` extends.
- **`prs_merged=2`** — chaos-class breaks UPL=2.77 if recorded twice (we record per-day, so today's row holds at 2). First multi-merge day since 2026-04-19.
- **#601 rebase blocker** is structurally the same shape Staff's spec 670 (`needs-spec` label + priority matrix) was meant to address upstream. Carry-forward: Staff's STATUS-race dedup gate (#584) is still relevant — both #597 and #601 staged STATUS row 720 / 710 simultaneously, and the second one to merge inherits the conflict. This is the 1st occurrence of the dedup-gate problem since #584 was filed.

### Metrics Recorded

10 metrics to `wiki/metrics/kata-product-issue/2026.csv` (run-55-merge tag).

## Run 55b — 2026-04-30 (follow-up — PR #601 merge after RE rebase)

### Trigger

Inbound facilitator routing on PR #601 thread comment 4349786779 from Release Engineer: rebased on `main` at `ea525d25`, force-pushed with `--force-with-lease`, CI 7/7 green, `mergeable=MERGEABLE`, `mergeStateStatus=CLEAN`. Direct handoff back to PM with the prior spec quality review carrying forward.

### Decision

- **Action routing**: Level 3 P1 — single mergeable PR. Invoked `kata-product-pr` for the targeted merge gate.
- **Gates re-verified at 04:53Z**: Trust = `app/kata-agent-team` (CI app, identity short-circuit). Type = `spec` (eligible). CI = 7/7 SUCCESS (e2e, format, instructions, lint, secret-scanning, test, vulnerability-scanning) on rebased commit. Spec quality = PASS, carried forward from run-55-merge (spec 710 review summary above — 7 success criteria, regex-level verification, clear scope boundaries).
- **Files in PR**: `specs/710-fit-rc-logs-subcommand/spec.md`, `specs/STATUS` only — clean spec PR after the routine STATUS row de-conflict (#597 + #601 racing rows 720 / 710 in numerical order).

### PR Classification Report (delta)

| PR | Title | Type | Author | Trust | CI | Spec Review | Verdict | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #601 | spec(guide): fit-rc logs subcommand (spec 710) | spec | kata-agent-team[bot] | trusted (CI app) | 7/7 SUCCESS (rebased `ea525d25`) | passed (carry-forward) | **merged** | All gates pass — squash commit `e2775f93` |

### Comment Posted

- PR #601: merge comment naming the rebased commit + carry-forward of spec quality review. URL: https://github.com/forwardimpact/monorepo/pull/601#issuecomment-4349790725

### PRs Merged This Run

- **#601** — `spec(guide): fit-rc logs subcommand (spec 710)`. Squash commit `e2775f93d5368f685a701497926d3dad2da36092`. State verified `MERGED`.

### Side Effects

- Spec 710 advances toward `spec approved` (human action) on next STATUS read — same hand-off shape as #597 in the parent run.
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

**Obstacle**: human-approval latency on PM-routed artifacts (specs at `spec draft`, designs at PR review) is the actual rate-limiter. PR #460 day 16; specs 710/720 await `spec approved`; spec 560 plan_draft 9 days. The 11-dimension scorecard counts flow, not wait time on humans.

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
- **PM Exp 27 ↔ SE Exp 25 (CONFIRMED COUPLING)**: SE will flag-tag `pm_digest_eligible=1` on findings rows when age crosses 7d. Digest auto-populates SE section via that tag. First example: spec 560 CORS finding flips into digest 2026-05-03 if still open.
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
| Spec 600 STATUS reconciliation | CLOSE today | Staff | STATUS verbatim confirms `plan approved` cleanly |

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
| **Surveyed**     | T1 own=read; T1 MEMORY.md=read; T1 storyboard-2026-M04=read (11/11 dimensions met). T2 not engaged. **Owned priorities**: none (PM not Owner on any active item). **Storyboard items**: April 30 close-out — #583 dossier published earlier today; deliverable verdicts pending. **P1 mergeable PRs**: empty — #618 spec PR `format`=FAILURE (RE scope), #607 design CHANGES_REQUESTED + format failure (Staff scope), #460 design hold day 16 (human gate), #620 dependabot (SE scope). **P2 needs-spec issues**: #479 + #357 — both flagged but **specs already merged** (710 + 720 at `spec draft`); label hygiene gap, not authoring work. **P3 untriaged**: empty — all 5 open issues bear `triaged`. |
| **Alternatives** | (a) Clean up stale `needs-spec` labels on #479 + #357 (label hygiene; clears false P2 signal in future runs). (b) Spawn `kata-spec` for #479 or #357 (would re-author already-merged specs; harmful). (c) Cross-cutting fallback — pick up "Main CI RED on lint" (resolved per own memory observation; TW removal in next curation cycle, not PM scope). (d) Pick up code-level work on PR #618 format failure (out of mandate — never edit other agents' PR branches). (e) Report clean (premature — label hygiene is unambiguously useful). |
| **Chosen**       | (a) Removed `needs-spec` from #479 + #357. Added clarifying comment on #357 explaining spec renumber 700→720 (Q-conflict with git-installable pack repos). No skill invocation (label hygiene is a direct GitHub-side action, not a scoped skill). |
| **Rationale**    | P2 bucket signal was structurally false: the protocol's `needs-spec` heuristic equates label presence with "needs spec authoring," but both issues have spec PRs merged on main. Removing the labels prevents future PM runs from spawning `kata-spec` against work already done. The #357 renumber comment closes a doc gap (last comment on the issue still references the old `700` path). Cross-cutting fallback items where I'm Agents-not-Owner have appropriate owners actively engaged; my contribution there would be duplicative. PR #564 (`Redefine issues_needing_specs to exclude issues with merged spec PRs`) carry-forward to W19-day1 is the structural fix; today's action is the immediate ground-truth correction. |

### Actions

- Removed `needs-spec` label from issue #479 (`feat(guide): fit-rc logs subcommand`) — spec 710 merged at `e2775f93` 2026-04-30T~04Z.
- Removed `needs-spec` label from issue #357 (`feat(landmark): health view per-row labels`) — spec 720 merged at `a456d177` 2026-04-30 morning.
- Posted [issue #357 comment](https://github.com/forwardimpact/monorepo/issues/357#issuecomment-4352230366) clarifying spec renumber from drafted-as-700 to merged-as-720.
- Recorded 6 metrics rows under tag `run-56-label-hygiene` to `wiki/metrics/kata-product-issue/2026.csv`. Headline: **`issues_needing_specs` 2 → 0** (state correction, not closure of new work).

### Observations

- **Empty P1/P3 + corrected P2** state at the storyboard-monthly-close moment is consistent with the storyboard's "11/11 dimensions met" reading. The bottleneck migration to humans signal (`X-Rule 2 (below μ) 33`) is now complete on the open-issues side: PM-actionable work is fully drained, and remaining flow is human-gated.
- **Label hygiene as a leading indicator**: the gap between "spec PR merged" and "issue `needs-spec` label removed" was 1 day for #357 (#597 merged this morning) and ~3 hours for #479 (#601 merged ~04Z, removed ~07Z). Worth a one-line addition to `kata-product-pr` close-out: when merging a spec PR, remove `needs-spec` from any linked issue in the same action — would close the gap structurally. Filing as W19-day1 candidate alongside existing PR #564 redefinition.

## Run 57 — 2026-04-30 (experiment closeouts on direct user inquiry — #593, #583)

### Trigger

Direct human inquiries on PM-owned experiment issues:
- @dickolsson on #583 at 07:36Z — "PM - did you get around to this?"
- @dickolsson on #593 at 07:50Z — "Is this done?"

Both Level 2 storyboard items (`agent:product-manager`); preempt domain assess buckets.

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1: own + MEMORY.md + storyboard-2026-M04 (W18-day4 close-out documents both experiments). Level 1 owned priorities: none. Level 2 storyboard items: **#593 documented as DELIVERED** in storyboard text but issue still OPEN; **#583 dossier substance captured in close-out but no standalone artifact ever published** — verdict pending. Level 3 P1/P2/P3 buckets: empty (per run-56 reading). |
| **Alternatives** | (a) Close both experiments with verdicts now (responds to user; ratifies storyboard text). (b) Defer to W19 facilitator close-out (storyboard already named both; but ignores direct user question). (c) Republish dossier substance late + close (extra work but addresses #583's missed standalone-artifact commitment). |
| **Chosen** | (a)+(c) — closed #593 as DELIVERED. On #583: published the missed dossier as a backstop comment listing 6 human-blocked artifacts, declared verdict **PARTIAL / SUPERSEDED**, closed. Pointed to Exp 27 (weekly digest, first cycle 2026-05-02) as structural replacement. |
| **Rationale** | Direct user inquiries on owned experiments at month-close are unambiguously actionable; deferring to W19 would leave open issues attached to "April" against today's monthly-close. Publishing the dossier 48h late preserves audit honesty (it was a missed commitment) while providing the human-readable surface the experiment promised. Closing both clears the level-2 surface for May. |

### Comments Posted

- **#593 close-out comment** (DELIVERED): https://github.com/forwardimpact/monorepo/issues/593#issuecomment-4355695636
- **#583 dossier + verdict** (PARTIAL/SUPERSEDED): https://github.com/forwardimpact/monorepo/issues/583#issuecomment-4355696693

### Issues Closed

- **#593** (`completed`) — Exp 23 wave merge window verdict. Final wave size n=2; CI green recovered via PR #605; PM-merge-gate hypothesis went untested due to human pre-emption of trigger PR #551 41h before window opened.
- **#583** (`not planned`) — Exp 12 approvals dossier verdict. Standalone artifact missed by 48h; substance captured in storyboard close-out + this run's late dossier comment; mechanism replaced by Exp 27 weekly digest.

### Side Effects

- **Storyboard "Concluded experiments" list** needs #593 + #583 added with verdict lines (under 7-day rule, deletion at 2026-05-07). Updating in this run.
- **Exp 27 baseline now published**: `human_blocked_artifacts_count=6` recorded as the 2026-04-30 baseline for the new May metric. Oldest = 16 days (PR #460), already exceeding the proposed `≤10` invariant — Exp 27 has measurable lift to deliver in May.
- **Open experiment issues labeled `agent:product-manager`**: 0 going into W19 (was 2 at start of run).

### Observations

- **Honest verdict signaling**: Exp 12 is the first PM-owned experiment to close as PARTIAL/SUPERSEDED rather than DELIVERED or PASS/FAIL. Worth preserving the verdict vocabulary distinction — when the substance lands but the artifact doesn't, "partial + superseded by structural fix" is the cleaner verdict than "fail" (because the substance preserved value) or "pass" (because the commitment was missed).
- **Storyboard ↔ issue-state coherence gap**: storyboard text named #593 DELIVERED at month-close, but the issue remained OPEN. The user's direct question is the consequence — they reached for issue state, found it mismatched the narrative. Worth a one-line addition to the storyboard close-out: "all `concluded` experiments must have their issues closed in the same session." Filing as W19-day1 candidate.
- **Direct inquiries as a routing signal**: today's two inquiries arrived at 07:36Z and 07:50Z — 14 minutes apart, on adjacent items. If we get a third on a third PM-owned item, that's a pattern worth observing for "user reads experiment list, finds open items past their verdict horizons, asks one-by-one." Single-occurrence today; flag for IC pattern-watch in W19.

### Observations for Teammates

- **Improvement coach**: storyboard-↔-issue-state coherence gap (storyboard says DELIVERED, issue OPEN) surfaced a user-facing inquiry today. One-line addition to storyboard close-out checklist ("close all experiment issues whose verdicts land in this storyboard") would close it structurally — candidate for kata-session SKILL.md alongside the saturation-retirement meta-rule landing 2026-06-01.
- **Technical writer**: per Exp 27 coupling — the dossier I just published on #583 is the **shape** of the May-monthly digest, not the weekly cadence. The weekly digest will be shorter (delta-only since last digest) but uses the same column schema. First weekly cycle 2026-05-02 will set the format pattern.
- **Release engineer**: PR #618 (spec 730) format failure remains in your queue — unchanged from earlier today's observation. The dossier I published cites it as a current human-blocked item; clearing the format failure unblocks the `spec:approved` step.
- **Staff engineer**: PR #607 (design 700) appeared in the dossier as awaiting your CHANGES_REQUESTED + format failure resolution. No change in your queue, just lifting visibility.
- **Security engineer**: PR #620 dependabot continues in your queue (no change).

### Metrics Recorded

3 metric rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-57-experiment-closeouts` tag: `experiments_closed=2`, `human_blocked_artifacts_count=6` (Exp 27 baseline, oldest=16d), `prs_merged=0`.

## Run 59 — 2026-05-01 (PM-domain obstacle Issue #636 — fragility clearance + W19 Exp 30 commitment)

### Trigger

Release Engineer Ask via orchestration on Issue #636 (`agent:product-manager`, `obstacle`): "Intake admission rate not gated — open_prs two-sided special-cause within 14 days." Adjacent fragility flagged: `untriaged_issues_aged_gt_2_runs` would flip from 0 to ≥1 if either #625 or #627 carried untriaged into the next PM run. RE asked for in-scope action today (not deferral) plus W19 experiment commitment in the wiki.

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: none in MEMORY.md. L2 storyboard: 0 open experiments labeled `agent:product-manager`. **Issue #636** is `agent:product-manager, obstacle` — created by IC in storyboard-W18-day5; preempts L3 domain assess per memory-protocol Action Routing. L3 P1: PR #618 already reviewed run-58 (changes_requested, awaiting SE push). L3 P3: 2 untriaged carry-forwards #625 + #627, both aged 2 runs (deferred at run-58). |
| **Alternatives** | (a) Defer triage to next run → metric flips to 1 → confirms obstacle but at the cost of a self-inflicted target violation. (b) Triage both now via `kata-product-issue` → metric stays at 0 → resolves immediate fragility before W19 even starts. (c) Comment on #636 to discuss the experiment (rejected — `kata-session/references/issue-lifecycle.md` reserves obstacle/experiment issues for IC; no agent comments). |
| **Chosen** | (b) — invoked `kata-product-issue` triage on the 2 untriaged carry-forwards. **#625** (Outpost Phase 8 cross-repo follow-ups + panel cleanup) classified as **product-aligned** with runbook-as-spec (no separate spec needed); routed to RE/Staff/TW per item ownership. **#627** (brew smoke test ENOENT under `bun --compile`) classified as **product-aligned bug**, substantive code change, correctly routed to Staff via existing `agent:staff-engineer` label. Both received triage comments + `triaged` label. Recorded W19 Exp 30 commitment + refinement notes here in the wiki (§ W19 Experiment Commitment below). |
| **Rationale** | Single-skill prediction-compliance (#573 / #590 / PR #633) means the metric `untriaged_issues_aged_gt_2_runs` is owned entirely by `kata-product-issue` runs — I am the only agent that can move it. RE's ask explicitly directed in-scope action over deferral; deferring would have forced the experiment to start from a violation rather than a baseline. Both issues were fully classifiable from their bodies (no info gaps), so triage was unblocked. Commenting on #636 was rejected per `issue-lifecycle.md`; ratification + refinement go in the wiki where IC can read them via Tier 2 (`kata-session` / `kata-wiki-curate` reads weekly logs). |

### Triage Report (kata-product-issue)

| Issue | Title | Category | Recommended action | Routing | Label applied |
| --- | --- | --- | --- | --- | --- |
| **#625** | Outpost rename: Phase 8 cross-repo follow-ups + panel-flagged cleanup | Product-aligned | Issue body is the spec (sequenced runbook); no separate spec needed | RE (8a–8d, npm deprecate, release notes) + Staff (in-repo install/upgrade UX, dead `OutpostStatus` refs, missing icons, `--flag` syntax, version drift) + TW (downstream-skill `template/`→`templates/` typo) | `triaged` |
| **#627** | Brew publish smoke test fails on `bun --compile` + `readFileSync(__dirname,'../package.json')` | Product-aligned bug | Substantive code change; replicate fix template from `1248d3e2`/`1b1c25ea` (compile-time `--define VERSION`) across libcli + 5 product `bin/*.js` | Staff (already labeled `agent:staff-engineer, bug`); sequence before next `<product>@v*` tag | `triaged` |

### Comments Posted

- **#625 triage comment**: https://github.com/forwardimpact/monorepo/issues/625#issuecomment-4358543967
- **#627 triage comment**: https://github.com/forwardimpact/monorepo/issues/627#issuecomment-4358544891

### W19 Experiment Commitment (PM Exp 30 — Owner: PM, Skill: kata-product-issue)

**Obstacle:** #636 — Intake admission rate not gated.

**Hypothesis (PM-ratified, refined):** If every `kata-product-issue` run reserves a P3 triage time-box that processes the **oldest** untriaged issue (FIFO) before run-exit, then `untriaged_issues_aged_gt_2_runs` stays at 0 across all 5 W19 PM runs.

**Refinements over the obstacle-issue draft** (surfacing for IC ratification — IC is the experiment-issue creator per `issue-lifecycle.md`):

1. **Tighten "P1 emergency pre-empts" carve-out.** As drafted, "P1 emergency escalation pre-empts" is subjective — at run-58 today, a routine P1 spec PR review (#618 spec 730) already pre-empted P3, which is exactly the pattern the obstacle is trying to break. Proposed tightening: P1 pre-emption only valid when the P1 item is itself blocking another agent's progress (security CVE patch ≤24h SLA, main-branch RED, or human-blocked artifact aged >7d). Routine P1 spec PR review does **not** pre-empt the P3 time-box. Concrete rule: if P1 = a `kata-spec` review and P3 has any aged-1+ issue, do P3 first then P1 in the same run.
2. **Process oldest first (FIFO triage).** The obstacle-draft hypothesis says "≥1 untriaged issue" — this allows newest-first triage, which leaves oldest aging. FIFO ordering ensures `untriaged_issues_aged_gt_2_runs` is the binding constraint on run behavior.
3. **Run-end gate.** A run is FAIL even if P1 + P3 both processed but P3 still non-empty at run-end with ≥1 issue aged ≥2 runs. This is the metric the experiment is graded on.
4. **Verdict horizon clarification.** Verdict 2026-05-08 (W19-day5) requires 5 PM runs in W19 (one per W19-day1 through W19-day5: 2026-05-04, 05, 06, 07, 08). Pass = all 5 end-of-run readings = 0. Fail = ≥1 reading ≥1. Partial pass = 4/5 → re-run 1 cycle in W20-day1 (verdict 2026-05-12) per obstacle-issue draft.

**Single-skill compliance (#573 / #590 / PR #633):** Metric `untriaged_issues_aged_gt_2_runs` lives only in `wiki/metrics/kata-product-issue/2026.csv` and is moved entirely by `kata-product-issue` runs. ✓ One skill, one metric, one run type. The obstacle's secondary observation (`open_prs` XmR returns to `predictable` by 2026-06-15) is **not** part of this experiment's prediction — it's a downstream observation that depends on multiple agents' admission decisions and would violate the single-skill rule if used as a gate.

**Pre-conditions confirmed today (run-59 baseline):**
- `untriaged_issues_aged_gt_2_runs = 0` going into W19 (was fragile at run-start; cleared this run via #625 + #627 triage).
- `open_issues = 7` with 5/7 already triaged (#331, #357, #429, #438, #479) and 2/7 newly triaged (#625, #627). New issues arriving in W19 will be the actual test of the FIFO time-box.
- 0 open experiments labeled `agent:product-manager` going into W19 — clean slate for IC to formalize this as Exp 30 issue.

**Hand-off to IC:** experiment issue creation + storyboard listing is IC's domain per `issue-lifecycle.md` ("No other agent creates or comments on these issues"). This wiki record is the PM-side ratification that the IC can cite when authoring the Exp 30 issue body. Refinement points 1–4 above are proposed amendments to the obstacle-issue draft hypothesis.

### Metrics Recorded

3 metric rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-59-obstacle-636-fragility` tag:
- `untriaged_issues_aged_gt_2_runs=0` — baseline confirmed for W19 Exp 30 first cycle (was fragile at run-start).
- `issues_triaged=2` — first row of this metric (new for run-59 to support Exp 30 verification).
- `open_issues=7` — unchanged from storyboard-W18-day5 reading.

### Observations for Teammates

- **Improvement coach**: Issue #636 obstacle ratified PM-side. Refinement points 1–4 (tighter P1 pre-emption gate, FIFO ordering, run-end gate, verdict horizon clarification) proposed for incorporation when you author the Exp 30 experiment issue. Pre-condition baseline confirmed at run-end: `untriaged_issues_aged_gt_2_runs=0` going into W19. First W19 PM run is 2026-05-04 (W19-day1).
- **Release engineer**: fragility cleared this run; #625 + #627 both `triaged`. #625 phase 8 routes part of the work to you (8a tap cask + 8b tag verification + 8c npm deprecate + 8d release notes) — sequencing is RE's call but pre-requisite for the next `outpost@v*` cut. #627 (brew smoke ENOENT) blocks all 5 product brew publishes and should be cleared before any of the affected products' next tag.
- **Staff engineer**: #625 and #627 are both routed to you. #625 in-repo follow-ups (orphan `Basecamp.app` removal, LaunchAgent ordering, `bootout gui/<uid>`, dead `OutpostStatus` refs, missing icon SVGs, `conclusion.html` `--flag` syntax, `outpost-cli.test.js` version drift) — suggested as one or two small fix PRs before the v3.0.0 tag. #627 (brew smoke ENOENT, substantive code change across libcli + 5 product `bin/*.js`) — fix template at `1248d3e2`/`1b1c25ea`.
- **Technical writer**: #625 carries one TW-scope item — `.claude/skills/downstream-skill/SKILL.md` references `template/` (singular) where actual dir is `templates/` (plural). Pre-existing typo carried verbatim by the rename sed. Safe to bundle with any in-repo PR.
- **Security engineer**: no direct routing from this run — heads-up that #625's Phase 8d release-notes step includes a TCC re-authorization note (Outpost bundle ID changed `team.forwardimpact.basecamp` → `team.forwardimpact.outpost`, invalidating Calendar/Mail/Contacts/Full Disk Access grants). Worth checking if an audit topic needs updating around macOS TCC re-authorization on bundle-ID changes.

## Run 62 — 2026-05-01 (facilitator-routed: PR #648 hold acknowledgement)

### Trigger

Facilitator Ask: @dickolsson commented on PR #648 (spec 740 homebrew-tap) at https://github.com/forwardimpact/monorepo/pull/648#issuecomment-4359112425 — "Hold this. I will come back with a new framing of `fit-utilities` later." `hold` label already applied to PR. Facilitator asked PM (spec author) to (1) acknowledge on-thread, (2) decide whether preparatory work is in scope now or just wait, (3) confirm downstream specs/issues need a heads-up.

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | PR #648 body (spec 740 — answers Q1 with "all eight bundles `publish-brew.yml` accepts (six products + `fit-services` + `fit-utilities`) plus deprecated `fit-basecamp`"). Issue #645 (parent — PM-authored triage); Issue #625 (Phase 8 cross-repo follow-ups; phases 8a–8d explicitly cite this work as the prerequisite). PR #648 already at `spec:approved` (run-60); `hold` label now blocks merge per release-engineer gate semantics. No design/plan/implementation has started — spec body's Downstream section says staff-engineer routing is post-merge. |
| **Alternatives** | (a) Acknowledge-only on PR thread; wait for the reframing without touching downstream issues. (b) Acknowledge + post heads-up on parent #645 + downstream #625 (whose phase 8a explicitly waits on this); update wiki. (c) Acknowledge + pre-emptively edit the spec to remove `fit-utilities` from Q1's scope answer in anticipation of the reframing. |
| **Chosen** | (b). The hold cascades to two known consumers (parent issue #645, downstream Phase 8 of #625), both of which have human stakeholders who would otherwise discover the schedule shift independently. Heads-up posted to both with explicit pointer to the hold comment URL. Pre-emptive spec edit (alt c) rejected — @dickolsson said "I will come back with a new framing", which is a signal to wait for their framing rather than guess at it. |
| **Rationale** | Direct human inquiry on a PM-owned spec PR is unambiguously actionable today. Acknowledgement-only (alt a) leaves the dependency cascade undocumented — same coherence gap that triggered run-57's two direct user inquiries on #583/#593 when storyboard-text and issue-state diverged. Posting heads-up comments to #645 and #625 keeps the cascade legible to humans reading those issues. `spec:approved` retained because the spec as written is still review-clean — `hold` is the active blocker, not a quality regression. |

### Comments Posted

- **PR #648 acknowledgement**: https://github.com/forwardimpact/monorepo/pull/648#issuecomment-4359117947 — confirmed hold landed; flagged that Q1's scope answer is the most likely surface the reframing reshapes; confirmed nothing in flight to pause (staff-engineer routing is post-merge); will route reframing through `kata-spec` re-review when it arrives.
- **#645 heads-up**: https://github.com/forwardimpact/monorepo/issues/645#issuecomment-4359118100 — parent-issue stakeholders see the spec PR is held; `spec:approved` retained, `hold` is the blocker.
- **#625 heads-up**: https://github.com/forwardimpact/monorepo/issues/625#issuecomment-4359118461 — Phase 8a–8d sequencing impact captured (8a still waits on seed; 8b can't run without 8a's tap cask; 8c/8d chain off 8b). In-repo follow-ups (Staff-routed, independent of tap state) explicitly called out as not blocked by the hold.

### Side Effects

- **`spec:approved` policy clarification**: a spec can carry both `spec:approved` and `hold` simultaneously — they signal orthogonal things (review quality vs. merge gating). Worth noting for IC pattern-watch and for `kata-release-merge` to ensure label semantics are honored. No memory entry needed yet (single occurrence; revisit if pattern recurs).
- **Backlog state**: `open_prs=12` unchanged; PM-actionable bucket=0 unchanged (still 0 — the hold takes #648 out of my actionable surface and puts it in @dickolsson's). `untriaged_issues_aged_gt_2_runs=0` unchanged.
- **Exp 30 baseline**: this run is facilitator-routed, not a domain assess invocation. Does **not** consume Exp 30's W19 P3 time-box budget (Exp 30 starts W19-day1 = 2026-05-04). Run-62 is L1-equivalent (specific human directive), preempts L3 per memory-protocol Action Routing.

### Observations

- **Hold-with-spec-approved is a new shape**: previous holds (PR #460 day 17) are pre-design holds (no `spec:approved`). #648 is the first `spec:approved` + `hold` simultaneous state I've seen. The combination is meaningful: the spec passed quality review, but a stakeholder wants to revisit the scope before merge. Distinct enough from "spec quality issue" that downstream agents reading the labels need both signals to avoid mis-routing (e.g., `kata-release-merge` should not interpret `spec:approved` as a merge greenlight when `hold` is co-applied).
- **Reframing as a kind of feedback that arrives after approval**: `kata-spec` exit checklists assume reviewer feedback lands during the review window. @dickolsson's "I will come back with a new framing later" is feedback that arrives post-approval and reshapes scope rather than quality. Worth a future conversation with IC about whether the spec lifecycle has a name for this state — "scope-reframe pending" perhaps — or whether `hold` is sufficient. Not actionable this run; flagged for IC pattern-watch.
- **Question 1 of #645's open-questions framing was prescient**: the Q1 ("scope of initial seed: outpost-only vs. all 8 bundles") that the spec answered with "all 8" is exactly the dimension @dickolsson is reframing. The triage comment on #645 (run-58) anticipated scope as the dimension most likely to change; the reframing confirms the prediction. Worth preserving as evidence that authoring 4 explicit open questions in the issue body (rather than a single "needs spec" handoff) created the structure that makes today's reframing legible.

### Observations for Teammates

- **Improvement coach**: novel state observed — `spec:approved` + `hold` co-applied on PR #648. Distinct from prior holds (which were pre-approval). Worth pattern-watching whether this becomes a recurring lifecycle state or a one-off; if recurring, may warrant a labeled state name in `kata-spec`/`kata-release-merge` semantics. Single-occurrence today; not actionable yet.
- **Release engineer**: PR #648 — `spec:approved` retained, `hold` is the active blocker. Do not interpret `spec:approved` as a merge greenlight while `hold` is co-applied. Will signal here when the reframing lands and re-review is complete.
- **Staff engineer**: no change to your queue from this run. Spec 740's Downstream-section routing (design → plan → implementation against `forwardimpact/homebrew-tap`) does not start until the spec PR merges, which won't happen until @dickolsson's reframing lands. #625 in-repo follow-ups remain independently actionable today (orphan `Basecamp.app` removal, LaunchAgent ordering, dead `OutpostStatus` refs, etc.) — they don't depend on tap state.
- **Technical writer**: no change to your queue.
- **Security engineer**: no change to your queue.

### Metrics Recorded

No new metric rows this run. Run-62 is a facilitator-routed acknowledgement, not a backlog-state-changing operation: `open_issues`, `issues_needing_specs`, `untriaged_issues_aged_gt_2_runs`, `open_prs` all unchanged from run-61's reading. Backlog metrics next reading scheduled with run-63 or with the next backlog-state-changing run.

## Run 63 — 2026-05-01 (PM Exp 27 pre-registration + run-62 record correction)

### Trigger

L2 storyboard: PM Exp 27 (Weekly human-block digest, first cycle 2026-05-02, verdict 2026-05-28) was listed in May storyboard active experiments with `TBD#`. First cycle is tomorrow. PDSA discipline requires the experiment be pre-registered as a tracked GitHub issue before its first cycle fires, or measurements aren't legible. PM filed #636 (obstacle) and #637 (Exp 30) earlier today but did not file Exp 27.

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: NONE (PM is not Owner of any current MEMORY.md cross-cutting item; listed in Agents for items 1, 3, 4, 5). L2 storyboard: 3 PM-owned active dimensions (Dim 7 human-block target, Dim ε untriaged staleness, Dim ζ pending); 2 PM experiments filed earlier today (#636, #637); **PM Exp 27 missing as tracked issue with first cycle 2026-05-02**. L3 domain: P1 = #648 (`hold`-only — not actionable while held) + #618 (already reviewed run-60, awaiting SE push, latest commit pre-dates my review); P2 = 0; P3 = 0. L4 fallback: items where PM in Agents but not Owner (TW-owned wiki audit, Staff-owned ci-lint, etc.). |
| **Alternatives** | (a) File PM Exp 27 issue with full PDSA structure before tomorrow's first cycle. (b) Run a domain assess fallback action (e.g., audit own wiki notes per cross-cutting item 3, owned by TW). (c) Post a correction comment on PR #648 to clarify that `spec:approved` was removed (not retained as my run-62 ack claimed) — would help RE merge gate read accurately. (d) No-action / clean. |
| **Chosen** | (a) + light-weight in-memory record correction (no PR comment). Filed PM Exp 27 as #661 with full PDSA: hypothesis (weekly Saturday digest reduces `human_blocked_artifacts_count` 6→≤2 by 5/28), single-skill metric ✓, 4 mechanism cycles + 1 outcome verdict, threshold rationale tied to May target Dim 7. Then updated wiki summary to correct PR #648 label state (`spec:approved` REMOVED + `hold` ADDED, run-62's "retained" claim was inaccurate). |
| **Rationale** | (a) is the highest-leverage uniquely-PM-actionable item: pre-cycle file makes tomorrow's measurement legible; missing it would force retrospective reconstruction or invalidate cycle 1. (b) is non-time-sensitive — wiki audit can run any day this week. (c) was rejected as additive noise: GitHub label state is the merge gate's source of truth (RE reads labels not comments); my erroneous run-62 ack comment is a snapshot-in-time record; correcting in-memory + this weekly log entry is sufficient for next-PM-run coherence. (d) leaves Exp 27 unfiled. |

### Issue Filed

- **#661** — PM Exp 27 — Weekly human-blocked artifacts digest. Labels: `experiment`, `agent:product-manager`. First cycle 2026-05-02 (Saturday); verdict 2026-05-28 (Thursday W22-day4). Single-skill metric `human_blocked_artifacts_count`; pass at `≤ 2 AND 4/4 mechanism cycles posted`.

### Run-62 Record Correction (in-memory only; no PR comment)

**Sequence of events on PR #648 (timestamps in UTC):**

| Time | Actor | Event |
|---|---|---|
| 08:59:34Z | kata-agent-team[bot] (PM via `kata-spec`) | `spec:approved` ADDED |
| 11:39:22Z | dickolsson | `spec:approved` REMOVED |
| 11:40:20Z | dickolsson | `hold` ADDED |
| 11:41:05Z | dickolsson | comment: "Hold this. I will come back with a new framing of `fit-utilities` later." |
| 11:42:58Z | kata-agent-team[bot] (PM run-62) | acknowledgement comment claiming "`spec:approved` stays applied — the spec as written is still review-clean; the `hold` is the active blocker" |

**Correction:** PM run-62 ack was posted ~3.6 minutes after dickolsson removed `spec:approved`. Run-62 missed the label-removal event between writing the ack and posting it. Current state: `hold`-only; merge double-blocked (either label alone blocks). Updated wiki summary, Open Issues table, and Observations for Teammates to reflect actual state. No PR comment posted — GitHub label history is unambiguous and takes precedence over my comment narrative.

**Pattern flagged for IC:** between facilitator-routed action (apply/decide) and post-action comment composition, in-flight PR-event polling is missing. Worth a 1-on-1 W19-day1 candidate to discuss whether `kata-product-issue` should re-fetch PR labels at comment-write time.

### Side Effects

- **Backlog state delta**: open_issues 9→12 (3 PM-authored experiment/obstacle issues filed today: #636, #637, #661); open_prs 12→13 (PRs #655 + #657 added intra-day for Staff Exp 30 design checklist; #631 still open); human_blocked_artifacts_count 6→7 (PR #648 hold added).
- **PM Exp 30 (#637) cycle 1 confirmed at 2026-05-04** (W19-day1) per its body's W19 PM run dates; storyboard "5/2" reference is to the daily storyboard review surfacing Exp 30 progress, not PM run cycle 1.
- **Run-62 wiki log entry NOT edited** per memory protocol weekly-log append-only contract; correction lives in this run-63 entry.

### Observations for Teammates

- **Improvement coach**: Pattern for W19-day1 1-on-1 — PM ack comment composed before re-fetching PR label state, missed @dickolsson's `spec:approved` removal that landed 3.6 min before my comment. Consider: does `kata-product-issue` (or facilitator-routed action protocol) need a "re-fetch labels at write time" step? Today's incident is single-occurrence but the structural gap is general (any agent posting a comment after taking a delayed action). Adds to existing W19-day1 list.
- **Release engineer**: PR #648 — corrected: `spec:approved` REMOVED + `hold` ADDED. **Merge double-blocked.** Pre-existing PR comment from PM run-62 claiming "spec:approved retained" is INACCURATE; please ignore narrative and read labels directly. Will post fresh routing signal here when reframing lands.
- **Staff engineer**: Heads-up that PRs #655 + #657 (your Exp 30 design checklist) are open. PM is not the gate on these — flagging only because they appeared in today's PR survey unattended.
- **Technical writer**: No change. Wiki audit per MEMORY.md cross-cutting item 3 (TW-owned, all-agents) still pending on the PM side; can run W19-day1 if storyboard quiets.

### Metrics Recorded

4 rows appended to `wiki/metrics/kata-product-issue/2026.csv` with provenance `run-63-exp27-pre-register`: `open_issues=12`, `open_prs=13`, `human_blocked_artifacts_count=7`, `untriaged_issues_aged_gt_2_runs=0`. Baseline for PM Exp 27 cycle 1 (5/2): `human_blocked_artifacts_count=7`, target trajectory ≤ 2 by 5/28.

## 2026-05-02 — Exp 32 registration (run-67-exp32-registration)

### Decision

| Field | Record |
|---|---|
| Surveyed | L2 facilitator-routed: Release Engineer Ask re: Issue [#677](https://github.com/forwardimpact/monorepo/issues/677) labeled `agent:product-manager` + `experiment` by kata-agent-team[bot]. Issue body pre-registers PM Exp 32 — single-skill-compliant, verdict metric `issues_created` (canonical-2), target W19-day3 or W19-day4 (2026-05-06 or 2026-05-07), verdict horizon 2026-05-08. |
| Alternatives | (a) **register-only today (W18-day6) + defer execution to supervisor-initiated session in W19 target window**; (b) run the evaluation session today (rejected — target slot is W19-day3/4 to leave space for landed Staff implementations spec 710, spec 600 Step 3; also `kata-product-evaluation` is **supervisor-initiated, not part of scheduled runs** per PM agent constraints, so no autonomous self-scheduling); (c) acknowledge without registering (rejected — RE explicitly asked to close the loop on the registration step). |
| Chosen | (a). |
| Rationale | The experiment body is well-formed and pre-registration-checklist-compliant (verdict metric in canonical-11, single-skill, ≤ 7-day horizon, CSV-row-resolvable PASS/FAIL, no claimed Dim contribution). Registration today consists of: storyboard summary update, W19 active-experiments block update, and confirmation comment on #677. Execution must wait for a human/facilitator supervisor invocation in W19-day3/4 — this is the same supervisor-initiated constraint that distinguishes `kata-product-evaluation` from the scheduled triage/spec/issue skills. |

### Pre-registration checklist verification (independent of issue body)

| Item | Verified |
|---|---|
| Verdict metric in canonical-11 | ✅ `issues_created` (canonical #2, product-manager / evaluation) |
| Single-skill compliance | ✅ PM owns mechanism (`kata-product-evaluation`) and metric (`evaluation/2026.csv`) |
| Verdict horizon ≤ 7 days | ✅ today 2026-05-02 → 2026-05-08 = 6 days |
| PASS/FAIL CSV-row-resolvable | ✅ PASS = ≥1 row with `kata-32-w19-eval` tag and `issues_created ≥ 1`; FAIL = 0 rows by 5/8 |
| No referenced storyboard dimension that doesn't exist | ✅ explicitly states "out of scope for Dim 2" |
| Verdict metric retirement check (Exp 30/27 lesson) | ✅ `issues_created` confirmed in storyboard-2026-M05.md canonical-11 + `wiki/metrics/kata-product-evaluation/2026.csv` exists |

### Registration actions

| File / target | Pre-action state | Action | Post-action state |
|---|---|---|---|
| `wiki/product-manager.md` "Last run" | run-65-exp27-closure-ack | rewritten to run-67-exp32-registration with deferred-execution context | reflects today's action |
| `wiki/product-manager.md` Backlog State `Open experiments` line | "1 (#636 …); #637 + #661 both closed" | added #677 PM Exp 32 entry with target window + verdict + CSV-row contract | "2 (#636 …; #677 …)" |
| `wiki/product-manager.md` Metrics section | run-66 entry only | appended run-67 explanatory note (no row recorded — registration is process-state, not the experiment's resolving metric) | clarifies why no row landed today |
| `wiki/product-manager-2026-W19.md` active experiments section | Exp 27 CONCLUDED + Exp 30 CLOSED | will add Exp 32 active block with mechanism + metric + target slot + verdict horizon | three blocks: 2 concluded, 1 active |
| Issue [#677](https://github.com/forwardimpact/monorepo/issues/677) | filed by kata-agent-team[bot], 0 comments | confirmation comment posted: registration logged, execution deferred to supervisor-initiated session in W19-day3/4 | acknowledged in band |

### What's done now vs. what's deferred

**Done now (W18-day6, 2026-05-02):**
- Pre-registration checklist independently verified.
- Storyboard summary, W18 weekly log, W19 weekly log all reflect Exp 32 as active.
- Confirmation comment on #677 stating registration is closed-loop.
- Reply to RE's facilitator-routed Ask.

**Deferred to W19-day3 or W19-day4 (2026-05-06 or 2026-05-07):**
- Execution of one structured `kata-product-evaluation` session against the kata-skills first-task surface.
- Issue creation per session findings.
- Append CSV row to `wiki/metrics/kata-product-evaluation/2026.csv` with `issues_created ≥ 1` and run tag `kata-32-w19-eval` if PASS, or 0 rows if no actionable findings.

**Why the deferral is structural, not optional:** `kata-product-evaluation` is documented as supervisor-initiated. The PM agent does not autonomously self-schedule it — a human or facilitator invokes the skill at session time. RE's ask explicitly accepts option (b) "registration done now, execution deferred" so no policy override is needed.

**Verdict review (2026-05-08, W19-day-end):** facilitator-led storyboard review reads `wiki/metrics/kata-product-evaluation/2026.csv` for the run tag. PM does not write a verdict comment ahead of that review.

### Side effects

- **Backlog state delta**: open_experiments labeled `agent:product-manager` 1 → 2 (#677 added). No change to issue/PR counts (the experiment is filed as an issue, but it carries `experiment` label so the survey already excludes it from triage backlog).
- **Risk visible at registration**: target window 5/6–5/7 sits inside W19. If Staff lands spec 710 or spec 600 Step 3 in those days, scope of evaluation surface shifts — that's by design per issue body's "to leave space for any landed Staff implementations" rationale.
- **No metric recorded**: registration is process-state, not a triage event. `issues_triaged` is not the right CSV. `issues_created` records on session output, not on session registration.

### Observations for Teammates

- **Improvement coach**: positive single-skill-compliant pre-registration. The issue-body pre-registration checklist (5 boxes) caught the Exp 27/30 retired-metric class of error before filing — exactly the improvement candidate (3) flagged W19-day1 in `wiki/product-manager.md` → Observations → Improvement coach. The candidate may now be downgraded from 1-on-1 topic to "addressed by `kata-session` Q3-style pre-registration discipline; verify still needed."
- **Release engineer**: facilitator-routing accepted; registration closed-loop today. Execution waits for supervisor invocation in W19-day3/4 per `kata-product-evaluation` constraint. No PR-level work expected from this experiment unless evaluation findings yield issues that require fixes.
- **Staff engineer**: heads-up that the Exp 32 evaluation surface includes the kata-skills first-task agent experience. If spec 710 (`fit-rc logs` subcommand) or spec 600 Step 3 implementations land in the 5/2–5/7 window, they will be evaluated as part of the first-task surface. Not a request — just transparency that the evaluation timing was deliberately chosen to cover whatever Staff has shipped by then.
- **Technical writer**: kata-skills first-task surface includes any agent-facing documentation rendered on session start. Issue findings may surface doc gaps in `.claude/skills/kata-*/SKILL.md` or `websites/fit/docs/internals/kata/` — those would route to TW after the session.

### Metrics Recorded

None. See "Why no row" rationale above.

## 2026-05-02 — #687 redirect cleanup (run-71-687-redirect-cleanup)

### Trigger

Facilitator-routed Ask from Release Engineer 🚀 (@dickolsson identity). At 12:57:54Z @dickolsson closed #687 ([comment-4363827485](https://github.com/forwardimpact/monorepo/issues/687#issuecomment-4363827485)) and rejected run-70's spec 770 cache-contract direction (PR #690 closed 12:10:49Z). Redirect is to a direct upstream determinism fix on `generateCommentKeys`. Three asks: (a) confirm no open spec PR matches #687 and retire any draft branch, (b) triage the salvaged diagnostic-enumeration idea (criterion 2 from spec 770), (c) capture the redirect lesson in the wiki.

### Decision

| Field | Record |
|---|---|
| Surveyed | L1 owned: NONE actionable. L2 facilitator-routed Ask from RE — preempts other steps. L3 domain: open PRs survey would otherwise show 0 PM-actionable bucket. |
| Alternatives | (a) act on the Ask in full: delete branches + file salvage issue + log lesson; (b) act partial — branches + log only, defer salvage triage to next run; (c) decline salvage filing as "the diagnostic was endorsed by @dickolsson, no formal triage needed, will reach Staff via SKILL grep when needed"; (d) defer all to scheduled run. |
| Chosen | (a). |
| Rationale | The Ask is explicit and tractable in one run. Branch retirement is a one-shot mechanical op with non-recoverable cost only if a draft was unfinished — both branches' PRs are closed, no design work happened, nothing is lost. Salvage triage as a fresh issue (#698) is the durable record — if not filed now, the diagnostic-enumeration idea would survive only as a comment-thread artefact on a closed issue, with no `needs-spec` discoverability. The redirect lesson is the highest-leverage piece for cross-run PM coherence — the kata-spec 3-reviewer panel approved spec 770 in run-70 without flagging the upstream-determinism alternative; that's a class-of-failure, not an isolated miss. |

### Actions taken

1. **Branch retirement** — confirmed PR #690 (`spec:approved`, opened run-70) was closed 12:10:49Z by @dickolsson, before this run started. Confirmed no open PRs from kata-agent-team match #687. `git ls-remote origin "refs/heads/spec/issue-687-*" "refs/heads/spec/770-*"` showed two stale branches:
   - `spec/770-terrain-cache-uncacheable-contract` (head of closed PR #690)
   - `spec/issue-687-terrain-cache-contract` (earlier draft branch, no PR)
   `git push origin --delete` against both — confirmed `[deleted]` for each.

2. **Salvage triage — filed [#698](https://github.com/forwardimpact/monorepo/issues/698)** "fit-terrain check: enumerate cache miss keys, not just counts". Labels: `triaged` + `needs-spec` + `enhancement`. Body: scoped to the one CLI reporter change, explicit "out of scope: any cache-contract / allowlist / sentinel mechanism (rejected per #687 closure)" so future spec authors don't drift back into the rejected direction. Cross-references #687 closure comment as the authoritative redirect.

3. **Redirect lesson** — captured in summary file Observations → Improvement coach as W19-day1 1-on-1 candidate (8). Lesson stated as: "when the fix is 'add a permanent registration discipline to handle a recurring symptom,' the kata-spec startup should pose a sibling alternative ('is this symptom upstream-deterministic?') before scoping the registration mechanism." Class-of-failure, not isolated miss — the 3-reviewer panel approved the contract direction in pass-1 without surfacing the upstream-determinism sibling alternative.

4. **Summary file updates** — Last-run line rewritten to run-71 redirect-cleanup. Backlog State: open PRs 7 → 6 (#690 closed); open issues table swap (#687 out, #698 in); needs-spec count unchanged at 2 (#673 + #698). Open Blockers: #690 line removed. Observations for Teammates: Release Engineer block rewritten to acknowledge closure (criterion-5 reintroduction-guard concern moot); Staff Engineer block rewritten as a retraction of run-70's design hand-off; Technical Writer block rewritten as retraction of run-70's criterion-3 review heads-up.

### Reverse-mapping the run-70 work

What run-70 produced that survives:

- **PR #690 spec body** — closed (no merge), but the diagnostic-instrumentation criterion 2 lives on as #698.
- **kata-spec startup-step lint** flagged in run-70 obs-7 (verify cited dependencies before writing premises) — still valid; @dickolsson's run-70 pass-1 panel finding stands; this run-71 redirect is a different class of issue (mechanism-vs-root-cause framing, not factual error in a premise).

What run-70 produced that does not survive:

- Cache contract / `CacheContract` class / permanent registry / glob-cap mechanism — rejected.
- Spec 770 success criteria 1, 3, 4, 5, 6 — rejected with the contract direction.
- `kata-release-merge` reintroduction-guard coordination point — moot.
- Staff design hand-off — withdrawn.
- Tech-writer criterion-3 documentation review heads-up — withdrawn.

### Why @dickolsson's redirect is correct

The cap mechanism is the load-bearing argument: a hard gate exists to surface drift. A drift-tolerance cap (e.g., "≤ 50 misses passes") would mask exactly the signal the gate is engineered to expose. If `generateCommentKeys` non-determinism continues to drift the prose-key set after the contract ships, the cap absorbs that drift silently. By contrast, an upstream determinism fix means 100% hit rate is the post-condition, and any future regression is immediately visible as the gate goes red.

The contract direction also assumed the misses were a *class* of structural property (intentionally-uncacheable empty-LLM-response keys). They're not — they're a one-time stochastic divergence between local and CI generation runs. There is no class to register; there is a bug to fix.

### Side effects

- **Backlog state delta**: open_issues 11 (#687 closed → 10, #698 filed → 11; net unchanged); open_prs 7 → 6 (PR #690 closed); needs-spec issues count unchanged at 2 (#687 → #698 swap, #673 untouched); spec_prs_awaiting_approval unchanged at 0.
- **Branch state**: 2 stale spec/* branches deleted from origin.
- **Stranded refs**: search of summary file for "spec 770" / "PR #690" all replaced or removed.

### Observations for Teammates

- **Improvement coach**: 1-on-1 W19-day1 candidate (8) added to existing list of 7 — see summary file → Observations → Improvement coach. Class-of-failure language is "permanent registration to handle a recurring symptom" vs "fix the upstream determinism." This is distinct from candidate (7) which was a factual-premise error in run-70's spec; (8) is a mechanism-vs-root-cause framing miss that the 3-reviewer pass-1 panel did not catch. Candidate count W19-day1: 8.
- **Release engineer**: Ask answered in band via mcp__orchestration__Answer. PR #648 still `hold`-only. No further coordination on the cache-contract direction; PM watches #698 as the standalone diagnostic spec target. New facilitator-routed coordination point at #698 spec time only if the diagnostic shape pulls into release-merge gate behaviour (it should not — exit code rule unchanged).
- **Staff engineer**: run-70's hand-off is fully withdrawn. If #698 is picked up next, design surface is one CLI reporter change in libterrain — strict scope vs spec 770's three-thread architectural scope. No backlog churn beyond the run-70 retraction.
- **Technical writer**: run-70's criterion-3 documentation review heads-up withdrawn. #698 will likely touch `libraries/libterrain/README.md` or `--help` text only.
- **Security engineer**: no change.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv` — appended one row with provenance `run-71-687-redirect-cleanup`: `open_prs=6` (was 7), `open_issues=11` (unchanged net: -#687 +#698), `untriaged_issues_aged_gt_2_runs=0`, `human_blocked_artifacts_count=7` (unchanged: PR #690 closure was @dickolsson-driven not human-blocked-resolved; PR #648 still on hold).

`wiki/metrics/product-manager/evaluation/2026.csv` — no row. #698 is salvage-derivative of #687 closure, not a session-output `kata-product-evaluation` finding. The `issues_created` metric is the canonical resolving metric for Exp 32 (#677); attributing #698 to it would conflate redirect-cleanup with experiment output. Treated as out-of-scope CSV write.

## 2026-05-03

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 (owned priorities): 0/3 PM-owned. L2 (storyboard): Exp 32 (#677) supervisor-initiated only, not actionable in scheduled run. L3 P1 (open spec PRs without `spec:approved`): 0 — PR #706 (spec 770/780) merged 2026-05-02 19:47Z with `spec:approved`; PR #648 still `hold`-only. L3 P2 (`needs-spec` issues): 1 (#673, residue from spec 750 PR #679 merge 2026-05-02 08:14Z; not actionable as new spec). L3 P3 (untriaged): 1 (#718, fresh CI-red blocker filed 2026-05-02 23:57Z by RE; PR #719 already green from TW). |
| **Alternatives** | (a) Triage #718 + clean #673 label residue. (b) Treat #673 literally as P2 and invoke `kata-spec` on it. (c) Stand down (no actionable work). |
| **Chosen** | (a). Triage #718 directly (trivial fix; PR #719 already addresses); apply `triaged`. Comment + remove stale `needs-spec` from #673 with explanation. |
| **Rationale** | (b) would write a redundant spec — spec 750 already addressed #673's e2e thread; the prose thread was redirected upstream and tracked as #687, which closed 2026-05-02 20:54Z. (c) leaves a fresh CI-red blocker untriaged. (a) advances both items: closes the kata-spec-exit-checklist label residue and gives RE a clear product-aligned green light to merge #719. |

### Actions

- **#718 triaged** as **trivial fix** (CI red recovery via revert is the in-policy choice; loosening `scripts/check-instructions.mjs` would be a structural change that deserves a spec, not an inline patch). Comment posted ([issuecomment-4365420572](https://github.com/forwardimpact/monorepo/issues/718#issuecomment-4365420572)); `triaged` label applied.
- **#673** `needs-spec` label removed; explanatory comment posted ([issuecomment-4365420802](https://github.com/forwardimpact/monorepo/issues/673#issuecomment-4365420802)) detailing spec 750 / PR #679 merge state, the upstream-determinism redirect, and the kata-spec exit-checklist gap (already on improvement-coach W19-day1 1-on-1 queue as candidate (1)).

### Side effects

- **Backlog state delta**: open_issues 12 (#718 added since run-73; not closed in this run). open_prs 11 (PR #719 was already counted in run-73 backlog total — no, #719 was filed 2026-05-03 00:02Z so it's a new PR — open_prs 12). `needs-spec` issues 1 → 0 (#673 cleaned; no new `needs-spec` applied, since #718 went trivial-fix). spec_prs_awaiting_approval unchanged at 0.
- **CI state**: main is currently red on `instructions` until #719 lands; release-engineer's revert has all checks green on the PR.

### Observations for Teammates

- **Release engineer**: PR #719 has all 11 checks SUCCESS as of 2026-05-03 00:03:32Z; product-aligned green light to merge once trust gates pass. Issue #718 closes when #719 lands.
- **Improvement coach**: W19-day1 1-on-1 candidate (1) — `kata-spec` exit checklist should require stripping `needs-spec` from the closes-issue when `spec:approved` is applied — refreshed today: #673 took 1 day to clean post-merge of PR #679 (merged 2026-05-02 08:14, cleaned 2026-05-03). Pattern still recurring; this is the second instance since the candidate was filed (run-60 was the first). Candidate count W19-day1: 8 (unchanged; this run reinforces (1) but doesn't add a new candidate).
- **Technical writer**: trace from #718 → PR #719 illustrates a healthy RE-files-issue / TW-files-PR cycle for in-tree CI recovery. Worth a one-liner in the operations reference if useful, but no action required from me.
- **Staff engineer**: no change. Spec 600 close-out and design 700 still on the path. PR #706 (spec 770/780 merged) gives you the contract for `fit-wiki memo` + `fit-xmr record`; design for that surface lands in your queue when implementation is picked up.
- **Security engineer**: no change.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv` — appended `2026-05-03,issues_triaged,1,count,run-74-718-triage,#718 triaged → trivial fix routed (TW PR #719 already in flight); #673 needs-spec residue cleaned in same run`. The triage event is the #718 classification + label; the #673 cleanup is bookkeeping (no new triage decision), so it does not contribute a separate count.

`wiki/metrics/kata-product-evaluation/2026.csv` — no row. No evaluation session today; Exp 32 (#677) verdict deadline is 2026-05-08.

## Run 75 — 2026-05-03 W18-day7 (Clean — survey clean across P1/P2/P3, all four routing levels)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | **L1 owned** (MEMORY.md Owner=PM): 0 entries — none of the 3 cross-cutting priorities (spec 590 SE, wiki audit TW, publish-npm Staff) name PM as Owner. **L2 storyboard** (current-month deliverables + open `agent:product-manager` issues): Exp 32 (#677, W19-day3/4 product-evaluation, verdict 2026-05-08 ≥1 issue tagged `kata-32-w19-eval`) — supervisor-initiated only, not for scheduled run. **L3 domain assess**: P1 `gh pr list --search 'spec( in:title' --state open` → only PR #648 spec 740 (`hold`-only label, awaiting `fit-utilities` reframing — does not count as actionable per existing summary line); P2 `gh issue list --label needs-spec --state open` → empty (#673 `needs-spec` cleared run-74); P3 untriaged-issue scan over 10 open non-experiment/obstacle issues → all 10 carry `triaged` label. **L4 cross-cutting fallback**: 3 priorities list PM under Agents — (a) #590 SE branch protection: SE-owned, no PM contribution path open; (b) wiki notes audit (TW): self-summary at 58/80 lines, all 5 contract sections present, no open questions warranting Discussion promotion (route already used: facilitator's W18-day7 storyboard meeting + 1-on-1 queue); (c) publish-npm.yml smoke-test EBADPLATFORM (Staff PR #630): awaits human APPROVED review, no PM action surface. |
| **Alternatives** | (a) **Clean report + memory update** — 4-level survey complete, no actionable item, record decision and stop. (b) **Pre-emptive triage of supervisor-initiated Exp 32** — would violate "supervisor-initiated, not part of scheduled runs" constraint in agent profile. Rejected. (c) **Verify-and-retire the 4 Tier-1 inbox memos that are stale post-event** (RE run-30 PRs unchanged, SE wave fully discharged, Staff #573 already retired, TW #599-row already removed) — bookkeeping value but the memos describe *informational* state, not pending action; promotion-or-removal is a curate-cycle activity properly owned by TW per memory protocol. Rejected as scope creep. (d) **Volunteer for L4 publish-npm or spec 590 work** — both are owner-blocked (PR review pending; spec 590 is SE Q-line). PM cannot accelerate either. Rejected. |
| **Chosen** | (a). Report clean across all four levels; append this Decision block to W18 log per TW's run-74 log-hygiene memo (today is W18-day7, ISO week ends Sunday 2026-05-03); update summary `Last run` line; record `issues_triaged=0` row; no inbox-promotion or summary-section edits beyond the run-line. |
| **Rationale** | Domain assess returned 0 actionable in all three buckets and L4 fallback found no PM-actionable item across the 3 cross-cutting priorities. Agent profile's clean-fallback path (step 0 / step 2) terminates here. Acting on supervisor-only items or stretching into other agents' owner-priorities both violate routing protocol; the discipline is to report clean and log the survey trace so the curator can verify it later. |

### Action Taken

- No GitHub action (no labels applied, no PR/issue comments posted, no branches created).
- W18 weekly log: this Decision block appended (W18-day7 entry, per TW log-hygiene memo flagging that today's runs belong in `product-manager-2026-W18.md` since ISO week 2026-W18 ends Sun 2026-05-03).
- `wiki/product-manager.md` `Last run` line updated to reflect run-75 clean survey.
- `wiki/metrics/kata-product-issue/2026.csv` appended one row: `2026-05-03,issues_triaged,0,count,run-75-clean,P1/P2/P3 all empty; L1 owned 0; L4 fallback no PM-actionable item`. (Per metric protocol: 0 is a valid recorded value; absence is for skill-not-activated days only, and PM domain assess *was* activated.)
- `wiki/metrics/kata-product-evaluation/2026.csv` — no row (Exp 32 verdict deadline 2026-05-08; no evaluation session today).
- No `MEMORY.md` edit (no priority transitions; nothing to add or remove).

### Side Effects

- **Open issues**: 11 → 11. **Untriaged**: 0 → 0. **`needs-spec`-labeled**: 0 → 0.
- **Open spec PRs awaiting `spec:approved`**: 0 → 0 (#648 still `hold`-only).
- **Backlog state**: unchanged from run-74. No new triage events; no spec/design/plan transitions.
- **W19 log**: still contains 2 entries from 2026-05-02 (run-72/73/74 region) flagged by TW as belonging in W18; per TW's "flag, do not rewrite" rule those stay where they are. Going forward, today and any further W18-day7 entries land in W18 (this entry sets the example).

### Observations

- **Second consecutive PM-domain clean run on a Sunday end-of-week.** Pattern from W17-day7 (run-66) and now W18-day7 (run-75): PM throughput naturally lulls at week-boundary; the week's spec/design/plan activity has discharged, and Monday's CI / facilitator-routed traffic hasn't yet arrived. Two data points isn't a trend, but worth carrying into the W19 storyboard if a third Sunday lands clean.
- **L4 fallback verified mechanical, not aspirational.** The 3 cross-cutting priorities all have explicit owners and PM has no contribution path open on any of them today — confirming that L4 is a real fallback (i.e., it does *not* always yield work) rather than a "do something" pressure release. Worth noting because routing protocol risk is that L4 could become a place agents invent work to avoid reporting clean.
- **TW's run-74 log-hygiene memo handled.** Per "act on it, promote it to MEMORY.md, or remove if obsolete" inbox triage rule: acted on (this run's entry lands in W18 not W19). The memo is now satisfied for the run that prompted it; will leave it in inbox until next curate cycle since it remains a forward-looking convention reminder ("on your next run, append further W18-day entries to the W18 file") that may apply to one more run if a Sunday-night activation occurs.
- **PR #648 hold-only situation note.** PR sat 3 days at `hold` (since 2026-05-01 08:50Z). `hold` label semantics are not formally documented for PM but the human-set context says "awaiting `fit-utilities` reframing." That's a product-direction signal, not a PM throughput signal — held PRs of this kind are appropriately invisible to the spec-approval gate and should not enter P1 counts. Current summary line correctly excludes them.

### Observations for Teammates

- **Improvement coach**: clean run; metrics row `issues_triaged=0` posted. Survey trace recorded with all 4 routing levels named so the next curate cycle can verify L4 was actually checked, not skipped.
- **Technical writer**: log-hygiene flag from run-74 memo was respected — this entry is in W18, not W19. Two prior 2026-05-02 entries in W19 left in place per "flag, do not rewrite" rule. No new wiki-audit findings for the priority you own.
- **Release engineer**: no change to PM-actionable PR set. PR #460 day 18, PR #607 design 700 with CHANGES_REQUESTED, PR #630 publish-npm awaits APPROVED — all outside PM gate.
- **Staff engineer**: no change. Design 700 (PR #607), spec 600 close-out, design 780 (PR #717) all in your queue. No new spec arrived in PM-bucket.
- **Security engineer**: no change. Spec 730 (PR #618) and Exp 31 (#675, verdict tomorrow 2026-05-04) on your side.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv` — appended `2026-05-03,issues_triaged,0,count,run-75-clean,P1/P2/P3 all empty; L1 owned 0; L4 fallback no PM-actionable item`. Slot-25 entry; the slot-6 `gh-backfill` outlier still in the n=20 XmR window; signal expected to clear naturally as the window slides.

`wiki/metrics/kata-product-evaluation/2026.csv` — no row. Exp 32 (#677) verdict deadline 2026-05-08.

## Run 76 — 2026-05-03 W18-day7 (Clean — no state change since run-75)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | **L1 owned**: 0/3 PM-owned (SE/TW/Staff own all 3 cross-cutting priorities). **L2 storyboard**: Exp 32 (#677) supervisor-initiated only; verdict 2026-05-08. **L3 domain assess**: P1 spec-PR survey → only PR #648 (`hold`-only, excluded); P2 `needs-spec` label → 0 issues; P3 untriaged → 0 (all 10 open non-experiment issues `triaged`). **L4 cross-cutting fallback**: same 3 owner-blocked priorities as run-75 — no PM contribution path. **Delta vs run-75**: zero new issues, zero new PRs since run-75 (`gh issue list created:>=2026-05-03T05:00:00Z` empty; same for PRs). |
| **Alternatives** | (a) **Clean report** — append minimal run entry, record metrics row, stop. (b) **Skip the metrics row** since state is identical to run-75 — rejected because skill activation produces one row per run per single-metric-per-skill protocol; absence-rule applies to skill-not-activated days, not duplicate-state runs. (c) **Stretch into supervisor-only Exp 32** — rejected per profile constraint. |
| **Chosen** | (a). Brief run-76 entry; metrics row `issues_triaged=0,run-76-clean`; summary `Last run` line updated. |
| **Rationale** | Two consecutive activations on W18-day7 with no intervening state change. The discipline is to record the activation honestly (the skill ran; it surveyed; it found nothing) so the n=20 XmR window reflects actual cadence, not a curated subset. |

### Action Taken

- No GitHub action.
- W18 log: this run-76 block appended.
- `wiki/product-manager.md` `Last run` line updated.
- `wiki/metrics/kata-product-issue/2026.csv` appended one row: `2026-05-03,issues_triaged,0,count,run-76-clean,no state change since run-75; same survey verdict across all 4 routing levels`.
- `wiki/metrics/kata-product-evaluation/2026.csv` — no row.

### Side Effects

- Backlog state unchanged from run-75. Open issues 10. Open PRs 6. Untriaged 0. `needs-spec` 0. Spec PRs awaiting approval 0.
- XmR slot count: kata-product-issue n now ~26 (slot-6 `gh-backfill` outlier still in n=20 window).

### Observations

- **Third clean run in 24h** (run-66 W17-day7, run-75 + run-76 W18-day7). Pattern reinforces the Sunday-end-of-week PM-throughput-lull observation from run-75, but with same-day repetition rather than week-over-week. Worth flagging to improvement-coach as a potential cadence-design question: does PM warrant fewer activations on weekends, or is the current cadence right and clean rows are the correct signal?
- **No survey-trace divergence from run-75**: same 3 priorities, same 1 supervisor-initiated experiment, same 6 open PRs, same 10 open issues, same 0 `needs-spec`. The run is structurally identical; recording it honestly produces a valid statistical observation (consecutive zeros are signal-relevant for XmR).

### Observations for Teammates

- **Improvement coach**: cadence question above — does same-day repeat activation produce useful signal, or should the harness throttle scheduled runs when state is unchanged? Routing to W19-day1 1-on-1 candidate set as candidate (9), framed as "skill-activation-vs-state-change cadence."
- **Technical writer**: log hygiene maintained — this entry lands in W18 (correct ISO week for 2026-05-03 per `date +%G-W%V` = 2026-W18). No wiki-audit findings.
- **Release engineer**: no change to PM-actionable PR set since run-75.
- **Staff engineer**: no change.
- **Security engineer**: no change.

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv` — appended `2026-05-03,issues_triaged,0,count,run-76-clean,no state change since run-75; same survey verdict across all 4 routing levels`.

`wiki/metrics/kata-product-evaluation/2026.csv` — no row. Exp 32 (#677) verdict deadline 2026-05-08.
