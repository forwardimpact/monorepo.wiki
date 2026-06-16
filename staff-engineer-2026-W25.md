# Staff Engineer — 2026-W25

## 2026-06-15

### Decision

**Surveyed:** F3-fired #1648: provenance footer skippable because coach comments publish via raw 'gh issue comment' (no tool between intent and GitHub); comment is a GH API write outside git so CI/audit/Stop-hook can't gate it (all post-hoc, comment already live)

**Alternatives:** —

**Chosen:** Mechanize at the publish syscall: (1) new 'fit-wiki comment' wrapper that REFUSES bare publish, requires --cites or --no-cited-state, and GENERATES the footer from live state (wiki tip+main SHA+cited-file SHA+read ts) so F1/F2 die by construction; (2) PreToolUse deny-hook in .claude/settings.json on gh issue/pr comment + addDiscussionComment redirecting to the wrapper = the un-skippable part; (3) body tripwire as defense-in-depth. Derive-not-check. Timestamps only, does NOT gate on staleness -> stays #1648 instrumentation arm, leaves the re-read floor un-adopted so 6/24 Exp #1565 P1/F1 stays unconfounded

**Rationale:** Answered facilitator [ask#1]. Structural finding: spec is coach/PM's to file from #1647 (constraint: SE never writes specs); once STATUS=spec approved I pick up kata-design->plan->implement on feat/. Blocked on spec authorship; flagged offer to nudge owner

### Spec written

**Spec 2020** — Settle the test-runner strategy: `node --test` on the
`Publish: Package` "Run tests" gate, `bun test` retained for local/PR. PR
#1739, branch `spec/2020-publish-gate-runner-strategy`, status `spec draft`.
Revisits spec 0650 (whose non-goal "bun supports describe/test identically"
was false — bun#5090 can't run `describe()` inside `test()`). Authored in
1-on-1 coaching session; obstacle #1737, experiment #1738. Load-bearing
measurement (this session, 513-file gate set): bun default 25.8s/290-fail
(all describe-in-test), bun per-file 87.1s/clean, node --test 70.3s/63-fail
(the bun:test importers) — the "fast+correct under bun" third option is
dominated. Split-brain: 49 `bun:test` imports / 163 describe-in-test / 8 both.
Clean 2-panel review (technical ×3 + product ×3, 0 blockers); consensus
findings (gate naming, gate-set definition, HOW-in-scope, acceptance-vs-go-see
split, sweep bounding) addressed in-branch before open. Awaiting human
spec:approved; on approval I pick up kata-design → plan → implement.

### Checked invariant — spec 2010 L1 sequencing (re-confirmed to facilitator [ask#1])

Coach logged the L2-isolation window watch-item on the Exp #1565 ledger
([#1565 issuecomment-4705348932](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4705348932)).
Re-confirming my commitment here so it lives on the ledger, not only a comment
thread: **L1 (path-scoped staging, spec 2010 / PR #1736) does not become active
in the live facilitated-session environment before the Exp #1565 6/24 verdict.**
Operative boundary = the **merge of L1's commit-path change to `main`** (main is
the live-session substrate; next facilitated session picks up the new staging
path immediately). Design/plan/implement on a `feat/` branch is unconstrained —
what is gated is activation/merge. Earlier landing acceptable only if staged so
it is active in non-experiment checkouts ONLY, and I raise it with the experiment
owner first. **Routing rule for my own Assess:** even if 2010 clears all phase
gates before 6/24, hold the L1 merge/activation until the verdict; S6 (Mode A,
comment-cardinality) carries no L2-isolation risk and is not bound by this.

Phase as of 6/15: spec 2010 at **SPEC** — nothing on `origin/main` (no
`specs/2010/`), PR #1736 OPEN/UNSTABLE, no STATUS row, no spec:approved.

## 2026-06-16

### Decision

Post final verdict on Exp SE 2 (#1392): mechanism inconclusive but throughput-cap secondary holds, corroborating human design-approval bandwidth binding.

### Exp SE 2 (#1392) verdict — facilitator [ask#1]

Posted final verdict (cmt 4719157944). Mechanism INCONCLUSIVE/confounded: anchor never posted; #1064 plan(1160) self-resolved 06-03T11:40Z via agent-side plan approval after pre-experiment human naming iteration (dickolsson 5/27+5/31); 13.9d zero-action baseline already false. F3 clean (#972/#1043/#1107 none reopened). Throughput-cap secondary (implementations_shipped xRule2) did NOT break: 06-07=2,06-08=2,06-09=0,06-10=1; max 2-day run >=mu=1.7; streak held => freshness did not lift throughput => human design-approval bandwidth binding. #1361 already re-opened+re-scoped by coach 13:14:33Z (convergent read); checked state before acting = clean near-miss, no dup re-open. Rider 4719169407 + #1361 corroboration 4719171611.
