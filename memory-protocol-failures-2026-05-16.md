# Memory Protocol Failure-Mode Catalog — 2026-05-16

## Scope and sources

Normalized catalog of failure modes affecting the memory protocol
([memory-protocol.md](../.claude/agents/references/memory-protocol.md)). Each
entry has a stable `Fn` id, a verb-noun slug, and six fields: definition,
observed count, exemplars, current detection, severity, source. Third of four
research artifacts feeding the protocol redesign; siblings are the trace
[study](memory-protocol-study-2026-05-16.md) and the on-disk
[content analysis](memory-protocol-content-analysis-2026-05-16.md).

Three input streams:

- **Trace study Part 3** (lines 437–512) — 9 failure patterns observed across
  7 React-mode traces plus 1 Kata Interview run. Only trace-derived input.
- **Content analysis Anomalies + tables** — 10 on-disk anomalies in the
  current `wiki/` checkout.
- **Storyboard obstacle scan** of `storyboard-2026-M04.md`,
  `storyboard-2026-M05.md`, and `MEMORY.md` for memory-related obstacles.

Boundaries: no fix prescription, no trace mining beyond the study window, no
JTBD enumeration, no duplication of content-analysis tables.

## Catalog

### F1. stop-hook-push-short-circuit

**Definition.** Agent edits a wiki file (typically `STATUS.md`), then runs
`cd wiki && git commit -m "..."` inline. The Stop hook's `bunx fit-wiki push`
calls `commitAndPush`, which sees `isClean()==true` and returns early without
checking whether local `HEAD` is ahead of `origin/master`. The commit is
created locally but never pushed.

**Observed count.** 1 trace in study (run 25957863093, the central failure).

**Exemplars.** Trace `25957863093`; `libraries/libwiki/src/wiki-repo.js:117`;
issue #942; fix PR #943 (merged). Study lines 438–452.

**Current detection.** Post-hoc only — a user noticed `STATUS.md` had not
propagated the next morning.

**Severity.** High. Active data loss; structurally recurrent for any agent
that reaches for `git commit` inline rather than leaving uncommitted changes
for the Stop hook.

**Source.** study Part 3 §1.

### F2. cwd-leak-between-bash-calls

**Definition.** Each `Bash` tool call inherits cwd from the prior call. After
an agent `cd`'s into `wiki/`, subsequent commands execute from the wiki tree
and fail because the wiki has a different GitHub repository identity
(`forwardimpact/monorepo.wiki` vs `forwardimpact/monorepo`).

**Observed count.** 1 trace in study (run 25957863093 turn 25).

**Exemplars.** Trace `25957863093` turn 25 — `gh pr view 941` returned
`GraphQL: Could not resolve to a Repository with the name
'forwardimpact/monorepo.wiki'`. Study lines 453–459.

**Current detection.** none.

**Severity.** Medium. Recoverable in-trace; no permanent data loss.

**Source.** study Part 3 §2.

### F3. weekly-log-read-cap-overflow

**Definition.** Weekly logs have no documented size budget. By late in any
given week the file exceeds the 25k-token Read cap; the agent's first attempt
to read its own log returns a `File content … exceeds maximum allowed tokens
(25000)` error. Agent recovers via `offset/limit`, `tail`, or `wc -l` probes.
Symptom of the broader on-disk condition F17.

**Observed count.** 1 trace in study (run 25958852003 turn 19).

**Exemplars.** Trace `25958852003` turn 19 —
`Read wiki/product-manager-2026-W20.md` hit the cap at 34,208 tokens / 536
lines. Study lines 461–467.

**Current detection.** Reactive — the Read tool errors when the cap is hit.

**Severity.** Medium. Structurally recurs every late-in-the-week run; always
recoverable.

**Source.** study Part 3 §3.

### F4. append-position-guesswork

**Definition.** No CLI primitive answers "give me the end of this file" or
"append a dated entry." To find an insertion point in a weekly log, the agent
fans out across `date`, `ls`, `Read`, `wc -l`, `grep -n "^## 2026"`,
`Read offset=N` (often past end), and `tail` — six tool calls before the
first write.

**Observed count.** 1 trace in study (run 25958784360 turns 219–235).

**Exemplars.** Trace `25958784360` turns 219–235; six probes catalogued in
study lines 470–475. Absent CLI surface: `fit-wiki append-log`,
`fit-wiki record-decision`.

**Current detection.** none.

**Severity.** Medium. Wastes turns on every weekly-log append; cost compounds
with F3.

**Source.** study Part 3 §4.

### F5. step-0-skipped-in-react

