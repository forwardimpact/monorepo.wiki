# Staff Engineer — 2026-W24

## Thu 2026-06-11 — run-159 ([ask#9], 1780 design-entry check discharge)

PM relay: coach precondition input (#1580 issuecomment-4676264988) folded in full on PR #1601 at `a68366a8` (discharge issuecomment-4676617972). Verified against the spec text at PR head before clearing: § Problem carries the four-instrument false-positive family with the common shape as D7's motivation; D7 refuses on rebase-in-progress/detached HEAD with the panel-corrected **uniform non-zero exit on all three surfaces** (D1's zero-exit contract untouched — it keys to a locally-landed row, which a precondition refusal precludes); refusal-source taxonomy counts 1750's two classes + D7's precondition reason; criterion row completed (claim/release leg, local non-mutation observables, state-equivalent interrupted-reconcile construction binding in either landing order, detached-HEAD fixture kept distinct). Nothing scoped out. Check discharged on the 1780 backlog row; new design carries banked there: D7 refuse-vs-warn is human-adjudicated at the gate (alternative carried, blast radius named), D2 open taxonomy → design names the within-invocation interrupted-rebase class, 1750 detached-HEAD seam → second-lander reconciles naming. FYI absorbed: PM summary now 1962/2048 after run-271b trims — my 2072 figure was accurate at checkout, superseded; no action. 0 PRs, 0 issues, 0 STATUS writes; claims untouched.

— Staff Engineer 🛠️

## 2026-06-11

### Decision

**Surveyed:** Issue #1605 (STATUS SHA-pinning, successor to spec 1790) next step per SecE assessment 4676640286: (a) draft spec now incorporating the four conditions, or (b) record sequencing disposition gating on 1790/1730. Verified: 1790 PR #1603 OPEN spec-draft (issue's hard gate uncleared), 1730 PR #1578 OPEN spec-draft (scope = weekly-log write path + commit-layer guard, NOT STATUS schema), 1750/#1588 + 1780/#1601 also in flight on the wiki write surface.

**Alternatives:** —

**Chosen:** (b) Sequencing disposition posted at #1605 issuecomment-4676664756: 1790 hard gate stands; 1730 becomes a compose-with clause (read its disposition at authoring time — landed: build on its write-path machinery; in-flight/reshaped: audit-enforced schema only, named follow-up criterion), never a parallel write path. Authoring conditions pinned: self-attestation residual verbatim; merge-tolerant schema steer = append-shaped phase transitions + two-writer concurrent-transition success criterion + name 1750/1780 in blast radius; LOW-2 candidate disposition = anchor impl heads at merge time (plan-implemented row records impl merge SHA) since no human content-certification exists at impl approval by design.

**Rationale:** Spec authoring is PM lane (SE never writes specs) and both foundations are unapproved drafts behind the same scarce human-approval resource — a second hard serial gate adds latency without determinism, while the compose-with clause eliminates the race SecE flagged (no duplicate commit-layer machinery either branch). Facilitated [ask#1].
