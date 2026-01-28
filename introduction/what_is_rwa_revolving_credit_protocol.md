# What is the RWA Revolving Credit Protocol?

The EcoYield RWA Revolving Credit Protocol is a decentralized lending platform specifically designed for tokenized renewable energy assets. It solves the critical liquidity problem faced by holders of tokenized infrastructure equity while providing retail investors with access to sustainable, real-world yields.

## The Core Problem

Holders of tokenized renewable energy equity (Restricted Securities) face a liquidity trap - they cannot easily sell their assets on secondary markets due to regulatory friction and the illiquid nature of private infrastructure investments. Meanwhile, retail DeFi investors seek real-world yields but cannot access these private deals directly.

## Our Solution

The protocol connects these two groups through a permissioned lending pool that:

1. **Allows Asset Holders** to borrow against their tokenized shares without selling them
2. **Enables Retail Lenders** to earn yield backed by real renewable energy revenue
3. **Maintains Compliance** through ERC-3643 (T-REX) token standards and identity verification
4. **Manages Risk** through sophisticated mechanisms including epoch-based liquidity and dynamic interest rates

## Key Features

### Permissioned Lending
- Only verified borrowers holding RWA_HOLDER_ROLE can access credit
- ERC-3643 compliance ensures regulatory adherence
- Abstracted vaults isolate borrowing capacity per user

### Revolving Credit Facility
- Dynamic borrowing capacity based on Loan-to-Value (LTV) ratios
- Automatic debt service through revenue routing
- Debt Service Reserve Account (DSRA) for payment protection

### Risk Management
- Epoch-based withdrawals prevent "bank runs"
- Two-stage interest rate model with circuit breakers
- Backstop DAO for toxic asset resolution

### Legal Framework
- Security interest perfection through legal mortgage mechanisms
- Shadow register structure for seamless share transfers
- Stepped-in governance rights upon default

## The Protocol in Action

1. **Asset Holder** deposits tokenized renewable energy shares as collateral
2. **Protocol** evaluates borrowing capacity using NAV valuation and LTV limits
3. **Asset Holder** borrows USDC for operations or personal liquidity
4. **Revenue** from the renewable energy project automatically services the debt
5. **Retail Lenders** earn yield from interest payments while maintaining capital protection

## Why It Matters

This protocol creates a new financial primitive for the renewable energy sector, enabling:
- Faster project deployment through improved capital efficiency
- Secondary market liquidity for traditionally illiquid infrastructure assets
- Retail access to sustainable investment opportunities
- Compliant on-chain finance for real-world assets

The EcoYield protocol represents the bridge between traditional infrastructure finance and decentralized finance, unlocking billions in trapped capital while accelerating the clean energy transition.