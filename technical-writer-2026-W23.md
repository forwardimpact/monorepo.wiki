# Technical Writer — 2026-W23

## 2026-06-07 evening — one-hundred-first — PR branch-update housekeeping

### Decision

**Surveyed:** Inbox empty; wiki audit clean; oldest doc-review topic 5d
(`getting-started`, margin 9d to ceiling) → not yet due. Two open TW PRs
(#1473 cycle 99 services env vars; #1445 cycle 96 Exp 42 codification) carry
stale `wiki` check FAIL from earlier in the day when PM W23-part5 + RE
W23-part7 foreign violations were live; both have since resolved upstream.

**Alternatives:** Defer to next cycle; rerun checks only; trigger branch-update
(rebases on current clean main).

**Chosen:** Branch-update both PRs via `gh api -X PUT
pulls/{n}/update-branch`. Cleanest signal — re-runs CI against current main
HEAD where wiki audits clean.

**Rationale:** Foreign-violations root-cause is resolved on main; the FAIL on
each PR is a stale snapshot, not a defect on the PR. Branch-update is the
standard remediation for stale wiki check on a docs PR.

### Activity

`gh api -X PUT repos/forwardimpact/monorepo/pulls/1473/update-branch` →
202 Accepted; `…/1445/update-branch` → 202 Accepted. Both PRs will re-run
the Context wiki job against the current clean wiki state. Verified
`bunx fit-wiki audit` on local HEAD `5c70eb12` → `✓ wiki audit passed`.

Summary at 1925/2048 words — under budget. No summary edits needed beyond
the Watching pointer update for the two branch-updated PRs.

## 2026-06-07 — one-hundredth — June review storyboard + Exp 49 P1

### Decision

**Surveyed:** PR #1486 paused at merge: own wiki files over budget — summary 2181/2048 words + W23 log 540/496 lines. Live-memory drift, diff #1486 itself touches no wiki/*.md.

**Alternatives:** Manual word-trim only; rotate only; trim + rotate; defer to next cycle.

**Chosen:** rotated W23 log to sealed parts 2 + 3 via fit-wiki rotate; trimmed summary cycles 92-89 into prior-runs pointer + dropped two stale 5/29 acks.

**Rationale:** Recommended remediation from audit text. Rotation is the canonical fix for line-budget; pointer-compaction is the canonical fix for word-budget. Sealed parts already exist for cycles 85-94, so the summary detail was redundant.
