---
name: obvane-prd
description: Use when the user has an idea or request but no written spec — "build a PRD for X", "I want to make X", or any build request too underspecified to plan. Interviews one question at a time with a stated hypothesis and attached guesses until ~95% confidence, researches the actual target system, then produces a signed-off PRD.md where every requirement carries a stranger-testable acceptance criterion, a verification method, a benchmark plan, and a dogfood plan.
---

# Obvane PRD

## Overview

What people ask for and what they actually want are different things. They
ask for "a tool" because that's what one asks for, not because a tool solves
their problem. The cheapest moment to close that gap is before any plan,
spec, or code exists — once building starts, the misfit gets locked in and
the user will rationalize the wrong thing into "good enough."

This skill produces the one artifact every downstream step consumes: a
`PRD.md` where **every requirement has an acceptance criterion a stranger
could test and a verification method that is a command or an observation.**
A PRD written from assumptions is a fantasy with headings.

## When to Use

- The user has an idea, a request, or a complaint but no spec
- "Build a PRD for…", "spec this out", "I want to make X"
- Any build request missing at least one of: **who** it's for, **why now**,
  what **success** looks like, the binding **constraint**
- You catch yourself silently filling in ambiguous requirements before any
  plan or code exists

**When NOT to use** (short path — see Process step 0):
- Single-file or one-line fixes; mechanical changes; pure information requests
- The ask is unambiguous and self-contained
- You already have ≥95% confidence (re-read the stop rule before assuming not)
- A written PRD already exists and is current (use `obvane-build` on it;
  changes to a shipped PRD are delta specs, not rewrites)

**Loading constraint:** this skill needs a live, responsive user. In
non-interactive contexts (CI, scheduled runs, autonomous loops), an
underspecified ask is a named BLOCKER, not a guessing exercise.

## Process

### 0. Path check

Observable predicate: **touches >1 file OR changes observable behavior →
full path.** Otherwise: one-paragraph design note (problem, change, how
verified), no interview ceremony, hand to `obvane-build` short path. Rigid
process on a one-line fix is itself a failure.

### 1. Hypothesis with a confidence number

Before asking anything, write your best read of the ask in one sentence plus
an honest confidence (0–100%):

```
HYPOTHESIS: You want a way to answer "how am I doing?" weekly, and "tracker
app" was the convention that came to mind.
CONFIDENCE: ~30% — missing: who it's for, what "streak" means to you, what
success looks like in a month
```

