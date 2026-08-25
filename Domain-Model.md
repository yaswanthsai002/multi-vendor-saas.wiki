# Domain Model

## Overview

The domain model defines the core entities of the Multi-vendor SaaS platform, their responsibilities, and how they relate to one another.

The model separates **platform identity**, **customer activity**, **vendor operations**, and **commerce transactions**. A single person has one platform identity but can participate in the platform through multiple roles.

The current POC focuses on a simple commerce model while keeping the core relationships extensible for future capabilities such as multi-store vendors, vendor memberships, RBAC, product variants, inventory management, and additional fulfillment features.

---

## Core Domain Structure

```text
User
├── Customer
│   ├── Addresses
│   ├── Cart
│   │   └── CartItems
│   └── Orders
│
└── Vendor
    └── Stores
        └── Products


Order
├── Shipping Address Snapshot
└── VendorOrders
    └── OrderItems
        └── Review


IdempotencyKey
```

`ADMIN` currently exists as a platform role without a separate domain entity.

---

# Users & Identity

## User

`User` represents the single platform identity for an individual.

It contains information that is common regardless of how that person participates in the platform, such as:

* Name
* Email
* Authentication credentials
* Platform roles
* Common timestamps and lifecycle information

A person should not need separate accounts to act as a customer, vendor, or administrator.

For example, the same user may:

* Purchase products as a customer.
* Operate a vendor business.
* Perform administrative actions.

The user's identity exists only once.

```text
User
├── identity
├── authentication information
└── roles
```

---

## Roles

The current POC supports three platform roles:

```text
CUSTOMER
VENDOR
ADMIN
```

A user can hold multiple roles simultaneously.

For example:

```text
[CUSTOMER]
```

```text
[CUSTOMER, VENDOR]
```

```text
[CUSTOMER, ADMIN]
```

or:

```text
[CUSTOMER, VENDOR, ADMIN]
```

Roles are additive rather than mutually exclusive.

A user is not replaced as a customer when they become a vendor or administrator. Additional responsibilities are granted to the same platform identity.

### Current role behavior

#### Customer

Every registered user receives the `CUSTOMER` role.

#### Vendor

A user becomes a vendor when they are onboarded and granted the `VENDOR` role.

The same user retains their customer capability.

#### Admin

A user becomes an administrator when they are granted the `ADMIN` role.

The same identity may continue to act as a customer and, if applicable, as a vendor.

### Role storage

For the current POC, roles are stored as a collection on the `User` entity.

A separate `UserRoles` table is intentionally not introduced yet because the current role set is small and fixed:

```text
CUSTOMER
VENDOR
ADMIN
```

The model can later evolve into a normalized role and permission system when granular RBAC becomes necessary.

---

# Customers

## Customer

`Customer` represents the customer-specific domain identity associated with a `User`.

Although every registered user is a customer by default, the `Customer` entity exists because customer operations own relationships and data that do not belong directly to the platform-wide `User`.

Conceptually:

```text
User
└── Customer
    ├── Addresses
    ├── Cart
    └── Orders
```

This allows the platform identity to remain separate from customer-specific commerce behavior.

A user with additional roles still has the same customer identity.

For example:

```text
User
├── CUSTOMER
├── VENDOR
└── Customer
    ├── Cart
    └── Orders
```

The user does not need another account to purchase products from another vendor.

---

# Addresses

A customer can maintain reusable addresses for future orders.

A customer may eventually have multiple addresses, such as:

* Home
* Work
* Other delivery locations

Conceptually:

```text
Customer
└── Addresses
    ├── Address A
    ├── Address B
    └── Address C
```

Addresses belong to the customer rather than directly to `User`.

However, an order must not depend on the customer's current address record.

For example:

```text
Customer updates or deletes Address A
```

This must not change where a previously placed order was supposed to be delivered.

Therefore, during checkout:

```text
Customer Address
       │
       │ selected during checkout
       ▼
Order
└── Shipping Address Snapshot
```

The customer address remains reusable and mutable, while the order stores an immutable snapshot of the shipping address used for that transaction.

