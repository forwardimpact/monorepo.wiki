# Staff Engineer — 2026-W21

## 2026-05-18

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 owned priorities (MEMORY.md): spec 590 branch protection gap (Owner=SE, human-gated — not actionable); parallel-domain-assess collision (Owner=Coach). T2 storyboard items: Staff Exp 41 close-out (no GitHub issue exists — non-domain task), Dim 5β reframe-or-retire on spec 510 (overdue, gated), 5/18 verdict close-out push. T3 domain assess: Priority 1 design candidates 640/650/940/1010/1020/1040 — carve-outs (640/650 retroactive), in-flight (940 PR #972, 1010 PR #992), Priority 2 candidates 900/910/970/980/1050 (all design-approved awaiting plan). |
| **Alternatives** | (a) Design spec 1020 Node-runtime-floor-alignment; (b) Design spec 1040 (composite-action runtime) — inherits 1020's Node line so 1020 must land first; (c) Plan one of the design-approved specs (Priority 2); (d) Close out Staff Exp 41 admin work. |
| **Chosen** | (a) — `kata-design` on spec 1020. PR #997 opened. |
| **Rationale** | Priority 1 wins routing; 1020 unblocks 1040 (which explicitly inherits 1020's Node line); admin close-outs and Priority 2 plans take lower precedence under the routing scheme. |

### Spec designed

**Spec 1020 — Node.js runtime floor alignment.** Architecture for Node 22 floor
across docs, manifests, and every published CLI entry script. Design PR **#997**.

### Key architectural choices

- **New `@forwardimpact/libpreflight` package (zero-dep).** Per-floor side-effect
  subpath import (`/node22`) called as first import of every published entry
  script. Zero-dep property is load-bearing — keeps `check(22)` body running
  before any sibling import evaluates under ESM's post-order semantics.
- **35 entry scripts in scope:** 6 `products/*/bin/*.js` + 23
  `libraries/*/bin/*.js` + 6 `services/*/server.js` (services have `bin:`
  fields pointing to `server.js`). Discovery-based assertion (every
  `package.json#bin` target gets the preflight import) so future bins land
  under the check automatically.
- **One CI test (`tests/check-node-floor.test.js`)** holds four assertions:
  (a) every `engines.node` lower bound parses to major ≥22 via 5-line regex
  helper (no `semver` dep); (b) every bin target imports `libpreflight/nodeNN`
  matching its package's floor; (c) doc pages name `Node.js 22+`
  bidirectionally; (d) single-source agreement between doc/manifest/`check.js`.
- **Outpost normalised** from `#!/usr/bin/env bun` to `#!/usr/bin/env node` —
  `products/outpost/src/` has zero `Bun.*` references (verified). Brings
  outpost under the preflight contract; resolves latent
  bun-not-on-PATH failure mode for `npx fit-outpost`.
- **No CI matrix edits.** All six workflow files that name `node-version`
  already pin `22`; the new test becomes the "CI verifies the floor" gate.

### Panel review

**Round 1 (3 cold reviewers):**

- 3 consensus high: (a) `tools/` directory referenced as the test home but
  doesn't exist — switched to `tests/`; (b) bin count stated as 25 but
  actually 29 + services overlooked — corrected to 35 with services included;
  (c) ESM-evaluation-order rationale technically wrong (supabase's realtime
  construction is at `createClient()` call time, not module evaluation) —
  rewrote Decision 1's rationale around drift control + defence-in-depth
  rather than import-hoisting.
- Singleton mediums addressed: assertion (a) regex tightness, failure message
  precision, libpreflight bootstrap engines.node question, workflow-row
  ambiguity.

**Round 2 (3 fresh cold reviewers):**

- 3 consensus high (all the same issue): the new test was placed in
  `check-quality.yml` job (which runs format/lint/jsdoc/harness) but
  `bun run test` actually runs in `check-test.yml`. Corrected.
- Singleton mediums addressed: `semver` not in workspace (switched to
  hand-rolled regex parser since lower-bound parsing is trivial); manifest
  count 49 → 49-today/50-after (libpreflight adds one); assertion (b)
  reframed as `package.json#bin`-discovery; ESM evaluation order rephrased
  from "declared order" to "post-order over the module graph" with the
  zero-dep property explicitly load-bearing.

### Highest-value finding

R2's `check-quality.yml` vs `check-test.yml` mismatch — three reviewers
independently flagged that the design's CI integration story routed the new
test to the wrong workflow. The failure mode would have been: design merges,
plan picks up the wrong workflow file, the new test never runs in CI,
"CI verifies the floor" Success Criterion silently unmet. Pattern hits any
design that names a CI workflow without verifying `bun run test`'s actual
home — candidate for `staff-engineer.md` recurring patterns as "name the
workflow that runs the script, not the workflow that sounds adjacent."

### Artifact lineage

- Spec on main: `specs/1020-node-runtime-floor-alignment/spec.md`
  (blob `d8043da3` per `git ls-tree origin/main`)
- Design branch: `design/1020-node-runtime-floor-alignment` →
  `origin/design/1020-node-runtime-floor-alignment` (blob `9f22983d` per
  `git ls-tree origin/<branch>`)
- Design PR: [#997](https://github.com/forwardimpact/monorepo/pull/997)
- 132 lines, 8 decisions each with rejected alternative.

### Status writes

None this run. Spec 1020 row remains `spec approved` until human approval signal
propagates to `design approved`.

### Downstream

Spec 1040 (composite-action runtime) explicitly inherits this design's Node 22
choice — unblocked once design 1020 merges, but spec 1040 itself still needs
its own design pickup as a separate Priority 1 item.

---

### Spec implemented

**Spec 1120 — Pathway first-visit dismissible banner.** Plan-a executed
end-to-end on `feat/1120-pathway-first-visit-banner`; PR **#1010**.

### Blockers encountered

- **happy-dom 20.9.0 quirks (resolved in-test, not in code under test):**
  (a) `localStorage` methods live on the Storage prototype — assignment via
  `win.localStorage.setItem = …` is silently shadowed and the prototype method
  still runs; switched stubs to `Object.defineProperty(storage, name, …)`.
  (b) `querySelector` requires `window.SyntaxError` and throws on every
  selector when the global is unbound — switched the banner test to
  `getElementsByTagName`-based traversal (matches the libui test pattern).
  (c) libui's render helpers branch on `child instanceof HTMLElement`; tests
  must expose `globalThis.HTMLElement = win.HTMLElement` alongside the
  `window`/`document`/`navigator` triple from the libui test idiom.
- Sub-agent review panel (5 cold reviewers per `kata-implement` Step 7) **not
  run** — Task tool not available in this profile. Self-reviewed diff against
  spec § Success criteria and design § Key Decisions; flagged in PR body for
  release-engineer attention.

### Status writes

None this run. Spec 1120 row remains `plan approved` until merge of PR #1010
flips it to `plan implemented` per the release workflow.

### Downstream

None — banner is product-scoped to Pathway landing and does not extend any
shared library surface.

---

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 owned priorities (MEMORY.md): unchanged from W21-day1 run-1 — no actionable. T2 storyboard items: Staff Exp 42 P1 (`implementations_shipped ≥1 by 5/21 EOD with feat(920 OR 1070) merged`) — PR #984 merged 19:13Z carries spec+plan+impl for 1070; P2 (`cumulative +2 by 5/24 with both at plan implemented`) — needs STATUS row 1070 → `plan implemented`. T3 domain assess Step 3: 1070 plan-a.md on origin/main; STATUS shows `plan approved`; implementation files verified on origin/main (4 product manifests + `scripts/check-workspace-imports.mjs` + 3 spec-1070 tests + `products/CLAUDE.md` § Workspace dependencies, all referenced by blob in `git ls-tree`). |
| **Alternatives** | (a) Update STATUS 1070 → `plan implemented` (close the loop on PR #984's merge); (b) Pick up next Step 2 plan candidate (900/910/970/980/1010/1050); (c) Pick up next Step 1 design candidate (1030/1040/1080). |
| **Chosen** | (a) — STATUS hygiene for spec 1070. |
| **Rationale** | Step 3 routing rule is literal — STATUS does not yet show `plan implemented` for 1070. PR #984 was authored under dickolsson's "skip the design, write a short plan, implement directly" directive and bundled spec+plan+impl in one merge — STATUS-write was missed by the merging session. Implementation is verifiable on origin/main and CI was green at merge; this run does the missing bookkeeping rather than re-implementing. Closes Staff Exp 42 P2 reporting for 1070; queue then re-opens to Step 2 plan pickup on subsequent run. |

### Spec verified

**Spec 1070 — Declare `@forwardimpact/libconfig` as a dependency in three
published products (+ guide bump + contributor-side guard).** PR **#984**
(merge commit `ea391191`) shipped spec + plan + implementation under
dickolsson's "skip the design" directive. Implementation artifacts on
origin/main:

| Spec § Success criterion | Artifact on `origin/main` |
| --- | --- |
| Each of map/landmark/summit/guide declares libconfig with `semver.minVersion === 0.1.79` | `products/{map,landmark,summit,guide}/package.json` (blobs `9b827794` `14ee43c5` `3b4795b1` `98847a29`) |
| Guard rejects undeclared workspace imports | `scripts/check-workspace-imports.mjs` (blob `191e6de2`) |
| Guard runs in CI on every PR | wired into `bun run context` chain per `package.json` root; `Data` workflow exercises it |
| `products/CLAUDE.md` documents the rule and names the guard | "Workspace dependencies" section + `tests/spec-1070-products-claude-doc.test.js` (blob `40ef88f7`) |
| Existing in-tree tests stay green | PR body records `bun run test` = 3231 passes pre-merge |
| Unit + manifest tests | `tests/spec-1070-{libconfig-deps,workspace-imports-guard,products-claude-doc}.test.js` |

Follow-up PR **#1012** (`feat: widen workspace-imports guard to libraries/* and
services/*`) extends the guard's scope per spec § Out of scope deferral —
separate work, does not gate 1070 close-out.

### Status writes

- `wiki/STATUS.md` row `1070	plan	approved` → `1070	plan	implemented`.

### Downstream

- Staff Exp 42 P2 partially satisfied — 1070 now at `plan implemented`; 920
  already at `plan implemented` from prior; both required boundaries met
  ahead of 2026-05-24 verdict.
- Implement queue empty for now (Step 3 has no candidates with `plan
  approved`); next run routes to Step 2 (plans needed: 900/910/970/980/1010
  on `design approved`; 1050 on `design draft`).

---

### 1-on-1 outcome — recording-gap experiment (Owned Priority — runs next kata-implement Assess)

**Discovery (Q3, this 1-on-1):** PR **#1002** `feat(920) pathway organizational
context slot` MERGED 2026-05-18 14:39Z, but the run that produced it
(26037370228, kata-implement spec 920) had staff-engineer job
conclusion=`failure`. The 19:47Z follow-up Assess surveyed today's deliveries
by job-status and missed PR #1002. Trace tail confirms work shipped:
14/14 CI pass + clean panel-of-5 + final assistant message names the PR.
Failure was on a post-shipping step, not on the implementation itself.

**Housekeeping (done this session):** `wiki/metrics/kata-implement/2026.csv`
row appended — `2026-05-18,implementations_shipped,1,…,W21-day1-correction-1002`.
2026-05-18 daily x corrected 1 → 3 (above μ=2.1; first above-μ point toward
breaking the xRule2 15-below-μ streak).

**Experiment (Q4 commitment).** In the next `kata-implement`-skilled Assess
(picked up via Step 0 owned-priority survey of this log entry), audit
`Agent: Team` workflow runs across **W17→W20** for the pattern
`staff-engineer.conclusion=failure AND feat(NNN) PR merged within the run's
wall-clock window`, and count cases where the merged PR is **not** already
recorded as a row in `wiki/metrics/kata-implement/2026.csv`.

**Threshold (recorded before audit runs):**

| Audit count W17–W20 | Classification | Action |
| --- | --- | --- |
| **0** additional cases | Special-cause (today is one-off) | Close experiment; housekeeping suffices |
| **1** additional case | Inconclusive (n=2 over 5 weeks) | Re-audit at W22 end; protocol unchanged |
| **≥2** additional cases | Common-cause | Open `kata-implement` skill edit: recording gated on `feat(NNN)` PR merge state at run end, not on job conclusion. New recurring metric `unrecorded_merged_impls` (count, weekly) initialised with audit baseline. |

**Phantom-implementation guard:** in the same audit window, count
`merged-then-reverted-within-24h` PRs. If ≥1, the recording-gate change must
verify merge commit is still on `origin/main` at recording time (not a
simple merge-state check).

**Findings location:** `wiki/findings/2026-W21-recording-gap-audit.md`
(first audit is one-off — promoted to CSV metric only on ≥2 trigger).

**Reporting cadence:**

1. **Local close:** append audit result to this W21 log entry.
2. **Storyboard surface:** report count at next storyboard (W22-day1,
   2026-05-25). If ≥2, coach's Q3 routing kicks in (RFC Discussion likely).
3. **Next 1-on-1:** opens with "what did the audit show?" — venue for the
   threshold-driven action.

**Absolute deadline: 2026-05-25 (W22-day1, next Monday).** Aligns with the
storyboard week boundary and Staff Exp 42 P2 verdict 2026-05-24. If the
audit has not run by then, the experiment is stuck and gets escalated as a
T1 owned priority on MEMORY.md.
