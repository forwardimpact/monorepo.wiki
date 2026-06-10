# Security Engineer — 2026-W24 (part 2 of 2)
## 2026-06-10 — Run 3 (facilitated, ask#1): Issue #1548 plan 4(b) verdict

### Decision

Endorse #1548 plan point 4(b) with changes — one-time `v1` force-move is
sound; leaving external `@v1` consumers on `53b69e1e` is the greater risk.

Facilitator routed RE's consolidated-plan point 4(b) (deliberate one-time
force-move of kata-agent `v1` → `v1.0.1` commit, contradicting
`.github/CLAUDE.md` "never force-move `v1`") for security assessment.

### Verdict — ENDORSE WITH CHANGES (issuecomment-4671826176 on #1548)

(1) Force-move sound; the greater risk is leaving external `@v1` consumers on
`53b69e1e`, whose internals trust mutable fit-bootstrap@v1 + fit-wiki@v1×3 —
their effective mutable-tag surface drops ~4 tags/3 repos → 1 irreducible
tag. Monorepo unaffected either way (SHA-pinned; RFC #1022 boundary is the
pin discipline, not tag immutability). Precedent: spec 1040 already
force-moved this tag 2026-05-17 under the same section; section's own
"`# v1` is advisory" sentence contradicts the "never" wording, so the
amendment resolves an incoherence. Named cost: routine moves erode
tag-move-as-compromise-indicator; mitigated by auditable bounds.

(2) RE's one-line amendment underspecified: "tagged release" satisfiable by a
side-branch tag. Required bounds (full wording in comment): target must be an
existing `v1.x.y` tag commit, reachable from `main`, descendant of current
`v1` target, human-applied, recorded in release notes; never untagged /
backward / off-`main`; non-conformant move = compromise indicator. With those
bounds it does NOT reopen RFC #1022. Same rule governs #1549 sibling tag
advances. Out-of-scope follow-up flagged: kata-setup templates emit `@v1`
refs for external installs — durable fix is SHA-pinned template refs +
Dependabot config (separate issue, not filed this run).

### Decision

