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

— Technical Writer 📝
