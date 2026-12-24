# Immunefi PoC guidelines and rules (practical checklist)

Sources:
- Immunefi Rules: https://immunefi.com/rules
- PoC Guidelines and Rules: https://immunefisupport.zendesk.com/hc/en-us/articles/9946217628561-Proof-of-Concept-PoC-Guidelines-and-Rules
- Bug Report Template: https://immunefisupport.zendesk.com/hc/en-us/articles/12435277406481-Bug-Report-Template
- How to Submit Bug Reports That Get Paid: https://immunefi.com/blog/security-guides/how-to-submit-bug-reports-that-get-paid
- How to PoC your Bug Leads: https://immunefi.com/blog/security-guides/how-to-poc-your-bug-leads

Program pages can add stricter requirements (e.g. only released code, specific fees/permission, local 4-node network, `poc.json`, no unit tests); read `get_program_scope` every time.

**Operator override (hard rules):** no mock PoCing at all (any mock invalidates the report); live testnet or gtfo — figure out how to interact with every project's live testnet and PoC there; attacker net profit or gtfo, with max offense on live testnet allowed. Where a program page conflicts (e.g. Derive v3 "testnet-only config not allowed"), execute max-offense on the live testnet and also prove mainnet-parameter reachability or keep an explicit HOLD — never silently downgrade.

**Native exploitation (operator rule 4):** see `native-poc-patterns.md` for how 4,778 real Immunefi competition PoCs actually executed. Short version — Foundry is the native default; fork the **live network inside the test** (`vm.createSelectFork(rpc, block)`, not CLI `--fork-url`); real deployed addresses as `internal constant`; prove profit with the **ATTACK/CONTROL delta** idiom (`vm.snapshotState`/`vm.revertToState`) asserted via `assertGt(attackerDelta, 0)` + `assertLt(controlDelta, 0)` in native units, logged with `console2.log`/`emit log_named_uint`; show repeatability/drain. **The reproduction must collapse to one simple command that prints attacker profit** — `forge test --match-test test_exploit -vv` (or `--match-path` / `forge test -vv`; Hardhat minority `npx hardhat test test/X.poc.js`; `cast`/`anvil` only when a fork test cannot reproduce a live-deployment condition).

## Official baseline

- A PoC is runnable code proving the bug and its impact without exploiting a live environment.
- Web3 smart-contract PoC: fork mainnet with Hardhat/Foundry. If forking mainnet state is not feasible, the project's existing test suite is an acceptable alternative, but test conditions must accurately reflect the deployed code's state; the project may request additional PoCs if they do not.
- Do **not** test on public testnet or mainnet (no live transactions; local forks of mainnet/testnet only unless the program specifies an approved local devnet/testnet deployment).
- DoS testing requires the project's permission in the Dashboard before doing so.
- Do not submit a partial or incomplete PoC.
- A valid PoC is runnable exploit code, not a list of steps, pseudocode, screenshots, or just the project's contracts.
- Upload inline or as a secret GitHub Gist, not as a report attachment/comment unless the program says otherwise.
- Violations of PoC rules can cause report closure and, for mainnet/public-testnet testing or incomplete PoC, platform bans.

**Operator override (hard rules):** the three rules above (zero mocks, live testnet or gtfo, attacker net profit or gtfo) supersede the "do not test on public testnet" baseline when the project has a live testnet — real txs against the live testnet are the strongest proof. The official "no mainnet/public-testnet testing" rule still applies to **mainnet** (never mutate live mainnet state) and to programs that explicitly ban public-testnet testing; for programs that require or allow testnet PoCs (e.g. Derive v3 zk black-box, Cosmos 4-node, Sei 4-node), the live testnet is Tier 1.

## Execution hierarchy (live testnet first)

| Level | What it looks like | Triage signal |
|---|---|---|
| **Tier 1 — Live testnet (mandatory when the project has one)** | Real txs against the project's live testnet deployment: real proxies/implementations, real tokens/supply/mints, real access control, real prover/sequencer/relayer/keeper/oracle, real config/params, real API. Submit, wait for acceptance, read back state/events/balances/API. Max offense OK (full drain, repeats, insolvency). | Strongest — proves the real running system |
| **Tier 2 — HEAD fork of production** | Local 1:1 fork at HEAD (no block pin unless cooldown/threshold requires): real deployed proxy/implementation, tokens, access control, oracles/rate limits/config; attack from real entry point; asserts balances before/after. Use only when no live testnet exists or the program requires mainnet parameters. | Strong |
| **Tier 3 — Project test suite** | Project's own tests, only if code/commit/parameters/config faithfully mirror deployed state; last resort. | Acceptable when program permits |
| **Invalid — any mock** | Mock contracts, `vm.mockCall`/`vm.mockContract`, stub harnesses, fabricated structs through a gate, test-local identities the attacker cannot hold, fresh test-local deployments replacing the live system, invented tokens/config, no attacker gain/victim loss, written steps/pseudocode. | **Report invalidated until replaced** |

