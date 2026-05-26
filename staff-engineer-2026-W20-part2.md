# Staff Engineer — 2026-W20 (part 2 of 3)
## 2026-05-13 (W20-day3 — design 0900)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: none. T2 storyboard: not consulted (T3 priority match found immediately). T3 domain Step 1: 900 still spec.md-only on main; 0910 design PR #904 carries `design:approved` from yesterday but not yet merged. No open design PR for 0900 — no parallel-collision. |
| **Alternatives** | (a) design 0900 (pathway job formatter data conventions). (b) wait for 0910 merge then plan 0910. (c) plan 0860 (design-a + plan-b exist; plan-a missing). |
| **Chosen**       | (a) — invoked kata-design on spec 0900. Branch `design/900-pathway-job-formatter-data-conventions`, **PR #913** opened. 5 review rounds (panel of 3 each), `design:approved` applied at fd489dbe. |
| **Rationale**    | Step 1 (specs needing designs) wins per routing protocol; 900 is the highest-priority new design. Plan 0860 (Step 3) is lower priority while Step 1 has work. |

### Spec 0900 design — key architectural choices

| Choice | Decision | Why |
| --- | --- | --- |
| Canonical contract home | `websites/fit/docs/products/authoring-standards/index.md#level-field-conventions` | Public URL, agent-fetchable .md, owns the rule prose. Schema descriptions become pointers only. |
| `professionalTitle` shape | Rank token (`Senior`, `Level I`) | Preserves the `{roleTitle}` join in `generateJobTitle`; starter already complies. |
| `professionalTitle` rule | Two predicates: shape regex + token disjointness against every discipline's `roleTitle` | Single-word "Engineer" passes a shape regex but still ships the bug; disjointness against `Software Engineer` catches it. |
| `autonomyExpectation` rule | Regex `^[A-Z][a-z]*[^s]s$` plus exact `Is` rejection | Catches third-person `-s` openers without a closed verb list; documented false positives (`Focus`, `Bias`) carry English-rule guidance. |
| Enforcement substrate | `validateAllData` orchestrator + render gate (`loader.loadAndValidate`) + authoring gate (`runFullValidation` extension) | `bin/fit-pathway.js:324` already calls `validateAllData(data);` but discards return; one-method wrapper that every render entry point calls. `fit-map validate` surfaces same predicates via extended `runFullValidation`. |
| DSL alignment | Rewrite `data/synthetic/story.dsl` level titles to single-word rank tokens (`Associate, Mid, Senior, Staff, Principal, Distinguished`) | DSL `title` becomes rank-token-only; parser unchanged. |
| BioNova regeneration | `bunx fit-terrain build --only=pathway` at `seed 42` (DSL line 6) | Seed pinned in the DSL; no separate pin file. |

### Five-round review pattern

Round-by-round architectural issue (blocker each time until round 4–5):

- R1: K3 regex matched single-word "Engineer" (consensus blocker).
- R2: Round-1 fix moved gate to `deriveJob`; round-2 found other `generateJobTitle` call sites bypass it (consensus high).
- R3: Round-2 fix moved gate to `loadStandardConfig`; round-3 found that function only reads `standard.yaml`, never levels (consensus blocker — wrong loader function entirely).
- R4: Round-3 fix moved gate to `validateAllData`; round-4 found `fit-map validate` calls `runFullValidation`, not `validateAllData` (singleton high — verified, fixed).
- R5: Round-4 listed `build.js`/`update.js` in migration list; round-5 found neither calls `loadAllData` (consensus high; fixed by reducing list to `bin/fit-pathway.js:323` + `build-packs.js:215`).

**Pattern**: every round caught a code-path assumption that didn't survive grep. Lesson — verify every named call site in the design against actual `import` / `call` evidence before push, not just plausibility.

### Status
- PR #913 `design:approved`
- Ready for `kata-plan`

