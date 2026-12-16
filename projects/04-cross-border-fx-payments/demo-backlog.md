# Clean-room demonstration backlog

[← Case study](README.md)

**Status:** Proposed; no implementation is included in this repository.

## Vertical slice

Build synthetic quote and payment state-machine APIs, a mock provider that can commit then time out, and a test proving stable-reference recovery and idempotency.

## Acceptance scenarios

- [ ] Simulate **Expired quote**; verify: Reject expired quote or request a fresh price.
- [ ] Simulate **Provider timeout after execution**; verify: Do not blindly retry; query by stable reference and reconcile.
- [ ] Simulate **Duplicate webhook**; verify: Verify authenticity and deduplicate by provider event ID.
- [ ] Simulate **Reconciliation mismatch**; verify: Create an exception workflow; require controlled resolution.

## Delivery checklist

- [ ] Create a standalone ASP.NET Core solution with synthetic fixtures and documented run instructions.
- [ ] Define API/event schemas and boundary contracts; use local mock external dependencies.
- [ ] Add unit, integration and failure-injection tests; record reproducible test commands.
- [ ] Add CI checks for build, tests and secret scanning; keep configuration outside source.
- [ ] Measure latency/throughput using a documented synthetic workload and report limitations.
- [ ] Publish a demo walkthrough and revise ADRs based on implementation evidence.
