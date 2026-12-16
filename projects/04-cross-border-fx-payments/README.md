# Cross-Border Multi-Currency FX Payments

[← Portfolio](../../README.md) · [Architecture decisions](decisions.md) · [Demo backlog](demo-backlog.md)

> Professional experience summary based on my CV. The architecture below is a public, anonymized reference design, not an as-built employer architecture. Technologies and numerical targets in the reference design are proposed unless independently verified.

## Professional contribution

**Role:** Deputy Manager – Technical · Banking / FX

Architected and enhanced FX banking applications supporting multi-currency cross-border payments through third-party FX services across web and desktop channels. Designed integration flows, interface contracts, error handling and release-readiness criteria.

## Business problem

Coordinate FX quote acceptance and payment execution across external providers while preventing duplicate execution, handling uncertain responses and exposing auditable transaction state.

## Scope and boundaries

Quote, beneficiary validation, payment instruction, provider execution, status tracking and reconciliation. Financial ledger and compliance screening are illustrative extensions, not asserted as delivered components.

## Reference architecture

```mermaid
flowchart LR
  U[Web or desktop client] --> G[API facade]
  G --> F[Quote service]
  F --> X[FX provider adapter]
  G --> P[Payment orchestrator]
  P --> R[Risk and compliance interface]
  P --> D[(Transaction and outbox store)]
  P --> A[Bank or payment provider adapter]
  A --> B[External provider]
  D --> E[Outbox relay and broker]
  E --> W[Status and reconciliation workers]
  W --> D
  W --> L[(Illustrative financial ledger)]
```

**Candidate technology stack:** C#, ASP.NET Core / .NET Framework, WCF, SQL Server, provider adapters, message broker, outbox (reference choices).

## Key interaction

```mermaid
sequenceDiagram
  actor U as Client
  participant Q as Quote service
  participant P as Payment API
  participant D as Transaction store
  participant B as Provider adapter
  U->>Q: Request FX quote
  Q-->>U: Quote ID and expiry
  U->>P: Accept quote with idempotency key
  P->>D: Persist validated instruction
  P->>B: Submit using stable reference
  alt Confirmed response
    B-->>P: Accepted or rejected
    P->>D: Persist provider status
  else Timeout or uncertain response
    P->>D: Mark pending confirmation
    P->>B: Query authoritative status
  end
  P-->>U: Current payment status
```

## Architecture decisions

- **Durable idempotency:** Bind request key to canonical request hash and persist before submission. See [ADR-001](decisions.md#adr-001).
- **Explicit payment state machine:** Separate pending, submitted, confirmed, rejected and reconciliation-required states. See [ADR-002](decisions.md#adr-002).
- **Transactional outbox:** Commit state changes and outgoing event records atomically in local SQL. See [ADR-003](decisions.md#adr-003).

## Non-functional requirements

These are illustrative design/test objectives, not historical production measurements. Validate targets against stakeholder needs, load model, dependency SLAs and budget.

| Quality attribute | Proposed target / validation |
|---|---|
| Correctness | No duplicate execution for repeated operation IDs in synthetic failure tests; never promise distributed exactly-once delivery. |
| Auditability | Every state change has timestamp, reference and reason; redact sensitive values. |
| Latency | Illustrative p95 ≤ 500 ms for accepting a durable local instruction, excluding external execution. |

## Failure modes and resilience

| Failure | Response |
|---|---|
| Expired quote | Reject expired quote or request a fresh price. |
| Provider timeout after execution | Do not blindly retry; query by stable reference and reconcile. |
| Duplicate webhook | Verify authenticity and deduplicate by provider event ID. |
| Reconciliation mismatch | Create an exception workflow; require controlled resolution. |

## Security and privacy

Strong customer/staff authorization, authenticated provider calls, encrypted transport and storage, protected credentials, masked logs, separation of duties and audit trails. Regulatory checks are modeled as interfaces, not compliance claims.

## Deployment and operations

Reference: stateless API and adapter services, SQL HA/DR design, independently scaled outbox and reconciliation workers, private provider connectivity where supported, dashboards for stuck transactions.

Use structured telemetry, correlation/trace IDs, dependency latency, error rates and relevant domain metrics. Alert against agreed SLOs and rehearse recovery. Never log sensitive payloads.

## Public implementation plan

Build synthetic quote and payment state-machine APIs, a mock provider that can commit then time out, and a test proving stable-reference recovery and idempotency.

See the [demo backlog](demo-backlog.md). It is a proposed clean-room demonstration, not a claim of a completed public implementation.

## Outcome and evidence

The professional contribution was architecture and integration design as described above. Quantified business impact and original client artifacts are not published here. Reference design trade-offs and validation scenarios are included to demonstrate architectural thinking.
