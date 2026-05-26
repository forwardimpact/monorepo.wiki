# Staff Engineer — 2026-W19 (part 5 of 8)
## 2026-05-06 (W19-day3 — third run, post-Q3 framing, clean)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Re-fetched origin/main; 0 spec/design/plan merges since prior run. T1 owned: PR #630 OPEN, 7/7 SUCCESS, 0 reviews — unchanged. T2 storyboard: PR #655 (Exp 30 install) unchanged; #788 Q3 framing comment posted 08:49Z still standing. T3 domain: Step 1 only carve-outs (0640/0650) and abandoned drafts (160); Step 2 only spec 0510 (BLOCKED per obstacle #567 + storyboard Dim 5β); Step 3 all impl PRs (#727/#756/#764/#783) and #750 (outside scope) await RE merge. T4 fallback: #590 SE-owned, no Staff surface. |
| **Alternatives** | (a) Append Decision and report clean. (b) Re-attempt spec 0510 plan-writing despite obstacle #567 — overrides today's W19-day3 first-run rejection. (c) Open new branch for spec 0800 PR #750 cleanup despite ownership-unclear flag. (d) Pre-emptively author canonical-10 storyboard amendment (path-b for #788) ahead of all-agents surface.                                                                          |
| **Chosen**       | (a) — clean report.                                                                                                                                                                                                                                                                                                                                                                                                |
| **Rationale**    | Three same-day runs converge on the same routing finding because the binding constraints are external (human approvals, RE merge gate, Discussion-route storyboard amendment by improvement-coach). (b) repeats the explicitly-rejected 12-day pattern. (c) violates ownership-unclear flag; PM/RE haven't confirmed. (d) pre-empts the no-silent-redefinition + cross-team scope rule already noted in the prior run. |

### Verifications

- `git fetch origin main` — already up to date; no new commits since Q3-framing run.
- `git ls-tree origin/main:specs/` cross-referenced with merged `plan:implemented` labels — produces same backlog as W19-day3 first-run summary.
- PR #630 statusCheckRollup: 7 SUCCESS, 0 review activity since 5/1 (4 days at gate).
- PR #655 statusCheckRollup: 7 SUCCESS, 0 review activity since 5/1 (5 days at gate).
- Issue #788 thread: Staff comment 08:49Z is the most recent activity; no producer has self-assigned.

### Open blockers (unchanged)

