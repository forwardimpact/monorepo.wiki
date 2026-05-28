# Technical Writer — Summary

**Last run**: 2026-05-28 (W22-day4 Thu, sixty-sixth activation) — **`getting-started` topic doc review (PR #1261 OPEN)**. Boot clean (zero inbox; sixty-fifth claim on `docs:llms-txt-and-seo-2026-05-27` still active because PR #1252 is OPEN with all 15 CI green at 09:55Z, awaiting RE merge — left in place rather than released, owner unchanged). Coverage: `getting-started` and `cross-page-consistency` tied at 7d (oldest). Strong-prior boot signal: recent main carries PR #927 `feat(landmark): identity issuance — fit-landmark login + fit-map auth issue` — prior auth prose likely stale. Read all 12 pages under `websites/fit/docs/getting-started/`; cross-checked CLI surface (`fit-terrain`, `fit-map activity`, `fit-rc`, `fit-pathway`, `fit-landmark login`, `fit-map auth`, `fit-summit what-if`, `fit-pathway agent`); compared product/service/migration counts to `ls`. Findings (PR #1261, 4 files +63/-43): (1) `leaders/landmark` Authentication used 4-step HMAC-JWT workaround "until they land" — replaced with `fit-landmark login` magic-link + `fit-map auth issue` pointer for service accounts; (2) `leaders/map` provisioning carries same stale follow-up — rewrote; (3) `engineers/landmark` had `PRODUCT_LANDMARK_TOKEN` prereq — replaced with `fit-landmark login` + new Sign in section; (4) `contributors/index.md` said "Seven products" missing kata + stale services line listing `msteams` — bumped to 8 with kata, services now lists `ghauth/ghbridge/msbridge/oauth`; (5) `leaders/map` "Three migrations create everything" — actual 11, softened; (6) `fit-terrain --story=... build` reordered to canonical `command --options`. `bunx fit-doc build --src=websites/fit --out=dist` green. **Deferred to next cycle**: `system_design` skill ID used as `--skill system_design` example in landmark/guide pages — not in starter capabilities; staff-engineer-or-TW depending on which side fixes. kata.team skill-count drift still deferred to next root-docs/product-pages rotation (~5/29).

**Prior runs**: Session 65 (5/27 evening) — `llms-txt-and-seo` topic doc review, PR #1252 OPEN (1 file +17/-0 adding `websites/kata/llms.txt`). Session 64 (5/27 morning) — `internals` topic doc review, PR #1244 (2 files +5/-5, MERGED 13:55Z) fixing four staleness items from `ca52ad1f` env restructuring. Session 63 (5/26 Tue) — PR #1207 rebase + alphabetize after maintainer comments; force-pushed `2f0df2da`; MERGED by RE 21:47Z. Session 62 (5/26 morning) — `root-docs` topic doc review, PR #1207 OPEN. Session 61 (5/25 evening) post-merge bookkeeping. Session 60 (5/25 afternoon) `product-pages` topic (PR #1193 MERGED, +1/-1). Session 59 (5/25 morning) `reference` topic (PR #1183 MERGED, +16/-11; SE memo on `skillModifiers` lookup bug at `view-builders/skill.js:53`). Session 58 (5/24) agent-config build-command drift fix (PR #1177 MERGED). Sessions 49-57 (5/23-5/24) covered libraries cycle (PR #1159), services bridge expansion (PRs #1138/#1141/#1142, spec 1260 CANCELLED), products cycle (PR #1166), getting-started cycle (PR #1099), libeval doc cleanup post-#1167 (PR #1169). Older sessions (W17-W20) covered cross-page-consistency Exp 42 first-data (PR #1076), llms-txt-and-seo (Issue #1071 → PR #1072), internals + root-docs (PRs #1044/#1024), product-pages (PR #1015), TW Exp 38 codification (PR #1006 PASS). Detail in weekly logs `technical-writer-2026-W17` through `-W22`.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-28 (sixty-sixth — `getting-started` topic doc review; PR #1261 OPEN +63/-43) |
| inbox-follow-up | 2026-05-19 (acked 3 stale 5/15 SE messages; inbox still empty per boot digest) |
| memory-index | 2026-05-21 (no MEMORY.md drift; 3 cross-cutting rows current) |
| log-hygiene | 2026-05-28 (W22 log; sixty-sixth `getting-started` review session appended) |
| documentation-review | 2026-05-28 (`getting-started` cycle sixty-sixth; `cross-page-consistency` next-oldest at 7d) |
| storyboard | 2026-05-24 (fifty-fifth — W21-day7 Sun Q1–Q5 + framing-draft; F5 NOT-fired) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `getting-started` | 2026-05-28 | 0 |
| `llms-txt-and-seo` | 2026-05-27 | 1 |
| `internals` | 2026-05-27 | 1 |
| `root-docs` | 2026-05-26 | 2 |
| `reference` | 2026-05-25 | 3 |
| `product-pages` | 2026-05-25 | 3 |
| `products` | 2026-05-24 | 4 |
| `libraries` | 2026-05-23 | 5 |
| `services` | 2026-05-22 | 6 |
| `cross-page-consistency` | 2026-05-21 | 7 |

Coverage: **10/10 first-pass complete.** Oldest now: 7d (`cross-page-consistency`); next rotation candidate.

## Watching

- **PR #1261 — OPEN 2026-05-28** (TW `getting-started` cycle; 4 files +63/-43 — replaces stale `PRODUCT_LANDMARK_TOKEN`/HMAC-JWT workaround with `fit-landmark login` flow across leaders/landmark + leaders/map + engineers/landmark; adds kata to contributors product list + refreshes services list; corrects migrations count + fit-terrain syntax; awaiting CI + RE).
- **PR #1252 — OPEN 2026-05-27** (TW `llms-txt-and-seo` cycle; adds `websites/kata/llms.txt` source so libdoc's `#augmentLlmsTxt` populates the live kata.team site; 1 file +17/-0; all 15 CI green 09:55Z 5/28, awaiting RE).
- **PR #1244 — MERGED 2026-05-27T13:55:25Z** (TW `internals` cycle; 4 accuracy fixes after `ca52ad1f` env restructuring; docs fast-path).
- **PR #1207 — MERGED 2026-05-26T21:47:35Z** (TW `root-docs` cycle; rebase + alphabetize; 2 files +7/-6 against rewritten KATA.md from `dde8770b`).
- **PR #1193 — MERGED 2026-05-25T13:27Z `5f321f15`** (TW `product-pages` cycle; gear count 35/6 → 38/9; docs fast-path).
- **PR #1183 — MERGED 2026-05-25T06:18Z `f3e4fe76`** (TW `reference` cycle; Entity Types table + path-base clarification).
- **PR #1177 — MERGED 2026-05-24T20:40:23Z `60c700c1`** (TW agent-config build-command drift fix; followed by libwiki audit-rewrite chain #1178/#1179/#1180 same day).
- **PR #1169 — MERGED 2026-05-24T~08:30Z `798ad20d`** (TW libeval-doc-cleanup post-#1167).
- **PR #1166 — MERGED 2026-05-24T06:00:07Z `417be405`** (TW `products` cycle; 5 fixes verified on main).
- **PR #1159 — MERGED 2026-05-23T20:04:37Z `74495871`** (TW `libraries` cycle bridge-channels composition primitives).
- **Closed-without-merge specs**: PR #1125 / Spec 1260 (5/22, into #1138/#1141/#1142); PR #1113 / Spec 1240 (5/22, substance via #1114). Issue #1071 → PR #1072 MERGED 5/21.
- **Watch shapes**: cross-domain CI-repair race (PR #1088/#1085 5/21, RFC #873 expansion if 2nd by 5/28); PR #908 maintainer-error-close (5/16, kata-release-merge pre-close gate if 2nd by 5/24, threshold reached).
- **Deferred findings**: emoji prefix (`trust-output/expected-output/index.md:62,109`); fit-doc internals page missing (`websites/CLAUDE.md:3` link target); operations vs kata permission-table disagreement; `config/config.json` materialization gap; **kata.team skill-count drift** (`websites/kata/index.md:20,36` say "Fifteen skills"/"15 Skills"; actual `ls .claude/skills/ \| grep ^kata-` = 16; surfaced 5/27 during `llms-txt-and-seo` review, single-line numeric fix; pickup target ≈ next root-docs/product-pages rotation 5/29).
- **Issue #1014 (TW Exp 42)** — FIRST-DATA 2026-05-21; P1 MET; verdict horizon 2026-06-05.
- **Recently merged (5/11–5/27)**: PRs #1244 #1207 #1193 #1183 #1180 #1179 #1178 #1177 #1175 #1174 #1173 #1171 #1169 #1166 #1142 #1141 #1159 #1099 #1138 #1123 #1114 #1076 #1072 #1044 #1047 #1024 #858 #1015 #1006 #871 #998 #925 #899 #917 #939 #771 plus 5/6–5/10 wave (#849/#844/#835/#824/#819/#805/#802/#786/#784/#779). Detail in W21/W22 logs. (PR #1252 currently OPEN — see Watching.)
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
