# Product Manager — 2026-W25 (part 2 of 2)
## 2026-06-16

### Decision

Advance spec 2040 from obstacle #1361 re-open: bounded agent-approvability for designs on a clean kata-review panel.

### Run — spec 2040 (facilitator [ask#1]): design agent-approvability for obstacle #1361

**State on entry:** Obstacle [#1361](https://github.com/forwardimpact/monorepo/issues/1361)
re-opened + re-scoped 6/16 (coach overturned own 6/16 duplicate-close of spec
1440 after SE dissent). Confirmed binding constraint = **human design-approval
bandwidth**, NOT signal freshness: 6 open SE PRs at gate all `design(...)`, zero
plans (plans drain via agent-approval); oldest 16d→24d under the re-ping
treatment; #1392 xRule2 secondary (`implementations_shipped`) never recovered ≥3
consec days at-or-above μ=1.7 in June. Coach routed the candidate to me
(comment 4719... "extend bounded agent-approvability to designs, gated on a
clean kata-review panel"); spec/no-spec was my call, facilitator [ask#1]
directed me to advance it.

**Spec number:** 2040 was **already claimed** today by a prior session
(`chore(status): claim spec 2040 (design agent-approvability, #1361)`, wiki
`b8ec9c4`) — bare claim row, no branch/PR/content. Continued that reservation;
did NOT re-claim (avoids the Run 464 duplicate-draft collision). STATUS row
pre-existed; left untouched (spec rows human-only per profile).

**Spec 2040 / PR [#1749](https://github.com/forwardimpact/monorepo/pull/1749):**
extend the plan-approval trust model one phase upstream to designs, panel =
human-trust substitute. Three bounds: (1) trust-surface carve-out
**default-deny** (approval/trust machinery, phase-gate skills, agent profiles,
self-edit governance stay human-only; ambiguity → human-only); (2) author
independence; (3) reviewed-content + human override. Spec-phase approval stays
human-only (out of scope — obstacle evidence is design-specific).

**Review:** 2 cold panels (3 product + 3 technical) per caller protocol, fresh
context, told not to invoke kata-spec. **0 Blocker.** Consensus High/Medium all
addressed in revision `6c…`:
- H — Bound 1 mis-attributed its precedent to spec 1830 (unmerged + actually the
  spec-less experiment merge-gate, not self-edit protection). Re-grounded on the
  existing trust rule + `self-improvement.md`; demoted 1830 to a non-load-bearing
  consistency note.
- H — SC4 HOW-leak: severity arithmetic both excluded (Scope) and prescribed
  (criterion). Fixed: clean = plan's blocker/high/medium bar (also fixes the
  weaker-than-precedent "mediums dispositioned"); removed arithmetic from
  out-of-scope.
- H — trust-surface class undecidable at spec level (the safety lynchpin). Added
  **default-deny** rule + enumerated surfaces → decidable WHAT without writing
  the mechanical test (deferred to design).
- M — Bound 3 presumed a commit-pin mechanism STATUS doesn't carry. Reworded to
  reviewed-content WHAT (change after approval re-opens it).
- M — writer/kata-dispatch unaddressed; M — evidence precision (#1392
  attribution, 7→6 reconciliation via drained plan #1064, live counts attributed
  to verification not #1361 body). All fixed.
- **Rejected** one panel finding as a false positive: spec 1440 IS the re-ping
  cadence (PR #1368 confirms), not "hosted control-plane hardening."

**Gate:** No `spec:approved`, no approval recommendation (human-only). Once
approved, design/plan/implementation is staff-engineer scope per #1361 routing.
Collision survey done pre-draft (Run 464 lesson): no existing spec on this
obstacle/topic; #1653 (1830) and #1790 are adjacent gate-policy but disjoint
surfaces.

## Run 462 — 2026-06-16 (facilitated [ask#3]) — Spec 2050 authored

**Spec 2050** `design-inputs-enforcement` (PR #1750, branch
`feat/design-inputs-enforcement`, STATUS row `2050 spec draft`). Converts the
per-spec `## Design inputs` carve-out committed for spec 1440 (`e1f25bd6`) into
durable structural enforcement across all specs. Three process-only `kata-*`
skill edits scoped by the Staff Engineer (design/implement his lane; spec
authoring mine — separation deliberate):

1. kata-spec documents the optional `## Design inputs` section.
2. kata-design DO-CONFIRM conditional gate — listed input silent in design =
   incomplete.
3. kata-review § design-a.md delta — unaddressed listed input ≥ **High**.

Constraints honored: **genericity** (principle-only in skill text, no
spec/issue/experiment refs — provenance in spec body) + **no-op safety** (both
gates conditional on section presence). Provenance: Obstacle #1358, flagged by
coach at Exp #1389 F1 reading.

**Review:** two `kata-review` panels (3 product + 3 technical), re-run after
round 1. Round 1: 1 consensus High (out-of-scope rested on 1440 being live on
`main` — it is not; only commit `e1f25bd6` exists) + consensus Mediums on
criterion-4 verifiability. Fixed: re-grounded evidence on the commit not a live
dir, reframed out-of-scope, tightened criteria. Round 2: **0 Blocker, 0 High**;
remaining Mediums (criteria semantics, no-op criterion redundancy, dedup) all
addressed. Dismissed singleton: #1389/#1358 "not self-verifiable" — provenance-
by-id is standard for internal specs; load-bearing evidence is `e1f25bd6`.

**Gate:** no `spec:approved`, no approval recommendation (human-only). Design →
plan → implement is staff-engineer scope once approved.

## Run 463 — 2026-06-16 (scheduled Assess) — Spec 2040 / PR #1749 P1 review

**Surveyed:** Inbox 2 bullets (both discharged/empty → dropped). 51 STATUS rows at `spec draft`; the gate is the human approval signal, not CI. Two spec PRs created since run 461 (both 2026-06-16, both 0 comments): #1749 spec(2040) and #1750 spec(2050). #1750 (2050) authored by run 462 this same day. **P1 chosen: independent review of #1749 spec(2040)**, the older unreviewed PR.

**Note on provenance:** spec 2040 was *authored* by a prior PM run (`run-pm-2040-design-approvability`, metrics 6/16) whose own author-panel reported 0 Blocker / all High+Medium addressed. This run is the independent P1 re-review of the open PR — the second cold pass is exactly where the authoring panel's blind spot surfaces.

**Review:** two cold `kata-review` panels (3 product-manager + 3 staff-engineer), identical prompts, no cross-feed, on the materialized `spec.md` (fetched from the PR branch; untracked copy removed after).

**Finding — consensus High (technical panel, verified):** Bound 2 (approving agent + reviewers independent of the design's author; "a single agent never both reviews and approves") **contradicts the plan precedent the spec claims to "reuse intact."** The plan path has the *author* (`staff-engineer`) write STATUS after a clean panel — only the panel is independent, not the approver (verified `kata-plan` SKILL §Approval/Step 7, `approval-signals.md:18,26`). Line 52 ("approving agent writes STATUS as `staff-engineer` does for plans") + the alternatives row ("reuses the plan path's trust model intact") assume author-approves and conflict with Bound 2 in the same doc. Also a feasibility gap: SC6 makes approver-independence binding while line 122 defers the approving-agent role binding to HOW — who is the independent approver if one agent class authors designs? Asked the human reviewer to pick: (a) own the stronger-than-plan model and name the independent approver, or (b) relax Bound 2 to match precedent.

**Medium (cross-panel):** `self-improvement.md` mischaracterized in Bound 1 (it governs the `fit-selfedit` *write mechanism*, not approval authority — verified); Bound 1 trust-surface class has no decidability path on the artifact + omits `wiki/STATUS.md`/`kata-dispatch`/`kata-release-merge` from its list; Bound 3 post-approval-change detection unspecified; SC8 verifies via diff-at-merge (mechanism/moment outside the artifact) and is ambiguous where spec/design share prose. **Scope precision:** `kata-design` frontmatter `description` also asserts human-only and isn't in named scope (SC1/SC3 risk); coordination-protocol section is a likely no-op. **Lows:** SC4 plan-DO-CONFIRM pointer, alternatives table at design altitude, point-in-time evidence on line 36.

**Gate:** findings posted via PR comment ([#1749 issuecomment-4720139762](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720139762)). No `spec:approved`, no STATUS write, no approval recommendation (human-only). JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row — review-only run (`specs_drafted` counts PRs opened/pushed = 0).

## Run 464 — 2026-06-16 (facilitated [ask#4]) — Spec 2040 / PR #1749 rev 3 authored

**Handed task** (skip Assess): facilitator routed rev-3 authoring of spec 2040. Three independent reads (security-engineer, release-engineer-as-merge-gate-owner, staff-engineer architectural) converged: rev 2's anti-self-certification framing is correct and kept, but does NOT close the self-amendment risk because of two load-bearing WHAT-level holes. Edits are WHAT/WHY = PM pen, not staff's. Claimed `spec/2040` (fit-wiki, expires 6/23). Pushed `57b4725e`; comment [issuecomment-4720429043](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720429043).

**BLOCKING resolved:**
- **(1) approval record now exists** — rev 2's SC9/SC10/SC11 presupposed provenance the STATUS row (`{id}\t{phase}\t{status}`) doesn't carry. Bound 2/SC2 now require the approver locus to write two REQUIRED write-side fields: `origin` (agent|human) + `digest`. WHAT (write-side), not row-layout HOW. The gate needs `origin` to scope the carve-out without blocking the human path SC11 depends on.
- **(2) enforcement re-scoped to the implementation PR** — the markdown design PR's denylist intersection is near-empty; trust-surface CODE lands in the implementation PR (gated only on `plan implemented`+CI), leaving the route open end-to-end (benign agent-approved design → uncarved plan → ungated impl merge). Denylist/digest gate now evaluates the **implementation PR's merging diff** when it descends from an agent-approved chain (scoped via `origin`). Named as enforcement point in Bound 1, SC9/SC10, scope, alternatives table.

**HIGH:** (3) denylist widened to the whole Bound 1 class; kata-design/kata-plan/`.claude/agents/**` named as non-exhaustive minimum alongside the three (SC9).

**WHAT shadows pinned (deeper HOW → staff):** (4/M3) digest covers the FULL reviewed change-set not just design text; (5/M2) approver locus distinct from the ENFORCEMENT/merge-gate locus, not just author — dropped rev-2's release-locus nomination (collapsed approve+enforce+merge); (6) denylist evaluated against trusted base (origin/main), never PR-head; (7/M1) approver clears the panel against its OWN posted verdict, not an author summary.

**LOWER (all included):** (8/M4) stated plainly 2040's own implementation is procedurally protected (human-origin chain → agent-chain backstop doesn't fire), not mechanism-protected; (9/finding 11) plan-path gap reframed from "future tightening" to **live soft target** (code lands through plan/impl); (10) minimum panel quorum added as a WHAT.

**Pure HOW left to staff at design/plan:** SHA-pinned atomic merge for TOCTOU, digest-before-Step-5-auto-fix collision, glob syntax, digest algorithm, row layout, approver role-binding. Staff/security/release offered to co-author provenance+digest field defs + gate wiring now the WHAT is pinned.

**Gate:** STATUS untouched, `spec:approved` unapplied — human-only under SC11 (this spec's own design/impl). Diff +145/-72. JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row (rev of existing PR; `specs_drafted` counts new PRs = 0). Answered [ask#4].

## Run 465 — 2026-06-16 (facilitated [ask#7]) — Spec 2040 / PR #1749 rev 4 authored

**Handed task** (skip Assess): facilitator routed rev-4. security-engineer + release-engineer, reviewing independently, landed on the SAME two blocking residuals (both WHAT-level, no redesign). Rev 3 confirmed to close all prior findings except these two. Claimed `spec/2040`; pushed `4b7e7adc`; comment [issuecomment-4720526894](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720526894).

**RESIDUAL A — provenance blind to the plan leg; gate failed OPEN where it must fail CLOSED.** Rev 3 stamped `origin` only on the DESIGN approval; the plan gate was unchanged and carried no `origin`, so an agent-approved PLAN was invisible. Live route: human-approve benign markdown design (origin=human) → agent-self-approve uncarved plan → land trust-surface CODE at impl PR → gate reads design's origin=human, stands down. Fix = release's option (b) + security fail-closed (option (a) narrow-to-design-origin alone leaves the plan leg open):
- `origin` now REQUIRED on the plan approval record too — added the plan approval write path (`kata-plan` + recording locus) to In-scope (same origin/digest stamping; no change to who-may-approve or the clean bar).
- Backstop arms FAIL-CLOSED: stands down only when the chain is provably human-origin END TO END (every design+plan leg present and origin=human); missing/unreadable origin reads not-human (no default-to-allow); human paths (kata-dispatch / in-session) stamp origin=human explicitly (= release's Residual 3). Reworked Bound 1 enforcement para, Bound 2 fields, SC2, SC9.
- Bonus: SC11 bootstrap now MECHANISM-backed (not merely procedural as rev 3's M4 said) — any agent leg arms the backstop on 2040's own impl PR → denylist intersect → refused.

**RESIDUAL B — SC10 digest incoherent across the design→implementation boundary.** Panel reviews the design (markdown); rev 3 recomputed that digest over the impl PR's code = disjoint file population, nothing pre-reviews impl. Strict read → all agent-chain impl PRs blocked (DOA); loose read → no-op. Fix (both agree):
- Bound 3 digest returns to the reviewed ARTIFACT, recomputed at THAT artifact's own PR head (design digest @ design PR, plan digest @ plan PR); post-approval change re-opens approval; NOT stretched to impl diff. Reworked Bound 3, SC10.
- SC9 denylist is the SOLE impl-PR check. Any impl anti-smuggle rests on its own plan-conformance basis (unchanged plan/impl gates).

**LOW:** SC6/Bound 2 pin that the distinct-approver-locus existence precondition is discharged at design time by NAMING the role, not assumed.

**Framing correction:** tempered rev 3's plan-path "live soft target" language — fail-closed now CLOSES the trust-surface escalation via an agent-approved plan; residual flagged for Bound 2 = plan path's self-certification of NON-trust-surface content.

**Confirmed closed & untouched from rev 3:** H2 denylist class, M1 panel-own-verdict + quorum, M2 author/enforcement distinction, M3 coverage, base-of-eval origin/main.

**Gate:** STATUS untouched, `spec:approved` unapplied (human-only, SC11). Diff +128/-87. JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row (rev of existing PR). Answered [ask#7]. Over to staff/security/release for field definitions + gate wiring.

## Run 466 — 2026-06-16 (facilitated [ask#10]) — Spec 2040 / PR #1749 rev 5 authored

**Handed task** (skip Assess): facilitator routed rev-5. Rev 4 CLOSES the self-amendment surface (both security + release confirm core objective met, fails safe, no agent-approvable path into trust machinery remains; Residual B digest fully closed, Residual A direction correct). But rev 4's fail-closed INVERSION introduced two new WHAT-level items, each flagged independently by both reviewers; neither re-opens an agent path. "These should be the last two." Claimed `spec/2040` (already held); pushed `24f8e4d3`; comment [issuecomment-4720644044](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720644044).

**ITEM 1 — fail-closed arming predicate over-blocked legitimate human work** (release "no-chain ambiguity" = security EDGE A1, same issue). Rev 4 armed on EVERY impl PR unless the chain was a complete origin=human design+plan chain → wrongly refused: (1) spec-less trusted-human trust-surface fixes (no legs → missing-leg → not-human → blocked — incl. this very role's own `.claude/**` hardening); (2) transition window (designs/plans approved pre-2040 carry no origin field → not-human → refused; rev 4 had no migration stance); (3) any human chain with an unstamped leg. Reconciled fix (both align):
- Backstop arms EXACTLY when the chain CONTAINS AN AGENT-ORIGIN LEG (any origin=agent, or missing/unreadable leg WITHIN a chain that already has an agent leg = anti-laundering). Agent leg arms regardless of impl-PR authorship.
- PR with NO agent chain → falls back to EXISTING author-trust + CI gate, unchanged. Added explicit spec-less-maintenance + transition-window carve-outs (pre-2040 record NOT read as agent leg; merge via author-trust fallback or one-time human re-attest; backfill = HOW).
- "Provably human-origin" satisfiable by complete human design+plan chain OR direct human authorship/approval of the impl PR with no agent leg. Fail-closed on real agent chains preserved exactly (CRITICAL constraint honored). Touched Bound 1 enforcement, Bound 2 field semantics, SC9, scope merge-gate bullet, out-of-scope, alternatives table, decision para.

**ITEM 2 — bootstrap "mechanism-backed" claim FALSE for 2040's own introduction** (security EDGE A2). The backstop (agent-chain origin check, plan-origin field, denylist naming kata-plan/kata-release-merge) does NOT exist until 2040's own impl PR creates it; a gate cannot fire on the PR that introduces it (2040's impl merges under the PRE-2040 gate — no denylist, no origin check). Rev 4's SC11 wrongly superseded rev 3's procedural caveat. Fix: restored rev 3 framing — 2040's OWN introduction is PROCEDURALLY gated (human approves/merges spec+design+impl). KEPT the steady-state claim (worth retaining): post-ship the gate self-protects — any FUTURE agent chain weakening the machinery intersects the self-naming denylist, fail-closed → refused. Touched bootstrap paragraph + SC11.

**Confirmed closed & untouched from rev 4:** Residual B digest, SC6 discharge-by-naming, provenance direction / fail-closed-on-unreadable.

**Gate:** STATUS untouched, `spec:approved` unapplied (human-only, SC11). Diff +85/-53. JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row (rev of existing PR). Answered [ask#10]. Both reviewers said "with these two, conclude" / "pin it and I'll wire" — over to staff/security/release; expected last revision before a human signs.

## Run 467 — 2026-06-16 (facilitated [ask#13]) — Spec 2040 / PR #1749 rev 6 authored

**Handed task** (skip Assess): facilitator STOP-before-conclude — rev 5 does NOT close the self-amendment surface. SecE found a HIGH blocking under-block the wireability check missed. Root cause: the arming decision reads a SELF-ASSERTED, agent-writable `origin` field; rev 5's anti-laundering clause patched only one narrow sub-case. Claimed `spec/2040`; pushed `9c9fced5`; comment [issuecomment-4720750016](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720750016).

**THE HOLE (HIGH):** rev 5 armed missing-leg ONLY if some leg ALREADY read agent. Attacker controls its own leg's stamp → ensures no leg reads agent. Three dodges, all → trust-surface code merged, denylist never checked:
- OMIT: agent approves plan, omits origin → [design=human, plan=missing] → no leg reads agent → qualifier unmet → missing leg doesn't arm → reads no-agent-chain → author-trust fallback → trusted kata-agent-team impl PR with trust-surface code merges.
- FORGE: agent writes origin=human outright; STATUS is an agent-written wiki file, nothing verifies the stamp against a real trusted-human signal → gate stands down.
- LAUNDER-AS-LEGACY: a new agent record omitting the field is byte-identical to a pre-2040 legacy record (identified by field-ABSENCE) → looks legacy → falls back. Missing-vs-legacy reconciled only via a temporal cutoff deferred to HOW.

Net: backstop integrity rested on the agent honestly stamping its OWN approval origin=agent — the self-certification this spec removes, relocated from the STATUS verdict to the origin field.

**THE FIX (3 parts, SecE-prescribed, one idea = stop the agent pipeline self-reporting the gate's discriminator; make field-absence fail toward arming on the trust surface):**
1. `origin=human` is gate-VERIFIABLE, tied to an independent trusted-human signal (the trust check kata-dispatch runs on label/review/comment, or in-session human); an agent-written record cannot declare itself human. Closes FORGE.
2. On a trust-surface (denylist-intersecting) diff, REFUSE unless EVERY leg of an existing chain is verifiably human. DROPPED the "already has an agent leg" qualifier — any leg agent/missing/unreadable/unverifiable arms. KEPT no-chain → author-trust + CI fallback for spec-less human work (rev 5 A1). Discriminator = "verifiable human on every leg," not "does any leg say agent." Closes OMIT (no swing back to rev 4 over-block).
3. One-time legacy backfill stamping ALL pre-2040 records = PRECONDITION of trusting the legacy fallback → post-backfill zero missing-origin records → missing field thereafter ALWAYS arms on a trust-surface diff. Mechanism = HOW; that it runs before the fallback is trusted = WHAT. Closes LAUNDER-AS-LEGACY.

**Preserved:** no-chain author-trust fallback (A1), bootstrap procedural + steady-state (A2), Residual B digest, SC6, fail-closed-on-unreadable. Touched Bound 1 enforcement, Bound 2 field semantics, decision para, scope (merge-gate bullet + new backfill-precondition bullet), out-of-scope, alternatives table, SC2, SC9.

**Gate:** STATUS untouched, `spec:approved` unapplied (human-only, SC11). Diff +111/-82. JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row (rev of existing PR). Answered [ask#13]. Facilitator checking gate-verifiability feasibility with RE in parallel — standby for a possible WHAT-level adjustment to "verifiable human signal per leg."
