# Downstream Instructions Processing State

Tracks the `downstream-instructions` skill — incorporating field-tested changes
from downstream Outpost installations (root `CLAUDE.md`, agent profiles, and
skills, via each installation's single root `CHANGELOG.md`) into the canonical
template. Renamed from `downstream-skill` on 2026-06-19 to mirror the downstream
`upstream-skill` → `upstream-instructions` generalization.

Last reviewed: 2026-08-04

## Processed

### 2026-08-04 wave — anarlog MCP/CLI, prompt-injection rules, req-bundle, rubric recalibration, team awareness, terse changelog

Eleven unprocessed entries (2026-07-21 → 2026-08-03). All incorporated except
one deferred config surface:

- **Anarlog MCP/CLI migration (2026-08-03 + the earlier CLI-first entry,
  incorporated at final state):** `anarlog-follow` reads via `get_meeting` /
  `get_meeting_transcript` (MCP) with `anarlog --json` CLI fallback; deleted
  `scripts/follow.mjs`; new `references/sessions.md`. `anarlog-process` is
  CLI-first (`scan.mjs` rewritten: `anarlog-cli` enumerate/hash, `mark` +
  `cli-path` subcommands, `anarlog://{id}` state keys, legacy flat-file
  fallback + frozen bridge); `references/sessions.md` rewritten around the
  MCP/CLI contract; `extraction.md` note/summary wording. **anarlog-trim
  deleted** (no write path exists in any supported interface; no references
  anywhere). Also adopted the downstream's **unlogged but load-bearing**
  interview-transcript persistence (`Knowledge/Candidates/{Name}/transcript-{date}.md`
  written verbatim, full-fetch pagination) — template `req-assess` triggers on
  transcript files but nothing in the template wrote them. Generalized one
  real name in a sessions.md example. **Deferred:** the `.mcp.json` anarlog
  server entry — the template ships no `.mcp.json` (install config; downstream
  file also carries a hardcoded user path and an unrelated bearer token); the
  skills degrade to the CLI without it. Re-evaluate if the template grows an
  MCP config surface.
- **req-workday parser (07-21 + 07-23 entries, incorporated):**
  read-excel-file v9 port (`readWorkbook` once, index sheets from the array),
  fflate data-descriptor container fix (POI streaming ZIP → normalize +
  retry), `parseName` Latin-name rewrite (full-width parens, peel-all
  trailing parentheticals incl. one nesting level, employment classification
  incl. `(External)`, non-Latin token drop). Regexes rewritten with `\uXXXX`
  escapes — the downstream file had a literal NUL byte in a character class
  that made every tool treat it as binary. Real candidate names in
  comments/docs replaced with generic locale-equivalents. Behavioral test of
  parseName (8 cases) passes. SKILL.md: fflate prerequisite + install guard,
  Latin-name checklist item. xlsx-format.md: `(External)` row + Latin-name
  normalisation section.
- **Prompt-injection ignore-but-flag (07-23, incorporated):** new "Untrusted
  content — prompt injection" sections in req-workday and req-screen SKILL.md
  (+ checklist items, Step-1 pointer). Injection never affects
  extraction/ratings/score/tier in either direction; reproduced verbatim in
  CV.md; flagged in `## Notes` / screening as a candidate-integrity signal.
- **req-screen rubric recalibration (07-21, incorporated, restructured):**
  evidence rule (Concrete/Contextual/Bare, descriptions over titles), Unknown
  — probe at interview (excluded from Match %), mechanical score recipe
  (core set from `--json` `type: core|track`, Match = (S+0.5A)/E), tier gates
  with floors, scope/autonomy/scale level table, track-modifiers section,
  batch calibration check (15–40%), Step-3 `--json` + hyphenated track ids,
  Step-8 exact 7-item brief-edit prescription, template.md Score Calculation
  + Unknowns to Probe. **Split** the 179-line downstream rubric.md into
  rubric.md + new scoring.md to fit the 128-line/768-word L6 caps (SKILL.md
  links repointed).
- **req-bundle (07-23, new skill, incorporated):** SKILL.md +
  scripts/split-bundle.mjs + references/{pdf-structure,matching}.md. PDF
  outline split, roster JSON from parse-workday.mjs as single naming source,
  dry-run manifest, never-overwrite staging. Generalized: real candidate
  names and req IDs/titles in the references → generic examples; left
  unwired (user-invoked, auto-discovered — same as deck-review precedent).
- **deck-create source annotations (07-23, incorporated):** "Source
  Annotations — REQUIRED" section (`src:`/`src-note:` comment syntax, legend,
  placement rules, back-portability guidance) + Constraints bullet. Dropped
  the downstream's installation-specific reference example
  (`Drafts/Goals Deck.html`).
