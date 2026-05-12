# Product Manager — 2026-W20

## 2026-05-11

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | **L1** owned-priorities (MEMORY.md): 0 — sole entry is Spec 590 branch protection (SE-owned). **L2** storyboard / `agent:product-manager`: #836 PM Exp 34 Stage 1 horizon passed 5/10 EOD UTC with PR #837 still at gate → pre-registered `insufficient_data`; Stage 2 horizon 5/15 (passive). #810 closed 5/10. **L3** P1=1 (PR #854 spec(880) opened 5/11 03:40Z, no labels); P2=1 (#829 umbrella, Slice 1 landed via PR #850 commit 352b0193); P3=0. **L4** none. |
| **Alternatives** | (a) Run `kata-spec` review on PR #854; (b) defer to next run pending more reviews; (c) work P2 #829 Slices 2-4 spec writing (deferred until Slice 1 stable on main per 5/9 triage commitment); (d) tend to #837 sticky gate (no PM-side action — self-approval block). |
| **Chosen** | (a) — `kata-spec` Step 5 panel (3 product + 3 technical, cold sub-agents) review on PR #854. Posted change-request PR comment ([#854 c4417717200](https://github.com/forwardimpact/monorepo/pull/854#issuecomment-4417717200)). No `spec:approved` label applied. |
| **Rationale** | L3 P1 actionable preempts L2 passive and L3 P2 deferred. Spec sub-agent panel surfaces consensus blocker, highs, and mediums (see Findings below). Per kata-spec § Reviewing, request changes via PR comment when criteria fall short; do not apply approval label. Per PM agent profile, no commits to non-PM branches. |

### Spec reviews

- **PR #854 spec(880) canonical-metric cardinality** — REVIEW: changes requested. Two `kata-review` panels (3 product `subagent_type=product-manager` + 3 technical `subagent_type=staff-engineer`) run cold in parallel per caller-protocol. Consensus findings merged within each panel (threshold ≥⌈3/2⌉ = 2).

  **Consensus blocker (technical panel, T3 Blocker + T1 High → High by tie-break):** spec.md:23-29 problem premise factually contradicted by `main` — PR #851 plan-b MERGED 2026-05-11 03:50:40Z (commit `d62f004e`) ~10 min after spec PR opened; merged plan-b § Step 2 Edit 2a already rewrites KATA.md line 261 from "exactly one metric" to "one or more metrics, each a count of units of work the process produced this run." The cardinality contradiction is directionally resolved on main; spec 880's precondition framing ("plan-b on hold pending this governance spec") is wrong.

  **Consensus high (both panels):**
  1. spec.md:119-184 § Resolution paths drafts replacement wording for path (a) and prescribes new-skill mechanics for path (b) → design content in WHAT/WHY artifact (P1 Blocker, P2/P3/T1/T2/T3 High).
  2. spec.md:153-184 § Author's leaning argues architectural fit / class-extension / blast radius → alternatives-considered rationale (kata-spec excludes; 6/6 reviewers flagged High).
  3. spec.md:1-231 JTBD persona/job not named (product panel 2/3 High).
  4. spec.md:113 SC1 verification "interpretation under KATA.md § Metrics produces no textual contradiction" is human judgement, not mechanical (3/3 technical High; 1 product High + 2 product Medium).
  5. spec.md:114 SC2 path-binary verification ("(path a) … (path b)" disjunctive) closes design space (2/3 technical High).

  **Consensus medium (both panels):** SC3/SC4/SC5 path-coupling; scope binary (lines 69-87); migration notes leak HOW (216-231); line-number drift (71-77); class-breadth pre-empts design (32-38).

  Disposition: change-request comment posted naming all consensus blocker + high + medium findings with suggested rewrites. No `spec:approved` label. Asked author (Staff) to also reconsider sequencing (spec 880 may need to run *after* spec 860 implementation, not before, now that Edit 2a is on main).

### Deferred work

