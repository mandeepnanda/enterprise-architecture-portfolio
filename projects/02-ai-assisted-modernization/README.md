# AI-Assisted Legacy .NET API Modernization

[← Portfolio](../../README.md) · [Architecture decisions](decisions.md) · [Demo backlog](demo-backlog.md)

> Professional experience summary based on my CV. The architecture below is a public, anonymized reference design, not an as-built employer architecture. Technologies and numerical targets in the reference design are proposed unless independently verified.

## Professional contribution

**Role:** Senior Technical Architect · Banking / financial services

Led AI-assisted legacy .NET API modernization using GitHub Spec Kit and Spec-Driven Development. Drove reverse engineering and business-rule extraction into structured specifications and implementation plans, with human checkpoints during incremental migration.

## Business problem

Modernize legacy .NET APIs without losing established business rules, integrations or compatibility. Reduce ambiguity in agent-generated implementation and enable controlled migration.

## Scope and boundaries

Legacy behavior discovery, dependency mapping, rule traceability, specification, planning, implementation, validation and staged cutover. Public example uses a synthetic loan eligibility rule, not client rules.

## Reference architecture

```mermaid
flowchart LR
  L[Legacy API] --> B[Behavior and dependency inventory]
  B --> S[Versioned specifications]
  S --> H{Human approval}
  H --> P[Plan and task breakdown]
  P --> A[AI coding agent]
  A --> N[Modern API]
  L --> T[Characterization tests]
  N --> V[Parity and contract tests]
  T --> V
  V --> Q{Release gate}
  Q --> R[Canary rollout]
  R --> M[Monitoring and rollback]
```

**Candidate technology stack:** Legacy .NET Framework / WCF, ASP.NET Core, GitHub Spec Kit, GitHub Copilot / Claude Code, contract tests, CI/CD (reference workflow).

## Key interaction

```mermaid
sequenceDiagram
  participant E as Engineer
  participant L as Legacy API
  participant A as Coding agent
  participant G as CI gate
  participant N as Modern API
  E->>L: Capture representative behavior
  E->>A: Approved specification and tasks
  A-->>E: Proposed code and tests
  E->>G: Review and submit changes
  G->>L: Run legacy fixtures
  G->>N: Run equivalent fixtures
  G-->>E: Compare behavior and contracts
  E->>N: Approve staged rollout
```

## Architecture decisions

- **Specifications are authoritative:** Version functional rules, acceptance criteria and architecture constraints before implementation. See [ADR-001](decisions.md#adr-001).
- **Incremental replacement:** Migrate bounded slices behind a routing or compatibility layer; retain rollback path. See [ADR-002](decisions.md#adr-002).
- **Human-gated AI coding:** Treat generated code as untrusted until review and tests pass. See [ADR-003](decisions.md#adr-003).

## Non-functional requirements

These are illustrative design/test objectives, not historical production measurements. Validate targets against stakeholder needs, load model, dependency SLAs and budget.

| Quality attribute | Proposed target / validation |
|---|---|
| Behavior parity | All approved golden fixtures pass or have signed-off intentional differences. |
| Compatibility | No unapproved breaking contract changes in migrated endpoints. |
| Rollback | Illustrative rollback decision and traffic switch within 15 minutes; validate per dependency. |

## Failure modes and resilience

| Failure | Response |
|---|---|
| Missing business rule | Capture edge cases with SMEs; trace rule IDs to tests. |
| Agent hallucination | Require source evidence, review and deterministic checks. |
| Dual-write divergence | Prefer one authoritative writer; reconcile during migration. |
| Sensitive code exposure | Use synthetic fixtures and approved enterprise tooling; no client data in public repo. |

## Security and privacy

Protect secrets and proprietary code, constrain agent permissions, scan dependencies and generated code, avoid placing sensitive records in prompts, require human approval for changes.

## Deployment and operations

Reference: legacy and modern API coexist behind a compatibility facade. Run read-only shadow comparisons where safe; avoid duplicated state-changing requests. Canary by client cohort with rollback and versioned contracts.

Use structured telemetry, correlation/trace IDs, dependency latency, error rates and relevant domain metrics. Alert against agreed SLOs and rehearse recovery. Never log sensitive payloads.

## Public implementation plan

Use a synthetic legacy eligibility rule, write a specification with acceptance criteria, build a minimal modern endpoint, add characterization tests and show a reviewed migration plan.

See the [demo backlog](demo-backlog.md). It is a proposed clean-room demonstration, not a claim of a completed public implementation.

## Outcome and evidence

The professional contribution was architecture and integration design as described above. Quantified business impact and original client artifacts are not published here. Reference design trade-offs and validation scenarios are included to demonstrate architectural thinking.
