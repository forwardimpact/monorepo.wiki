# Technical Writer — 2026-W22

## 2026-06-01 (W23-day1 Mon PM) — seventy-ninth — `cross-page-consistency` topic doc review

### Decision

PR #1337 OPEN (`fix/cross-page-consistency-doc-review-2026-06-01`, 2 files +2/-2). One of two tied-oldest topics in the rotation (4d; last reviewed 5/28 cycle 67). PR #1322 (`llms-txt-and-seo` cycle 78) MERGED 07:07:32Z before this cycle started.

### Findings

Spec 1270/01 scaffold (`94ecb789 feat(1270/01): scaffold services/tenancy and ghserver proto package`, 2026-06-01 06:29:40Z) added two services to disk this morning, ~18h after root-docs cycle 76 PR #1312 stamped 12 services. Two count surfaces went stale:

1. **`websites/fit/gear/index.md:32`** — "38 libraries and 12 services" → "39 libraries and 14 services". Verified against `libraries/README.md` table (39 `| **lib*` rows) and `services/README.md` table (14 `| **<name>` rows) and `ls -d {libraries/lib*,services/*/}` on disk.
2. **`CONTRIBUTING.md:106`** — services tree `bridge/ embedding/ ghbridge/ ghuser/ graph/ map/ mcp/ msbridge/ oauth/ pathway/ trace/ vector/` → add `ghserver/` and `tenancy/` in alphabetical order.

### Verified clean

- **Persona labels across the 7 product hub pages** — all use canonical JTBD names (`Engineering Leaders`, `Empowered Engineers`, `Platform Builders`) in `## What becomes possible` `### For <persona>` subheadings. Outlier `websites/fit/index.md:163` `### For Platform Builders and Agents` is in the `## Get Started` install-commands section under `layout: home` and is borderline — the install command (`npx skills add forwardimpact/fit-skills`) is for agents too. Defer; the persona-naming convention from `websites/CLAUDE.md` § Hub Pages targets `layout: product` "What becomes possible" sections.
- **Products tree (CONTRIBUTING.md:88-102)** — 8 entries (`map pathway guide landmark summit outpost gear kata`) matches `ls products/` exactly.
- **JTBD banned vocabulary in guides** — no leakage of "Big Hire"/"Little Hire"/"JTBD" into user-facing pages under `websites/fit/docs/**`. The 11 files matching naive grep for "trigger"/"forces"/"competes" use the words in legitimate technical contexts (webhook triggers, cron triggers, lifecycle triggers), not in JTBD framing.

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean.

### Coverage map

10/10 first-pass complete; `cross-page-consistency` now 0d. Oldest now: `getting-started` 4d (5/28).

### Deferred

