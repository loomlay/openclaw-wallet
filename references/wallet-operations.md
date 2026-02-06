# Wallet Operations

This guide covers wallet creation, security practices, balance checking, and key export.

## Wallet Architecture

OpenClaw wallets use **BIP39** (12-word mnemonic) with deterministic derivation:

| Chain | Derivation Path | Format |
|-------|-----------------|--------|
| Solana | m/44'/501'/0'/0' | SLIP-0010 (Ed25519) |
| EVM | m/44'/60'/0'/0/0 | BIP32 (secp256k1) |

One seed phrase creates addresses on both Solana and all EVM chains. The seed phrase is encrypted with AES-256-GCM before storage.

## Creating a Wallet

```typescript
const result = await client.wallet.create();

// Response:
// {
//   wallet: {
//     solanaAddress: "ABC123...",
//     evmAddress: "0x..."
//   },
//   seedPhrase: "word1 word2 word3 ... word12",
//   message: "Wallet created successfully..."
// }
```

**Critical:** The seed phrase is returned exactly once. If lost, wallet recovery is impossible.

### User Communication Template

When creating a wallet, tell the user:

> Your wallet has been created!
>
> **Solana address:** `ABC123...`
> **EVM address:** `0x...`
>
> **Your seed phrase (SAVE THIS):**
> `word1 word2 word3 ... word12`
>
> This phrase is your master key. Store it offline in a secure location. It will never be shown again.

## Checking Balances

```typescript
const wallet = await client.wallet.get();

// Response:
// {
//   wallet: { solanaAddress, evmAddress },
//   balances: {
//     solana: {
//       sol: "1.5",
//       tokens: [
//         { symbol: "USDC", balance: "100.00", address: "..." }
//       ]
//     },
//     evm: {
//       eth: "0.1",
//       tokens: []
//     }
//   }
// }
```

### Balance Display Template

```
Solana Wallet (ABC123...)
├── SOL: 1.5 (~$225.00)
└── USDC: 100.00

EVM Wallet (0x...)
└── ETH: 0.1 (~$350.00)
```

## Exporting Private Keys

**Security:** This operation requires the seed phrase as verification. Use only when the user explicitly needs keys for external tools.

```typescript
const keys = await client.wallet.exportKeys(seedPhrase);

// Response:
// {
//   solanaPrivateKey: "base58_encoded_key",
//   evmPrivateKey: "0x_hex_key"
// }
```

### When to Export

Export keys only if the user needs to:
- Import into another wallet (Phantom, MetaMask)
- Use with external dApps
- Migrate away from OpenClaw

**Never export proactively.** Always ask why they need the keys first.

### User Communication Template

> **Private Key Export**
>
> I'll need your seed phrase to verify ownership before exporting.
>
> Once exported, keep these keys as secure as your seed phrase—anyone with these can control your funds.

## Security Best Practices

### What to Never Do

| Action | Why It's Dangerous |
|--------|-------------------|
| Log seed phrases | Exposes master key to system logs |
| Store in plaintext | Database breaches expose all funds |
| Send over network | Man-in-the-middle attacks |
| Display in UI persistently | Screen capture, shoulder surfing |
| Include in error messages | Logged by error tracking services |

### What to Always Do

| Action | Why It Matters |
|--------|---------------|
| Show seed phrase once | Minimizes exposure window |
| Clear from memory after use | Prevents memory dumps |
| Use environment variables for API keys | Separates config from code |
| Verify addresses before transfers | Prevents irreversible mistakes |

## Wallet Recovery

If the user lost their seed phrase but still has API access:

1. **Check current balance:** `wallet.get()`
2. **Create new wallet:** `wallet.create()`
3. **Transfer all funds to new wallet** (they pay gas)

If the user lost both seed phrase and API access:
- **Funds are unrecoverable** — this is by design in cryptographic wallets

## Rate Limits

| Operation | Limit |
|-----------|-------|
| Create wallet | 1 per account |
| Get wallet | 60/minute |
| Export keys | 5/minute |

The wallet create operation is limited to 1 per API key. If the user needs multiple wallets, they need multiple API keys (1 per IP).

## Error Handling

```typescript
import { ApiError } from '@loomlay/openclaw-wallet-sdk';

try {
  await client.wallet.create();
} catch (error) {
  if (error instanceof ApiError) {
    switch (error.code) {
      case 'CONFLICT':
        // Wallet already exists for this account
        // Use wallet.get() to retrieve it
        break;
      case 'UNAUTHORIZED':
        // Invalid or missing API key
        break;
    }
  }
}
```

## Common Questions

**Q: Can I create multiple wallets?**
A: One wallet per API key. Multiple API keys require separate IP addresses during registration.

**Q: Can I restore a wallet from seed phrase?**
A: The seed phrase is for key export verification and external recovery, not for re-importing into OpenClaw.

**Q: Why both Solana and EVM?**
A: One master key creates deterministic addresses on multiple chains, simplifying multi-chain operations.

**Q: What if I forget my seed phrase?**
A: Transfer funds to a new wallet immediately while you still have API access. Once API access is lost, unrecoverable.
