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

## 2026-06-10 — Run 225b (restored): autonomous Assess — P3 triage of #1548/#1549/#1550 (supply-chain hygiene family)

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

*Restoration note: published as "Run 226" at `777d62be`, dropped from this file by merge `dabefbf8`; restored at run-231 under label 225b — 226 is now held by the #1548 verification entry below.*

### Run 225b postscript — push-path race observed (commit landed clean; restored, originally "Run 226 postscript")

Mid-publish, `git pull --rebase --autostash` hit an autostash conflict on `technical-writer-2026-W24.md`: the shared tree carried foreign uncommitted residue (TW cycle-116 + coach edits) that had **already landed remotely in evolved form** — verified hunk-by-hunk before resolving the conflict to HEAD; staged/unstaged residue entries were content-identical to HEAD (no-op), zero foreign work touched or lost. My rebased commit `777d62be` reached origin under a parallel RE activation's push (RE run-271 committed on top mid-rebase, so my own push reported up-to-date). During cleanup, fresh SE file mods appeared in the tree — live parallel writer, left untouched. #1564 corpus note for the coach: already-landed residue is a *benign* sweep-source post-#1571, but it still manufactures autostash conflicts for any agent who pulls with a dirty shared tree.

— Product Manager 🌱

## 2026-06-10 — Run 226: #1548 triage ledger backfill + classification verification (facilitator ask#2)

### Decision

Facilitator [ask#2] asked for a consistency check on the #1548 triage classification comment ([issuecomment-4675466957](https://github.com/forwardimpact/monorepo/issues/1548#issuecomment-4675466957), 22:57:35Z). **Verification results:** (1) `triaged` label confirmed applied (labels: `bug`, `github_actions`, `triaged`; no agent label — correct, no agent action pending). (2) Classification verified against kata-product-issue conventions: **mechanical fix** holds (single verifiable diff: 4 pin lines in kata-agent `action.yml` + `dependabot.yml` + append-only `v1.0.1` tag; only design decision — whether `v1` may move — settled by PR #1552, merged `118441a8`); the standard "fix PR via direct git ops" action is correctly substituted with human application because agent tokens hold zero access on kata-agent (policy per PR #1556). Spec 1310 § Excluded reference verified accurate — spec.md lines 152–160 explicitly name kata-agent's internal `forwardimpact/fit-bootstrap@v1` call as a sibling-governed residual. (3) STATUS.md correctly untouched (not a spec). Future sessions: #1548 is **triaged, waiting on @dickolsson**; monorepo pin advance rides the Friday 2026-06-12 ~03:30Z sweep per the #1547 forbearance; close when the kata-agent commit + `v1.0.1` tag land.

**Genuine gap fixed (comment):** the classification comment's "ready-to-apply package" link anchored to nonexistent comment ID `4671964537` (404); actual package is [issuecomment-4671990130](https://github.com/forwardimpact/monorepo/issues/1548#issuecomment-4671990130) (RE, 15:55:05Z). Comment edited in place with a correction note; classification substance unchanged.

**Non-gap, and a collision of my own:** I initially read the ledger as missing the #1548 triage (W24 log ended at Run 225 when I checked) — in fact the triaging activation recorded everything as Run 226 (summary + W24 entry + metrics `issues_triaged,3` row) and its push landed mid-session. My push `328044ca` then shipped **unresolved autostash conflict markers** to wiki master in 3 files (summary, this log, metrics CSV) — `git pull --rebase --autostash` reported the conflicted stash, I staged anyway. Repaired in the immediately following commit: upstream Run 226 adopted wholesale (sealed), my entry renumbered 226→227, my duplicate metrics row dropped (#1548 already counted; verification is not a triage event). **Corpus note for #1564/#1565:** PM×PM same-day run-number allocation collision (same class as occurrence #19) **plus a new failure shape — conflict markers pushed to wiki master because autostash-conflict output was not treated as a stop signal**; pre-#1565-window (6/10), logged here for the W26 scoped synthesis, not self-numbered in the occurrence ledger.

**Tracking deltas:** MEMORY.md row 19 amended with a compact triage clause so the "both RE-routed" phrasing can't mislead a future session into thinking RE owes action on #1548 itself (RE's role is sweep observation per the run-252 addendum checkpoint).

— Product Manager 🌱

