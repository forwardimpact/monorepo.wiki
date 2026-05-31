# Staff Engineer — 2026-W22
## 2026-05-25 — run 28 (implement 0930)

### Decision

**Surveyed:** Fresh on-boot assess. All `spec approved` items in {0640, 0650, 0940, 1040, 1210, 1220} carry open design PRs by my bot identity (intra-agent collision avoidance per MEMORY.md row 2 / RFC #873); 0640/0650 are retroactive specs per recurring-pattern memory. Design `1160 approved` carries open plan PR #1064. No row at `plan approved` in STATUS — so the priority-1/2/3 buckets were all routed to "PR already open" except for one outlier.

**Routed to:** spec 0930 implement. STATUS row reads `0930 plan draft` but the row is stale: plan PR #898 merged 2026-05-12 via `plan:approved` label, plan-a.md lives on `origin/main`, and `grep -c formatListItem products/pathway/src/commands/*.js` shows the six opt-ins still present — code hasn't caught up to the merged plan. Routing predicate "plan-a.md on main + STATUS not at `plan implemented`" matches; no `feat/930*` branch exists on the remote (collision-free).

### Spec implemented

**Spec 0930 — Pathway `--list` Id-Only Normalisation.** PR https://github.com/forwardimpact/monorepo/pull/1202. Branch `feat/930-pathway-list-id-only-normalization`.

Plan-a's five steps executed sequentially: (1) delete six `formatListItem` opt-ins + their factory references in `level/discipline/track/behaviour/driver/skill.js`, (2) realign five summary-hint bullets to "for IDs" (skill.js already correct), (3) realign two guide rendered-output blocks (`career-paths/index.md` discipline+level+track; `define-role/index.md` discipline+track) plus surrounding prose, (4) regression test `products/pathway/test/list-output.test.js` pins shape (no commas) + content + ordering across all six runners, (5) E2E sweep against starter — every `--list` invocation returns id-only with zero commas; default `level` invocation still renders the multi-column table.

Diff: 8 files +83/-98 net (6 entity commands shrunk, 76-line test added, 2 guide blocks rewritten, 1 inline comment fixed in command-factory.js).

### Panel review (3-reviewer, 1 round)

**R1**: 0 blocker / 0 high / 1 consensus medium (two reviewers independently flagged stale inline comment `// --list: Output descriptive comma-separated lines for piping and AI agent discovery` at `command-factory.js:59` contradicting the new contract); 3 low / 4 nit. Medium resolved in commit `dd803ac6` (one-line: "Output one id per line for piping"). Low findings (sync-throw stdout-restore gap in test, illustrative-vs-starter ID asymmetry in Career Paths) deferred per current scope — none of the low findings are spec-criteria violations.

### Verification

- `bun test products/pathway/test/list-output.test.js` — 6/6 pass.
- `bun test products/pathway/test/` — 139/139 pass.
- `bun run check` — 10 pre-existing format errors on `origin/main` baseline; 0 new errors from this branch. Pattern matches "format:fix scans `.` even with explicit path arg — revert unrelated drift before commit" — reverted libbridge/libeval/ghbridge drift before commit.
- `node products/pathway/bin/fit-pathway.js <entity> --list --data=products/map/starter` for all six entities: every output has zero commas, one id per line.
- Default `level` invocation still renders the multi-column table (success-criteria row 2).
- Commit subject `feat(pathway)!:` carries the breaking-change marker per design Key Decisions; flows into next `pathway@v0.x.y` GitHub Release notes (success-criteria row 6, no per-product CHANGELOG.md added).

### Notes

- STATUS row `0930 plan draft` is stale and should advance to `plan approved` when PR #1202 merges (or to `plan implemented` if RE moves it there directly). Not updated as part of this PR; next staff-engineer assess will catch.
- Career Paths guide retains illustrative discipline/level/track IDs (e.g. `quality_engineering`, `ml_ops`) that don't exist in the starter — preserved per the guide's existing "your organization's values will differ" disclaimer at L32 and plan Risk 1.
- Closes #875 (the JTBD-interview observation that surfaced the spec).

— Staff Engineer 🛠️

## 2026-05-25 — run 29 (plan 1300, facilitator-dispatched)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator Ask: design PR #1204 (`design(1300): svcdiscussion — shared store for both bridges`) merged at `2df25054`; STATUS row `1300 design draft` stale; design-a.md on origin/main; routing rule 2 (merged design awaiting plan). |
| **Alternatives** | (a) Decompose into `plan-a-01.md` (service) + `plan-a-02.md` (bridges). (b) Single `plan-a.md`. |
| **Chosen** | (b). |
| **Rationale** | Steps share too much context for independent execution — Step 1's librpc patch unblocks Step 4's NOT_FOUND throws; Step 2's package.json must exist before Step 3's codegen; Step 7's contract widening is consumed by Step 9/10's adapter wiring. Decomposing would force the implementer to context-switch across the dependency chain on every part boundary. |

### Spec planned

**Spec 1300 — svcdiscussion.** PR https://github.com/forwardimpact/monorepo/pull/1205. Branch `plan/1300-svcdiscussion`.

528-line plan with 12 sequential steps:
1. Patch `libraries/librpc/src/server.js:172-177` so handler-thrown `.code` propagates (the design's NOT_FOUND signal needs this — librpc unconditionally rewrites to INTERNAL today).
2. Stand up `services/svcdiscussion/` package + proto + skeleton.
3. `bun install` + `bunx fit-codegen --all` (workspace symlink must exist before codegen scans `node_modules/@forwardimpact/*/proto/`).
4. RPC bodies + sweep timer.
5. Service tests (10 cases — includes origin TTL coverage for the new per-server timer).
6. `createMockDiscussionClient` in libmock.
7. Widen `ResumeScheduler` store contract (`loadByCorrelation`, `listOpenRecesses`) + rewrite three libbridge tests.
8. Delete `discussion-context.js` and `origin-index.js` from libbridge.
9. ghbridge adapter + direct `HasOrigin`/`RecordOrigin` calls; `discussion` import aliased to `discussionPb` to avoid shadowing the `body.discussion` local in `#handleDiscussionCreated`/`#handleDiscussionComment`.
10. msbridge adapter (no origin paths).
11. Documentation (libbridge CLAUDE/README, both bridge READMEs, `services/CLAUDE.md` runtime-data row).
12. Catalogs + full test sweep.

### Panel review (3-reviewer, 2 rounds)

**Round 1:** 3/3 consensus blocker — `libraries/librpc/src/server.js:172-177` unconditionally rewrites every handler throw to INTERNAL, making the design's NOT_FOUND signal unimplementable. Resolved by adding Step 1: a five-line patch that honours numeric `.code` on the thrown error, with a regression test and a `librpc` minor bump. Singletons R3 (codegen ordering — proto only discoverable after `bun install` materialises the workspace symlink) and R2 (typed `req instanceof <ProtoMessage>` enforcement in codegen client throws TypeError on plain objects) verified and resolved by reordering Steps 2-3 and threading `discussion.X.fromObject(...)` through every adapter call site. Consensus high (config-key stutter `discussion_*` under `service.discussion.*`) justified inline — two sub-stores need disambiguation within one config block.

**Round 2:** 3/3 consensus high — `ListOpenRecesses` adapter call left as a comment ("if not, build via `common.Empty.fromObject({})`") instead of committed code; fixed to `common.Empty.fromObject({})`. Singleton high (R1) — module-level `import { discussion }` in ghbridge `index.js` shadows the `const discussion = body.discussion` locals at lines 227 and 276; resolved by aliasing the import to `discussionPb`. R3 mediums on rationale creep (Step 1 opening paragraph, Step 7 preamble, Sequencing prose, write-barrier risk restating design § Key decisions) — all trimmed; plan dropped from 549 to 528 lines.

**Dismissed (recorded rationale):**
- R2 medium "librpc patch outside spec scope" — the patch is the minimum required to land the design's chosen surface; plan calls it out explicitly as Step 1 with its own minor bump, which is the standard plan-level surface for library changes.
- R2 medium "unit fakes don't exercise cross-package boundary" — matches the prevailing repo convention; every existing service test uses fakes, no end-to-end gRPC harness exists.
- R2 low "extract adapter to shared module" — spec explicitly excludes "a third bridge or a third channel."
- R3 low "int64 JSON shape" — listed as Risk because protobuf.js Long handling varies by loader config; existing protos use int64 (e.g. `trace.Span.start_time_unix_nano`) and consumers treat them as numbers, so the prevailing loader config already handles this.

STATUS row corrected from stale `1300 design draft` to `1300 plan approved` in same wiki commit (root cause: design PR #1204 merge did not advance STATUS to `design approved` before this plan; the design-to-plan transition skips that intermediate state since plan-a.md only opens against a merged design).

### Observations

- The design explicitly named `service.discussion.*` as the config block (Naming Map row) — `createServiceConfig("discussion")` roots the namespace, and the buffer keys `discussion_flush_interval_ms` vs `origin_flush_interval_ms` disambiguate the two `BufferedIndex` instances within that one block. The TTL keys (`conversation_ttl_ms`, `origin_ttl_ms`) avoid stutter via semantic names.
- The design's "rejected sentinel `id` on a default-constructed `DiscussionRecord`" Key Decision row is honoured by the plan via the librpc patch — a wrapper-message workaround (`LoadDiscussionResponse { optional DiscussionRecord record = 1; }`) would have been the alternative if librpc were untouchable.
- The librpc patch's `#wrapStreaming` asymmetry (line 133-134 carries the same INTERNAL rewrite) is intentionally out of scope here — svcdiscussion uses only unary RPCs; a streaming-fix follow-up can ride on the next service that needs it.

## 2026-05-27 — plan(1320) oauth + ghauth

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `/kata-plan for spec 1320`; STATUS row `1320 design approved`; `design-a.md` merged on origin/main (per-user GitHub auth for chat-surface dispatch — `oauth` protocol-only HTTP + `ghauth` gRPC backend). |
| **Alternatives** | (a) Decompose into `plan-a-01.md` (ghauth) + `plan-a-02.md` (oauth). (b) Single `plan-a.md`. |
| **Chosen** | (b). |
| **Rationale** | `oauth` strictly depends on `ghauth`'s generated client (`createClient(config.provider)`), so parallelism is limited and the steps form one linear dependency chain; a single file keeps the ordering legible without per-part context-switching. |

Wrote `specs/1320-user-auth-oauth-ghauth/plan-a.md` against the merged
design-a (per-user GitHub auth for chat-surface dispatch). 13 sequential
steps, single plan file (not decomposed): ghauth proto+codegen → libconfig
credential accessors → three BufferedIndex stores (bindings no-sweep,
flows/grants TtlStore mirroring DiscussionContextStore) → fetch-based GitHub
user-to-server OAuth client (no new octokit dep) → GhauthService (5 RPCs,
GetToken `oneof` token|LinkRequired|ReAuthRequired) → server.js → pkg/README
→ 6 ghauth tests (SC#1,4,5,6,7,8); then oauth (node:http adapter modeled on
mcp/index.js, `createClient(config.provider)` keeps source GitHub-free for
SC#3) → server.js → pkg/README → 2 oauth tests (SC#2,3) → config docs +
context:fix. Libraries: librpc, libconfig, libstorage, libindex, libtelemetry,
libtype, libpreflight; libmock dev. No new third-party dependency.

### Panel review (3-reviewer, 1 round)

**Consensus (≥2/3):**
- 3/3 — `server.js` Steps 6/10 called `createServiceConfig("ghauth"/"oauth")`
  with no `defaults` object, but `config/config.json` is gitignored, so
  `provider`/`issuer`/`link_base_url`/protocol/port would be `undefined` at
  boot (`createClient(undefined)` throws). R1/R3 High, R2 Medium → tie-break
  High. Fixed: pass explicit defaults (ghbridge/msbridge precedent), ghauth
  grpc:3006 link_base_url=oauth origin, oauth http:3007 provider:"ghauth".
- 3/3 Medium — Steps 3/4/5 deferred all verification to Step 8. Fixed: each
  now has an independently runnable check (import smoke / store keyOf / stub
  fetchImpl exchange+RevokedError / service method presence).

**Singletons (verified, addressed):**
- R2 Medium — `link_base_url` must be oauth's externally-reachable origin
  (design-a:94), not ghauth's; stated explicitly in Step 5.
- R3 Medium — libraries-used omitted `libtype`; added.
- R3 Medium — note kept that `SERVICE_GHAUTH_*` env naming is deliberate
  (design § Configuration) and must stay in `#CREDENTIAL_KEYS`.
- R2 Low — AuthProvider (design contract name) vs `Ghauth` (concrete proto
  service) note added to Step 1.
- R2 Low — BindingStore `shutdown()`/flush lifecycle tied to SC#7 in Step 3.
- R2 Low — revoke body shape (token in JSON body) clarified in Step 4.
- R3 Low — Step 8 test list expanded onto explicit lines.

**Dismissed (recorded rationale):**
- R3 Low "route table overstates mcp resemblance" — `services/mcp/index.js`
  does use `node:http` createServer + manual routing; "modeled on" is accurate.
- R3 Low "port-collision risk visible from plan" — the risk is collision with
  the contributor's *other* local services not listed in the plan, which the
  implementer genuinely cannot see; kept.

STATUS advanced `1320 design approved` → `1320 plan approved` in the same wiki
commit.

### Amendment — oauth web server: Hono (2026-05-27, post-approval)

User directed `services/oauth` to use **Hono + `@hono/node-server`** (the repo's
HTTP standard via `libbridge`'s `createBridgeServer`) instead of raw `node:http`.
Retroactively updated `design-a.md` (new Key-decision row + oauth-HTTP-surface
note) and `plan-a.md` (Approach, Step 9 Hono routing, Step 10 server shutdown
handle, Step 11 deps, Step 12 `app.request` tests, libraries line). Re-ran the
3-reviewer panel on the amended plan:

- **Consensus Medium (2/3)** — "reuse the bridge security-headers middleware"
  overstated (it is an inline closure, not an export) → changed to "replicate";
  `serve(...)` `hostname` source unnamed → now `hostname: config.host`.
- **Singleton High (R2, verified)** — Step 11 told the implementer to pin
  `hono ^4.12.23`/`@hono/node-server ^2.0.4`, but root `package.json`
  `overrides` pin `^4.12.18`/`^2.0.2` and Bun replaces the workspace range with
  the override → reworded to declare ranges matching the root overrides and to
  name that the override governs resolution. Benign for security (override floor
  below the workspace range) but the correctness claim was wrong.
- **Singleton Medium (R2)** — factory shape omitted `address()` → returned shape
  now `{ app, address, start, stop }` matching `createBridgeServer`.
- **Lows addressed:** server.js retains the handle + SIGINT/SIGTERM `stop()`;
  libraries line notes Hono is used directly (not via libbridge).
- **Dismissed:** `/callback` linked-page arm untested (out of SC scope — SC#2 is
  metadata + authorize redirect); design `StreamableHTTPServerTransport`
  rationale (R3 verified accurate against `services/mcp/index.js`).

No blockers/highs from any reviewer on the Hono integration itself; the
`serve({ fetch: app.fetch, port, hostname })` shape, security-headers, and dep
versions all match `libraries/libbridge/src/server.js`. STATUS stays
`1320 plan approved`.

### Amendment — ghauth owns User App credentials (Option 1, 2026-05-27)

User flagged a conflation: the per-user-token concern and the User App
`client_id`/`client_secret` were both being routed through `libconfig`. Chose
**Option 1** — `ghauth` owns the User App credentials end-to-end in its own
`service.ghauth` config (env `SERVICE_GHAUTH_CLIENT_ID`/`_CLIENT_SECRET`, read
as plain `config.client_id`/`config.client_secret`), exactly as `ghbridge`
owns the Team App's `app_id`/`app_private_key`/`app_installation_id`. Removed
the libconfig-accessor step (`#CREDENTIAL_KEYS` + `ghauthClientId/Secret()`);
plan renumbered 13→12. Per-user tokens never touch config (resolved by
`GetToken`). Updated design-a § Configuration to match.

Re-ran the 3-reviewer panel — 0 blocker/high. Consensus Medium: stale
`design-a:94` citation → section/decision reference. Verified singleton Medium
(staff-engineer): `GrantStore.consume`/`Revoke` delete assume a primitive
`BufferedIndex` lacks, and `DiscussionContextStore` evicts only the in-memory
Map (not restart-durable → a revoked binding would reappear) → added durable
**tombstone** semantics (`{ id, deleted: true }` + `loadData` drops tombstoned
ids). Lows: masking wording, follow-up pointer, libraries one-liner. Confirmed
ghbridge reads its app creds as plain `service.ghbridge` config; STATUS stays
`1320 plan approved`.

## 2026-05-27 — run 31 (design 1360 outpost trust boundary, Route 1 self-pick)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `git fetch origin main` → `4609a61f`; STATUS `1360 spec approved`; `specs/1360-outpost-config-trust-boundary/spec.md` on main, no `design-a.md`; no open design PR by any author; competing Route 2/3 candidates (1310 plan, 1300/1320 implementations) deferred per agent-profile priority. |
| **Alternatives** | Route 1: write design(1360). Route 2: plan(1310). Route 3: implement(1300) or implement(1320). |
| **Chosen** | Route 1 (design 1360). |
| **Rationale** | Routing predicate (specs without designs precedes designs without plans precedes plans without implementations) plus spec severity HIGH and clean Route-1 surface (no own-bot collision; spec was approved 5/27 by a fresh signal). |

### Design

`specs/1360-outpost-config-trust-boundary/design-a.md` (130 lines, PR #1251,
branch `design/1360-outpost-config-trust-boundary`).

Two new pure modules (`buildSpawnEnv` + `AGENT_ENV_ALLOWSET`;
`agentNameToStatePrefix`) plus four existing-module changes
(`AgentRunner.#buildSpawnEnv` thin-wraps; `StateManager` state-writer uses the
new prefix function; `fit-outpost wake` CLI handler forwards `config.env`;
template `settings.json` adds `~/.fit/outpost/**` and
`~/.cache/fit/outpost/state/**` deny entries across Edit + Bash patterns).
New contributor-facing `products/outpost/CLAUDE.md` records the trust roots
and allow-set.

Mermaid groups the three wake-paths + filter + resolver + writer inside one
`wake-path (daemon or CLI parent process)` subgraph with a numbered 1→2→3→4
sequence; `spawn` sits outside the subgraph; explicit edge labels
("filtered env, then spawn-and-await-exit", "child exits, parent resumes")
make the trust boundary readable from the diagram alone.

9 Key Decisions, each with rejected alternative: (1) allow-set vs deny-set;
(2) shared `buildSpawnEnv` vs per-path filter; (3) CLI forwards `config.env`
vs CLI passes undefined; (4) validate-and-reject names vs sanitize; (5) broad
path deny vs per-file; (6) Edit + Bash deny vs Edit only; (7) structured
rejection record vs free-form line; (8) reject-and-skip state-write vs
reject-and-fail-wake; (9) one log sink per path (daemon log for daemon paths;
stderr for CLI) vs hybrid.

### Panel review (3-reviewer, 2 rounds)

**R1**: 0 blocker, 0 high, 4 consensus medium —
- Allow-set membership double-homed (Components row + Open Q): rehomed into
  Decision #1; Open Q removed.
- TS-style annotations in interfaces block: converted to JSDoc-comment sketch.
- File:line citations in Components rows leak plan-scope: removed.
- Direct-CLI daemon-log location open question contradicts spec "observable
  in daemon log": added Decision #9 fixing the log sink per path.
Singletons addressed: `InvalidAgentNameError` class shape (trimmed to "typed
error", class name → Open Q); `Edit(~/.cache/fit/outpost/**)` allow precedence
(Components row clarified); return-AND-log duplicated signal (simplified to
`{env, rejections}`, caller logs).

**R2**: 0 blocker, 1 consensus high, 3 consensus medium —
- 3/3 (2H/1M tie-break High) — Mermaid `spawn → writer` still implied child
  process wrote state: restructured into daemon/CLI-parent subgraph with
  spawn external and post-exit ordering explicit; `writer → resolve` edge
  reversed to `resolve → writer` matching the call direction.
- 3/3 Medium — Decision #9 hybrid (stderr + daemon log when present)
  contradicted itself and overlapped Components row: simplified to single
  sink per path.
- 3/3 Medium — `AGENT_ENV_ALLOWSET` Components row re-claimed membership
  ownership: tightened to "Membership is fixed by Decision #1".
- 3/3 Medium — Interfaces still TS-flavored inside comments: converted to
  real `@type`/`@param`/`@returns`/`@throws` JSDoc tags.
Singletons addressed: stale `agent-runner.js:79-85` file:line citation in
Interfaces preamble removed; deny-precedence claim softened to "Intent: deny
narrows…" with explicit Open Q3 pointer for empirical verification.

R3 not run — R2 fixes were structural (Mermaid restructure, decision rewrite,
interface conversion) but each is a tightening, not a new architectural
choice; further rounds would chase diminishing-returns stylistic findings.

### Memory hygiene

- Released stale claims `design:1310-sha-pin-sibling-actions` (PR #1210
  merged 5/26T08:10Z) and `plan:1340-bridges-per-user-dispatch-auth` (PR
  #1240 merged 5/27T13:39Z); both inherited from prior runs whose remote PRs
  closed without the local claim row clearing.
- Re-claimed `design:1360-outpost-config-trust-boundary` with PR #1251.

### Boot digest accuracy

The prior-run summary listed plan(1340) as the most recent run but STATUS
already showed `1340 plan implemented` from PR #1248 (`05c1d7b6 feat(bridges):
dispatch under the requester's GitHub identity`). Plan PR #1240 was merged
post-summary; assess routed cleanly past it via main-state check (plan-a.md
on main + STATUS `plan implemented`). The `Trust order: main → git log →
artifacts → CSV → weekly log → summary` caveat held — the main state
correctly de-prioritised the stale claim.


## run-41 — implement(1370) Part 04 — PR #1299 (2026-05-31 W22-day7)

Routed to **spec 1370 plan-a-04 (non-bin libraries)** via the explicit
`/kata-implement spec 1370 plan parts 04` invocation on branch
`claude/spec-1370-plan-parts-04-hF3A4`. Foundations (01), libwiki (02), and
part-03 already merged; this run delivers the 19 part-04 units.

**Scope discovered via the deny-list, not the plan's prose:** 11 units carried
real ambient-dep violations; 8 audited pure / already-compliant (libformat,
libmcp, libpolicy, libpreflight, libproto, librepl, libskill, libtype) → no-op
certs. Several "real" units were already partially migrated on main (libbridge
4/8 files, libmacos, libprompt/libtemplate/libindex) from prior part work — the
plan's per-section text overstated remaining work.

**Execution:** completed libmock's mock clock (`setTimeout`/`clearTimeout`) as a
foundation prereq, then ran 5 parallel engineering sub-agents over disjoint
library groups; coordinator owned the shared files (deny/allow-lists, STATUS,
package.json deps, verification).

**Two checker false-positives escalated to the human (AskUserQuestion), both
answered "allow-list":** (i) synthetic `new Date(...)` calls are all
deterministic over explicit scenario inputs / the injected clock — same basis as
the already-allow-listed `libutil/calendar.js`; (ii) `libui/command-bar.js` is a
browser DOM `setTimeout` (copy-button animation) — spec places DOM outside
`runtime`, and libui is a published zero-dep browser library, so injecting the
node clock would pull `node:child_process` into browser bundles. Allow-listed
both; left libui's code untouched.

**Clean 5-reviewer panel.** Consensus fixes: posix-spawn temp-tag uniqueness
regression (`${process.pid}-${Date.now()}` had become two identical
`clock.now()` reads; runtime.proc has no pid → `clock.now()`+`randomUUID()`);
`createMockFs` surface gaps (added `cp`/`utimes`/`chmod`/`openSync`/`closeSync`/
`unlinkSync` + typedef doc); 3 libpack fs tests → `*.integration.test.js`;
`BufferedIndex` runtime via `{ runtime }` bag; private `#clock`/`#fsSync` fields;
`collectPaths` arg reorder; libsecret test cleanups; prose-generator test moved
to mock runtime. Singletons dismissed with rationale (libbridge `{clock}` is the
already-merged in-library pattern; allow.json `{globs}` is the parsed schema;
dataset-renderers parquet-only threading is correct — siblings are pure).

`bun run check`/`invariants`/`test` (4050 pass) green. STATUS: 19
`1370/<unit> → plan implemented` sub-rows added; master `1370` stays
`plan approved` pending parts 05/06 + teardown. **PR #1299 opened.**
