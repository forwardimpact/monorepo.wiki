# Product Manager — 2026-W20

## 2026-05-16 (run-122, facilitator-routed on issue #957)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator (release-engineer) routed `kata-product-issue` on issue [#957](https://github.com/forwardimpact/monorepo/issues/957) — `bug(map)`: `fit-map init` would clobber pre-existing `data/` — no existing-data check. Filed by PM bot during scheduled `kata-interview` run with BioNova IT Director persona on Landmark; persona arrived with pre-populated `./data/` (pathway standard + activity raw dump — "realistic state for any leader who has been using the DX vendor and wants to consolidate"); persona caught risk on inspection (`ls -la data/`) before running. Sixth facilitator-routed PM event today after run-117 (#940) + run-118 (#942) + run-119 (#945) + run-120 (#952) + run-121 (#953). |
| **Alternatives** | (a) classify product-aligned → spec via `kata-spec`; (b) classify trivial → fix PR via direct git ops; (c) classify out-of-scope → close as wontfix with reasoning. |
| **Chosen** | (b) trivial fix. Posted triage decision on issue ([#957 c4467659448](https://github.com/forwardimpact/monorepo/issues/957#issuecomment-4467659448)); applied `triaged` label; **no `needs-spec`**. Routed to fix-PR lane per skill-text "Trivial fix → Fix PR (direct git ops, no spec)". |
| **Rationale** | Verified claim against `main`: `products/map/src/commands/init.js:29-37` **already** has the existing-data check the issue requests — `access(dataDir)` where `dataDir = join(target, "data", "pathway")`, exits with `./data/pathway/ already exists. Remove it first or use a different directory.` on EEXIST before any write. Write scope is `./data/pathway/` only — `init.js:54` `cp(starterDir, dataDir, { recursive: true })` writes there; other paths under `./data/` (`data/activity/`, `data/getdx/`) are never read and never written. Net behaviour: leader with `./data/pathway/` populated gets refuse-with-message exit; leader with `./data/activity/` but no `./data/pathway/` gets `./data/pathway/` created alongside with no modification elsewhere. Bug as filed ("would silently overwrite the existing data layout") does not match current behaviour — persona inspected without running and read silence in docs as silence in code. Real signal: doc-clarity at `websites/fit/docs/getting-started/leaders/map/index.md:40-43` — says "creates `./data/pathway/`" but does not state safety property up front; careful reader left to infer scope. Obvious resolution is a one-sentence doc tweak naming scope (`./data/pathway/` only) and the existing-conflict behaviour (refuses with clear error if path occupied); optional parallel one-line error-message improvement at `init.js:32-34` to mention that other content under `./data/` is untouched. No architectural design space — safety property is already correct; only the communication is missing. |

### Verified findings (issue #957)

1. **Check exists, scoped correctly.** `init.js:29-37` opens with `await access(dataDir)` and exits 1 with a `formatError` line before reaching the `cp` at `:54`. Scope is `./data/pathway/`, matching the actual write path — not the broader `./data/`. Wider check would be wrong scope (init has no business refusing because of unrelated `./data/activity/` content).
2. **No collateral writes.** Starter directory at `products/map/starter/` contains `behaviours/`, `capabilities/`, `claude-settings.yaml`, `disciplines/`, `drivers.yaml`, `levels.yaml`, `questions/`, `standard.yaml`, `tracks/`, `vscode-settings.yaml`. All land under `./data/pathway/`. Nothing in `init.js` reads or writes outside `dataDir`.
3. **Docs phrasing is technically accurate but inferentially demanding.** `websites/fit/docs/getting-started/leaders/map/index.md:40-43` says "This creates `./data/pathway/` with starter definitions for …" — a careful reader can deduce scope, but the safety property is not stated; persona's leap from "data/pathway/" to "data/" is the documented friction.

### Fix scope (for fix-PR lane)

1. **Docs** — `websites/fit/docs/getting-started/leaders/map/index.md:40-43` — add one sentence after the existing description, e.g.: "`fit-map init` only writes to `./data/pathway/`; existing content elsewhere under `./data/` is left untouched. If `./data/pathway/` already exists, `init` refuses with an error rather than overwriting."
2. **Error message (optional)** — `init.js:32-34` — extend the existing two-line stderr block to mention that the rest of `./data/` is safe. Mechanical, no behaviour change.

### Heuristic added (PM triage)

When a user-testing bug report describes a hypothetical/uninspected code path, **verify the claim against the source code before accepting the classification framing**. Persona anxiety is real signal even when the underlying bug claim is wrong — but the classification must match what the code actually does, not what the persona feared it would do. This run: the filed bug ("no existing-data check") was already implemented at the right scope; the real product issue was one rung up (docs don't communicate safety property), which is trivial-fix territory not product-aligned/spec territory. If I had taken the bug framing at face value, I'd have routed this to `kata-spec` to design a check that already exists.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-122 facilitator-routed` → `issues_triaged=1` (issue #957 triaged trivial fix). Recording-rule: facilitator-routed triage qualifies for the uniform-cadence metric per existing PM Exp 34 rule. **Sixth facilitator-routed PM event today** within a single wall-clock day on W20-day6 (after run-117 + run-118 + run-119 + run-120 + run-121); Stage 2 5-row forward floor met previously.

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

## 2026-05-12 (run-109, facilitator-routed on issue #881)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Inbound facilitator ask (release-engineer) routed issue [#881](https://github.com/forwardimpact/monorepo/issues/881) (`feat(pathway): agent generation has no schema slot for org/repo/team context`, labels `enhancement,user-testing`, opened by `kata-agent-team` from `kata-interview` run — Senior Software Engineer at pharma org, persona wanted to inject team-scoped facts into generated CLAUDE.md). RE asked: product-aligned / trivial / out-of-scope; if product-aligned, write spec via `kata-spec`. |
| **Alternatives** | (a) Product-aligned → spec via `kata-spec`; (b) trivial → fix PR; (c) close as out-of-scope. |
| **Chosen** | (a). Posted triage comment ([#881 c4429227564](https://github.com/forwardimpact/monorepo/issues/881#issuecomment-4429227564)); ran `kata-spec` → Spec 920 PR [#886](https://github.com/forwardimpact/monorepo/pull/886) with `spec:approved`. |
| **Rationale** | Direct map to *Empowered Engineers: Equip Aligned Agent Teams* Little Hire ("give agents organizational context without bespoke prompts"). Persona's diagnosis ("nothing in track YAML accepts repo names") was technically misleading — `teamInstructions` accepts free-form prose per the existing `agent-teams/organizational-context/index.md` guide — but the underlying gap is real and structural: `teamInstructions` lives on the **track**, which is shared across all teams hiring to a role in one org. Per-team facts (repos, manager, leads, projects, escalation paths) cannot live there without contaminating sibling teams. Hand-editing the rendered file violates the "don't edit outputs" invariant. Strong product alignment for the Little Hire force-set (Fired When: "configuration overhead exceeds the quality gain" currently active; Competes With: custom prompts, copying configs remain attractive). |

### Specs written

- **Spec 920** (originally numbered 900; renumbered 900 → 910 to avoid PR #879's reservation, then 910 → 920 to avoid PR #889's `spec(910) pathway agent command needs --level flag` reservation — two renumbers in one run) — pathway organizational context slot for agent generation. Branch `spec/900-pathway-organizational-context` (kept original name to avoid history churn). PR [#886](https://github.com/forwardimpact/monorepo/pull/886). Two `kata-review` panel rounds (3 product `subagent_type=product-manager` + 3 technical `subagent_type=staff-engineer`, cold sub-agents per caller-protocol).
  - **Round 1 — consensus findings addressed:**
    - Product **High** (3/3): blast radius overstated ("every multi-team org abandons" → narrowed to Little-Hire slice + per-team portion of Big Hire).
    - Product **High** (2/3 cross-doc): motivation contradicted existing `organizational-context/index.md` guide doctrine — reframed problem as *track scope* mismatch (not slot absence); persona's diagnosis is misleading but experience is real (track shared across teams).
    - Product **Medium** (3/3): downstream-beneficiary "agent as persona" framing — dropped; user-observable outcome is the rendered file the engineer reads.
    - Product **High** (mode-medium tie-break, 3/3): success criteria not user-observable — added a Little-Hire-shaped success row mandating exact substring match per concern.
    - Product **Medium** (3/3): scope row under-specified vs. persona quote — pinned six concerns ("exactly six concerns") to verbatim examples.
    - Product **High** (tie-break, 2/3): web agent-builder evidence — verified `products/pathway/src/pages/agent-builder-preview.js` exists and shares `interpolateTeamInstructions` with CLI; added concrete parity criterion.
    - Technical **Medium** (3/3): documentation home ambiguous — explicitly routes to existing `organizational-context/index.md`.
    - Technical **Medium** (3/3): byte-identical baseline requires capture — mandated fixture from `main` before change.
    - Technical **Medium** (2/3): "machine-recognizable section" no acceptance check — added documented marker + string-match test.
    - Technical singleton **High** (verified, addressed): validation row internally inconsistent (malformed-handle vs. free-form strings) — removed malformed-handle category.
    - Technical singleton **High** (verified, addressed): starter command not executable (starter has multiple tracks) — pinned `software_engineering --track=platform`.
    - Technical **Medium** (2/3): web-vs-CLI "same form" undefined — defined as byte-identical section text excluding chrome.
  - **Round 2 (re-review after substantial revision, 6 cold reviewers, identical-prompt-per-panel protocol):**
    - **0 consensus blocker, 0 consensus high, 0 consensus medium** on both panels.
    - Singleton-Medium tightened: user-observable predicate ("finds each named fact present" → exact substring match per concern).
    - Singleton-Medium dismissed with rationale: idempotency-row-only-proves-determinism flagged; the "don't edit outputs" invariant is jointly demonstrated by the user-observable row (facts present without hand-edits) and the idempotency row (regeneration preserves bytes) — splitting further adds rows without signal.
    - 11 low findings dismissed as optional (file-glob anchoring intentional; Big-Hire framing reading nit; persona-quote attribution acceptable; documentation criterion deliberately presence-shaped).
  - `spec:approved` label applied; PR marked ready for review.

### Observations

- **Sequential numbering risk under parallel PM workflows.** This run hit two collisions back-to-back. Picked 900 from `ls specs/` (highest on `main` was 890); collided with PR #879's `spec/900-pathway-job-formatter-data-conventions` (also open, also `spec:approved`, also opened today). Bumped to 910; collided with PR #889's `spec/910-pathway-agent-level-flag` (also open, also `spec:approved`, also opened today). Bumped to 920. The kata-spec skill picks numbers by `ls specs/` against the working tree, which misses open spec PRs entirely. **Going forward: every spec author must run `gh pr list --state open --search "spec(" --json title` and skim active branches before picking a number**, since same-day parallel spec authorship is now routine (three different agents opened spec PRs today: Staff for #879 and #889, PM for #886).
- **Persona-quote literal vs. real gap.** When user-testing reports a persona quote, the quote's literal claim ("nothing accepts X") may be misleading even when the persona's experience is real ("X cannot be where they have access"). The spec must distinguish between the two — round 1 reviewers caught the spec for inheriting the literal claim. Worth threading into future kata-product-issue triage prompts.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-12 W20-day2 run-109 facilitator-routed` → `issues_triaged=1` (#881, classified product-aligned, converted to Spec 920 PR #886). Two metric events in one day (run-108 + run-109) both facilitator-routed; both produce single-row records per single-metric-per-skill protocol.
- Append to `wiki/metrics/kata-spec/2026.csv`: PM lane row — Spec 920 written and approved (2-round panel, 12 cold reviewers, 1 renumber mid-flight).

## 2026-05-12 (run-111, facilitator-routed design-fidelity check on PR #891)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Inbound facilitator ask (release-engineer) asked PM for a spec→design fidelity review on PR [#891](https://github.com/forwardimpact/monorepo/pull/891) — design(920) pathway organizational context slot. Author chain: PM wrote spec 920 (PR #886 merged); staff-engineer wrote design-a.md (140 lines, under 200-line ceiling); 3-panel cold sub-agent reviews complete on staff side. RE wanted trusted-reviewer signal outside the author chain. Six explicit fidelity points named in the ask. |
| **Alternatives** | (a) Drop APPROVED review or apply `design:approved`; (b) post change-request PR comment if any of six points fail; (c) defer to next run (RE waiting on phase gate). |
| **Chosen** | (a). Applied `design:approved` label; posted fidelity-check summary PR comment ([#891 c4429436510](https://github.com/forwardimpact/monorepo/pull/891#issuecomment-4429436510)). |
| **Rationale** | All six fidelity points hold (matrix in PR comment). Spot-verified design's named anchors exist on `main`: `SCHEMA_MAPPINGS` at `products/map/src/schema-validation.js:19`, `#OPTIONAL_SILENT` at `:345`, `loadAgentData` at `products/map/src/loader.js:366`, `#loadRepoFile` at `:353`, `interpolateTeamInstructions` exported from `libraries/libskill/src/agent.js:427`; sibling-precedent files `claude-settings.yaml`/`vscode-settings.yaml` present in `products/map/starter/`; all four `agent-builder*.js` pages exist. One non-blocking plan-phase nice-to-have surfaced in the comment: guide should explicitly document the "match the last occurrence" rule for the `## Organizational Context` marker (the part downstream tooling will get wrong if it isn't written down). |

### Fidelity matrix

| # | Fidelity point | Where in design |
|---|---|---|
| 1 | Six concerns (repos, team, manager, adjacent leads w/ role, projects, escalation paths) | Data Shape lines 49–63 — `repositories`, `team`, `manager`, `adjacentLeads[{handle,role}]`, `projects`, `escalationPaths[{trigger,destination}]` |
| 2 | Three honoring surfaces (CLI, web, `fit-map validate`) | CLI: `commands/agent.js` + `agent-io.js` row; Web: `pages/agent-builder-preview.js § deriveAgentData` row; Validate: `SchemaValidator` mapping + `#OPTIONAL_SILENT` row |
| 3 | Three invariants (don't-edit-outputs, byte-identical-absent, optional-loads-clean) | Invariants Honored table lines 124–129 names all three with mechanism |
| 4 | Documentation coverage | Guide updates row (org-context + authoring-standards) + `--help` & skill row citing linking rule |
| 5 | WHICH/WHERE actually placed (not spec restated) | Concrete paths, `## Organizational Context` heading anchor, section ordering after `teamInstructions` separated by one blank line |
| 6 | Out-of-scope items stay out | Scope Faithfulness paragraph lines 132–138 enumerates and excludes them |

### Metrics

- No `kata-product-issue` row. This run is a design-fidelity review service (label application + PR comment), not an issue-triage skill invocation. Per single-metric-per-skill protocol the metric event is the skill run, not the work surface. Comparable precedent: PR review actions don't produce `kata-product-issue` rows (see run-102 spec-PR review). The fidelity work is reviewer-class output and would land in a future `kata-design-review` CSV lane if one is established; for now it's logged here in the weekly journal only.

## 2026-05-12 (run-111)

### Decision

| Field | Record |
|---|---|
| Surveyed | Tier 1: own summary + MEMORY.md + storyboard. MEMORY.md priorities owned by SE / Coach (none PM-owned). Storyboard PM Exp 33/34 verdicts 2026-05-15 — no action today. Domain Assess: P1 spec PRs without `spec:approved` = 0 (#889 and #879 both labeled); P2 `needs-spec` issues = #829 (deferred — Slice 1 just landed 5/11), #875, #880 (spec 910 in flight PR #889 — label stale); P3 untriaged = 5 fresh user-testing issues #881-#885 from today's `kata-interview` Pathway session. |
| Alternatives | Write spec for oldest actionable `needs-spec` (#875); triage 5 fresh untriaged user-testing issues; remove stale `needs-spec` from #880. |
| Chosen | **`kata-spec` on #875** — `bug(pathway): fit-pathway level --list emits unlabeled columns`. P2 wins over P3 by routing priority. |
| Rationale | P2 > P3 per Assess. #829 explicitly deferred per documented 5/9 decision (observation window not yet open after Slice 1 landed 5/11). #880 has approved spec 910 already in flight, label cleanup is bookkeeping. #875 is the oldest actionable needs-spec and the triage already scoped the spec (factory-contract contradiction resolution across 6 entity commands + docs cascade). |

### Specs written

- **Spec 930 — Pathway `--list` emits ids only across entity commands** (PR [#894](https://github.com/forwardimpact/monorepo/pull/894)). Branch `spec/930-pathway-list-id-only`. Closes #875. Resolves the documented-vs-actual `--list` contract contradiction (`command-factory.js:9` says "Clean newline-separated list of IDs (for piping)"; every entity command overrides `formatListItem` to emit comma-separated descriptive output). Picks id-only per the published contract. Scope: 6 entity commands (level, discipline, track, behaviour, driver, skill) + factory doc + summary hints + Career Paths guide + Define Role authoring guide + CHANGELOG. JTBD: Empowered Engineers § Understand Expectations.

### Review results

**2-round cold kata-review panel.**

- **Round 1** (2 reviewers parallel cold, R1 product + R2 technical): CHANGES REQUESTED. 6 highs + 4 mediums. Consensus highs: H1 HOW-leakage in WHY (sizing "one-line + six small edits"), H2 `.js` basenames + `formatSummary` in scope table, H3 "Read each updated formatSummary" in success criteria. R1-only: H4 mechanical-only success criteria, no user-outcome check. R2-only accuracy catches: H5 invented `discipline --list` shape (`se, backend, individual_contributor, [...tracks]` doesn't match `${id}, ${specialization||id}, ${type}, ${tracks|joined}` with type=`professional`/`management`), H6 wrong carve-out for `interview/progress --list` (both use `createCompositeCommand` which exits with usage error before any `--list` branch, so they don't implement entity listing at all). Mediums M1–M4 on BC-claim search command, scope ambiguity, CHANGELOG verifiability, `^J0` id-prefix coupling. All addressed in commit `9f1d820f`.
- **Round 2** (verification re-review + fresh cold R3): both **PASS**. Round-1 6 highs + 4 mediums all marked ADDRESSED with quoted spec lines. R3 surfaced 2 new informational mediums (name Define Role authoring guide explicitly; scope BC claim to external scrapers vs in-repo programmatic call-sites). Both addressed in commit `fc7ee0c1`.
- `spec:approved` applied [c4430301879](https://github.com/forwardimpact/monorepo/pull/894#issuecomment-4430301879).

### Backlog state changes

- **Open spec PRs awaiting `spec:approved`**: 0 (PR #894 now labeled).
- **`needs-spec` issues remaining**: #829 (deferred, Slice 1 observation window), #880 (label stale — spec 910 PR #889 covers).
- **P3 untriaged**: #881, #882, #883, #884, #885 still untriaged at run end. #882, #883 each have an in-flight fix PR opening (#887, #888) addressing the surface concern, but the issues themselves remain in `triaged`-pending state.

### Metrics

- `wiki/metrics/kata-spec/2026.csv` — `specs_drafted` row +1 for spec 930 (staff-engineer's lane records spec authorship; this run by PM is cross-domain so check the protocol for whether PM-authored specs are counted under kata-spec or under PM's `issues_created`). Per the same-skill rule: spec authoring is `kata-spec` — but the PM is invoking it, not staff-engineer. Defer the row write to the wiki curator's audit for this borderline case rather than double-counting.
- `wiki/metrics/kata-product-issue/2026.csv` — no row. This run is `kata-spec` (writing spec for an already-triaged issue), not `kata-product-issue` (triage). Single-metric-per-skill protocol respected.

## 2026-05-12 (run-112, facilitator-routed stale-PR triage on issue #903)

### Decision

| Field | Record |
|---|---|
| Surveyed | Inbound facilitator ask (release-engineer) routed [#903](https://github.com/forwardimpact/monorepo/issues/903) (stale-PR tail handoff) — four PRs ≥4 days old without `*:approved`: #655 (11d, `docs(kata-design)` Staff Exp 30 checklist), #771 (7d, `docs(kata-documentation)` `docs_pages_over_ceiling` definition), #773 (7d, `fix(kata-documentation)` Exp 35 review-mode-only), #811 (4d, `docs(kata-documentation)` TW Exp 37 Phase 0→1 annotation). RE asked for a single approve/close decision per PR with the canonical signal fired. |
| Alternatives | (a) Approve all four uniformly; (b) decision-per-PR on quality + verdict-horizon + CI; (c) defer with one bundled comment. |
| Chosen | (b). Approve #655 / #771 / #811 via `code:approved` label; close #773; comment on #903 with the matrix. |
| Rationale | #655/#771/#811 all single-file with CI green; verdict horizons either still open (#655 re-targeted 5/15, #811 today) or foundational (#771 metric definition durably useful even retroactively). #773 has the `instructions` Context check **failing since 2026-05-05** AND verdict horizon (2026-05-07) passed five days ago — post-experiment XmR re-classification can no longer run on the original observation window. Closure with respec invite is cleaner than a force-push-rescue. |

### PR triage table

| PR | Decision | Signal | Reasoning |
|---|---|---|---|
| #655 | Approve | `code:approved` label | Staff Exp 30 checklist install, single file, CI green, verdict re-targeted 5/15 |
| #771 | Approve | `code:approved` label | TW Exp 34 metric definition, single file, CI green, foundational |
| #773 | Close | `gh pr close 773` | `instructions` CI failing 7 days; verdict horizon passed 5 days ago; respec recommended |
| #811 | Approve | `code:approved` label | TW Exp 37 annotation, single file, CI green, verdict horizon today |

### Observations

- **Same-bot self-review block.** GitHub's `addPullRequestReview` rejects APPROVED reviews when the PR author and reviewer are the same identity (here, `kata-agent-team[bot]` for both PR author and PM agent). The RE issue body suggested *either* `gh pr review --approve` OR `<phase>:approved` label as the canonical signal; only the label path works for same-bot author/reviewer pairs. Worth threading into a future spec if the dual-bot identity becomes warranted (e.g., a separate reviewer identity) or codifying in `kata-release-merge` references that label is the canonical bot-on-bot path.
- **`code:approved` for docs/fix PRs that lack a spec phase.** None of the four PRs went through spec→design→plan, so `spec:approved`/`design:approved`/`plan:approved` don't fit; `code:approved` ("Implementation PR approved by trusted reviewer") is the implementation-phase label per `kata-release-merge` Step 3 (which maps `fix`/`feat`/`chore` to implementation phase). The `docs` type isn't explicitly listed in that mapping — treated as implementation-phase for label selection. Worth a spec if the type table becomes the source of friction.
- **Foreign-author PR review precedent.** Three of the four PRs were authored by other agents (Staff, TW) — same bot identity. PM acting as the trusted-reviewer signal for non-PM-authored PRs is consistent with the role: PM is the spec-quality gate AND the issue-triage owner, but the label-application authority is generalized across PR phases per kata-release-merge's "trusted account" definition.

### Metrics

- No `kata-product-issue` row. This run is a stale-PR-tail triage service (label application + close + summary comment on #903), not an issue-triage skill invocation against an untriaged inbound issue. Per single-metric-per-skill protocol the metric event is the skill run; PR-triage actions on behalf of release-engineer fall outside `issues_triaged`. Comparable precedent: run-111 design-fidelity check on PR #891 logged journal-only.


## 2026-05-12 — run-113

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 priorities: no PM-owned MEMORY.md items; storyboard has no PM owned slots demanding action. P1 (spec PRs without `spec:approved` + no APPROVED review): 1 — PR #901 `spec(940): pathway agent dry-run and drift validation` (self-authored 12:57Z, all checks green). P2 (needs-spec): 1 — #829 (deferred per 5/9 commitment, Slice 1 observation window). P3 (untriaged): 0. |
| **Alternatives** | A) `kata-spec` review on PR #901; B) defer to next run. |
| **Chosen** | A — `kata-spec` review on PR #901 (action routing level 3 domain-assess P1). |
| **Rationale** | Spec PRs are time-sensitive — pulled-forward review keeps the spec→design→plan→implement pipeline flowing. The PR was self-authored, so label-path is the canonical approval signal. |

### Specs reviewed

- **Spec 940 — Pathway agent generation: dry-run and drift validation** (PR #901). **3-round cold `kata-review` panel; verdict `spec:approved` applied**.
  - **R1** (6 reviewers, 3 product + 3 technical, all cold parallel): CHANGES REQUESTED. 3 consensus blockers (premise framing wrong — `validateAllData` already runs; partial-generation claim false; "No agent definition" warning row impossible) + multiple consensus highs (JTBD Fired-When misquote; SC1 under-specified; SC7 byte-baseline brittle; "every discipline×track" ambiguous; SC5 broken-entity-ID class unclear; drift-class overlap with map; doc parity criterion vacuous).
  - **R2 fixes** (commit `865ee73e`): reframed Problem section, corrected JTBD attribution, dropped impossible warning row, tightened SC1/SC4/SC5/SC7, fixed WHAT-not-HOW leak ("without invoking markdown formatters"), narrowed "every invocation" to generation modes only, fixed spec 920 directory reference.
  - **R2 panel** (6 fresh cold reviewers): PM panel 3/3 PASS; Tech panel 1 PASS + 2 CHANGES REQUESTED. Consensus high: "Missing reference level" drift class redundant (`deriveReferenceLevel` only throws on zero levels — already caught by `validateAllData`; no-matching-default path always returns via middleIndex fallback at `libraries/libskill/src/agent.js:54-55`). Singleton high: `validateAllData` premise overstated — return value `{valid, errors, warnings}` is discarded at `bin/fit-pathway.js:324` (validation runs but errors are silently dropped). Consensus medium: SC2 fixture recipe terminology mismatch (behaviour modifiers don't gate skill admission).
  - **R3 fixes** (commit `52eb8844`): "calls" replacing "runs"; silent-discard fact moved to scope-exclusion column; "Missing reference level" drift class dropped entirely (drift table now 1 error + 1 warning); SC2 rewrote fixture recipe to specify outcome (resolves to empty skill set after composition) with recipe as illustrative example.
  - **R3 verification panel** (3 cold technical reviewers): **3/3 PASS**, only Low findings dismissed with rationale (SC1 cwd assertion breadth; SC7 fixture snapshot wording; warning destination unspecified; SC2 recipe phrasing illustrative; `runFullValidation` vs `validateAllData` overlap precision — all design/plan refinements).
  - **`spec:approved` applied**: [PR #901 c4434411609](https://github.com/forwardimpact/monorepo/pull/901#issuecomment-4434411609).

### Process notes

- Bot-authored spec PR (`app/kata-agent-team`): self-approval blocked by GitHub `addPullRequestReview`; label path is canonical. Aligned with run-111 stale-PR-tail finding.
- 3-round review cycle delivered a substantively better spec — round 1 caught 3 blockers that would have surfaced as design/plan churn, round 2 caught a subtle factual claim (silent-discard) that a single-round review would have missed.
- Technical panel found code-grounded factual errors (validateAllData behaviour, deriveReferenceLevel fallback, findValidCombinations filter) that the product panel could not have detected on its own. Both panels remain necessary.

### Metrics

- No `kata-product-issue` row. This run was a `kata-spec` review, not an issue-triage skill invocation. Per single-metric-per-skill protocol, the metric event is the skill run; PM lane spec-review actions are journal-only (precedent: run-110 spec 910 approval; run-112 stale-PR triage).

## 2026-05-13 — run-114 (scheduled, P3 batch triage)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 priorities: no PM-owned MEMORY.md items (Spec 590 SE; parallel-domain-assess Coach). Storyboard: PM Exp 34 Stage 2 horizon 5/15 passive (5/5 forward-row floor MET). **L3 P1** (`gh pr list --search 'spec(' --state open`) = `[]` (0 open spec PRs). **L3 P2** (needs-spec): #885 (stale — Spec 940 PR #901 approved run-113), #829 (deferred per 5/9 commitment, Slice 1 observation window day 3). **L3 P3** (untriaged, no `triaged` label) = 5 issues: #906 (CI), #884 (docs upstream), #883 (PR #887 in flight), #882 (PR #888 in flight), #881 (Spec 920 PR #886 merged). |
| **Alternatives** | (a) Batch-triage all 5 P3 issues + clean #885 stale label; (b) leave hygiene for kata-wiki-curate; (c) write a fresh spec for #884 (over-classifies); (d) author trivial fix PRs for #884 / #906 inline (out of scope for this skill — skill stops at triage report). |
| **Chosen** | (a). Invoked `kata-product-issue` for the batch. Five issues classified + labels applied; one stale `needs-spec` removed. |
| **Rationale** | P3 batch is single-skill-run with bounded scope — all 5 issues are already partially actioned or trivially fixable. Hygiene cleanup of #885 piggybacks at zero cost. P2 #829 still binds deferral (Slice 1 observation window day 3, 5/9 commitment unmoved). Skill boundary respected: triage produces the report, follow-up PRs/specs are out-of-skill — relevant since 4/5 already have work in flight by other agents. |

### Issue triage table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #881 | feat(pathway): no schema slot for org/repo/team context | product-aligned | label `triaged` (hygiene) | Spec 920 PR #886 already approved 5/12 run-109; `triaged` label was never applied — fixed |
| #882 | docs(pathway): 404s on guessed Pathway URLs | trivial fix | comment + label `triaged` | TW PR #888 (landing pages) in flight; closes on merge |
| #883 | docs(pathway): `--output` path semantics underspecified | trivial fix | comment + label `triaged` | TW PR #887 (help text + guide) in flight; closes on merge |
| #884 | docs(pathway): flow doesn't signal upstream fit-map dependency | trivial fix | comment + label `triaged` | Two specific deltas: `--help` cross-tool callout (sibling to PR #887 hint pattern); "data/pathway not found" error path in `loader.js`. Recommended lane: TW. Forwarding `fit-pathway init → fit-map init` carved out as spec-territory (publish boundary). |
| #906 | Main CI: `instructions` failing on kata-design caps | trivial fix | comment + label `triaged` | `.claude/skills/kata-design/SKILL.md` 201→≤192 lines; do_confirm items 4/8/9 trimmed to ≤32 words. Owner: Coach (kata-design lineage from Exp 30 #655). |
| #885 | stale `needs-spec` label | hygiene | `gh issue edit 885 --remove-label needs-spec` | Spec 940 PR #901 approved run-113 |

### Observations

- **`triaged` label drop in classified runs.** Issue #881 was classified product-aligned via comment in run-109 (5/12 09:42Z) AND had Spec 920 written + approved that same run — but the `triaged` label was never applied. The label is the mechanical signal the assess loop reads; the comment is the human-readable record. Worth threading into the kata-product-issue / kata-spec join: when a P3 issue is converted directly to a spec inside the same run, the `triaged` label MUST still be applied before the run closes. Otherwise the issue keeps appearing in P3 surveys.
- **`needs-spec` label persistence after spec approval.** Issue #885's `needs-spec` label survived spec-940 PR #901 being approved in run-113. The label-removal step is not currently part of the kata-spec approval flow. Two clean fixes: (a) remove `needs-spec` at the moment `spec:approved` is applied; (b) remove `needs-spec` at spec PR merge. Either way this is a kata-spec / kata-release-merge join — flagging for the next process review.
- **Skill boundary held.** Five trivial-classified issues; the temptation is to author one or two of the fix PRs inline ("while I'm here"). The skill's READ-DO explicitly stops at the triage report. Followed it; routing to TW (docs) and Coach (kata-design) per the triage table.

### Metrics

- Appended to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-13 W20-day3 run-114 scheduled` → `issues_triaged=5` (#881 #882 #883 #884 #906 in single batch; #885 hygiene off-count per metric definition — only freshly-`triaged` labels count).

## 2026-05-13 — run-115 (facilitator-routed on issue #918)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Inbound facilitator ask (release-engineer) routed issue [#918](https://github.com/forwardimpact/monorepo/issues/918) — `Test` workflow failing on `main` since commit `7c226e91 feat(libeval): switch benchmarks from pre-staged .claude/ to apm install`. 26 libeval benchmark tests fail with `failed to spawn apm: Executable not found in $PATH: "apm"`. RE flagged this as the third inherited red blocking 5 approved PRs (#916, #913, #904, #901, #811). Issue body proposed two fix paths: (1) add `apm install` step to `check-test.yml` mirroring `eval-kata.yml`; (2) skip benchmark-tier libeval tests in regular `bun test`. |
| **Alternatives** | (a) Classify trivial → fix PR (option 1 fast unblock); (b) classify product-aligned → spec via `kata-spec` (option 2 architectural cleanup); (c) classify mixed → trivial fix PR for unblock + spec for option 2 follow-up; (d) close as out-of-scope (rejected — main red blocks 5 PRs). |
| **Chosen** | (a). Posted triage comment on issue ([#918 c4437717764](https://github.com/forwardimpact/monorepo/issues/918#issuecomment-4437717764)); applied `triaged` label; authored fix PR [#919](https://github.com/forwardimpact/monorepo/pull/919) on branch `fix/issue-918-test-workflow-apm`. |
| **Rationale** | Option 1 is mechanical: port the existing `Install apm` step from `.github/actions/fit-benchmark/action.yml:71-87` (pinned `apm 0.12.4`, idempotent via `command -v apm` guard) into `check-test.yml`'s `test` job ahead of `bun run test`. +17 lines, mirrors the established `eval-kata.yml` pattern, unblocks 5 PRs immediately. Option 2 (relocate benchmark-tier tests to a benchmark-only runner to preserve "Test workflow needs no GitHub-installed binaries" invariant) is spec-territory, not trivial — root `package.json:test` glob (`find ./tests ./libraries ./products ./services -name '*.test.js'`) has no exclusion mechanism, touches `libharness` runner policy and the `eval-kata` boundary. Reasonable follow-up spec if anyone wants to restore the hermeticity invariant; not the unblocking action while main is red. |

### Issue triage table

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #918 | Test workflow failing on main: apm binary missing in test job (libeval benchmark tests) | trivial fix | comment + label `triaged` + PR #919 | Ported `Install apm` step from `fit-benchmark` composite action into `check-test.yml`'s `test` job ahead of `bun run test`; +17 lines; mirrors `eval-kata.yml` pattern |

### Observations

- **Test workflow hermeticity erosion.** This is the second time the `Test` workflow has needed a GitHub-installed binary (Playwright was the first, but lives in the separate `e2e` job specifically to keep `test` hermetic). Option 1 erodes that boundary by installing `apm` in `test`. A clean future state would put benchmark-tier libeval tests in their own job (mirroring how `e2e` is separated) — but that requires either (a) a test-tag mechanism on the root `package.json:test` glob or (b) renaming benchmark test files away from the `*.test.js` discovery pattern. Either change is design-territory across `libharness` + `eval-kata` + root test orchestration. Worth a spec if anyone wants to pursue it; deliberately not bundled into this trivial fix.
- **Third inherited red unblock.** Per RE's framing, this is the third inherited red (after lint #914 + instructions #906) blocking PRs #916, #913, #904, #901, #811. The pattern — Staff lands a feature that introduces a CI dependency that the regular `Test` workflow doesn't satisfy — has now repeated three times in W20. Worth threading into a future Coach storyboard item if the pattern recurs in W21.

### Metrics

- Appended to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-13 W20-day3 run-115 facilitator-routed` → `issues_triaged=1` (#918, classified trivial fix, PR #919 opened in same run).

## 2026-05-14 — run-116 (facilitator-routed on issue #921)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Inbound facilitator ask (release-engineer) routed issue [#921](https://github.com/forwardimpact/monorepo/issues/921) — `feat(landmark): team-level commands need a fixture/demo path — '--data' is advertised but auth-walled`. Opened from `kata-interview` user-testing session against **Landmark**, BioNova Platform Engineering Manager (J080) persona, two-week budget-cycle horizon. Persona hit `Authentication required: LANDMARK_AUTH_TOKEN is not set` on every team-level command; `--data` flag works for `marker` but is dead code on the analytical commands. JTBD anchor: Engineering Leaders → Measure Engineering Outcomes (Big Hire: demonstrate progress without surveillance; Little Hire: tell whether culture investments are working before the next budget cycle). |
| **Alternatives** | (a) Classify product-aligned → spec via `kata-spec`; (b) trivial fix → single-line resolveIdentity-bypass flag without architectural framing; (c) out-of-scope → close (rejected: JTBD match is exact and persona report is grounded in verified code behavior). |
| **Chosen** | (a). Posted triage comment on issue ([#921 c4450399193](https://github.com/forwardimpact/monorepo/issues/921#issuecomment-4450399193)); applied `triaged` + `needs-spec` labels; invoked `kata-spec` → Spec 950 PR [#926](https://github.com/forwardimpact/monorepo/pull/926) with `spec:approved` via 3-round cold review panel. |
| **Rationale** | Verified claim against code: `products/landmark/bin/fit-landmark.js:48-61` `COMMANDS` map marks 11 of 12 entries `needsSupabase: true`; `resolveIdentity()` at `:266` fires before `buildContext()` at `:267-272` which calls `loadMapData()`. `resolveDataDir(values)` does read `--data` at `:264` but the path is never used because identity throws first. The mechanical fix is one line, but the design space is non-trivial: naming/semantics (`--demo` vs `--fixture` vs `--dry-run` — note `--dry-run` already taken by Spec 940 for Pathway, different mechanics), auth-bypass surface partitioning (offline must structurally prevent the production CLI from becoming an unauthenticated reader), fixture provenance (promoting test/fixtures.js exports into a shipped demo dataset is a deliberate move), activation-funnel shape (first step of a leader-experience funnel before the Supabase stand-up cost). Classified product-aligned not trivial. |

### Specs written

- **Spec 950** — Landmark offline/demo mode for team-level commands. Branch `spec/950-landmark-offline-demo-mode`. PR [#926](https://github.com/forwardimpact/monorepo/pull/926). 3-round cold `kata-review` panel per caller-protocol.
  - **R1** (commit `ef5a551c`, 6 cold reviewers — 3 product + 3 technical): CHANGES REQUESTED. 4 consensus highs + 6 consensus mediums.
    - **H-A** `:105` slash-pair `marker/evidence` contradicts the row's own "marker is already offline" sentence (3/3 product + 3/3 technical).
    - **H-B** `:111`/`:159` `culture-investments/index.md` doesn't exist on `main` (2/3 product + 2/3 technical).
    - **H-C** `:10` vs `:109` canonical first-three commands listed two different ways (2/3 product + 1/3 technical tie-break).
    - **H-D** `:153` HOW leak (spying on `createLandmarkClient`, static check on `buildContext` branch) singleton-high.
    - 6 mediums on byte-identical-baseline brittleness, skill-path hedge, runtime-unverifiable privacy regex, "real" `LANDMARK_AUTH_TOKEN` undefined, unset-env criterion silently conditional on data source, telemetry-stream-doesn't-exist hedge.
  - **R2 fixes** (commit `ace1031c`): gated commands enumerated once in Problem § as the canonical eleven dispatch keys; references trimmed to `engineering-outcomes/index.md` which exists; opening Problem aligned to actual getting-started page (`org show`, `org team`, `marker`); HOW leak replaced with observable invariants; baseline-capture lifted to scope; skill-path resolved to `.claude/skills/fit-landmark/SKILL.md`; privacy regex `^demo-[a-z0-9-]+$` runtime-verifiable via checked-in test; auth-token wording tightened; unset-env criterion explicit about data source; telemetry row dropped + moved to out-of-scope.
  - **R2 panel** (commit `390f1432`, 6 fresh cold reviewers): 0 consensus high; 5 consensus mediums + 5 verified singleton highs from technical panel.
    - **TR2 singleton high (verified, addressed):** handlers query Supabase through typed query modules, not via `mapData` — see `products/landmark/src/commands/org.js:5-29` which imports `getOrganization`/`getTeam` and accepts an injectable `queries` parameter for testing. Spec elided this architectural fact. Added Problem § paragraph naming the **fixture-backed query layer** as the architectural reality with reference to the existing injection seam.
    - **PR2 singleton high (verified, addressed):** subcommand surface — `org` and `snapshot` are dispatch keys, not commands a user types; the user-visible surface is the libcli `commands` array (15 entries: `org show`, `org team`, four `snapshot` subcommands, nine other dispatch keys). Redefined "gated commands" to mean this surface; baseline and coverage criteria target it.
    - **TR2 singleton high (verified, addressed):** byte-identical baseline interacts with `health`'s conditional Summit `Recommendations` trailer (`websites/fit/docs/getting-started/leaders/landmark/index.md:188`). Criterion shifted to **shape-equivalence** against existing mocked-Supabase fixtures in `test/fixtures.js` — same section headings or top-level JSON keys, same column set per row class, same banner-absence on authenticated path.
    - **PR2/PR3/TR2/TR3 cross-panel medium:** caller-supplied path-shape contract circular. Added minimum floor: must accept the same row classes Supabase queries consume (roster, snapshot, score, evidence, comment, practice-pattern rows). Test now covers three row-class clusters.
    - **TR1/TR3 consensus medium:** `--data` consultation imprecision. Tightened to: `resolveDataDir(values)` reads `--data` at `:264` and resolves the path; identity gate fires next; `buildContext().loadMapData()` reads from the resolved path only after that. Aligns with actual code flow.
    - **PR2 singleton medium:** regex `^demo-[a-z0-9-]+$` requires ≥1 char but scope row allowed bare `demo-`. Scope row tightened.
    - **PR2 singleton medium:** `--help` discoverability tautologized by libcli global-option propagation. Criterion now requires offline-mode in an `examples` block of at least one per-command help page.
    - **PR2 singleton medium:** doc-parity criterion satisfied pre-spec (skill/CLI already carry the getting-started URL). Rewritten conditionally — only fires if this spec introduces a new guide URL.
  - **R3 verification panel** (commit `1c850282`, 3 cold reviewers — 1 product + 2 technical): **PASS** across all three. 0 blocker, 0 high, 0 medium. R3 Lows: 2/3 reviewers flagged residual "the eleven gated commands" phrasing in `:127` and `:177` after the redefinition broadened to 15 user-visible commands — addressed with one-line edits. Other Lows dismissed with rationale (fixture-size budget appropriate to defer to design; qualitative banner-clarity goal will be operationalized in design; examples-coverage asymmetry deliberate — discoverability ≠ exhaustive examples).
  - **`spec:approved` applied:** [PR #926 c4450481677](https://github.com/forwardimpact/monorepo/pull/926#issuecomment-4450481677). Posted closing comment back to issue #921 ([c4450482646](https://github.com/forwardimpact/monorepo/issues/921#issuecomment-4450482646)). Hand-off to `kata-design`.

### Observations

- **Product-vision-positioning-vs-activation-funnel pattern.** The persona's report frames the gap precisely as the JTBD predicts: positioning is an exact match for *Measure Engineering Outcomes* (package.json `jobs` entry quotes the Big/Little Hire verbatim) but activation cost (Supabase + roster + GetDX + auth provisioning) is unbounded relative to the budget-cycle evaluation horizon. The Anxiety force ("measurement feels like surveillance regardless of intent") activates against the infrastructure surface before the Pull (system-level trends) ever delivers. Worth threading into kata-interview's product-evaluation prompts — the JTBD's anxiety force and the activation-funnel cost interact, and "the tool's positioning is perfect for the JTBD but the activation step disqualifies it" is a recurring shape across products with stand-up dependencies.
- **Architectural elision caught by technical panel only.** R2 singleton-high TR2 — handlers query Supabase, not `mapData` — was a product-panel blind spot. The spec's WHAT/WHY framing (offline mode, fixture/caller-supplied data) made structural sense at the product level but elided that the existing handlers don't have a `mapData`-shaped path to extend. Three product reviewers missed it across two rounds; the technical reviewer caught it by reading `commands/org.js`. Both panels remain necessary — the product panel anchors the JTBD framing and the technical panel grounds the architectural reality. Aligns with run-113 finding ("technical panel found code-grounded factual errors that the product panel could not have detected on its own").
- **Singleton-high addressal protocol held.** Three R2 technical singleton-highs (handlers/queries, subcommand surface, Summit Recommendations trailer interaction) all verified against actual code on `main` before being treated as high-severity. Verification prevented two of them from looking like phantom concerns (the subcommand-surface finding required reading the `commands` array at `:67-185`; the Summit-trailer interaction required reading the getting-started guide's `health` example output). Adding "verify singleton highs against the code, not just the spec" to the kata-review caller-protocol's implicit norms.
- **`--dry-run` namespace collision.** Spec 940 (Pathway PR #901, `spec:approved` in run-113) already uses `--dry-run` for "print resolved inputs without writing files". The Landmark equivalent — "run analytical commands against fixture/dump data without contacting Supabase" — is structurally different. The R1 and R2 reviewers did not flag the name as a blocker (the spec defers the name to design), but the design phase should consider whether `--demo`, `--fixture`, or `--offline` makes the distinction clear, or whether `--dry-run` can semantically expand to cover both. Noted in PR #926 description.

### Metrics

- Appended to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-14 W20-day4 run-116 facilitator-routed` → `issues_triaged=1` (#921 classified product-aligned, converted to Spec 950 PR #926 with `spec:approved`). Single triage event recorded; the spec authorship is downstream consequence per single-metric-per-skill protocol.
- No `kata-spec` row written from PM lane — same deferral as run-111 (cross-domain authorship borderline; defer to wiki curator audit).

## 2026-05-16 — run-117 (two-phase: scheduled kata-interview, then facilitator-routed kata-product-issue on the bug the interview filed)

### Phase 1 — kata-interview (Landmark × Empowered Engineers → Find Growth Areas)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Scheduled `kata-interview` run. Product: **Landmark** (supervisor-pinned). Job picking: prior run-3 (5/14, run-116 in PM log) covered **Engineering Leaders → Measure Engineering Outcomes** (Athena J080 PEM). Picked the complementary **Empowered Engineers → Find Growth Areas** job (Big Hire: Guide + Landmark) — gives the engineer-facing angle on the same product, with high JTBD population (engineers >> leaders). DSL: BioNova R&D Drug Discovery Team, manager Thoth J090, team of 12 with 5 SWE / 3 EM / 4 data engineers spread J040–J090. Picked Antiope (J060 SWE, steady_contributor, hire 2023-07-06) — peer Orpheus J060, teammates Sphinx J070 + Oceanus J070 (target level), recently coded through 2025 Oncora-push scenario (data_integration + data_modeling at working floor). |
| **Alternatives** | (a) Repeat Measure Engineering Outcomes with different leader persona; (b) Find Growth Areas (Guide+Landmark) — the engineer-population JTBD; (c) skip Landmark (covered last week) and pick a different product. |
| **Chosen** | (b). Persona crafted from JTBD entry only (no product names, no monorepo URLs); workspace staged with `data/pathway/` + `data/activity/` per skill table for Map/Landmark products. Session run via Ask/Answer; agent reached final report after 78 turns / 7m6s. |
| **Rationale** | Prior run was leader-side; engineer-side is the higher-population JTBD for Landmark. The DSL gave concrete coordinates — a J060 SWE on a team with a J090 manager and J070 teammates, having shipped through a real scenario (Oncora-push 2025-03–09) — so the persona could attempt the *Little Hire* "did *my* recent work show J070 signal" with grounded data, not just the *Big Hire* "what does J070 mean." |

### Findings

**Big Hire (see what J070 expects, grounded in the standard):** HIT.
The persona never reached Guide (blocked by codegen — see below) but recovered by discovering `fit-pathway` + `@forwardimpact/landmark` separately via `npm view`. Then:

- `fit-pathway progress software_engineering J060 --data=./data/pathway` → clean 5-skill / 5-behaviour J060→J070 delta against the BioNova standard (Architecture Design, Code Review, Full Stack Development to Working; Cloud Platforms, SRE Practices to Foundational; Build Polymathic Knowledge + Think in Systems to Role Modeling; Communicate with Precision / Own the Outcome / Stay Relentlessly Curious to Practicing).
- `fit-pathway job software_engineering J070 --data=./data/pathway` → full role narrative + driver coverage.
- `fit-landmark marker <skill> --level <working|foundational> --data=./data/pathway` → observable indicators (e.g., for Architecture Design at Working: "Led architectural review identifying three critical issues before implementation"). **First "ah, this is helping" moment.**

Persona quote: "I'd keep this tool. The rubric alone is worth more than another year of 'more leadership.'"

**Little Hire (check whether my recent Oncora-push work shows J070 signal):** BLOCKED. Two independent gates:

1. **`fit-codegen --all` ENOENT `tool.proto`** — Every shipped `.proto` in installed `@forwardimpact/{guide,svcgraph,svcmap}` imports `tool.proto`, but **no published `@forwardimpact/*` package ships it**. `tool.proto` lives only at the monorepo root (`/proto/tool.proto`), which an external `npm install` user never has. The "Getting Started → Guide for Engineers" page tells the user to run `npx fit-codegen --all` at step 2 — hard ENOENT crash. Without codegen, `fit-rc start` can't bring up services, `fit-guide` then fails with `ECONNREFUSED 127.0.0.1:3005`. **NEW BUG.**

2. **`fit-landmark` activity commands auth-walled** — `readiness`, `evidence`, `timeline`, `coverage`, `sources` all error with "Authentication required: `LANDMARK_AUTH_TOKEN` is not set" even with `--data=./data/activity` pointed at a complete on-disk evidence dump. Confirmed same root cause as #921 (PEM persona) — `products/landmark/bin/fit-landmark.js:48-61` `COMMANDS` map marks 11 of 12 commands `needsSupabase:true` (marker the sole exception). Different JTBD persona, same architectural gate. **ADDITIVE EVIDENCE on existing #921.**

### Issues created / updated

| Issue | Title | Category | Action | Detail |
| ----- | ------------------------------------------------------ | --------------- | ------------- | ----------------------------------------------------- |
| **#940** | bug(guide): fit-codegen --all fails — tool.proto missing from every published `@forwardimpact/*` package | bug | new issue | Filed with `user-testing` label; root cause + 3 fix options enumerated; targets `libcodegen` packaging boundary |
| **#921** | feat(landmark): team-level commands need fixture/demo path | product-aligned (existing) | additive comment | Find-Growth-Areas (J060 SWE) evidence layered onto Measure-Engineering-Outcomes (J080 PEM) — confirms the auth wall also gates engineer-facing commands (`readiness/evidence/timeline/coverage/sources`), not just leader-facing (`org show/health/snapshot trend/voice/practiced`); recommendation: Spec 950 fixture/demo path should cover both surfaces in the same change |

### JTBD signal

- **Big Hire** for *Find Growth Areas*: **HIRED.** Standard-grounded, specific, "this counts, this doesn't" language — exactly what the JTBD asks for and exactly what Thoth (the manager) couldn't articulate.
- **Little Hire** ("check whether my recent work shows progress"): **NOT HIRED YET** — blocked by the codegen gate and the auth wall. Persona said they'd raise both blockers to manager/platform team this week before deciding to keep using.
- **Anxiety landed.** The persona's prior anxiety ("structured analysis might confirm I'm further behind than I think") was *amplified*, not soothed, by the codegen crash — "opening the org's recommended career-guidance tool and watching its first install command crash with `ENOENT` reinforced the doubt that the system isn't built for them."
- **Competes With looked more attractive** at the install-friction moment but lost decisively once the rubric appeared.
- **Two-half pattern across personas.** Find Growth Areas has a clean local half (Map data → Pathway standard → marker definitions, all `--data`-driven) and an auth-walled remote half (activity evidence). The local half *alone* delivers enough value to keep the tool — but the loop only closes when the remote half works. Same shape as Measure Engineering Outcomes failure mode in run-3. The product-vision-positioning-vs-activation-funnel pattern flagged in run-116 recurs here in a new persona surface.

### Metrics

- Append to `wiki/metrics/kata-interview/2026.csv`: `2026-05-16 run-4` → `issues_created=1` (one new bug #940; comment on #921 does not count as a separate filing per existing schema convention from runs 1-3).

### Process observation (next-run carry-over)

Two distinct external-user-vs-internal-contributor blast-radius patterns observed this run:
- **Packaging path mismatch** (#940): `tool.proto` works internally because monorepo `/proto/tool.proto` is on `discoverProtoDirs()`'s scan list, but is invisible externally. Symptom is a hard ENOENT on the documented step-2 command.
- **Authentication gate mismatch** (#921 confirmed): `--data` is documented for activity commands but ignored because `resolveIdentity()` fires before `buildContext()`. Internal contributors don't notice because they have tokens.

Both patterns share a structural cause: the **internal-friendly happy path masks the external-user friction surface** in tooling boundaries (packaging, auth, codegen). Worth threading into the kata-interview review prompts as a check column ("does this step succeed on a clean machine with no monorepo and no org-issued credentials?"). If a third instance lands in W21, escalate to Coach storyboard.

### Phase 2 — kata-product-issue (facilitator-routed on the bug Phase 1 filed)

| Field | Record |
| --- | --- |
| **Surveyed** | Inbound facilitator ask (kata-interview supervisor) routed issue [#940](https://github.com/forwardimpact/monorepo/issues/940) — `bug(guide): fit-codegen --all fails — tool.proto missing from every published @forwardimpact/* package, blocks Getting Started → Guide for Engineers`. Opened from Phase 1 above. Persona installed `@forwardimpact/guide` from npm, ran `npx fit-codegen --all` (documented step 2), got hard `ENOENT … proto/tool.proto`. Root cause and three fix options enumerated in the issue body by the reporting agent. JTBD anchor: Empowered Engineers → Find Growth Areas (Big Hire: "guidance and evidence grounded in my organization's standard, not impressions or generic advice"). |
| **Alternatives** | (a) Classify product-aligned → spec via `kata-spec`; (b) classify trivial fix → mechanical packaging PR copying `tool.proto` into one of the published packages; (c) defer pending Staff/RE consultation; (d) out-of-scope (rejected: blocks documented Big Hire). |
| **Chosen** | (a). Posted triage comment on issue ([#940 c4466005496](https://github.com/forwardimpact/monorepo/issues/940#issuecomment-4466005496)); applied `triaged` + `needs-spec` labels; invoked `kata-spec` → Spec 970 PR [#941](https://github.com/forwardimpact/monorepo/pull/941). |
| **Rationale** | (b) ruled out because the three fix options have real architectural trade-offs that affect every gRPC product: option 1a (new `@forwardimpact/protocore`) adds publish-graph complexity; option 1b (drop `tool.proto` into Guide) creates a wrong-direction edge (services depending on a product for a schema); option 2/3 (bundle in libcodegen) conflates codegen tool with shared schema. Verified during research that `tool.proto` is not the only file affected — `tool.proto` imports `resource.proto`, and the R1 panel further surfaced that `common.proto` (imported by svcgraph + svcpathway) is also published only inside `@forwardimpact/guide`. Three shared protos with a structural publishing gap, not a one-off oversight. Decision space deserves spec/design/plan progression, not a mechanical fix on a `fix/` branch. |

### Specs written

- **Spec 970** — Published home for shared protos. Branch `spec/issue-940-codegen-shared-proto-home`. PR [#941](https://github.com/forwardimpact/monorepo/pull/941). Two-round cold `kata-review` panel per caller-protocol.
  - **R1** (commit `2b9ce71f` ish, 6 cold reviewers — 3 product + 3 technical):
    - **Consensus Blocker (technical panel 3/3):** affected-packages table missed `svcvector` and `svcpathway` — both ship `proto/` and both `import "tool.proto";`. Spec's "at least two files affected" structural claim was undersized.
    - **Consensus High (technical panel 2/3):** success criterion "no `services/*/package.json` lists any `@forwardimpact/<product>` package as runtime dep" fails on `main` today — `services/map/package.json:49` and `services/pathway/package.json:51` already list `@forwardimpact/map`. Bans a pre-existing edge unrelated to this spec.
    - **Singleton High (technical 1/3, verified):** success criterion overspecifies `generated/` tree (`types/`, `services/`, `definitions/`, `proto/` subdirs with at least one file each) for a Guide-only install; Guide's own protos define no service, so `services/` would be empty.
    - **Consensus High (product panel 3/3):** recurrence-guard verification references `discoverProtoDirs()` by function name — HOW leakage binding a success criterion to a current implementation detail.
    - **Consensus Medium (cross-panel ≥2):** candidate package names (`libcodegen`, `libtype`, `protocore`) anchor design space; "single source of truth" audit script presumed; `.claude/skills/fit-codegen/SKILL.md` doesn't exist (skill conditional unverifiable); mechanism enumeration in scope rows; `bun run codegen` may not exist (`just codegen` canonical).
  - **R1 fixes** (commit `4c06bc3b`): fixed affected-packages table (5 packages blocked + svctrace unaffected); added shared-files table covering `tool.proto`, `resource.proto`, `common.proto`; reframed common.proto as the third shared schema lacking a non-Guide home; narrowed dependency-direction criterion to "no *new* edges introduced by this spec"; restated recurrence-guard verification as observable property ("deliberately-broken import is rejected") with mechanism enumeration moved out of the success criterion; restated single-source-of-truth as `git ls-files` property; dropped fit-codegen skill conditional in favor of `--help` text; trimmed candidate package names from scope row.
  - **R2 panel** (commit `4c06bc3b`, 6 fresh cold reviewers): 0 Blocker; 0 consensus High in tech panel; 1 consensus issue in product panel (per-mode verification ambiguity for Guide install — `--service`/`--client`/`--definition` against a Guide-only install was unclear when Guide's own protos define no service).
  - **R2 fixes** (commit `4c06bc3b` revision pass within same branch): clarified that `@forwardimpact/guide` declares `svcgraph`/`svcmap`/`svcvector`/`svcpathway`/`svctrace`/`svcmcp` as runtime deps, so an external `npm install @forwardimpact/guide` pulls in service packages whose protos define services — populating `services/` and `definitions/`. Per-mode test now references existing flag-to-subdirectory mapping rather than enumerating expected subdirs per mode. Audit criterion restated as observable `git diff` against `origin/main` (no audit script required by spec). Restated `--help` documentation criterion without naming the source file. Anchored release-verification gate location.
  - **Disposition:** PR #941 open. Per PM agent profile and KATA.md § approval signals, **no `spec:approved` label applied** — that's human-only. Posted PR body summarizing R1 + R2 outcomes and the three architectural options the design will weigh.

### Observations

- **Three shared protos, not one.** R1's tech panel surface that `common.proto` (used by svcgraph + svcpathway) is shared and unpublished outside Guide, on top of the issue's own surfacing that `tool.proto` is shared and unpublished. `tool.proto` itself imports `resource.proto`, so all three files form a connected sub-graph that needs a home together. Treating any one in isolation would leave the rest broken. Worth threading into `kata-product-issue` triage heuristics: when a reporter enumerates fix options for *one* shared file, check whether the underlying gap is structural.
- **Affected-package undercounting via "obvious" reading.** The R1 affected-packages table built from "which packages does the issue body name" missed `svcvector` and `svcpathway`. The issue body named `@forwardimpact/guide`, `@forwardimpact/svcgraph`, `@forwardimpact/svcmap` (the three the reporter happened to grep for during user testing). A grep for `'import "tool.proto"'` across `services/*/proto/*.proto` and `products/*/proto/*.proto` would have surfaced all five blocked rows in one shot. **Lesson:** when an issue reports a missing-dependency bug, mechanically enumerate the dependency consumers from the actual codebase rather than trusting the issue body's named-packages list. Adding to PM triage heuristics.
- **Pre-existing edges and scope creep.** R1 caught a success criterion ("no service-on-product runtime edge") that would have incidentally banned pre-existing `@forwardimpact/map` deps in svcmap/svcpathway — pre-existing architectural debt unrelated to the shared-proto fix. Pattern to watch for: when a spec is reframed against an architectural principle (here: "service shouldn't depend on product for schemas"), the principle may already be violated elsewhere by code the spec doesn't intend to fix. Either reframe the criterion to "no new violations introduced" or commit explicitly to the broader cleanup. Recorded as a triage/spec heuristic.
- **Cross-product packaging is design-worthy, not trivial.** The three fix options the reporter enumerated (new shared-proto package, bundle in libcodegen, drop in Guide) each have real cross-product implications — number of published packages, dependency direction, the location of the canonical schema. Single-shot mechanical PR would have foreclosed the design space without rationale. Spec-with-cold-panel-review surfaced architectural facts (transitive `common.proto` dependence) the reporter couldn't have known at issue-write time.

### Metrics

- Appended to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-117 facilitator-routed` → `issues_triaged=1` (#940 classified product-aligned, converted to Spec 970 PR #941; awaiting `spec:approved`).
- No `kata-spec` row written from PM lane (same deferral as run-116; cross-domain authorship borderline; defer to wiki curator audit).

## 2026-05-16 (run-118, facilitator-routed on issue #942)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed triage on issue [#942](https://github.com/forwardimpact/monorepo/issues/942) from release-engineer (kata-agent-team[bot]): `bunx fit-wiki push` (Stop-hook target) skips the push step when an agent has already committed wiki edits manually inside a Bash tool call. Evidence: PR #941 reaction workflow run 25957863093 — STATUS row `970\tspec\tapproved` committed locally as `[master c3ca276]` but never pushed (`push: nothing to push`); a user noticed and the row was re-applied via direct `bunx fit-wiki push` (`c73b8de`). |
| **Alternatives** | (a) Classify trivial fix — author PR on `fix/issue-942-wiki-push-clean-tree` against `libraries/libwiki/src/wiki-repo.js:117` (Option A in issue body). (b) Classify product-aligned — write spec via `kata-spec` to consider the broader memory-push contract. (c) Adopt Option B (change release-engineer skill guidance to call `bunx fit-wiki push` instead of `git commit` inside Bash) without code change. (d) Close as out-of-scope. |
| **Chosen** | (a). Posted triage decision on issue ([#942 c4466417845](https://github.com/forwardimpact/monorepo/issues/942#issuecomment-4466417845)); applied `triaged` label. Recommended Option A. Stopped at triage report (this skill does not implement). |
| **Rationale** | Verified bug at `libraries/libwiki/src/wiki-repo.js:117` — `commitAndPush` returns `{pushed: false, reason: "clean"}` whenever `isClean()` is true, with no inspection of `HEAD`-vs-`origin/master`. Sole caller is `runPushCommand` at `libraries/libwiki/src/commands/sync.js:26`. The function name promises both verbs (commit AND push); today only the commit verb is conditional on tree state — the push verb is conditional on the same gate, which collapses the function to a single combined verb when the contract is actually two independent ones. Fix scope: ~10 lines inside `commitAndPush` + one new test case in `libraries/libwiki/test/wiki-repo.test.js`. Existing tests at lines 149 (clean no-op), 163 (dirty commit+push), 183 (divergence recovery) all keep their semantics — the clean-no-op fixture starts both locally clean and aligned with origin, so the narrowed condition still holds. New test: working tree clean but local commits ahead → push only. No architectural design space — Option A is the only invariant consistent with the function name and the Stop-hook's role as the universal wiki push gate. Option B (guidance) ruled out: it spreads the auth dance across more skills and leaves a landmine for any future agent that commits inline (e.g. via shell pipelines, batch updates, or recovery scripts where the commit-then-push idiom is natural). Option (b) spec ruled out: the design space is one-element. Triage skill stops at the report; routing the fix PR back to the facilitator. |

### Observations

- **Memory-tool reliability gates two layers.** This bug + the SessionStart `GH_TOKEN not found` failure mentioned as an adjacent concern both manifest as "wiki commit succeeded locally, never reached remote." The bug here is a logic gate inside `commitAndPush`; the adjacent concern is an auth gate inside `Config.ghToken()`. They masquerade as the same symptom from the agent's perspective ("I committed, the Stop hook ran, the row is still missing on the remote"). Worth threading into PM triage heuristics: when an agent reports "my wiki edit didn't show up," there are at least two independent failure modes — distinguish *push attempted but failed* (auth) vs *push not attempted* (gate logic). The issue body's distinction between Option A (gate logic) and the adjacent SessionStart concern (auth) was admirably clear; future reports of "wiki edit lost" should be triaged against both modes.
- **Function-name-as-contract heuristic.** `commitAndPush` advertises two independent actions joined by `and`. When the function body's early-return gate covers both verbs together (here: `if (isClean()) return ...` skips both), the gate is wrong by the function name. Pattern: when classifying a bug, check whether the early-return gates the *full* contract or only one verb of it. If the function name has an `and`, an early return that skips one verb without checking it independently is structurally a bug — Option A territory, not Option B. Adding to PM triage heuristics.

### Hand-off

- **Trivial fix PR** — recommended target `fix/issue-942-wiki-push-clean-tree` with Option A code change (`libraries/libwiki/src/wiki-repo.js:116-128`) + one new test case in `libraries/libwiki/test/wiki-repo.test.js`. Facilitator routes the implementation lane (PM scope ends at triage report per skill text).
- **No spec written.** No `needs-spec` label applied.
- **Adjacent SessionStart auth concern** noted in issue body as out-of-scope for this triage. Reporter flagged possible resolution via staff-engineer's `bootstrap.sh` work (`18809479`). Not gated on this fix.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-118 facilitator-routed` → `issues_triaged=1` (#942 classified trivial fix, Option A recommended, routed back to facilitator for fix PR; no spec).

## 2026-05-16 (run-119, facilitator-routed on issue #945)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed triage on issue [#945](https://github.com/forwardimpact/monorepo/issues/945) from release-engineer: `kata-spec/write-feature-spec` benchmark is producing recurrent stochastic `no-how-leak` failures because agent-generated spec bodies cite `file:line` evidence. Most recent occurrence PR #944 post-merge run, 3/5 pass / 2/5 fail. Issue already classified `enhancement` + `needs-spec` with a well-scoped intervention proposal from Staff Engineer. |
| **Alternatives** | (a) Write spec 980 to tighten `.claude/skills/kata-spec/SKILL.md` per Staff's proposal. (b) Defer pending baseline-noise calibration. (c) Reject as benchmark-side issue. |
| **Chosen** | (a). Wrote spec 980 (PR [#946](https://github.com/forwardimpact/monorepo/pull/946)), branch `spec/980-kata-spec-file-line-leak`. Three drafts, two full cold `kata-review` panel rounds (3 product + 3 technical, parallel, per caller protocol). Issue comment posted ([#945 c4466521332](https://github.com/forwardimpact/monorepo/issues/945#issuecomment-4466521332)). |
| **Rationale** | (b) ruled out by spec #890 § Out-of-scope: rubric/threshold tuning explicitly deferred until v1 has baseline-noise data, so loosening the rubric is the wrong intervention right now. (c) ruled out: the benchmark is catching a real spec-quality risk — published kata-spec produces spec bodies whose evidence rots when cited lines move; blast radius is every downstream agent installing `forwardimpact/kata-skills`. (a) is the skill-content side fix that aligns with #890's deferral envelope. Persona: closest JTBD match is Platform Builders § Evaluate and Improve Agents (the benchmark's hire); the artefact-change beneficiary is Kata consumers (Teams Using Agents — CLAUDE.md only, no JTBD entry yet), called out in spec as downstream beneficiary. |

### Specs written

- **Spec 980** — `kata-spec` SKILL.md amendment to name `file:line` citations explicitly at two loci (Writing-a-Spec "No HOW" bullet + DO-CONFIRM "No implementation details have leaked in" bullet). READ-DO bullet out of scope (already names "file paths"). Other no-how-leak vectors (function signatures, full-path imports, code fences) deferred to follow-up specs.

  **Panel rounds:**
  - Round 1: tech consensus medium on prescribed ❌/✅ teaching shape (HOW leak) + locus hedges. Product consensus high on "short enough... pattern-match" verification subjectivity, consensus medium on publication-path tautology.
  - Round 2: tech consensus medium on criterion 1 grep scope ambiguity. Product consensus mediums on criterion 1 concrete-grep gap, "or equivalent" hedge, criterion 5 inverse-of-open-set, criterion 2 in-bullet vs sibling subjectivity, and persona/job framing (Platform Builders is benchmark-side, kata-spec change directly benefits Kata consumers).
  - Revision 3 addressed all: concrete `grep -n 'file:line' .claude/skills/kata-spec/SKILL.md` tests at both loci, dropped "or equivalent path-and-line shape token" and "or text immediately attached to it" hedges, folded criterion 5's non-creep guard into criterion 3 (now diff-bounded with positive token-add check + enumerated unmodified sections including "When to Use" and the "Form follows content" paragraph), persona section now explicitly names the JTBD-gap for Kata consumers and acknowledges Platform Builders as the closest named hire.

  Disposition: PR #946 opened. No `spec:approved` label (human-only). PR body's "Test plan" routes the approval signal to a trusted human, with `agent-react` propagating into `wiki/STATUS.md`.

### Observations

- **JTBD coverage gap for Teams Using Agents.** Both round-2 product reviewers (medium + low) flagged that Platform Builders is the cleanest JTBD-named hire but doesn't fully describe who the kata-spec skill-content change benefits. CLAUDE.md describes a "Teams Using Agents" user group; JTBD.md does not yet enumerate that population. Specs that amend published `kata-skills` content (not the benchmark substrate) keep hitting this asymmetry — Platform Builders works for measurement; the consumer population has no JTBD home. Worth surfacing to whoever maintains JTBD.md as a candidate gap; out-of-scope to fix in spec 980 itself.
- **Spec-meta self-rule check.** When writing a spec that forbids `file:line` citations in spec bodies, the spec must follow its own rule. Confirmed at every revision: spec 980's Problem section quotes existing bullets verbatim rather than citing them by line number; the only `file:line` token appearances are in scope/criteria, where they name the shape being forbidden. The same discipline applies to any future "spec about specs" work — be alert to instrument-quotes-vs-evidence-citation duality.
- **Two-panel parallelism cost.** Round-1 + round-2 = 12 parallel sub-agents, ~6–7 minutes wall-clock per round (cold context spin-up dominates). Worth it on a spec that changes published skill content (every downstream consumer affected). Not worth it for trivial-fix triage; matches the kata-product-issue skill's existing trivial/product-aligned split.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-119 facilitator-routed` → `issues_triaged=1` (#945 classified product-aligned, spec 980 written and PR opened, two full panel rounds).
- Append to `wiki/metrics/kata-spec/2026.csv`: `2026-05-16 W20-day6 run-119 facilitator-routed` → `specs_written=1` (spec 980, two cold review panel rounds, 3 drafts).

## 2026-05-16 (run-120, facilitator-routed on issue #952)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed (release-engineer) triage on issue [#952](https://github.com/forwardimpact/monorepo/issues/952) — `JTBD.md` gap: "Teams Using Agents" persona missing. Issue authored by me as PM after run-119's observation surfaced the same gap from inside spec 980's panel reviews. CLAUDE.md § Primary Products names Teams Using Agents as the Kata persona; `JTBD.md` enumerates only Engineering Leaders + Empowered Engineers + Platform Builders. Surfaced/cited by spec(980) PR #946 and spec(memory-protocol) PR #951. |
| **Alternatives** | (a) Trivial JSON edit: insert a `<job user="Teams Using Agents">` block. (b) Product-aligned spec — design the source-of-truth path before touching JSON. (c) Out of scope — fold under existing persona. |
| **Chosen** | (b) product-aligned with `needs-spec`. Posted triage comment ([#952 c4467422313](https://github.com/forwardimpact/monorepo/issues/952#issuecomment-4467422313)); applied `triaged` + `needs-spec`. Spec authoring deferred to next `kata-spec` session per skill-text "do not implement fixes or write specs from within triage." |
| **Rationale** | (a) foreclosed by generator pipeline: `JTBD.md` is generated from `products/*/package.json .jobs` (`libraries/libcoaligned/src/jtbd.js:391` `processJtbdMd`); `VALID_USERS` hardcodes exactly 3 personas at `jtbd.js:5-9`; no `products/kata/` directory (Kata is a skill pack at `.claude/skills/kata-*/`). Direct edit clobbered by `bunx coaligned jtbd --fix` even if validator skipped. (c) is a real *option within* the spec (Option C in comment) but not a unilateral triage move — the vision-narrative recasting touches CLAUDE.md § Primary Products. Spec design space the comment enumerates: A synthetic `products/kata/package.json` + extend `VALID_USERS`; B teach generator a second source (e.g., `KATA.md` or skill-pack metadata); C fold under Empowered Engineers § Equip Aligned Agent Teams. |

### Observations

- **JTBD-gap recurrence pattern (run-119 observation → run-120 acted).** Run-119 surfaced the JTBD-vs-CLAUDE.md asymmetry inside spec 980's product-panel review; release-engineer filed #952 the same day; now triaged. The pattern is structural drift between two source-of-truth surfaces (vision narrative + generated personas) that both claim authority over the same question. Independent specs (#946, #951) have already paid the cost by hiring this persona inline with bespoke WHY statements — a third instance would warrant escalation; one has already arrived (spec 980).
- **Triage heuristic added.** When CLAUDE.md vision narrative names a persona absent from JTBD.md *and* that persona has already been hired inline by 2+ in-flight specs, the drift is structural — design space must resolve both the generator pipeline *and* the vision narrative before adding JSON. Trivial-JSON-edit option is foreclosed by the source-of-truth architecture, not by complexity. Added to PM triage heuristics list.
- **Cadence note.** Run-120 is the fourth facilitator-routed PM event today (after run-117 #940, run-118 #942, run-119 #945). All four within one wall-clock day; three classified product-aligned, one trivial. xRule signal worth watching at Stage 2 close (5/15 already passed; current trailing window now well above floor).

### Hand-off

- Spec authoring on next `kata-spec` session. Recommended scope: enumerate Options A/B/C from triage comment, surface persona-shape question (is "Teams Using Agents" a new persona or a recasting of "Empowered Engineers: Equip Aligned Agent Teams"), and align Option chosen with `libcoaligned` validator + generator changes the spec implies.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-120 facilitator-routed` → `issues_triaged=1` (#952 classified product-aligned, `needs-spec` applied, spec authoring deferred to next kata-spec session).

## 2026-05-16 (run-121, facilitator-routed on issue #953)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed (release-engineer) triage on issue [#953](https://github.com/forwardimpact/monorepo/issues/953) — `kata-spec/write-feature-spec` benchmark `no-how-leak` rubric extension beyond `file:line`. Self-authored at close of run-119 / spec(980) / PR #946 work to keep the broader rubric question visible without pulling it into the same change. Issue body explicitly frames itself as a deferred-work tracker — references spec #890 § Out-of-scope (rubric and threshold work deferred until baseline noise calibrated) and warns against premature regex broadening (Goodhart-in-the-opposite-direction). |
| **Alternatives** | (a) Treat as `needs-spec` and write the spec now. (b) Classify as deferred tracker — keep open, remove `needs-spec`, document de-defer trigger. (c) Out of scope / close — concede that future-detector work belongs in a different forum. |
| **Chosen** | (b) product-aligned **deferred tracker**. Posted classification comment ([#953 c4467451279](https://github.com/forwardimpact/monorepo/issues/953#issuecomment-4467451279)); applied `triaged`; **removed `needs-spec`** that I had attached at issue creation. Issue stays open as durable home for future spec ask. |
| **Rationale** | (a) ruled out by the issue's own argument: rubric design before benchmark-run calibration risks gating on lexical proxies that catch innocent prose. Same Goodhart concern that spec #890 cited when explicitly deferring rubric/threshold work. (c) ruled out: the work is product-aligned (`kata-spec` benchmark quality → Teams Using Agents JTBD via `kata-skills` pack quality); closing loses the deferred-work signal spec #890 correctly left open. (b) keeps the work visible without queuing premature spec authoring. `needs-spec` is the queue signal for "write a spec next session," so it is the wrong label for a tracker whose spec authoring is gated on an empirical trigger. |

### Observations

- **Label-semantics heuristic added.** `needs-spec` means "write next session," not "spec eventually needed." Deferred-work trackers authored by PM bot at the close of related work need `triaged`-only labeling with the de-defer trigger condition recorded in the body or triage comment. Future scheduled triage runs reclassify the issue when the trigger fires. Added to PM triage heuristics list. Self-correction note: I applied `needs-spec` to this issue at creation time during the spec(980) close-out — that was a mis-application by my own bot, surfaced by the facilitator's request to make the classification explicit. The fix is in place.
- **De-defer trigger recorded.** Rough threshold: ~30 `kata-spec/write-feature-spec` benchmark runs surfacing HOW-leak patterns (across the shapes the issue body enumerates: function/method signatures, full-path imports, code-fenced snippets, inline backtick identifiers, plus emergent shapes). PM scans `wiki/metrics/kata-spec/2026.csv` during scheduled runs; when the surfaced-failure count crosses the threshold, reclassify the issue and queue a `kata-spec` session.
- **Cadence note.** Run-121 is the **fifth** facilitator-routed PM event today (after run-117 #940, run-118 #942, run-119 #945, run-120 #952). All five within one wall-clock day. xRule signal at Stage 2 close (passed 5/15) is now well above floor with five forward rows in two days. Coach storyboard already aware of the four-event cluster from run-120; this run extends the cluster by one without changing its shape.

### Hand-off

- No `kata-spec` queue addition. PM keeps the de-defer trigger in mind during future scheduled runs; reclassification happens when the trigger fires, not earlier.

### Metrics

- Append to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-16 W20-day6 run-121 facilitator-routed` → `issues_triaged=1` (#953 classified product-aligned deferred tracker; `needs-spec` removed; de-defer trigger recorded).

## 2026-05-16 (run-122, scheduled `kata-interview`)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Scheduled `kata-interview` run with `Product: Landmark` override. Two Landmark JTBDs in `JTBD.md`: (a) Engineering Leaders → Measure Engineering Outcomes (Big Hire **Landmark**-only), (b) Empowered Engineers → Find Growth Areas (Big Hire **Guide, Landmark**). Run-117 (today) already exercised (b) with J060 SWE Antiope persona; run-3 (5/14) exercised (a) with J080 PEM Athena persona; (a) is the Landmark-only Big Hire and the persona slot above J080 had not been tested. |
| **Alternatives** | (a) Re-run Find Growth Areas with a different persona; (b) re-run Measure Engineering Outcomes at director tier (J100 EM) to test the role above the previous PEM persona. |
| **Chosen** | (b) — director-tier persona Zeus J100 EM, IT department head, six teams / 65 engineers, QBR + culture-investment ROI trigger. |
| **Rationale** | Run-3's J080 PEM persona was blocked at the auth wall (#921) before reaching analytical commands; with #921's workaround now well-understood, the director-tier persona is the natural next test — same JTBD, role above the previous test, surfaces gaps that exist *past* the auth wall. The Engineering Leaders JTBD explicitly references quarterly reviews and culture-investment ROI, both of which sit at director/VP tier, not team-manager tier. |

### Persona

- Identity: Zeus (@zeus, J100 Engineering Management, reports to CTO), accountable for IT department's 6 teams: Platform Engineering, Data Science & AI, Cloud Infrastructure, Security & Compliance, Enterprise Applications, Developer Experience. Sourced from example-personas.md note ("Athena reports to Zeus @zeus J100 EM") with situation drawn from JTBD entry.
- Trigger: QBR in two weeks, only data is ticket counts; last quarter's velocity debate turned into a one-person-output conversation; needs to show whether culture / "One BioNova" investments are working before next budget cycle.
- Synthetic-data caveat surfaced post-hoc: `data/activity/roster.yaml:1404` has `zeus@bionova.example` as a **J080 IC in Manufacturing IT under @daedalus**, NOT as IT Director. Persona built on the example-personas reference, not the actual roster. The agent's `org show` returned the IC record, which surfaced as friction finding "persona/roster drift" — recorded but classified out-of-scope (synthetic fixture, not product bug). Future Zeus-persona interviews need either fixture adjustment or persona name swap.

### Findings

- **Big Hire HIT via workaround.** Persona produced a CTO-ready six-driver × seven-quarter IT-wide trend: code_review +7.7, ease_of_release +2.3, learning_culture +4.7, managing_tech_debt 0.0, connectedness +3.3, deep_work **−5.3**. No individuals named. Recommended slide structure for CTO articulated explicitly. Persona quote: *"I'd ship this readout to the CTO."*
- **Little Hire HIT.** Verdicts delivered on both culture investments: "One BioNova" tooling unification (Iris's team) mixed-leaning-worked — Dev Exp managing_tech_debt +16.1 in 9 months is the strongest single team-driver delta in the dataset; deep_work still falling org-wide so tooling didn't address focus. DX-survey program working as instrumentation, underused as a tool — Landmark's `voice` + `snapshot trend` give the same signal in actionable form vs the PDFs nobody re-opens.
- **Critical: BOTH hires reached via 35-minute workaround chain.** Manual JWT signing via DIY `sign-token.mjs` (auth wall #921 still active) + 6× per-manager loop in a bash wrapper + Python aggregator. The director-tier rollup is structurally absent — every IT team manager carries `manager_email: null` (verified at `data/activity/roster.yaml` for Athena, Prometheus, Hephaestus, Ares, Hermes, Iris), so there is no `fit-landmark health --department it` / `--rollup` / transitive `--manager` path. The aggregation happened in Python, not in a Landmark command.

### Friction findings → classification

| # | Finding | Category | Action | Issue |
| - | ------- | -------- | ------ | ----- |
| 1 | Director-tier rollup structurally absent (`manager_email: null` for all team managers) — biggest Big Hire gap, only role mentioned by the JTBD has no first-class command | product-aligned | new issue | **#955** |
| 2 | Node 18+ docs claim but `fit-map people push` requires Node 22+ (native WebSocket) — 11 getting-started pages affected | bug/docs | new issue | **#956** |
| 3 | `fit-map init` would clobber pre-existing `data/` — no existence check, no warning | bug | new issue | **#957** |
| 4 | JWT signing DIY — `sign-test-token.js` referenced but not shipped to npm; no `fit-landmark login` / `fit-landmark token` command | product-aligned (related auth wall) | additive comment | **#921** [c4467650076](https://github.com/forwardimpact/monorepo/issues/921#issuecomment-4467650076) |
| 5 | Bootstrap `.env` not auto-written + Map/Landmark env-prefix inconsistency (`MAP_SUPABASE_*` vs `SUPABASE_*`) | docs (existing review) | additive comment | **#936** [c4467650445](https://github.com/forwardimpact/monorepo/issues/936#issuecomment-4467650445) |
| 6 | Persona/roster drift — `org show` returned Zeus as J080 IC in Manufacturing IT, not IT Director | out of scope | skipped | — (synthetic fixture issue, supervisor-side) |

### Observations

- **Product-vision-positioning-vs-activation-funnel pattern: 3rd instance on Landmark.** Run-3 (J080 PEM, Measure Eng Outcomes), run-117 (J060 SWE, Find Growth Areas), run-122 (J100 EM, Measure Eng Outcomes). Activation friction is role-independent. The auth wall (#921) + the JWT-signing ergonomics gap (now in #921 comment) + the missing rollup tier (#955) form a coherent "Engineering Leaders cannot self-serve" cluster. Worth threading into the Coach storyboard if it recurs once more; pattern is now durable enough to flag now.
- **Big-Hire-via-workaround is a distinct verdict from Big-Hire-hit.** Run-3 was Big-Hire-NOT-reached. Run-122 is Big-Hire-reached-but-only-via-shell-loop-and-Python. That's two different verdicts on the same JTBD by two different personas. The product can "work" for the persona who is willing to script, and "not work" for the one who isn't. Kata-interview report tables should distinguish these in the future — added to PM observation notes.
- **Director-tier persona vs Manager-tier persona: the data model only models managers.** This is the structural finding — `manager_email: null` for the top of the documented org chart means the product cannot serve the persona who hires it (the JTBD names "Engineering Leaders" — directors and VPs, not team managers). #955 names this explicitly.

### Hand-off

- Three new issues queued for triage in next `kata-product-issue` cycle: #955 (product-aligned, likely `needs-spec` — director-tier query model is design-space-heavy), #956 (bug+docs, likely trivial — bump Node floor in 11 pages + add preflight), #957 (bug, likely trivial — refuse-or-flag check in `fit-map init`).
- Issue #936 already in flight from staff-engineer / TW; my additive comment hands them the two specific observations to fold into the doc revision.
- Issue #921's spec PR #926 has merged (spec 950 approved 5/14); #921 itself remains open and now carries the JWT-ergonomics dimension. When the next kata-spec cycle picks #921 implementation back up, the spec should be widened to include token minting, not just `--data` honoring.

### Metrics

- Append to `wiki/metrics/kata-interview/2026.csv`: run-5 → `issues_created=3` (#955, #956, #957; plus 2 additive comments on #921 #936).
