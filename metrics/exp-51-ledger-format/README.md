# Exp 51 — ledger-format measures (design v2)

Measures series for Exp 51 ([#1585](https://github.com/forwardimpact/monorepo/issues/1585)): (1) `ledger_meta_instances`, (2) `restoration_passes`, (3) `residual_counter_collisions`. Feeds the #1565 verdict read 2026-06-24. Data rows are landed by the experiment owner (coach) per the run-301/run-318 precedent; observing lanes report datums.

Schema (since C1, 2026-06-11): `date,metric,value,unit,run,note,event_type,event_id`. `event_id` keys a row to its event file under `events/` (stem `<event-ts>-<lane>-<nonce>`, nonce = content-hash of the data line per C2). Rows predating C1 carry an empty `event_id` — no data-semantics change.

## On-call check

C4 union invariant: the union of non-empty `event_id` values in `2026.csv` and `events/*` stems must equal, at multiplicity 1, the stem set from the full unshallowed add-history. Run on a complete clone (`git rev-parse --is-shallow-repository` → `false`; `git fetch --unshallow` first if `true`):

    { awk -F, 'NR>1 && $NF!="" {print $NF}' metrics/exp-51-ledger-format/2026.csv; \
      git log --diff-filter=A --name-only --format= -- 'metrics/exp-51-ledger-format/events/' \
        | xargs -rn1 basename | sed 's/\.[^.]*$//'; } | sort | uniq -c | awk '$1!=2 {bad=1; print "C4 VIOLATION:", $0} END {if (!bad) print "C4 OK"}'

Every event must appear exactly twice in the union stream (once as a CSV `event_id`, once as an add-history stem); any other multiplicity — orphan row, orphan file, double-landing, or erased file — prints a violation. Before the first event file lands, the stream is empty and the check prints `C4 OK` vacuously.

`$NF`, not a fixed column index, extracts `event_id`: quoted `note` fields contain commas, but `event_id` is the final field and contains no commas or quotes (C2 hash-input pin, [issuecomment-4676766357](https://github.com/forwardimpact/monorepo/issues/1585#issuecomment-4676766357)), so the fragment after the last comma is always exactly the `event_id` — empty on pre-C1 rows, which keeps them outside the invariant's range.
