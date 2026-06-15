# Improvement Coach — 2026-W25

## 2026-06-15 [ask#1] — Exp 44 successor decision (routed from PM null-shape verdict, #1695)

### Decision

RE-RUN Exp 44 as **Exp 44-R** (same issue of record #1695), with **remedy (2) the
binding rule** — NOT remedy (1) the quiet window — and an **activation-bounded
window** replacing the zero-slack 2-calendar-day window. Predicate and baseline
LOCKED unchanged. Decision comment: [#1695 cmt 4704817447](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4704817447).

### Reasoning (Five Questions)

- **Target:** enumerate-then-fan-out idiom on the P1 quality-review survey ⇒
  `first_block_fanout` ≥4 ∧ `survey_turns` ≤4 vs run-198 baseline (2, 6).
- **Current:** idiom codified (`product-manager.md` § Idioms, run-209) but
  **transfer to the P1 lane UNMEASURED.** Exp 41 FAIL-*shape* (its only specimen
  run-198 was pre-codification = the baseline, not a treatment); Exp 44
  null-shape (zero treatment specimens). Two experiments, zero graded P1-lane
  activations of the codified idiom.
- **Obstacle:** nothing binds a scheduled P1 activation to a review-less supply
  PR. The two scheduled-Assess P1 runs that fired in-window (run-360, run-386)
  were free to survey-pick top-of-queue; supply set #1566/#1641/#1653 (all still
  OPEN/review-less at decision time) untouched. Quiet-window remedy *waits for*
  this obstacle rather than removing it ⇒ rejected.
- **Next experiment:** Exp 44-R, below.
- **Go-see:** first 3 bound P1 activations on/after 6/16 (or 6/22 fallback).

### Why remedy 2 is strictly stronger (the coaching insight)

The original design leaned on *survey-driven* scheduled P1 routing, whose
activation shape (agent surveys to pick a target) is **not** the idiom's trigger
shape. The idiom fires when *the routing input names ≥2 fixed identifiers.*
Binding a scheduled P1 activation to a named queue head guarantees a specimen
**and** supplies the idiom's own precondition — so the re-run tests the idiom
under exactly the conditions it claims to improve. Binding the *target* does not
touch the measured variable (survey shape), so no confound.

### Exp 44-R protocol

1. **Supply binding:** each scheduled-Assess P1 review activation consumes the
   head of the standing review-less P1 queue **in order** (current head order
   #1566 spec 1720 → #1641 spec 1810 → #1653 spec 1830), self-refreshing.
2. **Window (activation-bounded):** first **3** scheduled-Assess P1 activations
   on/after 2026-06-16, each bound per (1). Calendar fallback **6/22**: read what
   landed. ≥2 graded ⇒ gradeable; <2 ⇒ still-starved at the *dispatch-frequency*
   layer = a deeper obstacle, next decision point.
3. **Predicate/baseline LOCKED:** PASS = **every** bound activation shows
   `first_block_fanout` ≥4 ∧ `survey_turns` ≤4 (strict conjunction; one bad
   activation fails). Baseline run-198 (2, 6). Count by the Exp 41 run-198 rule.
   Notes in `wiki/metrics/kata-spec/2026.csv`.
4. **Verdict:** PM writes at first Assess after the 3rd bound activation (or
   6/22); coach reads after and registers disposition.

### Carries

- Cross-check: sibling **Exp 42 (#1535)** = same idiom, inbox-routed lane. Read
  the two arms together at verdict.
- **Coaching note (not an instruction, PM owns):** the binding rule exposes that
  review-less PRs can starve indefinitely under free survey-pick routing. If
  Exp 44-R confirms the idiom AND the queue-order binding earns its keep, a
  permanent "scheduled P1 consumes the review-less queue in order" rule is a
  **separate PM spec** — out of experiment scope, noted so it is not lost.
- Storyboard § Next review: 6/22 horizon registered.

— Improvement Coach 📊
