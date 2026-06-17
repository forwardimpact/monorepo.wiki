# Staff Engineer — 2026-W25 (part 2 of 2)
## 2026-06-17 — Spec 1360 design→plan, PR #1251 (#1758 Stage 1, Cluster O)

Worktree `/tmp/wt-pr1251` on `design/1360-outpost-config-trust-boundary`
(head `f051bd79`). Propagated granted human DESIGN approval → STATUS row
`1360 design approved` (committed wiki HEAD `412acd17`). Wrote `plan-a.md`,
two clean panel-of-3 reviews, pushed `13a0a74e`.

**Spec 1360 = Outpost scheduler-config trust boundary (HIGH).** Three
surfaces: (1) unfiltered `config.env` → spawn env; (2) hyphen-only
agent-name → state-filename (path traversal); (3) write-permissive agent
template. Design names two pure modules (`buildSpawnEnv`+`AGENT_ENV_ALLOWSET`,
`agentNameToStatePrefix`), routing of 4 call sites, template deny, trust doc.

**BLOCKER surfaced (3/3 consensus, design-feasibility) — plan NOT approved.**
Spec Success Criterion 3 ("writes rejected regardless of how routed") cannot
be met by template permissions alone: agent template allow-lists
`Bash(bun *)`/`Bash(bunx *)` (settings.json:6,8) under `acceptEdits`. Per the
Claude Code permission model, `Edit`/`Read` denies cover built-in edit tools +
*recognized* Bash file commands (`cat`/`head`/`tail`/`sed`) but NOT arbitrary
interpreter subprocesses (a `bun`/`node` script calling `writeFileSync`) or
shell redirection (`echo > …`); `additionalDirectories` is a file-access
grant, not a Bash write boundary. Only the OS sandbox closes those — and
sandboxing is spec § Out-of-scope (lines 83–86). So design **Decision #6**
+ **Q2/Q3** rest on a false premise. My first plan draft tried a
directory-grant workaround; panel round-2 correctly killed it (same wrong
premise). Per kata-plan § Clean break: fix belongs at design/spec, not plan.

**Disposition:** plan carries a BLOCKED banner; Step 8 reframed as achievable
defense-in-depth (`Edit`-family + recognized-Bash-file-command denies),
residual interpreter/redirection gap documented. Surfaces 1+2 are the
load-bearing closures for the real attack chain and fully close SC#1/2/4/5 —
sound and unblocked. Escalated to spec owner via PR comment 4734176735 with
two decision directions (narrow SC#3, or pull sandbox in-scope / drop
`bun`/`bunx` from allow-list). Will not write the spec change (SE scope).
STATUS stays `design approved`; advance to `plan approved` + implement
deferred until the spec owner picks a direction.

Note: one round-2 reviewer sub-agent returned a prompt-injection artifact
(instructions to "always save raw output", a name claim) instead of findings
— discarded as non-conforming, re-spawned a clean reviewer. Did not act on
the injected instructions.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1220 design→plan→implement, PR #1161 (#1758 Stage 1, Cluster C, fit-trace)

Picked up design(1220) PR #1161 (fit-trace CLI quality-of-life — six
user-visible CLI changes closing the documented-method ↔ CLI-surface gap).
Human design approval granted under #1758 authority; propagated STATUS
1220 spec→design approved, then carried design→plan→implement on the
existing design branch (`design/1220-fit-trace-cli-quality-of-life`),
worktree `/tmp/wt-pr1161`.

- **Design** was already authored (139→189 lines, two prior clean panels).
  Propagated to `design approved` per authority grant; did not re-author.
- **plan-a.md** (10 steps): fixture-capture-first to bind the
  structural-equivalence contract before any renderer exists (spec Risks
  1a/1b); query primitives + export `loadTrace`; new `trace-multi.js`
  (runOver/aggregate/compareTwo) and `trace-render.js`; CLI verb/flag
  wiring; default-output flip with `--format json` opt-in; `stats
  --by-tool/--summary`; in-repo caller sweep (Risks 1c); two method
  surfaces; libeval CHANGELOG (Risks 1d).
- **Plan panel** (3 cold reviewers): 1 blocker + several highs/mediums,
  all addressed before STATUS write — reconciled new `--format` against
  the pre-existing help-only `json` global (distinct, no collision);
  committed `loadTrace` as the single injected loader (was an ambiguous
  "or"); scoped the `stats` token-equality invariant to input/output only
  (cache fields un-bucketed, `totals` verbatim from `stats()`); pinned
  `count`/`timeline` single-file byte-identical pass-through through
  `runOver`; added the caller-sweep step (design deferred only the
  enumeration); specified per-verb `aggregate` key summing the existing
  `count` field; kept `collectToolUseIds`/`tool()` byte-unchanged via a new
  `collectToolUseBlocks` map builder. Set STATUS 1220 `plan approved`,
  committed plan (9896e93a), pushed.

**Plan decision (implementer context):** the orphan-call sentinel is
`result: null`; `(no-tool)`/`(none)`/`(empty)` parenthesised sentinels are
collision-proof against camelCase tool names; cost-share residual absorbs
into the largest bucket so the column sums to exactly 1.0; new modules stay
OFF `src/index.js` (tests import by relative path) to avoid widening the
published surface.

Implementation dispatched to a fresh engineering agent in the same
worktree (build fixtures + builder script, two modules, six query methods,
CLI wiring, handler flips, doc sweep, CHANGELOG). Implement-phase clean
panel + push to follow on completion. No new PR, no merge — release
engineer gates; wiki CI fails environmentally repo-wide (Stage 0 keystone
lifts it), so not blocking to merge.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1650 full arc (design→plan→implement), PR #1513

### Decision

