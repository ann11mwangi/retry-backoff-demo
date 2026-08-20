# Retry + Exponential Backoff

**Northstar Retail Co. — Sprint 2 | Assignment 1: Independent Learning & Blocker Log**

## What This Is

A mini-prototype demonstrating the Retry with Exponential Backoff pattern — a technique for gracefully handling temporary failures when calling an external API.

Instead of giving up after one failed request, or retrying instantly and hammering the server, the function waits progressively longer between each attempt (1s - 2s - 4s). This gives a struggling service time to recover and avoids overwhelming it with repeated requests.

## Why We Need It

Northstar's inventory sync service polls a warehouse API to keep stock data accurate. Real-world APIs fail intermittently — timeouts, rate limits, brief outages. Without retry logic, a single blip means stale inventory data or a crashed service. This pattern lets the system recover from transient failures on its own, without manual intervention.

## How It Works

1. `mockEndpoint.js` simulates a flaky API — it fails on the first two calls, then succeeds on the third.
2. `retry.js` wraps any async function in retry logic. On failure, it waits `baseDelay * 2^(attempt - 1)` milliseconds before trying again — producing delays of 1s, 2s, then 4s.
3. `index.js` runs the mock endpoint through the retry wrapper and logs each attempt.

## How to Run

```bash
git clone https://github.com/ann11mwangi/retry-backoff-demo.git
cd retry-backoff-demo
npm install
node index.js
```

## Expected Output

```
Attempt 1...
 Attempt 1 failed: Simulated failure #1
Waiting 1s before retrying...
Attempt 2...
 Attempt 2 failed: Simulated failure #2
Waiting 2s before retrying...
Attempt 3...
Success on attempt 3: { status: 'success', data: 'warehouse stock: 42 units' }
Final result: { status: 'success', data: 'warehouse stock: 42 units' }
```

## Files

| File | Purpose |
|---|---|
| `mockEndpoint.js` | Simulated flaky warehouse API |
| `retry.js` | Core retry + exponential backoff logic |
| `index.js` | Entry point, wires everything together |
| `BLOCKER_JOURNAL.md` | Log of resources consulted and issues resolved independently |

