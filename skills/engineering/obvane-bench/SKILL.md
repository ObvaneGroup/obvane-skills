---
name: obvane-bench
description: Use when a target must get measurably better on a defined metric — "make X faster/cheaper/smaller/lighter", optimize latency, bundle size, pass rate, or throughput. Agrees a metric contract first, fixes ONE evaluation budget for every experiment, then runs a one-change-at-a-time keep/discard loop logged to EXPERIMENTS.tsv until budget exhaustion or plateau, closing with the baseline→final delta and what the discarded experiments proved.
---

# Obvane Bench

## Overview

Optimization without a fixed measurement protocol is storytelling. This skill
turns "make it better" into a bounded search: one metric, one budget, one
change per experiment, every outcome logged — keeps AND discards. The
discipline is adapted from karpathy/autoresearch (fixed time budget,
results.tsv, keep/discard/crash) with one deliberate difference: this loop
has a stop condition, because it runs inside engineering cycles with budgets,
not overnight research marathons.

**Core principles:** a variable-budget win is noise; one change per
experiment or attribution is impossible; discards are data, not waste; every
kept claim cites two executed runs under identical conditions. Evidence rules:
[references/evidence-contract.md](references/evidence-contract.md).

## When to Use

- "Make X faster/cheaper/smaller" with a target that can be measured
- Performance regression investigation (measure first, then fix)
- Any optimization where the PRD's Benchmark Plan demands a fixed budget
- Sustained improvement campaigns on one metric

**When NOT to use:** behavior-changing feature work (that's `obvane-build` —
its benchmark step calls this skill); a metric that cannot be measured
automatically (say so, and stop — guessing with extra steps is not a bench);
one-shot obvious fixes that are part of a larger change.

## Process

### 1. Metric contract — before any change

Agree with the user, in writing, in `BENCH-CONTRACT.md`:

