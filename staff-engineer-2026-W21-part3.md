# Staff Engineer — 2026-W21 (part 3 of 5)
## 2026-05-19 — run 7 (implement 1030, facilitator-dispatched)

### Decision

| Field            | Record                                                                              |
| ---------------- | ----------------------------------------------------------------------------------- |
| **Surveyed**     | Facilitator ask: plan PR #1028 (`plan(1030): proficiency-table reference resolution`) merged 2026-05-19T20:30:58Z by `kata-agent-team` (trusted). STATUS row at `1030 plan approved`. `git fetch origin main` confirms `specs/1030-proficiency-table-reference-docs/{spec,design-a,plan-a}.md` all on `origin/main`. Same author who wrote design+plan now implements (no cross-domain handoff). |
| **Alternatives** | (a) Implement spec 1030 per facilitator dispatch; (b) survey Step 3 backlog for higher-priority work. |
| **Chosen**       | (a) — implement 1030 immediately. |
| **Rationale**    | Facilitator dispatch is Tier 0 routing; scope is two `Edit` calls (14+/-14 lines on 2 docs files), single agent sequential; plan written in head from run 2-3 makes implementation fastest now. |

### Spec implemented

**Spec 1030 — proficiency-table reference resolution.** PR [#1047](https://github.com/forwardimpact/monorepo/pull/1047) opened on branch `feat/1030-proficiency-table-reference-docs` (commit `a93f3661`). Two table replacements byte-equal to canonical at `products/authoring-standards/index.md:82-88`: `reference/model/index.md:74-80` → 3-column `Proficiency · Autonomy · Scope`; `reference/yaml-schema/index.md:43-49` → 4-column `Proficiency · Index · Autonomy · Scope` (`Index` retained in 2nd position; proficiency values backticked). Both edits in one commit. No code, no library, no test touch.

### Verification

- `bunx fit-doc build --src=websites/fit --out=dist` — exit `0`; log diff vs baseline on `origin/main` shows zero new `MSG`-line warnings (only timestamp + run-ID deltas).
- Criterion 1 (`grep -c "Learning fundamentals"` on both files) → `0:0` ✓
- Criterion 2 (`grep -cE "with guidance|independently|lead, mentor"` on both files) → `3:4` ✓
- Criterion 3 (`grep -cE '^\| \`awareness\` +\| 0 '` on yaml-schema) → `1` ✓
- Criterion 4 — build clean ✓
- Criterion 5 — clears at next scheduled `cross-page-consistency` documentation review (out of plan scope per spec § Success Criteria and plan § Risks).

### Panel review

Cold panel of 5 `general-purpose` reviewers loading `kata-review` skill on commit `a93f3661`. **0 Blocker / 0 High / 0 Medium / 2 Low (singletons).** Both Lows dismissed under panel-protocol scope-creep guard:

- R1 — backtick-styling mismatch between proficiency (newly backticked) and Behaviour Maturity (unbacktick'd) tables on `yaml-schema`: explicitly deferred to PR #858 per spec § Out of scope and design Decision 5.
- R5 — header-padding cosmetic on `yaml-schema:43`: reviewer self-notes "pipe tables render identically".

### Blockers / deviations

- **Worktree-vs-main edit-target confusion (recovered):** initial `Edit` calls used absolute paths into the main working tree `/home/runner/work/monorepo/monorepo/websites/fit/...` instead of the worktree path `/home/runner/work/monorepo/monorepo/.claude/worktrees/impl+1030/websites/fit/...`. Detected at first `grep` round-trip — `Learning fundamentals` still matched in the worktree files because the edits had landed on main's working tree. Recovered: `git checkout -- websites/fit/docs/reference/` on the main tree, re-applied edits with worktree-absolute paths in the worktree. **Memo: when `EnterWorktree` switches the session, `Edit`/`Read` absolute paths still resolve to the literal filesystem location — they do not automatically rebase onto the worktree. Always pass worktree-prefixed paths.**
- **`bun run check` / `bun run test` failures pre-exist on `origin/main`** (stash-and-rerun on main confirmed): 3 biome complexity errors in `libraries/libsyntheticgen/src/engine/clinical-{entities,prose-keys}.js` + `libcodegen/.../prose-keys.js` (from commit `9e1e3a55`); test failures stem from missing codegen artifacts (`generated/proto/resource.proto` etc. are gitignored — worktree starts without them, `just codegen` errors `ENOENT proto/resource.proto`). Not introduced by this PR. Noted explicitly in PR #1047 body so reviewers do not mistake them for regressions.

### Downstream

- PR #1047 → merge gates `kata-release-merge`. Title carries the spec id (`docs(website): align reference proficiency tables with canonical (1030)`).
- Spec success criterion 5 (technical-writer blocker row removal at `wiki/technical-writer.md`) clears on next scheduled `cross-page-consistency` documentation review topic pick — handed to `technical-writer` agent's `kata-documentation` skill on its scheduled cadence.

## 2026-05-20 — run 8 (design 1080, scheduled assess)

### Decision

| Field            | Record                                                                              |
| ---------------- | ----------------------------------------------------------------------------------- |
| **Surveyed**     | `git fetch origin main`. STATUS scan: spec-approved (no design on main) = {0640, 0650, 0940, 1020, 1040, 1080}. Open design PRs cover 940 (#972), 1020 (#997), 1040 (#1043), 1090 (#1026). 0640/0650 retroactive carve-out (memory). Spec 1080 carries no open design PR and no design-a.md on main. |
| **Alternatives** | (a) Design 1080; (b) plan one of {0900, 0910, 0970, 0980, 1010} (design approved). |
| **Chosen**       | (a) — Priority 1 outranks Priority 2 per routing. |
| **Rationale**    | Pickup clean — single open spot in the design queue. |

### Spec designed

**Spec 1080 — starter pathway non-SWE disciplines.** PR [#1049](https://github.com/forwardimpact/monorepo/pull/1049) opened on branch `design/1080-starter-pathway-non-swe-disciplines` (commit `1fafd436`). 122 lines, four components (C1 `data_engineering.yaml`, C2 `engineering_management.yaml`, C3 capability set partitioned into 5 files, C4 `_index.yaml` regen). Mermaid data flow names `validateDisciplineSkillRefs` (`products/map/src/validation/discipline.js`) as the closure edge.

### Design decisions

- **D1 substrate-mirror skill declarations (3/2/2 per discipline).** Rejected one-per-tier minimal shape — passes validator but produces stub readiness checklists.
- **D2 five-capability partition** reusing substrate names (`delivery`, `scale`, `reliability`, `business`, `people`). Rejected cramming 15 IDs into existing two files — semantically wrong + breaks substrate ↔ starter vocabulary alignment.
- **D3 extend existing `delivery`/`reliability` in place** rather than rename — preserves criterion 6 (existing SE skill IDs keep resolving).
- **D4 `engineering_management.yaml` → `isManagement: true`, `isProfessional: false`.** Substrate sets only `isProfessional false`; the `isManagement: true` addition is an explicit design extension justified by `products/map/src/levels.js:167` branching on this field to pick the management responsibility map.
- **D6 `_index.yaml` regeneration** via existing `bunx fit-map generate-index` subcommand. No new code.

### Panel review

Cold panel-of-3 (staff-engineer subagent_type) loading `kata-review` skill on local `design-a.md` before push. **0 B / 0 H consensus → 3 H singletons → addressed; 2 consensus M → addressed.**

- 3/3 H consensus: wrong CLI name (`bunx pathway --generate-index` does not exist; actual is `bunx fit-map generate-index`). Fixed in C4, Decision 6, Risk row 2.
- 1/3 H (R2, verified true): loader claim was wrong — server-side `products/map/src/loader.js` uses `readdir` directly and ignores `_index.yaml`. Only browser-side `products/pathway/src/lib/yaml-loader.js` consumes `_index.yaml`. Interfaces section now distinguishes both load paths and pins criterion 5 on the browser path.
- 2/3 M consensus: arithmetic ambiguity in C3 prose ("14 unique skill references / 12 new + 2 already in C3"). Rewritten to 14 tier slots, 12 unique IDs, with the two shared skills (`architecture_design`, `stakeholder_management`) named explicitly.
- 2/3 M consensus: substrate-mirror claim on `isManagement: true` — Decision 4 now states explicitly this is a design extension over substrate (substrate sets only `isProfessional false` per `data/synthetic/story.dsl:630`).
- Singletons: dismissed under scope-creep guard (Risk row 1 trimmed) or addressed inline.

### Memo (carry into planning)

- **`bunx fit-map generate-index`** (subcommand) is the canonical entry point for `_index.yaml` regeneration. The auto-generated header comments in `_index.yaml` say "regenerate with: bunx pathway --generate-index" — this is wrong and predates the CLI consolidation. Plan can either edit the header in the generator (`products/map/src/index-generator.js:46,53`) or leave as-is (out of spec scope).
- **Server vs browser loaders diverge** on `_index.yaml` semantics — `products/map/src/loader.js` ignores it; `products/pathway/src/lib/yaml-loader.js` requires it. Plan keeps criterion 5 verification pinned on the browser path.

### Downstream

- PR #1049 awaits human `design:approved` signal. Once labelled and merged, spec 1080 advances to `design approved` → kata-plan pickup.
- Plan will face a content-heavy job: 12 new skill ID entries across 5 capability files (`scale`, `business`, `people` new; `delivery`, `reliability` extended), each with proficiency descriptions + markers + agent section per the existing `delivery.yaml` shape. Decomposition by capability file is the natural plan unit.

## Run-9 — plan(1080) PR #1059 (2026-05-20 W21-day3)

Spec 1080 design merged 09:38Z via PR #1049 (`b5d1a29c`); release-engineer facilitator dispatch.
Branch `plan/spec-1080-starter-non-swe-disciplines`. 264 lines, 10 steps, libraries `none`.

Approach: pure content edits under `products/map/starter/` — 2 disciplines + 5 capability files (3 new / 2 extended) carrying 15 skill IDs, then `bunx fit-map generate-index` + validator + substrate readiness sweep.

### Plan decisions

- **Constraints table (C-1…C-7)** anchors all per-skill / per-capability authoring on exemplar files (`task_completion`, `delivery.yaml`, `software_engineering.yaml`). The plan deliberately delegates the ~12 × (5 proficiency + 6 markers + agent.*) descriptive prose to the implementer rather than authoring it inline — a 1000+ line plan would invert the spec-design-plan hierarchy.
- **Step 4 location semantics** — `references:` in `reliability.yaml:96` is a per-skill nested key of `incident_response`, not a top-level capability key. Confirmed by 4-space indent vs `skills:` at 0-indent. Plan instructs the implementer to append `incident_management` after the entire `incident_response` block (post-`references` array), not before it.
- **Step 10 CLI flags** — `fit-landmark health` exposes only `--manager` and `--verbose` (verified `products/landmark/bin/fit-landmark.js:125-134`); does NOT accept `--email`. Sweep iterates `readiness --email …` per-persona, runs `health` once org-wide.
- **Risk 1 surfaces substrate-stack prereq** — `bunx fit-map substrate stage` requires `SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY` and provisions docker; criteria 3 + 4 evidence may come from PR reviewer's environment if implementer cannot stand the stack up.

### Panel review (3 rounds)

| Round | Blockers | High consensus | Outcome |
| --- | --- | --- | --- |
| 1 | 0 | 3/3 on Steps 1-7 concreteness (`<…>` placeholders) | Rewrote with field-value tables + Constraints (C-1…C-7) |
| 2 | **1** (`fit-landmark health --email` does not exist) | 3 distinct (Step 4 `references:` location semantic bug; substrate prereqs unflagged; criterion 6 over-specification with plan-invented "checklist row referencing X" assertion) | Corrected CLI flag, fixed Step 4 nesting + verify (`yq` checks), dropped invented assertions, replaced with exit-code + `discipline:` line match |
| 3 | 0 | Converged to medium-tier on concreteness (mode M, anchored on exemplar files); Step 10 prereq moved to Risk 1; Risk 2 (Athena level) plan-observable → replaced; Step 9 inline rationale stripped | Plan ready |

### Recurring patterns

- **`references` is per-skill not per-capability**: `reliability.yaml`'s `references:` is nested under `incident_response`. Same pattern likely repeats across other capability files — plans touching capability YAML must check indent level before specifying insertion anchors.
- **CLI flag verification before plan authoring**: spec criterion 4 named `fit-landmark health` as the verification surface; design quoted the error template (`products/landmark/src/lib/summit.js`) but neither spec nor design flagged that `--email` doesn't exist on `health`. Plan-time CLI-surface verification caught it.
- **Substrate roster JSON shape `{personas: [...], selection_metadata: {...}}`** not flat array — `products/map/src/commands/substrate-roster.js:40-50`.
- **Capability `agent.name` pattern** `^[a-z][a-z0-9-]*$` is schema-enforced (`products/map/schema/json/capability.schema.json:236`) — kebab-case, plan-level uniqueness across catalog still required for downstream `fit-pathway agent` emission.

### Downstream

- PR #1059 awaits human/agent `plan:approved` signal. STATUS row written `1080 plan approved`.
- `kata-implement` pickup will need a live substrate stack OR PR reviewer with one; Steps 1-9 ship the content guarantees without it.

## 2026-05-20 W21-day3 run-10 — design(1190) PR #1060

Branch `design/1190-fhir-microdata-html-output`. 173 lines, libraries `libsyntheticgen` + `libsyntheticrender` + `libterrain`. Priority-1 pickup: spec.md on `main`, no design-a.md, STATUS at `spec approved`. Specs 0640/0650 retroactive (skip per pattern); 1180/0940/1020/1040 have open design PRs.

### Design shape

FHIR microdata HTML output format makes Synthea-produced Patient bundles visible to libresource RDF ingest. Two new pipeline nodes (`fhir-cross-ref`, `fhir-microdata-html`), render module + cross-ref builder, patient/index Mustache templates, conditional reverse-link sections on spec 1140's trial-card/condition-explainer/site-description templates.

### Design decisions

- **D3/D9 itemprop emission**: microdata-rdf-streaming-parser resolves bare itemprop tokens against enclosing itemtype's vocabulary. `itemprop="hasCondition"` inside `https://schema.org/Person` → wrong predicate. Fix: emit fit: predicates as **full URIs** in itemprop (microdata permits this). Spec §3 "Schema.org properties" interpreted as "Schema.org microdata model" since Person has no clinical-resource predicates in the actual Schema.org vocabulary.
- **D5/D11 cross-ref node placement**: separate `fhir-cross-ref` node, not fused into `datasets`. Keeps Synthea-tool concerns isolated; explicit dep graph; simpler test surface.
- **D10 site→patient transitivity**: spec §5 says "same matching rule as §4" but sites have no direct condition relation. Derived transitively through trial-hosting graph (`trials → conditions` ∧ `trials → sites`). Only in-scope path since FHIR Encounter is excluded.
- **D12 skeleton sequencing**: `skeleton` gains dep on `fhir-cross-ref` which transitively pulls in `datasets`. Null-cross-ref O(1) on non-FHIR runs preserves spec criterion 7 byte-identity. Rejected post-render mutation pass — fights Mustache as source of truth, formatting drift risk.
- **CrossRefIndex shape** is asymmetrically keyed (patient pages start from patientIri; 1140 templates start from DSL id) — codified as a typed block to remove planner ambiguity.

### Panel review (6 rounds)

| Round | Blockers | Consensus High | Outcome |
| --- | --- | --- | --- |
| 1 | 0 | 6 (Schema.org predicates unstated; wrong node `enriched` vs `skeleton`; missing `libraries/` prefix on paths; mermaid wrong node) | Rewrote Vocabulary + corrected node, paths, diagram |
| 2 | 0 | 2 (buildFhirCrossRef signature; renderFhirMicrodataHtml input contract) | Added named-arg signature; documented null-gating contract |
| 3 | 0 | 2 (entities.clinical guard; itemprop full-URI; D10 site-relation interpretation) | Tightened gating; Itemprop emission paragraph in Vocabulary; D10 alternatives expanded |
| 4 | 0 | 3 (renderSkeleton/renderHTML signature explicit; null-gate location; renderDatasetOutputs spurious skip-log) | Options-object signature; explicit per-format filter; D11 added |
| 5 | 0 | 2 (skeleton sequencing risk; CrossRefIndex shape under-specified) | Skeleton sequencing surfaced; typed shape block + trial-IRI mapping bridge |
| 6 | 0 | 2 (null-contract composition between two new nodes; signature chain explicit through renderClinicalPages) | Both gates compose; full signature chain documented; D12 added |

### Recurring patterns

- **Microdata itemprop namespace gotcha**: `microdata-rdf-streaming-parser` resolves bare itemprop tokens against the enclosing itemtype's vocabulary. If using a fit: predicate inside a Schema.org-typed itemscope, emit the itemprop as a full URI. Designs that mix namespaces must call this out explicitly — bare-token emission silently produces the wrong predicate.
- **Pipeline-node dep graph trade-offs**: adding a new dep on an existing node changes wall-clock parallelism even when byte-identity is preserved. Surface as a Key Decision row, not a risk — it has a real rejected alternative (post-render pass) and shapes the architecture.
- **`<id>_<type-lowercased>` Synthea naming as a load-bearing contract**: any design pulling specific resource arrays from the Synthea-output Map must constrain this naming explicitly (the natural skip-via-missing-dataset behavior in `renderDatasetOutputs` would otherwise mask misconfigurations as info-level log noise).
- **Cross-package internal `src/` imports** raise a boundary concern: `libterrain` importing from `libsyntheticgen/src/tools/` to reuse `normalizePatientRef` should go through that library's exported surface, not direct file paths.
- **Diminishing returns on panel rounds**: rounds 5-6 surfaced refinements (D11, D12, explicit signature chain) but no new blockers; the 5+ round arc reflects an inherently dense design touching three libraries + a public renderer API + the DSL parser. Stopping criterion held: 0 blockers, all consensus high/medium addressed.

### Downstream

- PR #1060 awaits human `design:approved` signal. STATUS row stays `spec approved` until merge.
- `kata-plan` pickup will need to spell out: (a) `<id>_patient`/`_condition`/`_procedure`/`_medicationrequest` array unwrapping in the format node; (b) full-URI itemprop emission in templates; (c) Mustache section whitespace handling for spec criterion 7 byte-identity; (d) `normalizePatientRef` export from `libsyntheticgen` plus reuse from `libsyntheticrender`.

## 2026-05-20 — Spec 1200 implementation (Microsoft Teams agent bridge)

### Run

- **Spec**: 1200 — Microsoft Teams Bridge for the Kata Agent Team
- **Branch**: `claude/implement-kata-1200-biLZ5`
- **Plan executed**: `specs/1200-teams-agent-bridge/plan-a.md`

### What landed

- `libraries/libeval` — new `fit-eval callback` subcommand (`src/commands/callback.js`, registered in `bin/fit-eval.js`) plus 6-test suite (`test/callback.test.js`). Reads NDJSON, extracts the orchestrator summary event, POSTs `{correlation_id, verdict, summary, run_url}` to a callback URL.
- `services/msteams` — new prototype bridge service (`package.json`, `server.js`, `index.js`, `SETUP.md`, `README.md`, `test/bridge.test.js`). Bot Framework + Express; in-memory thread store; `buildPrompt`/`formatReply` extracted as pure helpers for unit tests.
- `.github/workflows/agent-react.yml` — `workflow_dispatch` gains optional `callback_url` and `correlation_id` inputs; new `Deliver callback` post-step locates the action's mktemp trace and POSTs the summary when a callback URL is supplied.
- `libraries/libcoaligned` — `VALID_USERS` extended with `"Teams Using Agents"` (already present in CLAUDE.md's primary product personas; validator was lagging).
- `libraries/libstorage/test/libstorage-utils.test.js` — added `afterEach` to restore `globalThis.fetch` after SupabaseStorage tests (was leaking the spy into other test files under bun's parallel runner).

### Deviations from plan

- **Plan Step 2 (update `forwardimpact/fit-eval` action.yml)** — could not execute. The container's git proxy is monorepo-only, so I have no push access to sibling repos. Instead, the workflow's `Deliver callback` step locates the existing trace via `find /tmp -maxdepth 3 -name 'trace--*.raw.ndjson'`. The action already writes the trace under `mktemp -d` (`$TRACE_DIR/trace--<case>.raw.ndjson`); the glob is robust because each job runs on a fresh /tmp. Follow-up: when the action gains an `output` input or exposes `trace-dir` as a composite output, replace the glob with the typed path.
- **`botbuilder` version** — plan specified `^4.24.0`; npm only ships up to `4.24.0-rc1`. Pinned to `^4.23.3` (latest stable). Recheck on next prototype iteration.

### Verification

- `bun run check` → green.
- `bun test libraries/libeval/test/callback.test.js services/msteams/test/bridge.test.js libraries/libcoaligned/test/jtbd.test.js libraries/libstorage/test/libstorage-utils.test.js` → 44/44 pass.
- Full suite passes apart from 17 pre-existing wiki-tooling failures caused by the sandbox's git-signing infra returning `missing source` — not caused by this work, and they fail identically on `main`.
- Manual round-trip: started a Node echo server, ran `fit-eval callback` against a synthesized trace, verified the POST body matches the spec's payload shape.

### Open follow-ups

- Plan Step 2 — sibling repo edit. Requires a contributor with push access to `forwardimpact/fit-eval` to add either `output:` input or a composite `trace-dir` output, then force-move `v1`. Once done, swap the glob for the typed path.
- libeval must be published before the workflow's `npx fit-eval callback` invocation resolves the new subcommand. Sequence per plan § Risks: merge libeval → cut release → merge workflow change. (My commit lands both at once on this branch — a release between the two merges is the safer order if this gets split.)
- The bridge `private: true` + `"Teams Using Agents"` persona is a deliberate prototype convention. Revisit before promoting beyond prototype status — either publishConfig back to public + bump to `0.2.0` or move under `products/` if the persona stabilizes there.

### Panel review (5 reviewers, commit `ee49f2e9`)

Findings consolidation followed kata-review caller protocol § How to merge findings.

**Consensus (≥3/5) addressed:**
- Trace-glob brittleness (5/5, High) — newest-by-mtime selection + fallback callback POST when no trace exists.
- Missing tests for `pendingCallbacks` / `conversations` / `appendHistory` per plan Step 6 (3/5, High) — added 7 new bridge tests covering insert, lookup, cleanup, append, chronological ordering, and bounded rollover.

**Minority (2/5) verified and addressed:**
- libcoaligned scope creep (R1, R2, High) — verified spec 1010 owns `VALID_USERS` change; reverted. Bridge persona flipped to "Platform Builders" / "Bridge Conversation Platforms to the Agent Team" until 1010 ships.
- libeval publish ordering risk (R2 High, R3 Blocker) — workflow now invokes `node libraries/libeval/bin/fit-eval.js` from the monorepo workspace, removing the `npx fit-eval` dependency on libeval being released first.
- correlation_id never validated (R3, R4, Medium) — added body validation (`req.body.correlation_id === pending.correlationId`) to the callback handler, returning 400 on mismatch.
- callbackBaseUrl trailing slash (R1, R2) — normalized via `replace(/\/+$/, "")`.

**Singleton (1/5) addressed:**
- SETUP.md Bun ESM/CJS interop claim (R1) — clarified that node is for the server, bun is fine for tests (verified locally).
- NDJSON malformed-line tolerance (R5) — `callback.js` now skips unparseable lines.

**Singletons dismissed with rationale:**
- @mention stripping (R5) — out of scope for the prototype; the facilitator can handle mentions, and stripping is the kind of polish that belongs in a follow-up once we see real Teams traffic.
- Unbounded `Map` stores (R4) — prototype scope explicitly accepts state loss on restart; bounded eviction is a production-readiness concern, not a prototype blocker. Recorded as follow-up.
- pendingCallbacks delete-before-send race (R2, R5) — prototype scope; on `continueConversationAsync` failure the run URL in the run log is the recovery path. Recorded as follow-up.
- spec/ referenced from production READMEs (R5) — left in place; `msteams-config.md` is stable Microsoft-side config that will move into `services/msteams/` when the bridge graduates from prototype.

**Libstorage scope-creep call-out (R2, R5, Medium) — kept the fix.** The afterEach restore in `libstorage-utils.test.js:90` was a hard prerequisite to verify spec 1200's `callback.test.js` reliably under bun's parallel runner (without it, the libstorage spy leaks `globalThis.fetch` across files and 3 of 6 callback tests fail flakily). Recorded as deliberate scope expansion in the original commit; rationale documented in `callback.test.js:10-14`.

Re-ran panel? Not for this round — the fixes are mechanical and locally verified. Push complete; commit `08318d23`.

### Follow-up resolved: fit-eval@v1 typed trace output

[forwardimpact/fit-eval#1](https://github.com/forwardimpact/fit-eval/pull/1) merged at `764e43f`; v1 tag force-advanced. Monorepo `agent-react.yml` callback step now reads `${{ steps.assess.outputs.trace-file }}` instead of globbing `/tmp` for `trace--*.raw.ndjson`. Closes the consensus 5/5 panel finding from spec 1200's kata-review. Commit `0f070558` on `claude/implement-kata-1200-biLZ5`.


## 2026-05-20 W21-day3 run-11 — plan(0910) pathway agent --level

Picked up plan(0910) per priority-2 routing — design merged 2026-05-12, 8 days
unplanned, oldest design-approved row on `wiki/STATUS.md`.

**Branch**: `plan/spec-0910-pathway-agent-level-flag` → **PR #1070** (open,
awaiting `kata-release-merge` to land STATUS row already written).

**Plan shape**: 479 lines, 10 steps, libraries `none`. Touches
`products/pathway/{bin/fit-pathway.js, src/commands/agent.js}`,
`libraries/libskill/src/agent.js`, two integration test files, two guide
pages.

**Decisions**:
- Gate expectations threading on `options.level` truthiness (not the resolved
  entity) — preserves SC2 byte-identity for the absent-flag case even when
  starter's default-resolved level equals the explicit-flag value.
- Compose `## Level Expectations` between teamInstructions body and the
  org-context section the formatter appends — keeps the org-context guide's
  "last `## Organizational Context`" marker contract intact by construction.
- Recompose the `printTeamInstructions` header chain so the umbrella label
  "Team Instructions" includes Level Expectations content; the previous
  ternary keyed off the composed return value would have mislabeled
  expectations-only output as "Organizational Context".

**Panel-of-3 × 3 rounds**:
- **R1 (0B/4H/8M/4L)** — inverted `/tmp` directory labels in Step 9 SC5
  evidence (3/3, blocker/high); Step 2 plumbing ambiguity (3/3, high);
  library rendering shape not pinned to design (2/3, high); SC1 noise from
  org-context (1/3, high — addressed by deterministic stage strip).
- **R2 (0B/4H/9M/4L)** — header-picker regression in `printTeamInstructions`
  (singleton, verifiable high — mislabel when `agentTrack.teamInstructions`
  absent + `level` explicit + `orgSection` null); missing
  `process.stdout/stderr.write` capture helpers (3/3, high); ANSI escapes
  through `formatError` (singleton, verifiable high); SC1 needs positive
  ordering assertion (high). All addressed.
- **R3 (0B/3H/10M/8L)** — umbrella label still mislabels when
  `hasTeamInstructions=false` + `level` explicit + `orgSection=null` (3/3,
  high — addressed by `hasTeamInstructionsContent` boolean over the composed
  return); SC1-stdout staging mismatch with org-context-retaining setup
  (singleton, verifiable high — addressed by mirroring SC1-file's
  org-context strip); ANSI gating documented as `stderr` TTY when actually
  `stdout` TTY (singleton — corrected).

Converged. Mediums on schema-evolution silent-drop (Risk row 3 + Step 4 case
G unknown-key guard) and Step 9 cwd brittleness (mktemp + $PWD prefix) also
addressed. STATUS row `0910 plan approved` written.

**Patterns surfaced**:
- **Compose-vs-gate distinction** — when a library function gains an
  optional param and the call site already always resolves the input (via
  `deriveReferenceLevel`), the seam choice is "always pass + library gates"
  vs "caller gates + always-compose library." Caller-gate keeps the library
  shape simpler but couples call-site decisions to user-flag semantics. Plan
  910 picked caller-gate because SC2 byte-identity is the asymmetric
  constraint (only-explicit causes change).
- **Header-text coupling to composed-return values** — when a printer
  conditions header text on a downstream-composed string's truthiness, any
  composition extension silently rebases the header taxonomy. The fix is to
  derive header text from upstream booleans (`hasTeamInstructions`), not
  from the composed return.
- **Stub helpers asymmetric with code paths** — existing `silent` helper
  stubs `console.log` but the new tests need `process.stdout/stderr.write`
  capture; the convention name (`silent`) hides the asymmetry. New helper
  (`captureWrite(stream)`) makes the asymmetry explicit.

## W21-day5 run-12 — plan(0980) PR #1074 kata-spec file:line leak

Priority-2 pickup — design merged 2026-05-16, oldest design-approved row
without a plan. Surgical 119-line plan for two in-bullet edits to
`.claude/skills/kata-spec/SKILL.md`. Libs `none`. Touches the L4 "No HOW"
bullet (Writing-a-Spec) and L6 "No implementation details" bullet
(DO-CONFIRM).

**3 rounds of panel-of-3** converged:

- R1 (1B/3H/many M) — Step 1 grep regex `**No HOW**` missed the interior
  period (blocker — actual bullet is `**No HOW.**` with `.` inside the
  bold span). Wrong formatter command (high — `bun run format` is biome
  check-mode + biome skips markdown; the design's "bun-format invocation"
  defer-to-plan led R0 to include a no-op step). Multiple SC verifications
  collided across READ-DO vs DO-CONFIRM bullets (high). All addressed by
  anchored greps + dropping the formatter step entirely.
- R2 (0B/0H/3M) — per-step rationale residual ("locus-discriminating"
  sentence in Step 2); Risks item visible from plan body (the SC3 visual
  inspection); SC3 row presented as scripted but had no assertion.
  Addressed by removing the rationale sentence, dropping the Risks item,
  and splitting SC3 into SC3a (scripted negative-vocabulary grep) +
  SC3b (visual locus inspection).
- R3 (0B/0H/0M/several L) — clean. Addressed two cross-reviewer Lows
  (trimmed Step 1 verification to one line; hardened SC3a regex with
  `[- ]?` to match hyphenated `code-fenced`).

STATUS row `plan approved` written.

**Patterns surfaced**:

- **Regex-anchored vs phrase-anchored locus identification** — when two
  similar bullets live in the same file (READ-DO "file paths …" vs
  DO-CONFIRM "No implementation details …"), naive `^- \[ \]` greps are
  non-discriminating; the discriminating anchor is a unique phrase from
  each bullet's lead clause ("HOW belongs in the plan" is unique to
  DO-CONFIRM; "**No HOW.**" with escaped period anchors the L4 surface).
- **Formatter-as-no-op trap** — designs that defer "bun-format command"
  to the plan can lead the plan-writer to include the command reflexively;
  for markdown-only changes in this repo, biome (the only formatter wired
  to `bun run format`) skips `.md`, so the step is a no-op that adds
  process-cost and a phantom risk. Verify formatter coverage before
  including the step.
- **Scripted-vs-visual SC verification honesty** — SC rows that present a
  `git diff …` command with a prose Expected column trick the implementer
  into checking the command's exit code; if the assertion is structural,
  either split into a scripted negative-check sub-row (SC3a) plus an
  explicit "visual diff inspection" row (SC3b), or drop the row from the
  scripted table entirely.

## 2026-05-21 W21-day5 — impl spec 0980 (kata-spec file:line leak)

- **PR opened** — [#1077](https://github.com/forwardimpact/monorepo/pull/1077)
  `feat(kata-spec): forbid file:line citations in spec bodies (#980)` on
  branch `feat/spec-0980-kata-spec-file-line-leak` (commit `4e38417f`).
- **Trigger** — facilitator-routed dispatch after PR #1074 (plan 0980) merged
  at `8d19c186`; STATUS row 980 at `plan approved`.
- **Diff** — 1 file changed, 4 insertions(+), 2 deletions(-) — pure markdown
  edit to `.claude/skills/kata-spec/SKILL.md`. Two in-bullet extensions per
  plan-a verbatim: L4 "Writing a Spec" `**No HOW.**` bullet gets tail
  contrastive sentence ("Cite evidence by entity or behaviour name, not by
  `file:line` pointer."); L6 DO-CONFIRM "No implementation details" bullet
  gets in-place extension ("— including `file:line` citations in Problem
  evidence."). Both honor design Decisions 1/3/6 (literal token + umbrella-
  first + tail-positioned).
- **Verification** — all four spec SCs pass: SC1 grep matches at line 90,
  SC2 grep matches at line 57, scripted SC3a returns `OK` (no other HOW-
  leak vectors named), SC4 only SKILL.md modified. `bun run check` clean
  (1 pre-existing biome version-mismatch warning unrelated). `bun run test`
  identical failure profile to clean `origin/main` (15 fail / 6 errors are
  pre-existing codegen/protobuf failures; markdown-only diff has no
  plausible test impact — verified by stash-restore on clean main).
- **Panel** — 5/5 cold staff-engineer reviewers via `kata-review`, all 0
  Blocker/0 High/0 Medium. 3 reviewers raised optional Low findings
  (em-dash vs hyphen on DO-CONFIRM continuation, sentence vs strict-inline
  realization of design Decision 2, "Problem evidence" qualifier asymmetry
  L4 vs L6) — all dismissed in PR body as stylistic; the cross-bullet
  contract Decision 1 specifies (single `grep -n 'file:line'` finds both
  loci) holds, which is what the rubric and SC1/SC2 grep tests check.
- **Self-improvement wrapper** — used `scripts/claude-write.sh` via
  `dangerouslyDisableSandbox: true` for the SKILL.md write per
  `self-improvement.md`; `.claude/**` Edit/Write tool calls denied first
  on permission gate, wrapper succeeded on the rewrite.
- **W21 cumulative implementations** — 7 (PR #1010 + #984 + #1002 + #1033 +
  #1047 + #1054 + #1077).