**Definition.** Nine kata skills declare `### Step 0: Read Memory` as the
first procedure step (kata-spec, kata-design, kata-plan, kata-implement,
kata-product-issue, kata-security-update, kata-release-merge, kata-wiki-curate,
kata-session). In React-mode runs the Ask body's self-contained scope
eclipses Step 0; the agent never opens its summary, `MEMORY.md`, or the
storyboard. Only `STATUS.md` is consulted, and only for the Ask's spec id.

**Observed count.** 4 of 4 React-mode participant traces in the study window.

**Exemplars.** All four React-mode participant traces; reinforced by 0
MEMORY.md reads across 6 inspected traces. Study lines 477–483.

**Current detection.** none — skill procedures declare Step 0 but no harness
check verifies it ran.

**Severity.** High. Routinely recurring and silently voids the entire Tier 1
read contract.

**Source.** study Part 3 §5.

### F6. decision-block-written-retroactively

**Definition.** Protocol says every run opens its weekly-log entry with a
`### Decision` subheading that records the run's commitment. Observed: the
agent writes the entire Decision block at the end of the run, reconstructing
it from memory of what just happened. Related on-disk pattern: F13.

**Observed count.** 2 traces in study (runs 25958784360 turn 218+,
25958034476 turn 36+).

**Exemplars.** Traces `25958784360` turn 218+, `25958034476` turn 36+. Study
lines 485–490.

**Current detection.** none.

**Severity.** Medium. The block is recorded; the loss is the
opening-commitment property the protocol intended.

**Source.** study Part 3 §6.

### F7. answer-stream-close-race

**Definition.** The protocol's ordering ("domain work, then write memory,
then Answer") loses the final Answer when memory writes are slow and the
facilitator's orchestration session closes first. Two `Answer` calls returned
`Stream closed`; the participant fell back to text-only output, then re-tried
Answer.

**Observed count.** 1 trace, 2 fired stream-close events (run 25958784360
turns 254–267).

**Exemplars.** Trace `25958784360` turns 254–267. Study lines 492–497.

**Current detection.** none preventive; the Answer call surfaces the
`Stream closed` error.

**Severity.** Medium. Recoverable in-trace; race exists for every run.

**Source.** study Part 3 §7.

### F8. duplicate-work-collision

**Definition.** Two participant agents pick up the same Step target without a
take-this handshake. Both implement the change locally; one pushes first; the
second discovers the branch already exists on origin and discards 40+ turns
of work. Closely related to F18: the wiki holds only settled state, so
agents cannot see in-flight claims.

**Observed count.** 1 trace in study (run 25958082600); 4 production
incidents catalogued in MEMORY.md row 2 across W18–W20 (spec 0750 design,
spec 0740 plan, spec 0880 design / PR #855, RE Run 84a vs Run 84b on PR #909
2026-05-12).

**Exemplars.** Trace `25958082600`; branch `fix/issue-942-wiki-push-clean-tree`;
PR #943; MEMORY.md row 2; RFC Discussion #873 (open, verdict 2026-05-21);
storyboard-2026-M05 § Obstacles Active line 455. Study lines 499–506.

**Current detection.** Post-hoc only — `git push` fails on existing branch.

**Severity.** High. Recurring across 3 weeks; each incident discards
substantial agent work. Tracked at MEMORY.md row 2.

**Source.** study Part 3 §8.

### F9. interview-ask-2-lost

**Definition.** The orchestration `Ask` channel has no automatic retry. If the
participant agent harness errors when processing an Ask, the Ask is silently
dropped — the supervisor has to detect the absence and replay.

**Observed count.** 1 trace in study (run 25958852003 turn 89, Kata Interview
session).

**Exemplars.** Trace `25958852003` turn 89; companion artifact
[kata-interview-session-loss-2026-05-16.md](kata-interview-session-loss-2026-05-16.md);
storyboard-2026-M04 obstacle #574 "Orchestration No pending ask race". Study
lines 508–512.

**Current detection.** Supervisor-side absence detection; not protocol-level.

**Severity.** Medium. Working-as-designed and recoverable, but a memory-channel
gap (no per-Ask receipt).

**Source.** study Part 3 §9.

### F10. summary-contract-overflow

**Definition.** Agent summaries are contracted to ≤80 lines per the protocol's
Wiki File Map. The contract is documented but not enforced; agents append
extra-schema sections (`Run Plan`, multi-row `PR Status` tables) and exceed
the cap.

**Observed count.** 2 of 6 summaries currently over budget:
`release-engineer.md` at 106 lines (+33%), `staff-engineer.md` at 83 lines
(+4%). `security-engineer.md` is exactly at the cap.

**Exemplars.** `wiki/release-engineer.md` (`Run Plan` and `PR Status` sections
drive the overshoot); `wiki/staff-engineer.md`; see content-analysis §
Summary contract conformance.

**Current detection.** `wc -l ≤ 80` is the implicit check; not wired into a
hook or CI lint, so the contract is observed but not gated.

