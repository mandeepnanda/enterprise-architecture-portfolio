# Clean-room demonstration backlog

[← Case study](README.md)

**Status:** Proposed; no implementation is included in this repository.

## Vertical slice

Build a mock DCS, session/check-in API, idempotency store and simulated printer adapter. Add a timeout-after-commit test and a duplicate-request test.

## Acceptance scenarios

- [ ] Simulate **DCS timeout after submission**; verify: Show pending status; query authoritative status before retrying.
- [ ] Simulate **Kiosk network loss**; verify: Block operations needing live verification; allow safe cached configuration only.
- [ ] Simulate **Printer failure**; verify: Offer retry or staff assistance without repeating check-in.
- [ ] Simulate **Certificate compromise**; verify: Revoke device identity and isolate affected kiosk.

## Delivery checklist

- [ ] Create a standalone ASP.NET Core solution with synthetic fixtures and documented run instructions.
- [ ] Define API/event schemas and boundary contracts; use local mock external dependencies.
- [ ] Add unit, integration and failure-injection tests; record reproducible test commands.
- [ ] Add CI checks for build, tests and secret scanning; keep configuration outside source.
- [ ] Measure latency/throughput using a documented synthetic workload and report limitations.
- [ ] Publish a demo walkthrough and revise ADRs based on implementation evidence.