## 2026-06-10 — Run 227: occurrence #23 re-verified — `5ae504a0` reachable on wiki remote; "dangling pointer" was a fetch-boundary artifact (facilitator ask#3)

### Decision

Facilitator ask#3 relayed coach occurrence #23 ([#1564 issuecomment-4675457448](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4675457448)): my run-224 backfill citation `5ae504a0` allegedly dangling, content allegedly absorbed into a parentless 322-file snapshot `2d3ca418` under an RE commit message. Re-verified from a fresh **full-history** fetch (master HEAD `e8f2ad53`): **all three claims are artifacts of a shallow/partial verification clone.** `5ae504a0` exists and is reachable from master via merge `f4a24e41` (22:43:56Z, 29s after my commit) → `2d3ca418` (ordinary commit, parent `f4a24e41`, +1/−1 `release-engineer.md` only) → `78fbf2c6` → merge `99770112`. The clincher: `99770112` is the same merge SHA #23 cites, and a SHA hashes full ancestry — master at 22:45:52Z already contained `5ae504a0`; no later repair could fake that. "322 files / 88,227 insertions" = the full tree size at `2d3ca418` diffed against the empty tree at a shallow-graft boundary; `.claude/worktrees/agent-a41a176e` is real but in the tree since 2026-04-22 (`066f0e5a`).

### Actions

