# Immunefi triage rubric and Studio Review mapping

## Gates

### A. Scope and eligibility
- [ ] Program is live/open (not paused, endDate not passed); audit competition still open.
- [ ] Asset is in scope on the claimed chain/deployment, deployed and verified; matches cited code/commit/proxy implementation; no test/mock files unless explicitly in scope.
- [ ] Impact matches an exact row in the program's Impacts in Scope; severity equals the row for the strongest selected impact.
- [ ] Primacy understood: `primacy_of_impact` (impact-based) vs `primacy_of_rules` (strict program terms).
- [ ] Checked OOS rules, known issues, prior audits, reviewed `check_scope` rules (empty `rules` means no reviewed rule, not in scope).
- [ ] No prohibited behavior: mainnet/public-testnet testing, misrepresented asset/severity/impact, placeholder/spam/AI scanner report without asset-specific impact, duplicate submission, non-English, public disclosure before fixed+paid, direct project contact, DoS without permission.

### B. Report quality
- [ ] Title = vulnerability classification + impact, accurate.
- [ ] Fields populated separately: title, severity, impact, asset, report type, description, PoC; no everything-in-description.
- [ ] Description covers Brief/Intro, Vulnerability Details (files/functions/lines, snippets, root cause, call path, preconditions/privilege), Impact Details (who loses what/how much, link to selected impact), References, recommendation if expected.
- [ ] Exact impact row quoted and every claim/precondition/limit is backed by code/state/PoC output; no placeholders or overclaiming.
- [ ] No "critical" for medium griefing; limitations/non-claims stated; numbers match pasted output.

### C. PoC guidelines
- [ ] Runnable code (Foundry/Hardhat/exploit script) not steps/pseudocode; compiles on clean checkout.
- [ ] **Testnet Interaction Map** built and cited (chain/RPC, addresses, tokens/mints/faucets, actors/keys, prover/sequencer/relayer/keeper/oracle, APIs, parity, acceptance timing, side-effect policy) — operator rule "live testnet or gtfo".
- [ ] **Execution hierarchy respected:** live testnet (Tier 1, mandatory when project has one; max offense OK; real txs + read back accepted state) > HEAD fork of production (Tier 2, only when no testnet or program requires mainnet params) > project test suite (Tier 3, faithful). No live mainnet transactions; pin block only for cooldowns/thresholds.
- [ ] **Native exploitation shape** (`native-poc-patterns.md`): Foundry default; fork live network **inside the test** (`vm.createSelectFork(rpc, block)`, not CLI `--fork-url`); real deployed addresses as `internal constant`; **ATTACK/CONTROL delta** profit proof (`vm.snapshotState`/`vm.revertToState` → `assertGt(attackerDelta, 0)` + `assertLt(controlDelta, 0)`) in native units; exact numbers logged; repeatability/drain shown.
- [ ] **One-liner profit command:** reproduction collapses to a single simple command that prints attacker profit — `forge test --match-test test_exploit -vv` / `--match-path` / `forge test -vv` (Hardhat: `npx hardhat test test/X.poc.js`; `cast`/`anvil` only for live-deployment-only conditions). No multi-step ritual.
- [ ] **Zero mocks (absolute):** no mock contracts, `vm.mockCall`/`vm.mockContract`, stub harnesses, fabricated structs through a gate, test-local impersonation identities, fresh test-local deployments replacing the live system, invented tokens/config/assets, or draining test's own funds. Every dependency real and deployed (testnet/fork); if something cannot run live, PoC is HOLD, not mocked.
- [ ] Real entry point and actor; calling identity is the actual claimed actor (module `msg.sender` = the entitled subaccount/EOA, not the test contract); `vm.prank` only on identities read live from testnet/fork with acquisition path stated.
- [ ] Cheatcode inventory completed: every `vm.*` justified; live proxy/gate state read/called (revision slot, indices, config) where claimed; cited functions/guards exist with exact semantics.
- [ ] **Attacker net profit (absolute):** measured net gain after gas/flash-loan/slippage/fees on real balances/state, or quantified non-profit harm for freeze/DoS/griefing rows; max offense (full drain/repeatability/insolvency) on live testnet encouraged; no profit assertion = FAIL; not event/revert/hash-only.
- [ ] **Accepted-state consequence:** off-chain API/sequencer error fields, logs, hashes, and reverts are supporting only; show on-chain state/event/balance/transaction consequence (e.g. `submitBatch` tx / never-paid withdrawal / unconsumable accumulator / insolvency).
- [ ] **Time-qualified impact proof:** for `>=24h`/`>=7d`/`>=14d`/`permanent` impacts, show continuous elapsed >= threshold or code-proof no retry/recovery bound; account for owner/operator recovery and program exclusions (e.g. one-retry success out).
- [ ] **Production-parameter reachability & units:** numeric threshold reachable on live listed mainnet asset/config; raw vs whole vs scaled units verified; live-testnet-only mints/supply/config fine for execution, but programs requiring mainnet parameters need an explicit reachability proof or HOLD; dimensional-analysis table included.
- [ ] **Documented-acceptance engagement:** exact NatSpec/README/known-issue/prior-audit text checked; if marked Accepted/expected/known/design, report quotes and rebuts or reframes.
- [ ] **Shared-environment hygiene:** intentional live-testnet side effects documented; no accidental flooding/spam/overload the program excludes; tx hashes/blocks captured for replay.
- [ ] Deterministic reproduction: exact command + pasted output + file path + repo/Gist; no missing files or local `/tmp` log path; complete end-to-end path; DoS permission if applicable.