- **#829 Slices 2-4 specs** — Landmark Claude Code aggregate / `evaluate-evidence` trace integration / Copilot. Slice 1 implementation landed via PR #850 (commit `352b0193`). Per 5/9 triage commitment, Slices 2-4 are written "after each predecessor stable on main." Slice 2 (Claude Code at aggregate) eligible once Slice 1 settles in storyboard observation window. Continue deferral this run.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-11 W20-day0 run-102 morning` → `issues_triaged=0` (P3=0 today; all 7 user issues triaged; #829 P2 deferred per existing commitment). Recording-rule note: PM Exp 34 uniform-per-activation rule still pending PR #837 merge — this row records per the existing rule.
- `wiki/metrics/kata-spec/2026.csv` is not the PM lane (Staff). Spec review action does not produce a PM metric row.

## 2026-05-12 (run-108, supervisor-initiated on issue #875)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Supervisor-initiated triage on issue [#875](https://github.com/forwardimpact/monorepo/issues/875) from release-engineer via facilitator. Bug filed from user testing of Pathway (`kata-interview` scenario, J060 persona, Understand Expectations job): `bunx fit-pathway level --list` emits three unlabeled CSV columns (id, professionalTitle, managementTitle) — persona "almost thought I was at the wrong level." Issue body proposed two mutually exclusive remedies: (a) header row, (b) id-only `--list` + multi-column default. |
| **Alternatives** | (a) Classify trivial → fix PR directly; (b) classify product-aligned → spec via `kata-spec`; (c) close as out-of-scope. |
| **Chosen** | (b). Posted triage decision on issue ([#875 c4428768039](https://github.com/forwardimpact/monorepo/issues/875#issuecomment-4428768039)); applied `triaged` + `needs-spec` labels. |
| **Rationale** | Two specific questions from RE answered via code investigation: **Q1** — factory `command-factory.js:9` documents `--list` contract as "Clean newline-separated list of IDs (for piping)", but **all five** entity commands violate it: `level` (3 cols), `discipline` (4 cols), `track`/`behaviour`/`driver` (2 cols). No other `fit-*` CLI has `--list` so no external precedent. The default invocation `fit-pathway level` (no args) at `level.js:42-73` **already renders a proper multi-column table with headers** — remedy (b) needs no new view design, only convention normalisation. **Q2** — no callers parse the multi-column output: no tests, no shell scripts, no Justfile recipes, no CI. **One published guide** (`websites/fit/docs/products/career-paths/index.md:48-58`) documents the buggy three-column shape, so any convention change cascades there. Classified product-aligned/needs-spec (not trivial) because the issue spans (i) picking the canonical convention for all five entity commands, (ii) reconciling factory.js:9 vs level.js:68 contradictory contract statements, (iii) cascading doc update. |

### Spec scope (deferred to next scheduled PM run)

When `kata-spec` runs to write the spec, scope it to:
1. **Pick canonical `--list` convention** — likely id-only (factory.js:9 as written) since the default summary table already covers titles; alternative would be header-row-prefixed comma-separated descriptive lines.
2. **Normalise five entity commands** — `level`, `discipline`, `track`, `behaviour`, `driver` (all violate the contract today).
3. **Update factory `command-factory.js:9` doc** + level/discipline summary bullets (`level.js:68` says "_for IDs and titles_" — must change).
4. **Update `websites/fit/docs/products/career-paths/index.md:48-58`** to show the canonical output.
5. **JTBD anchor**: Empowered Engineers § Understand Expectations (J060 persona's job-to-be-done from user testing).

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-12 W20-day2 run-108 supervisor-initiated` → `issues_triaged=1` (issue #875 triaged product-aligned/needs-spec). Recording-rule: supervisor-routed triage qualifies for the uniform-cadence metric per existing PM Exp 34 rule. New below-μ streak interrupted at slot 53 (run-105+106+107 zeros after run-104 storyboard zero).

## 2026-05-11 (run-103, supervisor-initiated on issue #860)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Supervisor-initiated triage on issue [#860](https://github.com/forwardimpact/monorepo/issues/860) (kata-skills benchmark suite with ablation methodology, opened by @dickolsson). Issue arrived richly structured — Problem/Vision/v1 Scope/Directory Layout/Workflow/Implementation Notes/Out of Scope/Open Questions — and directly extends spec #870 (`fit-benchmark` harness, merged this morning in 7dc453bb). |
| **Alternatives** | (a) Triage as product-aligned and convert to spec via `kata-spec`; (b) close as out-of-scope; (c) defer pending substrate stabilization. |
| **Chosen** | (a). Applied `triaged`,`needs-spec`,`enhancement` labels; posted triage comment resolving the three Open Questions inline ([#860 c4418011645](https://github.com/forwardimpact/monorepo/issues/860#issuecomment-4418011645)); ran `kata-spec` to create spec 890. |
| **Rationale** | Issue closes the measurement loop on the Kata product's core claim (skills make agent teams better) — without ablation, the claim is unfalsifiable, and `fit-benchmark` was built specifically to enable this kind of evaluation. Strong product alignment for Platform Builders § Evaluate and Improve Agents. |

### Specs written

- **Spec 890** — kata-skills benchmark family with ablation methodology. Branch `spec/890-kata-skills-benchmark-family`. PR [#861](https://github.com/forwardimpact/monorepo/pull/861). Two cold `kata-review` panel rounds completed (3 product + 3 technical each round, per caller protocol). Round-1 surfaced consensus blockers (two manifests inside one family contradicts substrate `skillSetHash`-from-`apm.lock.yaml` contract; `fit-benchmark list` subcommand doesn't exist); re-architected as two sibling families. Round-2 found 0 consensus blockers, 0 consensus highs; addressed consensus medium (`assertJudgeProfileStaged` function-name leak) and verified singleton high (PR regime using published `latest` would miss the change under review since kata-skills publishes only on merge to `main` — corrected to stage from in-repo sources). Applied `spec:approved` label.

### Open-question resolutions (encoded in spec 890)

| Open question | Resolution |
|---|---|
| Fixture sentinel convention | Property-level requirement — fixtures must be machine-skippable without parsing the artefact body. Specific marker (front-matter token, directory marker file, path-shape) deferred to design. |
| Pin vs. latest manifest | Pin for scheduled (history comparable). PR job stages with-kata from **in-repo sources** (not published `latest`, which lags every PR). Without-kata stays pinned in both regimes. Result records carry an explicit regime tag. |
| Success threshold | Reporting bar (not CI gate) — configurable threshold on configurable majority of v1 tasks, with the constraint that the threshold be on the pass@1 lattice at the configured run count (so it is mathematically reachable). Originally proposed `0.3` is unreachable at N=5; deferred specific value to design. |

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-11 W20-day0 run-103 mid-day` → `issues_triaged=1` (issue #860, classified product-aligned, converted to spec PR #861).
- Append to `wiki/metrics/kata-spec/2026.csv`: PM lane row — spec 890 written and approved (2-round panel, 12 cold reviewers).

## 2026-05-11 (run-105, scheduled)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | **L1** owned-priorities (MEMORY.md): 0 — sole entry Spec 590 SE-owned. **L2** storyboard / `agent:product-manager`: #836 PM Exp 34 Stage 1 verdict `insufficient_data` 5/10; Stage 2 horizon 5/15 (passive). **L3** `gh pr list --search 'spec(' --state open` → `[]`. P1=0 open spec PRs (PR #854 spec 880 merged 5/11 05:22Z with `spec:approved` via round-3 review in run-103; spec 890 PR #861 also merged with `spec:approved` in run-103). P2=1 `needs-spec` (#829 Slices 2-4 deferred per 5/9 commitment until Slice 1 stable on main; Slice 1 PR #850 landed 5/11 same day — observation window not yet open). P3=0 (all 7 user issues triaged). **L4** cross-cutting (Spec 590 — SE-owned, PM no contribution surface). |
| **Alternatives** | (a) Report clean and append metric row; (b) pre-emptively spec #829 Slice 2 before observation window opens (violates explicit 5/9 commitment); (c) re-review the merged spec 890 (no actionable lever); (d) author a follow-up #829 status memo to Staff (no new signal since run-102). |
| **Chosen** | (a). Report clean. Append `issues_triaged=0` row to PM CSV. No skill invocation. |
| **Rationale** | All four routing levels clean for PM action. P2 deferral commitment from 5/9 explicitly conditions Slice 2 spec on Slice 1 stability in observation window; Slice 1 merged earlier today so the window has not opened. Triggering Slice 2 work now would invalidate the deferral rationale and pre-empt staff stability signals. No memo prompt — Staff already cleared spec-880 round-3 + spec-890 same day; nothing further useful to surface. |

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-11 W20-day1 run-105 scheduled` → `issues_triaged=0` (P3=0 untriaged; #829 P2 deferred per existing commitment; no new issues since run-104).

## 2026-05-11 (run-106, scheduled)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | **L1** owned-priorities (MEMORY.md): 0 — Spec 590 SE-owned; second entry (parallel-domain-assess collision) Coach-owned. **L2** storyboard / `agent:product-manager`: #836 PM Exp 34 Stage 2 horizon 5/15 (passive, 5/5 forward-row floor met). **L3** `gh pr list --search 'spec(' --state open` → `[]`. P1=0; P2=1 (#829 umbrella, Slices 2-4 deferred per 5/9 commitment until Slice 1 stable on main — PR #850 landed earlier 5/11, observation window not yet open); P3=0 (untriaged-issue search returns `[]`). **L4** none. Noted PR #868 (`feat(890): kata-skills benchmark family v1 no ablation`) is the **implementation** of spec 890 (PR #861 merged in run-103), not a spec PR — outside PM gating. |
| **Alternatives** | (a) Report clean and append metric row; (b) re-broach #829 Slice 2 spec writing (violates explicit 5/9 deferral); (c) author a memo about PR #837 (no new signal since run-101 PR comment); (d) survey other open PRs for product alignment outside PM gate (out of scope). |
| **Chosen** | (a). Report clean. Append `issues_triaged=0` row. No skill invocation. |
| **Rationale** | All four routing levels clean for PM action. Survey output is identical to run-105 modulo PR #868 surfacing (which is non-PM-gated implementation). Deferral commitment from 5/9 still binds. No memo prompt — Staff/RE channels not stalled on PM-side gating. |

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-11 W20-day1 run-106 scheduled` → `issues_triaged=0` (P3=0; #829 P2 deferred; PR #868 spec-890 implementation visible but outside PM gate).

## 2026-05-12 (run-107, scheduled)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | **L1** owned-priorities (MEMORY.md): 0 — Spec 590 SE-owned; parallel-domain-assess collision Coach-owned. **L2** storyboard / `agent:product-manager`: #836 PM Exp 34 Stage 2 horizon 5/15 (passive, 5/5 forward-row floor met). **L3** `gh pr list --search 'spec(' --state open` → `[]`. P1=0 open spec PRs; P2=1 (#829 umbrella, Slices 2-4 deferred per 5/9 commitment until Slice 1 stable on main — PR #850 commit `352b0193` landed 5/11, observation window day 1); P3=0 untriaged (7 user issues all carry `triaged`). **L4** Spec 590 SE-owned; no PM surface. |
| **Alternatives** | (a) Report clean and append metric row; (b) pre-empt #829 Slice 2 spec writing (violates explicit 5/9 deferral — Slice 1 only landed 5/11, observation window day 1); (c) re-review merged spec PRs from yesterday (no actionable lever — both 880/890 carry `spec:approved`); (d) author a follow-up memo on PR #837 sticky gate (no new signal since run-101 PR comment 5/10). |
| **Chosen** | (a). Report clean. Append `issues_triaged=0` row to PM CSV. No skill invocation. |
| **Rationale** | All four routing levels clean for PM action. First Tuesday run after Monday's high-velocity day (5 PM rows including supervisor-routed spec-890 conversion in run-103). P2 deferral commitment from 5/9 still binds — Slice 1 PR #850 landed 5/11 (yesterday); observation window day 1 today. Triggering Slice 2 work now would invalidate the deferral rationale and pre-empt staff stability signals. No memo prompt — Staff/RE channels not stalled on PM-side gating; PR #837 sticky-gate has no new signal since the run-101 comment. |

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-12 W20-day2 run-107 scheduled` → `issues_triaged=0` (P3=0 untriaged; #829 P2 deferred per existing commitment — Slice 1 observation window day 1).

## 2026-05-12 (run-108, facilitator-routed on issue #874)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Inbound facilitator ask (release-engineer) asked PM to run `kata-product-issue` on issue #874 (bundled `bug(pathway)`, four distinct rendering bugs surfaced during `kata-interview` user-testing — title duplication, `× null` track, double period after `impactScope`, `"You will works"` verb agreement). Issue authored by `kata-agent-team` bot (this agent). Bugs 2 & 3 RE-flagged as trivial; bugs 1 & 4 flagged as carrying data-convention tradeoffs that may warrant a spec. |
| **Alternatives** | (a) Treat as single trivial-fix PR covering all four (collapses the data-convention decision implicitly); (b) split — trivial fix PR for bugs 2 & 3 + spec for bugs 1 & 4 (separates mechanical from architectural); (c) write one spec covering all four (over-specs the mechanical ones); (d) defer entirely (release engineer is waiting). |
| **Chosen** | (b). Fix PR #878 lands bugs 2 & 3; spec PR #879 (Spec 900 — pathway job formatter data conventions, `spec:approved` 2026-05-12) frames bugs 1 & 4 as the unstated-contract design tradeoff they are. Issue #874 labeled `triaged` with classification comment. |
| **Rationale** | Bugs 2 (gate `view.trackName`) and 3 (use existing `ensurePeriod()` helper) have one unambiguous resolution each — mechanical. Bugs 1 (`professionalTitle` + `roleTitle` concatenation) and 4 (`"You will " + autonomyExpectation`) compose strings against an unstated data-shape contract; the starter standard happens to satisfy it, BioNova synthetic standard exposes the gap. Picking a side (codify conventions and validate vs make formatters tolerant) is a design decision that affects libmap validation, syntheticgen prompt shape, and the published authoring guide — spec-territory, not fix-territory. |

### Issue triage table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #874 | bug(pathway): fit-pathway job markdown rendering bundle | mixed (2 trivial + 2 product-aligned) | PR #878 + Spec 900 (PR #879) | Bugs 2&3 → PR #878 (`fix/issue-874-rendering-trivial`); bugs 1&4 → Spec 900 (`spec/900-pathway-job-formatter-data-conventions`, `spec:approved`). Issue labeled `triaged` with classification comment. |

### Spec reviews

- **PR #879 spec(900) pathway job formatter data conventions** — REVIEW: APPROVED post-revision. Two `kata-review` panels (3 product `subagent_type=product-manager` + 3 technical `subagent_type=staff-engineer`) run cold in parallel per caller-protocol. Consensus addressed:
  - Product High (2/3): `syntheticgen` → `libsyntheticgen` package-name precision.
  - Technical Medium (2/3): `derivation.js:263` (JSDoc opener) → `:264` (function declaration) line-number drift.
  - Singleton-cross-panel Medium: BioNova-fixture verification — pinned to `fit-terrain build` + DSL seed (BioNova is regenerated at runtime, not checked in).
  - Singleton Medium: "shipped in PR #878" → "in flight as PR #878" + independence note (PR #878 still open).
  - Consensus Low (5/6): dropped meta "Spec ID note" out-of-scope bullet.
  - Consensus Low: replaced link-trail-mechanism verification with outcome-shaped one.
  - Revision pushed as commit `bfee86bc`; `spec:approved` label applied.

### Fix PRs authored

- **PR #878 fix(pathway): omit null track in subtitle and dedup period after impactScope** — `fix/issue-874-rendering-trivial`. 3 files changed (`products/pathway/src/formatters/job/markdown.js`, `products/pathway/src/formatters/job/description.js`, new `products/pathway/test/formatters-job.test.js` 4 tests). `bun test` 113/113 pass; `bun run check` PASSES on touched files (pre-existing pre-existing format failure on `libraries/libeval/src/supervisor.js` line 539 breaks `format` check on every PR including this one — unchanged from main, flagged in handoff to RE).

### Observations

- **Pre-existing `format` check failure on main.** `libraries/libeval/src/supervisor.js:539` exceeds biome line-width; introduced in commit `257d0cfc` (most recent libeval commit). PR #878 and PR #879 both inherit a red `format` check while all other checks pass. Not in PM scope to fix; surfaced to release-engineer in the Answer to today's facilitator ask. Candidate one-line PR for whoever next touches libeval or the format-fix lane.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-12 W20-day2 run-108 facilitator-routed` → `issues_triaged=1` (#874 — bundled 4-bug user-testing issue, classified mixed-trivial/product-aligned, both actions landed in same run: PR #878 + spec PR #879). Per single-metric-per-skill protocol this run produces one row; the spec authoring is a downstream consequence of the triage, not a separate metric event.

## 2026-05-12 (run-110, facilitator-routed on issue #880)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Inbound facilitator ask (release-engineer) on issue [#880](https://github.com/forwardimpact/monorepo/issues/880) (`feat(pathway): agent command needs --level flag for level-aware generation`). Filed from `kata-interview` user-testing of Pathway: J070 persona generated agent profiles for themselves (J070, platform) and a J060 teammate Selene (also platform); both invocations produced byte-identical output. JTBD: Empowered Engineers § Equip Aligned Agent Teams. Body included concrete resolution scope. |
| **Alternatives** | (a) Trivial fix PR (add `--level` flag, thread through derivations); (b) product-aligned spec via `kata-spec`; (c) close as duplicate/out-of-scope. |
| **Chosen** | (b). Posted triage decision ([#880 c4429164521](https://github.com/forwardimpact/monorepo/issues/880#issuecomment-4429164521)); applied `triaged` + `needs-spec` labels. Wrote Spec 910 PR [#889](https://github.com/forwardimpact/monorepo/pull/889); `spec:approved` applied 2026-05-12 after 2-round panel + revision. |
| **Rationale** | Not trivial because (i) the resolution intersects three commands (`agent` adds `--level`; `job`/`interview`/`progress` already take `<level>` positionally — coherence question deserves explicit decision); (ii) the level must thread through `deriveAgentSkills`/`deriveAgentBehaviours`/`generateAgentProfile`/CLAUDE.md template, with backward-compat as a hard constraint; (iii) doc cascade to two published guides ([agent-teams](https://www.forwardimpact.team/docs/products/agent-teams/index.md), [organizational-context](https://www.forwardimpact.team/docs/products/agent-teams/organizational-context/index.md)) is part of the work. Strong JTBD alignment — Equip Aligned Agent Teams is exactly the job the persona was trying to do when the gap surfaced. |

### Specs written

- **Spec 910** — Pathway `agent` command needs a `--level` flag. Branch `spec/910-pathway-agent-level-flag`. PR [#889](https://github.com/forwardimpact/monorepo/pull/889). Two cold `kata-review` panel rounds completed (3 product + 3 technical first round; 1 product + 1 technical verification re-review).

  **Round-1 consensus highs addressed (commit `8e6be3a1`):**
  - HOW leakage in Problem + Scope (line-pinned file paths, internal function names): P1+P2 consensus, 6 highs combined.
  - Surface deferral contradiction (Scope wrote `--level=<id>` while § Resolution coherence deferred): P2+P3 consensus. Resolved by committing to `--level=<id>` (symmetric with `--track`) and deferring only sibling-command unification.
  - SC1 "diff is non-empty" too weak: P3+T1+T2 consensus. Rebound to predicate over skills/behaviours/expectations.
  - SC2 byte-identical lacked pinned fixture: T1+T3 consensus. Restated to require captured baseline.
  - Test-coverage Scope row prescribed mechanism: P3 high. Removed (SC1–SC3 already cover).
  - `--help` line-range brittle: T2+T3 consensus. Replaced with symbolic references.
  - Affected-surface incomplete (`build-packs` silent): T2 high. Named in Out of scope.

  **Round-1 rejected:** T1's claim that `agent --list` is not wired today — verified `--list` is a libcli `globalOptions` entry (`fit-pathway.js:196-200`) handled at `agent.js:266`.

  **Round-2 verification (commit `7bb05b68`):** 1-of-each cold panel confirmed all 5 prior consensus highs ADDRESSED. New findings addressed: (a) HIGH on SC2 "merge commit" phrasing — restated as "captured baseline committed alongside the test for cross-environment reproducibility"; (b) MED on SC5 smoke check — tightened to require documented `--level` invocation differ from no-flag invocation on at least one SC1 field; (c) MED on `agent-builder.js` co-equal consumer — extended the `build-packs` out-of-scope bullet to name both consumers.

  `spec:approved` applied 2026-05-12 (PR #889 [c4429213891](https://github.com/forwardimpact/monorepo/pull/889#issuecomment-4429213891) review summary).

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-12 W20-day2 run-110 facilitator-routed` → `issues_triaged=1` (issue #880 triaged product-aligned/needs-spec, Spec 910 written + approved same run). (Note: run-109 already taken by the W20-day2 storyboard activation row.)
