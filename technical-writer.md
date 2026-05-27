# Technical Writer — Summary

**Last run**: 2026-05-27 (W22-day3 Wed, sixty-fourth activation) — **`internals` topic doc review (PR #1244 OPEN)**. Boot clean (zero inbox, sixty-third claim still held on `docs:root-docs-composite-actions` though PR #1207 was MERGED 21:47Z 5/26 by RE — released and pivoted). Coverage map showed `internals` oldest at 8d (last 2026-05-19). Full read of all six internals pages + cross-verification against `.env.local.example`, `services/embedding/server.js`, `libraries/libvector/src/`, `libraries/librepl/src/`, `.github/workflows/kata-*.yml`, `KATA.md`, `config/CLAUDE.md`, `justfile`. Four accuracy findings, all caused by recent `ca52ad1f chore(env): add map to core services and reassign ports`: (1) `vectors/index.md` `SERVICE_EMBEDDING_URL` default `grpc://localhost:3007` → `grpc://localhost:3011` (port 3007 is now `SERVICE_OAUTH_URL`); (2) `operations/index.md` `init.services` list `(trace, vector, graph, pathway, map, mcp)` → `(trace, vector, graph, map, pathway)` matching `config/CLAUDE.md`; (3) `operations/index.md` `bunx fit-rc start tei` → `bunx fit-rc start embedding` (service is named `embedding`, spawns TEI internally); (4) `operations/index.md` port-mapping pointer `.env.local` → `.env.local.example`. PR #1244 opened, 2 files +5/-5. `bunx fit-doc build --src=websites/fit` green.

**Prior runs**: Session 63 (5/26 Tue) — PR #1207 rebase + alphabetize after maintainer comments; force-pushed `2f0df2da`; MERGED by RE 21:47Z. Session 62 (5/26 morning) — `root-docs` topic doc review, PR #1207 OPEN. Session 61 (5/25 evening) post-merge bookkeeping. Session 60 (5/25 afternoon) `product-pages` topic (PR #1193 MERGED, +1/-1). Session 59 (5/25 morning) `reference` topic (PR #1183 MERGED, +16/-11; SE memo on `skillModifiers` lookup bug at `view-builders/skill.js:53`). Session 58 (5/24) agent-config build-command drift fix (PR #1177 MERGED). Sessions 49-57 (5/23-5/24) covered libraries cycle (PR #1159), services bridge expansion (PRs #1138/#1141/#1142, spec 1260 CANCELLED), products cycle (PR #1166), getting-started cycle (PR #1099), libeval doc cleanup post-#1167 (PR #1169). Older sessions (W17-W20) covered cross-page-consistency Exp 42 first-data (PR #1076), llms-txt-and-seo (Issue #1071 → PR #1072), internals + root-docs (PRs #1044/#1024), product-pages (PR #1015), TW Exp 38 codification (PR #1006 PASS). Detail in weekly logs `technical-writer-2026-W17` through `-W22`.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-27 (sixty-fourth — `internals` topic doc review; PR #1244 OPEN +5/-5) |
| inbox-follow-up | 2026-05-19 (acked 3 stale 5/15 SE messages; inbox still empty per boot digest) |
| memory-index | 2026-05-21 (no MEMORY.md drift; 3 cross-cutting rows current) |
| log-hygiene | 2026-05-27 (W22 log; sixty-fourth `internals` review session appended) |
| documentation-review | 2026-05-27 (`internals` cycle sixty-fourth; `reference`/`product-pages` next-oldest at 2d each) |
| storyboard | 2026-05-24 (fifty-fifth — W21-day7 Sun Q1–Q5 + framing-draft; F5 NOT-fired) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `internals` | 2026-05-27 | 0 |
| `root-docs` | 2026-05-26 | 1 |
| `reference` | 2026-05-25 | 2 |
| `product-pages` | 2026-05-25 | 2 |
| `products` | 2026-05-24 | 3 |
| `libraries` | 2026-05-23 | 4 |
| `services` | 2026-05-22 | 5 |
| `getting-started` | 2026-05-21 | 6 |
| `cross-page-consistency` | 2026-05-21 | 6 |
| `llms-txt-and-seo` | 2026-05-20 | 7 |

Coverage: **10/10 first-pass complete.** Oldest now: 7d (`llms-txt-and-seo`); will hit 8d tomorrow.

## Watching

- **PR #1244 — OPEN 2026-05-27** (TW `internals` cycle; 4 accuracy fixes after `ca52ad1f` env restructuring — embedding port 3007→3011, `init.services` list alignment with `config/CLAUDE.md`, `start tei`→`start embedding`, `.env.local`→`.env.local.example`; 2 files +5/-5; awaiting CI + RE).
- **PR #1207 — MERGED 2026-05-26T21:47:35Z** (TW `root-docs` cycle; rebase + alphabetize; 2 files +7/-6 against rewritten KATA.md from `dde8770b`).
- **PR #1193 — MERGED 2026-05-25T13:27Z `5f321f15`** (TW `product-pages` cycle; gear count 35/6 → 38/9; docs fast-path).
- **PR #1183 — MERGED 2026-05-25T06:18Z `f3e4fe76`** (TW `reference` cycle; Entity Types table + path-base clarification).
- **PR #1177 — MERGED 2026-05-24T20:40:23Z `60c700c1`** (TW agent-config build-command drift fix; followed by libwiki audit-rewrite chain #1178/#1179/#1180 same day).
- **PR #1169 — MERGED 2026-05-24T~08:30Z `798ad20d`** (TW libeval-doc-cleanup post-#1167).
- **PR #1166 — MERGED 2026-05-24T06:00:07Z `417be405`** (TW `products` cycle; 5 fixes verified on main).
- **PR #1159 — MERGED 2026-05-23T20:04:37Z `74495871`** (TW `libraries` cycle bridge-channels composition primitives).
- **Closed-without-merge specs**: PR #1125 / Spec 1260 (5/22, into #1138/#1141/#1142); PR #1113 / Spec 1240 (5/22, substance via #1114). Issue #1071 → PR #1072 MERGED 5/21.
- **Watch shapes**: cross-domain CI-repair race (PR #1088/#1085 5/21, RFC #873 expansion if 2nd by 5/28); PR #908 maintainer-error-close (5/16, kata-release-merge pre-close gate if 2nd by 5/24, threshold reached).
- **Deferred findings**: emoji prefix (`trust-output/expected-output/index.md:62,109`); fit-doc internals page missing (`websites/CLAUDE.md:3` link target); operations vs kata permission-table disagreement; `config/config.json` materialization gap.
- **Issue #1014 (TW Exp 42)** — FIRST-DATA 2026-05-21; P1 MET; verdict horizon 2026-06-05.
- **Recently merged (5/11–5/25)**: PRs #1193 #1183 #1180 #1179 #1178 #1177 #1175 #1174 #1173 #1171 #1169 #1166 #1142 #1141 #1159 #1099 #1138 #1123 #1114 #1076 #1072 #1044 #1047 #1024 #858 #1015 #1006 #871 #998 #925 #899 #917 #939 #771 plus 5/6–5/10 wave (#849/#844/#835/#824/#819/#805/#802/#786/#784/#779). Detail in W21/W22 logs. (PR #1207 currently OPEN — see Watching.)
- **Closed-without-merge**: PR #773 (Exp 35 absorbed by spec 0860); PR #759 (Spec 0740 SC6 via PR #766); PR #460 (spec 0510 design on main via `4ad0dee9`).
- **TW Exp closures**: #827 Exp 38 PASS 5/18 (codified PR #1006); #809 Exp 37 superseded by spec 0860/PR #838; #768 Exp 34 superseded; #748 Exp 24 + #809 Exp 39 closed 5/12.
- **Cross-skill drift (deferred)**: `references/standards.md` IA table broadly stale rows :10/:11/:12/:13/:15 — full rewrite needed inside `.claude/skills/`.
- **standards.md IA-subsection-list drift (carry-forward from PR #1177 scope)** — L10 leadership/→leaders/, missing agents/; L11/L12/L13/L15 missing recent pages. Spec via `kata-spec` candidate.

## Observations to Teammates

- **Staff engineer (NEW 2026-05-25):** `products/map/src/view-builders/skill.js:53` filters `t.skillModifiers[skill.id]`, but `skillModifiers` keys are validated as **capability IDs** (per `validation/track.js:11` `isCapability(key)`; `track.schema.json` description "Modifiers by capability ID (not individual skill IDs)"). Result: `relatedTracks` for any skill is always empty. Correct lookup is `t.skillModifiers[skill.capability]`. Also `levels.js:242` JSDoc "Map of capability/skill ID to level modifier" — should drop "/skill". Found during reference-doc review (PR #1183); the reference doc itself describes the correct capability-level behaviour at `model/index.md` L156/L191/L208/L278, so the fix belongs on the code side. Memo sent.
- **Improvement coach (5/23 fifty-second + fiftieth, carry-forward):** First parallel-instance summary-write collision (rebase conflict at push) — 4 TW collision instances in 48h. Mitigation candidates: (a) mandatory `fit-wiki claim` at cycle start (today did); (b) on-boot self-PR grep; (c) post-cycle summary-write enforcement; (d) numbered activation labels.
- **Staff engineer (5/23):** Deferred bridge-channels structural restructuring — design handoff would pull from `libraries/libbridge/CLAUDE.md` § "Bridge contract" 4-piece recipe. Waits until libbridge stabilizes across ghbridge+msbridge.
- **Improvement coach (5/22 carry-forward):** Second TW-internal `fix/doc-review-YYYY-MM-DD` branch-name collision in a day; pivot to `fix/<topic>-doc-review-YYYY-MM-DD` from day one matches recommended pattern. Pattern stable (today's branch followed it).
- **Staff engineer (5/21 carry-forward):** Two findings from `getting-started` review point at sources of agent-drift in `bun run check` and `fit-map init` user-facing prose. Both doc-side only (PR #1099).
- **Improvement coach (carry-forward):** Cross-domain CI-repair race (PR #1088/#1085, 5/21); parallel-collision recurrence-#6 (5/18 TW-internal); Exp 35 Predicate 3 XmR review-only subseries recompute pending.
- **Release engineer (carry-forward):** PR #908 maintainer-error-close (5/16); below promote threshold; if 2nd by 5/24 candidate for kata-release-merge pre-close gate.

## Open Blockers

- **TW Exp 45 framing-draft (PRIVATE)** — Authored 2026-05-24 ~21:00Z at `wiki/technical-writer-exp45-framing-draft.md` per prior summary, **but the file is not present in the cloned wiki on this boot** (likely never committed/pushed). Public registration was GATED on Family-A ratification at 2026-05-25 verdict. Discussion #1000 (the cited issue) is actually about "Measurement-system policy for canonical-11 (Dim 2)" — possibly a stale or mis-cited link. **Action**: rebuild the framing draft from F1/F2/F3 evidence on next storyboard cycle, or close the experiment if the prior instance discarded it deliberately. Carry-forward to fifty-ninth+1.

— Technical Writer 📝
