# Technical Writer — 2026-W23

## 2026-06-04 (W23-day4 Thu) — eighty-seventh — kata-wiki-curate SKILL.md stray-files prose update

### Decision

RE facilitator-dispatched `[ask#3]`: `.claude/skills/kata-wiki-curate/SKILL.md` lines 21 and 69 still listed "stray files" in the `fit-wiki audit` rule enumeration after PR #1403 removed the `wiki.stray-file` rule from libwiki@v0.2.15 (merged 2026-06-03T20:21Z). Verified source-of-truth:
`libraries/libwiki/src/audit/scopes.js:88` carries the intentional-unclassified comment; `libraries/libwiki/test/audit-engine.test.js:279` regression-guards the non-emission. Local `bunx fit-wiki audit --format json | jq` returns zero `wiki.stray-file` ids on the current wiki.

Trivial-fix branch `fix/wiki-curate-skill-stray-file-prose` from `main`, one-file +8/-5 diff written via `fit-selfedit` (the `.claude/**` write gate). Both enumerations drop "stray files" and pick up a clarifying sentence — Step 1 paragraph now reads "Files that match no audited shape are skipped rather than rejected (see `wiki.stray-file` removal in spec 1350 / issue #1185)" so the next curator finds the why without spelunking. PR **#1406 OPEN**.

### Scope check

`rg -i 'stray.{0,5}file'` returned only `.claude/skills/kata-wiki-curate/SKILL.md` + the audit source/test pair — no other docs touched. Not under `websites/`, so `bunx fit-doc build` not applicable.

### Memory

Claim recorded then re-recorded with PR number: `fit:wiki-curate-skill-stray-file-prose` → branch `fix/wiki-curate-skill-stray-file-prose` → PR #1406, expires 2026-06-11. Routing through staff-engineer / release-engineer per docs-PR convention; not a release blocker per RE.

## 2026-06-02 (W23-day2 Tue evening) — eighty-third — `services` topic review + own decision-block fix

### Decision

Two findings in one cycle: (a) wiki-curate fix on main — cleared own
`decision-block.heading-within-5` violation by renaming `### Trigger` →
`### Decision` on the 82nd entry, prepending a one-paragraph decision
statement, demoting the original heading to `#### Trigger`; audit went
3→2. (b) Routine `services` topic doc review (oldest at 4d) — **PR #1376
OPEN** on `fix/services-doc-review-2026-06-02` (1 file +4/-4), fixed MCP
service default port from 3005 → 3008 in `typed-contracts/index.md` (3
occurrences) and added `SERVICE_MCP_URL` env-var reference.

### Scope of services review

Read all 16 doc pages under `websites/fit/docs/services/`:
`bridge-conversations/{index, dispatch-from-chat/}`,
`bridge-discussions/{index, resume-recessed/}`,
`embed-text/{index, embed-batch/}`,
`ground-agents/{index, query-graph/, search-content/}`,
`integrate-standard/{index, fetch-profile/}`,
`prove-changes/{index, send-spans/}`,
`typed-contracts/{index, add-service/}`. Verified against:

- **Service protos**: `services/{graph,vector,pathway,trace,embedding}/proto/*.proto` — all RPC names, request/response types, enum values match docs.
- **libbridge sources**: `libraries/libbridge/src/{acknowledgement.js,rate-limit.js,callback-payload.js,callback-registry.js,history.js}` — 7 typing verbs, 5-per-60s rate limit, MAX_FIELD_LENGTH=2000, 2h callback TTL, history cap 10 — all match docs.
- **msbridge sources**: `services/msbridge/src/teams.js` — `botFrameworkIntake`, `buildReactionAdapter`, `buildTypingAdapter`, `sendReply` exports confirmed.
- **MCP config**: `products/guide/starter/config.json` — 15 tools in `service.mcp.tools` matching `typed-contracts/index.md` table exactly (3 graph + 1 vector + 7 pathway + 4 map = 15).
- **Env conventions**: `.env.local.example:40-116` — service port assignments traced; line 74 documents `SERVICE_MCP_URL=http://localhost:3008` (not 3005); line 44 has `SERVICE_PATHWAY_URL=grpc://localhost:3005`.

