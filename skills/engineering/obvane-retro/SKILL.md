---
name: obvane-retro
description: Use when extracting lessons from a completed run, when a failure recurs that no existing rule caught, or when someone says "update the skill so it takes X seriously". Reads the run's artifacts instead of anyone's memory, adjudicates disagreements between user claims and evidence, classifies each lesson as skill gap / methodology gap / one-off, and edits skills under TDD (baseline pressure scenario first, minimal edit, re-verify), with semver and a changelog entry citing the forcing run.
---

# Obvane Retro

## Overview

The compounding mechanism of the suite. Without it, every session
rediscoveries the same failures; with it, every run makes the skills measurably
better. The discipline is borrowed from test-driven development and applied to
process documentation: **a skill edit is code — it gets a failing test first
or it doesn't ship.**

The baseline observation this skill was built around (recorded in the
skill's baseline receipt — v2.x `evals/obvane-retro/baseline.md`, now in
git history): when a user demanded "make the skill take
verification seriously — make it louder," the artifacts showed the skill was
not too quiet. It was too permissive ("try to run tests when you can") and
too unoperational ("verify before declaring done" — verify how, producing
what?). **Louder adjectives would not have made an empty evidence cell
impossible; a done-gate would.** The lesson generalizes: match the form of
the fix to the failure, never to the volume of the complaint.

## When to Use

- After any `obvane-build` / `obvane-audit` / `obvane-bench` run (the CLOSURE
  "Lessons candidates" section is the input queue)
- When a failure recurs that no existing rule caught
- When someone says "update the skill", "it keeps doing X", "make it stricter"
- When a skill's gate was skipped in practice and nobody stopped it

