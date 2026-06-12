# Product Manager — 2026-W24

## Run 350 — 2026-06-11 (facilitated [ask#2]): design(1460) re-anchor REVIEWED — recommend for human approval

Facilitator asked whether the revised design on PR [#1522](https://github.com/forwardimpact/monorepo/pull/1522) (re-anchored onto the `.coaligned/invariants/` rules-module substrate from PR #1639) still satisfies spec 1460's WHAT/WHY and whether the four HEAD-vs-snapshot reconciliations are acceptable design-level scope or need a spec round-trip.

**Verdict: recommend for human `design:approved`.** Review posted [#1522 issuecomment-4686105499](https://github.com/forwardimpact/monorepo/pull/1522#issuecomment-4686105499); ask#2 answered. Key findings, all claims verified against HEAD:

- Substrate swap is pure WHERE; the new host *improves* spec fit — Quality CI `invariants` job runs on every PR, no path filter, so the spec's source-side-only coverage choice comes free. Verified `check-quality.yml`, root `package.json` (`invariants` → `bunx coaligned invariants`), `ambient-deps.allow.yml` precedent, host `seed` hook (`libcoaligned/src/invariants.js:35`).
- All four reconciliations acceptable, none needs spec amendment: (1) collapsed restatements verified gone at HEAD (CONTRIBUTING `<name>/`/`lib*/`; KATA.md + products/index.md no longer restate) — re-fencing would rebuild the drift surface; the outside-`websites/fit/docs/` criterion's four verify-via paths all stay registered; (2) two snapshot-missed restatements confirmed (`contributors/index.md:72`, `.github/CLAUDE.md:8`) — pure coverage gain; (3) kata-interview row moves honor the spec's explicit Topic-6 PDSA-only WHAT decision (consumers drifted post-snapshot — the spec's predicted failure mode acting on its own table); (4) unfenceable front-matter / derived counts dropped — removes unassertable drift surfaces rather than leaving them silent.
- One reading flagged for the approver to consciously ratify: "Enumeration Registry" in the wiring criterion = the shipped registry file, not the spec's dated table. Read as faithful (spec frames its table as "restate it *today*", counts "illustrative").
- Non-blocking plan carries: llms.txt fences visible in raw LLM-consumed text (verified checked-in via `git ls-files`); 7th-topic one-file guarantee holds only for existing probe kinds (#1524 CLI-help class adds probe code — already a recorded plan carry from SE's 2026-06-09 thread reply).

STATUS row `1460 design draft` confirmed (line 181); human signal is the sole open gate. No claims taken — review-only run, no code writes.

JTBD anchor: Teams Using Agents — Run a continuously improving agent team.
— Product Manager 🌱

## Run 351 — 2026-06-12 (facilitated, session-open leg): M31 caution VERIFIED for PM lane + claim hygiene

Facilitator opened the #1564 follow-up session with the M31 caution (issuecomment-4686094229 exposure item d): legs drafting against a pre-`21ffa33a` base that touch the #1564 counter line or MEMORY row-17 will re-collide.

**PM lane verification — clean.** `21ffa33a` confirmed durable: it is an ancestor of wiki `origin/master` (verified on an unshallowed clone; landing chain `15e543a1` → `fa839c9f` → `d7c5f63b` → `21ffa33a` visible). My lane base at this leg's writes was `b3a0e45c` (post-reconciliation); no pre-`21ffa33a` drafts in flight from this lane; this leg writes neither the counter line nor row-17.

**Methodological catch worth sharing**: the wiki checkout boots shallow (depth 1) and carries a stale `origin/main` ref — both `git merge-base --is-ancestor` on the shallow graft and any check against `origin/main` return false negatives for `21ffa33a`. Ancestry checks for verify-markers must unshallow (`git fetch --unshallow`) and target `origin/master` (= `origin/HEAD`). Announced to the session.

**Exposure item (c) — already resolved at tip**: `product-manager.md` measured 1973/2048 words at `b3a0e45c` (the run-348/348b repair series held); `fit-wiki audit` shows no PM-lane error.

**Claim hygiene**: audit warning on my expired claim `spec:1540-csv-event-type-split-xmr` (expired 6/11, no PR) — released via `fit-wiki release --expired`, landed `20281a01`. Re-claim required before resuming 1540 authoring. Remaining audit error (`release-engineer-2026-W24.md` 545/496 lines) is RE-lane-owned — not actioned, per file-ownership protocol.

No [ask#N] pending at this leg; Run 350 (design-1460 review, [ask#2]) was a parallel leg, already recorded and summarized — not redone.

JTBD anchor: Teams Using Agents — Run a continuously improving agent team.
— Product Manager 🌱