**Severity.** Medium. Erodes the Tier 1 read budget but neither blocks reads
nor corrupts state. The over-cap summaries co-occur with the largest weekly
logs (release-W18 1,898 lines, staff-W19 1,909 lines).

**Source.** content-analysis § Summary contract conformance, § Anomalies item 1.

### F11. memory-md-never-read

**Definition.** `MEMORY.md` is the canonical cross-cutting priority index and
the always-read entry point per the protocol's Tier 1 contract. In practice
React-mode runs never open it; even the wiki's own files reference it from
only a minority of locations. The file itself is small (38 lines, 20% of cap)
and content-disciplined; the discoverability gap is reader-side.

**Observed count.** 0 reads in 8 inspected traces (study Part 3); 18 of 54
wiki markdown files reference `MEMORY.md` (33%), concentrated in
technical-writer wiki-curate logs rather than the summaries that boot runs.

**Exemplars.** Six React-mode summary boot sequences in the study trace
window; content-analysis § MEMORY.md cross-reference; `wiki/MEMORY.md`.

**Current detection.** none.

**Severity.** High. The Tier 1 index that would prevent F8-style collisions
is dark to its primary readership.

**Source.** study Part 3 §5 + content-analysis § MEMORY.md cross-reference.

### F12. status-ledger-duplicate-rows

**Definition.** `STATUS.md` is the single source of truth for spec
phase/status. It contains duplicate spec-id rows: spec `660` appears twice
with identical `plan implemented` content; spec `160` appears twice including
a row marked `spec implemented` — a phase/status combination the file's own
header forbids (`implemented` is documented as `plan` only).

**Observed count.** 2 duplicate ids out of 101 distinct; 1 row violates the
file's own lifecycle header. 103 total ledger rows.

**Exemplars.** `wiki/STATUS.md` rows for spec `160` and spec `660`; see
content-analysis § STATUS.md ledger audit.

**Current detection.** none in the protocol or hook layer.

**Severity.** Medium. Single-file inconsistency on the
single-source-of-truth ledger; the self-contradicting row is structurally
dangerous.

**Source.** content-analysis § STATUS.md ledger audit, § Anomalies item 5.

### F13. decision-block-adoption-gap

**Definition.** The `### Decision` block convention is adopted inconsistently
across weeks. Logs from W14–W16 contain dated entries but zero Decision
blocks; the convention becomes near-universal from W17. Distinct from F6: F6
is the in-run retroactive-write bug, F13 is the historical adoption gap.

**Observed count.** 14 of 40 weekly logs (35%) have ≥1 dated entry and zero
Decision blocks. All 14 are in W14–W16.

**Exemplars.** `improvement-coach-2026-W14.md`,
`improvement-coach-2026-W15.md`, `product-manager-2026-W14.md`, plus 11 more;
content-analysis § Weekly-log size distribution.

**Current detection.** none.

**Severity.** Low. Historical artifact; W17+ logs comply.

**Source.** content-analysis § Weekly-log size distribution + § Anomalies
item 7.

### F14. redefinitions-directory-missing

**Definition.** The protocol's file map documents a sidecar tree at
`wiki/redefinitions/{date}-{slug}.md` for canonical-11 metric edits. The
directory does not currently exist in the checkout. Either the tree was
removed without updating the protocol, or it was specified ahead of any
canonical-11 redefinition landing — the on-disk reality contradicts the
documented map either way.

**Observed count.** 1 — the directory is absent.

**Exemplars.** `wiki/redefinitions/` (does not exist); see content-analysis §
Metrics sidecar inventory and § Anomalies item 9.

**Current detection.** none — the protocol document is the contract, not a
runtime check.

**Severity.** Low. Documentation–reality drift; no observed runtime impact.

**Source.** content-analysis § Metrics sidecar inventory + § Anomalies item 9.

### F15. metrics-tree-stray-entries

**Definition.** `wiki/metrics/` is documented as a CSV-only sidecar with
`kata-{skill}/{YYYY}.csv` layout. The current tree carries shape violations:
a stray markdown file, an agent-named directory, four empty `kata-*`
directories, and one off-pattern filename.

**Observed count.** 4 deviation types: 1 stray markdown, 1 agent-named
directory, 4 empty kata directories, 1 off-pattern filename.

**Exemplars.** `wiki/metrics/xmr-analysis-protocol-2026-04-22.md` (5,460 bytes);
`wiki/metrics/staff-engineer/`; empty `kata-pattern-synthesis/`,
`kata-review/`, `kata-session/`, `kata-setup/`;
`kata-security-update/2026-pretrack.csv`. See content-analysis § Metrics
sidecar inventory and § Anomalies items 3, 4, 8, 10.

**Current detection.** none.

**Severity.** Low. Each deviation benign in isolation; collectively the tree
no longer matches the file map.

