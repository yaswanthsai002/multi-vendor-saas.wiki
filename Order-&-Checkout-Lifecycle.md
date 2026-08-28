## Overview

Checkout converts a cart into a completed order.

The operation must be treated as a single business transaction.

The system must prevent:

* duplicate orders
* inconsistent stock
* partial order creation
* repeated checkout submission

---

# Cart Context

Before checkout, the cart belongs to one shopping context.

```text
MARKETPLACE
```

or:

```text
STOREFRONT
```

A marketplace cart may contain products from multiple vendors.

A storefront cart belongs to one storefront context.

---

# Checkout Flow

The high-level lifecycle is:

```text
Customer
    ↓
Cart
    ↓
Validate Cart
    ↓
Validate Products
    ↓
Validate Stock
    ↓
Calculate Totals
    ↓
Create Order
    ↓
Create OrderItems
    ↓
Update Product Stock
    ↓
Finalize Cart
```

The critical steps execute atomically.

---

# Marketplace Checkout

A marketplace cart may contain:

```text
Product A → Vendor A
Product B → Vendor B
Product C → Vendor C
```

Checkout creates:

```text
Order
└── OrderItems
      ├── Product A / Vendor A
      ├── Product B / Vendor B
      └── Product C / Vendor C
```

The customer sees one parent order.

The POC does not create separate customer-facing vendor orders.

---

# Storefront Checkout

A storefront checkout is scoped to one storefront.

```text
Order
├── source = STOREFRONT
├── storefrontId
└── OrderItems
```

The order items belong to products associated with that storefront's vendor.

---

# Order Creation

An order captures information required to preserve historical correctness.

This includes:

* customer relationship
* order source
* storefront context when applicable
* shipping address snapshot
* order totals
* order items

Order items capture:

* product relationship
* vendor relationship
* product snapshot
* quantity
* unit price
* line total

---

# Product Snapshot

Product data may change after a purchase.

For example:

```text
Product Name: Running Shoe
Price: 100
```

Later:

```text
Product Name: Performance Running Shoe
Price: 120
```

The original order must continue to reflect the information relevant at the time of purchase.

Therefore, required product information is snapshotted.

---

# Stock Handling

The POC stores stock directly on the product.

During checkout:

```text
currentStock
    -
orderedQuantity
    =
remainingStock
```

Stock updates must occur as part of the checkout transaction.

The system must prevent overselling caused by concurrent checkout attempts.

---

# Atomicity

Checkout is all-or-nothing.

The following operations are part of one logical transaction:

```text
Validate stock
    +
Create order
    +
Create order items
    +
Update stock
    +
Finalize cart
```

If a critical operation fails:

```text
Rollback
```

The system must not leave:

* an order without items
* reduced stock without an order
* partially created orders
* duplicate checkout records

---

# Idempotency

Checkout must be idempotent.

A customer may:

* double-click checkout
* retry after a network failure
* resend the same request

The same logical checkout request must not create multiple orders.

Conceptually:

```text
Client Request
    +
Idempotency Key
        ↓
Checkout Processing
```

If the same request is received again with the same idempotency context, the system should return or resolve to the previously created result rather than creating another order.

---

# Vendor Order Management

The POC does not create a separate `VendorOrder` entity.

Instead, vendor operations are scoped through the vendor relationships present on order items.

Conceptually:

```text
Vendor
    ↓
OrderItems belonging to Vendor
    ↓
Parent Orders containing those items
```

This allows vendors to manage relevant purchased items without forcing the customer order model into artificial child orders.

A separate vendor-order abstraction may be introduced later if real operational requirements justify it.