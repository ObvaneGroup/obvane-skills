# Native exploitation patterns (from 4,778 real Immunefi competition PoCs)

Source: a reports.immunefi.com mirror — 4,778 reports across 60 Immunefi audit competitions. This is what top researchers actually shipped. The goal: **exploitation as native as possible — zero mocks, one simple command that prints attacker profit.**

## Tooling reality (how they actually executed)

| Tool / idiom | Files | Verdict |
|---|---|---|
| `forge test --match*` (match-path/test) | ~1,000+ | **Native default.** Foundry is the language of Immunefi PoCs. |
| `vm.createSelectFork(rpc, block)` inside the test | 80+ explicit, forks of sepolia (610) / mainnet (565) / testnet (276) everywhere | **Fork inside the test**, not via CLI `--fork-url` (that literal flag is ~0 files). |
| `vm.snapshotState` / `vm.revertToState` (ATTACK/CONTROL) | ~396 / ~392 | **Canonical profit proof.** |
| `vm.prank` / `vm.startPrank` | 1,229 / 1,087 | Ubiquitous — but only on identities read live (see zero-mock rule). |
| `vm.warp` | 987 | Time-qualified impacts. |
| `vm.deal` | 205 | Starting funds only. |
| `assertEq` / `assertGt` / `assertTrue` | 1,317 / 835 / 608 | Exact-delta assertions are the norm. |
| `console.log` / `emit log_named_uint` | 964 / 321 | Log the exact profit numbers. |
| Hardhat (`npx hardhat test`) | ~248 | Minority. Acceptable, chai `expect(...).to.equal(...)`, one command `npx hardhat test test/X.poc.js`. |
| `anvil --fork` | 103 | Local fork node for live-style testing. |
| `cast send` / `cast call` / `forge create` | 53 / 58 / 7 | Live-testnet deployment testing (e.g. Plume testnet), `--rpc-url --private-key`. |
| `vm.mockCall` | 84 | **Rare.** Mocks of in-scope logic are the exception, not the rule. |

**Takeaway:** Foundry + fork-of-live-network + real addresses + ATTACK/CONTROL delta + `assertGt` on the attacker's delta, run with one `forge test` command. That is the native shape.

## The one-liner command rule

The reproduction must collapse to a **single simple command that prints attacker profit**. The reviewer runs one command and sees `[PASS]` plus the logged attacker/victim deltas and the `assertGt` that proves profit.

```sh
forge test --match-test test_exploit -vv          # single test, verbose profit logs
forge test --match-path test/poc/X.t.sol -vv      # single file
forge test -vv                                    # whole PoC file
npx hardhat test test/X.poc.js                    # Hardhat minority equivalent
```

If proving profit takes a multi-step ritual (deploy helper contracts, run N scripts, pipe logs), it is not native — fold it into one `forge test` invocation whose assertions and logs *are* the proof.

## Canonical native PoC skeleton (Foundry, fork of live network, zero mocks)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.28;
import {Test} from "forge-std/Test.sol";
import {console2} from "forge-std/console2.sol";

contract ExploitTest is Test {
    // REAL deployed addresses on the forked network — constants, never mocks.
    IExecutor internal constant EXECUTOR = IExecutor(0x00000000005aD9ce1f5035FD62CA96CEf16AdAAF);
    IERC20    internal constant TOKEN  = IERC20(0x768F42455A2D082E23ceeF7d51e5787C82d67a39);
    address   internal constant VICTIM = 0x...;          // real holder read from fork state

    address internal attacker = makeAddr("attacker");     // test-local identity is fine
    address internal owner    = makeAddr("owner");

    function setUp() external {
        // Fork the LIVE network inside the test, pinned to a block. Not CLI --fork-url.
        vm.createSelectFork("https://sepolia.gateway.tenderly.co", 11_696_721);
        // Read real config/state; fund the actor under test if needed (starting funds, not profit).
        deal(address(TOKEN), address(EXECUTOR), 400_000_000, true);
    }

    function test_exploit() external {
        uint256 atkBefore = TOKEN.balanceOf(attacker);
        uint256 vicBefore = TOKEN.balanceOf(VICTIM);

        // Real entry point, real actor. vm.prank only on an identity resolved live.
        vm.prank(owner);
        EXECUTOR.doSometing();

        int256 attackerDelta = int256(TOKEN.balanceOf(attacker)) - int256(atkBefore);
        int256 victimDelta   = int256(TOKEN.balanceOf(VICTIM))   - int256(vicBefore);

        console2.log("ATTACK attacker delta", attackerDelta);
        console2.log("ATTACK victim delta",   victimDelta);

        // Profit is the assertion, in native units (atoms/wei).
        assertGt(attackerDelta, 0, "attacker profits");
        assertLt(victimDelta, 0, "victim loses");
    }
}
```

```sh
forge test --match-test test_exploit -vv
```

## ATTACK vs CONTROL — the canonical profit proof

The strongest native PoCs run the **same flow twice** — once with the bug (ATTACK), once without (CONTROL) — and assert the attacker profits only under ATTACK. Use `vm.snapshotState()`/`vm.revertToState()` (396 files) or a control helper:

```solidity
uint256 branch = vm.snapshotState();
Outcome memory attack  = _runCycle(true);            // with the bug
assertTrue(vm.revertToState(branch));
Outcome memory control = _runCycle(false);           // identical flow, no bug

