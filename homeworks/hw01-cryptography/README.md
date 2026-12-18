# HW1 — Cryptography

**Status:** Revised following instructor feedback; resubmission review pending.

The assignment covers:

1. Bitcoin private-key collision probability: theoretical estimate and experiments on reduced elliptic-curve groups.
2. Custom educational hash function: determinism, speed, avalanche, uniformity, chi-squared test, collisions and bit balance.
3. Merkle membership proof: generating and verifying an inclusion proof.

**Files:** [Revised solution notebook](solution.ipynb) · [Instructor assignment (Markdown transcription)](assignment.md). The notebook retains its saved outputs. Some cryptographic computations require a **SageMath** kernel.

> Do not use the experimental hash function to secure real assets.

## Revision after feedback

- Task 2: seven numerical benchmark results, a stated chi-square null hypothesis and p-value, exact one-bit input changes, a comparison table, and a concrete padding collision demonstrating why the original custom hash is not secure.
- Task 3: saved regression tests for all four leaves, three- and five-leaf trees, the exact tx2 proof, absent transactions and tampering with the transaction or proof.

For the added tests, use Python 3.10+ with `pandas` and `scipy` (the original figures also use `matplotlib` and `tqdm`). The original SageMath curve search is separate; the added benchmark and Merkle tests have saved outputs and can be rerun with ordinary Python after running the corresponding imports and definitions.
