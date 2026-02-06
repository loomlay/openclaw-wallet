# Error Handling

This guide covers SDK error types, recovery patterns, and retry strategies.

## Error Hierarchy

```
LoomLayError (base)
├── ApiError
│   └── RateLimitError
├── NetworkError
│   └── TimeoutError
├── WebSocketError
├── ConfigurationError
└── ValidationError
```

## Error Types

### ApiError

Errors returned by the API (HTTP 4xx/5xx responses).

```typescript
import { ApiError } from '@loomlay/openclaw-wallet-sdk';

try {
  await client.trading.swap(params);
} catch (error) {
  if (error instanceof ApiError) {
    console.log('Message:', error.message);
    console.log('Status:', error.status);     // HTTP status code
    console.log('Code:', error.code);         // Error code
    console.log('Details:', error.details);   // Additional context
  }
}
```

### API Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `BAD_REQUEST` | 400 | Invalid request parameters |
| `UNAUTHORIZED` | 401 | Missing or invalid API key |
| `FORBIDDEN` | 403 | Action not allowed |
| `NOT_FOUND` | 404 | Resource not found |
| `CONFLICT` | 409 | Resource already exists |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |
| `NOT_IMPLEMENTED` | 501 | Feature not available |

### RateLimitError

Extends ApiError with retry information.

```typescript
import { RateLimitError } from '@loomlay/openclaw-wallet-sdk';

try {
  await client.trading.swap(params);
} catch (error) {
  if (error instanceof RateLimitError) {
    console.log('Retry after:', error.retryAfter, 'seconds');
    // Wait and retry
    await sleep(error.retryAfter * 1000);
    await client.trading.swap(params);
  }
}
```

### NetworkError

Connection failures, DNS issues, etc.

```typescript
import { NetworkError } from '@loomlay/openclaw-wallet-sdk';

try {
  await client.wallet.get();
} catch (error) {
  if (error instanceof NetworkError) {
    console.log('Network issue:', error.message);
    console.log('Cause:', error.cause);  // Original error
    // Retry with exponential backoff
  }
}
```

### TimeoutError

Request took too long (extends NetworkError).

```typescript
import { TimeoutError } from '@loomlay/openclaw-wallet-sdk';

try {
  await client.trading.bridge(params);  // Bridges can be slow
} catch (error) {
  if (error instanceof TimeoutError) {
    console.log('Request timed out');
    // The operation may still be processing
    // Check status before retrying
  }
}
```

### WebSocketError

WebSocket-specific errors.

```typescript
import { WebSocketError } from '@loomlay/openclaw-wallet-sdk';

dexWs.onError((error) => {
  if (error instanceof WebSocketError) {
    console.log('WS Error:', error.message);
    console.log('Code:', error.code);
    console.log('Subscription:', error.subscriptionId);
  }
});
```

#### WebSocket Error Codes

| Code | Description |
|------|-------------|
| `INVALID_MESSAGE` | Malformed message |
| `INVALID_FILTER` | Bad subscription filter |
| `MAX_SUBSCRIPTIONS_EXCEEDED` | Too many subscriptions |
| `SUBSCRIPTION_NOT_FOUND` | Unknown subscription ID |
| `UPSTREAM_ERROR` | Backend service error |
| `UPSTREAM_DISCONNECTED` | Lost upstream connection |

### ConfigurationError

Invalid client configuration.

```typescript
import { ConfigurationError } from '@loomlay/openclaw-wallet-sdk';

try {
  const client = new OpenClawWallet({ apiKey: '' });
} catch (error) {
  if (error instanceof ConfigurationError) {
    console.log('Config error:', error.message);
    // "API key is required"
  }
}
```

### ValidationError

Client-side validation failures.

```typescript
import { ValidationError } from '@loomlay/openclaw-wallet-sdk';

// The SDK validates some inputs before sending
// e.g., address formats, amount formats
```

## Recovery Patterns

### Pattern 1: Simple Retry

For transient errors (network, timeout):

```typescript
async function withRetry<T>(
  fn: () => Promise<T>,
  maxAttempts = 3,
  delayMs = 1000
): Promise<T> {
  let lastError: Error;

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error as Error;

      if (error instanceof ApiError && error.status < 500) {
        // Client errors shouldn't be retried
        throw error;
      }

      if (attempt < maxAttempts) {
        await sleep(delayMs * attempt);  // Linear backoff
      }
    }
  }

  throw lastError!;
}

// Usage
const result = await withRetry(() => client.trading.swap(params));
```

### Pattern 2: Rate Limit Handling

```typescript
async function withRateLimitRetry<T>(fn: () => Promise<T>): Promise<T> {
  try {
    return await fn();
  } catch (error) {
    if (error instanceof RateLimitError && error.retryAfter) {
      console.log(`Rate limited. Waiting ${error.retryAfter}s...`);
      await sleep(error.retryAfter * 1000);
      return await fn();
    }
    throw error;
  }
}
```