---

# Vendors

## Vendor

`Vendor` represents vendor-specific business data.

A vendor is more than simply a user with the `VENDOR` role. It represents the business side of the platform responsible for operating stores and selling products.

Conceptually:

```text
User
└── Vendor
    └── Stores
```

The `Vendor` entity can hold business-related information such as:

* Business name
* Business details
* Vendor status
* Other vendor-specific information

A vendor can exist without having a store.

This allows the vendor lifecycle to exist independently from store creation.

---

## Vendor and User

For the current POC:

```text
User 1 ─── 0..1 Vendor
```

A user granted the `VENDOR` role can have an associated vendor entity.

The same user can also remain a customer:

```text
User
├── CUSTOMER
├── VENDOR
├── Customer
└── Vendor
```

This relationship is intentionally simple for the POC.

In the future, a vendor may represent an organization operated by multiple users. The model can evolve toward:

```text
User ───< VendorMembership >─── Vendor
```

This would allow different users to participate in the same vendor organization with different responsibilities and permissions.

`VendorMembership` is intentionally outside the current POC scope.

---

# Admins

`ADMIN` currently exists as a platform role.

A separate `Admin` entity is not required in the current POC because no admin-specific domain data has been identified yet.

Therefore:

```text
User
└── roles: [CUSTOMER, ADMIN]
```

is sufficient.

In the future, if platform administration involves employees, departments, administrative profiles, or more granular responsibilities, an additional administrative domain model may be introduced.

This could eventually evolve toward:

```text
User
└── AdminProfile
```

alongside a proper RBAC model.

The current POC deliberately avoids introducing empty tables purely for symmetry.

---

# Stores

## Store

A `Store` represents a commercial operating unit owned by a vendor.

A store is not defined solely by:

* Product category
* Physical location
* Brand

A store may represent any independently operated storefront, such as:

* A physical location
* A separate brand
* A regional operation
* A distinct commercial storefront

The platform does not impose a rigid classification.

The vendor determines how its stores are organized according to its business needs.

### Vendor to Store relationship

The schema supports:

```text
Vendor 1 ───< Stores
```

A vendor may own multiple stores.

However, to keep the POC simple, the current business rule restricts a vendor to operating a maximum of one store.

This restriction must be enforced by the backend, not only by the UI.

The schema intentionally does not enforce a one-to-one relationship because multiple stores are expected to be a natural future extension.

---

## Store Availability

A store has an operational lifecycle.

When a store is paused:

* Its products are not publicly discoverable.
* Customers cannot purchase its products.
* Existing historical orders remain available.
* Historical order details continue to use product snapshots.

Pausing a store affects future commerce activity but does not alter completed transactions.

---

# Products

## Product

A `Product` belongs to a single store.

Conceptually:

```text
Vendor
└── Store
    └── Products
```

For the current POC, products do not support:

* Variants
* Configurable product options
* Multiple warehouse inventory
* Separate inventory management

These capabilities are intentionally deferred.

### Product responsibilities

A product contains the information required to describe and sell the item, including conceptually:

* Product identity
* Store relationship
* Title
* Description
* Price
* Product media
* Stock quantity
* Availability/lifecycle information

The exact database fields will be decided during schema design.

---

## Stock

For the POC, stock is stored directly on the `Product`.

Conceptually:

```text
Product
├── product information
├── price
└── stock_quantity
```

A separate `Inventory` entity is intentionally deferred.

This keeps the model simple because the POC currently has:

* One stock quantity per product
* No variants
* No warehouses
* No advanced reservations

The domain can later evolve toward:

```text
Product
└── Inventory
```

when inventory management becomes complex enough to justify a separate entity.

---

## Product Deletion

Products support soft deletion.

A soft-deleted product:

* Is not publicly visible.
* Cannot be newly purchased.
* Can potentially be restored while retained in the recovery period.

Permanent deletion removes the product according to the eventual database and relationship constraints.

Historical orders remain independent from the current product state because transactional product information is preserved in `OrderItem`.

---

# Cart

Each customer has one active cart.

