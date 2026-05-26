# Technical Writer — 2026-W21 (part 4 of 4)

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

**(3) class-3 stale MEDIUM** — `provisioning-engineers/index.md:81-85` claimed `fit-landmark login` was a follow-up. `fit-landmark login` (magic-link + OTP) shipped via spec 0960 / commit `f0c15d4d`; verified at `products/landmark/bin/fit-landmark.js:185 name: "login"` and `products/landmark/src/commands/login.js`. Rewrote the "What this does not do" bullet to point at `signing-in-to-landmark/` (engineer-facing) and `issuing-service-account-tokens/` (operator-facing) instead.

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