### Pattern 3: Exponential Backoff

```typescript
async function withExponentialBackoff<T>(
  fn: () => Promise<T>,
  maxAttempts = 5,
  baseDelayMs = 1000,
  maxDelayMs = 30000
): Promise<T> {
  let lastError: Error;

  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error as Error;

      if (error instanceof ApiError && error.status < 500) {
        throw error;
      }

      if (attempt < maxAttempts - 1) {
        const delay = Math.min(
          baseDelayMs * Math.pow(2, attempt),
          maxDelayMs
        );
        const jitter = Math.random() * delay * 0.1;  // 10% jitter
        await sleep(delay + jitter);
      }
    }
  }

  throw lastError!;
}
```

### Pattern 4: Transaction Safety

For operations that might be partially complete:

```typescript
async function safeSwap(params: SwapRequest) {
  // 1. Get quote first
  const quote = await client.trading.getSwapQuote(params);

  // 2. Confirm with user
  if (!userConfirms(quote)) return null;

  try {
    // 3. Execute
    return await client.trading.swap(params);
  } catch (error) {
    if (error instanceof TimeoutError) {
      // Transaction might have succeeded
      // Check balance before retrying
      const wallet = await client.wallet.get();
      // Compare balances to determine if swap happened
      return { status: 'unknown', checkBalance: wallet };
    }
    throw error;
  }
}
```

## Error Handling by Operation

### Wallet Operations

```typescript
try {
  await client.wallet.create();
} catch (error) {
  if (error instanceof ApiError) {
    switch (error.code) {
      case 'CONFLICT':
        // Wallet already exists - use get() instead
        return await client.wallet.get();
      case 'UNAUTHORIZED':
        // Invalid API key
        throw new Error('Please check your API key');
    }
  }
  throw error;
}
```

### Trading Operations

```typescript
try {
  await client.trading.swap(params);
} catch (error) {
  if (error instanceof ApiError) {
    switch (error.code) {
      case 'BAD_REQUEST':
        // Invalid token, amount, or parameters
        // Parse error.details for specifics
        break;
      case 'NOT_FOUND':
        // Token not found or no route available
        // Try searching for the token first
        break;
      case 'FORBIDDEN':
        // Insufficient balance
        // Check balance and show to user
        break;
    }
  }
  throw error;
}
```

### Token Launch

```typescript
try {
  await client.tokenize.launch(params);
} catch (error) {
  if (error instanceof ApiError) {
    switch (error.code) {
      case 'CONFLICT':
        // Already has a token
        const info = await client.tokenize.getInfo();
        return { existing: info };
      case 'BAD_REQUEST':
        // Invalid name, symbol, or tier
        // Show validation error to user
        break;
    }
  }
  throw error;
}
```

## User-Friendly Error Messages

Transform technical errors into understandable messages:

```typescript
function getUserMessage(error: unknown): string {
  if (error instanceof RateLimitError) {
    return `Too many requests. Please wait ${error.retryAfter} seconds.`;
  }

  if (error instanceof ApiError) {
    switch (error.code) {
      case 'UNAUTHORIZED':
        return 'Authentication failed. Please check your API key.';
      case 'FORBIDDEN':
        return 'You don\'t have permission for this action.';
      case 'NOT_FOUND':
        return 'The requested resource was not found.';
      case 'CONFLICT':
        return 'This resource already exists.';
      case 'BAD_REQUEST':
        return `Invalid request: ${error.message}`;
      case 'INTERNAL_ERROR':
        return 'Server error. Please try again later.';
    }
  }

  if (error instanceof NetworkError) {
    return 'Network connection failed. Please check your internet.';
  }

  if (error instanceof TimeoutError) {
    return 'Request timed out. The operation may still be processing.';
  }

  return 'An unexpected error occurred.';
}
```

## Logging Best Practices

```typescript
function logError(error: unknown, context: object = {}) {
  if (error instanceof ApiError) {
    console.error('API Error', {
      message: error.message,
      status: error.status,
      code: error.code,
      // DON'T log details if they might contain sensitive data
      ...context
    });
  } else if (error instanceof NetworkError) {
    console.error('Network Error', {
      message: error.message,
      ...context
    });
  } else {
    console.error('Unknown Error', {
      message: error instanceof Error ? error.message : 'Unknown',
      ...context
    });
  }
}
```

## Testing Error Handling

```typescript
// Mock rate limit for testing
async function testRateLimitHandling() {
  const mockClient = {
    trading: {
      swap: jest.fn()
        .mockRejectedValueOnce(new RateLimitError('Rate limited', 5))
        .mockResolvedValueOnce({ success: true })
    }
  };

  const result = await withRateLimitRetry(
    () => mockClient.trading.swap(params)
  );

  expect(result.success).toBe(true);
  expect(mockClient.trading.swap).toHaveBeenCalledTimes(2);
}
```
