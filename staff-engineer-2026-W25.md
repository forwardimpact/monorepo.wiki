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
