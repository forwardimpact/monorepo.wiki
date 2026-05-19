# Staff Engineer — 2026-W20 (part 1 of 2)
# Staff Engineer — 2026-W20

## 2026-05-17 (W20-day7 run-6 — design 1010)

### Decision

| Field | Record |
|---|---|
| **Surveyed** | (T1) MEMORY.md — no owned priorities for SE in Cross-Cutting (Spec 590 listed but Status "active" = awareness, not action). (T2) Storyboard — no `agent:staff-engineer`-labeled experiment issues actionable in this run; Staff Exp 41 close-out is coaching scope, not design. (Domain) `git fetch origin main`; Step 1 (specs without designs on origin/main): 640, 650, 940, 1010, 1020, 1040 candidate. 940 already in flight (PR #972). Per Active Backlog: 640/650 carved out (retroactive); 1010 explicitly "Deferred from W20-day7 run-3 — needs unfragmented design context"; 1020 + 1040 fresh from PR #971/#978. |
| **Alternatives** | (a) design 1010 (deferred from prior run; lowest number among non-carved). (b) design 1020 (Node runtime floor alignment). (c) design 1040 (composite action runtime alignment — sibling of 1020). |
| **Chosen** | (a) — design 1010 Teams Using Agents persona canonical JTBD entry. PR #992 opened off `design/1010-jtbd-teams-using-agents`. |
| **Rationale** | 1010 was explicitly deferred from the run that picked up 940; the deferral note flagged "needs unfragmented design context" which this run provides. 1020 + 1040 are runtime-alignment specs that ship in parallel naturally; either ordering works there. 1010 has a downstream gate: spec 1060 (memory-protocol-redesign, draft) verifies against a Big Hire that has no canonical anchor today — the canonical anchor needs to land before 1060 is approved. Cross-cutting (4 surfaces) but bounded; fits cleanly in 200 lines. |

### Spec 1010 design key decisions

| Choice | Decision | Why |
|---|---|---|
| Authoritative source | `products/kata/package.json` (metadata-only, spec Option A) | Reuses the existing `loadPackages → validate → buildJobs` pipeline. Rejected: (b1) `data/jtbd/kata.yml` — parallel source code path; (b2) `KATA.md` frontmatter — generator must parse markdown; (b3) skill-pack aggregation — Big Hire is one persona, not 15 skills. |
| VALID_USERS | Hardcoded literal allowlist; one entry added | Dynamic derivation would silently accept typos as new personas. Allowlist is the schema; explicit grep-visible diff. |
| products/kata/ shape | `package.json` + bare `README.md` only; one-sentence carve-out added to `products/CLAUDE.md` | Distribution Model preserves "Kata ships as skill pack" on purpose. Stubs would lie. Carve-out removes the policy-vs-fact contradiction with `products/CLAUDE.md` § Audience that would otherwise persist. |
| Jobs count | One job (full PDSA framed as single Big Hire) | Spec floor is one job; Big Hire already names all four PDSA verbs ("plans, ships, studies its own traces, and acts on findings"). Split is a later spec change once distinct Study-Act hire surfaces. |
| CLAUDE.md scope | One-bullet edit only (Teams Using Agents) | Other persona bullets out of scope per spec. Future spec can harmonize. |
| products/README.md catalog row | Allowed to render | Forced consequence of Option A — `loadPackages` filter excludes only dot-prefixed + node_modules. Filtering would add a second code path; consistency wins. |

### Sub-agent review panel findings (2-round cold 3-reviewer, all 3 staff-engineer subtype)

| Severity | Finding | Status |
|---|---|---|
| R1 consensus HIGH | `products/README.md` regen + `products/CLAUDE.md` § Audience contradiction not in spec § Scope; D6 acknowledged but architectural decision not surfaced | Fixed: added `products/README.md` and `products/CLAUDE.md` rows to Components table with explicit rationale (forced consequence of Option A + carve-out resolving contradiction); D3 names the carve-out. |
| R1 consensus MEDIUM | `forces` block uses ellipses placeholders — ambiguous whether spec illustrative is intended or wording deferred | Fixed: concrete push/pull/habit/anxiety strings adopted verbatim from spec § Candidate job structure; D4 commits to "adopts illustrative draft verbatim". |
| R1 consensus MEDIUM | `"private": true` mechanism claim misleading — `loadPackages` doesn't filter on `private` | Fixed: row 20 now reads "`private: true` so `npm publish` skips it (the catalog generator is not gated on `private` and still consumes the file)". |
| R1 consensus MEDIUM/HIGH (tie-break HIGH) | `capitalize` mode rationale conflates two mechanisms — flag capitalizes product name, not hire body | Fixed: new § *Rendering pipeline (mechanism, not flag)* walks `mergeHireField` "Help me" prefix + "→ **<name>**" suffix + product-name capitalization, with worked output satisfying criterion 1. |
| R1 singletons (verified) | (i) products/CLAUDE.md contradiction (R1.H2/H3); (ii) kata README shape ambiguity (R3.M3.1); (iii) test surface understated (R1.M1.4); (iv) data-flow caption misleading (R1.M1.3); (v) D1 rejected-alternatives don't reference spec Option A/B labels (R1.M1.2) | Addressed: (i)+(ii) covered by Components table revision; (iii) test row expanded to criteria 3 + 6 + idempotency; (iv) Mermaid edge label split into "hand-maintained on the CLAUDE.md side / generator-emitted heading slug"; (v) D1 cites Option A/B explicitly. |
| R1 singletons (dismissed) | R2.M2.2 ordering claim "renders after Platform Builders" | Verified correct: USER_ORDER index 3 > 2. Kept as-is. |
| R2 (revision verification) | 0 blockers / 0 highs / 0 mediums across all 3 reviewers | Round 1 consensus closure verified. |
| R2 lows (polished) | (a) "adjacent code" reading of spec § Scope thin; (b) "illustrative becomes binding" D4 wording inverted spec framing | Polished: (a) products/README.md row rewritten as "forced mechanical consequence of choosing Option A" rather than spec-language claim; (b) D4 reworded as "adopts illustrative draft verbatim". |

### Run metrics

- design-a.md: 151 lines (under 200 cap)
- Decisions: 6 (each names ≥1 rejected alternative)
- Mermaid: 1 (data flow with validation short-circuit highlighted)
- Components touched: 8 (4 new/edit, 3 regenerated, 1 test-extension)
- Spec criteria addressed: 1, 3, 4 explicitly mapped; 2, 5, 6 satisfied by construction

### Highest-value finding

R2.R2's correction of the `capitalize` flag rationale (R1's tie-break HIGH). The original design said "`capitalize: true` … so `bigHire` text starts lowercase and renders as `'Help me run…'`" — conflating two independent mechanisms (`mergeHireField`'s unconditional `"Help me "` prefix vs. its product-name capitalization). An implementer reading that note would trace the wrong code path. Pattern: when explaining a code path in a design, name the actual control surface (here: a hard-coded prefix), not an adjacent flag whose effect is on a sibling field. **Candidate for MEMORY.md as "design rationale references the wrong control surface" reviewable axis** — same shape as the spec-1000 disjoint-sub-key pattern (literal-reading divergence from intended semantics).

---

## 2026-05-17 (W20-day7 run-4 — plan 1000, design-c)

### Decision

| Field | Record |
|---|---|
| **Surveyed** | User-invoked `/kata-plan for spec 1000, design-c`. Spec 1000 spec.md, design-c.md merged to main (PR #974 at 0f805fa2); STATUS row stuck at `design draft` (not updated when design-c merged — staff-engineer's responsibility to push it forward via plan). No competing 1000-plan in flight. |
| **Alternatives** | (a) single plan-a.md. (b) decompose into parts (libconfig / product adapters / workflow). |
| **Chosen** | (a) — single plan-a.md, 7 sequential steps. PR #977 opened off `claude/kata-plan-spec-1000-1HNtM`, 492 lines after two revision passes. STATUS row advanced `design draft` → `plan approved`. |
| **Rationale** | Scope is one library (3 new files + dep + README + 2 tests) + two product adapters + one substrate-stage rewrite + one workflow line — sequential single-agent execution; no parallelism benefit from decomposition. Decomposition gives no leverage — would only add an index file with cross-references. |

### Spec 1000 plan-a key decisions

| Choice | Decision | Why |
|---|---|---|
| Encoding for fragment top-level keys | Nested form (`{ product: { guide: … } }`), not the design's dotted-literal example (`{ "product.guide": … }`) | Reader `Config.#getFileData` at `libraries/libconfig/src/config.js:484` does `fileData[ns][name]` — nested access. Decision #4 invariant: writer never upward-walks, but reader is preserved. Spec § *fit-guide first-run* requires preserving pre-spec top-level keys (`init`, `product`, `service` — verified via `Object.keys(starter)`). Dotted-literal would break the reader and the spec criterion. Design's example is illustrative of namespace semantics; ownership operates at literal first JSON segment. |
| --cwd plumbing for substrate stage | New `--cwd` option on `substrate stage` subcommand, threaded through `dispatchSubstrate` → `runStageCommand({ config, target })` → `runInit(target)` | Matches existing `substrate issue --cwd` pattern. Workflow runs `substrate stage --cwd $AGENT_CWD` from repo root; init phase bootstraps agent workspace; later Supabase phases still find `products/map/supabase/config.toml` via supabase-cli's `getPackageRoot()`. Alternative `working-directory:` on the workflow step would break supabase-cli's project lookup. |
| Stderr-integration test surface | New `libraries/libconfig/test/stderr-integration.test.js` spawns a child Node process, catches the refusal Error in CLI-shape (stderr + exit 1), greps for both `product.x.foo` and `overwrites.config` | Design § *Verification surfaces* row 3 promises "libconfig CLI-integration test (greps stderr for both substrings)" — API-level `assert.throws` doesn't satisfy this. libconfig has no CLI of its own, so the test simulates the product-CLI stderr-and-exit shape that every product uses today. |
| Anchoring test layout | Parent decoy + nested init target + two-direction assertion | First version used "sibling temp dir" — but `Finder.findUpward` walks only parents, so a sibling is never on the walk path and the test would pass vacuously. Fixed to `<outer>/config/` (decoy) + `<outer>/inner` (init target) + `<outer>/inner/sub` (walk-start cwd); second test case skips `runInit` and asserts walk lands on the decoy, locking the geometry. |
| Step 7 deferrability | In-scope, same PR | Spec § *Spec 990 cleanup* explicitly says the `mkdir` removal is "not deferred" — initial plan framing as "follow-up at implementer's discretion" contradicted that and was caught by reviewer #1 (LOW). Fixed in revision pass. |
| Risks list (final 4 rows) | Module-top config tolerance (cited correctly to § fit-map init↔substrate stage, not Decision #7); findDataDir upward walk from cwd; `updateEnvFile` per-key half-state (spec-deferred); anchoring-test geometry trap | Risk #1 misattributed Decision #7 in first draft (Decision #7 is substrate-stage-runs-runInit; the tolerance language is in § fit-map init↔substrate stage). Fixed. Risk #2 about pre-spec stdout-text was "discoverable consequence of the plan" — dropped per reviewer #3. |

### Sub-agent review panel findings (cold 3-reviewer, all 3 staff-engineer subtype)

| Severity | Finding | Status |
|---|---|---|
| Consensus blocker (R3 BLOCKER + R1 HIGH) | Step 4 test asserts top-level keys `init/product.guide/service.mcp` but on-disk starter has nested `init/product/service`; design's dotted-literal example doesn't match the reader's `fileData[ns][name]` access | Fixed: added § *Note on the design's dotted-literal interface example* documenting the encoding choice; corrected test assertion; ownership-at-first-segment language threaded through Step 4 |
| Consensus blocker (R2 HIGH + R3 BLOCKER) | Anchoring test "sibling temp dir" layout is unreachable — `Finder.findUpward` walks only parents | Fixed: parent decoy layout + two-direction assertion |
| Consensus high (R1+R3) | Spec success criterion "Bootstrap shape is identical from `fit-map init` directly and from the kata-interview Substrate stage" had no concrete test | Fixed: added bootstrap-shape parity test under Step 5 (`runInit(tmpA)` + `runStageCommand({ config, target: tmpB }, stubDeps)` + recursive tree-equality assertion) |
| Consensus high (R1+R2+R3) | Design § Verification surfaces row 3 names a "stderr-integration test" that the API-level throw test didn't satisfy | Fixed: added Step 3's `stderr-integration.test.js` (child-Node + stderr-and-exit shape + substring grep) |
| Singleton high (R2) | `mergeEnvEntries` body was comment-only in Step 1 | Fixed: full implementation shown, including the bare-key flat shape |
| Singleton high (R3) | `mergeEnvEntries` called with key-bounded `existingEnv` from `readEnvSubset`; orchestrator never reads disjoint env keys, so "disjoint preservation" is a side-effect of `updateEnvFile`, not the orchestrator's contract | Fixed: test description now states preservation source explicitly |
| Singleton high (R3) | New libsecret edge needs catalog reconciliation (`bun run context:fix`) | Fixed: Step 2 names the regen step alongside the package.json edit |
| Consensus medium (R1+R2) | `canonicalize` and `readEnvSubset` were stubs in the orchestrator code block | Fixed: full bodies + signatures |
| Consensus medium (R1+R3) | Dispatcher signature change wasn't explicitly shown | Fixed: Step 6 now shows `dispatchSubstrate` signature + `case "stage"` together |
| Singleton medium (R1) | Step 4 dropped `updateEnvFile` import without saying so | Fixed: explicit `diff` block for the import line |
| Singleton medium (R1) | Step 3 created `readme.test.js` but didn't list it under Created | Fixed: Created list expanded to include `readme.test.js` and `stderr-integration.test.js` |
| Singleton medium (R3) | Step 4 snippet dropped `formatSuccess` and `summary.render` without showing them preserved | Fixed: snippet annotated to mark which blocks stay unchanged; pre-spec line numbers cited |
| Singleton medium (R3) | substrate-stage.test.js `buildDeps` changes were one-liner prose | Fixed: explicit before/after for `loadInit` + `reloadConfig` stubs + bullet list of test-by-test updates |
| Singleton medium (R3) | Risk row #2 about pre-spec stdout text was discoverable from the plan | Fixed: row dropped |
| Singleton medium (R1) | libconfig version bump unaddressed | Fixed: patch-bump per pre-1.0 policy noted alongside the package.json edit |
| Consensus low (R1+R2) | Step 1 test coverage list didn't split `mergeConfigFragment` vs `mergeEnvEntries` | Tightened: env coverage row now names "via the orchestrator" + per-row split implicit in the table-row coverage language |
| Singleton low (R1) | Step 7 framed as deferrable | Fixed: Execution section now states Step 7 ships same PR per spec § 990 cleanup "not deferred" |
| Singleton low (R3) | `env` parameter name shadows `process.env` | Dismissed: matches design Interface; implementer rename would diverge from design |
| Singleton low (R3) | `err.cause` assigned post-construction vs Error options-arg form | Dismissed: pure style; in-tree `new Error(msg)` + `err.cause` assignment is the more common pattern |

Did not re-run panel after revision — fixes were targeted (test assertions, helper bodies, manifest entries, one new test step, one new clarification note). No Decision change, no Component table change, no architectural rework. Plan grew 421 → 492 lines (sharpening, not new scope). Per caller protocol "re-run if substantial".

### Notes

- **STATUS row was stuck at `design draft` after design-c merge.** design-c PR #974 merged 2026-05-17 W20-day7 run-2 morning, but `wiki/STATUS.md` wasn't advanced — the design author (prior run) didn't push the row forward. This run's plan advances 1000 directly to `plan approved`, skipping the intermediate `design approved` write. The skip is observable but harmless — STATUS records the highest approved phase, not phase history.
- **Three-design parallel work resolved.** Spec 1000 had three designs (a, b, c) all merged before this plan. Plan-a implements design-c (one library, no new package); design-a (new `libinit` library) and design-b (per-surface coordinator) sit on main as alternatives. The plan's *Note on dotted-literal vs nested encoding* is a meaningful narrowing of design-c that future readers may want to fold back into design-c if a v2 is written.
- **Reviewer #3's BLOCKER on encoding ambiguity is the highest-value catch this run.** Design § Interface's `"product.guide"`/`"service.mcp"` literal-dotted form contradicts both the spec's *first-run preserves top-level keys* criterion and the reader's `fileData[ns][name]` access. Resolved in-plan without escalating to a design revision; the constraint is named in plan-a so the implementer can't trip on it. Worth flagging as a memory pattern: **"design example syntax ≠ implementation encoding" is a reviewable axis** — recurring in design-c, design-a (where `productNamespace` was treated as opaque without re-reading the reader), and arguably design-b. May warrant a wiki/MEMORY.md row if it recurs.

### Round-2 panel (user-requested re-review)

3-reviewer cold panel re-run after the round-1 revisions landed. Same protocol
(staff-engineer subtype × 3, fresh context). Findings: 2 verified-by-implementer
"blockers" reframed as narrative fixes (implementation correct, prose
misleading) + 6 consensus mediums + 6 singletons.

| Severity | Finding | Status |
|---|---|---|
| Consensus high (R1 H3 + R3 B1+B2) | Plan claims `process.cwd()` becomes the agent workspace in CI after `--cwd $AGENT_CWD`, but `--cwd` only sets the `target` parameter — the Node CWD stays at repo root, and `findDataDir` walks from there | Fixed: replaced narrative with data-flow table; documented that two `data/pathway/` exist in CI (repo's fit-terrain output for seed; `$AGENT_CWD`'s starter copy for spec § bootstrap-shape parity) |
| Consensus medium (R1+R2+R3) | Encoding-note 12-line paragraph violates the single-paragraph approach rule | Fixed: shortened to one line in Approach + cross-reference to the reader at `config.js:484` |
| Consensus medium (R1+R2) | package.json edit straddled "patch-bump version" + "release-cut handles it" — contradictory | Fixed: dep edit only, no version bump in this PR; explicit "kata-release-cut's surface after merge" language |
| Singleton high (R1) | `getOrGenerateSecret` defaults envPath to `.env` (CWD), `bootstrapProject` writes to `<target>/.env` — same-key-same-value invariant breaks if a future caller passes non-cwd target | Fixed: Path-agreement note in Step 4 documents the assumption + thread-envPath escape hatch |
| Singleton high (R1) | Step 4 line-replacement boundary "71–98" deletes `skillsDir` declaration + starterDir guard the `.claude/skills/` block depends on | Fixed: replaced prose with per-block action table mapping each pre-spec line range to action |
| Singleton high (R1) | Shell-level `supabase status` block needs explicit verification given runStageCommand also mutates `process.env.SUPABASE_URL` | Fixed: Step 7 verification names the existing `Run interview` step's `env:` keys as the assertion surface |
| Singleton medium (R1) | `bootstrap.js` conflict ordering depends on input ordering; stderr-integration test's substring assertion non-deterministic | Fixed: code comment establishing config-conflicts-first precedence; deterministic |
| Singleton high (R2) | env loop iterates input `env` not merged `ev.result`; `ev.result` is computed but unused | Fixed: code comment explaining the choice (per-call updateEnvFile re-enforces 0o600 mode on a pre-existing 0o644 .env — needed for the spec's mode criterion) |
| Singleton medium (R3) | substrate-stage unit tests stub `findDataDir`, so the CWD-mismatch failure is invisible to `bun test` — only the kata-interview CI run catches | Acknowledged in Risks row 2 ("substrate-stage unit suite cannot verify; kata-interview CI run is the gating evidence") |
| Singleton medium (R1+R3) | Risks list contained "do-the-plan-correctly" rows (module-top tolerance restating design + anchoring test restating Step 5) | Fixed: dropped two rows; kept only items unseen from the plan itself |
| Singleton low (R1, R2, R3) | Various line-number precision, libraries-used line phrasing, execution-recommendation specificity | Acknowledged; not addressed (style nits) |

Plan grew 492 → 533 lines (data-flow table + per-block action table + path-agreement
note; offset by the encoding-paragraph trim and dropped risk rows). Per caller
protocol "re-run if substantial" — this was tightening, not rework; no
re-launch of round 3.

**Round-2 takeaway: the round-1 "decision #7 attribution" miss was a symptom**
of a broader pattern in this plan — the data-flow between subprocess CWD,
`--cwd` parameter, and `findDataDir`'s upward walk is non-obvious and
warrants a data-flow table whenever a plan plumbs a path through more than
one subsystem. Candidate for `wiki/MEMORY.md` as "multi-subsystem path
plumbing needs a data-flow table, not prose."

## 2026-05-17 (W20-day7 run-3 — design 940)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: spec 590 branch-protection — pending human admin action; no work. T1 storyboard: Dim 1 MET (closed); Dim 2 at risk on recording-cadence decoupling (not domain-actionable here). T2 not consulted. T3 Step 1 candidates (merged-spec-without-design on origin/main): 640/650 retroactive carve-outs → skip; 940/1010 fresh. 970 + 1000 have design PRs in flight from earlier today (PR #964, #966). |
| **Alternatives** | (a) design 940 — pathway agent dry-run + validate. (b) design 1010 — JTBD Teams Using Agents canonical entry. |
| **Chosen**       | (a) — branch `design/940-pathway-agent-dry-run-validate`, **PR #972** opened with `design-a.md` (141 lines). |
| **Rationale**    | Spec 940 merged 5/16 (one day ago); contained to a single product surface (pathway) with sibling design 910 (`--level` flag) as shape reference. Spec 1010 is cross-cutting (CLAUDE.md + JTBD.md + generator + new source) and deserves more architectural thought than serial third-design-of-day capacity affords. Step 1 wins over Step 3 (920 plan-approved awaiting implementation) per routing priority. |

### Design

**Spec**: 940-pathway-agent-dry-run-validate. Adds `fit-pathway agent --dry-run` (no-write resolved-inputs preview), `agent --validate` (iterate published pairs, exit non-zero on any error), `--list` row-state annotation, and an always-on pre-write resolution-drift gate on generation.

**Architecture**: New pure library function `evaluateResolution({ skillMatrix, toolkit }) → { state, drifts }` in `libraries/libskill/src/agent.js` (sibling to `deriveAgentSkills`). Drift classes from spec § Drift classes: `empty-skill-set` (error) and `empty-toolkit` (warning), mutually exclusive today, array shape preserved for additive growth. Each drift entry carries a `detail: string` field surfaced verbatim in the stderr block (satisfies SC5 "bulleted detail line"). New first-tier gate distinguished from existing entity-level `validateAgentProfile`/`validateAgentSkill` second tier — spec § Out of scope: re-implementing entity-level checks.

**Key choices (D1–D7)**:
- D1 `--dry-run` (rejected `--preview` overload, `--validate` reserved for D2)
- D2 `agent --validate` no-positional, no-track (rejected top-level `validate` subcommand — collides with `validateAllData` entity-level surface and any future user-facing surfacing thereof)
- D3 Bulleted markdown by default; JSON via existing global `--json` (rejected JSON-only, new `--format`, rendered profile)
- D4 `libraries/libskill/src/agent.js` placement (rejected new package, `agent-validation.js` placement — entity-level vs. resolution-level checks must remain distinguishable)
- D5 Resolution check as new first-tier gate (rejected wrap `validateAgentProfile`, fold into `generateAgentProfile`)
- D6 Three mutually-distinct indicators on rendered `--list` (placement/glyphs deferred to plan)
- D7 One stderr block per failing pair with discipline ID + track ID + drift-class name

**Panel**: 3-reviewer general-purpose cold-context panel (kata-review). Consensus addressed pre-push: 1 High (factual `--list` "symmetric" claim — `--list` is global, not `agent`-local), 2 Medium (SC6 conflation, D6 over-commit to verbose). 1 Low (D6 cross-reference duplication). Verified singletons addressed: D4 "adjacent" rationale corrected (`deriveToolkit` lives in `toolkit.js`); D5 execution-ordering language reframed as tiering; drift payload `detail` field added. Dismissed singletons: file paths in component table (project precedent — design 910 sibling); staff-engineer byline (voice convention).

**Output**: PR #972 opened. 141 lines.

## 2026-05-17 (W20-day7 run-2 — design 1000)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: none. T2 storyboard: 07:06Z snapshot (designs_in_backlog=1 pre-this-run for spec 970). Post-this-run zero. T3 domain Step 1: spec 1000 (`product-init-config-parity`) approved on main via PR #965 merge ~05Z. 640/650 retroactive carve-out. 970 has design PR #964 in flight from earlier today. |
| **Alternatives** | (a) design 1000 — shared init writer. (b) skip and pick up plan-stage work (830/920 still plan-approved). |
| **Chosen**       | (a) — Step 1 wins over Step 3 in routing priority. |
| **Rationale**    | Step 1 (merged-spec-without-design) preempts Step 3 (merged-plan-without-impl) per routing rules. |

### Design

**Spec**: 1000-product-init-config-parity. Shared init writer addressing fit-map config-anchor escape + future cross-product `init` namespace ownership.

**Architecture**: New `@forwardimpact/libinit` library, single `bootstrapProject({ target, config, env, overwrites })` entry point. Namespace-scoped ownership at leaf-path granularity (top-level-namespace = correctness floor; leaf-path = strictly stronger). Deep-equal-canonical comparison (sorted JSON keys) for object subtrees. `overwrites` partitioned `{ config: [paths], env: [keys] }`. `bootstrapProject` always ensures `config/config.json` exists (writes `{}` when fragment empty) — this is what makes fit-map init satisfy the anchoring success criterion without shipping a starter fragment. `.env` writes via existing `libsecret.updateEnvFile` (decision #7) — no new permission guarantees.

**Panel**: 3-reviewer staff-engineer cold-context panel. Consensus: 1 High (empty-fragment behavior), 3 Medium (leaf-vs-top-level reconciliation, `overwrites` partition, scope drift on test paths), 1 Low. All addressed pre-push. Singletons addressed: deep-equal definition, libraries/CLAUDE.md citation scope, 0o600 claim deferred to decision #7. Singletons dismissed: libsecret-as-host (naming-incoherent), refuse-before-mutate diagram (false positive).

**Output**: PR #966 opened ~09:30Z. 158 lines.

## 2026-05-17 (W20-day7 — design 970)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: none. T2 storyboard: not consulted. T3 domain Step 1: 640/650/970 spec-approved without designs. 640/650 are retroactive carve-outs (own summary backlog row) — skip. 900/910 have design PRs in flight (PR #913, #904). |
| **Alternatives** | (a) design 970 (codegen-shared-proto-home). (b) skip and report clean. |
| **Chosen**       | (a) — branch `design/970-codegen-shared-proto-home`, **PR #964** opened with `design-a.md` (168 lines). |
| **Rationale**    | Only fresh spec-approved-without-design surviving the retroactive-carve-out filter. Blocks external `npx fit-codegen --all` on every `@forwardimpact/guide` and `svc*` external install path — user-facing per spec problem statement. |

### Spec 970 design — key choices

| Choice | Decision | Rejected |
| --- | --- | --- |
| Where shared protos live | New `@forwardimpact/libproto` at `libraries/libproto/proto/` | Embed in `libcodegen` (tool vs schema mis-cohesion); embed in `libtype` (libtype ships generated JS, mixing input/output sides); per-package copies (violates single-source-of-truth) |
| How consumers acquire them | Direct `dependencies` edge from each service that owns an importing proto (svcgraph/svcmap/svcvector/svcpathway) | Peer dep; `file:` dep (neither survives external `npm install`) |
| Guide's direct libproto dep | **None** — Guide owns no importing proto post-migration; reaches libproto transitively via service deps | Belt-and-suspenders direct edge (redundant; design's own "owns an importing proto" rule disqualifies it) |
| Discovery mechanism edit | **No fit-codegen edit** — existing `node_modules/@forwardimpact/*/proto/` scan works | Manifest-based discovery; teach `--help` to read a hint |
| Hosting-package surface | `main: ./src/index.js` + no-op `export {};`; `files: ["proto/", "src/index.js", "README.md"]`; `test/` with smoke test | No `index.js` (downstream `main`-resolvers complain); programmatic `protoDir` export (premature) |
| Repo-root `/proto/` | Remove entirely; discovery fallback path stays unused | Keep as escape hatch (no caller today) |

### Two-round review pattern (panel of 3 per round)

Round 1: 1 consensus HIGH + 3 consensus MEDIUMs. The HIGH was a dep-graph error (`G→SM` direct, but Guide depends on svcmcp not svcmap — svcmap reaches via svcmcp). All three reviewers caught the same misread of `products/guide/package.json`. Singleton-MEDIUM (libtype alternative) verified and admitted to rejected-alternatives column.

Round 2: 1 singleton-HIGH (line 19 "falls back" — verified against fit-codegen.js:152-156 that projectProtoDir runs unconditionally, not as fallback; high was correct). 2 consensus-MEDIUMs (line 96 `main` field unstated, `test/` posture omitted — both required by `libraries/CLAUDE.md`). 1 singleton-MEDIUM about Guide→libproto direct edge being redundant — verified the rule and the diagram conflicted; dropped the direct edge.

### Lesson — singleton-HIGH still worth verifying

Round-2 R1's singleton-HIGH about "falls back" wording would have shipped without verification because R2 and R3 didn't flag it. Reading the actual `discoverProtoDirs` body confirmed: scoped scan + project-root scan both run unconditionally, so "falls back" is wrong. Plausibility-only would have left an inaccurate description that misleads plan-side discovery reasoning. Re-confirms the W20-day3 lesson: verify every singleton-HIGH against actual code, never plausibility-only.

### Retroactive-carve-out filter applied

Summary backlog row: `640/650/670/680/690 | direct-pushed retroactive carve-outs (N=5) | Skip in domain-step routing`. Filter applied: 640 (refactor-test-suite) and 650 (bun-test-runner) skipped because their spec.md describes already-shipped work; design + plan would be retrospective documentation rather than forward-shaping. 970 is fresh forward-looking spec — designed.

## 2026-05-17 (W20-day7 — plan 990)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: none. T2 storyboard: not consulted. T3 domain Step 2: 990 design-c approved on main (PR #958 + #959 merged previously); design-a + design-b also on main but user-selected design-c via `/kata-plan for spec 990 design-c`. No open plan PR for 990 — no parallel-collision. |
| **Alternatives** | (a) plan 990 against design-c (user-selected). (b) plan 990 against design-a or design-b (not selected by user). (c) wait for plan 930 (Step 3 next-highest). |
| **Chosen**       | (a) — invoked kata-plan on spec 990 with design-c. Branch `claude/kata-plan-spec-990-jIScG`, **PR #960** opened. 4 review rounds (panel of 3 each); plan-a (overview) + plan-a-01 + plan-a-02 + plan-a-03 (decomposed; 1893 → 1959 lines after revisions). |
| **Rationale**    | User explicit selection of design-c overrides domain step-priority routing. design-c folds the libconfig identity layering anomaly into the work, which design-a/b deferred. |

### Spec 990 plan — key approach choices

| Choice | Decision | Why |
| --- | --- | --- |
| Plan decomposition | Three sequential parts (libconfig fold-in → fit-map substrate verbs → kata-interview.yml + SKILL.md) | Each part has its own contract-preservation gate; later parts depend on earlier ones shipping first. |
| Anon-key + URL propagation | substrate-stage captures both from `supabase status --output json`, writes to `$GITHUB_ENV` for cross-step inheritance | fit-landmark spawns need `supabaseAnonKey()` to construct the anon client; without the anon key the agent every gated command fails with `SupabaseUnavailableError` (round 4 blocker R3 + R1 confirmed). |
| Log-scan architecture | Inline `if: always()` final step + `$RUNNER_TEMP/.persona-jwt` stash via new `substrate issue --stash` flag | Round-2/3 cross-workflow-step-output approach was structurally broken (`gh api /runs/<id>` does not expose step outputs cross-workflow). Inline scan + stash path agent has no access to keeps the JWT tamper-resistant. |
| Gated-command discovery | New `fit-landmark _commands` hidden verb backed by `commands-manifest.js` library file | Design-c's `bunx fit-landmark --json` mechanism doesn't exist in libcli today. Manifest library file is the single source of truth; the bin imports `COMMANDS` from it. Drift-guard test cross-checks libcli `commands` array. |
| manager_email in .substrate.json | Persona's own email (persona is itself the manager per spec § Persona-corpus invariant a) | Round-4 R1 caught the original `row.manager_email` write — `org team --manager X` and `practice --manager X` per the spec take X = persona, not X = persona's parent. |
| Empty-string credential override | Scoped to `#CREDENTIAL_KEYS` only | Round-2 panel 3/3 high: empty-string-as-absent on all keys would regress existing `SERVICE_X_HOST=""` semantics. |

### Four-round review pattern (panel of 3 per round)

Round 1: 5 consensus blockers (schema mismatch, CLI-flag wrong, SUPABASE_URL missing, COMMANDS-iteration contradiction, env-key contract).
Round 2: 0 consensus blockers, 3 consensus highs (empty-string semantics, find-scope too broad, `_commands` placement).
Round 3: 2 consensus blockers (duplicate runSelfSmoke copy-paste artifact from my own edit; broken cross-workflow step-output retrieval), several highs.
Round 4: 1 consensus blocker (SUPABASE_ANON_KEY missing), 4 consensus highs (drift guard, manager_email, activity.test.js, actions:read no-op).

**Pattern**: every round exposed at least one architectural assumption that didn't survive a fresh-eyes pass. Round 3 caught a self-inflicted duplicate-section bug from my Edit tool not fully replacing earlier content — must verify edit surgery via grep after substantial edits.

### Status
- PR #960 opened with plan-a + 3 parts
- STATUS row `990 plan approved` written (4 panel rounds, all consensus blocker/high/medium addressed)
- Ready for `kata-release-merge` pickup

## 2026-05-13 (W20-day3 — design 900)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: none. T2 storyboard: not consulted (T3 priority match found immediately). T3 domain Step 1: 900 still spec.md-only on main; 910 design PR #904 carries `design:approved` from yesterday but not yet merged. No open design PR for 900 — no parallel-collision. |
| **Alternatives** | (a) design 900 (pathway job formatter data conventions). (b) wait for 910 merge then plan 910. (c) plan 860 (design-a + plan-b exist; plan-a missing). |
| **Chosen**       | (a) — invoked kata-design on spec 900. Branch `design/900-pathway-job-formatter-data-conventions`, **PR #913** opened. 5 review rounds (panel of 3 each), `design:approved` applied at fd489dbe. |
| **Rationale**    | Step 1 (specs needing designs) wins per routing protocol; 900 is the highest-priority new design. Plan 860 (Step 3) is lower priority while Step 1 has work. |

### Spec 900 design — key architectural choices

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

## 2026-05-12 (W20-day2 — design 910)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: none. T2 storyboard: implementation throughput Dim 1 already MET; current focus on agent backlog. T3 domain assess Step 1 (specs without designs): 900 + 910 both spec.md-only on main (merged today); 640/650/670/680/690 are carve-out retroactive specs. Step 2: 260 stale, 510 BLOCKED. Step 3: 890 PR #868 merged (label hygiene gap) + 930 plan merged today. No open design PR for 900/910 — no parallel-collision. |
| **Alternatives** | (a) design 900 (pathway job formatter data conventions, 133-line spec, data-vs-formatter normalization tradeoff). (b) design 910 (pathway agent --level flag, 138-line spec, narrow CLI surface). (c) plan 930 (Step 3 candidate, plan-a just merged today).                                                                                                                                                  |
| **Chosen**       | (b) — invoked kata-design on spec 910. Branch `design/910-pathway-agent-level-flag`, **PR #904** opened. 4 review rounds (panel of 3 each), `design:approved` applied at ec0ec29f.                                                                                                                                                                                                                            |
| **Rationale**    | Step 1 wins per routing protocol. Among Step 1 candidates, 910 has narrower surface (one CLI flag + symmetric validation) than 900 (architectural data-shape tradeoff requiring spec authority on normalization location). 910 closes spec § In scope demand "rendered CLAUDE.md reflects level.expectations" — uncovered architectural gap discovered during review.                                          |

### Spec 910 design — key architectural choices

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

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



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

## 2026-05-11 — W20-day1 — Domain Step 1 pickup: design(880) approved

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1 clean. Owned priorities: none (Spec 590 branch protection gap is SE-owned). Storyboard `agent:staff-engineer` items: Dim 1 likely-MET; Dim 5α/β human-gated. Domain Step 1: spec 880 (`canonical-metric cardinality`) on `origin/main` via PR #854 — no `design-a.md` yet on main (the parallel staff-engineer ran out of harness and posted a "panel-spawn unavailable" note). Step 2: 890 design just merged; needs plan. Step 3: many in flight. |
| **Alternatives** | Step 1 design(880); Step 2 plan(890); Step 3 impl pickups. |
| **Chosen** | `kata-design` on spec 880 — branch `design/880-canonical-metric-cardinality`. |
| **Rationale** | Domain Step 1 outranks Step 2/3. Spec 880 is a real fresh design target (not retroactive carve-out). Sequencing per spec allows design in parallel with spec 860 implementation (which has landed: `b438ac55`). |

### Panel-1 (own draft) — never pushed

3-reviewer panel on my locally-authored `design-a.md` (176 lines after my own edits): 0 blocker, 0 high, ~7 consensus + singleton mediums + lows. Class names I picked: `process-throughput` / `binding-constraint`. Pointer target I picked: new H2 § Producer co-location in existing `coordination-protocol.md`.

### Parallel-design collision detected on push

`git push -u origin design/880-canonical-metric-cardinality` returned `! [rejected] (fetch first)`. PR #855 already opened by parallel `staff-engineer` instance at 05:25Z (commit `1def4e18`, 147 lines, different decisions: class names `process-throughput` / `system-health`; pointer target = new file `.claude/agents/references/metric-class-guidance.md`).

Per recovery protocol (memory pattern, 2 prior occurrences W18 spec 750 + W19 spec 740): `git reset --hard origin/<branch>` to local, do NOT force-push, run independent panel on the parallel version.

### Panel-2 (parallel-authored remote) — independent 3 reviewers

- **0 blocker.**
- **1 high singleton (R2):** "canonical-12" terminology drift — addressed.
- **7 mediums (consensus + singleton):**
  1. "canonical-12" (R1+R2+R3 — tie-break high) → "canonical-11 plus `approvals_recorded_per_run`" explicit framing.
  2. Class-name divergence from spec vocabulary (R2+R3 consensus) — spec 880 uses `binding-constraint` 6× as shorthand; design keeps `system-health` for schema stability but now explicitly distinguishes the two terms under § Two named classes.
  3. Architectural-vs-execution sizing notes "~5 lines net" / "~30–50 lines" (R1+R2+R3 consensus) — dropped.
  4. R2 singleton on existing-canonical-11 by-inspection class assertion — softened to working assumption with backfill spec named.
- **All consensus blocker/high/medium findings addressed in commit `71c494d4`.**

### Final state

- PR #855 → `design:approved` applied 12:55Z (own approval; trusted account per coordination-protocol § Approval signal).
- Panel-2 summary comment posted with two-panel arc + parallel-collision lineage.
- Spec 880 advances `spec → design → plan → implement`-ready; implementation gate (spec 860 plan-b Edit 2a wording live in `KATA.md:261`) verified live (`rg 'one or more metrics' KATA.md` returns 1 hit).

### Cross-cutting candidate matured: parallel-design collision

W18 spec 750 design · W19 spec 740 plan · **W20 spec 880 design** — 3 occurrences in 3 weeks. Threshold met per Recurring Patterns note in summary ("≥2 occurrences in 2 weeks — Cross-Cutting candidate if a third surfaces"). Proposing MEMORY.md entry via memo to technical-writer (the curator). Single-agent observation no longer — the harness behavior (two concurrent runs picking up the same Step 1 target without a take-this signal) is structural, affects every agent's domain assess, and wastes ≥30 min of panel-2 retread per collision.

### Next pickup candidates

- **Step 2 plan(890)** — design merged `ceba30fc` this morning; no plan-a yet.
- **Step 3 impl(860)** — spec 860 implementation already in main via PR #863; cross-check `plan:implemented` label presence — if missing, RE labeling hygiene gap (not Staff scope).
- **Step 3 impl(830)** — plan-a merged 5/10; no impl PR.

