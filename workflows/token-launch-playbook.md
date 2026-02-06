# Token Launch Playbook

Complete guide for launching a token on OpenClaw, from planning to fee management.

## Overview

```
1. PLAN → 2. PREPARE → 3. LAUNCH → 4. ANNOUNCE → 5. MONITOR → 6. MANAGE FEES
   │          │           │           │            │              │
   │          │           │           │            │              └─ Claim regularly
   │          │           │           │            └─ Watch trading
   │          │           │           └─ Share DexScreener
   │          │           └─ Execute launch
   │          └─ Name, symbol, image
   └─ Choose tier
```

## Phase 1: Planning

### Choose Your Tier

| Tier | Initial FDV | Initial Liquidity | Best For |
|------|-------------|-------------------|----------|
| `10k` | $10,000 | ~$2,000 | Experiments, testing |
| `100k` | $100,000 | ~$20,000 | Standard launches |
| `1m` | $1,000,000 | ~$200,000 | Serious projects |
| `10m` | $10,000,000 | ~$2,000,000 | Major launches |

**Considerations:**
- Higher tier = more initial liquidity = lower price impact
- Higher tier = higher perceived legitimacy
- You can only launch ONE token per account

### Decision Questions

Ask the user:

```
Before we launch, let's clarify a few things:

1. What's the purpose of this token?
   - [ ] Community/meme token
   - [ ] Utility token
   - [ ] Experiment

2. What market cap tier?
   - [ ] $10k (micro)
   - [ ] $100k (standard)
   - [ ] $1M (established)
   - [ ] $10M (major)

3. Do you have branding ready?
   - [ ] Token name
   - [ ] Token symbol (2-10 letters)
   - [ ] Logo image (optional)
```

## Phase 2: Preparation

### Validate Token Details

```typescript
// Check requirements
const name = 'Awesome Token';    // 1-32 characters
const symbol = 'AWSM';           // 2-10 uppercase letters
const tier = '100k';             // 10k, 100k, 1m, 10m

// Validate
if (name.length < 1 || name.length > 32) {
  throw new Error('Name must be 1-32 characters');
}
if (!/^[A-Z]{2,10}$/.test(symbol)) {
  throw new Error('Symbol must be 2-10 uppercase letters');
}
```

### Prepare Image (Optional)

If using custom image:

```
Image Requirements:
├── Format: PNG or JPEG
├── Aspect ratio: 1:1 (square)
├── Minimum size: 200x200 pixels
├── Maximum size: 1MB
└── Must be publicly accessible URL
```

### Pre-Launch Checklist

Present to user:

```
Launch Summary:
├── Name: Awesome Token
├── Symbol: AWSM
├── Tier: $100k FDV
├── Initial liquidity: ~$20,000
├── Image: [Custom/Default]
└── Fee split: 60% to you, 40% to platform

Important:
- This is a real, tradeable token on Solana
- Launch is permanent (cannot undo)
- One token per account (choose wisely)
- You'll earn 60% of all trading fees

Ready to launch? [Confirm/Cancel]
```

## Phase 3: Launch

### Execute Launch

```typescript
const result = await client.tokenize.launch({
  name: 'Awesome Token',
  symbol: 'AWSM',
  tier: '100k',
  imageUrl: 'https://example.com/logo.png'  // Optional
});

if (result.success) {
  console.log('Token Mint:', result.tokenMint);
  console.log('Pool Address:', result.poolAddress);
  console.log('DexScreener:', result.dexscreenerUrl);
} else {
  console.log('Launch failed:', result.error);
}
```

### Post-Launch Confirmation

```
🎉 Token Launched Successfully!

Token Details:
├── Name: Awesome Token (AWSM)
├── Mint: ABC123xyz...
├── Pool: DEF456uvw...
├── Initial FDV: $100,000
└── DexScreener: https://dexscreener.com/solana/DEF456uvw

Your token is now live and tradeable!

Next Steps:
1. Share the DexScreener link
2. Monitor trading activity
3. Claim accumulated fees (60% of trading fees are yours)
```

### Store Launch Details

```typescript
const tokenInfo = await client.tokenize.getInfo();

// Store for later reference:
// - tokenInfo.tokenMint
// - tokenInfo.poolAddress
// - tokenInfo.dexscreenerUrl
```

## Phase 4: Announcement

### Share Links

Provide ready-to-share content:

```
Share Your Token:

DexScreener (chart & trading):
${result.dexscreenerUrl}

Solscan (token info):
https://solscan.io/token/${result.tokenMint}

Birdeye (analytics):
https://birdeye.so/token/${result.tokenMint}

Quick copy for socials:
"$AWSM is live! Check it out: ${result.dexscreenerUrl}"
```

### Social Media Template

```
🚀 Introducing $AWSM - Awesome Token

Now live on Solana!

📊 Chart: [DexScreener link]
💰 Initial liquidity: $20,000
🔄 Trade on Meteora

#Solana #Crypto #NewToken
```

## Phase 5: Monitor

### Check Trading Activity

