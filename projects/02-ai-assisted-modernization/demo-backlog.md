# Clean-room demonstration backlog

[← Case study](README.md)

**Status:** Proposed; no implementation is included in this repository.

## Vertical slice

Use a synthetic legacy eligibility rule, write a specification with acceptance criteria, build a minimal modern endpoint, add characterization tests and show a reviewed migration plan.

## Acceptance scenarios

- [ ] Simulate **Missing business rule**; verify: Capture edge cases with SMEs; trace rule IDs to tests.
- [ ] Simulate **Agent hallucination**; verify: Require source evidence, review and deterministic checks.
- [ ] Simulate **Dual-write divergence**; verify: Prefer one authoritative writer; reconcile during migration.
- [ ] Simulate **Sensitive code exposure**; verify: Use synthetic fixtures and approved enterprise tooling; no client data in public repo.

## Delivery checklist

- [ ] Create a standalone ASP.NET Core solution with synthetic fixtures and documented run instructions.
- [ ] Define API/event schemas and boundary contracts; use local mock external dependencies.
- [ ] Add unit, integration and failure-injection tests; record reproducible test commands.
- [ ] Add CI checks for build, tests and secret scanning; keep configuration outside source.
- [ ] Measure latency/throughput using a documented synthetic workload and report limitations.
- [ ] Publish a demo walkthrough and revise ADRs based on implementation evidence.
