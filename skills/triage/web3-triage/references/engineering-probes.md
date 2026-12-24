# Smart-contract triage probes (10x engineer pass)

Use these probes to red-team a report/PoC like an adversarial triager. Read primary sources; never rely on the report's summary of code or state. Mark each claim VERIFIED / INFERRED / UNVERIFIED.

## 1. Claim -> evidence ledger

Build this internally (and include in deep mode):

| Claim in report | Evidence source | Verification | Status |
|---|---|---|---|
| "X is in scope / deployed at 0x..." | program scope + explorer/verified source + deployment/upgrade tx | exact asset/chain/proxy impl/commit matched | VERIFIED / FAIL |
| "Function does Y" | pinned source lines | read exact body and guards | ... |
| "Attacker starts with no role" | fork block state / role reads | call entry point as external actor | ... |
| "Attacker profits N" | balance/state before-after + costs | assertion appears in output | ... |
| "Victim loses M / protocol insolvent" | victim balance / liabilities/assets state | asserted on real state | ... |
| "Maps to impact row" | exact program impact wording | condition matrix | ... |
| "Not duplicate/known" | known issues/prior audits/reports | closest match distinguished | ... |

## 1a. Evidence hierarchy (primary beats narrative)

1. **Accepted on-chain state/event/balance/transaction** (primary): real `submitBatch` tx, `WithdrawalPaid` event, balance/state read on deployed contract at fork block.
2. **Reproducible local fork execution** with real deployed code/config and assertions (strong).
3. **Off-chain API / sequencer / relayer / oracle / keeper response or logs** (supporting only — program may explicitly say API responses are not proof).
4. **Screenshots / narrative / uninstrumented claims** (weakest).

If a report's proof stops at API fields/error codes/hash/revert, mark accepted-state consequence **MISSING** and block READY.

## 1b. Time-qualified impact proof (duration ledger)

For impacts with time wording (`>=24h`, `>=7d`, `>=14d`, "permanent", "unbounded", "cannot be recovered even with upgrade/owner action"):

| Field | Required evidence |
|---|---|
| Exact rule quote | e.g. I-07 >=7 days; I-09 >=24h and <7d, excludes "fails once and succeeds on retry"; I-01 permanent even upgrade/owner |
| Start point | Timestamp/block when failure begins; what event/action starts it |
| Observed duration | Continuous elapsed time with evidence, not a single snapshot |
| Code-proven bound | Show retry/fallback/queue loop has no bound/skip, or exact bound; show whether failure persists |
| Recovery paths | Owner/operator/guardian/upgrade/manual clear, and whether rule counts it |
| Elapsed vs threshold | PASS/FAIL ratio; if elapsed < threshold and no code proof, block |

- Don't accept "still failing for 25 minutes" as a 7-day freeze; don't infer unbounded from a short window. Check fallback/retry logic, stale/expiry, automatic skip, permissionless retry, operator recovery.
- If threshold can be reached only by waiting in test, fast-forward/emulate with justification that real time progression is possible and recovery/timing assumptions hold; state elapsed/cost.
- If the impact row requires an accepted-state consequence after the wait (e.g. withdrawal never paid), produce that consequence, not only the failed leaf.

## 1c. Production-parameter reachability and dimensional analysis

For any numeric threshold/cap/overflow/rounding trigger:

- Build a table with **raw units vs whole tokens vs protocol-scaled units (e12/decimals)**, decimals, threshold, live supply/liquidity/caps/config at fork block, max realistically reachable value, ratio (reachable/threshold), and trigger path.
- Use a script/formula/assertion to convert units; never mix raw and whole token units in prose or review. Check `10^(12-decimals)`, decimals mismatch, uint128/int128 boundaries, supply caps, mint restrictions, liquidity/TVL.
- Testnet-only mints/open-mint tokens, testnet supply, admin/config state, or params differing from mainnet are **fine for execution** under the operator live-testnet rule (they are real deployed testnet state, not mocks), but do **not** by themselves prove mainnet impact: if the program requires mainnet parameters (e.g. Derive v3), show at least one listed mainnet asset/path can realistically hit the threshold, or keep an explicit HOLD.
- If production reachability depends on a future/ hypothetical asset or supply growth, mark limitation and downgrade/uncertainty forecast; if program requires mainnet parameters, block READY.

## 1d. Documented-acceptance engagement

Before READY, search exact function NatSpec/comments, README/docs, known issues, prior audit reports, and program pages for the mechanism:

