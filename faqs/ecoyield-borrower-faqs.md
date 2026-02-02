# Borrower FAQs

## What is a Sponsor Bond and why do I need one?
To eliminate adverse selection and ensure high-quality deal flow, all Borrowers (or Deal Sponsors) must deposit a **Sponsor Bond** into the Junior Tranche of their lending pool. This capital acts as "Skin in the Game"—it is the first to be slashed in the event of a default, protecting the senior lenders and aligning your interests with the protocol's success.

## How do revolving credit lines work on-chain?
Once your SPV is tokenized and the Lending Pool is established, you can draw down capital as needed, up to your approved LTV (Loan-to-Value) limit. As you repay the principal via the Loan Manager, your available credit "revolves," allowing you to redeploy capital for new equipment or projects without needing to re-originate the entire loan.

## What is a "Loan Manager" and why do I have one?
A Loan Manager is a unique, single-tenant smart contract deployed specifically for your project. It acts as your SPV's "Smart Wallet" on-chain, holding your tokenized collateral in escrow and managing your specific debt accounting. This ensures your project’s risk is completely isolated from other borrowers.

## What happens if I default? (Stepped-In Governance)
The protocol uses a two-tier liquidation system. If your loan's health factor drops below 1.0, the protocol triggers **Stepped-In Governance** (via the Master Lending Agreement). This allows the Backstop DAO to fire the existing SPV manager and appoint a new one, or sell the underlying assets to recover funds. Your Sponsor Bond will be the first capital slashed to cover losses.

## What asset classes does EcoYield accept?
While we are optimized for **Renewable Infrastructure** (Solar, Wind, BESS) and **AI Compute** (GPUs, Servers), we accept any income-generating private asset that can be wrapped in a legal SPV and tokenized via the ERC-3643 standard.

## How are my assets valued?
Valuations are performed using **Discounted Cash Flow (DCF)** methodologies and are validated by whitelisted third-party auditors. For many assets, we also integrate **IoT Oracles** (e.g., solar inverter data, GPU telemetry) to provide real-time, tamper-proof performance verification.