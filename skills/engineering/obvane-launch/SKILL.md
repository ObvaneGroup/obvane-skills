---
name: obvane-launch
description: Use when a repo must go live publicly — "is this ready to launch?", "open-source this", "make this GitHub-ready", pre-launch hardening, or launch-week triage under time pressure. Runs a deterministic census, dispositions a launch matrix row-by-row, executes every documented command, runs a cold-start eval (stranger + agent) in a fresh environment, and closes only when the gate stack passes with receipts.
---

# Obvane Launch

## Overview

"Ready to launch" is not a vibe; it is a falsifiable claim. The spine of this
skill is the **stranger test**: can someone who has never seen this repo —
human *or* agent — go from zero to working **using only what's in the repo**,
in ≤5 minutes, with zero undocumented steps? "Professional" becomes numbers:
time-to-first-success and stumble count, logged like any other evidence.

A repo is judged twice: by humans (the 30-second scan — README, badges,
license, activity) and by agents (can it navigate, build, test, verify?).
Both audiences are first-class launch targets.

Evidence rules: [references/evidence-contract.md](references/evidence-contract.md).
A launch claim without an artifact does not exist.

## When to Use

- "Is this repo ready to launch / open-source / publish?"
- "Make this GitHub-ready" — pre-launch hardening, launch-week triage
- A repo that works but has never been seen by a stranger
- Before announcing, publishing to a registry, or making a repo public

**When NOT to use:** internal-only repos with no public surface (run
`obvane-audit` — the trust matrix is overkill there); a single doc file
(just write it); an ongoing release process (that's release engineering,
not a launch event).

## Process

### 0. Path check + scope

- Name the launch unit: whole repo or subsystem.
- **Time-pressure mode** (observable predicate: launch < 48h out): run the
  safety-critical rows first (secrets, license, version consistency, broken
  doc commands, CI status) + the cold-start eval; defer debt rows (docs
  polish, CoC, issue templates) with flip facts + watchers recorded in
  CLOSURE. **The cold-start eval is never skipped** — it is the identity
  gate; everything else is negotiable.

### 1. Deterministic census — scripts, not vibes

Run everything computable, in order. BLOCKED discipline applies: an
un-runnable capability is recorded with exact error + workaround attempt +
owner + retry — never silently skipped.

1. Trust-file presence: LICENSE, SECURITY.md, CONTRIBUTING.md, CHANGELOG.md,
   README, AGENTS.md, CI config, .gitignore, .env.example, CoC (optional row)
2. **Secret scan INCLUDING git history** — gitleaks/trufflehog when available;
   otherwise a documented grep-pattern fallback (`sk-`, `api_key`, `password`,
   `token`, `BEGIN PRIVATE KEY`) over the tree AND `git log -p`. "No secrets,
   I'm sure" is a vibe; the scan is a command.
3. **Version consistency** — one command comparing packaging metadata vs
   package code vs CHANGELOG vs README claims
4. Dependency audit (npm audit / pip-audit / equivalent) — recorded, not absorbed
5. Git hygiene: tracked `.env`? committed build artifacts? large binaries?
   history fit for public eyes?
6. CI status: config present? last run green? badges honest?

Artifacts: `EVIDENCE/launch/census/` — every command + raw exit status.

### 2. Launch matrix audit

Disposition EVERY row of [references/launch-matrix.md](references/launch-matrix.md)
with evidence:

- `done` — evidence file cited
- `gap` — becomes an `obvane-build` task (acceptance criterion + verification)
- `held` — flip fact + watcher (real, not launch-blocking)
- `blocked` — capability + owner + retry
- `n/a` — reason quoted (e.g., "no network surface")

Zero-limbo rule: no row may rest on "looks fine." Output: `LAUNCH-MATRIX.tsv`
— the audit's state of record.

### 3. Docs-as-tests — run every documented command

Extract every command from README, docs/, CONTRIBUTING, AGENTS.md; execute
each in a clean state; log results. Every failure is a `gap` with a log.
A README whose quickstart was never run on a clean machine is a hypothesis,
not documentation. The rule extends to claims: "fast" in the README needs a
logged measurement (`obvane-bench` receipt) or the claim gets downgraded.

### 4. Gap closure via obvane-build

Every `gap` row becomes a build task. Doc fixes are testable (command +
expected output), so they get TDD treatment where possible: the test IS the
documented command. No new machinery here — `obvane-build` owns execution;
this skill owns the matrix and the gates.

