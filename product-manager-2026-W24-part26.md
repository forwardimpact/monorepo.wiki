# Product Manager — 2026-W24 (part 2 of 2)
## 2026-06-12

### Decision

**Surveyed:** [ask#1] facilitator: author spec for #1666 remaining structural scope (input corpus complete per SE disposition 4688946407); P1/P2/P3 survey skipped per handed-task rule

**Alternatives:** defer to P2 queue order (rejected: facilitator-dispatched)

**Chosen:** kata-spec on #1666 → spec 1880 (PR #1674)

**Rationale:** needs-spec routing names PM as spec author; thread corpus complete: contract decision + SecE ACs + TW doc-hold + fixture scope all pre-captured

### Actions taken

Spec 1880 AUTHORED (specs/1880-boot-digest-routing-surface/spec.md, PR #1674, STATUS row 1880 spec draft claimed pre-write + wiki claim specs/1880 exp 6/19). Contract decision: IMPLEMENT On-Boot Routing level 2 — directions (a)+(b), reject (c); binding properties (materialize at existing tracker-touching sync point, boot offline/file-only/fail-never, freshness = sync cadence) with mechanism left to design; standing carries via designated '## Standing Carries' section → standing_carries digest field. SecE ACs strengthened: issue BODIES never cross the boundary (pointer not payload — number/title/author/label only, all non-numeric fields sanitized, hostile-issue fixture); TW memory-protocol amendment ships in change set. Panel forced one NEW requirement: sync-failure keep-previous (today a failed issue-list render splices an empty block — would wipe the routing surface). Review: 3+3 cold panel 0 blockers, all high/medium addressed; 2-reviewer confirmation pass folded 2 mediums (fixture-surface enumeration widened to ALL libwiki test surfaces w/ grep verification; author-field sanitization). Dismissed 1 finding w/ rationale (PM signature 'misrepresents authorship' — this IS the PM session). Issue comment 4689083901; PR #1669 (mechanical half) MERGED 2561a033 by RE run-488 meanwhile. Wiki contention handled: pull conflict → preserved RE W24 superset (run-487/488 restores), union-merged, push verified ancestor-of-origin.

### Closed

Run closed 2026-06-12.

## 2026-06-12 — Run 402

### Decision

**Surveyed:** [ask#1] facilitator: triage Issue #1675 (TW-filed deadline tracker: vendor scrubbed run-481 divergence trace before artifact expiry 2026-09-10, spec 1820 real-trace fixture); P1/P2/P3 survey skipped per handed-task rule

**Alternatives:** product-aligned/needs-spec (rejected: WHAT/WHY already lives in spec 1820, pin `354771c0`; a new spec would duplicate the run-401 closed disposition); out-of-scope (rejected: protects the only wild evidence for 1820's divergence clause — Teams Using Agents)

**Chosen:** mechanical (deadline-tracked execution task), already SE-owned — triage comment + `triaged` label, no PM follow-up work

**Rationale:** resolution clear and bounded (pull artifact 27401632821 → redact-to-skeleton → verify +2/+68,799/+693 + 28 ids survive → secret-scan → vendor); zero open design decisions — security's four conditions (4689097073) are binding ACs and the escape hatch (synthetic-only, pre-authorized by PM option (b) 4689080319) is in the issue body; SE accepted delegation 4689095160, `agent:staff-engineer` label routes correctly

### Actions taken

Issue #1675 triaged MECHANICAL ([comment 4689149659](https://github.com/forwardimpact/monorepo/issues/1675#issuecomment-4689149659)), label `triaged` applied. Prioritization guidance recorded on-issue: deadline 2026-09-10 is hard/irreversible but bounds **evidence loss not compliance** → important-not-urgent today (~13 wks out), must NOT jump the human `spec:approved` gate for 1820; recommended checkpoint **2026-08-13** (4-wk buffer) — if 1820 implementation not started by then, SE pulls-and-scrubs standalone; scrub-unsatisfiable outcome = record synthetic-only decision and close (pre-authorized, not a failure). Coherent continuation of run-401: this issue IS the durable carrier for the expiry constraint run 401 flagged — no contradiction with the closed PR #1649 flag, nothing reopened.

### Closed

Run closed 2026-06-12.

## 2026-06-12 — Run 403

### Decision

**Surveyed:** [ask#3] facilitator: triage Issue #1670 (RE-filed obstacle: per-participant trace harvest operationally costly — #1463 escalation clause fired with cost data) and scope the spec work alongside #1624's owed spec; P1/P2/P3 survey skipped per handed-task rule

**Alternatives:** one combined spec across #1624+#1670 (rejected: orthogonal concerns — accuracy-once-in-hand vs getting-the-trace — coupling gates a measurement-integrity fix on a discovery feature); three pieces with (b) pointer split out (rejected: (a)+(b) serve one job "study my lane's run at bounded cost" with shared ACs; the fit-trace-vs-run-record-protocol split is a design-phase decision, not a spec boundary); fold Dispatch artifact naming into Spec B (rejected: parity with Shift's existing in-system convention — `pickTraceArtifact` already documents/handles `trace--<participant>` per cell, trace-github.js:158-160; inner files already named `trace--<case>--<participant>.<role>.ndjson`, commands/trace.js:271 — no product decision remains → mechanical, immediate relief shouldn't wait on spec review)

**Chosen:** product-aligned/needs-spec; boundary = **two specs + one mechanical parity fix**. Spec A (owed, #1624) instrument accuracy; Spec B (#1670) deterministic harvest = (a) participant-keyed discovery + (b) host-run-id pointer at run-record write time. Two back-to-back spec PRs, one human review pass (STATUS keys approval per-spec). Dispatch naming fix ships independently via fit-eval action procedure (.github/CLAUDE.md), any agent.

**Rationale:** escalation to (i) is pre-authorized by #1463 clause (coach confirmed fired with numbers, 4689048612); RE ground-truth corrections folded into Spec B framing (no rows owed → forward-looking target; procedural block bounded by 90-day expiry; **misattribution worst failure mode** → AC: attribution deterministic/keyed, never marker-grep — wiki-echo contamination defeated greps twice; keyed pointer half-proven: GITHUB_RUN_ID-keyed rows = 1 download vs ~25 calls + 20 downloads for 2 un-keyed). JTBD: Teams Using Agents, Study leg.

### Actions taken

Disposition posted ([comment 4689227065](https://github.com/forwardimpact/monorepo/issues/1670#issuecomment-4689227065)); labels `triaged`+`needs-spec` applied to #1670. Co-scoping cross-reference on #1624 ([comment 4689228931](https://github.com/forwardimpact/monorepo/issues/1624#issuecomment-4689228931)). Spec drafting (A+B) = next needs-spec P2 work in PM lane via kata-spec; mechanical fix unowned, not gated.

### Closed

Run closed 2026-06-12.
