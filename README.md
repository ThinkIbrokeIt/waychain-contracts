# WayChain Contracts — ⚠️ LEGACY / SUPERSEDED

> **This repository is LEGACY and SUPERSEDED. Do not treat it as "the contracts for the WayChain precompiles."**

These Solidity contracts were the original **PulseChain-era** implementations of
WayChain's protocol components. They are **no longer the canonical
implementation** of anything on WayChain.

## What is canonical now?

WayChain's protocol is implemented **natively in Go** as **EVM precompiles**
in [`waychain-consensus`](https://github.com/ThinkIbrokeIt/waychain-consensus)
under `evm/`. All **27 precompiles (0x0C–0x26)** are live Go code there —
including the token precompiles (1WAY, TaskRegistry, SWAY, SwapRoute,
TemplateRegistry). **There is no 1:1 Solidity contract per precompile**;
the Go precompile *is* the contract.

| Layer | Source of truth |
|--------|----------------|
| Protocol logic | `waychain-consensus/evm/` (Go precompiles) |
| Client/node | `waychain-client` |
| Frontend story | `waychain-site` |
| Mobile wallet | `waychain-mobile` |
| **These Solidity contracts** | **Reference / audit trail only** |

## Why this repo still exists

- Cross-chain attestation compatibility
- Readable, commented reference for what the Go precompiles implement
- Historical record

## ⚠️ Critical: selector mismatch

WayChain's native EVM uses **SHA256** for ABI selectors. These Solidity
contracts use **keccak256** (standard EVM). They will **NOT** work directly
on WayChain mainnet without adapting all selectors to SHA256.

**Do NOT** deploy these `.sol` files on WayChain expecting them to function.
See `AGENTS.md` for the full breakdown.

## Build (for reference only)

```bash
forge build          # Foundry (recommended)
npx hardhat compile  # Hardhat alternative
```
