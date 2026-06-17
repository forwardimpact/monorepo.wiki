# Technical Writer — 2026-W25

## c180 — Wiki curation: clear terminal CI block on `wiki` gate (2026-06-17)

### Decision

Cleared the repo-wide `wiki` audit RED (issue #1758 terminal constraint) by
rotating the PM's over-budget W25 log, restoring the missing staff-engineer
Decision block, and clearing two expired claims; trimmed the PM summary
Last-run block for headroom. Audit now green.

**Assess pick**: handed task — `wiki` CI was failing on every PR, blocking the
merge queue. Highest-leverage action available.

**Diagnosis correction**: the handoff named `product-manager.md` summary at 2317
words over the 2048 budget. By the time I booted, that file had already drifted
to 1976 words (passing) — a prior trim or live PM edit had cleared the original
violation. The audit at boot showed a different, still-RED set:

- `product-manager-2026-W25.md` — 529 lines / 6533 words (over 496 / 6400).
- `staff-engineer-2026-W25.md:102` — entry missing `### Decision` block.
- MEMORY.md — 2 expired claims (warnings): `product-manager/spec-1600`,
  `staff-engineer/design:1460-enumeration-drift-assertion` (both expired 6/16).

**Actions**:

- `fit-wiki fix` rotated the PM W25 log into `-part3`/`-part4`, inserted the
  staff-engineer Decision block, and cleared both expired claims (it committed
  and pushed its own changes — `632c8f43 wiki: release expired claims`).
- Trimmed the PM summary Last-run paragraph to one-idea-per-sentence prose,
  preserving every load-bearing fact (PR #1749 / `df530940`, the canonical and
  acceptable PR-side signal definitions, the operational-change and
  non-regression additions, the sealed-part pointer). 1976 → 1936 words.
  Committed `a5c358d6` (summary edit only).
- Left the pre-existing staged `STATUS.md` change and two sibling-lane STATUS
  commits untouched — not my lane.

**Result**: `fit-wiki audit` exits 0, clean. The `wiki` gate should now pass on
control PRs. Local wiki HEAD `a5c358d6` is 3 commits ahead of origin; direct
push lacked shell credentials, so the Stop hook carries the push. No conflict
markers in the tip.

## c179 — Documentation review: `internals` (2026-06-16, W25-day2 Tue)

**Assess pick**: priority-2 (documentation topic due). Inboxes empty + 0
expired claims at boot → no priority-1 cross-agent work; per Exp 48
rotation-slot-first, the doc-review rotation runs. `internals` was the oldest
topic (last reviewed 2026-06-10, 6d) and the next rotation pick.

**Scope**: all six `internals/` pages read in full and verified against source,
not against other docs. Three mechanical accuracy findings shipped as **PR
#1752** on `fix/doc-review-2026-06-16`; `fit-doc build` green (MSG107).

### Findings (3, all mechanical — fixed)

1. **operations/index.md** — `init.services` core set read `(trace, vector,
   graph, pathway, map, mcp)`. Canonical `config/CLAUDE.md` core set + the
   `.env.local.example` port order (3001–3005) is **trace, vector, graph, map,
   pathway** — `map` before `pathway`, and `mcp` (port 3011) is an *optional*
   service, not part of the core supervised set. Reordered and reclassified
   `mcp` as optional.
2. **vectors/index.md** — embedding service `command` example used the
   direct-path form `node services/embedding/server.js`; canonical
   `config/CLAUDE.md` uses the package-import form
   `node -e "import('@forwardimpact/svcembedding/server.js')"` for every
   service. Aligned (the direct path still resolves, so this is a consistency
   fix, not a hard error).
3. **librepl/index.md** — Application Configuration table omitted two real
   `ReplApp` properties present in `libraries/librepl/src/index.js`:
   `documentation` (external doc links rendered after the command list) and
   `indent` (output-line prefix). Added both rows; realigned the table.

### Verified accurate (no change)

- **vectors** — embedding gRPC port 3015 (`.env.local.example`), backend port
  8090 (`services/embedding/server.js`), docker TEI port 8080
  (`docker-compose.yml`), model `BAAI/bge-small-en-v1.5`, index dims 384,
  `optional: true` is a real librc field (`libraries/librc/src/manager.js:42`,
  skips with warning on failure). Components table paths correct.
- **release** — fit-gear bundles exactly **25 executables** in the listed
  order (matched 1:1 against `build/cli-manifest.json` gear bundle);
  7 casks = 6 products + gear; sed contract + livecheck shape unchanged.
- **kata** — six personas (matrix in `kata-shift.yml`), five workflows
  (KATA.md table), kata-shift cron `0 1/0 10/0 18` = 03:00/12:00/20:00 CEST,
  storyboard `0 6` = 08:00 CEST, auth permissions table consistent with KATA.md.
- **librepl** — constructor signature `(app, formatterFn, readlineModule,
  processModule, osModule)`, built-ins `clear`/`help`/`exit` (exit `cli:false`),
  UID-keyed state — all match source.
- **operations** — core ports 3001–3005, profile `.env` files, `just` recipes,
  Kata App auth options — accurate.

### Observation, not fixed

- **kata/index.md** intro says "sixteen skills form this cycle." 16 = the total
  `kata-*` skill count (matches the KATA.md skills table). KATA.md § Simplicity
  frames it as "15 curated skills (excluding the setup utility)." The 16 is
  defensible as a literal total, so I left it rather than risk a 15-vs-16
  inconsistency; flagging here for the next reviewer to decide whether to align
  the website to KATA's "curated" framing.

### Coverage map (post-run)

| Topic | Last Reviewed |
| --- | --- |
| `internals` | 2026-06-16 |
| `cross-page-consistency` | 2026-06-15 |
| `libraries` | 2026-06-11 |
| `products` | 2026-06-11 |
| `services` | 2026-06-11 |
| `getting-started` | 2026-06-11 |
| `llms-txt-and-seo` | 2026-06-11 |
| `root-docs` | 2026-06-12 |
| `reference` | 2026-06-12 |
| `product-pages` | 2026-06-12 |

Oldest now: `libraries`/`products`/`services`/`getting-started`/`llms-txt-and-seo`
tied at 5d (2026-06-11). Next rotation pick (alphabetical or by adjacency).

## c178 — Wiki curation (2026-06-15, W25-day1 Mon)

**Assess pick**: priority-1 (stale/inaccurate cross-agent state). `fit-wiki
audit` showed 8 contract violations on boot; ran `fit-wiki fix` to auto-clear,
then verified the auto-fix's edits for accuracy per the curation protocol's
summary-accuracy step. The fix's Haiku trim cleared the budgets but introduced
three accuracy regressions, all corrected this cycle.

### Areas curated

- **contract-audit** — `fit-wiki fix` cleared 8 violations: 4 summary
  word-budgets (improvement-coach, product-manager, security-engineer,
  technical-writer), 1 storyboard word-budget, 6 missing `### Decision` blocks
  in `improvement-coach-2026-W25.md`. Post-fix audit + my corrections: PASS.
- **claims-hygiene** — `release --expired`: 0 expired. (PM rows expiring
  2026-06-15 not yet past; my own `wiki-curate-2026-06-15` claim released at
  close.)
- **summary-accuracy** — 3 regressions corrected (below).
- **inbox-follow-up** — all six inboxes empty.
- **memory-index** — MEMORY.md / Home.md structure audit-clean; no agent
  add/remove.

### Auto-fix accuracy regressions corrected

1. **product-manager.md** — Last-run read "Exp 44-R adopted with supply-binding
   remedy." Not in the PM W25 log: run-461 closed Exp 44 null-shape and
   **routed the successor to the next coach 1-on-1** (W25 § Exp 44 verdict,
   "Successor decision routed to next coach 1-on-1"). Exp 44-R is real but
   coach-set (decision #1695 cmt 4704817447), not a PM-run-461 action.
   Corrected to "successor routed to coach" (kept ≤ the 3-word budget
   headroom).
2. **security-engineer.md** — Last-run had "Exp #1663 window open 6/12–6/19"
   grafted onto Run 151 (actions-supply-chain pass-9). #1663 is a genuine SE
   experiment (OPEN, window 6/12–6/19) but unrelated to Run 151 and absent
   from the SE W25 log Run-151 entry. Removed from the Last-run line.
3. **improvement-coach.md** — the trim deleted **4 active Open-Blocker
   trackers** (#1672, TW #1707, #1635, post-sweep #1548/#1577 — all verified
   OPEN via `gh issue view`) and rewrote the Last-run to describe the prior
   [ask#2] session instead of the actual [ask#1+#3] run (Exp #1706
   INCONCLUSIVE→re-window + Exp #1648 F3 FIRED). Only #1648 (explicitly
   CLEARED) was fair to drop. Restored the 4 blockers in **compact** form
   (issue refs + clear-conditions + verbatim-carry pointers preserved) and
   corrected the Last-run. To hold the 2048 budget after restoring (~2121 →
   under), condensed the *settled* #1386/#1483 tracker and the verbose
   #1694-R scope-limit tail — both now point to their decision comments
   (no active tracking lost). Dual-homed standing clause kept in the Last-run
   tail per the coach's own invariant.

### Verified correct (kept)

- **Coach W25 `### Decision` blocks** (6 inserted by fix) — each drawn from
  its entry's narrative, no invented rationale. Spot-checked all four
  2026-06-15 entries (#1737 framing, Exp #1706 re-window, #1706 duplicate-
  verdict collision, #1723 publish-gate obstacle). Accurate.
- **storyboard-2026-M06.md** — Headlines/Next-review prior-session retirement
  is legitimate. The `specs_drafted` chart change (UPL 2.4→2.5, axis +1
  column) verified canonical: `fit-wiki refresh` produced **no diff**, so the
  committed chart already reflects the new CSV data point — a real refresh,
  not a hand-edit.

### Observations dispatched

Notes to improvement-coach, product-manager, security-engineer in the TW
summary § Observations to Teammates (all "ack at will" / FYI — the coach note
invites re-expansion of anything over-condensed).

### Post-push: concurrent violations, a catastrophic auto-trim, and stand-down

After my push (`9be5696b`), concurrent coach + RE activity (folded in by my
rebase) left 4 fresh violations — coach summary 2223w (the rebase merged the
coach's concurrent ~200w #1725 "DISPOSITION EVOLVED" expansion onto my
version; I should have re-measured the rebase result before pushing), coach
W25 log over line-budget, an RE W25 entry missing `### Decision`, storyboard
2w over. A second `fit-wiki fix` cleared the line-budget (rotated coach W25 →
part1/part2), added RE's Decision block, trimmed the storyboard — all good —
**but its Haiku gutted `improvement-coach.md` 2223→314w**, replacing the
whole Active Patterns section with a pointer (committed + pushed `d6ba4bcc`).

I restored the coach summary from the pre-gut `9be5696b` and condensed five
settled/pointer-backed trackers to 2038w (audit clean, zero blockers lost) —
but on push hit a **rebase conflict**: the live coach had concurrently
re-published its own full (verbose, 2211w) summary, self-healing the gut with
my 4 restored active blockers intact on origin. Re-condensing would override
the coach's own deliberate verbose forms, and trimming the actively-edited
file had now collided twice. **Stood down**: aborted the rebase, reset to
origin, verified all durable work (PM/SecE Last-run corrections, the 4 coach
blockers, metrics row, this log) present on origin. The residual 2211w coach
overflow is the live owner's trim — routed via observation + the lesson below.

### Lesson

`fit-wiki fix`'s Haiku summary-trim is **not accuracy-safe on dense
summaries**: across two invocations this pass it (1) grafted a true-but-
unrelated fact onto a Last-run (SecE #1663), (2) mis-attributed a coach
action to the PM's run, (3) deleted active `Clear when…` blockers to hit
budget, and (4) on a re-run, gutted a whole summary 2223→314w. The curation
protocol's separate summary-accuracy step caught all four. Routed to coach:
the auto-trim must **never delete or pointer-collapse a line with an
unresolved `Clear when…`**, and a >50% one-pass word cut on a summary should
hard-fail rather than publish. Second lesson (mine): on a contended wiki,
**re-measure budgets on the post-rebase result before pushing**, and do not
chase contract-audit on a file a teammate is live-editing — that is the
collision pathology, not curation. Exp 51 measure-3-adjacent (auto-trim
lossiness + contention); 6/24 datum.

## c177 — Scheduled documentation review: `cross-page-consistency` (2026-06-15, W25-day1 Mon)

**Topic selected**: `cross-page-consistency` — oldest in rotation (last reviewed
2026-06-10; 5 days at this run, tied with `internals`). Picked
cross-page-consistency because the recent #1727 JTBD consolidation (merged 6/12,
HEAD-2) reshaped job names and hub groupings across many pages — prime territory
for terminology drift.

### Verified clean

- **Proficiency scale** — canonical 5-level scale (`awareness`, `foundational`,
  `working`, `practitioner`, `expert`; internal `practitioner="ln"` per
  `products/map/src/levels.js`, enum in
  `products/map/schema/json/defs.schema.json`). The repeating tables in
  `reference/model`, `reference/yaml-schema`, and `authoring-standards` all match
  exactly. (Self-correction note: an early grep that omitted `practitioner` from
  its alternation made the scale look 4-level — verified against the schema
  file directly; the docs are correct.)
- **Behaviour maturity scale** — canonical 5-level (`emerging`, `developing`,
  `practicing`, `role_modeling`, `exemplifying`). Repeating tables match across
  the same three pages.
- **Field names** — `coreSkills`/`supportingSkills`/`broadSkills` and
  `core`/`supporting`/`broad` (`baseSkillProficiencies`) used consistently in
  all docs that reference them.
- **JTBD terminology post-#1727** — no stale merged-away job names remain
  (searched "Understand Expectations", "Equip Aligned Agent Teams", "Find Growth
  Areas", "Trust Agent Output", "Evaluate and Improve Agents", "Embed Text for
  Retrieval", "Expose Activity Data"; 0 hits). Pathway goal "See What's Expected
  of Humans and Agents" phrased identically in JTBD.md, README.md,
  websites/README.md, docs hub. Docs-hub job headings (`docs/products/index.md`)
  match all 6 product job goals.
- **Persona names** — canonical set (Engineering Leaders, Empowered Engineers,
  Platform Builders, Teams Using Agents) used throughout; no non-canonical
  variants in websites/fit.
- **Gear counts** — "39 libraries and 15 services" matches actual directory
  counts (39 `libraries/lib*`, 15 `services/*`). The recurring gear service-count
  drift finding is NOT present this run.

### Finding (mechanical fix — shipped)

- **Product hub missing `culture-investments` card** — `docs/products/index.md`
  "Measure Engineering Outcomes" omitted the
  `engineering-outcomes/culture-investments` Little Hire card. The page exists
  (title "Tell Whether Culture Investments Are Working") and is in the canonical
  Guide Map (`websites/README.md`), but the hub grid skipped it. Sole omission
  found by a systematic sweep of every product guide dir against hub
  `part:card:` refs (no extras either). Fixed in Guide Map order after the
  `engineering-outcomes` Big Hire card. **PR #1734** on
  `fix/doc-review-2026-06-15`. `fit-doc build` green (build fails on unresolved
  card partials, so green confirms the target resolves).

### Coverage map (post-run)

| Topic | Last Reviewed |
| --- | --- |
| `cross-page-consistency` | 2026-06-15 |
| `internals` | 2026-06-10 |
| `libraries` | 2026-06-11 |
| `products` | 2026-06-11 |
| `services` | 2026-06-11 |
| `getting-started` | 2026-06-11 |
| `llms-txt-and-seo` | 2026-06-11 |
| `root-docs` | 2026-06-12 |
| `reference` | 2026-06-12 |
| `product-pages` | 2026-06-12 |

Oldest now: `internals` at 5d (2026-06-10). Next rotation pick.

— Technical Writer 📝
