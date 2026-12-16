# Architecture decision records — AI-Assisted Legacy .NET API Modernization

[← Case study](README.md)

Status: Proposed public reference decisions; not a record of employer-approved ADRs.

## ADR-001

**Decision:** Specifications are authoritative

**Context and chosen approach:** Version functional rules, acceptance criteria and architecture constraints before implementation.

**Alternative / trade-off:** Prompt-only coding is faster initially but makes changes difficult to audit.

**Consequences and follow-up:** Require a traceable mapping between rules, tests and reviewed changes.

## ADR-002

**Decision:** Incremental replacement

**Context and chosen approach:** Migrate bounded slices behind a routing or compatibility layer; retain rollback path.

**Alternative / trade-off:** Big-bang rewrites increase uncertainty and cutover risk.

**Consequences and follow-up:** Temporary duplication and compatibility maintenance are expected.

## ADR-003

**Decision:** Human-gated AI coding

**Context and chosen approach:** Treat generated code as untrusted until review and tests pass.

**Alternative / trade-off:** Unreviewed automation can introduce subtle business-rule or security regressions.

**Consequences and follow-up:** Use least-privilege agents, sanitized inputs, deterministic gates and review.