Numbers below ~70% always carry the one-line reason (what's missing). A high
number you can't defend by predicting the user's next three reactions is
wrong — correct it downward.

### 2. Interview — one question at a time, guess attached

```
Q: <one focused question>
GUESS: <your hypothesis for the answer + the reasoning that produced it>
```

Wait for the reaction before the next question. Never batch (batches get
skim-read; question 3 often depends on answer 1). Always attach a guess (the
user reacts faster to a wrong guess than generating from scratch; it commits
you to being visibly wrong).

**Depth scales with ask size.** A single-file utility: two or three questions,
then restate. A multi-component system: the full ladder. "Nothing fancy, just
something quick" is a real signal — honor it with a SHORTER interview, never
with NO interview. (The baseline that seeded this rule: told "build me a
little tool… nothing fancy," an agent built a complete app with tests and
only afterward recorded the 14 questions it should have asked — every one
answered by a silent assumption, after the fact.)

Listen for **want vs. should-want**: answers that pattern-match best practice
("scalable", "clean", "the standard approach", "I should probably…") without
specifics. When you hear one, ask:

> "If you didn't have to justify this to anyone, what would you actually want?"

**Stop rule (checkable, not a vibe):** you are done when you can predict the
user's reaction to the next three questions you would ask. Floor: several
rounds with confidence not visibly rising means you're asking the wrong
questions — stop and say: "I've asked X questions and still can't predict.
Something foundational is missing. Want to step back?"

### 3. Restate — six lines, explicit yes

```
Here's what I now think you want:
- Outcome:      <one line>
- User:         <one line — who benefits>
- Why now:      <one line — what changed>
- Success:      <one line — how we know it worked>
- Constraint:   <one line — the binding limit>
- Out of scope: <one line — what we are explicitly NOT doing>

Yes / no / refine?
```

The out-of-scope line is non-negotiable: half of misalignment is silent
disagreement about what is *not* being built.

**Explicit yes only.** Not yes: "whatever you think is best" (delegation —
re-ask with two concrete options), "sounds good" / "sure, let's go" (polite
exits — ask "anything you'd refine?"), silence (giving up, not converging).
Corrections fold in; restate again; loop until explicit yes.

### 4. Landscape research — read before writing

Read the actual system the PRD will touch: codebase structure, existing docs,
dependency manifests, the files requirements will name. Cite what you read
(file paths) in the draft. Surface assumptions BEFORE drafting:

```
ASSUMPTIONS I'M MAKING:
1. <stack assumption, from evidence X>
2. <integration assumption, from evidence Y>
→ Correct me now or I'll proceed with these.
```

Silently filling in ambiguous requirements is the most dangerous form of
misunderstanding — assumptions get code built on them.

### 5. Draft PRD.md

Write to [references/prd-template.md](references/prd-template.md). Non-
negotiables per requirement:

- **Acceptance criterion** — testable by a stranger; "and" in the criterion
  means split it
- **Verification method** — an exact command or an observable check
- **Priority** — P0 (ship blocker) / P1 / P2

Reframe vague requirements as measurable success criteria and confirm the
numbers:

```
REQUIREMENT: "make the dashboard faster"
REFRAMED:    LCP < 2.5s on 4G; initial data load < 500ms; CLS < 0.1
             → Are these the right targets?
```

Benchmark Plan and Dogfood Plan sections are mandatory even when the answer
is "no benchmark — reason why" / "dogfood = <the real consumer>". The PRD is
where "done when RUN" gets defined.

### 6. Chunked sign-off

Present the PRD in chunks short enough to actually read (Problem+Goals →
Requirements → Test/Bench/Dogfood → Rollout+Open questions). Get approval
per chunk. **After the final chunk is approved, STOP YOUR TURN.** Do not
start building, planning, or writing code in the same turn — approval of the
PRD is not approval to execute; `obvane-build` picks up from a later turn.

### 7. Closure

Write `CLOSURE.md` per the shared template
([references/closure-template.md](references/closure-template.md))
with the sign-off record (which chunks, when, corrections folded). Save the
PRD in the repo (`docs/PRD-<topic>.md` or project convention) and commit it.

## Gates (block sign-off)

- [ ] Every requirement has a stranger-testable acceptance criterion
- [ ] Every requirement names its verification method (command/observation)
- [ ] Test Strategy + Benchmark Plan + Dogfood Plan sections are filled
- [ ] Out-of-scope items are named (not silent)
- [ ] Every open question has an owner
- [ ] Explicit yes recorded per chunk; assumptions list was surfaced pre-draft
- [ ] Turn ended after sign-off (no same-turn building)

## Common Rationalizations

| Excuse | Reality |
|---|---|
| "The prompt was clear enough" | It was clear to you, who has the context the builder lacks. If you can't write the desired outcome in one sentence right now, it isn't clear. Step 1. |
| "Asking questions wastes their time" | 4–6 targeted questions cost minutes. Building the wrong thing costs days, and the user pays it. |
| "I'll add acceptance criteria later" | Later is never; the PRD is the only contract the builder gets. |
| "I'll figure it out as I build" | Switching costs after code exists are 10x. Discovery during implementation is rework. |
| "They said 'whatever you think'" | That's delegation, not decision. Re-ask with two concrete options. |
| "I'll give them options to pick from" | Options work when they know what they want and weigh trade-offs. Listing widens the search; asking narrows it. |
| "Attaching a guess leads them" | Leading is the point. The risk is sycophancy, not leading — mitigate by being visibly willing to be wrong. |
| "This is obviously a <stack>" | Say the stack from evidence (research step), not assumption. |
| "The user said yes, we're done" | A yes after a vague restate is hollow. Restate concretely, re-confirm. |

Cross-skill excuses: see [references/rationalizations.md](references/rationalizations.md).

## Red Flags — STOP

- Three or more questions in one message (batching, not interviewing)
- A question without your guess attached (surveying, not committing)
- Confidence number under ~70% with no reason attached
- A spec, plan, or task list produced before the explicit yes on the restate
- Starting to build in the same turn as the sign-off
- Requirements with acceptance criteria you couldn't hand to a stranger
- "Out of scope" missing from the restate or the PRD
- An assumption you knew you were making that never got surfaced
- Three rounds without confidence rising (wrong questions — step back)

## Verification

- [ ] Hypothesis + confidence stated in the first turn; <70% carried a reason
- [ ] All questions one-at-a-time with guesses; stop rule met (predict next 3)
- [ ] Six-line restate confirmed with an explicit yes (not delegation/politeness)
- [ ] Landscape research cited real files; assumptions surfaced before drafting
- [ ] Every R has acceptance criterion + verification method + priority
- [ ] Test Strategy / Benchmark Plan / Dogfood Plan filled
- [ ] PRD committed; CLOSURE.md written with sign-off record
- [ ] Turn stopped after sign-off

## Related

- Downstream: `obvane-build` consumes this PRD. A change to a shipped PRD is
  a delta spec (what changes, current behavior, new behavior, success
  criteria incl. what must NOT change) run through the same gates.
- Optional accelerators (if installed, never required): superpowers
  `brainstorming`, agent-skills `interview-me` / `spec-driven-development`.