- **The metric**: ONE scalar (or an explicitly ranked tuple — "latency first,
  memory second" is a tuple; "faster and nicer" is not a metric). Lower or
  higher, stated.
- **The correctness gate**: what must stay true (tests pass, output identical,
  accuracy within X). A speedup that breaks correctness is not a speedup.
- **The target**: a number, or "measure baseline first, agree target after"
  (the default for exploratory work).
- **Out of scope**: dependencies/platforms/metrics explicitly untouched.

If the metric cannot be produced by an executed command with a parseable
number, this skill's job ends here: name it and hand back.

### 2. Budget contract — the autoresearch law

Fix ONE evaluation budget and use it for EVERY run, baseline included:
wall-clock cap, iteration count, dataset size, or token budget — whatever
makes runs comparable on THIS machine. Identical every time, regardless of
what the change does to the thing being measured.

Why: a fixed budget makes experiments directly comparable no matter what
changed, and finds the optimum *for this platform*. A variable budget makes
every result unverifiable — "it took longer this run" invalidates the win.
Full contract: [references/budget-contract.md](references/budget-contract.md).

### 3. Baseline

Run the metric under the budget, n≥5 fresh runs, record median + spread in
`EVIDENCE/bench/baseline/`. Commit/tag the baseline state as the reference
point. No baseline, no loop — a delta needs two sides.

### 4. The loop

```
for each experiment, until stop condition:
  1. ONE change (the smallest thing that could move the metric)
  2. commit it (so every experiment has an id and a revert path)
  3. run under the fixed budget, n≥5, fresh runs each
  4. correctness gate must pass, or the experiment is invalid — fix or discard
  5. compare medians (and spreads): improved → KEEP (advance);
     equal or worse → DISCARD (revert to last kept state)
  6. log the row in EXPERIMENTS.tsv — every experiment, no exceptions
```

`EXPERIMENTS.tsv` columns (tab-separated):
`id  change  metric_before  metric_after  n  spread  status  budget  note`
where status ∈ `keep | discard | crash`. Crash triage: dumb and fixable
(typo, missing import) → fix and rerun, same id; fundamentally broken → log
`crash` with the reason, move on.

Rules that make attribution possible:

- **One change per experiment.** Bundled changes cannot be attributed; the
  bundle's win (or loss) is unanalyzable.
- **Identical protocol per variant**: same runs, same machine, same session
  window where feasible. Protocol drift between variants invalidates the
  comparison.
- **Keep the raw run logs** next to the TSV (`runs/<id>.txt`) — the TSV is
  the summary, the logs are the proof.
- **Simplicity criterion**: all else equal, simpler wins. A marginal gain
  that adds ugly complexity is not worth it; deleting code and matching or
  beating the metric is a strong keep; equal metric with simpler code is a
  keep.

### 5. Stop condition — the loop is bounded

Stop at the FIRST of:

- **Budget exhaustion**: the user's or PRD's stated experiment/time budget
- **Plateau**: 3 consecutive discards — the search space around the current
  state is exhausted at this granularity; record the plateau and stop (or
  escalate granularity explicitly as a new contract amendment)
- **Target met**: the metric contract's target is hit and verified
- **Explicit stop** from the user

Never run open-ended. "Keep going until I stop you" is autoresearch's
contract, not an engineering cycle's — an unbounded loop with no plateau rule
burns budget on noise.

### 6. Closure

`CLOSURE.md` per the shared template
([references/closure-template.md](references/closure-template.md)),
with the Numbers section carrying:

- baseline → final metric (medians, n, spread, budget) — from logs, not
  memory
- experiment count; kept vs discarded vs crashed
- **what the discards proved** (the search-space map: "X doesn't help because
  Y" — this is why discards are logged, not thrown away)
- next-action candidates (new granularity, new metric, plateau facts)

## Gates

- [ ] BENCH-CONTRACT.md written and agreed BEFORE the first experiment
- [ ] Budget identical across baseline and every experiment run
- [ ] Baseline recorded (n≥5, median+spread) and tagged/committed
- [ ] Every experiment: one change, committed, correctness-gated, logged in EXPERIMENTS.tsv
- [ ] Every KEEP: median improvement + spread check vs previous kept state, both in logs
- [ ] Loop ended by a named stop condition (budget | plateau | target | explicit)
- [ ] CLOSURE Numbers cite log files for every figure

## Common Rationalizations

| Excuse | Reality |
|---|---|
| "This change is obviously good" | Obviously is a hypothesis. Measure it under the budget; a discard with a reason is a result. |
| "I'll batch three improvements, they're all small" | Unattributable. If the bundle wins, you learned nothing about which part did. One change, one experiment. |
| "The run took longer, but the machine was busy" | Then the protocol is wrong: fix the protocol (more runs, median, quieter window) or the result is noise. Variable conditions = variable budget = unverifiable. |
| "Failed experiments are wasted work" | They are the map of the search space. Discards are logged precisely so the next campaign starts smarter. |
| "It's 0.1% faster, keep it" | Under the simplicity criterion, a marginal gain with added complexity is a discard. All else equal, simpler wins. |
| "We're basically at the limit, let's keep trying forever" | Define the limit or stop at plateau. 3 consecutive discards IS the limit signal at this granularity. |
| "The metric moved, but it feels better too" | Feelings are not in the contract. They go in the closure note; the metric decides. |

Cross-skill excuses: [references/rationalizations.md](references/rationalizations.md).

## Red Flags — STOP

- An experiment with two changes in it
- A keep decided from one run, or from runs under a different budget
- EXPERIMENTS.tsv missing rows (if it happened, it's not logged)
- Correctness gate skipped "because the change was trivial"
- A loop with no stop condition in sight
- Closure numbers with no log file behind them
- The metric drifting mid-campaign without a contract amendment

## Verification

- [ ] BENCH-CONTRACT.md + baseline artifacts in EVIDENCE/bench/
- [ ] EXPERIMENTS.tsv complete: every experiment, all columns, statuses valid
- [ ] Raw run logs retained for baseline + every kept state
- [ ] Stop condition named in closure
- [ ] Final delta reproducible: re-run the final command, medians within spread

## Related

- Called by: `obvane-build` (its benchmark step), `obvane-audit` (perf
  findings as targets).
- Downstream: `obvane-retro` reads EXPERIMENTS.tsv for lesson extraction.
- Lineage: loop discipline adapted from karpathy/autoresearch `program.md`
  (fixed budget, results.tsv, crash triage, simplicity criterion); stop
  condition and metric contract are obvane additions for bounded engineering
  cycles.
