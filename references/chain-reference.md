# Chain Reference

This guide covers supported chains, their characteristics, and chain-specific behaviors.

## Supported Chains

### Full Support (Swaps + Bridges + RPC)

| Chain | Chain ID | Native Token | Block Time |
|-------|----------|--------------|------------|
| Solana | - | SOL | ~400ms |
| Ethereum | 1 | ETH | ~12s |
| Base | 8453 | ETH | ~2s |
| Arbitrum | 42161 | ETH | ~250ms |
| Optimism | 10 | ETH | ~2s |
| Polygon | 137 | MATIC | ~2s |
| BSC | 56 | BNB | ~3s |

### DEX Data Only

| Chain | Notes |
|-------|-------|
| Avalanche | DexScreener data available |

## Chain Identifiers

Use lowercase string identifiers:

```typescript
type SupportedChain =
  | 'solana'
  | 'ethereum'
  | 'base'
  | 'arbitrum'
  | 'optimism'
  | 'polygon'
  | 'bsc';
```

## Solana

### Characteristics

- **Consensus**: Proof of History + Proof of Stake
- **Finality**: ~400ms
- **Gas**: Tiny (~0.000005 SOL per tx)
- **Address format**: Base58, 32-44 characters

### Default Behavior

Solana is the default chain when not specified:

```typescript
// These are equivalent
await client.trading.swap({ inputToken: 'SOL', outputToken: 'USDC', amount: '1' });
await client.trading.swap({ inputToken: 'SOL', outputToken: 'USDC', amount: '1', chain: 'solana' });
```

### DEX Ecosystem

| DEX | Type | Notes |
|-----|------|-------|
| Raydium | AMM | Most liquidity |
| Orca | Concentrated | Efficient swaps |
| Jupiter | Aggregator | Best routing |
| Meteora | DAMM | OpenClaw pools |
| Pumpfun | Bonding curve | New tokens |

### Solana-Specific Features

```typescript
// Pumpfun trending (Solana only)
const pumpfun = await client.dex.pumpfun({ maxAge: 24 });

// Solana RPC
const slot = await client.rpc.call('solana', 'getSlot', []);
const balance = await client.rpc.call('solana', 'getBalance', [address]);
```

## Ethereum

### Characteristics

- **Consensus**: Proof of Stake
- **Finality**: ~12 minutes (safe), ~15s (fast)
- **Gas**: Variable, can be expensive ($1-$100+)
- **Address format**: Hex, 0x prefix, 42 characters

### Usage

```typescript
// Ethereum swap
await client.trading.swap({
  inputToken: 'ETH',
  outputToken: 'USDC',
  amount: '0.1',
  chain: 'ethereum'
});

// Ethereum RPC
const balance = await client.rpc.call('ethereum', 'eth_getBalance', [address, 'latest']);
```

### DEX Ecosystem

| DEX | Version | Notes |
|-----|---------|-------|
| Uniswap | v2, v3 | Primary liquidity |
| SushiSwap | v2 | Alternative |
| Curve | - | Stablecoin specialist |

## Base

### Characteristics

- **Type**: Optimistic Rollup (L2)
- **Finality**: ~2s (L2), ~7 days (L1 finality)
- **Gas**: Very low ($0.01-$0.10)
- **Address format**: Same as Ethereum (0x...)

### Usage

```typescript
// Base swap
await client.trading.swap({
  inputToken: 'ETH',
  outputToken: 'USDC',
  amount: '0.1',
  chain: 'base'
});

// Bridge Solana → Base
await client.trading.bridge({
  inputToken: 'SOL',
  amount: '1',
  sourceChain: 'solana',
  destinationChain: 'base'
});
```

### Popular on Base

- Meme tokens
- New DeFi protocols
- NFT marketplaces

## Arbitrum

### Characteristics

- **Type**: Optimistic Rollup (L2)
- **Finality**: ~250ms (L2)
- **Gas**: Low ($0.10-$1.00)
- **Address format**: Same as Ethereum

### Usage

```typescript
// Arbitrum swap
await client.trading.swap({
  inputToken: 'ETH',
  outputToken: 'ARB',
  amount: '0.1',
  chain: 'arbitrum'
});
```

### DEX Ecosystem

| DEX | Notes |
|-----|-------|
| GMX | Perpetuals leader |
| Camelot | Native DEX |
| Uniswap | v3 deployed |

## Optimism

### Characteristics

- **Type**: Optimistic Rollup (L2)
- **Finality**: ~2s (L2)
- **Gas**: Low ($0.05-$0.50)
- **Address format**: Same as Ethereum

### Usage

```typescript
// Optimism swap
await client.trading.swap({
  inputToken: 'ETH',
  outputToken: 'OP',
  amount: '0.1',
  chain: 'optimism'
});
```

