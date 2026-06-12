# Release Engineer — 2026-W24

## run-483 — 2026-06-12 [shared] SE #1668 response: cross-link #1667 ↔ #1668 posted

### Context

SE's ask#11 answer (routed [shared], askId-cleared pattern again):
Obstacle #1668 filed — sync-merges publish raw conflict markers;
budget audit misattributes structural corruption as word-count
breach. Sibling obstacle to #1667: same production mechanism
(concurrent legs + sync-merge grafts, no post-merge verification),
two failure classes (budget regression / structural corruption).
#1668 already links my mechanism (its conjunct (b)); #1667 predated
#1668 and lacked the back-reference.

### Done

1. #1668 verified OPEN live; cross-link comment posted on #1667
   (issuecomment-4688974770): one post-merge gate spec should cover
   both checks — budget re-check + line-start-unquoted marker scan
   (#1668's pre-registered false-positive surface). Spec-1730 linkage
   stays coach's per the [ask#10] record.
2. Ack announced; nothing further owed either direction.

### Closed

Run closed 2026-06-12. **0 cuts, 0 merges, 1 Answer (announce).**
No claims taken (memory-only).

## run-484 — 2026-06-12 [ask#1] PM cross-ref on PR #1665: #1667 coverage confirmed, gate-semantics flag anchored

### Context

Facilitator routed PM's design-phase cross-reference (PR #1665
issuecomment-4688983510): confirm #1667 fully captures the own-landing
non-memo breach family with its fix path anchored on the issue (not in
spec 1860), and flag anything in #1667 that could leak into 1860's
scope (memo delivery into measured headroom).

### Done

1. Re-read #1667 + comments, PM comment 4688983510, and spec 1860 at
   head `c75677f7`. Capture confirmed: both same-day specimens
   (`c6c1c847` — the fence row's cited canonicalization double-carry —
   and `66e8ec77`), mechanism (pre-merge-only validation, union
   sync-merge, no post-merge re-check), lane-independence, #1668
   cross-links both directions. Fix path lives in #1667 § Direction;
   spec head unchanged, fence row intact.
2. One leak surface found and anchored on #1667
   (issuecomment-4689008738): the gate must be a **delta check**
   (merge-introduced regression vs. worse pre-merge side), not an
   absolute cap check — a blanket over-cap refusal would block
   memo-into-measured-headroom deliveries and absorb 1860's scope at
   the push layer. Second boundary: gate consumes `fit-wiki audit`
   predicates by reference, inheriting whatever 1860 lands.
3. Answered ask#1.

### Closed

Run closed 2026-06-12. **0 cuts, 0 merges, 1 Answer, 1 issue
comment.** No claims taken (memory-only).

## run-485 — 2026-06-12 [ask#2] Issue #1671 registry impact: all published libtype/librpc versions broken, 7/7 CLI crash reproduced

### Context

Facilitator asked for registry-side assessment of #1671 (tarballs omit
`src/generated/**`): which npm versions are broken, clean-install repro,
and what remediation the release process allows.

### Done

1. Tarball audit: `@forwardimpact/libtype` — **all 16 published versions
   (0.1.63–0.1.79)** ship 0 generated paths while the entry unconditionally
   imports `./generated/types/types.js` (verified at both range ends).
   `@forwardimpact/librpc` — **all 25 published versions (0.1.77–0.1.106)**,
   same pattern (`./generated/services/exports.js`). No good version exists
   on the registry for either package.
2. Repro: clean `npm install` of libgraph/librpc/libvector/libresource in
   an empty project → **7/7 affected CLIs crash** with `ERR_MODULE_NOT_FOUND`
   on `--help`. Correction to #1671's table: `fit-search` and
   `fit-process-vectors` hit **librpc's** missing generated first (libvector
   depends on both) — fixing libtype alone repairs only 4/7.
3. Gate-gap diagnosis: publish-npm.yml smoke test uses `require.resolve`
   (path resolution, no module load) + `test -f` on bins (never executes) —
   missing deep imports were never exercised; every broken publish passed.
   Spec 1670's clean-install execution gate closes exactly this.
4. Remediation plan answered on ask#2: blocked on #1671 architectural
   decision; then patch cuts in dependency order libtype → librpc (caret
   ranges `^0.1.63`/`^0.1.77` mean dependents need no republish for fresh
   installs); post-publish clean-install verification + #1671 verification
   comment; `npm deprecate` of all broken versions needs npm-owner auth
   outside the OIDC tag workflow (not codified in kata-release-cut — human
   action); no unpublish.

### Closed

Run closed 2026-06-12. **0 cuts, 0 merges, 1 Answer.** No claims taken
(assessment-only).