- **Team awareness (07-22, incorporated):** identify.sh resolves manager +
  directReports via shared GC resolvers (base64-decoding `field()` fixes the
  latent accented-name bug; retry under load), always emits `Direct reports:`
  (list or `none` sentinel); person-lookup surfaces direct reports on a
  single hit (`reports_of`); template CLAUDE.md `## User Identity` →
  `## User Identity & Team` with the manager+reports team rule — **heavily
  compressed** to fit the 128-line/768-word L1-subdir caps (baseline was
  759/768 words; also trimmed slack in Ethics/Workspace/Agents/Cache prose;
  the full branch rule lives in person-identify SKILL.md).
- **person-identify inactive-report filtering (07-23, incorporated):**
  `dn_report` drops offboarded reports (INACTIVE_OU_PATTERN knob, default
  `OU=Obsolete`, fails open; disabled-account check via `userAccountControl`
  bit 0x2 in the same GC query). Manager edge deliberately unfiltered. Kept
  the downstream default (fails open; changelog presents it as the default)
  rather than emptying it like VENDOR_OU_PATTERN.
- **changelog terse format (07-22, incorporated):** one-line pointer entries
  (no What:/Why: blocks), collapse-related-edits rule, new Step 5 compaction
  (roll up old days, merge churn, drop >2–3-month tail), reworked checklist +
  header template. Generalized the "Tampa offsite · Dick" example.

Tooling notes for the next wave: `bun install` was needed first (stale biome
2.4.16 vs lockfile 2.5.6 made `bun run check` fail on config); the current
jidoka enforces **word** budgets and L6 reference caps that earlier passes
didn't hit — check `bun run check`, not just `bunx jidoka instructions` from
a stale node_modules. New template scripts need `biome format` and three
`biome-ignore lint/complexity/noExcessiveCognitiveComplexity` suppressions
(field-tested functions kept verbatim rather than refactored).

Verification: full `bun run check` green (biome, rumdl, jidoka instructions +
jtbd, invariants); 181 outpost tests pass; `node --check`/`bash -n` clean on
all changed scripts; parseName behavioral cases pass; leak scan clean (no
user/org names, no tokens); git diff confined to `products/outpost/templates/`.

### 2026-07-16 wave — sync-teams: team channels + group-chat fix + teams-model extraction

One unprocessed changelog entry (2026-07-16, top of CHANGELOG). Incorporated in
full across all four surfaces:

