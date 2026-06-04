# Kata Component Analysis (2026-06-03)

A discussion-stage **component analysis** of the Kata Agent Team: which whole
**architectural components** — surfaces, services, libraries, skills,
workflows, and agent personas — the system could **remove** to better serve
three stated goals. The unit of analysis here is the component, not the
instruction: every move below deletes or collapses a structural unit you could
draw as a box on the architecture diagram. Its companion,
[`kata-instruction-analysis-2026-06-03`](kata-instruction-analysis-2026-06-03),
takes the same goals down to the instruction level — which prompts, references,
and checklist items to cut so the system steers less and leans on inherent
model capability. The two are complementary: this one shrinks the parts list,
that one thins the words inside the parts that remain.

Nothing here is approved or implemented — it is a proposal corpus for a future
spec/design/plan chain. Authored in an interactive session at the request of a
trusted human (dick.olsson).

**The three goals this analysis optimises for:**

1. Grounded in **Toyota Kata** and **process behavior** (XmR / Wheeler charts).
2. Built around **spec-driven development**.
3. As **simple as possible**.

---

## Background — what this is about

The **Kata Agent Team** is the autonomous, continuously-improving agent team
that runs this monorepo as a daily **Plan-Do-Study-Act (PDSA)** cycle: agents
plan by writing specs, ship features, study their own execution traces, and act
on findings. It currently spans **six surfaces** (IDE, scheduled shifts, GitHub
Issues, GitHub PRs, GitHub Discussions, MS Teams), **six agent personas**
(staff-engineer, release-engineer, security-engineer, product-manager,
technical-writer, improvement-coach), **four workflows** (`kata-shift`,
`kata-storyboard`, `kata-coaching`, `kata-dispatch`), and **sixteen skills**.
The canonical reference, read by every agent at the start of every run, is
[`KATA.md`](https://github.com/forwardimpact/monorepo/blob/main/KATA.md); it
sits on two upstream standards, `MONOREPO.md` (repository structure) and
`COALIGNED.md` (the eight-layer L0–L7 instruction architecture).

A few terms used below, for a reader arriving without that context:

- **Toyota Kata** — grasp the current condition, set a target condition,
  experiment toward it (Mike Rother). The improvement-coach runs it via five
  questions in `kata-session`.
- **Process behavior / XmR** — Wheeler/Vacanti control charts (`fit-xmr`) that
  separate signal from noise in the team's metrics.
- **Spec-driven development** — every change flows
  `spec → design → plan → implement`, gated by an approval ledger in
  `wiki/STATUS.md`.
- **`fix/` vs `spec/`** — mechanical fixes ride `fix/` branches; structural
  changes ride `spec/` branches. They never share a PR.

This is a **snapshot** taken on 2026-06-03; the system evolves, so verify each
observation against the current tree before acting on it.

---

## Headline finding: the simplicity claim is already self-contradicted

`KATA.md` § Simplicity asserts "No additional infrastructure… no databases, no
queues, no custom servers." But the six-surface design requires exactly that.
The bridge surfaces (MS Teams, GitHub Discussions) are backed by custom
servers and a library:

- `services/bridge`, `services/ghbridge`, `services/msbridge`
- `libraries/libbridge` (callback registry, durable per-thread state,
  resume-trigger contract)
- `libeval` discuss mode (`Recess` / `Adjourn`)

The gap between the stated principle and the built reality is the richest vein
to mine. Closing it restores the system's own promise.

---

## The load-bearing core (do NOT remove)

The three goals define a spine that must stay intact:

- **(a) Toyota Kata + process behavior** — improvement-coach · `kata-session`
  (the five questions) · `kata-storyboard` + `kata-coaching` · metrics CSVs +
  `fit-xmr`. The XmR charts *are* "process behavior." Well-built; keep.
- **(b) Spec-driven development** — staff-engineer · `kata-spec` →
  `kata-design` → `kata-plan` → `kata-implement` · `STATUS.md` approval
  lifecycle · `kata-review` (a deliberate leaf that prevents review recursion).
- **Safety substrate** — release-engineer trust gate + `kata-release-merge` /
  `kata-release-cut`; memory-protocol / wiki; the COALIGNED eight-layer model
  (the layer model *is* the simplicity discipline).

`fit-selfedit` looks like cruft but is a forced workaround for upstream
claude-code#38806 and self-retires when that lands — leave it.

Everything below is outside that spine.

---

## Tier 1 — High leverage, clean fit with all three goals

### 1. Cut the two bridge surfaces (MS Teams + Discussions auto-reply)

Six surfaces → four. `msbridge`, `ghbridge`, `bridge`, `libbridge`, and
`libeval` discuss mode exist solely so agents can hold multi-day threaded chats
in Teams and Discussions. None of it serves Toyota Kata or spec-driven
development; it is the bulk of the "custom server" infrastructure that breaks
the simplicity claim. IDE + scheduled shifts + Issues + PRs covers the entire
PDSA loop.

- *If RFC-style debate is still wanted:* keep GitHub Discussions as a **human**
  channel and route agent RFCs through labeled issues. You lose the live
  agent-in-Teams feature, not the coordination channel.
- **Biggest single simplification available.**

### 2. Remove `kata-interview` (skill + 4 references, ~450 lines)

A JTBD switching interview that tests **Forward Impact products** — it pulls in
`fit-terrain`, `supabase`, and `fit-map substrate` to stage synthetic personas.
That is product QA, not the team improving its own work. Already flagged "not
part of scheduled runs." It wears a `kata-` prefix but belongs with the
products it tests. Removing it also severs the team's dependency on the entire
terrain / substrate stack.

### 3. Collapse the measurement-system-change machinery

The clearest violation of goal (3). The repo carries a closed taxonomy of
**eight named repair moves** (`producer-rehoming`, `mode-restriction`,
`historical-phasing`, …), a "canonical-11" concept, redefinition files with
YAML `falsifier_set` / `verdict_horizon` / `cohort_readout`, a
"no-silent-redefinition" rule, and a detection rule on "canonical-11 edges." It
spawned its own specs (0860 measurement-system-change-protocol, 0880
canonical-metric-cardinality — each with multiple design/plan iterations).

Toyota Kata does not require any of this: it says *measure, chart, look for
signals.* Replace the whole apparatus with one sentence — "When a metric's
definition changes, note the discontinuity in the storyboard and start a fresh
XmR baseline" — and delete `metric-class-guidance.md` plus the two-class
(`process-throughput` / `system-health`) taxonomy. The process-behavior charts
(the real goal-(a) content) stay; the bureaucracy around them goes.

---

## Tier 2 — Good candidates, more judgment required

### 4. Fold `kata-pattern-synthesis` into the normal spec path

A grounded-theory qualitative-coding skill (in-vivo codes, memos, core
categories) requiring ≥10 corpus items, running at most weekly, that punches an
explicit hole in the coach's "never write specs" constraint via a "Coach Scope
Exception." The same outcome — a spec from recurring obstacles — is reachable by
the coach clustering obstacles at the storyboard and routing them to
product-manager / staff-engineer through `kata-spec`. Removing it deletes a
skill *and* a scope exception, sharpening the coach's "facilitation only"
boundary.

### 5. Make the `design-a.md` step optional, or drop it

Spec-driven dev needs WHAT/WHY (spec) and HOW (plan). The middle WHICH/WHERE
design artifact adds a third approval gate (`spec approved` → `design approved`
→ `plan approved`) on *every* change. For most changes that is overhead.
Consider: design required only above a complexity threshold; small specs go
spec→plan. Serves both (2) and (3).

### 6. Reduce `kata-shift` from 3×/day to 1×/day

Running the full six-agent roster at 03:00, 12:00, **and** 20:00 (Paris) means
most invocations "report clean." Kata is framed as a *daily* PDSA cycle — once
daily fits the metaphor, and cuts compute and trace noise with no capability
loss.

---

## Tier 3 — Raise, but lower confidence

### 7. Question whether product-manager and technical-writer must be separate

Both are Study/Act triage-and-spec roles; the only real split is product-issues
vs docs. Merging removes a profile and some skill duplication (6 → 5 agents).
*But* it muddies trace attribution and voice, and doc review is a genuinely
different discipline. Raise as an open question; do not push.

---

## Summary

| # | Move | Tier | Serves | Removes |
|---|------|------|--------|---------|
| 1 | Cut bridge surfaces | 1 | all 3 | 3 services + `libbridge` + discuss mode; 6→4 surfaces |
| 2 | Remove `kata-interview` | 1 | 3 | 1 skill + 4 refs + terrain/substrate dep |
| 3 | Collapse metric-change machinery | 1 | 3 (and keeps 1) | 8-move taxonomy, redefinition files, 1 L4 ref |
| 4 | Fold `kata-pattern-synthesis` | 2 | 1, 3 | 1 skill + 1 scope exception |
| 5 | Make `design-a.md` optional | 2 | 2, 3 | 1 approval gate on small specs |
| 6 | `kata-shift` 3×→1× daily | 2 | 3 | compute + trace noise |
| 7 | Merge PM + tech-writer | 3 | 3 | 1 profile (6→5 agents) |

After Tier 1 alone: 6 surfaces → 4, 16 → 15 skills, three services + one
library shed, and the "no custom servers" promise restored.

**Next step if pursued:** each Tier-1 item is structural and would enter the
loop as a `spec/` branch, not a `fix/` — they change boundaries, not mechanics.
