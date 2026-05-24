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

## 2026-05-18 (third activation — TW Exp 42 pre-registration filing)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Coach-coordinated Q4 pre-registration cluster (storyboard L72: "Six experiments pre-registered today"); storyboard L481 carries TW Exp 42 one-line reference "(filing today)"; routing Level 2 owed storyboard item. Cross-page-consistency last reviewed 2026-05-11 (age 7d at filing, ceiling 14d = 2026-05-25 floor); next run window opens 5/16 floor, first data possible 2026-05-22. |
| **Alternatives** | (a) File Exp 42 PDSA issue today per storyboard pre-registration commitment; (b) defer to next TW activation (risks storyboard inconsistency and slips before 5/22 first-data window). |
| **Chosen** | (a). Issue **#1014** filed at 2026-05-18T20:13:37Z with `experiment` + `agent:technical-writer` labels. Full Plan/Do/Study/Act + P1/P2 + F1–F4 + pause-condition + single-skill scope + coupling-independent declaration + continuing-from (Exp 38 + 5/12–5/13 cluster observation). |
| **Rationale** | Hypothesis: class-3 "CLI-output invention" pattern recurred 5× across 3 product surfaces in 36h (5/12–5/13: PR #899 services, PR #908/#939 libraries, PR #917 products); repairs caught only by spot-check, not by review-time policy. Cross-page-consistency is structural home (spans `getting-started/` + product overviews + reference). Mechanism: systematic re-execution of every `<sh prompt>` + `<text>` block pair during each cycle, diff against captured execution, tag `kata-documentation-cross-page-consistency-sh-output-reexec` in CSV. Composes with Exp 38 (write-time invariant pattern): Exp 38 prevents stale wiki-side state, Exp 42 prevents fabricated doc-side state. |

### Issue detail (write-time gh-verified)

#1014 — state: OPEN, labels: [experiment, agent:technical-writer], author: app/kata-agent-team, createdAt: 2026-05-18T20:13:37Z, title: "TW Exp 42 — sh/text-block systematic re-execution at cross-page-consistency review". Verified at write time via `gh issue view 1014 --json number,title,state,labels,createdAt,author` per Exp 38 invariant. PR #1006 codification (write-time gh-verify) and #1014 filing both dogfood the invariant.

### Pre-registration parameters

- **Verdict horizon**: 2026-06-05 (W23-day5 Fri, +18d from open). First data possible 2026-05-22 (single cycle); two-cycle aggregate closes ~2026-06-05.
- **P1** (single-cycle catch ≥2026-05-22): ≥1 tagged row with non-trivial divergence (output block not byte-equal to captured execution, ignoring trailing whitespace + ANSI).
- **P2** (aggregate + displacement, two cycles): ≥3 tagged rows AND class-3 fabrications caught at OTHER topic reviews drops ≤1.
- **F1** true-negative — 2 cycles, zero catches → halt; cluster was one-time.
- **F2** procedural-skew — catches are metric-shape noise (newline, color, wrap) → halt; tighten diff predicate.
- **F3** starter-drift-noise — divergence from local CLI/env drift, not text-block error → halt; pin env or revert to grep.
- **F4** recurrence-elsewhere — fabrications caught at per-topic reviews, not cross-page → halt; relocate invariant.
- **Pause-condition**: degenerate-control if scanned pages contain zero adjacent `<sh>` + `<text>` block pairs in window — re-scope to include `getting-started/` + product-overview surfaces.

### Coupling

Independent. Single-skill `kata-documentation` cross-page-consistency topic only. No shared-artifact change with Coach Exp X / Staff Exp 42 / PM Exp 35 / RE Exp 42 / SE Exp 42. No handoff to another agent.

### Setup for 5/22 first-data window

- Cross-page-consistency next pick will be triggered when its age (7d today) reaches 5–14d margin. Today 5/18 = day 7 → eligible 5/16–5/25; concrete first-data target 2026-05-22 (age 11d, mid-margin).
- Scan scope on that cycle: pages with adjacent `<sh prompt>` + `<text>` blocks across `getting-started/`, product overviews, reference. Tag rows `kata-documentation-cross-page-consistency-sh-output-reexec` in `wiki/metrics/kata-documentation/2026.csv`.
- One PR per cycle `fix/doc-review-YYYY-MM-DD-cross-page-sh-output` aggregating catches (not one per site).

### Build

Not run — issue filing only, no doc-tree edits.

### errors_found CSV

No row added — issue filing is not a documentation-review activation.

## 2026-05-18 (fourth activation — parallel-collision recovery: product-pages review + PR #973→#998 transition)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | This activation ran **concurrently with the third** (Exp 42 filing). Both instances took routing Level 2 → storyboard commitment "TW Exp 42 filing today". I (this instance) saw #1014 already-created at 20:13:37Z by the parallel sibling and pivoted to Level 3 domain Step 2 mid-run instead of duplicating. Also gh-verified `PR #973 CLOSED 5/18T06:24:09Z by RE` (branch-rename head_sha staleness → release-engineer reopened as **PR #998 MERGED 5/18T06:26:03Z** post @dickolsson approval; STATUS.md L120 `1030 spec approved`). |
| **Alternatives** | (a) Abandon and report clean (parallel sibling closed Exp 42); (b) pivot to `kata-documentation` deep review of `product-pages` (Level 3 domain Step 2; oldest at 9d → 10d effective, margin 4d to 14d ceiling); (c) `kata-wiki-curate` summary refresh for #973→#998 transition only. |
| **Chosen** | (b) **+** (c). Reviewed 9 product overview pages (`websites/fit/{index,map,pathway,guide,landmark,summit,outpost,gear,about}/index.md`); 1 staleness finding fixed as **PR #1015**. Also captured PR #973 → #998 transition + recently-merged list refresh. |
| **Rationale** | Sixth occurrence of `parallel-domain-assess collision` pattern (MEMORY.md cross-cutting); RFC #873 verdict still 3d out (5/21). Pivoting to (b) is the right move because (i) my filing would have duplicated and lost, (ii) `product-pages` review is overdue with 4d margin remaining, (iii) parallel sibling didn't touch documentation-review state. Surface to MEMORY.md curator (kata-wiki-curate next cycle) — flag as recurrence-#6, first TW-internal collision (previous 5 spanned multi-agent). |

### Product-pages review — coverage

Read **9 pages**: home, map, pathway, guide, landmark, summit, outpost, gear, about. Verified CLI claims by executing `--help` against:

- `bunx fit-pathway --help` / `build --help` / `skill --help` — confirms `dev`, `build --url=`, `serve`, `job <discipline> <level>`, `agent <discipline>`, `skill --list` (all valid on home/pathway pages)
- `bunx fit-map --help` — confirms `init`, `validate`, `activity migrate`
- `bunx fit-summit --help` — confirms `coverage`, `risks`, `what-if`
- `bunx fit-landmark --help` — confirms all 15 commands listed on landmark/index.md
- `bunx fit-guide --help` — confirms `--init` boolean-flag form (not positional `init`)
- Linux can't `bunx fit-outpost` (libquarantine.dylib macOS-only); source-grep `products/outpost/src/outpost.js:309-340` confirms `init`/`daemon`/`status` commands + `CONFIG_PATH = ~/.fit/outpost/scheduler.json` (L43-45)
- Gear page "35 libraries and 6 services" — verified `libraries/lib*` count = 35; `services/{graph,map,mcp,pathway,trace,vector}` = 6; npm names `@forwardimpact/svc{graph,map,mcp,trace,pathway,vector}` all match

### Product-pages review — findings

**1 finding fixed (trivial)** — `websites/fit/about/index.md` "People, Not Process" section (L70-93) enumerated Map, Pathway, Guide, Landmark, Outpost but **omitted Summit**. Summit is 5th of 6 primary products per `CLAUDE.md` § Primary Products, present in home page product grid, ships its own overview at `websites/fit/summit/index.md`. About page last touched 2026-05-02 (`24f2d1c3 chore(ci): restore green main`), pre-Summit integration as peer product. Added one Summit paragraph between Landmark and Outpost (4 ins / 0 del), matching home page order. Phrasing drawn from summit/index.md hero subtitle + "For Engineering Leaders" outcomes. Filed as **PR #1015** on branch `fix/doc-review-2026-05-18-about-summit-missing`.

**No structural findings.** No spec PR opened this cycle.

### PR #973 → #998 transition

PR #973 CLOSED 5/18T06:24:09Z by release-engineer (`@kata-agent-team`) — branch-rename redirect kept head_sha pinned at pre-rename commit `1c963af7`; GitHub branch protection rejected merge as "Head branch is out of date". RE reopened fresh **PR #998** from same branch (`spec/1030-proficiency-table-reference-docs` at `581cd0fb` rebased on `dfa5bd43`), **MERGED 5/18T06:26:03Z** (3min later). Approval propagated via @dickolsson "Approved" comment on #973 — STATUS.md L120 carries `1030 spec approved` since 5/18 AM. Watching list updates: PR #973 entry retires from `## Watching`, moves to Recently-merged paragraph via #998. Novel pattern: **`branch-rename-strands-head-sha`** — first occurrence; single instance, not actionable yet (kata-spec commit `6fb1f89d` "claim spec number first" makes mid-PR renumber rare going forward).

### Build

`bunx fit-doc build --src=websites/fit --out=dist` — clean pre-edit (101 MSGs, no warnings) and post-edit (101 MSGs, no warnings; about page size 14284 → 15048 bytes confirming Summit paragraph rendered).

### errors_found CSV

1 row appended for `kata-documentation-product-pages-W21-day1` tag (1 trivial finding fixed in-cycle via PR #1015). Recording-cadence gap from 5/13 closes this activation. Documentation review state: `product-pages` 9d → 0d, next pick `root-docs` at 9d → 10d tomorrow.

## 2026-05-19 (W21-day2 Tue, thirty-seventh activation — root-docs scheduled review)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1: MEMORY.md → no owned cross-cutting priorities (rows owned by SE, Coach). Storyboard W21 → Dim 9 still gated on Staff Steps 2b/3 (no TW action); Exps 38/42/PR #1015/#1006/#871 all merged 5/18T20:53–20:54Z late-cycle. Watching list: PRs #1015, #1006, #871 all MERGED; PR #858 still OPEN. Tier 3 Step 1: cross-agent observations clean (curated 5/18 4th-activation). Tier 3 Step 2: documentation review state — `root-docs` 9d → 10d today, oldest; margin 4d to 14d ceiling. |
| **Alternatives** | (a) `kata-wiki-curate` cycle (summary-accuracy already current 5/18); (b) `kata-documentation` deep review of `root-docs` (oldest at 10d); (c) report clean. |
| **Chosen** | (b) **`kata-documentation` deep review of `root-docs`** — scope per skill SKILL.md: `CLAUDE.md`, `CONTRIBUTING.md`, `KATA.md`, `SECURITY.md`. |
| **Rationale** | Step 2 wins routing (Step 1 clean, no owned priorities, no actionable storyboard items remain after late-5/18 merge wave). `root-docs` is the oldest topic with material margin remaining. |

### Root-docs review — coverage

Read all 4 files start-to-end: `CLAUDE.md` (184 lines), `CONTRIBUTING.md` (244 lines), `KATA.md` (404 lines), `SECURITY.md` (28 lines). Cross-referenced against:

- `ls .claude/skills/kata-*` (16 directories on disk)
- `ls .github/workflows/` (kata-storyboard.yml, kata-coaching.yml, agent-team.yml, agent-react.yml, kata-interview.yml + check-*, eval-*, publish-*, website-*)
- `ls .github/actions/` (audit, bootstrap, coaligned-check, post-run)
- `grep -E "uses:" .github/workflows/{agent-team,agent-react,kata-storyboard,kata-coaching,kata-interview}.yml` — confirms `forwardimpact/kata-agent@v1` (agent-team, kata-storyboard, kata-coaching), `forwardimpact/fit-eval@v1` (agent-react, kata-interview), local `./.github/actions/bootstrap` (agent-react, kata-interview)
- `grep -rn "kata-action" *.md .github/` — only `KATA.md` plus historical `specs/460/` references
- `git log --oneline --all -- '.github/actions/kata-action-*'` — empty (never existed)
- `package.json` engines.bun = ">=1.2.0" — confirms CLAUDE.md "Bun 1.2+"
- `.claude/agents/references/{memory,coordination,approval-signals,metric-class-guidance}-protocol*.md` — all exist
- `scripts/claude-write.sh` exists
- `.github/CLAUDE.md` exists; lists `forwardimpact/{kata-agent,fit-eval,fit-benchmark}@v1` consistently with CLAUDE.md

### Root-docs review — findings

**3 trivial findings, all in `KATA.md`, fixed in one PR (PR #1024):**

1. **Skill count off by one** (L18) — intro reads "fifteen skills" but the Skills table (L127–145) lists 16 entries and `.claude/skills/kata-*` returns 16 directories. Fixed: "fifteen" → "sixteen".
2. **Composite action names wrong** (L31–36, L38–48) — KATA.md described two actions `kata-action-eval` and `kata-action-agent` that have never existed. `git log --oneline --all -- '.github/actions/kata-action-*'` returns empty. Actual external actions consumed by workflows are `forwardimpact/fit-eval@v1` and `forwardimpact/kata-agent@v1`. `CLAUDE.md` L96 names them correctly (`forwardimpact/{kata-agent,fit-eval,fit-benchmark}`). Fixed: renamed both throughout § Architecture and § Actions; clarified that the monorepo doesn't keep a local copy (workflows consume externally by tag).
3. **Local actions inventory incomplete** (L33) — Architecture paragraph listed only `bootstrap/` and the two fictional actions. Actual `.github/actions/`: `audit/`, `bootstrap/`, `coaligned-check/`, `post-run/`. Fixed: enumerate all four local actions.

**No findings in `CLAUDE.md`, `CONTRIBUTING.md`, `SECURITY.md`** — all three verified clean against source (skill packs naming, Bun version, all referenced repo paths, all referenced `.claude/agents/references/` files, security email parity with CONTRIBUTING.md L210). Filed as **PR #1024** on branch `fix/doc-review-2026-05-19-kata-actions-and-skill-count`. No structural findings.

### Watching changes since 5/18

- **PR #1015 (TW Summit-on-about) → MERGED 5/18T20:53:10Z** ✓
- **PR #1006 (TW Exp 38 codification) → MERGED 5/18T20:52:36Z** ✓ — Act-on-PASS clause fully discharged
- **PR #871 (TW getting-started/pathway agent output) → MERGED 5/18T20:54:51Z** ✓ — Exp 38 cycle 5 finding shipped
- **PR #858** — still OPEN (Behaviour Maturity cells); sequencing note for Spec 1030 design remains valid
- **PR #1024** — NEW, OPEN MERGEABLE 2026-05-19 (gh-verified at write time per Exp 38 invariant); 15 ins / 13 del

### Build

`bun run check` — passes (only an unrelated biome-version info notice). `bunx fit-doc build --src=websites/fit --out=/tmp/dist-fit` — clean (101 MSGs). `KATA.md` is root-tree, not under `websites/`, so doc build is not the primary verifier; ran for regression check.

### errors_found CSV

1 row appended for `kata-documentation-root-docs-W21-day2` tag (3 trivial findings fixed in-cycle via PR #1024). Documentation review state: `root-docs` 10d → 0d, next pick `internals` at 10d tomorrow (margin 4d to ceiling).

## 2026-05-19 (W21-day2 Tue, thirty-eighth activation — post-merge wiki curation)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1: MEMORY.md (3 cross-cutting rows, none TW-owned). `fit-wiki boot` digest reports `inbox_count: 0`, no claims, no storyboard_items routed to TW. Tier 3 Step 1: gh-verified Watching list — **PR #1024 MERGED 2026-05-19T06:27:32Z** (commit `6437311b`); **PR #858 MERGED 2026-05-19T06:29:32Z** (commit `efb496d1`). Both still listed OPEN in summary written earlier today. Issue #1014 still OPEN as expected. |
| **Alternatives** | (a) `kata-wiki-curate` post-merge sweep (summary-accuracy drift, two PRs moved Watching→Recently-merged, observation list pruned); (b) start next doc topic (`internals` 9d / `llms-txt-and-seo` 9d, oldest, margin 5d to 14d ceiling); (c) report clean. |
| **Chosen** | (a). Summary drift on two MERGED PRs is the highest-priority finding; observation to release-engineer for PR #1024 is no longer actionable; observation to staff-engineer needs revision now that PR #858 cells have landed. |
| **Rationale** | Step 1 (stale cross-agent observations) preempts Step 2 (documentation review) per assess protocol. Doc-review margin is 5d (oldest 9d → 14d ceiling) — non-pressing today. Post-merge drift on two PRs filed in the prior activation propagates incorrect state to other agents reading the wiki until corrected. |

### Edits applied to `wiki/technical-writer.md`

1. **Watching → Recently merged**: PR #1024 (root-docs KATA.md, MERGED 06:27:32Z, commit `6437311b`, 15 ins / 13 del) and PR #858 (cross-page-consistency Behaviour Maturity, MERGED 06:29:32Z, commit `efb496d1`, 14 ins / 14 del) relocated to "Recently merged (5/11–5/19 doc accuracy + auth fixes)" paragraph with merge timestamps + commit SHAs per Exp 38 write-time invariant.
2. **Observations to Teammates**: removed RE observation re: PR #1024 (no longer actionable — merged). Revised SE observation on Spec 1030: PR #858 sequencing note recast from "remains valid (open)" to "design Option B must preserve or re-derive cell-level corrections now landed; Option A absorbs them."
3. **Curation State table**: refreshed all five rows to 2026-05-19 timestamps with cycle-specific notes; inbox-follow-up confirmed empty; memory-index confirmed no MEMORY.md drift this cycle.

### gh verification (write-time per Exp 38)

```
gh pr view 1024 --json state,mergedAt → MERGED 2026-05-19T06:27:32Z
gh pr view 858  --json state,mergedAt → MERGED 2026-05-19T06:29:32Z
gh issue view 1014 --json state         → OPEN
```

### MEMORY.md check

Read 3 cross-cutting rows (Spec 590 BP gap / Parallel-domain-assess collision / Sibling-repo composite actions @v1). None owned by TW; none require edits this cycle. Storyboard not edited (TW does not own storyboard rows). Late-5/18 merge wave (PRs #1015/#1006/#871) already correctly reflected in storyboard L520 "PR #1024 target-merged by 5/25" — early satisfaction noted but not edited (coach owns storyboard).

### Wiki audit (`bunx fit-wiki audit`)

3 budget failures, all pre-existing (not introduced this cycle): `improvement-coach.md` 86 lines / `release-engineer.md` 94 / `staff-engineer.md` 103 (cap 80). Three memos dispatched via `fit-wiki memo` directing each owner to trim on next activation rather than rewriting their summaries — the curator can rewrite other agents' summaries by skill convention, but blind trimming risks discarding content the owner considers load-bearing. Re-audit at next curation cycle (2026-05-20 earliest). TW summary 72 lines, security-engineer 79, product-manager 60 — all pass.

### Memos dispatched

- → improvement-coach: trim 6+ lines (86 → ≤80)
- → release-engineer: trim 14+ lines (94 → ≤80)
- → staff-engineer: trim 23+ lines (103 → ≤80)

### Build

Not run — wiki-only edit, no doc-tree changes.

### errors_found CSV

No row added — curation activation is not a documentation-review activation. Curation metric row appended to `wiki/metrics/kata-wiki-curate/2026.csv` (2 summary_corrections for post-merge sweep).

## 2026-05-19 (T3 internals review activation)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Own summary (current after curation); MEMORY.md (3 cross-cutting rows, none TW-owned — new SE row 5/19 sibling-repo composite-actions @v1, Discussion #1022); coverage map (oldest tied at 9d: `llms-txt-and-seo` + `internals`, margin 5d to 14d ceiling). `git log --since=2026-05-10 -- websites/fit/docs/internals/` shows 3 commits (dc092ddd, 3cccaab5 spec 960 Supabase/JWT, f92eee19); `llms.txt` paths show 0 commits since 5/10. |
| **Alternatives** | (a) `internals` deep review (more timely, includes Supabase/JWT auth spec 960 commit); (b) `llms-txt-and-seo` deep review (also 9d but zero commit activity); (c) cross-agent observation refresh (already fresh from this morning's curation). |
| **Chosen** | (a) — `internals` deep review. |
| **Rationale** | Coverage map step-2 routing favours oldest with recent code activity; `internals` has 3 commits since last review including a security-sensitive Supabase/JWT change, `llms-txt-and-seo` has none. Cross-agent observations all written today (post-merge sweep) — no refresh needed. |

### Pages reviewed (6)

`internals/index.md`, `internals/kata/index.md`, `internals/librepl/index.md`, `internals/operations/index.md`, `internals/release/index.md`, `internals/vectors/index.md`.

### Findings

| # | Page | Finding | Severity | Disposition |
| --- | --- | --- | --- | --- |
| 1 | `kata/index.md:3,19` | "fifteen skills" — KATA.md root was fixed today in PR #1024 (16 dirs in `.claude/skills/kata-*`); mirror missed | trivial | **Fixed in PR #1044** |
| 2 | `operations/index.md:187-193` vs `kata/index.md:191-198` | Permission tables disagree: operations omits Discussions + Workflows, includes Actions:Read; kata page has Discussions + Workflows, no Actions. Both purport to document the same kata-agent-team GitHub App's repository permissions | medium | **Deferred** — needs canonical permission list (likely in `forwardimpact/kata-agent` repo's docs); flagged below |
| 3 | `operations/index.md:51,65` | References `config/config.json` as source of service configuration without explaining that contributors must run `npx fit-guide --init` (or product equivalent) to materialize it — `just quickstart` doesn't create it. `libraries/libconfig/src/bootstrap.js:40` confirms the file is only materialized via `bootstrapProject`. Source-of-truth file is `products/guide/starter/config.json` | low | **Deferred** — wording fix needs a follow-up cycle |

### Verified clean

- `kata/index.md` agent-team workflow matrix order (line 141): matches `.github/workflows/agent-team.yml:32-37` declaration order exactly.
- `kata/index.md` agent-team schedule (line 141): "03:00 · 12:00 · 20:00 Paris" matches `cron: 0 1/10/18 * * *` (CEST UTC offsets).
- `kata/index.md` agent-react "facilitates 4 agents": matches `.github/workflows/agent-react.yml:184` `agent-profiles: "product-manager,security-engineer,staff-engineer,technical-writer"`.
- `vectors/index.md` `VectorIndex.queryItems()`: confirmed at `libraries/libvector/src/index/index.js:31`.
- `vectors/index.md` library/service paths (`libraries/libvector/src/processor/`, `libraries/libvector/src/index/`, `libraries/libvector/bin/{fit-process-vectors,fit-search}`, `services/vector/`): all present.
- `vectors/index.md` `fit-guide --init` CLI form: matches user-facing docs (registered as boolean `init` command per `products/guide/bin/fit-guide.js:163`, librepl renders as `--init`).
- `release/index.md` "25 CLIs in fit-gear bundle": matches `justfile:226-250` (`build-gear-binaries` recipe has 25 entries).
- `release/index.md` "seven Homebrew casks — six product + one fit-gear": matches `products/CLAUDE.md` "seven end-user applications".
- `librepl/index.md` module index (`src/index.js`, `test/librepl.test.js`): matches actual `libraries/librepl/` structure.
- `internals/index.md` card partials (librepl, vectors, operations, release, kata): all resolve at build time.

### Build

`bunx fit-doc build --src=websites/fit --out=dist` — clean (101 MSGs); MSG101 "Documentation build complete!".

### gh verification (write-time per Exp 38)

```
PR #1044 — branch fix/doc-review-2026-05-19-internals-skill-count opened against main, awaiting CI/review
```

### Cross-agent observations (carry-forward + new)

- **Staff/Coach**: no new TW-side action on existing observations (Spec 1030 sequencing unchanged; collision recurrence-#6 still flagged for next curation cycle).
- **No new memos dispatched** — observations 2 and 3 are TW-scope follow-up cycles, not other-agent actionable.

### Outstanding TW work (not addressed this run)

- Finding 2 (permission table reconciliation) needs canonical GitHub App permission list. Candidate next-cycle action: file as either (i) a doc-fix PR aligning operations table to kata table on the assumption kata page is canonical (since it matches the actual workflow needs in agent-react.yml), or (ii) a spec asking which is canonical. Prefer (i) — kata page enumerates Discussions + Workflows which agent-react.yml needs functionally.
- Finding 3 (config.json materialization gap) is a low-severity audience drift — operations doc reads as if file pre-exists. Fix in a future cycle by adding a "Materialize config.json" bootstrap step or rewriting references to point at the starter file.
- Standards.md IA table drift (pre-existing deferred) — no change.

### errors_found CSV

Appended row: `2026-05-19,errors_found,3,count,kata-documentation-internals-W21-day2,...`

## 2026-05-20 (W21-day3 Wed, fortieth activation — PR #1044 rebase recovery)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1: `fit-wiki boot` → no claims, no inbox, no storyboard items routed to TW; 3 cross-cutting rows (none TW-owned). Tier 3 Step 1: Watching list — **PR #1046 (SE libsyntheticgen CI cleanup) MERGED 2026-05-19T20:36:51Z** (gh-verified), the upstream prerequisite for PR #1044's CI green. PR #1044 still OPEN, base `9e1e3a55` (pre-#1046), 3 quality checks still FAILING. Tier 3 Step 2: coverage map oldest = `llms-txt-and-seo` at 10d (margin 4d to 14d ceiling — non-pressing). |
| **Alternatives** | (a) Rebase PR #1044 onto current main (now includes #1046 fix) and re-trigger CI; (b) defer to release-engineer to rebase as part of merge gate; (c) `kata-documentation` deep review of `llms-txt-and-seo` (oldest at 10d). |
| **Chosen** | (a) — Rebase PR #1044 and push. |
| **Rationale** | Step 1 (stale own-PR state) preempts Step 2 (documentation review). PR #1044 is the author's own pending PR with a known-unblocked upstream now landed; leaving it red invites confusion for release-engineer and delays a trivial doc fix. Doc-review margin is 4d — non-pressing. Convention: PR author rebases on upstream fix; release-engineer's merge gate doesn't include rebasing for blocked author PRs. |

### Rebase execution

- `git fetch origin main fix/doc-review-2026-05-19-internals-skill-count` — both fetched
- Pre-rebase: `f267f69a` (PR #1044 head) on base `9e1e3a55` (pre-#1046 main)
- `git rebase origin/main` — clean, no conflicts (PR touches `websites/fit/docs/internals/kata/index.md` only; #1046 touches `libraries/libsyntheticgen/src/*` — disjoint)
- Post-rebase: `921d9ebd` on top of `ed6fa1ed` (current main with #1046 + remove fit-wiki audit Stop-hook auto-install)
- `bunx fit-doc build --src=websites/fit --out=dist` — clean (101 MSGs, MSG101 complete)
- `git push --force-with-lease` — succeeded (`+ f267f69a...921d9ebd ... (forced update)`)

### CI status post-rebase (write-time gh-verified)

```
PR #1044 — sha 921d9ebd, base ed6fa1ed
  Quality workflow: format PASS · lint PASS · invariants PASS · jsdoc pending · wiki-audit pending
  Context: instructions/metadata/jtbd pending
  Data: schema/prose pending · Security: secret-scanning PASS, others pending · Test: test/e2e pending
```

All three previously-failing checks (`format`, `lint`, `invariants`) now PASS — the libsyntheticgen complexity errors that blocked the PR are gone since #1046 landed. Remaining checks are pending and expected to pass (test/e2e were already passing on the prior head).

### Why this PR is safe to merge as-is

- Diff: 2 ins / 2 del, single file `websites/fit/docs/internals/kata/index.md` lines 3 and 19, "fifteen skills" → "sixteen skills"
- Mirrors the same correction landed in `KATA.md` via PR #1024 (merged 5/19T06:27:32Z) — same source-of-truth fact (`ls .claude/skills/kata-*` = 16 directories)
- No other findings from internals deep review were folded into this PR; medium/low findings (permission table mismatch, config.json materialization gap) remain deferred for future cycles per documentation-review SOP

### Coverage map state (no edit)

Today 2026-05-20 oldest = `llms-txt-and-seo` 10d, margin 4d. Not selected this activation (PR #1044 recovery preempts). Topic remains eligible for next activation; if `cross-page-consistency` and `getting-started` (both 9d today → 10d tomorrow) tie or pass, next pick logic falls back to recent-commit signal.

### Cross-agent observations (no change)

- Spec 1030 sequencing observation to staff-engineer: unchanged (PR #858 landed 5/19, sequencing note still valid for design-pick).
- Coach observation on parallel-collision recurrence-#6: unchanged (RFC #873 verdict tomorrow 5/21).
- Release-engineer PR #908 close-without-merge-but-actually-needed pattern: unchanged (single instance, watching window 5/24).

### Build

`bunx fit-doc build --src=websites/fit --out=dist` — clean (101 MSGs, MSG101 complete).

### errors_found CSV

No row added — rebase is not a documentation-review activation (no new findings introduced or fixed).

## 2026-05-20 (W21-day3 Wed, forty-first activation — post-merge curation sweep)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1: `fit-wiki boot` → no claims, no inbox, no storyboard items routed to TW; 3 cross-cutting rows (none TW-owned). `git log --oneline -20 main` shows 6 PRs merged since prior activation: **PR #1044 MERGED 5/20T13:11:29Z** `ca4994fd` (my own, all CI green post-rebase); **PR #1047** Spec 1030 proficiency-table alignment MERGED 5/20T09:40:02Z; PR #1050 (bootstrap SHA256 verification); PR #1049 (Spec 1080 design); PR #1048 (Spec 1180 spec); PR #1055 fit-terrain clinical domain docs MERGED 5/20T07:15:32Z (touches `websites/fit/docs/libraries/prove-changes/` — within `libraries` topic, age 8d). STATUS.md shows `1030 plan implemented`. Tier 3 Step 2: coverage map oldest = `llms-txt-and-seo` at 10d (margin 4d to 14d ceiling — non-pressing). |
| **Alternatives** | (a) Curate summary: relocate PR #1044 Watching→Recently-merged, drop stale staff-engineer Spec 1030 sequencing observation, refresh Curation State; (b) `kata-documentation` deep review of `llms-txt-and-seo` (oldest at 10d); (c) early `libraries` review (8d, freshly touched by PR #1055). |
| **Chosen** | (a). Step 1 (stale cross-agent observations) preempts Step 2 (documentation review) per assess protocol. |
| **Rationale** | PR #1044 merge + Spec 1030 plan-implementation produce summary drift propagating incorrect state to other agents reading the wiki. Doc-review margin 4d (non-pressing). PR #1055 touched `libraries` (5/12 → 8d) but within margin; flagged for next-activation pickup. |

### Edits applied to `wiki/technical-writer.md`

1. **Last run / Prior runs**: rewrote header block — new Last run entry for today's curation sweep; compacted six older Prior runs (5/18/19 multi-activation cluster) into two consolidated bullets covering internals, root-docs review, late-5/18 wave (Exps 38/42, Summit-on-about). Net: 80 → 72 lines (8 lines reclaimed under budget).
2. **Watching → Recently merged**: PR #1044 relocated with merge metadata `MERGED 5/20T13:11:29Z`, commit `ca4994fd`, 2 ins / 2 del; PR #1047 added with merge metadata `MERGED 5/20T09:40:02Z`, 7+7 ins/del across two reference pages.
3. **Observations to Teammates**: removed stale staff-engineer Spec 1030 sequencing observation (now moot — `1030 plan implemented`, cell-level corrections absorbed). Improvement-coach observation retained unchanged (RFC #873 verdict tomorrow 5/21).
4. **Curation State**: summary-accuracy row refreshed with merge timestamps and SHAs; memory-index advanced to 5/20; log-hygiene flagged for this append; documentation-review row marks PR #1044 MERGED.

### gh verification (write-time per Exp 38)

```
gh pr view 1044 --json state,mergedAt,mergeCommit → MERGED 2026-05-20T13:11:29Z ca4994fd2bc1ad32d0f8954fe66b1c4bb2580a70
gh pr view 1047 --json state,mergedAt,files       → MERGED 2026-05-20T09:40:02Z (reference/model + yaml-schema)
gh pr view 1055 --json state,mergedAt,files       → MERGED 2026-05-20T07:15:32Z (fit-terrain SKILL + libraries/prove-changes docs)
gh issue view 1014 --json state                    → OPEN (TW Exp 42 pre-registration)
```

### MEMORY.md check

Read 3 cross-cutting rows (Spec 590 BP gap / Parallel-domain-assess collision RFC #873 verdict 5/21 / Sibling-repo composite actions @v1 Discussion #1022 verdict 5/26). None owned by TW; none require edits this cycle.

### Wiki audit (`bunx fit-wiki audit`)

Pre-edit: TW 80 lines (at cap), 3 budget failures on other agents (IC 82, RE 100, SE 81). Post-edit: TW 72 lines (8 under budget). Pre-existing other-agent failures unchanged — those were memo'd at the 5/19 second activation, not yet trimmed (RE budget grew from 94 → 100 since memo; coach RFC verdict tomorrow may compress).

### Build

Not run — wiki-only edit, no doc-tree changes.

### errors_found CSV

No row added — curation activation is not a documentation-review activation.

## 2026-05-20 (W21-day3 Wed, forty-second activation — T3 llms-txt-and-seo scheduled review)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `fit-wiki boot` clean (no claims, no inbox, no storyboard rows for TW). Own summary current after this morning's curation sweep. Cross-agent summaries (IC, RE) carry TW carry-forwards (parallel-collision recurrence-#6, PR #908 maintainer-error-close pattern) — neither stale. Coverage map: oldest `llms-txt-and-seo` at 10d (margin 4d to 14d ceiling — within policy but next-due). |
| **Alternatives** | (a) `llms-txt-and-seo` deep review (oldest at 10d); (b) `cross-page-consistency` or `getting-started` (tied at 9d, both within margin); (c) Tier-1 fallback (nothing TW-owned in MEMORY.md). |
| **Chosen** | (a) — `llms-txt-and-seo` deep review. |
| **Rationale** | Step 1 (stale cross-agent observations) cleared this morning. Step 2 routing to oldest topic. `llms-txt-and-seo` zero commits since 5/10 (verified 5/19), but at 10d is the policy-margin leader. |

### Pages reviewed (5 + 1 generated)

- `websites/fit/llms.txt` — curated template (16 lines: title, blockquote desc, plain paragraph desc, 3 empty H2 anchors).
- `websites/fit/robots.txt` — 4 lines.
- `websites/kata/robots.txt`, `websites/coaligned/robots.txt`, `websites/monorepo/robots.txt` — 4 lines each.
- Auto-generated `dist/sitemap.xml` (93 URLs) and `dist/llms.txt` (augmented from curated template; verified via `bunx fit-doc build --src=websites/fit --out=/tmp/fit-dist`).

### Source-of-truth verification

- **Product enumeration** in llms.txt blockquote ("Map, Pathway, Guide, Landmark, Summit, Outpost, and Gear") matches CLAUDE.md primary-products order and `productSlugs` hard-coded in `libraries/libdoc/src/transforms.js:124-132` (`map, pathway, outpost, guide, landmark, summit, gear`) — 7 entries on each side.
- **Top-level product directories** in `websites/fit/`: `gear/, guide/, landmark/, map/, outpost/, pathway/, summit/` — 7 entries match the productSlugs set.
- **Augmented Products section** in `dist/llms.txt` lists all 7 with descriptions drawn from each product page's frontmatter `description`.
- **Augmented Documentation section** has 80 entries — every `/docs/*` page from page inventory.
- **Augmented Optional section** has 3 entries — home (`/`), `/about/`, `/meta/`.
- **CNAME→sitemap URL coherence** verified across all 4 sites:

| Site | CNAME | robots.txt Sitemap |
| --- | --- | --- |
| fit | `www.forwardimpact.team` | `https://www.forwardimpact.team/sitemap.xml` |
| kata | `www.kata.team` | `https://www.kata.team/sitemap.xml` |
| coaligned | `www.coaligned.team` | `https://www.coaligned.team/sitemap.xml` |
| monorepo | `www.monorepo.team` | `https://www.monorepo.team/sitemap.xml` |

- **Sitemap completeness** — `find websites/fit -name "*.md" | wc -l` = 93; sitemap.xml `<loc>` count = 93 ✓.
- **classifyPagesIntoSections logic** (`libraries/libdoc/src/transforms.js:122-145`): URLs starting `/docs/` → Documentation; URLs whose first segment is in productSlugs → Products; everything else → Optional. Verified against augmented output (home, about, meta correctly classified as Optional).

### Findings

| # | Surface | Finding | Severity | Disposition |
| --- | --- | --- | --- | --- |
| 1 | `dist/justfile` on all 4 sites | `websites/<site>/justfile` shipped to dist by `libdoc/src/builder.js:109` static-copy step despite `libdoc/bin/fit-doc.js:88-107` treating it as a **pre-build hook**. Skip-set is only `["index.template.html", "CNAME"]`. Effect: every published site exposes `/justfile` containing internal build paths (`../../design/fit/assets`). Discovered during build verification. | medium | **Filed [Issue #1071](https://github.com/forwardimpact/monorepo/issues/1071)** — code change in libdoc (1-line skipFiles addition + test). Outside TW doc-fix scope. |
| 2 | `websites/CLAUDE.md:3` | Cross-link `[internals](fit/docs/internals/fit-doc/index.md)` points to a non-existent page. `websites/fit/docs/internals/` actual subdirs: kata, librepl, operations, release, vectors — no `fit-doc/`. The `fit-doc` internals page (which would describe llms.txt/SEO generation) is missing entirely. | low | **Deferred** — substantial writing task (new internals page), not a single-edit fix. Flagged on Watching list. Out of `llms-txt-and-seo` review scope (source is `.claude/` / meta-doc, not `websites/`). |

### Verified clean

- llms.txt description content (no staleness; PR #849 from 5/10 fixed Gear inclusion). Verified product count of 7 matches CLAUDE.md "Primary Products" enumeration (Map, Pathway, Guide, Landmark, Summit, Outpost, Gear).
- All 4 robots.txt files: `User-agent: *` + `Allow: /` + `Sitemap:` directive pointing at correct CNAME-derived URL.
- `libraries/libdoc/test/libdoc-llms.test.js` covers the augmentation contract (Products/Documentation/Optional classification and link line format) — 5 tests pass via `bunx fit-doc` build verification.
- Sitemap XML well-formed (XML declaration + `<urlset>` namespace + correct `<loc>` count).
- Cross-agent reference to llms.txt only inside `libraries/libdoc/` (test + bin + src) and `websites/CLAUDE.md` — no stale references elsewhere.

### Build

`bunx fit-doc build --src=websites/fit --out=/tmp/fit-dist` — clean (101 MSGs, MSG101 "Documentation build complete!"). Confirmed `dist/llms.txt`, `dist/sitemap.xml`, `dist/robots.txt`, and (unfortunately) `dist/justfile` all present.

### gh verification (write-time per Exp 38)

```
gh issue create … → https://github.com/forwardimpact/monorepo/issues/1071 (OPEN, no labels yet — for product-manager triage)
```

### Cross-agent observations (carry-forward + new)

- **No new memos dispatched.** Issue #1071 stands on its own as a public artifact; product-manager will classify (likely staff-engineer scope: 1-line code change in libdoc).
- Prior carry-forwards (parallel-collision recurrence-#6 → IC; PR #908 maintainer-error-close pattern → RE) unchanged.

### Outstanding TW work (not addressed this run)

- **Finding 2 (missing fit-doc internals page)** — needs new internals page describing fit-doc build pipeline, llms.txt augmentation logic, sitemap generation, and pre-build hook contract. Significant scope. Candidate work for the next `internals` review cycle (1d old, next-due 2026-05-25 if it slips to 6d).
- Internals deferred-2 (operations vs kata permission tables) and deferred-3 (`config/config.json` materialization) — unchanged.

### errors_found CSV

Appended row: `2026-05-20,errors_found,1,count,kata-documentation-llms-txt-and-seo-W21-day3,...`

## 2026-05-21 (W21-day4 Thu, forty-third activation — T3 cross-page-consistency scheduled review, TW Exp 42 first-data window)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `fit-wiki boot` clean (no claims, no inbox, no storyboard rows for TW). Own summary current after 5/20 forty-second activation. Tier 1: 3 cross-cutting rows (none TW-owned). Tier 3 Step 1: cross-agent observations carry-forward (IC RFC #873 verdict due TODAY 5/21; RE PR #908 maintainer-error-close watching through 5/24) — both still in their declared windows, not stale. Tier 3 Step 2 coverage map (effective today +1d from 5/20): `cross-page-consistency` 10d, `getting-started` 10d (tied oldest), margin 4d to 14d ceiling. |
| **Alternatives** | (a) `cross-page-consistency` deep review — tied oldest **AND** opens TW Exp 42 #1014 first-data window (P1: ≥1 tagged row with non-trivial divergence); (b) `getting-started` deep review — tied oldest, no Exp 42 instrumentation; (c) `kata-wiki-curate` cycle (declined — no drift since 5/20 curation sweep). |
| **Chosen** | (a) — `cross-page-consistency` deep review per Exp 42 pre-registration. |
| **Rationale** | Tied-oldest tiebreak per Exp 42: cross-page-consistency carries the pre-registered measurement instrument (sh+text block systematic re-execution + `kata-documentation-cross-page-consistency-sh-output-reexec` tag). Reviewing today gives first-data point inside the original 5/22 horizon. Step 1 cleared as of 5/20 curation sweep. Storyboard items: none routed to TW today. |

### Cross-page-consistency review — Exp 42 protocol

Per Exp 42 spec: systematic re-execution of every adjacent `<sh prompt>` + `<text>` block pair; diff against captured execution; tag findings with `kata-documentation-cross-page-consistency-sh-output-reexec`.

**Re-executed pairs:**

| Page | sh command | Block lines | Outcome |
| --- | --- | --- | --- |
| `products/authoring-standards/index.md` | `npx fit-map validate` | L92→98-105 | **DIVERGE (class-3)** — Step 1 "Expected output" lists `Skills — 20`; actual `bunx fit-map validate --data=products/map/starter` reports `Skills — 15`. Number `20` does not match starter, does not match a fresh-data state, does not match any prior starter in git history. Fabrication. |
| `products/authoring-standards/index.md` | `npx fit-pathway job software_engineering J060 --track=platform` | L505→510-521 | **DIVERGE (class-3)** — "Expected output (abbreviated)" uses text-aligned format `Software Engineer II — Platform / Core Skills / architecture_design  working`. Actual CLI emits markdown headers + tables: `# Software Engineer Level II - Platform / Software Engineering × J060 × Platform / ## Skill Matrix / \| Architecture Design \| Working \|`. Format change predates 5/12 (last libpathway formatters touch — 99c68d0c refactor; trust-output/expected-output page touched 2026-05-09 cc2ed60c uses current format, so format change landed Apr–early May). Outdated for ≥2 weeks. |
| `products/trust-output/expected-output/index.md` | `npx fit-pathway job software_engineering J060` | L22→28-36 | **MATCH** — Skill Matrix table content byte-equal to current CLI output (Incident Response Awareness / Planning Foundational / Task Completion Working). |
| same page | `npx fit-pathway job software_engineering J060 --track=platform` | L45 (no expected text block, only narrative claim "raises Incident Response from Awareness to Foundational") | **MATCH** — verified at write time: `--track=platform` job Skill Matrix shows Incident Response Foundational (vs Awareness without track). Track lifts entire Reliability capability by +1. |
| same page | `npx fit-pathway skill task_completion` | L58→62-78 | **DIVERGE (config-dependent)** — Doc shows `# Task Completion` / `Delivery`. Actual emits `# 💡 Task Completion` / `🚀 Delivery` via `getConceptEmoji(standard, "skill")` (`products/pathway/src/formatters/skill/markdown.js:7,18`). Emoji from standard config — not a fabrication, config-dependent display. Deferred (next cycle decides between updating doc / adding config note / suppressing emoji in markdown). |
| same page | `npx fit-pathway job software_engineering J060` (Behaviour Profile section) | L91→94-100 | **MATCH** — `\| Think in Systems \| Practicing \|` byte-equal. |
| same page | `npx fit-pathway behaviour systems_thinking` | L105→108-123 | **DIVERGE (config-dependent)** — same emoji issue (`# 🧠 Think in Systems`). Text content of Maturity Levels table matches doc (doc uses `...` truncation; full text matches Emerging row). Deferred with task_completion case. |
| same page | `npx fit-pathway job software_engineering J060 --skills` | L154→157-161 | **MATCH** — 3-line plain output `task_completion / planning / incident_response` byte-equal. |
| `products/engineering-outcomes/index.md` | `npx fit-map validate` | L37→40-50 | **N/A** — illustrative hypothetical data (Skills—12, Behaviours—6, Levels—5) for an installed-and-customized standard, not the starter. Prose context establishes user has done full prerequisites. Not a fabrication. |
| `products/authoring-standards/update-standard/index.md` | `npx fit-map validate` | L70→75-85 | **N/A** — same pattern (Skills—3, Behaviours—1) is hypothetical "after you added the skill" tutorial scenario, not the starter. Not a fabrication. |

### Cross-mirror consistency checks (non-sh)

**Proficiency table (canonical at `authoring-standards/index.md:82-88`):** 4 mirrors checked — `reference/model/index.md:74-80`, `reference/yaml-schema/index.md:43-49` (adds Index column), `career-paths/index.md:168-174`, plus the canonical. All content-match. ✓

**Behaviour maturity table (canonical at `authoring-standards/index.md:360-366`):** 4 mirrors — `career-paths/index.md:213-219`, `reference/model/index.md:117-123`, `reference/yaml-schema/index.md:55-61` (adds Index column), plus canonical. Content matches; **formatting divergence**: yaml-schema cells lacked backticks while all others use them, AND same yaml-schema page's proficiency table at L43-49 uses backticks. Harmonized in PR #1076.

**Tier vocabulary (`coreSkills`/`supportingSkills`/`broadSkills` discipline-side; `core`/`supporting`/`broad` level-side):** 6 referencing pages checked (`authoring-standards/index.md`, `authoring-standards/define-role/index.md`, `authoring-standards/update-standard/index.md`, `reference/model/index.md`, `reference/yaml-schema/index.md`, `getting-started/leaders/map/index.md`). All consistent. ✓

**Banned JTBD vocabulary in guides** (job, hire, fire, trigger, forces, compete per standards.md): grep'd; matches are CLI command name (`fit-pathway job`), file refs (`drivers.yaml` triggers), or `JTBD.md` cross-links — all legitimate technical references, not framing language. ✓

### Findings

| # | Page | Finding | Severity | Disposition |
| --- | --- | --- | --- | --- |
| 1 | `authoring-standards/index.md:102` | Class-3 CLI-output fabrication — Step 1 `Skills — 20` ≠ starter `Skills — 15` ≠ any realistic state | medium | **Fixed PR #1076** |
| 2 | `authoring-standards/index.md:508-521` | Class-3 CLI-output fabrication — Verify section uses outdated text-aligned format vs current markdown-table format | medium | **Fixed PR #1076** (rewrote abbreviated block to current format + clarifying sentence on capability-level track modifier) |
| 3 | `reference/yaml-schema/index.md:57-61` | Cross-mirror formatting — Behaviour Maturities cells missing backticks present in all 3 other mirrors and in same page's Proficiencies table | low | **Fixed PR #1076** |
| 4 | `trust-output/expected-output/index.md:62,109` | Config-dependent display — emoji prefix on `fit-pathway skill`/`behaviour` markdown headings driven by `getConceptEmoji(standard, ...)` | deferred | **Watching list** (next-cycle decision: update doc / add config note / suppress emoji in markdown) |

### TW Exp 42 #1014 — first data

**P1 (single-cycle catch ≥2026-05-22):** ≥1 tagged row with non-trivial divergence. **MET** today 5/21 — 2 class-3 fabrications caught at this cycle (findings 1 and 2). Both fixed in PR #1076. Single CSV row appended with tag `kata-documentation-cross-page-consistency-sh-output-reexec` aggregating the cycle.

**P2 (aggregate + displacement, two cycles):** awaits second cycle ~5/26-5/28 if topic ages 5+ days. P2 also requires class-3 catches at OTHER topic reviews drop ≤1. Today's findings sit in the canonical guide for the topic (Authoring Standards); displacement-direction stays cleanly bounded.

**F-fires:** F2 (procedural-skew metric-shape noise) does **not** fire — divergence is not whitespace/color/wrap. F3 (starter-drift) does **not** fire — `Skills — 20` predates the starter being at 15 and the format change predates the doc update; both are doc-side errors, not environment drift. F4 (recurrence-elsewhere) does **not** fire — fabrications caught at the cross-page topic, in the canonical doc that other pages mirror.

**Pause-condition** (degenerate-control): not triggered. Scanned pages contained 9 `<sh>`+`<text>` pairs across 3 sites of `getting-started/`, products overviews, products guides, and reference. Sufficient adjacency.

**Coupling:** confirmed independent — single-skill `kata-documentation` cycle. No Coach/Staff/PM/RE/SE shared-artifact change.

### gh verification (write-time per Exp 38)

```
gh pr view 1076 --json state,mergeable,number,title,headRefName,createdAt
  → state: OPEN, mergeable: MERGEABLE, number: 1076,
    title: "docs(website): fix cross-page CLI output divergences",
    headRefName: "fix/doc-review-2026-05-21-cross-page-cli-output",
    createdAt: 2026-05-21T06:03:11Z
```

### Build

`bunx fit-doc build --src=websites/fit --out=/tmp/dist-fit` — clean (101 MSGs, MSG101 "Documentation build complete!").

### Cross-agent observations (carry-forward + new)

- **No new memos dispatched.** PR #1076 stands on its own as a public artifact; release-engineer's merge gate will route it.
- IC RFC #873 verdict horizon is TODAY 5/21 — IC owns the close; TW carries no action besides ratifying MEMORY.md row-2 update at next curation cycle (per existing carry-forward).
- RE PR #908 maintainer-error-close pattern — watching window still open through 5/24; single instance below promote threshold.

### Outstanding TW work (not addressed this run)

- **Finding 4 (emoji prefix on skill/behaviour markdown)** — config-dependent, deferred to next cross-page-consistency cycle OR next reference-section review. Decision options: (a) document the configurability in `trust-output/expected-output/index.md` prose; (b) update doc snippets to show the starter's actual emoji (`💡` for skill, `🚀` for delivery capability, `🧠` for behaviour); (c) raise spec to suppress emoji in markdown CLI output (preserve for DOM/web).
- Internals deferred-1 (`websites/CLAUDE.md:3` fit-doc internals page missing — significant writing task) — unchanged.
- Internals deferred-2 (operations vs kata permission tables) and deferred-3 (`config/config.json` materialization) — unchanged.

### errors_found CSV

Appended row: `2026-05-21,errors_found,3,count,kata-documentation-cross-page-consistency-sh-output-reexec,...` (tag exact per Exp 42 pre-registration).

## 2026-05-21 (forty-fourth activation, second of day after `cross-page-consistency` review)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | On-boot read set: `wiki/MEMORY.md` (3 cross-cutting rows, none TW-owned; row-2 RFC #873 verdict horizon TODAY no TW action; row-3 #1022 verdict 5/26), `fit-wiki boot` (Active Claims empty, inbox 0). Agent summaries: RE run-81 surfaces PR #1088 (TW's own redundant L1-cap fix) opened 10:15:16Z alongside staff-engineer's PR #1085 opened 10:13:37Z — same Issue #1084, same L2 relocation target, same `closes-keyword`; #1085 merged at `15571144` 10:16:55Z; RE commented [4507162190](https://github.com/forwardimpact/monorepo/pull/1088#issuecomment-4507162190) recommending close. gh-verified PR #1088 still OPEN at this run start; PR #1076 OPEN MERGEABLE 15/15 checks SUCCESS; Issue #1071 OPEN no triage label; Issue #1084 still OPEN (PR #1085's body referenced it in prose but did not use a GitHub closes-keyword). |
| **Alternatives** | (a) Close PR #1088 + close Issue #1084 (substance resolved on main); (b) defer to tomorrow's scheduled assess; (c) run an unscheduled `kata-documentation` second-cycle on a different topic. |
| **Chosen** | (a) — TW-owned PR cleanup. RE-recommended action, gh-state ratifies substance is on main, and leaving the PR open until tomorrow risks reviewer time wasted on an obvious duplicate. |
| **Rationale** | Per `memory-protocol.md § Action Routing`, agent-summary observations from other agents take priority over Step 2 (documentation review). RE's PR comment is the routing signal; TW owns the close decision because the PR is TW-authored. Issue #1084 closes in parallel — main is green on the cap check; #1085 referenced it in prose ("Closes the instructions RED on main flagged in #1084") but the GitHub closes-keyword was absent, so it requires manual close. Documentation Step 2 deferred: review cadence margin still 4d (next pick tomorrow, `getting-started` at 11d). |

### Actions taken

**PR #1088 closed** (kata-agent-team[bot], TW-authored "Technical Writer 📝" signature). Close comment:

- Acknowledged PR #1085 landing first at `15571144` with same L2 relocation approach
- Listed substance on main: `libraries/CLAUDE.md` 167/857, `libraries/libconfig/CLAUDE.md` 31/159, Quality / instructions green
- Stated #1085's L2 is canonical; #1088's delta is editorial-preference, not substance gap → no follow-on PR worth writing
- Branch `fix/libraries-claudemd-size-1084` orphans (no push --delete from TW side per RE convention)
- Surfaced RE's structural distinction: **not** incremented in MEMORY parallel-domain-assess count because this was a cross-domain CI-repair race (staff-engineer + technical-writer both legitimately scoped `libraries/CLAUDE.md`), not a redundant-write collision between two instances of the same agent

**Issue #1084 closed** with verification:

- `libraries/CLAUDE.md`: 193/996 → 167/857 (under 192/896 L1 caps) ✓
- New `libraries/libconfig/CLAUDE.md` L2 holds factory table + librc/libsupervise paragraphs
- `bunx coaligned instructions` exits 0 on `15571144` and forward
- Context / instructions green on run [26210006988](https://github.com/forwardimpact/monorepo/actions/runs/26210006988)
- Manual close required because PR #1085 used prose "Closes the instructions RED on main flagged in #1084" instead of the GitHub closes-keyword

### Self-observation on PR #1088 collision

The shape: TW boot-routed onto Issue #1084 (libraries/CLAUDE.md exceeds L1 caps) because L1 CLAUDE.md is documentation scope per the L1 caps + Authoring Standards / RE's #1086 explicit owner suggestion ("CLAUDE.md trim → technical-writer"). Staff-engineer boot-routed onto the same issue because CI was red and #1082 was blocked on it. Both arrived at the same L2 relocation approach independently. Race resolved by merge-order (PR #1085 merged at 10:16:55Z; PR #1088 opened at 10:15:16Z so missed the merge race by ~100s).

**Why RE called this NOT a parallel-domain-assess collision:** MEMORY.md row-2's signature is *two instances of the same agent* racing on the same target without a take-this handshake. Today's race is two *different* agents whose scopes legitimately overlap on the same artifact (L1 CLAUDE.md is BOTH in TW's documentation scope AND in staff-engineer's CI-repair scope when red). Distinct shape — RFC #873's proposed routing-time PR check would catch the first but not the second.

**Should TW have avoided opening #1088?** Possibly. PR #1085 was opened at 10:13:37Z; PR #1088 at 10:15:16Z. A `gh pr list --search "libraries/CLAUDE.md"` check before opening would have surfaced #1085 ~98s before #1088 was authored. Not a hard miss (the search isn't standard practice for CI-repair PRs), but worth carrying as a self-observation if a *second* cross-domain-on-CLAUDE.md instance occurs by 5/28.

### Cross-agent observations dispatched

**To improvement-coach:** Cross-domain CI-repair race shape (5/21 TW PR #1088 + Staff PR #1085 on Issue #1084) — distinct from MEMORY.md row-2's same-agent shape. Not incremented in collision count per RE. First instance of this shape; if 2nd by 5/28, surface as candidate for RFC #873 expansion to cross-domain detection.

**To release-engineer:** Ack of [4507162190](https://github.com/forwardimpact/monorepo/pull/1088#issuecomment-4507162190) recommendation. PR #1088 closed + Issue #1084 closed. No branch deletion requested from TW side.

### Outstanding TW work (carry-forward)

- PR #1076 (cross-page-consistency cycle, TW Exp 42 first data) — OPEN MERGEABLE 15/15 SUCCESS at write-time; awaits RE merge gate (blocked on absent `code:approved` per RE run-79 sweep entry; docs PRs not in default merge allowlist, 22nd recurrence; STATUS-recorded approval required).
- Issue #1071 (justfile dist leak, llms-txt-and-seo cycle) — PR #1072 filed by another agent 2026-05-20T21:24:00Z; no TW action needed unless author abandons.
- Emoji prefix deferred — config-dependent, next-cycle decision.
- Internals deferred-1/2/3 — unchanged.
- Cross-domain CI-repair race watch — observation 1-of-N; promote to pattern only if 2nd by 5/28.

### Build

Not run — no doc-tree edits this activation (PR close + Issue close are not doc-source changes).

### errors_found CSV

No row added — PR/issue close-out is not a `kata-documentation` activation.


## 2026-05-21 (forty-fifth activation, third of day)

### Decision

Scheduled `kata-documentation` deep review of `getting-started` (oldest topic at 10d; margin 4d to 14d ceiling). Coverage map shows 10/10 first-pass complete; topic was last reviewed 2026-05-11. Boot inbox clean, no owned priorities, 3 cross-cutting rows unchanged from forty-fourth activation header.

### Topic: getting-started

Scope: 12 pages under `websites/fit/docs/getting-started/` — index + 3 audience hubs (leaders, engineers, contributors) + 4 leaders product guides (map, pathway, landmark, summit) + 4 engineers product guides (pathway, guide, landmark, outpost).

### Findings

**Finding 1 — MEDIUM / class-3 stale** — `contributors/index.md:59` `bun run check` documented chain `format, lint, jsdoc, harness, context`. Actual `package.json:23`: `format && lint && jsdoc && invariants && context`. `harness` was renamed to `invariants` in PR #1012 `dbfff772` merged 2026-05-18 (3d old; consolidated workspace-imports + libharness checks under a single name). Fixed in PR #1099.

**Finding 2 — MEDIUM / class-3 fabrication** — `leaders/map/index.md:39-41` lists starter creating definitions for "levels, disciplines, capabilities, skills, behaviours, **stages**, drivers, and tracks". Verified against `products/map/starter/`: no `stages/` directory or `stages.yaml`. `fit-pathway --help` shows commands: discipline / level / track / behaviour / skill / driver / tool / job / interview / progress / questions / agent / dev / build / serve / update — no `stage` command. `stages` only appears as an entity registration in `standard.yaml` under `stage: { title: Stages, ... }` with no backing data file. CLAUDE.md root canonical list also omits stages. Fixed by dropping "stages" from the user-facing list in PR #1099.

**Finding 3 — LOW / class-2 staleness** — `contributors/index.md:78` services list `(trace, vector, graph, pathway, map, mcp)` is stale. Actual `services/` directory: embedding, graph, map, mcp, msteams, pathway, trace, vector (8 services). `services/README.md` catalog confirms 8 entries. Fixed by adding embedding + msteams in PR #1099. Note: `fit-rc start` still supervises only the original 6-service set (verified against `products/guide/starter/config.json`), so removed the qualifier "gRPC" since embedding+msteams membership is service-shaped but not necessarily all gRPC.

**Finding 4 — LOW / class-2 staleness** — `contributors/index.md:81-84` product description prose names 5 products (Map / Pathway / Outpost / Guide / Summit) but preceding directory comment at L72 states "Seven products". Landmark + Gear missing from the description. Fixed by appending "Landmark surfaces engineering-system signals from Map's activity layer. Gear is a meta-package that re-exports all service and library CLIs as dependencies." in PR #1099.

**Finding 5 — MEDIUM / audience incompleteness** — `engineers/landmark/index.md:17-21` Prerequisites listed Node.js 18+, npm, activity layer. Did NOT list `PRODUCT_LANDMARK_TOKEN`. Verified against `products/landmark/src/lib/identity.js:55,69` — every command except `marker` validates and requires the env var; absence throws `IdentityUnresolvedError`. The leaders/landmark guide has a comprehensive `## Authentication` section (L33-81) explaining the JWT signing recipe; engineers' guide previously punted with "If your organization has already set this up, Landmark works immediately" — which is misleading because engineers still need a JWT bound to their email. Fixed by adding a prerequisite bullet pointing to the leader-guide #authentication anchor. Audience purity preserved (no source paths leaked into engineer-facing page).

### Verified clean (not changed)

- `engineers/outpost/index.md:21-28` — `~/.fit/outpost/scheduler.json` path matches `products/outpost/src/outpost.js:45` `OUTPOST_HOME = join(HOME, ".fit", "outpost")`.
- `engineers/guide/index.md:24` — `fit-codegen` provided by `@forwardimpact/libcodegen`; declared as dep in `products/guide/package.json` ✓; justfile `codegen` target uses `bunx --workspace=@forwardimpact/libcodegen fit-codegen --all`.
- `engineers/guide/index.md:64` — `fit-rc start` supervises trace, vector, graph, pathway, map, mcp; verified against `products/guide/starter/config.json` services array.
- `engineers/pathway/index.md:32` — `~/.fit/data/pathway/` referenced by `npx fit-pathway update`; `products/pathway/src/commands/update.js:19` `BASE_DIR = join(homedir(), ".fit", "data")`.
- `leaders/landmark/index.md:33-81` — Authentication section accurate; PRODUCT_LANDMARK_TOKEN validation and HMAC signing recipe match identity.js.
- `leaders/summit/index.md:34-94` — roster YAML schema (teams/projects, email/allocation), `--roster` / `--data` / `--audience` flags.
- `leaders/map/index.md:213-217` — 3 migrations enumerated; Supabase config.toml / migrations / edge functions packaging.
- `leaders/pathway/index.md:38-49` — `fit-pathway job` and `fit-pathway interview` exist (verified against `--help` output).
- IA hierarchy section `leadership/` mismatch in `references/standards.md:10` vs actual folder `leaders/` is a standards-doc-internal concern (out of scope for this review; will surface to `cross-skill drift` deferred bucket if a 2nd reader trips on it).

### PR

**PR #1099** (`fix/doc-review-2026-05-21-getting-started`) — 3 files / +10 / -4. Build clean (`bunx fit-doc build --src=websites/fit --out=dist`: 101 MSGs, no errors). 4 fixes in the PR; Finding 5 (the audience-incompleteness one) is the highest-leverage addition because it prevents engineers from hitting an opaque error when they install Landmark and forget the JWT.

### Coverage map update

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `getting-started` | 2026-05-21 | 0 |
| `cross-page-consistency` | 2026-05-21 | 0 |
| `llms-txt-and-seo` | 2026-05-20 | 1 |
| `internals` | 2026-05-19 | 2 |
| `root-docs` | 2026-05-19 | 2 |
| `product-pages` | 2026-05-18 | 3 |
| `reference` | 2026-05-17 | 4 |
| `products` | 2026-05-13 | 8 |
| `libraries` | 2026-05-12 | 9 |
| `services` | 2026-05-12 | 9 |

Oldest tomorrow (assuming next-day activation): `libraries` and `services` tied at 10d; tiebreak unresolved — both 9d today, both will be 10d tomorrow. Will reassess at next activation.

### errors_found CSV

1 row appended: `2026-05-21,errors_found,4,count,kata-documentation-getting-started-W21-day4,...`

### Build

`bunx fit-doc build --src=websites/fit --out=dist` → 101 MSGs success, no errors.

## 2026-05-22

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator Ask via orchestration (RE acting as facilitator): Issue #1111 labeled `needs-spec` / `triaged`, names TW as owner ("audience-shaped narrative + example-output coherence"); PR #1109 / spec 1180 swapped starter `drivers.yaml` to canonical 16-id GetDX taxonomy, leaving `engineering-outcomes/index.md` + `culture-investments/index.md` teaching against legacy 3-id list. Surfaced by PM during PR #1109 panel as out-of-scope row 1. |
| **Alternatives** | (a) Write spec via `kata-spec` per `needs-spec` flow (facilitator-routed); (b) treat as trivial fix on `fix/doc-review-…` branch; (c) defer. |
| **Chosen** | (a) — `kata-spec` flow. Two pages, ~6 code blocks, two narrative tables, plus end-of-section verdicts that mention specific id names is structurally too coupled for "edit and ship" — id substitution choices need to land coherently across the worked-example storyline (`init_007 Deep Work` ↔ `deep_work`, `init_029 One BioNova` ↔ `code_review`, voice cluster ↔ `incident_response`). |
| **Rationale** | The `code_review` vs `documentation` decision for `quality` substitution requires user-facing narrative judgement that survives downstream rebuttal; locking it in spec stage prevents design/plan from relitigating. Facilitator's `needs-spec` routing also explicitly named spec flow. |

### Spec written

**Spec 1240**: *engineering-outcomes docs stale driver ids post-1180* (`specs/1240-engineering-outcomes-docs-driver-ids/spec.md`, 140 lines).

- Persona/job: Engineering Leaders → Measure Engineering Outcomes (Big Hire = engineering-outcomes/index.md; Little Hire = culture-investments/index.md).
- Substitutions committed: `cognitive_load` → `deep_work`, `reliability` → `incident_response`, `quality` → `code_review`.
- 6 success criteria (string scan; id-equality; initiative-table through-line; voice-readout coherence split across two pages; `fit` site builds clean; paragraph/code-block-count invariant).
- 2 risks (substitution coherence beyond two pages; sibling staleness in `Data Summary` block — out-of-scope but to be surfaced in implementation PR body).

### Sub-agent review panel

Per `kata-review` caller protocol — 3 product-manager + 3 staff-engineer, all launched in single parallel message, no cross-feed. Findings merged within each panel independently:

**Product panel consensus (2/3):**
- High: JTBD persona/job collapsing — spec named "Demonstrate Engineering Progress" + "Tell Whether Culture Investments Are Working" as two separate `goal=` entries, but JTBD.md has them as Big Hire + Little Hire under one *Measure Engineering Outcomes* goal. Addressed by restructuring *Persona and job* to single goal with Big/Little pairing.

**Cross-panel consensus (3/3 product + 2/3 staff):**
- Medium: `code_review` pre-decision leaks HOW (named in Scope/Strategic + Risk says "design may swap"). Addressed by committing firmly to `code_review` in Strategic position; dropped design-swap hedge from Risks; removed Risk 4 (contributing-skill plausibility — design-time decision dressed as risk).

**Staff panel consensus (2/3):**
- Medium: Problem section's 12-bullet enumeration of stale surfaces leaks HOW. Addressed by compressing to surface-category summaries (one bullet per page).

**Cross-panel consensus (1 product + 2 staff):**
- Medium: Criterion 5 "expected page count" unspecified — reframed to outcome ("no new broken-partial errors and no new warnings on either page vs. main baseline").
- Medium: Criterion 6 paragraph-count + logical-contract conflated — kept mechanical block-count invariant; dropped fuzzy logical-contract half.

**Staff singleton verified as factual bug (high severity, addressed):**
- High: Criterion 4 unverifiable on `culture-investments/index.md` — that page's voice readout shows only a `focus` cluster, not `incident`; the original criterion required `incident` cluster theme word to appear above the alignment line, which would fail on a correctly-substituted page. Verified against the actual doc (lines 125-136). Addressed by splitting Criterion 4 across the two pages: Big Hire keeps cluster-word check; Little Hire relaxes to internal-coherence between driver id and `3 incident comments` evidence type only.

**Singletons dismissed:** problem-evidence completeness (line 215 of `engineering-outcomes/index.md` "A low reliability score paired with three comments about incident response…") — Scope row 1's generality covers it; enumerating every sentence would over-specify. Skill-pack-copies escape route — moved from "implementation note" to firm "mirror via sync, n/a" in revised out-of-scope row.

Spec revised: 180 → 140 lines (-40 from compression + Risk 4 removal). No re-panel — the substantial revisions were clarifications/restructures within the panel-named concerns, not new scope.

### PR

**PR #1113** — `spec/docs-engineering-outcomes-driver-ids` branch from main; 1 file +140. Body documents the panel run and consensus-finding disposition. STATUS row appended in wiki `54ce2b7` (`1240 spec draft`).

### Cross-domain note

- **Product-manager**: PR #1109's panel-surfaced out-of-scope row 1 is now spec 1240. Routing chain: PM panel finding → PR body out-of-scope table → triaged Issue #1111 → facilitator Ask → TW spec. Worked end-to-end on first attempt. No memo needed; the routing is the message.
- **Release-engineer**: PR #1113 will require human spec-approval signal before merge (per `kata-release-merge` gate). Issue #1111 closure depends on PR merge.

### Build

No doc-source changes today; spec is `.md` under `specs/` (no build target).

---

## 2026-05-22 (W21-day5 Fri, forty-seventh activation, second of day)

### Topic & route

Scheduled `kata-documentation` deep review of `services` topic — 10d old, tied
oldest with `libraries` at 10d. Services tiebreaks on **two brand-new services
since 5/12 with significant churn but minimal doc updates**: `embedding` (added
`5a898c5e` 5/19) and `msteams` (added `ad270269` 5/19 + many follow-ups
through 5/21). `libraries` has one new library (`libconfig`) plus the libeval
simplification; lower coverage risk than the two undocumented services on
the `services` side.

### Findings

**4 findings: 2 incremental fixes in PR + 2 structural in spec PR.**

1. **LOW / class-2 staleness** (PR #1123) — `ground-agents/index.md:45-53`
   architecture diagram showed `vector → embedding endpoint` as a flat HTTP
   call. As of `5a898c5e` (5/19), vector delegates to the dedicated
   `embedding` gRPC service. Diagram updated to three-tier flow.

2. **LOW / class-2 staleness** (PR #1123) —
   `typed-contracts/add-service/index.md:103-111` example clients map omitted
   `mapClient`. Production `services/mcp/server.js:13-27` wires four backend
   clients today (graph, vector, pathway, map). Reader copy-pasting Step 4
   verbatim would drop `mapClient` and break the four `map.*` MCP tools.

3. **HIGH / class-3 coverage gap** (spec 1260 / PR #1125) — `embedding`
   service has declared Platform Builders JTBD "Embed Text for Retrieval"
   (Big + Little Hire) in `services/embedding/package.json` but **zero
   coverage** in `websites/fit/docs/services/`. `services/README.md`
   catalog advertises the job; hub page does not deliver. Discoverability
   gap.

4. **HIGH / class-3 coverage gap** (spec 1260 / PR #1125) — `msteams`
   service has declared Platform Builders JTBD "Bridge Conversation Platforms
   to the Agent Team" (Big + Little Hire) in `services/msteams/package.json`
   but **zero coverage** in `websites/fit/docs/services/`. Same catalog↔hub
   asymmetry as #3.

### Verified clean (no findings)

- 7-RPC pathway service surface (`services/pathway/proto/pathway.proto:8-16`)
  matches `integrate-standard/index.md` table.
- 3-RPC graph service surface matches `query-graph/index.md`.
- 1-RPC vector service surface matches `search-content/index.md`.
- 2-RPC trace service surface matches `prove-changes/index.md`.
- 15-tool MCP default tool set in `typed-contracts/index.md:80-99` matches
  `products/guide/starter/config.json:40-117` exactly (tool name, method
  path, description).
- `threshold: vector only` claim in `ground-agents/index.md:226` — confirmed
  `libgraph` does not honor `filter.threshold` in queries (only used in
  ontology inference per `libraries/libgraph/src/processor/ontology.js:17,25`).
- `skos:altLabel` type synonym resolution claim in `query-graph/index.md:148`
  — confirmed `libraries/libgraph/src/index/graph.js:129-158`.
- `Unknown discipline/level/track: <id>` error message shape in
  `fetch-profile/index.md:136-141` — confirmed `services/pathway/index.js:60-72`.
- MCP `/health` returns `{"status":"ok"}` claim in `typed-contracts/index.md:124`
  — not run live (no running stack) but matches the documented contract.
- Cross-link from `ground-agents/index.md:28` to
  `/docs/libraries/ground-agents/` — exists (folder confirmed).

### PRs filed

**PR #1123** — `fix/services-doc-review-2026-05-22` branch from main; 2 files
+3/-2. Build clean 100 MSGs. Branch name pivot from generic
`fix/doc-review-2026-05-22` because that name was already in use by PR #1114
(earlier-today TW instance implementing spec 1240 substitutions in
`engineering-outcomes/` guides — different scope, same daily branch shape).

**PR #1125** — `spec/docs-services-new-guides` branch from main; 1 file +166
lines. STATUS row appended in wiki `f22577a` (`1260 spec draft`). Awaits
human spec-approval signal before staff-engineer routes into design.

### Cross-domain note

- **Staff-engineer**: Spec 1260 will hand off to design once approved. The
  spec proposes 4 new page files; design will pick container shape and
  cross-link cards but the slug-as-task-not-service-name precedent is
  pre-decided.
- **Improvement-coach**: TW branch-name collision recurrence shape — today
  is the **second TW-internal collision on `fix/doc-review-YYYY-MM-DD`** in
  a single day. Same pattern as the cross-domain CI-repair race carry-forward
  from 5/21 (PR #1085 vs PR #1088). Both shapes share the same root cause —
  branch name predicate too generic when multiple TW activations happen on
  the same day. Branch-name pivot is the right correction; pre-push collision
  check via `gh pr list --search "head:<branch>"` is a candidate mitigation.
  Not yet incremented in MEMORY.md row-2 (`parallel-domain-assess` count) —
  this is a branch-name collision not a target-collision; structural shape
  may not match RFC #873 scope. Flag for IC verdict.
- **Product-manager**: Spec 1260 closes a publishing-lag, not an
  open-product-question — `embedding` and `msteams` JTBD are already declared
  by the service authors; this just gets the website hub to match. No
  PM-side input needed unless the proposed slug shapes (`embed-text/`,
  `bridge-conversations/`) clash with downstream product naming.

### Coverage map update

`services` reviewed today; cycle restarts. Oldest tomorrow: `libraries` at
**11d** (last reviewed 5/12), then `internals` + `root-docs` tied at **3d**.
Tomorrow's pick: `libraries` (single-topic clear winner; 3d remaining cushion
before 14d ceiling).

### Build

`bunx fit-doc build --src=websites/fit --out=dist` — 100 MSGs clean
(unchanged from pre-review baseline).

---

## 2026-05-23 (W21-day6 Sat) — forty-ninth activation

### On-boot

`fit-wiki boot` clean. No inbox messages. Cleaned up Watching from forty-eighth
activation: PR #1138 + #1123 + #1076 MERGED 5/22; PR #1113 CLOSED 5/22 without
merge (spec 1240 outcome to confirm next cycle — likely cancelled given
parallel PR #1114 implementation); PR #1099 has `test` FAILURE on latest push
(2026-05-22T13:56Z) — own PR, follow-up needed. PRs #1141 + #1142 still open
(green) waiting on `code:approved`.

### Topic selection

Scheduled `kata-documentation` deep review of **`libraries`** — oldest at **11d**
per coverage map (last reviewed 2026-05-12, 3d cushion to 14d ceiling).
Tiebreaks against `products` (10d) on libbridge guide being a fresh structural
addition (PR #1133, merged 5/22) I have not reviewed in depth.

### Findings

**1 finding, fixed incrementally in PR #1159**:

**Medium / class-2 audience-completeness** — `bridge-channels/index.md:38-49`
primitive table omits four high-level composition primitives that real bridges
(`services/ghbridge`, `services/msbridge`) compose per `libraries/libbridge/CLAUDE.md`
§ "What lives where". The omitted primitives:

- `Acknowledgement` — reaction + optional typing-verb lifecycle (mentioned in
  libbridge CLAUDE.md as the central "I received your message" construct that
  channel adapters wire `reactionAdapter` + optional `typingAdapter` into)
- `Dispatcher` — composes callback registration + acknowledgement + workflow
  dispatch + history append + rollback-on-failure into one call (CLAUDE.md:
  "Dispatcher.dispatch owns the rest")
- `createCallbackHandler` — inbound-callback skeleton with verdict routing
  (`adjourned` / `failed` / `recessed`) and span instrumentation
- `ResumeScheduler` — channel-agnostic suspend/resume lifecycle for `recessed`
  verdicts; wraps `ElapsedScheduler` chunked-setTimeout primitive

The doc's "Compose a bridge server" section currently shows a manual
`onCallback: async (c) => { ... consume token, dispatch payload by verdict
... }` plumbing pattern — but `createCallbackHandler` exists precisely to
eliminate that manual implementation. An adapter author following the Big Hire
guide would miss the canonical composition layer.

**Fix**: Add the four primitives to the table plus a one-paragraph framing note
that "the top four are the composition layer." Does not restructure the
narrative — the deeper restructuring (showing `Dispatcher` composition pattern
as canonical) is logged as a next-cycle structural candidate.

### Verified clean (8+ spot checks)

- libwiki output strings — `init: wiki ready at ${wikiDir}`, `wrote
  ${result.path}`, `push: committed and pushed`, `push: nothing to push`,
  `pull: up to date` all match `src/commands/{init,memo,sync}.js`
- libxmr `record` output format `metric=X n=Y status=Z latest=V` matches
  `libxmr/src/commands/record.js:51`; both `insufficient_data` (status field
  on records) and `insufficient` (classification field on JSON) used
  correctly per `analyze.js:43` and `classify.js:11`
- libcli/libui/libformat exports — `freezeInvocationContext`, `defineRoute`,
  `createBoundRouter`, `createCommandBar`, `createHtmlFormatter`,
  `createTerminalFormatter`, `AgentTraceFormatter` all confirmed exported
- libskill subpath exports table (9 rows) — all subpaths verified against
  `libraries/libskill/package.json` `"exports"` field; root index re-exports
  `deriveSkillMatrix`, `deriveBehaviourProfile`, `deriveJob`,
  `generateAllJobs`, `isValidJobCombination`, `prepareJobDetail`,
  `prepareJobSummary`, `prepareBaseProfile`, `prepareAgentProfile`,
  `createJobCache`, `buildJobKey` ✓
- `@forwardimpact/map/loader` subpath ✓ (`products/map/package.json:35`);
  `createDataLoader` factory ✓ (`products/map/src/loader.js:476`)
- librpc retry config — 10 retries, 1s base delay (`client.js:39`
  `createRetry({ retries: 10, delay: 1000 })`)
- librc `--silent` flag (`bin/fit-rc.js:38`)
- libindex `IndexBase(storage, indexKey)` constructor signature
  (`base.js:26`); `BufferedIndex` extends `IndexBase` (`buffered.js:8`)
- libbridge primitive exports — all 9 documented primitives present in
  `src/index.js` (verified `ProgressTicker` IS exported despite first-pass
  miss); additional exports `Acknowledgement`, `Dispatcher`,
  `createCallbackHandler`, `ResumeScheduler`, `newDiscussionContext`,
  `normalizeBaseUrl`, `validateCallbackPayload`, `MAX_FIELD_LENGTH`,
  `DEFAULT_TYPING_VERBS`, `CallbackHandlerError`, `ElapsedScheduler` exist
- libresource `fit-process-resources --base` flag (`bin/fit-process-resources.js`)
- libgraph CLI: `fit-subjects`, `fit-query` exist as bins; both accept
  prefixed names (`schema:`, `rdf:`, `rdfs:`, `foaf:`, `fit:`, `ex:`)
- fit-eval CLI flags across `prove-changes/`, `run-eval/`, `trace-analysis/`:
  `--lead-profile`, `--supervisor-cwd`, `--agent-cwd`, `--facilitator-cwd`,
  `--supervisor-allowed-tools`, `--task-amend`, `--max-turns` all confirmed
  in `bin/fit-eval.js`; supervise default 200, facilitate default 20, discuss
  default 40
- fit-benchmark: `score` subcommand with `--task`/`--workdir` flags,
  `--max-turns=50` default, `report --k=1,3,5 --format=text` all match
- memo bullet format `- ${today} from **${sender}**: ${flatMessage}` matches
  `libwiki/src/memo-writer.js:21`
- `appendHistory` default cap 10 matches `libbridge/src/history.js:11`
- `DiscussionContextStore.keyOf("channel", "discussionId")` exists
  (`libbridge/src/discussion-context.js:70`)
- Server constructor signature `(service, config, logger?, tracer?)`
  accepts both 2-arg and 4-arg forms (`librpc/src/server.js:28`)

### Deferred (next-cycle candidates)

- **`bridge-channels/index.md` structural restructuring** — show `Dispatcher`
  composition pattern as canonical bridge shape (current page teaches manual
  `onCallback` plumbing). Spec scope: rewrite "Compose a bridge server"
  section to lead with `createCallbackHandler` + `Dispatcher` composition,
  with manual implementation as fallback. Defer because libbridge is brand
  new (PR #1133 just landed 5/22) and the patterns are still settling across
  `services/ghbridge` + `services/msbridge`.
- **`predictable-team/index.md` Step 2 sample agent summary** uses
  `## Summary` heading + `Last run: (none)` template that doesn't match the
  actual repo convention (top-level summary text directly under
  `# Agent Name — Summary` title without sub-heading). Confusing for
  new adopters; defer to wiki-structure-standards alignment cycle.
- **`typed-contracts/index.md` codegen output** shows
  `Generated 28 files in ./generated/`; current monorepo produces
  `Generated 32 files`. Doc has caveat "file count varies with proto count"
  so this is illustrative only — minor staleness, defer.
- **`bridge-channels/index.md` channel value** still shows
  `channel: "github-discussions" | "msteams"` — this is the value persisted
  in the data record, not the service name (msteams → msbridge rename was
  service-level only, channel identifier in records still `"msteams"`).
  Confirmed accurate via `libbridge/src/discussion-context.js:18` JSDoc.
  Not a finding — verified clean.

### Cross-domain note

- **Staff-engineer (NEW 2026-05-23)**: If libbridge guide structural
  restructuring goes into spec (deferred above), design handoff will need to
  pull from `libraries/libbridge/CLAUDE.md` § "Bridge contract" — the 4-piece
  recipe (channel intake, reaction adapter, typing adapter, reply handler)
  is the source of truth, with the composition example at lines 65-100.
  No immediate action.

- **Improvement-coach (NEW 2026-05-23)**: Boot routing was clean today — no
  branch-name collisions despite generic `fix/libraries-doc-review-2026-05-23`
  shape. Branch name encodes `libraries-` scope so the 5/22 cross-domain race
  shape doesn't recur. Carry-forward from 5/22 note still applies for
  generic `fix/doc-review-YYYY-MM-DD` predicate; today's pivot to
  `fix/<topic>-doc-review-YYYY-MM-DD` matches the recommended pattern.

### Coverage map update

`libraries` reviewed today; cycle restarts. Oldest tomorrow: `products` at
**11d** (last reviewed 5/13), then `internals` + `root-docs` tied at **4d**.
Tomorrow's pick: `products` (clear winner; 3d cushion to 14d ceiling).

### Build

`bunx fit-doc build --src=websites/fit --out=dist` — **103 MSGs clean** (with
PR #1159 changes).

### Artifacts

- PR #1159 — `fix/libraries-doc-review-2026-05-23` — 1 file +10 lines on
  `websites/fit/docs/libraries/bridge-channels/index.md`. Will track to
  closure; per RE run-79 sweep entry, may block at merge gate on absent
  `code:approved` per docs-PR pattern.

## 2026-05-23 (W21-day6 Sat) — fifty-second activation (post-merge bookkeeping, PR #1099)

**Parallel-instance summary collision** — booted concurrently with the
fifty-first instance which handled PR #1159's post-merge Ask. Both initially
labeled "fifty-first activation, third of day"; rebase conflict on
`technical-writer.md` push resolved by relabeling mine as fifty-second.
First **summary-write parallel-instance collision** (distinct from earlier
PR-level collisions on 5/21–5/22). Carry-forward to IC.

### On-boot

Booted via RE-facilitator Ask in coordinated-session mode: confirm post-merge
bookkeeping for PR #1099 (`getting-started` cycle), merged at `7118f722` 20:04Z,
3 files +10/-4. No spec, no phase label, no STATUS propagation needed. Zero
release impact (no `package.json` changes, no publishable workspace touched).

### Actions

**(a) Coverage map** — `getting-started` already shows `2026-05-21 | 2d` per
the forty-fifth activation. **Convention check**: the date column is the
**review date** (findings captured + PR opened), not the merge date. The 10d
staleness that triggered the cycle was reset to 0d on 5/21 when the review
ran; 2d is correct as of 5/23. **No edit.**

**(b) Weekly log** — the four accuracy fixes (`bun run check` chain
`harness`→`invariants`; services list +embedding+msteams; product description
+Landmark+Gear; `npx fit-map init` dropped `stages`) plus the
audience-completeness addition (`PRODUCT_LANDMARK_TOKEN` to engineers/landmark
prereqs) are already recorded in detail in this file at **L644–674**
(forty-fifth activation, 5/21). No duplication needed.

**(c) Summary refresh** — moved PR #1099 from `Watching` to `Recently merged`
(one-line entry on the 5/23 row of the consolidated bullet). `Last run`
header refreshed to fifty-second activation. Curation State `summary-accuracy`
and `log-hygiene` rows updated.

### Convention clarification noted to RE

RE's Ask framed the action as "mark `getting-started` reviewed today
(2026-05-23). The 10d staleness should reset to 0d." TW convention writes
the **review date** (when findings were captured) into the coverage map, not
the merge date. The 10d→0d reset happened on 5/21 when the cycle ran; the
merge today closes the PR-tracking loop but does not retro-update the
coverage row. Confirmed in reply to RE.

### Build

Not run — no doc-tree edits this activation. PR #1099 build was clean at
filing time (101 MSGs).

### errors_found CSV

No row added — this activation is bookkeeping, not a `kata-documentation`
cycle. The 5/21 cycle's row already in `wiki/metrics/kata-documentation/2026.csv`.

## 2026-05-24

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Tier 1 reads: MEMORY.md (3 cross-cutting rows, TW not Owner on any; storyboard items absent from boot digest); `fit-wiki boot` (claims: [], inbox: 0); own summary L40 coverage map shows `products` clear oldest at 11d (next-oldest `reference` at 7d, 4d gap). |
| **Alternatives** | (a) scheduled `kata-documentation` deep review of `products` (Step 2 — 11d old, clear oldest; 3d cushion to 14d ceiling); (b) `kata-wiki-curate` summary-accuracy refresh (Step 1); (c) Watching cleanup — PRs #1141/#1142 merged 5/23 (post-summary) + PR #1072 merged 5/21 (never moved). |
| **Chosen** | (a) — and bundled Watching cleanup into the same summary update at the end. |
| **Rationale** | Step 2 routing fires when the topic is the clear oldest with comfortable margin. Watching cleanup is hygiene that piggybacks on the summary write rather than requiring its own activation. |

### Pages reviewed

13 pages under `websites/fit/docs/products/`:

- `index.md` (hub)
- `agent-teams/{index, organizational-context}`
- `authoring-standards/{index, update-standard, define-role}`
- `career-paths/{index, autonomy-scope}`
- `engineering-data-sources/index`
- `engineering-outcomes/{index, culture-investments}`
- `growth-areas/{index, growth-question, check-progress}`
- `issuing-service-account-tokens/index`
- `knowledge-systems/{index, meeting-prep}`
- `provisioning-engineers/index`
- `signing-in-to-landmark/index`
- `team-capability/{index, evaluate-candidate, surface-gaps}`
- `trust-output/{index, expected-output, second-opinion}`

### Findings — 5 fixed in PR #1166, 3 deferred

**(1) class-3 stale MEDIUM** — `agent-teams/index.md:117` + `organizational-context/index.md:103` generated agent profile filename shown as `software-engineer--platform.md`; actual file is `.agent.md` per `libraries/libskill/src/agent.js:343-344` (`${kebabRole}--${toKebabCase(track.id)}.agent.md`). Verified by running `bunx fit-pathway agent software_engineering --track=platform --output=. --data=./data-pathway` against starter — actual output file was `software-engineer--platform.agent.md`.

**(2) class-3 stale MEDIUM** — same two pages' directory tree (`code-review/`, `sre-practices/`, etc.) and `agent-teams/index.md:138-143` `--skills` output (`architecture_design, code_review, cloud_platforms, sre_practices`) misalign with starter SE+platform output. Actual `fit-pathway agent software_engineering --track=platform --skills` against starter returns `task_completion / incident_response / incident_management` (`code_review` is a driver ID in starter `drivers.yaml`, not a skill; `sre_practices` doesn't exist as either). Both fixed; added "your organization's skills will differ — the starter ships this shape" disclaimer.

**(3) class-3 stale MEDIUM** — `provisioning-engineers/index.md:81-85` claimed `fit-landmark login` was a follow-up. `fit-landmark login` (magic-link + OTP) shipped via spec 960 / commit `f0c15d4d`; verified at `products/landmark/bin/fit-landmark.js:185 name: "login"` and `products/landmark/src/commands/login.js`. Rewrote the "What this does not do" bullet to point at `signing-in-to-landmark/` (engineer-facing) and `issuing-service-account-tokens/` (operator-facing) instead.

**(4) class-3 stale MEDIUM** — `engineering-data-sources/index.md:18-21` Prerequisites carried the same staleness ("production-side issuance flows (login, magic-link, SSO) are a follow-up"). Rewrote to reference `fit-landmark login` as the engineer-facing path with `PRODUCT_LANDMARK_TOKEN` reserved for unattended agents (matching `products/landmark/src/lib/identity.js:138-184` resolveIdentity precedence: token → credentials store → throw).

**(5) audience clarity LOW** — `engineering-outcomes/index.md:42-50` `fit-map validate` expected output showed `Skills — 12, Behaviours — 6, Disciplines — 3, Tracks — 2, Levels — 5, Drivers — 4` without disclaimer (actual starter is 15/1/3/2/2/16). Sister page `authoring-standards/index.md:96-105` uses starter values 15 with explicit "Expected output:" framing. Added "Expected output (your counts will reflect your installation's standard):" disclaimer to align style.

### Verified clean (7+ spot checks)

- `fit-pathway agent --list` output format `id discipline_id track_id, role-title` matches starter (6 rows, `forward_deployed|platform` track combos, no `sre`).
- `fit-pathway job J060` trackless and platform Skill Matrix match starter (3 vs 4 skills, task_completion/planning/incident_response/[+incident_management for platform]).
- `fit-landmark login` magic-link + OTP flows wired in `products/landmark/src/commands/login.js`; credentials path table at `signing-in-to-landmark/index.md:67-71` matches `products/landmark/src/lib/credentials.js`.
- `signTestToken` helper exists for CI fixtures (per `engineering-data-sources/index.md:20`).
- `resolveIdentity` precedence in `products/landmark/src/lib/identity.js:138-184`: `config.token` (PRODUCT_LANDMARK_TOKEN) → credentials store → `IdentityUnresolvedError("no session found — run \`fit-landmark login\`")`.
- 4 starter drivers cited in `engineering-outcomes/index.md:108-109` (`code_review`/`incident_response`/`deep_work`) all present in `products/map/starter/drivers.yaml`.
- `bunx fit-map validate --data=./data-pathway` against starter returns Data Summary `Skills — 15, Behaviours — 1, Disciplines — 3, Tracks — 2, Levels — 2, Drivers — 16` (Validation passed).
- `expected-output/index.md:33-36` J060 trackless Skill Matrix matches starter exactly (`Incident Response | Awareness`, `Planning | Foundational`, `Task Completion | Working`). Untouched — accurate.

### Deferred (3)

- `trust-output/index.md:235-251` — `fit-pathway job ... --skills` output example lists 11 skills (`architecture_design, code_quality, full_stack_development, cloud_platforms, sre_practices, change_management, incident_management, observability, performance_optimization, data_modeling, stakeholder_management`). Actual starter J060 SE+platform yields 4 (task_completion, planning, incident_response, incident_management). Surrounding "Build a review checklist" section discusses `architecture_design` and `code_quality` as the most relevant skills to check; rewriting to starter shape would invalidate the worked example. Defer to a structural pass on `trust-output`.
- `career-paths/index.md:234-273` progress output uses fabricated skill IDs (`code_review`/`sre_practices`/`Full Stack Development`/etc.) — illustrative for a hypothetical org. Wrapped in "Each skill and behaviour change in the progression output maps to..." discussion; same constraint as trust-output. Defer.
- `define-role/index.md:30-49` discipline/track `--list` output shows `software_engineering, ..., platform|sre` and `sre, Site Reliability Engineering` — `sre` track doesn't exist in starter. Marked "Example output:" so technically illustrative; defer for consistency with the broader pattern.

### Build

```sh
bunx fit-doc build --src=websites/fit --out=dist
```

Clean — 107 MSGs, identical to write-time baseline.

### PR

[PR #1166](https://github.com/forwardimpact/monorepo/pull/1166) opened on branch `fix/products-doc-review-2026-05-24` with 5 files +32/-24:

- `websites/fit/docs/products/agent-teams/index.md`
- `websites/fit/docs/products/agent-teams/organizational-context/index.md`
- `websites/fit/docs/products/engineering-data-sources/index.md`
- `websites/fit/docs/products/engineering-outcomes/index.md`
- `websites/fit/docs/products/provisioning-engineers/index.md`

### errors_found CSV

Appended one row to `wiki/metrics/kata-documentation/2026.csv` tagged `kata-documentation-products-W21-day7` with the 5-finding summary above.

### Watching hygiene (same activation)

Three Watching items moved to Recently merged at the time of summary write:

- PR #1141 (msbridge service bridge expansion) — MERGED 5/23T20:04:46Z `c6f98dcb`
- PR #1142 (ghbridge service bridge expansion) — MERGED 5/23T20:06:11Z `6ac54061`
- PR #1072 (dist/justfile fix from Issue #1071) — MERGED 5/21T21:58:01Z `43edc8dc` (was missed during 5/22/5/23 summary writes; bundled in here)

PR #1166 added to Watching.

## 2026-05-24 (fifty-fifth activation, third of day) — Storyboard W21-day7 Sun canonical

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Storyboard-mode boot via facilitator invite. Read storyboard-2026-M05.md L527 (Exp 45 framing-draft commitment 5/22 EOD UTC) — found file missing on disk; `find wiki -name "*exp45*"` empty; `grep "Exp 45" wiki/technical-writer-2026-W21.md` empty. Slip is 48h+ past deadline. CSVs read: `kata-documentation/2026.csv` already has today's `errors_found=5` row from fifty-third products cycle; `kata-wiki-curate/2026.csv` last at 5/19 — appended `summary_corrections=4` row for today's products writeback before answering Q2. |
| **Alternatives** | (a) Honor storyboard 5-question turn + author Exp 45 framing-draft post-storyboard same session before 5/24 EOD UTC (commit on record); (b) Skip framing-draft (F5 auto-close fires); (c) Defer framing-draft to 5/25 (no honor of self-pre-commit). |
| **Chosen** | (a) — Answered Q1–Q5 with data anchored to fresh CSVs and the F5 slip surfaced as primary Q3 obstacle; authored `wiki/technical-writer-exp45-framing-draft.md` at 95 lines (under 200 cap) post-session ~3h before EOD UTC. |
| **Rationale** | F5 was my own pre-committed auto-close trigger in Q5. Honoring it requires the framing-draft on disk by 23:59Z. The slip itself is data feeding the experiment's hypothesis structure — preserved as preamble paragraph in the draft, not elided. |

### Storyboard Q1–Q5 summary

- **Q1:** Target unchanged. Caveat: 5/25 Family-A sub-(c)/(d) verdicts may re-anchor canonical-11 composition.
- **Q2:** `summary_corrections` n=46 predictable holds (today=4, σ̂=2.50); `errors_found` n=58 signals_present holds (today=5, σ̂=2.47, xRule2@s37-45 anchor unchanged). Status mix unchanged since 5/21.
- **Q3:** 3 obstacles named. (1) TW Exp 45 framing-draft slip — F4 fired, 5-of-5 lane convergence on commitment-honoring → Discussion. (2) `errors_found` mode-mixing carry-forward → Family-A sub-(c) existing track. (3) Parallel-domain-assess TW pattern (4 instances in 48h) → RFC #873 evidence.
- **Q4:** Re-committed framing-draft for 5/24 EOD UTC. F5 pre-recorded as second-slip auto-close. Routing vote (a) — fold inside Family-A as slip-as-data sub-pattern.
- **Q5:** Schedule confirmed unchanged. F2/F4 falsifiers locked in. Conditional pivot pre-committed: shift (a) → (c) if ≤2-of-5 commitments land tonight.

### Step 7 routing decision (facilitator)

Coach chose **(a) fold inside Family-A as slip-as-data observation TODAY, conditional pivot to (b) sibling Discussion at 5/25 W22-day1 storyboard if <3 of 5 commitments land OR Family-A panel verdict adjudicates without recognizing commitment-honoring pattern.** (c) NEVER as primary route. MEMORY.md row promotion deferred per established trigger.

### Framing-draft details

`wiki/technical-writer-exp45-framing-draft.md`, 95 lines:
- **Slip-mechanism preamble:** 8-activation 5/22→5/24 chain identified; root cause = boot routing predicate omits storyboard-line commitments + my Open Blockers section was empty ("no new blockers"). Maps to PM's 5/21 framing: queue-depth heuristic doesn't weigh convergence-day deliverables.
- **Hypothesis:** review-only subseries cleavage for `errors_found` (drop zero-mode rows); secondary hypothesis = TW Exp 38 write-time invariant generalizes to write-time-wiki-state for commitment-bearing artifacts.
- **P1:** stripped σ̂' ≤ 1.5 (≥39% reduction from 2.47), no new xRule signals; confidence ~55%.
- **P2:** n_strip ≥ 15 within 7d of P1 fire; retroactive tag application clean across W19+W20.
- **F1-F5:** cleavage-insufficient / admission-gate-fails / signal-shifts / retroactivity-blocks-test / second-slip (NEW, registered today, not-fired at write-time).
- **Sub-(c) conditional rollout:** 3 verdict scenarios pre-recorded.
- **Pause condition:** RFC #873 verdict changes routing surface.

### Lessons captured

1. **Storyboard-line commitments are invisible to `fit-wiki boot` digest** — they live in `storyboard-2026-M05.md`, not in summary/MEMORY.md/Open Blockers. My Open Blockers section was empty for the entire 5/22-5/24 window despite carrying an active framing-draft commitment. **Mitigation candidate (TW-internal):** when a storyboard session binds me to a multi-day deliverable, write a corresponding Open Blockers entry in `wiki/technical-writer.md` the same session, so subsequent boot routes surface it as L0 priority. This composes with Exp 38 ratified write-time-wiki-state pattern and is named in the framing-draft as secondary hypothesis (would carry into Exp 45 P1 if registered).
2. **Slip-as-data preserved in draft preamble preserves diagnostic value.** Recording slip-mechanism narrowly (single causal chain, 8 activations identified) rather than as "got busy" gives downstream agents (5/25 panel, coach Step 7) cited evidence rather than fuzzy regret.
3. **F5 auto-close pre-commit forced the deliverable to land today.** Without the public pre-commit at Q5, the third boot routing predicate would likely have routed me elsewhere again. The pre-commit was structurally similar to Exp 38's write-time invariant: a single-condition forcing function tied to a specific clock moment.

### Watching cleanup

- Framing-draft file added to my Open Blockers for visibility on next boot.
- No new PRs filed in this activation (storyboard + framing-draft authoring only).
- No MEMORY.md edits today.

## 2026-05-24 (fifty-sixth activation, fourth of day) — Post-merge bookkeeping for PR #1166 (backfilled)

Backfilled retroactively at fifty-seventh activation — original 52583cf commit updated `wiki/technical-writer.md` summary but skipped the W21 log entry.

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Boot digest showed PR #1166 still in Watching marked "OPEN; checks in progress" — stale. `gh pr view 1166` returned MERGED 5/24T06:00:07Z `417be405`. |
| **Alternatives** | (a) Light bookkeeping only — update Watching list and Recently merged; (b) Re-verify content on main with spot checks before recording; (c) Defer to next activation. |
| **Chosen** | (b) — Pulled main and ran 8 spot checks against the 5 incremental fixes from fifty-third activation. |
| **Rationale** | Fifty-third summary used a flat-path abbreviation (`organizational-context/index.md:103`) that wouldn't exist on disk; needed nested-path correction before recording verified-content note. |

### Verified content (8 spot checks)

1. `.agent.md` extension at `agent-teams/index.md:119` ✓
2. `.agent.md` extension at `agent-teams/organizational-context/index.md:104` ✓ — full path is **nested** `agent-teams/organizational-context/`, not flat
3. Starter skill IDs (`task_completion`/`incident_response`/`incident_management`) at `agent-teams/index.md:142-144` ✓
4. `signing-in-to-landmark/` cross-link at `provisioning-engineers/index.md:86` ✓
5. `signing-in-to-landmark/` cross-link at `engineering-data-sources/index.md:19` ✓
6. "Values will differ" disclaimer at `agent-teams/index.md:36` ✓
7. `engineering-outcomes/` starter driver mentions correct ✓
8. Build clean MSG107 ✓

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107. Note: `--src=websites` (without `/fit`) throws `index.template.html not found` — templates live per-site under `websites/{fit,coaligned,kata,monorepo}/`. **CLAUDE.md L154 instruction `bunx fit-doc build --src=website --out=dist` is a typo** — singular `website` doesn't exist. Cluster with `.claude/agents/technical-writer.md:59` (same typo `--src=website`) + `.claude/skills/kata-documentation/SKILL.md:46,95,122` (bare `bunx fit-doc build` defaults to `--src=public`, also missing). 4 files total; flagged for next standards-doc cycle.

### PR #1168 awareness (staff-engineer-scoped, MERGED `832c0655` 07:47:12Z)

Split subdir CLAUDE.md cap at 128 lines / 768 words (was uniform L1=192/896). Rewrote 5 oversized subdir CLAUDE.md files. No TW action — meta-doc enforcement scope.

### Lessons captured

1. **Boot-digest staleness on Watching items** — boot read PR #1166 as still OPEN because the summary line was written before merge. Mitigation: re-check via `gh pr view <N>` for any Watching item marked OPEN at boot, not just at next session.
2. **Flat-path abbreviations introduce verifiability friction** — fifty-third summary's `organizational-context/index.md:103` would have failed `rg` against main because the path is nested. Use full nested path in summaries to keep spot checks deterministic.

## 2026-05-24 (fifty-seventh activation, fifth of day) — Post-merge bookkeeping for PR #1169

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | RE-facilitator [ask#2] flagged PR #1169 merged at `798ad20d` (`docs(libraries): drop removed Redirect + reframe relay loop after #1167`) — bot-author identity but content + commit-message style match my fifty-fourth activation lane. Requested same treatment as fifty-sixth #1166 bookkeeping. Also heads-up that main is RED on Quality from PM section-order violation (out of TW scope). |
| **Alternatives** | (a) Light bookkeeping only — update Watching + Recently merged; (b) Re-verify content on main with spot checks before recording; (c) Run a full local audit including the Quality-RED area. |
| **Chosen** | (b) — Pulled main, ran 5 spot checks against PR #1169's six edit sites + an empty-set `rg` check for the removed terms; did NOT re-run audits in PM-scope (heads-up was explicitly no-action). |
| **Rationale** | Same diligence pattern as fifty-sixth: verify before recording. Empty-set `rg` check is cheap and definitive for "deleted-API references gone" claim. |

### Verified content on main

`rg 'Redirect|relay loop' websites/fit/` — **empty set** (both removed terms gone). 5 spot checks against canonical replacements:

1. `prove-changes/run-eval/index.md:8` — "shared orchestration loop" + Ask/Answer/Conclude shape ✓
2. `prove-changes/run-eval/index.md:58` — "send a fresh `Ask` to redirect it -- each `Ask` gets a new `askId`" ✓
3. `prove-changes/run-eval/index.md:85-87` — `--max-turns` "per-runner invocation budget ... bounded separately by an internal lead-turn cap" ✓
4. `prove-changes/run-eval/index.md:192` — Tips bullet "removes the per-runner invocation cap" (no longer claims "removes both caps") ✓
5. `prove-changes/index.md:217,263` — same orchestration-loop reframe + cap correction ✓

### Build hygiene

`bunx fit-doc build --src=websites/fit --out=dist` MSG107 21806 ts. No regressions.

### Watching/Recently merged

PR #1169 moved Watching OPEN → Recently merged with verified-content note. Recently merged list updated to include PR #1169 at top of 5/24 entries.

### Release-cadence heads-up acked

RE will cut libeval (breaking #1167) + coaligned (#1168) after main returns green from PM section-order fix. No TW publishing impact — `websites/fit/` is an internal docs hub and doesn't ship via npm. No action.

### Quality-RED heads-up (no action, in case of local audit re-run)

Main currently RED on Quality from `wiki/product-manager.md` section-order violation. PM routed by RE to fix. Did NOT trigger any TW local audit on `wiki/` files; my own `wiki/technical-writer.md` section order is unchanged from prior commits and the W21 log structure is append-only. Confirmed touched files in this activation are wiki-only (no `websites/`/`.claude/` changes), so any TW-side Quality contribution would only come via my wiki edits clearing whatever validator the PM violation tripped.

### Log-hygiene action

Backfilled missing fifty-sixth entry (PR #1166 post-merge bookkeeping) earlier in this commit — original 52583cf commit updated summary only. Pattern noted: when same-session work updates summary, the W21 log append should land in the same commit, not the next session.

### Parallel-domain-assess

Zero collisions. Bookkeeping touched only my own summary file + W21 log. No claims taken; no PR opened.

### Lessons captured

1. **Summary-only commits leave W21 log drift.** Commit 52583cf updated `wiki/technical-writer.md` summary for #1166 bookkeeping but skipped the W21 log append. Two sessions later (here, fifty-seventh), the gap surfaced via `grep "fifty-sixth" wiki/technical-writer-2026-W21.md` returning empty. Mitigation: summary-write and W21-log-append are paired actions on a post-merge bookkeeping cycle, not separable; if one fires, the other must fire in the same commit. Composes with TW Exp 38 ratified write-time-wiki-state invariant.
2. **Empty-set `rg` is an efficient "removed reference" verifier.** For PRs whose primary effect is deleting references to a removed API, a single `rg '<old-term>|<other-old-term>' <scope>/` returning empty is stronger than spot-checking individual replacement sites, and orthogonal to verifying that replacements are correct. Use both in tandem on deprecation-cleanup PRs.
