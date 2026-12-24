# The Dogfood Law

Dogfooding is running **the real artifact as its real user would** and
recording what happened. It is the last gate before closure because it is
the only gate that catches the class of failure tests structurally cannot:
the code works, the tests pass, and the product is still wrong for a human.

## The law

**No mock in the dogfood path.** Every component the scenario depends on is
the real one, reached the way production reaches it. A harness that
manufactures the scenario proves the pattern, not the product.

Concretely banned in the dogfood path (unless the PRD explicitly sanctions
them):

- mocks/stubs standing in for in-scope components
- hand-set state that production would have created through real calls
  (constructor-set values, direct DB writes, env vars production never sets)
- the author pranking their own role/permissions "for convenience"
- asserting "call succeeded" where the user's actual outcome (output, balance,
  rendered screen, stored record) is observable

## What dogfooding looks like per artifact type

| Artifact | Real use | Transcript records |
|---|---|---|
| CLI | the exact invocation a user runs, with real args on real data | command + full stdout/stderr + the observable the user checks |
| Service/API | a real HTTP client against a running instance with real auth | request + response + state change observed afterward |
| Web UI | the flow a human drives, in a browser | what was clicked/typed + what rendered + console/network errors |
| Library | a throwaway consumer program written as an outsider would | consumer source + its output |
| Data pipeline | one real run on real-shaped input | input + output diff + timing |
| Deployed contract/system | the real entry point on the real deployment (pinned state) | call + on-chain/observed state delta |

## Rules

1. **Write the consumer as an outsider.** The dogfood consumer must not know
   internals it shouldn't. If the transcript requires explaining the
   implementation to use the product, the product has a design bug — record
   it as a review finding, not a dogfood success.
2. **Transcripts are files.** `EVIDENCE/dogfood/<date>-<artifact>.txt` with
   the exact commands at the top. A transcript without its commands is a
   screenshot.
3. **Failures are findings.** A confusing error message, a missing flag, a
   10-second wait with no feedback — these are product defects with evidence.
   They go in the review findings with severity labels, not in a "notes"
   appendix nobody reads.
4. **If the real thing can't run, say so.** No creds, no data, no deploy,
   no browser? That is a named BLOCKER in CLOSURE (capability + owner +
   retry), never a silent downgrade to "tested with mocks instead".
5. **One real scenario minimum, the PRD's scenarios all of them.** The PRD's
   Dogfood Plan is a checklist; every line gets executed or gets a BLOCKER.

## Why this is a gate, not a nice-to-have

Tests verify the code matches its spec. Dogfood verifies the spec matches
reality. Skipping dogfood is how "green suite, unusable product" ships — the
most expensive class of release, because every layer below it said "done".
