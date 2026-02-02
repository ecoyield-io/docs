# Todo List: Update Gitbook to Master Protocol Specification

This document tracks the necessary updates for each file in the Gitbook to align with the `private/master-spec.md`.

---

### README.md
- [x] Update Vision/Mission to include "On-Chain Private Credit" bridge between DeFi and RWAs.
- [x] Introduce the "Fixed Cost Problem" (manual banking costs) and EcoYield's solution (Standardization, IoT, Legal Automation).
- [x] Update the Core Value Proposition:
    - For Borrowers: Revolving credit lines against illiquid assets.
    - For Lenders: "Senior Debt" (ecoUSD) or "Junior Equity" (Lending Pools).

---

### introduction/how-ecoyield-works.md
- [x] Define the Three-Layer "On-Chain CLO" architecture.
- [x] Explain **Layer 1: The Aggregator (ecoUSD)** - Universal Senior Lender, ERC-4626.
- [x] Explain **Layer 2: The Lending Engines (Tranche Vaults)** - Dual-Tranche (Junior/Senior) accounting.
- [x] Explain **Layer 3: The Asset Wrappers (Loan Managers)** - Collateral isolation via single-tenant clones.

---

### introduction/why-now-ecoyield.md
- [x] Contextualize AI and Renewable trends within the "Fixed Cost Problem" of traditional finance.
- [x] Emphasize why "Smart Contract Standardization" is the missing piece for mid-cap RWA lending.

---

### how-it-works/step-by-step-flow.md
- [x] Update flow to reflect the new technical architecture:
    1. **Sponsor Staking:** Originator deposits Sponsor Bond.
    2. **Deal Proposal:** Deal Sponsor proposes a pool.
    3. **Capital Formation:** Junior Tranche (public) and Senior Tranche (ecoUSD) funding.
    4. **Deployment:** Capital flows through LoanManager to the SPV.
- [x] Integrate the Waterfall Distribution into the "Yield Distribution" step.

---

### how-it-works/lending-lifecycle.md
- [x] **Origination:** Add "Skin in the Game" rule (Sponsor Bond/Bonding).
- [x] **Servicing:** Detail the flow from fiat revenue to `repay()` on-chain.
- [x] **Liquidation:** Describe the Two-Tier system:
    - Tier 1: Market Liquidation (Public Keepers).
    - Tier 2: Toxic Asset Resolution (Backstop DAO + Sponsor Slashing).

---

### how-it-works/collateral-and-guarantees.md
- [x] Define Primary Asset Class: **SPV Equity (ERC-3643)**.
- [x] Define Secondary Asset Class: **Tokenized Moveable Assets** (GPUs, Inventory).
- [x] Update Legal Basis to **UCC Article 9 (Perfection via Control)**.
- [x] Update Valuation Standards: DCF validated by Auditors and **IoT Oracles**.

---

### roadmap/real-world-tokenized-collateral.md
- [x] Detail the implementation of ERC-3643 for SPV shares.
- [x] List expanded asset classes: Solar/Wind/BESS, Commercial Real Estate, SME Fleets, GPU/Compute.

---

### roadmap/loan-managers.md
- [x] Define Layer 3 mechanics: Single-Tenant Clones for isolation.
- [x] Explain **Push Accounting** and local solvency calculation.
- [x] Detail how Loan Managers interface with Tranche Vaults.

---

### roadmap/lending-pool-v1.md
- [x] Define Layer 2 mechanics: Modified ERC-4626 with Dual-Tranche Accounting.
- [x] Explain the **Interval Queue System** (e.g., 90-day epochs) for liquidity/liability matching.
- [x] Detail the Junior/Senior risk slicing.

---

### roadmap/synthetic-stablecoin.md
- [x] Define **ecoUSD** as an ERC-4626 "Fund of Funds".
- [x] Explain the **Liquid Buffer (T-Bills)** (10-20% target).
- [x] Describe the Senior Tranche priority and protection.

---

### roadmap/eye-token.md
- [x] Update $EYE utility:
    - Governance of the "Backstop DAO".
    - Role in Tier 2 Liquidation (slashing/re-collateralization).
    - Potential for Sponsor Staking requirements.

---

### roadmap/ecoyield-dao-vision.md
- [x] Integrate **Stepped-In Governance** (MLA Springing Rights).
- [x] Describe the DAO's role as the "Lender of Last Resort" for toxic assets.
- [x] Mention jurisdiction focus: ADGM, DIFC, Delaware, Wyoming.

---

### compliance-and-legal/mica-alignment.md
- [x] Re-align token classifications with the CLO structure (Asset-Referenced Tokens).
- [x] Emphasize "Perfection by Control" as a regulatory safeguard.

---

### compliance-and-legal/ecoyield-terms-and-conditions.md
- [x] Include references to the **Master Lending Agreement (MLA)**.
- [x] Explicitly mention "Self-Help Remedies" (enforcement without court order) in approved jurisdictions.

---

### projects-and-pipeline/nhs-london-uk-pilot-project.md
- [x] Label as an example of an **SPV-based Loan Wrapper** deployment.

---

### projects-and-pipeline/ecoyield-future-pipeline.md
- [x] Add **GPU/AI Compute** as a primary growth sector for modular deployments.

---

### faqs/ecoyield-borrower-faqs.md
- [x] Add: "What is a Sponsor Bond and why do I need one?"
- [x] Add: "How do revolving credit lines work on-chain?"
- [x] Add: "What happens if I default? (Stepped-In Governance)."

---

### faqs/ecoyield-lender-faqs.md
- [x] Add: "Difference between ecoUSD (Senior) and Lending Pools (Junior)?"
- [x] Add: "How is my capital protected? (Waterfall & Sponsor Bond)."
- [x] Add: "What is the 90-day Epoch/Interval Queue?"

---

### terminology/ecoyield-gitbook-terminology.md
- [x] Add: **ecoUSD**, **Tranche Vault**, **Loan Manager**, **ERC-3643**, **UCC Article 9**, **Waterfall Distribution**, **Sponsor Bond**, **Senior/Junior Tranche**, **Perfection by Control**.

---

### resources-and-links/ecoyield-resources-and-links.md
- [x] (No major updates needed; verify all links point to latest architecture overviews if any).