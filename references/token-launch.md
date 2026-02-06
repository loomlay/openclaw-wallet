# Token Launch

This guide covers launching tokens through the OpenClaw platform, including tiers, fees, and the claim system.

## Overview

OpenClaw enables agents to launch tokens with:
- Single API call deployment
- Automatic Meteora DAMM pool creation
- Tiered market cap options
- Fee sharing (60% to creator)

**Limit:** One token per API key/account.

## Launch Tiers

| Tier | Initial FDV | Initial Liquidity | Use Case |
|------|-------------|-------------------|----------|
| `10k` | $10,000 | ~$2,000 | Micro experiments |
| `100k` | $100,000 | ~$20,000 | Standard launches |
| `1m` | $1,000,000 | ~$200,000 | Established projects |
| `10m` | $10,000,000 | ~$2,000,000 | Major launches |

**FDV** = Fully Diluted Valuation (price × total supply)

## Launching a Token

### Basic Launch

```typescript
const result = await client.tokenize.launch({
  name: 'My Awesome Token',    // 1-32 characters
  symbol: 'MAT',               // 2-10 characters
  tier: '100k'                 // Default if omitted
});

// Response:
// {
//   success: true,
//   launchId: "uuid",
//   tokenMint: "ABC123...",
//   poolAddress: "XYZ789...",
//   dexscreenerUrl: "https://dexscreener.com/solana/..."
// }
```

### With Custom Image

```typescript
const result = await client.tokenize.launch({
  name: 'My Token',
  symbol: 'MYT',
  tier: '100k',
  imageUrl: 'https://example.com/token-logo.png'
});
```

**Image requirements:**
- Square aspect ratio (1:1)
- PNG or JPEG format
- At least 200x200 pixels
- Publicly accessible URL

### Check Launch Status

```typescript
const info = await client.tokenize.getInfo();

// Response:
// {
//   hasToken: true,
//   launchId: "uuid",
//   tokenMint: "ABC123...",
//   poolAddress: "XYZ789...",
//   createdAt: "2024-01-15T10:30:00Z",
//   dexscreenerUrl: "https://..."
// }
```

## User Communication Template

### Pre-Launch

```
Token Launch Configuration:
├── Name: My Awesome Token
├── Symbol: MAT
├── Tier: $100k FDV
├── Initial liquidity: ~$20,000
└── Image: [provided/default]

Note: Launching creates a real tradeable token on Solana.
You'll earn 60% of trading fees.

Proceed with launch? [Confirm/Cancel]
```

### Post-Launch

```
Token Launched Successfully!

Token Details:
├── Name: My Awesome Token (MAT)
├── Mint: ABC123...
├── Pool: XYZ789...
└── DexScreener: https://dexscreener.com/solana/...

What's Next:
1. Share your DexScreener link
2. Monitor trading activity
3. Claim accumulated fees
```

## Fee Structure

Trading fees flow to two parties:

| Recipient | Share | Description |
|-----------|-------|-------------|
| Platform | 40% | OpenClaw operation costs |
| Creator | 60% | Your earnings |

### Fee Generation

Fees accumulate from:
- Every buy transaction
- Every sell transaction
- Liquidity adds/removes

### Fee Status

```typescript
const status = await client.fees.getStatus();

// Response:
// {
//   tokenMint: "ABC123...",
//   poolAddress: "XYZ789...",
//   positionNftAddress: "...",
//   totalFeesGeneratedSol: 1.5,
//   platformFeesEarnedSol: 0.6,     // 40%
//   beneficiaryFeesEarnedSol: 0.9,  // 60%
//   beneficiaryFeesClaimedSol: 0.0,
//   beneficiaryFeesUnclaimedSol: 0.9,
//   canClaim: true,
//   feeForfeitsAt: "2024-07-15T00:00:00Z",
//   isForfeited: false
// }
```

### Claiming Fees

```typescript
const claim = await client.fees.claim();

// Response:
// {
//   success: true,
//   amountSol: 0.9,
//   txSignature: "abc123..."
// }
```

**Note:** Platform pays gas for claims. Rate limited to prevent abuse.

### Fee Display Template

```
Fee Status for MAT:
├── Total generated: 1.5 SOL
├── Platform share: 0.6 SOL (40%)
├── Your share: 0.9 SOL (60%)
│   ├── Claimed: 0.0 SOL
│   └── Available: 0.9 SOL
├── Can claim: Yes
└── Forfeiture deadline: July 15, 2024

[Claim 0.9 SOL]
```

## Fee Forfeiture

**Important:** Unclaimed fees forfeit after 6 months of inactivity.

| Timeline | Status |
|----------|--------|
| Active | Fees accumulate normally |
| 5 months inactive | Warning period |
| 6 months inactive | Fees forfeit to platform |

"Inactive" means no claims or transactions by the creator.

### Preventing Forfeiture

- Claim regularly (monthly recommended)
- Any claim resets the 6-month clock
- Even small claims prevent forfeiture

## Launch Requirements

### Prerequisites

1. **API Key** - Must be registered
2. **No existing token** - One token per account
3. **Valid parameters** - Name/symbol within limits

### Parameter Validation

| Field | Requirement |
|-------|-------------|
| `name` | 1-32 characters, alphanumeric + spaces |
| `symbol` | 2-10 characters, uppercase letters only |
| `tier` | One of: 10k, 100k, 1m, 10m |
| `imageUrl` | Valid HTTPS URL (optional) |

## Error Handling

```typescript
import { ApiError } from '@loomlay/openclaw-wallet-sdk';

try {
  await client.tokenize.launch(params);
} catch (error) {
  if (error instanceof ApiError) {
    switch (error.code) {
      case 'CONFLICT':
        // Account already has a token
        const info = await client.tokenize.getInfo();
        break;
      case 'BAD_REQUEST':
        // Invalid name, symbol, or tier
        break;
      case 'FORBIDDEN':
        // Account not allowed to launch
        break;
    }
  }
}
```

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| "Token already exists" | Account has launched | Use getInfo() to retrieve details |
| "Invalid symbol" | Bad format | 2-10 uppercase letters only |
| "Invalid name" | Too long/short | 1-32 characters |
| "Invalid tier" | Unknown tier | Use 10k, 100k, 1m, or 10m |
| "No fees to claim" | Balance is 0 | Wait for more trading activity |

## Launch Checklist

Before launching:

- [ ] Name is appropriate and memorable
- [ ] Symbol is unique and not trademarked
- [ ] Tier matches your goals
- [ ] Image is ready (if using custom)
- [ ] User understands fee structure
- [ ] User understands one-token limit

After launching:

- [ ] Save token mint address
- [ ] Save pool address
- [ ] Share DexScreener link
- [ ] Set reminder for fee claims
- [ ] Monitor trading activity

## Rate Limits

| Operation | Limit |
|-----------|-------|
| Launch | 1 per account (ever) |
| Get info | 60/minute |
| Fee status | 60/minute |
| Fee claim | 5/minute |

## Best Practices

### Choosing a Tier

| If you want... | Choose |
|----------------|--------|
| Low commitment experiment | `10k` |
| Balanced launch | `100k` |
| Serious project | `1m` |
| Major launch | `10m` |

Higher tiers mean:
- More initial liquidity
- Lower price impact on trades
- Higher perceived legitimacy
- More SOL required for liquidity

### Marketing the Token

After launch:
1. Share DexScreener URL
2. Announce on social media
3. Engage with community
4. Monitor trading patterns
5. Claim fees regularly

### Fee Optimization

- Active tokens generate more fees
- Fees compound as price increases
- Regular claims prevent forfeiture
- Consider tax implications
