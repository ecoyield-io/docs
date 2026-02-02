---
icon: arrow-progress
---

# Step-by-Step Flow

From origination → capital formation → deployment → waterfall distribution.

EcoYield standardizes the private credit lifecycle on-chain:

## 1. Sponsor Staking (Origination)

* A **Deal Sponsor** (e.g., an infrastructure developer) proposes a new lending pool for a specific asset (Solar farm, GPU cluster).
* To ensure "Skin in the Game," the Sponsor must deposit a **Sponsor Bond** into the Junior Tranche. This capital is locked and acts as the first-loss buffer.

## 2. Deal Proposal & Verification

* The proposal includes technical specs, legal documentation for the SPV, and a Discounted Cash Flow (DCF) valuation.
* Valuations are validated by whitelisted auditors and integrated with **IoT Oracles** for ongoing verification.

## 3. Capital Formation (Junior & Senior Tranches)

* **Junior Tranche (Public):** Opens for deposits from public investors seeking leveraged, high-yield returns.
* **Senior Tranche (ecoUSD):** Once the Senior-to-Junior ratio is healthy (e.g., 4:1), **ecoUSD** (the universal senior lender) deploys capital into the Senior Tranche.

## 4. Deployment via Loan Manager

* Capital is deployed to the borrower's SPV via a unique **Loan Manager** contract (a single-tenant clone).
* The Loan Manager holds the tokenized collateral (ERC-3643 shares of the SPV) and manages the specific Debt/LTV.

## 5. Revenue Generation & Repayment

* The physical asset generates revenue (e.g., GPU leasing or energy sales).
* The borrower converts fiat revenue to USDC and calls `repay()` on the Loan Manager.

## 6. Waterfall Distribution

Repayments flow through the "On-Chain CLO" waterfall:
1.  **Priority 1:** Pay Senior Interest (to ecoUSD holders).
2.  **Priority 2:** Fill Junior Interest (to public lenders/Sponsors).
3.  **Priority 3:** Reduce Principal.

## Why This Matters

This architecture ensures institutional-grade safety for senior lenders while providing high-yield opportunities for junior lenders, all while eliminating the manual overhead of traditional structured finance.