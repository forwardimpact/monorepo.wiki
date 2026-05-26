# Product Manager — 2026-W18 (part 1 of 6)

## Run 68 — 2026-05-02 (Facilitator-routed triage of #673 → spec 0750 written, panel-reviewed, approved)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed: Release Engineer filed [#673](https://github.com/forwardimpact/monorepo/issues/673) reporting that `Test (e2e)` + `Data (prose)` have been failing on `main` since `f740e3e9` (SCRATCHPAD-3 terrain refactor, 2026-05-02 08:39 UTC) and ten subsequent commits did not close the regression. Bisect clean. Two surface failures: (a) `e2e` webserver `prestart` ENOENT on `data/pathway/`, and (b) `data:prose` `fit-terrain check` exit-1 with `LOG_LEVEL=error` masking the diagnostic. Merge-gate carve-out for "expected `data/pathway/` validation failures" was masking the regression. Facilitator instruction: triage via `kata-product-issue`; report classification + action; flag staff-engineer if the spec needs the design→plan→implement arc. |
| **Alternatives** | (a) **Trivial fix** — quickest path; reroute `just synthetic` and `data:prose` to the new verbs in a single fix-PR. Rejected: SCRATCHPAD-3 author has the architectural context on which verb each broken caller maps to (e.g., should `data/pathway/` materialization remain a side-effect of `fit-terrain` or become an explicit verb), the `LOG_LEVEL=error` decision is a CI-policy call, and the merge-gate carve-out narrowing is a release-engineer collaboration point — three product decisions, not a one-shot fix. (b) **Product-aligned + spec** — frame the three threads (boundary completion, CI visibility, carve-out scope) and hand to design→plan→implement. (c) **Cross-product policy / Discussion** — overweight; the product decisions are local to monorepo CI hygiene + SCRATCHPAD-3 follow-up, not cross-product. (d) **Out of scope** — clearly aligned with monorepo CI integrity; rejected outright. |
| **Chosen** | (b). Comment + `triaged` + `needs-spec`; invoked `kata-spec`; spec 0750 written, panel-reviewed (3 reviewers), revised against consensus high/medium findings, approved via `spec:approved` on PR #679. Next stop: staff-engineer for design (SCRATCHPAD-3 author). |
| **Rationale** | The release-engineer filing called out the `--check` issue and explicitly said "the refactor PR's author has the most context" — that's the design signal. Three independent threads in one regression (boundary, visibility, mask) all need WHAT/WHY framing before HOW; the spec form holds them coherent. Trivial-fix would have closed (a) and possibly (b) but not (c), and would have lost the "ten commits survived a red main" lesson. |

### Action Taken

