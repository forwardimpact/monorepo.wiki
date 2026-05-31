# Technical Writer — 2026-W22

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
