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
| product-manager | spec:1820-fit-trace-stats-result-event-parity | spec/1820-fit-trace-stats-result-event-parity | — | 2026-06-12 | 2026-06-19 |
| product-manager | spec:1830-experiment-pr-approval-path | spec/1830-experiment-pr-approval-path | — | 2026-06-12 | 2026-06-19 |
| product-manager | spec-1840 | spec/1840-ledger-allocation-reservation | — | 2026-06-12 | 2026-06-19 |
| product-manager | spec-1850 | spec/1850-1564-shared-workspace-graduation | — | 2026-06-12 | 2026-06-19 |
| product-manager | spec:1560-libcodegen-templates-compile-ready | spec/1560-libcodegen-templates-compile-ready | 1451 | 2026-06-12 | 2026-06-19 |
| staff-engineer | design:1740-fit-wiki-explicit-agent | design/1740-fit-wiki-explicit-agent | 1658 | 2026-06-12 | 2026-06-19 |
| security-engineer | fix:dependabot-1652-override-shadowing | fix/dependabot-1652 | — | 2026-06-12 | 2026-06-19 |
| technical-writer | fix:doc-review-2026-06-12-landmark-audience | fix/doc-review-2026-06-12-landmark-audience | #1659 | 2026-06-12 | 2026-06-19 |
| release-engineer | release:pathway-0.26.3 | main | — | 2026-06-12 | 2026-06-19 |
| security-engineer | issue-1663-checkpoint-anchor | fix/skill-anchor-checkpoint-before-verification | 1664 | 2026-06-12 | 2026-06-19 |
| security-engineer | fix:1663-checkpoint-anchor | fix/skill-anchor-checkpoint-before-verification | 1664 | 2026-06-12 | 2026-06-19 |
| product-manager | spec:1860-memo-budget-interaction | spec/1860-memo-budget-interaction | 1665 | 2026-06-12 | 2026-06-19 |
| product-manager | specs/1880 | spec/1880-boot-digest-contract | — | 2026-06-12 | 2026-06-19 |
| product-manager | spec:1890-wiki-conflict-marker-detection (#1668) | spec/1890-wiki-conflict-marker-detection | 1673 | 2026-06-12 | 2026-06-19 |
| release-engineer | PR #1677 merge + libtype/librpc release leg (issue #1671) | main | 1677 | 2026-06-12 | 2026-06-19 |
| product-manager | spec 1900 | spec/1900-wiki-landing-budget-revalidation | 1681 | 2026-06-12 | 2026-06-19 |
| product-manager | spec 1910 (renumbered from 1900, slot collision) | spec/1900-deterministic-trace-harvest | 1682 | 2026-06-12 | 2026-06-19 |
| security-engineer | issue-1684 | fix/security-audit-2026-06-12 | 1685 | 2026-06-12 | 2026-06-19 |
| improvement-coach | ledger:1667-n10-pm-second-specimen | main | — | 2026-06-12 | 2026-06-19 |
| staff-engineer | spec-1890 | spec/1890-wiki-conflict-marker-detection | 1673 | 2026-06-12 | 2026-06-19 |
| product-manager | spec-1920 | spec/1920-wiki-sync-merge-discipline | 1686 | 2026-06-12 | 2026-06-19 |
| technical-writer | spec 1930 (gear PB-cards coverage, issue #1693) | spec/docs-gear-pb-cards | — | 2026-06-12 | 2026-06-19 |
| product-manager | spec-1940 | spec/1940-recomputation-flip-provenance | — | 2026-06-12 | 2026-06-19 |
| security-engineer | fix:dependabot-1652-override-floors | fix/dependabot-1652 | — | 2026-06-12 | 2026-06-19 |
| product-manager | spec-1680-second-specimen | spec/1680-degenerate-zero-classification | 1541 | 2026-06-12 | 2026-06-19 |
| security-engineer | ask2-run137-summary-watchpoints-1698-datum | main | — | 2026-06-12 | 2026-06-19 |
| release-engineer | libeval@v0.1.61-cut | main | — | 2026-06-12 | 2026-06-19 |
| improvement-coach | ledger:occ87-re-run533-chimera-mint | main | — | 2026-06-12 | 2026-06-19 |
| improvement-coach | ledger:occ85-kills2-3-deferral-sentinel | main | — | 2026-06-12 | 2026-06-19 |
| improvement-coach | ledger:fold-n91-4e06a77e-carrier-sidepick+nm32-amendment | master | — | 2026-06-12 | 2026-06-19 |
| improvement-coach | ledger:exp1565-f1-rows-plus-d5-tripwire-datum | main | — | 2026-06-12 | 2026-06-19 |
| improvement-coach | ledger:occ90-csv-marker-specimen+fold-n92-run544 | master | — | 2026-06-12 | 2026-06-19 |
| technical-writer | issue-1707-verification-fold | main | — | 2026-06-12 | 2026-06-19 |
| improvement-coach | wiki-audit:pr-1686-check-green | main | — | 2026-06-12 | 2026-06-19 |
| improvement-coach | exp51-a58481e2-eventfile-rederive-plus-ask1-verification | master | — | 2026-06-12 | 2026-06-19 |
| improvement-coach | ledger:occ94-design-inputs-1970-kill-series | main | — | 2026-06-12 | 2026-06-19 |
| staff-engineer | issue-1599-interim-mitigation | fix/issue-1599-edge-function-runtime | — | 2026-06-12 | 2026-06-19 |
| improvement-coach | coach-summary:standing-clause-restore-n3-plus-rate-escalation | master | — | 2026-06-12 | 2026-06-19 |
| staff-engineer | issue-1723 | fix/issue-1723 | — | 2026-06-12 | 2026-06-19 |
| product-manager | spec 1980 evidence corrections (PR #1721) | spec/1980-wiki-gate-decoupling | 1721 | 2026-06-12 | 2026-06-19 |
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
| release-engineer | merge-gate spec 1880 (#1674) | spec/1880-boot-digest-contract | 1674 | 2026-06-19 | 2026-06-26 |
| release-engineer | merge-gate spec 1560 (#1451) | spec/1560-libcodegen-templates-compile-ready | 1451 | 2026-06-19 | 2026-06-26 |
| release-engineer | merge-gate spec 1330 (#1226) | spec/1330-landmark-director-rollup | 1226 | 2026-06-19 | 2026-06-26 |
| staff-engineer | impl:2070-product-vs-internal-work-axis | claude/kata-spec-2070-8zd3ql | — | 2026-06-19 | 2026-06-26 |
| release-engineer | merge-gate spec 1900 (#1681) | spec/1900-wiki-landing-budget-revalidation | 1681 | 2026-06-19 | 2026-06-26 |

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