console2.log("ATTACK attacker delta",  attack.attackerDelta);
console2.log("CONTROL attacker delta", control.attackerDelta);

assertGt(attack.attackerDelta, 0,  "profitable with the bug");
assertLt(control.attackerDelta, 0, "identical round trip loses without it");
assertGt(attack.attackerDelta - control.attackerDelta, 4_000e6, "the bug transfers material value");
```

This is what makes `attack_achieves` and `poc_demonstrates` high: the delta **is** the causal proof, not a narrative claim.

## Zero mocks, native state

- **Real deployed addresses as `internal constant`** (162 files do this explicitly). Read the live proxy/impl/tokens/roles from the fork.
- **Mock only genuinely out-of-scope external dependencies**, and declare them — e.g. plether 98332 substitutes "only out-of-scope Pyth and a local ArbSys block-number shim," everything else is the real deployed protocol. Mocking the in-scope contracts, the entry gate, the oracle quote, or the profit accounting is what invalidates a report.
- `makeAddr("attacker")` / `makeAddr("owner")` identities are fine; `vm.prank` them **only after** resolving the real gate holder live (`owner()`, `allowedOutboxes()`, Safe owners) and stating the acquisition path.
- `vm.deal` seeds starting funds — never count a `deal`ed balance as profit; assert the delta against the victim/pool, not the dealt balance.

## Prove it is repeatable / drainable (max offense)

Top PoCs show the attack is not a one-off: multiple cycles (`test_twoConsecutiveCyclesRemainProfitable`), repeated fresh nonces (`test_repeatsAcrossFreshIntentNonces`), or draining the target to near zero (`assertLt(USDC.balanceOf(hca), 1_500_000)`). Max offense on a live-testnet fork is fine and scores higher.

## Exact-delta / no-self-mint discipline

- Assert `recipientGain == victimLoss` on real balances so the credit is a real transfer, not a phantom mint or test self-fund.
- Log exact atoms/wei (`emit log_named_uint` / `console2.log`); the logged numbers must match the report narrative.
- For value-bearing entries assert `attackerOutflow == quote` and zero refund, so profit is the retained value, not a mint.

## Hardhat minority (when you must)

~248 files use Hardhat. It is acceptable when the project's native tooling is Hardhat or the chain/infra fits it: chai `expect(await token.balanceOf(a)).to.equal(...)`, `ethers.parseEther/parseUnits`, run with `npx hardhat test test/X.poc.js`. Still fork the live network, still use real addresses, still prove the attacker delta.

## Live-testnet deployment testing (cast/anvil)

When the bug only manifests against a live deployment (gas limits, real sequencer/prover, real RPC), researchers deploy and transact directly: `forge create ... --rpc-url $RPC --private-key $PK`, then `cast send <addr> 'fn(...)' --rpc-url $RPC --private-key $PK`, and `cast call <addr> 'fn()' --rpc-url $RPC` to read back state. `anvil --fork-url <rpc>` gives a local node for the same. Use this when a fork test cannot reproduce the real-network condition; otherwise prefer the one-command `forge test` shape.