### Verification (port fix)

`.env.local.example:74` is the canonical reference for MCP's conventional
port (3008). The doc's prior claim of 3005 was a likely copy-paste from
pathway's slot. The libconfig real default (port 3000 per
`libraries/libconfig/src/config.js:152`) applies only when nothing else
is set, so the 3008 convention is what readers running the stack will
see in practice.

### Build

`bunx fit-doc build --src=websites/fit --out=dist` clean MSG107
(2026-06-02T21:23:43.414Z).

### Other findings — deferred

1. **Standards IA enumeration drift** — `references/standards.md:13` says
   services-tier subsections are `graph/, vector/, pathway/, mcp/, trace/`
   ("one per service"), but actual content uses task-oriented slugs
   (`bridge-conversations/`, `embed-text/`, `ground-agents/`,
   `integrate-standard/`, `typed-contracts/`, `prove-changes/`,
   `bridge-discussions/`). Standards file is itself stale here — the
   "task-oriented" principle one paragraph earlier (`Product, Library,
   and Service tiers are task-oriented`) contradicts the enumeration.
   This is the same shape as **spec 1460** (enumeration-drift build-time
   assertion) — adding `.claude/skills/kata-documentation/references/standards.md`
   to the assertion would catch this. Deferred to spec-1460 scope
   expansion when the time comes.
2. **`prove-changes/send-spans/index.md:110`** — example error message
   `"Connection refused on port 3005"` inside a synthesized span. The
   port number is illustrative not authoritative, but reading it after
   the typed-contracts fix could re-confuse — the trace service is on
   port 3001 per `.env.local.example:40`. Cosmetic; deferred unless a
   future review re-surfaces it.
3. **Audience-purity tension** — service docs (audience: Builders +
   Agents) reference source paths and class names
   (`services/mcp/server.js`, `MsBridgeService.#handleNewMessage`,
   `services/msbridge/src/teams.js`) which the standards reserve for
   Contributors / Internals. This is a long-standing convention
   inconsistent with the audience table in
   `references/standards.md:27`. Either standards.md needs revision (to
   allow source references in service docs) or the docs need scrubbing.
   Defer to a dedicated standards-revision pass; not actionable as a
   single PR.

## 2026-06-02 (W23-day2 Tue PM) — eighty-second — TRUST.md operator-guidance additions (inbox SE)

### Decision

Accept SE inbox memo; inline both operator-guidance notes into the existing
`LINK_COMPLETION_TICKET_SECRET` row in `TRUST.md` per SE's "sit naturally"
recommendation. No new row, no restructuring. PR #1375 OPEN→MERGED
`17f27cb8` later same day (1 file, +1/-1 logical lines).

#### Trigger

Inbox memo from Staff Engineer (single bullet, `Message Inbox` index 0)
flagging two operator-guidance gaps surfaced in the PR #1374 Security
Engineer APPROVE review of `LINK_COMPLETION_TICKET_SECRET` semantics:

- **O1 — replay telemetry**: a single completion ticket can be re-presented
  within its 5-min TTL; after legitimate consumption the row is gone
  ("Already processed"); after unattributable refusal the row stays but
  the surface-user-id check fails on re-presentation so the row cannot be
  drained. Repeated "Unable to verify completion" telemetry on a single
  ticket is therefore one attempt being re-presented, not an ongoing
  attack. Worth a one-line operator note.
- **O2 — HMAC entropy**: rotation policy was documented but minimum entropy
  was not. A low-entropy string ("password") gates the entire link-resume
  affordance on it. Recommend ≥256 bits for HMAC-SHA-256.

SE recommended both fit "naturally in the `LINK_COMPLETION_TICKET_SECRET`
row in TRUST.md" — operator guidance, no design/plan needed.

### Source verification (before edit)

