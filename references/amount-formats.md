# Amount Formats

This guide explains the flexible amount input system used by the OpenClaw Wallet SDK.

## Overview

The SDK accepts multiple amount formats for intuitive trading:

| Format | Example | Description |
|--------|---------|-------------|
| Decimal | `"1.5"` | Exact token amount |
| USD | `"$100"` | Dollar value |
| USD (alt) | `"100usd"` | Dollar value (alternative) |
| Percentage | `"50%"` | Percentage of balance |
| Max | `"max"` | Entire balance |
| Max (alt) | `"all"` | Entire balance (alternative) |

## Decimal Amounts

The most precise format—specify exactly how many tokens.

```typescript
// Swap exactly 1.5 SOL
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '1.5'
});

// Transfer exactly 0.01 ETH
await client.trading.transfer({
  token: 'ETH',
  amount: '0.01',
  to: 'address'
});
```

### Precision Notes

- Respects token decimals (SOL: 9, USDC: 6, ETH: 18)
- Excess precision is truncated, not rounded
- Use strings to avoid floating-point issues

```typescript
// Good
amount: '0.123456789'  // String
// Avoid
amount: 0.123456789    // Number might lose precision
```

## USD Amounts

Specify value in US dollars—automatically converted at current price.

```typescript
// Swap $100 worth of SOL
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '$100'
});

// Alternative format
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '100usd'
});
```

### How USD Conversion Works

1. Fetch current token price
2. Calculate: `tokenAmount = usdAmount / price`
3. Execute with calculated token amount

```
User: "$100 of SOL"
SOL price: $150
Calculation: $100 / $150 = 0.667 SOL
Executed: Swap 0.667 SOL
```

### USD Format Variants

All equivalent:
- `"$100"` - Dollar sign prefix
- `"$100.00"` - With cents
- `"100usd"` - Suffix (case insensitive)
- `"100USD"` - Uppercase suffix

### Price Slippage Warning

USD amounts convert at the moment of execution. For volatile tokens:
- Get a quote first to see actual token amount
- Consider using decimal for precise control

## Percentage Amounts

Swap or transfer a percentage of your balance.

```typescript
// Swap half of SOL balance
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '50%'
});

// Swap 25% of BONK holdings
await client.trading.swap({
  inputToken: 'BONK',
  outputToken: 'SOL',
  amount: '25%'
});
```

### How Percentage Works

1. Fetch current balance of input token
2. Calculate: `amount = balance * (percentage / 100)`
3. Execute with calculated amount

```
User: "50% of SOL"
SOL balance: 10 SOL
Calculation: 10 × 0.5 = 5 SOL
Executed: Swap 5 SOL
```

### Percentage Considerations

- Based on balance at execution time
- For native tokens (SOL/ETH), leaves gas buffer
- `"100%"` is equivalent to `"max"`

## Max/All Amounts

Swap or transfer entire balance.

```typescript
// Swap all SOL
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: 'max'
});

// Alternative
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: 'all'
});
```

### Gas Buffer

For native tokens (SOL, ETH), "max" leaves a small buffer for gas:

| Chain | Native Token | Gas Buffer |
|-------|--------------|------------|
| Solana | SOL | ~0.001 SOL |
| Ethereum | ETH | ~0.01 ETH |
| Base | ETH | ~0.001 ETH |
| Arbitrum | ETH | ~0.001 ETH |

For non-native tokens (USDC, BONK), "max" uses the full balance.

### Max Format Variants

Equivalent options:
- `"max"` - Lowercase
- `"MAX"` - Uppercase
- `"all"` - Alternative keyword
- `"ALL"` - Uppercase alternative

## Format Selection Guide

| Scenario | Recommended Format |
|----------|-------------------|
| Precise trade | Decimal (`"1.5"`) |
| "I have $100 to spend" | USD (`"$100"`) |
| "Sell half my position" | Percentage (`"50%"`) |
| "Exit entire position" | Max (`"max"`) |
| DCA fixed dollar amount | USD (`"$50"`) |
| Rebalancing portfolio | Percentage (`"25%"`) |

## Combining with Quotes

Always get a quote to see what you'll actually receive:

```typescript
// User says "swap $100 of SOL"
const quote = await client.trading.getSwapQuote({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '$100'
});

// Show user:
// "Swapping 0.667 SOL (~$100) for ~99.50 USDC"
console.log(`Swapping ${quote.inputAmount} SOL for ${quote.outputAmount} USDC`);

// Then execute with same parameters
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '$100'
});
```

## Error Cases

| Input | Error |
|-------|-------|
| `"0"` | Zero amount not allowed |
| `"-1"` | Negative amounts not allowed |
| `"101%"` | Over 100% not allowed |
| `"abc"` | Invalid format |
| `""` | Empty amount |
| `"$"` | Missing value |

## User Communication

When users specify amounts, confirm what will actually happen:

### Decimal
```
User: "Swap 1.5 SOL for USDC"
Agent: "Swapping 1.5 SOL for ~224.25 USDC"
```

### USD
```
User: "Buy $100 of BONK"
Agent: "Swapping ~0.667 SOL ($100) for ~45M BONK"
```

### Percentage
```
User: "Sell half my BONK"
Agent: "Your BONK balance: 90M
        Selling 45M BONK (50%) for ~0.33 SOL"
```

### Max
```
User: "Sell all my BONK"
Agent: "Selling entire BONK balance (90M tokens) for ~0.66 SOL"
```

## Best Practices

1. **Always show quotes** - Let users see converted amounts before execution
2. **Explain gas buffers** - When using "max" with native tokens
3. **Warn about volatility** - USD amounts fluctuate with price
4. **Confirm large percentages** - Double-check before "max" or high %
5. **Use strings** - Avoid JavaScript number precision issues

## Technical Notes

### Type Definition

```typescript
type FlexibleAmount = string;

// Valid patterns:
// /^\d+\.?\d*$/           - Decimal (1.5, 100)
// /^\$\d+\.?\d*$/         - USD prefix ($100, $100.50)
// /^\d+\.?\d*usd$/i       - USD suffix (100usd, 100USD)
// /^\d+\.?\d*%$/          - Percentage (50%, 100%)
// /^(max|all)$/i          - Max (max, MAX, all, ALL)
```

### Parsing Logic (Conceptual)

```typescript
function parseAmount(amount: string, balance: number, price: number): number {
  if (amount.match(/^(max|all)$/i)) {
    return balance;
  }
  if (amount.endsWith('%')) {
    const pct = parseFloat(amount) / 100;
    return balance * pct;
  }
  if (amount.startsWith('$') || amount.toLowerCase().endsWith('usd')) {
    const usd = parseFloat(amount.replace(/[$usd]/gi, ''));
    return usd / price;
  }
  return parseFloat(amount);
}
```
