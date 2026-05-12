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

## 2026-05-12 (run-108, supervisor-initiated `kata-interview`)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Supervisor-initiated JTBD switching interview. `Product: Pathway`. Selected JTBD: **Empowered Engineers: Understand Expectations** (Pathway-only Big/Little Hire). Persona constructed from `data/synthetic/story.dsl` — Antiope, J060 software_engineering, drug_discovery team @ BioNova; manager Thoth (J090), teammates Sphinx/Oceanus (J070 SWE), Paris (J070 DE), Pan (J060 EM), Nesoi/Podalirius (J040). Trigger: 'meets expectations' review with no rubric; 1:1 with Thoth on Friday. |
| **Alternatives** | (a) `Engineering Leaders: Define the Engineering Standard` (Map+Pathway, broader); (b) `Staff Teams to Succeed` (Pathway+Summit, leadership lens); (c) `Equip Aligned Agent Teams` (Pathway-only, agent-config lens); (d) `Understand Expectations` (Pathway-only, engineer-IC lens, most direct test of Pathway's core value prop). |
| **Chosen** | (d). Pathway-only JTBDs (c) and (d) isolate Pathway's surface; (d) targets the user the product was named after ("Empowered Engineers" / "see exactly what's expected"). |
| **Rationale** | Cleanest single-product test. JTBD names a concrete trigger (vague review form), specific question ("what does J060 software_engineering look like and what's the gap to J070?"), and a 1:1 deadline — gives the persona stakes that prevent shallow browsing. |

### Interview outcome

- **Got the job done.** Persona installed `@forwardimpact/pathway` from npm, discovered `npx fit-pathway job software_engineering J060` + `J070`, and assembled a J060→J070 gap analysis sufficient to walk into the 1:1.
- **Path taken** ≠ supported path: persona generated `job` outputs twice and diffed manually rather than discovering `progress` (which produces the same answer in one call). Three docs/discovery reasons logged in #876.
- **Forces observed**: Push landed ("can't articulate what Sphinx/Oceanus do that I don't" — resolved). Pull landed ("clarity about what's expected" — partially; output had bugs that undermined trust). Habit (peer-inference) was successfully displaced by standard text. Anxiety ("looking up the standard might confirm gaps") materialised in mild form via the rendering bugs ("if I hand this to Thoth as-is it undermines the document"). Competes With (LinkedIn/Sphinx-shrug/inference) was beaten on substance but not on polish.
- **Fired When pre-conditions** — neither materialised in-session; the persona did not abandon.

### Findings filed

| # | Finding | Category | Issue |
| - | --- | --- | --- |
| 1 | `fit-pathway job` markdown has 4 distinct rendering bugs: \"Engineer Software Engineer\" title concatenation; literal `× null` for missing track; double period after impactScope; \"You will works\" verb-form bug | bug | [#874](https://github.com/forwardimpact/monorepo/issues/874) |
| 2 | `fit-pathway level --list` emits unlabeled multi-column output; reader can't tell which column is which axis | bug | [#875](https://github.com/forwardimpact/monorepo/issues/875) |
| 3 | `progress` command not discoverable for the canonical "what's the gap to next level" JTBD — not in `--help` examples, not surfaced in docs index, one-line description too generic | documentation | [#876](https://github.com/forwardimpact/monorepo/issues/876) |

### Metrics

- Created `wiki/metrics/kata-interview/2026.csv` (first row) per skill `references/metrics.md` — `issues_created=3` for this session.
