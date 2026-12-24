# CLOSURE Template (shared reference)

Every obvane run ends with this file. No run ends without it. A run that ends
without CLOSURE.md is a process failure even if the work itself succeeded —
the closure IS the terminal-state contract.

## Reconciliation gate — run BEFORE writing

Four checks, all observable; the closure may not be written until every one
holds. (Adopted 2026-12-23 from the green-retro receipt: a run broke four
rules that sat verbatim in its skill, because nothing forced their evaluation
at closure time. Rules without an evaluation point are decoration.)

1. **Superseded rows updated.** Every STATE row with `exit: "claimed-pass"`
   that evidence now covers has that file recorded as its `artifact` and its
   `exit` updated to what the run reported. "The suite ran after I marked the
   row" is not an excuse for a stale row — it is the trigger for this step.
2. **Unproven enumerated.** Every row still `claimed-pass` appears in the
   closure under `## Unproven` with its row id, a named blocker (an observable
   condition that made verification impossible), and what remains unproven.
   "The suite hadn't run yet" is not a blocker: if a command can run, run it
   before closing.
3. **Citations resolve.** Every result the closure cites — test output, a
   manual run's stdout, a metric — exists as a file under `EVIDENCE/` (or in
   `EXPERIMENTS.tsv` / bench logs) and is linked. A cited result with no file
   is saved as a file or dropped from the closure.
4. **Vocabulary check.** Every row's `exit` is one of `pass`, `fail: <reason>`,
   `blocked: <capability>`, `claimed-pass`. Off-vocabulary values ("done",
   "ok", "should work") fail the gate.

```markdown
# CLOSURE — <run name> (<date>)

## Status
SHIPPED | PARTIAL | HELD | BLOCKED   (one word; PARTIAL/HELD/BLOCKED require
                                      the sections below to be non-empty)

## Shipped
R-by-R (or finding-by-finding), each line citing its evidence file:
- R1 <requirement> — evidence: EVIDENCE/tests/test-run-2.log, commit abc1234
- R2 <requirement> — evidence: EVIDENCE/dogfood/cli-transcript.txt

## Unproven
Rows still `claimed-pass` per the reconciliation gate: row id — named
blocker — what remains unproven. An empty section is valid ONLY when every
row is verified; then write "none — all rows verified".

## Held
Items not done, each with:
- <item> — FLIP FACT: <the observable fact that would unhold it> —
  WATCHER: <the check that detects the flip>

## Blocked
- <item> — MISSING CAPABILITY: <exact tool/env need> — OWNER: <who can fix> —
  RETRY: <date or condition>

## Numbers
Baseline vs final, from executed runs only (no inferred figures):
- <metric>: <before> → <after> (budget: <fixed budget used>, log: <file>)

## Deviations
Every place the run departed from its plan/PRD, with the reason.
(An unrecorded deviation is a silent scope change.)

## Lessons candidates
Framed for obvane-retro; each must name the artifact that evidences it:
- <friction/rationalization-that-won/skipped-gate> — evidence: <file+field>

## Next
The single highest-value next action, if any.
```

## Rules

1. **Terminal or named.** Every open item appears in Held (flip fact +
   watcher), Blocked (capability + owner + retry), Unproven (claimed-pass row
   + named blocker), or Next. There is no fifth bucket. "Reviewed, seems
   fine" is not a disposition.
2. **Numbers cite logs.** Every figure in Numbers exists in an executed run
   named in the row. Extrapolated numbers are violations, not estimates.
3. **Deviations are mandatory reading.** If the run changed direction and
   Deviations is empty, the closure is lying.
4. **Lessons candidates are leads, not conclusions.** obvane-retro classifies
   them; a candidate without an evidence citation is dropped, not acted on.
5. **Status vocabulary.** SHIPPED / PARTIAL / HELD / BLOCKED is the default
   vocabulary. A skill that defines its own statuses (e.g., obvane-launch's
   LAUNCH-READY / LAUNCH-READY-UNDER-TIME-PRESSURE / NOT-READY) may use them
   in the Status line but must record the mapping to the default vocabulary
   in Deviations. Two contracts, two vocabularies, zero silent translation.
   (Receipt: green2-launch2 flagged the conflict as a lesson candidate.)
