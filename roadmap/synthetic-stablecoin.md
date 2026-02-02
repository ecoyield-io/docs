# ecoUSD: The Senior Aggregator (Layer 1)

**ecoUSD** is the protocol's universal senior lending asset, designed to provide institutional investors with a safe, yield-bearing stablecoin backed by a diversified portfolio of private credit.

## ERC-4626 "Fund of Funds"

Technically, ecoUSD is an ERC-4626 vault that acts as a **"Fund of Funds"**:
*   **Aggregation:** It collects stablecoin deposits (USDC/USDT) from passive lenders.
*   **Deployment:** It automatically allocates this capital across the **Senior Tranches** of multiple whitelisted Lending Pools.
*   **Diversification:** By spreading capital across dozens of different Loan Managers (Solar, GPU, Real Estate), ecoUSD minimizes the impact of any single project failure.

## The Liquid Buffer (T-Bills)

To provide a better UX than the 90-day epoch system of individual pools, ecoUSD maintains a **Liquid Buffer**:
*   **Target:** 10-20% of the total TVL.
*   **Composition:** Held in highly liquid on-chain assets, such as Tokenized T-Bills or high-liquidity Aave/Compound positions.
*   **Purpose:** This buffer allows for near-instant withdrawals for ecoUSD holders, even while the underlying loans are in long-term infrastructure.

## Senior Priority & Protection

ecoUSD holders benefit from the protocol's multi-layered safety net:
1.  **Junior Buffer:** Every loan has a 20-25% Junior/Sponsor equity buffer that must be lost before ecoUSD is affected.
2.  **Sponsor Bond:** The Deal Sponsor's capital is slashed first in a default.
3.  **Waterfall Priority:** ecoUSD is paid first in every repayment cycle.
4.  **Backstop DAO:** In extreme cases, the DAO can re-collateralize the senior vault using the $EYE treasury.

## Use Cases
*   **Passive Yield:** Investors seeking stable returns without needing to manage individual loan risk.
*   **Collateral:** ecoUSD can be used as high-quality collateral in other DeFi protocols.
*   **Institutional Gateway:** Provides a familiar, low-risk entry point for traditional finance into the RWA ecosystem.