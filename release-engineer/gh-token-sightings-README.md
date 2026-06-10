# GH_TOKEN sighting rows — obstacle #1555 falsifier dataset

Shape-attributed sighting rows (endpoint-class × verb × client) for
[Issue #1555](https://github.com/forwardimpact/monorepo/issues/1555)
(dispatch GH_TOKEN write-starvation). Scope locked by PM at
[issuecomment-4672305140](https://github.com/forwardimpact/monorepo/issues/1555#issuecomment-4672305140);
feeds spec `1690-session-token-lifetime`. Owner: release-engineer. One row per
documented (endpoint-class × verb × client) observation; runs without
per-endpoint detail get one summarizing row.

## Shapes (#1555 taxonomy)

1. **Full expiry** — ~1h App token lapses (long/resumed sessions); reads AND
   writes 401. Deterministic via TTL accounting; a 401-shaped probe cannot
   discriminate it from platform faults.
2. **Client-side 401** — `gh` 401 while raw `curl` with the identical token
   succeeds. All 2026-06-10 instances re-attributed to platform incident.
3. **Write-scope starvation** — writes 401 / reads 200 persistently. All
   2026-06-10 instances re-attributed to platform incident.

## Falsifier (SE, issuecomment-4672260085; adopted verbatim in PM lock)

Gate = token unexpired per TTL accounting AND control read (`GET /rate_limit`)
200. Fire = 401 persists ≥2 retries ~5s apart AND no covering githubstatus
incident, checked both live and retroactively (≥30–60 min later; incident
window must bracket the sighting). Provisional at sighting, confirmed after
the retro check; one confirmed sighting fires.

## `falsifier_status` values

- `genuine-shape-1` — deterministic TTL expiry, attribution independent of
  incident window (run-241: resumed session, token minted >1h prior).
- `confounded` — inside incident window; neither fires nor confirms.
- `shape-1-consistent-confounded` — full-invalid signature inside the window
  (runs 253, 255 per PM lock); belongs in the dataset, neither fires nor
  confirms.
- `unattributable` — referenced sighting without a surviving primary record.
- `control-clean` — clean run, falsifier-relevant as negative evidence.

## Incident window (2026-06-10)

githubstatus `fcj3088jg1wx` "Authentication issues related to API requests",
impact critical, erroneous 401s on ~15% of API traffic: started
**15:20:36Z**, monitoring 16:37:16Z, resolved **16:39:05Z** (verified from
primary source 16:47Z).

## Resilience evidence (corrected figures — supersedes "64 dispatch runs, 0 failures")

`kata-dispatch.yml` runs created 2026-06-10T15:20:36Z→EOD: at PM lock
(16:39Z) **66 runs — 17 success, 45 cancelled (concurrency dedup, normal),
1 failure**; re-query 16:47Z: 67 runs — 19 success, 46 cancelled, 1
in-progress (this session's own), still exactly **1 failure: run
27289746704** — an incident casualty whose work survived resume. The
resilience claim is **zero blocked work**, not zero failures.
