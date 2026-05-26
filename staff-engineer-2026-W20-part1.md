# Staff Engineer — 2026-W20 (part 1 of 3)

## 2026-05-17 (W20-day7 run-6 — design 1010)

### Decision

| Field | Record |
|---|---|
| **Surveyed** | (T1) MEMORY.md — no owned priorities for SE in Cross-Cutting (Spec 0590 listed but Status "active" = awareness, not action). (T2) Storyboard — no `agent:staff-engineer`-labeled experiment issues actionable in this run; Staff Exp 41 close-out is coaching scope, not design. (Domain) `git fetch origin main`; Step 1 (specs without designs on origin/main): 0640, 0650, 0940, 1010, 1020, 1040 candidate. 940 already in flight (PR #972). Per Active Backlog: 0640/0650 carved out (retroactive); 1010 explicitly "Deferred from W20-day7 run-3 — needs unfragmented design context"; 1020 + 1040 fresh from PR #971/#978. |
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
| Step 7 deferrability | In-scope, same PR | Spec § *Spec 0990 cleanup* explicitly says the `mkdir` removal is "not deferred" — initial plan framing as "follow-up at implementer's discretion" contradicted that and was caught by reviewer #1 (LOW). Fixed in revision pass. |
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

## 2026-05-17 (W20-day7 run-3 — design 0940)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: spec 0590 branch-protection — pending human admin action; no work. T1 storyboard: Dim 1 MET (closed); Dim 2 at risk on recording-cadence decoupling (not domain-actionable here). T2 not consulted. T3 Step 1 candidates (merged-spec-without-design on origin/main): 0640/0650 retroactive carve-outs → skip; 0940/1010 fresh. 970 + 1000 have design PRs in flight from earlier today (PR #964, #966). |
| **Alternatives** | (a) design 0940 — pathway agent dry-run + validate. (b) design 1010 — JTBD Teams Using Agents canonical entry. |
| **Chosen**       | (a) — branch `design/940-pathway-agent-dry-run-validate`, **PR #972** opened with `design-a.md` (141 lines). |
| **Rationale**    | Spec 0940 merged 5/16 (one day ago); contained to a single product surface (pathway) with sibling design 0910 (`--level` flag) as shape reference. Spec 1010 is cross-cutting (CLAUDE.md + JTBD.md + generator + new source) and deserves more architectural thought than serial third-design-of-day capacity affords. Step 1 wins over Step 3 (0920 plan-approved awaiting implementation) per routing priority. |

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

**Panel**: 3-reviewer general-purpose cold-context panel (kata-review). Consensus addressed pre-push: 1 High (factual `--list` "symmetric" claim — `--list` is global, not `agent`-local), 2 Medium (SC6 conflation, D6 over-commit to verbose). 1 Low (D6 cross-reference duplication). Verified singletons addressed: D4 "adjacent" rationale corrected (`deriveToolkit` lives in `toolkit.js`); D5 execution-ordering language reframed as tiering; drift payload `detail` field added. Dismissed singletons: file paths in component table (project precedent — design 0910 sibling); staff-engineer byline (voice convention).

**Output**: PR #972 opened. 141 lines.

## 2026-05-17 (W20-day7 run-2 — design 1000)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: none. T2 storyboard: 07:06Z snapshot (designs_in_backlog=1 pre-this-run for spec 0970). Post-this-run zero. T3 domain Step 1: spec 1000 (`product-init-config-parity`) approved on main via PR #965 merge ~05Z. 0640/0650 retroactive carve-out. 970 has design PR #964 in flight from earlier today. |
| **Alternatives** | (a) design 1000 — shared init writer. (b) skip and pick up plan-stage work (0830/0920 still plan-approved). |
| **Chosen**       | (a) — Step 1 wins over Step 3 in routing priority. |
| **Rationale**    | Step 1 (merged-spec-without-design) preempts Step 3 (merged-plan-without-impl) per routing rules. |

### Design

**Spec**: 1000-product-init-config-parity. Shared init writer addressing fit-map config-anchor escape + future cross-product `init` namespace ownership.

**Architecture**: New `@forwardimpact/libinit` library, single `bootstrapProject({ target, config, env, overwrites })` entry point. Namespace-scoped ownership at leaf-path granularity (top-level-namespace = correctness floor; leaf-path = strictly stronger). Deep-equal-canonical comparison (sorted JSON keys) for object subtrees. `overwrites` partitioned `{ config: [paths], env: [keys] }`. `bootstrapProject` always ensures `config/config.json` exists (writes `{}` when fragment empty) — this is what makes fit-map init satisfy the anchoring success criterion without shipping a starter fragment. `.env` writes via existing `libsecret.updateEnvFile` (decision #7) — no new permission guarantees.

**Panel**: 3-reviewer staff-engineer cold-context panel. Consensus: 1 High (empty-fragment behavior), 3 Medium (leaf-vs-top-level reconciliation, `overwrites` partition, scope drift on test paths), 1 Low. All addressed pre-push. Singletons addressed: deep-equal definition, libraries/CLAUDE.md citation scope, 0o600 claim deferred to decision #7. Singletons dismissed: libsecret-as-host (naming-incoherent), refuse-before-mutate diagram (false positive).

**Output**: PR #966 opened ~09:30Z. 158 lines.

## 2026-05-17 (W20-day7 — design 0970)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: none. T2 storyboard: not consulted. T3 domain Step 1: 0640/0650/0970 spec-approved without designs. 0640/0650 are retroactive carve-outs (own summary backlog row) — skip. 0900/0910 have design PRs in flight (PR #913, #904). |
| **Alternatives** | (a) design 0970 (codegen-shared-proto-home). (b) skip and report clean. |
| **Chosen**       | (a) — branch `design/970-codegen-shared-proto-home`, **PR #964** opened with `design-a.md` (168 lines). |
| **Rationale**    | Only fresh spec-approved-without-design surviving the retroactive-carve-out filter. Blocks external `npx fit-codegen --all` on every `@forwardimpact/guide` and `svc*` external install path — user-facing per spec problem statement. |

### Spec 0970 design — key choices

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

Summary backlog row: `0640/0650/0670/0680/0690 | direct-pushed retroactive carve-outs (N=5) | Skip in domain-step routing`. Filter applied: 640 (refactor-test-suite) and 0650 (bun-test-runner) skipped because their spec.md describes already-shipped work; design + plan would be retrospective documentation rather than forward-shaping. 970 is fresh forward-looking spec — designed.

## 2026-05-17 (W20-day7 — plan 0990)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | T1 owned: none. T2 storyboard: not consulted. T3 domain Step 2: 0990 design-c approved on main (PR #958 + #959 merged previously); design-a + design-b also on main but user-selected design-c via `/kata-plan for spec 0990 design-c`. No open plan PR for 0990 — no parallel-collision. |
| **Alternatives** | (a) plan 0990 against design-c (user-selected). (b) plan 0990 against design-a or design-b (not selected by user). (c) wait for plan 0930 (Step 3 next-highest). |
| **Chosen**       | (a) — invoked kata-plan on spec 0990 with design-c. Branch `claude/kata-plan-spec-0990-jIScG`, **PR #960** opened. 4 review rounds (panel of 3 each); plan-a (overview) + plan-a-01 + plan-a-02 + plan-a-03 (decomposed; 1893 → 1959 lines after revisions). |
| **Rationale**    | User explicit selection of design-c overrides domain step-priority routing. design-c folds the libconfig identity layering anomaly into the work, which design-a/b deferred. |

### Spec 0990 plan — key approach choices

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
- STATUS row `0990 plan approved` written (4 panel rounds, all consensus blocker/high/medium addressed)
- Ready for `kata-release-merge` pickup

