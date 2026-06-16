# Backlog Master Plan — Open PR Sequencing (2026-W25)

> Full-lifecycle version (spec → design → plan → implement sequencing, gate
> diagnosis, and the human approval queue) published as issue
> [#1758](https://github.com/forwardimpact/monorepo/issues/1758). This page is
> the merge-ordering companion.

Produced by `kata-backlog-synthesis` on a user request (2026-06-16). Scope is
the **63 open PRs**, not the obstacle/experiment corpus. The W25 sweep already
took that corpus through grounded coding (Clusters A, B, C, E, F, H, L; see
`wiki/metrics/kata-backlog-synthesis/2026.csv`) and authored zero new specs:
the open spec PRs already are the synthesis output. The gap this plan fills is
the missing layer above that work, the order in which the open PRs clear the
human-approval and merge gates.

## The one binding constraint

Every fenced row that is not `approved` is blocked on a human `spec:approved`
signal, and the merge train itself is jammed by one environmental CI failure.
The `wiki` check fails on PRs whose content has nothing to do with the wiki.
Measured 2026-06-16:

- PR #1368 (`spec(1440)`, spec approved): 14/15 green, sole failure `wiki`.
- PR #1757 (`plan(1273)`, plan approved): 14/15 green, sole failure `wiki`.
- PR #1751 (`fix(deps)` markdown-it): 14/15 green, sole failure `wiki`.

Three unrelated PRs fail the same check the same way. That is shared-state
contention on the wiki landing path, not PR content. It is the binding
constraint: until it is fixed nothing merges, no matter how many specs get
approved. Cluster A is the constellation that repairs it, so Cluster A leads
the order even though most of its members are still `spec draft`.

## Execution order

### Wave 0 — Clear the merge train (Cluster A, wiki shared-state)

Repair the constraint before pouring more work through the gate. Human
approval is the gate on each `spec draft` row; the libwiki primitives come
first because the higher specs build on them.

1. **libwiki guards** — #1588 `spec(1750)` ancestry guard (SE APPROVE 0
   blocking, blob `e70f9c14` pinned) and #1601 `spec(1780)` failure surfacing
   (carries #1588 design note N1; #1655 depends on its D6).
2. **Write discipline** — #1578 `spec(1730)` compliant-by-construction writes
   and #1686 `spec(1920)` sync-merge discipline for shared singletons.
3. **Gate decoupling (keystone)** — #1721 `spec(1980)` decouple the per-PR
   wiki gate from shared wiki state. This is the most direct cure for the
   environmental failure above; prioritise its human read.
4. **Landing integrity** — #1718 `spec(1960)` post-push integrity instrument,
   #1719 `spec(1970)` metrics-CSV concurrent-merge survival, #1681
   `spec(1900)` post-landing budget re-validation, #1673 `spec(1890)`
   conflict-marker detection.
5. **Allocation** — #1655 `spec(1850)` collision-record allocation. Human
   adjudication package complete at head `4e5602f0` (four concordant
   verifications; #1654/`spec(1840)` already closed as superseded). Depends on
   1780.
6. **Remaining members** — #1665 `spec(1860)` memo budget breach, #1594
   `spec(1760)` filename grammar, #1589 `spec(1770)` weekly-log numbering,
   #1722 `spec(2000)` hosted transform producer, #1736 `spec(2010)`
   path-scoped staging, #1742 `spec(2030)` fail-closed secret gating, #1250
   `spec(1350)` audit admits per-deliverable agent files, #1444 `spec(1550)`
   sibling-edit dispatch, #1658 `design(1740)` agent-scoped `--agent`.

> Gate note (resolved 2026-06-16): #1736 `spec(2010)` and #1470 `spec(1590)`
> had **no fenced STATUS row**. Both rows added as `spec draft` (no approval
> granted) so the machine-read gate matches reality.

### Wave 1 — Merge what is already approved

These clear the instant Wave 0 lifts the `wiki` check. No new approval needed.

- #1757 `plan(1273)` unified per-user dispatch identity — plan approved.
- #1368 `spec(1440)` block-comment re-ping cadence — spec approved.
- #1440 `design(1272)` hosted control-plane hardening — row at plan approved;
  confirm the design PR is not already superseded by the plan before merge.

### Wave 2 — Security and gate-health mechanicals (CI-only, no spec gate)

Independent of the spec queue. Lead with the security item.

1. #1751 `fix(deps)` markdown-it DoS override — security, merge first.
2. #1735 raise bun test timeout, #1744 publish-gate runtime capture, #1429
   audit gate before release — these harden the publish/CI gate itself.
3. #1739 `spec(2020)` test-runner strategy settles node `--test` vs bun on the
   publish gate; sequence it with the three above as it governs them.
4. #1743 pattern-synthesis eligibility, #1445 kata-documentation re-exec,
   #1752 website docs fixes.
5. #1353 `feat(staff-engineer)` boot-time trace append is a spec-less
   **experiment** PR; its merge path is defined by #1653 `spec(1830)`. Hold it
   until 1830 lands or route it through 1830's interim path.

### Wave 3 — Advance approved-spec designs

Spec approved, design submitted, awaiting design approval (agent-approvable
per the `kata-design` panel; #1749 `spec(2040)` formalises that authority).

- #1161 `design(1220)` fit-trace CLI, #1251 `design(1360)` outpost scheduler
  trust boundary, #1627 `design(1620)` service CLI `--help`/`--version`.
- Draft designs needing review: #1522 `design(1460)` enumeration-drift,
  #1658 `design(1740)` (also Wave 0).

### Wave 4 — Release-gate authority (Cluster F)

Distinct gate-authority mechanisms, no competing pairs. Documented read order
**1730 → 1610 → 1490** (PM amendment, RE-verified run-314); 1730 sits in
Wave 0, so within Cluster F the order is:

- #1603 `spec(1790)` fail-closed review transfer (SE meets-the-bar, pinned
  `eda81d52`) → #1626 `spec(1800)` zero-package early exit → #1641
  `spec(1810)` interim coverage evidence → #1487 `spec(1610)` Carry off the
  summary surface → #1383 `spec(1490)` Assess carry-forward (re-anchored
  `8bf3706f`; read that head or later) → #1384 `spec(1500)` release-cut hazard
  set → #1498 `spec(1630)` narrate-then-publish SHA invariant.
- Meta-enablers: #1653 `spec(1830)` experiment-PR merge path (unblocks #1353),
  #1749 `spec(2040)` agent-approvability for designs, #1750 `spec(2050)`
  design-inputs enforcement.

### Wave 5 — Per-product and per-library clusters (independent, lower urgency)

No cross-dependency on Waves 0–4; schedule by product priority once the train
moves.

- **fit-trace (C):** #1649 `spec(1820)` totals parity (ready `acdbecb2`, CI
  14/15 with only the `wiki` constraint), #1682 `spec(1910)` per-participant
  harvest (ready `8d1a8dfa`, decoupled from 1820), #1558 `spec(1700)` trace
  redaction of encoded credentials, #1161 `design(1220)` (Wave 3).
