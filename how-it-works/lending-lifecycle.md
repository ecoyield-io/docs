# Lending Lifecycle

Every loan within the EcoYield protocol follows a standardized lifecycle designed to minimize risk and maximize capital efficiency.

## 1. Origination & "Skin in the Game"

To eliminate adverse selection and ensure high-quality deal flow, the protocol relies on **Sponsor Staking**:
*   **The Proposal:** A Deal Sponsor proposes a new lending pool for a specific asset.
*   **The Sponsor Bond:** The Sponsor must deposit a percentage of the total loan value (the "Sponsor Bond") into the Junior Tranche.
*   **Lock-Up:** This capital is locked for the duration of the loan. In the event of a default, the Sponsor's capital is the first to be slashed.

## 2. Funding & Capital Formation

Once the Sponsor Bond is in place, the pool opens for public capital:
*   **Junior Tranche:** Public lenders deposit capital, taking on higher risk for higher potential yield.
*   **Senior Tranche:** Once the Junior buffer is sufficient, **ecoUSD** (the Senior Aggregator) fills the senior portion of the loan.

## 3. Servicing & Flow of Funds

The Loan Manager acts as the "Smart Wallet" for the SPV, managing the flow of funds:
*   **Revenue Generation:** The Real-World Asset (e.g., Solar Inverters, GPU Farms) generates fiat revenue.
*   **On-Chain Repayment:** The Borrower converts this revenue to USDC and calls the `repay()` function on the Loan Manager.
*   **Push Accounting:** The Loan Manager updates the pool's global index and calculates local solvency to ensure the loan remains healthy.

## 4. Liquidation (Two-Tier System)

If a loan's Health Factor drops below 1.0, the protocol triggers a two-tier resolution process:

### Tier 1: Market Liquidation
*   **Actor:** Public Keepers and Liquidators.
*   **Action:** Liquidators pay off 100% of the outstanding debt to seize the collateral (SPV shares). This ensures the Senior Tranche is kept whole by the market.

### Tier 2: Toxic Asset Resolution
*   **Trigger:** If a default lasts >30 days and the market fails to clear the debt.
*   **Actor:** The Backstop DAO.
*   **Action:** The DAO slashes the **Sponsor Bond**. The DAO then acquires the asset at a deep discount. The protocol writes off the remaining bad debt, with Junior Lenders taking the loss while Senior Lenders (ecoUSD) remain protected by the waterfall.

## Impact & Metrics

The success of the protocol is measured by:
*   **Senior/Junior Ratio:** The health of the risk-buffer in each pool.
*   **Default Rate:** The effectiveness of the Sponsor Bond and IoT Oracle verification.
*   **Utilization:** The efficiency of capital deployment from ecoUSD into Lending Pools.