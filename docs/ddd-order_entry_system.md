# Domain-Driven Design Document: Order Entry System

**Version:** 0.1.0
**Status:** Draft
**Date:** 2026-03-24
**Source:** Reverse-engineered from DSL specification

---

## Overview

The Order Entry System is a domain-centric application designed to orchestrate the complete order lifecycle from customer selection through product entry, inventory validation, shipping configuration, payment controls, approvals, and downstream submission to ERP systems.

The system is structured around six bounded contexts with the **Orders** context serving as the central orchestrator that coordinates validation and workflow across all supporting domains.

---

## Problem Domain

The Order Entry System addresses the complexities of B2B/B2C order management where:

1. **Customer Context** must be established before order creation, including identity verification, credit standing, and address management
2. **Product Selection** requires catalog search, availability checking, and sellability validation based on customer, channel, and geography
3. **Inventory Constraints** must be validated in near-real-time with support for backorders, split shipments, and allocation management
4. **Shipping Decisions** involve address validation, carrier selection, service level determination, and delivery commitment calculation
5. **Payment Controls** enforce credit limits, payment terms, and hold management with override workflows
6. **Approval Workflows** route exceptions for human review before submission
7. **Audit Trail** maintains complete traceability of all order lifecycle events

---

## Scope

### In Scope

- Customer profile management (identity, addresses, preferences)
- Product catalog search and browsing
- Order drafting, validation, and submission
- Inventory availability checking and allocation
- Shipping planning and address validation
- Payment terms and credit control enforcement
- Approval workflow management
- Audit event capture

### Out of Scope

- Fulfillment execution (warehouse operations, picking, packing)
- Physical shipment tracking after handoff
- Payment processing and settlement
- Returns and refunds processing (beyond order-type classification)
- Customer support ticketing

---

## Bounded Contexts

The system is decomposed into six bounded contexts with explicit dependencies:

| Context | Description | Dependencies |
|---------|-------------|--------------|
| **Orders** | Central orchestration for drafting, validation, approvals, and submission | customer-profile, products, inventory, shipping, payment |
| **Customer Profile** | Customer identity, addresses, contacts, preferences | orders, shipping, payment |
| **Products** | Sellable catalog, SKU attributes, pricing, restrictions | orders, inventory |
| **Inventory** | Availability, allocation, backorder policy, fulfillment constraints | orders, shipping |
| **Shipping** | Address validation, carrier/service selection, delivery commitments | customer-profile, inventory, orders |
| **Payment** | Payment terms, credit controls, billing context, holds | customer-profile, orders |

### Context Map

```
                    ┌─────────────────┐
                    │  Customer       │
                    │  Profile        │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
        ┌──────────┐   ┌──────────┐   ┌──────────┐
        │ Shipping │   │  ORDERS  │   │ Payment  │
        └────┬─────┘   │(orchestr)│   └────┬─────┘
             │         └────┬─────┘        │
             │              │              │
             └──────────────┼──────────────┘
                            │
              ┌─────────────┴─────────────┐
              │                           │
              ▼                           ▼
        ┌──────────┐               ┌──────────┐
        │ Products │◄──────────────│Inventory │
        └──────────┘               └──────────┘
```

---

## Ubiquitous Language

### Core Terms

| Term | Definition |
|------|------------|
| **Order** | A draft or submitted request from a customer to purchase products |
| **Order Line** | A single line item within an order specifying product, quantity, and pricing |
| **Customer** | An individual or organization registered to place orders |
| **Product** | A sellable item from the catalog identified by SKU |
| **SKU** | Stock Keeping Unit - unique product identifier |
| **Inventory Position** | The availability state for a product at a fulfillment location |
| **Allocation** | Reservation of inventory against a specific order line |
| **Shipment Plan** | The shipping configuration for an order including destination and service level |
| **Payment Control** | The payment and credit controls applied during order entry |
| **Validation Result** | The outcome of order validation across all modules |
| **Approval Request** | A request for human review of an order exception |

### Status Terms

| Term | Definition |
|------|------------|
| **Draft** | Order is being composed, not yet submitted |
| **Pending Approval** | Order requires human approval before submission |
| **Submitted** | Order has been sent to downstream systems |
| **Acknowledged** | Downstream system has confirmed receipt |
| **Credit Hold** | Customer account is blocked due to credit issues |
| **Backorder** | Requested quantity exceeds available inventory |

### Address Terms

