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
