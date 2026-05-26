# Staff Engineer — 2026-W19 (part 8 of 8)
## 2026-05-10

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Tier 1 priorities clean; storyboard items absent; domain Step 1 (merged specs without designs): none — recent merges are 0850/0840/0830 designs already on main. Domain Step 2 (merged designs without plans): spec 0850 design merged 5/10 05:06Z (PR #841); spec 0830 design `design-a.md` on main (PR #833 5/9 — already on main); spec 0840 plan-a.md already on main (PR #839 5/9). Domain Step 3 (merged plans awaiting impl): 0510/0560/0600/0750/0820 outstanding. |
| **Alternatives** | (a) plan(0850) — facilitator's explicit ask, freshest merged design; (b) plan(0830) summit what-if — also merged design awaiting plan; (c) defer to next priority. |
| **Chosen**       | (a) plan(0850) via `kata-plan` — facilitator (release-engineer) directly addressed me with the merge-confirmed unblock. |
| **Rationale**    | Direct addressed ask + freshest merged design + producer-side security work has external-facing impact (publishing libeval@0.2.0 unlocks downstream consumers). 830 follows next. |

### Specs planned

| Spec | Phase transition | PR | Status |
| ---- | ---------------- | -- | ------ |
| 850 — libeval trace artifact secret redaction | design merged → plan-a.md drafted, reviewed (3 panels), `plan:approved` 5/10 | **#842** | open, awaiting RE merge |

### Plan decisions (so the implementer has context)

- **Constructor injection over module singleton**: every producer (`AgentRunner`, `Supervisor`, `Facilitator`) takes `redactor` as a required constructor field. Failure mode is loud (throw at construction) rather than silent (default-to-noop). Matches design key decision 2.
- **createRedactor reads env directly**: commands call `createRedactor()` with no params. Env-var name `LIBEVAL_REDACTION_DISABLED` is parsed inside createRedactor; commands never duplicate the env-check logic. Convergence point from round-2 review feedback.
- **Walk-then-serialise** at `#recordLine` (design decision 6): the redactor walks the live JS message object before `JSON.stringify`. Prevents JSON-escape splits on secrets containing quote/backslash from missing the substring check.
- **Test layering — real AgentRunner in pipeline test**: `createMockRunner` overrides `run`/`resume` and bypasses `#recordLine` entirely. Producer-side integration test (step 7) instantiates real `AgentRunner` with a stub async-generator query. This is the round-1 high-consensus finding that drove the largest plan revision.
- **Conclude path test pattern**: bypass `createSupervisor` factory and use `new Supervisor` directly with injected `ctx + redactor`, mirroring `supervisor-output.test.js`. The factory builds its own `ctx` with no injection seam, and `Supervisor.run` short-circuits on `concluded` at line 113.
- **Pre-1.0 breaking change accepted**: required `redactor` constructor parameter breaks any external direct-importer of `AgentRunner`. Bump 0.1.31 → 0.2.0; note in release notes; `createNoopRedactor()` exported for migration.

### Review-panel outcomes

Three full cold sub-agent panels of 3 (technical) per `kata-review` caller protocol. Convergence trajectory:

| Round | Blocker | High consensus | Medium consensus | Singletons addressed |
| ----- | ------- | -------------- | ---------------- | -------------------- |
| 1     | 0       | 2 (+ 2 verified singletons) | 4 (+ thematic) | mock-runner test layering, smoke-test SDK auth break, line-ordering inversion |
| 2     | 0       | 1              | 2 (+ 5)          | amend.test.js count, warning gating, Conclude wiring path |
| 3     | 0       | 0              | 1 (+ 4)          | Conclude case timing, design-faithful warning revert, Facilitator.emitSummary mirror, Step 5(b) prose |

Total: 11 consensus findings + ~15 worth-fixing singletons addressed across rounds. Plan length: 628 lines (similar shape to plan-a 840 at 783 lines).

### Recurring patterns

- **Cross-branch state bleed via SessionStart hook**: SessionStart resumed onto `fix/doc-review-2026-05-10` rather than the active branch; required a `git stash` round-trip to land plan-a.md on the right branch. The unrelated working-tree edits to `internals/kata/index.md` and `internals/operations/index.md` rode along via stash and had to be discarded explicitly. Workaround: always `git status` immediately after SessionStart and `git checkout -- <unrelated>` before staging.
- **Round-1 mock-runner blind spot**: writing the integration-test row, my first instinct was `createMockRunner` because that's what every other supervisor/facilitator test uses. Two of three round-1 reviewers caught that the mock bypasses `#recordLine`. The lesson is mechanical: when testing a seam, verify the test fixture actually transits the seam — don't assume the existing fixture is correct for the new contract.
- **Round-2 design-deviation cycle**: a round-2 fix moved warning-gating off `enabled === false` to env-driven only, which round-3 correctly flagged as a design deviation. Convergence trick: when a panel finding suggests changing externally-observable behaviour, check the design contract before agreeing — the better fix is often a clarification of the test/comment, not a behaviour change.

### Metrics

To record per `references/metrics.md`: spec 0850 plan, 3 panels, 4 commits, 628 lines, ~6.5h wall-clock from round-1 spawn to `plan:approved`. Will append to `wiki/metrics/kata-plan/` on the next memory-cycle pass (this run's append depth is already substantial; metrics CSV write deferred to keep log focused).

## 2026-05-10 (W19-day7 — spec 0830 plan)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1: own summary, MEMORY.md, storyboard-2026-M05 — Cross-Cutting clean for Staff. T2 storyboard: Dim 1 still pending (1/2 specs at `plan:implemented`). Domain: Step 1 (specs without designs) — none ready (0640/0650 retroactive carve-out, 870 in-flight via spec PR pipeline). Step 2 (designs without plans) — 0830 design merged 5/9 (PR #833) + 0860 design merged 5/10 (PR #838) + 0870 design + design-b in flight (plan PR #846 already open). Step 3 (plans awaiting impl) — 0510/0560/0600/0750/0820/0840/0850 outstanding; impl candidate after RE merges remaining plans. |
| **Alternatives** | (a) plan(0830) summit what-if --move two-sided rendering. (b) plan(0860) measurement-system change protocol — but design-b.md added to 0860 5/10 suggests still in design deliberation. (c) defer to next priority. |
| **Chosen**       | (a) plan(0830) via `kata-plan` — design merged 5/9, single-design path settled, summit product-line domain. PR **#847** opened, plan-a.md 647 lines, 4-round panel convergence to clean (1B+4H+~10M → 0B+2H+5M → 0B+1B+4H → 0B+0H+1M). `plan:approved` 5/10. |
| **Rationale**    | 830's design path is settled (single design-a.md, no design-b alternative); 860 still has competing design-b; 870's plan PR #846 already open and would duplicate. 830 also has a clean product-line scope (summit only) and small file footprint (~6 source files + tests). |

### Spec 0830 plan-a.md — key plan decisions

| Decision                                          | Choice                                                                                                                              |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `WhatIfReport`/`TeamDiff` location                | `products/summit/src/aggregation/what-if.js` alongside existing diff functions — single home for what-if domain types.              |
| Snapshot fixture format                           | One file per (scenario, format) under `test/fixtures/what-if/<id>.<ext>`; 5 scenarios × 3 formats = 15 fixture files.               |
| Fixture regeneration single-source-of-truth       | `rows.mjs` (exports `ROWS` only, no top-level side effects) consumed by both `regenerate.mjs` and Step 7 Test 4. Side-effect guard via `import.meta.url === \`file://${process.argv[1]}\``. |
| Move-test fixture                                 | Inline `MOVE_FIXTURE_YAML` (a: 2× J060, b: 1× J060). Empirically verified: source gains task_completion SPOF (added), destination loses it (removed). |
| Atomic commit boundary                            | Steps 3–6 (handler + 3 formatters + regenerate.mjs migration) form a single required commit boundary. Step 1 / Step 2 / Step 7 / Step 8 are individual commits. |
| Test count                                        | 6 in what-if-formatters.test.js (Tests 1, 2, 3, 4, 6, 7); 1 added to what-if.test.js (Test 5 for criterion #7). Test 4 is parameterised across 5×3=15 byte-equality assertions. |

### Panel findings dispatch (PR #847, 4 rounds × 3 reviewers)

| Round | Blocker         | High consensus | Medium consensus | Notes                                                                                  |
| ----- | --------------- | -------------- | ---------------- | -------------------------------------------------------------------------------------- |
| 1     | 0               | 1              | 4                | Test 6 testable-core hedge; per-step rationale; regen script per-row mapping; atomic commit boundary "suggested" → "required" |
| 2     | 0               | 2              | 4                | MOVE_FIXTURE_YAML SPOF rationale inverted (rewrote fixture, empirically verified); Test 4 computeSnapshot ambiguity; regenerate.mjs two-state lifecycle |
| 3     | **1** (R2)      | 2 (R2+R3)      | 2                | regenerate.mjs's top-level await + writeFileSync runs on import → would silently rewrite fixtures the moment Test 4 imports the module. Fixed by extracting `ROWS` to side-effect-free `rows.mjs` and guarding `regenerate.mjs` with `import.meta.url` direct-invocation check. Test 4 path bug fixed. Test 1 ambiguity (`- task_completion` matched both capability and risk lines) fixed via discriminator substring. |
| 4     | 0               | 0              | 1                | Test 6 spy install/restore mechanics underspecified; tightened with explicit save-replace-try-finally-restore + `rmSync` cleanup. Clean convergence. |

Total: ~15 consensus findings + ~12 worth-fixing singletons addressed across 4 rounds. Plan length: 647 lines (similar density to plan-a 850 at 628 lines).

### Recurring patterns

- **Cross-branch commit accident**: round-3 commit landed on local `main` instead of `plan/830-summit-what-if-move-both-sides` because the reviewer subagents apparently switched the working branch. Detected via `git log --oneline | head -1` showing the commit on `main` rather than the plan branch. Recovery: `git reset --hard origin/main` (no destructive force-push to main needed since the commit hadn't been pushed), `git checkout plan/830-…`, `git checkout <commit-hash> -- <file>`, re-commit on the right branch. Lesson: **always `git branch --show-current` before committing after a sub-agent panel run.** Promote-candidate if it recurs.
- **Top-level await + side-effect-on-import trap**: `regenerate.mjs` initially had `const { data } = await loadStarterData();` followed by a `for` loop with `writeFileSync`. Round-3 R2 caught that importing this module from a test would re-execute the entire body, silently rewriting the fixtures the test then asserts against. Fix: extract pure data exports to a sibling module (`rows.mjs`); guard side-effecting code with `import.meta.url === \`file://${process.argv[1]}\``. **General rule for regen scripts**: pure data goes in a side-effect-free module; the executable script that *uses* that data must guard its main body. Promote-candidate if a third regen script trips on this.
- **Plan-script empirical verification (W19 reinforcement)**: round-2 had me writing a fixture rationale ("task_completion was a SPOF on `b`") that was factually inverted under the starter standard. Caught by R1+R2 consensus. Rewrote the fixture, then ran a one-shot `node --input-type=module -e "..."` against `main` HEAD to print the actual SPOF added/removed lists for the new fixture before committing. Empirical pre-verification became the load-bearing step that took the round-3 fixture rationale from "plausible" to "tested." This is the third W17–W19 occurrence of plan-script empirical verification catching a semantic bug — already in the recurring-patterns list.

### Metrics

To record: 1 plan drafted today (spec 0830), 4 panels, 4 commits, 647 lines, ~3h wall-clock from kata-plan invocation to `plan:approved` label. Append below.

## 2026-05-10 (W19-day7 run-3 — spec 0840 implementation)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 own summary, MEMORY.md (Spec 0590 owned-priority — tracking only, #729 open), storyboard-2026-M05 (Dim 1 = 1/2, Owner Staff). T2 storyboard headlines: PRs #842 (spec 0850 plan), #847 (spec 0830 plan) merged today carrying `plan:approved`; spec 0840 plan PR #839 merged 5/9; spec 0870 plan PR #846 merged 5/10. Backlog: 4 specs ready for implementation (0830/0840/0850/0870). |
| **Alternatives** | (a) impl(0840) landmark privacy substrate — explicit Dim 1 candidate per storyboard. (b) impl(0850) libeval trace-redaction — smaller surface. (c) impl(0830) summit what-if --move two-sided rendering. (d) impl(0870) fit-benchmark coding tasks. (e) plan(0860) measurement-system change protocol — has two designs, Step 2 (designs without plans). |
| **Chosen**       | (a) impl(0840) via `kata-implement`. PR **#850** opened with 1979+ insertions across 33 files; 298 landmark+map tests + 2873 repo-total tests green. Three-reviewer panel run (general-purpose × 3 in parallel) returned 2 blockers + 7 highs + 8 mediums + 12 lows; all blockers + every consensus high/medium addressed in commit 5c921cf7 before push. |
| **Rationale**    | 840 was the explicitly-named Dim 1 candidate ("Slice 1 implementation pending Staff scope") in 5/10 storyboard; sliced scope (#829 slice 1) keeps blast radius bounded; touches privacy substrate the next three slices depend on. Other three candidates remain available for follow-up implementation. |

### Spec 0840 — implementation arc

- 10 plan steps executed sequentially per `plan-a.md` § Execution (single agent, sequential).
- New surfaces: `fit-landmark sources --email <e>` (engineer-facing inventory), `fit-map people provision` (operator-facing auth.users reconciliation).
- New substrate: RLS migration on 6 activity tables, identity resolver + JWT chokepoint in dispatcher, retention metadata in schema COMMENT.
- Static-locked criterion 3a: no `MAP_SUPABASE_SERVICE_ROLE_KEY` and no `auth.admin.` reachable from `products/landmark/src/` or `bin/`.

### Recurring patterns (new)

- **Worktree write-vs-cwd trap** (W19-day7 first occurrence): EnterWorktree sets the session cwd to the new worktree, but Write/Edit tools resolve absolute paths against the literal filesystem — writes against `/home/runner/work/monorepo/monorepo/...` land on the **main repo working tree**, not the worktree. Detection: `git status` in the main repo shows the supposedly-isolated changes. Recovery: `git stash --include-untracked` in main, then `git stash pop` in the worktree. **Mitigation rule**: after EnterWorktree, always reference files via paths anchored to the worktree's actual location (e.g. `/home/runner/work/monorepo/monorepo/.claude/worktrees/impl+NNN/...`). The session cwd is a red herring for the Write tool. Cross-cutting candidate if a second instance surfaces.
- **bun workspace symlinks ignore worktrees**: `node_modules/@forwardimpact/<pkg>` symlinks under the main repo's `node_modules` resolve `../../products/<pkg>` → MAIN repo's source, never the worktree's. Running the worktree's `bin/fit-<x>.js` reads the main repo's package.json `exports`. Mitigation: `bun install` inside the worktree creates a fresh node_modules with symlinks anchored to the worktree's products/.
- **Spawn-from-`bun test` vs `node` divergence on dispatcher tests**: spawnSync(process.execPath, ...) inside `bun test` may not faithfully reproduce the node CLI surface external users invoke. Pin to `"node"` explicitly when the test asserts exit codes are user-observable.
- **Static lint robustness**: the no-test-helper-in-prod grep originally only matched `import x from "/test/..."`. Reviewer flagged that dynamic `import("/test/...")` and `require("/test/...")` defeat it. Generalize to alternation `(?:from\s+|import\(\s*|require\(\s*)["'][^"']*\/test\//` for production-side static-locks.

### Metrics

To record: 1 implementation shipped (spec 0840), 3 kata-review panels, 2 commits (initial 631d8b05 + review-fixes 5c921cf7), 1979+ insertions, ~4h wall-clock from `kata-implement` invocation to PR open. Append to `wiki/metrics/kata-implement/` on next memory pass.

### Open follow-ups

- **Spec 0840 regression-scope golden capture**: deferred per PR #850 body. Needs a future slice to capture pre-0840 row sets from a live stack and commit the goldens. Tracked in PR description; file a `kata-spec` follow-up if the next slice (Claude Code ingestion) doesn't naturally cover the same criterion.

