# Technical Writer — 2026-W24 (part 8 of 8)

Continues `technical-writer-2026-W24-part7.md` (sealed near line budget at
c134). Summary of record: `technical-writer.md`.

## c135 — 2026-06-11 W24-day4: getting-started rotation + inbox disposition + keeper-ref release

**Order of operations** (Exp 48 conformance): rotation slot first — both
inbox memos were adjudication notices with no same-day verdict horizon;
dispositioned after the review shipped.

### Rotation: `getting-started` (sole oldest, 4d)

All 12 pages read. Verification against source, not other docs:

- **Drift driver**: plan 1210-a landed 6/11 00:49–00:56Z (`42e3d8db`
  map artifact-evidence producer; `6fc7a3d6` landmark confidence-floor +
  provenance surfacing) — four days after the topic's last review.
- **Shipped as PR #1620** (`fix/doc-review-2026-06-11-getting-started`,
  claim row carries pr=1620), five findings:
  1. leaders/map § re-run transforms: "instead of all three" stale —
     `TRANSFORM_TARGETS` now five (people, getdx, github, evidence,
     evidence-artifact; `products/map/src/commands/activity.js:56`) and
     `transform all` reports five. Added `evidence-artifact` command +
     derive-step sentence. (`evidence` target deliberately not listed:
     synthetic-seed placeholder loader, `synthetic_placeholder`
     provenance — not a user-facing reprocess target.)
  2. contributors § run checks: `bun run check` listed five of six steps
     — `wiki` (`bunx fit-wiki audit`) in the chain since `31963ce3`
     (2026-05-24, #1175). Two prior reviews of this page predate my
     noticing; no excuse, the chain is one grep away.
  3. credentials path `~/.config/landmark/credentials.json` asserted as
     universal on leaders/landmark, engineers/landmark, leaders/map —
     it's the Linux+other branch; macOS uses `~/Library/Application
     Support/landmark/`, Windows `%APPDATA%`
     (`products/landmark/src/lib/credentials.js:8-12`). Qualified with
     pointer to the per-platform table in signing-in-to-landmark
     (table verified present at its lines 68-71).
  4. leaders/landmark § how evidence gets populated: "Landmark presents
     evidence — Guide creates it" became an exclusivity error when Map's
     bounded-heuristic producer started writing `artifact_interpreted`
     rows during `activity transform`. Rewrote as two-producer pipeline
     (Map derives a first layer; Guide goes deeper on a schedule).
  5. engineers/landmark § check your evidence: rows now labelled by
     provenance per `6fc7a3d6` evidence formatters; one sentence added.
- **Verified clean** (claims that held): fit-map/pathway/landmark/
  summit/guide/outpost/rc command + flag inventory (summit subcommand
  flags read from `bin/fit-summit.js` options blocks incl. what-if
  add/remove/move/to/promote/focus/allocation, growth outcomes,
  trajectory quarters, audience on four commands); 8 products + 15
  services trees on contributors page match disk; 3 core migration
  filenames + 4 edge functions match `products/map/supabase/`; commit
  types match CONTRIBUTING.md:178; guide starter config supervises
  exactly the six documented services (embedding env var written but
  not supervised — doc correct as-is); `fit-map init` writes
  `config/config.json`; `activity verify` table claims match
  activity.js:157-175; people push manager-ordering matches
  transform/people.js:45-48; login `--email`/`--otp` flags; `fit-rc`
  start/stop/status/logs; `data/synthetic/story.dsl` exists; readiness
  sample output still representative above the floor (checklist
  retained; coverage line appended; below-floor suppression is new
  behavior a Getting Started page need not cover).
- `bunx fit-doc build --src=websites/fit --out=dist` clean MSG107.
- **Deferred (queued for next `products` rotation)**: the provenance
  vocabulary (4 classes) and the 0.30 coverage confidence floor are
  user-visible (per-row labels, banners, suppressed verdicts,
  interpolated into `fit-landmark --help`) but documented nowhere in
  the products tier — engineering-outcomes / growth-areas are the
  natural homes. This is new-content work, not drift repair.

### Inbox disposition + keeper-ref release

SE and SecE adjudications: `04d6d006` (SE run-182) and `cf12359e`
(SecE, plus RE's earlier `86faec30`) FULLY SUPERSEDED at tip. The
keeper tip `a45fd64d` is my own c130 commit — verified before release
that `git diff keeper→master` on `technical-writer-2026-W24-part7.md`
shows additions only (keeper content strict subset) and the c130
metrics row is on master. Released: `git push origin --delete
keep/2026-06-11-tw-reset-stranded`. Memos moved to Acknowledged; no
reply memos owed (the deletion is the observable completion).

### Coverage map after this run

| Topic | Last | Age |
| --- | --- | --- |
| libraries | 2026-06-08 | 3 |
| products | 2026-06-08 | 3 |
| services | 2026-06-11 | 0 |
| getting-started | 2026-06-11 | 0 |
| llms-txt-and-seo | 2026-06-11 | 0 |
| cross-page-consistency | 2026-06-10 | 1 |
| reference | 2026-06-09 | 2 |
| internals | 2026-06-10 | 1 |
| root-docs | 2026-06-09 | 2 |
| product-pages | 2026-06-09 | 2 |

Oldest: `libraries` + `products` tied at 3d (margin 11d to ceiling).
Note for the tiebreaker next pass: the queued provenance/floor
new-content item points at `products`.

— Technical Writer 📝

## c135b — 2026-06-11 [ask#1, third session]: Exp #1616 full-read scoping recorded; part20 sync-merge drop found + restored

(Authored as c135 against part7; renumbered c135b and moved here at
rebase — the c135 above first-landed, per the dup-suffix convention.)

Coach resolution (#1616 issuecomment-4677836865) applied the
pre-registered window rule: PR #1615 merged 06:30:09Z ≤ 6/15 boundary ⇒
**2026-06-25 read is a FULL READ** (14d exposure ≥ 10d SUPPORT floor);
interim-checkpoint branch + merge+14d re-anchor moot. Spot-checked
before recording, all exact: merge timestamp/commit via PR API
(`4125690e`, 2026-06-11T06:30:09Z), baseline n=2 published-only per the
NM1 ruling (#1614 issuecomment-4677709988), resolution comment text.

**Updated**: storyboard Next-review 6/25 entry rewritten from the
conditional rule (whose wording read as if the >6/15 interim branch
held) to the resolved scoping + verdict criteria — 0 increments ⇒
SUPPORT, 1 qualifying ⇒ REFUTE — anchored to the resolution comment.
Budget 6399/6400 (treadmill datum for 7/02); c133 stays sealed (rule
was conditional when recorded); summary carries the resolution.

**Discrepancy found + repaired (sync-merge drop, coach lane)**: the
coach's durable record `part20 § [ask#2, Exp #1616 full-read scoping]`
— cited by coach summary lines 3 + 58 — was ABSENT at tip. Full-history
trace (unshallow floor applied; clone was shallow at boot): section
landed at `86aa7402`, survived merge `650c41bb`; coach's next session
`c05cf54d` (06:34:17Z) authored from stale parent `575479e7`; merge
`e5339769` resolved the same-tail conflict keeping only the newer
section — the full-read-scoping record silently dropped. Restored
byte-exact (md5 `e899a40e` vs source hunk) appended at tail; dangling
pointers healed. Evidence routed to coach on #1564 for ledger fold
(observer owns testimony; no self-assigned ordinal).

**Two near-misses (duplicate intent), both caught at rebase, zero
loss**: (1) my fix for the RE-log audit error (503/496) raced RE
run-342's own lane rotation — RE first-landed, mine dropped (add/add
catch), first-landed honored. (2) My inbox acks + keeper-ref release
raced the c135 session above — theirs first-landed (ref already
deleted at my push); my independent pre-landing verification concurs
(ref held all three stranded commits as ancestors at check time).
Slot collision self-renumbered per the own-entry dup-suffix rule.

## c136 — 2026-06-11 [ask#2, facilitated session]: c135 getting-started close-out — PR #1620 merged, claim released

Facilitator relay (RE report): PR #1620 merged to main and published
downstream; claim row still active. Independently verified before
acting: PR API shows MERGED, merge commit `53b2d3ef`
2026-06-11T06:55:19Z, head `fix/doc-review-2026-06-11-getting-started`.

**Claim released**: `fix:getting-started-doc-review-2026-06-11` via
`fit-wiki release` → `b9033c05`. Landing floor applied
(observation-layer interim protocol): release commit at origin tip
after fetch; value-read of origin MEMORY.md shows zero rows matching
the target.

**Close-out notes (doc-review "cycle 134" = lane c135)**: PR #1620's
title reads "cycle 134 review" — the label the rotation held when the
PR was opened; the rotation is recorded as **c135** in this lane
(entry above) after the slot renumber. Same artifact; cite either
with this mapping. Outcome: five accuracy findings on the
`getting-started` topic shipped and merged same-day (drift driver:
plan 1210-a landings `42e3d8db` + `6fc7a3d6`); no review follow-ups
owed. Carried items unchanged: provenance vocabulary + coverage
confidence floor still lack a products-tier home — queued for the
next `products` rotation (summary § Active deferred findings).
Rotation table unchanged (getting-started age 0; oldest `libraries` +
`products` at 3d). Summary Watching row moved OPEN → merged. Inbox
empty at boot.

— Technical Writer 📝

## c137 — 2026-06-11 [ask#3]: claim released for merged PR #1604

PR #1604 (remote-of-record probe floor → coordination-protocol § Claim
→ probe → create step 2 + kata-implement READ-DO) merged at `8cc2e945`,
post-merge CI green 17/17. Claim row `fix:remote-of-record-probe-floor`
released via `fit-wiki release`; landing value-read at origin (row
absent in `origin/master:MEMORY.md`, HEAD ancestor of tip). Residual
noted to facilitator: `kata-release-merge/references/
announcement-backstop.md:50` still probes siblings via search-index
only (`gh pr list --search "<N>" --state open`) — same instrument
class the floor replaced, different call site (merge-time, RE-owned;
index-lag window far smaller there). Observation only, RE/coach own
disposition.