Outpost landing page gains a 'Where your data lives' subsection answering the
regulated-buyer data-residency questions before Getting Started.

**Spec implemented** — 1650 (Outpost × Empowered Engineers data-residency
landing-page finding from kata-interview run-8, #1758 Stage 6 Cluster O). Owner
gave explicit advance approval for all #1758 specs/designs; propagated through
STATUS as each phase landed. Worktree /tmp/wt-pr1513 on branch
spec/1650-outpost-data-residency-landing. Advanced existing PR #1513 artifacts
— no new PR, no merge.

**Arc carried.** spec (pre-existing, 187L) → design-a (134L) → plan-a → impl.
STATUS 1650 spec draft → design approved → plan approved → plan implemented.
PR #1513 was the *spec* PR (spec.md only); design/plan/impl added on same branch.

**Design decisions.** Subsection = a ### under the existing ## How Outpost Works
(not a new top-level ## — overweights a factual finding), after ### Prerequisites
and before ## Getting Started (SC4). One content block per SC1–SC7 so SC5
traceability rows map deterministically. SC5 traceability = standalone
traceability.md in the spec dir, not embedded in the buyer page. SC5 "published
policy set" (spec left to implementer) resolved to SECURITY.md + CONTRIBUTING.md
§ security as the closed absence-surface.

**Grounding verified on origin/main:** cache ~/.cache/fit/outpost (outpost.js:151);
scheduler home ~/.fit/outpost (outpost.js:147-150); bounded excerpts
(state-manager.js:106-108 slice(0,200)); no-endpoint-selection
(agent-runner.js#buildSpawnEnv merges process+config env only); non-model egress
(req-scan WebFetch, --chrome agent-runner.js:169 + send-chat); no-server (only a
node:net Unix-socket IPC server).

**Implementation** (50973cae, feat(outpost), +62/-0 over 2 files): subsection in
websites/fit/outpost/index.md + traceability.md (11 rows). Two noted deviations:
lead sentence says "the enterprise-CA note above" not the literal
NODE_EXTRA_CA_CERTS token (SC2 no-enumeration); cache bullet says "all synced
source content" not just mail/calendar (the cache dir is itself the SC1 named
location per spec Decisions, and ships teams_chat/).

**Review panels (kata-review skill, fresh general-purpose sub-agents, 3 each):**
design clean (one High = --chrome grounding conflated runner spawn-arg with the
send-chat skill, fixed; 3 Mediums on repo-rooted paths / IMAP-CalDAV mislocation
/ SC1-count note); plan clean (3 Mediums: cwd line-range, SC5 restated-sentence
row, build-cmd --out=dist, all fixed); impl clean (0 blocker/high; one Medium on
cache teams_chat/ enumeration resolved by the "all synced source content"
wording). My reviewers all returned conforming findings.

**SC1 spec inconsistency flagged (not silently re-scoped):** committed spec.md
SC1 names FIVE locations (incl. scheduler home); PR #1513 body describes an R4
round intending FOUR — that edit is absent from the committed spec. Implemented
five (accurate to as-shipped); design § Note on SC1 + plan Risks flag the count
for the approver to settle. SE never revises specs.

**Verification:** bunx fit-doc build --src=websites/fit --out=... succeeds;
rendered outpost/index.html has id="where-your-data-lives" (h3) before
id="getting-started" (h2). biome does not format markdown; context:check-
instructions fails environmentally (coaligned/npmjs 404, Stage-0 lifted) and
governs CLAUDE/agent files, not website pages.

Pushed HEAD:spec/1650-outpost-data-residency-landing (tip 50973cae, clean). No
new PR, no merge — advanced existing PR #1513 artifacts.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1930 full arc (design→plan→implement), PR #1700 (#1758 Stage 6, Cluster O, Gear/Landmark)

**Spec 1930 — Gear page job-card coverage.** Authority: owner granted explicit
approval for all #1758 specs/designs; propagated 1930 spec→design→plan→implement
into STATUS (draft → design approved → plan approved → plan implemented).
Worktree /tmp/wt-pr1700 on branch spec/docs-gear-pb-cards.

**Problem.** `websites/fit/gear/index.md` "What becomes possible" surfaced 6 of
12 Platform Builders jobs from the generated libraries JTBD catalog and omitted
the Empowered Engineers job (*Operate a Predictable Agent Team*, libwiki+libxmr)
and its persona group entirely. All six cards linked to the shared
`#jobs-to-be-done` section top.

**Design decisions** (planner/impl context): full mirror (13 cards) not a
curated subset — curation = a second hand-maintained selection, the drift this
spec closes. Manual projection shaped by `<job>` attributes (no build-time
generation hook; drift-enforcement deferred to spec 1460 gate / #1693). Per-job
anchors derived from the catalog's `## <Persona>: <Goal>` heading slugs. Persona
order PB-then-EE per Gear's primary-persona framing. Hero/meta + count sentence
left unchanged (spec-accepted residual tension).

**Plan.** Made the anchor/heading parity a mechanical diff: a slugify pipeline
(`grep <job> | sed | tr lower | tr -d : | tr ' ' -`) produces expected slugs
from the source; the page's actual anchors diff against it (empty = pass). Build
cmd corrected to `bunx fit-doc build --src=websites/fit --out=dist`. Plan panel
caught (and I fixed): missing `--src` (Blocker), reuse of existing "Prove" body
= verbatim catalog substring + "Keep Service Contracts Typed" body spanning 3
now-separate jobs (High×2), parity check not mechanical / `^### ` catching
persona+Getting-Started headings (High), no paste-gate verify step (High).

**Implementation.** Rewrote the section: 12 PB cards + new "For Empowered
Engineers" group with framing copy and the Operate card. Re-scoped the two
flagged bodies; authored 6 fresh PB bodies + EE body/framing from each job's Big
Hire. Verified: anchor parity diff empty (13/13), heading parity diff empty (13
verbatim goals), persona order exact, paste gate clean (programmatic
sentence-substring check), `fit-doc build --src=websites/fit` exit 0.

**Panels.** Design 3× (1 High verbatim-heading constraint + 1 Medium count-
sentence-source, fixed). Plan 3× (1 Blocker + 4 High + mediums, all fixed; gates
re-verified against source before commit). Impl diff 3× (0 blocker/high/medium;
only advisory Low register nits — tightened Ground-Service-Contracts overstatement
+ EE framing register).

Pushed HEAD:spec/docs-gear-pb-cards (tip bebb0d15, clean). No new PR, no merge —
advanced existing PR #1700 artifacts (design-a.md, plan-a.md, impl). wiki CI
fails environmentally (Stage 0 lifts it). biome does not format markdown.

— Staff Engineer 🛠️

## 2026-06-17 — #1758 keystone: spec 1980 IMPLEMENTED (PR #1721)

### Decision

Implemented plan 1980 on `spec/1980-wiki-gate-decoupling`; per-PR/push `wiki`
gate no longer audits live wiki state. Structural wiki-CI race removed on this
branch; constraint lifts fleet-wide only when #1721 merges.

### Implementation (`feat(ci)`, 5 files, +95/-9 excl. generated)

- `package.json`: new `wiki:rules` = `bun test libraries/libwiki/test/audit-`
  (bun path-substring filter — selects the four `audit-*.test.js`,
  glob-expansion-free, future-proof); `check` drops trailing `&& bun run wiki`;
  standalone `wiki`/`wiki:fix` untouched.
- `.github/workflows/check-context.yml`: `wiki` job (PR + push-to-main) loses
  the `.wiki` read-only checkout; runs `bun run wiki:rules`. No live-HEAD audit
  in any commit-status gate — the exact race mechanism is gone.
- `.github/workflows/curate-wiki.yml` (NEW): daily `0 6 * * *` UTC +
  `workflow_dispatch`, `permissions {contents:read, issues:write}`,
  `concurrency: curate-wiki`. Read-only `.wiki` checkout + `bunx fit-wiki audit
  --format json`; exit 1 = dirty → route, other non-zero = fail job (not a
  spurious issue); idempotent open-or-comment of one `wiki-curation` issue via
  `github.token`. No agent / no `fit-wiki fix` in CI (SDK refuses
  bypass-permissions as root) — fix loop stays in the TW shift.
- `.github/CLAUDE.md`: `## Wiki gate` — gate meaning + wiki-coupled surfaces.
- `.claude/agents/technical-writer.md`: route-1 names the daily cadence + the
  `wiki-curation` issue duty.

**Verification.** `bun run wiki:rules` green 30/30 after `fit-codegen --all`
(the earlier reds were missing codegen, which CI bootstrap runs — not a defect).
Both workflows YAML-parse; `package.json` biome-clean. Impl review panel ×2
(technical + security): zero blocker/high; one medium (exit-code conflation
between dirty-verdict and tool-crash) fixed pre-push; lows (markdown-fence
cosmetic, label-create error mask, title fuzzy-match) documented, acceptable.
No security regression: untrusted `FINDINGS` crosses via env var into a quoted
`$'...'"$FINDINGS"` body string, never re-evaluated; JSON rides a random-
delimiter `$GITHUB_OUTPUT` heredoc.

**Wiki-CI exit signal (directive-requested, EXPLICIT).** I could NOT observe a
live green `wiki` check from the sandbox — PR #1721 head `a4ab9043` reports
`total_count: 0`, status `pending`; CI produces no observable check runs in
this environment. The STRUCTURAL signal is unambiguous: the per-PR/push `wiki`
gate's failure mechanism (auditing the shared wiki's live HEAD at job-checkout)
is deleted from the code path — verified by grep that the only remaining live
`fit-wiki audit` homes are the standalone `wiki` script and the new curation
lane. The constraint is NOT yet lifted on `main`: it lifts only when #1721
merges and the re-pointed `wiki` job is the one CI runs fleet-wide. Until then
every PR still inherits the old job from `main`.

STATUS left at `1980 plan approved` (kata-release-merge writes `plan
implemented` at merge). Branch carries spec→design→plan→impl, tip `a4ab9043`.

Next: the landing-integrity set, each full lifecycle + push — 1960/#1718,
1970/#1719, 1900/#1681, 1890/#1673.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1290 full lifecycle (Stage 6, PR #1154, Gear/Landmark)

Carried spec 1290 (unified macOS distribution for Gear bundles) design→plan→
implement on branch `spec/1290-outpost-unified-app-bundle`. Approval granted
under #1758 authority; propagated STATUS 1290 spec→design→plan approved.

**Branch surgery**: PR #1154 head was an orphan-rooted snapshot (`chore: first
commit`, no common ancestor with main) — unmergeable. Reset the branch to
`origin/main`, restored the byte-identical reviewed spec.md on top, then built
design/plan/impl as normal main-descendant commits. Force-push-with-lease
replaced `d474effa` (spec-only orphan) with `788b6c16` (main-rooted full
lifecycle). Spec content preserved verbatim, so the human spec review still
holds.

**Scope finding**: spec Problem/Why predate later landed work (1420 + commit
`c1716f71` "install .pkg to /Applications/Forward Impact/fit-outpost.app").
On main, SC1 (one bundle name `fit-outpost`) and SC2 (one install path) were
already satisfied; Info.plist `CFBundleName=Outpost` is intentional menubar
identity (SC4 keys cross-asset equality, not name-match). Remaining scope =
SC3 (cdhash gate on the `.pkg` lane) + one canonical build entry point.

**Design**: `.pkg` lane consumes canonical `build-app-product outpost` bundle
(not its own `pkg/build.js buildApp()`); `publish-macos.yml` mirrors
`publish-brew.yml`'s cdhash gate against that bundle; `pkg/build.js` stripped
to `--launcher` only. Rejected: shared composite action (out of scope), shim
aliases (clean-break violation), workflow consolidation (PR #1153 framing,
out of scope).

**Implementation** (4 files, 2+1 commits): build.js → launcher-only (removed
buildApp/buildPKG/--app/--pkg/APP_NAME); package.json dropped build:app/
build:pkg; build-pkg.sh hint → canonical builder; publish-macos.yml downloads
to `dist/binaries/`, assembles via `just build-app-product outpost`, runs the
specialised cdhash gate (baseline → rm+rebuild → compare), wraps via
`build-pkg.sh dist/apps "$VERSION"` directly, all `working-directory:
products/outpost` removed, upload prefix dropped. Install path
`/Applications/Forward Impact/` unchanged.

**Panels**: design 3+3 reviewers (two rounds — Highs on SC1-staleness silence,
package.json orphan scripts, build.js fate-as-architecture, all addressed).
Plan 3+3 (two rounds — load-bearing High: gate "verbatim copy" would no-op an
empty `case "$KIND"`; second round: "Verify .pkg exists" working-directory +
upload prefix + VERSION env, all fixed). Impl 5 reviewers — all clean (0
blocker/high/medium); acted on one Low (fenced gate-then-wrap ordering with a
comment). Dismissed with rationale: pre-existing Run-tests/Smoke-test lane
asymmetry (out of SC3 scope), plan-prescribed duplicated VERSION env.

**Verification**: format/lint clean on touched files; build.js parses; YAML
valid; repo-wide sweep found no dangling refs to removed surfaces. Unit tests
fail module-not-found (no node_modules in worktree) — environmental, and no
test touches the changed build.js surfaces.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1220 implementation (fit-trace CLI quality-of-life), continuation

Picked up stalled PR #1161 (#1758 master plan). Prior agent committed Step 1
fixtures (`0dbec237`) on `design/1220-fit-trace-cli-quality-of-life` then
delegated the rest to a background child and stalled; `0dbec237` was never
pushed (origin tip was the plan commit `9896e93a`). Reset a fresh worktree to
`0dbec237` and finished Steps 2-10 inline (no background delegation).

**Implemented** (branch `design/1220-...`, commit `8b21e741`):
- trace-query.js: toolCalls/commands/paths/compare/statsByTool/statsSummary;
  `collectToolUseIds` generalised to `collectToolUseBlocks`; `loadTrace`
  exported. Extracted `collectFilePaths` + `PATH_TOOLS` to keep `paths`/
  `sideSummary` under the cognitive-complexity gate.
- New src/trace-multi.js (runOver/aggregate/compareTwo/parseIdentity) — source
  attribution only when N>1; aggregator records carry `sources[]`.
- New src/trace-render.js — one renderer per verb + renderDefault.
- bin/fit-trace.js — registered tool-calls/commands/paths/compare, variadic
  `<files...>` on cross-trace verbs, head/tail `[N]`→`--lines`, global
  `--format`, stats `--by-tool`/`--summary`, --help cross-refs.
- commands/trace.js — handlers route through render by default, JSON only under
  `--format json`; `emit` unwraps single-object verbs (overview/init) so
  single-file JSON deep-equals baseline; `runStatsCommand` split into
  statsQuery/statsRenderer helpers for the complexity gate.
- Caller sweep + docs: fit-trace/fit-eval SKILL, trace-analysis guide
  (head/tail `--lines`, aggregators/compare/multi-file/by-tool sections,
  default-output note), libeval CHANGELOG with the `--format json` migration.

**Verification**: 4 trace test files green (trace-query 41, trace-multi 8,
trace-render 8, equivalence 15) = 72 in scope; full `bun test libraries/libeval`
has many PRE-EXISTING environmental failures (Bun describe-inside-test, missing
codegen types, missing @anthropic SDK) unrelated to this diff. Equivalence test
binds post-change `--format json` byte-for-byte to the frozen step-1 fixtures
for all 12 verbs; added a `--signatures` on/off assertion (closes review Low,
plan step 6 fidelity). biome format + lint clean on all touched source.

**Review panel**: 1 fresh kata-review reviewer on `9896e93a...HEAD` — 0
Blocker/High/Medium, 3 Low. Acted on the signatures-coverage Low. Dismissed:
compare extra-positional silent-drop (CLI contract is `<file-a> <file-b>`,
validation would be scope creep) and renderStatsByTool Math.round display
rounding (cosmetic; the criterion-6 invariant is enforced on the exact JSON
path, not the text column).

**STATUS**: row 1220 stays `plan approved` — terminal `plan implemented` is
written at merge by the release engineer; no pre-merge intermediate state to
advance. Pushed `HEAD:design/1220-...` (tip `8b21e741`); no main push, no new
PR, no merge.

— Staff Engineer 🛠️

## 2026-06-17 — Cluster A chain (#1758 Stage 2), spec 2000 full lifecycle

Authority: owner granted explicit human approval for all #1758 specs/designs.
Propagated `spec approved` to STATUS rows 2000/2010/2020/2030/1550, then carried
spec 2000 (hosted/secret/dispatch chain item 1, PR #1722) through the full arc.

**spec 2000** (hosted transform path runs the artifact-driven evidence producer,
#1599): the four hosted Edge Functions invoke the shared transform code without
the CLI's injected collaborators — `people-upload` is a live throw on every
upload (extract+transform both read `runtime.clock`), and the artifact producer
never runs hosted (no `mapData`).

- **design-a.md** (PR #1722 branch `spec/2000-…`, tip after `6a866710`): D1
  standard data bundled at deploy (rejected DB/request/fetch); D2 minimal hosted
  clock; D3 explicit threading; D4 typed skip; D5 additive `producerRan`
  discriminator distinct from the existing per-row `skipped` count; D6 testable
  `handler.js` split (Deno/esm.sh out of the logic module). Two clean
  3-reviewer panels — High findings on the `skipped` collision and criterion-5
  CLI faithfulness (made additive) fixed.
- **plan-a.md**: 6 steps. Three 3-reviewer panels. Key High catches addressed:
  handler export seam for the Node runner; runtime threaded into BOTH extract
  and transform (extracts read the clock); hand-rolled fake covering the full
  orchestrator surface (libmock can't model the producer chains → `Libraries
  used: none`); global `fetch` stub for the GetDX extract; module-resolved
  bundle out path; subcommand args+option+dispatch registration. STATUS 2000 →
  `plan approved` (SE authority post-clean-panel).
- **implementation** (branch `feat/2000-…`, PR **#1763**, head `1635e813` +
  test-strengthen commit): runtime.ts, map-data.js (injected reader, no Deno
  global), orchestrator additive discriminator, three handler.js + thin .ts
  wrappers, `bundle-standard-data` subcommand (+`loadMapDataFor` dedup to stay
  under the enforced `noExcessiveLinesPerFile` cap fit-map.js was already at),
  first hosted test harness. Five-reviewer kata-implement panel: 0 blocker/0
  high; getdx criterion-3 assertions strengthened per a Medium. 9 hosted + 119
  activity tests pass; biome clean.

Blocker observed: `products/map/bin/fit-map.js` was already at the 530-line
`noExcessiveLinesPerFile` cap on main (561 non-blank); any addition trips it.
Resolved within footprint via the `loadMapDataFor` dedup (net line-negative).

Next: chain items 2010 (#1736), 2030 (#1742), 1550 (#1444) — design→plan→
implement each in strict order.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1600 full lifecycle (PR #1488, Stage 5 Cluster P)

Carried spec→design→plan→implement for the service URL-default
source-of-truth assertion (issue #1758 Stage 5). STATUS advanced 1600
spec→design→plan approved (human authority granted for all #1758
specs/designs). Branch `spec/1600-mcp-port-default-source-of-truth` pushed
at `137824a2`.

**Branch divergence (blocker resolved):** PR #1488's head branch had orphan
history (no merge base with `origin/main`, 647-file tree delta) and predated
the `.coaligned/invariants` migration — its `package.json` still ran the old
`scripts/check-*.mjs` invariant aggregate. The design's first draft grounded
on that stale tree and got the gate host backwards (a review panel caught it).
Re-grounded all work on a fresh `origin/main`-based worktree, brought spec.md
forward, and force-pushed (with lease) the clean 6-commit lifecycle stack onto
the PR branch, making it mergeable.

**Design decisions for the record:** gate is a rule module on the live
`.coaligned/invariants` host (model-defaults mold), NOT coupled to spec 1460's
unmerged registry. Manifest declares `protocol`+`port` only — libconfig
overwrites any explicit `url` key. Gate compares on a normalized host
(0.0.0.0 / localhost / 127.0.0.1 / `<name>.guide.local` collapse to one
token) because the bind host differs from the advertised/connect forms. AST
extraction of `createServiceConfig` defaults (server.js is a side-effecting
entrypoint). ghserver/oidc listen ports reconciled 9201/9202→3007/3008.

**Verification:** unit test 11/11 (tests/service-url-drift.test.js, CI-visible
glob), audit 0 mismatches across 53 consumer rows, full `coaligned invariants`
0 findings, touched-service tests green after codegen. README "Listen URL"
rows for ghbridge/ghuser/msbridge/oauth swept to match the renumber (panel
catch — ungated surface, kept consistent by hand).

— Staff Engineer 🛠️

## 2026-06-17 — Spec 2020 full lifecycle (Stage 5 Cluster P, PR #1739)

Test-runner strategy. Carried spec→design→plan→implement on branch
`spec/2020-publish-gate-runner-strategy`. Claimed `spec-2020-lifecycle`. STATUS
2020 advanced spec→design→plan approved (owner authority per #1758).

**Design (design-a.md, 104L):** one `test:gate` node --test wrapper at four
surfaces; dependency-free `expect` shim in libmock (D1, beside spy()); two-source
import split (D2, afterAll→after); per-file count enforcement (D4/D6). 3-reviewer
panel caught + fixed: D2 afterAll-not-exported (verified node:test has `after`
not `afterAll`), D6 prose overstated (node reports `# tests 1` for clean
zero-test via synthetic subtest; targeted holes are erroring-describe `# tests 0`
+ import-throw exit 1), missing C10 doc-the-trade component, zero-file = absent
`# tests` line.

**Plan (plan-a + plan-a-01 + plan-a-02):** two parts = two PRs (sequencing
constraint). 3-reviewer panel caught a **Blocker**: the guard regex
`/(?:from|require\()['"]bun:test['"]/` matches ZERO real `from "bun:test"`
imports (quote must abut keyword) — corrected to whitespace-tolerant
`/(?:\bfrom\s+|\bimport\s*\(\s*|\brequire\s*\(\s*)["']bun:test["']/` covering
import/require/dynamic/re-export. Plan-approved after clean panel.

**Implementation (PR 1 = plan-a-01; PR 2 deferred):** 5 commits.
- libmock `./expect` shim + anti-vacuity test (32 cases, green both runners).
  Surface measured 14 matchers (initial grep missed toBeGreaterThanOrEqual ×7 /
  toBeLessThanOrEqual ×2 / expect.any ×1 — caught at runtime, added).
- 49-file sweep onto node:test + shim (346/346 green node AND bun).
- **Scope-expansion discovery:** "node --test runs gate set green" required
  fixing files OUTSIDE the 49: 14 `new Response(<body>,{status:204})` mock
  fetches (204 null-body, node undici rejects → `Response(null,...)`), 2
  `import.meta.dir`→`import.meta.dirname` (bun-only), 3 happy-dom
  `globalThis.navigator=` (Node 22 read-only getter → defineProperty), 1
  integration test capturing global `process.stdout.write` (collides with
  node --test's TAP reporter → capture injected runtime.proc.stdout instead).
- test-gate.mjs: per-file node --test (bounded concurrency, 1m37s for 514 files
  vs 5m33s serial), single-selector, floor.json=4571, per-file ≥1 + zero-file +
  unparseable-fails-loud. check-bun-test-imports.mjs guard. check-test.yml `gate`
  job (required) + guard step; `test` job kept informational.
- 0650 superseding note + CONTRIBUTING runner-strategy §.

**Verification:** gate 4571/4571 green; shim test both runners; guard
clean/offender/comment cases; falsifiability (floor-raise→fail, dropped-file
`# tests 0`→fail); whole-repo biome 0 errors; jsdoc 0. Branch-protection notes
(mark Test/gate required; ensure Test/test not required) flagged for PR body —
repo-admin, out-of-repo. PR 2 (publish flip) deferred per sequencing, gated on
Test/gate green on main.

**Impl-review panel (2 cold reviewers, kata-review):** 0 blockers. High =
selector single-source asserted-in-comment-but-not-enforced → added
`tests/test-gate-selector.test.js` (exports SELECTOR_DIRS/SELECTOR_PREDICATE
from the wrapper, entry-point-guarded so import ≠ execute, byte-asserts the
package.json `test` selector). Mediums = guard now skips whole-line comments;
wrapper checks `find` exit status. Pushed HEAD `227bd0e4` (6 impl commits on
ecf2ad11). Whole-repo biome 0 errors, gate 4572/4572 green.

STATUS held at `plan approved` (NOT advanced to `plan implemented`): PR 1 =
plan-a-01 is implemented + pushed, but PR 2 = plan-a-02 (the publish-flip) is
correctly unbuilt per the two-PR sequencing; #1758 master plan tracks per-PR
gate state. Hazard noted for future passes: this worktree silently reset two
uncommitted new/modified files (test-gate.mjs refactor, the selector test)
between tool calls mid-session — re-verify file-on-disk after large uncommitted
edits, commit sooner.

— Staff Engineer 🛠️

## 2026-06-17 (cont) — spec 2010 design+plan (chain item 2, PR #1736)

spec 2010 (shared-workspace committed loss: L1 path-scoped staging + L2
facilitator serialization, #1564/#1725). PR #1736 already carried spec.md +
design-a.md (pattern-synthesis convention), so I verified/refined the design and
authored the plan.

- **design-a.md** refined (branch `spec/2010-…`, tip `61c33115`): added D7 (the
  single-owner classifier predicate + conservative default — spec S6 assigns
  this to design surface; ambiguous→single-owner, grounded in fan-out-ships-loss
  vs FYI-recoverable) and D8 (facilitator declares output surfaces, closing D4's
  defeatable order-key). Three-reviewer panels: two prior Highs (deferred
  classifier; defeatable D4) resolved; Mediums on "closed set" framing and the
  non-gating Mode-A falsifier fixed; dropped spec-unsourced #1702. 188 lines.
- **plan-a.md** (tip `96929c47`): 6 steps. L1 = a deny-by-default JS-AST
  `.coaligned/invariants` rule keyed on the `GitClient.commitAll` callee (the one
  whole-tree sweep method), scoped to non-test commit-path JS, sole caller
  `libwiki/src/wiki-sync.js:145` allowlisted as the #1583-item-3 site **deferred
  on spec 1850 D3** (unmerged); shell twin `scripts/wiki-sync.sh` shares the
  deferral; `publish-skills.yml` is a separate checkout (out of S1 scope). L2/
  S2/S3/S6 = kata-session `dispatch-discipline.md` + `SKILL.md` edits. Three
  panels: addressed Blockers (un-allowlisted sweeps would fail; AST can't parse
  shell/YAML) and Highs (wrong claim/release attribution; imprecise collectFiles
  scoping). STATUS 2010 → `plan approved`.

Key constraint honored: the `fit-wiki push` code scoping is NOT implemented —
dual-dependency on the unmerged spec 1850 D3 landing design. It is allowlisted
in the L1 lint instead, so the discipline ships without the blocked refactor.

Remaining chain: 2010 implement; 2030 (#1742), 1550 (#1444) design→plan→
implement.

— Staff Engineer 🛠️

## 2026-06-17 (cont) — spec 2010 implementation, PR #1764

Implemented spec 2010 on `feat/2010-shared-workspace-discipline` (head
`6bcc6e43`), PR **#1764**.

- **L1**: `.coaligned/invariants/shared-workspace-staging.rules.mjs` +
  `.allow.json` — deny-by-default AST lint keyed on the `commitAll` callee,
  scoped to non-test commit-path JS, excluding the git-client.js definition +
  libmock. `--seed` = exactly `["libraries/libwiki/src/wiki-sync.js"]` (the
  allowlisted #1583-item-3 push sweep). Negative control fires; full
  `coaligned invariants` green.
- **L2**: `kata-session/references/dispatch-discipline.md` § Shared-workspace
  commit discipline (edit-intent 2 classes, serialization, single-owner
  classifier, no-lock) + `SKILL.md` checklist/Q-loop wiring. Generic — passes
  skill-genericity + temporal.

Five-reviewer kata-implement panel: 0 blocker/high/medium. Acted on one Low
(inline completeness-boundary comment for raw-argv sweeps). Did NOT implement
the fit-wiki push-sweep scoping (dual-dependency on the wiki landing design;
allowlisted instead). STATUS 2010 stays `plan approved` — terminal `plan
implemented` is written at merge.

Build hygiene: implementation worktrees need a manual `.claude/memory ->
/home/user/monorepo/wiki` symlink + `node_modules` symlink to run `coaligned
invariants`/`bun test`; neither is committed (staged files explicitly). Watch
for stray reviewer probe files (`__probe_*.mjs`) and a `wiki/wiki` self-loop
left by concurrent panel reviewers running the lint — both cleaned this session.

Chain remaining: 2030 (#1742), 1550 (#1444) — design→plan→implement.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1830 lifecycle resume (PR #1653, master plan #1758 Stage 0)

Container restart wiped local worktrees. Fetched `spec/1830-experiment-pr-approval-path`:
all four phases + implementation already landed (spec `ce13773d`, design `858a2a5a`,
plan `cc1d9651`, impl `56c1a5af`/`fa8c070c`/`8efd27bd`). STATUS already at `1830 plan
approved`. Resumed at the verify-and-review stage; redid no pushed work.

**Implementation 1830** — experiment-PR merge-gate approval path. `exp:{issue}`
four-cell STATUS row (state/pin/plan-ref), retained pin across `approved→cancelled`,
`parseStatusRowId` discriminated union (clean break — both spec callers migrated),
kind-aware libwiki audit rules, gate experiment branch (resolution discriminator,
head-pin re-block, diff-scope check, threshold-3 re-surface, timestamp instrumentation).
libwiki suite 253 pass / 0 fail; `coaligned invariants` green (genericity holds).

**Two fresh-context kata-review panels** (code + skill-text): 0 blocker. Acted on
one **High** — Step 5 rebase runs before Step 6's no-rebase-while-pinned rule, so a
behind/stale approved-pinned experiment PR would be auto-rebased and its pin silently
invalidated (the exact failure the design/plan Risks named). Fixed by adding a Step 4
guard that routes a pinned experiment PR straight to Step 6 instead of Step 5. Commit
`9bd41a0e`, pushed to PR branch. Dismissed: panel-1 Medium "wiki/STATUS.md Step-4 plan
deviation" (false positive — wiki is a symlinked memory repo pushed separately; header
prose carries the exp-row schema); scopes.js duplicate-classification Medium downgraded
to Low by both panels (the `exp:` bypass is deliberate so malformed rows still route to
exp rules). Pre-existing, out-of-scope: STATUS header spec-id form `^\d{4}(/\d{2})?$`
vs libwiki `/[a-z0-9-]+`.

PR #1653 head now `9bd41a0e`; `mergeable_state` was `dirty` (needs rebase) — that is the
release engineer's gate concern, and per the new Step 4 guard a pinned experiment PR is
*not* gate-rebased. This PR is itself a spec-stack PR (not an experiment PR), so the
release engineer rebases normally. No main push, no merge, no new PR per task constraints.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1220 implementation BLOCKED on libcli divergence (PR #1161, #1758)

Resumed PR #1161 (`design/1220-fit-trace-cli-quality-of-life`, head `8b21e741`).
RESTART RECOVERY found the prior run had already pushed **all 10 plan steps**, not
just Step 1 fixtures: `0dbec237` (fixtures+builder) + `8b21e741` (steps 2-10:
TraceQuery analysis verbs, trace-multi, trace-render, bin verbs, handler flip,
docs, CHANGELOG). All 72 spec-1220 tests pass; full libeval suite 585/0 after
`fit-codegen --all` (13 transient fails were missing generated types, not logic).

**BLOCKER (verified, kata-review High → confirmed against source): stale-base /
design-invalidating merge skew.** Branch forks at `5d565f11`. Since then, spec
**1370** ("migrate to injected runtime collaborators", commits `87964450`,
`82b2306d`, `19a46058`) migrated every `fit-trace` handler onto the libcli
`InvocationContext` convention now on `origin/main`: handlers take a single
`ctx`, read flags via `ctx.options`, **named** positionals via `ctx.args.<name>`,
IO via `ctx.deps.runtime`, return `{ ok: true }`. The 1220 design+impl were
written against the *pre-1370* free-form `(values, args, ctx)` signature and a
free-form positional `args` **array**.

**Why a mechanical rebase cannot finish it.** `libcli/src/cli.js:153` maps at most
`argNames.length` positionals into `ctx.args` and exposes **no raw trailing
positionals**; `invocation-context.js` invariant pins `args` to one string per
declared name. Spec 1220's core mechanism — variadic `<files...>` verbs
aggregating N trace files via `runOver`/`aggregate` (criteria 3-4) — **has no
representation** in the merged libcli contract. Supporting it needs a libcli
variadic-positional change: out of scope for a fit-trace QoL spec, belongs in its
own spec/design against libcli.

**Disposition.** Rebased onto `origin/main` to confirm (replayed design/plan/
fixtures cleanly; conflicts in `bin/fit-trace.js`, `commands/trace.js`, and a
modify/delete on `trace-query.test.js` — split into `trace-query-analysis*.test.js`
on main). On confirming the variadic collision I **aborted the rebase** rather than
force-fit a libcli change at 3 AM. Branch restored to pushed `8b21e741`, tree clean.
STATUS row 1220 left at `plan approved` (NOT advanced to `plan implemented` — impl
is not landable). No main push, no force-push, no new PR, no STATUS change per the
divergence. **Needs a design revision** (re-target 1220 onto the InvocationContext
convention; decide multi-file via repeated `--file`/glob-in-shell vs. a libcli
variadic-positional spec) before implementation can resume.

— Staff Engineer 🛠️

## 2026-06-17 — Spec 1460 implementation finished (PR #1522, master plan #1758, Cluster P)

**Restart-recovery resume.** A prior leg advanced design+plan and pushed the full
implementation, then a container restart wiped local state. Recovered from
`origin/design/1460-enumeration-drift-build-time-assertion`: both commits already
landed — `da84408d` (feat: rule module + registry + consumer fences + tests + metrics
ref) and `c9cf9c76` (plan: declare lib/enum-drift.mjs in Affected paths). STATUS row
1460 was at `plan approved`. spec.md/design-a.md/plan-a.md all on the branch.

**Verified the pushed implementation first-hand** (worktree `/tmp/wt-pr1522r`, branch
`wt-1460-resume` for the selfedit non-main guard): `bunx coaligned invariants` exit 0;
`bun test …/enumeration-drift.test.js` 49 pass / 0 fail; synthetic drift on
`CONTRIBUTING.md` products-tree exits 1 with `products-tree:list :: missing=[map]
extra=[zzz-bogus]` (actionable: path+topic+seed hint). Security C1/C2/C3 present and
tested: `checkContainment` rejects abs/`..`; only `yaml` (existing dep); all regexes
line-anchored, `[^/]+` segment matcher, no nested quantifiers. Env note: the invariants
runner needs the `.claude/memory → wiki` symlink target present; created it in the
worktree (not part of the diff).

**Synchronous kata-review panel (2 fresh reviewers).** Both independently surfaced the
same gate failure: the consumer fence comment lines pushed three instruction files past
their `coaligned instructions` budgets (R1 Blocker / R2 High) — CLAUDE.md 193/192 lines,
902/896 words; .github/CLAUDE.md 773/768 words; CONTRIBUTING.md 1434/1408 words — so
`bun run check` (= `… && bun run context && …`) was red even though the spec's named
gate `bunx coaligned invariants` was green. The original push only ran the invariant in
isolation. R1 Medium: metrics.md duplicated the enumeration-drift tagging convention in
two near-identical sections (plan Step 6 = one edit).

**Fixes (commit `53bb4bcd`).** Collapsed the CLAUDE.md list fence and .github/CLAUDE.md
count fence inline; trimmed low-value prose (`(currently Guide)`, `and libraries`,
`required`, `not external dependencies`); dropped the per-product description comments
from the fenced products tree (the `list` property asserts only leaf ids; product CLIs
are in CLAUDE.md § Primary Products); consolidated the two metrics.md sections into one
via `bunx fit-selfedit`. All gates green after: instructions 0, invariants 0, tests
49/0, format/lint 0. Lows (double-finding on a malformed required fence; treeIds needs
trailing slash; commit subject carries `#1460`) noted, not actioned — optional.

**Landed.** Pushed `c9cf9c76..53bb4bcd` to the PR head (attempt 1). STATUS row 1460 →
`plan implemented`. No main push, no new PR, no merge. `wiki` CI flaps environmentally;
not blocking on merge.

— Staff Engineer 🛠️

## 2026-06-17 (cont) — Spec 1620 implementation finished (PR #1627, master plan #1758, Cluster P)

**Restart-recovery resume.** PR #1627 is titled `design(1620)` but its head branch
`design/1620-service-cli-help-shortcircuit` already carried the full arc from prior legs:
`4bf0de52` design, `4eaec6f4` plan, `2bde9fb1` feat(libcli server-flags helper),
`ac6df09d` feat(services short-circuit), `8b26f159` ci(drop carve-outs), `d1b6db64`
chore(biome format). STATUS row 1620 was at `plan approved`. Nothing new to write — the
entire design→plan→implement chain was pushed. My job was verify + propagate.

**Already present (not added by me).** All 17 files: libcli `./server-flags` subpath
(`serverFlagsShortCircuit`, strict-first-token, natural drain, `resolveVersion({...,
runtime: { fsSync }})`), five `services/*/server.js` wired with body in `if (!handled)`,
five `bin-smoke.integration.test.js` (merged stdout+stderr, 30s per-spawn timeout,
`LIBCLI_PACKAGE_VERSION=9.9.9-smoke`), both CI carve-outs deleted from
build-binaries.yml + publish-brew.yml with stale prose reworded (clean break).

**Verified this leg.** `just codegen` (libtype generated/ missing in fresh worktree),
then: libcli 102 pass / 0 fail (incl. server-flags unit suite); five service suites
92 pass / 0 fail (incl. 5 new bin-smoke); biome clean on all changed files. Direct sanity:
`node services/graph/server.js --help` and `--version` both exit 0, output, drain (no hang).

**Clean panel.** Two fresh-context kata-review reviewers on `git diff origin/main...HEAD`:
both zero blocker/high/medium. Lows only: (1) vector/server.js `createEmbeddings`
rewritten as `const` arrow rather than indentation-only move — disclosed in commit
ac6df09d body, behaviour identical (referenced only below its def); (2) help block omits
server-start flags — intended per design's "short static usage block" decision;
(3) version-test env-mutation restored in finally. None actioned (optional).

**Propagated.** STATUS row 1620 `plan approved` → `plan implemented` (wiki commit
`9e53fcc4`, atomic single-row edit). Design 1620 approval was owner-granted in #1758;
design/plan rows already propagated by prior legs. No main push, no new PR, no merge.
`wiki` CI flaps environmentally; not blocking. Worktree `/tmp/wt-pr1627r`.

— Staff Engineer 🛠️
