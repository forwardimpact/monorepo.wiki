# Kata Instruction-Removal Analysis

**Date:** 2026-06-03
**Author:** Claude (interactive research session)
**Status:** Proposal — not yet specced or approved

> A related but separate proposal lives at
> `wiki/kata-simplification-analysis-2026-06-03.md`. This document stands on its
> own; read the two independently.

## Background

The **Kata Agent Team** is an autonomous, continuously-improving agent team that
runs a daily Plan-Do-Study-Act (PDSA) cycle. Agents write specs (Plan), ship
features (Do), study their own execution traces (Study), and act on findings
(Act). It is the implementation of two upstream standards: `MONOREPO.md`
(repository structure) and `COALIGNED.md` (an eight-layer instruction
architecture, L0 system prompt → L7 checklists, whose governing rule is *no
layer restates another*).

The system today comprises, in round numbers:

- **6 agent personas** — staff-engineer, release-engineer, security-engineer,
  product-manager, technical-writer, improvement-coach. Each profile carries a
  persona/voice section plus scope constraints.
- **16 `kata-*` skills**, one per PDSA phase (or none for utilities): a four-step
  spec chain (`kata-spec` → `kata-design` → `kata-plan` → `kata-implement`),
  operational skills (`kata-release-merge`, `kata-release-cut`,
  `kata-security-update`), study skills (`kata-security-audit`,
  `kata-product-issue`, `kata-interview`, `kata-documentation`,
  `kata-wiki-curate`, `kata-pattern-synthesis`), and utilities (`kata-review`,
  `kata-session`, `kata-setup`).
- **5 agent references** — `approval-signals.md`, `coordination-protocol.md`,
  `memory-protocol.md`, `metric-class-guidance.md`, `self-improvement.md`.
- A **harness** (`libeval`) providing run/supervise/facilitate/discuss modes and
  an async Ask/Answer/Announce tool surface; **shared memory** (`libwiki` +
  `wiki/`); and **six surfaces** (IDE, cron shifts, GitHub Issues, GitHub PRs,
  GitHub Discussions, MS Teams).

### The four goals driving this analysis

The maintainers want the system to:

1. **(a)** Be grounded in Toyota Kata and process behavior (the five coaching
   questions, XmR control charts that separate signal from noise).
2. **(b)** Be built around spec-driven development (the spec → implementation
   contract, with approval recorded in `wiki/STATUS.md`).
3. **(c)** Be available over many surfaces (the harness above).
4. **(d)** Be very simple.

### The steering principle

> As foundation LLMs improve, we want to steer less and unlock the inherent
> capability that foundation models bring.

This principle is the cutting tool. The instructions worth keeping are not the
ones that make the system *work today*; they are the ones that encode
**decisions the system owns** and that a smarter model cannot supply for itself.

## The filter

For every instruction, ask one question:

> Does this encode a **decision the system owns** — a boundary, gate, contract,
> or invariant that other parties depend on and cannot be re-derived from
> context — or is it **teaching the model how to think or act** — a procedure, a
> habit, a persona, a recipe?

**Keep the first.** It is the system's identity; a capable model can't supply it
because it is a *choice*, not a competence.

**Cut the second as models improve.** It is steering that a strong foundation
model already brings.

Mapped to the four goals, the filter sorts load-bearing content from
scaffolding:

| Goal                         | Load-bearing (keep)                                   | Scaffolding (cut)                           |
| ---------------------------- | ----------------------------------------------------- | ------------------------------------------- |
| (a) Toyota Kata / process    | Five questions, XmR signal-vs-noise, storyboard, traces | The metric change-control bureaucracy       |
| (b) Spec-driven              | Approved-spec gate, spec→implementation, STATUS record | The design→plan intermediate ladder; review-panel protocol |
| (c) Many surfaces            | libeval modes, wiki memory, bridges                   | Surface-specific procedural elaboration     |
| (d) Very simple              | —                                                     | This is the objective function for cutting  |

## Proposed removals, ranked by leverage

### 1. Collapse the four-phase ladder to two: spec → implement

`kata-design` and `kata-plan` (and the `design-a.md` / `plan-a.md` artifacts,
their two `STATUS.md` phases, and two approval gates) exist to scaffold a weaker
model and to give humans intermediate redirect points. A strong model goes from
an approved spec to an implementation PR where **the diff is the plan made
concrete and reviewable**. WHICH/WHERE and HOW/WHEN are precisely the reasoning
a capable model now does internally.

- **Keep:** the human-gated spec (WHAT/WHY) and the implementation.
- **Drop:** the mandatory middle. Allow an *optional* design note only when
  architecture is genuinely contested.
- **Cost:** two cheap human intervention points disappear — a wrong spec
  surfaces at PR review instead of design review. This leans against "steer
  less" only if the spec gate isn't trusted. **Requires explicit sign-off.**

### 2. Remove `kata-review` as a skill

