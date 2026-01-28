# Product Requirements Document: RWA Revolving Credit Protocol

## 1. The Lending Market (Permissioned & Abstracted)

### Background
Holders of tokenized renewable energy equity (Restricted Securities) face a liquidity trap; they cannot sell easily on secondary markets due to regulatory friction. Retail DeFi investors seek real-world yields but cannot access these private deals directly. This module connects the two via a permissioned lending pool.

### Users / People Involved
*   **Retail Lenders (LPs):** Provide USDC liquidity.
*   **Whitelisted Borrowers:** Any entity (Project Co, Institutional Investor, HNW Individual) holding the RWA_HOLDER_ROLE on the asset registry.
*   **RWA Issuer:** The entity managing the whitelist.

### Stories
*   **As a Retail Lender:** I want to deposit USDC into a vault to earn yield backed by energy revenue, knowing my funds are protected from "bank runs" by epoch locks.
*   **As a Whitelisted Borrower:** I want to borrow USDC against my shares to fund operations or personal liquidity without selling my equity position.
*   **As a Project Company:** I want to use my treasury shares to open a credit line to fund new construction.

### Requirements and Specifications
*   **Asset Standard (ERC-3643):** The collateral tokens must strictly adhere to the ERC-3643 (T-REX) standard. The protocol must integrate with the token's IdentityRegistry to validate investor eligibility on-chain.
*   **Vault Standard:** Must adhere to ERC-4626 standard for composability.
*   **Epoch Liquidity:** Withdrawals are not instant. Requests are queued and processed at the end of an epoch (e.g., 90 days) to match the illiquidity of the underlying asset.
*   **Permissioned Borrowing (Compliance Checks):**
    *   **Borrower Check:** The borrow() function calls IdentityRegistry.isVerified(msg.sender) before execution.
    *   **Protocol Whitelisting:** The Protocol smart contract itself must be registered as a valid "agent" or verified holder in the ERC-3643 IdentityRegistry to receive collateral pledges without the token contract reverting the transfer.
*   **Abstracted Vaults:** The system must support n distinct borrowers. Borrowing capacity is isolated per user; one user's default does not liquidate another user's collateral.

### Configurable Parameters
*   **EPOCH_DURATION:** Time in seconds (e.g., 7,776,000 for 90 days).
*   **MAX_POOL_CAP:** Global limit on USDC deposits (safety cap).
*   **MIN_DEPOSIT:** Minimum USDC to prevent dust spam.

### Financial Model Considerations
*   **Utilization Rate:** High utilization (90%+) increases yield for lenders but creates liquidity risk at epoch end.
*   **Interest Rate Curve:** Must be steeper than standard DeFi. If the pool is dry, rates must spike to discourage holding debt.

#### Interest Rate Model Specification (The Kink & Circuit Breaker)
To control liquidity without central planning, the protocol uses a Two-Stage Linear Interest Rate Curve combined with a Hard Borrowing Freeze. This creates a soft price floor when liquidity is abundant, a punitive price ceiling when liquidity is scarce, and a strict wall to prevent insolvency.

**Variables:**
*   $U$: Current Utilization Rate ($\frac{TotalBorrowed}{TotalDeposits}$)
*   $U_{optimal}$: The Target Utilization (The Kink).
*   $R_{base}$: Minimum interest rate (at 0% utilization).
*   $R_{slope1}$: Rate increase factor below the kink (Slow/Normal).
*   $R_{slope2}$: Rate increase factor above the kink (Aggressive/Punitive).

**The Formula:**
*   **Normal Operations ($U \le U_{optimal}$):**
    $$R_{borrow} = R_{base} + \frac{U}{U_{optimal}} \times R_{slope1}$$
*   **Liquidity Crunch ($U > U_{optimal}$):**
    $$R_{borrow} = R_{base} + R_{slope1} + \frac{U - U_{optimal}}{1 - U_{optimal}} \times R_{slope2}$$