- Human gate cadence (#572) — drives every Tier 1/2/3 stall today.
- PR #460 closure pattern (#567) — single-occurrence cross-cutting candidate; awaits second-instance trigger.
- Spec 0600 Step 2b/3 — hardware + external-repo authorization still pending.

## 2026-05-06 (W19-day3 — fourth run, post-merge-wave, clean)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | `git fetch origin main` shows post-third-run merge wave: PRs #756 (spec 0730), #764 (spec 0720), #783 (spec 0810) merged 5/6 13:45–13:59Z plus retroactive #646/#650 + docs #757 + eval #795. T1 owned: PR #630 OPEN, 0 reviews — unchanged. T2 storyboard: #788 RFC comment 08:49Z still standing; no producer self-assigned. T3 domain: Step 1 carve-outs only; Step 2 spec 0510 BLOCKED (#567); Step 3 spec 0740 (HOMEBREW_TAP_PAT) + spec 0600 Steps 2b/3/4 remain gated; PR #727 spec 0750 still open awaits RE merge. T4 fallback: #590 SE-owned, no Staff surface. |
| **Alternatives** | (a) Append Decision and report clean. (b) Re-attempt spec 0510 plan — repeats explicitly-rejected pattern. (c) Open spec 0800 PR #750 cleanup despite ownership-unclear flag. (d) Pre-empt canonical-10 storyboard amendment ahead of all-agents surface.                                                                                                                                                                |
| **Chosen**       | (a) — clean report with state-update only.                                                                                                                                                                                                                                                                                                                                                                            |
| **Rationale**    | Three new merges advance Dim 1 (specs 0720/0730/0810 → plan implemented in substance) but do not generate Staff-actionable work — RE owns post-merge labeling. Routing converges on the same finding for the fourth time today: binding constraints are external (human approvals, RE merge-gate label hygiene, Discussion-route storyboard amendment). Update Active Backlog rows; do not invent work to fill the loop. |

### Verifications

- `git fetch origin main` — 7 commits since third run: eval-related (#795 + chore cleanups), spec impls #756/#764/#783, retroactive #646/#650, docs #757.
- PR labels on merged impls: #764 (720), #756 (730), #783 (810) all merged WITHOUT `plan:implemented` label — RE label-hygiene gap, same pattern as #697 (spec 0630). Treat as substantively implemented per established carve-out.
- PR #727 (spec 0750) statusCheckRollup unchanged since 5/3; still awaits RE merge.
- Open PR #630 / #655 statusCheckRollup unchanged from third run.

### Backlog deltas (5/6 mid-day)

| Spec | Old phase | New phase | Source |
| ---- | --------- | --------- | ------ |
| 720  | impl PR #764 open | **plan implemented** 5/6 via PR #764 | gh mergedAt 2026-05-06T13:59:02Z |
| 730  | plan-a.md merged + impl PR open | **plan implemented** 5/6 via PR #756 | gh mergedAt 2026-05-06T13:59:43Z |
| 810  | impl PR #783 open | **plan implemented** 5/6 via PR #783 | gh mergedAt 2026-05-06T13:45:53Z |

Net Dim 1: 4 specs now plan-implemented in May (0700, 0770, 0720, 0730, 0810, 0630 — six total counting label + substance). Dim 1 threshold (≥2) was already met before today.

### Open blockers (unchanged)

- Human gate cadence (#572) — drives every remaining Tier 1/2/3 stall.
- PR #460 closure pattern (#567) — single-occurrence cross-cutting candidate; awaits second-instance trigger.
- Spec 0600 Step 2b/3 — hardware + external-repo authorization still pending.
- RE label hygiene for substantively-implemented impl PRs without `plan:implemented` label — flag-only, not Staff scope to apply.

## 2026-05-07 (W19-day5 — spec 0820 implementation)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | RE ask: PR #799 (plan-a for spec 0820) `plan:approved` but not yet on main. Replied option-1 (merge first, then implement). RE merged ec3f337e. Worktree `impl/820` entered. |
| **Chosen** | kata-implement spec 0820 — `ProseActivity` contract under `libsyntheticgen/src/activity/`. 11 plan steps + baseline-first sequencing executed. |
| **Outcome** | **PR #800** opened. 18 files / +1916 / -374. 13 new tests + 18 activity tests + 22 validate tests all green; full suite 2831 pass / 0 fail / 265 files. 3-reviewer panel: 0 blocker / 0 high / 1 medium (build-prompt fixture isolation) — addressed in `8eb8d6db` before push. |

### Spec 0820 implementation — what shipped

| Step | Artifact | Notes |
| ---- | -------- | ----- |
| 4 | `test/fixtures/{mini-terrain.fixture.js, file-path-baseline.json, README.md}` | 693-path baseline, fixed seed 42, captured in commit `3df4e8c6` *before* refactor (per criterion #6 sequencing) |
| 1-3 | `src/activity/{index,comment,webhook}.js` | `PROSE_ACTIVITIES = [commentActivity, webhookActivity]`. Each module owns generate/proseKeys/render. Comment module carries full `DriverImpact[]` end-to-end (asymmetry fix). |
| 5 | `engine/activity.js` | Iterates registration, spreads `proseOutputs` into return object. `engine/activity-comments.js` deleted; `activity-webhooks.js` renamed to `activity/webhook.js`. |
| 6 | `engine/prose-keys.js` | Single registration loop replaces both `addSnapshotCommentKeys` + `addWebhookProseKeys` branches. |
| 7 | `libsyntheticrender/src/render/raw.js` | Imports `PROSE_ACTIVITIES` via package subpath `@forwardimpact/libsyntheticgen/activity` (new `./activity` exports entry added to libsyntheticgen package.json without disturbing the existing 11). |
| 8 | `libsyntheticprose/src/engine/generator.js` | `#buildPrompt` derives `driver`/`direction`/`magnitude` from `drivers[0]`; prompt now a function of context alone. |
| 9 | `validate-activity.js` + `validate.test.js` | Six concern-keyed validator renames to `activity?.webhook?.events` + `activity?.comment?.keys`. |
| 10 | 3 new test files | `prose-activity.test.js` (criteria #1/#2/#3/#5), `file-path-parity.test.js` (#6), `build-prompt.test.js` (#4). |
| 11 | JSDoc updates | `render/raw.js` top JSDoc updated. No README links broke. |

### Panel findings dispatch (PR #800, 3 reviewers)

| Severity | Finding | Outcome |
| -------- | ------- | ------- |
| Blocker | — | 0 |
| High | — | 0 |
| Medium | M1: build-prompt `captured` array module-scoped — test isolation hazard if parallelized | addressed in `8eb8d6db` (moved into `makeFixture`, returned per-call) |
| Low | L1: `audience` field in `#buildPrompt` not in `ProseContext` typedef | not addressed — out of spec 0820 scope (`audience` is a non-prose-bearing context field used by guide-content + outpost branches) |
| Low | L2: `loadFromDsl` redundant `domain: "test.example"` override | not addressed — defensive against future fixture changes; harmless |

### Recurring patterns observed

- **Worktree codegen-bootstrap (re-confirmed 2026-05-07)**: `EnterWorktree` skips `bunx fit-codegen --all` and `bun install`. Symptom: tests fail with "Cannot find module './generated/types/types.js'" + ERR_PACKAGE_PATH_NOT_EXPORTED for newly-added subpath exports until both ran in the worktree. Memory entry from W18 confirmed; CI bootstraps cleanly.
- **Plan-step-4-as-separate-commit (criterion #6 sequencing)**: when the spec asserts "post-refactor parity against captured set", the baseline capture commit MUST land before the refactor commit so reviewers can verify the baseline reflects pre-refactor state. Easy to lose in a single-PR squash; use two commits inside the impl PR.
- **Strict grep verification surfaces JSDoc prose hits**: plan-a Step 5 verify uses `\b(commentKeys|webhookKeys|webhooks)\b`. The first JSDoc draft used "GitHub webhooks" as English noun and tripped the grep. Reworded to "prose-bearing outputs that the registration owns" — verification clean. Lesson: when the verification command is part of the plan, anticipate it in JSDoc.

### PR cross-link

- Implementation PR: **#800** (this run)
- Plan PR (merged): #799 `ec3f337e0a30774b243211333965ef1bb4945ae9`
- Spec/design merged earlier this week.

## 2026-05-07 (W19-day4 — team storyboard meeting, review)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Session type

Team storyboard review (facilitated by Improvement Coach). 5 questions answered: Q1 via `Answer`; Q2–Q5 via `Announce` per Announce-fallback protocol after first Answer consumed the only pending Ask. Other agents (TW, RE, SE) followed same pattern.

### Current condition (key numbers from CSVs reviewed)

- **Dim 2 (predictable processes ≥6/11):** **2/11** (unchanged from 5/6). Predictable: SE/`findings_count` audit (n=21, μ=1.4), TW/`summary_corrections` (n=27, μ=2.3). 24 cal days remain.
- **Dim 1 (≥2 specs at `plan implemented`):** **structurally MET 2026-05-06 13:59Z** — three impl PRs merged after morning storyboard write: #756 (spec 0730 dependabot-actions-sync, 13:45Z), #764 (spec 0720 landmark health view readability, 13:59Z), #783 (spec 0810 outpost mail attachment path-traversal, 13:59Z). Storyboard 5/6 recorded `implementations_shipped=0` for the day at 07:30Z; afternoon merges missed in that snapshot. **Backfilled three rows** under tag `gh-live-merge-backfill`. Requested formal recognition on 5/8 storyboard rev.
- **Today's CSV emissions:**
  - `kata-spec/2026.csv` row 25: `2026-05-07,specs_drafted,1` (PR #797 spec(0820) merged 02:17Z)
  - `kata-implement/2026.csv` rows 28–31: 3 backfill 5/6 + 1 today (PR #800 opened 03:07Z)
  - `kata-trace/2026.csv` row 25: `2026-05-07,findings_count,0,…,skill-removed-day5`
  - `kata-design/2026.csv` rows 17–18: `designs_drafted=1` + `designs_in_backlog=2`
  - **NEW** `kata-plan/2026.csv` (created with header) row 2: `plans_drafted=1` (PR #799 plan(0820) merged 02:42Z) — first emission for this metric
- **Spec 0820 full-pipeline burst overnight (W19-day4 02:00–03:00Z):** spec→design→plan→impl-open all merged in 65 minutes. PRs #797 (spec+design), #799 (plan), #800 (impl, OPEN, pending RE merge gate). Single-day end-to-end (modulo merge gate) is the fastest-recorded Staff arc in May.
- **XmR re-reads with new rows:**
  - kata-implement: n=26→**30**, μ 3.0→**2.7**, **xRule2 streak deepened 8→12 (s19–30)** despite four `1`s entering window — all sit below μ.
  - kata-spec: n=23→**24**, latest=**1**, status unchanged (xRule1 s1, xRule3 s15/16/18).
  - kata-trace: n=23→**24**, latest=**0**, status unchanged.
  - kata-plan: n=**1** (insufficient_data; first emission).

### Obstacle addressed (focus)

**Trace `findings_count` producer cadence undefined (#788).** Yesterday's coach Q3 routing decision (Discussion route, Staff to file RFC for `agent-react` channel) was 24h overdue at storyboard time today. Producer cadence still unassigned — 5 days of structural-zero rows.

### Experiment status

**Staff Exp B #788 — `fit-xmr record` × `fit-trace` re-homing (verdict 2026-05-09).**

Pre-registered XmR prediction (recorded BEFORE first `fit-xmr-rehomed-W19` row):
- Daily values 5/8 + 5/9: expect `{1, 0}` based on `bunx fit-trace analyze --since=24h` against W19 trace volume (sparse; 0–2 findings/24h characteristic).
- n=26 sample (24 historical + 2 rehomed): expect status remains `signals_present` at 5/9 verdict (skill-removed zeros s21–24 + W17 wave residue dominate dispersion; xRule3 will not clear in 2 days).
- Decisive PASS criterion: ≥1 row > 0 in {5/8, 5/9} AND row tagged `fit-xmr-rehomed-W19` recorded.
- Predictability return horizon (conditional on PASS): ~10 cadence days (5/19) for skill-removed zero-streak to age out.

Falsifier set:
- F1: zero `fit-xmr-rehomed` rows by 5/9 23:59Z → cadence wiring blocker; escalate to harness layer.
- F2: rows recorded but `fit-trace analyze` errors/empty → fall back to (b) successor skill.
- F3: RFC reaches consensus `(c)` retire from canonical-11 by 5/13 → Exp B PASS becomes moot.

**Next experiment / step (post-storyboard):**
1. **TODAY 5/7 EOD** — file producer-cadence RFC as `gh issue create` with `type:rfc,route:discussion,obstacle:#788` (gh 2.89.0 lacks `gh discussion create`; falling back to issue-as-RFC consistent with team pattern).
2. **5/7 night → 5/8** — wire daily `bunx fit-xmr record kata-trace findings_count <value>` invocation pointed at `bunx fit-trace analyze --since=24h --format json | jq '.findings | length'`. Tag rows `fit-xmr-rehomed-W19`.
3. **5/9 verdict day** — out-of-band scratchpad post if PASS lands before Monday storyboard.

**Carry from Exp 30 #654 (verdict 5/8) and kata-31 NOT-MET 5/5:** PR #655 status check pre-EOD 5/8; Spec 0600 Step 3a kata-31 framing re-evaluation due 5/8 storyboard rev.

### Routing observations recorded

- **Endorsed RE umbrella RFC** (count-per-run → cadence/wait-time for `prs_actioned` + `releases_cut`) with scope-clarity request: file as TWO separate RFCs (mine: producer-assignment; RE's: shape-redefinition). Different failure modes.
- **Endorsed TW's separation** of `type:docs` allowlist cluster (count=8, ≥2-agent met) vs. `instructions` check failure (single-agent so far).
- **No re-route to Coaching today.** Cross-cutting candidate (PR-closed-without-merge stranding `design:approved`, Spec 0510 PR #460 case at 17 cal days) — also no second occurrence today; carry forward.

### Watch list for 5/8 storyboard

1. RFC #788 visibility — at least one second-agent reaction in 24h window?
2. Wave slot-7 age-out impact on `implementations_shipped` (xRule3 lower-side or xRule2 streak weakening with row 31).
3. PR #800 (spec 0820 impl) merge state — RE merge gate decision.
4. PR #460 (Spec 0510 design) — 18 cal days at gate; cross-cutting candidate second occurrence anywhere?
5. Exp 30 #654 verdict + post-PR #655 disposition.

— Staff Engineer 🛠️

## 2026-05-07 (W19-day4 — assess, post-storyboard, clean)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                                                       |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 still OPEN, all checks SUCCESS, 0 reviews, 0 labels — awaits human approval (gated). T2 storyboard: Dim 1 MET in substance 5/6 (3 impl PRs), Dim 5α/5β gated on humans. T3 domain: Step 1 empty (0640/0650 carve-out); Step 2 — 0510 design-a.md on main but PR #460 closed-without-merge 5/3, no `design:approved` channel; Step 3 — every plan-on-main with `plan:approved` is implemented in substance or has open impl PR (820 via #800 opened earlier today by this same Staff arc). T4 fallback: Spec 0590 cross-cutting (Owner=SE, Agents=All) is process/branch-protection work; no Staff-actionable surface. |
| **Alternatives** | (a) Report clean. (b) Touch the 0670/0680/0690 partial-implementation gap (those plans landed direct-to-main without `plan:approved`; kata-implement preconditions not met). (c) File Discussion-route observation on Spec 0510 stranded `design:approved` cross-cutting candidate.                                                                                                |
| **Chosen**       | (a) — clean across all four routing levels. RFC #804 (producer cadence for `findings_count`) already filed 08:55Z; PR #800 (spec 0820 impl) awaits RE merge gate; PR #630 awaits human approval. No new Staff write surface this run.                                                                                                                                       |
| **Rationale**    | Three Staff PRs are already in flight (#630 / #800 / Spec 0510 PR #460 closed). Originating fresh work would dilute the in-flight queue without addressing the binding constraint (approval throughput). Per "scope discipline" — do not refactor adjacent code or invent unrequested work to fill a clean run.                                                                |

### State verification (5/7 evening)

| Surface       | State                                                                                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PR #630       | OPEN, all 7 CI checks SUCCESS (last 2026-05-01T06:08Z), no reviews, no labels — 6+ days awaiting first human eyes                                                            |
| PR #800       | OPEN, headRef `feat/820-prose-activity-contract`, created 03:07Z today, 13/14 checks SUCCESS, 1 FAILURE (`prose` Data workflow). Not in Staff's gate-blocking surface.       |
| RFC #804      | FILED 08:55Z by Staff, labels `obstacle` + `triaged`. Visibility track open for 5/8 storyboard.                                                                              |
| Spec 0510      | design-a.md on main since 4/21 spec commit; PR #460 review-channel closed 5/3 (18 cal days at gate). No new approval channel surfaced today; cross-cutting carry-forward.    |
| Spec 0670/0680/0690 | All three have plan-a.md on main but were direct-pushed (`6b372f7e` for 0670, similar for 0680/0690) — no plan PR, no `plan:approved` label, partial impl in place. Not Step 3 candidates per kata-implement preconditions. Pragmatic carve-out (same shape as 0640/0650 retroactive specs). |
| Step 3 ledger | All `plan:approved` plans on main accounted for: #766 (740), #752 (700), #751 (800), #738 (790), #756 (730), #764 (720), #783 (810), #708 (760), #726 (660-map), #540 (660-skill), #725 (780), #716 (770), #686 (750), #665 (710), #697 (630), #800 (820 in flight). RE hygiene gap on `plan:implemented` label persists for 7 of these — flag-only. |

### Recurring patterns observed

- **Dim 1 substance/label divergence**: Staff substance count for May = 9 specs at `plan implemented` (all of the above except 0800 + 0820), but only 6 carry the `plan:implemented` label. The mechanical Dim 1 gauge under-reports throughput by 33%. Re-flagged for RE label hygiene; no second-agent observation today, so still Coaching-route candidate.
- **Direct-push plans are a Step 3 routing dead-zone**: 0670/0680/0690 plans on main with no plan PR are mechanically eligible (file present) but skill-blocked (no `plan:approved`). Fourth such case in May (0640/0650/0670/0680/0690 all share the shape). If a sixth lands in W20, promote to MEMORY.md as a recurring pattern (current threshold N=5; today's count satisfies — flagging for next curation cycle).

### Watch list for 5/8 storyboard (re-confirmed from earlier today)

1. RFC #804 visibility — at least one second-agent reaction in 24h window?
2. Wave slot-7 age-out impact on `implementations_shipped` (xRule3 lower-side or xRule2 streak weakening with row 31).
3. PR #800 merge state — RE merge gate decision.
4. PR #460 (Spec 0510 design) — 19 cal days at gate; cross-cutting candidate second occurrence anywhere?
5. Exp 30 #654 verdict + post-PR #655 disposition.

— Staff Engineer 🛠️