| Term | Definition |
|------|------------|
| **Sold-To** | The customer placing the order |
| **Ship-To** | The delivery destination address |
| **Bill-To** | The billing/invoicing address |

---

## Actors and Roles

| Actor | Description | Key Capabilities |
|-------|-------------|------------------|
| **Registered Customer** | Existing customer with account | Login, view profile, place orders |
| **New Self-Service Customer** | First-time user registering | Registration, account setup |
| **Customer Service User** | Support representative | Assisted ordering, profile management |
| **Administrative User** | System administrator | Broad profile access, configuration |
| **Approver** | User with approval authority | Review and decide on approval requests |

---

## Core Domain Concepts

### Orders Context (Orchestrator)

The Orders bounded context is the **core domain** and central orchestrator. It owns:

- Order lifecycle state machine (draft → validation → approval → submission)
- Coordination of cross-module validation
- Audit trail capture
- Submission to downstream ERP

### Supporting Contexts

| Context | Classification | Rationale |
|---------|---------------|-----------|
| Customer Profile | Supporting | Provides customer context but doesn't drive order workflow |
| Products | Supporting | Catalog data enabling product selection |
| Inventory | Supporting | Availability validation, not core business differentiation |
| Shipping | Supporting | Logistics configuration |
| Payment | Supporting | Financial controls |

---

## Entities

### Orders Context

| Entity | Root | Key Fields |
|--------|------|------------|
| **Order** | Yes | id, orderNumber, customerId, status, orderType, soldToId, shipToId, billToId, currency, grandTotal |
| **OrderLine** | No | id, orderId, lineNumber, productId, sku, quantity, unitPrice, lineTotal, status |
| **OrderStatusHistory** | No | id, orderId, previousStatus, newStatus, changedBy, changedAt |
| **ApprovalRequest** | No | id, orderId, approvalType, status, requestedBy, decidedBy |
| **SubmissionEvent** | No | id, orderId, attemptNumber, status, externalOrderId, errorCode |
| **AuditEvent** | No | id, orderId, eventType, description, userId, timestamp |

### Customer Profile Context

| Entity | Root | Key Fields |
|--------|------|------------|
| **Customer** | Yes | id, fullName, email, phone, status, createdAt |
| **Address** | No | id, customerId, type, postalAddress, isDefault |

### Products Context

| Entity | Root | Key Fields |
|--------|------|------------|
| **Product** | Yes | id, sku, displayName, status, brand, categoryPath, identifiers |
| **ProductMedia** | No | id, productId, imageUrl, sortOrder, role, isPrimary |
| **OfferSnapshot** | No | id, productId, price, priceCurrency, availability |

### Inventory Context

| Entity | Root | Key Fields |
|--------|------|------------|
| **InventoryPosition** | Yes | id, productId, locationId, quantityOnHand, quantityAllocated, quantityAvailable |
| **FulfillmentLocation** | No | id, name, type, address, capabilities |
| **AllocationRecord** | No | id, inventoryPositionId, orderId, orderLineId, quantityAllocated, status |

### Shipping Context

| Entity | Root | Key Fields |
|--------|------|------------|
| **ShipmentPlan** | Yes | id, orderId, shipToAddress, serviceLevel, freightTerms, promisedDeliveryDate |
| **DeliveryCommitment** | No | id, shipmentPlanId, promisedDate, confidenceLevel |
| **ShippingException** | No | id, shipmentPlanId, exceptionType, severity, blocksSubmission |

### Payment Context

| Entity | Root | Key Fields |
|--------|------|------------|
| **PaymentControl** | Yes | id, orderId, customerId, creditStatus, creditLimit, orderTotal |
| **PaymentTerms** | No | id, code, netDays, discountPercent, discountDays |
| **PaymentHold** | No | id, paymentControlId, holdType, severity, blocksRelease |
| **PaymentOverride** | No | id, paymentControlId, overrideType, approvedBy |
| **CreditCheck** | No | id, paymentControlId, checkType, result, creditLimit |

---

## Value Objects

### Customer Profile Context

| Value Object | Purpose | Key Fields |
|--------------|---------|------------|
| **FullName** | Structured name | first, last, middleInitial |
| **EmailAddress** | Validated email | value (with email format validation) |
| **PhoneNumber** | Structured phone | category, countryCode, areaCode, prefix, lineNumber, extension |
| **PostalAddress** | Physical address | addressLine1, addressLine2, city, region, postalCode, country |
| **MarketingPreferences** | Consent flags | newsletterOptIn, smsOptIn, personalizedOffersFlag |
| **NotificationPreferences** | Channel choices | orderConfirmationChannel, shippingUpdatesChannel |

