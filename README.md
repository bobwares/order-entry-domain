# Order Entry Domain DSL

Domain Specification Language (DSL) definitions for the Order Entry System.

## Overview

This repository contains the declarative YAML specifications that describe the order entry system's domains, entities, pages, and workflows. These DSL files serve as the single source of truth for code generation and system documentation.

## Structure

```
order-entry-domain/
├── system.yaml              # System manifest and bounded context index
├── domains/                  # Bounded context definitions
│   ├── customer-profile.yaml
│   ├── products.yaml
│   ├── inventory.yaml
│   ├── orders.yaml
│   ├── shipping.yaml
│   └── payment.yaml
├── pages/                    # Web UI page definitions
│   ├── landing-page.yaml
│   ├── login.yaml
│   ├── registration.yaml
│   ├── customer-profile.yaml
│   ├── products.yaml
│   └── orders.yaml
├── lookups/                  # Shared enumerations and reference data
│   └── enums.yaml
└── mappers/                  # Field transformation definitions
```

## Bounded Contexts

| Context | Purpose |
|---------|---------|
| **customer-profile** | Customer identity, addresses, preferences, authentication |
| **products** | Sellable catalog, SKU attributes, pricing, restrictions |
| **inventory** | Availability, allocation, backorder policy |
| **orders** | Draft-to-submission workflow, validation orchestration |
| **shipping** | Address validation, delivery commitments, freight terms |
| **payment** | Payment terms, credit controls, billing context |

## DSL Schema

### System Manifest

The `system.yaml` file defines:
- Bounded context registry
- Web experience routes
- Non-functional requirements baseline

### Domain Files

Each domain file contains:
- **Aggregates**: Entities, value objects, and invariants
- **Domain Events**: Events raised by aggregate behaviors
- **Repositories**: Persistence interfaces
- **Domain Services**: Cross-aggregate business logic
- **Integrations**: External system connections

### Page Files

Each page file contains:
- **Layout**: Page structure and sections
- **Forms**: Field definitions with validation
- **Components**: UI component specifications
- **Interactions**: User action flows
- **API**: Backend endpoint bindings
- **State**: Client-side state management

## Usage

These DSL files are designed to be consumed by:

1. **Code Generators**: Generate NestJS modules, Prisma schemas, React components
2. **Documentation Tools**: Generate API docs, data dictionaries
3. **Validation Tools**: Verify consistency across domains
4. **IDE Extensions**: Provide autocomplete and validation

## Related Repositories

- `order-entry-system`: Implementation codebase
- `app-dsl`: DSL schema and tooling

## Schema Alignment

The Products domain aligns with `schema.org/Product` for interoperability:

| Domain Field | schema.org Mapping |
|--------------|-------------------|
| displayName | name |
| description | description |
| primaryImage | image |
| sku | sku |
| brand | brand |
| categoryPath | category |
| identifiers.mpn | mpn |
| identifiers.gtin | gtin |

## Version

- DSL Version: 0.1.0
- API Version: app-dsl/v1
- Status: Draft