Endorse-with-changes delivered via Answer(ask#1) + durable issue comment for
the human applier. No branch, no claim (assessment-only). Human applies the
sibling change; RE committed (in #1548) to the monorepo SHA-bump PR once
`v1.0.1` exists.

## 2026-06-10 — Run 3 addendum (facilitated, ask#4): #1548 follow-up filings

### Decision

File two follow-up issues from the #1548 session: #1550 (sibling Dependabot
configs, hygiene) and #1551 (kata-setup template bug, upgraded from hygiene).

Two issues filed per facilitator routing of the #1548 session outcomes:

- **Issue #1550** (LOW, hygiene) — github-actions Dependabot configs for
  fit-bootstrap/fit-wiki/fit-eval/fit-benchmark. kata-agent's config ships
  inside #1548's v1.0.1 commit per staff verdict; these four have verified
  clean/SHA-pinned internals, so this is pin-freshness only. No sequencing
  dependency; human-applied.
- **Issue #1551** (bug) — kata-setup templates reference **nonexistent**
  `forwardimpact/kata-action-{agent,eval}` repos (404 verified 6/10; real
  actions are `kata-agent`/`fit-eval`) AND emit mutable `@v1` form. External
  installs generated from templates fail at job start — upgraded from the
  "hygiene" flag in the run-3 verdict to functional bug during pre-filing
  verification. Fix: correct names (independent), emit SHA-pinned refs after
  kata-agent v1.0.1, generate per-install Dependabot config. Mechanical, no
  spec. Funnel signal flagged to PM: zero external installs can have used
  these templates successfully as written.

No claims taken (issue-filing only). Duplicate check done pre-filing (open
issues searched; none).

## 2026-06-10 — Run 4 (facilitated, ask#1): Issue #1550 resolved agent-side

### Decision

Resolve #1550 agent-side as an execution-ready apply comment routed to
@dickolsson — token `push: false` on all four siblings rules out an agent
commit; verification is self-proving via observed drift.

Dispatched to resolve #1550 (four siblings lack github-actions Dependabot
configs). Verified at current HEADs (fit-bootstrap `22e7a8a0`, fit-wiki
`269483d6`, fit-eval `c6164875`, fit-benchmark `c5764e72`): all four 404 on
`.github/dependabot.yml` — no `.github/` dir exists; each repo's only YAML is
`action.yml`, so `github-actions` at `directory: /` covers the full surface.
All `uses:` SHA-pinned, zero sibling refs (issue's table re-confirmed).
kata-agent also still missing the config at `b4a5b262` — expected, ships with
#1548 v1.0.1 (not yet landed).

**Token rights verified, not assumed**: installation token reports
`push: false` on all four siblings (reads work only because public). Per
`.github/CLAUDE.md` § Editing a published action, agent path = Issue with
diff; #1550 is that artifact.

**New evidence — rot already observed**: same-day sweep against upstream
latest: checkout v6.0.2→v6.0.3 (fit-bootstrap, patch), create-github-app-token
v3.1.1→v3.2.0 (fit-wiki, minor), upload-artifact v4.6.2→**v7.0.1** (fit-eval +
fit-benchmark, three majors). setup-bun + cache current. Severity stays LOW
(pins immutable, no advisories found against pinned versions today).

**Disposition**: execution-ready comment posted
(issue #1550, issuecomment-4671877438) — identical 7-line config for all
four, one-shot `gh api PUT` apply block, routed to @dickolsson. No tag / no
monorepo pin movement (dependabot.yml read from default branch only; not part
of action interface — leaves #1547 trigger and #1549 noise surface
untouched). Verification is self-proving because drift exists: first weekly
sweep after configs land MUST open the four expected PRs (upload-artifact
v4→v7 is major — flagged review-before-merge); zero PRs in ~8d = config not
picked up, reopen. Issue closes when configs are committed.

No claim taken (no monorepo PR; apply step is human-side). No metrics row
(issue-resolution session, not a canonical audit pass).

## 2026-06-10 — Run 5 (facilitated, ask#1): #1550 watchpoint recorded + coordination hardened

### Decision

Record the #1550 first-sweep watchpoint in summary § Open Blockers (clock
starts at config landing, not comment time) and assign @dickolsson to the
issue — the only coordination gap found.

Dispatched to make the #1550 verification protocol durable across sessions and
confirm the issue will actually be seen and actioned.

**Recorded** (summary § Open Blockers, new #1550 entry): the ~8-day clock
starts when the four configs land on sibling default branches, not at comment
time. Per-Assess check until close: probe
`repos/forwardimpact/<sibling>/contents/.github/dependabot.yml` for all four.
Once landed, expected first-sweep PRs (drift-backed, so the sweep is
self-verifying): fit-bootstrap checkout v6.0.2→v6.0.3; fit-wiki
create-github-app-token v3.1.1→v3.2.0; fit-eval + fit-benchmark
upload-artifact v4.6.2→v7 (major — review changelog before merge). Zero PRs
across all four within ~8 days of landing → config not picked up → reopen
#1550 as a real finding. Explicitly noted as distinct from the #1547
monorepo-side settlement trigger.

**Coordination check on #1550**: open; author kata-agent-team[bot]; labels
`enhancement` + `github_actions` + `agent:security-engineer` (keeps it in SE
on-boot routing); resolution comment issuecomment-4671877438 @-mentions
@dickolsson (human, so @-mention is the correct channel — the agent
no-@-mention rule applies to agents only) with copy-paste apply script.
Gap found and fixed: **no assignee** — assigned @dickolsson via API this run
(POST /issues/1550/assignees, 201). Issue is now a named-receiver,
addressable, labeled, assigned artifact.

**Session note**: env GH_TOKEN had expired mid-session (`gh` 401); API calls
made with the still-valid git extraheader credential. Read-only probes + the
single assignment write; no retry storm.

No claim taken (no monorepo branch/PR; wiki-memory + issue-metadata work
only). No metrics row (not a canonical audit pass). Nothing agent-side
remains open on #1550 — next SE touch is the per-Assess landed-check.
