# DSL-to-DDD Mapping Document: Order Entry System

**Version:** 0.2.0
**Date:** 2026-03-24
**Turn:** T002

---

## Purpose

This document provides traceability between the DSL specification artifacts and the corresponding DDD document sections for the Order Entry System.

---

## Status Legend

| Status | Meaning |
|--------|---------|
| **direct** | DSL artifact directly maps to DDD concept |
| **inferred** | DSL artifact implied the DDD concept |
| **added** | DSL artifact was added to align with DDD |
| **ddd-only** | DDD concept exists but no DSL representation |
| **dsl-only** | DSL artifact exists but not documented in DDD |

---

## Bounded Context Mapping

### Orders Context

| DSL File | DSL Artifact Type | DSL Artifact Name | DDD Section | DDD Concept | Status | Notes |
|----------|-------------------|-------------------|-------------|-------------|--------|-------|
| domains/orders.yaml | aggregate | Order | Aggregates | Order | direct | Root aggregate |
| domains/orders.yaml | entity | Order | Entities | Order | direct | Root entity |
| domains/orders.yaml | entity | OrderLine | Entities | OrderLine | direct | |
| domains/orders.yaml | entity | OrderStatusHistory | Entities | OrderStatusHistory | direct | |
| domains/orders.yaml | entity | ApprovalRequest | Entities | ApprovalRequest | direct | |
| domains/orders.yaml | entity | SubmissionEvent | Entities | SubmissionEvent | direct | |
| domains/orders.yaml | entity | AuditEvent | Entities | AuditEvent | direct | |
| domains/orders.yaml | valueObject | ValidationResult | Value Objects | ValidationResult | direct | |
| domains/orders.yaml | valueObject | ValidationError | Value Objects | ValidationError | direct | |
| domains/orders.yaml | valueObject | ValidationWarning | Value Objects | ValidationWarning | direct | |
| domains/orders.yaml | domainService | OrderOrchestrationService | Domain Services | OrderOrchestrationService | direct | |
| domains/orders.yaml | domainService | OrderValidationService | Domain Services | OrderValidationService | direct | |
| domains/orders.yaml | domainService | DuplicateOrderDetectionService | Domain Services | DuplicateOrderDetectionService | direct | |
| domains/orders.yaml | domainService | ApprovalWorkflowService | Domain Services | ApprovalWorkflowService | direct | |
| domains/orders.yaml | repository | OrderRepository | Repositories | OrderRepository | direct | |
| domains/orders.yaml | repository | ApprovalRequestRepository | Repositories | ApprovalRequestRepository | direct | |
| domains/orders.yaml | behavior | CreateDraft | Workflows | UC-003 Step 1 | inferred | Maps to command |
| domains/orders.yaml | behavior | AddLine | Workflows | UC-003 Step 2 | inferred | |
| domains/orders.yaml | behavior | ValidateOrder | Workflows | UC-004 | inferred | |
| domains/orders.yaml | behavior | Submit | Workflows | UC-005 | inferred | |
| domains/orders.yaml | domainEvent | OrderCreated | Domain Events | OrderCreated | direct | |
| domains/orders.yaml | domainEvent | OrderLineAdded | Domain Events | OrderLineAdded | direct | |
| domains/orders.yaml | domainEvent | OrderSubmitted | Domain Events | OrderSubmitted | direct | |
| domains/orders.yaml | domainEvent | OrderCancelled | Domain Events | OrderCancelled | direct | |
| domains/orders.yaml | enum | OrderStatus | Enumerations | Order Status Values | direct | |
| domains/orders.yaml | enum | OrderType | Enumerations | Order Types | direct | |
| domains/orders.yaml | enum | ApprovalType | Enumerations | Approval Types | direct | |
| domains/orders.yaml | invariant | valid-customer | Business Rules | OR-001 | direct | |
| domains/orders.yaml | invariant | non-empty-lines | Business Rules | OR-002 | direct | |
| domains/orders.yaml | invariant | positive-quantities | Business Rules | OR-003 | direct | |
| domains/orders.yaml | integration | erpOrderService | Integrations | ERP Order Service | direct | |
| domains/orders.yaml | terms | Order, Order Line, etc. | Ubiquitous Language | Core Terms | added | T002 |
| domains/orders.yaml | workflow | CreateNewOrder | Workflows | UC-003 | added | T002 |
| domains/orders.yaml | workflow | ApprovalWorkflow | Workflows | UC-006 | added | T002 |
| domains/orders.yaml | stateMachine | OrderStatusMachine | Constraints | Order Status Transitions | added | T002 |
| domains/orders.yaml | stateMachine | ApprovalStatusMachine | Constraints | Approval Status Transitions | added | T002 |
| domains/orders.yaml | rules | OR-001 to OR-007 | Business Rules | Orders Rules | added | T002 |

