# ADR — Turn T002: DSL Extension Strategy

**Date:** 2026-03-24
**Status:** Accepted

---

## Context

The DDD document generated in T001 identified several domain constructs that were not explicitly represented in the DSL specification. A gap analysis revealed missing:
- Ubiquitous language terms
- Context-level actors
- Explicit workflows
- State machine definitions
- Classification metadata

## Decision

Extend the DSL schema to support these constructs directly within each bounded context YAML file:

1. **Terms section**: Add `terms` array to each domain file capturing ubiquitous language definitions with name, definition, and aliases
2. **Actors section**: Add `actors` array to each domain file capturing context-level roles and their capabilities
3. **Workflows section**: Add `workflows` array for explicit use case definitions with steps, triggers, and outcomes
4. **State machines section**: Add `stateMachines` array for entity status transitions with states, transitions, and events
5. **Classification metadata**: Add `classification` field to metadata (core-domain vs supporting-domain)

## Rationale

- **Co-location**: Keeping domain constructs in their bounded context files maintains cohesion
- **Explicit over implicit**: Converting inferred relationships to explicit DSL constructs improves traceability
- **Generator-ready**: Explicit state machines and workflows can drive code generation
- **Documentation alignment**: Terms section ensures DSL and DDD ubiquitous language stay synchronized

## Consequences

### Positive
- Full traceability from DSL to DDD document
- Richer DSL supports more sophisticated code generation
- Terms section prevents terminology drift

### Negative
- Domain files are larger and more complex
- Need to maintain additional sections in sync with DDD

## Alternatives Considered

1. **Separate files per construct type** (e.g., `workflows/orders.yaml`): Rejected due to fragmentation
2. **Centralized terms glossary**: Rejected to keep terms co-located with their contexts
3. **Derive constructs from behaviors only**: Rejected as insufficient for complex workflows