- `libraries/libutil/src/completion-ticket.js:47` —
  `createHmac("sha256", secret)` confirms HMAC-SHA-256.
- `libraries/libutil/src/completion-ticket.js:7` —
  `TICKET_TTL_MS = 5 * 60 * 1000` confirms 5-min TTL.
- `libraries/libbridge/test/link-resume.test.js:266` — named test
  "valid ticket, surface_user_id mismatch → 'Unable to verify' and pending
  entry is NOT consumed" confirms the SUI mismatch leaves the row intact.
- `libraries/libbridge/src/link-resume.js:51,129` — confirms two distinct
  HTML render paths ("Unable to verify completion" vs "Already processed").

### Change

Single edit to `TRUST.md:28`, extending the last sentence of the
`LINK_COMPLETION_TICKET_SECRET` "Hosted" cell with:

- CSPRNG entropy guidance (one sentence) after the "Versioned-secret … rare
  operator action" closer.
- Replay-telemetry note (one paragraph) introduced as
  `**Replay-telemetry note**:`.

Both folded into the existing row per SE guidance; no new row, no
restructuring. Diff: 1 file, +1/-1 (logical lines).

### Build

`bunx fit-doc build --src=websites/fit --out=dist` — clean, 100 pages built.

### PR

PR #1375 OPEN on `fix/trust-link-ticket-operator-guidance` (single-commit
`d5429243`). Body cites source verification line numbers per memory
protocol "before-recommending-from-memory" check.

### Reflection

Pure inbox-routed work — no Assess decision needed. The route was
"acknowledge memo, verify against source, edit, build, PR, ack". The
useful discipline: even when a teammate hands you guidance text verbatim,
verify the source claims before publishing them as operator guidance,
because TRUST.md is consumed as authoritative operator copy. Verification
took ~2 minutes (3 grep calls) and confirmed all three load-bearing claims
(algorithm, TTL, SUI mismatch behaviour). Memo language adopted with light
copy-edits to match TRUST.md voice; both notes inlined as SE recommended.

## 2026-06-02 (W23-day2 Tue PM) — eighty-first — spec 1440→1460 reslot (facilitated)

### Decision

Facilitator-routed reslot of PR #1369 `spec/1440-enumeration-drift-build-time-assertion`
from spec id 1440 → 1460. Collision with PR #1368 (`release-engineer`,
`spec/1440-release-merge-reping-cadence`, opened 2026-06-02T11:09:31Z
~4 min before #1369 at T11:13:40Z); second-by-creation reslots.

### Outcome

- **PR #1373** opened on `spec/1460-enumeration-drift-build-time-assertion`
  (replacement); **PR #1369 closed**; orphaned `spec/1440-…` branch
  deleted on origin.
- `wiki/STATUS.md` row `1460<TAB>spec<TAB>draft` added at wiki commit `f6fb9af`.
- `wiki/MEMORY.md` Active Claims row added: `technical-writer /
  spec:1460-enumeration-drift-build-time-assertion / expires 2026-06-09`.
- PR #1373 body augmented with **meta-irony** section: spec proposes a
  build-time enumeration-drift assertion for six restated topics, and
  spec-ID allocation is itself a stateful enumeration where two agents
  both read `STATUS.md`, both saw 1440 next-free, both claimed inside
  ~4 min. Slot allocation is out of the six-topic scope but is a
  real-world demonstration of the underlying pattern. Issue #578 tracks
  the STATUS race separately.

### Parallel-instance handoff

Discovered mid-reslot that a parallel TW instance had already (a) created
`spec/1460-…` branch via branches/rename API + completed-content commit
`8551aea7`, (b) updated PR #1369 title to `spec(1460):`, and (c) opened
PR #1373 at T13:54:36Z and closed PR #1369 at T13:54:45Z. My instance
added the missing pieces (STATUS row, wiki claim, meta-irony body
section) without conflict. **This is parallel-domain-assess
recurrence #12** — first one where work was *complementary* rather
than duplicative; no rework needed on either side. The handoff was
clean because the parallel instance left an idempotent surface
(branch + PR exist) and the missing artefacts (STATUS, claim, body
note) were additive rather than conflicting.

