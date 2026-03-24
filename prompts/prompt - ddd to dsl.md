# Context

The repository contains a DSL for an **Order Entry System** and a reverse-engineered DDD document already generated from that DSL.

The current DDD draft identifies **six bounded contexts** and shows that the domain is centered around **Orders** as the orchestration context, with supporting contexts for **Customer Profile**, **Products**, **Inventory**, **Shipping**, and **Payment**. It also already defines domain concepts such as entities, value objects, aggregates, domain services, repositories, workflows, domain events, business rules, constraints, integrations, and open questions. Use that document as the semantic baseline for reorganizing and strengthening the DSL. 

# Task

Refactor and normalize the DSL so that it is explicitly organized by **bounded context**.

Then extend the DSL to add **missing domain items** that are clearly required by the current DDD but are absent, incomplete, inconsistent, or only implied in the DSL.

Also generate a **mapping document** that shows how the DSL maps to the DDD document.

# Primary Goals

1. Reorganize the DSL around bounded contexts.
2. Fill in missing DSL artifacts needed to represent the current domain model completely.
3. Preserve existing intent and business meaning.
4. Avoid inventing speculative features that are not supported by the current domain understanding.
5. Produce a traceable mapping between DSL artifacts and DDD sections.

# Source of Truth and Interpretation Rules

1. Treat the existing DSL as the implementation source of truth.
2. Treat the generated DDD document as the semantic reconstruction of that source.
3. Where the DDD contains items that are clearly implied by the DSL structure but not represented cleanly in the DSL, add them.
4. Where the DDD appears to overreach beyond the DSL, do not blindly encode speculative behavior. Mark such cases explicitly.
5. Prefer conservative completion over creative expansion.

# Bounded Contexts to Enforce

Organize the DSL into these bounded contexts:

- Orders
- Customer Profile
- Products
- Inventory
- Shipping
- Payment

# Required DSL Coverage Per Context

For each bounded context, ensure the DSL can represent all applicable domain elements:

- context metadata
- purpose / responsibility
- dependencies on other contexts
- ubiquitous language terms
- actors / roles
- aggregates
- entities
- value objects
- domain services
- repositories
- commands
- workflows / use cases
- domain events
- business rules
- invariants / constraints
- external integrations
- enumerations / statuses

If any of these are missing for a context, add them where they are clearly supported by the current domain model.

# Required Analysis Before Editing

Before making changes:

1. Read the existing DSL files.
2. Read the current generated DDD document.
3. Identify the current DSL organization pattern.
4. Identify mismatches between DSL structure and bounded contexts.
5. Identify missing DSL artifacts that are required to support the current DDD.
6. Create a short gap analysis summary.

# Required Deliverables

## 1. Reorganized DSL

Refactor the DSL into a bounded-context-oriented structure.

Use a structure like this unless the repo already has a stronger convention:

`./dsl/orders/`
`./dsl/customer-profile/`
`./dsl/products/`
`./dsl/inventory/`
`./dsl/shipping/`
`./dsl/payment/`

Within each bounded context, organize artifacts consistently. For example:

- `context.yaml`
- `terms.yaml`
- `actors.yaml`
- `aggregates.yaml`
- `entities.yaml`
- `value-objects.yaml`
- `services.yaml`
- `repositories.yaml`
- `commands.yaml`
- `workflows.yaml`
- `events.yaml`
- `rules.yaml`
- `invariants.yaml`
- `integrations.yaml`
- `enums.yaml`

Do not force this exact file split if the repo already uses a better DSL convention. Prefer adapting the existing style while making bounded contexts explicit.

## 2. Gap Analysis Document

Create:

`./docs/dsl-gap-analysis-order_entry_system.md`

This document must include:

- current DSL organization summary
- bounded context mismatches
- missing DSL artifacts
- inconsistencies and duplication
- assumptions made during repair
- unresolved ambiguities

## 3. DSL-to-DDD Mapping Document

Create:

`./docs/dsl-to-ddd-mapping-order_entry_system.md`

This document must show how the DSL maps to the DDD document.

For each bounded context, include:

- DSL file
- DSL artifact type
- DSL artifact name
- corresponding DDD section
- corresponding DDD concept
- status:
    - direct match
    - inferred match
    - missing in DSL and added
    - present in DSL but not represented in DDD
- notes

Also include a summary matrix showing coverage for:

- entities
- value objects
- aggregates
- services
- repositories
- workflows
- events
- rules
- invariants
- integrations
- enumerations

## 4. Updated DDD Document

Update the DDD document so it reflects the reorganized DSL and any justified DSL additions.

Write to:

`./docs/ddd-order_entry_system.md`

The updated DDD should remain consistent with the domain already identified, but should remove ambiguity where the DSL has now become clearer.

# Required Editing Rules

## Reorganization Rules

- Make bounded contexts explicit in the DSL.
- Keep cross-context references explicit and directional.
- Avoid duplicating concepts across contexts unless they are intentionally referenced, projected, or shared.
- Keep the **Orders** context as the orchestration/core context unless the DSL clearly proves otherwise.

## Completion Rules

When adding missing items, prefer these categories first because they are already represented in the current DDD draft:

- aggregates
- entities
- value objects
- services
- repositories
- workflows
- events
- rules
- invariants
- statuses / enums
- integration contracts

## Consistency Rules

Ensure naming is consistent across all DSL artifacts for:

- Order vs Orders
- Customer vs Customer Profile
- Product vs Products
- Payment Control vs Payment
- status names
- event names
- command names
- identifier fields
- aggregate root names

## Traceability Rules

Every added or changed DSL artifact must be traceable in the mapping document with one of these statuses:

- existing
- normalized
- added
- inferred
- unresolved

# Quality Constraints

- Do not invent bounded contexts beyond the six already established unless the current DSL clearly requires it.
- Do not invent new business capabilities without evidence.
- Do not silently rename major domain concepts without documenting the reason.
- Do not remove existing DSL content unless it is duplicate, contradictory, or clearly misplaced.
- Preserve backward meaning even if file layout changes.
- Prefer explicitness over compactness.

# Execution Sequence

1. Inspect the current DSL files and current DDD document.
2. Produce a gap analysis.
3. Reorganize the DSL by bounded context.
4. Add missing DSL items required by the current domain model.
5. Update the DDD document to align with the repaired DSL.
6. Generate the DSL-to-DDD mapping document.
7. Summarize all changes in the final response.

# Final Response Requirements

In the final response:

1. List every file created, moved, or updated.
2. Summarize the bounded context organization.
3. Summarize the missing DSL items that were added.
4. Summarize any unresolved ambiguities.
5. Explain the highest-risk assumptions.

# Output Paths

Write outputs to:

- `./docs/ddd-order_entry_system.md`
- `./docs/dsl-gap-analysis-order_entry_system.md`
- `./docs/dsl-to-ddd-mapping-order_entry_system.md`

Update the DSL files in place under the repository DSL directory.