### Products Context

| Value Object | Purpose | Key Fields |
|--------------|---------|------------|
| **ProductName** | Display name | value (max 255 chars) |
| **ProductDescription** | Long description | value (max 4000 chars) |
| **BrandReference** | Brand info | id, name |
| **CategoryPath** | Taxonomy path | segments[], fullPath |
| **ProductIdentifiers** | External IDs | mpn, gtin |
| **Measurement** | Physical dimension | type, value, unitCode |
| **RestrictionPolicy** | Selling restriction | type, reason, appliesTo |

### Inventory Context

| Value Object | Purpose | Key Fields |
|--------------|---------|------------|
| **AvailabilityResult** | ATP response | productId, requestedQuantity, availableQuantity, canFulfill, backorderQuantity |
| **LocationAvailability** | Per-location ATP | locationId, availableQuantity, expectedDate |
| **InventoryConstraint** | Validation issue | type, severity, message, blocksSubmission |

### Shipping Context

| Value Object | Purpose | Key Fields |
|--------------|---------|------------|
| **ValidatedAddress** | Standardized address | originalAddress, standardizedAddress, validationStatus, corrections |
| **ServiceLevel** | Shipping tier | code, name, transitDays, guaranteedDelivery |
| **FreightTerms** | Payment responsibility | code, paymentResponsibility, incoterms |
| **CarrierReference** | Carrier info | carrierId, carrierName, carrierAccountNumber |
| **ShippingQuote** | Rate quote | carrierId, serviceLevel, estimatedCost, transitDays |

### Payment Context

| Value Object | Purpose | Key Fields |
|--------------|---------|------------|
| **BillingContext** | Invoice target | billingAccountId, billToAddress, taxExempt |
| **PaymentValidationResult** | Validation outcome | isValid, creditPassed, termsValid, holdsPresent, requiresApproval |

### Orders Context

| Value Object | Purpose | Key Fields |
|--------------|---------|------------|
| **ValidationResult** | Cross-module validation | isValid, errors[], warnings[] |
| **ValidationError** | Error detail | code, message, field, module |
| **ValidationWarning** | Warning detail | code, message, field |

---

## Aggregates

| Aggregate | Root Entity | Bounded Context | Child Entities |
|-----------|-------------|-----------------|----------------|
| **Order** | Order | Orders | OrderLine, OrderStatusHistory, ApprovalRequest, SubmissionEvent, AuditEvent |
| **Customer** | Customer | Customer Profile | Address |
| **Product** | Product | Products | ProductMedia, OfferSnapshot |
| **InventoryPosition** | InventoryPosition | Inventory | AllocationRecord |
| **ShipmentPlan** | ShipmentPlan | Shipping | DeliveryCommitment, ShippingException |
| **PaymentControl** | PaymentControl | Payment | PaymentHold, PaymentOverride, CreditCheck |

---

## Domain Services

### Orders Context

| Service | Responsibility |
|---------|----------------|
| **OrderOrchestrationService** | Central orchestration for end-to-end order lifecycle |
| **OrderValidationService** | Coordinates validation across customer, products, inventory, shipping, payment |
| **DuplicateOrderDetectionService** | Detects potential duplicate orders by customer PO and line items |
| **ApprovalWorkflowService** | Determines required approvals and routes for review |

### Customer Profile Context

| Service | Responsibility |
|---------|----------------|
| **CustomerRegistrationService** | Coordinates email uniqueness, password hashing, welcome event |
| **AuthenticationService** | Login, MFA verification, token issuance |
| **ProfilePrivacyService** | GDPR/CCPA data export and erasure |

### Products Context

| Service | Responsibility |
|---------|----------------|
| **ProductSearchService** | Multi-field product search (name, SKU, GTIN, MPN, category) |
| **ProductAttributeMappingService** | Maps internal attributes to schema.org/Product |
| **ProductIdentifierValidationService** | Validates GTIN/MPN formats |
| **ProductSellabilityService** | Determines if product can be sold in context (customer, channel, geography) |

### Inventory Context

