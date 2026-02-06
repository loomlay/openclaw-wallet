# Market Analysis

This guide covers DEX data access, market research, and real-time WebSocket feeds.

## DEX Data Overview

The SDK integrates with DexScreener for comprehensive market data across chains. Data includes trading pairs, volume, liquidity, price changes, and safety scores.

## Trending Pairs

Get the hottest trading pairs by trending score:

```typescript
const trending = await client.dex.trending({
  chain: 'solana',
  minLiquidity: 10000,
  limit: 20
});

// Response:
// {
//   chain: "solana",
//   data: [
//     {
//       chain: "solana",
//       protocol: "raydium",
//       pairAddress: "...",
//       baseToken: { address, symbol, name },
//       price: { usd: 0.0001, change24h: 45.2 },
//       liquidity: { usd: 150000 },
//       volume: { h24: 500000 },
//       txns: 12500,
//       fdv: 1000000,
//       safetyScore: 75
//     }
//   ],
//   pagination: { total, limit, offset, hasMore }
// }
```

## Volume Leaders

Get pairs with highest trading volume:

```typescript
const volume = await client.dex.volume({
  chain: 'solana',
  minLiquidity: 50000
});
```

## Gainers & Losers

```typescript
// Top price gainers
const gainers = await client.dex.gainers({
  chain: 'solana',
  limit: 10
});

// Top price losers
const losers = await client.dex.losers({
  chain: 'solana',
  limit: 10
});
```

## New Pairs

Get recently created pairs (< 24 hours old):

```typescript
const newPairs = await client.dex.new({
  chain: 'solana',
  minLiquidity: 5000
});

// Response includes maxAgeHours
```

## Pumpfun Trending

Solana-specific endpoint for Pumpfun bonding curve tokens:

```typescript
const pumpfun = await client.dex.pumpfun({
  maxAge: 24,        // Hours since creation
  maxProgress: 80,   // Max bonding curve progress %
  limit: 20
});
```

**Pumpfun-specific fields:**
- Progress towards bonding curve completion
- Time until graduation to full DEX

## Advanced Query

Build custom queries with multiple filters:

```typescript
const results = await client.dex.query({
  chain: 'solana',
  timeframe: 'h24',           // m5, h1, h6, h24
  rankBy: 'volume',           // volume, txns, priceChangeH24, liquidity, fdv
  order: 'desc',              // asc, desc
  filters: {
    liquidity: { min: 50000, max: 1000000 },
    volume24h: { min: 100000 },
    txns24h: { min: 500 },
    fdv: { min: 100000, max: 10000000 },
    priceChange24h: { min: 10 },   // At least +10%
    age: { min: 24, max: 168 }     // 1-7 days old
  },
  minSafetyScore: 50,
  limit: 100,
  offset: 0
});
```

## Filter Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `chain` | string | solana, ethereum, base, bsc, polygon, arbitrum, optimism, avalanche |
| `dex` | string | Filter by DEX (raydium, orca, uniswap) |
| `minLiquidity` | number | Minimum liquidity USD |
| `maxLiquidity` | number | Maximum liquidity USD |
| `minVolume` | number | Minimum 24h volume |
| `minTxns` | number | Minimum 24h transactions |
| `minAge` | number | Minimum age in hours |
| `maxAge` | number | Maximum age in hours |
| `minSafetyScore` | number | Minimum safety score (0-100) |
| `limit` | number | Results per page (default 20, max 100) |
| `offset` | number | Pagination offset |

## Ranking Options

| Value | Description |
|-------|-------------|
| `trendingScoreH6` | 6-hour trending algorithm |
| `volume` | 24h trading volume |
| `txns` | Transaction count |
| `priceChangeH24` | 24h price change % |
| `priceChangeH6` | 6h price change % |
| `priceChangeH1` | 1h price change % |
| `liquidity` | Current liquidity |
| `fdv` | Fully diluted valuation |
| `marketCap` | Market capitalization |

## Safety Scores

DexScreener provides safety scores (0-100) based on:

| Score Range | Risk Level | Typical Characteristics |
|-------------|------------|------------------------|
| 80-100 | Low | Verified, high liquidity, established |
| 50-79 | Medium | Some verification, decent liquidity |
| 20-49 | High | Unverified, low liquidity, new |
| 0-19 | Very High | Red flags detected |

**Safety flags that lower score:**
- Honeypot detection
- High sell tax
- Ownership not renounced
- Low liquidity
- Very new token
- Suspicious trading patterns