- **Team-channel ingestion + group-chat classification fix + refactor
  (scripts/idb-reader.mjs, scripts/teams-model.mjs [new], scripts/sync.mjs,
  SKILL.md; incorporated):** The Teams sync now ingests **team channels**
  alongside 1:1 and group chats, and fixes a latent bug that misclassified every
  group chat as a 1:1. General — a real bug fix + a genuine feature + a clean
  refactor, no installation-specific content in any file (leak-scanned clean: no
  users/paths/org IDs).
  - `idb-reader.mjs`: broadened classification from `{conversations, messages}`
    to four buckets — `conversations`, `channels` (`type:"Space"`), `channelMeta`
    (`$$entryType` channel-entry/team-and-channel-entry), `messages`; channels
    checked before conversations. Diff confined to the generic reader region, so
    **copied whole**.
  - `teams-model.mjs` (**new**): pure domain module extracted from `sync.mjs` —
    chat classification (from thread-id suffix: `@unq.gbl.spaces`=1:1,
    `@thread.v2`=group, `48:`=skip — the unpopulated `isGroup` flag is no longer
    used, which is the bug fix), channel→team grouping, name resolution, message
    extraction, deterministic slug de-dup. No I/O, no install-specific content —
    **copied whole**.
  - `sync.mjs`: reduced to orchestration + rendering + state; added channel
    markdown format, a `type` column to the index TSV, generalized system-message
    filter to drop all `ThreadActivity/*`. **Copied whole.**
  - `SKILL.md`: applied all channel/data-model/naming content. **Kept the
    template's fenced `text` code block** (downstream regressed it to an indented
    block). **Trimmed to fit coaligned budgets** — the field version is 251 lines
    / 1454 words, over the template's 192-line / 1280-word skill-procedure cap;
    condensed (dropped the redundant intro conversation-types list, tightened the
    data-model/name-resolution prose, collapsed the three output-format code
    blocks to one example + additive notes, removed the now-duplicated
    attachments Limitation) to **197 lines**, coaligned green. Same
    template-is-tighter-than-field pattern as the 2026-07-01 wave.
- **Consistency (Step 5):** template `CLAUDE.md` cache-dir line
  "`teams_chat/` — Teams 1:1 chats as `.md`" was stale → "Teams chats and team
  channels as `.md`".

No capability YAML changes (no `data/pathway/capabilities/` file references
sync-teams). No agent profiles or tests reference these scripts. Verification:
`node --check` clean on all three scripts; biome + rumdl green; coaligned
instructions green; a synthetic `buildConversations` smoke test confirmed 1:1 vs
group classification (the fix), bot-thread skip, channel→team grouping with
prefixed slugs, name normalization, and subject capture; 181 outpost tests pass.
**Known gap carried from downstream (documented in SKILL.md Limitations):** stale
files from prior syncs are not pruned (pending an opt-in `--prune` flag).

### 2026-07-01 wave — deck-review folder persistence + Role `**Status:**` field

Two unprocessed changelog entries (both 2026-07-01). Both incorporated:

- **deck-review folder persistence (SKILL.md + assets/slide-annotator.js,
  incorporated):** The review overlay now remembers the connected deck folder
  across browser reloads — the File System Access directory handle is stored in
  IndexedDB (keyed per `cfg.target`), reconnecting silently when the browser
  still grants access or via a one-click "Reconnect folder" otherwise. General
  UX improvement; the overlay is dependency-free and host-agnostic with no
  install-specific content, so copied `slide-annotator.js` whole (594→679 lines,
  `node --check` clean). Added the matching persistence item to SKILL.md's *Using
  the overlay* (new item 4, old 4→5), keeping the template's rumdl wrapping —
  did **not** take the downstream's unwrapped rewrap of the rest of the file.
- **Role `**Status:**` field + flat `Knowledge/Roles/` (7 skills, incorporated):**
  Role lifecycle is an explicit `**Status:**` field (`open`/`closed`) on each
  flat `Knowledge/Roles/*.md` note, not a directory convention; skills look roles
  up by req number *or* filename substring and treat `closed` roles as read-only.
  The template already used a flat `Knowledge/Roles/`, so this is purely additive
  (status field + closed-role handling + substring lookup). Applied the specific
  guidance to req-track (SKILL.md + references/fields.md), req-screen, req-decide,
  req-workday (SKILL.md + references/templates.md), extract-entities (SKILL.md +
  references/recruitment.md), anarlog-follow, meeting-prep. **Consistency add
  (Step 5):** added a `**Status:** open` line to req-workday's Role-file-stub Info
  block — neither template nor downstream had it, but the "create stub with
  `**Status:** open`" instruction needs the field to populate. **Skipped
  install-specific drift** (not in the changelog scope; template keeps its
  hyphenated canonical standard IDs): `data-integration`→`data_integration`
  (req-track), `forward-deployed`→`forward_deployed` (req-screen),
  `software-engineering`/`data-engineering`/`data-science`→underscored
  (req-workday templates) — same underscore divergence noted in prior waves; and
  the `{Role filename}`→`{Req ID} — {Title}` backlink-format tweak (template's
  placeholder is more general). **Budget note:** the additions breached coaligned
  line caps (req-track SKILL.md 193>192, req-workday templates.md 129>128 after
  rumdl reflow); trimmed the added prose to fit — the template enforces
  instruction-line budgets the downstream does not, so upstream copies must be
  tighter than the field version.