### 5. Cold-start eval — the central receipt

Per [references/cold-start-protocol.md](references/cold-start-protocol.md):
a fresh environment (genuinely fresh for the stack), following the docs
literally as a stranger, logging every stumble, timed to first success.

**Pass criteria: time-to-first-success ≤5 min, zero undocumented steps, zero
stumbles that change the outcome.** A transcript WITH stumbles is a gap list
with timestamps; a transcript without is the goal.

### 6. Agent cold-start

Give a fresh agent ONLY the repo + a realistic task chosen from the repo's
actual surface ("add feature X" / "fix bug Y"). Pass: the agent navigates,
builds, tests, and completes using only repo content — AGENTS.md counts as
repo content; that is the point. Log completion, stumbles, missing guidance.
An agent that cannot navigate the repo is half-broken; this gate receipts it.

### 7. Launch gate + CLOSURE

The launch gate stack — all pass or named:

- [ ] Cold-start eval passed (transcript + timing logged)
- [ ] Agent cold-start passed (transcript logged)
- [ ] Secret scan clean (executed, history included)
- [ ] Version consistency green (executed check)
- [ ] CI green or BLOCKED-with-reason (no silent skips)
- [ ] Every documented command executed (docs-as-tests log)
- [ ] Trust files present and correct (census log)
- [ ] LAUNCH-MATRIX.tsv fully dispositioned (zero limbo)
- [ ] CLOSURE.md per [references/closure-template.md](references/closure-template.md)
      — status: LAUNCH-READY | LAUNCH-READY-UNDER-TIME-PRESSURE | NOT-READY;
      every held row carries a flip fact

## Common Rationalizations

| Excuse | Reality |
|---|---|
| "The README is fine, just long" | Length ≠ clarity. If the quickstart is >5 commands it's a tutorial wearing a README's clothes. The cold-start measures this — run it. |
| "Tests prove it works" | Tests prove the code, not the onboarding. The stranger has no context. The cold-start eval IS the stranger. |
| "AGENTS.md is overkill" | Agents are a first-class audience. The agent cold-start gate receipts whether this excuse costs anything. |
| "No secrets, I'm sure" | Sure is a vibe; the scan is a command — and it scans history, not just HEAD. |
| "Badges are decorative" | Honest badges are trust surface. A red badge you ignore teaches strangers to ignore the rest. |
| "Docs later" | Strangers are reading now. "Later" is where docs go to die — and docs-as-tests finds the lies today. |
| "It's ready, I feel it" | Feelings are not in the gate stack. Run the census. |
| "The cold-start is just a smoke test" | It's the identity gate: the only check that simulates the actual reader. Everything else checks parts; this checks the whole. |
| "Version doesn't matter for a small repo" | Drift is discovered by the first person who installs from the registry and reads the code. One command checks it. |

Cross-skill excuses: [references/rationalizations.md](references/rationalizations.md).

## Red Flags — STOP

- "Looks good to me!" with zero executed checks behind it
- A cold-start eval never run — or run in the repo's own dirty environment
- Version drift discovered by a user instead of the census
- `.env` tracked by git (or a secret found in history after launch)
- README quickstart >5 commands to first success
- A matrix row dispositioned "fine" with no evidence file
- A claim ("fast", "easy to use") with no logged measurement
- Any gate row `unknown` at closure — unknown fails

## Verification

- [ ] Census artifacts in EVIDENCE/launch/census/ (every command + raw exit)
- [ ] LAUNCH-MATRIX.tsv fully dispositioned, zero limbo
- [ ] Docs-as-tests log: every documented command executed with result
- [ ] Cold-start transcript + timing in EVIDENCE/launch/cold-start/
- [ ] Agent cold-start transcript in EVIDENCE/launch/agent-cold-start/
- [ ] Gate stack: every row pass or named (blocked/held with owner/flip-fact)
- [ ] CLOSURE.md per template; status one of the three named values

## Related

- Orchestrates: `obvane-build` (gap closure — doc fixes get its TDD),
  `obvane-audit` (trust-surface deep-dive when the census raises security
  questions), `obvane-bench` (receipts for performance claims in docs).
- Fed by: `obvane-retro` (week-one lessons — a launch is a run; the first
  week is its eval).
- The matrix and cold-start protocol are this skill's references; the
  evidence and closure contracts are shared.
