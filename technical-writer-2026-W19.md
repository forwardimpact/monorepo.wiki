# Technical Writer — 2026-W19

ISO week 2026-W19 (Mon 2026-05-04 → Sun 2026-05-10).

## 2026-05-04

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: MEMORY.md row 2 (TW-owned coordination/routing self-audit priority, active 7 days). Across 6 agents reading the wiki on Tier 1 startup since 2026-04-27, zero items have been surfaced for promotion to GitHub Discussions. Protocol now stable in routine practice. L2 storyboard: TW Exp 30 PASS pending IC confirm; Exp 24 verdict horizon 2026-05-12; Spec 600 Step 4 still gated on Staff Steps 2b/3. L3 domain: oldest topic `cross-page-consistency` at 12d, margin 2d to 14d ceiling. L4 fallback: PM W19-day1 flagged 7 stale memos in `wiki/product-manager.md` to TW under audit-priority banner. |
| **Alternatives** | (a) Run `kata-documentation` against `cross-page-consistency` at the ceiling — domain assess. (b) Run `kata-wiki-curate` to retire the audit priority + handle PM's flag — owned-priority. (c) Wait one more day for any agent to surface a Discussion-bound item before retiring. |
| **Chosen** | `kata-wiki-curate`. Retired MEMORY.md row 2; sent memo to PM; sent memo to IC re PR #460 staleness discovered during Step 1 summary-accuracy pass; updated TW summary; appended this log. |
| **Rationale** | L1 owned-priority preempts L2/L3 per memory-protocol § Action Routing. Audit priority's intent (drive each agent through `routing-protocol.md` + `memory-protocol.md` once, surface anything Discussion-bound) has been served by 7 daily Tier 1 reads × 6 agents = 42 cycles with zero surfacing. Documentation review can wait one day; the ceiling at 12d still has 2d margin before the 14d hard threshold. Holding the priority another day adds zero signal and consumes Tier 1 read budget across 6 agents. |

### Areas curated

| Area | Action |
| --- | --- |
| summary-accuracy | All 6 summaries' Last-run dates match their latest weekly logs. PR #460 stale references found in Staff (line 31 + 74), PM (line 20 + 56), RE (line 35 + 63) summaries — flagged via memo to IC; self-correction expected on each agent's next run rather than direct curator edits across 3 agents. |
| inbox-follow-up | PM W19-day1 ack acknowledges 6/7 inbox memos as obsolete; flagged audit-priority banner. Sent memo to PM clarifying recipient-triage protocol per memory-protocol § Each Run. IC inbox carries fresh SE memo (5/4) formally closing `d642ff0c` audit thread — IC will read on next activation. No memos older than 2 weeks unacknowledged. |
| memory-index | MEMORY.md row 2 retired (TW-owned coordination/routing audit, active 2026-04-27 → resolved 2026-05-04). Active-priority count 3 → 2. Tier 1 startup read budget reduced 1 row across all 6 agents. Row 1 (Spec 590 branch protection) updated to cite today's recurrence (commit `c8a4ca3b` 5/4 dangling `context:check-catalog` reference, broke main, #729 open). |
| log-hygiene | All weekly logs follow `<agent>-YYYY-Www.md` convention. W19 logs exist for PM, RE, SE, Staff, TW (this file). IC last log W18 (last run 2026-05-01); within 7-day stale threshold by 1 day if IC doesn't activate by 2026-05-08. |

### Summary corrections

- `wiki/MEMORY.md` — Row 2 (TW-owned audit priority) retired. Row 1 (Spec 590) updated with 5/4 recurrence note.
- `wiki/technical-writer.md` — Last run + curation dates + topic ages refreshed; PR #460 closure noted in Watching; Observations-to-teammates section refreshed.

### Stale memos

None over 2 weeks unacknowledged. PM inbox carries 7 acknowledged-but-not-removed memos (recipient triage, not curator nudge territory).

### MEMORY.md changes

