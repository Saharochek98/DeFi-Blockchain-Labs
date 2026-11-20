# HW04 — Solutions: DeFi Lending and AMMs

## Problem 1 — Liquidation price

Debt at origination:

$$D = \beta (100p_0) = 0.75\cdot 100\cdot 2000 = 150{,}000\ \mathrm{USDC}.$$

At liquidation, `D = l(100 p_liq)`. Therefore,

$$p_{\mathrm{liq}}=\frac{150{,}000}{0.8\cdot100}=\boxed{1{,}875\ \mathrm{USDC/ETH}}.$$

## Problem 2 — Doubling ETH price exposure

1. Deposit 1 ETH as collateral.
2. Borrow USDC, buy more ETH, and deposit the purchased ETH.
3. Repeat until there are 2 ETH in collateral and debt equal to `p` USDC.

The resulting initial LTV is `p/(2p)=1/2`, so the position requires `β ≥ 1/2`.

At a subsequent ETH price `q`, equity is

$$E(q)=2q-p.$$

At liquidation, `p=2l p_liq`, so

$$\boxed{p_{\mathrm{liq}}=\frac{p}{2l}}.$$

For `β = 1/2`, the iterative borrowing process reaches the target only in the limit; temporary financing may be needed for a direct position. Interest and fees are ignored.

## Problem 3 — Uniswap V2 impermanent loss

Let `X` and `Y` denote ETH and USDC reserves:

$$X_0Y_0=X_1Y_1=K,\qquad p_i=\frac{Y_i}{X_i},\qquad \gamma=\frac{p_1}{p_0}.$$

After the price move,

$$X_1=\sqrt{\frac{K}{p_1}}=\frac{X_0}{\sqrt\gamma},\qquad Y_1=\sqrt{Kp_1}=Y_0\sqrt\gamma.$$

Since `p₀X₀ = Y₀`,

$$V_{\mathrm{LP}}=p_1X_1+Y_1=2Y_0\sqrt\gamma,$$

$$V_{\mathrm{hold}}=p_1X_0+Y_0=Y_0(1+\gamma).$$

Hence, excluding fees,

$$\boxed{IL(\gamma)=\frac{2\sqrt\gamma}{1+\gamma}-1}.$$

## Problem 4 — Pool size for a 100 ETH swap

With `p₀ = Y₀/X₀ = 2000`, after 100 ETH enters the pool (without fees):

$$X_1=X_0+100,\qquad Y_1=\frac{X_0Y_0}{X_0+100}.$$

For the **final spot price** `p₁ = Y₁/X₁`,

$$\frac{p_1}{p_0}=\left(\frac{X_0}{X_0+100}\right)^2.$$

Requiring `(p₀-p₁)/p₀ < 0.001` gives

$$\left(\frac{X_0}{X_0+100}\right)^2>0.999,$$

$$\boxed{X_0>\frac{100\sqrt{0.999}}{1-\sqrt{0.999}}\approx199{,}849.99\ \mathrm{ETH}}.$$

Therefore,

$$\boxed{Y_0=2000X_0>399{,}699{,}975\ \mathrm{USDC}\quad\text{(approximately)}}.$$

## Problem 5 — Uniswap V3 position value

For liquidity `L` and price interval `p_l < p_h`, the token quantities are

$$
X(p)=\begin{cases}
L\left(\frac{1}{\sqrt{p_l}}-\frac{1}{\sqrt{p_h}}\right),&p\le p_l,\\
L\left(\frac{1}{\sqrt p}-\frac{1}{\sqrt{p_h}}\right),&p_l<p<p_h,\\
0,&p\ge p_h,
\end{cases}
$$

$$
Y(p)=\begin{cases}
0,&p\le p_l,\\
L(\sqrt p-\sqrt{p_l}),&p_l<p<p_h,\\
L(\sqrt{p_h}-\sqrt{p_l}),&p\ge p_h.
\end{cases}
$$

Since `V(p)=pX(p)+Y(p)`, the position value in USDC is

$$
\boxed{
V(p)=\begin{cases}
Lp\left(\frac{1}{\sqrt{p_l}}-\frac{1}{\sqrt{p_h}}\right),&p\le p_l,\\
L\left(2\sqrt p-\frac{p}{\sqrt{p_h}}-\sqrt{p_l}\right),&p_l<p<p_h,\\
L(\sqrt{p_h}-\sqrt{p_l}),&p\ge p_h.
\end{cases}}
$$

Trading fees are excluded.
