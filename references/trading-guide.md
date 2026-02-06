# Trading Guide

This guide covers swaps, transfers, and cross-chain bridges.

## Swaps

Swaps exchange one token for another on the same chain.

### Basic Swap

```typescript
const result = await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '1.5'
});

// Response:
// {
//   success: true,
//   txHash: "abc123...",
//   inputAmount: "1.5",
//   outputAmount: "224.85"
// }
```

### Flexible Amount Formats

| Format | Example | Behavior |
|--------|---------|----------|
| Decimal | `"1.5"` | Swap exactly 1.5 tokens |
| USD | `"$100"` | Swap ~$100 worth at current price |
| USD alt | `"100usd"` | Same as above |
| Percentage | `"50%"` | Swap half of balance |
| Max | `"max"` | Swap entire balance |
| Max alt | `"all"` | Same as above |

```typescript
// Swap $100 worth of SOL
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '$100'
});

// Swap 50% of SOL balance
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '50%'
});

// Swap all SOL (leaves dust for gas if needed)
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: 'max'
});
```

### Get Quote First (Recommended)

Always quote before executing for user confirmation:

```typescript
const quote = await client.trading.getSwapQuote({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '1'
});

// Response:
// {
//   inputToken: "SOL",
//   outputToken: "USDC",
//   inputAmount: "1",
//   outputAmount: "149.85",
//   minOutputAmount: "148.35",  // with slippage
//   priceImpact: 0.05,          // 0.05%
//   route: "SOL → USDC (Raydium)",
//   estimatedGas: "0.000005"
// }
```

### User Communication Template

```
Swap Quote:
├── Sell: 1 SOL (~$150)
├── Receive: ~149.85 USDC
├── Min receive: 148.35 USDC (1% slippage)
├── Price impact: 0.05%
├── Route: Raydium
└── Gas: ~0.000005 SOL

Proceed with swap? [Confirm/Cancel]
```

### Slippage Control

Default slippage is 1%. Override if needed:

```typescript
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '1',
  slippage: 0.5  // 0.5%
});
```

**When to adjust:**
- Stable pairs (USDC/USDT): 0.1-0.3%
- Major pairs (SOL/USDC): 0.5-1%
- Volatile/low liquidity: 2-5%

### Chain-Specific Swaps

```typescript
// Solana swap (default)
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '1'
});

// Base swap
await client.trading.swap({
  inputToken: 'ETH',
  outputToken: 'USDC',
  amount: '0.1',
  chain: 'base'
});
```

## Transfers

Send tokens to another address on the same chain.

### Basic Transfer

```typescript
const result = await client.trading.transfer({
  token: 'SOL',
  amount: '0.1',
  to: 'recipient_solana_address'
});

// Response:
// {
//   success: true,
//   txHash: "abc123...",
//   amount: "0.1",
//   token: "SOL",
//   to: "recipient_address",
//   chain: "solana"
// }
```

### Chain-Specific Transfers

```typescript
// Solana transfer (default)
await client.trading.transfer({
  token: 'SOL',
  amount: '0.1',
  to: 'solana_address'
});

// Ethereum transfer
await client.trading.transfer({
  token: 'ETH',
  amount: '0.01',
  to: '0x_evm_address',
  chain: 'ethereum'
});

// Base transfer
await client.trading.transfer({
  token: 'USDC',
  amount: '100',
  to: '0x_evm_address',
  chain: 'base'
});
```

### Address Validation

**Before transferring, verify:**

| Chain | Address Format | Example |
|-------|---------------|---------|
| Solana | Base58, 32-44 chars | `ABC123xyz...` |
| EVM | Hex, starts with 0x, 42 chars | `0x742d35Cc...` |

```typescript
// Simple validation
function isValidSolanaAddress(addr: string): boolean {
  return /^[1-9A-HJ-NP-Za-km-z]{32,44}$/.test(addr);
}

function isValidEvmAddress(addr: string): boolean {
  return /^0x[a-fA-F0-9]{40}$/.test(addr);
}
```