| Service | Responsibility |
|---------|----------------|
| **AvailabilityService** | Near-real-time inventory validation |
| **AllocationService** | Manages inventory allocation lifecycle |
| **InventoryPolicyService** | Evaluates backorder, split-ship, allocation policies |

### Shipping Context

| Service | Responsibility |
|---------|----------------|
| **AddressValidationService** | Validates and standardizes shipping addresses |
| **ShippingOptionsService** | Determines available shipping options and quotes |
| **DeliveryDateService** | Calculates feasible delivery dates |
| **ShippingValidationService** | Validates shipping details for order entry |

### Payment Context

| Service | Responsibility |
|---------|----------------|
| **PaymentValidationService** | Validates billing context and commercial terms |
| **CreditService** | Credit checks and exposure calculation |
| **PaymentHoldService** | Manages payment holds and release workflow |
| **PaymentApprovalService** | Routes payment exceptions for approval |

---

## Repositories

### Orders Context

| Repository | Key Methods |
|------------|-------------|
| **OrderRepository** | getById, getByOrderNumber, getByCustomer, save, search |
| **ApprovalRequestRepository** | getById, getPendingByOrder, getPendingByApprover, save |

### Customer Profile Context

| Repository | Key Methods |
|------------|-------------|
| **CustomerRepository** | getById, getByEmail, add, update, existsByEmail |

### Products Context

| Repository | Key Methods |
|------------|-------------|
| **ProductRepository** | getById, getBySku, getByGtin, search, add, update |

### Inventory Context

| Repository | Key Methods |
|------------|-------------|
| **InventoryPositionRepository** | getByProductAndLocation, getByProduct, getByLocation, save |
| **AllocationRepository** | getById, getByOrder, save, delete |
| **FulfillmentLocationRepository** | getById, getActive, getByCapability |

### Shipping Context

| Repository | Key Methods |
|------------|-------------|
| **ShipmentPlanRepository** | getById, getByOrder, save |
| **ServiceLevelRepository** | getAvailable, getByCode |
| **FreightTermsRepository** | getByCustomer, getByCode |

### Payment Context

| Repository | Key Methods |
|------------|-------------|
| **PaymentControlRepository** | getById, getByOrder, save |
| **PaymentTermsRepository** | getById, getByCode, getByCustomer, getActive |
| **PaymentHoldRepository** | getActiveByCustomer, getByPaymentControl |

---

## Workflows and Use Cases

### UC-001: Customer Registration

**Actor:** New Self-Service Customer
**Trigger:** User navigates to /register

1. User enters identity information (name, email, phone)
2. User creates password meeting policy requirements
3. System validates email uniqueness (async)
4. System creates customer record with status `pending-verification`
5. System sends verification email (if required by policy)
6. **Event:** `CustomerRegistered`

**Variants:**
- Direct sign-in (if verification not required)
- Email verification required
- Admin approval required

### UC-002: Customer Login

**Actor:** Registered Customer
**Trigger:** User navigates to /login

1. User enters identifier (email/username) and password
2. System authenticates credentials
3. If MFA required, redirect to MFA challenge
4. System creates session
5. Redirect to dashboard or return URL

**Error States:** invalid-credentials, locked-account, deactivated-account, password-expired, rate-limited

### UC-003: Create New Order

**Actor:** Registered Customer, Customer Service User
**Trigger:** User clicks "New Order"

1. **Customer Step**
   - Search and select customer
   - Select ship-to address
   - Select bill-to address
   - **Event:** `OrderCreated` (status: draft)

2. **Products Step**
   - Search products by SKU/name/keyword
   - Add products to order with quantity
   - System checks availability in real-time
   - **Event:** `OrderLineAdded` for each line

3. **Shipping Step**
   - Confirm ship-to address
   - Select requested ship/delivery dates
   - Select service level
   - Add special handling requirements
   - System validates address and feasibility

4. **Payment Step**
   - Confirm bill-to address
   - View credit status
   - Select payment terms
   - System checks for holds

5. **Review Step**
   - View complete order summary
   - Review validation results from all modules
   - View required approvals (if any)
   - Submit or save draft

### UC-004: Validate Order

**Actor:** System (triggered by user action)
**Trigger:** Order proceeds to review step or explicit validation request

1. **Customer Validation**
   - Verify customer status is active
   - Verify addresses are valid

2. **Product Validation**
   - Verify all products are active and sellable
   - Check restrictions (geography, channel, customer class)

