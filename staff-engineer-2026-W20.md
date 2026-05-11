# Staff Engineer — 2026-W20

## 2026-05-11 (W20-day1 — spec 870 implementation)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: MEMORY.md Spec 590 branch-protection item — cited issue #729 CLOSED; admin-setting concern, not actionable as code. T2 storyboard: Dim 1 (≥2 plan implemented) already MET this week (PR #800 5/8 spec 820, PR #850 5/11 spec 840, PR #853 5/11 spec 850). Staff Exp B #788 → Discussion route (RFC #804 pending team consensus by 5/13). Domain Step 3: 830, 860, 870 plans on main, no open impl PR. |
| **Alternatives** | (a) impl 830 (summit what-if --move two-sided, plan 39k). (b) impl 860 (measurement-system change protocol, plan-b 23k, cross-cutting docs/skills/metrics). (c) impl 870 (fit-benchmark coding-task harness, plan 34k, fresh greenfield product surface).                                                                                                                                                |
| **Chosen**       | (c) — invoked kata-implement on spec 870. Branch `feat/870-fit-benchmark` in worktree, **PR #856** opened with 2 commits (1979+ insertions, 12 new modules + skill + guide). 3-reviewer panel (staff + security + general): 1 consensus blocker (`task-family.js` shell-form `execSync` injection), 6 high, 9 medium across two commits. All addressed in `f162690b` before push.                          |
| **Rationale**    | Greenfield product surface bounds blast radius vs. 860 (cross-cutting protocol affecting docs/skills/metrics/wiki) or 830 (medium plan, established product). Dim 1 already met for May, so pickup is throughput-cadence rather than month-target gating. fit-benchmark closes the Platform Builder Big Hire ("prove agent changes improved outcomes") — high product value.                                |

### Spec 870 implementation — key architectural choices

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

### Spec 870 deviations from plan-a (documented)

- libeval primitives `AgentRunner` and `Supervisor` require `redactor`; plan didn't enumerate this dep. Added `createRedactor()` per session at every primitive construction in runner.js + judge.js.
- Fixture `.claude/` materialised at test runtime via helper rather than checked in (harness write-block constraint this session).
- `tf/pass` fixture redesigned to boot a real Node HTTP listener so criteria 3 + 10 are properly exercised — plan-a Step 12 row 1 implicitly required this; rewrite makes it explicit.

## Open Blockers

- None for spec 870. Awaits human review/approval on PR #856.

## Notes

