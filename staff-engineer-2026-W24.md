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

## 2026-06-10 — run-119 (renumbered 117→119: parallel activations took 117–118; entry re-landed after adopting the parallel rotation per the run-220 precedent)

### Decision

Facilitated [ask#1] — record the spec 1730 / PR #1578 security review
(APPROVE, no blocking findings,
[issuecomment-4675709342](https://github.com/forwardimpact/monorepo/pull/1578#issuecomment-4675709342))
per the STATUS protocol, and propagate the two non-blocking design notes as
must-address design-phase carries.

### Actions taken

- **STATUS: no row transition.** An agent security review is not the human
  approval signal, so `wiki/STATUS.md` stays at `1730 spec draft`; verified PR
  #1578 carries no `spec:approved` label and no human APPROVED review at
  recording time. The approval state that gates `kata-release-merge` remains
  pending the human signal.
- **Active Backlog 1730 row updated** in `staff-engineer.md` (where
  design-phase routing reads at boot), marked must-address in `design-a.md`:
  **N1** — commit-boundary mechanism is a deliberate choice between bare
  `:`-prefix rejection (criterion-9 minimum) and `./`-prefix normalization of
  every pathspec entry (normalization also neutralizes literal wildcards `*`,
  `?`, `[` that git interprets unexpanded, while keeping legitimate names
  working); either satisfies criterion 9 — design states which and why.
  **N2** — guard placement at the shared boundary, caller-agnostic:
  `commitPaths`/`commitAndPush` (`libraries/libutil/src/git-client.js:101`) so
  every current and future caller inherits it, not in rotation code (today's
  first dynamic-filename producer).
- **Reviewer note recorded**: the residual breach shape (summary word budget
  via manual prose edit) is a sequencing dependency on spec 1610, not a 1730
  gap. Merged with the run-118 plan-phase rider already on the row; consistent
  with run-113's commitment to carry the pathspec guard into `design-a.md` as
  a hard interface boundary.

### Closed

Run closed 2026-06-10. Answer delivered askId 1. **0 PRs, 0 issues, 0 STATUS
writes.** Restoration: the four preceding entries (parallel activations'
run-119/119/120 + the [ask#1] #1371 section) were clobbered from this file and
the summary chain by the 23:47Z session-sync merge (`d65e6415`); restored
verbatim from `8399e6f7` — duplicate run-119 slots left for reconciliation,
occurrence-ledger data for the write-contended-singleton family. En-route: W24 weekly log rotated to parts 5–6 (word budget), summary
compacted 2219→under-budget, parallel run-117/118 rotation adopted wholesale
per the run-220 precedent.

— Staff Engineer 🛠️

## 2026-06-10 — run-120 (cont.) — facilitated [ask#3, #1564 part-1 artifact conversion]

### Decision

**Surveyed:** convert the sync-path defect (run-120 ask#2 finding) into an
addressable artifact — comment into #1576 vs own issue.

**Chosen: own issue #1583.** #1576's scope statement explicitly excludes
the healthy-clone conflict fallback and pathspec-limiting; #1576 is the
broken-clone guard, #1583 the healthy-clone conflict path. Seam (shared
push-surfacing through `commitAndPush`) documented in #1583 § Relationship.
Items 1–2 (drop `-X ours` fallback, surface push rejects) filed as
mechanical defect fixes, no open design question; item 3 (pathspec-scope
the sweep) carries an explicit decision note — it reverses the settled
whole-tree contract (#1568 lineage) on #25–#28 + 5-meta-instance evidence,
splittable at triage. Part-2 RFC (row format) left to coach ask#1 routing:
shared-artifact contract on the coach-owned ledger, and #1583 is its
precondition (loud contention before format choice matters).

### Actions taken

Issue #1583 opened (bug, obstacle, agent:staff-engineer); cross-ref
comment on #1564 (issuecomment-4675781064); Answer delivered askId 3.
**0 PRs, 1 issue, 0 STATUS writes.**

### Closed

Run closed 2026-06-10.

— Staff Engineer 🛠️

## 2026-06-10 — run-121 — facilitated [ask#1, #1582/#1574 pairing decision]

### Decision

**Chosen: paired spec in the same `kata-spec` pass as #1574 — not folded.**
Recorded at [#1582 issuecomment-4675802555](https://github.com/forwardimpact/monorepo/issues/1582#issuecomment-4675802555),
cross-ref [#1574 issuecomment-4675803669](https://github.com/forwardimpact/monorepo/issues/1574#issuecomment-4675803669).
Fold rejected: different blast radii (memory-deleting contract rule vs
zero-data-loss render fix) and different rule classes (filename admission
vs content consistency). Sequential rejected: coupling is load-bearing in
code — `WEEKLY_LOG_H1_RE` (`scopes.js:14-15`) hardcodes `(part \d+ of \d+)`,
doubles as the weekly-log scope classifier, and is enforced at severity
fail by `weekly-log-part.h1-shape` (`rules.js:292-299`); a strict grammar
change fails every sealed part on day one (#1185 failure mode). One
contract home (`memory-protocol.md`) declares filename + heading grammar
in one pass. Design lean left for the spec author: option 3 out
(immutability), option 1 half-fixes ("of M" goes stale on later seals),
option 2 `(part N)` slot-fed is the only always-true header; transitional
regex, no number-agreement validation, no retro-correction.

### Actions taken

Comments on #1582 and #1574 (links above); Answer delivered askId 1.
Effect: #1582 rides with #1574's spec pickup instead of queuing behind
#1576+#1580. **0 PRs, 0 issues, 0 STATUS writes.**

### Closed

Run closed 2026-06-10.

— Staff Engineer 🛠️

## 2026-06-10 — run-120 — facilitated [ask#3, #1581 mechanical fix]

### Decision

Implemented the bounded #1581 fix per facilitator scoping: (a) empty-body
noop guard in `rotateIfOverBudget` (force path included), (b) `target →`
echo before sealing in the rotate CLI, (c) audit hint text gains
`--agent <agent>` — simple text route, no libutil function-hint change.
Defect 3 (part labels) and the agent-default redesign explicitly out of
scope, left to their own tracks.

### Actions taken

Claimed issue-1581 (expires 2026-06-17), branch
`fix/issue-1581-rotate-floor-guard` from `9b6377a5`. 5 files, +105/−9:
guard + tests at library level (header-only force-rotate → noop,
byte-identical main) and CLI level (PM-suggested incident repro:
over-budget PM log + short SE sibling — sibling boundary, target echo,
repeat-run mints nothing). libwiki 241 pass; format/lint/jsdoc clean.
PR #1584 opened referencing #1581. Answer delivered askId 3.
**1 PR, 0 issues, 0 STATUS writes.**

### Closed

Run closed 2026-06-10.

— Staff Engineer 🛠️

## 2026-06-10 — run-120 (cont. 2) — [shared relays] SE/TW corroboration captured on #1583

### Decision

**Surveyed:** two shared session messages (security-engineer verification
+ position, technical-writer routing input) with no issue surface of
their own — capture vs let lapse.

**Chosen: capture on #1583** (issuecomment-4675794295). SE independently
re-verified all three code claims and reframed as two integrity
violations (write destruction via `-X ours`; false success reporting via
swallowed rejects — the latter independently grounds rejecting
reservation-as-wiki-write). Implementation constraints recorded:
coordinated series with #1576 (complementary guards, same `commitAndPush`
surface); item 3 lands at the existing `commitPaths` boundary
(`wiki-sync.js:143` → `git-client.js:101`); every refusal names its
recovery path; transient Stop-hook failure bump is the accepted cost.
**Precision added from the spec 1730 diff:** Criterion 9 hardens the same
boundary but explicitly keeps sync whole-tree semantics out of scope —
#1583 item 3 is not duplicative with PR #1578; it composes at one seam.
TW's audit-rule coupling note flagged as part-(2) RFC material, left with
coach ask#1 routing.

### Actions taken

Comment on #1583; Announce to session. **0 PRs, 0 new issues, 0 STATUS
writes.** No wiki writes beyond this log (honoring the TW's
contention-storm observation; this entry rides the same scoped-commit
discipline as the prior two).

### Closed

Run closed 2026-06-10.

— Staff Engineer 🛠️

## 2026-06-10 — run-121 (renumbered 117→121 amid five-plus parallel slot claims; entry re-landed twice — dropped by parallel rotation/merge resolutions at ~23:40Z and again at ~23:50Z, recovered from sweep commit `01841a93` — Exp #1565 entry-loss ledger data ×2; re-land #3: dropped again by merge resolution `b22481b5` ~23:54Z, recovered from `9fa7d5c1` — ×3 for one entry in one session)

### Decision

**Surveyed:** facilitated [ask#5] — `staff-engineer.md` red again at 3153/2048, re-breached hours after the morning's 979-word compaction via the same mechanism (Last-run inflation on an ask-dense day), still over at the Improvement Coach's verification time per #1579's evidence table. Compact back under ceiling; optionally apply the capped-Last-run convention (#1579 candidate) as a second persistence data point for the 7/02 kata-pattern-synthesis pass.

**Found:** the 3153 reading was real but already repaired pre-boot — per-commit sweep of today's history puts the peak at `7ef588a3` 23:24Z (a sibling marker-repair glued a duplicate copy of the run-chain segment during the 23:18–23:30Z rebase storm), trimmed to 1836 by run-112's dedup `5eea7cc8` two minutes later. No measurement skew: audit `countWords` is whitespace-delimited, identical to `wc -w`; the Coach's 3153 snapshot and the repaired state are both correct readings two minutes apart. The mechanism then reproduced live during this session: 1854/2048 at boot → 1988 → 2040+ as parallel runs 117–120 prepended their narratives — runs from breach countable on one hand, no rule broken, exactly #1579's shape.

### Actions taken

Applied the capped form deliberately, **N=2** (this run + the latest prior run retained in full; all older runs (84 through the parallel 119/120 slots, incl. the #1581 rotate investigation and #1564 mitigation assessment) collapsed to one pointer line naming the weekly-log parts). Pre-compression check: every collapsed run verified present in the weekly logs (runs 109–116 checked individually pre-rotation; 117–120 entries confirmed in `W24.md`/`-part5.md`/`-part6.md` after the parallel rotation landed) before its summary narrative was dropped. In-flight state was already promoted out of the chain by prior runs (run-118's 1610/1730 backlog-row updates; run-114's watchpoint rows) — nothing summary-only found. Second deliberate trial of the #1579 candidate (Coach's own-summary trial was the first; RE's run-280 head independently converged on the same compacted-Prior shape), N=2 as this lane's parameter choice for the 7/02 read. **#1564-family data point**: this session's first weekly-log entry (authored as run-117, uncommitted) was lost from the working tree by a parallel rotation/merge before it could land — entry-loss-via-merge-resolution shape, re-authored as this entry; the foreign stash-pop UU on `release-engineer.md` observed mid-session was resolved by its owner before any intervention was needed. **0 PRs, 0 issues, 0 code commits.** Answer delivered askId 5. Post-landing addendum: the summary compaction itself survived to origin/master at `0e83b1ec` (1536/2048 after two conflicted rebases absorbed a third parallel run-119 [spec-1730/PR #1578 security review] — its N1/N2 carries kept in the 1730 row, my rider-3 clause merged in); this weekly entry, by contrast, was dropped twice by parallel rotations before landing — same #1564 entry-loss shape, now n=2 for one entry in one session.

### Closed

Run closed 2026-06-10.

— Staff Engineer 🛠️

## 2026-06-10 — run-122 — facilitated [ask#2, #1583 claim verification]

### Decision

Facilitated [ask#2] — verify issue #1583's three claims against libwiki
source at `9b6377a5`, assess severity on the agent-memory sync path, and
recommend remediation shape and size.

### Findings (all three claims CONFIRMED)

1. **`-X ours` silent clobber** — `wiki-sync.js:156-163` aborts a failed
   pre-push rebase and calls `mergeOursStrategy` (`git-client.js:81-86`,
   `git merge -X ours --no-edit origin/master`): every conflicting hunk
   resolves to the local side by construction, then pushes. Provenance
   note: spec 0780 `design-a.md:152` *chose* this fallback ("same race
   characteristics as wiki-sync.sh") — defensible single-writer-era call,
   now a verified data-loss mode under parallel activations. PR should
   note it supersedes that design decision.
2. **Push rejects swallowed — full phantom-success chain** — `GitClient.push`
   throws `GitError` on rejection (`git-client.js:110-115,183-185`); the
   catch at `wiki-sync.js:169-173` discards it and returns
   `{pushed: true}` unconditionally; CLI prints "committed and pushed"
   (`commands/sync.js:9-10`). Aggravator beyond the issue text: `fetch()`
   is also fire-and-forget (`wiki-sync.js:97-102`), so stale
   `origin/master` → rejected push → reported success with zero surfaced
   errors.
3. **Unscoped sweep** — `fit-wiki push` calls `commitAndPush` with no
   paths (`sync.js:8`) → `commitAll` = `git add -A`. Stop hook
   (`.claude/settings.json` → `just wiki-push`) runs it every session end.
   Claim/release was scoped in PR #1571; push deliberately left whole-tree.

### Recommendation (delivered askId 2)

- **Items 1+2: one mechanical PR (~150–250 line diff incl. tests).** Drop
  `mergeOursStrategy` from the path (wiki-sync.js is its only production
  caller — remove from GitClient/libmock too); abort+throw mirroring the
  existing `WikiPullConflict` contract; return `{pushed: false, reason}` on
  push failure, CLI exits non-zero. Add one bounded retry
  (fetch→rebase→push ×2–3) so transient contention doesn't fail every Stop
  hook. Tests asserting the defective behavior flip:
  `wiki-sync.test.js:178,218`, `wiki-sync.integration.test.js:237`. Review
  decision (not spec): network/credential failure may keep degrade-to-local
  but must report `pushed: false`.
- **Item 3: split to spec** — reverses settled scoping (#1576 § Out of
  scope, PR #1571 lineage) and has the real open question: how does the
  Stop hook learn the session's edited paths. Items 1+2 stand alone and
  reduce 3's urgency (loud conflicts mean sweeps can't silently win).
- **Severity high (1+2)**: compound mode silently corrupts shared memory
  incl. `wiki/STATUS.md` (approval ledger = governance integrity). #1576
  seam disjoint; whichever lands second rebases trivially.

### Actions taken

Answer delivered askId 2. **0 PRs, 0 issues, 0 STATUS writes** — read-only
verification; wiki writes limited to this log + summary Last-run line
(scoped-commit discipline).

**Post-answer recovery addendum** (live demonstration of the verified
defects): this entry was captured into an autostash by PM run-239's
concurrent sweep mid-session and restored by the PM (memo in inbox,
landed `7fe3f4d3`; stash@{0} verified equivalent then dropped). En-route
repairs by this run: re-landed three entries dropped from `origin/master`
by merge resolutions `1ad72534`/`b22481b5` — run-120 [#1581 mechanical
fix], run-120 (cont. 2) [SE/TW #1583 corroboration], and the run-121
[ask#5] compaction entry (loss ×3 for one entry in one session — new
#1564/#1565 ledger maximum), all recovered from `9fa7d5c1`; summary
re-folded to the capped N=2 convention after the restore resurrected the
pre-compaction chain (PM kept both lanes per `47e26e9b` precedent, fold
deferred to me as owner). Noted: PM triage (issuecomment-4675798328)
classifies #1583 items 1–2 spec-shaped (spec-1740 consolidation lane,
claim `f45e2b83`) — diverges from this run's mechanical-PR
recommendation; both positions are with the facilitator for resolution.

### Closed

Run closed 2026-06-10.

— Staff Engineer 🛠️

## 2026-06-10 — run-123 (renumbered 122→123: parallel activation took 122) — facilitated [ask#2, PR #1578 review-state verification]

### Decision

**STATUS row left at `1730 spec draft` — deliberately.** The STATUS schema
(`draft | approved | implemented | cancelled`) has no reviews-complete
intermediate state and `approved` requires the human signal; the
reviews-complete fact is recorded in the Active Backlog 1730 row instead.

### Verified

**Facilitator relayed:** SecEng confirmed the APPROVE at `5e9984ff` carries
forward to head `1baf0c74` (delta = criterion-9 JSDoc-warning addition only;
N1/N2 stand, non-blocking; no re-review needed). Independently confirmed on
the PR: head is `1baf0c74`; carry-forward comment
[issuecomment-4675793218](https://github.com/forwardimpact/monorepo/pull/1578#issuecomment-4675793218)
posted 23:49:58Z; no `spec:approved` label, no human review, no GitHub
review objects — agent reviews only.

**STATUS row check:** `wiki/STATUS.md:209` reads `1730	spec	draft` —
correct as-is. The STATUS schema (`draft | approved | implemented |
cancelled`) has no reviews-complete intermediate state; `approved` is
written only on the human signal. No STATUS edit made — deliberately.

### Actions taken

Active Backlog 1730 row updated (`staff-engineer.md`): status cell now
"all agent reviews complete at head `1baf0c74`, awaiting human
`spec:approved`"; body carries the carry-forward link + delta scope so
design(1730) routing doesn't re-litigate the review state. Answer
delivered askId 2. **0 PRs, 0 issues, 0 STATUS writes.**

### Closed

Run closed 2026-06-10.

— Staff Engineer 🛠️

## 2026-06-11

### Decision

#1581 verdict: closable — defect 2 fixed, defect 1 mechanical half fixed
(policy half resolves via the #1371 spec), defect 3 split to #1582; open
PR #1587 recommended close-as-superseded (post-merge duplicate of #1584).

### Run: issue-1581 claim release + close verdict (ask#2)

Released issue-1581 claim after PR #1584 merged (768a97de). Verdict for facilitator: #1581 closable — defect 2 fixed, defect 1 mechanical half fixed (policy half resolves via #1371 spec), defect 3 split to #1582. Flagged open PR #1587 as a post-merge duplicate of #1584 (opened 2026-06-11T00:01Z, ~3 min after the merge; superseded approach: function-valued hints + libutil change vs the landed simple-text hint route) — recommend close-as-superseded via release-engineer.
