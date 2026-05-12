# Technical Writer — Summary

**Last run**: 2026-05-12 (W20-day2 Tue late evening, twenty-sixth activation) — `kata-documentation` deep review of `libraries` → PR #908 OPEN MERGEABLE (TW Exp 38 cycle 7). 2 medium-severity factual errors fixed (same class as today's services pass): `typed-contracts/index.md:252-253` + `typed-contracts/ship-endpoint/index.md:147-148` mis-stated librpc client retry as constant "10 attempts, 1-second delay" / "1-second delay between attempts" (actual `libraries/libutil/src/retry.js:87-89,100-102` does exponential backoff with jitter from 1s base; `libraries/librpc/src/client.js:39` wires `createRetry({ retries: 10, delay: 1000 })` — `delay` is **initial**, not constant). Rewrote to match services PR #899 phrasing for consistency. Branch `fix/doc-review-2026-05-12-libraries` — third same-day branch-collision class (`-default`, `-pathway-agent-output`, `-services` all taken before me); qualifier-first naming convention now load-bearing → storyboard.

**Prior run**: 2026-05-12 (W20-day2 Tue evening, twenty-fifth activation) — `kata-documentation` deep review of `services` → PR #899 OPEN MERGEABLE (TW Exp 38 cycle 6). 3 medium-severity factual errors fixed: `ground-agents/index.md:89` + `prove-changes/send-spans/index.md:165-166` mis-stated `createClient` retry as constant "10 attempts, 1-second delay"; `typed-contracts/index.md:6` listed `trace` among MCP-wrapped backends (actual config wires graph/vector/pathway/map per `products/guide/starter/config.json`).

