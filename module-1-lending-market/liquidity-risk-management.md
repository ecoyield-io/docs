# Liquidity Risk Management

Liquidity risk management is the cornerstone of the EcoYield protocol's safety architecture, implementing multiple layers of protection to ensure the protocol can meet its obligations even under extreme market stress conditions.

## Understanding Liquidity Risk in RWA Lending

### Primary Risk Factors

**Asset-Liability Mismatch**
- **Liabilities**: Daily withdrawal requests from retail lenders
- **Assets**: Illiquid renewable energy projects with 15-25 year lifecycles
- **Revenue Streams**: Seasonal and weather-dependent cash flows
- **Market Conditions**: Volatile crypto markets affecting stablecoin availability

**Systemic Risk Factors**
- **Market-Wide Stress**: Simultaneous withdrawals across multiple protocols
- **Regulatory Changes**: Sudden compliance requirements
- **Technical Failures**: Oracle malfunctions or smart contract bugs
- **Counterparty Risk**: Borrower defaults or delayed repayments

### Risk Quantification

**Liquidity at Risk (LaR) Calculation**
The protocol calculates risk using statistical methods:
- Daily risk measures potential withdrawal spikes
- Weekly and monthly risks scale up from daily calculations
- This helps ensure adequate reserves for different time horizons

**Stress Testing Scenarios**
The system tests against various risk scenarios:
- Sudden increases in borrowing demand
- Multiple times the normal withdrawal volume
- Delays in borrower repayments
- Asset price fluctuations affecting collateral values
- These tests ensure the protocol can survive extreme market conditions

## Multi-Layered Risk Management Framework

### Layer 1: Structural Protections

**Hard Utilization Cap**
The protocol enforces strict borrowing limits:
- Maximum utilization capped at 85% of all deposits
- Any loan request that would exceed this limit is automatically rejected
- This ensures minimum liquidity is always available for withdrawals

**Minimum Reserve Requirement**
The system maintains protective reserves:
- At least 15% of all deposits must remain un-lent
- Before any withdrawal, system verifies sufficient reserves exist
- This protects against sudden liquidity shortages

**Borrowing Concentration Limits**
To reduce systemic risk, the protocol limits exposure:
- No single borrower can represent more than 20% of total loans
- Diversification across multiple borrowers reduces default risk
- This prevents any one borrower's problems from affecting the entire system

### Layer 2: Dynamic Controls

**Adaptive Reserve Requirements**
The reserve system adjusts automatically based on market conditions:
- Base requirement of 15% during normal times
- Increases by 25% during high volatility periods
- Increases by 50% during market stress conditions
- This dynamic approach ensures appropriate protection levels at all times

**Variable Withdrawal Limits**
Withdrawal limits adjust based on system health:
- Base limit of 10% of user's balance during normal conditions
- Reduced by 50% when utilization exceeds 80%
- Reduced by 75% when circuit breaker is active
- These graduated restrictions help preserve liquidity during stress periods

**Liquidity-Adjusted Interest Rates**
Borrowing rates include liquidity premiums:
- When reserves fall below 20%, borrowing costs increase by 50%
- When reserves fall below 30%, borrowing costs increase by 25%
- This incentivizes behavior that restores healthy liquidity levels
- Higher costs discourage additional borrowing when liquidity is scarce

### Layer 3: Crisis Management

**Progressive Circuit Breakers**
The system uses graduated protection levels:
- **Warning Level**: Activated at 80% utilization or 20% reserves
- **Critical Level**: Activated at 85% utilization or 15% reserves  
- **Emergency Level**: Activated at 90% utilization or 10% reserves
- Each level imposes increasingly strict restrictions to protect the system
- Circuit breakers automatically deactivate when conditions improve

**Emergency Liquidity Facilities**
The protocol has backup liquidity sources:
- Special arrangements with emergency liquidity providers
- Maximum borrowing limits for emergency situations
- Tracking of current emergency debt levels
- Automatic repayment when normal liquidity is restored
- This ensures the protocol can meet obligations even during extreme stress

## Withdrawal Risk Management

### Pro-Rata Allocation Algorithm
When withdrawal demand exceeds available liquidity:

