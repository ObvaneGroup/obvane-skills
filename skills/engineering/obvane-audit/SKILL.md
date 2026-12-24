---
name: obvane-audit
description: Use when an existing codebase must be assessed or hardened — "audit this repo", "what's wrong with X", pre-refactor review, security or performance sweep, "is this safe to build on". Runs a capability census, deterministic sweeps first, five lens passes producing file:line leads, an exhaustion loop where every lead ends terminal (fixed | refuted | held with flip-fact | blocked with owner), and a report where every number comes from an executed log and coverage honesty is stated.
---

# Obvane Audit

## Overview

An audit is not a reading. It is a set of claims, each backed by an executed
test or a named hold — and a coverage statement that tells the reader exactly
what was and was not examined. The failure this skill exists to prevent is
the audit that produces opinions: scanner output pasted as findings, "reviewed,
looks fine" as a disposition, severity guessed from vibes, and a report whose
numbers appear in no log anywhere.

**Core principles:** a lead is not a finding (only an executed, controlled
mechanism is); deterministic tools run first and models judge ambiguity
second; "reviewed" is never a disposition; every reported number appears in
an executed log. Evidence rules:
[references/evidence-contract.md](references/evidence-contract.md).

## When to Use

- "Audit this repo", "what's wrong with X", "is this safe to refactor/build on"
- Pre-release hardening pass on an existing codebase
- Security, performance, or correctness sweep of a target area
- Turning audit findings into work: top findings convert to PRD-lite rows for
  `obvane-build`

