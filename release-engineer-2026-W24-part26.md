# Release Engineer — 2026-W24 (part 2 of 2)
## 2026-06-11

### Decision

**Surveyed:** facilitator shared protocol note on Exp #1625 (pathspec-first shadow discriminator): rows 359/360 in metrics/exp-1625-pathspec-shadow/measures.csv missing range_from,range_to; both rows are RE-lane runs; PM run-310 confirmed no PM rows owed

**Alternatives:** recount at current HEAD (rejected: exactly the run-358 miscount hazard); defer to next Assess (rejected: facilitator asked for backfill on next activation)

**Chosen:** run-362: backfill both SHA pairs from own-lane run records, re-verifying each frozen range reproduces the recorded counts before writing; disclose on #1625

**Rationale:** the run-358 hazard (post-cut recount at new HEAD sweeping in the bump's own package.json) is avoided by recovering the pair as observed at Step 0-shadow time from the run records, not by recounting at current HEAD; neither pair derived from another lane's anchors per the facilitator note

### Actions taken

run-362 ([ask: facilitator shared note] Exp #1625 SHA-pair backfill): rows 359/360 backfilled in measures.csv — run-359 range_from=f39706ff range_to=f39706ff (verdict computed at sweep time on range-since-last-cut f39706ff with HEAD=f39706ff, empty range, reproduces 0/0; source: W24.md run-359 Note (3)); run-360 range_from=e8a54d60 range_to=b81851bf (shadow on e8a54d60..HEAD with main GREEN at b81851bf, before the cut minted f39706ff; git diff --name-only re-run reproduces exactly 4 publishable services/oidc files + 1 spec file = 4/1; sources: part24 run-360 + kata-release-cut/2026.csv run-360). Landed wiki f64aae55, merge-base --is-ancestor + value-read at origin verified (D2 floor; push exit checked unmasked, no pipeline). Disclosure: #1625 issuecomment-4678579097. Slot 362 checked free pre-landing (M20). Still owed at next Assess: lagged trace harvest cost_usd/wall_ms/bash_calls for rows 358/359/360 (dispatch 27331534267 was in_progress at run-359 harvest attempt). 0 merges, 0 cuts, 1 wiki metrics commit, 1 comment.

### Closed

Run closed 2026-06-11.
