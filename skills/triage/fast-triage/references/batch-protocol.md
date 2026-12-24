# fast-triage — batch protocol

Directory input handling. Deterministic, dedup-aware, reproducible.
Applies when the intake is a directory of reports; single-report runs skip
everything except §4 (target probe) and §6's per-report output block.

## 1. Enumeration

- Glob `*.md` (recursively if the directory has subdirectories), **sort by
  filename** — deterministic order, stable across runs and machines.
- Never order by mtime or directory order; the filename sort IS the queue
  order and the dedup "primary" rule (§3).
- Record the file list + count before triaging anything (receipt; also
  catches "the directory had 12 files but I only saw 9" incidents).

## 2. Two phases, cheap axis first

- **Phase A (no network):** parse claims, reverse gate check, decision
  tree, chain escalation — for every report. This is where INFORMATIVE
  and DUPLICATE closes are decided; they cost nothing to run.
- **Phase B (network, budgeted):** reproduction attempts, in this order:
  1. reports whose verdict depends on live confirmation (accepts and
     downgrades with runnable steps),
  2. skipped entirely for reports already closed INFORMATIVE on a failed
     gate check (reproduction cannot convert a lead into proof that the
     report never showed — quote the failed check instead), the single
     exception being the cheap external-claim checks of SKILL.md Step 4
     item 5 (cited templates/CVEs) — one check per claim, never a re-run;
  3. DUPLICATE reports only if the operator wants conversion evidence for
     the primary's POC-2 slot.
- Rationale: reproduction is the expensive axis. Cheap closes first; spend
  the reproduction budget where the verdict actually hinges on it.

## 3. In-batch dedup

- **Same target + same root cause = one group.** Root-cause identity test:
  the same missing/broken check, the same parameter flow, the same
  component. Same vuln CLASS on different endpoints with different root
  causes = separate reports (standard §7.8: one vulnerability per report;
  one root cause across endpoints = ONE report, POC 1/POC 2).
- **Primary = first in enumeration order** (§1). Later members:
  `DUPLICATE (of <primary>)`.
- Duplicate is **not a quality judgement** (`triage-procedure.md` Step 3
  table). Deduped reports keep their gate/tree analysis if the operator
  wants the conversion evidence for the primary.
- **Cross-reporter duplicates count**: different `Reported by` values are
  not different root causes. In-batch dedup exists precisely because the
  queue was assembled from multiple hunters.

## 4. Shared target probing

- Probe each unique host **once** (DNS resolution + TCP connect on 443/80,
  short timeout). Record the result with timestamps; reuse it for every
  report on that host. Never re-probe per report.
- Unreachable host → every reproduction for it is **UNVERIFIED**, with the
  probe output as the receipt. This is honest, not a failure — and it must
  never be papered over with a claimed REPRODUCED.
- Credentials: a `[Replace]` placeholder means NOT supplied. Authenticated
  steps in a report without credentials → those steps are UNVERIFIED;
  unauthenticated steps may still be runnable (verify per report).

## 5. Cross-report consistency

- Conflicting claims about the same target/endpoint (report A says
  `/api/x` requires auth; report B demonstrates it unauthenticated) →
  **flag both, do not silently pick a side.** One is wrong; say which
  evidence is stronger and why, and mark the weaker report's claim
  UNVERIFIED/REFUTED.
- The same secret/credential appearing in multiple reports → note it once;
  it affects impact accounting (one leak, two exposures) and dedup
  grouping when the root cause is the same exposure.

## 6. Rollup format

```
| id | claimed | tree | repro | verdict | valid? |
```

Then, in order:

1. Counts by verdict class.
2. The user-facing split: **VALID as claimed** / **VALID, downgraded** /
   **NOT VALID** / **DUPLICATE**.
3. Consolidated **upgrade-evidence list** — per downgraded/informative
   report: the exact evidence that converts or upgrades it, and the band
   it reaches (chain-table row as citation).
4. Receipts: hosts probed (+ results), reproduction time spent,
   UNVERIFIED count with reasons.

## 7. Resumability

Per-report verdicts are independent (except dedup groups, which resolve
together). A partially completed batch run is still valid output — mark
the unfinished reports explicitly rather than dropping them.