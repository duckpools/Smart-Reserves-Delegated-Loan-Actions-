# Delegated Loan Actions (DLA)

A smart contract framework for Ergo blockchain that enables users to define automated loan management actions. Users delegate specific operations to be executed by bots when predefined conditions are met.

## Overview

Delegated Loan Actions allow borrowers to set up conditional automation for their loans without giving up custody of their assets. The system works through:

1. **User-Defined Contracts**: Borrowers create spending conditions with customizable parameters
2. **Quote Oracles**: Trusted price feeds that determine collateral value
3. **Bot Execution**: Third-party bots monitor conditions and execute transactions when thresholds are met
4. **Profit Incentives**: Bots earn a fee differential (defined in R8) for successful execution

## How It Works

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   User Wallet   │────▶│  NFT Control    │────▶│   Collateral    │
│                 │     │     Box         │     │      Box        │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                               │
                               ▼
                        ┌─────────────────┐
                        │  Quote Oracle   │
                        │   (Quoter)      │
                        └─────────────────┘
                               │
                               ▼
                        ┌─────────────────┐
                        │   Bot Network   │
                        │  (Executors)    │
                        └─────────────────┘
```

## Key Components

### NFT Control Box
The NFT Control Box holds the parameters for delegated actions:

| Register | Type | Description |
|----------|------|-------------|
| R4 | `Coll[Byte]` | User's proposition bytes (borrower address) |
| R5 | `GroupElement` | User's public key for signature verification |
| R6 | `Long` | Liquidation threshold (e.g., 1200 = 120% health required) |
| R7 | `Coll[Byte]` | Quote NFT ID (oracle identifier) |
| R8 | `Int` | Fee allowance for bot profit (per 1000) |

### Collateral Box
Contains the actual loan collateral with registers:

| Register | Type | Description |
|----------|------|-------------|
| R4 | `Coll[Byte]` | Borrower address |
| R5 | `GroupElement` | User public key |
| R6 | `Long` | Buffer liquidation height |
| R7 | `Coll[Byte]` | Quote NFT ID |
| R8 | `Coll[Byte]` | Spending NFT ID (DLA control) |
| R9 | `Coll[Long]` | Loan settings: [threshold, penalty, bufferGap, minValue, _, borrowHeight, shortLoanFee, shortLoanDuration] |

### Quote Oracle
Provides price data for collateral valuation:

| Register | Description |
|----------|-------------|
| R4 | `Coll[Long]`: [borrowLimit, quotePrice, threshold, penalty, ...] |
| R9 | `Coll[Int]`: Indices for validation |

## Example: Full Repayment on Health Threshold

This example demonstrates a delegated action that fully repays a loan when health drops below a user-defined threshold.

### Contract Logic

```scala
{
    // Constants
  val CollateralContractScript = fromBase58("3nUQ6D2yMDR42riYotKRJTxEBCojq7PseCibJigyBbLR")
  val InterestNFT = fromBase58("Bi4CH9kpRyPHRcSLoUZtrez6BkTnoL1kWoVt7y57cVVw")
  val RepaymentContractScript = fromBase58("559axP89sfA5AtTY5L9qo1xwuSDSpVZeb6bCkxfsWMXP")
    val BorrowTokenDenomination = 10000000000000000L.toBigInt
    val LiquidationThresholdDenom = 1000L
    val MinimumTransactionFee = 1100000L
    val ProportionDenom = 1000L
    val feeDenom = 1000

    // Current box (the NFT control box)
    val currentScript = SELF.propositionBytes
    val currentValue = SELF.value
    val currentTokens = SELF.tokens
    val currentNFT = SELF.tokens(0)
    
    // Registers store loan control parameters
    // R4: User's proposition bytes (borrower address)
    // R5: User's public key (GroupElement) for signature verification
    // R6: Liquidation threshold (Long) - e.g., 1200 means 120% health required
    val userAddress = SELF.R4[Coll[Byte]].get
    val userPk = SELF.R5[GroupElement].get
    val liquidationThreshold = SELF.R6[Long].get
    val quoteNftId = SELF.R7[Coll[Byte]].get
    val feeAllowance = SELF.R8[Int].get


    // Find successor box - NFT is ALWAYS recreated
    val successor = OUTPUTS.filter{
        (b: Box) => b.tokens.size > 0 && b.tokens(0) == currentNFT
    }(0)
    
    // Self-preservation conditions (ALWAYS required)
    val scriptRetained = successor.propositionBytes == currentScript
    val valueRetained = successor.value >= currentValue - MinimumTransactionFee
    val tokensRetained = successor.tokens == currentTokens
    val registersRetained = (
        successor.R4[Coll[Byte]].get == userAddress &&
        successor.R5[GroupElement].get == userPk &&
        successor.R6[Long].get == liquidationThreshold &&
        successor.R7[Coll[Byte]].get == quoteNftId &&
        successor.R8[Int].get == feeAllowance
    )
    
    val selfPreserved = (
        scriptRetained &&
        valueRetained &&
        tokensRetained &&
        registersRetained
    )

    // === SPENDING PATHS ===
    
    // Path 1: Liquidation - allowed when loan health is below threshold
    val collateralBoxes = INPUTS.filter{
        (b: Box) => blake2b256(b.propositionBytes) == CollateralContractScript
    }
    
    val isValidLiquidation = if (collateralBoxes.size > 0) {
        val collateralBox = collateralBoxes(0)
        
        // Get quote NFT ID from collateral box R7
        
        // Find quote box in OUTPUTS
        val quoteBox = OUTPUTS.filter{
            (b: Box) => b.tokens.size > 0 && b.tokens(0)._1 == quoteNftId
        }(0)
        
        // Get collateral value from quote box
        // R4[Coll[Long]]: (0) borrowLimit, (1) quotePrice, (2) threshold, (3) penalty, ...
        val quoteReport = quoteBox.R4[Coll[Long]].get
        val quotePriceRaw = quoteReport(1).toBigInt  // Collateral value in pool currency
        val quotePrice = quotePriceRaw - quotePriceRaw * feeAllowance / feeDenom
        // Get borrow tokens from collateral box
        val borrowTokens = collateralBox.tokens(0)._2
        val borrowTokenId = collateralBox.tokens(0)._1
        
        // Get interest box for current borrow token value
        val interestBox = CONTEXT.dataInputs.filter{
            (b: Box) => b.tokens.size > 0 && b.tokens(0)._1 == InterestNFT
        }(0)
        val borrowTokenValue = interestBox.R5[BigInt].get
        
        // Calculate total debt in native currency
        val totalDebt = borrowTokens.toBigInt * borrowTokenValue / BorrowTokenDenomination
        
        // Calculate loan health: (quotePrice * 1000) / totalDebt
        val loanHealth = (quotePrice * LiquidationThresholdDenom.toBigInt) / totalDebt

        // Loan is unhealthy if health < threshold
        val isUnhealthy = loanHealth < liquidationThreshold.toBigInt
        
        // === Verify repayment box is created with all borrow tokens ===
        val repaymentBoxes = OUTPUTS.filter{
            (b: Box) => blake2b256(b.propositionBytes) == RepaymentContractScript
        }
        
        val validRepayment = if (repaymentBoxes.size > 0) {
            val repaymentBox = repaymentBoxes(0)
            val repaymentBorrowTokens = repaymentBox.tokens(0)
            // All borrow tokens must go to repayment box
            repaymentBorrowTokens._1 == borrowTokenId && 
            repaymentBorrowTokens._2 == borrowTokens
        } else {
            false
        }
        
        // === Calculate and verify leftover collateral to user ===
        // Proportion to user = (quotePrice - totalDebt) / quotePrice
        // User should receive at least this proportion of each collateral asset
        
        val userBoxes = OUTPUTS.filter{
            (b: Box) => b.propositionBytes == userAddress
        }
        
        val validUserShare = if (userBoxes.size > 0 && quotePrice > totalDebt) {
            val userBox = userBoxes(0)
            
            // Calculate user's proportion (scaled by ProportionDenom to avoid fractions)
            // userProportion = (quotePrice - totalDebt) * 1000 / quotePrice
            val userProportion = ((quotePrice - totalDebt) * ProportionDenom.toBigInt) / quotePrice
            
            // Collateral tokens are at index 1+ in collateral box (index 0 is borrow tokens)
            val collateralTokens = collateralBox.tokens.slice(1, collateralBox.tokens.size)
            
            // Check ERG: user should get at least proportional ERG minus tx fee
            val collateralErg = collateralBox.value
            val minUserErg = (collateralErg.toBigInt * userProportion / ProportionDenom.toBigInt) - MinimumTransactionFee.toBigInt
            val validUserErg = userBox.value.toBigInt >= minUserErg
            
            // User box tokens must match collateral tokens in same order
            // Assumes user box contains exactly the collateral tokens in the same order
            val userTokens = userBox.tokens
            
            // Must have same number of tokens
            val sameTokenCount = userTokens.size == collateralTokens.size
            
            // Zip and validate: same token IDs and sufficient amounts
            val tokenPairs = collateralTokens.zip(userTokens)
            val validUserTokens = tokenPairs.forall{
                (pair: ((Coll[Byte], Long), (Coll[Byte], Long))) =>
                val collateralToken = pair._1
                val userToken = pair._2
                
                val tokenId = collateralToken._1
                val collateralAmount = collateralToken._2
                val minUserAmount = (collateralAmount.toBigInt * userProportion) / ProportionDenom.toBigInt
                
                // Token ID must match (same ordering assumed)
                val sameTokenId = userToken._1 == tokenId
                // Amount must be at least the proportional share
                val sufficientAmount = userToken._2.toBigInt >= minUserAmount
                
                sameTokenId && sufficientAmount
            }
            
            validUserErg && sameTokenCount && validUserTokens
        } else if (quotePrice <= totalDebt) {
            // No leftover - debt equals or exceeds collateral value
            // User gets nothing, which is valid
            true
        } else {
            false
        }
        
        isUnhealthy
    } else {
        false
    }
    
    // Path 2: User signature - owner can always spend
    val userAuthorized = proveDlog(userPk)

    // Final: Self-preservation AND (liquidation conditions OR user signature)
    sigmaProp(selfPreserved) && (sigmaProp(isValidLiquidation) || userAuthorized)
}
```

### How This Contract Works

1. **User Setup**: User creates an NFT control box with:
   - Their address and public key
   - A liquidation threshold (e.g., 1200 = 120%)
   - A quote oracle NFT ID
   - A fee allowance for bot profit

2. **Bot Monitoring**: Bots continuously monitor loan health by:
   - Fetching current collateral price from the quote oracle
   - Calculating total debt using interest box data
   - Computing loan health ratio

3. **Execution**: When `loanHealth < liquidationThreshold`:
   - Bot constructs a transaction that repays the full loan
   - User receives proportional leftover collateral
   - Bot keeps the fee differential as profit

4. **User Override**: The user can always spend with their signature, bypassing automated conditions.

## Additional Delegated Action Ideas

### Auto-Rebalancing
Automatically add more collateral when health ratio drops to a warning level (before liquidation threshold).

```
Trigger: health < warningThreshold && health > liquidationThreshold
Action: Add collateral from user's designated reserve box
Result: Health ratio increases, preventing liquidation
```

### Take Profit
Automatically repay portions of the loan and withdraw collateral when collateral value rises above a target.

```
Trigger: collateralValue > takeProfitThreshold
Action: Partial repayment + proportional collateral withdrawal
Result: User realizes gains, reduces exposure
```

### Interest Rate Hedging
Automatically refinance to a different pool if interest rates become more favorable.

```
Trigger: currentPoolRate > alternativePoolRate + minDifferential
Action: Full repayment to current pool + new borrow from better pool
Result: User gets better interest rate
```

### Time-Based Actions
Auto-repay or auto-liquidate after a specific block height regardless of health ratio.

```
Trigger: HEIGHT > targetBlockHeight
Action: Full repayment or graceful liquidation
Result: Loan closed by deadline
```

### Cascading Liquidation
Partial liquidation in stages as health deteriorates, rather than all-or-nothing.

```
Trigger: health < threshold[N] where N = 1, 2, 3...
Action: Liquidate percentage[N] of collateral
Result: Gradual deleveraging, better UX
```

## Bot Integration

### Monitoring Loop

```python
def monitor_loans():
    while True:
        # 1. Fetch all DLA boxes from blockchain
        dla_boxes = fetch_dla_boxes()
        
        for box in dla_boxes:
            # 2. Get quote from oracle
            quote = fetch_quote(box.quote_nft_id)
            
            # 3. Calculate current health
            health = calculate_health(box, quote)
            
            # 4. Check if action threshold met
            if health < box.liquidation_threshold:
                # 5. Calculate if profitable after fee
                profit = calculate_profit(box, quote)
                
                if profit > MIN_PROFIT:
                    # 6. Execute transaction
                    execute_liquidation(box, quote)
        
        sleep(POLL_INTERVAL)
