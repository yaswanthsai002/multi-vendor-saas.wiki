# Order & Checkout Lifecycle

## Overview

The checkout and order lifecycle handles the conversion of a customer's cart into a completed order.

The platform supports carts containing products from multiple vendors. A single checkout creates one customer-facing `Order`, which may contain multiple `VendorOrder`s.

The current POC follows three core principles:

1. **Checkout is atomic.**
2. **Stock is validated and updated during checkout.**
3. **Duplicate checkout requests must not create duplicate orders.**

---

# Checkout Flow

A simplified checkout flow is:

```text
Customer Cart
      │
      ▼
Checkout Request
      │
      ▼
Idempotency Check
      │
      ▼
Validate Current State
      │
      ▼
Database Transaction
      │
      ├── Create Order
      ├── Create VendorOrders
      ├── Create OrderItems
      ├── Update Product Stock
      └── Update Cart
      │
      ▼
Checkout Completed
```

A successful checkout converts the current cart state into an immutable transaction.

The cart itself does not guarantee that its contents are still available. Final validation happens only when checkout is requested.

---

# Checkout Validation

Before creating an order, the application validates the current state of the checkout.

This includes:

* The customer has an active, non-empty cart.
* All referenced products still exist.
* Products are not soft-deleted.
* Products are currently available for purchase.
* The associated stores are operational.
* Requested quantities are valid.
* Sufficient stock is available.
* A valid shipping address has been provided.

The cart represents purchase intent, not a reservation.

A product can therefore become unavailable between:

```text
Add to Cart
      ↓
Checkout
```

If that happens, checkout fails and the customer is informed of the affected item.

---

# Price Changes

The current product price is validated during checkout.

The cart does not permanently lock a product's price.

If a vendor changes the price after a customer adds a product to the cart, the application should detect the difference during checkout and return the current state to the customer.

The customer should not unknowingly purchase the product using outdated cart information.

The final price stored in the `OrderItem` is the price at the time the order is successfully created.

---

# Atomic Checkout

The POC does not support partial checkout.

Consider a cart containing:

```text
Vendor A
├── Product 1
└── Product 2

Vendor B
└── Product 3
```

If `Product 3` becomes unavailable, the platform does not create an order containing only Vendor A's products.

Instead:

```text
All items succeed
        OR
Nothing is created
```

The checkout operation is executed as a database transaction.

If any required operation fails:

```text
Transaction
    │
    ├── Create Order
    ├── Create VendorOrders
    ├── Create OrderItems
    └── Update Stock
            │
            └── Failure
                  ↓
               Rollback
```

No partial order should remain.

---

# Stock Concurrency

Multiple customers may attempt to purchase the same product simultaneously.

For example:

```text
Product stock = 1

Customer A ─────┐
                ├── Checkout
Customer B ─────┘
```

Both customers must not successfully purchase the item.

The application should not rely only on reading stock into application memory and then deciding whether the product is available.

Instead, stock validation and reduction must be performed safely at the database level.

Conceptually:

```text
UPDATE product
SET stock = stock - requested_quantity
WHERE product_id = ?
  AND stock >= requested_quantity
```

If the update affects no row, the requested quantity is no longer available.

This ensures that only one competing checkout can successfully reduce the final available stock.

The order creation and stock updates occur within the same database transaction.

Therefore:

```text
Stock successfully reduced
        +
Order successfully created

OR

Nothing changes
```

The POC does not introduce temporary stock reservations.

Stock is reduced only after a checkout successfully completes.

---

# Order Creation

A successful checkout creates a parent `Order`.

The parent order belongs to the customer and represents the entire purchase.

For example:

```text
Order #1001
Customer: Customer A
```

The order is then divided by vendor/store responsibility.

```text
Order #1001
│
├── VendorOrder #1
│   ├── Store A
│   ├── Product A
│   └── Product B
│
└── VendorOrder #2
    ├── Store B
    └── Product C
```

This separation allows vendors to manage only the products they are responsible for while the customer sees one overall order.

---

# Product Snapshots

`OrderItem` represents the product as part of a historical transaction.

It must not rely exclusively on the current state of the `Product`.

At checkout, transaction-relevant product information is copied into the `OrderItem`.

For example:

```text
Product
├── title
├── description
├── price
└── media
```

The exact fields stored as a snapshot will be finalized during schema design.

However, the principle is fixed:

> Changes to a product after an order is placed must not rewrite historical order information.

The purchased quantity is stored directly on the `OrderItem`.

Current stock is not part of the historical product snapshot.

---

# Shipping Address Snapshot

The customer selects an address during checkout.

The order stores a snapshot of that address.

```text
Customer Address
        │
        ▼
Selected during checkout
        │
        ▼
Order Shipping Address Snapshot
```

The customer may later edit or delete the original address without changing the historical order.

---

# Cart After Checkout

After a successful checkout, the purchased cart items should no longer remain as active items in the customer's cart.

The cart update is part of the same successful checkout transaction.

Therefore:

