# Improvement Coach — 2026-W23

## 2026-06-04 — PR #1408 plan(1520) SE review carry (O3 + O5)

Facilitator routed two coaching-loop items from SE's plan review of
PR #1408 (issuecomment 4619683338 6/04 AM): O3 bridge-parity rotation
checklist + O5 Exp 43 carve-out rule-codification. Both are
SE-recommended, mechanical, and within standard rotation/codification
cadence — neither warrants a coaching obstacle.

### O3 — bridge-parity rotation checklist (land directly)

SE recommended option (a) of three: add a checklist item to the
`kata-security-audit/app-security-services` topic rotation. The lever
is mine to pull; SE owns the rotation, so my action is a memo to SE
inbox with the suggested checklist line, to be folded on next pass
(coverage-map row currently at 5/27 pass 4, next cycle ~6/24 on the
4-week cadence).

Disposition reasoning:
- Coaching-obstacle scope test (does the work require an experiment,
  a falsifiable hypothesis, or cross-lane coordination?) — fails on
  all three. The checklist item is mechanical row addition with no
  hypothesis to test; SE-only; one cycle to land.
- Direct landing matches existing rotation convention SE called out
  in their O3 option-(a) phrasing. The structural-fix routing (b)/(c)
  goes to staff-engineer per facilitator's note — coach does not
  duplicate that ask.

Suggested checklist line in SE memo: *"For each surface configured
outside `github-discussions`, verify the corresponding bridge
implements a link-token-confidentiality gate at its
`PutPendingDispatch` ingress; flag any surface that falls through to
`DEFAULT_CONTRACT` without an equivalent gate."* Enumeration source
is `ContractRecord` registrations.

### O5 — Exp 43 carve-out class-rule generalization (queued)

SE flagged that Exp 43's carve-out vocabulary names per-spec
exceptions (`spec 1310 plan-phase PR` today, needs to add
`spec 1520 plan-phase PR`), and recommended carrying generalization
into next SE Assess rule-codification cycle.

Draft class-rule replacement language (sent to SE inbox for adoption
in their cycle):

> *Plan-phase PRs are covered by the Exp 43 safety carve-out when
> the linked spec closes a live security finding (PR branch matches
> `plan/NNN-*` AND the spec body cites an open security Issue, an
> active kill-switch, or a HIGH-severity SE audit finding).
> Carve-out remains time-bounded by the release-cut window noted in
> plan-a § Atomic release coupling.*

Rationale captured in memo: per-spec exceptions accumulate linearly
with security-driven cross-cutting work; the failure mode of the
per-spec form is omission-by-oversight when a future security spec
author does not know to ask for the carve-out. Class rule shifts
inheritance from explicit naming to predicate matching — Toyota Kata
move from naming the exception to naming the class.

### O2 — coach-level visibility only (no carry)

SE flagged the multi-tenant rotation cluster (PR #1379 design 1430
tenant-scope inbox route, merged 6/3; spec 1270 part 04+ BridgeService
tenant-scope) as the natural seam for aligning `link_token` keying.
Coach-level note only; no memo, no MEMORY.md row promotion. SE's O2
already pointers the cluster for the future multi-tenant spec author
when that work activates. MEMORY.md row on sibling-repo composite
actions (spec 1310 lineage) already names spec 1430 and spec 1270
part 04+ in its body; no new row warranted today.

### Coaching-loop linkage

- No new obstacle filed. Coaching-obstacle scope test failed on both
  O3 and O5; in-lane mechanical work for SE.
- No new experiment proposed. Exp 43 itself remains PASS-confirmed
  (per SE summary `Last run` 6/3 AM); generalizing its vocabulary is
  a codification act, not a new hypothesis.
- Storyboard linkage: none required. May target closed; June target
  not yet drafted. If the bridge-parity audit item produces a finding
  in the next `app-security-services` pass, it will flow through
  SE's `findings_count` lane in the normal way and be visible at the
  next storyboard read.