3. **Inventory Validation**
   - Check availability for all lines
   - Determine backorder requirements
   - Identify split-ship scenarios

4. **Shipping Validation**
   - Validate ship-to address
   - Verify service level availability
   - Check delivery date feasibility

5. **Payment Validation**
   - Perform credit check
   - Verify payment terms applicability
   - Check for active holds

6. **Event:** `OrderValidated` or `OrderValidationFailed`

### UC-005: Submit Order

**Actor:** Registered Customer, Customer Service User
**Trigger:** User clicks "Submit Order"

**Preconditions:**
- Order has at least one line
- Validation passed (no blocking errors)
- All required approvals obtained

1. System performs final validation
2. System allocates inventory (if applicable)
3. System submits to ERP via integration
4. On success: status → `submitted`, assign orderNumber
5. **Event:** `OrderSubmitted`

**Error Path:**
- On failure: status → `submission-failed`, record error details
- **Event:** `OrderSubmissionFailed`
- User may resubmit after addressing issues

### UC-006: Approval Workflow

**Actor:** Approver
**Trigger:** Order requires approval (credit override, discount, etc.)

1. Order transitions to `pending-approval`
2. **Event:** `ApprovalRequested`
3. Approver reviews order details and exception reason
4. Approver approves or rejects with notes
5. **Event:** `ApprovalDecided`
6. If approved: order proceeds to submission
7. If rejected: order returns to draft for revision

---

## Domain Events

### Customer Profile Events

| Event | Trigger | Key Data |
|-------|---------|----------|
| CustomerRegistered | New registration completed | customerId, email, timestamp |
| CustomerProfileUpdated | Personal details changed | customerId, changedFields |
| AddressAdded | New address created | customerId, addressId, addressType |
| AddressUpdated | Address modified | customerId, addressId |
| AddressRemoved | Address deleted | customerId, addressId |
| DefaultAddressChanged | Default address reassigned | customerId, addressId, addressType |
| PasswordChanged | Password updated | customerId, timestamp |
| PreferencesChanged | Preferences updated | customerId, timestamp |
| CustomerDeactivated | Account deactivated | customerId, reason |
| ProfileDeletionRequested | GDPR deletion request | customerId, timestamp |

### Products Events

| Event | Trigger | Key Data |
|-------|---------|----------|
| ProductCreated | New product added | productId, sku |
| ProductUpdated | Product details changed | productId, changedFields |
| ProductStatusChanged | Status transition | productId, previousStatus, newStatus |
| ProductRestrictionsChanged | Restrictions modified | productId, restrictions[] |
| ProductOfferSnapshotUpdated | Pricing/availability updated | productId, offerId |
| ProductReplacementAssigned | Replacement product linked | productId, replacementProductId, effectiveDate |

### Inventory Events

| Event | Trigger | Key Data |
|-------|---------|----------|
| InventoryAllocated | Stock reserved for order | allocationId, productId, orderId, quantity |
| AllocationReleased | Reservation cancelled | allocationId, productId, quantity |
| AllocationConfirmed | Reservation finalized | allocationId |
| InventoryPositionUpdated | Stock level changed | inventoryPositionId, previousQuantity, newQuantity |
| LowStockAlert | Stock below reorder point | productId, locationId, currentQuantity, reorderPoint |

### Shipping Events

| Event | Trigger | Key Data |
|-------|---------|----------|
| ShipmentPlanCreated | Shipping plan initialized | shipmentPlanId, orderId |
| AddressValidated | Address validation completed | shipmentPlanId, validationStatus |
| CarrierSelected | Carrier assigned | shipmentPlanId, carrierId |
| DeliveryDatesSet | Dates configured | shipmentPlanId, requestedShipDate, requestedDeliveryDate |
| FreightTermsSet | Terms assigned | shipmentPlanId, freightTermsCode |
| SpecialHandlingAdded | Special handling added | shipmentPlanId, handlingType |
| DeliveryCommitted | Delivery promise made | shipmentPlanId, promisedDate |
| ShippingExceptionRecorded | Exception logged | shipmentPlanId, exceptionType, severity |

### Payment Events

