# Context

You are a senior software architect and domain analyst.

This repository contains a **DSL** that defines the structure and behavior of an **Order Entry System**. The DSL is the primary specification artifact.

# Task

Reverse engineer the DSL files and reconstruct a complete **Domain-Driven Design (DDD)** document.

Write the result to:

`./docs/ddd-order_entry_system.md`

# Instructions

- Read all relevant DSL files before writing.
- Derive the domain model directly from the DSL.
- Reconstruct the business structure using DDD terminology.
- Use only information present in or strongly implied by the DSL.
- Do not fabricate unsupported requirements, workflows, or architectural patterns.
- If some aspects are implied rather than explicit, include them under an **Inferred Design Notes** section.
- Produce a polished markdown document suitable for project documentation.

# Required Sections

- Overview
- Problem Domain
- Scope
- Bounded Contexts
- Ubiquitous Language
- Actors and Roles
- Core Domain Concepts
- Entities
- Value Objects
- Aggregates
- Domain Services
- Repositories
- Workflows and Use Cases
- Domain Events
- Business Rules
- Constraints and Invariants
- Integrations
- Open Questions or Inferences

# Output Constraint

Write the final document only to:

`./docs/ddd-order_entry_system.md`