# Clean-room demonstration backlog

[← Case study](README.md)

**Status:** Proposed; no implementation is included in this repository.

## Vertical slice

Implement synthetic rate publisher and versioned projection, replay events and demonstrate stale-rate rejection and out-of-order handling.

## Acceptance scenarios

- [ ] Simulate **Provider disconnect**; verify: Mark affected rates stale; fail over only according to pricing policy.
- [ ] Simulate **Out-of-order rate**; verify: Compare source version and sequence before update.
- [ ] Simulate **Slow consumer**; verify: Use independent consumer groups, backpressure and replay.
- [ ] Simulate **Cache loss**; verify: Rebuild from retained events or latest snapshot before serving.

## Delivery checklist

- [ ] Create a standalone ASP.NET Core solution with synthetic fixtures and documented run instructions.
- [ ] Define API/event schemas and boundary contracts; use local mock external dependencies.
- [ ] Add unit, integration and failure-injection tests; record reproducible test commands.
- [ ] Add CI checks for build, tests and secret scanning; keep configuration outside source.
- [ ] Measure latency/throughput using a documented synthetic workload and report limitations.
- [ ] Publish a demo walkthrough and revise ADRs based on implementation evidence.
