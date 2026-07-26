# Product Tour

Archē Quant organizes quantitative work around one traceable path from research to post-trade evidence.

## 1. Prepare data and capabilities

The operator checks data-provider capability, account connectivity, and system health before starting a research or trading workflow. An unavailable provider or broker is shown as a capability state, not disguised as an empty result.

## 2. Screen the market

The screener evaluates the A-share universe with vectorized Polars expressions. Strategy cards explain the trigger logic, filters, and intended market regime so a result is inspectable rather than a black-box recommendation.

Typical strategy families include trend, volume-price, momentum, reversal, volatility, and limit-up behavior.

## 3. Validate with backtests

Backtests include market-specific constraints such as T+1, fees, slippage, stop loss, maximum holding period, position limits, and portfolio exposure. The output connects performance metrics to trade records instead of presenting a single headline return.

## 4. Monitor live conditions

Monitoring rules cover strategy-result changes, stock indicators, price thresholds, and market-wide anomalies. Every alert records the condition that fired and the observed value.

```text
MonitorRule → AlertEvent → visible history → notification → trading draft
```

The safe test path ends at a draft and produces no broker write.

## 5. Review an intent

A strategy trigger becomes evidence, not an order. The operator can inspect provenance, market state, position, cash, limits, authorization, and broker readiness before any consequential action.

## 6. Execute and reconcile

A real request is only an intermediate state. The system must read back the broker order, fills, positions, and reconciliation result. Unknown or inconsistent state remains visible and blocks further writes.

## 7. Review the day

The review layer connects market behavior, strategy signals, alerts, decisions, orders, fills, and unresolved exceptions. It separates observed facts from AI interpretation.

## What “complete” means

| Layer | Evidence |
|---|---|
| Domain | Success, boundary, and failure behavior are defined |
| API and persistence | Events or records survive refresh/restart |
| Frontend | Real page states and interactions are visible |
| External system | Authoritative terminal state is read back |
| Delivery | Completed, pending, blocked, and not-done are separated |

Documentation, builds, mock data, or HTTP 200 responses cannot independently satisfy the full definition.