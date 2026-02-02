# Lending Pools (Layer 2)

Lending Pools (Tranche Vaults) are the core engines of the protocol, responsible for capital formation, risk slicing, and interest rate management.

## Dual-Tranche Accounting

EcoYield Lending Pools utilize a modified ERC-4626 standard to enable dual-tranche (Senior/Junior) risk slicing:

### 1. Junior Tranche (Equity)
*   **Target:** Public investors and Deal Sponsors.
*   **Risk:** First-loss capital. If a default occurs, this capital is slashed first to protect senior lenders.
*   **Yield:** Leveraged. Junior lenders receive the "excess" yield after the senior fixed rate is paid.
*   **Skin in the Game:** Deal Sponsors are required to hold a portion of this tranche as a **Sponsor Bond**.

### 2. Senior Tranche (Debt)
*   **Target:** **ecoUSD** (The Aggregator) and institutional partners.
*   **Risk:** Protected capital. This tranche is only drawn upon after the Junior Tranche is fully depleted.
*   **Yield:** Fixed or low-volatility rate.
*   **Safety:** Priority in the repayment waterfall.

## Interval Queue System (Epochs)

To bridge the liquidity gap between 24/7 DeFi markets and 5-10 year physical assets, the pools implement an **Interval Queue System**:
*   **90-Day Epochs:** Withdrawals are processed in quarterly batches (epochs).
*   **Matching:** This allows the protocol to match the duration of its liabilities (lender deposits) with the duration of its assets (loan repayments).
*   **Bank Run Prevention:** By limiting instant withdrawals, the protocol ensures it never has to engage in "fire sales" of physical collateral to meet liquidity needs.

## The Interest Rate "Kink"

Each pool uses a two-stage linear curve to manage utilization:
*   **Utilization < 80%:** Low, stable interest rates to encourage borrowing.
*   **Utilization > 80%:** A sharp "kink" in the curve causes rates to spike, encouraging lenders to deposit more or borrowers to repay.
*   **Utilization > 85%:** A borrowing freeze is automatically triggered until liquidity is restored.

## Roadmap
*   **V1 Launch:** Fixed-term Lending Pools with manual tranche balancing.
*   **V2 Upgrade:** Dynamic tranche balancing and automated Interval Queue processing.