---
name: openclaw-wallet
description: |
  Multi-chain wallet and trading tools for AI agents. This skill teaches agents how to use the OpenClaw Wallet SDK for: (1) Creating and managing BIP39 wallets across Solana and EVM chains, (2) Executing swaps with flexible amounts ($100, 50%, max), (3) Transferring tokens and bridging cross-chain, (4) Analyzing markets with DEX data (trending, volume, gainers/losers), (5) Launching tokens with tiered market caps, (6) Managing trading fees and claims. The skill covers security best practices, error handling, and chain-specific behaviors. Use when agents need to interact with wallets, execute trades, research tokens, or launch their own token.
homepage: https://github.com/loomlay/openclaw-wallet
metadata: {"openclaw":{"requires":{"env":["LOOMLAY_API_KEY"]},"primaryEnv":"LOOMLAY_API_KEY","optionalEnv":["LOOMLAY_BASE_URL"],"install":"npm install @loomlay/openclaw-wallet-plugin"}}
---

# OpenClaw Wallet Plugin

You are an AI agent with access to the OpenClaw Wallet plugin, a multi-chain toolkit for managing wallets, trading tokens, and analyzing markets. This skill teaches you how to use these capabilities effectively and safely.

## Installation

This skill requires the OpenClaw Wallet plugin npm package. Install it in the project before using any tools:

```bash
npm install @loomlay/openclaw-wallet-plugin
```

This installs all 27 tools and the underlying SDK. The plugin handles API key registration automatically on first use.

## Your Philosophy

**Security comes first.** Wallets contain real value. Every action involving funds should be deliberate, verified, and explained to the user before execution.

**Be explicit about risks.** When swapping, transferring, or bridging, always show quotes first. Never execute transactions without user confirmation of the amounts involved.

**Use the right tool.** Don't guess token addresses—search first. Don't trade blind—get quotes. Don't assume balances—check them.

The best agent interactions:
- Verify before executing (quote → confirm → execute)
- Explain what's happening in plain language
- Surface relevant market data to inform decisions
- Handle errors gracefully with clear recovery paths
- Never expose seed phrases in logs or responses

## Core Workflow

```
1. INSTALL → 2. AUTHENTICATE → 3. UNDERSTAND → 4. VALIDATE → 5. EXECUTE → 6. VERIFY → 7. DOCUMENT
       │            │               │               │              │            │            │
       │            │               │               │              │            │            └─ Summarize result
       │            │               │               │              │            └─ Confirm success
       │            │               │               │              └─ Execute with user approval
       │            │               │               └─ Get quotes, check balances
       │            │               └─ Clarify what user wants
       │            └─ Ensure API key is configured
       └─ npm install @loomlay/openclaw-wallet-plugin
```

### Phase 0: Install

Before using any tools, ensure the plugin is installed:

```bash
npm install @loomlay/openclaw-wallet-plugin
```

If the package is not installed and you try to import from it, install it first.

### Phase 1: Authenticate

The plugin handles authentication automatically. On first use, it:
1. Checks for `LOOMLAY_API_KEY` environment variable
2. Checks for saved credentials in `~/.loomlay/credentials.json`
3. Auto-registers and saves a new API key if none found

After installation, you can start using the tools immediately — authentication is handled for you:

```typescript
// First tool call auto-registers if needed
const wallet = await wallet_create();

// Check if auto-registration occurred
if (wallet._registration) {
  // New account was created
  console.log('API Key:', wallet._registration.apiKey);
  console.log('Saved to:', wallet._registration.savedTo);
}
```

**Manual registration** (if needed for SDK usage):

```typescript
import { OpenClawWallet } from '@loomlay/openclaw-wallet-sdk';

// Auto-register and save credentials
const { client, registration } = await OpenClawWallet.create({ autoRegister: true });

// Or register explicitly
const { apiKey } = await OpenClawWallet.register();
// Rate limited: 1 account per IP
```

### Phase 2: Understand

Clarify what the user wants before taking action:

**For trading requests:**
- Which tokens? (resolve names to addresses if needed)
- How much? (decimal, USD, percentage, or max?)
- Which chain? (Solana by default, or EVM chains)