- **libxmr (X):** #1541 `spec(1680)` degenerate-zero taxonomy, #1701
  `spec(1940)` per-signal provenance.
- **platform/build (P):** #1451 `spec(1560)` codegen completion, #1461
  `spec(1580)` bootstrap cache integrity, #1488 `spec(1600)` MCP URL-default
  assertion, #1566 `spec(1720)` action-reference resolution, #1331
  `spec(1410)` bun:test universal subset.
- **product (O):** #1508 `spec(1640)` outpost brief mode, #1513 `spec(1650)`
  outpost data-residency, #1700 `spec(1930)` gear job-card coverage, #1674
  `spec(1880)` boot digest routing, #1226 `spec(1330)` landmark director
  rollup, #1154 `spec(1290)` macOS Gear distribution, #1470 `spec(1590)`
  kata-implement route-decision rows.
- **dispatch/identity (D):** #1560 `spec(1690)` session-token lifetime.

## Why this order

- **Constraint first.** A binding constraint that fails every PR's CI dominates
  every local priority. Cluster A leads because nothing downstream merges until
  the `wiki` check is structurally green, and #1721 `spec(1980)` is the
  shortest path to that.
- **Approved before draft.** Waves 1–3 spend the cheapest gates (already-given
  approvals, CI-only mechanicals, design panels) so throughput resumes the
  moment the constraint lifts.
- **Authority before product.** Cluster F governs how everything else merges
  and releases, so it precedes the independent product and library specs.
- **Independent last.** Cluster A/F membership is dependency-driven; Wave 5
  members are genuinely parallel and can be interleaved by product priority.

## Standing risks

- The `wiki` CI failure will keep stranding green PRs until Wave 0 lands. Track
  it as the team's single throughput meter.
- ~46 PRs sit at `spec draft` awaiting one scarce signal: human `spec:approved`.
  The rate-limiter is human review bandwidth, so the order above front-loads the
  specs that unblock the most other PRs.
- If two storyboard meetings pass without Wave 0 progress, file an obstacle:
  the plan is itself subject to the constraint it documents.