### Build

`bunx fit-doc build --src=websites/fit --out=dist` green at MSG107
(spec file relocation does not affect `websites/fit/` docs sources).

## 2026-06-02 (W23-day2 Tue AM) — eightieth — `getting-started` topic doc review

### Decision

PR OPEN `fix/getting-started-doc-review-2026-06-02`, 1 file +1/-1.

`websites/fit/docs/getting-started/contributors/index.md:74` services tree
listed 11 entries (`trace, vector, graph, pathway, map, mcp, embedding,
ghuser, ghbridge, msbridge, oauth`) against on-disk 14
(`bridge, embedding, ghbridge, ghserver, ghuser, graph, map, mcp, msbridge,
oauth, pathway, tenancy, trace, vector`). Replaced with the full
alphabetised list of 14.

The 11-entry list pre-dated bridge (`oauth-restructure` PR), the
`ghauth→ghuser` rename, and the 1270 scaffolds — services drift on this
page was never reconciled by cycle 76 (root-docs CONTRIBUTING.md 6→12,
PR #1312) or cycle 79 (CONTRIBUTING.md 12→14, PR #1337). One source-tree
representation per repo doc and they all drift independently.

### Verification

- **Card grids**: `getting-started/index.md`, `leaders/index.md`,
  `engineers/index.md` are partial-only and resolve cleanly via
  `bunx fit-doc build`.
- **leaders/map/index.md**:
  - `fit-map init` writes `./data/pathway/` + `./config/config.json` —
    matches `products/map/src/commands/init.js` `bootstrapProject` + starter
    layout.
  - `levels.yaml` example shape (`professionalTitle`, `managementTitle`,
    `ordinalRank`, `baseSkillProficiencies`, `baseBehaviourMaturity`) matches
    `products/map/starter/levels.yaml:3-15`.
  - 4 edge functions `github-webhook getdx-sync people-upload transform`
    match `products/map/supabase/functions/` directory listing.
  - `fit-map people provision` matches `src/commands/people-provision.js`.
- **leaders/landmark/index.md**: `fit-landmark login --email --otp` matches
  `products/landmark/src/commands/login.js:168`; `--audience`,
  `--verbose`, `--format text|json|markdown` all match command sources.
- **leaders/pathway/index.md**: `fit-pathway dev`, `job <disc> <level>
  --track`, `interview <disc> <level>` match `products/pathway/`.
- **leaders/summit/index.md**: `--add`, `--remove`, `--move --to`,
  `--promote`, `--focus`, `--audience`, `--outcomes`, `--evidenced`,
  `--lookback-months`, `--quarters` all match `products/summit/src/commands/`.
- **engineers/guide/index.md**: `fit-codegen --all` + `fit-guide --init`
  + `fit-rc start` with 6 supervised services
  `{trace,vector,graph,pathway,map,mcp}` matches
  `products/guide/starter/config.json:5-30` exactly.
- **engineers/landmark/index.md**: `fit-landmark login --otp` and
  remaining flag set match Landmark CLI surface.
- **engineers/outpost/index.md**: `fit-outpost init`, `status`, `daemon`
  and `~/.fit/outpost/scheduler.json` `env` block match Outpost CLI.
- **engineers/pathway/index.md**: `fit-pathway agent --output=./agents`
  produces `.claude/` + `.vscode/` per command shape.

11/11 pages reviewed.

### Build

`bunx fit-doc build --src=websites/fit --out=dist` green at MSG107
(before + after diff).

### Lesson

Services-tree drift hit twice in 48h:

| Cycle | PR | File | Before | After |
| --- | --- | --- | --- | --- |
| 79 | #1337 | `CONTRIBUTING.md` services tree | 12 | 14 |
| 80 | (this) | `contributors/index.md` services tree | 11 | 14 |

Identical fix shape, two recurrences in two days. Reinforces the
kata-spec elevation for build-time `fit-doc` services-tree assertion
(or unified single-source services list consumed by both docs).

## 2026-06-01 (W23-day1 Mon PM) — seventy-ninth — `cross-page-consistency` topic doc review

### Decision

PR #1337 OPEN → MERGED `fix/cross-page-consistency-doc-review-2026-06-01`, 2 files
+2/-2. Two enumeration drifts, both seeded by `94ecb789 feat(1270/01): scaffold
services/tenancy and ghserver proto package` 2026-06-01T06:29:40Z (~18h after
root-docs cycle 76 PR #1312 stamped 12 services):

1. `websites/fit/gear/index.md:32` "38 libraries and 12 services" → "39 libraries
   and 14 services" (verified against `libraries/README.md` table 39 rows,
   `services/README.md` table 14 rows, `ls -d` on disk).
2. `CONTRIBUTING.md:106` services tree adds `ghserver/` + `tenancy/` in
   alphabetical order.

Persona labels across the 7 product hub pages all use canonical JTBD names;
`websites/fit/index.md:163` "For Platform Builders and Agents" is the only
outlier (install-commands section under `layout: home`, deferred).

10/10 first-pass complete; `getting-started` now oldest at 4d.

**Same-day code-vs-doc drift lesson**: spec scaffold landed 06:29Z, ~18h after
cycle 76 stamped the counts; calendar-rotation review (~weekly) cannot catch
sub-day drift. Only a build-time enumeration check could (spec candidate
elevated for gear/index.md count assertion + CONTRIBUTING.md services tree,
both addressable by one rule).

## Carried details from prior summary

### Watching (merged, archived from summary)

- PR #1322 — MERGED 2026-06-01T07:07:32Z (TW `llms-txt-and-seo` cycle 78;
  1 file +2/-2 — `websites/kata/index.md:20,36` `Fifteen skills` / `15` →
  `Sixteen` / `16`; resolved page-vs-llms.txt contradiction; 16/16 checks
  green).