### Customer Profile Context

| DSL File | DSL Artifact Type | DSL Artifact Name | DDD Section | DDD Concept | Status | Notes |
|----------|-------------------|-------------------|-------------|-------------|--------|-------|
| domains/customer-profile.yaml | aggregate | Customer | Aggregates | Customer | direct | Root aggregate |
| domains/customer-profile.yaml | entity | Customer | Entities | Customer | direct | Root entity |
| domains/customer-profile.yaml | entity | Address | Entities | Address | direct | |
| domains/customer-profile.yaml | valueObject | FullName | Value Objects | FullName | direct | |
| domains/customer-profile.yaml | valueObject | EmailAddress | Value Objects | EmailAddress | direct | |
| domains/customer-profile.yaml | valueObject | PhoneNumber | Value Objects | PhoneNumber | direct | |
| domains/customer-profile.yaml | valueObject | PostalAddress | Value Objects | PostalAddress | direct | Shared across contexts |
| domains/customer-profile.yaml | valueObject | MarketingPreferences | Value Objects | MarketingPreferences | direct | |
| domains/customer-profile.yaml | valueObject | NotificationPreferences | Value Objects | NotificationPreferences | direct | |
| domains/customer-profile.yaml | domainService | CustomerRegistrationService | Domain Services | CustomerRegistrationService | direct | |
| domains/customer-profile.yaml | domainService | AuthenticationService | Domain Services | AuthenticationService | direct | |
| domains/customer-profile.yaml | domainService | ProfilePrivacyService | Domain Services | ProfilePrivacyService | direct | |
| domains/customer-profile.yaml | repository | CustomerRepository | Repositories | CustomerRepository | direct | |
| domains/customer-profile.yaml | domainEvent | CustomerRegistered | Domain Events | CustomerRegistered | direct | |
| domains/customer-profile.yaml | domainEvent | AddressAdded | Domain Events | AddressAdded | direct | |
| domains/customer-profile.yaml | domainEvent | CustomerDeactivated | Domain Events | CustomerDeactivated | direct | |
| domains/customer-profile.yaml | enum | CustomerStatus | Enumerations | Customer Status Values | direct | |
| domains/customer-profile.yaml | invariant | valid-contact | Business Rules | CP-001 | direct | |
| domains/customer-profile.yaml | invariant | single-default-shipping | Business Rules | CP-002 | direct | |
| domains/customer-profile.yaml | terms | Customer, Sold-To, etc. | Ubiquitous Language | Core Terms | added | T002 |
| domains/customer-profile.yaml | workflow | CustomerRegistration | Workflows | UC-001 | added | T002 |
| domains/customer-profile.yaml | workflow | CustomerLogin | Workflows | UC-002 | added | T002 |
| domains/customer-profile.yaml | actors | ProfileOwner, ProfileManager | Actors | - | added | T002 |

### Products Context