**Recommended Parameter Values:**
*   $U_{optimal}$ (Kink): 80% (Conservative target to ensure withdrawal liquidity)
*   $R_{base}$: 4% (Base cost of capital)
*   $R_{slope1}$: 4% (At 80% utilization, Rate = 4% + 4% = 8%)
*   $R_{slope2}$: 100% (At 100% utilization, Rate = 8% + 100% = 108%)

**Behavior & Circuit Breaker:**
*   **Stable State (0-80%):** Borrowing costs remain stable (~4-8%).
*   **Warning Zone (80-85%):** Interest rates begin to spike aggressively (crossing the Kink) to discourage new loans naturally.
*   **Circuit Breaker (Borrowing Freeze):** When Utilization >= 85% (Configurable), the borrow() function reverts. New loans are impossible.
*   **Punitive State (85-100%):** Utilization can only drift higher due to interest accrual. In this zone, rates approach 100% APY to force repayments.

#### Liquidity Management & Withdrawal Risk Specification
This section defines the protocols for managing asset-liability mismatch risks. Due to the illiquid nature of RWA collateral, the protocol cannot guarantee instant liquidity. Withdrawal fulfillment is strictly contingent upon available liquid reserves within the pool.

**Liquidity Source Hierarchy:**
1.  **Utilization Cap (Standing Buffer):** The protocol enforces a hard cap on the Lending Pool utilization rate (e.g., 85%). The remaining portion (15%) is held as idle USDC to service immediate withdrawal requests.
2.  **Epoch Entry/Exit Matching:** At the end of an epoch, pending deposit requests (new inflows) are matched against pending withdrawal requests (outflows). New capital is used to satisfy exiting lenders before increasing lending capacity.
3.  **Repayment Accumulation:** Principal and interest repayments collected via the Repayment Router throughout the epoch are sequestered in the pool. This capital is prioritized for withdrawals rather than being re-lent during the final X days of an epoch.

**Liquidity Shortfall Protocols:**
In the event that aggregate withdrawal demand exceeds the total liquidity available from the sources above, the following logic executes:
*   **Rollover Mechanism:** Unfulfilled withdrawal requests are automatically queued for the subsequent epoch.
*   **Pro-Rata Allocation:** Available liquidity is distributed proportionally among all pending withdrawal requests based on request size relative to total demand.
*   **Utilization-Based Rate Scaling:** The interest rate model triggers a steep curve increase when utilization exceeds the target threshold. This incentivizes borrowers to repay debt via external capital refinancing.

**Risk Disclosure Requirement:**
The frontend interface and Terms of Service must explicitly categorize withdrawals as "Conditional on Liquidity." The system does not guarantee "Exit at Will," but rather "Exit when Liquid."

## 2. The Mechanics (Revolving Credit & DSRA)

### Background
Unlike a standard term loan (borrow once, pay later), this system functions as a Revolving Credit Facility (RCF). Revenue from the asset automatically pays down debt, effectively "reloading" the borrower's capacity to borrow again for new projects (Capex).

### Users / People Involved
*   **Borrower:** Manages their LTV and credit line.
*   **Risk Manager (Admin):** Monitors portfolio health.

### Stories
*   **As a Borrower:** I want my project revenue to automatically pay down my debt so I don't have to manually manage repayments.
*   **As a Borrower:** I want to borrow more money immediately after my debt is reduced, using the restored LTV to fund new assets.

### Requirements and Specifications
*   **Credit Limit Logic:** Borrowing power is dynamic. Available = (Collateral * MaxLTV) - CurrentDebt.
*   **Debt Service Reserve Account (DSRA):** A mandatory sub-balance within the user's vault.
    *   **Logic:** Before any principal repayment, the DSRA must hold X% of the outstanding debt.
    *   **Critique:** This traps capital but prevents default during revenue/cash-flow delays.
