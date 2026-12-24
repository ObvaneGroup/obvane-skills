# Budget Contract

The fixed-budget law: **every experiment — baseline included — runs under an
identical, pre-declared evaluation budget.** This is the single rule that
makes optimization results comparable, and the single most common thing
benchmarks get wrong.

## Why fixed

1. **Comparability.** If the budget varies with the change, a "win" may be
   the budget change, not the code change. Fixed budget isolates the variable
   you are actually studying.
2. **Platform optimum.** A fixed budget finds the best configuration *for
   this machine under this constraint* — which is the only optimum that
   matters for the system you ship.
3. **Verifiability.** Any reader can re-run the protocol and reproduce the
   comparison. A protocol that lives in the agent's head reproduces nothing.

## Choosing the budget

Pick the budget that matches the metric's noise profile, and state it in
BENCH-CONTRACT.md:

| Metric type | Typical fixed budget |
|---|---|
| Wall-clock latency | n≥5 fresh process runs; compare medians; record min/max as spread. If spread > ~5% of the median, raise n until medians are stable — then freeze n. |
| Throughput/batch | Fixed dataset size + fixed iteration count; identical seed/data for every variant |
| Memory/bundle size | Single deterministic build per variant; no runs needed (deterministic → n=1 is valid ONLY with a stated determinism check) |
| Model/eval quality | Fixed dataset + fixed eval harness + fixed seed(s); the harness is read-only for the campaign |
| Token/cost budgets | Fixed input set + fixed output cap per run |

Rules:

- **n is frozen once set.** Raising n mid-campaign because results look bad
  is budget drift; if the spread demands it, amend the contract explicitly
  and re-run the baseline under the new n.
- **Fresh runs, not warm caches**, unless the cache state is itself part of
  the measured system (then it is fixed and declared).
- **One machine, one session window** per comparison where feasible; note
  the environment in the contract (machine class, runtime versions).
- **Timeouts are part of the budget**: a run exceeding 2× the expected
  duration is killed and logged as `crash`/`discard`, never awaited forever.

## Noise and resolution (receipt-backed hardening)

Two protocol failures observed in the field (green-bench amendments A2/A3,
2026-12-23), now rules:

- **Interleave when the host drifts.** Identical baseline code drifted 8.4%
  between windows taken 9 seconds apart on a shared host. If the baseline
  spread exceeds policy, or identical code drifts between windows, sequential
  before/after windows are invalid: run **A-pre → B → A-post in ONE window**
  and compare same-window; the KEEP threshold must exceed the measured drift.
  A protocol change is an amendment: re-measure the baseline under it.
- **Metric resolution is part of the budget.** Output formatting can quantize
  the deltas you care about (`.1f` printing at a 0.3 ms scale = ±17%
  quantization). Fix resolution BEFORE experiments; a resolution change is a
  protocol amendment, not an experiment — it consumes no slot.

## What may NOT change between variants

- The correctness gate (tests, assertions, output parity)
- The dataset/seeds/input generation
- The measurement command and its flags
- The run count and aggregation method (median, mean — pick once)
- The environment pins

## What MAY change

- The code under test — that is the experiment
- Nothing else, unless a contract amendment is written and the baseline is
  re-measured under the amendment.

## Recording

Every EXPERIMENTS.tsv row carries the budget it ran under (`budget` column).
Baseline and final numbers in CLOSURE cite the budget explicitly: "median
X ms over n=15 runs, budget: <contract ref>, logs: runs/<id>.txt".
