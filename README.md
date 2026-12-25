# Ethernaut — NotOptimisticPortal (Level 41)

- **Level / factory address (Sepolia):** `0x488748B25625422E83dE55dca8338319A6667b7c`
- **Author:** Draiakoo
- **Win condition:** `NotOptimisticPortal.totalSupply() > 0`

## Level description

This portal relies on a complex chain of cryptographic proofs to verify cross-chain messages. It claims to be secure against invalid state transitions, but the gap between verification and execution might be wider than it looks.

Can you manage to mint some tokens for your wallet?

Things that might help:

- Understanding Function Selectors.
- The Checks-Effects-Interactions (CEI) pattern.
- Merkle Patricia Tries and RLP encoding.

Tips:

- Sometimes the data you verify isn't exactly the same data you execute.
- If a hash cycle seems impossible to solve, look for a way to break the loop.

## Project layout

```
src/levels/NotOptimisticPortal.sol          # the level (verbatim)
src/levels/NotOptimisticPortalFactory.sol   # Ethernaut factory (verbatim)
src/levels/base/Level.sol                    # Ethernaut base (verbatim)
src/helpers/lib/{rlp,trie,utils}/            # Optimism-style RLP / Merkle-Patricia helpers (verbatim)
exploit/                                      # your exploit contract(s)
script/                                       # forge broadcast script(s)
test/                                         # local solve test
NOTES.md                                      # recon scratchpad
```

## Dependencies / remappings

- `@openzeppelin/contracts/` → `lib/openzeppelin-contracts-v5.4.0/contracts/` (portal: ERC20 + `utils/ReentrancyGuard`)
- `openzeppelin-contracts-08/` → `lib/openzeppelin-contracts-v4.6.0/contracts/` (base `Level` uses v4 `Ownable`)
- `forge-std/` → `lib/forge-std/src/`

`foundry.toml` pins `evm_version = "prague"`.

## Workflow

```bash
forge build
forge test

# create an on-chain instance (writes INSTANCE_ADDRESS into .env)
cp .env.example .env   # if needed; set RPC_URL
./get_instance.sh
```

Signing uses the Foundry keystore account `TestAccount` — no private key in `.env`.

## Gas gotcha

Foundry's local revm under-estimates gas badly vs live Sepolia; broadcasts sized
off that estimate can OOG (`gasUsed == gasLimit`) even though simulation passes.
Use explicit `--gas-limit` with headroom (or a large `--gas-estimate-multiplier`),
and `--start-fresh` when re-running a failed broadcast. See the shared memory note.
