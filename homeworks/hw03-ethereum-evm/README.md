# HW03 — Ethereum and EVM

Exercises in low-level Ethereum Virtual Machine programming and on-chain interaction in the **Sepolia testnet**.

## Tasks and results

1. **EVM opcodes:** Read a count `N` and `N` 32-byte integers from calldata; validate the input; compute the signed average with `SDIV`; and return a 32-byte result. The opcode listing is in [solution.txt](solution.txt).
2. **Sepolia transaction:** Obtain test ETH from a faucet and send a transfer to a colleague using MetaMask.
3. **Contract interaction:** Execute and verify a transaction on Sepolia.
4. **ERC-20 token:** Mint test tokens (`TATI`) and verify the transaction.

## On-chain references

- [Sepolia wallet](https://sepolia.etherscan.io/address/0xda3287CFcC45560B12afdA549B435BbC3c0044cF)
- [Faucet transaction](https://sepolia.etherscan.io/tx/0x4c9482bfa64242754d160c98b30fbb7d3010714bff5288ecfaace71943065cd0)
- [Transfer transaction](https://sepolia.etherscan.io/tx/0xeb3be41897adf03aae979590dda4a7599804b48061fd41dcb67f0264364cbc70)
- [Task 3 transaction](https://sepolia.etherscan.io/tx/0xbc6da215e098c8d8096e1c23ee9dfec0ffdc9a84f9cd0fe6128eda75ef1becb5)
- [TATI token mint transaction](https://sepolia.etherscan.io/tx/0xc3c99fe8b0323db3b236e7cb79f4e4d7901be8834da2e454f4f77f131210ee68)

These are historical transaction references, not a live verification of transaction status.

## EVM solution

[View the exact submitted opcode listing](solution.txt). The program checks calldata size and `N`, iterates over the input words, accumulates the sum in memory, uses signed division, and returns the result or reverts on invalid input.

*Network: Ethereum Sepolia (testnet). No private keys or seed phrases are included.*
