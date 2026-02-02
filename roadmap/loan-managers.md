# Loan Managers (Layer 3)

The **Loan Manager** is the foundational unit of the EcoYield protocol, acting as the isolated interface between the blockchain and the real-world borrower.

## Single-Tenant Isolation

Unlike traditional lending protocols that aggregate all collateral into a single pool, EcoYield uses **Single-Tenant Clones**:
*   **Unique Contract:** Every borrower (or project) gets its own deployed Loan Manager contract.
*   **Risk Isolation:** A default in one Loan Manager cannot directly affect the collateral or solvency of another.
*   **Customization:** Loan Managers can be configured with specific LTV limits, interest rate kinks, and liquidation thresholds tailored to the underlying asset class.

## Push Accounting

To maintain efficiency and security, Loan Managers utilize **Push Accounting**:
*   **Local Calculation:** Instead of the central pool constantly checking every loan, the Loan Manager calculates its own health factor and solvency locally.
*   **Global Index Sync:** When a repayment is made, the Loan Manager "pushes" the updated data and capital to the Tranche Vault, syncing with the global interest index.
*   **Reduced Gas:** This minimizes the computational burden on the central protocol, allowing it to scale to thousands of active loans.

## Smart SPV Wallet

The Loan Manager acts as the "Smart Wallet" for the project SPV:
*   **Collateral Custody:** It holds the ERC-3643 shares of the SPV in escrow.
*   **Revenue Intake:** It receives USDC repayments from the borrower's fiat-to-crypto gateway.
*   **Governance Hook:** It implements the "Stepped-In Governance" logic, allowing the protocol to take control of the SPV tokens if a liquidation is triggered.

## Implementation Details
*   **Non-Upgradeable:** To ensure lender safety, Loan Managers are deployed as non-upgradeable clones.
*   **Oracle Dependency:** Each Loan Manager is linked to a specific IoT or Auditor oracle feed for valuation updates.
*   **Waterfall Integration:** It automatically routes repayments to the parent Tranche Vault for distribution.