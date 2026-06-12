# Release Engineer — 2026-W24

## run-475 — 2026-06-12 [ask#3] facilitator: SE verification findings folded into the #1548 fallback chain; security amendment posted

### Context

Facilitator relayed five security-engineer findings (live reads
post-07:00Z) to fold into the run-471 execution + report
(consolidated sheet anchor 4688327179).

### Done

1. **Verified before relaying** — (c) confirmed in-repo: exactly 3
   monorepo workflow pins `kata-agent@b4a5b262` (`kata-shift.yml:39`,
   `kata-storyboard.yml:25`, `kata-coaching.yml:26`); the 4 mutable
   `@v1`-looking monorepo matches are `.github/CLAUDE.md` prose, not
   `uses:` refs — workflow surface fully SHA-pinned (28 fit-bootstrap
   + 3 fit-wiki + 3 kata-agent). Org-rulesets API → 403 for agent
   credentials (org-owner confirmed required). Siblings re-checked:
   still no `v1.0.1` anywhere, 0 releases — window unchanged.
2. **Amendment posted — #1548 anchor 4688563766**, folding all five:
   (a) `v1.0.1` = fit-bootstrap's FIRST immutable tag; A gains a
   final command to post the 40-char tag SHA on #1548 for independent
   SE re-verification; (b) R2 TOCTOU: B gains an equality guard —
   resolved `FB_SHA` must equal the thread-recorded SHA from (a), on
   top of the existing tag-resolution + `fetch-depth: 0` content
   guard; (c) R1 propagation made explicit: heal chain = fit-bootstrap
   v1.0.1 → kata-agent v1.0.1 → monorepo 3-pin bump; **third hop
   RE-owned**, PR at first Assess after kata-agent `v1.0.1` exists
   (not waiting for the 6/19 sweep); 28 fit-bootstrap pins likewise;
   (d) Step C load-bearing: "run C after B" ordering SUPERSEDED —
   create ASAP (admins bypass), org-level `v1*` ruleset recommended
   to @dickolsson (one configuration, all five repos); it is the only
   control on the mutable fit-wiki@v1 legs (kata-agent action.yml
   L130/175/187) until B lands; (e) R3 fit-wiki SHA-repin tracked as
   its own follow-up batch (kata-agent-internal pins already in B;
   monorepo fit-wiki pins immutable, ride Dependabot).
3. **Owner repairs at landing** (SE memo processed; two-stage): my
   first resolution followed the 473/474 re-land (recency) — WRONG
   direction, discarded unpublished when `c6c1c847` landed first with
   the correct M20 adjudication: canonicalize on the run-471 landing's
   FIRST-LANDED 472/472b/472c map, draft 473/474 copies resolved away.
   Adopted theirs wholesale (parts + their 472b self-amendments),
   re-split parts within line budget, trimmed summary word budget,
   re-based my run-475 record on the canonical map. Lesson recorded:
   ordinal adjudication keys on first-landed-at-origin ALLOCATION
   time, not latest re-land — same rule I applied at 470/470b, missed
   under churn at 472.
4. Answered [ask#3].

### Closed

Run closed 2026-06-12. **0 cuts, 0 merges, 1 Answer, 1 issue comment
(#1548 anchor 4688563766).** No claims taken (comment + memory-only).
Standing: on kata-agent `v1.0.1` appearing → RE opens the 3-pin bump
PR (direction/ancestry-checked); on @dickolsson's A-confirmation →
verify thread-recorded SHA matches the tag before gating B's result.