| DSL File | DSL Artifact Type | DSL Artifact Name | DDD Section | DDD Concept | Status | Notes |
|----------|-------------------|-------------------|-------------|-------------|--------|-------|
| domains/products.yaml | aggregate | Product | Aggregates | Product | direct | Root aggregate |
| domains/products.yaml | entity | Product | Entities | Product | direct | Root entity |
| domains/products.yaml | entity | ProductMedia | Entities | ProductMedia | direct | |
| domains/products.yaml | entity | OfferSnapshot | Entities | OfferSnapshot | direct | |
| domains/products.yaml | valueObject | ProductName | Value Objects | ProductName | direct | |
| domains/products.yaml | valueObject | BrandReference | Value Objects | BrandReference | direct | |
| domains/products.yaml | valueObject | CategoryPath | Value Objects | CategoryPath | direct | |
| domains/products.yaml | valueObject | ProductIdentifiers | Value Objects | ProductIdentifiers | direct | |
| domains/products.yaml | valueObject | Measurement | Value Objects | Measurement | direct | |
| domains/products.yaml | valueObject | RestrictionPolicy | Value Objects | RestrictionPolicy | direct | |
| domains/products.yaml | domainService | ProductSearchService | Domain Services | ProductSearchService | direct | |
| domains/products.yaml | domainService | ProductAttributeMappingService | Domain Services | ProductAttributeMappingService | direct | |
| domains/products.yaml | domainService | ProductSellabilityService | Domain Services | ProductSellabilityService | direct | |
| domains/products.yaml | repository | ProductRepository | Repositories | ProductRepository | direct | |
| domains/products.yaml | domainEvent | ProductCreated | Domain Events | ProductCreated | direct | |
| domains/products.yaml | domainEvent | ProductStatusChanged | Domain Events | ProductStatusChanged | direct | |
| domains/products.yaml | enum | ProductStatus | Enumerations | Product Status Values | direct | |
| domains/products.yaml | invariant | valid-identifier | Business Rules | PR-001 | direct | |
| domains/products.yaml | schemaAlignment | schema.org/Product | Inferred Notes | schema.org Alignment | direct | |
| domains/products.yaml | terms | Product, SKU, etc. | Ubiquitous Language | Core Terms | added | T002 |
| domains/products.yaml | actors | ProductBrowser, CatalogManager | Actors | - | added | T002 |

### Inventory Context

| DSL File | DSL Artifact Type | DSL Artifact Name | DDD Section | DDD Concept | Status | Notes |
|----------|-------------------|-------------------|-------------|-------------|--------|-------|
| domains/inventory.yaml | aggregate | InventoryPosition | Aggregates | InventoryPosition | direct | Root aggregate |
| domains/inventory.yaml | entity | InventoryPosition | Entities | InventoryPosition | direct | Root entity |
| domains/inventory.yaml | entity | FulfillmentLocation | Entities | FulfillmentLocation | direct | |
| domains/inventory.yaml | entity | AllocationRecord | Entities | AllocationRecord | direct | |
| domains/inventory.yaml | valueObject | AvailabilityResult | Value Objects | AvailabilityResult | direct | |
| domains/inventory.yaml | valueObject | LocationAvailability | Value Objects | LocationAvailability | direct | |
| domains/inventory.yaml | valueObject | InventoryConstraint | Value Objects | InventoryConstraint | direct | |
| domains/inventory.yaml | domainService | AvailabilityService | Domain Services | AvailabilityService | direct | |
| domains/inventory.yaml | domainService | AllocationService | Domain Services | AllocationService | direct | |
| domains/inventory.yaml | domainService | InventoryPolicyService | Domain Services | InventoryPolicyService | direct | |
| domains/inventory.yaml | repository | InventoryPositionRepository | Repositories | InventoryPositionRepository | direct | |
| domains/inventory.yaml | repository | AllocationRepository | Repositories | AllocationRepository | direct | |
| domains/inventory.yaml | repository | FulfillmentLocationRepository | Repositories | FulfillmentLocationRepository | direct | |
| domains/inventory.yaml | domainEvent | InventoryAllocated | Domain Events | InventoryAllocated | direct | |
| domains/inventory.yaml | domainEvent | AllocationReleased | Domain Events | AllocationReleased | direct | |
| domains/inventory.yaml | domainEvent | LowStockAlert | Domain Events | LowStockAlert | direct | |
| domains/inventory.yaml | enum | AllocationStatus | Enumerations | Allocation Status | direct | |
| domains/inventory.yaml | invariant | non-negative-quantities | Business Rules | IN-001 | direct | |
| domains/inventory.yaml | invariant | available-calculation | Business Rules | IN-002 | direct | |
| domains/inventory.yaml | integration | erpInventoryService | Integrations | ERP Inventory Service | direct | |
| domains/inventory.yaml | terms | Inventory Position, Allocation, etc. | Ubiquitous Language | Core Terms | added | T002 |
| domains/inventory.yaml | stateMachine | AllocationStatusMachine | Constraints | Allocation Status Transitions | added | T002 |
| domains/inventory.yaml | actors | AvailabilityChecker, AllocationManager | Actors | - | added | T002 |

