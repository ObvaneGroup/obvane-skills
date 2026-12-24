---
name: obvane-build
description: Use when a PRD.md exists (or a short-path design note for small changes) and the work must be built — "build this", "implement the PRD", "finish this feature". Runs a verified baseline, one approved atomic plan, red/green TDD per task with a STATE.json record, a fixed-budget benchmark, a no-mock dogfood run of the real artifact, a fresh-context review, and a CLOSURE.md where every shipped requirement cites an evidence file.
---

# Obvane Build

## Overview

Turns a signed PRD into shipped software whose every completion claim cites
an artifact. The failure this skill exists to prevent is not "can't write
code" — it is claiming success without proof: tests skipped, baselines
unknown, benchmarks vibes, "it works" with nothing behind it, and projects
that fall apart across sessions because nothing outlived the conversation.

**Core principle: no task is done without executed verification output; no
claim ships without a file in `EVIDENCE/`.** Evidence rules:
[references/evidence-contract.md](references/evidence-contract.md).

## When to Use

- A signed-off `PRD.md` exists and the work must be executed
- "Build this", "implement the PRD", "finish the feature", "start on R1–R3"
- Resuming a partially built project (see Resume protocol — artifacts first)

**When NOT to use:** no spec exists (run `obvane-prd` first); pure
investigation with no change (run `obvane-audit`); measurable optimization of
an existing target with no behavior change (run `obvane-bench`).

**Short path predicate:** change touches ≤1 file AND does not change
observable behavior (typo, rename, log line) → no PLAN.md/STATE ceremony;
one design-note line, TDD still applies if behavior is even slightly
observable, otherwise review + commit.

## Process

### 1. Baseline — before touching anything

Run the project's build, test suite, and linter. Record outputs in
`EVIDENCE/baseline/` with the commands that produced them.

- Green baseline → record and proceed.
- Red baseline → **name every failure before any work starts** in CLOSURE
  Deviations and STATE. An unnamed red baseline hides your regressions; a
  named one makes every later delta attributable.
- No test suite exists → the first task of the plan is establishing one for
  the code you will touch. "The repo has no tests" is a finding, not an
  exemption.

### 2. Plan — atomic tasks, approved once

Write `PLAN.md` (format: [references/state-schema.md](references/state-schema.md)).
Rules per task:

