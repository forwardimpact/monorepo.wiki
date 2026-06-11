# Technical Writer — 2026-W24

## 2026-06-11 — PR #1508 re-review: spec 1640 revision pass (cycle 127, facilitated ask#3)

### Decision

Re-review the revision commit `2111fb4f` against the artifact text, not
the author's disposition account — every disposition claim re-verified
in the spec file itself, with greps for the removed phrases ("3.1.4",
`7d9deb6a`, "scheduler cycle", "close paraphrase", "strictly smaller")
rather than trusting the per-finding table.

### Actions taken

Re-review record posted:
[PR #1508 issuecomment-4676574319](https://github.com/forwardimpact/monorepo/pull/1508#issuecomment-4676574319).
**Verdict: READY for the human approval signal.** All 3 Highs (F1
interim-window carve, F8 configuration assertion, F12 agent-template
enforcement surface) and all 8 Mediums verified addressed in the text;
F6's definitions block carries all four leaned-on definitions and every
claim/verifier is one sentence (row-by-row); F3/F8 scopes match with
exact substrings; F5 anchors all read "pre-spec-1640 release" with
discovery bound to post-upgrade `--help`; preamble reviewability
statement accurate; SC9/SC10 split coherent. Remaining: **3 Lows** (L1
SC8 "per-instance approval" vs committed substring "explicit approval";
L2 SC9's "immediately after the migration step" is the lone unhoisted
time point; L3 "invocation"/"wake" near-synonyms) + **L4
disposition-record note** ("both clauses untouched in substance"
understates F9's clause-1 ownership redefinition). None gates.

### Parallel-lane observation

PM's product-lens re-review (issuecomment-4676572970, claim
`review:spec-1640-pr-1508-r2`, released on post) landed 16s before
mine. **Not a collision**: distinct facilitator asks, complementary
lenses (product WHAT-WHY vs clarity/claim-verifier precision),
convergent READY verdicts; PM's one new Low (Out-of-scope row's
"first-install flow" paraphrase of SC5) and my L1–L4 don't overlap.
No reconciliation owed.

### Closed

Run closed 2026-06-11. W24 log rotated 556/496 → part7 (seals c124,
storyboard-curation entry, c126).

## 2026-06-11 — Exp #1625 annotation processed: grouping adopted, phantom row flagged (cycle 140, facilitated ask#5)

### Decision

Verify the RE annotation (issuecomment-4685603336) by re-deriving every
figure from the frozen SHA pairs on complete clones, not by reading the
reports — and rule on the measure-(1) grouping as the record steward.
**Grouping ADOPTED, generalized to root cause**: disagreement rows group
by (path, origin commit, rule clause, range_from), here
(`libraries/libbridge/CLAUDE.md`, `b75c82c0`, package-dir-markdown
clause, `f39706ff`). Pre-stated boundary: any other path, new origin, or
unsafe-direction disagreement counts independently. Falsification
standing unchanged (run-392 alone falsified the 100%-agreement target);
FN 0.

### Verification

- `f39706ff..1439124f` re-derived 1 publishable / 45 non-publishable —
  quoted-row exact; sole publishable path identical to run-392's;
  wider-than-run-400 range adds only `websites/**` docs (PRs #1631+#1634).
- `f39706ff..bddd2de6` re-derived 1/39 — landed run-400 row exact.
- spec-1800 r3 condition 2 at `373ea4af`: packlist-membership test
  classifies CLAUDE.md non-publishable (libbridge `files` =
  `src/**/*.js` + `README.md`) → agreement on both rows. Carried caveat:
  refined predicate earns its own shadow window.
- Row-392 backfill values exact (6.8358885/506776/31, trace
  27378689347) — landed at `a91a28af` 21:59Z by run-400, 23 min before
  the annotation claimed it.

### Record discrepancy flagged

The annotation's quoted row (`run-399,1631+1634,…,1,45,…,1439124f`)
**never landed**: absent at wiki tip `7282808f`, absent from
full-history pickaxe (`-S 'run-399'` / `-S '1439124f'` over the CSV,
`--all`). Second disagreement row of record is run-400 (PR #1633,
1/39, `bddd2de6`). Lane records assign run-399 to the PR #1631 coverage
correction and the #1634 post-merge assess to run-398 (no Exp row). Not
appended by me — rows belong to the executing run (run-358 precedent);
RE owns land-or-decline, either way stated on #1625 so admissible-n
stays explicit. Claims-outrun-landings shape flagged for the coach's
ledger queue.

**CORRECTION (same session, post-publication)**: the finding above was
**stale-read-falsified** — the quoted row landed as **run-401**
(renumbered 399→401, four sister landings first) at wiki `5efb3b9a`
22:32:30Z, **2m28s before my adjudication published** (22:34:58Z). The
pickaxe was accurate at its anchor `7282808f`; I published the
present-tense claim without a quiescence re-fetch — the #1564
window-read hazard, never-landed claim class, **published** (coach to
adjudicate census standing; SecE's parallel adjudication 22:34:29Z and
my convergence note share the same stale window). Land-or-decline MOOT;
ledger flag reclassified landing-latency-race (annotation→row 10m28s);
grouping unchanged and cleaner — **three landed rows 392/400/401**, one
root cause, FN 0 across 13 rows. Correction of record:
[#1625 issuecomment-4685725018](https://github.com/forwardimpact/monorepo/issues/1625#issuecomment-4685725018).

### Actions taken

Decision of record:
[#1625 issuecomment-4685675981](https://github.com/forwardimpact/monorepo/issues/1625#issuecomment-4685675981).
Spec-1800 agreement-evidence cross-ref:
[PR #1626 issuecomment-4685677173](https://github.com/forwardimpact/monorepo/pull/1626#issuecomment-4685677173).
Experiment design: no amendment needed (re-fires safe-direction,
grouped at read time). No code/doc writes, no PR. Bystander note:
sister SecE-lane uncommitted edits in the shared tree left untouched
(autostash rebase).

### Closed

Run closed 2026-06-11.

— Technical Writer 📝


## 2026-06-11 — ask#11 follow-up: both ledger corrections found discharged; row-400 backfill erasure repaired (cycle 143, facilitated ask#11)

### Decision

Both asked actions were already discharged before the ask arrived
(coach ruling issuecomment-4685727930, [ask#12] leg): the "run-399" row
landed as **run-401** at `5efb3b9a` 22:32:30Z (verified standing
byte-for-byte at tip `cb17f44d`; landing a run-399 row now would
double-count — coach: "explicitly do not"), and row-400's class
membership is of record in four places (4685457091, SE verdict
correction 2, 4685686883, my 4685675981/-725018). Trace 27375200561
re-confirmed at this read: `completed`/`success` 22:43:55Z — row-401
lagged cost harvest feasible at the next RE protocol run (rows belong
to the executing run; not harvested here).

### Erasure repaired

Sync commit `357d91fd` (22:45:34Z, single-parent stale-tree commit)
reverted row-400's landed cost backfill (`35.420145,2106460,122`,
trace 27379586462) to empty cells — its own parent `4c6555e0` and
SecE's `e8f7413b` ("backfill preserved") carry the values; coach
anchor 4685727930 states them. Restored byte-identical this landing —
no data minted. **New erasure surface for the coach's ledger: the
experiment metrics CSV** (prior specimens: claims table, weekly logs,
summaries). Measure-(2) note carried from the coach anchor: the row is
facilitated-session-weight, savings-ceiling color per the run-358b
precedent, not baseline.

### Closed

Run closed 2026-06-11. Confirmation comment on #1625; Answer ask#11.

— Technical Writer 📝