# Master Protocol Specification: On-Chain Private Credit

## 1. Introduction & Mission
The Protocol is a decentralized capital marketplace designed to bridge the gap between On-Chain Liquidity (DeFi) and Off-Chain Private Credit (Real World Assets).

*   **The Problem:** Traditional banks face a "Fixed Cost Problem." It costs ~$50k-$100k to originate a structured finance deal, causing banks to ignore small-to-mid-cap borrowers (<$5M).
*   **The Solution:** We replace manual banking operations with Smart Contract Standardization, IoT Oracles, and Legal Automation.

**Core Value Proposition:**
*   **For Borrowers:** Revolving credit lines against illiquid private assets without selling equity.
*   **For Lenders:** Institutional-grade "Senior Debt" (via ecoUSD) or high-yield "Junior Equity" (via Lending Pools).

## 2. Technical Architecture (The Stack)
The protocol utilizes a three-layer "On-Chain CLO" (Collateralized Loan Obligation) architecture to tranche risk and aggregate liquidity.

### Layer 1: The Aggregator (ecoUSD)
*   **Type:** ERC-4626 "Fund of Funds".
*   **Role:** The Universal Senior Lender.
*   **Mechanism:** Aggregates passive stablecoin deposits. Maintains a ~10-20% Liquid Buffer (T-Bills) and deploys the remainder into the Senior Tranche of valid Lending Pools.
*   **Safety:** Protected by the Junior Equity buffer in each pool.

### Layer 2: The Lending Engines (Tranche Vaults)
*   **Type:** Modified ERC-4626 with Dual-Tranche Accounting.
*   **Role:** Capital Formation & Risk Slicing.
*   **Junior Tranche:** Public deposits. First-loss capital. Earns leveraged yield.
*   **Senior Tranche:** Restricted to ecoUSD. Fixed rate. Protected capital.
*   **Liquidity:** Uses an Interval Queue System (e.g., 90-day epochs) to match asset liability duration. Instant withdrawals are limited to prevent bank runs.

### Layer 3: The Asset Wrappers (Loan Managers)
*   **Type:** Non-Upgradeable Single-Tenant Contracts (Clones).
*   **Role:** Collateral Isolation.
*   **Mechanism:** Each borrower deploys a unique LoanManager. It holds the tokenized collateral, manages the specific Debt/LTV, and acts as the "Smart Wallet" for the SPV.
*   **Accounting:** Uses Push Accounting. The Loan Manager queries the Pool for global index data but calculates solvency locally.

## 3. Eligible Collateral & Asset Classes
While optimized for renewable energy, the protocol accepts any Income-Generating Private Asset that can be wrapped in a legal SPV and tokenized.

### Primary Asset Class: Special Purpose Vehicle (SPV) Equity
*   **Asset:** Tokenized Shares (ERC-3643) of an SPV.
*   **Legal Basis:** UCC Article 9 (Security Interest in Investment Property).
*   **Why:** By taking the shares, we control the entity and all its underlying rights (revenue, leases, licenses).
*   **Examples:**
    *   Renewable Infrastructure: Solar, Wind, Battery Storage SPVs.
    *   Real Estate: Commercial or Residential Income Properties.
    *   SME Finance: Fleets of Vehicles, Heavy Machinery (Yellow Goods).

### Secondary Asset Class: Tokenized Moveable Assets
*   **Asset:** Tokenized Title to specific physical goods.
*   **Legal Basis:** UCC Article 9 (Chattel) or Article 7 (Warehouse Receipts).
*   **Constraint:** Must be held by a bankruptcy-remote SPV or trusted Bailee.
*   **Examples:**
    *   Compute: GPUs or Servers in a data center.
    *   Logistics: Shipping Containers or Railcars.
    *   Inventory: Commodities or Luxury Goods (if income-generating).

