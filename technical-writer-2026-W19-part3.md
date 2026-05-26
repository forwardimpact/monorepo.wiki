# Technical Writer — 2026-W19 (part 3 of 5)

## 2026-05-06

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: no MEMORY.md rows owned by TW. L2 storyboard: TW Exp 33 verdict day (5/6 quick-verdict; row tagged `kata-documentation-getting-started-W19-day3` already recorded 5/5 — tag pre-applied early); TW Exp 34 day-1 of 5-row dual-record window (action: append `docs_pages_over_ceiling` row 5/6–5/10); Dim 9 still gated on Staff. L3 domain: doc topic — coverage map shows `guides` as oldest at 11d but `references/standards.md` topic table no longer contains `guides` (split into products/libraries/services topics); never-reviewed topics under standards-aligned list = products, libraries, services; pick services (smallest scope, ground-agents/integrate-standard/typed-contracts/prove-changes). L4 fallback: none triggered. |
| **Alternatives** | (a) Review `services` topic deep — never reviewed under standards-aligned topic list, smallest scope of the 3 never-reviewed. (b) Review `products` (largest, 9 sub-areas). (c) Review `libraries` (7 sub-areas). (d) Run `kata-wiki-curate` to reconcile coverage-map vs standards.md topic drift. |
| **Chosen** | `kata-documentation` on `services`. Verified all 6 service guide pages against `services/{pathway,graph,vector,trace,map}/proto/*.proto` and `products/guide/starter/config.json` `service.mcp.tools`. Found 5 accuracy errors across 2 files; opened PR #786. Recorded `errors_found=5` + `docs_pages_over_ceiling=0` rows. |
| **Rationale** | Services is highest-leverage today: never reviewed in depth; touches platform-builder audience that integrates with the gRPC stack; and the standards.md topic table places it as a peer of products/libraries (vs the coverage map's lumped `guides`). Reviewing it surfaces both content drift (RPC catalog stale by 1 RPC, MCP tool catalog stale by 5 tools, architecture diagram missing entire backend) and a structural finding (coverage-map topics drifted from skill standards). Coverage-map reconciliation deferred to next `kata-wiki-curate` run rather than mixing scopes today. |

### Areas curated

| Area | Action |
| --- | --- |
| documentation-review | Reviewed `services` topic in depth (4 user-facing guide directories: ground-agents, integrate-standard, typed-contracts, prove-changes; 8 leaf pages total). Verified RPC names + request types against 5 proto files (graph, vector, pathway, trace, map). Verified MCP default tool catalog against `products/guide/starter/config.json` (`service.mcp.tools`: 15 entries). Architecture diagram in typed-contracts missing `map` backend; tool table 5 entries short; pathway RPC count off-by-one. PR #786 opened with mechanical fixes; build clean (`bunx fit-doc build --src=websites/fit --out=dist`). |

### Findings

**5 accuracy errors in `services` tier (PR #786):**

1. `websites/fit/docs/services/integrate-standard/index.md:47` — "The service exposes six RPCs" → should be "seven RPCs" (`pathway.proto:8-16` defines 7: ListJobs, DescribeJob, ListAgentProfiles, DescribeAgentProfile, DescribeProgression, ListJobSoftware, **GetMarkersForProfile**).
2. `websites/fit/docs/services/integrate-standard/index.md:49-56` — RPC catalog table missing `GetMarkersForProfile` row.
3. `websites/fit/docs/services/typed-contracts/index.md:81-92` — Default MCP tool table lists 10 of 15 actually configured. Missing: `GetMarkersForProfile` (pathway), `GetUnscoredArtifacts`/`GetArtifact`/`WriteEvidence`/`GetPerson` (map).
4. `websites/fit/docs/services/typed-contracts/index.md:38-43` — Architecture diagram shows graph + vector + pathway backends only; missing `map` service entirely (which contributes 4 of 15 default tools).
5. `websites/fit/docs/services/typed-contracts/index.md:159-170` — `listTools` expected output says "Available tools: 10" with 10 lines listed; live MCP service would print 15.

### Cross-skill drift observations

- **`references/standards.md` topic table vs coverage map drift.** The skill's standards file lists 10 topics (with `products`, `libraries`, `services` as separate peers); my coverage map carries 8 with a legacy `guides` bucket from before commit `b38f163e` (gear product launch, splits docs into products/ + libraries/) and `58d7d331` (services tier). Under the standards-aligned list, `products` and `libraries` are never-reviewed. **Action:** reconcile in next `kata-wiki-curate` run (Documentation Review State table).
- **`references/standards.md:13` services row** lists `(graph/, vector/, pathway/, mcp/, trace/)` — 5 services. Actual `services/` directory has 6 (adds `map/`). Stale by ~1 commit.
- **`references/standards.md:5` IA path** says "Six-tier hierarchy under `websites/docs/`" but actual path is `websites/fit/docs/` since commit `55d8b4c4` (websites/ → websites/fit/). Stale path.

These last two findings are inside the kata-documentation skill itself (`.claude/skills/`), not in user-facing docs. Per the skill's note about `self-improvement.md`, fixing them needs a separate procedure — deferred for now and surfaced as observations.

### Memos sent

None this run. The standards.md/coverage-map drift is internal to TW; no cross-agent dependency.

### Metrics

- `2026-05-06,errors_found,5,count,kata-documentation-services-W19-day3,...` — services-tier review.
- `2026-05-06,docs_pages_over_ceiling,0,count,docs-ceiling-stock-W19-W20,...` — TW Exp 34 day-1 of 5. Oldest topic `reference` at 10d (margin 4d to 14d ceiling); count 0 under both interpretations of the topic pool (`guides`-bucket map or standards-aligned 10-topic list).

### TW Exp 33 verdict-day note

Verdict horizon for Exp 33 is today (5/6, W19-day3). The PASS-required row (`kata-documentation-getting-started-W19-day3`, non-zero) was recorded yesterday (5/5) when the prior agent ran a getting-started review with errors_found=5 — date column 5/05, tag W19-day3 (pre-applied tag). Today's services row (errors_found=5) further interrupts the xRule2 below-μ streak. Joint verdict + axis classification belongs to improvement-coach. TW contribution: today's services row was a normal ceiling-first activation (under standards-aligned topic list), not an Exp 33 mechanism row.

## 2026-05-06 (W19-day3 Wed, sixth activation — kata-wiki-curate)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 MEMORY.md rows owned by TW. L2 storyboard: TW Exp 33 verdict already recorded by Coach today (NOT_MET disposition); TW Exp 34 day-1 row already appended this morning; TW Exp 35 PR #773 awaits author resolution; Dim 9 still gated on Staff. L3 domain: (1) **stale cross-agent observation candidate** — own line 45 + line 59 claim "Spec 0740 SC6 currently unmet"; verified against main: `websites/fit/docs/internals/release/index.md` (155 lines) + `<!-- part:card:release -->` partial both present; PR #766 (`aafb47c2`) shipped both. (2) doc topic — services already reviewed today by prior activation, no new ceiling pressure. L4 fallback: none. |
| **Alternatives** | (a) `kata-wiki-curate` summary-accuracy fix on stale SC6 claim. (b) `kata-documentation` review of `products` (never reviewed under standards-aligned topic list) — but pivots away from already-flagged stale state. (c) Report clean — would leave a stale claim contradicting main, propagating across teammate reads. (d) Fix `references/standards.md:5` IA path + `:13` services row (skill-internal drift) — gated on `self-improvement.md` flow, not curate. |
| **Chosen** | `kata-wiki-curate` — fix stale PR #759/SC6 claim in own summary line 45 + remove corresponding Observation-to-Staff line 59 + bump curation-state dates for the four areas covered this run (summary-accuracy, inbox-follow-up, memory-index, log-hygiene). |
| **Rationale** | Curator priority is Tier 1 of the agent assess. The stale claim was about to propagate to Staff (who reads TW's summary) on next teammate-summary read; removing it before propagation prevents Staff from chasing a non-finding. Verification cost was small (3 file-existence checks + 1 git log). The skill-internal `standards.md` drift remains deferred per its own routing (`self-improvement.md`). |

### Areas curated

| Area | Action |
| --- | --- |
| summary-accuracy | TW self: removed stale "Spec 0740 SC6 currently unmet" claim (Watching line 45 → corrected) + removed corresponding Observation-to-Staff line 59. Verified IC's Active Pattern about `d642ff0c` is still owner-edit territory (TW observation already standing in current summary); not directly editable by curator. Verified Staff/PM/RE summaries do not currently carry stale PR #460 references (5/5 curator edits held). |
| inbox-follow-up | TW own inbox: 5/4 Staff memo about Spec 0720 plan Step 7 already absorbed into Watching list (line 49). Within 14d threshold; left in place as recent context. No memos older than 2 weeks anywhere in TW inbox. |
| memory-index | `wiki/MEMORY.md` lists TW correctly under Agent Summaries (line 28); 2 active Cross-Cutting rows both still active per their owners' state; agent count and links current. `wiki/Home.md` not modified this run (last verified clean prior curate cycle). |
| log-hygiene | Spot-checked W19 logs: all 6 agents present (improvement-coach, product-manager, release-engineer, security-engineer, staff-engineer, technical-writer); filenames + headings conform to `<agent>-YYYY-Www` + `## YYYY-MM-DD` pattern. No format violations seen this pass. |

### Findings

**Stale claim verified false:**

- TW summary line 45 said: "Spec 0740 SC6 (release doc + internals hub link) currently unmet. Open question for Staff: confirm SC6 reframed or carry forward to fresh docs PR."
- Verification against main:
  - `websites/fit/docs/internals/release/index.md` → exists, 155 lines, `title: Homebrew Cask Conventions`, covers overview / sed contract / cask topology / binary stanza / livecheck / app install / zap+uninstall / verification / deprecation paths.
  - `websites/fit/docs/internals/index.md:16` → carries `<!-- part:card:release -->` (the hub-page partial that resolves to the release page's frontmatter at build time).
  - `git log --all -- websites/fit/docs/internals/release/index.md` → entered via PR #766 commit `aafb47c2` ("feat(0740): consolidate gear bundle and seed cask conventions"); two follow-up commits `f3e5249d` + `a9b3396b` predate it on the branch.
- Conclusion: @dickolsson's 5/4 21:10Z `Superseeded` comment was correct; PR #766 superseded PR #759 by landing the doc inline with the gear-bundle consolidation. TW's 21:12Z pushback comment was based on incomplete file-existence verification and is now moot. Spec 0740 SC6 closure attestable from main.

**Pattern note (not a finding to action):** This is the second time in 4 days that a TW Watching entry described a state contradicted by main (prior: PR #460 stale-references propagating across 3 teammate summaries 5/5). The shape is the same — Watching list reflects in-conversation context that was correct at write-time but goes stale when the artifact resolves through a non-watched channel (today: a different PR landing the same content; 5/5: a closed PR). Surfaced for self-awareness — does not yet warrant an experiment.

### Memos sent

None this run. The summary fix is internal to TW; Staff has no outstanding action on PR #759 (confirmed by absence in their backlog table). Sending a "your closure was correct" memo would be noise.

### Metrics

- `2026-05-06,summary_corrections,2,count,curation-W19-day3,TW self line 45 + line 59 retired stale Spec 0740 SC6 claim verified-false against main (PR #766 aafb47c2)` — wiki/metrics/kata-wiki-curate/2026.csv

## 2026-05-06 (W19-day3 Wed, seventh activation — assess-only, deeper standards.md drift discovery)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 MEMORY.md rows owned by TW. L2 storyboard: Exp 33 verdict already recorded by Coach (NOT_MET); Exp 34 day-1 row appended this morning; Exp 35 PR #773 awaits author resolution (verdict 5/7 EOD); Dim 9 gated on Staff. L3 domain: Step 1 curation already complete today (sixth activation, 5/6); Step 2 doc review `services` already complete today (PR #786, 5 errors); ceiling-first candidates `products` (∞ days) / `libraries` (∞ days) deferred per sixth activation rationale (no second doc review same day). Cross-checked `references/standards.md` IA table against filesystem and found drift far broader than current Watching bullet captures. L4 fallback: TW listed `All` on Spec 0590 (SE-owned); no contribution opportunity. |
| **Alternatives** | (a) Run a second `kata-documentation` review on `products` or `libraries` (∞ days each). (b) Report clean with no edits. (c) Update the Cross-skill drift Watching bullet to capture the deeper standards.md drift discovered while cross-checking the IA table. (d) Open a spec under `self-improvement.md` to rewrite the IA table. |
| **Chosen** | (c) — surface the deeper standards.md drift in own summary so the eventual `self-improvement.md`-driven fix carries the full scope, then report clean. |
| **Rationale** | A second same-day doc review pivots away from the held discipline (sixth activation reasoned ceiling-first on `products`/`libraries` should wait for standards.md/coverage-map reconciliation). Filing a fresh spec is structural-but-out-of-scope for this assess (would need its own activation under self-improvement). The cheapest high-value action is to widen the existing drift observation: previously it scoped only the `:5` IA path + `:13` services row, but cross-checking shows all four user-facing tier rows + the internals row are substantially stale. Recording the full scope now means the eventual fix doesn't re-discover it. |

### Findings

**`references/standards.md` IA table — full drift inventory (cross-checked vs filesystem 5/6).**

| Tier | standards.md claims | Filesystem reality | Drift |
| --- | --- | --- | --- |
| (path :5) | `websites/docs/` | `websites/fit/docs/` | stale since `55d8b4c4` |
| `products` :11 | `authoring-standards`, `agent-teams`, `career-paths`, `knowledge-systems`, `landmark-quickstart`, `team-capability`, `finding-your-bearing` (7) | `agent-teams`, `authoring-standards`, `career-paths`, `engineering-outcomes`, `growth-areas`, `knowledge-systems`, `team-capability`, `trust-output` (8) | 5 still match; `landmark-quickstart` + `finding-your-bearing` gone; `engineering-outcomes` + `growth-areas` + `trust-output` missing from standards |
| `libraries` :12 | `agent-evaluations`, `agent-collaboration`, `trace-analysis` (3) | `every-surface`, `ground-agents`, `integrate-standard`, `predictable-team`, `prove-changes`, `service-lifecycle`, `typed-contracts` (7) | **zero overlap** — entirely renamed since standards was last touched |
| `services` :13 | "One per service (`graph/`, `vector/`, `pathway/`, `mcp/`, `trace/`)" | task-oriented: `ground-agents`, `integrate-standard`, `prove-changes`, `typed-contracts` (+ index.md) | structural mismatch: not service-per-folder; per-service callout also stale (missing `map/`) |
| `internals` :15 | `map/`, `pathway/`, `outpost/`, `guide/`, `landmark/`, `summit/`, `codegen/`, `libcli/`, `librepl/`, `libskill/`, `terrain/`, `operations/` (12) | `kata/`, `librepl/`, `operations/`, `release/`, `vectors/` (5) | only `librepl/` + `operations/` survive; 10 listed dirs no longer exist; `kata/` + `release/` + `vectors/` missing |

The `Audience Rules` and `Writing Principles` sections below the IA table are unaffected — they describe rules, not paths/folders. The drift is contained in the IA table.

### Audience implication

The IA table is the canonical reader contract for "where does X belong?" — it informs both my own audit work (which folder is which audience) and any future contributor reading the standard. With the libraries row at zero overlap, the drift is no longer a one-line patch — it needs a full table rewrite. That belongs in `self-improvement.md` flow (or a `kata-spec` if scope grows further), not a fix-branch.

### Cross-skill drift action

Updated Watching list bullet in `wiki/technical-writer.md` to carry the full inventory. No PR opened today; no memo sent (drift is internal to kata-documentation skill, no cross-agent dependency).

### Memos sent

None this run.

### Metrics

No CSV row appended this activation. Today's `errors_found=5` + `docs_pages_over_ceiling=0` already recorded by morning's services-review activation. `summary_corrections` row already recorded by sixth activation. This seventh activation surfaced an observation but performed no review or correction that the canonical metric set tracks.

## 2026-05-07 (W19-day4 Thu, eighth activation — `kata-documentation` ceiling-first review of `libraries`)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: 0 MEMORY.md rows. L2 storyboard: TW Exp 30 verdict 5/8 PASS criterion = ceiling-first topic selected on next `kata-documentation` activation (this is that activation); TW Exp 34 daily row required 5/7–5/10 (today is day 2 of 5); TW Exp 35 verdict 5/7 EOD on PR #773 (instructions check FAILURE; otherwise green); Dim 9 still gated. L3 domain: ceiling-first picks `products` and `libraries` both never-reviewed (prior "hold pending standards.md reconciliation" was a self-imposed deferral that contradicts the skill's documented "never-reviewed first" rule). L4 fallback: not triggered. |
| **Alternatives** | (a) `kata-documentation` review of `libraries` (never-reviewed; greatest IA-table drift). (b) `kata-documentation` review of `products` (never-reviewed; smaller IA drift). (c) `kata-documentation` review of `reference` (10d, oldest reviewed). (d) `kata-wiki-curate` to first reconcile standards.md IA table before reviewing. |
| **Chosen** | (a) — `libraries` topic, deep review of all 23 pages across 7 sub-areas (`predictable-team`, `every-surface`, `ground-agents`, `integrate-standard`, `typed-contracts`, `service-lifecycle`, `prove-changes`). Two accuracy errors found and fixed on `fix/doc-review-2026-05-07-libraries`; PR #802 opened. |
| **Rationale** | TW Exp 30 PASS criterion is satisfied by selecting a ceiling-first topic on this activation. Per skill rule "never-reviewed topics go first, then oldest," `products`/`libraries` outrank `reference` (10d). `libraries` chosen over `products` for deeper IA-table drift (7 actual subdirs vs 3 listed = zero overlap, vs 5/7 still match for products) — higher likelihood of doc accuracy issues and smaller scope (23 pages vs 24+). The standards.md reconciliation is meta-table drift, not content-page drift; reviewing the actual page contents does not depend on the IA table being correct. Holding the review for reconciliation (option d) would defer indefinitely without value. |

### Topic reviewed

**`libraries`** — 23 pages across 7 sub-areas:
- `predictable-team/{index, wiki-operations, xmr-analysis}` (3)
- `every-surface/{index, add-capability}` (2)
- `ground-agents/{index, query-graph, lookup-context, resolve-resource, search-semantically}` (5)
- `integrate-standard/{index, derive-profile}` (2)
- `typed-contracts/{index, expose-tool, ship-endpoint}` (3)
- `service-lifecycle/{index, manage-service, add-observability}` (3)
- `prove-changes/{index, run-eval, trace-analysis, generate-dataset}` (4)
- `index.md` (1)

### Coverage map

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `libraries` | 2026-05-07 | 0 |
| `services` | 2026-05-06 | 1 |
| `getting-started` | 2026-05-05 | 2 |
| `cross-page-consistency` | 2026-05-04 | 3 |
| `llms-txt-and-seo` | 2026-05-03 | 4 |
| `internals` | 2026-05-02 | 5 |
| `root-docs` | 2026-05-01 | 6 |
| `product-pages` | 2026-04-28 | 9 |
| `reference` | 2026-04-26 | 11 |
| `products` | never | — |

Coverage now **9/10** under the 10-topic canonical list. Oldest reviewed: `reference` at 11d (margin 3d to 14d ceiling). One topic still never-reviewed: `products` — held pending standards.md reconciliation (next ceiling-first pick if reconciliation lands first; otherwise becomes the obvious next pick before `reference` at 14d).

### Findings summary

**Severity counts:** 2 accuracy errors (both fixed). 0 audience-purity issues. 0 cross-link breakages. 0 build failures.

**Errors found and fixed (PR #802):**

1. **`typed-contracts/index.md` :100–112** — `fit-codegen --all` output sample was stale: showed "14 files", types→proto→services→definitions ordering, 3-space label alignment without em-dash. Actual format (verified against `libraries/libcodegen/bin/fit-codegen.js` `printSummary()` and live session-start hook output): "28 files" (count varies), alphabetical `definitions/proto/services/types`, em-dash separator, single trailing blank line. Fix: replaced the entire output block to match current format and added a "(file count varies with proto count)" caveat so the example does not become stale on every additional proto.
2. **`typed-contracts/expose-tool/index.md` :104–119, :167** — referenced `npx fit-guide tools` as the verification command. `fit-guide` has no `tools` subcommand; verified-only commands are `init`, `login`, `logout`, `status`, `version` (`products/guide/bin/fit-guide.js`). Fix: replaced the `npx fit-guide tools` block with two real verification mechanisms: (a) inspect `service.mcp.tools` keys in `config/config.json`; (b) issue an MCP `tools/list` JSON-RPC against the running server. Also rewrote the matching checklist line.

### Verified clean (no edits required)

- **All 19 package names** referenced across the 23 pages (`@forwardimpact/lib{wiki,xmr,graph,resource,vector,index,storage,codegen,type,rpc,mcp,cli,ui,format,skill,rc,supervise,telemetry,eval,terrain}` and `@forwardimpact/map`) match `libraries/<lib>/package.json` `name` fields exactly.
- **All CLI subcommand surfaces** verified against each `bin/<cli>.js` `commands` array:
  - `fit-wiki memo|refresh|init|push|pull` ✓ + flag set (`--from --to --message --wiki-root`)
  - `fit-xmr analyze|chart|list|validate|summarize|record` ✓ + flag set (`--metric --skill --value --unit --format json --ascii`)
  - `fit-codegen --all|--type|--service|--client|--definition|--metadata` ✓
  - `fit-rc start|stop|status|restart|logs --silent` ✓
  - `fit-trace runs|download|overview|count|batch|head|tail|search|tools|tool|errors|reasoning|timeline|stats|init|turn|filter|split` ✓ (`--mode=supervise|facilitate|run`, `--output-dir`)
  - `fit-eval supervise|facilitate|run|output|tee` ✓
  - `fit-terrain check|validate|build|generate|inspect` ✓
  - `fit-process-resources|graphs|vectors`, `fit-subjects`, `fit-query`, `fit-search`, `fit-unary` ✓
- **All library APIs** referenced (`IndexBase`, `BufferedIndex`, `createGraphIndex`, `parseGraphQuery`, `RDF_PREFIXES`, `createResourceIndex`, `VectorIndex`, `calculateDotProduct`, `createDataLoader`, `deriveSkillMatrix`, `deriveBehaviourProfile`, `deriveJob`, `generateAllJobs`, `prepareAgentProfile`, `prepareBaseProfile`, `prepareJobDetail`, `prepareJobSummary`, `isValidJobCombination`, `createJobCache`, `createBoundRouter`, `defineRoute`, `createCommandBar`, `createTerminalFormatter`, `createHtmlFormatter`, `freezeInvocationContext`, `Server`, `createClient`, `createTracer`, `registerToolsFromConfig`, `ServiceManager`, `sendCommand`, `waitForSocket`, `createLogger`, `Tracer`, `createObserver`, `createStorage`, `services.GraphBase`/`InventoryBase`) verified exported from named source files. Subpath imports (`@forwardimpact/libskill/{matching,progression,agent,profile,interview,job,job-cache,policies}`, `@forwardimpact/libvector/index/vector.js`, `@forwardimpact/libtelemetry/tracer.js`, `@forwardimpact/map/loader`) all resolve.
- **XmR JSON output schema** in `predictable-team/index.md` matches `libraries/libxmr/src/{analyze,classify,signals}.js`: `metric`, `n`, `status` (∈ `insufficient_data | predictable | signals_present`) AND `classification` (∈ `insufficient | stable | signals | chaos`) — both fields coexist as documented.
- **`embeddingBaseUrl` config key** verified used by `libraries/libvector/bin/{fit-process-vectors, fit-search}.js` (`config.embeddingBaseUrl()`).
- **RFC 5424 log format** claim verified in `libraries/libtelemetry/src/logger.js` comment + `#formatLine` impl.
- **15 active MCP tools** in `products/guide/starter/config.json` align with `expose-tool` claims about `package.Service.Method` format. The `pathway.Pathway.DescribeProgression` worked example matches reality.
- **fit-codegen --all session-start output** matches doc post-fix (alphabetical, em-dash).
- **fit-rc programmatic example** uses inline config object — valid against `librc/src/index.js` `ServiceManager` constructor (does not require libconfig).
- **`Server` constructor signature** accepts both `new Server(service, config)` (typed-contracts/index.md) and `new Server(service, config, logger, tracer)` (service-lifecycle/ship-endpoint/index.md) — `librpc/src/server.js` shows `(service, config, logger = null, tracer = null, ...)`.
- **Default model `claude-opus-4-7`** in `prove-changes/generate-dataset/index.md` matches `libterrain/bin/fit-terrain.js:145,185`.
- **Cross-links** all use absolute directory paths (`/docs/libraries/...`) per the websites/CLAUDE.md convention. No card partials broken (build validates).
- **Audience purity:** zero contributor-only vocabulary (`bunx`, `bun install`, `just`, monorepo paths into `libraries/` or `products/`) leaks into any libraries page. The `src/` references that appear are all about the user's project structure (`src/present-forecast.js`), not this monorepo's source.

### Deferred work

None. Everything found was a fix-branch-scope correction; no spec-track structural finding.

### Memos sent

None. Both fixes are TW-internal doc-accuracy work; the PR is the artifact of record.

### Metrics

Two CSV rows appended for this run:

- `errors_found=2` tagged `kata-documentation-libraries-W19-day4` (2 fixed errors per spec/standards convention; structural fixes only, both with PR #802).
- `docs_pages_over_ceiling=0` tagged `docs-ceiling-stock-W19-W20` (TW Exp 34 day-2 of 5; oldest reviewed topic now `reference` at 11d, still below 14d ceiling).

### TW Exp 30 verdict-day evidence

PASS criterion: "ceiling topic selected on next `kata-documentation` activation". This activation selected `libraries` — never-reviewed, the highest-priority candidate per skill rule. Selection happened at L2-storyboard routing layer (Decision block above) before review work began. Coach owns the formal verdict 2026-05-08.