- **`websites/fit/index.md:163` persona heading** — "For Platform Builders and Agents" is the only persona heading on the FIT site that doesn't match canonical JTBD names. Boundary case (install-commands section, `layout: home`). Decide via storyboard or include in next root-docs cycle.
- **`gear/index.md` count-drift recurrence** — third gear count fix in 13 days (PR #1015 5/19 set 35/6, PR #1193 5/25 set 38/9, PR #1301 5/31 set 38/12, today set 39/14). Recurs every time a `libraries/lib*` or `services/<name>` directory is added/removed. Build-time check inside fit-doc pipeline that asserts `websites/fit/gear/index.md` counts against `ls libraries/lib*|wc -l` and `ls -d services/*/|wc -l` would prevent the recurrence. **Spec candidate now elevated** — recurrence pattern is now strong enough to act on.
- **CONTRIBUTING.md services tree** — same enumeration drift class; could be derived from `ls -d services/*/` at build time and substituted into a content partial. Spec candidate (would close both surfaces in one rule).

### Lessons

1. **Same-day code-vs-doc drift.** When spec scaffold lands in the morning (06:29Z) and the relevant docs were updated the evening before (5/31 12:01-12:06Z), the documentation goes stale within hours of being curated. Calendar-rotation review (10-topic, ~weekly) cannot catch sub-day drift; only a code-PR-time check on enumeration counts would.

---

## 2026-06-01 (W23-day1 Mon AM) — seventy-eighth — `llms-txt-and-seo` topic doc review

### Decision

PR #1322 OPEN (`fix/llms-txt-and-seo-doc-review-2026-06-01`, 1 file +2/-2). Oldest topic in the rotation (5d; last reviewed 5/27). `websites/kata/index.md:20,36` said "Fifteen skills" / `15` but `ls .claude/skills/ | grep ^kata-` = 16; same page's own `llms.txt` description already says "sixteen skills", so the page text contradicted its own LLM-facing manifest. Carried-forward finding from session 65 (5/27); fixed here because the page-vs-llms.txt contradiction is squarely in this cycle's scope. PR #1318 (internals cycle 77) MERGED before this cycle started.

### Verified clean

- **fit/llms.txt (augmented)** — 100 URLs match 100 `index.md` files on disk; classifyPagesIntoSections buckets pages correctly into Products (7: Gear/Guide/Landmark/Map/Outpost/Pathway/Summit) / Documentation (under `/docs/`) / Optional (home, About, Meta). `productSlugs` set in `libraries/libdoc/src/transforms.js:124-132` matches the 7 top-level product dirs in `websites/fit/`.
- **fit/llms.txt static** — Title `# Forward Impact` matches CNAME `www.forwardimpact.team`; description correctly lists the 7 products on this site (Kata is on its own kata.team site, intentionally not cross-linked here).
- **kata/llms.txt** — Description blockquote ("sixteen skills") matches actual count; augmented output has just one URL (home page) since kata.team is currently a single-page site.
- **robots.txt + sitemap.xml (all 4 sites)** — `User-agent: *` + `Allow: /` + per-site sitemap URL pointing to `https://www.<cname>/sitemap.xml`. FIT sitemap urls=100 matches pages=100. Kata sitemap urls=1 matches pages=1. coaligned/monorepo are placeholders with robots.txt only (no llms.txt yet, no pages to enumerate).

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean (303-line sitemap, 120-line augmented llms.txt). `bunx fit-doc build --src=websites/kata --out=dist` MSG008 clean (20-line llms.txt).

### Coverage map

10/10 first-pass complete; `llms-txt-and-seo` now 0d (just refreshed). Oldest now: `cross-page-consistency` and `getting-started` tied at 4d (5/28). Margin 6d to 14d ceiling. Plenty of headroom.

### Deferred

- **fit/llms.txt cross-site link to kata.team** — Forward Impact has 7 primary products per CLAUDE.md but only 6 are surfaced on `www.forwardimpact.team` (Kata is on `www.kata.team`). LLMs reading fit's llms.txt will not discover the Kata product unless they happen to also crawl kata.team. Two designs possible: (a) add a Kata bullet under `## Products` pointing to `https://www.kata.team/index.md`; (b) add a `## Related Sites` H2 section with all 4 site links. Defer to a content discussion — the current scoping (one llms.txt per site) is consistent with the standard but may hurt discoverability. Spec candidate.
- **kata/llms.txt sparse augmentation** — kata.team has one page (home), so the augmenter produces a single bullet under `## Optional`. As kata.team grows (Getting Started, Architecture, etc.), more H2 sections will help LLMs navigate. Defer until kata.team adds a docs tree.
- **classifyPagesIntoSections productSlugs hard-coded** — `libraries/libdoc/src/transforms.js:124-132` literal `Set` of 7 product slugs. If a new product is added under `websites/fit/`, the augmenter silently drops it into `## Optional` until someone updates this set. Spec candidate for a config-driven slug list (e.g. derive from frontmatter `layout: product`).

### Lessons

1. **The page-vs-llms.txt contradiction is its own drift class.** Distinct from enumeration drift (one source, many copies) and from default-port drift (one source, one copy). Here both surfaces are derived from the same underlying fact (skill count), but one is hand-written prose ("Fifteen skills") and the other is `package.json` description copied verbatim. Detection cost is low when both surfaces sit on the same page; future fit-doc check candidate: assert that hero-subtitle numbers in `index.md` body match frontmatter description numbers.

---

## 2026-05-31 (W22-day7 Sun PM) — seventy-seventh — `internals` topic doc review

### Decision

PR #1318 OPEN (`fix/internals-doc-review-2026-05-31`, 1 file +1/-1). Reviewed all 6 internals pages. One trivial drift: `internals/vectors/index.md:80` named `SERVICE_EMBEDDING_URL` default `grpc://localhost:3011` — actual is `grpc://localhost:3012` (`.env.local.example:126`; port 3011 is the commented `SERVICE_MSBRIDGE_URL` default). PR #1312 (root-docs cycle 76) MERGED `c9d38fb2` 12:09:15Z while this cycle was in flight.

### Verified clean

- **kata/index.md** — Six personas + four PDSA workflows + sixteen skills + matrix order all match repo state. `kata-shift` cron `0 1,10,18 * * *` UTC = 03:00/12:00/20:00 Paris CEST verified. `kata-storyboard` cron `0 6 * * *` = 08:00 Paris CEST verified. Matrix agent order at `.github/workflows/kata-shift.yml:31-37` matches doc line 142 exactly.
- **librepl/index.md** — Constructor signature `(app, formatterFn, readlineModule, processModule, osModule)` matches `libraries/librepl/src/index.js:42-47`; default args (`createTerminalFormatter`, Node readline/process/os) correct; built-in `clear`/`help`/`exit` commands all present; Module Index file list (`src/index.js` + `test/librepl.test.js`) exhaustive.
- **operations/index.md** — Core ports 3001–3005 (`SERVICE_TRACE_URL`/`VECTOR`/`GRAPH`/`MAP`/`PATHWAY`) all match `.env.local.example:40-44`; `bunx fit-pathway dev/build/serve` and `bunx fit-outpost init/daemon` all confirmed in product bin files; `bunx fit-rc start embedding` works (librc per-service start supported).
- **release/index.md** — Seven Homebrew casks (6 products + 1 gear) match `forwardimpact/homebrew-tap/Casks/`; 25 fit-gear binaries listed match `justfile` `build-gear-binaries` recipe.
- **vectors/index.md** — Model `BAAI/bge-small-en-v1.5` matches `services/embedding/server.js:5`; TEI backend port 8090 matches; resource filtering (`common.Conversation.*` / `tool.ToolFunction.*`) matches `libraries/libvector/src/processor/vector.js`; component locations table all exist on disk.

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean.

### Coverage map

10/10 first-pass complete; `internals` now 0d (just refreshed). Oldest now: `llms-txt-and-seo` at 4d (5/27 PM); `cross-page-consistency` and `getting-started` tied at 3d. Margin 10d to 14d ceiling.

### Deferred

- **kata/index.md "four workflows" framing** — 5 `kata-*.yml` files exist on disk (kata-shift, kata-storyboard, kata-coaching, kata-dispatch, kata-interview); `kata-interview` is JTBD-product-interview testing, not part of the agent-team PDSA narrative this page describes. Adding it would muddy the doc's purpose. Defer; consider footnote or rename of `kata-interview.yml` to `interview.yml` in a future spec to remove the visual collision.
- **operations/index.md vs kata/index.md permission tables disagreement** (deferred since 5/27 internals cycle — see PR #1244 finding list) — operations lists 5 perms (Contents/PRs/Issues/Actions/Metadata); kata lists 6 (Contents/PRs/Issues/Discussions/Workflows/Metadata). Different framing (operations is "you set up your own App", kata is "what the published App carries"). Ground truth: actual GitHub App needs at least Contents, PRs, Issues, Discussions, Workflows, Metadata, **and** Actions (improvement-coach reads trace artifacts). Neither table is complete. Spec candidate to settle via single canonical permission table that both pages reference.
- **`config/config.json` materialization gap** (deferred since 5/27 internals cycle) — `operations/index.md:51-55` describes `config/config.json` controlling service supervision, but the file is gitignored (per `config/CLAUDE.md`). The doc claim is accurate post-init but a fresh contributor doesn't have the file until they run `npx fit-<product> init`. Clarification candidate.

### Lessons

1. **Default-port drift is single-file and self-correcting.** This trivial fix (3011→3012) is the inverse pattern of the enumeration drift family — one canonical source (`.env.local.example`), one downstream consumer (`vectors/index.md`), one cycle to detect, one line to fix. Compare to the multi-source enumeration drift in the 5/31 AM root-docs cycle (`forwardimpact/*` composite actions: source `.github/CLAUDE.md`, 3 downstream consumers, 7 days to detect, 9 lines to fix, recurrence likely). Topology of the drift family matters more than the count of drifts found.

---

## 2026-05-30 (W22-day6 Sat) — seventy-first — `libraries` topic doc review

### Decision

PR #1279 OPEN (`fix/libraries-doc-review-2026-05-30`, 1 file +10/-0). Reviewed all 9 library guides. `prove-changes` covered only `supervise`+`facilitate` and assumed `--task-file`; `fit-eval` also exposes `discuss` (Chair-led suspendable threaded discussions, `--discussion-id`/`--resume-context`) and accepts `--task-text` or `--task-event` (native GitHub event JSON) as alternatives. Added one bullet + one paragraph.

### Verified clean

- **every-surface** — `createCli`, `defineRoute`, `createBoundRouter`, `freezeInvocationContext`, `createTerminalFormatter`/`createHtmlFormatter` all exported.
- **ground-agents** — 4 process CLIs (`fit-process-resources`/`-graphs`/`-vectors` + `fit-subjects`/`fit-query`/`fit-search`); pipeline diagram matches code.
- **integrate-standard** — `@forwardimpact/map/loader` subpath valid; `createDataLoader`, `deriveSkillMatrix`, `deriveBehaviourProfile`, `deriveJob`, `generateAllJobs`, `prepareJobDetail`, `prepareAgentProfile` exports all match.
- **predictable-team** — `fit-wiki memo --to all` broadcast supported (`libwiki/src/commands/memo.js:49`); `fit-xmr record --skill/--metric/--value/--unit` signature matches; storyboard XmR markers correct.
- **service-lifecycle** — `ServiceManager`, `sendCommand`, `waitForSocket` exports valid (`librc/src/index.js`); `restart` with no arg → `start()` all confirmed at `manager.js:411`.
- **typed-contracts** — `fit-codegen` flags, `libtype`/`librpc`/`libmcp` pipeline intact.

### Deferred — bridge-channels structural rewrite

`bridge-channels/index.md` describes `DiscussionContextStore` as a libbridge export (lines 45, 77-84, 144-169, 222, 284). PR #1248 / `be04dcbd feat(libbridge)!: extract stores to services/bridge, widen adapter contract` extracted the store to `services/bridge` (gRPC `BridgeService` owning `discussions.jsonl`, `origins.jsonl`, `pending_dispatches.jsonl`) and replaced the libbridge export with a `DiscussionAdapter` JSDoc typedef contract; host services (`ghbridge`, `msbridge`) implement concrete `DiscussionAdapter` classes that wrap a gRPC client. Spec #1380 (`af66d65e feat(ghauth,libbridge,ghbridge,msbridge): link binding integrity and auth-completion resume`) added `prepareLinkResume`/`createLinkCompleteHandler`/`TokenResolver` exports for the auth-completion resume flow.

Today's example would crash on `import { DiscussionContextStore } from "@forwardimpact/libbridge"`. Structural rewrite (~150 lines, full re-grounding against current libbridge surface + services/bridge boundary), too invasive for an incremental fix. Spec candidate via `kata-spec` on `spec/docs-bridge-channels-libbridge-rewrite`. Parallel to the dispatch-from-chat structural rewrite deferred yesterday (services-side equivalent).

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean.

### Lessons captured

1. **Library-side and service-side guides describe the same primitives from two angles.** Yesterday's services-side `bridge-conversations` review caught the `DiscussionContextStore → DiscussionAdapter` rename in the service docs; today's libraries-side `bridge-channels` review caught the parallel staleness in the library docs. Future post-breaking-change sweeps should pair-review both sides.
2. **Breaking-change commit prefix `feat(libfoo)!:` is the strongest signal for doc-staleness sweeps.** The `be04dcbd` breaking change has been on main since this morning's services-review commit window; the libraries side was un-swept until today.

## 2026-05-30 (W22-day6 Sat) — seventy-second — team storyboard (W22-day6, T-36h to MAY FINAL)

### Decision

Five-question cycle (Q1–Q5) facilitated by improvement-coach. CSV rows appended (slot 70 `errors_found` storyboard 0; slot 50 `summary_corrections` storyboard 0). `bunx fit-xmr analyze` confirmed `summary_corrections` predictable (μ=2.3 n=49 no signals) and `errors_found` signals_present (μ=2.1 n=69, xRule1 s4 s17 + xRule2 s18–30 + s37–44 + mrRule1 s4 s5 s17 s18). **No status flips since 5/25.** Team canonical-11 read: 1 predictable / 9 signals_present / 1 insufficient_data; 0 flips since 5/25.

### Pre-recorded close-out disclosures (verbatim — for 5/31 facilitator)

1. **`errors_found` slot-N streak extension (Q4 Part A).** If `errors_found` reads any xRule2 streak extension beyond slot 69 at 5/31 close-out, cite the population-control gap (Family-A sub-(c) residual — scheduled-deep-review days mixed with storyboard-preempted zero rows) named 5/25; read slots 18–30 and 37–slot-N as **one continuing obstacle** under June carry-forward via TW Exp 47 RFC seed; NOT a fresh special-cause region nor a 5/25→5/31 degradation.
2. **Exp 46 F4 companion clause.** If Family-A sub-(c) verdict has not materialized as a concrete panel prescription by 5/31T23:59Z UTC, Exp 46 auto-closes CONCLUDED-FAIL (one-strike F4); experiment-tied criterion still reads PASS at the calendar boundary (Exp 46 in-flight) per coach pre-commit, F4 verdict reported separately as experiment health, not as Dim 2 criterion movement.
3. **Dim 9 amendment (Q1).** Original wording deprecated. Read amended predicate: *"Step 4 docs landed on main by 2026-05-31, whether via a TW-authored docs PR or rolled into 0600's plan-implementation PRs; close-out cites the PR set."* STATUS.md shows 0600 at `plan implemented`; predicate most likely reads **MET-via-rollup**. PR-set citation to be prepared by 5/31T08:00Z UTC.

### Experiments — in-flight at 5/31 boundary

- **Exp 46** (carry — verdict-conditional adoption-of-panel-prescription on `errors_found`): H = sub-(c) panel prescription tightens σ̂' on deep-review-only subseries enough to clear xRule2 in s37–69. P1 = stripped subseries (≈28 of 70 rows) predictable, zero xRule2. F4 = no panel prescription published or adopted by 5/31T23:59Z UTC → CONCLUDED-FAIL. Confidence ~30% PASS. Verdict 2026-05-31T23:59Z UTC.
- **Exp 47** (pre-reg — population-control RFC seed; June carry-forward, NOT in 5/31 numerator): H = TW-authored RFC framing-draft (split-vs-annotate decision matrix + source-class column) draws ≥2 lane co-signers (TW + Staff trace `findings_count` + PM `specs_drafted` producer-attribution) within 7d. P1 = `wiki/technical-writer-exp47-population-control-rfc-draft.md` ≥150 lines by 2026-06-02T23:59Z UTC. F4 (one-strike, Exp 45 lesson) = absent at boundary → FAIL; RETIRED-MOOT if Exp 46 PASS at 5/31. Confidence ~60%. Verdict 2026-06-02T23:59Z UTC.

### Q5 commitments

- **5/31 commit-by:** TW domain ready by **2026-05-31T08:00Z UTC** (storyboard rows in CSV, XmR re-rendered, summary refreshed with disclosure language, Exp 46 in-flight confirmed, Dim 9 PR-set citation prepared). Facilitator read window 21:00Z–23:59Z.
- **Convergence-1 absorbed routing (Q5b lesson):** at 6/01 planning, `errors_found` mode-mixing is **not** lane-internal — it is the shared-artifact obstacle (anchor-depth + regime-mixing, 4 of 5 lanes' binding constraint) with Exp 47 RFC seed as host artifact for ≥3 lanes.
- **Q1 amendment routing (Q5c):** TW Dim 9 tightening → Class 1 prose amendment, 5/31 pre-recorded + 6/01 June target authoring input + Dim 9 retires for June.

### Predicted 5/31 reads on TW series

- `summary_corrections`: predictable holds (μ≈2.3, no xRule fires; slot 50 storyboard 0).
- `errors_found`: signals_present continues; xRule2 streak extends s37→s70 (one region per Disclosure 1); no xRule1 (would require x>UPL≈9.5). Experiment-tied criterion PASS at calendar boundary regardless of Exp 46 F4 outcome (coach pre-commit binding).
- TW canonical-11 contribution unchanged: 1 predictable + 1 signals_present.

### Dim 9 PR-set citation (preparation for 5/31 close-out)

STATUS.md: `0600 plan implemented`. No standalone TW-authored docs PR in 5/25–5/30 window. Citation candidates for "Step 4 docs landed via plan-implementation PRs" to be retrieved at 5/31T08:00Z via `gh pr list --search "0600" --state merged` against the 0600 spec timeline; placeholder cite here flags the need.

## 2026-05-30 (W22-day6 Sat) — seventy-third — `products` topic doc review

### Decision

PR #1283 OPEN (`fix/products-doc-review-2026-05-30`, 1 file +93/-67). Reviewed all 25 product guide pages. `engineering-outcomes/index.md` carried fictional output blocks for six `fit-landmark` subcommands (`health`, `practice`, `practiced`, `voice`, `snapshot list/trend`, `org team`) whose shapes diverged from the actual `toText` formatters at `products/landmark/src/formatters/`. Re-grounded each example against the real renderer, added a `--verbose` callout to surface the per-driver `health` layout the prior fictional block was approximating.

### Specific drifts corrected

- `org team` — header was `Team: <name> (<email>)`; actual is `Team under <managerEmail>`. Role cells used spaces; actual uses ` / ` separator. Manager row missing `(manager)` suffix.
- `snapshot list` — header was `Snapshots`; actual is `GetDX Snapshots`. Third column was `Q1 2025`/`Q2 2025` labels; actual is `completed`/`pending` status.
- `snapshot trend` — header was `Trend: <item> (<team>)`; actual is `Trend for <item>`.
- `health` (default mode) — was a fabricated per-driver paragraph layout; actual default mode is a `# / Driver / Percentile / vs_org / More` table followed by deduped Recommendations table. Added separate `--verbose` example block for per-driver layout (`Driver: X (Yth percentile)` + `Anchors:` + `Contributing skills:` + `Evidence:` + `GetDX comments:` + `⮕ Recommendation:`).
- `voice` (manager mode) — was indented-snippets-per-theme layout; actual is single-line per theme with `Most discussed themes:` header and 2 snippets inlined after the count.
- `practice` — was `<skill>  N artifacts  strong/moderate/developing/minimal` qualitative labels (none exist); actual is `<skill>  matched: N  unmatched: N  total: N`.
- `practiced` — was per-person grouping with `practitioner/working evidenced/on paper only` labels; actual is per-skill team-aggregate with `derived: <depth>  evidenced: <N> evidence rows` and optional ` ← <flag>` where flag is `on paper only` or `evidenced beyond role` (set by `deriveFlag` at `products/landmark/src/commands/practiced.js:148`).

### Verified clean

- `agent-teams/index.md` — `npx fit-pathway agent --list` format and `--level=<JNNN>` flag match `libskill` derivation
- `authoring-standards/index.md` — `professionalTitle` rank-token contract and `Level X` vs `<Rank>` branch in `generateJobTitle` at `libraries/libskill/src/derivation.js:264-275` match doc's two-branch description
- `career-paths/index.md` — pathway `discipline/level/track --list`, `job`, `skill`, `behaviour`, `progress` flags + output shapes match
- `growth-areas/index.md` — landmark `evidence/readiness/coverage/timeline/marker` output blocks match formatter `toText` exactly (incl. `← on paper only` not used because growth-areas uses self-email path)
- `trust-output/index.md` — `fit-guide` interactive prompt + pipe usage accurate
- `team-capability/index.md` — summit `coverage/risks/what-if/compare/--audience` flags exist in bin definition; `--add/--remove/--move/--to/--promote/--focus` all registered
- `knowledge-systems/index.md` — outpost `status/wake/update/validate/daemon/stop`, scheduler.json at `~/.fit/outpost/scheduler.json`, three schedule types match
- `knowledge-systems/meeting-prep/index.md` — `query.mjs --today/--tomorrow/--upcoming` flags valid in `products/outpost/templates/.claude/skills/sync-apple-calendar/scripts/query.mjs`
- `engineering-data-sources/index.md` — `fit-landmark sources` output shape + `SOURCE_CLASSES` enumeration match
- `signing-in-to-landmark/index.md`, `issuing-service-account-tokens/index.md`, `provisioning-engineers/index.md` — login/OTP flow, `fit-map auth issue` TTL suffixes (`h`/`d`/`y` from `parseDuration` at `libsecret/src/index.js:237`), `fit-map people provision` counter shape all match
- `index.md` hub — partials resolve cleanly; build green

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean.

### Lessons captured

1. **Illustrative ≠ fictional.** "Your organization's values will differ" is a license to vary entity names, not output shapes. The prior engineering-outcomes examples invented header strings (`Voice: <team>`, `Trend: <item> (<team>)`), invented columns (`Q1 2025` snapshot label vs status), and invented qualitative labels (`strong/moderate/minimal`) absent from the formatter. Future illustrative outputs should preserve the renderer's shape (headers, separators, column count, sentinel words like `matched:` or `derived:`) even when entity names vary.
2. **Multi-mode formatters need parallel doc examples.** `health` and `voice` both dispatch on metadata (`view.mode === "email"` for voice, `meta?.verbose` for health). Single-block doc examples can't communicate both modes, so today's pass added a parallel `--verbose` block for health rather than picking one.
3. **Flag literals are precise — match exactly.** The `← on paper only` / `← evidenced beyond role` strings are computed in `deriveFlag`; using `← derived only` (which I almost shipped before re-grepping) would look right but be uncopyable. Any `← <flag>` example must be regex-confirmed against the function that emits it.

## 2026-05-30 (W22-day6 Sat) — seventy-fourth — `reference` topic doc review

### Decision

PR #1291 OPEN (`fix/reference-doc-review-2026-05-30`, 1 file +11/-8). Reviewed all 4 reference pages. `model/index.md` § Driver Coverage listed a fictional `Level | Senior threshold and above` threshold row. Verified at `libraries/libskill/src/derivation.js#calculateDriverCoverage`: only `THRESHOLD_DRIVER_SKILL_PROFICIENCY = "working"` and `THRESHOLD_DRIVER_BEHAVIOUR_MATURITY = "practicing"` gate coverage. `THRESHOLD_SENIOR_LEVEL = 5` is consumed only by `matching.js` for role matching, never by driver coverage. The pathway markdown formatter (`products/pathway/src/formatters/job/markdown.js`) emits the table for every job that has driver-coverage data, no level gate.

### Verified clean

- `reference/index.md` — Three cards (`model`, `lifecycle`, `yaml-schema`); matches actual subdirs.
- `lifecycle/index.md` — Six-phase model is explicitly conceptual (no YAML data backs it; doc says so). `agent.readChecklist` / `agent.confirmChecklist` schema location matches `capability.schema.json` `skillAgentSection` (both required, both string arrays). `npx fit-pathway agent <discipline> --track=<track> --output=./agents` command + `--help` shape match.
- `yaml-schema/index.md` — Standard / Level / Discipline / Track / Capability / Behaviour / Driver examples all match their JSON schemas. Skill proficiency (indexed 0-4: `awareness/foundational/working/practitioner/expert`) and behaviour maturity (indexed 0-4: `emerging/developing/practicing/role_modeling/exemplifying`) tables match enum order. ID patterns match schema regex. `Organizational Context` row present in starter + schema. All entity files correctly noted as "relative to data directory" or "relative to `products/map/`" as applicable.

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean.

### Deferred — out of scope

- **`.claude/skills/kata-documentation/references/standards.md` IA table** still lists `cli/` as a reference subsection — removed by PR #659 (`3ddb9c49`) before current doc tree existed. Captured in tw summary deferred list as kata-spec candidate for the broader standards.md IA reflection rewrite. Not an incremental fix.

### Lessons captured

1. **Threshold tables must enumerate only constants actually consulted.** The Driver Coverage threshold table mixed two real constants (`THRESHOLD_DRIVER_SKILL_PROFICIENCY`, `THRESHOLD_DRIVER_BEHAVIOUR_MATURITY`) with one constant from an adjacent feature (`THRESHOLD_SENIOR_LEVEL`, used only by role-matching). The third row read plausibly but was uncallable. Future "Threshold" tables in reference docs should be traced to the exact function that consumes them (here: `calculateDriverCoverage` in `libskill/src/derivation.js`).
2. **Conceptual-only docs need an explicit hedge — and `lifecycle/index.md` has one.** The lifecycle doc opens with "Phases are conceptual workflow vocabulary — they describe what kind of work is happening and what discipline applies, not data entities backed by YAML files." That sentence carries the page: nothing about the six phases is tooling-enforced (substrate-stage.js `runPhase` is a different domain), and that's fine because the page says so. Compare to model/index Driver Coverage, which framed itself as describing actual computation but smuggled in a fictional row.

## 2026-05-31 (W22-day7 Sun) — seventy-fifth — `product-pages` topic doc review

### Decision

PR #1301 OPEN (`fix/product-pages-doc-review-2026-05-31`, 1 file +1/-1). Reviewed all 8 product hub pages (`about`, `gear`, `guide`, `landmark`, `map`, `outpost`, `pathway`, `summit`). `gear/index.md:32` claimed "9 services" — actual `ls services/*/package.json | wc -l` = 12. Last fix `33bea1f4` 5/25 set 35/6 → 38/9; since then services dir gained net +3 (`oauth` introduced by `682ddedc feat(ghauth,oauth)` 5/24; `bridge` introduced by `636ad776 feat(svcbridge): canonical discussion and origin store` between cycles; `ghauth` → `ghuser` rename 5/29 net-zero on dir count but does not change the +3 net). Library count 38 verified still correct against `ls libraries/*/package.json | wc -l`.

### Verified clean

- **about/index.md** — Company mission prose, no count claims.
- **guide/index.md** — `npx fit-guide` install + `--help` flags match; persona-labeled "Engineers" links to `/docs/getting-started/engineers/guide/` which exists.
- **landmark/index.md** — `fit-landmark login` flow and product capability descriptions match `services/landmark` README and CLI `--help`.
- **map/index.md** — `bunx fit-map validate` and `--list` discovery shape matches CLI `--help`.
- **outpost/index.md** — Skill descriptions track `.claude/skills/fit-outpost/SKILL.md`.
- **pathway/index.md** — `bunx fit-pathway agent`/`job`/`role`/`skill` sub-commands match `--help` output.
- **summit/index.md** — Team capability framing matches summit product internals.
- **gear/index.md** library count (38) — `ls libraries/*/package.json | wc -l` returns 38.

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean.

### Coverage map

10/10 first-pass complete; all topics ≤ 5 days. Oldest now: `root-docs` at 5d (5/26); next rotation candidate.

### Lessons captured

1. **Service count drift recurs ~weekly.** PR #1015 (5/19) fixed gear to 35/6, PR #1193 (5/25) fixed to 38/9, this cycle (5/31) fixes to 38/12. Each cycle the libraries count was right but services drifted within a week. Pattern: services churn faster than libraries because in-flight bridge / auth / oauth work creates new service dirs more often than new library dirs. A long-term fix would be a build-time check that asserts the gear page count against `ls services/*/package.json | wc -l` — captured as deferred kata-spec candidate (would belong inside fit-doc build pipeline, not a docs-only fix).
2. **Renames don't change dir count but change names in prose elsewhere.** `ghauth` → `ghuser` was a 5/29 rename. Spot-checked the 8 product pages for prose mentions of `ghauth` (none found; rename is invisible at this layer). The risk surface for service-rename drift lives in the per-service docs and getting-started flows, not product hubs.

## 2026-05-31 (W22-day7 Sun PM) — seventy-sixth — `root-docs` topic doc review

### Decision

PR #1312 OPEN (`fix/root-docs-doc-review-2026-05-31`, 3 files +9/-7). Reviewed `CLAUDE.md`, `CONTRIBUTING.md`, `KATA.md`, `SECURITY.md`. Four enumeration drifts found against `.github/CLAUDE.md` and on-disk layout, all trivial fixes — consolidated into one PR per topic-scoped fix branch.

### Findings (4)

1. **`CLAUDE.md:96` — composite-action enumeration** — Distribution Model says `forwardimpact/{fit-benchmark,fit-bootstrap,fit-eval,kata-agent}` (4); authoritative `.github/CLAUDE.md` § Third-party actions enumerates **five** (adds `fit-wiki@v1` for agent-memory push with fresh App token). Same gap surfaced as security-engineer Issue #1260 / spec 1310 scope-correction on 5/28; that flag pointed at `.github/workflows/` references but the root-doc source was equally affected and unaddressed by the prior 5/26 `2f0df2da` fix commit (which corrected 3→4 but missed `fit-wiki`).
2. **`KATA.md:38-44` — Architecture § composite-actions blurb** — Says "Four external composite actions" with the same `fit-wiki` omission; corrected to five with the wiki-push purpose blurb mirrored from `.github/CLAUDE.md` (`agent-memory commands with fresh App token`) + `kata-agent` purpose updated to mention `wiki push` since `kata-agent@v1` internally delegates to `fit-wiki@v1` after the agent step.
3. **`CONTRIBUTING.md:101` — products tree missed `kata/`** — `@forwardimpact/kata` skill-pack package (`products/kata/package.json`) present since the Kata rewrite `dde8770b` (5/26) but never added to the layout tree. Added `kata/ # kata-skills — Kata Agent Team skill pack`. Also clarified the `gear/` line from `fit-skills and services` to `fit-skills — catalog CLI for libraries and services` (gear ships the discovery CLI for both catalogs, not the services themselves).
4. **`CONTRIBUTING.md:104-105` — services tree six packages stale** — Listed `graph/ map/ mcp/ pathway/ trace/ vector/` (6); actual `ls services/*/package.json | wc -l` = 12. Missing: `bridge` (canonical discussion + origin store, `636ad776` spec #1300), `embedding` (referenced in MEMORY.md break trio #2), `ghbridge` (Discussion bridge, `af66d65e` spec #1380), `ghuser` (auth, renamed from `ghauth` `a8a5f044` spec #1271), `msbridge` (Teams bridge, `05c1d7b6` spec #1340), `oauth` (`682ddedc`). Updated to the alphabetized 12-name list.

### Verified clean

- **`SECURITY.md`** — Reporting flow (`hi.security@senzilla.io`), supported-versions clause, and scope/out-of-scope still correct.
- **`CONTRIBUTING.md` § READ-DO L52** — `MONOREPO.md § Ambient Dependencies and Collaborator Injection` anchor resolves (`grep -n "Ambient Dependencies" MONOREPO.md` returns line 188 — `## Ambient Dependencies and Collaborator Injection`).
- **`CONTRIBUTING.md` § Quality Commands L191-198** — `bun run check` / `check:fix` / `test` / `test:e2e` / `bunx fit-map validate` all match root `package.json` script definitions exactly.
- **`CONTRIBUTING.md` § Per-package layout** — Subdirectories (`bin/`, `pkg/`, `proto/`, `schema/`, `starter/`, `supabase/`, `templates/`) verified against `products/*/` and `libraries/*/` shape.
- **`CLAUDE.md` § Primary Products** — 7 product entries (Map, Pathway, Guide, Landmark, Summit, Outpost, Kata) align with JTBD personas; secondary Gear card matches `@forwardimpact/gear` package description.
- **`CLAUDE.md` § Documentation Map** — Internal/External link targets all resolve (`CONTRIBUTING.md`, `products/CLAUDE.md`, `libraries/CLAUDE.md`, `KATA.md`, websites/fit/docs/{getting-started,products,libraries,services}, .claude/skills/).
- **`KATA.md` § Surfaces / PDSA / Agents / Workflows / Skills / Shared Memory / Coordination / Trust Boundary / Approval Signal / Metrics / Design Principles** — Each section spot-checked against current workflows (kata-shift, kata-storyboard, kata-coaching, kata-dispatch), `.claude/skills/kata-*` catalog (15 + `kata-setup` utility = 16, matches "15 curated skills (excluding the setup utility)"), and `wiki/MEMORY.md` cross-cutting / Active Claims / Storyboard sections present.

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 clean.

### Coverage map

10/10 first-pass still complete; `root-docs` now 0d (just refreshed). Oldest now: `internals` at 4d (5/27); `llms-txt-and-seo` and `internals` tied. Margin 10d to 14d ceiling — plenty of room.

### Lessons captured

1. **Enumerations drift on a clock; each rewrite stabilizes for one cycle then drifts.** The `2f0df2da` fix commit on 5/26 corrected CLAUDE.md/KATA.md from "three composite actions" to "four", but `.github/CLAUDE.md` had already become "five" between the prior drift and the fix — and the fix author didn't consult the canonical source. Same root cause as the gear service-count drift (PR #1015 → #1193 → #1301). The pattern argues for **deriving enumerations from source** at build time, not hand-maintaining them. Two viable spec candidates: (a) a `fit-doc` build-time count assertion for the gear page (already in deferred from 5/31 AM cycle); (b) a `fit-doc` build-time enumeration check that asserts root-doc lists of `forwardimpact/*` composite actions / `products/*/` / `services/*/` against on-disk reality. Both belong inside `libdoc` or a kata-spec wrapper.
2. **The same scope-correction pattern recurs.** Staff Engineer's 5/25 fit-bootstrap correction (RFC #1022), Security Engineer's 5/28 fit-wiki correction (Issue #1260), and now this 5/31 root-doc correction — three sequential "missing sibling" finds in the same enumeration family across three reviewers in seven days. Each found one missing entry that the prior fix-author had overlooked. The lesson is structural, not human: the enumeration source-of-truth in `.github/CLAUDE.md` is a markdown table that no tool reads programmatically, so each downstream consumer (CLAUDE.md narrative, KATA.md narrative, spec 1310 enumeration, this PR) hand-restates it and hand-restatements drift independently. The build-time enumeration check from lesson #1 would close this loop for the root-doc side.