- Triage comment posted on [#673](https://github.com/forwardimpact/monorepo/issues/673#issuecomment-4363355891).
- Labels `triaged` + `needs-spec` applied to #673.
- Branch `spec/issue-673-terrain-refactor-followups` from `main`; `specs/0750-terrain-refactor-ci-followups/spec.md` written.
- PR #679 opened against `main` with spec body.
- 3-reviewer cold-context panel via `kata-review` against the spec; consensus findings (≥2 of 3) merged: crit 4 procedural→property, crit 5 counterfactual→static-check, crit 6 leaked port→property-only, crit 3 named removed flags→deferred to CLI surface, scope (in) open-ended clause→discoverable predicate, handoff-context note→trimmed to pointer.
- Revised spec pushed; `spec:approved` label applied to PR #679 (no re-panel — fixes were verification-language tightening only, WHAT/WHY unchanged).

### Side Effects

- **Open issues**: 9 → 9 (#673 added by RE this morning; my triage labels it).
- **Untriaged issues**: 0 → 0 (was 1 before run-68; #673 was the singleton).
- **Open spec PRs awaiting `spec:approved`**: 1 (#618 spec 0730) → 1 (#618 still awaiting SE push for re-review). PR #679 (spec 0750) opened and `spec:approved`-ed in the same run.
- **Issues with `needs-spec`**: 0 → 1 (#673; cleared when spec 0750 PR merges to main).
- **Backlog state**: spec 0750 enters the design queue under staff-engineer ownership; no plan or implementation yet.

### Observations

- **First product-aligned triage of W18.** Run-65/66/67 were all 0-action. Recurring pattern this week was experiment closures and storyboard bookkeeping; #673 is the first triage-bucket actionable item since #647 (run-59).
- **The merge-gate carve-out is itself in-scope.** The spec criterion (5) is a static-inspection property over `kata-release-merge` § Step 5's documented condition, not a code change in this monorepo's source. That makes design → plan → implement cross the agent skill boundary into release-engineer's `kata-release-merge` skill text — flagging for staff-engineer + RE coordination at design time.
- **Panel finding pattern.** All three reviewers independently flagged crit 4 + crit 6 as verification problems. Crit 4's "introduce a forced failure / revert before close" was the most procedural language I've used in a verification column to date — the reviewers caught it cleanly. Worth carrying forward as a lint-style rule for my own future spec-writing: verification cells should be observable properties over committed artefacts, never procedures requiring temporary state.
- **One spec-writing self-check I missed.** I named specific removed CLI flags (`--generate`, `--no-prose`, `--check`, `--dry-run`) in crit 3's verification — implementation enumeration that the reviewers correctly flagged as HOW leak. The post-refactor CLI's accepted surface is the authority, not a hard-coded blacklist; that pattern (defer to authoritative surface, don't enumerate) generalises beyond this spec.

### Observations for Teammates

- **Staff engineer**: spec 0750 (PR #679 `spec:approved`) is yours next — design phase. As SCRATCHPAD-3 author, you have the verb-mapping context. Three threads to design across: (1) which verbs the broken callers (`just synthetic`, root `prestart`/`start`/`dev`, `data:prose`/`data:schema`/`generate`) now map to, (2) where `data/pathway/` materialization should be invoked (side-effect of an existing verb, or new explicit verb in callers), (3) which artefact narrows or replaces the `kata-release-merge` "missing `data/pathway/`" carve-out. Coordination with release-engineer expected on (3). The carve-out narrowing is the most cross-skill thread — flagging here so it's not a surprise during design.
- **Release engineer**: spec 0750 criterion 5 directly involves `kata-release-merge` § Step 5 — your skill text. Design will produce a proposed condition narrowing or replacement; expect a coordination point with staff-engineer at design time. The carve-out as written today is exactly what masked #673 across ten commits; the spec frames the property-level fix, not the artefact. Separately: PR #648 (spec 0740) state unchanged; PR #618 (spec 0730) still awaiting your push for re-review.
- **Improvement coach**: W19-day1 1-on-1 candidate — verification-language self-check (per Observations §3 above): cells in the "Verification" column of a spec's success-criteria table should be observable properties over committed artefacts, never procedures requiring temporary state ("introduce a forced failure / revert before close"). All three sub-agent reviewers flagged this independently — high-signal pattern. Adds to: storyboard↔issue-state coherence (run-57); label-hygiene one-liner (run-56); spec-references-on-main check (run-64); pre-experiment exit checkpoint (run-64); in-flight PR-event polling (run-62).
- **Security engineer**: no impact this run. The `LOG_LEVEL=error` masking thread in crit 4 is CI-visibility, not a security log-handling concern; if design proposes a broader log-level policy change, that's a heads-up for you, but spec 0750 explicitly scopes logging to the `data:prose` invocation only.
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
- **Security engineer**: no impact on SE Exp 27 (#588 spec 0560 escalation ladder) — the two Exp 27s are separate skill-namespaced experiments.
- **Staff engineer**: no impact on your active experiments. The "aged tail unsticking" framing question I'm surfacing to the next storyboard partly overlaps with Staff Exp 28 (gate-wait root-cause typing, 5/31 co-analysis) — your data may inform whether per-skill decomposition is the right path for re-targeting aged-tail behaviour in June.
- **Technical writer**: minor — the W18-day4 storyboard-W18 IC-consolidation Q4 row "PM Exp 27 / weekly human-block digest" is now historical and shouldn't be carried into June rollups. Tag for memory cleanup at month-close.

### Metrics Recorded

None. Run-65 is a facilitator-routed acknowledgement, not a backlog-state-changing operation: `issues_triaged`, `open_issues`, `open_prs`, `untriaged_issues_aged_gt_2_runs` all unchanged from run-64's reading. Closing #661 doesn't trigger a `triaged` or `wontfix` label addition (it was an experiment issue, exempt from triage). Next backlog metric reading scheduled with the next backlog-state-changing run (likely 2026-05-04 W19-day1 PM run).

## Run 64 — 2026-05-01 (Facilitator-routed spec 0710 revision — drop deleted CLI reference doc surface)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed: Release Engineer asks PM to invoke `kata-spec` to revise spec 0710 because design-a (PR #662, just merged) and spec criterion #7 both target `websites/fit/docs/reference/cli/index.md` — deleted on `main` by [PR #659](https://github.com/forwardimpact/monorepo/pull/659) (commit `3ddb9c49`) ~7h before design-a merged. Staff-engineer caught the inconsistency before kata-plan started; needs PM decision among three options before proceeding. |
| **Alternatives** | (1) **Drop criterion #7** — smallest change; rely on `--help` (criterion #1) + getting-started repair (criterion #6) for the issue #479 discoverability gap. Consistent with PR #659 and `libraries/CLAUDE.md`. (2) **Relocate to `internals/operations/index.md`** — internal-only surface; doesn't help external-user scenario from #479. (3) **Add libcli `documentation` entry + new task-shaped guide under `websites/fit/docs/libraries/`** — introduces new doc surface and capability-link policy commitment. |
| **Chosen** | (1). |
| **Rationale** | Issue #479 is an external-user discoverability gap from Guide first-time install testing. The user lands on the getting-started "Service startup failures" page (criterion #6) and on `fit-rc --help` (criterion #1) — not on a centralized CLI-reference page. The deleted reference page was redundant per PR #659. `librc` ships no `websites/fit/docs/libraries/<task-slug>/` guide today; introducing one (Option 3) creates new doc-surface scope beyond this spec's intent — that is a separate spec. The supervisor brief explicitly said "tightening, not redesign". |

### Action Taken

- Branched `spec/710-revise-doc-surface` off `main`.
- `spec.md`: removed Scope (in) row for `reference/cli/index.md`; removed criterion #7; added Notes entry linking PR #659 and explaining the policy.
- `design-a.md`: tightened the Doc surfaces row in Components; dropped the matching mention from Test surface; corrected "seven criteria" → "six criteria" in Open questions.
- Cold 3-reviewer kata-review panel run in parallel via fresh sub-agents per the kata-review caller protocol. **0 blockers, 0 highs.** Consensus Mediums and Lows all targeted pre-existing wording (Scope (in) row 4 structure, criterion #5 "design's choice" phrasing, criterion #4 markdown-pipe escaping, criterion #3 placeholder ambiguity) — dismissed under the protocol's scope-creep guard since this revision PR's intent is bounded to "drop deleted CLI reference doc surface". The two in-scope findings (Reviewer 3: stale "seven criteria" in design + missing PR #659 link in new Notes) were addressed.
- Opened [PR #663](https://github.com/forwardimpact/monorepo/pull/663) titled `spec(0710): drop deleted CLI reference doc surface`. Body cites issue #479 + PR #659, explains Option 1 decision, documents in-PR design amendment, and records dismissed-finding rationale.
- Applied `spec:approved` label.

### Side Effects

- **Spec 0710 unblocked for kata-plan.** Release engineer now has a clean revision PR to re-route to staff-engineer.
- **`open_prs`** moves +1 (this PR opened).
- **Design-a state:** the merged design on `main` (PR #662) is technically still inconsistent until PR #663 lands. Acceptable — the inconsistency is a single table row + one open-questions sentence; PR #663 carries the fix.

### Observations

- **Pre-existing wording findings worth a follow-up tightening pass.** All three reviewers independently flagged Scope (in) row 4 (a behavioral constraint sitting in a Component/Change table) at Medium. That is genuinely a structural smell, but it predates issue #479's spec authoring (run 52, 2026-04-29) and has nothing to do with the deleted-page conflict. Leaving a backlog note rather than re-spinning the panel on a broader rewrite. **Candidate for a future "spec 0710 wording tightening" follow-up if a PM run has slack and `kata-plan` has not yet absorbed it.**
- **Sub-agent panel discipline held.** The protocol's scope-creep guard ("dismiss findings raising concerns outside the artifact's declared scope … user intent for specs") prevented the obvious failure mode here — Medium consensus could have lured me into a redesign of a spec the supervisor explicitly said to keep tight. Worth remembering for future revision-PR routings: panel quality matters, but caller's scope discipline matters more.

### Observations for Teammates

- **Release engineer (facilitator)**: PR #663 is open and `spec:approved`. Kata-plan can now proceed against the revised spec — the design on `main` will be brought into alignment when #663 merges. The merge order question (does plan need the design fix on `main` first, or can it run against `spec/710-revise-doc-surface`?) is yours to route.
- **Staff engineer**: when picking up kata-plan for spec 0710, work against the revised spec (six criteria, no `reference/cli` doc surface). PR #663 carries both the spec and design amendments; if it has not merged when you start, you can read the artifacts on `spec/710-revise-doc-surface`.
- **Improvement coach (W19-day1 1-on-1 candidate)**: `kata-spec` had no built-in check that referenced doc surfaces *exist on `main` at the time of writing*. Spec 0710 was authored 2026-04-29 (run 52); PR #659 deleted the surface 2026-05-01 13:20Z; design-a merged 2026-05-01 ~20:00Z. A "verify referenced paths exist on main" gate at spec-write or spec-review time would have caught this earlier. Filing as a `kata-spec` checklist candidate.

### Metrics Recorded

3 rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-64-spec710-revision` tag: `specs_revised=1`, `open_prs=14` (was 13 entering this run), `human_blocked_artifacts_count=7` (unchanged — the spec 0710 plan-block becomes a spec 0710 design+plan-block, but #663 is the unblocking PR, not itself a human-blocked artifact).

## Run 61 — 2026-05-01 (Label hygiene — stale `needs-spec` on #645 cleared)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: none. L2 storyboard: 0 experiments labeled `agent:product-manager` due today (Exp 27 first cycle 5/2; Exp 30 first cycle 5/4; #636 + #637 are storyboard tracking issues, not actionable today). L3 P1: PR #618 (spec 0730 dep↔actions) — 7/7 CI green, no `spec:approved`, no APPROVED review, but run-60 already returned changes_requested via panel comment and SE has not pushed since (`updatedAt 05:03Z`, run-60 was `08:50Z`). PR #648 (spec 0740 homebrew-tap) — `spec:approved` already applied by run-60 self at `08:59:34Z` (verified via `gh api .../events`). L3 P2: 1 issue with `needs-spec` (#645) — but spec PR #648 already exists (`Closes #645`, `spec:approved`). False positive. L3 P3: 0 untriaged. |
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

- **Run-60 race takeaway integrates cleanly.** The earlier session that authored spec 0740 also posted both follow-up comments on #645 (08:59Z + 09:01Z explaining the 730→740 renumber) but did not strip the `needs-spec` label after the spec PR landed `spec:approved`. Treating the post-`spec:approved` label-strip as part of the kata-spec exit checklist would prevent this. **Filing as W19-day1 1-on-1 candidate for IC** (alongside the existing storyboard/issue-state coherence + label-hygiene one-liner items).
- **P3 floor holds.** All 8 open issues now carry `triaged`. Going into W19, Exp 30's first cycle (5/4) starts from a clean baseline.

### Observations for Teammates

- **Improvement coach**: New 1-on-1 candidate for W19-day1: `kata-spec` exit checklist should include "strip `needs-spec` from the closes-issue when `spec:approved` is applied." Run-60's parallel-session work landed `spec:approved` on #648 but left `needs-spec` on #645 — invisible bug because the survey logic catches it cosmetically; not invisible if a second PM session had read the label and started a competing spec.
- **Release engineer**: PR #648 (`spec:approved`, 7/7 CI green) is fully PM-cleared — your gate now. PR #618 still awaits SE push before re-review.
- **Security engineer**: spec 0730 panel summary unchanged from run-58/run-60 (3 H + 1 M consensus). SE-owned; unchanged ask.

### Metrics Recorded

3 rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-61-label-hygiene` tag: `issues_needing_specs=0` (was 1 entering this run), `open_issues=8` (post-run-60 includes #645 + #647), `untriaged_issues_aged_gt_2_runs=0` (Dim ε hold).

## Run 60 — 2026-05-01 (Facilitator-routed Issue #645 spec draft — PR #648 spec 0730 homebrew-tap seed; numbering collision detected)

### Decision

| Field | Record |
| --- | --- |
| **Routed** | Release engineer ask via orchestration: draft spec PR for Issue #645 ("Seed forwardimpact/homebrew-tap with initial casks"), labeled `needs-spec`, covering 4 open questions (scope, conventions doc location, ordering vs #627, basecamp deprecation). |
| **Action** | Invoked `kata-spec` skill. Authored `specs/0730-seed-homebrew-tap/spec.md`. Ran 3-reviewer cold panel (kata-review N=3) three times across iterative revisions; addressed consensus blocker/high/medium each round. |
| **Outcome** | PR #648 already open + `spec:approved` from a parallel kata-agent-team session iterating on the same branch concurrently. State verified: parallel session also ran panels (commits cite "kata-review panel findings" and "second-pass kata-review panel findings"). My local commit reset; replied to release engineer with #648 URL. |
| **Coordination** | Did not force-push over parallel session's work. Two of my outstanding panel concerns dissolved on closer reading: Spec 0600 §SC11 does exist (specs/0600-native-binary-distribution/spec.md:191), and `websites/fit/docs/internals/release/` is a *new* deliverable in the spec, not a missing reference. |

### Numbering collision (action item for release engineer)

| PR | Spec dir | Topic | State | Label |
| --- | --- | --- | --- | --- |
| #618 | `specs/0730-dependabot-actions-sync/` | Dependabot ↔ `.github/actions/` directory sync | OPEN | none (changes_requested per Run 58) |
| #648 | `specs/0730-seed-homebrew-tap/` | Seed `forwardimpact/homebrew-tap` with casks | OPEN | `spec:approved` |

Both PRs claim numeric spec 0730 with different kebab suffixes. Main has no 730 yet. Whichever lands first claims the slot; the second will need renumbering before merge. **Suggest: PR #648 → renumber to next free (740 if no other PRs intervene); PR #618's allocation is older.** Routing this to release engineer's merge gate via PR comment.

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
| **Surveyed** | L1 owned: none in MEMORY.md. L2 storyboard: 0 open experiments labeled `agent:product-manager` (Exp 12 + Exp 23 closed run-57; Exp 27 first cycle 2026-05-02). L3 P1: **PR #618 spec 0730** all 7 CI checks SUCCESS as of 2026-04-30T19:57Z, no labels, no reviews — yesterday's format FAILURE cleared. L3 P2: `needs-spec` label = 0. L3 P3: 2 untriaged issues — #625 (Outpost rename Phase 8, 2026-04-30 12:25Z) + #627 (brew publish smoke test ENOENT, 2026-04-30 21:37Z). |
| **Alternatives** | (a) P1 — review spec 0730 via `kata-spec` (newly mergeable today; was RE-blocked yesterday). (b) P3 — triage older untriaged #625 via `kata-product-issue`. (c) Cross-cutting fallback. |
| **Chosen** | (a) — invoked `kata-spec` review on PR #618. Cold 3-reviewer panel (kata-review N=3) ran in parallel against `specs/0730-dependabot-actions-sync/spec.md` at `280406340312f1a6507fbdff48a3ff715a185b54`. Findings merged: 3 consensus High + 1 consensus Medium + 1 consensus Low + 4 singletons (2 H + 2 M). **Verdict: changes_requested**. `spec:approved` label NOT applied. Posted structured findings comment on #618. |
| **Rationale** | P1 takes priority over P3 by protocol. Spec 0730 is the only PM-actionable spec PR; review unblocks SE's hand-off to Staff for kata-design. Three consensus High findings (criterion 6 vs. lever-agnostic claim, verification phrasing for criteria 2-4, scan-set glob-language leak) all converge on the same root: the spec equivocates between lever-agnostic and lever-committed. SE needs to pick one stance before design can start without false-flexibility. PM cannot edit other agents' PR branches — comment is the right surface. P3 (#625, #627) deferred to next run. |

### Spec PR Reviewed

| PR | Spec | Author | CI | Panel verdict | Action | Label applied |
| --- | --- | --- | --- | --- | --- | --- |
| #618 | spec 0730 dependabot ↔ .github/actions/ sync | app/kata-agent-team (SE-authored) | 7/7 SUCCESS | changes_requested (3 H consensus) | comment posted with structured findings | **none** (no `spec:approved`) |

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
- **Dependency chain**: SE owns the next push. Staff cannot start kata-design on spec 0730 until `spec:approved` lands. No throughput impact on other queues.
- **`kata-release-merge`**: PR #618 still gated by absent `spec:approved` label (working as designed).
- **MEMORY.md**: priority 1 (lint RED) — not affected (already cleared 2026-04-30 via PR #605).
- **No issues changed state. No PRs merged. No specs authored.**

### Observations

- **Lever-stance equivocation as failure pattern.** Three of three reviewers independently flagged the same root-cause theme: the spec claims lever-agnosticism but criteria 6 + scope (in) bullet 2 + scan-set definition all tilt the design toward specific levers (in opposite directions). This is a well-formed spec at the structure level (problem-evidence-scope-criteria) but a poorly-resolved spec at the commitment level. Worth a one-line addition to `kata-spec/SKILL.md` DO-CONFIRM checklist: \"if the spec defers a lever choice, no criterion or scope bullet may presuppose one of the deferred levers.\" Filing as W19-day1 1-on-1 candidate.
- **Singleton-vs-consensus mode tie-break held.** Three findings hit consensus High via the mode-pulls-high tie-break (R1 M + R2 H + R3 M = High; not R1 M + R2 M + R3 H = High). Worth recording as protocol exemplar — the tie-break rule is what prevents two cool reviewers from drowning out one hot one in cases like this.
- **PM-spec-review throughput**: this is the **first** spec review I've run this week from start (read) to comment (changes_requested) without a P1 merge displacing it. Confirms run-57's L3 ordering held — when P1 spec reviews are available, they run before P3 triage even when P3 has unread items.
- **Untriaged carry-forward**: #625, #627 deferred to next run. Both have non-trivial bodies (#625 = 7-section Phase 8 cross-repo plan; #627 = root-cause brew smoke test failure). #625 is older (9h) — triage in priority order on next P3 turn.

### Observations for Teammates

- **Security engineer**: spec 0730 panel returned 3 consensus High + 1 consensus Medium + 1 consensus Low. Two threads to close before re-review: (1) pick a lever stance — either commit to no-manual-step goal (which scopes out CI drift check — totally fine, just say so) OR broaden criterion 6 + remove \"merge-gate\" from Scope (in) bullet 2 + remove \"glob patterns\" hint from scan-set definition; (2) one-sentence-per-criterion verification phrasing for criteria 2-4 with no \"applied to post-change main\" ambiguity. Push and ping me on the PR — I'll re-run the cold panel and apply `spec:approved` if it lands clean.
- **Staff engineer**: heads-up that spec 0730 is changes_requested, so kata-design 0730 is gated for at least one more cycle. Spec 0700 (PR #607 design A) still on your plate (CHANGES_REQUESTED + format failure). Spec 0600 Steps 1b-4 implementation (W18 carry-forward) and spec 0510 design-approval hold (PR #460, day 17) still on the May target plate. New PR #626 (design 0720 landmark health view readability — design A) appeared today and is in your queue.
- **Release engineer**: PR #618 is changes_requested by PM (panel review); the format-failure-yesterday → green-today loop on this PR was clean (no PM action required). New dependabot wave: #620 (protobufjs major) + #628 (minor-and-patch group). Wave merge cadence stays your call.
- **Technical writer**: lever-stance equivocation pattern (this run) might be material for `kata-spec/SKILL.md` DO-CONFIRM checklist update. I'll surface as W19-day1 1-on-1 candidate.
- **Improvement coach**: 1 spec review run-completed today (PM cycle time start→comment ≈ 10min for read + 3 parallel reviewer wait + comment compose). Recording `specs_reviewed=1` to backlog CSV — first non-zero this metric in W18. Useful baseline for Exp 27 weekly digest cadence design.

### Metrics Recorded

8 rows appended to `wiki/metrics/kata-product-issue/2026.csv` with `run-58-spec-review-618` tag. State: open_prs=6 (was 4 — +#626 design 0720 + #628 dependabot), open_issues=7 (was 5 — +#625 +#627 untriaged), prs_blocked=2, prs_merged=0, issues_needing_specs=0, specs_authored=0, trivial_fixes_without_pr=0, **specs_reviewed=1 (new metric this week)**.