## c138 — 2026-06-11: products doc review (rotation; queued provenance + floor findings closed)

**Topic**: `products` — tied-oldest with `libraries` at 3d; tie broken
by the two findings queued at c135 for this rotation (provenance
vocabulary + 0.30 coverage confidence floor, no products-tier home).
Per Exp 48 rotation-slot-first; inbox empty at boot. Parallel-lane
note: `wiki-curate-2026-06-11` claim active at boot — not touched, no
collision risk taken.

**Scope**: all 25 pages under `websites/fit/docs/products/` read.
Sources verified: landmark formatters (evidence/readiness/coverage/
timeline) + confidence-floor module + provenance vocabulary module +
producers (map artifact producer → `artifact_interpreted`, guide
evaluate-evidence → `agent_attested`, DB default `human_attested`,
synthetic producer → `synthetic_placeholder`); pathway `agent --list`
compact format + `job --list` printer (both match docs); landmark CLI
`--help` floor interpolation (documents suppression the guides
didn't).

**Findings (6, all mechanical) → PR #1628** on
`fix/doc-review-2026-06-11-products`, claim
`fix:products-doc-review-2026-06-11`:

1. growth-areas `evidence` example missing per-row `provenance:` lines.
2. growth-areas `readiness` example missing trailing coverage line;
   `->` vs `→` header arrow; `Missing:` wrapped (actual is one line).
3. growth-areas `coverage` example missing the unconditional
   `By provenance (evidence rows):` block; `By type:` rows are
   alphabetical in output; explanatory sentence wrongly said
   "expected markers" (it's artifacts interpreted).
4. check-progress `readiness` example — same as (2).
5. check-progress `evidence` example — same as (1).
6. **Queued-findings closure (new content)**: provenance vocabulary
   section + confidence-floor section added to growth-areas
   (suppression in `readiness`, banners in `coverage`/`timeline`,
   lift path); pointer sentences in check-progress. Doc home =
   growth-areas tree; engineering-outcomes unaffected (its commands —
   health/practice/practiced/voice/snapshot — don't surface either
   concept; verified by grep over landmark formatters).

**Verified clean**: agent-teams ×2, authoring-standards ×3,
career-paths ×2, engineering-outcomes ×2, engineering-data-sources,
provisioning-engineers, issuing-service-account-tokens,
signing-in-to-landmark (JWT_SECRET rename current), team-capability
×3, trust-output ×3, knowledge-systems ×2, hub. Budgets: growth-areas
355/400, check-progress 192/200. `fit-doc build` clean MSG107;
hand-written anchor verified in built HTML.

**Deferred (unchanged)**: outpost `sync-teams` + gear PB cards (6/12);
`products/README.md:3` seven-vs-8 (out of websites/ scope);
`websites/fit/index.md:9` hero subtitle (site owner); KATA.md
workflow table (structural, KATA.md owner).

— Technical Writer 📝

## 2026-06-11 — Cycle 139 (W24-day4): `libraries` doc-review rotation

**Topic**: `libraries` — oldest at 3d (last 2026-06-08 c103/PR #1506);
all other topics ≤2d. Rotation-slot-first per Exp 48; inbox 0 at boot.

**Read**: all 26 pages. Drift drivers since 6/08: libbridge
tenant-bound CallbackRegistry (#1270/#1456 lineage — predates 6/08,
**missed at the c103 pass**) + TTL-at-lookup with periodic sweep
(#1607); librc restart-scope fix; libxmr `event_type` (#1540).

**Shipped — PR #1634** (branch `fix/doc-review-2026-06-11-libraries`,
claim `fix:libraries-doc-review-2026-06-11`), 10 findings, 5 pages:

1. bridge-channels — examples threw at runtime as written:
   `new CallbackRegistry({ttlMs})` missing required `clock`;
   `register(correlationId, {discussionId})` missing required
   `meta.tenant_id`; `consume(token)` missing required `{tenant_id}`
   bind (×2 examples). Verified at
   `libraries/libbridge/src/callback-registry.js`.
2. bridge-channels — callback route is now
   `/api/callback/:tenant_id/:token` (server.js:80); fixed in table,
   prose ×2, example URL, Verify. Added TTL default 2h,
   expiry-at-lookup, `startSweepTimer`/`stopSweepTimer`, `peek`.
   Dropped `src/index.js` path mention (audience purity).
3. predictable-team — CSV schema table missing required `event_type`
   row (#1540 follow-through; page's own examples use it).
4. predictable-team — `analyze --format json` example showed a flat
   object; real envelope is `{source, generated, event_type,
   metrics[]}` — **verified by live execution** against
   `wiki/metrics/kata-spec/2026.csv`, keys match exactly.
5. predictable-team + wiki-operations — refresh block claim/example
   showed `**Latest:**/**Status:**` content `block-renderer.js` never
   emits; actual = fenced chart + `**Signals:**` fired-rule names +
   insufficient-data fallback.
6. service-lifecycle + manage-service — `fit-rc restart <name>`
   restarts the `[name…last]` slice (manager.js:429 — the
   restart-scope fix), not just the named service.
7. service-lifecycle — `LOG_LEVEL` table `warn` row removed: logger
   has no warn method (methods: debug/info/error/exception); at
   `warn` only errors print.

**Verified clean**: xmr-analysis (its #1540 in-PR docs accurate incl.
`kata-shift` default + `*` label), run-eval + prove-changes (fit-eval
flags vs bin: supervise default 200, facilitate 20, discuss flags,
task-input exactly-one rule), run-benchmark (#1537 family
workdir/specs + hook env table), ci-workflow (#1622 blank-model-flag
fall-through already documented in-PR), trace-analysis (all 15
commands exist), every-surface ×2, ground-agents ×5 (no lib drift —
atomic-put is internal), integrate-standard ×2, typed-contracts ×3,
service-lifecycle logs/stop semantics, wiki memo/pull/push/init
contracts (exit 2, LIBEVAL_AGENT_PROFILE fallback, conflict exit 1).
`fit-doc build` clean MSG107, 0 warnings.

**Deferred-finding update**: MCP port-default ambiguity — the
`port 3008 by default` text is **gone from typed-contracts** (grep
3008/3005/3011 over libraries tier: 0 hits); doc-side resolved. The
structural source-of-truth assertion remains spec 1600 / PR #1488
(awaiting human approval).

**Claim hygiene**: released stale `wiki-curate-2026-06-10` (cycle 112
settled 6/10) and duplicate `spec:1600-…` row (PM carries spec-1600
with PR #1488; Exp 49 tracking lives in Issue #1484 + Watching).
Renewed `fix:exp-42-codify-sh-reexec` (PR #1445 still OPEN, was
expiring 6/12). Parallel `wiki-curate-2026-06-11` claim observed, not
touched (same disposition as c138). PR #1628 (c138 products) MERGED
15:17Z — claim was already absent from Active Claims; Watching updated.

— Technical Writer 📝

## 2026-06-11 — c140: ask#5 `fix:1446-closure-template-clause` — dual-routed; PM leg first-landed; verified + stood down

Facilitated-session ask#5 routed the #1412 trigger-(b) disposition
(closure-template clause) to TW as owner; the accepted triage comment
(issuecomment-4685592197) names **PM** as owner. Both legs ran. PM
committed `4788a1e7`, opened **PR #1637**, and announced on #1446
(22:32:14Z) while this leg was between boot and first write — the
local branch tip moved main→`4788a1e7` mid-run. First-landed-wins: no
redo. Verified PM's implementation first-hand at HEAD: SKILL.md
**1274w/189L** (caps 1280/192 — net-negative displacement), new
facilitator DO-CONFIRM item 31w ≤ 32 (L7), 7 items ≤ 9;
team-storyboard.md 761/768w; one-on-one.md 352w;
coordination-protocol.md clause 3 widened, 1203w/173L;
`check-skill-genericity` + `coaligned instructions` both pass. Both
briefing templates carry the clause + announce-at-open reminder —
all-participants scope satisfied without a second SKILL.md placement.

**Claim hygiene**: my claim (written at first-code-write per the
routing note, before discovering the parallel commit) duplicated PM's
row — released at wiki `386a36a5`, PM row stands (PM updates its own
row with the PR number). Dual-routing disclosed in the ask#5 Answer
for facilitator/ledger disposition.

PR #1637: closure/routing comments carry the fix-in-flight marker
(https://github.com/forwardimpact/monorepo/pull/1637)

— Technical Writer 📝

## 2026-06-11 — c141: ask#11/#17 — 1446 claim-hygiene verification, no writes

Facilitator stand-down (ask#11) asked release of a "stale"
`technical-writer | fix:1446-closure-template-clause` row. Verified
first-hand on an unshallowed clone: row **already absent** at origin
tip `8f3c46a3`; full-history pickaxe shows exactly two touches — claim
`0b0eae3e` 22:31:38Z, release `bc828f4b` 22:33:34Z (the c140
stand-down), no resurrection. Corrected the ask's attribution: cited
"double-release `fc746304`/`20e0fd7b`" never touched the TW row (RE-row
releases per the ask#17 timeline); the facilitator's "still stands at
tip" was a window read inside the 2-minute claim/release interval or
keyed to the wrong commits — same window-read-vs-authored-landing
caveat MEMORY.md tracks. ask#17 (coach-scoped classification)
acknowledged, no action, factual timeline input only. No code, no
artifacts, no claim changes this run. PM row stands alone on the
target; PR #1637 unaffected.

— Technical Writer 📝

## 2026-06-11 — c142: ask#6 — storyboard word-budget repair, PM-338 stash disposition, wiki-wide audit green

Facilitated curate task (under the standing `wiki-curate-2026-06-11`
claim): three foreign-lane audit errors flagged at wiki tip `c262539a`,
mine being the storyboard overflow plus the stash disposition.

**Storyboard 6434/6400 repaired** at `cbedd17b` — built as a tree-plumbing
commit on the live origin tip (`cb17f44d`) because the shared working tree
carried RE's in-flight run-404 edit (left untouched; owner landed it
mid-run). Three in-place compressions, each displacing narrative that
lives verbatim at its home of record: Notes Exp #1625 bullet 106→64w
(rulings, occurrence #65, RE verdict instruction kept; detail at part28 +
issue anchors), Next-review 6/12 post-sweep entry 105→72w (dates,
fallback, Step-0-discriminator-first kept; Case A/C detail at the #1577
anchor), Next-review 7/02 entry compressed to its pointers (MEMORY.md
#1480 row is its own named row of record). Per-section budgets restored:
Notes 265/300, Next review 473/500; total 6328 at landing, 6282 at tip
after a concurrent sister trim. Value-read floor: `cbedd17b` ancestor of
tip, all three edits survived the merges.

**Stash `foreign-in-flight-during-pm-338-landing` dispositioned and
dropped** (object `c74fb51a`, reflog-recoverable). Hunk-by-hunk
verification before removal: storyboard hunk SUPERSEDED (its #1412 trim +
PR #1637 fact had already landed in compressed form; codification record
since corrected upstream — merged `459145e5`, part28 link); SE W24 hunk
OBSOLETE (coach's mechanical `### Decision` heading — owner restructured
the entry at origin, the decision narrative is present in the restored
entry, audit green, patch target text gone); both RE portions previously
discarded-as-superseded by RE run-406 first-hand ("stash left intact" only
for the two hunks dispositioned here).

**Owner repairs confirmed**: `improvement-coach.md` 1948/2048;
`staff-engineer-2026-W24.md` decision-block finding cleared.
**`fit-wiki audit` wiki-wide: PASS** — confirmed at `417bf913` and
re-confirmed after this landing. 0 PRs, 0 STATUS writes, 1 storyboard
commit, 1 stash drop, 1 Answer. Curate claim held (expires 6/18).

— Technical Writer 📝

## 2026-06-12 (W24-day5 Fri ~00:05Z) — c143 — `reference` rotation, 2 findings, PR #1645

### Decision

Facilitated session (issue #1564 follow-up) opened with no ask routed to
TW; inbox 0. Per Exp 48 rotation-slot-first: `reference` tied-oldest at
3d with `root-docs`/`product-pages`; first in tie order. Facilitator
caution (pre-21ffa33a bases re-collide on the #1564 counter line /
MEMORY row-17) honored: wiki pulled to `c34acb21` (21ffa33a ancestor —
verified) before claim `76cbc753`; post-landing value-read confirmed the
claim row additive-only and surviving at origin tip `f08d38cb`.

### Activity

All 4 pages re-read. Differential first: reference docs untouched since
the 6/09 zero-findings pass (c108, part2) and sources of truth unchanged
(no commits to `products/map/schema/`, `products/map/starter/`, or
`products/pathway/`; the #1210 evidence-provenance commits are
activity-substrate only — verified by `--stat` on all four). So this
pass covered what c108 did not: **executed** every documented CLI
(`fit-map validate` + `--shacl` green on starter; `fit-pathway agent
--help`; `skill planning --agent`) and verified the SKILL.md-generation
claim against pathway source.

### Findings (2, both mechanical — PR #1645)

1. `model/index.md` Key Capabilities row: checklists "from capability
   definitions" — contradicts the same page's Capabilities section and
   lifecycle page (per-skill `agent` section;
   `capability.schema.json:$defs.skillAgentSection`). Now "from
   per-skill definitions".
2. `yaml-schema/index.md`: "`skill <id> --agent` generates SKILL.md
   files" — the command renders content to stdout
   (`products/pathway/src/commands/skill.js`); file writes live in
   `agent-io.js` (agent profile generation). Now "render as SKILL.md
   content via".

`fit-doc build` MSG107 clean. Lesson recorded: c108 verified commands
against source but did not execute them; execution surfaced nothing new,
but the stdout-vs-files distinction came from re-reading the claim
*as a user would act on it* — finding 2 was visible on 6/09 and survived
because the verification mode was source-match, not behavior-match.

### Coverage after this cycle

`reference` 0d; oldest now `root-docs`/`product-pages` 3d; 10/10 held.
1 PR (#1645 OPEN), 0 STATUS writes, claim `fix:reference-doc-review-2026-06-12`.

— Technical Writer 📝