```text
Customer
└── Cart
    ├── CartItem
    ├── CartItem
    └── CartItem
```

A cart can contain products from multiple stores and vendors.

For example:

```text
Cart
├── Product → Store A → Vendor A
├── Product → Store B → Vendor B
└── Product → Store C → Vendor C
```

This supports the marketplace experience where a customer can purchase products from multiple vendors through a single checkout.

---

## Cart Availability

Adding an item to a cart does not reserve stock.

The cart is not a guarantee that:

* The product remains available.
* The store remains operational.
* The price remains unchanged.
* The requested quantity remains in stock.

The cart represents the customer's current purchase intent.

Final validation happens during checkout.

---

# Orders

## Order

`Order` is the parent, customer-facing transaction.

A customer may purchase products from multiple vendors through one checkout.

Conceptually:

```text
Customer
└── Order
    ├── VendorOrder → Vendor A
    ├── VendorOrder → Vendor B
    └── VendorOrder → Vendor C
```

The parent order represents the customer's overall purchase.

It owns concepts such as:

* Customer relationship
* Overall order identity
* Overall checkout result
* Shipping address snapshot
* Overall totals
* Order lifecycle information

The exact status model will be defined separately as part of order lifecycle design.

---

## VendorOrder

A `VendorOrder` represents the vendor-specific portion of a parent order.

For example:

```text
Order #1001
│
├── VendorOrder #A
│   └── Products from Vendor A
│
└── VendorOrder #B
    └── Products from Vendor B
```

Each `VendorOrder` is responsible for the products belonging to its vendor/store.

It owns vendor-specific concerns such as:

* Responsible vendor/store
* Fulfillment lifecycle
* Vendor-specific subtotal
* Vendor-specific order status

This structure allows the customer to see one grouped order while the underlying fulfillment process remains separated by vendor.

---

## OrderItem

An `OrderItem` represents a product purchased as part of a `VendorOrder`.

It is a transactional record.

It should not depend on the current state of the product.

For example:

```text
Product
price = 100
```

A customer purchases it:

```text
OrderItem
unit_price = 100
quantity = 2
```

Later:

```text
Product
price = 150
```

The historical order must still show:

```text
OrderItem
unit_price = 100
quantity = 2
```

Therefore, `OrderItem` stores transactional product information relevant to the purchase.

Conceptually:

```text
OrderItem
├── original product reference
├── product information snapshot
├── unit price
├── quantity
└── line total
```

The exact snapshot fields will be finalized when the `Product` schema is designed.

The product's current inventory state is not snapshotted.

`OrderItem.quantity` represents the quantity purchased during that transaction.

---

## Order Snapshot Principle

Orders are historical transactions.

Changes to current business data must not rewrite history.

This applies to:

* Product names
* Product descriptions
* Product media where relevant
* Product prices
* Shipping addresses
* Other transaction-relevant information

The order preserves the state relevant to the transaction at the time it was created.

Current entities continue to represent the latest state.

---

# Checkout

Checkout converts the customer's cart into an order.

The current POC follows an atomic checkout model:

```text
Complete success
        OR
Complete failure
```

Partial order creation is intentionally not supported.

For example, if a cart contains products from multiple vendors and one required product is unavailable during checkout:

```text
Checkout
    ↓
Validation fails
    ↓
No order is created
```

Technical failures may be retried where appropriate.

Business failures, such as insufficient stock, are returned to the customer as checkout errors rather than blindly retried.

Before creating the order, checkout validates the current state of relevant entities, including:

* Cart contents
* Product availability
* Store operational status
* Requested quantities
* Current stock
* Other required checkout conditions

Stock is updated only as part of a successful checkout.

---

# Reviews

A review represents a customer's feedback for a purchased product.

A review belongs to an `OrderItem`.

```text
OrderItem
└── Review
```

This ensures that reviews are connected to an actual purchase.

A customer becomes eligible to review only after the relevant product has been delivered.

---

## Review Rules

A customer can create at most one review for each eligible `OrderItem`.

For example:

```text
Order #1
└── Product A
    └── Review
```

If the customer purchases the same product again:

