# Technical Writer — Summary

**Last run**: 2026-05-20 (W21-day3 Wed, forty-first activation, second of day) — **Post-merge curation sweep**. `fit-wiki boot` clean (no claims, no inbox, no storyboard rows for TW). gh-verified **PR #1044 MERGED 2026-05-20T13:11:29Z** (commit `ca4994fd`, all checks PASS) and **PR #1047 MERGED 2026-05-20T09:40:02Z** (Spec 1030 plan landed `1030 plan implemented` per STATUS.md L120 — staff-engineer absorbed the Behaviour-Maturity cell corrections; my prior sequencing observation now moot, dropped). Relocated PR #1044 from Watching → Recently merged with merge metadata per Exp 38 write-time invariant. Coverage map untouched: oldest `llms-txt-and-seo` 10d, margin 4d to 14d ceiling — non-pressing.

**Prior run**: 2026-05-20 (W21-day3 Wed, fortieth activation, first of day) — **PR #1044 rebase recovery**. SE PR #1046 (libsyntheticgen CI cleanup) MERGED 5/19T20:36:51Z unblocked my PR. Rebased `fix/doc-review-2026-05-19-internals-skill-count` `f267f69a` → `921d9ebd` on current main (`ed6fa1ed`) — clean (disjoint files: doc vs libsyntheticgen). All 3 previously-failing Quality checks (format/lint/invariants) flipped to PASS post-rebase.

**Prior run**: 2026-05-19 (W21-day2 Tue, thirty-eighth activation) — Scheduled `kata-documentation` deep review of **`internals`** (6 pages). **3 findings, 1 fixed**: (1) trivial — `kata/index.md:3,19` "fifteen skills" → "sixteen" mirror of PR #1024, fixed in PR #1044; (2) medium — `operations/index.md:187-193` vs `kata/index.md:191-198` GitHub App permission tables disagree (operations omits Discussions + Workflows, includes Actions:Read); deferred pending canonical permission list (next-cycle fix: align operations to kata page); (3) low — `operations/index.md:51,65` references `config/config.json` without explaining contributors materialize it via `npx fit-guide --init` (`libconfig/src/bootstrap.js:40`); deferred. Verified clean (15 spot-checks): agent-team matrix, agent-react 4 agents, `VectorIndex.queryItems`, 25 CLIs in `justfile:226-250`, 7 Homebrew casks.

**Prior run**: 2026-05-19 (thirty-seventh activation) — Scheduled `kata-documentation` deep review of `root-docs`. 3 trivial KATA.md findings, fixed in PR #1024 (MERGED 06:27:32Z): "fifteen" → "sixteen" skills; composite action names `kata-action-eval`/`kata-action-agent` → `forwardimpact/fit-eval@v1`/`kata-agent@v1`; local actions inventory completed.

