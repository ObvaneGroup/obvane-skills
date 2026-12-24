# PLAN.md and STATE.json Schema

## PLAN.md format

```markdown
# PLAN — <PRD title / V>

Source PRD: docs/PRD-<topic>.md (signed off <date>)
Baseline: EVIDENCE/baseline/ (<date>, suite status: green | red: <list>)

## Tasks

### T-1 <imperative task title>  [R-ids: R1]
- Acceptance: <what must be true when done — from the PRD criterion>
- Verify: <EXACT command, e.g. `python3 -m unittest tests.test_streak -v`>
- Files: <paths this task will touch>
- Status: todo | doing | done
- Red watched: <command + one-line failure reason>   (fill during execution)
- Green watched: <command + result>                   (fill during execution)

### T-2 …
```

Rules:

1. **Every R maps to ≥1 task; every task maps to ≥1 R.** A task with no R is
   scope creep; an R with no task is a dropped requirement. Both are plan
   bugs — fix the plan, don't discover them mid-build.
2. **Verify is executable.** The actual command with flags, copy-pasteable.
   "Run the tests" fails this rule; `npm test -- --coverage` passes it.
3. Tasks sized to one focused sitting, ≤~5 files. Larger → split (stack,
   horizontal slices, or vertical slices).
4. Dependency order. A task may assume only tasks above it.
5. The baseline row is mandatory: it names the starting suite status, so
   every later failure is attributable.

## STATE.json format

```json
{
  "run": "<slug>-<date>",
  "prd": "docs/PRD-<topic>.md",
  "rows": [
    {
      "id": "T-1",
      "task": "add current_streak to store.py",
      "done": true,
      "artifact": "EVIDENCE/tests/run-2.log",
      "exit": "pass",
      "note": ""
    }
  ]
}
```

Rules:

1. **The parent session owns STATE.json.** Subagents report results; the
   parent merges. Two writers produce a corrupted state of record.
2. **`done: true` requires a non-empty `artifact` that exists on disk —
   except an explicit, justified `claimed-pass`.** When verification genuinely
   cannot run (no runnable command, broken environment), the row records
   `exit: "claimed-pass"` with an empty artifact, and CLOSURE states exactly
   what remains unproven and why. An honest `claimed-pass` is fine; a silent
   skip is not; a fabricated artifact invented to fill the cell is worse than
   either.
3. **Reconciliation:** when later evidence supersedes an earlier row (e.g., a
   suite that now covers a task previously marked `claimed-pass`), update that
   row's `artifact` and `exit` in the same step. A row left stale while better
   evidence exists is a row lying about the run.
4. `exit` records the observed result (`pass` | `fail: <reason>` | `blocked:
   <capability>` | `claimed-pass`), never the hoped-for one.
5. **Resume rule:** a cold session finds the first row where `done` is not
   true and continues there. Artifacts beat STATE on disagreement; a STATE
   row beaten by a missing artifact is corrected with a note (never silently).
6. Update the row in the same step as the task's commit — a done task without
   a STATE update is a loose end the resume protocol will trip on.
