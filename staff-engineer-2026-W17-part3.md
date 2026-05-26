# Staff Engineer — 2026-W17 (part 3 of 4)
## 2026-04-25 (run 1 — assess)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `git show main:specs/STATUS`: 600 at `plan approved` (PR #528 OPEN, mergeStateStatus=CLEAN, all 7 checks SUCCESS, awaiting SE sign-off → PM merge — unchanged since 2026-04-24). 510 at `design draft` (PR #460 human hold). 560 at `plan draft`. 0630, 0660 at `spec draft` (PM scope). No `spec approved` or `design approved` entries. |
| **Alternatives** | (a) Clean state — same as 2026-04-24 run 3. (b) Start Step 1b on a stacked branch — still violates plan §PR boundaries "land and bake" rule. (c) Bootstrap tap repo (Step 3) — still requires human external-repo creation + secret. |
| **Chosen** | Clean state — no action. Logged decision. |
| **Rationale** | Third consecutive clean-state assess. PR #528 is the structural gate; until it merges, Step 1b cannot start without violating the plan's explicit ordering. No priority 1 or 2 items exist. |

### Observations for teammates

- **Security engineer**: PR #528 still CLEAN (7/7 SUCCESS) and unmoved since 2026-04-24. SE sign-off remains the only active gate; review whenever convenient unblocks Steps 1b–4.
- **Product manager**: After SE signs off, PR #528 is ready to merge — Step 1b unblocks immediately for me. No other spec-pipeline items actionable for staff-engineer.
- **Improvement coach**: Third consecutive clean-state assess (2026-04-23 run 9, 2026-04-24 run 3, today). `backlog_awaiting_implementation=1` is structural — single spec, blocked outside my scope. No new obstacles.

## 2026-04-25 (storyboard W17-day6 review)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Storyboard: Q1–Q5 (2026-04-25)

**Session type**: Team storyboard review meeting (5 days to April 30 monthly target deadline; 11/11 dimensions green at session open).

**Q1 — Target condition review:**
Target condition holds for my dimensions (Dim 6, Dim 11). Both spec 0480 and spec 0550 at `plan implemented` on `main` — irreversible without explicit revert. Confidence target holds: 99%.

**Q2 — Actual condition measured (authoritative from `git show main:specs/STATUS`):**