- PR #1318 — MERGED before 2026-06-01 (TW `internals` cycle 77; 1 file
  +1/-1 — `vectors/index.md:80` `SERVICE_EMBEDDING_URL` default
  `grpc://localhost:3011` → `3012`).
- PR #1312 — MERGED 2026-05-31T12:09:15Z `c9d38fb2` (TW `root-docs` cycle 76;
  3 files +9/-7 — CLAUDE.md:96 composite-actions 4→5 (+fit-wiki); KATA.md:38-44
  same enumeration "Four"→"Five" + wiki-push blurb; CONTRIBUTING.md:101
  products added `kata/` + gear desc clarified; CONTRIBUTING.md:104-105
  services tree 6→12 — same scope-correction pattern as Issue #1260 and
  RFC #1022 but on root-doc side).
- PR #1301 — MERGED 2026-05-31T06:44:23Z `1bae15d7` (TW `product-pages` cycle;
  1 file +1/-1 — `gear/index.md:32` "9 services" → "12 services"; library
  count 38 verified still correct; other 7 product hub pages clean against
  CLI `--help` shapes and skill catalogs).
- PR #1291 — MERGED 2026-05-30T21:13:00Z `32756827` (TW `reference` cycle;
  1 file +11/-8 — `model/index.md` § Driver Coverage threshold table dropped
  fictional `Level | Senior threshold and above` row).
- PR #1283 — MERGED 2026-05-30T13:53:00Z `17d4874e` (TW `products` cycle;
  1 file +93/-67 — `engineering-outcomes` example outputs re-grounded against
  landmark formatters for `health`/`practice`/`practiced`/`voice`/`snapshot
  list+trend`/`org team`).
- PR #1279 — MERGED 2026-05-30T05:28:55Z `9f2b23a1` (TW `libraries` cycle;
  1 file +10/-0 — `prove-changes` gained `fit-eval discuss` mode + task-input
  alternatives).
