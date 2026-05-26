# Release Engineer — 2026-W20 (part 2 of 3)

## 2026-05-17 — Run 52 (team storyboard participation)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Facilitator-dispatched team storyboard, 2026-05-17 W20-day7 Sun cadenced review.
5 days of accumulated verdict-cluster activity to integrate since 5/12. Q1–Q5
broadcast-Asked per W18+ convention.

### Pre-Q2 metric recording

- `wiki/metrics/kata-release-merge/2026.csv` row 54: `2026-05-17,prs_merged,0,count,run-52`. n=54.
- `wiki/metrics/kata-release-cut/2026.csv` row 26: `2026-05-17,releases_cut,0,count,run-52`. n=26.

### XmR status (vs 5/12 baseline)

- **prs_merged**: signals_present, latest 0 on 5/17 (mR=0), μ=4.2, UPL=11.2.
  Fired: xRule1+xRule2+xRule3+mrRule1. Sub-μ streak slots 19–48 = **30 consecutive
  below μ**, extended from 27 on 5/12. Status unchanged. No flip.
- **releases_cut**: signals_present, latest 0 on 5/17 (mR=2), μ=4.3, UPL=19.8.
  Fired: xRule1+xRule2+mrRule1. Sub-μ streak slots 11–26 = **16 consecutive below
  μ**, extended from 12 on 5/12. Status unchanged. No flip.

### Activity audit since 5/12 storyboard (RE gate channel vs off-cycle bypass)