```solidity
function processProRataWithdrawals() internal {
    uint256 totalAvailable = calculateAvailableLiquidity();
    
    // Calculate fulfillment ratio
    uint256 fulfillmentRatio = (totalAvailable * 10000) / totalPendingWithdrawals;
    
    // Process each withdrawal request
    for (uint256 i = 0; i < withdrawalRequests.length; i++) {
        WithdrawalRequest memory request = withdrawalRequests[i];
        
        uint256 fulfillableAmount = (request.amount * fulfillmentRatio) / 10000;
        
        if (fulfillableAmount >= MIN_WITHDRAWAL_AMOUNT) {
            _processWithdrawal(request.user, fulfillableAmount);
        } else {
            // Rollover to next epoch
            _rolloverWithdrawal(request.user, request.amount);
        }
    }
}
```

### Withdrawal Queuing System
Priority-based processing of withdrawal requests:

```solidity
enum WithdrawalPriority { LOW, MEDIUM, HIGH, EMERGENCY }

struct QueuedWithdrawal {
    address user;
    uint256 amount;
    WithdrawalPriority priority;
    uint256 timestamp;
    uint256 rolloverCount;
}

mapping(WithdrawalPriority => uint256) public priorityWeights = [
    uint256(1),   // LOW
    uint256(2),   // MEDIUM  
    uint256(5),   // HIGH
    uint256(10)   // EMERGENCY
];

function calculateWithdrawalPriority(QueuedWithdrawal memory _withdrawal) 
    internal pure returns (uint256) {
    
    uint256 baseScore = priorityWeights[_withdrawal.priority] * 1000;
    
    // Bonus points for long wait times
    uint256 waitBonus = (block.timestamp - _withdrawal.timestamp) / 1 days * 10;
    
    // Penalty for multiple rollovers
    uint256 rolloverPenalty = _withdrawal.rolloverCount * 50;
    
    return baseScore + waitBonus - rolloverPenalty;
}
```

## Monitoring and Alerting

### Real-Time Risk Dashboard
```solidity
struct RiskMetrics {
    uint256 currentUtilization;
    uint256 reserveRatio;
    uint256 dailyWithdrawalVolume;
    uint256 weeklyWithdrawalGrowth;
    uint256 borrowerConcentration;
    uint256 protocolLiquidityScore;
}

function getRiskMetrics() external view returns (RiskMetrics memory) {
    return RiskMetrics({
        currentUtilization: currentUtilization,
        reserveRatio: ((totalDeposits - totalBorrowed) * 10000) / totalDeposits,
        dailyWithdrawalVolume: calculateDailyWithdrawalVolume(),
        weeklyWithdrawalGrowth: calculateWeeklyWithdrawalGrowth(),
        borrowerConcentration: calculateMaxBorrowerConcentration(),
        protocolLiquidityScore: calculateLiquidityScore()
    });
}
```

### Automated Alert System
```solidity
event LiquidityAlert(
    uint256 indexed level,        // 1=Warning, 2=Critical, 3=Emergency
    string description,
    uint256 timestamp,
    bytes32 dataHash
);

The liquidity health monitoring works automatically:
- Continuously checks key risk indicators like reserve ratios and utilization
- Issues warnings when reserves drop below 20%
- Issues critical alerts when utilization exceeds 85%
- Triggers emergency alerts for critical liquidity shortages
- All alerts include detailed data for analysis and response
```

## Stress Testing Framework

### Scenario Analysis
Stress testing simulates various crisis scenarios:
- Models sudden increases in borrowing demand
- Projects withdrawal spikes during market stress
- Accounts for delayed borrower repayments
- Compares available liquidity to total obligations
- Returns whether the protocol would survive each scenario
- This helps ensure the system can handle extreme market conditions

### Continuous Risk Assessment
The risk assessment system evaluates multiple factors:
- Utilization levels: Higher utilization means higher risk
- Reserve ratios: Lower reserves mean higher risk
- Borrower concentration: Higher concentration means higher risk
- Market volatility: More volatile periods mean higher risk
- Each factor contributes to an overall risk score for monitoring

## Recovery Procedures

### Gradual Recovery Plan
The recovery mode follows a structured approach:
**Phase 1: Immediate Protection**
- Activate emergency circuit breakers
- Suspend all borrowing activities
- Focus on preserving existing liquidity

**Phase 2: Liquidity Restoration (24-48 hours)**
- Access emergency liquidity facilities
- Prioritize withdrawal processing
- Restore confidence in the system

**Phase 3: Gradual Normalization (7-14 days)**
- Carefully resume limited borrowing
- Monitor system response
- Return to normal operations when safe

This comprehensive liquidity risk management framework ensures the EcoYield protocol can maintain stability and meet its obligations under a wide range of market conditions while protecting all participants from extreme liquidity events.