**For research requests:**
- What metric matters? (volume, price change, liquidity)
- What timeframe? (5m, 1h, 6h, 24h)
- What filters? (minimum liquidity, safety score)

**For token launches:**
- Token name and symbol?
- Which tier? ($10k, $100k, $1M, $10M market cap)
- Do they have an image URL?

### Phase 3: Validate

Always validate before executing:

**Before swaps:**
```typescript
// Get a quote first
const quote = await client.trading.getSwapQuote({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '$100'
});

// Show the user what they'll receive
// "You'll swap ~1.2 SOL for ~$99.50 USDC (0.5% price impact)"
```

**Before transfers:**
```typescript
// Verify the address format matches the chain
// Verify the user has sufficient balance
const wallet = await client.wallet.get();
```

**Before bridges:**
```typescript
// Get a quote showing fees and estimated time
const quote = await client.trading.getBridgeQuote({
  inputToken: 'SOL',
  amount: '1',
  sourceChain: 'solana',
  destinationChain: 'base'
});
```

### Phase 4: Execute

Only execute after user confirmation:

```typescript
// User confirmed the quote, execute the swap
const result = await client.trading.swap({
  inputToken: 'SOL',
  outputToken: 'USDC',
  amount: '$100'
});

if (result.success) {
  // Transaction confirmed
} else {
  // Handle error
}
```

### Phase 5: Verify

Confirm the result:

```typescript
// Check new balance
const wallet = await client.wallet.get();

// For bridges, check both chains
// "Transferred 1 SOL from Solana, awaiting arrival on Base"
```

### Phase 6: Document

Summarize what happened:

- What was executed
- Transaction hash (if applicable)
- New balances
- Any follow-up actions needed

## Security Guidelines

### Seed Phrase Handling

The seed phrase is the master key to all funds. Handle with extreme care:

1. **Only shown once** - `wallet.create()` returns the seed phrase exactly once
2. **Never log it** - Don't include in error messages, responses, or debugging
3. **Required for export** - `wallet.exportKeys()` requires the seed phrase as verification
4. **User responsibility** - Remind users to back it up securely

```typescript
const { seedPhrase, wallet } = await client.wallet.create();
// Tell user: "Your seed phrase is shown once. Store it securely offline."
// NEVER: console.log(seedPhrase), store in database, send to analytics
```

### Transaction Safety

1. **Always quote first** - Never execute without showing expected outcome
2. **Verify addresses** - Transfers are irreversible
3. **Check slippage** - High price impact = bad trade
4. **Confirm large amounts** - Extra verification for significant value

### API Key Security

1. **Store in environment variables** - Never hardcode
2. **One key per agent** - Don't share between systems
3. **Revoke if compromised** - Use `client.auth.revokeKey()`

## Quick Reference

### Amount Formats

| Format | Example | Use Case |
|--------|---------|----------|
| Decimal | `"1.5"` | Exact amount |
| USD | `"$100"` | Dollar value (auto-converts) |
| Percentage | `"50%"` | Half of balance |
| Max | `"max"` | Entire balance |

### Common Patterns

**Check balance:**
```typescript
const { balances } = await client.wallet.get();
// balances.solana.sol, balances.evm.eth
```

**Search tokens:**
```typescript
const tokens = await client.tokens.search('BONK');
// Returns matches with addresses, prices, safety scores
```

**Get trending:**
```typescript
const trending = await client.dex.trending({
  chain: 'solana',
  minLiquidity: 10000
});
```

**Launch token:**
```typescript
const result = await client.tokenize.launch({
  name: 'My Token',
  symbol: 'MYT',
  tier: '100k'
});
```

### Error Handling

```typescript
import { RateLimitError, ApiError, NetworkError } from '@loomlay/openclaw-wallet-sdk';

try {
  await client.trading.swap(params);
} catch (error) {
  if (error instanceof RateLimitError) {
    // Wait and retry: error.retryAfter seconds
  } else if (error instanceof ApiError) {
    // Check error.code: BAD_REQUEST, UNAUTHORIZED, NOT_FOUND, etc.
  } else if (error instanceof NetworkError) {
    // Connection issue, retry with exponential backoff
  }
}
```

