# System Architecture

## Overview

```mermaid
flowchart TB
    subgraph Data["Data plane"]
      P["Market providers"] --> Q["Quality and freshness gate"]
      Q --> L["Last validated snapshot"]
      L --> D["Parquet / DuckDB"]
    end

    subgraph Research["Research plane"]
      D --> I["Indicator pipeline"]
      I --> S["Strategy screener"]
      S --> BT["Backtest"]
      S --> M["Monitor rules"]
    end

    subgraph Decision["Decision plane"]
      M --> E["SignalEvidence"]
      E --> A["Agent-assisted analysis"]
      A --> R["RiskGate"]
      R --> C["Candidate / Approved intent"]
    end

    subgraph Execution["Execution plane"]
      C --> B["Broker adapter"]
      B --> O["Orders and trades"]
      O --> X["Reconcile"]
      X --> H["HALT / CHECK on mismatch"]
    end

    subgraph Experience["Experience and evidence"]
      UI["React workspace"]
      EVT["Events / durable records"]
      OBS["Health / degraded reasons"]
    end

    D --> UI
    BT --> UI
    E --> EVT
    O --> EVT
    X --> EVT
    EVT --> UI
    OBS --> UI
```

## Data plane

The data path separates acquisition from publication. A snapshot is publishable only after completeness and freshness checks. If a new collection is incomplete, the system keeps the last validated package and exposes its age and degraded reason.

This prevents a temporary partial pull from silently becoming the market-wide truth used by the homepage, screener, or agent.

## Research plane

Indicators are computed in a vectorized pipeline and persisted with the market data used to derive them. Strategies consume the same adjusted-price and indicator conventions used by backtests, reducing research/production drift.

## Decision plane

Agent output is advisory. Tool calling is bounded by declared capabilities, and consequential actions require structured evidence plus policy checks. The decision plane preserves provenance from strategy and monitor rule through the visible draft.

## Execution plane

Broker requests are asynchronous external operations. Local state never invents a terminal outcome. Order status, fills, positions, and available quantity are read from authoritative sources and reconciled before later actions.

## Experience and evidence

The interface distinguishes:

- `unknown`: state cannot currently be established
- `unconfigured`: absence of required configuration is confirmed
- `armed`: required rules are active and waiting
- `degraded`: capability exists with a stated limitation
- `halted`: a safety or reconciliation condition blocks progress

These states are part of the product contract, not cosmetic labels.