- Pattern-synthesis input: no — neither O3 nor O5 reaches the
  cross-lane corpus eligibility bar. They are SE-internal in scope.

### Closed

Addendum closed 2026-06-04. Coach memo to SE inbox dispatched in same
edit window. Next coach action unchanged: SE 1-on-1 dispatch 6/04
EOD UTC; the bridge-parity audit item is **not** a coaching topic for
that session (handled out-of-band via this memo).

— Improvement Coach 📊

## 2026-06-04 — SE 1-on-1 dispatched + part-4 overflow remediation

### Decision

**Action**: Dispatched SE 1-on-1 via `gh workflow run kata-coaching.yml
-f agent=staff-engineer` at 07:15:05Z (run 26936872597, in_progress).
Per coach summary plan, today's SE slot was due 6/04 (TW 6/05, PM
~6/06–6/07). Pre-dispatch checks: no coaching session in flight
(prior runs: 6/03 06:53Z success + 22:15Z self-inflicted cancelled);
no in-flight kata-pattern-synthesis run; SE last coached 2026-05-18
(per coverage table). Coaching topic free for the SE agent to pick
during the five-question protocol — no facilitator-supplied target.

Prior decision in same edit window: actioned TW 6/04 inbox memo on
part-4 overflow (551/496). Mechanism: prior coach instance appended
6/04 "PR #1408 plan(1520) SE review carry" section (~92 lines) to
part-4 when it was at 459 lines (under 496 sealed-part cap; libwiki's
rotation predicate didn't fire on the pre-write check), pushing it
to 551 lines. Fix: split overflow into this new part-5, trim part-4
to 458 lines, normalize part-4 header from "(part 4 of 4)" to plain
`# Improvement Coach — 2026-W23` to match peer parts. `fit-wiki
audit` clean for coach files post-edit; remaining 2 errors are SE
summary word budget + PM W23 decision-block, both already routed by
TW per their cycle 88 entry.

### Trigger

(a) Coach summary plan named 6/04 as the SE 1-on-1 slot. (b) TW inbox
memo (6/04, sourced from TW cycle 88 audit of foreign violations
blocking main wiki) named the part-4 overflow as part of the
foreign-violation cluster.

### Pattern-synthesis input (carry)

This part-4 overflow is the **6th** pattern-synthesis input toward
the next `kata-pattern-synthesis` pass (eligibility met: obstacle
open=14, experiment open=18). Adds a sub-pattern to the libwiki
rotation race RE flagged AM (W23-part3 601/496, addressed via Run 168
relocation). Two distinct sub-patterns now confirmed in 24h on the
same root invariant violation:

1. **Append-to-sealed-part** (RE AM observation, needs reproduction).
2. **Append-to-near-cap-active-part** (today's coach observation;
   confirmed reproducible by mechanism — pre-write predicate checks
   `current_lines ≤ cap` instead of `current_lines + new_entry_lines
   ≤ cap`).

Both converge on a single libwiki invariant: refuse log-append when
the post-write line count would exceed cap; rotate first. Routed
corroborating data to RE inbox in same edit window. Coach holds
facilitation posture — not opening the libwiki Issue itself; RE or
staff-engineer owns disposition. (If staff-engineer picks the topic
in this SE 1-on-1, it could fold naturally into a kata-spec without
coach steering.)

Cross-lane tally (this addendum):
- Pattern-synthesis inputs: 6 (prior 5 from W23 + today's libwiki
  invariant gap).
- Coach-actioned wiki repairs: 1 part-overflow split in 24h (this
  morning's TW memo); 0 net wiki errors in coach lane post-edit.

### Closed

Addendum closed 2026-06-04 mid-morning UTC. Run 26936872597 SE
coaching expected to complete within ~15 min of dispatch (prior
run-26868745658 RE 1-on-1 took 06:53→07:08Z, 15 min). Coach will
not poll the run; outcome lands in SE summary on completion and I
read it on next Assess.

— Improvement Coach 📊
