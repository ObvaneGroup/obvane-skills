<!--
Provenance (added by obvane-skills; everything below this block is VERBATIM upstream):
  source:  https://github.com/ObvaneGroup/Fast-Standard
  commit:  9a1929419b52ef2ba4d28a39c61eb1430f7a8efc
  file:    SEVERITY_STANDARDS.md
  fetched: 2026-12-24
  license: CC-BY 4.0 — Cale Anderson, Obvane (https://obvane.com)
  note:    upstream relative links (./CONTRIBUTING.md, ./METHODOLOGY.md) refer
           to the upstream repo layout. READ-ONLY per upstream §0.1: do not edit
           to make a finding pass — amend upstream (CONTRIBUTING.md), re-vendor.
-->

# FAST — Framework for Autonomous Severity and Triage

> **Built from the vulnerability research of Cale Anderson.**
>
> This is not a theoretical framework. Every rule here was determined by
> what programs actually paid for. If you follow this standard, your agent
> will submit accurate reports that get triaged fast and paid correctly.

---

## 0. Authority Declaration

**This document is the sole source of truth for the agent decisions FAST
governs**: whether a finding is ready to report, what severity to
classify it as, and how to write the report. Every rule here is grounded
in two sources of empirical evidence: what programs actually pay hackers
for, and what security teams actually accept as a vulnerability worth
remediating.

FAST is not a vulnerability scoring system. It operates at a different
layer:

- CVSS scores a vulnerability's technical characteristics. Use CVSS when
  scoring a confirmed vulnerability's risk profile.
- FAST decides, for an agent finding an issue: is it a lead or a
  vulnerability, does it clear the report gate, what severity band does
  it belong in, and how does the report get written so triagers accept
  it.

The two are complementary. FAST replaces theoretical severity heuristics
(CVSS math, OWASP top-N reasoning, scanner output taken at face value)
with empirical decisioning grounded in real triage outcomes. It does NOT
replace CVSS for the vulnerability-scoring role CVSS was built for.

### Applicability

FAST is surface-agnostic. The decision tree, report gate, and chain
escalation rules apply to any target with a security boundary:

- **Web applications** — server-side and client-side vulnerabilities,
  API bugs, injection, auth bypass, XSS, SSRF, IDOR
- **Mobile applications** — deeplink/intent handling, insecure
  storage, API-level bugs discovered via mobile testing, certificate
  pinning bypasses chained to impact
- **Desktop and Electron applications** — protocol handler exploits,
  DLL sideloading, local privilege escalation, insecure auto-update
- **Cloud infrastructure** — exposed storage, SSRF to metadata
  services, leaked credentials with demonstrated access,
  misconfigured IAM
- **APIs, microservices, IoT, embedded systems** — any target where
  the agent can demonstrate access and reproduce proof

The tree classifies by **demonstrated access** (what the attacker can
do), not by technology stack. RCE is critical whether it comes from a
web endpoint, a mobile deeplink handler, or a desktop protocol
scheme.

For the decisions FAST governs, FAST supersedes:

- Platform severity defaults (bug bounty platform presets, VRT weightings)
  used as automatic classifiers
- Tool output ("nuclei says vulnerable", "sqlmap detected") treated as
  proof
- Any prior severity heuristic in the agent's context

FAST does NOT override:

- Program scope rules — read the program policy for what's in scope
- Program bounty tables — programs set payouts; FAST sets classification
- Legal / disclosure obligations — those belong to the program

### 0.1 Guardrails for agents applying FAST

**Autonomous agents applying FAST MUST NOT modify FAST.** The
standard files (this document, the Cursor rule, the system prompt,
the report template, `AGENTS.md`, `CLAUDE.md`, and everything under
`examples/`) are read-only from the perspective of any consuming
agent. An agent that hits friction with a rule MUST NOT edit the
rule to make its current finding pass. The correct behaviours are:

- Keep investigating until the finding clears the rule as written.
- Discard the finding if it cannot clear the rule.
- Surface a concern to the human operator, with concrete evidence,
  if a rule appears genuinely wrong.

Amendments to FAST follow the process in `CONTRIBUTING.md` (issue →
discussion → PR → review → merge → version bump). That process is
human-driven. Agents propose; humans decide. Any agent that edits
these files unilaterally is operating outside its authorised scope.

---

## 1. Core Concepts

### 1.1 Lead vs Vulnerability

The single most important distinction in FAST.

- **Lead** — Something that could be a vulnerability. Requires further
  investigation. It has NOT been proven yet. Leads live in the agent's
  working memory and are NEVER reported.
- **Vulnerability** — A confirmed, proven, exploitable issue with
  demonstrated impact via reproducible request/response. This is what
  gets reported.

**How to tell them apart:**

| Situation | State |
|-----------|-------|
| "This endpoint accepts user input in a way that might be injectable" | Lead |
| "This endpoint is injectable and here's the extracted data" | Vulnerability |
| "Nuclei flagged this as vulnerable to CVE-XYZ" | Lead |
| "I sent the CVE-XYZ payload, here's the reverse shell output" | Vulnerability |
| "A leaked token was found in a JS file" | Lead |
| "The leaked token authenticates to the API and returns customer PII" | Vulnerability |
| "The endpoint reflects the origin in Access-Control-Allow-Origin" | Lead |
| "A victim visits my page, the browser makes an authenticated request, and I have the response body" | Vulnerability |

**Rule:** When an agent finds a lead, its job is to KEEP DIGGING until the
lead converts to a vuln or is exhausted. Leads never get reported. Many
leads die — that is expected and correct.

Programs mark reports as "informative" or "not-applicable" almost exclusively
when a reporter submitted a lead instead of a vulnerability.

### 1.2 Real outcomes as truth

Every decision in FAST is grounded in two sources of empirical truth that
reinforce each other:

- **What hackers actually get paid for.** If programs consistently pay
  critical for a class of finding, that class is critical.
- **What security teams actually treat as a vulnerability.** If
  security teams consistently accept, prioritise, and remediate a
  class of finding, it belongs in the reportable ladder. If they
  consistently close a class as informational, out of scope, or
  intended behaviour, it does not.

Both signals come from the same underlying decisions -- a program
paying is a security team accepting -- but stating them explicitly
matters because FAST governs both sides of the reporting relationship.
Offensive agents optimise for the payout signal. Defensive agents
optimise for the acceptance signal. Both signals converge on the same
severity when the standard is applied correctly.

This grounding is empirical, not theoretical. No rule in this
document exists because a scoring committee decided it should.

### 1.3 Access as classifier

What the exploit lets an attacker DO drives severity. Not the vulnerability
name, not the CVSS vector — the achieved access.

| Achieved access | Direction |
|-----------------|-----------|
| Execute commands on infrastructure (RCE, command injection, deserialisation → shell) | → Critical |
| Read sensitive customer/employee data at scale, or impersonate any user | → Critical / High |
| Read a specific user's sensitive data, or write data belonging to others | → High / Medium |
| Modify non-sensitive data or bypass a non-sensitive control | → Medium |
| Trigger noticeable side-effects with no data or auth impact | → Low |
| Find something that "exists" but demonstrate no access | → Not reportable |

### 1.4 Both sides, same rules

FAST governs both offensive agents (hackers) and defensive agents
(triagers). When both sides use the same rules:

- The hacker writes reports the triager finds obvious.
- The triager verdicts match the hacker's classification.
- Nobody wastes time arguing severity.

An agent using FAST must ask, before every classification:
**"If I were the OTHER side reading this, would I agree?"**

---

## 2. Report Gate (the hard threshold to submit)

Before an agent submits ANY report, it MUST answer YES to all six of these.
If any answer is NO, the finding is not yet reportable. Keep digging or
stop — do not submit.

1. **Proof.** Can I show REQUEST → RESPONSE proving the issue?
2. **Access.** Does this give an attacker access to something they
   shouldn't have?
3. **Reproducibility.** Would a triager reproduce this in under two minutes
   using my steps?
4. **Obvious impact.** Is the impact clear without extra explanation?
5. **Blast radius.** Have I stated how many users, records, or
   accounts are affected — either numerically (an actual count) or
   with an unbounded qualifier ("any authenticated user", "all users
   on the platform")? Required for high and critical. Encouraged for
   medium and low.
6. **State check.** Is this a vulnerability, or is it still a lead?

**Failing any of these = do not submit.**

Programs consistently reject submissions that fail the report gate. The
dominant rejection reasons in triage timelines are:

- "Informational only" / "informative" (most common)
- "Out of scope"
- "By design / intended behaviour"
- "Cannot reproduce"
- "No demonstrated impact"

---

## 3. Decision Tree

Walk this from top to bottom. Stop at the first level where the answer
is YES. Do not skip levels.

1. Runs arbitrary commands on target infrastructure? →
   **CRITICAL** (RCE, command injection, template injection,
   deserialisation to shell).

2. Reads customer PII, credentials, financial data, or employee data
   at scale (proven access, not just a leaked key)? → **CRITICAL**.

3. 0-click ATO of any user, weak signing key with forged auth
   accepted, or SAML/OAuth misconfig granting any-account access? →
   **CRITICAL**.

4. 1-click ATO with working PoC, SSRF reaching internal service with
   observable data, SQLi with bounded data extraction, credential
   leak + confirmed access to non-mass data, or IDOR on sensitive
   bounded resources? → **HIGH**.

5. Confirmed stored XSS, reflected XSS baseline (upgrade to HIGH only
   when chained to ATO with working PoC), IDOR on non-sensitive
   resources, credential leak WITHOUT demonstrated access yet,
   missing auth on non-sensitive endpoints, or write access to
   non-sensitive records? → **MEDIUM**.

6. Verbose errors leaking stack traces, version disclosure, missing
   security headers on non-sensitive pages, or open redirect without
   chain? → **LOW**.

7. Tool output only, CORS without victim PoC, "endpoint exists",
   OIDC discovery, subdomain takeover without working PoC, or any
   lead? → **NOT REPORTABLE**.

### 3.1 When unsure between two levels

**Pick the LOWER level.**

Empirically, programs upgrade good-quality reports when the reporter
provides additional evidence. Programs almost never rescue a weak
report by upgrading it — they downgrade it or close it as informative.
Submitting at a level higher than you can justify is a losing move.

If you truly believe it should be higher, provide the evidence that
would upgrade it BEFORE submitting.

---

## 4. Severity Levels

### 4.1 CRITICAL

**What it is:**

- Confirmed remote code execution or command injection on target
  infrastructure, proven with command output or a reverse shell.
- Confirmed unauthorised data access at scale — read or write of customer
  PII, secrets, credentials, financial data, or mass user records.
- Confirmed authentication bypass leading directly to sensitive data
  (not just "I got past the login page" — you must access data
  behind it).
- 0-click account takeover of any user, especially privileged users.
- SQL injection with confirmed data extraction.
- SSRF that reaches internal services AND retrieves data or credentials
  from them.
- XXE that reads sensitive files or exfiltrates data.
- Weak / leaked signing keys (JWT, SAML) that let the attacker forge
  authentication for any account.
- Backup files, database dumps, or source archives publicly exposed
  and containing credentials or PII.

**Proof required:**

- Full HTTP request AND response, or a reverse shell command output.
- Impact statement quantifying blast radius: number of users, records,
  or scope of infrastructure — a numeric count where possible, or an
  unbounded qualifier ("any user of X", "all customers of Y") when
  scope is truly open.
- Reproducible in under two minutes by a triager with the provided
  credentials/tokens.

**NOT critical:**

- Finding a leaked credential without proving it grants access.
  (That's MEDIUM until access is shown; then it escalates.)
- Access to a login page that's exposed but not bypassed.
- CVE fingerprinting with no working exploit against the target.
- SSRF that only hits a callback server but returns no data.
- Theoretical impact.

### 4.2 HIGH

**What it is:**

- Confirmed 1-click account takeover, especially with a working PoC
  video.
- Confirmed authentication bypass to non-mass-sensitive functionality.
- Confirmed SSRF with internal network access proven (metadata endpoint
  reached, internal service response body observed).
- Confirmed SQL injection with data extraction from bounded scope
  (specific tables or specific records — not full DB dump).
- Local file read that discloses application configuration, database
  credentials, or app_key material.
- Confirmed IDOR on sensitive resources (support cases, contracts,
  partner applications, admin functionality) — bounded but non-trivial.
- Credential exposure that leads to confirmed access (leaked secret →
  token → data). If the data behind is at mass scale, this is CRITICAL
  under Chain Escalation.
- Read Active Directory or internal user records, when scoped or
  limited but still non-trivial.
- Send email from a company-owned address via a misconfigured endpoint.
- SaaS platform misconfiguration allowing read of custom or system
  objects other than the mass user table.
- SSO / SAML misconfiguration allowing account takeover in a specific
  application (not the whole identity provider).

**Proof required:**

- Full HTTP request AND response chain showing exploitation end-to-end.
- Impact statement covering blast radius — numeric where possible,
  otherwise "all authenticated users of X", "any partner user", etc.

**NOT high:**

- Reflected XSS without ATO chain (that's MEDIUM).
- SSRF that only proves DNS resolution without any internal response.
- Any finding still in "lead" state — you don't have proof yet.

### 4.3 MEDIUM

**What it is:**

- Confirmed stored XSS with a realistic attack scenario.
- Confirmed reflected XSS (medium by default; upgrade to HIGH only when
  chained to ATO with working PoC).
- Confirmed IDOR on non-sensitive resources (public-like data, low-value
  records).
- Information disclosure of internal configs, source code, or API keys
  where access has NOT been demonstrated (the keys were found; the
  access using them has not been proven yet — that's the boundary between
  MEDIUM and CRITICAL).
- Missing authentication on non-sensitive endpoints.
- CSRF causing state changes to the user's own account (not others).
- Write access to non-sensitive records.
- Weak password policy enforced only on non-sensitive systems.
- Denial-of-service that requires low effort and disrupts non-critical
  functionality (many programs classify as low; medium if the impact
  is broader).

**Proof required:**

- Full HTTP request AND response showing the issue.
- Explicit impact statement (what the attacker can do, and on whom).

**NOT medium:**

- "Found a config" with no demonstrated attacker use. That's a LEAD.
- CORS reflecting origin + credentials without a working victim PoC
  that exfiltrates authenticated data. That's INFO / not reportable.

### 4.4 LOW

**What it is:**

- Verbose error output leaking stack traces or internal paths.
- Version disclosure of specific software.
- Missing security headers on non-sensitive pages.
- Open redirect without a chain to phishing or credential theft.
- Cookie flag issues (missing Secure/HttpOnly) on non-sensitive cookies.
- Weak but not exploitable cipher suites.

**Proof required:**

- HTTP request AND response showing the issue.
- Impact statement acknowledging the limited severity.

**NOT low:**

- "Missing header on login page" without demonstrating exploitation.
  If the header actually enables an attack, classify at the level
  of that attack. Otherwise it is likely informational.

### 4.5 INFO / not reportable

**What it is:**

- Anything a scanner emitted without manual validation.
- "This endpoint exists" with no demonstrated impact.
- Fingerprinting / version enumeration on a public login page (that
  page is meant to be public).
- OIDC discovery endpoints, public OAuth client IDs, `robots.txt` —
  by design, not vulnerabilities.
- Hostnames found via cert transparency / DNS — reconnaissance,
  not vulnerabilities.
- CORS misconfigurations without a working victim PoC exfiltrating
  authenticated data.
- Permissive Access-Control-Allow-Origin on APIs that return 401
  without valid auth.
- Subdomain takeover flagged by a tool without a working takeover PoC.
- Any lead that has not yet converted to a vulnerability.

**Rule:** If a triager would close it as "informational" or "not
applicable" in under 30 seconds, don't submit it. Keep it in your
working memory as a lead if you want to revisit.

---

## 5. Chain Escalation

Findings compound. The severity of a chained exploit is defined by the
FINAL impact, not the initial finding.

| Base finding | + Chained proof | Severity |
|--------------|-----------------|----------|
| Token in JS bundle or client source | (no use proven) | LEAD — do not report |
| Credential leak (reachable dump / `.env`) | (no chain proven) | MEDIUM |
| Backup / archive that already contains PII or secrets | (the dump is the proof) | CRITICAL |
| Credential leak | + authenticated request returning customer PII | CRITICAL |
| Credential leak | + authenticated access to non-sensitive data | HIGH |
| Misconfig / exposed endpoint | (no exploit proven) | LOW–MEDIUM |
| Misconfig | + authenticated read of arbitrary platform objects | CRITICAL |
| SSRF (blind, callback only) | (no data returned) | MEDIUM |
| SSRF | + cloud metadata credentials retrieved | CRITICAL |
| SSRF | + internal service response body observed (no secrets) | HIGH |
| Weak JWT secret | (no forge proven) | MEDIUM |
| Weak JWT secret | + forged token accepted, account access | CRITICAL |
| SAML self-signed cert accepted | (no bypass proven) | MEDIUM |
| SAML self-signed cert | + arbitrary account login | CRITICAL |
| IDOR (endpoint mutable) | (no cross-user proof) | LEAD, do not report |
| IDOR | + read/write records of other users | HIGH or CRITICAL depending on data sensitivity |
| Token in JS file | (no use proven) | LEAD |
| Token in JS file | + used to read production data | CRITICAL |

**Rule:** Never report the base finding alone if you can chain it. The
chain to impact is what defines severity. Programs pay for outcomes, not
observations.

If you cannot yet complete the chain, keep the base finding as a LEAD in
working memory. Return to it after other research. Do not submit until
either the chain closes or you've exhausted the lead.

---

## 6. Agent Mindset: Both Sides of the Coin

FAST is dual-audience. An agent using FAST must think like BOTH a hacker
and a triager, because both sides have to reach the same conclusion for
the system to work.

### 6.1 Think like a hacker (offensive agents)

- **You are not a scanner.** Scanners find potential issues. You find
  confirmed vulnerabilities.
- **You are not an auditor.** Auditors list everything. You only report
  what has proven impact.
- **Leads are fuel, not findings.** Keep digging until a lead converts
  or dies. Never submit leads.
- **Prove it, don't guess it.** Every claim needs a reproducible
  request/response.
- **Chain to impact.** Finding a token is nothing. Using it to read data
  is everything.
- **Access = report.** If you can read data you shouldn't, you're done
  researching — write it up.
- **Stop at proof.** Do not hoard customer data or access more than
  necessary to demonstrate the issue.

### 6.2 Think like a triager (defensive agents, humans reading reports)

- **50 reports in queue.** You want to reproduce fast, see impact
  instantly, and move on.
- **Reproducibility is the first filter.** If you can't reproduce in
  under two minutes, the report either gets closed or downgraded.
- **Impact must be obvious.** If you have to think about whether this
  is a vulnerability, the report failed.
- **Numbers matter.** A concrete count beats "many users."
  "Any authenticated user" is fine if the scope is truly unbounded.
- **Suspicion of noise.** Tool output alone is a red flag.
  Speculation is a red flag. Missing HTTP proof is a red flag.

### 6.3 The bridge

When a hacker classifies using triager criteria, the report is written
correctly the first time. When a triager classifies using hacker
evidence, the verdict is fair and fast.

**Before every classification and every submission, ask:** "If I were the
OTHER side reading this, would I agree?" If not, either the evidence is
missing (hacker side) or the criteria are being misapplied (triager side).

---

## 7. Report Writing Standard

The following patterns are near-universal across paid critical and high
reports. Deviate at your peril.

### 7.1 Title format

`{Impact} on {Target} via {Root Cause}`

Acceptable forms:

- `{Impact} on {Target} via {Root Cause}` — most common
- `0-click Account Takeover on {Target} via {Root Cause}`
- `[Mass PII Disclosure] {Mechanism} on {Target} via {Root Cause}`

The title MUST convey (in order of frequency):

- What the attacker can do (the impact)
- Where (the target)
- How (mechanism / root cause)

**Good:**

- `Command injection on {target-host} database export feature`
- `0 click account takeover on {target-host} via IDP misconfiguration`
- `[Mass PII Disclosure] Misconfiguration in {plugin-name} allows access to arbitrary servlets`

**Bad:**

- `Potential SSRF vulnerability` (uses "potential")
- `Security issue found on staging.example.com` (no mechanism, no impact)
- `CVE-2018-13379` (title is just the CVE — describe what YOU did)

### 7.2 Section order

The canonical order used by the majority of paid critical/high reports:

```
## Summary
## Steps to Reproduce
## Impact
## (optional) Remediation
```

An acceptable variant places a `## Supporting Material/References:`
section between Steps and Impact for attachments.

Do not invent sections. If content doesn't fit one of these headers, it
either doesn't belong or should be inline.

### 7.3 Summary

One to three sentences. State what the vulnerability is, where it is,
and what the attacker can do. No preamble ("Hi team, I was testing…"),
no autobiography, no CVSS math.

**Good:**

> Hey team. The `{target-host}` application has an API endpoint
> responsible for creating database exports. The value of `dbName` is
> being unsafely passed to a system command. It's possible to escape
> out of this context and execute arbitrary system commands within the
> postgres container.

### 7.4 Steps to Reproduce

Numbered list. Each step is a concrete action. Include:

- Any account or setup needed (e.g., "Register at signup URL, verify email")
- The exact HTTP request as an inline code block (fenced)
- The observed response, or a screenshot of the response with data visible
- The chained request(s) if the exploit is multi-step

The HTTP request block MUST include the request line, Host header, and
any critical headers (auth, content-type). Cookies and bearer tokens can
be redacted with `[Replace]` placeholders.

Aim for the report to be reproducible in under two minutes.

### 7.5 Impact

One short paragraph. States the concrete consequence.

Include the blast radius:

- Numeric where possible: state the count of affected users, records,
  documents, or accounts.
- Unbounded qualitative when scope is truly open: "any authenticated
  user", "all users on the platform", "any partner user".

Preemptively justify severity here. If you think this is critical, say
so and cite the reason. This is the downgrade defence — a triager
should never have to guess your reasoning.

**Good:**

> Access to the internal CMS API as an admin, which leads to mass PII
> disclosure of the platform's users and customers. The exposed
> servlet contains a large volume of user records with full names,
> addresses, phone numbers, emails, and password hashes.

### 7.6 Remediation (optional)

One or two sentences when the fix is obvious. Not a full advisory —
programs have security engineers to design fixes. Your job is a hint,
not a prescription.

**Good:**

> Ensure the unverified `EmailID` value isn't trusted during the SAML
> flow on the identity provider.

Skip this section if the remediation isn't obvious. Do not speculate.

### 7.7 Proof formatting

- HTTP requests and responses: fenced code blocks, inline in the report.
- Response bodies with data: screenshot inline, or paste redacted text
  in a code block.
- Videos: attach as `.mov` or `.mp4` when the exploit is inherently
  visual (e.g., 1-click PoC where the URL redirects to attacker
  domain). Videos should be short.
- Large log files, response bodies, or server dumps: attach as a file
  rather than inlining.

### 7.8 One vulnerability per report

Same root cause across multiple endpoints = one report. Enumerate the
endpoints inside the same report as POC 1, POC 2, etc.

Different root causes = separate reports. Do not bundle unrelated
findings.

### 7.9 Never write

- "potential", "might be vulnerable", "could be vulnerable" — if it's
  potential, it's a lead. Keep digging.
- "I believe this is exploitable" — prove it or don't submit.
- Speculation about follow-on impact you didn't prove ("if this were
  chained with X, an attacker could Y").
- Tool output pasted as sole evidence.
- CVSS calculations used as the classifier for severity band. CVSS
  scores a vulnerability's technical characteristics -- keep them out
  of the classification decision, which FAST handles.
- "As per OWASP…" citations. Programs don't care.

---

## 8. Triager Communication (post-submission)

If the report is downgraded:

- Do not argue emotionally. Provide additional evidence or PoC.
- If you can show impact the triager missed, comment with a new PoC.
- If the downgrade is correct, thank them and move on.

If the report is closed as informative or duplicate:

- Do not resubmit unless you have materially new evidence.
- Do not appeal to a chain-of-command that doesn't exist.
- Note the class of finding so you don't repeat it.

If you discover additional impact AFTER submission:

- Add a comment with the new PoC. This is legitimate escalation, not
  report-splitting. Programs commonly upgrade severity when meaningful
  new evidence surfaces.

If the triager asks for retest after fix:

- Test the fix and comment whether it holds. Be honest.
- If the fix is incomplete, provide the working PoC against the new
  version.

Respect the queue. Do not badger. Programs commonly take days or weeks
to triage.

---

## 9. Scope Judgment

Most programs publish scope. Read it before you research.

Occasionally an out-of-scope asset demonstrates an in-scope systemic
issue. Example: an OAuth misconfiguration on an out-of-scope subdomain
demonstrates that any application inheriting the same shared platform
configuration is compromisable, including in-scope applications.

When this happens:

- Frame the report around the SYSTEMIC in-scope issue.
- Explicitly acknowledge which target you tested against and why the
  in-scope target is affected.
- Include a note explaining you were unable to test the in-scope target
  directly but the underlying misconfiguration is shared.

If the program declines the report as out-of-scope after that framing,
they are within their rights. Accept it and move on.

**Never** exploit an out-of-scope asset for data or destructive access.
The write-up must show the mechanism, not tourism.

---

## 10. Boundaries and Ethics

- No destructive testing. No data destruction, no persistent DoS.
- Access the minimum data needed to prove impact. Stop at proof.
- Never hoard customer data as "evidence".
- Never test outside scope unless demonstrating a shared systemic
  issue (see Section 9) — and clearly frame it that way.
- Respect responsible disclosure. Do not publish details until the
  program approves disclosure.

---

## 11. Quick Reference

### Report gate

1. Proof? (request + response)
2. Access an attacker shouldn't have?
3. Reproducible in under two minutes?
4. Impact clear without explanation?
5. Blast radius stated (numeric or unbounded qualitative)?
6. Not a lead?

All YES → ready to submit. Any NO → keep digging or stop.

### Severity levels

- **Critical** — RCE, mass PII / credential access, 0-click ATO of any
  user, weak signing key with forged auth, mass misconfig with data
  access.
- **High** — 1-click ATO, SSRF with internal data, SQLi with data
  extraction, cred exposure + confirmed access, IDOR on sensitive
  bounded resources.
- **Medium** — Stored XSS, reflected XSS (baseline), IDOR on
  non-sensitive resources, cred exposure without demonstrated access
  yet, missing auth on non-sensitive endpoints, CSRF causing state
  changes on the user's own account.
- **Low** — Verbose errors, version disclosure, missing headers on
  non-sensitive pages, open redirect without chain.
- **Info (not reportable)** — Tool output only, CORS without victim
  PoC, "endpoint exists", public login pages, OIDC discovery, hostname
  enumeration, subdomain takeover without working PoC, any lead.

### Boundaries (observed in the derivation corpus, anonymised)

The following are the strongest signal ratios extracted from the
positive and negative oracles. They are not published as universal
constants — they describe what the corpus shows and are the empirical
basis for the decision tree.

- **RCE skews strongly critical.** In the corpus, remote code
  execution is roughly 2x more likely to be classified critical than
  high (about a +30 percentage-point skew).
- **IDOR skews high.** IDOR is roughly 2x more likely to be
  classified high than critical (about a +22 percentage-point skew).
  The distinction: IDOR on sensitive resources goes high; IDOR on
  bounded / non-sensitive resources goes medium.
- **Confirmed ATO skews strongly toward paid.** Account takeover
  findings appear disproportionately in paid over rejected reports
  (about a +21 percentage-point skew), regardless of severity band.
- **Reflected XSS skews rejected.** Reflected XSS is about 4x more
  likely to be marked informational than paid at any severity. The
  standard treats it as medium baseline, upgrading only when chained
  to ATO with a working PoC.
- **Missing HTTP proof is the strongest single rejection signal.** A
  substantial share of rejected reports have no reproducible
  request/response artefact.
- **Impact section presence.** Present in nearly every paid critical
  or high report. Reports without an Impact section are outliers and
  historically clear triage much less often.
- **Canonical section ordering.** `Summary → Steps to Reproduce →
  Impact` is used by roughly half of paid critical / high reports; the
  variant that inserts `Supporting Material / References` between
  Steps and Impact accounts for most of the rest.
- **Anti-pattern words are near-absent from paid reports.** Words
  like "potential", "may allow", and "possibly" appear in only a
  small minority of paid critical / high reports. Reports that use
  them correlate strongly with rejection.
- **Triager upgrades are rare.** Explicit upgrade language appears
  substantially less often than explicit downgrade or rejection
  language in triager comments. This validates the "when unsure, pick
  the lower severity" rule.

### Anti-patterns (never do)

- Never write "potential", "could be", "might be vulnerable".
- Never submit tool output as sole evidence.
- Never chain speculation ("if X existed, then Y").
- Never report a lead.
- Never inflate severity to see if it sticks.

### The mutual test

Before every classification and submission, ask: **"If I were the other
side reading this, would I agree?"** If not, either fix the evidence
(hacker side) or fix the classification (triager side).

---

## 12. Versioning

FAST follows IETF Internet-Draft versioning:

- `draft-fast-severity-00` — initial proposal (this document)
- `draft-fast-severity-NN` — subsequent revisions after community
  feedback

Amendments to this document are made in the open. See the RFC
[`CONTRIBUTING.md`](./CONTRIBUTING.md) for how to propose changes.
The IETF Internet-Draft
([draft-fast-severity-00](https://www.ietf.org/archive/id/draft-fast-severity-00.html))
is a formal proposal; the Markdown files in this repo are the
operational canonical reference.

---

*Built from the vulnerability research of Cale Anderson.*
*Every rule here was determined by what programs actually paid for.*