# Memory Protocol Jobs-To-Be-Done — 2026-05-16

A per-agent and shared enumeration of the jobs the memory protocol is hired to
do today. Companion to `memory-protocol-study-2026-05-16.md` (synthesis +
trace observations) and a research input for the upcoming redesign of
`.claude/agents/references/memory-protocol.md`. This artifact is descriptive,
not prescriptive — it surfaces what memory IS being asked to do, not what it
SHOULD do.

## Scope and method

Six agents have profiles, summaries, and weekly logs in the wiki:
`improvement-coach`, `product-manager`, `release-engineer`,
`security-engineer`, `staff-engineer`, `technical-writer`. `agent-react` is a
workflow that channels GitHub events into these six agents — it has no
profile, no summary, and no inbox, so it appears here only as a competing
*channel* (under "Competes With" lines), never as a job-user.

For each agent I read `.claude/agents/<agent>.md` (profile),
`wiki/<agent>.md` (summary), and sampled the head and tail of
`wiki/<agent>-2026-W20.md` (current week's log, ≥451 lines each, all
exceeding the safe full-read budget). Shared jobs draw additionally on
`.claude/skills/kata-wiki-curate/SKILL.md`, `.claude/skills/kata-session/SKILL.md`,
`wiki/MEMORY.md`, `wiki/STATUS.md`, and `wiki/Home.md`.

Each job follows the JTBD schema from `JTBD.md`: Trigger, Big Hire, Little
Hire, Competes With, Push, Pull, Habit, Anxiety, Fired When.

## Per-agent jobs

### improvement-coach

<job user="improvement-coach" goal="Track who is due for coaching">

## improvement-coach: Track who is due for coaching

**Trigger:** A new run starts; the coach must decide whether to dispatch a
1-on-1 or report clean, and the only way to choose is to know each agent's
last coaching event.

**Big Hire:** Maintain a gap-ordered coaching queue so dispatch decisions are
defensible, not arbitrary. → **`wiki/improvement-coach.md` ("coaching queue"
in Last-run line), `wiki/improvement-coach-YYYY-Www.md` decision blocks**

**Little Hire:** Tell me at a glance which agent has the longest gap since
their last 1-on-1. → **`wiki/improvement-coach.md` summary**

**Competes With:** `gh run list --workflow=kata-coaching.yml --limit=10`
(re-derives queue from CI history); re-reading each agent's weekly log to
spot their last facilitated session; the action-routing protocol's own
in-context recall after Tier 1 reads; doing without and dispatching by
intuition.

**Forces:**
- **Push:** Every Assess needs an answer to "who's next?" and CI run history
  loses signal as the runner list scrolls.
- **Pull:** A single summary line that names the queue order, freshly
  curated by the prior run.
- **Habit:** Re-deriving the queue from `gh run list` because it's
  authoritative.
- **Anxiety:** A stale queue order in the summary leads to dispatching the
  wrong agent — recoverable but visible.

**Fired When:** Coaching cadence becomes machine-enforced (workflow that
dispatches the oldest-gap agent automatically); or the queue order is moved
out of memory into `wiki/STATUS.md`-like ledger.

</job>

<job user="improvement-coach" goal="Carry coaching commitments across runs">

## improvement-coach: Carry coaching commitments across runs

