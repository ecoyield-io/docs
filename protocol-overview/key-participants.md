# Key Participants

The EcoYield RWA Revolving Credit Protocol involves multiple distinct participant groups, each with specific roles, permissions, and economic incentives within the ecosystem.

## Primary Participants

### Retail Lenders (Liquidity Providers)
**Who they are**: Individual DeFi investors seeking sustainable, real-world yields
- **Role**: Provide USDC liquidity to lending pools
- **Incentive**: Earn competitive yields backed by renewable energy revenue
- **Risk Profile**: Accept epoch-based liquidity constraints for higher returns
- **Requirements**: Basic KYC/AML verification, wallet setup

**Key Activities**:
- Deposit USDC into ERC-4626 vaults
- Earn yield based on pool utilization and interest rates
- Participate in epoch-based withdrawal process
- Monitor pool health and utilization rates

### Whitelisted Borrowers
**Who they are**: Entities holding tokenized renewable energy equity seeking liquidity
- **Categories**:
  - **Project Companies**: Renewable energy developers
  - **Institutional Investors**: Funds holding infrastructure assets
  - **HNW Individuals**: Direct investors in energy projects
- **Role**: Borrow against tokenized assets without selling equity
- **Incentive**: Access capital while preserving long-term upside
- **Requirements**: RWA_HOLDER_ROLE, ERC-3643 verification

**Key Activities**:
- Deposit tokenized renewable energy shares as collateral
- Borrow USDC up to calculated LTV limits
- Manage debt service through automatic or manual repayments
- Maintain compliance with borrowing covenants

## Secondary Participants

### RWA Issuers
**Who they are**: Original renewable energy project sponsors or SPV entities
- **Role**: Manage the whitelist and verify asset ownership
- **Responsibilities**:
  - Verify borrower eligibility and asset ownership
  - Maintain ERC-3643 Identity Registry
  - Ensure compliance with securities regulations
  - Provide asset documentation and performance data

**Key Activities**:
- Approve/reject borrower applications
- Update asset metadata and performance metrics
- Coordinate with protocol operators on new asset onboarding
- Ensure regulatory compliance throughout lifecycle

### Whitelisted Auditors
**Who they are**: Independent third-party valuation firms or accounting firms
- **Role**: Provide NAV valuations for renewable energy assets
- **Requirements**: Professional certifications, insurance coverage
- **Responsibilities**:
  - Conduct quarterly asset valuations
  - Sign valuation reports on-chain
  - Maintain independence and professional standards

**Key Activities**:
- Perform discounted cash flow (DCF) analysis
- Verify asset performance and market conditions
- Submit signed NAV updates to protocol
- Respond to protocol queries about valuations

## Operational Participants

### Keeper Bots
**Who they are**: Automated scripts or services maintaining protocol operations
- **Types**:
  - **Distribution Keepers**: Process repayment distributions
  - **Liquidation Keepers**: Monitor and execute liquidations
  - **Oracle Keepers**: Update price feeds and data
- **Incentive**: Earn fees for protocol automation
- **Requirements**: Technical capability, stake collateral

**Key Activities**:
- Monitor pending cash flows and execute distributions
- Track health factors and trigger liquidations when needed
- Update oracle data and maintain system health
- Compete for automation opportunities

### Liquidators
**Who they are**: Capital providers specializing in acquiring distressed assets
- **Categories**:
  - **Public Liquidators**: Open market participants
  - **Institutional Liquidators**: Specialized distress asset funds
  - **DAO Liquidators**: Backstop DAO acting as buyer of last resort
- **Role**: Acquire defaulted assets and manage resolution
- **Incentive**: Profit from successful asset turnaround

**Key Activities**:
- Monitor protocol for liquidation opportunities
- Evaluate distressed asset values
- Execute liquidations by repaying outstanding debt
- Manage post-liquidation asset operations

## Governance Participants

### DAO Governors
**Who they are**: Protocol token holders participating in governance
- **Role**: Make decisions about protocol parameters and strategic direction
- **Responsibilities**:
  - Vote on parameter changes (interest rates, LTV limits)
  - Approve toxic asset resolutions
  - Guide protocol development and treasury management
- **Requirements**: Protocol token holdings, governance understanding

**Key Activities**:
- Participate in governance proposals
- Vote on parameter adjustments
- Oversee Backstop DAO operations
- Engage in community discussions

### Risk Managers
**Who they are**: Professional risk oversight teams (often institutional)
- **Role**: Monitor portfolio health and systemic risks
- **Responsibilities**:
  - Track overall protocol exposure
  - Analyze concentration risks
  - Recommend parameter adjustments
- **Requirements**: Financial expertise, risk management experience

**Key Activities**:
- Monitor portfolio-level metrics
- Assess systemic risk factors
- Recommend risk mitigation strategies
- Coordinate with governance on risk parameters

## Support Participants

### Legal Counsel
**Who they are**: Law firms specializing in blockchain, securities, and energy law
- **Role**: Ensure legal compliance and framework validity
- **Responsibilities**:
  - Draft and review legal agreements
  - Advise on regulatory compliance
  - Structure jurisdiction-specific implementations
- **Importance**: Critical for protocol legitimacy and enforceability

### Technical Validators
**Who they are**: Blockchain security firms and smart contract auditors
- **Role**: Ensure technical security and operational integrity
- **Responsibilities**:
  - Conduct smart contract audits
  - Perform penetration testing
  - Review code changes and upgrades
- **Importance**: Essential for user confidence and fund safety

### Market Makers
**Who they are**: Trading firms providing liquidity to secondary markets
- **Role**: Ensure efficient price discovery and market depth
- **Responsibilities**:
  - Provide bid-ask spreads for yield tokens
  - Facilitate large-scale transactions
  - Arbitrage across different markets
- **Impact**: Improves overall market efficiency and user experience

## Participant Interactions

### Economic Relationships
- **Lenders → Borrowers**: Capital provision for asset collateralization
- **Protocol → All Participants**: Fee generation and value capture
- **Governors → Protocol**: Direction and parameter control
- **Keepers → Protocol**: Automation services for fees

### Legal Relationships
- **Borrowers ↔ Protocol**: Security interest agreements
- **Issuers ↔ Protocol**: Whitelisting and verification obligations
- **Liquidators ↔ Protocol**: Asset acquisition and transfer terms

### Information Flows
- **Auditors → Protocol**: Asset valuation data
- **Assets → Protocol**: Performance and revenue data
- **Oracle → Protocol**: Market and price information

This multi-stakeholder ecosystem ensures the protocol operates efficiently while maintaining security, compliance, and proper risk management throughout its operations.