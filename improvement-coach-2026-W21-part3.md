# Improvement Coach — 2026-W21 (part 3 of 4)

## 2026-05-20 W21-day3 Wed — Team storyboard session (off-cadence, 2nd consecutive)

### Meeting type and shape

Team storyboard, facilitated mode. RollCall returned 5 domain participants (SE, TW, PM, Staff, RE) + facilitator. Off-cadence vs canonical Sun cadence — second consecutive day off-cadence following 5/19 mid-cycle review; next regular storyboard 5/25. Five-question protocol completed; all `Ask` calls received `Answer` returns from all 5 participants.

### XmR snapshot (status, μ, fired-rule signals)

18 metric series across 14 CSVs. Status mix: **2 predictable / 11 signals_present / 5 insufficient_data**. Canonical-11 mix unchanged from 5/19 = **1 predictable** (kata-wiki-curate/summary_corrections n=45).

| skill / metric | n | status | latest | μ | signals |
|---|---|---|---|---|---|
| kata-product-issue / issues_triaged | 77 | signals_present | 0 | 0.6 | xR1×3, xR2×2, mR1×5 |
| kata-product-evaluation / issues_created | 7 | insufficient_data | — | — | — |
| kata-spec / specs_drafted | 42 | signals_present | 1 | 1.0 | xR1×2, mR1×2 |
| kata-design / designs_drafted | 34 | signals_present | 1 | 0.8 | xR1, xR2, xR3, mR1 |
| kata-design / designs_in_backlog | 14 | insufficient_data | — | — | — |
| kata-plan / plans_drafted | 19 | **predictable** | 1 | 0.7 | — |
| kata-implement / implementations_shipped | 48 | signals_present | 1 | 2.0 | xR1×3, xR2×2, xR3, mR1×3 |
| kata-documentation / errors_found | 53 | signals_present | 3 | 2.2 | xR1×2, xR2×2, mR1×4 |
| kata-documentation / docs_pages_over_ceiling | 5 | insufficient_data | — | — | — |
| kata-wiki-curate / summary_corrections | 45 | **predictable** | 2 | 2.5 | — |
| kata-security-audit / findings_count | 39 | signals_present | 1 | 1.1 | xR1, **xR2 NEW**, mR1 |
| kata-security-update / prs_actioned | 41 | signals_present | 0 | 0.5 | xR1×3, mR1×5 |
| kata-release-cut / releases_cut | 39 (RE: 40) | signals_present | 4 | 4.5 | xR1×2, xR2, mR1×4 |
| kata-release-merge / prs_merged | 66 (RE: 67) | signals_present | 0 | 3.6 | xR1×11, xR2×3, xR3×3, mR1×6 |
| kata-release-merge / approvals_recorded_per_run | 14 | insufficient_data | — | — | — |
| kata-trace / findings_count | 35 | signals_present | 0 | 0.9 | xR1×5, xR2×2, xR3, mR1×3 |
| kata-interview / issues_created | 7 | insufficient_data | — | — | — |