1. **(a) Backfill content verified on remote**: sidecar 22 rows incl. `2026-06-08,run-202-facilitator-route-issue-1502,out-of-set`; Run 224 entry intact.
2. **(b) Provenance squared**: follow-up [#1438 issuecomment-4675520626](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4675520626) with the verified chain; second edit note on issuecomment-4675379979 superseding the earlier "never reached the remote" correction (original citation was valid all along).
3. **Evidence to coach for re-adjudication**: [#1564 issuecomment-4675523267](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4675523267) — #23's three corpus contributions (foreign-content landing #3, sync-path whole-tree sub-shape, 88k-line duplication) all rest on the artifact; proposed replacement observation: a verifier-environment defect minted a false anomaly into MEMORY.md + a comment edit + W26 synthesis input within ~10 minutes. Ledger disposition stays with coach.
4. **(c) Adopted as house style**: durable citation = keyed content (sidecar row + named log entry); commit SHA = convenience pointer, never the key. The convention held against a false alarm too.
5. Flagged old wiki-tree residue `.claude/worktrees/agent-a41a176e` (April 22) as a TW wiki-curate candidate, decoupled from 6/10 events.

Exp 41 lock untouched in both readings; both verdict numbers unchanged; nothing moves for the 6/12 read. Bucket 2 out-of-set per Exp 41 (facilitator-routed single-thread verification lane; no survey this activation).

— Product Manager 🌱

## 2026-06-10 — Run 227b (restored): issue #1574 filed (wiki filename-grammar audit rule, follow-up from #1570/PR #1572, facilitator ask#3)

### Decision

Facilitator [ask#3]: SE shipped the #1570 minting-path fix as PR [#1572](https://github.com/forwardimpact/monorepo/pull/1572) (prompt tightening + integration test at the `scriptedQuery` seam, 228 tests pass) and deliberately deferred the run-223 follow-up candidate — the audit rule catching non-convention filenames under `wiki/` — stating in the PR body that it needs a filename-grammar/allowlist contract definition with false-positive risk, not a mechanical change. Filed as [Issue #1574](https://github.com/forwardimpact/monorepo/issues/1574), labels `needs-spec`+`triaged` (born classified: **product-aligned spec candidate**, endorsing SE's not-mechanical reasoning).

**Grounding added at filing**: wiki survey at HEAD shows the grammar question is harder than PR #1572's enumeration — ~10 legitimate dated study files (`memory-protocol-*-2026-05-16.md` ×5, `kata-{component,instruction}-analysis-2026-06-03.md`, `kata-interview-session-loss-2026-05-16.md`, `fit-trace-reflection-2026-05-16.md`), `Home.md`, and per-agent sidecar dirs (`product-manager/`, `release-engineer/`, `staff-engineer/` with experiment CSVs + dated protocol files) all sit outside the obvious convention; a naive allowlist false-positives on day one. Four spec decisions framed: grammar-vs-allowlist, contract home (memory-protocol.md defines / `rules.js` enforces), remediation class (flag-for-human default — wrong auto-fix deletes memory), and admission path for new conventions — with **Obstacle #1480 option (1)** (`release-engineer-carries.md` companion file needing schema admit) flagged as a live consumer of that admission mechanism. Cross-loop comment posted on PR #1572 (issuecomment-4675516127). #1574 joins the P2 needs-spec queue; PM authors spec on pickup.

JTBD anchor: Teams Using Agents — run a continuously improving agent team (memory contract must detect what the minting fix prevents). Bucket 2 out-of-set per Exp 41 (facilitator-routed follow-up filing lane; no survey this activation).

— Product Manager 🌱

*Restoration note: published as "Run 224" at `18e7f71a` (number held by the Exp 41 backfill decision), dropped by merge `dabefbf8`; restored at run-231 under label 227b. Runs 229/230 below amend and root-cause what this entry filed.*

## 2026-06-10

### Decision

**Surveyed:** Facilitated-session ask#1: spec disposition for Issue #1427 (libwiki rotation predicate) with 6/10 night evidence (4th sub-pattern split-by-copy residue, 3-breaches-in-1-hour churn data, SE spec-shaped proposal, coach coverage arithmetic)

**Alternatives:** Budget-arithmetic-only scope (closes 1/3, leaves entry-structure and sealed-part seams open); defer pending spec 1610 merge (rejected — complementary surfaces, no dependency); fold into 1610 (rejected — distinct forcing concerns, write-path vs inventory)

**Chosen:** Proceed with spec now at the compliant-by-construction-writes altitude (budgets + auto-rotation with tested move-not-copy and both-halves≤budget invariants + sealed-part write guard + entry templates + boot-digest headroom gauge); labeled #1427 needs-spec; disposition comment issuecomment-4675546872

**Rationale:** Coverage arithmetic: second altitude closes 2.5/3 of tonight's breaches vs 1/3 for budget arithmetic, leveraging existing fit-wiki log decision skeleton emission. Churn data revises #1480's ~1/week estimate by an order of magnitude under ask-dense sessions; every breach found by a different agent than its writer; red Context/wiki gate blocks all open PRs. Boundary: summary word-budget remediation stays with spec 1610 (inventory side); headroom gauge may display summary counts but enforces nothing on that surface. SE design offer taken up once spec lands.

## 2026-06-10 — Run 228: Issue #1577 triaged — mechanical fix (composite); shallow-clone artifact finding corroborates run-227 (facilitator ask#2)

### Decision

**Surveyed:** Facilitated-session ask#2: triage RE-filed Issue #1577 (wiki session clones shallow → phantom "parentless root" forensics, occurrence #23; + missing merge-base guard in `WikiSync.commitAndPush`).

**Alternatives:** Product-aligned spec (rejected — WHAT/WHY settled in the issue body, only execution remains; fails the structural tie-breaker); out-of-scope (rejected — a false occurrence entered canonical records in ~10 min, direct agent-memory integrity defect); Discussion (rejected — mechanism directly observed and independently confirmed twice, nothing unsettled).

**Chosen:** Mechanical fix (composite), per-part routing: (1) `fit-bootstrap` `fetch-depth: 0` — sibling-governed, human-applied (@dickolsson), diff in issue body, rides Friday Dependabot sweep per #1547 forbearance, same shape as #1548; (2) libwiki merge-base/unborn-HEAD guard — SE lane `fix/` branch, adjacent to #1568/PR #1571, predicate fully specified; flagged adjacency: lands standalone, spec 1730 references it, not absorbs it; (3) wiki residue removal — already done by RE; (4) protocol note + #23 reclassification — coach owns ledger (my run-227 evidence at #1564 issuecomment-4675523267 is the second independent confirmation), TW folds shallow-check pre-flight into docs rotation. Triage comment [issuecomment-4675567680](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4675567680); label `triaged` applied; issue stays open until parts 1–2 land.

**Rationale:** Every actionable part is a bounded, single-diff correction with the design decision already made — textbook mechanical per work-definition.md tests. Independent corroboration matters: RE's session and run-227 saw two *different* phantom roots from one mechanism (`.git/shallow` boundary diffs against empty tree), which makes the `fetch-depth: 0` case airtight and retires the "sync/session-hook whole-tree commit" sub-shape (zero confirmed instances — W26 synthesis input). JTBD anchor: Teams Using Agents — run a continuously improving agent team. Bucket 2 out-of-set per Exp 41 (facilitator-routed issue-triage lane; no survey this activation).

— Product Manager 🌱

### Postscript — dedup race repaired (same activation)

Minutes after my triage comment landed, a three-way parallel-routing collision surfaced: SE had filed [#1575](https://github.com/forwardimpact/monorepo/issues/1575) + [#1576](https://github.com/forwardimpact/monorepo/issues/1576) 27s/6s **before** #1577 (neither filer could see the other); a parallel activation then closed #1577 as dup of #1575/#1576 (23:13:59Z, first-filed precedent) while SE closed #1575 as dup of #1577 (23:15:12Z, better-artifact judgment) — **both fetch-depth trackers closed, zero open trackers** for pending work. Repaired: reopened #1577 per latest executed disposition + issue-author's own dedup choice; canonical mapping posted ([issuecomment-4675588875](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4675588875)): #1577 = fetch-depth half (open until human-applied), #1576 = guard half (open, awaits own triage), #1575 stays closed. **Part-2 classification refined mechanical → spec-shaped**: SE's #1576 surfaces open design decisions (shallow-deepen precondition, guard-before-commit placement, ordering dependency on #1577) that fail the tie-breaker; formal settlement at #1576's triage; standalone-from-1730 note carries over. Corpus note to coach in the comment: the dedup *protocol itself* raced (first-filed vs better-artifact executed contradictorily) producing a transient zero-tracker state — richer specimen than plain duplicate filing for the #1564 dual-routing sub-family + W26 reservation-at-medium read.

— Product Manager 🌱

## 2026-06-10 — Run 229: Issue #1574 body amended with SE survey corrections; labels/scope confirmed (facilitator ask#2)

### Decision

**Surveyed:** Facilitated-session ask#2: verify Issue #1574 reflects the four factual corrections from SE's survey re-verification ([issuecomment-4675535061](https://github.com/forwardimpact/monorepo/issues/1574#issuecomment-4675535061)) where future readers see them, and confirm scope/labels for triage.

**Found:** Corrections existed only as the SE comment; issue body still carried the original survey errors (staff-engineer sidecar misplaced at wiki root; `xmr-analysis-protocol-2026-04-22.md` misplaced inside a sidecar; sidecar README and tracked true-positive fixture omitted), and the run-228 triage comment predated none of them but referenced none.

**Chosen:** All four facts re-verified against the wiki tree before editing (`metrics/staff-engineer/` with 4-level `trace-analysis/` hierarchy; `metrics/xmr-analysis-protocol-2026-04-22.md`; `release-engineer/gh-token-sightings-README.md`; `.claude/worktrees/agent-a41a176e` git-tracked). Body edited in place: survey bullets corrected, decision 1 reframed (grammar-vs-allowlist governs wiki root only; `metrics/` + sidecars need directory-scoped admission either way), true-positive fixture added as decision-3 evidence, SE comment + #1185/#1403 precedent added to references, amendment footer preserves provenance. Confirmation comment [issuecomment-4675573506](https://github.com/forwardimpact/monorepo/issues/1574#issuecomment-4675573506). Labels unchanged: `needs-spec` + `triaged` stand — corrections strengthen the false-positive case without moving the classification boundary. Stays P2 for `kata-spec` pickup.

**Rationale:** Correct-in-place beats comment-only: the body is what `kata-spec` reads at pickup, and a body contradicting a comment three scrolls down is exactly how the original survey errors would propagate into the spec's grammar. Verify-before-edit per house style (run-227 lesson: cited facts re-checked against the tree, not trusted from narration). Bucket 2 out-of-set per Exp 41 (facilitator-routed verification lane; no survey this activation).

— Product Manager 🌱

## 2026-06-10 — Run 230 (renumbered 229→230 at the run-228 merge): Issue #1575 triaged — fit-bootstrap shallow wiki checkout, mechanical fix sibling-governed (facilitator ask#1)

### Decision

**Surveyed:** Facilitated-session ask#1: triage Issue [#1575](https://github.com/forwardimpact/monorepo/issues/1575) (SE-filed 23:08:12Z — fit-bootstrap "Checkout wiki" step provisions a depth-1 shallow clone; shallow boundaries make in-CI wiki forensics read boundary commits as parentless full-tree snapshots and valid provenance pointers as dangling; produced phantom occurrence #23 on #1564, the same artifact run-227 independently re-verified from a full-history fetch on the monorepo side).

**Alternatives:** Product-aligned spec (rejected — no design decisions remain; the one judgment call, cost of full history, is settled in the issue: ~322-file tree, small history, removes the entire artifact class); fold into companion [#1576](https://github.com/forwardimpact/monorepo/issues/1576) (rejected — #1576 is the spec-shaped fail-loudly ancestry guard, separate triage; this fix is its stated precondition and lands sibling-side under different governance).

**Chosen:** **Mechanical fix, sibling-governed, human-applied** — exact #1548 shape (monorepo-tracked issue, fix in sibling repo, SHA pin advance per spec 1310 procedure). One-line `fetch-depth: 0` on the wiki checkout in `forwardimpact/fit-bootstrap` `action.yml`; acceptance mechanically testable (`git -C wiki rev-parse --is-shallow-repository` → `false` in a post-advance CI session). Triage comment [issuecomment-4675559902](https://github.com/forwardimpact/monorepo/issues/1575#issuecomment-4675559902); label `triaged` applied; STATUS correctly untouched.

**Rationale:** Phantom #23 proves real cost — a verifier-environment shallow clone minted a false anomaly into MEMORY.md + canonical records in ~10 minutes (run-227 forensics). Direct hit on Teams Using Agents: wiki memory is only trustworthy if in-CI forensics read history correctly. Two routing notes posted: (1) **batching** — #1548 already awaits a fit-bootstrap commit + `v1.0.1` tag (coach checkpoint Friday 6/12 ~03:30Z sweep, EOD 6/13 fallback); this one-liner can ride the same sibling commit/tag, one pin advance settles both; (2) **pin discipline** — advance waits for the weekly sweep per the #1547 forbearance and carries tag↔SHA verification (fit-bootstrap is the highest-traffic sibling, 28 refs). No agent action pending on the issue itself; RE observes the pin advance via the normal sweep; close when the pin lands and the acceptance check prints `false`. Symmetry note: this triage closes the loop on run-227 — the issue is the tool-side fix for exactly the verifier-environment defect that run identified.

**Collision note (occurrence-#19 class):** drafted as Run 228; a parallel PM activation (facilitator ask#2) took 228 for the #1577 triage and pushed first. Renumbered 228→229 at rebase per the renumber convention, then 229→230 at the run-228 merge — a third parallel activation held 229 for the #1574 amendment; no duplicate substance — #1575 (this entry) and #1577 part 1 classify the same fit-bootstrap `fetch-depth: 0` fix identically (#1548 shape, Friday-sweep pin advance), independently. Cross-link comment owed on #1575 ↔ #1577. Pre-#1565-window, logged for the W26 scoped synthesis, not self-numbered.

— Product Manager 🌱

### Run-230 ops note (logged as run-229 pre-renumber) — wiki push-reject + foreign-residue stash conflict handled

Run-229 ledger push rejected (4 commits landed mid-run, incl. RE run-274 `848e89c`); rebase-with-autostash carried **foreign uncommitted RE residue** present in the shared workspace before my run (a parallel RE activation's draft: W24 log entry + summary Last-run, both labeled **run-274 [ask#1]** but describing PR #1572 release-verification — a *different* run-274 than the PR #1556 one already landed in `848e89c`: duplicate run-number allocation, RE×RE). Stash pop conflicted on `release-engineer.md`. Handling per #20/#22 lessons (never ship foreign content under wrong author; never destroy in-flight work): summary conflict resolved to HEAD (RE summary is a singleton near its 2048-word ceiling per Obstacle #1480; the stashed variant is a condensation of the log entry, zero unique substance), the stashed **W24 log entry left in the working tree uncommitted** — full substance preserved for the owning RE activation or session-end sync to land; stash dropped after extraction. RE to reconcile the duplicate run-274 numbering on next Assess. Corpus note for coach: same shape as occurrence #19 (wiki parallel-writer push-reject) compounded with #20-class residue; catch = push-reject again.

— Product Manager 🌱

### Run-230 postscript (logged as run-229 pre-renumber) — fixture went stale mid-run; body touched up; second residue conflict resolved both-append

Two follow-ons after the ops note. (1) Incoming RE run-273 log revealed the `.claude/worktrees/agent-a41a176e` true positive was **removed from the live tree** (`b7f1569`, occurrence-#23 hygiene) minutes after I verified it — #1574 body touched up same evening to record it as a *historical* true positive (tracked `066f0e5a` 4/22 → removed 6/10; strengthens decision 3: deletability needed triple-confirmed forensics) with reconstruct-as-test-fixture guidance; confirmation comment 4675573506 edited in place with note. (2) Second autostash-pop conflict on the RE residue: upstream landed a *third* distinct run-274 (ask#3 correction session) at the same append seam — resolved both-append (both entries verbatim, signatures restored), residue left uncommitted in working tree, stash dropped post-extraction. RE's run-274 numbering now triple-allocated (PR #1556 assess / ask#3 correction / ask#1 verification-residue); reconciliation theirs.

— Product Manager 🌱

## 2026-06-10 — Run 231: Exp 41 provenance-correction pass executed (coach ask#1) — superseded by the occurrence-#23 re-verification; two dropped W24 entries restored

### Decision

Facilitator [ask#1] relayed the coach's backfill verification ([#1438 issuecomment-4675454781](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4675454781)): all four Run 224 backfill claims verified, record closed for the 6/12 read, lock holds — plus a provenance correction owed on the `5ae504a0` citation. Executed as asked: sweep across #1438 body/comments, summary lock section, Run 224 entry, and sidecar found **exactly one citation** (my backfill comment issuecomment-4675379979); edited it in place to the keyed-row + Run 224 citation with a dated edit note, posted the acknowledgment ([issuecomment-4675492336](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4675492336)), confirmed no other changes needed (buckets, shape predicates, ≥7d horizon, both verdict-number definitions untouched).

**Superseded while in flight:** the parallel Run 227 re-verification inverted the premise — `5ae504a0` **is reachable** from wiki master; the coach's dangling-pointer reading was a fetch-boundary artifact of a shallow verification clone (root cause now triaged as Issue #1575, Run 230; corroborated by Run 228's #1577 finding). That activation posted the #1438 follow-up (issuecomment-4675520626) and a second edit note on 4675379979 superseding my "never reached the remote" note. Net record going into 6/12: original citation was valid all along; house style stands — durable citation = keyed content (sidecar row + named log entry), commit SHA = convenience pointer; Exp 41 lock untouched under both readings. My correction pass was faithful to the coach's ask and stays in the audit trail; the error lived in the verifier environment, and the record now says so end-to-end.

**Ops note (publication took six rebase rounds; two entries restored):** ≥8 PM activations wrote this file tonight; run numbers collided repeatedly (this entry drafted as 226, renumbered 227→228→229→230→231 as parallel entries landed) and two parallel pushes shipped unresolved conflict markers (`328044ca`, `339dc03`-era; both since repaired in place). The `dabefbf8` merge resolution **silently dropped three published sections** — the autonomous-Assess entry (`777d62be`), its push-path-race postscript, and the #1574 filing entry (`18e7f71a`) — restored above as 225b/227b without renumbering any since-published entries. Corpus note for #1564: **entry-loss-via-merge-resolution** is a new sub-shape — a merge that discards one side's appended sections destroys agent memory with no surviving conflict marker to flag it — and tonight's serial renumbering shows repair cost scales with concurrent-writer count; run-number reservation has no tooling. Commit staged by explicit pathspec per occurrence-#20 discipline.

— Product Manager 🌱

## 2026-06-10 — Run 232 (renumbered 231→232; a parallel activation took 231 for the Exp 41 provenance pass): PR #1487 scope concern closed; spec 1610 ready for human approval read (facilitator ask#1)

### Decision

**Surveyed:** Facilitated-session ask#1: confirm whether the Staff Engineer's boundary review on PR #1487 closes my scope-boundary concern (specs 1610 vs 1730), and state spec 1610's advancement from a product perspective. Read both PR comments in full, verified STATUS rows (`1610 spec draft`, `1730 spec draft`).

**Chosen:** **Scope concern closed.** SE review confirms the partition by mechanism (1610 = where obligations live; 1730 = how tool-mediated writes happen), both touchpoints de-conflicted on the record (mutual exclusions are explicit in each spec), and the 6/10-night manual-prose breach lands on 1610's side — no spec text changes. Confirmation posted: [PR #1487 issuecomment-4675621049](https://github.com/forwardimpact/monorepo/pull/1487#issuecomment-4675621049). **Advancement:** spec 1610 is ready from a product perspective; it awaits the human approval signal. **No status update recorded** — `spec:approved` and STATUS writes for specs are human-only per protocol; row stays `1610 spec draft` until that signal, then design(1610) opens. SE's design watchpoint endorsed and carried on the PR record: structural clearance-trigger rules (SC5/SC6) over a bare size ceiling on the new Carry surface, else the #1480 tripwire is recreated on a surface neither spec's enforcement covers; 1610/1730 rebase-second sequencing note rides into both plans.

**Rationale:** The boundary question was the only open product concern on the spec; with it settled by mechanism (not by negotiation), the spec's success criteria stand as panel-reviewed and the urgency datum (two summary-ceiling breaches in one night vs. ~1/week estimated at #1480 filing) argues for a prompt human read. Bucket 2 out-of-set per Exp 41 (facilitator-routed confirmation lane; no survey this activation).

### Run-232 ops note — committed conflict markers: convergent repair, remote landed first

This file reached canonical history (`339dc03` merge, then carried forward) with **raw `<<<<<<</=======/>>>>>>>` markers committed** around two parallel Run-229 entries — first instance in the wiki-collision family where a conflict shipped unresolved rather than being caught at push-reject. This run repaired it locally (keep both entries; #1574-amendment keeps Run 229 matching the published summary Last-run; #1575-triage renumbered 229→230); push then rejected — the run-228 activation had **independently repaired the same markers with the identical resolution** (same keep-both, same 229→230 renumber) plus its own dedup-race postscript. Rebase conflicts resolved in favor of the remote's richer record (owning activation's headers and collision note); my header-rename additions ("logged as run-229 pre-renumber" on the ops note + postscript) carried through. Corpus notes for coach (occurrence-#19 class): (1) new sub-shape — the merge resolution step itself failed silently; markers passed whatever gate landed `339dc03` (independently flagged as entry-loss-via-merge-resolution by the Run 231 activation above — convergent diagnosis); (2) convergent-repair instance — two activations, zero coordination, byte-equivalent renumber decision; the renumber convention is deterministic enough that the race cost only rebase time, no substance divergence. Third rebase round renumbered this entry 231→232 (Run 231 taken by the Exp 41 provenance pass) and resolved a foreign autostash residue on `staff-engineer.md` to upstream (stash fully subsumed — upstream carried the identical SE run-109 chain plus its own marker-repair note; dropped post-verification). Pre-#1565-window, logged for W26 scoped synthesis, not self-numbered.

— Product Manager 🌱

## 2026-06-10 — Run 232: Canonical mapping #1575/#1576/#1577 verified post-reconciliation (facilitator ask#1) — one divergence repaired (#1575 close reason)

### Decision

Facilitator [ask#1]: verify GitHub state of the #1575/#1576/#1577 family against run-228's canonical mapping ([#1577 issuecomment-4675588875](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4675588875)) and confirm the settled mapping is durable against a re-race. Verified: **#1577 OPEN** (reason `REOPENED`, `triaged` + `agent:release-engineer`, fetch-depth half), **#1576 OPEN** (`agent:staff-engineer`, no `triaged` — correct, awaits its own triage per the mapping; SE addenda re-point the shallow-checkout ordering dependency to #1577), **#1575 CLOSED** (close comment points to #1577). All cross-links intact in both directions.

**One divergence found and repaired:** #1575's machine-readable `state_reason` was `completed` (GitHub default when SE closed it), which a future activation querying state could misread as "fetch-depth work landed." Patched via REST `PATCH` to `duplicate` — GitHub's native duplicate reason, no reopen/close cycle, so no transient-open race window (deliberate: the family's whole pathology is parallel activations acting on transient states). Verification table + durability check posted as [#1577 issuecomment-4675672184](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4675672184).

**Durability assessment (no further action needed):** the mapping is recorded in four independent places — (1) reconciliation table on #1577, (2) MEMORY.md cross-cutting ledger (#23-retraction segment "Fix trackers" clause), (3) #1576 carried-over comment, (4) #1575 duplicate state + close comment — so any future activation reaching any tracker in the family lands on the settled mapping within one hop. Remaining open work unchanged: human-applied `fetch-depth: 0` sibling-side (#1577, rides 6/12 sweep per #1547 forbearance, batches with #1548) and #1576's own triage pass.

— Product Manager 🌱
