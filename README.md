# DeFi & Blockchain Labs

Educational assignments and experiments in cryptography, blockchain protocols, Ethereum, and decentralized finance. The repository combines Python/Jupyter experiments, EVM exercises, testnet transactions, and mathematical derivations for DeFi protocols.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)

## Homeworks

| Homework | Topic | Contents |
|---|---|---|
| [HW01 — Cryptography](homeworks/hw01-cryptography/) | Bitcoin keys, hashing, Merkle trees | Collision probabilities, Monte Carlo experiments, custom hashing, Merkle membership proofs |
| [HW02 — Proof of Work](homeworks/hw02-proof-of-work/) | Blockchain mining | Nonce search, mining difficulty, simulated miners, hash-rate experiments |
| [HW03 — Ethereum and EVM](homeworks/hw03-ethereum-evm/) | EVM opcodes and Sepolia | Assembly-level average computation, testnet transfers and contract/token interactions |
| [HW04 — DeFi Lending and AMMs](homeworks/hw04-defi-lending-amms/) | Lending, liquidations, Uniswap V2/V3 | Liquidation thresholds, leveraged ETH exposure, impermanent loss, slippage, concentrated-liquidity valuation |

## HW01 — Cryptography

Study Bitcoin private-key collision probabilities using theoretical estimates and smaller elliptic-curve groups, and test hash-function properties and Merkle membership proofs.

[Notebook](homeworks/hw01-cryptography/solution.ipynb) · [Assignment](homeworks/hw01-cryptography/assignment.md) · [Notes](homeworks/hw01-cryptography/README.md)

![Merkle proof for tx2](assets/merkle-proof.svg)

*Merkle membership verification with sibling hashes.*

## HW02 — Proof of Work

Simulate nonce searches and compare miners with different hash rates and difficulty settings. With an idealized target of `d` leading hexadecimal zeroes, each attempt succeeds with probability `16^(-d)`, giving an expected `16^d` attempts.

[Notebook](homeworks/hw02-proof-of-work/solution.ipynb) · [Notes](homeworks/hw02-proof-of-work/README.md)

The mining examples use the third-party [BlockchainExample](https://github.com/0xBoringWozniak/BlockchainExample) project.

## HW03 — Ethereum and EVM

Implement calldata validation and a signed integer average using EVM opcodes, then work with the Ethereum Sepolia test network: receiving test ETH, sending a transfer, interacting with a smart contract, and minting a test ERC-20 token.

[EVM opcode solution](homeworks/hw03-ethereum-evm/solution.txt) · [Task descriptions and transaction links](homeworks/hw03-ethereum-evm/README.md)

## HW04 — DeFi Lending and AMMs

Derive lending-market liquidation prices and leveraged ETH exposure; study the Uniswap V2 constant-product AMM, impermanent loss and trade slippage; and derive the piecewise value of a concentrated-liquidity position in Uniswap V3.

[Mathematical solutions](homeworks/hw04-defi-lending-amms/solution.md) · [Assignment](homeworks/hw04-defi-lending-amms/assignment.md)

## Repository structure

```text
homeworks/
├── hw01-cryptography/        # Notebook, assignment and notes
├── hw02-proof-of-work/       # Notebook and notes
├── hw03-ethereum-evm/        # EVM opcode source and testnet evidence
└── hw04-defi-lending-amms/   # Problem statements and math solutions
```

## Tools and concepts

Python · Jupyter · SageMath · Probability & statistics · Monte Carlo · Hash functions · Merkle trees · Bitcoin · Proof of Work · Ethereum · EVM · Sepolia · ERC-20 · Lending markets · Uniswap V2/V3

## Reproducibility

HW01 and HW02 use Jupyter notebooks; some HW01 cells require SageMath, and HW02 relies on the linked third-party blockchain implementation. HW03 includes EVM opcode source and transaction references on the Sepolia testnet. HW04 contains analytical derivations and does not require code execution. All on-chain activity in HW03 is on a test network.
