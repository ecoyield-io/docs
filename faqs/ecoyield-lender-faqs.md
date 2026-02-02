# Lender FAQs

## What is the difference between ecoUSD and Lending Pools?
*   **ecoUSD (Senior):** Designed for passive lenders seeking institutional-grade safety. Your capital is deployed into the **Senior Tranche** of multiple pools, protected by a Junior buffer. It offers near-instant liquidity via a 10-20% T-Bill buffer.
*   **Lending Pools (Junior):** Designed for active lenders seeking higher, leveraged yields. You deposit into the **Junior Tranche** of specific projects, taking on "first-loss" risk in exchange for a larger share of the project's returns.

## How is my capital protected?
The protocol uses a multi-layered "On-Chain CLO" safety net:
1.  **Sponsor Bond:** The Deal Sponsor's capital is the first to be lost.
2.  **Junior Tranche Buffer:** Junior lenders provide a 20-25% equity cushion that protects senior (ecoUSD) lenders.
3.  **Waterfall Distribution:** Senior interest and principal are paid first in every repayment cycle.
4.  **Stepped-In Governance:** The protocol can take control of the physical assets (via SPV shares) immediately upon default.

## What is the 90-day Epoch/Interval Queue?
To match the duration of physical assets (which aren't liquid 24/7) with DeFi capital, individual Lending Pools use an **Interval Queue System**. This means that while you earn yield continuously, withdrawals are processed in quarterly batches (epochs) to ensure the protocol never has to "fire sale" a solar farm or GPU cluster to meet a withdrawal request.

## How does ecoUSD offer "instant" withdrawals?
ecoUSD maintains a **Liquid Buffer** of 10-20% in highly liquid on-chain assets (like Tokenized T-Bills). This allows most users to withdraw their USDC immediately without waiting for the 90-day pool epochs. If withdrawal demand exceeds the buffer, users may then be queued for the next epoch.

## Where does the yield come from?
Yield is generated from real-world economic activity:
*   **GPU Leasing:** AI companies paying for high-performance compute time.
*   **Energy Sales:** Revenue from Power Purchase Agreements (PPAs) or selling clean energy back to the grid.
*   **Interest:** Borrowers pay interest on their revolving credit lines, just like a traditional bank loan.

## How can I track my investment?
Every loan is transparent on-chain. You can view the **Loan Manager** for any project to see its current Health Factor, LTV, and even real-time performance data from **IoT Oracles** (e.g., how much energy a solar farm is currently producing).