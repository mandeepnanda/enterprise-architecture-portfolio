# Architecture decision records — Airline Self-Service Kiosk Platform

[← Case study](README.md)

Status: Proposed public reference decisions; not a record of employer-approved ADRs.

## ADR-001

**Decision:** Hybrid synchronous and asynchronous communication

**Context and chosen approach:** Use synchronous DCS calls when the passenger needs an immediate authoritative response; events for notifications and downstream side effects.

**Alternative / trade-off:** All synchronous calls couple availability; all asynchronous calls complicate interactive UX.

**Consequences and follow-up:** Use deadlines, circuit breakers, correlation IDs and idempotent consumers; reconcile uncertain DCS outcomes.

## ADR-002

**Decision:** Separate kiosk identity and passenger session

**Context and chosen approach:** Use per-device certificates at the gateway and short-lived scoped passenger tokens.

**Alternative / trade-off:** Shared credentials are easier to operate but expand compromise scope.

**Consequences and follow-up:** Requires certificate issuance, rotation, revocation and secure local storage.

## ADR-003

**Decision:** Isolate airline-specific integration

**Context and chosen approach:** Place protocol translation in adapters behind canonical contracts.

**Alternative / trade-off:** Direct service-to-DCS integration creates provider coupling.

**Consequences and follow-up:** Contract tests and provider-specific failure policies are required.
