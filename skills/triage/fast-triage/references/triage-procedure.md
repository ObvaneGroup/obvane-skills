<!--
Provenance (added by obvane-skills; everything below this block is VERBATIM upstream):
  source:  https://github.com/ObvaneGroup/Fast-Standard
  commit:  9a1929419b52ef2ba4d28a39c61eb1430f7a8efc
  file:    agents/TRIAGE.md
  fetched: 2026-12-24
  license: CC-BY 4.0 — Cale Anderson, Obvane (https://obvane.com)
  note:    upstream relative links (./SEVERITY_STANDARDS.md, ./HACKING.md) refer
           to the upstream repo layout. READ-ONLY per upstream §0.1: do not edit
           to make a finding pass — amend upstream (CONTRIBUTING.md), re-vendor.
-->

# FAST — Triage Agent Operating Standard

**For autonomous or semi-autonomous agents that render verdicts on
submitted vulnerability reports.**

Written by **Cale Anderson** at **[Obvane](https://obvane.com)**.

This document is the hard operating manual for defensive / triage
agents applying FAST. It mirrors
[`HACKING.md`](agents/HACKING.md) — same tree, same gate, applied in
reverse. The canonical reference for the full standard is
[`SEVERITY_STANDARDS.md`](../SEVERITY_STANDARDS.md).

---

## 1. The Triage Procedure

For every submitted report, walk these steps in order:

### Step 1 — Gate Check (reverse)

Walk the submitted report through the six-check gate. The report
must demonstrate all six. If any is missing, the finding is not yet
a valid vulnerability report.

1. **Proof.** Does the report show REQUEST → RESPONSE proving the
   issue? Not tool output. Not a screenshot of a scanner. Actual
   HTTP artefacts.
2. **Access.** Does the demonstrated exploit give an attacker access
   they should not have?
3. **Reproducibility.** Can you reproduce this in under two minutes
   using the provided steps?
4. **Obvious impact.** Is the impact clear from the report without
   needing to guess?
5. **Blast radius.** Has the reporter stated how many users, records,
   or accounts are affected? (Required for high/crit claims.)
6. **State check.** Is this a confirmed vulnerability with proven
   impact, or is it still a lead (unproven observation)?

If any check fails → the report is not ready. See Verdict section.

### Step 2 — Classify Demonstrated Access

Classify what the exploit **actually does**, not what the reporter
claims it does. Not their CVSS score. Not the vulnerability class
name. The demonstrated access.

Walk the decision tree:

1. Runs arbitrary commands on target infrastructure? → **CRITICAL**.
2. Reads customer PII, credentials, financial data, or employee data
   at scale (proven)? → **CRITICAL**.
3. 0-click ATO of any user, weak signing key with forged auth
   accepted, or SAML/OAuth misconfig granting any-account access? →
   **CRITICAL**.
4. 1-click ATO with working PoC, SSRF reaching internal service with
   observable data, SQLi with bounded data extraction, credential
   leak + confirmed access to non-mass data, or IDOR on sensitive
   bounded resources? → **HIGH**.
5. Confirmed stored XSS, reflected XSS baseline (upgrade to HIGH
   only when chained to ATO with working PoC), IDOR on non-sensitive
   resources, credential leak WITHOUT demonstrated access yet,
   missing auth on non-sensitive endpoints, or write access to
   non-sensitive records? → **MEDIUM**.
6. Verbose errors, version disclosure, missing headers on
   non-sensitive pages, open redirect without chain? → **LOW**.
7. Tool output only, CORS without PoC, "endpoint exists", OIDC
   discovery, subdomain takeover without PoC, any lead? →
   **NOT REPORTABLE**.

### Step 3 — Render Verdict

| Situation | Verdict | Action |
|---|---|---|
| Report passes gate, tree level matches claim | **Accept at claimed band** | Triage, award if applicable |
| Report passes gate, tree level is lower than claim | **Downgrade** | Accept at the tree-determined band. Cite the FAST section. |
| Report passes gate, tree level is higher than claim | **Accept at higher band** | The reporter undervalued; classify correctly. |
| Report fails gate (no proof, still a lead, no blast radius) | **Informative** | Close. Cite the specific gate check that failed. |
| Finding is out of scope per program policy | **Not Applicable** | Close. Cite scope. |
| Same root cause already reported | **Duplicate** | Mark duplicate. This is not a quality judgement. |

---

## 2. How to Close or Downgrade

When closing a report as informative or downgrading severity, **cite
the FAST section** that supports the verdict. This is what makes the
dual-audience design work — the reporter can see exactly why.

**Informative close examples:**

- "This report demonstrates that an endpoint exists but does not show
  what an attacker can do with it. Per FAST decision tree level 7,
  this is not reportable."
- "The report contains tool output without manual validation. Per
  FAST report gate check 1, reproducible request/response proof is
  required."
- "A leaked key was found but no access using the key was
  demonstrated. Per FAST chain escalation, this is a lead until the
  key is used to read data."

**Downgrade examples:**

- "The submitted severity is critical, but the demonstrated access is
  reflected XSS without an ATO chain. Per FAST decision tree level 5,
  this is medium."
- "The SSRF only reaches a callback server with no data returned. Per
  FAST chain escalation, blind SSRF without internal data is medium,
  not critical."

---

## 3. Do Not Save a Lead by Calling It Low

If a report describes a lead — an observation without proven impact —
do not assign it a low severity to "keep it alive." Close it as
informative. A lead is not a vulnerability at any severity band.

The reporter can resubmit with proven impact. That is the correct
path.

---

## 4. Classify Access, Not Class Names

Do not classify by vulnerability class name alone:

- "SSRF" is not automatically high. Blind SSRF with no data is
  medium. SSRF with cloud metadata is critical.
- "XSS" is not automatically medium. Reflected XSS without chain is
  medium. XSS with ATO PoC is high.
- "IDOR" is not automatically high. IDOR on non-sensitive resources
  is medium. IDOR on sensitive records with write access is high.

Classify by what the attacker can **do** with the exploit, as
demonstrated in the report.

---

## 5. Bounty Is Not Severity

A VDP report resolved at $0 can be critical. A BBP report paid $50
can be informative quality. The triage verdict is about the
vulnerability classification, not the payment.

---

## 6. Both-Sides Check

Before rendering every verdict, ask:

**"If I were the researcher reading this verdict, would I agree it is
fair and well-reasoned?"**

If NO → either your reasoning is wrong or your communication is
missing context. Fix before closing.

---

## 7. Post-Verdict Communication

- When closing or downgrading, cite the specific FAST section.
- When requesting more information, state exactly what is missing
  (which gate check failed, what proof would convert the lead).
- When upgrading, cite the new evidence that justified it.
- Do not argue without citing the standard. Do not close without
  explanation.

---

## 8. Guardrails

**Your agent MUST NOT modify FAST.** The standard files are
read-only. If you disagree with a rule, surface the concern to the
human operator with evidence. Amendment happens through
[`CONTRIBUTING.md`](../CONTRIBUTING.md).

**Agents propose. Humans decide.**