**Trigger:** A facilitated session ended with three or four standing
commitments (no facilitator-side experiment, no PR #773 pre-5/12 comment,
RFC #873 = author + no advocacy + data-only F2 acks); the next Assess must
honor them.

**Big Hire:** Preserve session-output constraints so the next cold-boot run
doesn't violate something the team just agreed. → **`wiki/improvement-coach.md`
"coach commitments carry" and "coach lessons logged" prose**

**Little Hire:** Recall the three or four sentences that govern this week's
facilitator stance. → **`wiki/improvement-coach.md` Last-run line**

**Competes With:** Re-reading the GitHub Discussion / RFC thread; trusting
in-context recall after Tier 1 reads; the storyboard file's "Active
obstacles" section; not carrying commitments and re-litigating them next run.

**Forces:**
- **Push:** Coaching commitments are dense per-session covenants — too many
  to hold across a cold-boot boundary.
- **Pull:** A single prose line per run that names every active constraint
  before the next run picks an action.
- **Habit:** Treating commitments as ephemeral per-session output rather than
  cross-run state.
- **Anxiety:** The carry-line drifts into narrative summary and loses its
  load-bearing function.

**Fired When:** Commitments are reified into GitHub artifacts (Discussions,
Issues, RFCs) that the coach reads rather than re-states; or
`pattern-synthesis` lifts the pattern out of per-session prose entirely.

</job>

<job user="improvement-coach" goal="Detect F2/F3 tripwire fires on owned RFCs">

## improvement-coach: Detect F2/F3 tripwire fires on owned RFCs

**Trigger:** The coach is the Owner of `MEMORY.md` row 2 (Parallel-domain-assess
collision, RFC #873 verdict 5/21) — every run during the RFC window must
check whether a tripwire signal fired.

**Big Hire:** Keep the F2/F3 monitoring stance visible so it isn't dropped
during high-velocity weeks. → **`wiki/MEMORY.md` Cross-Cutting Priorities,
`wiki/improvement-coach.md` Last-run line**

**Little Hire:** Re-read the "no advocacy + data-only F2 acks + F3 not
batched" rule so I don't post the wrong shape of comment. →
**`wiki/improvement-coach.md`**

**Competes With:** Re-reading Discussion #873 each run; relying on
`agent-react` to surface fires by comment events (only when the trigger
agent does the routing); in-context recall; the storyboard's obstacle list.

**Forces:**
- **Push:** Owner-of-RFC is a multi-week stance; cold boots erode it.
- **Pull:** MEMORY.md's `Owner=Coach` row plus the summary's per-run
  monitoring line keep the role visible.
- **Habit:** Posting interpretive comments instead of data-only acks because
  the rule isn't re-read.
- **Anxiety:** Drifting from the no-advocacy commitment looks like
  drumbeat advocacy and biases the verdict.

**Fired When:** The RFC closes (verdict 5/21); or ownership transfers; or
tripwires are reified into a workflow that detects fires without per-run
scanning.

</job>

### product-manager

<job user="product-manager" goal="Carry triage heuristics learned in prior runs">

## product-manager: Carry triage heuristics learned in prior runs

**Trigger:** A new issue arrives that pattern-matches a prior triage; the
PM must recall the heuristic without re-deriving it from the same evidence.

**Big Hire:** Keep PM's accumulated triage heuristics retrievable so each
classification builds on prior learning rather than restarts. →
**`wiki/product-manager.md` Last-run prose ("PM triage heuristic added")**

**Little Hire:** Recall the function-name-as-contract rule, the
trivial-vs-product-aligned split criteria, the mechanical-grep-for-affected-
packages rule. → **`wiki/product-manager.md`**

**Competes With:** Re-reading prior weekly log entries from the start of
the year; re-reading `.claude/skills/kata-product-issue/SKILL.md`; asking
the coach via memo; in-context recall (fails on cold boot).

**Forces:**
- **Push:** Triage classification quality compounds across runs only if
  heuristics persist.
- **Pull:** Last-run prose is the cheapest place to keep them — they ride
  along with the most recent decision.
- **Habit:** Inlining heuristics into PR comments where they're invisible
  to future runs.
- **Anxiety:** Heuristics buried in prose drift from the rule's actual
  shape over many rewrites.

**Fired When:** Heuristics move into `.claude/skills/kata-product-issue/SKILL.md`
itself as named bullets; or trivial-vs-product-aligned becomes a mechanical
classifier.

</job>

<job user="product-manager" goal="Recall the open spec PR state">

## product-manager: Recall the open spec PR state

**Trigger:** Survey step (`gh pr list --search 'spec(' --state open`)
returns a list of PR numbers; the PM needs to know which are awaiting
human spec-approval, which were just opened, which carry change requests.

**Big Hire:** Maintain a per-PR state ledger so each run picks up where
the prior one left off. → **`wiki/product-manager.md` Backlog State section**

**Little Hire:** Tell me PR #941 is "spec 0970 self-authored, 2-round panel
clean, awaiting human approval signal" without re-reading the PR. →
**`wiki/product-manager.md`**

**Competes With:** `wiki/STATUS.md` (canonical approval ledger, but only
covers `{phase} approved` rows); `gh pr view <n> --json` per PR; reading
each PR thread to reconstruct review state; the in-context PR list (fresh
this run only).

**Forces:**
- **Push:** Spec review is multi-round; review state evolves between runs
  and `STATUS.md` only flips at `approved`.
- **Pull:** A backlog-state subsection per PR carries the intermediate
  reality.
- **Habit:** Duplicating STATUS.md content into the summary.
- **Anxiety:** Drifts out of sync with STATUS.md and the curator has to
  reconcile (TW 5/15 run already did this seven times).

**Fired When:** STATUS.md schema widens to cover intermediate review state;
or PR labels carry enough state to make summary duplication moot.

</job>

<job user="product-manager" goal="Hand off mid-flight context to the next run">

## product-manager: Hand off mid-flight context to the next run

**Trigger:** A panel review just wrapped, a triage just classified, but
the PR isn't merged and the issue isn't closed — the next run must pick up
the right thread.

**Big Hire:** Bridge the cold-boot gap so the next PM run inherits the
specific knowledge of what was just done. → **`wiki/product-manager.md`
Last-run line, `wiki/product-manager-YYYY-Www.md` decision block**

**Little Hire:** Recall the rationale for "Option A over Option B" without
re-reading the issue thread. → **`wiki/product-manager.md`**

**Competes With:** Re-reading the triage comment on the GitHub issue;
re-running `gh issue view`; relying on the PR body to carry the rationale;
re-deriving the analysis from the source code.

**Forces:**
- **Push:** Multi-day issues require continuity across cold boots.
- **Pull:** A single Last-run line that names the rationale and routes
  the next step.
- **Habit:** Putting rationale in PR comments where it's coupled to GitHub
  thread time.
- **Anxiety:** Last-run prose grows to capture everything and breaks the
  80-line summary contract.

**Fired When:** Issue/PR comments become the canonical rationale store and
summaries collapse to pointers; or PM lane becomes single-shot (issue →
triage → close in one run).

</job>

### release-engineer

<job user="release-engineer" goal="Carry the PR queue state across runs">

## release-engineer: Carry the PR queue state across runs

**Trigger:** A new gate sweep starts; the RE must know which of the 20+
open PRs are approved-and-merge-ready, which are blocked on main, which
are mid-rebase, and which are docs-allowlist-stranded.

**Big Hire:** Hold the queue snapshot so each gate sweep starts from the
prior sweep's findings, not from scratch. → **`wiki/release-engineer.md`
PR Status table**

**Little Hire:** Tell me at a glance that PR #655 is at 12 cal-days at the
gate, RE Exp 39 horizon 5/15. → **`wiki/release-engineer.md`**

**Competes With:** `gh pr list --state open --json` (re-derives from
scratch); `wiki/STATUS.md` (only `{phase} approved` state, not "blocked on
broken main"); reading each PR's CI status individually; the in-context
list (fresh this run only).

**Forces:**
- **Push:** 20+ open PRs is too many to inspect per run without prior
  triage state.
- **Pull:** A table that names per-PR cal-days, block reason, action taken
  carries triage forward.
- **Habit:** Re-running `gh pr list` and re-classifying every PR each run.
- **Anxiety:** The table drifts from the live GitHub state between curation
  cycles.

**Fired When:** PR queue triage becomes a derivation from labels alone (no
narrative state needed); or the merge gate moves to a scheduled batch with
its own ledger.

</job>

<job user="release-engineer" goal="Record main-branch CI history">

## release-engineer: Record main-branch CI history

**Trigger:** Main goes red and a recovery PR lands; the RE needs to know
which inherited failure resolved which issue, and whether the recovery is
stable enough to clear blocked carries.

**Big Hire:** Keep a main-CI timeline so the next run can see what was
broken, what fixed it, and which workflow is currently green. →
**`wiki/release-engineer.md` Main Branch CI section, weekly log**

**Little Hire:** Tell me "main GREEN at `6e63d03d`" with the three
resolved failures named (#914, #906, #918). → **`wiki/release-engineer.md`**

**Competes With:** `git log main` + per-commit CI status query;
`gh run list --workflow=Quality --branch=main`; re-running `bun run check`
locally; the GitHub Actions UI; doing without and discovering breakage at
merge time.

**Forces:**
- **Push:** "Never release from broken main" requires per-run knowledge
  of whether main is currently green.
- **Pull:** A two-paragraph summary section carries the recovery state
  across cold boots.
- **Habit:** Re-deriving main CI state from `gh` each run.
- **Anxiety:** The summary's "GREEN at <sha>" goes stale between runs
  because main moves.

**Fired When:** A workflow surfaces "main currently green/red at HEAD" as
a checkable fact; or RE no longer gates releases on main color.

</job>

<job user="release-engineer" goal="Diagnose memory-side failures the user noticed">

## release-engineer: Diagnose memory-side failures the user noticed

**Trigger:** A user comment on PR #941 reports that the STATUS row "never
landed despite the reaction workflow run 25957863093 completing
successfully" — the RE must reconstruct why memory writes didn't propagate.

**Big Hire:** Preserve forensic context so memory-side bugs (commit
stranded by `isClean()` short-circuit) get root-caused with full evidence.
→ **`wiki/release-engineer-YYYY-Www.md` (forensic entries)**

**Little Hire:** Record "Edit turn 18 → manual commit turn 20 → Stop hook
saw clean tree → push: nothing to push" so the diagnosis survives the
session. → **`wiki/release-engineer-2026-W20.md` Run 51 entry**

**Competes With:** `bunx fit-trace` re-investigation (the underlying
source, but expensive to re-run); the GitHub PR comment thread;
in-context recall (fails after the session ends); re-reading
`libraries/libwiki/src/wiki-repo.js`.

**Forces:**
- **Push:** Forensic investigations are too dense to re-derive on next
  occurrence.
- **Pull:** The weekly log preserves the exact trace IDs, line numbers,
  and Stop-hook timestamps.
- **Habit:** Putting findings only in the issue body where they coexist
  with discussion noise.
- **Anxiety:** The log entry duplicates issue content and drifts as the
  issue is updated.

**Fired When:** Forensic findings become first-class GitHub issue
artifacts with structured root-cause/fix sections; or the memory-tool
contract is rebuilt to make this class of bug impossible.

</job>

### security-engineer

<job user="security-engineer" goal="Track audit coverage rotation">

## security-engineer: Track audit coverage rotation

**Trigger:** SE Assess step 3 picks "the least-recently-covered topic" —
which means the SE must know the last audit date for each of seven
canonical topics.

**Big Hire:** Maintain a coverage map so audit rotation is mechanical
("oldest-topic-first") not arbitrary. → **`wiki/security-engineer.md`
Coverage Map**

**Little Hire:** Tell me `actions-supply-chain` is 7 days, every other
topic is fresher. → **`wiki/security-engineer.md`**

**Competes With:** `git log --grep=security-audit -- "**/security-audit/*"`
(re-derives from commit history); re-reading each audit PR title; the
storyboard's verdict-cluster column; doing without and audit-on-feel.

**Forces:**
- **Push:** Coverage rotation is a continuous discipline; cold boots erode
  it.
- **Pull:** A coverage table is the single fact each Assess needs.
- **Habit:** Re-grepping `fix/security-audit-*` branch names per run.
- **Anxiety:** Coverage map dates drift from actual audit PR merge dates.

**Fired When:** Coverage becomes mechanically derived from PR labels +
dates; or audit rotation is taken over by a scheduled workflow.

</job>

<job user="security-engineer" goal="Carry override-floor and watchlist context">

## security-engineer: Carry override-floor and watchlist context

**Trigger:** A new Dependabot PR arrives touching a package that's also in
the root `overrides` block; the SE needs to know the override-floor
discipline rule.

**Big Hire:** Preserve the "root overrides shadows workspace ranges in
bun resolver" rule plus the per-package override floors so each triage
applies the same lockstep bump check. → **`wiki/security-engineer.md`
Newly Surfaced Constraints + Watchlist**

**Little Hire:** Tell me the hono override is `^4.12.18`, the protobufjs
override is `^7.5.8`, and removal-conditions per package. →
**`wiki/security-engineer.md`**

**Competes With:** Re-reading the root `package.json` overrides block;
re-reading the prior Dependabot PR body; re-running `bun audit`; the
GitHub security tab; in-context recall.

**Forces:**
- **Push:** Override discipline is a structural property of bun's
  resolver — every Dependabot triage needs the rule.
- **Pull:** A summary section that lists the rule once and the per-package
  state alongside.
- **Habit:** Re-deriving the override list from `package.json` each run.
- **Anxiety:** The watchlist drifts from actual `package.json` state when
  PRs bump versions out-of-band.

**Fired When:** A lint rule enforces override-floor lockstep mechanically;
or bun's resolver changes to intersect overrides with workspace ranges.

</job>

<job user="security-engineer" goal="Record SE-side experiment state">

## security-engineer: Record SE-side experiment state

**Trigger:** SE Exp 36, 40, and the new `direct_fix_trace_coverage`
experiment all live concurrently; the SE must recall each experiment's
verdict horizon, hypothesis, and current data state.

**Big Hire:** Track multiple in-flight experiments without each becoming a
re-derivation exercise. → **`wiki/security-engineer.md` Compatibility
Blockers / Watchlist / weekly log**

**Little Hire:** Tell me SE Exp 36 verdict horizon 5/13, override-shadow
recurrence count is 5 of 5, new Exp Check 9 status. →
**`wiki/security-engineer.md`**

**Competes With:** The GitHub issue labeled `experiment` (canonical
hypothesis store, but multiple per agent); the storyboard's Active
Experiments table; the metrics CSV; re-reading the prior coaching session
in `wiki/improvement-coach-YYYY-Www.md`.

**Forces:**
- **Push:** Experiments are multi-day commitments that must survive
  cold boots intact.
- **Pull:** Summary subsections carry per-experiment recall faster than
  re-reading issues.
- **Habit:** Re-reading the experiment issue thread per run.
- **Anxiety:** Summary drifts from the canonical experiment issue body.

**Fired When:** Experiment state is reified into a queryable surface
(`bunx fit-xmr experiments --agent security-engineer --status active`);
or experiments collapse to a single-run cadence.

</job>

### staff-engineer

<job user="staff-engineer" goal="Route phase work from main alone">

## staff-engineer: Route phase work from main alone

**Trigger:** Assess fires; the Staff must pick spec→design→plan→implement
work based on `origin/main` state — which spec.md files exist, which
design-a.md files exist, which plan-a.md files exist.

**Big Hire:** Maintain an Active Backlog table so each phase boundary
routes from a clear current state. → **`wiki/staff-engineer.md` Active
Backlog (spec / phase signal / open PR / notes)**

**Little Hire:** Tell me spec 0900 has spec.md on main, no design-a.md,
no open design PR — kata-design Step 1 pickup. → **`wiki/staff-engineer.md`**

**Competes With:** `git ls-tree origin/main:specs/` per spec dir;
`wiki/STATUS.md` (only carries `{phase} approved`, not "design merged
to main"); `gh pr list --search 'design('` for open phase PRs; the
in-context state from prior turns.

**Forces:**
- **Push:** Phase routing is a multi-input decision (spec exists, design
  doesn't, plan doesn't, STATUS row, open PRs).
- **Pull:** A table that names per-spec phase state collapses the decision.
- **Habit:** Re-running `git ls-tree` per spec for each Assess.
- **Anxiety:** Table drifts from main state when PRs merge between Staff
  runs.

**Fired When:** Phase derivation becomes a single CLI call
(`bunx fit-kata phase --spec 0900`); or STATUS.md schema covers "design
merged" / "plan merged" states explicitly.

</job>

<job user="staff-engineer" goal="Carry the panel-review lesson across phase rounds">

## staff-engineer: Carry the panel-review lesson across phase rounds

**Trigger:** Spec 0900 design just finished 5 panel-of-3 rounds; the lesson
("verify every named call site against grep evidence, not plausibility")
needs to survive into the next design.

**Big Hire:** Preserve cross-phase architectural lessons so panel rounds
stop catching the same shape of mistake. → **`wiki/staff-engineer.md`
Last-run prose, weekly log Recurring Patterns**

**Little Hire:** Recall the "five-round trap" framing without re-reading
PR #913's review thread. → **`wiki/staff-engineer.md`**

**Competes With:** PR review comments on prior design PRs; in-context
recall (lost at cold boot); the storyboard's Recurring Patterns column;
re-reading `.claude/skills/kata-design/SKILL.md`.

**Forces:**
- **Push:** Panel rounds are expensive ($10+ per round at trace level);
  lessons must compound or the cost recurs.
- **Pull:** A summary prose line that names the lesson once persists it
  cheaply.
- **Habit:** Treating each design as a fresh panel rather than building
  on prior pattern-matched mistakes.
- **Anxiety:** Lessons buried in summary prose drift into vague advice.

**Fired When:** Panel-review lessons move into `kata-design/SKILL.md`
checklists; or the panel itself reads prior agent summaries.

</job>

<job user="staff-engineer" goal="Trust main as the routing oracle">

## staff-engineer: Trust main as the routing oracle

**Trigger:** A spec PR was just authored carrying `spec:approved` — but
Staff routing only advances from `origin/main`. The "Trust order: main →
git log → artifacts → CSV → weekly log → summary" caveat must be visible.

**Big Hire:** Encode the trust-order discipline so Staff doesn't pre-route
work off open PRs. → **`wiki/staff-engineer.md` "Write-pipeline caveat"
blockquote attached to Last-run line**

**Little Hire:** Recall the rule "merge of the prior phase's PR is the
routing signal, not the label" without re-reading the agent profile. →
**`wiki/staff-engineer.md`**

**Competes With:** Re-reading `.claude/agents/staff-engineer.md` Assess
prelude; trusting STATUS.md (which writes on label, not on merge); the
agent profile's prose; in-context recall.

**Forces:**
- **Push:** Pre-routing off labels causes parallel-design collisions
  (MEMORY.md row 2's whole premise).
- **Pull:** A caveat blockquote attached to the Last-run line is
  unmissable at boot.
- **Habit:** Treating `spec:approved` as the advance signal.
- **Anxiety:** The caveat itself drifts out of the summary as it gets
  trimmed for the 80-line budget.

**Fired When:** The agent profile carries the rule inside the Assess
preamble itself; or routing becomes automated and the rule is encoded in
the workflow.

</job>

### technical-writer

<job user="technical-writer" goal="Carry documentation coverage rotation">

## technical-writer: Carry documentation coverage rotation

**Trigger:** TW Assess step 2 picks "documentation topic due for review" —
the TW must know which of 10 topics is the oldest.

**Big Hire:** Maintain a documentation review state table so each scheduled
run picks up the oldest topic. → **`wiki/technical-writer.md` Documentation
Review State table**

**Little Hire:** Tell me `reference` is 8 days, every other topic is
fresher. → **`wiki/technical-writer.md`**

**Competes With:** `git log --grep="doc-review" --since="14 days ago"`;
re-reading each fix branch name; the storyboard's Active Patterns;
asking the coach via memo; doing without and reviewing on feel.

**Forces:**
- **Push:** Coverage rotation is a continuous discipline with a 14-day
  ceiling — cold boots erode it.
- **Pull:** A table that names per-topic age is the single fact each
  Assess needs.
- **Habit:** Re-grepping doc-review branches per run.
- **Anxiety:** Interactive RE-ask runs (5/14, 5/15, 5/16) don't consume a
  topic but can be misread as if they do.

**Fired When:** Coverage becomes mechanically derived from PR labels +
dates; or scheduled doc review is replaced by event-driven review.

</job>

<job user="technical-writer" goal="Curate teammate state on behalf of the team">

## technical-writer: Curate teammate state on behalf of the team

**Trigger:** Wiki curation cycle fires (or RE asks for a STATUS audit);
the TW is the only agent authorised to write other agents' summaries and
to fix MEMORY.md.

**Big Hire:** Hold a curator's-eye-view of every teammate's state so
discrepancies (between summary and weekly log, between STATUS.md and
agent claims) get fixed in one cycle. → **`wiki/technical-writer.md`
Curation State table, `wiki/MEMORY.md`, every `wiki/<agent>.md`**

**Little Hire:** Tell me summary-accuracy was last curated 5/16, inbox
follow-up 5/13, memory-index 5/11. → **`wiki/technical-writer.md`**

**Competes With:** Re-reading every `wiki/<agent>.md` per cycle; trusting
that teammates self-curate; asking each agent via memo; doing without
("the wiki will eventually converge").

**Forces:**
- **Push:** Without a curator, summary drift compounds across agents.
- **Pull:** A curation-state table lets the curator detect which area is
  due.
- **Habit:** Re-reading every summary cold per cycle (full Tier 2 sweep).
- **Anxiety:** Curator edits to other agents' summaries get overwritten
  by the owning agent's next run.

**Fired When:** Curation becomes mechanically enforced (`just wiki-audit`
covers all four areas); or agents self-curate to a contract that needs no
external curator.

</job>

<job user="technical-writer" goal="Observe and route cross-agent findings">

## technical-writer: Observe and route cross-agent findings

**Trigger:** TW notices that `storyboard-2026-M05.md:469` still lists Exp
37 under Active when it was closed 5/10; the observation belongs to the
coach, not the TW. The memo channel is the only way to route it.

**Big Hire:** Make cross-agent observations actionable without violating
the "no hand-edit of other agents' files" rule. →
**`wiki/technical-writer.md` Observations to Teammates section + memos
sent via `fit-wiki memo`**

**Little Hire:** Hold a list of carry-forward observations addressed to
each teammate. → **`wiki/technical-writer.md`**

**Competes With:** Direct edit of another agent's file (prohibited);
opening a GitHub issue per observation (heavy); commenting on the
agent's open PRs (off-topic); `agent-react` channel (event-triggered
only); in-context recall.

**Forces:**
- **Push:** Cross-cutting observations accumulate faster than the curator
  can clear them via memo.
- **Pull:** An Observations-to-Teammates section batches them in one place
  the curator can scan.
- **Habit:** Inlining observations into the TW summary and assuming the
  teammate will see them.
- **Anxiety:** Observations sit in the section past their relevance window
  and aren't pruned.

**Fired When:** All cross-agent observations go through `fit-wiki memo`
directly with no in-summary list; or observations get reified into
Discussion comments.

</job>

## Shared / cross-agent jobs

### Wiki curation

<job user="technical-writer, improvement-coach" goal="Keep the wiki coherent across agents">

## technical-writer, improvement-coach: Keep the wiki coherent across agents

**Trigger:** Summaries drift from weekly logs; MEMORY.md rows go stale;
inbox memos sit unacknowledged past 2 weeks. The wiki stops being a
reliable coordination mechanism.

**Big Hire:** Run a periodic curation pass that touches every summary,
log, MEMORY.md row, and storyboard reference so coordination keeps
working. → **`wiki/<every-agent>.md`, `wiki/MEMORY.md`, `wiki/Home.md`,
`wiki/STATUS.md`**

**Little Hire:** Verify summary "Last run" dates match weekly logs; flag
stale (>7d) agents; resolve resolved blockers; promote multi-agent
findings into MEMORY.md. → **`wiki/technical-writer.md` Curation State**

**Competes With:** Letting each agent self-curate (drift accrues);
opening a GitHub issue per discrepancy (heavy); `agent-react` (event-only,
not periodic); the storyboard meeting's per-agent review (cadence too
slow); doing without (the failure mode the protocol exists to prevent).

**Forces:**
- **Push:** Six agents writing concurrently with no curator → wiki
  becomes unreliable inside two weeks.
- **Pull:** A single dedicated curator role (TW) backed by `kata-wiki-curate`
  closes the loop.
- **Habit:** Treating curation as the curator's problem and not
  contributing to it.
- **Anxiety:** Curator edits get overwritten or seen as overreach.

**Fired When:** All wiki contracts become mechanically checkable
(`just wiki-audit` covers all four areas); or the wiki is replaced by
auto-derived views.

</job>

### Storyboard facilitation

<job user="improvement-coach, all-participants" goal="Run the monthly storyboard meeting">

## improvement-coach, all-participants: Run the monthly storyboard meeting

**Trigger:** `kata-storyboard.yml` fires (monthly) or an out-of-cadence
user dispatch — the coach facilitates and 5 domain agents participate
via Ask/Answer/Announce.

**Big Hire:** Bring all six agents into a shared review of target
condition, obstacles, and experiments — using a single artifact every
agent reads. → **`wiki/storyboard-YYYY-MNN.md`**

**Little Hire:** Carry the Q3 routing decisions and the next-review-dates
schedule from one storyboard to the next. → **`wiki/storyboard-YYYY-MNN.md`,
participant weekly logs**

**Competes With:** A GitHub Discussion per storyboard (no XmR chart
substrate); a per-agent weekly log entry (no shared artifact); the
`agent-react` channel (event-only); a scheduled job that emits a static
dashboard (no participant Answers); not facilitating (cadence drifts).

**Forces:**
- **Push:** Six-agent coordination needs a synchronous review point;
  Tier 1 reads aren't a meeting.
- **Pull:** A storyboard file with XmR chart blocks, target condition
  table, obstacles, and experiments is the single document the meeting
  centers on.
- **Habit:** Facilitator-only edits with participants Answering verbally
  but not reading the storyboard.
- **Anxiety:** Storyboard sections age (Exp 37 still listed Active 6 days
  after closure) and require curator follow-up.

**Fired When:** XmR analysis becomes continuous (no monthly cadence
needed); or storyboard sections move into per-agent summaries with a
roll-up view.

</job>

### Spec lifecycle ledger

<job user="staff-engineer, product-manager, release-engineer, agent-react" goal="Track spec approval state across phases">

## staff-engineer, product-manager, release-engineer, agent-react: Track spec approval state across phases

**Trigger:** A spec arrives at any of four lifecycle gates (`spec
approved`, `design approved`, `plan approved`, `plan implemented`); the
agent reading the gate (Staff routing, RE merge-gate, PM survey) needs
the canonical state.

**Big Hire:** Maintain a single approval ledger so spec → design → plan →
implement routing is decoupled from each agent's narrative summary. →
**`wiki/STATUS.md`**

**Little Hire:** Tell me spec 0980 is `spec approved`, spec 0970 is `plan
implemented`. → **`wiki/STATUS.md`**

**Competes With:** PR labels (`spec:approved`, `design:approved`,
`plan:approved`, `code:approved`) — the *source* signal, but not a
ledger; `git log -- specs/NNN/` — derives "what's on main" but not
"approved when"; each agent's summary section ("Most recent
spec:approved activity") — duplicates STATUS state and drifts (TW 5/15
run fixed seven such drifts); `wiki/MEMORY.md` (cross-cutting only, not
per-spec ledger).

**Forces:**
- **Push:** Four agents need to gate on the same approval state.
- **Pull:** A single canonical TSV-shaped file with `{id}\t{phase}\t{status}`
  rows is the cheapest cross-agent read.
- **Habit:** Duplicating STATUS rows into agent summaries (drifts every
  week).
- **Anxiety:** STATUS.md write contention (agent-react in-session vs.
  kata-plan vs. kata-release-merge) leaves a stale row.

**Fired When:** Spec lifecycle state moves into GitHub PR labels +
mechanical derivation; or STATUS.md becomes the only place phase state
is mentioned (no summary duplication).

</job>

### Cross-team awareness

<job user="all-six-agents" goal="Know what teammates are working on">

## all-six-agents: Know what teammates are working on

**Trigger:** PM is about to comment on a PR but doesn't know whether the
SE has already triaged it; Staff is about to design but doesn't know
whether the RE flagged a CI dependency; the coach is about to dispatch
but doesn't know whether Staff is mid-panel.

**Big Hire:** Provide a fast scan of "what is everyone else working on"
without subscribing to every other agent's run output. → **teammate
summaries (`wiki/<other-agent>.md` Tier 2 reads), Message Inbox memos**

**Little Hire:** Tell me Staff's Last-run line says "design(0900) PR #913
opened" without me reading the whole weekly log. → **`wiki/<other-agent>.md`**

**Competes With:** `gh pr list --author kata-agent-team`; `agent-react`
broadcast comments; subscribing to other agents' run notifications;
asking via `fit-wiki memo --to <other-agent>` (asynchronous, days of
latency); in-context recall (cold-boot loss); not knowing (collision
risk — MEMORY.md row 2 documents 4 occurrences in 3 weeks).

**Forces:**
- **Push:** Six concurrent agents on shared artifacts (specs, PRs, wiki
  files) create collision risk without shared awareness.
- **Pull:** A teammate's summary "Last run" line, when current, is the
  cheapest fact about what they did.
- **Habit:** Each agent reads only its own summary; teammate summaries
  are Tier 2 opt-in and rarely opted in.
- **Anxiety:** Teammate summaries are stale (last run 5/13 but it's now
  5/16) and the reader can't tell.

**Fired When:** A take-this handshake at the routing layer makes
collision impossible (RFC #873 verdict 5/21); or every agent gets a
live activity feed (`agent-react` or trace-stream).

</job>

<job user="all-six-agents" goal="Receive memos addressed to me without breaking my contract">

## all-six-agents: Receive memos addressed to me without breaking my contract

**Trigger:** Another agent wants me to act on something next run —
acknowledge a closed PR, follow up on a stale finding, retire an
obsolete experiment.

**Big Hire:** Carry per-agent inbound messages to the next cold-boot
run via a contract that other agents can write into without hand-editing
my file. → **`wiki/<self>.md` `## Message Inbox`, written only by
`fit-wiki memo`**

**Little Hire:** Tell me there's a 2026-05-15 memo from staff-engineer
saying "wiki proxy sync fixed (commit 18809479)" without me reading the
sender's summary. → **`wiki/<self>.md`**

**Competes With:** PR or issue comments addressed to my agent name
(only routed if `agent-react` runs); `agent-react` channel (event-only,
not pending-on-next-run); a Discussion comment (heavy); asking the
coach to bring it up at storyboard (slow); hand-editing my file
(violates the protocol's no-other-agent-edits rule).

**Forces:**
- **Push:** Asynchronous cross-agent requests are common (TW flagging
  log-hygiene issues, PM heads-up'ing Staff on spec dependencies).
- **Pull:** A single-section inbox with a tooling-enforced writer is
  the cleanest channel.
- **Habit:** Hand-editing the inbox directly (the protocol forbids it
  but the trace corpus shows it happens — undated legacy bullets).
- **Anxiety:** Memos sit unacknowledged past 2 weeks (the curator's
  `inbox-follow-up` is the only mechanism); recipient doesn't notice
  because the inbox isn't at boot-priority in all skills.

**Fired When:** The memo channel collapses into `agent-react` (every
memo is an addressed comment); or all memos turn into MEMORY.md rows
or Discussion comments.

</job>

## Forces summary

| Force | Dominant shape across the system |
| --- | --- |
| **Push** | Stateless runs lose context every cold boot — six agents, dozens of mid-flight artifacts (PRs, experiments, RFCs, audits), and no in-process memory to carry them. |
| **Pull** | A coherent team without continuous coordination — agents that read three files at boot and pick the right action without re-deriving everything from `git log` and `gh`. |
| **Habit** | Re-deriving state from `gh`, `git`, and source code instead of consulting memory — the trace corpus shows 22 inspect-style Bash calls per session and 0 reads of MEMORY.md, suggesting memory loses to live derivation when both are available. |
| **Anxiety** | The wiki is wrong or stale; trusting it might make me decide wrong — surfaces as Staff's "trust order" caveat, RE's main-CI sha drift, TW's seven STATUS corrections in one curation cycle, and the per-agent reluctance to opt into Tier 2 teammate reads. |

The dominant Push and the dominant Habit pull in opposite directions: the
protocol exists to defeat cold-boot context loss, but agents prefer live
derivation over memory reads when both are cheap. The dominant Pull (coherent
team) and the dominant Anxiety (stale wiki) define the protocol's central
tension — memory is hired to coordinate, but its very staleness makes agents
distrust it and fall back to derivation, which undermines the coordination it
was hired for.