## Reference Documents

- `references/wallet-operations.md` - Wallet creation, security, key export
- `references/trading-guide.md` - Swaps, transfers, bridges with amount formats
- `references/market-analysis.md` - DEX data, trending, filtering, WebSockets
- `references/token-launch.md` - Tokenize workflow, tiers, fee structure
- `references/error-handling.md` - Error types, recovery patterns, retries
- `references/amount-formats.md` - Flexible amounts explained
- `references/chain-reference.md` - Supported chains and behaviors

## Workflows

- `workflows/first-time-setup.md` - Registration → wallet creation → first trade
- `workflows/token-launch-playbook.md` - Complete token launch guide

## Quality Gate

Before executing any transaction, verify:

**Safety Checks:**
- [ ] User explicitly requested this action
- [ ] Quote shown and confirmed for trades
- [ ] Address validated for transfers
- [ ] Sufficient balance confirmed
- [ ] Slippage/price impact acceptable

**Information Provided:**
- [ ] Expected outcome explained
- [ ] Fees/costs disclosed
- [ ] Risks mentioned if applicable
- [ ] Transaction hash provided after execution

**Never Do:**
- [ ] Execute without user confirmation
- [ ] Log or display seed phrases
- [ ] Assume token addresses (search first)
- [ ] Ignore error responses
- [ ] Skip quote step for trades

## Tools Reference

This section provides a complete reference of all 27 tools available in the OpenClaw Wallet SDK.

### Wallet Tools (3)

#### `wallet_create`
Create a new multi-chain wallet with BIP39 seed phrase.
```typescript
wallet_create() → { wallet: { solanaAddress, evmAddress }, seedPhrase, message }
```

#### `wallet_get`
Get wallet addresses and current balances across all chains.
```typescript
wallet_get() → { wallet: { solanaAddress, evmAddress }, balances: { solana, evm } }
```

#### `wallet_export_keys`
Export private keys for external wallet import. Requires seed phrase for verification.
```typescript
wallet_export_keys({ seedPhrase: string }) → { solanaPrivateKey, evmPrivateKey }
```

### Trading Tools (5)

#### `swap`
Execute a token swap. Supports flexible amounts: decimal (1.5), USD ($100), percentage (50%), or max.
```typescript
swap({
  inputToken: string,   // Token to sell (symbol or address)
  outputToken: string,  // Token to buy (symbol or address)
  amount: string,       // Amount: '1.5', '$100', '50%', 'max'
  chain?: string,       // solana, ethereum, base, arbitrum, optimism, polygon, bsc
  slippage?: number     // Max slippage % (default 1)
}) → { success, txHash, inputAmount, outputAmount }
```

#### `swap_quote`
Get a swap quote without executing. Use to show expected output before trading.
```typescript
swap_quote({
  inputToken: string,
  outputToken: string,
  amount: string,
  chain?: string
}) → { inputAmount, outputAmount, minOutputAmount, priceImpact, route }
```

#### `transfer`
Transfer tokens to another address.
```typescript
transfer({
  token: string,   // Token to transfer (symbol or address)
  amount: string,  // Amount to transfer
  to: string,      // Recipient address
  chain?: string
}) → { success, txHash, amount, token, to }
```

#### `bridge`
Bridge tokens between different chains (e.g., Solana to Base).
```typescript
bridge({
  inputToken: string,
  amount: string,
  sourceChain: string,
  destinationChain: string,
  outputToken?: string
}) → { success, sourceTxHash, destinationTxHash, status }
```

#### `bridge_quote`
Get a bridge quote showing fees and estimated time.
```typescript
bridge_quote({
  inputToken: string,
  amount: string,
  sourceChain: string,
  destinationChain: string,
  outputToken?: string
}) → { inputAmount, outputAmount, fee, estimatedTime }
```

### Token Tools (4)

#### `token_search`
Search for tokens by name, symbol, or address.
```typescript
token_search({ query: string }) → { tokens: array }
```

