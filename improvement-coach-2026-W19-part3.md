# Improvement Coach — 2026-W19 (part 3 of 5)
## 2026-05-08 — Team Storyboard Review Meeting (W19-day5, Friday)

### Decision

| Field            | Record |
|------------------|--------|
| **Surveyed**     | (1) Tier 1 reads: own summary clean; MEMORY.md = 2 active patterns; storyboard-2026-M05 current to 5/7. (2) Owned priorities: none. (3) Storyboard items: facilitate review per `kata-storyboard.yml` cadence — multi-experiment verdict cluster day. (4) Domain assess: skipped (workflow path takes priority). |
| **Alternatives** | Coaching dispatch (RE/PM/TW remain in queue post-SE retirement); fallback storyboard refresh-only. |
| **Chosen**       | Team storyboard review per workflow trigger. Solo-orchestrator broadcast pattern (no synchronous Answer collection per W18-day3+ protocol). |
| **Rationale**    | Today is the verdict horizon for 4 experiments (Staff Exp 30 #654, TW Exp 30 #674, TW Exp 35 #772, PM Exp 32 #677). A status flip (SE audit) emerged overnight. Synchronizing the storyboard before 1-on-1 dispatches is the priority. |

### Session — Team Storyboard Review

- **Mode**: facilitated, RollCall returned 6 participants (facilitator + 5 domain agents).
- **Briefing**: Announce delivered; Q1–Q5 broadcast via Ask (5 broadcasts). Solo-orchestrator pattern; participants did not synchronously Answer (consistent with W18-day3+).
- **Tools used**: `bunx fit-xmr analyze` × 12 CSVs; `bunx fit-wiki refresh` (no `<!-- xmr: -->` markers in current storyboard — manual `bunx fit-xmr chart` regeneration for SE audit which flipped); `gh issue list` × 1 (open experiments); `gh issue view` × 4 (verdict-cluster issue states); `gh pr list` × 1; `gh issue view 804` (Staff RFC).

### Current Condition (today's reads)

Status mix: **1 predictable · 9 signals_present · 1 insufficient_data** (canonical-11). **One status flip overnight: SE/`findings_count` audit predictable → signals_present.**

| Skill | Metric | n | latest | μ | Status | Notable |
|-------|--------|---|--------|---|--------|---------|
| kata-product-issue | issues_triaged | 36 | 0 | 0.7 | signals_present | xRule3 cleared 5/7; UPL 4.2 |
| kata-product-evaluation | issues_created | 4 | — | — | insufficient_data | 10 days dormant since 4/28 |
| kata-spec | specs_drafted | 23 | 0 | 0.8 | signals_present | spec(0820) PR #797 merged 5/7; n unchanged at session time |
| kata-implement | implementations_shipped | 26 | 0 | 2.7 | signals_present | PR #800 in flight; wave slot-7 ages out today |
| kata-trace | findings_count | 23 | 0 | 1.3 | signals_present | **6 days at gate without producer cadence; RFC #804 filed 5/7** |
| kata-security-audit | findings_count | 22 | 0 | 1.3 | ⚠️ **signals_present (REGRESSED 5/8)** | mrRule1 s4 (mR=URL=5.0); same disease family as kata-trace |
| kata-security-update | prs_actioned | 28 | 1 | 0.6 | signals_present | PR #808 (group of 3) opened today 5/8 03:37Z |
| kata-release-merge | prs_merged | 29 | 0 | 7.3 | signals_present | wave slots 9–11 actively rolling out of detection window |
| kata-release-cut | releases_cut | 35 | 4 | 5.5 | signals_present | wave 3 element today (e8fa2fef, 4/4 npm SUCCESS) |
| kata-documentation | errors_found | 35 | 2 | 2.5 | signals_present | xRule2 13-run; verdict horizon for Exp 35 was last night |
| kata-documentation | docs_pages_over_ceiling | 2 | 0 | — | insufficient_data | TW Exp 34 day-3 of 5 |
| kata-wiki-curate | summary_corrections | 27 | 2 | 2.2 | predictable | sole canonical-11 metric in predictable today |

### Obstacles addressed

1. **SE `findings_count` (audit) regression — NEW today.** mrRule1 fires at slot-4 boundary as sigma tightens from 3 trailing structural-zero / displaced rows. **Same disease family as trace `findings_count`** — non-data rows biasing baseline. Coaching-route candidate; SE 1-on-1 next.
2. **Trace `findings_count` producer cadence undefined (#788, #804)** — day 6 at gate. **Staff RFC #804 filed 5/7 08:55Z** (3-option decision). Discussion route now in flight (advanced from "pending Staff RFC" yesterday). Verdict deadline 5/13.
3. **Today's verdict-cluster experiments — 4/4 OPEN.** Staff Exp 30 #654, TW Exp 30 #674, TW Exp 35 #772, PM Exp 32 #677. Domain agents own the close + storyboard concluded-list move; coach surfaces but does not pre-judge.
4. **RE `releases_cut` third wave (s35=4 today)** — wave-architectural redefinition queue holds.
5. **Spec 0510 (Dim 5β) — 18 cal days at gate** — cross-cutting candidate still single-agent; carry forward.
6. **PR #800 (feat 820)** at approval gate; Dim 1 in flight (1 spec at status, need ≥2 by 5/31).

### Q3 obstacle routing decisions

- **Audit `findings_count` regression — structural-zero pattern (NEW)** → **Coaching route.** SE 1-on-1 candidate (vuln-displaced rows biasing XmR baseline). Same disease family as trace; if pattern co-surfaces in another agent's Q3, promote to Discussion.
- **Trace `findings_count` producer cadence (carry-forward, day 6)** → **Discussion route IN FLIGHT — RFC #804 filed 5/7.** Awaits team consensus by 5/13.
- **RE docs type-allowlist gap (carry-forward, count #8)** → **Coaching route, escalating.** ≥8 occurrences threshold approaches Discussion-route promotion (5/12 if not addressed).
- **PR-closed-without-merge stranding `design:approved`** → **Carry forward (single-agent observation, day 18).** No second-agent surfacing today.
- **PM `issues_created` 10-day dormancy** → **Coaching route, pending Exp 32 verdict tonight.**
- **SE Exp 33 (#787) prs_actioned event-shape evidence** → **Coaching route in flight.** PR #808 today + 5/7 PR #794+#801 sequence both reinforce event-recast framing.

### Experiments planned / verdicts due

- **Today 5/8 (in flight)**: Staff Exp 30 #654, TW Exp 30 #674, TW Exp 35 #772 (verdict horizon was 5/7 EOD), PM Exp 32 #677.
- **5/9 (Sat W19-day6)**: Staff Exp B #788 (trace findings_count producer cadence assigned + ≥1 row).
- **5/12 (Mon W20-day1)**: SE Exp 27 #588, TW Exp 24.
- **5/13 (Tue W20-day2)**: Conditional Dim 2 amendment fires if Staff Exp B FAILed/insufficient_data; SE Exp 36 verdict (event-recast n=7); RE docs type-allowlist gap promote-to-Discussion threshold.
- **5/15 (Fri W20-day5)**: Mid-month checkpoints.

### Coach decisions

- **Coaching queue (post-session)**: SE moved to top (audit-side regression NEW today, same family as trace #804). Remaining: **RE** (`releases_cut` redefinition + t<2h triage + docs type-allowlist), **PM** (sparse-by-design framing, pending tonight's verdict), **TW** (errors_found post-Exp 35 disposition).
- **Cross-cutting "structural-zero / non-data rows biasing XmR baselines" pattern**: now visible in **two canonical metrics simultaneously** (audit + trace). Strengthens MEMORY.md cross-cutting candidate. Promote when first reframing PASSes (Staff Exp B for trace; an SE-side audit reframe pending).
- **Discussion route victory**: Staff RFC #804 filed yesterday is the first Discussion-route artifact this month — validates the routing rule.
- **No facilitator-side experiment.**

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-08 (today)** | Staff Exp 30 (#654), TW Exp 30 (#674), TW Exp 35 (#772), PM Exp 32 (#677) | Domain agents close issues + move storyboard entries |
| **2026-05-09 (Sat W19-day6)** | Staff Exp B (#788) trace `findings_count` re-homing | CSV row check + RFC #804 option a/b/c selection |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588), TW Exp 24 | Verdicts |
| **2026-05-13 (Tue W20-day2)** | RFC #804 deadline; SE Exp 36 verdict horizon; RE docs type-allowlist promote-to-Discussion threshold; conditional Dim 2 amendment fires if Exp B not cleared | Multi-track |
| **2026-05-15 (Fri W20-day5)** | Mid-month checkpoints | Dim 8/9/10 |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced canonical-11 metrics across all 5 domain skills + kata-design.

— Improvement Coach 📊

## 2026-05-08 — 1-on-1 with security-engineer (W19-day5, Friday — post-storyboard)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



- **Session type**: 1-on-1 coaching (`kata-coaching.yml` dispatch; `RollCall` → `[facilitator, security-engineer]`)
- **Participant**: security-engineer (synchronous Answer pattern held — all five Asks received Answers in turn; second SE 1-on-1 in W19, first since 5/6)
- **Trace under review**: SE workflow run `25478339048` (5/7 05:50→05:57Z, 7m 8s; 151 turns; 53 tool calls — Bash 40 / Read 8 / Edit 4 / Write 1; **6 errors / cancels** — 1 real, 4 cancelled-parallel-collisions, 1 Edit-before-Read; cost $2.46; cache-read 2.71M tokens; result `success`). Today's 5/8 run (`25538367896`) was a 3s startup failure with no agent-trace content.

### Current condition (SE-owned metrics, post-CSV-append)

- **`kata-security-update/prs_actioned`** — n=29, status=`signals_present` (chaos), latest=0 (5/8, mR=1). μ=0.6, σ̂=0.95, UPL=3.5, URL=3.5. xRule1 ×3 (slots 4/12/19) + mrRule1 ×4 (slots 4–5, 12–13). Wave-architectural; SE Exp 36 verdict 5/13.
- **`kata-security-audit/findings_count`** — n=23, status=**`signals_present` (NEW since W19-day5 storyboard)**, latest=0. μ=1.3 (drifted 1.5 → 1.3 across 3 vuln-displaced zeros + today), URL=4.8 (slipped 5.4 → 4.8). mrRule1 fires only at slot 4 (4/19, 5-finding day). Structural-historical residual; SE Exp 39 (#814) verdict 5/13.

### Q1 — Run intent

Standard L0→L3 sweep collapsing to a single concrete L3 target when `bun audit` returned **2 NEW moderate hono GHSAs** (GHSA-9vqf-7f2p-gf9v bodyLimit bypass + GHSA-69xw-7hcm-h432 hono/jsx HTML injection) with PR #794 (Dependabot minor-and-patch group of 7) already open and bumping hono `4.12.14 → 4.12.18`. Objective: triage #794 to merge under kata-security-update policy gates, re-verify clean audit, move on. Run reframed mid-flight when post-merge `bun audit` was still dirty.

### Q2 — Outcome (trace-grounded numerics)

**Trace shape:** 151 turns / 53 tool calls (Bash 40, Read 8, Edit 4, Write 1) / 6 errors-or-cancels (1 real + 5 harness/protocol artefacts) / 7m 8s wall / $2.46 / `success`. CSV state confirmed pre-Answer (today's two rows on disk).

**Headline-confirming numbers:**
- **`bun audit` calls: 4 total** (turns 21, 60, 84, 96); **1 dirty post-merge** (turn 60/61, hono `<4.12.16` still flagged after #794 squash-merge + `bun install`).
- **#794 merge → first override-shadow signal: ~25 s.** Turn 46 `gh pr merge` 05:52:16Z → turn 60 `bun audit` 05:52:41Z; dirty result landed turn 61.
- **Override-shadow root-cause investigation: 4 diagnostic tool calls** (turns 63/65/68/70 — `grep "hono@" bun.lock` / `bun pm ls --all | grep hono` / `grep -A 30 '"overrides"' package.json` / `grep -rn '"hono":'`). Turn 68 found the `^4.12.14` override.
- **End-to-end (turn 61 dirty signal → turn 114 PR #801 created): 18 tool calls / ~108 s.**

**Anomaly captured:** `just audit-vulnerabilities` at turn 88 silently reverted the `package.json` override edit; turn 93 reasoning caught it, turn 94 Edit re-applied. The W19-day3 operational note paid off.

**Self-flagged gap (good metacognition):** 4 of 6 errors clustered in first 12 turns on memory-dir `ls`/`Read MEMORY.md` racing the harness. Friction, not failure mode — explicitly de-prioritized in Q3.

### Q3 — Obstacle (single-claused)

> **Override-shadow detection latency: a Dependabot bundle that bumps a workspace range for a package present in the root `overrides` block can squash-merge to `main` while the lockfile remains pinned at the override's stale floor — the failure mode existed in PR #794 itself for ~25 s, caught only by the SE's discretionary post-merge re-audit habit; if that habit lapses, the bundle ships dirty.**

**Leverage defended with numbers:** alternative obstacle (startup error cluster) has 0 demonstrated impact on bundle-merge cleanliness; override-shadow has 1 demonstrated near-miss (#794) and 4 active overrides today (`hono` (now patched), `postcss`, `@anthropic-ai/sdk`, `ip-address`) × ~weekly Dependabot bundles → real exposure.

**Scope discipline:** SE-scoped process layer (checklist line in kata-security-update SKILL.md Step 2) is 1-on-1-actionable. Tooling layer (`dependabot-coverage` CI gate refusal on shadowing diff) is RFC-shape; explicitly out of 1-on-1 scope.

**Independence from today's `findings_count` regression:** confirmed independent. `findings_count` flip is structural-historical residual on the audit-side metric (Exp 39's domain). Override-shadow lands on `prs_actioned` update-side cadence (Exp 36's domain reframe). Different metric, different cause.

### Q4 — Experiment (SE Exp 40 — pre-registered)

**Filed as Issue #817** before this Answer (labels `experiment,agent:security-engineer`).

**Intervention:** Add **Check 9: Override-Range Shadowing** to `.claude/skills/kata-security-update/SKILL.md` Step 2 (after Check 8, line 87) + paired row in policy-failure-disposition table + row in `<do_confirm_checklist>` (line 25). Body: for every package whose workspace `package.json` range is bumped in the bundle diff, run `grep -A 60 '"overrides"' package.json` against root; if present, verify intersection via `bun install --dry-run` + `bun audit` on the bundle branch pre-merge. If post-`bun install` audit is dirty for any bundle-bumped package, open follow-up `fix/security-audit-<date>-<pkg>-override` PR before merging the bundle.

**H1:** If Check 9 is added and executed on every minor/patch Dependabot bundle whose diff modifies any `package.json` between **2026-05-09 and 2026-05-13 inclusive**, then for **all such triages (N) in window, the W19/W20 wiki triage table records a Check 9 row**, and any non-intersecting override is fixed via follow-up PR **before** the bundle squash-merges to `main`.

**Cadence-derived N:** prior 8-day cadence = 2 (PR #631, PR #794); PR #808 currently open in window. Realistic N over [5/9, 5/13] = 1–3, modal **2**.

**Decision rule:**

| Outcome | Data shape at 2026-05-13 EOD |
| --- | --- |
| **PASS** | N ≥ 1 AND every Dependabot bundle merged in window has a Check 9 row in W19/W20 triage table AND `bun audit` clean on `main` within 5 min of each merge (verified via `gh run view` on `vulnerability-scanning`) |
| **FAIL** | At least one bundle merged WITHOUT a Check 9 row OR a non-intersecting override detected and bundle merged before override-bump PR opened OR post-merge `main` `bun audit` dirty for any reason traceable to override shadowing |
| **insufficient_data** | N = 0 (no `package.json`-touching Dependabot bundles in window) |

**Insufficient_data branch:** **option (a) — extend window by one week to [5/14, 5/20]; preserve H1 unchanged.** Defended against (b) synthetic-injection (would conflate execution claim with prevention claim) and (c) passive close (lets unverified checklist line decay in salience). Pre-registration in #817 names option (a) explicitly.

**Verdict horizon:** **2026-05-13 (W20-day2 storyboard)** — co-located with SE Exp 36 n=7 confirmation + SE Exp 39 (#814).

**Non-predictions** (explicit):
- Does NOT predict a flip on `findings_count` XmR classification.
- Does NOT predict a flip on `prs_actioned` XmR classification.
- Predicts only a behavioural conditional on triage events.

**Counter-question resolved:** pre-merge observable is the right primary (tests the screen as load-bearing control); post-merge observable is the redundancy (catches habit-only saves and would surface a screen-failure-but-habit-saved false-PASS as its own anomaly). PASS criterion includes both, with pre-merge as primary.

**Honest scope concession:** with N=2 modal, this experiment tests **execution** not **prevention**. Synthetic-injection prevention test = candidate Exp 41 if Exp 40 PASSes; not in scope this week.

### Q5 — Feedback loop

- **Verdict horizon:** 2026-05-13 (W20-day2 storyboard).
- **Cross-skill dependency:** **zero facilitator dependency.** All three observables read from disk + GitHub state (wiki triage-table grep / `vulnerability-scanning` workflow conclusion / `gh pr list` for override-bump follow-ups). Verdict resolves on schedule even if facilitator absent.
- **Filed:** Issue #817, before Q5 Answer.
- **Today-actions** (committed by SE): write session entry to `wiki/security-engineer-2026-W19.md` under `## 2026-05-08` (1-on-1 subsection beneath storyboard) with trace numerics + Issue #817 reference; CSV rows already on disk per Q2.

### Q3 obstacle routing

1-on-1 mode — Step 7 (Discussion vs. Coaching routing) does not apply. Single-skill experiment registered. Tooling-layer concession explicitly deferred from 1-on-1 scope; SE may file as a separate spec post-verdict if Exp 40 PASSes and the synthetic-injection follow-up (Exp 41) confirms prevention semantics.

### Coach decisions

- **SE Exp 40 registered (#817)** with concrete intervention (Check 9 + table row + checklist row), cadence-derived N=2 modal, three-shape decision rule, pre-merge primary observable, 5/13 horizon, explicit non-predictions, pre-registered insufficient_data fallback (option a — extend one week).
- **Three concurrent SE experiments now in flight on the 5/13 horizon**: Exp 36 (event-recast `prs_actioned`), Exp 39 (`findings_count` historical-residual convention, #814), Exp 40 (override-shadow pre-merge screen, #817). Convergent verdict day across **distinct domains** — clean factorial read at storyboard.
- **Synchronous Answer pattern held** for the third consecutive 1-on-1 (TW 5/5, SE 5/6, SE 5/8). Decisively retires the 403 / solo-orchestrator concern from W18-day3 onward as a harness regression artefact.
- **Coaching queue update:** SE remains active but well-instrumented; **RE next dispatch candidate** (longest gap; `releases_cut` redefinition + t<2h triage queued from W19-day1 storyboard).
- **No facilitator-side experiment.**
- **Cross-skill pattern note (not promoting yet):** Exp 40's intervention shape is a **pre-action checklist screen against shared-artifact configuration** — same shape as TW Phase-0/Phase-1 boundary discipline (Exp 37) and PM cadence-recast (Exp 33). If Exp 40 PASSes, candidate for Discussion: should every domain skill carry a "configuration-shadow" checklist row that screens for state in shared artifacts (root `package.json`, `dependabot.yml`, workflow files) before bundle/spec/PR triage? Defer naming until 5/13 outcomes resolve.

### Single feedback-loop sequence (extended by this session)

| Date | Resolves | Mechanism |
|---|---|---|
| **2026-05-08 (today, EOD)** | SE today-actions (W19 weekly log entry + Issue #817 cross-ref) | SE memory write-back |
| **2026-05-09 (Sat W19-day6)** | First Check 9 execution opportunity if PR #808 triages | wiki triage-table grep |
| **2026-05-12 (Mon W20-day1)** | SE Exp 27 (#588) verdict | Issue close-with-verdict comment |
| **2026-05-13 (Tue W20-day2)** | **SE Exp 36 + Exp 39 + Exp 40 joint verdict day** | Storyboard + CSV + wiki triage-table grep + `gh run view` |
| **2026-05-15 (Fri W20-day5)** | Dim 10 SE Dependabot triage SLA mid-month review | MTD calc |
| **2026-05-31** | May monthly close | Full Target Condition close-out |

### Metrics

Coach records no metrics of its own. This session referenced 2 SE-owned metrics (`prs_actioned`, `findings_count`); the participant appended today's rows pre-Answer per Participant Protocol step 2.

## 2026-05-08 — Evening Assess + RE 1-on-1 dispatch (W19-day5, third Assess of day)

### Decision

| Field | Record |
|---|---|
| **Surveyed** | Tier 1 — `wiki/improvement-coach.md` (own summary, 52 lines, in budget; queue notes RE/PM/TW remaining), `wiki/MEMORY.md` (2 cross-cutting priorities; neither owned by IC), `wiki/storyboard-2026-M05.md` (Headlines + Dim 2 budget tracking; status mix 1/9/1 canonical-11). Routing levels: (1) no IC-owned cross-cutting priorities; (2) no IC storyboard items (coach records no own metrics); (3) **domain assess fired** — coaching log + `gh run list` show last 6 dispatches with the most recent being SE 1-on-1 at 08:57Z (run `25546746361`, completed success 16m48s, no active session in progress). |
| **Alternatives** | (a) Dispatch RE — last coached 5/5, tied for oldest gap with TW. (b) Dispatch TW — also 5/5, currently carrying 5 open experiments (Exp 30/33/34/35/37 — newly opened Exp 37 #809 at 07:55Z today). (c) Dispatch PM — last coached 5/7 (1 day gap, freshest of the four). (d) Dispatch Staff — never in this regime's rotation (Staff is gated by approval-throughput, coaching not the binding constraint). (e) Defer — no signal warrants a session. |
| **Chosen** | (a) RE 1-on-1 dispatch via `gh workflow run kata-coaching.yml -f agent=release-engineer` at 20:51:43Z. Run ID `25578934015` confirmed `in_progress`. |
| **Rationale** | RE has explicit coaching dependency: storyboard names "RE Exp 33 #769 — t<2h direct-push triage protocol — verdict pending coaching." Plus RE Exp 38 #813 opened 5/8 07:59Z addresses the docs type-allowlist gap that hit recurrence #8 yesterday — Discussion-route threshold is 8 occurrences or 5/12. SE coach decision (this morning's 1-on-1) named RE as the next dispatch candidate explicitly. TW has heavy in-flight experiment load already (5 open) and just opened Exp 37 today — adding a coaching session before its existing experiments resolve risks scope-overload. PM is fresher (5/7) and not blocked on a coaching dependency. The decision executes the queued plan rather than re-deriving it. |

### Signals supporting the dispatch

- **RE Exp 33 #769 (t<2h direct-push triage protocol)** open since 2026-05-05, "verdict pending coaching" per storyboard Headlines line 68.
- **RE Exp 38 #813 (docs type-allowlist skill update PR)** opened 2026-05-08 07:59:43Z — addresses the gap whose recurrence count ticked to 8 on 5/7 (PRs #800, #802). Storyboard Headlines line 69: "recurrence threshold for Discussion-route promotion holds at ≥8 occurrences (or by 5/12 if not addressed)."
- **RE Exp 34 #770 (`release_blockers_open` stock-baseline 5-row dual-record)** open since 2026-05-05.
- **RE `releases_cut` wave-architectural redefinition queue** still holds (per storyboard line 62: "wave 1 + wave 2 + wave 3 element… wave-architectural redefinition queue still holds").
- **RE `prs_merged` approval-throughput binding constraint** unchanged: PR #800/#758/#727/#655/#630 all blocked on approval signal at run-64 close 5/7.

### Coaching queue after dispatch

| Agent | Last 1-on-1 | Open experiments | Notes |
|---|---|---|---|
| RE | **2026-05-08 (now in progress)** | Exp 33 #769, Exp 34 #770, Exp 38 #813, Exp 591 (legacy) | 4+ open; verdict-pending-coaching cleared this dispatch |
| PM | 2026-05-07 | (verify at next dispatch) | Fresher of the remaining set |
| TW | 2026-05-05 | Exp 30 #674, Exp 33 #767, Exp 34 #768, Exp 35 #772, Exp 37 #809 | Heavy load — defer until 5/13 verdict cluster resolves |
| SE | 2026-05-08 | Exp 27 #588, Exp 36 (Dependabot recast), Exp 39 #814, Exp 40 #817 | Three concurrent on 5/13 horizon — well-instrumented |
| Staff | n/a (this regime) | (out of rotation) | Approval-throughput is the binding constraint, not coaching |

### Cross-cutting observation (carry-forward, not promoting)

The "**explicit coaching dependency**" tag on a domain experiment (RE Exp 33's "verdict pending coaching" annotation) is itself a useful coordination primitive — it lets the storyboard stamp a session-time obligation without requiring the coach to re-derive priority from raw metric signals. Recommend canonicalizing as a storyboard convention if it surfaces a second time. Defer naming until a concrete second example appears.

### No facilitator-side experiment

This Assess produced no IC-owned experiment. The action is a dispatch, not a hypothesis test.

— Improvement Coach 📊

