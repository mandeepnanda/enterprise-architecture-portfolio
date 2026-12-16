# Clean-room demonstration backlog

[← Case study](README.md)

**Status:** Proposed; no implementation is included in this repository.

## Vertical slice

Implement tenant-aware work-item API with mock object storage, document-state machine, synthetic upload metadata and cross-tenant authorization tests.

## Acceptance scenarios

- [ ] Simulate **Cross-tenant leakage**; verify: Derive tenant from validated identity; test authorization on every resource.
- [ ] Simulate **Partial uploads**; verify: Use finalize/checksum verification and cleanup of abandoned uploads.
- [ ] Simulate **Malicious attachment**; verify: Quarantine until scanned; restrict worker access.
- [ ] Simulate **Duplicate processing**; verify: Unique document IDs, idempotent state transitions and retry-safe handlers.

## Delivery checklist

- [ ] Create a standalone ASP.NET Core solution with synthetic fixtures and documented run instructions.
- [ ] Define API/event schemas and boundary contracts; use local mock external dependencies.
- [ ] Add unit, integration and failure-injection tests; record reproducible test commands.
- [ ] Add CI checks for build, tests and secret scanning; keep configuration outside source.
- [ ] Measure latency/throughput using a documented synthetic workload and report limitations.
- [ ] Publish a demo walkthrough and revise ADRs based on implementation evidence.
