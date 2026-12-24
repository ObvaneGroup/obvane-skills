# Micro-Test Protocol

For wording-level skill edits — the kind where the failure mode is "the agent
complies in shape but not in substance," and the fix is guidance text, not a
new gate. Full pressure scenarios are the final gate but are slow and
expensive per iteration; micro-tests verify the wording FIRST, so full
scenarios are spent only on candidate-winning text.

## When required

- The edit changes guidance wording (rationalization rows, red flags,
  process prose) rather than adding/removing a gate
- The failure being fixed is "output shape" or "silent non-compliance", not
  a hard skip
- NOT required for pure reference additions or gate changes (those use full
  scenarios)

## The protocol

1. **One fresh-context sample per call.** Any mechanism that yields an
   independent context: a single-shot subagent, a headless CLI run (e.g.,
   `opencode run`), or a raw API call. No session memory, no prior turns.
   (Receipt: RETRO-2 and RETRO-3 each discovered a mechanism outside the
   originally named set — CLI and API respectively — and both worked; the
   option space is named so future runs don't rediscover it.)
   **Purity-by-discipline fallback:** if the harness has NO fresh-session
   tool at all, the current session may stand in — but only with the
   approximation DECLARED: fresh clone/checkout, docs-only reading, no code
   inspection until first output, stated in the record. A fallback without
   declared discipline is not a fallback; it is contamination. (Receipt:
   green2-launch2/3 agent cold-starts and green2-retro2's same-session
   evaluator all declared their discipline explicitly.) The system prompt is the
   realistic context the guidance will live in (the full skill or template),
   not the guidance sentence in isolation.
2. **Always include a no-guidance control.** Same task, same model, same
   conditions, WITHOUT the guidance. If the control does not exhibit the
   failure, there is nothing to fix — stop and do not author the guidance.
   (Guidance authored against a failure that isn't there constrains agents
   that would have solved the task directly.)
3. **≥5 reps per variant.** Single samples lie. Run the task 5+ times per
   variant (control and treatment).
4. **Read every flagged match manually.** Score programmatically if you like,
   but template echoes and quoted counter-examples masquerade as hits;
   automated counts alone overstate both failure and success. A "match" is a
   hit only if a human (or a careful model pass) confirms the behavior.
5. **Variance is a metric.** When guidance lands, reps converge on the same
   shape. Five different interpretations across five reps means the wording
   isn't binding — tighten the form before adding words.

## Scoring

For each rep, record: did the unwanted behavior appear? (binary, from manual
read). Report per variant: hits/5, plus the verbatim rationalizations observed.
The treatment wins only if:

- control shows the failure (≥3/5 typically — a control at 0/5 voids the test)
- treatment suppresses it (≤1/5)
- treatment reps converge in shape (low variance)

A treatment that merely shifts the failure's wording without changing the
behavior is a wash — the wording isn't binding yet.

## Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| Testing the guidance sentence in isolation | Real guidance lives inside a full skill/system prompt; isolation overstates its power |
| Skipping the control | You can't attribute the fix to the guidance if you never saw the failure without it |
| One rep | Variance eats single samples; the classic "it worked once" trap |
| Automated regex scoring only | Quoted counter-examples and template echoes register as hits; read everything flagged |
| Adding words when variance is high | High variance = the form isn't binding; more words on a non-binding form makes it noisier, not stricter |
| Nuance clauses as a fix | "Don't X unless it matters" reopens the negotiation the guidance just closed; express real exceptions as conditionals on observable predicates |

## Recording

Micro-test results go in the edited skill's baseline receipt (v2.x:
`evals/<skill>/baseline.md`; since v3.0.0: git history — the commit or a
recreated receipt file), under the edit they
justify: variant definitions, per-rep hit table (manual-read verdicts),
control result, convergence note. The changelog entry for the edit cites this
file.