*   **LTV Check:** Performed atomically before any borrow() or withdraw() action.
*   **Solvency Logic:** Debt is denominated in USDC. Collateral is denominated in ERC-3643 RWA Shares * Oracle Price.

#### NAV Valuation Specification (Oracle Logic)
Since renewable energy assets are depreciating on accounting books but appreciating in cash-flow value, the protocol rejects "Book Value" in favor of Discounted Cash Flow (DCF).

*   **Primary Source (The Auditor):** The protocol accepts NAV updates signed by a Whitelisted Auditor (e.g., Third-Party accounting firm).
    *   **Definition:** NAV is defined as the Net Present Value (NPV) of future Power Purchase Agreement (PPA) revenues minus operating costs.
*   **Secondary Guardrail (The Cash-Flow Check):** To prevent the Auditor/Issuer from fraudulently inflating the price to borrow more, the smart contract calculates an Implied Floor Price:
    *   `ImpliedPrice = Trailing_12_Month_CashFlow / Market_Cap_Rate` (e.g., 8%).
    *   **Rejection Logic:** If `Auditor_Price > (ImpliedPrice * IMPLIED_FLOOR_PRICE_SCALAR)`, the update is REJECTED.
    *   **Effect:** The system does not allow the valuation to deviate more than a configured margin from the reality of the actual cash flow passing through the protocol.

### Configurable Parameters
*   **MAX_LTV:** Maximum Loan-to-Value ratio (e.g., 50%).
*   **LIQUIDATION_THRESHOLD:** LTV trigger for seizure (e.g., 65%).
*   **RESERVE_RATIO:** % of Principal required in DSRA (e.g., 10%).
*   **IMPLIED_FLOOR_PRICE_SCALAR:** The multiplier applied to the cashflow-derived price to set the maximum acceptable Auditor price (e.g., 1.25 for a 25% buffer).

### Financial Model Considerations
*   **The Construction Gap:** If a borrower re-borrows to build assets that take 6 months to come online, their Debt/EBITDA ratio worsens temporarily. The model relies on the existing asset portfolio to carry the debt service of the new construction.
*   **Reserve Drag:** The DSRA reduces the effective LTV. A 50% LTV with a 10% Reserve is effectively a 45% Net LTV.

## 3. The Engine (Repayment Router & Waterfall)

### Background
While the loan is strictly secured by the underlying shares, the operational flow relies on voluntary repayments by the borrower, rather than a forced revenue sweep. The Router standardizes these payments for efficient distribution.

### Users / People Involved
*   **The Protocol (Contract):** Receives funds.
*   **The Borrower (Issuer):** Initiates voluntary payments.

### Stories
*   **As the Protocol:** I need to process voluntary repayments (ad-hoc) using efficient distribution logic.
*   **As a Borrower:** I want to make a voluntary "Payment on Account" to reduce my interest burden.

### Requirements and Specifications
*   **Repayment Mechanism (Trust-Based):**
    *   The protocol does NOT intercept revenue at the Issuer level (Trustless).
    *   Instead, the protocol relies on the Borrower manually sending USDC to the RepaymentRouter.
    *   **Critique:** This introduces "Cash Drag" (Borrower holds cash before paying) and "Flight Risk" (Borrower could pocket the cash). The Security Interest (Section 6) is the only mitigation.
*   **Global Index Pattern:** Even though payments are manual, the protocol uses the "Cumulative Cash Flow Per Share" pattern to track repayments against specific vaults.
*   **Waterfall Priority Stack:**
    1.  **Interest:** Pay lenders.
    2.  **Reserve:** Top up DSRA to RESERVE_RATIO.
    3.  **Principal:** 100% of remainder reduces debt.
    4.  **Payout:** If Debt == 0, send USDC to user wallet.

### Configurable Parameters
*   **PROTOCOL_FEE:** % taken from the gross repayment for the treasury (optional).
*   **DUST_THRESHOLD:** Minimum amount worth processing.

