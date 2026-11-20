# HW04 — Blockchain and Cryptocurrencies: Problem Set

## Problem 1
A lending pool allows depositing ETH and borrowing USDC. Deposit 100 ETH at 2,000 USDC/ETH, with liquidation threshold `l = 0.8` and borrowing LTV `β = 0.75`. Find the liquidation price.

## Problem 2
Starting from 1 ETH, explain how to double exposure to the ETH dollar price through a lending market. The current ETH price is `p`, liquidation threshold is `l` and maximum LTV is `β`. Describe the steps and calculate the liquidation price, ignoring stablecoin price changes and negligible swap fees.

## Problem 3
Derive impermanent loss in a standard Uniswap V2 constant-product pool `XY = K`, using `γ = p₁/p₀`.

## Problem 4
For a Uniswap V2 ETH/USDC pool initially priced at 2,000 USDC/ETH, a trader swaps 100 ETH for USDC. Determine pool reserves so that the price slippage (relative change in pool price) remains below 0.1%.

## Problem 5
Derive the value of a Uniswap V3 liquidity provider position as a function of price `p` given concentrated-liquidity range `[p_l, p_h]`, liquidity `L`, and no other liquidity providers within the range.

*Condensed transcription of the supplied problem set; see the original PDF for the exact wording.*