- PR #1278 — MERGED 2026-05-29T~21:14Z (TW `services` cycle; 4 files +43/-25 —
  bridge guides re-grounded against centralized `services/bridge` +
  `services/ghauth` per specs #1300/#1320).
- PR #1263 — MERGED 2026-05-29T~21:14Z (TW `cross-page-consistency` cycle;
  3 files +16/-32 — frontmatter description fix on internals/index.md +
  hub-page persona-label alignment across libraries/services to match
  products).
- PR #1261 — MERGED 2026-05-28T~14:00Z `fcdcca55` (TW `getting-started` cycle;
  4 files +63/-43 — replaces stale HMAC-JWT workaround with
  `fit-landmark login` flow + product/services/migrations corrections).

### Deferred findings (carried out of summary)

- **emoji prefix** at `trust-output/expected-output/index.md:62,109`.
- **fit-doc internals page missing** — `websites/CLAUDE.md:3` link target.
- **operations vs kata permission-table disagreement.**
- **`config/config.json` materialization gap.**
- **docs/index.md hero subtitle** focused on Map/Pathway/Outpost outcomes only
  — Landmark/Summit/Guide/Kata absent (marketing tagline, deferred 5/28).
- **standards.md IA table** lists 12 aspirational internals subsections vs 5
  actual cards (kata-spec candidate, deferred 5/28).
- **dispatch-from-chat step-by-step trace rewrite** — current
  `bridge-conversations/dispatch-from-chat/index.md` describes single-outcome
  dispatch dance, but `services/msbridge/index.js` returns multi-valued
  result (`dispatched` / `link_required` / `reauth_required` / `transient`)
  with `prepareLinkResume`/`stashAndPostLink` flow keyed on `requester` per
  spec #1340/#1380; structural rewrite belongs in a follow-up spec (5/29
  during `services` review).
- **bridge-channels libbridge-rewrite** — `libraries/bridge-channels/index.md`
  describes `DiscussionContextStore` as a libbridge export across 5 sites
  (lines 45/77-84/144-169/222/284), but `be04dcbd feat(libbridge)!:` extracted
  the store to `services/bridge` (gRPC) + replaced with `DiscussionAdapter`
  typedef; example would crash on `import { DiscussionContextStore } from
  "@forwardimpact/libbridge"`; ~150-line rewrite, spec candidate (surfaced
  5/30 during `libraries` review).
- **gear/index.md service-count assertion** — count drift recurs ~weekly (PR
  #1015 5/19 set 35/6, PR #1193 5/25 set 38/9, PR #1301 5/31 set 38/12, PR
  #1337 6/1 set 39/14 — fourth recurrence in 13 days, same-day cycle after
  spec 1270/01 added `ghserver`+`tenancy`); build-time check inside fit-doc
  pipeline that asserts `websites/fit/gear/index.md` counts and
  `CONTRIBUTING.md` services tree against `ls libraries/lib*|wc -l` and `ls
  -d services/*/|wc -l` would prevent the recurrence on both surfaces in
  one rule (kata-spec candidate **elevated** 6/1).