```

### Profit Calculation

Bots earn profit from the fee allowance (R8):

```
quotePrice = rawQuotePrice - (rawQuotePrice * feeAllowance / 1000)
botProfit = rawQuotePrice - quotePrice
```

Example: With `feeAllowance = 10` (1%):
- Raw collateral value: 1000 ERG
- Adjusted quote: 990 ERG
- Bot profit margin: 10 ERG

## Security Considerations

1. **Quote Oracle Trust**: Users should only use trusted, official quoters to prevent price manipulation
2. **Self-Preservation**: The NFT control box must be recreated with identical parameters
3. **User Override**: Users can always spend with their signature, maintaining control
4. **Proportional Returns**: Users receive their fair share of remaining collateral
5. **Buffer Mechanisms**: Built-in delays prevent flash loan attacks

## Collateral Contract Reference

The full collateral contract script supports multiple operations:

| Operation | Description |
|-----------|-------------|
| Partial Repay | Reduce loan amount while maintaining collateral |
| Prep Liquidation | Set buffer before liquidation execution |
| Reset Liquidate | Cancel pending liquidation if health recovers |
| Adjust Collateral | Modify collateral settings with NFT proof |
| Full Liquidation | Execute complete loan closure |
| Full Repayment | User-initiated complete loan repayment |

See the full contract source for implementation details.