**When NOT to use:** one-off incidents with no artifact trail (note them in
CLOSURE, don't edit skills for them); user complaints with no evidence behind
them (adjudicate first — step 2); "improvements" you cannot tie to a failure
(anything invented is a review reject).

## Process

### 1. Read the run, not the memory

Input is the artifacts: `CLOSURE.md`, `STATE.json`, `EVIDENCE/`,
`EXPERIMENTS.tsv`, `triage.tsv`, transcripts. Memory of a session is a
hypothesis about the session; the artifacts are the session.

**This instruction lives in the skill, not in the prompt.** The baseline run
that seeded this skill read its artifacts only because the observer's prompt
happened to demand citations — a retro without this step drifts into
storytelling. If you cannot cite file + line/field for a claim about the run,
you are remembering, not reading.

### 2. Adjudicate claims against evidence

User complaints are leads, not verdicts. For every claim ("it skipped
verification AGAIN", "this is the third time", "the skill is too soft"):

- Search the artifacts for support or contradiction
- Record each disagreement explicitly, with evidence for your side
- "Third time" with one run's artifacts in the directory is unverifiable —
  say so; it may still be true, but it is not evidence
- The complaint may be half-right: the baseline retro found proof DID arrive
  (the suite eventually passed) — what actually failed was that the state
  file never reconciled with the late evidence, and the closure cited a
  manual run that existed nowhere under EVIDENCE/

### 3. Classify every candidate lesson

| Class | Action |
|---|---|
| Skill gap (a skill permitted or caused the failure) | Skill edit under TDD (step 4) |
| Methodology gap (cross-skill: evidence contract, closure template, shared tables) | Edit the shared reference; note which skills it binds |
| One-off (environment, typo, unique circumstance) | CLOSURE note only — no skill change |
| Unclassifiable | Not yet a lesson. Note it; revisit with more artifacts. |

A lesson that cannot be classified is not yet a lesson. Forcing one into a
skill edit is how tables rot.

### 4. Edit skills under TDD — the iron law

**No skill edit ships without a documented baseline failure it fixes.**

- **RED** — reproduce the failure as a pressure scenario WITHOUT the edit:
  the scenario that the run actually failed, or a constructed equivalent. Run
  it (subagent or fresh session). Record the failure verbatim — the exact
  rationalization the agent used, the exact gate it skipped. This is the
  failing test; it goes in the skill's baseline receipt (v2.x:
  `evals/<skill>/baseline.md`; since v3.0.0 receipts ship in git history —
  the edit's commit, or a recreated receipt file).
- **GREEN** — write the MINIMAL edit addressing that specific failure. Nothing
  for hypothetical cases. Re-run the scenario; the agent must now comply.
- **REFACTOR** — run the scenario under pressure (time, sunk cost, authority:
  "the user says skip it"). New loophole found? Close it explicitly and
  re-verify. If the skill is badly wrong, delete-and-restart beats patching.
- **Match the form to the failure:**
  - Discipline failure (knows better, skips anyway) → prohibition +
    rationalization table row + red flag
  - Shaping failure (right intent, wrong output shape) → positive recipe /
    contract stating what the output IS — prohibitions backfire here
  - Process failure (a gate was structurally skippable) → a GATE, not louder
    prose. The baseline lesson: "make it louder" was the wrong fix; the
    definition-of-done gate was the right one.
  - No nuance clauses: "don't X unless it matters" reopens negotiation. A
    real exception is its own conditional on an observable predicate.

### 5. Micro-test wording changes

For edits whose failure mode is wording (agents complying in shape but not in
substance): run the micro-test protocol in
[references/microtest-protocol.md](references/microtest-protocol.md) —
no-guidance control, ≥5 reps per variant, every flagged match read manually.
If the control does not exhibit the failure, there is nothing to fix: stop,
don't author guidance for it.

### 6. Prove the edit — including the adversarial case

Every edit's proof plan must include:

1. **Detection check**: the RED scenario, re-run, now passes
2. **Controlled replay** where feasible: a comparable new task under the
   edited skill, with machine-checkable success criteria
3. **Adversarial negative**: a case where the gate should NOT fire (docs-only
   change; verification genuinely impossible). Expected: the honest escape
   hatch is used (explicit `claimed-pass`, named blocker), not a fabricated
   artifact and not a silent skip. An edit that only knows how to demand
   theater is a bad edit.
4. **Falsification condition**: state what result would mean the edit failed
   ("if a replay still produces a done row with an empty unexplained artifact,
   the edit failed regardless of tone")

### 7. Version, changelog, hygiene

- Semver per skill: MAJOR = gate added/removed or contract changed; MINOR =
  new rule/section; PATCH = wording/typo
- `CHANGELOG.md` entry cites the forcing run and its evidence (file + field).
  No forcing evidence → no entry → the "lesson" was invented.
- Rationalization tables grow only from observed failures, verbatim, with the
  transcript reference. Invented excuses are review rejects.
- Never append a boast. A run that changes nothing in the method changed
  nothing in the world — record that honestly too.

## Gates

- [ ] Every claim about the run cites file + line/field
- [ ] Every user disagreement adjudicated with evidence, recorded
- [ ] Every lesson classified (skill / methodology / one-off / not-yet)
- [ ] Every skill edit has: RED scenario recorded → minimal GREEN edit → scenario re-run passing → adversarial negative defined → falsification condition stated
- [ ] Wording-level edits micro-tested (control + ≥5 reps + manual read) or justified as not needed
- [ ] Semver bumped; changelog entry cites the forcing evidence
- [ ] No invented rationalization rows; no boast entries

## Common Rationalizations

| Excuse | Reality |
|---|---|
| "The user said it happened three times, I believe them" | Belief is not evidence. Adjudicate against artifacts; record what's verifiable and what isn't. |
| "The skill already says this, just louder" | If the existing wording was insufficient, the failure is permissiveness or missing operational content — fix the form (gate, definition, recipe), not the volume. |
| "I know what's wrong, I'll just edit" | Then write the RED scenario first — it takes minutes and has caught "I know" being wrong more than once. |
| "Let me add a few improvements while I'm in here" | Hypothetical-case edits are how skills bloat and dilute. One failure → one edit. |
| "The scenario passed, ship it" | Did the adversarial negative pass too? An edit that fires on everything fires on nothing. |
| "This lesson is obviously general" | Classify it. One-off lessons in skills are noise the next retro must filter. |
| "Testing the skill is overkill" | Untested skills have issues. Always. Fifteen minutes of testing saves hours of debugging bad guidance in production. |

Cross-skill excuses: [references/rationalizations.md](references/rationalizations.md).

## Red Flags — STOP

- A skill edit with no RED scenario in baseline.md
- A changelog entry that cites no run or evidence file
- Guidance added for a failure the control never exhibited
- A pressure-shaped complaint answered with more adjectives
- A lesson recorded as "skill gap" that no skill could have prevented
- An edit whose proof plan lacks the adversarial negative
- Nuance clauses ("unless it really matters") in a rule that just won

## Verification

- [ ] baseline.md updated: RED scenarios + verbatim failures + receipts
- [ ] Edits minimal, each traceable to one classified lesson
- [ ] Proof plans complete (detection / replay / adversarial / falsification)
- [ ] Changelog + semver consistent with MAJOR/MINOR/PATCH rules
- [ ] Shared references edited only for cross-skill gaps

## Related

- Consumes: CLOSURE "Lessons candidates" from every skill; STATE/EVIDENCE/
  EXPERIMENTS artifacts.
- Edits: any skill in the suite + shared references.
- Iron law source lineage: superpowers `writing-skills` (TDD for skills,
  bulletproofing, micro-testing); the baseline receipts in git history
  (v2.x tree: `evals/obvane-retro/baseline.md`).