- If wording says "Accepted", "expected", "known", "designed", "by design", or describes the exact edge case, report must quote it and explain either (a) why the stated assumption fails in production, or (b) why impact/severity still holds despite acceptance, or (c) reframe as informational/hardening.
- Documented-acceptance example: Derive v3's `_pullAssetFunds` NatSpec explicitly documents that tokens <12 decimals hit a ~1.7e26 whole-token ceiling and uncreditable deposits block the public queue — "Accepted" in writing, a substantive gap when a report ignores it.
- Unaddressed documented acceptance is a known-issue/design closure risk, not a winning report.

## 1e. Execution environment selection (live testnet first, zero mocks)

Operator hard rules: **no mock PoCing at all**, **live testnet or gtfo**, **attacker net profit or gtfo** (max offense on live testnet is fine).

1. **Build the Testnet Interaction Map first** for every project (chain/RPC/explorer, deployed addresses proxy+impl, tokens/decimals/supply/mint/faucet, actors/roles/keys, prover/sequencer/relayer/keeper/oracle endpoints, API docs + key endpoints, testnet-vs-mainnet parity/vkey, acceptance/batch timing, side-effect policy, prior testnet txs). Save as `TESTNET-MAP.md` in the hunt directory; cite it from the PoC.
2. **Tier 1 — live testnet (mandatory when it exists):** real txs, wait for acceptance, read back accepted state (events/getters/balances/API). Max offense: full drain, repeats, insolvency. Document intentional shared-state side effects; avoid accidental flooding/spam/overload the program excludes.
3. **Tier 2 — HEAD fork of production:** only when no live testnet exists or the program requires mainnet parameters; real deployed addresses/proxies/tokens/roles; pin block only for cooldowns/thresholds.
4. **Tier 3 — project test suite:** last resort, faithful to deployed state.
5. **Zero mocks:** every dependency real and deployed. Off-chain infra (prover/relayer/keeper/oracle) runs on the live testnet — never mock it. If something cannot run live anywhere, HOLD, don't mock.
6. Capture tx hashes/blocks for replay; shared testnet state drifts, so record the resolved state.

## 2. Source and deployment verification protocol

1. **Pin identity:** chain, asset address, proxy + implementation address, commit/tag/release, fork block. Verify explorer/verified source matches cited lines/commit; check release-policy requirements (tagged/released vs main branch).
2. **Proxy/implementation sanity:** read implementation slot / EIP-1967 or custom proxy getter; compare implementation bytecode/source; confirm facet/wiring beacon (`getConfig` non-zero / deployed and holds funds) where required.
3. **Initialization/version state:** read stored initializer/revision slot on the live proxy, not just source. Check deployment/upgrade tx payload: upgrade + initialize may be atomic, so "implementation uninitialized" is not enough. Read `_initialized`/`REVISION`/version state and call/probe `initialize()` on fork.
4. **Configuration at fork block:** read real roles/access controls, rate limits, paused flags, oracle freshness, keepers/relayers, timelocks, thresholds, fees, decimals. Confirm production config differs from testnet/local defaults.
5. **Reachability:** trace the exact production call chain from attacker EOA/contract through real entry points (router/relayer/proof verifier/bridge gateway). Don't skip proof-gated admission with fabricated structs unless the vulnerability is in the verifier/gate itself — then show the verifier flaw.
6. **State preconditions:** read every boundary value the claim depends on (watermarks, indices, timestamps, queues, shares, reserves, allowances, nonces). Show the precondition is currently true/reachable at the fork block.
7. **Code semantics:** confirm features/guards actually exist and do not conflate similar mechanisms. Distinguish boolean `initializer` vs revision-based `VersionedInitializable`, view getter preview vs actual state, hypothetically-projected getter vs current unlock, balance delta vs internal accounting, global vs per-account limits.

## 3. Cheatcode / harness red-flag audit

Inventory every shortcut in the PoC; each must be justified or replaced.