### Interpreting Safety

```typescript
// Only show safer tokens to users
const safePairs = await client.dex.trending({
  chain: 'solana',
  minSafetyScore: 50
});

// When displaying risky tokens, warn users
for (const pair of results.data) {
  if (pair.safetyScore < 30) {
    // Warn: "This token has a low safety score (X). Trade with caution."
  }
  if (pair.safetyFlags?.includes('honeypot')) {
    // Warn: "Honeypot risk detected - sells may fail"
  }
}
```

## Token Research

### Search Tokens

```typescript
const results = await client.tokens.search('BONK');

// Returns:
// [
//   {
//     address: "DezXAZ...",
//     symbol: "BONK",
//     name: "Bonk",
//     chain: "solana",
//     price: 0.000025,
//     priceChange24h: 5.2,
//     volume24h: 50000000,
//     liquidity: 10000000,
//     safetyScore: 85
//   }
// ]
```

### Get Token Price

```typescript
const price = await client.tokens.getPrice('SOL');

// Response:
// {
//   token: "SOL",
//   price: 150.25,
//   chain: "solana"
// }
```

### Get Token Details

```typescript
const details = await client.tokens.getDetails('token_address');

// Response includes:
// - Basic info (name, symbol, decimals)
// - Market data (price, volume, liquidity)
// - Holders count
// - Social links
// - Safety analysis
```

### Get Chart Data

```typescript
const chart = await client.tokens.getChart('token_address');

// Returns OHLCV candles for price charting
```

## WebSocket: Real-Time Data

For real-time market updates, use WebSockets:

```typescript
const dexWs = client.createDexWebSocket();
await dexWs.connect();

// Subscribe to trending with filters
const subId = await dexWs.subscribe(
  {
    chain: 'solana',
    minLiquidity: 10000
  },
  // Initial snapshot
  (pairs) => console.log('Snapshot:', pairs.length, 'pairs'),
  // Incremental updates
  (diff) => {
    console.log('Added:', diff.added.length);
    console.log('Updated:', diff.updated.length);
    console.log('Removed:', diff.removed.length);
  }
);

// Later: cleanup
dexWs.unsubscribe(subId);
dexWs.disconnect();
```

### WebSocket Events

| Event | Description |
|-------|-------------|
| `snapshot` | Full initial data set |
| `update` | Incremental changes (added, updated, removed pairs) |

### Reconnection

WebSocket auto-reconnects by default. Configure:

```typescript
const dexWs = client.createDexWebSocket({
  reconnect: true,           // Auto-reconnect (default true)
  maxReconnectAttempts: 5,   // Max retries
  reconnectDelay: 1000       // Base delay (exponential backoff)
});
```

## DEX Status

Check service health:

```typescript
const status = await client.dex.status();

// Response:
// {
//   cacheStats: { size, hitRate, lastCleanup },
//   circuitBreaker: { state, failures },
//   credentials: { hasApiKey },
//   websocketEnabled: true
// }
```

## Research Workflow

### Finding New Opportunities

```typescript
// 1. Get trending with safety filter
const trending = await client.dex.trending({
  chain: 'solana',
  minLiquidity: 10000,
  minSafetyScore: 40
});

// 2. Analyze top picks
for (const pair of trending.data.slice(0, 5)) {
  // Get detailed info
  const details = await client.tokens.getDetails(pair.baseToken.address);

  // Check metrics
  console.log(`
    ${pair.baseToken.symbol}
    Price: $${pair.price.usd}
    24h Change: ${pair.price.change24h}%
    Volume: $${pair.volume.h24}
    Liquidity: $${pair.liquidity.usd}
    Safety: ${pair.safetyScore}/100
  `);
}
```

### Due Diligence Checklist

When researching a token:

- [ ] Safety score > 40
- [ ] Liquidity > $10k
- [ ] 24h volume > $1k
- [ ] Age > 24 hours
- [ ] No honeypot flags
- [ ] Reasonable holder distribution
- [ ] Verified contract if available

## Rate Limits

| Endpoint | Limit |
|----------|-------|
| Trending | 60/minute |
| Volume | 60/minute |
| Gainers/Losers | 60/minute |
| New pairs | 60/minute |
| Pumpfun | 30/minute |
| Advanced query | 30/minute |
| Token search | 60/minute |
| Token details | 60/minute |
| Status | 120/minute |
