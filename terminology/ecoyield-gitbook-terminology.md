---
icon: book
---

# Glossary of Key Terms

EcoYield bridges the worlds of renewable infrastructure and decentralised finance. To make our model accessible, here is a clear glossary of terms you’ll see throughout this Gitbook.

## ecoUSD
The protocol's universal senior lending asset. An ERC-4626 "Fund of Funds" that aggregates stablecoin deposits and deploys them into the Senior Tranches of whitelisted Lending Pools.

## Tranche Vault (Lending Pool)
The Layer 2 engine of the protocol. A modified ERC-4626 contract that splits risk into Senior and Junior tranches to optimize capital efficiency and risk management.

## Loan Manager
The Layer 3 asset wrapper. A unique, single-tenant smart contract clone that holds the tokenized collateral for a specific borrower and manages its debt locally (Push Accounting).

## ERC-3643
The global standard for tokenized SPV shares. It includes built-in identity management and transfer restrictions, enabling institutional-grade RWA compliance.

## UCC Article 9 (Perfection via Control)
The legal framework used by the protocol to secure a priority interest in digital collateral. By holding tokenized SPV shares in a protocol-controlled vault, we achieve "Perfection by Control."

## Waterfall Distribution
The programmatic sequence in which loan repayments are distributed. Priority is given to Senior Lenders (ecoUSD), followed by Junior Lenders and finally the Borrower/Sponsor.

## Sponsor Bond
The "Skin in the Game" capital (deposited in the Junior Tranche) required from a Deal Sponsor. It is the first capital to be slashed in the event of a default.

## Senior/Junior Tranche
A risk-slicing mechanism. The Senior Tranche (ecoUSD) is protected by the Junior Tranche (Public/Sponsor), which acts as the "first-loss" equity buffer.

## Perfection by Control
A legal and technical state where the protocol has absolute authority over the tokenized collateral, allowing for programmatic enforcement and "Stepped-In Governance."

## TVL (Total Value Locked)

The total amount of capital (e.g., stablecoins) deposited into EcoYield’s vaults. Higher TVL = stronger protocol scale and credibility.

## Yield Tokens (Liquidity Provider Tokens)

Digital tokens investors receive when depositing into EcoYield vaults. Yield tokens represent ownership of real-world infrastructure projects (GPU farms + renewable energy). They entitle holders to proportional yield flows.

## APY (Annual Percentage Yield)

The projected annual return for investors, factoring in compounding. EcoYield targets 20–30% APY depending on project IRRs and demand.

## RWA (Real-World Assets)

Physical, tangible assets that are tokenised on-chain. For EcoYield: solar farms, batteries, and GPU data centres. Unlike speculative tokens, RWAs anchor yield to infrastructure.

## DePIN (Decentralised Physical Infrastructure Networks)

A Web3 model where communities fund, build, and share ownership of physical infrastructure (compute, energy, telecoms). EcoYield is a DePIN project for AI compute + renewables.

## TGE (Token Generation Event)

The formal launch of EcoYield’s $EYE token, when allocations are unlocked and become transferable. TGE ensures liquidity and confidence but is only one part of EcoYield’s growth plan.

## PPA (Power Purchase Agreement)

A long-term energy contract where buyers (utilities or corporates) agree to purchase renewable energy at a fixed rate. EcoYield’s solar + battery systems use PPAs to lock in predictable revenues.

## DAO (Decentralised Autonomous Organisation)

A community-led governance system where $EYE holders vote on protocol decisions such as new project vaults, treasury allocation, and ecosystem partnerships.

## IRR (Internal Rate of Return)

A financial metric used to measure the profitability of EcoYield’s projects, typically presented as gross internal rate of return before other fees.

## KYC/AML (Know Your Customer / Anti-Money Laundering)

Regulatory checks that verify investor identities and prevent misuse of funds. EcoYield uses tiered, lightweight KYC to stay compliant while reducing friction for global investors.

## Fee Hurdle (Performance Benchmark)

The minimum annual return that EcoYield projects must exceed before step‑up performance fees apply. The benchmark is set by the DAO and reviewed quarterly; it reflects the average net yield of comparable clean‑energy and GPU‑leasing projects in OECD markets. For every 1 percentage point a project’s net yield exceeds this benchmark, the performance fee increases by 0.5 percentage points.

## Buyback

When the EcoYield treasury uses protocol fees to purchase $EYE tokens from the market, supporting token value and rewarding stakers.

By making terms simple and transparent, EcoYield empowers both seasoned crypto investors and newcomers to understand how real-world yield is generated.
