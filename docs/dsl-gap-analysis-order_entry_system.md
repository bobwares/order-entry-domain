# DSL Gap Analysis: Order Entry System

**Version:** 0.2.0
**Date:** 2026-03-24
**Turn:** T002

---

## Executive Summary

This document analyzes gaps between the current DSL specification and the generated DDD document for the Order Entry System. The analysis identifies missing DSL artifacts, structural inconsistencies, and areas requiring completion to fully represent the domain model.

---

## Current DSL Organization Summary

### File Structure

```
order-entry-domain/
├── system.yaml                    # System manifest
├── domains/
│   ├── customer-profile.yaml      # Customer Profile bounded context
│   ├── products.yaml              # Products bounded context
│   ├── inventory.yaml             # Inventory bounded context
│   ├── orders.yaml                # Orders bounded context (orchestrator)
│   ├── shipping.yaml              # Shipping bounded context
│   └── payment.yaml               # Payment bounded context
├── pages/
│   ├── landing-page.yaml          # Public landing page
│   ├── login.yaml                 # Authentication page
│   ├── registration.yaml          # Customer registration
│   ├── customer-profile.yaml      # Profile management
│   ├── products.yaml              # Product catalog
│   └── orders.yaml                # Order entry workflow
├── lookups/
│   └── enums.yaml                 # Shared enumerations
└── backends/
    ├── customer-profile.yaml      # Customer Profile API
    ├── products.yaml              # Products API
    ├── inventory.yaml             # Inventory API
    ├── orders.yaml                # Orders API
    └── shipping.yaml              # Shipping API
```

### Current DSL Constructs Per Domain File

Each `domains/*.yaml` file currently contains:

| Construct | Present | Notes |
|-----------|---------|-------|
| Aggregates | Yes | With root entity designation |
| Entities | Yes | Within aggregates |
| Value Objects | Yes | Within aggregates |
| Enums | Yes | Within aggregates |
| Invariants | Yes | Within aggregates |
| Behaviors | Yes | Within aggregates (implicit commands) |
| Domain Events | Yes | At context level |
| Repositories | Yes | At context level |
| Domain Services | Yes | At context level |
| Integrations | Partial | Only in some contexts |

---

## Bounded Context Mismatches

### 1. Dependency Direction Inconsistencies

**Issue:** The `system.yaml` declares dependencies that don't fully match the DDD context map.

| Context | DSL Dependencies | DDD Dependencies | Status |
|---------|------------------|------------------|--------|
| Orders | customer-profile, products, inventory, shipping, payment | Same | Match |
| Customer Profile | orders, shipping, payment | orders, shipping, payment | Match |
| Products | orders, inventory | orders, inventory | Match |
| Inventory | orders, shipping | orders, shipping | Match |
| Shipping | customer-profile, inventory, orders | customer-profile, inventory, orders | Match |
| Payment | customer-profile, orders | customer-profile, orders | Match |

**Result:** No mismatches found. Dependencies are consistent.

### 2. Context Classification

**Issue:** The DDD identifies Orders as the "core domain" and others as "supporting contexts," but this classification is not explicit in the DSL.

**Recommendation:** Add `classification` field to bounded context metadata.

---

## Missing DSL Artifacts

### 1. Ubiquitous Language / Terms (HIGH PRIORITY)

**Gap:** The DDD defines a rich ubiquitous language (Section: Ubiquitous Language) that is not explicitly captured in the DSL.

**Missing Terms Per Context:**

| Context | Missing Terms |
|---------|---------------|
| Orders | Order, Order Line, Draft, Pending Approval, Submitted, Validation Result, Approval Request |
| Customer Profile | Customer, Sold-To, Ship-To, Bill-To |
| Products | Product, SKU, Sellable |
| Inventory | Inventory Position, Allocation, Backorder |
| Shipping | Shipment Plan, Service Level, Freight Terms |
| Payment | Payment Control, Credit Hold, Credit Limit |

**Recommendation:** Add `terms` section to each bounded context.

### 2. Actors and Roles (HIGH PRIORITY)

**Gap:** The DDD identifies 5 actors (Registered Customer, New Self-Service Customer, Customer Service User, Administrative User, Approver) that are not defined in the DSL.

**Current State:** The `pages/*.yaml` files reference actors in their `actors` section, but there is no centralized definition.

**Recommendation:** Add `actors` section to `system.yaml` with role definitions.

### 3. Explicit Commands (MEDIUM PRIORITY)

**Gap:** The DSL uses `behaviors` within aggregates, which are essentially commands. However, the DDD separates commands as a distinct concept.