## Zero-mock rule (absolute)

**No mock PoCing at all.** Any mock/simulation/stub/harness standing in for deployed code or state invalidates the report and ruins assumptions:

- Every contract/state the claim touches must be real and deployed — on the project's live testnet (Tier 1) or a fork of production (Tier 2).
- No mock contracts, no `vm.mockCall`/`vm.mockContract`, no stub proxies/harnesses replacing deployed wiring, no fabricated structs passed through a proof gate, no `vm.prank`/impersonation of a gate with a test-local identity, no invented token/config/rate-limit/asset, no fresh test-local deployment instead of the live system, no draining the test's own freshly funded balance.
- Test-local identities are allowed only when the identity/state was **read live** first (real gate holder/Safe owners/allowed-outbox resolved from the deployment) and the acquisition path is stated in the report — see the cheatcode inventory below.
- Off-chain infrastructure (prover, sequencer, relayer, keeper, oracle) is **not** a mock excuse: it runs on the live testnet, or the dependency is real on the forked chain. If a dependency genuinely cannot run live anywhere, the PoC is **not ready** — mark HOLD and say what is missing; do not mock it.

### Live testnet interaction protocol (do this for every project before PoCing)

**Goal:** figure out how to interact with the project's live testnet and PoC there. Build a **Testnet Interaction Map** (save as `TESTNET-MAP.md` in the hunt directory, cite it from the PoC):

- Chain: testnet name, chainId, RPC URL, explorer.
- Addresses: every in-scope contract on testnet (proxy + implementation), asset tokens (address, decimals, supply, mint/faucet).
- Actors: roles/owners/Safes/allowed callers; test private keys or how to acquire them; permissionless entries.
- Infrastructure: prover/sequencer/relayer/keeper/oracle endpoints and how to trigger/wait for them.
- API: base URL, docs, key endpoints (e.g. Derive `https://testnet.api.derive.xyz/v3/` — `get_onchain_action_history`, action statuses, error codes), rate limits.
- Parity: testnet vs mainnet `programVKey()`/commit/config; release-candidate rules; known quirks.
- Acceptance timing: how long until txs are applied/proven/batched; how to read accepted state (events, getters, API).
- Side-effect policy: shared queues/state you may pollute (max offense) vs what program rules exclude (flooding/spam/overload).
- Prior testnet txs/actions worth reusing as witnesses.

**Execution rules on live testnet:**
1. Submit real txs (cast/foundry script/TypeScript) against the testnet RPC; record tx hashes + blocks.
2. Wait for acceptance (prover/sequencer/batches), then read back **accepted state**: events, getters, balances, API responses.
3. Assert attacker net profit + victim/protocol loss on real state (exact-delta rules below).
4. Max offense is fine: full drain, repeats, insolvency; document intentional shared-state side effects; avoid accidental flooding/spam the program excludes.
5. If the program requires mainnet parameters (e.g. Derive v3), also prove mainnet-parameter reachability (supply/config/units table) or keep an explicit HOLD.

### Live-testnet validation protocol (no permission assumptions, no mocks)

Every gate must be proven **live**, three ways, on a HEAD fork (no block pin — proves the state is current, not a pinned past):

1. **LIVE gate read** — resolve the gate identity from the deployment itself, never hardcode-and-hope:
   - allow-list: `IBridge(target).allowedOutboxes(actor)` returns `true`;
   - owner gate: `PA.staticcall(abi.encodeWithSignature("owner()"))` → decode → assert equals the claimed Safe; cross-check the target's own `proxyAdminOwner()` returns the same;
   - immutable gate: read the immutable (e.g. `LIDO()`) and assert equality;
   - destination gate: `A.staticcall(abi.encodeWithSignature("burnDestination()"))` → decode → assert canonical.
   Use `abi.encodeWithSignature("owner()")` (no-arg) — passing a dummy arg throws `encode length mismatch`.