Its entire reason to exist is structural: a leaf that "prevents the review loop
from recursing." Recursion management is scaffolding against a model that can't
track its own sub-agent depth. Review is a *capability*, not a procedure.

- **Replace** the skill, its caller-protocol, and the panel machinery with one
  line: "get a fresh-context second opinion before opening the PR."

### 3. Delete the metrics change-control subsystem

The **eight named repair moves** (producer-rehoming, stock-vs-flow-recast, …),
the **redefinition-file YAML schema** (`verdict_horizon`, `cohort_readout`,
`denominator_effect`), the **no-silent-redefinition rule**, the **canonical-11
detection** rules, and **`metric-class-guidance.md`** are a heavy process *about*
process. Goal (a) is served by the simple part — record to CSV, analyze with
`fit-xmr`, read it at the storyboard.

- **Keep:** one sentence — "don't silently redefine what you're measuring; note
  the change at the storyboard."
- **Drop:** the taxonomy, the schema, the detection rules, and
  `metric-class-guidance.md`.

### 4. Collapse the persona roster toward boundaries, not characters

The voice sections — "what happens at 3 AM when it breaks," signature emoji —
are pure steering: they tell a capable model how to role-play rather than letting
it do the work. The *scope constraints* are different.

- **Keep as genuine system boundaries:** release-engineer as **sole merge
  point**; **spec approval is human-only**.
- **Cut:** the persona/voice flavor. product-manager, technical-writer, and
  staff-engineer largely converge on "read the system state, find the
  highest-value structural work, write a spec or a fix." Consider fewer agents
  defined by *what they may not do* (merge, approve) rather than *who they
  pretend to be*.
- **Cost:** loss of trace-attribution-by-persona and some of the Kata "theater"
  that makes the storyboard legible. **The most opinionated cut — requires
  explicit sign-off.**

### 5. De-duplicate the approval signal

It is stated in five places: `KATA.md` § Approval Signal,
`coordination-protocol.md` § Approval signal, the whole of `approval-signals.md`,
`kata-spec` § Approval, and `kata-release-merge` § Step 6. `COALIGNED.md`'s own
rule is *"no layer restates another"* — this violates it.

- **Collapse** to one canonical statement (STATUS is the record; humans
  originate spec/design approval; merge reads it) plus pointers. A clean win the
  system's own standard already endorses.

### 6. Strip command transcripts inside operational skills

`kata-release-merge`, `kata-release-cut`, `kata-security-update`, and
`kata-wiki-curate` are written as numbered recipes with exact `gh`/`git`
keystrokes. The **gates and policies** are the content and must stay; the
keystrokes are steering a model that already knows `gh`.

- **Remove** the transcripts; **keep** the gates. (This removes *instructions
  within* skills, not the skills themselves.)

### 7. Slim the routing and habit nudges

`memory-protocol.md`'s four-level on-boot routing ladder, skip-self rule, and
"Tool-vs-Memory Habit" section, plus `coordination-protocol.md`'s "decision
questions in order" and gh-command examples, teach a model how to prioritize and
where to post.

- **Keep** the cheap deterministic contracts (read `MEMORY.md` + `fit-wiki
  boot`; the channel-by-output-type table).
- **Cut** the algorithm and the habit-coaching; a capable model handed memory
  plus repo state picks the highest-value work without a priority ladder.

### 8. Mark `self-improvement.md` / `fit-selfedit` as scheduled-for-deletion

By its own text it retires when upstream bug
[claude-code#38806](https://github.com/anthropics/claude-code/issues/38806)
lands. It is the cleanest example of the category — instructions that exist only
to compensate for a tooling limitation.

- **Not removable today**, but it is the canary: anything written to work around
  a model or tool weakness should carry a deletion trigger.

## What survives — the irreducible core

- **Trust boundary:** sole merge point + human-only spec approval + STATUS as
  canonical record.
- **Spec contract:** approved spec (WHAT/WHY) → implementation, reviewable as a
  diff.
- **Kata loop:** five questions, XmR, storyboard, traces.
- **Memory + coordination contracts:** read `MEMORY.md` + boot; channel-by-output
  mapping.
- **The harness:** libeval modes, wiki memory, bridges — what actually delivers
  "many surfaces."

## The honest tension

Every cut above trades **legibility and auditability** for **simplicity and
model headroom**. The system's current elaborateness buys "any human can audit it
in minutes" — a real, advertised property. Aggressive cutting buys "less to
maintain, fewer failure modes, more room for the model to be smart." The stated
goals (especially *very simple* + *steer less*) lean decisively toward the
latter.

Cuts **#1** (collapse the phase ladder) and **#4** (collapse the persona roster)
are where the legibility cost is highest and need explicit sign-off. Cuts **#5**
(de-duplicate approval) and **#3** (delete the metrics bureaucracy) are the
lowest-regret starting points — standard-endorsed and persona-/phase-neutral.