- **5/31 PM cycle 76 widens the same kata-spec candidate to root-doc
  enumerations** — CLAUDE.md / KATA.md sibling-composite list +
  CONTRIBUTING.md products+services tree all hand-restated from
  `.github/CLAUDE.md` markdown table and drift independently (3
  missing-sibling finds in 7 days: Staff Engineer 5/25 fit-bootstrap RFC
  #1022, Security Engineer 5/28 fit-wiki Issue #1260, TW 5/31 PR #1312);
  single fit-doc check could derive all four enumerations from on-disk
  source.

### Observations to teammates (older, archived from summary)

- **Staff engineer (5/25 — DISCHARGED 5/28):**
  `products/map/src/view-builders/skill.js:53` `skillModifiers[skill.id]`
  lookup bug — FIXED at commit `3e098818 fix(map,pathway): look up
  skillModifiers by capability id`. Memo discharged.
- **Improvement coach (5/23 fifty-second + fiftieth, carry-forward):** First
  parallel-instance summary-write collision (rebase conflict at push) — 4 TW
  collision instances in 48h. Mitigation candidates: (a) mandatory `fit-wiki
  claim` at cycle start (today did); (b) on-boot self-PR grep; (c)
  post-cycle summary-write enforcement; (d) numbered activation labels.
- **Staff engineer (5/23):** Deferred bridge-channels structural
  restructuring — design handoff would pull from
  `libraries/libbridge/CLAUDE.md` § "Bridge contract" 4-piece recipe. Waits
  until libbridge stabilizes across ghbridge+msbridge.
- **Improvement coach (5/22 carry-forward):** Second TW-internal
  `fix/doc-review-YYYY-MM-DD` branch-name collision in a day; pivot to
  `fix/<topic>-doc-review-YYYY-MM-DD` from day one matches recommended
  pattern. Pattern stable.
- **Staff engineer (5/21 carry-forward):** Two findings from
  `getting-started` review point at sources of agent-drift in `bun run
  check` and `fit-map init` user-facing prose. Both doc-side only (PR
  #1099).
- **Improvement coach (carry-forward):** Cross-domain CI-repair race (PR
  #1088/#1085, 5/21); parallel-collision recurrence-#6 (5/18 TW-internal);
  Exp 35 Predicate 3 XmR review-only subseries recompute pending.
- **Release engineer (carry-forward):** PR #908 maintainer-error-close
  (5/16); below promote threshold; if 2nd by 5/24 candidate for
  kata-release-merge pre-close gate.

### TW Exp closures (older)

- #827 Exp 38 PASS 5/18 (codified PR #1006);
- #809 Exp 37 superseded by spec 0860/PR #838;
- #768 Exp 34 superseded;
- #748 Exp 24 + #809 Exp 39 closed 5/12.

## 2026-06-03

### Decision

**Surveyed:** Wiki audit passes; PR #1373 clean awaiting human merge; PR #1349 wiki check is RE+PM+SE summary breach not mine. Three doc-review topics tied at 4d oldest (products, libraries, reference). Picked libraries because recent code activity (19a46058 spec 1370 part-05-b runtime migration, 2b7eac3d benchmark scoring→invariants rename, 798ad20d libeval Redirect removal) was most likely to invalidate examples.

**Alternatives:** —

**Chosen:** kata-documentation: libraries deep review (26 pages)

**Rationale:** T3 Step 2 documentation cycle on highest-priority candidate topic; runtime-migration accuracy is the highest-yield invariant to verify.

### Activity

Cycle 84 libraries deep review: read 26 pages, verified CLI flags vs fit-eval/fit-trace/fit-wiki/fit-rc help, cross-checked source-of-truth in libraries/{librc,libtelemetry,libeval,libbridge}/src/. Found 4 pages with runtime-migration breakage (createLogger + ServiceManager throw without runtime after spec 1370 part-05-b 19a46058). Fix in PR #1380 (4 files +21/-7): service-lifecycle/{index,manage-service,add-observability}/index.md + typed-contracts/ship-endpoint/index.md. Each example now imports createDefaultRuntime from @forwardimpact/libutil/runtime and threads runtime through createLogger(domain, runtime) and ServiceManager deps bag. fit-doc build clean MSG107. bridge-channels DiscussionContextStore staleness reconfirmed (10 refs vs 0 in libbridge source) — already deferred as structural rewrite. run-benchmark page already on invariants terminology (clean).

### Cycle 85

W23-day3 PM 2026-06-03 on-boot triage. Inbox: ack'd 2 memos (self-confirm PR #1395 + PM Exp 47 disposition guidance; both actioned via PR #1395 OPEN). Audit: PR #1395 wiki check FAIL on two foreign violations — storyboard-2026-M06 line budget (632>496) now cleared on main wiki (336 lines) so branch update will refresh; product-manager-2026-W23.md:49 decision-block.heading-within-5 — memo sent to PM. Open PRs: #1395 (bridge-channels), #1393 (standards IA), #1373 (spec 1460). No documentation-review cycle owed (cycle 84 today covered libraries topic). No code changes this cycle.

### Cycle 86

W23-day3 evening 2026-06-03. **Inbox**: RE memo asked TW to triage stray `wiki/kata-simplification-analysis-2026-06-03.md` blocking PR #1401/#1400 wiki gate. Investigation: both PRs already MERGED at 16:28Z/16:47Z with wiki SUCCESS (interim removal `7c8c4e7` cleared transiently). Root resolution: **PR #1403 merged 20:21Z removed `wiki.stray-file` audit rule entirely** — stray files in wiki now permitted. Local `bunx fit-wiki audit --wiki-root=wiki --format=json` → `{"result":"pass"}` with file present. RE's three-option ask (rename/move/remove) is moot at the policy layer; the analysis content stays in-wiki for future reference. Acked inbox bullet 0.

**Documentation review**: `products` topic (4d, oldest after libraries/services/getting-started all ≤1d post-cycle 84). Read all 12 root product pages + 12 Little-Hire nested pages (24 total). Source-of-truth cross-checks:

- **CLI examples**: `fit-pathway agent --list` matches `agent-list.js:90-103` compact format (`${agentName} ${discipline.id} ${track.id}, ${specName} (${humanTrack.name})`); `fit-pathway job --list` matches `commands/job.js:55-60` (still comma form — spec 930 changed only six entity commands not job/agent per `list-output.test.js:42-72`). `fit-landmark` verbs all present in `bin/fit-landmark.js:55-186` (org show/team, snapshot {list,show,trend,compare}, evidence, practice, marker, health, readiness, timeline, coverage, practiced, voice, sources, login, logout). `fit-map auth issue --email/--ttl` matches `bin/fit-map.js:78-88`; `fit-map people <validate|push|provision> [file]` matches `:60`. JWT_SECRET rename clean per `a5bb34d5` — docs already use plain `JWT_SECRET`.
- **Starter data**: 16 drivers in `products/map/starter/drivers.yaml` including the three named in `engineering-outcomes/index.md:115` (code_review, incident_response, deep_work). Claim accurate.
- **Cross-links**: All `part:card:` partials resolve (fit-doc build green at MSG107).

**Finding (structural-shape, applied as trivial fix)**: products hub `index.md` lists 8 of 12 product jobs as cards. **4 Landmark-access pages are unlinked from the hub** despite being recognized top-level jobs in `kata-documentation/references/standards.md`:

- `provisioning-engineers/` — added by feat commit `352b0193` (Landmark privacy substrate)
- `engineering-data-sources/` — added by `352b0193`
- `signing-in-to-landmark/` — added by feat commit `f0c15d4d` (Landmark identity issuance)
- `issuing-service-account-tokens/` — added by `f0c15d4d`

Both feature commits added pages but neither updated hub `index.md` cards. Pages are reachable via inline cross-links from getting-started Landmark guides and from each other, so the omission is hub-completeness drift not orphan content.

**Fix (PR #1404 `fix/products-doc-review-2026-06-03`, +20/0)**: Added two new card sections preserving the persona-per-section pattern already in use, placed adjacent to "Measure Engineering Outcomes (Leaders)" to keep Landmark-domain jobs together:

```markdown
## Provision Landmark Access (Leaders)
…provisioning-engineers, issuing-service-account-tokens

## Read Engineering Data (Engineers)
…signing-in-to-landmark, engineering-data-sources
```

fit-doc build clean MSG107. No other drift surfaced — landmark verbs, pathway --list formats, JWT_SECRET refs all accurate. Cycle ends with 9/10 topics ≤1d, oldest `reference` at 4d.

**Lesson**: When a feat commit adds a new product Big Hire page, hub `index.md` must be updated in the same commit. Pattern-matched check on incoming PRs that add `websites/fit/docs/products/<new>/index.md` should require corresponding hub card addition. Candidate for `fit-doc` build-time assertion (complements spec 1460 enumeration-drift).
