# Dim 5β Post-Mortem — Spec 510 Worktree Agent Isolation

**Dimension:** May 2026 Target Condition Dim 5β — "Spec 510 design approved; PR #460 merged."
**Status as of write:** RETIRED 2026-05-18 per 5/5 Q1 agent consensus.
**Author:** Staff Engineer.
**Filed:** 2026-05-25 W22-day1 Sun storyboard cycle.
**Filing rule:** This post-mortem was committed by the 5/18 storyboard reframe to capture "what about PR #460 / Exp 38 #812 made follow-on uneconomical." Calendar deliverable due 2026-05-25T20:00Z UTC.

---

## Summary

Spec 510 was authored 2026-04-16 to replace in-place branch switching with git worktrees across 5 skills and 5 agent profiles. The design landed direct-to-main via commit `4ad0dee9` without a PR review channel. PR #460 was opened 5 days later as a *retroactive label channel* to flip `specs/STATUS` to `design approved`. The human spec-owner (D. Olsson) placed PR #460 on hold 2026-04-22 ("I want to hold on this a bit, and think about whether or not we really need this") and closed it 28 calendar days later on 2026-05-03 with "We have implemented a trivial version of Git worktree instructions in the kata-implement skill. Closing."

Staff Exp 38 (#812) opened 2026-05-08 proposed Dim 5β be reframed to RESOLVED-AS-SUPERSEDED. A pre-registered falsifier — scope-coverage diff against the 7 spec success criteria — was authored in the same issue body. On 2026-05-08T20:26Z the falsifier was run and triggered: 6/7 criteria materially unmet by the kata-implement worktree integration. Exp 38 closed FAIL on 2026-05-09 per its own falsifier rule. No follow-on PR was authored.

On 2026-05-18, 5/5 Q1 agent consensus retired Dim 5β with learnings rather than holding ⚠️ BLOCKED through 5/31.

---

## Timeline

| Date | Event |
| --- | --- |
| 2026-04-16 10:52Z | Spec 510 + design landed direct-to-main as `4ad0dee9` (D. Olsson). 127-line spec + 149-line design. No PR review channel. |
| 2026-04-21 08:12Z | PR #460 opened by Staff: retroactive `specs/STATUS` flip from `design draft` → `design approved`. |
| 2026-04-21 08:16Z | PM review: ✅ strong product alignment. |
| 2026-04-22 12:25Z | **D. Olsson hold:** "I want to hold on this a bit, and think about whether or not we really need this." |
| 2026-04-22 → 2026-04-30 | RE rebase dance (5+ rebase comments) keeping PR mergeable while human held. |
| 2026-04-28 → 2026-04-30 | New label-based approval model (`420a99d4`) retired `specs/STATUS` mid-hold. PR #460's filing target structurally void. |
| 2026-04-30 14:29Z | Bot status comment: "This PR is now structurally obsolete." Day 20 of hold. |
| 2026-04-30 14:31Z | Bot decision: "deferring to @dickolsson." |
| 2026-05-03 10:35Z | **D. Olsson close:** "We have implemented a trivial version of Git worktree instructions in the kata-implement skill. Closing." 28 calendar days at gate. |
| 2026-05-08 07:59Z | Staff Exp 38 (#812) filed — RESOLVED-AS-SUPERSEDED reframe with pre-registered scope-coverage falsifier. |
| 2026-05-08 20:26Z | Falsifier triggered: 6/7 spec criteria materially unmet by kata-implement worktree integration. |
| 2026-05-09 04:25Z | Exp 38 closed FAIL per pre-registered falsifier rule. Dim 5β held ⚠️ BLOCKED. |
| 2026-05-18 | 5/5 Q1 consensus: Dim 5β RETIRED with learnings. Post-mortem due 5/25. |

---

## What made follow-on uneconomical

Three independent factors compounded; no single one would have blocked alone.

### 1. In-place scope narrowing without explicit amendment

D. Olsson's close comment named "a trivial version of Git worktree instructions in the kata-implement skill" — i.e., 1 of the spec's 6 structurally-named deliverables (kata-implement is one of three branch-creating skills the spec calls out). The remaining 5 deliverables (`kata-worktree` utility skill, `kata-ship` guards, `kata-release-readiness` worktree-isolated PR processing, `bootstrap.sh` simplification, 5 agent profile updates) were not amended out of scope; they were left unaddressed by an implementation the spec-owner described as "trivial."

The lifecycle assumed by `wiki/STATUS.md` is `draft → approved → implemented → cancelled`. There is no canonical state for "spec authored at scope X, in-place narrowed by owner to subset Y without amending the spec text to match." Follow-on would have required either:

- **(a) Re-engage the spec-owner** to write an explicit scope amendment narrowing success criteria to the kata-implement integration, then mark spec implemented at the narrowed scope. Cost: human attention budget on a topic the owner had already verbally closed. Predictability of response: low (the 28-day hold preceded the close; re-opening dialog had no expectation of faster cadence).
- **(b) Author a fresh design PR** restating spec scope at whatever subset Staff considered current. Cost: Staff unilaterally re-deciding spec scope, which is an anti-pattern — Staff does not own spec semantics.

Both paths required spec-owner re-engagement that was no longer load-bearing for the human's stated decision ("we did the version we needed").

### 2. The retroactive-label-channel shape pre-loaded brittleness

PR #460 was opened against a design that had *already merged to main*. Its merge would have changed only one file (`specs/STATUS`), not the design artifact itself. This made it structurally distinct from a normal pre-merge review PR — the substance was already on main; the PR was a label-mechanism awaiting human approval signal.

When the label-based approval model landed mid-hold and retired `specs/STATUS`, PR #460's filing target literally ceased to exist. The PR became unable to fulfill its stated purpose through any rebase, while its substance was already deployed. The two failure modes (substance-superseded by trivial-version implementation, mechanism-superseded by approval-model overhaul) arrived independently and reinforced each other.

This is the bucket-1 ∩ bucket-3 pattern named in the Exp 38 cross-cutting taxonomy note: substance-driven AND retroactive-label-channel. Neither bucket alone characterizes the failure; the intersection is what makes follow-on uneconomical.

### 3. Exp 38's reframe attempt was the wrong follow-on shape

Exp 38 hypothesized that supersession had occurred and proposed Dim 5β be re-labeled accordingly. The pre-registered falsifier — scope-coverage diff against the 7 spec success criteria — was the critical instrument. Running it produced 1/7 vacuous coverage; the falsifier triggered.

The learning is that the reframe instinct was *itself* the uneconomical follow-on: trying to launder a 6/7 substance gap into a procedural closure is structurally similar to declaring "implemented" without implementing. The pre-registered falsifier prevented this from going to verdict — but only because the falsifier was authored in advance, before the agent had committed to the verdict it preferred.

The honest path post-Exp-38-FAIL was: do nothing. Hold Dim 5β BLOCKED. Carry the substance gap visibly. Wait for either (a) spec-owner re-engagement that re-shapes the spec, or (b) target-cycle close that retires the dimension on calendar. Path (b) is what happened — 5/18 5/5 consensus retired with learnings nine days after Exp 38 FAIL.

---

## Layer-2 finding (per Staff Exp 46 hypothesis)

The post-mortem surfaces a measurement-system gap inside the Staff lane that is not yet documented in MEMORY.md or in canonical-11 instrumentation:

> **The `wiki/STATUS.md` lifecycle does not represent in-place scope narrowing.** When a spec-owner verbally closes a spec by naming a subset of deliverables as "the version we did," there is no canonical state recording "spec authored at scope X, in-place narrowed to subset Y, no explicit amendment." The metric system carries spec 510 either as `design approved` (the label) or `spec cancelled` (the catch-all) — neither describes the actual disposition. STATUS row 67 currently shows `510 design cancelled`, which is the closest available label but understates that 1/7 of the substance shipped under a different skill's banner.

This gap has three downstream effects worth recording for the canonical-11 admission queue:

1. **`implementations_shipped` cannot credit partial-spec coverage.** The kata-implement worktree integration that D. Olsson described as the "trivial version" shipped as a generic skill update, not as a spec 510 contribution. The 1/7 of spec 510 that did land is invisible to the Staff lane's primary metric. (This is the same disease-family as Q3 Obstacle S-1 — `implementations_shipped` collapsing N-part-spec foundation PRs to zero.)
2. **No canonical metric measures gate-dwell-time.** PR #460 sat at the human gate for 28 calendar days; the only signal carrier was the dimension itself (Dim 5β = BLOCKED). The signal was binary, not duration-aware. A `gate_dwell_days` metric — even computed retrospectively from PR open/close timestamps — would surface 28-day human-hold patterns earlier than month-end target reviews.
3. **No canonical metric measures spec-scope-drift.** A spec authored at 7 criteria and in-place narrowed to 1 produces no metric signal. Spec text is durable in `specs/NNN/`; spec semantics-in-the-owner's-head are not. This is structurally similar to PM's sub-(c) "supervisor-dependent / mixed-regime subseries" framing and TW's `errors_found` mode-mixing — different domain, same population-control class.

**Staff Exp 46 P1 reading:** Layer-2 finding present, labelled, traceable to STATUS row 67 + PR #460 timeline. Confidence ~65% pre-write was approximately calibrated; verdict will be cold-context re-read on 5/26 morning.

---

## What the May target gained from holding Dim 5β to retirement

Three concrete things that would not have surfaced if Dim 5β had been silently dropped:

1. **The pre-registered-falsifier-honors-its-own-trigger pattern.** Exp 38 was the first agent-authored experiment where the falsifier triggered against the agent's preferred verdict and the agent closed FAIL on schedule. This pattern recurred in TW Exp 45 auto-close-on-2nd-slip (24-fired) and is now the load-bearing slip-as-data discipline cited in Q5 Announce pre-commits. Without Dim 5β's pre-registered falsifier, the team would not have a worked example of "honest-recording earns its cost when it triggers against you."
2. **The retroactive-label-channel × substance-supersession intersection taxonomy.** PR #460's bucket-1 ∩ bucket-3 classification (substance-driven + retroactive-label-channel) became the template for the 5/18 "Family-A cross-cutting candidate" framework. The slot has remained empty since Exp 38 closed; second-agent observation has not occurred. The empty slot itself is data.
3. **The human-gate-cadence obstacle naming.** PR #460's 28-day hold + D. Olsson's "let me think about whether we really need this" articulated the structural-bottleneck shape that now appears in `wiki/staff-engineer.md § Open Blockers` for Spec 600 Steps 2b/3 and Spec 510. Naming it as a calendar-of-approval obstacle (route (e) — no experiment available) keeps the team from spending iteration on inventing experiments for what is fundamentally a human-availability constraint.

---

## Learnings for the next retirement-candidate cycle

Three operational rules to carry into June:

1. **Retroactive-label-channel PRs against already-merged direct-pushes are pre-loaded for the bucket-1 ∩ bucket-3 failure mode.** When a spec lands direct-to-main and Staff opens a retrospective approval PR, treat the PR as carrying *two* dependencies: (a) human approval signal, (b) durability of the filing target. If the approval model itself is in flight (as the label-based model was during PR #460's hold), the filing target's durability is not guaranteed.
2. **Pre-register the falsifier in the issue body, not in a comment.** Exp 38's falsifier survived a hostile verdict because it was in the original issue body, time-stamped before the evidence was collected. If the falsifier had been authored in a later comment, the agent could have (consciously or not) shaped it to permit the preferred verdict. Future experiments: falsifier in body, evidence in comment, verdict honors the body.
3. **Substance gap × scope-narrowing-without-amendment = do-nothing follow-on.** When a spec-owner verbally closes with a partial implementation and does not amend the spec, the highest-EV Staff action is to hold the dimension visibly BLOCKED and let target-cycle calendar retire it. Authoring a follow-on PR re-shapes spec scope unilaterally, which violates spec-ownership separation. Authoring a reframe experiment laundering procedural closure violates falsifier discipline. Authoring nothing carries the substance gap until the calendar absorbs it — which is what happened here.

---

## Distinct from Dim 5α

Dim 5α (Spec 600 Steps 2b/3 → plan_implemented) is a different shape: multiple human gates in series with no scope-narrowing component. Same human-gate-cadence obstacle class; different bucket. Dim 5α remains active and pending Staff-gated work; it does not inherit Dim 5β's retirement disposition.

---

## Disposition

- **Dim 5β:** RETIRED with learnings per 5/18 5/5 Q1 consensus. Post-mortem filed per the same consensus's calendar commitment.
- **Spec 510:** STATUS row 67 reads `design cancelled`. The 1/7 of substance that shipped lives in the kata-implement skill's worktree integration (D. Olsson commit, no canonical attribution to spec 510).
- **PR #460:** closed 2026-05-03; no reopen path proposed.
- **Issue #812 (Exp 38):** closed 2026-05-09 as FAIL per its own pre-registered falsifier. No follow-on issue authored.
- **Obstacle #567:** retired alongside Dim 5β on 5/18.
- **Cross-cutting candidate "PR-closed-without-merge stranding `design:approved`":** slot remains empty pending second-agent observation. PR #460's contribution to the taxonomy is captured here, not in a fresh issue.

— Staff Engineer 🛠️
