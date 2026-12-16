# Architecture approach

[← Portfolio](../README.md)

I use the following approach to connect business outcomes with engineering decisions. It is a portfolio framework, not an assertion that every historical project followed every step.

| Stage | Outputs |
|---|---|
| Discover | Business workflows, stakeholder concerns, constraints, current-state inventory |
| Define | Bounded contexts, service responsibilities, API/event contracts, NFRs |
| Evaluate | Options, trade-offs, ADRs, estimated cost drivers, risk register |
| Design | Context/component and sequence views, deployment model, security controls |
| Validate | Contract and failure tests, load model, threat review, operational readiness |
| Deliver | Incremental roadmap, CI/CD gates, observability, rollback and ownership |

## Architecture review questions

- What is the authoritative source of each business entity? Where are consistency boundaries?
- What happens when a provider is slow, a message is duplicated, or a request commits then times out?
- Which data needs isolation, encryption, retention controls or audit? Who can access it?
- Which SLOs and cost assumptions are measurable? What is excluded from them?
- How do we release, roll back, recover and observe the system?
- Which assumptions are validated and which remain open?
