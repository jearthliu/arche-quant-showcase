# Archē Quant Showcase

> An evidence-driven AI quantitative workstation for China's A-share market.

This repository presents the public product architecture and engineering principles of **Archē Quant**. The production source code, trading credentials, market data, and broker integration remain private.

## What it connects

```text
AI research → data screening → backtest → live monitoring
            → risk gate → approved intent → broker → reconciliation
```

Archē Quant is designed as a complete decision and execution workspace rather than an isolated strategy script.

## Product surface

- Multi-factor stock screening and strategy research
- Historical backtesting and result interpretation
- Real-time market monitoring and degraded-state visibility
- AI-assisted analysis through controlled tool calling
- QMT execution integration with explicit authorization boundaries
- Order, fill, position, and reconciliation views

## Safety architecture

```mermaid
flowchart LR
    S["Strategy"] --> E["SignalEvidence"]
    E --> R["RiskGate"]
    R --> A["ApprovedIntent"]
    A --> B["Broker"]
    B --> C["Reconcile"]
    C -->|Mismatch or unknown| H["HALT / CHECK"]
```

Core rules:

- A signal is not an order.
- A successful request is not a completed trade.
- Every real write requires current authorization and pre-dispatch checks.
- Unknown broker or reconciliation state remains unknown.
- Market data degradation is shown explicitly; stale data is never presented as fresh.
- Final acceptance requires both a visible user workflow and an external terminal-state check.

## Technology

| Layer | Stack |
|---|---|
| Frontend | React, TypeScript, Tailwind CSS, TanStack Query, ECharts |
| Backend | FastAPI, Polars, DuckDB, vectorbt |
| Agent runtime | Tool calling with explicit capability boundaries |
| Data | Parquet, market-data providers, QMT |
| Delivery | Containerized deployment and health probes |

## Public boundary

This showcase intentionally excludes:

- Trading account identifiers and credentials
- Proprietary market data
- Private strategy parameters
- Broker endpoints and operational logs
- Source code that could enable unauthorized trading

## Status

Active private development. Public documentation will expand as components become safe and useful to release.

## Contact

Open an issue in this repository for architecture and engineering discussions.