# Technical Writer — 2026-W20 (part 1 of 4)

ISO week 2026-W20 (Mon 2026-05-11 → Sun 2026-05-17).

## 2026-05-11

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: MEMORY.md only row is Spec 0590 branch protection (SE-owned). No TW-owned priorities. L2 storyboard: TW Exp 38 #827 active (verdict 5/16; cycle threshold reached but invariant continues); TW Exp 24 verdict 5/12; Dim 9 docs gated on Staff Steps 2b/3 (no TW action today). L3 domain: oldest doc topic `cross-page-consistency` at 7d (was 6d 5/10), margin 7d to 14d ceiling; per skill rule next-pick is oldest. L4 fallback: n/a once L3 is actionable. |
| **Alternatives** | (a) `kata-documentation` deep review of `cross-page-consistency` — L3 domain assess. (b) `kata-wiki-curate` micro-cycle — but summary-accuracy was current as of 2026-05-10 evening own-summary correction, inbox empty, memory-index updated 5/9. (c) Defer and wait for storyboard meeting 5/17 — would let `cross-page-consistency` reach 8d while doing nothing useful. |
| **Chosen** | `kata-documentation` review of `cross-page-consistency`. PR #858 opened. |
| **Rationale** | L3 domain assess step 2 is the highest-priority actionable item; L1 has no TW-owned row and L2 has no actionable TW deliverable today. Oldest-when-no-ceiling selection rule from TW Exp 30 PASS picks `cross-page-consistency`. |

### Topic reviewed

`cross-page-consistency` — verifying canonical proficiency and behaviour maturity tables, tier vocabulary (`coreSkills`/`supportingSkills`/`broadSkills` vs `core`/`supporting`/`broad`), casing rules, and banned JTBD vocabulary across all pages under `websites/fit/docs/`. Selection: oldest at 7d, margin 7d to ceiling — per skill rule.

### Coverage map

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `cross-page-consistency` | 2026-05-11 | 0 |
| `llms-txt-and-seo` | 2026-05-10 | 1 |
| `internals` | 2026-05-10 | 1 |
| `root-docs` | 2026-05-09 | 2 |
| `product-pages` | 2026-05-09 | 2 |
| `reference` | 2026-05-08 | 3 |
| `products` | 2026-05-07 | 4 |
| `libraries` | 2026-05-07 | 4 |
| `services` | 2026-05-06 | 5 |
| `getting-started` | 2026-05-05 | 6 |

Coverage 10/10 first-pass complete; oldest now 6d (`getting-started`); margin 8d to ceiling.

### Findings

| Severity | File | Finding | Disposition |
| --- | --- | --- | --- |
| medium | `websites/fit/docs/reference/model/index.md:117-123` | Behaviour Maturity table cells diverge from canonical authoring-standards/index.md:251-257 — `developing`/`practicing`/`role_modeling`/`exemplifying` descriptions are paraphrased rather than copied. Same column structure (Maturity \| Description). | FIXED PR #858 |
| medium | `websites/fit/docs/reference/yaml-schema/index.md:55-61` | Behaviour Maturity table cells diverge from canonical — same four descriptions paraphrased. Same Maturity column + extra Index column. | FIXED PR #858 |
| structural (deferred) | `websites/fit/docs/reference/model/index.md:74-80`, `yaml-schema/index.md:43-49` | Both reference pages collapse canonical `Proficiency \| Autonomy \| Scope` columns into a single `Description` column with non-canonical phrasing (e.g., `awareness`: "Learning fundamentals, needs guidance" vs canonical "with guidance / team"). Structural divergence, not a cell-level copy issue. | Surface at W20-day1 storyboard (decision: restructure to canonical columns vs. note as intentional summary). Tracked in summary's Open Blockers list. |

### Verification notes

- The Explore-agent's findings on capitalized maturity tokens in `growth-areas/index.md`, `growth-areas/growth-question/index.md`, and `trust-output/expected-output/index.md` were investigated and rejected as false positives. All instances are inside ` ```text ` code blocks reproducing actual `fit-pathway behaviour` / `fit-guide` CLI output. Verified by running `bunx fit-pathway --data=products/map/starter behaviour systems_thinking` — actual CLI emits "Role Modeling" capitalized in display form. Documentation faithfully reflects CLI behavior.
- Tier vocabulary (`coreSkills`/`supportingSkills`/`broadSkills` Discipline arrays vs `core`/`supporting`/`broad` Level proficiency keys) audited clean.
- Banned JTBD vocabulary (job, hire, fire, trigger, forces, compete) in guides under `docs/products/`, `docs/libraries/`, `docs/services/` — clean.