### Financial Model Considerations
*   **Yield Trap:** If the Borrower stops paying, the engine stops repaying debt. Interest continues to accrue. The LTV rises until liquidation. The Engine cannot save a failing asset; it can only manage a performing one.

## 4. The Automation (Keepers)

### Background
Smart contracts are passive. A borrower's LTV does not improve until the repayment is actually applied to their debt. We need external agents to "crank" the system to ensure data freshness and prevent unfair liquidations.

### Users / People Involved
*   **Keeper Bots:** External scripts running on servers/cloud functions.
*   **Liquidators:** Regulated entities watching for defaults.

### Stories
*   **As a Keeper:** I want to monitor the protocol for pending cash flows and execute the distribution transaction if the fee covers my gas cost + profit.
*   **As a Liquidator:** I want to be notified immediately if a borrower is solvent on paper but insolvent on cash flow (Reserve empty).

### Requirements and Specifications
*   **Incentive Mechanism:** The distribute(user) function must pay the caller.
    *   **Source:** Deducted from the User's incoming cash allocation.
    *   **Fee Logic:** Fee = (GasUsed * GasPrice) + FixedPremium.
    *   **Profitability Check:** The transaction must revert or be skipped if PendingCash < Fee, preventing value destruction on small payments.
*   **Liquidation Bot:** A separate role that monitors HealthFactor. If Health < 1.0, it calls liquidate(), initiating the OTC seizure process.

### Configurable Parameters
*   **FIXED_PREMIUM:** The profit margin for Keepers (e.g., 2 USDC).
*   **MAX_FEE_PCT:** Cap on keeper fees (e.g., Max 5% of cash flow) to protect borrowers.

### Financial Model Considerations
*   **Gas Price Volatility:** If gas spikes (e.g., L1 congestion), the FixedPremium might be insufficient. Cash flows might sit "pending" until gas drops.
*   **Mitigation:** This architecture is strongly recommended for L2 deployment (Arbitrum/Optimism/Base) where gas is negligible.

## 5. The Backstop DAO (Last Resort)

### Background
The Lending Pool cannot perform complex asset restructuring (foreclosure, repairs, legal battles). The Backstop DAO acts as the "Buyer of Last Resort" for toxic assets that the public market refuses to liquidate.

### Users / People Involved
*   **Public Liquidators:** First line of defense. Hedge funds or arbitrageurs who liquidate solvent defaults for a profit.
*   **DAO Governors:** Vote on whether to purchase "Toxic" assets (where Debt > Asset Value).

### Liquidation Hierarchy
*   **Tier 1: Open Liquidation (Market-Led)**
    *   **Condition:** HealthFactor < 1.0.
    *   **Action:** Any verified user can call liquidate().
    *   **Requirement:** Must repay 100% of the debt.
    *   **Outcome:** Pool is made whole. Liquidator takes the asset.
*   **Tier 2: Toxic Asset Resolution (DAO-Led)**
    *   **Condition:** TimeSinceDefault > 30 Days (Market failed to clear the asset).
    *   **Action:** The DAO Admin calls resolveBadDebt(bidAmount).
    *   **Requirement:** DAO pays a discounted amount (e.g., 50% of debt).
    *   **Outcome:**
        *   Pool accepts the partial payment.
        *   Pool Writes Off the remaining debt (Realized Loss for Retail Lenders).
        *   DAO takes the asset to restructure off-chain.

### Financial Model Considerations
*   **Principal Loss:** This section explicitly defines how retail investors lose money. If Tier 2 is triggered, the vUSDC share price drops.

## 6. Legal Framework

### Background
The on-chain interactions (deposit, borrow, liquidation) are the technical execution of a binding off-chain legal agreement. The smart contract acts as the perfection mechanism for the lender's security interest.