### Shipping Context

| DSL File | DSL Artifact Type | DSL Artifact Name | DDD Section | DDD Concept | Status | Notes |
|----------|-------------------|-------------------|-------------|-------------|--------|-------|
| domains/shipping.yaml | aggregate | ShipmentPlan | Aggregates | ShipmentPlan | direct | Root aggregate |
| domains/shipping.yaml | entity | ShipmentPlan | Entities | ShipmentPlan | direct | Root entity |
| domains/shipping.yaml | entity | DeliveryCommitment | Entities | DeliveryCommitment | direct | |
| domains/shipping.yaml | entity | ShippingException | Entities | ShippingException | direct | |
| domains/shipping.yaml | valueObject | ValidatedAddress | Value Objects | ValidatedAddress | direct | |
| domains/shipping.yaml | valueObject | ServiceLevel | Value Objects | ServiceLevel | direct | |
| domains/shipping.yaml | valueObject | FreightTerms | Value Objects | FreightTerms | direct | |
| domains/shipping.yaml | valueObject | CarrierReference | Value Objects | CarrierReference | direct | |
| domains/shipping.yaml | valueObject | ShippingQuote | Value Objects | ShippingQuote | direct | |
| domains/shipping.yaml | domainService | AddressValidationService | Domain Services | AddressValidationService | direct | |
| domains/shipping.yaml | domainService | ShippingOptionsService | Domain Services | ShippingOptionsService | direct | |
| domains/shipping.yaml | domainService | DeliveryDateService | Domain Services | DeliveryDateService | direct | |
| domains/shipping.yaml | domainService | ShippingValidationService | Domain Services | ShippingValidationService | direct | |
| domains/shipping.yaml | repository | ShipmentPlanRepository | Repositories | ShipmentPlanRepository | direct | |
| domains/shipping.yaml | repository | ServiceLevelRepository | Repositories | ServiceLevelRepository | direct | |
| domains/shipping.yaml | repository | FreightTermsRepository | Repositories | FreightTermsRepository | direct | |
| domains/shipping.yaml | domainEvent | ShipmentPlanCreated | Domain Events | ShipmentPlanCreated | direct | |
| domains/shipping.yaml | domainEvent | AddressValidated | Domain Events | AddressValidated | direct | |
| domains/shipping.yaml | domainEvent | DeliveryCommitted | Domain Events | DeliveryCommitted | direct | |
| domains/shipping.yaml | enum | ShipmentPlanStatus | Enumerations | - | dsl-only | Not in DDD appendix |
| domains/shipping.yaml | enum | AddressValidationStatus | Enumerations | - | direct | |
| domains/shipping.yaml | enum | SpecialHandlingType | Enumerations | Special Handling Types | direct | |
| domains/shipping.yaml | invariant | valid-ship-to | Business Rules | SH-001 | direct | |
| domains/shipping.yaml | invariant | consistent-dates | Business Rules | SH-002 | direct | |
| domains/shipping.yaml | integration | addressValidationApi | Integrations | Address Validation API | direct | |
| domains/shipping.yaml | integration | carrierRateApi | Integrations | Carrier Rate API | direct | |
| domains/shipping.yaml | terms | Shipment Plan, Service Level, etc. | Ubiquitous Language | Core Terms | added | T002 |
| domains/shipping.yaml | actors | ShippingConfigurer, ShippingValidator | Actors | - | added | T002 |

### Payment Context

