# Evidence Contract (shared reference)

Single source of truth for what counts as proof in the obvane suite. Skills
link here; they never copy this table.

## The rule

**A claim without an artifact does not exist.** "Seems right", "I checked",
"it should work", and memory of a session are not evidence. Every gate below
names the artifact that satisfies it; `unknown` fails a gate — an unrun check
is a failed check.

## Claim → required artifact

| Claim | Required artifact | Lives in |
|---|---|---|
| "The build works" | Executed build/test output, timestamped, with exit status | `EVIDENCE/baseline/` or `EVIDENCE/tests/` |
| "Requirement Rn is done" | The test run that proves it + the commit hash | `EVIDENCE/tests/` + `CLOSURE.md` R-row |
| "It's faster/smaller/cheaper" | Metric before + after, both from runs under the SAME fixed budget | `EVIDENCE/bench/` + `EXPERIMENTS.tsv` |
| "It works for real users" | Transcript of the real artifact being used (CLI output, HTTP response, UI flow, consumer program) with no mock in the path | `EVIDENCE/dogfood/` |
| "The code is safe/correct/performant" | The executed discriminating test per finding/lead, with positive AND negative control | `EVIDENCE/audit/` |
| "The review happened" | Findings doc with severity labels and the ref reviewed (`git rev-parse HEAD`) | `EVIDENCE/review/` |
| "A task is done" | STATE row `{id, done:true, artifact:<file>, exit:<result>}` — empty artifact cell = not done | `STATE.json` |
| "We learned X" | The run artifact that shows X (CLOSURE/STATE/EVIDENCE/EXPERIMENTS line) | cited in the retro note |
| "The skill edit fixes the failure" | The RED scenario output (without edit) + GREEN output (with edit) | `evals/<skill>/baseline.md` |

## Evidence quality rules

1. **Executable beats descriptive.** Every evidence file must name the command
   that produced it, so any reader can re-run it. A log without its command is
   a screenshot. Capture the RAW exit status: `$?` after `| tail` is tail's —
   a log reading `exit=0` beside `FAILED (failures=6)` is corrupted, not green
   (green-build receipt, pipe-masking trap).
2. **Fresh beats remembered.** Re-run before citing; a week-old green run is a
   hypothesis about the current tree, not a result.
3. **Deltas beat absolutes.** "Improved" claims compare two measurements under
   identical conditions (same budget, same machine class, same seed).
4. **Negative results are evidence.** A refuted lead, a discarded experiment,
   and a failed control all get logged — they are the map of what was ruled
   out.
5. **The manifest is the proof.** `EVIDENCE/` is a directory of files, not a
   narrative. If the directory can't show it, the claim doesn't ship.

## Gate semantics

- `pass` — artifact exists and satisfies the row.
- `fail` — artifact exists and contradicts the row.
- `unknown` — no artifact. **Treated as fail.** Never silently skipped; a
  skipped gate is a process failure, recorded as such in CLOSURE.