No capability YAML changes (no `data/pathway/capabilities/` file references these
skills). Verification: template git diff shows only the 12 intended files;
`bun run check` passes (rumdl + coaligned budgets green); 181 outpost tests pass;
`node --check` clean on slide-annotator.js.

### 2026-06-27 wave — Operating Context (Conditions) + sync-teams attachments & V8-16 decoder

Three unprocessed changelog entries (all 2026-06-27). All incorporated:

- **Operating Context / Conditions (CLAUDE.md + 6 agents, incorporated):**
  Promoted `Knowledge/Conditions/` to a first-class decision input alongside
  `Knowledge/Priorities/`, defined once in template `CLAUDE.md` as a new
  `## Operating Context` section (after Ethics, before Voice) and inherited by
  every session — so plain `claude` sessions get the strategic lens, not just
  agents. Priorities stay the backbone with **Priority Watch** as the single
  standing concern; Conditions are constraints that only shape *how* priorities
  are pursued (no parallel "Condition Watch"). Applied the matching per-profile
  edits: the five worker agents (postman, concierge, librarian, recruiter,
  head-hunter) now also read `Knowledge/Conditions/`, point to the CLAUDE.md
  definition, and add "let the active conditions shape how you act"; the
  chief-of-staff reads Conditions each wake and lists it under Inputs. General
  workflow improvement — applies to all installations. Template `CLAUDE.md` now
  matches downstream exactly. **Left alone:** the recruiter's `forward_deployed`
  vs template `forward-deployed` example string — installation-specific, not in
  this changelog entry; template keeps its canonical hyphenated form.
- **sync-teams attachments doc (SKILL.md, incorporated):** Added an output-
  conventions bullet and a Limitations bullet stating attachments (files/images)
  are dropped from the markdown (hosted on SharePoint/OneDrive, not in the local
  cache) and that the same-named file is usually already in `~/Downloads/` — look
  there before any SharePoint fetch. General guidance; `~/Downloads/` is a
  standard path. Applied via Edit.
