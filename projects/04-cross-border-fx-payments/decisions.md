# Architecture decision records — Cross-Border Multi-Currency FX Payments

[← Case study](README.md)

Status: Proposed public reference decisions; not a record of employer-approved ADRs.

## ADR-001

**Decision:** Durable idempotency

**Context and chosen approach:** Bind request key to canonical request hash and persist before submission.

**Alternative / trade-off:** Client-only deduplication cannot protect cross-channel retries.

**Consequences and follow-up:** Conflict on key reuse with different payload; provider idempotency and reconciliation are necessary.

## ADR-002

**Decision:** Explicit payment state machine

**Context and chosen approach:** Separate pending, submitted, confirmed, rejected and reconciliation-required states.

**Alternative / trade-off:** Simple success/failure hides uncertain external outcomes.

**Consequences and follow-up:** Define legal transitions, provider semantics and audit events.

## ADR-003

**Decision:** Transactional outbox

**Context and chosen approach:** Commit state changes and outgoing event records atomically in local SQL.

**Alternative / trade-off:** Direct database-plus-broker writes risk inconsistent outcomes.

**Consequences and follow-up:** Relay is at-least-once; consumers deduplicate and monitor backlog.