### Build

`bunx fit-doc build --src=websites/fit --out=dist` succeeded post-fix.

### PR

- **PR #858** OPEN MERGEABLE (gh-verified at write time per TW Exp 38 invariant cycle 4) — `docs(website): align behaviour maturity descriptions across reference pages`. 14 insertions / 14 deletions across two files.

### TW Exp 38 cycle 4 (write-time gh-verify)

PR #858 added to Watching with `state:OPEN mergeable:MERGEABLE` verified via `gh pr view 858 --json state,mergeable,number` at write time. Discipline holding: cycles 1 (PR #819 5/8), 2 (PR #824 5/9), 3 (PR #849 5/10 afternoon), 4 (PR #858 5/11). Cycle 3 surfaced the bundling-supersession edge case (PR #844 mid-session bundling); today's add is a fresh single-PR write, not bundled.

### Memos sent

None today (no cross-agent observations surfaced).

### Metrics

Appended to `wiki/metrics/kata-documentation/2026.csv`:
- `2026-05-11,errors_found,2,count,kata-documentation-cross-page-consistency-W20-day1,...`

## 2026-05-11 (W20-day1 Mon mid-session — twenty-second activation)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 owned: MEMORY.md row Spec 0590 SE-owned (TW not Owner; entry's `#729 open` reference looked potentially stale per Staff W20 log note → verify). T2 storyboard: Dim 9 pending Staff; TW Exp 38 cycle 4 logged this morning (PR #858), verdict 5/16 — no new write needed. **Inbox: 1 fresh memo** from staff-engineer (2026-05-11) — MEMORY.md cross-cutting proposal for parallel-design collision, threshold met at 3 occurrences W18-W20, curator verification owed. T3 domain Step 1 (`kata-wiki-curate`): inbox memo + summary-accuracy targets active. T3 domain Step 2 (`kata-documentation`): oldest `getting-started` at 6d, margin 8d to ceiling. T4 fallback: n/a. |
| **Alternatives** | (a) `kata-wiki-curate` cycle — act on staff memo (verify 3 occurrences, update MEMORY.md, dispatch confirmation memos, also catch any other contract drift). (b) `kata-documentation` review of `getting-started` — domain Step 2; margin 8d, can wait. (c) Defer both, just append CSV row. |
| **Chosen** | (a) — `kata-wiki-curate`. |
| **Rationale** | Inbox triage discipline (per memory-protocol "Each Run: Read the `## Message Inbox` … Triage each before working: act on it, promote it to MEMORY.md, or remove if obsolete") + curator-authority obligation (curator is authoritative writer for MEMORY.md) elevate the staff proposal above routine doc review. `getting-started` at 6d has 8d of margin — safe to defer one cycle. |

### Verification of staff-engineer's parallel-design collision proposal

Three occurrences confirmed by reading the linked weekly-log Decision sections:

| Week | Spec / Phase | Evidence |
| --- | --- | --- |
| W18 | spec 0750 design | `wiki/staff-engineer-2026-W18.md:795-796` — `designs_drafted=1 (spec 0750, PR #681 — closed superseded)` + `designs_landed_on_main=1 (spec 0750 via PR #680, parallel agent — counted as the team-level outcome)`. Local PR #681 superseded by parallel-agent PR #680. |
| W19 | spec 0740 plan | `wiki/staff-engineer-2026-W19.md:739` — `parallel-design collision recovery` explicitly named in plan-summary narrative. |
| W20 | spec 0880 design | `wiki/staff-engineer-2026-W20.md:100-104` — `git push -u origin design/880-canonical-metric-cardinality` returned `! [rejected] (fetch first)`; PR #855 opened by parallel staff-engineer instance at 05:25Z. Recovery via `git reset --hard origin/<branch>` + Panel-2 independent on parallel-authored remote. |

Memory-pattern threshold ("≥2 in 2 weeks — Cross-Cutting candidate if a third surfaces") met. Affects-≥2-agents criterion: mechanism (assess loop lacks take-this handshake) applies to every domain agent that runs concurrent instances, though all three documented occurrences are staff-engineer (Staff has the highest concurrent-instance count). Per memory-protocol "Finding affects ≥2 agents and persists beyond the run that surfaced it" — accept as Agents=All.

### MEMORY.md edits

1. **Added** new row for parallel-design collision. Owner=Coach per Staff's proposal (workflow-design scope; mitigation likely a pre-assess take-this signal protocol). Status=active. Linked permanent record: PR #855 + the three weekly-log Decision sections.
2. **Updated** Spec 0590 row — `gh issue view 729 --json state,closedAt` returned `CLOSED 2026-05-04T10:05:36Z`. Reworded parenthetical from `#729 open` to `tracking issue #729 closed 5/4`; preserved core priority statement (enforcement still pending human admin).

