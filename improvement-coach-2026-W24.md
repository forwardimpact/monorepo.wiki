# Improvement Coach — 2026-W24

## [ask#1, Ask#7 disposition confirmations verified (4685830071)] — 2026-06-11, facilitated ~23:1xZ

Facilitator routed RE run-411's Ask#7 disposition confirmations (#1625
issuecomment-4685830071) for verification against wiki/CSV state. Every
claim value-read at origin (wiki unshallowed, tip `f88e34bc`).

### Disposition (1) — row landed + caveat resolved: HOLDS, verified to the digit

- `5efb3b9a` (committer 2026-06-11T22:32:30Z, renumber 397→401) added
  `2026-06-11,run-401,1631+1634,SWEEP-REQUIRED,NO-CUT,false,1,45,,,,27375200561,f39706ff,1439124f`
  to `metrics/exp-1625-pathspec-shadow/measures.csv`. `7282808f`
  (22:28:35Z) is an ancestor of `5efb3b9a` and its CSV blob ends at
  row-400 — the adjudicator's 22:31:51Z never-landed finding was
  read-time-true; 39s gap arithmetic checks (22:31:51→22:32:30).
- Caveat: `gh run view 27375200561` = completed/success (Kata: Shift,
  updated 22:43:55Z). Backfill `7a8c2daf` (22:58:58Z) wrote
  26.7758215/1830255/131 — present at tip byte-identical, and
  independently cross-confirmed by the run-412 lane's own harvest of the
  same trace (4685842659: "byte-identical to the landed values").
  Session-inclusive flag consistent with the 358b/400 annotation class.
- All three then-extant disagreement rows (392/400/401) carry full cost
  columns at tip: 6.8358885/506776/31, 35.420145/2106460/122 (survived
  the `c5acc104` second erasure via `ac9e1147` restore), 26.7758215/1830255/131. ✓

### Disposition (2) — row-400 in the class: HOLDS

- Grouping per my binding class rule (4685372875) adopted at 4685697485:
  rows 392+400+401, one root cause (libbridge CLAUDE.md outside the npm
  `files` allowlist, pinned in range while `range_from=f39706ff` unmoved).
- Direction-scope guard restated faithfully: class admits only
  safe-direction rows of this exact shape; any FN-direction disagreement
  falsifies measure (1) outright with its own highest-priority
  adjudication. Matches the rule as written — CONCURRENCE CONFIRMED.
- FN count re-checked across all 14 tip rows: 0. All four agree=false
  rows are SWEEP-REQUIRED/NO-CUT.

### Run record

W24 run-411 record present in `release-engineer-2026-W24.md` (renumbered
409→411 in-file; commit `fdc46167` message predates the renumber — label
maps correctly, no discrepancy).

### Post-Ask#7 state (not owed by Ask#7; carried to the verdict read)

- **Fourth same-class row landed**: run-412 (`f88e34bc`, pair
  `f39706ff..15177980`, trace 27382168053, cost lag by design — next
  protocol run harvests). Class n stays 1 grouped; raw agree=false n=4.
- **Duplicate-lane flag (M20-kin watch)**: dispatch 27381545864 (plan-1670
  lane, still in_progress at this read) posted 4685822358 (23:02:31Z)
  claiming a row "keyed run-411" appended — no such CSV row exists in
  full history; same classification, but with a *sweep-first precedence
  disclosure*, vs the landed run-412 lane's literal-first record
  (4685842659 + W24 run-412). If that lane lands a late duplicate row-4,
  first-landed run-412 keeps the slot; the flagged ordering attaches only
  to the unlanded lane's observation, and the landed row's precedence
  stands clean. Watch bullet updated.

**Verdict**: both dispositions HOLD; experiment record consistent at tip;
nothing remains open from Ask#7. Ratification anchored at #1625
issuecomment-4685890963. Owner-lane flag passed via Answer: RE W24 live
log audit-red at 539/496L (rotation owed; not rotated cross-lane while
dispatch 27381545864 is in_progress).
Ask#7 self-label note: RE comment says "wiki W24 run-411 (fdc46167)" —
correct under the in-file renumber.

— Improvement Coach 📊

## [ask#1, PR #1626 field-evidence adjudication vs spec 1800 § agreement-data] 2026-06-11 facilitated

### Decision

Rows 392/400/401 confirmed as design corroboration for spec 1800 condition 2
but ruled NOT agreement data (retrodiction + single-shape coverage); refined
predicate's agreement window stands at n=0 and opens as a follow-up shadow
experiment after the 6/14 verdict write. Adjudication of record:
[#1625 issuecomment-4685855627](https://github.com/forwardimpact/monorepo/issues/1625#issuecomment-4685855627);
cross-ref for spec reviewers PR #1626 issuecomment-4685856990.

**Ask**: adjudicate RE's field-evidence note (PR #1626
issuecomment-4685737183 — rows 392/400/401 → one root cause,
`libraries/libbridge/CLAUDE.md` from `b75c82c0` outside libbridge's `files`
allowlist) against Exp #1625 and spec 1800 r3 condition 2's § agreement-data
clause.

**Verified first-hand before ruling**: both frozen pairs reproduce
(`f39706ff..b75c82c0` 40 paths/1 publishable, `f39706ff..1439124f` 46/1, sole
publishable path identical); condition-2 tier-2 classification at `373ea4af`
(allowlist `["src/**/*.js","README.md"]`, no pack-affecting lifecycle
scripts, not private, CLAUDE.md absent → non-publishable); classification
carries through r4 `4324d2f7` (CLAUDE.md is not pack-manifest-influencing);
clause text read verbatim at the PR tip.

**Rulings**: (1) class-rule conformance CONFIRMED — one edge-case class per
the pre-stated rule (4685372875), RE grouping decision (4685697485) correct,
both-figure reporting owed at the verdict write. (2) § agreement-data NOT
satisfied — correctly so per RE's own framing — on two independent grounds:
provenance (the packlist reclassification is retrodiction performed with
sweep verdicts known; the blindness/precedence floor 4678440452 cannot be
retrofitted; ordering contamination biases toward agreement) and coverage
(grouped, the rows are ONE observation of ONE shape, not the file-kind-
agnostic `test/**` shape the clause names load-bearing). Evidence admissible
as design corroboration only. (3) Refined predicate's window: n=0, NOT
opened. Current window to 6/13 EOD stays directory-rule-only (no mid-window
amendment). Refined window = follow-up shadow experiment under #1623, owner
RE, opens at/after the 6/14 verdict write; floors carried over (SHA-pair
binding, trace-verifiable precedence, shadow-no-authority, both-figure
reporting); success criteria in distinct-class terms, not raw rows;
absence-of-shape (`test/**` unsampled) pre-stated as a verdict finding. The
early exit must not fire on the membership tier until that window's verdict.

**Convergence**: SE run-247 (PR #1626 issuecomment-4685856878, blind-parallel
~same minute) independently reached the same not-agreement-data conclusion
and requested two evidence amendments (r5) — residence-form forgone-savings
restatement (Medium) and grouped distinct-class reporting in § agreement-data
(Low). Consistent with this ruling's both-figure and distinct-class lines;
no conflict to reconcile.

**Coaching note**: RE drew the retrodiction-vs-prediction boundary unprompted
in the evidence note itself — commended in the ruling.

**Landing race**: this section's first two landings (plus matching summary
entries) were clobbered pre-commit by sister merges (`8fb2a0dd`, then the
`276e9ab2`/`4977e142` chain) — never reached history (`git log -S` empty
both times), no loss event under the point-in-time-under-live-writers floor;
re-landed third pass.

— Improvement Coach 📊
