# Lens Checklists

Five lenses. Each produces LEADS (file:line + claim + next test), never
verdicts. Zero leads from a lens is valid. Work the lenses in order; money
paths and external boundaries first.

## 1. Correctness

- Arithmetic: rounding direction, units/decimals consistency, overflow and
  truncation at type boundaries, `>=` vs `>` at every threshold, zero and
  one as inputs, first-element/last-element assumptions
- State: every writer of every mutable field; check-then-act gaps; partial
  failure mid-operation (what is left behind?); idempotency of retries
- Input validation at every boundary that accepts external data (user input,
  files, network, env, DB): type, range, emptiness, encoding, injection
- Error paths: not just the happy path — every error branch has a test or a
  named reason it doesn't
- Contracts: does the code do what its own docs/Naming/comments claim? A doc
  that contradicts behavior is a lead in BOTH directions (code bug or doc bug)
- Concurrency where present: shared state writers, ordering assumptions,
  time-of-check/time-of-use

## 2. Security

- Trust boundaries drawn and crossed correctly: every external input is
  untrusted until validated; internal modules do not re-validate what the
  boundary already checked (and vice versa — nothing assumes a check that
  isn't there)
- AuthN/AuthZ: every privileged operation has a caller check; privilege
  checks at the boundary, not deep inside where a new caller bypasses them;
  no role/permission assumed from "the UI won't send that"
- Injection: queries, shell commands, paths, templates — parameterized or
  escaped at the sink, not just the source
- Secrets: none in code, logs, errors, or version control; none leaked through
  error messages or stack traces
- Crypto/config sanity: known-weak primitives, hardcoded IVs/salts,
  debug flags reachable in production, CORS/TLS settings as configured
- Dependency surface: known vulnerabilities, unmaintained critical deps,
  install-time code execution

## 3. Performance

- Measure before optimizing — every perf lead cites where the time goes
  (profile output, timing run) or names the measurement that would
- Algorithmic: accidental O(n²) over data that grows; N+1 query/fetch
  patterns; repeated work inside loops that could hoist
- Unbounded: loops, fetches, buffers, retries, queues with no ceiling;
  pagination missing on list endpoints
- Hot paths: allocation in tight loops, synchronous work that could be
  deferred/async, blocking calls on request threads
- Caching: stale-by-design caches documented; cache keys that can collide;
  missing invalidation on write
- Resource limits: connection pools, file handles, memory ceilings — what
  happens at the limit?

## 4. Simplicity

- Chesterton's Fence: before flagging "weird" code, find out what it defends;
  a fence with no visible reason is a lead ("document or remove"), not a bug
- Dead surface: unreachable code, unused exports, feature flags permanently
  on/off, config knobs with one value, compatibility shims with no remaining
  callers
- Duplication: the same logic in two places will drift; divergence between
  copies is a finding waiting to happen
- Accidental complexity: abstractions with one implementation; generalization
  before the third use case; indirection that hides more than it reveals
- Size: files/modules past healthy boundaries; a change that grows an
  already-large file instead of decomposing it

## 5. Operability

- Observability: can an operator answer "what is it doing right now" from
  logs/metrics alone? Structured logging at decision points; errors with
  context, not just "failed"
- Failure behavior: graceful degradation vs silent wrongness; timeouts and
  retries with bounds; what does an on-call human see at 3am?
- Reproducibility: deterministic builds/tests; pinned dependencies; no
  machine-specific assumptions in scripts
- Recovery: migration rollbacks; data repair paths; the runbook question —
  is every manual step written down somewhere?
- Config hygiene: defaults that are safe; required config that fails loudly
  at startup, not at first use

## Disposition reminder

Every observation from these lenses becomes a lead with: `id, file:line,
claim, actor, next test, status` (see lead-contract.md). Scanner hits enter
the same pipeline via triage.tsv — sites first, mechanisms after.