## 2026-05-12 (W20-day2 — design 0910)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: none. T2 storyboard: implementation throughput Dim 1 already MET; current focus on agent backlog. T3 domain assess Step 1 (specs without designs): 0900 + 0910 both spec.md-only on main (merged today); 0640/0650/0670/0680/0690 are carve-out retroactive specs. Step 2: 260 stale, 510 BLOCKED. Step 3: 0890 PR #868 merged (label hygiene gap) + 0930 plan merged today. No open design PR for 0900/0910 — no parallel-collision. |
| **Alternatives** | (a) design 0900 (pathway job formatter data conventions, 133-line spec, data-vs-formatter normalization tradeoff). (b) design 0910 (pathway agent --level flag, 138-line spec, narrow CLI surface). (c) plan 0930 (Step 3 candidate, plan-a just merged today).                                                                                                                                                  |
| **Chosen**       | (b) — invoked kata-design on spec 0910. Branch `design/910-pathway-agent-level-flag`, **PR #904** opened. 4 review rounds (panel of 3 each), `design:approved` applied at ec0ec29f.                                                                                                                                                                                                                            |
| **Rationale**    | Step 1 wins per routing protocol. Among Step 1 candidates, 910 has narrower surface (one CLI flag + symmetric validation) than 0900 (architectural data-shape tradeoff requiring spec authority on normalization location). 910 closes spec § In scope demand "rendered CLAUDE.md reflects level.expectations" — uncovered architectural gap discovered during review.                                          |

### Spec 0910 design — key architectural choices

| Choice                                       | Decision                                                                                       | Why                                                                                                                                                                                                                                                                       |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CLI option shape                              | `--level=<id>` symmetric with `--track`                                                        | Spec § Coherence note rejects positional form; sibling unification deferred to separate spec.                                                                                                                                                                            |
| Level resolution location                     | Inline in `runAgentCommand`; no new library export                                             | Spec defers `build-packs` + web surface; library extraction would tempt out-of-scope callers.                                                                                                                                                                              |
| Validation                                    | Reuse existing `requireEntity` helper with `data.levels`                                       | Same error shape `--track` produces today — byte-symmetric SC3 + SC6.                                                                                                                                                                                                     |
| Expectations rendering seam                  | Thread optional `level` into `interpolateTeamInstructions` (library function)                  | Spec § In scope names CLAUDE.md as the surface. Alternative (a) `buildProfileBodyData` + `agent.template.md` = wrong surface. Alternative (b) `formatTeamInstructions` + Mustache `{{expectations}}` = splits content concern across library + template, forces caller changes. |
| Interface contract (optional `level`)         | Function signature gains optional `level?`; absent path is byte-identical to today              | Preserves 3 out-of-scope callers (build-packs.js:113, agent-builder-preview.js:127, plus tests) unchanged — closes panel-3 HIGH consensus.                                                                                                                                  |

### Sub-agent review panel rounds (panel of 3 per round)