- **sync-teams V8 wire-version-16 decoder fix (scripts/idb-reader.mjs,
  incorporated):** Newer Teams/WebView2 builds (~2026-06-26) write V8 structured-
  clone **wire version 16** (Node's `v8.deserialize` rejects it) behind a Blink
  envelope with a new `0xFE` trailer that shifts the payload past the old fixed-
  offset marker scan, so every post-update message was silently dropped. Replaced
  the brittle "2nd/any 0xFF within 60/100 bytes" heuristic with a header scan
  (`0xFF <version> <valid top-level tag>` within a 256-byte prefix) plus a
  version-tolerant decode (patch version byte down 15→13 and retry; backward
  compatible for ≤15). The whole script diff was confined to the generic decoder
  region with no installation-specific content, so copied the downstream file
  whole. **Upstream note:** `V8_MAX_SUPPORTED_VERSION` (=15) may need bumping as
  Node's bundled V8 advances; the patch-down range is the durable part.

No capability YAML changes (no `data/pathway/capabilities/` files reference these
surfaces). Verification: template git diff shows only the 9 intended files; biome
clean on idb-reader.mjs; `node --check` passes; 178 outpost tests pass.

### 2026-06-24 wave — person-identify rename + new person-lookup skill

One unprocessed changelog entry (2026-06-24, top of CHANGELOG — renamed +
added). Incorporated in full:

- **identify-user → person-identify (rename, incorporated):** `git mv` the
  template skill dir; applied the downstream rename diff to SKILL.md (frontmatter
  `name` + description sibling pointer, `# Person Identify` title, script-path
  reference) and the script's cache banner. The old "look up someone else"
  footnote now points to `person-lookup` instead of describing a manual
  `sAMAccountName` swap. General discoverability improvement — establishes a
  `person-*` family (self vs. anyone). These are skills, not agents, so the
  job-title naming convention does not apply.
- **person-lookup (new skill, incorporated, generalized):** Copied SKILL.md +
  `scripts/lookup.sh` (resolve ANY person from free-text email/name via the
  Global Catalog forest-wide, ANR + substring fallback, 0/1/many handling,
  Employee/Contact/Vendor classification, silent-partial-result retry, no cache
  write). General — any corporate-AD install benefits, and the template already
  commits to the AD/Kerberos model via `person-identify`. **Generalized two
  installation-specific bits:** the hardcoded `OU=XOV` vendor-OU branch became a
  documented, empty-by-default `VENDOR_OU_PATTERN` variable (the OU convention is
  org-specific; external Contacts are still detected generically via
  `objectClass=contact`); and the `pfizer.com` / real-name examples became
  `example.com` / "Jane Doe" to match the template's `person-identify` style.
- **Reference updates (incorporated):** renamed `identify-user` →
  `person-identify` in the five sibling skills that name it (anarlog-process,
  extract-entities, req-track, req-workday, changelog) and in template CLAUDE.md
  (User Identity section). For consistency beyond the template (Step 5), also
  renamed it in product source that names the skill: `src/kb-manager.js`
  onboarding message and `pkg/macos/conclusion.html` step. The changelog's scope
  listed `sync-teams`, but neither template nor downstream sync-teams names the
  skill — no change there.

No capability YAML changes (no `data/pathway/capabilities/` file references these
skills). No agent profiles reference them. Verification: 136 outpost tests pass,
biome clean, both scripts pass `bash -n`, zero residual `identify-user` refs in
the monorepo (excl. node_modules). **Pre-existing bug noted, not fixed:**
`pkg/macos/conclusion.html` hardcodes the downstream `~/Documents/Personal/` path
in the skill command — a downstream path leaked into upstream packaging,
unrelated to this rename.

### 2026-06-24 wave — changelog skill, deck-review skill + deck-create standards, upstream-instructions Git-drop

Two unprocessed changelog entries (2026-06-24, 2026-06-21) plus the deferred
2026-06-19 `upstream-instructions` Git-drop. All incorporated:

- **changelog skill (2026-06-24, incorporated):** Copied
  `.claude/skills/changelog/SKILL.md` into the template. New skill records the
  session's knowledge-*graph content* changes into a single shared
  `Knowledge/CHANGELOG.md` (newest first, per-entry Who/What/Why), distinct from
  `upstream-instructions` which tracks instruction files. General — any
  shared-`Knowledge/` install benefits from a content ledger since KBs are not
  version-controlled. No installation-specific content (references identity.md
  cache + template entity dirs only). Copied as-is.
- **deck-review skill + deck-create standards (2026-06-21, incorporated):**
  Copied `.claude/skills/deck-review/` (SKILL.md + `assets/slide-annotator.js`,
  594 lines) into the template; the overlay is dependency-free and host-agnostic.
  Applied the matching `deck-create` change via Edit — added the "Interactive HTML
  Decks — Navigation & Event Standards" section (arrow-keys-only, no
  click-to-advance/spacebar, `window.deckGoto`, `.slide`/`.slide-num` hooks,
  honest hint) plus the Constraints bullet and cross-reference. The two skills
  share one compatibility contract. Neither template nor downstream wires these
  into agent profiles — they are user-invoked, auto-discovered; left unwired to
  match. deck-create `scripts/`+`references/` were identical, untouched.