| Event | Trigger | Key Data |
|-------|---------|----------|
| PaymentControlCreated | Payment control initialized | paymentControlId, orderId, customerId |
| PaymentValidated | Validation passed | paymentControlId, creditStatus |
| PaymentValidationFailed | Validation failed | paymentControlId, errors[] |
| CreditCheckCompleted | Credit check executed | paymentControlId, creditCheckId, result |
| HoldApplied | Hold placed | paymentControlId, holdId, holdType, severity |
| HoldReleased | Hold removed | paymentControlId, holdId, releasedBy |
| OverrideApplied | Override granted | paymentControlId, overrideType, approvedBy |
| PaymentTermsChanged | Terms changed | paymentControlId, previousTermsId, newTermsId |

### Orders Events

| Event | Trigger | Key Data |
|-------|---------|----------|
| OrderCreated | New order draft | orderId, customerId, orderType, createdBy |
| OrderLineAdded | Line added | orderId, orderLineId, productId, quantity |
| OrderLineUpdated | Line modified | orderId, orderLineId, previousQuantity, newQuantity |
| OrderLineRemoved | Line deleted | orderId, orderLineId |
| ShippingDetailsSet | Shipping configured | orderId, shipToId, requestedShipDate |
| PaymentDetailsSet | Payment configured | orderId, billToId, paymentTermsId |
| OrderValidated | Validation passed | orderId, validationResult |
| OrderValidationFailed | Validation failed | orderId, errors[] |
| ApprovalRequested | Approval needed | orderId, approvalRequestId, approvalType |
| ApprovalDecided | Approval resolved | orderId, approvalRequestId, decision, decidedBy |
| OrderSubmitted | Successfully submitted | orderId, orderNumber, externalOrderId, submittedBy |
| OrderSubmissionFailed | Submission error | orderId, errorCode, errorMessage |
| OrderCancelled | Order cancelled | orderId, reason, cancelledBy |
| OrderResubmitted | Retry after failure | orderId, attemptNumber |

---

## Business Rules

### Customer Profile Rules

| Rule ID | Description |
|---------|-------------|
| CP-001 | Customer must have at least one valid email or phone |
| CP-002 | At most one default shipping address per customer |
| CP-003 | At most one default billing address per customer |
| CP-004 | FullName must contain first and last; middleInitial max 1 character |
| CP-005 | Cannot add duplicate addresses (structural equality) |
| CP-006 | Deactivation reason required when deactivating |

### Products Rules

| Rule ID | Description |
|---------|-------------|
| PR-001 | Product must have at least one usable identifier (SKU, MPN, or GTIN) |
| PR-002 | Sellable product must have non-empty display name |
| PR-003 | At most one primary image per product |
| PR-004 | GTIN values must pass structural validation |
| PR-005 | Use additionalProperty only when no direct schema.org field exists |
| PR-006 | Discontinued/blocked product cannot be sellable without lifecycle change |

### Inventory Rules

| Rule ID | Description |
|---------|-------------|
| IN-001 | All quantity fields must be non-negative |
| IN-002 | Available quantity = on-hand minus allocated |
| IN-003 | Cannot allocate more than available quantity |

### Shipping Rules

| Rule ID | Description |
|---------|-------------|
| SH-001 | Shipment plan must have valid ship-to address |
| SH-002 | Requested delivery date must be after ship date |
| SH-003 | Service level must be available for destination |

### Payment Rules

| Rule ID | Description |
|---------|-------------|
| PM-001 | Payment control must have valid bill-to reference |
| PM-002 | Payment terms must be active and applicable |
| PM-003 | Order cannot exceed available credit without approval |
| PM-004 | All holds must have documented reasons |

### Orders Rules

| Rule ID | Description |
|---------|-------------|
| OR-001 | Order must have a valid customer reference |
| OR-002 | Submitted order must have at least one line |
| OR-003 | Line quantities must be positive |
| OR-004 | Order totals must be calculated correctly |
| OR-005 | Order cannot be submitted with blocking validation errors |

---

## Constraints and Invariants

### Aggregate Invariants

| Aggregate | Invariant |
|-----------|-----------|
| Order | grandTotal = sum(lineTotal) + taxTotal + shippingTotal |
| OrderLine | lineTotal = quantity * unitPrice |
| InventoryPosition | quantityAvailable = quantityOnHand - quantityAllocated |
| PaymentControl | availableCredit = creditLimit - creditExposure |

### State Machine Constraints

**Order Status Transitions:**
```
draft → validation-failed (on validation failure)
draft → pending-approval (when approvals required)
draft → submitted (direct submission if no approvals)
validation-failed → draft (user corrects issues)
pending-approval → approved (all approvals granted)
pending-approval → draft (approval rejected)
approved → submitted
submitted → acknowledged (downstream confirms)
submitted → submission-failed (downstream error)
submission-failed → resubmitted (retry)
any except cancelled/submitted → cancelled
```

