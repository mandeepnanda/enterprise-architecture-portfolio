# Airline Self-Service Kiosk Platform

[← Portfolio](../../README.md) · [Architecture decisions](decisions.md) · [Demo backlog](demo-backlog.md)

> Professional experience summary based on my CV. The architecture below is a public, anonymized reference design, not an as-built employer architecture. Technologies and numerical targets in the reference design are proposed unless independently verified.

## Professional contribution

**Role:** Senior Technical Architect · Airline / hospitality programme

Defined end-to-end service responsibilities, external integration touchpoints, component views, and Azure technical designs for a React and .NET-based self-service kiosk platform. Guided architecture reviews and engineering alignment.

## Business problem

Enable passengers to perform check-in and baggage-related self-service at airport kiosks while integrating with airline systems and local devices. Minimize disruption when a device, network or airline dependency fails.

## Scope and boundaries

Passenger session, flight/booking lookup, check-in, baggage, payment hand-off, kiosk configuration and device integration. Airline DCS remains authoritative for passenger and check-in status.

## Reference architecture

```mermaid
flowchart LR
  P[Passenger] --> K[React kiosk]
  K --> L[Local device middleware]
  L --> D[Readers and printers]
  K --> G[API gateway]
  A[Staff portal] --> G
  G --> S[Session and check-in APIs]
  G --> C[Configuration API]
  C --> DB[(Configuration store)]
  S --> X[DCS adapter]
  X --> DCS[Airline DCS]
  S --> E[Event broker]
  E --> W[Event workers]
  S --> PAY[Payment adapter]
  PAY --> PSP[Payment provider]
```

**Candidate technology stack:** React, ASP.NET Core, API gateway, Kafka, Couchbase, Kubernetes / Azure, OpenTelemetry, mTLS (reference design choices).

## Key interaction

```mermaid
sequenceDiagram
  actor P as Passenger
  participant K as Kiosk
  participant G as Gateway
  participant S as Session and check-in API
  participant A as DCS adapter
  participant D as Airline DCS
  P->>K: Enter booking reference and surname
  K->>G: Create passenger session
  G->>S: Authenticated kiosk request
  S->>A: Validate booking
  A->>D: Retrieve booking
  D-->>A: Eligible booking
  A-->>S: Normalized response
  S-->>K: Short-lived session token
  K->>G: Check-in with operation ID
  G->>S: Authorized request
  S->>A: Check-in operation
  A->>D: Submit check-in
  D-->>A: Confirmation
  A-->>S: Confirmed status
  S-->>K: Boarding pass details
  K->>K: Print using local middleware
```

## Architecture decisions

- **Hybrid synchronous and asynchronous communication:** Use synchronous DCS calls when the passenger needs an immediate authoritative response; events for notifications and downstream side effects. See [ADR-001](decisions.md#adr-001).
- **Separate kiosk identity and passenger session:** Use per-device certificates at the gateway and short-lived scoped passenger tokens. See [ADR-002](decisions.md#adr-002).
- **Isolate airline-specific integration:** Place protocol translation in adapters behind canonical contracts. See [ADR-003](decisions.md#adr-003).

## Non-functional requirements

These are illustrative design/test objectives, not historical production measurements. Validate targets against stakeholder needs, load model, dependency SLAs and budget.

| Quality attribute | Proposed target / validation |
|---|---|
| Interactive latency | Illustrative p95 ≤ 2 s for internal lookup path, excluding airline dependency; track end-to-end separately. |
| Availability | Illustrative 99.9% monthly for cloud APIs; distinguish airport connectivity and DCS availability. |
| Consistency | No duplicate check-in side effects; reconcile unknown outcomes by operation ID. |

## Failure modes and resilience

| Failure | Response |
|---|---|
| DCS timeout after submission | Show pending status; query authoritative status before retrying. |
| Kiosk network loss | Block operations needing live verification; allow safe cached configuration only. |
| Printer failure | Offer retry or staff assistance without repeating check-in. |
| Certificate compromise | Revoke device identity and isolate affected kiosk. |

## Security and privacy

Per-device mTLS, scoped tokens, staff OIDC/RBAC, TLS to downstream services, no raw PNR or passport details in telemetry. Keep payment card data outside kiosk services where possible.

## Deployment and operations

Reference: regional Azure ingress/API gateway, private application workloads on AKS, managed secrets, independently scaled APIs and workers, separate configuration and telemetry paths. Local device middleware remains on kiosk; mock all device and airline systems in the public demo.

Use structured telemetry, correlation/trace IDs, dependency latency, error rates and relevant domain metrics. Alert against agreed SLOs and rehearse recovery. Never log sensitive payloads.

## Public implementation plan

Build a mock DCS, session/check-in API, idempotency store and simulated printer adapter. Add a timeout-after-commit test and a duplicate-request test.

See the [demo backlog](demo-backlog.md). It is a proposed clean-room demonstration, not a claim of a completed public implementation.

## Outcome and evidence

The professional contribution was architecture and integration design as described above. Quantified business impact and original client artifacts are not published here. Reference design trade-offs and validation scenarios are included to demonstrate architectural thinking.