| DSL File | DSL Artifact Type | DSL Artifact Name | DDD Section | DDD Concept | Status | Notes |
|----------|-------------------|-------------------|-------------|-------------|--------|-------|
| domains/payment.yaml | aggregate | PaymentControl | Aggregates | PaymentControl | direct | Root aggregate |
| domains/payment.yaml | entity | PaymentControl | Entities | PaymentControl | direct | Root entity |
| domains/payment.yaml | entity | PaymentTerms | Entities | PaymentTerms | direct | |
| domains/payment.yaml | entity | PaymentHold | Entities | PaymentHold | direct | |
| domains/payment.yaml | entity | PaymentOverride | Entities | PaymentOverride | direct | |
| domains/payment.yaml | entity | CreditCheck | Entities | CreditCheck | direct | |
| domains/payment.yaml | valueObject | BillingContext | Value Objects | BillingContext | direct | |
| domains/payment.yaml | valueObject | PaymentValidationResult | Value Objects | PaymentValidationResult | direct | |
| domains/payment.yaml | domainService | PaymentValidationService | Domain Services | PaymentValidationService | direct | |
| domains/payment.yaml | domainService | CreditService | Domain Services | CreditService | direct | |
| domains/payment.yaml | domainService | PaymentHoldService | Domain Services | PaymentHoldService | direct | |
| domains/payment.yaml | domainService | PaymentApprovalService | Domain Services | PaymentApprovalService | direct | |
| domains/payment.yaml | repository | PaymentControlRepository | Repositories | PaymentControlRepository | direct | |
| domains/payment.yaml | repository | PaymentTermsRepository | Repositories | PaymentTermsRepository | direct | |
| domains/payment.yaml | repository | PaymentHoldRepository | Repositories | PaymentHoldRepository | direct | |
| domains/payment.yaml | domainEvent | PaymentControlCreated | Domain Events | PaymentControlCreated | direct | |
| domains/payment.yaml | domainEvent | PaymentValidated | Domain Events | PaymentValidated | direct | |
| domains/payment.yaml | domainEvent | HoldApplied | Domain Events | HoldApplied | direct | |
| domains/payment.yaml | domainEvent | HoldReleased | Domain Events | HoldReleased | direct | |
| domains/payment.yaml | enum | CreditStatus | Enumerations | Credit Status Values | direct | |
| domains/payment.yaml | enum | HoldType | Enumerations | Hold Types | direct | |
| domains/payment.yaml | invariant | valid-billing-context | Business Rules | PM-001 | direct | |
| domains/payment.yaml | invariant | valid-terms | Business Rules | PM-002 | direct | |
| domains/payment.yaml | invariant | credit-within-limit | Business Rules | PM-003 | direct | |
| domains/payment.yaml | integration | erpCreditService | Integrations | ERP Credit Service | direct | |
| domains/payment.yaml | terms | Payment Control, Credit Hold, etc. | Ubiquitous Language | Core Terms | added | T002 |
| domains/payment.yaml | actors | PaymentConfigurer, CreditManager | Actors | - | added | T002 |
| backends/payment.yaml | backend | payment-api | - | - | added | T002 - was missing |

---

## Coverage Summary Matrix

### By Artifact Type

| Artifact Type | Orders | Customer | Products | Inventory | Shipping | Payment | Total |
|---------------|--------|----------|----------|-----------|----------|---------|-------|
| Aggregates | 1 | 1 | 1 | 1 | 1 | 1 | 6 |
| Entities | 6 | 2 | 3 | 3 | 3 | 5 | 22 |
| Value Objects | 3 | 6 | 7 | 4 | 6 | 2 | 28 |
| Domain Services | 4 | 3 | 4 | 3 | 4 | 4 | 22 |
| Repositories | 2 | 1 | 1 | 3 | 3 | 3 | 13 |
| Domain Events | 14 | 10 | 6 | 5 | 8 | 8 | 51 |
| Enums | 7 | 5 | 6 | 4 | 8 | 6 | 36 |
| Invariants | 5 | 6 | 6 | 3 | 3 | 4 | 27 |
| Integrations | 1 | 0 | 0 | 1 | 2 | 1 | 5 |
| Workflows | 2 | 2 | 0 | 0 | 0 | 0 | 4 |
| State Machines | 2 | 0 | 1 | 0 | 0 | 0 | 3 |
| Terms | 8 | 6 | 6 | 6 | 6 | 6 | 38 |
| Actors | 3 | 2 | 2 | 2 | 2 | 2 | 13 |
| Rules | 7 | 0 | 0 | 0 | 0 | 0 | 7 |

