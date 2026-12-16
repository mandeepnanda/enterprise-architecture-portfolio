# Architecture decision records — Healthcare Medical Record Retrieval & Coding

[← Case study](README.md)

Status: Proposed public reference decisions; not a record of employer-approved ADRs.

## ADR-001

**Decision:** Store documents as objects

**Context and chosen approach:** Keep large files in private object storage; relational database stores metadata, workflow and authorized object references.

**Alternative / trade-off:** Storing PDFs in SQL simplifies some transactions but increases database size and backup overhead.

**Consequences and follow-up:** Reconcile orphaned objects; use checksum, scan status, retention and lifecycle policies.

## ADR-002

**Decision:** Tenant isolation

**Context and chosen approach:** Use per-tenant databases where isolation requirements justify operational overhead; central tenant routing and a minimal reporting projection.

**Alternative / trade-off:** Shared schema can be cheaper but has higher isolation risk.

**Consequences and follow-up:** Automate provisioning, backups, schema migrations and authorization checks.

## ADR-003

**Decision:** Asynchronous document processing

**Context and chosen approach:** Use queues for malware checks and extraction; show explicit workflow state.

**Alternative / trade-off:** Synchronous uploads and processing amplify request latency and failure coupling.

**Consequences and follow-up:** Use idempotent workers, retries, dead-letter triage and queue-age alerts.