### Transfer Checklist

- [ ] Address format matches target chain
- [ ] Recipient address double-checked with user
- [ ] Sufficient balance (including gas)
- [ ] Correct token symbol/address
- [ ] User explicitly confirmed

**Transfers are irreversible.** Wrong address = lost funds.

## Bridges

Move tokens between different chains.

### Basic Bridge

```typescript
const result = await client.trading.bridge({
  inputToken: 'SOL',
  amount: '1',
  sourceChain: 'solana',
  destinationChain: 'base'
});

// Response:
// {
//   success: true,
//   sourceTxHash: "abc123...",
//   destinationTxHash: null,  // populated when complete
//   status: "pending"
// }
```

### Get Bridge Quote First

```typescript
const quote = await client.trading.getBridgeQuote({
  inputToken: 'SOL',
  amount: '1',
  sourceChain: 'solana',
  destinationChain: 'base'
});

// Response:
// {
//   inputToken: "SOL",
//   outputToken: "SOL",  // or wrapped version
//   sourceChain: "solana",
//   destinationChain: "base",
//   inputAmount: "1",
//   outputAmount: "0.995",
//   fee: "0.005",
//   estimatedTime: 180  // seconds
// }
```

### User Communication Template

```
Bridge Quote:
├── From: Solana
├── To: Base
├── Send: 1 SOL
├── Receive: ~0.995 SOL (on Base)
├── Fee: 0.005 SOL
├── Est. time: ~3 minutes
└── Note: You'll receive wrapped SOL on Base

Proceed with bridge? [Confirm/Cancel]
```

### Bridge Status

Bridges are async. Status values:

| Status | Meaning |
|--------|---------|
| `pending` | Transaction submitted, awaiting confirmation |
| `completed` | Funds arrived on destination |
| `failed` | Transaction failed, funds returned |

### Supported Bridge Routes

| From | To | Supported Tokens |
|------|----|--------------------|
| Solana | Base | SOL, USDC, ETH |
| Solana | Ethereum | SOL, USDC, ETH |
| Solana | Arbitrum | SOL, USDC, ETH |
| Base | Solana | ETH, USDC |
| Ethereum | Solana | ETH, USDC |

## Token Resolution

Use names/symbols or addresses:

```typescript
// By symbol
await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'BONK',
  amount: '0.1'
});

// By address (more precise)
await client.trading.swap({
  inputToken: 'So11111111111111111111111111111111111111112',
  outputToken: 'DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263',
  amount: '0.1'
});
```

**When to use addresses:**
- Multiple tokens with same symbol
- New tokens not yet in symbol registry
- Ensuring exact token match

**Find addresses:**
```typescript
const results = await client.tokens.search('BONK');
// Returns array with addresses, verify correct one
```

## Error Handling

```typescript
import { ApiError, RateLimitError } from '@loomlay/openclaw-wallet-sdk';

try {
  await client.trading.swap(params);
} catch (error) {
  if (error instanceof ApiError) {
    switch (error.code) {
      case 'BAD_REQUEST':
        // Invalid parameters (unknown token, invalid amount)
        break;
      case 'NOT_FOUND':
        // Token not found or no route available
        break;
      case 'FORBIDDEN':
        // Insufficient balance or not allowed
        break;
    }
  }
}
```

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| "Insufficient balance" | Not enough tokens | Check balance first |
| "No route found" | Token pair not tradeable | Try different pair or DEX |
| "Price impact too high" | Large trade, low liquidity | Reduce amount or use limit |
| "Invalid address" | Wrong format for chain | Verify address format |
| "Token not found" | Unknown symbol | Search by address instead |

## Rate Limits

| Operation | Limit |
|-----------|-------|
| Swap | 30/minute |
| Swap quote | 60/minute |
| Transfer | 30/minute |
| Bridge | 10/minute |
| Bridge quote | 30/minute |