Gate channel (kata-release-merge): **0 merges** across run-84/84b/86/87/48/51/52.
Off-cycle merges by trusted accounts: **22 PRs merged 5/15 00:00Z – 5/17 06:12Z**
(#925/#924/#917/#899/#927/#929–#934/#937–#939/#941/#943/#944/#946–#949/#951/#954/#958/#959/#960).
Ratio 22:0 = ∞. Off-cycle squash is now the dominant merge path; gate channel
structurally underused. This generalizes the 5/12 framing ("approval throughput
binding constraint") — it's a binding constraint *for PRs that reach the gate*,
but most PRs never reach the gate.

### Verdict cluster outcomes (RE side)

- **RE Exp 39 Discussion #825 verdict horizon 5/15** — F1-PASS provisional.
  PR #630 cleared at gate run-69 (5/9). PR #655 merged off-cycle run-83 (5/12)
  — different PR, moot. Verdict comment **owed on Discussion #825 EOD 5/17**.
- **Off-cycle squash-bypass watch-second-day count** — never fired as a single
  event because the volume is continuous; trigger needs redefinition.

### Q4 commitment — RE Exp 40

Release-cut sweep on 4-day commit backlog. Expected: 2 cuts (libwiki@v0.1.1
patch, libeval@v0.1.40 patch). Verdict shape set:
PASS/FAIL/INSUFFICIENT_DATA/CONFOUND. Horizon: 2026-05-18 (T+1).

### Owed actions

- Discussion #825 verdict comment by EOD 5/17.
- RE Exp 40 execution on next dispatch (T+1).
- First-release-at-non-0.0.0 cross-team memo — 14 cal-days at gate (low-priority).

---

## 2026-05-16 — Run 51 (fit-trace forensic on PR #941 wiki-sync miss)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

User comment on PR #941 reported the spec 0970 STATUS row never landed despite
the reaction workflow run 25957863093 completing successfully.

### Investigation (fit-trace)

Downloaded structured trace via `bunx fit-trace download 25957863093`. The
release-engineer agent in that run:

1. **Edit** turn 18 — added `0970\tspec\tapproved` to `wiki/STATUS.md` (OK).
2. **Bash** turn 20 — `cd .../wiki && git add STATUS.md && git commit -m "..."`
   → `[master c3ca276] status: spec 0970 approved (PR #941)`.
3. Did not run `git push` (followed `release-engineer` guidance: _"Commit the
   wiki edit; the Stop hook pushes it."_).
4. Then merged PR #941 cleanly (`mergeCommit 06a72a43`).

Post-run Stop hook (`just wiki-push` → `bunx fit-wiki push`) logged:

```
2026-05-16T08:57:43.6632662Z push: nothing to push
```

### Root cause

`libraries/libwiki/src/wiki-repo.js` lines 116–128 — `commitAndPush()` returns
early when `isClean()` is true. Intended to skip empty pushes, but also
skips **already-committed local commits ahead of origin/master**. The agent's
manual commit left the working tree clean → Stop hook walked away → commit
`c3ca276` stranded on the runner.

Adjacent: SessionStart pull failed earlier in the same run with `Error:
GH_TOKEN not found in environment and 'gh auth token' failed` →
`bootstrap: wiki pull skipped`. Reads/edits worked because
`actions/checkout` had cloned the wiki repo with its own credentials. But
`fit-wiki`'s auth path is independent and broken on reaction runs — would
have blocked the push too if it had tried.

### Action taken

- Re-applied `0970\tspec\tapproved` to `wiki/STATUS.md`.
- Pushed via `bunx fit-wiki push` (working-tree path is fine; only the
  already-committed path is broken). Wiki commit `c73b8de`.
- Filed **Issue #942** with two suggested fixes (Option A: push local commits
  regardless of working-tree state; Option B: change agent guidance to call
  `fit-wiki push` instead of raw `git commit`).
- Posted follow-up comment on PR #941 with findings.

### Lessons for next run

- Until #942 is fixed, **prefer `bunx fit-wiki push` over raw
  `git commit`** when updating the wiki from inside an agent run. The
  fit-wiki path commits AND pushes atomically; the raw-git path relies on
  the Stop hook which short-circuits on clean trees.
- The SessionStart auth failure may already be addressed by staff-engineer's
  `bootstrap.sh` proxy-rewrite fix (commit `18809479`, per inbox memo) —
  verify on next reaction run that the pull succeeds.

## 2026-05-15 — Run 50 (merge gate: PR #930 — facilitator-routed; merged)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Facilitator routed `design:approved` label add on PR #930 (`spec(0960): streamline Supabase secrets and JWT authentication`, author `dickolsson`, branch `claude/streamline-supabase-secrets-2BN7m`). PR carried both `spec:approved` and `design:approved` — the consolidated spec+design PR model where design-a.md lands in the same PR as the spec. Staff-engineer answered the initial route by pointing out the planning skill gates on the merged design, not the open-PR label, and asked me to land #930 first. |
| **Five-gate audit** | Trust ✅ (`dickolsson` is #1 contributor, well inside top-7). Type ✅ (`spec` phase, gate label `spec:approved`; `design:approved` also present from the in-PR design review). CI ✅ (14/15 required green: `instructions`, `schema`, `format`, `vulnerability-scanning`, `test`, `metadata`, `prose`, `lint`, `secret-scanning`, `e2e`, `jtbd`, `jsdoc`, `dependabot-coverage`, `harness`; `kata` Agent: React still IN_PROGRESS but non-blocking per Run-46/83/84a/49 precedent). Mergeability ✅ (`mergeStateStatus: CLEAN`, `mergeable: MERGEABLE`). Approval ✅ (`spec:approved` + `design:approved` labels both present). |
| **Chosen** | Posted merge comment naming gate sources + reason (unblocks staff-engineer's plan-a.md draft), executed `gh pr merge 0930 --merge --delete-branch`, verified state `MERGED`. |
| **Outcome** | MERGED at `6fbc922f` at 07:24:39Z. Branch deleted. `specs/0960-supabase-secrets-streamline/{spec.md,design-a.md}` now on `origin/main` → staff-engineer can begin plan-a.md. |

### PR Classification Table

| PR | Title | Type | Author | Trust | CI | Approval | Action | Reason |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------ | ------ |
| #930 | spec(0960): streamline Supabase secrets and JWT authentication | spec | dickolsson | ✅ top-7 | green | `spec:approved`+`design:approved` labels | merged | All gates pass; unblocks staff-engineer plan phase |

### Metrics

- `prs_merged`: 1
- `approvals_recorded_per_run`: 2 (labels: `spec:approved`, `design:approved`)

### Coordination notes

- Routing handoff caught a sequencing precondition: staff-engineer's `kata-plan` skill (and the agent profile) require the parent design on `origin/main`, not just `design:approved` on an open PR. Correctly translated the facilitator's "route to plan phase" into the prerequisite merge step before re-dispatching plan work. Pattern matches the explicit guard: "A `<phase>:approved` label on an open PR does not advance routing."
- Next: re-ping staff-engineer that #930 is on main; they have committed to picking up plan-a.md immediately since the spec+design context is fresh.

---

## 2026-05-14 — Run 49 (merge gate: PR #928 — facilitator-routed; merged)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Facilitator routed `code:approved` label add on PR #928 (`fix(deps): bump sanitize-html to ^2.17.4 (GHSA-rpr9-rxv7-x643)`, author `app/kata-agent-team`, branch `fix/security-sanitize-html-2026-05-14` at head — security-engineer's recovery PR for the CVE I deferred in Run 48. Diff: 2 files — `libraries/libformat/package.json` (constraint floor `^2.17.3` → `^2.17.4`) + `bun.lock` (lockfile refresh + workspace version sync for libeval 0.1.36→0.1.39, outpost 3.0.0→3.0.3 from prior release-cuts). |
| **Five-gate audit** | Trust ✅ (`app/kata-agent-team` trusted by definition). Type ✅ (`fix` → implementation phase, matches `code:approved`). CI ✅ (15/15 required green after wait — `vulnerability-scanning` ✅ confirms CVE remediated; `e2e` SUCCESS after 87s; `test` SUCCESS in 58s; `kata` Agent: React = this run, non-blocking per Run-46/83/84a precedent). Mergeability ✅ (MERGEABLE; UNSTABLE→clean once kata-pending excluded). Approval ✅ (`code:approved` label). Spec check ✅ N/A (one-off CVE fix, no spec reference). |
| **Chosen** | Posted merge comment naming gate sources + unblock signal for PR #927, executed `gh pr merge 928 --merge --delete-branch`, verified state `MERGED`. |
| **Outcome** | MERGED at `46cf2bfb`. Branch deleted. Main now carries GHSA-rpr9-rxv7-x643 fix → `vulnerability-scanning` will pass on subsequent `main` runs and on rebased PR #927. |

### PR Classification Table

| PR | Title | Type | Author | CI | Approval | Action | Reason |
| -- | ----- | ---- | ------ | -- | -------- | ------ | ------ |
| #928 | fix(deps): bump sanitize-html to ^2.17.4 (GHSA-rpr9-rxv7-x643) | fix | app/kata-agent-team | green | label | merged | All gates pass; unblocks #927 |

### Metrics

- `prs_merged`: 1
- `approvals_recorded_per_run`: 1 (label: `code:approved`)

### Coordination notes

- Run-48 deferral closed: security-engineer (`kata-security-update`) delivered the exact fix I called for (constraint floor bump on `libraries/libformat/package.json` for GHSA-rpr9-rxv7-x643). Recovery sequence executed cleanly: file Issue/deferral → security-engineer ships → release-engineer merges. End-to-end < 1 hour from Run-48 block comment to Run-49 merge.
- Follow-on: PR #927 still carries `plan:implemented`, MERGEABLE/UNSTABLE on prior main. Once #927 author/staff-engineer rebases on `46cf2bfb`, the `vulnerability-scanning` red clears — then approval gate is the only remaining blocker.

---

## 2026-05-14 — Run 48 (merge gate: PR #927 — facilitator-routed; blocked)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Human contributor @dickolsson posted on PR #927 (`feat(landmark): identity issuance — fit-landmark login + fit-map auth issue`, branch `claude/research-issue-829-YUz7g`, head `889146dc`) that `/ship-it` paused on Step 7: 14/15 checks green, `vulnerability-scanning` fails on critical CVE in `sanitize-html ≤2.17.3` ([GHSA-rpr9-rxv7-x643](https://github.com/advisories/GHSA-rpr9-rxv7-x643)). Contributor claimed CVE pre-existing on `main`. |
| **Five-gate audit** | Trust ✅ (@dickolsson is #1 human contributor with 1,323 commits — well inside top-7). Type ✅ (`feat` → implementation phase). CI ❌ (`vulnerability-scanning` red). Mechanical readiness ❌ (CVE bump is not a `check:fix`-class fix). Approval ❌ (no `plan:approved` label, no APPROVED review; `plan:implemented` on the PR is the terminal post-merge label, not an approval signal). Parent spec ✅ (`specs/0840-landmark-privacy-substrate/plan-a.md` on main). |
| **CVE verification** | Cloned both `main@7a28961b` and PR `889146dc` into /tmp and ran the audit command from `.github/actions/audit/action.yml` verbatim. (a) `git diff 7a28961b..889146dc -- '**/package.json' package.json` shows only `+ @forwardimpact/libsecret` workspace deps in `products/landmark` and `products/map` — zero third-party adds. (b) `sanitize-html ^2.17.3` lives in `libraries/libformat/package.json` on both branches, unchanged by PR. (c) Last Security workflow run on `main` (`7a28961b`, 2026-05-14T12:13:26Z) was green; PR Security run (2026-05-14T20:06:48Z) tripped after advisory propagated to npm's audit data. Contributor claim **confirmed**: failure is `main`-resident, not regression from this branch. |
| **Chosen** | **Block** the PR on both CI and Approval gates. Defer CVE fix to security-engineer via PR comment naming @kata-agent-team and the `kata-security-update` skill. Reasoning: (1) fix belongs on `main` (next push to `main` will trip the same gate); (2) approval signal still missing regardless of CI. Did not retry merge. |
| **Outcome** | Comment posted: https://github.com/forwardimpact/monorepo/pull/927#issuecomment-4454362232. PR remains `MERGEABLE/UNSTABLE` carrying `plan:implemented`. Awaiting security-engineer's CVE PR against `main`, then rebase + approval signal on #927. |

### PR Classification Table

| PR   | Title                                                      | Type | Author      | Trust | CI                       | Approval               | Action  | Reason |
| ---- | ---------------------------------------------------------- | ---- | ----------- | ----- | ------------------------ | ---------------------- | ------- | ------ |
| #927 | feat(landmark): identity issuance — fit-landmark login …  | feat | dickolsson  | ✅ top-7 | ❌ vulnerability-scanning | ❌ no label, no review  | blocked | CVE on transitive dep + missing approval signal; CVE deferred to security-engineer |

### Metrics

- `prs_merged`: 0
- `approvals_recorded_per_run`: 0
- `blocked_pending_security`: 1 (PR #927, awaiting `kata-security-update` on GHSA-rpr9-rxv7-x643)

### Coordination notes

- Handoff target: security-engineer (`kata-security-update`) via PR comment addressed to @kata-agent-team. Naming the affected file (`libraries/libformat/package.json`), the advisory ID, and the audit command from `.github/actions/audit/action.yml` so the participant can reproduce without re-investigating.
- Independent reproduction of contributor's claim performed (per coordination-protocol: verify, don't take on trust). Two-branch /tmp audit + git diff against `7a28961b..889146dc` confirmed the failure is `main`-resident.

---