### Onboarding & Share Conversion (Class A to Class T)
Unlike public equities, transferring private shares is administratively burdensome. To facilitate high-velocity DeFi interactions without constant manual oversight, the protocol uses a Re-designation model rather than mint/burn.

1.  **The Conversion Process:**
    *   **Action:** The Shareholder surrenders their "Class A" paper certificate to the Company.
    *   **Re-designation:** The Company Directors sign a Board Resolution to re-designate these specific shares as "Class T" (Tokenized).
    *   **Issuance:** The Company issues the corresponding ERC-3643 tokens to the Shareholder's wallet.
    *   **Result:** No equity is destroyed; the share simply changes form and class.
2.  **Mandatory Filings (UK/Common Law Example):**
    *   **Form SH08:** Notice of name or other designation of class of shares.
    *   **Form SH10:** Particulars of variation of rights.
    *   **Timing:** Must be filed within ~1 month of the conversion batch.

### Legal Instrument: Legal Mortgage (Title Transfer)
*   **Mechanism:** When a borrower calls deposit(), the shares are fully transferred from the Borrower's wallet to the Protocol's Vault contract.
*   **On-Chain Effect:** The ERC-3643 balanceOf(Protocol) increases; balanceOf(Borrower) decreases to 0.
*   **Off-Chain Effect:** The Protocol (or its Custodian/Nominee) is recorded as the Registered Holder on the Issuer's Cap Table.
*   **Security Trustee Role:** Although the Protocol holds "Legal Title," it acts as a Nominee or Security Trustee for the Borrower. The Borrower retains the "Equitable Interest" (right to redemption upon repayment).

### Perfection & Registration
*   **Registration Requirement:** To be legally enforceable against third parties, this security interest must be registered with the relevant local authority (e.g., filing a UCC-1 in the US or registering a Charge at Companies House in the UK) within 21 days of the deposit.
*   **Automation:** The Protocol frontend should auto-generate the MR01 (or equivalent) form for the Director to sign.
*   **Control:** The smart contract's custody satisfies the legal definition of "Control" under most digital asset frameworks (e.g., UK Law Commission recommendations, UCC Article 9).

### Shadow Register (Sub-Register) Structure
To streamline share transfers without replacing the entire company's statutory register:
*   **The Shadow Register:** The Articles of Association (AoA) are updated to designate the Blockchain (specifically the ERC-3643 Smart Contract) as the definitive "Shadow Register" or "Sub-Register" for the specific class of tokenized shares.
*   **Mandatory Reflection:** The AoA mandates that the Company Secretary must update the statutory Master Register to reflect any changes on the Blockchain Sub-Register immediately.
*   **Conflict Resolution:** The AoA explicitly states that in the event of a discrepancy regarding the tokenized share class, the Blockchain Record is the operational source of truth.

### Share Class Rights & Payment Classification
To ensure the security works legally while allowing operational flexibility:
*   **Security Right (Distributions):**
    The pledged shares retain a Liquidation Preference on cash flows. If the company declares a formal distribution, it must legally be paid to the Protocol (the holder of record). This is the Collateral.
*   **Operational Mechanism (Voluntary Repayments):** In normal operations, the Borrower services the debt via "Voluntary Payments."
*   **Legal Status:** These are voluntary partial repayments of the loan principal/interest, funded by company revenue.
*   **Relationship to Dividends:** These are NOT dividends. They are debt repayments.
*   **Technical Status:** The Router treats these payments identically to distribution events for efficiency, but the source is the Borrower, not the Issuer.

### Stepped-In Governance Rights:
*   **Normal State:** Voting rights and residual economic rights will be passed-through to the borrower.
*   **Default State:** Upon a confirmed on-chain default (HealthFactor < 1.0), the voting rights attached to these shares automatically activate and transfer to the holder (The Protocol/Liquidator).
*   **Purpose:** This allows the Backstop DAO (if they buy the bad debt) to vote out existing management (if the share allocation is a majority) and appoint a turnaround team to fix the solar project.