2. **NEGATIVE control** — an unprivileged caller (the test contract, no prank) hits the same entry and **must revert** with the gate reason (`NotOutbox`, `NotLido`, owner require). `assertFalse(okNeg)` proves the gate is real and the prank identity is the *only* way through.
3. **POSITIVE drain** — the real identity drains with exact wei deltas (see § Exact-delta).

**Forks run at HEAD** (`vm.createSelectFork(rpc)` with no block) so balances/gates reflect live chain state; the reviewer can re-run and reproduce. Record the resolved HEAD block in the run output.

**Zero-mock identity rule:** the pranked identity must be one the LIVE read just resolved (not a constant the attacker "assumes"). For genuinely permissionless entries (Amoy `burn()`, Hyperlane `postDispatch`, any no-gate sweep) use **no prank at all** — call from the test contract directly; that is the strongest `attack_achieves` signal.

### Cheatcode inventory (run before every submission — each `vm.*` must be justified)

| Cheatcode | Allowed role | Red flag |
|---|---|---|
| `vm.prank(X)` where X = real gate holder read live (`owner()`, `LIDO()`, `allowedOutboxes(i)`, Safe owners) | Identity for role-gated entry | Pranking a **test-local** address, a `makeAddr`, or any identity the attacker cannot actually hold — reviewer calls it impersonation of a protocol contract (5349) |
| `vm.deal` | Starting funds for a value-bearing entry only | Counting seeded balance as profit; never assert gain off a `deal`ed balance |
| `vm.load` | **Read** production storage (EIP-1967 slots, role maps) to assert state flips | `vm.store`/`vm.etch` fabricating gate state — mocks the whole claim |
| `vm.warp`/`vm.roll` | Proving time-qualified thresholds | Warping past an unreachable delay |
| `vm.mockCall` | **INVALID under zero-mock rule** — replace with the real dependency on live testnet/fork; if it cannot run live anywhere, PoC is HOLD | Any `vm.mockCall`/`vm.mockContract` |
| `vm.etch` | Only if replacing a broken fork artifact with verified identical bytecode | Etching the vulnerable contract itself (test's own deployment) |

### Exact-delta assertion rules (per drain class)

- **Native sweep to caller** (`recover`, `burn` to `msg.sender`/fixed dest): `assertEq(victim.balance, 0)` + `assertEq(dest.balance - d0, b0)` exact wei.
- **Forward-leg drains** (funds routed through a second contract, e.g. LIDO `receiveWithdrawals`): measure the **victim's exact loss** on the fork + assert the credit leg moved `>=` exact amount on the real forward destination; never assert profit on the prank identity itself when the contract forwards elsewhere.
- **Retained/stranded value** (hook keeps `valueRemaining`, no refund tail): attacker pays exact quote (`assertEq(attacker.balance, a0 - quote)`), zero refund (`assertLe`/`assertEq` no balance return), and the vault float never drops (`assertGe(victim.balance, h0)`). Do NOT assert the hook's own net gain equals the quote when it immediately forwards the quote onward — its net delta is 0 (traced 5356: quote routed to IGP child, hook balance net-zero).
- **Admin/state takeover** (no direct transfer): `vm.load` the EIP-1967 admin slot before/after and assert exact flip to attacker address; pair with the live float read (`balance`) in the description.

### No-self-mint / intended-path proof (irrefutable net profit)

A drain is only irrefutable if BOTH hold on the same run:
1. **Net profit == pool loss (no phantom mint):** assert `recipientGain == victimLoss` on real balances.
   - `assertEq(_gain(RECIPIENT, r0), _loss(VICTIM, v0))` — the credit is a real transfer from the
     pool, not a token/ETH mint or a test-contract self-fund.
   - For value-bearing entries (Hyperlane), assert `attackerOutflow == quote` AND `zero refund`
     (balance never returns above the post-payment low) — proves the profit leg is the retained
     `valueRemaining`, not a mint.
2. **Intended path fires (design destination honoured):** the trace/receipt must show the
   protocol's own destination + event, not a bare `receive`:
   - Nitro `executeCall` → `BridgeCallTriggered(outbox, to, value, data)`;
   - Lido `withdrawWithdrawals` → `LIDO.receiveWithdrawals{value}` → `WithdrawalsReceived(amount)`;
   - DelayedWETH `recover` → `payable(msg.sender).call` → Safe `SafeReceived(from, value)`;
   - Amoy `burn()` → `burnDestination.call{value}` → `BurnDeferred(amount)` + `Burned(sender, amount)`;
   - Hyperlane `postDispatch` → IGP child `FundsDeposited(...)` (amount == quote).
   Cite the event + exact amount in the PoC output so the reviewer sees the wei moved on the
   design path, not a mock.
3. **Cooldown/timing gates:** if the drain has a `burnInterval`/cooldown (e.g. Amoy 7776000 blocks),
   pin the fork to a pre-tx block OR run the live tx once and read the receipt — re-burning at a
   later HEAD reverts `CooldownActive(lastBlock)`. Record the exact block in the run output.



## Attacker profit / impact proof

- Attacker starts as an external account with no special role unless the report states the required role.
- PoC measures the attacker's balance before and after, net of gas/flash-loan/slippage/fees, and asserts positive profit or the exact claimed benefit.
- Identify the harmed account/protocol and assert its loss on real balances/state (not only an event emit).
- Check total funds at risk, whether the attacker can repeat/drain all funds, and whether recovery/pause/admin action limits impact.
- For non-profit impacts (freeze, DoS, griefing, governance), quantify the concrete harm and check program downgrade rules; "no profit" may still be valid if the impact row does not require theft.
- Show the production path to the theft; do not supply privileged structs or skip proof-gated gateways unless the vulnerability is in that gateway.

## Recurring blocker classes (observed across Studio reviews)

These repeatedly caused `blocking` gaps:

- **Bypassing the real entry gate:** `vm.prank`/`hardhat_impersonateAccount`
  onto the gate-holder contract plus fabricated structs to call the
  guarded function. Must show how an unprivileged party gets the gate to
  accept the state, or prove a flaw in the gate itself.
- **Fresh deployment instead of deployed system:** fresh proxy with a stub
  implementation; newly deployed contract funded by an impersonated whale
  and then drained — funds at risk are the test's own, not treasury;
  mainnet fork used only to source tokens, never calling the live proxy.
- **Testnet parameters for a mainnet claim:** testnet fork with looser
  global refill/limits while the mainnet-scale drain is narrative
  calculation only.
- **Mocked wiring:** mocked access-control/rate-limiter/proxy contracts,
  storage-seeding harnesses; a mock caller hitting the internal function
  directly instead of the real entry point (`poke`/`distribute` style).
- **Mock-only / invented production state:** an asset invented for a
  facet not wired on production beacons (a `getConfig` returning `0x0`);
  owner-action/non-default-config assumptions.
- **Unproven preconditions / actual-state checks:** no on-chain read of
  the boundary state (submitter/time/index fields) at the claimed
  boundary; claiming the live proxy is uninitialized without reading its
  stored revision slot; getter-semantics errors (a preview argument
  treated as the pre-deposit gate; a hypothetical getter treated as the
  actual unlock).
- **No measured harm / profit:** PoC asserts only hash/revert/receipt;
  pure leverage against the attacker's own collateral with no protocol
  insolvency or third-party loss; harm that is documented throttle/
  liveness behavior; event-only assertion.
- **Missing artifacts:** PoC narrated with file names but no linked
  repo; no exact forge command/fork block/remappings; test file or log
  referenced but not included; quoted numbers absent from the log and
  log paths under local `/tmp`; unrelated frames bundled into one report.

**Operator-rule reclassification:** under the zero-mock/live-testnet hard
rules, an open-mint testnet token is a **real deployed live-testnet
asset**, not a mock — acceptable for execution (max offense). But program
rules of the form "testnet-only config/admin state not allowed; must hold
with mainnet parameters" still apply: also prove mainnet-parameter
reachability or keep an explicit HOLD. API-only proof, sub-threshold
durations, ignored NatSpec "Accepted", and shared-queue side-effect gaps
remain regardless of the mock rule.

## Canonical PoC shape (Tier 1: live testnet)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import "forge-std/Test.sol";

/// @notice PoC against the project's LIVE TESTNET (Tier 1).
///         Run: forge test --match-test test_exploit -vvvv --fork-url $TESTNET_RPC
///         or:  cast script / foundry script against the testnet RPC.
contract ExploitTest is Test {
    // Real deployed addresses on the live testnet (from Testnet Interaction Map).
    address constant OAM = 0x...;       // OnchainActionManager proxy on testnet
    address constant VA = 0x...;        // VerifiableApp proxy on testnet
    address constant TOKEN = 0x...;     // Real testnet token (not a mock)
    address constant VICTIM = 0x...;    // Real holder read from live state

    address attacker = makeAddr("attacker"); // Test-local identity, funded via live testnet tx or vm.deal

    function setUp() public {
        // Fork the LIVE TESTNET at HEAD (no block pin unless cooldown/threshold requires it).
        vm.createSelectFork(vm.envString("TESTNET_RPC")); // e.g. Derive Sepolia
        // Read real config/state from the live testnet deployment.
    }

    function test_exploit() public {
        uint256 attackerBefore = IERC20(TOKEN).balanceOf(attacker);
        uint256 victimBefore = IERC20(TOKEN).balanceOf(VICTIM);

        // Fund attacker on the live testnet (real tx or vm.deal as starting capital).
        vm.deal(attacker, 100 ether);
        vm.prank(attacker);
        // ... real entry-point call path against the live testnet deployment ...

        uint256 attackerAfter = IERC20(TOKEN).balanceOf(attacker);
        uint256 victimAfter = IERC20(TOKEN).balanceOf(VICTIM);

        // Assert exact net profit/loss (operator rule 3: attacker net profit or gtfo).
        assertGt(attackerAfter - attackerBefore, 0, "attacker must profit");
        assertLt(victimAfter, victimBefore, "victim must lose");
        emit log_named_uint("attacker profit", attackerAfter - attackerBefore);
        emit log_named_uint("victim loss", victimBefore - victimAfter);
    }
}
```

**Tier 2 (HEAD fork of production)** is the same shape but `vm.createSelectFork(vm.envString("MAINNET_RPC"))` with no block pin (or pinned only for cooldowns/thresholds), and real mainnet addresses.

**Tier 3 (project test suite)** is the project's own tests, only if they faithfully mirror deployed state.

**Zero-mock rule:** every address above must be a real deployed contract on the live testnet or fork — no mock contracts, no `vm.mockCall`, no stub harnesses, no fabricated structs through a gate.

## Accepted-state consequence, time and reachability rules

- **Accepted-state consequence:** off-chain API responses, sequencer error fields, logs, hashes, and bare reverts are supporting evidence only. For freeze/insolvency/theft, show on-chain accepted-state outcome: `submitBatch` tx / `WithdrawalPaid` event / withdrawal accepted state never pays / unconsumable accumulator / vault state cannot reconcile / real balance loss.
- **Time-qualified impacts:** if the impact row says `>=24h`, `>=7d`, `>=14d`, or `permanent`, include a duration ledger — start timestamp/block, continuous observed duration, code-proven retry/fallback bound, recovery/owner/upgrade paths, elapsed vs threshold. Don't present 25 minutes of failure as a 7-day freeze; if threshold not yet reached, prove from code no retry/skip/recovery bound or wait and return. Account for program exclusions (e.g. transaction that fails once and succeeds on retry out of scope).
- **Production reachability & units:** for numeric caps/overflow thresholds, show raw vs whole vs protocol-scaled units (e.g. `10^(12-decimals)`), live listed asset supply/config at fork block, max reachable value, threshold, ratio. Open-mint testnet token or testnet-only params are not a mainnet trigger; use listed mainnet-parameter asset/path.
- **Documented acceptance:** quote exact NatSpec/README/known-issue/prior-audit text if it marks the edge case accepted/expected/known; explain why assumption fails or reframe. `_pullAssetFunds` NatSpec in Derive v3 marks the <12-dec cap/queue block "Accepted".
- **Isolated proof environment:** prefer local fork/private deployment; avoid stalling shared live testnet queue or flooding other users (may violate testnet rules). Live testnet witness is supplement; reproduce harm on isolated/replayed state.
- **HOLD gate:** do not start Studio Review/submit while reachability, duration, impact-mapping, or accepted-design caveats remain open.

## Fork / environment / artifact checklist

- Chain, fork block, commit/tag, deployed addresses (proxy + implementation), real config/roles/state reads.
- If claim is about live proxy: call/read that proxy on the fork (e.g. stored revision/initializer slot, consumed indices, role getters); include deployment/upgrade tx reference where relevant.
- Exact command (`forge test --match-path ... --fork-url ... -vvv`), remappings/version pins, environment variable names (no secrets), pasted output matching report numbers.
- Full repo or secret Gist link (not missing referenced files); no local `/tmp` paths; no attachments/comments unless program allows.
- Program-specific extras: release tag/commit requirement, local devnet/4-node cluster, `poc.json`, fix suggestion, no-unit-test rules, DoS permission.
- Accepted-state consequence (not API-only), time-qualified duration proof if relevant, production-parameter reachability/units table, documented-acceptance quote/rebuttal, isolated environment with no shared-queue side effects.
- Check the program's PoC requirement per severity (`get_program_scope`) — some require all severities, some Medium+ only, and some add fix suggestions.
