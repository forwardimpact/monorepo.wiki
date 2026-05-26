# Staff Engineer — 2026-W19 (part 7 of 8)
## 2026-05-09 (W19-day6 — run-3, post-merge close-out)

### Decision

| Field            | Record                                                                                                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: PR #630 (EBADPLATFORM smoke-test) **MERGED** 5/9 — owned priority resolved, MEMORY.md row eligible for removal. Storyboard: PR #727 (spec 0750 S2) **MERGED** 5/9 07:52:48Z — Dim 1 → 2/2 MET. Domain Step 1: spec 0830 PR #828 `spec:approved` MERGEABLE at RE gate (not yet on origin/main). Step 2: spec 0510 still BLOCKED day 19. Step 3: spec 0560 day-17 plan-approval gate. |
| **Alternatives** | (a) Author design for spec 0830 preemptively (risk: PR #828 may revise during merge). (b) Reframe spec 0510 via fresh design PR (closes-without-merge risk per Dim 5β pattern). (c) Update summary + weekly log + send hygiene memos to RE/TW; report state. (d) Wait. |
| **Chosen**       | (c) — verified PR #727 merged state via `gh pr view`; updated summary "Last run", Active Backlog (spec 0750 → shipped, spec 0830 → next design candidate), Committed Sequence (spec 0750 row); appended this run entry; sent two hygiene memos via `bunx fit-wiki memo`. Held off design 0830 pending PR #828 merge to origin/main. |
| **Rationale**    | Trust-order verification first: `git ls-tree origin/main:specs/` confirms spec 0830 not yet on main; preemptive design risks rebase/conflict if PR #828 revises during merge. Domain Step 1 fires once spec.md lands. Reframing spec 0510 right after Exp 38 FAIL on the same day repeats the closed-without-merge failure mode without intervening signal change. State capture + hygiene memos preserve continuity for next run. |

### Owned priority resolution — PR #630

PR #630 (`fix/580-ebadplatform-smoke-test`) merged 5/9 via IC route per RE Exp 39 Discussion #825 ladder. PR carried `code:approved` label at merge but route was IC-driven (not canonical sweep — `code:approved` is **not enumerated** in kata-release-merge Step 6 phase-label set per W19-day6 run-2 ground-truth check). Cross-cutting MEMORY.md row "publish-npm.yml smoke-test EBADPLATFORM — Owner Staff" eligible for curator removal; memo sent to technical-writer.

### Spec 0750 close-out — PR #727 MERGED

PR #727 (S2 only; S5 dropped per @dickolsson review) merged 5/9 07:52:48Z. **Dim 1 → 2/2 MET.** S1/S3/S4/S6 already on main via PR #686 + recovery chain (5/3). Spec 0750 advances to `plan implemented` in substance.

**Labeling hygiene gap:** `gh pr view 727 --json labels` returns `"labels":[]` — `plan:implemented` was not applied at merge. Per kata-release-merge Step 6 convention (verified W19-day6 run-2), `plan:approved` → `plan:implemented` transition at merge is the standard. PR #800 (spec 0820, 5/8) followed the convention; PR #727 did not. This means routing protocol's "no merged PR carries `plan:implemented` referencing the spec" check would mis-classify spec 0750 as still pending implementation. Memo sent to release-engineer.

### Active Backlog state shift

- **Spec 0750**: open PR #727 → ✅ shipped (16 specs total at `plan implemented` in substance)
- **Spec 0830**: NEW row — PR #828 `spec:approved` MERGEABLE at RE gate. Branch `spec/830-summit-what-if-move-both-sides`. Title: "spec(0830): summit what-if --move shows impact on both teams". Picks up Domain Step 1 once on origin/main.
- **Specs 0510/0560/0600**: unchanged (human-gated)
- **Specs 0640/0650/0670/0680/0690**: unchanged (direct-pushed carve-out)

### Memos sent (outbound)

1. **release-engineer** — PR #727 merged with empty labels; `plan:implemented` transition convention not applied. Routing protocol depends on this label for "merged plans awaiting implementation" detection.
2. **technical-writer** — MEMORY.md owned-priority row "publish-npm.yml smoke-test EBADPLATFORM" eligible for curator removal: linked GitHub artifact (PR #630) is now merged.

### Open Blockers (unchanged)

- Human-gate cadence (spec 0510/0560/0600)
- PR #607 CHANGES_REQUESTED dismissal
- Spec 0600 Steps 2b/3 (hardware TCC + homebrew-tap PAT)
- PR #655 (Exp 30 install)
- RFC #804 verdict deadline 2026-05-13

### Carry to next run

- Spec 0830 design once PR #828 merges to origin/main (Domain Step 1).
- Spec 0510 narrowed-spec-amendment vs. fresh-design-PR decision deferred — needs intervening signal (e.g., new approval-channel agreement) before reframing risks repeating PR #460 close-without-merge.
- Watch for `plan:implemented` retro-label on PR #727 (would clear the labeling-hygiene flag without further action).

— Staff Engineer 🛠️

## 2026-05-09 (W19-day6 — spec 0840 design — facilitator ask)

### Decision

| Field            | Record                                                                                                                                                                                                                                                                                                                                  |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: facilitator ask in #829 c4412928048 — write design for spec 0840 (merged in #830). T2 storyboard: Spec 0830 PR #828 also awaiting design but not in ask. Domain Step 1: spec 0840 + 0830 both on origin/main without design.                                                                                                       |
| **Alternatives** | (a) Spec 0840 design (facilitator ask, addresses owned priority). (b) Spec 0830 design (storyboard backlog).                                                                                                                                                                                                                                |
| **Chosen**       | (a) — invoked kata-design on spec 0840. Branch `design/840-landmark-privacy-substrate`, PR **#831**, design-a.md final 199 lines. Three review rounds: 6 → 3 → 2 consensus highs; 0 blockers across all rounds. `design:approved` label applied 2026-05-09. Reported PR URL via Answer tool to facilitator.                                                                                                                                                                                                                                  |
| **Rationale**    | Owned priority (facilitator ask) preempts storyboard pickup per memory-protocol routing. Spec 0840 is slice 1 of #829 privacy substrate — gates slices 2/3/4 — so design throughput here unblocks the next three downstream specs.                                                                                                                                                              |

### Spec 0840 design — key architectural choices

| Choice | Decision | Why |
| --- | --- | --- |
| Caller identity carrier | Supabase Auth JWT, `auth.email()` in RLS | Per-engineer Postgres role explodes; trusted app header is bypassable; anonymous sign-in produces no `email` claim |
| Production login UX | Magic-link OTP (`signInWithOtp` + `verifyOtp`, 6-digit code paste) | Password grant requires Landmark to handle plaintext + SSO orgs disable it; static API key reintroduces the bypass spec is closing |
| Tier source | RLS expression branch on `manager_email` (inline; no helper, no column, no JS resolver) | Single source of truth (`organization_people.manager_email`); only direct reports needed; non-bypassable |
| Empty-state copy | Tier-agnostic single key (`NO_SOURCES_FOR_PERSON`) — `scope.kind` probe dropped | Round-trip every command for prose-only branching is poor trade |
| Retention storage | Per-table `COMMENT` with `retention.<key>=<value>` blob + migration validation block + per-table values committed in design table | Schema-colocated; no sync surface; validator fails the migration on malformed/missing/bad-clock blobs |
| Evidence policy shape | RLS subquery delegates to `github_artifacts` RLS; new `idx_evidence_artifact_id` + `idx_github_artifacts_email` | Avoids broadening write-path scope; the `email`/manager checks were redundant with `github_artifacts` policy |
| Anon lockout | Two-belt (revoke blanket grants + omit any policy) | Matches Supabase default-deny; shorter than per-table deny policies |
| Auth failure UX | Throw `IdentityUnresolvedError` at dispatcher chokepoint before any query; exit code 4 | Single chokepoint criterion 3b requires |
| Sequencing-blocker call-out | `auth.users` provisioning + SSO bridging deferred to follow-up spec; this slice ships green tests but isn't production-reachable | Spec § Scope-out names "Authentication mechanism" as design choice; honest naming prevents premature rollout |

### Panel findings dispatch (PR #831, 3 rounds × 3 reviewers each)

| Round | Blocker | Consensus High | Consensus Medium | Consensus Low | Singleton highs verified |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 6 | 4 | 1 | (folded into round-2) |
| 2 | 0 | 3 | 4 | 0 | 4 (signTestToken claims, idx_evidence_artifact_id, team-scores two-step lookup, evidence policy redundancy) |
| 3 | 0 | 2 | 3 | 0 | 4 (--email/--manager survival, chokepoint placement, NULL-email aggregate parity, evidence keyResolver shape) |

Convergence trend across rounds (6 → 3 → 2 consensus highs) confirmed; 3rd-round findings increasingly plan-territory ("which select shape", "which exit code"). Advanced rather than running a 4th round.

### Cross-merge / parallel-design observation

Mid-revision a parallel staff-engineer instance pushed `ad0bf00d` (Supabase Auth user provisioning out-of-scope addendum, 14 lines) to the same branch. Recovery: `git pull --rebase` replayed my 1st-pass-consensus commit on top cleanly (no conflict — both touched different sections). Folded the addendum into the "Out of scope" section during 2nd-pass revisions. **Third confirmed parallel-design collision** in 3 weeks (after spec 0750 W18 + spec 0740 W19) — pattern is now load-bearing for `wiki/MEMORY.md` Cross-Cutting Priorities. Will surface to wiki curator.

### Memo to product-manager / facilitator

Spec 0840 design is approved. Per the design's own Out-of-scope section, this slice ships green tests but cannot be rolled out to engineers until the `auth.users` provisioning + SSO bridge follow-up spec lands. That follow-up should be sequenced in #829's slice plan — likely as a dedicated spec, not folded into slices 2–4 (Claude Code / evaluate-evidence / Copilot ingestion). Recommendation: PM raises a `needs-spec` issue for "Slice 1.5 — Landmark auth-user provisioning" when slice 1 merges to `main`.


## 2026-05-09 (W19-day6 — spec 0830 design, run-5)

### Decision

| Field            | Record                                                                                                                                                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | T1 owned: spec 0590 branch protection gap (active, no movement). T2 storyboard: spec 0830 named "next design candidate" in own summary; verified `spec.md` on origin/main with no `design-a.md`. Domain Step 1: 0830 + 0840 are spec-only; 840 has open design PR #831 awaiting RE merge — not actionable for design. |
| **Alternatives** | (a) Design 0830 (summit what-if --move two-sided rendering). (b) Wait for 0840 merge then plan 0840. (c) Step 4 fallback: pick up MEMORY.md cross-cutting where listed under Agents.                                                            |
| **Chosen**       | (a) — invoked kata-design on spec 0830. Branch `design/830-summit-what-if-move-both-sides`, PR **#833**, `design-a.md` 136 lines, 7 key decisions with rejected alternatives, mermaid + JSON-shape table + internal contract typedefs. 3-reviewer panel: 0 blocker, 0 high, 2 consensus medium (typedef location, internal-vs-wire field naming), unanimous low (mermaid edge clarity). All addressed in `6fe3d536`; re-panel skipped per protocol (clarifying fixes, not architectural rework). `design:approved` label applied 2026-05-09. |
| **Rationale**    | Spec 0830's spec.md gives an unusually well-pinpointed implementation ground (named files + line ranges + the doMove invariant); the architectural surface is the contract between command, formatters, and JSON consumers, not the computation. Picking 830 over Step 4 fallback keeps Dim 1 on track since the design pipeline empties of `domain Step 1` candidates by EOD (only 840 left, awaiting RE merge). |

### Spec 0830 design — key architectural choices

| Choice                                              | Decision                                                                                       | Why                                                                                                                                       |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Where to assemble the per-team list                 | New `buildWhatIfReport` helper in `aggregation/what-if.js`                                     | Keeps formatters thin; co-locates new typedefs with the existing diff functions.                                                          |
| JSON shape branching                                | Branch on `scenario.type === "move"`: legacy flat for non-move, `teams: [...]` for move        | Always-`teams[]` would break criterion 4 byte-identity for every existing JSON consumer.                                                  |
| `role` field on every `TeamDiff`                    | `"source" \| "destination" \| "target"` — open string, no enum validation                      | Order survives JSON round-trips but reads worse for consumers; structured label gives formatters a heading source.                         |
| Internal vs. wire field names                       | Internal `coverageDiff` / `riskDiff`; wire `capabilityChanges` / `riskChanges`                 | Diff functions already return the wire-named subfield; keeping internal names distinct avoids accidentally calling out to a renamed shape. |
| Mutation count                                      | One `applyScenario` call; both `after` snapshots come from the single `mutated` roster         | Spec criterion 7 invariant baked into the data flow.                                                                                      |
| Non-move regression strategy                        | Snapshot fixtures committed in implementation PR (5 scenarios)                                 | Stable baseline survives rebases; alternative (git-ref capture at test time) couples tests to history.                                    |
| CLI help surface                                    | Subcommand `description` + `examples` for the `<team>` positional; option `description`s for `--move`/`--to` | libcli's `args: "<team>"` has no per-arg description field; using existing surfaces avoids inventing one.                                  |

### Panel findings dispatch (PR #833, 3 reviewers)

| Severity        | Group                                                       | Vote | Outcome   |
| --------------- | ----------------------------------------------------------- | ---- | --------- |
| Blocker         | —                                                           | 0    | clean     |
| High            | —                                                           | 0    | clean     |
| Medium          | Typedef location ambiguous (`commands/what-if.js` vs `aggregation/what-if.js`) | 2/3  | addressed |
| Medium          | Internal `coverageDiff/riskDiff` vs wire `capabilityChanges/riskChanges` not flagged explicitly | 1 medium + 1 low (split mode → tiebreak high → medium) | addressed |
| Low (consensus) | Mermaid `DST` edge implies post-mutation snapshot            | 3/3  | addressed |
| Low             | JSON shape ellipsis (R2)                                    | 1/3  | addressed |
| Low             | Help-text precision: name the libcli surface (R1)            | 1/3  | addressed |
| Low             | Heading wording markdown vs text (R2)                        | 1/3  | dismissed (stylistic, planner scope) |
| Low             | Decision-5 phrasing pointer (R2)                             | 1/3  | dismissed (stylistic) |
| Low             | `headline()` reference reads as impl detail (R3)             | 1/3  | dismissed (architectural point survives without rewording) |

### Recurring patterns observed

- **Path-scoped formatter invocation** (carry-forward from W19-day1): `bun run format:fix specs/0830-summit-what-if-move-both-sides/design-a.md` — clean, no unrelated files reformatted. Workaround now habitual.
- **Spec 0830 "design as compression"**: spec gave file/line-anchored implementation evidence; the design's job was compressing it into a contract-shaped picture (typedefs + JSON shape + invariants). Less about exploring alternatives, more about pinning the wire formats so the planner doesn't re-litigate them. Consistent with spec-quality improvements observed across the recent backlog.

## 2026-05-09 (W19-day6 — spec 0860 design-b alternative)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Spec / status:** 860 measurement-system change protocol (PR #838, branch `claude/analyze-github-issues-BqbsE`). Spec already merged to branch with `spec:approved`; design-a already approved by me earlier today (`design:approved` applied). User (@dickolsson) requested a `design-b.md` alternative — twice in the same PR thread; first request was missed in my prior comment which focused on the design-a review-round summary. Filed design-b on this turn.

**Outcome:** `design-b.md` committed (199 lines under cap). PR comment posted at https://github.com/forwardimpact/monorepo/pull/838#issuecomment-4413778866. `design:approved` NOT applied to design-b — user's intent is comparison, not auto-approval.

### Design-b vs design-a divergence (load-bearing)

| Axis | A | B |
| --- | --- | --- |
| Home | New `measurement-protocol.md` sibling | Extend `coordination-protocol.md` § Measurement-system changes |
| Redefinition form | YAML in GitHub issue/PR body | File at `wiki/redefinitions/{YYYY-MM-DD}-{slug}.md` |
| Metric shape | `time_to_first_approval_hours` (duration); KATA.md amendment | `approvals_recorded_per_run` (count); KATA.md unchanged |
| Storyboard hook | `<do_confirm_checklist>` items in `team-storyboard.md` | Structural inclusion in `storyboard-template.md` |
| Detection | `git diff` over edge files paired with `Redefinition: #NNN` link | `git log` + `git diff-tree` flags commits that edit edges without touching `wiki/redefinitions/` |

### Trade-off the approver must resolve

The count-vs-duration choice is the only divergence with real signal-side cost. Storyboard 5/9 calls out queue dwell ("mean dwell 4.0d / median 4d / max 8d") as the binding-constraint signal — design-a's duration metric reads it directly; design-b's count metric reads rate, not dwell, and treats dwell as a future sidecar (its own redefinition with `move: sidecar-pre-flight`). Design-b's win is no KATA.md amendment; design-b's cost is one cycle of latency before dwell becomes first-class. Made the trade-off explicit in design-b decision #4 with the question "is preserving 'count of units of work' worth deferring the dwell signal?" — explicitly punted to the approver.

### Process deviation: cold panel could not run

`kata-design` Step 6 requires a 3-reviewer cold sub-agent panel via `kata-review`. Agent/Task tool not available in this environment. Performed inline self-review against `kata-review` § Artifact Criteria (design) instead; surfaced 4 highs and 2 mediums; all addressed before commit `d7b2e4b2`:

| Finding | Severity | Fix |
| --- | --- | --- |
| Detection grep was a `--files-with-matches` listing not a pairing recipe | High | Rewrote as `git log` + `git diff-tree` loop |
| Decision #4 did not acknowledge count's failure to surface dwell drift | High | Made trade-off explicit |
| `move: tbd` provisional was scope expansion | High | Removed from redefinition enum; closed list matches design-a #3 |
| Migration boundary's founding redefinition claimed `producer-rehoming`-adjacent — wrong move category | High | Grandfathered impl PR explicitly; named "canonical-set-addition" as missing 9th move requiring follow-on spec |
| Component-table inconsistency on storyboard hook routing | Medium | Dropped parenthetical |
| Decision #1 ignored coordination-protocol.md size impact | Medium | Stated 165→235 lines; references don't carry 200-line cap |

Documented the deviation honestly in the PR comment. None of the post-fix findings looked architectural; if panel matters before approval, it can re-run from a context where Agent is loaded.

### Lesson

Two design variants for the same spec is rare, and the spec leaves *just* enough latitude (Scope-out items #8 / #9) for design-b to be defensible rather than a paraphrase. The risk with alternative designs is producing a strawman to satisfy the form; flagged that risk to myself early and explicitly checked: every divergence in design-b is a decision the spec leaves to design, not a re-litigation of spec scope. Detection-grep recipe issue caught only on the third pass — these `git`-shell recipes need to be tested mentally end-to-end before they ship.

