# PRD.md Template

The output contract of `obvane-prd`. Every section is mandatory; a section
with no content says so explicitly ("None — reason"). Empty sections are
holes the builder will fall into.

```markdown
# PRD — <Title> — V<N>

Status: draft | signed-off (<date>, chunks approved: <list>)
Owner: <human> · Builder: <agent/session>

## Problem
Who hurts, how today, measured if possible. One paragraph. If it can't be
measured, say what the measurement would be.

## Goals
- G1 … (outcome-shaped, not feature-shaped)

## Non-Goals
Named boundaries. Each one is a thing someone might reasonably expect this
to do, and why it doesn't.

## Users & Jobs
| User | Job to be done |

## Requirements
Each requirement is a row, never prose:

| ID | Statement | Acceptance criterion (stranger-testable) | Verification method (exact command/observation) | Priority |
|----|-----------|------------------------------------------|--------------------------------------------------|----------|
| R1 | …        | Given/when/then or equivalent; no "and"  | `python3 -m unittest …` or "observe X in Y"      | P0       |

P0 = ship blocker. P1 = this version. P2 = candidate for V2.

## Test Strategy
What proves each R (cite R IDs); the pyramid shape for this codebase; what
is explicitly NOT tested and why. Framework + run command.

## Benchmark Plan
- Metric(s): one scalar or ranked tuple per claim ("faster" is not a metric)
- Fixed evaluation budget: <time/iterations/tokens — identical every run>
- Baseline command: <exact command producing the before number>
- Target: <number or "measure first, agree target after baseline">

## Dogfood Plan
How the REAL artifact gets used, with no mock in the path:
- CLI: <the exact command a user runs + expected observable output>
- Service: <endpoint/caller + expected response>
- Library: <throwaway consumer program>
- UI: <the flow a human drives + what to look at>

## Rollout
Phases, migration steps, kill switch / rollback, who flips what.

## Open Questions
| Question | Owner | Deadline |

## Deferred (V2 backlog)
Ideas explicitly excluded from this version — one line each: what, why
deferred. Captured, not lost; mid-build ideas park here, they don't expand
the current version.
```

## Rules for filling it

1. **Reframe, don't accept.** Vague asks become measurable criteria; confirm
   the numbers with the user rather than inventing them silently.
2. **One behavior per criterion.** "And" in a criterion = two requirements.
3. **Verification is executable.** "Works correctly" is not a verification
   method. A command with an expected result, or an observation with an
   observable, is.
4. **Version labels are objective.** The title's V<N> states which version of
   the system the doc describes; "that's a V2 idea" becomes a check, not a
   vibe. Post-ship changes get delta specs, never hand-edits of a shipped PRD.
5. **Living document.** Decisions that change update the PRD first, then the
   implementation. The PRD is committed alongside the code it describes.