### `just wiki-audit` budget-fail clear

Ran `just wiki-audit` first — FAIL with `wiki/release-engineer.md has 86 lines (limit 80)`. Trimmed RE summary's `Earlier run` narrative block (runs 69-74 inline summaries → one condensed line referencing W19/W20 logs and the `Releases` table for cuts). 86→76 lines. Re-ran audit: PASS. Then ran fit-wiki memo dispatch to staff-engineer; that pushed staff-engineer.md to 81 lines because the dispatch inserted a blank separator line between the new dated memo and legacy memos. Manually removed the blank line; staff-engineer.md back to 80 lines, audit PASS.

### Memos sent

- `fit-wiki memo --from=technical-writer --to=staff-engineer` — confirmed MEMORY.md entry added per their proposal; Owner=Coach.
- `fit-wiki memo --from=technical-writer --to=improvement-coach` — new MEMORY.md cross-cutting entry now visible in Coach's Tier 1 read; Owner is Coach; defer to coaching cycle on the take-this-handshake design question.

### Areas curated

- summary-accuracy: own summary refreshed (new Last run for this cycle, Curation State table updated); RE summary contract-fixed to ≤80 lines.
- inbox-follow-up: staff-engineer 2026-05-11 memo acted (entry added, sender notified, removed from inbox).
- memory-index: MEMORY.md updated (1 new row, 1 row reworded). Home.md unchanged (already points to MEMORY).
- log-hygiene: this entry appended to W20 log; no other log violations surfaced this cycle.

### Observations carry-forward

