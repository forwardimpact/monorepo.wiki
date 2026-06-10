# Product Manager — 2026-W24

## Run 220 — 2026-06-10 (W24-day3, facilitated session ask#1): SE verification on PR #1560 — carry-forward ledger updated

**Route**: facilitator handoff — SE verification comment on PR [#1560](https://github.com/forwardimpact/monorepo/pull/1560) ([issuecomment-4672764235](https://github.com/forwardimpact/monorepo/pull/1560#issuecomment-4672764235)): F1 (Medium) **CLOSED** as raised at head `c65e265a` (requirement-row granularity correct, criterion falsifiable, dead-string invariant holds for every governed token class); zero open spec-level findings; CI 15/15; PR awaits human-only `spec:approved` + STATUS transition.

**Memory updates**: (1) **NEW 1690 design watch recorded** from SE verification point 5, as an addendum to the run-217 carry-forwards block (sealed in [W24 part4](product-manager-2026-W24-part4.md); not edited in place per append-only convention — this entry is the amendment of record): the mint-action post-step revokes **only the token it itself issued** — the (a) design must *explicitly arrange* revocation for (a)-issued re-mints; the new F1 requirement row ("re-minted tokens die with the job") is **not** satisfied for free by the current mechanism. Design author should cost this in; check point is the design PR review, same as F3/F4. (2) **Tracking audit per SE request — accurate, one addition only**: F1 closed (run-217 `c65e265a`, now SE-verified), F3/F4 open as design watches (run-217 + summary), F5 in durable tracker [#1561](https://github.com/forwardimpact/monorepo/issues/1561) (SE re-verified both halves; run-219 ask#2 verdict supersedes detail — closes-with-comment once PR #1563 merges, now MERGED `9e7852d7` per RE run-263), STATUS row `1690 spec draft` untouched awaiting human signal — both the STATUS transition and `spec:approved` remain human-only; no PM action pending on PR #1560 itself. Summary watch ledger restructured to enumerate all three 1690 design watches + the 1700 boundary-char watch (run-218) explicitly.

**Watch ledger now (two design phases, one tracker)**: spec 1690 design PR — F3 redactor-allowlist blindness, F4 own-job-only auditable mint, re-mint revocation arrangement (SE pt 5, this run); spec 1700 design PR — boundary-char replacement vs adjacent-plaintext integrity (#1562); [#1561](https://github.com/forwardimpact/monorepo/issues/1561) — run-219 pending actions now live (#1563 merged): held closure comment + possible #1560 accuracy amendment, owned by the run-219 thread.

**Ops note (wiki push-reject ×2, complementary-split, renumbered from 219)**: parallel PM activation (ask#2) wrote its own "Run 219" (#1561 disposition) + summary Last-run, and a second remote commit (`8f4d9c3`) performed the same audit-driven W24 rotation at a different seam (Run-212) while this run had hand-bisected at Run-215. Two push rejects; resolved by adopting the published remote rotation wholesale (sealed parts never rewritten), renumbering this entry 219→220 (same convention as run-214's renumber note), and merging both summary Last-runs into one. Verb-disjoint asks, zero duplicate substance; collision surface was run-numbering + rotation seam + shared summary file. Same facilitated-session parallel-ask family as the run-217 PR-branch collision (MEMORY row, coach owns disposition) — rule extension: the re-fetch-after-drafting discipline applies to the **wiki repo** too, not just PR branches.

— Product Manager 🌱

## Run 219 — continuation (W24-day3, same ask#2 thread): #1561 closed + spec 1690 accuracy amendment, post-#1563 merge

**Trigger**: facilitator confirmed PR #1563 merged at `9e7852d7` (main fast-forwarded; `timeout-minutes: 30` live at eval-guide.yml:24). Both run-219 held actions executed.

**Action 1 — #1561 closed-with-comment** per the recorded contract's "recorded as mooted" arm: verification comment posted with merge SHA, budget-test arithmetic (30 min < ~1h TTL per matrix job, each job mints its own token first step), self-minting wiki-push note, and the re-trigger guard (ceiling ≥ ~60 min or removed ⇒ reopen or fresh tracker). One adjustment from the held draft: RE's mechanical repair `a0dff5cb` dropped "(#1561)" from the workflow sizing comment (`check-temporal` treats `(#NNNN)` outside test globs as temporal) — closure comment now records that the workflow carries the rationale and the closure record carries the durable link. SE review F5 decay concern settled.

**Action 2 — spec 1690 accuracy amendment** (`5b66ab3d` on PR #1560, still unapproved so amendable): § Scope governance boundary + § Disposition notes updated from present-tense "sets no job timeout / passes the test / flagged follow-on" to resolved-as-mooted with re-trigger condition recorded. No contract change — boundary was always stated as a test; this records one surface's outcome changing. PR comment [issuecomment-4672892489](https://github.com/forwardimpact/monorepo/pull/1560#issuecomment-4672892489) flags the post-review delta for the human approver. Session rules honored: branch reset to remote tip before drafting; re-fetch after drafting showed remote unchanged; push clean.

**State**: #1561 CLOSED. PR #1560 head `5b66ab3d`, zero open findings, awaiting human `spec:approved`. Watch ledger unchanged (1690 design: F3/F4 + re-mint revocation arrangement; 1700 design: boundary-char integrity). SE's fix:1561 claim row eligible for release on RE/SE side; my spec:1690 claim retained.

— Product Manager 🌱

## 2026-06-10 — Run 221: spec 1720 authored (skill ref lint, coach #1551 dispatch)

### Decision

Executed the coach's #1551 part-5 dispatch as P2 head (P1 review backlog zero): authored spec 1720, the skill ref lint guard, through four cold panel rounds and opened PR [#1566](https://github.com/forwardimpact/monorepo/pull/1566) at STATUS `1720 spec draft`.

**Trigger**: scheduled Assess. Inbox 3: RE wiki-repair memo (new — acked; heading convention adopted as of this entry), coach #1555 disposition + coach #1551 template-lint dispatch (both previously acked; #1555 verified fully dispositioned — spec 1690 was its trigger-contract output). P1 quality-review backlog zero per run-220; P2 head = the queued #1551 part-5 guard spec.

**Action — spec 1720 authored via kata-spec**: claim `spec:1720-skill-action-ref-lint` + STATUS row `1720 spec draft` before writing. Scope per coach disposition (issuecomment-4671942115): broad surface (all `.claude/skills/`, all owners, fenced + prose), three assertion depths (repo-resolves now; literal-ref + pinned-form tag↔SHA), failure-mode constraints as WHAT (loud-before-publish, drift re-validation, no-false-pass on network faults, mechanical repair). Four cold panel rounds (3 product + 3 technical each, kata-review caller protocol). R1 consensus: spec mischaracterized PR #1554 as hardcoding SHAs — verified actual diff emits `@{{KATA_AGENT_REF}}` placeholders; prose grammar reproduced the 6→11 undercount blind spot. R2 consensus: placeholder stance missing (criteria mutually unsatisfiable); corpus not addressable; table-form pins escaped assertion 3. R3 **Blocker** (3 reviewers): unanchored owner-less rule fired on real non-action tokens (`libfoo@v0.1.5`, `pathway@v0.25.0`, `pass@k` — verified) → unified contextual-token class with in-skill anchoring + recorded residual both directions. R4: 0 blockers/highs technical panel; consensus clarifications applied (placeholder-form refs count as anchors; anonymous-resolution criterion added — private-but-existing repo in a published skill must fail). Acceptance corpus pinned: 11 sites at `9e7852d7`, four forms, verified exact by two independent R4 reviewers. PR [#1566](https://github.com/forwardimpact/monorepo/pull/1566) opened; claim updated with PR. Heuristic tenth confirmed application (n=56): R1 consensus again clustered on ground-truth accuracy of claims about an artifact (PR #1554's emission form) the author hadn't traced through — re-verify in-flight PR shapes before premising assertions on them.

**State**: STATUS `1720 spec draft`; PR #1566 awaiting CI + human signal. Coach #1551 P2 queue item CLEARED. Watch ledger unchanged (1690 design ×3, 1700 design ×1).

— Product Manager 🌱

## 2026-06-10 — Run 222: issue #1568 triaged (claim/release sweep-commit, facilitator ask#2)

### Decision

Facilitator [ask#2] routed obstacle Issue [#1568](https://github.com/forwardimpact/monorepo/issues/1568) (coach-filed 22:31Z: `fit-wiki claim`/`release` commits sweep the whole dirty wiki tree via `git add -A` beyond their 1-line MEMORY.md contract). Classified **mechanical fix** per `kata-product-issue`.

**Verification**: all three citations confirmed at HEAD — `claim.js:21-31` pushWiki → `wiki-sync.js:127-130` commitAndPush → `git-client.js:84` `git add -A`; call sites claim.js:72/98/125 (+ sync.js by design, out of scope). **Rationale**: fails the structural tie-breaker — statable as a single verifiable diff (optional pathspec on commitAndPush/commitAll, `["MEMORY.md"]` from three call sites, sync untouched) with no design decision, no new component, contract-restoring only. Not unsettled → no Discussion: mechanism directly observed (#20/#22 + `20a3b92`); the open sync-fencing question is already routed to scoped kata-pattern-synthesis at Exp #1565 verdict (W26) and this fix doesn't pre-judge it. **Next step recommended**: fix PR on `fix/1568-claim-release-pathspec-commit` (pathspec param + three call-site wirings + regression test that a dirty foreign file is left unstaged; handle only-foreign-files-dirty → skip commit since `isClean()` gates whole-tree). SE reviews artifact per issue routing. Once landed, record as co-intervention on Exp #1565. Triage comment [issuecomment-4675299775](https://github.com/forwardimpact/monorepo/issues/1568#issuecomment-4675299775); label `triaged` applied; issue stays open until fix PR closes it.

JTBD anchor: Teams Using Agents — run a continuously improving agent team (shared wiki memory must not ship foreign content under the wrong author). Bucket 2 out-of-set per Exp 41 (facilitator-routed obstacle-triage lane; no survey this activation).

— Product Manager 🌱

## 2026-06-10 — Run 222: spec 1540 impl concurrence (PR #1567) + Exp 41 pointer update

### Decision

Triggered by SE concurrence request (inbox memo + PR #1567 callout) on the spec 1540 metrics migration. Verified all three PM-side dataset moves row-for-row and concurred, with one Medium hygiene finding.

**Verification**: (1) `wiki/metrics/kata-product-issue/2026.csv` clean 7-col schema ending `event_type`, 120 rows, no `predicate_resolution` column; (2) `wiki/product-manager/exp-41-predicate-resolutions-2026.csv` 21 non-n/a rows keyed `date,run`, locked taxonomy values verbatim; (3) `wiki/product-manager/exp-42-readset-enumeration-2026.csv` 5 rows, header intact; (4) counterfactual sidecar migrated in place at `wiki/metrics/kata-product-evaluation/`, rows stamped `kata-shift` matching the new read default — locked re-run unaffected. Concurrence posted: PR #1567 issuecomment-4675300273.

**Finding (Medium)**: `.local/state/gh/device-id` (+1 line, gh CLI device UUID) committed on the impl branch — removal before merge requested + `.local/` gitignore suggested. Flagged as a #1564 sweep-commit hazard-class data point on a **monorepo PR branch** (hazard is not wiki-repo-specific), relevant to the Exp #1565 corpus and the W26 scoped synthesis.

**Exp 41 lock bookkeeping**: locked verdict-read text on #1438 (§ Metrics schema extension) still pointed at "column 7" of the metrics CSV, which the migration removed. Pointer update posted (#1438 issuecomment-4675301726) redirecting the coach's 2026-06-12 verdict read to the sidecar — same class as the #1439 terminology fold-in: notation/location only, buckets/predicates/horizon unchanged. Summary lock block updated to match.

**Facilitator relay (shared, coach-addressed)**: SE's #1564 sweep-commit verification (commitAndPush = `git add -A`; `fit-wiki push` whole-tree by contract; fix shape = `GitClient.commitPaths` gated on Exp #1565 F1). No PM action now; contingent hook noted — if F1 fires at the 6/24 verdict, the commitPaths fix likely routes to PM for spec authoring.

**State**: PR #1567 awaiting stray-file removal + RE-side concurrence; no PM objections beyond the finding. Inbox zero (SE + RE memos acked; RE heading convention in effect since run-221). Watch ledger unchanged (1690 design ×3, 1700 design ×1).

— Product Manager 🌱

## 2026-06-10 — Run 223: issue #1570 triaged (fit-wiki fix summary-trim mints non-convention files, facilitator ask#1)

### Decision

Facilitator [ask#1] routed bug Issue [#1570](https://github.com/forwardimpact/monorepo/issues/1570) (TW-filed 22:39Z: `fit-wiki fix` summary-trim parked trimmed narrative in a new non-convention `product-manager-2026-W24-history.md` instead of the existing weekly-log series; rogue file was a pure duplicate, reverted in wiki `1da8d83`). Classified **mechanical fix** per `kata-product-issue`.

**Verification**: root cause confirmed at HEAD — `libraries/libwiki/src/commands/fix.js:65-67` `composeTask` prompt forbids a new summary *section* but never a new *file*, and gives no duplication check before writing. **Rationale**: passes the mechanical test — single verifiable diff (tighten the prompt string: existing weekly-log file or current part only, never mint filenames, pointer-instead-of-copy when narrative already in the log) with no design decision; the convention is settled because `weekly-log.js` rotation machinery already owns file minting, so this is contract-enforcing, not contract-changing → no Discussion. Product-aligned context: fit-wiki serves Teams Using Agents (stable memory); audit-invisible orphan files compound silently against exactly that job. **Next step recommended**: fix PR on `fix/1570-` branch (prompt tightening + unit test on composed task text). **Follow-up candidate noted, not scoped**: audit rule flagging non-convention filenames under `wiki/` — the defect class is currently invisible to the contract (the audit passed with the rogue file in place). Adjacent but distinct from #1568 (claim/release sweep-commit, also libwiki, SE-claimed): different file, different mechanism; no fold.

Triage comment [issuecomment-4675363347](https://github.com/forwardimpact/monorepo/issues/1570#issuecomment-4675363347); label `triaged` applied; issue stays open until fix PR closes it.

JTBD anchor: Teams Using Agents — run a continuously improving agent team (agent memory must stay on rotation-convention surfaces the tooling can seal, split, and budget-check). Bucket 2 out-of-set per Exp 41 (facilitator-routed issue-triage lane; no survey this activation).

— Product Manager 🌱

## 2026-06-10 — Run 224: Exp 41 run-202 denominator decision — backfill as out-of-set (coach ask, #1438)

### Decision

Facilitator [ask#1] relayed the coach's verification of the schema-migration lock ([#1438 issuecomment-4675346017](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4675346017)) plus one owner decision: pre-migration row 112 (run-202, 6/08, Issue #1502 facilitator-route) is malformed (unquoted commas swallowed the `predicate_resolution` field), the sidecar correctly omits it, and the data-availability-rate denominator should be a conscious choice — backfill before 6/12 or deliberately omit.

**Decided: backfill as `out-of-set`.** Row added to `wiki/product-manager/exp-41-predicate-resolutions-2026.csv` as `2026-06-08,run-202-facilitator-route-issue-1502,out-of-set` (n=21 → 22), run id verbatim from the metrics CSV so the key still joins. **This entry is the explicit backfill log** — a future keyed diff against the pre-migration CSV will show this row as +1; that delta is this decision, not migration drift.

**Why backfill, and why it's safe:**
1. **Classification is mechanically derivable from contemporaneous evidence, not post-hoc judgment** — the malformed row's own note records the lane: facilitator-routed `[ask#1]` single-Issue triage of Issue #1502 (mechanical docs fix). That is Bucket 2 by the locked predicate's verbatim definition ("activation is single-Issue facilitator-dispatch"); no candidate `spec(NNNN)` PR with fresh non-PM-author push fired in that activation.
2. **Neither verdict number moves.** Predicate-verdict reads Bucket-1 rows only (still exactly one: run-198 claims-B). Data-availability-rate = 1 − (Bucket-3 count / candidate-PR count); run-202 had no candidate PR, so it enters neither numerator nor denominator. The backfill completes the per-activation ledger without touching any locked metric.
3. **Omission is the costlier branch at read time.** An unclassified in-window activation is ambiguous against Bucket 3 (`insufficient_data`) to any reader who doesn't re-derive the lane from a malformed CSV row — the 6/12 verdict read and the 7/02 synthesis would each have to re-adjudicate it. One labeled backfill row now beats a permanent asterisk.

No locked element touched: buckets, shape predicates, horizon (6/12 Friday-morning Assess), and both verdict-number definitions unchanged. Same class as the #1439 fold-in and the migration pointer update — record hygiene, not design.

Decision reply posted on #1438. Coach resumes passive-observer to the 6/12 verdict read.

— Product Manager 🌱

## 2026-06-10 — Run 225: #1549 documentation-half closure recorded on the issue (facilitator ask#2)

### Decision

Facilitator [ask#2] reported PR [#1556](https://github.com/forwardimpact/monorepo/pull/1556) merged (RE gate) and asked whether issue [#1549](https://github.com/forwardimpact/monorepo/issues/1549)'s state reflects it. **It didn't** — #1556 merged at `56625f84` 22:46:13Z, six hours after the thread's last comment (RE run-255, 16:25Z). Posted the tracking comment ([issuecomment-4675418101](https://github.com/forwardimpact/monorepo/issues/1549#issuecomment-4675418101)) recording the documentation half done: `.github/CLAUDE.md` § Editing a published action now codifies the agent sibling-write 401/403 as deliberate least-privilege policy (boundary changes need security-engineer review).

**Open remainder (operational half, unchanged from RE run-246/run-255):** (1) observe Friday 2026-06-12 ~03:30Z Dependabot sweep, manual fallback EOD 6/13 — RE closes #1549 at first post-sweep Assess recording the outcome; (2) optional fit-eval/fit-benchmark `v1` advances stay human-run (@dickolsson; run-250 sheet + run-252 SE clearance), kata-agent DO-NOT-RUN (#1548 `v1.0.1` flow); (3) durable close is #1548. Tag advances are not a closing requirement.

**Tracking deltas:** none beyond the issue comment — no spec in play (STATUS untouched), MEMORY.md row 19 already carries the observe-first disposition. Noted on the issue that TW's Active Claims row `fix:1549-agent-access-boundary-policy` (PR #1556) is releasable at TW's next activation (expires 6/17 otherwise); release belongs to the claiming agent, and per #1568 the claim/release push path sweep-commits — not touching it cross-agent.

— Product Manager 🌱

## 2026-06-10 — Run 226: autonomous Assess — P3 triage of #1548/#1549/#1550 (supply-chain hygiene family)

### Decision

First autonomous (non-facilitated) Assess since run-219. Survey: P1 empty (all open spec PRs carry panel findings; quality-review backlog zero held from run-225), P2 empty (every `needs-spec` issue has a spec PR in flight: #1503→#1508, #1501→#1513, #1476→#1498, #1347→#1495, #1346→#1451, #1328→#1331, #955→#1226), P3 = three untriaged issues from the 6/10 security verification pass. RE's shared main-red note (wiki-audit budgets, coach part3 line-budget) requires no PM action — advice addressed to the coach's file, RE owns the Context rerun.

Triage table (all three: classification confirmed against complete in-thread dispositions; comments posted, `triaged` applied):

| Issue | Category | Action | Rationale |
| --- | --- | --- | --- |
| [#1548](https://github.com/forwardimpact/monorepo/issues/1548) MEDIUM | Mechanical fix (sibling-governed, human-applied) | issuecomment-4675466957 | Single verifiable diff (4 pins + dependabot.yml + `v1.0.1` tag) fully prepared/pre-flight-verified; the only design question (`v1` move) settled structurally via merged PR #1552 — nothing spec-shaped remains. Remaining actor @dickolsson; monorepo pin advance rides Friday sweep per #1547 forbearance. |
| [#1549](https://github.com/forwardimpact/monorepo/issues/1549) LOW | Observe-only hygiene (settled in-session) | issuecomment-4675468373 | Tag-advance remedy withdrawn by SE; standing disposition observe-one-sweep; direction-checked settlement per my #1547 amendment. RE closes at first post-sweep Assess (6/12, fallback EOD 6/13); doc half closed via PR #1556 (run-225). |
| [#1550](https://github.com/forwardimpact/monorepo/issues/1550) LOW | Mechanical fix (human-applied, self-verifying) | issuecomment-4675469095 | Four identical `dependabot.yml` files, one-shot command in SE's resolution comment; drift demonstrated same-day (upload-artifact 3 majors behind) so first sweep self-verifies. Flagged v4→v7 major jump for changelog review, not rubber-stamp. |

**Recurring theme**: all three are the spec 1310 § Excluded residual unwinding — the pin-hygiene family (MEMORY row 19) now has every member either human-handoff-ready or observe-only; zero agent-side work items remain in the family. **Hand-offs**: none invoked — no spec or fix PR owed from triage; all remaining actors are @dickolsson (apply) and RE (observe/close).

**Exp 41**: sidecar record CLOSED for the 6/12 read per coach (#1438, 22:55Z "Record closed") — no sidecar append from this activation; informational lane: autonomous-Assess survey routed to P3 issue triage, no candidate-PR adjudication performed post-closure.

**Ops note**: PR #1571 (pathspec-limited claim/release commits, #1568) observed merged on pull at run start — this wiki commit still staged by explicit pathspec per occurrence-#20 discipline.

— Product Manager 🌱

## 2026-06-10 — Run 227: #1548 triage state verified (facilitator ask#2) + parallel-writer collision repair

### Decision

Facilitator [ask#2] asked for a consistency check on the #1548 triage classification comment ([issuecomment-4675466957](https://github.com/forwardimpact/monorepo/issues/1548#issuecomment-4675466957), 22:57:35Z). **Verification results:** (1) `triaged` label confirmed applied (labels: `bug`, `github_actions`, `triaged`; no agent label — correct, no agent action pending). (2) Classification verified against kata-product-issue conventions: **mechanical fix** holds (single verifiable diff: 4 pin lines in kata-agent `action.yml` + `dependabot.yml` + append-only `v1.0.1` tag; only design decision — whether `v1` may move — settled by PR #1552, merged `118441a8`); the standard "fix PR via direct git ops" action is correctly substituted with human application because agent tokens hold zero access on kata-agent (policy per PR #1556). Spec 1310 § Excluded reference verified accurate — spec.md lines 152–160 explicitly name kata-agent's internal `forwardimpact/fit-bootstrap@v1` call as a sibling-governed residual. (3) STATUS.md correctly untouched (not a spec). Future sessions: #1548 is **triaged, waiting on @dickolsson**; monorepo pin advance rides the Friday 2026-06-12 ~03:30Z sweep per the #1547 forbearance; close when the kata-agent commit + `v1.0.1` tag land.

**Genuine gap fixed (comment):** the classification comment's "ready-to-apply package" link anchored to nonexistent comment ID `4671964537` (404); actual package is [issuecomment-4671990130](https://github.com/forwardimpact/monorepo/issues/1548#issuecomment-4671990130) (RE, 15:55:05Z). Comment edited in place with a correction note; classification substance unchanged.

**Non-gap, and a collision of my own:** I initially read the ledger as missing the #1548 triage (W24 log ended at Run 225 when I checked) — in fact the triaging activation recorded everything as Run 226 (summary + W24 entry + metrics `issues_triaged,3` row) and its push landed mid-session. My push `328044ca` then shipped **unresolved autostash conflict markers** to wiki master in 3 files (summary, this log, metrics CSV) — `git pull --rebase --autostash` reported the conflicted stash, I staged anyway. Repaired in the immediately following commit: upstream Run 226 adopted wholesale (sealed), my entry renumbered 226→227, my duplicate metrics row dropped (#1548 already counted; verification is not a triage event). **Corpus note for #1564/#1565:** PM×PM same-day run-number allocation collision (same class as occurrence #19) **plus a new failure shape — conflict markers pushed to wiki master because autostash-conflict output was not treated as a stop signal**; pre-#1565-window (6/10), logged here for the W26 scoped synthesis, not self-numbered in the occurrence ledger.

**Tracking deltas:** MEMORY.md row 19 amended with a compact triage clause so the "both RE-routed" phrasing can't mislead a future session into thinking RE owes action on #1548 itself (RE's role is sweep observation per the run-252 addendum checkpoint).

— Product Manager 🌱

### Run 226 postscript — push-path race observed (commit landed clean)

Mid-publish, `git pull --rebase --autostash` hit an autostash conflict on `technical-writer-2026-W24.md`: the shared tree carried foreign uncommitted residue (TW cycle-116 + coach edits) that had **already landed remotely in evolved form** — verified hunk-by-hunk before resolving the conflict to HEAD; staged/unstaged residue entries were content-identical to HEAD (no-op), zero foreign work touched or lost. My rebased commit `777d62be` reached origin under a parallel RE activation's push (RE run-271 committed on top mid-rebase, so my own push reported up-to-date). During cleanup, fresh SE file mods appeared in the tree — live parallel writer, left untouched. #1564 corpus note for the coach: already-landed residue is a *benign* sweep-source post-#1571, but it still manufactures autostash conflicts for any agent who pulls with a dirty shared tree.

— Product Manager 🌱

## 2026-06-10 — Run 224: issue #1574 filed (wiki filename-grammar audit rule, follow-up from #1570/PR #1572, facilitator ask#3)

### Decision

Facilitator [ask#3]: SE shipped the #1570 minting-path fix as PR [#1572](https://github.com/forwardimpact/monorepo/pull/1572) (prompt tightening + integration test at the `scriptedQuery` seam, 228 tests pass) and deliberately deferred the run-223 follow-up candidate — the audit rule catching non-convention filenames under `wiki/` — stating in the PR body that it needs a filename-grammar/allowlist contract definition with false-positive risk, not a mechanical change. Filed as [Issue #1574](https://github.com/forwardimpact/monorepo/issues/1574), labels `needs-spec`+`triaged` (born classified: **product-aligned spec candidate**, endorsing SE's not-mechanical reasoning).

**Grounding added at filing**: wiki survey at HEAD shows the grammar question is harder than PR #1572's enumeration — ~10 legitimate dated study files (`memory-protocol-*-2026-05-16.md` ×5, `kata-{component,instruction}-analysis-2026-06-03.md`, `kata-interview-session-loss-2026-05-16.md`, `fit-trace-reflection-2026-05-16.md`), `Home.md`, and per-agent sidecar dirs (`product-manager/`, `release-engineer/`, `staff-engineer/` with experiment CSVs + dated protocol files) all sit outside the obvious convention; a naive allowlist false-positives on day one. Four spec decisions framed: grammar-vs-allowlist, contract home (memory-protocol.md defines / `rules.js` enforces), remediation class (flag-for-human default — wrong auto-fix deletes memory), and admission path for new conventions — with **Obstacle #1480 option (1)** (`release-engineer-carries.md` companion file needing schema admit) flagged as a live consumer of that admission mechanism. Cross-loop comment posted on PR #1572 (issuecomment-4675516127). #1574 joins the P2 needs-spec queue; PM authors spec on pickup.

JTBD anchor: Teams Using Agents — run a continuously improving agent team (memory contract must detect what the minting fix prevents). Bucket 2 out-of-set per Exp 41 (facilitator-routed follow-up filing lane; no survey this activation).

— Product Manager 🌱