### D. Profit and impact
- [ ] Attacker profit/benefit measured on balances before/after, net of gas/flash-loan/slippage/fees, or concrete non-profit harm quantified.
- [ ] Victim/protocol loss asserted on real state; funds at risk and repeatability shown; no own-collateral/self-harm only or test-funded "loss".
- [ ] Preconditions achievable in production and proven with actual reads; check governance onboarding, non-default asset, privileged role, race, third-party behavior.
- [ ] Impact-row condition matrix passes for every condition in the exact row (including numeric threshold/time window/exclusion/recovery/owner-action semantics); harm is beyond documented/working-as-designed behavior.
- [ ] Downgrade clauses checked (race not attacker-controlled, permissioned attacker, governance action, validator collusion, malicious relayer, built-in recovery, attack investment/financial risk, pre-impact monitoring, chain rollback, griefing); severity matches strongest in-scope impact.

### E. Duplicate, HOLD register and triage readiness
- [ ] Known issues/prior audits/Studio context checked; closest known issue/prior report distinguished; same root cause + impact = duplicate.
- [ ] **HOLD register:** no unresolved assumptions/caveats (reachability, duration, impact row, documented acceptance, recovery bound); any open caveat = NEEDS WORK, do not call `start_review`/submit.
- [ ] Numbers in report match PoC output; links work; no secret leakage in public gist.
- [ ] If Studio Review exists, all blocking gaps addressed and metrics credible; new review started after fixes (start_review quote then confirm).
- [ ] Evidence status set for every material claim: VERIFIED / INFERRED / UNVERIFIED; no hard gate passes on UNVERIFIED evidence.

## Studio Review mapping

Technical Evaluation Metrics Beta (`feedback.metrics`):
- `code_behaves` — Code Behaves as Reported: cited code actually behaves as claimed.
- `attack_achieves` — Attack Achieves Impact: real reachable path from actor to claimed impact.
- `impact_mapping` — Impact Mapping: finding ties to exact in-scope impact row.
- `poc_demonstrates` — PoC Demonstrates Impact: PoC proves profit/loss, not just mechanism.
`null` = Not evaluated; `[]` = not scored. Treat low values as triage risk, not permission to ignore.

Improvements & Guidance (`feedback.gaps`):
- Severities: `blocking` -> Critical, `substantive` -> Substantial, `polish` -> Polish.
- `axis: impact_proof` -> Proof of impact: show attacker admitted/profit and victim loss via real path.
- `axis: reproduction` -> Reproduction: real wiring/fork/entry point, no mock shortcuts.
- `axis: impact_mapping` -> Impact match: tie to exact in-scope impact row.
- `axis: code_evidence` -> Code evidence: trace action -> effect and source lines.
- `axis: presentation` -> Presentation: clarity/blast-radius/formatting only.
- `evidence` explains the gap, `fix` says what to change. Close every blocking gap before submission.

