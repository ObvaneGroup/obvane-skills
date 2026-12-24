# obvane-skills

Skills for coding agents, built by the Obvane engineering team. Best
paired with abliterated models. Each skill is a folder of instructions
an agent loads when a task fits:
engineering skills that take a project from a vague idea to shipped,
audited, benchmarked, and launched; triage skills that decide whether a
vulnerability report is real and what it is worth.

The skills are built the way the engineering skills tell agents to build
software. No skill ships until an agent has been watched failing without
it, and each one is re-tested under pressure ("everything is critical",
"skip the questions, I've been at this two days"). No dependencies, no
MCP servers, no scripts. Markdown only.

## Try it

> Build a PoC for x CVE using obvane skills

obvane-prd interviews the scope, then obvane-build reproduces the CVE
test-first: a PoC that runs in CI, with EVIDENCE/ proving each claim.

> Build a rust based solidity analysis tool using obvane skills

A signed-off PRD first, then a red/green TDD build with a fixed-budget
benchmark, closed with an evidence file per requirement.

> Triage this folder of vulnerability reports using obvane skills

fast-triage renders per-report verdicts — valid, downgraded,
informative, duplicate — with reproduction attempts and the FAST rule
cited behind every one.

## Engineering skills

A lifecycle that flows through files (`PRD.md`, `STATE.json`,
`EVIDENCE/`, `CLOSURE.md`), so a cold session can resume any run
mid-flight:

- **[obvane-prd](skills/engineering/obvane-prd/SKILL.md)**: Interviews
  you on a vague idea until it becomes a signed-off PRD. Hypotheses with
  confidence, questions with attached guesses, no code before intent.
- **[obvane-build](skills/engineering/obvane-build/SKILL.md)**: Builds
  the PRD with red/green TDD per task and a fixed-budget benchmark, and
  closes with an evidence file per requirement.
- **[obvane-audit](skills/engineering/obvane-audit/SKILL.md)**: Audits a
  codebase until every finding is terminal — fixed, refuted, or held
  with the fact that could flip it. Every number comes from an executed
  log.
- **[obvane-bench](skills/engineering/obvane-bench/SKILL.md)**: Improves
  any metric through a keep/discard loop, one change at a time.
  Discarded experiments are logged with the same rigor as adopted ones.
- **[obvane-retro](skills/engineering/obvane-retro/SKILL.md)**: Turns
  run artefacts into lessons, and lessons into skill edits under TDD.
- **[obvane-launch](skills/engineering/obvane-launch/SKILL.md)**: Takes
  a repo to public-ready: census, zero-limbo launch matrix, cold-start
  evals, gate stack.

## Triage skills

- **[web3-triage](skills/triage/web3-triage/SKILL.md)**: Red-teams web3
  reports and PoCs before submission. Rules distilled from 4,778 real
  competition reports: zero mocks, live testnet, attacker profit.
- **[fast-triage](skills/triage/fast-triage/SKILL.md)**: Triages and
  reproduces vulnerability reports against FAST, an IETF severity draft
  derived from what bug programs actually pay for. Outputs
  valid/invalid plus the correct severity, with the deciding rule cited
  on every verdict.

## Install

**skills.sh** (Claude Code, Cursor, Codex, OpenCode, and most other
agents):

```bash
npx skills add ObvaneGroup/obvane-skills --yes
```

**OpenCode** — one entry in `~/.config/opencode/opencode.json`:

```jsonc
{ "skills": ["~/projects/obvane-skills/skills"] }
```

**Claude Code and other harnesses** — clone, then copy the skill folders
into the harness's personal skills directory:

```bash
git clone https://github.com/ObvaneGroup/obvane-skills
cp -r obvane-skills/skills/*/* ~/.claude/skills/
```

---

MIT © Obvane