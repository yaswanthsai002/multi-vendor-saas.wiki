# POC Scope

## Scope Overview

The purpose of the initial Proof of Concept is to build a complete but focused multi-vendor commerce workflow.

The POC should demonstrate the core lifecycle of the platform:

```text
Admin onboards Vendor
        ↓
Vendor creates and manages Store
        ↓
Vendor manages Products and Inventory
        ↓
Customer discovers Products and Stores
        ↓
Customer manages Cart
        ↓
Customer checks out
        ↓
Orders are created and handled by Vendors
        ↓
Customer receives order updates
        ↓
Eligible Customers can review purchased Products
````

The goal is not to reproduce the complete functionality of established e-commerce platforms.

The goal is to establish a solid commerce foundation with clear domain boundaries, reliable core workflows, and enough technical depth to explore real engineering concerns such as authentication, transactional checkout, inventory consistency, idempotency, product snapshots, and real-time updates.

---

# In Scope

## Platform Administration

The platform will provide basic administration capabilities required to operate the POC.

An administrator can:

* Create and onboard vendors
* View vendors
* Activate vendors
* Deactivate vendors

Advanced administration capabilities are outside the current scope.

This POC does not include:

* Admin employee management
* Granular admin permissions
* Vendor analytics
* Vendor application workflows
* Advanced operational dashboards

---

## Vendor Management

A vendor represents a business operating on the platform.

A vendor can exist independently of a store.

This distinction is intentional. A vendor may be onboarded before creating a store, and the domain model should not assume that every vendor must always have exactly one store.

For the current POC, vendors can:

* Exist without a store
* Create and manage stores
* Manage products belonging to their stores
* Manage inventory
* View and handle orders associated with their stores

The architecture should not permanently restrict a vendor to a single store, even if the initial user experience starts with a simpler model.

Advanced vendor organization management, employees, memberships, and permissions are deferred.

---

## Store Management

Stores represent the operational and customer-facing commerce units through which products are sold.

For the POC, vendors can manage their stores and control whether they are operational.

A store can have an operational status that determines whether customers can purchase its products.

If a store is paused or otherwise non-operational:

* Its products should not be available for purchase
* Historical orders remain accessible
* Historical product information remains available through order snapshots

The current POC uses the shared platform experience.

Customers can access vendor-specific store pages as filtered views within the platform.

Examples:

```text
platform.com
platform.com/stores/vendor-a
```

Dedicated vendor subdomains, custom domains, advanced branding, and independent storefront experiences are deferred for future evolution.

---

## Product Management

Products belong to stores.

For the initial POC, the product model remains intentionally simple.

A product will support core information such as:

* Title
* Description
* Media
* Price
* Available stock

The exact schema and additional fields will be finalized during domain modeling.

Products can be managed by the vendor associated with the store.

Products support soft deletion.

A soft-deleted product can be moved to a logical bin or deleted state before being permanently removed later.

Historical orders must remain unaffected by changes or deletion of products.

Product variants and configurable product combinations are explicitly deferred from the current POC.

---

## Inventory

Inventory availability is part of the core commerce workflow.

The POC does not reserve inventory when a customer adds a product to their cart.

Inventory is validated during checkout.

The checkout process must ensure that stock cannot be oversold when multiple customers attempt to purchase limited inventory concurrently.

Stock is reduced only when the checkout succeeds and the corresponding order is successfully created.

If the checkout fails, inventory must remain unchanged.

The exact concurrency mechanism will be defined during checkout and database design.

---

## Customer Experience

Customers can interact with the platform before creating an account.

Anonymous users can:

* Browse products
* View product details
* Browse stores
* Add products to a cart
* View and manage their cart

Authentication is required before checkout.

Registered users can:

* Manage their account
* Complete checkout
* View their orders
* Receive relevant order updates
* Create reviews for eligible purchases

The implementation details of guest carts and cart ownership will be defined separately. The current scope defines the expected behavior rather than prematurely fixing the technical implementation.

---

## Authentication

The POC supports two authentication methods:

* Email and password
* Google Sign-In

The platform owns its application-level user identity and authorization.

Google Sign-In is used to verify an external identity. The backend remains responsible for verifying the authentication response and mapping the identity to a platform user.

Other authentication providers are not part of the current scope.

This POC does not include Microsoft, Facebook, or other third-party providers.

---

## Cart

Customers can:

* Add products to a cart
* Update quantities
* Remove products
* View the current cart

A cart does not reserve inventory.

Adding an item to the cart does not guarantee availability during checkout.

Inventory availability is validated when the customer attempts to place the order.

---

## Checkout and Orders

A customer can add products belonging to multiple stores to the same cart and complete them through a single checkout flow.

The customer experiences the checkout as a single purchase.

Internally, the system separates the purchase into vendor-specific orders.

The order structure consists of:

```text
Order
│
├── VendorOrder
│     ├── OrderItem
│     └── OrderItem
│
└── VendorOrder
      ├── OrderItem
      └── OrderItem
