# Healthcare Medical Record Retrieval & Coding

[← Portfolio](../../README.md) · [Architecture decisions](decisions.md) · [Demo backlog](demo-backlog.md)

> Professional experience summary based on my CV. The architecture below is a public, anonymized reference design, not an as-built employer architecture. Technologies and numerical targets in the reference design are proposed unless independently verified.

## Professional contribution

**Role:** Technical Architect · Healthcare

Designed architecture diagrams and end-to-end medical retrieval and coding process flows. Prepared Azure designs, assessed security/scalability/performance/maintainability, and contributed to database and API design reviews.

## Business problem

Coordinate record requests, large document ingestion, retrieval status, quality checks and medical coding across multiple customers while protecting sensitive data.

## Scope and boundaries

Tenant-aware work queues, document ingestion, chase status, coding worklists, role-based access, audit and operational reporting. All examples use synthetic records only.

## Reference architecture

```mermaid
flowchart LR
  U[Operations and coding users] --> G[Portal and API gateway]
  G --> I[Identity and tenant access]
  G --> R[Retrieval workflow API]
  G --> C[Coding workflow API]
  R --> T[(Tenant operational databases)]
  C --> T
  R --> B[Document ingestion API]
  B --> O[(Private object storage)]
  B --> Q[Work queue]
  Q --> W[Validation workers]
  W --> R
  R --> E[Status events]
  E --> M[(Reporting read model)]
  C --> E
```

**Candidate technology stack:** Azure Blob Storage, ASP.NET Core, Azure SQL, Service Bus, Entra ID, Key Vault, Application Insights (reference choices).

## Key interaction

```mermaid
sequenceDiagram
  actor U as Retrieval operator
  participant A as Retrieval API
  participant B as Object storage
  participant Q as Work queue
  participant W as Validation worker
  participant C as Coding API
  U->>A: Request authorized upload
  A-->>U: Short-lived upload authorization
  U->>B: Upload synthetic document
  U->>A: Finalize upload
  A->>Q: Publish validation job
  Q->>W: Validate file and metadata
  W->>A: Mark document ready
  A->>C: Create coding work item
  C-->>U: Updated workflow status
```

## Architecture decisions

- **Store documents as objects:** Keep large files in private object storage; relational database stores metadata, workflow and authorized object references. See [ADR-001](decisions.md#adr-001).
- **Tenant isolation:** Use per-tenant databases where isolation requirements justify operational overhead; central tenant routing and a minimal reporting projection. See [ADR-002](decisions.md#adr-002).
- **Asynchronous document processing:** Use queues for malware checks and extraction; show explicit workflow state. See [ADR-003](decisions.md#adr-003).

## Non-functional requirements

These are illustrative design/test objectives, not historical production measurements. Validate targets against stakeholder needs, load model, dependency SLAs and budget.

| Quality attribute | Proposed target / validation |
|---|---|
| Large-file handling | Illustrative test with 200 MB synthetic PDF; stream upload and avoid buffering entire document. |
| Recovery | Illustrative RPO ≤ 15 minutes and RTO ≤ 4 hours, subject to tenant requirements and tested restore. |
| Isolation | Cross-tenant unauthorized access must be denied in API, storage and database tests. |

## Failure modes and resilience

| Failure | Response |
|---|---|
| Cross-tenant leakage | Derive tenant from validated identity; test authorization on every resource. |
| Partial uploads | Use finalize/checksum verification and cleanup of abandoned uploads. |
| Malicious attachment | Quarantine until scanned; restrict worker access. |
| Duplicate processing | Unique document IDs, idempotent state transitions and retry-safe handlers. |

## Security and privacy

Private storage, encryption, least-privilege service identities, role/tenant access checks, access audit and log redaction. Map retention, residency and applicable healthcare obligations with legal/compliance; design does not claim certification.

## Deployment and operations

Reference: Azure application tier with private endpoints to SQL and Blob Storage, managed identity, queue-driven workers, isolated tenant backups and regional recovery exercises.

Use structured telemetry, correlation/trace IDs, dependency latency, error rates and relevant domain metrics. Alert against agreed SLOs and rehearse recovery. Never log sensitive payloads.

## Public implementation plan

Implement tenant-aware work-item API with mock object storage, document-state machine, synthetic upload metadata and cross-tenant authorization tests.

See the [demo backlog](demo-backlog.md). It is a proposed clean-room demonstration, not a claim of a completed public implementation.

## Outcome and evidence

The professional contribution was architecture and integration design as described above. Quantified business impact and original client artifacts are not published here. Reference design trade-offs and validation scenarios are included to demonstrate architectural thinking.