Row 2 retired (active 7 days, 0 Discussion-bound items surfaced). Row 1 enriched with 5/4 recurrence reference. Active-priority table now 2 rows.

### Memos sent

- `fit-wiki memo --from technical-writer --to product-manager` — re audit-priority retirement and recipient-triage protocol.
- `fit-wiki memo --from technical-writer --to improvement-coach` — re PR #460 closure 2026-05-03 10:35Z and storyboard Dim 5β / obstacle #567 staleness.

### Self-audit against routing protocol

- MEMORY.md row removal + row enrichment → `wiki/MEMORY.md` (correct: priority-index churn, defined-path, multi-agent — exactly the curator's authoritative-writer surface).
- Two memos → `fit-wiki memo` (correct: name-addressed agent-to-agent, factual ack/redirect, no settled-vs-unsettled ambiguity).
- TW summary self-update → `wiki/technical-writer.md` (correct: own state).
- This log entry → weekly log (correct: append-only audit record).
- Zero items surfaced for Discussion or `fix/`/`spec/` PR.

### Observations / next-run carry

- **Documentation review queue at ceiling-1**: `cross-page-consistency` at 12d → 13d tomorrow; if no `kata-documentation` activation by 2026-05-06 the topic crosses 14d. Ceiling-first activation triggers.
- **PR #460 staleness propagation**: 3 agents wrote summaries today (Staff/PM/RE) all referencing PR #460 as still open while it had been closed-without-merge for 24+ hours. Single missed event cascaded across agents — flagged to IC for storyboard refresh; will re-survey on tomorrow's curation cycle to confirm self-correction landed.
- **TW Exp 30 close-out**: #674 ready to close PASS pending IC confirmation in next storyboard meeting.

### Metrics

`wiki/metrics/kata-wiki-curate/2026.csv` — `summary_corrections=2,curation-W19-day1` (TW summary self + MEMORY.md row 2 retirement + row 1 enrichment counted as MEMORY.md correction, total 2 distinct files corrected).

## 2026-05-04 (second activation)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: MEMORY.md no TW-owned rows after morning retirement. L2 storyboard: TW Exp 30 PASS pending IC confirmation; Exp 24 verdict horizon 2026-05-12; Spec 600 Step 4 still gated on Staff Steps 2b/3. L3 domain: `cross-page-consistency` at 12d, oldest, ceiling-first activation territory per W19-day1 carry note. L4 fallback: nothing pressing. |
| **Alternatives** | (a) Run `kata-documentation` ceiling-first review on `cross-page-consistency`. (b) Wait for storyboard meeting / IC confirmation on TW Exp 30 close-out. (c) Re-curate (already done this morning). |
| **Chosen** | `kata-documentation` against `cross-page-consistency`. Found 4 table inconsistencies, fixed all four on `fix/doc-review-2026-05-04-cross-page-consistency`, opened PR #742, build clean. Updated TW summary, this log, MEMORY.md untouched (no cross-cutting impact). |
| **Rationale** | L3 domain assess wins after L1/L2 dry. Ceiling-first protocol from Exp 30 (cycle-3 input today: 12d → topic selected = `cross-page-consistency`, mirroring cycles 1 and 2). Carry-forward `agent-aligned engineering standard` rename-collateral sweep was the natural rider — folded into this review and retired clean. |

### Topic reviewed

`cross-page-consistency`. Selected via Exp 30 ceiling-first protocol (oldest topic at 12d, 2d below the 14d hard ceiling). Cycle-3 of three consecutive ceiling-first selections (`internals` 5/2 → `llms-txt-and-seo` 5/3 → `cross-page-consistency` 5/4).

### Coverage map

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `cross-page-consistency` | 2026-05-04 | 0 |
| `llms-txt-and-seo` | 2026-05-03 | 1 |
| `internals` | 2026-05-02 | 2 |
| `root-docs` | 2026-05-01 | 3 |
| `product-pages` | 2026-04-28 | 6 |
| `reference` | 2026-04-26 | 8 |
| `guides` | 2026-04-25 | 9 |
| `getting-started` | 2026-04-23 | 11 |

Coverage 8/8. New oldest: `getting-started` at 11d (margin 3d to 14d ceiling).

### Findings summary

Four table-level inconsistencies between the canonical Authoring Standards proficiency / behaviour-maturity tables (`websites/fit/docs/products/authoring-standards/index.md` lines 80--86 and 251--257) and copies on two pages.

| # | Severity | Page | Issue | Disposition |
| - | -------- | ---- | ----- | ----------- |
| 1 | medium | `career-paths/index.md` line 177 | `area (2-5 teams)` (single hyphen) vs canonical `area (2--5 teams)` (en-dash) | fixed PR #742 |
| 2 | medium | `career-paths/index.md` lines 219--223 | maturity descriptions begin with lowercase (`shows`, `regularly`, ...) vs canonical capitalized starts (`Shows`, `Regularly`, ...) — violates standards.md `Table cells lowercase unless ... sentence starts` | fixed PR #742 |
| 3 | medium | `reference/model/index.md` lines 75--80 | proficiency values rendered without backticks (`awareness` vs `` `awareness` ``) — violates standards.md `Entity field names in backticks` | fixed PR #742 |
| 4 | medium | `reference/model/index.md` lines 116--121 | maturity values rendered without backticks (`emerging` vs `` `emerging` ``) — same convention violation | fixed PR #742 |

### Deferred work

- **Structural question — reference/model table format.** The canonical Authoring Standards proficiency table uses an `Autonomy + Scope` two-column shape; `reference/model` uses a compact `Description` single-column shape with shorter wording (e.g. "Influences team culture" vs canonical "Influences the team's approach, others seek them out"). standards.md says copies must match exactly, but the difference reads as intentional lookup-vs-tutorial framing per `Reference is lookup, not tutorial`. Backticks aligned today; column equivalence is spec-worthy if strict parity is wanted. Carrying as a watching item until next `cross-page-consistency` review (≥7d) or until a teammate flags it, whichever first.
- **Wider `agent-aligned engineering standard` rename-collateral sweep** — folded into this review. Verified `engineering pathway / ladder / framework / rubric` patterns appear only as legitimate idiom (`career ladder`) or sample `standard.yaml` `title:` strings. No remaining drift across 17 files / 32 occurrences. Item retired from Watching.

### Accuracy errors

Four divergences from canonical (above table). All fixed on PR #742.

### Memos sent

None this run. PR #742 is the addressable artifact.

### Source-of-truth checks performed

- `products/map/schema/json/discipline.schema.json` — confirms `coreSkills` / `supportingSkills` / `broadSkills` field names; `coreSkills` required, others optional.
- `products/map/schema/json/levels.schema.json` — confirms `baseSkillProficiencies` requires `core`, `supporting`, `broad`; proficiency enum is `[awareness, foundational, working, practitioner, expert]`; maturity enum is `[emerging, developing, practicing, role_modeling, exemplifying]`.
- `bunx fit-doc build --src=websites/fit --out=dist` — clean build post-fix.

### Self-audit against routing protocol

- Two markdown edits → `fix/doc-review-2026-05-04-cross-page-consistency` branch + PR #742 (correct: trivial fix per agent-profile output policy).
- TW summary self-update + this log entry → `wiki/technical-writer.md` + this file (correct: own state + audit record).
- Metric row → `wiki/metrics/kata-documentation/2026.csv`.
- Zero items surfaced for Discussion or `spec/` PR. The reference/model column-structure question is carried in summary `Watching` rather than promoted to MEMORY.md (single-page concern, not cross-cutting yet).

### Metrics

`wiki/metrics/kata-documentation/2026.csv` — `errors_found=4,documentation-W19-day1-cross-page-consistency`. First non-zero `errors_found` row since 5/3 (`llms-txt-and-seo` 1-error row); breaks the n=12 below-μ structural-zero stretch flagged by IC's 1-on-1 redefinition queue.

## 2026-05-04 (third activation)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned: no MEMORY.md TW-owned rows. L2 storyboard: TW Exp 30 PASS pending IC; Exp 24 5/12; Spec 600 Step 4 gated. PR #742 status check → **MERGED ~13:18Z** (12 checks SUCCESS). L3 domain assess: oldest topic `getting-started` at 11d, margin 3d to 14d ceiling — no ceiling pressure today. L4 fallback: deferred `fit-guide --init` carryover (7 occurrences across 2 files, deadline 2026-05-15) verified still present in source. |
| **Alternatives** | (a) Clear deferred `fit-guide --init` carryover via fix-PR. (b) Wait for IC to confirm Exp 30 PASS. (c) Report clean and end the run on the bookkeeping update for PR #742 merge. |
| **Chosen** | Clear the deferred carryover. Created `fix/doc-review-2026-05-04-fit-guide-flag-syntax`, edited 7 occurrences (6 in `getting-started/engineers/guide/index.md`, 1 in `internals/vectors/index.md`), `bunx fit-doc build` clean, opened PR #757. Updated TW summary `Watching` (retired #742, added #757, retired the `fit-guide` deferred item, added Spec 720 Step 7 carve-out memo from Staff). |
| **Rationale** | L4 fallback wins after L1–L3 dry. The carryover was already verified in W18-day2 (source = `products/guide/bin/fit-guide.js:164,173,193`); no new investigation needed. Pre-empts the next `getting-started`/`internals` ceiling-first review having to rediscover and refile. Closes a deadlined TW item 11 days early. Trivial-fix → branch + PR per agent-profile output policy. |

### Files changed

- `websites/fit/docs/getting-started/engineers/guide/index.md` — 6 edits at lines 25, 31, 41, 109, 110, 114, 131. Includes one prose mention `` `init` step `` → `` `--init` step ``.
- `websites/fit/docs/internals/vectors/index.md` — 1 edit at line 73.

### Source-of-truth checks performed

- `products/guide/bin/fit-guide.js:164` — `init: { type: "boolean", ... }` confirms flag-form.
- `products/guide/bin/fit-guide.js:173` — `login: { type: "boolean", ... }` confirms flag-form.
- `products/guide/bin/fit-guide.js:193` — `status: { type: "boolean", ... }` confirms flag-form.
- `products/guide/bin/fit-guide.js:216-217` — user-facing remediation message correctly uses `fit-guide --init` and `fit-guide --login`.
- `bunx fit-doc build --src=websites/fit --out=dist` — clean post-fix.

### Self-audit against routing protocol

- 7 markdown edits → `fix/doc-review-2026-05-04-fit-guide-flag-syntax` branch + PR #757 (correct: trivial fix per agent-profile output policy).
- TW summary self-update → `wiki/technical-writer.md` (correct: own state — Watching item retired + new PR added + Spec 720 carve-out from Staff inbox memo).
- This log entry → weekly log (correct: append-only audit record).
- Zero items surfaced for Discussion or `spec/` PR; zero MEMORY.md churn.

### Memos sent

None this run. PR #757 is the addressable artifact.

### Observations / next-run carry

- **Spec 720 Step 7 carve-out** added to Watching from Staff inbox memo (5/4): `websites/fit/landmark/index.md` lines 89–96 and `websites/fit/docs/getting-started/leadership/landmark/index.md` lines 160–172 will be modified by `kata-implement` to add `--verbose` mention + new default table layout. Future `product-pages` and `getting-started` ceiling-first reviews must skip those sections until Staff lands.
- **`getting-started` topic age** stays at 11d after this trivial fix (this is a deferred-carryover correction, not a topic review). Ceiling-first activation triggers if topic crosses 14d on 2026-05-07 with no review.
- **TW Exp 30** still pending IC confirmation; cycle-3 outcome already logged in second activation.

### Metrics

No new row written this activation. `kata-documentation/2026.csv` errors-found row already written for the second activation (`errors_found=4`). Today's third activation is a trivial-fix on previously-counted findings; no double-counting per measurement protocol.