```text
Order created
Stock updated
Cart updated
```

must succeed together.

If the transaction fails, the cart remains unchanged.

The POC maintains one active cart per customer.

---

# Idempotency

Checkout requests must be idempotent.

A customer or client may accidentally submit the same checkout request multiple times because of:

* Double-clicking the checkout action.
* Network retries.
* Slow responses.
* Client-side retry logic.

The same logical checkout must not create multiple orders.

The client provides an idempotency key with the checkout request.

Conceptually:

```text
Checkout Request
        │
        ▼
Idempotency Key
        │
        ├── Existing successful request
        │       │
        │       └── Return previous result
        │
        ├── Request currently processing
        │       │
        │       └── Do not create another order
        │
        └── New request
                │
                ▼
             Process Checkout
```

The `IdempotencyKey` entity supports tracking the lifecycle of the checkout request.

Its initial scope is limited to checkout.

The exact expiration period and cleanup strategy are implementation concerns and can be finalized when the feature is built.

---

# Failure Handling

Checkout failures are divided into two categories.

## Business Failures

Business failures represent valid outcomes based on the current state of the system.

Examples:

* Insufficient stock.
* Product unavailable.
* Product soft-deleted.
* Store paused.
* Invalid quantity.
* Empty cart.
* Invalid checkout information.

These failures should not be blindly retried by the backend.

The customer receives an appropriate error response and can take further action.

---

## Technical Failures

Technical failures occur because the system could not reliably complete the operation.

Examples:

* Temporary database connectivity failure.
* Unexpected infrastructure issue.
* Temporary dependency failure.

Retries may be considered where appropriate.

However, retries must not cause duplicate orders.

This is one of the reasons checkout uses idempotency.

---

# Order Status Lifecycle

The POC uses a minimal order lifecycle.

The parent `Order` represents the customer's overall purchase.

The individual `VendorOrder`s represent vendor-specific fulfillment.

The exact status enum names may evolve during implementation, but the current conceptual lifecycle is:

```text
Order Created
      ↓
Processing
      ↓
Completed
```

If the order is cancelled:

```text
Order Created / Processing
            ↓
        Cancelled
```

The parent order should primarily represent the overall state of the customer's purchase.

---

# VendorOrder Lifecycle

Each vendor manages the fulfillment of its own `VendorOrder`.

A minimal lifecycle is:

```text
Created
   ↓
Processing
   ↓
Completed
```

A vendor order may also be:

```text
Cancelled
```

or:

```text
Failed
```

However, `FAILED` should be used carefully.

A vendor order should not normally enter `FAILED` because checkout failed. Checkout is atomic, so a failed checkout does not create vendor orders.

`FAILED` is therefore meaningful only for failures occurring after successful order creation, such as an unrecoverable fulfillment failure.

The exact operational rules for this status can evolve when fulfillment management is implemented.

---

# Customer Order View

Customers interact primarily with the parent `Order`.

For example:

```text
Order #1001
Status: Processing

────────────────────

Vendor A
Status: Processing

• Product A
• Product B

────────────────────

Vendor B
Status: Completed

• Product C
```

The top-level UI provides a single order experience.

Vendor-specific details are shown when the customer views the order in more detail.

This avoids presenting multiple unrelated orders for what the customer experienced as one checkout.

---

# Status Aggregation

The parent order may contain vendor orders in different states.

For example:

```text
Order #1001

Vendor A → Processing
Vendor B → Completed
```

The parent order should therefore represent an aggregated customer-facing state rather than simply copying the status of one vendor order.

The exact aggregation rules can be refined during implementation.

For the POC, the important principle is:

> A parent order and its vendor orders have different responsibilities and should not be forced to share identical state transitions.

---

# Core Guarantees

The checkout system should provide the following guarantees:

### No overselling

Competing checkout requests cannot both successfully purchase stock that does not exist.

### No partial checkout

Either the entire requested order is created or nothing is created.

### No duplicate orders

Repeated requests using the same idempotency key should not create additional orders.

### Historical accuracy

Changes to products or customer addresses after checkout do not modify historical order information.

### Vendor separation

Each vendor manages only the vendor-specific portion of an order.

### Customer simplicity

The customer experiences one checkout and one parent order, even when products come from multiple vendors.

---

## Final Checkout Flow

```text
Customer
   │
   ▼
Cart
   │
   ▼
Checkout Request + Idempotency Key
   │
   ▼
Check Existing Idempotency Request
   │
   ├── Existing Result ──► Return Existing Result
   │
   └── New Request
           │
           ▼
      Validate Cart
      Validate Products
      Validate Stores
      Validate Quantities
      Validate Stock
      Validate Address
           │
           ▼
     Begin DB Transaction
           │
           ├── Safely reduce stock
           │
           ├── Create Order
           │
           ├── Create VendorOrders
           │
           ├── Create OrderItems
           │
           ├── Store snapshots
           │
           └── Clear purchased cart items
           │
           ▼
         Commit
           │
           ▼
     Return Order Result
```
