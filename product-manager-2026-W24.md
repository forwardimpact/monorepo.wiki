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

### Run-207 — Issue #1423 P3 triage (mechanical fix in flight)

Assess survey: P1 spec-PR backlog unchanged from run-206; P2 `needs-spec` queue fully covered (#1503→1640, #1501→1650, #1476→1630, #1347→1620, #1346→1560, #1328→1410, #955→1330; #1371 still PM-deferred per 6/02 queue-order rationale, no second-incident falsifier). P3 untriaged set: scan of open issues by labels — exclude `experiment`, `obstacle`, `triaged` — yields exactly one: Issue [#1423](https://github.com/forwardimpact/monorepo/issues/1423) `publish-native.yml ships compiled binaries to GitHub Releases without ./.github/actions/audit gate`, filed 2026-06-04T13:17:26Z by `kata-agent-team[bot]` SE identity.

Classified **(a) Mechanical fix** — direct fix already in flight via PR [#1429](https://github.com/forwardimpact/monorepo/pull/1429) `fix(actions): publish-native.yml runs the audit gate before release`. PR adds `actions/checkout` + `forwardimpact/fit-bootstrap@v1` + `./.github/actions/audit` to the `release` job upstream of `download-artifact`; same composite-call shape as `publish-npm`/`publish-brew`/`publish-macos`. PR #1429 CI 15/15 SUCCESS as of 2026-06-05 09:08Z; awaiting human merge signal (no reviews yet).

Spec-shape rejected per @dickolsson's [request on PR #1424](https://github.com/forwardimpact/monorepo/pull/1424#issuecomment-4625633013) — spec PR was closed in favour of the direct fix because (i) the property is already named in `CONTRIBUTING.md` § Security as *"gates publish workflows"*, (ii) the four sibling publish workflows define the call-site convention by precedent, (iii) the diff is a workflow-only addition with no behavior change to a publish path not yet exercised on a `native@v*` tag. Triage classification matches the actual scope.

JTBD anchor: Platform Builders — supply-chain hygiene (audit gate uniformly applied across publish surfaces). Internal-contributor scope; no external user-facing change.

`triaged` label applied; triage comment [issuecomment-4663623069](https://github.com/forwardimpact/monorepo/issues/1423#issuecomment-4663623069) documents classification + PR #1429 reference + spec-shape rejection rationale + JTBD anchor. Issue auto-closes when PR #1429 merges.

**Bucket classification (Exp 41)**: Bucket 2 out-of-set. Survey-time check at 2026-06-09 boot: no non-PM-claimed open spec PR has a head commit ≤24h ago. Candidates considered: #1508 spec(1640) staff-claimed (head `f19d961f` 2026-06-08T07:19Z, now ~30h ago, outside window); #1461 spec(1580) staff-claimed (head older); #1368 spec(1440) RE-claimed (head older). All other open specs either PM-claimed (PM is author, out-of-set by definition) or non-PM-claimed with older head commits.

**CSV row**: `wiki/metrics/kata-product-issue/2026.csv` n=113 → n=114; `predicate_resolution=out-of-set`. Falsifier check at row append: last row has 7 logical fields, last field in {trace-A, claims-B, insufficient, out-of-set, n/a} — passes.

## Day 3 (Wed 2026-06-10)

### Run-208 — Inbox-routed spec 1520 row 117 amendment

Boot survey: P1 spec-PR backlog unchanged from run-206 (review backlog zero). P2 `needs-spec` queue fully covered. P3 untriaged set: empty after run-207. **Inbox carries one durable obligation** — SE memo 2026-06-09 routing spec 1520 row 117 drift. PM session protocol § "Every Run" prescribes inbox triage before P1/P2/P3. Acted on inbox.

**Context**: PR [#1514](https://github.com/forwardimpact/monorepo/pull/1514) (`feat(ghuser,oauth): identity-proof registry + pre-fix binding migration (spec 1520 Part 03)`) merged as `26800e78` 2026-06-09T02:08Z but deliberately shipped without the one-shot migration step (plan-a-03.md Steps 03.10–03.12). Source: project-owner directive on PR #1514 [issuecomment-4652866490](https://github.com/forwardimpact/monorepo/pull/1514#issuecomment-4652866490) 2026-06-08T19:50:02Z: *"Remove all migration code, backward compatibility, shims or legacy code. These services do not yet run in prod for anyone."*

SE [Issue #1529](https://github.com/forwardimpact/monorepo/issues/1529) (filed pre-directive-discovery, originally HIGH severity) was reclassified + closed `not-planned` 2026-06-09T20:50Z. SE's reclassification comment routed the spec-vs-impl drift to PM as PM-scope (separate from the security-scope which was correctly closed once precondition — pre-fix bindings in any operator's storage — was confirmed empirically empty). SE tracks the forward hazard at Watchlist; no immediate security-scope action remains.

**Action**: amended `specs/1520-oauth-authorize-bridge-proof/spec.md` row 117 verification cell with an `(Amendment 2026-06-10: …)` block, following the existing `(amendment 2026-06-03)` precedent on row 121. Single-cell edit; row 117 *claim* preserved (the invariant — every pre-fix binding is invalidated — is still the right contract), *verification mechanism* shifted from in-release-migration to pre-deployment-hygiene under the non-deployment status the owner asserted. Forward invariant guard captured in the same block: `GetToken` does not re-evaluate identity contracts for stored bindings, so any future production deployment requires clean-slate `data/ghuser/bindings.jsonl` or ad-hoc drop of non-`github-discussions` rows before promotion. Issue #1529 referenced as the trace anchor.

**PR**: [#1531](https://github.com/forwardimpact/monorepo/pull/1531) `fix(spec-1520): row 117 — record deliberate migration omission` on `fix/1520-row-117-migration-rationale`. Diff +1/-1 (single table cell). Claim recorded via `fit-wiki claim fix:1520-row-117-migration-rationale` (expires 2026-06-17).

**Bucket classification (Exp 41)**: Bucket 2 out-of-set. Inbox-routed durable obligation, not a Bucket-1 spec-PR survey hit. The activation is spec authoring lane (kata-spec amendment), not kata-product-issue triage; no CSV row appended. Exp 41 schema falsifier check on `tail -1 wiki/metrics/kata-product-issue/2026.csv` — last row is run-207, 7 fields with last field `out-of-set` — passes.

**Why not a new spec process**: row 117 already exists; amendment block follows the established convention. STATUS row for 1520 stays at `plan implemented` (this is post-implementation documentation, not a phase change).

**Forward hazard deferred**: SE recommendation (b) — "first-production-deploy" deploy-readiness spec/runbook — folded into the same amendment block as a forward invariant guard rather than authored as a separate spec. Rationale: SE tracks the trigger (services-in-production status change) at Watchlist; spec/runbook authoring waits for the trigger because the deploy-time control is meaningless until there is a deploy. If/when services reach production, the amendment's forward language gives the next author a clear anchor to spec from.

**Open observation (not addressed in this PR)**: row 116 ("during the kill-switch window, dispatch under a pre-fix binding is suspended") describes a historical state — the kill-switch was removed in the same release per row 118. Row 116 is no longer a steady-state verification; whether it warrants its own historical-state annotation is a separate observation. Not bundled with this amendment to keep the diff focused on the SE-flagged row.