| Shortcut | Acceptable use | Red flag / fix |
|---|---|---|
| `vm.prank` / `startPrank` | calling as the attacker EOA or a role the attacker legitimately has | pranking the protocol/gate contract or admin to skip access control/proof; fabricated structs through a trusted gate |
| `hardhat_impersonateAccount` | sourcing test capital from a whale; actor whose role is part of the claim | impersonating the entry contract/gate/verifier to make impact occur |
| `vm.deal` / native `deal` | gas/starting capital for attacker | treating granted funds as profit; not subtracting starting balance |
| ERC20 `deal(token, attacker, X)` | attacker starting capital | draining the dealt balance from a fresh test contract; no third-party loss |
| `vm.store` | rare state pin mirroring production and documented | writing balances/roles/slots that are not reachable in production |
| `vm.warp` / `roll` | time progression the attacker can actually wait for | skipping a timelock/window at zero cost; not showing reachable state |
| `vm.mockCall` / `mockContract` | **INVALID — zero-mock rule**; replace with real dependency on live testnet/fork; if it cannot run live anywhere, PoC is HOLD | Any `vm.mockCall`/`vm.mockContract` |
| `vm.etch` / custom bytecode | protocol-sanctioned harness matching deployed code | replacing deployed logic/implementation without proof it matches |
| `makeAddr` / fresh deployments | attacker identity | fresh stub proxy/contract instead of live deployed instance; draining test's own contract |
| `vm.createSelectFork` | correct chain + pinned block | unpinned latest block; testnet fork used for mainnet claim/parameters |
| event/revert-only assertion | extra observability | sole proof: assert real attacker gain + victim/protocol loss on balances/state |
| `assertTrue(true)` / unasserted logs | none | test passes for wrong reason; output numbers absent or not tied to asserts |

Foundry/Hardhat test numbering, `-vvvv` trace, and exact output are evidence — include them, but assertions must encode the harm.

## 4. Defect-class probes

### Proxy / initialization / upgrades
- Read stored initializer/revision/counters on **live proxy** at fork block; verify deployment/upgrade tx initializes atomically; check implementation vs source.
- Ask: can an unprivileged caller initialize/upgrade/reinitialize the live instance? What exact revision slot is stored? What does the guard revert on? Does a facet/beacon actually point to this implementation and hold funds?
- False positive: "implementation contract uninitialized" while proxy already stored revision; upgrade+initialize in same governance payload; fresh proxy stub instead of live.

### Access control / auth
- Enumerate every role check, `tx.origin`, `msg.sender`, signature/permit nonce, EIP-2771 trusted forwarder, EIP-7702 delegation/aliasing, callback authorization, public initializer/default admin.
- Show attacker's role/authority from fork state; prove no hidden modifier/guard on the full path.
- False positive: attacker is privileged without showing compromise; role granted only by governance/owner; claim that a public function is callable but path reverts earlier.

### Accounting / shares / rounding / ERC-4626 / vaults
- Check share price/accrual, assets vs liabilities, totalAssets/totalSupply, first-depositor inflation, donation, rounding direction, fee-on-transfer/rebasing, withdrawal queues, limit/accounting reconciliation, stale exchange price.
- Proof needs attacker net gain plus later/other holder loss or protocol insolvency; own-collateral leverage ≠ loss.
- False positive: attacker only harms self; book value accrual with no redemption path; hypothetical getter or test-funded vault.

### Oracle / pricing / decimals
- Check oracle freshness/TWAP/spot manipulation cost, decimals scaling, stale price update permissionless path, liquidation bonus/health math, slippage/minOut params, `quote()` vs actual settlement.
- Prove manipulable state reachable at acceptable cost; account for attack capital/flash loan and net profit; distinguish view quote from executable promise.
- False positive: stale price with no extraction/time window; oracle manipulation cost > profit; documented liveness behavior.

### Reentrancy / callbacks / hooks / ERC-777 / ERC-1155 / ERC-721
- Trace all external calls and state update order; consider read-only reentrancy; hooks swallowing failures; cross-function reentrancy; callback authorization/`msg.sender`.
- PoC must use real vulnerable receiver/hook/wiring and real balances; not a mock callback that ignores real guards.
- False positive: reentrancy blocked by nonReentrant/checks/CEI/trusted caller; hook failure swallowed only for self/own account.

### Signatures / permit / EIP-712 / nonces / 7702
- Check domain separator, chainId, verifyingContract, nonce replay, deadline, malleability, signer recovery, EIP-1271 contract sigs, delegation/alias behavior.
- Show a concrete forged/replayed signature accepted by live contract; attacker gain/victim loss; real nonce/domain.
- False positive: signature already consumed; domain mismatch; `isContract`/alias branch unreachable from real flow; test only with mocked verifier.

### Cross-chain / bridge / L2 / relayers
- Check message replay/double-credit/refund, aliasing (`isContract`/7702), finalization delays, proof validation, relayer liveness/malice, chainId/domain, escrow accounting, pause/resume, destination reorg.
- Use production chain parameters and live addresses; testnet params differing from mainnet refill/limits are not proof. Show either theft/insolvency/freeze on real balances or concrete liveness harm.
- False positive: documented liveness pause; only testnet parameter; message cannot be produced by unprivileged actor.