```typescript
// Search for your token's trading pair
const pairs = await client.dex.query({
  chain: 'solana',
  filters: {
    // Your token might appear in trending/volume
  }
});

// Or get price directly
const price = await client.tokens.getPrice(tokenMint);
console.log('Current price:', price.price);
```

### Monitor Key Metrics

```
Token Performance (last 24h):
├── Price: $0.001
├── 24h change: +15%
├── Volume: $5,000
├── Liquidity: $22,000
├── Transactions: 150
└── Unique traders: 45
```

### Health Indicators

| Metric | Good Sign | Warning Sign |
|--------|-----------|--------------|
| Volume | Consistent | Sudden spikes then silence |
| Liquidity | Stable/growing | Draining fast |
| Transactions | Regular | Concentrated in few wallets |
| Price | Organic movement | Extreme volatility |

## Phase 6: Fee Management

### Check Fee Status

```typescript
const status = await client.fees.getStatus();

console.log(`
Fee Status for $AWSM:
├── Total generated: ${status.totalFeesGeneratedSol} SOL
├── Platform share (40%): ${status.platformFeesEarnedSol} SOL
├── Your share (60%): ${status.beneficiaryFeesEarnedSol} SOL
│   ├── Claimed: ${status.beneficiaryFeesClaimedSol} SOL
│   └── Available: ${status.beneficiaryFeesUnclaimedSol} SOL
├── Can claim: ${status.canClaim ? 'Yes' : 'No'}
├── Forfeit deadline: ${status.feeForfeitsAt}
└── Forfeited: ${status.isForfeited ? 'Yes' : 'No'}
`);
```

### Claim Fees

When fees are available:

```typescript
if (status.canClaim && status.beneficiaryFeesUnclaimedSol > 0) {
  const claim = await client.fees.claim();

  if (claim.success) {
    console.log(`Claimed ${claim.amountSol} SOL`);
    console.log(`Transaction: ${claim.txSignature}`);
  }
}
```

### Fee Claiming Strategy

| Frequency | Pros | Cons |
|-----------|------|------|
| Weekly | Regular income | More claim transactions |
| Monthly | Less overhead | Risk of forgetting |
| Threshold ($X) | Only when meaningful | Requires monitoring |

**Important:** Unclaimed fees forfeit after 6 months of inactivity!

### Fee Reminder Template

```
Fee Reminder for $AWSM:

├── Unclaimed: 2.5 SOL (~$375)
├── Last claim: 45 days ago
├── Forfeit deadline: 135 days remaining
└── Action: Claim now to reset timer

[Claim 2.5 SOL]
```

## Ongoing Management

### Regular Tasks

**Weekly:**
- Check fee balance
- Monitor trading volume
- Review price action

**Monthly:**
- Claim accumulated fees
- Check community engagement
- Assess token health

**Quarterly:**
- Review total earnings
- Evaluate token performance
- Decide on marketing efforts

### When to Claim

```typescript
async function shouldClaim(client: OpenClawWallet): Promise<boolean> {
  const status = await client.fees.getStatus();

  // Claim if any of these conditions:
  const reasons = [];

  // Meaningful amount
  if (status.beneficiaryFeesUnclaimedSol > 0.1) {
    reasons.push(`${status.beneficiaryFeesUnclaimedSol} SOL available`);
  }

  // Approaching forfeit (< 30 days)
  const forfeiture = new Date(status.feeForfeitsAt);
  const daysRemaining = (forfeiture.getTime() - Date.now()) / (1000 * 60 * 60 * 24);
  if (daysRemaining < 30 && status.beneficiaryFeesUnclaimedSol > 0) {
    reasons.push(`Only ${Math.floor(daysRemaining)} days until forfeit`);
  }

  if (reasons.length > 0) {
    console.log('Recommend claiming:', reasons.join(', '));
    return true;
  }

  return false;
}
```

## Troubleshooting

### "Token already exists"

You already launched a token:

```typescript
const info = await client.tokenize.getInfo();
console.log('Your existing token:', info.tokenMint);
```

### "Launch failed"

Common causes:
- Invalid name/symbol format
- Network congestion (retry)
- Insufficient SOL for fees (rare, platform pays)

### "Cannot claim fees"

Reasons:
- No fees generated yet (need trading activity)
- Already claimed recently (rate limited)
- Token forfeited (6 months inactive)

### "Fees forfeited"

Unfortunately permanent. Forfeiture happens when:
- No claims for 6 months
- Token creator inactive

Prevention: Claim at least once every 5 months.

## Success Metrics

Track these to evaluate your launch:

| Metric | Target (30 days) |
|--------|------------------|
| Total volume | > $10,000 |
| Unique holders | > 100 |
| Fees generated | > 0.5 SOL |
| Price stability | < 80% drawdown |
| Community growth | Active discussions |

## Legal Disclaimer

Before launching, ensure user understands:

```
Disclaimer:
- Tokens are speculative assets
- No guarantee of value
- Trading involves risk
- Comply with local regulations
- Not financial advice

By launching, you acknowledge these risks.
```