**Approval Status Transitions:**
```
pending → approved
pending → rejected
pending → expired (timeout)
```

**Allocation Status Transitions:**
```
pending → confirmed
pending → expired (timeout)
pending → cancelled (order cancelled)
confirmed → released (allocation fulfilled or order cancelled)
```

---

## Integrations

### External Systems

| Integration | Type | Purpose | Endpoints |
|-------------|------|---------|-----------|
| **ERP Inventory Service** | External | Authoritative inventory data | GET /inventory/atp, POST /inventory/sync |
| **ERP Order Service** | External | Final order creation | POST /orders, GET /orders/{id}/status |
| **ERP Credit Service** | External | Credit and customer master | GET /customers/{id}/credit, GET /customers/{id}/payment-terms |
| **Address Validation API** | External | Third-party address standardization | POST /addresses/validate |
| **Carrier Rate API** | External | Shipping quotes | POST /rates/quote |

### Integration Patterns

- **Synchronous validation** for real-time feedback during order entry
- **Event-driven updates** for inventory position synchronization
- **Retry with backoff** for submission failures
- **Circuit breaker** for external service resilience

---

## Non-Functional Requirements

### Availability
- **Target:** 99.9% monthly
- **Support Window:** Business hours

### Performance
- Search response time: < 2 seconds
- Draft save time: < 1 second
- Submission validation time: < 5 seconds

### Security
- **Authentication:** Corporate SSO
- **Authorization:** Role-based access control
- **Encryption:** In-transit and at-rest

### Observability
- Structured logging
- Metrics enabled
- Distributed tracing enabled
- Health endpoints required

### Accessibility
- **Standard:** WCAG 2.1 AA compliance
- Full keyboard navigation support

---

## Open Questions or Inferences

### Inferred Design Notes

1. **Saga Pattern for Submission:** The multi-step validation and submission workflow with potential rollback (allocation release on cancellation) suggests a saga pattern may be appropriate for the OrderOrchestrationService.

2. **schema.org Alignment:** The Products context explicitly maps to schema.org/Product, suggesting potential for structured data export or SEO optimization.

3. **Soft vs Hard Holds:** Payment holds have severity (soft/hard), implying soft holds may allow submission with override while hard holds are blocking.

4. **Allocation Expiration:** AllocationRecord has optional expiresAt, suggesting time-limited inventory reservations that release automatically.

5. **Multi-Tenant Considerations:** The presence of channel, customer-class restrictions, and geography-based rules implies potential multi-tenant or multi-channel deployment.

### Open Questions

1. **Pricing Engine:** The DSL captures offer snapshots but does not define a pricing engine. How are prices calculated and what triggers snapshot updates?

2. **Tax Calculation:** Tax total is captured on orders but no tax calculation service is defined. Is this handled by ERP integration?

3. **Notification Service:** Events like CustomerRegistered and OrderSubmitted likely trigger notifications, but no notification service is explicitly defined.

4. **Batch Order Import:** The DSL focuses on interactive order entry. Is there a need for bulk/batch order import from external systems?

5. **Order Amendments:** Can submitted orders be amended, or must they be cancelled and re-created?

6. **Split Shipment Workflow:** Inventory context supports split-ship scenarios, but the detailed workflow for managing partial shipments is not fully specified.

7. **Audit Retention:** AuditEvent captures order history, but retention policies are not defined.

---

## Appendix: Enumeration Reference

### Order Status Values
- draft, validation-failed, pending-approval, approved, submitted, submission-failed, acknowledged, cancelled, resubmitted

### Order Types
- standard, rush, scheduled, blanket, return

### Customer Status Values
- active, inactive, deactivated, pending-verification

### Product Status Values
- active, discontinued, restricted, pending, draft

### Credit Status Values
- good-standing, credit-hold, over-limit, new-customer, cash-only, suspended

### Approval Types
- credit-override, discount-override, inventory-exception, non-standard-terms, manager-review

### Hold Types
- credit-limit-exceeded, past-due-balance, new-customer-review, fraud-review, manual-hold, payment-dispute

### Special Handling Types
- fragile, hazmat, temperature-controlled, oversized, signature-required, adult-signature, no-signature, hold-at-location