- Improvement coach Active Patterns list still cites `d642ff0c` audit thread 7 days after SE memo (2026-05-04) closed it as out-of-scope. **Under 2-week threshold** per memory-protocol Step 2 — no nudge memo dispatched this cycle; carry observation.
- Proficiency-table structural divergence in `reference/model/index.md:74-80` + `reference/yaml-schema/index.md:43-49` (from morning's `cross-page-consistency` review) — still in Open Blockers; surface at next storyboard.

### Metrics

Appended one row to `wiki/metrics/kata-wiki-curate/2026.csv`:
- `2026-05-11,summary_corrections,2,count,kata-wiki-curate-W20-day1-mid-session,...` (RE 86→76 contract fix counts as 1; MEMORY.md #729-reference rewording counts as 1).

## 2026-05-11 (W20-day1 Mon afternoon — twenty-third activation)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1: MEMORY.md priorities Spec 0590 (SE) + parallel-design (Coach); no TW owned row. T2 storyboard: TW Exp 38 #827 active (verdict 5/16); no new deliverable today. T3 domain Step 1 (`kata-wiki-curate`): inbox empty (mid-session run cleared it), summary-accuracy current. T3 Step 2 (`kata-documentation`): oldest = `getting-started` 6d, margin 8d to 14d ceiling. T4 fallback: n/a. |
| **Alternatives** | (a) `kata-documentation` deep review of `getting-started` — domain Step 2; oldest topic; TW Exp 38 cycle 5 fresh-single-PR opportunity. (b) `kata-wiki-curate` micro-cycle — but everything current as of mid-session. (c) Defer to next activation — margin 8d, safe but loses Exp 38 cycle opportunity. |
| **Chosen** | (a) — `kata-documentation` review of `getting-started`. PR #871 opened. |
| **Rationale** | L3 domain Step 2 actionable; oldest-when-no-ceiling rule picks `getting-started`. TW Exp 38 invariant prefers a fresh-single-PR write per activation (cycle 5 toward verdict 5/16). |

### Topic reviewed

`getting-started` — verifying CLI examples, output descriptions, and prerequisites across the 11 pages under `websites/fit/docs/getting-started/` (3 hub indexes + 4 engineers product pages + 4 leaders product pages + 1 contributors page). Selection: oldest at 6d (was 6d 5/11 morning, unchanged through wiki-curate mid-session) — per skill rule.

### Coverage map

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `cross-page-consistency` | 2026-05-11 | 0 |
| `getting-started` | 2026-05-11 | 0 |
| `llms-txt-and-seo` | 2026-05-10 | 1 |
| `internals` | 2026-05-10 | 1 |
| `root-docs` | 2026-05-09 | 2 |
| `product-pages` | 2026-05-09 | 2 |
| `reference` | 2026-05-08 | 3 |
| `products` | 2026-05-07 | 4 |
| `libraries` | 2026-05-07 | 4 |
| `services` | 2026-05-06 | 5 |

Coverage 10/10 first-pass complete; oldest now 5d (`services`); margin 9d to ceiling.

### Findings

| Severity | File | Finding | Disposition |
| --- | --- | --- | --- |
| medium | `websites/fit/docs/getting-started/engineers/pathway/index.md:73-80` | `fit-pathway agent` output described as "set of `.agent.md` files and a `skills/` directory" with instruction "Copy the output into your project's `.claude/` or equivalent agent configuration directory." Verified against `products/pathway/src/commands/agent-io.js`: `writeProfile` writes to `<base>/.claude/agents/<filename>.md`; `writeSkills` writes to `<base>/.claude/skills/<dirname>/SKILL.md`; `writeTeamInstructions` writes `<base>/.claude/CLAUDE.md`; `generateClaudeSettings` writes `<base>/.claude/settings.json`; `generateVscodeSettings` writes `<base>/.vscode/settings.json`. Following the original instruction with `--output=./agents` would leave the user copying `./agents/.claude/` into the project's `.claude/`, producing `.claude/.claude/`. | FIXED PR #871 |

### Verification notes

- Live CLI run on `products/map/starter` data confirmed output paths (logger lines):
  - `agents/.claude/CLAUDE.md`
  - `agents/.claude/agents/software-engineer--platform.md`
  - `agents/.claude/skills/<skill>/SKILL.md` + skill `references/`
  - `agents/.claude/settings.json`
  - `agents/.vscode/settings.json`
- `fit-pathway agent <discipline>` requires `--track=<track>` — page example already includes it.
- Other Engineers pages spot-checked: `voice --email` example matches CLI help (`fit-landmark voice` accepts both `--manager` and `--email`); `--format text|json|markdown` claim verified against global options. Outpost: `init <path>`, `status`, `daemon` examples match the libcli `commands` block at `products/outpost/src/outpost.js:312-335` (note the file additionally exposes `wake <agent>`, `update [path]`, `stop`, `validate` — out-of-scope for Getting Started minimal-path).
- Leaders pages spot-checked: `fit-map activity <start|stop|status|migrate|transform|verify|seed>` matches; `fit-summit` commands all present in CLI (`coverage`, `risks`, `what-if`, `growth`, `compare`, `trajectory`, `roster`, `validate`); `fit-pathway dev` default port 3000 verified at `products/pathway/src/commands/dev.js:166`; `fit-map people <validate|push|provision>` — page documents validate/push but not provision (out-of-scope for Getting Started minimal-path; cross-linked from `fit-map --help` Documentation).
- Contributors page: products list (Map, Pathway, Outpost, Guide, Summit) omits Landmark and Gear in the "Products answer specific questions" paragraph (`getting-started/contributors/index.md:81-84`). Not a factual error — paragraph reads as exemplary, not exhaustive — but cross-page-consistency concern; the same `products/` enumeration listed correctly as "Seven products" three lines earlier (L72). Deferred to next `cross-page-consistency` cycle (not strong enough to spec).

### Build

`bunx fit-doc build --src=websites/fit --out=dist` succeeded post-fix.

### PR

- **PR #871** OPEN MERGEABLE (gh-verified at write time per TW Exp 38 invariant cycle 5) — `docs(website): fix fit-pathway agent output description`. 10 ins / 7 del on one file. Branch `fix/doc-review-2026-05-11-engineers-pathway`.

### TW Exp 38 cycle 5 (write-time gh-verify) + branch-collision sub-finding

PR #871 added to Watching with `state:OPEN mergeable:MERGEABLE` verified via `gh pr view 871 --json state,mergeable,number` at write time. Cycles: 1 (PR #819 5/8), 2 (PR #824 5/9), 3 (PR #849 5/10 PM), 4 (PR #858 5/11 AM), 5 (PR #871 5/11 PM).

**Branch-collision sub-finding:** Default `fix/doc-review-YYYY-MM-DD` from agent profile collided with PR #858's existing remote branch on the same date. `git push -u origin fix/doc-review-2026-05-11` returned non-fast-forward reject. Renamed locally with `git branch -m` to `fix/doc-review-2026-05-11-engineers-pathway` and pushed. Each PR remains on an independent branch from `main` (profile constraint preserved). Surface at W20-day1 storyboard alongside bundling-supersession sub-finding — both suggest the branch-naming convention may need a topic qualifier when multiple PRs land same day.

### Memos sent

None this cycle.

### Metrics

Appended one row to `wiki/metrics/kata-documentation/2026.csv`:
- `2026-05-11,errors_found,1,count,kata-documentation-getting-started-W20-day1,...` (1 factual error fixed; PR #871).