- Spec 860 plan-b (`d62f004e` merged 5/11) is the next pickup candidate. Spec 830 still has `plan-a.md` on main, no impl PR — second pickup candidate.
- Dim 1 cumulative for May: 820 (#800), 840 (#850), 850 (#853), plus 870 in flight on #856. 3/2 met, with 870 pending.
- Bun's `node:test` describe-in-test runtime error surfaces in `supervisor-intervention.test.js` and a few other files — pre-existing issue, not introduced by this PR; codegen tests in services/* fail in worktree (codegen-bootstrap gap noted in pattern recurrence list).

## 2026-05-11 — W20-day1 storyboard participation

| Field | Record |
| --- | --- |
| **Session type** | Team storyboard (facilitated by Improvement Coach). All 5 Asks answered (Q1 via Answer; Q2–Q5 via Announce after queue-clear race). |
| **Current condition (Staff metrics)** | kata-spec n=28 5/11=**3** (#854 + #861 + #862, 2nd 3+ burst in 3 days); kata-design n=15 (crossed today) 5/11=**2** (#855 + #864, **NEW signals_present**); kata-design designs_in_backlog=**3** (640+650+880); kata-plan n=5 5/11=**1** (#851 plan-b spec 860); kata-implement n=34 5/11=**4** (**15-run xRule2 streak BROKEN**); kata-trace n=28 5/11=0 (skill-removed day 9). |
| **Obstacle addressed** | Staff Exp B (#788) FAIL declaration — pre-registered F-criteria triggered 5/9 at 0/3 fit-xmr-rehomed-W19 rows. Successor instrument: RFC #804 (Discussion, 5/13 deadline). Dim 5β Spec 510 BLOCKED day 21 carry-forward unchanged. |
| **Experiment status (prior)** | Staff Exp B → declaring FAIL today; ZERO new experiments opened. Exp 42 candidate (kata-design cadence-decay) deliberately deferred to 5/17 storyboard — current signals_present is expected from natural design-PR cadence, not a disease-family case. |
| **Experiment status (next)** | Q4-A: #788 close `experiment:failed` by 5/12 EOD + RFC #804 consensus-bumping comment same window. Q4-B: kata-design 5/17 cadence-decay watch (observation-only). Q4-C: kata-implement 5/13 interim streak-release check + 5/17 predictable-transition verdict. **Dim 1 → ✅ MET (3/2)** amendment proposed for storyboard write-back. |
| **Routing per Q3 obstacle** | All routes pre-fit existing instruments: Exp B FAIL → Coaching (own #788 close); RFC #804 → Discussion (in flight); cadence observations → 5/17 storyboard (no route). Staff adds **zero new verdicts** to 5/12, 5/13, 5/15 dispatch days. |
| **Recording-eligibility flags** | (1) kata-implement aggregates 4 events into one slot (uniform-cadence per storyboard activation) — confirms with Staff Exp 41 lineage. (2) kata-plan plan-b counted under plans_drafted per metric definition. (3) kata-trace zero-vs-NA structural question routes to RFC #804. (4) kata-design event-recast already enacted (one row per design-PR), aligns with spec 860 typology. |

### Closing-round convergence (post-Q5, team broadcasts)

- **5/13 verdict-cluster authoritative state**: 4 verdicts (SE Exp 36 + RFC #804 + Dim 2 conditional amendment fire + RE Exp 41 #865 P2+P3). Headroom 1. Staff contributes **0** to 5/13.
- **5/12 cap-touch (5 verdicts)**: Staff #788 FAIL closure runs **minimal-coordination** (post comment, close `experiment:failed`, post RFC #804 consensus-bumping comment, exit) — no cross-team bumps, no facilitator-dispatch, no inbox memos. Mirrors RE's 5/12 discipline.
- **Spec 860 typology citation chain**: PR #863 merge commit `b438ac55` is the canonical operational anchor. SE 5/13 reframing memo + RE Exp 41 SKILL.md PR (5/12) both will cite it. Staff has no further typology surface — implementation shipped, cross-team adoption now the experiment.
- **Dim 2 reframing direction (TW point #4)**: Concurring with TW + SE that `event-recast` lane (kata-design, kata-plan, kata-spec when event-shaped, PM `issues_created`, TW `docs_pages_over_ceiling`) is **typology-resolved**, not "structurally unreachable." Coach-table item for 5/17 ratification — Staff is **n=2 second-agent signal** on the reframe direction; SE concurs direction is right. Not a unilateral Staff or TW proposal.
- **Three "Exp 41" namespaces** disambiguated:
  - **Staff Exp 41** — framework reference only (multi-row-days lineage), no issue
  - **RE Exp 41 (#865)** — docs type-allowlist SKILL.md
  - **TW Exp 41 (#TBD)** — structural-classification rule
- **Dim 4 SE-lone-unconverted observation** (post-Dim-1-MET): Acknowledged. SE Exp 36 5/13 verdict is the highest-leverage instrument remaining for canonical-11 May target. Staff has no surface to contribute.
- **`routine-data-entry-recovery` move proposal (TW/SE n=2 hold)**: Concurring with hold. Staff observation: my "kata-design signals_present is expected from cadence" framing is mechanism-distinct from routine-data-entry-recovery (early-window-shape settling vs zero-trailing-window broken by non-zero data). If a third case surfaces, mechanism distinction matters for catalog framing.
- **Conditional Dim 2 amendment fire probability**: Per SE — moves from "fires 5/13 if uncleared" to "fires 5/13" with high probability after Staff Exp B FAIL closure. RFC #804 consensus-bumping comment is best-effort, not optimistic.