```text
Order #2
└── Product A
    └── Another eligible Review
```

The customer may review the product again because it represents a different purchase.

Therefore, the rule is:

> One review per eligible order item, not one review per product for the customer's entire lifetime.

If an order item represents:

```text
Product A × 5
```

it is still one `OrderItem` and therefore supports one review.

Reviews may be:

* Created
* Edited
* Deleted

A review may also retain a product reference to support efficient product-level review queries, while its purchase eligibility remains tied to the `OrderItem`.

---

# Idempotency

`IdempotencyKey` is a supporting reliability entity.

Its initial scope is limited to checkout.

The goal is to prevent duplicate orders when the same checkout request is submitted more than once.

Possible causes include:

* Double-clicking the checkout action.
* Network retries.
* Client retries.
* A request succeeding while the client fails to receive the response.

Conceptually:

```text
Checkout Request
       │
       ▼
Idempotency Key
       │
       ├── Previously completed
       │       └── Return previous result
       │
       ├── Already processing
       │       └── Prevent duplicate processing
       │
       └── New request
               │
               ▼
            Checkout
               │
               ▼
         Create Order
```

The idempotency mechanism is intended to ensure that retrying the same logical checkout does not create multiple orders.

The entity may conceptually track:

* Idempotency key
* Associated customer/request context
* Request identity or hash
* Processing state
* Result or associated order
* Expiration information

The exact database structure and lifecycle will be finalized during checkout implementation.

Idempotency is intentionally not generalized to every API endpoint in the current POC.

---

# Current Entity Relationships

The current high-level relationships are:

```text
User
├── Customer
│   ├── Addresses
│   ├── Cart
│   │   └── CartItems
│   └── Orders
│       └── Order
│           └── VendorOrders
│               └── OrderItems
│                   └── Review
│
└── Vendor
    └── Stores
        └── Products
```

Supporting transactional relationships:

```text
CartItem ───> Product

Order
├── Customer
├── Shipping Address Snapshot
└── VendorOrder

VendorOrder
├── Vendor / Store
└── OrderItems

OrderItem
├── Product reference
├── Product snapshot
└── Review

IdempotencyKey
└── Checkout processing
```

---

# Important Modeling Principles

## One identity, multiple responsibilities

A person has one `User` identity and may hold multiple platform roles.

```text
User
└── [CUSTOMER, VENDOR, ADMIN]
```

Roles do not require duplicate accounts.

---

## Separate domain responsibilities from identity

`User` represents platform identity.

Role-specific entities exist when they own meaningful domain data or relationships.

For example:

```text
User → Customer → Orders
User → Vendor → Stores
```

A separate entity is not created merely for symmetry.

---

## Current state and historical state are different

Products and addresses can change.

Historical transactions should not.

Therefore, orders preserve transactional snapshots where necessary.

---

## Keep the POC simple without blocking future evolution

The current model intentionally avoids premature complexity such as:

* Full RBAC
* Vendor memberships
* Product variants
* Configurable product combinations
* Separate inventory management
* Warehouses
* Advanced stock reservation
* Complex fulfillment
* Multi-store vendor UI
* Advanced authentication providers

However, the core relationships are designed so these capabilities can be introduced later without requiring the platform identity or commerce model to be rebuilt.

---

# Future Evolution

The following capabilities are intentionally outside the current POC but anticipated by the overall direction of the domain model:

```text
Vendor
└── VendorMembership
    ├── User
    ├── Role
    └── Permissions
```

```text
Product
├── Variants
└── Inventory
```

```text
Roles
└── Permissions
```

Additional future capabilities may include:

* Multiple stores per vendor in the application UI.
* Vendor teams and memberships.
* Granular RBAC.
* Custom roles and permissions.
* Product variants and configurations.
* Dedicated inventory management.
* Advanced stock reservation.
* Additional authentication providers.
* Payments and seller payouts.
* Coupons and promotions.
* Notifications.
* Analytics.
* Advanced fulfillment workflows.

The current POC intentionally prioritizes a coherent and working commerce system before introducing these capabilities.