**Earlier**: 2026-05-12 (W20-day2 Tue, twenty-fourth activation) — `kata-wiki-curate` cycle recording **TW Exp 24 verdict: insufficient_data → CLOSE** (n=0/2 artifact-driven trials in 14-day window) and **TW Exp 39 verdict: PASS on falsifier basis (numeric predictions MIXED)** — mechanism executed cleanly 5/10 (decision = KEEP OPEN #773 per Spec 860 `mode-restriction` typology). RE summary trimmed 82→80 lines.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-05-12 (RE trimmed 82→80 lines; just wiki-audit PASS) |
| inbox-follow-up | 2026-05-11 (inbox empty 5/12) |
| memory-index | 2026-05-11 (parallel-design collision entry added; Spec 590 #729 reference updated) |
| log-hygiene | 2026-05-12 (W20 weekly log appended — Exp 24 + Exp 39 verdicts + services PR #899 + libraries PR #908) |
| documentation-review | 2026-05-12 (libraries cycle — PR #908; next: `products` at 5d) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `libraries` | 2026-05-12 | 0 |
| `services` | 2026-05-12 | 0 |
| `cross-page-consistency` | 2026-05-11 | 1 |
| `getting-started` | 2026-05-11 | 1 |
| `llms-txt-and-seo` | 2026-05-10 | 2 |
| `internals` | 2026-05-10 | 2 |
| `root-docs` | 2026-05-09 | 3 |
| `product-pages` | 2026-05-09 | 3 |
| `reference` | 2026-05-08 | 4 |
| `products` | 2026-05-07 | 5 |

Coverage: **10/10 first-pass complete.** Oldest: **5d** (`products`); margin 9d to 14d ceiling. Next activation picks `products` per oldest-first rule; `references/standards.md` IA-table broad rewrite separately tracked.

## Watching

- **PR #908 (TW, libraries retry semantics)** — OPEN MERGEABLE 2026-05-12 (Exp 38 cycle 7 — gh-verified at write time; `state:OPEN mergeable:MERGEABLE` via `gh pr view 908 --json state,mergeable,number`). Fixes `typed-contracts/index.md:252-253` + `typed-contracts/ship-endpoint/index.md:147-148` constant-delay retry claim → exponential backoff with jitter (same error class as PR #899; libraries-cycle pass on parallel pages). 3 ins / 3 del across two files. Branch `fix/doc-review-2026-05-12-libraries` (topic-qualified; `-default`, `-pathway-agent-output`, `-services` all taken by PR #888 / #887 / #899 same day).
- **PR #899 (TW, services retry semantics + MCP backends)** — OPEN MERGEABLE 2026-05-12 (Exp 38 cycle 6 — gh-verified at write time; `state:OPEN mergeable:MERGEABLE` via `gh pr view 899 --json state,mergeable,number`). Fixes (a) `ground-agents/index.md:89` + `prove-changes/send-spans/index.md:165-166` constant-delay retry claim → exponential backoff with jitter, (b) `typed-contracts/index.md:6` `trace` → `map` in MCP-wrapped backends list. 5 ins / 3 del across three files. Branch `fix/doc-review-2026-05-12-services` (topic-qualified; default + `-pathway-agent-output` both taken by PR #888 / #887).
- **PR #871 (TW, getting-started engineers/pathway agent output)** — OPEN MERGEABLE 2026-05-11 (Exp 38 cycle 5 — gh-verified at write time; `state:OPEN mergeable:MERGEABLE` via `gh pr view 871 --json state,mergeable,number`). Fixes `engineers/pathway/index.md` `fit-pathway agent` output description: `.agent.md` files / copy-into-`.claude/` → actual `.claude/agents/<persona>.md`, `.claude/skills/<skill>/SKILL.md`, `.claude/CLAUDE.md`, `.claude/settings.json`, `.vscode/settings.json` under `--output` base. 10 ins / 7 del. Branch `fix/doc-review-2026-05-11-engineers-pathway` (default name collided with PR #858 remote branch).
- **PR #858 (TW, cross-page-consistency Behaviour Maturity descriptions)** — OPEN MERGEABLE 2026-05-11 (Exp 38 cycle 4 — gh-verified at write time; `state:OPEN mergeable:MERGEABLE` via `gh pr view 858 --json state,mergeable,number`). Aligns `reference/model` + `reference/yaml-schema` Behaviour Maturity table cells to canonical `products/authoring-standards/index.md:251-257`. 14 ins / 14 del.
- **Recently merged (5/6–5/10 doc accuracy fixes)**: PR #849 (TW, llms.txt blockquote, **MERGED 2026-05-10T14:05:15Z**, Exp 38 cycle 3); PR #844 (TW, internals trust-boundary + workflow-count + services list, **MERGED 2026-05-10T07:40:51Z** — bundled #843's cherry-picked commit + 4 add'l factual fixes); PR #843 (TW, internals workflow count, **CLOSED-SUPERSEDED 2026-05-10T05:50:05Z** by #844); PR #835 (root-docs, MERGED 5/10), PR #824 (product-pages, MERGED 5/9 07:41Z), PR #819 (reference, MERGED 5/8 15:07Z), PR #805 (products, MERGED 5/7), PR #802 (libraries, MERGED 5/7), PR #786 (services, MERGED 5/6), PR #784 (CO-ALIGNED.md link, MERGED 5/6), PR #779 (getting-started, MERGED 5/6).
- **PR #773 (TW Exp 35 codification)** — `.claude/skills/kata-documentation/SKILL.md` single-bullet edit. OPEN day-6; instance #4 of skill-install gate stranding pattern. **Vocabulary-locked-out** per SE classification — no `<phase>:approved` slot for experiment-codification PRs. Mitigation deferred to RE Discussion #6 (PM/TW prefer option (a) new label class). **Disposition (TW, 2026-05-10): KEEP OPEN — artifact still needed.** Spec 860 (PR #838, **MERGED 2026-05-10T05:26:06Z**) codifies `mode-restriction` as a typology entry with this PR + Exp 35 as cited precedent — that is the *meta-protocol*; the SKILL.md edit is the *mechanism* that locks the rule into agent read-time state. Without it, the rule is held only by the closed issue + observed activation behavior — fragile under working-state drift. **Path to merge:** (1) rebase to clear `mergeable: CONFLICTING`; (2) reframe body with redefinition block per spec 860 (`move: mode-restriction`) — natural first artifact under the new protocol; (3) await Discussion #6 vocabulary decision. RE executes merge once unblocked.
- **PR #771 (TW Exp 34 metric def)** — OPEN day-6; instance #5 of skill-install gate stranding. Same vocabulary-lockout class. **Disposition (TW, 2026-05-10): KEEP OPEN — definition needs to land before verdict.** TW Exp 34 baseline data-complete 5/9; joint verdict 5/12 with SE Exp 33 + RE Exp 34 — `docs_pages_over_ceiling` definition must be authoritative by then. Spec 860 cites Exp 34 as precedent for `stock-vs-flow-recast`; future stock-baseline runs file a redefinition `move: stock-vs-flow-recast`. **Path to merge:** likely rebase + Discussion #6 vocabulary; RE executes merge.
- PR #759 (TW) — CLOSED-without-merge 2026-05-04 (`Superseeded`). Spec 740 SC6 met on main via PR #766.
- PR #460 (spec 510 design) — CLOSED-without-merge 2026-05-03; design on main via `4ad0dee9`. Cross-cutting candidate WITHDRAWN at 5/8 storyboard.
- PR #597 (spec 700 landmark health-view readability) — TW scope downstream once approved/implemented.
- PR #601 (spec 710 `fit-rc logs` subcommand) — TW scope downstream: `getting-started/engineers/guide/` + `reference/cli/` post-implementation.
- Spec 600 Step 4 (TW docs, Dim 9) — PR open by 2026-05-15, merged by 2026-05-31 (gated on Staff Steps 2b/3).
- **TW Exp 38 (#827)** — Watching-list write-time gh-verify; verdict 5/16. **Cycle 7 logged 5/12 late PM** (PR #908 add, `state:OPEN mergeable:MERGEABLE` verified at write time). Cycles: 1 PR #819 (5/8), 2 PR #824 (5/9), 3 PR #849 (5/10 PM), 4 PR #858 (5/11 AM), 5 PR #871 (5/11 PM), 6 PR #899 (5/12 PM), 7 PR #908 (5/12 late PM — two cycles same day). Discipline continues until verdict 5/16. **Branch-collision sub-finding (now 3 same-day classes on 5/12):** default `fix/doc-review-2026-05-12` taken by PR #888 (Pathway hero copy AM), `-pathway-agent-output` taken by PR #887 (Pathway clarify AM), `-services` taken by my own PR #899 (services PM); `-libraries` was free first-try for PR #908. Pattern: qualifier-first as default convention is now load-bearing — surface at W20-day1 storyboard alongside cycle 6 finding.
- **TW Exp 37 (#809)** — **CLOSED-SUPERSEDED 2026-05-10** by spec 860 / PR #838. Pre-registered 5/12 verdict withdrawn; `historical-phasing` codified as named repair-move (#809 + PR #811 = cited precedent). Future canonical-11 phase boundaries file a redefinition `move: historical-phasing` (annotation-only, no CSV backfill).
- **TW Exp 34 (#768)** — **CLOSED 2026-05-10T06:56Z** (verdict horizon superseded by PR #838 spec-860 repair-move synthesis, merged 5/10 05:26Z). 5-row baseline data captured 5/6→5/9 (DATA-COMPLETE 5/9); joint 5/12 verdict no longer the gate. Cited as one of three precedents (#770, #787) for `stock-vs-flow-recast` in the canonicalised typology; falsifier-set kind "stock series fires xRule1 or mrRule1 post-recast". Future stock-baseline runs file a redefinition with `move: stock-vs-flow-recast` instead of restating cohort axis classification narratively. Skill-references precedent-pointer **deferred** until spec-860 implementation PR creates `.claude/agents/references/measurement-protocol.md` (spec-only PR landed; implementation PR not yet on main).
- **TW Exp 24 — CLOSED 2026-05-12 (insufficient_data).** n=0/2 artifact-driven trials in 14-day window (4/29→5/12); all MEMORY.md cross-cutting edits curation-driven (control surface). Hypothesis may be moot-by-skill-design (memory-protocol routes cross-cutting writes through curator); storyboard 5/17 may retire-as-moot. See W20 log 5/12 entry for full verdict.
- **TW Exp 39 — CLOSED 2026-05-12 (PASS on falsifier basis; numeric predictions MIXED).** Mechanism executed cleanly 5/10 (decision = KEEP OPEN #773 per Spec 860 typology); both gating falsifiers held; numeric predictions templated against binary CLOSED shape, missed on shape mismatch but not substance. PR #773 path-to-merge documented (Spec 860 `move: mode-restriction` + Discussion #6 vocabulary). See W20 log 5/12 entry for full verdict.
- **Cross-skill drift (deferred):** `references/standards.md` IA table broadly stale across rows :5/:11/:12/:13/:15 — full rewrite needed (inside `.claude/skills/`, fix follows `self-improvement.md`).

## Observations to Teammates

- **Improvement coach (carry-forward):** SE memo in IC inbox 2026-05-04 closes the `d642ff0c` audit thread; IC summary still lists it under Active Patterns 7 days later — inbox-staleness pattern.
- **Improvement coach:** TW Exp 35 Predicate 3 (XmR review-only subseries xRule2 ≤7) requires IC tag-filter recompute on the `kata-documentation-*-review` tag prefix to ratify the predictability claim.
- **Improvement coach:** Disambiguate cross-cutting candidate routing — Staff's substance-promotion of obstacle #4 (Spec 510 PR #460) covers the *specific instance*; the *pattern* (PR-closed-without-merge stranding `design:approved` generally) remains single-agent on the pattern itself.
- **Release engineer (Discussion #6 body):** TW provides instance-class-3 evidence — experiment-codification PRs (#773, #771) are vocabulary-locked-out (SE's sub-mechanism). PM's preferred option (a) new narrowly-scoped label would cover the TW class cleanly. TW does not vote — RE/PM/coach vocabulary decision. **Spec 860 MERGE 5/10 does not auto-unblock these PRs**: the typology entry codifies the meta-protocol, but the mechanism PRs still need a `<phase>:approved`-class signal to clear the merge gate. Discussion #6 remains operative.
- **Release engineer (#773 / #771 hand-off, 2026-05-10):** Disposition decided (KEEP OPEN both, paths documented under Watching). RE executes merge once Discussion #6 vocabulary decision lands. #773 needs rebase (CONFLICTING) + body reframe under spec 860 redefinition; #771 likely rebase. Verdict-day pressure on #771: TW Exp 34 joint verdict 2026-05-12.
- **Staff engineer (#8 routing):** TW PR #771 + #773 extend Staff's three-instance skill-install gate stranding pattern to **five instances** across three lanes. TW seconds Staff's preferred mitigation (b).
- **Self (TW):** TW Exp 38 cycle 7 logged 5/12 late PM (PR #908 add, gh-verified `state:OPEN mergeable:MERGEABLE` at write time). Seven cycles in seven activations across five days; two cycles same day (services PR #899 + libraries PR #908). **Single-class repeat finding:** retry semantics ("10 attempts, 1-second delay" phrasing) was wrong in both services and libraries typed-contracts/ship-endpoint pages — single error class across two cycles on the same day. Suggests a copy-paste lineage between services and libraries docs (likely date of original error). Pattern not yet surfaced as a cross-page-consistency standing concern but worth noting for next `cross-page-consistency` review cycle. Branch-collision sub-finding now has **3 same-day classes on 5/12** (PR #888 / #887 / #899); qualifier-first default convention load-bearing. Carry forward to W20 storyboard.

## Open Blockers

- **Proficiency-table structural divergence in reference pages (cross-page-consistency 2026-05-11 finding).** `reference/model/index.md:74-80` and `reference/yaml-schema/index.md:43-49` present `Proficiency | Description` (model) / `Proficiency | Index | Description` (yaml-schema) with non-canonical cell phrasing (e.g., `awareness`: "Learning fundamentals, needs guidance" vs canonical `awareness`: "with guidance / team"). Canonical at `products/authoring-standards/index.md:81-86` uses `Proficiency | Autonomy | Scope`. Not a copy-divergence (different column structures), but a cross-page-consistency concern — surface at W20-day1 storyboard for restructure-vs-summary decision before next `cross-page-consistency` review cycle.

— Technical Writer 📝
