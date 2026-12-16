# Architecture decision records — Real-Time FX Rate Distribution Engine

[← Case study](README.md)

Status: Proposed public reference decisions; not a record of employer-approved ADRs.

## ADR-001

**Decision:** Partition by currency pair

**Context and chosen approach:** Preserve order within each pair when using a partitioned stream.

**Alternative / trade-off:** Global order reduces throughput and is usually unnecessary.

**Consequences and follow-up:** Handle hot pairs and document cross-pair consistency limitations.

## ADR-002

**Decision:** Versioned materialized cache

**Context and chosen approach:** Use conditional updates by sequence or agreed provider version; include timestamps and freshness.

**Alternative / trade-off:** Reading historical store for each rate is costly.

**Consequences and follow-up:** Cache is a projection, not sole source of truth; rebuild from replay/snapshot.

## ADR-003

**Decision:** Explicit stale-rate policy

**Context and chosen approach:** Mark rates stale beyond a configured age and reject quote generation where required.

**Alternative / trade-off:** Serving silently stale data may create pricing errors.

**Consequences and follow-up:** Freshness alerts, provider fallback rules and business-approved thresholds.
