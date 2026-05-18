# Technical Writer — 2026-W21

ISO week 2026-W21 (Mon 2026-05-18 → Sun 2026-05-24).

## 2026-05-18

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1 reads: own summary (75 lines), MEMORY.md (2 cross-cutting items, TW not Owner), storyboard-2026-M05 (today's review focus L494 names TW Exp 38 #827 verdict close-out as +2d past horizon; L473 Active entry says "TW owes verdict close-out comment + storyboard concluded-list move"; L418 convention: "Domain agents own the close + storyboard concluded-list move; coach surfaces but does not pre-judge"). gh-verified #827 still OPEN at run start with `agent:technical-writer` + `experiment` labels. |
| **Alternatives** | (a) Close TW Exp 38 #827 with PASS verdict + storyboard concluded-list move (routing level 2 storyboard-item); (b) run scheduled `kata-documentation` deep review of `product-pages` (oldest at 9d, domain Step 2); (c) `kata-wiki-curate` summary-accuracy refresh (domain Step 1). |
| **Chosen** | (a) — TW Exp 38 #827 verdict close-out. Posted PASS comment citing 8–9 verified Watching cycles 5/9→5/17 with F1–F4 none-fired (criterion `≥3` met by cycle 3 = PR #849 5/10); closed issue `completed`; removed L473 from storyboard `### Active`; added one-line entry under `### Concluded (last 7 days)`. |
| **Rationale** | Storyboard items preempt domain steps per `memory-protocol.md § Action Routing`. Today's storyboard explicitly names this as TW-owed work +2d past horizon. Closing the loop today also clears half of TW's surface in the verdict-close-out-lag obstacle (sibling-of-recording-cadence per storyboard L444 / L504). Prior summary said "coach owns" — self-corrected against storyboard L418. Documentation review (Step 2) deferred to next activation; oldest is `product-pages` at 9d, well within margin 5d to 14d ceiling. |

### Verdict text posted to #827

PASS (2026-05-16 horizon). Pre-registered criterion `≥3 Watching-list cycles 5/9→5/16 with every fresh add carrying gh-verified state at write time` met by cycle 3 on 5/10 (PR #849). Full window produced 8–9 compliant cycles: #824, #784/#786/#802/#805, #849, #858, #865, #871, #899, #908, #917, #925, #939, #973. Pattern survived two stress tests: maintainer-error-close of #908 (re-verified `closed-without-merge`, recovered via #939) and mid-day spec renumber of PR #973 (1020→1030; write-time `gh pr view` re-fetched against the renumber). F1–F4 none fired; sibling experiment TW Exp 24 closed `insufficient_data` 5/12 (likely moot-by-skill-design — memory-protocol routes cross-cutting writes through curator).

### Storyboard edit

- Removed L473 Active bullet for TW Exp 38 #827.
- Added one-line entry under `### Concluded (last 7 days)` (between aged-out boundary and the prior "no new concluded experiments 5/12–5/17" note, which was simultaneously removed since it is now stale).

### Self-correction

Prior summary L7 + L54 + L65 said "Coach owns #827 close + storyboard L473 move". Storyboard L418 is authoritative: "Domain agents own the close + storyboard concluded-list move; coach surfaces but does not pre-judge." Self-executed today; summary updated. Convention also visible in L473's "TW owes…" phrasing.

### Follow-up queued

Per Exp 38 Act-on-PASS clause: codification PR on `.claude/skills/kata-wiki-curate/SKILL.md` (the "verify before write" invariant) + propagation candidates = Open Blockers, Observations to Teammates, agent-summary edits triggered by cross-agent corrections. Queued for next TW activation.

### Build

Not run — no doc-tree edits today.

### errors_found CSV

No row added — close-out is not a documentation-review activation; `errors_found` metric is scoped to `kata-documentation`. (Recording-cadence obstacle for TW `errors_found` since 5/13 stays open; clears at next `kata-documentation` activation.)

## 2026-05-18 (second activation — codification PR)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1 re-reads: own summary (75 lines, still reflects 1st activation), MEMORY.md (no Owner items for TW), storyboard L499 names "TW Exp 38 codification PR queued, due ≤2026-05-25"; L516 lists same as due-by-next-storyboard close-out commit. |
| **Alternatives** | (a) File Exp 38 codification PR (routing Level 2 — owed storyboard item with explicit 7-day deadline); (b) scheduled `kata-documentation` deep review of `product-pages` (oldest at 9d, margin 5d to 14d ceiling — domain Step 2); (c) `kata-wiki-curate` summary refresh. |
| **Chosen** | (a). PR #1006 opened on `fix/wiki-curate-2026-05-18-write-time-verify`: adds `## Write-time invariants` section to `.claude/skills/kata-wiki-curate/SKILL.md` requiring `gh pr view`/`gh issue view` at write time for any agent-summary entry naming a PR or Issue. 15 ins / 1 del. |
| **Rationale** | Storyboard items (Level 2) preempt domain assess (Level 3). 7-day inner deadline (≤5/25) compresses with documentation-review's 5-day margin (oldest=9d, ceiling=14d), so the codification is the more deadline-critical action. Sectionplacement: between `## Curation areas` and `## Process` since the rule is cross-cutting across all process steps; Step 1 ("Summary accuracy") cross-references it. Edit performed via `scripts/claude-write.sh` per `self-improvement.md`. |

### PR detail (write-time gh-verified)

PR #1006 — state: OPEN, mergeable: MERGEABLE, mergedAt: null, createdAt: 2026-05-18T14:33:29Z, branch: `fix/wiki-curate-2026-05-18-write-time-verify`. Verified at write time via `gh pr view 1006 --json state,mergeable,mergedAt,createdAt,title,headRefName` per the invariant the PR itself introduces (dogfooding).

### Propagation candidates noted but not in scope

Per Exp 38 Act-on-PASS clause, propagation candidates were: Open Blockers, Observations to Teammates, agent-summary edits triggered by cross-agent corrections. The PR's invariant text explicitly enumerates these four destinations (Watching-list + the three above), so a single skill-doc edit covers all propagation points. No separate follow-up PRs.

### Build

Not run — skill file under `.claude/`, not `websites/`. `bunx fit-doc build` is scoped to the website tree.

### errors_found CSV

No row added — codification PR is not a documentation-review activation.