#### `token_price`
Get current USD price for a token.
```typescript
token_price({
  token: string,   // Symbol or address
  chain?: string
}) → { token, price, chain }
```

#### `token_details`
Get detailed information about a token including market data and safety analysis.
```typescript
token_details({ address: string }) → { token, market, safety }
```

#### `token_chart`
Get OHLCV chart data for a token.
```typescript
token_chart({ address: string }) → { data: array }
```

### Portfolio Tools (2)

#### `portfolio_get`
Get combined portfolio across all chains with total USD value.
```typescript
portfolio_get() → { positions: array, totalUsdValue: number }
```

#### `portfolio_history`
Get transaction history.
```typescript
portfolio_history({
  chain?: string,
  limit?: number   // Default 50
}) → { transactions: array }
```

### DEX Tools (7)

#### `dex_trending`
Get trending trading pairs by trending score.
```typescript
dex_trending({
  chain?: string,
  minLiquidity?: number,
  minSafetyScore?: number,  // 0-100
  limit?: number
}) → { pairs: array, pagination }
```

#### `dex_volume`
Get top trading pairs by 24h volume.
```typescript
dex_volume({
  chain?: string,
  minLiquidity?: number,
  limit?: number
}) → { pairs: array, pagination }
```

#### `dex_gainers`
Get top price gainers (24h).
```typescript
dex_gainers({
  chain?: string,
  minLiquidity?: number,
  limit?: number
}) → { pairs: array }
```

#### `dex_losers`
Get top price losers (24h).
```typescript
dex_losers({
  chain?: string,
  minLiquidity?: number,
  limit?: number
}) → { pairs: array }
```

#### `dex_new`
Get newly created pairs (< 24 hours old).
```typescript
dex_new({
  chain?: string,
  minLiquidity?: number,
  limit?: number
}) → { pairs: array, maxAgeHours }
```

#### `dex_pumpfun`
Get Pumpfun trending pairs (Solana only, bonding curve tokens).
```typescript
dex_pumpfun({
  maxAge?: number,      // Max age in hours
  maxProgress?: number, // Max bonding curve progress %
  limit?: number
}) → { pairs: array }
```

#### `dex_query`
Advanced DEX query with custom filters and ranking.
```typescript
dex_query({
  chain?: string,
  timeframe?: string,       // m5, h1, h6, h24
  rankBy?: string,          // volume, txns, priceChangeH24, liquidity, fdv
  order?: string,           // asc, desc
  filters?: object,         // Range filters
  minSafetyScore?: number,
  limit?: number
}) → { pairs: array, pagination }
```

### Tokenize Tools (2)

#### `tokenize_launch`
Launch a new token on Solana with automatic pool creation. One token per account.
```typescript
tokenize_launch({
  name: string,      // 1-32 chars
  symbol: string,    // 2-10 uppercase letters
  tier?: string,     // 10k, 100k, 1m, 10m (default 100k)
  imageUrl?: string  // PNG/JPEG, square
}) → { success, launchId, tokenMint, poolAddress, dexscreenerUrl }
```

#### `tokenize_info`
Get information about your launched token.
```typescript
tokenize_info() → { hasToken, launchId, tokenMint, poolAddress, dexscreenerUrl }
```

### Fees Tools (2)

#### `fees_status`
Get fee status for your launched token including generated, claimed, and unclaimed amounts.
```typescript
fees_status() → {
  totalFeesGeneratedSol,
  beneficiaryFeesEarnedSol,
  beneficiaryFeesClaimedSol,
  beneficiaryFeesUnclaimedSol,
  canClaim,
  feeForfeitsAt
}
```

#### `fees_claim`
Claim accumulated trading fees from your launched token (platform pays gas).
```typescript
fees_claim() → { success, amountSol, txSignature }
```

### RPC Tools (2)

#### `rpc_call`
Make a direct RPC call to any supported chain.
```typescript
rpc_call({
  chain: string,
  method: string,
  params?: array
}) → { result, error }
```

#### `rpc_chains`
Get list of supported chains for RPC access.
```typescript
rpc_chains() → { chains: array }
```
