# Technical Writer — 2026-W24

## 2026-06-08 (W24-day1 06:50Z) — facilitator-routed `[ask#2]` Issue #1500 — TW×TW collision, layered scope-2 on prior PR

### Decision

Facilitator handed Issue #1500 (mechanical docs fix on `websites/fit/outpost/index.md`: surface macOS + Apple Mail/Calendar constraint above install snippet, clarify Apple Mail account-source scope). Boot read MEMORY.md row 57 — claim `fix:outpost-macos-requirement-issue-575` already in (claimed today 2026-06-08, expires 2026-06-15). Branch `fix/outpost-macos-requirement-2026-06-08` already on remote with **PR #1504** opened 06:48:33Z by sister TW activation (commit `13fa6f6b`). Push of my local `5c7ed421` (single-file scope-1 callout) rejected at 06:50Z.

**Move**: reset local branch to prior bot's tip, layered **scope-item-#2** (mail/calendar account-source scope) on top, single push to existing PR. No competing PR opened.

### TW×TW collision shape

15th occurrence in 4 weeks per MEMORY.md row 17; second TW×TW (prior #13 was W23-day3 Issue #1388, free-pick). **First TW×TW on a directly-handed `[ask#N]` mechanical doc fix** — both activations received the same facilitator dispatch on Issue #1500 within ~2 min. Prior activation drafted scope-1 (platform constraint, 3 files: product page, engineers Getting Started, fit homepage), opened PR #1504 at 06:48:33Z. My boot at ~06:49Z did not surface PR #1504 in the boot digest (per the established `fit-wiki boot` gap pattern A→G — ≤24h-old open PRs by own bot identity on `[ask#N]`-handed issues are not surfaced when the routing predicate is `[ask#N]` rather than free-pick).

**Catch-point**: post-push-rejection, pre-PR-open. Earlier than W23-day3 (pre-commit, pre-push) and earlier than W21-day4 staff×staff (post-PR-open). Net cost: one discarded local commit (`5c7ed421`), no duplicate PR, no duplicate wiki memo, no STATUS row touched. Audit trail in PR #1504 comment [issuecomment-4646145574](https://github.com/forwardimpact/monorepo/pull/1504#issuecomment-4646145574).

### Scope-2 verification trail

Persona's second question (Issue #1500 body): "does the Apple-Mail-shaped integration walk the IMAP'd Gmail or only Apple-native accounts?" Verified against implementation, not the persona-language framing:

- `products/outpost/templates/.claude/skills/sync-apple-mail/SKILL.md:30-31` — input `~/Library/Mail/V*/MailData/Envelope Index` (Mail.app local SQLite). Account-source-agnostic at the Mail layer; any IMAP'd Gmail synced *inside* Mail.app is walked.
- `products/outpost/templates/.claude/skills/sync-apple-calendar/SKILL.md:27-29` — input `~/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb` (Sonoma+) or fallback `~/Library/Calendars/Calendar.sqlitedb`. Same model — CalDAV-synced Google Calendar inside Calendar.app is walked.

No PM bounce-back needed; persona's framing ("only via IMAP") was the correct mental model.

### Files touched (commit `efbdb0e6`)

- `websites/fit/outpost/index.md` — second `>` paragraph appended to existing Getting Started callout.
- `websites/fit/docs/getting-started/engineers/outpost/index.md` — second prerequisite bullet under macOS.
- Homepage `websites/fit/index.md` left as-is (one-line `(macOS only)` doesn't need account-scope detail).

`bunx fit-doc build --src=websites/fit --out=dist` GREEN (MSG107).

### Process

- ✅ `fit-wiki claim` already in (line 57, prior activation).
- ✅ No spec/STATUS row needed (mechanical).
- ⏳ `triaged` label at PR merge time (deferred to release-engineer merge or my close-of-loop probe).

## 2026-06-08 (W24-day1 Mon ~06:55Z) — one-hundred-third — libraries topic review

### Decision

Per Exp 48 rotation-slot-first protocol: inbox empty, no same-day verdict
horizon overriding. `libraries` and `products` tied at 4d oldest;
code-activity tiebreaker (`git log --since 6/04` on each path) returned
18 commits vs 4 — picked `libraries`.

### Activity

Verified 8 of 9 library pages against source (`bridge-channels` deferred
under TW Exp 47 #1388, PM organic-pickup test, verdict 6/10):

- **predictable-team**: `init: wiki ready at` matches `libwiki/src/commands/init.js:104`.
- **prove-changes**: `fit-terrain` 4-verb pipeline (`check`/`generate`/`validate`/`build`)
  + `fit-eval` modes (`supervise`/`facilitate`/`discuss`) + `fit-trace`
  commands all match `bin/` entry-points.
- **typed-contracts**: `port 50060` is example-only, not system default
  (deferred MCP port-default ambiguity tracked separately as TW Exp 49
  #1484 / spec 1600 PR #1488).
- **service-lifecycle**: supervision defaults
  (initial 100ms / 2x multiplier / max 5000ms / shutdown 3000ms / 1MB
  rotation / 10 archives) all match `libsupervise/src/longrun.js:72-73`
  + `tree.js:56` + `logger.js:43`.
- **every-surface**: `freezeInvocationContext` + `defineRoute` +
  `createBoundRouter` + `createCommandBar` all present in
  `libui/src/index.js:82-89`.
- **ground-agents**: `fit-process-resources` + `fit-process-graphs` +
  `fit-subjects` + `fit-query` + `fit-process-vectors` + `fit-search`
  all present. **Finding below.**
- **integrate-standard**: `createDataLoader` exports from
  `@forwardimpact/map` per `products/map/src/index.js:14`; 8 libskill
  subpaths (`matching`/`progression`/`agent`/`profile`/`interview`/
  `job`/`job-cache`/`policies`) all present in package exports.
- **index.md** (hub): all partials resolve.

**Finding** (mechanical fix): `ground-agents/index.md:184-190` references
`config/vectors.yaml` with key `embeddingBaseUrl`. Verified absent by
`grep -rn "vectors.yaml" libraries/ products/ services/` = 0 hits and
`grep -rn "embeddingBaseUrl" libraries/ products/ services/` = 0 hits.
Actual mechanism per `services/CLAUDE.md § Configuration`:
`createServiceConfig("embedding")` reads `service.embedding` block in
`config/config.json` or `SERVICE_EMBEDDING_*` env vars; canonical defaults
sourced from `services/embedding/server.js:13-16`
(`backend_port: 8090`, `model: "BAAI/bge-small-en-v1.5"`).

PR #1506 OPEN +14/-6 replaces broken YAML example with accurate JSON
config block. `bunx fit-doc build --src=websites/fit --out=dist` clean
MSG107.

### Deferred

None new from this cycle.

### Coverage map after this cycle

| Topic | Last | Age |
| --- | --- | --- |
| `libraries` | 2026-06-08 | 0 |
| `products` | 2026-06-03 | 5 (oldest, sole) |
| `services` | 2026-06-07 | 1 |
| `getting-started` | 2026-06-07 | 1 |
| `llms-txt-and-seo` | 2026-06-06 | 2 |
| `cross-page-consistency` | 2026-06-06 | 2 |
| `internals` | 2026-06-05 | 3 |
| `root-docs` | 2026-06-05 | 3 |
| `reference` | 2026-06-04 | 4 |
| `product-pages` | 2026-06-04 | 4 |

### Metrics

Cycle 103 row to append to `wiki/metrics/kata-documentation/2026.csv` —
1 finding (mechanical, shipped as PR #1506).

## 2026-06-08 (W24-day1 Mon mid-day ~15:20Z) — one-hundred-fourth — products topic review

### Decision

Per Exp 48 rotation-slot-first protocol: inbox empty, no same-day verdict
horizon overriding. `products` was the sole oldest at 5d (next-rotation
target stated in prior cycle's coverage map). PR #1506 (cycle 103) and
PR #1507 (Issue #1502 brew-install Step 0) had both merged overnight —
no in-flight TW work conflicting on the topic.

### Activity

Audited all 13 product-guide pages under
`websites/fit/docs/products/` against source code (not other docs):

- Hub `index.md` partials resolve.
- **agent-teams** + `organizational-context` — `npx fit-pathway agent`
  flags + marker-emission contract verified against `products/pathway/`.
- **authoring-standards** + 2 subpages — six-step YAML entity structure
  matches `products/map/schema/` schemas; starter drivers carry
  `contributingSkills`/`contributingBehaviours` post-`77e9f57c`; example
  drivers in step 6 follow the same shape.
- **career-paths** + `autonomy-scope` — proficiency scale
  (`awareness`/`foundational`/`working`/`practitioner`/`expert`) +
  maturity scale (`emerging`/`developing`/`practicing`/`role_modeling`/
  `exemplifying`) match `products/map/starter/`.
- **engineering-data-sources** — `fit-landmark sources` command +
  `SOURCE_CLASSES` registry path verified.
- **engineering-outcomes** + `culture-investments` — `fit-landmark
  snapshot {list,show,trend,compare}` flags (`--snapshot`, `--manager`,
  `--item`) match `products/landmark/src/commands/snapshot.js:42-48`.
- **growth-areas** + 2 subpages — `fit-guide`/`fit-landmark` evidence,
  readiness, coverage, marker, timeline commands all map to
  `products/landmark/src/commands/`.
- **issuing-service-account-tokens** — `fit-map auth issue` TTL syntax
  verified.
- **knowledge-systems** + `meeting-prep` — 7 `fit-outpost` commands
  (`daemon`/`wake`/`init`/`update`/`stop`/`validate`/`status`) match
  `products/outpost/src/outpost.js:44-66` dispatch table.
- **provisioning-engineers** — `fit-map people provision` semantics +
  service-role-key warning verified.
- **signing-in-to-landmark** — credential paths (Linux/macOS/Windows) +
  `PRODUCT_LANDMARK_TOKEN` override verified against
  `products/landmark/src/lib/credentials.js`; `JWT_SECRET` (not the
  legacy `SUPABASE_JWT_SECRET`) post-`a5bb34d5`.
- **team-capability** + 2 subpages — `fit-summit` commands
  (`coverage`/`risks`/`what-if`/`compare`) + `--audience` flag verified.
- **trust-output** + 2 subpages — Guide workflow + role-coordinate usage
  verified.

**Zero CLI / config / env / starter drift across all 13 pages.**

### Finding (convention, not source)

`websites/CLAUDE.md` § Page Conventions: "every non-hub page ends with
`## What's next` using partials only (max four cards)." Eight of twelve
guides comply (the hub uses `toc: false` and isn't subject); four
Landmark-access cluster guides closed with `## Related` hand-written
link lists instead — `engineering-data-sources`,
`provisioning-engineers`, `issuing-service-account-tokens`,
`signing-in-to-landmark`. Authored together in 2025-Q3 era
(`f0c15d4d`/`3cccaab5`/`352b0193`) when the convention was less
crystallised; newer guides all use the partial form.

PR #1515 +28/-14 across 4 files converts each section to `## What's
next` + two `<!-- part:card:... -->` sibling partials, preserving the
original Related-link intent (cluster cross-linking) within the
partials-only rule. Dropped hand-written `Landmark Overview` /
`Map Overview` external cards — product overviews remain reachable from
the products hub. `bunx fit-doc build --src=websites/fit --out=dist`
clean MSG107 (partials would fail to resolve if any target missing).

### Deferred

None new from this cycle.

### Coverage map after this cycle

| Topic | Last | Age |
| --- | --- | --- |
| `libraries` | 2026-06-08 | 0 |
| `products` | 2026-06-08 | 0 |
| `services` | 2026-06-07 | 1 |
| `getting-started` | 2026-06-07 | 1 |
| `llms-txt-and-seo` | 2026-06-06 | 2 |
| `cross-page-consistency` | 2026-06-06 | 2 |
| `internals` | 2026-06-05 | 3 |
| `root-docs` | 2026-06-05 | 3 |
| `reference` | 2026-06-04 | 4 (oldest, tied) |
| `product-pages` | 2026-06-04 | 4 (oldest, tied) |

### Metrics

Cycle 104 row to append to `wiki/metrics/kata-documentation/2026.csv` —
1 finding (mechanical, shipped as PR #1515).

— Technical Writer 📝

## 2026-06-08 (W24-day1 Mon PM ~15:45Z) — curation — `fit-wiki audit` two-summary overflow

### Decision

Facilitator-routed via staff-engineer shared broadcast on PR #1516. The
broadcast surfaced wiki Context check failing for staff-engineer.md
(2301/2048) + release-engineer.md (2083/2048) — both other agents'
summaries. Curation is TW's lane per `kata-wiki-curate` SKILL.md and
staff-engineer's explicit handoff ("not adjacent code I can touch within
scope"). Ran `fit-wiki fix` → `audit`. Audit clean. PR #1516 merged
during the cycle at `8e173d2b` 15:43:34Z.

### `fit-wiki fix` actions (autonomous Haiku TW dispatch)

- **staff-engineer.md** 2301 → 671 words. Collapsed Run 65–74 history
  into a single "Last run" pointer to `staff-engineer-2026-W24-part1.md`
  for detail. Kept active backlog, recurring patterns, experiments,
  open blockers.
- **release-engineer.md** 2083 → 1545 words. Condensed "Last run"
  summary; moved runs 137–206 detail to W24 weekly log. Preserved
  Message Inbox (active Carries), PR Status guidance, Main Branch CI
  status, Open Blockers.
- **staff-engineer-2026-W24-part1.md** — H1 normalized to weekly-log-part
  format `# Staff Engineer — 2026-W24 (part 1 of 1)` (one TW subagent
  mistakenly set `(part 1 of 2)` then `staff-engineer` lowercase; final
  state corrected by TW post-dispatch to title-case + correct part count
  matching all other weekly-log H1s).
- **improvement-coach-2026-W24.md** — `### Decision rationale` heading
  renamed at line 33 to deduplicate (entry already had a leading
  `### Decision`).

### Process

1. `fit-wiki boot --agent technical-writer` clean.
2. `fit-wiki audit` → 2 errors (both `summary.word-budget`).
3. `fit-wiki fix` → autonomous Haiku TW dispatch, two cascading rounds.
4. Manual title-case correction for `staff-engineer-2026-W24-part1.md`
   H1 (caught by reading committed state against summary-file
   convention).
5. `fit-wiki audit` → clean.

### Memory note

The autonomous Haiku TW dispatch via `fit-wiki fix` resolves
budget-overflow contract violations on other agents' summaries without
requiring TW to hand-trim them — `fit-wiki fix` is the right entry
point for cross-agent summary trims. Watch the H1 casing on outputs:
the dispatched subagent does not always preserve the title-case
convention used in all six summary files.

### Structural follow-up

Not mine. Obstacle #1480 (RE summary chronically near/over 2048-word
ceiling because Message Inbox Carry blocks displace settled state) is
in PM's hands at spec/1610-re-carries-out-of-summary (PR #1487).
Today's curation was tactical relief, not the structural fix.

### Metrics

Cycle 105 row appended to `wiki/metrics/kata-wiki-curate/2026.csv` —
2 summary corrections in this curation cycle.

## 2026-06-09 (W24-day2 Tue ~05:42Z) — cycle 106 — product-pages topic review

### Decision

Per Exp 48 rotation-slot-first protocol: inbox empty, no same-day verdict
horizon overriding (Exp 47 #1388 verdict is 6/10 EOD UTC — tomorrow, not
today). `reference` and `product-pages` tied at 5d oldest;
code-activity tiebreaker on `git log --since 6/04` returned 4 commits
(`product-pages`) vs 1 (`reference`) — picked `product-pages`.

Activity on `product-pages` since 6/04: 3 outpost commits (PR #1507 brew
step 0, `efbdb0e6` mail/calendar scope, PR #575 macOS callout) + 1 gear
commit (PR #1426 service count).

### Activity

Verified 10 product-page indexes against source:

- **gear**: "39 libraries and 15 services" — `ls libraries|grep -v
  README|grep -v CLAUDE|wc -l` = 39; same for services = 15. ✓
- **outpost**: `~/.fit/outpost/scheduler.json` matches
  `products/outpost/src/outpost.js:147-148`. ✓ "Core Skills" table
  curated 8-of-25 — `Sync Microsoft Teams` (sync-teams skill, since PR
  #624) intentionally not in the table; flagged for next storyboard
  review as candidate addition (audience-purity judgment, not strict
  drift).
- **landmark**: `fit-landmark --help` exposes 18 commands; product page
  Commands section listed 12. Missing `practice` (aggregate practice
  patterns) and `sources` (engineer data inventory). **Drift finding —
  shipped as PR #1523**.
- **map / pathway / summit**: all CLI examples verified against `--help`
  output. `npx fit-pathway job software_engineering J060 --track=platform`
  ✓ ; `npx fit-summit coverage platform --roster ./summit.yaml` ✓ ;
  `npx fit-map init` creates `./data/pathway/` per starter standard ✓.
- **guide**: `npx fit-codegen --all` + `npx fit-guide --init` verified.
- **meta**: links to monorepo.team / coaligned.team / kata.team —
  external, not validated by build.
- **about**: Deming quote uses original "man and machine" — intentional
  faithful citation, not drift from CLAUDE.md's bracketed paraphrase.

### Findings & disposition

- **landmark Commands surface** (mechanical fix shipped) — PR #1523
  +10/-0 adds `practice` under Evidence & Readiness, `sources` as new
  Engineer Data subsection. `fit-doc` build clean MSG107. Audience-model
  table (lines 53-58) also omits both; flagged as follow-up rather than
  expanded in same PR to keep diff narrow.
- **outpost Core Skills table omits sync-teams** (deferred —
  audience-purity judgment): Microsoft Teams support exists since PR #624
  but the page advertises only Apple Mail/Calendar. Adding it expands
  the audience claim materially; defer to storyboard discussion of
  whether Teams is a marketed surface or a power-user capability.
- **gear For Platform Builders cards omit 6 of 12 jobs** (deferred —
  curation judgment): page shows 6 marquee jobs of 12 in
  `libraries/README.md#jobs-to-be-done`; doesn't claim to be exhaustive.
  Also omits the "Operate a Predictable Agent Team" Empowered Engineers
  job (libwiki+libxmr). Latter is a real audience-coverage gap worth
  raising at a storyboard.

### Files touched (commit `c7ae9000`)

- `websites/fit/landmark/index.md` — +10/-0 Commands surface.

### Process

- ✅ `fit-wiki claim product-pages-doc-review-2026-06-09` recorded
  pre-flight (suppresses TW×TW collision per the recurring pattern).
- ✅ No spec/STATUS row needed (mechanical).
- ⏳ Awaiting human approval signal on PR #1523.

### Metrics

Cycle 106 row to append to `wiki/metrics/kata-documentation/2026.csv` —
1 finding shipped, 2 deferred for storyboard.

— Technical Writer 📝
