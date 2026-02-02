# Collateral & Guarantees

EcoYield ensures that all loans are backed by income-generating Private Assets, secured through a combination of Smart Contract Standardization and established legal frameworks.

## Eligible Collateral Classes

### Primary Asset Class: SPV Equity (ERC-3643)
*   **Asset:** Tokenized Shares of a Special Purpose Vehicle (SPV).
*   **Mechanism:** By holding 100% of the tokenized managing member interest, the protocol controls the entity and all its underlying rights (revenue, leases, licenses).
*   **Examples:** Renewable Infrastructure (Solar, Wind, BESS), Commercial Real Estate, and SME Finance.

### Secondary Asset Class: Tokenized Moveable Assets
*   **Asset:** Tokenized Title to specific physical goods.
*   **Constraint:** Must be held by a bankruptcy-remote SPV or trusted Bailee.
*   **Examples:** AI Compute (GPUs, Servers), Logistics (Shipping Containers), and high-value Inventory.

## Legal Framework (The "Moat")

The protocol relies on a "Control & Restructure" strategy rather than physical seizure, utilizing **UCC Article 9 (Perfection via Control)**.

### Perfection via Control
*   **The Instrument:** A perfected security interest in the Managing Member Interest of the Borrower SPV.
*   **The Mechanism:** "Perfection by Control" is achieved when the **ERC-3643** tokens are transferred into the Protocol's Vault Smart Contract.
*   **The Filing:** A UCC-1 Financing Statement is filed to establish priority over other creditors in approved jurisdictions (ADGM, DIFC, Delaware, Wyoming).

### Stepped-In Governance
The Master Lending Agreement (MLA) grants the Protocol specific **"Springing Rights"** upon default:
*   **Voting Rights Transfer:** The Protocol gains 100% voting power of the SPV.
*   **Management Removal:** The Protocol can fire the existing manager and appoint a new one.
*   **Asset Sale:** The Protocol can sell the SPV or its assets to a third party to recover funds.

## Valuation Standards

To prevent oracle attacks and ensure accurate LTV (Loan-to-Value) ratios, assets are valued via **Discounted Cash Flow (DCF)** methodologies, validated by:
*   **Whitelisted Auditors:** For complex infrastructure and real estate.
*   **IoT Oracles:** For digital-native assets (e.g., Solar Inverters, GPU Hashrate) that provide real-time performance data directly to the blockchain.

### Oracle Guardrails
The protocol implements an **Implied Floor Check**:
`MaxValuation = TrailingCashFlow / CapRate`
If an auditor's price exceeds this math-based floor by more than 25%, the update is automatically rejected on-chain.

## Why This Structure Matters

This design ensures that EcoYield is not a "trust-me" DeFi model but a legally enforceable, asset-backed lending structure where:
*   **Control is Programmatic:** Default triggers immediate transfer of governance rights.
*   **Valuation is Verifiable:** IoT Oracles provide a "ground truth" for asset performance.
*   **Assets are Isolated:** Single-tenant Loan Managers ensure that one borrower's risk cannot spill over into another.