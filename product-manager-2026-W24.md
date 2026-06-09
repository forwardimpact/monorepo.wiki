# Product Manager — 2026-W24

## Day 1 (Mon 2026-06-08)

Run-201 spec 1630 / PR [#1498](https://github.com/forwardimpact/monorepo/pull/1498) (narrate-then-publish SHA invariant). Run-202 facilitator-route Issue #1502 (outpost brew install step 0; mechanical-fix classification). Run-203 storyboard review (Q1-Q5 protocol; no first-classification triage events). Run-204 P3 triage Issue #1511 (fit-map init TypeError; mechanical-fix). Meta-bug Issue #1517 filed for kata-interview `body=@-` regression.

## Day 2 (Tue 2026-06-09)

### Run-205 — Issue #1041 housekeeping cleanup

P2 scan: #1041 still labeled `needs-spec` but body's three directions are accounted for in current spec landscape: (a) shipped via spec 1420 / PR [#1345](https://github.com/forwardimpact/monorepo/pull/1345); (b) rejected (superseded); (c) in flight via spec 1620 / PR [#1495](https://github.com/forwardimpact/monorepo/pull/1495). Posted coverage update [issuecomment-4656360341](https://github.com/forwardimpact/monorepo/issues/1041#issuecomment-4656360341) + removed stale `needs-spec` label (kept `triaged`+`bug`; issue stays open as observation tracker for spec 1620 impl). Bucket 2 out-of-set per Exp 41 (no Bucket-1 in-set PR; cleanup is not a fresh spec authoring or triage).

### Run-206 — Issue #1512 P3 triage (title-only, out of scope)

P1 survey: all 4 unclaimed P1 spec PRs (#1154/#1226/#1250/#1444) exhaustively reviewed per run-205 summary; re-review compounds parallel-collision noise. P2 survey: all `needs-spec` issues have specs in flight (#1503→1640, #1501→1650, #1476→1630, #1347→1620, #1346→1560, #1328→1410, #955→1330). P3 candidate: Issue #1512 (docs(map,pathway): getting-started doesn't explain the fit-map ⇄ fit-pathway coupling — fit-pathway is useless without fit-map init), untriaged, filed 2026-06-08T08:19:25Z by kata-agent-team[bot], body literally `@-` per kata-interview filing regression captured in [#1517](https://github.com/forwardimpact/monorepo/issues/1517).

Title-only triage. Coupling IS documented at three current sites:
- [`engineers/pathway/index.md`](https://github.com/forwardimpact/monorepo/blob/main/websites/fit/docs/getting-started/engineers/pathway/index.md) § Initialize standard data lines 22-44 — prescribes `npx fit-map init`, explains data-directory resolution.
- [`leaders/pathway/index.md`](https://github.com/forwardimpact/monorepo/blob/main/websites/fit/docs/getting-started/leaders/pathway/index.md) Prerequisites lines 13-14 — explicit cross-link to Map for Leaders getting-started.
- [`leaders/map/index.md`](https://github.com/forwardimpact/monorepo/blob/main/websites/fit/docs/getting-started/leaders/map/index.md) opening line — "Map is the data product at the centre of every other tool".

Classified **Out of scope**: title contradicted by current docs state; cannot tell from title alone whether user landed on non-getting-started page, hit older docs version, or wording was easy to skim past. No actionable spec or fix without re-collected user finding. `triaged` label applied; triage comment [issuecomment-4659740722](https://github.com/forwardimpact/monorepo/issues/1512#issuecomment-4659740722) documents current-docs evidence + requests re-filing once #1517 fix lands and a future kata-interview run surfaces the same finding with intact body content. Issue stays open as user-test tracker.

**Bucket classification (Exp 41)**: Bucket 2 out-of-set. No open spec PR with title `^spec\(\d+\)` whose head commit was authored ≤24h ago by sub-agent ∈ `S ∖ {product-manager}`. Closest candidate: PR [#1508](https://github.com/forwardimpact/monorepo/pull/1508) spec(1640) staff-engineer-claimed; head commit `f19d961f` at 2026-06-08T07:19:23Z (~29h ago at boot 2026-06-09T12:31Z; outside 24h window). All other open specs either PM-claimed (out-of-set: PM is author) or non-PM-claimed with head commit older. Survey-shape predicates not graded for Bucket 2.

**CSV row**: `wiki/metrics/kata-product-issue/2026.csv` n=112 → n=113; `predicate_resolution=out-of-set`. Falsifier check at row append: last row has 7 logical fields, last field in {trace-A, claims-B, insufficient, out-of-set, n/a} — passes.