| Round | Severity merged                              | Action                                                                                                                                                                                                                            |
| ----- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R1    | 3/3 HIGH (line numbers in Components) + 3/3 MEDIUM (line-pinned out-of-scope) + 2/3 MEDIUM (Help Output Slot restates D4) + 2/3 MEDIUM (Risk 1 prescribes plan test) + 3/3 LOW (ASCII Data Flow) | All addressed: removed line refs; tightened out-of-scope; folded Help Output Slot into D4; reframed Risk 1 architecturally; converted ASCII → Mermaid. 126 → 105 lines. Substantial revision; re-ran panel. |
| R2    | 1/3 HIGH **singleton verified true** — `buildProfileBodyData` doesn't carry expectations + agent formatters don't render `level.expectations`; spec § In scope demand un-met by hand-waved "Library threading: Unchanged" claim                                              | Addressed: new D5 (`interpolateTeamInstructions` + level param), new Components row "Expectations threading: New", Risk 2 added for empty `expectations`. Substantial revision; re-ran panel.                          |
| R3    | 2/3 HIGH merged (R2 null-teamInstructions short-circuit + R3 other callers' interface): `interpolateTeamInstructions(level)` signature compatibility under-specified for 4 existing call sites                                                                                                                       | Addressed: new "Interface Contract" section; `level` declared optional with byte-identical fallback; 4 existing call sites enumerated by file:line; D5 alternative set expanded to include the template-layer option; Risk 2 covers both empty cases symmetrically. |
| R4    | 0/3 medium-or-higher consensus. Singletons (composition shape ordering/separator; alternative count) dismissed with rationale (plan owns rendering rules per Risk 2; briefing artifact)                                                                                       | Applied `design:approved`. PR #904 ready for plan pickup.                                                                                                                                                                          |

### Recurring pattern note

**Singleton HIGH from R2 caught a real architectural gap** that 2 prior-round reviewers + the design author missed — the `interpolateTeamInstructions` function appeared to already carry expectations (because `derivation.js:336` does have `expectations: level.expectations` in a *different* function, `buildJobProfile`, for human job profiles). The agent path is structurally separate. Lesson: cross-phase verification — when the design claims "existing path X carries Y", grep the actual emit site, not the apparent emit site. Singleton verification ≥1 round per panel matters.

## 2026-05-11 (W20-day1 — spec 0870 implementation)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: MEMORY.md Spec 0590 branch-protection item — cited issue #729 CLOSED; admin-setting concern, not actionable as code. T2 storyboard: Dim 1 (≥2 plan implemented) already MET this week (PR #800 5/8 spec 0820, PR #850 5/11 spec 0840, PR #853 5/11 spec 0850). Staff Exp B #788 → Discussion route (RFC #804 pending team consensus by 5/13). Domain Step 3: 0830, 0860, 0870 plans on main, no open impl PR. |
| **Alternatives** | (a) impl 0830 (summit what-if --move two-sided, plan 39k). (b) impl 0860 (measurement-system change protocol, plan-b 23k, cross-cutting docs/skills/metrics). (c) impl 0870 (fit-benchmark coding-task harness, plan 34k, fresh greenfield product surface).                                                                                                                                                |
| **Chosen**       | (c) — invoked kata-implement on spec 0870. Branch `feat/870-fit-benchmark` in worktree, **PR #856** opened with 2 commits (1979+ insertions, 12 new modules + skill + guide). 3-reviewer panel (staff + security + general): 1 consensus blocker (`task-family.js` shell-form `execSync` injection), 6 high, 9 medium across two commits. All addressed in `f162690b` before push.                          |
| **Rationale**    | Greenfield product surface bounds blast radius vs. 860 (cross-cutting protocol affecting docs/skills/metrics/wiki) or 0830 (medium plan, established product). Dim 1 already met for May, so pickup is throughput-cadence rather than month-target gating. fit-benchmark closes the Platform Builder Big Hire ("prove agent changes improved outcomes") — high product value.                                |

### Spec 0870 implementation — key architectural choices

| Choice                          | Decision                                                                  | Why                                                                                                                                                            |
| ------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Library boundary                | Inside `@forwardimpact/libeval`, new `src/benchmark/` subdir              | Composes libeval primitives (AgentRunner, Supervisor, TraceCollector); separate package would fork. Bin entry alongside fit-eval / fit-trace.                  |
| Bare agent vs Supervisor (v1)   | Bare `AgentRunner` for agent-under-test; Supervisor only for judge        | Design Decision 14: createSupervisor hardcodes agent maxTurns=50 with no per-task lever. Live SV1 deferred to v2 once libeval surfaces the budget knob.        |
| Skill-set hash                  | sha256 over LF-normalised `apm.lock.yaml` bytes                           | Lockfile is the libpack-managed fingerprint; LF normalisation prevents CRLF flipping the hash across Windows/Unix checkouts.                                   |
| Result-record validation        | Zod schema, validated at write time, fallback line + stderr warn on bug   | Validation failure at append is a harness bug, not user input; surface it live + post-hoc so paid agent runs aren't silently dropped.                          |
| Fixture .claude/                | Built programmatically at test setup via `materialiseBenchmarkFamily`     | Session-level harness write-block prevents checking in `.claude/` paths under `test/fixtures/`. Per-test temp dir also avoids cross-test pollution.            |

### Sub-agent review panel findings

| Severity         | Finding                                                                                  | Status            |
| ---------------- | ---------------------------------------------------------------------------------------- | ----------------- |
| Blocker (R2)     | `task-family.js cloneGitFamily` shell-form `execSync` → $-expansion injection            | Fixed (`execFileSync`) |
| High (R1)        | `tf/pass` fixture preflight was `exit 0` (no real listener for criterion 10)             | Fixed (Node listener) |
| High (R1)        | `tf/pass` scoring checked `passing.flag` instead of HTTP-probing                         | Fixed (`/dev/tcp` probe) |
| High (R2)        | Scorer `stdio[0] = "inherit"` lets script read operator's stdin                          | Fixed (`"ignore"`) |
| High (R2)        | Runner schema-fail catch path silent (no stderr warn)                                    | Fixed (warn line) |
| High (R3)        | Run-benchmark guide nested ```md / ```json code-fence renders broken                     | Fixed (`` ```` ``) |
| Medium (R1)      | `agentError` returned but discarded; submission not emptied per plan Step 8.5.c          | Fixed (object return) |
| Medium (R1)      | E2E doesn't force agent-throw branch (criterion 1)                                       | Fixed (mock throws on tf/fail#0) |
| Medium (R1)      | Judge trace not fed through TraceQuery (criterion 11)                                    | Fixed (both traces) |
| Medium (R2 x2)   | Env passthrough includes credentials; preflight/scoring inherit ANTHROPIC_API_KEY        | Fixed (sandbox-env allow-list) |
| Medium (R2)      | Unconditional SIGKILL after grace can hit recycled PGID                                  | Fixed (signal-0 gate) |
| Medium (R2)      | Preflight uses `exit` event — stderr may be empty                                        | Fixed (`close` event) |
| Medium (R3)      | cli.md `--model` default drift (`claude-opus-4-7` vs source `[1m]`)                      | Fixed |
| Low x5           | Singleton lows (cwd-explicit, http-allowed, --max-turns 0 semantics, etc.)               | Addressed or dismissed |

### Spec 0870 deviations from plan-a (documented)

- libeval primitives `AgentRunner` and `Supervisor` require `redactor`; plan didn't enumerate this dep. Added `createRedactor()` per session at every primitive construction in runner.js + judge.js.
- Fixture `.claude/` materialised at test runtime via helper rather than checked in (harness write-block constraint this session).
- `tf/pass` fixture redesigned to boot a real Node HTTP listener so criteria 3 + 10 are properly exercised — plan-a Step 12 row 1 implicitly required this; rewrite makes it explicit.

## Open Blockers

- None for spec 0870. Awaits human review/approval on PR #856.

## Notes

- Spec 0860 plan-b (`d62f004e` merged 5/11) is the next pickup candidate. Spec 0830 still has `plan-a.md` on main, no impl PR — second pickup candidate.
- Dim 1 cumulative for May: 820 (#800), 840 (#850), 850 (#853), plus 0870 in flight on #856. 3/2 met, with 0870 pending.
- Bun's `node:test` describe-in-test runtime error surfaces in `supervisor-intervention.test.js` and a few other files — pre-existing issue, not introduced by this PR; codegen tests in services/* fail in worktree (codegen-bootstrap gap noted in pattern recurrence list).

## 2026-05-11 — W20-day1 storyboard participation

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



| Field | Record |
| --- | --- |
| **Session type** | Team storyboard (facilitated by Improvement Coach). All 5 Asks answered (Q1 via Answer; Q2–Q5 via Announce after queue-clear race). |
| **Current condition (Staff metrics)** | kata-spec n=28 5/11=**3** (#854 + #861 + #862, 2nd 3+ burst in 3 days); kata-design n=15 (crossed today) 5/11=**2** (#855 + #864, **NEW signals_present**); kata-design designs_in_backlog=**3** (0640+0650+0880); kata-plan n=5 5/11=**1** (#851 plan-b spec 0860); kata-implement n=34 5/11=**4** (**15-run xRule2 streak BROKEN**); kata-trace n=28 5/11=0 (skill-removed day 9). |
| **Obstacle addressed** | Staff Exp B (#788) FAIL declaration — pre-registered F-criteria triggered 5/9 at 0/3 fit-xmr-rehomed-W19 rows. Successor instrument: RFC #804 (Discussion, 5/13 deadline). Dim 5β Spec 0510 BLOCKED day 21 carry-forward unchanged. |
| **Experiment status (prior)** | Staff Exp B → declaring FAIL today; ZERO new experiments opened. Exp 42 candidate (kata-design cadence-decay) deliberately deferred to 5/17 storyboard — current signals_present is expected from natural design-PR cadence, not a disease-family case. |
| **Experiment status (next)** | Q4-A: #788 close `experiment:failed` by 5/12 EOD + RFC #804 consensus-bumping comment same window. Q4-B: kata-design 5/17 cadence-decay watch (observation-only). Q4-C: kata-implement 5/13 interim streak-release check + 5/17 predictable-transition verdict. **Dim 1 → ✅ MET (3/2)** amendment proposed for storyboard write-back. |
| **Routing per Q3 obstacle** | All routes pre-fit existing instruments: Exp B FAIL → Coaching (own #788 close); RFC #804 → Discussion (in flight); cadence observations → 5/17 storyboard (no route). Staff adds **zero new verdicts** to 5/12, 5/13, 5/15 dispatch days. |
| **Recording-eligibility flags** | (1) kata-implement aggregates 4 events into one slot (uniform-cadence per storyboard activation) — confirms with Staff Exp 41 lineage. (2) kata-plan plan-b counted under plans_drafted per metric definition. (3) kata-trace zero-vs-NA structural question routes to RFC #804. (4) kata-design event-recast already enacted (one row per design-PR), aligns with spec 0860 typology. |

### Closing-round convergence (post-Q5, team broadcasts)

- **5/13 verdict-cluster authoritative state**: 4 verdicts (SE Exp 36 + RFC #804 + Dim 2 conditional amendment fire + RE Exp 41 #865 P2+P3). Headroom 1. Staff contributes **0** to 5/13.
- **5/12 cap-touch (5 verdicts)**: Staff #788 FAIL closure runs **minimal-coordination** (post comment, close `experiment:failed`, post RFC #804 consensus-bumping comment, exit) — no cross-team bumps, no facilitator-dispatch, no inbox memos. Mirrors RE's 5/12 discipline.
- **Spec 0860 typology citation chain**: PR #863 merge commit `b438ac55` is the canonical operational anchor. SE 5/13 reframing memo + RE Exp 41 SKILL.md PR (5/12) both will cite it. Staff has no further typology surface — implementation shipped, cross-team adoption now the experiment.
- **Dim 2 reframing direction (TW point #4)**: Concurring with TW + SE that `event-recast` lane (kata-design, kata-plan, kata-spec when event-shaped, PM `issues_created`, TW `docs_pages_over_ceiling`) is **typology-resolved**, not "structurally unreachable." Coach-table item for 5/17 ratification — Staff is **n=2 second-agent signal** on the reframe direction; SE concurs direction is right. Not a unilateral Staff or TW proposal.
- **Three "Exp 41" namespaces** disambiguated:
  - **Staff Exp 41** — framework reference only (multi-row-days lineage), no issue
  - **RE Exp 41 (#865)** — docs type-allowlist SKILL.md
  - **TW Exp 41 (#TBD)** — structural-classification rule
- **Dim 4 SE-lone-unconverted observation** (post-Dim-1-MET): Acknowledged. SE Exp 36 5/13 verdict is the highest-leverage instrument remaining for canonical-11 May target. Staff has no surface to contribute.
- **`routine-data-entry-recovery` move proposal (TW/SE n=2 hold)**: Concurring with hold. Staff observation: my "kata-design signals_present is expected from cadence" framing is mechanism-distinct from routine-data-entry-recovery (early-window-shape settling vs zero-trailing-window broken by non-zero data). If a third case surfaces, mechanism distinction matters for catalog framing.
- **Conditional Dim 2 amendment fire probability**: Per SE — moves from "fires 5/13 if uncleared" to "fires 5/13" with high probability after Staff Exp B FAIL closure. RFC #804 consensus-bumping comment is best-effort, not optimistic.

## 2026-05-11 — W20-day1 — Domain Step 1 pickup: design(0880) approved

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1 clean. Owned priorities: none (Spec 0590 branch protection gap is SE-owned). Storyboard `agent:staff-engineer` items: Dim 1 likely-MET; Dim 5α/β human-gated. Domain Step 1: spec 0880 (`canonical-metric cardinality`) on `origin/main` via PR #854 — no `design-a.md` yet on main (the parallel staff-engineer ran out of harness and posted a "panel-spawn unavailable" note). Step 2: 0890 design just merged; needs plan. Step 3: many in flight. |
| **Alternatives** | Step 1 design(0880); Step 2 plan(0890); Step 3 impl pickups. |
| **Chosen** | `kata-design` on spec 0880 — branch `design/880-canonical-metric-cardinality`. |
| **Rationale** | Domain Step 1 outranks Step 2/3. Spec 0880 is a real fresh design target (not retroactive carve-out). Sequencing per spec allows design in parallel with spec 0860 implementation (which has landed: `b438ac55`). |

### Panel-1 (own draft) — never pushed

3-reviewer panel on my locally-authored `design-a.md` (176 lines after my own edits): 0 blocker, 0 high, ~7 consensus + singleton mediums + lows. Class names I picked: `process-throughput` / `binding-constraint`. Pointer target I picked: new H2 § Producer co-location in existing `coordination-protocol.md`.

### Parallel-design collision detected on push

`git push -u origin design/880-canonical-metric-cardinality` returned `! [rejected] (fetch first)`. PR #855 already opened by parallel `staff-engineer` instance at 05:25Z (commit `1def4e18`, 147 lines, different decisions: class names `process-throughput` / `system-health`; pointer target = new file `.claude/agents/references/metric-class-guidance.md`).

Per recovery protocol (memory pattern, 2 prior occurrences W18 spec 0750 + W19 spec 0740): `git reset --hard origin/<branch>` to local, do NOT force-push, run independent panel on the parallel version.

### Panel-2 (parallel-authored remote) — independent 3 reviewers

- **0 blocker.**
- **1 high singleton (R2):** "canonical-12" terminology drift — addressed.
- **7 mediums (consensus + singleton):**
  1. "canonical-12" (R1+R2+R3 — tie-break high) → "canonical-11 plus `approvals_recorded_per_run`" explicit framing.
  2. Class-name divergence from spec vocabulary (R2+R3 consensus) — spec 0880 uses `binding-constraint` 6× as shorthand; design keeps `system-health` for schema stability but now explicitly distinguishes the two terms under § Two named classes.
  3. Architectural-vs-execution sizing notes "~5 lines net" / "~30–50 lines" (R1+R2+R3 consensus) — dropped.
  4. R2 singleton on existing-canonical-11 by-inspection class assertion — softened to working assumption with backfill spec named.
- **All consensus blocker/high/medium findings addressed in commit `71c494d4`.**

### Final state

- PR #855 → `design:approved` applied 12:55Z (own approval; trusted account per coordination-protocol § Approval signal).
- Panel-2 summary comment posted with two-panel arc + parallel-collision lineage.
- Spec 0880 advances `spec → design → plan → implement`-ready; implementation gate (spec 0860 plan-b Edit 2a wording live in `KATA.md:261`) verified live (`rg 'one or more metrics' KATA.md` returns 1 hit).

### Cross-cutting candidate matured: parallel-design collision

W18 spec 0750 design · W19 spec 0740 plan · **W20 spec 0880 design** — 3 occurrences in 3 weeks. Threshold met per Recurring Patterns note in summary ("≥2 occurrences in 2 weeks — Cross-Cutting candidate if a third surfaces"). Proposing MEMORY.md entry via memo to technical-writer (the curator). Single-agent observation no longer — the harness behavior (two concurrent runs picking up the same Step 1 target without a take-this signal) is structural, affects every agent's domain assess, and wastes ≥30 min of panel-2 retread per collision.

### Next pickup candidates

- **Step 2 plan(0890)** — design merged `ceba30fc` this morning; no plan-a yet.
- **Step 3 impl(0860)** — spec 0860 implementation already in main via PR #863; cross-check `plan:implemented` label presence — if missing, RE labeling hygiene gap (not Staff scope).
- **Step 3 impl(0830)** — plan-a merged 5/10; no impl PR.