**When NOT to use:** greenfield work with a spec (that's `obvane-build`);
optimizing one measurable metric on working code (that's `obvane-bench`);
a single known bug (fix it with TDD — the audit machinery is overkill).

## Process

### 1. Admission + census — know what you're auditing

Before any analysis:

- Build/test/lint state: run them; record outputs in `EVIDENCE/census/`.
  A suite that cannot run is `BLOCKED` with the exact error and a named
  workaround — recorded, never silently skipped. An audit of code whose tests
  cannot run is auditing shadows.
- Toolchain pins: language/runtime versions, dependency manifests, lockfiles.
- Surface inventory: modules, entry points, external interfaces, data stores,
  generated vs handwritten code, vendored code (excluded from findings by
  default — vendor bugs are upstream's).
- **A capability that cannot run fails the audit closed, not open**: record
  it in `EVIDENCE/census/BLOCKED.md` with the missing capability, owner, and retry
  condition. A run never reports clean while part of the mandated tooling did
  not run.

### 2. Deterministic first

Everything computable runs as a command, in this order, before any model
judgment:

1. Test suite (with coverage if available)
2. Linters/type checkers as the project configures them
3. Static scanners appropriate to the stack (dependency audit, secret scan,
   SAST as available)
4. Diff-vs-upstream / diff-vs-last-release where one exists (fresh and changed
   code is where findings concentrate)

**Scanner output is a SITE, never a finding.** A scanner names a location and
a pattern; a finding is an executed mechanism with a victim. Every scanner
row gets dispositioned in `triage.tsv`: `investigate | noise (reason) |
upstream | vendor`. Minutes, not hours — the budget belongs to step 4.

### 3. Lens sweeps — produce leads, not verdicts

Walk the codebase through five lenses (checklists:
[references/lens-checklists.md](references/lens-checklists.md)):
correctness, security, performance, simplicity, operability. Each observation
becomes a LEAD with the full contract in
[references/lead-contract.md](references/lead-contract.md): id, `file:line`,
claim, actor, the next test that could change its disposition, status.

Rules:

- Every lead carries `file:line`. A claim you cannot locate is not a lead.
- Every lead names its next test. A lead with no test that could change it is
  documentation — drop it from the board, don't carry it.
- Lens output is hypotheses with locations. Zero leads from a lens is a valid
  result; inventing one is a defect.

### 4. Lead loop — exhaust or block, in priority order

For every lead, highest-value first (money paths, external entry points,
unvalidated input boundaries before internals):

1. **Read the actual code at the line.** Re-derive the mechanism from source.
   Citations are verified by reading the cited function, not the summary.
2. **Cheapest discriminating test first.** A unit test before a fork, a fork
   before a live deploy. The test must be able to change the disposition.
3. **Controls, always:** a positive control (the intended path executes on
   real code) and a negative control (removing the suspected cause removes
   the effect). One control = a hypothesis, not a result.
4. **Edge variant:** the boundary case the mechanism implies (zero, max,
   empty, malformed, duplicate, concurrent).
5. **Failure triage on every failed test:** `CODE-REFUTED` (guard prevents
   it — name the guard) / `HARNESS-FAIL` (fix and rerun; never promote a
   harness failure into a finding) / `ENV-FAIL` (record, rerun) /
   `BLOCKED-INFRA` (exact missing capability + owner + retry).
6. **Terminal disposition — one of:**
   - `fixed` — executed test shows the defect; fix verified by the same test
   - `refuted` — executed discriminating test shows the guard/behavior holds
     (a refutation with a log is a deliverable; "read the code" is not)
   - `held` — real but not actionable now: FLIP FACT (the observable event
     that would promote it) + WATCHER (the check that detects it)
   - `blocked` — capability + owner + retry date
   - `oos` — out of scope: quote the boundary (PRD/doc/convention)

**"Reviewed" is never a disposition.** Every lead on the board ends terminal.
A board with leads in "looked at it" limbo at report time is a process
failure, recorded as such.

### 5. Report

`REPORT.md` + findings in `EVIDENCE/audit/`:

- **Severity by measured effect**, not pattern familiarity: what actually
  breaks, for whom, how much (numbers from logs). When adjacent severities
  are plausible, pick the lower one.
- **Every number in the report appears in an executed log** (test output,
  timing run, census query). Extrapolated figures are violations, not
  estimates.
- **Findings** (executed mechanism + victim + control), then **Hardening
  notes** (real but no victim/no action — held items live here), then
  **Coverage honesty** (mandatory section): what was tested, what was read
  only, what was shadow/unsupported, what was blocked, and the calibration
  behind any scanner used. An audit that cannot state its blind spots is
  overselling.
- **Conversion:** each actionable finding gets a PRD-lite row (statement +
  acceptance criterion + verification method) ready for `obvane-build`.

### 6. Domain hooks

If the target repo carries its own domain playbook (e.g.,
`docs/audit-methodology.md`, a SECURITY.md, an audit checklist), discover it
at step 1, invoke it inside the lens sweeps where it overlaps, and ANNOUNCE
it in the report (what was loaded, what it changed). obvane-audit owns the
general flow and the evidence contract; the project's playbook owns its
domain knowledge. No playbook found → proceed generic, say so.

## Gates

- [ ] Census complete; every un-runnable capability recorded BLOCKED with workaround
- [ ] Every scanner row dispositioned in triage.tsv
- [ ] Every lead carries file:line + next-test at creation
- [ ] Every lead terminal at report time: fixed | refuted | held (flip+watcher) | blocked (owner) | oos (quoted)
- [ ] Every finding has positive AND negative control evidence
- [ ] Every reported number traceable to an executed log
- [ ] Coverage honesty section present and specific
- [ ] Actionable findings converted to PRD-lite rows

## Common Rationalizations

| Excuse | Reality |
|---|---|
| "The scanner flagged it, it's a finding" | It's a site. Findings need an executed mechanism + a victim + a control. Most scanner rows are noise; disposition them fast. |
| "I reviewed that function, looks fine" | Reviewed is not a disposition. Name the test that would change your mind, or drop the lead. |
| "It's an edge case, not worth a test" | Edge cases are where findings live. One test settles it one way or the other; "probably fine" settles nothing. |
| "The mechanism is real, that's enough" | Mechanism-true is not impact-true. Without a victim and a measured effect it's a hardening note. |
| "Severity: High, it's security" | Severity is measured effect on a real victim, not pattern category. A high-severity-looking pattern with no victim is a note. |
| "The report is long enough" | Length is not coverage. Every claim cites a log or it's an opinion. |
| "Tests can't run, I'll audit anyway" | You may, but the report says so: tests-un-runnable is a coverage hole, stated, not absorbed. |
| "I'll keep the lead open, might come back to it" | Open leads at report time are process failures. Terminal or drop. |

Cross-skill excuses: [references/rationalizations.md](references/rationalizations.md).

## Red Flags — STOP

- A finding with no executed test behind it
- A scanner row reported as a bug without a mechanism
- "Reviewed / looks fine / seems safe" as a lead's final state
- A number in the report that appears in no log
- Zero negative controls anywhere in the evidence
- A report with no coverage-honesty section
- Leads still open at report time
- Severity adjectives without a measured effect

## Verification

- [ ] CENSUS artifacts + BLOCKED rows in EVIDENCE/census/
- [ ] triage.tsv complete (every scanner row dispositioned)
- [ ] leads board: every row terminal with its disposition type
- [ ] Each finding: mechanism + victim + positive control + negative control, all in executed logs
- [ ] REPORT.md has findings / hardening notes / coverage honesty, in that order
- [ ] PRD-lite rows produced for actionable findings

## Related

- Downstream: `obvane-build` consumes the PRD-lite rows; `obvane-bench` takes
  performance findings as measurement targets.
- Upstream: nothing — an audit can start cold.
- Optional accelerators (never required): agent-skills `security-and-hardening`
  / `performance-optimization` / `code-simplification` as lens deep-dives.