### Valuation Standard:
All assets must be valued via Discounted Cash Flow (DCF) methodologies, validated by either:
*   **Whitelisted Auditors:** For complex infrastructure.
*   **IoT Oracles:** For digital-native assets (e.g., Solar Inverters, GPU Hashrate).

## 4. Operational Workflows

### 4.1 Origination (The "Skin in the Game" Rule)
To eliminate adverse selection, we rely on Sponsor Staking rather than bank diligence.
*   **Originator Proposal:** A Deal Sponsor proposes a pool.
*   **Sponsor Bond:** The Sponsor must deposit X% of the Loan Value into the Junior Tranche.
*   **Lock-Up:** This capital is locked. If the loan defaults, the Sponsor's capital is slashed first.

### 4.2 Servicing (The Flow of Funds)
*   **Revenue Generation:** The Real World Asset generates fiat/revenue.
*   **Repayment:** The Borrower converts fiat to USDC and calls `repay()` on the LoanManager.
*   **Waterfall Distribution:**
    1.  Priority 1: Pay Senior Interest (ecoUSD).
    2.  Priority 2: Fill Junior Interest (Leveraged Yield).
    3.  Priority 3: Reduce Principal.

### 4.3 Liquidation (Two-Tier System)
**Tier 1 (Market Liquidation):**
*   **Trigger:** Health Factor < 1.0.
*   **Actor:** Public Keepers/Liquidators.
*   **Action:** Pay off 100% of debt to seize the collateral shares.

**Tier 2 (Toxic Asset Resolution):**
*   **Trigger:** Default > 30 Days (Market failed to clear).
*   **Actor:** Backstop DAO.
*   **Action:** Slash the Sponsor Bond. DAO buys the asset at a discount. Protocol writes off the remaining bad debt (Junior Lenders take a loss).

## 5. Legal Framework (The "Moat")
The protocol relies on a "Control & Restructure" strategy rather than physical seizure.

### 5.1 Perfection via Control (UCC Article 9)
*   **The Instrument:** A perfected security interest in 100% of the Managing Member Interest of the Borrower SPV.
*   **The Mechanism:** "Perfection by Control" is achieved when the ERC-3643 tokens are transferred into the Protocol's Vault Smart Contract.
*   **The Filing:** A UCC-1 Financing Statement is filed to establish priority over other creditors.

### 5.2 Stepped-In Governance
The Master Lending Agreement (MLA) grants the Protocol specific "Springing Rights" upon default:
*   **Voting Rights Transfer:** The Protocol gains 100% voting power of the SPV.
*   **Management Removal:** The Protocol can fire the existing manager.
*   **Asset Sale:** The Protocol can sell the SPV to a third party to recover funds.

**Approved Jurisdictions:**
*   **Primary:** ADGM (Abu Dhabi), DIFC (Dubai), Delaware (USA), Wyoming (USA).
*   **Requirement:** Jurisdiction must recognize digital assets and allow "Self-Help Remedies" (enforcement without a court order).

## 6. Risk Management

### 6.1 The Cold Start Fix (Minimum Ratio)
*   **Constraint:** ecoUSD (Senior) funds cannot enter a pool unless the Senior-to-Junior Ratio is healthy (e.g., 4:1).
*   **Implication:** Junior/Sponsor capital must arrive before Senior capital.

### 6.2 The Interest Rate "Kink"
*   **Model:** Two-stage linear curve.
*   **Behavior:**
    *   Utilization < 80%: Low, stable rates (4-8%).
    *   Utilization > 80%: Sharp spike to discourage hoarding liquidity.
    *   Utilization > 85%: Borrowing Freeze. No new loans allowed until liquidity returns.

### 6.3 Oracle Guardrails
To prevent "Oracle Attacks" where an auditor inflates asset value:
*   **Implied Floor Check:** `MaxValuation = TrailingCashFlow / CapRate`.
*   If the Auditor's price exceeds the math-based floor by >25%, the update is rejected on-chain.