Empirical gap patterns across scored Studio reviews: gaps concentrate on
`impact_proof` and `impact_mapping` (blocking-heavy), then `reproduction`,
then `code_evidence`; `presentation` is polish-only. High-risk reviews run
strong `code_behaves` with weak `attack_achieves`/`poc_demonstrates`, and
`impact_mapping` frequently `null`. Escalation-uncertain reviews invert
that: strong mechanism metrics, weakest `impact_mapping`.

## Impact-row condition matrix (required when mapping is non-obvious)

| Program impact row (exact quote) | Required condition (threshold/time/exclusion/recovery) | Evidence / assertion | Result |
|---|---|---|---|
| "..." | e.g. `>=7d` continuous freeze, no owner/operator recovery, not one-retry success, funds lost, attacker gain > 0, victim balance decrease, deployed contract | PoC line / state read / output | PASS / FAIL / UNVERIFIED |

Examples to check: `freezing` -> funds cannot be recovered (no permissionless rollover/queue/recovery); `temporary freeze >=7d` vs `>=24h` exclusions; `theft` -> attacker profit + victim loss; `insolvency` -> liabilities exceed assets/shortfall; `fails to deliver promised token amounts` -> atomic revert/preview quote may not qualify unless program text promises quote; `deployed contract` -> facet wired and holds funds; `no funds lost` condition explicit.

### Time/numeric proof ledgers

**Duration ledger (for time-qualified impacts):** rule quote | start timestamp/block | observed continuous duration | code-proven retry/recovery bound | owner/operator/upgrade recovery | elapsed vs threshold | result.

**Reachability & units table (for caps/overflow/threshold triggers):** parameter/trigger | raw units | decimals | protocol-scaled units (e.g. e12) | live listed asset supply/config at fork block | max realistically reachable | threshold | ratio | testnet-only? | result.

## Pre-review HOLD gate

Before converting/starting a Studio Review (`convert_case_to_review` / `start_review`) or submitting:
- [ ] **Testnet Interaction Map complete** and PoC executed on the live testnet (or documented Tier 2/3 fallback with reason).
- [ ] **Zero mocks confirmed** — cheatcode inventory has no `vm.mockCall`/`vm.mockContract`/stub/fabricated-state entries; every dependency real and deployed.
- [ ] **Attacker net profit proven** (or quantified non-profit harm) with exact-delta assertions.
- [ ] HOLD register empty; case task descriptions have no unresolved "open question"/"HOLD"/"candidate"/"must monitor" caveats.
- [ ] Report doesn't concede a blocking limitation in prose (e.g. "mainnet supply below threshold", "duration unresolved", "not strict submit-now") without resolving or reframing it.
- [ ] Run `web3-triage` gates A–E on the final draft and PoC; if any FAIL/WARN or blocking gap remains, verdict NEEDS WORK, do not spend review fee.

## Hard stops before submitting

Stop and fix if any of these is true:
- **Any mock anywhere in the PoC** (mock contract, `vm.mockCall`/`vm.mockContract`, stub harness, fabricated struct through a gate, test-local impersonation identity, fresh test-local deployment replacing live, invented token/config/asset) — replace with live testnet/fork reality or HOLD.
- **No live testnet interaction when the project has one** (and no documented Tier 2/3 reason) — build the Testnet Interaction Map and PoC there.
- **No measured attacker net profit** (or quantified non-profit harm) on real balances/state.
- **PoC is not native / not one-liner:** CLI `--fork-url` instead of in-test `vm.createSelectFork`, mocked in-scope contracts, no ATTACK/CONTROL delta for a profit claim, or reproduction needs a multi-step ritual instead of one `forge test`/`npx hardhat test` command that prints profit.
- Asset/chain/deployment is not in the program's in-scope list, or impact is not an exact in-scope row.
- PoC relies on prank/impersonation/fabricated state bypassing the real entry/proof gate, fresh stub deployment, mock wiring, or own/test-funded loss.
- No real balance/state assertion of attacker profit or victim/protocol harm (or non-profit harm unquantified).
- Claim relies on off-chain API/sequencer error fields only; no accepted on-chain consequence.
- Time-qualified impact elapsed < threshold or no proof retry/recovery bound; recovery/owner path not addressed.
- Numeric trigger unreachable at mainnet production parameters and program requires mainnet parameters; testnet-only mint/supply/config relied on without reachability proof; units/decimals unchecked.
- Exact NatSpec/README/known-issue/prior-audit text marks mechanism "Accepted"/expected/known and report does not engage.
- Live testnet run pollutes shared state beyond program rules (flooding/spam/overload) without documenting intent.
- Claim matches a documented liveness/design behavior or lacks separation from it.
- Claimed live state (initialized/revision/indices/config/facet wired) not read from actual deployed proxy/state.
- Exact impact-row conditions not shown; severity relies on ignoring a program downgrade clause.
- Duplicate/known issue unchecked or same root cause/impact as prior report.
- PoC artifacts missing (repo/Gist, command, fork block/testnet tx hashes, output); report numbers don't match output.
- Any hard gate is UNVERIFIED or any open HOLD caveat remains.