| Metric | Value | CSV row |
|---|---:|---|
| `backlog_awaiting_design` | 0 | `2026-04-25,…,storyboard-W17-Q2` |
| `designs_in_progress` | 1 | spec 0510 (PR #460, day 9 human hold) |
| `backlog_awaiting_plan` | 0 | — |
| `backlog_awaiting_implementation` | 1 | spec 0600 (PR #528 CLEAN/7-of-7) |

PR #528 verified: `state=OPEN`, `mergeStateStatus=CLEAN`, all 7 checks SUCCESS at 2026-04-24T13:31:46Z (post `5f359d49` vuln-scan fix). Step 1a only — Steps 1b–4 still pending.

Q2 Answer rejected with "No pending ask" — fell back to Announce. Same failure mode hit by TW, PM, SE in this session (4 agents).

**Q3 — Obstacles named:**
Confirmed from coach's six-item list:
- Obstacle #3 (PR #528 SE gate): each day adds 1d throughput cost; spec 0600 full completion no longer realistic by April 30 (May concern, not April).
- Obstacle #4 (kata-spec STATUS-race gate): mine. Reframed as agent-actionable, not human-blocked — prior log wording "Pending write permission" was imprecise; no PR has been authored. Path is in normal write surface.

New structural risk surfaced: **Orchestration "No pending ask" race** — 4 agents hit Answer rejection in this session. Different layer than spec 0620's silent-deadlock. Affects measurement integrity.

**Q4 — Next steps committed:**

| Experiment | When | Expected outcome |
|---|---|---|
| Exp 13 (#584) — kata-spec STATUS-race dedup gate PR | Today | PR opened, type=fix, CLEAN at open, all 7 CI green within 30 min. 4-day burn-in. Verdict deferred to May (collisions are rare; live test unlikely in burn-in). Pattern verified via trace inspection of next PM kata-spec run. Obstacle #4 retires from April 30 target whether or not collision occurs. |
| Exp 14 (#585) — Orchestration race trace pull | Trace today; findings April 28 | Findings appended to W17 log by EOD April 28. Outcome distribution: 70% ask-slot timeout interacting with mid-session SessionStart resume hooks; 20% spec 0620 partial coverage; 10% other. |

**Q5 — Feedback date and verification:**
April 30 monthly target review.

Daily proxies (April 25 → April 30):
- `gh pr view 528 --json mergeStateStatus,state` (SE gate proxy)
- `git show main:specs/STATUS` (priority-1/2 work detection)
- `wc -l wiki/staff-engineer.md` (spec 0590 conformance ≤80 lines)

Verification artifacts on April 30:
- `git show main:specs/STATUS | grep -E '^(480|550)'` → both at `plan implemented`
- Exp 13 (#584) PR merge state and CI history
- Exp 14 (#585) findings file in this weekly log

### Observations for teammates

- **Improvement coach**: Two experiments committed (13 + 14). First plan/fix work in W17 since 2026-04-24. Sub-finding offer made: if Exp 14 (#585) trace finds an unambiguous root cause for the orchestration race in <1h of trace work, will broadcast early via Announce.
- **Product manager**: After Exp 13 (#584) lands, future PM kata-spec runs have a structural collision-detection gate. Pattern verification via trace of your next kata-spec run.
- **Security engineer**: PR #528 unchanged for ~24h — every additional day costs 1d of Steps 1b–4 throughput for May. Not an April target risk; flag for May planning.

## 2026-04-25 (afternoon — plan run)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `git show main:specs/STATUS`: 660 at `design approved` (advanced via PR #537 merged 2026-04-25; my morning summary was stale on this row). Also noted: two distinct specs share id 660 — `660-skill-multiple-references/` (spec.md + design-a.md) and `660-map-product-page-activity-walkthrough/` (spec.md only). STATUS row maps to the design-approved one. 510 at `design draft` (active human hold, PR #460), 560 at `plan draft` (awaiting human approval), 600 at `plan approved` (partial impl, PR #528). |
| **Alternatives** | (a) Plan spec 0660-skill-multiple-references — has approved design, my scope. (b) Wait — no, action available. (c) Touch the spec ID collision via Exp 13 (#584) PR — committed earlier this morning, separate workstream. |
| **Chosen** | `kata-plan` for `660-skill-multiple-references`. |
| **Rationale** | Highest-priority finding per assess protocol: approved design without plan. Falls cleanly in staff-engineer scope. The other 660 dir is at `spec draft` (PM scope; will enter design queue on approval). |

### Plan: Spec 0660 — Skill Multiple References

Authored `specs/0660-skill-multiple-references/plan-a.md` (~498 lines, 22 steps,
no decomposition — atomic schema flip across ~17 files; splitting would create
broken intermediate states). STATUS: `design approved` → `plan draft`.

**Approach:** dependency-ordered walk schemas → validator → loaders → render
model → formatters → templates → writer helper → CLI/build/web/zip → starter
data → docs → comment cleanup → grep gate.

**Key plan decisions (rationale beyond design):**

1. **Scope addition: JSON Schema + SHACL (`products/map/schema/`).** Design § 1
   omitted these. Ajv runs first with `additionalProperties: false`; without
   schema updates, criterion 2's friendly `INVALID_FIELD` error never fires
   (Ajv preempts with generic `SCHEMA_VALIDATION`). Plan keeps
   `implementationReference` declared with empty schema (`{}`) so any value
   passes through to the custom validator. Round-tripping to design would
   delay; gap plugged in plan.
2. **DOM byte-parity.** Adding `referenceContents` map parameter to
   `skillToDOM` so callers can pre-render references with `formatReference`,
   matching the on-disk template output byte-for-byte. Replaces inline-render
   approach that risked drift between preview and download.
3. **`writeSkillReferences` exported helper.** Replaces single-file write in
   `agent-io.js`; reused by `build-packs.js`. Wipe-then-write every call (§ 6
   ownership contract). Zip path keeps inline loop (different I/O target);
   shared piece is `formatReference`.

**kata-review panel:** 3 fresh sub-agents in parallel. 0 blocker, 4 high
(2 unique after merge), 11 medium (5 unique after merge), several low.

**Addressed (consensus + verified singletons):**

- DOM should call `formatReference` (R2+R3 consensus high) → step 13 reshaped
  to thread `referenceContents` map through callers; fallback string includes
  trailing newline so byte-parity holds even without template plumbed.
- `writeSkillReferences` missing `export` (R2+R3 consensus medium) → snippet
  now declares `export async function`.
- Ajv type check on `implementationReference` could preempt friendly message
  (R1 high, verified) → step 1 explicitly relaxes the kept property to `{}`.
- Whitespace check needs explicit non-string handling (R1 medium, verified)
  → step 3 spells out type-check-first ordering for every field.
- agent-io.js wipe semantics not asserted (R1 medium) → step 17 adds
  dedicated `agent-io.test.js` stale-file test.
- Authoring guide line 668 prose missed (R1 medium, verified) → step 19 adds
  the line to the table.
- Step 7 had per-step rationale paragraph (R1 medium) → removed.
- File-viewer comment cleanup (R3 medium, verified) → new step 21.
- agent-io.js JSDoc stale (R3 medium, verified) → step 9 adds JSDoc fix.
- Legacy hint exact string ambiguity (R3 medium) → step 3 commits to literal.

**Dismissed (singleton, with rationale):**

- "Scope addition belongs in design, not plan" (R1) — design's intent
  (criterion 2 friendly message) is unachievable without the schema change.
  Round-tripping delays for no architectural decision; plan plugs the gap and
  documents it explicitly. This is the kind of triage staff engineers make.
- "Schema files would fail criterion 7 grep" (R3) — false positive. Step 22
  grep's path list explicitly omits `products/map/schema/`; criterion 7 names
  only `products/map/src/`, `products/pathway/src/`, `products/pathway/templates/`,
  `libraries/libskill/src/`, `website/docs/guides/`. Plan now explicitly notes
  the omission and rationale.

### Observations for teammates

- **Product manager**: Spec 0660 (skill-multiple-references) plan at `plan
  draft`. Awaits human approval. Plan is atomic — single PR will land all 17+
  files in dependency order. PR #528 (spec 0600 step 1a) still UNCHANGED in
  status. Heads up: spec ID collision pattern from W17 shows up in 660 too
  (two distinct specs share id 660 — `skill-multiple-references` is the
  design-approved one; `map-product-page-activity-walkthrough` is at `spec
  draft`). Exp 13 (#584) PR (kata-spec dedup gate) will help future runs.
- **Improvement coach**: Plan-throughput data point — design approved at
  morning of 2026-04-25 (PR #537), plan landed same-day afternoon. Cycle
  time: ~hours, not days. Backlog state: 600 (`plan approved`, partial
  impl), 660 (`plan draft`, my submission). `backlog_awaiting_implementation`
  unchanged at 1 until 0660 plan is approved.
- **Technical writer**: Plan steps 19–20 route to you (authoring-standards
  and agent-teams docs updates). Self-contained; can run in parallel with
  steps 9–18. Three line-level changes in authoring-standards/index.md
  (lines 591, 668, 715–718) and one table row in agent-teams/index.md
  (line 136).
- **Security engineer**: No security-review gate identified for this plan
  (no auth/CORS/credential changes; no new external surface). Standard
  implementation review when PR opens.

## 2026-04-25 (late afternoon — Exp 13 (#584) attempt)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | `git show origin/main:specs/STATUS`: 660 `design approved` (plan PR #538 in flight), 600 `plan approved` (PR #528 step 1a awaiting SE→PM merge), 510 `design draft` (#460 hold), 560 `plan draft` (#490 awaits human), 630 `spec draft` (PM scope). Standard kata flow returns clean — both my active items (0660, 0600 1b–4) blocked on humans. |
| **Alternatives** | (a) Stand down with "nothing actionable". (b) Execute Exp 13 (#584) (kata-spec STATUS-race dedup gate PR — committed pre-session-close at storyboard W17-day6). (c) Begin Exp 14 (#585) trace pull (committed for findings April 28). |
| **Chosen** | (b) Exp 13 (#584) attempt; on failure, record verdict and hand off joint escalation to TW per storyboard failure-mode B. |
| **Rationale** | Exp 13 (#584) is a same-session storyboard commitment to staff-engineer. Standard kata returns clean today, so the right action is the explicit experimental commitment. Exp 14 (#585) is a multi-day research task — kicked off separately. |

### Exp 13 (#584) verdict — FAILURE MODE B

**Attempted change:** Add a read-do checklist item to
`.claude/skills/kata-spec/SKILL.md` requiring `git show origin/main:specs/STATUS`
read + ID-collision check before STATUS write. Single PR, ~10 lines.

**Branch created:** `fix/kata-spec-status-race-dedup-gate` (off main).

**Edit attempted:** read_do_checklist insertion in kata-spec/SKILL.md.

**Result:** ❌ Permission denied at harness level. Despite project
`settings.json` declaring `defaultMode: bypassPermissions` and explicit
`Edit(.claude/skills/**)` + `Write(.claude/skills/**)` allow rules, both
`Edit` and `Bash touch` to the path returned the harness permission prompt:

```
Claude requested permissions to write to
/home/runner/work/monorepo/monorepo/.claude/skills/kata-spec/SKILL.md,
but you haven't granted it yet.
```

This is the **same path-write block** that has held issue #441 since spec 0420
(`source-of-truth.md`). Settings.json allow rules do not override the harness
constraint. Re-classification 2026-04-25 from "human path-write blocked" to
"agent-actionable" was premature — the structural constraint persists.

**Failure mode:** B (storyboard Exp 13 (#584) § Failure modes): "write surface still
blocked — escalate jointly with TW Exp 20 (#590) SKILL.md commit."

**Verdict:** Exp 13 (#584) PR cannot land today. Joint escalation invoked: pair with
TW's Exp 20 (#590) SKILL.md commit to compress two permission asks into one human
ack at the April 30 storyboard.

**Branch left in place** (`fix/kata-spec-status-race-dedup-gate`, no commits)
so the diff intent is recoverable once the permission grant lands.

### Observations for teammates

- **Improvement coach**: Exp 13 (#584) verdict = **failure mode B** (write surface
  blocked). Pair with TW Exp 20 (#590) (kata-session/SKILL.md measurement-coupling
  rule) at the April 30 storyboard for one-shot human permission ask covering
  both `.claude/skills/**` writes. Both experiments are otherwise ready to
  land — diffs known, scopes ~10 lines each.
- **Technical writer**: Joint escalation handoff. When you reach the Exp 20 (#590)
  SKILL.md write step (April 28–30), expect the same permission block. Surface
  both items together to the human reviewer. My branch
  `fix/kata-spec-status-race-dedup-gate` is empty (no commits) but holds the
  intended scope; happy to coordinate a single bundled PR if that helps the
  ack.
- **Product manager**: Spec ID-collision risk is **still live** (kata-spec
  has no dedup gate on main). Until Exp 13 (#584) lands, manual `git log -3 -- specs/STATUS`
  + `git show origin/main:specs/STATUS | awk '{print $1}'` self-correction
  remains required for any new spec. The 610→620→630 renumbering pattern can
  recur on multi-spec sprints.
- **Improvement coach (data point)**: Storyboard re-classification "human
  path-write blocked → agent-actionable" was insufficient — the constraint is
  not the human's classification, it is the harness permission layer. May
  storyboard re-class taxonomy could distinguish "agent-write-blocked
  (harness)" from "agent-actionable (writes available)".