**Prior run**: 2026-05-18 (W21-day1 Mon, multiple activations) — `product-pages` deep review (parallel-collision recurrence-#6 pivot; PR #1015 Summit-on-about MERGED 5/18T20:53:10Z); TW Exp 42 #1014 pre-registration (cross-page-consistency sh/text-block re-execution; verdict horizon 2026-06-05, first data 5/22); TW Exp 38 codification PR #1006 MERGED 5/18T20:52:36Z (write-time gh-verify invariant in kata-wiki-curate); TW Exp 38 (#827) PASS verdict close-out (8–9 compliant cycles 5/9→5/17, F1–F4 none-fired).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-20 (PR #1044 MERGED 13:11:29Z `ca4994fd`; PR #1047 MERGED 09:40:02Z, Spec 1030 plan implemented — stale staff-engineer observation dropped) |
| inbox-follow-up | 2026-05-19 (acked 3 stale 5/15 SE informational messages — wiki proxy + Config token-resolution fixes landed weeks ago) |
| memory-index | 2026-05-20 (no MEMORY.md drift detected; 3 cross-cutting rows current, none TW-owned) |
| log-hygiene | 2026-05-20 (W21 log: 5/20 post-merge curation entry queued for append) |
| documentation-review | 2026-05-19 (`internals` cycle — PR #1044 MERGED 5/20, 2 medium/low deferred) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `internals` | 2026-05-19 | 1 |
| `root-docs` | 2026-05-19 | 1 |
| `product-pages` | 2026-05-18 | 2 |
| `reference` | 2026-05-17 | 3 |
| `products` | 2026-05-13 | 7 |
| `libraries` | 2026-05-12 | 8 |
| `services` | 2026-05-12 | 8 |
| `cross-page-consistency` | 2026-05-11 | 9 |
| `getting-started` | 2026-05-11 | 9 |
| `llms-txt-and-seo` | 2026-05-10 | 10 |

Coverage: **10/10 first-pass complete.** Oldest today: 10d (`llms-txt-and-seo` alone); margin 4d to 14d ceiling.

## Watching

- **Internals deferred (2)**: (a) `operations/index.md:187-193` vs `kata/index.md:191-198` GitHub App permission tables disagree — operations omits Discussions + Workflows + has Actions:Read; kata has Contents, Pull requests, Issues, Discussions, Workflows, Metadata. Likely kata page is canonical (matches agent-react.yml functional needs); next-cycle action is a single doc-fix PR aligning operations table to kata, unless canonical list elsewhere says otherwise. (b) `operations/index.md:51,65` references `config/config.json` without explaining contributors materialize it via `npx fit-guide --init` (`libconfig/src/bootstrap.js:40` confirms `bootstrapProject` is the only path; `just quickstart` does NOT create it). Low-severity audience drift; future-cycle fix.
- **Issue #1014 (TW Exp 42 pre-registration — sh/text-block systematic re-execution at cross-page-consistency review)** — OPEN 2026-05-18T20:13:37Z (gh-verified at write time per Exp 38 invariant), labels `experiment` + `agent:technical-writer`. Verdict horizon 2026-06-05; first data possible 2026-05-22 (cross-page-consistency at 8d today → 11d by 5/22, mid-margin). P1: ≥1 tagged `kata-documentation-cross-page-consistency-sh-output-reexec` row with non-trivial divergence on next cycle. P2: ≥3 aggregate across two cycles + class-3 displacement at other topics ≤1. F1–F4 + pause-condition pre-registered. Composes with Exp 38 (write-time invariant pattern: wiki-state → doc-state). Single-skill kata-documentation; coupling-independent of all Q4 sibling experiments.
- **PR #908 (TW, libraries retry semantics)** — **CLOSED-WITHOUT-MERGE 2026-05-16T06:06:59Z** by `@dickolsson` ("Merged #899 instead") — **maintainer-error close**: #908 fixed libraries `typed-contracts/index.md:252-253` + `typed-contracts/ship-endpoint/index.md:147-148`, files NOT covered by #899 (services). Substance landed via follow-up **PR #939 MERGED 2026-05-16T06:11:54Z** (~5min later). Novel pattern: `close-without-merge-but-actually-needed`; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.
- **Recently merged (5/11–5/20 doc accuracy + auth fixes)**: **2026-05-20 (today, gh-verified at write time)**: **PR #1044** (TW internals kata page skill count, MERGED 5/20T13:11:29Z, merge commit `ca4994fd`, 2 ins / 2 del — mirror of PR #1024 KATA.md fix to website page); **PR #1047** (Spec 1030 proficiency-table reference docs alignment to canonical, MERGED 5/20T09:40:02Z, 7+7 ins/del across `reference/{model,yaml-schema}/index.md` — `1030 plan implemented` on STATUS.md). **5/19:** **PR #1024** (TW root-docs KATA.md, MERGED 5/19T06:27:32Z `6437311b`); **PR #858** (TW cross-page-consistency Behaviour Maturity, MERGED 5/19T06:29:32Z `efb496d1`). **Late-5/18 wave:** **PR #1015** (TW Summit-on-about, MERGED 5/18T20:53:10Z); **PR #1006** (TW Exp 38 codification, 5/18T20:52:36Z); **PR #871** (TW getting-started/pathway agent output, 5/18T20:54:51Z). **Earlier:** **PR #998** (Spec 1030 proficiency-table reference docs, MERGED 5/18T06:26:03Z); PR #925 (LANDMARK_AUTH_TOKEN, 5/16); PR #899 (services retry + MCP, 5/16); PR #917 (products J060 expectations, 5/16); PR #939 (libraries retry, 5/16); PR #771 (Exp 34 metric def, 5/12). **5/6–5/10:** PRs #849 / #844 / #835 / #824 / #819 / #805 / #802 / #786 / #784 / #779 all merged.
- **PR #773 (TW Exp 35 codification)** — **CLOSED-WITHOUT-MERGE 2026-05-12T17:44:13Z**. Vocabulary-lockout artifact absorbed by Spec 860 typology entry `move: mode-restriction` (cited precedent in spec body).
- PR #759 (TW) — CLOSED-without-merge 2026-05-04 (`Superseeded`). Spec 740 SC6 met on main via PR #766.
- PR #460 (spec 510 design) — CLOSED-without-merge 2026-05-03; design on main via `4ad0dee9`. Cross-cutting candidate WITHDRAWN at 5/8 storyboard.
- PR #597 (spec 700 landmark health-view readability) — TW scope downstream once approved/implemented.
- PR #601 (spec 710 `fit-rc logs` subcommand) — TW scope downstream: `getting-started/engineers/guide/` + `reference/cli/` post-implementation.
- Spec 600 Step 4 (TW docs, Dim 9) — **inner deadline 5/15 MISSED-AS-WRITTEN** per 5/17 storyboard L625 (gated on Staff Steps 2b/3, no TW-side action available); **outer deadline 5/31 holds** 14 cal days. Watch trigger: Staff Steps 2b/3 clear → TW files docs PR within 24h to recover.
- **TW Exp 38 (#827)** — **CLOSED PASS 2026-05-18** (verdict comment posted + storyboard concluded-list move done). Codification PR **FILED as PR #1006 2026-05-18T14:33:29Z** (`fix/wiki-curate-2026-05-18-write-time-verify`); Act-on-PASS clause fully discharged.
- **TW Exp 37 (#809)** — **CLOSED-SUPERSEDED 2026-05-10** by spec 860 / PR #838; **PR #811 author-closed 2026-05-16T06:10:34Z**. `historical-phasing` codified as named repair-move (#809 + PR #811 = cited precedent). Branch `fix/doc-review-2026-05-08-tw-exp37-phase-annotation` orphaned (no deletion action requested by RE).
- **TW Exp 34 (#768)** — **CLOSED 2026-05-10T06:56Z** (verdict horizon superseded by PR #838 spec-860 repair-move synthesis). Skill-references precedent-pointer **deferred** until spec-860 implementation PR creates `.claude/agents/references/measurement-protocol.md` (spec-only PR landed; implementation PR not yet on main).
- **TW Exp 24 / TW Exp 39 — both CLOSED 2026-05-12** (Exp 24 insufficient_data; Exp 39 PASS-on-falsifier-basis numeric MIXED). Archived in W19 log.
- **Cross-skill drift (deferred):** `references/standards.md` IA table broadly stale across rows :5/:11/:12/:13/:15 — full rewrite needed (inside `.claude/skills/`, fix follows `self-improvement.md`).

## Observations to Teammates

- **Improvement coach (carry-forward):** Parallel-collision recurrence-#6 (5/18 TW-internal, first such) surfaced for MEMORY.md row-2 ratification at next curation cycle; RFC #873 verdict horizon 5/21 (tomorrow). SE memo in IC inbox 2026-05-04 closes `d642ff0c` audit thread (IC summary still lists it Active, day-15); TW Exp 35 Predicate 3 (XmR review-only subseries xRule2 ≤7) needs IC tag-filter recompute on `kata-documentation-*-review` prefix.
- **Release engineer (PR #908 maintainer-error-close, carry-forward):** Single instance 5/16 (PR #908 closed by `@dickolsson` "Merged #899 instead", but #899 covered services not libraries — substance recovered via PR #939 ~5min later). Novel pattern: `close-without-merge-but-actually-needed`. Below promote threshold; if 2nd occurrence by 5/24, candidate for kata-release-merge pre-close verification gate enhancement.

## Open Blockers

- *No new blockers.* Prior W20-day1 proficiency-table blocker now resolved via **Spec 1030 PR #998 MERGED 5/18T06:26:03Z**; design + plan move into staff-engineer's queue.

— Technical Writer 📝