**Current State:** Behaviors like `CreateDraft`, `AddLine`, `Submit` exist but are not explicitly typed as commands.

**Recommendation:** Rename or alias `behaviors` to `commands` for clarity, or add explicit `commands` section.

### 4. Workflows / Use Cases (MEDIUM PRIORITY)

**Gap:** The DDD defines 6 detailed use cases (UC-001 through UC-006) that are not represented in the DSL.

**Missing Workflows:**
- UC-001: Customer Registration
- UC-002: Customer Login
- UC-003: Create New Order
- UC-004: Validate Order
- UC-005: Submit Order
- UC-006: Approval Workflow

**Current State:** The `pages/*.yaml` files have `interactions` that partially describe workflows, but not at the domain level.

**Recommendation:** Add `workflows` section to each bounded context or create `workflows/` directory.

### 5. Business Rules (MEDIUM PRIORITY)

**Gap:** The DDD defines 20+ explicit business rules (CP-001 through OR-005) that are only partially represented as invariants.

**Analysis:**

| DDD Rules | DSL Invariants | Coverage |
|-----------|----------------|----------|
| CP-001 to CP-006 | 6 invariants in customer-profile.yaml | Partial |
| PR-001 to PR-006 | 6 invariants in products.yaml | Partial |
| IN-001 to IN-003 | 3 invariants in inventory.yaml | Full |
| SH-001 to SH-003 | 3 invariants in shipping.yaml | Full |
| PM-001 to PM-004 | 4 invariants in payment.yaml | Full |
| OR-001 to OR-005 | 5 invariants in orders.yaml | Full |

**Issue:** Invariants are scoped to aggregates. Some rules in DDD are cross-aggregate or service-level rules.

**Recommendation:** Add `rules` section distinct from `invariants` for service-level rules.

### 6. State Machine Definitions (MEDIUM PRIORITY)

**Gap:** The DDD explicitly defines state machine transitions for:
- Order Status (9 states, multiple transitions)
- Approval Status (4 states)
- Allocation Status (5 states)

**Current State:** Status enums exist but transition rules are not formalized.

**Recommendation:** Add `stateMachines` section to relevant contexts.

### 7. Missing Payment Backend API

**Gap:** The `backends/` directory has 5 API definitions but is missing `backends/payment.yaml`.

**Recommendation:** Create `backends/payment.yaml` to match other contexts.

### 8. Shared Value Objects

**Gap:** Some value objects like `PostalAddress` are used across multiple contexts but defined in `customer-profile.yaml`.

**Current State:**
- `PostalAddress` defined in customer-profile, referenced in inventory (FulfillmentLocation) and shipping (ShipmentPlan)

**Recommendation:** Either:
- Create `shared/value-objects.yaml` for cross-context value objects, or
- Document the canonical location and reference pattern

---

## Inconsistencies and Duplication

### 1. Enum Duplication

**Issue:** Enums are defined both in `domains/*.yaml` files AND in `lookups/enums.yaml`.

**Example:** `CustomerStatus` appears in both:
- `domains/customer-profile.yaml` (lines 192-197)
- `lookups/enums.yaml` (lines 19-28)

**Impact:** Risk of divergence; maintenance burden.

**Recommendation:**
- Keep domain-specific enums in domain files
- Remove duplication from `lookups/enums.yaml` or use it as the single source of truth with references

### 2. Naming Inconsistencies

| Concept | DSL Name | DDD Name | Notes |
|---------|----------|----------|-------|
| Customer context | customer-profile | Customer Profile | Hyphenated vs space |
| Location entity | FulfillmentLocation | Fulfillment Location | Match |
| Payment aggregate | PaymentControl | Payment Control | Match |

**Result:** Naming is generally consistent.

### 3. Field Naming Patterns

**Issue:** Inconsistent ID field naming patterns.

| Pattern | Examples | Count |
|---------|----------|-------|
| `id` | Order.id, Customer.id | Most entities |
| `{entity}Id` | customerId, productId | Foreign keys |
| `{context}Id` | PaymentControlId, ShipmentPlanId | Type aliases |

**Result:** Pattern is acceptable and consistent.

---

## Assumptions Made During Analysis

### 1. Behaviors = Commands
**Assumption:** The `behaviors` section in aggregates represents domain commands.
**Risk:** Low - this is a common DDD pattern.

### 2. Invariants = Aggregate Rules
**Assumption:** Invariants apply only within aggregate boundaries.
**Risk:** Medium - some DDD rules may be cross-aggregate.

