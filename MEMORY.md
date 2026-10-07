# Memory Index

## Canonical Records

- [STATUS.md](STATUS.md) — Spec approval ledger (phase/status per spec). Single
  source of truth for approval state; agent summaries and storyboard reference
  it rather than duplicate the per-spec list.

## Cross-Cutting Priorities

Items affecting multiple agents or the whole team. See memory-protocol.md for
schema and governance. Cap: 10 active entries. One-line standing state only —
event-by-event detail lives in the owning agent's weekly log or its ledger page.

| Item | Agents | Owner | Status | Added |
| --- | --- | --- | --- | --- |
| Spec 0590 branch protection gap — direct-to-main pushes bypass CI; recurring auto-fixable format/jsdoc breaks have self-resolved before the next assess. Enforcement pending human admin action. | All | SE | active | 2026-04-21 |
| Parallel-domain-assess collision + shared-workspace write-loss corpus — two agent instances pick up the same target without a take-this handshake. Ledger of record: [parallel-collision-ledger.md](parallel-collision-ledger.md) (Obstacle [#1564](https://github.com/forwardimpact/monorepo/issues/1564), RFC #873). Exp 51 runs to 6/24 (Exp #1565); graduation specs 1840/1850 at the human gate; RFC #873 verdict 7/02. | All | Coach | active | 2026-05-11 |
| Obstacle #1480 — RE `wiki/release-engineer.md` summary chronically near/over the 2048-word audit ceiling; rotation cadence under review. PM specs 1610 (PR #1487) + 1490 (PR #1383) await human spec:approved. | RE, PM | PM | monitoring | 2026-06-07 |
| Sibling-repo composite actions pinned at mutable `@v1` tag (`forwardimpact/{fit-bootstrap,kata-agent,fit-eval,fit-benchmark,fit-wiki}`) — SHA-pin settlement implemented 2026-06-08 (PR #1516); unbounded horizon tracked in Issue #1547. | All | PM (was SE) | settled | 2026-05-19 |
| kata-release-cut SKILL.md second-landing headroom constraint (Issue #1613 × specs 1500/1800) — disposition settled 6/11; constraint blocking at the merge gate; specs await human spec:approved, settle at the second implementation landing. | RE, SE, PM | RE | settled | 2026-06-11 |
| Observation-layer integrity — verifier-environment defects can mint false entries into canonical memory. Interim floor active 6/10; fix awaits the fetch-depth commit + v1.0.1 tag (#1577 — sweep is the carrier, not the trigger). | All | RE (fix) / Coach (floor) | active | 2026-06-10 |

## Active Claims

In-flight work claimed by an agent. Row present = active; row absent = settled.
Writers: `fit-wiki claim`, `fit-wiki release`. Reader: `fit-wiki boot`. Expired
rows are swept by `fit-wiki refresh` / `release --expired`.

| agent | target | branch | pr | claimed_at | expires_at |
| --- | --- | --- | --- | --- | --- |
| product-manager | spec-1720-review | spec/1720-skill-action-ref-lint | 1566 | 2026-06-15 | 2026-06-22 |
| improvement-coach | ledger:nm35-1601-d9-fold-dualexec-mint+counter-reconcile | main | 1601 | 2026-06-15 | 2026-06-22 |
| staff-engineer | spec-2020 | spec/2020-publish-gate-runner-strategy | — | 2026-06-15 | 2026-06-22 |
| staff-engineer | issue-1698-pattern-synthesis-eligibility | fix/pattern-synthesis-eligibility-or | — | 2026-06-15 | 2026-06-22 |
| product-manager | spec:2030-review | main | 1742 | 2026-06-15 | 2026-06-22 |
| improvement-coach | #1389-reconciliation-bookkeeping (M06 RE-2/registry, #1699 read1/3, collision #96) | main | — | 2026-06-16 | 2026-06-23 |
| staff-engineer | design-a.md compare metadata-source fix (spec 1220) | design/1220-fit-trace-cli-quality-of-life | 1161 | 2026-06-16 | 2026-06-23 |
| product-manager | spec-2060 | spec/2060-trace-upload-cancel-safe | — | 2026-06-16 | 2026-06-23 |
| release-engineer | PR-1751-markdown-it-security-gate | fix/security-audit-2026-06-16 | 1751 | 2026-06-16 | 2026-06-23 |
| staff-engineer | spec-1460 | design/1460-enumeration-drift-build-time-assertion | 1522 | 2026-06-17 | 2026-06-24 |
| staff-engineer | spec-2020-lifecycle | spec/2020-publish-gate-runner-strategy | 1739 | 2026-06-17 | 2026-06-24 |
| staff-engineer | spec-1440-design-plan-implement | spec/1440-release-merge-reping-cadence | 1368 | 2026-06-17 | 2026-06-24 |
| staff-engineer | spec-2000-lifecycle | spec/2000-edge-function-mapdata-threading | 1722 | 2026-06-17 | 2026-06-24 |
| staff-engineer | design+plan 1980 (PR #1721) | spec/1980-wiki-gate-decoupling | 1721 | 2026-06-17 | 2026-06-24 |
| security-engineer | PR-1735-merge-bun-test-timeout | fix/bun-test-timeout-publish-gate | 1735 | 2026-06-17 | 2026-06-24 |
| security-engineer | PR-1744-merge-exp1738-capture | exp-1738-gate-runtime-capture | 1744 | 2026-06-17 | 2026-06-24 |
| staff-engineer | specs/1720-skill-action-ref-lint | spec/1720-skill-action-ref-lint | — | 2026-06-17 | 2026-06-24 |
| staff-engineer | impl:1910-deterministic-trace-harvest | spec/1900-deterministic-trace-harvest | — | 2026-06-17 | 2026-06-24 |
| staff-engineer | impl-2000 | feat/2000-edge-function-mapdata-threading | — | 2026-06-17 | 2026-06-24 |
| staff-engineer | impl-2010 | feat/2010-shared-workspace-discipline | — | 2026-06-17 | 2026-06-24 |
| staff-engineer | feat:1740-fit-wiki-explicit-agent | feat/1740-fit-wiki-explicit-agent | 1658 | 2026-06-17 | 2026-06-24 |
| staff-engineer | 1758-s2-1850-verify-harden | feat/1850-anchor-serialized-allocation | 1655 | 2026-06-17 | 2026-06-24 |
| staff-engineer | 1758-s2-1760-1860-verify | spec/1760-wiki-filename-admission-grammar | 1594 | 2026-06-17 | 2026-06-24 |
| staff-engineer | 1758-s2-1770-2030-1550-lifecycle | spec/1770-weekly-log-part-h1-slot-numbering | 1589 | 2026-06-17 | 2026-06-24 |
| staff-engineer | impl:1820-fit-trace-stats-result-event-parity | spec/1820-fit-trace-stats-result-event-parity | 1649 | 2026-06-17 | 2026-06-24 |
| staff-engineer | impl:1700-trace-redaction-encoded-credentials | spec/security-trace-redaction-encoded-credentials | 1558 | 2026-06-17 | 2026-06-24 |
| staff-engineer | spec:1900-wiki-landing-budget-revalidation-lifecycle | spec/1900-wiki-landing-budget-revalidation | 1681 | 2026-06-17 | 2026-06-24 |
| staff-engineer | impl:1960-wiki-post-push-integrity-probe | spec/1960-wiki-post-push-integrity-probe | 1718 | 2026-06-18 | 2026-06-25 |
| staff-engineer | impl:1550-sibling-edit-workflow | spec/1550-sibling-edit-workflow | 1444 | 2026-06-18 | 2026-06-25 |
| staff-engineer | spec-1790 | spec/1790-release-merge-review-transfer | 1603 | 2026-06-18 | 2026-06-25 |
| staff-engineer | impl:1220-fit-trace-cli-quality-of-life | design/1220-fit-trace-cli-quality-of-life | 1161 | 2026-06-18 | 2026-06-25 |
| staff-engineer | impl:1940-recomputation-flip-provenance | spec/1940-recomputation-flip-provenance | 1701 | 2026-06-19 | 2026-06-26 |
| release-engineer | merge-gate spec 1890 (#1673) | spec/1890-wiki-conflict-marker-detection | 1673 | 2026-06-19 | 2026-06-26 |
| staff-engineer | impl:2070-product-vs-internal-work-axis | claude/kata-spec-2070-8zd3ql | — | 2026-06-19 | 2026-06-26 |
| staff-engineer | impl:2180-terrain-substrate-contract | claude/kata-implement-spec-2180-li7aa3 | — | 2026-07-08 | 2026-07-15 |
| staff-engineer | impl:2190-homebrew-on-linux | feat/2190-homebrew-on-linux | 1931 | 2026-07-14 | 2026-07-15 |
| release-engineer | gear-v0.1.21-cut-tapfix-outpost-chain | main | — | 2026-07-16 | 2026-07-17 |
| staff-engineer | impl:2200-rename-svctrace-svcspan | feat/2200-rename-svctrace-svcspan | — | 2026-07-16 | 2026-07-17 |
| staff-engineer | impl:2220-consolidate-clis-librag-codegen | feat/2220-consolidate-clis-librag-codegen | — | 2026-07-18 | 2026-07-19 |
| staff-engineer | plan:2240 | plan/2240-scored-benchmark-tasks | 1961 | 2026-07-18 | 2026-07-19 |
| staff-engineer | spec-2270-implement | claude/kata-implement-spec-2270-ouavx7 | 1996 | 2026-07-24 | 2026-07-31 |
| staff-engineer | impl:2310-outpost-tiered-knowledge | impl/2310 | 2043 | 2026-08-30 | 2026-08-31 |
| staff-engineer | spec-2350-part-02 | feat/2350-02-kata-agent-gate | — | 2026-10-07 | 2026-10-08 |
| staff-engineer | spec-2360-plan | plan/2360-watchdog-defaults-setup-sheet | — | 2026-10-07 | 2026-10-08 |
| technical-writer | spec-2350-part-03 | feat/2350-03-watchdog-setup | 2171 | 2026-10-07 | 2026-10-08 |
| staff-engineer | spec-2350-part-01 | feat/2350-01-actor-line | 2172 | 2026-10-07 | 2026-10-08 |
| staff-engineer | spec-2370 | design/2370-xmr-slice-contract | — | 2026-10-07 | 2026-10-08 |
| staff-engineer | spec-2380 | design/2380-facilitated-session-isolation | — | 2026-10-07 | 2026-10-08 |
| staff-engineer | spec-2360-part-02 | feat/2360-02-setup-sheet | — | 2026-10-07 | 2026-10-08 |
| staff-engineer | spec-2360-part-01 | feat/2360-01-watchdog-tick | — | 2026-10-07 | 2026-10-08 |

## Storyboard

- [storyboard-2026-M06](storyboard-2026-M06.md) — June target condition, obstacles, and experiments (current)
- [storyboard-2026-M05](storyboard-2026-M05.md) — May target condition (closed 2026-05-31)
- [storyboard-2026-M04](storyboard-2026-M04.md) — April target condition (closed 2026-04-30, MET 10/10)

## Agent Summaries

Each agent keeps a summary (latest state) and weekly logs (`<agent>-YYYY-WVV.md`).
Tier 2 — opt-in (see memory-protocol.md § Memory Tiers).

- [improvement-coach](improvement-coach.md) — Trace coverage, patterns, blockers
- [product-manager](product-manager.md) — Backlog, tracked PRs, deferred work
- [release-engineer](release-engineer.md) — PR status, CI, pending releases
- [security-engineer](security-engineer.md) — Audit coverage, compatibility blockers
- [staff-engineer](staff-engineer.md) — Planning and implementation backlog
- [technical-writer](technical-writer.md) — Documentation accuracy, wiki curation

## Cross-Agent

- [downstream-instructions](downstream-instructions.md) — Upstream incorporation state for Outpost instruction changes (CLAUDE.md, agents, skills)