### Governance / timelock / upgrade
- Check quorum, timelock delay, cancellation, proposal execution, role handover, delegation, permissionless execution, initialization race.
- If attack requires governance/owner action, mark as precondition/downgrade risk and show realistic path; don't call it unprivileged.
- False positive: documented governance design/no malicious governance assumption; owner action just redistributes within rules.

### Lending / liquidation / derivatives
- Check health factor, liquidation threshold, bonus, rounding, collateral seizure, share/price updates, interest accrual, bad debt socialization, oracle/slippage.
- Show attacker profit or victim/insolvency loss at live state; account for own collateral if attacker liquidates self.
- False positive: victim recoverable/re-collateralized; trader voluntarily takes loss; rounding/dust only.

### Token quirks / integrations
- Check fee-on-transfer, rebasing, ERC-20 return quirks, multiple entry points, hooks, decimals, permit, native/ERC20 differences, receiver returndata, arbitrary call targets, calldata injection.
- Prove asset is actually configured/onboarded in production; invented/mock token or non-default config is a blocker.
- False positive: fee-on-transfer token only theoretical; recipient burns fee so no attacker profit; contract not wired/onboarded.

### DoS / gas / queues / throttling
- Quantify affected users/funds/duration, expiry/recovery, bounded vs unbounded gas, sender-paid cost, cost asymmetry, permission/keeper paths, repeatability.
- Show measurable harm beyond normal throttle/queue design: stalled execution, unprovable batch, unprocessable queue, wasted cost asymmetric to paid fee, frozen funds with no recovery.
- False positive: accepted request returns hash/revert only; normal rate limit; permissionless recovery; attacker pays own cost with no victim harm.

### ZK / circuits / verifiers / proof systems
- Check circuit constraints/completeness/soundness, public inputs, field arithmetic/overflow, permutation/padding boundaries, verifier accepts forged/unbacked state, proof-gated admission path.
- Prove circuit accepts bad witness or verifier accepts bad proof, then show on-chain state transition leading to funds loss/unsupported withdrawal; don't just impersonate verifier contract.
- False positive: proof gate works; fabricated withdrawal structs passed via prank; off-circuit bug only affects test.

### Deployment / wiring / config
- Verify facets/beacons/config are live in production; `getConfig`/route pointers non-zero; implementation matches assumed code; parameters (caps/refills/fees/delays) equal mainnet.
- Show affected path holds funds or affects users; pre-deployment/unwired code may fail "deployed-contract" requirement.

## 5. Economic proof math

- Attacker net profit = value of attacker assets/claims after − before − gas − flash-loan fees − swap/slippage/fees − capital cost/opportunity cost. Use consistent units/decimals; do not count attacker's starting `deal` as profit.
- Victim/protocol loss = victim balance/claim before − after; protocol insolvency = liabilities − assets ≤ 0 or shortfall > 0; total at risk = funds/claims reachable, not just attacker's seed capital.
- For DoS/freeze/griefing: quantify affected users/funds/time/recovery cost; show attacker cost vs harm or why cost asymmetry/blocked progress matters; check downgrade rules.
- Include before/after assertions in PoC output (attacker profit > threshold, victim loss > 0 / exact expected values); repeatability/drain-all if claiming full drain; note recovery/pause/admin mitigation and whether it changes severity.
- If attacker is a role or needs capital, state it; check program downgrade clauses for permissioned attacker, financial risk/investment amount, race not controlled by attacker, governance/validator collusion, malicious relayer, pre-impact monitoring, chain rollback.

## 6. Severity and impact-row discipline

- Quote the exact program impact row and list required conditions; map each to a PoC assertion/state read. Don't select a broader row than proven ("theft" requires gain+loss; "insolvency" requires balance-sheet deficit; "freeze" requires no recovery; "fails to deliver promised token amounts" contested for atomic reverts/preview quote).
- Apply primacy of rules vs impact; check program downgrade clauses and feasibility limitations; ensure strongest selected impact matches severity.
- Keep limits/non-claims explicit; overstating asset/severity/impact is prohibited behavior and a triage reject.
- If impact wording is ambiguous but mechanism/PoC strong, forecast `escalation_uncertain` and fix with program-visible text/invariant citations and the missing consequence.
