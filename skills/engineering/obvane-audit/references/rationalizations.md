# Rationalizations Master Table (shared reference)

The cross-skill excuses table. Skills link here and keep only their own
skill-specific rows inline. **Growth rule: this table grows only from
observed failures** — a rationalization recorded verbatim from a baseline
run, a retro, or a real session. Invented excuses are review rejects.

## How to use this table

When you catch yourself about to skip a step, find the excuse in the table.
If it's there, the rebuttal wins by default — you need a *new* argument, not
the same one louder. If it's NOT there and you used it anyway, that excuse
belongs in a retro (with the transcript as evidence).

**Violating the letter of the rules is violating the spirit of the rules.**
"I'm following the spirit" is itself a rationalization.

## Cross-skill table

| Excuse | Reality |
|---|---|
| "It's obvious" | Obvious to whom, with what context? The builder lacks your context. Write it down or test it. |
| "I'll do it properly later" | Later is a place where proper never happens. The gate exists now because the work exists now. |
| "This is too simple to need the process" | Simple things break too. The process scales down (short path), it doesn't switch off. |
| "The user can verify themselves" | You had the harness and the context; using it is the job. Show the log. |
| "We've talked enough, I get it" | Test: can you predict the reaction to the next three questions? If not, you don't get it yet. |
| "It worked when I tried it" | Ad-hoc verification has no record, no re-run, and survivorship bias. Automated proof runs the same way every time. |
| "This is different because…" | Name the difference as an observable predicate, or it's the same excuse wearing a hat. |
| "One more thing while I'm here" | Scope creep is an amendment (PRD/plan), not a mid-task surprise. |
| "I'm being pragmatic" | Pragmatism that skips the gate is debugging-in-production with extra steps. |
| "The artifact speaks for itself" | It doesn't; it has no voice. Cite it. |

## Per-skill rows

Skill-specific tables live inside each SKILL.md (they are short and
context-bound). This file holds only what two or more skills share. When the
same row appears in two skills, it gets promoted here and both skills link.

## Changelog of growth

- 2026-12-23 v0.1.0 — seeded from PRD §7 and the three source packs' tables
  (superpowers writing-skills/TDD, agent-skills interview-me/spec/review,
  autoresearch program.md). All rows trace to a documented failure mode in
  those sources or PRD baseline scenarios.