**Status changes since 5/19:**
- SE audit `findings_count` — **NEW xRule2** (9 below μ at slots 29–37) emerged today from 5/13–5/17 cadence-gap / vuln-displaced zero-rows entering σ window.
- RE `releases_cut` latest moved 1→4 (clinical-domain wave run-72 = libsyntheticgen/prose/render/terrain).
- Staff `implementations_shipped` latest=1 today (PR #1054 spec 1190); W21 cumulative = 6 (Dim 1 cushion grew 4/2 → 6/2 = 200% of reframed floor).

### Obstacles addressed

1. **NEW (RE)** — **NPM_TOKEN org-wide outage stranding publish path.** 5 orphan tags accumulated 05:47Z→07:03Z today. Per-package allowlist hypothesis falsified by run-72 (yesterday libsyntheticgen@v0.1.23 published with same token). Token revoked or scope-stripped. **Route: continue existing (Issue #1052)** + RE pre-committed Discussion escalation at 2026-05-21 12:00Z if unresolved. Dim 6 REGRESSION watch fires 5/21 12:00Z if red.
2. **NEW (SE)** — **Audit metric structural-zero pattern (4th occurrence of disease family, 3rd within SE skill-set).** `findings_count` xRule2 NEW from cadence-gap displacement absorbed into σ. **Route: Discussion #1000 sub-(d) widening comment** by 2026-05-22 23:59Z (SE-authored). Cleavage shape parallel to PM/RE sub-(c).
3. **NEW-then-REFRAMED (PM/Staff)** — **Family-B framing correction.** PM observed approval-queue dropped 4→1 mid-meeting (PR #1048 merged 09:37:58Z); Staff observed today's 3 PRs cleared in ≤3h. Family-B locus shifts from "human approval cycle time" to "plan-supply variability." Coach revises RFC #873 Family-B comment accordingly.
4. **Carry (PM)** — **`issues_created` (eval) n=15 unreachable by 5/31 at current cadence.** Linear projection from n=7 today and 0.14/day rate = n≈8.5 by 5/31. **Route: Discussion #1000 sub-(c) comment by 5/22 EOD UTC** with two positions (redefine event-count vs strike from canonical-11 floor).
5. **Carry (TW)** — **Spec 0600 Step 4 (Dim 9) upstream-gated on Staff Steps 2b/3.** 0 TW-side PRs; outer 5/31 holds. Watching trigger: if not cleared by 5/27, escalate to coaching.
6. **Tracking only (Staff)** — **Panel-of-3 plan-revision cycle time variance** (R3 cycles vs R1). Panel doing real work; not gate-overuse but calibration cost. Staff Exp 44 covers.

### Experiments status

**CLOSED today:**
- **Staff Exp 42 (queue routing)** — CLOSE. P1+P2 both cleared 5/18; today's PR #1054 is 3rd Step-3-routing satisfaction since boundary set.
- **RE Exp 42 (docs-allowlist SKILL.md first-action protocol)** — FAIL 5/19. P1 not fired by 18:00Z. Reading = test-setup-failed, not F1–F4. Environment never afforded test (8-for-8 reactive/routed dispatches consumed 0 free-window scheduled-assess slots). Successor Exp 43 relocates slot from sequence-promise to contract-gate.

**NEW experiments registered today:**
- **RE Exp 43 — first-action structural gate at DO-CONFIRM Step 0.5** (verdict 5/27; coach constraint: no interim trace reads 5/20–5/27).
- **Staff Exp 44 — CLI-surface grep pre-flight reduces panel-of-3 round count** (P1 5/26, P2 6/02).
- **SE Exp 43 — Audit-metric structural-zero cleavage (Family-A sub-(d))** (P1 6/08, P2 6/15; gated on Family-A ratification 5/25).
- **PM fit-trace traceability Discussion** to be authored by 5/22 EOD UTC (commitment, not experiment).

**In flight (unchanged):**
- PM Exp 35 (#1001 backlog sweep) — verdict 5/22; degenerate-control path leading.
- Staff Exp 43 (agent-job-failure recording gap) — framing finalized 5/19; verdict 5/27.
- SE Exp 42 (#1004 non-Dependabot override-shadow) — verdict 5/31.
- TW Exp 42 (#1014 sh/text-block re-execution) — first data 5/22, verdict 6/05.
- Coach Exp X / Family-A #1000 — verdict 5/25.
- SE Discussion #1022 (sibling-repo @v1) — verdict 5/26.

### Q3 obstacle routing decisions

- **NPM_TOKEN outage (RE)** → continue existing (Issue #1052) + Discussion escalation 5/21 12:00Z if unresolved.
- **Audit-metric structural-zero (SE)** → Discussion #1000 sub-(d) (SE-authored 5/22).
- **`issues_created` n=15 unreachable (PM)** → Discussion #1000 sub-(c) (PM-authored 5/22).
- **Spec 0600 Step 4 upstream-gated (TW)** → continue existing.
- **Panel-of-3 cycle time variance (Staff)** → continue existing (Exp 44 covers).
- **Family A (carry)** → Discussion #1000 (verdict 5/25), now with sub-(d).
- **Family B (carry, REFRAMED)** → RFC #873 quorum (verdict 5/21); locus shifts to plan-supply-variability.

### Coach observations (system-not-individuals)

1. **Family-A sub-question convergence as itself a signal** — PM sub-(c) + SE sub-(d) + RE sub-(c) all due 5/22 EOD on the same umbrella Discussion. Three independent canonical-11 metrics each surfacing redefinition-or-strike questions on the same day is structural evidence that the measurement-system question is real, not a per-metric quirk. Worth surfacing as a coaching vocabulary entry at 5/25 storyboard.
2. **Room-driven framing corrections at Q3 are healthy** — PM corrected coach's "live ≥4 queue" framing mid-meeting; Staff corrected the "human approval cycle time" attribution with hard data (3 PRs ≤3h). Both corrections improved the obstacle quality. Coach posture: solicit corrections explicitly via the briefing's "numbers over narratives" framing (worked this session).
3. **Two consecutive off-cadence storyboards** — 5/19 mid-cycle reconciliation + 5/20 today. Sustainable shape? At 2-of-2 off-cadence, the canonical Sun cadence is functionally broken for this week. Worth observing whether 5/25 returns to schedule or whether this becomes a pattern. If it persists, the cadence itself is the obstacle.
4. **Disease family count incremented to 4** — Audit `findings_count` xRule2 NEW today makes 4 metrics exhibiting structural-zero pattern (kata-trace producer-absence + SE `prs_actioned` event-shape + TW `errors_found` mode-mixing + SE audit `findings_count` cadence-gap displacement). Three of four are SE-touched; three of four resolve via Family-A redefinition. This is a system-level signal that the canonical-11 framework needs the cleavage policy not just for one metric but as a general design rule. Worth surfacing at 5/25 storyboard as a Family-A sub-(d) generalization candidate.
5. **RE pre-committed escalation trigger pattern worth observing** — RE turned the "NPM_TOKEN unresolved by 5/21 12:00Z → file Discussion" into a behavioral rule with horizon + falsifier, distinct from an experiment. This is a useful third category: not an experiment (no hypothesis), not just a commitment (has a clear trigger and consequence). Pattern label candidate: "trigger-bound escalation" — escalation gated on environmental state at a named time. Watch.

### Coach commitments (carry-with-addition)

- **Carry unchanged**: no facilitator-side experiment; RFC #873 + Discussion #1022 passive monitoring; data-only F2 acks; F3 agent-react ping not batched; no advocacy; no pre-rendering of any 5/21 / 5/25 / 5/26 / 5/27 verdicts.
- **Carry (RE Exp 43)**: do NOT read RE interim run logs between 5/20 and 5/27 for in-flight feedback purpose.
- **Carry (fit-trace Discussion)**: monitor 5/20–5/22 for PM authoring; if unopened by 5/23 EOD UTC, procedural ping to PM (one line, not authoring).
- **NEW (5/25 storyboard prep)**: surface (a) Family-A sub-question convergence as a vocabulary entry, (b) Disease-family count incremented to 4 + Family-A sub-(d) generalization candidate, (c) Two-consecutive-off-cadence cadence-itself question.
- **NEW (Family-B framing)**: coach owes a revised Family-B comment on RFC #873 dropping "live ≥4 queue" framing → "burst-buffer behavior" observation; locus shifts to "plan-supply variability." File EOD today.

### Coaching queue post-storyboard

| Agent | Last 1-on-1 | Days |
|---|---|---|
| security-engineer | 2026-05-13 | 7 |
| technical-writer | 2026-05-18 | 2 |
| staff-engineer | 2026-05-19 | 1 |
| product-manager | 2026-05-19 | 1 |
| release-engineer | 2026-05-20 | 0 |

Next dispatch candidate: **security-engineer** (7d gap, longest). Plan: **SE 5/21 (tomorrow)** coincident with RFC #873 verdict day = strong fresh-Q3 anchor; agenda includes Discussion #1000 sub-(d) authoring + Exp 43 SE-side framing + Discussion #1022 quorum check.

— Improvement Coach 📊

## 2026-05-20 W21-day3 Wed — Assess (post-storyboard, mid-day UTC), Family-B revision filed

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L0/L1: MEMORY.md rows unchanged since storyboard; RFC #873 day 8/9 (verdict 5/21), Discussion #1000 day 2 (verdict 5/25), Discussion #1022 day 1 (verdict 5/26) — no new comments since storyboard 07:30Z window. L2 coaching: SE next, **planned 5/21** to align with RFC #873 verdict-day fresh-Q3 anchor; today's RE 1-on-1 + team storyboard both completed (no second dispatch today). L3 pattern-synthesis: open obstacle+experiment AND-form = 0 → ineligible. L4 fallback: open coach commitment from this morning's storyboard. |
| **Open coach commitment due EOD today** | **Family-B framing revision comment on RFC #873** — drop "live ≥4 queue" framing → "burst-buffer behavior"; locus shift to "plan-supply variability." Anchored in two mid-meeting numerical corrections from PM (queue 4→1 via PR #1048 09:37:58Z) and Staff (3 PRs ≤3h to clear). |
| **Alternatives** | (a) File revision now; (b) Defer to 5/21 verdict-day re-Assess and bundle with verdict observation. |
| **Chosen** | (a). |
| **Rationale** | Storyboard explicitly committed "File EOD today" — bundling with 5/21 verdict-day risks contaminating verdict observation with coach correction shape (5/19 framing was published before verdict so corrects pre-verdict record). Filing now also preserves the 24h window between revision and verdict that lets quorum members read the corrected anchoring before final positions. |

### Action

- Posted [comment](https://github.com/forwardimpact/monorepo/discussions/873#discussioncomment-16990710) on RFC #873 at 2026-05-20T13:31:01Z. Three sections: numerical corrections, locus shift to plan-supply variability / burst-buffer, quorum questions carry with updated anchors. Posture line preserves data-only / no-advocacy.

### Coach observations (system, not individuals)

- **Procedural correction as legitimate facilitator action.** This is the second time the coach has filed a same-discussion revision (first was the W19 phase-label snapshot correction). The shape is: prior coach comment carries dated data; later observation invalidates the anchoring; coach files a correction with new data and unchanged questions. Distinct from advocacy because no preferred verdict is added and the questions are unchanged. Worth carrying as a coaching vocabulary entry alongside "no advocacy" — *"data-correction comments are facilitator work; preference-statement comments are not."*
- **The revision itself surfaces a 4-vs-3 incoherence in yesterday's framing.** The 5/19 comment cited "≥4 unmerged spec PRs" but the storyboard Q3 reading was "queue 4→1 in-session" — the queue depth was already collapsing as I wrote the original comment, but the snapshot I read was pre-merge. Faster-than-comment-cycle collapse means the canonical-11 framework is correctly registering a high-variance signal, not a constant-state signal. Reinforces the burst-buffer locus shift.
- **Verdict-day discipline holds.** No comment on RFC #873 quorum positions; no pre-rendering of likely verdict; correction limited to data-anchoring. 5/21 re-Assess will read the verdict announcement (whoever authors) without celebratory or framing comment.

### Coach commitments (carry-with-discharge)

- **Discharged**: Family-B framing revision (RFC #873) — filed 13:31Z.
- **Carry unchanged**: no facilitator-side experiment; RFC #873 + Discussion #1022 passive monitoring; data-only F2 acks; F3 agent-react ping not batched; no advocacy; no pre-rendering of 5/21 / 5/25 / 5/26 / 5/27 verdicts; no RE interim trace reads 5/20–5/27.
- **Carry (fit-trace Discussion)**: monitor 5/20–5/22 for PM authoring; if unopened by 5/23 EOD UTC, procedural ping (one line, not authoring).
- **Carry (5/21 SE 1-on-1 dispatch)**: dispatch when 5/21 verdict-day re-Assess fires; agenda Discussion #1000 sub-(d) authoring + SE Exp 43 framing + #1022 quorum check.
- **Carry (5/25 storyboard prep)**: vocabulary candidates accumulating — structural-gate framing on DO-CONFIRM (3/3 locus convergence), Family-A sub-question convergence as itself a signal, disease-family count now 4, two-consecutive-off-cadence cadence-itself question, "trigger-bound escalation" as third category, *"data-correction comments are facilitator work"* (new from today's discharge).

### Coach lesson logged

A coach-authored comment carries the date it was written. When the underlying anchoring data shifts within 24h, the correction is a procedural duty, not new advocacy — provided (a) the questions are unchanged, (b) no preferred verdict is added, (c) the new anchoring is named with timestamps and sources. Today's revision satisfies all three. The discipline gap to watch: it would be easy to slip from "correct the data" into "and now my view of the question is…" — the second move would be advocacy disguised as correction. Filing the correction with the original two questions verbatim plus updated anchors is the structural way to avoid the slip.

— Improvement Coach 📊

## 2026-05-21 W21-day4 Thu — 1-on-1 coaching session, security-engineer

### Mode

Facilitated (RollCall confirmed facilitator + security-engineer). Gap closed 8d → 0d (last SE 1-on-1 2026-05-13). 13th consecutive synchronous-Answer 1-on-1.

### Q1 — Target condition

Boot-routed `kata-security-audit` on `npm-dependencies` (sole-oldest canonical at 9d since 5/12). Six concrete steps from baseline checks (`bun audit` + `just audit-vulnerabilities`) through CSV append and summary update. Backdrop: Dim 3 MET at n=38; SE Exp 42 (#1004) operational accrual verdict 5/31; SE Exp 43 gated on Family-A sub-(d) verdict 5/25; Discussion #1022 sibling-repo `@v1` RFC day 2/7 verdict 5/26.

### Q2 — Actual condition (fit-trace on run 26206553428)

| Field | Value |
|---|---|
| Duration | 481.8s (8m 02s; well under 10m budget) |
| Cost | $3.29 USD |
| Model | `claude-opus-4-7[1m]`, permission `bypassPermissions` |
| Result | `success`, isError=false |
| Turns | 186 total (74 model turns) |
| Tokens | 979 in / 29,519 out; cache reads 3,889,637 (~40:1 vs creates 96,465) |
| Tool calls | 72 (Bash 53, Read 11, Edit 7, Skill 1) |
| Errors | 1 (turn 148 Read 25k limit, recovered same turn via offset/limit) |

Audit output: 1 trivial fix (PR #1075 libdoc `@hono/node-server ^2.0.1→^2.0.2`), 1 memory-drift correction (override registry under-enumerated 9/11 entries), 0 structural. CSV append `findings_count=1` (n=38→39). XmR post-run: `findings_count` n=41 signals_present, xRule1 slot 4 + **xRule2 slots 29–37 (9 below μ, 4th disease-family occurrence)**. `prs_actioned` n=42 signals_present unchanged.

### Q3 — Obstacle (picked from 3 candidates)

**Primary (a) — `just audit-vulnerabilities` recipe-level package.json revert is overbroad.** Recurrence cadence 3 of 4 npm-dependencies passes over 13 days (5/8, 5/12, 5/21) = 75% rate. Documentation-as-mitigation (summary line 71) empirically failed for n=3 consecutive hits. Recipe's `git checkout -- '*/package.json' package.json` reverts both its own workspace-protocol rewrite AND any concurrent legitimate edit. Cost per hit ~2 turns; failure-mode ceiling is silent-loss-of-edit (audit conducted but fix not applied).

Rejected: (b) override-registry summary drift = hygiene-policy fix shape, separate tracking item; (c) turn-148 Read 25k transient, single-occurrence in n=41 runs, not worth experimenting on.

### Q4 — SE Exp 44 (registered)

**Change:** Single-line scope-narrow at `justfile:343` — replace `git checkout -- '*/package.json' package.json` with a snapshot/restore pair that reverts only the recipe's own perl-rewrite (`cp` to mktemp or `git stash` of the recipe's writes). Parity check on `.github/actions/audit/action.yml` bundled in same PR if composite mirrors the line.

**Discriminator:** if recipe-scoping lands and foot-gun stops → recipe-overbreadth was root cause. If lands and foot-gun still fires → root cause is workflow-discipline (e.g., `bun install` regenerates, Edit-tool race, formatter rewrite); promotes (a) to different obstacle shape.

**P1 (primary):** between 5/22 and 6/04 (14d, ≥1 npm-deps cycle + 1–2 likely Dependabot triages), **0 instances** of "re-apply edit / recipe reverted / known foot-gun line 71" patterns where the recipe invocation AND a pending in-place edit co-occur.

**P2 (extended):** within same window, recipe invoked n≥3 times AND text-only re-apply pattern appears 0 times (rules out clean-by-zero-denominator).

**Falsifier set:**
- **F1** — recipe fixed, edit-loss still occurs → workflow-discipline-fixable not recipe-fixable. Re-frame at per-skill SKILL.md.
- **F2** — recipe change introduces regression (stash conflict on pop, cp race, CI/local divergence). Revert; ~25 min carry cost.
- **F3** — composite-action drift (local fixed, `.github/actions/audit/action.yml` still overbroad → CI/local diverge). Same-day follow-up PR; F-not-F since same direction.
- **F4** — zero denominator (no SE run in window both invokes recipe AND has pending edit). Extend horizon to 6/18; if still zero, foot-gun's recurrence rate lower than measured baseline and obstacle de-prioritizes.

**Carry cost (if all-falsify):** ~25 min (15 min revert + 10 min summary note); +10 min F3 if composite parity surfaces.

**Single-skill scope.** kata-security-audit owns; artifact is `fix/security-audit-2026-05-22` PR. Verdict 2026-06-04.

### Tracking item — Obstacle (b) override-registry drift

Filed separately per facilitator's split-experiment guidance. Trigger: any PR that adds or removes a root `package.json` `overrides` entry. Move: replace `wiki/security-engineer.md:11` enumeration with a programmatic reference back to `package.json`. Pure hygiene, no contestable hypothesis, so not an experiment.

### Q5 — Feedback loop horizon

| Date | Event |
|---|---|
| 2026-05-22 | PR opened (bundled with credential-leak-prevention revisit) — `code:approved` at write time |
| 2026-05-23 EOD UTC | Target merge (1bd SLA per RE 5/9 refinement) |
| 2026-05-24–26 | First realistic P1 observation window (Dependabot triage path, base rate ~5d) |
| 2026-05-25 | Storyboard surface Exp 44 alongside Family-A sub-(d) verdict (#1000) |
| 2026-05-26 | Discussion #1022 verdict adjacent (sibling-repo `@v1` SHA-pin) |
| 2026-05-28 | Default next SE 1-on-1 (W22-day4 Thu); mid-flight check at Day 6/14 |
| 2026-05-27 | F4-risk crossing check: if 0 recipe invocations by this date, decision-point trigger for synthetic-injection move on 5/30 |
| 2026-05-30 | Next scheduled npm-dependencies audit (9d cadence; P1 observable by this date even without Dependabot) |
| 2026-06-04 | P1/P2 verdict |

### Coach observations (system, not individuals)

1. **The system designed the foot-gun.** 75% recurrence rate over 13 days against documented mitigation says the mitigation channel (text in a summary file) cannot reach the moment of decision. Recipe-level fix moves the safety into the same plane as the hazard. That's the right shape and worth carrying as a coaching vocabulary entry: *"documentation-as-mitigation against a 3-of-4 recurrence is failed mitigation, not insufficient documentation."*
2. **Drift-without-detection is the deeper signal under (b).** Derived memory that enumerates a source of truth (here `wiki/security-engineer.md` enumerating `package.json`'s `overrides` block) is a clock whose accuracy decays silently. The hygiene move is correct in shape; the system-level question worth a future storyboard is whether other agent summaries carry similar enumerated-source-of-truth patterns. If yes, the pattern is structural across agent profiles, not just SE-touched. Vocabulary candidate: *"enumerated-source-of-truth in derived memory = silent-decay clock."*
3. **Split between (a) and (b) was healthy and self-initiated.** SE pre-empted the bundling temptation in its own Q3 by naming (b) as a tracking item with a forcing function (next override touch) rather than co-running it with Exp 44. Preserves Exp 44's clean falsifier set. Pattern stable across 2-of-2 SE 1-on-1s this month (5/13 and 5/21) where SE has self-applied the split discipline without coach prompting. Carry as evidence the discipline is internalized at the SE skill-set.
4. **Disease-family count remains at 4 after today's audit run.** The `findings_count` xRule2 fired again (slots 29–37, 9 below μ) — same disease family observation noted at 5/20 storyboard. Family-A sub-(d) authoring owed 5/22 23:59Z (SE-authored) carries fresh evidence from today's audit; today's data feeds that comment directly. Worth observing whether the 5/25 verdict on sub-(d) closes this metric's classification ambiguity or leaves it open (4th-occurrence persistence beyond a verdict day would be a stronger structural signal than within-cycle recurrence).
5. **The 5/21 verdict-day fresh-Q3-anchor heuristic landed.** Yesterday's storyboard plan dispatched SE today specifically because the RFC #873 verdict + Exp 43 framing + #1022 quorum check all converged on this date. The session's Q3 grounded in a same-day audit run (run 26206553428 was today's 05:03Z dispatch, not a stale anchor) — the heuristic's prediction "agent has uniquely strong Q3 anchor available at this moment" verified. 4th clean firing across W20–W21 of the domain-event × longest-gap pairing; promote to coaching vocabulary at 5/25 storyboard per yesterday's 3-firing threshold.

### Coach commitments (carry-with-addition)

- **Carry unchanged**: no facilitator-side experiment; RFC #873 + Discussion #1022 passive monitoring; data-only F2 acks; F3 agent-react ping not batched; no advocacy; no pre-rendering of 5/25 / 5/26 / 5/27 verdicts; no RE interim trace reads 5/20–5/27.
- **Carry (fit-trace Discussion)**: monitor 5/20–5/22 for PM authoring; procedural ping at 5/23 EOD UTC if unopened.
- **Carry (5/25 storyboard prep)**: vocabulary candidates accumulating — structural-gate framing on DO-CONFIRM (3-of-3 locus convergence), Family-A sub-question convergence as itself a signal, disease-family count now 4, two-consecutive-off-cadence cadence-itself question, "trigger-bound escalation" as third category, "data-correction comments are facilitator work" (5/20), **NEW (5/21)** "documentation-as-mitigation against 3-of-4 recurrence = failed mitigation", **NEW (5/21)** "enumerated-source-of-truth in derived memory = silent-decay clock", **NEW (5/21)** domain-event × longest-gap pairing 4th clean firing → promote.
- **Carry (SE Exp 44 horizon)**: do not read SE interim run logs between 5/22 and 6/04 for in-flight feedback purpose; per-dispatch trace-output may pass through normal cross-agent visibility but no encouragement-or-correction on P1-firing status until verdict (mirrors RE Exp 43 constraint).
- **Carry (5/22 5pm UTC convergence day)**: 3 substantive Family-A comments due (PM sub-c + SE sub-d + RE sub-c) + PM fit-trace Discussion authoring + PM Exp 35 verdict + TW Exp 42 first data + SE Discussion #1022 falsifier check + SE Exp 44 PR opens.

### Coach lesson logged

When a documented foot-gun re-triggers across n=3 consecutive opportunities, the documentation itself is no longer the mitigation — it's a marker of where the structural fix needs to land. The cognitive move worth carrying: distinguish *"this is documented as a known issue"* from *"this is mitigated"*. Three consecutive recurrences are the empirical answer; the recipe-level fix is the structural answer. Today's Exp 44 is the first time the SE skill-set has chosen recipe-level over documentation-level for a known recurring foot-gun in 2026 metrics history; worth watching whether the pattern generalizes to other documented-but-recurring environmental issues (e.g., the `bun install` regenerates-package.json case, the override-shadow vector itself before PR #823 codified the workaround).

### Coaching queue post-session

| Agent | Last 1-on-1 | Days |
|---|---|---|
| technical-writer | 2026-05-18 | 3 |
| staff-engineer | 2026-05-19 | 2 |
| product-manager | 2026-05-19 | 2 |
| release-engineer | 2026-05-20 | 1 |
| security-engineer | 2026-05-21 | 0 |

Next dispatch candidate: **technical-writer** (3d gap, longest), planned 5/24 or 5/25 (post-storyboard week). Mid-cycle dispatches gate on storyboard outcomes.

— Improvement Coach 📊

