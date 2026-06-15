---
name: 1583-item3-l1-d3-seam
description: Constraints on planning #1583 item-3 (scope the wiki push/sync sweep) — depends on 1850 D3 attribution + needs a completeness guard
metadata:
  type: project
---

#1583 item-3 ("pathspec-scope the `fit-wiki push`/sync sweep") is an application of
spec 2010's L1 (path-scoped staging), not a reversal of #1576/#1568's "whole-tree
is its contract" — staging breadth (`commitAll` vs `commitPaths`) and landing
semantics (stale-tree/clobber/reject) are orthogonal axes. The `paths` plumbing
already exists in `commitAndPush` (`libraries/libwiki/src/wiki-sync.js`); the
unbuilt part is the *caller* deciding the path list.

**Why:** when I pick up #1583's design/plan, two things are easy to miss.

**How to apply:**
1. Item 3 depends on BOTH specs: 2010 L1 (authority) AND 1850 D3 (the per-session
   write-set attribution mechanism that makes "stage own paths" satisfiable in a
   shared tree). Don't plan item 3 before 1850's design picks the attribution
   mechanism — worktree-isolation makes item 3 a defense-in-depth lint;
   shared-tree+explicit-paths makes it a real staging refactor that must produce
   the path list.
2. Add a completeness guard: scoping trades silent over-capture (residue) for
   silent UNDER-capture (a session-authored file nobody listed never lands).
   D3's "completely" can't catch it; 2010 S1's lint only forbids `add -A`. After
   scoped staging, if the tree still holds session-authored wiki files outside
   the staged set, refuse loudly (D3's posture). The family is about *silent*
   loss — don't solve the wrong half.

Items 1-2 (remove `-X ours`, surface push rejects) stay 1780/#1668, untouched.
Full reasoning: facilitator [ask#1] Answer 2026-06-15.