```

The top-level `Order` represents the customer's overall checkout.

Each `VendorOrder` represents the portion of that checkout belonging to a specific store or vendor.

Each `OrderItem` represents a purchased product.

### Atomic Checkout

The current POC uses atomic checkout behavior.

A checkout either succeeds completely or fails completely.

```text
All products available
        │
        ▼
All required orders created
        │
        ▼
Checkout succeeds
```

If a business failure occurs, such as insufficient inventory:

```text
Checkout fails
        │
        ▼
No partial order is created
        │
        ▼
Inventory remains unchanged
```

Technical failures may be retried where appropriate.

Business failures should not be blindly retried.

The checkout flow must also support idempotency to prevent duplicate order creation when requests are repeated.

---

## Product Snapshots in Orders

Orders represent historical transactions.

An `OrderItem` must preserve relevant product information as it existed at the time of purchase.

The order should not depend on the current state of the product.

For example:

```text
Product price changes
        │
        ▼
Current Product → Updated price

Historical OrderItem → Original purchased price
```

The exact fields stored in the snapshot will be determined after the final `Product` model is defined.

The guiding principle is:

> Store the information required to accurately represent and fulfill the historical transaction without unnecessarily duplicating the entire current product entity.

---

## Order Handling

Vendors can view and manage orders associated with their stores.

Order handling includes the ability to transition vendor orders through supported operational states.

Customers view their purchase as a single top-level order.

When viewing additional details, the customer can see how the order is divided across different vendor or store orders.

The exact order status model and allowed transitions will be defined separately.

---

## Reviews

Reviews are product reviews, but review eligibility is based on an actual purchase.

A customer can create a review only after the corresponding `OrderItem` has been delivered.

A review is associated with an `OrderItem`.

The relationship is:

```text
OrderItem ──── 0..1 Review
```

A customer can:

* Create one review for an eligible `OrderItem`
* Edit their review
* Delete their review

Because the relationship is based on `OrderItem`, the same customer can review the same product multiple times if they purchased it through separate orders.

For example:

```text
Product X

Order #1
└── OrderItem A
    └── Review A

Order #2
└── OrderItem B
    └── Review B
```

The review can also store a reference to `product_id` to support efficient product-review queries.

However, purchase verification and review ownership are based on the associated `OrderItem`.

---

## Real-Time Updates

The POC includes Server-Sent Events (SSE) for selected server-to-client updates.

SSE is used for relevant commerce events rather than as a generic real-time infrastructure layer.

The initial scope includes two primary flows.

### New Order Updates for Vendors

When a checkout creates a `VendorOrder`:

```text
Customer Checkout
        │
        ▼
VendorOrder Created
        │
        ▼
SSE Event
        │
        ▼
Relevant Vendor Client Updates
```

The vendor dashboard can receive the event and update the relevant order-related interface.

### Order Status Updates for Customers

When a vendor updates the status of a `VendorOrder`:

```text
Vendor updates VendorOrder
        │
        ▼
Order status changes
        │
        ▼
SSE Event
        │
        ▼
Relevant Customer Client Updates
```

SSE connections are server-to-client connections.

They are not direct connections between a customer and a vendor.

The server is responsible for identifying which authenticated client should receive each event.

The POC does not attempt to solve large-scale distributed real-time infrastructure. The implementation should remain simple while maintaining clear boundaries for future evolution.

---

# Scope Boundaries

The POC prioritizes a complete core commerce workflow over feature breadth.

The implementation should focus on:

* Correct domain modeling
* Reliable checkout behavior
* Inventory consistency
* Clear order boundaries
* Authentication
* Basic real-time updates
* Maintainable application structure

A feature should not be added simply because it exists in established e-commerce platforms.

New functionality should be introduced only when it supports the current product scope or exposes a meaningful engineering problem worth solving.

---

# Definition of a Complete POC

The initial POC can be considered complete when the following end-to-end workflow works reliably:

1. An administrator creates and onboards a vendor.
2. The vendor exists independently and can manage a store.
3. The vendor creates products and manages their availability.
4. Customers browse products and stores without authentication.
5. Customers add products from one or more stores to their cart.
6. Customers authenticate using email/password or Google Sign-In before checkout.
7. The system validates inventory and processes checkout atomically.
8. A successful checkout creates the parent `Order`, associated `VendorOrders`, and `OrderItems`.
9. Inventory is updated only after successful checkout.
10. Duplicate checkout requests do not create duplicate orders.
11. Vendors receive real-time notifications when relevant new orders are created.
12. Vendors manage the status of their orders.
13. Customers receive real-time updates when their relevant order status changes.
14. Historical order information remains stable even if products later change or are removed.
15. Customers can review products after eligible purchased items are delivered.