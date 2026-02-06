# First-Time Setup Workflow

Complete guide for getting started with OpenClaw: wallet creation, funding, and first trade.

## Overview

```
1. USE ANY TOOL → 2. CREATE WALLET → 3. FUND WALLET → 4. FIRST TRADE
        │                │                  │               │
        │                │                  │               └─ Quote → Confirm → Execute
        │                │                  └─ Send SOL/ETH to address
        │                └─ Save seed phrase securely
        └─ Auto-registers if needed (zero config)
```

## Step 1: Auto-Registration (Seamless)

The plugin automatically handles registration. On first use of any tool:

1. Checks for `LOOMLAY_API_KEY` environment variable
2. Checks for saved credentials (`~/.loomlay/credentials.json`)
3. Auto-registers and saves new API key if none found

**You don't need to do anything manually!**

```typescript
// Just start using tools - registration happens automatically
const wallet = await wallet_create();

// If this was a first-time setup, the response includes:
if (wallet._registration) {
  console.log('New account created!');
  console.log('API Key:', wallet._registration.apiKey);
  console.log('Saved to:', wallet._registration.savedTo);
}
```

### What Happens Behind the Scenes

When no API key exists:
- New account created with unique ID
- API key generated (starts with `agent_`)
- Credentials saved to `~/.loomlay/credentials.json`
- File permissions set to 0600 (secure)

### If Already Registered

If your IP already has an account:
- Check `~/.loomlay/credentials.json` for saved key
- Or set `LOOMLAY_API_KEY` environment variable
- Contact support@loomlay.io for key recovery

## Step 2: Create Wallet

Create a multi-chain wallet with BIP39 seed phrase:

```typescript
const created = await wallet_create();

if (created.success) {
  const { wallet, seedPhrase } = created.data;
  // wallet.solanaAddress: "ABC123..."
  // wallet.evmAddress: "0x742d35..."
  // seedPhrase: "word1 word2 word3 ... word12"
}
```

### Critical: Save the Seed Phrase

The seed phrase is shown **exactly once**. Guide the user:

```
Wallet Created!

Solana address: ABC123...
EVM address: 0x742d35...

YOUR SEED PHRASE (SAVE THIS NOW):
word1 word2 word3 word4 word5 word6
word7 word8 word9 word10 word11 word12

This phrase is your master key to all funds.
- Write it down on paper
- Store in a secure location
- Never share with anyone
- Never enter on websites
- If lost, funds are unrecoverable

Have you saved your seed phrase? [Confirm]
```

## Step 3: Fund Wallet

The wallet is empty. User needs to deposit funds:

### Option A: Deposit from Exchange

```
To start trading, send funds to your wallet:

For Solana tokens:
└─ Send SOL to: ABC123...

For EVM tokens (ETH, Base, Arbitrum):
└─ Send ETH to: 0x742d35...

Minimum recommended:
- Solana: 0.1 SOL (~$15)
- EVM: 0.01 ETH (~$35)
```

### Balance Check

```typescript
const balance = await wallet_get();

if (balance.success) {
  const { balances } = balance.data;
  console.log('SOL:', balances.solana.sol);
  console.log('ETH:', balances.evm.eth);
}
```

## Step 4: First Trade

### 4.1: Search for Token (if needed)

```typescript
const tokens = await token_search({ query: 'USDC' });
// Find the right one by chain and verify address
```

### 4.2: Get Quote

Always quote before trading:

```typescript
const quote = await swap_quote({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '0.1'  // Start small for first trade
});

if (quote.success) {
  console.log(`
Swap Quote:
├── Sell: ${quote.data.inputAmount} SOL
├── Receive: ~${quote.data.outputAmount} USDC
├── Min receive: ${quote.data.minOutputAmount} USDC
├── Price impact: ${quote.data.priceImpact}%
└── Route: ${quote.data.route}

Ready to execute? [Confirm/Cancel]
  `);
}
```

### 4.3: Execute Trade

```typescript
const result = await swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '0.1'
});

if (result.success) {
  console.log(`
Trade Successful!
├── Sold: ${result.data.inputAmount} SOL
├── Received: ${result.data.outputAmount} USDC
└── Transaction: ${result.data.txHash}
  `);
}
```

### 4.4: Verify New Balance

```typescript
const updated = await wallet_get();
if (updated.success) {
  console.log('New USDC balance:', updated.data.balances.solana.tokens);
}
```

## Complete Example

```typescript
import {
  wallet_create,
  wallet_get,
  swap_quote,
  swap
} from '@loomlay/openclaw-wallet-plugin';

async function setup() {
  // Step 1: Create wallet (auto-registers if needed)
  const created = await wallet_create();

  if (created._registration) {
    console.log('New account! API key saved to:', created._registration.savedTo);
  }

  if (!created.success) {
    console.error('Failed:', created.error?.message);
    return;
  }

  const { wallet, seedPhrase } = created.data;
  console.log('Wallet addresses:', wallet);
  console.log('SAVE THIS SEED PHRASE:', seedPhrase);

  // Step 2: Wait for funding
  console.log('Please send SOL to:', wallet.solanaAddress);
  // ... wait for deposit ...

  // Step 3: Check balance
  const balance = await wallet_get();
  if (balance.success) {
    console.log('Balance:', balance.data.balances.solana.sol, 'SOL');
  }

  // Step 4: First trade
  const quote = await swap_quote({
    inputToken: 'SOL',
    outputToken: 'USDC',
    amount: '0.1'
  });

  if (quote.success) {
    console.log('Quote:', quote.data);

    // Execute after user confirms
    const result = await swap({
      inputToken: 'SOL',
      outputToken: 'USDC',
      amount: '0.1'
    });

    console.log('Result:', result);
  }
}
```

## Troubleshooting

### "Already registered for this IP"

Your IP already has an account. Check for existing credentials:

```bash
cat ~/.loomlay/credentials.json
```

Or set the environment variable:

```bash
export LOOMLAY_API_KEY=agent_your_existing_key
```

### "Wallet already exists"

Call `wallet_get()` instead of `wallet_create()`:

```typescript
const existing = await wallet_get();
```

### "Insufficient balance"

Wallet needs more funds:

```typescript
const balance = await wallet_get();
if (balance.success) {
  console.log('Current SOL:', balance.data.balances.solana.sol);
}
// Send more SOL to the address
```

### "No route found"

Token pair not tradeable:
- Verify token symbols/addresses
- Check if token has liquidity
- Try a different intermediary (SOL or USDC)

## Next Steps

After first trade:

1. **Explore DEX data**
   ```typescript
   const trending = await dex_trending({ chain: 'solana' });
   ```

2. **Try percentage swaps**
   ```typescript
   await swap({
     inputToken: 'USDC',
     outputToken: 'SOL',
     amount: '50%'  // Half of USDC
   });
   ```

3. **Check portfolio**
   ```typescript
   const portfolio = await portfolio_get();
   ```

4. **Consider launching a token**
   ```typescript
   const launch = await tokenize_launch({
     name: 'My Token',
     symbol: 'MYT',
     tier: '100k'
   });
   ```

## Security Reminders

Before letting the user go:

- [ ] Seed phrase saved offline (shown only once!)
- [ ] Understand trades are irreversible
- [ ] Know how to check balances
- [ ] Aware of fee structure for any token launch
