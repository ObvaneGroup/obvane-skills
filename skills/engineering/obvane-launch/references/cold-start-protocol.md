# Cold-Start Protocol

The identity gate of obvane-launch: the only check that simulates the actual
reader. Everything else in the matrix checks parts; this checks the whole.

## What it is

A stranger — zero context, no memory of the codebase — attempts
zero → first success using ONLY the repo, in a genuinely fresh environment.
Every stumble is logged with a timestamp. The transcript + timing are the
receipt; "feels professional" is not.

## Fresh-environment definition (per stack)

- **Python**: clean venv + clean directory (fresh clone/copy); no inherited
  site-packages, no shell aliases, no `PYTHONPATH` from the dev machine
- **Node**: clean directory; fresh cache or isolated store
- **General**: fresh container/sandbox; if impossible, a fresh user account +
  fresh checkout + the environment pinned in the transcript header
- The environment itself is recorded (OS, runtime versions, date) — results
  are not portable across environments, and the transcript says so.

## Procedure

1. Record environment + start time.
2. Read ONLY the README. The stranger does not know docs/ exists — that is
   the point: the README must route.
3. Follow it literally. Fix nothing. Infer nothing kindly. Every place you
   had to GUESS is a stumble.
4. Log each stumble: timestamp, step, what happened (error / dead end /
   undocumented decision / hesitation), and what the docs should have said.
5. **First success** = the promised outcome observed (command output, running
   app, passing artifact the README described).
6. Stop at first success (time-to-first-success is the metric) or at
   10 minutes, whichever comes first. A timeout is the worst kind of stumble.

## Pass criteria

- Time-to-first-success ≤ 5 minutes
- Zero undocumented steps (every action the stranger took was written down)
- Zero outcome-changing stumbles (cosmetic stumbles are logged and downgraded
  to hardening notes)

## Failure dispositions

| Stumble type | Disposition |
|---|---|
| Broken command | `gap` → docs-as-tests row, with the failing log |
| Undocumented step | `gap` → docs row, with the text that would have prevented it |
| Wrong version / missing dependency | `gap` → census row |
| Ambiguity that forced a guess | hardening note with the disambiguating text |
| Timeout | `gap` — the quickstart is too long or too broken; cite the clock |

## Agent variant

- **Task design**: choose from the repo's real surface — a realistic small
  feature or fix (~30 min of competent-agent work). Not a toy task.
- Give the agent: the repo + the task. No operator hints.
- Log: completion, stumbles, missing guidance, and whether AGENTS.md was
  sufficient (it counts as repo content — that is the point).
- **Pass**: task completed AND zero missing-guidance stumbles that blocked
  progress.

## Recording

`EVIDENCE/launch/cold-start/<date>-human.md` and `<date>-agent.md`:
environment header, timeline, stumble table, verdict, timing. The protocol
is a script in human form — same steps, same environment definition, so a
re-run after fixes is comparable.

**Pre/post-fix pairs:** when a campaign fixes defects mid-run, execute the
cold-start TWICE — pre-fix (its stumble log is the before receipt) and
post-fix (its clean timed run is the after receipt). One run proves the
gate; two runs prove the fix. (Receipt: green2-launch1-g cs1 FAIL → cs2 PASS.)