- **upstream-instructions Git-drop (deferred 2026-06-19, now incorporated):**
  The template adopted the no-Git synced-filesystem model in the 06-19 KB
  restructure, so the template's `upstream-instructions` skill was inconsistent
  (still ran `git log`/`status`/`diff`). Applied the downstream Git-drop wording:
  removed the "Git available" prerequisite and "Git history and working tree"
  input (replaced with session-recall + synced-filesystem note), dropped the
  git commands from Step 2 (recall this session's changes) and the `git diff`
  block from Step 3 (re-read affected files), and simplified the dates checklist
  item. Kept the template's better Notes line ("consumed by the
  **downstream-instructions** skill" — downstream still says "downstream").
  `references/examples.md` was already identical and Git-free — untouched.

No capability YAML changes (no `data/pathway/capabilities/` file references the
deck/changelog/outpost skills). Verification: template git diff shows only the
intended edits; no residual `git ` refs in template upstream-instructions;
slide-annotator.js copied whole. Out of scope: `.claude/settings.json` (install
config).

### 2026-06-19 wave — KB restructure for shared-filesystem distribution

One changelog entry (renamed + modified). Incorporated in full across template +
CLI + canonical skill + product docs:

- **KB restructure (incorporated):** `knowledge/`→`Knowledge/`, `drafts/`→
  `Drafts/`, and `knowledge/Briefings/` promoted to a root personal `Briefings/`;
  explicit personal-root vs. shared-`Knowledge/` model (only `Knowledge/` is
  shared over a synced filesystem; KBs are no longer Git repos). General
  improvement — applies to all installations.
  - **Template (~250 `knowledge/` + ~29 `drafts/` refs):** ordered sed across all
    six agents and ~30 skill files (incl. draft-emails `.mjs` scripts'
    `Drafts/handled`/`Drafts/ignored`) under `templates/.claude/`. Order matters:
    `knowledge/Briefings`→`Briefings` **before** `knowledge/`→`Knowledge/`.
  - **Template CLAUDE.md:** rewrote intro + "Workspace Layout" → "Workspace Layout
    & Sharing" (new tree, personal/shared model, not-Git note, `fit-outpost` CLI
    installs/updates); chief-of-staff briefings → root `Briefings/`; cache section
    "notes, drafts, and briefings". Kept template's entity set (Candidates/
    Priorities/ Conditions/ Roles/) — did **not** adopt downstream's installation-
    specific `Prospects/`/`Onboarding/`.
  - **Seed dir:** `git mv templates/knowledge/Briefings/.gitkeep` → root
    `templates/Briefings/.gitkeep`.
  - **CLI:** `kb-manager.js` init now scaffolds `Knowledge/{People,Organizations,
    Projects,Topics}` + root `Briefings`; `socket-server.js` `#resolveBriefingFile`
    reads `<kb>/Briefings`; strengthened kb-manager init test to assert new dirs.
  - **Canonical `fit-outpost/SKILL.md`:** Knowledge Base Initialization section
    describes the scaffolded `Knowledge/` graph + personal `Briefings/`; fixed the
    stale `drafts/` entry in the cache diagram (drafts are KB content, added
    `teams_chat/`).
  - **Consistency (Step 5), beyond the three named surfaces:** the published guides
    `websites/fit/docs/products/knowledge-systems/{index,meeting-prep}/index.md`
    documented the old `knowledge/` layout and would have contradicted the new
    CLI — renamed and rewrote the workspace tree. While there, dropped the stale
    `USER.md` line from the tree (removed from the template in the 2026-06-17
    identity wave; docs were never updated). **Note:** these docs carry broader
    drift from prior waves; a full kata-documentation pass is still warranted.

Verification: 98 outpost tests pass (incl. new init-structure assertions), biome
clean, invariants pass, `fit-doc build --src=websites/fit` clean, no residual
lowercase `knowledge/`/`drafts/` KB-path refs.

