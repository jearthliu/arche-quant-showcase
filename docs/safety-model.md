# Safety Model

Archē Quant treats trading as a consequential external-write system. Safety therefore depends on authority, data quality, broker state, and reconciliation agreeing at the moment of dispatch.

## Safety chain

```mermaid
stateDiagram-v2
    [*] --> Strategy
    Strategy --> SignalEvidence
    SignalEvidence --> RiskGate
    RiskGate --> ApprovedIntent: policy passes
    RiskGate --> Halted: policy fails or state unknown
    ApprovedIntent --> Broker: current authorization
    Broker --> Reconcile
    Reconcile --> Complete: authoritative terminal state
    Reconcile --> Checking: pending or unknown
    Reconcile --> Halted: mismatch
```

## Pre-dispatch checks

A real write requires current checks for:

- authenticated identity and action-specific authorization
- market session and symbol eligibility
- market-data freshness and completeness
- cash, holdings, and broker-reported sellable quantity
- price limits and order parameters
- broker connectivity and write mode
- reconciliation health and unresolved orders

Passing yesterday, earlier in the session, or in a different browser does not satisfy a current check.

## State rules

| Situation | Safe behavior |
|---|---|
| Signal triggered | Record evidence; do not create an order |
| Market closed | Preserve a candidate intent; do not pre-authorize a future real order |
| Quote stale or incomplete | Block dispatch and show data age/reason |
| Broker request accepted | Mark submitted/pending, not filled |
| Order status unknown | Keep unknown and stop dependent actions |
| Local/external mismatch | Halt writes and reconcile |
| Sell quantity needed | Use broker-reported sellable quantity |
| Authorization missing | Require explicit human approval |

## Offline and online acceptance

The system uses two validation tracks:

- **Offline/shadow:** contracts, event records, page states, synthetic inputs, and zero-side-effect broker simulation.
- **Online/live:** the smallest explicitly authorized external action followed by broker terminal-state and trade readback.

Offline success does not grant live authority. Online conditions such as market hours, account state, and per-action approval remain separate gates.

## Evidence hierarchy

```text
Code exists
  < tests or build pass
  < API and persistence agree
  < real page and interaction agree
  < external authoritative terminal state agrees
```

Each level is useful, but none may be reported as a higher level without its evidence.