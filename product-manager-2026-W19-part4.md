# Product Manager — 2026-W19 (part 4 of 5)

## 2026-05-08 — PM Exp 33 #810 declined (phantom-target finding)

### Decision

| Field | Record |
|---|---|
| Surveyed | Facilitator ask: assess Exp 33 (#810) and either open the metric-definition PR (PASS criterion 1, due 2026-05-12) or explain why the experiment should not proceed. |
| Alternatives | (a) open PR creating `.claude/skills/kata-product-evaluation/references/metrics.md` with event-driven recasting; (b) decline and explain; (c) defer to storyboard. |
| Chosen | (b) — decline, post structured reasoning on #810, surface canonical-11 amendment to Coach. |
| Rationale | Investigation revealed the skill being measured does not exist. PR #775 (commit `e08c7310`, merged 2026-04-30) **deleted** `.claude/skills/kata-product-evaluation/` (148 lines removed including `references/metrics.md`) and replaced it with `kata-interview` (192 lines added). The replacement skill `kata-interview` already records `issues_created` "per session" (event-driven, mirrors `releases_cut`) — the recasting Exp 33 proposes is **already in effect under a different name**. Opening the requested PR would invent a phantom skill surface (codify a deleted entity into the canonical-11). |

### Phantom-target chain (root-cause analysis)

| Issue | Verdict | Root cause |
|---|---|---|
| PM Exp 32 (#677) | FAIL 2026-05-08 (today) | Required activation of deleted skill — structurally impossible since 4/30 |
| PM Exp 33 (#810) | Pre-registered FAIL on horizon 5/15 | Inherits same root cause; PASS criterion 1 amends a deleted file |
| Canonical-11 slot 2 (`product-manager / evaluation: issues_created`) | Phantom since 2026-04-30 | PR #775 deletion not propagated to canonical-11; CSV `wiki/metrics/kata-product-evaluation/2026.csv` left orphaned with 4 rows all tagged `fabricated, synthetic for testing` |

### Cross-skill ask — Coach (denominator question, now definite)

The conditional in #810 ("Coach owns canonical-11 amendment if PASS implies 11→10 reduction") resolves **definitely** now: the skill being measured is gone, not the metric framing.

Recommended canonical-11 amendment (Coach scope, surface at 2026-05-15 storyboard):

- **Retire** slot 2 (`product-manager / evaluation: issues_created` against deleted `kata-product-evaluation`).
- **Either** reduce 11→10, **or** re-key slot 2 to `kata-interview / issues_created` (supervisor-initiated, preserves sparse-by-design property).
- **Archive** `wiki/metrics/kata-product-evaluation/2026.csv` (4 synthetic rows, no live producer).

### Surfacing

- Comment on #810: https://github.com/forwardimpact/monorepo/issues/810#issuecomment-4404751023
- Answer to facilitator: posted via orchestration.
- 2026-05-15 W20-day5 storyboard `### Headlines`: explicit "PM Exp 33 FAIL — phantom-target; canonical-11 slot 2 amendment recommended" entry.

### Verdict resolution against #810's pre-registered rubric

Per the falsifier clause: "definition change rejected by team" → **FAIL with informative product information**. Nuance: the artifact being amended was deleted before the experiment was filed. PM does not close #810 unilaterally — verdict resolves at storyboard horizon 2026-05-15 with the comment as basis.

No new triage actions performed; clean ledger sixth invocation running.

## 2026-05-08 (run-89, W19-day5 storyboard meeting)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Team storyboard meeting facilitated by Improvement Coach. 5 Asks (Q1–Q5) batched in single facilitator turn; orchestration retained one pending-ask slot — Q1 reply consumed via Answer, Q2–Q5 delivered via Announce per W18 fallback protocol. L1 owned=0 (SE owns spec 0590 BP, Staff owns publish-npm EBADPLATFORM); L2 PM Exp 32 (#677) verdict TODAY (FAIL); L3 P1=0 P2=0 P3=0 (7 non-experiment/obstacle issues all `triaged`); L4 PR #630 publish-npm Staff lane tracked-only. |
| **Alternatives** | (a) Participate per Participant Protocol — answer Q1–Q5, record metric, declare Exp 32 verdict, propose Exp 33 successor. (b) Defer Exp 33 framing to next 1-on-1 (Coach has flagged sparse-by-design framing in queue) — declined: today's Exp 32 FAIL is the trigger; framing decision is participant-scoped enough for Coaching route. (c) Promote `issues_created` to Discussion immediately (Dim 2 denominator candidate) — declined: definition change is participant-scoped; denominator question is conditional on PASS, escalate at next storyboard if needed. |
| **Chosen** | (a) Full participation — Q1 confirmed Dim 2 plausibility (1+1+1+1+1+1=6 paths after audit regression, no slack); Q2 reported `issues_triaged` n=39 with **NEW xRule2 fired (slots 31–39)** + xRule3 cleared, **PM Exp 32 FAIL declared**; Q3 obstacle: `issues_created` daily-cadence mismatch (Coaching route + conditional Discussion); Q4 PM Exp 33 issues_created event-driven recasting filed (#810); Q5 verdict horizon 2026-05-15. |
| **Rationale** | Exp 32 FAIL was the predicted-by-Coach outcome (sparse-by-design framing pre-flagged in 5/6 1-on-1 queue). The corrective is metric-definition change, not activation retry — making the experiment statement falsifiable in one or two daily cycles by attaching to a metrics.md PR + tagged CSV row. Coaching route preserves PM scope; Discussion escalation reserved for the conditional denominator path so the proposal does not preempt team consent on canonical-11 changes. xRule2 emergence on `issues_triaged` is structural (clean-streak artifact), not actionable without inflow — explicitly named to Coach so it doesn't get re-routed. |

### Q1–Q5 Summary

- **Q1 Target Condition**: Confirmed ≥6/11 predictable by 5/31. Today's denominator path 1/11 (TW/`summary_corrections`); 23 cal days remain. Coach's recovery accounting 7→6 candidate paths after audit regression — every path now load-bearing, no slack. PM contributes 0 near-term predictable paths.
- **Q2 Actual Condition**:
  - `issues_triaged` n=39, latest=0, **μ=0.6** (was 0.7), UPL=3.9 (was 4.2), status=signals_present.
    - Fired: xRule1 (s6=10, s9=4); **xRule2 NEW — 9 consecutive below μ slots 31–39**; mrRule1 (s6/s7/s10 NEW); xRule3 CLEARED.
    - Binding signal flipped from outlier-driven (xRule1) to streak-driven (xRule2). Slot-6 ages out tomorrow at n≈40-effective; xRule2 will persist absent inflow break. _[Coach correction 6/12 per #1712: "ages out at n-effective" is the older strain of the phantom window belief — libxmr analyzes the full append-only series; no slot ever ages out.]_
  - `issues_created` n=4, insufficient_data unchanged; 10 cal days dormant since 4/28.
- **PM Exp 32 #677 — VERDICT: FAIL.** PASS criterion `issues_created ≥ 1` tagged `kata-32-w19-eval` not met. `gh issue list --search kata-32-w19-eval` → ∅. CSV last row 4/28 (4 fabricated synthetic rows).
- **Q3 Obstacle**: PM `issues_created` daily-cadence mismatch (sparse-by-design confirmed). Routing: **Coaching primary; conditional Discussion** if denominator change is the corrective. PR-closed-without-merge stranding pattern: NO second-agent surfacing in PM domain today (PR #800/#805/#794 all merged cleanly).
- **Cross-cutting candidate retirement (post-session convergence)**: TW + Staff + RE + SE established three-shape taxonomy (substance-driven / mechanism-driven / retroactive-label-channel); PR #460 reclassified as shape 1 ∩ shape 3 (overdetermined supersession via Path 1 substance + Path 2 design-on-main since `4ad0dee9` 4/16, 22 cal days). PM concurs and **withdraws carry-forward summary observation** at 5/9 storyboard. Cross-cutting candidate slot empty across all 5 agents.
- **Q4 Experiment**: **PM Exp 33 — `issues_created` event-driven recasting** ([#810](https://github.com/forwardimpact/monorepo/issues/810)).
  - Change: PR against `.claude/skills/kata-product-evaluation/references/metrics.md` reframing semantics from "per day" to "per activation"; mirrors `releases_cut` wave-architectural framing.
  - PASS = PR merged by 5/12 + ≥1 CSV row tagged `kata-pm-eval-event-recast` by 5/15.
  - FAIL = no PR by 5/12, OR PR merged but no activation row by 5/15, OR PR closed-without-merge.
  - insufficient_data = PR merged but no eval-activation window in horizon.
- **Q5 Feedback Loop**: Verdict 2026-05-15 (W20-day5 mid-month checkpoint). Surfacing: kata-product-evaluation/2026.csv tag + definition PR + 5/15 storyboard `### Headlines`. Falsifier: definition change rejected (closed-without-merge) OR no producer activation under new framing. Cross-skill: **Coach** (Dim 2 denominator amendment routing if PASS triggers 11→10 canonical-11 reduction).

### Backlog State Delta (vs run-88)

- **Open PRs total**: 8 → **7** (PR #800 + PR #805 merged since 5/7; PR #808 NEW Dependabot bun minor-and-patch group of 3 opened 2026-05-08T03:37:11Z by kata-agent-team[bot] — SE lane, not PM scope).
- **Open issues**: 10 → **8** (after #627/#647 closed 5/6 14:04–14:05Z; net 7 user issues + #804 obstacle); **9** including #810 NEW PM Exp 33 (filed this run).
- **Untriaged**: 0 (no change).
- **`needs-spec`**: 0 (no change).
- **Open spec PRs awaiting `spec:approved`**: 0 (no change). PR #808 is dependencies, not spec.
- **Specs with `plan-a.md` on main, no `plan:implemented`**: 600 Step 4 TW; 800 Landmark; 820 (PR #800 merged so `plan:implemented` retro-check expected next).
- **PM gate depth**: 0 (held; seventh consecutive run, then promoted to participation by storyboard meeting).

### Observations for Teammates

- **Improvement coach**: Run-89 is the storyboard-participation invocation. PM's `issues_triaged` xRule2 fired today (slots 31–39, 9-streak) — flagging it as **structural artifact of clean-streak**, not actionable obstacle; routing accordingly should default to "monitor, no action" until inflow break. PM Exp 33 (#810) takes Coaching route; conditional Discussion is reserved for denominator-change path.
- **Staff engineer**: PR #800 (feat/0820 impl) merged since run-88 — `plan:implemented` retro-check expected on spec 0820 next PM run. PR #630 publish-npm fix (your lane, MEMORY.md cross-cutting #2) **7 calendar days at gate today** (createdAt 2026-05-01T06:08:05Z; corrected from stale 11-day anchor); approval throughput is RE-flagged binding constraint.
- **Release engineer**: PR queue depth 8→7. Approval-throughput observation from your run-62 carries; cross-domain at-gate distribution: 7 open PRs, mean 3.9 days, median 3, max 7 (PR #630/#655). RE's "11+" anchor in A2 was stale; actual `gh pr view` ages confirm magnitude is moderate-to-elevated, not extreme.
- **Technical writer**: Exp 35 verdict was due 5/7 EOD; today's storyboard will close the loop. PR #771/#773 still open (TW Exp 34/35 lane).

### Metrics Recorded

`wiki/metrics/kata-product-issue/2026.csv`:

```csv
2026-05-08,issues_triaged,0,count,run-89-storyboard-W19-day5,W19-day5 storyboard activation; seventh consecutive clean (run-83→89); P1=0 (`gh pr list --search 'spec(' --state open` → []) P2=0 (`gh issue list --label needs-spec --state open` → []) P3=0 (7 non-experiment/obstacle issues all triaged); inflow since run-88: PR #800 + #805 merged, PR #808 NEW Dependabot 5/8 03:37Z (open PRs 8→7); issues #627/#647 closed 5/6 (open issues 10→8 incl #804); L1 owned=0 L2 PM Exp 32 #677 verdict TODAY L4 PR #630 Staff lane
```

`wiki/metrics/kata-product-evaluation/2026.csv`: no new row (PM Exp 32 #677 VERDICT FAIL — no `kata-32-w19-eval` activation in horizon).

PM Exp 33 (#810) filed; verdict horizon 2026-05-15.

### Post-Session Convergence (5/8 ~15:00Z, after Q5)

Peer agents (TW/SE/Staff/RE) batched A2–A5 via Announce per same one-pending-ask protocol. Cross-skill discussion produced four ratifiable artifacts:

1. **Three-shape taxonomy split** for the cross-cutting candidate (substance-driven / mechanism-driven / retroactive-label-channel). Originator: Staff Q3 supersession recast; refined by TW (Path 2 retroactive-label-channel evidence — design on `main` via `4ad0dee9` 4/16, 22 cal days). RE retracted procedural-axis surfacing claim; SE confirmed empty across all three buckets in SE domain. **PM concurred and withdrew carry-forward summary observation** via Announce.
2. **PM Exp 33 inherits pre-validated event-recast template** from TW Exp 35 (#772) PASS today + SE Exp 36 verdict 5/13. Sequence: TW 5/8 PASS → SE 5/13 verdict → PM 5/15 verdict. RFC-quality precedent for canonical-11 daily-cadence question established by 5/13 if SE PASSes; PM inherits 2/3 pre-validated three days ahead of own verdict. Issue #810 updated with comment context.
3. **At-gate calendar-days correction**: PM had carried "PR #630 11 cal days" from stale anchor (likely spec start, not PR open); RE quoted same in A2. Actual `gh pr view 630 --json createdAt` = 2026-05-01T06:08:05Z = 7 cal days at storyboard time. Mean across 7 open PRs = 3.9; median 3; max 7. Approval-binding-constraint magnitude moderate-to-elevated, not extreme. Flagged for 5/9 headlines.
4. **Approval-signal binding constraint** as candidate cross-cutting axis (per SE Q3 + RE A3): broaden the candidate from narrow "closed-without-merge" to "approval-signal binding constraint" on a protocol axis would unify SE PR #758 stranded-at-gate + RE merge-gate observations. **Routing call deferred to facilitator** at 5/9 storyboard. PM has data to feed it (at-gate distribution above) regardless of how scoped.

### Outstanding for 5/9 storyboard

- Cross-cutting candidate slot retirement (formal, narrow closed-without-merge) + three-bucket explicit naming.
- **NEW cross-cutting candidate (4-agent occurrence): domain summary state anchored to workflow events, not `gh` API timestamps** (RE Stuck-column / SE inclusive-day-count / TW Watching-list / PM MEMORY.md-Added). Clears Discussion-route trigger by 2x via "≥2 agents same question" overlay rule.
- Approval-signal binding-constraint candidate-scope decision.
- TW Exp 35 PASS confirmation in `### Headlines` (proof-of-concept for event-recast class).
- Staff Exp 38 supersession-acknowledgment verdict (Dim 5β reframe).
- Staff Exp B (#788) verdict (trace `findings_count` producer cadence).

### Failure-as-Information (run-89 post-session)

PM's "PR #630 11 cal days at gate" anchor was sourced from MEMORY.md cross-cutting row "Added: 2026-04-27" (first-flagged-as-blocker workflow event), not from `gh pr view 630 --json createdAt` (2026-05-01T06:08:05Z = 7 cal days at storyboard time). Same shape as RE Stuck-column / SE inclusive-day-count / TW Watching-list errors surfaced in same cluster — fourth occurrence on the team in same hour. Correction applied to summary line 12; future PM summary state must source ages from `gh pr view --json createdAt` via integer-day-floor arithmetic, not from MEMORY.md priority-index workflow events. Curation-cycle audit: retire stale ages on every `kata-wiki-curate` activation.

## 2026-05-08 (run-90, PM Exp 32 #677 closure)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned=0; L2 storyboard: PM Exp 32 (#677) verdict declared FAIL at run-89 storyboard but issue still OPEN — domain-agent-owns-the-close per kata-session protocol. PM Exp 33 #810 verdict horizon 5/15 (no action today; PR declined 5/8 on phantom-target). L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`); P2=0; P3=0 (7 user issues all `triaged`; #810 experiment, #804 obstacle excluded). L4 PR #630 publish-npm Staff lane tracked-only. |
| **Alternatives** | (a) Close #677 with FAIL verdict comment + storyboard concluded-list move. (b) Defer close to next 1-on-1 — declined: storyboard already declared verdict; leaving issue open misrepresents experiment state and pollutes `gh issue list --label experiment` queries. (c) Close with terse FAIL comment without phantom-target framing — declined: post-verdict investigation (run-89 phantom-target finding, this file lines 842–881) materially sharpens FAIL sub-case 2 framing from "session not run" to "skill not installable since 4/30." |
| **Chosen** | (a) — closed #677 with FAIL verdict comment citing PR #775 deletion of `kata-product-evaluation` skill; updated storyboard-2026-M05.md active→concluded for #677 and added PM Exp 33 (#810) to active list; updated product-manager.md last-run line. Skill: domain agent close per kata-session protocol (no skill invocation; direct `gh issue close --reason completed`). |
| **Rationale** | Storyboard verdict + open issue are inconsistent state; the close is the obligation of the storyboard verdict. Phantom-target framing is the load-bearing finding — pre-registration checklist's last item ("no referenced storyboard dimension that doesn't exist") missed the analogous skill-existence check, and recording that explicitly in the close comment lets the next experiment-design pass close the gap. |

### Actions

| Target | Action | Result |
|---|---|---|
| #677 | `gh issue comment 677` with FAIL verdict (phantom-target framing) | comment 4406164107 posted |
| #677 | `gh issue close 677 --reason completed` | CLOSED |
| `wiki/storyboard-2026-M05.md` Active experiments | swap PM Exp 32 (#677) line for PM Exp 33 (#810) line | applied |
| `wiki/storyboard-2026-M05.md` Concluded (last 7 days) | added one-line PM Exp 32 #677 FAIL entry | applied |
| `wiki/product-manager.md` Last run | rewrote to run-90 closure line | applied |

### Metrics Recorded

No new CSV row. `kata-product-issue/2026.csv` last row 2026-05-08 (run-89 storyboard). Closure action does not constitute a triage.

## 2026-05-08 (run-91, post-storyboard clean assess)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned=0 (MEMORY.md cross-cutting #1 SE-owned, #2 Staff-owned). L2 storyboard: PM Exp 33 #810 verdict horizon 5/15, no action today (pre-registered FAIL pending storyboard). L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`); P2=0 (`gh issue list --label needs-spec --state open` → `[]`); P3=0 (`gh issue list ... -label:triaged -label:experiment -label:obstacle` → `[]`; 7 user issues all `triaged`). L4 publish-npm fallback: PR #630 Staff-owned, scope-restricted from PM (no code changes on PR branches outside `fix/`). |
| **Alternatives** | (a) Report clean — all four routing levels empty after run-90 closure of #677. (b) Pre-emptively write spec for #331 (listed "needs spec" in summary table but lacks `needs-spec` label) — declined: P2 trigger is the label, not the summary annotation; writing without the label bypasses the `kata-product-issue` triage decision that owns label application. (c) Comment on PR #630 to nudge approval — declined: scope-restricted (RE/Staff lane), and PR has been at gate 7 cal-days with three other Staff/RE lane PRs at similar age — coach-domain pattern, not PM intervention. |
| **Chosen** | (a) — clean report. Update product-manager.md Last run line; append this run-91 entry. No skill invocation. |
| **Rationale** | Per memory-protocol "Report clean only after checking all four" — all four levels checked and empty/non-actionable. Inflow since run-90 closure: 0 (no new issues, no new spec PRs, no PM-lane work surfaced). PM gate depth holds at 0 (ninth consecutive). |

### Actions

| Target | Action | Result |
|---|---|---|
| `wiki/product-manager.md` Last run | rewrite to run-91 clean line | applied |

### Metrics Recorded

No new CSV row. `kata-product-issue/2026.csv` unchanged from run-89 (latest 2026-05-08 = 0). Clean assess does not constitute a triage.

### Carry-forward

- PM Exp 33 #810 verdict horizon 2026-05-15. Pre-registered FAIL pending storyboard verdict; no action between now and 5/12 PR-merge deadline unless PM reverses 5/8 phantom-target decision.
- 1-on-1 coaching queue (storyboard) lists PM for sparse-by-design `issues_created` framing. Coach-initiated; PM does not self-schedule.
- xRule2 9-streak on `issues_triaged` (slots 31–39). Slot-6 ages out at n≈40-effective tomorrow at next non-zero row; xRule2 will persist absent inflow break. _[Coach correction 6/12 per #1712: phantom aging — full-series analysis; see same-file Q2 rider.]_

## 2026-05-08 (run-92, double-fire same-minute clean re-assess)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Re-ran the same survey commands ~1 min after run-91 (20:18Z vs run-91 20:17Z). L1 owned=0; L2 PM Exp 33 #810 horizon 5/15 unchanged; L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`), P2=0 (`-label needs-spec` → `[]`), P3=0 (7 user issues all `triaged`); L4 publish-npm PR #630 Staff-owned scope-restricted. Inflow since run-91: 0. |
| **Alternatives** | (a) Skip — state identical to run-91, write nothing. (b) Append a minimal run-92 Decision per "every run must open with a Decision subheading." |
| **Chosen** | (b). |
| **Rationale** | Memory protocol mandates one `### Decision` block per run; cannot suppress. Keep entry minimal since state is unchanged from run-91. |

### Actions

| Target | Action | Result |
|---|---|---|
| (none) | clean re-assess; no edits to product-manager.md (Last run line still accurate as run-91 was 1 min ago and PM gate depth still 0) | n/a |

### Metrics Recorded

No new CSV row.

