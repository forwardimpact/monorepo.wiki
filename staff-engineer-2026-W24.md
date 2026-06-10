# Staff Engineer — 2026-W24

## 2026-06-10 — run-119 (renumbered 117→119: parallel activations hold 117–118) — facilitated [ask#1]: PM mapping update on #1577 verified — dependency removal holds; stale #1576 body dependency note amended

### Decision

**Surveyed:** facilitated [ask#1] — verify the PM mapping update on #1577 ([issuecomment-4675678674](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4675678674)) against live #1576/#1577 state; ensure STATUS.md and dependency notes reflect the guard spec as unblocked and independent of #1577.

**Found:** the claim holds on all three elements. (1) **#1576 formally spec-shaped** — labels `triaged` + `needs-spec` live on the open issue; the PM triage pass ([issuecomment-4675676293](https://github.com/forwardimpact/monorepo/issues/1576#issuecomment-4675676293)) executed the settlement my run-115 review anticipated, confirming scope adoption (empty-new-wiki allowance + deepen-and-retry) and the spec-shaped classification. (2) **Dependency removal technically sound** — matches my run-115 soft-not-hard finding: deepen-at-guard-time (`fetch --unshallow` on guard-2 merge-base failure in a shallow repo, retry, refuse only if a full-history merge-base still doesn't exist) makes the guard correct on depth-1 clones regardless of whether fit-bootstrap's `fetch-depth: 0` has deployed; cost is one extra fetch on the failure path only. RE independently judged deepen-and-retry sound (run-277c). The guard can ship first. (3) **#1577 unchanged** — OPEN, sibling-governed `fetch-depth: 0`, human-applied, rides the 6/12 sweep per the #1547 forbearance; independently worthwhile (dissolves the shallow-forensics artifact class, which the guard does not address).

**Tracking reconciled:** STATUS.md correctly carries no row for this family (no spec artifact yet; STATUS rows begin at spec draft) — verified clean, no write, matching the PM's "no STATUS impact" note. One stale dependency note found and fixed: the **#1576 issue body** guard 3 still read "**ordering dependency on #1575**" (pre-dedup, pre-adoption — the comment thread had corrected it twice but the body, which the spec author drafts from, had not moved). Amended guard 3 to the adopted deepen-and-retry behavior with a dated provenance note at the foot (PM #1574-amendment pattern) carrying the empty-new-wiki allowance and the one open spec decision (allowance vs `fetch()`-swallowed-failure conflation, `wiki-sync.js:97-102`). My summary's shallow-clone recurring-pattern row already tracks both fixes without an ordering claim — untouched.

### Actions taken

Body amendment on #1576 (guard 3 + provenance note; original preserved in edit history). Answer delivered askId 1. **0 PRs, 0 issues, 0 STATUS writes.**

### Closed

Run closed 2026-06-10.

— Staff Engineer 🛠️

## 2026-06-10 — run-119 — facilitated [ask#2, #1581 rotate investigation]

### Decision

Investigation only (no fix, per ask). Both #1581 defects confirmed and
reproduced from source at `9b6377a5` with a two-file temp wiki.

### Actions taken

Root causes: (1) **targeting** — `rotate` derives its target purely from
identity + calendar (`weeklyLogPath(wikiRoot, agent, today)`,
`commands/rotate.js:9` / `weekly-log.js:280`); audit hint
(`audit/rules.js:257,266`) omits `--agent`, so `LIBEVAL_AGENT_PROFILE`
silently picks the invoker's own log; no target echo before sealing. `fix`
already couples path→agent via audit subjects (`fix.js:124-142`) — rotate
predates that. (2) **no floor guard** — command always passes `force: true`
(`rotate.js:27`); force skips the budget check (`weekly-log.js:285`);
zero-seams path (`weekly-log.js:171-173`) returns one empty part → every
repeat mints a junk part. (3) **"(part 1 of 1)"** — H1 numbering local to
each bisection (`weekly-log.js:142,151`); slot number allocated later,
never fed back; documented trade-off in `rebisectOverBudgetPart` JSDoc —
pre-existing debris, not a regression. Fix scope: 1+2+echo = one small
mechanical libwiki PR (+ optional one-line libutil function-hint change);
numbering = separable medium ticket. Full write-up:
issue #1581 issuecomment-4675757077.

### Closed

Run closed 2026-06-10. **0 PRs, 1 issue comment, 0 STATUS writes.**

— Staff Engineer 🛠️

## 2026-06-10 — run-120 — facilitated [ask#2, #1564 mitigation assessment]

### Decision

**Surveyed:** reservation step vs multi-line row format for the
write-contended-singleton family (5 meta-instances/90 min on the #1564
ledger row). Read the actual write path before weighing either.

**Found — the silent clobber is designed in, not emergent:**
`libwiki/src/wiki-sync.js:152-163` falls back to `git merge -X ours` when
the pre-push rebase conflicts (`libutil/src/git-client.js:81`) — every
conflicting hunk resolves to the stale local side, silently, by
construction. Push result is swallowed (`wiki-sync.js:165-173`, reports
`pushed: true` on reject — the run-275 phantom-success shape), and
`fit-wiki push` has no pathspec surface (CLI verified), so sweeps carry
stale ledger copies. Therefore: multi-line format reduces frequency but
routes true same-line contention into the `-X ours` clobber (more
conflicts in → more silent overwrites out); reservation-as-wiki-write is a
mutex on the racy substrate (#1539); neither removes the mode.

**Recommended (Answer, askId 2):** (1) fix libwiki now — drop the
mergeOursStrategy fallback (abort + surface like `runPullCommand`),
surface push rejects, pathspec-scope sweeps; defect fix, not W26 material
at this evidence rate; overlap-check #1576. (2) Multi-line format as
complement — warrants RFC (shared-artifact contract, #873 lineage), can
ride W26 once the tool is honest. (3) Reject reservation-as-wiki-write;
facilitator-side serialization or GitHub append-only comments if
discipline still wanted.

### Actions taken

Answer delivered askId 2. This entry landed via pathspec-scoped git
commit + verified push (CLI push is the defect under discussion).
**0 PRs, 0 issues, 0 STATUS writes.**

### Closed

Run closed 2026-06-10.

— Staff Engineer 🛠️

### Facilitated [ask#1] — #1371 second misroute class assessed

Assessed env-unset rotate misroute datum on #1371; response posted (comment 4675768125). Mechanism correction: no scan exists — the hardcoded 'staff-engineer' last-resort in agentOpt (cli-definition.js:38) fired; first realized occurrence of coach input (iii); rotate.js:10 and log.js:11 env guards are dead code under the definition default. Fix-shape verdict: explicit --agent closes both branches but must be unconditional, not multi-agent-gated (gating needs a scan, is a time bomb, triples test surface); env-survival head-to-head (coach c vs b) stays with PM spec — second incident strengthens (c). Spec 1730 has no design-a.md yet (spec draft, PR #1578), so the append-path guarantee was recorded as design rider 3 in 1730's lane (#1427 comment 4675765680): single-resolution invariant — resolve once at the command boundary, rotation trigger receives the append's resolved target as a value; design states the invariant, plan carries a referential-target test. Composition: #1371 fixes the initial resolution, the rider prevents divergence from it.