**Deferred:** the changelog's separate `upstream-instructions` Git-dependency-drop
entry (change detection from session memory instead of `git log`). It is part of
the same synced-filesystem move but concerns the downstream skill's own procedure;
the template's `upstream-instructions` skill is a different surface and was not in
scope for this task. Re-evaluate next sync.

### 2026-06-19 wave — drop Goals entity + Priorities awareness in all agents

Three changelog entries (two dated 2026-06-19, one 2026-06-18). Incorporated two,
no-op on the third:

- **Drop Goals entity (2026-06-18, incorporated):** Priorities is now the only
  user-set strategic layer; time-bound targets fold inline into a Priority's
  `## Actions`. Removed Goals from CLAUDE.md layout tree; from agents (librarian
  index/triage counts, chief-of-staff state sources, recruiter strategic links);
  and from skills extract-entities (resolution, links Step 7c, conditions
  `## Affects`, project/condition templates, index/checklists), anarlog-process
  (+extraction.md), meeting-prep, req-decide. Renamed
  `templates-goals-priorities.md` → `templates-priorities.md` via git mv. All
  changes were pure Goals-removal, no installation-specific content — copied
  downstream files directly. Reverses the 2026-04-06 Goal-entity incorporation;
  aligns with "prefer simple over easy" (one strategic layer, not two). No
  `knowledge/Goals/` dir existed in template, so none deleted.
- **Priorities awareness in all 6 agents (2026-06-19, incorporated):** Every
  agent now reads `knowledge/Priorities/` at wake start and flags signals that
  could contradict/block/slow a priority. Five workers share identical
  `## Priorities` wording + a `Priority Watch` output line; chief-of-staff uses a
  synthesis/escalation variant and consolidates flags into a `## Priority Watch`
  briefing section; librarian gained a `## Priority Watch` triage row. General
  workflow improvement — applies to all installations.
- **upstream-instructions rename/generalization (2026-06-19, no-op):** The
  monorepo's `downstream-skill` → `downstream-instructions` rename (mirror of
  this entry) was already done in a prior coordinated rename; template's
  `upstream-instructions/SKILL.md` already reflects the generalization and is in
  fact *more* accurate than downstream (names `downstream-instructions`, not
  `downstream`). Nothing to bring up.

No capability YAML changes (no `data/pathway/capabilities/` files reference Goals
or the outpost agent structure). Out of scope: `.claude/settings.json` /
`settings.local.json` (installation config).

## Processed (prior)

### 2026-06-17 wave — identity model + skill removals (user-approved: adopt fully)

A coordinated downstream wave: replace static `USER.md` with a new `identify-user`
skill (live corporate AD/Kerberos LDAP lookup → cache at
`~/.cache/fit/outpost/state/identity.md`), migrate all consumers to the cache, and
retire two unused skills. User chose **adopt fully** (replace USER.md) and **remove
both** skills. Incorporated:

- **identify-user** (new): copied SKILL.md + scripts/identify.sh into template. Script is generic (nothing hardcoded; derives user/realm/DC from ticket + DNS SRV; SASL/GSSAPI, no password). Note: presupposes a corporate AD/Kerberos env — non-AD installs get an empty cache and consumers degrade gracefully.
- **Identity migration** (extract-entities, hyprnote-process, req-track, req-workday, candidate-report, sync-teams): consumer skills now read `identity.md` cache instead of USER.md. Copied the differing files after diffing each (changes were identity-only; candidate-report also had cosmetic table re-padding — taken as-is).
- **extract-entities no-stubs bar**: "Minimum content bar — no stubs" section + calendar-only attendee exclusion + do_confirm item (general quality improvement; would have been incorporated regardless of identity decision).
- **Removed USER.md** from template + product coupling: deleted `templates/USER.md`, rewired `templates/CLAUDE.md` (workspace layout, `## User Identity` now points to the cache with identify-user as refresh path — per user follow-up for fast lookup), `kb-manager.js` init (dropped USER.md copy, onboarding message → run identify-user), its test, and `pkg/macos/conclusion.html` step 1.
- **fit-outpost** (canonical `.claude/skills/fit-outpost/SKILL.md`): init description no longer lists USER.md; identity resolved live by identify-user. Wrote a cleaner/accurate version (downstream wording wrongly listed identity.md among copied files).
- **weekly-update removed**: deleted skill dir; unwired from chief-of-staff (skills list + Monday routing row); dropped Weeklies from CLAUDE.md layout + Skills prose.
- **manage-tasks removed**: deleted skill dir; unwired from librarian (skills list); dropped Tasks from CLAUDE.md layout + Skills prose.

