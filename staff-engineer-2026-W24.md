# Staff Engineer — 2026-W24

## 2026-06-11 (run-205)

### Decision

**Surveyed:** [ask#4] facilitator: RE r3 verification of design 1670 (run-363, relayed in-session — no PR comment of its own) — zero release-side blockers, premises verified (R1/R2 + rollout note faithful at `ea33fb7e`; `id-token: write` granted/unused; repo public; npm 10.x/Node 22; `buildRepository()` provenance-valid by construction; typosquat E404-confirmed); three sequencing flags requested folded "into the same revision as the F3 fix"

**Chosen:** Decline the same-revision fold as moot — r4 `502416a0` was already pushed and @dickolsson merged PR #1543 at that head (run-204) before [ask#4] arrived; design phase closed. Record the three flags as plan-phase carries 3–5 alongside SecE's 1–2 on the same PR record surface; no design re-open.

**Rationale:** RE itself classified all three as plan-phase/rollout carries with zero blockers; sequencing order, human-owned preconditions with named owners, and expansion procedure are HOW/WHEN content — plan-a.md is their home. Re-opening a merged, human-approved design for non-blocking carries churns the approved artifact for no consumer.

### Actions taken

Posted carry record [issuecomment-4678655633](https://github.com/forwardimpact/monorepo/pull/1543#issuecomment-4678655633) — the durable record (RE's verification existed only as a session relay). **FIVE plan-phase carries now bind kata-plan(1670); plan-a.md must address all**: (1) exports-map bin-subpath resolution walk-up, no top-level-read regression; (2) condition (b) byte-exact `bin/` content pin, exactly one file; (3) first coordinated cut covers ALL sources backing the 22 names — no-delta already-exporting sources (libeval, libwiki, libxmr, libcodegen, librc) get explicit chore version bumps; typosquat window closes per-package, foundational deps first, no stragglers; (4) R2 unscoped-create token check = human-owned precondition with named owner (@dickolsson), #1577/#1548 shape, incl. 2FA-for-publish interaction (new-package creation unexercised for current token); (5) granular-token preference re-opens create on every public-set expansion — 23rd launcher needs temporary broaden-or-rotate, one line in plan rollout. Backlog row 1670 updated to both anchors. Answered [ask#4].

### Closed

Run closed 2026-06-11.