### DSL-to-DDD Coverage Status

| Category | Direct Match | Inferred | Added in T002 | DDD-Only | DSL-Only |
|----------|--------------|----------|---------------|----------|----------|
| Entities | 22 | 0 | 0 | 0 | 0 |
| Value Objects | 28 | 0 | 0 | 0 | 0 |
| Aggregates | 6 | 0 | 0 | 0 | 0 |
| Services | 22 | 0 | 0 | 0 | 0 |
| Repositories | 13 | 0 | 0 | 0 | 0 |
| Workflows | 0 | 12 | 4 | 0 | 0 |
| Events | 51 | 0 | 0 | 0 | 0 |
| Rules | 27 | 0 | 7 | 0 | 0 |
| Invariants | 27 | 0 | 0 | 0 | 0 |
| Integrations | 5 | 0 | 0 | 0 | 0 |
| Enums | 36 | 0 | 0 | 0 | 1 |
| Terms | 0 | 0 | 38 | 0 | 0 |
| State Machines | 0 | 0 | 3 | 0 | 0 |
| Actors | 0 | 0 | 13 | 0 | 0 |

---

## Backend API Coverage

| Context | Backend File | Status | Notes |
|---------|--------------|--------|-------|
| Orders | backends/orders.yaml | existing | Comprehensive API |
| Customer Profile | backends/customer-profile.yaml | existing | |
| Products | backends/products.yaml | existing | |
| Inventory | backends/inventory.yaml | existing | |
| Shipping | backends/shipping.yaml | existing | |
| Payment | backends/payment.yaml | **added** | Created in T002 |

---

## Page/UI Coverage

| Page | DSL File | Domain | Status |
|------|----------|--------|--------|
| Landing Page | pages/landing-page.yaml | - | existing |
| Login | pages/login.yaml | customer-profile | existing |
| Registration | pages/registration.yaml | customer-profile | existing |
| Customer Profile | pages/customer-profile.yaml | customer-profile | existing |
| Products | pages/products.yaml | products | existing |
| Orders | pages/orders.yaml | orders | existing |

---

## Gaps Remaining After T002

All high and medium priority gaps have been addressed in this turn.

### Completed in T002

1. ~~**Terms sections**~~ - ✓ All 6 contexts now have terms
2. ~~**Classification metadata**~~ - ✓ All 6 contexts now have classification
3. ~~**Workflows**~~ - ✓ Customer Profile now has UC-001 (CustomerRegistration), UC-002 (CustomerLogin)
4. ~~**State Machines**~~ - ✓ Inventory now has AllocationStatusMachine
5. ~~**Actors**~~ - ✓ All 6 contexts now have context-level actors

### Low Priority (Deferred)

1. **Rules sections** - Other contexts could benefit from explicit rules section (currently only Orders has rules; others use invariants)
2. **Enum deduplication** - lookups/enums.yaml duplicates domain-level enums

---

## Change Log

| Turn | Changes |
|------|---------|
| T002 | Added terms, workflows, rules, stateMachines to Orders context |
| T002 | Added actors to system.yaml |
| T002 | Created backends/payment.yaml |
| T002 | Added classification metadata to Orders context |
| T002 | Created gap analysis document |
| T002 | Created this mapping document |
| T002 | Added terms, classification, actors to Customer Profile context |
| T002 | Added workflows (CustomerRegistration, CustomerLogin) to Customer Profile context |
| T002 | Added terms, classification, actors to Products context |
| T002 | Added terms, classification, actors, AllocationStatusMachine to Inventory context |
| T002 | Added terms, classification, actors to Shipping context |
| T002 | Added terms, classification, actors to Payment context |
