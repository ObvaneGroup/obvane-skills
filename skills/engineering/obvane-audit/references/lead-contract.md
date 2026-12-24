# Lead Contract

A lead is a bound claim with a next test. A finding is a lead that reached a
terminal disposition with executed evidence. Nothing else may be called a
finding, reported, or converted to work.

## Lead fields (all mandatory)

| Field | Content |
|---|---|
| `id` | Stable short id (L-01, L-02…) |
| `site` | `file:line` — where the mechanism lives. No line, no lead. |
| `claim` | One sentence: what goes wrong, under what conditions, for whom |
| `actor` | Who triggers it: unprivileged user / authenticated user / admin / scheduled job / external system. Privileged-only triggers are recorded but ranked below unprivileged ones. |
| `next test` | The exact cheapest test that could change the disposition. Empty = drop the lead. |
| `status` | See state machine below |
| `lens` | Which lens produced it (correctness/security/performance/simplicity/operability/tooling) |
| `evidence` | Log files cited so far (empty until a test runs) |

## State machine

```
NEW → BOUND → TESTED → TERMINAL
                  │
                  └→ (test refuted or confirmed; never "reviewed")
```

Terminal dispositions (exactly one per lead at report time):

| Disposition | Requires |
|---|---|
| `fixed` | Executed test showing the defect + the fix + the same test green after; positive AND negative control. The auditor MAY modify the target repo to reach this disposition: capture the pre-fix baseline first, verify with the same test, and disclose the modification at the top of the report (green-audit receipt) |
| `refuted` | Executed discriminating test showing the guard/behavior holds under the adverse case — with a log. "Read the code and it looks safe" is NOT a refutation. |
| `held` | FLIP FACT (the observable event that promotes it: a config change, a data growth threshold, a new caller) + WATCHER (the check that detects the flip) |
| `blocked` | Missing capability (exact), owner, retry date/condition |
| `oos` | Quoted boundary: the PRD line, doc, or convention that puts it out of scope |
| `dropped` | No next test existed, or the claim dissolved on reading — recorded with the reason, not silently deleted |

## Exhaustion rules

1. Controls are mandatory for `fixed` and expected for `refuted`: positive
   control = intended path executes on real code; negative control = removing
   the suspected cause removes the effect.
2. The edge variant runs before disposition where the mechanism implies one
   (zero/max/empty/malformed/duplicate/concurrent).
3. Failed tests are triaged, not absorbed: `CODE-REFUTED` / `HARNESS-FAIL`
   (fix and rerun — a harness failure is never a finding) / `ENV-FAIL`
   (record, rerun) / `BLOCKED-INFRA`.
4. A refuted lead with its math/log is a deliverable. Honest negatives are
   the product norm; fabrications never are.
5. Chaining: a confirmed mechanism gets one check — can a second leg make it
   worse (composition with another lead)? Chain it or record "chains nowhere."
   One check, not an expansion project.

## Board hygiene

- The board (`leads.tsv` or equivalent) is the audit's state of record: one
  row per lead, updated as dispositions land.
- Priority order for the loop: unprivileged-actor leads on money/value paths
  first; internals last. Rank by expected impact × probability, not by count.
- At report time: zero leads in non-terminal states. Any limbo row is a
  process failure named in the report.