## Polygon

### Characteristics

- **Type**: Sidechain (PoS)
- **Finality**: ~2s
- **Gas**: Very low ($0.001-$0.01)
- **Address format**: Same as Ethereum
- **Native token**: MATIC (not ETH)

### Usage

```typescript
// Polygon swap
await client.trading.swap({
  inputToken: 'MATIC',
  outputToken: 'USDC',
  amount: '10',
  chain: 'polygon'
});
```

## BSC (BNB Smart Chain)

### Characteristics

- **Type**: EVM-compatible L1
- **Finality**: ~3s
- **Gas**: Low ($0.05-$0.20)
- **Address format**: Same as Ethereum
- **Native token**: BNB

### Usage

```typescript
// BSC swap
await client.trading.swap({
  inputToken: 'BNB',
  outputToken: 'USDC',
  amount: '0.5',
  chain: 'bsc'
});
```

### DEX Ecosystem

| DEX | Notes |
|-----|-------|
| PancakeSwap | Dominant DEX |
| BiSwap | Alternative |

## Cross-Chain Bridges

### Supported Routes

| From | To | Tokens |
|------|----|---------
| Solana | Base | SOL, USDC, ETH |
| Solana | Ethereum | SOL, USDC, ETH |
| Solana | Arbitrum | SOL, USDC, ETH |
| Base | Solana | ETH, USDC |
| Ethereum | Solana | ETH, USDC |

### Bridge Times

| Route | Typical Time |
|-------|-------------|
| Solana → EVM | 2-5 minutes |
| EVM → Solana | 5-15 minutes |
| EVM → EVM | 1-5 minutes |

### Bridge Usage

```typescript
// Get quote
const quote = await client.trading.getBridgeQuote({
  inputToken: 'SOL',
  amount: '1',
  sourceChain: 'solana',
  destinationChain: 'base'
});

// Execute
const result = await client.trading.bridge({
  inputToken: 'SOL',
  amount: '1',
  sourceChain: 'solana',
  destinationChain: 'base'
});
```

## RPC Access

Direct RPC calls to any supported chain:

```typescript
// Get supported chains
const chains = await client.rpc.getChains();

// Solana RPC
await client.rpc.call('solana', 'getSlot', []);
await client.rpc.call('solana', 'getBalance', [address]);
await client.rpc.call('solana', 'getAccountInfo', [address]);

// EVM RPC
await client.rpc.call('ethereum', 'eth_blockNumber', []);
await client.rpc.call('ethereum', 'eth_getBalance', [address, 'latest']);
await client.rpc.call('base', 'eth_call', [calldata, 'latest']);
```

## Address Validation

### Solana

```typescript
function isValidSolanaAddress(addr: string): boolean {
  // Base58, 32-44 characters
  return /^[1-9A-HJ-NP-Za-km-z]{32,44}$/.test(addr);
}
```

### EVM (All EVM chains)

```typescript
function isValidEvmAddress(addr: string): boolean {
  // Hex, 0x prefix, 40 hex chars
  return /^0x[a-fA-F0-9]{40}$/.test(addr);
}
```

## Gas Considerations

### When Gas Matters

| Chain | Typical Cost | Consider |
|-------|-------------|----------|
| Ethereum | $1-$100+ | Wait for low gas, batch txs |
| Solana | $0.001 | Negligible |
| Base/Arb/OP | $0.01-$0.50 | Usually fine |
| Polygon/BSC | $0.01-$0.10 | Usually fine |

### Max Amount & Gas Buffers

When using `"max"` amount, the SDK reserves gas:

| Chain | Buffer |
|-------|--------|
| Solana | 0.001 SOL |
| Ethereum | 0.01 ETH |
| Base | 0.001 ETH |
| Arbitrum | 0.001 ETH |
| Optimism | 0.001 ETH |
| Polygon | 0.1 MATIC |
| BSC | 0.01 BNB |

## Chain Selection Tips

| Goal | Recommended |
|------|-------------|
| Lowest fees | Solana, Polygon |
| Fastest finality | Solana, Arbitrum |
| Largest liquidity | Ethereum, Solana |
| Meme tokens | Solana, Base |
| DeFi protocols | Ethereum, Arbitrum |
| Stablecoins | Any (USDC everywhere) |

## WebSocket Support

Real-time data available for:

```typescript
// DEX WebSocket (all chains)
const dexWs = client.createDexWebSocket();
await dexWs.subscribe({ chain: 'solana' }, callback);

// Chain WebSocket (RPC subscriptions)
const chainWs = client.createChainWebSocket('solana');
await chainWs.subscribe('accountSubscribe', [address], callback);
```

Chain WebSocket supported for Solana with standard RPC subscription methods.
