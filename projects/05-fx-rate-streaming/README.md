# Real-Time FX Rate Distribution Engine

[← Portfolio](../../README.md) · [Architecture decisions](decisions.md) · [Demo backlog](demo-backlog.md)

> Professional experience summary based on my CV. The architecture below is a public, anonymized reference design, not an as-built employer architecture. Technologies and numerical targets in the reference design are proposed unless independently verified.

## Professional contribution

**Role:** Deputy Manager – Technical · Financial data distribution

Designed a real-time rate-streaming solution distributing foreign-currency rates to multiple downstream banking applications with pricing consistency and low-latency expectations.

## Business problem

Ingest provider FX rates, normalize and distribute them to multiple consumers while maintaining freshness and consistent versioned pricing.

## Scope and boundaries

Provider ingestion, validation, normalization, per-currency-pair ordering, current rate projection, replay and subscriber delivery. Trade execution remains outside the rate distribution boundary.

## Reference architecture

```mermaid
flowchart LR
  P[FX rate providers] --> A[Ingestion adapters]
  A --> V[Validate and normalize]
  V --> E[Partitioned event stream]
  E --> W[Rate projection worker]
  W --> C[(Current-rate cache)]
  E --> H[(Historical rate archive)]
  E --> F[Subscriber delivery workers]
  F --> D[Banking applications]
  C --> Q[Quote read API]
  Q --> D
```

**Candidate technology stack:** C#, .NET, provider adapters, Kafka or Azure Event Hubs, Redis, SQL Server, streaming consumers (reference choices).

## Key interaction

```mermaid
sequenceDiagram
  participant P as Rate provider
  participant I as Ingestion adapter
  participant E as Event stream
  participant W as Projection worker
  participant C as Current rate cache
  participant A as Downstream application
  P->>I: Rate update with sequence
  I->>E: Validated normalized event
  E->>W: Ordered update by pair
  W->>C: Conditional version update
  A->>C: Read current rate via API
  C-->>A: Rate, version and freshness
  E->>A: Subscriber receives update via adapter
```

## Architecture decisions

- **Partition by currency pair:** Preserve order within each pair when using a partitioned stream. See [ADR-001](decisions.md#adr-001).
- **Versioned materialized cache:** Use conditional updates by sequence or agreed provider version; include timestamps and freshness. See [ADR-002](decisions.md#adr-002).
- **Explicit stale-rate policy:** Mark rates stale beyond a configured age and reject quote generation where required. See [ADR-003](decisions.md#adr-003).

## Non-functional requirements

These are illustrative design/test objectives, not historical production measurements. Validate targets against stakeholder needs, load model, dependency SLAs and budget.

| Quality attribute | Proposed target / validation |
|---|---|
| Freshness | Illustrative p95 ≤ 250 ms ingestion-to-projection under a defined synthetic load. |
| Ordering | Reject older updates for the same pair and source version; specify restart and failover semantics. |
| Resilience | Recover projections from durable stream or snapshot; monitor consumer lag and missing rates. |

## Failure modes and resilience

| Failure | Response |
|---|---|
| Provider disconnect | Mark affected rates stale; fail over only according to pricing policy. |
| Out-of-order rate | Compare source version and sequence before update. |
| Slow consumer | Use independent consumer groups, backpressure and replay. |
| Cache loss | Rebuild from retained events or latest snapshot before serving. |

## Security and privacy

Authenticate market-data feeds, authorize consumer subscriptions, protect commercial pricing data, audit source/failover and quote versions, encrypt traffic.

## Deployment and operations

Reference: horizontally scaled ingestion and projection workers, partitioned durable stream, highly available cache, archive with retention, independent subscriber groups and observability.

Use structured telemetry, correlation/trace IDs, dependency latency, error rates and relevant domain metrics. Alert against agreed SLOs and rehearse recovery. Never log sensitive payloads.

## Public implementation plan

Implement synthetic rate publisher and versioned projection, replay events and demonstrate stale-rate rejection and out-of-order handling.

See the [demo backlog](demo-backlog.md). It is a proposed clean-room demonstration, not a claim of a completed public implementation.

## Outcome and evidence

The professional contribution was architecture and integration design as described above. Quantified business impact and original client artifacts are not published here. Reference design trade-offs and validation scenarios are included to demonstrate architectural thinking.