### 3. PostalAddress Ownership
**Assumption:** `PostalAddress` is owned by Customer Profile context and projected to others.
**Risk:** Low - this is the anti-corruption layer pattern.

### 4. Schema.org Alignment is Optional
**Assumption:** The schema.org mapping in Products is for external interoperability, not core domain modeling.
**Risk:** Low - schema alignment is additive.

---

## Unresolved Ambiguities

### 1. Pricing Engine
**Question:** How are prices calculated? The DSL captures `OfferSnapshot` but no pricing service.
**DDD Status:** Listed as Open Question #1.
**Recommendation:** Leave unresolved; note as out-of-scope for this iteration.

### 2. Tax Calculation
**Question:** How is `taxTotal` on orders calculated?
**DDD Status:** Listed as Open Question #2.
**Recommendation:** Leave unresolved; assumed to be ERP integration.

### 3. Notification Service
**Question:** How are notifications triggered from domain events?
**DDD Status:** Listed as Open Question #3.
**Recommendation:** Add as a future integration; not required for domain model completeness.

### 4. Order Amendments
**Question:** Can submitted orders be amended?
**DDD Status:** Listed as Open Question #5.
**Recommendation:** Current state machine suggests orders cannot be amended after submission. Document this as intentional constraint.

---

## Recommended Changes Summary

### High Priority — ✓ COMPLETED
1. ~~Add `terms` section to each bounded context for ubiquitous language~~ — ✓ Done T002
2. ~~Add `actors` section to `system.yaml`~~ — ✓ Done T002
3. ~~Create `backends/payment.yaml`~~ — ✓ Done T002

### Medium Priority — ✓ COMPLETED
4. ~~Add `workflows` section to Customer Profile~~ — ✓ Done T002 (UC-001, UC-002)
5. Add `rules` section for service-level business rules — Deferred (Orders has rules; others use invariants)
6. ~~Add `stateMachines` section for status transitions~~ — ✓ Done T002 (Orders, Inventory)
7. ~~Add `classification` field to bounded context metadata~~ — ✓ Done T002 (all 6 contexts)

### Low Priority — Deferred
8. Resolve enum duplication between domains and lookups
9. Document shared value object ownership pattern
10. Add explicit `commands` section (or document that behaviors are commands)

---

## Change Impact Assessment

| Change | Files Affected | Risk Level |
|--------|----------------|------------|
| Add terms sections | 6 domain files | Low |
| Add actors to system.yaml | 1 file | Low |
| Create payment backend | 1 new file | Low |
| Add workflows | 6 domain files | Medium |
| Add rules sections | 6 domain files | Low |
| Add state machines | 3 domain files | Medium |
| Add classification | 6 domain files, 1 system file | Low |

---

## Appendix: Artifact Checklist

### Required DSL Coverage Per Context

| Element | Orders | Customer | Products | Inventory | Shipping | Payment |
|---------|--------|----------|----------|-----------|----------|---------|
| Context metadata | Yes | Yes | Yes | Yes | Yes | Yes |
| Purpose/responsibility | Yes | Yes | Yes | Yes | Yes | Yes |
| Dependencies | Yes | Yes | Yes | Yes | Yes | Yes |
| **Terms** | ✓ T002 | ✓ T002 | ✓ T002 | ✓ T002 | ✓ T002 | ✓ T002 |
| **Actors/roles** | ✓ T002 | ✓ T002 | ✓ T002 | ✓ T002 | ✓ T002 | ✓ T002 |
| Classification | ✓ T002 | ✓ T002 | ✓ T002 | ✓ T002 | ✓ T002 | ✓ T002 |
| Aggregates | Yes | Yes | Yes | Yes | Yes | Yes |
| Entities | Yes | Yes | Yes | Yes | Yes | Yes |
| Value objects | Yes | Yes | Yes | Yes | Yes | Yes |
| Domain services | Yes | Yes | Yes | Yes | Yes | Yes |
| Repositories | Yes | Yes | Yes | Yes | Yes | Yes |
| Commands (behaviors) | Yes | Yes | Yes | Yes | Yes | Yes |
| **Workflows** | ✓ T002 | ✓ T002 | - | - | - | - |
| Domain events | Yes | Yes | Yes | Yes | Yes | Yes |
| **Rules** | ✓ T002 | Invariants | Invariants | Invariants | Invariants | Invariants |
| Invariants | Yes | Yes | Yes | Yes | Yes | Yes |
| Integrations | Yes | No | No | Yes | Yes | Yes |
| Enums/statuses | Yes | Yes | Yes | Yes | Yes | Yes |
| **State machines** | ✓ T002 | - | - | ✓ T002 | - | - |