- completable in one focused sitting; touches ≤~5 files
- acceptance criteria (inherited or derived from PRD R-IDs — every R maps to
  ≥1 task; every task maps to ≥1 R, or it's scope creep)
- an **exact verification command** (not "run tests" — the actual command)
- files it will touch
- dependency order, not importance order

Present the plan ONCE for approval. Approval removes the human stepping
*between* tasks — it does not remove any verification gate below.

**PRD contradictions:** if a requirement contradicts another (an example vs
a normative definition, an acceptance line vs a verification section),
surface it before executing: resolve against the normative section, pin the
resolution with a test, and record it in CLOSURE Deviations. Silently picking
one reading is how a wrong interpretation ships as "per spec."

### 3. Execute — red/green per task, commit per task

For each task, in order:

**RED** — write the minimal failing test for the acceptance criterion. Run
it. Watch it fail. Confirm it fails *because the feature is missing*, not a
typo/import error. Never skip watching it fail: a test you never saw fail
proves nothing — it may test the implementation instead of the behavior.

**GREEN** — write the simplest code that passes. Run the test; run the
**project's full suite** (a green file is not a green suite; failures you
didn't cause get reported by name, not scrolled past). Output pristine: no
warnings quietly ignored.

**REFACTOR** — only when green: remove duplication, improve names, keep
green, add no behavior.

**Commit** — one commit per task, message = what + why, referencing R-IDs.

**Code before test? Delete it. Start over.** No exceptions: don't keep it as
"reference", don't "adapt" it while writing tests, don't peek at it. Delete
means delete. Exploration code gets thrown away, not promoted.

### 4. State of record — STATE.json

After every task, update `STATE.json` (schema:
[references/state-schema.md](references/state-schema.md)):
`{id, done, artifact, exit}`. The parent session owns the file; subagents
never edit it (they report, the parent merges).

**Resume protocol (the anti-fall-apart mechanism):** a cold or compacted
session reads `PRD.md` + `PLAN.md` + `STATE.json` and continues from the
first row where `done` is not true. If artifacts and STATE disagree, the
artifact wins and the STATE row gets corrected with a note. If STATE says
done but no artifact exists, the row is reopened — `done` without an
artifact is `claimed-pass`, and claimed-pass is not done.

**Subagent mode (optional):** dispatch a fresh subagent per task with the
task row + PRD excerpt + verification command; the subagent returns
diff + test output; the parent reviews, merges STATE, commits. One task in
flight per subagent; on serializing local backends, run subagents one at a
time.

### 5. Benchmark — fixed budget, deltas only

Execute the PRD's Benchmark Plan. Same fixed evaluation budget for before
and after (if no budget was agreed, agree one now — see `obvane-bench`).
Numbers land in `EVIDENCE/bench/` with the commands. Report deltas, not
absolutes; a variable-budget win is noise.

### 6. Dogfood — run the real artifact as its user

The PRD's Dogfood Plan, executed for real: run the CLI, hit the live
endpoint, drive the UI flow, write the throwaway consumer. Transcript in
`EVIDENCE/dogfood/`.

**Dogfood law: no mock in the path.** A harness that manufactures the
scenario proves the pattern, not the product. If the real consumer can't be
reached (no creds, no data, no deploy), that is a named BLOCKER in CLOSURE —
not a silent substitution of a mock. Full law:
[references/dogfood-law.md](references/dogfood-law.md).

### 7. Review pass — fresh context, against the PRD

Review the whole branch (ideally a fresh session/subagent that has not
written the code):

1. **Spec compliance first** — every R met? Deviations recorded? Anything
   built that no R asked for (scope creep) or promised but missing?
2. **Then five axes** — correctness (edge/error paths, tests testing real
   behavior), readability/simplicity (fewer lines where fewer suffice;
   abstractions earning complexity), architecture (fits existing patterns;
   refactors reduce complexity, not relocate it), security (input validated
   at boundaries; no secrets in code/logs; external data untrusted),
   performance (N+1, unbounded loops, missing pagination).
3. **Mutation spot-check** — invert one condition the change added, run the
   suite, confirm something goes red, restore. A mutation that stays green is
   a finding: name the missing test. Two traps, both observed in the field
   (green-build receipt): (a) file caches keyed on mtime+size (Python's .pyc,
   bundler caches) can serve stale bytecode for same-second same-size edits —
   disable bytecode writing (`PYTHONDONTWRITEBYTECODE=1`) or force a rebuild
   between mutate and restore, and never "fix" code a mutation check reddens
   without ruling out the cache first; (b) capture the suite's RAW exit
   status — `$?` after `| tail` is tail's, and a log reading `exit=0` beside
   `FAILED (failures=6)` is a corrupted log, not a green mutation.
4. **Severity labels** — `Critical:` (blocks closure) / no prefix (required)
   / `Optional:` / `Nit:` / `FYI`. Zero findings is a valid result; do not
   invent one. Findings land in `EVIDENCE/review/` with the reviewed ref
   (`git rev-parse HEAD`).

Critical issues block closure. Required issues get fixed or explicitly
deferred in CLOSURE with justification.

### 8. Closure

`CLOSURE.md` per [references/closure-template.md](references/closure-template.md):
R-by-R shipped lines each citing evidence files; Held items with flip fact +
watcher; Blocked with capability + owner + retry; Numbers from executed runs;
Deviations (mandatory — an empty section on a run that changed direction is a
lying closure); Lessons candidates for `obvane-retro`.

## Gates

- [ ] Baseline recorded before any edit; red baseline named failure-by-failure
- [ ] Plan approved; every R maps to tasks; every task has exact verify command
- [ ] Every task: watched-fail → watched-pass → full suite green → committed
- [ ] STATE rows all `done` with non-empty `artifact` (no claimed-pass rows)
- [ ] Benchmark deltas from same-budget executed runs in EVIDENCE/bench/
- [ ] Dogfood transcript of the REAL artifact in EVIDENCE/dogfood/ (or BLOCKER)
- [ ] Review: Critical=0; required items fixed or deferred-with-reason
- [ ] CLOSURE.md complete; no STATE row lacking done+artifact+exit

## Common Rationalizations

| Excuse | Reality |
|---|---|
| "I'll add tests later" | Later ships untested. The test IS the task's exit criterion; tests written after pass immediately and prove nothing. |
| "The build was already broken" | Prove it at baseline, per failure. An unnamed red baseline hides every regression you cause. |
| "Tests pass, it's done" | Passed what, run when, on which ref? Evidence file or it didn't happen. |
| "The test is obvious, no need to watch it fail" | You never saw it fail, so you never proved it can catch the bug. 30 seconds. |
| "Keep the pre-test code as reference" | You'll adapt it. That's test-after with extra steps. Delete means delete. |
| "My test file is green, ship it" | The project suite is the gate, not your file. A red suite you scrolled past is a report falsified by omission. |
| "The user can verify themselves" | You had the harness; use it and show the log. |
| "One more feature while I'm here" | Scope creep is a PRD amendment. Park it in Deferred; keep building the plan. |
| "Dogfooding needs a deployment" | The PRD's dogfood plan defines the real consumer. If it genuinely can't run, name the BLOCKER — don't swap in a mock quietly. |
| "The review is a formality" | A fresh-context pass against the PRD has caught what the author was structurally blind to. That's the job. |

Cross-skill excuses: [references/rationalizations.md](references/rationalizations.md).

## Red Flags — STOP

- Any edit before the baseline run
- A task marked done with an empty artifact cell
- Code committed without a watched-fail first
- "It works" with no EVIDENCE file behind it
- A benchmark number whose before/after used different budgets
- A dogfood transcript where something was mocked, pranked, or hand-set that
  the PRD said should be real
- Building features no R asked for
- Review that only checked "tests pass"
- CLOSURE with empty Deviations after a session that changed direction

## Verification

- [ ] Baseline artifacts in EVIDENCE/baseline/ with commands
- [ ] PLAN.md approved; R↔task mapping complete both directions
- [ ] Per task: RED watched, GREEN watched, full suite green, commit exists
- [ ] STATE.json terminal: every row done + artifact + exit
- [ ] EVIDENCE/{bench,dogfood,review}/ populated per gates
- [ ] CLOSURE.md per template; every shipped R cites ≥1 evidence file
- [ ] Cold-resume check: could a stranger finish from PRD+PLAN+STATE alone?

## Related

- Upstream: `obvane-prd` produces the PRD; delta specs for post-ship changes.
- Downstream: `obvane-retro` consumes this run's artifacts.
- Siblings: `obvane-bench` for deep optimization loops; `obvane-audit` when
  the input is an existing codebase rather than a spec.
- Optional accelerators (never required): superpowers `test-driven-development`
  / `subagent-driven-development`, agent-skills `incremental-implementation`
  / `code-review-and-quality`.