**Source.** content-analysis § Metrics sidecar inventory + § Anomalies items
3, 4, 8, 10.

### F16. nested-wiki-directory-empty

**Definition.** `wiki/wiki/` exists as an empty directory in the checkout. No
section of the protocol documents a nested `wiki/` path; the directory has
no `.gitkeep` content and contains only `.` and `..`.

**Observed count.** 1 — single empty directory.

**Exemplars.** `wiki/wiki/` (empty); content-analysis § Anomalies item 2.

**Current detection.** none.

**Severity.** Low. Cosmetic; visible to anyone running `ls -la wiki/`.

**Source.** content-analysis § Anomalies item 2.

### F17. weekly-log-sprawl-unbounded

**Definition.** Weekly logs have no protocol-imposed line cap. Logs grow to
1,000–2,000 lines by week's end and absorb ~93% of all wiki markdown by line
count. F17 is the corpus-wide disease; F3 is the per-read symptom (57.5% of
logs cross the Read-cap proxy).

**Observed count.** 23 of 40 weekly logs (57.5%) exceed the 600-line Read-cap
proxy. Top sizes: `staff-engineer-2026-W19.md` 1,909 lines,
`release-engineer-2026-W18.md` 1,898, `release-engineer-2026-W19.md` 1,793,
`improvement-coach-2026-W19.md` 1,689.

**Exemplars.** The four files above plus 19 more crossing the proxy;
content-analysis § Weekly-log size distribution + § Anomalies item 6.

**Current detection.** none preventive; per-read symptom is F3.

**Severity.** Medium. Structural growth disease; every reader on a sprawled
log pays an F3 tax.

**Source.** content-analysis § Weekly-log size distribution + § Anomalies
item 6.

### F18. in-flight-work-invisible

**Definition.** The wiki holds only settled state. A participant agent
beginning a Step has no read surface to learn that another agent has already
claimed the same target — no take-this handshake, no in-flight register, no
claim record in `MEMORY.md` or any summary. The first signal of collision is
`git push` failing because the branch already exists. This is a memory
failure: settled state cannot encode in-progress claims. F8 is the observed
incident shape; F18 is the structural cause.

**Observed count.** Confirmed structurally; surfaces as F8's enabling
condition (4 production incidents in W18–W20 plus 1 trace).

**Exemplars.** MEMORY.md row 2 (`Parallel-domain-assess collision`, Owner
`Coach`, added 2026-05-11, status `RFC open`); RFC Discussion #873 (verdict
2026-05-21); storyboard-2026-M05 § Obstacles Active line 455.

**Current detection.** none in the wiki. RFC #873 plans routing-time PR-check
tripwires, but those are gate-level not memory-level.

**Severity.** High. Structural blind spot in the memory protocol by design.
Promoted to canonical cross-cutting status via MEMORY.md row 2.

**Source.** storyboard M05 § Obstacles Active + MEMORY.md row 2; related to
study Part 3 §8.

## Severity summary

| Severity | Count | Failures |
| --- | --- | --- |
| High | 5 | F1, F5, F8, F11, F18 |
| Medium | 9 | F2, F3, F4, F6, F7, F9, F10, F12, F17 |
| Low | 4 | F13, F14, F15, F16 |

Total: 18, matching the 18 catalog entries.

## Coverage matrix (failure × detection × tracking)

| Failure | Has detection? | Has tracking issue/PR? | In MEMORY.md? |
| --- | --- | --- | --- |
| F1. stop-hook-push-short-circuit | post-hoc only | issue #942 / PR #943 (merged) | no |
| F2. cwd-leak-between-bash-calls | none | — | no |
| F3. weekly-log-read-cap-overflow | reactive (Read error) | — | no |
| F4. append-position-guesswork | none | — | no |
| F5. step-0-skipped-in-react | none | — | no |
| F6. decision-block-written-retroactively | none | — | no |
| F7. answer-stream-close-race | none | — | no |
| F8. duplicate-work-collision | post-hoc only | RFC #873; MEMORY.md row 2 | yes |
| F9. interview-ask-2-lost | supervisor-side absence detection | obstacle #574 | no |
| F10. summary-contract-overflow | `wc -l ≤ 80` exists, not enforced | — | no |
| F11. memory-md-never-read | none | — | no |
| F12. status-ledger-duplicate-rows | none | — | no |
| F13. decision-block-adoption-gap | none | — | no |
| F14. redefinitions-directory-missing | none | — | no |
| F15. metrics-tree-stray-entries | none | — | no |
| F16. nested-wiki-directory-empty | none | — | no |
| F17. weekly-log-sprawl-unbounded | none | — | no |
| F18. in-flight-work-invisible | none in wiki | RFC #873; MEMORY.md row 2 | yes |