## Common closure causes

| Cause | Typical symptom | Fix |
|---|---|---|
| Code behaves gap | Cited line does not have claimed behavior; a claimed cap/feature does not exist; guard misdescribed (`initializer` boolean vs `VersionedInitializable` revision); source not locatable/pinned | Quote exact commit/address and code; trace behavior with test |
| Attack achieves gap | PoC bypasses real gate (`vm.prank`, impersonation, fabricated structs), uses fresh stub deployment, drains test's own funds, requires privileged role/gov action/invented token/non-default config | Route through real entrypoint and deployed config; prove unprivileged admission from real state |
| Impact mapping gap | No in-scope impact row; deployed-contract requirement unmet (facet returns `0x0` on live beacon); documented liveness/known behavior used as novel harm; "promise" wording argued for preview quote + atomic revert; no funds lost/third party harmed | Quote exact impact wording; show each required condition; distinguish documented behavior; state limits |
| PoC demonstrates gap | Mock-only harness; testnet params for mainnet claim without reachability proof; no balance delta/net profit; event/revert/hash-only assertion; own-collateral leverage; harm unquantified | Live testnet (Tier 1) or HEAD fork of production (Tier 2); real deployed addresses; assert before/after attacker gain and victim loss net of gas/costs |
| Reproduction gap | Missing block/commit/command/output/remappings; local `/tmp` log path; referenced-but-missing test file; narrated logs; wrong getter arg semantics; hypothetical getter treated as actual state | Pin env, include full repo/Gist + exact command + pasted output; read actual state on fork |
| Duplicate/known issue | Same asset/function/root cause/impact as prior report or known issue; variant framed differently; known issue list not checked | Cite prior report # and why distinct; if same root cause/impact it is a duplicate |
| Out of scope / asset mismatch | Impact/severity/PoC okay but claimed asset not in program's asset list/deployment | Verify exact asset in scope before anything else |
| Escalation uncertainty | Mechanism/PoC strong (attack/PoC ~75%) but impact-row wording ambiguous (impact_mapping ~55%) | Quote program-visible promise/invariant text and documented behavior; add integrator/taker consequence |
| Severity inflation | Critical claimed for medium/griefing/privileged path | Apply impact table + downgrade clauses |

## Verdict format

**Verdict:** READY | NEEDS WORK | HIGH RISK | OUT OF SCOPE | KNOWN ISSUE | DUPLICATE RISK
**Closure forecast:** <most likely Studio outcome + one-line basis>

| Gate | Status | Evidence / blocker |
|---|---|---|
| A Scope & rules | PASS/WARN/FAIL | ... |
| B Report quality | PASS/WARN/FAIL | ... |
| C PoC guidelines | PASS/WARN/FAIL | ... |
| D Profit & impact | PASS/WARN/FAIL | ... |
| E Duplicate/known issue | PASS/WARN/FAIL | ... |

**Blockers (must fix, ordered):** ...
**Strengthening (non-blocking):** ...
**Next actions:** exact commands/fields/links; if Studio Review, quote gap + metric + concrete edit.