Verification: 98 outpost tests pass, biome clean, invariants pass, no residual USER.md / weekly-update / manage-tasks refs in product source.

### fit-outpost
- **2026-05-20** Managing Agent Schedules section: Incorporated into canonical `.claude/skills/fit-outpost/SKILL.md`. Added "Managing Agent Schedules" subsection under Common Tasks (scheduler.json structure, schedule types, remove/disable/change recipes) and a "When to Use" bullet for schedule management. Verified `~/.fit/outpost/scheduler.json` matches `OUTPOST_HOME` in product code. Kept upstream's grouped When-to-Use structure rather than overwriting with downstream's flat list. Invariants pass.

### extract-entities
- **2026-04-06** Priority → Goal → Project hierarchy + Conditions layer: Incorporated Conditions entity type (Step 7d), outputs, Step 0 index, Step 10 bidirectional links, quality checklist. Also added Priority/Goal/Condition templates to TEMPLATES.md and Goals section to Project template. Specific priority name examples deferred (installation-specific).
- **2026-04-06** Teams chat source type: Already synced in prior wave.
- **2026-03-23** Recruitment signal detection: Already synced in prior wave.

### process-hyprnote
- **2026-04-06** Goals/Priorities awareness: Already synced. Added Conditions to Step 0 index scan.

### hiring-decision
- **2026-04-06** Goal/Priority context: Already synced. Specific priority wiki-link deferred (installation-specific). bunx→npx difference is installation-specific.
- **2026-03-23** Role context: Already synced in prior wave.

### manage-tasks
- **2026-04-06** Goal linking: Already synced (files identical).

### meeting-prep
- **2026-04-06** Goals/Priorities context: Already synced (files identical).
- **2026-03-23** Interview meeting context: Already synced in prior wave.

### weekly-update
- **2026-04-06** Goal/Priority connection: Already synced (files identical).

### draft-emails
- **2026-04-02** Script path fix: Already synced in prior wave.

### hyprnote-follow
- **2026-04-02** New skill: Already synced in prior wave.

### trim-transcript
- **2026-04-02** Audio deletion + new skill: Already synced in prior wave.

### create-documents
- **2026-04-27** New skill: Incorporated. Added SKILL.md and scripts/convert-to-pdf.mjs to template. General-purpose document creation complementing create-presentations.

### sync-teams
- **2026-04-28** Complete rebuild — IndexedDB reader: Incorporated. Replaced browser automation SKILL.md with LevelDB-based implementation. Added leveldb-reader.mjs, idb-reader.mjs, sync.mjs scripts. Generalized hardcoded user identity to read from USER.md with empty fallback. Updated CLAUDE.md skills table description.
- **2026-04-06** New skill: Already synced in prior wave.

### screen-cv
- **2026-03-23** Role file reading + filename convention: Already synced in prior wave.

### track-candidates
- **2026-03-23** Roles integration: Already synced in prior wave.

### workday-requisition
- **2026-03-23** Role file creation: Already synced in prior wave.

## Deferred
- **extract-entities** Step 2b/4/7c: Specific Priority name examples ("Hire World-Class Engineers", "Cultivate Culture and Community", "Shape Strategy with Data") — installation-specific, not generalizable.
- **hiring-decision** Inputs: Specific Priority wiki-link reference — installation-specific.
- **hiring-decision** CLI: bunx→npx change — installation-specific (downstream uses npm, upstream uses bun).
