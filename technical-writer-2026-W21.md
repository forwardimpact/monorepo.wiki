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
